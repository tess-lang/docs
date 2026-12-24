# Mosaic Engine Architecture & Vulkan Sub-Allocator

This guide explains how Mosaic structures resource ownership, initializes and tears down Vulkan 1.3 deterministically, sub-allocates GPU memory with its pure-Tess TLSF allocator (`mosaic/src/gpu/alloc.tess`), and shares ECS linear memory with sandboxed Wasm32 plugins.

## Engine Ownership and Lifecycle

Vulkan requires strict parent-child teardown order: command buffers and swapchains must be destroyed before the logical device, and the window surface must outlive the swapchain while being destroyed before the Vulkan instance. `Client` (`mosaic/src/client.tess`) encodes that hierarchy directly in one owning struct so teardown always runs in exact reverse dependency order:

```text
Client
 ├── GlfwRuntime              (vendored GLFW 3.4: Wayland, X11, Win32, Cocoa, Null)
 ├── Instance                 (Vulkan 1.3 VkInstance + optional debug messenger)
 ├── Window (pre-init)        (GlfwWindow + VkSurfaceKHR created before device selection)
 ├── Device                   (VkPhysicalDevice selection + Vulkan 1.2/1.3 features + queues)
 ├── Gpu                      (VulkanAllocator + bindless descriptor set + pools + stores)
 │    ├── VulkanAllocator     (TLSF pools + dedicated fallback + persistent host mapping)
 │    ├── BufferStore         (SlotMap generational RawBuffer / typed Buffer T)
 │    ├── ImageStore          (SlotMap generational bindless Image + VkImageView)
 │    └── SamplerStore        (content-deduplicated bindless Sampler cache)
 ├── Window (post-init)       (SwapChain + per-frame acquire/render semaphores)
 └── CommandBuffer[0..1]      (double-buffered primary cmd buffers + per-frame StagingBuffer)
```

### Two-Phase Window Initialization

Picking a Vulkan physical device that can present to a window requires a live `VkSurfaceKHR`, whereas creating a `SwapChain` requires a logical `VkDevice` and `Gpu`. `Client.init` solves this dependency cycle in four deterministic steps:

1. `Window.beginPreinit inst config` creates the GLFW window and its `VkSurfaceKHR` on the main thread (enforced statically via `/thread/Affinity 'Main`).
2. `Device.init inst surface` scores available GPUs (`discrete > integrated > virtual > cpu > other`), validates required Vulkan 1.0/1.2/1.3 features and extensions, creates the logical device, and caches device memory and descriptor-indexing limits.
3. `Gpu.init dev` creates the global bindless descriptor pool, layout, and set, initializes the primary graphics command pool, and starts the heap-pinned `VulkanAllocator`.
4. `Window.finalizePreinit gpu` binds the window to `Gpu` and creates the initial `SwapChain`.

On `Client.deinit ()`, `gpu.waitDeviceIdle ()` drains in-flight work first, and then every child resource tears down in reverse order (`cmd1`, `cmd0`, `SwapChain`, `VkSurfaceKHR` and `GlfwWindow`, `Gpu` and `VulkanAllocator`, `Device`, `Instance`, `GlfwRuntime`).

## Required Vulkan 1.3 Capabilities

Mosaic targets a Vulkan 1.3 baseline so shaders and host code stay concise without Vulkan 1.0 render-pass or per-material descriptor-set fallbacks. `Instance.pickPhysicalDevice` verifies each capability upfront:

| Feature / Extension | Requirement | Purpose |
|---|---|---|
| Vulkan 1.0 `samplerAnisotropy`, `shaderInt64` | Required | Anisotropic filtering and 64-bit BDA pointer arithmetic in SPIR-V |
| Vulkan 1.2 `bufferDeviceAddress` | Required | Typed 64-bit GPU pointers (`DevicePtr T`, `DeviceBuf T`) |
| Vulkan 1.2 `descriptorIndexing`, `runtimeDescriptorArray`, `descriptorBindingPartiallyBound`, `descriptorBindingUpdateUnusedWhilePending`, `descriptorBindingSampledImageUpdateAfterBind`, `shaderSampledImageArrayNonUniformIndexing` | Required | Single global bindless image and sampler descriptor set |
| Vulkan 1.2 `scalarBlockLayout` | Required | Identical CPU and GPU struct layouts without `std140` padding workarounds |
| Vulkan 1.3 `dynamicRendering` | Required | Render-pass-free dynamic rendering (`vkCmdBeginRendering`) |
| `VK_KHR_storage_buffer_storage_class`, `VK_KHR_variable_pointers` | Required | PhysicalStorageBuffer and variable pointer codegen in SPIR-V 1.6 |
| `VK_KHR_swapchain` | Windowed only | Presentation surfaces (`null` surface skips swapchain creation for headless tests) |

## Vulkan 1.3 Sub-Allocator (`mosaic/src/gpu/alloc.tess`)

Vulkan caps the total number of live `vkAllocateMemory` allocations on a device (often as low as 4096), so real applications must allocate larger device-memory blocks and sub-allocate individual buffers and images inside them. Mosaic implements this sub-allocator in two layers: a target-independent O(1) Two-Level Segregated Fit engine (`TlsfAllocator`) and a Vulkan-aware pool manager (`VulkanAllocator`).

### Two-Level Segregated Fit (`TlsfAllocator`)

`TlsfAllocator` manages raw byte ranges `[0, capacity)` with no Vulkan calls, allowing exhaustive deterministic unit and randomized stress testing:

- **Size classes and fragmentation bound:** `tlsf_min_block_size` is `256` bytes (`fl_shift_min = 8`), which covers common Vulkan alignment requirements while preventing tiny splinters. Each of the `24` first-level power-of-two classes is subdivided into `16` linear second-level bins (`384` bins total, spanning `256 B` to `2 GiB` per pool block), keeping worst-case internal fragmentation below **6.25%**.
- **Constant-time lookup:** A top-level `fl_bitmap: U32` and per-class `sl_bitmap: array 24 U32` record non-empty bins. `mappingSearch(size)` rounds requests up to the next bin boundary so any block in the selected bin is guaranteed large enough, and `findSuitable` locates the best-fit non-empty bin in O(1) using `/bits/clz` and `/bits/ctz`.
- **Dense index-based chains:** Nodes live in a contiguous `ArrayList 'C TlsfNode` backed by a `recycled: ArrayList 'C U32` free stack, avoiding per-allocation heap objects. Each node links both its physical neighbors (`prev_phys`, `next_phys`) and its segregated free-list neighbors (`prev_free`, `next_free`).
- **Arbitrary power-of-two alignment:** When the head block of an exact bin already satisfies `align`, it is used immediately. Otherwise the allocator searches for `req_size + (eff_align - tlsf_min_block_size)`, returns any leading alignment padding `[offset, aligned_off)` to the free bins, and splits off any tail remainder `>= 256` bytes.
- **Immediate coalescing and verification:** `free(node_idx)` merges adjacent free physical neighbors before reinserting into the bins. `validateInvariants()` checks physical contiguity, confirms no two free blocks are adjacent, checks `used + free == capacity`, and verifies every bitmap bit against its bin head.

### Vulkan Pool Isolation and Memory Policies (`VulkanAllocator`)

`VulkanAllocator` maps Vulkan resource requirements onto `TlsfAllocator` pools while enforcing spec guarantees automatically:

| Concern | How Mosaic Handles It |
|---|---|
| `bufferImageGranularity` | Pools are keyed by `(mem_type_index, ResourceKind, bda)` where `ResourceKind` separates `.linear` (`VkBuffer` and linear images) from `.optimal` (`VK_IMAGE_TILING_OPTIMAL` images). Linear and optimal resources never share a `VkDeviceMemory` block, guaranteeing spec compliance without extra inter-resource padding. |
| Memory type selection | `findMemoryType` filters `VkPhysicalDeviceMemoryProperties` by `reqs.memoryTypeBits` and `required_flags`, then scores candidates by `preferred_flags`. GPU-only resources prefer pure `DEVICE_LOCAL` (without `HOST_VISIBLE`), host buffers prefer `HOST_COHERENT`, and ties favor larger heaps. |
| Buffer Device Address (BDA) | Buffers requesting `VK_BUFFER_USAGE_SHADER_DEVICE_ADDRESS_BIT` select a pool with `bda = true` and chain `VkMemoryAllocateFlagsInfo` (`VK_MEMORY_ALLOCATE_DEVICE_ADDRESS_BIT`) onto `VkMemoryAllocateInfo.pNext`. |
| Persistent host mapping | Any pooled block or dedicated allocation whose memory type is `HOST_VISIBLE` is mapped once (`vkMapMemory`) on creation and unmapped once on `vkFreeMemory`. Sub-allocations compute `mapped_ptr = block.mapped_base + sub.offset` with no extra driver calls. |
| Block sizing and BAR safety | Default pool blocks are `64 MiB` (device-local) and `16 MiB` (host-visible), clamped to at most `heap_size / 8` (minimum `1 MiB`) so small host-visible BAR heaps are never exhausted by a single block. |
| Dedicated large allocations | Requests with `size >= 32 MiB` (`default_dedicated_threshold`) or `> block_size / 2` bypass pooling with a dedicated `VkDeviceMemory` (`is_dedicated = true`) that is freed immediately on destroy. |
| Warm empty-block retention | When a pooled block empties (`tlsf.isEmpty ()`), at most one warm empty block is retained per `(mem_type_index, kind, bda)` pool key to absorb churn; additional empty blocks are unmapped and freed right away. |
| Live telemetry | `gpu.allocatorStats ()` returns `AllocatorStats` (`block_count`, `dedicated_count`, `live_allocations`, `reserved_bytes`, `used_bytes`, `peak_used_bytes`). |

## Generational Resource Stores

GPU handles in Mosaic are compact generational indices stored in `/mem/SlotMap 'C` tables so stale handles fail safely instead of corrupting driver state:

- **`BufferStore` (`mosaic/src/gpu/buf.tess`):** Pairs `VkBuffer` and its `Allocation` behind bitpacked `RawBuffer` handles (exposed as phantom-typed `Buffer T` handles on `Gpu`). Stale or double-freed handles unwind `'UseAfterFree`.
- **`ImageStore` (`mosaic/src/gpu/image.tess`):** Tracks `VkImage`, `VkImageView`, current `VkImageLayout`, and `Allocation`, writing each new image view into bindless descriptor binding `0` at `dstArrayElement = storage_index`.
- **`SamplerStore` (`mosaic/src/gpu/sampler.tess`):** Deduplicates `SamplerConfig` values using `CanonFloat` (`-0.0` canonicalized to `+0.0`, NaN rejected) and writes each unique sampler once into bindless descriptor binding `1`.

## Multi-World ECS and Shared Linear Memory

`PluginHost` (`mosaic/src/plugin/host.tess`) wraps Layer 2's `/grout/host/WasmHost` to bridge native host systems and sandboxed Wasm32 mods without copying component arrays:

- A Wasmtime shared linear memory `("grout", "ecs")` (starting at 16 pages of 64 KiB and growing up to 1024 pages on demand via `ensureEcsHeadroom`) backs the simulation `World 'C 'C` slab.
- Inside Wasm32 guests, `EcsMem = external "grout"/"ecs" Region` maps directly to that linear memory with `slabBaseAddr () == 0`, allowing zero-copy SoA batch queries (`sdkQuery1`..`sdkQuery4`).
- Inside native builds (`--native` or trusted host code), `NativeHostRunner` discharges `GroutEcsSlab.slabBaseAddr ()` to the host slab's native base pointer so the exact same query code executes directly against host memory.
- Host-only metadata (loaded mods, dependency edges, hooks, asset mounts, and capability policies) lives in a separate `HostMetaWorld`, keeping the simulation `World` pure, serializable, and `/refl`-migratable across live reloads.

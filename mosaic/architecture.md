# Mosaic Engine Architecture & Vulkan Sub-Allocator

This document specifies Mosaic's runtime ownership hierarchy, strict Vulkan 1.3 initialization and teardown order, the pure-Tess O(1) TLSF GPU memory allocator (`mosaic/src/gpu/alloc.tess`), and the zero-copy shared memory bridge between native host code and sandboxed Wasm32 plugins.

---

## 1. Engine Ownership & Lifecycle

`Client` (`mosaic/src/client.tess`) owns every top-level OS and GPU resource in strict dependency order so teardown can never violate Vulkan lifetime rules:

```text
Client
 ├── GlfwRuntime              (vendored GLFW 3.4, dynamic Wayland/X11/Win32/Cocoa/Null)
 ├── Instance                 (Vulkan 1.3 VkInstance + optional VK_EXT_debug_utils messenger)
 ├── Window (pre-init)        (GlfwWindow + VkSurfaceKHR created before device selection)
 ├── Device                   (VkPhysicalDevice selection + Vulkan 1.2/1.3 features + queues)
 ├── Gpu                      (VulkanAllocator + bindless descriptor set + pools + stores)
 │    ├── VulkanAllocator     (pure-Tess TLSF pools + dedicated fallback + persistent map)
 │    ├── BufferStore         (SlotMap generational RawBuffer / typed Buffer T)
 │    ├── ImageStore          (SlotMap generational bindless Image + VkImageView)
 │    └── SamplerStore        (content-deduplicated bindless Sampler cache)
 ├── Window (post-init)       (SwapChain + per-frame acquire/render semaphores)
 └── CommandBuffer[0..1]      (double-buffered primary cmd buffers + per-frame StagingBuffer)
```

### Two-Phase Window Initialization

Selecting a Vulkan physical device with presentation support requires a live `VkSurfaceKHR`, while creating a `SwapChain` requires a logical `VkDevice` and `Gpu`. `Client.init` resolves this cleanly in two phases:

1. `Window.beginPreinit inst config` creates the GLFW window and its `VkSurfaceKHR` (main-thread gated via `/thread/Affinity 'Main`).
2. `Device.init inst surface` scores physical devices (`discrete > integrated > virtual > cpu > other`), validates required Vulkan 1.0/1.2/1.3 features and extensions, creates the logical device, and caches `VkPhysicalDeviceMemoryProperties`, `VkPhysicalDeviceProperties`, `VkPhysicalDeviceVulkan11Properties`, and `VkPhysicalDeviceDescriptorIndexingProperties`.
3. `Gpu.init dev` builds the bindless descriptor pool/layout/set, primary graphics command pool, and heap-pinned pure-Tess `VulkanAllocator`.
4. `Window.finalizePreinit gpu` attaches `Gpu` and creates the initial `SwapChain`.

On `Client.deinit ()`, `gpu.waitDeviceIdle ()` executes first, then resources tear down in exact reverse dependency order (`cmd1` → `cmd0` → `SwapChain` → `VkSurfaceKHR` / `GlfwWindow` → `Gpu` / `VulkanAllocator` → `Device` → `Instance` → `GlfwRuntime`).

---

## 2. Required Vulkan 1.3 Capabilities

`Instance.pickPhysicalDevice` enforces a modern Vulkan 1.3 baseline so shaders and host code avoid legacy compatibility branches:

| Feature / Extension | Requirement | Purpose |
|---|---|---|
| Vulkan 1.0 `samplerAnisotropy`, `shaderInt64` | Required | Anisotropic sampling and 64-bit BDA pointer arithmetic in SPIR-V |
| Vulkan 1.2 `bufferDeviceAddress` | Required | Direct 64-bit GPU pointers (`DevicePtr T`, `DeviceBuf T`) |
| Vulkan 1.2 `descriptorIndexing`, `runtimeDescriptorArray`, `descriptorBindingPartiallyBound`, `descriptorBindingUpdateUnusedWhilePending`, `descriptorBindingSampledImageUpdateAfterBind`, `shaderSampledImageArrayNonUniformIndexing` | Required | Single global bindless image & sampler descriptor set |
| Vulkan 1.2 `scalarBlockLayout` | Required | Exact CPU/GPU struct layout parity without std140 padding hacks |
| Vulkan 1.3 `dynamicRendering` | Required | Render-pass-free dynamic rendering (`vkCmdBeginRendering`) |
| `VK_KHR_storage_buffer_storage_class`, `VK_KHR_variable_pointers` | Required | PhysicalStorageBuffer / variable pointer codegen in SPIR-V 1.6 |
| `VK_KHR_swapchain` | Windowed only | Presentation surfaces (`null` surface skips swapchain for headless tests) |

---

## 3. Pure-Tess Vulkan 1.3 Sub-Allocator (`mosaic/src/gpu/alloc.tess`)

Mosaic drops AMD's C++17 Vulkan Memory Allocator (VMA) completely—eliminating the C++ compiler and `libstdc++` runtime dependency—in favor of a self-contained pure-Tess sub-allocator built in two layers: a target-independent O(1) **TLSF** engine (`TlsfAllocator`) and a Vulkan 1.3 pool manager (`VulkanAllocator`).

### 3.1 O(1) Two-Level Segregated Fit (`TlsfAllocator`)

`TlsfAllocator` manages byte ranges `[0, capacity)` with zero Vulkan dependencies so it can be deterministically verified by unit and randomized stress tests:

- **Granularity & Classes:**
  - `tlsf_min_block_size = 256` bytes (`fl_shift_min = 8`), covering common Vulkan uniform/storage alignment minimums and preventing tiny splinters.
  - `sl_count = 16` second-level linear subdivisions per first-level power-of-two class (`sl_log2 = 4`), bounding worst-case internal fragmentation below **6.25%**.
  - `fl_count = 24` first-level classes (384 total bins), spanning `256 B` up to `2 GiB` per pool block.
- **O(1) Lookup:**
  - `fl_bitmap: U32` and `sl_bitmap: array 24 U32` track non-empty bins.
  - `mappingSearch(size)` rounds `size` up to the next bin boundary so every free block in the selected bin is guaranteed `>= size`.
  - `findSuitable` locates the exact best-fit non-empty bin in constant time using `/bits/clz` and `/bits/ctz`.
- **Index-Based Physical & Free Chains:**
  - Nodes live in a dense `ArrayList 'C TlsfNode` with a `recycled: ArrayList 'C U32` free stack (no per-allocation heap objects or raw pointer aliasing).
  - Each node links both its physical neighbors (`prev_phys`, `next_phys`) and its segregated free-list neighbors (`prev_free`, `next_free`).
- **Arbitrary Power-of-Two Alignment:**
  - Checks the exact-size bin first when the head block's offset already satisfies `align`.
  - Otherwise searches for `req_size + (eff_align - tlsf_min_block_size)`, splits any front alignment padding `[offset, aligned_off)` back into the free bins, and splits any tail remainder `>= 256` bytes back into the free bins.
- **Immediate Coalescing & Invariant Verification:**
  - `free(node_idx)` merges immediately with free physical predecessors and successors before re-inserting into the TLSF bins.
  - `validateInvariants()` verifies physical contiguity, absence of adjacent free blocks, exact byte accounting (`used + free == capacity`), and exact correspondence between `fl_bitmap`/`sl_bitmap` and bin heads.

### 3.2 Vulkan Pool Isolation & Memory Policies (`VulkanAllocator`)

`VulkanAllocator` layers Vulkan 1.3 allocation semantics directly over `TlsfAllocator`:

| Concern | Mosaic Implementation |
|---|---|
| **`bufferImageGranularity`** | Pools are partitioned by `(mem_type_index, ResourceKind, bda)` where `ResourceKind` is `.linear` (`VkBuffer` / linear images) vs. `.optimal` (`VK_IMAGE_TILING_OPTIMAL` images). Linear and optimal resources never share a `VkDeviceMemory` block, guaranteeing Vulkan spec compliance with zero wasted padding. |
| **Memory Type Selection** | `findMemoryType` filters `VkPhysicalDeviceMemoryProperties` by `reqs.memoryTypeBits` and `required_flags`, then scores candidates by `preferred_flags`, preferring pure `DEVICE_LOCAL` (without `HOST_VISIBLE`) for GPU-only resources, `HOST_COHERENT` for host-visible buffers, and larger backing heaps on ties. |
| **Buffer Device Address (BDA)** | Whenever a buffer sets `VK_BUFFER_USAGE_SHADER_DEVICE_ADDRESS_BIT`, its pool key sets `bda = true` and chains `VkMemoryAllocateFlagsInfo` with `VK_MEMORY_ALLOCATE_DEVICE_ADDRESS_BIT` onto `VkMemoryAllocateInfo.pNext`. |
| **Persistent Host Mapping** | Any pooled block or dedicated allocation whose memory type has `VK_MEMORY_PROPERTY_HOST_VISIBLE_BIT` is mapped **once** (`vkMapMemory` for the whole block) on creation and unmapped **once** on `vkFreeMemory`. Sub-allocations receive `mapped_ptr = block.mapped_base + sub.offset` without additional driver calls. |
| **Block Sizing & BAR Protection** | Default blocks are `64 MiB` (device-local) and `16 MiB` (host-visible), clamped to at most `heap_size / 8` (minimum `1 MiB`) so small host-visible BAR heaps are never exhausted by a single block. |
| **Dedicated Large Allocations** | Requests with `size >= default_dedicated_threshold` (`32 MiB`) or `> block_size / 2` allocate a dedicated `VkDeviceMemory` (`is_dedicated = true`) and immediately call `vkFreeMemory` on destroy. |
| **Warm Block Reclamation** | When a pooled block empties (`tlsf.isEmpty ()`), at most **one** warm empty block is retained per `(mem_type_index, kind, bda)` pool key; excess empty blocks are immediately unmapped and freed. |
| **Telemetry (`AllocatorStats`)** | `gpu.allocatorStats ()` reports live `block_count`, `dedicated_count`, `live_allocations`, `reserved_bytes`, `used_bytes`, and `peak_used_bytes`. |

---

## 4. Generational Resource Stores

- **`BufferStore` (`mosaic/src/gpu/buf.tess`):** Stores `VkBuffer` + `Allocation` in a `/mem/SlotMap 'C`, returning bitpacked generational `RawBuffer` handles (wrapped in phantom-typed `Buffer T` handles on `Gpu`). Double-free or stale-handle access unwinds `'UseAfterFree`.
- **`ImageStore` (`mosaic/src/gpu/image.tess`):** Stores `VkImage` + `VkImageView` + tracked `VkImageLayout` + `Allocation` in a `/mem/SlotMap 'C`, automatically writing each image view into bindless descriptor binding `0` at `dstArrayElement = storage_index`.
- **`SamplerStore` (`mosaic/src/gpu/sampler.tess`):** Content-deduplicates `SamplerConfig` using `CanonFloat` (`-0.0` canonicalized to `+0.0`, NaN rejected) and registers each unique sampler once at bindless descriptor binding `1`.

---

## 5. Multi-World ECS & Shared Linear Memory

`PluginHost` (`mosaic/src/plugin/host.tess`) wraps Layer 2's `/grout/host/WasmHost`:

- A Wasmtime shared linear memory `("grout", "ecs")` (default `16..1024` 64 KiB pages, growable on demand via `ensureEcsHeadroom`) backs the primary simulation `World 'C 'C` slab.
- Inside Wasm32 guests, `EcsMem = external "grout"/"ecs" Region` maps directly to that linear memory with `slabBaseAddr () == 0`, enabling zero-copy SoA batch queries (`sdkQuery1`..`sdkQuery4`) with zero marshaling.
- Inside native builds (`--native` or trusted host systems), `NativeHostRunner` discharges `GroutEcsSlab.slabBaseAddr ()` to the host slab's native base pointer so the exact same query code runs natively at zero cost.
- Host-side metadata (loaded mods, dependency edges, hooks, asset mounts, permissions) lives in the separate `HostMetaWorld`, keeping the simulation `World` pure, serializable, and `/refl`-migratable across hot reloads.

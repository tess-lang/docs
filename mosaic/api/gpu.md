# Module `/mosaic/gpu`

Public `/mosaic/gpu` facade exporting Mosaic's pure-Tess Vulkan 1.3 sub-allocator,
bindless GPU context, typed BDA buffers, images, samplers, staging buffers, command
buffers, pipelines, inline shader reflection, swapchain, and `/grout/gfx` backend.

| Item | Kind | Summary |
| --- | --- | --- |
| [`Allocation`](#allocation) | Type | Handle representing one live Vulkan sub-allocation or dedicated `VkDeviceMemory`. |
| [`AllocationInfo`](#allocationinfo) | Type | Public inspection snapshot for a buffer or image allocation. |
| [`AllocatorStats`](#allocatorstats) | Type | Summary telemetry snapshot returned by `VulkanAllocator.stats`. |
| [`BlendMode`](#blendmode) | Type | Color blending preset for graphics pipeline attachments. |
| [`BoundPipeline`](#boundpipeline) | Type | Statically push-constant-typed handle yielded inside `cmd.withPipeline`. |
| [`Buffer`](#buffer) | Type | Typed generational GPU buffer handle storing `len` elements of type `T`. |
| [`BufferAllocResult`](#bufferallocresult) | Type | Result returned by `VulkanAllocator.createBuffer`. |
| [`BufferStore`](#bufferstore) | Type | Generational pool managing GPU buffers backed by `VulkanAllocator`. |
| [`BufferUsage`](#bufferusage) | Type | GPU buffer usage flags. |
| [`CanonFloat`](#canonfloat) | Type | Canonical float bit representation for bitwise hashing. Canonicalizes `-0.0` to `+0.0` and rejects NaN. |
| [`ClearDepthStencil`](#cleardepthstencil) | Type | Depth/stencil clear value. |
| [`ColorAttachment`](#colorattachment) | Type | Color render target paired with explicit load/store operations and clear color for MRT rendering. |
| [`CommandBuffer`](#commandbuffer) | Type |  |
| [`CompareOp`](#compareop) | Type | Depth/stencil comparison operator. |
| [`CullMode`](#cullmode) | Type | Face culling mode for graphics pipelines. |
| [`DepthAttachment`](#depthattachment) | Type | Depth render target paired with explicit load/store operations and clear value for MRT rendering. |
| [`Device`](#device) | Type |  |
| [`DeviceBuf`](#devicebuf) | Type | Typed 64-bit GPU device pointer to an unsized buffer of `T` (BDA vertex/instance/storage array). |
| [`DeviceCandidate`](#devicecandidate) | Type |  |
| [`DevicePtr`](#deviceptr) | Type | Typed 64-bit GPU device pointer to a single value `T` (PhysicalStorageBuffer64 on SPIR-V). |
| [`Format`](#format) | Type | Pixel / attachment format abstraction. |
| [`Gpu`](#gpu) | Type |  |
| [`GraphicsPipelineConfig`](#graphicspipelineconfig) | Type | Explicit Vulkan 1.3 dynamic-rendering graphics pipeline configuration supporting MRT, configurable blending, face culling, and depth testing. |
| [`HotPipeline`](#hotpipeline) | Type | Live mtime-polled hot-reloadable graphics pipeline (`HotPipeline PC`). Watches `.spv` + `.tess-spv.json` via ambient `/fs/FsRead 'C` and `/time/Clock`, keeping the last valid pipeline active if a reload fails. |
| [`Image`](#image) | Type | Generational handle referencing a bindless GPU image slot. |
| [`ImageAllocResult`](#imageallocresult) | Type | Result returned by `VulkanAllocator.createImage`. |
| [`ImageHandle`](#imagehandle) | Type | Strongly-typed bindless sampled-image descriptor index (`U32` layout). |
| [`ImageLayout`](#imagelayout) | Type | GPU image layout abstraction. |
| [`ImageStore`](#imagestore) | Type | Generational pool managing bindless GPU images backed by `VulkanAllocator`. |
| [`ImageUsage`](#imageusage) | Type | GPU image usage flags. |
| [`Instance`](#instance) | Type |  |
| [`LoadOp`](#loadop) | Type | Dynamic-rendering attachment load operation. |
| [`MemoryFlags`](#memoryflags) | Type | GPU memory property flags. |
| [`Pipeline`](#pipeline) | Type | Statically push-constant-typed graphics `Pipeline PC`. Validates `PC`'s exact size, alignment, and `/refl/layoutHash` against `.tess-spv.json`. |
| [`PipelineDimensions`](#pipelinedimensions) | Type |  |
| [`PipelineKind`](#pipelinekind) | Type |  |
| [`PresentContext`](#presentcontext) | Type |  |
| [`PresentState`](#presentstate) | Type |  |
| [`Queue`](#queue) | Type |  |
| [`QueueAllocation`](#queueallocation) | Type |  |
| [`RawBuffer`](#rawbuffer) | Type | Low-level untyped generational GPU buffer handle (used by `BufferStore` and `StagingBuffer`). |
| [`RawPipeline`](#rawpipeline) | Type | Low-level untyped Vulkan graphics pipeline (used internally by `Pipeline PC` and `CommandBuffer`). |
| [`Rect2D`](#rect2d) | Type | 2D integer rectangle for scissor and dynamic rendering regions. |
| [`ReloadStatus`](#reloadstatus) | Type |  |
| [`RenderTarget`](#rendertarget) | Type | Opaque dynamic-rendering color/depth target handle (hides raw `VkImageView`). |
| [`RequiredFeatures`](#requiredfeatures) | Type | Required Vulkan 1.0/1.2/1.3 device features checked during physical device selection. |
| [`ResourceKind`](#resourcekind) | Type | Resource tiling class separated into disjoint pools to satisfy `bufferImageGranularity`. |
| [`RingBuffer`](#ringbuffer) | Type | Generic per-frame BDA ring buffer. |
| [`SampleCount`](#samplecount) | Type | MSAA sample count abstraction. |
| [`Sampler`](#sampler) | Type |  |
| [`SamplerConfig`](#samplerconfig) | Type |  |
| [`SamplerHandle`](#samplerhandle) | Type | Strongly-typed bindless sampler descriptor index (`U32` layout). |
| [`SamplerStore`](#samplerstore) | Type |  |
| [`ShaderManifest`](#shadermanifest) | Type | Parsed and bindless-validated `.tess-spv.json` shader reflection manifest. |
| [`ShaderModule`](#shadermodule) | Type |  |
| [`ShaderProgram`](#shaderprogram) | Type | Loaded multi-stage SPIR-V `ShaderModule` paired with its validated `ShaderManifest`. |
| [`ShaderStageFlags`](#shaderstageflags) | Type | Bitmask of shader stages (e.g. for push constant visibility). |
| [`SliceRingBuffer`](#sliceringbuffer) | Type | Generic per-frame persistently mapped BDA array ring buffer for zero-copy instanced GPU batches. |
| [`StagingBuffer`](#stagingbuffer) | Type |  |
| [`StorageImageHandle`](#storageimagehandle) | Type | Strongly-typed bindless storage-image descriptor index (`U32` layout, binding 2). |
| [`StoreOp`](#storeop) | Type | Dynamic-rendering attachment store operation. |
| [`SwapChain`](#swapchain) | Type |  |
| [`TlsfAllocator`](#tlsfallocator) | Type | Target-independent O(1) Two-Level Segregated Fit (TLSF) block sub-allocator. |
| [`TlsfBlock`](#tlsfblock) | Type | Result returned by `TlsfAllocator.alloc`. |
| [`Viewport`](#viewport) | Type | 2D floating-point viewport for dynamic rendering. |
| [`VulkanAllocator`](#vulkanallocator) | Type | Pure-Tess Vulkan 1.3 sub-allocator managing TLSF memory pools and dedicated allocations. |
| [`VulkanGfxBackend`](#vulkangfxbackend) | Type | Native Vulkan 1.3 backend implementing Layer 2 `/grout/gfx/GroutGfx` and `ShaderPipelineSwapper`. |
| [`default_dedicated_threshold`](#default_dedicated_threshold) | Constant | Allocations at or above this byte size use dedicated `VkDeviceMemory`. |
| [`default_device_block_size`](#default_device_block_size) | Constant | Default device-local memory pool block size (64 MiB). |
| [`default_host_block_size`](#default_host_block_size) | Constant | Default host-visible memory pool block size (16 MiB). |
| [`runGroutGfx`](#rungroutgfx) | Function | Discharge Layer 2 `/grout/gfx/GroutGfx` directly against a live Vulkan 1.3 `VulkanGfxBackend`. |
| [`runVulkanShaderSwapper`](#runvulkanshaderswapper) | Function | Discharge Layer 2 `/grout/reload/ShaderPipelineSwapper 'C` against `VulkanGfxBackend` so Wasm `GuestReloader` inline shader changes hot-swap real Vulkan 1.3 pipelines atomically. |
| [`tlsf_min_block_size`](#tlsf_min_block_size) | Constant | Minimum TLSF block granularity in bytes (`256 = 2^8`). |

## Types

### `Allocation`

```tess
Allocation = Allocation
```

Handle representing one live Vulkan sub-allocation or dedicated `VkDeviceMemory`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.memory` | `opt ptr 'C VkDeviceMemory_T` | Backing `VkDeviceMemory` handle bound to the resource. |
| `.offset` | `U64` | Byte offset into `memory`. |
| `.size` | `U64` | Allocated byte size. |
| `.mapped_ptr` | `opt ptr 'C Opaque` | Persistently mapped host pointer (non-null for `HOST_VISIBLE` allocations). |
| `.memory_type_index` | `U32` | Vulkan physical-device memory type index. |
| `.block_index` | `U32` | Pool block index inside `VulkanAllocator` (unused when `is_dedicated` is `true`). |
| `.node_index` | `U32` | TLSF node index inside the owning block (unused when `is_dedicated` is `true`). |
| `.is_dedicated` | `Bool` | `true` when backed by a dedicated `VkDeviceMemory` allocation. |

### `AllocationInfo`

```tess
AllocationInfo = AllocationInfo
```

Public inspection snapshot for a buffer or image allocation.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.memory` | `opt ptr 'C VkDeviceMemory_T` | Backing `VkDeviceMemory` handle. |
| `.offset` | `U64` | Byte offset within `memory`. |
| `.size` | `U64` | Allocated byte size. |
| `.mapped_ptr` | `opt ptr 'C Opaque` | Persistently mapped host pointer, or `null` for device-only allocations. |
| `.memory_type_index` | `U32` | Vulkan physical-device memory type index. |
| `.is_dedicated` | `Bool` | `true` when backed by a dedicated `VkDeviceMemory`. |

### `AllocatorStats`

```tess
AllocatorStats = AllocatorStats
```

Summary telemetry snapshot returned by `VulkanAllocator.stats`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.block_count` | `U32` | Number of currently allocated pooled `VkDeviceMemory` blocks. |
| `.dedicated_count` | `U32` | Number of currently live dedicated `VkDeviceMemory` allocations. |
| `.live_allocations` | `U32` | Total live buffer + image allocations (pooled + dedicated). |
| `.reserved_bytes` | `U64` | Total bytes allocated from Vulkan (`vkAllocateMemory`). |
| `.used_bytes` | `U64` | Total bytes currently occupied by live sub-allocations and dedicated allocations. |
| `.peak_used_bytes` | `U64` | High-water mark of `used_bytes` since allocator creation. |

### `BlendMode`

```tess
BlendMode = BlendMode
```

Color blending preset for graphics pipeline attachments.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.none` |  |  |
| `.premultiplied` |  |  |
| `.alpha` |  |  |
| `.additive` |  |  |

### `BoundPipeline`

```tess
BoundPipeline : fun PC: Type -> Type
```

Statically push-constant-typed handle yielded inside `cmd.withPipeline`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.cmd_handle` | `opt ptr 'C VkCommandBuffer_T` |  |
| `.pipeline` | `ptr 'C RawPipeline` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `pushConstants` | `fun self: BoundPipeline PC, data: PC -> () with [/host/Interop, /ctrl/Err, /mem/Read 'C]` |  |
| `draw` | `fun self: BoundPipeline PC, vertex_count: U32, instance_count: U32, first_vertex: U32, first_instance: U32 -> () with [/host/Interop]` |  |
| `dispatch` | `fun self: BoundPipeline PC, group_x: U32, group_y: U32, group_z: U32 -> () with [/host/Interop]` |  |

### `Buffer`

```tess
Buffer : fun T: Type -> Type
```

Typed generational GPU buffer handle storing `len` elements of type `T`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.raw` | `RawBuffer` |  |
| `.len` | `U32` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `index` | `fun self: Buffer T -> U32` | Return the underlying storage index. |
| `gen` | `fun self: Buffer T -> U32` | Return the underlying generation counter. |
| `count` | `fun self: Buffer T -> U32` | Return the element count. |
| `byteSize` | `fun self: Buffer T -> U32` | Return the total byte size of the buffer. |

### `BufferAllocResult`

```tess
BufferAllocResult = BufferAllocResult
```

Result returned by `VulkanAllocator.createBuffer`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.buffer` | `opt ptr 'C VkBuffer_T` | Created and memory-bound `VkBuffer` handle. |
| `.alloc` | `Allocation` | Allocation handle passed back to `VulkanAllocator.destroyBuffer`. |

### `BufferStore`

```tess
BufferStore = newtype struct { .device: opt ptr 'C VkDevice_T = null, .allocator: opt ptr 'C VulkanAllocator = null, .pool: SlotMap 'C struct { .size: U32 = 0, .state: struct { .handle: opt ptr 'C VkBuffer_T = null, .allocation: Allocation = Allocation { .memory: null, .offset: 0, .size: 0, .mapped_ptr: null, .memory_type_index: 0, .block_index: 0, .node_index: 0, .is_dedicated: false } } = struct { .handle: opt ptr 'C VkBuffer_T = null, .allocation: Allocation = Allocation { .memory: null, .offset: 0, .size: 0, .mapped_ptr: null, .memory_type_index: 0, .block_index: 0, .node_index: 0, .is_dedicated: false } } { .handle: null, .allocation: Allocation { .memory: null, .offset: 0, .size: 0, .mapped_ptr: null, .memory_type_index: 0, .block_index: 0, .node_index: 0, .is_dedicated: false } } } = SlotMap 'C struct { .size: U32 = 0, .state: struct { .handle: opt ptr 'C VkBuffer_T = null, .allocation: Allocation = Allocation { .memory: null, .offset: 0, .size: 0, .mapped_ptr: null, .memory_type_index: 0, .block_index: 0, .node_index: 0, .is_dedicated: false } } = struct { .handle: opt ptr 'C VkBuffer_T = null, .allocation: Allocation = Allocation { .memory: null, .offset: 0, .size: 0, .mapped_ptr: null, .memory_type_index: 0, .block_index: 0, .node_index: 0, .is_dedicated: false } } { .handle: null, .allocation: Allocation { .memory: null, .offset: 0, .size: 0, .mapped_ptr: null, .memory_type_index: 0, .block_index: 0, .node_index: 0, .is_dedicated: false } } } { .slots: ArrayList 'C struct { .generation: U32 = 0, .alive: Bool = false, .value: struct { .size: U32 = 0, .state: struct { .handle: opt ptr 'C VkBuffer_T = null, .allocation: Allocation = Allocation { .memory: null, .offset: 0, .size: 0, .mapped_ptr: null, .memory_type_index: 0, .block_index: 0, .node_index: 0, .is_dedicated: false } } = struct { .handle: opt ptr 'C VkBuffer_T = null, .allocation: Allocation = Allocation { .memory: null, .offset: 0, .size: 0, .mapped_ptr: null, .memory_type_index: 0, .block_index: 0, .node_index: 0, .is_dedicated: false } } { .handle: null, .allocation: Allocation { .memory: null, .offset: 0, .size: 0, .mapped_ptr: null, .memory_type_index: 0, .block_index: 0, .node_index: 0, .is_dedicated: false } } } = undefined } { .data: null, .count: 0, .capacity: 0 }, .freelist: ArrayList 'C U32 { .data: null, .count: 0, .capacity: 0 } } }
```

Generational pool managing GPU buffers backed by `VulkanAllocator`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.device` | `opt ptr 'C VkDevice_T` |  |
| `.allocator` | `opt ptr 'C VulkanAllocator` |  |
| `.pool` | `SlotMap 'C struct { .size: U32 = 0, .state: struct { .handle: opt ptr 'C VkBuffer_T = null, .allocation: Allocation = Allocation { .memory: null, .offset: 0, .size: 0, .mapped_ptr: null, .memory_type_index: 0, .block_index: 0, .node_index: 0, .is_dedicated: false } } = struct { .handle: opt ptr 'C VkBuffer_T = null, .allocation: Allocation = Allocation { .memory: null, .offset: 0, .size: 0, .mapped_ptr: null, .memory_type_index: 0, .block_index: 0, .node_index: 0, .is_dedicated: false } } { .handle: null, .allocation: Allocation { .memory: null, .offset: 0, .size: 0, .mapped_ptr: null, .memory_type_index: 0, .block_index: 0, .node_index: 0, .is_dedicated: false } } }` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun dev: opt ptr 'C VkDevice_T, allocator: ptr 'C VulkanAllocator -> BufferStore` | Initialize a `BufferStore` bound to `dev` and `allocator`. |
| `deinit` | `fun $R: Region, self: ptr R BufferStore -> () with [/host/Interop, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Destroy all remaining live buffers and release the slot pool. |
| `create` | `fun $R: Region, self: ptr R BufferStore, size: U32, usage: U32, mem_flags: U32 -> RawBuffer with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Allocate and bind a GPU buffer of `size` bytes with `usage` and `mem_flags`. |
| `getEntry` | `fun $R: Region, self: ptr R BufferStore, buf: RawBuffer -> struct { .size: U32 = 0, .state: struct { .handle: opt ptr 'C VkBuffer_T = null, .allocation: Allocation = Allocation { .memory: null, .offset: 0, .size: 0, .mapped_ptr: null, .memory_type_index: 0, .block_index: 0, .node_index: 0, .is_dedicated: false } } = struct { .handle: opt ptr 'C VkBuffer_T = null, .allocation: Allocation = Allocation { .memory: null, .offset: 0, .size: 0, .mapped_ptr: null, .memory_type_index: 0, .block_index: 0, .node_index: 0, .is_dedicated: false } } { .handle: null, .allocation: Allocation { .memory: null, .offset: 0, .size: 0, .mapped_ptr: null, .memory_type_index: 0, .block_index: 0, .node_index: 0, .is_dedicated: false } } } with [/ctrl/Err, /mem/Read R, /mem/Read 'C]` | Look up the stored `BufferEntry` for a live `RawBuffer`. |
| `getSize` | `fun $R: Region, self: ptr R BufferStore, buf: RawBuffer -> U32 with [/ctrl/Err, /mem/Read R, /mem/Read 'C]` | Return the requested byte size of `buf`. |
| `getHandle` | `fun $R: Region, self: ptr R BufferStore, buf: RawBuffer -> opt ptr 'C VkBuffer_T with [/ctrl/Err, /mem/Read R, /mem/Read 'C]` | Return the underlying `VkBuffer` handle for `buf`. |
| `getAllocation` | `fun $R: Region, self: ptr R BufferStore, buf: RawBuffer -> Allocation with [/ctrl/Err, /mem/Read R, /mem/Read 'C]` | Return the underlying `Allocation` record for `buf`. |
| `getAllocationInfo` | `fun $R: Region, self: ptr R BufferStore, buf: RawBuffer -> AllocationInfo with [/ctrl/Err, /mem/Read R, /mem/Read 'C]` | Return an `AllocationInfo` inspection snapshot for `buf`. |
| `getMappedPtr` | `fun $R: Region, self: ptr R BufferStore, buf: RawBuffer -> opt ptr 'C Opaque with [/ctrl/Err, /mem/Read R, /mem/Read 'C]` | Return the persistently mapped host pointer for `buf`, or `null` if device-local only. |
| `getAddress` | `fun $R: Region, self: ptr R BufferStore, buf: RawBuffer -> U64 with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read 'C]` | Query the 64-bit Vulkan Buffer Device Address (BDA) of `buf`. |
| `destroy` | `fun $R: Region, self: ptr R BufferStore, buf: RawBuffer -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Destroy `buf` and return its memory to `VulkanAllocator`. |

### `BufferUsage`

```tess
BufferUsage = newtype U32
```

GPU buffer usage flags.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `transfer_src` | `BufferUsage` |  |
| `transfer_dst` | `BufferUsage` |  |
| `shader_device_address` | `BufferUsage` |  |
| `storage` | `BufferUsage` |  |
| `uniform` | `BufferUsage` |  |
| `index` | `BufferUsage` |  |
| `vertex` | `BufferUsage` |  |
| `default_bda` | `BufferUsage` |  |
| `union` | `fun self: BufferUsage, other: BufferUsage -> BufferUsage` |  |
| `has` | `fun self: BufferUsage, flag: BufferUsage -> Bool` |  |
| `toVk` | `fun self: BufferUsage -> U32` |  |

### `CanonFloat`

```tess
CanonFloat = newtype struct { .bits: U32 = 0 }
```

Canonical float bit representation for bitwise hashing.
Canonicalizes `-0.0` to `+0.0` and rejects NaN.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.bits` | `U32` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `zero` | `CanonFloat` |  |
| `fromF32` | `fun f: F32 -> CanonFloat with [/ctrl/Err]` |  |
| `toF32` | `fun self: CanonFloat -> F32` |  |

### `ClearDepthStencil`

```tess
ClearDepthStencil = newtype struct { .depth: F32 = 1.0, .stencil: U32 = 0 }
```

Depth/stencil clear value.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.depth` | `F32` |  |
| `.stencil` | `U32` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `toVk` | `fun self: ClearDepthStencil -> struct { .depth: F32, .stencil: U32 }` |  |

### `ColorAttachment`

```tess
ColorAttachment = ColorAttachment
```

Color render target paired with explicit load/store operations and clear color for MRT rendering.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.target` | `RenderTarget` |  |
| `.load_op` | `LoadOp` |  |
| `.store_op` | `StoreOp` |  |
| `.clear_color` | `vec 4 F32` |  |

### `CommandBuffer`

```tess
CommandBuffer = newtype struct { .gpu: opt ptr 'C Gpu = null, .handle: opt ptr 'C VkCommandBuffer_T = null, .staging: StagingBuffer = StagingBuffer { .managed_buffer: RawBuffer { .storage_index: 0, .generation: 0 }, .mapped_ptr: null, .offset: 0, .capacity: 0 }, .area: opt struct { .offset: struct { .x: I32, .y: I32 }, .extent: struct { .width: U32, .height: U32 } } = null, .pipeline: opt struct { .state: ptr 'C RawPipeline, .push_constant_index: U32 = 0 } = null, .wait_semas: ArrayList 'C (opt ptr 'C VkSemaphore_T) = ArrayList 'C (opt ptr 'C VkSemaphore_T) { .data: null, .count: 0, .capacity: 0 }, .signal_semas: ArrayList 'C (opt ptr 'C VkSemaphore_T) = ArrayList 'C (opt ptr 'C VkSemaphore_T) { .data: null, .count: 0, .capacity: 0 }, .barrier_images: ArrayList 'C Image = ArrayList 'C Image { .data: null, .count: 0, .capacity: 0 }, .barriers: ArrayList 'C struct { .sType: U32, .pNext: opt ptr 'C Opaque, .srcAccessMask: U32, .dstAccessMask: U32, .oldLayout: U32, .newLayout: U32, .srcQueueFamilyIndex: U32, .dstQueueFamilyIndex: U32, .image: opt ptr 'C VkImage_T, .subresourceRange: struct { .aspectMask: U32, .baseMipLevel: U32, .levelCount: U32, .baseArrayLayer: U32, .layerCount: U32 } } = ArrayList 'C struct { .sType: U32, .pNext: opt ptr 'C Opaque, .srcAccessMask: U32, .dstAccessMask: U32, .oldLayout: U32, .newLayout: U32, .srcQueueFamilyIndex: U32, .dstQueueFamilyIndex: U32, .image: opt ptr 'C VkImage_T, .subresourceRange: struct { .aspectMask: U32, .baseMipLevel: U32, .levelCount: U32, .baseArrayLayer: U32, .layerCount: U32 } } { .data: null, .count: 0, .capacity: 0 }, .in_flight_fence: opt ptr 'C VkFence_T = null, .flushed: Bool = false }
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.gpu` | `opt ptr 'C Gpu` |  |
| `.handle` | `opt ptr 'C VkCommandBuffer_T` |  |
| `.staging` | `StagingBuffer` |  |
| `.area` | `opt struct { .offset: struct { .x: I32, .y: I32 }, .extent: struct { .width: U32, .height: U32 } }` |  |
| `.pipeline` | `opt struct { .state: ptr 'C RawPipeline, .push_constant_index: U32 = 0 }` |  |
| `.wait_semas` | `ArrayList 'C (opt ptr 'C VkSemaphore_T)` |  |
| `.signal_semas` | `ArrayList 'C (opt ptr 'C VkSemaphore_T)` |  |
| `.barrier_images` | `ArrayList 'C Image` |  |
| `.barriers` | `ArrayList 'C struct { .sType: U32, .pNext: opt ptr 'C Opaque, .srcAccessMask: U32, .dstAccessMask: U32, .oldLayout: U32, .newLayout: U32, .srcQueueFamilyIndex: U32, .dstQueueFamilyIndex: U32, .image: opt ptr 'C VkImage_T, .subresourceRange: struct { .aspectMask: U32, .baseMipLevel: U32, .levelCount: U32, .baseArrayLayer: U32, .layerCount: U32 } }` |  |
| `.in_flight_fence` | `opt ptr 'C VkFence_T` |  |
| `.flushed` | `Bool` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `initWithCapacity` | `fun $RG: Region, gpu: ptr RG Gpu, staging_capacity: U32 -> CommandBuffer with [/host/Interop, /ctrl/Err, /mem/Read RG, /mem/Write RG, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `init` | `fun $RG: Region, gpu: ptr RG Gpu -> CommandBuffer with [/host/Interop, /ctrl/Err, /mem/Read RG, /mem/Write RG, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `deinit` | `fun $R: Region, self: ptr R CommandBuffer -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `addWaitSemaphore` | `fun $R: Region, self: ptr R CommandBuffer, sema: opt ptr 'C VkSemaphore_T -> () with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `addSignalSemaphore` | `fun $R: Region, self: ptr R CommandBuffer, sema: opt ptr 'C VkSemaphore_T -> () with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `hasQueuedBarrier` | `fun $R: Region, self: ptr R CommandBuffer, img: Image -> Bool with [/mem/Read R, /mem/Read 'C]` |  |
| `queueImageBarrier` | `fun $R: Region, self: ptr R CommandBuffer, img: Image, $Rb: Region, barrier: ptr Rb struct { .sType: U32, .pNext: opt ptr 'C Opaque, .srcAccessMask: U32, .dstAccessMask: U32, .oldLayout: U32, .newLayout: U32, .srcQueueFamilyIndex: U32, .dstQueueFamilyIndex: U32, .image: opt ptr 'C VkImage_T, .subresourceRange: struct { .aspectMask: U32, .baseMipLevel: U32, .levelCount: U32, .baseArrayLayer: U32, .layerCount: U32 } } -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rb, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `reset` | `fun $R: Region, self: ptr R CommandBuffer -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read 'C]` |  |
| `flush` | `fun $R: Region, self: ptr R CommandBuffer -> () with [/host/Interop, /mem/Read R, /mem/Write R]` |  |
| `submit` | `fun $R: Region, self: ptr R CommandBuffer -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `setViewport` | `fun $R: Region, self: ptr R CommandBuffer, viewport: Viewport -> () with [/host/Interop, /mem/Read R]` |  |
| `setViewportVk` | `fun $R: Region, self: ptr R CommandBuffer, viewport: struct { .x: F32, .y: F32, .width: F32, .height: F32, .minDepth: F32, .maxDepth: F32 } -> () with [/host/Interop, /mem/Read R]` |  |
| `setViewports` | `fun $R: Region, self: ptr R CommandBuffer, $RV: Region, viewports: ptr RV slice struct { .x: F32, .y: F32, .width: F32, .height: F32, .minDepth: F32, .maxDepth: F32 } -> () with [/host/Interop, /mem/Read R, /mem/Read RV]` |  |
| `setScissor` | `fun $R: Region, self: ptr R CommandBuffer, scissor: Rect2D -> () with [/host/Interop, /mem/Read R]` |  |
| `setScissorVk` | `fun $R: Region, self: ptr R CommandBuffer, scissor: struct { .offset: struct { .x: I32, .y: I32 }, .extent: struct { .width: U32, .height: U32 } } -> () with [/host/Interop, /mem/Read R]` |  |
| `setViewportAndScissor` | `fun $R: Region, self: ptr R CommandBuffer, extent: vec 2 U32 -> () with [/host/Interop, /mem/Read R]` |  |
| `setScissors` | `fun $R: Region, self: ptr R CommandBuffer, $RS: Region, scissors: ptr RS slice struct { .offset: struct { .x: I32, .y: I32 }, .extent: struct { .width: U32, .height: U32 } } -> () with [/host/Interop, /mem/Read R, /mem/Read RS]` |  |
| `transitionImageForRender` | `fun $R: Region, self: ptr R CommandBuffer, image: Image -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read 'C, /mem/Write 'C]` | Transition an offscreen `Image` into color-attachment-optimal layout for dynamic rendering. |
| `transitionDepthForRender` | `fun $R: Region, self: ptr R CommandBuffer, image: Image -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read 'C, /mem/Write 'C]` | Transition a depth `Image` into depth-stencil-attachment-optimal layout (`VK_IMAGE_ASPECT_DEPTH_BIT`). |
| `transitionImageForStorage` | `fun $R: Region, self: ptr R CommandBuffer, image: Image -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read 'C, /mem/Write 'C]` | Transition a color `Image` into `VK_IMAGE_LAYOUT_GENERAL` for compute storage read/write (`binding 2`). |
| `transitionImageForSampled` | `fun $R: Region, self: ptr R CommandBuffer, image: Image -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read 'C, /mem/Write 'C]` | Transition a color `Image` into `VK_IMAGE_LAYOUT_SHADER_READ_ONLY_OPTIMAL` for graphics/compute sampling (`binding 0`). |
| `transitionImageLayoutRange` | `fun $R: Region, self: ptr R CommandBuffer, image: opt ptr 'C VkImage_T, old_layout: U32, new_layout: U32, src_stage: U32, src_access: U32, dst_stage: U32, dst_access: U32, level_count: U32 -> () with [/host/Interop, /mem/Read R]` |  |
| `transitionImageLayout` | `fun $R: Region, self: ptr R CommandBuffer, image: opt ptr 'C VkImage_T, old_layout: U32, new_layout: U32, src_stage: U32, src_access: U32, dst_stage: U32, dst_access: U32 -> () with [/host/Interop, /mem/Read R]` |  |
| `beginRendering` | `fun $R: Region, self: ptr R CommandBuffer, color_view: opt ptr 'C VkImageView_T, depth_view: opt ptr 'C VkImageView_T, area: struct { .offset: struct { .x: I32, .y: I32 }, .extent: struct { .width: U32, .height: U32 } }, clear_color: opt vec 4 F32, clear_depth_stencil: opt struct { .depth: F32, .stencil: U32 } -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R]` |  |
| `endRendering` | `fun $R: Region, self: ptr R CommandBuffer -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R]` |  |
| `withRendering` | `fun $R: Region, self: ptr R CommandBuffer, target: RenderTarget, clear_color: opt vec 4 F32, $Rest: Row, body: (fun -> () with [/ctrl/Err, ...Rest]) -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read 'C, ...Rest]` | Scoped `defer`-backed dynamic rendering block over an opaque `RenderTarget`. |
| `withRenderingDepth` | `fun $R: Region, self: ptr R CommandBuffer, target: RenderTarget, depth_target: RenderTarget, clear_color: opt vec 4 F32, clear_depth: opt ClearDepthStencil, $Rest: Row, body: (fun -> () with [/ctrl/Err, ...Rest]) -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read 'C, ...Rest]` | Scoped `defer`-backed 3D dynamic rendering block over color and `D32_SFLOAT` depth targets. |
| `beginRenderingMrt` | `fun $R: Region, self: ptr R CommandBuffer, $RC: Region, color_attachments: ptr RC slice ColorAttachment, depth_attachment: opt DepthAttachment, area: struct { .offset: struct { .x: I32, .y: I32 }, .extent: struct { .width: U32, .height: U32 } } -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read RC, /mem/Write R]` | Begin a dynamic rendering pass with 0..8 color attachments and optional depth target, each specifying its own `LoadOp`, `StoreOp`, and clear value. |
| `withRenderingMrt` | `fun $R: Region, self: ptr R CommandBuffer, $RC: Region, color_attachments: ptr RC slice ColorAttachment, depth_attachment: opt DepthAttachment, $Rest: Row, body: (fun -> () with [/ctrl/Err, ...Rest]) -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read RC, /mem/Write R, /mem/Read 'C, ...Rest]` | Scoped `defer`-backed multi-render-target (MRT) dynamic rendering block with per-attachment `LoadOp`/`StoreOp`. |
| `getOffset` | `fun $R: Region, self: ptr R CommandBuffer -> vec 2 I32 with [/ctrl/Err, /mem/Read R]` |  |
| `getSize` | `fun $R: Region, self: ptr R CommandBuffer -> vec 2 U32 with [/ctrl/Err, /mem/Read R]` |  |
| `bindRawPipeline` | `fun $R: Region, self: ptr R CommandBuffer, $RP: Region, pipeline: ptr RP RawPipeline -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read RP, /mem/Write R, /mem/Read 'C]` |  |
| `drawIndexed` | `fun $R: Region, self: ptr R CommandBuffer, index_count: U32, instance_count: U32, first_index: U32, vertex_offset: I32, first_instance: U32 -> () with [/host/Interop, /ctrl/Err, /mem/Read R]` | Issue an indexed instanced draw call on the active bound graphics pipeline. |
| `dispatch` | `fun $R: Region, self: ptr R CommandBuffer, group_x: U32, group_y: U32, group_z: U32 -> () with [/host/Interop, /ctrl/Err, /mem/Read R]` | Dispatch compute workgroups on the active bound compute pipeline. |
| `unbindRawPipeline` | `fun $R: Region, self: ptr R CommandBuffer, $RP: Region, pipeline: ptr RP RawPipeline -> () with [/ctrl/Err, /mem/Read R, /mem/Write R]` |  |
| `withPipeline` | `fun $R: Region, self: ptr R CommandBuffer, $RP: Region, $PC: Type, pipeline: ptr RP (Pipeline PC), $Rest: Row, body: (fun BoundPipeline PC -> () with [/ctrl/Err, ...Rest]) -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read RP, /mem/Write R, /mem/Read 'C, ...Rest]` | Scoped `defer`-backed typed pipeline binding yielding a statically push-constant-typed `BoundPipeline PC`. |
| `pushConstantsRaw` | `fun $R: Region, self: ptr R CommandBuffer, $RD: Region, $T: Type, data: ptr RD T -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read RD, /mem/Write R, /mem/Read 'C]` |  |
| `draw` | `fun $R: Region, self: ptr R CommandBuffer, vertex_count: U32, instance_count: U32, first_vertex: U32, first_instance: U32 -> () with [/host/Interop, /ctrl/Err, /mem/Read R]` |  |
| `syncImageMipRegion` | `fun $R: Region, self: ptr R CommandBuffer, image: Image, mip_level: U32, $RB: Region, bytes: str RB, dest_pos: vec 2 U32, dest_dims: vec 2 U32 -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read RB, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `syncImageMip` | `fun $R: Region, self: ptr R CommandBuffer, image: Image, mip_level: U32, $RB: Region, bytes: str RB, dest_dims: vec 2 U32 -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read RB, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `syncImageRegion` | `fun $R: Region, self: ptr R CommandBuffer, image: Image, $RB: Region, bytes: str RB, dest_pos: vec 2 U32, dest_dims: vec 2 U32 -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read RB, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `syncImage` | `fun $R: Region, self: ptr R CommandBuffer, image: Image, $RB: Region, bytes: str RB -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read RB, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `syncRawBufferRegion` | `fun $R: Region, self: ptr R CommandBuffer, buf: RawBuffer, dst_offset: U64, $RB: Region, bytes: str RB -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read RB, /mem/Read 'C, /mem/Write 'C]` |  |
| `syncRawBuffer` | `fun $R: Region, self: ptr R CommandBuffer, buf: RawBuffer, $RB: Region, bytes: str RB -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read RB, /mem/Write R, /mem/Read 'C, /mem/Write 'C]` |  |
| `uploadBufferRegion` | `fun $R: Region, self: ptr R CommandBuffer, $T: Type, buf: Buffer T, first_elem: U32, $RS: Region, items: ptr RS slice T -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read RS, /mem/Read 'C, /mem/Write 'C]` | Type-safe upload of a slice of `T` into a typed `Buffer T` at element offset `first_elem`. |
| `uploadBuffer` | `fun $R: Region, self: ptr R CommandBuffer, $T: Type, buf: Buffer T, $RS: Region, items: ptr RS slice T -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read RS, /mem/Read 'C, /mem/Write 'C]` | Type-safe upload of a slice of `T` into a typed `Buffer T` starting at index 0. |

### `CompareOp`

```tess
CompareOp = CompareOp
```

Depth/stencil comparison operator.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.never` |  |  |
| `.less` |  |  |
| `.equal` |  |  |
| `.less_or_equal` |  |  |
| `.greater` |  |  |
| `.not_equal` |  |  |
| `.greater_or_equal` |  |  |
| `.always` |  |  |

### `CullMode`

```tess
CullMode = CullMode
```

Face culling mode for graphics pipelines.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.none` |  |  |
| `.front` |  |  |
| `.back` |  |  |

### `DepthAttachment`

```tess
DepthAttachment = DepthAttachment
```

Depth render target paired with explicit load/store operations and clear value for MRT rendering.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.target` | `RenderTarget` |  |
| `.load_op` | `LoadOp` |  |
| `.store_op` | `StoreOp` |  |
| `.clear_depth` | `ClearDepthStencil` |  |

### `Device`

```tess
Device = newtype struct { .inst: opt ptr 'C Instance = null, .pdev: opt ptr 'C VkPhysicalDevice_T = null, .props: struct { .apiVersion: U32, .driverVersion: U32, .vendorID: U32, .deviceID: U32, .deviceType: U32, .deviceName: array 256 U8, .pipelineCacheUUID: array 16 U8, .limits: struct { .maxImageDimension1D: U32, .maxImageDimension2D: U32, .maxImageDimension3D: U32, .maxImageDimensionCube: U32, .maxImageArrayLayers: U32, .maxTexelBufferElements: U32, .maxUniformBufferRange: U32, .maxStorageBufferRange: U32, .maxPushConstantsSize: U32, .maxMemoryAllocationCount: U32, .maxSamplerAllocationCount: U32, .bufferImageGranularity: U64, .sparseAddressSpaceSize: U64, .maxBoundDescriptorSets: U32, .maxPerStageDescriptorSamplers: U32, .maxPerStageDescriptorUniformBuffers: U32, .maxPerStageDescriptorStorageBuffers: U32, .maxPerStageDescriptorSampledImages: U32, .maxPerStageDescriptorStorageImages: U32, .maxPerStageDescriptorInputAttachments: U32, .maxPerStageResources: U32, .maxDescriptorSetSamplers: U32, .maxDescriptorSetUniformBuffers: U32, .maxDescriptorSetUniformBuffersDynamic: U32, .maxDescriptorSetStorageBuffers: U32, .maxDescriptorSetStorageBuffersDynamic: U32, .maxDescriptorSetSampledImages: U32, .maxDescriptorSetStorageImages: U32, .maxDescriptorSetInputAttachments: U32, .maxVertexInputAttributes: U32, .maxVertexInputBindings: U32, .maxVertexInputAttributeOffset: U32, .maxVertexInputBindingStride: U32, .maxVertexOutputComponents: U32, .maxTessellationGenerationLevel: U32, .maxTessellationPatchSize: U32, .maxTessellationControlPerVertexInputComponents: U32, .maxTessellationControlPerVertexOutputComponents: U32, .maxTessellationControlPerPatchOutputComponents: U32, .maxTessellationControlTotalOutputComponents: U32, .maxTessellationEvaluationInputComponents: U32, .maxTessellationEvaluationOutputComponents: U32, .maxGeometryShaderInvocations: U32, .maxGeometryInputComponents: U32, .maxGeometryOutputComponents: U32, .maxGeometryOutputVertices: U32, .maxGeometryTotalOutputComponents: U32, .maxFragmentInputComponents: U32, .maxFragmentOutputAttachments: U32, .maxFragmentDualSrcAttachments: U32, .maxFragmentCombinedOutputResources: U32, .maxComputeSharedMemorySize: U32, .maxComputeWorkGroupCount: array 3 U32, .maxComputeWorkGroupInvocations: U32, .maxComputeWorkGroupSize: array 3 U32, .subPixelPrecisionBits: U32, .subTexelPrecisionBits: U32, .mipmapPrecisionBits: U32, .maxDrawIndexedIndexValue: U32, .maxDrawIndirectCount: U32, .maxSamplerLodBias: F32, .maxSamplerAnisotropy: F32, .maxViewports: U32, .maxViewportDimensions: array 2 U32, .viewportBoundsRange: array 2 F32, .viewportSubPixelBits: U32, .minMemoryMapAlignment: USize, .minTexelBufferOffsetAlignment: U64, .minUniformBufferOffsetAlignment: U64, .minStorageBufferOffsetAlignment: U64, .minTexelOffset: I32, .maxTexelOffset: U32, .minTexelGatherOffset: I32, .maxTexelGatherOffset: U32, .minInterpolationOffset: F32, .maxInterpolationOffset: F32, .subPixelInterpolationOffsetBits: U32, .maxFramebufferWidth: U32, .maxFramebufferHeight: U32, .maxFramebufferLayers: U32, .framebufferColorSampleCounts: U32, .framebufferDepthSampleCounts: U32, .framebufferStencilSampleCounts: U32, .framebufferNoAttachmentsSampleCounts: U32, .maxColorAttachments: U32, .sampledImageColorSampleCounts: U32, .sampledImageIntegerSampleCounts: U32, .sampledImageDepthSampleCounts: U32, .sampledImageStencilSampleCounts: U32, .storageImageSampleCounts: U32, .maxSampleMaskWords: U32, .timestampComputeAndGraphics: U32, .timestampPeriod: F32, .maxClipDistances: U32, .maxCullDistances: U32, .maxCombinedClipAndCullDistances: U32, .discreteQueuePriorities: U32, .pointSizeRange: array 2 F32, .lineWidthRange: array 2 F32, .pointSizeGranularity: F32, .lineWidthGranularity: F32, .strictLines: U32, .standardSampleLocations: U32, .optimalBufferCopyOffsetAlignment: U64, .optimalBufferCopyRowPitchAlignment: U64, .nonCoherentAtomSize: U64 }, .sparseProperties: struct { .residencyStandard2DBlockShape: U32, .residencyStandard2DMultisampleBlockShape: U32, .residencyStandard3DBlockShape: U32, .residencyAlignedMipSize: U32, .residencyNonResidentStrict: U32 } } = undefined, .handle: opt ptr 'C VkDevice_T = null, .mem_props: struct { .memoryTypeCount: U32, .memoryTypes: array 32 struct { .propertyFlags: U32, .heapIndex: U32 }, .memoryHeapCount: U32, .memoryHeaps: array 16 struct { .size: U64, .flags: U32 } } = undefined, .vulkan11_props: struct { .sType: U32, .pNext: opt ptr 'C Opaque, .deviceUUID: array 16 U8, .driverUUID: array 16 U8, .deviceLUID: array 8 U8, .deviceNodeMask: U32, .deviceLUIDValid: U32, .subgroupSize: U32, .subgroupSupportedStages: U32, .subgroupSupportedOperations: U32, .subgroupQuadOperationsInAllStages: U32, .pointClippingBehavior: U32, .maxMultiviewViewCount: U32, .maxMultiviewInstanceIndex: U32, .protectedNoFault: U32, .maxPerSetDescriptors: U32, .maxMemoryAllocationSize: U64 } = undefined, .indexing_props: struct { .sType: U32, .pNext: opt ptr 'C Opaque, .maxUpdateAfterBindDescriptorsInAllPools: U32, .shaderUniformBufferArrayNonUniformIndexingNative: U32, .shaderSampledImageArrayNonUniformIndexingNative: U32, .shaderStorageBufferArrayNonUniformIndexingNative: U32, .shaderStorageImageArrayNonUniformIndexingNative: U32, .shaderInputAttachmentArrayNonUniformIndexingNative: U32, .robustBufferAccessUpdateAfterBind: U32, .quadDivergentImplicitLod: U32, .maxPerStageDescriptorUpdateAfterBindSamplers: U32, .maxPerStageDescriptorUpdateAfterBindUniformBuffers: U32, .maxPerStageDescriptorUpdateAfterBindStorageBuffers: U32, .maxPerStageDescriptorUpdateAfterBindSampledImages: U32, .maxPerStageDescriptorUpdateAfterBindStorageImages: U32, .maxPerStageDescriptorUpdateAfterBindInputAttachments: U32, .maxPerStageUpdateAfterBindResources: U32, .maxDescriptorSetUpdateAfterBindSamplers: U32, .maxDescriptorSetUpdateAfterBindUniformBuffers: U32, .maxDescriptorSetUpdateAfterBindUniformBuffersDynamic: U32, .maxDescriptorSetUpdateAfterBindStorageBuffers: U32, .maxDescriptorSetUpdateAfterBindStorageBuffersDynamic: U32, .maxDescriptorSetUpdateAfterBindSampledImages: U32, .maxDescriptorSetUpdateAfterBindStorageImages: U32, .maxDescriptorSetUpdateAfterBindInputAttachments: U32 } = undefined, .graphics_queue: Queue = Queue { .handle: null, .family: 0 }, .present: opt PresentContext = null }
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.inst` | `opt ptr 'C Instance` |  |
| `.pdev` | `opt ptr 'C VkPhysicalDevice_T` |  |
| `.props` | `struct { .apiVersion: U32, .driverVersion: U32, .vendorID: U32, .deviceID: U32, .deviceType: U32, .deviceName: array 256 U8, .pipelineCacheUUID: array 16 U8, .limits: struct { .maxImageDimension1D: U32, .maxImageDimension2D: U32, .maxImageDimension3D: U32, .maxImageDimensionCube: U32, .maxImageArrayLayers: U32, .maxTexelBufferElements: U32, .maxUniformBufferRange: U32, .maxStorageBufferRange: U32, .maxPushConstantsSize: U32, .maxMemoryAllocationCount: U32, .maxSamplerAllocationCount: U32, .bufferImageGranularity: U64, .sparseAddressSpaceSize: U64, .maxBoundDescriptorSets: U32, .maxPerStageDescriptorSamplers: U32, .maxPerStageDescriptorUniformBuffers: U32, .maxPerStageDescriptorStorageBuffers: U32, .maxPerStageDescriptorSampledImages: U32, .maxPerStageDescriptorStorageImages: U32, .maxPerStageDescriptorInputAttachments: U32, .maxPerStageResources: U32, .maxDescriptorSetSamplers: U32, .maxDescriptorSetUniformBuffers: U32, .maxDescriptorSetUniformBuffersDynamic: U32, .maxDescriptorSetStorageBuffers: U32, .maxDescriptorSetStorageBuffersDynamic: U32, .maxDescriptorSetSampledImages: U32, .maxDescriptorSetStorageImages: U32, .maxDescriptorSetInputAttachments: U32, .maxVertexInputAttributes: U32, .maxVertexInputBindings: U32, .maxVertexInputAttributeOffset: U32, .maxVertexInputBindingStride: U32, .maxVertexOutputComponents: U32, .maxTessellationGenerationLevel: U32, .maxTessellationPatchSize: U32, .maxTessellationControlPerVertexInputComponents: U32, .maxTessellationControlPerVertexOutputComponents: U32, .maxTessellationControlPerPatchOutputComponents: U32, .maxTessellationControlTotalOutputComponents: U32, .maxTessellationEvaluationInputComponents: U32, .maxTessellationEvaluationOutputComponents: U32, .maxGeometryShaderInvocations: U32, .maxGeometryInputComponents: U32, .maxGeometryOutputComponents: U32, .maxGeometryOutputVertices: U32, .maxGeometryTotalOutputComponents: U32, .maxFragmentInputComponents: U32, .maxFragmentOutputAttachments: U32, .maxFragmentDualSrcAttachments: U32, .maxFragmentCombinedOutputResources: U32, .maxComputeSharedMemorySize: U32, .maxComputeWorkGroupCount: array 3 U32, .maxComputeWorkGroupInvocations: U32, .maxComputeWorkGroupSize: array 3 U32, .subPixelPrecisionBits: U32, .subTexelPrecisionBits: U32, .mipmapPrecisionBits: U32, .maxDrawIndexedIndexValue: U32, .maxDrawIndirectCount: U32, .maxSamplerLodBias: F32, .maxSamplerAnisotropy: F32, .maxViewports: U32, .maxViewportDimensions: array 2 U32, .viewportBoundsRange: array 2 F32, .viewportSubPixelBits: U32, .minMemoryMapAlignment: USize, .minTexelBufferOffsetAlignment: U64, .minUniformBufferOffsetAlignment: U64, .minStorageBufferOffsetAlignment: U64, .minTexelOffset: I32, .maxTexelOffset: U32, .minTexelGatherOffset: I32, .maxTexelGatherOffset: U32, .minInterpolationOffset: F32, .maxInterpolationOffset: F32, .subPixelInterpolationOffsetBits: U32, .maxFramebufferWidth: U32, .maxFramebufferHeight: U32, .maxFramebufferLayers: U32, .framebufferColorSampleCounts: U32, .framebufferDepthSampleCounts: U32, .framebufferStencilSampleCounts: U32, .framebufferNoAttachmentsSampleCounts: U32, .maxColorAttachments: U32, .sampledImageColorSampleCounts: U32, .sampledImageIntegerSampleCounts: U32, .sampledImageDepthSampleCounts: U32, .sampledImageStencilSampleCounts: U32, .storageImageSampleCounts: U32, .maxSampleMaskWords: U32, .timestampComputeAndGraphics: U32, .timestampPeriod: F32, .maxClipDistances: U32, .maxCullDistances: U32, .maxCombinedClipAndCullDistances: U32, .discreteQueuePriorities: U32, .pointSizeRange: array 2 F32, .lineWidthRange: array 2 F32, .pointSizeGranularity: F32, .lineWidthGranularity: F32, .strictLines: U32, .standardSampleLocations: U32, .optimalBufferCopyOffsetAlignment: U64, .optimalBufferCopyRowPitchAlignment: U64, .nonCoherentAtomSize: U64 }, .sparseProperties: struct { .residencyStandard2DBlockShape: U32, .residencyStandard2DMultisampleBlockShape: U32, .residencyStandard3DBlockShape: U32, .residencyAlignedMipSize: U32, .residencyNonResidentStrict: U32 } }` |  |
| `.handle` | `opt ptr 'C VkDevice_T` |  |
| `.mem_props` | `struct { .memoryTypeCount: U32, .memoryTypes: array 32 struct { .propertyFlags: U32, .heapIndex: U32 }, .memoryHeapCount: U32, .memoryHeaps: array 16 struct { .size: U64, .flags: U32 } }` |  |
| `.vulkan11_props` | `struct { .sType: U32, .pNext: opt ptr 'C Opaque, .deviceUUID: array 16 U8, .driverUUID: array 16 U8, .deviceLUID: array 8 U8, .deviceNodeMask: U32, .deviceLUIDValid: U32, .subgroupSize: U32, .subgroupSupportedStages: U32, .subgroupSupportedOperations: U32, .subgroupQuadOperationsInAllStages: U32, .pointClippingBehavior: U32, .maxMultiviewViewCount: U32, .maxMultiviewInstanceIndex: U32, .protectedNoFault: U32, .maxPerSetDescriptors: U32, .maxMemoryAllocationSize: U64 }` |  |
| `.indexing_props` | `struct { .sType: U32, .pNext: opt ptr 'C Opaque, .maxUpdateAfterBindDescriptorsInAllPools: U32, .shaderUniformBufferArrayNonUniformIndexingNative: U32, .shaderSampledImageArrayNonUniformIndexingNative: U32, .shaderStorageBufferArrayNonUniformIndexingNative: U32, .shaderStorageImageArrayNonUniformIndexingNative: U32, .shaderInputAttachmentArrayNonUniformIndexingNative: U32, .robustBufferAccessUpdateAfterBind: U32, .quadDivergentImplicitLod: U32, .maxPerStageDescriptorUpdateAfterBindSamplers: U32, .maxPerStageDescriptorUpdateAfterBindUniformBuffers: U32, .maxPerStageDescriptorUpdateAfterBindStorageBuffers: U32, .maxPerStageDescriptorUpdateAfterBindSampledImages: U32, .maxPerStageDescriptorUpdateAfterBindStorageImages: U32, .maxPerStageDescriptorUpdateAfterBindInputAttachments: U32, .maxPerStageUpdateAfterBindResources: U32, .maxDescriptorSetUpdateAfterBindSamplers: U32, .maxDescriptorSetUpdateAfterBindUniformBuffers: U32, .maxDescriptorSetUpdateAfterBindUniformBuffersDynamic: U32, .maxDescriptorSetUpdateAfterBindStorageBuffers: U32, .maxDescriptorSetUpdateAfterBindStorageBuffersDynamic: U32, .maxDescriptorSetUpdateAfterBindSampledImages: U32, .maxDescriptorSetUpdateAfterBindStorageImages: U32, .maxDescriptorSetUpdateAfterBindInputAttachments: U32 }` |  |
| `.graphics_queue` | `Queue` |  |
| `.present` | `opt PresentContext` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun $RI: Region, inst: ptr RI Instance, surface: opt opt ptr 'C VkSurfaceKHR_T -> Device with [/host/Interop, /ctrl/Err, /mem/Read RI, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `deinit` | `fun $R: Region, self: ptr R Device -> () with [/host/Interop, /mem/Read R, /mem/Write R]` |  |
| `waitIdle` | `fun $R: Region, self: ptr R Device -> () with [/host/Interop, /ctrl/Err, /mem/Read R]` |  |
| `nameLen` | `fun $R: Region, self: ptr R Device -> USize with [/host/Interop, /mem/Read R]` |  |

### `DeviceBuf`

```tess
DeviceBuf : fun T: Type -> Type
```

Typed 64-bit GPU device pointer to an unsized buffer of `T` (BDA vertex/instance/storage array).

### `DeviceCandidate`

```tess
DeviceCandidate = DeviceCandidate
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.pdev` | `opt ptr 'C VkPhysicalDevice_T` |  |
| `.props` | `struct { .apiVersion: U32, .driverVersion: U32, .vendorID: U32, .deviceID: U32, .deviceType: U32, .deviceName: array 256 U8, .pipelineCacheUUID: array 16 U8, .limits: struct { .maxImageDimension1D: U32, .maxImageDimension2D: U32, .maxImageDimension3D: U32, .maxImageDimensionCube: U32, .maxImageArrayLayers: U32, .maxTexelBufferElements: U32, .maxUniformBufferRange: U32, .maxStorageBufferRange: U32, .maxPushConstantsSize: U32, .maxMemoryAllocationCount: U32, .maxSamplerAllocationCount: U32, .bufferImageGranularity: U64, .sparseAddressSpaceSize: U64, .maxBoundDescriptorSets: U32, .maxPerStageDescriptorSamplers: U32, .maxPerStageDescriptorUniformBuffers: U32, .maxPerStageDescriptorStorageBuffers: U32, .maxPerStageDescriptorSampledImages: U32, .maxPerStageDescriptorStorageImages: U32, .maxPerStageDescriptorInputAttachments: U32, .maxPerStageResources: U32, .maxDescriptorSetSamplers: U32, .maxDescriptorSetUniformBuffers: U32, .maxDescriptorSetUniformBuffersDynamic: U32, .maxDescriptorSetStorageBuffers: U32, .maxDescriptorSetStorageBuffersDynamic: U32, .maxDescriptorSetSampledImages: U32, .maxDescriptorSetStorageImages: U32, .maxDescriptorSetInputAttachments: U32, .maxVertexInputAttributes: U32, .maxVertexInputBindings: U32, .maxVertexInputAttributeOffset: U32, .maxVertexInputBindingStride: U32, .maxVertexOutputComponents: U32, .maxTessellationGenerationLevel: U32, .maxTessellationPatchSize: U32, .maxTessellationControlPerVertexInputComponents: U32, .maxTessellationControlPerVertexOutputComponents: U32, .maxTessellationControlPerPatchOutputComponents: U32, .maxTessellationControlTotalOutputComponents: U32, .maxTessellationEvaluationInputComponents: U32, .maxTessellationEvaluationOutputComponents: U32, .maxGeometryShaderInvocations: U32, .maxGeometryInputComponents: U32, .maxGeometryOutputComponents: U32, .maxGeometryOutputVertices: U32, .maxGeometryTotalOutputComponents: U32, .maxFragmentInputComponents: U32, .maxFragmentOutputAttachments: U32, .maxFragmentDualSrcAttachments: U32, .maxFragmentCombinedOutputResources: U32, .maxComputeSharedMemorySize: U32, .maxComputeWorkGroupCount: array 3 U32, .maxComputeWorkGroupInvocations: U32, .maxComputeWorkGroupSize: array 3 U32, .subPixelPrecisionBits: U32, .subTexelPrecisionBits: U32, .mipmapPrecisionBits: U32, .maxDrawIndexedIndexValue: U32, .maxDrawIndirectCount: U32, .maxSamplerLodBias: F32, .maxSamplerAnisotropy: F32, .maxViewports: U32, .maxViewportDimensions: array 2 U32, .viewportBoundsRange: array 2 F32, .viewportSubPixelBits: U32, .minMemoryMapAlignment: USize, .minTexelBufferOffsetAlignment: U64, .minUniformBufferOffsetAlignment: U64, .minStorageBufferOffsetAlignment: U64, .minTexelOffset: I32, .maxTexelOffset: U32, .minTexelGatherOffset: I32, .maxTexelGatherOffset: U32, .minInterpolationOffset: F32, .maxInterpolationOffset: F32, .subPixelInterpolationOffsetBits: U32, .maxFramebufferWidth: U32, .maxFramebufferHeight: U32, .maxFramebufferLayers: U32, .framebufferColorSampleCounts: U32, .framebufferDepthSampleCounts: U32, .framebufferStencilSampleCounts: U32, .framebufferNoAttachmentsSampleCounts: U32, .maxColorAttachments: U32, .sampledImageColorSampleCounts: U32, .sampledImageIntegerSampleCounts: U32, .sampledImageDepthSampleCounts: U32, .sampledImageStencilSampleCounts: U32, .storageImageSampleCounts: U32, .maxSampleMaskWords: U32, .timestampComputeAndGraphics: U32, .timestampPeriod: F32, .maxClipDistances: U32, .maxCullDistances: U32, .maxCombinedClipAndCullDistances: U32, .discreteQueuePriorities: U32, .pointSizeRange: array 2 F32, .lineWidthRange: array 2 F32, .pointSizeGranularity: F32, .lineWidthGranularity: F32, .strictLines: U32, .standardSampleLocations: U32, .optimalBufferCopyOffsetAlignment: U64, .optimalBufferCopyRowPitchAlignment: U64, .nonCoherentAtomSize: U64 }, .sparseProperties: struct { .residencyStandard2DBlockShape: U32, .residencyStandard2DMultisampleBlockShape: U32, .residencyStandard3DBlockShape: U32, .residencyAlignedMipSize: U32, .residencyNonResidentStrict: U32 } }` |  |
| `.queues` | `QueueAllocation` |  |

### `DevicePtr`

```tess
DevicePtr : fun T: Type -> Type
```

Typed 64-bit GPU device pointer to a single value `T` (PhysicalStorageBuffer64 on SPIR-V).

### `Format`

```tess
Format = Format
```

Pixel / attachment format abstraction.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.unknown` |  |  |
| `.r8_unorm` |  |  |
| `.r8g8_unorm` |  |  |
| `.r8g8b8a8_unorm` |  |  |
| `.r8g8b8a8_srgb` |  |  |
| `.b8g8r8a8_unorm` |  |  |
| `.b8g8r8a8_srgb` |  |  |
| `.r16g16b16a16_sfloat` |  |  |
| `.r32g32b32a32_sfloat` |  |  |
| `.bc1_rgba_unorm` |  |  |
| `.bc1_rgba_srgb` |  |  |
| `.bc3_unorm` |  |  |
| `.bc3_srgb` |  |  |
| `.bc4_unorm` |  |  |
| `.bc5_unorm` |  |  |
| `.bc7_unorm` |  |  |
| `.bc7_srgb` |  |  |
| `.d32_sfloat` |  |  |
| `.d24_unorm_s8_uint` |  |  |

### `Gpu`

```tess
Gpu = newtype struct { .device: opt ptr 'C Device = null, .allocator: opt ptr 'C VulkanAllocator = null, .max_images: U32 = 0, .max_storage_images: U32 = 0, .max_samplers: U32 = 0, .descriptor_pool: opt ptr 'C VkDescriptorPool_T = null, .descriptor_layout: opt ptr 'C VkDescriptorSetLayout_T = null, .descriptor_set: opt ptr 'C VkDescriptorSet_T = null, .command_pool: opt ptr 'C VkCommandPool_T = null, .buffers: BufferStore = BufferStore { .device: null, .allocator: null, .pool: SlotMap 'C struct { .size: U32 = 0, .state: struct { .handle: opt ptr 'C VkBuffer_T = null, .allocation: Allocation = Allocation { .memory: null, .offset: 0, .size: 0, .mapped_ptr: null, .memory_type_index: 0, .block_index: 0, .node_index: 0, .is_dedicated: false } } = struct { .handle: opt ptr 'C VkBuffer_T = null, .allocation: Allocation = Allocation { .memory: null, .offset: 0, .size: 0, .mapped_ptr: null, .memory_type_index: 0, .block_index: 0, .node_index: 0, .is_dedicated: false } } { .handle: null, .allocation: Allocation { .memory: null, .offset: 0, .size: 0, .mapped_ptr: null, .memory_type_index: 0, .block_index: 0, .node_index: 0, .is_dedicated: false } } } { .slots: ArrayList 'C struct { .generation: U32 = 0, .alive: Bool = false, .value: struct { .size: U32 = 0, .state: struct { .handle: opt ptr 'C VkBuffer_T = null, .allocation: Allocation = Allocation { .memory: null, .offset: 0, .size: 0, .mapped_ptr: null, .memory_type_index: 0, .block_index: 0, .node_index: 0, .is_dedicated: false } } = struct { .handle: opt ptr 'C VkBuffer_T = null, .allocation: Allocation = Allocation { .memory: null, .offset: 0, .size: 0, .mapped_ptr: null, .memory_type_index: 0, .block_index: 0, .node_index: 0, .is_dedicated: false } } { .handle: null, .allocation: Allocation { .memory: null, .offset: 0, .size: 0, .mapped_ptr: null, .memory_type_index: 0, .block_index: 0, .node_index: 0, .is_dedicated: false } } } = undefined } { .data: null, .count: 0, .capacity: 0 }, .freelist: ArrayList 'C U32 { .data: null, .count: 0, .capacity: 0 } } }, .samplers: SamplerStore = SamplerStore { .device: null, .descriptor_set: null, .max_samplers: 0, .by_key: HashMapCustom 'C SamplerKey U32 (fun k: SamplerKey -> U64. do h1 = do x0 = /op/mul_wrap (/op/convert U64 (14695981039346656037 bxor /op/convert U64 (k.bits))) (/op/convert U64 11400714819323198485); x1 = x0 bxor x0 bshr 30; x2 = /op/mul_wrap (/op/convert U64 x1) (/op/convert U64 13787848793156543929); x2 bxor x2 bshr 27; h2 = do x0 = /op/mul_wrap (/op/convert U64 (h1 bxor /op/convert U64 (k.min_lod))) (/op/convert U64 11400714819323198485); x1 = x0 bxor x0 bshr 30; x2 = /op/mul_wrap (/op/convert U64 x1) (/op/convert U64 13787848793156543929); x2 bxor x2 bshr 27; h3 = do x0 = /op/mul_wrap (/op/convert U64 (h2 bxor /op/convert U64 (k.max_lod))) (/op/convert U64 11400714819323198485); x1 = x0 bxor x0 bshr 30; x2 = /op/mul_wrap (/op/convert U64 x1) (/op/convert U64 13787848793156543929); x2 bxor x2 bshr 27; h4 = do x0 = /op/mul_wrap (/op/convert U64 (h3 bxor /op/convert U64 (k.mip_lod_bias))) (/op/convert U64 11400714819323198485); x1 = x0 bxor x0 bshr 30; x2 = /op/mul_wrap (/op/convert U64 x1) (/op/convert U64 13787848793156543929); x2 bxor x2 bshr 27; do x0 = /op/mul_wrap (/op/convert U64 (h4 bxor /op/convert U64 (k.max_anisotropy))) (/op/convert U64 11400714819323198485); x1 = x0 bxor x0 bshr 30; x2 = /op/mul_wrap (/op/convert U64 x1) (/op/convert U64 13787848793156543929); x2 bxor x2 bshr 27) (fun a: SamplerKey, b: SamplerKey -> Bool. if if if if a.bits == b.bits. a.min_lod == b.min_lod else false. a.max_lod == b.max_lod else false. a.mip_lod_bias == b.mip_lod_bias else false. a.max_anisotropy == b.max_anisotropy else false) { .entries: null, .capacity: 0, .count: 0, .used: 0 }, .handles: ArrayList 'C (opt ptr 'C VkSampler_T) { .data: null, .count: 0, .capacity: 0 } }, .images: ImageStore = ImageStore { .device: null, .allocator: null, .descriptor_set: null, .max_images: 0, .max_storage_images: 0, .pool: SlotMap 'C struct { .width: U32 = 0, .height: U32 = 0, .mip_levels: U32 = 1, .format: U32 = 0, .state: struct { .handle: opt ptr 'C VkImage_T = null, .view: opt ptr 'C VkImageView_T = null, .layout: U32 = 0, .allocation: Allocation = Allocation { .memory: null, .offset: 0, .size: 0, .mapped_ptr: null, .memory_type_index: 0, .block_index: 0, .node_index: 0, .is_dedicated: false } } = struct { .handle: opt ptr 'C VkImage_T = null, .view: opt ptr 'C VkImageView_T = null, .layout: U32 = 0, .allocation: Allocation = Allocation { .memory: null, .offset: 0, .size: 0, .mapped_ptr: null, .memory_type_index: 0, .block_index: 0, .node_index: 0, .is_dedicated: false } } { .handle: null, .view: null, .layout: 0, .allocation: Allocation { .memory: null, .offset: 0, .size: 0, .mapped_ptr: null, .memory_type_index: 0, .block_index: 0, .node_index: 0, .is_dedicated: false } } } { .slots: ArrayList 'C struct { .generation: U32 = 0, .alive: Bool = false, .value: struct { .width: U32 = 0, .height: U32 = 0, .mip_levels: U32 = 1, .format: U32 = 0, .state: struct { .handle: opt ptr 'C VkImage_T = null, .view: opt ptr 'C VkImageView_T = null, .layout: U32 = 0, .allocation: Allocation = Allocation { .memory: null, .offset: 0, .size: 0, .mapped_ptr: null, .memory_type_index: 0, .block_index: 0, .node_index: 0, .is_dedicated: false } } = struct { .handle: opt ptr 'C VkImage_T = null, .view: opt ptr 'C VkImageView_T = null, .layout: U32 = 0, .allocation: Allocation = Allocation { .memory: null, .offset: 0, .size: 0, .mapped_ptr: null, .memory_type_index: 0, .block_index: 0, .node_index: 0, .is_dedicated: false } } { .handle: null, .view: null, .layout: 0, .allocation: Allocation { .memory: null, .offset: 0, .size: 0, .mapped_ptr: null, .memory_type_index: 0, .block_index: 0, .node_index: 0, .is_dedicated: false } } } = undefined } { .data: null, .count: 0, .capacity: 0 }, .freelist: ArrayList 'C U32 { .data: null, .count: 0, .capacity: 0 } } } }
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.device` | `opt ptr 'C Device` |  |
| `.allocator` | `opt ptr 'C VulkanAllocator` |  |
| `.max_images` | `U32` |  |
| `.max_storage_images` | `U32` |  |
| `.max_samplers` | `U32` |  |
| `.descriptor_pool` | `opt ptr 'C VkDescriptorPool_T` |  |
| `.descriptor_layout` | `opt ptr 'C VkDescriptorSetLayout_T` |  |
| `.descriptor_set` | `opt ptr 'C VkDescriptorSet_T` |  |
| `.command_pool` | `opt ptr 'C VkCommandPool_T` |  |
| `.buffers` | `BufferStore` |  |
| `.samplers` | `SamplerStore` |  |
| `.images` | `ImageStore` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun $RD: Region, device: ptr RD Device -> Gpu with [/host/Interop, /ctrl/Err, /mem/Read RD, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `deinit` | `fun $R: Region, self: ptr R Gpu -> () with [/host/Interop, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `deviceHandle` | `fun $R: Region, self: ptr R Gpu -> opt ptr 'C VkDevice_T with [/mem/Read R, /mem/Read 'C]` |  |
| `allocatorStats` | `fun $R: Region, self: ptr R Gpu -> AllocatorStats with [/mem/Read R, /mem/Read 'C]` | Return live memory usage and block statistics from the pure-Tess `VulkanAllocator`. |
| `waitDeviceIdle` | `fun $R: Region, self: ptr R Gpu -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read 'C]` |  |
| `createBuffer` | `fun $R: Region, self: ptr R Gpu, T: Type, count: U32 -> Buffer T with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Create a typed device-local BDA buffer holding `count` elements of `T`. |
| `createBufferWith` | `fun $R: Region, self: ptr R Gpu, T: Type, count: U32, usage: BufferUsage, mem_flags: MemoryFlags -> Buffer T with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Create a typed GPU buffer with explicit Tess usage and memory property flags. |
| `destroyBuffer` | `fun $R: Region, self: ptr R Gpu, $T: Type, b: Buffer T -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `bufferPtr` | `fun $R: Region, self: ptr R Gpu, $T: Type, b: Buffer T -> ptr 'Device buffer T with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read 'C]` | Typed 64-bit GPU device buffer pointer (`DeviceBuf T` = `ptr 'Device buffer T`). |
| `bufferSinglePtr` | `fun $R: Region, self: ptr R Gpu, $T: Type, b: Buffer T -> ptr 'Device T with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read 'C]` | Typed 64-bit GPU device pointer to a single `T` (`DevicePtr T` = `ptr 'Device T`). |
| `createRawBuffer` | `fun $R: Region, self: ptr R Gpu, size: U32 -> RawBuffer with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Low-level untyped byte buffer API (retained for staging & internal stores). |
| `createRawBufferAdvanced` | `fun $R: Region, self: ptr R Gpu, size: U32, usage: U32, mem_flags: U32 -> RawBuffer with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `destroyRawBuffer` | `fun $R: Region, self: ptr R Gpu, b: RawBuffer -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `rawBufferAddress` | `fun $R: Region, self: ptr R Gpu, b: RawBuffer -> U64 with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read 'C]` |  |
| `createImage` | `fun $R: Region, self: ptr R Gpu, width: U32, height: U32 -> Image with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `createImageWithMips` | `fun $R: Region, self: ptr R Gpu, width: U32, height: U32, mip_levels: U32, format: Format, usage: ImageUsage, mem_flags: MemoryFlags -> Image with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `createImageWith` | `fun $R: Region, self: ptr R Gpu, width: U32, height: U32, format: Format, usage: ImageUsage, mem_flags: MemoryFlags -> Image with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `createImageAdvanced` | `fun $R: Region, self: ptr R Gpu, width: U32, height: U32, format: U32, usage: U32, mem_flags: U32 -> Image with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `imageRenderTarget` | `fun $R: Region, self: ptr R Gpu, img: Image -> RenderTarget with [/ctrl/Err, /mem/Read R, /mem/Read 'C]` |  |
| `destroyImage` | `fun $R: Region, self: ptr R Gpu, img: Image -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `linearSampler` | `fun $R: Region, self: ptr R Gpu -> Sampler with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `nearestSampler` | `fun $R: Region, self: ptr R Gpu -> Sampler with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `customSampler` | `fun $R: Region, self: ptr R Gpu, cfg: SamplerConfig -> Sampler with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `createStagingBuffer` | `fun $R: Region, self: ptr R Gpu, capacity: U32 -> StagingBuffer with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `createShaderModule` | `fun $R: Region, self: ptr R Gpu, $RB: Region, bytecode: ptr RB slice U32 -> ShaderModule with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read RB, /mem/Read 'C]` |  |
| `createShaderModuleBytes` | `fun $R: Region, self: ptr R Gpu, $RB: Region, bytes: str RB -> ShaderModule with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read RB, /mem/Read 'C]` |  |

### `GraphicsPipelineConfig`

```tess
GraphicsPipelineConfig = newtype struct { .kind: PipelineKind = .p2d, .color_formats: array 8 Format = /op/repeat (array 8 Format) (array 1 Format [.unknown]) 8, .color_format_count: U32 = 0, .depth_format: Format = .unknown, .blend_enable: Bool = true, .blend_mode: BlendMode = .premultiplied, .cull_mode: CullMode = .back, .depth_test_enable: Bool = false, .depth_write_enable: Bool = false, .depth_compare_op: CompareOp = .less, .samples: SampleCount = .s1 }
```

Explicit Vulkan 1.3 dynamic-rendering graphics pipeline configuration supporting MRT,
configurable blending, face culling, and depth testing.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.kind` | `PipelineKind` |  |
| `.color_formats` | `array 8 Format` |  |
| `.color_format_count` | `U32` |  |
| `.depth_format` | `Format` |  |
| `.blend_enable` | `Bool` |  |
| `.blend_mode` | `BlendMode` |  |
| `.cull_mode` | `CullMode` |  |
| `.depth_test_enable` | `Bool` |  |
| `.depth_write_enable` | `Bool` |  |
| `.depth_compare_op` | `CompareOp` |  |
| `.samples` | `SampleCount` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `fromDimensions` | `fun dimensions: PipelineDimensions, format: Format, samples: SampleCount -> GraphicsPipelineConfig` | Construct a legacy single-target config matching `PipelineDimensions`. |
| `mrt` | `fun $RF: Region, color_formats: ptr RF slice Format, depth_format: Format -> GraphicsPipelineConfig with [/ctrl/Err, /mem/Read RF]` | Construct an MRT config from a slice of color attachment formats (up to 8). |

### `HotPipeline`

```tess
HotPipeline : fun PC: Type -> Type
```

Live mtime-polled hot-reloadable graphics pipeline (`HotPipeline PC`).
Watches `.spv` + `.tess-spv.json` via ambient `/fs/FsRead 'C` and `/time/Clock`,
keeping the last valid pipeline active if a reload fails.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.program` | `ShaderProgram` |  |
| `.active` | `Pipeline PC` |  |
| `.spv_path` | `PathBuf` |  |
| `.manifest_path` | `PathBuf` |  |
| `.last_spv_mtime_ns` | `I128` |  |
| `.last_manifest_mtime_ns` | `I128` |  |
| `.check_interval` | `Duration` |  |
| `.last_check` | `Instant` |  |
| `.dimensions` | `PipelineDimensions` |  |
| `.format` | `Format` |  |
| `.samples` | `SampleCount` |  |
| `.reload_count` | `U32` |  |
| `.is_disk_watched` | `Bool` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `fromBlob` | `fun $RG: Region, gpu: ptr RG Gpu, blob: struct { .name: str 'Constant = "", .target: enum [Attr backing U8] { .spirv32 = 0, .spirv64 = 1 } = .spirv32, .spirv: ptr 'Constant slice U32 = (fun R: Region, T: Type -> ptr R slice T. do a = /op/alloc_local 'local USize (/op/convert USize ((fun Type -> Alignment. /op/align_of U) T)); do p = /op/bit_cast (ptr R buffer T) a; (ptr R slice T)[p ..< 0 ..< 0]) 'Constant U32, .stages: ptr 'Constant slice struct { .name: str 'Constant = "", .stage: enum [Attr backing U8] { .vertex = 0, .fragment = 1, .compute = 2 } = .compute, .workgroup_size: array 3 U32 = array 3 U32 [/op/convert U32 1, 1, 1] } = (fun R: Region, T: Type -> ptr R slice T. do a = /op/alloc_local 'local USize (/op/convert USize ((fun Type -> Alignment. /op/align_of U) T)); do p = /op/bit_cast (ptr R buffer T) a; (ptr R slice T)[p ..< 0 ..< 0]) 'Constant struct { .name: str 'Constant = "", .stage: enum [Attr backing U8] { .vertex = 0, .fragment = 1, .compute = 2 } = .compute, .workgroup_size: array 3 U32 = array 3 U32 [/op/convert U32 1, 1, 1] }, .bindings: ptr 'Constant slice struct { .name: str 'Constant = "", .set: U32 = 0, .binding: U32 = 0, .kind: enum [Attr backing U8] { .uniform_buffer = 0, .storage_buffer = 1, .sampled_image = 2, .sampler = 3, .sampled_image_array = 4, .sampler_array = 5, .uniform_constant = 6, .uniform_constant_array = 7, .storage_image = 8, .storage_image_array = 9 } = .uniform_buffer, .runtime_array: Bool = false, .non_writable: Bool = false, .type_name: str 'Constant = "", .size_bytes: U64 = 0, .align_bytes: U64 = 0, .layout_hash: U64 = 0 } = (fun R: Region, T: Type -> ptr R slice T. do a = /op/alloc_local 'local USize (/op/convert USize ((fun Type -> Alignment. /op/align_of U) T)); do p = /op/bit_cast (ptr R buffer T) a; (ptr R slice T)[p ..< 0 ..< 0]) 'Constant struct { .name: str 'Constant = "", .set: U32 = 0, .binding: U32 = 0, .kind: enum [Attr backing U8] { .uniform_buffer = 0, .storage_buffer = 1, .sampled_image = 2, .sampler = 3, .sampled_image_array = 4, .sampler_array = 5, .uniform_constant = 6, .uniform_constant_array = 7, .storage_image = 8, .storage_image_array = 9 } = .uniform_buffer, .runtime_array: Bool = false, .non_writable: Bool = false, .type_name: str 'Constant = "", .size_bytes: U64 = 0, .align_bytes: U64 = 0, .layout_hash: U64 = 0 }, .push_constant: opt struct { .name: str 'Constant = "", .type_name: str 'Constant = "", .offset: U32 = 0, .size_bytes: U32 = 0, .align_bytes: U32 = 0, .layout_hash: U64 = 0 } = null, .manifest_json: str 'Constant = "", .spv_hash: U64 = 0 }, dimensions: PipelineDimensions, format: Format, samples: SampleCount -> HotPipeline PC with [/host/Interop, /ctrl/Err, /mem/Read RG, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `init` | `fun $RG: Region, gpu: ptr RG Gpu, $RP1: Region, spv_path: str RP1, $RP2: Region, manifest_path: str RP2, dimensions: PipelineDimensions, format: Format, samples: SampleCount, check_interval: Duration -> HotPipeline PC with [/host/Interop, /ctrl/Err, /mem/Read RG, /mem/Read RP1, /mem/Read RP2, Alloc 'C, /mem/Read 'C, /mem/Write 'C, Clock, FsRead 'C]` |  |
| `deinit` | `fun $R: Region, self: ptr R (HotPipeline PC), $RG: Region, gpu: ptr RG Gpu -> () with [/host/Interop, /mem/Read R, /mem/Read RG, /mem/Write R, Alloc 'C, /mem/Read 'C]` |  |
| `currentHash` | `fun $R: Region, self: ptr R (HotPipeline PC) -> U64 with [/mem/Read R]` | Return the current active SPIR-V reflection hash. |
| `swapFromBlob` | `fun $R: Region, self: ptr R (HotPipeline PC), $RG: Region, gpu: ptr RG Gpu, blob: struct { .name: str 'Constant = "", .target: enum [Attr backing U8] { .spirv32 = 0, .spirv64 = 1 } = .spirv32, .spirv: ptr 'Constant slice U32 = (fun R: Region, T: Type -> ptr R slice T. do a = /op/alloc_local 'local USize (/op/convert USize ((fun Type -> Alignment. /op/align_of U) T)); do p = /op/bit_cast (ptr R buffer T) a; (ptr R slice T)[p ..< 0 ..< 0]) 'Constant U32, .stages: ptr 'Constant slice struct { .name: str 'Constant = "", .stage: enum [Attr backing U8] { .vertex = 0, .fragment = 1, .compute = 2 } = .compute, .workgroup_size: array 3 U32 = array 3 U32 [/op/convert U32 1, 1, 1] } = (fun R: Region, T: Type -> ptr R slice T. do a = /op/alloc_local 'local USize (/op/convert USize ((fun Type -> Alignment. /op/align_of U) T)); do p = /op/bit_cast (ptr R buffer T) a; (ptr R slice T)[p ..< 0 ..< 0]) 'Constant struct { .name: str 'Constant = "", .stage: enum [Attr backing U8] { .vertex = 0, .fragment = 1, .compute = 2 } = .compute, .workgroup_size: array 3 U32 = array 3 U32 [/op/convert U32 1, 1, 1] }, .bindings: ptr 'Constant slice struct { .name: str 'Constant = "", .set: U32 = 0, .binding: U32 = 0, .kind: enum [Attr backing U8] { .uniform_buffer = 0, .storage_buffer = 1, .sampled_image = 2, .sampler = 3, .sampled_image_array = 4, .sampler_array = 5, .uniform_constant = 6, .uniform_constant_array = 7, .storage_image = 8, .storage_image_array = 9 } = .uniform_buffer, .runtime_array: Bool = false, .non_writable: Bool = false, .type_name: str 'Constant = "", .size_bytes: U64 = 0, .align_bytes: U64 = 0, .layout_hash: U64 = 0 } = (fun R: Region, T: Type -> ptr R slice T. do a = /op/alloc_local 'local USize (/op/convert USize ((fun Type -> Alignment. /op/align_of U) T)); do p = /op/bit_cast (ptr R buffer T) a; (ptr R slice T)[p ..< 0 ..< 0]) 'Constant struct { .name: str 'Constant = "", .set: U32 = 0, .binding: U32 = 0, .kind: enum [Attr backing U8] { .uniform_buffer = 0, .storage_buffer = 1, .sampled_image = 2, .sampler = 3, .sampled_image_array = 4, .sampler_array = 5, .uniform_constant = 6, .uniform_constant_array = 7, .storage_image = 8, .storage_image_array = 9 } = .uniform_buffer, .runtime_array: Bool = false, .non_writable: Bool = false, .type_name: str 'Constant = "", .size_bytes: U64 = 0, .align_bytes: U64 = 0, .layout_hash: U64 = 0 }, .push_constant: opt struct { .name: str 'Constant = "", .type_name: str 'Constant = "", .offset: U32 = 0, .size_bytes: U32 = 0, .align_bytes: U32 = 0, .layout_hash: U64 = 0 } = null, .manifest_json: str 'Constant = "", .spv_hash: U64 = 0 } -> ReloadStatus with [/host/Interop, /mem/Read R, /mem/Read RG, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `swapFromBytes` | `fun $R: Region, self: ptr R (HotPipeline PC), $RG: Region, gpu: ptr RG Gpu, $RS: Region, spv_bytes: str RS, $RJ: Region, manifest_json: str RJ -> ReloadStatus with [/host/Interop, /mem/Read R, /mem/Read RG, /mem/Write R, /mem/Read RS, /mem/Read RJ, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Atomically swap the live pipeline from raw `.spv` + `.tess-spv.json` bytes, rolling back cleanly on error. |
| `swapFromEmbedded` | `fun $R: Region, self: ptr R (HotPipeline PC), $RG: Region, gpu: ptr RG Gpu, $Rw: Region, entry: struct { .name: str Rw, .target: U32 = 0, .spv_hash: U64 = 0, .manifest_json: str Rw, .spv_bytes: str Rw } -> ReloadStatus with [/host/Interop, /mem/Read R, /mem/Read RG, /mem/Write R, /mem/Read Rw, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Atomically swap the live pipeline from a Wasm-embedded `tess.shaders` entry (`spv_hash`-gated). |
| `pollReload` | `fun $R: Region, self: ptr R (HotPipeline PC), $RG: Region, gpu: ptr RG Gpu -> ReloadStatus with [/host/Interop, /mem/Read R, /mem/Read RG, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C, Clock, FsRead 'C]` | Poll `.spv` and `.tess-spv.json` mtimes at `check_interval`; rebuild and swap on change. On any error (partial write, invalid SPIR-V, manifest mismatch), preserves the active pipeline and returns `.failed`. |

### `Image`

```tess
Image = newtype struct [Attr bitpacked true] { .storage_index: U32, .generation: U32 }
```

Generational handle referencing a bindless GPU image slot.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.storage_index` | `U32` |  |
| `.generation` | `U32` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `index` | `fun self: Image -> U32` | Return the slot storage index. |
| `gen` | `fun self: Image -> U32` | Return the slot generation counter. |
| `handle` | `fun self: Image -> ImageHandle` | Convert to a shader-side bindless `ImageHandle` (binding 0). |
| `storageHandle` | `fun self: Image -> StorageImageHandle` | Convert to a shader-side bindless `StorageImageHandle` (binding 2). |

### `ImageAllocResult`

```tess
ImageAllocResult = ImageAllocResult
```

Result returned by `VulkanAllocator.createImage`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.image` | `opt ptr 'C VkImage_T` | Created and memory-bound `VkImage` handle. |
| `.alloc` | `Allocation` | Allocation handle passed back to `VulkanAllocator.destroyImage`. |

### `ImageHandle`

```tess
ImageHandle = newtype U32
```

Strongly-typed bindless sampled-image descriptor index (`U32` layout).

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `fromIndex` | `fun idx: U32 -> ImageHandle` |  |
| `index` | `fun self: ImageHandle -> U32` |  |

### `ImageLayout`

```tess
ImageLayout = ImageLayout
```

GPU image layout abstraction.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.uninitialized` |  |  |
| `.general` |  |  |
| `.color_attachment` |  |  |
| `.depth_stencil_attachment` |  |  |
| `.shader_read_only` |  |  |
| `.transfer_src` |  |  |
| `.transfer_dst` |  |  |
| `.present_src` |  |  |

### `ImageStore`

```tess
ImageStore = newtype struct { .device: opt ptr 'C VkDevice_T = null, .allocator: opt ptr 'C VulkanAllocator = null, .descriptor_set: opt ptr 'C VkDescriptorSet_T = null, .max_images: U32 = 0, .max_storage_images: U32 = 0, .pool: SlotMap 'C struct { .width: U32 = 0, .height: U32 = 0, .mip_levels: U32 = 1, .format: U32 = 0, .state: struct { .handle: opt ptr 'C VkImage_T = null, .view: opt ptr 'C VkImageView_T = null, .layout: U32 = 0, .allocation: Allocation = Allocation { .memory: null, .offset: 0, .size: 0, .mapped_ptr: null, .memory_type_index: 0, .block_index: 0, .node_index: 0, .is_dedicated: false } } = struct { .handle: opt ptr 'C VkImage_T = null, .view: opt ptr 'C VkImageView_T = null, .layout: U32 = 0, .allocation: Allocation = Allocation { .memory: null, .offset: 0, .size: 0, .mapped_ptr: null, .memory_type_index: 0, .block_index: 0, .node_index: 0, .is_dedicated: false } } { .handle: null, .view: null, .layout: 0, .allocation: Allocation { .memory: null, .offset: 0, .size: 0, .mapped_ptr: null, .memory_type_index: 0, .block_index: 0, .node_index: 0, .is_dedicated: false } } } = SlotMap 'C struct { .width: U32 = 0, .height: U32 = 0, .mip_levels: U32 = 1, .format: U32 = 0, .state: struct { .handle: opt ptr 'C VkImage_T = null, .view: opt ptr 'C VkImageView_T = null, .layout: U32 = 0, .allocation: Allocation = Allocation { .memory: null, .offset: 0, .size: 0, .mapped_ptr: null, .memory_type_index: 0, .block_index: 0, .node_index: 0, .is_dedicated: false } } = struct { .handle: opt ptr 'C VkImage_T = null, .view: opt ptr 'C VkImageView_T = null, .layout: U32 = 0, .allocation: Allocation = Allocation { .memory: null, .offset: 0, .size: 0, .mapped_ptr: null, .memory_type_index: 0, .block_index: 0, .node_index: 0, .is_dedicated: false } } { .handle: null, .view: null, .layout: 0, .allocation: Allocation { .memory: null, .offset: 0, .size: 0, .mapped_ptr: null, .memory_type_index: 0, .block_index: 0, .node_index: 0, .is_dedicated: false } } } { .slots: ArrayList 'C struct { .generation: U32 = 0, .alive: Bool = false, .value: struct { .width: U32 = 0, .height: U32 = 0, .mip_levels: U32 = 1, .format: U32 = 0, .state: struct { .handle: opt ptr 'C VkImage_T = null, .view: opt ptr 'C VkImageView_T = null, .layout: U32 = 0, .allocation: Allocation = Allocation { .memory: null, .offset: 0, .size: 0, .mapped_ptr: null, .memory_type_index: 0, .block_index: 0, .node_index: 0, .is_dedicated: false } } = struct { .handle: opt ptr 'C VkImage_T = null, .view: opt ptr 'C VkImageView_T = null, .layout: U32 = 0, .allocation: Allocation = Allocation { .memory: null, .offset: 0, .size: 0, .mapped_ptr: null, .memory_type_index: 0, .block_index: 0, .node_index: 0, .is_dedicated: false } } { .handle: null, .view: null, .layout: 0, .allocation: Allocation { .memory: null, .offset: 0, .size: 0, .mapped_ptr: null, .memory_type_index: 0, .block_index: 0, .node_index: 0, .is_dedicated: false } } } = undefined } { .data: null, .count: 0, .capacity: 0 }, .freelist: ArrayList 'C U32 { .data: null, .count: 0, .capacity: 0 } } }
```

Generational pool managing bindless GPU images backed by `VulkanAllocator`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.device` | `opt ptr 'C VkDevice_T` |  |
| `.allocator` | `opt ptr 'C VulkanAllocator` |  |
| `.descriptor_set` | `opt ptr 'C VkDescriptorSet_T` |  |
| `.max_images` | `U32` |  |
| `.max_storage_images` | `U32` |  |
| `.pool` | `SlotMap 'C struct { .width: U32 = 0, .height: U32 = 0, .mip_levels: U32 = 1, .format: U32 = 0, .state: struct { .handle: opt ptr 'C VkImage_T = null, .view: opt ptr 'C VkImageView_T = null, .layout: U32 = 0, .allocation: Allocation = Allocation { .memory: null, .offset: 0, .size: 0, .mapped_ptr: null, .memory_type_index: 0, .block_index: 0, .node_index: 0, .is_dedicated: false } } = struct { .handle: opt ptr 'C VkImage_T = null, .view: opt ptr 'C VkImageView_T = null, .layout: U32 = 0, .allocation: Allocation = Allocation { .memory: null, .offset: 0, .size: 0, .mapped_ptr: null, .memory_type_index: 0, .block_index: 0, .node_index: 0, .is_dedicated: false } } { .handle: null, .view: null, .layout: 0, .allocation: Allocation { .memory: null, .offset: 0, .size: 0, .mapped_ptr: null, .memory_type_index: 0, .block_index: 0, .node_index: 0, .is_dedicated: false } } }` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun dev: opt ptr 'C VkDevice_T, allocator: ptr 'C VulkanAllocator, desc_set: opt ptr 'C VkDescriptorSet_T, max_imgs: U32, max_storage_imgs: U32 -> ImageStore` | Initialize an `ImageStore` bound to `dev`, `allocator`, and bindless `desc_set`. |
| `deinit` | `fun $R: Region, self: ptr R ImageStore -> () with [/host/Interop, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Destroy all live image views, images, and allocations, then release the slot pool. |
| `createWithMips` | `fun $R: Region, self: ptr R ImageStore, width: U32, height: U32, mip_levels: U32, format: U32, usage: U32, mem_flags: U32 -> Image with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Create an optimal-tiling 2D image with `mip_levels`, image view, and bindless descriptor entry. |
| `create` | `fun $R: Region, self: ptr R ImageStore, width: U32, height: U32, format: U32, usage: U32, mem_flags: U32 -> Image with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Create an optimal-tiling 2D single-mip image, image view, and bindless descriptor entry. |
| `getSlot` | `fun $R: Region, self: ptr R ImageStore, img: Image -> struct { .width: U32 = 0, .height: U32 = 0, .mip_levels: U32 = 1, .format: U32 = 0, .state: struct { .handle: opt ptr 'C VkImage_T = null, .view: opt ptr 'C VkImageView_T = null, .layout: U32 = 0, .allocation: Allocation = Allocation { .memory: null, .offset: 0, .size: 0, .mapped_ptr: null, .memory_type_index: 0, .block_index: 0, .node_index: 0, .is_dedicated: false } } = struct { .handle: opt ptr 'C VkImage_T = null, .view: opt ptr 'C VkImageView_T = null, .layout: U32 = 0, .allocation: Allocation = Allocation { .memory: null, .offset: 0, .size: 0, .mapped_ptr: null, .memory_type_index: 0, .block_index: 0, .node_index: 0, .is_dedicated: false } } { .handle: null, .view: null, .layout: 0, .allocation: Allocation { .memory: null, .offset: 0, .size: 0, .mapped_ptr: null, .memory_type_index: 0, .block_index: 0, .node_index: 0, .is_dedicated: false } } } with [/ctrl/Err, /mem/Read R, /mem/Read 'C]` | Look up the stored `ImageEntry` for a live `Image`. |
| `getHandle` | `fun $R: Region, self: ptr R ImageStore, img: Image -> opt ptr 'C VkImage_T with [/ctrl/Err, /mem/Read R, /mem/Read 'C]` | Return the underlying `VkImage` handle. |
| `getView` | `fun $R: Region, self: ptr R ImageStore, img: Image -> opt ptr 'C VkImageView_T with [/ctrl/Err, /mem/Read R, /mem/Read 'C]` | Return the underlying `VkImageView` handle. |
| `getLayout` | `fun $R: Region, self: ptr R ImageStore, img: Image -> U32 with [/ctrl/Err, /mem/Read R, /mem/Read 'C]` | Return the tracked `VkImageLayout`. |
| `setLayout` | `fun $R: Region, self: ptr R ImageStore, img: Image, new_layout: U32 -> () with [/ctrl/Err, /mem/Read R, /mem/Read 'C, /mem/Write 'C]` | Update the tracked `VkImageLayout` after a pipeline barrier. |
| `getWidth` | `fun $R: Region, self: ptr R ImageStore, img: Image -> U32 with [/ctrl/Err, /mem/Read R, /mem/Read 'C]` | Return the image width in pixels. |
| `getHeight` | `fun $R: Region, self: ptr R ImageStore, img: Image -> U32 with [/ctrl/Err, /mem/Read R, /mem/Read 'C]` | Return the image height in pixels. |
| `getRenderTarget` | `fun $R: Region, self: ptr R ImageStore, img: Image -> RenderTarget with [/ctrl/Err, /mem/Read R, /mem/Read 'C]` | Build an opaque `RenderTarget` wrapping `img`'s view, extent, and format. |
| `destroy` | `fun $R: Region, self: ptr R ImageStore, img: Image -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Destroy `img`'s view, `VkImage`, and backing allocation. |

### `ImageUsage`

```tess
ImageUsage = newtype U32
```

GPU image usage flags.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `transfer_src` | `ImageUsage` |  |
| `transfer_dst` | `ImageUsage` |  |
| `sampled` | `ImageUsage` |  |
| `storage` | `ImageUsage` |  |
| `color_attachment` | `ImageUsage` |  |
| `depth_stencil_attachment` | `ImageUsage` |  |
| `default_sampled` | `ImageUsage` |  |
| `union` | `fun self: ImageUsage, other: ImageUsage -> ImageUsage` |  |
| `has` | `fun self: ImageUsage, flag: ImageUsage -> Bool` |  |
| `toVk` | `fun self: ImageUsage -> U32` |  |

### `Instance`

```tess
Instance = newtype struct { .handle: opt ptr 'C VkInstance_T = null, .debug_messenger: opt ptr 'C VkDebugUtilsMessengerEXT_T = null, .pfn_destroy_debug_messenger: opt ptr 'C (fun opt ptr 'C VkInstance_T, opt ptr 'C VkDebugUtilsMessengerEXT_T, opt ptr 'C struct { .pUserData: opt ptr 'C Opaque, .pfnAllocation: opt ptr 'C (fun opt ptr 'C Opaque, USize, USize, U32 -> opt ptr 'C Opaque with [/host/Interop]), .pfnReallocation: opt ptr 'C (fun opt ptr 'C Opaque, opt ptr 'C Opaque, USize, USize, U32 -> opt ptr 'C Opaque with [/host/Interop]), .pfnFree: opt ptr 'C (fun opt ptr 'C Opaque, opt ptr 'C Opaque -> () with [/host/Interop]), .pfnInternalAllocation: opt ptr 'C (fun opt ptr 'C Opaque, USize, U32, U32 -> () with [/host/Interop]), .pfnInternalFree: opt ptr 'C (fun opt ptr 'C Opaque, USize, U32, U32 -> () with [/host/Interop]) } -> () with [/host/Interop]) = null, .validation_enabled: Bool = false, .error_counter: opt ptr 'C U32 = null }
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.handle` | `opt ptr 'C VkInstance_T` |  |
| `.debug_messenger` | `opt ptr 'C VkDebugUtilsMessengerEXT_T` |  |
| `.pfn_destroy_debug_messenger` | `opt ptr 'C (fun opt ptr 'C VkInstance_T, opt ptr 'C VkDebugUtilsMessengerEXT_T, opt ptr 'C struct { .pUserData: opt ptr 'C Opaque, .pfnAllocation: opt ptr 'C (fun opt ptr 'C Opaque, USize, USize, U32 -> opt ptr 'C Opaque with [/host/Interop]), .pfnReallocation: opt ptr 'C (fun opt ptr 'C Opaque, opt ptr 'C Opaque, USize, USize, U32 -> opt ptr 'C Opaque with [/host/Interop]), .pfnFree: opt ptr 'C (fun opt ptr 'C Opaque, opt ptr 'C Opaque -> () with [/host/Interop]), .pfnInternalAllocation: opt ptr 'C (fun opt ptr 'C Opaque, USize, U32, U32 -> () with [/host/Interop]), .pfnInternalFree: opt ptr 'C (fun opt ptr 'C Opaque, USize, U32, U32 -> () with [/host/Interop]) } -> () with [/host/Interop])` |  |
| `.validation_enabled` | `Bool` |  |
| `.error_counter` | `opt ptr 'C U32` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun enable_validation: Bool, app_name: str 'Constant, app_version: SemVer, $RE: Region, extra_extensions: ptr RE slice opt ptr 'C buffer [Attr sentinel 0] U8 -> Instance with [/host/Interop, /ctrl/Err, /mem/Read RE, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `deinit` | `fun $R: Region, self: ptr R Instance -> () with [/host/Interop, /mem/Read R, /mem/Write R, Alloc 'C]` |  |
| `validationErrors` | `fun $R: Region, self: ptr R Instance -> U32 with [/mem/Read R, /mem/Read 'C]` |  |
| `checkFeatureSupport` | `fun $R: Region, self: ptr R Instance, pdev: opt ptr 'C VkPhysicalDevice_T, req: RequiredFeatures -> Bool with [/host/Interop]` |  |
| `checkExtensionSupport` | `fun $R: Region, self: ptr R Instance, pdev: opt ptr 'C VkPhysicalDevice_T, $RE: Region, required_exts: ptr RE slice opt ptr 'C buffer [Attr sentinel 0] U8 -> Bool with [/host/Interop, /ctrl/Err, /mem/Read RE, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `checkSurfaceSupport` | `fun $R: Region, self: ptr R Instance, pdev: opt ptr 'C VkPhysicalDevice_T, surface: opt ptr 'C VkSurfaceKHR_T -> Bool with [/host/Interop, /ctrl/Err]` |  |
| `allocateQueues` | `fun $R: Region, self: ptr R Instance, pdev: opt ptr 'C VkPhysicalDevice_T, surface: opt opt ptr 'C VkSurfaceKHR_T -> opt QueueAllocation with [/host/Interop, /ctrl/Err, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `pickPhysicalDevice` | `fun $R: Region, self: ptr R Instance, surface: opt opt ptr 'C VkSurfaceKHR_T, required_features: RequiredFeatures, $RE: Region, required_exts: ptr RE slice opt ptr 'C buffer [Attr sentinel 0] U8 -> DeviceCandidate with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read RE, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |

### `LoadOp`

```tess
LoadOp = LoadOp
```

Dynamic-rendering attachment load operation.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.load` |  |  |
| `.clear` |  |  |
| `.dont_care` |  |  |

### `MemoryFlags`

```tess
MemoryFlags = newtype U32
```

GPU memory property flags.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `device_local` | `MemoryFlags` |  |
| `host_visible` | `MemoryFlags` |  |
| `host_coherent` | `MemoryFlags` |  |
| `host_cached` | `MemoryFlags` |  |
| `host_visible_coherent` | `MemoryFlags` |  |
| `union` | `fun self: MemoryFlags, other: MemoryFlags -> MemoryFlags` |  |
| `has` | `fun self: MemoryFlags, flag: MemoryFlags -> Bool` |  |
| `toVk` | `fun self: MemoryFlags -> U32` |  |

### `Pipeline`

```tess
Pipeline : fun PC: Type -> Type
```

Statically push-constant-typed graphics `Pipeline PC`.
Validates `PC`'s exact size, alignment, and `/refl/layoutHash` against `.tess-spv.json`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.raw` | `RawPipeline` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `fromProgramWithConfig` | `fun $RG: Region, gpu: ptr RG Gpu, $RP: Region, program: ptr RP ShaderProgram, $RC: Region, cfg: ptr RC GraphicsPipelineConfig -> Pipeline PC with [/host/Interop, /ctrl/Err, /mem/Read RG, /mem/Read RP, /mem/Read RC, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Build a typed graphics pipeline from a multi-stage `ShaderProgram` and explicit `GraphicsPipelineConfig`. |
| `fromBlobWithConfig` | `fun $RG: Region, gpu: ptr RG Gpu, blob: struct { .name: str 'Constant = "", .target: enum [Attr backing U8] { .spirv32 = 0, .spirv64 = 1 } = .spirv32, .spirv: ptr 'Constant slice U32 = (fun R: Region, T: Type -> ptr R slice T. do a = /op/alloc_local 'local USize (/op/convert USize ((fun Type -> Alignment. /op/align_of U) T)); do p = /op/bit_cast (ptr R buffer T) a; (ptr R slice T)[p ..< 0 ..< 0]) 'Constant U32, .stages: ptr 'Constant slice struct { .name: str 'Constant = "", .stage: enum [Attr backing U8] { .vertex = 0, .fragment = 1, .compute = 2 } = .compute, .workgroup_size: array 3 U32 = array 3 U32 [/op/convert U32 1, 1, 1] } = (fun R: Region, T: Type -> ptr R slice T. do a = /op/alloc_local 'local USize (/op/convert USize ((fun Type -> Alignment. /op/align_of U) T)); do p = /op/bit_cast (ptr R buffer T) a; (ptr R slice T)[p ..< 0 ..< 0]) 'Constant struct { .name: str 'Constant = "", .stage: enum [Attr backing U8] { .vertex = 0, .fragment = 1, .compute = 2 } = .compute, .workgroup_size: array 3 U32 = array 3 U32 [/op/convert U32 1, 1, 1] }, .bindings: ptr 'Constant slice struct { .name: str 'Constant = "", .set: U32 = 0, .binding: U32 = 0, .kind: enum [Attr backing U8] { .uniform_buffer = 0, .storage_buffer = 1, .sampled_image = 2, .sampler = 3, .sampled_image_array = 4, .sampler_array = 5, .uniform_constant = 6, .uniform_constant_array = 7, .storage_image = 8, .storage_image_array = 9 } = .uniform_buffer, .runtime_array: Bool = false, .non_writable: Bool = false, .type_name: str 'Constant = "", .size_bytes: U64 = 0, .align_bytes: U64 = 0, .layout_hash: U64 = 0 } = (fun R: Region, T: Type -> ptr R slice T. do a = /op/alloc_local 'local USize (/op/convert USize ((fun Type -> Alignment. /op/align_of U) T)); do p = /op/bit_cast (ptr R buffer T) a; (ptr R slice T)[p ..< 0 ..< 0]) 'Constant struct { .name: str 'Constant = "", .set: U32 = 0, .binding: U32 = 0, .kind: enum [Attr backing U8] { .uniform_buffer = 0, .storage_buffer = 1, .sampled_image = 2, .sampler = 3, .sampled_image_array = 4, .sampler_array = 5, .uniform_constant = 6, .uniform_constant_array = 7, .storage_image = 8, .storage_image_array = 9 } = .uniform_buffer, .runtime_array: Bool = false, .non_writable: Bool = false, .type_name: str 'Constant = "", .size_bytes: U64 = 0, .align_bytes: U64 = 0, .layout_hash: U64 = 0 }, .push_constant: opt struct { .name: str 'Constant = "", .type_name: str 'Constant = "", .offset: U32 = 0, .size_bytes: U32 = 0, .align_bytes: U32 = 0, .layout_hash: U64 = 0 } = null, .manifest_json: str 'Constant = "", .spv_hash: U64 = 0 }, $RC: Region, cfg: ptr RC GraphicsPipelineConfig -> Pipeline PC with [/host/Interop, /ctrl/Err, /mem/Read RG, /mem/Read RC, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `computeFromProgram` | `fun $RG: Region, gpu: ptr RG Gpu, $RP: Region, program: ptr RP ShaderProgram -> Pipeline PC with [/host/Interop, /ctrl/Err, /mem/Read RG, /mem/Read RP, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Build a typed compute pipeline from a validated `ShaderProgram`. |
| `computeFromBlob` | `fun $RG: Region, gpu: ptr RG Gpu, blob: struct { .name: str 'Constant = "", .target: enum [Attr backing U8] { .spirv32 = 0, .spirv64 = 1 } = .spirv32, .spirv: ptr 'Constant slice U32 = (fun R: Region, T: Type -> ptr R slice T. do a = /op/alloc_local 'local USize (/op/convert USize ((fun Type -> Alignment. /op/align_of U) T)); do p = /op/bit_cast (ptr R buffer T) a; (ptr R slice T)[p ..< 0 ..< 0]) 'Constant U32, .stages: ptr 'Constant slice struct { .name: str 'Constant = "", .stage: enum [Attr backing U8] { .vertex = 0, .fragment = 1, .compute = 2 } = .compute, .workgroup_size: array 3 U32 = array 3 U32 [/op/convert U32 1, 1, 1] } = (fun R: Region, T: Type -> ptr R slice T. do a = /op/alloc_local 'local USize (/op/convert USize ((fun Type -> Alignment. /op/align_of U) T)); do p = /op/bit_cast (ptr R buffer T) a; (ptr R slice T)[p ..< 0 ..< 0]) 'Constant struct { .name: str 'Constant = "", .stage: enum [Attr backing U8] { .vertex = 0, .fragment = 1, .compute = 2 } = .compute, .workgroup_size: array 3 U32 = array 3 U32 [/op/convert U32 1, 1, 1] }, .bindings: ptr 'Constant slice struct { .name: str 'Constant = "", .set: U32 = 0, .binding: U32 = 0, .kind: enum [Attr backing U8] { .uniform_buffer = 0, .storage_buffer = 1, .sampled_image = 2, .sampler = 3, .sampled_image_array = 4, .sampler_array = 5, .uniform_constant = 6, .uniform_constant_array = 7, .storage_image = 8, .storage_image_array = 9 } = .uniform_buffer, .runtime_array: Bool = false, .non_writable: Bool = false, .type_name: str 'Constant = "", .size_bytes: U64 = 0, .align_bytes: U64 = 0, .layout_hash: U64 = 0 } = (fun R: Region, T: Type -> ptr R slice T. do a = /op/alloc_local 'local USize (/op/convert USize ((fun Type -> Alignment. /op/align_of U) T)); do p = /op/bit_cast (ptr R buffer T) a; (ptr R slice T)[p ..< 0 ..< 0]) 'Constant struct { .name: str 'Constant = "", .set: U32 = 0, .binding: U32 = 0, .kind: enum [Attr backing U8] { .uniform_buffer = 0, .storage_buffer = 1, .sampled_image = 2, .sampler = 3, .sampled_image_array = 4, .sampler_array = 5, .uniform_constant = 6, .uniform_constant_array = 7, .storage_image = 8, .storage_image_array = 9 } = .uniform_buffer, .runtime_array: Bool = false, .non_writable: Bool = false, .type_name: str 'Constant = "", .size_bytes: U64 = 0, .align_bytes: U64 = 0, .layout_hash: U64 = 0 }, .push_constant: opt struct { .name: str 'Constant = "", .type_name: str 'Constant = "", .offset: U32 = 0, .size_bytes: U32 = 0, .align_bytes: U32 = 0, .layout_hash: U64 = 0 } = null, .manifest_json: str 'Constant = "", .spv_hash: U64 = 0 } -> Pipeline PC with [/host/Interop, /ctrl/Err, /mem/Read RG, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `fromProgram` | `fun $RG: Region, gpu: ptr RG Gpu, $RP: Region, program: ptr RP ShaderProgram, dimensions: PipelineDimensions, format: Format, samples: SampleCount -> Pipeline PC with [/host/Interop, /ctrl/Err, /mem/Read RG, /mem/Read RP, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Build a typed graphics pipeline from a multi-stage `ShaderProgram`, validating stages, push-constant size/align/layout_hash, and deriving ranges automatically. |
| `fromBlob` | `fun $RG: Region, gpu: ptr RG Gpu, blob: struct { .name: str 'Constant = "", .target: enum [Attr backing U8] { .spirv32 = 0, .spirv64 = 1 } = .spirv32, .spirv: ptr 'Constant slice U32 = (fun R: Region, T: Type -> ptr R slice T. do a = /op/alloc_local 'local USize (/op/convert USize ((fun Type -> Alignment. /op/align_of U) T)); do p = /op/bit_cast (ptr R buffer T) a; (ptr R slice T)[p ..< 0 ..< 0]) 'Constant U32, .stages: ptr 'Constant slice struct { .name: str 'Constant = "", .stage: enum [Attr backing U8] { .vertex = 0, .fragment = 1, .compute = 2 } = .compute, .workgroup_size: array 3 U32 = array 3 U32 [/op/convert U32 1, 1, 1] } = (fun R: Region, T: Type -> ptr R slice T. do a = /op/alloc_local 'local USize (/op/convert USize ((fun Type -> Alignment. /op/align_of U) T)); do p = /op/bit_cast (ptr R buffer T) a; (ptr R slice T)[p ..< 0 ..< 0]) 'Constant struct { .name: str 'Constant = "", .stage: enum [Attr backing U8] { .vertex = 0, .fragment = 1, .compute = 2 } = .compute, .workgroup_size: array 3 U32 = array 3 U32 [/op/convert U32 1, 1, 1] }, .bindings: ptr 'Constant slice struct { .name: str 'Constant = "", .set: U32 = 0, .binding: U32 = 0, .kind: enum [Attr backing U8] { .uniform_buffer = 0, .storage_buffer = 1, .sampled_image = 2, .sampler = 3, .sampled_image_array = 4, .sampler_array = 5, .uniform_constant = 6, .uniform_constant_array = 7, .storage_image = 8, .storage_image_array = 9 } = .uniform_buffer, .runtime_array: Bool = false, .non_writable: Bool = false, .type_name: str 'Constant = "", .size_bytes: U64 = 0, .align_bytes: U64 = 0, .layout_hash: U64 = 0 } = (fun R: Region, T: Type -> ptr R slice T. do a = /op/alloc_local 'local USize (/op/convert USize ((fun Type -> Alignment. /op/align_of U) T)); do p = /op/bit_cast (ptr R buffer T) a; (ptr R slice T)[p ..< 0 ..< 0]) 'Constant struct { .name: str 'Constant = "", .set: U32 = 0, .binding: U32 = 0, .kind: enum [Attr backing U8] { .uniform_buffer = 0, .storage_buffer = 1, .sampled_image = 2, .sampler = 3, .sampled_image_array = 4, .sampler_array = 5, .uniform_constant = 6, .uniform_constant_array = 7, .storage_image = 8, .storage_image_array = 9 } = .uniform_buffer, .runtime_array: Bool = false, .non_writable: Bool = false, .type_name: str 'Constant = "", .size_bytes: U64 = 0, .align_bytes: U64 = 0, .layout_hash: U64 = 0 }, .push_constant: opt struct { .name: str 'Constant = "", .type_name: str 'Constant = "", .offset: U32 = 0, .size_bytes: U32 = 0, .align_bytes: U32 = 0, .layout_hash: U64 = 0 } = null, .manifest_json: str 'Constant = "", .spv_hash: U64 = 0 }, dimensions: PipelineDimensions, format: Format, samples: SampleCount -> Pipeline PC with [/host/Interop, /ctrl/Err, /mem/Read RG, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `graphics` | `fun $RG: Region, gpu: ptr RG Gpu, vertex_mod: ShaderModule, fragment_mod: ShaderModule, dimensions: PipelineDimensions, format: Format, samples: SampleCount, pc_stages: ShaderStageFlags -> Pipeline PC with [/host/Interop, /ctrl/Err, /mem/Read RG, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Build a typed graphics pipeline from separate vertex/fragment modules with explicit stage flags. |
| `deinit` | `fun $R: Region, self: ptr R (Pipeline PC), $RG: Region, gpu: ptr RG Gpu -> () with [/host/Interop, /mem/Read R, /mem/Read RG, /mem/Write R, Alloc 'C, /mem/Read 'C]` |  |

### `PipelineDimensions`

```tess
PipelineDimensions = PipelineDimensions
```

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.d2d` |  |  |
| `.d3d` |  |  |
| `.d3d_double_sided` |  |  |

### `PipelineKind`

```tess
PipelineKind = PipelineKind
```

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.p2d` |  |  |
| `.p3d` |  |  |
| `.compute` |  |  |

### `PresentContext`

```tess
PresentContext = PresentContext
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.surface` | `opt ptr 'C VkSurfaceKHR_T` |  |
| `.queue` | `Queue` |  |

### `PresentState`

```tess
PresentState = PresentState
```

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.optimal` |  |  |
| `.suboptimal` |  |  |

### `Queue`

```tess
Queue = Queue
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.handle` | `opt ptr 'C VkQueue_T` |  |
| `.family` | `U32` |  |

### `QueueAllocation`

```tess
QueueAllocation = QueueAllocation
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.graphics_family` | `U32` |  |
| `.present_family` | `opt U32` |  |

### `RawBuffer`

```tess
RawBuffer = newtype struct [Attr bitpacked true] { .storage_index: U32, .generation: U32 }
```

Low-level untyped generational GPU buffer handle (used by `BufferStore` and `StagingBuffer`).

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.storage_index` | `U32` |  |
| `.generation` | `U32` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `index` | `fun self: RawBuffer -> U32` | Return the slot storage index. |
| `gen` | `fun self: RawBuffer -> U32` | Return the slot generation counter. |

### `RawPipeline`

```tess
RawPipeline = newtype struct { .kind: PipelineKind = .p2d, .handle: opt ptr 'C VkPipeline_T = null, .layout: opt ptr 'C VkPipelineLayout_T = null, .push_constants: ArrayList 'C struct { .stageFlags: U32, .offset: U32, .size: U32 } = ArrayList 'C struct { .stageFlags: U32, .offset: U32, .size: U32 } { .data: null, .count: 0, .capacity: 0 } }
```

Low-level untyped Vulkan graphics pipeline (used internally by `Pipeline PC` and `CommandBuffer`).

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.kind` | `PipelineKind` |  |
| `.handle` | `opt ptr 'C VkPipeline_T` |  |
| `.layout` | `opt ptr 'C VkPipelineLayout_T` |  |
| `.push_constants` | `ArrayList 'C struct { .stageFlags: U32, .offset: U32, .size: U32 }` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `graphicsWithConfig` | `fun $RG: Region, gpu: ptr RG Gpu, vertex_mod: ShaderModule, vertex_entry: opt ptr 'C buffer [Attr sentinel 0] U8, fragment_mod: ShaderModule, fragment_entry: opt ptr 'C buffer [Attr sentinel 0] U8, $RC: Region, cfg: ptr RC GraphicsPipelineConfig, $RP: Region, push_constants: ptr RP slice struct { .stageFlags: U32, .offset: U32, .size: U32 } -> RawPipeline with [/host/Interop, /ctrl/Err, /mem/Read RG, /mem/Read RC, /mem/Read RP, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Build a graphics pipeline from explicit `GraphicsPipelineConfig` (supports 0..8 MRT targets, configurable blending, face culling, and depth testing). |
| `graphicsWithEntries` | `fun $RG: Region, gpu: ptr RG Gpu, vertex_mod: ShaderModule, vertex_entry: opt ptr 'C buffer [Attr sentinel 0] U8, fragment_mod: ShaderModule, fragment_entry: opt ptr 'C buffer [Attr sentinel 0] U8, dimensions: PipelineDimensions, format: U32, samples: SampleCount, $RP: Region, push_constants: ptr RP slice struct { .stageFlags: U32, .offset: U32, .size: U32 } -> RawPipeline with [/host/Interop, /ctrl/Err, /mem/Read RG, /mem/Read RP, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `graphics` | `fun $RG: Region, gpu: ptr RG Gpu, vertex_mod: ShaderModule, fragment_mod: ShaderModule, dimensions: PipelineDimensions, format: U32, samples: SampleCount, $RP: Region, push_constants: ptr RP slice struct { .stageFlags: U32, .offset: U32, .size: U32 } -> RawPipeline with [/host/Interop, /ctrl/Err, /mem/Read RG, /mem/Read RP, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `compute` | `fun $RG: Region, gpu: ptr RG Gpu, compute_mod: ShaderModule, compute_entry: opt ptr 'C buffer [Attr sentinel 0] U8, $RP: Region, push_constants: ptr RP slice struct { .stageFlags: U32, .offset: U32, .size: U32 } -> RawPipeline with [/host/Interop, /ctrl/Err, /mem/Read RG, /mem/Read RP, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Create a Vulkan compute pipeline bound to Mosaic's global bindless descriptor set layout. |
| `deinit` | `fun $R: Region, self: ptr R RawPipeline, $RG: Region, gpu: ptr RG Gpu -> () with [/host/Interop, /mem/Read R, /mem/Read RG, /mem/Write R, Alloc 'C, /mem/Read 'C]` |  |
| `getPushConstantRange` | `fun $R: Region, self: ptr R RawPipeline, idx: U32 -> struct { .stageFlags: U32, .offset: U32, .size: U32 } with [/ctrl/Err, /mem/Read R, /mem/Read 'C]` |  |

### `Rect2D`

```tess
Rect2D = newtype struct { .offset: vec 2 I32 = vec 2 I32 [0, 0], .extent: vec 2 U32 = vec 2 U32 [0, 0] }
```

2D integer rectangle for scissor and dynamic rendering regions.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.offset` | `vec 2 I32` |  |
| `.extent` | `vec 2 U32` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `fromExtent` | `fun ext: vec 2 U32 -> Rect2D` |  |
| `toVk` | `fun self: Rect2D -> struct { .offset: struct { .x: I32, .y: I32 }, .extent: struct { .width: U32, .height: U32 } }` |  |

### `ReloadStatus`

```tess
ReloadStatus = ReloadStatus
```

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.unchanged` |  |  |
| `.reloaded` |  |  |
| `.failed` |  |  |

### `RenderTarget`

```tess
RenderTarget = newtype struct { .view: opt ptr 'C VkImageView_T = null, .extent: vec 2 U32 = vec 2 U32 [0, 0], .format: Format = .unknown }
```

Opaque dynamic-rendering color/depth target handle (hides raw `VkImageView`).

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.view` | `opt ptr 'C VkImageView_T` |  |
| `.extent` | `vec 2 U32` |  |
| `.format` | `Format` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `fromVkView` | `fun view: opt ptr 'C VkImageView_T, extent: vec 2 U32, format: Format -> RenderTarget` |  |
| `isValid` | `fun self: RenderTarget -> Bool` |  |

### `RequiredFeatures`

```tess
RequiredFeatures = RequiredFeatures
```

Required Vulkan 1.0/1.2/1.3 device features checked during physical device selection.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.sampler_anisotropy` | `Bool` |  |
| `.shader_int64` | `Bool` |  |
| `.shader_storage_image_read_without_format` | `Bool` |  |
| `.shader_storage_image_write_without_format` | `Bool` |  |
| `.buffer_device_address` | `Bool` |  |
| `.descriptor_indexing` | `Bool` |  |
| `.runtime_descriptor_array` | `Bool` |  |
| `.descriptor_binding_partially_bound` | `Bool` |  |
| `.descriptor_binding_update_unused_while_pending` | `Bool` |  |
| `.descriptor_binding_sampled_image_update_after_bind` | `Bool` |  |
| `.shader_sampled_image_array_non_uniform_indexing` | `Bool` |  |
| `.descriptor_binding_storage_image_update_after_bind` | `Bool` |  |
| `.shader_storage_image_array_non_uniform_indexing` | `Bool` |  |
| `.scalar_block_layout` | `Bool` |  |
| `.dynamic_rendering` | `Bool` |  |

### `ResourceKind`

```tess
ResourceKind = ResourceKind
```

Resource tiling class separated into disjoint pools to satisfy `bufferImageGranularity`.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.linear` | `0` | Linear resources (`VkBuffer` and linear images). |
| `.optimal` | `1` | Non-linear resources (`VK_IMAGE_TILING_OPTIMAL` images). |

### `RingBuffer`

```tess
RingBuffer : fun T: Type -> Type
```

Generic per-frame BDA ring buffer.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.managed_buffer` | `RawBuffer` |  |
| `.base_ptr` | `opt ptr 'C buffer T` |  |
| `.base_device_address` | `U64` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun $RG: Region, gpu: ptr RG Gpu -> RingBuffer T with [/host/Interop, /ctrl/Err, /mem/Read RG, /mem/Write RG, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `deinit` | `fun $R: Region, self: ptr R (RingBuffer T), $RG: Region, gpu: ptr RG Gpu -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read RG, /mem/Write RG, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `getPtr` | `fun $R: Region, self: ptr R (RingBuffer T), frame_id: U32 -> ptr 'C T with [/ctrl/Err, /mem/Read R]` |  |
| `write` | `fun $R: Region, self: ptr R (RingBuffer T), frame_id: U32, value: T -> () with [/ctrl/Err, /mem/Read R, /mem/Write 'C]` |  |
| `getDeviceAddress` | `fun $R: Region, self: ptr R (RingBuffer T), frame_id: U32 -> U64 with [/mem/Read R]` |  |
| `devicePtr` | `fun $R: Region, self: ptr R (RingBuffer T), frame_id: U32 -> ptr 'Device T with [/mem/Read R]` |  |

### `SampleCount`

```tess
SampleCount = SampleCount
```

MSAA sample count abstraction.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.s1` |  |  |
| `.s2` |  |  |
| `.s4` |  |  |
| `.s8` |  |  |
| `.s16` |  |  |

### `Sampler`

```tess
Sampler = newtype struct { .storage_index: U32 }
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.storage_index` | `U32` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `index` | `fun self: Sampler -> U32` |  |
| `handle` | `fun self: Sampler -> SamplerHandle` |  |

### `SamplerConfig`

```tess
SamplerConfig = SamplerConfig
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.unnormalized_coordinates` | `Bool` |  |
| `.mag_filter` | `enum { .nearest, .linear, .cubic }` |  |
| `.min_filter` | `enum { .nearest, .linear, .cubic }` |  |
| `.mipmap_mode` | `enum { .nearest, .linear }` |  |
| `.address_mode_u` | `enum { .repeat, .mirrored_repeat, .clamp_to_edge, .clamp_to_border, .mirror_clamp_to_edge }` |  |
| `.address_mode_v` | `enum { .repeat, .mirrored_repeat, .clamp_to_edge, .clamp_to_border, .mirror_clamp_to_edge }` |  |
| `.address_mode_w` | `enum { .repeat, .mirrored_repeat, .clamp_to_edge, .clamp_to_border, .mirror_clamp_to_edge }` |  |
| `.compare_op` | `enum { .none, .never, .less, .equal, .less_or_equal, .greater, .not_equal, .greater_or_equal, .always }` |  |
| `.border_color` | `enum { .float_transparent_black, .int_transparent_black, .float_opaque_black, .int_opaque_black, .float_opaque_white, .int_opaque_white }` |  |
| `.min_lod` | `F32` |  |
| `.max_lod` | `F32` |  |
| `.mip_lod_bias` | `F32` |  |
| `.max_anisotropy` | `F32` |  |

### `SamplerHandle`

```tess
SamplerHandle = newtype U32
```

Strongly-typed bindless sampler descriptor index (`U32` layout).

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `fromIndex` | `fun idx: U32 -> SamplerHandle` |  |
| `index` | `fun self: SamplerHandle -> U32` |  |

### `SamplerStore`

```tess
SamplerStore = newtype struct { .device: opt ptr 'C VkDevice_T = null, .descriptor_set: opt ptr 'C VkDescriptorSet_T = null, .max_samplers: U32 = 0, .by_key: HashMapCustom 'C SamplerKey U32 ((Hash SamplerKey).hash) ((Hash SamplerKey).eql) = HashMapCustom 'C SamplerKey U32 (fun k: SamplerKey -> U64. do h1 = do x0 = /op/mul_wrap (/op/convert U64 (14695981039346656037 bxor /op/convert U64 (k.bits))) (/op/convert U64 11400714819323198485); x1 = x0 bxor x0 bshr 30; x2 = /op/mul_wrap (/op/convert U64 x1) (/op/convert U64 13787848793156543929); x2 bxor x2 bshr 27; h2 = do x0 = /op/mul_wrap (/op/convert U64 (h1 bxor /op/convert U64 (k.min_lod))) (/op/convert U64 11400714819323198485); x1 = x0 bxor x0 bshr 30; x2 = /op/mul_wrap (/op/convert U64 x1) (/op/convert U64 13787848793156543929); x2 bxor x2 bshr 27; h3 = do x0 = /op/mul_wrap (/op/convert U64 (h2 bxor /op/convert U64 (k.max_lod))) (/op/convert U64 11400714819323198485); x1 = x0 bxor x0 bshr 30; x2 = /op/mul_wrap (/op/convert U64 x1) (/op/convert U64 13787848793156543929); x2 bxor x2 bshr 27; h4 = do x0 = /op/mul_wrap (/op/convert U64 (h3 bxor /op/convert U64 (k.mip_lod_bias))) (/op/convert U64 11400714819323198485); x1 = x0 bxor x0 bshr 30; x2 = /op/mul_wrap (/op/convert U64 x1) (/op/convert U64 13787848793156543929); x2 bxor x2 bshr 27; do x0 = /op/mul_wrap (/op/convert U64 (h4 bxor /op/convert U64 (k.max_anisotropy))) (/op/convert U64 11400714819323198485); x1 = x0 bxor x0 bshr 30; x2 = /op/mul_wrap (/op/convert U64 x1) (/op/convert U64 13787848793156543929); x2 bxor x2 bshr 27) (fun a: SamplerKey, b: SamplerKey -> Bool. if if if if a.bits == b.bits. a.min_lod == b.min_lod else false. a.max_lod == b.max_lod else false. a.mip_lod_bias == b.mip_lod_bias else false. a.max_anisotropy == b.max_anisotropy else false) { .entries: null, .capacity: 0, .count: 0, .used: 0 }, .handles: ArrayList 'C (opt ptr 'C VkSampler_T) = ArrayList 'C (opt ptr 'C VkSampler_T) { .data: null, .count: 0, .capacity: 0 } }
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.device` | `opt ptr 'C VkDevice_T` |  |
| `.descriptor_set` | `opt ptr 'C VkDescriptorSet_T` |  |
| `.max_samplers` | `U32` |  |
| `.by_key` | `HashMapCustom 'C SamplerKey U32 ((Hash SamplerKey).hash) ((Hash SamplerKey).eql)` |  |
| `.handles` | `ArrayList 'C (opt ptr 'C VkSampler_T)` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun dev: opt ptr 'C VkDevice_T, desc_set: opt ptr 'C VkDescriptorSet_T, max_samps: U32 -> SamplerStore` |  |
| `deinit` | `fun $R: Region, self: ptr R SamplerStore -> () with [/host/Interop, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C]` |  |
| `fetch` | `fun $R: Region, self: ptr R SamplerStore, cfg: SamplerConfig -> Sampler with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |

### `ShaderManifest`

```tess
ShaderManifest = newtype struct { .schema_version: U32 = 0, .spv_hash: U64 = 0, .has_vertex: Bool = false, .has_fragment: Bool = false, .has_compute: Bool = false, .vert_entry: ArrayList 'C U8 = ArrayList 'C U8 { .data: null, .count: 0, .capacity: 0 }, .frag_entry: ArrayList 'C U8 = ArrayList 'C U8 { .data: null, .count: 0, .capacity: 0 }, .comp_entry: ArrayList 'C U8 = ArrayList 'C U8 { .data: null, .count: 0, .capacity: 0 }, .has_push_constant: Bool = false, .push_constant_offset: U32 = 0, .push_constant_size: U32 = 0, .push_constant_align: U32 = 0, .push_constant_layout_hash: U64 = 0, .push_constant_stages: ShaderStageFlags = /op/convert ShaderStageFlags 0, .uses_bindless_images: Bool = false, .uses_bindless_samplers: Bool = false, .uses_bindless_storage_images: Bool = false }
```

Parsed and bindless-validated `.tess-spv.json` shader reflection manifest.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.schema_version` | `U32` |  |
| `.spv_hash` | `U64` |  |
| `.has_vertex` | `Bool` |  |
| `.has_fragment` | `Bool` |  |
| `.has_compute` | `Bool` |  |
| `.vert_entry` | `ArrayList 'C U8` |  |
| `.frag_entry` | `ArrayList 'C U8` |  |
| `.comp_entry` | `ArrayList 'C U8` |  |
| `.has_push_constant` | `Bool` |  |
| `.push_constant_offset` | `U32` |  |
| `.push_constant_size` | `U32` |  |
| `.push_constant_align` | `U32` |  |
| `.push_constant_layout_hash` | `U64` |  |
| `.push_constant_stages` | `ShaderStageFlags` |  |
| `.uses_bindless_images` | `Bool` |  |
| `.uses_bindless_samplers` | `Bool` |  |
| `.uses_bindless_storage_images` | `Bool` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $R: Region, self: ptr R ShaderManifest -> () with [/mem/Read R, /mem/Write R, Alloc 'C]` |  |
| `vertEntryCStr` | `fun $R: Region, self: ptr R ShaderManifest -> opt ptr 'C buffer [Attr sentinel 0] U8 with [/ctrl/Err, /mem/Read R]` |  |
| `fragEntryCStr` | `fun $R: Region, self: ptr R ShaderManifest -> opt ptr 'C buffer [Attr sentinel 0] U8 with [/ctrl/Err, /mem/Read R]` |  |
| `compEntryCStr` | `fun $R: Region, self: ptr R ShaderManifest -> opt ptr 'C buffer [Attr sentinel 0] U8 with [/ctrl/Err, /mem/Read R]` |  |
| `parseWithMode` | `fun $RB: Region, json_bytes: str RB, strict_bindless: Bool -> ShaderManifest with [/ctrl/Err, /mem/Read RB, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Parse `.tess-spv.json` bytes with optional strict Mosaic bindless layout validation. |
| `parse` | `fun $RB: Region, json_bytes: str RB -> ShaderManifest with [/ctrl/Err, /mem/Read RB, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Parse and validate `.tess-spv.json` bytes against Mosaic's bindless descriptor layout. |
| `parseLenient` | `fun $RB: Region, json_bytes: str RB -> ShaderManifest with [/ctrl/Err, /mem/Read RB, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Parse `.tess-spv.json` bytes leniently for portable `spirv32` and `spirv64` shaders. |
| `fromBlob` | `fun blob: struct { .name: str 'Constant = "", .target: enum [Attr backing U8] { .spirv32 = 0, .spirv64 = 1 } = .spirv32, .spirv: ptr 'Constant slice U32 = (fun R: Region, T: Type -> ptr R slice T. do a = /op/alloc_local 'local USize (/op/convert USize ((fun Type -> Alignment. /op/align_of U) T)); do p = /op/bit_cast (ptr R buffer T) a; (ptr R slice T)[p ..< 0 ..< 0]) 'Constant U32, .stages: ptr 'Constant slice struct { .name: str 'Constant = "", .stage: enum [Attr backing U8] { .vertex = 0, .fragment = 1, .compute = 2 } = .compute, .workgroup_size: array 3 U32 = array 3 U32 [/op/convert U32 1, 1, 1] } = (fun R: Region, T: Type -> ptr R slice T. do a = /op/alloc_local 'local USize (/op/convert USize ((fun Type -> Alignment. /op/align_of U) T)); do p = /op/bit_cast (ptr R buffer T) a; (ptr R slice T)[p ..< 0 ..< 0]) 'Constant struct { .name: str 'Constant = "", .stage: enum [Attr backing U8] { .vertex = 0, .fragment = 1, .compute = 2 } = .compute, .workgroup_size: array 3 U32 = array 3 U32 [/op/convert U32 1, 1, 1] }, .bindings: ptr 'Constant slice struct { .name: str 'Constant = "", .set: U32 = 0, .binding: U32 = 0, .kind: enum [Attr backing U8] { .uniform_buffer = 0, .storage_buffer = 1, .sampled_image = 2, .sampler = 3, .sampled_image_array = 4, .sampler_array = 5, .uniform_constant = 6, .uniform_constant_array = 7, .storage_image = 8, .storage_image_array = 9 } = .uniform_buffer, .runtime_array: Bool = false, .non_writable: Bool = false, .type_name: str 'Constant = "", .size_bytes: U64 = 0, .align_bytes: U64 = 0, .layout_hash: U64 = 0 } = (fun R: Region, T: Type -> ptr R slice T. do a = /op/alloc_local 'local USize (/op/convert USize ((fun Type -> Alignment. /op/align_of U) T)); do p = /op/bit_cast (ptr R buffer T) a; (ptr R slice T)[p ..< 0 ..< 0]) 'Constant struct { .name: str 'Constant = "", .set: U32 = 0, .binding: U32 = 0, .kind: enum [Attr backing U8] { .uniform_buffer = 0, .storage_buffer = 1, .sampled_image = 2, .sampler = 3, .sampled_image_array = 4, .sampler_array = 5, .uniform_constant = 6, .uniform_constant_array = 7, .storage_image = 8, .storage_image_array = 9 } = .uniform_buffer, .runtime_array: Bool = false, .non_writable: Bool = false, .type_name: str 'Constant = "", .size_bytes: U64 = 0, .align_bytes: U64 = 0, .layout_hash: U64 = 0 }, .push_constant: opt struct { .name: str 'Constant = "", .type_name: str 'Constant = "", .offset: U32 = 0, .size_bytes: U32 = 0, .align_bytes: U32 = 0, .layout_hash: U64 = 0 } = null, .manifest_json: str 'Constant = "", .spv_hash: U64 = 0 } -> ShaderManifest with [/ctrl/Err, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |

### `ShaderModule`

```tess
ShaderModule = newtype struct { .handle: opt ptr 'C VkShaderModule_T = null }
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.handle` | `opt ptr 'C VkShaderModule_T` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun dev: opt ptr 'C VkDevice_T, $R: Region, bytecode: ptr R slice U32 -> ShaderModule with [/host/Interop, /ctrl/Err, /mem/Read R]` |  |
| `initBytes` | `fun dev: opt ptr 'C VkDevice_T, $R: Region, bytes: str R -> ShaderModule with [/host/Interop, /ctrl/Err, /mem/Read R]` |  |
| `deinit` | `fun $R: Region, self: ptr R ShaderModule, dev: opt ptr 'C VkDevice_T -> () with [/host/Interop, /mem/Read R, /mem/Write R]` |  |

### `ShaderProgram`

```tess
ShaderProgram = newtype struct { .module: ShaderModule = ShaderModule { .handle: null }, .manifest: ShaderManifest = ShaderManifest { .schema_version: 0, .spv_hash: 0, .has_vertex: false, .has_fragment: false, .has_compute: false, .vert_entry: ArrayList 'C U8 { .data: null, .count: 0, .capacity: 0 }, .frag_entry: ArrayList 'C U8 { .data: null, .count: 0, .capacity: 0 }, .comp_entry: ArrayList 'C U8 { .data: null, .count: 0, .capacity: 0 }, .has_push_constant: false, .push_constant_offset: 0, .push_constant_size: 0, .push_constant_align: 0, .push_constant_layout_hash: 0, .push_constant_stages: /op/convert ShaderStageFlags 0, .uses_bindless_images: false, .uses_bindless_samplers: false, .uses_bindless_storage_images: false } }
```

Loaded multi-stage SPIR-V `ShaderModule` paired with its validated `ShaderManifest`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.module` | `ShaderModule` |  |
| `.manifest` | `ShaderManifest` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `fromBytes` | `fun $RG: Region, gpu: ptr RG Gpu, $RS: Region, spv_bytes: str RS, $RJ: Region, manifest_json: str RJ -> ShaderProgram with [/host/Interop, /ctrl/Err, /mem/Read RG, /mem/Read RS, /mem/Read RJ, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Create a `ShaderProgram` from in-memory `.spv` bytes and `.tess-spv.json` bytes. |
| `fromBlob` | `fun $RG: Region, gpu: ptr RG Gpu, blob: struct { .name: str 'Constant = "", .target: enum [Attr backing U8] { .spirv32 = 0, .spirv64 = 1 } = .spirv32, .spirv: ptr 'Constant slice U32 = (fun R: Region, T: Type -> ptr R slice T. do a = /op/alloc_local 'local USize (/op/convert USize ((fun Type -> Alignment. /op/align_of U) T)); do p = /op/bit_cast (ptr R buffer T) a; (ptr R slice T)[p ..< 0 ..< 0]) 'Constant U32, .stages: ptr 'Constant slice struct { .name: str 'Constant = "", .stage: enum [Attr backing U8] { .vertex = 0, .fragment = 1, .compute = 2 } = .compute, .workgroup_size: array 3 U32 = array 3 U32 [/op/convert U32 1, 1, 1] } = (fun R: Region, T: Type -> ptr R slice T. do a = /op/alloc_local 'local USize (/op/convert USize ((fun Type -> Alignment. /op/align_of U) T)); do p = /op/bit_cast (ptr R buffer T) a; (ptr R slice T)[p ..< 0 ..< 0]) 'Constant struct { .name: str 'Constant = "", .stage: enum [Attr backing U8] { .vertex = 0, .fragment = 1, .compute = 2 } = .compute, .workgroup_size: array 3 U32 = array 3 U32 [/op/convert U32 1, 1, 1] }, .bindings: ptr 'Constant slice struct { .name: str 'Constant = "", .set: U32 = 0, .binding: U32 = 0, .kind: enum [Attr backing U8] { .uniform_buffer = 0, .storage_buffer = 1, .sampled_image = 2, .sampler = 3, .sampled_image_array = 4, .sampler_array = 5, .uniform_constant = 6, .uniform_constant_array = 7, .storage_image = 8, .storage_image_array = 9 } = .uniform_buffer, .runtime_array: Bool = false, .non_writable: Bool = false, .type_name: str 'Constant = "", .size_bytes: U64 = 0, .align_bytes: U64 = 0, .layout_hash: U64 = 0 } = (fun R: Region, T: Type -> ptr R slice T. do a = /op/alloc_local 'local USize (/op/convert USize ((fun Type -> Alignment. /op/align_of U) T)); do p = /op/bit_cast (ptr R buffer T) a; (ptr R slice T)[p ..< 0 ..< 0]) 'Constant struct { .name: str 'Constant = "", .set: U32 = 0, .binding: U32 = 0, .kind: enum [Attr backing U8] { .uniform_buffer = 0, .storage_buffer = 1, .sampled_image = 2, .sampler = 3, .sampled_image_array = 4, .sampler_array = 5, .uniform_constant = 6, .uniform_constant_array = 7, .storage_image = 8, .storage_image_array = 9 } = .uniform_buffer, .runtime_array: Bool = false, .non_writable: Bool = false, .type_name: str 'Constant = "", .size_bytes: U64 = 0, .align_bytes: U64 = 0, .layout_hash: U64 = 0 }, .push_constant: opt struct { .name: str 'Constant = "", .type_name: str 'Constant = "", .offset: U32 = 0, .size_bytes: U32 = 0, .align_bytes: U32 = 0, .layout_hash: U64 = 0 } = null, .manifest_json: str 'Constant = "", .spv_hash: U64 = 0 } -> ShaderProgram with [/host/Interop, /ctrl/Err, /mem/Read RG, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `fromEmbeddedEntry` | `fun $RG: Region, gpu: ptr RG Gpu, $Rw: Region, entry: struct { .name: str Rw, .target: U32 = 0, .spv_hash: U64 = 0, .manifest_json: str Rw, .spv_bytes: str Rw } -> ShaderProgram with [/host/Interop, /ctrl/Err, /mem/Read RG, /mem/Read Rw, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Create a `ShaderProgram` from an embedded `tess.shaders` Wasm custom section entry. |
| `load` | `fun $RG: Region, gpu: ptr RG Gpu, $RP1: Region, spv_path: str RP1, $RP2: Region, manifest_path: str RP2 -> ShaderProgram with [/host/Interop, /ctrl/Err, /mem/Read RG, /mem/Read RP1, /mem/Read RP2, Alloc 'C, /mem/Read 'C, /mem/Write 'C, FsRead 'C]` | Load a `ShaderProgram` from disk (or `MemoryFs`) via ambient `/fs/FsRead 'C`. |
| `deinit` | `fun $R: Region, self: ptr R ShaderProgram, $RG: Region, gpu: ptr RG Gpu -> () with [/host/Interop, /mem/Read R, /mem/Read RG, /mem/Write R, Alloc 'C, /mem/Read 'C]` |  |

### `ShaderStageFlags`

```tess
ShaderStageFlags = newtype U32
```

Bitmask of shader stages (e.g. for push constant visibility).

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `none` | `ShaderStageFlags` |  |
| `vertex` | `ShaderStageFlags` |  |
| `fragment` | `ShaderStageFlags` |  |
| `compute` | `ShaderStageFlags` |  |
| `all_graphics` | `ShaderStageFlags` |  |
| `union` | `fun self: ShaderStageFlags, other: ShaderStageFlags -> ShaderStageFlags` |  |
| `has` | `fun self: ShaderStageFlags, flag: ShaderStageFlags -> Bool` |  |
| `isEmpty` | `fun self: ShaderStageFlags -> Bool` |  |
| `toVk` | `fun self: ShaderStageFlags -> U32` |  |

### `SliceRingBuffer`

```tess
SliceRingBuffer : fun T: Type -> Type
```

Generic per-frame persistently mapped BDA array ring buffer for zero-copy instanced GPU batches.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.managed_buffer` | `RawBuffer` |  |
| `.base_ptr` | `opt ptr 'C buffer T` |  |
| `.base_device_address` | `U64` |  |
| `.cap_per_frame` | `U32` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun $RG: Region, gpu: ptr RG Gpu, cap_per_frame: U32 -> SliceRingBuffer T with [/host/Interop, /ctrl/Err, /mem/Read RG, /mem/Write RG, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `deinit` | `fun $R: Region, self: ptr R (SliceRingBuffer T), $RG: Region, gpu: ptr RG Gpu -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read RG, /mem/Write RG, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `capacity` | `fun $R: Region, self: ptr R (SliceRingBuffer T) -> U32 with [/mem/Read R]` |  |
| `sliceForFrame` | `fun $R: Region, self: ptr R (SliceRingBuffer T), frame_id: U32 -> ptr 'C slice T with [/ctrl/Err, /mem/Read R]` |  |
| `getDeviceAddress` | `fun $R: Region, self: ptr R (SliceRingBuffer T), frame_id: U32 -> U64 with [/mem/Read R]` |  |
| `deviceBuf` | `fun $R: Region, self: ptr R (SliceRingBuffer T), frame_id: U32 -> ptr 'Device buffer T with [/mem/Read R]` |  |

### `StagingBuffer`

```tess
StagingBuffer = newtype struct { .managed_buffer: RawBuffer = RawBuffer { .storage_index: 0, .generation: 0 }, .mapped_ptr: opt ptr 'C buffer U8 = null, .offset: U64 = 0, .capacity: U64 = 0 }
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.managed_buffer` | `RawBuffer` |  |
| `.mapped_ptr` | `opt ptr 'C buffer U8` |  |
| `.offset` | `U64` |  |
| `.capacity` | `U64` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun $RB: Region, buffers: ptr RB BufferStore, capacity: U32 -> StagingBuffer with [/host/Interop, /ctrl/Err, /mem/Read RB, /mem/Write RB, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Allocate a persistently mapped host-visible staging buffer of `capacity` bytes. |
| `deinit` | `fun $R: Region, self: ptr R StagingBuffer, $RB: Region, buffers: ptr RB BufferStore -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read RB, /mem/Write RB, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Destroy the backing staging buffer. |
| `reset` | `fun $R: Region, self: ptr R StagingBuffer -> () with [/mem/Write R]` | Reset the linear bump cursor to offset `0` for the next frame. |
| `remaining` | `fun $R: Region, self: ptr R StagingBuffer -> U64 with [/mem/Read R]` | Return remaining free bytes in this staging buffer. |
| `push` | `fun $R: Region, self: ptr R StagingBuffer, $RD: Region, bytes: str RD -> U64 with [/ctrl/Err, /mem/Read R, /mem/Read RD, /mem/Write R, /mem/Write 'C]` | Copy `bytes` into the staging buffer at the current offset; returns the starting offset. |
| `pushAligned` | `fun $R: Region, self: ptr R StagingBuffer, alignment: U64, $RD: Region, bytes: str RD -> U64 with [/ctrl/Err, /mem/Read R, /mem/Read RD, /mem/Write R, /mem/Write 'C]` | Align `offset` up to `alignment`, then push `bytes`; returns aligned start offset. |
| `pushValue` | `fun $R: Region, self: ptr R StagingBuffer, $T: Type, value: T -> U64 with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write 'C]` | Push a typed value `value` aligned to its natural alignment; returns the starting byte offset. |

### `StorageImageHandle`

```tess
StorageImageHandle = newtype U32
```

Strongly-typed bindless storage-image descriptor index (`U32` layout, binding 2).

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `fromIndex` | `fun idx: U32 -> StorageImageHandle` |  |
| `index` | `fun self: StorageImageHandle -> U32` |  |

### `StoreOp`

```tess
StoreOp = StoreOp
```

Dynamic-rendering attachment store operation.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.store` |  |  |
| `.dont_care` |  |  |

### `SwapChain`

```tess
SwapChain = newtype struct { .gpu: opt ptr 'C Gpu = null, .surface_format: struct { .format: U32, .colorSpace: U32 } = struct { .format: U32, .colorSpace: U32 } { .format: 0, .colorSpace: 0 }, .present_mode: U32 = 0, .vsync: Bool = true, .extent: vec 2 U32 = vec 2 U32 [0, 0], .requested_extent: vec 2 U32 = vec 2 U32 [0, 0], .needs_recreate: Bool = false, .handle: opt ptr 'C VkSwapchainKHR_T = null, .swap_images: opt ptr 'C slice opt ptr 'C VkImage_T = null, .swap_views: opt ptr 'C slice opt ptr 'C VkImageView_T = null, .swap_semaphores: opt ptr 'C slice opt ptr 'C VkSemaphore_T = null, .swap_image_count: U32 = 0, .image_index: U32 = 0, .avail_semaphores: array 2 (opt ptr 'C VkSemaphore_T) = array 2 opt ptr 'C VkSemaphore_T [null, null] }
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.gpu` | `opt ptr 'C Gpu` |  |
| `.surface_format` | `struct { .format: U32, .colorSpace: U32 }` |  |
| `.present_mode` | `U32` |  |
| `.vsync` | `Bool` |  |
| `.extent` | `vec 2 U32` |  |
| `.requested_extent` | `vec 2 U32` |  |
| `.needs_recreate` | `Bool` |  |
| `.handle` | `opt ptr 'C VkSwapchainKHR_T` |  |
| `.swap_images` | `opt ptr 'C slice opt ptr 'C VkImage_T` |  |
| `.swap_views` | `opt ptr 'C slice opt ptr 'C VkImageView_T` |  |
| `.swap_semaphores` | `opt ptr 'C slice opt ptr 'C VkSemaphore_T` |  |
| `.swap_image_count` | `U32` |  |
| `.image_index` | `U32` |  |
| `.avail_semaphores` | `array 2 (opt ptr 'C VkSemaphore_T)` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `initWithVsync` | `fun $RG: Region, gpu: ptr RG Gpu, extent: vec 2 U32, vsync: Bool -> SwapChain with [/host/Interop, /ctrl/Err, /mem/Read RG, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `init` | `fun $RG: Region, gpu: ptr RG Gpu, extent: vec 2 U32 -> SwapChain with [/host/Interop, /ctrl/Err, /mem/Read RG, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `findSurfaceFormat` | `fun $R: Region, self: ptr R SwapChain -> struct { .format: U32, .colorSpace: U32 } with [/host/Interop, /ctrl/Err, /mem/Read R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `findPresentMode` | `fun $R: Region, self: ptr R SwapChain -> U32 with [/host/Interop, /ctrl/Err, /mem/Read R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `initRecycle` | `fun $R: Region, self: ptr R SwapChain -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `destroySwapResources` | `fun $R: Region, self: ptr R SwapChain, dev: opt ptr 'C VkDevice_T -> () with [/host/Interop, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C]` |  |
| `deinit` | `fun $R: Region, self: ptr R SwapChain -> () with [/host/Interop, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C]` |  |
| `recreate` | `fun $R: Region, self: ptr R SwapChain, new_extent: vec 2 U32 -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `acquireNextImage` | `fun $R: Region, self: ptr R SwapChain, frame_id: U32 -> Bool with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read 'C]` |  |
| `beginFrame` | `fun $R: Region, self: ptr R SwapChain, frame_id: U32, size: vec 2 U32, $RC: Region, commands: ptr RC CommandBuffer -> opt ptr 'C VkImageView_T with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write RC, /mem/Read RC, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `endFrame` | `fun $R: Region, self: ptr R SwapChain, $RC: Region, commands: ptr RC CommandBuffer -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read RC, /mem/Write RC, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `presentImage` | `fun $R: Region, self: ptr R SwapChain -> PresentState with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read 'C]` |  |

### `TlsfAllocator`

```tess
TlsfAllocator = newtype struct { .capacity: U64 = 0, .used_bytes: U64 = 0, .live_count: U32 = 0, .fl_bitmap: U32 = 0, .sl_bitmap: array 24 U32 = /op/repeat (array 24 U32) (array 1 U32 [0]) 24, .heads: array 384 U32 = /op/repeat (array 384 U32) (array 1 U32 [4294967295]) 384, .nodes: ArrayList 'C struct { .offset: U64 = 0, .size: U64 = 0, .prev_phys: U32 = 4294967295, .next_phys: U32 = 4294967295, .prev_free: U32 = 4294967295, .next_free: U32 = 4294967295, .is_free: Bool = false, .in_use: Bool = false } = ArrayList 'C struct { .offset: U64 = 0, .size: U64 = 0, .prev_phys: U32 = 4294967295, .next_phys: U32 = 4294967295, .prev_free: U32 = 4294967295, .next_free: U32 = 4294967295, .is_free: Bool = false, .in_use: Bool = false } { .data: null, .count: 0, .capacity: 0 }, .recycled: ArrayList 'C U32 = ArrayList 'C U32 { .data: null, .count: 0, .capacity: 0 }, .first_phys: U32 = 4294967295 }
```

Target-independent O(1) Two-Level Segregated Fit (TLSF) block sub-allocator.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.capacity` | `U64` | Total byte capacity managed by this TLSF block. |
| `.used_bytes` | `U64` | Currently allocated bytes across live sub-allocations. |
| `.live_count` | `U32` | Number of currently live sub-allocations. |
| `.fl_bitmap` | `U32` | First-level non-empty bin bitmap. |
| `.sl_bitmap` | `array 24 U32` | Second-level non-empty bin bitmaps per first-level class. |
| `.heads` | `array 384 U32` | Intrusive doubly-linked free-list heads indexed by `(fl * 16 + sl)`. |
| `.nodes` | `ArrayList 'C struct { .offset: U64 = 0, .size: U64 = 0, .prev_phys: U32 = 4294967295, .next_phys: U32 = 4294967295, .prev_free: U32 = 4294967295, .next_free: U32 = 4294967295, .is_free: Bool = false, .in_use: Bool = false }` | Node storage table indexed by `U32` handles. |
| `.recycled` | `ArrayList 'C U32` | Recycled node index stack. |
| `.first_phys` | `U32` | Head of the physical address-order doubly-linked node chain. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun capacity: U64 -> TlsfAllocator with [/ctrl/Err, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Initialize a TLSF allocator covering `[0, capacity)` (rounded down to `tlsf_min_block_size`). |
| `deinit` | `fun $R: Region, self: ptr R TlsfAllocator -> () with [/mem/Read R, /mem/Write R, Alloc 'C]` | Release host metadata buffers owned by this TLSF allocator. |
| `alloc` | `fun $R: Region, self: ptr R TlsfAllocator, size: U64, align: U64 -> opt TlsfBlock with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Allocate a sub-region of at least `size` bytes aligned to power-of-two `align`, or `null` if full. |
| `free` | `fun $R: Region, self: ptr R TlsfAllocator, node_idx: U32 -> () with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Free a live sub-allocation by its `node_idx` and immediately coalesce adjacent free blocks. |
| `isEmpty` | `fun $R: Region, self: ptr R TlsfAllocator -> Bool with [/mem/Read R]` | Return `true` when no sub-allocations are currently live. |
| `validateInvariants` | `fun $R: Region, self: ptr R TlsfAllocator -> () with [/ctrl/Err, /mem/Read R, /mem/Read 'C]` | Verify all TLSF physical adjacency, coalescing, bitmap, and accounting invariants. |

### `TlsfBlock`

```tess
TlsfBlock = TlsfBlock
```

Result returned by `TlsfAllocator.alloc`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.node_idx` | `U32` | Internal node index passed back to `TlsfAllocator.free`. |
| `.offset` | `U64` | Byte offset within the backing memory block. |
| `.size` | `U64` | Allocated byte size (rounded up to `tlsf_min_block_size`). |

### `Viewport`

```tess
Viewport = newtype struct { .pos: vec 2 F32 = vec 2 F32 [0.0, 0.0], .size: vec 2 F32 = vec 2 F32 [0.0, 0.0], .min_depth: F32 = 0.0, .max_depth: F32 = 1.0 }
```

2D floating-point viewport for dynamic rendering.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.pos` | `vec 2 F32` |  |
| `.size` | `vec 2 F32` |  |
| `.min_depth` | `F32` |  |
| `.max_depth` | `F32` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `fromExtent` | `fun ext: vec 2 U32 -> Viewport` |  |
| `toVk` | `fun self: Viewport -> struct { .x: F32, .y: F32, .width: F32, .height: F32, .minDepth: F32, .maxDepth: F32 }` |  |

### `VulkanAllocator`

```tess
VulkanAllocator = newtype struct { .device: opt ptr 'C VkDevice_T = null, .mem_props: struct { .memoryTypeCount: U32, .memoryTypes: array 32 struct { .propertyFlags: U32, .heapIndex: U32 }, .memoryHeapCount: U32, .memoryHeaps: array 16 struct { .size: U64, .flags: U32 } } = undefined, .buffer_image_granularity: U64 = 1, .non_coherent_atom_size: U64 = 1, .device_block_size: U64 = 67108864, .host_block_size: U64 = 16777216, .dedicated_threshold: U64 = 33554432, .blocks: ArrayList 'C struct { .alive: Bool = false, .mem_type_index: U32 = 0, .kind: ResourceKind = .linear, .bda: Bool = false, .host_visible: Bool = false, .memory: opt ptr 'C VkDeviceMemory_T = null, .size: U64 = 0, .mapped_base: opt ptr 'C Opaque = null, .tlsf: TlsfAllocator = TlsfAllocator { .capacity: 0, .used_bytes: 0, .live_count: 0, .fl_bitmap: 0, .sl_bitmap: /op/repeat (array 24 U32) (array 1 U32 [0]) 24, .heads: /op/repeat (array 384 U32) (array 1 U32 [4294967295]) 384, .nodes: ArrayList 'C struct { .offset: U64 = 0, .size: U64 = 0, .prev_phys: U32 = 4294967295, .next_phys: U32 = 4294967295, .prev_free: U32 = 4294967295, .next_free: U32 = 4294967295, .is_free: Bool = false, .in_use: Bool = false } { .data: null, .count: 0, .capacity: 0 }, .recycled: ArrayList 'C U32 { .data: null, .count: 0, .capacity: 0 }, .first_phys: 4294967295 } } = ArrayList 'C struct { .alive: Bool = false, .mem_type_index: U32 = 0, .kind: ResourceKind = .linear, .bda: Bool = false, .host_visible: Bool = false, .memory: opt ptr 'C VkDeviceMemory_T = null, .size: U64 = 0, .mapped_base: opt ptr 'C Opaque = null, .tlsf: TlsfAllocator = TlsfAllocator { .capacity: 0, .used_bytes: 0, .live_count: 0, .fl_bitmap: 0, .sl_bitmap: /op/repeat (array 24 U32) (array 1 U32 [0]) 24, .heads: /op/repeat (array 384 U32) (array 1 U32 [4294967295]) 384, .nodes: ArrayList 'C struct { .offset: U64 = 0, .size: U64 = 0, .prev_phys: U32 = 4294967295, .next_phys: U32 = 4294967295, .prev_free: U32 = 4294967295, .next_free: U32 = 4294967295, .is_free: Bool = false, .in_use: Bool = false } { .data: null, .count: 0, .capacity: 0 }, .recycled: ArrayList 'C U32 { .data: null, .count: 0, .capacity: 0 }, .first_phys: 4294967295 } } { .data: null, .count: 0, .capacity: 0 }, .dedicated_count: U32 = 0, .dedicated_bytes: U64 = 0, .live_allocations: U32 = 0, .reserved_bytes: U64 = 0, .used_bytes: U64 = 0, .peak_used_bytes: U64 = 0 }
```

Pure-Tess Vulkan 1.3 sub-allocator managing TLSF memory pools and dedicated allocations.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.device` | `opt ptr 'C VkDevice_T` | Owning Vulkan logical device handle. |
| `.mem_props` | `struct { .memoryTypeCount: U32, .memoryTypes: array 32 struct { .propertyFlags: U32, .heapIndex: U32 }, .memoryHeapCount: U32, .memoryHeaps: array 16 struct { .size: U64, .flags: U32 } }` | Cached physical device memory type and heap tables. |
| `.buffer_image_granularity` | `U64` | Physical device `bufferImageGranularity` limit. |
| `.non_coherent_atom_size` | `U64` | Physical device `nonCoherentAtomSize` limit. |
| `.device_block_size` | `U64` | Pool block byte size for device-local memory types. |
| `.host_block_size` | `U64` | Pool block byte size for host-visible memory types. |
| `.dedicated_threshold` | `U64` | Allocations at or above this size allocate dedicated `VkDeviceMemory`. |
| `.blocks` | `ArrayList 'C struct { .alive: Bool = false, .mem_type_index: U32 = 0, .kind: ResourceKind = .linear, .bda: Bool = false, .host_visible: Bool = false, .memory: opt ptr 'C VkDeviceMemory_T = null, .size: U64 = 0, .mapped_base: opt ptr 'C Opaque = null, .tlsf: TlsfAllocator = TlsfAllocator { .capacity: 0, .used_bytes: 0, .live_count: 0, .fl_bitmap: 0, .sl_bitmap: /op/repeat (array 24 U32) (array 1 U32 [0]) 24, .heads: /op/repeat (array 384 U32) (array 1 U32 [4294967295]) 384, .nodes: ArrayList 'C struct { .offset: U64 = 0, .size: U64 = 0, .prev_phys: U32 = 4294967295, .next_phys: U32 = 4294967295, .prev_free: U32 = 4294967295, .next_free: U32 = 4294967295, .is_free: Bool = false, .in_use: Bool = false } { .data: null, .count: 0, .capacity: 0 }, .recycled: ArrayList 'C U32 { .data: null, .count: 0, .capacity: 0 }, .first_phys: 4294967295 } }` | Active and recycled pooled `VkDeviceMemory` blocks. |
| `.dedicated_count` | `U32` | Count of currently live dedicated allocations. |
| `.dedicated_bytes` | `U64` | Total bytes held by live dedicated allocations. |
| `.live_allocations` | `U32` | Total live allocations across all blocks and dedicated allocations. |
| `.reserved_bytes` | `U64` | Total bytes currently allocated from Vulkan. |
| `.used_bytes` | `U64` | Total bytes currently in use by live allocations. |
| `.peak_used_bytes` | `U64` | Peak observed `used_bytes`. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun device: opt ptr 'C VkDevice_T, $Rm: Region, mem_props: ptr Rm struct { .memoryTypeCount: U32, .memoryTypes: array 32 struct { .propertyFlags: U32, .heapIndex: U32 }, .memoryHeapCount: U32, .memoryHeaps: array 16 struct { .size: U64, .flags: U32 } }, buffer_image_granularity: U64, non_coherent_atom_size: U64 -> VulkanAllocator with [/mem/Read Rm]` | Initialize a `VulkanAllocator` for `device` using its cached physical-device properties. |
| `deinit` | `fun $R: Region, self: ptr R VulkanAllocator -> () with [/host/Interop, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Unmap and free all pooled `VkDeviceMemory` blocks and host tables. |
| `findMemoryType` | `fun $R: Region, self: ptr R VulkanAllocator, type_bits: U32, required_flags: U32, preferred_flags: U32 -> U32 with [/ctrl/Err, /mem/Read R]` | Select the best Vulkan memory type matching `type_bits` and `required_flags`. |
| `allocate` | `fun $R: Region, self: ptr R VulkanAllocator, reqs: struct { .size: U64, .alignment: U64, .memoryTypeBits: U32 }, required_flags: U32, preferred_flags: U32, kind: ResourceKind, bda: Bool -> Allocation with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Allocate Vulkan device memory matching `reqs`, `required_flags`, `kind`, and `bda`. |
| `free` | `fun $R: Region, self: ptr R VulkanAllocator, alloc: Allocation -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Release a previously allocated `Allocation`, coalescing free space and reclaiming excess empty blocks. |
| `createBuffer` | `fun $R: Region, self: ptr R VulkanAllocator, $Rb: Region, bci: ptr Rb struct { .sType: U32, .pNext: opt ptr 'C Opaque, .flags: U32, .size: U64, .usage: U32, .sharingMode: U32, .queueFamilyIndexCount: U32, .pQueueFamilyIndices: opt ptr 'C U32 }, mem_flags: U32 -> BufferAllocResult with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read Rb, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Create a `VkBuffer`, allocate and bind its memory, and return both handles. |
| `destroyBuffer` | `fun $R: Region, self: ptr R VulkanAllocator, vk_buf: opt ptr 'C VkBuffer_T, alloc: Allocation -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Destroy `vk_buf` and return its backing allocation to the allocator. |
| `createImage` | `fun $R: Region, self: ptr R VulkanAllocator, $Ri: Region, ici: ptr Ri struct { .sType: U32, .pNext: opt ptr 'C Opaque, .flags: U32, .imageType: U32, .format: U32, .extent: struct { .width: U32, .height: U32, .depth: U32 }, .mipLevels: U32, .arrayLayers: U32, .samples: U32, .tiling: U32, .usage: U32, .sharingMode: U32, .queueFamilyIndexCount: U32, .pQueueFamilyIndices: opt ptr 'C U32, .initialLayout: U32 }, mem_flags: U32 -> ImageAllocResult with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read Ri, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Create a `VkImage`, allocate and bind its memory, and return both handles. |
| `destroyImage` | `fun $R: Region, self: ptr R VulkanAllocator, vk_img: opt ptr 'C VkImage_T, alloc: Allocation -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Destroy `vk_img` and return its backing allocation to the allocator. |
| `allocationInfo` | `fun alloc: Allocation -> AllocationInfo` | Convert an internal `Allocation` into a public `AllocationInfo` snapshot. |
| `stats` | `fun $R: Region, self: ptr R VulkanAllocator -> AllocatorStats with [/mem/Read R, /mem/Read 'C]` | Return live memory usage and block statistics. |

### `VulkanGfxBackend`

```tess
VulkanGfxBackend = newtype struct { .gpu: ptr 'C Gpu, .cmd: opt ptr 'C CommandBuffer = null, .surface_target: opt RenderTarget = null, .surface_format: Format = .r8g8b8a8_unorm, .shaders: ArrayList 'C struct { .handle: ShaderHandle = /op/convert ShaderHandle 0, .name: ArrayList 'C U8 = ArrayList 'C U8 { .data: null, .count: 0, .capacity: 0 }, .target: enum [Attr backing U8] { .spirv32 = 0, .spirv64 = 1 } = .spirv32, .spv_hash: U64 = 0, .module: ShaderModule = ShaderModule { .handle: null }, .meta: ShaderManifest = ShaderManifest { .schema_version: 0, .spv_hash: 0, .has_vertex: false, .has_fragment: false, .has_compute: false, .vert_entry: ArrayList 'C U8 { .data: null, .count: 0, .capacity: 0 }, .frag_entry: ArrayList 'C U8 { .data: null, .count: 0, .capacity: 0 }, .comp_entry: ArrayList 'C U8 { .data: null, .count: 0, .capacity: 0 }, .has_push_constant: false, .push_constant_offset: 0, .push_constant_size: 0, .push_constant_align: 0, .push_constant_layout_hash: 0, .push_constant_stages: /op/convert ShaderStageFlags 0, .uses_bindless_images: false, .uses_bindless_samplers: false, .uses_bindless_storage_images: false }, .replace_count: U32 = 0, .alive: Bool = false } = ArrayList 'C struct { .handle: ShaderHandle = /op/convert ShaderHandle 0, .name: ArrayList 'C U8 = ArrayList 'C U8 { .data: null, .count: 0, .capacity: 0 }, .target: enum [Attr backing U8] { .spirv32 = 0, .spirv64 = 1 } = .spirv32, .spv_hash: U64 = 0, .module: ShaderModule = ShaderModule { .handle: null }, .meta: ShaderManifest = ShaderManifest { .schema_version: 0, .spv_hash: 0, .has_vertex: false, .has_fragment: false, .has_compute: false, .vert_entry: ArrayList 'C U8 { .data: null, .count: 0, .capacity: 0 }, .frag_entry: ArrayList 'C U8 { .data: null, .count: 0, .capacity: 0 }, .comp_entry: ArrayList 'C U8 { .data: null, .count: 0, .capacity: 0 }, .has_push_constant: false, .push_constant_offset: 0, .push_constant_size: 0, .push_constant_align: 0, .push_constant_layout_hash: 0, .push_constant_stages: /op/convert ShaderStageFlags 0, .uses_bindless_images: false, .uses_bindless_samplers: false, .uses_bindless_storage_images: false }, .replace_count: U32 = 0, .alive: Bool = false } { .data: null, .count: 0, .capacity: 0 }, .buffers: ArrayList 'C struct { .handle: BufferHandle = /op/convert BufferHandle 0, .raw: RawBuffer = RawBuffer { .storage_index: 0, .generation: 0 }, .size_bytes: U32 = 0, .usage: U32 = 0, .alive: Bool = false } = ArrayList 'C struct { .handle: BufferHandle = /op/convert BufferHandle 0, .raw: RawBuffer = RawBuffer { .storage_index: 0, .generation: 0 }, .size_bytes: U32 = 0, .usage: U32 = 0, .alive: Bool = false } { .data: null, .count: 0, .capacity: 0 }, .textures: ArrayList 'C struct { .handle: TextureHandle = /op/convert TextureHandle 0, .image: Image = Image { .storage_index: 0, .generation: 0 }, .width: U32 = 0, .height: U32 = 0, .format: Format = .r8g8b8a8_unorm, .alive: Bool = false } = ArrayList 'C struct { .handle: TextureHandle = /op/convert TextureHandle 0, .image: Image = Image { .storage_index: 0, .generation: 0 }, .width: U32 = 0, .height: U32 = 0, .format: Format = .r8g8b8a8_unorm, .alive: Bool = false } { .data: null, .count: 0, .capacity: 0 }, .samplers: ArrayList 'C struct { .handle: SamplerHandle = /op/convert SamplerHandle 0, .sampler: Sampler = Sampler { .storage_index: 0 }, .alive: Bool = false } = ArrayList 'C struct { .handle: SamplerHandle = /op/convert SamplerHandle 0, .sampler: Sampler = Sampler { .storage_index: 0 }, .alive: Bool = false } { .data: null, .count: 0, .capacity: 0 }, .pipelines: ArrayList 'C struct { .handle: PipelineHandle = /op/convert PipelineHandle 0, .is_compute: Bool = false, .shader: ShaderHandle = /op/convert ShaderHandle 0, .render_desc: struct { .shader: ShaderHandle = /op/convert ShaderHandle 0, .color_format: enum [Attr backing U8] { .rgba8_unorm = 0, .rgba8_srgb = 1, .bgra8_unorm = 2, .bgra8_srgb = 3, .rgba16_float = 4, .rgba32_float = 5, .r8_unorm = 6, .depth32_float = 7, .depth24_plus_stencil8 = 8, .surface_preferred = 9, .rg8_unorm = 10, .bc1_rgba_unorm = 11, .bc1_rgba_srgb = 12, .bc3_rgba_unorm = 13, .bc3_rgba_srgb = 14, .bc4_r_unorm = 15, .bc5_rg_unorm = 16, .bc7_rgba_unorm = 17, .bc7_rgba_srgb = 18 } = .surface_preferred, .topology: enum [Attr backing U8] { .triangle_list = 0, .triangle_strip = 1, .line_list = 2, .point_list = 3 } = .triangle_list, .blend: enum [Attr backing U8] { .opaque = 0, .alpha = 1, .additive = 2, .premultiplied = 3 } = .opaque, .cull: enum [Attr backing U8] { .none = 0, .front = 1, .back = 2 } = .none, .depth_test: Bool = false, .depth_write: Bool = false } = struct { .shader: ShaderHandle = /op/convert ShaderHandle 0, .color_format: enum [Attr backing U8] { .rgba8_unorm = 0, .rgba8_srgb = 1, .bgra8_unorm = 2, .bgra8_srgb = 3, .rgba16_float = 4, .rgba32_float = 5, .r8_unorm = 6, .depth32_float = 7, .depth24_plus_stencil8 = 8, .surface_preferred = 9, .rg8_unorm = 10, .bc1_rgba_unorm = 11, .bc1_rgba_srgb = 12, .bc3_rgba_unorm = 13, .bc3_rgba_srgb = 14, .bc4_r_unorm = 15, .bc5_rg_unorm = 16, .bc7_rgba_unorm = 17, .bc7_rgba_srgb = 18 } = .surface_preferred, .topology: enum [Attr backing U8] { .triangle_list = 0, .triangle_strip = 1, .line_list = 2, .point_list = 3 } = .triangle_list, .blend: enum [Attr backing U8] { .opaque = 0, .alpha = 1, .additive = 2, .premultiplied = 3 } = .opaque, .cull: enum [Attr backing U8] { .none = 0, .front = 1, .back = 2 } = .none, .depth_test: Bool = false, .depth_write: Bool = false } { .shader: /op/convert ShaderHandle 0, .color_format: .surface_preferred, .topology: .triangle_list, .blend: .opaque, .cull: .none, .depth_test: false, .depth_write: false }, .raw: RawPipeline = RawPipeline { .kind: .p2d, .handle: null, .layout: null, .push_constants: ArrayList 'C struct { .stageFlags: U32, .offset: U32, .size: U32 } { .data: null, .count: 0, .capacity: 0 } }, .alive: Bool = false } = ArrayList 'C struct { .handle: PipelineHandle = /op/convert PipelineHandle 0, .is_compute: Bool = false, .shader: ShaderHandle = /op/convert ShaderHandle 0, .render_desc: struct { .shader: ShaderHandle = /op/convert ShaderHandle 0, .color_format: enum [Attr backing U8] { .rgba8_unorm = 0, .rgba8_srgb = 1, .bgra8_unorm = 2, .bgra8_srgb = 3, .rgba16_float = 4, .rgba32_float = 5, .r8_unorm = 6, .depth32_float = 7, .depth24_plus_stencil8 = 8, .surface_preferred = 9, .rg8_unorm = 10, .bc1_rgba_unorm = 11, .bc1_rgba_srgb = 12, .bc3_rgba_unorm = 13, .bc3_rgba_srgb = 14, .bc4_r_unorm = 15, .bc5_rg_unorm = 16, .bc7_rgba_unorm = 17, .bc7_rgba_srgb = 18 } = .surface_preferred, .topology: enum [Attr backing U8] { .triangle_list = 0, .triangle_strip = 1, .line_list = 2, .point_list = 3 } = .triangle_list, .blend: enum [Attr backing U8] { .opaque = 0, .alpha = 1, .additive = 2, .premultiplied = 3 } = .opaque, .cull: enum [Attr backing U8] { .none = 0, .front = 1, .back = 2 } = .none, .depth_test: Bool = false, .depth_write: Bool = false } = struct { .shader: ShaderHandle = /op/convert ShaderHandle 0, .color_format: enum [Attr backing U8] { .rgba8_unorm = 0, .rgba8_srgb = 1, .bgra8_unorm = 2, .bgra8_srgb = 3, .rgba16_float = 4, .rgba32_float = 5, .r8_unorm = 6, .depth32_float = 7, .depth24_plus_stencil8 = 8, .surface_preferred = 9, .rg8_unorm = 10, .bc1_rgba_unorm = 11, .bc1_rgba_srgb = 12, .bc3_rgba_unorm = 13, .bc3_rgba_srgb = 14, .bc4_r_unorm = 15, .bc5_rg_unorm = 16, .bc7_rgba_unorm = 17, .bc7_rgba_srgb = 18 } = .surface_preferred, .topology: enum [Attr backing U8] { .triangle_list = 0, .triangle_strip = 1, .line_list = 2, .point_list = 3 } = .triangle_list, .blend: enum [Attr backing U8] { .opaque = 0, .alpha = 1, .additive = 2, .premultiplied = 3 } = .opaque, .cull: enum [Attr backing U8] { .none = 0, .front = 1, .back = 2 } = .none, .depth_test: Bool = false, .depth_write: Bool = false } { .shader: /op/convert ShaderHandle 0, .color_format: .surface_preferred, .topology: .triangle_list, .blend: .opaque, .cull: .none, .depth_test: false, .depth_write: false }, .raw: RawPipeline = RawPipeline { .kind: .p2d, .handle: null, .layout: null, .push_constants: ArrayList 'C struct { .stageFlags: U32, .offset: U32, .size: U32 } { .data: null, .count: 0, .capacity: 0 } }, .alive: Bool = false } { .data: null, .count: 0, .capacity: 0 }, .bind_groups: ArrayList 'C struct { .handle: BindGroupHandle = /op/convert BindGroupHandle 0, .set_index: U32 = 0, .entry_count: U32 = 0, .alive: Bool = false } = ArrayList 'C struct { .handle: BindGroupHandle = /op/convert BindGroupHandle 0, .set_index: U32 = 0, .entry_count: U32 = 0, .alive: Bool = false } { .data: null, .count: 0, .capacity: 0 }, .next_shader_id: U32 = 1, .next_buffer_id: U32 = 1, .next_texture_id: U32 = 1, .next_sampler_id: U32 = 1, .next_pipeline_id: U32 = 1, .next_bind_group_id: U32 = 1, .in_render_pass: Bool = false, .in_compute_pass: Bool = false, .bound_pipeline: opt USize = null, .draw_calls: U32 = 0, .dispatch_calls: U32 = 0, .shader_swap_count: U32 = 0 }
```

Native Vulkan 1.3 backend implementing Layer 2 `/grout/gfx/GroutGfx` and `ShaderPipelineSwapper`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.gpu` | `ptr 'C Gpu` |  |
| `.cmd` | `opt ptr 'C CommandBuffer` |  |
| `.surface_target` | `opt RenderTarget` |  |
| `.surface_format` | `Format` |  |
| `.shaders` | `ArrayList 'C struct { .handle: ShaderHandle = /op/convert ShaderHandle 0, .name: ArrayList 'C U8 = ArrayList 'C U8 { .data: null, .count: 0, .capacity: 0 }, .target: enum [Attr backing U8] { .spirv32 = 0, .spirv64 = 1 } = .spirv32, .spv_hash: U64 = 0, .module: ShaderModule = ShaderModule { .handle: null }, .meta: ShaderManifest = ShaderManifest { .schema_version: 0, .spv_hash: 0, .has_vertex: false, .has_fragment: false, .has_compute: false, .vert_entry: ArrayList 'C U8 { .data: null, .count: 0, .capacity: 0 }, .frag_entry: ArrayList 'C U8 { .data: null, .count: 0, .capacity: 0 }, .comp_entry: ArrayList 'C U8 { .data: null, .count: 0, .capacity: 0 }, .has_push_constant: false, .push_constant_offset: 0, .push_constant_size: 0, .push_constant_align: 0, .push_constant_layout_hash: 0, .push_constant_stages: /op/convert ShaderStageFlags 0, .uses_bindless_images: false, .uses_bindless_samplers: false, .uses_bindless_storage_images: false }, .replace_count: U32 = 0, .alive: Bool = false }` |  |
| `.buffers` | `ArrayList 'C struct { .handle: BufferHandle = /op/convert BufferHandle 0, .raw: RawBuffer = RawBuffer { .storage_index: 0, .generation: 0 }, .size_bytes: U32 = 0, .usage: U32 = 0, .alive: Bool = false }` |  |
| `.textures` | `ArrayList 'C struct { .handle: TextureHandle = /op/convert TextureHandle 0, .image: Image = Image { .storage_index: 0, .generation: 0 }, .width: U32 = 0, .height: U32 = 0, .format: Format = .r8g8b8a8_unorm, .alive: Bool = false }` |  |
| `.samplers` | `ArrayList 'C struct { .handle: SamplerHandle = /op/convert SamplerHandle 0, .sampler: Sampler = Sampler { .storage_index: 0 }, .alive: Bool = false }` |  |
| `.pipelines` | `ArrayList 'C struct { .handle: PipelineHandle = /op/convert PipelineHandle 0, .is_compute: Bool = false, .shader: ShaderHandle = /op/convert ShaderHandle 0, .render_desc: struct { .shader: ShaderHandle = /op/convert ShaderHandle 0, .color_format: enum [Attr backing U8] { .rgba8_unorm = 0, .rgba8_srgb = 1, .bgra8_unorm = 2, .bgra8_srgb = 3, .rgba16_float = 4, .rgba32_float = 5, .r8_unorm = 6, .depth32_float = 7, .depth24_plus_stencil8 = 8, .surface_preferred = 9, .rg8_unorm = 10, .bc1_rgba_unorm = 11, .bc1_rgba_srgb = 12, .bc3_rgba_unorm = 13, .bc3_rgba_srgb = 14, .bc4_r_unorm = 15, .bc5_rg_unorm = 16, .bc7_rgba_unorm = 17, .bc7_rgba_srgb = 18 } = .surface_preferred, .topology: enum [Attr backing U8] { .triangle_list = 0, .triangle_strip = 1, .line_list = 2, .point_list = 3 } = .triangle_list, .blend: enum [Attr backing U8] { .opaque = 0, .alpha = 1, .additive = 2, .premultiplied = 3 } = .opaque, .cull: enum [Attr backing U8] { .none = 0, .front = 1, .back = 2 } = .none, .depth_test: Bool = false, .depth_write: Bool = false } = struct { .shader: ShaderHandle = /op/convert ShaderHandle 0, .color_format: enum [Attr backing U8] { .rgba8_unorm = 0, .rgba8_srgb = 1, .bgra8_unorm = 2, .bgra8_srgb = 3, .rgba16_float = 4, .rgba32_float = 5, .r8_unorm = 6, .depth32_float = 7, .depth24_plus_stencil8 = 8, .surface_preferred = 9, .rg8_unorm = 10, .bc1_rgba_unorm = 11, .bc1_rgba_srgb = 12, .bc3_rgba_unorm = 13, .bc3_rgba_srgb = 14, .bc4_r_unorm = 15, .bc5_rg_unorm = 16, .bc7_rgba_unorm = 17, .bc7_rgba_srgb = 18 } = .surface_preferred, .topology: enum [Attr backing U8] { .triangle_list = 0, .triangle_strip = 1, .line_list = 2, .point_list = 3 } = .triangle_list, .blend: enum [Attr backing U8] { .opaque = 0, .alpha = 1, .additive = 2, .premultiplied = 3 } = .opaque, .cull: enum [Attr backing U8] { .none = 0, .front = 1, .back = 2 } = .none, .depth_test: Bool = false, .depth_write: Bool = false } { .shader: /op/convert ShaderHandle 0, .color_format: .surface_preferred, .topology: .triangle_list, .blend: .opaque, .cull: .none, .depth_test: false, .depth_write: false }, .raw: RawPipeline = RawPipeline { .kind: .p2d, .handle: null, .layout: null, .push_constants: ArrayList 'C struct { .stageFlags: U32, .offset: U32, .size: U32 } { .data: null, .count: 0, .capacity: 0 } }, .alive: Bool = false }` |  |
| `.bind_groups` | `ArrayList 'C struct { .handle: BindGroupHandle = /op/convert BindGroupHandle 0, .set_index: U32 = 0, .entry_count: U32 = 0, .alive: Bool = false }` |  |
| `.next_shader_id` | `U32` |  |
| `.next_buffer_id` | `U32` |  |
| `.next_texture_id` | `U32` |  |
| `.next_sampler_id` | `U32` |  |
| `.next_pipeline_id` | `U32` |  |
| `.next_bind_group_id` | `U32` |  |
| `.in_render_pass` | `Bool` |  |
| `.in_compute_pass` | `Bool` |  |
| `.bound_pipeline` | `opt USize` |  |
| `.draw_calls` | `U32` |  |
| `.dispatch_calls` | `U32` |  |
| `.shader_swap_count` | `U32` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun gpu: ptr 'C Gpu, surface_format: Format -> VulkanGfxBackend` | Initialize a `VulkanGfxBackend` bound to `gpu` and default presentation `surface_format`. |
| `beginFrame` | `fun $R: Region, self: ptr R VulkanGfxBackend, cmd: ptr 'C CommandBuffer, surface_target: opt RenderTarget -> () with [/mem/Read R, /mem/Write R]` | Attach the active frame's `CommandBuffer` and swapchain/offscreen `surface_target`. |
| `endFrame` | `fun $R: Region, self: ptr R VulkanGfxBackend -> () with [/mem/Read R, /mem/Write R]` | Detach the active frame's `CommandBuffer` after recording. |
| `deinit` | `fun $R: Region, self: ptr R VulkanGfxBackend -> () with [/host/Interop, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Destroy all live Vulkan pipelines, shaders, buffers, and textures owned by this backend. |
| `registerShader` | `fun $R: Region, self: ptr R VulkanGfxBackend, $Rn: Region, name: str Rn, target: enum [Attr backing U8] { .spirv32 = 0, .spirv64 = 1 }, spv_hash: U64, $Rs: Region, spv_bytes: str Rs, $Rm: Region, manifest_json: str Rm -> ShaderHandle with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read Rn, /mem/Write R, /mem/Read Rs, /mem/Read Rm, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Register a SPIR-V shader binary + manifest, creating a real Vulkan `VkShaderModule`. |
| `replaceShader` | `fun $R: Region, self: ptr R VulkanGfxBackend, handle: ShaderHandle, spv_hash: U64, $Rs: Region, spv_bytes: str Rs, $Rm: Region, manifest_json: str Rm -> Bool with [/host/Interop, /mem/Read R, /mem/Write R, /mem/Read Rs, /mem/Read Rm, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Atomically validate and replace a registered shader and all live pipelines referencing it. On invalid SPIR-V or pipeline build failure, preserves the prior live shader and pipelines and returns `false`. |
| `swapEmbeddedShader` | `fun $R: Region, self: ptr R VulkanGfxBackend, $Rw: Region, entry: struct { .name: str Rw, .target: U32 = 0, .spv_hash: U64 = 0, .manifest_json: str Rw, .spv_bytes: str Rw } -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read Rw, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Swap or register an inline shader decoded from a Wasm `tess.shaders` custom section. |
| `shaderHash` | `fun $R: Region, self: ptr R VulkanGfxBackend, h: ShaderHandle -> U64 with [/mem/Read R, /mem/Read 'C]` | Return the live `spv_hash` for registered shader `h`, or `0` if not found. |
| `shaderReplaceCount` | `fun $R: Region, self: ptr R VulkanGfxBackend, h: ShaderHandle -> U32 with [/mem/Read R, /mem/Read 'C]` | Return the replacement swap count for registered shader `h`. |
| `textureImage` | `fun $R: Region, self: ptr R VulkanGfxBackend, h: TextureHandle -> opt Image with [/mem/Read R, /mem/Read 'C]` | Return the underlying Mosaic `Image` for a `GroutGfx` `TextureHandle`. |
| `bufferDeviceAddress` | `fun $R: Region, self: ptr R VulkanGfxBackend, h: BufferHandle -> U64 with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read 'C]` | Return the underlying BDA device address for a `GroutGfx` `BufferHandle`. |

## Constants

### `default_dedicated_threshold`

```tess
default_dedicated_threshold : U64
```

Allocations at or above this byte size use dedicated `VkDeviceMemory`.

### `default_device_block_size`

```tess
default_device_block_size : U64
```

Default device-local memory pool block size (64 MiB).

### `default_host_block_size`

```tess
default_host_block_size : U64
```

Default host-visible memory pool block size (16 MiB).

### `tlsf_min_block_size`

```tess
tlsf_min_block_size : U64
```

Minimum TLSF block granularity in bytes (`256 = 2^8`).

## Functions

### `runGroutGfx`

```tess
runGroutGfx : fun
    bk: ptr 'C VulkanGfxBackend
    $Out: Type
    $Rest: Row
    body: (fun -> Out with [GroutGfx, ...Rest])
-> Out
    with [
        /host/Interop
        /ctrl/Err
        Alloc 'C
        /mem/Read 'C
        /mem/Write 'C
        ...Rest
    ]
```

Discharge Layer 2 `/grout/gfx/GroutGfx` directly against a live Vulkan 1.3 `VulkanGfxBackend`.

### `runVulkanShaderSwapper`

```tess
runVulkanShaderSwapper : fun
    bk: ptr 'C VulkanGfxBackend
    $Out: Type
    $Rest: Row
    body: (fun -> Out with [ShaderPipelineSwapper 'C, ...Rest])
-> Out
    with [
        /host/Interop
        /ctrl/Err
        Alloc 'C
        /mem/Read 'C
        /mem/Write 'C
        ...Rest
    ]
```

Discharge Layer 2 `/grout/reload/ShaderPipelineSwapper 'C` against `VulkanGfxBackend`
so Wasm `GuestReloader` inline shader changes hot-swap real Vulkan 1.3 pipelines atomically.


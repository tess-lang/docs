# Mosaic Bindless Vulkan 1.3 Renderer & Shaders

Traditional Vulkan renderers spend significant CPU time managing per-material descriptor sets, vertex input layouts, and render-pass compatibility matrices. Mosaic simplifies that pipeline around four Vulkan 1.3 features: a single global bindless descriptor set for all textures and samplers, 64-bit Buffer Device Address (BDA) pointers for geometry and uniforms, dynamic rendering, and compile-time reflection-checked inline SPIR-V 1.6 shaders.

## Global Bindless Descriptor Model

At startup, `Gpu.init` (`mosaic/src/gpu/gpu.tess`) allocates one `VkDescriptorPool`, one `VkDescriptorSetLayout`, and one persistent `VkDescriptorSet` shared by every graphics and compute pipeline in the engine:

| Binding | Descriptor Type | Flags | Capacity |
|---|---|---|---|
| `0` | `VK_DESCRIPTOR_TYPE_SAMPLED_IMAGE` | `PARTIALLY_BOUND \| UPDATE_AFTER_BIND` | Clamped to `min(65535, device limits)` |
| `1` | `VK_DESCRIPTOR_TYPE_SAMPLER` | `PARTIALLY_BOUND \| UPDATE_AFTER_BIND` | Clamped to `min(255, device limits)` |

Both bindings are visible to all graphics and compute stages (`VK_SHADER_STAGE_ALL_GRAPHICS | VK_SHADER_STAGE_COMPUTE_BIT`). Creating an `Image` writes its `VkImageView` directly into `(binding = 0, arrayElement = img.index ())`, and requesting a `Sampler` deduplicates by canonicalized `SamplerConfig` and writes it once into `(binding = 1, arrayElement = samp.index ())`.

Shaders receive compact 32-bit `ImageHandle` and `SamplerHandle` indices (`mosaic/src/gpu/shader_types.tess`) inside instance buffers or push constants, so draw calls never rebind descriptor sets when switching textures or materials.

## Buffer Device Address and Per-Frame Ring Buffers

Instead of configuring `VkVertexInputBindingDescription` tables or descriptor-backed uniform buffers, Mosaic passes typed 64-bit GPU pointers directly through push constants:

- `DevicePtr T` (`ptr 'Device T`): GPU pointer to a single `[/attr/scalar]` struct `T`.
- `DeviceBuf T` (`ptr 'Device buffer T`): GPU pointer to a contiguous array of `T` elements.

Calling `gpu.createBuffer T count` allocates a `DEVICE_LOCAL` buffer with `TRANSFER_DST | SHADER_DEVICE_ADDRESS`. `gpu.bufferPtr b` and `gpu.bufferSinglePtr b` query `vkGetBufferDeviceAddress` and return typed `DeviceBuf T` and `DevicePtr T` handles that share the exact same Tess struct definition between host and shader code.

### Double-Buffered Per-Frame Rings

To overlap CPU command recording with GPU execution, Mosaic keeps `max_in_flight = 2` frames active (`FrameId` = `0` or `1` via `/mosaic/frame/idFromIndex`) and provides three persistently mapped helper containers:

- **`RingBuffer T` (`mosaic/src/gpu/gpu.tess`):** Allocates a single `HOST_VISIBLE | HOST_COHERENT | SHADER_DEVICE_ADDRESS` buffer with one slot per in-flight frame. `ring.write frame_id val` copies directly into mapped memory, and `ring.devicePtr frame_id` returns the GPU address for that slot.
- **`SliceRingBuffer T` (`mosaic/src/gpu/gpu.tess`):** Allocates a persistently mapped array ring (`cap_per_frame * max_in_flight` elements) used by `Renderer2D` for zero-copy per-frame instance uploads (`sliceForFrame frame_id` and `deviceBuf frame_id`).
- **`StagingBuffer` (`mosaic/src/gpu/staging.tess`):** Gives each `CommandBuffer` a persistently mapped linear bump buffer (`default_staging_capacity = 4 MiB`) supporting `push`, `pushAligned`, `pushValue`, and `reset` when the frame's fence completes.

## Command Recording, Barriers, and Dynamic Rendering

`CommandBuffer` (`mosaic/src/gpu/cmd.tess`) bundles a primary `VkCommandBuffer`, a signaled `VkFence`, a per-frame `StagingBuffer`, semaphore queues, and deferred image layout transitions so callers write straightforward scoped code:

- **Frame reset:** `cmd.reset ()` waits on and resets `in_flight_fence`, clears semaphore and barrier queues, resets and begins the `VkCommandBuffer`, and rewinds the `StagingBuffer` cursor to `0`.
- **Staged uploads and batched barriers:** `cmd.uploadBuffer buf slice` (and `uploadBufferRegion`) copies 16-byte-aligned CPU slices into staging memory and records `vkCmdCopyBuffer`. `cmd.syncImage img rgba_bytes` (and `syncImageRegion`) transitions `img` from its tracked layout to `TRANSFER_DST_OPTIMAL`, copies pixels from staging, updates the tracked layout to `SHADER_READ_ONLY_OPTIMAL`, and queues one deduplicated post-transfer barrier per image. Before `beginRendering` or `submit`, `cmd.flush ()` emits a single batched `vkCmdPipelineBarrier` covering transfer writes and queued image transitions.
- **Scoped dynamic rendering:**

```tess noplay
cmd.withRendering target clear_color. fun ().
    cmd.setViewportAndScissor target.extent
    cmd.withPipeline (@pipeline). fun bound.
        bound.pushConstants PushConstants2D{
            .instances = inst_ptr
            .camera = cam_ptr
        }
        bound.draw 6 instance_count 0 0
```

`withPipeline` binds both the global bindless descriptor set and the graphics or compute pipeline, yielding a push-constant-typed `BoundPipeline PC` that checks `/refl/sizeOf PC == range.size` before calling `vkCmdPushConstants`.

## Inline SPIR-V 1.6 Shaders and `HotPipeline PC`

Shaders can live directly inside any `.tess` file via `shader [/attr/target .spirv64].` (see `mosaic/src/render2d/shader.tess` or `mosaic/examples/logo_oscillator.tess`). Because host code and shader stages live in the same compilation unit, they share structs like `QuadInstance`, `Camera2DUniform`, and `PushConstants2D` with no separate shader-header synchronization step.

### Compile-Time and Load-Time Reflection Validation

Before building a `VkPipeline`, `Pipeline PC.fromProgram` and `Pipeline PC.fromBlob` (`mosaic/src/gpu/pipeline.tess`) verify the host push-constant type `PC` against the compiler-generated `.tess-spv.json` reflection manifest:

1. Required entry points exist (`.vert` and `.frag` for graphics pipelines, `.comp` for compute pipelines).
2. Push-constant byte size (`/refl/sizeOf PC`), alignment (`/refl/alignOf PC`), and structural layout hash (`/refl/layoutHash PC`) match the SPIR-V module exactly.
3. `VkPushConstantRange` stage flags and byte offsets are derived automatically from the manifest.

### Atomic Live Pipeline Swapping (`HotPipeline PC`)

`HotPipeline PC` builds and validates replacement pipelines before touching live GPU state, keeping the previous valid pipeline active if compilation, SPIR-V validation, or layout reflection fails:

- **Inline and Wasm-embedded swaps:** `HotPipeline.fromBlob` initializes directly from an embedded `/gpu/ShaderBlob` with no disk I/O and supports `swapFromBlob`, `swapFromBytes`, and `swapFromEmbedded` (deduplicated by `spv_hash`).
- **Disk-watched swaps:** `HotPipeline.init` monitors `.spv` and `.tess-spv.json` modification times via ambient `/fs/FsRead 'C` and `/time/Clock`; `pollReload` rebuilds first, waits for GPU idle, swaps atomically, and returns `.unchanged`, `.reloaded`, or `.failed`.

## Layer 2 `/grout/gfx` Backend (`VulkanGfxBackend`)

`mosaic/src/gpu/grout_gfx.tess` implements Layer 2's portable `/grout/gfx/GroutGfx` and `/grout/reload/ShaderPipelineSwapper 'C` effects on top of Mosaic's Vulkan 1.3 `Gpu`, `CommandBuffer`, and `RawPipeline`. It handles both `.spirv64` bindless shaders and portable `.spirv32` shaders. During a hot swap (`replaceShader` or `swapEmbeddedShader`), replacement `RawPipeline` objects are compiled for every dependent live pipeline before `gpu.waitDeviceIdle ()` is called, committing all swaps atomically or rolling back cleanly on error.

## 2D Instanced Renderer (`Renderer2D`) and Native `.so` Passes

### Single-Draw-Call `Renderer2D`

`Renderer2D` (`mosaic/src/render2d/batch.tess`) drains a portable `RenderQueue` (populated by native host systems or sandboxed Wasm32 `"mosaic.render"` mods) and renders the entire 2D scene in one instanced draw call:

1. Converts each `QuadCmd` into a 64-byte `QuadInstance` containing position, size, atlas UV rect, RGBA tint, rotation, `z` depth, and bindless `ImageHandle` + `SamplerHandle`.
2. Stably insertion-sorts instances by ascending `.z` (linear time when layers are already roughly ordered).
3. Writes sorted instances straight into `SliceRingBuffer QuadInstance` for the active `frame_id`.
4. Computes the orthographic camera projection with `Camera2D` (`mosaic/src/render2d/camera.tess`) and updates `RingBuffer Camera2DUniform`.
5. Executes `bound.draw 6 draw_count 0 0` using the inline `render2d_shader`, whose vertex shader expands vertex indices `0..5` into rotated textured quads by reading `QuadInstance` records over BDA.

### Declarative Sprite Atlases (`SpriteAtlas`)

`SpriteAtlas` (`mosaic/src/render2d/atlas.tess`) loads declarative `.asset.tess` / `.tesspack` manifests (`SpriteAtlasAsset` via `/grout/asset/AssetServer`) as well as standalone RGBA TGA images (`mosaic/src/render2d/tga.tess`).

### Hot-Reloadable Native `.so` Render Passes (`HotRenderPass`)

When a render pass needs direct native speed while staying hot-reloadable (such as `mosaic/examples/sandbox/overlay_pass.tess`), `HotRenderPass` (`mosaic/src/render2d/hot_pass.tess`) layers over `/grout/reload/NativeReloader` to compile and swap `--emit=sharedlib` `.so` passes at runtime. Each pass receives a C-ABI `RenderPassCtx` struct carrying viewport/camera state, elapsed time, and a `submit_quad_fn` callback into the frame's `RenderQueue`. On save, `HotRenderPass.pollReload` compiles a versioned shared library, captures outgoing state via `tess_host_mod_export_state`, loads the new `.so`, restores state via `tess_host_mod_on_reload`, and falls back to the previous pass on any error.

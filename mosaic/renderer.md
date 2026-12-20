# Mosaic Bindless Vulkan 1.3 Renderer & Shader Specification

Mosaic uses a modern **bindless Vulkan 1.3** rendering architecture: a single global descriptor set for all textures and samplers, 64-bit **Buffer Device Address (BDA)** pointers for geometry/instance/uniform buffers, **dynamic rendering**, and compile-time reflection-checked **inline SPIR-V 1.6 shaders**.

---

## 1. Global Bindless Descriptor Model

`Gpu.init` (`mosaic/src/gpu/gpu.tess`) creates one `VkDescriptorPool`, one `VkDescriptorSetLayout`, and one persistent `VkDescriptorSet` shared by every graphics and compute pipeline:

| Binding | Descriptor Type | Flags | Capacity |
|---|---|---|---|
| `0` | `VK_DESCRIPTOR_TYPE_SAMPLED_IMAGE` | `PARTIALLY_BOUND \| UPDATE_AFTER_BIND` | Clamped to `min(65535, device limits)` |
| `1` | `VK_DESCRIPTOR_TYPE_SAMPLER` | `PARTIALLY_BOUND \| UPDATE_AFTER_BIND` | Clamped to `min(255, device limits)` |

- Both bindings are visible to `VK_SHADER_STAGE_ALL_GRAPHICS | VK_SHADER_STAGE_COMPUTE_BIT`.
- Creating an `Image` immediately writes its `VkImageView` to `(binding = 0, arrayElement = img.index ())` in `VK_IMAGE_LAYOUT_SHADER_READ_ONLY_OPTIMAL`.
- Fetching a `Sampler` deduplicates by canonicalized `SamplerConfig` and writes it once to `(binding = 1, arrayElement = samp.index ())`.
- Shaders receive compact 32-bit `ImageHandle` and `SamplerHandle` indices (`mosaic/src/gpu/shader_types.tess`) directly inside instance buffers or push constants—eliminating per-draw descriptor set rebinding.

---

## 2. Buffer Device Address (BDA) & Per-Frame Ring Buffers

Rather than binding vertex attributes or descriptor-backed UBOs/SSBOs, Mosaic passes typed 64-bit GPU pointers directly through push constants:

- `DevicePtr T` (`ptr 'Device T`): GPU pointer to a single scalar-layout struct `T`.
- `DeviceBuf T` (`ptr 'Device buffer T`): GPU pointer to an array of `T` elements.
- `gpu.createBuffer T count` creates a `DEVICE_LOCAL` buffer with `TRANSFER_DST | SHADER_DEVICE_ADDRESS`; `gpu.bufferPtr b` / `gpu.bufferSinglePtr b` queries `vkGetBufferDeviceAddress` and casts safely to `DeviceBuf T` / `DevicePtr T`.

### Double-Buffered Per-Frame Rings (`max_in_flight = 2`)

Mosaic overlaps CPU recording and GPU execution across `max_in_flight = 2` frames (`FrameId` = `0 | 1` via `/mosaic/frame/idFromIndex`):

- **`RingBuffer T`** (`mosaic/src/gpu/gpu.tess`): allocates a single persistently mapped `HOST_VISIBLE | HOST_COHERENT | SHADER_DEVICE_ADDRESS` buffer holding `max_in_flight` slots of `T`. `ring.write frame_id val` writes directly to CPU-mapped memory; `ring.devicePtr frame_id` returns the GPU pointer for that frame's slot.
- **`SliceRingBuffer T`** (`mosaic/src/gpu/gpu.tess`): per-frame persistently mapped array ring (`cap_per_frame * max_in_flight` elements) used by `Renderer2D` for zero-copy instanced quad uploads (`sliceForFrame frame_id` + `deviceBuf frame_id`).
- **`StagingBuffer`** (`mosaic/src/gpu/staging.tess`): per-`CommandBuffer` persistently mapped linear bump buffer (`default_staging_capacity = 4 MiB`) supporting `push`, `pushAligned`, `pushValue`, and `reset` on fence completion.

---

## 3. Command Recording, Barriers & Dynamic Rendering

`CommandBuffer` (`mosaic/src/gpu/cmd.tess`) wraps a primary `VkCommandBuffer`, a signaled `VkFence`, a per-frame `StagingBuffer`, semaphore lists, and deferred image barrier queues:

- **Frame Reset:** `cmd.reset ()` waits on and resets `in_flight_fence`, clears wait/signal semaphores and queued barriers, resets and begins the `VkCommandBuffer`, and resets the `StagingBuffer` cursor to `0`.
- **Uploads & Barrier Deduplication:**
  - `cmd.uploadBuffer buf slice` / `cmd.uploadBufferRegion buf first slice`: copies typed CPU slices into the staging buffer (16-byte aligned) and records `vkCmdCopyBuffer`.
  - `cmd.syncImage img rgba_bytes` / `cmd.syncImageRegion img bytes pos dims`: transitions `img` from its tracked layout to `TRANSFER_DST_OPTIMAL`, records `vkCmdCopyBufferToImage`, updates the tracked layout to `SHADER_READ_ONLY_OPTIMAL`, and queues one deduplicated post-transfer barrier per image.
  - `cmd.flush ()` runs automatically before `beginRendering` and `submit`, emitting a single batched `vkCmdPipelineBarrier` covering transfer-write → vertex/fragment/compute shader-read plus all queued image transitions.
- **Scoped Dynamic Rendering:**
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
  `withPipeline` binds both the global bindless descriptor set and the graphics/compute pipeline, yielding a statically push-constant-typed `BoundPipeline PC` that asserts `/refl/sizeOf PC == range.size` before calling `vkCmdPushConstants`.

---

## 4. Inline SPIR-V 1.6 Shaders & `HotPipeline PC`

Shaders can be written inline inside any `.tess` file using `shader [/attr/target .spirv64].` (for example `mosaic/src/render2d/shader.tess`) and share the exact same Tess structs (`QuadInstance`, `Camera2DUniform`, `PushConstants2D`) as host CPU code.

### Reflection Validation (`Pipeline PC`)

`Pipeline PC.fromProgram` and `Pipeline PC.fromBlob` (`mosaic/src/gpu/pipeline.tess`) validate the host push-constant type `PC` against the compiler-emitted `.tess-spv.json` manifest before creating the Vulkan pipeline:

1. Verifies required shader entry points (`.vert` + `.frag` for graphics, `.comp` for compute).
2. Verifies exact push-constant byte size (`/refl/sizeOf PC`), alignment (`/refl/alignOf PC`), and structural `/refl/layoutHash PC`.
3. Automatically derives `VkPushConstantRange` stage flags and offsets from the manifest.

### Atomic Live Pipeline Swapping (`HotPipeline PC`)

`HotPipeline PC` supports two hot-reload modes, always preserving the previously active pipeline if compilation, SPIR-V validation, or push-constant reflection fails:

- **Inline / Wasm-Embedded Swaps:** `HotPipeline.fromBlob` creates a pipeline with zero disk I/O and supports `swapFromBlob`, `swapFromBytes`, and `swapFromEmbedded` (gated by `spv_hash` deduplication).
- **Disk-Watched Swaps:** `HotPipeline.init` watches `.spv` and `.tess-spv.json` mtimes via ambient `/fs/FsRead 'C` and `/time/Clock`; `pollReload` builds and validates the replacement pipeline first, waits for GPU idle, swaps atomically, and returns `.unchanged`, `.reloaded`, or `.failed`.

---

## 5. Layer 2 `/grout/gfx` Backend (`VulkanGfxBackend`)

`mosaic/src/gpu/grout_gfx.tess` implements Layer 2's portable `/grout/gfx/GroutGfx` and `/grout/reload/ShaderPipelineSwapper 'C` effects directly over Mosaic's Vulkan 1.3 `Gpu`, `CommandBuffer`, and `RawPipeline`:

- Handles both `.spirv64` bindless shaders and portable `.spirv32` shaders.
- `replaceShader` / `swapEmbeddedShader` pre-builds replacement `RawPipeline` objects for every live pipeline referencing the swapped shader before calling `gpu.waitDeviceIdle ()` and committing atomically—rolling back cleanly on any error.
- `runGroutGfx` and `runVulkanShaderSwapper` discharge both effects via zero-overhead `where` handlers.

---

## 6. 2D Instanced Renderer (`Renderer2D`) & Native `.so` Passes

### `Renderer2D` (`mosaic/src/render2d/batch.tess`)

Drains a portable `RenderQueue` (populated by host systems or sandboxed Wasm32 `"mosaic.render"` mods) and renders the entire 2D frame in **one instanced Vulkan draw call**:

1. Converts each 64-byte `QuadCmd` into a GPU `QuadInstance` (position/size, atlas UV rect, RGBA color, rotation, z-layer, bindless `ImageHandle` + `SamplerHandle`).
2. Stably insertion-sorts instances by ascending `.z` (O(n) when layers are submitted mostly in order).
3. Copies sorted instances directly into `SliceRingBuffer QuadInstance` for the active `frame_id`.
4. Computes the orthographic view-projection matrix via `Camera2D` (`mosaic/src/render2d/camera.tess`) and writes `Camera2DUniform` into `RingBuffer Camera2DUniform`.
5. Executes `bound.draw 6 draw_count 0 0` using the inline `render2d_shader` vertex shader (which expands vertex indices `0..5` into rotated textured quads via BDA reads).

### Declarative Sprite Atlases (`SpriteAtlas`)

`SpriteAtlas` (`mosaic/src/render2d/atlas.tess`) supports both zero-copy declarative `.asset.tess` / `.tesspack` manifests (`SpriteAtlasAsset` loaded through `/grout/asset/AssetServer`) and pure-Tess RGBA TGA + JSON loading (`mosaic/src/render2d/tga.tess`).

### Hot-Reloadable Native `.so` Render Passes (`HotRenderPass`)

`HotRenderPass` (`mosaic/src/render2d/hot_pass.tess`) layers over `/grout/reload/NativeReloader` to compile, load, and hot-swap standalone `--emit=sharedlib` native render passes (such as `mosaic/examples/sandbox/overlay_pass.tess`):

- Passes receive a stable C-ABI `RenderPassCtx` struct containing viewport/camera metadata, elapsed time, and a `submit_quad_fn` callback into the active `RenderQueue`.
- On source modification, `HotRenderPass.pollReload` compiles a versioned shared library, captures outgoing state via `tess_host_mod_export_state`, loads the new `.so`, restores state via `tess_host_mod_on_reload`, and rolls back on compile or ABI failures.

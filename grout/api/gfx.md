# Module `/grout/gfx`

Layer 2 portable GPU shader and resource loader contract (`/grout/gfx`).

Provides:
- Portable GPU handle types and Vulkan/WebGPU-compatible resource/pass descriptors
- Compiler-lowered boundary effect `GroutGfx` (`effect [/attr/abi "grout.gfx"]`)
- Freestanding `GfxRecorder RM` backend and `/grout/reload/ShaderPipelineSwapper` bridge
- Dual native/`wasm32` trusted plugin facade (`PluginEffects`, `TrustedPluginCallbacks`, `runPluginHost`).

| Item | Kind | Summary |
| --- | --- | --- |
| [`AddressMode`](#addressmode) | Type | Texture coordinate wrapping mode. |
| [`BindEntry`](#bindentry) | Type | Single resource binding inside a descriptor set / WebGPU bind group. |
| [`BindGroupHandle`](#bindgrouphandle) | Type | Opaque 32-bit handle identifying a descriptor set / WebGPU bind group. |
| [`BindResourceKind`](#bindresourcekind) | Type | Resource kind placed in a portable descriptor set / WebGPU bind group entry. |
| [`BlendMode`](#blendmode) | Type | Color attachment blending preset for render pipelines. |
| [`BufferDesc`](#bufferdesc) | Type | Creation parameters for a portable GPU buffer. |
| [`BufferHandle`](#bufferhandle) | Type | Opaque 32-bit handle identifying a GPU buffer (uniform, storage, vertex, or index). |
| [`ComputePipelineDesc`](#computepipelinedesc) | Type | Creation parameters for a portable compute pipeline backed by an inline shader. |
| [`CullMode`](#cullmode) | Type | Face culling mode for render pipelines. |
| [`FilterMode`](#filtermode) | Type | Texture magnification and minification filter mode. |
| [`GfxRecorder`](#gfxrecorder) | Type | Freestanding in-memory `GroutGfx` recording and validation backend for native and `wasm32` hosts. |
| [`GroutGfx`](#groutgfx) | Effect | Compiler-lowered boundary effect (`"grout.gfx"`) exposing portable inline-shader and GPU resource operations. |
| [`LoadOp`](#loadop) | Type | Attachment load action at the start of a render pass. |
| [`PipelineHandle`](#pipelinehandle) | Type | Opaque 32-bit handle identifying a compiled render or compute pipeline. |
| [`PluginEffects`](#plugineffects) | Type | Canonical portable effect row available to both sandboxed Wasm mods and trusted native plugins. |
| [`PluginFrameFn`](#pluginframefn) | Type | Function-pointer type for a per-frame plugin update callback taking `dt` seconds and returning a status/count word. |
| [`PluginLifecycleFn`](#pluginlifecyclefn) | Type | Function-pointer type for a zero-argument plugin lifecycle callback (`on_load` / `on_unload`). |
| [`PluginRenderFn`](#pluginrenderfn) | Type | Function-pointer type for a per-frame plugin render callback taking elapsed time in seconds. |
| [`PluginRuntimeMode`](#pluginruntimemode) | Type | Execution mode selected for a dual-target extension. |
| [`PrimitiveTopology`](#primitivetopology) | Type | Geometry assembly topology for render pipelines. |
| [`RecordedBuffer`](#recordedbuffer) | Type | Recorded metadata for one buffer registered with `GfxRecorder`. |
| [`RecordedCommand`](#recordedcommand) | Type | Compact recorded render or compute pass command entry. |
| [`RecordedCommandKind`](#recordedcommandkind) | Type | Command classification recorded by `GfxRecorder` for pass and submission verification. |
| [`RecordedPipeline`](#recordedpipeline) | Type | Recorded metadata for one render or compute pipeline registered with `GfxRecorder`. |
| [`RecordedShader`](#recordedshader) | Type | Recorded metadata for one shader registered with `GfxRecorder`. |
| [`RenderPassDesc`](#renderpassdesc) | Type | Parameters opening a portable render pass. |
| [`RenderPipelineDesc`](#renderpipelinedesc) | Type | Creation parameters for a portable graphics render pipeline backed by an inline shader. |
| [`SamplerDesc`](#samplerdesc) | Type | Creation parameters for a portable GPU sampler. |
| [`SamplerHandle`](#samplerhandle) | Type | Opaque 32-bit handle identifying a GPU texture sampler. |
| [`ShaderHandle`](#shaderhandle) | Type | Opaque 32-bit handle identifying a registered SPIR-V / WGSL shader module. |
| [`StoreOp`](#storeop) | Type | Attachment store action at the end of a render pass. |
| [`TextureDesc`](#texturedesc) | Type | Creation parameters for a portable 2D GPU texture. |
| [`TextureFormat`](#textureformat) | Type | Portable pixel format supported across Vulkan 1.3 and WebGPU backends. |
| [`TextureHandle`](#texturehandle) | Type | Opaque 32-bit handle identifying a 2D GPU texture or render target. |
| [`TrustedHostContext`](#trustedhostcontext) | Type | Host context bundle binding a Simulation World, `GfxRecorder`, and `WindowState` for trusted native execution. |
| [`TrustedPluginCallbacks`](#trustedplugincallbacks) | Type | Portable lifecycle callback table exported by a trusted native plugin (mirroring Wasm guest exports). |
| [`buf_usage_copy_dst`](#buf_usage_copy_dst) | Constant | Buffer usage flag: copy/transfer destination (`writeBuffer` target). |
| [`buf_usage_copy_src`](#buf_usage_copy_src) | Constant | Buffer usage flag: copy/transfer source. |
| [`buf_usage_index`](#buf_usage_index) | Constant | Buffer usage flag: index buffer. |
| [`buf_usage_indirect`](#buf_usage_indirect) | Constant | Buffer usage flag: indirect draw/dispatch argument buffer. |
| [`buf_usage_storage`](#buf_usage_storage) | Constant | Buffer usage flag: storage buffer (`'Storage`). |
| [`buf_usage_uniform`](#buf_usage_uniform) | Constant | Buffer usage flag: uniform buffer (`'Uniform`). |
| [`buf_usage_vertex`](#buf_usage_vertex) | Constant | Buffer usage flag: vertex attribute input buffer. |
| [`contract`](#contract) | Constant | Core portable GPU handles, descriptors, `GroutGfx` boundary effect, and `GfxRecorder` submodule. |
| [`invokeTrustedFrame`](#invoketrustedframe) | Function | Invoke `plugin.on_frame dt` natively inside `ctx`, returning `0` when `on_frame == null`. |
| [`invokeTrustedLoad`](#invoketrustedload) | Function | Invoke `plugin.on_load` natively inside `ctx` (no-op when `on_load == null`). |
| [`invokeTrustedRender`](#invoketrustedrender) | Function | Invoke `plugin.on_render time_s` natively inside `ctx` (no-op when `on_render == null`). |
| [`invokeTrustedUnload`](#invoketrustedunload) | Function | Invoke `plugin.on_unload` natively inside `ctx` (no-op when `on_unload == null`). |
| [`makeDualModeExtension`](#makedualmodeextension) | Function | Build a `/grout/reload/DualModeExtension RM` pairing a trusted native `NativeExtensionDesc RM` (used when `dev_mode == false`) with a hot-reloadable Wasm source entry (used when `dev_mode == true`). |
| [`makeHostContext`](#makehostcontext) | Function | Construct a `TrustedHostContext` inferring all pointer regions automatically. |
| [`module_version`](#module_version) | Constant | Version tag of the `/grout/gfx` module contract. |
| [`pushConstants`](#pushconstants) | Function | Upload a typed push-constant value `value` at byte `offset`. |
| [`registerEmbeddedShader`](#registerembeddedshader) | Function | Register a decoded `tess.shaders` Wasm custom-section entry through `GroutGfx`. |
| [`registerShaderBlob`](#registershaderblob) | Function | Register an inline `shader.` or `/gpu/ShaderBlob` through `GroutGfx` (zero-copy over SPIR-V words). |
| [`runPluginHost`](#runpluginhost) | Function | Discharge `PluginEffects` (`GroutEcs`, `GroutGfx`, `GroutWindow`, `GroutInput`) natively via zero-overhead `where` handlers. |
| [`runRecorderShaderSwapper`](#runrecordershaderswapper) | Function | Discharge `/grout/reload/ShaderPipelineSwapper RM` against a live `GfxRecorder RM`, replacing existing shaders in place or registering new inline shaders discovered during hot reload. |
| [`runWithGfxRecorder`](#runwithgfxrecorder) | Function | Discharge `GroutGfx` against a freestanding `GfxRecorder RM` via a zero-overhead `where` handler. |
| [`tex_usage_copy_dst`](#tex_usage_copy_dst) | Constant | Texture usage flag: copy/transfer destination (`writeTexture` target). |
| [`tex_usage_copy_src`](#tex_usage_copy_src) | Constant | Texture usage flag: copy/transfer source. |
| [`tex_usage_render_attachment`](#tex_usage_render_attachment) | Constant | Texture usage flag: color or depth render pass attachment. |
| [`tex_usage_sampled`](#tex_usage_sampled) | Constant | Texture usage flag: shader sampled texture (`Image2D`). |
| [`tex_usage_storage`](#tex_usage_storage) | Constant | Texture usage flag: shader storage texture. |
| [`trusted_plugin`](#trusted_plugin) | Constant | Dual-target native/`wasm32` trusted plugin callbacks and host runner submodule. |
| [`withComputePass`](#withcomputepass) | Function | Execute `body` inside a scoped compute pass, always closing the pass via `defer`. |
| [`withRenderPass`](#withrenderpass) | Function | Execute `body` inside a scoped render pass, always closing the pass via `defer`. |
| [`writeUniform`](#writeuniform) | Function | Upload a typed value `value` into GPU buffer `handle` at byte `offset`. |

## Effects

### `GroutGfx`

```tess
GroutGfx = effect
```

Compiler-lowered boundary effect (`"grout.gfx"`) exposing portable inline-shader and GPU resource operations.

**Operations**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `registerShader` | `fun $R: Region, ptr R slice U8, enum [Attr backing U8] { .spirv32 = 0, .spirv64 = 1 }, U64, $R1: Region, ptr R1 slice U8, $R2: Region, ptr R2 slice U8 -> ShaderHandle with [/mem/Read R, /mem/Read R2, /mem/Read R1]` | Register a compiled SPIR-V 1.6 shader binary and reflection manifest, returning a `ShaderHandle`. |
| `replaceShader` | `fun ShaderHandle, U64, $R: Region, ptr R slice U8, $R1: Region, ptr R1 slice U8 -> Bool with [/mem/Read R, /mem/Read R1]` | Replace an existing shader's SPIR-V bytecode and manifest in place for live `HotPipeline` reload. |
| `destroyShader` | `fun ShaderHandle -> ()` | Release a registered shader handle. |
| `createBuffer` | `fun BufferDesc -> BufferHandle` | Allocate a GPU buffer matching `desc`. |
| `writeBuffer` | `fun BufferHandle, U32, $R: Region, ptr R slice U8 -> () with [/mem/Read R]` | Upload raw `data` bytes into `handle` starting at byte `offset`. |
| `destroyBuffer` | `fun BufferHandle -> ()` | Release a GPU buffer handle. |
| `createTexture` | `fun TextureDesc -> TextureHandle` | Allocate a 2D GPU texture matching `desc`. |
| `writeTexture` | `fun TextureHandle, U32, U32, $R: Region, ptr R slice U8 -> () with [/mem/Read R]` | Upload tightly packed RGBA/texel `pixels` into `handle`. |
| `writeTextureRegion` | `fun TextureHandle, U32, U32, U32, U32, U32, $R: Region, ptr R slice U8 -> () with [/mem/Read R]` | Upload a sub-rectangle `(x, y, width, height)` of texel `pixels` with row stride `bytes_per_row` into `handle`. |
| `destroyTexture` | `fun TextureHandle -> ()` | Release a GPU texture handle. |
| `createSampler` | `fun SamplerDesc -> SamplerHandle` | Create a GPU texture sampler matching `desc`. |
| `destroySampler` | `fun SamplerHandle -> ()` | Release a GPU sampler handle. |
| `createRenderPipeline` | `fun RenderPipelineDesc -> PipelineHandle` | Create a graphics render pipeline from `desc`. |
| `createComputePipeline` | `fun ComputePipelineDesc -> PipelineHandle` | Create a compute pipeline from `desc`. |
| `destroyPipeline` | `fun PipelineHandle -> ()` | Release a render or compute pipeline handle. |
| `createBindGroup` | `fun U32, $R: Region, ptr R slice BindEntry -> BindGroupHandle with [/mem/Read R]` | Create a descriptor set / bind group at `set_index` with `entries`. |
| `destroyBindGroup` | `fun BindGroupHandle -> ()` | Release a bind group handle. |
| `surfaceWidth` | `fun () -> U32` | Return the current presentation surface width in physical pixels. |
| `surfaceHeight` | `fun () -> U32` | Return the current presentation surface height in physical pixels. |
| `beginRenderPass` | `fun RenderPassDesc -> ()` | Open a render pass targeting `desc.target` (or the swapchain when `TextureHandle.swapchain`). |
| `setPipeline` | `fun PipelineHandle -> ()` | Bind `pipeline` inside the active render or compute pass. |
| `setBindGroup` | `fun U32, BindGroupHandle -> ()` | Bind `group` to descriptor set / `@group(set_index)` inside the active pass. |
| `setPushConstants` | `fun U32, $R: Region, ptr R slice U8 -> () with [/mem/Read R]` | Upload inline push-constant bytes at `offset` (Vulkan native push constants / WebGPU uniform fallback). |
| `setVertexBuffer` | `fun U32, BufferHandle, U32 -> ()` | Bind vertex buffer `buffer` at input `slot` starting at byte `offset`. |
| `setScissorRect` | `fun U32, U32, U32, U32 -> ()` | Restrict fragment rasterization to physical pixel rectangle `(x, y, width, height)` inside the active render pass. |
| `draw` | `fun U32, U32, U32, U32 -> ()` | Issue a non-indexed instanced draw call inside the active render pass. |
| `endRenderPass` | `fun () -> ()` | Close the active render pass. |
| `beginComputePass` | `fun () -> ()` | Open a compute pass. |
| `dispatch` | `fun U32, U32, U32 -> ()` | Dispatch `(workgroups_x, workgroups_y, workgroups_z)` compute workgroups inside the active compute pass. |
| `endComputePass` | `fun () -> ()` | Close the active compute pass. |

## Types

### `AddressMode`

```tess
AddressMode = AddressMode
```

Texture coordinate wrapping mode.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.clamp_to_edge` | `0` | Clamp coordinates to `[0, 1]`. |
| `.repeat` | `1` | Tile / repeat coordinates modulo `1`. |
| `.mirror_repeat` | `2` | Mirror-repeat coordinates across integer boundaries. |

### `BindEntry`

```tess
BindEntry = BindEntry
```

Single resource binding inside a descriptor set / WebGPU bind group.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.binding` | `U32` | Binding slot index (`@binding(N)` / `/attr/binding set N`). |
| `.kind` | `BindResourceKind` | Resource classification. |
| `.resource_id` | `U32` | Underlying 32-bit handle (`BufferHandle.raw ()`, `TextureHandle.raw ()`, or `SamplerHandle.raw ()`). |
| `.offset` | `U32` | Byte offset within a buffer resource (`0` for textures/samplers). |
| `.size` | `U32` | Bound byte range within a buffer (`0` binds the entire remaining buffer). |

### `BindGroupHandle`

```tess
BindGroupHandle = newtype U32
```

Opaque 32-bit handle identifying a descriptor set / WebGPU bind group.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `invalid` | `BindGroupHandle` | Sentinel invalid bind group handle (`0`). |
| `raw` | `fun self: BindGroupHandle -> U32` | Return the underlying 32-bit handle value. |
| `isValid` | `fun self: BindGroupHandle -> Bool` | Return `true` when this handle is non-zero. |

### `BindResourceKind`

```tess
BindResourceKind = BindResourceKind
```

Resource kind placed in a portable descriptor set / WebGPU bind group entry.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.uniform_buffer` | `0` | Uniform buffer binding (`BufferHandle`). |
| `.storage_buffer` | `1` | Storage buffer binding (`BufferHandle`). |
| `.sampled_texture` | `2` | Sampled 2D texture binding (`TextureHandle`). |
| `.sampler` | `3` | Texture sampler binding (`SamplerHandle`). |

### `BlendMode`

```tess
BlendMode = BlendMode
```

Color attachment blending preset for render pipelines.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.opaque` | `0` | Overwrite destination color without blending. |
| `.alpha` | `1` | Standard non-premultiplied alpha blending (`src_alpha`, `1 - src_alpha`). |
| `.additive` | `2` | Additive blending (`src_alpha`, `1`). |
| `.premultiplied` | `3` | Premultiplied alpha blending (`1`, `1 - src_alpha`). |

### `BufferDesc`

```tess
BufferDesc = BufferDesc
```

Creation parameters for a portable GPU buffer.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.size_bytes` | `U32` | Buffer size in bytes (rounded up by the backend if alignment requires it). |
| `.usage` | `U32` | Bitwise OR of `buf_usage_*` flags. |

### `BufferHandle`

```tess
BufferHandle = newtype U32
```

Opaque 32-bit handle identifying a GPU buffer (uniform, storage, vertex, or index).

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `invalid` | `BufferHandle` | Sentinel invalid buffer handle (`0`). |
| `raw` | `fun self: BufferHandle -> U32` | Return the underlying 32-bit handle value. |
| `isValid` | `fun self: BufferHandle -> Bool` | Return `true` when this handle is non-zero. |

### `ComputePipelineDesc`

```tess
ComputePipelineDesc = ComputePipelineDesc
```

Creation parameters for a portable compute pipeline backed by an inline shader.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.shader` | `ShaderHandle` | Registered shader handle providing a compute entry point. |

### `CullMode`

```tess
CullMode = CullMode
```

Face culling mode for render pipelines.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.none` | `0` | Render both front and back faces. |
| `.front` | `1` | Cull front-facing triangles. |
| `.back` | `2` | Cull back-facing triangles. |

### `FilterMode`

```tess
FilterMode = FilterMode
```

Texture magnification and minification filter mode.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.nearest` | `0` | Point / nearest-neighbor sampling. |
| `.linear` | `1` | Bilinear linear interpolation. |

### `GfxRecorder`

```tess
GfxRecorder : fun RM: Region -> Type
```

Freestanding in-memory `GroutGfx` recording and validation backend for native and `wasm32` hosts.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.surface_width` | `U32` | Simulated presentation surface width in pixels. |
| `.surface_height` | `U32` | Simulated presentation surface height in pixels. |
| `.shaders` | `ArrayList RM RecordedShader` | Registered shader records. |
| `.buffers` | `ArrayList RM RecordedBuffer` | Registered buffer records. |
| `.pipelines` | `ArrayList RM RecordedPipeline` | Registered pipeline records. |
| `.commands` | `ArrayList RM RecordedCommand` | Recorded render/compute commands. |
| `.last_buffer_write` | `ArrayList RM U8` | Last bytes written via `writeBuffer` (useful for uniform layout assertions). |
| `.last_clear_color` | `vec 4 F32` | Last clear color observed in `beginRenderPass`. |
| `.next_shader_id` | `U32` | Next monotonic handle counters. |
| `.next_buffer_id` | `U32` |  |
| `.next_texture_id` | `U32` |  |
| `.next_sampler_id` | `U32` |  |
| `.next_pipeline_id` | `U32` |  |
| `.next_bind_group_id` | `U32` |  |
| `.textures_created` | `U32` | Aggregate resource and pass counters. |
| `.texture_region_writes` | `U32` |  |
| `.texture_bytes_written` | `U64` |  |
| `.samplers_created` | `U32` |  |
| `.bind_groups_created` | `U32` |  |
| `.draw_count` | `U32` |  |
| `.dispatch_count` | `U32` |  |
| `.scissor_count` | `U32` |  |
| `.in_render_pass` | `Bool` |  |
| `.in_compute_pass` | `Bool` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun width: U32, height: U32 -> GfxRecorder RM` | Initialize a new `GfxRecorder` with presentation dimensions `(width, height)`. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (GfxRecorder RM) -> () with [/mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Write Rs, Alloc RM]` | Release all recorded lists and buffers. |
| `clearCommands` | `fun $Rs: Region, self: ptr Rs (GfxRecorder RM) -> () with [/mem/Read Rs, /mem/Write Rs]` | Clear recorded commands and frame draw/dispatch counters while preserving GPU resources. |
| `findShaderPtr` | `fun $Rs: Region, self: ptr Rs (GfxRecorder RM), handle: ShaderHandle -> opt ptr RM RecordedShader with [/mem/Read RM, /mem/Read Rs]` | Look up a recorded shader by `handle`. |
| `findShaderByNamePtr` | `fun $Rs: Region, self: ptr Rs (GfxRecorder RM), $Rn: Region, name: ptr Rn slice U8 -> opt ptr RM RecordedShader with [/mem/Read RM, /mem/Read Rs, /mem/Read Rn]` | Look up an alive recorded shader by `name`. |
| `findBufferPtr` | `fun $Rs: Region, self: ptr Rs (GfxRecorder RM), handle: BufferHandle -> opt ptr RM RecordedBuffer with [/mem/Read RM, /mem/Read Rs]` | Look up a recorded buffer by `handle`. |
| `aliveShaderCount` | `fun $Rs: Region, self: ptr Rs (GfxRecorder RM) -> U32 with [/mem/Read RM, /mem/Read Rs]` | Return the number of currently alive registered shaders. |
| `commandCount` | `fun $Rs: Region, self: ptr Rs (GfxRecorder RM) -> USize with [/mem/Read Rs]` | Return the total number of recorded commands. |
| `lastWriteBytes` | `fun $Rs: Region, self: ptr Rs (GfxRecorder RM) -> ptr RM slice U8 with [/mem/Read RM, /mem/Read Rs]` | Borrow the raw bytes from the most recent `writeBuffer` upload. |

### `LoadOp`

```tess
LoadOp = LoadOp
```

Attachment load action at the start of a render pass.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.clear` | `0` | Clear the attachment to the pass clear color. |
| `.load` | `1` | Preserve existing attachment contents. |

### `PipelineHandle`

```tess
PipelineHandle = newtype U32
```

Opaque 32-bit handle identifying a compiled render or compute pipeline.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `invalid` | `PipelineHandle` | Sentinel invalid pipeline handle (`0`). |
| `raw` | `fun self: PipelineHandle -> U32` | Return the underlying 32-bit handle value. |
| `isValid` | `fun self: PipelineHandle -> Bool` | Return `true` when this handle is non-zero. |

### `PluginEffects`

```tess
PluginEffects : Row
```

Canonical portable effect row available to both sandboxed Wasm mods and trusted native plugins.

### `PluginFrameFn`

```tess
PluginFrameFn = PluginFrameFn
```

Function-pointer type for a per-frame plugin update callback taking `dt` seconds and returning a status/count word.

### `PluginLifecycleFn`

```tess
PluginLifecycleFn = PluginLifecycleFn
```

Function-pointer type for a zero-argument plugin lifecycle callback (`on_load` / `on_unload`).

### `PluginRenderFn`

```tess
PluginRenderFn = PluginRenderFn
```

Function-pointer type for a per-frame plugin render callback taking elapsed time in seconds.

### `PluginRuntimeMode`

```tess
PluginRuntimeMode = PluginRuntimeMode
```

Execution mode selected for a dual-target extension.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.trusted_native` | `0` | Statically linked native code executed directly via zero-overhead `where` handlers. |
| `.sandboxed_wasm` | `1` | Sandboxed WebAssembly module executed inside Wasmtime or a browser WebGPU host. |

### `PrimitiveTopology`

```tess
PrimitiveTopology = PrimitiveTopology
```

Geometry assembly topology for render pipelines.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.triangle_list` | `0` | Independent triangles (3 vertices per triangle). |
| `.triangle_strip` | `1` | Connected triangle strip. |
| `.line_list` | `2` | Independent line segments. |
| `.point_list` | `3` | Individual point primitives. |

### `RecordedBuffer`

```tess
RecordedBuffer = RecordedBuffer
```

Recorded metadata for one buffer registered with `GfxRecorder`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.handle` | `BufferHandle` | Allocated buffer handle. |
| `.size_bytes` | `U32` | Buffer size in bytes. |
| `.usage` | `U32` | Buffer usage bitmask. |
| `.write_count` | `U32` | Number of `writeBuffer` calls targeting this buffer. |
| `.bytes_written` | `U64` | Total bytes uploaded via `writeBuffer`. |
| `.alive` | `Bool` | `true` while the handle has not been destroyed. |

### `RecordedCommand`

```tess
RecordedCommand = RecordedCommand
```

Compact recorded render or compute pass command entry.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.kind` | `RecordedCommandKind` | Command category. |
| `.arg0` | `U32` | Primary argument (pipeline/group/slot/vertex_count/workgroups_x). |
| `.arg1` | `U32` | Secondary argument (group/buffer/instance_count/workgroups_y). |
| `.arg2` | `U32` | Tertiary argument (offset/first_vertex/workgroups_z). |
| `.arg3` | `U32` | Quaternary argument (first_instance). |

### `RecordedCommandKind`

```tess
RecordedCommandKind = RecordedCommandKind
```

Command classification recorded by `GfxRecorder` for pass and submission verification.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.begin_render_pass` | `0` | `beginRenderPass` command. |
| `.set_pipeline` | `1` | `setPipeline` command. |
| `.set_bind_group` | `2` | `setBindGroup` command. |
| `.set_push_constants` | `3` | `setPushConstants` command. |
| `.set_vertex_buffer` | `4` | `setVertexBuffer` command. |
| `.draw` | `5` | `draw` command. |
| `.end_render_pass` | `6` | `endRenderPass` command. |
| `.begin_compute_pass` | `7` | `beginComputePass` command. |
| `.dispatch` | `8` | `dispatch` command. |
| `.end_compute_pass` | `9` | `endComputePass` command. |
| `.set_scissor_rect` | `10` | `setScissorRect` command (`arg0=x`, `arg1=y`, `arg2=width`, `arg3=height`). |

### `RecordedPipeline`

```tess
RecordedPipeline = RecordedPipeline
```

Recorded metadata for one render or compute pipeline registered with `GfxRecorder`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.handle` | `PipelineHandle` | Allocated pipeline handle. |
| `.shader` | `ShaderHandle` | Backing shader handle. |
| `.is_compute` | `Bool` | `true` for a compute pipeline, `false` for a graphics render pipeline. |
| `.color_format` | `TextureFormat` | Target color format (graphics pipelines only). |
| `.alive` | `Bool` | `true` while the handle has not been destroyed. |

### `RecordedShader`

```tess
RecordedShader = RecordedShader
```

Recorded metadata for one shader registered with `GfxRecorder`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.handle` | `ShaderHandle` | Allocated shader handle. |
| `.name` | `ShortName` | Short UTF-8 shader name. |
| `.target` | `enum [Attr backing U8] { .spirv32 = 0, .spirv64 = 1 }` | SPIR-V target architecture (`.spirv32` or `.spirv64`). |
| `.spv_hash` | `U64` | Latest deterministic 64-bit `spv_hash`. |
| `.spv_byte_len` | `U32` | Byte length of the latest SPIR-V payload. |
| `.manifest_byte_len` | `U32` | Byte length of the latest `.tess-spv.json` reflection manifest. |
| `.replace_count` | `U32` | Number of live `replaceShader` swaps applied to this handle. |
| `.alive` | `Bool` | `true` while the handle has not been destroyed. |

### `RenderPassDesc`

```tess
RenderPassDesc = RenderPassDesc
```

Parameters opening a portable render pass.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.target` | `TextureHandle` | Target texture handle (`TextureHandle.swapchain` targets the active presentation surface). |
| `.load_op` | `LoadOp` | Color load operation. |
| `.store_op` | `StoreOp` | Color store operation. |
| `.clear_r` | `F32` | Clear color red channel (`[0.0, 1.0]`). |
| `.clear_g` | `F32` | Clear color green channel (`[0.0, 1.0]`). |
| `.clear_b` | `F32` | Clear color blue channel (`[0.0, 1.0]`). |
| `.clear_a` | `F32` | Clear color alpha channel (`[0.0, 1.0]`). |

### `RenderPipelineDesc`

```tess
RenderPipelineDesc = RenderPipelineDesc
```

Creation parameters for a portable graphics render pipeline backed by an inline shader.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.shader` | `ShaderHandle` | Registered shader handle providing vertex and fragment entry points. |
| `.color_format` | `TextureFormat` | Target color attachment format (`.surface_preferred` matches the active swapchain/canvas). |
| `.topology` | `PrimitiveTopology` | Primitive assembly topology. |
| `.blend` | `BlendMode` | Color blending preset. |
| `.cull` | `CullMode` | Triangle face culling mode. |
| `.depth_test` | `Bool` | Enable depth testing. |
| `.depth_write` | `Bool` | Enable depth buffer writes. |

### `SamplerDesc`

```tess
SamplerDesc = SamplerDesc
```

Creation parameters for a portable GPU sampler.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.min_filter` | `FilterMode` | Minification filter. |
| `.mag_filter` | `FilterMode` | Magnification filter. |
| `.address_u` | `AddressMode` | Horizontal U address mode. |
| `.address_v` | `AddressMode` | Vertical V address mode. |

### `SamplerHandle`

```tess
SamplerHandle = newtype U32
```

Opaque 32-bit handle identifying a GPU texture sampler.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `invalid` | `SamplerHandle` | Sentinel invalid sampler handle (`0`). |
| `raw` | `fun self: SamplerHandle -> U32` | Return the underlying 32-bit handle value. |
| `isValid` | `fun self: SamplerHandle -> Bool` | Return `true` when this handle is non-zero. |

### `ShaderHandle`

```tess
ShaderHandle = newtype U32
```

Opaque 32-bit handle identifying a registered SPIR-V / WGSL shader module.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `invalid` | `ShaderHandle` | Sentinel invalid shader handle (`0`). |
| `raw` | `fun self: ShaderHandle -> U32` | Return the underlying 32-bit handle value. |
| `isValid` | `fun self: ShaderHandle -> Bool` | Return `true` when this handle is non-zero. |

### `StoreOp`

```tess
StoreOp = StoreOp
```

Attachment store action at the end of a render pass.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.store` | `0` | Store rendered results to memory. |
| `.discard` | `1` | Discard results after the pass finishes. |

### `TextureDesc`

```tess
TextureDesc = TextureDesc
```

Creation parameters for a portable 2D GPU texture.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.width` | `U32` | Texture width in texels. |
| `.height` | `U32` | Texture height in texels. |
| `.format` | `TextureFormat` | Texel format. |
| `.usage` | `U32` | Bitwise OR of `tex_usage_*` flags. |
| `.mip_levels` | `U32` | Mipmap level count (`1` for non-mipmapped textures). |

### `TextureFormat`

```tess
TextureFormat = TextureFormat
```

Portable pixel format supported across Vulkan 1.3 and WebGPU backends.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.rgba8_unorm` | `0` | 8-bit unsigned normalized RGBA (`VK_FORMAT_R8G8B8A8_UNORM` / `rgba8unorm`). |
| `.rgba8_srgb` | `1` | 8-bit sRGB RGBA (`VK_FORMAT_R8G8B8A8_SRGB` / `rgba8unorm-srgb`). |
| `.bgra8_unorm` | `2` | 8-bit unsigned normalized BGRA (`VK_FORMAT_B8G8R8A8_UNORM` / `bgra8unorm`). |
| `.bgra8_srgb` | `3` | 8-bit sRGB BGRA (`VK_FORMAT_B8G8R8A8_SRGB` / `bgra8unorm-srgb`). |
| `.rgba16_float` | `4` | 16-bit floating-point RGBA (`rgba16float`). |
| `.rgba32_float` | `5` | 32-bit floating-point RGBA (`rgba32float`). |
| `.r8_unorm` | `6` | Single-channel 8-bit unsigned normalized red (`r8unorm`). |
| `.depth32_float` | `7` | 32-bit floating-point depth buffer (`depth32float`). |
| `.depth24_plus_stencil8` | `8` | 24-bit depth + 8-bit stencil buffer (`depth24plus-stencil8`). |
| `.surface_preferred` | `9` | Backend-preferred presentation swapchain format (resolved by host at pipeline creation). |

### `TextureHandle`

```tess
TextureHandle = newtype U32
```

Opaque 32-bit handle identifying a 2D GPU texture or render target.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `invalid` | `TextureHandle` | Sentinel handle (`0`) representing the active swapchain or canvas surface in a render pass. |
| `swapchain` | `TextureHandle` | Alias for the active presentation surface (`TextureHandle 0`). |
| `raw` | `fun self: TextureHandle -> U32` | Return the underlying 32-bit handle value. |
| `isValid` | `fun self: TextureHandle -> Bool` | Return `true` when this handle refers to an explicitly allocated texture. |

### `TrustedHostContext`

```tess
TrustedHostContext : fun
    RM: Region
    RSlab: Region
    Rw: Region
    Rg: Region
    Rwin: Region
-> Type
```

Host context bundle binding a Simulation World, `GfxRecorder`, and `WindowState` for trusted native execution.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.world` | `ptr Rw (World RM RSlab)` | Active Simulation World discharging `GroutEcs`. |
| `.gfx` | `ptr Rg (GfxRecorder RM)` | Active GPU recorder/backend discharging `GroutGfx`. |
| `.window` | `ptr Rwin WindowState` | Active window and input state discharging `GroutWindow` and `GroutInput`. |

### `TrustedPluginCallbacks`

```tess
TrustedPluginCallbacks = TrustedPluginCallbacks
```

Portable lifecycle callback table exported by a trusted native plugin (mirroring Wasm guest exports).

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.id` | `ptr 'Constant slice U8` | Human-readable plugin identifier matching its `ModManifest.id`. |
| `.on_load` | `opt PluginLifecycleFn` | Optional startup callback mirroring Wasm `on_load`. |
| `.on_frame` | `opt PluginFrameFn` | Optional per-frame update callback mirroring Wasm `on_frame`. |
| `.on_render` | `opt PluginRenderFn` | Optional per-frame render callback mirroring Wasm `on_render`. |
| `.on_unload` | `opt PluginLifecycleFn` | Optional teardown callback mirroring Wasm `on_unload`. |

## Constants

### `buf_usage_copy_dst`

```tess
buf_usage_copy_dst : U32
```

Buffer usage flag: copy/transfer destination (`writeBuffer` target).

### `buf_usage_copy_src`

```tess
buf_usage_copy_src : U32
```

Buffer usage flag: copy/transfer source.

### `buf_usage_index`

```tess
buf_usage_index : U32
```

Buffer usage flag: index buffer.

### `buf_usage_indirect`

```tess
buf_usage_indirect : U32
```

Buffer usage flag: indirect draw/dispatch argument buffer.

### `buf_usage_storage`

```tess
buf_usage_storage : U32
```

Buffer usage flag: storage buffer (`'Storage`).

### `buf_usage_uniform`

```tess
buf_usage_uniform : U32
```

Buffer usage flag: uniform buffer (`'Uniform`).

### `buf_usage_vertex`

```tess
buf_usage_vertex : U32
```

Buffer usage flag: vertex attribute input buffer.

### `contract`

```tess
contract : Module
```

Core portable GPU handles, descriptors, `GroutGfx` boundary effect, and `GfxRecorder` submodule.

### `module_version`

```tess
module_version : U32
```

Version tag of the `/grout/gfx` module contract.

### `tex_usage_copy_dst`

```tess
tex_usage_copy_dst : U32
```

Texture usage flag: copy/transfer destination (`writeTexture` target).

### `tex_usage_copy_src`

```tess
tex_usage_copy_src : U32
```

Texture usage flag: copy/transfer source.

### `tex_usage_render_attachment`

```tess
tex_usage_render_attachment : U32
```

Texture usage flag: color or depth render pass attachment.

### `tex_usage_sampled`

```tess
tex_usage_sampled : U32
```

Texture usage flag: shader sampled texture (`Image2D`).

### `tex_usage_storage`

```tess
tex_usage_storage : U32
```

Texture usage flag: shader storage texture.

### `trusted_plugin`

```tess
trusted_plugin : Module
```

Dual-target native/`wasm32` trusted plugin callbacks and host runner submodule.

## Functions

### `invokeTrustedFrame`

```tess
invokeTrustedFrame : fun
    $RM: Region
    $RSlab: Region
    $Rw: Region
    $Rg: Region
    $Rwin: Region
    ctx: struct { .world: ptr Rw (World RM RSlab), .gfx: ptr Rg (GfxRecorder RM), .window: ptr Rwin WindowState }
    plugin: TrustedPluginCallbacks
    dt: F32
-> U32
    with [
        /ctrl/Err
        /mem/Read 'Shared
        /mem/Write 'Shared
        /mem/Read RM
        /mem/Read RSlab
        /mem/Write RM
        /mem/Read Rw
        /mem/Read Rg
        Alloc RM
        /mem/Write RSlab
        /mem/Read Rwin
        /mem/Write Rwin
        /mem/Write Rg
    ]
```

Invoke `plugin.on_frame dt` natively inside `ctx`, returning `0` when `on_frame == null`.

### `invokeTrustedLoad`

```tess
invokeTrustedLoad : fun
    $RM: Region
    $RSlab: Region
    $Rw: Region
    $Rg: Region
    $Rwin: Region
    ctx: struct { .world: ptr Rw (World RM RSlab), .gfx: ptr Rg (GfxRecorder RM), .window: ptr Rwin WindowState }
    plugin: TrustedPluginCallbacks
-> ()
    with [
        /ctrl/Err
        /mem/Read 'Shared
        /mem/Write 'Shared
        /mem/Read RM
        /mem/Read RSlab
        /mem/Write RM
        /mem/Read Rw
        /mem/Read Rg
        Alloc RM
        /mem/Write RSlab
        /mem/Read Rwin
        /mem/Write Rwin
        /mem/Write Rg
    ]
```

Invoke `plugin.on_load` natively inside `ctx` (no-op when `on_load == null`).

### `invokeTrustedRender`

```tess
invokeTrustedRender : fun
    $RM: Region
    $RSlab: Region
    $Rw: Region
    $Rg: Region
    $Rwin: Region
    ctx: struct { .world: ptr Rw (World RM RSlab), .gfx: ptr Rg (GfxRecorder RM), .window: ptr Rwin WindowState }
    plugin: TrustedPluginCallbacks
    time_s: F32
-> ()
    with [
        /ctrl/Err
        /mem/Read 'Shared
        /mem/Write 'Shared
        /mem/Read RM
        /mem/Read RSlab
        /mem/Write RM
        /mem/Read Rw
        /mem/Read Rg
        Alloc RM
        /mem/Write RSlab
        /mem/Read Rwin
        /mem/Write Rwin
        /mem/Write Rg
    ]
```

Invoke `plugin.on_render time_s` natively inside `ctx` (no-op when `on_render == null`).

### `invokeTrustedUnload`

```tess
invokeTrustedUnload : fun
    $RM: Region
    $RSlab: Region
    $Rw: Region
    $Rg: Region
    $Rwin: Region
    ctx: struct { .world: ptr Rw (World RM RSlab), .gfx: ptr Rg (GfxRecorder RM), .window: ptr Rwin WindowState }
    plugin: TrustedPluginCallbacks
-> ()
    with [
        /ctrl/Err
        /mem/Read 'Shared
        /mem/Write 'Shared
        /mem/Read RM
        /mem/Read RSlab
        /mem/Write RM
        /mem/Read Rw
        /mem/Read Rg
        Alloc RM
        /mem/Write RSlab
        /mem/Read Rwin
        /mem/Write Rwin
        /mem/Write Rg
    ]
```

Invoke `plugin.on_unload` natively inside `ctx` (no-op when `on_unload == null`).

### `makeDualModeExtension`

```tess
makeDualModeExtension : fun
    RM: Region
    native_desc: struct { .manifest: ModManifest RM, .kind: enum [Attr backing U8] { .builtin = 0, .native = 1, .wasm = 2 } = .native, .policy: struct { .owner_id: U32 = 0, .default_policy: enum [Attr backing U8] { .allow = 0, .deny = 1, .mock = 2, .attenuate = 3 } = .deny, .allow_fs_read: Bool = false, .allow_fs_write: Bool = false, .allow_net: Bool = false, .allow_ecs_write: Bool = true, .allow_gpu: Bool = false, .policy_hash: U64 = 0 } = struct { .owner_id: U32 = 0, .default_policy: enum [Attr backing U8] { .allow = 0, .deny = 1, .mock = 2, .attenuate = 3 } = .deny, .allow_fs_read: Bool = false, .allow_fs_write: Bool = false, .allow_net: Bool = false, .allow_ecs_write: Bool = true, .allow_gpu: Bool = false, .policy_hash: U64 = 0 } { .default_policy: .allow, .allow_ecs_write: true, .owner_id: 0, .allow_fs_read: false, .allow_fs_write: false, .allow_net: false, .allow_gpu: false, .policy_hash: 0 }, .user_ctx: opt ptr RM Opaque = null, .on_declare: opt ptr 'Constant (fun ptr RM (ModPhaseCtx RM), opt ptr RM Opaque -> () with [/ctrl/Err, /mem/Read RM, /mem/Write RM, Alloc RM, ModWasmBackend RM]) = null, .on_wire: opt ptr 'Constant (fun ptr RM (ModPhaseCtx RM), opt ptr RM Opaque -> () with [/ctrl/Err, /mem/Read RM, /mem/Write RM, Alloc RM, ModWasmBackend RM]) = null, .on_ready: opt ptr 'Constant (fun ptr RM (ModPhaseCtx RM), opt ptr RM Opaque -> () with [/ctrl/Err, /mem/Read RM, /mem/Write RM, Alloc RM, ModWasmBackend RM]) = null, .on_unload: opt ptr 'Constant (fun ptr RM (ModPhaseCtx RM), opt ptr RM Opaque -> () with [/ctrl/Err, /mem/Read RM, /mem/Write RM, Alloc RM, ModWasmBackend RM]) = null }
    $Rp: Region
    wasm_source_path: ptr Rp slice U8
-> DualModeExtension RM
    with [/ctrl/Err, /mem/Read RM, /mem/Write RM, /mem/Read Rp, Alloc RM]
```

Build a `/grout/reload/DualModeExtension RM` pairing a trusted native `NativeExtensionDesc RM`
(used when `dev_mode == false`) with a hot-reloadable Wasm source entry (used when `dev_mode == true`).

### `makeHostContext`

```tess
makeHostContext : fun
    $Rw: Region
    $RM: Region
    $RSlab: Region
    world: ptr Rw (World RM RSlab)
    $Rg: Region
    rec: ptr Rg (GfxRecorder RM)
    $Rwin: Region
    window: ptr Rwin WindowState
-> struct { .world: ptr Rw (World RM RSlab), .gfx: ptr Rg (GfxRecorder RM), .window: ptr Rwin WindowState }
```

Construct a `TrustedHostContext` inferring all pointer regions automatically.

### `pushConstants`

```tess
pushConstants : fun offset: U32, $T: Type, value: T -> () with [GroutGfx]
```

Upload a typed push-constant value `value` at byte `offset`.

### `registerEmbeddedShader`

```tess
registerEmbeddedShader : fun
    $Rw: Region
    entry: struct { .name: ptr Rw slice U8, .target: U32 = 0, .spv_hash: U64 = 0, .manifest_json: ptr Rw slice U8, .spv_bytes: ptr Rw slice U8 }
-> ShaderHandle
    with [/mem/Read Rw, GroutGfx]
```

Register a decoded `tess.shaders` Wasm custom-section entry through `GroutGfx`.

### `registerShaderBlob`

```tess
registerShaderBlob : fun
    blob: struct { .name: ptr 'Constant slice U8 = "", .target: enum [Attr backing U8] { .spirv32 = 0, .spirv64 = 1 } = .spirv32, .spirv: ptr 'Constant slice U32 = (fun R: Region, T: Type -> ptr R slice T. do a = /op/alloc_local 'local USize (/op/convert USize ((fun Type -> Alignment. /op/align_of U) T)); do p = /op/bit_cast (ptr R buffer T) a; (ptr R slice T)[p ..< 0 ..< 0]) 'Constant U32, .stages: ptr 'Constant slice struct { .name: ptr 'Constant slice U8 = "", .stage: enum [Attr backing U8] { .vertex = 0, .fragment = 1, .compute = 2 } = .compute, .workgroup_size: array 3 U32 = array 3 U32 [/op/convert U32 1, 1, 1] } = (fun R: Region, T: Type -> ptr R slice T. do a = /op/alloc_local 'local USize (/op/convert USize ((fun Type -> Alignment. /op/align_of U) T)); do p = /op/bit_cast (ptr R buffer T) a; (ptr R slice T)[p ..< 0 ..< 0]) 'Constant struct { .name: ptr 'Constant slice U8 = "", .stage: enum [Attr backing U8] { .vertex = 0, .fragment = 1, .compute = 2 } = .compute, .workgroup_size: array 3 U32 = array 3 U32 [/op/convert U32 1, 1, 1] }, .bindings: ptr 'Constant slice struct { .name: ptr 'Constant slice U8 = "", .set: U32 = 0, .binding: U32 = 0, .kind: enum [Attr backing U8] { .uniform_buffer = 0, .storage_buffer = 1, .sampled_image = 2, .sampler = 3, .sampled_image_array = 4, .sampler_array = 5, .uniform_constant = 6, .uniform_constant_array = 7 } = .uniform_buffer, .runtime_array: Bool = false, .non_writable: Bool = false, .type_name: ptr 'Constant slice U8 = "", .size_bytes: U64 = 0, .align_bytes: U64 = 0, .layout_hash: U64 = 0 } = (fun R: Region, T: Type -> ptr R slice T. do a = /op/alloc_local 'local USize (/op/convert USize ((fun Type -> Alignment. /op/align_of U) T)); do p = /op/bit_cast (ptr R buffer T) a; (ptr R slice T)[p ..< 0 ..< 0]) 'Constant struct { .name: ptr 'Constant slice U8 = "", .set: U32 = 0, .binding: U32 = 0, .kind: enum [Attr backing U8] { .uniform_buffer = 0, .storage_buffer = 1, .sampled_image = 2, .sampler = 3, .sampled_image_array = 4, .sampler_array = 5, .uniform_constant = 6, .uniform_constant_array = 7 } = .uniform_buffer, .runtime_array: Bool = false, .non_writable: Bool = false, .type_name: ptr 'Constant slice U8 = "", .size_bytes: U64 = 0, .align_bytes: U64 = 0, .layout_hash: U64 = 0 }, .push_constant: opt struct { .name: ptr 'Constant slice U8 = "", .type_name: ptr 'Constant slice U8 = "", .offset: U32 = 0, .size_bytes: U32 = 0, .align_bytes: U32 = 0, .layout_hash: U64 = 0 } = null, .manifest_json: ptr 'Constant slice U8 = "", .spv_hash: U64 = 0 }
-> ShaderHandle
    with [GroutGfx]
```

Register an inline `shader.` or `/gpu/ShaderBlob` through `GroutGfx` (zero-copy over SPIR-V words).

### `runPluginHost`

```tess
runPluginHost : fun
    $Rw: Region
    $RM: Region
    $RSlab: Region
    world: ptr Rw (World RM RSlab)
    $Rg: Region
    rec: ptr Rg (GfxRecorder RM)
    $Rwin: Region
    window: ptr Rwin WindowState
    $Out: Type
    $Rest: Row
    body: (fun () -> Out with [/ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, GroutEcs, GroutGfx, GroutWindow, GroutInput, ...Rest])
-> Out
    with [
        /ctrl/Err
        /mem/Read 'Shared
        /mem/Write 'Shared
        /mem/Read Rw
        /mem/Read RM
        /mem/Read RSlab
        /mem/Write RM
        Alloc RM
        /mem/Write RSlab
        /mem/Read Rwin
        /mem/Read Rg
        /mem/Write Rwin
        /mem/Write Rg
        ...Rest
    ]
```

Discharge `PluginEffects` (`GroutEcs`, `GroutGfx`, `GroutWindow`, `GroutInput`) natively via zero-overhead `where` handlers.

### `runRecorderShaderSwapper`

```tess
runRecorderShaderSwapper : fun
    RM: Region
    $Rr: Region
    rec: ptr Rr (GfxRecorder RM)
    $Out: Type
    $Rest: Row
    body: (fun () -> Out with [ShaderPipelineSwapper RM, ...Rest])
-> Out
    with [
        /ctrl/Err
        /mem/Read RM
        /mem/Read Rr
        /mem/Write RM
        Alloc RM
        /mem/Write Rr
        ...Rest
    ]
```

Discharge `/grout/reload/ShaderPipelineSwapper RM` against a live `GfxRecorder RM`, replacing
existing shaders in place or registering new inline shaders discovered during hot reload.

### `runWithGfxRecorder`

```tess
runWithGfxRecorder : fun
    $Rr: Region
    $RM: Region
    rec: ptr Rr (GfxRecorder RM)
    $Out: Type
    $Rest: Row
    body: (fun () -> Out with [GroutGfx, ...Rest])
-> Out
    with [
        /ctrl/Err
        /mem/Read Rr
        /mem/Read RM
        /mem/Write Rr
        /mem/Write RM
        Alloc RM
        ...Rest
    ]
```

Discharge `GroutGfx` against a freestanding `GfxRecorder RM` via a zero-overhead `where` handler.

### `withComputePass`

```tess
withComputePass : fun
    $Out: Type
    $Rest: Row
    body: (fun () -> Out with [GroutGfx, ...Rest])
-> Out
    with [GroutGfx, ...Rest]
```

Execute `body` inside a scoped compute pass, always closing the pass via `defer`.

### `withRenderPass`

```tess
withRenderPass : fun
    desc: RenderPassDesc
    $Out: Type
    $Rest: Row
    body: (fun () -> Out with [GroutGfx, ...Rest])
-> Out
    with [GroutGfx, ...Rest]
```

Execute `body` inside a scoped render pass, always closing the pass via `defer`.

### `writeUniform`

```tess
writeUniform : fun handle: BufferHandle, offset: U32, $T: Type, value: T -> ()
    with [GroutGfx]
```

Upload a typed value `value` into GPU buffer `handle` at byte `offset`.


# Module `/mosaic/render2d`

Public `/mosaic/render2d` facade exporting the single-draw-call bindless `Renderer2D`,
`Camera2D`, declarative `SpriteAtlas`, pure-Tess TGA codec, inline SPIR-V 2D shader,
and hot-reloadable native `.so` `HotRenderPass`.

| Item | Kind | Summary |
| --- | --- | --- |
| [`Camera2D`](#camera2d) | Type |  |
| [`Camera2DUniform`](#camera2duniform) | Type | 32-byte per-frame 2d camera uniform stored in a bda `RingBuffer` |
| [`HotRenderPass`](#hotrenderpass) | Type | Host wrapper managing one hot-reloadable native `.so` custom render pass over `NativeReloader 'C`. |
| [`PushConstants2D`](#pushconstants2d) | Type | 16-byte push constant block validated via `/refl/layoutHash` against `render2d.shader.tess-spv.json` |
| [`QuadInstance`](#quadinstance) | Type | 64-byte per-instance quad record stored in a persistently mapped bda `SliceRingBuffer` |
| [`RenderPassCtx`](#renderpassctx) | Type | Stable C-ABI context struct passed as the `shell` pointer to `--emit=sharedlib` custom render passes. |
| [`Renderer2D`](#renderer2d) | Type |  |
| [`RgbaImage`](#rgbaimage) | Type |  |
| [`SpriteAtlas`](#spriteatlas) | Type |  |
| [`SpriteAtlasAsset`](#spriteatlasasset) | Type | Target-neutral zero-copy sprite atlas manifest stored in `.asset.tess` / `.tesspack` bundles. |
| [`SpriteRectAsset`](#spriterectasset) | Type | Target-neutral zero-copy sprite rectangle entry stored in `.asset.tess` / `.tesspack` bundles. |
| [`SubmitQuadCallback`](#submitquadcallback) | Type |  |
| [`UvRect`](#uvrect) | Type |  |
| [`decodeTga`](#decodetga) | Function | Decode an uncompressed true-color TGA (24-bit BGR or 32-bit BGRA) into top-left RGBA bytes. |
| [`default_max_instances`](#default_max_instances) | Constant |  |
| [`encodeTga`](#encodetga) | Function | encode top-left rgba bytes into a 32-bit uncompressed bgra tga file |
| [`render2d_shader`](#render2d_shader) | Constant |  |
| [`tileUv`](#tileuv) | Function |  |

## Types

### `Camera2D`

```tess
Camera2D = newtype struct { .pos: vec 2 F32 = vec 2 F32 [0.0, 0.0], .zoom: F32 = 1.0, .viewport: vec 2 U32 = vec 2 U32 [1280, 720] }
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.pos` | `vec 2 F32` |  |
| `.zoom` | `F32` |  |
| `.viewport` | `vec 2 U32` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun pos: vec 2 F32, zoom: F32, viewport: vec 2 U32 -> Camera2D` |  |
| `halfExtent` | `fun self: Camera2D -> vec 2 F32` |  |
| `toUniform` | `fun self: Camera2D, time_sec: F32 -> Camera2DUniform` |  |
| `worldToScreen` | `fun self: Camera2D, world: vec 2 F32 -> vec 2 F32` |  |
| `screenToWorld` | `fun self: Camera2D, screen: vec 2 F32 -> vec 2 F32` |  |
| `followSmooth` | `fun $R: Region, self: ptr R Camera2D, target: vec 2 F32, dt: F32, speed: F32 -> () with [/mem/Read R, /mem/Write R]` |  |

### `Camera2DUniform`

```tess
Camera2DUniform = Camera2DUniform
```

32-byte per-frame 2d camera uniform stored in a bda `RingBuffer`

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.center` | `vec 2 F32` |  |
| `.half_extent` | `vec 2 F32` |  |
| `.viewport_px` | `vec 2 F32` |  |
| `.time` | `F32` |  |
| `._pad` | `F32` |  |

### `HotRenderPass`

```tess
HotRenderPass = newtype struct { .pass_name: ArrayList 'C U8 = ArrayList 'C U8 { .data: null, .count: 0, .capacity: 0 }, .ctx: opt ptr 'C RenderPassCtx = null, .shell: PersistentShell 'C = PersistentShell 'C { .meta: null, .hooks: null, .assets: null, .primary_world_opaque: null, .user_context: null, .generation: 1, .state_handoff: ArrayList 'C U8 { .data: null, .count: 0, .capacity: 0 }, .handoff_cap: 65536 }, .reloader: NativeReloader 'C = NativeReloader 'C { .config: struct { .poll_interval: Duration = Duration.fromMs 250, .debounce_window: Duration = /op/convert Duration 0, .expected_abi_version: U32 = 1, .lib_ext: ptr 'Constant slice U8 = ".so", .cleanup_old_files: Bool = true } { .poll_interval: Duration.fromMs 250, .debounce_window: /op/convert Duration 0, .expected_abi_version: 1, .lib_ext: ".so", .cleanup_old_files: true }, .entries: ArrayList 'C (NativeModuleEntry 'C) { .data: null, .count: 0, .capacity: 0 }, .last_poll: Instant.fromNs 0, .poll_initialized: false }, .compiler: CliSharedLibCompiler 'C = CliSharedLibCompiler 'C { .tess_bin: ArrayList 'C U8 { .data: null, .count: 0, .capacity: 0 }, .stdlib_root: ArrayList 'C U8 { .data: null, .count: 0, .capacity: 0 }, .manifest_path: ArrayList 'C U8 { .data: null, .count: 0, .capacity: 0 }, .mode_flag: ArrayList 'C U8 { .data: null, .count: 0, .capacity: 0 } }, .loaded: Bool = false }
```

Host wrapper managing one hot-reloadable native `.so` custom render pass over `NativeReloader 'C`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.pass_name` | `ArrayList 'C U8` |  |
| `.ctx` | `opt ptr 'C RenderPassCtx` |  |
| `.shell` | `PersistentShell 'C` |  |
| `.reloader` | `NativeReloader 'C` |  |
| `.compiler` | `CliSharedLibCompiler 'C` |  |
| `.loaded` | `Bool` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun $Rn: Region, pass_name: ptr Rn slice U8, $Rt: Region, tess_bin: ptr Rt slice U8, $Rs: Region, stdlib_root: ptr Rs slice U8, cfg: struct { .poll_interval: Duration = Duration.fromMs 250, .debounce_window: Duration = /op/convert Duration 0, .expected_abi_version: U32 = 1, .lib_ext: ptr 'Constant slice U8 = ".so", .cleanup_old_files: Bool = true } -> HotRenderPass with [/ctrl/Err, /mem/Read Rn, /mem/Read Rt, /mem/Read Rs, /mem/Read 'C, /mem/Write 'C, Alloc 'C, Clock]` | Initialize a `HotRenderPass` using `tess_bin` and `stdlib_root` to compile `--emit=sharedlib` passes. |
| `load` | `fun $R: Region, self: ptr R HotRenderPass, $Rp: Region, source_path: ptr Rp slice U8, $Rc: Region, cache_dir: ptr Rc slice U8 -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read Rp, /mem/Write R, /mem/Read Rc, /mem/Read 'C, /mem/Write 'C, Alloc 'C, FsRead 'C, FsWrite 'C, Process 'C]` | Compile and load `source_path` as a versioned shared library inside `cache_dir`. |
| `execute` | `fun $R: Region, self: ptr R HotRenderPass, queue: ptr 'C (RenderQueue 'C), dt: F32 -> I32 with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read 'C, /mem/Write 'C, Alloc 'C]` | Bind `queue` into `RenderPassCtx` and execute the loaded `.so` render pass `step` hook. |
| `reloadNow` | `fun $R: Region, self: ptr R HotRenderPass -> NativeReloadEvent 'C with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read 'C, /mem/Write 'C, Alloc 'C, FsRead 'C, FsWrite 'C, Process 'C]` | Trigger an immediate live `.so` recompilation and atomic swap (preserving old `.so` on compile/ABI error). |
| `pollReload` | `fun $R: Region, self: ptr R HotRenderPass, $Re: Region, events_out: ptr Re (ArrayList 'C (NativeReloadEvent 'C)) -> U32 with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read Re, /mem/Write Re, /mem/Write R, /mem/Read 'C, /mem/Write 'C, Alloc 'C, Clock, FsRead 'C, FsWrite 'C, Process 'C]` | Poll watched `.so` pass source mtimes and hot-reload on change. |
| `lastMarker` | `fun $R: Region, self: ptr R HotRenderPass -> I32 with [/mem/Read R, /mem/Read 'C]` | Return the `last_marker` value written by the loaded `.so` pass. |
| `stats` | `fun $R: Region, self: ptr R HotRenderPass -> opt struct { .generation: U64 = 1, .rebuild_count: U32 = 0, .fail_count: U32 = 0, .loaded: Bool = false } with [/mem/Read R, /mem/Read 'C]` | Return active reload stats for this pass. |
| `deinit` | `fun $R: Region, self: ptr R HotRenderPass -> () with [/host/Interop, /mem/Read R, /mem/Write R, /mem/Read 'C, /mem/Write 'C, Alloc 'C, FsWrite 'C]` | Unload the OS shared library and release all host buffers. |

### `PushConstants2D`

```tess
PushConstants2D = PushConstants2D
```

16-byte push constant block validated via `/refl/layoutHash` against `render2d.shader.tess-spv.json`

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.instances` | `ptr 'Device buffer QuadInstance` |  |
| `.camera` | `ptr 'Device Camera2DUniform` |  |

### `QuadInstance`

```tess
QuadInstance = QuadInstance
```

64-byte per-instance quad record stored in a persistently mapped bda `SliceRingBuffer`

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.pos_size` | `UvRect` |  |
| `.uv_rect` | `UvRect` |  |
| `.color` | `UvRect` |  |
| `.rot` | `F32` |  |
| `.z` | `F32` |  |
| `.img` | `ImageHandle` |  |
| `.samp` | `SamplerHandle` |  |

### `RenderPassCtx`

```tess
RenderPassCtx = RenderPassCtx
```

Stable C-ABI context struct passed as the `shell` pointer to `--emit=sharedlib` custom render passes.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.queue_opaque` | `opt ptr 'C Opaque` |  |
| `.submit_quad_fn` | `opt SubmitQuadCallback` |  |
| `.viewport_w` | `U32` |  |
| `.viewport_h` | `U32` |  |
| `.white_handle` | `U32` |  |
| `.sampler_handle` | `U32` |  |
| `.frame_count` | `U64` |  |
| `.last_marker` | `I32` |  |
| `.camera_x` | `F32` |  |
| `.camera_y` | `F32` |  |
| `.camera_zoom` | `F32` |  |
| `.elapsed_sec` | `F32` |  |

### `Renderer2D`

```tess
Renderer2D : fun R: Region -> Type
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.hot_pipe` | `HotPipeline PushConstants2D` |  |
| `.instances` | `SliceRingBuffer QuadInstance` |  |
| `.cameras` | `RingBuffer Camera2DUniform` |  |
| `.white_img` | `Image` |  |
| `.has_white` | `Bool` |  |
| `.atlas` | `SpriteAtlas R` |  |
| `.nearest_samp` | `Sampler` |  |
| `.staging` | `ArrayList R QuadInstance` |  |
| `.last_drawn_count` | `U32` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `initFromInlineShader` | `fun $RG: Region, gpu: ptr RG Gpu, $RC: Region, init_cmd: ptr RC CommandBuffer, shader_blob: struct { .name: ptr 'Constant slice U8 = "", .target: enum [Attr backing U8] { .spirv32 = 0, .spirv64 = 1 } = .spirv32, .spirv: ptr 'Constant slice U32 = (fun R: Region, T: Type -> ptr R slice T. do a = /op/alloc_local 'local USize (/op/convert USize ((fun Type -> Alignment. /op/align_of U) T)); do p = /op/bit_cast (ptr R buffer T) a; (ptr R slice T)[p ..< 0 ..< 0]) 'Constant U32, .stages: ptr 'Constant slice struct { .name: ptr 'Constant slice U8 = "", .stage: enum [Attr backing U8] { .vertex = 0, .fragment = 1, .compute = 2 } = .compute, .workgroup_size: array 3 U32 = array 3 U32 [/op/convert U32 1, 1, 1] } = (fun R: Region, T: Type -> ptr R slice T. do a = /op/alloc_local 'local USize (/op/convert USize ((fun Type -> Alignment. /op/align_of U) T)); do p = /op/bit_cast (ptr R buffer T) a; (ptr R slice T)[p ..< 0 ..< 0]) 'Constant struct { .name: ptr 'Constant slice U8 = "", .stage: enum [Attr backing U8] { .vertex = 0, .fragment = 1, .compute = 2 } = .compute, .workgroup_size: array 3 U32 = array 3 U32 [/op/convert U32 1, 1, 1] }, .bindings: ptr 'Constant slice struct { .name: ptr 'Constant slice U8 = "", .set: U32 = 0, .binding: U32 = 0, .kind: enum [Attr backing U8] { .uniform_buffer = 0, .storage_buffer = 1, .sampled_image = 2, .sampler = 3, .sampled_image_array = 4, .sampler_array = 5, .uniform_constant = 6, .uniform_constant_array = 7 } = .uniform_buffer, .runtime_array: Bool = false, .non_writable: Bool = false, .type_name: ptr 'Constant slice U8 = "", .size_bytes: U64 = 0, .align_bytes: U64 = 0, .layout_hash: U64 = 0 } = (fun R: Region, T: Type -> ptr R slice T. do a = /op/alloc_local 'local USize (/op/convert USize ((fun Type -> Alignment. /op/align_of U) T)); do p = /op/bit_cast (ptr R buffer T) a; (ptr R slice T)[p ..< 0 ..< 0]) 'Constant struct { .name: ptr 'Constant slice U8 = "", .set: U32 = 0, .binding: U32 = 0, .kind: enum [Attr backing U8] { .uniform_buffer = 0, .storage_buffer = 1, .sampled_image = 2, .sampler = 3, .sampled_image_array = 4, .sampler_array = 5, .uniform_constant = 6, .uniform_constant_array = 7 } = .uniform_buffer, .runtime_array: Bool = false, .non_writable: Bool = false, .type_name: ptr 'Constant slice U8 = "", .size_bytes: U64 = 0, .align_bytes: U64 = 0, .layout_hash: U64 = 0 }, .push_constant: opt struct { .name: ptr 'Constant slice U8 = "", .type_name: ptr 'Constant slice U8 = "", .offset: U32 = 0, .size_bytes: U32 = 0, .align_bytes: U32 = 0, .layout_hash: U64 = 0 } = null, .manifest_json: ptr 'Constant slice U8 = "", .spv_hash: U64 = 0 }, $RS: Region, $RA: Region, assets: ptr RS (AssetServer RA), $RP: Region, atlas_asset_path: ptr RP slice U8, atlas_width: U32, atlas_height: U32, $RT: Region, atlas_rgba: ptr RT slice U8, format: enum { .unknown, .r8_unorm, .r8g8b8a8_unorm, .r8g8b8a8_srgb, .b8g8r8a8_unorm, .b8g8r8a8_srgb, .r16g16b16a16_sfloat, .d32_sfloat, .d24_unorm_s8_uint }, max_instances: U32 -> Renderer2D R with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read RG, /mem/Read RC, /mem/Write RC, /mem/Write R, /mem/Write RG, Alloc R, /mem/Read RS, /mem/Read RA, /mem/Read RP, /mem/Read 'C, /mem/Write 'C, Alloc 'C, /mem/Read RT]` | Initialize `Renderer2D` directly from an inline `/gpu/ShaderBlob` (e.g. `~/render2d/shader/render2d_shader`) and a `/grout/asset/AssetServer` `.tesspack` sprite atlas manifest with RGBA pixel data. |
| `deinit` | `fun $RS: Region, self: ptr RS (Renderer2D R), $RG: Region, gpu: ptr RG Gpu -> () with [/host/Interop, /mem/Read R, /mem/Read RS, /mem/Read RG, /mem/Write RG, /mem/Write R, /mem/Write RS, Alloc R, /mem/Read 'C, /mem/Write 'C, Alloc 'C]` |  |
| `atlasHandle` | `fun $RS: Region, self: ptr RS (Renderer2D R) -> U32 with [/mem/Read RS]` |  |
| `whiteHandle` | `fun $RS: Region, self: ptr RS (Renderer2D R) -> U32 with [/mem/Read RS]` |  |
| `samplerHandle` | `fun $RS: Region, self: ptr RS (Renderer2D R) -> U32 with [/mem/Read RS]` |  |
| `pollHotReload` | `fun $RS: Region, self: ptr RS (Renderer2D R), $RG: Region, gpu: ptr RG Gpu -> enum { .unchanged, .reloaded, .failed } with [/host/Interop, /mem/Read RS, /mem/Read RG, /mem/Write RS, /mem/Read 'C, /mem/Write 'C, Alloc 'C, Clock, FsRead 'C]` |  |
| `renderQueue` | `fun $RS: Region, self: ptr RS (Renderer2D R), frame_id: U32, $RC: Region, cmd: ptr RC CommandBuffer, target: RenderTarget, $RQ: Region, $RM: Region, queue: ptr RQ (RenderQueue RM), time_sec: F32 -> U32 with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read RS, /mem/Write R, /mem/Read RC, /mem/Write RS, Alloc R, /mem/Write RC, /mem/Read RQ, /mem/Read RM, /mem/Read 'C, /mem/Write 'C, Alloc 'C]` | drain `queue`, stably sort instances by `.z`, upload into bda ring buffers, and execute 1 draw call |

### `RgbaImage`

```tess
RgbaImage : fun RM: Region -> Type
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.width` | `U32` |  |
| `.height` | `U32` |  |
| `.pixels` | `ArrayList RM U8` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `RgbaImage RM` |  |
| `initZeroed` | `fun width: U32, height: U32 -> RgbaImage RM with [/ctrl/Err, /mem/Read RM, /mem/Write RM, Alloc RM]` |  |
| `deinit` | `fun $R: Region, self: ptr R (RgbaImage RM) -> () with [/mem/Read R, /mem/Write R, Alloc RM]` |  |
| `setPixel` | `fun $R: Region, self: ptr R (RgbaImage RM), x: U32, y: U32, r: U8, g: U8, b: U8, a: U8 -> () with [/mem/Read RM, /mem/Read R, /mem/Write RM]` |  |
| `pixelOffset` | `fun $R: Region, self: ptr R (RgbaImage RM), x: U32, y: U32 -> USize with [/mem/Read R]` |  |

### `SpriteAtlas`

```tess
SpriteAtlas : fun RM: Region -> Type
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.width` | `U32` |  |
| `.height` | `U32` |  |
| `.image` | `Image` |  |
| `.has_image` | `Bool` |  |
| `.entries` | `ArrayList RM struct { .name: ArrayList RM U8 = ArrayList RM U8 { .data: null, .count: 0, .capacity: 0 }, .uv: UvRect = UvRect [0.0, 0.0, 1.0, 1.0] }` |  |
| `.by_hash` | `HashMapCustom RM U64 USize (fun self: U64 -> U64. (fun h: U64, v: U64 -> U64. (fun h: U64, v: U64 -> U64. do x0 = (fun T: Type, T, T -> T. /op/mul_wrap (/op/convert T a) (/op/convert T b)) U64 (h bxor v) 11400714819323198485; x1 = x0 bxor x0 bshr 30; x2 = (fun T: Type, T, T -> T. /op/mul_wrap (/op/convert T a) (/op/convert T b)) U64 x1 13787848793156543929; x2 bxor x2 bshr 27) h v) 14695981039346656037 self) (fun a: U64, b: U64 -> Bool. a == b)` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `SpriteAtlas RM` |  |
| `deinitCpuOnly` | `fun $R: Region, self: ptr R (SpriteAtlas RM) -> () with [/mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` |  |
| `deinit` | `fun $R: Region, self: ptr R (SpriteAtlas RM), $RG: Region, gpu: ptr RG Gpu -> () with [/host/Interop, /mem/Read RM, /mem/Read R, /mem/Read RG, /mem/Write RG, /mem/Write RM, /mem/Write R, Alloc RM, /mem/Read 'C, /mem/Write 'C, Alloc 'C]` |  |
| `imageHandle` | `fun $R: Region, self: ptr R (SpriteAtlas RM) -> ImageHandle with [/mem/Read R]` |  |
| `get` | `fun $R: Region, self: ptr R (SpriteAtlas RM), $RN: Region, name: ptr RN slice U8 -> opt UvRect with [/mem/Read RM, /mem/Read R, /mem/Read RN]` |  |
| `count` | `fun $R: Region, self: ptr R (SpriteAtlas RM) -> USize with [/mem/Read R]` |  |
| `parseManifestInto` | `fun $R: Region, self: ptr R (SpriteAtlas RM), atlas_w: U32, atlas_h: U32, $RJ: Region, json_bytes: ptr RJ slice U8 -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM, /mem/Read RJ]` | Parse JSON manifest metadata (`{ "tile_size": 16, "sprites": [ { "name", "x", "y", "w", "h" } ] }`). |
| `loadManifestFromAssetPtr` | `fun $R: Region, self: ptr R (SpriteAtlas RM), atlas_w: U32, atlas_h: U32, $RA: Region, asset_ptr: ptr RA SpriteAtlasAsset -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM, /mem/Read RA]` | Populate sprite UVs directly from a zero-copy `SpriteAtlasAsset` pointer (in `'Constant` or `RM`). |
| `loadFromAssetServerRgba` | `fun $RG: Region, gpu: ptr RG Gpu, $RC: Region, cmd: ptr RC CommandBuffer, $RS: Region, $RA: Region, assets: ptr RS (AssetServer RA), $RP: Region, manifest_path: ptr RP slice U8, width: U32, height: U32, $RT: Region, rgba_pixels: ptr RT slice U8 -> SpriteAtlas RM with [/host/Interop, /ctrl/Err, /mem/Read RM, /mem/Read RG, /mem/Read RC, /mem/Write RC, /mem/Write RM, /mem/Write RG, Alloc RM, /mem/Read RS, /mem/Read RA, /mem/Read RP, /mem/Read RT, /mem/Read 'C, /mem/Write 'C, Alloc 'C]` | Load sprite atlas metadata zero-copy from `/grout/asset/AssetServer` and upload raw RGBA pixels to Vulkan. |
| `loadFromAssetServerTga` | `fun $RG: Region, gpu: ptr RG Gpu, $RC: Region, cmd: ptr RC CommandBuffer, $RS: Region, $RA: Region, assets: ptr RS (AssetServer RA), $RP: Region, manifest_path: ptr RP slice U8, $RT: Region, tga_bytes: ptr RT slice U8 -> SpriteAtlas RM with [/host/Interop, /ctrl/Err, /mem/Read RM, /mem/Read RG, /mem/Read RC, /mem/Write RC, /mem/Write RM, /mem/Write RG, Alloc RM, /mem/Read RS, /mem/Read RA, /mem/Read RP, /mem/Read RT, /mem/Read 'C, /mem/Write 'C, Alloc 'C]` | Load sprite atlas metadata zero-copy from `/grout/asset/AssetServer` and decode TGA bytes onto Vulkan. |

### `SpriteAtlasAsset`

```tess
SpriteAtlasAsset = SpriteAtlasAsset
```

Target-neutral zero-copy sprite atlas manifest stored in `.asset.tess` / `.tesspack` bundles.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.tile_size` | `U32` |  |
| `.atlas_width` | `U32` |  |
| `.atlas_height` | `U32` |  |
| `.sprites` | `RelSlice SpriteRectAsset` |  |

### `SpriteRectAsset`

```tess
SpriteRectAsset = SpriteRectAsset
```

Target-neutral zero-copy sprite rectangle entry stored in `.asset.tess` / `.tesspack` bundles.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.name` | `RelStr` |  |
| `.x` | `U32` |  |
| `.y` | `U32` |  |
| `.w` | `U32` |  |
| `.h` | `U32` |  |

### `SubmitQuadCallback`

```tess
SubmitQuadCallback = SubmitQuadCallback
```

### `UvRect`

```tess
UvRect = UvRect
```

## Constants

### `default_max_instances`

```tess
default_max_instances : U32
```

### `render2d_shader`

```tess
render2d_shader : Shader PushConstants2D (fun erase Nat, erase Nat -> Type. if N == 0. if M == 0. buffer Image2D else if N == 0. if M == 1. buffer Sampler else () else () else if N == 0. if M == 1. buffer Sampler else () else ()) (fun erase Nat, erase Nat -> Bool. if N == 0. if M == 0. true else if N == 0. if M == 1. true else false else false else if N == 0. if M == 1. true else false else false) (fun erase enum [Attr backing U8] { .vertex = 0, .fragment = 1, .compute = 2 } -> Bool. if a == .vertex. true else if a == .fragment. true else if a == .compute. false else false)
```

## Functions

### `decodeTga`

```tess
decodeTga : fun RM: Region, $R: Region, bytes: ptr R slice U8 -> RgbaImage RM
    with [/ctrl/Err, /mem/Read RM, /mem/Write RM, /mem/Read R, Alloc RM]
```

Decode an uncompressed true-color TGA (24-bit BGR or 32-bit BGRA) into top-left RGBA bytes.

### `encodeTga`

```tess
encodeTga : fun
    RM: Region
    width: U32
    height: U32
    $R: Region
    rgba: ptr R slice U8
-> ArrayList RM U8
    with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, Alloc RM]
```

encode top-left rgba bytes into a 32-bit uncompressed bgra tga file

### `tileUv`

```tess
tileUv : fun col: U32, row: U32, cols: U32, rows: U32 -> UvRect
```


# Module `/grout/ui`

Layer 2 portable SDF UI backend (`/grout/ui`) bridging Slate (`slate/`) to `/grout/gfx`
and `/grout/window` across native hosts and browser WebGPU hosts (`wasm32` + `naga.wasm`).

| Item | Kind | Summary |
| --- | --- | --- |
| [`GroutUiInputBridge`](#groutuiinputbridge) | Type | Input bridge translating `GroutWindow` + `GroutInput` into `/slate/core/FrameInput` and applying `FrameOutput`. |
| [`GroutUiRenderer`](#groutuirenderer) | Type | Portable Slate UI renderer over Layer 2 `GroutGfx` supporting WebGPU, WebGL2, and Vulkan hosts. |
| [`UiBatch`](#uibatch) | Type | Single instanced draw batch sharing one hardware scissor rectangle, bound texture, and UBO chunk. |
| [`UiFrameUniforms`](#uiframeuniforms) | Type | 16-byte `std140` per-frame viewport and coordinate-system uniform header. |
| [`UiQuadInstance`](#uiquadinstance) | Type | 96-byte `std140`-compatible per-instance UI quad uploaded inside each `UiQuadBatchUniform` chunk. |
| [`UiRenderStats`](#uirenderstats) | Type | Per-frame rendering and atlas upload telemetry emitted by `GroutUiRenderer`. |
| [`kind_alpha_glyph`](#kind_alpha_glyph) | Constant | Quad kind value for single-channel R8 alpha-coverage glyphs. |
| [`kind_color_glyph`](#kind_color_glyph) | Constant | Quad kind value for premultiplied `RGBA8` color glyphs (`COLR`/`CBDT`). |
| [`kind_image`](#kind_image) | Constant | Quad kind value for rounded textured images. |
| [`kind_rect`](#kind_rect) | Constant | Quad kind value for solid, rounded, and bordered rectangles. |
| [`kind_sdf_glyph`](#kind_sdf_glyph) | Constant | Quad kind value for single-channel R8 signed-distance-field glyphs. |
| [`kind_shadow`](#kind_shadow) | Constant | Quad kind value for analytical Gaussian-like rounded-box drop shadows. |
| [`module_version`](#module_version) | Constant | Version tag of the `/grout/ui` module contract. |
| [`quad_shader`](#quad_shader) | Constant | Portable inline `.spirv32` SDF UI quad shader submodule. |
| [`renderer`](#renderer) | Constant | Portable `GroutUiRenderer` and `GroutUiInputBridge` submodule. |
| [`types`](#types) | Constant | Shared CPU/GPU quad instance, frame uniform, batch, and telemetry types submodule. |
| [`ui_shader`](#ui_shader) | Constant | Portable multi-stage inline `.spirv32` shader rendering all Slate UI primitives in instanced batches. |

## Types

### `GroutUiInputBridge`

```tess
GroutUiInputBridge = newtype struct { .prev_mouse_buttons: U8 = 0, .last_cursor: enum [Attr backing U8] { .default = 0, .pointer = 1, .text = 2, .resize_ew = 3, .resize_ns = 4, .grab = 5, .grabbing = 6, .not_allowed = 7 } = .default, .pending_paste: Bool = false, .scroll_scale: F32 = 32.0 }
```

Input bridge translating `GroutWindow` + `GroutInput` into `/slate/core/FrameInput` and applying `FrameOutput`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.prev_mouse_buttons` | `U8` | Previous frame's mouse button bitmask for edge-triggered press/release synthesis. |
| `.last_cursor` | `enum [Attr backing U8] { .default = 0, .pointer = 1, .text = 2, .resize_ew = 3, .resize_ns = 4, .grab = 5, .grabbing = 6, .not_allowed = 7 }` | Last requested cursor shape to avoid redundant host cursor calls. |
| `.pending_paste` | `Bool` | `true` when the previous frame requested incoming clipboard paste bytes. |
| `.scroll_scale` | `F32` | Logical pixel multiplier applied to wheel scroll deltas. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun -> GroutUiInputBridge` | Create a new `GroutUiInputBridge` with default desktop/web scroll scaling (`32 px/step`). |
| `pollFrameInput` | `fun $Rs: Region, self: ptr Rs GroutUiInputBridge, dt: F32, $Ro: Region, out: ptr Ro FrameInput -> () with [/mem/Read Rs, /mem/Write Rs, /mem/Read Ro, /mem/Write Ro, GroutWindow, GroutInput]` | Populate `out` with the current frame's viewport, pointer, scroll, key, char, and clipboard state. |
| `applyFrameOutput` | `fun $Rs: Region, self: ptr Rs GroutUiInputBridge, $Ro: Region, output: ptr Ro FrameOutput -> () with [/mem/Read Rs, /mem/Write Rs, /mem/Read Ro, GroutWindow]` | Apply Slate's `FrameOutput` cursor shape, clipboard copy, and paste request hints via `GroutWindow`. |

### `GroutUiRenderer`

```tess
GroutUiRenderer : fun R: Region -> Type
```

Portable Slate UI renderer over Layer 2 `GroutGfx` supporting WebGPU, WebGL2, and Vulkan hosts.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.shader` | `ShaderHandle` | Compiled `.spirv32` SDF UI shader handle. |
| `.pipeline` | `PipelineHandle` | Active render pipeline handle. |
| `.batch_buf` | `BufferHandle` | Growable 256-byte-strided uniform buffer holding per-batch `UiQuadBatchUniform` chunks. |
| `.batch_cap` | `U32` | Current capacity of `batch_buf` in `UiQuadBatchUniform` chunks. |
| `.atlas_tex` | `TextureHandle` | Single-channel `r8_unorm` GPU glyph atlas texture handle. |
| `.color_atlas_tex` | `TextureHandle` | Multi-channel `rgba8_unorm` GPU color-glyph atlas texture handle (`COLR`/`CBDT`). |
| `.white_tex` | `TextureHandle` | 1x1 opaque white `rgba8_unorm` texture bound when an `ImageCmd` uses `texture_id == 0`. |
| `.linear_samp` | `SamplerHandle` | Linear clamp-to-edge sampler used for SDF glyphs, color glyphs, and custom image quads. |
| `.nearest_samp` | `SamplerHandle` | Nearest clamp-to-edge sampler used for crisp 1:1 coverage glyphs and 8x8 fallback. |
| `.batch_bgs` | `ArrayList R struct { .chunk_idx: U32 = 0, .texture_id: U32 = 0, .bind_group: BindGroupHandle = /op/convert BindGroupHandle 0 }` | Cached bind groups keyed by `(chunk_idx, texture_id)`. |
| `.atlas` | `GlyphAtlas R` | Skyline `R8` glyph texture atlas on CPU with dirty-rect tracking. |
| `.atlas_gpu_gen` | `U32` | Generation counter last uploaded to `atlas_tex`. |
| `.color_atlas` | `GlyphAtlas R` | Skyline `RGBA8` color-glyph texture atlas on CPU with dirty-rect tracking. |
| `.color_atlas_gpu_gen` | `U32` | Generation counter last uploaded to `color_atlas_tex`. |
| `.default_font` | `DefaultFontStorage R` | Embedded 8x8 ASCII bitmap default font storage (registered at `FontId.default`). |
| `.owned_fonts` | `ArrayList R (ArrayList R U8)` | Owned `.ttf`/`.otf` font byte buffers kept alive for `fonts`. |
| `.fonts` | `FontRegistry R R` | Font registry discharging `effect TextShaper` and lazy atlas rasterization. |
| `.instances` | `ArrayList R UiQuadInstance` | Reusable per-frame instance staging buffer. |
| `.batches` | `ArrayList R UiBatch` | Reusable per-frame scissor/texture draw batch list (each batch capped at `max_quads_per_batch`). |
| `.chunk_bytes` | `ArrayList R U8` | Reusable packed uniform chunk upload staging buffer. |
| `.clip_stack` | `ArrayList R Rect` | Reusable logical scissor clip stack. |
| `.dirty_buf` | `ArrayList R U8` | Reusable contiguous scratch buffer for incremental `GlyphAtlas` sub-rect uploads. |
| `.prepared_glyphs` | `ArrayList R struct { .valid: Bool = false, .int_x: F32 = 0.0, .resolved: struct { .entry: struct { .rect: struct { .x: U32 = 0, .y: U32 = 0, .w: U32 = 0, .h: U32 = 0 } = struct { .x: U32 = 0, .y: U32 = 0, .w: U32 = 0, .h: U32 = 0 } { .x: 0, .y: 0, .w: 0, .h: 0 }, .bearing_x: I32 = 0, .bearing_y: I32 = 0, .is_sdf: Bool = false, .is_color: Bool = false } = struct { .rect: struct { .x: U32 = 0, .y: U32 = 0, .w: U32 = 0, .h: U32 = 0 } = struct { .x: U32 = 0, .y: U32 = 0, .w: U32 = 0, .h: U32 = 0 } { .x: 0, .y: 0, .w: 0, .h: 0 }, .bearing_x: I32 = 0, .bearing_y: I32 = 0, .is_sdf: Bool = false, .is_color: Bool = false } { .rect: struct { .x: U32 = 0, .y: U32 = 0, .w: U32 = 0, .h: U32 = 0 } { .x: 0, .y: 0, .w: 0, .h: 0 }, .bearing_x: 0, .bearing_y: 0, .is_sdf: false, .is_color: false }, .uv: vec 4 F32 = vec 4 F32 [0.0, 0.0, 0.0, 0.0], .px_scale: F32 = 1.0 } = struct { .entry: struct { .rect: struct { .x: U32 = 0, .y: U32 = 0, .w: U32 = 0, .h: U32 = 0 } = struct { .x: U32 = 0, .y: U32 = 0, .w: U32 = 0, .h: U32 = 0 } { .x: 0, .y: 0, .w: 0, .h: 0 }, .bearing_x: I32 = 0, .bearing_y: I32 = 0, .is_sdf: Bool = false, .is_color: Bool = false } = struct { .rect: struct { .x: U32 = 0, .y: U32 = 0, .w: U32 = 0, .h: U32 = 0 } = struct { .x: U32 = 0, .y: U32 = 0, .w: U32 = 0, .h: U32 = 0 } { .x: 0, .y: 0, .w: 0, .h: 0 }, .bearing_x: I32 = 0, .bearing_y: I32 = 0, .is_sdf: Bool = false, .is_color: Bool = false } { .rect: struct { .x: U32 = 0, .y: U32 = 0, .w: U32 = 0, .h: U32 = 0 } { .x: 0, .y: 0, .w: 0, .h: 0 }, .bearing_x: 0, .bearing_y: 0, .is_sdf: false, .is_color: false }, .uv: vec 4 F32 = vec 4 F32 [0.0, 0.0, 0.0, 0.0], .px_scale: F32 = 1.0 } { .entry: struct { .rect: struct { .x: U32 = 0, .y: U32 = 0, .w: U32 = 0, .h: U32 = 0 } = struct { .x: U32 = 0, .y: U32 = 0, .w: U32 = 0, .h: U32 = 0 } { .x: 0, .y: 0, .w: 0, .h: 0 }, .bearing_x: I32 = 0, .bearing_y: I32 = 0, .is_sdf: Bool = false, .is_color: Bool = false } { .rect: struct { .x: U32 = 0, .y: U32 = 0, .w: U32 = 0, .h: U32 = 0 } { .x: 0, .y: 0, .w: 0, .h: 0 }, .bearing_x: 0, .bearing_y: 0, .is_sdf: false, .is_color: false }, .uv: vec 4 F32 [0.0, 0.0, 0.0, 0.0], .px_scale: 1.0 } }` | Reusable per-frame resolved glyph cache avoiding duplicate atlas lookups between passes. |
| `.y_flip` | `F32` | NDC Y-axis orientation (`-1.0` for WebGPU/WebGL2 Y-up default, `+1.0` for Vulkan Y-down). |
| `.srgb_output` | `Bool` | When `true`, shader converts sRGB UI colors to linear for sRGB render targets. |
| `.last_stats` | `UiRenderStats` | Telemetry from the most recent `renderFrame` / `uploadAndPrepare`. |
| `.initialized` | `Bool` | `true` once GPU resources have been created. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun initial_quad_cap: U32 -> GroutUiRenderer R with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R, GroutGfx]` | Initialize GPU pipeline, chunked uniform buffer, `r8_unorm` glyph atlas texture, and embedded default font. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (GroutUiRenderer R) -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R, GroutGfx]` | Release all GPU handles and CPU buffers owned by this renderer. |
| `loadTtfBytesFace` | `fun $Rs: Region, self: ptr Rs (GroutUiRenderer R), $Rb: Region, ttf_bytes: str Rb, face_index: U32 -> FontId with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Rb, Alloc R]` | Copy `ttf_bytes` into owned storage, parse face `face_index` (supporting `.ttc` collections), and register it. |
| `loadTtfBytes` | `fun $Rs: Region, self: ptr Rs (GroutUiRenderer R), $Rb: Region, ttf_bytes: str Rb -> FontId with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Rb, Alloc R]` | Copy `ttf_bytes` into owned storage, parse the TrueType/OpenType face, and register it. |
| `registerStaticTtf` | `fun $Rs: Region, self: ptr Rs (GroutUiRenderer R), ttf_bytes: str 'Constant, face_index: U32 -> FontId with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Parse and register a zero-copy `'Constant` embedded TrueType/OpenType face (`face_index` supports `.ttc`). |
| `loadBundledSans` | `fun $Rs: Region, self: ptr Rs (GroutUiRenderer R) -> FontId with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Register Slate's bundled sans-serif Regular TrueType font (zero-copy `'Constant`). |
| `loadBundledBold` | `fun $Rs: Region, self: ptr Rs (GroutUiRenderer R) -> FontId with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Register Slate's bundled sans-serif Bold TrueType font (zero-copy `'Constant`). |
| `loadBundledMono` | `fun $Rs: Region, self: ptr Rs (GroutUiRenderer R) -> FontId with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Register Slate's bundled monospace Regular TrueType font (zero-copy `'Constant`). |
| `addFallbackFont` | `fun $Rs: Region, self: ptr Rs (GroutUiRenderer R), fallback: FontId -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Append `fallback` to the global fallback chain. |
| `addFontFallback` | `fun $Rs: Region, self: ptr Rs (GroutUiRenderer R), primary: FontId, fallback: FontId -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Append a per-primary fallback font link. |
| `addScriptFallback` | `fun $Rs: Region, self: ptr Rs (GroutUiRenderer R), script: Script, fallback: FontId -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Register a script-specific fallback font (for example `Script.arabic` or `Script.han`). |
| `addLanguageFallback` | `fun $Rs: Region, self: ptr Rs (GroutUiRenderer R), language: OtTag, fallback: FontId -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Register a language-specific fallback font (for Han Unification tags like `JAN `, `ZHS `, `ZHT `). |
| `setFontMeta` | `fun $Rs: Region, self: ptr Rs (GroutUiRenderer R), font_id: FontId, meta: struct { .is_emoji: Bool = false, .language: OtTag = /op/convert OtTag 0 } -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R]` | Update fallback metadata (`is_emoji`, `language`) on a registered font. |
| `runTextShaper` | `fun $Rs: Region, self: ptr Rs (GroutUiRenderer R), $O: Type, $Rest: Row, body: (fun -> O with [TextShaper, ...Rest]) -> O with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, Alloc R, ...Rest]` | Discharge `effect TextShaper` against this renderer's `FontRegistry`. |
| `uploadAndPrepare` | `fun $Rs: Region, self: ptr Rs (GroutUiRenderer R), viewport_w: F32, viewport_h: F32, scale_factor: F32, $Rc: Region, commands: ptr Rc slice union [Attr tag enum { .rect, .image, .glyph_run, .scissor_push, .scissor_pop, .custom }] { .rect: struct { .bounds: Rect = Rect { .x: 0.0, .y: 0.0, .w: 0.0, .h: 0.0 }, .fill: array 4 F32 = array 4 F32 [0.0, 0.0, 0.0, 0.0], .border_color: array 4 F32 = array 4 F32 [0.0, 0.0, 0.0, 0.0], .border_widths: array 4 F32 = array 4 F32 [0.0, 0.0, 0.0, 0.0], .corner_radii: array 4 F32 = array 4 F32 [0.0, 0.0, 0.0, 0.0], .shadow_color: array 4 F32 = array 4 F32 [0.0, 0.0, 0.0, 0.0], .shadow_offset: vec 2 F32 = vec 2 F32 [0.0, 0.0], .shadow_blur: F32 = 0.0 }, .image: struct { .bounds: Rect = Rect { .x: 0.0, .y: 0.0, .w: 0.0, .h: 0.0 }, .uv: vec 4 F32 = vec 4 F32 [0.0, 0.0, 1.0, 1.0], .tint: array 4 F32 = array 4 F32 [1.0, 1.0, 1.0, 1.0], .corner_radii: array 4 F32 = array 4 F32 [0.0, 0.0, 0.0, 0.0], .texture_id: U32 = 0 }, .glyph_run: struct { .origin: vec 2 F32 = vec 2 F32 [0.0, 0.0], .clip_bounds: Rect = Rect { .x: 0.0, .y: 0.0, .w: 0.0, .h: 0.0 }, .color: array 4 F32 = array 4 F32 [1.0, 1.0, 1.0, 1.0], .font_id: FontId = /op/convert FontId 0, .font_size: F32 = 14.0, .glyph_offset: U32 = 0, .glyph_count: U32 = 0, .underline: Bool = false, .strikethrough: Bool = false }, .scissor_push: Rect, .scissor_pop: (), .custom: struct { .bounds: Rect = Rect { .x: 0.0, .y: 0.0, .w: 0.0, .h: 0.0 }, .tag: U32 = 0, .user_data: U64 = 0 } }, $Rg: Region, shaped_glyphs: ptr Rg slice struct { .glyph_id: U32 = 0, .cluster: U32 = 0, .x_advance: F32 = 0.0, .y_advance: F32 = 0.0, .x_offset: F32 = 0.0, .y_offset: F32 = 0.0, .flags: GlyphFlags = /op/convert GlyphFlags 0 } -> UiRenderStats with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R, /mem/Read Rc, /mem/Read Rg, GroutGfx]` | Lower `commands` and `shaped_glyphs` into GPU buffers and upload any newly rasterized glyphs. |
| `drawPrepared` | `fun $Rs: Region, self: ptr Rs (GroutUiRenderer R) -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R, GroutGfx]` | Encode all prepared scissor/texture draw batches into an already-open `GroutGfx` render pass. |
| `renderFrame` | `fun $Rs: Region, self: ptr Rs (GroutUiRenderer R), pass_desc: struct { .target: TextureHandle = /op/convert TextureHandle 0, .load_op: enum [Attr backing U8] { .clear = 0, .load = 1 } = .clear, .store_op: enum [Attr backing U8] { .store = 0, .discard = 1 } = .store, .clear_r: F32 = 0.0, .clear_g: F32 = 0.0, .clear_b: F32 = 0.0, .clear_a: F32 = 1.0 }, viewport_w: F32, viewport_h: F32, scale_factor: F32, $Rc: Region, commands: ptr Rc slice union [Attr tag enum { .rect, .image, .glyph_run, .scissor_push, .scissor_pop, .custom }] { .rect: struct { .bounds: Rect = Rect { .x: 0.0, .y: 0.0, .w: 0.0, .h: 0.0 }, .fill: array 4 F32 = array 4 F32 [0.0, 0.0, 0.0, 0.0], .border_color: array 4 F32 = array 4 F32 [0.0, 0.0, 0.0, 0.0], .border_widths: array 4 F32 = array 4 F32 [0.0, 0.0, 0.0, 0.0], .corner_radii: array 4 F32 = array 4 F32 [0.0, 0.0, 0.0, 0.0], .shadow_color: array 4 F32 = array 4 F32 [0.0, 0.0, 0.0, 0.0], .shadow_offset: vec 2 F32 = vec 2 F32 [0.0, 0.0], .shadow_blur: F32 = 0.0 }, .image: struct { .bounds: Rect = Rect { .x: 0.0, .y: 0.0, .w: 0.0, .h: 0.0 }, .uv: vec 4 F32 = vec 4 F32 [0.0, 0.0, 1.0, 1.0], .tint: array 4 F32 = array 4 F32 [1.0, 1.0, 1.0, 1.0], .corner_radii: array 4 F32 = array 4 F32 [0.0, 0.0, 0.0, 0.0], .texture_id: U32 = 0 }, .glyph_run: struct { .origin: vec 2 F32 = vec 2 F32 [0.0, 0.0], .clip_bounds: Rect = Rect { .x: 0.0, .y: 0.0, .w: 0.0, .h: 0.0 }, .color: array 4 F32 = array 4 F32 [1.0, 1.0, 1.0, 1.0], .font_id: FontId = /op/convert FontId 0, .font_size: F32 = 14.0, .glyph_offset: U32 = 0, .glyph_count: U32 = 0, .underline: Bool = false, .strikethrough: Bool = false }, .scissor_push: Rect, .scissor_pop: (), .custom: struct { .bounds: Rect = Rect { .x: 0.0, .y: 0.0, .w: 0.0, .h: 0.0 }, .tag: U32 = 0, .user_data: U64 = 0 } }, $Rg: Region, shaped_glyphs: ptr Rg slice struct { .glyph_id: U32 = 0, .cluster: U32 = 0, .x_advance: F32 = 0.0, .y_advance: F32 = 0.0, .x_offset: F32 = 0.0, .y_offset: F32 = 0.0, .flags: GlyphFlags = /op/convert GlyphFlags 0 } -> UiRenderStats with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R, /mem/Read Rc, /mem/Read Rg, GroutGfx]` | Prepare GPU uploads, open a render pass over `pass_desc`, and render all Slate UI batches. |

### `UiBatch`

```tess
UiBatch = UiBatch
```

Single instanced draw batch sharing one hardware scissor rectangle, bound texture, and UBO chunk.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.scissor_x` | `U32` | Physical scissor rectangle left X coordinate in pixels. |
| `.scissor_y` | `U32` | Physical scissor rectangle top Y coordinate in pixels. |
| `.scissor_w` | `U32` | Physical scissor rectangle width in pixels. |
| `.scissor_h` | `U32` | Physical scissor rectangle height in pixels. |
| `.texture_id` | `U32` | Bound texture handle raw ID (`0` selects the internal `GlyphAtlas` texture with nearest sampler). |
| `.first_instance` | `U32` | Starting instance index inside CPU `instances` staging array. |
| `.instance_count` | `U32` | Number of quad instances rendered in this draw batch (`1 ..= max_quads_per_batch`). |

### `UiFrameUniforms`

```tess
UiFrameUniforms = UiFrameUniforms
```

16-byte `std140` per-frame viewport and coordinate-system uniform header.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.viewport_size` | `vec 2 F32` | Logical viewport dimensions `[width, height]`. |
| `.aa_px` | `F32` | Analytical anti-aliasing half-width in logical pixels; negative values request sRGB-to-linear color decode. |
| `.y_flip` | `F32` | NDC vertical orientation (`-1.0` for WebGPU/WebGL2 Y-up, `+1.0` for Vulkan Y-down). |

### `UiQuadInstance`

```tess
UiQuadInstance = UiQuadInstance
```

96-byte `std140`-compatible per-instance UI quad uploaded inside each `UiQuadBatchUniform` chunk.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.rect` | `vec 4 F32` | Screen-space quad bounds `[x, y, w, h]` in logical pixels. |
| `.uv` | `vec 4 F32` | Normalized UVs `[u0, v0, u1, v1]` (or inner box `[x, y, w, h]` when `kind == kind_shadow`). |
| `.fill` | `vec 4 F32` | Fill, tint, glyph foreground, or shadow RGBA color. |
| `.border_color` | `vec 4 F32` | Uniform SDF border RGBA color. |
| `.corner_radii` | `vec 4 F32` | Per-corner rounding radii `[top_left, top_right, bottom_right, bottom_left]` in logical pixels. |
| `.params` | `vec 4 F32` | Shader parameters `[border_width, shadow_blur, sdf_softness, kind_flags]`. |

### `UiRenderStats`

```tess
UiRenderStats = UiRenderStats
```

Per-frame rendering and atlas upload telemetry emitted by `GroutUiRenderer`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.quad_count` | `U32` | Total `UiQuadInstance` records emitted this frame. |
| `.batch_count` | `U32` | Number of instanced draw batches submitted this frame. |
| `.glyph_quads` | `U32` | Number of glyph quads emitted from `GlyphRunCmd`s. |
| `.atlas_uploads` | `U32` | Number of incremental or full `GlyphAtlas` GPU uploads performed this frame. |

## Constants

### `kind_alpha_glyph`

```tess
kind_alpha_glyph : F32
```

Quad kind value for single-channel R8 alpha-coverage glyphs.

### `kind_color_glyph`

```tess
kind_color_glyph : F32
```

Quad kind value for premultiplied `RGBA8` color glyphs (`COLR`/`CBDT`).

### `kind_image`

```tess
kind_image : F32
```

Quad kind value for rounded textured images.

### `kind_rect`

```tess
kind_rect : F32
```

Quad kind value for solid, rounded, and bordered rectangles.

### `kind_sdf_glyph`

```tess
kind_sdf_glyph : F32
```

Quad kind value for single-channel R8 signed-distance-field glyphs.

### `kind_shadow`

```tess
kind_shadow : F32
```

Quad kind value for analytical Gaussian-like rounded-box drop shadows.

### `module_version`

```tess
module_version : U32
```

Version tag of the `/grout/ui` module contract.

### `quad_shader`

```tess
quad_shader : Module
```

Portable inline `.spirv32` SDF UI quad shader submodule.

### `renderer`

```tess
renderer : Module
```

Portable `GroutUiRenderer` and `GroutUiInputBridge` submodule.

### `types`

```tess
types : Module
```

Shared CPU/GPU quad instance, frame uniform, batch, and telemetry types submodule.

### `ui_shader`

```tess
ui_shader : Shader () (fun erase Nat, erase Nat -> Type. if N == 0. if M == 0. struct [Attr std140 true] { .viewport_size: vec 2 F32 = vec 2 F32 [800.0, 600.0], .aa_px: F32 = 0.75, .y_flip: F32 = -1.0, .quads: array 128 UiQuadInstance = /op/repeat (array 128 UiQuadInstance) (array 1 UiQuadInstance [UiQuadInstance { .rect: vec 4 F32 [0.0, 0.0, 0.0, 0.0], .uv: vec 4 F32 [0.0, 0.0, 1.0, 1.0], .fill: vec 4 F32 [0.0, 0.0, 0.0, 0.0], .border_color: vec 4 F32 [0.0, 0.0, 0.0, 0.0], .corner_radii: vec 4 F32 [0.0, 0.0, 0.0, 0.0], .params: vec 4 F32 [0.0, 0.0, 0.0, 0.0] }]) 128 } else if N == 0. if M == 1. Image2D else if N == 0. if M == 2. Sampler else () else () else if N == 0. if M == 2. Sampler else () else () else if N == 0. if M == 1. Image2D else if N == 0. if M == 2. Sampler else () else () else if N == 0. if M == 2. Sampler else () else ()) (fun erase Nat, erase Nat -> Bool. if N == 0. if M == 0. true else if N == 0. if M == 1. true else if N == 0. if M == 2. true else false else false else if N == 0. if M == 2. true else false else false else if N == 0. if M == 1. true else if N == 0. if M == 2. true else false else false else if N == 0. if M == 2. true else false else false) (fun erase enum [Attr backing U8] { .vertex = 0, .fragment = 1, .compute = 2 } -> Bool. if a == .vertex. true else if a == .fragment. true else if a == .compute. false else false)
```

Portable multi-stage inline `.spirv32` shader rendering all Slate UI primitives in instanced batches.


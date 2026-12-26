# Module `/mosaic/ui`

Public `/mosaic/ui` facade exporting Mosaic's bindless Vulkan 1.3 Slate SDF UI renderer,
inline `.spirv64` SDF UI quad shader, and `Window` / `EngineEvents` input bridge.

| Item | Kind | Summary |
| --- | --- | --- |
| [`MosaicUiRenderer`](#mosaicuirenderer) | Type | Bindless Vulkan 1.3 Slate UI renderer parameterized by CPU staging region `R`. |
| [`ScissorBatch`](#scissorbatch) | Type | Contiguous range of `UiQuadInstance`s sharing one hardware Vulkan scissor rectangle. |
| [`UiFrameUniform`](#uiframeuniform) | Type | 16-byte per-frame viewport, DPI anti-aliasing, and color-space uniform stored in a BDA `RingBuffer`. |
| [`UiInputBridge`](#uiinputbridge) | Type | Stateful bridge converting Mosaic window/input and `EngineEvents` streams into Slate `FrameInput`. |
| [`UiPushConstants`](#uipushconstants) | Type | 16-byte push constant block validated via `/refl/layoutHash` against `ui_shader`. |
| [`UiQuadInstance`](#uiquadinstance) | Type | 112-byte scalar-layout per-instance UI quad stored in a persistently mapped BDA `SliceRingBuffer`. |
| [`UiRenderStats`](#uirenderstats) | Type | Per-frame UI quad, batch, glyph, and atlas upload telemetry. |
| [`default_max_quads`](#default_max_quads) | Constant | Default per-frame capacity of the persistently mapped BDA `UiQuadInstance` ring buffer. |
| [`kind_alpha_glyph`](#kind_alpha_glyph) | Constant | Quad kind value for single-channel R8 alpha-coverage glyphs. |
| [`kind_color_glyph`](#kind_color_glyph) | Constant | Quad kind value for premultiplied `RGBA8` color glyphs (`COLR`/`CBDT`). |
| [`kind_image`](#kind_image) | Constant | Quad kind value for rounded textured images. |
| [`kind_rect`](#kind_rect) | Constant | Quad kind value for solid, rounded, and bordered rectangles. |
| [`kind_sdf_glyph`](#kind_sdf_glyph) | Constant | Quad kind value for single-channel R8 signed-distance-field glyphs. |
| [`kind_shadow`](#kind_shadow) | Constant | Quad kind value for analytical Gaussian-like rounded-box drop shadows. |
| [`ui_shader`](#ui_shader) | Constant | Inline `.spirv64` SDF UI quad shader sharing `UiQuadInstance`, `UiFrameUniform`, and `UiPushConstants`. |

## Types

### `MosaicUiRenderer`

```tess
MosaicUiRenderer : fun R: Region -> Type
```

Bindless Vulkan 1.3 Slate UI renderer parameterized by CPU staging region `R`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.hot_pipe` | `HotPipeline UiPushConstants` | Hot-reloadable inline `.spirv64` SDF UI pipeline. |
| `.instances` | `SliceRingBuffer UiQuadInstance` | Per-frame persistently mapped BDA `UiQuadInstance` ring buffer. |
| `.uniforms` | `RingBuffer UiFrameUniform` | Per-frame persistently mapped BDA `UiFrameUniform` ring buffer. |
| `.white_img` | `Image` | 1x1 opaque white RGBA8 image bound for solid, border, and shadow quads. |
| `.has_white` | `Bool` | `true` while `white_img` is live. |
| `.atlas_img` | `Image` | Bindless `VK_FORMAT_R8_UNORM` GPU texture backing `atlas`. |
| `.has_atlas_img` | `Bool` | `true` while `atlas_img` is live. |
| `.atlas_gpu_gen` | `U32` | Last uploaded `atlas.generation` to detect atlas resizes. |
| `.color_atlas_img` | `Image` | Bindless `VK_FORMAT_R8G8B8A8_UNORM` GPU texture backing `color_atlas`. |
| `.has_color_atlas_img` | `Bool` | `true` while `color_atlas_img` is live. |
| `.color_atlas_gpu_gen` | `U32` | Last uploaded `color_atlas.generation` to detect color atlas resizes. |
| `.linear_samp` | `Sampler` | Clamp-to-edge trilinear sampler used for TTF glyphs, color glyphs, and non-tiled images. |
| `.repeat_linear_samp` | `Sampler` | Repeat trilinear sampler used for tiled UI images (`uv` outside `[0, 1]`). |
| `.nearest_samp` | `Sampler` | Clamp-to-edge nearest sampler used for crisp pixel bitmap fonts. |
| `.atlas` | `GlyphAtlas R` | CPU skyline `R8` glyph atlas with dirty-rect tracking. |
| `.color_atlas` | `GlyphAtlas R` | CPU skyline `RGBA8` color-glyph atlas with dirty-rect tracking. |
| `.default_font` | `DefaultFontStorage R` | Embedded 8x8 ASCII bitmap default font storage (registered at `FontId.default`). |
| `.owned_fonts` | `ArrayList R (ArrayList R U8)` | Owned `.ttf`/`.otf` font byte buffers kept alive for `fonts`. |
| `.fonts` | `FontRegistry R R` | Font registry discharging `effect TextShaper` and lazy atlas rasterization. |
| `.staging` | `ArrayList R UiQuadInstance` | Reusable per-frame CPU instance staging array. |
| `.batches` | `ArrayList R ScissorBatch` | Reusable per-frame scissor draw batch array. |
| `.clip_stack` | `ArrayList R Rect` | Reusable logical scissor clip stack. |
| `.dirty_buf` | `ArrayList R U8` | Reusable contiguous scratch buffer for incremental `GlyphAtlas` sub-rect staging uploads. |
| `.prepared_glyphs` | `ArrayList R struct { .valid: Bool = false, .int_x: F32 = 0.0, .resolved: struct { .entry: struct { .rect: struct { .x: U32 = 0, .y: U32 = 0, .w: U32 = 0, .h: U32 = 0 } = struct { .x: U32 = 0, .y: U32 = 0, .w: U32 = 0, .h: U32 = 0 } { .x: 0, .y: 0, .w: 0, .h: 0 }, .bearing_x: I32 = 0, .bearing_y: I32 = 0, .is_sdf: Bool = false, .is_color: Bool = false } = struct { .rect: struct { .x: U32 = 0, .y: U32 = 0, .w: U32 = 0, .h: U32 = 0 } = struct { .x: U32 = 0, .y: U32 = 0, .w: U32 = 0, .h: U32 = 0 } { .x: 0, .y: 0, .w: 0, .h: 0 }, .bearing_x: I32 = 0, .bearing_y: I32 = 0, .is_sdf: Bool = false, .is_color: Bool = false } { .rect: struct { .x: U32 = 0, .y: U32 = 0, .w: U32 = 0, .h: U32 = 0 } { .x: 0, .y: 0, .w: 0, .h: 0 }, .bearing_x: 0, .bearing_y: 0, .is_sdf: false, .is_color: false }, .uv: vec 4 F32 = vec 4 F32 [0.0, 0.0, 0.0, 0.0], .px_scale: F32 = 1.0 } = struct { .entry: struct { .rect: struct { .x: U32 = 0, .y: U32 = 0, .w: U32 = 0, .h: U32 = 0 } = struct { .x: U32 = 0, .y: U32 = 0, .w: U32 = 0, .h: U32 = 0 } { .x: 0, .y: 0, .w: 0, .h: 0 }, .bearing_x: I32 = 0, .bearing_y: I32 = 0, .is_sdf: Bool = false, .is_color: Bool = false } = struct { .rect: struct { .x: U32 = 0, .y: U32 = 0, .w: U32 = 0, .h: U32 = 0 } = struct { .x: U32 = 0, .y: U32 = 0, .w: U32 = 0, .h: U32 = 0 } { .x: 0, .y: 0, .w: 0, .h: 0 }, .bearing_x: I32 = 0, .bearing_y: I32 = 0, .is_sdf: Bool = false, .is_color: Bool = false } { .rect: struct { .x: U32 = 0, .y: U32 = 0, .w: U32 = 0, .h: U32 = 0 } { .x: 0, .y: 0, .w: 0, .h: 0 }, .bearing_x: 0, .bearing_y: 0, .is_sdf: false, .is_color: false }, .uv: vec 4 F32 = vec 4 F32 [0.0, 0.0, 0.0, 0.0], .px_scale: F32 = 1.0 } { .entry: struct { .rect: struct { .x: U32 = 0, .y: U32 = 0, .w: U32 = 0, .h: U32 = 0 } = struct { .x: U32 = 0, .y: U32 = 0, .w: U32 = 0, .h: U32 = 0 } { .x: 0, .y: 0, .w: 0, .h: 0 }, .bearing_x: I32 = 0, .bearing_y: I32 = 0, .is_sdf: Bool = false, .is_color: Bool = false } { .rect: struct { .x: U32 = 0, .y: U32 = 0, .w: U32 = 0, .h: U32 = 0 } { .x: 0, .y: 0, .w: 0, .h: 0 }, .bearing_x: 0, .bearing_y: 0, .is_sdf: false, .is_color: false }, .uv: vec 4 F32 [0.0, 0.0, 0.0, 0.0], .px_scale: 1.0 } }` | Reusable per-frame resolved glyph cache avoiding duplicate atlas lookups between passes. |
| `.is_srgb` | `Bool` | `true` when the target pipeline color format is sRGB (`b8g8r8a8_srgb` / `r8g8b8a8_srgb`). |
| `.last_stats` | `UiRenderStats` | Telemetry from the most recent `uploadAndPrepare` / `renderFrame`. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun $RG: Region, gpu: ptr RG Gpu, $RC: Region, init_cmd: ptr RC CommandBuffer, format: enum { .unknown, .r8_unorm, .r8g8_unorm, .r8g8b8a8_unorm, .r8g8b8a8_srgb, .b8g8r8a8_unorm, .b8g8r8a8_srgb, .r16g16b16a16_sfloat, .r32g32b32a32_sfloat, .bc1_rgba_unorm, .bc1_rgba_srgb, .bc3_unorm, .bc3_srgb, .bc4_unorm, .bc5_unorm, .bc7_unorm, .bc7_srgb, .d32_sfloat, .d24_unorm_s8_uint }, max_quads: U32 -> MosaicUiRenderer R with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read RG, /mem/Read RC, /mem/Write RC, /mem/Write R, /mem/Write RG, Alloc R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Initialize Vulkan 1.3 SDF UI pipeline, BDA ring buffers, `R8_UNORM` glyph atlas, and default font. |
| `deinit` | `fun $RS: Region, self: ptr RS (MosaicUiRenderer R), $RG: Region, gpu: ptr RG Gpu -> () with [/host/Interop, /mem/Read R, /mem/Read RS, /mem/Read RG, /mem/Write RG, /mem/Write R, /mem/Write RS, Alloc R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Destroy all GPU pipelines, ring buffers, images, and CPU pools owned by this renderer. |
| `loadTtfBytesFace` | `fun $RS: Region, self: ptr RS (MosaicUiRenderer R), $Rb: Region, ttf_bytes: str Rb, face_index: U32 -> FontId with [/ctrl/Err, /mem/Read R, /mem/Read RS, /mem/Read Rb, /mem/Write R, /mem/Write RS, Alloc R]` | Copy `ttf_bytes` into owned storage, parse face `face_index` (supporting `.ttc` collections), and register it. |
| `loadTtfBytes` | `fun $RS: Region, self: ptr RS (MosaicUiRenderer R), $Rb: Region, ttf_bytes: str Rb -> FontId with [/ctrl/Err, /mem/Read R, /mem/Read RS, /mem/Read Rb, /mem/Write R, /mem/Write RS, Alloc R]` | Copy `ttf_bytes` into owned storage, parse the TrueType/OpenType face, and register it. |
| `registerStaticTtf` | `fun $RS: Region, self: ptr RS (MosaicUiRenderer R), ttf_bytes: str 'Constant, face_index: U32 -> FontId with [/ctrl/Err, /mem/Read R, /mem/Read RS, /mem/Write R, /mem/Write RS, Alloc R]` | Parse and register a zero-copy `'Constant` embedded TrueType/OpenType face (`face_index` supports `.ttc`). |
| `loadTtfFileFace` | `fun $RS: Region, self: ptr RS (MosaicUiRenderer R), $Rp: Region, path: str Rp, face_index: U32 -> FontId with [/ctrl/Err, /mem/Read R, /mem/Read RS, /mem/Read Rp, /mem/Write R, /mem/Write RS, Alloc R, FsRead R]` | Read a `.ttf`/`.otf`/`.ttc` file from disk, parse `face_index`, and register it in `FontRegistry`. |
| `loadTtfFile` | `fun $RS: Region, self: ptr RS (MosaicUiRenderer R), $Rp: Region, path: str Rp -> FontId with [/ctrl/Err, /mem/Read R, /mem/Read RS, /mem/Read Rp, /mem/Write R, /mem/Write RS, Alloc R, FsRead R]` | Read a `.ttf`/`.otf` file from disk, parse it, and register it in `FontRegistry`. |
| `loadBundledSans` | `fun $RS: Region, self: ptr RS (MosaicUiRenderer R) -> FontId with [/ctrl/Err, /mem/Read R, /mem/Read RS, /mem/Write R, /mem/Write RS, Alloc R]` | Register Slate's bundled sans-serif Regular TrueType font (zero-copy `'Constant`). |
| `loadBundledBold` | `fun $RS: Region, self: ptr RS (MosaicUiRenderer R) -> FontId with [/ctrl/Err, /mem/Read R, /mem/Read RS, /mem/Write R, /mem/Write RS, Alloc R]` | Register Slate's bundled sans-serif Bold TrueType font (zero-copy `'Constant`). |
| `loadBundledMono` | `fun $RS: Region, self: ptr RS (MosaicUiRenderer R) -> FontId with [/ctrl/Err, /mem/Read R, /mem/Read RS, /mem/Write R, /mem/Write RS, Alloc R]` | Register Slate's bundled monospace Regular TrueType font (zero-copy `'Constant`). |
| `addFallbackFont` | `fun $RS: Region, self: ptr RS (MosaicUiRenderer R), fallback: FontId -> () with [/ctrl/Err, /mem/Read R, /mem/Read RS, /mem/Write R, /mem/Write RS, Alloc R]` | Append `fallback` to the global fallback chain. |
| `addFontFallback` | `fun $RS: Region, self: ptr RS (MosaicUiRenderer R), primary: FontId, fallback: FontId -> () with [/ctrl/Err, /mem/Read R, /mem/Read RS, /mem/Write R, /mem/Write RS, Alloc R]` | Append a per-primary fallback font link. |
| `addScriptFallback` | `fun $Rs: Region, self: ptr Rs (MosaicUiRenderer R), script: Script, fallback: FontId -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Register a script-specific fallback font (for example `Script.arabic` or `Script.han`). |
| `addLanguageFallback` | `fun $RS: Region, self: ptr RS (MosaicUiRenderer R), language: OtTag, fallback: FontId -> () with [/ctrl/Err, /mem/Read R, /mem/Read RS, /mem/Write R, /mem/Write RS, Alloc R]` | Register a language-specific fallback font (for Han Unification tags like `JAN `, `ZHS `, `ZHT `). |
| `setFontMeta` | `fun $RS: Region, self: ptr RS (MosaicUiRenderer R), font_id: FontId, meta: struct { .is_emoji: Bool = false, .language: OtTag = /op/convert OtTag 0 } -> () with [/mem/Read R, /mem/Read RS, /mem/Write R]` | Update fallback metadata (`is_emoji`, `language`) on a registered font. |
| `runTextShaper` | `fun $RS: Region, self: ptr RS (MosaicUiRenderer R), $O: Type, $Rest: Row, body: (fun -> O with [TextShaper, ...Rest]) -> O with [/ctrl/Err, /mem/Read R, /mem/Read RS, /mem/Write R, Alloc R, ...Rest]` | Discharge `effect TextShaper` against this renderer's `FontRegistry`. |
| `whiteHandle` | `fun $RS: Region, self: ptr RS (MosaicUiRenderer R) -> ImageHandle with [/mem/Read RS]` | Return the bindless image descriptor index for the 1x1 white texture. |
| `atlasHandle` | `fun $RS: Region, self: ptr RS (MosaicUiRenderer R) -> ImageHandle with [/mem/Read RS]` | Return the bindless image descriptor index for the `R8_UNORM` glyph atlas texture. |
| `colorAtlasHandle` | `fun $RS: Region, self: ptr RS (MosaicUiRenderer R) -> ImageHandle with [/mem/Read RS]` | Return the bindless image descriptor index for the `R8G8B8A8_UNORM` color-glyph atlas texture. |
| `uploadAndPrepare` | `fun $RS: Region, self: ptr RS (MosaicUiRenderer R), $RG: Region, gpu: ptr RG Gpu, $RC: Region, cmd: ptr RC CommandBuffer, frame_id: U32, target_extent: vec 2 U32, viewport_w: F32, viewport_h: F32, scale_factor: F32, $Rc: Region, commands: ptr Rc slice union [Attr tag enum { .rect, .image, .glyph_run, .scissor_push, .scissor_pop, .custom }] { .rect: struct { .bounds: Rect = Rect { .x: 0.0, .y: 0.0, .w: 0.0, .h: 0.0 }, .fill: array 4 F32 = array 4 F32 [0.0, 0.0, 0.0, 0.0], .border_color: array 4 F32 = array 4 F32 [0.0, 0.0, 0.0, 0.0], .border_widths: array 4 F32 = array 4 F32 [0.0, 0.0, 0.0, 0.0], .corner_radii: array 4 F32 = array 4 F32 [0.0, 0.0, 0.0, 0.0], .shadow_color: array 4 F32 = array 4 F32 [0.0, 0.0, 0.0, 0.0], .shadow_offset: vec 2 F32 = vec 2 F32 [0.0, 0.0], .shadow_blur: F32 = 0.0 }, .image: struct { .bounds: Rect = Rect { .x: 0.0, .y: 0.0, .w: 0.0, .h: 0.0 }, .uv: vec 4 F32 = vec 4 F32 [0.0, 0.0, 1.0, 1.0], .tint: array 4 F32 = array 4 F32 [1.0, 1.0, 1.0, 1.0], .corner_radii: array 4 F32 = array 4 F32 [0.0, 0.0, 0.0, 0.0], .texture_id: U32 = 0 }, .glyph_run: struct { .origin: vec 2 F32 = vec 2 F32 [0.0, 0.0], .clip_bounds: Rect = Rect { .x: 0.0, .y: 0.0, .w: 0.0, .h: 0.0 }, .color: array 4 F32 = array 4 F32 [1.0, 1.0, 1.0, 1.0], .font_id: FontId = /op/convert FontId 0, .font_size: F32 = 14.0, .glyph_offset: U32 = 0, .glyph_count: U32 = 0, .underline: Bool = false, .strikethrough: Bool = false }, .scissor_push: Rect, .scissor_pop: (), .custom: struct { .bounds: Rect = Rect { .x: 0.0, .y: 0.0, .w: 0.0, .h: 0.0 }, .tag: U32 = 0, .user_data: U64 = 0 } }, $Rg: Region, shaped_glyphs: ptr Rg slice struct { .glyph_id: U32 = 0, .cluster: U32 = 0, .x_advance: F32 = 0.0, .y_advance: F32 = 0.0, .x_offset: F32 = 0.0, .y_offset: F32 = 0.0, .flags: GlyphFlags = /op/convert GlyphFlags 0 } -> UiRenderStats with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read RS, /mem/Read RG, /mem/Write RG, /mem/Write R, /mem/Write RS, Alloc R, /mem/Write RC, /mem/Read RC, /mem/Read Rc, /mem/Read Rg, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Lower `commands` + `shaped_glyphs`, upload newly rasterized glyphs (outside dynamic rendering), and write per-frame BDA quad and uniform ring buffers. |
| `drawOverlay` | `fun $RS: Region, self: ptr RS (MosaicUiRenderer R), frame_id: U32, $RC: Region, cmd: ptr RC CommandBuffer, target_extent: vec 2 U32 -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read RS, /mem/Read RC, /mem/Write RC, /mem/Read 'C]` | Draw all prepared UI scissor batches inside an already-open dynamic rendering pass. |
| `renderFrame` | `fun $RS: Region, self: ptr RS (MosaicUiRenderer R), $RG: Region, gpu: ptr RG Gpu, $RC: Region, cmd: ptr RC CommandBuffer, frame_id: U32, target: RenderTarget, clear_color: opt vec 4 F32, viewport_w: F32, viewport_h: F32, scale_factor: F32, $Rc: Region, commands: ptr Rc slice union [Attr tag enum { .rect, .image, .glyph_run, .scissor_push, .scissor_pop, .custom }] { .rect: struct { .bounds: Rect = Rect { .x: 0.0, .y: 0.0, .w: 0.0, .h: 0.0 }, .fill: array 4 F32 = array 4 F32 [0.0, 0.0, 0.0, 0.0], .border_color: array 4 F32 = array 4 F32 [0.0, 0.0, 0.0, 0.0], .border_widths: array 4 F32 = array 4 F32 [0.0, 0.0, 0.0, 0.0], .corner_radii: array 4 F32 = array 4 F32 [0.0, 0.0, 0.0, 0.0], .shadow_color: array 4 F32 = array 4 F32 [0.0, 0.0, 0.0, 0.0], .shadow_offset: vec 2 F32 = vec 2 F32 [0.0, 0.0], .shadow_blur: F32 = 0.0 }, .image: struct { .bounds: Rect = Rect { .x: 0.0, .y: 0.0, .w: 0.0, .h: 0.0 }, .uv: vec 4 F32 = vec 4 F32 [0.0, 0.0, 1.0, 1.0], .tint: array 4 F32 = array 4 F32 [1.0, 1.0, 1.0, 1.0], .corner_radii: array 4 F32 = array 4 F32 [0.0, 0.0, 0.0, 0.0], .texture_id: U32 = 0 }, .glyph_run: struct { .origin: vec 2 F32 = vec 2 F32 [0.0, 0.0], .clip_bounds: Rect = Rect { .x: 0.0, .y: 0.0, .w: 0.0, .h: 0.0 }, .color: array 4 F32 = array 4 F32 [1.0, 1.0, 1.0, 1.0], .font_id: FontId = /op/convert FontId 0, .font_size: F32 = 14.0, .glyph_offset: U32 = 0, .glyph_count: U32 = 0, .underline: Bool = false, .strikethrough: Bool = false }, .scissor_push: Rect, .scissor_pop: (), .custom: struct { .bounds: Rect = Rect { .x: 0.0, .y: 0.0, .w: 0.0, .h: 0.0 }, .tag: U32 = 0, .user_data: U64 = 0 } }, $Rg: Region, shaped_glyphs: ptr Rg slice struct { .glyph_id: U32 = 0, .cluster: U32 = 0, .x_advance: F32 = 0.0, .y_advance: F32 = 0.0, .x_offset: F32 = 0.0, .y_offset: F32 = 0.0, .flags: GlyphFlags = /op/convert GlyphFlags 0 } -> UiRenderStats with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read RS, /mem/Read RG, /mem/Write RG, /mem/Write R, /mem/Write RS, Alloc R, /mem/Write RC, /mem/Read RC, Alloc 'C, /mem/Read 'C, /mem/Write 'C, /mem/Read Rc, /mem/Read Rg]` | Convenience all-in-one frame render: upload glyphs/quads, open dynamic rendering pass, and draw UI. |

### `ScissorBatch`

```tess
ScissorBatch = ScissorBatch
```

Contiguous range of `UiQuadInstance`s sharing one hardware Vulkan scissor rectangle.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.scissor` | `Rect2D` | Clamped physical scissor rectangle in framebuffer pixels. |
| `.first_instance` | `U32` | Starting `first_instance` offset in the current frame's `SliceRingBuffer`. |
| `.instance_count` | `U32` | Number of quad instances in this draw batch. |

### `UiFrameUniform`

```tess
UiFrameUniform = UiFrameUniform
```

16-byte per-frame viewport, DPI anti-aliasing, and color-space uniform stored in a BDA `RingBuffer`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.viewport_size` | `vec 2 F32` | Logical viewport dimensions `[width, height]`. |
| `.aa_px` | `F32` | Analytical anti-aliasing half-width in logical pixels (`0.75 / max(scale_factor, 1.0)`). |
| `.srgb_output` | `F32` | `1.0` when targeting an sRGB render attachment (shader converts sRGB inputs to linear), `0.0` for UNORM. |

### `UiInputBridge`

```tess
UiInputBridge = newtype struct { .prev_mouse_buttons: U8 = 0, .last_cursor: enum [Attr backing U8] { .default = 0, .pointer = 1, .text = 2, .resize_ew = 3, .resize_ns = 4, .grab = 5, .grabbing = 6, .not_allowed = 7 } = .default, .pending_paste: Bool = false, .scroll_scale: F32 = 32.0, .key_cursor: EventCursor = /op/convert EventCursor 0, .char_cursor: EventCursor = /op/convert EventCursor 0, .mouse_move_cursor: EventCursor = /op/convert EventCursor 0, .mouse_btn_cursor: EventCursor = /op/convert EventCursor 0, .scroll_cursor: EventCursor = /op/convert EventCursor 0, .resize_cursor: EventCursor = /op/convert EventCursor 0 }
```

Stateful bridge converting Mosaic window/input and `EngineEvents` streams into Slate `FrameInput`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.prev_mouse_buttons` | `U8` | Previous mouse button bitmask used for event-driven transitions. |
| `.last_cursor` | `enum [Attr backing U8] { .default = 0, .pointer = 1, .text = 2, .resize_ew = 3, .resize_ns = 4, .grab = 5, .grabbing = 6, .not_allowed = 7 }` | Last applied platform cursor shape. |
| `.pending_paste` | `Bool` | `true` when the previous frame's widget requested clipboard paste text. |
| `.scroll_scale` | `F32` | Logical pixel scroll multiplier per wheel notch (`+32.0` matches normalized `/grout/window` +Y-down scroll). |
| `.key_cursor` | `EventCursor` | Event cursors for queued `EngineEvents` consumption (`feedFromEngineEvents`). |
| `.char_cursor` | `EventCursor` |  |
| `.mouse_move_cursor` | `EventCursor` |  |
| `.mouse_btn_cursor` | `EventCursor` |  |
| `.scroll_cursor` | `EventCursor` |  |
| `.resize_cursor` | `EventCursor` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun -> UiInputBridge` | Create a new `UiInputBridge` with default desktop scroll scaling. |
| `feedFromInputState` | `fun $Rs: Region, self: ptr Rs UiInputBridge, $Rw: Region, win_state: ptr Rw WindowState, $Ri: Region, inp: ptr Ri InputState, dt: F32, $Ro: Region, out: ptr Ro FrameInput -> () with [/mem/Read Rs, /mem/Read Rw, /mem/Write Rs, /mem/Read Ri, /mem/Read Ro, /mem/Write Ro]` | Populate `out` directly from a polled `/grout/window/WindowState` and `/grout/window/InputState`. |
| `feedFromWindow` | `fun $Rs: Region, self: ptr Rs UiInputBridge, $Rw: Region, win: ptr Rw Window, $Ri: Region, inp: ptr Ri InputState, dt: F32, $Ro: Region, out: ptr Ro FrameInput -> () with [/host/Interop, /mem/Read Rs, /mem/Read Rw, /mem/Write Rs, /mem/Read Ri, /mem/Read Ro, /mem/Write Ro, /mem/Read 'C, Affinity 'Main]` | Populate `out` from a live desktop `Window` and polled `InputState`, including OS clipboard paste. |
| `feedFromEngineEvents` | `fun $Rs: Region, self: ptr Rs UiInputBridge, $Rw: Region, $RM: Region, $RSlab: Region, world: ptr Rw (World RM RSlab), events: struct { .frame_begin: Event struct { .frame: U64 = 0, .dt: F32 = 0.0, .elapsed: F64 = 0.0, .now_ns: I64 = 0, .viewport_w: U32 = 0, .viewport_h: U32 = 0 } = (Event struct { .frame: U64 = 0, .dt: F32 = 0.0, .elapsed: F64 = 0.0, .now_ns: I64 = 0, .viewport_w: U32 = 0, .viewport_h: U32 = 0 }).fromId (/op/convert (IdU32 'Event) 0), .frame_end: Event struct { .frame: U64 = 0, .dt: F32 = 0.0, .drawn_quads: U32 = 0, .alloc_used_bytes: U64 = 0 } = (Event struct { .frame: U64 = 0, .dt: F32 = 0.0, .drawn_quads: U32 = 0, .alloc_used_bytes: U64 = 0 }).fromId (/op/convert (IdU32 'Event) 0), .window_resize: Event struct { .width: U32 = 0, .height: U32 = 0, .prev_width: U32 = 0, .prev_height: U32 = 0 } = (Event struct { .width: U32 = 0, .height: U32 = 0, .prev_width: U32 = 0, .prev_height: U32 = 0 }).fromId (/op/convert (IdU32 'Event) 0), .key: Event struct { .key: U16 = 0, .pressed: Bool = false, .repeat: Bool = false, .down: Bool = false, .released: Bool = false } = (Event struct { .key: U16 = 0, .pressed: Bool = false, .repeat: Bool = false, .down: Bool = false, .released: Bool = false }).fromId (/op/convert (IdU32 'Event) 0), .char_input: Event struct { .codepoint: U32 = 0 } = (Event struct { .codepoint: U32 = 0 }).fromId (/op/convert (IdU32 'Event) 0), .mouse_move: Event struct { .x: F32 = 0.0, .y: F32 = 0.0 } = (Event struct { .x: F32 = 0.0, .y: F32 = 0.0 }).fromId (/op/convert (IdU32 'Event) 0), .mouse_button: Event struct { .button: U8 = 0, .pressed: Bool = false, .released: Bool = false, .x: F32 = 0.0, .y: F32 = 0.0 } = (Event struct { .button: U8 = 0, .pressed: Bool = false, .released: Bool = false, .x: F32 = 0.0, .y: F32 = 0.0 }).fromId (/op/convert (IdU32 'Event) 0), .mouse_scroll: Event struct { .scroll_x: F32 = 0.0, .scroll_y: F32 = 0.0, .x: F32 = 0.0, .y: F32 = 0.0 } = (Event struct { .scroll_x: F32 = 0.0, .scroll_y: F32 = 0.0, .x: F32 = 0.0, .y: F32 = 0.0 }).fromId (/op/convert (IdU32 'Event) 0), .mod_reloaded: Event struct { .mod_id_hash: U64 = 0, .generation: U32 = 0, .outcome: U32 = 0, .shaders_swapped: U32 = 0 } = (Event struct { .mod_id_hash: U64 = 0, .generation: U32 = 0, .outcome: U32 = 0, .shaders_swapped: U32 = 0 }).fromId (/op/convert (IdU32 'Event) 0), .asset_reloaded: Event struct { .mount_id: U32 = 0, .generation: U32 = 0, .outcome: U32 = 0 } = (Event struct { .mount_id: U32 = 0, .generation: U32 = 0, .outcome: U32 = 0 }).fromId (/op/convert (IdU32 'Event) 0) }, scale_factor: F32, dt: F32, $Ro: Region, out: ptr Ro FrameInput -> () with [/ctrl/Err, /mem/Read Rs, /mem/Read Rw, /mem/Read RM, /mem/Write Rs, /mem/Read Ro, /mem/Write Ro]` | Drain queued `/mosaic/events/EngineEvents` from `world` into `out` for event-driven Mosaic apps. |
| `applyFrameOutput` | `fun $Rs: Region, self: ptr Rs UiInputBridge, $Rw: Region, win: ptr Rw Window, $Ro: Region, output: ptr Ro FrameOutput -> () with [/host/Interop, /mem/Read Rs, /mem/Read Rw, /mem/Write Rw, /mem/Write Rs, /mem/Read Ro, Affinity 'Main]` | Apply Slate's `FrameOutput` cursor shape, clipboard copy, and paste request back to `win`. |

### `UiPushConstants`

```tess
UiPushConstants = UiPushConstants
```

16-byte push constant block validated via `/refl/layoutHash` against `ui_shader`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.quads` | `ptr 'Device buffer UiQuadInstance` | 64-bit GPU device buffer address of the current frame's `UiQuadInstance` slice. |
| `.uniforms` | `ptr 'Device UiFrameUniform` | 64-bit GPU device pointer to the current frame's `UiFrameUniform`. |

### `UiQuadInstance`

```tess
UiQuadInstance = UiQuadInstance
```

112-byte scalar-layout per-instance UI quad stored in a persistently mapped BDA `SliceRingBuffer`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.rect` | `vec 4 F32` | Screen-space quad bounds `[x, y, w, h]` in logical pixels. |
| `.uv` | `vec 4 F32` | Normalized UVs `[u0, v0, u1, v1]` (or inner box `[x, y, w, h]` when `kind == kind_shadow`). |
| `.fill` | `vec 4 F32` | Fill, tint, glyph foreground, or shadow RGBA color. |
| `.border_color` | `vec 4 F32` | Uniform SDF border RGBA color. |
| `.corner_radii` | `vec 4 F32` | Per-corner rounding radii `[top_left, top_right, bottom_right, bottom_left]` in logical pixels. |
| `.params` | `vec 4 F32` | Shader parameters `[border_width, shadow_blur, sdf_softness, kind_flags]`. |
| `.img` | `ImageHandle` | Bindless sampled-image descriptor index (`white_img` for solid/shadow quads, `atlas_img` for glyphs). |
| `.samp` | `SamplerHandle` | Bindless texture sampler descriptor index. |
| `._pad` | `vec 2 U32` | Explicit 16-byte tail alignment padding. |

### `UiRenderStats`

```tess
UiRenderStats = UiRenderStats
```

Per-frame UI quad, batch, glyph, and atlas upload telemetry.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.quad_count` | `U32` | Total `UiQuadInstance` records emitted this frame. |
| `.batch_count` | `U32` | Number of instanced Vulkan draw calls emitted (one per scissor transition). |
| `.glyph_quads` | `U32` | Number of glyph quads emitted from `GlyphRunCmd`s. |
| `.atlas_uploads` | `U32` | Number of incremental or full `GlyphAtlas` staging uploads performed this frame. |
| `.dropped_quads` | `U32` | Number of quads dropped because the per-frame instance ring buffer reached capacity. |

## Constants

### `default_max_quads`

```tess
default_max_quads : U32
```

Default per-frame capacity of the persistently mapped BDA `UiQuadInstance` ring buffer.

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

### `ui_shader`

```tess
ui_shader : Shader UiPushConstants (fun erase Nat, erase Nat -> Type. if N == 0. if M == 0. buffer Image2D else if N == 0. if M == 1. buffer Sampler else () else () else if N == 0. if M == 1. buffer Sampler else () else ()) (fun erase Nat, erase Nat -> Bool. if N == 0. if M == 0. true else if N == 0. if M == 1. true else false else false else if N == 0. if M == 1. true else false else false) (fun erase enum [Attr backing U8] { .vertex = 0, .fragment = 1, .compute = 2 } -> Bool. if a == .vertex. true else if a == .fragment. true else if a == .compute. false else false)
```

Inline `.spirv64` SDF UI quad shader sharing `UiQuadInstance`, `UiFrameUniform`, and `UiPushConstants`.


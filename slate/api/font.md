# Module `/slate/font`

Public `/slate/font` facade for pure-Tess font parsing, rasterization, and glyph atlases.

| Item | Kind | Summary |
| --- | --- | --- |
| [`AtlasEntry`](#atlasentry) | Type | Placement and UV metadata for a single cached glyph inside `GlyphAtlas`. |
| [`BakedFont`](#bakedfont) | Type | Self-contained baked bitmap or SDF font backed by borrowed slices in region `R`. |
| [`BakedGlyph`](#bakedglyph) | Type | Metrics and atlas coordinates for a single baked glyph. |
| [`BakedKern`](#bakedkern) | Type | Pairwise kerning override for a `BakedFont` (in Q8.8 baked pixels). |
| [`DefaultFontStorage`](#defaultfontstorage) | Type | Materialized owned buffers for the embedded default bitmap font (`128x48` R8 atlas, 16x6 grid). |
| [`FontFace`](#fontface) | Type | Zero-copy SFNT / TrueType / OpenType font face backed by borrowed bytes in region `R`. |
| [`GlyphAtlas`](#glyphatlas) | Type | Growable single-channel `R8` skyline glyph atlas backed by allocator region `R`. |
| [`GlyphKey`](#glyphkey) | Type | Cache lookup key identifying one rasterized glyph variant inside `GlyphAtlas`. |
| [`GlyphOutline`](#glyphoutline) | Type | Owned vector outline extracted from a glyph (in unscaled Y-up font design units). |
| [`HMetric`](#hmetric) | Type | Horizontal glyph metrics in unscaled font design units. |
| [`OutlineCmd`](#outlinecmd) | Type | 2D vector outline command in unscaled font design units (Y-up). |
| [`RasterizedColorGlyph`](#rasterizedcolorglyph) | Type | Rasterized premultiplied `RGBA8` color glyph bitmap ready for `GlyphAtlas.insertColorBitmap`. |
| [`RasterizedGlyph`](#rasterizedglyph) | Type | Rasterized single-channel `R8` glyph bitmap and integer baseline placement offsets. |
| [`RectU32`](#rectu32) | Type | Integer pixel rectangle used for atlas regions and dirty-upload tracking. |
| [`RgbaBitmap`](#rgbabitmap) | Type | Decoded premultiplied `RGBA8` bitmap owned by allocator region `R`. |
| [`atlas`](#atlas) | Constant |  |
| [`baked`](#baked) | Constant |  |
| [`bundled`](#bundled) | Constant |  |
| [`cbdt`](#cbdt) | Constant |  |
| [`cff`](#cff) | Constant |  |
| [`colr`](#colr) | Constant |  |
| [`default_font`](#default_font) | Constant |  |
| [`png`](#png) | Constant |  |
| [`raster`](#raster) | Constant |  |
| [`rasterizeGlyph`](#rasterizeglyph) | Function | Convenience wrapper extracting `gid`'s outline from `face` and rasterizing at `font_size` and `sub_x`. |
| [`rasterizeOutline`](#rasterizeoutline) | Function | Rasterize a `GlyphOutline` (in Y-up design units) at `scale = font_size / units_per_em` and subpixel `sub_x`. |
| [`ttf`](#ttf) | Constant |  |

## Types

### `AtlasEntry`

```tess
AtlasEntry = AtlasEntry
```

Placement and UV metadata for a single cached glyph inside `GlyphAtlas`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.rect` | `RectU32` | Pixel rectangle inside the atlas texture (`w == 0` for whitespace/empty glyphs). |
| `.bearing_x` | `I32` | Horizontal pixel offset from glyph origin to left edge of bitmap. |
| `.bearing_y` | `I32` | Vertical pixel offset from baseline to top edge of bitmap (positive upward). |
| `.is_sdf` | `Bool` | True when the entry stores SDF distances rather than coverage alpha. |
| `.is_color` | `Bool` | True when the entry stores premultiplied `RGBA8` color glyph pixels (in an `initRgba` atlas). |

### `BakedFont`

```tess
BakedFont : fun R: Region -> Type
```

Self-contained baked bitmap or SDF font backed by borrowed slices in region `R`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.base_size` | `F32` | Native baked pixel size (for example `12.0` or `32.0`). |
| `.ascent` | `F32` | Ascender in baked pixels (positive upward). |
| `.descent` | `F32` | Descender in baked pixels (negative downward). |
| `.line_gap` | `F32` | Line gap in baked pixels. |
| `.is_sdf` | `Bool` | True when `pixels` stores signed distance field values instead of coverage alpha. |
| `.atlas_width` | `U32` | Atlas width in pixels. |
| `.atlas_height` | `U32` | Atlas height in pixels. |
| `.glyphs` | `ptr R slice BakedGlyph` | Sorted glyph table (ascending by `cp`). |
| `.kerns` | `ptr R slice BakedKern` | Sorted kerning pair table (ascending by `(left_gid, right_gid)`). |
| `.pixels` | `ptr R slice U8` | Row-major `R8` atlas pixel buffer (`atlas_width * atlas_height` bytes). |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `metricsAt` | `fun $Rs: Region, self: ptr Rs (BakedFont R), font_size: F32 -> struct { .units_per_em: U16 = 1000, .ascent: F32 = 0.0, .descent: F32 = 0.0, .line_gap: F32 = 0.0, .x_height: F32 = 0.0, .cap_height: F32 = 0.0, .underline_pos: F32 = 0.0, .underline_thickness: F32 = 1.0 } with [/mem/Read Rs]` | Return scaled `FontMetrics` for target logical size `font_size`. |
| `lookupGlyph` | `fun $Rs: Region, self: ptr Rs (BakedFont R), cp: U32 -> opt BakedGlyph with [/mem/Read R, /mem/Read Rs]` | Look up a `BakedGlyph` by Unicode codepoint `cp` using binary search. |
| `lookupByGlyphId` | `fun $Rs: Region, self: ptr Rs (BakedFont R), glyph_id: U32 -> opt BakedGlyph with [/mem/Read R, /mem/Read Rs]` | Look up a `BakedGlyph` by font glyph index `glyph_id` (O(1) fast path when dense). |
| `lookupKernQ8` | `fun $Rs: Region, self: ptr Rs (BakedFont R), left_gid: U32, right_gid: U32 -> I32 with [/mem/Read R, /mem/Read Rs]` | Look up pairwise kerning adjustment (in Q8.8 baked pixels) between `left_gid` and `right_gid`. |
| `shapeText` | `fun $Rs: Region, self: ptr Rs (BakedFont R), font_size: F32, letter_spacing: F32, $Rt: Region, text: ptr Rt slice U8, cluster_base: U32, $Ro: Region, $Ra: Region, out: ptr Ro (ArrayList Ra struct { .glyph_id: U32 = 0, .cluster: U32 = 0, .x_advance: F32 = 0.0, .y_advance: F32 = 0.0, .x_offset: F32 = 0.0, .y_offset: F32 = 0.0, .flags: GlyphFlags = /op/convert GlyphFlags 0 }) -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Read Rt, /mem/Read Ra, /mem/Read Ro, /mem/Write Ra, /mem/Write Ro, Alloc Ra]` | Shape UTF-8 `text` into positioned `ShapedGlyph`s at `font_size` using baked metrics and kerning. |

### `BakedGlyph`

```tess
BakedGlyph = BakedGlyph
```

Metrics and atlas coordinates for a single baked glyph.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.cp` | `U32` | Unicode codepoint represented by this glyph. |
| `.glyph_id` | `U32` | Glyph index (`gid`). |
| `.x` | `U16` | Pixel X origin inside the baked atlas. |
| `.y` | `U16` | Pixel Y origin inside the baked atlas. |
| `.w` | `U16` | Glyph bitmap width in pixels. |
| `.h` | `U16` | Glyph bitmap height in pixels. |
| `.bearing_x` | `I16` | Horizontal bearing in baked pixels. |
| `.bearing_y` | `I16` | Vertical bearing above baseline in baked pixels. |
| `.advance_q8` | `I32` | Horizontal advance in baked pixels (fixed Q8.8 or integer px * 256). |

### `BakedKern`

```tess
BakedKern = BakedKern
```

Pairwise kerning override for a `BakedFont` (in Q8.8 baked pixels).

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.left_gid` | `U32` | Left glyph ID. |
| `.right_gid` | `U32` | Right glyph ID. |
| `.adjust_q8` | `I32` | Kerning adjustment in Q8.8 baked pixels. |

### `DefaultFontStorage`

```tess
DefaultFontStorage : fun R: Region -> Type
```

Materialized owned buffers for the embedded default bitmap font (`128x48` R8 atlas, 16x6 grid).

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.glyphs` | `ArrayList R BakedGlyph` | Sorted glyph descriptors (`0x20..=0x7E` + `U+FFFD`). |
| `.kerns` | `ArrayList R BakedKern` | Empty kerning slice (monospace). |
| `.pixels` | `ArrayList R U8` | Materialized `128x48` `R8` alpha bitmap atlas. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `build` | `fun () -> DefaultFontStorage R with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R]` | Build the embedded default bitmap font atlas in region `R`. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (DefaultFontStorage R) -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Release owned atlas and glyph storage. |
| `asBakedFont` | `fun $Rs: Region, self: ptr Rs (DefaultFontStorage R) -> BakedFont R with [/mem/Read Rs]` | Return a `BakedFont R` view borrowing this storage. |

### `FontFace`

```tess
FontFace : fun R: Region -> Type
```

Zero-copy SFNT / TrueType / OpenType font face backed by borrowed bytes in region `R`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.data` | `ptr R slice U8` | Borrowed raw font file bytes. |
| `.face_offset` | `USize` | Byte offset of the SFNT table directory header (`0` for standalone fonts, non-zero inside `ttcf`). |
| `.num_tables` | `U16` | Number of SFNT tables in the table directory. |
| `.units_per_em` | `U16` | Font design units per em (`head.unitsPerEm`). |
| `.loca_format` | `U16` | `head.indexToLocFormat` (`0` = short 16-bit offsets, `1` = long 32-bit offsets). |
| `.num_glyphs` | `U16` | Total number of glyphs (`maxp.numGlyphs`). |
| `.num_h_metrics` | `U16` | Number of full `(advance, lsb)` records in `hmtx` (`hhea.numberOfHMetrics`). |
| `.ascent` | `I16` | Unscaled ascender in font design units (positive upward). |
| `.descent` | `I16` | Unscaled descender in font design units (negative downward). |
| `.line_gap` | `I16` | Unscaled line gap in font design units. |
| `.x_height` | `I16` | Unscaled x-height in font design units. |
| `.cap_height` | `I16` | Unscaled cap-height in font design units. |
| `.underline_pos` | `I16` | Unscaled underline position (`post.underlinePosition`). |
| `.underline_thickness` | `I16` | Unscaled underline thickness (`post.underlineThickness`). |
| `.hmtx` | `struct { .offset: USize = 0, .length: USize = 0 }` | Cached `hmtx` table span. |
| `.cmap` | `struct { .offset: USize = 0, .length: USize = 0 }` | Cached `cmap` table span. |
| `.loca` | `struct { .offset: USize = 0, .length: USize = 0 }` | Cached `loca` table span. |
| `.glyf` | `struct { .offset: USize = 0, .length: USize = 0 }` | Cached `glyf` table span. |
| `.cff_span` | `struct { .offset: USize = 0, .length: USize = 0 }` | Cached `CFF ` table span (PostScript `.otf` outlines). |
| `.cff_table` | `struct { .valid: Bool = false, .base_off: USize = 0, .table_len: USize = 0, .global_subrs: struct { .count: U32 = 0, .off_size: U8 = 0, .offsets_start: USize = 0, .data_base: USize = 0, .next_off: USize = 0 } = struct { .count: U32 = 0, .off_size: U8 = 0, .offsets_start: USize = 0, .data_base: USize = 0, .next_off: USize = 0 } { .count: 0, .off_size: 0, .offsets_start: 0, .data_base: 0, .next_off: 0 }, .charstrings: struct { .count: U32 = 0, .off_size: U8 = 0, .offsets_start: USize = 0, .data_base: USize = 0, .next_off: USize = 0 } = struct { .count: U32 = 0, .off_size: U8 = 0, .offsets_start: USize = 0, .data_base: USize = 0, .next_off: USize = 0 } { .count: 0, .off_size: 0, .offsets_start: 0, .data_base: 0, .next_off: 0 }, .local_subrs: struct { .count: U32 = 0, .off_size: U8 = 0, .offsets_start: USize = 0, .data_base: USize = 0, .next_off: USize = 0 } = struct { .count: U32 = 0, .off_size: U8 = 0, .offsets_start: USize = 0, .data_base: USize = 0, .next_off: USize = 0 } { .count: 0, .off_size: 0, .offsets_start: 0, .data_base: 0, .next_off: 0 }, .is_cid: Bool = false, .fd_array: struct { .count: U32 = 0, .off_size: U8 = 0, .offsets_start: USize = 0, .data_base: USize = 0, .next_off: USize = 0 } = struct { .count: U32 = 0, .off_size: U8 = 0, .offsets_start: USize = 0, .data_base: USize = 0, .next_off: USize = 0 } { .count: 0, .off_size: 0, .offsets_start: 0, .data_base: 0, .next_off: 0 }, .fd_select_off: USize = 0, .scale_x: F32 = 1.0, .scale_y: F32 = 1.0 }` | Parsed CFF v1.0 table metadata (populated for PostScript `.otf` fonts). |
| `.kern` | `struct { .offset: USize = 0, .length: USize = 0 }` | Cached `kern` table span. |
| `.gdef` | `struct { .offset: USize = 0, .length: USize = 0 }` | Cached `GDEF` table span. |
| `.gsub` | `struct { .offset: USize = 0, .length: USize = 0 }` | Cached `GSUB` table span. |
| `.gpos` | `struct { .offset: USize = 0, .length: USize = 0 }` | Cached `GPOS` table span. |
| `.cpal` | `struct { .offset: USize = 0, .length: USize = 0 }` | Cached `CPAL` color palette table span. |
| `.colr` | `struct { .offset: USize = 0, .length: USize = 0 }` | Cached `COLR` vector color glyph table span. |
| `.cblc` | `struct { .offset: USize = 0, .length: USize = 0 }` | Cached `CBLC` color bitmap location table span. |
| `.cbdt` | `struct { .offset: USize = 0, .length: USize = 0 }` | Cached `CBDT` color bitmap data table span. |
| `.cmap_fmt12_off` | `USize` | Offset relative to `data` of the chosen `cmap` Format 12 subtable (`0` if absent). |
| `.cmap_fmt4_off` | `USize` | Offset relative to `data` of the chosen `cmap` Format 4 subtable (`0` if absent). |
| `.cmap_fmt14_off` | `USize` | Offset relative to `data` of the `cmap` Format 14 UVS subtable (`0` if absent). |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `parse` | `fun data: ptr R slice U8, face_index: U32 -> opt (FontFace R) with [/mem/Read R]` | Parse a zero-copy `FontFace R` from SFNT/TTC bytes `data` at collection index `face_index`. |
| `tableSlice` | `fun $Rs: Region, self: ptr Rs (FontFace R), tag: OtTag -> opt ptr R slice U8 with [/mem/Read R, /mem/Read Rs]` | Return a borrowed slice of the raw SFNT table matching `tag`, or `null` if absent. |
| `gdefSlice` | `fun $Rs: Region, self: ptr Rs (FontFace R) -> opt ptr R slice U8 with [/mem/Read Rs]` | Return the cached raw `GDEF` table slice if present. |
| `gsubSlice` | `fun $Rs: Region, self: ptr Rs (FontFace R) -> opt ptr R slice U8 with [/mem/Read Rs]` | Return the cached raw `GSUB` table slice if present. |
| `gposSlice` | `fun $Rs: Region, self: ptr Rs (FontFace R) -> opt ptr R slice U8 with [/mem/Read Rs]` | Return the cached raw `GPOS` table slice if present. |
| `cpalSlice` | `fun $Rs: Region, self: ptr Rs (FontFace R) -> opt ptr R slice U8 with [/mem/Read Rs]` | Return the cached raw `CPAL` color palette slice if present. |
| `colrSlice` | `fun $Rs: Region, self: ptr Rs (FontFace R) -> opt ptr R slice U8 with [/mem/Read Rs]` | Return the cached raw `COLR` vector color glyph slice if present. |
| `cblcSlice` | `fun $Rs: Region, self: ptr Rs (FontFace R) -> opt ptr R slice U8 with [/mem/Read Rs]` | Return the cached raw `CBLC` color bitmap location slice if present. |
| `cbdtSlice` | `fun $Rs: Region, self: ptr Rs (FontFace R) -> opt ptr R slice U8 with [/mem/Read Rs]` | Return the cached raw `CBDT` color bitmap data slice if present. |
| `isColorFont` | `fun $Rs: Region, self: ptr Rs (FontFace R) -> Bool with [/mem/Read Rs]` | Return `true` when this face carries `COLR`/`CPAL` or `CBLC`/`CBDT` color glyph tables. |
| `ttcFaceCount` | `fun $Rd: Region, data: ptr Rd slice U8 -> U32 with [/mem/Read Rd]` | Return the number of faces in a `.ttc` / `.otc` collection (`1` for standalone fonts, `0` if invalid). |
| `metricsAt` | `fun $Rs: Region, self: ptr Rs (FontFace R), font_size: F32 -> struct { .units_per_em: U16 = 1000, .ascent: F32 = 0.0, .descent: F32 = 0.0, .line_gap: F32 = 0.0, .x_height: F32 = 0.0, .cap_height: F32 = 0.0, .underline_pos: F32 = 0.0, .underline_thickness: F32 = 1.0 } with [/mem/Read Rs]` | Return scaled `FontMetrics` for logical pixel size `font_size`. |
| `glyphIndex` | `fun $Rs: Region, self: ptr Rs (FontFace R), cp: U32 -> U32 with [/mem/Read R, /mem/Read Rs]` | Look up the glyph index (`gid`) for Unicode scalar `cp` (`0` = `.notdef`). |
| `variationGlyphIndex` | `fun $Rs: Region, self: ptr Rs (FontFace R), cp: U32, vs: U32 -> opt U32 with [/mem/Read R, /mem/Read Rs]` | Look up a Unicode Variation Sequence `(cp, vs)` in `cmap` Format 14, returning `null` if unmapped. |
| `hMetric` | `fun $Rs: Region, self: ptr Rs (FontFace R), gid: U32 -> HMetric with [/mem/Read R, /mem/Read Rs]` | Read horizontal metrics `(advance, lsb)` in font design units for glyph `gid`. |
| `kernPair` | `fun $Rs: Region, self: ptr Rs (FontFace R), left_gid: U32, right_gid: U32 -> I32 with [/mem/Read R, /mem/Read Rs]` | Look up legacy TrueType `kern` Format 0 horizontal kerning pair in font design units. |
| `glyphOutline` | `fun $Rs: Region, self: ptr Rs (FontFace R), Ro: Region, gid: U32 -> GlyphOutline Ro with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Read Ro, /mem/Write Ro, Alloc Ro]` | Extract the full vector `GlyphOutline` (TrueType `glyf` or PostScript `CFF `) for `gid` in design units. |

### `GlyphAtlas`

```tess
GlyphAtlas : fun R: Region -> Type
```

Growable single-channel `R8` skyline glyph atlas backed by allocator region `R`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.width` | `U32` | Current atlas width in pixels. |
| `.height` | `U32` | Current atlas height in pixels. |
| `.max_size` | `U32` | Maximum allowed dimension in pixels before atlas reset. |
| `.bytes_per_pixel` | `U32` | Bytes per pixel (`1` for `R8_UNORM` alpha/SDF atlas, `4` for premultiplied `RGBA8_UNORM` color atlas). |
| `.pixels` | `ArrayList R U8` | Row-major pixel data (`width * height * bytes_per_pixel` bytes). |
| `.skyline` | `ArrayList R struct { .x: U32 = 0, .y: U32 = 0, .w: U32 = 0 }` | Active bottom-left skyline contour segments. |
| `.entries` | `HashMapCustom R GlyphKey AtlasEntry ((Hash GlyphKey).hash) ((Hash GlyphKey).eql)` | Cached `GlyphKey -> AtlasEntry` table. |
| `.dirty_rect` | `opt RectU32` | Pending dirty bounding rectangle awaiting GPU upload (`null` when clean). |
| `.generation` | `U32` | Incremented whenever the atlas resizes or clears so GPU backends recreate textures. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `initWithBpp` | `fun initial_size: U32, max_size: U32, bpp: U32 -> GlyphAtlas R with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R]` | Allocate a new `GlyphAtlas` with dimensions `initial_size x initial_size`, upper bound `max_size`, and `bpp` bytes per pixel (`1` for `R8`, `4` for `RGBA8`). |
| `init` | `fun initial_size: U32, max_size: U32 -> GlyphAtlas R with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R]` | Allocate a new single-channel `R8` `GlyphAtlas` with dimensions `initial_size x initial_size`. |
| `initRgba` | `fun initial_size: U32, max_size: U32 -> GlyphAtlas R with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R]` | Allocate a new premultiplied `RGBA8` `GlyphAtlas` for color glyphs (`COLR`/`CPAL` and `CBDT`/`CBLC`). |
| `deinit` | `fun $Rs: Region, self: ptr Rs (GlyphAtlas R) -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Release all memory owned by this atlas. |
| `clear` | `fun $Rs: Region, self: ptr Rs (GlyphAtlas R) -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Reset all cached glyphs and skyline shelves in place while retaining current texture dimensions. |
| `get` | `fun $Rs: Region, self: ptr Rs (GlyphAtlas R), key: GlyphKey -> opt AtlasEntry with [/mem/Read R, /mem/Read Rs]` | Look up an already-cached glyph entry by `key`. |
| `takeDirtyRect` | `fun $Rs: Region, self: ptr Rs (GlyphAtlas R) -> opt RectU32 with [/mem/Read Rs, /mem/Write Rs]` | Consume and clear the pending dirty rectangle for incremental GPU upload. |
| `pixelSlice` | `fun $Rs: Region, self: ptr Rs (GlyphAtlas R) -> ptr R slice U8 with [/mem/Read Rs]` | Return the raw `R8` pixel buffer slice (`width * height` bytes). |
| `uvRect` | `fun $Rs: Region, self: ptr Rs (GlyphAtlas R), entry: AtlasEntry -> vec 4 F32 with [/mem/Read Rs]` | Compute normalized `[u0, v0, u1, v1]` UV coordinates for `entry`. |
| `insertBitmap` | `fun $Rs: Region, self: ptr Rs (GlyphAtlas R), key: GlyphKey, w: U32, h: U32, bearing_x: I32, bearing_y: I32, is_sdf: Bool, $Rp: Region, src_pixels: ptr Rp slice U8 -> opt AtlasEntry with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R, /mem/Read Rp]` | Insert raw `R8` bitmap `src_pixels` (`w x h`) under `key`, growing the atlas if needed. |
| `insertColorBitmap` | `fun $Rs: Region, self: ptr Rs (GlyphAtlas R), key: GlyphKey, w: U32, h: U32, bearing_x: I32, bearing_y: I32, $Rp: Region, src_pixels: ptr Rp slice U8 -> opt AtlasEntry with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R, /mem/Read Rp]` | Insert a premultiplied `RGBA8` bitmap (`w x h * 4` bytes) under `key` into an `initRgba` atlas. |
| `insertGlyph` | `fun $Rs: Region, self: ptr Rs (GlyphAtlas R), key: GlyphKey, $Rg: Region, $Rgmem: Region, glyph: ptr Rg (RasterizedGlyph Rgmem) -> opt AtlasEntry with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Rg, /mem/Read Rgmem, Alloc R]` | Insert a `RasterizedGlyph` into the atlas under `key`. |

### `GlyphKey`

```tess
GlyphKey = newtype struct { .font_id: U32 = 0, .glyph_id: U32 = 0, .px_size_q4: U16 = 0, .subpixel_bin: U8 = 0, ._pad: U8 = 0 }
```

Cache lookup key identifying one rasterized glyph variant inside `GlyphAtlas`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.font_id` | `U32` | Registered font identifier. |
| `.glyph_id` | `U32` | Font glyph index (`gid`). |
| `.px_size_q4` | `U16` | Quantized pixel size in quarter-pixels (`round(font_size * scale * 4)`). |
| `.subpixel_bin` | `U8` | Horizontal subpixel offset bin (`0..=3`). |
| `._pad` | `U8` | Padding byte. |

### `GlyphOutline`

```tess
GlyphOutline : fun R: Region -> Type
```

Owned vector outline extracted from a glyph (in unscaled Y-up font design units).

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.cmds` | `ArrayList R OutlineCmd` | Ordered sequence of outline drawing commands. |
| `.x_min` | `F32` | Bounding box minimum X in design units. |
| `.y_min` | `F32` | Bounding box minimum Y in design units. |
| `.x_max` | `F32` | Bounding box maximum X in design units. |
| `.y_max` | `F32` | Bounding box maximum Y in design units. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `GlyphOutline R` | Empty glyph outline (such as space or empty glyph). |
| `deinit` | `fun $Rs: Region, self: ptr Rs (GlyphOutline R) -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Release memory owned by this outline. |
| `isEmpty` | `fun $Rs: Region, self: ptr Rs (GlyphOutline R) -> Bool with [/mem/Read Rs]` | Return `true` when the outline contains no drawing commands. |

### `HMetric`

```tess
HMetric = HMetric
```

Horizontal glyph metrics in unscaled font design units.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.advance` | `I32` | Horizontal advance width in font design units. |
| `.lsb` | `I32` | Left side bearing in font design units. |

### `OutlineCmd`

```tess
OutlineCmd = OutlineCmd
```

2D vector outline command in unscaled font design units (Y-up).

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.move_to` | `struct { .x: F32, .y: F32 }` | Move current contour pen to `(x, y)`. |
| `.line_to` | `struct { .x: F32, .y: F32 }` | Straight line segment to `(x, y)`. |
| `.quad_to` | `struct { .cx: F32, .cy: F32, .x: F32, .y: F32 }` | Quadratic Bezier segment with control `(cx, cy)` and endpoint `(x, y)`. |
| `.cubic_to` | `struct { .c1x: F32, .c1y: F32, .c2x: F32, .c2y: F32, .x: F32, .y: F32 }` | Cubic Bezier segment with controls `(c1x, c1y)`, `(c2x, c2y)` and endpoint `(x, y)`. |
| `.close` | `()` | Close the current contour back to its initial point. |

### `RasterizedColorGlyph`

```tess
RasterizedColorGlyph : fun R: Region -> Type
```

Rasterized premultiplied `RGBA8` color glyph bitmap ready for `GlyphAtlas.insertColorBitmap`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.width` | `U32` | Bitmap width in physical pixels. |
| `.height` | `U32` | Bitmap height in physical pixels. |
| `.bearing_x` | `I32` | Horizontal offset from glyph origin to left edge of bitmap in physical pixels. |
| `.bearing_y` | `I32` | Vertical offset from baseline to top edge of bitmap in physical pixels (positive upward). |
| `.pixels` | `ArrayList R U8` | Row-major premultiplied `RGBA8` pixel data (`width * height * 4` bytes). |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `RasterizedColorGlyph R` | Empty `0x0` color glyph. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (RasterizedColorGlyph R) -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Release owned pixel storage. |

### `RasterizedGlyph`

```tess
RasterizedGlyph : fun R: Region -> Type
```

Rasterized single-channel `R8` glyph bitmap and integer baseline placement offsets.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.width` | `U32` | Bitmap width in pixels. |
| `.height` | `U32` | Bitmap height in pixels. |
| `.bearing_x` | `I32` | Horizontal offset in pixels from the glyph origin to the left edge of the bitmap. |
| `.bearing_y` | `I32` | Vertical offset in pixels from the baseline to the top edge of the bitmap (positive upward). |
| `.pixels` | `ArrayList R U8` | Tightly packed row-major `width * height` alpha coverage bytes (`0..=255`). |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `RasterizedGlyph R` | Empty zero-sized glyph bitmap. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (RasterizedGlyph R) -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Release pixel buffer memory. |

### `RectU32`

```tess
RectU32 = RectU32
```

Integer pixel rectangle used for atlas regions and dirty-upload tracking.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.x` | `U32` | Left edge in pixels. |
| `.y` | `U32` | Top edge in pixels. |
| `.w` | `U32` | Width in pixels. |
| `.h` | `U32` | Height in pixels. |

### `RgbaBitmap`

```tess
RgbaBitmap : fun R: Region -> Type
```

Decoded premultiplied `RGBA8` bitmap owned by allocator region `R`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.width` | `U32` | Image width in pixels. |
| `.height` | `U32` | Image height in pixels. |
| `.pixels` | `ArrayList R U8` | Row-major premultiplied `RGBA8` pixel bytes (`width * height * 4`). |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `RgbaBitmap R` | Empty `0x0` RGBA bitmap. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (RgbaBitmap R) -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Release owned pixel storage. |

## Constants

### `atlas`

```tess
atlas : Module
```

### `baked`

```tess
baked : Module
```

### `bundled`

```tess
bundled : Module
```

### `cbdt`

```tess
cbdt : Module
```

### `cff`

```tess
cff : Module
```

### `colr`

```tess
colr : Module
```

### `default_font`

```tess
default_font : Module
```

### `png`

```tess
png : Module
```

### `raster`

```tess
raster : Module
```

### `ttf`

```tess
ttf : Module
```

## Functions

### `rasterizeGlyph`

```tess
rasterizeGlyph : fun
    R: Region
    $Rf: Region
    $Rsrc: Region
    face: ptr Rf (FontFace Rsrc)
    gid: U32
    font_size: F32
    sub_x: F32
-> RasterizedGlyph R
    with [
        /ctrl/Err
        /mem/Read R
        /mem/Read Rf
        /mem/Write R
        /mem/Read Rsrc
        Alloc R
    ]
```

Convenience wrapper extracting `gid`'s outline from `face` and rasterizing at `font_size` and `sub_x`.

### `rasterizeOutline`

```tess
rasterizeOutline : fun
    R: Region
    $Ro: Region
    $Rsrc: Region
    outline: ptr Ro (GlyphOutline Rsrc)
    scale: F32
    sub_x: F32
-> RasterizedGlyph R
    with [
        /ctrl/Err
        /mem/Read R
        /mem/Read Ro
        /mem/Write R
        /mem/Read Rsrc
        Alloc R
    ]
```

Rasterize a `GlyphOutline` (in Y-up design units) at `scale = font_size / units_per_em` and subpixel `sub_x`.


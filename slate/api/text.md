# Module `/slate/text`

Public `/slate/text` facade for Unicode layout algorithms and pure-Tess OpenType shaping.

| Item | Kind | Summary |
| --- | --- | --- |
| [`BidiClass`](#bidiclass) | Type | UAX #9 Unicode Bidirectional Character Type (`Bidi_Class`). |
| [`BreakKind`](#breakkind) | Type | Classification of a line-break opportunity at a logical UTF-8 byte boundary. |
| [`Direction`](#direction) | Type | Bidirectional layout direction preference. |
| [`FontEntryMeta`](#fontentrymeta) | Type | Per-font fallback classification metadata stored alongside registered faces. |
| [`FontId`](#fontid) | Type | Opaque identifier referencing a registered font face. |
| [`FontMetrics`](#fontmetrics) | Type | Typographic vertical metrics scaled to logical pixels for a `(FontId, font_size)` pair. |
| [`FontRegistry`](#fontregistry) | Type | Registry mapping `FontId` handles to loaded font faces, fallback chains, and `effect TextShaper`. |
| [`FontRunSpan`](#fontrunspan) | Type | Resolved homogeneous font-fallback run span covering a prefix of a script/BiDi run. |
| [`GlyphFlags`](#glyphflags) | Type | Bitflags carried by each shaped glyph matching HarfBuzz glyph flags. |
| [`LineBreakClass`](#linebreakclass) | Type | UAX #14 Unicode Line_Break property values (Unicode 18.0.0). |
| [`OtTag`](#ottag) | Type | Big-endian 4-byte OpenType table, script, language, or feature tag. |
| [`ResolvedAtlasGlyph`](#resolvedatlasglyph) | Type | Atlas placement, UV coordinates, and logical-pixel scaling for one resolved glyph quad. |
| [`ResolvedDirection`](#resolveddirection) | Type | Resolved concrete horizontal direction after UAX #9 paragraph resolution. |
| [`Script`](#script) | Type | Compact Unicode script identifier (`0..=255`) covering all Unicode 18.0.0 scripts. |
| [`ShapeRunRequest`](#shaperunrequest) | Type | Parameters describing one homogeneous shaping run. |
| [`ShapedGlyph`](#shapedglyph) | Type | Positioned shaped glyph scaled to logical pixels for layout and rendering. |
| [`ShapedGlyphUnits`](#shapedglyphunits) | Type | Positioned shaped glyph in unscaled integer font design units (used by shaping and oracles). |
| [`TextShaper`](#textshaper) | Effect | Pluggable shaping provider decoupling Slate's layout core from font and OpenType internals. |
| [`bidi`](#bidi) | Constant |  |
| [`gpos`](#gpos) | Constant |  |
| [`gsub`](#gsub) | Constant |  |
| [`linebreak`](#linebreak) | Constant |  |
| [`otLanguageFromBcp47`](#otlanguagefrombcp47) | Function | Map common BCP-47 language tags (such as `"ja"`, `"zh-Hans"`, `"zh-Hant"`, `"zh-HK"`, `"ko"`, `"ar"`, `"he"`, `"hi"`, `"th"`, `"vi"`) to OpenType 4-byte language system tags (`locl` & Han routing). |
| [`otTag`](#ottag-1) | Function | Construct an OpenType tag from a 4-byte string literal or byte slice. |
| [`ot_tables`](#ot_tables) | Constant |  |
| [`script`](#script-1) | Constant |  |
| [`shapeFaceScaled`](#shapefacescaled) | Function | Shape `text` against `face` scaled to logical pixels (`req.font_size`). |
| [`shapeFaceUnits`](#shapefaceunits) | Function | Shape `text` against `face` in integer font design units (HarfBuzz-compatible output). |
| [`shapeRunInto`](#shaperuninto) | Function | Shape `text` via `TextShaper` and append all resulting glyphs into `out`, growing with caller's `Alloc Ra`. |
| [`shape_arabic`](#shape_arabic) | Constant |  |
| [`shape_buffer`](#shape_buffer) | Constant |  |
| [`shape_indic`](#shape_indic) | Constant |  |
| [`shape_normalize`](#shape_normalize) | Constant |  |
| [`shape_use`](#shape_use) | Constant |  |
| [`shaper`](#shaper) | Constant |  |
| [`types`](#types) | Constant |  |
| [`ucd`](#ucd) | Constant |  |

## Effects

### `TextShaper`

```tess
TextShaper = effect
```

Pluggable shaping provider decoupling Slate's layout core from font and OpenType internals.

**Operations**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `fontMetrics` | `fun FontId, F32 -> FontMetrics` | Query scaled typographic vertical metrics for `(font_id, font_size)`. |
| `resolveFontRun` | `fun FontId, Script, OtTag, $R: Region, str R -> FontRunSpan with [/mem/Read R]` | Resolve the maximal cluster-atomic prefix of `text` that should be shaped with a single concrete `FontId` (walking primary, language, script, per-font, and global fallback chains). |
| `shapeRun` | `fun ShapeRunRequest, $R: Region, str R, U32, $R1: Region, ptr R1 slice ShapedGlyph -> U32 with [/ctrl/Err, /mem/Read R, /mem/Read R1, /mem/Write R1]` | Shape `text` (whose byte offsets begin at `cluster_base`) into caller-owned `out` slice, returning the total glyph count produced (caller grows `out` and retries if return > `out.len`). |

## Types

### `BidiClass`

```tess
BidiClass = BidiClass
```

UAX #9 Unicode Bidirectional Character Type (`Bidi_Class`).

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.l` | `0` | Left-to-Right (`L`). |
| `.r` | `1` | Right-to-Left (`R`). |
| `.al` | `2` | Arabic Letter (`AL`). |
| `.en` | `3` | European Number (`EN`). |
| `.es` | `4` | European Separator (`ES`). |
| `.et` | `5` | European Terminator (`ET`). |
| `.an` | `6` | Arabic Number (`AN`). |
| `.cs` | `7` | Common Separator (`CS`). |
| `.nsm` | `8` | Nonspacing Mark (`NSM`). |
| `.bn` | `9` | Boundary Neutral (`BN`). |
| `.b` | `10` | Paragraph Separator (`B`). |
| `.s` | `11` | Segment Separator (`S`). |
| `.ws` | `12` | White Space (`WS`). |
| `.on` | `13` | Other Neutral (`ON`). |
| `.lre` | `14` | Left-to-Right Embedding (`LRE`). |
| `.lro` | `15` | Left-to-Right Override (`LRO`). |
| `.rle` | `16` | Right-to-Left Embedding (`RLE`). |
| `.rlo` | `17` | Right-to-Left Override (`RLO`). |
| `.pdf` | `18` | Pop Directional Format (`PDF`). |
| `.lri` | `19` | Left-to-Right Isolate (`LRI`). |
| `.rli` | `20` | Right-to-Left Isolate (`RLI`). |
| `.fsi` | `21` | First Strong Isolate (`FSI`). |
| `.pdi` | `22` | Pop Directional Isolate (`PDI`). |

### `BreakKind`

```tess
BreakKind = BreakKind
```

Classification of a line-break opportunity at a logical UTF-8 byte boundary.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.none` | `0` | Breaking is prohibited at this boundary. |
| `.allowed` | `1` | Breaking is allowed at this boundary. |
| `.mandatory` | `2` | Breaking is mandatory at this boundary. |

### `Direction`

```tess
Direction = Direction
```

Bidirectional layout direction preference.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.ltr` | `0` | Left-to-right base direction. |
| `.rtl` | `1` | Right-to-left base direction. |
| `.auto` | `2` | Infer base direction from the first strong directional character (UAX #9 P2/P3). |

### `FontEntryMeta`

```tess
FontEntryMeta = FontEntryMeta
```

Per-font fallback classification metadata stored alongside registered faces.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.is_emoji` | `Bool` | `true` when this face is a color or emoji presentation font (auto-detected from `COLR`/`CBDT`). |
| `.language` | `OtTag` | Optional OpenType language affinity (for example `JAN `, `ZHS `, `ZHT `, `ZHH `, `KOR `). |

### `FontId`

```tess
FontId = newtype U32
```

Opaque identifier referencing a registered font face.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `default` | `FontId` | Default built-in fallback font identifier (`0`). |
| `raw` | `fun self: FontId -> U32` | Return the underlying 32-bit font identifier. |

### `FontMetrics`

```tess
FontMetrics = FontMetrics
```

Typographic vertical metrics scaled to logical pixels for a `(FontId, font_size)` pair.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.units_per_em` | `U16` | Design units per em (`upem`). |
| `.ascent` | `F32` | Distance above the baseline in logical pixels (positive upward). |
| `.descent` | `F32` | Distance below the baseline in logical pixels (negative downward). |
| `.line_gap` | `F32` | Recommended extra spacing between consecutive lines in logical pixels. |
| `.x_height` | `F32` | Height of lowercase `x` in logical pixels (or estimated fallback). |
| `.cap_height` | `F32` | Height of uppercase letters in logical pixels (or estimated fallback). |
| `.underline_pos` | `F32` | Recommended underline offset relative to the baseline in logical pixels. |
| `.underline_thickness` | `F32` | Recommended underline stroke thickness in logical pixels. |

### `FontRegistry`

```tess
FontRegistry : fun R: Region, Rsrc: Region -> Type
```

Registry mapping `FontId` handles to loaded font faces, fallback chains, and `effect TextShaper`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.slots` | `ArrayList R struct { .kind: enum { .ttf, .ttf_const, .baked } = .baked, .slot: U32 = 0 }` | Compact 8-byte slot index per registered `FontId` avoiding large union copies on lookup. |
| `.ttf_faces` | `ArrayList R (FontFace Rsrc)` | Runtime-borrowed TrueType/OpenType faces referenced by `.ttf` slots. |
| `.ttf_const_faces` | `ArrayList R (FontFace 'Constant)` | Zero-copy `'Constant` TrueType/OpenType faces referenced by `.ttf_const` slots. |
| `.baked_fonts` | `ArrayList R (BakedFont Rsrc)` | Baked bitmap/SDF fonts referenced by `.baked` slots. |
| `.shape_cache` | `opt ptr R (ShapeCache R)` | Heap-owned shaped-run and OpenType lookup-plan cache (allocated on first registration so `run` stays read-only on `Self`). |
| `.metas` | `ArrayList R FontEntryMeta` | Per-font fallback classification metadata parallel to `slots`. |
| `.per_font_fallbacks` | `ArrayList R struct { .primary: FontId = /op/convert FontId 0, .fallback: FontId = /op/convert FontId 0 }` | Explicit per-primary fallback links tried before global fallbacks. |
| `.script_fallbacks` | `ArrayList R struct { .script: Script = /op/convert Script 0, .fallback: FontId = /op/convert FontId 0 }` | Script-specific fallback links (for example `.arabic`, `.devanagari`, `.han`). |
| `.lang_fallbacks` | `ArrayList R struct { .language: OtTag = /op/convert OtTag 0, .fallback: FontId = /op/convert FontId 0 }` | Language-specific fallback links (used for Han Unification `JAN `/`ZHS `/`ZHT `/`ZHH `/`KOR `). |
| `.global_fallbacks` | `ArrayList R FontId` | Global fallback fonts tried in registration order after script and per-font lists. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `FontRegistry R Rsrc` | Empty font registry. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (FontRegistry R Rsrc) -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Release registry table memory (does not free borrowed font bytes in `Rsrc`). |
| `fontCount` | `fun $Rs: Region, self: ptr Rs (FontRegistry R Rsrc) -> USize with [/mem/Read Rs]` | Return the number of registered font faces. |
| `registerTtf` | `fun $Rs: Region, self: ptr Rs (FontRegistry R Rsrc), face: FontFace Rsrc -> FontId with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Register a parsed TrueType/OpenType `FontFace` and return its assigned `FontId`. |
| `registerStaticTtf` | `fun $Rs: Region, self: ptr Rs (FontRegistry R Rsrc), face: FontFace 'Constant -> FontId with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Register a zero-copy `'Constant` TrueType/OpenType `FontFace` and return its assigned `FontId`. |
| `registerBaked` | `fun $Rs: Region, self: ptr Rs (FontRegistry R Rsrc), bf: BakedFont Rsrc -> FontId with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Register a `BakedFont` and return its assigned `FontId`. |
| `setFontMeta` | `fun $Rs: Region, self: ptr Rs (FontRegistry R Rsrc), font_id: FontId, meta: FontEntryMeta -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R]` | Update fallback classification metadata (`is_emoji`, `language`) for `font_id`. |
| `addFallback` | `fun $Rs: Region, self: ptr Rs (FontRegistry R Rsrc), primary: FontId, fallback: FontId -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Append a per-font fallback `fallback` tried when `primary` lacks coverage for a cluster. |
| `addScriptFallback` | `fun $Rs: Region, self: ptr Rs (FontRegistry R Rsrc), script: Script, fallback: FontId -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Register `fallback` for Unicode `script` (for example `Script.arabic` or `Script.han`). |
| `addLanguageFallback` | `fun $Rs: Region, self: ptr Rs (FontRegistry R Rsrc), language: OtTag, fallback: FontId -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Register `fallback` for OpenType language tag `language` (for example `JAN `, `ZHS `, `ZHT `, `ZHH `, `KOR `). |
| `addGlobalFallback` | `fun $Rs: Region, self: ptr Rs (FontRegistry R Rsrc), fallback: FontId -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Append `fallback` to the global fallback chain tried across all primary fonts. |
| `resolveFontRun` | `fun $Rs: Region, self: ptr Rs (FontRegistry R Rsrc), primary_font: FontId, script: Script, language: OtTag, $Rt: Region, text: str Rt -> FontRunSpan with [/mem/Read R, /mem/Read Rs, /mem/Read Rsrc, /mem/Read Rt]` | Resolve the maximal cluster-atomic prefix of `text` handled by one concrete `FontId`. |
| `metrics` | `fun $Rs: Region, self: ptr Rs (FontRegistry R Rsrc), font_id: FontId, font_size: F32 -> FontMetrics with [/mem/Read R, /mem/Read Rs]` | Query scaled `FontMetrics` for `(font_id, font_size)`. |
| `isBaked` | `fun $Rs: Region, self: ptr Rs (FontRegistry R Rsrc), font_id: FontId -> Bool with [/mem/Read R, /mem/Read Rs]` | Return `true` when `font_id` refers to a baked bitmap or SDF font atlas. |
| `isSdfFont` | `fun $Rs: Region, self: ptr Rs (FontRegistry R Rsrc), font_id: FontId -> Bool with [/mem/Read R, /mem/Read Rs]` | Return `true` when `font_id` refers to a baked SDF font atlas. |
| `isColorFont` | `fun $Rs: Region, self: ptr Rs (FontRegistry R Rsrc), font_id: FontId -> Bool with [/mem/Read R, /mem/Read Rs]` | Return `true` when `font_id` contains `COLR`/`CPAL` or `CBLC`/`CBDT` color glyph tables. |
| `ensureGlyphInAtlasesSubpixel` | `fun $Rs: Region, self: ptr Rs (FontRegistry R Rsrc), $Ra1: Region, r8_atlas: ptr Ra1 (GlyphAtlas R), $Ra2: Region, rgba_atlas: ptr Ra2 (GlyphAtlas R), font_id: FontId, glyph_id: U32, font_size: F32, scale_factor: F32, subpixel_bin: U8, fg_color: array 4 F32 -> opt ResolvedAtlasGlyph with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Read Rsrc, /mem/Write R, /mem/Read Ra1, /mem/Read Ra2, /mem/Write Ra2, Alloc R, /mem/Write Ra1]` | Look up or lazily rasterize `(font_id, glyph_id)` into either `r8_atlas` (monochrome/SDF) or `rgba_atlas` (`COLR` v0/v1 and `CBDT`/`CBLC` premultiplied `RGBA8` color glyphs). |
| `ensureGlyphInAtlasSubpixel` | `fun $Rs: Region, self: ptr Rs (FontRegistry R Rsrc), $Ra: Region, atlas: ptr Ra (GlyphAtlas R), font_id: FontId, glyph_id: U32, font_size: F32, scale_factor: F32, subpixel_bin: U8 -> opt ResolvedAtlasGlyph with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Read Rsrc, /mem/Write R, /mem/Read Ra, Alloc R, /mem/Write Ra]` | Look up or lazily rasterize/insert `(font_id, glyph_id)` into `atlas` with quarter-pixel horizontal `subpixel_bin` (`0..=3`), returning UVs and logical-pixel scale. |
| `ensureGlyphInAtlas` | `fun $Rs: Region, self: ptr Rs (FontRegistry R Rsrc), $Ra: Region, atlas: ptr Ra (GlyphAtlas R), font_id: FontId, glyph_id: U32, font_size: F32, scale_factor: F32 -> opt ResolvedAtlasGlyph with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Read Rsrc, /mem/Write R, /mem/Read Ra, Alloc R, /mem/Write Ra]` | Look up or lazily rasterize/insert `(font_id, glyph_id)` into `atlas`, returning UVs and scale. |
| `run` | `fun $Rs: Region, self: ptr Rs (FontRegistry R Rsrc), $O: Type, $Rest: Row, body: (fun -> O with [TextShaper, ...Rest]) -> O with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Read Rsrc, /mem/Write R, Alloc R, ...Rest]` | Discharge `effect TextShaper` against this `FontRegistry`. |

### `FontRunSpan`

```tess
FontRunSpan = FontRunSpan
```

Resolved homogeneous font-fallback run span covering a prefix of a script/BiDi run.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.font_id` | `FontId` | Resolved `FontId` selected to shape this prefix. |
| `.byte_len` | `U32` | Non-zero UTF-8 byte length covered by `font_id` (bounded by input `text.len`). |

### `GlyphFlags`

```tess
GlyphFlags = newtype U8
```

Bitflags carried by each shaped glyph matching HarfBuzz glyph flags.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `none` | `GlyphFlags` | Empty glyph flags. |
| `unsafe_to_break` | `U8` | Breaking a line at this glyph's cluster requires re-shaping boundary slices. |
| `unsafe_to_concat` | `U8` | Concatenating slices across this glyph's cluster may change shaping. |
| `isUnsafeToBreak` | `fun self: GlyphFlags -> Bool` | Return `true` when `unsafe_to_break` is set. |
| `withFlag` | `fun self: GlyphFlags, flag: U8 -> GlyphFlags` | Return a new `GlyphFlags` value with `flag` set. |
| `raw` | `fun self: GlyphFlags -> U8` | Return the raw flag bits. |

### `LineBreakClass`

```tess
LineBreakClass = LineBreakClass
```

UAX #14 Unicode Line_Break property values (Unicode 18.0.0).

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.xx` | `0` | Unknown (`XX`). |
| `.ai` | `1` | Ambiguous (`AI`). |
| `.ak` | `2` | Aksara (`AK`). |
| `.al` | `3` | Alphabetic (`AL`). |
| `.ap` | `4` | Aksara Pre-Base (`AP`). |
| `.as` | `5` | Aksara Start (`AS`). |
| `.b2` | `6` | Break Opportunity Before and After (`B2`). |
| `.ba` | `7` | Break After (`BA`). |
| `.bb` | `8` | Break Before (`BB`). |
| `.bk` | `9` | Mandatory Break (`BK`). |
| `.cb` | `10` | Contingent Break Opportunity (`CB`). |
| `.cj` | `11` | Conditional Japanese Starter (`CJ`). |
| `.cl` | `12` | Close Punctuation (`CL`). |
| `.cm` | `13` | Combining Mark (`CM`). |
| `.cp` | `14` | Close Parenthesis (`CP`). |
| `.cr` | `15` | Carriage Return (`CR`). |
| `.eb` | `16` | Emoji Base (`EB`). |
| `.em` | `17` | Emoji Modifier (`EM`). |
| `.ex` | `18` | Exclamation / Interrogation (`EX`). |
| `.gl` | `19` | Non-breaking Glue (`GL`). |
| `.h2` | `20` | Hangul LV Syllable (`H2`). |
| `.h3` | `21` | Hangul LVT Syllable (`H3`). |
| `.hh` | `22` | Unambiguous Hyphen (`HH`). |
| `.hl` | `23` | Hebrew Letter (`HL`). |
| `.hy` | `24` | Hyphen (`HY`). |
| `.id` | `25` | Ideographic (`ID`). |
| `.in_` | `26` | Inseparable (`IN`). |
| `.is_` | `27` | Infix Numeric Separator (`IS`). |
| `.jl` | `28` | Hangul L Jamo (`JL`). |
| `.jt` | `29` | Hangul T Jamo (`JT`). |
| `.jv` | `30` | Hangul V Jamo (`JV`). |
| `.lf` | `31` | Line Feed (`LF`). |
| `.nl` | `32` | Next Line (`NL`). |
| `.ns` | `33` | Nonstarter (`NS`). |
| `.nu` | `34` | Numeric (`NU`). |
| `.op` | `35` | Open Punctuation (`OP`). |
| `.po` | `36` | Postfix Numeric (`PO`). |
| `.pr` | `37` | Prefix Numeric (`PR`). |
| `.qu` | `38` | Quotation (`QU`). |
| `.ri` | `39` | Regional Indicator (`RI`). |
| `.sa` | `40` | Complex Context Dependent (`SA`). |
| `.sg` | `41` | Surrogate (`SG`). |
| `.sp` | `42` | Space (`SP`). |
| `.sy` | `43` | Break Symbols (`SY`). |
| `.vf` | `44` | Virama Final (`VF`). |
| `.vi` | `45` | Virama (`VI`). |
| `.wj` | `46` | Word Joiner (`WJ`). |
| `.zw` | `47` | Zero Width Space (`ZW`). |
| `.zwj` | `48` | Zero Width Joiner (`ZWJ`). |

### `OtTag`

```tess
OtTag = newtype U32
```

Big-endian 4-byte OpenType table, script, language, or feature tag.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `none` | `OtTag` | Zero sentinel tag. |
| `fromBytes` | `fun b0: U8, b1: U8, b2: U8, b3: U8 -> OtTag` | Pack four ASCII bytes into a big-endian 32-bit OpenType tag. |
| `fromSlice` | `fun $R: Region, s: str R -> OtTag with [/mem/Read R]` | Parse a 4-byte ASCII slice into an OpenType tag (padding shorter slices with spaces). |
| `raw` | `fun self: OtTag -> U32` | Return the raw 32-bit big-endian tag integer. |

### `ResolvedAtlasGlyph`

```tess
ResolvedAtlasGlyph = ResolvedAtlasGlyph
```

Atlas placement, UV coordinates, and logical-pixel scaling for one resolved glyph quad.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.entry` | `struct { .rect: struct { .x: U32 = 0, .y: U32 = 0, .w: U32 = 0, .h: U32 = 0 } = struct { .x: U32 = 0, .y: U32 = 0, .w: U32 = 0, .h: U32 = 0 } { .x: 0, .y: 0, .w: 0, .h: 0 }, .bearing_x: I32 = 0, .bearing_y: I32 = 0, .is_sdf: Bool = false, .is_color: Bool = false }` | Packed entry inside `GlyphAtlas` (`rect.w == 0` for whitespace/empty glyphs). |
| `.uv` | `vec 4 F32` | Normalized `[u0, v0, u1, v1]` UV coordinates inside `GlyphAtlas`. |
| `.px_scale` | `F32` | Logical pixels per atlas texel (`1.0 / scale_factor` for TTF, `font_size / base_size` for baked). |

### `ResolvedDirection`

```tess
ResolvedDirection = ResolvedDirection
```

Resolved concrete horizontal direction after UAX #9 paragraph resolution.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.ltr` | `0` | Left-to-right reading order. |
| `.rtl` | `1` | Right-to-left reading order. |

### `Script`

```tess
Script = newtype U8
```

Compact Unicode script identifier (`0..=255`) covering all Unicode 18.0.0 scripts.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `unknown` | `Script` | Unknown script (`Zzzz`). |
| `common` | `Script` | Common script (`Zyyy`). |
| `inherited` | `Script` | Inherited script (`Zinh`). |
| `latin` | `Script` | Latin script (`Latn`). |
| `greek` | `Script` | Greek script (`Grek`). |
| `cyrillic` | `Script` | Cyrillic script (`Cyrl`). |
| `arabic` | `Script` | Arabic script (`Arab`). |
| `hebrew` | `Script` | Hebrew script (`Hebr`). |
| `syriac` | `Script` | Syriac script (`Syrc`). |
| `nko` | `Script` | N'Ko script (`Nkoo`). |
| `mongolian` | `Script` | Mongolian script (`Mong`). |
| `devanagari` | `Script` | Devanagari script (`Deva`). |
| `bengali` | `Script` | Bengali script (`Beng`). |
| `gujarati` | `Script` | Gujarati script (`Gujr`). |
| `gurmukhi` | `Script` | Gurmukhi script (`Guru`). |
| `kannada` | `Script` | Kannada script (`Knda`). |
| `malayalam` | `Script` | Malayalam script (`Mlym`). |
| `oriya` | `Script` | Oriya script (`Orya`). |
| `tamil` | `Script` | Tamil script (`Taml`). |
| `telugu` | `Script` | Telugu script (`Telu`). |
| `sinhala` | `Script` | Sinhala script (`Sinh`). |
| `thai` | `Script` | Thai script (`Thai`). |
| `lao` | `Script` | Lao script (`Laoo`). |
| `khmer` | `Script` | Khmer script (`Khmr`). |
| `myanmar` | `Script` | Myanmar script (`Mymr`). |
| `tibetan` | `Script` | Tibetan script (`Tibt`). |
| `hangul` | `Script` | Hangul script (`Hang`). |
| `han` | `Script` | Han script (`Hani`). |
| `hiragana` | `Script` | Hiragana script (`Hira`). |
| `katakana` | `Script` | Katakana script (`Kana`). |
| `bopomofo` | `Script` | Bopomofo script (`Bopo`). |
| `javanese` | `Script` | Javanese script (`Java`). |
| `balinese` | `Script` | Balinese script (`Bali`). |
| `sundanese` | `Script` | Sundanese script (`Sund`). |
| `buginese` | `Script` | Buginese script (`Bugi`). |
| `cham` | `Script` | Cham script (`Cham`). |
| `batak` | `Script` | Batak script (`Batk`). |
| `tai_tham` | `Script` | Tai Tham script (`Lana`). |
| `new_tai_lue` | `Script` | New Tai Lue script (`Talu`). |
| `tai_le` | `Script` | Tai Le script (`Tale`). |
| `tai_viet` | `Script` | Tai Viet script (`Tavt`). |
| `brahmi` | `Script` | Brahmi script (`Brah`). |
| `armenian` | `Script` | Armenian script (`Armn`). |
| `georgian` | `Script` | Georgian script (`Geor`). |
| `ethiopic` | `Script` | Ethiopic script (`Ethi`). |
| `cherokee` | `Script` | Cherokee script (`Cher`). |
| `thaana` | `Script` | Thaana script (`Thaa`). |
| `adlam` | `Script` | Adlam script (`Adlm`). |
| `raw` | `fun self: Script -> U8` | Return the underlying 8-bit script identifier. |

### `ShapeRunRequest`

```tess
ShapeRunRequest = ShapeRunRequest
```

Parameters describing one homogeneous shaping run.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.font_id` | `FontId` | Registered font identifier to shape with. |
| `.font_size` | `F32` | Target font size in logical pixels. |
| `.letter_spacing` | `F32` | Additional tracking between clusters in logical pixels. |
| `.script` | `Script` | Resolved Unicode script of this run. |
| `.language` | `OtTag` | Optional OpenType language system tag (`OtTag.none` selects default language system). |
| `.direction` | `ResolvedDirection` | Resolved horizontal reading direction of this run. |
| `.start_of_line` | `Bool` | True when this run begins at the start of a line or paragraph. |
| `.end_of_line` | `Bool` | True when this run ends at the end of a line or paragraph. |

### `ShapedGlyph`

```tess
ShapedGlyph = ShapedGlyph
```

Positioned shaped glyph scaled to logical pixels for layout and rendering.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.glyph_id` | `U32` | Font glyph index (`gid`). |
| `.cluster` | `U32` | Logical UTF-8 byte offset of the source cluster. |
| `.x_advance` | `F32` | Horizontal pen advance in logical pixels. |
| `.y_advance` | `F32` | Vertical pen advance in logical pixels. |
| `.x_offset` | `F32` | Horizontal drawing offset from the current pen position in logical pixels. |
| `.y_offset` | `F32` | Vertical drawing offset from the current pen position in logical pixels (positive upward). |
| `.flags` | `GlyphFlags` | Shaping safety flags (`unsafe_to_break`, `unsafe_to_concat`). |

### `ShapedGlyphUnits`

```tess
ShapedGlyphUnits = ShapedGlyphUnits
```

Positioned shaped glyph in unscaled integer font design units (used by shaping and oracles).

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.glyph_id` | `U32` | Font glyph index (`gid`). |
| `.cluster` | `U32` | Logical UTF-8 byte offset of the source cluster. |
| `.x_advance` | `I32` | Horizontal pen advance in font design units. |
| `.y_advance` | `I32` | Vertical pen advance in font design units. |
| `.x_offset` | `I32` | Horizontal drawing offset from the current pen position in font design units. |
| `.y_offset` | `I32` | Vertical drawing offset from the current pen position in font design units (positive upward). |
| `.flags` | `GlyphFlags` | Shaping safety flags (`unsafe_to_break`, `unsafe_to_concat`). |

## Constants

### `bidi`

```tess
bidi : Module
```

### `gpos`

```tess
gpos : Module
```

### `gsub`

```tess
gsub : Module
```

### `linebreak`

```tess
linebreak : Module
```

### `ot_tables`

```tess
ot_tables : Module
```

### `script`

```tess
script : Module
```

### `shape_arabic`

```tess
shape_arabic : Module
```

### `shape_buffer`

```tess
shape_buffer : Module
```

### `shape_indic`

```tess
shape_indic : Module
```

### `shape_normalize`

```tess
shape_normalize : Module
```

### `shape_use`

```tess
shape_use : Module
```

### `shaper`

```tess
shaper : Module
```

### `types`

```tess
types : Module
```

### `ucd`

```tess
ucd : Module
```

## Functions

### `otLanguageFromBcp47`

```tess
otLanguageFromBcp47 : fun $R: Region, bcp47: str R -> OtTag with [/mem/Read R]
```

Map common BCP-47 language tags (such as `"ja"`, `"zh-Hans"`, `"zh-Hant"`, `"zh-HK"`, `"ko"`,
`"ar"`, `"he"`, `"hi"`, `"th"`, `"vi"`) to OpenType 4-byte language system tags (`locl` & Han routing).

### `otTag`

```tess
otTag : fun $R: Region, s: str R -> OtTag with [/mem/Read R]
```

Construct an OpenType tag from a 4-byte string literal or byte slice.

### `shapeFaceScaled`

```tess
shapeFaceScaled : fun
    R: Region
    $Rf: Region
    $Rsrc: Region
    face: ptr Rf (FontFace Rsrc)
    req: ShapeRunRequest
    $Rt: Region
    text: str Rt
    cluster_base: U32
    $Ro: Region
    $Ra: Region
    out: ptr Ro (ArrayList Ra ShapedGlyph)
-> ()
    with [
        /ctrl/Err
        /mem/Read R
        /mem/Read Rf
        /mem/Write R
        /mem/Read Rsrc
        Alloc R
        /mem/Read Rt
        /mem/Read Ro
        /mem/Read Ra
        /mem/Write Ra
        /mem/Write Ro
        Alloc Ra
    ]
```

Shape `text` against `face` scaled to logical pixels (`req.font_size`).

### `shapeFaceUnits`

```tess
shapeFaceUnits : fun
    R: Region
    $Rf: Region
    $Rsrc: Region
    face: ptr Rf (FontFace Rsrc)
    req: ShapeRunRequest
    $Rt: Region
    text: str Rt
    cluster_base: U32
    $Ro: Region
    $Ra: Region
    out: ptr Ro (ArrayList Ra ShapedGlyphUnits)
-> ()
    with [
        /ctrl/Err
        /mem/Read R
        /mem/Read Rf
        /mem/Write R
        /mem/Read Rsrc
        Alloc R
        /mem/Read Rt
        /mem/Read Ro
        /mem/Read Ra
        /mem/Write Ra
        /mem/Write Ro
        Alloc Ra
    ]
```

Shape `text` against `face` in integer font design units (HarfBuzz-compatible output).

### `shapeRunInto`

```tess
shapeRunInto : fun
    req: ShapeRunRequest
    $Rt: Region
    text: str Rt
    cluster_base: U32
    $Ro: Region
    $Ra: Region
    out: ptr Ro (ArrayList Ra ShapedGlyph)
-> ()
    with [
        /ctrl/Err
        /mem/Read Rt
        /mem/Read Ro
        /mem/Write Ro
        TextShaper
        /mem/Read Ra
        /mem/Write Ra
        Alloc Ra
    ]
```

Shape `text` via `TextShaper` and append all resulting glyphs into `out`, growing with caller's `Alloc Ra`.


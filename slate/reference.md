# Slate Quick Reference

Concise module-by-module quick reference for **`slate`**, imported via `/slate/*` when `slate` is declared in `package.tess`.

For narrative guides see the **[Slate Developer Guide](guide.md)** and **[Slate Architectural Design Document](design.md)**. For complete generated signatures and field/method tables see the **[Slate API Reference](api/index.md)**. Try it live in the **[Interactive Web Demo](demo/)**.

---

## Package Structure

| Module | API Docs | Purpose |
|---|---|---|
| `/slate/core` | [core](api/core.md) | `UiContext R`, `effect Ui`, 6-pass layout solver, `StyleSheet`, `FocusManager`, `FrameInput`/`FrameOutput`, `RenderCommand` |
| `/slate/widgets` | [widgets](api/widgets.md) | Layered starter widget kit built strictly atop `/slate/core` |
| `/slate/text` | [text](api/text.md) | Unicode 18.0.0 UAX #9 BiDi, UAX #14 LineBreak, UAX #24 Script Itemization, OpenType `GDEF`/`GSUB`/`GPOS` shaper, `FontRegistry`, `effect TextShaper` |
| `/slate/font` | [font](api/font.md) | Zero-copy `.ttf`/`.otf` parser (`FontFace`), analytical scanline rasterizer, `GlyphAtlas`, `BakedFont`, 8×8 `DefaultFontStorage`, bundled IBM Plex family (`bundled`) |
| `/slate/testing` | [testing](api/testing.md) | Deterministic `MonospaceShaper` and multi-frame headless `TestHarness R` |

---

## `/slate/core` — Engine, Layout & Styling

### Identity, Geometry & Sizing

| Item | Summary |
|---|---|
| `ElementId` | 64-bit stable element ID (`none`, `fromRaw`, `raw`, `isValid`, `global`, `mixOrdinal`, `mixLabel`, `mixKey`, `fromSourceLoc`, `here`) |
| `Color` | `array 4 F32` RGBA (`rgba`, `rgb`, `hex`, `hexAlpha`, `withAlpha`, `color_transparent`) |
| `Rect` | Logical pixel rectangle (`make`, `zero`, `right`, `bottom`, `centerX`, `centerY`, `isEmpty`, `area`, `contains`, `intersect`, `expand`, `inset`, `snapToPixel`) |
| `EdgeInsets` | Logical/physical edge padding (`pad`, `padXY`, `padLogical`, `padLTRB`, `resolvePhysical`, `horizontal`, `vertical`) |
| `CornerRadii` / `EdgeWidths` | `radiiAll`, `radii_zero`, `borderAll`, `border_zero` |
| `AxisSize` / `Sizing` | `fit`, `fitMin`, `fitMax`, `fitRange`, `grow`, `growWeight`, `growRange`, `fixed`, `percent`, `sizing`, `grow2`, `growW`, `growH`, `fixed2` |
| `LayoutMode` | `.row`, `.row_ltr`, `.row_rtl`, `.col`, `.inline_flow` |
| `Justify` / `AlignItems` | `.start`, `.center`, `.end`, `.space_between`, `.space_around`, `.space_evenly` / `.start`, `.center`, `.end`, `.stretch`, `.baseline` |
| `FloatingDesc` | `AttachTarget` (`.parent`, `.root`, `.pointer`, `.element`), `AttachPoint` (logical & physical), `CollisionMode` (`.none`, `.clamp`, `.flip_x`, `.flip_y`, `.flip_and_clamp`), `PointerMode`, `FloatingClip`, `.modal`, `.backdrop_color` |

### `effect Ui` & Scoped Builders

| Helper | Description |
|---|---|
| `box`, `row`, `col`, `flow`, `inlineBox` | `defer`-safe container builders taking `BoxDesc` and child closure |
| `text`, `span`, `lineBreak`, `image`, `custom` | Leaf builders for standalone text, inline spans, line breaks, textures, and custom commands |
| `idScope`, `withDirection`, `withStyleSheet`, `overrideClass`, `withTextStyle` | `defer`-safe hierarchical context scopes |
| `queryInteraction`, `frameInput`, `setCursor`, `copyToClipboard`, `requestPaste`, `requestFocus`, `releaseFocus`, `focusedId`, `pointerMoved`, `consumeEscape`, `setScrollOffset` | Immediate-mode interaction, focus, escape dismissal, & host hint operations |
| `readState`, `writeState` | Persistent ID-keyed compile-time-verified POD widget state slots with automatic dead-ID GC |

### Built-In Style Classes & Themes

- **Themes:** `StyleSheetId.default` (dark), `StyleSheetId.light` (light); register custom sheets with `ui_ctx.registerStyleSheet` and hot-swap with `ui_ctx.replaceStyleSheet`.
- **Built-in classes (`0..33`):** `class_none`, `class_root`, `class_surface`, `class_card`, `class_panel`, `class_heading`, `class_caption`, `class_link`, `class_control`, `class_button`, `class_button_primary`, `class_button_danger`, `class_icon_button`, `class_input`, `class_checkbox`, `class_toggle`, `class_radio`, `class_slider`, `class_slider_track`, `class_slider_thumb`, `class_progress`, `class_progress_fill`, `class_badge`, `class_badge_accent`, `class_badge_ok`, `class_chip`, `class_tooltip`, `class_popover`, `class_dropdown_item`, `class_modal`, `class_tab`, `class_scrollbar`, `class_scrollbar_thumb`, `class_divider`; user/mod classes start at `class_user_base` (`64`).

---

## `/slate/widgets` — Starter Widget Kit

| Widget | Signature Highlights |
|---|---|
| `label` / `richText` / `link` | Single-style text, rich inline flow, clickable inline hyperlink |
| `button` / `iconButton` | Push button returning `Interaction` (`.clicked`, `.hovered`, `.active`, `.focused`) |
| `checkbox` / `toggle` / `radio` | Boolean and radio selection controls mutating caller state via `ptr` and returning `ChangeResult` (`.changed`, `.interaction`) |
| `slider` / `progressBar` | Continuous range drag + keyboard slider (`SliderDesc`, returning `ChangeResult`) and progress indicator |
| `chip` / `divider` | Selectable filter chip (for status badges use `sc/inlineBox { .class = sc/class_badge_ok }`) and horizontal/vertical separator |
| `scrollView` / `tabBar` | Hardware-scissored scroll container with interactive scrollbars and keyboard-navigable tab header strip (`ChangeResult`) |
| `textInput` | Full BiDi-aware editable text field with grapheme cursor navigation, word nav/delete, `read_only`/`password`, disjoint BiDi selection rects, horizontal scroll, and clipboard copy/cut/paste |
| `tooltip` / `popover` / `dropdown` / `modal` | Floating overlay widgets with viewport flip/clamp collision, topmost-only `Escape` dismissal, focus restoration, and modal focus trapping |

---

## `/slate/text` & `/slate/font` — Unicode, Shaping & Fonts

- **Unicode 18.0.0 Layout:** `bidi/resolveParagraph` (UAX #9 + L1/L2 visual runs), `linebreak/computeLineBreaks` (UAX #14), `script/itemizeScripts` (UAX #24 with `Script_Extensions`).
- **OpenType Shaper:** `shaper/shapeFaceUnits` & `FontRegistry R Rsrc` (`registerTtf`, `registerBaked`, `isBaked`, `metrics`, `shapeRun`, `ensureGlyphInAtlas`, `ensureGlyphInAtlasSubpixel`, `run` handler for `effect TextShaper`).
- **Fonts:** `ttf/FontFace R`, `cff/CffFont`, `raster/rasterizeGlyph`, `atlas/GlyphAtlas R` (Skyline packer + dirty-rect tracking + `clear`), `baked/BakedFont R`, `default_font/DefaultFontStorage R` (8×8 ASCII), `bundled` (`sans_regular_ttf`, `sans_bold_ttf`, `mono_regular_ttf`, `parseSansRegular`, `parseSansBold`, `parseMonoRegular`).

---

## Build & Verification Commands (`slate/`)

```sh
tess build ucd-gen           # Regenerate Unicode 18.0.0 binary trie tables
tess build test-native       # Run freestanding unit tests on native
tess build test-wasm         # Run freestanding unit tests on wasm32
tess build test-conformance  # Run official Unicode 18.0.0 BiDi & LineBreak conformance suites
tess build test-hb-oracle    # Run HarfBuzz differential shaping oracle across Noto/DejaVu fonts
tess build                   # Full verification gate (native, wasm32, conformance, hb-oracle, check, fmt)
```

# Slate Developer Guide

**`slate`** is Tess's standalone, freestanding (`base/`-only) immediate-mode UI framework ([`tess-lang/slate`](https://github.com/tess-lang/slate)). Inspired by Clay's deterministic multi-pass layout model and designed specifically around Tess's capability regions and algebraic effects, Slate delivers full Unicode 18.0.0 BiDi/LineBreak layout, pure-Tess OpenType shaping, analytical scanline font rasterization, single-class theming, and starter widgets with zero C/C++ dependencies.

See also the **[Slate Quick Reference](reference.md)**, the **[Slate API Reference](api/index.md)**, the **[Slate Architectural Design Document](design.md)**, and the **[Live Interactive Web Demo](demo/)**.

---

## 1. Architecture & Layering

Slate compiles identically across **native desktops** (`x86_64` / `aarch64`) and **WebAssembly** (`wasm32`) and separates layout/interaction cleanly from GPU rendering:

```text
GPU Backends (outside `slate/`):
  /mosaic/ui    Single-draw-call bindless Vulkan 1.3 (.spirv64 BDA) SDF renderer
  /grout/ui     Portable Layer 2 (.spirv32) SDF renderer over GroutGfx (WebGPU + WebGL2 + Vulkan)
──────────────────────────────────────────────────────────────────────────────────────────
Standalone `slate` Package (`base/`-only, zero C/C++):
  /slate/widgets  Layered starter widgets (label, button, checkbox, toggle, radio, slider,
                  progressBar, chip, scrollView, BiDi textInput, tooltip, popover, dropdown, modal, tabBar)
  /slate/core     UiContext R, effect Ui, 6-pass deterministic layout solver (LTR/RTL flex,
                  flex-wrap, BiDi inline_flow, floating layers), O(1) StyleSheet, FocusManager
  /slate/text     Unicode 18.0.0 UAX #9 BiDi, UAX #14 LineBreak, UAX #24 Script Itemization,
                  pure-Tess OpenType GDEF/GSUB/GPOS shaper, cluster-atomic font fallback & Han Unification
  /slate/font     Zero-copy .ttf/.otf/.ttc (glyf + CFF v1.0 + COLR v0/v1 + CBDT/CBLC + PNG) parser,
                  analytical scanline rasterizer, R8/RGBA8 Skyline GlyphAtlas, bundled Noto Sans/Mono family
  /slate/testing  Headless synthetic interaction driver and deterministic monospace TextShaper

Optional Companion Package (`slate-fonts/`):
  /slate_fonts    Vendored SIL OFL 1.1 Noto Global Pack (18 script/symbol fonts, 10-face Pan-CJK .ttc,
                  and NotoColorEmoji.ttf) with opt-in compile-time tiers and zero-copy registration
```

### Core Guarantees

1. **Zero Per-Frame Heap Churn:** After warmup, `UiContext R` reuses its flat per-frame node, inline-flow, hit-test, and `RenderCommand` arenas with zero per-frame allocations.
2. **Region Polymorphism & Determinism:** All runtime storage is parameterized by caller memory region `R` and uses deterministic `/math` floating-point operations so layouts match bit-for-bit across `x86_64`, `aarch64`, and `wasm32`.
3. **Full BiDi & Complex Scripts:** Logical LTR/RTL flex rows, separated UI layout direction vs. per-paragraph UAX #9 P2/P3 `Direction.auto` base direction (with `layout_dir` tie-breaking for neutral/numeric strings), mixed-direction `.inline_flow` paragraphs with inline-block widgets (`U+FFFC`), UAX #9 L1/L2 visual line reordering, and OpenType shaping across Latin, Greek, Cyrillic, Arabic, Syriac, Hebrew, Indic, USE, CJK, and emoji scripts.
4. **Bundled Out-of-the-Box Typography & Global Font Pack:** `/slate/font/bundled` embeds the SIL OFL 1.1 **Noto Sans / Noto Mono** core family (`NotoSans-Regular.ttf`, `NotoSans-Bold.ttf`, `NotoMono-Regular.ttf`) via `/comptime/embedFile`, while the companion **`slate-fonts`** package (`/slate_fonts`) provides opt-in global script, 10-face Pan-CJK (`.ttc`), and full-color emoji (`NotoColorEmoji.ttf`) packs registered zero-copy from `'Constant` memory. Binaries that do not import `/slate/font/bundled` pay zero binary size overhead and can still use the tiny 768-byte 8×8 bitmap fallback (`DefaultFontStorage`).

---

## 2. Getting Started

Add `slate` as a dependency in your project's `package.tess`:

```tess noplay
{
    .name = "my_ui_app"
    .version = "0.6.0"
    .src = "src"
    .entry = "src/main.tess"
    .deps = {
        .slate = "../slate"
    }
}
```

Import the subsystems you need:

```tess noplay
sc = /slate/core
sw = /slate/widgets
st = /slate/text
sf = /slate/font
```

### Minimal Immediate-Mode Frame

Every UI tree runs inside `ctx.runFrame @input. fun (). ...`, which discharges `effect /slate/core/Ui` against `UiContext R`:

```tess noplay
buildPanel = fun clicks: ptr $Rs U32 -> () with [sc/Ui, /mem/ReadWrite Rs].
    sc/col {
        .class = sc/class_card
        .sizing = sc/grow2 ()
        .style = { .padding = sc/pad 16.0, .gap = 10.0 }
    }. fun ().
        sw/label "Hello Slate" { .class = sc/class_heading }
        btn = sw/button "Click me" {
            .id = "btn_inc"
            .class = sc/class_button_primary
        }
        when btn.clicked.
            clicks.* <- clicks.* + 1
```

Each frame:
1. Populate `FrameInput` (viewport size, scale factor, pointer coordinates/buttons, wheel deltas, pressed/repeated keys, UTF-32 typed characters, clipboard paste bytes).
2. Run layout and interaction inside `renderer.runTextShaper` + `ui_ctx.runFrame @input`.
3. Apply `ui_ctx.frameOutput ()` back to the host window (cursor shape hint, clipboard copy text, paste request).
4. Submit `ui_ctx.commands ()` and `ui_ctx.shapedGlyphs ()` to `/grout/ui/GroutUiRenderer` or `/mosaic/ui/MosaicUiRenderer`.

---

## 3. Sizing, Layout & Rich Inline Flow

Slate's 6-pass solver supports Clay-style axis sizing along both axes independently:

- `sc/fit ()`, `sc/fitMin px`, `sc/fitMax px`, `sc/fitRange lo hi` — shrink-wrap to children.
- `sc/grow ()`, `sc/growWeight w`, `sc/growRange lo hi` — share remaining parent space.
- `sc/fixed px` — exact logical pixel extent.
- `sc/percent frac` — fraction (`0.0..=1.0`) of the parent's inner extent.
- Convenience pairs: `sc/sizing w h`, `sc/grow2 ()`, `sc/growW ()`, `sc/growH ()`, `sc/fixed2 w h`.

### Layout Modes

- `sc/row` (`.row`) — logical horizontal flex row (reverses automatically under `.rtl`).
- `sc/col` (`.col`) — vertical flex column.
- `sc/box` — general container supporting `.row_ltr`, `.row_rtl`, `.wrap = true` (flex-wrap), `justify`, `align_items`, `clip` (`scroll_x`/`scroll_y`), and `floating`.
- `sc/flow` (`.inline_flow`) — rich BiDi inline formatting context mixing styled `sc/span` text runs, `sc/inlineBox` (`U+FFFC` inline-block widgets such as badges or chips), and explicit `sc/lineBreak ()`:

```tess noplay
sc/flow { .sizing = sc/growW () }. fun ().
    sc/span "Portable " {}
    sc/inlineBox {
        .class = sc/class_badge_ok
        .style = { .padding = sc/padXY 6.0 2.0 }
    }. fun ().
        sc/text "SDF" {}
    sc/span " UI across Vulkan, WebGPU, and WebGL2." {}
```

---

## 4. Element Identity & Persistent State

Slate identifies elements deterministically across frames using 64-bit `ElementId`s:

- **Automatic hierarchical IDs:** Elements without an explicit `.id` hash `(parent_id, sibling_ordinal)`.
- **Keyed scopes in loops:** Wrap dynamic loop items in `sc/idScope (U64 i). fun (). ...` so inserting or reordering items never scrambles sibling widget state.
- **Explicit labels:** Pass `.id = "btn_save"` on interactive widgets (`ButtonDesc`, `CheckDesc`, `SliderDesc`, `TextInputDesc`, `ScrollViewDesc`, `DropdownDesc`).
- **Source-location UIDs:** Use `sc/ElementId.here ()` or `sc/ElementId.fromSourceLoc loc` (powered by `/comptime/SourceLoc` + `/hash/uidFromLoc`) to obtain a collision-free compile-time call-site ID without hand-naming strings.

Widgets store persistent state (such as scroll offsets, caret/selection ranges, or hover timers) in `UiContext`'s typed state store, which automatically garbage-collects dead IDs not touched on the previous frame.

---

## 5. Single-Class `StyleSheet` Theming

Every element selects at most **one** semantic `StyleClassId` (`sc/class_card`, `sc/class_button`, `sc/class_button_primary`, etc.) plus optional local `.style = { ... }` overrides:

- **O(1) Flattened Resolution:** `StyleSheet.compile ()` pre-flattens single-parent class inheritance and interactive state variants (`hovered`, `pressed`, `focused`, `disabled`, `selected`) into flat arrays so per-element lookup during layout is a single indexed read.
- **Built-in Themes:** `sc/StyleSheetId.default` (dark theme) and `sc/StyleSheetId.light` (light theme) are registered automatically on `UiContext.init ()`.
- **Scoped Overrides:** Use `sc/withStyleSheet`, `sc/overrideClass`, `sc/withTextStyle`, and `sc/withDirection` to restyle or flip reading direction for any subtree with `defer`-safe stack restoration.
- **Live Hot Reload:** Call `ui_ctx.replaceStyleSheet id new_sheet` to swap themes at runtime without rebuilding widget state.

---

## 6. Fonts, Fallback Chains & Color Emoji

Slate ships four typography tiers with zero C/C++ dependencies:

1. **Bundled Noto Sans / Noto Mono core family (`/slate/font/bundled`):**
   - `sans_regular_ttf` (`NotoSans-Regular.ttf`, ~501 KiB, SIL OFL 1.1 — Latin, Greek, Cyrillic)
   - `sans_bold_ttf` (`NotoSans-Bold.ttf`, ~504 KiB, SIL OFL 1.1)
   - `mono_regular_ttf` (`NotoMono-Regular.ttf`, ~106 KiB, SIL OFL 1.1)
   - Load zero-copy in GPU backends via `renderer.loadBundledSans ()`, `renderer.loadBundledBold ()`, or `renderer.loadBundledMono ()`, or parse directly from `'Constant` memory with `sf/bundled/parseSansRegular ()`.
2. **Optional Noto Global Font Pack (`slate-fonts/` -> `/slate_fonts`):**
   - Opt-in compile-time tiers: `/slate_fonts/scripts` (18 script & symbol fonts, ~3.1 MB), `/slate_fonts/cjk` (`NotoSansCJK-Regular.ttc` 10-face Pan-CJK collection, ~19 MB), `/slate_fonts/emoji` (`NotoColorEmoji.ttf`, ~11 MB), or `/slate_fonts/pack` (`registerFullPack @renderer.fonts`) registering all tiers zero-copy onto `FontRegistry`.
3. **Runtime `.ttf`/`.otf`/`.ttc` loading, Fallback Chains & Color Emoji (`/slate/font/*`, `/slate/text/shaper`):**
   - Parse any TrueType (`glyf`), OpenType CFF v1.0 (`CFF `), multi-face `.ttc` collection, or color emoji font (`COLR` v0/v1 + `CPAL` vector Paint DAGs and `CBDT`/`CBLC` embedded PNG strikes decoded via `/slate/font/png`) from memory (`loadTtfBytesFace`, `registerStaticTtf`) or disk (`loadTtfFileFace`).
   - Register tiered fallback chains (`addFallback`, `addScriptFallback`, `addLanguageFallback`, `addGlobalFallback`) so mixed-script text, Han Unification (`sc/withLanguage (sc/otLanguageFromBcp47 "ja")` vs `"zh-Hans"`), and `U+FE0F`/`U+FE0E` emoji/text presentation split automatically at cluster boundaries via `TextShaper.resolveFontRun`.
   - Monochrome outlines pack into an `R8_UNORM` `GlyphAtlas` (quarter-pixel subpixel analytical scanline rasterizer), while `COLR` and `CBDT` color glyphs pack into a parallel premultiplied `RGBA8_UNORM` `GlyphAtlas.initRgba` rendered with `kind_color_glyph` across `/grout/ui` (WebGPU + WebGL2) and `/mosaic/ui` (Vulkan 1.3).
4. **Zero-Asset 8×8 Bitmap Fallback (`/slate/font/default_font`):**
   - Always registered at `FontId.default` (768 bytes, 95 printable ASCII glyphs + `.notdef`) for minimal debug overlays and headless unit tests.

---

## 7. GPU Rendering: Mosaic Vulkan 1.3 & Grout WebGPU / WebGL2

Slate itself produces flat, backend-agnostic `RenderCommand`s (`.rect`, `.image`, `.glyph_run`, `.scissor_push`, `.scissor_pop`, `.custom`). Two first-party GPU backends consume them:

| Backend | Module | Shader Target | Graphics APIs | Notes |
|---|---|---|---|---|
| **Mosaic UI** | `/mosaic/ui` | `.spirv64` (BDA) | Vulkan 1.3 | Persistently mapped BDA ring buffer (`default_max_quads = 32768`), single instanced draw per scissor batch, sRGB-aware linear blending, GLFW 3.4 input bridge |
| **Grout UI** | `/grout/ui` | `.spirv32` (UBO) | WebGPU, WebGL2, Vulkan | 12 KiB `std140` `UiQuadBatchUniform` chunks (`128` quads/chunk, 256-byte strided), translates via `naga.wasm` to **both** WGSL and GLSL ES 300 from one single SPIR-V binary |

### Why Grout UI Supports Both WebGPU and WebGL2

WebGL2 (OpenGL ES 3.0) does not support shader storage buffers (SSBOs). By packing up to `128` `UiQuadInstance` records (`16 + 128 × 96 = 12,304` bytes) inside a `std140` uniform block (`UiQuadBatchUniform`, safely beneath WebGL2's mandatory 16 KiB `MAX_UNIFORM_BLOCK_SIZE`), `/grout/ui`'s single inline `.spirv32` shader compiles cleanly through `naga.wasm` to:

- **WGSL** on WebGPU (`WebGpuGfxHost`), and
- **GLSL ES 300** on WebGL2 (`WebGl2GfxHost`, using core WebGL2 `R8` textures, `WebGLSampler`, `bindBufferRange` UBO offsets, bottom-left Y-flipped hardware `gl.scissor`, premultiplied alpha blending, and `drawArraysInstanced`).

Browsers automatically select WebGPU when available and seamlessly fall back to WebGL2 everywhere else (pass `?backend=webgl2` on the **[Live Demo](demo/)** to test WebGL2 explicitly).

---

## 8. Headless Testing & Verification

Use `/slate/testing` (`TestHarness R`) to drive multi-frame layout, pointer, keyboard, clipboard, focus, and hit-test assertions deterministically without a GPU or window:

```sh
cd slate
# Run all freestanding unit tests on native & wasm32, Unicode 18.0.0 conformance,
# HarfBuzz differential oracle, typechecks, and formatting checks
tess build
```

# Slate: Portable Immediate-Mode UI Framework Design Document

> **Status:** Design Baseline (Roadmap Phase 3 / `v0.6.0`)
> **Package:** `slate/` (standalone `base/`-only Tess library)
> **Adapters:** `grout/` (`/grout/ui` — window/input + portable `/grout/gfx` WebGPU/native backend) and `mosaic/` (`/mosaic/ui` — Vulkan 1.3 bindless SDF UI renderer)
> **Purpose:** Establish a complete, renderer-agnostic, Clay-inspired UI framework with rich BiDi-aware inline flow, flex-wrap, floating overlays, pure-Tess OpenType complex script shaping & font rasterization, and starter widgets in today's Tess—serving as the concrete engineering baseline for **Phase 4** (staged comptime codegen, typed macros, declarative UI DSL syntax, and sandboxed Wasm compiler plugins).

---

## 1. Goals & Architectural Positioning

### 1.1 Why Build Slate Before Phase 4?

Phase 4 of the Tess roadmap targets staged comptime codegen, typed macros, and declarative UI/DSL syntax (`ROADMAP.md` §4.1–4.2). Designing syntax extensions in the abstract risks over-fitting to toy examples or missing real-world ergonomics bottlenecks (state keying, style cascades, conditional children, layout/interaction coupling, error diagnostics, and `tess fmt` readability).

Building **Slate** first in current Tess (`v0.4.0` baseline) gives us:

1. **A real, production-capable UI framework** usable immediately in `mosaic/` tools/HUDs, `grout/` WebGPU apps, and freestanding headless tests.
2. **Concrete before/after benchmarks** for Phase 4 syntax proposals—every proposed macro or UI block form can be evaluated directly against real Slate screens and widgets.
3. **Clean separation of layout semantics from syntax sugar**—the runtime core, layout solver, interaction state machine, and SDF GPU renderer remain rock-solid and independent of whatever surface DSL Phase 4 layers on top.

### 1.2 Layer Placement in the Tess Ecosystem

Following the precedent of `mica/` and `granite/`, **Slate** is a standalone freestanding Tess package depending **only on `base/`** (zero dependency on `grout/`, `mosaic/`, C toolchains, or platform windowing):

```text
┌─────────────────────────────────────────────────────────────────────────┐
│ Applications & Games (Mosaic apps, Grout native/web apps, CLI/tests)    │
├──────────────────────────────┬──────────────────────────────────────────┤
│ mosaic/ (`/mosaic/ui`)       │ grout/ (`/grout/ui`)                     │
│ Vulkan 1.3 bindless SDF UI   │ `/grout/window` InputState bridge,       │
│ renderer (inline .spirv64),  │ `/grout/gfx` portable SDF shader         │
│ EngineEvents input bridge    │ (inline .spirv32), WebGPU/canvas host    │
├──────────────────────────────┴──────────────────────────────────────────┤
│ slate/ (Standalone Freestanding UI Framework — `base/` only)            │
│  ├── /slate/core     Clay-style layout solver (logical LTR/RTL flex,  │
│  │                   wrap, BiDi inline flow, floating + collision/    │
│  │                   modal), ID-keyed state store, `effect Ui`,       │
│  │                   `effect TextShaper`, shaped RenderCommands       │
│  ├── /slate/text     Pure-Tess UAX #9 BiDi, UAX #14 line break,       │
│  │                   UAX #24 script itemizer, OpenType GSUB/GPOS/GDEF │
│  │                   (Latin, Arabic, Hebrew, Indic, USE) shaper       │
│  ├── /slate/font     Pure-Tess baked bitmap/SDF atlas + .ttf/.otf     │
│  │                   parser & scanline coverage rasterizer            │
│  ├── /slate/widgets  Layered starter widget kit + keyboard FocusManager│
│  └── /slate/testing  Headless test driver, Unicode conformance &      │
│                      HarfBuzz (`hb-shape`) dev differential oracle    │
├─────────────────────────────────────────────────────────────────────────┤
│ Layer 1: Tess Core & Freestanding `base/` (`/math`, `/unicode`, `/mem`) │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.3 Non-Goals (Baseline)

- **No C11 FFI export yet:** Unlike `mica/` and `granite/`, Slate is Tess-first for the baseline (`libslate` / `slate.h` can be added later if external C consumers need it).
- **No full DOM/CSS engine:** No arbitrary CSS selector cascade, CSS Grid, vertical CJK writing modes (`writing-mode: vertical-rl`), or full multi-line code editor in the initial baseline. Horizontal **LTR/RTL BiDi (UAX #9)**, **UAX #14 line breaking**, and **OpenType complex script shaping (Latin, Arabic, Hebrew, Indic, USE)** *are* first-class in the baseline because they are inseparable from inline flow, logical flex layout, hit-testing, and text editing.
- **No runtime HarfBuzz / C++ dependency:** Complex script shaping is implemented in 100% pure Tess (keeping native `--libc=none` and `wasm32` freestanding), with system HarfBuzz (`hb-shape`) used strictly as an offline **differential test oracle during development and CI**—following the exact methodology `mica/` uses with GNU `as`/`objdump` and `llvm-mc`.
- **No blocking on Wasmtime mod plumbing:** `effect Ui` operations are designed with flat, ABI-safe types so a future `effect [/attr/abi "slate.ui"]` Wasm32 mod boundary maps cleanly, without blocking the initial native + WebGPU baseline.

---

## 2. Execution Model, Memory & Determinism

### 2.1 Immediate-Mode Frame Lifecycle

Slate follows `clay.h`'s immediate-mode frame architecture, extended with a persistent ID-keyed state store:

```mermaid
flowchart LR
    Input["1. Feed FrameInput\n(pointer, scroll, keys,\nUTF-8 chars, dt, viewport)"] --> Begin["2. beginFrame()\nReset frame bump arenas,\nswap prev/curr hit tables"]
    Begin --> Build["3. User UI Tree\n`effect Ui` + `. fun ().`\n(box, flow, floating, widgets)"]
    Build --> Solve["4. endFrame() -> 6-Pass Solver\nFit X -> Grow X -> Wrap/Inline ->\nFit Y -> Grow Y -> Place/Float/Emit"]
    Solve --> Cmds["5. RenderCommand Slice\n(Rect, Image, GlyphRun,\nScissorPush/Pop, Custom)"]
    Cmds --> Backend["6. Renderer Backend\n(Mosaic Vulkan / Grout WebGPU /\nHeadless Test)"]
```

- **One-frame interaction lag (standard immediate-mode tradeoff):** When the user calls `ui/box` or `widgets/button` during step 3, hit-test / hover / click queries resolve against the **previous frame's** resolved z-sorted bounding boxes and pointer capture state. Bounding-box layout changes converge within a single frame (`<= 16 ms` at 60 Hz), matching `clay.h` and Dear ImGui.
- **Same-frame keyboard & focus dispatch:** Keyboard events and text-input characters route immediately to the currently focused `ElementId` (determined at the end of the previous frame and validated as still live).

### 2.2 Region-Polymorphic Zero-Churn Memory Model

`UiContext R` is parameterized by a single allocator region `R : Region` (e.g. `'C` or a caller-scoped region):

- **Per-frame arenas (`FrameArena R`):** Contiguous backing `ArrayList R` pools for `ElementNode`, `InlineItem`, `InlineFragment`, `LineBox`, `FlexLine`, `FloatingRoot`, `RenderCommand`, and transient UTF-8 text slices. Calling `beginFrame ()` resets lengths to `0` (`clear ()`) while retaining capacity—yielding **zero per-frame heap allocations after warmup**.
- **Persistent ID-keyed state store (`StateStore R`):**
  - Open-addressed hash table keyed by `ElementId` (`U64`) storing built-in per-element runtime state: previous-frame `Rect`, clip rect, `ScrollState` (offset, velocity, content size), and `last_seen_frame: U64`.
  - **Typed widget state slots:** A bump/slot-pooled byte store keyed by `(ElementId, type_hash: U64)` via `ui/stateSlot T id init_fn`, allowing widgets (e.g. `TextInputState`, `TooltipTimer`, `DropdownOpen`) to persist arbitrary fixed-size Tess structs across frames without forcing callers to declare boilerplate state fields.
  - **Automatic GC of dead IDs:** Entries whose `last_seen_frame + 1 < current_frame` (configurable grace window, default 2 frames to survive transient tab switches if desired, or immediate 1-frame eviction) are swept during `endFrame ()` and their slots recycled.

### 2.3 Cross-Platform Determinism

All geometry, line-breaking, scroll clamping, and SDF coordinates use `/math/*` deterministic IEEE-754 `F32` arithmetic (`floor`, `ceil`, `round`, `min`, `max`), ensuring identical layout bounding boxes and `RenderCommand` streams bit-for-bit across `x86_64`, `aarch64`, and `wasm32`.

Coordinates are expressed in **logical pixels** (`F32`); `FrameInput` carries `scale_factor: F32` (DPI ratio) so pixel snapping (`snapToPixel`) aligns borders and glyph baselines cleanly to physical device pixels without distorting logical layout math.

---

## 3. Element IDs & Style / Theme Cascade

### 3.1 Hierarchical Auto-Scoped IDs

Every element has a 64-bit `ElementId` (`newtype U64`) derived via FNV-1a mixing from an internal `id_stack`:

1. **Automatic structural ID (default):** If `.id` is omitted, Slate hashes `(parent_id, child_ordinal_in_parent)`. Static UI trees automatically get stable IDs across frames without manual string labels on every container.
2. **Explicit local ID (`.id = "save_btn"` or `.id_index = i`):** Mixes `(parent_id, hash(label), index)` so sibling identity survives conditional insertions/removals before it.
3. **Explicit global ID (`ElementId.global "tooltip_anchor"`):** Independent of parent stack—used when a floating element attaches to another element by ID (`AttachTarget.element anchor_id`).
4. **Loop scoping (`ui/idScope key. fun ().`):** Pushes a keyed scope onto `id_stack` for dynamic lists/collections so every item in a loop gets collision-free state slots, scroll offsets, and focus identity.

```tess noplay
while item in items.
    ui/idScope item.uid. fun ().
        when widgets/button item.name {}.
            selectItem item.uid
```

### 3.2 Single-Class Style System (`StyleSheet` & `StyleClassId`)

Rather than forcing every element to manually thread palette/padding values (verbose and brittle) or adopting CSS's complex multi-selector cascade (slow and unpredictable), Slate uses a **single-class style system** combining **class-hierarchy inheritance in `StyleSheet`**, **tree-inherited typography & direction**, **scoped subtree overrides**, and **local per-element overrides**:

#### 1. `StyleClassId` & Single-Inheritance `StyleSheet`

Every element carries **at most one `StyleClassId`** (`newtype U32`), defaulting to `class_none` for unstyled structural wrappers (`row`/`col`). Built-in semantic IDs (`class_root`, `class_surface`, `class_card`, `class_panel`, `class_control`, `class_button`, `class_button_primary`, `class_button_danger`, `class_input`, `class_badge`, `class_chip`, `class_tooltip`, `class_popover`, `class_modal`, `class_scrollbar`, etc.) coexist with open user/mod-defined classes registered via `sheet.defineClass "my_card" parent_id spec`.

Each class defines a `StyleClassSpec` containing:

- **Optional single parent (`parent: opt StyleClassId`):** Forms a simple inheritance tree inside the `StyleSheet` (e.g. `class_root -> class_control -> class_button -> class_button_primary`, or `class_root -> class_surface -> class_card`). Changing a base property like corner radius, control padding, or default font on `class_root` or `class_control` propagates automatically to every derived class across the whole theme.
- **Unified `StylePatch` (`base`):** Sparse optional fields covering **both** box visual/spacing properties (`padding`, `gap`, `cross_gap`, `bg`, `border_color`, `border_widths`, `corner_radius`, `shadow`, `focus_ring`) and typographic properties (`font_id`, `font_size`, `line_height`, `letter_spacing`, `text_color`, `underline`, `strikethrough`, OpenType feature overrides).
- **Interactive state variants:** Optional sparse `StylePatch` overlays for `hovered`, `focused`, `pressed`, `selected`, and `disabled`—also inherited down the class chain (so `class_button_primary` inherits `class_button`'s focus ring and disabled opacity while overriding only its base/hovered/pressed fills!).

When a `StyleSheet` is compiled/activated, Slate checks for cycles and **pre-flattens every single-inheritance chain into a dense `ResolvedClass` table** indexed by `StyleClassId`—making runtime class lookup **O(1)** with zero pointer chasing.

#### 2. Element-Tree Inheritance vs. Class-Owned Box Props

- **Inherited down the element tree:** `Direction` (`.ltr`, `.rtl`, `.auto`), OpenType `language`, and typographic defaults (`font_id`, `font_size`, `line_height`, `letter_spacing`, `text_color`, `underline`, `strikethrough`, features) flow down from each element's resolved style to its descendants. Putting `.class = class_button_primary` (with white `text_color`) on a button automatically colors all nested `ui/text` / `ui/span` children white without passing `.color` manually.
- **Owned by the element bearing the class (not leaked to unstyled children):** Box paint and spacing (`padding`, `gap`, `bg`, `border`, `corner_radius`, `shadow`) apply to the element carrying that `StyleClassId`, so wrapping children in an unstyled `ui/row {}` inside a `.class = class_card` never accidentally duplicates the card's background, border, or padding.

#### 3. Scoped Subtree Overrides & Element-Local Resolution Order

- **Scoped `StyleSheet` (`ui/withStyleSheet dark_sheet. fun ().`):** Swaps the active theme for a subtree (e.g. a dark inspector sidebar inside a light window, or a compact toolbar density sheet).
- **Scoped class patch (`ui/overrideClass class_button StylePatch{ .padding = ui/padXY 8 4 }. fun ().`):** Temporarily patches a single class (and optionally its descendants) within a subtree without copying or mutating the global `StyleSheet`.
- **Element-level class switching & local overrides:** Any element or built-in widget accepts `.class = ...` to switch classes freely (e.g. `widgets/button "Delete" { .class = class_button_danger }`) and `.style = StylePatch{ ... }` to override any field locally.

For any element during frame build, every style property resolves in strict, unambiguous **O(1) precedence order**:

```text
1. Pre-flattened StyleSheet class chain (`root -> ... -> element.class`)
2. Active scoped `overrideClass` patches for that class (if any)
3. Class state variant overlays in fixed order: `hovered < focused < pressed < selected < disabled`
4. Element-tree inherited fallback (for unset typographic fields & Direction/language)
5. Element-local `.style` / `BoxDesc` overrides (highest precedence)
```

> [!TIP]
> **Declarative hot-reloadable themes:** Because `StyleSheet` and `StyleClassSpec` are pure value structs, entire application themes can be authored as pure-Tess `*.data.tess` / `*.asset.tess` files and hot-reloaded live via `/grout/asset` with zero custom CSS parser.

---

## 4. Layout Model & Multi-Pass Solver

### 4.1 Sizing Primitives

Every axis (`width`, `height`) uses a tagged union `AxisSize`:

```tess noplay
public SizeBounds = struct {
    .min: F32 = 0.0
    .max: F32 = /math/f32_max
}

public AxisSize = union [/attr/tagged] {
    .fit: SizeBounds
    .grow: struct { .bounds: SizeBounds = SizeBounds{}, .weight: F32 = 1.0 }
    .fixed: F32
    .percent: struct { .fraction: F32, .bounds: SizeBounds = SizeBounds{} }
}
```

Convenient constructors mirror Clay's clarity: `ui/fit ()`, `ui/fitMin 80.0`, `ui/grow ()`, `ui/growWeight 2.0`, `ui/fixed 240.0`, `ui/percent 0.5`.

Optional `aspect_ratio: opt F32` (width / height) resolves the dependent axis during Pass 4 after width is finalized (essential for thumbnails, video frames, and square icon buttons).

### 4.2 Container Layout Modes & Logical Directionality

Slate models layout using **logical inline/block semantics** driven by the inherited `Direction` (`.ltr`, `.rtl`, or `.auto`), while also exposing explicit physical overrides where needed:

- **Logical insets & anchors:** `EdgeInsets` supports logical `{ .inline_start, .inline_end, .block_start, .block_end }` (resolving `inline_start` to left in LTR and right in RTL) alongside physical `padLTRB` helpers. Corner radii and borders similarly support logical start/end constructors.
- **Logical flex direction:** `.row` lays out children from `inline_start` to `inline_end` (left-to-right in LTR, right-to-left in RTL); `.row_ltr` and `.row_rtl` force physical order when direction-invariant layout is required (e.g. media scrubbers or numeric keypads).

Every container selects one of three layout modes via `LayoutMode`:

1. **Flex Box (`.row` / `.row_ltr` / `.row_rtl` / `.col`):**
   - Single-axis flex matching `clay.h` when `.wrap = false`: `padding` (`EdgeInsets`), `gap` (main-axis child gap), `justify` (`.start`, `.center`, `.end`, `.space_between`, `.space_around`, `.space_evenly`), and `align_items` (`.start`, `.center`, `.end`, `.stretch`, `.baseline`).
   - **Flex-Wrap (`.wrap = true`):** When row children exceed the container's inner width (or `.col` children exceed height), children partition into multiple `FlexLine`s separated by `cross_gap`, with `align_content` controlling cross-axis distribution of lines and per-line `grow`/`shrink` distribution along each line.
2. **Rich BiDi Inline Flow (`.inline_flow`):**
   - A full **UAX #9 + UAX #14 + OpenType-shaped** paragraph formatting context where children are either:
     - **Styled text runs** (`ui/span "text" SpanStyle{}` / `ui/text "text" {}`) — independent font, size, color, language tag, OpenType features, optional explicit BiDi isolate/override (`.isolate`, `.ltr_override`, `.rtl_override`), background highlight, underline/strikethrough, and an `ElementId` for hover/click interaction (e.g. inline links, mentions, interactive tokens).
     - **Inline-block elements** (`ui/inlineBox BoxDesc{}. fun (). ...` or any widget placed inside an `.inline_flow` container) — atomic boxes (icons, status badges, kbd pills, inline buttons, small inputs) represented in the logical paragraph stream as neutral **U+FFFC (Object Replacement Character)** anchors (wrapped in a BiDi isolate so internal RTL/LTR content does not leak out), participating natively in UAX #9 visual reordering and reporting a `baseline` metric.
     - **Explicit line breaks** (`ui/lineBreak ()`, mandatory break `BK`).
   - **Paragraph-first BiDi & Shaping:** Because BiDi embedding levels, Arabic contextual joining, and Indic syllable boundaries can span style changes (e.g. coloring a single letter inside an Arabic ligature or an inline highlight mid-word), Slate assembles the entire logical paragraph text + inline-block placeholders first:
     1. Resolves paragraph base direction (`.auto` uses UAX #9 P2/P3 first strong character; otherwise inherited `.ltr`/`.rtl`).
     2. Runs **UAX #9 BiDi** (X1–X10, W1–W7, BD16/N0 paired brackets, N1–N2, I1–I2) to assign an embedding level (`U8`) to every logical byte/codepoint and inline-block placeholder.
     3. Runs **UAX #24 Script Itemization** + style/font boundary splitting to form homogeneous shaping runs `(bidi_level, script, font_id, font_size, lang, features)`.
     4. Shapes each run via `effect TextShaper` into a `ShapedGlyph` sequence with exact cluster byte offsets, 2D `(x_advance, y_advance, x_offset, y_offset)` positioning, and `unsafe_to_break` flags.
     5. Computes **UAX #14 line-break opportunities** across logical cluster boundaries; wraps lines to container width, **re-shaping around `unsafe_to_break` boundaries** (preserving Arabic initial/final forms and breaking ligatures cleanly across line wraps).
     6. Runs **UAX #9 L1 (trailing whitespace reset) + L2 (per-line visual run reversal)** *after* line breaking to order each `LineBox`'s `VisualRun`s and `inline_block`s in visual left-to-right painting order, computing per-line `max_ascent`/`max_descent` baselines and aligning per `text_align` (`.start`, `.end`, `.left`, `.right`, `.center`).
   - **Multi-line & BiDi inline hit-testing:** A single styled text span that wraps across multiple lines or splits across visual BiDi runs generates multiple `VisualRun` / `InlineFragment` rects sharing the span's `ElementId`. All fragments register in the hit-test table under that `ElementId`, so hovering or clicking *any* visual fragment of a wrapped or BiDi-split link triggers `hovered`/`clicked` cleanly!
3. **Scroll & Clip Containers (`ClipDesc`):**
   - `clip_x: Bool`, `clip_y: Bool`, `scroll_x: Bool`, `scroll_y: Bool`.
   - Clipped containers emit balanced `ScissorPush` / `ScissorPop` commands and intersect child hit-test bounds with the active clip rect so scrolled-out items never intercept clicks.
   - Scroll offsets live in `StateStore` keyed by `ElementId`, updated by mouse wheel deltas, drag-scrolling, or programmatic scroll-into-view (e.g. when Tab focus moves to an off-screen widget).

### 4.3 Floating Elements, Collision Handling & Modals

Any element with `.floating = val FloatingDesc{ ... }` detaches from its parent's normal flow (contributing zero width/height to its parent) and becomes the root of an independent floating subtree:

```tess noplay
public AttachPoint = enum [/attr/backing U8] {
    ;; Logical anchors (mirror automatically under `.rtl` direction)
    .top_start
    .top_center
    .top_end
    .center_start
    .center
    .center_end
    .bottom_start
    .bottom_center
    .bottom_end
    ;; Physical overrides (direction-invariant)
    .top_left
    .top_right
    .center_left
    .center_right
    .bottom_left
    .bottom_right
}

public AttachTarget = union [/attr/tagged] {
    .parent
    .root
    .pointer
    .element: ElementId
}

public CollisionMode = enum [/attr/backing U8] {
    .none
    .clamp
    .flip_x
    .flip_y
    .flip_and_clamp
}

public FloatingClip = enum [/attr/backing U8] {
    .none
    .attached_parent
}

public PointerMode = enum [/attr/backing U8] {
    .capture
    .passthrough
}

public FloatingDesc = struct {
    .attach_to: AttachTarget = .parent
    .element_anchor: AttachPoint = .top_start
    .target_anchor: AttachPoint = .bottom_start
    .offset: /math/Vec2 = [0.0, 0.0]
    .expand: /math/Vec2 = [0.0, 0.0]
    .z_index: I16 = 1
    .clip_to: FloatingClip = .none
    .pointer_mode: PointerMode = .capture
    .collision: CollisionMode = .flip_and_clamp
    .viewport_margin: F32 = 8.0
    .modal: Bool = false
    .backdrop_color: opt Color = null
}
```

Key behaviors:

- **Attachment & sizing:** `.percent` sizing on a floating root resolves against its `AttachTarget` rect (or viewport for `.root`/`.pointer`). `.expand` inflates the target rect symmetrically before anchoring.
- **Viewport collision (`.clamp` / `.flip_*`):** After computing the initial floating rect from `(target_anchor, element_anchor, offset)`:
  - If `flip_x` or `flip_y` is active and the rect overflows `[margin, viewport - margin]`, Slate mirrors both `target_anchor` and `element_anchor` (and negates the corresponding `offset` axis) if the flipped placement has greater visible area inside the viewport.
  - If `clamp` is active, the rect is clamped into `[margin, viewport - margin]`.
- **Z-ordering & hit-testing:** Floating roots sort stably by `(z_index, declaration_order)`. Hit-testing walks roots from **highest z-index to lowest**; the first `.capture` floating root (or modal backdrop) whose bounds contain the pointer blocks hover/click propagation to lower layers, while `.passthrough` (e.g. non-interactive tooltips) lets pointer events fall through.
- **Modal backdrops & focus trapping:** When `.modal = true`, Slate emits a full-viewport backdrop quad (if `backdrop_color` is set) at the modal's z-layer, captures all pointer clicks outside the modal (reporting `outside_clicked` so dialogs/popovers can dismiss cleanly), and restricts keyboard `Tab` / `Shift+Tab` focus cycling strictly to focusable descendants inside the topmost active modal.

### 4.4 The 6-Pass Deterministic Layout Solver

Because both **rich inline flow** and **flex-wrap** couple width to height (narrower width → more wrapped lines → taller height), Slate generalizes `clay.h`'s 5-pass algorithm into a clean 6-pass single-frame solver over flat index arrays (no pointer chasing, no recursive stack overflow):

| Pass | Direction | Responsibility |
|---|---|---|
| **1. Intrinsic X (`Fit X`)** | Bottom-up (post-order) | Compute each node's unwrapped natural `fit_width` and `min_width`. For `.inline_flow` and leaf text nodes, run UAX #9 logical BiDi levels + UAX #24 script itemization + `effect TextShaper` once across the unwrapped paragraph to obtain shaped advances and min unbreakable UAX #14 segment widths. |
| **2. Resolve X (`Grow/Shrink X`)** | Top-down (pre-order) | Resolve `.fixed`, `.percent`, and `.fit` clamped to `SizeBounds`; distribute remaining/deficit horizontal space across `.grow` and shrinkable children (for non-wrapping flex rows and cross-axis of `.col`). Floating roots resolve their available width from their attachment target or viewport. |
| **3. Line Break, Re-Shape & BiDi L2** | Top-down (container widths now final) | (a) For `.inline_flow` and wrapped leaf text: partition shaped paragraphs at UAX #14 break points; re-shape boundary slices wherever a break hits an `unsafe_to_break` glyph (preserving Arabic joining & breaking ligatures/conjuncts cleanly); run UAX #9 L1 + L2 visual reordering per `LineBox` over both `VisualRun`s and `inline_block`s; compute baseline ascent/descent and horizontal x-offsets per logical `text_align`. (b) For `.wrap = true` flex containers: partition children into `FlexLine`s and resolve per-line main-axis sizing. |
| **4. Intrinsic Y (`Fit Y`)** | Bottom-up (post-order) | Compute each node's natural `fit_height` from resolved `LineBox` heights (inline flow & wrapped text), `FlexLine` heights (flex-wrap), child heights, and `aspect_ratio` constraints. |
| **5. Resolve Y (`Grow/Shrink Y`)** | Top-down (pre-order) | Resolve `.fixed`, `.percent`, `.fit`, and `.grow`/shrink heights; compute scroll container `content_size` vs. visible viewport rect and clamp persisted `ScrollState` offsets. |
| **6. Place, Float, Index & Emit** | Pre-order per z-sorted root | Compute final screen-space rects (applying logical LTR/RTL mirroring, scroll offsets, alignment, and floating anchor + collision clamp/flip), populate next frame's z-ordered `HitEntry` list (including per-fragment BiDi inline rects) and `FocusOrder` list, and emit flat pre-shaped `RenderCommand`s with balanced `ScissorPush` / `ScissorPop`. |

> [!NOTE]
> **Deferred target-dependent floating roots:** If a floating element attaches to `.element(target_id)` declared *later* in the tree (rare, e.g. tutorial spotlight), Pass 6 resolves normal-flow positions first, records all element rects in the frame lookup table, and then resolves floating root transforms in topological order of attachment (breaking any cycle gracefully by falling back to previous frame's rect).

---

## 5. Pre-DSL Tess API Design

### 5.1 Core `effect Ui` and `effect TextShaper`

Slate separates UI construction from memory/region plumbing and complex shaping using two tail-resumptive effects:

```tess noplay
public GlyphFlags = newtype U8 with
    unsafe_to_break : U8 = 1
    unsafe_to_concat : U8 = 2

;;; Single positioned glyph output by OpenType shaping (HarfBuzz-compatible layout).
public ShapedGlyph = struct {
    .glyph_id: U32
    .cluster: U32          ;; logical UTF-8 byte offset in the paragraph
    .x_advance: F32
    .y_advance: F32
    .x_offset: F32
    .y_offset: F32
    .flags: GlyphFlags = GlyphFlags 0
}

public ShapeRunRequest = struct {
    .font_id: FontId
    .font_size: F32
    .letter_spacing: F32 = 0.0
    .script: Script
    .language: U32 = 0             ;; 4-byte OpenType tag
    .direction: ResolvedDirection  ;; .ltr | .rtl
    .start_of_line: Bool = true
    .end_of_line: Bool = true
}

;;; Pluggable shaping provider — keeps `/slate/core` cleanly decoupled from OpenType/font internals
;;; while exposing full cluster, 2D offset/advance, and unsafe_to_break semantics.
public TextShaper = effect.
    fontMetrics : fun font_id: FontId, font_size: F32 -> FontMetrics
    shapeRun : fun
        req: ShapeRunRequest
        text: ptr $Rt slice U8
        cluster_base: U32
        out: ptr $Ro (/mem/ArrayList $Ra ShapedGlyph)
    -> () with [/mem/Read Rt, /mem/ReadWrite Ro, /mem/ReadWrite Ra, /mem/Alloc Ra, /ctrl/Err]

;;; Immediate-mode UI builder effect — flat operations designed for future `/attr/abi` Wasm32 mod parity.
public Ui = effect.
    openBox : fun desc: BoxDesc -> ElementId
    closeBox : fun () -> ()
    emitText : fun text: ptr $R slice U8, style: opt TextStyle -> ElementId with [/mem/Read R]
    emitImage : fun desc: ImageDesc -> ElementId
    emitCustom : fun payload_tag: U32, user_data: U64, sizing: Sizing -> ElementId
    emitLineBreak : fun () -> ()
    pushIdScope : fun key: U64 -> ()
    popIdScope : fun () -> ()
    pushDirection : fun dir: Direction -> ()
    popDirection : fun () -> ()
    pushStyleSheet : fun sheet_id: StyleSheetId -> ()
    popStyleSheet : fun () -> ()
    pushClassOverride : fun class_id: StyleClassId, patch: StylePatch -> ()
    popClassOverride : fun () -> ()
    pushTextStyle : fun patch: TextStylePatch -> ()
    popTextStyle : fun () -> ()
    currentDirection : fun () -> Direction
    currentTextStyle : fun () -> TextStyle
    resolveClass : fun class_id: StyleClassId, flags: StateFlags, local_patch: StylePatch -> ResolvedStyle
    queryInteraction : fun id: ElementId -> Interaction
    frameInput : fun () -> FrameInputView
    requestFocus : fun id: ElementId, via_keyboard: Bool -> ()
    releaseFocus : fun () -> ()
    focusedId : fun () -> ElementId
    pointerMoved : fun () -> Bool
    consumeEscape : fun owner: ElementId -> Bool
    stateSlotRaw : fun id: ElementId, type_hash: U64, size: USize, align: USize -> StateSlotHandle
```

Why `effect Ui` is the right pre-Phase-3 foundation:

1. **Zero region/allocator viral signatures:** Every user component has the clean signature `myCard = fun title: ptr $R slice U8 -> Bool with [Ui, /mem/Read R].` instead of threading `ctx: ptr $Rc (UiContext $Ra)` + `/mem/ReadWrite Rc` + `/mem/ReadWrite Ra` + `/mem/Alloc Ra` through every single helper.
2. **Scoped closure helpers (`box`, `row`, `col`, `flow`, `floating`, `scroll`, `idScope`, `withStyleSheet`, `overrideClass`, `withTextStyle`):** Built cleanly on push/open + `defer pop/close ()` so early `return` or `/ctrl/Unwind` inside a child closure **never** leaks an unclosed element or style scope on the stack!
3. **Future Wasm32 mod parity:** Because `openBox`, `closeBox`, `emitText`, `queryInteraction`, etc. pass flat value structs and byte slices, exposing a sandboxed mod UI boundary (`effect [/attr/abi "slate.ui"]`) later requires no redesign of user-facing components.

### 5.2 Scoped Builder Ergonomics Today

```tess noplay
public box = fun
    desc: BoxDesc
    body: fun () -> $O with [Ui, ...$Rest]
-> O with [Ui, ...Rest].
    _ = Ui.openBox desc
    defer Ui.closeBox ()
    body ()

public boxInteract = fun
    desc: BoxDesc
    body: fun () -> () with [Ui, ...$Rest]
-> Interaction with [Ui, ...Rest].
    id = Ui.openBox desc
    do
        defer Ui.closeBox ()
        body ()
    Ui.queryInteraction id
```

A concrete realistic UI fragment written in **today's Tess** (combining single-class styling, local overrides, flex-wrap, rich inline flow with clickable link + inline-block badge, and a floating tooltip):

```tess noplay
renderInspector = fun state: ptr $R AppState -> () with [Ui, /mem/ReadWrite R].
    ui/col { .class = ui/class_panel, .sizing = ui/grow2 (), .style = { .gap = 12.0 } }. fun ().
        ;; Header row with spacer and themed primary button (hover/pressed/focus paint comes from StyleSheet)
        ui/row { .sizing = ui/growW (), .align_items = .center, .style = { .gap = 8.0 } }. fun ().
            ui/text "Scene Inspector" { .class = ui/class_heading }
            ui/spacer ()
            btn = widgets/button "Reload" { .id = "reload_btn", .class = ui/class_button_primary }
            when btn.clicked.
                state.reload_requested <- true
            when btn.hovered.
                ui/floating {
                    .attach_to = .element btn.id
                    .target_anchor = .bottom_center
                    .element_anchor = .top_center
                    .offset = [0.0, 6.0]
                    .pointer_mode = .passthrough
                    .collision = .flip_and_clamp
                    .z_index = 100
                }. fun ().
                    ui/box { .class = ui/class_tooltip }. fun ().
                        ui/text "Hot-reload active mods (F5)" {}

        ;; Rich inline flow paragraph with mixed spans, clickable link, and inline-block badge
        ui/flow { .sizing = ui/growW (), .line_gap = 4.0 }. fun ().
            ui/span "Loaded " {}
            ui/inlineBox { .class = ui/class_badge_accent }. fun ().
                ui/text "3 mods" {}   ;; inherits on_accent text color & small font size from class_badge_accent
            ui/span " in simulation world. View " {}
            when (ui/link "diagnostics.log" { .id = "diag_link" }).clicked.
                state.show_logs <- true
            ui/span " for full timing breakdown." {}

        ;; Flex-wrap tag bar with scoped compact override for chips in this toolbar
        ui/overrideClass ui/class_chip { .padding = ui/padXY 8 2 }. fun ().
            ui/row { .sizing = ui/growW (), .wrap = true, .style = { .gap = 6.0, .cross_gap = 6.0 } }. fun ().
                while tag in state.tags.slice ().
                    ui/idScope tag.id. fun ().
                        when (widgets/chip tag.label tag.selected {}).clicked.
                            tag.selected <- not tag.selected
```

### 5.3 Typed Persistent State Slots

Widgets needing internal persistent state across frames use `ui/stateSlot`:

```tess noplay
public stateSlot = fun
    $T: Type
    id: ElementId
    init: fun () -> T with [...$Rest]
-> ptr 'SlateState T with [Ui, ...Rest]
```

*(Note: to avoid exposing an ambient raw region `'SlateState` directly in user effects, `ui/withState T id init (fun s: ptr $Rs T -> $O with [/mem/ReadWrite Rs, ...]. ...)` scopes the mutable pointer cleanly inside a closure, or `Ui.getState` / `Ui.setState` copies small value structs by value when `sizeOf T <= 256` bytes. The design uses value-based `readState T id default` / `writeState T id val` for small widget states and a region-scoped `withStateSlot` callback for larger buffers like `TextInputState`, guaranteeing zero region-escape hazards!)*

---

## 6. Layered Starter Widget Kit (`/slate/widgets`)

`/slate/widgets` depends **strictly on the public `/slate/core` API** (no private internals), verifying that user-authored widgets have the same power as built-in ones.

### 6.1 Focus & Keyboard Navigation (`FocusManager`)

Maintained automatically inside `UiContext`:

- Any interactive element can mark `.focusable = true` (or `.tab_index = opt I32`).
- During Pass 6, Slate builds the ordered `focus_ring: ArrayList R ElementId` in visual/tree order (restricted to the topmost active `.modal` root when a modal is open).
- `Tab` / `Shift+Tab` advances/retreats `focused_id` across `focus_ring` (and requests `scroll_into_view` on enclosing scroll containers).
- `Enter` / `Space` activates the focused button/checkbox/toggle; `Escape` blurs or dismisses the topmost dismissible floating modal/popover; arrow keys step sliders, radio groups, tabs, and dropdown menu items.
- Focus ring visuals render automatically when `focused and focus_via_keyboard` (avoiding noisy focus outlines on mouse click unless configured).

### 6.2 Included Baseline Widgets

Every widget maps to a semantic default `StyleClassId` (e.g. `class_button`, `class_input`, `class_tooltip`) and accepts optional `.class` switching and local `.style: StylePatch` overrides in its config struct:

| Widget | Key Features Exercised |
|---|---|
| `label`, `richText`, `link` | Tree-inherited typography, inline flow, multi-line/BiDi link hit-testing |
| `button`, `iconButton`, `chip` | `StyleSheet` state variants (`hovered`/`focused`/`pressed`/`selected`/`disabled`), keyboard `Enter`/`Space` activation, `Interaction` return |
| `checkbox`, `toggle`, `radio` | Mutating caller `Place R Bool` or returning `Bool` changed flag, `.selected` style variant |
| `slider` | Pointer capture while dragging (even if pointer leaves slider bounds!), keyboard `Left`/`Right` step |
| `progressBar` | `.percent` sizing + rounded clipping |
| `scrollView` | Scrollable viewport + auto-hiding/draggable vertical & horizontal scrollbar overlays |
| `textInput` (single-line) | BiDi-aware UTF-8 + `/unicode/graphemeIter` + `ShapedGlyph.cluster` cursor movement (visual `Left`/`Right` across mixed LTR/RTL runs), click-to-caret hit-testing (including proportional ligature splitting), **disjoint multi-rect selection highlights** for mixed-direction selections, horizontal scroll offset, `Backspace`/`Delete`/`Home`/`End`, clipboard cut/copy/paste hook via `FrameInput` / `FrameOutput` |
| `tooltip` | Floating `.passthrough` + `.flip_and_clamp` + hover delay timer via persistent state slot |
| `popover`, `dropdown` | Floating `.capture` anchored to trigger element + `.flip_and_clamp` + outside-click & `Escape` dismiss + keyboard item navigation |
| `modal` | `.modal = true` + backdrop dim + focus trapping + `Escape`/backdrop dismiss |
| `tabBar` | Row of tab headers + keyboard arrow navigation with focus sync (`ChangeResult`) |

---

## 7. Pure-Tess Text Shaping (`/slate/text`) & Font Engine (`/slate/font`)

The layout core never touches font binaries or OpenType tables directly—it invokes `effect TextShaper` (allowing headless monospace mocks in unit tests, baked atlases, or full OpenType shaping). Below the effect boundary, Slate ships a 100% pure-Tess Unicode + OpenType text shaping stack and font rasterizer with **zero C/C++ runtime or build dependencies**, verified continuously during development against **Unicode 18.0.0 conformance tests** and **HarfBuzz (`hb-shape`) as a differential test oracle**.

### 7.1 Unicode 18.0.0 Layout & Shaping UCD Tables (`/slate/text/ucd`)

Reusing the compact 3-level binary trie design of `base/unicode_data/` (while keeping these shaping-specific tables inside `slate/` so non-UI freestanding binaries using `base/` pay zero binary-size cost), Slate embeds generated Unicode 18.0.0 lookup tables for:

- **UAX #9 BiDi:** `Bidi_Class`, `Bidi_Paired_Bracket`, `Bidi_Paired_Bracket_Type`, `Bidi_Mirrored`, `Bidi_Mirroring_Glyph`.
- **UAX #14 Line Breaking:** `Line_Break` classes.
- **UAX #24 Scripts:** `Script` and `Script_Extensions`.
- **Complex Shaping:** `Arabic_Shaping` (`Joining_Type`, `Joining_Group`), `Indic_Syllabic_Category`, and `Indic_Positional_Category` (plus `/unicode/combiningClass` and `/unicode/normalizeNfd`/`normalizeNfc` directly from `base/unicode.tess`).

### 7.2 Pure-Tess UAX #9 BiDi, UAX #14 Line Breaking & UAX #24 Script Itemizer

- **BiDi (`bidi.tess`):** Full Unicode 18.0.0 UAX #9 implementation—paragraph base level (P2–P3), explicit embeddings/isolates/overrides up to max depth 125 (X1–X8), isolating run sequences (X10), weak types (W1–W7), paired bracket algorithm (BD16/N0), neutral resolution (N1–N2), implicit levels (I1–I2), line-end whitespace reset (L1), visual run reversal (L2), and mirrored glyph substitution (L4). Verified directly against official Unicode `BidiTest.txt` and `BidiCharacterTest.txt`.
- **Line Breaking (`linebreak.tess`):** Full UAX #14 pair-table + state-machine break iterator supporting mandatory breaks, CJK/ideographic breaks, punctuation/quote pairing, numeric/currency grouping, emoji ZWJ sequences, and U+FFFC `inline_block` object anchors. Verified directly against official Unicode `LineBreakTest.txt`.
- **Script Itemizer (`script.tess`):** Splits BiDi runs into homogeneous OpenType script runs, resolving `Common`/`Inherited` codepoints via `Script_Extensions` and matching bracket pairs to their enclosing script (matching HarfBuzz/Pango segmentation).

### 7.3 Pure-Tess OpenType Shaping Engine (`/slate/text/shape`)

Implements the OpenType `GDEF`, `GSUB`, and `GPOS` layout engine directly in pure Tess:

- **Table Parsers (`ot_tables.tess`):** Zero-copy big-endian readers with strict bounds checking for `ScriptList`, `FeatureList`, `LookupList`, `Coverage` (Formats 1 & 2), `ClassDef` (Formats 1 & 2), `Device`/`VariationIndex`, and `GDEF` (`GlyphClassDef`, `MarkAttachClassDef`, `MarkGlyphSetsDef`, `AttachList`).
- **GSUB Engine (`gsub.tess`):** Lookups 1–8 (Single, Multiple, Alternate, Ligature, Context, Chaining Context, Extension, Reverse Chaining Single) with proper ligature component IDs and cluster merging.
- **GPOS Engine (`gpos.tess`):** Lookups 1–9 (Single, Pair/Kerning, Cursive Attachment, Mark-to-Base, Mark-to-Ligature, Mark-to-Mark, Context, Chaining Context, Extension), plus legacy `kern` fallback when `GPOS` lacks kerning.
- **Script-Specific Shapers:**
  - **Default / Latin / Greek / Cyrillic / CJK / Hangul:** Standard feature plan (`ccmp`, `locl`, `liga`, `clig`, `calt`, `rlig`, `kern`, `mark`, `mkmk`, `curs`, plus directional `ltra`/`ltrm`/`rtla`/`rtlm` and Hangul Jamo composition).
  - **Arabic / Syriac / N'Ko / Mongolian (`arabic.tess`):** Contextual joining automaton (`Joining_Type` / `Joining_Group`) assigning per-glyph `isol`/`init`/`medi`/`fina`/`med2`/`fin2`/`fin3` masks, Arabic ligatures (`rlig`/`liga`/`calt`/`cswh`), cursive attachment (`curs`), and stacked mark positioning (`mark`/`mkmk`).
  - **Hebrew (`hebrew.tess`):** Canonical mark ordering, presentation forms, and `mark`/`mkmk` nikud/cantillation attachment.
  - **Indic & Universal Shaping Engine (`indic.tess`, `use.tess`):** Syllable state-machine clustering over `Indic_Syllabic_Category` / `Indic_Positional_Category`, pre-base matra / reph / medial-ra reordering, basic shaping stages (`locl`, `ccmp`, `nukt`, `akhn`, `rphf`, `rkrf`, `pref`, `blwf`, `abvf`, `half`, `pstf`, `vatu`, `cjct`) followed by presentation forms (`pres`, `abvs`, `blws`, `psts`, `haln`, `dist`, `abvm`, `blwm`).
- **Cluster Tracking & `unsafe_to_break`:** Propagates monotonic cluster indices (HarfBuzz Level 0/1 semantics) and sets `GlyphFlags.unsafe_to_break` whenever a GSUB/GPOS lookup inspects context across adjacent clusters (ligatures, kerning pairs, cursive joins, chaining context, Indic syllable reordering), enabling Pass 3 line-breaking to re-shape only boundary slices accurately.
- **HarfBuzz Differential Test Oracle (`slate/test/hb_oracle_test.tess`):** Invokes system `hb-shape --output-format=json` during dev/CI across a curated multilingual corpus (Latin ligatures/kerning, Arabic joining & diacritics, mixed English+Arabic/Hebrew BiDi paragraphs, Devanagari/Bengali/Tamil/Telugu Indic scripts, Thai/Khmer/Myanmar USE scripts, and emoji sequences) and asserts exact parity on `glyph_id`, `cluster`, `x_advance`, `y_advance`, `x_offset`, and `y_offset`.

### 7.4 Pure-Tess Font Engine (`/slate/font`)

Both font tiers feed a shared `GlyphAtlas R` (single-channel R8 alpha or SDF texture atlas packed via a skyline shelf allocator):

1. **Baked Bitmap / SDF Font Atlas (Tier 1 — Instant Zero-Dep Baseline):**
   - Compact binary / `.asset.tess` glyph table (`FontAtlasHeader`, sorted codepoint → `GlyphEntry`, optional kerning pairs, raw R8 bitmap or SDF pixel buffer).
   - Embedded crisp Latin/ASCII default font compiled directly into Slate so headless tests, debug overlays, and zero-asset demos work out of the box.
2. **Pure-Tess TrueType / OpenType (`.ttf` / `.otf`) Parser & Rasterizer (Tier 2):**
   - Parses `offsetTable`, `head`, `maxp`, `hhea`, `hmtx`, `cmap` (Formats 4 & 12), `loca`, `glyf` (simple + compound glyphs), `CFF ` (CFF v1.0 Top/Private DICT, Global/Local Subrs, CID `FDArray`/`FDSelect`, Type 2 CharString cubic Bézier outlines), and `kern` alongside the OpenType `GDEF`/`GSUB`/`GPOS` tables consumed by `/slate/text`.
   - Analytical anti-aliased horizontal scanline coverage rasterizer for quadratic and cubic Bézier contours (`glyf` and `CFF `), matching `stb_truetype` v2 / `fontdue` quality.
   - Dynamic `(font_id, glyph_id, quantized_px_size, subpixel_bin)` cache inside `GlyphAtlas R` (`R8_UNORM`, Skyline shelf packer) with per-frame `dirty_rect: opt RectU32` notification and `clear ()` eviction so GPU backends upload only newly rasterized glyph sub-regions once per frame.

---

## 8. Render Command Protocol & Concrete Backends

### 8.1 Renderer-Agnostic `RenderCommand` Stream

`ctx.endFrame ()` returns `ptr R slice RenderCommand` sorted in exact painter's order:

```tess noplay
public Color = /math/Vec4          ;; linear or sRGB premultiplied RGBA [r, g, b, a]
public CornerRadii = /math/Vec4    ;; [top_left, top_right, bottom_right, bottom_left]
public EdgeWidths = /math/Vec4     ;; [left, top, right, bottom]

public RectCmd = struct {
    .bounds: Rect
    .fill: Color
    .border_color: Color = [0.0, 0.0, 0.0, 0.0]
    .border_widths: EdgeWidths = [0.0, 0.0, 0.0, 0.0]
    .corner_radii: CornerRadii = [0.0, 0.0, 0.0, 0.0]
    .shadow_color: Color = [0.0, 0.0, 0.0, 0.0]
    .shadow_offset: /math/Vec2 = [0.0, 0.0]
    .shadow_blur: F32 = 0.0
}

public ImageCmd = struct {
    .bounds: Rect
    .uv: /math/Vec4 = [0.0, 0.0, 1.0, 1.0]
    .tint: Color = [1.0, 1.0, 1.0, 1.0]
    .corner_radii: CornerRadii = [0.0, 0.0, 0.0, 0.0]
    .texture_id: U32 = 0
}

public GlyphRunCmd = struct {
    .origin: /math/Vec2            ;; visual baseline origin in logical px
    .clip_bounds: Rect
    .color: Color
    .font_id: FontId
    .font_size: F32
    .glyph_offset: U32             ;; slice into FrameArena `ShapedGlyph` buffer (already in visual L->R order)
    .glyph_count: U32
    .underline: Bool = false
    .strikethrough: Bool = false
}

public RenderCommand = union [/attr/tagged] {
    .rect: RectCmd
    .image: ImageCmd
    .glyph_run: GlyphRunCmd
    .scissor_push: Rect
    .scissor_pop
    .custom: struct { .bounds: Rect, .tag: U32, .user_data: U64 }
}
```

### 8.2 Unified SDF UI Quad Shader Architecture

Both GPU backends (`mosaic/` and `grout/`) share the same **single-instanced-draw-call SDF UI quad** rendering technique:

- Every `RectCmd`, `ImageCmd`, and rasterized glyph in a `GlyphRunCmd` lowers into a uniform 96-byte `UiQuadInstance` struct (`[/attr/scalar]`):
  - `rect: vec 4 F32` (`x, y, w, h` in logical px)
  - `uv: vec 4 F32` (`u0, v0, u1, v1`)
  - `fill: vec 4 F32` (RGBA)
  - `border_color: vec 4 F32` (RGBA)
  - `corner_radii: vec 4 F32`
  - `params: vec 4 F32` (`border_width`, `shadow_blur`, `sdf_softness`, `kind_flags` — `0 = solid/rounded/border`, `1 = image`, `2 = alpha_glyph`, `3 = sdf_glyph`, `4 = drop_shadow`)
  - `texture_idx: U32`, `sampler_idx: U32`, `_pad: vec 2 U32`
- **Fragment shader math:** Evaluates an analytical 2D rounded-box SDF (Inigo Quilez per-corner formula) with `fwidth`-calibrated anti-aliasing for crisp sub-pixel rounded corners and borders at any DPI scale, analytical Gaussian-like error-function approximation for soft box shadows, alpha-mask sampling for `.ttf` glyphs, and distance-field smoothstep for SDF font atlases.
- **Scissor batching:** Commands between identical active scissor rects batch into a single instanced draw call (`vkCmdDraw(6, batch_count, 0, first_instance)` / WebGPU `draw(6, batch_count, 0, first_instance)`), switching hardware scissor state only on `ScissorPush`/`ScissorPop` transitions.

### 8.3 Concrete Backends & Adapters

| Backend | Location | Shader & Input Details |
|---|---|---|
| **Headless Test Driver** | `slate/src/testing.tess` | Deterministic monospace `TextShaper`, synthetic mouse/scroll/key/char frame pump, layout invariant validator (overlap, containment, baseline alignment, BiDi visual ordering & disjoint selection rects, viewport collision, scissor balance), and golden snapshot assertions. Runs on both `native` and `wasm32`. |
| **Mosaic Vulkan 1.3** | `mosaic/src/ui/` (`/mosaic/ui`) | Inline `shader [/attr/target .spirv64].` using Mosaic's BDA `SliceRingBuffer UiQuadInstance`, global bindless image/sampler descriptors, dynamic rendering + `vkCmdSetScissor`, incremental `GlyphAtlas` staging upload via `StagingBuffer`, and automatic input feeding from Mosaic `EngineEvents` + `Window`. |
| **Grout Portable Adapter** | `grout/src/ui/` (`/grout/ui`) | Bridges `/grout/window` (`WindowState`/`InputState`) and `/grout/gfx` (`GroutGfx` boundary effect + portable inline `shader [/attr/target .spirv32].` running natively and via `naga` → WGSL in `grout/examples/web-host/`). |

> [!IMPORTANT]
> **Small prerequisite enhancement to `/grout/window`:** `InputState` (`grout/src/window/types.tess`) currently tracks key states, mouse position/buttons, and scroll deltas, but does not yet queue typed UTF-32 Unicode text characters or cursor-shape requests. As part of the `/grout/ui` adapter, we will extend `InputState` with a fixed-capacity per-frame `chars: array 32 U32` + `char_count: U8` ring (wired to `glfwSetCharCallback` on desktop and DOM `keydown` printable characters on web), key-repeat flags, and an optional cursor shape hint (`CursorShape`: `.default`, `.pointer`, `.text`, `.resize_ew`, `.resize_ns`) + clipboard callback hook.

---

## 9. Proposed Package Layout (`slate/`)

```text
slate/
├── package.tess                # Standalone library manifest (zero external deps, base/ only)
├── build.tess                  # Native + wasm32 tests, Unicode/HarfBuzz oracle step, fmt-check, doc gen
├── src/
│   ├── lib.tess                # Public facade (/slate/core, /slate/text, /slate/font, /slate/widgets, /slate/testing)
│   ├── core.tess               # Public core re-exports
│   ├── core/
│   │   ├── types.tess          # ElementId, Direction, Rect, Color, AxisSize, BoxDesc, FloatingDesc, Interaction
│   │   ├── style.tess          # StyleClassId, StyleClassSpec, StylePatch, pre-flattened StyleSheet, state variants, Direction & StyleStack
│   │   ├── shaper.tess         # `effect TextShaper`, ShapedGlyph, GlyphFlags, ShapeRunRequest, FontMetrics
│   │   ├── state.tess          # Persistent ID-keyed StateStore, ScrollState, FocusManager, typed slots
│   │   ├── arena.tess          # Reusable zero-churn per-frame pools (incl. ShapedGlyph & VisualRun pools)
│   │   ├── inline.tess         # BiDi paragraph assembly, UAX #14 wrapping, unsafe_to_break re-shape, L2 LineBox & caret/selection
│   │   ├── layout.tess         # 6-pass deterministic solver (logical flex, flex-wrap, BiDi inline, float + collision)
│   │   ├── commands.tess       # Pre-shaped RenderCommand definitions & z-sorted emitter
│   │   ├── ui_effect.tess      # `effect Ui`, `UiContext R`, `runUi`, scoped helpers (`box`, `row`, `col`, `flow`, `floating`)
│   │   └── input.tess          # FrameInput, FrameOutput (cursor shape, clipboard requests), hit-testing
│   ├── text.tess               # Public text shaping & Unicode layout facade
│   ├── text/
│   │   ├── ucd/                # Generated Unicode 18.0.0 binary tries (BiDi, LineBreak, Script, Joining, Indic)
│   │   ├── bidi.tess           # Pure-Tess UAX #9 BiDi engine (P2-P3, X1-X10, W1-W7, N0-N2, I1-I2, L1-L4)
│   │   ├── linebreak.tess      # Pure-Tess UAX #14 line break iterator
│   │   ├── script.tess         # Pure-Tess UAX #24 script itemizer & bracket/extension resolution
│   │   ├── ot_tables.tess      # OpenType GDEF/GSUB/GPOS/Coverage/ClassDef zero-copy readers
│   │   ├── gsub.tess           # GSUB lookups 1-8 + cluster/unsafe_to_break propagation
│   │   ├── gpos.tess           # GPOS lookups 1-9 (kerning, cursive, mark-to-base/ligature/mark)
│   │   ├── arabic.tess         # Arabic/Syriac/N'Ko/Mongolian contextual joining shaper
│   │   ├── hebrew.tess         # Hebrew mark ordering & nikud shaper
│   │   ├── indic.tess          # Indic syllable clustering & reordering shaper
│   │   └── use.tess            # Universal Shaping Engine (USE) for Brahmic & SEA scripts
│   ├── font.tess               # Public font module facade
│   ├── font/
│   │   ├── atlas.tess          # Skyline shelf R8 glyph atlas + dirty-rect tracking
│   │   ├── baked.tess          # Baked bitmap/SDF font loader + embedded default font
│   │   ├── ttf.tess            # Pure-Tess TrueType/OpenType parser (head, maxp, hhea, hmtx, cmap 4/12, loca, glyf, kern)
│   │   └── raster.tess         # Analytical scanline coverage rasterizer for quadratic/cubic Bézier contours
│   ├── widgets.tess            # Public starter widget kit facade
│   ├── widgets/
│   │   ├── controls.tess       # label, link, button, checkbox, toggle, radio, slider, progressBar, chip
│   │   ├── containers.tess     # scrollView, tabs, splitter/divider
│   │   ├── text_input.tess     # Single-line BiDi + cluster-aware editable text field (disjoint selection rects)
│   │   └── overlays.tess       # tooltip, popover, dropdown, modal
│   └── testing.tess            # Headless TextShaper, synthetic FrameInput driver, layout assertions
└── test/
    ├── bidi_conformance_test.tess  # Unicode 18.0.0 BidiTest.txt & BidiCharacterTest.txt
    ├── linebreak_test.tess         # Unicode 18.0.0 LineBreakTest.txt
    ├── hb_oracle_test.tess         # Differential oracle against system `hb-shape` (Latin/Arabic/Hebrew/Indic/USE)
    ├── layout_test.tess            # Logical LTR/RTL flex, flex-wrap, grow/shrink, percent, min/max, aspect ratio
    ├── inline_test.tess            # Mixed LTR/RTL spans, inline-block U+FFFC BiDi reordering, unsafe_to_break wrap, multi-line link hit-test
    ├── floating_test.tess          # Logical/physical anchors, z-order, passthrough vs capture, viewport flip/clamp, modal trap
    ├── state_test.tess             # Hierarchical IDs, idScope, scroll persistence, typed slots, GC sweep
    ├── widgets_test.tess           # End-to-end synthetic click/drag/Tab/BiDi text-edit widget tests
    └── font_test.tess              # Baked atlas + pure-Tess TTF parsing & rasterization coverage checks
```

---

## 10. Phase 4 Ergonomics & Syntax Baseline

A primary reason for building Slate now is to **measure real friction points** in today's Tess syntax before designing Phase 4.1 (staged comptime codegen & typed macros) and Phase 4.2 (sandboxed Wasm compiler plugins).

### 10.1 Observed Friction Points in Today's Tess

Writing complex UI trees with Slate today works cleanly and typechecks strictly, yet highlights **five concrete syntactic friction points**:

1. **Repeated `. fun ().` closure boilerplate on every container:**
   Every nesting level currently requires `. fun ().` (e.g. `ui/col { ... }. fun ().`), adding visual noise compared to indented block statements or JSX/SwiftUI-style trailing closures.
2. **Struct config & override verbosity:**
   Even with `StyleSheet` classes removing repetitive theme colors, specifying layout + local overrides (`{ .class = ui/class_card, .sizing = ui/growW (), .style = { .padding = ui/padXY 12 8, .gap = 8.0 } }`) creates nested `{ ... }` records in dense forms/inspectors compared to concise prop/class syntax.
3. **Inline text interpolation & rich paragraphs:**
   Mixing static text, formatted numbers, styled spans, and inline buttons requires splitting a paragraph into sequential `ui/span` + `/io/format` buffer calls instead of an interpolated rich-text DSL.
4. **Loop ID scoping boilerplate:**
   Dynamic lists require wrapping every loop body in `ui/idScope item.uid. fun ().` to avoid ID collisions when items reorder.
5. **Conditional & stateful widget wiring:**
   Separating `id = ...` / `btn = widgets/button ...` / `when btn.clicked.` works well for simple buttons, but declarative reactive bindings (or derived widget boilerplate) could benefit from typed comptime transforms.

### 10.2 Target Before/After Comparison for Phase 4.1

Slate's runtime `effect Ui` API is intentionally structured so Phase 4.1 syntax sugar can **desugar directly to existing Slate calls** with zero runtime rewrite:

```tess noplay
;; Baseline (Today — v0.4.0)
ui/col { .class = ui/class_card, .style = { .padding = ui/pad 12, .gap = 8.0 } }. fun ().
    ui/flow { .sizing = ui/growW () }. fun ().
        ui/span "Status: " {}
        ui/inlineBox { .class = ui/class_badge_ok }. fun ().
            ui/text "Online" {}
    when (widgets/button "Save" { .class = ui/class_button_primary }).clicked.
        save ()
```

```tess noplay
;; Example Direction for Phase 4.1 (Typed Comptime Macro / Declarative UI DSL)
;; Exact syntax to be designed in Phase 4 — desugars directly to the baseline above
;; while preserving full typechecking, hover, go-to-definition, and `tess fmt`.
@ui/view.
    col .card padding=(ui/pad 12) gap=8.0:
        flow sizing=(ui/growW ()):
            span "Status: "
            inlineBox .badge_ok:
                text "Online"
        button "Save" .button_primary onClick=(save ())
```

### 10.3 Phase 4 Acceptance Criteria Enabled by Slate

When we implement Phase 4.1/4.2, we will port a non-trivial multi-panel Slate demo (e.g. a Mosaic scene inspector + live mod/profiler overlay + interactive rich-text/floating showcase) to the new syntax and measure:

- **Token/line reduction** on identical UI screens with zero runtime performance regression.
- **LSP fidelity:** Go-to-definition on widget props/names, type hover on style fields, and accurate diagnostics pointing to user source spans inside declarative blocks.
- **Formatter stability:** Idempotent `tess fmt` formatting of nested UI trees.
- **Wasm32 compiler plugin dogfooding:** Validating whether declarative UI transforms belong in built-in staged comptime macros (4.1), a sandboxed `.wasm` compiler plugin (4.2), or both.

---

## 11. Implementation Plan & Milestones

1. **Unicode 18.0.0 UCD Tables, BiDi & Line Breaking (`slate/src/text/` — Part 1):**
   - Generate compact binary tries for `Bidi_Class`, `Bidi_Paired_Bracket`, `Line_Break`, `Script`/`Script_Extensions`, `Arabic_Shaping`, and `Indic_*`.
   - Implement pure-Tess UAX #9 BiDi, UAX #14 Line Breaking, and UAX #24 Script Itemizer; verify against official Unicode 18.0.0 `BidiTest.txt`, `BidiCharacterTest.txt`, and `LineBreakTest.txt`.
2. **Core Layout, StyleSheet & State Engine (`slate/src/core/`):**
   - Data structures, single-class `StyleSheet` (single-inheritance pre-flattening, state variants, scoped `withStyleSheet`/`overrideClass`, local `StylePatch` overrides, tree-inherited typography/direction), logical `Direction` / `EdgeInsets` / `AttachPoint`, zero-churn `FrameArena`, hierarchical `ElementId` + `StateStore`, `effect TextShaper`, `effect Ui`.
   - 6-pass solver: logical LTR/RTL flex, flex-wrap, rich BiDi `.inline_flow` (U+FFFC inline-block BiDi anchors, UAX #14 wrapping with `unsafe_to_break` re-shaping, UAX #9 L1/L2 visual line reordering, shared baselines, multi-line/BiDi fragment hit-testing, BiDi caret & disjoint selection rects), floating roots (anchors, z-sort, capture/passthrough, viewport flip/clamp, modal backdrop + focus trap), scroll clipping, and pre-shaped `RenderCommand` emission.
   - Exhaustive freestanding unit test suite passing on both `--target=native` and `--target=wasm32`.
3. **Pure-Tess Font & OpenType Shaping Engine (`slate/src/font/` & `slate/src/text/` — Part 2):**
   - `SkylineAtlas` with dirty-rect tracking + baked bitmap/SDF loader + embedded default font.
   - Pure-Tess `.ttf`/`.otf` parser (`head`/`maxp`/`hhea`/`hmtx`/`cmap` 4 & 12/`loca`/`glyf`/`kern`) + analytical scanline coverage rasterizer.
   - Pure-Tess OpenType `GDEF`/`GSUB`/`GPOS` engine + Default/Latin, Arabic/Syriac joining, Hebrew, Indic, and USE shapers, continuously verified via the `hb-shape` differential oracle suite.
4. **Starter Widget Kit (`slate/src/widgets/`):**
   - `FocusManager` keyboard navigation + `label`, `link`, `button`, `checkbox`, `toggle`, `radio`, `slider`, `progressBar`, `chip`, `scrollView`, BiDi-aware `textInput`, `tooltip`, `popover`, `dropdown`, `modal`, `tabs`.
   - Synthetic headless interaction test suite covering mouse hover/drag, scroll clamping, keyboard Tab/modal trapping, and mixed LTR/RTL text editing + disjoint selection rects.
5. **Mosaic Vulkan 1.3 SDF UI Renderer (`mosaic/src/ui/`):**
   - Inline `.spirv64` SDF quad shader (rounded rects, borders, shadows, textured images, alpha/SDF pre-shaped glyphs) + scissor batching + `GlyphAtlas` incremental upload + `EngineEvents` bridge.
   - Interactive Mosaic showcase demo exercising every layout mode (LTR/RTL flex, flex-wrap, mixed BiDi + Arabic/Indic rich inline flow, floating tooltips/dropdowns/modals, scroll views, text input, and live TTF rendering).
6. **Grout Portable Adapter & WebGPU Demo (`grout/src/ui/`):**
   - Add UTF-32 char input queue & cursor shape hints to `/grout/window` (`InputState`, GLFW + DOM bridges).
   - Portable `.spirv32` SDF UI shader over `/grout/gfx`, verified natively and in the `grout/examples/web-host/` WebGPU browser demo.
7. **Baseline Retrospective → Phase 4 Kickoff:**
   - Capture empirical ergonomics findings from the Mosaic and Grout UI demos to directly inform the Phase 4.1 staged comptime codegen / UI DSL spec.

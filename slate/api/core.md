# Module `/slate/core`

Public `/slate/core` facade exposing geometry, sizing, single-class `StyleSheet`,
input/hit-testing, render commands, BiDi inline editing helpers, `effect Ui`, and `UiContext`.

| Item | Kind | Summary |
| --- | --- | --- |
| [`AlignItems`](#alignitems) | Type | Cross-axis alignment of children inside a flex container or flex line. |
| [`AttachPoint`](#attachpoint) | Type | Anchor point on either a floating element or its attachment target. |
| [`AttachTarget`](#attachtarget) | Type | Reference rectangle that a floating subtree attaches to. |
| [`AxisSize`](#axissize) | Type | Single-axis sizing strategy matching Clay's `FIT` / `GROW` / `FIXED` / `PERCENT` model. |
| [`BoxDesc`](#boxdesc) | Type | Configuration descriptor for opening a UI container or box element (`Ui.openBox`). |
| [`CaretPos`](#caretpos) | Type | Result of querying the visual caret geometry for a logical UTF-8 byte offset. |
| [`ClipDesc`](#clipdesc) | Type | Clipping and scroll configuration for a container box. |
| [`CollisionMode`](#collisionmode) | Type | Viewport overflow avoidance strategy for floating elements. |
| [`Color`](#color) | Type | RGBA color array in `[0.0, 1.0]` channel order `[r, g, b, a]` (4-byte aligned for compact `opt Color`). |
| [`CornerRadii`](#cornerradii) | Type | Per-corner radii in `[top_left, top_right, bottom_right, bottom_left]` logical pixel order. |
| [`CursorShape`](#cursorshape) | Type | Platform mouse cursor shape hint emitted in `FrameOutput`. |
| [`CustomCmd`](#customcmd) | Type | Application-defined custom backend draw command. |
| [`CustomDesc`](#customdesc) | Type | Descriptor for emitting a backend-defined custom draw command (`Ui.emitCustom`). |
| [`Direction`](#direction) | Type | Re-exported bidirectional layout direction preference. |
| [`EdgeInsets`](#edgeinsets) | Type | Direction-aware edge padding supporting both logical (`inline_start`/`inline_end`) and physical insets. |
| [`EdgeWidths`](#edgewidths) | Type | Per-edge border thicknesses in `[left, top, right, bottom]` logical pixel order. |
| [`ElementId`](#elementid) | Type | Hierarchical 64-bit stable identifier for UI elements across frames. |
| [`FloatingClip`](#floatingclip) | Type | Clipping boundary applied to a floating subtree. |
| [`FloatingDesc`](#floatingdesc) | Type | Configuration detaching an element into an independent z-ordered floating subtree. |
| [`FontId`](#fontid) | Type | Re-exported registered font identifier. |
| [`FontMetrics`](#fontmetrics) | Type | Re-exported scaled vertical font metrics. |
| [`FontRunSpan`](#fontrunspan) | Type | Re-exported resolved font-fallback run span. |
| [`FrameInput`](#frameinput) | Type | Per-frame input snapshot supplied to `UiContext.beginFrame` (zero-allocation, fixed capacity). |
| [`FrameOutput`](#frameoutput) | Type | Per-frame host output hints produced by Slate (`cursor_shape`, capture flags, clipboard). |
| [`GlyphFlags`](#glyphflags) | Type | Re-exported shaped glyph safety flags. |
| [`GlyphRunCmd`](#glyphruncmd) | Type | Pre-shaped visual left-to-right glyph run referencing `FrameArena.shaped_glyphs`. |
| [`GrowAxis`](#growaxis) | Type | Flexible `.grow` axis configuration with optional bounds and distribution weight. |
| [`HitEntry`](#hitentry) | Type | Z-ordered hit-test record emitted in Pass 6 and queried on the following frame. |
| [`ImageCmd`](#imagecmd) | Type | Textured quad draw command with optional corner rounding. |
| [`ImageDesc`](#imagedesc) | Type | Descriptor for emitting a textured image element (`Ui.emitImage`). |
| [`InlineBidiMode`](#inlinebidimode) | Type | Explicit directional isolation or override applied to an inline text span. |
| [`Interaction`](#interaction) | Type | Previous-frame layout and interaction query result returned for an element. |
| [`Justify`](#justify) | Type | Main-axis distribution of children inside a flex container. |
| [`KeyCode`](#keycode) | Type | Portable keyboard key identifier aligned with `/grout/window` key codes. |
| [`KeyEvent`](#keyevent) | Type | Single discrete keyboard transition event queued for the current frame. |
| [`LayoutMode`](#layoutmode) | Type | Container child layout algorithm selector. |
| [`Modifiers`](#modifiers) | Type | Keyboard modifier bitflags (`shift`, `ctrl`, `alt`, `super`). |
| [`MouseButton`](#mousebutton) | Type | Portable mouse button identifier (`0` = left, `1` = right, `2` = middle). |
| [`OtTag`](#ottag) | Type | Re-exported 4-byte OpenType tag. |
| [`OverflowWrap`](#overflowwrap) | Type | Line-breaking fallback policy when a single unbreakable segment exceeds container width. |
| [`PercentAxis`](#percentaxis) | Type | Proportional `.percent` axis configuration resolving against the parent's inner extent. |
| [`PhysicalInsets`](#physicalinsets) | Type | Resolved physical edge padding in `[left, top, right, bottom]` logical pixels. |
| [`PointerMode`](#pointermode) | Type | Pointer event routing policy for floating roots. |
| [`Rect`](#rect) | Type | Axis-aligned 2D rectangle in logical pixels. |
| [`RectCmd`](#rectcmd) | Type | Rounded rectangle, border, and soft drop-shadow draw command. |
| [`RenderCommand`](#rendercommand) | Type | Tagged union of all painter-ordered UI rendering commands emitted by Pass 6. |
| [`ResolvedClass`](#resolvedclass) | Type | Pre-flattened O(1) lookup record compiled from a `StyleClassSpec` inheritance chain. |
| [`ResolvedDirection`](#resolveddirection) | Type | Re-exported concrete resolved reading direction. |
| [`ResolvedStyle`](#resolvedstyle) | Type | Fully resolved concrete style for a single UI element after class, variant, inheritance, and local merge. |
| [`Script`](#script) | Type | Re-exported Unicode script identifier. |
| [`ShadowDesc`](#shadowdesc) | Type | Drop-shadow visual descriptor for box elements. |
| [`ShapeRunRequest`](#shaperunrequest) | Type | Re-exported homogeneous shaping run request. |
| [`ShapedGlyph`](#shapedglyph) | Type | Re-exported scaled positioned shaped glyph. |
| [`SingleLineLayout`](#singlelinelayout) | Type | Single-line BiDi-reordered layout used by `textInput` and BiDi editing tests. |
| [`SizeBounds`](#sizebounds) | Type | Minimum and maximum clamping bounds along a single layout axis. |
| [`Sizing`](#sizing) | Type | Combined horizontal and vertical sizing configuration for an element. |
| [`SpanDesc`](#spandesc) | Type | Descriptor for a standalone text leaf or styled span inside an `.inline_flow` container. |
| [`StateFlags`](#stateflags) | Type | Interactive state bitflags selecting `StyleSheet` variant overlays (`hovered < focused < pressed < selected < disabled`). |
| [`StyleClassId`](#styleclassid) | Type | Single-class semantic style identifier (`0` = unstyled structural wrapper). |
| [`StyleClassSpec`](#styleclassspec) | Type | Definition of a single style class before inheritance flattening. |
| [`StylePatch`](#stylepatch) | Type | Sparse unified visual, spacing, and typographic style patch used by classes, variants, and local overrides. |
| [`StyleSheet`](#stylesheet) | Type | Single-inheritance compiled stylesheet supporting O(1) runtime style resolution. |
| [`StyleSheetId`](#stylesheetid) | Type | Handle referencing a compiled `StyleSheet` registered on a `UiContext`. |
| [`TextAlign`](#textalign) | Type | Horizontal alignment of wrapped lines inside text and `.inline_flow` containers. |
| [`TextShaper`](#textshaper) | Effect | Re-exported pluggable text shaping effect. |
| [`TextStyle`](#textstyle) | Type | Concrete inherited typographic properties flowing down the element tree. |
| [`TextStylePatch`](#textstylepatch) | Type | Sparse typographic override patch used by `withTextStyle` and inline spans. |
| [`Ui`](#ui) | Effect | Immediate-mode UI builder effect designed with flat, region-free operations for future Wasm32 mod parity. |
| [`UiContext`](#uicontext) | Type | Standalone region-polymorphic immediate-mode UI runtime context. |
| [`arena`](#arena) | Constant |  |
| [`borderAll`](#borderall) | Function | Uniform border thickness across all four edges. |
| [`border_zero`](#border_zero) | Constant | Zero border widths. |
| [`box`](#box) | Function | Open a general container box, run `body`, and close the box cleanly even on early return or unwind. |
| [`boxInteract`](#boxinteract) | Function | Open a box, run `body`, close it, and return its `Interaction` state. |
| [`caretXForByte`](#caretxforbyte) | Function | Compute the visual caret X coordinate for logical UTF-8 byte offset `byte_off`. At mixed LTR/RTL run boundaries, prefers the run matching `line.base_dir` so every grapheme boundary maps to a unique, collision-free visual stop. |
| [`class_badge`](#class_badge) | Constant | Built-in neutral pill badge class (`22`). |
| [`class_badge_accent`](#class_badge_accent) | Constant | Built-in accent pill badge class (`23`). |
| [`class_badge_ok`](#class_badge_ok) | Constant | Built-in positive status badge class (`24`). |
| [`class_button`](#class_button) | Constant | Built-in standard push button class (`9`). |
| [`class_button_danger`](#class_button_danger) | Constant | Built-in destructive danger button class (`11`). |
| [`class_button_primary`](#class_button_primary) | Constant | Built-in primary accent button class (`10`). |
| [`class_caption`](#class_caption) | Constant | Built-in secondary caption typography class (`6`). |
| [`class_card`](#class_card) | Constant | Built-in elevated card container class (`3`). |
| [`class_checkbox`](#class_checkbox) | Constant | Built-in checkbox indicator class (`14`). |
| [`class_chip`](#class_chip) | Constant | Built-in selectable filter chip class (`25`). |
| [`class_control`](#class_control) | Constant | Built-in interactive control base class (`8`). |
| [`class_divider`](#class_divider) | Constant | Built-in horizontal or vertical divider line class (`33`). |
| [`class_dropdown_item`](#class_dropdown_item) | Constant | Built-in dropdown menu item class (`28`). |
| [`class_heading`](#class_heading) | Constant | Built-in heading typography class (`5`). |
| [`class_icon_button`](#class_icon_button) | Constant | Built-in compact square icon button class (`12`). |
| [`class_input`](#class_input) | Constant | Built-in editable text input class (`13`). |
| [`class_link`](#class_link) | Constant | Built-in interactive inline hyperlink class (`7`). |
| [`class_modal`](#class_modal) | Constant | Built-in modal dialog surface class (`29`). |
| [`class_none`](#class_none) | Constant | Built-in unstyled structural wrapper class (`0`). |
| [`class_panel`](#class_panel) | Constant | Built-in window or sidebar panel class (`4`). |
| [`class_popover`](#class_popover) | Constant | Built-in floating popover surface class (`27`). |
| [`class_progress`](#class_progress) | Constant | Built-in progress bar background track class (`20`). |
| [`class_progress_fill`](#class_progress_fill) | Constant | Built-in progress bar filled portion class (`21`). |
| [`class_radio`](#class_radio) | Constant | Built-in radio button indicator class (`16`). |
| [`class_root`](#class_root) | Constant | Built-in root base class defining theme defaults (`1`). |
| [`class_scrollbar`](#class_scrollbar) | Constant | Built-in scrollbar track class (`31`). |
| [`class_scrollbar_thumb`](#class_scrollbar_thumb) | Constant | Built-in scrollbar draggable thumb class (`32`). |
| [`class_slider`](#class_slider) | Constant | Built-in slider root wrapper class (`17`). |
| [`class_slider_thumb`](#class_slider_thumb) | Constant | Built-in slider draggable thumb class (`19`). |
| [`class_slider_track`](#class_slider_track) | Constant | Built-in slider background track class (`18`). |
| [`class_surface`](#class_surface) | Constant | Built-in neutral surface container class (`2`). |
| [`class_tab`](#class_tab) | Constant | Built-in tab header button class (`30`). |
| [`class_toggle`](#class_toggle) | Constant | Built-in toggle switch class (`15`). |
| [`class_tooltip`](#class_tooltip) | Constant | Built-in floating tooltip surface class (`26`). |
| [`class_user_base`](#class_user_base) | Constant | First ID reserved for user-defined or mod-defined style classes (`64`). |
| [`col`](#col) | Function | Open a vertical flex column container (`.layout = .col`). |
| [`color_transparent`](#color_transparent) | Constant | Fully transparent black color. |
| [`commands`](#commands) | Constant |  |
| [`custom`](#custom) | Function | Emit a custom backend draw leaf element and return its `ElementId`. |
| [`defaultDarkSheet`](#defaultdarksheet) | Function | Construct and compile the built-in dark theme `StyleSheet`. |
| [`defaultLightSheet`](#defaultlightsheet) | Function | Construct and compile the built-in light theme `StyleSheet`. |
| [`fit`](#fit) | Function | Unconstrained `.fit` axis size. |
| [`fitMax`](#fitmax) | Function | `.fit` axis size with a maximum logical pixel extent. |
| [`fitMin`](#fitmin) | Function | `.fit` axis size with a minimum logical pixel extent. |
| [`fitRange`](#fitrange) | Function | `.fit` axis size with explicit `[min_v, max_v]` bounds. |
| [`fixed`](#fixed) | Function | Exact logical pixel `.fixed` axis size. |
| [`fixed2`](#fixed2) | Function | Exact fixed `(w, h)` sizing in logical pixels. |
| [`floating`](#floating) | Function | Open a detached z-ordered floating root container. |
| [`floatingBox`](#floatingbox) | Function | Open a detached z-ordered floating container with full `BoxDesc` styling and return its `Interaction`. |
| [`floorUtf8Boundary`](#floorutf8boundary) | Function | Return the largest valid UTF-8 codepoint boundary `<= max_bytes` inside `s`. |
| [`flow`](#flow) | Function | Open a rich BiDi inline formatting container (`.layout = .inline_flow`). |
| [`grow`](#grow) | Function | Standard `.grow` axis size with weight `1.0`. |
| [`grow2`](#grow2) | Function | Grow along both axes (`width = grow`, `height = grow`). |
| [`growH`](#growh) | Function | Fit width while growing vertically (`width = fit`, `height = grow`). |
| [`growRange`](#growrange) | Function | `.grow` axis size with explicit `[min_v, max_v]` bounds. |
| [`growW`](#groww) | Function | Grow horizontally while fitting height (`width = grow`, `height = fit`). |
| [`growWeight`](#growweight) | Function | Weighted `.grow` axis size. |
| [`hex`](#hex) | Function | Construct an opaque `Color` from a packed `0xRRGGBB` integer. |
| [`hexAlpha`](#hexalpha) | Function | Construct an RGBA `Color` from a packed `0xRRGGBB` integer and normalized alpha. |
| [`hitTestSingleLineX`](#hittestsinglelinex) | Function | Map a visual X coordinate (relative to line left edge) to the nearest logical UTF-8 byte offset. |
| [`idScope`](#idscope) | Function | Run `body` inside a keyed hierarchical `ElementId` scope (ideal for dynamic loops). |
| [`idScopeStr`](#idscopestr) | Function | Run `body` inside a UTF-8 string-keyed hierarchical `ElementId` scope. |
| [`image`](#image) | Function | Emit a textured image leaf element and return its `ElementId`. |
| [`inline`](#inline) | Constant |  |
| [`inlineBox`](#inlinebox) | Function | Open an inline-block widget container inside an `.inline_flow` paragraph. |
| [`input`](#input) | Constant |  |
| [`key_a`](#key_a) | Constant | Letter `A` key. |
| [`key_backspace`](#key_backspace) | Constant | Backspace key. |
| [`key_c`](#key_c) | Constant | Letter `C` key. |
| [`key_delete`](#key_delete) | Constant | Delete key. |
| [`key_down`](#key_down) | Constant | Down arrow key. |
| [`key_end`](#key_end) | Constant | End key. |
| [`key_enter`](#key_enter) | Constant | Enter / Return key. |
| [`key_escape`](#key_escape) | Constant | Escape key. |
| [`key_home`](#key_home) | Constant | Home key. |
| [`key_left`](#key_left) | Constant | Left arrow key. |
| [`key_page_down`](#key_page_down) | Constant | Page Down key. |
| [`key_page_up`](#key_page_up) | Constant | Page Up key. |
| [`key_right`](#key_right) | Constant | Right arrow key. |
| [`key_space`](#key_space) | Constant | Spacebar key. |
| [`key_tab`](#key_tab) | Constant | Tab key. |
| [`key_unknown`](#key_unknown) | Constant | Unknown keyboard key code. |
| [`key_up`](#key_up) | Constant | Up arrow key. |
| [`key_v`](#key_v) | Constant | Letter `V` key. |
| [`key_x`](#key_x) | Constant | Letter `X` key. |
| [`layout`](#layout) | Constant |  |
| [`layoutSingleLineUi`](#layoutsinglelineui) | Function | Shape and UAX #9 L1/L2-reorder a single-line UTF-8 string into `out` using the active `Ui` shaper and the caller's concrete `Alloc Ra`. |
| [`lineBreak`](#linebreak) | Function | Emit an explicit mandatory line break inside an `.inline_flow` container. |
| [`mouse_left`](#mouse_left) | Constant | Primary (left) mouse button. |
| [`mouse_middle`](#mouse_middle) | Constant | Middle mouse button. |
| [`mouse_right`](#mouse_right) | Constant | Secondary (right) mouse button. |
| [`moveCaretVisual`](#movecaretvisual) | Function | Move the caret one UAX #29 grapheme stop visually left or right across mixed LTR/RTL runs. |
| [`otLanguageFromBcp47`](#otlanguagefrombcp47) | Function | Re-exported BCP-47 to OpenType language tag helper. |
| [`otTag`](#ottag-1) | Function | Re-exported 4-byte OpenType tag constructor. |
| [`overrideClass`](#overrideclass) | Function | Run `body` with a temporary scoped `StylePatch` merged onto `class_id` (and optionally its descendants). |
| [`overrideClassTree`](#overrideclasstree) | Function | Run `body` with a temporary scoped `StylePatch` merged onto `class_id` and all classes inheriting from it. |
| [`pad`](#pad) | Function | Construct uniform padding on all four edges. |
| [`padLTRB`](#padltrb) | Function | Construct physical direction-invariant padding (`left`, `top`, `right`, `bottom`). |
| [`padLogical`](#padlogical) | Function | Construct logical direction-aware padding (`inline_start`, `block_start`, `inline_end`, `block_end`). |
| [`padXY`](#padxy) | Function | Construct symmetric horizontal (`x`) and vertical (`y`) padding. |
| [`percent`](#percent) | Function | Fractional `.percent` axis size (`0.0..=1.0`). |
| [`radiiAll`](#radiiall) | Function | Uniform corner radii across all four corners. |
| [`radii_zero`](#radii_zero) | Constant | Zero corner radii. |
| [`readState`](#readstate) | Function | Read a persisted fixed-size POD widget state struct `T` for `id`, returning `default_val` if absent. |
| [`rgb`](#rgb) | Function | Construct an opaque RGB `Color` from normalized `[0.0, 1.0]` components. |
| [`rgba`](#rgba) | Function | Construct an RGBA `Color` from normalized `[0.0, 1.0]` components. |
| [`row`](#row) | Function | Open a logical horizontal flex row container (`.layout = .row`). |
| [`scroll`](#scroll) | Function | Open a scrollable clip container and return its `Interaction` (including `scroll_offset` and `content_size`). |
| [`selectionRectsForRange`](#selectionrectsforrange) | Function | Compute coalesced (and naturally disjoint across mixed BiDi runs) selection highlight rects for `[lo_byte, hi_byte)`. |
| [`size_unbounded`](#size_unbounded) | Constant | Large finite upper bound sentinel for unconstrained layout sizing (avoids `Inf - Inf` NaN hazards). |
| [`sizing`](#sizing-1) | Function | Construct a `Sizing` pair from explicit `width` and `height` axis policies. |
| [`spacer`](#spacer) | Function | Emit a flexible empty spacer growing along both axes. |
| [`spacerFixed`](#spacerfixed) | Function | Emit a fixed-size empty spacer box (`px x px`). |
| [`span`](#span) | Function | Emit a styled inline span inside an `.inline_flow` container and return its `Interaction`. |
| [`state`](#state) | Constant |  |
| [`style`](#style) | Constant |  |
| [`text`](#text) | Function | Emit a text leaf or inline span and return its `ElementId`. |
| [`types`](#types) | Constant |  |
| [`ui_effect`](#ui_effect) | Constant |  |
| [`validateCommandStream`](#validatecommandstream) | Function | Verify that every `scissor_push` is balanced by a `scissor_pop` and all glyph ranges are in bounds. |
| [`withAlpha`](#withalpha) | Function | Return `c` with its alpha channel replaced by `a`. |
| [`withDirection`](#withdirection) | Function | Run `body` with an overridden inherited bidirectional `Direction` preference. |
| [`withLanguage`](#withlanguage) | Function | Run `body` with an overridden OpenType language tag (such as `otTag "JAN "` or `otLanguageFromBcp47 "zh-Hans"`). |
| [`withStyleSheet`](#withstylesheet) | Function | Run `body` with an alternate registered `StyleSheetId` active for the subtree. |
| [`withTextStyle`](#withtextstyle) | Function | Run `body` with an overridden inherited `TextStylePatch`. |
| [`writeState`](#writestate) | Function | Persist a fixed-size POD widget state struct `T` for `id` across frames. |

## Effects

### `TextShaper`

```tess
TextShaper = effect
```

Re-exported pluggable text shaping effect.

**Operations**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `fontMetrics` | `fun FontId, F32 -> FontMetrics` |  |
| `resolveFontRun` | `fun FontId, Script, OtTag, $R: Region, ptr R slice U8 -> FontRunSpan with [/mem/Read R]` |  |
| `shapeRun` | `fun ShapeRunRequest, $R: Region, ptr R slice U8, U32, $R1: Region, ptr R1 slice ShapedGlyph -> U32 with [/ctrl/Err, /mem/Read R, /mem/Read R1, /mem/Write R1]` |  |

### `Ui`

```tess
Ui = effect
```

Immediate-mode UI builder effect designed with flat, region-free operations for future Wasm32 mod parity.

**Operations**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `openBox` | `fun BoxDesc -> ElementId` | Open a container or visual box element and push it onto the active parent stack. |
| `closeBox` | `fun () -> ()` | Close the topmost open box element on the active parent stack. |
| `emitText` | `fun $R: Region, ptr R slice U8, SpanDesc -> ElementId with [/mem/Read R]` | Emit a standalone text leaf or inline span inside the current `.inline_flow` container. |
| `emitImage` | `fun ImageDesc -> ElementId` | Emit a textured image leaf element. |
| `emitCustom` | `fun CustomDesc -> ElementId` | Emit a backend-defined custom draw leaf element. |
| `emitLineBreak` | `fun () -> ()` | Emit an explicit mandatory line break inside the current `.inline_flow` container. |
| `pushIdScope` | `fun U64 -> ()` | Push a keyed scope onto the hierarchical `ElementId` stack (for dynamic loops). |
| `popIdScope` | `fun () -> ()` | Pop the topmost scope from the `ElementId` stack. |
| `pushDirection` | `fun Direction -> ()` | Push a bidirectional layout direction preference onto the direction stack. |
| `popDirection` | `fun () -> ()` | Pop the topmost direction preference from the direction stack. |
| `pushStyleSheet` | `fun StyleSheetId -> ()` | Push an active `StyleSheetId` for the enclosed subtree. |
| `popStyleSheet` | `fun () -> ()` | Pop the topmost `StyleSheetId` from the stylesheet stack. |
| `pushClassOverride` | `fun StyleClassId, StylePatch, Bool -> ()` | Push a scoped class override patch for the enclosed subtree. |
| `popClassOverride` | `fun () -> ()` | Pop the topmost scoped class override. |
| `pushTextStyle` | `fun TextStylePatch -> ()` | Push a sparse inherited `TextStylePatch` for the enclosed subtree. |
| `popTextStyle` | `fun () -> ()` | Pop the topmost inherited typography override. |
| `currentDirection` | `fun () -> Direction` | Query the active inherited `Direction` preference. |
| `currentTextStyle` | `fun () -> TextStyle` | Query the active inherited `TextStyle`. |
| `resolveClass` | `fun StyleClassId, StateFlags, StylePatch -> ResolvedStyle` | Resolve a style class with state flags and local overrides against the active `StyleSheet` and override stack. |
| `queryInteraction` | `fun ElementId -> Interaction` | Query previous-frame bounds and current-frame pointer/focus interaction for `id`. |
| `frameInput` | `fun () -> FrameInput` | Return a copy of the current frame's `FrameInput` snapshot. |
| `pointerMoved` | `fun () -> Bool` | Return `true` if the pointer moved since the previous frame. |
| `consumeEscape` | `fun ElementId -> Bool` | Consume an `Escape` press exclusively for the topmost dismissible overlay `owner_id`. |
| `setCursor` | `fun CursorShape -> ()` | Request a platform cursor shape hint for this frame. |
| `copyToClipboard` | `fun $R: Region, ptr R slice U8 -> () with [/mem/Read R]` | Request copying UTF-8 `text` to the host clipboard in `FrameOutput`. |
| `requestPaste` | `fun () -> ()` | Request host clipboard paste text on the next frame in `FrameOutput`. |
| `focusedId` | `fun () -> ElementId` | Return the currently focused `ElementId` (`ElementId.none` when unfocused). |
| `requestFocus` | `fun ElementId, Bool -> ()` | Programmatically move focus to `id` (`via_keyboard` controls keyboard focus-ring visibility). |
| `releaseFocus` | `fun () -> ()` | Programmatically clear keyboard focus. |
| `setScrollOffset` | `fun ElementId, F32, F32 -> ()` | Programmatically update persisted scroll offset `(sx, sy)` on scrollable container `id`. |
| `readStateRaw` | `fun ElementId, U64, $R: Region, ptr R slice U8 -> Bool with [/mem/Write R]` | Read raw bytes from persistent typed widget state slot `(id, type_hash)` into `dst`. |
| `writeStateRaw` | `fun ElementId, U64, $R: Region, ptr R slice U8 -> () with [/mem/Read R]` | Write raw bytes `src` into persistent typed widget state slot `(id, type_hash)`. |
| `fontMetrics` | `fun FontId, F32 -> FontMetrics` | Query scaled typographic vertical metrics for `(font_id, font_size)` via the active `TextShaper`. |
| `resolveFontRun` | `fun FontId, Script, OtTag, $R: Region, ptr R slice U8 -> FontRunSpan with [/mem/Read R]` | Resolve the maximal cluster-atomic prefix of `text` handled by one concrete `FontId`. |
| `shapeRun` | `fun ShapeRunRequest, $R: Region, ptr R slice U8, U32, $R1: Region, ptr R1 slice ShapedGlyph -> U32 with [/ctrl/Err, /mem/Read R, /mem/Read R1, /mem/Write R1]` | Shape `text` (whose byte offsets begin at `cluster_base`) into caller-owned `out` storage via the active `TextShaper`, returning the total glyph count produced. |

## Types

### `AlignItems`

```tess
AlignItems = AlignItems
```

Cross-axis alignment of children inside a flex container or flex line.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.start` | `0` | Align children to the cross-axis start edge. |
| `.center` | `1` | Center children along the cross axis. |
| `.end` | `2` | Align children to the cross-axis end edge. |
| `.stretch` | `3` | Stretch `.fit` children to fill the container or flex line cross extent. |
| `.baseline` | `4` | Align children along their shared typographic baseline. |

### `AttachPoint`

```tess
AttachPoint = AttachPoint
```

Anchor point on either a floating element or its attachment target.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.top_start` | `0` | Logical top-start corner (top-left in LTR, top-right in RTL). |
| `.top_center` | `1` | Top edge horizontal midpoint. |
| `.top_end` | `2` | Logical top-end corner (top-right in LTR, top-left in RTL). |
| `.center_start` | `3` | Vertical midpoint on the logical start edge. |
| `.center` | `4` | Exact geometric center. |
| `.center_end` | `5` | Vertical midpoint on the logical end edge. |
| `.bottom_start` | `6` | Logical bottom-start corner (bottom-left in LTR, bottom-right in RTL). |
| `.bottom_center` | `7` | Bottom edge horizontal midpoint. |
| `.bottom_end` | `8` | Logical bottom-end corner (bottom-right in LTR, bottom-left in RTL). |
| `.top_left` | `9` | Physical top-left corner (direction-invariant). |
| `.top_right` | `10` | Physical top-right corner (direction-invariant). |
| `.center_left` | `11` | Physical center-left midpoint (direction-invariant). |
| `.center_right` | `12` | Physical center-right midpoint (direction-invariant). |
| `.bottom_left` | `13` | Physical bottom-left corner (direction-invariant). |
| `.bottom_right` | `14` | Physical bottom-right corner (direction-invariant). |

### `AttachTarget`

```tess
AttachTarget = AttachTarget
```

Reference rectangle that a floating subtree attaches to.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.parent` | `()` | Attach relative to the enclosing parent box. |
| `.root` | `()` | Attach relative to the root viewport rectangle. |
| `.pointer` | `()` | Attach relative to the current pointer position. |
| `.element` | `ElementId` | Attach relative to another element identified by its `ElementId`. |

### `AxisSize`

```tess
AxisSize = AxisSize
```

Single-axis sizing strategy matching Clay's `FIT` / `GROW` / `FIXED` / `PERCENT` model.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.fit` | `SizeBounds` | Shrink-wrap to intrinsic child content clamped to `SizeBounds`. |
| `.grow` | `GrowAxis` | Expand to share available parent space weighted by `GrowAxis.weight`. |
| `.fixed` | `F32` | Exact logical pixel size. |
| `.percent` | `PercentAxis` | Fraction of the parent's inner extent (or attach target for floating roots). |

### `BoxDesc`

```tess
BoxDesc = BoxDesc
```

Configuration descriptor for opening a UI container or box element (`Ui.openBox`).

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.id` | `opt ptr 'Constant slice U8` | Optional static string label mixed into the parent ID scope. |
| `.id_raw` | `opt ElementId` | Optional explicit pre-hashed `ElementId` (takes precedence over `.id`). |
| `.id_index` | `U64` | Optional numeric discriminator mixed with `.id` for indexed siblings. |
| `.class` | `StyleClassId` | Single semantic style class from the active `StyleSheet` (`class_none` = structural wrapper). |
| `.style` | `StylePatch` | Highest-precedence local visual, spacing, and typography overrides. |
| `.sizing` | `Sizing` | Width and height axis sizing policies. |
| `.aspect_ratio` | `opt F32` | Optional fixed aspect ratio (`width / height`) resolving dependent `.fit` height in Pass 4. |
| `.layout` | `LayoutMode` | Child layout mode (`.row`, `.row_ltr`, `.row_rtl`, `.col`, `.inline_flow`). |
| `.wrap` | `Bool` | Enable multi-line flex wrapping for `.row*` containers. |
| `.justify` | `Justify` | Main-axis child distribution. |
| `.align_items` | `AlignItems` | Cross-axis child alignment. |
| `.align_content` | `Justify` | Cross-axis distribution of wrapped `FlexLine`s when `wrap = true`. |
| `.text_align` | `TextAlign` | Horizontal line alignment for `.inline_flow` paragraphs. |
| `.line_gap` | `F32` | Extra spacing between wrapped `LineBox`es in `.inline_flow` containers. |
| `.overflow_wrap` | `OverflowWrap` | Overflow wrapping fallback policy for `.inline_flow` paragraphs. |
| `.direction` | `opt Direction` | Optional explicit direction override for this subtree (`null` inherits parent direction). |
| `.clip` | `ClipDesc` | Clipping and scrolling flags. |
| `.floating` | `opt FloatingDesc` | Optional floating detachment descriptor. |
| `.interactive` | `Bool` | Mark this box as participating in pointer hit-testing (hover/click/capture). |
| `.focusable` | `Bool` | Mark this box as eligible for keyboard `Tab` focus cycling. |
| `.selected` | `Bool` | Explicit selected visual state flag for `StyleSheet` state variant resolution. |
| `.disabled` | `Bool` | Explicit disabled state flag (blocks interaction, focus, and applies `.disabled` variant). |
| `.cursor` | `opt CursorShape` | Optional cursor shape hint requested while hovered. |

### `CaretPos`

```tess
CaretPos = CaretPos
```

Result of querying the visual caret geometry for a logical UTF-8 byte offset.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.x` | `F32` | Horizontal X offset in logical pixels relative to line left edge. |
| `.is_rtl` | `Bool` | `true` when the caret lies inside an RTL visual run. |

### `ClipDesc`

```tess
ClipDesc = ClipDesc
```

Clipping and scroll configuration for a container box.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.clip_x` | `Bool` | Clip descendant rendering and hit-testing horizontally to this box's inner rect. |
| `.clip_y` | `Bool` | Clip descendant rendering and hit-testing vertically to this box's inner rect. |
| `.scroll_x` | `Bool` | Enable persistent horizontal scrolling (implies horizontal clipping). |
| `.scroll_y` | `Bool` | Enable persistent vertical scrolling (implies vertical clipping). |

### `CollisionMode`

```tess
CollisionMode = CollisionMode
```

Viewport overflow avoidance strategy for floating elements.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.none` | `0` | Place strictly at the requested anchor and offset without collision adjustment. |
| `.clamp` | `1` | Clamp the floating rect inside the viewport inset by `viewport_margin`. |
| `.flip_x` | `2` | Flip horizontal anchors when overflowing left/right if flipping improves visible area. |
| `.flip_y` | `3` | Flip vertical anchors when overflowing top/bottom if flipping improves visible area. |
| `.flip_and_clamp` | `4` | Try horizontal and vertical anchor flips first, then clamp into viewport bounds. |

### `Color`

```tess
Color = EdgeWidths
```

RGBA color array in `[0.0, 1.0]` channel order `[r, g, b, a]` (4-byte aligned for compact `opt Color`).

### `CornerRadii`

```tess
CornerRadii = EdgeWidths
```

Per-corner radii in `[top_left, top_right, bottom_right, bottom_left]` logical pixel order.

### `CursorShape`

```tess
CursorShape = CursorShape
```

Platform mouse cursor shape hint emitted in `FrameOutput`.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.default` | `0` | Standard arrow pointer. |
| `.pointer` | `1` | Interactive hand/link pointer. |
| `.text` | `2` | Text I-beam selection cursor. |
| `.resize_ew` | `3` | Horizontal resize cursor. |
| `.resize_ns` | `4` | Vertical resize cursor. |
| `.grab` | `5` | Open-hand grab cursor. |
| `.grabbing` | `6` | Closed-hand active drag cursor. |
| `.not_allowed` | `7` | Disabled / forbidden cursor. |

### `CustomCmd`

```tess
CustomCmd = CustomCmd
```

Application-defined custom backend draw command.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.bounds` | `Rect` | Screen-space bounding rectangle in logical pixels. |
| `.tag` | `U32` | Application-defined discriminator tag. |
| `.user_data` | `U64` | Opaque application payload word. |

### `CustomDesc`

```tess
CustomDesc = CustomDesc
```

Descriptor for emitting a backend-defined custom draw command (`Ui.emitCustom`).

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.id` | `opt ptr 'Constant slice U8` | Optional static string label. |
| `.id_raw` | `opt ElementId` | Optional explicit pre-hashed `ElementId`. |
| `.sizing` | `Sizing` | Sizing policy for the custom viewport box. |
| `.tag` | `U32` | Application-defined command discriminator tag. |
| `.user_data` | `U64` | Opaque application payload word. |

### `Direction`

```tess
Direction = Direction
```

Re-exported bidirectional layout direction preference.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.ltr` | `0` |  |
| `.rtl` | `1` |  |
| `.auto` | `2` |  |

### `EdgeInsets`

```tess
EdgeInsets = newtype struct { .inline_start: F32 = 0.0, .inline_end: F32 = 0.0, .block_start: F32 = 0.0, .block_end: F32 = 0.0, .is_physical: Bool = false }
```

Direction-aware edge padding supporting both logical (`inline_start`/`inline_end`) and physical insets.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.inline_start` | `F32` | Logical inline-start inset (or physical left when `is_physical` is `true`). |
| `.inline_end` | `F32` | Logical inline-end inset (or physical right when `is_physical` is `true`). |
| `.block_start` | `F32` | Block-start (top) inset. |
| `.block_end` | `F32` | Block-end (bottom) inset. |
| `.is_physical` | `Bool` | When `true`, `inline_start`/`inline_end` stay physical left/right under RTL. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `zero` | `EdgeInsets` | Zero edge insets. |
| `resolvePhysical` | `fun self: EdgeInsets, dir: ResolvedDirection -> PhysicalInsets` | Resolve these insets to physical `(left, top, right, bottom)` for reading direction `dir`. |
| `horizontal` | `fun self: EdgeInsets -> F32` | Return total horizontal padding (`inline_start + inline_end`). |
| `vertical` | `fun self: EdgeInsets -> F32` | Return total vertical padding (`block_start + block_end`). |

### `EdgeWidths`

```tess
EdgeWidths = EdgeWidths
```

Per-edge border thicknesses in `[left, top, right, bottom]` logical pixel order.

### `ElementId`

```tess
ElementId = newtype U64
```

Hierarchical 64-bit stable identifier for UI elements across frames.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `none` | `ElementId` | Empty invalid element identifier (`0`). |
| `fromRaw` | `fun v: U64 -> ElementId` | Wrap a raw 64-bit integer as an `ElementId`. |
| `raw` | `fun self: ElementId -> U64` | Return the underlying 64-bit identifier value. |
| `isValid` | `fun self: ElementId -> Bool` | Return `true` when this identifier is non-zero. |
| `global` | `fun $R: Region, label: ptr R slice U8 -> ElementId with [/mem/Read R]` | Hash a UTF-8 byte slice into a standalone global `ElementId`. |
| `mixOrdinal` | `fun parent: ElementId, ordinal: U32 -> ElementId` | Mix a child ordinal into a parent `ElementId`. |
| `mixLabel` | `fun parent: ElementId, $R: Region, label: ptr R slice U8, index: U64 -> ElementId with [/mem/Read R]` | Mix a UTF-8 label and optional index into a parent `ElementId`. |
| `mixKey` | `fun parent: ElementId, key: U64 -> ElementId` | Mix an arbitrary 64-bit key into a parent `ElementId` (used by `idScope`). |
| `fromSourceLoc` | `fun loc: struct { .file: ptr 'Constant slice U8, .module: ptr 'Constant slice U8, .fn_name: ptr 'Constant slice U8, .line: U32, .column: U32, .byte_offset: U32 } -> ElementId` | Derive a deterministic `ElementId` from a compile-time `/comptime/SourceLoc`. |
| `here` | `fun $loc: struct { .file: ptr 'Constant slice U8, .module: ptr 'Constant slice U8, .fn_name: ptr 'Constant slice U8, .line: U32, .column: U32, .byte_offset: U32 } -> ElementId` | Derive a deterministic `ElementId` from the caller's compile-time source location. |

### `FloatingClip`

```tess
FloatingClip = FloatingClip
```

Clipping boundary applied to a floating subtree.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.none` | `0` | Do not inherit parent scroll clipping (float freely over the viewport). |
| `.attached_parent` | `1` | Clip the floating subtree to its attached parent's active clip rectangle. |

### `FloatingDesc`

```tess
FloatingDesc = FloatingDesc
```

Configuration detaching an element into an independent z-ordered floating subtree.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.attach_to` | `AttachTarget` | Target rectangle this floating root attaches to. |
| `.element_anchor` | `AttachPoint` | Point on the floating element aligned to `target_anchor`. |
| `.target_anchor` | `AttachPoint` | Point on the target rectangle aligned to `element_anchor`. |
| `.offset` | `vec 2 F32` | Additional logical pixel offset applied after anchor alignment. |
| `.expand` | `vec 2 F32` | Symmetric inflation applied to the target rectangle before anchoring. |
| `.z_index` | `I16` | Painter and hit-test stacking layer (higher values draw and hit-test above lower values). |
| `.clip_to` | `FloatingClip` | Optional clip inheritance mode. |
| `.pointer_mode` | `PointerMode` | Pointer capture or passthrough behavior. |
| `.collision` | `CollisionMode` | Viewport collision flip/clamp behavior. |
| `.viewport_margin` | `F32` | Minimum clearance from viewport edges during collision resolution. |
| `.modal` | `Bool` | When `true`, traps keyboard focus inside this subtree and captures clicks outside it. |
| `.backdrop_color` | `opt EdgeWidths` | Optional full-viewport backdrop tint emitted beneath a modal floating root. |

### `FontId`

```tess
FontId = newtype U32
```

Re-exported registered font identifier.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `default` | `/op/convert @0.0 0` |  |
| `raw` | `fun self: @1.0 -> U32` |  |

### `FontMetrics`

```tess
FontMetrics = FontMetrics
```

Re-exported scaled vertical font metrics.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.units_per_em` | `U16` |  |
| `.ascent` | `F32` |  |
| `.descent` | `F32` |  |
| `.line_gap` | `F32` |  |
| `.x_height` | `F32` |  |
| `.cap_height` | `F32` |  |
| `.underline_pos` | `F32` |  |
| `.underline_thickness` | `F32` |  |

### `FontRunSpan`

```tess
FontRunSpan = FontRunSpan
```

Re-exported resolved font-fallback run span.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.font_id` | `FontId` |  |
| `.byte_len` | `U32` |  |

### `FrameInput`

```tess
FrameInput = newtype struct { .viewport_w: F32 = 800.0, .viewport_h: F32 = 600.0, .scale_factor: F32 = 1.0, .dt: F32 = 0.0166667, .pointer_x: F32 = -1.0, .pointer_y: F32 = -1.0, .pointer_in_window: Bool = true, .mouse_down: U8 = 0, .mouse_pressed: U8 = 0, .mouse_released: U8 = 0, .scroll_dx: F32 = 0.0, .scroll_dy: F32 = 0.0, .modifiers: Modifiers = /op/convert Modifiers 0, .key_events: array 32 KeyEvent = /op/repeat (array 32 KeyEvent) (array 1 KeyEvent [KeyEvent { .key: 0, .pressed: true, .repeat: false, .mods: /op/convert Modifiers 0 }]) 32, .key_event_count: U8 = 0, .chars: array 32 U32 = /op/repeat (array 32 U32) (array 1 U32 [/op/convert U32 0]) 32, .char_count: U8 = 0, .paste_text: array 1024 U8 = /op/repeat (array 1024 U8) (array 1 U8 [/op/convert U8 0]) 1024, .paste_len: U16 = 0 }
```

Per-frame input snapshot supplied to `UiContext.beginFrame` (zero-allocation, fixed capacity).

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.viewport_w` | `F32` | Viewport width in logical pixels. |
| `.viewport_h` | `F32` | Viewport height in logical pixels. |
| `.scale_factor` | `F32` | Physical-to-logical DPI scale factor (`1.0` at standard DPI). |
| `.dt` | `F32` | Frame delta time in seconds. |
| `.pointer_x` | `F32` | Pointer X coordinate in logical viewport pixels. |
| `.pointer_y` | `F32` | Pointer Y coordinate in logical viewport pixels. |
| `.pointer_in_window` | `Bool` | `true` when the pointer is inside the window surface. |
| `.mouse_down` | `U8` | Bitmask of currently held mouse buttons (`1 << button`). |
| `.mouse_pressed` | `U8` | Bitmask of mouse buttons pressed on this frame. |
| `.mouse_released` | `U8` | Bitmask of mouse buttons released on this frame. |
| `.scroll_dx` | `F32` | Horizontal scroll wheel delta in logical pixels. |
| `.scroll_dy` | `F32` | Vertical scroll wheel delta in logical pixels (positive scrolls content downward). |
| `.modifiers` | `Modifiers` | Active keyboard modifiers for the frame. |
| `.key_events` | `array 32 KeyEvent` | Queued discrete keyboard events for this frame. |
| `.key_event_count` | `U8` | Number of populated entries in `key_events`. |
| `.chars` | `array 32 U32` | Queued typed UTF-32 Unicode scalar values for this frame. |
| `.char_count` | `U8` | Number of populated entries in `chars`. |
| `.paste_text` | `array 1024 U8` | Optional incoming UTF-8 clipboard text supplied in response to paste. |
| `.paste_len` | `U16` | Byte length of `paste_text`. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun w: F32, h: F32 -> FrameInput` | Construct a default `FrameInput` for a `(w, h)` logical viewport. |
| `nextFrame` | `fun $R: Region, self: ptr R FrameInput, dt: F32 -> () with [/mem/Read R, /mem/Write R]` | Reset transient per-frame edge flags and queues while preserving pointer and held buttons. |
| `setPointer` | `fun $R: Region, self: ptr R FrameInput, x: F32, y: F32 -> () with [/mem/Read R, /mem/Write R]` | Move the pointer to `(x, y)` in logical pixels. |
| `pressMouse` | `fun $R: Region, self: ptr R FrameInput, btn: U8 -> () with [/mem/Read R, /mem/Write R]` | Record a mouse button press transition for `btn`. |
| `releaseMouse` | `fun $R: Region, self: ptr R FrameInput, btn: U8 -> () with [/mem/Read R, /mem/Write R]` | Record a mouse button release transition for `btn`. |
| `isMouseDown` | `fun $R: Region, self: ptr R FrameInput, btn: U8 -> Bool with [/mem/Read R]` | Return `true` while mouse button `btn` is held. |
| `isMousePressed` | `fun $R: Region, self: ptr R FrameInput, btn: U8 -> Bool with [/mem/Read R]` | Return `true` when mouse button `btn` was pressed on this frame. |
| `isMouseReleased` | `fun $R: Region, self: ptr R FrameInput, btn: U8 -> Bool with [/mem/Read R]` | Return `true` when mouse button `btn` was released on this frame. |
| `pushKey` | `fun $R: Region, self: ptr R FrameInput, key: U16, pressed: Bool, repeat: Bool, mods: Modifiers -> () with [/mem/Read R, /mem/Write R]` | Append a keyboard press or release event. |
| `pushChar` | `fun $R: Region, self: ptr R FrameInput, cp: U32 -> () with [/mem/Read R, /mem/Write R]` | Append a typed UTF-32 Unicode scalar value. |
| `pushUtf8Chars` | `fun $R: Region, self: ptr R FrameInput, $Rs: Region, s: ptr Rs slice U8 -> () with [/mem/Read R, /mem/Write R, /mem/Read Rs]` | Decode a UTF-8 string and enqueue each codepoint as a typed character. |
| `setPasteText` | `fun $R: Region, self: ptr R FrameInput, $Rs: Region, s: ptr Rs slice U8 -> () with [/mem/Read R, /mem/Write R, /mem/Read Rs]` | Populate incoming clipboard paste bytes for this frame (preserving valid UTF-8 boundaries). |
| `keyPressed` | `fun $R: Region, self: ptr R FrameInput, key: U16 -> Bool with [/mem/Read R]` | Return `true` if `key` had a non-repeat press event without `Ctrl`/`Alt` modifiers. |
| `keyPressedRepeat` | `fun $R: Region, self: ptr R FrameInput, key: U16 -> Bool with [/mem/Read R]` | Return `true` if `key` had a press or OS key-repeat event without `Ctrl`/`Alt` modifiers. |
| `keyChord` | `fun $R: Region, self: ptr R FrameInput, key: U16, want_ctrl: Bool, want_shift: Bool -> Bool with [/mem/Read R]` | Return `true` if `key` had a press or repeat event with exact `want_ctrl` and `want_shift` modifiers. |
| `keyPressedShift` | `fun $R: Region, self: ptr R FrameInput, key: U16, want_shift: Bool -> Bool with [/mem/Read R]` | Return `true` if `key` was pressed with Shift held (or unheld when `want_shift` is `false`), excluding `Ctrl`/`Alt`. |

### `FrameOutput`

```tess
FrameOutput = newtype struct { .cursor_shape: CursorShape = .default, .want_capture_pointer: Bool = false, .want_capture_keyboard: Bool = false, .clipboard_copy: array 1024 U8 = /op/repeat (array 1024 U8) (array 1 U8 [/op/convert U8 0]) 1024, .clipboard_copy_len: U16 = 0, .request_clipboard_paste: Bool = false, .focused_id: ElementId = /op/convert ElementId 0, .hovered_id: ElementId = /op/convert ElementId 0 }
```

Per-frame host output hints produced by Slate (`cursor_shape`, capture flags, clipboard).

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.cursor_shape` | `CursorShape` | Requested platform cursor shape for this frame. |
| `.want_capture_pointer` | `Bool` | `true` when the pointer is over an interactive UI element or active drag/modal. |
| `.want_capture_keyboard` | `Bool` | `true` when a UI element currently holds keyboard focus. |
| `.clipboard_copy` | `array 1024 U8` | Outgoing UTF-8 text requested for copying to the system clipboard. |
| `.clipboard_copy_len` | `U16` | Byte length of `clipboard_copy` (`0` when no copy was requested this frame). |
| `.request_clipboard_paste` | `Bool` | `true` when the focused widget requested clipboard paste text. |
| `.focused_id` | `ElementId` | Currently focused element identifier (`ElementId.none` when unfocused). |
| `.hovered_id` | `ElementId` | Topmost hovered interactive element identifier (`ElementId.none` when none). |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `FrameOutput` | Reset per-frame output hints at the start of a new frame. |
| `setClipboardCopy` | `fun $R: Region, self: ptr R FrameOutput, $Rs: Region, s: ptr Rs slice U8 -> () with [/mem/Read R, /mem/Write R, /mem/Read Rs]` | Record UTF-8 text to be copied to the host clipboard (preserving valid UTF-8 boundaries). |
| `clipboardCopySlice` | `fun $R: Region, self: ptr R FrameOutput -> ptr R slice U8 with [/mem/Read R]` | Return the slice of outgoing clipboard copy bytes. |

### `GlyphFlags`

```tess
GlyphFlags = newtype U8
```

Re-exported shaped glyph safety flags.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `none` | `/op/convert @0.0 0` |  |
| `unsafe_to_break` | `1` |  |
| `unsafe_to_concat` | `2` |  |
| `isUnsafeToBreak` | `fun self: @1.0 -> Bool` |  |
| `withFlag` | `fun self: @1.0, flag: U8 -> @1.0` |  |
| `raw` | `fun self: @1.0 -> U8` |  |

### `GlyphRunCmd`

```tess
GlyphRunCmd = GlyphRunCmd
```

Pre-shaped visual left-to-right glyph run referencing `FrameArena.shaped_glyphs`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.origin` | `vec 2 F32` | Visual baseline origin `(x, baseline_y)` in logical pixels. |
| `.clip_bounds` | `Rect` | Visual bounding box of this glyph run in logical pixels. |
| `.color` | `EdgeWidths` | Foreground glyph RGBA color. |
| `.font_id` | `FontId` | Registered font face identifier. |
| `.font_size` | `F32` | Target font size in logical pixels. |
| `.glyph_offset` | `U32` | Starting index into the frame's `ShapedGlyph` slice. |
| `.glyph_count` | `U32` | Number of shaped glyphs in this visual run. |
| `.underline` | `Bool` | Draw underline decoration beneath this run. |
| `.strikethrough` | `Bool` | Draw strikethrough decoration across this run. |

### `GrowAxis`

```tess
GrowAxis = GrowAxis
```

Flexible `.grow` axis configuration with optional bounds and distribution weight.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.bounds` | `SizeBounds` | Minimum and maximum bounds clamping the resolved extent. |
| `.weight` | `F32` | Relative share of surplus main-axis space compared to sibling `.grow` nodes. |

### `HitEntry`

```tess
HitEntry = HitEntry
```

Z-ordered hit-test record emitted in Pass 6 and queried on the following frame.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.id` | `ElementId` | Element identifier receiving hover/click/scroll hits. |
| `.rect` | `Rect` | Screen-space bounding rectangle of this element or visual inline fragment. |
| `.clip_rect` | `Rect` | Active clip rectangle intersecting `rect` for hit-test validity. |
| `.layer` | `U32` | Owning root index (`0` = normal flow, `> 0` = z-sorted floating layer rank). |
| `.floating_root_id` | `ElementId` | Owning floating root's `ElementId` (`ElementId.none` for normal flow). |
| `.pointer_mode` | `PointerMode` | Pointer routing mode of the owning layer (`.capture` vs `.passthrough`). |
| `.is_modal_backdrop` | `Bool` | `true` when this entry represents a full-viewport modal backdrop catcher. |
| `.interactive` | `Bool` | `true` when this entry is interactive (receives hover/click). |
| `.disabled` | `Bool` | `true` when this entry is disabled (blocks lower hover and emits cursor hints without activating). |
| `.focusable` | `Bool` | `true` when clicking this entry should transfer keyboard focus to `id`. |
| `.is_scroll` | `Bool` | `true` when this entry represents a scrollable container. |
| `.scroll_x` | `Bool` | `true` when horizontal wheel scrolling is enabled. |
| `.scroll_y` | `Bool` | `true` when vertical wheel scrolling is enabled. |

### `ImageCmd`

```tess
ImageCmd = ImageCmd
```

Textured quad draw command with optional corner rounding.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.bounds` | `Rect` | Screen-space bounding rectangle in logical pixels. |
| `.uv` | `vec 4 F32` | Normalized UV sub-rectangle `[u0, v0, u1, v1]`. |
| `.tint` | `EdgeWidths` | Multiplicative RGBA tint. |
| `.corner_radii` | `EdgeWidths` | Per-corner rounding radii `[tl, tr, br, bl]`. |
| `.texture_id` | `U32` | Backend-defined texture handle. |

### `ImageDesc`

```tess
ImageDesc = ImageDesc
```

Descriptor for emitting a textured image element (`Ui.emitImage`).

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.id` | `opt ptr 'Constant slice U8` | Optional static string label. |
| `.id_raw` | `opt ElementId` | Optional explicit pre-hashed `ElementId`. |
| `.sizing` | `Sizing` | Sizing policy for the image box. |
| `.aspect_ratio` | `opt F32` | Optional aspect ratio constraint (`width / height`). |
| `.uv` | `vec 4 F32` | Normalized UV sub-rectangle `[u0, v0, u1, v1]`. |
| `.tint` | `EdgeWidths` | Multiplicative RGBA tint. |
| `.corner_radii` | `EdgeWidths` | Corner rounding radii. |
| `.texture_id` | `U32` | Backend-defined texture handle (`0` = default white/atlas). |

### `InlineBidiMode`

```tess
InlineBidiMode = InlineBidiMode
```

Explicit directional isolation or override applied to an inline text span.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.normal` | `0` | Participate directly in the enclosing paragraph BiDi stream. |
| `.isolate` | `1` | Wrap the span in `FSI`..`PDI` so internal directionality does not leak out. |
| `.ltr_override` | `2` | Force left-to-right ordering via `LRI`+`LRO`..`PDF`+`PDI`. |
| `.rtl_override` | `3` | Force right-to-left ordering via `RLI`+`RLO`..`PDF`+`PDI`. |

### `Interaction`

```tess
Interaction = Interaction
```

Previous-frame layout and interaction query result returned for an element.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.id` | `ElementId` | Resolved hierarchical `ElementId` of this element. |
| `.rect` | `Rect` | Resolved screen-space bounding box from the previous frame. |
| `.clip_rect` | `Rect` | Active clip rectangle from the previous frame. |
| `.hovered` | `Bool` | `true` when the pointer hovered this element on the current frame. |
| `.pressed` | `Bool` | `true` while the primary button is held on this element (pointer-captured). |
| `.clicked` | `Bool` | `true` on the frame a click completed on this element (or keyboard activation occurred). |
| `.released` | `Bool` | `true` on the frame the primary button was released after pressing this element. |
| `.dragging` | `Bool` | `true` while this element holds active pointer capture across frames. |
| `.focused` | `Bool` | `true` when this element currently owns keyboard focus. |
| `.focus_via_keyboard` | `Bool` | `true` when focus was acquired via keyboard navigation (`Tab`/`Shift+Tab`). |
| `.outside_clicked` | `Bool` | `true` when a primary mouse press occurred outside this floating root (for dismissal). |
| `.scroll_offset` | `vec 2 F32` | Current persisted scroll offset `(scroll_x, scroll_y)` in logical pixels. |
| `.content_size` | `vec 2 F32` | Previous-frame total scrollable content dimensions `(content_w, content_h)`. |

### `Justify`

```tess
Justify = Justify
```

Main-axis distribution of children inside a flex container.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.start` | `0` | Pack children toward the logical start edge. |
| `.center` | `1` | Center children along the main axis. |
| `.end` | `2` | Pack children toward the logical end edge. |
| `.space_between` | `3` | Distribute free space evenly between children. |
| `.space_around` | `4` | Distribute free space around each child (half-size edge margins). |
| `.space_evenly` | `5` | Distribute free space equally between edges and children. |

### `KeyCode`

```tess
KeyCode = U16
```

Portable keyboard key identifier aligned with `/grout/window` key codes.

### `KeyEvent`

```tess
KeyEvent = KeyEvent
```

Single discrete keyboard transition event queued for the current frame.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.key` | `U16` | Portable key identifier. |
| `.pressed` | `Bool` | `true` for key-down or key-repeat; `false` for key-up. |
| `.repeat` | `Bool` | `true` when generated by OS key-repeat while held. |
| `.mods` | `Modifiers` | Modifier flags active when this event fired. |

### `LayoutMode`

```tess
LayoutMode = LayoutMode
```

Container child layout algorithm selector.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.row` | `0` | Logical horizontal flex row (left-to-right under LTR, right-to-left under RTL). |
| `.row_ltr` | `1` | Direction-invariant physical left-to-right flex row. |
| `.row_rtl` | `2` | Direction-invariant physical right-to-left flex row. |
| `.col` | `3` | Vertical flex column (top-to-bottom). |
| `.inline_flow` | `4` | Rich BiDi inline formatting context mixing styled text spans and `U+FFFC` inline-blocks. |

### `Modifiers`

```tess
Modifiers = newtype U8
```

Keyboard modifier bitflags (`shift`, `ctrl`, `alt`, `super`).

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `none` | `Modifiers` | No active modifiers. |
| `bit_shift` | `U8` | Shift modifier bit. |
| `bit_ctrl` | `U8` | Control modifier bit. |
| `bit_alt` | `U8` | Alt / Option modifier bit. |
| `bit_super` | `U8` | Super / Command / Meta modifier bit. |
| `has` | `fun self: Modifiers, bit: U8 -> Bool` | Return `true` when `bit` is active. |
| `withBit` | `fun self: Modifiers, bit: U8 -> Modifiers` | Return a new `Modifiers` value with `bit` set. |
| `shift` | `fun self: Modifiers -> Bool` | Return `true` when Shift is held. |
| `ctrl` | `fun self: Modifiers -> Bool` | Return `true` when Control or Super is held (primary command shortcut modifier). |
| `alt` | `fun self: Modifiers -> Bool` | Return `true` when Alt is held. |

### `MouseButton`

```tess
MouseButton = U8
```

Portable mouse button identifier (`0` = left, `1` = right, `2` = middle).

### `OtTag`

```tess
OtTag = newtype U32
```

Re-exported 4-byte OpenType tag.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `none` | `/op/convert @0.0 0` |  |
| `fromBytes` | `fun b0: U8, b1: U8, b2: U8, b3: U8 -> @1.0` |  |
| `fromSlice` | `fun $R: Region, s: ptr R slice U8 -> @1.0 with [/mem/Read R]` |  |
| `raw` | `fun self: @1.0 -> U32` |  |

### `OverflowWrap`

```tess
OverflowWrap = OverflowWrap
```

Line-breaking fallback policy when a single unbreakable segment exceeds container width.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.normal` | `0` | Allow unbreakable words to overflow the line width cleanly. |
| `.break_word` | `1` | Split oversized unbreakable segments at cluster boundaries to stay within width. |

### `PercentAxis`

```tess
PercentAxis = PercentAxis
```

Proportional `.percent` axis configuration resolving against the parent's inner extent.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.fraction` | `F32` | Fraction of the parent's inner extent (`0.0..=1.0`). |
| `.bounds` | `SizeBounds` | Minimum and maximum bounds clamping the resolved extent. |

### `PhysicalInsets`

```tess
PhysicalInsets = PhysicalInsets
```

Resolved physical edge padding in `[left, top, right, bottom]` logical pixels.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.left` | `F32` | Physical left inset. |
| `.top` | `F32` | Physical top inset. |
| `.right` | `F32` | Physical right inset. |
| `.bottom` | `F32` | Physical bottom inset. |

### `PointerMode`

```tess
PointerMode = PointerMode
```

Pointer event routing policy for floating roots.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.capture` | `0` | Block hover and click events from reaching lower z-layers behind this floating root. |
| `.passthrough` | `1` | Allow pointer events to pass through to lower z-layers (ideal for passive tooltips). |

### `Rect`

```tess
Rect = newtype struct { .x: F32 = 0.0, .y: F32 = 0.0, .w: F32 = 0.0, .h: F32 = 0.0 }
```

Axis-aligned 2D rectangle in logical pixels.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.x` | `F32` | Left edge coordinate in logical pixels. |
| `.y` | `F32` | Top edge coordinate in logical pixels. |
| `.w` | `F32` | Horizontal extent in logical pixels. |
| `.h` | `F32` | Vertical extent in logical pixels. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `zero` | `Rect` | Empty zero-origin rectangle. |
| `make` | `fun x: F32, y: F32, w: F32, h: F32 -> Rect` | Construct a rectangle from `(x, y, w, h)`. |
| `right` | `fun self: Rect -> F32` | Return the right edge coordinate (`x + w`). |
| `bottom` | `fun self: Rect -> F32` | Return the bottom edge coordinate (`y + h`). |
| `centerX` | `fun self: Rect -> F32` | Return the horizontal center coordinate. |
| `centerY` | `fun self: Rect -> F32` | Return the vertical center coordinate. |
| `isEmpty` | `fun self: Rect -> Bool` | Return `true` when either dimension is non-positive. |
| `area` | `fun self: Rect -> F32` | Return the area of this rectangle (`0.0` when empty). |
| `contains` | `fun self: Rect, px: F32, py: F32 -> Bool` | Return `true` when `(px, py)` lies inside `[x, x + w) x [y, y + h)`. |
| `intersect` | `fun self: Rect, other: Rect -> Rect` | Return the intersection of two rectangles (empty if disjoint). |
| `expand` | `fun self: Rect, ex: F32, ey: F32 -> Rect` | Inflate this rectangle symmetrically by `(ex, ey)`. |
| `inset` | `fun self: Rect, left: F32, top: F32, right_m: F32, bottom_m: F32 -> Rect` | Inset this rectangle by physical `(left, top, right, bottom)` margins. |
| `snapToPixel` | `fun self: Rect, scale_factor: F32 -> Rect` | Snap rectangle edges to physical device pixels given `scale_factor`. |

### `RectCmd`

```tess
RectCmd = RectCmd
```

Rounded rectangle, border, and soft drop-shadow draw command.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.bounds` | `Rect` | Screen-space bounding rectangle in logical pixels. |
| `.fill` | `EdgeWidths` | Background fill RGBA color. |
| `.border_color` | `EdgeWidths` | Border stroke RGBA color. |
| `.border_widths` | `EdgeWidths` | Per-edge border thicknesses `[left, top, right, bottom]`. |
| `.corner_radii` | `EdgeWidths` | Per-corner rounding radii `[tl, tr, br, bl]`. |
| `.shadow_color` | `EdgeWidths` | Drop shadow RGBA color. |
| `.shadow_offset` | `vec 2 F32` | Drop shadow `(dx, dy)` offset in logical pixels. |
| `.shadow_blur` | `F32` | Drop shadow SDF blur radius in logical pixels. |

### `RenderCommand`

```tess
RenderCommand = RenderCommand
```

Tagged union of all painter-ordered UI rendering commands emitted by Pass 6.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.rect` | `RectCmd` | Draw a solid, rounded, bordered, or shadowed rectangle. |
| `.image` | `ImageCmd` | Draw a textured image quad. |
| `.glyph_run` | `GlyphRunCmd` | Draw a pre-shaped visual left-to-right glyph run. |
| `.scissor_push` | `Rect` | Push a hardware scissor clip rectangle onto the renderer clip stack. |
| `.scissor_pop` | `()` | Pop the topmost scissor clip rectangle from the renderer clip stack. |
| `.custom` | `CustomCmd` | Dispatch a custom backend draw payload. |

### `ResolvedClass`

```tess
ResolvedClass = ResolvedClass
```

Pre-flattened O(1) lookup record compiled from a `StyleClassSpec` inheritance chain.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.defined` | `Bool` | `true` when this slot holds a compiled class definition. |
| `.parent` | `opt StyleClassId` | Direct parent class (retained for scoped `overrideClass` inheritance queries). |
| `.base` | `StylePatch` | Pre-flattened base patch (`root -> ... -> class`). |
| `.hovered` | `StylePatch` | Pre-flattened hovered variant patch. |
| `.focused` | `StylePatch` | Pre-flattened focused variant patch. |
| `.pressed` | `StylePatch` | Pre-flattened pressed variant patch. |
| `.selected` | `StylePatch` | Pre-flattened selected variant patch. |
| `.disabled` | `StylePatch` | Pre-flattened disabled variant patch. |

### `ResolvedDirection`

```tess
ResolvedDirection = ResolvedDirection
```

Re-exported concrete resolved reading direction.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.ltr` | `0` |  |
| `.rtl` | `1` |  |

### `ResolvedStyle`

```tess
ResolvedStyle = ResolvedStyle
```

Fully resolved concrete style for a single UI element after class, variant, inheritance, and local merge.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.padding` | `EdgeInsets` | Resolved inner padding. |
| `.gap` | `F32` | Resolved main-axis child gap. |
| `.cross_gap` | `F32` | Resolved cross-axis flex-wrap gap. |
| `.bg` | `EdgeWidths` | Resolved background fill color (with opacity applied). |
| `.border_color` | `EdgeWidths` | Resolved border stroke color (with opacity applied). |
| `.border_widths` | `EdgeWidths` | Resolved border thicknesses. |
| `.corner_radii` | `EdgeWidths` | Resolved per-corner rounding radii. |
| `.shadow` | `ShadowDesc` | Resolved drop shadow. |
| `.focus_ring_color` | `EdgeWidths` | Resolved keyboard focus ring color. |
| `.focus_ring_width` | `F32` | Resolved keyboard focus ring thickness. |
| `.opacity` | `F32` | Resolved opacity multiplier (`0.0..=1.0`). |
| `.text` | `TextStyle` | Resolved typography passed down to descendant text and spans. |

### `Script`

```tess
Script = newtype U8
```

Re-exported Unicode script identifier.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `unknown` | `/op/convert @0.0 0` |  |
| `common` | `/op/convert @0.0 1` |  |
| `inherited` | `/op/convert @0.0 2` |  |
| `latin` | `/op/convert @0.0 3` |  |
| `greek` | `/op/convert @0.0 4` |  |
| `cyrillic` | `/op/convert @0.0 5` |  |
| `arabic` | `/op/convert @0.0 6` |  |
| `hebrew` | `/op/convert @0.0 7` |  |
| `syriac` | `/op/convert @0.0 8` |  |
| `nko` | `/op/convert @0.0 9` |  |
| `mongolian` | `/op/convert @0.0 10` |  |
| `devanagari` | `/op/convert @0.0 11` |  |
| `bengali` | `/op/convert @0.0 12` |  |
| `gujarati` | `/op/convert @0.0 13` |  |
| `gurmukhi` | `/op/convert @0.0 14` |  |
| `kannada` | `/op/convert @0.0 15` |  |
| `malayalam` | `/op/convert @0.0 16` |  |
| `oriya` | `/op/convert @0.0 17` |  |
| `tamil` | `/op/convert @0.0 18` |  |
| `telugu` | `/op/convert @0.0 19` |  |
| `sinhala` | `/op/convert @0.0 20` |  |
| `thai` | `/op/convert @0.0 21` |  |
| `lao` | `/op/convert @0.0 22` |  |
| `khmer` | `/op/convert @0.0 23` |  |
| `myanmar` | `/op/convert @0.0 24` |  |
| `tibetan` | `/op/convert @0.0 25` |  |
| `hangul` | `/op/convert @0.0 26` |  |
| `han` | `/op/convert @0.0 27` |  |
| `hiragana` | `/op/convert @0.0 28` |  |
| `katakana` | `/op/convert @0.0 29` |  |
| `bopomofo` | `/op/convert @0.0 30` |  |
| `javanese` | `/op/convert @0.0 31` |  |
| `balinese` | `/op/convert @0.0 32` |  |
| `sundanese` | `/op/convert @0.0 33` |  |
| `buginese` | `/op/convert @0.0 34` |  |
| `cham` | `/op/convert @0.0 35` |  |
| `batak` | `/op/convert @0.0 36` |  |
| `tai_tham` | `/op/convert @0.0 37` |  |
| `new_tai_lue` | `/op/convert @0.0 38` |  |
| `tai_le` | `/op/convert @0.0 39` |  |
| `tai_viet` | `/op/convert @0.0 40` |  |
| `brahmi` | `/op/convert @0.0 41` |  |
| `armenian` | `/op/convert @0.0 42` |  |
| `georgian` | `/op/convert @0.0 43` |  |
| `ethiopic` | `/op/convert @0.0 44` |  |
| `cherokee` | `/op/convert @0.0 45` |  |
| `thaana` | `/op/convert @0.0 46` |  |
| `adlam` | `/op/convert @0.0 47` |  |
| `raw` | `fun self: @1.0 -> U8` |  |

### `ShadowDesc`

```tess
ShadowDesc = ShadowDesc
```

Drop-shadow visual descriptor for box elements.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.color` | `EdgeWidths` | Shadow tint and opacity. |
| `.offset` | `vec 2 F32` | Horizontal and vertical shadow offset in logical pixels. |
| `.blur` | `F32` | Gaussian-like SDF blur radius in logical pixels. |

### `ShapeRunRequest`

```tess
ShapeRunRequest = ShapeRunRequest
```

Re-exported homogeneous shaping run request.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.font_id` | `FontId` |  |
| `.font_size` | `F32` |  |
| `.letter_spacing` | `F32` |  |
| `.script` | `Script` |  |
| `.language` | `OtTag` |  |
| `.direction` | `ResolvedDirection` |  |
| `.start_of_line` | `Bool` |  |
| `.end_of_line` | `Bool` |  |

### `ShapedGlyph`

```tess
ShapedGlyph = ShapedGlyph
```

Re-exported scaled positioned shaped glyph.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.glyph_id` | `U32` |  |
| `.cluster` | `U32` |  |
| `.x_advance` | `F32` |  |
| `.y_advance` | `F32` |  |
| `.x_offset` | `F32` |  |
| `.y_offset` | `F32` |  |
| `.flags` | `GlyphFlags` |  |

### `SingleLineLayout`

```tess
SingleLineLayout : fun R: Region -> Type
```

Single-line BiDi-reordered layout used by `textInput` and BiDi editing tests.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.base_dir` | `ResolvedDirection` | Resolved paragraph base direction (`.ltr` or `.rtl`). |
| `.para_level` | `U8` | Resolved UAX #9 paragraph base embedding level (`0` or `1`). |
| `.total_w` | `F32` | Total visual line width in logical pixels. |
| `.ascent` | `F32` | Line ascent above baseline in logical pixels. |
| `.descent` | `F32` | Line descent below baseline (positive magnitude downward) in logical pixels. |
| `.line_height` | `F32` | Total line height in logical pixels. |
| `.runs` | `ArrayList R struct { .item_idx: U32 = 4294967295, .id: ElementId = /op/convert ElementId 0, .is_inline_block: Bool = false, .node_idx: U32 = 4294967295, .bidi_level: U8 = 0, .byte_start: U32 = 0, .byte_end: U32 = 0, .glyph_start: U32 = 0, .glyph_count: U32 = 0, .x: F32 = 0.0, .width: F32 = 0.0, .ascent: F32 = 0.0, .descent: F32 = 0.0, .text_style: TextStyle = TextStyle { .font_id: /op/convert FontId 0, .font_size: 14.0, .line_height: 0.0, .letter_spacing: 0.0, .color: EdgeWidths [0.92, 0.93, 0.96, 1.0], .underline: false, .strikethrough: false, .language: /op/convert OtTag 0 }, .bg: opt EdgeWidths = null, .interactive: Bool = false, .focusable: Bool = false, .flags: StateFlags = /op/convert StateFlags 0, .focus_ring_color: EdgeWidths = EdgeWidths [0.0, 0.0, 0.0, 0.0], .focus_ring_width: F32 = 0.0 }` | Visual left-to-right runs covering the line. |
| `.glyphs` | `ArrayList R ShapedGlyph` | Shaped glyphs in visual left-to-right order referenced by `runs`. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `SingleLineLayout R` | Empty single-line layout. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (SingleLineLayout R) -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Release owned run and glyph buffers. |
| `clear` | `fun $Rs: Region, self: ptr Rs (SingleLineLayout R) -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs]` | Reset run and glyph buffers while retaining capacity. |

### `SizeBounds`

```tess
SizeBounds = SizeBounds
```

Minimum and maximum clamping bounds along a single layout axis.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.min` | `F32` | Minimum allowed extent in logical pixels. |
| `.max` | `F32` | Maximum allowed extent in logical pixels. |

### `Sizing`

```tess
Sizing = Sizing
```

Combined horizontal and vertical sizing configuration for an element.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.width` | `AxisSize` | Horizontal sizing strategy. |
| `.height` | `AxisSize` | Vertical sizing strategy. |

### `SpanDesc`

```tess
SpanDesc = SpanDesc
```

Descriptor for a standalone text leaf or styled span inside an `.inline_flow` container.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.id` | `opt ptr 'Constant slice U8` | Optional static string label mixed into the parent ID scope. |
| `.id_raw` | `opt ElementId` | Optional explicit pre-hashed `ElementId`. |
| `.class` | `StyleClassId` | Optional semantic style class applied to this text element or span. |
| `.style` | `StylePatch` | Optional local style overrides (color, font size, underline, background highlight, etc.). |
| `.text_style` | `TextStylePatch` | Optional explicit `TextStylePatch` convenience override. |
| `.bg` | `opt EdgeWidths` | Optional background highlight color painted behind each visual fragment of this span. |
| `.text_align` | `TextAlign` | Horizontal alignment when emitted as a standalone text leaf outside `.inline_flow`. |
| `.wrap` | `Bool` | Enable soft wrapping when emitted as a standalone text leaf outside `.inline_flow`. |
| `.overflow_wrap` | `OverflowWrap` | Overflow wrapping fallback policy. |
| `.direction` | `opt Direction` | Optional explicit BiDi paragraph base direction for standalone text (`null` defaults to `.auto`). |
| `.bidi_mode` | `InlineBidiMode` | Explicit BiDi isolate/override wrapping inside `.inline_flow`. |
| `.interactive` | `Bool` | Mark this span as interactive (registers every visual fragment for hit-testing). |
| `.focusable` | `Bool` | Mark this span as focusable via keyboard `Tab`. |
| `.cursor` | `opt CursorShape` | Optional cursor shape hint requested while hovered. |

### `StateFlags`

```tess
StateFlags = newtype U8
```

Interactive state bitflags selecting `StyleSheet` variant overlays (`hovered < focused < pressed < selected < disabled`).

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `none` | `StateFlags` | No active state flags. |
| `bit_hovered` | `U8` | Pointer currently hovers this element. |
| `bit_focused` | `U8` | Element currently holds keyboard focus. |
| `bit_pressed` | `U8` | Element is actively pressed/captured by pointer or keyboard activation. |
| `bit_selected` | `U8` | Element is toggled on or selected. |
| `bit_disabled` | `U8` | Element is disabled and non-interactive. |
| `bit_focus_via_keyboard` | `U8` | Focus arrived via keyboard navigation (used for automatic focus-ring rendering). |
| `withFlag` | `fun self: StateFlags, bit: U8, cond: Bool -> StateFlags` | Return a new `StateFlags` value with `bit` set when `cond` is `true`. |
| `has` | `fun self: StateFlags, bit: U8 -> Bool` | Return `true` when `bit` is set. |
| `raw` | `fun self: StateFlags -> U8` | Return the underlying bitmask byte. |

### `StyleClassId`

```tess
StyleClassId = newtype U32
```

Single-class semantic style identifier (`0` = unstyled structural wrapper).

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `none` | `StyleClassId` | Unstyled structural class (`0`). |
| `raw` | `fun self: StyleClassId -> U32` | Return the underlying 32-bit class index. |

### `StyleClassSpec`

```tess
StyleClassSpec = StyleClassSpec
```

Definition of a single style class before inheritance flattening.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.defined` | `Bool` | `true` when this slot holds a defined class specification. |
| `.id` | `StyleClassId` | Numeric class identifier (`StyleClassId`). |
| `.parent` | `opt StyleClassId` | Optional single parent class whose base and variant patches are inherited. |
| `.base` | `StylePatch` | Base visual, spacing, and typography properties for this class. |
| `.hovered` | `StylePatch` | Sparse overlay applied when hovered. |
| `.focused` | `StylePatch` | Sparse overlay applied when keyboard-focused. |
| `.pressed` | `StylePatch` | Sparse overlay applied when pressed/active. |
| `.selected` | `StylePatch` | Sparse overlay applied when selected/checked. |
| `.disabled` | `StylePatch` | Sparse overlay applied when disabled. |

### `StylePatch`

```tess
StylePatch = newtype struct { .padding: opt EdgeInsets = null, .gap: opt F32 = null, .cross_gap: opt F32 = null, .bg: opt EdgeWidths = null, .border_color: opt EdgeWidths = null, .border_widths: opt EdgeWidths = null, .corner_radii: opt EdgeWidths = null, .shadow: opt ShadowDesc = null, .focus_ring_color: opt EdgeWidths = null, .focus_ring_width: opt F32 = null, .opacity: opt F32 = null, .font_id: opt FontId = null, .font_size: opt F32 = null, .line_height: opt F32 = null, .letter_spacing: opt F32 = null, .text_color: opt EdgeWidths = null, .underline: opt Bool = null, .strikethrough: opt Bool = null, .language: opt OtTag = null }
```

Sparse unified visual, spacing, and typographic style patch used by classes, variants, and local overrides.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.padding` | `opt EdgeInsets` | Optional inner padding override. |
| `.gap` | `opt F32` | Optional main-axis child gap in logical pixels. |
| `.cross_gap` | `opt F32` | Optional cross-axis flex-wrap line gap in logical pixels. |
| `.bg` | `opt EdgeWidths` | Optional background fill color. |
| `.border_color` | `opt EdgeWidths` | Optional border stroke color. |
| `.border_widths` | `opt EdgeWidths` | Optional per-edge border widths. |
| `.corner_radii` | `opt EdgeWidths` | Optional per-corner rounding radii. |
| `.shadow` | `opt ShadowDesc` | Optional drop shadow descriptor. |
| `.focus_ring_color` | `opt EdgeWidths` | Optional keyboard focus outline color. |
| `.focus_ring_width` | `opt F32` | Optional keyboard focus outline stroke thickness. |
| `.opacity` | `opt F32` | Optional opacity multiplier (`0.0..=1.0`). |
| `.font_id` | `opt FontId` | Optional font face override (inherited by descendants). |
| `.font_size` | `opt F32` | Optional font size override (inherited by descendants). |
| `.line_height` | `opt F32` | Optional line-height multiplier override (inherited by descendants). |
| `.letter_spacing` | `opt F32` | Optional letter-spacing override (inherited by descendants). |
| `.text_color` | `opt EdgeWidths` | Optional text color override (inherited by descendants). |
| `.underline` | `opt Bool` | Optional underline override (inherited by descendants). |
| `.strikethrough` | `opt Bool` | Optional strikethrough override (inherited by descendants). |
| `.language` | `opt OtTag` | Optional OpenType language system tag (inherited by descendants). |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `StylePatch` | Empty style patch with all fields unset. |
| `mergeInPlace` | `fun $Rd: Region, dst: ptr Rd StylePatch, $Ro: Region, overlay: ptr Ro StylePatch -> () with [/mem/Read Rd, /mem/Write Rd, /mem/Read Ro]` | Merge `overlay` onto `self` in place via pointers (zero large stack copies on `wasm32`). |
| `merge` | `fun self: StylePatch, overlay: StylePatch -> StylePatch` | Merge `overlay` onto `self`, keeping `overlay`'s set fields over `self`'s fields. |

### `StyleSheet`

```tess
StyleSheet : fun R: Region -> Type
```

Single-inheritance compiled stylesheet supporting O(1) runtime style resolution.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.specs` | `ArrayList R StyleClassSpec` | Raw unflattened class specifications indexed by `StyleClassId.raw ()`. |
| `.resolved` | `ArrayList R ResolvedClass` | Pre-flattened O(1) class table populated by `compile ()`. |
| `.names` | `HashMapCustom R U64 StyleClassId ((Hash U64).hash) ((Hash U64).eql)` | Map from hashed class name to assigned `StyleClassId`. |
| `.next_user_id` | `U32` | Next automatically assigned user class identifier (`>= class_user_base`). |
| `.compiled` | `Bool` | `true` when `resolved` reflects all current `specs`. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `StyleSheet R` | Empty uncompiled stylesheet. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (StyleSheet R) -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Release all backing collections owned by this stylesheet. |
| `beginClass` | `fun $Rs: Region, self: ptr Rs (StyleSheet R), id: StyleClassId, parent: opt StyleClassId -> ptr R StyleClassSpec with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Reserve and reset class slot `id` with `parent`, returning a direct pointer to populate in place. |
| `setClassPtr` | `fun $Rs: Region, self: ptr Rs (StyleSheet R), $Rp: Region, spec: ptr Rp StyleClassSpec -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Rp, Alloc R]` | Define or replace a class from a pointer to `StyleClassSpec`. |
| `setClass` | `fun $Rs: Region, self: ptr Rs (StyleSheet R), spec: StyleClassSpec -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Define or replace a class at explicit `spec.id` (marks stylesheet dirty until `compile ()`). |
| `defineClass` | `fun $Rs: Region, self: ptr Rs (StyleSheet R), $Rn: Region, name: ptr Rn slice U8, parent: opt StyleClassId, spec_in: StyleClassSpec -> StyleClassId with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Rn, Alloc R]` | Register a named custom class inheriting from optional `parent` and return its `StyleClassId`. |
| `findClass` | `fun $Rs: Region, self: ptr Rs (StyleSheet R), $Rn: Region, name: ptr Rn slice U8 -> opt StyleClassId with [/mem/Read R, /mem/Read Rs, /mem/Read Rn]` | Look up a previously registered custom class by UTF-8 name. |
| `compile` | `fun $Rs: Region, self: ptr Rs (StyleSheet R) -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Validate against inheritance cycles and pre-flatten every class chain for O(1) lookup. |
| `isDescendantOf` | `fun $Rs: Region, self: ptr Rs (StyleSheet R), class_id: StyleClassId, ancestor: StyleClassId -> Bool with [/mem/Read R, /mem/Read Rs]` | Return `true` when `class_id` equals `ancestor` or inherits from `ancestor`. |
| `resolveInto` | `fun $Rs: Region, self: ptr Rs (StyleSheet R), class_id: StyleClassId, flags: StateFlags, $Rt: Region, inherited_text: ptr Rt TextStyle, $Ro: Region, overrides: ptr Ro slice struct { .class_id: StyleClassId = /op/convert StyleClassId 0, .patch: StylePatch = StylePatch { .padding: null, .gap: null, .cross_gap: null, .bg: null, .border_color: null, .border_widths: null, .corner_radii: null, .shadow: null, .focus_ring_color: null, .focus_ring_width: null, .opacity: null, .font_id: null, .font_size: null, .line_height: null, .letter_spacing: null, .text_color: null, .underline: null, .strikethrough: null, .language: null }, .include_descendants: Bool = false }, $Rp: Region, local_patch: ptr Rp StylePatch, parent_opacity: F32, $Rx: Region, out: ptr Rx ResolvedStyle, $Rrt: Region, out_raw_text: ptr Rrt TextStyle -> () with [/mem/Read R, /mem/Read Rs, /mem/Read Rt, /mem/Read Ro, /mem/Read Rp, /mem/Write Rx, /mem/Write Rrt]` | Resolve an element's concrete style in strict O(1) precedence order, writing directly into `out` and writing the un-opacified inherited `TextStyle` into `out_raw_text`. |
| `resolve` | `fun $Rs: Region, self: ptr Rs (StyleSheet R), class_id: StyleClassId, flags: StateFlags, inherited_text: TextStyle, $Ro: Region, overrides: ptr Ro slice struct { .class_id: StyleClassId = /op/convert StyleClassId 0, .patch: StylePatch = StylePatch { .padding: null, .gap: null, .cross_gap: null, .bg: null, .border_color: null, .border_widths: null, .corner_radii: null, .shadow: null, .focus_ring_color: null, .focus_ring_width: null, .opacity: null, .font_id: null, .font_size: null, .line_height: null, .letter_spacing: null, .text_color: null, .underline: null, .strikethrough: null, .language: null }, .include_descendants: Bool = false }, local_patch: StylePatch -> ResolvedStyle with [/mem/Read R, /mem/Read Rs, /mem/Read Ro]` | Resolve an element's concrete style in strict O(1) precedence order. |

### `StyleSheetId`

```tess
StyleSheetId = newtype U32
```

Handle referencing a compiled `StyleSheet` registered on a `UiContext`.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `default` | `StyleSheetId` | Built-in default dark stylesheet (`0`). |
| `light` | `StyleSheetId` | Built-in default light stylesheet (`1`). |
| `raw` | `fun self: StyleSheetId -> U32` | Return the underlying 32-bit stylesheet handle. |

### `TextAlign`

```tess
TextAlign = TextAlign
```

Horizontal alignment of wrapped lines inside text and `.inline_flow` containers.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.start` | `0` | Align to the resolved paragraph start edge (left for LTR, right for RTL). |
| `.end` | `1` | Align to the resolved paragraph end edge (right for LTR, left for RTL). |
| `.left` | `2` | Physical left alignment. |
| `.right` | `3` | Physical right alignment. |
| `.center` | `4` | Centered line alignment. |

### `TextStyle`

```tess
TextStyle = TextStyle
```

Concrete inherited typographic properties flowing down the element tree.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.font_id` | `FontId` | Registered font face identifier. |
| `.font_size` | `F32` | Target font size in logical pixels. |
| `.line_height` | `F32` | Line-height multiplier (`0.0` uses font metrics default). |
| `.letter_spacing` | `F32` | Extra inter-cluster tracking in logical pixels. |
| `.color` | `EdgeWidths` | Foreground glyph color. |
| `.underline` | `Bool` | Draw underline decoration beneath glyphs. |
| `.strikethrough` | `Bool` | Draw strikethrough decoration across glyphs. |
| `.language` | `OtTag` | Optional 4-byte OpenType language system tag. |

### `TextStylePatch`

```tess
TextStylePatch = TextStylePatch
```

Sparse typographic override patch used by `withTextStyle` and inline spans.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.font_id` | `opt FontId` | Optional font face override. |
| `.font_size` | `opt F32` | Optional font size override in logical pixels. |
| `.line_height` | `opt F32` | Optional line-height multiplier override. |
| `.letter_spacing` | `opt F32` | Optional letter-spacing override in logical pixels. |
| `.color` | `opt EdgeWidths` | Optional foreground glyph color override. |
| `.underline` | `opt Bool` | Optional underline toggle. |
| `.strikethrough` | `opt Bool` | Optional strikethrough toggle. |
| `.language` | `opt OtTag` | Optional OpenType language system override. |

### `UiContext`

```tess
UiContext : fun R: Region -> Type
```

Standalone region-polymorphic immediate-mode UI runtime context.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.arena` | `FrameArena R` | Reusable zero-churn per-frame layout, inline, and command pools. |
| `.store` | `StateStore R` | Persistent ID-keyed runtime state, scroll offsets, typed slots, and `FocusManager`. |
| `.stylesheets` | `ArrayList R (StyleSheet R)` | Compiled `StyleSheet` table indexed by `StyleSheetId.raw ()`. |
| `.prev_hits` | `ArrayList R HitEntry` | Previous frame's z-ordered `HitEntry` list queried during `beginFrame`. |
| `.prev_float_parents` | `ArrayList R struct { .id: ElementId = /op/convert ElementId 0, .parent_id: ElementId = /op/convert ElementId 0 }` | Previous frame's nested floating root parent links for descendant `outside_clicked` checks. |
| `.top_escape_id` | `ElementId` | Previous frame's topmost dismissible overlay ID eligible to consume `Escape`. |
| `.escape_consumed` | `Bool` | `true` once an overlay has consumed `Escape` on the current frame. |
| `.prev_pointer_x` | `F32` | Previous frame's pointer X coordinate for detecting actual pointer motion. |
| `.prev_pointer_y` | `F32` | Previous frame's pointer Y coordinate for detecting actual pointer motion. |
| `.pointer_moved` | `Bool` | `true` when the pointer coordinates changed compared to the previous frame. |
| `.input` | `FrameInput` | Current frame's input snapshot. |
| `.output` | `FrameOutput` | Current frame's host output hints. |
| `.hit` | `struct { .hovered_id: ElementId = /op/convert ElementId 0, .hovered_disabled_id: ElementId = /op/convert ElementId 0, .hovered_focusable: Bool = false, .hit_floating_root_id: ElementId = /op/convert ElementId 0, .scroll_target_id: ElementId = /op/convert ElementId 0, .scroll_x_target_id: ElementId = /op/convert ElementId 0, .scroll_y_target_id: ElementId = /op/convert ElementId 0, .pointer_captured_by_ui: Bool = false, .clicked_modal_backdrop_root: ElementId = /op/convert ElementId 0 }` | Result of running z-ordered hit-testing at `beginFrame`. |
| `.active_id` | `ElementId` | Element currently holding pointer capture while primary button is held. |
| `.clicked_id` | `ElementId` | Element that completed a primary click on this frame. |
| `.released_id` | `ElementId` | Element whose pointer capture ended on this frame. |
| `.frame_index` | `U64` | Monotonic frame counter (`1`-based once first frame starts). |
| `.box_stack` | `ArrayList R struct { .node_idx: U32 = 0, .pushed_dir: Bool = false, .pushed_text: Bool = false, .pushed_id: Bool = false, .pushed_opacity: Bool = false }` | Active open box stack during tree construction. |
| `.id_stack` | `ArrayList R struct { .base_id: ElementId = /op/convert ElementId 0, .next_ordinal: U32 = 0 }` | Hierarchical `ElementId` scope stack. |
| `.dir_stack` | `ArrayList R Direction` | Inherited `Direction` stack. |
| `.sheet_stack` | `ArrayList R StyleSheetId` | Scoped `StyleSheetId` stack. |
| `.override_stack` | `ArrayList R struct { .class_id: StyleClassId = /op/convert StyleClassId 0, .patch: StylePatch = StylePatch { .padding: null, .gap: null, .cross_gap: null, .bg: null, .border_color: null, .border_widths: null, .corner_radii: null, .shadow: null, .focus_ring_color: null, .focus_ring_width: null, .opacity: null, .font_id: null, .font_size: null, .line_height: null, .letter_spacing: null, .text_color: null, .underline: null, .strikethrough: null, .language: null }, .include_descendants: Bool = false }` | Scoped `overrideClass` patch stack. |
| `.text_style_stack` | `ArrayList R TextStyle` | Inherited `TextStyle` stack. |
| `.opacity_stack` | `ArrayList R F32` | Hierarchical opacity multiplier stack (`1.0` at root). |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun () -> UiContext R with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R]` | Initialize a `UiContext R` with built-in dark (`sheet_default`) and light (`sheet_light`) themes. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (UiContext R) -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Release all per-frame arenas, persistent stores, and compiled stylesheets. |
| `registerStyleSheet` | `fun $Rs: Region, self: ptr Rs (UiContext R), sheet_in: StyleSheet R -> StyleSheetId with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Register a custom `StyleSheet` (compiling if needed) and return its `StyleSheetId`. |
| `replaceStyleSheet` | `fun $Rs: Region, self: ptr Rs (UiContext R), id: StyleSheetId, sheet_in: StyleSheet R -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Replace an existing compiled `StyleSheet` in place (ideal for live asset hot-reloading). |
| `queryInteractionFor` | `fun $Rs: Region, self: ptr Rs (UiContext R), id: ElementId -> Interaction with [/mem/Read R, /mem/Read Rs]` | Compute previous-frame bounds and current-frame interaction state for `id`. |
| `beginFrame` | `fun $Rs: Region, self: ptr Rs (UiContext R), $Ri: Region, input: ptr Ri FrameInput -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Ri, Alloc R]` | Begin a new immediate-mode frame: swap hit tables, resolve hover/capture/focus, and reset arenas. |
| `runUi` | `fun $Rs: Region, self: ptr Rs (UiContext R), $O: Type, $Rest: Row, body: (fun () -> O with [Ui, ...Rest]) -> O with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, TextShaper, Alloc R, ...Rest]` | Execute `body` with `effect Ui` handled by this `UiContext`. |
| `endFrame` | `fun $Rs: Region, self: ptr Rs (UiContext R) -> ptr R slice RenderCommand with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, TextShaper, Alloc R]` | Finalize the frame: execute the 6-pass layout solver, sweep dead state IDs, and return RenderCommands. |
| `runFrame` | `fun $Rs: Region, self: ptr Rs (UiContext R), $Ri: Region, input: ptr Ri FrameInput, $O: Type, $Rest: Row, body: (fun () -> O with [Ui, ...Rest]) -> ptr R slice RenderCommand with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Ri, TextShaper, Alloc R, ...Rest]` | Run a complete immediate-mode frame (`beginFrame`, `runUi`, `endFrame`) and return the RenderCommand slice. |
| `shapedGlyphs` | `fun $Rs: Region, self: ptr Rs (UiContext R) -> ptr R slice ShapedGlyph with [/mem/Read R, /mem/Read Rs]` | Return the slice of visual left-to-right `ShapedGlyph`s referenced by this frame's `GlyphRunCmd`s. |
| `commands` | `fun $Rs: Region, self: ptr Rs (UiContext R) -> ptr R slice RenderCommand with [/mem/Read R, /mem/Read Rs]` | Return the frame's `RenderCommand` slice produced by `endFrame ()`. |
| `frameOutput` | `fun $Rs: Region, self: ptr Rs (UiContext R) -> FrameOutput with [/mem/Read Rs]` | Return the host output hints (`cursor_shape`, capture flags, clipboard) for the completed frame. |
| `rectOf` | `fun $Rs: Region, self: ptr Rs (UiContext R), id: ElementId -> opt Rect with [/mem/Read R, /mem/Read Rs]` | Return the resolved bounding rectangle for `id` from the latest completed frame, or `null`. |
| `lineBoxes` | `fun $Rs: Region, self: ptr Rs (UiContext R) -> ptr R slice struct { .run_start: U32 = 0, .run_count: U32 = 0, .x_offset: F32 = 0.0, .y_offset: F32 = 0.0, .width: F32 = 0.0, .height: F32 = 0.0, .ascent: F32 = 0.0, .descent: F32 = 0.0, .baseline_offset: F32 = 0.0 } with [/mem/Read R, /mem/Read Rs]` | Return the current frame's resolved `LineBox` slice for layout assertions and testing. |
| `visualRuns` | `fun $Rs: Region, self: ptr Rs (UiContext R) -> ptr R slice struct { .item_idx: U32 = 4294967295, .id: ElementId = /op/convert ElementId 0, .is_inline_block: Bool = false, .node_idx: U32 = 4294967295, .bidi_level: U8 = 0, .byte_start: U32 = 0, .byte_end: U32 = 0, .glyph_start: U32 = 0, .glyph_count: U32 = 0, .x: F32 = 0.0, .width: F32 = 0.0, .ascent: F32 = 0.0, .descent: F32 = 0.0, .text_style: TextStyle = TextStyle { .font_id: /op/convert FontId 0, .font_size: 14.0, .line_height: 0.0, .letter_spacing: 0.0, .color: EdgeWidths [0.92, 0.93, 0.96, 1.0], .underline: false, .strikethrough: false, .language: /op/convert OtTag 0 }, .bg: opt EdgeWidths = null, .interactive: Bool = false, .focusable: Bool = false, .flags: StateFlags = /op/convert StateFlags 0, .focus_ring_color: EdgeWidths = EdgeWidths [0.0, 0.0, 0.0, 0.0], .focus_ring_width: F32 = 0.0 } with [/mem/Read R, /mem/Read Rs]` | Return the current frame's resolved `VisualRun` slice for layout assertions and testing. |

## Constants

### `arena`

```tess
arena : Module
```

### `border_zero`

```tess
border_zero : EdgeWidths
```

Zero border widths.

### `class_badge`

```tess
class_badge : StyleClassId
```

Built-in neutral pill badge class (`22`).

### `class_badge_accent`

```tess
class_badge_accent : StyleClassId
```

Built-in accent pill badge class (`23`).

### `class_badge_ok`

```tess
class_badge_ok : StyleClassId
```

Built-in positive status badge class (`24`).

### `class_button`

```tess
class_button : StyleClassId
```

Built-in standard push button class (`9`).

### `class_button_danger`

```tess
class_button_danger : StyleClassId
```

Built-in destructive danger button class (`11`).

### `class_button_primary`

```tess
class_button_primary : StyleClassId
```

Built-in primary accent button class (`10`).

### `class_caption`

```tess
class_caption : StyleClassId
```

Built-in secondary caption typography class (`6`).

### `class_card`

```tess
class_card : StyleClassId
```

Built-in elevated card container class (`3`).

### `class_checkbox`

```tess
class_checkbox : StyleClassId
```

Built-in checkbox indicator class (`14`).

### `class_chip`

```tess
class_chip : StyleClassId
```

Built-in selectable filter chip class (`25`).

### `class_control`

```tess
class_control : StyleClassId
```

Built-in interactive control base class (`8`).

### `class_divider`

```tess
class_divider : StyleClassId
```

Built-in horizontal or vertical divider line class (`33`).

### `class_dropdown_item`

```tess
class_dropdown_item : StyleClassId
```

Built-in dropdown menu item class (`28`).

### `class_heading`

```tess
class_heading : StyleClassId
```

Built-in heading typography class (`5`).

### `class_icon_button`

```tess
class_icon_button : StyleClassId
```

Built-in compact square icon button class (`12`).

### `class_input`

```tess
class_input : StyleClassId
```

Built-in editable text input class (`13`).

### `class_link`

```tess
class_link : StyleClassId
```

Built-in interactive inline hyperlink class (`7`).

### `class_modal`

```tess
class_modal : StyleClassId
```

Built-in modal dialog surface class (`29`).

### `class_none`

```tess
class_none : StyleClassId
```

Built-in unstyled structural wrapper class (`0`).

### `class_panel`

```tess
class_panel : StyleClassId
```

Built-in window or sidebar panel class (`4`).

### `class_popover`

```tess
class_popover : StyleClassId
```

Built-in floating popover surface class (`27`).

### `class_progress`

```tess
class_progress : StyleClassId
```

Built-in progress bar background track class (`20`).

### `class_progress_fill`

```tess
class_progress_fill : StyleClassId
```

Built-in progress bar filled portion class (`21`).

### `class_radio`

```tess
class_radio : StyleClassId
```

Built-in radio button indicator class (`16`).

### `class_root`

```tess
class_root : StyleClassId
```

Built-in root base class defining theme defaults (`1`).

### `class_scrollbar`

```tess
class_scrollbar : StyleClassId
```

Built-in scrollbar track class (`31`).

### `class_scrollbar_thumb`

```tess
class_scrollbar_thumb : StyleClassId
```

Built-in scrollbar draggable thumb class (`32`).

### `class_slider`

```tess
class_slider : StyleClassId
```

Built-in slider root wrapper class (`17`).

### `class_slider_thumb`

```tess
class_slider_thumb : StyleClassId
```

Built-in slider draggable thumb class (`19`).

### `class_slider_track`

```tess
class_slider_track : StyleClassId
```

Built-in slider background track class (`18`).

### `class_surface`

```tess
class_surface : StyleClassId
```

Built-in neutral surface container class (`2`).

### `class_tab`

```tess
class_tab : StyleClassId
```

Built-in tab header button class (`30`).

### `class_toggle`

```tess
class_toggle : StyleClassId
```

Built-in toggle switch class (`15`).

### `class_tooltip`

```tess
class_tooltip : StyleClassId
```

Built-in floating tooltip surface class (`26`).

### `class_user_base`

```tess
class_user_base : U32
```

First ID reserved for user-defined or mod-defined style classes (`64`).

### `color_transparent`

```tess
color_transparent : EdgeWidths
```

Fully transparent black color.

### `commands`

```tess
commands : Module
```

### `inline`

```tess
inline : Module
```

### `input`

```tess
input : Module
```

### `key_a`

```tess
key_a : U16
```

Letter `A` key.

### `key_backspace`

```tess
key_backspace : U16
```

Backspace key.

### `key_c`

```tess
key_c : U16
```

Letter `C` key.

### `key_delete`

```tess
key_delete : U16
```

Delete key.

### `key_down`

```tess
key_down : U16
```

Down arrow key.

### `key_end`

```tess
key_end : U16
```

End key.

### `key_enter`

```tess
key_enter : U16
```

Enter / Return key.

### `key_escape`

```tess
key_escape : U16
```

Escape key.

### `key_home`

```tess
key_home : U16
```

Home key.

### `key_left`

```tess
key_left : U16
```

Left arrow key.

### `key_page_down`

```tess
key_page_down : U16
```

Page Down key.

### `key_page_up`

```tess
key_page_up : U16
```

Page Up key.

### `key_right`

```tess
key_right : U16
```

Right arrow key.

### `key_space`

```tess
key_space : U16
```

Spacebar key.

### `key_tab`

```tess
key_tab : U16
```

Tab key.

### `key_unknown`

```tess
key_unknown : U16
```

Unknown keyboard key code.

### `key_up`

```tess
key_up : U16
```

Up arrow key.

### `key_v`

```tess
key_v : U16
```

Letter `V` key.

### `key_x`

```tess
key_x : U16
```

Letter `X` key.

### `layout`

```tess
layout : Module
```

### `mouse_left`

```tess
mouse_left : U8
```

Primary (left) mouse button.

### `mouse_middle`

```tess
mouse_middle : U8
```

Middle mouse button.

### `mouse_right`

```tess
mouse_right : U8
```

Secondary (right) mouse button.

### `radii_zero`

```tess
radii_zero : EdgeWidths
```

Zero corner radii.

### `size_unbounded`

```tess
size_unbounded : F32
```

Large finite upper bound sentinel for unconstrained layout sizing (avoids `Inf - Inf` NaN hazards).

### `state`

```tess
state : Module
```

### `style`

```tess
style : Module
```

### `types`

```tess
types : Module
```

### `ui_effect`

```tess
ui_effect : Module
```

## Functions

### `borderAll`

```tess
borderAll : fun w: F32 -> EdgeWidths
```

Uniform border thickness across all four edges.

### `box`

```tess
box : fun
    desc: BoxDesc
    $O: Type
    $Rest: Row
    body: (fun () -> O with [Ui, ...Rest])
-> O
    with [Ui, ...Rest]
```

Open a general container box, run `body`, and close the box cleanly even on early return or unwind.

### `boxInteract`

```tess
boxInteract : fun
    desc: BoxDesc
    $O: Type
    $Rest: Row
    body: (fun () -> O with [Ui, ...Rest])
-> Interaction
    with [Ui, ...Rest]
```

Open a box, run `body`, close it, and return its `Interaction` state.

### `caretXForByte`

```tess
caretXForByte : fun
    $Rl: Region
    $R: Region
    line: ptr Rl (SingleLineLayout R)
    $Rt: Region
    text: ptr Rt slice U8
    byte_off: USize
-> CaretPos
    with [/mem/Read Rl, /mem/Read R, /mem/Read Rt]
```

Compute the visual caret X coordinate for logical UTF-8 byte offset `byte_off`.
At mixed LTR/RTL run boundaries, prefers the run matching `line.base_dir` so every
grapheme boundary maps to a unique, collision-free visual stop.

### `col`

```tess
col : fun
    desc_in: BoxDesc
    $O: Type
    $Rest: Row
    body: (fun () -> O with [Ui, ...Rest])
-> O
    with [Ui, ...Rest]
```

Open a vertical flex column container (`.layout = .col`).

### `custom`

```tess
custom : fun desc: CustomDesc -> ElementId with [Ui]
```

Emit a custom backend draw leaf element and return its `ElementId`.

### `defaultDarkSheet`

```tess
defaultDarkSheet : fun R: Region -> StyleSheet R
    with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R]
```

Construct and compile the built-in dark theme `StyleSheet`.

### `defaultLightSheet`

```tess
defaultLightSheet : fun R: Region -> StyleSheet R
    with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R]
```

Construct and compile the built-in light theme `StyleSheet`.

### `fit`

```tess
fit : fun () -> AxisSize
```

Unconstrained `.fit` axis size.

### `fitMax`

```tess
fitMax : fun max_v: F32 -> AxisSize
```

`.fit` axis size with a maximum logical pixel extent.

### `fitMin`

```tess
fitMin : fun min_v: F32 -> AxisSize
```

`.fit` axis size with a minimum logical pixel extent.

### `fitRange`

```tess
fitRange : fun min_v: F32, max_v: F32 -> AxisSize
```

`.fit` axis size with explicit `[min_v, max_v]` bounds.

### `fixed`

```tess
fixed : fun px: F32 -> AxisSize
```

Exact logical pixel `.fixed` axis size.

### `fixed2`

```tess
fixed2 : fun w: F32, h: F32 -> Sizing
```

Exact fixed `(w, h)` sizing in logical pixels.

### `floating`

```tess
floating : fun
    fdesc: FloatingDesc
    $O: Type
    $Rest: Row
    body: (fun () -> O with [Ui, ...Rest])
-> O
    with [Ui, ...Rest]
```

Open a detached z-ordered floating root container.

### `floatingBox`

```tess
floatingBox : fun
    desc_in: BoxDesc
    fdesc: FloatingDesc
    $O: Type
    $Rest: Row
    body: (fun () -> O with [Ui, ...Rest])
-> Interaction
    with [Ui, ...Rest]
```

Open a detached z-ordered floating container with full `BoxDesc` styling and return its `Interaction`.

### `floorUtf8Boundary`

```tess
floorUtf8Boundary : fun $R: Region, s: ptr R slice U8, max_bytes: USize -> USize
    with [/mem/Read R]
```

Return the largest valid UTF-8 codepoint boundary `<= max_bytes` inside `s`.

### `flow`

```tess
flow : fun
    desc_in: BoxDesc
    $O: Type
    $Rest: Row
    body: (fun () -> O with [Ui, ...Rest])
-> O
    with [Ui, ...Rest]
```

Open a rich BiDi inline formatting container (`.layout = .inline_flow`).

### `grow`

```tess
grow : fun () -> AxisSize
```

Standard `.grow` axis size with weight `1.0`.

### `grow2`

```tess
grow2 : fun () -> Sizing
```

Grow along both axes (`width = grow`, `height = grow`).

### `growH`

```tess
growH : fun () -> Sizing
```

Fit width while growing vertically (`width = fit`, `height = grow`).

### `growRange`

```tess
growRange : fun min_v: F32, max_v: F32 -> AxisSize
```

`.grow` axis size with explicit `[min_v, max_v]` bounds.

### `growW`

```tess
growW : fun () -> Sizing
```

Grow horizontally while fitting height (`width = grow`, `height = fit`).

### `growWeight`

```tess
growWeight : fun weight: F32 -> AxisSize
```

Weighted `.grow` axis size.

### `hex`

```tess
hex : fun rgb_hex: U32 -> EdgeWidths
```

Construct an opaque `Color` from a packed `0xRRGGBB` integer.

### `hexAlpha`

```tess
hexAlpha : fun rgb_hex: U32, a: F32 -> EdgeWidths
```

Construct an RGBA `Color` from a packed `0xRRGGBB` integer and normalized alpha.

### `hitTestSingleLineX`

```tess
hitTestSingleLineX : fun
    $Rl: Region
    $R: Region
    line: ptr Rl (SingleLineLayout R)
    $Rt: Region
    text: ptr Rt slice U8
    local_x: F32
-> USize
    with [/mem/Read Rl, /mem/Read R, /mem/Read Rt]
```

Map a visual X coordinate (relative to line left edge) to the nearest logical UTF-8 byte offset.

### `idScope`

```tess
idScope : fun
    key: U64
    $O: Type
    $Rest: Row
    body: (fun () -> O with [Ui, ...Rest])
-> O
    with [Ui, ...Rest]
```

Run `body` inside a keyed hierarchical `ElementId` scope (ideal for dynamic loops).

### `idScopeStr`

```tess
idScopeStr : fun
    $R: Region
    key: ptr R slice U8
    $O: Type
    $Rest: Row
    body: (fun () -> O with [Ui, ...Rest])
-> O
    with [/mem/Read R, Ui, ...Rest]
```

Run `body` inside a UTF-8 string-keyed hierarchical `ElementId` scope.

### `image`

```tess
image : fun desc: ImageDesc -> ElementId with [Ui]
```

Emit a textured image leaf element and return its `ElementId`.

### `inlineBox`

```tess
inlineBox : fun
    desc: BoxDesc
    $O: Type
    $Rest: Row
    body: (fun () -> O with [Ui, ...Rest])
-> O
    with [Ui, ...Rest]
```

Open an inline-block widget container inside an `.inline_flow` paragraph.

### `layoutSingleLineUi`

```tess
layoutSingleLineUi : fun
    $Rt: Region
    text: ptr Rt slice U8
    ts: TextStyle
    dir: Direction
    $Ro: Region
    $Ra: Region
    out: ptr Ro (SingleLineLayout Ra)
-> ()
    with [
        /ctrl/Err
        /mem/Read Rt
        /mem/Read Ro
        /mem/Write Ro
        /mem/Read Ra
        /mem/Write Ra
        Alloc Ra
        Ui
    ]
```

Shape and UAX #9 L1/L2-reorder a single-line UTF-8 string into `out` using the active `Ui` shaper
and the caller's concrete `Alloc Ra`.

### `lineBreak`

```tess
lineBreak : fun () -> () with [Ui]
```

Emit an explicit mandatory line break inside an `.inline_flow` container.

### `moveCaretVisual`

```tess
moveCaretVisual : fun
    Rtmp: Region
    $Rl: Region
    $R: Region
    line: ptr Rl (SingleLineLayout R)
    $Rt: Region
    text: ptr Rt slice U8
    cur_byte: USize
    move_right: Bool
-> USize
    with [
        /ctrl/Err
        /mem/Read Rtmp
        /mem/Read Rl
        /mem/Write Rtmp
        /mem/Read R
        /mem/Read Rt
        Alloc Rtmp
    ]
```

Move the caret one UAX #29 grapheme stop visually left or right across mixed LTR/RTL runs.

### `otLanguageFromBcp47`

```tess
otLanguageFromBcp47 : fun $R: Region, bcp47: ptr R slice U8 -> OtTag
    with [/mem/Read R]
```

Re-exported BCP-47 to OpenType language tag helper.

### `otTag`

```tess
otTag : fun $R: Region, s: ptr R slice U8 -> OtTag with [/mem/Read R]
```

Re-exported 4-byte OpenType tag constructor.

### `overrideClass`

```tess
overrideClass : fun
    class_id: StyleClassId
    patch: StylePatch
    $O: Type
    $Rest: Row
    body: (fun () -> O with [Ui, ...Rest])
-> O
    with [Ui, ...Rest]
```

Run `body` with a temporary scoped `StylePatch` merged onto `class_id` (and optionally its descendants).

### `overrideClassTree`

```tess
overrideClassTree : fun
    class_id: StyleClassId
    patch: StylePatch
    $O: Type
    $Rest: Row
    body: (fun () -> O with [Ui, ...Rest])
-> O
    with [Ui, ...Rest]
```

Run `body` with a temporary scoped `StylePatch` merged onto `class_id` and all classes inheriting from it.

### `pad`

```tess
pad : fun all: F32 -> EdgeInsets
```

Construct uniform padding on all four edges.

### `padLTRB`

```tess
padLTRB : fun left: F32, top: F32, right_p: F32, bottom_p: F32 -> EdgeInsets
```

Construct physical direction-invariant padding (`left`, `top`, `right`, `bottom`).

### `padLogical`

```tess
padLogical : fun
    inline_start: F32
    block_start: F32
    inline_end: F32
    block_end: F32
-> EdgeInsets
```

Construct logical direction-aware padding (`inline_start`, `block_start`, `inline_end`, `block_end`).

### `padXY`

```tess
padXY : fun x: F32, y: F32 -> EdgeInsets
```

Construct symmetric horizontal (`x`) and vertical (`y`) padding.

### `percent`

```tess
percent : fun frac: F32 -> AxisSize
```

Fractional `.percent` axis size (`0.0..=1.0`).

### `radiiAll`

```tess
radiiAll : fun r: F32 -> EdgeWidths
```

Uniform corner radii across all four corners.

### `readState`

```tess
readState : fun
    T: Type
    id: t/ElementId
    default_val: T
-> T with [Ui, isPodStateType T]
```

Read a persisted fixed-size POD widget state struct `T` for `id`, returning `default_val` if absent.

### `rgb`

```tess
rgb : fun r: F32, g: F32, b: F32 -> EdgeWidths
```

Construct an opaque RGB `Color` from normalized `[0.0, 1.0]` components.

### `rgba`

```tess
rgba : fun r: F32, g: F32, b: F32, a: F32 -> EdgeWidths
```

Construct an RGBA `Color` from normalized `[0.0, 1.0]` components.

### `row`

```tess
row : fun
    desc_in: BoxDesc
    $O: Type
    $Rest: Row
    body: (fun () -> O with [Ui, ...Rest])
-> O
    with [Ui, ...Rest]
```

Open a logical horizontal flex row container (`.layout = .row`).

### `scroll`

```tess
scroll : fun
    desc_in: BoxDesc
    clip: ClipDesc
    $O: Type
    $Rest: Row
    body: (fun () -> O with [Ui, ...Rest])
-> Interaction
    with [Ui, ...Rest]
```

Open a scrollable clip container and return its `Interaction` (including `scroll_offset` and `content_size`).

### `selectionRectsForRange`

```tess
selectionRectsForRange : fun
    $Rl: Region
    $R: Region
    line: ptr Rl (SingleLineLayout R)
    $Rt: Region
    text: ptr Rt slice U8
    lo_byte: USize
    hi_byte: USize
    y_top: F32
    height: F32
    $Ro: Region
    $Ra: Region
    out: ptr Ro (ArrayList Ra Rect)
-> ()
    with [
        /ctrl/Err
        /mem/Read Rl
        /mem/Read R
        /mem/Read Rt
        /mem/Read Ro
        /mem/Write Ro
        /mem/Read Ra
        /mem/Write Ra
        Alloc Ra
    ]
```

Compute coalesced (and naturally disjoint across mixed BiDi runs) selection highlight rects for `[lo_byte, hi_byte)`.

### `sizing`

```tess
sizing : fun w: AxisSize, h: AxisSize -> Sizing
```

Construct a `Sizing` pair from explicit `width` and `height` axis policies.

### `spacer`

```tess
spacer : fun () -> () with [Ui]
```

Emit a flexible empty spacer growing along both axes.

### `spacerFixed`

```tess
spacerFixed : fun px: F32 -> () with [Ui]
```

Emit a fixed-size empty spacer box (`px x px`).

### `span`

```tess
span : fun $R: Region, s: ptr R slice U8, desc: SpanDesc -> Interaction
    with [/mem/Read R, Ui]
```

Emit a styled inline span inside an `.inline_flow` container and return its `Interaction`.

### `text`

```tess
text : fun $R: Region, s: ptr R slice U8, desc: SpanDesc -> ElementId
    with [/mem/Read R, Ui]
```

Emit a text leaf or inline span and return its `ElementId`.

### `validateCommandStream`

```tess
validateCommandStream : fun
    $Rc: Region
    cmds: ptr Rc slice RenderCommand
    glyph_count: USize
-> Bool
    with [/mem/Read Rc]
```

Verify that every `scissor_push` is balanced by a `scissor_pop` and all glyph ranges are in bounds.

### `withAlpha`

```tess
withAlpha : fun c: EdgeWidths, a: F32 -> EdgeWidths
```

Return `c` with its alpha channel replaced by `a`.

### `withDirection`

```tess
withDirection : fun
    dir: Direction
    $O: Type
    $Rest: Row
    body: (fun () -> O with [Ui, ...Rest])
-> O
    with [Ui, ...Rest]
```

Run `body` with an overridden inherited bidirectional `Direction` preference.

### `withLanguage`

```tess
withLanguage : fun
    language: OtTag
    $O: Type
    $Rest: Row
    body: (fun () -> O with [Ui, ...Rest])
-> O
    with [Ui, ...Rest]
```

Run `body` with an overridden OpenType language tag (such as `otTag "JAN "` or `otLanguageFromBcp47 "zh-Hans"`).

### `withStyleSheet`

```tess
withStyleSheet : fun
    sheet_id: StyleSheetId
    $O: Type
    $Rest: Row
    body: (fun () -> O with [Ui, ...Rest])
-> O
    with [Ui, ...Rest]
```

Run `body` with an alternate registered `StyleSheetId` active for the subtree.

### `withTextStyle`

```tess
withTextStyle : fun
    patch: TextStylePatch
    $O: Type
    $Rest: Row
    body: (fun () -> O with [Ui, ...Rest])
-> O
    with [Ui, ...Rest]
```

Run `body` with an overridden inherited `TextStylePatch`.

### `writeState`

```tess
writeState : fun
    T: Type
    id: t/ElementId
    value: T
-> () with [Ui, isPodStateType T]
```

Persist a fixed-size POD widget state struct `T` for `id` across frames.


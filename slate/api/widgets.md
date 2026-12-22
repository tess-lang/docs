# Module `/slate/widgets`

Public `/slate/widgets` facade for the layered starter widget kit built strictly on `/slate/core`.

| Item | Kind | Summary |
| --- | --- | --- |
| [`ButtonDesc`](#buttondesc) | Type | Configuration descriptor for `button` and `iconButton`. |
| [`CheckDesc`](#checkdesc) | Type | Configuration descriptor for `checkbox`, `toggle`, and `radio`. |
| [`ChipDesc`](#chipdesc) | Type | Configuration descriptor for a selectable filter `chip`. |
| [`DropdownDesc`](#dropdowndesc) | Type | Configuration descriptor for `dropdown`. |
| [`LabelDesc`](#labeldesc) | Type | Configuration descriptor for `label`. |
| [`LinkDesc`](#linkdesc) | Type | Configuration descriptor for an interactive inline `link`. |
| [`ModalDesc`](#modaldesc) | Type | Configuration descriptor for `modal`. |
| [`PopoverDesc`](#popoverdesc) | Type | Configuration descriptor for `popover`. |
| [`ProgressBarDesc`](#progressbardesc) | Type | Configuration descriptor for `progressBar`. |
| [`ScrollViewDesc`](#scrollviewdesc) | Type | Configuration descriptor for `scrollView`. |
| [`SliderDesc`](#sliderdesc) | Type | Configuration descriptor for `slider`. |
| [`TabBarDesc`](#tabbardesc) | Type | Configuration descriptor for `tabBar`. |
| [`TextInputDesc`](#textinputdesc) | Type | Configuration descriptor for `textInput`. |
| [`TextInputResult`](#textinputresult) | Type | Return status from `textInput` including caret, selection range, and disjoint rect count. |
| [`TooltipDesc`](#tooltipdesc) | Type | Configuration descriptor for `tooltip`. |
| [`button`](#button) | Function | Render a themed interactive push button with mouse click and keyboard `Enter`/`Space` activation. |
| [`checkbox`](#checkbox) | Function | Render a labeled checkbox mutating `checked` and returning `true` when toggled. |
| [`chip`](#chip) | Function | Render a selectable pill chip using `class_chip` and `.selected` variant styling. |
| [`containers`](#containers) | Constant |  |
| [`controls`](#controls) | Constant |  |
| [`divider`](#divider) | Function | Render a thin horizontal (`vertical = false`) or vertical (`vertical = true`) divider line. |
| [`dropdown`](#dropdown) | Function | Render a dropdown selector button with a floating keyboard-navigable menu mutating `selected`. |
| [`iconButton`](#iconbutton) | Function | Render a compact square icon button with custom glyph or icon text. |
| [`label`](#label) | Function | Render a non-interactive text label inheriting active tree typography. |
| [`link`](#link) | Function | Render an interactive inline hyperlink supporting multi-line/BiDi fragment hit-testing and keyboard activation. |
| [`modal`](#modal) | Function | Render a centered modal dialog with backdrop dim, focus trapping, and Escape/backdrop dismissal. |
| [`overlays`](#overlays) | Constant |  |
| [`popover`](#popover) | Function | Render a floating capturing popover anchored to `anchor_id`, mutating `open` on dismissal. |
| [`progressBar`](#progressbar) | Function | Render a horizontal progress bar displaying `fraction` clamped to `[0.0, 1.0]`. |
| [`radio`](#radio) | Function | Render a radio option selecting `option_value` into `selected` and returning `true` when changed. |
| [`richText`](#richtext) | Function | Open a rich BiDi inline paragraph container (`core/flow`). |
| [`scrollView`](#scrollview) | Function | Render a scrollable viewport with automatic wheel scrolling and a draggable vertical scrollbar overlay. |
| [`slider`](#slider) | Function | Render an RTL-aware horizontal slider with pointer-capture dragging and keyboard arrow stepping. |
| [`tabBar`](#tabbar) | Function | Render a focusable horizontal tab strip supporting mouse clicks and `Left`/`Right` arrow navigation. |
| [`textInput`](#textinput) | Function | Render a single-line BiDi-aware editable text field mutating `buf`. |
| [`text_input`](#text_input) | Constant |  |
| [`toggle`](#toggle) | Function | Render a pill toggle switch mutating `on` and returning `true` when toggled. |
| [`tooltip`](#tooltip) | Function | Display a non-capturing floating tooltip attached to `target` after hovering for `delay_sec`. |

## Types

### `ButtonDesc`

```tess
ButtonDesc = ButtonDesc
```

Configuration descriptor for `button` and `iconButton`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.id` | `opt ptr 'Constant slice U8` | Optional static string label ID. |
| `.id_raw` | `opt ElementId` | Optional explicit pre-hashed ID. |
| `.class` | `StyleClassId` | Semantic style class (defaults to `core/class_button`; switchable to `class_button_primary`/`danger`). |
| `.style` | `StylePatch` | Optional local style overrides. |
| `.sizing` | `struct { .width: union [Attr tag enum { .fit, .grow, .fixed, .percent }] { .fit: struct { .min: F32 = 0.0, .max: F32 = 1e+30 }, .grow: struct { .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }, .weight: F32 = 1.0 }, .fixed: F32, .percent: struct { .fraction: F32 = 1.0, .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 } } } = /op/variant union [Attr tag enum { .fit, .grow, .fixed, .percent }] { .fit: struct { .min: F32 = 0.0, .max: F32 = 1e+30 }, .grow: struct { .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }, .weight: F32 = 1.0 }, .fixed: F32, .percent: struct { .fraction: F32 = 1.0, .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 } } } fit (struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }), .height: union [Attr tag enum { .fit, .grow, .fixed, .percent }] { .fit: struct { .min: F32 = 0.0, .max: F32 = 1e+30 }, .grow: struct { .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }, .weight: F32 = 1.0 }, .fixed: F32, .percent: struct { .fraction: F32 = 1.0, .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 } } } = /op/variant union [Attr tag enum { .fit, .grow, .fixed, .percent }] { .fit: struct { .min: F32 = 0.0, .max: F32 = 1e+30 }, .grow: struct { .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }, .weight: F32 = 1.0 }, .fixed: F32, .percent: struct { .fraction: F32 = 1.0, .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 } } } fit (struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }) }` | Sizing policy (defaults to shrink-wrapping label with class padding). |
| `.selected` | `Bool` | Selected visual state flag. |
| `.disabled` | `Bool` | Disabled flag blocking mouse and keyboard activation. |

### `CheckDesc`

```tess
CheckDesc = CheckDesc
```

Configuration descriptor for `checkbox`, `toggle`, and `radio`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.id` | `opt ptr 'Constant slice U8` | Optional static string label ID. |
| `.id_raw` | `opt ElementId` | Optional explicit pre-hashed ID. |
| `.style` | `StylePatch` | Optional local style override applied to the indicator box. |
| `.disabled` | `Bool` | Disabled flag. |

### `ChipDesc`

```tess
ChipDesc = ChipDesc
```

Configuration descriptor for a selectable filter `chip`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.id` | `opt ptr 'Constant slice U8` | Optional static string label ID. |
| `.id_raw` | `opt ElementId` | Optional explicit pre-hashed ID. |
| `.class` | `StyleClassId` | Semantic style class (defaults to `core/class_chip`). |
| `.style` | `StylePatch` | Optional local style overrides. |
| `.disabled` | `Bool` | Disabled flag. |

### `DropdownDesc`

```tess
DropdownDesc = DropdownDesc
```

Configuration descriptor for `dropdown`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.id` | `opt ptr 'Constant slice U8` | Optional static string label ID. |
| `.id_raw` | `opt ElementId` | Optional explicit pre-hashed ID. |
| `.sizing` | `struct { .width: union [Attr tag enum { .fit, .grow, .fixed, .percent }] { .fit: struct { .min: F32 = 0.0, .max: F32 = 1e+30 }, .grow: struct { .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }, .weight: F32 = 1.0 }, .fixed: F32, .percent: struct { .fraction: F32 = 1.0, .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 } } } = /op/variant union [Attr tag enum { .fit, .grow, .fixed, .percent }] { .fit: struct { .min: F32 = 0.0, .max: F32 = 1e+30 }, .grow: struct { .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }, .weight: F32 = 1.0 }, .fixed: F32, .percent: struct { .fraction: F32 = 1.0, .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 } } } fit (struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }), .height: union [Attr tag enum { .fit, .grow, .fixed, .percent }] { .fit: struct { .min: F32 = 0.0, .max: F32 = 1e+30 }, .grow: struct { .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }, .weight: F32 = 1.0 }, .fixed: F32, .percent: struct { .fraction: F32 = 1.0, .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 } } } = /op/variant union [Attr tag enum { .fit, .grow, .fixed, .percent }] { .fit: struct { .min: F32 = 0.0, .max: F32 = 1e+30 }, .grow: struct { .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }, .weight: F32 = 1.0 }, .fixed: F32, .percent: struct { .fraction: F32 = 1.0, .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 } } } fit (struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }) }` | Sizing policy for the trigger button. |
| `.z_index` | `I16` | Floating z-index for the menu popup (defaults to `140`). |
| `.disabled` | `Bool` | Disabled flag. |

### `LabelDesc`

```tess
LabelDesc = LabelDesc
```

Configuration descriptor for `label`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.id` | `opt ptr 'Constant slice U8` | Optional static string label ID. |
| `.class` | `StyleClassId` | Optional style class (for example `core/class_heading` or `core/class_caption`). |
| `.style` | `StylePatch` | Optional local style override. |
| `.text_align` | `enum [Attr backing U8] { .start = 0, .end = 1, .left = 2, .right = 3, .center = 4 }` | Horizontal text alignment. |
| `.wrap` | `Bool` | Enable soft line wrapping. |

### `LinkDesc`

```tess
LinkDesc = LinkDesc
```

Configuration descriptor for an interactive inline `link`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.id` | `opt ptr 'Constant slice U8` | Optional static string label ID. |
| `.id_raw` | `opt ElementId` | Optional explicit pre-hashed ID. |
| `.class` | `StyleClassId` | Semantic style class (defaults to `core/class_link`). |
| `.style` | `StylePatch` | Optional local style override. |
| `.bidi_mode` | `enum [Attr backing U8] { .normal = 0, .isolate = 1, .ltr_override = 2, .rtl_override = 3 }` | Explicit BiDi isolate/override wrapping mode. |

### `ModalDesc`

```tess
ModalDesc = ModalDesc
```

Configuration descriptor for `modal`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.id` | `opt ptr 'Constant slice U8` | Optional static string label ID. |
| `.id_raw` | `opt ElementId` | Optional explicit pre-hashed ID. |
| `.class` | `StyleClassId` | Semantic style class (defaults to `core/class_modal`). |
| `.style` | `StylePatch` | Optional local style override. |
| `.sizing` | `struct { .width: union [Attr tag enum { .fit, .grow, .fixed, .percent }] { .fit: struct { .min: F32 = 0.0, .max: F32 = 1e+30 }, .grow: struct { .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }, .weight: F32 = 1.0 }, .fixed: F32, .percent: struct { .fraction: F32 = 1.0, .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 } } } = /op/variant union [Attr tag enum { .fit, .grow, .fixed, .percent }] { .fit: struct { .min: F32 = 0.0, .max: F32 = 1e+30 }, .grow: struct { .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }, .weight: F32 = 1.0 }, .fixed: F32, .percent: struct { .fraction: F32 = 1.0, .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 } } } fit (struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }), .height: union [Attr tag enum { .fit, .grow, .fixed, .percent }] { .fit: struct { .min: F32 = 0.0, .max: F32 = 1e+30 }, .grow: struct { .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }, .weight: F32 = 1.0 }, .fixed: F32, .percent: struct { .fraction: F32 = 1.0, .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 } } } = /op/variant union [Attr tag enum { .fit, .grow, .fixed, .percent }] { .fit: struct { .min: F32 = 0.0, .max: F32 = 1e+30 }, .grow: struct { .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }, .weight: F32 = 1.0 }, .fixed: F32, .percent: struct { .fraction: F32 = 1.0, .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 } } } fit (struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }) }` | Sizing policy (defaults to constrained width up to 480px). |
| `.backdrop_color` | `opt array 4 F32` | Full-viewport backdrop dim color. |
| `.z_index` | `I16` | Floating z-index (defaults to `300`). |
| `.dismiss_on_escape` | `Bool` | Dismiss automatically when pressing `Escape`. |
| `.dismiss_on_backdrop` | `Bool` | Dismiss automatically when clicking the modal backdrop. |

### `PopoverDesc`

```tess
PopoverDesc = PopoverDesc
```

Configuration descriptor for `popover`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.id` | `opt ptr 'Constant slice U8` | Optional static string label ID. |
| `.id_raw` | `opt ElementId` | Optional explicit pre-hashed ID. |
| `.target_anchor` | `enum [Attr backing U8] { .top_start = 0, .top_center = 1, .top_end = 2, .center_start = 3, .center = 4, .center_end = 5, .bottom_start = 6, .bottom_center = 7, .bottom_end = 8, .top_left = 9, .top_right = 10, .center_left = 11, .center_right = 12, .bottom_left = 13, .bottom_right = 14 }` | Anchor point on the trigger element. |
| `.element_anchor` | `enum [Attr backing U8] { .top_start = 0, .top_center = 1, .top_end = 2, .center_start = 3, .center = 4, .center_end = 5, .bottom_start = 6, .bottom_center = 7, .bottom_end = 8, .top_left = 9, .top_right = 10, .center_left = 11, .center_right = 12, .bottom_left = 13, .bottom_right = 14 }` | Anchor point on the popover surface. |
| `.offset` | `vec 2 F32` | Pixel offset from anchor. |
| `.z_index` | `I16` | Floating z-index (defaults to `120`). |
| `.class` | `StyleClassId` | Style class (defaults to `core/class_popover`). |
| `.style` | `StylePatch` | Optional local style override. |
| `.sizing` | `struct { .width: union [Attr tag enum { .fit, .grow, .fixed, .percent }] { .fit: struct { .min: F32 = 0.0, .max: F32 = 1e+30 }, .grow: struct { .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }, .weight: F32 = 1.0 }, .fixed: F32, .percent: struct { .fraction: F32 = 1.0, .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 } } } = /op/variant union [Attr tag enum { .fit, .grow, .fixed, .percent }] { .fit: struct { .min: F32 = 0.0, .max: F32 = 1e+30 }, .grow: struct { .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }, .weight: F32 = 1.0 }, .fixed: F32, .percent: struct { .fraction: F32 = 1.0, .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 } } } fit (struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }), .height: union [Attr tag enum { .fit, .grow, .fixed, .percent }] { .fit: struct { .min: F32 = 0.0, .max: F32 = 1e+30 }, .grow: struct { .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }, .weight: F32 = 1.0 }, .fixed: F32, .percent: struct { .fraction: F32 = 1.0, .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 } } } = /op/variant union [Attr tag enum { .fit, .grow, .fixed, .percent }] { .fit: struct { .min: F32 = 0.0, .max: F32 = 1e+30 }, .grow: struct { .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }, .weight: F32 = 1.0 }, .fixed: F32, .percent: struct { .fraction: F32 = 1.0, .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 } } } fit (struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }) }` | Sizing policy. |
| `.dismiss_on_outside` | `Bool` | Dismiss automatically when clicking outside the popover. |
| `.dismiss_on_escape` | `Bool` | Dismiss automatically when pressing `Escape`. |

### `ProgressBarDesc`

```tess
ProgressBarDesc = ProgressBarDesc
```

Configuration descriptor for `progressBar`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.id` | `opt ptr 'Constant slice U8` | Optional static string label ID. |
| `.sizing` | `struct { .width: union [Attr tag enum { .fit, .grow, .fixed, .percent }] { .fit: struct { .min: F32 = 0.0, .max: F32 = 1e+30 }, .grow: struct { .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }, .weight: F32 = 1.0 }, .fixed: F32, .percent: struct { .fraction: F32 = 1.0, .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 } } } = /op/variant union [Attr tag enum { .fit, .grow, .fixed, .percent }] { .fit: struct { .min: F32 = 0.0, .max: F32 = 1e+30 }, .grow: struct { .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }, .weight: F32 = 1.0 }, .fixed: F32, .percent: struct { .fraction: F32 = 1.0, .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 } } } fit (struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }), .height: union [Attr tag enum { .fit, .grow, .fixed, .percent }] { .fit: struct { .min: F32 = 0.0, .max: F32 = 1e+30 }, .grow: struct { .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }, .weight: F32 = 1.0 }, .fixed: F32, .percent: struct { .fraction: F32 = 1.0, .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 } } } = /op/variant union [Attr tag enum { .fit, .grow, .fixed, .percent }] { .fit: struct { .min: F32 = 0.0, .max: F32 = 1e+30 }, .grow: struct { .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }, .weight: F32 = 1.0 }, .fixed: F32, .percent: struct { .fraction: F32 = 1.0, .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 } } } fit (struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }) }` | Sizing policy (defaults to full width, 8px height). |
| `.style` | `StylePatch` | Optional track style override. |
| `.fill_style` | `StylePatch` | Optional fill bar style override. |

### `ScrollViewDesc`

```tess
ScrollViewDesc = ScrollViewDesc
```

Configuration descriptor for `scrollView`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.id` | `opt ptr 'Constant slice U8` | Optional static string label ID. |
| `.id_raw` | `opt ElementId` | Optional explicit pre-hashed ID. |
| `.class` | `StyleClassId` | Semantic style class for the scroll container. |
| `.style` | `StylePatch` | Optional local style overrides. |
| `.sizing` | `struct { .width: union [Attr tag enum { .fit, .grow, .fixed, .percent }] { .fit: struct { .min: F32 = 0.0, .max: F32 = 1e+30 }, .grow: struct { .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }, .weight: F32 = 1.0 }, .fixed: F32, .percent: struct { .fraction: F32 = 1.0, .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 } } } = /op/variant union [Attr tag enum { .fit, .grow, .fixed, .percent }] { .fit: struct { .min: F32 = 0.0, .max: F32 = 1e+30 }, .grow: struct { .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }, .weight: F32 = 1.0 }, .fixed: F32, .percent: struct { .fraction: F32 = 1.0, .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 } } } fit (struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }), .height: union [Attr tag enum { .fit, .grow, .fixed, .percent }] { .fit: struct { .min: F32 = 0.0, .max: F32 = 1e+30 }, .grow: struct { .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }, .weight: F32 = 1.0 }, .fixed: F32, .percent: struct { .fraction: F32 = 1.0, .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 } } } = /op/variant union [Attr tag enum { .fit, .grow, .fixed, .percent }] { .fit: struct { .min: F32 = 0.0, .max: F32 = 1e+30 }, .grow: struct { .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }, .weight: F32 = 1.0 }, .fixed: F32, .percent: struct { .fraction: F32 = 1.0, .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 } } } fit (struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }) }` | Sizing policy (defaults to growing along both axes). |
| `.scroll_y` | `Bool` | Enable vertical scrolling. |
| `.scroll_x` | `Bool` | Enable horizontal scrolling. |
| `.show_scrollbar` | `Bool` | Show an interactive vertical scrollbar overlay when content overflows vertically. |
| `.scrollbar_width` | `F32` | Width of the scrollbar track in logical pixels. |

### `SliderDesc`

```tess
SliderDesc = SliderDesc
```

Configuration descriptor for `slider`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.id` | `opt ptr 'Constant slice U8` | Optional static string label ID. |
| `.id_raw` | `opt ElementId` | Optional explicit pre-hashed ID. |
| `.min_val` | `F32` | Minimum slider value. |
| `.max_val` | `F32` | Maximum slider value. |
| `.step` | `F32` | Keyboard arrow increment step (`0.0` defaults to 5% of range). |
| `.sizing` | `struct { .width: union [Attr tag enum { .fit, .grow, .fixed, .percent }] { .fit: struct { .min: F32 = 0.0, .max: F32 = 1e+30 }, .grow: struct { .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }, .weight: F32 = 1.0 }, .fixed: F32, .percent: struct { .fraction: F32 = 1.0, .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 } } } = /op/variant union [Attr tag enum { .fit, .grow, .fixed, .percent }] { .fit: struct { .min: F32 = 0.0, .max: F32 = 1e+30 }, .grow: struct { .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }, .weight: F32 = 1.0 }, .fixed: F32, .percent: struct { .fraction: F32 = 1.0, .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 } } } fit (struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }), .height: union [Attr tag enum { .fit, .grow, .fixed, .percent }] { .fit: struct { .min: F32 = 0.0, .max: F32 = 1e+30 }, .grow: struct { .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }, .weight: F32 = 1.0 }, .fixed: F32, .percent: struct { .fraction: F32 = 1.0, .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 } } } = /op/variant union [Attr tag enum { .fit, .grow, .fixed, .percent }] { .fit: struct { .min: F32 = 0.0, .max: F32 = 1e+30 }, .grow: struct { .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }, .weight: F32 = 1.0 }, .fixed: F32, .percent: struct { .fraction: F32 = 1.0, .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 } } } fit (struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }) }` | Sizing policy (defaults to full width, 24px height). |
| `.disabled` | `Bool` | Disabled flag. |

### `TabBarDesc`

```tess
TabBarDesc = TabBarDesc
```

Configuration descriptor for `tabBar`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.id` | `opt ptr 'Constant slice U8` | Optional static string label ID. |
| `.sizing` | `struct { .width: union [Attr tag enum { .fit, .grow, .fixed, .percent }] { .fit: struct { .min: F32 = 0.0, .max: F32 = 1e+30 }, .grow: struct { .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }, .weight: F32 = 1.0 }, .fixed: F32, .percent: struct { .fraction: F32 = 1.0, .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 } } } = /op/variant union [Attr tag enum { .fit, .grow, .fixed, .percent }] { .fit: struct { .min: F32 = 0.0, .max: F32 = 1e+30 }, .grow: struct { .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }, .weight: F32 = 1.0 }, .fixed: F32, .percent: struct { .fraction: F32 = 1.0, .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 } } } fit (struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }), .height: union [Attr tag enum { .fit, .grow, .fixed, .percent }] { .fit: struct { .min: F32 = 0.0, .max: F32 = 1e+30 }, .grow: struct { .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }, .weight: F32 = 1.0 }, .fixed: F32, .percent: struct { .fraction: F32 = 1.0, .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 } } } = /op/variant union [Attr tag enum { .fit, .grow, .fixed, .percent }] { .fit: struct { .min: F32 = 0.0, .max: F32 = 1e+30 }, .grow: struct { .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }, .weight: F32 = 1.0 }, .fixed: F32, .percent: struct { .fraction: F32 = 1.0, .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 } } } fit (struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }) }` | Sizing policy for the tab bar header row. |
| `.style` | `StylePatch` | Optional local style override for the tab strip container. |

### `TextInputDesc`

```tess
TextInputDesc = TextInputDesc
```

Configuration descriptor for `textInput`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.id` | `opt ptr 'Constant slice U8` | Optional static string label ID. |
| `.id_raw` | `opt ElementId` | Optional explicit pre-hashed ID. |
| `.placeholder` | `ptr 'Constant slice U8` | Placeholder string displayed when the input buffer is empty. |
| `.class` | `StyleClassId` | Semantic style class (defaults to `core/class_input`). |
| `.style` | `StylePatch` | Optional local style override. |
| `.sizing` | `struct { .width: union [Attr tag enum { .fit, .grow, .fixed, .percent }] { .fit: struct { .min: F32 = 0.0, .max: F32 = 1e+30 }, .grow: struct { .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }, .weight: F32 = 1.0 }, .fixed: F32, .percent: struct { .fraction: F32 = 1.0, .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 } } } = /op/variant union [Attr tag enum { .fit, .grow, .fixed, .percent }] { .fit: struct { .min: F32 = 0.0, .max: F32 = 1e+30 }, .grow: struct { .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }, .weight: F32 = 1.0 }, .fixed: F32, .percent: struct { .fraction: F32 = 1.0, .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 } } } fit (struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }), .height: union [Attr tag enum { .fit, .grow, .fixed, .percent }] { .fit: struct { .min: F32 = 0.0, .max: F32 = 1e+30 }, .grow: struct { .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }, .weight: F32 = 1.0 }, .fixed: F32, .percent: struct { .fraction: F32 = 1.0, .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 } } } = /op/variant union [Attr tag enum { .fit, .grow, .fixed, .percent }] { .fit: struct { .min: F32 = 0.0, .max: F32 = 1e+30 }, .grow: struct { .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }, .weight: F32 = 1.0 }, .fixed: F32, .percent: struct { .fraction: F32 = 1.0, .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 } } } fit (struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }) }` | Sizing policy (defaults to growing width, fitting height). |
| `.max_len` | `USize` | Maximum allowed UTF-8 byte length. |
| `.direction` | `opt enum [Attr backing U8] { .ltr = 0, .rtl = 1, .auto = 2 }` | Optional explicit BiDi base direction (`null` uses `.auto` for natural BiDi typing). |
| `.disabled` | `Bool` | Disabled flag blocking edits and focus. |

### `TextInputResult`

```tess
TextInputResult = TextInputResult
```

Return status from `textInput` including caret, selection range, and disjoint rect count.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.changed` | `Bool` | `true` when the text buffer was modified on this frame. |
| `.submitted` | `Bool` | `true` when `Enter` was pressed while focused. |
| `.focused` | `Bool` | `true` when this input currently holds keyboard focus. |
| `.caret_byte` | `USize` | Current caret logical UTF-8 byte offset. |
| `.selection_start` | `USize` | Inclusive selection start logical byte offset. |
| `.selection_end` | `USize` | Exclusive selection end logical byte offset. |
| `.selection_rect_count` | `USize` | Number of visual selection highlight rects produced for the current selection (`>= 2` when BiDi-disjoint). |
| `.interaction` | `struct { .id: ElementId = /op/convert ElementId 0, .rect: Rect = Rect { .x: 0.0, .y: 0.0, .w: 0.0, .h: 0.0 }, .clip_rect: Rect = Rect { .x: 0.0, .y: 0.0, .w: 0.0, .h: 0.0 }, .hovered: Bool = false, .pressed: Bool = false, .clicked: Bool = false, .released: Bool = false, .dragging: Bool = false, .focused: Bool = false, .focus_via_keyboard: Bool = false, .outside_clicked: Bool = false, .scroll_offset: vec 2 F32 = vec 2 F32 [0.0, 0.0], .content_size: vec 2 F32 = vec 2 F32 [0.0, 0.0] }` | Underlying box `Interaction`. |

### `TooltipDesc`

```tess
TooltipDesc = TooltipDesc
```

Configuration descriptor for `tooltip`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.delay_sec` | `F32` | Hover delay in seconds before displaying the tooltip (`0.0` shows immediately). |
| `.target_anchor` | `enum [Attr backing U8] { .top_start = 0, .top_center = 1, .top_end = 2, .center_start = 3, .center = 4, .center_end = 5, .bottom_start = 6, .bottom_center = 7, .bottom_end = 8, .top_left = 9, .top_right = 10, .center_left = 11, .center_right = 12, .bottom_left = 13, .bottom_right = 14 }` | Anchor point on the target element. |
| `.element_anchor` | `enum [Attr backing U8] { .top_start = 0, .top_center = 1, .top_end = 2, .center_start = 3, .center = 4, .center_end = 5, .bottom_start = 6, .bottom_center = 7, .bottom_end = 8, .top_left = 9, .top_right = 10, .center_left = 11, .center_right = 12, .bottom_left = 13, .bottom_right = 14 }` | Anchor point on the tooltip box. |
| `.offset` | `vec 2 F32` | Pixel offset from the anchor point. |
| `.z_index` | `I16` | Floating z-index (defaults to `200`). |
| `.class` | `StyleClassId` | Style class (defaults to `core/class_tooltip`). |

## Constants

### `containers`

```tess
containers : Module
```

### `controls`

```tess
controls : Module
```

### `overlays`

```tess
overlays : Module
```

### `text_input`

```tess
text_input : Module
```

## Functions

### `button`

```tess
button : fun
    $R: Region
    text: ptr R slice U8
    desc: ButtonDesc
-> struct { .id: ElementId = /op/convert ElementId 0, .rect: Rect = Rect { .x: 0.0, .y: 0.0, .w: 0.0, .h: 0.0 }, .clip_rect: Rect = Rect { .x: 0.0, .y: 0.0, .w: 0.0, .h: 0.0 }, .hovered: Bool = false, .pressed: Bool = false, .clicked: Bool = false, .released: Bool = false, .dragging: Bool = false, .focused: Bool = false, .focus_via_keyboard: Bool = false, .outside_clicked: Bool = false, .scroll_offset: vec 2 F32 = vec 2 F32 [0.0, 0.0], .content_size: vec 2 F32 = vec 2 F32 [0.0, 0.0] }
    with [/mem/Read R, Ui]
```

Render a themed interactive push button with mouse click and keyboard `Enter`/`Space` activation.

### `checkbox`

```tess
checkbox : fun
    $Rt: Region
    text: ptr Rt slice U8
    $Rb: Region
    checked: ptr Rb Bool
    desc: CheckDesc
-> Bool
    with [/mem/Read Rt, /mem/Read Rb, /mem/Write Rb, Ui]
```

Render a labeled checkbox mutating `checked` and returning `true` when toggled.

### `chip`

```tess
chip : fun
    $R: Region
    text: ptr R slice U8
    selected: Bool
    desc: ChipDesc
-> struct { .id: ElementId = /op/convert ElementId 0, .rect: Rect = Rect { .x: 0.0, .y: 0.0, .w: 0.0, .h: 0.0 }, .clip_rect: Rect = Rect { .x: 0.0, .y: 0.0, .w: 0.0, .h: 0.0 }, .hovered: Bool = false, .pressed: Bool = false, .clicked: Bool = false, .released: Bool = false, .dragging: Bool = false, .focused: Bool = false, .focus_via_keyboard: Bool = false, .outside_clicked: Bool = false, .scroll_offset: vec 2 F32 = vec 2 F32 [0.0, 0.0], .content_size: vec 2 F32 = vec 2 F32 [0.0, 0.0] }
    with [/mem/Read R, Ui]
```

Render a selectable pill chip using `class_chip` and `.selected` variant styling.

### `divider`

```tess
divider : fun vertical: Bool -> () with [Ui]
```

Render a thin horizontal (`vertical = false`) or vertical (`vertical = true`) divider line.

### `dropdown`

```tess
dropdown : fun
    $Ri: Region
    $Rs: Region
    items: ptr Ri slice ptr Rs slice U8
    $Ra: Region
    selected: ptr Ra USize
    desc: DropdownDesc
-> Bool
    with [/mem/Read Ri, /mem/Read Rs, /mem/Read Ra, /mem/Write Ra, Ui]
```

Render a dropdown selector button with a floating keyboard-navigable menu mutating `selected`.

### `iconButton`

```tess
iconButton : fun
    $R: Region
    glyph_text: ptr R slice U8
    desc_in: ButtonDesc
-> struct { .id: ElementId = /op/convert ElementId 0, .rect: Rect = Rect { .x: 0.0, .y: 0.0, .w: 0.0, .h: 0.0 }, .clip_rect: Rect = Rect { .x: 0.0, .y: 0.0, .w: 0.0, .h: 0.0 }, .hovered: Bool = false, .pressed: Bool = false, .clicked: Bool = false, .released: Bool = false, .dragging: Bool = false, .focused: Bool = false, .focus_via_keyboard: Bool = false, .outside_clicked: Bool = false, .scroll_offset: vec 2 F32 = vec 2 F32 [0.0, 0.0], .content_size: vec 2 F32 = vec 2 F32 [0.0, 0.0] }
    with [/mem/Read R, Ui]
```

Render a compact square icon button with custom glyph or icon text.

### `label`

```tess
label : fun $R: Region, text: ptr R slice U8, desc: LabelDesc -> ElementId
    with [/mem/Read R, Ui]
```

Render a non-interactive text label inheriting active tree typography.

### `link`

```tess
link : fun
    $R: Region
    text: ptr R slice U8
    desc: LinkDesc
-> struct { .id: ElementId = /op/convert ElementId 0, .rect: Rect = Rect { .x: 0.0, .y: 0.0, .w: 0.0, .h: 0.0 }, .clip_rect: Rect = Rect { .x: 0.0, .y: 0.0, .w: 0.0, .h: 0.0 }, .hovered: Bool = false, .pressed: Bool = false, .clicked: Bool = false, .released: Bool = false, .dragging: Bool = false, .focused: Bool = false, .focus_via_keyboard: Bool = false, .outside_clicked: Bool = false, .scroll_offset: vec 2 F32 = vec 2 F32 [0.0, 0.0], .content_size: vec 2 F32 = vec 2 F32 [0.0, 0.0] }
    with [/mem/Read R, Ui]
```

Render an interactive inline hyperlink supporting multi-line/BiDi fragment hit-testing and keyboard activation.

### `modal`

```tess
modal : fun
    $Ro: Region
    open: ptr Ro Bool
    desc: ModalDesc
    $Rest: Row
    body: (fun () -> () with [Ui, ...Rest])
-> Bool
    with [/mem/Read Ro, /mem/Write Ro, Ui, ...Rest]
```

Render a centered modal dialog with backdrop dim, focus trapping, and Escape/backdrop dismissal.

### `popover`

```tess
popover : fun
    anchor_id: ElementId
    $Ro: Region
    open: ptr Ro Bool
    desc: PopoverDesc
    $Rest: Row
    body: (fun () -> () with [Ui, ...Rest])
-> Bool
    with [/mem/Read Ro, /mem/Write Ro, Ui, ...Rest]
```

Render a floating capturing popover anchored to `anchor_id`, mutating `open` on dismissal.

### `progressBar`

```tess
progressBar : fun fraction: F32, desc: ProgressBarDesc -> () with [Ui]
```

Render a horizontal progress bar displaying `fraction` clamped to `[0.0, 1.0]`.

### `radio`

```tess
radio : fun
    $Rt: Region
    text: ptr Rt slice U8
    $Rs: Region
    selected: ptr Rs U32
    option_value: U32
    desc: CheckDesc
-> Bool
    with [/mem/Read Rt, /mem/Read Rs, /mem/Write Rs, Ui]
```

Render a radio option selecting `option_value` into `selected` and returning `true` when changed.

### `richText`

```tess
richText : fun
    desc_in: struct { .id: opt ptr 'Constant slice U8 = null, .id_raw: opt ElementId = null, .id_index: U64 = 0, .class: StyleClassId = /op/convert StyleClassId 0, .style: StylePatch = StylePatch { .padding: null, .gap: null, .cross_gap: null, .bg: null, .border_color: null, .border_widths: null, .corner_radii: null, .shadow: null, .focus_ring_color: null, .focus_ring_width: null, .opacity: null, .font_id: null, .font_size: null, .line_height: null, .letter_spacing: null, .text_color: null, .underline: null, .strikethrough: null, .language: null }, .sizing: struct { .width: union [Attr tag enum { .fit, .grow, .fixed, .percent }] { .fit: struct { .min: F32 = 0.0, .max: F32 = 1e+30 }, .grow: struct { .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }, .weight: F32 = 1.0 }, .fixed: F32, .percent: struct { .fraction: F32 = 1.0, .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 } } } = /op/variant union [Attr tag enum { .fit, .grow, .fixed, .percent }] { .fit: struct { .min: F32 = 0.0, .max: F32 = 1e+30 }, .grow: struct { .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }, .weight: F32 = 1.0 }, .fixed: F32, .percent: struct { .fraction: F32 = 1.0, .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 } } } fit (struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }), .height: union [Attr tag enum { .fit, .grow, .fixed, .percent }] { .fit: struct { .min: F32 = 0.0, .max: F32 = 1e+30 }, .grow: struct { .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }, .weight: F32 = 1.0 }, .fixed: F32, .percent: struct { .fraction: F32 = 1.0, .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 } } } = /op/variant union [Attr tag enum { .fit, .grow, .fixed, .percent }] { .fit: struct { .min: F32 = 0.0, .max: F32 = 1e+30 }, .grow: struct { .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }, .weight: F32 = 1.0 }, .fixed: F32, .percent: struct { .fraction: F32 = 1.0, .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 } } } fit (struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }) } = struct { .width: union [Attr tag enum { .fit, .grow, .fixed, .percent }] { .fit: struct { .min: F32 = 0.0, .max: F32 = 1e+30 }, .grow: struct { .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }, .weight: F32 = 1.0 }, .fixed: F32, .percent: struct { .fraction: F32 = 1.0, .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 } } } = /op/variant union [Attr tag enum { .fit, .grow, .fixed, .percent }] { .fit: struct { .min: F32 = 0.0, .max: F32 = 1e+30 }, .grow: struct { .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }, .weight: F32 = 1.0 }, .fixed: F32, .percent: struct { .fraction: F32 = 1.0, .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 } } } fit (struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }), .height: union [Attr tag enum { .fit, .grow, .fixed, .percent }] { .fit: struct { .min: F32 = 0.0, .max: F32 = 1e+30 }, .grow: struct { .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }, .weight: F32 = 1.0 }, .fixed: F32, .percent: struct { .fraction: F32 = 1.0, .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 } } } = /op/variant union [Attr tag enum { .fit, .grow, .fixed, .percent }] { .fit: struct { .min: F32 = 0.0, .max: F32 = 1e+30 }, .grow: struct { .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }, .weight: F32 = 1.0 }, .fixed: F32, .percent: struct { .fraction: F32 = 1.0, .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 } } } fit (struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }) } { .width: /op/variant union [Attr tag enum { .fit, .grow, .fixed, .percent }] { .fit: struct { .min: F32 = 0.0, .max: F32 = 1e+30 }, .grow: struct { .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }, .weight: F32 = 1.0 }, .fixed: F32, .percent: struct { .fraction: F32 = 1.0, .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 } } } fit (struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }), .height: /op/variant union [Attr tag enum { .fit, .grow, .fixed, .percent }] { .fit: struct { .min: F32 = 0.0, .max: F32 = 1e+30 }, .grow: struct { .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }, .weight: F32 = 1.0 }, .fixed: F32, .percent: struct { .fraction: F32 = 1.0, .bounds: struct { .min: F32 = 0.0, .max: F32 = 1e+30 } = struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 } } } fit (struct { .min: F32 = 0.0, .max: F32 = 1e+30 } { .min: 0.0, .max: 1e+30 }) }, .aspect_ratio: opt F32 = null, .layout: enum [Attr backing U8] { .row = 0, .row_ltr = 1, .row_rtl = 2, .col = 3, .inline_flow = 4 } = .row, .wrap: Bool = false, .justify: enum [Attr backing U8] { .start = 0, .center = 1, .end = 2, .space_between = 3, .space_around = 4, .space_evenly = 5 } = .start, .align_items: enum [Attr backing U8] { .start = 0, .center = 1, .end = 2, .stretch = 3, .baseline = 4 } = .start, .align_content: enum [Attr backing U8] { .start = 0, .center = 1, .end = 2, .space_between = 3, .space_around = 4, .space_evenly = 5 } = .start, .text_align: enum [Attr backing U8] { .start = 0, .end = 1, .left = 2, .right = 3, .center = 4 } = .start, .line_gap: F32 = 0.0, .overflow_wrap: enum [Attr backing U8] { .normal = 0, .break_word = 1 } = .normal, .direction: opt enum [Attr backing U8] { .ltr = 0, .rtl = 1, .auto = 2 } = null, .clip: struct { .clip_x: Bool = false, .clip_y: Bool = false, .scroll_x: Bool = false, .scroll_y: Bool = false } = struct { .clip_x: Bool = false, .clip_y: Bool = false, .scroll_x: Bool = false, .scroll_y: Bool = false } { .clip_x: false, .clip_y: false, .scroll_x: false, .scroll_y: false }, .floating: opt struct { .attach_to: union [Attr tag enum { .parent, .root, .pointer, .element }] { .parent: (), .root: (), .pointer: (), .element: ElementId } = /op/variant union [Attr tag enum { .parent, .root, .pointer, .element }] { .parent: (), .root: (), .pointer: (), .element: ElementId } parent (), .element_anchor: enum [Attr backing U8] { .top_start = 0, .top_center = 1, .top_end = 2, .center_start = 3, .center = 4, .center_end = 5, .bottom_start = 6, .bottom_center = 7, .bottom_end = 8, .top_left = 9, .top_right = 10, .center_left = 11, .center_right = 12, .bottom_left = 13, .bottom_right = 14 } = .top_start, .target_anchor: enum [Attr backing U8] { .top_start = 0, .top_center = 1, .top_end = 2, .center_start = 3, .center = 4, .center_end = 5, .bottom_start = 6, .bottom_center = 7, .bottom_end = 8, .top_left = 9, .top_right = 10, .center_left = 11, .center_right = 12, .bottom_left = 13, .bottom_right = 14 } = .bottom_start, .offset: vec 2 F32 = vec 2 F32 [0.0, 0.0], .expand: vec 2 F32 = vec 2 F32 [0.0, 0.0], .z_index: I16 = 1, .clip_to: enum [Attr backing U8] { .none = 0, .attached_parent = 1 } = .none, .pointer_mode: enum [Attr backing U8] { .capture = 0, .passthrough = 1 } = .capture, .collision: enum [Attr backing U8] { .none = 0, .clamp = 1, .flip_x = 2, .flip_y = 3, .flip_and_clamp = 4 } = .flip_and_clamp, .viewport_margin: F32 = 8.0, .modal: Bool = false, .backdrop_color: opt array 4 F32 = null } = null, .interactive: Bool = false, .focusable: Bool = false, .selected: Bool = false, .disabled: Bool = false, .cursor: opt enum [Attr backing U8] { .default = 0, .pointer = 1, .text = 2, .resize_ew = 3, .resize_ns = 4, .grab = 5, .grabbing = 6, .not_allowed = 7 } = null }
    $O: Type
    $Rest: Row
    body: (fun () -> O with [Ui, ...Rest])
-> O
    with [Ui, ...Rest]
```

Open a rich BiDi inline paragraph container (`core/flow`).

### `scrollView`

```tess
scrollView : fun
    desc: ScrollViewDesc
    $Rest: Row
    body: (fun () -> () with [Ui, ...Rest])
-> struct { .id: ElementId = /op/convert ElementId 0, .rect: Rect = Rect { .x: 0.0, .y: 0.0, .w: 0.0, .h: 0.0 }, .clip_rect: Rect = Rect { .x: 0.0, .y: 0.0, .w: 0.0, .h: 0.0 }, .hovered: Bool = false, .pressed: Bool = false, .clicked: Bool = false, .released: Bool = false, .dragging: Bool = false, .focused: Bool = false, .focus_via_keyboard: Bool = false, .outside_clicked: Bool = false, .scroll_offset: vec 2 F32 = vec 2 F32 [0.0, 0.0], .content_size: vec 2 F32 = vec 2 F32 [0.0, 0.0] }
    with [Ui, ...Rest]
```

Render a scrollable viewport with automatic wheel scrolling and a draggable vertical scrollbar overlay.

### `slider`

```tess
slider : fun $Rv: Region, value: ptr Rv F32, desc: SliderDesc -> Bool
    with [/mem/Read Rv, /mem/Write Rv, Ui]
```

Render an RTL-aware horizontal slider with pointer-capture dragging and keyboard arrow stepping.

### `tabBar`

```tess
tabBar : fun
    $Rl: Region
    $Rs: Region
    labels: ptr Rl slice ptr Rs slice U8
    $Ra: Region
    active_idx: ptr Ra USize
    desc: TabBarDesc
-> Bool
    with [/mem/Read Rl, /mem/Read Rs, /mem/Read Ra, /mem/Write Ra, Ui]
```

Render a focusable horizontal tab strip supporting mouse clicks and `Left`/`Right` arrow navigation.

### `textInput`

```tess
textInput : fun
    $Rb: Region
    $Ra: Region
    buf: ptr Rb (ArrayList Ra U8)
    desc: TextInputDesc
-> TextInputResult
    with [
        /ctrl/Err
        /mem/Read Rb
        /mem/Read Ra
        /mem/Write Rb
        /mem/Write Ra
        Alloc Ra
        Ui
    ]
```

Render a single-line BiDi-aware editable text field mutating `buf`.

### `toggle`

```tess
toggle : fun
    $Rt: Region
    text: ptr Rt slice U8
    $Rb: Region
    on: ptr Rb Bool
    desc: CheckDesc
-> Bool
    with [/mem/Read Rt, /mem/Read Rb, /mem/Write Rb, Ui]
```

Render a pill toggle switch mutating `on` and returning `true` when toggled.

### `tooltip`

```tess
tooltip : fun
    target: struct { .id: ElementId = /op/convert ElementId 0, .rect: Rect = Rect { .x: 0.0, .y: 0.0, .w: 0.0, .h: 0.0 }, .clip_rect: Rect = Rect { .x: 0.0, .y: 0.0, .w: 0.0, .h: 0.0 }, .hovered: Bool = false, .pressed: Bool = false, .clicked: Bool = false, .released: Bool = false, .dragging: Bool = false, .focused: Bool = false, .focus_via_keyboard: Bool = false, .outside_clicked: Bool = false, .scroll_offset: vec 2 F32 = vec 2 F32 [0.0, 0.0], .content_size: vec 2 F32 = vec 2 F32 [0.0, 0.0] }
    $R: Region
    text: ptr R slice U8
    desc: TooltipDesc
-> Bool
    with [/mem/Read R, Ui]
```

Display a non-capturing floating tooltip attached to `target` after hovering for `delay_sec`.


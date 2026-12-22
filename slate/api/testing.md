# Module `/slate/testing`

Freestanding headless testing driver, deterministic monospace `TextShaper`, synthetic
input pump, and layout invariant assertions for Slate (`native` and `wasm32`).

| Item | Kind | Summary |
| --- | --- | --- |
| [`MonospaceShaper`](#monospaceshaper) | Type | Deterministic monospace `TextShaper` with optional synthetic `unsafe_to_break` ligature mode. |
| [`TestHarness`](#testharness) | Type | Headless multi-frame UI test driver wrapping `UiContext R` and a `MonospaceShaper`. |
| [`expectApprox`](#expectapprox) | Function | Assert that two floats are within `eps` of each other. |
| [`expectContained`](#expectcontained) | Function | Assert that `inner` lies completely inside `outer` within tolerance `eps`. |
| [`expectDisjoint`](#expectdisjoint) | Function | Assert that two rectangles do not overlap (allowing touching edges within `eps`). |
| [`expectValidCommands`](#expectvalidcommands) | Function | Assert that all `scissor_push`/`scissor_pop` pairs balance and all `GlyphRunCmd` ranges are valid. |

## Types

### `MonospaceShaper`

```tess
MonospaceShaper = newtype struct { .char_w: F32 = 8.0, .ascent: F32 = 12.0, .descent: F32 = -4.0, .line_gap: F32 = 0.0, .synthetic_ligatures: Bool = false, .shape_calls: U32 = 0 }
```

Deterministic monospace `TextShaper` with optional synthetic `unsafe_to_break` ligature mode.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.char_w` | `F32` | Horizontal advance width per codepoint in logical pixels. |
| `.ascent` | `F32` | Ascent above baseline in logical pixels. |
| `.descent` | `F32` | Descent below baseline (negative downward) in logical pixels. |
| `.line_gap` | `F32` | Extra recommended line gap in logical pixels. |
| `.synthetic_ligatures` | `Bool` | When `true`, collapses ASCII `"fi"` into a single `unsafe_to_break` ligature glyph (`gid = 0xF001`) and applies a synthetic joining width change across `"xy"` to exercise Pass 3 boundary re-shaping. |
| `.shape_calls` | `U32` | Counter incremented every time `shapeRun` is invoked (useful for verifying boundary re-shapes). |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `default` | `MonospaceShaper` | Default `8x16` monospace shaper. |
| `withLigatures` | `MonospaceShaper` | Monospace shaper with synthetic `"fi"` ligature and `unsafe_to_break` flags enabled. |
| `metrics` | `fun $Rs: Region, self: ptr Rs MonospaceShaper, font_size: F32 -> FontMetrics with [/mem/Read Rs]` | Compute metrics scaled proportionally relative to a `16.0 px` baseline size. |
| `run` | `fun $Rs: Region, self: ptr Rs MonospaceShaper, $O: Type, $Rest: Row, body: (fun () -> O with [TextShaper, ...Rest]) -> O with [/mem/Read Rs, /mem/Write Rs, ...Rest]` | Discharge `effect TextShaper` against this deterministic monospace shaper. |

### `TestHarness`

```tess
TestHarness : fun R: Region -> Type
```

Headless multi-frame UI test driver wrapping `UiContext R` and a `MonospaceShaper`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.ctx` | `UiContext R` | Underlying immediate-mode Slate UI context. |
| `.shaper` | `MonospaceShaper` | Deterministic monospace shaper used when running headless frames. |
| `.input` | `FrameInput` | Stateful synthetic input snapshot mutated between frames. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun viewport_w: F32, viewport_h: F32 -> TestHarness R with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R]` | Construct a headless `TestHarness R` for a `(viewport_w, viewport_h)` logical canvas. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (TestHarness R) -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Release owned `UiContext` memory. |
| `step` | `fun $Rs: Region, self: ptr Rs (TestHarness R), $O: Type, $Rest: Row, body: (fun () -> O with [Ui, ...Rest]) -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R, ...Rest]` | Run one complete UI frame with the current `input`, validate scissor/glyph invariants, and reset edge queues. |
| `moveTo` | `fun $Rs: Region, self: ptr Rs (TestHarness R), x: F32, y: F32, $O: Type, $Rest: Row, body: (fun () -> O with [Ui, ...Rest]) -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R, ...Rest]` | Move synthetic pointer to `(x, y)` and run one frame. |
| `clickAt` | `fun $Rs: Region, self: ptr Rs (TestHarness R), x: F32, y: F32, $O: Type, $Rest: Row, body: (fun () -> O with [Ui, ...Rest]) -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R, ...Rest]` | Click at `(x, y)` across two frames (press frame + release frame). |
| `pressKey` | `fun $Rs: Region, self: ptr Rs (TestHarness R), key: U16, mods: Modifiers, $O: Type, $Rest: Row, body: (fun () -> O with [Ui, ...Rest]) -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R, ...Rest]` | Press a key with `mods` and run one frame. |
| `typeUtf8` | `fun $Rs: Region, self: ptr Rs (TestHarness R), $Rt: Region, text: ptr Rt slice U8, $O: Type, $Rest: Row, body: (fun () -> O with [Ui, ...Rest]) -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Rt, Alloc R, ...Rest]` | Enqueue UTF-8 typed characters and run one frame. |
| `rectOf` | `fun $Rs: Region, self: ptr Rs (TestHarness R), id: ElementId -> opt Rect with [/mem/Read R, /mem/Read Rs]` | Query the resolved bounding rectangle of `id` from the last completed frame. |

## Functions

### `expectApprox`

```tess
expectApprox : fun actual: F32, expected: F32, eps: F32 -> () with [/ctrl/Err]
```

Assert that two floats are within `eps` of each other.

### `expectContained`

```tess
expectContained : fun outer: Rect, inner: Rect, eps: F32 -> () with [/ctrl/Err]
```

Assert that `inner` lies completely inside `outer` within tolerance `eps`.

### `expectDisjoint`

```tess
expectDisjoint : fun a: Rect, b: Rect, eps: F32 -> () with [/ctrl/Err]
```

Assert that two rectangles do not overlap (allowing touching edges within `eps`).

### `expectValidCommands`

```tess
expectValidCommands : fun
    $Rc: Region
    cmd_sl: ptr Rc slice RenderCommand
    $Rg: Region
    glyphs: ptr Rg slice ShapedGlyph
-> ()
    with [/ctrl/Err, /mem/Read Rc, /mem/Read Rg]
```

Assert that all `scissor_push`/`scissor_pop` pairs balance and all `GlyphRunCmd` ranges are valid.


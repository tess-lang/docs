# Module `/mosaic/sdk/render`

Dual-target compiler-lowered `Render` SDK effect (`effect [/attr/abi "mosaic.render"]`),
portable 2D instanced quad command queue, and native `runRender` handler.

| Item | Kind | Summary |
| --- | --- | --- |
| [`Color`](#color) | Type | Four-component single-precision floating-point vector. |
| [`QuadCmd`](#quadcmd) | Type | 64-byte target-invariant quad command shared across Wasm32 guests and native host. |
| [`Render`](#render) | Effect | Compiler-lowered boundary effect (`"mosaic.render"`) for 2D batched quad rendering. |
| [`RenderQueue`](#renderqueue) | Type |  |
| [`atlasImage`](#atlasimage) | Function |  |
| [`defaultSampler`](#defaultsampler) | Function |  |
| [`runRender`](#runrender) | Function | Discharge `Render` directly against a host `RenderQueue 'C`. |
| [`setCamera`](#setcamera) | Function |  |
| [`setClearColor`](#setclearcolor) | Function |  |
| [`submitQuad`](#submitquad) | Function |  |
| [`submitRect`](#submitrect) | Function | Emit a solid untextured rectangle at `pos`, `size`, layer `z`, and `color`. |
| [`viewportSize`](#viewportsize) | Function |  |
| [`whiteImage`](#whiteimage) | Function |  |

## Effects

### `Render`

```tess
Render = effect
```

Compiler-lowered boundary effect (`"mosaic.render"`) for 2D batched quad rendering.

**Operations**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `setClearColor` | `fun F32, F32, F32, F32 -> ()` |  |
| `setCamera` | `fun F32, F32, F32 -> ()` |  |
| `submitQuadRaw` | `fun $R: Region, ptr R slice U8 -> () with [/mem/Read R]` |  |
| `viewportWidth` | `fun () -> U32` |  |
| `viewportHeight` | `fun () -> U32` |  |
| `atlasImage` | `fun () -> U32` |  |
| `whiteImage` | `fun () -> U32` |  |
| `defaultSampler` | `fun () -> U32` |  |

## Types

### `Color`

```tess
Color = Color
```

Four-component single-precision floating-point vector.

### `QuadCmd`

```tess
QuadCmd = QuadCmd
```

64-byte target-invariant quad command shared across Wasm32 guests and native host.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.pos` | `Vec2` |  |
| `.size` | `Vec2` |  |
| `.uv` | `Color` |  |
| `.color` | `Color` |  |
| `.z` | `F32` |  |
| `.rot` | `F32` |  |
| `.image_handle` | `U32` |  |
| `.sampler_handle` | `U32` |  |

### `RenderQueue`

```tess
RenderQueue : fun RM: Region -> Type
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.clear_color` | `Color` |  |
| `.viewport` | `Vec2u` |  |
| `.camera_pos` | `Vec2` |  |
| `.camera_zoom` | `F32` |  |
| `.atlas_image` | `U32` |  |
| `.white_image` | `U32` |  |
| `.default_sampler` | `U32` |  |
| `.quads` | `ArrayList RM QuadCmd` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `RenderQueue RM` |  |
| `deinit` | `fun $R: Region, self: ptr R (RenderQueue RM) -> () with [/mem/Read R, /mem/Write R, Alloc RM]` |  |
| `clearFrame` | `fun $R: Region, self: ptr R (RenderQueue RM) -> () with [/mem/Read R, /mem/Write R]` |  |
| `setHandles` | `fun $R: Region, self: ptr R (RenderQueue RM), atlas_img: U32, white_img: U32, default_samp: U32, viewport: Vec2u -> () with [/mem/Write R]` |  |
| `submitQuad` | `fun $R: Region, self: ptr R (RenderQueue RM), q: QuadCmd -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` |  |
| `quadCount` | `fun $R: Region, self: ptr R (RenderQueue RM) -> USize with [/mem/Read R]` |  |
| `quadAt` | `fun $R: Region, self: ptr R (RenderQueue RM), idx: USize -> QuadCmd with [/ctrl/Err, /mem/Read RM, /mem/Read R]` |  |

## Functions

### `atlasImage`

```tess
atlasImage : fun () -> U32 with [Render]
```

### `defaultSampler`

```tess
defaultSampler : fun () -> U32 with [Render]
```

### `runRender`

```tess
runRender : fun
    rq: ptr 'C (RenderQueue 'C)
    $O: Type
    $Rest: Row
    body: (fun () -> O with [Render, ...Rest])
-> O
    with [/ctrl/Err, /mem/Read 'C, /mem/Write 'C, Alloc 'C, ...Rest]
```

Discharge `Render` directly against a host `RenderQueue 'C`.

### `setCamera`

```tess
setCamera : fun pos: Vec2, zoom: F32 -> () with [Render]
```

### `setClearColor`

```tess
setClearColor : fun c: Color -> () with [Render]
```

### `submitQuad`

```tess
submitQuad : fun q: QuadCmd -> () with [Render]
```

### `submitRect`

```tess
submitRect : fun pos: Vec2, size: Vec2, z: F32, color: Color -> () with [Render]
```

Emit a solid untextured rectangle at `pos`, `size`, layer `z`, and `color`.

### `viewportSize`

```tess
viewportSize : fun () -> Vec2u with [Render]
```

### `whiteImage`

```tess
whiteImage : fun () -> U32 with [Render]
```


# Module `/mosaic/frame`

frame lifetime and double-buffered in-flight slot utilities

| Item | Kind | Summary |
| --- | --- | --- |
| [`FrameId`](#frameid) | Type |  |
| [`InFlightArray`](#inflightarray) | Type |  |
| [`idFromIndex`](#idfromindex) | Function |  |
| [`max_in_flight`](#max_in_flight) | Constant |  |
| [`max_in_flight_u32`](#max_in_flight_u32) | Constant |  |

## Types

### `FrameId`

```tess
FrameId = U32
```

### `InFlightArray`

```tess
InFlightArray : fun T: Type -> Type
```

## Constants

### `max_in_flight`

```tess
max_in_flight : USize
```

### `max_in_flight_u32`

```tess
max_in_flight_u32 : U32
```

## Functions

### `idFromIndex`

```tess
idFromIndex : fun frame_index: U64 -> U32
```


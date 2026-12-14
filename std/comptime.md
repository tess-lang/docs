# Module `/comptime`

Compile-time type constructors (`bitInt`, `bitFloat`, `rangeInt`, `rangeFloat`).

| Item | Kind | Summary |
| --- | --- | --- |
| [`bitFloat`](#bitfloat) | Type | Constructs an IEEE 754 binary floating-point type with bit width `16`, `32`, `64`, or `128`. |
| [`bitInt`](#bitint) | Type | Constructs a fixed-width integer type with the given signedness and bit width (`1..=256`). |
| [`embedAsset`](#embedasset) | Constant | Compiles a pure data file (`*.data.tess`/`*.asset.tess`) into a zero-copy `'Constant` value (`ptr 'Constant T`) or embeds a `.tesspack` bundle as `/asset/PackView 'Constant`. |
| [`embedFile`](#embedfile) | Constant | Embeds the raw bytes of a file at compile time (path resolved relative to the current source file) as `ptr 'Constant (array N [/attr/sentinel 0] U8)`. |
| [`rangeFloat`](#rangefloat) | Type | Constructs a bounded floating-point range type `lo ..= hi` (normalizes to `Never` when `lo > hi`; rejects `NaN` bounds). |
| [`rangeInt`](#rangeint) | Type | Constructs a bounded integer range type `lo ..= hi` (normalizes to `Never` when `lo > hi`). |

## Types

### `bitFloat`

```tess
bitFloat : fun erase Nat -> Type
```

Constructs an IEEE 754 binary floating-point type with bit width `16`, `32`, `64`, or `128`.

### `bitInt`

```tess
bitInt : fun erase Bool, erase Nat -> Type
```

Constructs a fixed-width integer type with the given signedness and bit width (`1..=256`).

### `rangeFloat`

```tess
rangeFloat : fun erase Float, erase Float -> Type
```

Constructs a bounded floating-point range type `lo ..= hi` (normalizes to `Never` when `lo > hi`; rejects `NaN` bounds).

### `rangeInt`

```tess
rangeInt : fun erase Int, erase Int -> Type
```

Constructs a bounded integer range type `lo ..= hi` (normalizes to `Never` when `lo > hi`).

## Constants

### `embedAsset`

```tess
embedAsset : Any
```

Compiles a pure data file (`*.data.tess`/`*.asset.tess`) into a zero-copy `'Constant` value (`ptr 'Constant T`) or embeds a `.tesspack` bundle as `/asset/PackView 'Constant`.

### `embedFile`

```tess
embedFile : Any
```

Embeds the raw bytes of a file at compile time (path resolved relative to the current source file) as `ptr 'Constant (array N [/attr/sentinel 0] U8)`.


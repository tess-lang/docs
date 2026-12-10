# Module `/bits`

Polymorphic shift-wrapping, bit-rotation, bit-counting, and bitflag utilities (`/bits/*`).

| Item | Kind | Summary |
| --- | --- | --- |
| [`bshlWrap`](#bshlwrap) | Function | Wrapping left shift (`a` shifted left by `b mod bit_width`). |
| [`bshrWrap`](#bshrwrap) | Function | Wrapping right shift (`a` shifted right by `b mod bit_width`; arithmetic for signed, logical for unsigned). |
| [`clearFlag`](#clearflag) | Function | Returns `flags` with all bits of `mask` cleared. |
| [`clz`](#clz) | Function | Count leading zero bits in `a`. |
| [`ctz`](#ctz) | Function | Count trailing zero bits in `a`. |
| [`hasAllFlags`](#hasallflags) | Function | Returns `true` when every bit of `mask` is set in `flags`. |
| [`hasFlag`](#hasflag) | Function | Returns `true` when any bit of `mask` is set in `flags`. |
| [`popcnt`](#popcnt) | Function | Count the number of set (`1`) bits (population count) in `a`. |
| [`rotl`](#rotl) | Function | Rotate bits of `a` left by `b mod bit_width`. |
| [`rotr`](#rotr) | Function | Rotate bits of `a` right by `b mod bit_width`. |

## Functions

### `bshlWrap`

```tess
bshlWrap : fun $T: Type, a: T, b: T -> T
```

Wrapping left shift (`a` shifted left by `b mod bit_width`).

### `bshrWrap`

```tess
bshrWrap : fun $T: Type, a: T, b: T -> T
```

Wrapping right shift (`a` shifted right by `b mod bit_width`; arithmetic for signed, logical for unsigned).

### `clearFlag`

```tess
clearFlag : fun $T: Type, flags: T, mask: T -> T
```

Returns `flags` with all bits of `mask` cleared.

### `clz`

```tess
clz : fun $T: Type, a: T -> T
```

Count leading zero bits in `a`.

### `ctz`

```tess
ctz : fun $T: Type, a: T -> T
```

Count trailing zero bits in `a`.

### `hasAllFlags`

```tess
hasAllFlags : fun $T: Type, flags: T, mask: T -> Bool
```

Returns `true` when every bit of `mask` is set in `flags`.

### `hasFlag`

```tess
hasFlag : fun $T: Type, flags: T, mask: T -> Bool
```

Returns `true` when any bit of `mask` is set in `flags`.

### `popcnt`

```tess
popcnt : fun $T: Type, a: T -> T
```

Count the number of set (`1`) bits (population count) in `a`.

### `rotl`

```tess
rotl : fun $T: Type, a: T, b: T -> T
```

Rotate bits of `a` left by `b mod bit_width`.

### `rotr`

```tess
rotr : fun $T: Type, a: T, b: T -> T
```

Rotate bits of `a` right by `b mod bit_width`.


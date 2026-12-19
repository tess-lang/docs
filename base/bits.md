# Module `/bits`

Polymorphic bit manipulation, alignment, endian, LEB128, and byte-cursor utilities (`/bits/*`).

| Item | Kind | Summary |
| --- | --- | --- |
| [`ByteReader`](#bytereader) | Type | Bounds-checked cursor for decoding binary payloads from a byte slice. |
| [`alignUp`](#alignup) | Function | Round `v` up to the next multiple of power-of-two `align` (returns `v` when `align <= 1`). |
| [`appendBeU16`](#appendbeu16) | Function | Append a big-endian unsigned 16-bit integer `v` to `out`. |
| [`appendBeU32`](#appendbeu32) | Function | Append a big-endian unsigned 32-bit integer `v` to `out`. |
| [`appendBeU64`](#appendbeu64) | Function | Append a big-endian unsigned 64-bit integer `v` to `out`. |
| [`appendLeU16`](#appendleu16) | Function | Append a little-endian unsigned 16-bit integer `v` to `out`. |
| [`appendLeU32`](#appendleu32) | Function | Append a little-endian unsigned 32-bit integer `v` to `out`. |
| [`appendLeU64`](#appendleu64) | Function | Append a little-endian unsigned 64-bit integer `v` to `out`. |
| [`appendSleb128`](#appendsleb128) | Function | Append a signed LEB128-encoded 64-bit integer `v_in` to `out`. |
| [`appendUleb128`](#appenduleb128) | Function | Append an unsigned LEB128-encoded 64-bit integer `v_in` to `out`. |
| [`bshlWrap`](#bshlwrap) | Function | Wrapping left shift (`a` shifted left by `b mod bit_width`). |
| [`bshrWrap`](#bshrwrap) | Function | Wrapping right shift (`a` shifted right by `b mod bit_width`; arithmetic for signed, logical for unsigned). |
| [`clearFlag`](#clearflag) | Function | Returns `flags` with all bits of `mask` cleared. |
| [`clz`](#clz) | Function | Count leading zero bits in `a`. |
| [`ctz`](#ctz) | Function | Count trailing zero bits in `a`. |
| [`hasAllFlags`](#hasallflags) | Function | Returns `true` when every bit of `mask` is set in `flags`. |
| [`hasFlag`](#hasflag) | Function | Returns `true` when any bit of `mask` is set in `flags`. |
| [`popcnt`](#popcnt) | Function | Count the number of set (`1`) bits (population count) in `a`. |
| [`readBeU16`](#readbeu16) | Function | Read a big-endian unsigned 16-bit integer from `bytes` starting at byte index `off`. |
| [`readBeU32`](#readbeu32) | Function | Read a big-endian unsigned 32-bit integer from `bytes` starting at byte index `off`. |
| [`readBeU64`](#readbeu64) | Function | Read a big-endian unsigned 64-bit integer from `bytes` starting at byte index `off`. |
| [`readLeU16`](#readleu16) | Function | Read a little-endian unsigned 16-bit integer from `bytes` starting at byte index `off`. |
| [`readLeU32`](#readleu32) | Function | Read a little-endian unsigned 32-bit integer from `bytes` starting at byte index `off`. |
| [`readLeU64`](#readleu64) | Function | Read a little-endian unsigned 64-bit integer from `bytes` starting at byte index `off`. |
| [`rotl`](#rotl) | Function | Rotate bits of `a` left by `b mod bit_width`. |
| [`rotr`](#rotr) | Function | Rotate bits of `a` right by `b mod bit_width`. |
| [`writeBeU16`](#writebeu16) | Function | Write a big-endian unsigned 16-bit integer `v` into `bytes` starting at byte index `off`. |
| [`writeBeU32`](#writebeu32) | Function | Write a big-endian unsigned 32-bit integer `v` into `bytes` starting at byte index `off`. |
| [`writeBeU64`](#writebeu64) | Function | Write a big-endian unsigned 64-bit integer `v` into `bytes` starting at byte index `off`. |
| [`writeLeU16`](#writeleu16) | Function | Write a little-endian unsigned 16-bit integer `v` into `bytes` starting at byte index `off`. |
| [`writeLeU32`](#writeleu32) | Function | Write a little-endian unsigned 32-bit integer `v` into `bytes` starting at byte index `off`. |
| [`writeLeU64`](#writeleu64) | Function | Write a little-endian unsigned 64-bit integer `v` into `bytes` starting at byte index `off`. |

## Types

### `ByteReader`

```tess
ByteReader : fun R: Region -> Type
```

Bounds-checked cursor for decoding binary payloads from a byte slice.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.src` | `ptr R slice U8` | Underlying source byte slice. |
| `.pos` | `USize` | Current byte offset into `src`. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun src: ptr R slice U8 -> ByteReader R` | Create a reader positioned at byte `0` of `src`. |
| `remaining` | `fun $Rs: Region, self: ptr Rs (ByteReader R) -> USize with [/mem/Read Rs]` | Number of unread bytes remaining in the buffer. |
| `isAtEnd` | `fun $Rs: Region, self: ptr Rs (ByteReader R) -> Bool with [/mem/Read Rs]` | Returns `true` when all bytes have been consumed. |
| `readBytes` | `fun $Rs: Region, self: ptr Rs (ByteReader R), n: USize -> ptr R slice U8 with [/ctrl/Reject, /mem/Write Rs, /mem/Read Rs]` | Advance and return the next `n` bytes, unwinding `/ctrl/Reject` if truncated. |
| `readU8` | `fun $Rs: Region, self: ptr Rs (ByteReader R) -> U8 with [/ctrl/Reject, /mem/Read R, /mem/Write Rs, /mem/Read Rs]` | Read one unsigned byte, unwinding `/ctrl/Reject` if at end. |
| `readLeU16` | `fun $Rs: Region, self: ptr Rs (ByteReader R) -> U16 with [/ctrl/Reject, /mem/Read R, /mem/Write Rs, /mem/Read Rs]` | Read a little-endian `U16`, unwinding `/ctrl/Reject` if fewer than 2 bytes remain. |
| `readLeU32` | `fun $Rs: Region, self: ptr Rs (ByteReader R) -> U32 with [/ctrl/Reject, /mem/Read R, /mem/Write Rs, /mem/Read Rs]` | Read a little-endian `U32`, unwinding `/ctrl/Reject` if fewer than 4 bytes remain. |
| `readLeU64` | `fun $Rs: Region, self: ptr Rs (ByteReader R) -> U64 with [/ctrl/Reject, /mem/Read R, /mem/Write Rs, /mem/Read Rs]` | Read a little-endian `U64`, unwinding `/ctrl/Reject` if fewer than 8 bytes remain. |
| `readBeU16` | `fun $Rs: Region, self: ptr Rs (ByteReader R) -> U16 with [/ctrl/Reject, /mem/Read R, /mem/Write Rs, /mem/Read Rs]` | Read a big-endian `U16`, unwinding `/ctrl/Reject` if fewer than 2 bytes remain. |
| `readBeU32` | `fun $Rs: Region, self: ptr Rs (ByteReader R) -> U32 with [/ctrl/Reject, /mem/Read R, /mem/Write Rs, /mem/Read Rs]` | Read a big-endian `U32`, unwinding `/ctrl/Reject` if fewer than 4 bytes remain. |
| `readBeU64` | `fun $Rs: Region, self: ptr Rs (ByteReader R) -> U64 with [/ctrl/Reject, /mem/Read R, /mem/Write Rs, /mem/Read Rs]` | Read a big-endian `U64`, unwinding `/ctrl/Reject` if fewer than 8 bytes remain. |
| `readUleb128` | `fun $Rs: Region, self: ptr Rs (ByteReader R) -> U64 with [/ctrl/Reject, /mem/Read R, /mem/Write Rs, /mem/Read Rs]` | Decode an unsigned LEB128 integer (up to 64 bits), unwinding `/ctrl/Reject` on truncation or overflow. |
| `readSleb128` | `fun $Rs: Region, self: ptr Rs (ByteReader R) -> I64 with [/ctrl/Reject, /mem/Read R, /mem/Write Rs, /mem/Read Rs]` | Decode a signed LEB128 integer (up to 64 bits), unwinding `/ctrl/Reject` on truncation or overflow. |

## Functions

### `alignUp`

```tess
alignUp : fun $T: Type, v: T, align: T -> T
```

Round `v` up to the next multiple of power-of-two `align` (returns `v` when `align <= 1`).

### `appendBeU16`

```tess
appendBeU16 : fun
    $Ro: Region
    $R: Region
    out: ptr Ro (ArrayList R U8)
    v: U16
-> ()
    with [
        /ctrl/Err
        /mem/Write Ro
        /mem/Read Ro
        /mem/Read R
        /mem/Write R
        Alloc R
    ]
```

Append a big-endian unsigned 16-bit integer `v` to `out`.

### `appendBeU32`

```tess
appendBeU32 : fun
    $Ro: Region
    $R: Region
    out: ptr Ro (ArrayList R U8)
    v: U32
-> ()
    with [
        /ctrl/Err
        /mem/Write Ro
        /mem/Read Ro
        /mem/Read R
        /mem/Write R
        Alloc R
    ]
```

Append a big-endian unsigned 32-bit integer `v` to `out`.

### `appendBeU64`

```tess
appendBeU64 : fun
    $Ro: Region
    $R: Region
    out: ptr Ro (ArrayList R U8)
    v: U64
-> ()
    with [
        /ctrl/Err
        /mem/Write Ro
        /mem/Read Ro
        /mem/Read R
        /mem/Write R
        Alloc R
    ]
```

Append a big-endian unsigned 64-bit integer `v` to `out`.

### `appendLeU16`

```tess
appendLeU16 : fun
    $Ro: Region
    $R: Region
    out: ptr Ro (ArrayList R U8)
    v: U16
-> ()
    with [
        /ctrl/Err
        /mem/Write Ro
        /mem/Read Ro
        /mem/Read R
        /mem/Write R
        Alloc R
    ]
```

Append a little-endian unsigned 16-bit integer `v` to `out`.

### `appendLeU32`

```tess
appendLeU32 : fun
    $Ro: Region
    $R: Region
    out: ptr Ro (ArrayList R U8)
    v: U32
-> ()
    with [
        /ctrl/Err
        /mem/Write Ro
        /mem/Read Ro
        /mem/Read R
        /mem/Write R
        Alloc R
    ]
```

Append a little-endian unsigned 32-bit integer `v` to `out`.

### `appendLeU64`

```tess
appendLeU64 : fun
    $Ro: Region
    $R: Region
    out: ptr Ro (ArrayList R U8)
    v: U64
-> ()
    with [
        /ctrl/Err
        /mem/Write Ro
        /mem/Read Ro
        /mem/Read R
        /mem/Write R
        Alloc R
    ]
```

Append a little-endian unsigned 64-bit integer `v` to `out`.

### `appendSleb128`

```tess
appendSleb128 : fun
    $Ro: Region
    $R: Region
    out: ptr Ro (ArrayList R U8)
    v_in: I64
-> ()
    with [
        /ctrl/Err
        /mem/Write Ro
        /mem/Read Ro
        /mem/Read R
        /mem/Write R
        Alloc R
    ]
```

Append a signed LEB128-encoded 64-bit integer `v_in` to `out`.

### `appendUleb128`

```tess
appendUleb128 : fun
    $Ro: Region
    $R: Region
    out: ptr Ro (ArrayList R U8)
    v_in: U64
-> ()
    with [
        /ctrl/Err
        /mem/Write Ro
        /mem/Read Ro
        /mem/Read R
        /mem/Write R
        Alloc R
    ]
```

Append an unsigned LEB128-encoded 64-bit integer `v_in` to `out`.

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

### `readBeU16`

```tess
readBeU16 : fun $R: Region, bytes: ptr R slice U8, off: USize -> U16
    with [/mem/Read R]
```

Read a big-endian unsigned 16-bit integer from `bytes` starting at byte index `off`.

### `readBeU32`

```tess
readBeU32 : fun $R: Region, bytes: ptr R slice U8, off: USize -> U32
    with [/mem/Read R]
```

Read a big-endian unsigned 32-bit integer from `bytes` starting at byte index `off`.

### `readBeU64`

```tess
readBeU64 : fun $R: Region, bytes: ptr R slice U8, off: USize -> U64
    with [/mem/Read R]
```

Read a big-endian unsigned 64-bit integer from `bytes` starting at byte index `off`.

### `readLeU16`

```tess
readLeU16 : fun $R: Region, bytes: ptr R slice U8, off: USize -> U16
    with [/mem/Read R]
```

Read a little-endian unsigned 16-bit integer from `bytes` starting at byte index `off`.

### `readLeU32`

```tess
readLeU32 : fun $R: Region, bytes: ptr R slice U8, off: USize -> U32
    with [/mem/Read R]
```

Read a little-endian unsigned 32-bit integer from `bytes` starting at byte index `off`.

### `readLeU64`

```tess
readLeU64 : fun $R: Region, bytes: ptr R slice U8, off: USize -> U64
    with [/mem/Read R]
```

Read a little-endian unsigned 64-bit integer from `bytes` starting at byte index `off`.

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

### `writeBeU16`

```tess
writeBeU16 : fun $R: Region, bytes: ptr R slice U8, off: USize, v: U16 -> ()
    with [/mem/Write R]
```

Write a big-endian unsigned 16-bit integer `v` into `bytes` starting at byte index `off`.

### `writeBeU32`

```tess
writeBeU32 : fun $R: Region, bytes: ptr R slice U8, off: USize, v: U32 -> ()
    with [/mem/Write R]
```

Write a big-endian unsigned 32-bit integer `v` into `bytes` starting at byte index `off`.

### `writeBeU64`

```tess
writeBeU64 : fun $R: Region, bytes: ptr R slice U8, off: USize, v: U64 -> ()
    with [/mem/Write R]
```

Write a big-endian unsigned 64-bit integer `v` into `bytes` starting at byte index `off`.

### `writeLeU16`

```tess
writeLeU16 : fun $R: Region, bytes: ptr R slice U8, off: USize, v: U16 -> ()
    with [/mem/Write R]
```

Write a little-endian unsigned 16-bit integer `v` into `bytes` starting at byte index `off`.

### `writeLeU32`

```tess
writeLeU32 : fun $R: Region, bytes: ptr R slice U8, off: USize, v: U32 -> ()
    with [/mem/Write R]
```

Write a little-endian unsigned 32-bit integer `v` into `bytes` starting at byte index `off`.

### `writeLeU64`

```tess
writeLeU64 : fun $R: Region, bytes: ptr R slice U8, off: USize, v: U64 -> ()
    with [/mem/Write R]
```

Write a little-endian unsigned 64-bit integer `v` into `bytes` starting at byte index `off`.


# Module `/hash`

Standard hashing utilities (`/hash/*`), SHA-256, and the `/hash/Hash` interface.

| Item | Kind | Summary |
| --- | --- | --- |
| [`Hash`](#hash) | Interface | Hashing and key-equality interface required by `/mem/HashMap`. Default instances are provided for built-in integers (`U8`–`U64`, `I8`–`I64`, `USize`, `ISize`), `Bool`, and byte slices (`ptr R slice U8`); custom `newtype` keys implement `instance /hash/Hash Self.` in their `with` block. |
| [`Sha256`](#sha256) | Type | Streaming FIPS 180-4 SHA-256 cryptographic hasher. |
| [`Sha256Digest`](#sha256digest) | Type | 32-byte raw FIPS 180-4 SHA-256 digest (`array 32 U8`). |
| [`Sha256Hex`](#sha256hex) | Type | 64-byte lowercase hexadecimal SHA-256 digest string (`array 64 U8`). |
| [`deriveHash`](#derivehash) | Function | Alias for `/hash/Hash.derive`. |
| [`fnv1aBytes`](#fnv1abytes) | Function | Compute the 64-bit FNV-1a hash of a byte slice. |
| [`fnv1aConst`](#fnv1aconst) | Function | Pure compile-time and runtime 64-bit FNV-1a hash over a `'Constant` byte slice. |
| [`fnv1aValue`](#fnv1avalue) | Function | Compute the 64-bit FNV-1a hash over the raw bytes of a value `v` (suitable for scalars and padding-free structs). |
| [`fnvMixByte`](#fnvmixbyte) | Function | Mix a single byte `b` into FNV-1a accumulator `h`. |
| [`fnvMixU32`](#fnvmixu32) | Function | Mix a `U32` value into 64-bit hash accumulator `h`. |
| [`fnvMixU64`](#fnvmixu64) | Function | Mix a `U64` value into 64-bit hash accumulator `h`. |
| [`fnv_offset`](#fnv_offset) | Constant | 64-bit FNV-1a offset basis (`0xcbf29ce484222325`). |
| [`fnv_prime`](#fnv_prime) | Constant | 64-bit FNV-1a prime (`0x100000001b3`). |
| [`mixU64`](#mixu64) | Function | Splitmix64-style 64-bit avalanche mixer ensuring high bits affect low power-of-two bucket bits. |
| [`sha256Bytes`](#sha256bytes) | Function | Compute the 32-byte raw SHA-256 digest of a byte slice. |
| [`sha256Hex`](#sha256hex-1) | Function | Compute the 64-byte lowercase hexadecimal SHA-256 digest of a byte slice. |
| [`uid`](#uid) | Function | Generate a unique deterministic non-zero 64-bit call-site UID using implicit `/comptime/SourceLoc`. Each distinct call site produces a distinct constant UID at both compile time and runtime. |
| [`uidFromLoc`](#uidfromloc) | Function | Derive a deterministic non-zero 64-bit UID from a compile-time `/comptime/SourceLoc`. Pure at both compile time (`erase id = /hash/uidFromLoc loc`) and runtime. |
| [`uidLabel`](#uidlabel) | Function | Generate a deterministic non-zero 64-bit call-site UID mixed with a UTF-8 `label`. |
| [`uidWith`](#uidwith) | Function | Generate a deterministic non-zero 64-bit call-site UID mixed with a dynamic 64-bit `salt` (e.g. loop index). |

## Interfaces

### `Hash`

```tess
Hash = interface Type
```

Hashing and key-equality interface required by `/mem/HashMap`.
Default instances are provided for built-in integers (`U8`–`U64`, `I8`–`I64`, `USize`, `ISize`),
`Bool`, and byte slices (`ptr R slice U8`); custom `newtype` keys implement `instance /hash/Hash Self.` in their `with` block.

**Members**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `Effects` | `Row` | Optional effect row permitted by this operator implementation. |
| `hash` | `fun Self -> U64 with [...Self.Effects]` | Compute a 64-bit hash code for `self`. |
| `eql` | `fun Self, Self -> Bool with [...Self.Effects]` | Return `true` when keys `a` and `b` are equal (defaults to `a == b`). |

## Types

### `Sha256`

```tess
Sha256 = newtype struct { .state: array 8 U32 = array 8 U32 [1779033703, 3144134277, 1013904242, 2773480762, 1359893119, 2600822924, 528734635, 1541459225], .buf: Sha256Hex = /op/repeat Sha256Hex (array 1 U8 [/op/convert U8 0]) 64, .buf_len: USize = 0, .total_bytes: U64 = 0 }
```

Streaming FIPS 180-4 SHA-256 cryptographic hasher.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.state` | `array 8 U32` | Internal 256-bit digest state words (`H0`..`H7`). |
| `.buf` | `Sha256Hex` | Pending 64-byte message block buffer. |
| `.buf_len` | `USize` | Number of buffered bytes currently stored in `.buf`. |
| `.total_bytes` | `U64` | Total message length in bytes fed to the hasher. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun () -> Sha256` | Create a new SHA-256 hasher initialized to the FIPS 180-4 IV. |
| `updateByte` | `fun $R: Region, self: ptr R Sha256, b: U8 -> () with [/mem/Write R, /mem/Read R]` | Absorb a single byte `b` into the SHA-256 state. |
| `update` | `fun $R: Region, self: ptr R Sha256, $Rd: Region, data: ptr Rd slice U8 -> () with [/mem/Write R, /mem/Read R, /mem/Read Rd]` | Absorb all bytes from `data` into the SHA-256 state. |
| `updateU32Le` | `fun $R: Region, self: ptr R Sha256, v: U32 -> () with [/mem/Write R, /mem/Read R]` | Absorb a 32-bit unsigned integer in little-endian byte order. |
| `updateField` | `fun $R: Region, self: ptr R Sha256, $Rd: Region, data: ptr Rd slice U8 -> () with [/mem/Write R, /mem/Read R, /mem/Read Rd]` | Absorb a length-prefixed byte slice field (`u32le(len) \|\| data`) to prevent boundary collisions. |
| `updateOptField` | `fun $R: Region, self: ptr R Sha256, $Rd: Region, opt_data: opt ptr Rd slice U8 -> () with [/mem/Write R, /mem/Read R, /mem/Read Rd]` | Absorb an optional length-prefixed byte slice field (tagged with `1` for present or `0` for `null`). |
| `final` | `fun $R: Region, self: ptr R Sha256 -> Sha256Digest with [/mem/Write R, /mem/Read R]` | Finalize padding and return the raw 32-byte SHA-256 digest. |
| `finalHex` | `fun $R: Region, self: ptr R Sha256 -> Sha256Hex with [/mem/Write R, /mem/Read R]` | Finalize padding and return the 64-byte lowercase hexadecimal SHA-256 digest. |

### `Sha256Digest`

```tess
Sha256Digest = Sha256Digest
```

32-byte raw FIPS 180-4 SHA-256 digest (`array 32 U8`).

### `Sha256Hex`

```tess
Sha256Hex = Sha256Hex
```

64-byte lowercase hexadecimal SHA-256 digest string (`array 64 U8`).

## Constants

### `fnv_offset`

```tess
fnv_offset : U64
```

64-bit FNV-1a offset basis (`0xcbf29ce484222325`).

### `fnv_prime`

```tess
fnv_prime : U64
```

64-bit FNV-1a prime (`0x100000001b3`).

## Functions

### `deriveHash`

```tess
deriveHash : fun T: Type -> Hash T
```

Alias for `/hash/Hash.derive`.

### `fnv1aBytes`

```tess
fnv1aBytes : fun $R: Region, bytes: ptr R slice U8 -> U64 with [/mem/Read R]
```

Compute the 64-bit FNV-1a hash of a byte slice.

### `fnv1aConst`

```tess
fnv1aConst : fun bytes: ptr 'Constant slice U8 -> U64
```

Pure compile-time and runtime 64-bit FNV-1a hash over a `'Constant` byte slice.

### `fnv1aValue`

```tess
fnv1aValue : fun $T: Type, v: T -> U64
```

Compute the 64-bit FNV-1a hash over the raw bytes of a value `v` (suitable for scalars and padding-free structs).

### `fnvMixByte`

```tess
fnvMixByte : fun h: U64, b: U8 -> U64
```

Mix a single byte `b` into FNV-1a accumulator `h`.

### `fnvMixU32`

```tess
fnvMixU32 : fun h: U64, v: U32 -> U64
```

Mix a `U32` value into 64-bit hash accumulator `h`.

### `fnvMixU64`

```tess
fnvMixU64 : fun h: U64, v: U64 -> U64
```

Mix a `U64` value into 64-bit hash accumulator `h`.

### `mixU64`

```tess
mixU64 : fun h: U64, v: U64 -> U64
```

Splitmix64-style 64-bit avalanche mixer ensuring high bits affect low power-of-two bucket bits.

### `sha256Bytes`

```tess
sha256Bytes : fun $Rd: Region, data: ptr Rd slice U8 -> Sha256Digest
    with [/mem/Read Rd]
```

Compute the 32-byte raw SHA-256 digest of a byte slice.

### `sha256Hex`

```tess
sha256Hex : fun $Rd: Region, data: ptr Rd slice U8 -> Sha256Hex
    with [/mem/Read Rd]
```

Compute the 64-byte lowercase hexadecimal SHA-256 digest of a byte slice.

### `uid`

```tess
uid : fun
    $loc: struct { .file: ptr 'Constant slice U8, .module: ptr 'Constant slice U8, .fn_name: ptr 'Constant slice U8, .line: U32, .column: U32, .byte_offset: U32 }
-> U64
```

Generate a unique deterministic non-zero 64-bit call-site UID using implicit `/comptime/SourceLoc`.
Each distinct call site produces a distinct constant UID at both compile time and runtime.

### `uidFromLoc`

```tess
uidFromLoc : fun
    loc: struct { .file: ptr 'Constant slice U8, .module: ptr 'Constant slice U8, .fn_name: ptr 'Constant slice U8, .line: U32, .column: U32, .byte_offset: U32 }
-> U64
```

Derive a deterministic non-zero 64-bit UID from a compile-time `/comptime/SourceLoc`.
Pure at both compile time (`erase id = /hash/uidFromLoc loc`) and runtime.

### `uidLabel`

```tess
uidLabel : fun
    $loc: struct { .file: ptr 'Constant slice U8, .module: ptr 'Constant slice U8, .fn_name: ptr 'Constant slice U8, .line: U32, .column: U32, .byte_offset: U32 }
    $R: Region
    label: ptr R slice U8
-> U64
    with [/mem/Read R]
```

Generate a deterministic non-zero 64-bit call-site UID mixed with a UTF-8 `label`.

### `uidWith`

```tess
uidWith : fun
    $loc: struct { .file: ptr 'Constant slice U8, .module: ptr 'Constant slice U8, .fn_name: ptr 'Constant slice U8, .line: U32, .column: U32, .byte_offset: U32 }
    salt: U64
-> U64
```

Generate a deterministic non-zero 64-bit call-site UID mixed with a dynamic 64-bit `salt` (e.g. loop index).


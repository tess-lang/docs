# Module `/c`

Standard C FFI memory, string, and pointer interop utilities (`/c/*`).

| Item | Kind | Summary |
| --- | --- | --- |
| [`CAllocator`](#callocator) | Type | C heap allocator (`malloc` / `free`) discharging `/mem/Alloc R`. |
| [`CStr`](#cstr) | Type | Nullable NUL-terminated C string pointer (`char*` / `const char*` when read-only). |
| [`ConstCStr`](#constcstr) | Type | Nullable immutable NUL-terminated C string pointer (`const char*`). |
| [`NonNullConstCStr`](#nonnullconstcstr) | Type | Non-null immutable NUL-terminated C string pointer (`const char*`). |
| [`asCOpaque`](#ascopaque) | Function | Reinterpret a region pointer as an opaque `'C` pointer (`void*` / `const void*`). |
| [`asCPtr`](#ascptr) | Function | Reinterpret a region pointer as a `'C` pointer for C FFI calls. |
| [`cAllocator`](#callocator-1) | Function | Construct a `CAllocator R` handle targeting memory region `R`. |
| [`cStr`](#cstr-1) | Function | Reinterpret a constant byte slice (`ptr 'Constant slice U8`) as a NUL-terminated C string. |
| [`cStrEql`](#cstreql) | Function | Compare two NUL-terminated C strings for equality, handling `null` safely. |
| [`cStrToSlice`](#cstrtoslice) | Function | View a non-null NUL-terminated C string as a Tess byte slice (`ptr 'C slice U8`). |
| [`c_allocator`](#c_allocator) | Constant | Pre-instantiated C heap allocator targeting region `'C`. |
| [`calloc`](#calloc) | Function | C `calloc(nmemb, size)`: allocate zero-initialized memory for `nmemb` elements of `size` bytes. |
| [`free`](#free) | Function | C `free(p)`: release a pointer previously returned by `malloc`, `calloc`, or `realloc`. |
| [`malloc`](#malloc) | Function | C `malloc(size)`: allocate `size` uninitialized bytes from the C heap. |
| [`memcmp`](#memcmp) | Function | C `memcmp(a, b, n)`: compare `n` bytes of `a` and `b` lexicographically. |
| [`memcpy`](#memcpy) | Function | C `memcpy(dst, src, n)`: copy `n` non-overlapping bytes from `src` to `dst`. |
| [`memset`](#memset) | Function | C `memset(dst, c, n)`: fill `n` bytes starting at `dst` with byte value `c`. |
| [`puts`](#puts) | Function | C `puts(s)`: write a NUL-terminated C string followed by a newline to stdout. |
| [`realloc`](#realloc) | Function | C `realloc(p, size)`: resize an existing C heap allocation to `size` bytes. |
| [`strcmp`](#strcmp) | Function | C `strcmp(a, b)`: lexicographically compare two NUL-terminated C strings. |
| [`strlen`](#strlen) | Function | C `strlen(s)`: return the byte length of a NUL-terminated C string. |

## Types

### `CAllocator`

```tess
CAllocator : fun R: Region -> Type
```

C heap allocator (`malloc` / `free`) discharging `/mem/Alloc R`.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `allocRaw` | `fun self: CAllocator R, byte_len: USize, alignment: USize -> opt ptr R slice U8 with [/host/Interop]` | Allocate `byte_len` bytes with power-of-two `alignment`, returning `null` on failure. |
| `resizeRaw` | `fun self: CAllocator R, buf: ptr R slice U8, alignment: USize, new_len: USize -> Bool with [/host/Interop]` | Attempt to resize an allocation in place (succeeds when shrinking `new_len <= buf.len`). |
| `freeRaw` | `fun self: CAllocator R, buf: ptr R slice U8, alignment: USize -> () with [/host/Interop]` | Release a byte slice previously allocated with `alignment`. |
| `run` | `fun self: CAllocator R, $O: Type, $Rest: Row, body: (fun () -> O with [Alloc R, ...Rest]) -> O with [/host/Interop, ...Rest]` | Execute `body` with `/mem/Alloc R` discharged by this C allocator. |

### `CStr`

```tess
CStr = CStr
```

Nullable NUL-terminated C string pointer (`char*` / `const char*` when read-only).

### `ConstCStr`

```tess
ConstCStr = ConstCStr
```

Nullable immutable NUL-terminated C string pointer (`const char*`).

### `NonNullConstCStr`

```tess
NonNullConstCStr = NonNullConstCStr
```

Non-null immutable NUL-terminated C string pointer (`const char*`).

## Constants

### `c_allocator`

```tess
c_allocator : CAllocator 'C
```

Pre-instantiated C heap allocator targeting region `'C`.

## Functions

### `asCOpaque`

```tess
asCOpaque : fun $R: Region, $T: Type, p: ptr R T -> opt ptr 'C Opaque
    with [/unsafe/Transmute]
```

Reinterpret a region pointer as an opaque `'C` pointer (`void*` / `const void*`).

### `asCPtr`

```tess
asCPtr : fun $R: Region, $T: Type, p: ptr R T -> ptr 'C T
    with [/unsafe/Transmute]
```

Reinterpret a region pointer as a `'C` pointer for C FFI calls.

### `cAllocator`

```tess
cAllocator : fun R: Region -> CAllocator R
```

Construct a `CAllocator R` handle targeting memory region `R`.

### `cStr`

```tess
cStr : fun s: ptr 'Constant slice U8 -> CStr with [/unsafe/Transmute]
```

Reinterpret a constant byte slice (`ptr 'Constant slice U8`) as a NUL-terminated C string.

### `cStrEql`

```tess
cStrEql : fun a: CStr, b: CStr -> Bool with [/host/Interop]
```

Compare two NUL-terminated C strings for equality, handling `null` safely.

### `cStrToSlice`

```tess
cStrToSlice : fun s: CStr -> ptr 'C slice U8 with [/host/Interop]
```

View a non-null NUL-terminated C string as a Tess byte slice (`ptr 'C slice U8`).

### `calloc`

```tess
calloc : fun USize, USize -> opt ptr 'C Opaque with [/host/Interop]
```

C `calloc(nmemb, size)`: allocate zero-initialized memory for `nmemb` elements of `size` bytes.

### `free`

```tess
free : fun opt ptr 'C Opaque -> () with [/host/Interop]
```

C `free(p)`: release a pointer previously returned by `malloc`, `calloc`, or `realloc`.

### `malloc`

```tess
malloc : fun USize -> opt ptr 'C Opaque with [/host/Interop]
```

C `malloc(size)`: allocate `size` uninitialized bytes from the C heap.

### `memcmp`

```tess
memcmp : fun opt ptr 'C Opaque, opt ptr 'C Opaque, USize -> I32
    with [/host/Interop]
```

C `memcmp(a, b, n)`: compare `n` bytes of `a` and `b` lexicographically.

### `memcpy`

```tess
memcpy : fun opt ptr 'C Opaque, opt ptr 'C Opaque, USize -> opt ptr 'C Opaque
    with [/host/Interop]
```

C `memcpy(dst, src, n)`: copy `n` non-overlapping bytes from `src` to `dst`.

### `memset`

```tess
memset : fun opt ptr 'C Opaque, I32, USize -> opt ptr 'C Opaque
    with [/host/Interop]
```

C `memset(dst, c, n)`: fill `n` bytes starting at `dst` with byte value `c`.

### `puts`

```tess
puts : fun CStr -> I32 with [/host/Interop]
```

C `puts(s)`: write a NUL-terminated C string followed by a newline to stdout.

### `realloc`

```tess
realloc : fun opt ptr 'C Opaque, USize -> opt ptr 'C Opaque with [/host/Interop]
```

C `realloc(p, size)`: resize an existing C heap allocation to `size` bytes.

### `strcmp`

```tess
strcmp : fun CStr, CStr -> I32 with [/host/Interop]
```

C `strcmp(a, b)`: lexicographically compare two NUL-terminated C strings.

### `strlen`

```tess
strlen : fun CStr -> USize with [/host/Interop]
```

C `strlen(s)`: return the byte length of a NUL-terminated C string.


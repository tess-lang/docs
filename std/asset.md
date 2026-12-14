# Module `/asset`

Target-neutral zero-copy asset types (`/asset/*`) and `.tesspack` binary bundle reader.

Provides fixed-width 8-byte self-relative references (`RelStr`, `RelSlice T`), deterministic
64-bit asset identifiers (`AssetId`, typed `Handle T`), and a zero-copy, zero-allocation
`.tesspack` bundle viewer (`PackView R`) with canonical `/refl/layoutHash` and alignment
verification across `x86_64`, `aarch64`, and `wasm32`.

| Item | Kind | Summary |
| --- | --- | --- |
| [`AssetId`](#assetid) | Type | Deterministic 64-bit asset identifier derived from a normalized virtual asset path. |
| [`Handle`](#handle) | Type | Target-neutral 8-byte phantom-typed asset reference pointing to an asset of type `T`. |
| [`PackEntryInfo`](#packentryinfo) | Type | Decoded metadata for one entry inside a `.tesspack` bundle directory. |
| [`PackEntryKind`](#packentrykind) | Type | Payload kind tag for a `.tesspack` directory entry. |
| [`PackView`](#packview) | Type | Zero-copy view over a validated `.tesspack` binary bundle residing in region `R`. |
| [`RelSlice`](#relslice) | Type | Target-neutral 8-byte self-relative typed slice stored inside zero-copy asset buffers. |
| [`RelStr`](#relstr) | Type | Target-neutral 8-byte self-relative UTF-8 string stored inside zero-copy asset buffers. |
| [`normalizePath`](#normalizepath) | Function | Strip any optional leading `"res://"` scheme and leading slashes from a virtual asset path. |
| [`pack_entry_size`](#pack_entry_size) | Constant | Byte size of each `.tesspack` directory entry. |
| [`pack_header_size`](#pack_header_size) | Constant | Byte size of the `.tesspack` file header. |
| [`pack_magic`](#pack_magic) | Constant | Eight-byte `.tesspack` file header magic (`"TESSPACK"`). |
| [`pack_version`](#pack_version) | Constant | Current `.tesspack` binary format version. |

## Types

### `AssetId`

```tess
AssetId = newtype U64
```

Deterministic 64-bit asset identifier derived from a normalized virtual asset path.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `invalid` | `AssetId` | Sentinel invalid asset identifier (`0`). |
| `fromPath` | `fun $R: Region, path: ptr R slice U8 -> AssetId with [/mem/Read R]` | Derive an `AssetId` from a virtual path (with or without `"res://"` prefix). |
| `raw` | `fun self: AssetId -> U64` | Return the raw 64-bit unsigned identifier value. |
| `isValid` | `fun self: AssetId -> Bool` | Return `true` when this identifier is non-zero. |

### `Handle`

```tess
Handle : fun T: Type -> Type
```

Target-neutral 8-byte phantom-typed asset reference pointing to an asset of type `T`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.id` | `AssetId` | Deterministic 64-bit identifier of the referenced asset. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `invalid` | `Handle T` | Sentinel invalid handle. |
| `fromId` | `fun id: AssetId -> Handle T` | Wrap a raw `AssetId` as a typed `Handle T`. |
| `fromPath` | `fun $R: Region, path: ptr R slice U8 -> Handle T with [/mem/Read R]` | Construct a typed `Handle T` from a virtual asset path (with or without `"res://"`). |
| `assetId` | `fun self: Handle T -> AssetId` | Return the underlying 64-bit `AssetId`. |
| `isValid` | `fun self: Handle T -> Bool` | Return `true` when this handle refers to a non-zero `AssetId`. |

### `PackEntryInfo`

```tess
PackEntryInfo = PackEntryInfo
```

Decoded metadata for one entry inside a `.tesspack` bundle directory.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.path_hash` | `AssetId` | Deterministic 64-bit hash of the entry's normalized virtual path. |
| `.layout_hash` | `U64` | Canonical `/refl/layoutHash` for `.typed_data` entries (`0` for `.raw_bytes`). |
| `.path_offset` | `U32` | Byte offset of the UTF-8 virtual path in the pack buffer. |
| `.path_len` | `U32` | Byte length of the UTF-8 virtual path. |
| `.data_offset` | `U32` | Byte offset of the entry payload in the pack buffer. |
| `.data_size` | `U32` | Total byte length of the entry payload (root + out-of-line relative data). |
| `.root_size` | `U32` | Byte size of the root typed struct (`data_size` for `.raw_bytes`). |
| `.data_align` | `U16` | Required alignment of `data_offset` in bytes (power of two). |
| `.kind` | `PackEntryKind` | Whether this entry holds raw bytes or a typed zero-copy asset. |

### `PackEntryKind`

```tess
PackEntryKind = PackEntryKind
```

Payload kind tag for a `.tesspack` directory entry.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.raw_bytes` | `0` | Unstructured raw binary blob (e.g., PNG, OGG, JSON, SPIR-V). |
| `.typed_data` | `1` | Zero-copy typed asset compiled from `*.data.tess` or `*.asset.tess`. |

### `PackView`

```tess
PackView : fun R: Region -> Type
```

Zero-copy view over a validated `.tesspack` binary bundle residing in region `R`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.bytes` | `ptr R slice U8` | Underlying validated `.tesspack` byte slice. |
| `.entry_count` | `U32` | Number of entries in the pack directory. |
| `.dir_offset` | `U32` | Byte offset of the entry directory table. |
| `.max_align` | `U32` | Maximum alignment in bytes required by any typed entry in the pack. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `open` | `fun bytes: ptr R slice U8 -> PackView R with [/ctrl/Err, /mem/Read R]` | Validate and open a `.tesspack` binary bundle in place with zero allocations. |
| `entryCount` | `fun self: PackView R -> USize` | Return the number of asset entries in this pack. |
| `maxAlign` | `fun self: PackView R -> U32` | Return the maximum alignment in bytes required by any typed entry in this pack. |
| `rawBytes` | `fun self: PackView R -> ptr R slice U8` | Return the underlying `.tesspack` byte slice. |
| `entryAt` | `fun self: PackView R, idx: USize -> PackEntryInfo with [/ctrl/Err, /mem/Read R]` | Decode metadata for directory entry `idx`. |
| `entryPath` | `fun self: PackView R, idx: USize -> ptr R slice U8 with [/ctrl/Err, /mem/Read R]` | Return the UTF-8 virtual path of directory entry `idx`. |
| `findEntry` | `fun self: PackView R, $Rp: Region, path: ptr Rp slice U8 -> opt PackEntryInfo with [/mem/Read R, /mem/Read Rp]` | Look up an entry by normalized virtual path (accepting optional `"res://"` prefix). |
| `findById` | `fun self: PackView R, id: AssetId -> opt PackEntryInfo with [/mem/Read R]` | Look up an entry by its 64-bit `AssetId`. |
| `has` | `fun self: PackView R, $Rp: Region, path: ptr Rp slice U8 -> Bool with [/mem/Read R, /mem/Read Rp]` | Return `true` when this pack contains an entry matching `path`. |
| `getBytes` | `fun self: PackView R, $Rp: Region, path: ptr Rp slice U8 -> ptr R slice U8 with [/ctrl/Err, /mem/Read R, /mem/Read Rp]` | Return the raw payload byte slice for `path` (works for both raw and typed entries). |
| `getTyped` | `fun self: PackView R, T: Type, $Rp: Region, path: ptr Rp slice U8 -> ptr R T with [/ctrl/Err, /mem/Read R, /mem/Read Rp]` | Return a zero-copy typed pointer `ptr R T` to the asset at `path` after verifying `layout_hash` and alignment. |
| `getTypedById` | `fun self: PackView R, T: Type, id: AssetId -> ptr R T with [/ctrl/Err, /mem/Read R]` | Return a zero-copy typed pointer `ptr R T` for `id` after verifying `layout_hash` and alignment. |
| `getTypedByHandle` | `fun self: PackView R, T: Type, h: Handle T -> ptr R T with [/ctrl/Err, /mem/Read R]` | Resolve a typed `Handle T` inside this pack as a zero-copy `ptr R T`. |

### `RelSlice`

```tess
RelSlice : fun T: Type -> Type
```

Target-neutral 8-byte self-relative typed slice stored inside zero-copy asset buffers.

Always access via a pointer into the owning asset buffer (`ptr R (RelSlice T)`); copying a
`RelSlice` by value out of its buffer invalidates its self-relative offset.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.rel_off` | `I32` | Signed byte offset from the address of this `RelSlice` header to the first element. |
| `.len` | `U32` | Number of contiguous `T` elements. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `RelSlice T` | Empty zero-length relative slice. |
| `len` | `fun $R: Region, self: ptr R (RelSlice T) -> USize with [/mem/Read R]` | Number of contiguous `T` elements. |
| `isEmpty` | `fun $R: Region, self: ptr R (RelSlice T) -> Bool with [/mem/Read R]` | Return `true` when the slice has length `0`. |
| `asSlice` | `fun $R: Region, self: ptr R (RelSlice T) -> ptr R slice T with [/mem/Read R]` | Resolve this self-relative slice as a zero-copy `ptr R slice T`. |
| `get` | `fun $R: Region, self: ptr R (RelSlice T), idx: USize -> ptr R T with [/ctrl/Reject, /mem/Read R]` | Return a bounds-checked pointer to element `idx` without copying the element out of the buffer. |
| `asSliceChecked` | `fun $R: Region, self: ptr R (RelSlice T), buf: ptr R slice U8 -> ptr R slice T with [/ctrl/Err, /mem/Read R]` | Resolve this self-relative slice while verifying alignment and bounds within `buf`. |

### `RelStr`

```tess
RelStr = newtype struct { .rel_off: I32 = 0, .len: U32 = 0 }
```

Target-neutral 8-byte self-relative UTF-8 string stored inside zero-copy asset buffers.

Always access via a pointer into the owning asset buffer (`ptr R RelStr`); copying a `RelStr`
by value out of its buffer invalidates its self-relative offset.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.rel_off` | `I32` | Signed byte offset from the address of this `RelStr` header to the UTF-8 payload. |
| `.len` | `U32` | Length of the UTF-8 string in bytes. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `RelStr` | Empty zero-length relative string. |
| `len` | `fun $R: Region, self: ptr R RelStr -> USize with [/mem/Read R]` | Length of the UTF-8 string in bytes. |
| `isEmpty` | `fun $R: Region, self: ptr R RelStr -> Bool with [/mem/Read R]` | Return `true` when the string has length `0`. |
| `asSlice` | `fun $R: Region, self: ptr R RelStr -> ptr R slice U8 with [/mem/Read R]` | Resolve this self-relative string as a zero-copy UTF-8 byte slice in region `R`. |
| `asSliceChecked` | `fun $R: Region, self: ptr R RelStr, buf: ptr R slice U8 -> ptr R slice U8 with [/ctrl/Err, /mem/Read R]` | Resolve this self-relative string while verifying its payload lies strictly within `buf`. |

## Constants

### `pack_entry_size`

```tess
pack_entry_size : USize
```

Byte size of each `.tesspack` directory entry.

### `pack_header_size`

```tess
pack_header_size : USize
```

Byte size of the `.tesspack` file header.

### `pack_magic`

```tess
pack_magic : ptr 'Constant slice U8
```

Eight-byte `.tesspack` file header magic (`"TESSPACK"`).

### `pack_version`

```tess
pack_version : U32
```

Current `.tesspack` binary format version.

## Functions

### `normalizePath`

```tess
normalizePath : fun $R: Region, path: ptr R slice U8 -> ptr R slice U8
    with [/mem/Read R]
```

Strip any optional leading `"res://"` scheme and leading slashes from a virtual asset path.


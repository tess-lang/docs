# Module `/grout/asset`

Public `/grout/asset` facade exporting the Layer 2 `AssetServer` resource and mount metadata.

| Item | Kind | Summary |
| --- | --- | --- |
| [`AssetBytes`](#assetbytes) | Type | Zero-copy byte slice view over either an embedded `'Constant` asset or an `RM`-owned asset. |
| [`AssetEvent`](#assetevent) | Type | Event record emitted by `AssetServer` for hot-reload observers. |
| [`AssetEventKind`](#asseteventkind) | Type | Lifecycle event category emitted by `AssetServer` on mount, unmount, reload, or invalidation. |
| [`AssetRef`](#assetref) | Type | Zero-copy typed asset reference pointing into either `'Constant` or `RM`. |
| [`AssetServer`](#assetserver) | Type | Layer 2 `AssetServer` resource mounting `.tesspack` bundles and blobs in `RM`. |
| [`DefaultAssetServer`](#defaultassetserver) | Type | Canonical host `AssetServer` living in `'C`. |
| [`MountId`](#mountid) | Type | Unique 32-bit identifier for a mounted pack or blob inside `AssetServer`. |
| [`MountInfo`](#mountinfo) | Type | Read-only summary of one mounted pack or blob slot. |
| [`MountKind`](#mountkind) | Type | Backing storage category of a mount slot inside `AssetServer`. |

## Types

### `AssetBytes`

```tess
AssetBytes : fun RM: Region -> Type
```

Zero-copy byte slice view over either an embedded `'Constant` asset or an `RM`-owned asset.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.embedded` | `ptr 'Constant slice U8` | Immutable compile-time embedded bytes in `'Constant`. |
| `.owned` | `ptr RM slice U8` | Heap-owned reloadable bytes in `RM`. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `len` | `fun self: AssetBytes RM -> USize` | Return the byte length of this view. |
| `isEmpty` | `fun self: AssetBytes RM -> Bool` | Return `true` when this byte view is empty. |
| `eql` | `fun self: AssetBytes RM, $Ro: Region, other: ptr Ro slice U8 -> Bool with [/mem/Read RM, /mem/Read Ro]` | Return `true` when the bytes equal `other`. |
| `contains` | `fun self: AssetBytes RM, $Rn: Region, needle: ptr Rn slice U8 -> Bool with [/mem/Read RM, /mem/Read Rn]` | Return `true` when the bytes contain substring `needle`. |
| `copyTo` | `fun self: AssetBytes RM, $Rd: Region, dst: ptr Rd slice U8 -> USize with [/ctrl/Err, /mem/Read RM, /mem/Write Rd]` | Copy the asset bytes into `dst`, returning the number of bytes copied. |

### `AssetEvent`

```tess
AssetEvent = AssetEvent
```

Event record emitted by `AssetServer` for hot-reload observers.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.kind` | `AssetEventKind` | Event category. |
| `.mount_id` | `MountId` | Affected mount identifier (`MountId.invalid` for path-only invalidations). |
| `.asset_id` | `AssetId` | Affected asset identifier (`AssetId.invalid` for whole-pack events). |
| `.generation` | `U32` | Generation counter after the event occurred. |

### `AssetEventKind`

```tess
AssetEventKind = AssetEventKind
```

Lifecycle event category emitted by `AssetServer` on mount, unmount, reload, or invalidation.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.mounted` | `0` | A new pack or blob mount was added. |
| `.unmounted` | `1` | An existing mount was removed. |
| `.reloaded` | `2` | An existing mount was atomically replaced with fresh bytes. |
| `.invalidated` | `3` | A specific asset or mount was explicitly invalidated. |

### `AssetRef`

```tess
AssetRef : fun RM: Region, T: Type -> Type
```

Zero-copy typed asset reference pointing into either `'Constant` or `RM`.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.embedded` | `ptr 'Constant T` | Immutable compile-time embedded asset pointer in `'Constant`. |
| `.owned` | `ptr RM T` | Heap-owned reloadable asset pointer in `RM`. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `read` | `fun self: AssetRef RM T -> T with [/mem/Read RM]` | Return a by-value copy of `T` from whichever region backs this asset. |
| `isEmbedded` | `fun self: AssetRef RM T -> Bool` | Return `true` when this reference points into compile-time `'Constant` storage. |
| `asEmbedded` | `fun self: AssetRef RM T -> opt ptr 'Constant T` | Extract the `'Constant` pointer when embedded, or `null` when heap-owned. |
| `asOwned` | `fun self: AssetRef RM T -> opt ptr RM T` | Extract the `RM` pointer when heap-owned, or `null` when embedded. |

### `AssetServer`

```tess
AssetServer : fun RM: Region -> Type
```

Layer 2 `AssetServer` resource mounting `.tesspack` bundles and blobs in `RM`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.mounts` | `ArrayList RM struct { .id: MountId = /op/convert MountId 0, .name: ArrayList RM U8 = ArrayList RM U8 { .data: null, .count: 0, .capacity: 0 }, .kind: MountKind = .embedded_pack, .priority: I32 = 0, .order: U64 = 0, .generation: U32 = 1, .active: Bool = false, .owned_blocks: ptr RM slice struct [Attr align align(16)] { .bytes: array 16 U8 = /op/repeat (array 16 U8) (array 1 U8 [/op/convert U8 0]) 16 } = (fun R: Region, T: Type -> ptr R slice T. do a = /op/alloc_local 'local USize (/op/convert USize ((fun Type -> Alignment. /op/align_of U) T)); do p = /op/bit_cast (ptr R buffer T) a; (ptr R slice T)[p ..< 0 ..< 0]) RM struct [Attr align align(16)] { .bytes: array 16 U8 = /op/repeat (array 16 U8) (array 1 U8 [/op/convert U8 0]) 16 }, .byte_len: USize = 0, .embedded_pack: opt (PackView 'Constant) = null, .owned_pack: opt (PackView RM) = null, .embedded_blob: ptr 'Constant slice U8 = (fun R: Region, T: Type -> ptr R slice T. do a = /op/alloc_local 'local USize (/op/convert USize ((fun Type -> Alignment. /op/align_of U) T)); do p = /op/bit_cast (ptr R buffer T) a; (ptr R slice T)[p ..< 0 ..< 0]) 'Constant U8, .embedded_typed_ptr: opt ptr 'Constant Opaque = null, .owned_blob: ptr RM slice U8 = (fun R: Region, T: Type -> ptr R slice T. do a = /op/alloc_local 'local USize (/op/convert USize ((fun Type -> Alignment. /op/align_of U) T)); do p = /op/bit_cast (ptr R buffer T) a; (ptr R slice T)[p ..< 0 ..< 0]) RM U8, .blob_path: ArrayList RM U8 = ArrayList RM U8 { .data: null, .count: 0, .capacity: 0 }, .blob_id: AssetId = /op/convert AssetId 0, .blob_is_typed: Bool = false, .blob_layout_hash: U64 = 0, .blob_root_size: U32 = 0, .blob_align: U32 = 1 }` |  |
| `.by_id` | `HashMapCustom RM MountId USize (fun self: MountId -> U64. do x0 = /op/mul_wrap (/op/convert U64 (14695981039346656037 bxor /op/convert U64 (/op/convert U32 self))) (/op/convert U64 11400714819323198485); x1 = x0 bxor x0 bshr 30; x2 = /op/mul_wrap (/op/convert U64 x1) (/op/convert U64 13787848793156543929); x2 bxor x2 bshr 27) (fun a: MountId, b: MountId -> Bool. /op/convert U32 a == /op/convert U32 b)` |  |
| `.next_mount_id` | `U32` |  |
| `.next_order` | `U64` |  |
| `.reload_epoch` | `U64` |  |
| `.asset_gens` | `HashMapCustom RM AssetId U32 (fun self: AssetId -> U64. do x0 = /op/mul_wrap (/op/convert U64 (14695981039346656037 bxor /op/convert U64 self)) (/op/convert U64 11400714819323198485); x1 = x0 bxor x0 bshr 30; x2 = /op/mul_wrap (/op/convert U64 x1) (/op/convert U64 13787848793156543929); x2 bxor x2 bshr 27) (fun a: AssetId, b: AssetId -> Bool. a == b)` |  |
| `.events` | `ArrayList RM AssetEvent` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun () -> AssetServer RM` | Initialize an empty `AssetServer`. |
| `deinit` | `fun $R: Region, self: ptr R (AssetServer RM) -> () with [/mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Release all owned mount buffers, generation maps, and event queues. |
| `mountEmbeddedPack` | `fun $R: Region, self: ptr R (AssetServer RM), $Rn: Region, name: ptr Rn slice U8, pv: PackView 'Constant, priority: I32 -> MountId with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, /mem/Read Rn, Alloc RM]` | Mount a pre-opened `'Constant` `/asset/PackView` (e.g., from `/comptime/embedAsset`). |
| `mountEmbeddedPackBytes` | `fun $R: Region, self: ptr R (AssetServer RM), $Rn: Region, name: ptr Rn slice U8, bytes: ptr 'Constant slice U8, priority: I32 -> MountId with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, /mem/Read Rn, Alloc RM]` | Validate and mount raw `'Constant` `.tesspack` bytes with zero copies. |
| `mountPackBytes` | `fun $R: Region, self: ptr R (AssetServer RM), $Rn: Region, name: ptr Rn slice U8, $Rb: Region, bytes: ptr Rb slice U8, priority: I32 -> MountId with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, /mem/Read Rn, Alloc RM, /mem/Read Rb]` | Copy `.tesspack` bytes into a 16-byte-aligned `RM` buffer, validate, and mount. |
| `mountEmbeddedTyped` | `fun $R: Region, self: ptr R (AssetServer RM), T: Type, $Rp: Region, path: ptr Rp slice U8, asset_ptr: ptr 'Constant T, priority: I32 -> MountId with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, /mem/Read Rp, Alloc RM]` | Mount a single compile-time embedded typed asset (`ptr 'Constant T`) under `path`. |
| `mountEmbeddedRaw` | `fun $R: Region, self: ptr R (AssetServer RM), $Rp: Region, path: ptr Rp slice U8, bytes: ptr 'Constant slice U8, priority: I32 -> MountId with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, /mem/Read Rp, Alloc RM]` | Mount raw `'Constant` bytes under a virtual `res://` path with zero copies. |
| `mountOwnedRaw` | `fun $R: Region, self: ptr R (AssetServer RM), $Rp: Region, path: ptr Rp slice U8, $Rb: Region, bytes: ptr Rb slice U8, priority: I32 -> MountId with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, /mem/Read Rp, Alloc RM, /mem/Read Rb]` | Copy raw bytes into an `RM`-owned buffer and mount under a virtual `res://` path. |
| `unmount` | `fun $R: Region, self: ptr R (AssetServer RM), mount_id: MountId -> Bool with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Unmount an active pack or blob, releasing owned buffers and bumping affected asset generations. |
| `reloadPackBytes` | `fun $R: Region, self: ptr R (AssetServer RM), mount_id: MountId, $Rb: Region, new_bytes: ptr Rb slice U8 -> U32 with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, /mem/Read Rb, Alloc RM]` | Atomically validate and replace an owned `.tesspack` mount; leaves the prior pack intact on error. |
| `reloadOwnedRaw` | `fun $R: Region, self: ptr R (AssetServer RM), mount_id: MountId, $Rb: Region, new_bytes: ptr Rb slice U8 -> U32 with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, /mem/Read Rb, Alloc RM]` | Atomically replace an owned raw blob mount with `new_bytes`. |
| `invalidateId` | `fun $R: Region, self: ptr R (AssetServer RM), id: AssetId -> U32 with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Explicitly invalidate an asset by `AssetId`, bumping its generation and emitting `.invalidated`. |
| `invalidatePath` | `fun $R: Region, self: ptr R (AssetServer RM), $Rp: Region, path: ptr Rp slice U8 -> U32 with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, /mem/Read Rp, Alloc RM]` | Explicitly invalidate an asset by virtual path (with or without `"res://"` prefix). |
| `invalidateMount` | `fun $R: Region, self: ptr R (AssetServer RM), mount_id: MountId -> U32 with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Explicitly invalidate all assets exposed by `mount_id`. |
| `assetGeneration` | `fun $R: Region, self: ptr R (AssetServer RM), id: AssetId -> U32 with [/mem/Read RM, /mem/Read R]` | Return the current generation counter for `id` (`0` if never mounted or invalidated). |
| `pathGeneration` | `fun $R: Region, self: ptr R (AssetServer RM), $Rp: Region, path: ptr Rp slice U8 -> U32 with [/mem/Read RM, /mem/Read R, /mem/Read Rp]` | Return the current generation counter for virtual `path`. |
| `reloadEpoch` | `fun $R: Region, self: ptr R (AssetServer RM) -> U64 with [/mem/Read R]` | Return the global monotonic hot-reload epoch counter. |
| `activeMountCount` | `fun $R: Region, self: ptr R (AssetServer RM) -> U32 with [/mem/Read RM, /mem/Read R]` | Return the number of active mounts. |
| `totalEntryCount` | `fun $R: Region, self: ptr R (AssetServer RM) -> U32 with [/mem/Read RM, /mem/Read R]` | Return total entry count across all active mounts. |
| `mountInfo` | `fun $R: Region, self: ptr R (AssetServer RM), mount_id: MountId -> opt MountInfo with [/mem/Read RM, /mem/Read R]` | Return metadata summary for `mount_id`, or `null` if unknown. |
| `eventsSlice` | `fun $R: Region, self: ptr R (AssetServer RM) -> ptr RM slice AssetEvent with [/mem/Read R]` | Borrow queued hot-reload events. |
| `clearEvents` | `fun $R: Region, self: ptr R (AssetServer RM) -> () with [/mem/Read R, /mem/Write R]` | Clear queued hot-reload events after consuming them. |
| `contains` | `fun $R: Region, self: ptr R (AssetServer RM), $Rp: Region, path: ptr Rp slice U8 -> Bool with [/mem/Read RM, /mem/Read R, /mem/Read Rp]` | Return `true` when any active mount provides `path`. |
| `containsId` | `fun $R: Region, self: ptr R (AssetServer RM), id: AssetId -> Bool with [/mem/Read RM, /mem/Read R]` | Return `true` when any active mount provides `id`. |
| `getBytes` | `fun $R: Region, self: ptr R (AssetServer RM), $Rp: Region, path: ptr Rp slice U8 -> AssetBytes RM with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Read Rp]` | Resolve raw asset bytes for virtual `path` (accepting optional `"res://"` prefix). |
| `getBytesById` | `fun $R: Region, self: ptr R (AssetServer RM), id: AssetId -> AssetBytes RM with [/ctrl/Err, /mem/Read RM, /mem/Read R]` | Resolve raw asset bytes for `id`. |
| `getTyped` | `fun $R: Region, self: ptr R (AssetServer RM), T: Type, $Rp: Region, path: ptr Rp slice U8 -> AssetRef RM T with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Read Rp]` | Resolve a zero-copy typed `AssetRef RM T` for virtual `path` (accepts `"res://"`). |
| `getTypedById` | `fun $R: Region, self: ptr R (AssetServer RM), T: Type, id: AssetId -> AssetRef RM T with [/ctrl/Err, /mem/Read RM, /mem/Read R]` | Resolve a zero-copy typed `AssetRef RM T` for `id`. |
| `getTypedByHandle` | `fun $R: Region, self: ptr R (AssetServer RM), T: Type, h: Handle T -> AssetRef RM T with [/ctrl/Err, /mem/Read RM, /mem/Read R]` | Resolve a typed `/asset/Handle T` into a zero-copy `AssetRef RM T`. |

### `DefaultAssetServer`

```tess
DefaultAssetServer = DefaultAssetServer
```

Canonical host `AssetServer` living in `'C`.

### `MountId`

```tess
MountId = newtype U32
```

Unique 32-bit identifier for a mounted pack or blob inside `AssetServer`.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `invalid` | `MountId` | Sentinel invalid mount identifier (`0`). |
| `raw` | `fun self: MountId -> U32` | Return the raw 32-bit integer value. |
| `isValid` | `fun self: MountId -> Bool` | Return `true` when this mount identifier is non-zero. |

### `MountInfo`

```tess
MountInfo = MountInfo
```

Read-only summary of one mounted pack or blob slot.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.id` | `MountId` | Unique mount identifier. |
| `.kind` | `MountKind` | Storage backing kind. |
| `.priority` | `I32` | Resolution priority (higher shadows lower; ties break by later mount order). |
| `.generation` | `U32` | Monotonic reload generation of this mount. |
| `.entry_count` | `U32` | Number of entries exposed by this mount. |
| `.byte_len` | `U32` | Total byte length of this mount's backing buffer. |
| `.active` | `Bool` | Whether this mount is currently active. |

### `MountKind`

```tess
MountKind = MountKind
```

Backing storage category of a mount slot inside `AssetServer`.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.embedded_pack` | `0` | Compile-time embedded `'Constant` `.tesspack` bundle. |
| `.owned_pack` | `1` | Heap-owned `RM` `.tesspack` bundle (reloadable at runtime). |
| `.embedded_blob` | `2` | Compile-time embedded `'Constant` single typed or raw blob. |
| `.owned_blob` | `3` | Heap-owned `RM` single raw blob (reloadable at runtime). |


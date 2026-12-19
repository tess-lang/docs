# Module `/mem`

Standard memory, slice, alignment, and region-aware container utilities (`/mem/*`).

```tess
collect = fun R: Region -> USize
    with [/mem/ReadWrite R, /mem/Alloc R, /ctrl/Err].
        xs = local (/mem/ArrayList R I32).empty
        defer xs.deinit ()
        xs.append 30
        xs.append 10
        xs.append 20
        /mem/sort (xs.slice ()) (fun a, b. a < b)
        xs.len ()
```

| Item | Kind | Summary |
| --- | --- | --- |
| [`Alloc`](#alloc) | Effect | Ambient tail-resumptive heap allocation effect targeting region `R`. |
| [`ArenaAllocator`](#arenaallocator) | Type | Chained-slab arena allocator over region `R` backed by ambient `/mem/Alloc R`. |
| [`ArrayList`](#arraylist) | Type | Unmanaged heap-backed growable array in region `R` using ambient `/mem/Alloc R` for growth and teardown. |
| [`BitSet`](#bitset) | Type | Growable dense bitset backed by `ArrayList R U64`. |
| [`BoundedArray`](#boundedarray) | Type | Fixed-capacity inline growable array (`BoundedArray T N`) usable in `local` frames or scoped regions. |
| [`EndRegion`](#endregion) | Effect | Region termination effect for region `R` (`/mem/EndRegion R`). |
| [`FixedBufferAllocator`](#fixedbufferallocator) | Type | Bump allocator over a caller-provided byte slice `ptr RBuf slice U8`. |
| [`FreeListAllocator`](#freelistallocator) | Type | Coalescing segregated free-list allocator over a contiguous, growable byte range in region `R`. |
| [`HashMap`](#hashmap) | Type | Interface-constrained open-addressing hash map keyed by any `K` implementing `/hash/Hash`. |
| [`HashMapCustom`](#hashmapcustom) | Type | Open-addressing hash map with explicit custom `hashKey` and `eqlKey` callbacks. |
| [`InternId`](#internid) | Type | Interned string handle produced by `StringInterner R`. |
| [`Map`](#map) | Type | Virtual memory mapping namespace (`/mem/Map/{map, unmap, protect}`). |
| [`ProtectFlags`](#protectflags) | Type | Virtual memory page protection flags (`read`, `write`, `exec`) for `/mem/Map.protect`. |
| [`Read`](#read) | Effect | Memory read effect for region `R` (`/mem/Read R`). |
| [`ReadWrite`](#readwrite) | Type | Convenience row constructor returning `[/mem/Read R, /mem/Write R]`. |
| [`SlotHandle`](#slothandle) | Type | Generational handle returned by `SlotMap` identifying a slot index and ABA-protection generation. |
| [`SlotMap`](#slotmap) | Type | Generational slot pool in region `R` storing values of type `T` with O(1) slot reuse and use-after-free detection. |
| [`StringInterner`](#stringinterner) | Type | Contiguous arena-backed byte-slice interner with region-polymorphic lookup and O(1) ID resolution. |
| [`SystemAllocator`](#systemallocator) | Type | Freestanding OS-backed general-purpose heap allocator discharging `/mem/Alloc R` without requiring `libc`. |
| [`VArena`](#varena) | Type | Virtual-memory backed bump arena mapped into region `R`. |
| [`VArenaDefault`](#varenadefault) | Type | Default virtual-memory arena (64 MiB virtual reserve, 64 KiB initial commit). |
| [`VArray`](#varray) | Type | Virtual-memory backed dynamic array mapped into region `R` with maximum capacity `N`. |
| [`WasmAllocator`](#wasmallocator) | Type | Freestanding zero-import Wasm32 linear-memory allocator targeting `'Shared` (Memory 0). |
| [`Write`](#write) | Effect | Memory write effect for region `R` (`/mem/Write R`). |
| [`alignBackward`](#alignbackward) | Function | Round `addr_val` downward to the nearest multiple of `alignment`. |
| [`alignBackwardT`](#alignbackwardt) | Function | Polymorphic integer version of `alignBackward`. |
| [`alignForward`](#alignforward) | Function | Round `addr_val` upward to the nearest multiple of `alignment`. |
| [`alignForwardT`](#alignforwardt) | Function | Polymorphic integer version of `alignForward`. |
| [`alloc`](#alloc-1) | Function | Allocate a slice of `count` elements of `T` in region `R` via the ambient `/mem/Alloc R` effect. |
| [`allocZeroed`](#alloczeroed) | Function | Allocate a zero-initialized slice of `count` elements of `T` in region `R` via `/mem/Alloc R`. |
| [`asBytes`](#asbytes) | Function | View a typed pointer `ptr R T` as a raw byte slice `ptr R slice U8`. |
| [`copy`](#copy) | Function | Copy elements from `src` into `dst` (handling overlap); traps in `.safe` mode if `dst.len < src.len`. |
| [`copyChecked`](#copychecked) | Function | Copy elements from `src` into `dst`, unwinding `/ctrl/Reject` if `dst.len < src.len`. |
| [`copyFromBytes`](#copyfrombytes) | Function | Copy `/refl/sizeOf T` raw bytes from `src` into `dst`. |
| [`create`](#create) | Function | Allocate a single value of type `T` in region `R` via `/mem/Alloc R`. |
| [`createZeroed`](#createzeroed) | Function | Allocate a zero-initialized value of type `T` in region `R` via `/mem/Alloc R`. |
| [`destroy`](#destroy) | Function | Free a single value previously allocated via `/mem/Alloc R`. |
| [`emptySlice`](#emptyslice) | Function | Return a valid empty slice `ptr R slice T` with a properly aligned non-null base pointer. |
| [`endsWith`](#endswith) | Function | Returns `true` if `haystack` ends with the elements of `suffix`. |
| [`eql`](#eql) | Function | Returns `true` if `a` and `b` have equal length and element-wise equal contents. |
| [`fill`](#fill) | Function | Set every element of `dst` to `value`. |
| [`fixedBufferAllocator`](#fixedbufferallocator-1) | Function | Construct a `FixedBufferAllocator RBuf` over caller-provided byte slice `buf`. |
| [`free`](#free) | Function | Free a slice previously allocated via `/mem/Alloc R`. |
| [`getChecked`](#getchecked) | Function | Read element `index` from `s`, unwinding `/ctrl/Reject` if `index >= s.len`. |
| [`getPtrChecked`](#getptrchecked) | Function | Return a pointer to element `index` of `s`, unwinding `/ctrl/Reject` if `index >= s.len`. |
| [`indexOf`](#indexof) | Function | Index of the first element equal to `needle` in `haystack`, or `null` if absent. |
| [`isAligned`](#isaligned) | Function | Returns `true` if `addr_val` is an exact multiple of `alignment`. |
| [`isEmpty`](#isempty) | Function | Returns `true` if slice `s` has length 0. |
| [`len`](#len) | Function | Return the number of elements in slice `s`. |
| [`move`](#move) | Function | Copies elements from `src` slice into `dst` slice (handling overlap), trapping in `.safe` mode if `dst.len < src.len`. |
| [`moveChecked`](#movechecked) | Function | Copies elements from `src` slice into `dst` slice (handling overlap), unwinding with `/ctrl/Reject` if `dst.len < src.len`. |
| [`realloc`](#realloc) | Function | Resize or reallocate a slice via `/mem/Alloc R`. |
| [`rtAllocRaw`](#rtallocraw) | Function | Allocate `size` uninitialized raw bytes from the freestanding runtime heap without requiring `libc`. |
| [`rtFreeRaw`](#rtfreeraw) | Function | Release a raw pointer previously returned by `rtAllocRaw`. |
| [`sliceAsBytes`](#sliceasbytes) | Function | View a typed slice `ptr R slice T` as a raw byte slice `ptr R slice U8`. |
| [`sliceChecked`](#slicechecked) | Function | Return the sub-slice `s[lo ..< hi]`, unwinding `/ctrl/Reject` if `lo > hi` or `hi > s.len`. |
| [`sort`](#sort) | Function | Sort `items` in place with heapsort (`O(n log n)` worst-case, `O(1)` stack, zero allocations). |
| [`startsWith`](#startswith) | Function | Returns `true` if `haystack` begins with the elements of `prefix`. |
| [`systemAllocator`](#systemallocator-1) | Function | Construct a freestanding `SystemAllocator R` handle targeting memory region `R`. |
| [`system_allocator`](#system_allocator) | Constant | Pre-instantiated freestanding system heap allocator targeting region `'Shared`. |
| [`zero`](#zero) | Function | Zero-initialize the memory pointed to by `target`. |
| [`zeroes`](#zeroes) | Function | Return a zero-initialized value of type `T`. |

## Subspace `/mem/EndRegion`

### `end`

```tess
end : fun $R: Region, () -> () with [/mem/EndRegion R]
```

Explicitly ends the lifetime of region `R`.

## Subspace `/mem/Alignment`

### `page`

```tess
page : Alignment
```

Target virtual-memory page alignment (with `.alignFwd` helper).

## Effects

### `Alloc`

```tess
Alloc = effect Region
```

Ambient tail-resumptive heap allocation effect targeting region `R`.

**Operations**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `allocRaw` | `fun USize, USize -> opt ptr Self slice U8` | Allocate `byte_len` bytes aligned to `alignment`, returning `null` on failure. |
| `resizeRaw` | `fun ptr Self slice U8, USize, USize -> Bool` | Attempt to resize `buf` in place to `new_len` bytes, returning `true` on success. |
| `freeRaw` | `fun ptr Self slice U8, USize -> ()` | Release a byte slice previously returned by `allocRaw`. |

### `EndRegion`

```tess
EndRegion = effect Region
```

Region termination effect for region `R` (`/mem/EndRegion R`).

### `Read`

```tess
Read = effect Region
```

Memory read effect for region `R` (`/mem/Read R`).

### `Write`

```tess
Write = effect Region
```

Memory write effect for region `R` (`/mem/Write R`).

## Types

### `ArenaAllocator`

```tess
ArenaAllocator : fun R: Region -> Type
```

Chained-slab arena allocator over region `R` backed by ambient `/mem/Alloc R`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.head` | `opt ptr R SlabHeader` | Pointer to the active slab header at the head of the slab chain, or `null` if empty. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `ArenaAllocator R` | Empty arena allocator with no allocated slabs. |
| `deinit` | `fun $R2: Region, self: ptr R2 (ArenaAllocator R) -> () with [/mem/Read R, /mem/Write R2, /mem/Read R2, Alloc R]` | Free every slab in the chain via ambient `/mem/Alloc R`. |
| `reset` | `fun $R2: Region, self: ptr R2 (ArenaAllocator R) -> () with [/mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, Alloc R]` | Free all extra slabs and rewind the first slab for reuse. |
| `allocRaw` | `fun $R2: Region, self: ptr R2 (ArenaAllocator R), byte_len: USize, alignment: USize -> opt ptr R slice U8 with [/mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, Alloc R]` | Bump-allocate `byte_len` bytes aligned to `alignment`, allocating a new slab when needed. |
| `resizeRaw` | `fun $R2: Region, self: ptr R2 (ArenaAllocator R), buf: ptr R slice U8, alignment: USize, new_len: USize -> Bool with [/mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2]` | Resize `buf` in place when it is at the end of the active slab or when shrinking. |
| `freeRaw` | `fun $R2: Region, self: ptr R2 (ArenaAllocator R), buf: ptr R slice U8, alignment: USize -> () with [/mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2]` | Reclaim `buf` if it is the most recent allocation in the active slab. |
| `run` | `fun $R2: Region, self: ptr R2 (ArenaAllocator R), $O: Type, $Rest: Row, body: (fun () -> O with [Alloc R, ...Rest]) -> O with [/mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, Alloc R, ...Rest]` | Execute `body` with ambient `Alloc R` handled by this arena allocator. |

### `ArrayList`

```tess
ArrayList : fun R: Region, T: Type -> Type
```

Unmanaged heap-backed growable array in region `R` using ambient `/mem/Alloc R` for growth and teardown.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.data` | `opt ptr R buffer T` | Pointer to the heap-allocated element buffer, or `null` when capacity is zero. |
| `.count` | `USize` | Number of initialized elements currently stored. |
| `.capacity` | `USize` | Total number of element slots currently allocated in `data`. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `ArrayList R T` | Empty `ArrayList` with no heap allocation. |
| `fromSlice` | `fun $R2: Region, items: ptr R2 slice T -> ArrayList R T with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` | Construct a new `ArrayList` populated with a copy of `items`. |
| `clone` | `fun $R2: Region, self: ptr R2 (ArrayList R T) -> ArrayList R T with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` | Return a shallow copy of this list backed by a fresh allocation in region `R`. |
| `len` | `fun $R2: Region, self: ptr R2 (ArrayList R T) -> USize with [/mem/Read R2]` | Return the current number of stored elements. |
| `cap` | `fun $R2: Region, self: ptr R2 (ArrayList R T) -> USize with [/mem/Read R2]` | Return the current allocated element capacity. |
| `isEmpty` | `fun $R2: Region, self: ptr R2 (ArrayList R T) -> Bool with [/mem/Read R2]` | Return `true` if the list contains no elements. |
| `clear` | `fun $R2: Region, self: ptr R2 (ArrayList R T) -> () with [/mem/Write R2]` | Reset the element count to zero while retaining allocated capacity. |
| `truncate` | `fun $R2: Region, self: ptr R2 (ArrayList R T), new_len: USize -> () with [/mem/Write R2, /mem/Read R2]` | Shorten the list to `new_len` elements if `new_len < count`. |
| `deinit` | `fun $R2: Region, self: ptr R2 (ArrayList R T) -> () with [/mem/Write R2, /mem/Read R2, Alloc R]` | Free the backing buffer via ambient `/mem/Alloc R` and reset length and capacity to zero. |
| `slice` | `fun $R2: Region, self: ptr R2 (ArrayList R T) -> ptr R slice T with [/mem/Read R2]` | Return a slice over all initialized elements. |
| `ensureCapacity` | `fun $R2: Region, self: ptr R2 (ArrayList R T), needed: USize -> () with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, Alloc R]` | Grow the backing buffer if needed to hold at least `needed` elements. |
| `resizeFill` | `fun $R2: Region, self: ptr R2 (ArrayList R T), new_len: USize, fill_val: T -> () with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, Alloc R]` | Resize the list to `new_len` elements, filling any newly added slots with `fill_val`. |
| `append` | `fun $R2: Region, self: ptr R2 (ArrayList R T), item: T -> () with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, Alloc R]` | Append `item` to the end of the list, growing capacity as needed. |
| `appendSlice` | `fun $R2: Region, self: ptr R2 (ArrayList R T), $R3: Region, items: ptr R3 slice T -> () with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, Alloc R, /mem/Read R3]` | Append all elements of `items` to the end of the list. |
| `pop` | `fun $R2: Region, self: ptr R2 (ArrayList R T) -> opt T with [/mem/Read R, /mem/Write R2, /mem/Read R2]` | Remove and return the last element, or `null` if empty. |
| `getChecked` | `fun $R2: Region, self: ptr R2 (ArrayList R T), index: USize -> T with [/ctrl/Reject, /mem/Read R, /mem/Read R2]` | Return the element at `index`, unwinding `/ctrl/Reject` if out of bounds. |
| `getPtrChecked` | `fun $R2: Region, self: ptr R2 (ArrayList R T), index: USize -> ptr R T with [/ctrl/Reject, /mem/Read R2]` | Return a pointer to the element at `index`, unwinding `/ctrl/Reject` if out of bounds. |
| `get` | `fun $R2: Region, self: ptr R2 (ArrayList R T), index: USize -> T with [/ctrl/Reject, /mem/Read R, /mem/Read R2]` | Return the element at `index`, unwinding `/ctrl/Reject` if out of bounds. |
| `getPtr` | `fun $R2: Region, self: ptr R2 (ArrayList R T), index: USize -> ptr R T with [/ctrl/Reject, /mem/Read R2]` | Return a pointer to the element at `index`, unwinding `/ctrl/Reject` if out of bounds. |
| `set` | `fun $R2: Region, self: ptr R2 (ArrayList R T), index: USize, item: T -> () with [/ctrl/Reject, /mem/Write R, /mem/Read R2]` | Overwrite the element at `index` with `item`, unwinding `/ctrl/Reject` if out of bounds. |
| `swapRemove` | `fun $R2: Region, self: ptr R2 (ArrayList R T), index: USize -> T with [/ctrl/Reject, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2]` | Remove and return the element at `index` in O(1) time by moving the last element into its slot. |

### `BitSet`

```tess
BitSet : fun R: Region -> Type
```

Growable dense bitset backed by `ArrayList R U64`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.words` | `ArrayList R U64` | Packed 64-bit word storage where bit `i` lives at word `i / 64`, bit `i % 64`. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `BitSet R` | Empty bitset with zero allocated words. |
| `initCapacity` | `fun n_bits: USize -> BitSet R with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R]` | Create a cleared bitset pre-sized to hold at least `n_bits` bits. |
| `deinit` | `fun $R2: Region, self: ptr R2 (BitSet R) -> () with [/mem/Write R2, /mem/Read R2, Alloc R]` | Free the underlying word storage via ambient `/mem/Alloc R`. |
| `clear` | `fun $R2: Region, self: ptr R2 (BitSet R) -> () with [/mem/Write R, /mem/Write R2, /mem/Read R2]` | Clear all bits to zero while retaining allocated capacity. |
| `bitCapacity` | `fun $R2: Region, self: ptr R2 (BitSet R) -> USize with [/mem/Read R2]` | Return the number of bits currently addressable without growing. |
| `ensureBits` | `fun $R2: Region, self: ptr R2 (BitSet R), n_bits: USize -> () with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, Alloc R]` | Grow word storage with zeroed words to hold at least `n_bits` bits. |
| `isSet` | `fun $R2: Region, self: ptr R2 (BitSet R), bit: USize -> Bool with [/mem/Read R, /mem/Read R2]` | Return `true` if bit `bit` is set. |
| `set` | `fun $R2: Region, self: ptr R2 (BitSet R), bit: USize -> () with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, Alloc R]` | Set bit `bit` to `1`, growing the bitset if needed. |
| `unset` | `fun $R2: Region, self: ptr R2 (BitSet R), bit: USize -> () with [/mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2]` | Clear bit `bit` to `0` if within current capacity. |
| `toggle` | `fun $R2: Region, self: ptr R2 (BitSet R), bit: USize -> () with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, Alloc R]` | Flip bit `bit`, growing the bitset if needed. |
| `count` | `fun $R2: Region, self: ptr R2 (BitSet R) -> USize with [/mem/Read R, /mem/Read R2]` | Return the total number of set bits (population count). |
| `unionWith` | `fun $R2: Region, self: ptr R2 (BitSet R), $R3: Region, other: ptr R3 (BitSet R) -> () with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, Alloc R, /mem/Read R3]` | Update this bitset in place to the bitwise union with `other`. |
| `intersectWith` | `fun $R2: Region, self: ptr R2 (BitSet R), $R3: Region, other: ptr R3 (BitSet R) -> () with [/mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, /mem/Read R3]` | Update this bitset in place to the bitwise intersection with `other`. |

### `BoundedArray`

```tess
BoundedArray : fun T: Type, erase N: Nat -> Type
```

Fixed-capacity inline growable array (`BoundedArray T N`) usable in `local` frames or scoped regions.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.buffer` | `array N T` | Inline fixed-capacity element storage. |
| `.count` | `U32` | Number of initialized elements currently stored. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `BoundedArray T N` | Empty `BoundedArray` with zero initialized elements. |
| `len` | `fun $R: Region, self: ptr R (BoundedArray T N) -> U32 with [/mem/Read R]` | Return the current number of stored elements. |
| `isEmpty` | `fun $R: Region, self: ptr R (BoundedArray T N) -> Bool with [/mem/Read R]` | Return `true` if the array contains no elements. |
| `clear` | `fun $R: Region, self: ptr R (BoundedArray T N) -> () with [/mem/Write R]` | Reset the element count to zero without modifying backing storage. |
| `append` | `fun $R: Region, self: ptr R (BoundedArray T N), item: T -> () with [/ctrl/Reject, /mem/Write R, /mem/Read R]` | Append `item` to the end, unwinding `/ctrl/Reject` if already at capacity `N`. |
| `pop` | `fun $R: Region, self: ptr R (BoundedArray T N) -> opt T with [/mem/Write R, /mem/Read R]` | Remove and return the last element, or `null` if empty. |
| `getChecked` | `fun $R: Region, self: ptr R (BoundedArray T N), index: U32 -> T with [/ctrl/Reject, /mem/Read R]` | Return the element at `index`, unwinding `/ctrl/Reject` if out of bounds. |
| `getPtrChecked` | `fun $R: Region, self: ptr R (BoundedArray T N), index: U32 -> ptr R T with [/ctrl/Reject, /mem/Read R]` | Return a pointer to the element at `index`, unwinding `/ctrl/Reject` if out of bounds. |
| `get` | `fun $R: Region, self: ptr R (BoundedArray T N), index: U32 -> T with [/ctrl/Reject, /mem/Read R]` | Return the element at `index`, unwinding `/ctrl/Reject` if out of bounds. |
| `set` | `fun $R: Region, self: ptr R (BoundedArray T N), index: U32, item: T -> () with [/ctrl/Reject, /mem/Write R, /mem/Read R]` | Overwrite the element at `index` with `item`, unwinding `/ctrl/Reject` if out of bounds. |
| `slice` | `fun $R: Region, self: ptr R (BoundedArray T N) -> ptr R slice T with [/mem/Read R]` | Return a slice over the initialized elements `buffer[0 ..< count]`. |

### `FixedBufferAllocator`

```tess
FixedBufferAllocator : fun RBuf: Region -> Type
```

Bump allocator over a caller-provided byte slice `ptr RBuf slice U8`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.buffer` | `ptr RBuf slice U8` | Caller-provided backing byte slice. |
| `.offset` | `USize` | Current bump allocation offset in bytes. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun buf: ptr RBuf slice U8 -> FixedBufferAllocator RBuf` | Construct a bump allocator backed by `buf`. |
| `reset` | `fun $R2: Region, self: ptr R2 (FixedBufferAllocator RBuf) -> () with [/mem/Write R2]` | Reset the bump offset to zero, reclaiming all allocations in `buffer`. |
| `save` | `fun $R2: Region, self: ptr R2 (FixedBufferAllocator RBuf) -> USize with [/mem/Read R2]` | Return the current bump offset as a rollback checkpoint. |
| `restore` | `fun $R2: Region, self: ptr R2 (FixedBufferAllocator RBuf), mark: USize -> () with [/mem/Write R2]` | Rewind the bump offset to a previously saved checkpoint `mark`. |
| `allocRaw` | `fun $R2: Region, self: ptr R2 (FixedBufferAllocator RBuf), byte_len: USize, alignment: USize -> opt ptr RBuf slice U8 with [/mem/Write R2, /mem/Read R2]` | Bump-allocate `byte_len` bytes aligned to `alignment`, returning `null` if insufficient space. |
| `resizeRaw` | `fun $R2: Region, self: ptr R2 (FixedBufferAllocator RBuf), buf: ptr RBuf slice U8, alignment: USize, new_len: USize -> Bool with [/mem/Write R2, /mem/Read R2]` | Resize `buf` in place when it is the most recent allocation or when shrinking. |
| `freeRaw` | `fun $R2: Region, self: ptr R2 (FixedBufferAllocator RBuf), buf: ptr RBuf slice U8, alignment: USize -> () with [/mem/Write R2, /mem/Read R2]` | Reclaim `buf` if it is the most recent allocation at the top of the buffer. |
| `run` | `fun $R2: Region, self: ptr R2 (FixedBufferAllocator RBuf), $O: Type, $Rest: Row, body: (fun () -> O with [Alloc RBuf, ...Rest]) -> O with [/mem/Write R2, /mem/Read R2, ...Rest]` | Execute `body` with ambient `Alloc RBuf` handled by this bump allocator. |

### `FreeListAllocator`

```tess
FreeListAllocator : fun R: Region -> Type
```

Coalescing segregated free-list allocator over a contiguous, growable byte range in region `R`.

Block layout (16-byte aligned, minimum block size 32 bytes):
- Header at `blk + 0`: `size_and_flags: USize` (`total_size | flag_used(1) | flag_prev_used(2)`).
- Free blocks store `prev_free` at `blk + word`, `next_free` at `blk + 2*word`,
  and `footer_size` at `blk + total_size - word` for O(1) bidirectional coalescing.
- Allocated blocks store their `blk` header address at `user_ptr - word`,
  supporting arbitrary power-of-two alignments in O(1) on `freeRaw` / `resizeRaw`.
- The final 16 bytes of `[heap_start .. heap_end)` hold a permanent `flag_used` epilogue sentinel.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.heap_start` | `USize` | Start address (16-byte-aligned) of the managed heap range. |
| `.heap_end` | `USize` | Exclusive end address (16-byte-aligned) of the managed heap range. |
| `.bin_bitmap` | `U32` | Bitmask indicating which segregated size-class bins are non-empty. |
| `.bins` | `array 16 USize` | Doubly-linked free-list head addresses indexed by size-class bin. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `FreeListAllocator R` | Uninitialized free-list allocator with an empty managed range. |
| `isInitialized` | `fun $R2: Region, self: ptr R2 (FreeListAllocator R) -> Bool with [/mem/Read R2]` | Return `true` if the allocator has been initialized over a valid address range. |
| `unlinkFree` | `fun $R2: Region, self: ptr R2 (FreeListAllocator R), blk: USize, sz: USize -> () with [/mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2]` | Remove free block `blk` of size `sz` from its segregated free-list bin. |
| `linkFree` | `fun $R2: Region, self: ptr R2 (FreeListAllocator R), blk: USize, sz: USize -> () with [/mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2]` | Insert free block `blk` of size `sz` at the head of its segregated free-list bin. |
| `writeFreeBlock` | `fun $R2: Region, self: ptr R2 (FreeListAllocator R), blk: USize, sz: USize, prev_used: USize -> () with [/mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2]` | Write boundary tags for a free block at `blk` and link it into the free list. |
| `coalesceAndInsert` | `fun $R2: Region, self: ptr R2 (FreeListAllocator R), blk_in: USize, sz_in: USize, prev_used_in: USize -> () with [/mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2]` | Coalesce a freed block with adjacent free neighbors and insert the merged block into the free list. |
| `initRegion` | `fun $R2: Region, self: ptr R2 (FreeListAllocator R), start_addr: USize, end_addr: USize -> Bool with [/mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2]` | Initialize the allocator over a 16-byte-aligned contiguous range `[start_addr .. end_addr)`. |
| `initSlice` | `fun $R2: Region, self: ptr R2 (FreeListAllocator R), buf: ptr R slice U8 -> Bool with [/mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2]` | Convenience initializer over a caller-provided byte slice `ptr R slice U8`. |
| `extendRegion` | `fun $R2: Region, self: ptr R2 (FreeListAllocator R), new_end_addr: USize -> Bool with [/mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2]` | Extend the managed contiguous range from `self.heap_end` to `new_end_addr` (16-byte aligned). |
| `allocRaw` | `fun $R2: Region, self: ptr R2 (FreeListAllocator R), byte_len: USize, alignment: USize -> opt ptr R slice U8 with [/mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2]` | Allocate `byte_len` bytes aligned to `alignment`, returning `null` when no fitting block exists. |
| `resizeRaw` | `fun $R2: Region, self: ptr R2 (FreeListAllocator R), buf: ptr R slice U8, alignment: USize, new_len: USize -> Bool with [/mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2]` | Resize `buf` in place by shrinking or absorbing an immediately following free block. |
| `freeRaw` | `fun $R2: Region, self: ptr R2 (FreeListAllocator R), buf: ptr R slice U8, alignment: USize -> () with [/mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2]` | Free a previously allocated slice and coalesce it with adjacent free blocks. |
| `run` | `fun $R2: Region, self: ptr R2 (FreeListAllocator R), $O: Type, $Rest: Row, body: (fun () -> O with [Alloc R, ...Rest]) -> O with [/mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, ...Rest]` | Execute `body` with ambient `Alloc R` handled by this free-list allocator. |

### `HashMap`

```tess
HashMap : fun R: Region, K: Type, V: Type -> Type with [Hash K]
```

Interface-constrained open-addressing hash map keyed by any `K` implementing `/hash/Hash`.

### `HashMapCustom`

```tess
HashMapCustom : fun
    R: Region
    K: Type
    V: Type
    $KeyEff: Row
    erase hashKey: (fun K -> U64 with [...KeyEff])
    erase eqlKey: (fun K, K -> Bool with [...KeyEff])
-> Type
```

Open-addressing hash map with explicit custom `hashKey` and `eqlKey` callbacks.

For keys implementing `/hash/Hash` (integers, `Bool`, `ptr R slice U8`, and custom newtypes), prefer `HashMap R K V`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.entries` | `opt ptr R buffer struct { .state: U8 = 0, .hash: U64 = 0, .key: K = undefined, .value: V = undefined }` | Pointer to the open-addressing bucket array, or `null` when empty. |
| `.capacity` | `USize` | Number of bucket slots (always zero or a power of two). |
| `.count` | `USize` | Number of live key/value entries. |
| `.used` | `USize` | Number of occupied plus tombstone slots used to trigger rehashing. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `HashMapCustom R K V hashKey eqlKey` | Empty hash map with no allocated bucket table. |
| `len` | `fun $R2: Region, self: ptr R2 (HashMapCustom R K V hashKey eqlKey) -> USize with [/mem/Read R2]` | Return the number of live entries in the map. |
| `isEmpty` | `fun $R2: Region, self: ptr R2 (HashMapCustom R K V hashKey eqlKey) -> Bool with [/mem/Read R2]` | Return `true` if the map contains no live entries. |
| `clear` | `fun $R2: Region, self: ptr R2 (HashMapCustom R K V hashKey eqlKey) -> () with [/mem/Write R, /mem/Write R2, /mem/Read R2]` | Mark all bucket slots empty while retaining the allocated table. |
| `deinit` | `fun $R2: Region, self: ptr R2 (HashMapCustom R K V hashKey eqlKey) -> () with [/mem/Write R2, /mem/Read R2, Alloc R]` | Free the bucket table via ambient `/mem/Alloc R` and reset all counters. |
| `clearScratch` | `fun $R2: Region, self: ptr R2 (HashMapCustom R K V hashKey eqlKey) -> () with [/mem/Write R, /mem/Write R2, /mem/Read R2, Alloc R]` | Zero-thrash scratch clearing: no-op when already empty; frees oversized bucket tables (> 2048) instead of zeroing them. |
| `rehash` | `fun $R2: Region, self: ptr R2 (HashMapCustom R K V hashKey eqlKey), new_cap: USize -> () with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, Alloc R]` | Reallocate the bucket table to `new_cap` slots and reinsert all live entries. |
| `getPtr` | `fun $R2: Region, self: ptr R2 (HashMapCustom R K V hashKey eqlKey), key: K -> opt ptr R V with [/mem/Read R, /mem/Read R2, ...KeyEff]` | Return a pointer to the value stored for `key`, or `null` if absent. |
| `get` | `fun $R2: Region, self: ptr R2 (HashMapCustom R K V hashKey eqlKey), key: K -> opt V with [/mem/Read R, /mem/Read R2, ...KeyEff]` | Return a copy of the value stored for `key`, or `null` if absent. |
| `contains` | `fun $R2: Region, self: ptr R2 (HashMapCustom R K V hashKey eqlKey), key: K -> Bool with [/mem/Read R, /mem/Read R2, ...KeyEff]` | Return `true` if `key` is present in the map. |
| `getOrPut` | `fun $R2: Region, self: ptr R2 (HashMapCustom R K V hashKey eqlKey), key: K -> struct { .found_existing: Bool, .value_ptr: ptr R V } with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, Alloc R, ...KeyEff]` | Look up `key` or insert a new slot for it, returning whether it existed and a pointer to its value. |
| `put` | `fun $R2: Region, self: ptr R2 (HashMapCustom R K V hashKey eqlKey), key: K, value: V -> () with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, Alloc R, ...KeyEff]` | Insert or overwrite the entry for `key` with `value`. |
| `remove` | `fun $R2: Region, self: ptr R2 (HashMapCustom R K V hashKey eqlKey), key: K -> opt V with [/mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, ...KeyEff]` | Remove `key` from the map and return its previous value, or `null` if absent. |

### `InternId`

```tess
InternId = newtype U32
```

Interned string handle produced by `StringInterner R`.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `raw` | `fun self: InternId -> U32` | Return the underlying `U32` index of this interned handle. |

### `Map`

```tess
Map = newtype ()
```

Virtual memory mapping namespace (`/mem/Map/{map, unmap, protect}`).

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `map` | `fun size: USize, $O: Type -> O with [/host/Interop, /unsafe/Transmute, /ctrl/Err]` | Map `size` bytes of virtual memory from the host or OS. |
| `unmap` | `fun $R: Region, $A: Row, $P: Type, p: ptr R [...A] P -> () with [/host/Interop, /unsafe/Transmute]` | Release a virtual memory mapping previously acquired with `/mem/Map/map`. |
| `protect` | `fun $R: Region, $A: Row, $SA: Row, $T: Type, mem: ptr R [...A] slice [...SA] T, flags: ProtectFlags -> () with [/host/Interop, /ctrl/Err]` | Update page protection flags (`read`, `write`, `exec`) on a mapped memory slice. |

### `ProtectFlags`

```tess
ProtectFlags = ProtectFlags
```

Virtual memory page protection flags (`read`, `write`, `exec`) for `/mem/Map.protect`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.read` | `Bool` | Allow reading from the mapped pages. |
| `.write` | `Bool` | Allow writing to the mapped pages. |
| `.exec` | `Bool` | Allow executing code from the mapped pages. |

### `ReadWrite`

```tess
ReadWrite : fun Region -> Row
```

Convenience row constructor returning `[/mem/Read R, /mem/Write R]`.

### `SlotHandle`

```tess
SlotHandle = SlotHandle
```

Generational handle returned by `SlotMap` identifying a slot index and ABA-protection generation.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.storage_index` | `U32` | Zero-based index inside the backing slot array. |
| `.generation` | `U32` | Generation counter incremented on every removal to detect stale handles. |

### `SlotMap`

```tess
SlotMap : fun R: Region, T: Type -> Type
```

Generational slot pool in region `R` storing values of type `T` with O(1) slot reuse and use-after-free detection.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.slots` | `ArrayList R struct { .generation: U32 = 0, .alive: Bool = false, .value: T = undefined }` | Contiguous backing array of generational slots. |
| `.freelist` | `ArrayList R U32` | Stack of recycled slot indices available for O(1) reuse. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun () -> SlotMap R T` | Construct an empty `SlotMap` with no heap allocation. |
| `len` | `fun $R2: Region, self: ptr R2 (SlotMap R T) -> U32 with [/mem/Read R2]` | Return the total number of backing slot entries (live and recycled). |
| `deinit` | `fun $R2: Region, self: ptr R2 (SlotMap R T) -> () with [/mem/Write R2, /mem/Read R2, Alloc R]` | Release backing slot and freelist allocations via ambient `/mem/Alloc R`. |
| `reserveSlot` | `fun $R2: Region, self: ptr R2 (SlotMap R T), max_cap: opt U32 -> U32 with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, Alloc R]` | Reserve an unused slot index (up to optional `max_cap`) without yet marking it live. |
| `releaseUnusedSlot` | `fun $R2: Region, self: ptr R2 (SlotMap R T), idx: U32 -> () with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, Alloc R]` | Return a previously reserved but uncommitted slot index back to the freelist. |
| `commitSlot` | `fun $R2: Region, self: ptr R2 (SlotMap R T), idx: U32, value: T -> SlotHandle with [/mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2]` | Populate a reserved slot `idx` with `value`, mark it live, and return its `SlotHandle`. |
| `insert` | `fun $R2: Region, self: ptr R2 (SlotMap R T), value: T -> SlotHandle with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, Alloc R]` | Insert `value` into a free or newly appended slot and return its `SlotHandle`. |
| `getPtr` | `fun $R2: Region, self: ptr R2 (SlotMap R T), idx: U32, gen: U32 -> ptr R T with [/ctrl/Err, /mem/Read R, /mem/Read R2]` | Borrow a pointer to the live value at `(idx, gen)`, unwinding `'UseAfterFree` if stale. |
| `get` | `fun $R2: Region, self: ptr R2 (SlotMap R T), idx: U32, gen: U32 -> T with [/ctrl/Err, /mem/Read R, /mem/Read R2]` | Read a copy of the live value at `(idx, gen)`, unwinding `'UseAfterFree` if stale. |
| `remove` | `fun $R2: Region, self: ptr R2 (SlotMap R T), idx: U32, gen: U32 -> T with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, Alloc R]` | Remove and return the live value at `(idx, gen)`, incrementing its generation for ABA safety. |

### `StringInterner`

```tess
StringInterner : fun R: Region -> Type
```

Contiguous arena-backed byte-slice interner with region-polymorphic lookup and O(1) ID resolution.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.bytes` | `ArrayList R U8` | Contiguous storage of all interned byte slices (each NUL-terminated). |
| `.spans` | `ArrayList R struct { .start: U32 = 0, .len: U32 = 0, .hash: U64 = 0 }` | Metadata table mapping each `InternId` index to its byte span and hash. |
| `.buckets` | `opt ptr R slice U32` | Open-addressing hash table storing 1-based `InternId` indices (`0` means empty). |
| `.bucket_cap` | `USize` | Number of slots in `buckets` (always zero or a power of two). |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `StringInterner R` | Empty string interner with no heap allocations. |
| `deinit` | `fun $R2: Region, self: ptr R2 (StringInterner R) -> () with [/mem/Write R2, /mem/Read R2, Alloc R]` | Free all internal byte, span, and hash-bucket buffers. |
| `len` | `fun $R2: Region, self: ptr R2 (StringInterner R) -> USize with [/mem/Read R2]` | Byte length of the interned string excluding its trailing NUL byte. |
| `get` | `fun $R2: Region, self: ptr R2 (StringInterner R), id: InternId -> ptr R slice U8 with [/mem/Read R, /mem/Read R2]` | Resolve `id` to its interned byte slice in O(1) time. |
| `rehash` | `fun $R2: Region, self: ptr R2 (StringInterner R), new_cap: USize -> () with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, Alloc R]` | Resize the hash bucket table to `new_cap` slots and reindex all interned strings. |
| `lookup` | `fun $R2: Region, self: ptr R2 (StringInterner R), $RS: Region, s: ptr RS slice U8 -> opt InternId with [/mem/Read R, /mem/Read R2, /mem/Read RS]` | Look up `s` without inserting and return its `InternId`, or `null` if not interned. |
| `intern` | `fun $R2: Region, self: ptr R2 (StringInterner R), $RS: Region, s: ptr RS slice U8 -> InternId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, Alloc R, /mem/Read RS]` | Return the existing `InternId` for `s`, or copy and intern `s` into the arena. |

### `SystemAllocator`

```tess
SystemAllocator : fun R: Region -> Type
```

Freestanding OS-backed general-purpose heap allocator discharging `/mem/Alloc R` without requiring `libc`.

Backed by `tess_rt_alloc`/`tess_rt_free` (direct `mmap` slab/large allocator on Linux no-libc,
`HeapAlloc(GetProcessHeap())` on Windows no-libc, and system `malloc`/`free` when linked with `libc`).

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `allocRaw` | `fun self: SystemAllocator R, byte_len: USize, alignment: USize -> opt ptr R slice U8 with [/host/Interop]` | Allocate `byte_len` bytes with power-of-two `alignment`, returning `null` on failure. |
| `resizeRaw` | `fun self: SystemAllocator R, buf: ptr R slice U8, alignment: USize, new_len: USize -> Bool with [/host/Interop]` | Attempt to resize an allocation in place (succeeds when shrinking `new_len <= buf.len`). |
| `freeRaw` | `fun self: SystemAllocator R, buf: ptr R slice U8, alignment: USize -> () with [/host/Interop]` | Release a byte slice previously allocated with `alignment`. |
| `run` | `fun self: SystemAllocator R, $O: Type, $Rest: Row, body: (fun () -> O with [Alloc R, ...Rest]) -> O with [/host/Interop, ...Rest]` | Execute `body` with `/mem/Alloc R` discharged by this freestanding system allocator. |

### `VArena`

```tess
VArena : fun
    R: Region
    erase max_capacity: Nat
    erase initial_capacity: Nat
-> Type
```

Virtual-memory backed bump arena mapped into region `R`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.mapped_memory` | `opt ptr R [Attr align .page] array total_mapped_size U8` | Lazily reserved virtual address range backing the arena. |
| `.capacity` | `USize` | Number of bytes currently backed by committed read/write pages. |
| `.count` | `USize` | Current bump allocation offset in bytes. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `VArena R max_capacity initial_capacity` | Empty `VArena` with no reserved virtual address space. |
| `deinit` | `fun $R2: Region, self: ptr R2 (VArena R max_capacity initial_capacity) -> () with [/mem/Write R2, /mem/Read R2, /mem/EndRegion R]` | Unmap the virtual address range and end region `R`. |
| `save` | `fun $R2: Region, self: ptr R2 (VArena R max_capacity initial_capacity) -> USize with [/mem/Read R2]` | Return the current bump offset as a rollback checkpoint. |
| `restore` | `fun $R2: Region, self: ptr R2 (VArena R max_capacity initial_capacity), mark: USize -> () with [/mem/Write R2]` | Rewind the bump offset to a previously saved checkpoint `mark`. |
| `reset` | `fun $R2: Region, self: ptr R2 (VArena R max_capacity initial_capacity) -> () with [/mem/Write R2]` | Reset the bump offset to zero while keeping committed pages. |
| `ensureCapacity` | `fun $R2: Region, self: ptr R2 (VArena R max_capacity initial_capacity), req_cap: USize -> Bool with [/mem/Write R2, /mem/Read R2]` | Reserve and commit enough virtual memory pages to cover at least `req_cap` bytes. |
| `allocRaw` | `fun $R2: Region, self: ptr R2 (VArena R max_capacity initial_capacity), byte_len: USize, alignment: USize -> opt ptr R slice U8 with [/mem/Write R2, /mem/Read R2]` | Bump-allocate `byte_len` bytes aligned to `alignment`, committing pages as needed. |
| `resizeRaw` | `fun $R2: Region, self: ptr R2 (VArena R max_capacity initial_capacity), buf: ptr R slice U8, alignment: USize, new_len: USize -> Bool with [/mem/Write R2, /mem/Read R2]` | Resize `buf` in place when it is the top allocation or when shrinking. |
| `freeRaw` | `fun $R2: Region, self: ptr R2 (VArena R max_capacity initial_capacity), buf: ptr R slice U8, alignment: USize -> () with [/mem/Write R2, /mem/Read R2]` | Reclaim `buf` if it is the most recent allocation at the top of the arena. |
| `run` | `fun $R2: Region, self: ptr R2 (VArena R max_capacity initial_capacity), $O: Type, $Rest: Row, body: (fun () -> O with [Alloc R, ...Rest]) -> O with [/mem/Write R2, /mem/Read R2, ...Rest]` | Execute `body` with ambient `Alloc R` handled by this virtual-memory arena. |

### `VArenaDefault`

```tess
VArenaDefault : fun R: Region -> Type
```

Default virtual-memory arena (64 MiB virtual reserve, 64 KiB initial commit).

### `VArray`

```tess
VArray : fun R: Region, T: Type, erase N: Nat -> Type
```

Virtual-memory backed dynamic array mapped into region `R` with maximum capacity `N`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.mapped_memory` | `opt ptr R [Attr align .page] array total_mapped_size U8` | Lazily reserved virtual address range backing the array elements. |
| `.count` | `U32` | Number of initialized elements currently stored. |
| `.committed` | `U32` | Number of element slots currently backed by read/write committed pages. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `VArray R T N` | Empty `VArray` with no reserved virtual address space. |
| `len` | `fun $R2: Region, self: ptr R2 (VArray R T N) -> U32 with [/mem/Read R2]` | Return the current number of stored elements. |
| `isEmpty` | `fun $R2: Region, self: ptr R2 (VArray R T N) -> Bool with [/mem/Read R2]` | Return `true` if the array contains no elements. |
| `clear` | `fun $R2: Region, self: ptr R2 (VArray R T N) -> () with [/mem/Write R2]` | Reset the element count to zero while keeping committed pages. |
| `truncate` | `fun $R2: Region, self: ptr R2 (VArray R T N), new_len: U32 -> () with [/mem/Write R2, /mem/Read R2]` | Shorten the array to `new_len` elements if `new_len < count`. |
| `deinit` | `fun $R2: Region, self: ptr R2 (VArray R T N) -> () with [/mem/Write R2, /mem/Read R2, /mem/EndRegion R]` | Unmap the virtual address range and end region `R`. |
| `ensureCapacity` | `fun $R2: Region, self: ptr R2 (VArray R T N), req_cap: U32 -> () with [/ctrl/Err, /mem/Write R2, /mem/Read R2]` | Reserve and commit enough virtual memory pages to hold at least `req_cap` elements. |
| `addSlots` | `fun $R2: Region, self: ptr R2 (VArray R T N), index: U32, count: U32 -> () with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2]` | Insert `count` uninitialized element slots at `index`, shifting trailing elements right. |
| `delSlots` | `fun $R2: Region, self: ptr R2 (VArray R T N), index: U32, count: U32 -> () with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2]` | Remove `count` element slots starting at `index`, shifting trailing elements left. |
| `insert` | `fun $R2: Region, self: ptr R2 (VArray R T N), index: U32, value: T -> () with [/ctrl/Reject, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2]` | Insert `value` at `index`, shifting trailing elements right. |
| `remove` | `fun $R2: Region, self: ptr R2 (VArray R T N), index: U32 -> T with [/ctrl/Reject, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2]` | Remove and return the element at `index`, shifting trailing elements left. |
| `append` | `fun $R2: Region, self: ptr R2 (VArray R T N), value: T -> () with [/ctrl/Reject, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2]` | Append `value` to the end of the array. |
| `pop` | `fun $R2: Region, self: ptr R2 (VArray R T N) -> opt T with [/ctrl/Reject, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2]` | Remove and return the last element, or `null` if empty. |
| `get` | `fun $R2: Region, self: ptr R2 (VArray R T N), $S: Type, sub_expr: S -> (Selection R T S).Result with [/ctrl/Reject, /mem/Read R2, Selection R T S]` | Select an element or sub-slice using `sub_expr`, unwinding `/ctrl/Reject` if unmapped or out of bounds. |
| `slice` | `fun $R2: Region, self: ptr R2 (VArray R T N) -> ptr R slice T with [/ctrl/Reject, /mem/Read R2]` | Return a slice over all currently stored elements, unwinding `/ctrl/Reject` if unmapped. |

### `WasmAllocator`

```tess
WasmAllocator = newtype struct { .heap: FreeListAllocator 'Shared = FreeListAllocator 'Shared { .heap_start: 0, .heap_end: 0, .bin_bitmap: 0, .bins: array 16 USize [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0] } }
```

Freestanding zero-import Wasm32 linear-memory allocator targeting `'Shared` (Memory 0).

Manages memory above `/instr/wasmHeapBase ()` and grows on demand via `/instr/wasmMemoryGrow`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.heap` | `FreeListAllocator 'Shared` | Underlying coalescing free-list allocator managing `'Shared` linear memory. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `WasmAllocator` | Uninitialized Wasm32 linear-memory allocator. |
| `ensureInit` | `fun $R2: Region, self: ptr R2 WasmAllocator -> Bool with [/mem/Read 'Shared, /mem/Write 'Shared, /mem/Write R2, /mem/Read R2]` | Lazily initialize the free-list heap above `/instr/wasmHeapBase ()`, growing linear memory if needed. |
| `allocRaw` | `fun $R2: Region, self: ptr R2 WasmAllocator, byte_len: USize, alignment: USize -> opt ptr 'Shared slice U8 with [/mem/Read 'Shared, /mem/Write 'Shared, /mem/Write R2, /mem/Read R2]` | Allocate `byte_len` bytes aligned to `alignment`, growing Wasm linear memory on demand. |
| `resizeRaw` | `fun $R2: Region, self: ptr R2 WasmAllocator, buf: ptr 'Shared slice U8, alignment: USize, new_len: USize -> Bool with [/mem/Read 'Shared, /mem/Write 'Shared, /mem/Write R2, /mem/Read R2]` | Attempt to resize `buf` in place within Wasm linear memory. |
| `freeRaw` | `fun $R2: Region, self: ptr R2 WasmAllocator, buf: ptr 'Shared slice U8, alignment: USize -> () with [/mem/Read 'Shared, /mem/Write 'Shared, /mem/Write R2, /mem/Read R2]` | Return a previously allocated slice to the Wasm linear-memory free list. |
| `run` | `fun $R2: Region, self: ptr R2 WasmAllocator, $O: Type, $Rest: Row, body: (fun () -> O with [Alloc 'Shared, ...Rest]) -> O with [/mem/Read 'Shared, /mem/Write 'Shared, /mem/Write R2, /mem/Read R2, ...Rest]` | Execute `body` with ambient `Alloc 'Shared` handled by this Wasm32 allocator. |

## Constants

### `system_allocator`

```tess
system_allocator : SystemAllocator 'Shared
```

Pre-instantiated freestanding system heap allocator targeting region `'Shared`.

## Functions

### `alignBackward`

```tess
alignBackward : fun addr_val: USize, alignment: USize -> USize
```

Round `addr_val` downward to the nearest multiple of `alignment`.

### `alignBackwardT`

```tess
alignBackwardT : fun $T: Type, addr_val: T, alignment: T -> T
```

Polymorphic integer version of `alignBackward`.

### `alignForward`

```tess
alignForward : fun addr_val: USize, alignment: USize -> USize
```

Round `addr_val` upward to the nearest multiple of `alignment`.

### `alignForwardT`

```tess
alignForwardT : fun $T: Type, addr_val: T, alignment: T -> T
```

Polymorphic integer version of `alignForward`.

### `alloc`

```tess
alloc : fun R: Region, T: Type, count: USize -> ptr R slice T
    with [/ctrl/Err, Alloc R]
```

Allocate a slice of `count` elements of `T` in region `R` via the ambient `/mem/Alloc R` effect.

### `allocZeroed`

```tess
allocZeroed : fun R: Region, T: Type, count: USize -> ptr R slice T
    with [/ctrl/Err, /mem/Write R, Alloc R]
```

Allocate a zero-initialized slice of `count` elements of `T` in region `R` via `/mem/Alloc R`.

### `asBytes`

```tess
asBytes : fun $R: Region, $T: Type, p: ptr R T -> ptr R slice U8
    with [/unsafe/Transmute]
```

View a typed pointer `ptr R T` as a raw byte slice `ptr R slice U8`.

### `copy`

```tess
copy : fun
    $R_dst: Region
    $T: Type
    dst: ptr R_dst slice T
    $R_src: Region
    src: ptr R_src slice T
-> ()
    with [/mem/Read R_src, /mem/Write R_dst]
```

Copy elements from `src` into `dst` (handling overlap); traps in `.safe` mode if `dst.len < src.len`.

### `copyChecked`

```tess
copyChecked : fun
    $R_dst: Region
    $T: Type
    dst: ptr R_dst slice T
    $R_src: Region
    src: ptr R_src slice T
-> ()
    with [/ctrl/Reject, /mem/Read R_src, /mem/Write R_dst]
```

Copy elements from `src` into `dst`, unwinding `/ctrl/Reject` if `dst.len < src.len`.

### `copyFromBytes`

```tess
copyFromBytes : fun
    $Rd: Region
    $T: Type
    dst: ptr Rd T
    $Rs: Region
    src: ptr Rs slice U8
-> ()
    with [/unsafe/Transmute, /ctrl/Err, /mem/Read Rs, /mem/Write Rd]
```

Copy `/refl/sizeOf T` raw bytes from `src` into `dst`.

### `create`

```tess
create : fun R: Region, T: Type -> ptr R T with [/ctrl/Err, Alloc R]
```

Allocate a single value of type `T` in region `R` via `/mem/Alloc R`.

### `createZeroed`

```tess
createZeroed : fun R: Region, T: Type -> ptr R T
    with [/ctrl/Err, /mem/Write R, Alloc R]
```

Allocate a zero-initialized value of type `T` in region `R` via `/mem/Alloc R`.

### `destroy`

```tess
destroy : fun $R: Region, $T: Type, p: ptr R T -> () with [Alloc R]
```

Free a single value previously allocated via `/mem/Alloc R`.

### `emptySlice`

```tess
emptySlice : fun R: Region, T: Type -> ptr R slice T
```

Return a valid empty slice `ptr R slice T` with a properly aligned non-null base pointer.

### `endsWith`

```tess
endsWith : fun
    $R1: Region
    $T: Type
    haystack: ptr R1 slice T
    $R2: Region
    suffix: ptr R2 slice T
-> Bool
    with [/mem/Read R2, /mem/Read R1]
```

Returns `true` if `haystack` ends with the elements of `suffix`.

### `eql`

```tess
eql : fun
    $R1: Region
    $T: Type
    a: ptr R1 slice T
    $R2: Region
    b: ptr R2 slice T
-> Bool
    with [/mem/Read R2, /mem/Read R1]
```

Returns `true` if `a` and `b` have equal length and element-wise equal contents.

### `fill`

```tess
fill : fun $R: Region, $T: Type, dst: ptr R slice T, value: T -> ()
    with [/mem/Write R]
```

Set every element of `dst` to `value`.

### `fixedBufferAllocator`

```tess
fixedBufferAllocator : fun
    $RBuf: Region
    buf: ptr RBuf slice U8
-> FixedBufferAllocator RBuf
```

Construct a `FixedBufferAllocator RBuf` over caller-provided byte slice `buf`.

### `free`

```tess
free : fun $R: Region, $T: Type, s: ptr R slice T -> () with [Alloc R]
```

Free a slice previously allocated via `/mem/Alloc R`.

### `getChecked`

```tess
getChecked : fun $R: Region, $T: Type, s: ptr R slice T, index: USize -> T
    with [/ctrl/Reject, /mem/Read R]
```

Read element `index` from `s`, unwinding `/ctrl/Reject` if `index >= s.len`.

### `getPtrChecked`

```tess
getPtrChecked : fun
    $R: Region
    $T: Type
    s: ptr R slice T
    index: USize
-> ptr R T
    with [/ctrl/Reject]
```

Return a pointer to element `index` of `s`, unwinding `/ctrl/Reject` if `index >= s.len`.

### `indexOf`

```tess
indexOf : fun
    $R: Region
    $T: Type
    haystack: ptr R slice T
    needle: T
-> opt USize
    with [/mem/Read R]
```

Index of the first element equal to `needle` in `haystack`, or `null` if absent.

### `isAligned`

```tess
isAligned : fun addr_val: USize, alignment: USize -> Bool
```

Returns `true` if `addr_val` is an exact multiple of `alignment`.

### `isEmpty`

```tess
isEmpty : fun $R: Region, $T: Type, s: ptr R slice T -> Bool
```

Returns `true` if slice `s` has length 0.

### `len`

```tess
len : fun $R: Region, $T: Type, s: ptr R slice T -> USize
```

Return the number of elements in slice `s`.

### `move`

```tess
move : fun
    $R: Region
    $R1: Region
    $T: Type
    ptr R slice T
    ptr R1 slice T
-> ()
    with [/mem/Write R, /mem/Read R1]
```

Copies elements from `src` slice into `dst` slice (handling overlap), trapping in `.safe` mode if `dst.len < src.len`.

### `moveChecked`

```tess
moveChecked : fun
    $R: Region
    $R1: Region
    $T: Type
    ptr R slice T
    ptr R1 slice T
-> ()
    with [/ctrl/Reject, /mem/Write R, /mem/Read R1]
```

Copies elements from `src` slice into `dst` slice (handling overlap), unwinding with `/ctrl/Reject` if `dst.len < src.len`.

### `realloc`

```tess
realloc : fun
    $R: Region
    $T: Type
    old: ptr R slice T
    new_count: USize
-> ptr R slice T
    with [/ctrl/Err, /mem/Write R, /mem/Read R, Alloc R]
```

Resize or reallocate a slice via `/mem/Alloc R`.

### `rtAllocRaw`

```tess
rtAllocRaw : fun size: USize -> opt ptr 'C Opaque with [/host/Interop]
```

Allocate `size` uninitialized raw bytes from the freestanding runtime heap without requiring `libc`.

### `rtFreeRaw`

```tess
rtFreeRaw : fun p: opt ptr 'C Opaque -> () with [/host/Interop]
```

Release a raw pointer previously returned by `rtAllocRaw`.

### `sliceAsBytes`

```tess
sliceAsBytes : fun $R: Region, $T: Type, s: ptr R slice T -> ptr R slice U8
    with [/unsafe/Transmute]
```

View a typed slice `ptr R slice T` as a raw byte slice `ptr R slice U8`.

### `sliceChecked`

```tess
sliceChecked : fun
    $R: Region
    $T: Type
    s: ptr R slice T
    lo: USize
    hi: USize
-> ptr R slice T
    with [/ctrl/Reject]
```

Return the sub-slice `s[lo ..< hi]`, unwinding `/ctrl/Reject` if `lo > hi` or `hi > s.len`.

### `sort`

```tess
sort : fun
    $R: Region
    $T: Type
    items: ptr R slice T
    $Eff: Row
    less: (fun T, T -> Bool with [...Eff])
-> ()
    with [/mem/Write R, /mem/Read R, ...Eff]
```

Sort `items` in place with heapsort (`O(n log n)` worst-case, `O(1)` stack, zero allocations).

### `startsWith`

```tess
startsWith : fun
    $R1: Region
    $T: Type
    haystack: ptr R1 slice T
    $R2: Region
    prefix: ptr R2 slice T
-> Bool
    with [/mem/Read R2, /mem/Read R1]
```

Returns `true` if `haystack` begins with the elements of `prefix`.

### `systemAllocator`

```tess
systemAllocator : fun R: Region -> SystemAllocator R
```

Construct a freestanding `SystemAllocator R` handle targeting memory region `R`.

### `zero`

```tess
zero : fun $R: Region, $T: Type, target: ptr R T -> () with [/mem/Write R]
```

Zero-initialize the memory pointed to by `target`.

### `zeroes`

```tess
zeroes : fun T: Type -> T
```

Return a zero-initialized value of type `T`.


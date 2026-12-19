# Module `/json`

Lightweight RFC 8259 JSON scanner, flat single-deinit DOM (`Document R`),
and streaming JSON writer helpers over `/io/Out Tag`.

```tess
checkOk = fun R: Region, src: ptr $RS slice U8 -> Bool
    with [/mem/Read RS, /mem/ReadWrite R, /mem/Alloc R, /ctrl/Err].
        doc = local /json/parse R src
        defer doc.deinit ()
        match doc.getField (doc.root ()) "ok".
            val id => doc.asBool id
            null => false
```

| Item | Kind | Summary |
| --- | --- | --- |
| [`Document`](#document) | Type | Flat, single-deinit parsed JSON DOM allocated in region `R`. |
| [`Node`](#node) | Type | Flat arena-stored JSON DOM value node inside `Document R`. |
| [`NodeId`](#nodeid) | Type | Opaque handle indexing a value node inside a `Document R`. |
| [`NodeKind`](#nodekind) | Type | Value kind of a parsed JSON DOM `Node`. |
| [`ObjectEntry`](#objectentry) | Type | Key/value entry inside a parsed JSON object stored in `Document R`. |
| [`Scanner`](#scanner) | Type | Zero-allocation streaming RFC 8259 JSON tokenizer over `ptr R slice U8`. |
| [`Token`](#token) | Type | Zero-copy token produced by `Scanner R`. |
| [`TokenKind`](#tokenkind) | Type | RFC 8259 JSON lexical token discriminant. |
| [`parse`](#parse) | Function | Parse a complete JSON document iteratively into a flat `Document R` allocated via ambient `/mem/Alloc R`. |
| [`scanner`](#scanner-1) | Function | Construct a `Scanner R` over JSON byte slice `src`. |
| [`unescapeInto`](#unescapeinto) | Function | Decode JSON string escape sequences (including `\uXXXX` and UTF-16 surrogate pairs) into `out`. |
| [`writeBool`](#writebool) | Function | Write JSON `true` or `false` literal to ambient `/io/Out Tag`. |
| [`writeBoolBuf`](#writeboolbuf) | Function | Append a JSON boolean literal directly to a byte `ArrayList`. |
| [`writeInt`](#writeint) | Function | Write a signed 64-bit JSON integer to ambient `/io/Out Tag`. |
| [`writeIntBuf`](#writeintbuf) | Function | Append a signed 64-bit JSON integer directly to a byte `ArrayList`. |
| [`writeNull`](#writenull) | Function | Write JSON `null` literal to ambient `/io/Out Tag`. |
| [`writeNullBuf`](#writenullbuf) | Function | Append a JSON `null` literal directly to a byte `ArrayList`. |
| [`writeString`](#writestring) | Function | Write a properly quoted and escaped JSON string to ambient `/io/Out Tag`. |
| [`writeStringBuf`](#writestringbuf) | Function | Append a quoted and escaped JSON string directly to a byte `ArrayList`. |
| [`writeUInt`](#writeuint) | Function | Write an unsigned 64-bit JSON integer to ambient `/io/Out Tag`. |
| [`writeUIntBuf`](#writeuintbuf) | Function | Append an unsigned 64-bit JSON integer directly to a byte `ArrayList`. |

## Types

### `Document`

```tess
Document : fun R: Region -> Type
```

Flat, single-deinit parsed JSON DOM allocated in region `R`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.nodes` | `ArrayList R Node` | Arena of all parsed JSON value nodes. |
| `.array_items` | `ArrayList R NodeId` | Contiguous storage of child `NodeId` slices for all `.array` nodes. |
| `.object_entries` | `ArrayList R ObjectEntry` | Contiguous storage of key/value entries for all `.object` nodes. |
| `.strings` | `ArrayList R U8` | Contiguous UTF-8 byte buffer storing all unescaped strings and object keys. |
| `.root_id` | `NodeId` | Handle of the document's root JSON value. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `Document R` | Empty unparsed document with no heap allocations. |
| `deinit` | `fun $R2: Region, self: ptr R2 (Document R) -> () with [/mem/Write R2, /mem/Read R2, Alloc R]` | Free all internal buffers owned by this document. |
| `root` | `fun $R2: Region, self: ptr R2 (Document R) -> NodeId with [/mem/Read R2]` | Return the `NodeId` of the document's root value. |
| `getNode` | `fun $R2: Region, self: ptr R2 (Document R), id: NodeId -> Node with [/ctrl/Err, /mem/Read R, /mem/Read R2]` | Return the `Node` at `id`, unwinding `/ctrl/Err` if out of range. |
| `kind` | `fun $R2: Region, self: ptr R2 (Document R), id: NodeId -> NodeKind with [/ctrl/Err, /mem/Read R, /mem/Read R2]` | Return the `NodeKind` of node `id`. |
| `isNull` | `fun $R2: Region, self: ptr R2 (Document R), id: NodeId -> Bool with [/ctrl/Err, /mem/Read R, /mem/Read R2]` | Return `true` if node `id` is JSON `null`. |
| `asBool` | `fun $R2: Region, self: ptr R2 (Document R), id: NodeId -> Bool with [/ctrl/Err, /mem/Read R, /mem/Read R2]` | Return the `Bool` value of node `id`, unwinding `/ctrl/Err` on type mismatch. |
| `asI64` | `fun $R2: Region, self: ptr R2 (Document R), id: NodeId -> I64 with [/ctrl/Err, /mem/Read R, /mem/Read R2]` | Return the signed `I64` value of node `id`, unwinding `/ctrl/Err` on type mismatch or overflow. |
| `asU64` | `fun $R2: Region, self: ptr R2 (Document R), id: NodeId -> U64 with [/ctrl/Err, /mem/Read R, /mem/Read R2]` | Return the unsigned `U64` value of node `id`, unwinding `/ctrl/Err` on type mismatch or negative value. |
| `asF64` | `fun $R2: Region, self: ptr R2 (Document R), id: NodeId -> F64 with [/ctrl/Err, /mem/Read R, /mem/Read R2]` | Return the `F64` numeric value of node `id` (converting integers), unwinding `/ctrl/Err` on type mismatch. |
| `asStr` | `fun $R2: Region, self: ptr R2 (Document R), id: NodeId -> ptr R slice U8 with [/ctrl/Err, /mem/Read R, /mem/Read R2]` | Return the unescaped UTF-8 string slice of node `id`, unwinding `/ctrl/Err` on type mismatch. |
| `arrayLen` | `fun $R2: Region, self: ptr R2 (Document R), id: NodeId -> USize with [/ctrl/Err, /mem/Read R, /mem/Read R2]` | Return the number of elements in array node `id`. |
| `arrayGet` | `fun $R2: Region, self: ptr R2 (Document R), id: NodeId, index: USize -> NodeId with [/ctrl/Err, /mem/Read R, /mem/Read R2]` | Return the child `NodeId` at `index` in array node `id`. |
| `objectLen` | `fun $R2: Region, self: ptr R2 (Document R), id: NodeId -> USize with [/ctrl/Err, /mem/Read R, /mem/Read R2]` | Return the number of key/value entries in object node `id`. |
| `entryKey` | `fun $R2: Region, self: ptr R2 (Document R), entry: ObjectEntry -> ptr R slice U8 with [/mem/Read R, /mem/Read R2]` | Return the unescaped UTF-8 key slice for an `ObjectEntry`. |
| `objectEntry` | `fun $R2: Region, self: ptr R2 (Document R), id: NodeId, index: USize -> ObjectEntry with [/ctrl/Err, /mem/Read R, /mem/Read R2]` | Return the `ObjectEntry` at `index` in object node `id`. |
| `getField` | `fun $R2: Region, self: ptr R2 (Document R), obj_id: NodeId, $RK: Region, key: ptr RK slice U8 -> opt NodeId with [/ctrl/Err, /mem/Read R, /mem/Read RK, /mem/Read R2]` | Look up `key` in object node `obj_id` and return its value `NodeId`, or `null` if absent. |
| `requireField` | `fun $R2: Region, self: ptr R2 (Document R), obj_id: NodeId, $RK: Region, key: ptr RK slice U8, msg: ptr 'Constant slice U8 -> NodeId with [/ctrl/Err, /mem/Read R, /mem/Read RK, /mem/Read R2]` | Look up required field `key` in object node `obj_id`, unwinding `'MissingField` with `msg` if absent. |
| `requireStr` | `fun $R2: Region, self: ptr R2 (Document R), obj_id: NodeId, $RK: Region, key: ptr RK slice U8, msg: ptr 'Constant slice U8 -> ptr R slice U8 with [/ctrl/Err, /mem/Read R, /mem/Read RK, /mem/Read R2]` | Look up required string field `key` in object node `obj_id`. |
| `requireU64` | `fun $R2: Region, self: ptr R2 (Document R), obj_id: NodeId, $RK: Region, key: ptr RK slice U8, msg: ptr 'Constant slice U8 -> U64 with [/ctrl/Err, /mem/Read R, /mem/Read RK, /mem/Read R2]` | Look up required unsigned 64-bit integer field `key` in object node `obj_id`. |
| `requireU32` | `fun $R2: Region, self: ptr R2 (Document R), obj_id: NodeId, $RK: Region, key: ptr RK slice U8, msg: ptr 'Constant slice U8 -> U32 with [/ctrl/Err, /mem/Read R, /mem/Read RK, /mem/Read R2]` | Look up required unsigned 32-bit integer field `key` in object node `obj_id`. |
| `requireBool` | `fun $R2: Region, self: ptr R2 (Document R), obj_id: NodeId, $RK: Region, key: ptr RK slice U8, msg: ptr 'Constant slice U8 -> Bool with [/ctrl/Err, /mem/Read R, /mem/Read RK, /mem/Read R2]` | Look up required boolean field `key` in object node `obj_id`. |

### `Node`

```tess
Node = Node
```

Flat arena-stored JSON DOM value node inside `Document R`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.kind` | `NodeKind` | Discriminant identifying which payload fields are active. |
| `.bool_val` | `Bool` | Boolean payload when `kind` is `.bool`. |
| `.is_u64` | `Bool` | Whether an `.int` node stores an unsigned value in `u64_val` rather than `i64_val`. |
| `.i64_val` | `I64` | Signed 64-bit integer payload when `kind` is `.int` and `is_u64` is `false`. |
| `.u64_val` | `U64` | Unsigned 64-bit integer payload when `kind` is `.int` and `is_u64` is `true`. |
| `.f64_val` | `F64` | Floating-point (`F64`) payload when `kind` is `.float`. |
| `.start` | `U32` | Starting index into the document's string, array-item, or object-entry buffer. |
| `.len` | `U32` | Byte length for `.string` or element count for `.array` and `.object`. |

### `NodeId`

```tess
NodeId = newtype U32
```

Opaque handle indexing a value node inside a `Document R`.

### `NodeKind`

```tess
NodeKind = NodeKind
```

Value kind of a parsed JSON DOM `Node`.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.null` |  | JSON `null` value. |
| `.bool` |  | JSON boolean value. |
| `.int` |  | JSON integer value stored in `i64_val` or `u64_val`. |
| `.float` |  | JSON floating-point value stored in `f64_val`. |
| `.string` |  | JSON string value referencing a range in `Document.strings`. |
| `.array` |  | JSON array value referencing a range in `Document.array_items`. |
| `.object` |  | JSON object value referencing a range in `Document.object_entries`. |

### `ObjectEntry`

```tess
ObjectEntry = ObjectEntry
```

Key/value entry inside a parsed JSON object stored in `Document R`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.key_start` | `U32` | Starting byte offset of the unescaped key in `Document.strings`. |
| `.key_len` | `U32` | Byte length of the unescaped key in `Document.strings`. |
| `.val_id` | `NodeId` | Node handle of the entry's value. |

### `Scanner`

```tess
Scanner : fun R: Region -> Type
```

Zero-allocation streaming RFC 8259 JSON tokenizer over `ptr R slice U8`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.src` | `ptr R slice U8` | Underlying UTF-8 JSON input slice. |
| `.pos` | `USize` | Current byte offset into `src`. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun src: ptr R slice U8 -> Scanner R` | Construct a scanner positioned at the start of `src`. |
| `skipWs` | `fun $R2: Region, self: ptr R2 (Scanner R) -> () with [/mem/Read R, /mem/Write R2, /mem/Read R2]` | Advance past any leading RFC 8259 whitespace bytes. |
| `peekByte` | `fun $R2: Region, self: ptr R2 (Scanner R) -> opt U8 with [/mem/Read R, /mem/Write R2, /mem/Read R2]` | Skip leading whitespace and return the next input byte, or `null` at end of input. |
| `next` | `fun $R2: Region, self: ptr R2 (Scanner R) -> struct { .kind: TokenKind = .eof, .raw: ptr R slice U8, .has_escapes: Bool = false, .is_float: Bool = false } with [/ctrl/Err, /mem/Read R, /mem/Write R2, /mem/Read R2]` | Scan and return the next lexical JSON token. |
| `skipValue` | `fun $R2: Region, self: ptr R2 (Scanner R) -> () with [/ctrl/Err, /mem/Read R, /mem/Write R2, /mem/Read R2]` | Skip one complete JSON value iteratively without allocating. |

### `Token`

```tess
Token : fun R: Region -> Type
```

Zero-copy token produced by `Scanner R`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.kind` | `TokenKind` | Lexical token kind. |
| `.raw` | `ptr R slice U8` | Raw byte slice of the token (for `.string`, the unescaped content between quotes). |
| `.has_escapes` | `Bool` | Whether a `.string` token contains backslash escape sequences. |
| `.is_float` | `Bool` | Whether a `.number` token contains a fractional part or exponent. |

### `TokenKind`

```tess
TokenKind = TokenKind
```

RFC 8259 JSON lexical token discriminant.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.object_begin` |  | Opening object brace (`{`). |
| `.object_end` |  | Closing object brace (`}`). |
| `.array_begin` |  | Opening array bracket (`[`). |
| `.array_end` |  | Closing array bracket (`]`). |
| `.colon` |  | Key-value separator colon (`:`). |
| `.comma` |  | Element separator comma (`,`). |
| `.string` |  | Quoted JSON string token. |
| `.number` |  | JSON numeric literal token. |
| `.true` |  | JSON boolean `true` literal token. |
| `.false` |  | JSON boolean `false` literal token. |
| `.null` |  | JSON `null` literal token. |
| `.eof` |  | End-of-input sentinel token. |

## Functions

### `parse`

```tess
parse : fun R: Region, $RS: Region, src: ptr RS slice U8 -> Document R
    with [/ctrl/Err, /mem/Write R, /mem/Read R, Alloc R, /mem/Read RS]
```

Parse a complete JSON document iteratively into a flat `Document R` allocated via ambient `/mem/Alloc R`.

### `scanner`

```tess
scanner : fun $R: Region, src: ptr R slice U8 -> Scanner R
```

Construct a `Scanner R` over JSON byte slice `src`.

### `unescapeInto`

```tess
unescapeInto : fun
    ROut: Region
    $RS: Region
    raw: ptr RS slice U8
    $RO: Region
    out: ptr RO (ArrayList ROut U8)
-> ()
    with [
        /ctrl/Err
        /mem/Read RO
        /mem/Write ROut
        /mem/Read ROut
        Alloc ROut
        /mem/Read RS
        /mem/Write RO
    ]
```

Decode JSON string escape sequences (including `\uXXXX` and UTF-16 surrogate pairs) into `out`.

### `writeBool`

```tess
writeBool : fun erase Tag: Symbol, v: Bool -> () with [Out Tag]
```

Write JSON `true` or `false` literal to ambient `/io/Out Tag`.

### `writeBoolBuf`

```tess
writeBoolBuf : fun
    $Ro: Region
    $R: Region
    out: ptr Ro (ArrayList R U8)
    v: Bool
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

Append a JSON boolean literal directly to a byte `ArrayList`.

### `writeInt`

```tess
writeInt : fun erase Tag: Symbol, v: I64 -> () with [Out Tag]
```

Write a signed 64-bit JSON integer to ambient `/io/Out Tag`.

### `writeIntBuf`

```tess
writeIntBuf : fun
    $Ro: Region
    $R: Region
    out: ptr Ro (ArrayList R U8)
    v: I64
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

Append a signed 64-bit JSON integer directly to a byte `ArrayList`.

### `writeNull`

```tess
writeNull : fun erase Tag: Symbol -> () with [Out Tag]
```

Write JSON `null` literal to ambient `/io/Out Tag`.

### `writeNullBuf`

```tess
writeNullBuf : fun $Ro: Region, $R: Region, out: ptr Ro (ArrayList R U8) -> ()
    with [
        /ctrl/Err
        /mem/Write Ro
        /mem/Read Ro
        /mem/Read R
        /mem/Write R
        Alloc R
    ]
```

Append a JSON `null` literal directly to a byte `ArrayList`.

### `writeString`

```tess
writeString : fun erase Tag: Symbol, $R: Region, s: ptr R slice U8 -> ()
    with [/mem/Read R, Out Tag]
```

Write a properly quoted and escaped JSON string to ambient `/io/Out Tag`.

### `writeStringBuf`

```tess
writeStringBuf : fun
    $Ro: Region
    $R: Region
    out: ptr Ro (ArrayList R U8)
    $Rs: Region
    s: ptr Rs slice U8
-> ()
    with [
        /ctrl/Err
        /mem/Read Rs
        /mem/Write Ro
        /mem/Read Ro
        /mem/Read R
        /mem/Write R
        Alloc R
    ]
```

Append a quoted and escaped JSON string directly to a byte `ArrayList`.

### `writeUInt`

```tess
writeUInt : fun erase Tag: Symbol, v: U64 -> () with [Out Tag]
```

Write an unsigned 64-bit JSON integer to ambient `/io/Out Tag`.

### `writeUIntBuf`

```tess
writeUIntBuf : fun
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

Append an unsigned 64-bit JSON integer directly to a byte `ArrayList`.


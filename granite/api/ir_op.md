# Module `/granite/ir/op`

Target-independent SSA opcodes, predicates, symbol linkages, relocations, and debug/frame metadata kinds.

| Item | Kind | Summary |
| --- | --- | --- |
| [`AtomicRmwOp`](#atomicrmwop) | Type | Atomic read-modify-write operation kind for `atomic_rmw`. |
| [`DataKind`](#datakind) | Type | Static data section classification. |
| [`DataRelocKind`](#datarelockind) | Type | Static data relocation kind. |
| [`FcmpCond`](#fcmpcond) | Type | IEEE-754 floating-point comparison predicate for `fcmp`. |
| [`FrameNoteKind`](#framenotekind) | Type | Continuation, effect handler, and stack-map frame annotation kind (1.3 debugger hook). |
| [`IcmpCond`](#icmpcond) | Type | Integer comparison predicate for `icmp`. |
| [`Linkage`](#linkage) | Type | Symbol linkage visibility in emitted object files. |
| [`MemOrder`](#memorder) | Type | Memory ordering for atomic operations and fences. |
| [`Opcode`](#opcode) | Type | Target-independent SSA instruction opcode. |
| [`SourceLoc`](#sourceloc) | Type | Source location attached to SSA instructions for 1.3 DWARF/CodeView line tables. |
| [`SymKind`](#symkind) | Type | Symbol target category. |
| [`VecLane`](#veclane) | Type | Element lane layout for 128-bit SIMD (`v128`) SSA operations. |
| [`atomicRmwName`](#atomicrmwname) | Function | Returns the canonical text name of an `AtomicRmwOp`. |
| [`dataKindName`](#datakindname) | Function | Returns the canonical text name of a `DataKind`. |
| [`decodeVecLane`](#decodeveclane) | Function | Decodes a `VecLane` from the low byte of an instruction's `aux_u32` field. |
| [`fcmpName`](#fcmpname) | Function | Returns the canonical text name of an `FcmpCond`. |
| [`frameNoteKindName`](#framenotekindname) | Function | Returns the canonical text name of a `FrameNoteKind`. |
| [`hasSideEffects`](#hassideeffects) | Function | Returns `true` if `op` has observable side effects or cannot be eliminated when unused. |
| [`hasSourceLoc`](#hassourceloc) | Function | Returns `true` when `loc` carries a valid source file and line. |
| [`icmpName`](#icmpname) | Function | Returns the canonical text name of an `IcmpCond`. |
| [`isDebugMetaOp`](#isdebugmetaop) | Function | Returns `true` if `op` is a non-materializing debug or frame-annotation pseudo-instruction. |
| [`isOverflowOp`](#isoverflowop) | Function | Returns `true` if `op` produces a secondary `.i8` overflow-flag result (`res1`). |
| [`isTerminator`](#isterminator) | Function | Returns `true` if `op` terminates a basic block. |
| [`linkageName`](#linkagename) | Function | Returns the canonical text name of a `Linkage`. |
| [`memOrderName`](#memordername) | Function | Returns the canonical text name of a `MemOrder`. |
| [`opcodeName`](#opcodename) | Function | Returns the canonical mnemonic name of `op` for `.tssa` printing and parsing. |
| [`parseAtomicRmw`](#parseatomicrmw) | Function | Parses an `AtomicRmwOp` from its canonical text name. |
| [`parseDataKind`](#parsedatakind) | Function | Parses a `DataKind` from its canonical text name. |
| [`parseFcmp`](#parsefcmp) | Function | Parses an `FcmpCond` from its canonical text name. |
| [`parseFrameNoteKind`](#parseframenotekind) | Function | Parses a `FrameNoteKind` from its canonical text name. |
| [`parseIcmp`](#parseicmp) | Function | Parses an `IcmpCond` from its canonical text name. |
| [`parseLinkage`](#parselinkage) | Function | Parses a `Linkage` from its canonical text name. |
| [`parseMemOrder`](#parsememorder) | Function | Parses a `MemOrder` from its canonical text name. |
| [`parseOpcode`](#parseopcode) | Function | Parses an `Opcode` from its canonical `.tssa` mnemonic. |
| [`parseVecLane`](#parseveclane) | Function | Parses a `VecLane` from its canonical `.tssa` text name. |
| [`vecLaneCount`](#veclanecount) | Function | Returns the number of lanes in `lane`. |
| [`vecLaneIsFloat`](#veclaneisfloat) | Function | Returns `true` when `lane` has IEEE-754 floating-point elements. |
| [`vecLaneName`](#veclanename) | Function | Returns the canonical text name of `lane`. |

## Types

### `AtomicRmwOp`

```tess
AtomicRmwOp = AtomicRmwOp
```

Atomic read-modify-write operation kind for `atomic_rmw`.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.xchg` | `0` |  |
| `.add` | `1` |  |
| `.sub` | `2` |  |
| `.and_op` | `3` |  |
| `.or_op` | `4` |  |
| `.xor_op` | `5` |  |

### `DataKind`

```tess
DataKind = DataKind
```

Static data section classification.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.rodata` | `0` |  |
| `.data` | `1` |  |
| `.bss` | `2` |  |
| `.tdata` | `3` |  |
| `.tbss` | `4` |  |
| `.custom` | `5` |  |
| `.init_array` | `6` |  |

### `DataRelocKind`

```tess
DataRelocKind = DataRelocKind
```

Static data relocation kind.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.abs64` | `0` |  |
| `.rel32` | `1` |  |

### `FcmpCond`

```tess
FcmpCond = FcmpCond
```

IEEE-754 floating-point comparison predicate for `fcmp`.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.oeq` | `0` |  |
| `.one` | `1` |  |
| `.olt` | `2` |  |
| `.ole` | `3` |  |
| `.ogt` | `4` |  |
| `.oge` | `5` |  |
| `.ueq` | `6` |  |
| `.une` | `7` |  |
| `.ult` | `8` |  |
| `.ule` | `9` |  |
| `.ugt` | `10` |  |
| `.uge` | `11` |  |
| `.ord` | `12` |  |
| `.uno` | `13` |  |

### `FrameNoteKind`

```tess
FrameNoteKind = FrameNoteKind
```

Continuation, effect handler, and stack-map frame annotation kind (1.3 debugger hook).

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.safepoint` | `0` |  |
| `.cont_entry` | `1` |  |
| `.cont_suspend` | `2` |  |
| `.effect_handler` | `3` |  |
| `.ev_slot_bind` | `4` |  |

### `IcmpCond`

```tess
IcmpCond = IcmpCond
```

Integer comparison predicate for `icmp`.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.eq` | `0` |  |
| `.ne` | `1` |  |
| `.slt` | `2` |  |
| `.sle` | `3` |  |
| `.sgt` | `4` |  |
| `.sge` | `5` |  |
| `.ult` | `6` |  |
| `.ule` | `7` |  |
| `.ugt` | `8` |  |
| `.uge` | `9` |  |

### `Linkage`

```tess
Linkage = Linkage
```

Symbol linkage visibility in emitted object files.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.internal` | `0` |  |
| `.export` | `1` |  |
| `.import` | `2` |  |
| `.weak` | `3` |  |

### `MemOrder`

```tess
MemOrder = MemOrder
```

Memory ordering for atomic operations and fences.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.relaxed` | `0` |  |
| `.acquire` | `1` |  |
| `.release` | `2` |  |
| `.acq_rel` | `3` |  |
| `.seq_cst` | `4` |  |

### `Opcode`

```tess
Opcode = Opcode
```

Target-independent SSA instruction opcode.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.iconst` | `0` |  |
| `.fconst` | `1` |  |
| `.copy` | `2` |  |
| `.add` | `3` |  |
| `.sub` | `4` |  |
| `.mul` | `5` |  |
| `.sdiv` | `6` |  |
| `.udiv` | `7` |  |
| `.srem` | `8` |  |
| `.urem` | `9` |  |
| `.neg` | `10` |  |
| `.sadd_ovf` | `11` |  |
| `.uadd_ovf` | `12` |  |
| `.ssub_ovf` | `13` |  |
| `.usub_ovf` | `14` |  |
| `.smul_ovf` | `15` |  |
| `.umul_ovf` | `16` |  |
| `.and_op` | `17` |  |
| `.or_op` | `18` |  |
| `.xor_op` | `19` |  |
| `.not_op` | `20` |  |
| `.shl` | `21` |  |
| `.lshr` | `22` |  |
| `.ashr` | `23` |  |
| `.rotl` | `24` |  |
| `.rotr` | `25` |  |
| `.clz` | `26` |  |
| `.ctz` | `27` |  |
| `.popcnt` | `28` |  |
| `.fadd` | `29` |  |
| `.fsub` | `30` |  |
| `.fmul` | `31` |  |
| `.fdiv` | `32` |  |
| `.fneg` | `33` |  |
| `.fabs` | `34` |  |
| `.fsqrt` | `35` |  |
| `.fma` | `36` |  |
| `.fmin` | `37` |  |
| `.fmax` | `38` |  |
| `.ffloor` | `39` |  |
| `.fceil` | `40` |  |
| `.ftrunc` | `41` |  |
| `.fround` | `42` |  |
| `.icmp` | `43` |  |
| `.fcmp` | `44` |  |
| `.select` | `45` |  |
| `.sext` | `46` |  |
| `.zext` | `47` |  |
| `.trunc` | `48` |  |
| `.sitofp` | `49` |  |
| `.uitofp` | `50` |  |
| `.fptosi` | `51` |  |
| `.fptoui` | `52` |  |
| `.fpext` | `53` |  |
| `.fptrunc` | `54` |  |
| `.bitcast` | `55` |  |
| `.slot_addr` | `56` |  |
| `.sym_addr` | `57` |  |
| `.tls_addr` | `58` |  |
| `.load` | `59` |  |
| `.store` | `60` |  |
| `.memcpy` | `61` |  |
| `.memfill` | `62` |  |
| `.atomic_load` | `63` |  |
| `.atomic_store` | `64` |  |
| `.atomic_rmw` | `65` |  |
| `.atomic_cas` | `66` |  |
| `.fence` | `67` |  |
| `.call` | `68` |  |
| `.call_indirect` | `69` |  |
| `.jmp` | `70` |  |
| `.br_if` | `71` |  |
| `.br_table` | `72` |  |
| `.ret` | `73` |  |
| `.trap` | `74` |  |
| `.unreachable` | `75` |  |
| `.dbg_value` | `76` |  |
| `.dbg_declare` | `77` |  |
| `.frame_note` | `78` |  |
| `.frame_addr` | `79` |  |
| `.return_addr` | `80` |  |
| `.inline_asm` | `81` |  |
| `.vconst` | `82` |  |
| `.vsplat` | `83` |  |
| `.vextract` | `84` |  |
| `.vinsert` | `85` |  |
| `.vadd` | `86` |  |
| `.vsub` | `87` |  |
| `.vmul` | `88` |  |
| `.vdiv` | `89` |  |
| `.vneg` | `90` |  |
| `.vabs` | `91` |  |
| `.vsqrt` | `92` |  |
| `.vsmin` | `93` |  |
| `.vsmax` | `94` |  |
| `.vumin` | `95` |  |
| `.vumax` | `96` |  |
| `.vfmin` | `97` |  |
| `.vfmax` | `98` |  |
| `.vand` | `99` |  |
| `.vor` | `100` |  |
| `.vxor` | `101` |  |
| `.vnot` | `102` |  |
| `.vicmp` | `103` |  |
| `.vfcmp` | `104` |  |
| `.vbitselect` | `105` |  |
| `.vbitmask` | `106` |  |

### `SourceLoc`

```tess
SourceLoc = SourceLoc
```

Source location attached to SSA instructions for 1.3 DWARF/CodeView line tables.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.file_id` | `U32` |  |
| `.line` | `U32` |  |
| `.col` | `U16` |  |
| `.inlined_at` | `U16` |  |

### `SymKind`

```tess
SymKind = SymKind
```

Symbol target category.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.func` | `0` |  |
| `.data` | `1` |  |

### `VecLane`

```tess
VecLane = VecLane
```

Element lane layout for 128-bit SIMD (`v128`) SSA operations.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.i8x16` | `0` |  |
| `.i16x8` | `1` |  |
| `.i32x4` | `2` |  |
| `.i64x2` | `3` |  |
| `.f32x4` | `4` |  |
| `.f64x2` | `5` |  |

## Functions

### `atomicRmwName`

```tess
atomicRmwName : fun op: AtomicRmwOp -> str 'Constant
```

Returns the canonical text name of an `AtomicRmwOp`.

### `dataKindName`

```tess
dataKindName : fun k: DataKind -> str 'Constant
```

Returns the canonical text name of a `DataKind`.

### `decodeVecLane`

```tess
decodeVecLane : fun aux_u32: U32 -> opt VecLane
```

Decodes a `VecLane` from the low byte of an instruction's `aux_u32` field.

### `fcmpName`

```tess
fcmpName : fun c: FcmpCond -> str 'Constant
```

Returns the canonical text name of an `FcmpCond`.

### `frameNoteKindName`

```tess
frameNoteKindName : fun k: FrameNoteKind -> str 'Constant
```

Returns the canonical text name of a `FrameNoteKind`.

### `hasSideEffects`

```tess
hasSideEffects : fun op: Opcode -> Bool
```

Returns `true` if `op` has observable side effects or cannot be eliminated when unused.

### `hasSourceLoc`

```tess
hasSourceLoc : fun loc: SourceLoc -> Bool
```

Returns `true` when `loc` carries a valid source file and line.

### `icmpName`

```tess
icmpName : fun c: IcmpCond -> str 'Constant
```

Returns the canonical text name of an `IcmpCond`.

### `isDebugMetaOp`

```tess
isDebugMetaOp : fun op: Opcode -> Bool
```

Returns `true` if `op` is a non-materializing debug or frame-annotation pseudo-instruction.

### `isOverflowOp`

```tess
isOverflowOp : fun op: Opcode -> Bool
```

Returns `true` if `op` produces a secondary `.i8` overflow-flag result (`res1`).

### `isTerminator`

```tess
isTerminator : fun op: Opcode -> Bool
```

Returns `true` if `op` terminates a basic block.

### `linkageName`

```tess
linkageName : fun l: Linkage -> str 'Constant
```

Returns the canonical text name of a `Linkage`.

### `memOrderName`

```tess
memOrderName : fun mo: MemOrder -> str 'Constant
```

Returns the canonical text name of a `MemOrder`.

### `opcodeName`

```tess
opcodeName : fun op: Opcode -> str 'Constant
```

Returns the canonical mnemonic name of `op` for `.tssa` printing and parsing.

### `parseAtomicRmw`

```tess
parseAtomicRmw : fun $Rs: Region, s: str Rs -> opt AtomicRmwOp
    with [/mem/Read Rs]
```

Parses an `AtomicRmwOp` from its canonical text name.

### `parseDataKind`

```tess
parseDataKind : fun $Rs: Region, s: str Rs -> opt DataKind with [/mem/Read Rs]
```

Parses a `DataKind` from its canonical text name.

### `parseFcmp`

```tess
parseFcmp : fun $Rs: Region, s: str Rs -> opt FcmpCond with [/mem/Read Rs]
```

Parses an `FcmpCond` from its canonical text name.

### `parseFrameNoteKind`

```tess
parseFrameNoteKind : fun $Rs: Region, s: str Rs -> opt FrameNoteKind
    with [/mem/Read Rs]
```

Parses a `FrameNoteKind` from its canonical text name.

### `parseIcmp`

```tess
parseIcmp : fun $Rs: Region, s: str Rs -> opt IcmpCond with [/mem/Read Rs]
```

Parses an `IcmpCond` from its canonical text name.

### `parseLinkage`

```tess
parseLinkage : fun $Rs: Region, s: str Rs -> opt Linkage with [/mem/Read Rs]
```

Parses a `Linkage` from its canonical text name.

### `parseMemOrder`

```tess
parseMemOrder : fun $Rs: Region, s: str Rs -> opt MemOrder with [/mem/Read Rs]
```

Parses a `MemOrder` from its canonical text name.

### `parseOpcode`

```tess
parseOpcode : fun $Rs: Region, s: str Rs -> opt Opcode with [/mem/Read Rs]
```

Parses an `Opcode` from its canonical `.tssa` mnemonic.

### `parseVecLane`

```tess
parseVecLane : fun $Rs: Region, s: str Rs -> opt VecLane with [/mem/Read Rs]
```

Parses a `VecLane` from its canonical `.tssa` text name.

### `vecLaneCount`

```tess
vecLaneCount : fun lane: VecLane -> U32
```

Returns the number of lanes in `lane`.

### `vecLaneIsFloat`

```tess
vecLaneIsFloat : fun lane: VecLane -> Bool
```

Returns `true` when `lane` has IEEE-754 floating-point elements.

### `vecLaneName`

```tess
vecLaneName : fun lane: VecLane -> str 'Constant
```

Returns the canonical text name of `lane`.


# Module `/granite/ir/builder`

Ergonomic SSA IR instruction builder for constructing `Function R` basic blocks.

| Item | Kind | Summary |
| --- | --- | --- |
| [`FuncBuilder`](#funcbuilder) | Type | Stateful cursor-based builder inserting instructions into a `Function R`. |
| [`OvfPair`](#ovfpair) | Type | Pair of SSA values returned by overflow-checking arithmetic instructions. |

## Types

### `FuncBuilder`

```tess
FuncBuilder : fun R: Region -> Type
```

Stateful cursor-based builder inserting instructions into a `Function R`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.fn_ptr` | `ptr R (Function R)` |  |
| `.cur_block` | `ValueId` |  |
| `.cur_loc` | `SourceLoc` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun fp: ptr R (Function R) -> FuncBuilder R` |  |
| `setLoc` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), loc: SourceLoc -> () with [/mem/Write R2, /mem/Read R2]` |  |
| `clearLoc` | `fun $R2: Region, self: ptr R2 (FuncBuilder R) -> () with [/mem/Write R2, /mem/Read R2]` |  |
| `createBlock` | `fun $R2: Region, self: ptr R2 (FuncBuilder R) -> makeId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `switchTo` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), bid: ValueId -> () with [/mem/Write R2, /mem/Read R2]` |  |
| `addBlockParam` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), bid: ValueId, ty: Type -> makeId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `addAbiParam` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), ap: AbiParam -> () with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `setAbiRet` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), ap: AbiParam -> () with [/mem/Read R, /mem/Write R, /mem/Read R2]` |  |
| `addStackSlot` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), size: U32, align: U32, name: ValueId -> makeId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `addNoEscapeStackSlot` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), size: U32, align: U32, name: ValueId -> makeId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `addDebugVar` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), dv: DebugVar -> makeId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `setDisplayName` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), name: ValueId -> () with [/mem/Read R, /mem/Write R, /mem/Read R2]` |  |
| `setDeclLoc` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), loc: SourceLoc -> () with [/mem/Read R, /mem/Write R, /mem/Read R2]` |  |
| `addRegionCap` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), cap: FuncRegionCap -> () with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `emit` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), proto: Inst -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `iconst` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), ty: Type, val_bits: U64 -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `fconst32` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), v: F32 -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `fconst64` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), v: F64 -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `unary` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), opc: Opcode, ty: Type, a: ValueId -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `binary` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), opc: Opcode, ty: Type, a: ValueId, b: ValueId -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `binaryOvf` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), opc: Opcode, ty: Type, a: ValueId, b: ValueId -> OvfPair with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `ternary` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), opc: Opcode, ty: Type, a: ValueId, b: ValueId, c: ValueId -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `icmp` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), cond: IcmpCond, a: ValueId, b: ValueId -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `fcmp` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), cond: FcmpCond, a: ValueId, b: ValueId -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `select` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), ty: Type, cond: ValueId, t_val: ValueId, f_val: ValueId -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `vconst` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), lo: U64, hi: U64 -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `vsplat` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), lane: VecLane, scalar: ValueId -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `vextract` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), lane: VecLane, v: ValueId, lane_idx: U32 -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `vinsert` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), lane: VecLane, v: ValueId, scalar: ValueId, lane_idx: U32 -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `vunary` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), opc: Opcode, lane: VecLane, a: ValueId -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `vbinary` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), opc: Opcode, lane: VecLane, a: ValueId, b: ValueId -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `vbitwise` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), opc: Opcode, a: ValueId, b: ValueId -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `vnot` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), a: ValueId -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `vicmp` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), lane: VecLane, cond: IcmpCond, a: ValueId, b: ValueId -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `vfcmp` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), lane: VecLane, cond: FcmpCond, a: ValueId, b: ValueId -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `vbitselect` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), mask: ValueId, t_val: ValueId, f_val: ValueId -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `vbitmask` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), lane: VecLane, a: ValueId -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `slotAddr` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), slot: ValueId, byte_off: U64 -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `symAddr` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), sym: ValueId -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `tlsAddr` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), sym: ValueId -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `load` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), ty: Type, addr: ValueId, byte_off: I64, align: U32 -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `store` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), addr: ValueId, val_v: ValueId, byte_off: I64, align: U32 -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `memcpy` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), dst: ValueId, src: ValueId, len_v: ValueId, align: U32 -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `memfill` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), dst: ValueId, byte_v: ValueId, len_v: ValueId, align: U32 -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `atomicLoad` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), ty: Type, addr: ValueId, order: MemOrder -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `atomicStore` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), addr: ValueId, val_v: ValueId, order: MemOrder -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `atomicRmw` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), ty: Type, rmw: AtomicRmwOp, addr: ValueId, val_v: ValueId, order: MemOrder -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `atomicCas` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), ty: Type, addr: ValueId, expected: ValueId, desired: ValueId, order: MemOrder -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `fence` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), order: MemOrder -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `call` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), ret_ty: Type, callee: ValueId, $Ra: Region, args: ptr Ra slice ValueId -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R, /mem/Read Ra]` |  |
| `callWithSig` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), ret_ty: Type, callee: ValueId, $Ra: Region, args: ptr Ra slice ValueId, sig_id: U32, ret_ptr_opt: opt ValueId -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R, /mem/Read Ra]` |  |
| `callIndirect` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), ret_ty: Type, callee_ptr: ValueId, $Ra: Region, args: ptr Ra slice ValueId, cc: CallConv -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R, /mem/Read Ra]` |  |
| `callIndirectWithSig` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), ret_ty: Type, callee_ptr: ValueId, $Ra: Region, args: ptr Ra slice ValueId, cc: CallConv, sig_id: U32, ret_ptr_opt: opt ValueId -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R, /mem/Read Ra]` |  |
| `jmp` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), target: ValueId, $Ra: Region, args: ptr Ra slice ValueId -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read Ra, /mem/Read R2, Alloc R]` |  |
| `brIf` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), cond: ValueId, then_blk: ValueId, $Rt: Region, then_args: ptr Rt slice ValueId, else_blk: ValueId, $Re: Region, else_args: ptr Re slice ValueId -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R, /mem/Read Re, /mem/Read Rt]` |  |
| `brTable` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), index: ValueId, jtid: ValueId -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `ret` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), val_opt: opt ValueId -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `trapInst` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), code: U32 -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `unreachableInst` | `fun $R2: Region, self: ptr R2 (FuncBuilder R) -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `frameAddr` | `fun $R2: Region, self: ptr R2 (FuncBuilder R) -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `returnAddr` | `fun $R2: Region, self: ptr R2 (FuncBuilder R) -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `inlineAsm` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), ret_ty: Type, asm_idx: U32, $Ra: Region, in_args: ptr Ra slice ValueId -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R, /mem/Read Ra]` |  |
| `dbgValue` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), var_id: ValueId, val_v: ValueId -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `dbgDeclare` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), var_id: ValueId, slot: ValueId, byte_off: U32 -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R]` |  |
| `frameNote` | `fun $R2: Region, self: ptr R2 (FuncBuilder R), kind: FrameNoteKind, tag: U64, $Ra: Region, live_vals: ptr Ra slice ValueId -> ValueId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read R2, Alloc R, /mem/Read Ra]` |  |

### `OvfPair`

```tess
OvfPair = OvfPair
```

Pair of SSA values returned by overflow-checking arithmetic instructions.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.val` | `ValueId` |  |
| `.overflow` | `ValueId` |  |


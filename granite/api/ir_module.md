# Module `/granite/ir/module`

Target-independent SSA IR module, function, basic block, instruction, data, and debug/frame containers.

| Item | Kind | Summary |
| --- | --- | --- |
| [`AsmOpKind`](#asmopkind) | Type | Operand binding kind inside an `InlineAsmDesc`. |
| [`AsmOperand`](#asmoperand) | Type | Single operand binding for an `.inline_asm` instruction. |
| [`AsmSymRef`](#asmsymref) | Type | Named symbol binding for `{sym}` placeholders inside an `.inline_asm` template. |
| [`Block`](#block) | Type | Basic block owning SSA block parameters and an intrusive doubly-linked instruction list. |
| [`CallSig`](#callsig) | Type | Call-site ABI signature descriptor for aggregate `.by_val` parameters, returns, and variadic calls. |
| [`DataObject`](#dataobject) | Type | Static data object emitted to `.rodata`, `.data`, `.bss`, `.tdata`, `.tbss`, or a custom section. |
| [`DataReloc`](#datareloc) | Type | Static data relocation record inside a `DataObject`. |
| [`DebugEffTag`](#debugefftag) | Type | Effect tag descriptor stored in `Module.debug_eff_tags`. |
| [`DebugEvOp`](#debugevop) | Type | Evidence-slot effect operation descriptor stored in `Module.debug_ev_ops`. |
| [`DebugType`](#debugtype) | Type | Source-level debug type descriptor stored in `Module.debug_types`. |
| [`DebugTypeField`](#debugtypefield) | Type | Field entry belonging to a `DebugType` struct descriptor. |
| [`DebugTypeKind`](#debugtypekind) | Type | Kind of source-level debug type descriptor emitted into DWARF, CodeView, and `.tess_dbg`. |
| [`DebugTypeVariant`](#debugtypevariant) | Type | Variant entry belonging to a `DebugType` enum or tagged union descriptor. |
| [`DebugVar`](#debugvar) | Type | Source-level debug variable metadata for DWARF, CodeView, and `.tess_dbg`. |
| [`FuncRegionCap`](#funcregioncap) | Type | Capability region entry recorded on a function for debugger inspection. |
| [`Function`](#function) | Type | Defined SSA function body living in region `R`. |
| [`InlineAsmDesc`](#inlineasmdesc) | Type | Descriptor stored in `Function.inline_asms` for an `.inline_asm` instruction. |
| [`Inst`](#inst) | Type | Flat SSA instruction node stored in `Function.insts` with intrusive per-block links. |
| [`JumpTable`](#jumptable) | Type | Switch jump table referencing a contiguous slice of `BlockId`s in `Function.jt_targets`. |
| [`Module`](#module) | Type | Top-level SSA compilation unit owning symbols, functions, data, aggregate layouts, and source files. |
| [`StackSlot`](#stackslot) | Type | Function-local stack allocation slot. |
| [`Symbol`](#symbol) | Type | Module-level symbol table entry. |
| [`V128Const`](#v128const) | Type | 128-bit vector constant payload stored in `Function.v128_consts`. |
| [`ValueDef`](#valuedef) | Type | SSA value metadata entry stored in `Function.values`. |
| [`ValueDefKind`](#valuedefkind) | Type | Origin of an SSA value definition. |

## Types

### `AsmOpKind`

```tess
AsmOpKind = AsmOpKind
```

Operand binding kind inside an `InlineAsmDesc`.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.in_gpr` | `0` |  |
| `.in_fpr` | `1` |  |
| `.out_gpr` | `2` |  |
| `.out_fpr` | `3` |  |
| `.in_fixed_gpr` | `4` |  |
| `.out_fixed_gpr` | `5` |  |
| `.in_fixed_fpr` | `6` |  |
| `.out_fixed_fpr` | `7` |  |

### `AsmOperand`

```tess
AsmOperand = AsmOperand
```

Single operand binding for an `.inline_asm` instruction.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.name_start` | `U32` |  |
| `.name_len` | `U32` |  |
| `.kind` | `AsmOpKind` |  |
| `.fixed_reg` | `U8` |  |
| `.arg_index` | `U16` |  |
| `.ty` | `Type` |  |

### `AsmSymRef`

```tess
AsmSymRef = AsmSymRef
```

Named symbol binding for `{sym}` placeholders inside an `.inline_asm` template.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.name_start` | `U32` |  |
| `.name_len` | `U32` |  |
| `.sym` | `StrId` |  |

### `Block`

```tess
Block : fun R: Region -> Type
```

Basic block owning SSA block parameters and an intrusive doubly-linked instruction list.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.params` | `ArrayList R StrId` |  |
| `.first` | `StrId` |  |
| `.last` | `StrId` |  |
| `.dead` | `Bool` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `Block R` |  |
| `deinit` | `fun $R2: Region, self: ptr R2 (Block R) -> () with [/mem/Write R2, /mem/Read R2, Alloc R]` |  |

### `CallSig`

```tess
CallSig = CallSig
```

Call-site ABI signature descriptor for aggregate `.by_val` parameters, returns, and variadic calls.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.params_start` | `U32` |  |
| `.params_len` | `U32` |  |
| `.ret` | `AbiParam` |  |
| `.fixed_params` | `U32` | Number of fixed (non-variadic) parameters (`0xFFFFFFFF` = non-variadic). |

### `DataObject`

```tess
DataObject = DataObject
```

Static data object emitted to `.rodata`, `.data`, `.bss`, `.tdata`, `.tbss`, or a custom section.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.sym` | `StrId` |  |
| `.kind` | `DataKind` |  |
| `.section_name` | `StrId` |  |
| `.align` | `U32` |  |
| `.bytes_start` | `U32` |  |
| `.bytes_len` | `U32` |  |
| `.zero_len` | `U64` |  |
| `.relocs_start` | `U32` |  |
| `.relocs_len` | `U32` |  |

### `DataReloc`

```tess
DataReloc = DataReloc
```

Static data relocation record inside a `DataObject`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.offset` | `U32` |  |
| `.target` | `StrId` |  |
| `.addend` | `I64` |  |
| `.kind` | `DataRelocKind` |  |

### `DebugEffTag`

```tess
DebugEffTag = DebugEffTag
```

Effect tag descriptor stored in `Module.debug_eff_tags`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.tag_id` | `U32` |  |
| `.name` | `StrId` |  |
| `.payload_type_id` | `U32` |  |
| `.is_resumptive` | `Bool` |  |

### `DebugEvOp`

```tess
DebugEvOp = DebugEvOp
```

Evidence-slot effect operation descriptor stored in `Module.debug_ev_ops`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.ev_slot` | `U32` |  |
| `.effect_name` | `StrId` |  |
| `.op_name` | `StrId` |  |
| `.style` | `U8` |  |

### `DebugType`

```tess
DebugType = DebugType
```

Source-level debug type descriptor stored in `Module.debug_types`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.kind` | `DebugTypeKind` |  |
| `.name` | `StrId` |  |
| `.byte_size` | `U32` |  |
| `.align` | `U32` |  |
| `.elem_type_id` | `U32` |  |
| `.array_len` | `U32` |  |
| `.members_start` | `U32` |  |
| `.members_len` | `U32` |  |
| `.tag_byte_offset` | `U32` |  |
| `.tag_byte_size` | `U8` |  |
| `.niche_null_val` | `U64` |  |
| `.has_niche` | `Bool` |  |

### `DebugTypeField`

```tess
DebugTypeField = DebugTypeField
```

Field entry belonging to a `DebugType` struct descriptor.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.name` | `StrId` |  |
| `.type_id` | `U32` |  |
| `.byte_offset` | `U32` |  |

### `DebugTypeKind`

```tess
DebugTypeKind = DebugTypeKind
```

Kind of source-level debug type descriptor emitted into DWARF, CodeView, and `.tess_dbg`.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.void_ty` | `0` |  |
| `.bool_ty` | `1` |  |
| `.signed_int` | `2` |  |
| `.unsigned_int` | `3` |  |
| `.float_ty` | `4` |  |
| `.ptr_ty` | `5` |  |
| `.slice_ty` | `6` |  |
| `.struct_ty` | `7` |  |
| `.enum_ty` | `8` |  |
| `.union_ty` | `9` |  |
| `.opt_ty` | `10` |  |
| `.array_ty` | `11` |  |

### `DebugTypeVariant`

```tess
DebugTypeVariant = DebugTypeVariant
```

Variant entry belonging to a `DebugType` enum or tagged union descriptor.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.name` | `StrId` |  |
| `.tag_val` | `I64` |  |
| `.payload_type_id` | `U32` |  |
| `.payload_offset` | `U32` |  |

### `DebugVar`

```tess
DebugVar = DebugVar
```

Source-level debug variable metadata for DWARF, CodeView, and `.tess_dbg`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.name` | `StrId` |  |
| `.ty` | `Type` |  |
| `.type_id` | `U32` |  |
| `.decl_loc` | `SourceLoc` |  |
| `.is_param` | `Bool` |  |
| `.param_index` | `U16` |  |

### `FuncRegionCap`

```tess
FuncRegionCap = FuncRegionCap
```

Capability region entry recorded on a function for debugger inspection.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.name` | `StrId` |  |
| `.access_mask` | `U8` |  |

### `Function`

```tess
Function : fun R: Region -> Type
```

Defined SSA function body living in region `R`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.sym` | `StrId` |  |
| `.call_conv` | `CallConv` |  |
| `.abi_params` | `ArrayList R AbiParam` |  |
| `.abi_ret` | `AbiParam` |  |
| `.is_varargs` | `Bool` |  |
| `.is_naked` | `Bool` |  |
| `.cfi_undef_ra` | `Bool` |  |
| `.blocks` | `ArrayList R (Block R)` |  |
| `.insts` | `ArrayList R Inst` |  |
| `.values` | `ArrayList R ValueDef` |  |
| `.arg_pool` | `ArrayList R StrId` |  |
| `.slots` | `ArrayList R StackSlot` |  |
| `.jump_tables` | `ArrayList R JumpTable` |  |
| `.jt_targets` | `ArrayList R StrId` |  |
| `.inline_asms` | `ArrayList R InlineAsmDesc` |  |
| `.asm_ops` | `ArrayList R AsmOperand` |  |
| `.asm_syms` | `ArrayList R AsmSymRef` |  |
| `.asm_template_bytes` | `ArrayList R U8` |  |
| `.v128_consts` | `ArrayList R V128Const` |  |
| `.debug_vars` | `ArrayList R DebugVar` |  |
| `.display_name` | `StrId` |  |
| `.decl_loc` | `SourceLoc` |  |
| `.region_caps` | `ArrayList R FuncRegionCap` |  |
| `.entry` | `StrId` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun sym: StrId, cc: CallConv -> Function R` |  |
| `deinit` | `fun $R2: Region, self: ptr R2 (Function R) -> () with [/mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, Alloc R]` |  |
| `blockCount` | `fun $R2: Region, self: ptr R2 (Function R) -> USize with [/mem/Read R2]` |  |
| `instCount` | `fun $R2: Region, self: ptr R2 (Function R) -> USize with [/mem/Read R2]` |  |
| `valueCount` | `fun $R2: Region, self: ptr R2 (Function R) -> USize with [/mem/Read R2]` |  |
| `valueType` | `fun $R2: Region, self: ptr R2 (Function R), v: StrId -> Type with [/mem/Read R, /mem/Read R2]` |  |
| `getInst` | `fun $R2: Region, self: ptr R2 (Function R), id: StrId -> Inst with [/mem/Read R, /mem/Read R2]` |  |
| `getInstPtr` | `fun $R2: Region, self: ptr R2 (Function R), id: StrId -> ptr R Inst with [/mem/Read R2]` |  |
| `getBlockPtr` | `fun $R2: Region, self: ptr R2 (Function R), bid: StrId -> ptr R (Block R) with [/mem/Read R2]` |  |
| `blockParams` | `fun $R2: Region, self: ptr R2 (Function R), bid: StrId -> ptr R slice StrId with [/mem/Read R, /mem/Read R2]` |  |
| `instArgs` | `fun $R2: Region, self: ptr R2 (Function R), ix: Inst -> ptr R slice StrId with [/mem/Read R2]` |  |
| `jtTargets` | `fun $R2: Region, self: ptr R2 (Function R), jtid: StrId -> ptr R slice StrId with [/mem/Read R, /mem/Read R2]` |  |
| `addInlineAsm` | `fun $R2: Region, self: ptr R2 (Function R), $Rt: Region, template: str Rt, $Rop: Region, ops: ptr Rop slice AsmOperand, $Rsy: Region, syms: ptr Rsy slice AsmSymRef, clobber_gpr_mask: U64, clobber_fpr_mask: U64, clobbers_mem: Bool, is_volatile: Bool -> U32 with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, /mem/Read Rt, Alloc R, /mem/Read Rop, /mem/Read Rsy]` |  |
| `pushAsmName` | `fun $R2: Region, self: ptr R2 (Function R), $Rn: Region, name: str Rn -> struct { .start: U32, .len: U32 } with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, /mem/Read Rn, Alloc R]` |  |
| `asmBytes` | `fun $R2: Region, self: ptr R2 (Function R), start: U32, len: U32 -> str R with [/mem/Read R2]` |  |
| `asmOperands` | `fun $R2: Region, self: ptr R2 (Function R), asm_idx: U32 -> ptr R slice AsmOperand with [/mem/Read R, /mem/Read R2]` |  |
| `asmSyms` | `fun $R2: Region, self: ptr R2 (Function R), asm_idx: U32 -> ptr R slice AsmSymRef with [/mem/Read R, /mem/Read R2]` |  |
| `createBlock` | `fun $R2: Region, self: ptr R2 (Function R) -> StrId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, Alloc R]` |  |
| `addBlockParam` | `fun $R2: Region, self: ptr R2 (Function R), bid: StrId, ty: Type -> StrId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, Alloc R]` |  |
| `addStackSlot` | `fun $R2: Region, self: ptr R2 (Function R), size: U32, align: U32, name: StrId -> StrId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, Alloc R]` |  |
| `addNoEscapeStackSlot` | `fun $R2: Region, self: ptr R2 (Function R), size: U32, align: U32, name: StrId -> StrId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, Alloc R]` |  |
| `addV128Const` | `fun $R2: Region, self: ptr R2 (Function R), lo: U64, hi: U64 -> U32 with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, Alloc R]` |  |
| `addDebugVar` | `fun $R2: Region, self: ptr R2 (Function R), dv: DebugVar -> StrId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, Alloc R]` |  |
| `addJumpTable` | `fun $R2: Region, self: ptr R2 (Function R), default_blk: StrId, $Rt: Region, targets: ptr Rt slice StrId -> StrId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read Rt, /mem/Write R2, /mem/Read R2, Alloc R]` |  |
| `pushArgs` | `fun $R2: Region, self: ptr R2 (Function R), $Rx: Region, xs: ptr Rx slice StrId -> U32 with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, /mem/Read Rx, Alloc R]` |  |
| `allocInst` | `fun $R2: Region, self: ptr R2 (Function R), proto: Inst -> StrId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, Alloc R]` | Allocates a new `Inst` (and its result `ValueId`s if non-void) without linking it into a block. |
| `appendInst` | `fun $R2: Region, self: ptr R2 (Function R), bid: StrId, iid: StrId -> () with [/mem/Read R, /mem/Write R, /mem/Read R2]` | Appends an unlinked instruction to the end of block `bid`. |
| `insertInstBefore` | `fun $R2: Region, self: ptr R2 (Function R), before_id: StrId, iid: StrId -> () with [/mem/Read R, /mem/Write R, /mem/Read R2]` | Inserts unlinked instruction `iid` immediately before `before_id`. |
| `insertInstAfter` | `fun $R2: Region, self: ptr R2 (Function R), after_id: StrId, iid: StrId -> () with [/mem/Read R, /mem/Write R, /mem/Read R2]` | Inserts unlinked instruction `iid` immediately after `after_id`. |
| `removeInst` | `fun $R2: Region, self: ptr R2 (Function R), iid: StrId -> () with [/mem/Read R, /mem/Write R, /mem/Read R2]` | Unlinks `iid` from its basic block and marks it removed. |
| `replaceAllUses` | `fun $R2: Region, self: ptr R2 (Function R), old_v: StrId, new_v: StrId -> () with [/mem/Read R, /mem/Write R, /mem/Read R2]` | Replaces every operand use of `old_v` with `new_v` across all live instructions. |
| `applyValueRemap` | `fun $R2: Region, self: ptr R2 (Function R), $Rm: Region, remap: ptr Rm slice StrId -> () with [/mem/Read R, /mem/Write R, /mem/Read R2, /mem/Read Rm, /mem/Write Rm]` | Applies a batch value remapping table across all live blocks in one linear O(n_insts) pass. |

### `InlineAsmDesc`

```tess
InlineAsmDesc = InlineAsmDesc
```

Descriptor stored in `Function.inline_asms` for an `.inline_asm` instruction.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.template_start` | `U32` |  |
| `.template_len` | `U32` |  |
| `.ops_start` | `U32` |  |
| `.ops_len` | `U32` |  |
| `.syms_start` | `U32` |  |
| `.syms_len` | `U32` |  |
| `.clobber_gpr_mask` | `U64` |  |
| `.clobber_fpr_mask` | `U64` |  |
| `.clobbers_mem` | `Bool` |  |
| `.is_volatile` | `Bool` |  |

### `Inst`

```tess
Inst = Inst
```

Flat SSA instruction node stored in `Function.insts` with intrusive per-block links.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.op` | `Opcode` |  |
| `.ty` | `Type` |  |
| `.res0` | `StrId` |  |
| `.res1` | `StrId` |  |
| `.a` | `StrId` |  |
| `.b` | `StrId` |  |
| `.c` | `StrId` |  |
| `.args_start` | `U32` |  |
| `.args_len` | `U32` |  |
| `.aux_u64` | `U64` |  |
| `.aux_u32` | `U32` |  |
| `.target0` | `StrId` |  |
| `.target1` | `StrId` |  |
| `.loc` | `SourceLoc` |  |
| `.block` | `StrId` |  |
| `.prev` | `StrId` |  |
| `.next` | `StrId` |  |
| `.removed` | `Bool` |  |

### `JumpTable`

```tess
JumpTable = JumpTable
```

Switch jump table referencing a contiguous slice of `BlockId`s in `Function.jt_targets`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.default_block` | `StrId` |  |
| `.targets_start` | `U32` |  |
| `.targets_len` | `U32` |  |

### `Module`

```tess
Module : fun R: Region -> Type
```

Top-level SSA compilation unit owning symbols, functions, data, aggregate layouts, and source files.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.target` | `Target` |  |
| `.strings` | `StringInterner R` |  |
| `.symbols` | `ArrayList R Symbol` |  |
| `.sym_by_name` | `HashMapCustom R U32 StrId ((Hash U32).hash) ((Hash U32).eql)` |  |
| `.funcs` | `ArrayList R (Function R)` |  |
| `.data` | `ArrayList R DataObject` |  |
| `.data_bytes` | `ArrayList R U8` |  |
| `.data_relocs` | `ArrayList R DataReloc` |  |
| `.aggs` | `ArrayList R AggLayout` |  |
| `.agg_fields` | `ArrayList R AggField` |  |
| `.call_sigs` | `ArrayList R CallSig` |  |
| `.call_sig_params` | `ArrayList R AbiParam` |  |
| `.source_files` | `ArrayList R StrId` |  |
| `.comp_dir` | `StrId` |  |
| `.debug_types` | `ArrayList R DebugType` |  |
| `.debug_type_fields` | `ArrayList R DebugTypeField` |  |
| `.debug_type_variants` | `ArrayList R DebugTypeVariant` |  |
| `.debug_ev_ops` | `ArrayList R DebugEvOp` |  |
| `.debug_eff_tags` | `ArrayList R DebugEffTag` |  |
| `.emit_trace_table` | `Bool` |  |
| `.emit_tess_dbg` | `Bool` |  |
| `.sym_prefix` | `StrId` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun target: Target -> Module R` |  |
| `deinit` | `fun $R2: Region, self: ptr R2 (Module R) -> () with [/mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, Alloc R]` |  |
| `intern` | `fun $R2: Region, self: ptr R2 (Module R), $Rs: Region, s: str Rs -> makeId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, /mem/Read Rs, Alloc R]` |  |
| `getStr` | `fun $R2: Region, self: ptr R2 (Module R), id: StrId -> str R with [/mem/Read R, /mem/Read R2]` |  |
| `symName` | `fun $R2: Region, self: ptr R2 (Module R), sym: StrId -> str R with [/mem/Read R, /mem/Read R2]` |  |
| `lookupSymbol` | `fun $R2: Region, self: ptr R2 (Module R), $Rs: Region, name: str Rs -> opt StrId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, /mem/Read Rs, Alloc R]` |  |
| `declareSymbol` | `fun $R2: Region, self: ptr R2 (Module R), $Rs: Region, name: str Rs, kind: SymKind, linkage: Linkage, is_tls: Bool -> StrId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, /mem/Read Rs, Alloc R]` |  |
| `addFunc` | `fun $R2: Region, self: ptr R2 (Module R), $Rs: Region, name: str Rs, linkage: Linkage, cc: CallConv -> StrId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, /mem/Read Rs, Alloc R]` |  |
| `getFuncPtr` | `fun $R2: Region, self: ptr R2 (Module R), fid: StrId -> ptr R (Function R) with [/mem/Read R, /mem/Read R2]` |  |
| `addSourceFile` | `fun $R2: Region, self: ptr R2 (Module R), $Rp: Region, path: str Rp -> StrId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, /mem/Read Rp, Alloc R]` |  |
| `setCompDir` | `fun $R2: Region, self: ptr R2 (Module R), $Rd: Region, dir: str Rd -> () with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, /mem/Read Rd, Alloc R]` |  |
| `setSymPrefix` | `fun $R2: Region, self: ptr R2 (Module R), $Rp: Region, prefix: str Rp -> () with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, /mem/Read Rp, Alloc R]` |  |
| `addDebugType` | `fun $R2: Region, self: ptr R2 (Module R), dt: DebugType -> U32 with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, Alloc R]` |  |
| `addDebugStructType` | `fun $R2: Region, self: ptr R2 (Module R), name: StrId, byte_size: U32, align: U32, $Rf: Region, fields: ptr Rf slice DebugTypeField -> U32 with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, Alloc R, /mem/Read Rf]` |  |
| `addDebugEnumOrUnionType` | `fun $R2: Region, self: ptr R2 (Module R), kind: DebugTypeKind, name: StrId, byte_size: U32, align: U32, tag_byte_offset: U32, tag_byte_size: U8, $Rv: Region, variants: ptr Rv slice DebugTypeVariant -> U32 with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, Alloc R, /mem/Read Rv]` |  |
| `addDebugEvOp` | `fun $R2: Region, self: ptr R2 (Module R), ev: DebugEvOp -> () with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, Alloc R]` |  |
| `addDebugEffTag` | `fun $R2: Region, self: ptr R2 (Module R), et: DebugEffTag -> () with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, Alloc R]` |  |
| `addAggLayout` | `fun $R2: Region, self: ptr R2 (Module R), size: U32, align: U32, $Rf: Region, fields: ptr Rf slice AggField -> StrId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, Alloc R, /mem/Read Rf]` |  |
| `aggFields` | `fun $R2: Region, self: ptr R2 (Module R), aid: StrId -> ptr R slice AggField with [/mem/Read R, /mem/Read R2]` |  |
| `addCallSig` | `fun $R2: Region, self: ptr R2 (Module R), $Rp: Region, params: ptr Rp slice AbiParam, ret: AbiParam -> U32 with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, /mem/Read Rp, Alloc R]` |  |
| `addVariadicCallSig` | `fun $R2: Region, self: ptr R2 (Module R), $Rp: Region, params: ptr Rp slice AbiParam, ret: AbiParam, fixed_params: U32 -> U32 with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, /mem/Read Rp, Alloc R]` |  |
| `callSigParams` | `fun $R2: Region, self: ptr R2 (Module R), sig_id: U32 -> ptr R slice AbiParam with [/mem/Read R, /mem/Read R2]` |  |
| `addDataBytes` | `fun $R2: Region, self: ptr R2 (Module R), $Rn: Region, name: str Rn, linkage: Linkage, kind: DataKind, align: U32, $Rb: Region, bytes: str Rb, $Rr: Region, relocs: ptr Rr slice DataReloc -> StrId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, /mem/Read Rn, Alloc R, /mem/Read Rb, /mem/Read Rr]` |  |
| `addDataZero` | `fun $R2: Region, self: ptr R2 (Module R), $Rn: Region, name: str Rn, linkage: Linkage, is_tls: Bool, align: U32, zero_len: U64 -> StrId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, /mem/Read Rn, Alloc R]` |  |
| `addCustomSection` | `fun $R2: Region, self: ptr R2 (Module R), $Rn: Region, name: str Rn, $Rs: Region, section_name: str Rs, linkage: Linkage, align: U32, $Rb: Region, bytes: str Rb, $Rr: Region, relocs: ptr Rr slice DataReloc -> StrId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, /mem/Read Rn, Alloc R, /mem/Read Rs, /mem/Read Rb, /mem/Read Rr]` |  |
| `addInitArrayEntry` | `fun $R2: Region, self: ptr R2 (Module R), $Rn: Region, name: str Rn, fn_sym: StrId -> StrId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, /mem/Read Rn, Alloc R]` | Registers a startup constructor entry (`init_array` / `__mod_init_func` / `.CRT$XCU`) pointing to `fn_sym`. |
| `dataBytes` | `fun $R2: Region, self: ptr R2 (Module R), did: StrId -> str R with [/mem/Read R, /mem/Read R2]` |  |
| `dataRelocs` | `fun $R2: Region, self: ptr R2 (Module R), did: StrId -> ptr R slice DataReloc with [/mem/Read R, /mem/Read R2]` |  |
| `importFuncFromShard` | `fun $R2: Region, self: ptr R2 (Module R), $Rsh: Region, shard: ptr Rsh (Module R), shard_fid: StrId -> StrId with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, /mem/Read Rsh, Alloc R, /mem/Write Rsh]` | Moves function `shard_fid` out of `shard` into `self`, remapping `StrId`, `SymId`, and `CallSigId` references in deterministic order so parallel shard merging matches sequential emission. |

### `StackSlot`

```tess
StackSlot = StackSlot
```

Function-local stack allocation slot.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.size` | `U32` |  |
| `.align` | `U32` |  |
| `.name` | `StrId` |  |
| `.no_escape` | `Bool` |  |

### `Symbol`

```tess
Symbol = Symbol
```

Module-level symbol table entry.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.name` | `StrId` |  |
| `.linkage` | `Linkage` |  |
| `.kind` | `SymKind` |  |
| `.def_id` | `U32` |  |
| `.is_tls` | `Bool` |  |

### `V128Const`

```tess
V128Const = V128Const
```

128-bit vector constant payload stored in `Function.v128_consts`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.lo` | `U64` |  |
| `.hi` | `U64` |  |

### `ValueDef`

```tess
ValueDef = ValueDef
```

SSA value metadata entry stored in `Function.values`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.ty` | `Type` |  |
| `.kind` | `ValueDefKind` |  |
| `.owner` | `U32` |  |
| `.index` | `U16` |  |

### `ValueDefKind`

```tess
ValueDefKind = ValueDefKind
```

Origin of an SSA value definition.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.block_param` | `0` |  |
| `.inst_result` | `1` |  |


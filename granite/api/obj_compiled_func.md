# Module `/granite/obj/compiled_func`

Target-neutral staged per-function native compilation state (`PreparedObj`, `CompiledFunc`).

Enables pure, freestanding per-function compilation with zero mutation of shared `ObjFile`
sections, followed by deterministic `0..nf-1` merging into the final relocatable object file.

| Item | Kind | Summary |
| --- | --- | --- |
| [`CompiledFunc`](#compiledfunc) | Type | Self-contained machine code, relocations, jump tables, and unwind metadata for one SSA function. |
| [`FrameNoteRecord`](#framenoterecord) | Type | Resolved frame annotation record (`cont_entry`, `cont_suspend`, `effect_handler`, `ev_slot_bind`). |
| [`LocalJtTextReloc`](#localjttextreloc) | Type | Records a `.text` relocation whose `.sym_idx` targets a function-local jump table. |
| [`LocalJumpTable`](#localjumptable) | Type | Jump table emitted locally during per-function codegen and placed into `.rodata` on merge. |
| [`PcLoc`](#pcloc) | Type | Run-length deduplicated machine-code PC offset to source location mapping within one function. |
| [`PreparedObj`](#preparedobj) | Type | Shared object file state prepared once before per-function compilation. |
| [`VarLocRange`](#varlocrange) | Type | Resolved variable location interval relative to the enclosing function start. |

## Types

### `CompiledFunc`

```tess
CompiledFunc : fun R: Region -> Type
```

Self-contained machine code, relocations, jump tables, and unwind metadata for one SSA function.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.verify_res` | `VerifyResult` | Verification result for this function (`.ok` on success). |
| `.func_idx` | `U32` | SSA `FuncId` index in `Module.funcs`. |
| `.func_sym_idx` | `U32` | Object symbol index of the compiled function. |
| `.merged_sec_idx` | `U32` | Target section index populated during `mergeCompiledFunc`. |
| `.merged_sec_off` | `U64` | Byte offset inside `merged_sec_idx` populated during `mergeCompiledFunc`. |
| `.code_size` | `U32` | Cached machine-code byte length preserved after `releaseCodeBuffers`. |
| `.prolog_end` | `U32` | Byte length of the function prologue (after FP setup and frame allocation). |
| `.frame_size` | `U32` | Frame allocation size in bytes. |
| `.spill_base` | `U32` | Byte offset below FP where spill slots begin. |
| `.text_bytes` | `ArrayList R U8` | Function machine-code bytes starting at local offset 0 (intra-function branches resolved). |
| `.text_relocs` | `ArrayList R ObjReloc` | Relocations inside `.text_bytes` with offsets relative to function start (0). |
| `.jt_tables` | `ArrayList R LocalJumpTable` | Function-local switch jump tables to append to `.rodata` during merge. |
| `.jt_text_relocs` | `ArrayList R LocalJtTextReloc` | `.text_relocs` entries referencing local jump tables by index. |
| `.jt_x86_addends` | `ArrayList R I64` | `x86_64` per-entry target offsets relative to function start for `.rodata` `.pc32` relocs. |
| `.jt_a64_bytes` | `ArrayList R U8` | `aarch64` pre-patched little-endian `I32` jump-table entry bytes (zero `.rodata` relocs). |
| `.cfi` | `FuncCfi` | DWARF `.eh_frame` CFI metadata for this function. |
| `.has_seh` | `Bool` | Whether `seh` holds valid Win64 COFF SEH metadata. |
| `.seh` | `Win64SehFunc` | Win64 SEH `.pdata`/`.xdata` metadata for this function. |
| `.debug_ranges` | `ArrayList R DebugRange` | Function-relative debug variable location ranges. |
| `.pc_locs` | `ArrayList R PcLoc` | Run-length deduplicated function-relative PC-to-source-location records. |
| `.var_locs` | `ArrayList R VarLocRange` | Resolved variable location intervals (register or FP-relative stack offset). |
| `.frame_notes` | `ArrayList R FrameNoteRecord` | Function-relative continuation and effect frame-note records. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `CompiledFunc R` | Constructs an empty `CompiledFunc`. |
| `codeLen` | `fun $R2: Region, self: ptr R2 (CompiledFunc R) -> U32 with [/mem/Read R2]` | Returns the function's machine-code byte length (valid even after `releaseCodeBuffers`). |
| `releaseCodeBuffers` | `fun $R2: Region, self: ptr R2 (CompiledFunc R) -> () with [/mem/Write R2, /mem/Read R2, Alloc R]` | Releases machine code, relocation, jump-table, and register-range buffers once merged into `ObjFile`, preserving `code_size`, `pc_locs`, `var_locs`, and `frame_notes` for subsequent debug-info emission. |
| `deinit` | `fun $R2: Region, self: ptr R2 (CompiledFunc R) -> () with [/mem/Write R2, /mem/Read R2, Alloc R]` | Releases all owned buffers. |

### `FrameNoteRecord`

```tess
FrameNoteRecord = FrameNoteRecord
```

Resolved frame annotation record (`cont_entry`, `cont_suspend`, `effect_handler`, `ev_slot_bind`).

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.pc_off` | `U32` |  |
| `.kind` | `FrameNoteKind` |  |
| `.tag` | `U64` |  |

### `LocalJtTextReloc`

```tess
LocalJtTextReloc = LocalJtTextReloc
```

Records a `.text` relocation whose `.sym_idx` targets a function-local jump table.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.text_reloc_idx` | `U32` | Index into `CompiledFunc.text_relocs` to patch with the merged `.rodata` jump-table symbol. |
| `.jt_idx` | `U32` | Jump table index into `CompiledFunc.jt_tables`. |

### `LocalJumpTable`

```tess
LocalJumpTable = LocalJumpTable
```

Jump table emitted locally during per-function codegen and placed into `.rodata` on merge.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.jt_idx` | `U32` | Per-function jump table index matching `.Ljt_<func_sym_idx>_<jt_idx>` / `l_jt_<func_sym_idx>_<jt_idx>`. |
| `.entries_start` | `U32` | Starting index in `CompiledFunc.jt_x86_addends` (or 4-byte entry index in `jt_a64_bytes`). |
| `.entries_len` | `U32` | Number of 4-byte jump-table entries. |

### `PcLoc`

```tess
PcLoc = PcLoc
```

Run-length deduplicated machine-code PC offset to source location mapping within one function.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.pc_off` | `U32` |  |
| `.loc` | `SourceLoc` |  |

### `PreparedObj`

```tess
PreparedObj : fun R: Region -> Type
```

Shared object file state prepared once before per-function compilation.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.obj` | `ObjFile R` | Relocatable object container with symbols and static data sections already emitted. |
| `.text_idx` | `U32` | Active `.text` section index (may split into 32 MiB chunks on ELF AArch64 during merge). |
| `.text_chunk_idx` | `U32` | Current ELF AArch64 `.text.<N>` chunk counter. |
| `.rodata_idx` | `U32` | `.rodata` section index used for per-function switch jump tables. |
| `.sym_to_obj` | `ArrayList R U32` | Mapping from SSA `SymId` index to `ObjFile.syms` index. |
| `.tls_index_sym` | `U32` | Win64 `_tls_index` symbol index (`0xFFFFFFFF` when unused). |
| `.tls_get_addr_sym` | `U32` | Linux ELF `x86_64` PIC `__tls_get_addr` symbol index (`0xFFFFFFFF` when unused). |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun target: Target -> PreparedObj R` | Constructs an empty `PreparedObj` for `target`. |
| `deinit` | `fun $R2: Region, self: ptr R2 (PreparedObj R) -> () with [/mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, Alloc R]` | Releases all owned sections, symbol maps, and buffers. |

### `VarLocRange`

```tess
VarLocRange = VarLocRange
```

Resolved variable location interval relative to the enclosing function start.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.var_id` | `VarId` |  |
| `.start_off` | `U32` |  |
| `.end_off` | `U32` |  |
| `.loc` | `Loc` |  |
| `.fp_off` | `I32` |  |
| `.is_slot` | `Bool` |  |


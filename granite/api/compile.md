# Module `/granite/compile`

Top-level freestanding compilation pipeline: verifies, optimizes, lowers to native machine code
via `/mica/*`, emits the target relocatable object file (ELF64 / Mach-O / COFF), and optionally
produces on-demand disassembly and 1.3 debug location ranges.

| Item | Kind | Summary |
| --- | --- | --- |
| [`CompileOptions`](#compileoptions) | Type | Options controlling `compileModule` and staged compilation entry points. |
| [`CompileOutput`](#compileoutput) | Type | Output returned by `compileModule` / `finishModule`, living purely in caller region `R`. |
| [`CompiledFunc`](#compiledfunc) | Type | Self-contained machine code, relocations, jump tables, and unwind metadata for one SSA function. |
| [`PrepareResult`](#prepareresult) | Type | Output returned by `prepareModule`, holding header verification status and prepared `ObjFile` state. |
| [`PreparedObj`](#preparedobj) | Type | Re-exported staged compilation types for external/parallel drivers. |
| [`compileFuncAt`](#compilefuncat) | Function | Stage 2 of staged compilation: verifies, optimizes, register-allocates, and encodes function `fid` independently with zero mutation of shared `PreparedObj` state. Temporary scratch lives in `Rs` (caller may bind a per-worker `SlabArena`); output lives in `R`. |
| [`compileModule`](#compilemodule) | Function | Compiles `mod` in-place (running optional verification and optimization passes) into a native relocatable object file (`.o`) in caller region `R`. 100% freestanding (`native` and `wasm32`). |
| [`finishModule`](#finishmodule) | Function | Stage 3 of staged compilation: checks verification results and merges `compiled[0..nf-1]` into `prep.obj` in deterministic function-ID order, then emits unwind tables and the object container. |
| [`prepareModule`](#preparemodule) | Function | Stage 1 of staged compilation: verifies module headers (when enabled), registers all module symbols, and emits static data sections into `PrepareResult.prep`. |

## Types

### `CompileOptions`

```tess
CompileOptions = CompileOptions
```

Options controlling `compileModule` and staged compilation entry points.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.opt_level` | `OptLevel` |  |
| `.verify_ir` | `Bool` |  |
| `.emit_disasm` | `Bool` |  |
| `.debug_info` | `DebugInfoLevel` |  |

### `CompileOutput`

```tess
CompileOutput : fun R: Region -> Type
```

Output returned by `compileModule` / `finishModule`, living purely in caller region `R`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.obj_bytes` | `ArrayList R U8` |  |
| `.disasm` | `ArrayList R U8` |  |
| `.debug_ranges` | `ArrayList R DebugRange` |  |
| `.verify_res` | `VerifyResult` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `CompileOutput R` |  |
| `deinit` | `fun $R2: Region, self: ptr R2 (CompileOutput R) -> () with [/mem/Write R2, /mem/Read R2, Alloc R]` |  |
| `isOk` | `fun $R2: Region, self: ptr R2 (CompileOutput R) -> Bool with [/mem/Read R2]` |  |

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
| `.text_relocs` | `ArrayList R struct { .offset: U64 = 0, .sym_idx: U32 = 0, .addend: I64 = 0, .kind: enum [Attr backing U8] { .abs64 = 0, .pc32 = 1, .plt32 = 2, .gotpcrel = 3, .tpoff32 = 4, .gottpoff = 5, .arm64_call26 = 6, .arm64_jump26 = 7, .arm64_adr_prel_pg_hi21 = 8, .arm64_add_abs_lo12_nc = 9, .arm64_adr_got_page = 10, .arm64_ld64_got_lo12_nc = 11, .arm64_tlsle_hi12 = 12, .arm64_tlsle_lo12 = 13, .coff_rel32 = 14, .coff_addr32nb = 15, .coff_secrel = 16, .abs32 = 17, .coff_section = 18, .macho_x64_tlv = 19, .macho_arm64_tlvp_page21 = 20, .macho_arm64_tlvp_pageoff12 = 21, .tlsgd = 22, .arm64_tlsdesc_adr_page21 = 23, .arm64_tlsdesc_ld64_lo12 = 24, .arm64_tlsdesc_add_lo12 = 25, .arm64_tlsdesc_call = 26 } = .abs64 }` | Relocations inside `.text_bytes` with offsets relative to function start (0). |
| `.jt_tables` | `ArrayList R struct { .jt_idx: U32 = 0, .entries_start: U32 = 0, .entries_len: U32 = 0 }` | Function-local switch jump tables to append to `.rodata` during merge. |
| `.jt_text_relocs` | `ArrayList R struct { .text_reloc_idx: U32 = 0, .jt_idx: U32 = 0 }` | `.text_relocs` entries referencing local jump tables by index. |
| `.jt_x86_addends` | `ArrayList R I64` | `x86_64` per-entry target offsets relative to function start for `.rodata` `.pc32` relocs. |
| `.jt_a64_bytes` | `ArrayList R U8` | `aarch64` pre-patched little-endian `I32` jump-table entry bytes (zero `.rodata` relocs). |
| `.cfi` | `FuncCfi` | DWARF `.eh_frame` CFI metadata for this function. |
| `.has_seh` | `Bool` | Whether `seh` holds valid Win64 COFF SEH metadata. |
| `.seh` | `Win64SehFunc` | Win64 SEH `.pdata`/`.xdata` metadata for this function. |
| `.debug_ranges` | `ArrayList R DebugRange` | Function-relative debug variable location ranges. |
| `.pc_locs` | `ArrayList R struct { .pc_off: U32 = 0, .loc: struct { .file_id: U32 = 4294967295, .line: U32 = 0, .col: U16 = 0, .inlined_at: U16 = 0 } = struct { .file_id: U32 = 4294967295, .line: U32 = 0, .col: U16 = 0, .inlined_at: U16 = 0 } { .file_id: 4294967295, .line: 0, .col: 0, .inlined_at: 0 } }` | Run-length deduplicated function-relative PC-to-source-location records. |
| `.var_locs` | `ArrayList R struct { .var_id: FuncId = /op/convert makeId 4294967295, .start_off: U32 = 0, .end_off: U32 = 0, .loc: struct { .kind: enum [Attr backing U8] { .none = 0, .reg = 1, .spill = 2 } = .none, .cls: enum [Attr backing U8] { .gpr = 0, .fpr = 1 } = .gpr, .reg: U8 = 255, .spill_slot: U32 = 4294967295 } = struct { .kind: enum [Attr backing U8] { .none = 0, .reg = 1, .spill = 2 } = .none, .cls: enum [Attr backing U8] { .gpr = 0, .fpr = 1 } = .gpr, .reg: U8 = 255, .spill_slot: U32 = 4294967295 } { .kind: .none, .cls: .gpr, .reg: 255, .spill_slot: 4294967295 }, .fp_off: I32 = 0, .is_slot: Bool = false }` | Resolved variable location intervals (register or FP-relative stack offset). |
| `.frame_notes` | `ArrayList R struct { .pc_off: U32 = 0, .kind: enum [Attr backing U8] { .safepoint = 0, .cont_entry = 1, .cont_suspend = 2, .effect_handler = 3, .ev_slot_bind = 4 } = .safepoint, .tag: U64 = 0 }` | Function-relative continuation and effect frame-note records. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `CompiledFunc R` | Constructs an empty `CompiledFunc`. |
| `codeLen` | `fun $R2: Region, self: ptr R2 (CompiledFunc R) -> U32 with [/mem/Read R2]` | Returns the function's machine-code byte length (valid even after `releaseCodeBuffers`). |
| `releaseCodeBuffers` | `fun $R2: Region, self: ptr R2 (CompiledFunc R) -> () with [/mem/Write R2, /mem/Read R2, Alloc R]` | Releases machine code, relocation, jump-table, and register-range buffers once merged into `ObjFile`, preserving `code_size`, `pc_locs`, `var_locs`, and `frame_notes` for subsequent debug-info emission. |
| `deinit` | `fun $R2: Region, self: ptr R2 (CompiledFunc R) -> () with [/mem/Write R2, /mem/Read R2, Alloc R]` | Releases all owned buffers. |

### `PrepareResult`

```tess
PrepareResult : fun R: Region -> Type
```

Output returned by `prepareModule`, holding header verification status and prepared `ObjFile` state.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.verify_res` | `VerifyResult` |  |
| `.prep` | `PreparedObj R` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $R2: Region, self: ptr R2 (PrepareResult R) -> () with [/mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, Alloc R]` |  |
| `isOk` | `fun $R2: Region, self: ptr R2 (PrepareResult R) -> Bool with [/mem/Read R2]` |  |

### `PreparedObj`

```tess
PreparedObj : fun R: Region -> Type
```

Re-exported staged compilation types for external/parallel drivers.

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

## Functions

### `compileFuncAt`

```tess
compileFuncAt : fun
    R: Region
    Rs: Region
    $Rmod: Region
    $Rm: Region
    mod: ptr Rmod (Module Rm)
    $Rp: Region
    $Rprep: Region
    prep: ptr Rp (PreparedObj Rprep)
    fid: FuncId
    opts: CompileOptions
-> CompiledFunc R
    with [
        /ctrl/Err
        /mem/Read Rm
        /mem/Write R
        /mem/Read R
        /mem/Read Rs
        /mem/Read Rmod
        Alloc R
        /mem/Read Rprep
        /mem/Read Rp
        /mem/Write Rs
        Alloc Rs
        /mem/Write Rm
        Alloc Rm
    ]
```

Stage 2 of staged compilation: verifies, optimizes, register-allocates, and encodes function `fid`
independently with zero mutation of shared `PreparedObj` state.
Temporary scratch lives in `Rs` (caller may bind a per-worker `SlabArena`); output lives in `R`.

### `compileModule`

```tess
compileModule : fun
    R: Region
    $Rmod: Region
    $Rm: Region
    mod: ptr Rmod (Module Rm)
    opts: CompileOptions
-> CompileOutput R
    with [
        /ctrl/Err
        /mem/Write R
        /mem/Read R
        /mem/Read Rmod
        /mem/Read Rm
        Alloc R
        /mem/Write Rm
        Alloc Rm
    ]
```

Compiles `mod` in-place (running optional verification and optimization passes) into a native
relocatable object file (`.o`) in caller region `R`. 100% freestanding (`native` and `wasm32`).

### `finishModule`

```tess
finishModule : fun
    R: Region
    $Rmod: Region
    $Rm: Region
    mod: ptr Rmod (Module Rm)
    $Rp: Region
    prep: ptr Rp (PreparedObj R)
    $Rc: Region
    compiled: ptr Rc slice (CompiledFunc R)
    opts: CompileOptions
-> CompileOutput R
    with [
        /ctrl/Err
        /mem/Write R
        /mem/Read R
        /mem/Read Rmod
        /mem/Read Rm
        Alloc R
        /mem/Read Rp
        /mem/Read Rc
        /mem/Write Rp
        /mem/Write Rc
    ]
```

Stage 3 of staged compilation: checks verification results and merges `compiled[0..nf-1]` into
`prep.obj` in deterministic function-ID order, then emits unwind tables and the object container.

### `prepareModule`

```tess
prepareModule : fun
    R: Region
    $Rmod: Region
    $Rm: Region
    mod: ptr Rmod (Module Rm)
    opts: CompileOptions
-> PrepareResult R
    with [
        /ctrl/Err
        /mem/Write R
        /mem/Read R
        /mem/Read Rmod
        /mem/Read Rm
        Alloc R
    ]
```

Stage 1 of staged compilation: verifies module headers (when enabled), registers all module
symbols, and emits static data sections into `PrepareResult.prep`.


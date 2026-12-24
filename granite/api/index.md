# Granite API Reference

| Module | Summary |
| --- | --- |
| [`/granite/compile`](compile.md) | Top-level freestanding compilation pipeline: verifies, optimizes, lowers to native machine code via `/mica/*`, emits the target relocatable object file (ELF64 / Mach-O / COFF), and optionally produces on-demand disassembly and 1.3 debug location ranges. |
| [`/granite/ir/builder`](ir_builder.md) | Ergonomic SSA IR instruction builder for constructing `Function R` basic blocks. |
| [`/granite/ir/format`](ir_format.md) | Deterministic `.tssa` text printer for `ssa/ir/Module` and `Function`. |
| [`/granite/ir/ids`](ir_ids.md) | Strongly-typed 32-bit index handles for SSA IR entities. |
| [`/granite/ir/module`](ir_module.md) | Target-independent SSA IR module, function, basic block, instruction, data, and debug/frame containers. |
| [`/granite/ir/op`](ir_op.md) | Target-independent SSA opcodes, predicates, symbol linkages, relocations, and debug/frame metadata kinds. |
| [`/granite/ir/parse`](ir_parse.md) | Deterministic `.tssa` text parser for round-tripping `ssa/ir/format` output. |
| [`/granite/ir/verify`](ir_verify.md) | Strict structural, CFG, type, and SSA-dominance verifier for `ssa/ir/Module`. |
| [`/granite/obj/archive`](obj_archive.md) | Pure-Tess freestanding GNU and BSD static library (`.a`) archiver. |
| [`/granite/obj/coff`](obj_coff.md) | Pure-Tess freestanding COFF/PE64 relocatable object file (`.obj`) emitter supporting `IMAGE_FILE_MACHINE_AMD64` (`0x8664`) and `IMAGE_FILE_MACHINE_ARM64` (`0xAA64`). |
| [`/granite/obj/compiled_func`](obj_compiled_func.md) | Target-neutral staged per-function native compilation state (`PreparedObj`, `CompiledFunc`). |
| [`/granite/obj/elf`](obj_elf.md) | Pure-Tess freestanding ELF64 relocatable object file (`ET_REL`, `.o`) emitter supporting `EM_X86_64` (62) and `EM_AARCH64` (183). |
| [`/granite/obj/macho`](obj_macho.md) | Pure-Tess freestanding Mach-O 64 relocatable object file (`MH_OBJECT`) emitter supporting `CPU_TYPE_ARM64` (Apple Silicon) and `CPU_TYPE_X86_64` (Intel macOS). |
| [`/granite/obj/section`](obj_section.md) | Target-neutral relocatable object file representation (`ObjFile`, `ObjSection`, `ObjSym`, `ObjReloc`). |
| [`/granite/opt/pipeline`](opt_pipeline.md) | Mid-end SSA optimization pipeline driver. |
| [`/granite/target`](target.md) | Target architectures, operating systems, calling conventions, and scalar/aggregate ABI types. |

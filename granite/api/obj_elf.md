# Module `/granite/obj/elf`

Pure-Tess freestanding ELF64 relocatable object file (`ET_REL`, `.o`) emitter
supporting `EM_X86_64` (62) and `EM_AARCH64` (183).

| Item | Kind | Summary |
| --- | --- | --- |
| [`emitElf64`](#emitelf64) | Function | Serializes `obj` into a complete ELF64 relocatable object file (`.o`) inside `out`. |

## Functions

### `emitElf64`

```tess
emitElf64 : fun
    R: Region
    $Robj: Region
    $Rm: Region
    obj: ptr Robj (ObjFile Rm)
    $Ro: Region
    out: ptr Ro (ArrayList R U8)
-> ()
    with [
        /ctrl/Err
        /mem/Write R
        /mem/Read R
        /mem/Read Robj
        /mem/Read Rm
        Alloc R
        /mem/Read Ro
        /mem/Write Ro
    ]
```

Serializes `obj` into a complete ELF64 relocatable object file (`.o`) inside `out`.


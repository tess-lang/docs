# Module `/granite/obj/macho`

Pure-Tess freestanding Mach-O 64 relocatable object file (`MH_OBJECT`) emitter
supporting `CPU_TYPE_ARM64` (Apple Silicon) and `CPU_TYPE_X86_64` (Intel macOS).

| Item | Kind | Summary |
| --- | --- | --- |
| [`emitMachO64`](#emitmacho64) | Function | Serializes `obj` into a complete Mach-O 64 relocatable object file (`MH_OBJECT`) inside `out`. |

## Functions

### `emitMachO64`

```tess
emitMachO64 : fun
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

Serializes `obj` into a complete Mach-O 64 relocatable object file (`MH_OBJECT`) inside `out`.


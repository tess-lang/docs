# Module `/granite/obj/coff`

Pure-Tess freestanding COFF/PE64 relocatable object file (`.obj`) emitter
supporting `IMAGE_FILE_MACHINE_AMD64` (`0x8664`) and `IMAGE_FILE_MACHINE_ARM64` (`0xAA64`).

| Item | Kind | Summary |
| --- | --- | --- |
| [`emitCoff64`](#emitcoff64) | Function | Serializes `obj` into a complete COFF/PE64 relocatable object file (`.obj`) inside `out`. |

## Functions

### `emitCoff64`

```tess
emitCoff64 : fun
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

Serializes `obj` into a complete COFF/PE64 relocatable object file (`.obj`) inside `out`.


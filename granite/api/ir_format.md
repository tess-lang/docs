# Module `/granite/ir/format`

Deterministic `.tssa` text printer for `ssa/ir/Module` and `Function`.

| Item | Kind | Summary |
| --- | --- | --- |
| [`formatFunc`](#formatfunc) | Function | Prints a single `Function` into `out` in canonical `.tssa` syntax. |
| [`formatModule`](#formatmodule) | Function | Prints an entire `Module` into `out` in canonical `.tssa` syntax. |

## Functions

### `formatFunc`

```tess
formatFunc : fun
    $Rmod: Region
    $Rm: Region
    mod: ptr Rmod (Module Rm)
    fid: ValueId
    $Ro: Region
    $Ra: Region
    out: ptr Ro (ArrayList Ra U8)
-> ()
    with [
        /ctrl/Err
        /mem/Read Rmod
        /mem/Read Rm
        /mem/Read Ro
        /mem/Read Ra
        /mem/Write Ro
        /mem/Write Ra
        Alloc Ra
    ]
```

Prints a single `Function` into `out` in canonical `.tssa` syntax.

### `formatModule`

```tess
formatModule : fun
    $Rmod: Region
    $Rm: Region
    mod: ptr Rmod (Module Rm)
    $Ro: Region
    $Ra: Region
    out: ptr Ro (ArrayList Ra U8)
-> ()
    with [
        /ctrl/Err
        /mem/Read Ro
        /mem/Read Rmod
        /mem/Read Rm
        /mem/Read Ra
        /mem/Write Ra
        /mem/Write Ro
        Alloc Ra
    ]
```

Prints an entire `Module` into `out` in canonical `.tssa` syntax.


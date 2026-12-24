# Module `/granite/opt/pipeline`

Mid-end SSA optimization pipeline driver.

| Item | Kind | Summary |
| --- | --- | --- |
| [`OptLevel`](#optlevel) | Type | Optimization level controlling the mid-end SSA pass pipeline. |
| [`optimizeFunc`](#optimizefunc) | Function | Runs the selected SSA optimization pipeline on a single function `f`. |
| [`optimizeFuncWithCfg`](#optimizefuncwithcfg) | Function | Runs the selected SSA optimization pipeline on a single function `f`, reusing and updating `info`. |
| [`optimizeModule`](#optimizemodule) | Function | Runs the selected SSA optimization pipeline across all defined functions in `mod`. |

## Types

### `OptLevel`

```tess
OptLevel = OptLevel
```

Optimization level controlling the mid-end SSA pass pipeline.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.none` | `0` |  |
| `.basic` | `1` |  |
| `.full` | `2` |  |

## Functions

### `optimizeFunc`

```tess
optimizeFunc : fun
    R: Region
    $Rf: Region
    $Rm: Region
    f: ptr Rf (Function Rm)
    level: OptLevel
-> ()
    with [
        /ctrl/Err
        /mem/Write R
        /mem/Read R
        /mem/Read Rf
        /mem/Read Rm
        Alloc R
        /mem/Write Rm
        /mem/Write Rf
        Alloc Rm
    ]
```

Runs the selected SSA optimization pipeline on a single function `f`.

### `optimizeFuncWithCfg`

```tess
optimizeFuncWithCfg : fun
    R: Region
    $Rf: Region
    $Rm: Region
    f: ptr Rf (Function Rm)
    $Rc: Region
    info: ptr Rc (CfgInfo R)
    level: OptLevel
    preserve_debug_slots: Bool = false
-> ()
    with [
        /ctrl/Err
        /mem/Write R
        /mem/Read R
        /mem/Read Rf
        /mem/Read Rm
        Alloc R
        /mem/Read Rc
        /mem/Write Rm
        /mem/Write Rc
        /mem/Write Rf
        Alloc Rm
    ]
```

Runs the selected SSA optimization pipeline on a single function `f`, reusing and updating `info`.

### `optimizeModule`

```tess
optimizeModule : fun
    R: Region
    $Rmod: Region
    $Rm: Region
    mod: ptr Rmod (Module Rm)
    level: OptLevel
-> ()
    with [
        /ctrl/Err
        /mem/Write R
        /mem/Read R
        /mem/Read Rmod
        /mem/Read Rm
        Alloc R
        /mem/Write Rm
        /mem/Write Rmod
        Alloc Rm
    ]
```

Runs the selected SSA optimization pipeline across all defined functions in `mod`.


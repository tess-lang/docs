# Module `/granite/ir/verify`

Strict structural, CFG, type, and SSA-dominance verifier for `ssa/ir/Module`.

| Item | Kind | Summary |
| --- | --- | --- |
| [`VerifyError`](#verifyerror) | Type | Verification failure classification. |
| [`VerifyResult`](#verifyresult) | Type | Result returned by `verifyModule` / `verifyFunc`. |
| [`isOk`](#isok) | Function | Returns `true` when verification succeeded with zero errors. |
| [`verifyFunc`](#verifyfunc) | Function | Verifies a single `Function` inside `mod` for CFG, SSA dominance, and opcode type invariants. |
| [`verifyFuncWithCfg`](#verifyfuncwithcfg) | Function | Verifies a single `Function` inside `mod` using a precomputed `cinfo`. |
| [`verifyModule`](#verifymodule) | Function | Verifies every symbol, data object relocation, and defined function in `mod`. |
| [`verifyModuleHeader`](#verifymoduleheader) | Function | Verifies target validity and static data object relocations across `mod` (without scanning functions). |

## Types

### `VerifyError`

```tess
VerifyError = VerifyError
```

Verification failure classification.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.ok` | `0` |  |
| `.invalid_target` | `1` |  |
| `.invalid_symbol` | `2` |  |
| `.invalid_data_reloc` | `3` |  |
| `.missing_entry` | `4` |  |
| `.missing_terminator` | `5` |  |
| `.mid_block_terminator` | `6` |  |
| `.invalid_block_ref` | `7` |  |
| `.invalid_value_ref` | `8` |  |
| `.invalid_slot_ref` | `9` |  |
| `.invalid_jt_ref` | `10` |  |
| `.invalid_var_ref` | `11` |  |
| `.branch_arg_mismatch` | `12` |  |
| `.dominance_violation` | `13` |  |
| `.type_mismatch` | `14` |  |

### `VerifyResult`

```tess
VerifyResult = VerifyResult
```

Result returned by `verifyModule` / `verifyFunc`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.err` | `VerifyError` |  |
| `.func` | `FuncId` |  |
| `.block` | `FuncId` |  |
| `.inst` | `FuncId` |  |
| `.msg` | `str 'Constant` |  |

## Functions

### `isOk`

```tess
isOk : fun r: VerifyResult -> Bool
```

Returns `true` when verification succeeded with zero errors.

### `verifyFunc`

```tess
verifyFunc : fun
    Rs: Region
    $Rmod: Region
    $Rm: Region
    mod: ptr Rmod (Module Rm)
    fid: FuncId
-> VerifyResult
    with [
        /ctrl/Err
        /mem/Write Rs
        /mem/Read Rs
        /mem/Read Rmod
        /mem/Read Rm
        Alloc Rs
    ]
```

Verifies a single `Function` inside `mod` for CFG, SSA dominance, and opcode type invariants.

### `verifyFuncWithCfg`

```tess
verifyFuncWithCfg : fun
    Rs: Region
    $Rmod: Region
    $Rm: Region
    mod: ptr Rmod (Module Rm)
    fid: FuncId
    $Rc: Region
    $Rcfg: Region
    cinfo: ptr Rc (CfgInfo Rcfg)
-> VerifyResult
    with [
        /ctrl/Err
        /mem/Write Rs
        /mem/Read Rs
        /mem/Read Rmod
        /mem/Read Rm
        Alloc Rs
        /mem/Read Rcfg
        /mem/Read Rc
    ]
```

Verifies a single `Function` inside `mod` using a precomputed `cinfo`.

### `verifyModule`

```tess
verifyModule : fun
    Rs: Region
    $Rmod: Region
    $Rm: Region
    mod: ptr Rmod (Module Rm)
-> VerifyResult
    with [
        /ctrl/Err
        /mem/Write Rs
        /mem/Read Rs
        /mem/Read Rmod
        /mem/Read Rm
        Alloc Rs
    ]
```

Verifies every symbol, data object relocation, and defined function in `mod`.

### `verifyModuleHeader`

```tess
verifyModuleHeader : fun
    $Rmod: Region
    $Rm: Region
    mod: ptr Rmod (Module Rm)
-> VerifyResult
    with [/mem/Read Rmod, /mem/Read Rm]
```

Verifies target validity and static data object relocations across `mod` (without scanning functions).


# Module `/granite/ir/ids`

Strongly-typed 32-bit index handles for SSA IR entities.

| Item | Kind | Summary |
| --- | --- | --- |
| [`AggId`](#aggid) | Type | Handle to an aggregate ABI layout in `Module.aggs`. |
| [`BlockId`](#blockid) | Type | Handle to a basic block inside a `Function`. |
| [`DataId`](#dataid) | Type | Handle to a static data object in `Module.data`. |
| [`FileId`](#fileid) | Type | Handle to a source file path entry in `Module.source_files`. |
| [`FuncId`](#funcid) | Type | Handle to a defined function in `Module.funcs`. |
| [`InstId`](#instid) | Type | Handle to an instruction inside a `Function`. |
| [`JtId`](#jtid) | Type | Handle to a switch jump table inside a `Function`. |
| [`SlotId`](#slotid) | Type | Handle to a function-local stack slot inside a `Function`. |
| [`StrId`](#strid) | Type | Handle to an interned UTF-8 string in `Module.strings`. |
| [`SymId`](#symid) | Type | Handle to a module-level symbol (`FuncId` or `DataId` or external import). |
| [`ValueId`](#valueid) | Type | Handle to an SSA value (instruction result or block parameter) inside a `Function`. |
| [`VarId`](#varid) | Type | Handle to a source-level debug variable inside a `Function`. |

## Types

### `AggId`

```tess
AggId = VarId
```

Handle to an aggregate ABI layout in `Module.aggs`.

### `BlockId`

```tess
BlockId = VarId
```

Handle to a basic block inside a `Function`.

### `DataId`

```tess
DataId = VarId
```

Handle to a static data object in `Module.data`.

### `FileId`

```tess
FileId = VarId
```

Handle to a source file path entry in `Module.source_files`.

### `FuncId`

```tess
FuncId = VarId
```

Handle to a defined function in `Module.funcs`.

### `InstId`

```tess
InstId = VarId
```

Handle to an instruction inside a `Function`.

### `JtId`

```tess
JtId = VarId
```

Handle to a switch jump table inside a `Function`.

### `SlotId`

```tess
SlotId = VarId
```

Handle to a function-local stack slot inside a `Function`.

### `StrId`

```tess
StrId = VarId
```

Handle to an interned UTF-8 string in `Module.strings`.

### `SymId`

```tess
SymId = VarId
```

Handle to a module-level symbol (`FuncId` or `DataId` or external import).

### `ValueId`

```tess
ValueId = VarId
```

Handle to an SSA value (instruction result or block parameter) inside a `Function`.

### `VarId`

```tess
VarId = VarId
```

Handle to a source-level debug variable inside a `Function`.


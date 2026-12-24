# Module `/granite/ir/parse`

Deterministic `.tssa` text parser for round-tripping `ssa/ir/format` output.

| Item | Kind | Summary |
| --- | --- | --- |
| [`parseModule`](#parsemodule) | Function | Parses a `.tssa` module source buffer into a fresh `Module R`. |

## Functions

### `parseModule`

```tess
parseModule : fun R: Region, $Rs: Region, src: str Rs -> Module R
    with [/ctrl/Err, /mem/Write R, /mem/Read R, /mem/Read Rs, Alloc R]
```

Parses a `.tssa` module source buffer into a fresh `Module R`.


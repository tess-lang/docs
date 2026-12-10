# Module `/unsafe`

Explicit unsafe escape hatches (e.g. effect erasure).

| Item | Kind | Summary |
| --- | --- | --- |
| [`Transmute`](#transmute) | Effect | Capability effect required for invariant-crossing bitcasts, untagged union reads, and unchecked buffer indexing/slicing. |
| [`eraseAction`](#eraseaction) | Constant | Unsafely erases an effect from an action without handling it. |

## Effects

### `Transmute`

```tess
Transmute = effect
```

Capability effect required for invariant-crossing bitcasts, untagged union reads, and unchecked buffer indexing/slicing.

## Constants

### `eraseAction`

```tess
eraseAction : Any
```

Unsafely erases an effect from an action without handling it.


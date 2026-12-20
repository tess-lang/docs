# Module `/unsafe`

Explicit unsafe escape hatches (e.g. effect erasure).

| Item | Kind | Summary |
| --- | --- | --- |
| [`Transmute`](#transmute) | Effect | Capability effect required for invariant-crossing bitcasts, untagged union reads, unchecked buffer indexing/slicing, and inline assembly. |
| [`asm`](#asm) | Constant | Inline assembly expression assembled directly by `mica` (`x86_64` Intel / `aarch64` ARM-UAL); requires `/unsafe/Transmute`. |
| [`eraseAction`](#eraseaction) | Constant | Unsafely erases an effect from an action without handling it. |

## Effects

### `Transmute`

```tess
Transmute = effect
```

Capability effect required for invariant-crossing bitcasts, untagged union reads, unchecked buffer indexing/slicing, and inline assembly.

## Constants

### `asm`

```tess
asm : Any
```

Inline assembly expression assembled directly by `mica` (`x86_64` Intel / `aarch64` ARM-UAL); requires `/unsafe/Transmute`.

### `eraseAction`

```tess
eraseAction : Any
```

Unsafely erases an effect from an action without handling it.


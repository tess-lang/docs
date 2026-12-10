# Module `/ctrl`

Standard control-flow, error-handling, pattern-extraction, and algebraic-effect utilities (`/ctrl/*`).

| Item | Kind | Summary |
| --- | --- | --- |
| [`BuiltinEffects`](#builtineffects) | Type | Effect row containing all built-in host/runtime effects: `[/ctrl/Err, /ctrl/Reject, /mem/ReadWrite 'Shared, /host/Interop]`. |
| [`Cont`](#cont) | Type | One-shot (affine) delimited continuation taking a reply of type `Reply` and producing `Result` (`/ctrl/Cont Reply Result`). |
| [`Err`](#err) | Effect | Shorthand for `/ctrl/Unwind /ctrl/Error` (standard tagged-error unwinding effect). |
| [`Error`](#error) | Type | Standard error payload struct `struct { .tag: Symbol, .msg: String }` used with `/ctrl/Unwind`. |
| [`Fail`](#fail) | Effect | Standard aborting failure effect (`-> Never`). |
| [`Failure`](#failure) | Type | Convenience effect row combining `/ctrl/Err` and `/ctrl/Reject`. |
| [`Reject`](#reject) | Effect | Built-in pattern-match and checked-operation rejection effect (`/ctrl/Unwind ()`). |
| [`Result`](#result) | Type | Tagged union wrapping either `.okay: T` or `.error: E`. |
| [`Return`](#return) | Effect | Built-in early-return effect parameterized by return type `T` (`/ctrl/Return T`). |
| [`Some`](#some) | Function | Polymorphic pattern extractor matching non-null `opt T`. |
| [`State`](#state) | Effect | Standard tail-resumptive mutable state effect. |
| [`Unwind`](#unwind) | Effect | Built-in exception unwinding effect parameterized by payload type `E` (`/ctrl/Unwind E`). |
| [`Yield`](#yield) | Effect | Standard one-shot delimited generator effect. |
| [`assert`](#assert) | Function | Unwind with `/ctrl/Error{ .tag = tag, .msg = msg }` if `cond` is `false`. |
| [`branchHint`](#branchhint) | Function | Provides a branch likelihood hint (`.likely` or `.unlikely`) to the optimizer. |
| [`fail`](#fail-1) | Function | Unconditionally unwind with `/ctrl/Error{ .tag = tag, .msg = msg }`. |
| [`try`](#try) | Function | Variadic wrapper catching `/ctrl/Unwind U` from `f args...` into `Result U O` while preserving residual effects `Rest`. |

## Effects

### `Err`

```tess
Err : Effect
```

Shorthand for `/ctrl/Unwind /ctrl/Error` (standard tagged-error unwinding effect).

### `Fail`

```tess
Fail = effect Type
```

Standard aborting failure effect (`-> Never`).

**Operations**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `fail` | `fun Self -> Never` | Abort computation with error code `code`. |

### `Reject`

```tess
Reject : Effect
```

Built-in pattern-match and checked-operation rejection effect (`/ctrl/Unwind ()`).

### `Return`

```tess
Return = effect Type
```

Built-in early-return effect parameterized by return type `T` (`/ctrl/Return T`).

### `State`

```tess
State = effect Type
```

Standard tail-resumptive mutable state effect.

**Operations**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `get` | `fun () -> Self` | Read the current state value. |
| `put` | `fun Self -> ()` | Replace the current state value with `v`. |

### `Unwind`

```tess
Unwind = effect Type
```

Built-in exception unwinding effect parameterized by payload type `E` (`/ctrl/Unwind E`).

### `Yield`

```tess
Yield = effect Type
```

Standard one-shot delimited generator effect.

**Operations**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `emit` | `fun Self, $T: Type, /ctrl/Cont Bool T -> T` | Emit value `v` to the consumer and resume with a `Bool` indicating whether to continue. |

## Types

### `BuiltinEffects`

```tess
BuiltinEffects : Row
```

Effect row containing all built-in host/runtime effects: `[/ctrl/Err, /ctrl/Reject, /mem/ReadWrite 'Shared, /host/Interop]`.

### `Cont`

```tess
Cont : fun Type, Type -> Type
```

One-shot (affine) delimited continuation taking a reply of type `Reply` and producing `Result` (`/ctrl/Cont Reply Result`).

### `Error`

```tess
Error = /ctrl/Error
```

Standard error payload struct `struct { .tag: Symbol, .msg: String }` used with `/ctrl/Unwind`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.tag` | `Symbol` | Compile-time error category symbol tag. |
| `.msg` | `ptr 'Constant slice U8` | Human-readable error message string. |

### `Failure`

```tess
Failure : Row
```

Convenience effect row combining `/ctrl/Err` and `/ctrl/Reject`.

### `Result`

```tess
Result : fun E: Type, T: Type -> Type
```

Tagged union wrapping either `.okay: T` or `.error: E`.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.okay` | `T` | Success payload value. |
| `.error` | `E` | Failure error value. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `isOkay` | `fun self: Result E T -> Bool` | Return `true` when this result holds `.okay`. |
| `isError` | `fun self: Result E T -> Bool` | Return `true` when this result holds `.error`. |
| `unwrap` | `fun self: Result E T -> T with [/ctrl/Unwind E]` | Return the `.okay` value, or unwind the `.error` value via `/ctrl/Unwind E`. |
| `unwrapOr` | `fun self: Result E T, fallback: T -> T` | Return the `.okay` value, or `fallback` when `.error`. |

## Functions

### `Some`

```tess
Some : fun $T: Type -> patt opt T -> T
```

Polymorphic pattern extractor matching non-null `opt T`.

### `assert`

```tess
assert : fun erase tag: Symbol, cond: Bool, msg: ptr 'Constant slice U8 -> ()
    with [Err]
```

Unwind with `/ctrl/Error{ .tag = tag, .msg = msg }` if `cond` is `false`.

### `branchHint`

```tess
branchHint : fun erase enum { .likely, .unlikely } -> ()
```

Provides a branch likelihood hint (`.likely` or `.unlikely`) to the optimizer.

### `fail`

```tess
fail : fun erase tag: Symbol, msg: ptr 'Constant slice U8 -> Never with [Err]
```

Unconditionally unwind with `/ctrl/Error{ .tag = tag, .msg = msg }`.

### `try`

```tess
try : fun
    $I: Pack
    $O: Type
    $U: Type
    $Rest: Row
    f: (fun ...I -> O with [/ctrl/Unwind U, ...Rest])
    args: ...I
-> Result U O
    with [...Rest]
```

Variadic wrapper catching `/ctrl/Unwind U` from `f args...` into `Result U O` while preserving residual effects `Rest`.


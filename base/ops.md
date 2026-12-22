# Module `/ops`

Standard operator interfaces (`/ops/*`) and compile-time derivers for `/ops/Eq` and `/ops/Ord`.

Operator interfaces bind infix/prefix operators (`+`, `-`, `*`, `/`, `%`, `^`, `not`, `and`,
`or`, `band`, `bor`, `bxor`, `bnot`, `bshl`, `bshr`, `==`, `!=`, `<`, `<=`, `>`, `>=`, `x[i]`)
to user-defined types, while primitive numeric, boolean, and SIMD vector instances are
synthesized automatically by the compiler.

Derivers are invoked inside `newtype ... with` via `/ops/Eq.derive Self` / `/ops/Ord.derive Self`
(or `/ops/deriveEq Self` / `/ops/deriveOrd Self`, with optional `use`),
or in any lexical block via `use /ops/Eq.derive MyStruct`.

| Item | Kind | Summary |
| --- | --- | --- |
| [`Abs`](#abs) | Interface | Operator interface for absolute value. |
| [`Add`](#add) | Interface | Operator interface for binary addition (`+`). |
| [`And`](#and) | Interface | Operator interface for logical conjunction (`and`). |
| [`BitAnd`](#bitand) | Interface | Operator interface for bitwise AND (`band`). |
| [`BitNot`](#bitnot) | Interface | Operator interface for bitwise NOT (`bnot`). |
| [`BitOr`](#bitor) | Interface | Operator interface for bitwise OR (`bor`). |
| [`BitXor`](#bitxor) | Interface | Operator interface for bitwise XOR (`bxor`). |
| [`Div`](#div) | Interface | Operator interface for binary division (`/`). |
| [`Eq`](#eq) | Interface | Operator interface for equality comparison (`==`, `!=`). |
| [`Index`](#index) | Interface | Subscript indexing interface (`x[i]`) with `getChecked` (`with [/ctrl/Reject]`) and defaulted trapping `get`. |
| [`Mul`](#mul) | Interface | Operator interface for binary multiplication (`*`). |
| [`Neg`](#neg) | Interface | Operator interface for unary negation (`-x`). |
| [`Not`](#not) | Interface | Operator interface for logical negation (`not`). |
| [`Or`](#or) | Interface | Operator interface for logical disjunction (`or`). |
| [`Ord`](#ord) | Interface | Operator interface for ordering comparison (`<`, `<=`, `>`, `>=`). |
| [`Pow`](#pow) | Interface | Operator interface for exponentiation (`^`). |
| [`Rem`](#rem) | Interface | Operator interface for remainder (`%`). |
| [`Shl`](#shl) | Interface | Operator interface for trapping left shift (`bshl`). |
| [`Shr`](#shr) | Interface | Operator interface for trapping right shift (`bshr`). |
| [`Sub`](#sub) | Interface | Operator interface for binary subtraction (`-`). |
| [`deriveEq`](#deriveeq) | Function | Compile-time deriver for `/ops/Eq` supporting structs, tagged unions, and newtypes. |
| [`deriveOrd`](#deriveord) | Function | Compile-time deriver for `/ops/Ord` supporting structs, tagged unions, and newtypes. Requires `/ops/Eq T` in scope (derive `/ops/Eq` before `/ops/Ord`). |
| [`swizzle`](#swizzle) | Function | Universal compile-time-directed swizzle, permutation, duplication, and projection over vectors (`vec N T`), fixed arrays (`array N T`), structs, tuples, newtypes, pointers, compile-time `Table`s, and compile-time `Pack`s. |

## Interfaces

### `Abs`

```tess
Abs = interface Type
```

Operator interface for absolute value.

**Members**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `Result` | `Type` |  |
| `abs` | `fun Self -> Self.Result` | Returns the absolute value of `a`. |

### `Add`

```tess
Add = interface Type
```

Operator interface for binary addition (`+`).

**Members**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `Result` | `Type` |  |
| `add` | `fun Self, Self -> Self.Result` | Adds `a` and `b`. |

### `And`

```tess
And = interface Type
```

Operator interface for logical conjunction (`and`).

**Members**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `Result` | `Type` |  |
| `land` | `fun Self, Self -> Self.Result` | Computes the logical conjunction of `a` and `b`. |

### `BitAnd`

```tess
BitAnd = interface Type
```

Operator interface for bitwise AND (`band`).

**Members**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `Result` | `Type` |  |
| `bitAnd` | `fun Self, Self -> Self.Result` | Computes the bitwise AND of `a` and `b`. |

### `BitNot`

```tess
BitNot = interface Type
```

Operator interface for bitwise NOT (`bnot`).

**Members**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `Result` | `Type` |  |
| `bitNot` | `fun Self -> Self.Result` | Computes the bitwise NOT of `a`. |

### `BitOr`

```tess
BitOr = interface Type
```

Operator interface for bitwise OR (`bor`).

**Members**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `Result` | `Type` |  |
| `bitOr` | `fun Self, Self -> Self.Result` | Computes the bitwise OR of `a` and `b`. |

### `BitXor`

```tess
BitXor = interface Type
```

Operator interface for bitwise XOR (`bxor`).

**Members**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `Result` | `Type` |  |
| `bitXor` | `fun Self, Self -> Self.Result` | Computes the bitwise XOR of `a` and `b`. |

### `Div`

```tess
Div = interface Type
```

Operator interface for binary division (`/`).

**Members**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `Result` | `Type` |  |
| `div` | `fun Self, Self -> Self.Result` | Divides `a` by `b`. |

### `Eq`

```tess
Eq = interface Type
```

Operator interface for equality comparison (`==`, `!=`).

**Members**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `Result` | `Type` |  |
| `Effects` | `Row` | Optional effect row permitted by this operator implementation. |
| `eq` | `fun Self, Self -> Self.Result with [...Self.Effects]` | Returns `true` when `a` and `b` are equal. |
| `ne` | `fun Self, Self -> Self.Result with [...Self.Effects]` | Returns `true` when `a` and `b` are not equal. |

### `Index`

```tess
Index = interface Type, Type
```

Subscript indexing interface (`x[i]`) with `getChecked` (`with [/ctrl/Reject]`) and defaulted trapping `get`.

**Members**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `Result` | `Type` |  |
| `Effects` | `Row` | Optional effect row permitted by this operator implementation. |
| `getChecked` | `fun Self, Idx -> Self.Result with [/ctrl/Reject, ...Self.Effects]` | Checked subscript indexing unwinding with `/ctrl/Reject` when out of bounds. |
| `get` | `fun Self, Idx -> Self.Result with [...Self.Effects]` | Unchecked subscript indexing trapping when `getChecked` unwinds. |

### `Mul`

```tess
Mul = interface Type
```

Operator interface for binary multiplication (`*`).

**Members**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `Result` | `Type` |  |
| `mul` | `fun Self, Self -> Self.Result` | Multiplies `a` and `b`. |

### `Neg`

```tess
Neg = interface Type
```

Operator interface for unary negation (`-x`).

**Members**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `Result` | `Type` |  |
| `neg` | `fun Self -> Self.Result` | Negates `a`. |

### `Not`

```tess
Not = interface Type
```

Operator interface for logical negation (`not`).

**Members**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `Result` | `Type` |  |
| `lnot` | `fun Self -> Self.Result` | Computes the logical negation of `a`. |

### `Or`

```tess
Or = interface Type
```

Operator interface for logical disjunction (`or`).

**Members**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `Result` | `Type` |  |
| `lor` | `fun Self, Self -> Self.Result` | Computes the logical disjunction of `a` and `b`. |

### `Ord`

```tess
Ord = interface Type
```

Operator interface for ordering comparison (`<`, `<=`, `>`, `>=`).

**Members**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `Effects` | `Row` | Optional effect row permitted by this operator implementation. |
| `lt` | `fun Self, Self -> (Eq Self).Result with [...Self.Effects]` | Returns `true` when `a` is strictly less than `b`. |
| `gt` | `fun Self, Self -> (Eq Self).Result with [...Self.Effects]` | Returns `true` when `a` is strictly greater than `b`. |
| `le` | `fun Self, Self -> (Eq Self).Result with [...Self.Effects, ...(Eq Self).Effects]` | Returns `true` when `a` is less than or equal to `b`. |
| `ge` | `fun Self, Self -> (Eq Self).Result with [...Self.Effects, ...(Eq Self).Effects]` | Returns `true` when `a` is greater than or equal to `b`. |

### `Pow`

```tess
Pow = interface Type
```

Operator interface for exponentiation (`^`).

**Members**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `Result` | `Type` |  |
| `pow` | `fun Self, Self -> Self.Result` | Raises `a` to the power `b`. |

### `Rem`

```tess
Rem = interface Type
```

Operator interface for remainder (`%`).

**Members**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `Result` | `Type` |  |
| `rem` | `fun Self, Self -> Self.Result` | Computes the remainder of `a` divided by `b`. |

### `Shl`

```tess
Shl = interface Type
```

Operator interface for trapping left shift (`bshl`).

**Members**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `Result` | `Type` |  |
| `shl` | `fun Self, Self -> Self.Result` | Shifts `a` left by `b`. |

### `Shr`

```tess
Shr = interface Type
```

Operator interface for trapping right shift (`bshr`).

**Members**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `Result` | `Type` |  |
| `shr` | `fun Self, Self -> Self.Result` | Shifts `a` right by `b`. |

### `Sub`

```tess
Sub = interface Type
```

Operator interface for binary subtraction (`-`).

**Members**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `Result` | `Type` |  |
| `sub` | `fun Self, Self -> Self.Result` | Subtracts `b` from `a`. |

## Functions

### `deriveEq`

```tess
deriveEq : fun T: Type -> Eq T
```

Compile-time deriver for `/ops/Eq` supporting structs, tagged unions, and newtypes.

### `deriveOrd`

```tess
deriveOrd : fun T: Type -> Ord T
```

Compile-time deriver for `/ops/Ord` supporting structs, tagged unions, and newtypes.
Requires `/ops/Eq T` in scope (derive `/ops/Eq` before `/ops/Ord`).

### `swizzle`

```tess
swizzle : fun $T: Type, x: T, erase $S: Type, erase sel: S -> SwizzleType T S sel
    with [validSwizzle T S sel, ...(swizzleEffects T)]
```

Universal compile-time-directed swizzle, permutation, duplication, and projection over
vectors (`vec N T`), fixed arrays (`array N T`), structs, tuples, newtypes, pointers,
compile-time `Table`s, and compile-time `Pack`s.

Accepts a compile-time selector passed inline or by name:
- List / `Pack` of indices or `.x`/`.y`/`.z`/`.w` / `.r`/`.g`/`.b`/`.a` / `.u`/`.v` / field
  names (e.g. `/ops/swizzle v [.x, .x, .y, .y]`, `/ops/swizzle pt ['z, 'x]`).
- Key-remapping `Table` (e.g. `/ops/swizzle pt { .u = .x, .v = .z }`).
- Closed `Row` projection (e.g. `/ops/swizzle tbl cols`).


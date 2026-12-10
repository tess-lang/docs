# Module `/ops`

Standard compile-time derivers for `/ops/Eq` and `/ops/Ord`.
Invoked inside `newtype ... with` via `/ops/Eq.derive Self` / `/ops/Ord.derive Self`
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

## Interfaces

### `Abs`

```tess
Abs = interface Type
```

Operator interface for absolute value.

**Members**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `Result` | `Type` | Output type produced by this operator. |
| `abs` | `fun Self -> Self.Result` | Return the absolute value. |

### `Add`

```tess
Add = interface Type
```

Operator interface for binary addition (`+`).

**Members**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `Result` | `Type` | Output type produced by this operator. |
| `add` | `fun Self, Self -> Self.Result` | Compute the sum `a + b`. |

### `And`

```tess
And = interface Type
```

Operator interface for logical conjunction (`and`).

**Members**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `Result` | `Type` | Output type produced by this operator. |
| `land` | `fun Self, Self -> Self.Result` | Compute logical conjunction (`and`). |

### `BitAnd`

```tess
BitAnd = interface Type
```

Operator interface for bitwise AND (`band`).

**Members**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `Result` | `Type` | Output type produced by this operator. |
| `bitAnd` | `fun Self, Self -> Self.Result` | Compute bitwise AND (`band`). |

### `BitNot`

```tess
BitNot = interface Type
```

Operator interface for bitwise NOT (`bnot`).

**Members**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `Result` | `Type` | Output type produced by this operator. |
| `bitNot` | `fun Self -> Self.Result` | Compute bitwise complement (`bnot`). |

### `BitOr`

```tess
BitOr = interface Type
```

Operator interface for bitwise OR (`bor`).

**Members**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `Result` | `Type` | Output type produced by this operator. |
| `bitOr` | `fun Self, Self -> Self.Result` | Compute bitwise OR (`bor`). |

### `BitXor`

```tess
BitXor = interface Type
```

Operator interface for bitwise XOR (`bxor`).

**Members**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `Result` | `Type` | Output type produced by this operator. |
| `bitXor` | `fun Self, Self -> Self.Result` | Compute bitwise XOR (`bxor`). |

### `Div`

```tess
Div = interface Type
```

Operator interface for binary division (`/`).

**Members**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `Result` | `Type` | Output type produced by this operator. |
| `div` | `fun Self, Self -> Self.Result` | Compute the quotient `a / b`. |

### `Eq`

```tess
Eq = interface Type
```

Operator interface for equality comparison (`==`, `!=`).

**Members**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `Result` | `Type` | Output type produced by this operator. |
| `Effects` | `Row` | Optional effect row permitted by this operator implementation. |
| `eq` | `fun Self, Self -> Self.Result with [...Self.Effects]` | Return `true` when two values are equal (`==`). |
| `ne` | `fun Self, Self -> Self.Result with [...Self.Effects]` | Return `true` when two values are not equal (`!=`). |

### `Index`

```tess
Index = interface Type, Type
```

Subscript indexing interface (`x[i]`) with `getChecked` (`with [/ctrl/Reject]`) and defaulted trapping `get`.

**Members**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `Result` | `Type` | Output type produced by this operator. |
| `Effects` | `Row` | Optional effect row permitted by this operator implementation. |
| `getChecked` | `fun Self, Idx -> Self.Result with [/ctrl/Reject, ...Self.Effects]` | Bounds-checked indexing operation (`x[i]`), rejecting out-of-range indices via `/ctrl/Reject`. |
| `get` | `fun Self, Idx -> Self.Result with [...Self.Effects]` | Direct indexing operation (`x[i]`). |

### `Mul`

```tess
Mul = interface Type
```

Operator interface for binary multiplication (`*`).

**Members**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `Result` | `Type` | Output type produced by this operator. |
| `mul` | `fun Self, Self -> Self.Result` | Compute the product `a * b`. |

### `Neg`

```tess
Neg = interface Type
```

Operator interface for unary negation (`-x`).

**Members**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `Result` | `Type` | Output type produced by this operator. |
| `neg` | `fun Self -> Self.Result` | Compute the arithmetic negation `-a`. |

### `Not`

```tess
Not = interface Type
```

Operator interface for logical negation (`not`).

**Members**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `Result` | `Type` | Output type produced by this operator. |
| `lnot` | `fun Self -> Self.Result` | Compute logical negation (`not`). |

### `Or`

```tess
Or = interface Type
```

Operator interface for logical disjunction (`or`).

**Members**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `Result` | `Type` | Output type produced by this operator. |
| `lor` | `fun Self, Self -> Self.Result` | Compute logical disjunction (`or`). |

### `Ord`

```tess
Ord = interface Type
```

Operator interface for ordering comparison (`<`, `<=`, `>`, `>=`).

**Members**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `Effects` | `Row` | Optional effect row permitted by this operator implementation. |
| `lt` | `fun Self, Self -> (/ops/Eq Self).Result with [...Self.Effects]` | Return `true` when the left operand is strictly less than the right (`<`). |
| `gt` | `fun Self, Self -> (/ops/Eq Self).Result with [...Self.Effects]` | Return `true` when the left operand is strictly greater than the right (`>`). |
| `le` | `fun Self, Self -> (/ops/Eq Self).Result with [...Self.Effects, ...(/ops/Eq Self).Effects]` | Return `true` when the left operand is less than or equal to the right (`<=`). |
| `ge` | `fun Self, Self -> (/ops/Eq Self).Result with [...Self.Effects, ...(/ops/Eq Self).Effects]` | Return `true` when the left operand is greater than or equal to the right (`>=`). |

### `Pow`

```tess
Pow = interface Type
```

Operator interface for exponentiation (`^`).

**Members**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `Result` | `Type` | Output type produced by this operator. |
| `pow` | `fun Self, Self -> Self.Result` | Raise the left operand to the power of the right operand (`**`). |

### `Rem`

```tess
Rem = interface Type
```

Operator interface for remainder (`%`).

**Members**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `Result` | `Type` | Output type produced by this operator. |
| `rem` | `fun Self, Self -> Self.Result` | Compute the remainder `a % b`. |

### `Shl`

```tess
Shl = interface Type
```

Operator interface for trapping left shift (`bshl`).

**Members**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `Result` | `Type` | Output type produced by this operator. |
| `shl` | `fun Self, Self -> Self.Result` | Compute bitwise left shift (`bshl`). |

### `Shr`

```tess
Shr = interface Type
```

Operator interface for trapping right shift (`bshr`).

**Members**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `Result` | `Type` | Output type produced by this operator. |
| `shr` | `fun Self, Self -> Self.Result` | Compute bitwise right shift (`bshr`). |

### `Sub`

```tess
Sub = interface Type
```

Operator interface for binary subtraction (`-`).

**Members**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `Result` | `Type` | Output type produced by this operator. |
| `sub` | `fun Self, Self -> Self.Result` | Compute the difference `a - b`. |

## Functions

### `deriveEq`

```tess
deriveEq : fun T: Type -> /ops/Eq T
```

Compile-time deriver for `/ops/Eq` supporting structs, tagged unions, and newtypes.

### `deriveOrd`

```tess
deriveOrd : fun T: Type -> /ops/Ord T
```

Compile-time deriver for `/ops/Ord` supporting structs, tagged unions, and newtypes.
Requires `/ops/Eq T` in scope (derive `/ops/Eq` before `/ops/Ord`).


# Lexical Prelude

Bindings automatically in scope in every Tess module without an import path.

| Name | Kind / Signature | Description |
| --- | --- | --- |
| `Type` | `Type` | Universe of Tess types. |
| `Symbol` | `Type` | Compile-time interned symbol literal (e.g. `'Tag`). |
| `Enumerant` | `Type` | Compile-time enumerant literal (e.g. `.foo`). |
| `Region` | `Type` | Memory region identifier used to track pointer lifetimes and Read/Write effects. |
| `Place` | `fun Region, Type -> Type` | Compile-time handle to a mutable runtime storage place in region `R` holding type `T` (`Place R T`). |
| `Range` | `fun Type -> Type` | Value-level range `{ .lo: T, .hi: T }` produced by `lo ..< hi` or `lo ..= hi` (`Range T`). |
| `Effect` | `Type` | Kind of algebraic effects that can appear in a `with [...]` row. |
| `Constraint` | `Type` | Kind of interface constraints resolved by instance search. |
| `Interface` | `Type` | Kind of interface definitions. |
| `Instance` | `Type` | Kind of interface instance implementations. |
| `Handler` | `Type` | Kind of effect handlers used in `where` blocks. |
| `Attr` | `Type` | Type layout or representation attribute (e.g. `/attr/align`, `/attr/tagged`). |
| `Row` | `Type` | Unordered row of effects, constraints, or attributes (`[...]`). |
| `Table` | `Type` | Compile-time key-value table (`{ ... }`). |
| `Pack` | `Type` | Compile-time ordered positional pack (`[...]`). |
| `Module` | `Type` | First-class handle to a Tess module or intrinsic namespace. |
| `Layout` | `Type` | Compile-time size and alignment layout descriptor. |
| `Alignment` | `Type` | Power-of-two byte alignment value. |
| `Source` | `Type` | Compile-time source file handle. |
| `Diagnostic` | `Type` | Compile-time diagnostic message value. |
| `Bool` | `Type` | Boolean type (`true` or `false`). |
| `Never` | `Type` | Uninhabited bottom type for diverging computations (e.g. `unwind`, `return`, `trap`). |
| `Opaque` | `Type` | Unsized opaque pointee type (valid only behind `ptr`, e.g. `ptr 'C Opaque` or `newtype Opaque`). |
| `Any` | `Type` | Top type inhabited by any compile-time value. |
| `U8` | `Type` | 8-bit unsigned integer (`0..=255`). |
| `U16` | `Type` | 16-bit unsigned integer. |
| `U32` | `Type` | 32-bit unsigned integer. |
| `U64` | `Type` | 64-bit unsigned integer. |
| `U128` | `Type` | 128-bit unsigned integer. |
| `U256` | `Type` | 256-bit unsigned integer. |
| `I8` | `Type` | 8-bit signed two's-complement integer (`-128..=127`). |
| `I16` | `Type` | 16-bit signed two's-complement integer. |
| `I32` | `Type` | 32-bit signed two's-complement integer. |
| `I64` | `Type` | 64-bit signed two's-complement integer. |
| `I128` | `Type` | 128-bit signed two's-complement integer. |
| `I256` | `Type` | 256-bit signed two's-complement integer. |
| `USize` | `Type` | Target pointer-sized unsigned integer. |
| `ISize` | `Type` | Target pointer-sized signed integer. |
| `F16` | `Type` | 16-bit IEEE 754 binary floating-point number. |
| `F32` | `Type` | 32-bit IEEE 754 binary floating-point number. |
| `F64` | `Type` | 64-bit IEEE 754 binary floating-point number. |
| `F128` | `Type` | 128-bit IEEE 754 binary floating-point number. |
| `Nat` | `Type` | Non-negative compile-time integer range (`0..=max`). |
| `Int` | `Type` | Arbitrary-range compile-time signed integer. |
| `Float` | `Type` | Compile-time floating-point number. |
| `Selection` | `Type` | Built-in indexing and slicing constraint interface (`Selection R T S`). |

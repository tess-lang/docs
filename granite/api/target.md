# Module `/granite/target`

Target architectures, operating systems, calling conventions, and scalar/aggregate ABI types.

| Item | Kind | Summary |
| --- | --- | --- |
| [`AbiKind`](#abikind) | Type | ABI passing extension/qualifier for scalar or aggregate function parameters and returns. |
| [`AbiParam`](#abiparam) | Type | ABI signature descriptor for a single function parameter or return value. |
| [`AggField`](#aggfield) | Type | Flattened field descriptor inside an `AggLayout` used by SysV/Win64/AAPCS64 ABI classifiers. |
| [`AggLayout`](#agglayout) | Type | Aggregate layout metadata for by-value struct/array ABI passing and returning. |
| [`Arch`](#arch) | Type | Target CPU architecture. |
| [`CallConv`](#callconv) | Type | Function calling convention. |
| [`CodeModel`](#codemodel) | Type | Code model / relocation mode. |
| [`DebugInfoLevel`](#debuginfolevel) | Type | Granularity of native debug and stack-trace metadata emitted by the backend. |
| [`ObjFormat`](#objformat) | Type | Object file format inferred from target OS. |
| [`Os`](#os) | Type | Target operating system and object/ABI platform. |
| [`Target`](#target) | Type | Complete native compilation target specification. |
| [`Type`](#type) | Type | Target-independent SSA value type. |
| [`callConvName`](#callconvname) | Function | Returns the canonical text spelling of `cc`. |
| [`defaultCallConv`](#defaultcallconv) | Function | Returns the default platform C ABI calling convention for `t`. |
| [`hasLeadingUnderscore`](#hasleadingunderscore) | Function | Returns `true` when C symbols carry a leading underscore on `t` (Darwin Mach-O). |
| [`isFloat`](#isfloat) | Function | Returns `true` for IEEE-754 scalar float types (`f32`, `f64`). |
| [`isInt`](#isint) | Function | Returns `true` for integer scalar types (`i8`, `i16`, `i32`, `i64`). |
| [`isIntOrPtr`](#isintorptr) | Function | Returns `true` for integer or pointer scalar types (`i8..i64`, `ptr`). |
| [`isPic`](#ispic) | Function | Returns `true` when `t` targets position-independent code (always true on macOS and PIC Linux). |
| [`isValidTarget`](#isvalidtarget) | Function | Returns `true` when `(arch, os)` is a supported Tier-1 target combination. |
| [`objFormat`](#objformat-1) | Function | Returns the canonical object file format for `t`. |
| [`parseCallConv`](#parsecallconv) | Function | Parses a `CallConv` from its canonical text spelling. |
| [`parseTypeName`](#parsetypename) | Function | Parses a scalar SSA `Type` from its canonical text spelling. |
| [`typeBitWidth`](#typebitwidth) | Function | Returns the bit width of a scalar SSA `Type` on 64-bit targets (`0` for `.void_ty`). |
| [`typeByteSize`](#typebytesize) | Function | Returns the byte size of a scalar SSA `Type` on 64-bit targets (`0` for `.void_ty`). |
| [`typeName`](#typename) | Function | Returns the canonical text spelling of `ty` (e.g. `"i64"`, `"f32"`, `"ptr"`). |

## Types

### `AbiKind`

```tess
AbiKind = AbiKind
```

ABI passing extension/qualifier for scalar or aggregate function parameters and returns.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.scalar` | `0` |  |
| `.sext` | `1` |  |
| `.zext` | `2` |  |
| `.by_val` | `3` |  |
| `.sret` | `4` |  |

### `AbiParam`

```tess
AbiParam = AbiParam
```

ABI signature descriptor for a single function parameter or return value.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.ty` | `Type` |  |
| `.kind` | `AbiKind` |  |
| `.agg_id` | `U32` |  |

### `AggField`

```tess
AggField = AggField
```

Flattened field descriptor inside an `AggLayout` used by SysV/Win64/AAPCS64 ABI classifiers.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.byte_off` | `U32` |  |
| `.ty` | `Type` |  |

### `AggLayout`

```tess
AggLayout = AggLayout
```

Aggregate layout metadata for by-value struct/array ABI passing and returning.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.size` | `U32` |  |
| `.align` | `U32` |  |
| `.fields_start` | `U32` |  |
| `.fields_len` | `U32` |  |

### `Arch`

```tess
Arch = Arch
```

Target CPU architecture.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.x86_64` | `0` |  |
| `.aarch64` | `1` |  |

### `CallConv`

```tess
CallConv = CallConv
```

Function calling convention.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.sysv_x64` | `0` |  |
| `.win64` | `1` |  |
| `.aapcs64` | `2` |  |
| `.darwin_aapcs64` | `3` |  |
| `.tess_fast` | `4` |  |

### `CodeModel`

```tess
CodeModel = CodeModel
```

Code model / relocation mode.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.small` | `0` |  |
| `.pic` | `1` |  |

### `DebugInfoLevel`

```tess
DebugInfoLevel = DebugInfoLevel
```

Granularity of native debug and stack-trace metadata emitted by the backend.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.none` | `0` |  |
| `.line` | `1` |  |
| `.full` | `2` |  |

### `ObjFormat`

```tess
ObjFormat = ObjFormat
```

Object file format inferred from target OS.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.elf` | `0` |  |
| `.macho` | `1` |  |
| `.coff` | `2` |  |

### `Os`

```tess
Os = Os
```

Target operating system and object/ABI platform.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.linux` | `0` |  |
| `.macos` | `1` |  |
| `.windows` | `2` |  |

### `Target`

```tess
Target = Target
```

Complete native compilation target specification.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.arch` | `Arch` |  |
| `.os` | `Os` |  |
| `.code_model` | `CodeModel` |  |

### `Type`

```tess
Type = Type
```

Target-independent SSA value type.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.void_ty` | `0` |  |
| `.i8` | `1` |  |
| `.i16` | `2` |  |
| `.i32` | `3` |  |
| `.i64` | `4` |  |
| `.f32` | `5` |  |
| `.f64` | `6` |  |
| `.ptr` | `7` |  |
| `.v128` | `8` |  |

## Functions

### `callConvName`

```tess
callConvName : fun cc: CallConv -> str 'Constant
```

Returns the canonical text spelling of `cc`.

### `defaultCallConv`

```tess
defaultCallConv : fun t: Target -> CallConv
```

Returns the default platform C ABI calling convention for `t`.

### `hasLeadingUnderscore`

```tess
hasLeadingUnderscore : fun t: Target -> Bool
```

Returns `true` when C symbols carry a leading underscore on `t` (Darwin Mach-O).

### `isFloat`

```tess
isFloat : fun ty: Type -> Bool
```

Returns `true` for IEEE-754 scalar float types (`f32`, `f64`).

### `isInt`

```tess
isInt : fun ty: Type -> Bool
```

Returns `true` for integer scalar types (`i8`, `i16`, `i32`, `i64`).

### `isIntOrPtr`

```tess
isIntOrPtr : fun ty: Type -> Bool
```

Returns `true` for integer or pointer scalar types (`i8..i64`, `ptr`).

### `isPic`

```tess
isPic : fun t: Target -> Bool
```

Returns `true` when `t` targets position-independent code (always true on macOS and PIC Linux).

### `isValidTarget`

```tess
isValidTarget : fun t: Target -> Bool
```

Returns `true` when `(arch, os)` is a supported Tier-1 target combination.

### `objFormat`

```tess
objFormat : fun t: Target -> ObjFormat
```

Returns the canonical object file format for `t`.

### `parseCallConv`

```tess
parseCallConv : fun $Rs: Region, s: str Rs -> opt CallConv with [/mem/Read Rs]
```

Parses a `CallConv` from its canonical text spelling.

### `parseTypeName`

```tess
parseTypeName : fun $Rs: Region, s: str Rs -> opt Type with [/mem/Read Rs]
```

Parses a scalar SSA `Type` from its canonical text spelling.

### `typeBitWidth`

```tess
typeBitWidth : fun ty: Type -> U32
```

Returns the bit width of a scalar SSA `Type` on 64-bit targets (`0` for `.void_ty`).

### `typeByteSize`

```tess
typeByteSize : fun ty: Type -> U32
```

Returns the byte size of a scalar SSA `Type` on 64-bit targets (`0` for `.void_ty`).

### `typeName`

```tess
typeName : fun ty: Type -> str 'Constant
```

Returns the canonical text spelling of `ty` (e.g. `"i64"`, `"f32"`, `"ptr"`).


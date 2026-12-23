# Module `/comptime`

Compile-time type constructors (`bitInt`, `bitFloat`, `rangeInt`, `rangeFloat`).

| Item | Kind | Summary |
| --- | --- | --- |
| [`SourceLoc`](#sourceloc) | Type | Compile-time source location descriptor (`file`, `module`, `fn_name`, `line`, `column`, `byte_offset`). |
| [`bitFloat`](#bitfloat) | Type | Constructs an IEEE 754 binary floating-point type with bit width `16`, `32`, `64`, or `128`. |
| [`bitInt`](#bitint) | Type | Constructs a fixed-width integer type with the given signedness and bit width (`1..=256`). |
| [`compileError`](#compileerror) | Function | Emits a compile-time error diagnostic with message `msg` when reached during compile-time evaluation or reachable code generation. |
| [`embedAsset`](#embedasset) | Constant | Compiles a pure data file (`*.data.tess`/`*.asset.tess`) into a zero-copy `'Constant` value (`ptr 'Constant T`) or embeds a `.tesspack` bundle as `/asset/PackView 'Constant`. |
| [`embedFile`](#embedfile) | Constant | Embeds the raw bytes of a file at compile time (path resolved relative to the current source file) as `ptr 'Constant (array N [/attr/sentinel 0] U8)`. |
| [`enableDl`](#enabledl) | Constant | True when OS dynamic library loading (`dlopen`/`LoadLibraryA`) is enabled. |
| [`enableFibers`](#enablefibers) | Constant | True when native WasmFX one-shot fibers are enabled. |
| [`noLibc`](#nolibc) | Constant | True when compiling in freestanding `--libc=none` mode. |
| [`rangeFloat`](#rangefloat) | Type | Constructs a bounded floating-point range type `lo ..= hi` (normalizes to `Never` when `lo > hi`; rejects `NaN` bounds). |
| [`rangeInt`](#rangeint) | Type | Constructs a bounded integer range type `lo ..= hi` (normalizes to `Never` when `lo > hi`). |
| [`srcLoc`](#srcloc) | Function | Returns the compile-time `SourceLoc` of the call site (also synthesized automatically for any `infer loc: /comptime/SourceLoc` parameter). |
| [`targetArch`](#targetarch) | Constant | Compile-time target architecture (`.x86_64`, `.aarch64`, `.wasm32`, `.spirv32`, or `.spirv64`). |
| [`targetOs`](#targetos) | Constant | Compile-time target OS (`.linux`, `.macos`, `.windows`, `.wasi`, or `.freestanding`). |

## Types

### `SourceLoc`

```tess
SourceLoc = struct { .file: str 'Constant, .module: str 'Constant, .fn_name: str 'Constant, .line: U32, .column: U32, .byte_offset: U32 }
```

Compile-time source location descriptor (`file`, `module`, `fn_name`, `line`, `column`, `byte_offset`).

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.file` | `str 'Constant` | Source file path where the call site appears. |
| `.module` | `str 'Constant` | Module path containing the call site. |
| `.fn_name` | `str 'Constant` | Enclosing function name (empty at module top level). |
| `.line` | `U32` | 1-based line number of the call site. |
| `.column` | `U32` | 1-based byte column of the call site. |
| `.byte_offset` | `U32` | 0-based byte offset of the call site within the source file. |

### `bitFloat`

```tess
bitFloat : fun erase Nat -> Type
```

Constructs an IEEE 754 binary floating-point type with bit width `16`, `32`, `64`, or `128`.

### `bitInt`

```tess
bitInt : fun erase Bool, erase Nat -> Type
```

Constructs a fixed-width integer type with the given signedness and bit width (`1..=256`).

### `rangeFloat`

```tess
rangeFloat : fun erase Float, erase Float -> Type
```

Constructs a bounded floating-point range type `lo ..= hi` (normalizes to `Never` when `lo > hi`; rejects `NaN` bounds).

### `rangeInt`

```tess
rangeInt : fun erase Int, erase Int -> Type
```

Constructs a bounded integer range type `lo ..= hi` (normalizes to `Never` when `lo > hi`).

## Constants

### `embedAsset`

```tess
embedAsset : Any
```

Compiles a pure data file (`*.data.tess`/`*.asset.tess`) into a zero-copy `'Constant` value (`ptr 'Constant T`) or embeds a `.tesspack` bundle as `/asset/PackView 'Constant`.

### `embedFile`

```tess
embedFile : Any
```

Embeds the raw bytes of a file at compile time (path resolved relative to the current source file) as `ptr 'Constant (array N [/attr/sentinel 0] U8)`.

### `enableDl`

```tess
enableDl : Bool
```

True when OS dynamic library loading (`dlopen`/`LoadLibraryA`) is enabled.

### `enableFibers`

```tess
enableFibers : Bool
```

True when native WasmFX one-shot fibers are enabled.

### `noLibc`

```tess
noLibc : Bool
```

True when compiling in freestanding `--libc=none` mode.

### `targetArch`

```tess
targetArch : enum { .x86_64, .aarch64, .wasm32, .spirv32, .spirv64 }
```

Compile-time target architecture (`.x86_64`, `.aarch64`, `.wasm32`, `.spirv32`, or `.spirv64`).

### `targetOs`

```tess
targetOs : enum { .linux, .macos, .windows, .wasi, .freestanding }
```

Compile-time target OS (`.linux`, `.macos`, `.windows`, `.wasi`, or `.freestanding`).

## Functions

### `compileError`

```tess
compileError : fun erase msg: str 'Constant -> Never
```

Emits a compile-time error diagnostic with message `msg` when reached during compile-time evaluation or reachable code generation.

### `srcLoc`

```tess
srcLoc : fun
    $a: struct { .file: str 'Constant, .module: str 'Constant, .fn_name: str 'Constant, .line: U32, .column: U32, .byte_offset: U32 }
-> struct { .file: str 'Constant, .module: str 'Constant, .fn_name: str 'Constant, .line: U32, .column: U32, .byte_offset: U32 }
```

Returns the compile-time `SourceLoc` of the call site (also synthesized automatically for any `infer loc: /comptime/SourceLoc` parameter).


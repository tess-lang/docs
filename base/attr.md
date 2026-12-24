# Module `/attr`

Compile-time type, layout, alignment, and representation attributes.

| Item | Kind | Summary |
| --- | --- | --- |
| [`abi`](#abi) | Function | Declares an external Wasm/host boundary ABI capability namespace on an `effect`. |
| [`align`](#align) | Function | Sets explicit byte alignment on a type, field, or pointer. |
| [`backing`](#backing) | Function | Sets the underlying integer backing type for an `enum` or bitpacked `struct`. |
| [`binding`](#binding) | Function | Assigns a SPIR-V descriptor `set` and `binding` index to a GPU buffer or uniform global. |
| [`bitSize`](#bitsize) | Function | Specifies an exact bit width for a bitpacked field. |
| [`bitpacked`](#bitpacked) | Constant | Packs struct fields tightly at bit granularity without padding. |
| [`builtin`](#builtin) | Function | Binds an `'Input` or `'Output` global to a SPIR-V `BuiltIn` variable (e.g. `.position`, `.fragCoord`). |
| [`flat`](#flat) | Constant | Marks an `'Input` or `'Output` stage interface global or field with `Flat` (no interpolation) decoration. |
| [`host`](#host) | Function | Places a bitpacked field at a specific bit offset within a host storage unit. |
| [`location`](#location) | Function | Assigns a SPIR-V stage interface `Location` index to an `'Input` or `'Output` global. |
| [`maxPages`](#maxpages) | Function | Sets the maximum Wasm memory size (in 64 KiB pages) for an `external` imported `Region`. |
| [`minPages`](#minpages) | Function | Sets the minimum initial Wasm memory size (in 64 KiB pages) for an `external` imported `Region`. |
| [`naked`](#naked) | Constant | Marks a function as naked (zero prologue/epilogue; body must be a single `/unsafe/asm` block). |
| [`noPerspective`](#noperspective) | Constant | Marks an `'Input` or `'Output` stage interface global or field with `NoPerspective` (linear screen-space) interpolation. |
| [`scalar`](#scalar) | Constant | Enforces Vulkan `VK_EXT_scalar_block_layout` scalar alignment rules on a `struct`. |
| [`sentinel`](#sentinel) | Function | Marks a slice or buffer as terminated by a sentinel element value. |
| [`stage`](#stage) | Function | Marks a function as a GPU shader entry point (`.vertex`, `.fragment`, or `.compute`). |
| [`std140`](#std140) | Constant | Enforces Vulkan/GLSL `std140` uniform block layout rules on a `struct`. |
| [`std430`](#std430) | Constant | Enforces Vulkan/GLSL `std430` storage buffer layout rules on a `struct`. |
| [`tag`](#tag) | Function | Attaches an explicit enum tag type to a `union` type. |
| [`tagged`](#tagged) | Constant | Attaches an automatically generated discriminant tag to a `union` type. |
| [`target`](#target) | Function | Selects the SPIR-V compilation target (`.spirv32` or `.spirv64`) for an inline `shader` block. |
| [`threadLocal`](#threadlocal) | Constant | Places a `shared` mutable global in thread-local storage (`.tdata`/`.tbss`, Mach-O `__thread_vars`, or COFF `.tls$`). |
| [`variadic`](#variadic) | Function | Marks an `external "c"` function as C variadic with `N` fixed leading parameters. |
| [`workgroupSize`](#workgroupsize) | Function | Specifies the compute shader workgroup dimensions `(X, Y, Z)`. |

## Constants

### `bitpacked`

```tess
bitpacked : Attr
```

Packs struct fields tightly at bit granularity without padding.

### `flat`

```tess
flat : Attr
```

Marks an `'Input` or `'Output` stage interface global or field with `Flat` (no interpolation) decoration.

### `naked`

```tess
naked : Attr
```

Marks a function as naked (zero prologue/epilogue; body must be a single `/unsafe/asm` block).

### `noPerspective`

```tess
noPerspective : Attr
```

Marks an `'Input` or `'Output` stage interface global or field with `NoPerspective` (linear screen-space) interpolation.

### `scalar`

```tess
scalar : Attr
```

Enforces Vulkan `VK_EXT_scalar_block_layout` scalar alignment rules on a `struct`.

### `std140`

```tess
std140 : Attr
```

Enforces Vulkan/GLSL `std140` uniform block layout rules on a `struct`.

### `std430`

```tess
std430 : Attr
```

Enforces Vulkan/GLSL `std430` storage buffer layout rules on a `struct`.

### `tagged`

```tess
tagged : Attr
```

Attaches an automatically generated discriminant tag to a `union` type.

### `threadLocal`

```tess
threadLocal : Attr
```

Places a `shared` mutable global in thread-local storage (`.tdata`/`.tbss`, Mach-O `__thread_vars`, or COFF `.tls$`).

## Functions

### `abi`

```tess
abi : fun erase str 'Constant -> Attr
```

Declares an external Wasm/host boundary ABI capability namespace on an `effect`.

### `align`

```tess
align : fun erase Alignment | Nat | .page -> Attr
```

Sets explicit byte alignment on a type, field, or pointer.

### `backing`

```tess
backing : fun Type -> Attr
```

Sets the underlying integer backing type for an `enum` or bitpacked `struct`.

### `binding`

```tess
binding : fun erase Nat, erase Nat -> Attr
```

Assigns a SPIR-V descriptor `set` and `binding` index to a GPU buffer or uniform global.

### `bitSize`

```tess
bitSize : fun erase Nat -> Attr
```

Specifies an exact bit width for a bitpacked field.

### `builtin`

```tess
builtin : fun
    erase enum { .position, .fragCoord, .vertexIndex, .instanceIndex, .globalInvocationId, .localInvocationId, .workgroupId, .numWorkgroups, .localInvocationIndex }
-> Attr
```

Binds an `'Input` or `'Output` global to a SPIR-V `BuiltIn` variable (e.g. `.position`, `.fragCoord`).

### `host`

```tess
host : fun erase Nat, erase Nat -> Attr
```

Places a bitpacked field at a specific bit offset within a host storage unit.

### `location`

```tess
location : fun erase Nat -> Attr
```

Assigns a SPIR-V stage interface `Location` index to an `'Input` or `'Output` global.

### `maxPages`

```tess
maxPages : fun erase Nat -> Attr
```

Sets the maximum Wasm memory size (in 64 KiB pages) for an `external` imported `Region`.

### `minPages`

```tess
minPages : fun erase Nat -> Attr
```

Sets the minimum initial Wasm memory size (in 64 KiB pages) for an `external` imported `Region`.

### `sentinel`

```tess
sentinel : fun erase Any -> Attr
```

Marks a slice or buffer as terminated by a sentinel element value.

### `stage`

```tess
stage : fun erase enum { .vertex, .fragment, .compute } -> Attr
```

Marks a function as a GPU shader entry point (`.vertex`, `.fragment`, or `.compute`).

### `tag`

```tess
tag : fun Type -> Attr
```

Attaches an explicit enum tag type to a `union` type.

### `target`

```tess
target : fun erase .spirv32 | .spirv64 -> Attr
```

Selects the SPIR-V compilation target (`.spirv32` or `.spirv64`) for an inline `shader` block.

### `variadic`

```tess
variadic : fun erase Nat -> Attr
```

Marks an `external "c"` function as C variadic with `N` fixed leading parameters.

### `workgroupSize`

```tess
workgroupSize : fun erase Nat, erase Nat, erase Nat -> Attr
```

Specifies the compute shader workgroup dimensions `(X, Y, Z)`.


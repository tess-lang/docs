# Module `/ext`

Layer 1 extension ABI manifest parser, declarative capability policy validator,
and deterministic cross-boundary Hook Chains (`/ext/*`).

Freestanding standard library module supporting both native hosts and `wasm32` guests.

| Item | Kind | Summary |
| --- | --- | --- |
| [`AbiManifest`](#abimanifest) | Type | Parsed `.tess-abi.json` (Schema v1 or v2) or embedded `tess.abi` custom section manifest. |
| [`BaseRawFn`](#baserawfn) | Type | Type-erased base handler function pointer invoked at the center of a Hook Chain. |
| [`CapOpInfo`](#capopinfo) | Type | Describes one lowered operation within a Schema v2 `effect [/attr/abi "..."]` capability. |
| [`CapPolicy`](#cappolicy) | Type | Declarative policy governing how a host satisfies or rejects a guest capability or memory import. |
| [`CapRule`](#caprule) | Type | Capability policy rule entry inside a `PolicySpec R`. |
| [`CapabilityInfo`](#capabilityinfo) | Type | Describes one required boundary capability (`effect [/attr/abi "ns.cap"]`) in Schema v2. |
| [`DefinedMemoryInfo`](#definedmemoryinfo) | Type | Metadata for a guest-defined Wasm linear memory declared in `.tess-abi.json`. |
| [`EmbeddedShaderEntry`](#embeddedshaderentry) | Type | Zero-copy view of one inline shader entry decoded from a `tess.shaders` (`TSSH` v1) custom section. |
| [`ExportFuncInfo`](#exportfuncinfo) | Type | Metadata for an exported Wasm function declared in `.tess-abi.json`. |
| [`FuncSigSpec`](#funcsigspec) | Type | Expected WebAssembly function signature for a host-provided import `(module, symbol)`. |
| [`GuestHookDispatch`](#guesthookdispatch) | Effect | Algebraic effect performed by `HookRegistry` when dispatching a guest-implemented hook entry (such as a Wasmtime guest export). Pure-Tess hosts with only native hooks discharge this automatically. |
| [`HookDropFn`](#hookdropfn) | Type | Optional destructor for heap-allocated native hook context boxes owned by `HookRegistry R`. |
| [`HookHandle`](#hookhandle) | Type | Unique handle identifying one registered hook interceptor inside a `HookRegistry R`. |
| [`HookNext`](#hooknext) | Effect | Built-in boundary effect for re-entrant cross-Wasm and native `around` Hook Chains. Lowers on `wasm32` to the Wasm import `("tess.hook", "next")` with signature `(i32, i32, i32, i32, i32) -> i32`. |
| [`HookOrder`](#hookorder) | Type | Deterministic total ordering key `(dep_rank, priority, reg_seq)` for Hook Chain entries. |
| [`HookPhase`](#hookphase) | Type | Execution phase of a Hook Chain interceptor. |
| [`HookPoint`](#hookpoint) | Type | Typed handle for a named Hook Chain point with portable input type `In` and output type `Out`. |
| [`HookPointId`](#hookpointid) | Type | Opaque handle identifying a registered hook point inside a `HookRegistry R`. |
| [`HookRawFn`](#hookrawfn) | Type | Type-erased native hook callback function pointer stored in `HookRegistry R`. |
| [`HookRegistry`](#hookregistry) | Type | Deterministic cross-boundary Hook Chain registry supporting `before`, re-entrant `around`, and `after` interceptors ordered by `(dep_rank, priority, reg_seq)` with owner-scoped cleanup. |
| [`ImportFuncInfo`](#importfuncinfo) | Type | Metadata for an imported Wasm function declared in `.tess-abi.json`. |
| [`ImportedMemoryInfo`](#importedmemoryinfo) | Type | Metadata for an imported Wasm linear memory declared in `.tess-abi.json`. |
| [`LifecycleHooks`](#lifecyclehooks) | Type | Standardized Layer 1 guest lifecycle hook presence flags. |
| [`MemAccess`](#memaccess) | Type | Static read/write access mode for an imported Wasm linear memory. |
| [`MemRule`](#memrule) | Type | Imported linear memory policy rule entry inside a `PolicySpec R`. |
| [`ParamMemoryMap`](#parammemorymap) | Type | Maps a capability operation parameter or result pointer/slice to its Wasm memory index. |
| [`PolicySpec`](#policyspec) | Type | Pure-Tess declarative capability, memory, signature, and type layout policy specification. |
| [`TypeExpectation`](#typeexpectation) | Type | Host expectation for a shared composite type's layout hash, size, and alignment. |
| [`TypeInfo`](#typeinfo) | Type | Layout reflection metadata for a reachable composite type in `.tess-abi.json`. |
| [`ValType`](#valtype) | Type | WebAssembly value type recorded in `.tess-abi.json` signatures. |
| [`ValidationIssue`](#validationissue) | Type | Single structured diagnostic entry inside a `ValidationReport R`. |
| [`ValidationIssueKind`](#validationissuekind) | Type | Category of validation error reported in a `ValidationReport R`. |
| [`ValidationReport`](#validationreport) | Type | Collection of validation issues produced by `validateManifest` or `validateReload`. |
| [`callNext`](#callnext) | Function | Typed convenience wrapper around `HookNext.next` for portable fixed-size value types `In` and `Out`. |
| [`capPolicyName`](#cappolicyname) | Function | Return the canonical string name of a `CapPolicy`. |
| [`memAccessAllowsRead`](#memaccessallowsread) | Function | Return `true` when `a` includes read access. |
| [`memAccessAllowsWrite`](#memaccessallowswrite) | Function | Return `true` when `a` includes write access. |
| [`memAccessIsSubsetOf`](#memaccessissubsetof) | Function | Return `true` when every permission in `a` is permitted by `limit`. |
| [`memAccessName`](#memaccessname) | Function | Return the canonical JSON string name for a `MemAccess` mode. |
| [`parseMemAccess`](#parsememaccess) | Function | Parse an access mode string (`"none"`, `"read"`, `"write"`, or `"read_write"`). |
| [`parseShadersFromWasm`](#parseshadersfromwasm) | Function | Extract and decode all inline shaders embedded in a `.wasm` binary's `tess.shaders` custom section. |
| [`parseShadersSection`](#parseshaderssection) | Function | Decode all inline shader entries from a `tess.shaders` (`TSSH` v1) custom section payload. |
| [`parseValType`](#parsevaltype) | Function | Parse a WebAssembly value type name (`"i32"`, `"i64"`, `"f32"`, `"f64"`, `"v128"`, `"exnref"`). |
| [`readAbiSection`](#readabisection) | Function | Locate and return the embedded `tess.abi` custom section JSON bytes inside a `.wasm` binary, or `null`. |
| [`readCustomSection`](#readcustomsection) | Function | Locate a named WebAssembly custom section (section ID 0) inside a `.wasm` binary buffer, returning a zero-copy slice of its raw payload bytes (excluding the section name), or `null`. |
| [`readModSection`](#readmodsection) | Function | Locate and return the embedded `tess.mod` custom section JSON bytes inside a `.wasm` binary, or `null`. |
| [`readShadersSection`](#readshaderssection) | Function | Locate and return the raw `tess.shaders` custom section bytes inside a `.wasm` binary, or `null`. |
| [`valTypeFromWasmKindByte`](#valtypefromwasmkindbyte) | Function | Convert a `TessValKind` byte (`0=i32, 1=i64, 2=f32, 3=f64`) back into `ValType`. |
| [`valTypeName`](#valtypename) | Function | Return the canonical ABI string name for a `ValType`. |
| [`valTypeToWasmKindByte`](#valtypetowasmkindbyte) | Function | Convert scalar Wasm value types to their Wasmtime `TessValKind` byte (`0=i32, 1=i64, 2=f32, 3=f64`). |
| [`validateManifest`](#validatemanifest) | Function | Validate a guest `AbiManifest` against a declarative `PolicySpec`, returning a structured `ValidationReport R`. |
| [`validateReload`](#validatereload) | Function | Validate that `new_manifest` can safely hot-reload over `old_manifest` without breaking persistent imported memories or shared composite type layouts. |
| [`validationIssueKindName`](#validationissuekindname) | Function | Return a short canonical identifier string for a `ValidationIssueKind`. |

## Effects

### `GuestHookDispatch`

```tess
GuestHookDispatch = effect Region
```

Algebraic effect performed by `HookRegistry` when dispatching a guest-implemented hook entry
(such as a Wasmtime guest export). Pure-Tess hosts with only native hooks discharge this automatically.

**Operations**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `callGuest` | `fun U32, ptr Self slice U8, HookPhase, U32, ptr Self slice U8, ptr Self slice U8, ptr Self slice U8 -> U32 with [/ctrl/Err, /mem/Read Self, /mem/Write Self]` | Invoke guest hook `export_name` on `guest_id` for `phase`, writing result bytes into `out_buf`. |

### `HookNext`

```tess
HookNext = effect
```

Built-in boundary effect for re-entrant cross-Wasm and native `around` Hook Chains.
Lowers on `wasm32` to the Wasm import `("tess.hook", "next")` with signature `(i32, i32, i32, i32, i32) -> i32`.

**Operations**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `next` | `fun U32, $R: Region, ptr R slice U8, ptr R slice U8 -> U32 with [/mem/Read R, /mem/Write R]` | Invoke the next `around` interceptor (or base handler) for `chain_token`, passing `in_bytes` and writing the result payload into `out_buf`, returning the number of output bytes written. |

## Types

### `AbiManifest`

```tess
AbiManifest : fun R: Region -> Type
```

Parsed `.tess-abi.json` (Schema v1 or v2) or embedded `tess.abi` custom section manifest.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.schema_version` | `U32` | Schema version (`1` or `2`). |
| `.module_name` | `ArrayList R U8` | Module display name. |
| `.target` | `ArrayList R U8` | Target architecture string (typically `"wasm32"`). |
| `.pointer_bits` | `U32` | Target pointer width in bits (`32` on `wasm32`). |
| `.abi_hash` | `U64` | Canonical 64-bit ABI hash covering memories, types, signatures, and capabilities. |
| `.imported_memories` | `ArrayList R (ImportedMemoryInfo R)` | Imported linear memories required by the guest. |
| `.defined_memories` | `ArrayList R (DefinedMemoryInfo R)` | Linear memories defined by the guest. |
| `.types` | `ArrayList R (TypeInfo R)` | Reachable composite types with size, alignment, and `layout_hash`. |
| `.capabilities` | `ArrayList R (CapabilityInfo R)` | Boundary capabilities (`effect [/attr/abi "..."]`) declared in Schema v2. |
| `.imported_funcs` | `ArrayList R (ImportFuncInfo R)` | All imported Wasm functions. |
| `.exported_funcs` | `ArrayList R (ExportFuncInfo R)` | All exported Wasm functions. |
| `.lifecycle` | `LifecycleHooks` | Presence flags for standardized lifecycle hooks. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $Rs: Region, self: ptr Rs (AbiManifest R) -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Release all heap buffers owned by this manifest. |
| `parse` | `fun $Rb: Region, json_bytes: ptr Rb slice U8 -> AbiManifest R with [/ctrl/Err, /mem/Read R, /mem/Read Rb, /mem/Write R, Alloc R]` | Parse a `.tess-abi.json` (Schema v1 or v2) JSON byte slice into an `AbiManifest R`. |
| `parseFromWasm` | `fun $Rw: Region, wasm_bytes: ptr Rw slice U8 -> opt (AbiManifest R) with [/ctrl/Err, /mem/Read R, /mem/Read Rw, /mem/Write R, Alloc R]` | Extract and parse the embedded `tess.abi` custom section from a `.wasm` binary, or return `null` if absent. |
| `parseFromWasmOrJson` | `fun $Rw: Region, wasm_bytes: ptr Rw slice U8, $Rj: Region, sidecar_json: opt ptr Rj slice U8 -> AbiManifest R with [/ctrl/Err, /mem/Read R, /mem/Read Rw, /mem/Write R, Alloc R, /mem/Read Rj]` | Parse from an explicit sidecar JSON slice when non-empty, falling back to the embedded `tess.abi` section. |
| `hasExport` | `fun $Rs: Region, self: ptr Rs (AbiManifest R), $Rn: Region, name: ptr Rn slice U8 -> Bool with [/mem/Read R, /mem/Read Rs, /mem/Read Rn]` | Return `true` when the guest exports a function named `name`. |
| `findExport` | `fun $Rs: Region, self: ptr Rs (AbiManifest R), $Rn: Region, name: ptr Rn slice U8 -> opt ptr R (do ByteBuf = ArrayList R U8; ValList = ArrayList R ValType; ExportFuncInfo R) with [/mem/Read R, /mem/Read Rs, /mem/Read Rn]` | Look up an exported function descriptor by `name`. |
| `findImportFunc` | `fun $Rs: Region, self: ptr Rs (AbiManifest R), $Rm: Region, mod_name: ptr Rm slice U8, $Ry: Region, sym_name: ptr Ry slice U8 -> opt ptr R (do ByteBuf = ArrayList R U8; ValList = ArrayList R ValType; ImportFuncInfo R) with [/mem/Read R, /mem/Read Rs, /mem/Read Rm, /mem/Read Ry]` | Look up an imported function descriptor by `(mod_name, sym_name)`. |
| `findType` | `fun $Rs: Region, self: ptr Rs (AbiManifest R), $Rn: Region, name: ptr Rn slice U8 -> opt ptr R (do ByteBuf = ArrayList R U8; TypeInfo R) with [/mem/Read R, /mem/Read Rs, /mem/Read Rn]` | Look up a reachable composite type descriptor by `name`. |
| `findImportedMemory` | `fun $Rs: Region, self: ptr Rs (AbiManifest R), $Rm: Region, mod_name: ptr Rm slice U8, $Ry: Region, sym_name: ptr Ry slice U8 -> opt ptr R (do ByteBuf = ArrayList R U8; ImportedMemoryInfo R) with [/mem/Read R, /mem/Read Rs, /mem/Read Rm, /mem/Read Ry]` | Look up an imported linear memory descriptor by `(mod_name, sym_name)`. |
| `findCapability` | `fun $Rs: Region, self: ptr Rs (AbiManifest R), $Ra: Region, abi_name: ptr Ra slice U8 -> opt ptr R (do ByteBuf = ArrayList R U8; OpList = ArrayList R (do ByteBuf = ArrayList R U8; ValList = ArrayList R ValType; MemMapList = ArrayList R (do ByteBuf = ArrayList R U8; ParamMemoryMap R); CapOpInfo R); CapabilityInfo R) with [/mem/Read R, /mem/Read Rs, /mem/Read Ra]` | Look up a Schema v2 boundary capability descriptor by `abi_name`. |
| `hasCapability` | `fun $Rs: Region, self: ptr Rs (AbiManifest R), $Ra: Region, abi_name: ptr Ra slice U8 -> Bool with [/mem/Read R, /mem/Read Rs, /mem/Read Ra]` | Return `true` when the guest declares capability `abi_name`. |
| `loadHookName` | `fun $Rs: Region, self: ptr Rs (AbiManifest R) -> opt ptr 'Constant slice U8 with [/mem/Read Rs]` | Return the standardized initial load hook export name (`"on_load"`, else compat `"on_init"`, else `null`). |
| `reloadHookName` | `fun $Rs: Region, self: ptr Rs (AbiManifest R) -> opt ptr 'Constant slice U8 with [/mem/Read Rs]` | Return the standardized reload hook export name (`"on_reload"`, else `"on_load"`, else `"on_init"`, else `null`). |

### `BaseRawFn`

```tess
BaseRawFn : fun R: Region -> Type
```

Type-erased base handler function pointer invoked at the center of a Hook Chain.

### `CapOpInfo`

```tess
CapOpInfo : fun R: Region -> Type
```

Describes one lowered operation within a Schema v2 `effect [/attr/abi "..."]` capability.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.op` | `ArrayList R U8` | Tess effect operation name. |
| `.module` | `ArrayList R U8` | Wasm import module name (equals the capability `abi_name`). |
| `.symbol` | `ArrayList R U8` | Wasm import symbol name (e.g. `"info"` or `"info$mem1"`). |
| `.has_sret` | `Bool` | True when the operation uses an indirect return pointer (`sret`). |
| `.wasm_params` | `ArrayList R ValType` | Lowered WebAssembly parameter value types. |
| `.wasm_results` | `ArrayList R ValType` | Lowered WebAssembly result value types. |
| `.memories` | `ArrayList R (ParamMemoryMap R)` | Memory bindings for pointer/slice parameters and results. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $Rs: Region, self: ptr Rs (CapOpInfo R) -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Release all owned buffers in this capability operation descriptor. |

### `CapPolicy`

```tess
CapPolicy = CapPolicy
```

Declarative policy governing how a host satisfies or rejects a guest capability or memory import.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.allow` | `0` | Grant the capability using the host-provided implementation. |
| `.deny` | `1` | Explicitly deny the capability, causing manifest validation and instantiation to fail. |
| `.mock` | `2` | Satisfy the capability using mock or auto-generated zero-returning stub operations. |
| `.attenuate` | `3` | Grant the capability in a restricted or wrapped form (for example read-only memory or attenuated ops). |

### `CapRule`

```tess
CapRule : fun R: Region -> Type
```

Capability policy rule entry inside a `PolicySpec R`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.abi_name` | `ArrayList R U8` | Capability ABI namespace (e.g. `"app.log"`). |
| `.policy` | `CapPolicy` | Policy applied to this capability. |
| `.reason` | `ArrayList R U8` | Optional reason string for `.deny` diagnostics. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $Rs: Region, self: ptr Rs (CapRule R) -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Release owned string buffers for this rule. |

### `CapabilityInfo`

```tess
CapabilityInfo : fun R: Region -> Type
```

Describes one required boundary capability (`effect [/attr/abi "ns.cap"]`) in Schema v2.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.abi_name` | `ArrayList R U8` | Boundary ABI namespace string declared in `/attr/abi "..."`. |
| `.display_name` | `ArrayList R U8` | Source-level Tess effect display name. |
| `.ops` | `ArrayList R (CapOpInfo R)` | Lowered operations required under this capability. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $Rs: Region, self: ptr Rs (CapabilityInfo R) -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Release all owned buffers in this capability descriptor. |

### `DefinedMemoryInfo`

```tess
DefinedMemoryInfo : fun R: Region -> Type
```

Metadata for a guest-defined Wasm linear memory declared in `.tess-abi.json`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.name` | `ArrayList R U8` | Display or region name of the defined memory. |
| `.export_name` | `ArrayList R U8` | Exported Wasm memory symbol name (typically `"memory"` for Memory 0). |
| `.wasm_index` | `U32` | Assigned Wasm memory index. |
| `.initial_pages` | `U32` | Initial page count allocated by the module. |
| `.has_max` | `Bool` | True when a maximum page count is declared. |
| `.max_pages` | `U32` | Maximum page count when `has_max` is `true`. |
| `.is_default` | `Bool` | True when this is the module's default memory (Memory 0). |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $Rs: Region, self: ptr Rs (DefinedMemoryInfo R) -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Release all owned byte buffers in this descriptor. |

### `EmbeddedShaderEntry`

```tess
EmbeddedShaderEntry : fun Rw: Region -> Type
```

Zero-copy view of one inline shader entry decoded from a `tess.shaders` (`TSSH` v1) custom section.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.name` | `ptr Rw slice U8` | Shader identifier name (UTF-8 slice referencing the Wasm binary). |
| `.target` | `U32` | Target architecture code (`0` = `spirv32`, `1` = `spirv64`). |
| `.spv_hash` | `U64` | Deterministic 64-bit reflection hash matching `.tess-spv.json`'s `spv_hash`. |
| `.manifest_json` | `ptr Rw slice U8` | Compact `.tess-spv.json` reflection manifest slice referencing the Wasm binary. |
| `.spv_bytes` | `ptr Rw slice U8` | Raw little-endian SPIR-V 1.6 bytes (length is a multiple of 4). |

### `ExportFuncInfo`

```tess
ExportFuncInfo : fun R: Region -> Type
```

Metadata for an exported Wasm function declared in `.tess-abi.json`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.name` | `ArrayList R U8` | Exported Wasm symbol name. |
| `.is_entry` | `Bool` | True when marked as the module entry point. |
| `.is_test` | `Bool` | True when marked as a test export. |
| `.is_lifecycle` | `Bool` | True when recognized as a standardized lifecycle hook. |
| `.has_sret` | `Bool` | True when the function uses an indirect `sret` pointer. |
| `.wasm_params` | `ArrayList R ValType` | Lowered WebAssembly parameter value types. |
| `.wasm_results` | `ArrayList R ValType` | Lowered WebAssembly result value types. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $Rs: Region, self: ptr Rs (ExportFuncInfo R) -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Release all owned buffers in this exported function descriptor. |

### `FuncSigSpec`

```tess
FuncSigSpec : fun R: Region -> Type
```

Expected WebAssembly function signature for a host-provided import `(module, symbol)`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.module` | `ArrayList R U8` | Wasm import module namespace. |
| `.symbol` | `ArrayList R U8` | Wasm import symbol name. |
| `.wasm_params` | `ArrayList R ValType` | Expected WebAssembly parameter types. |
| `.wasm_results` | `ArrayList R ValType` | Expected WebAssembly result types. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $Rs: Region, self: ptr Rs (FuncSigSpec R) -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Release owned buffers for this function signature expectation. |

### `HookDropFn`

```tess
HookDropFn : fun R: Region -> Type
```

Optional destructor for heap-allocated native hook context boxes owned by `HookRegistry R`.

### `HookHandle`

```tess
HookHandle = newtype U64
```

Unique handle identifying one registered hook interceptor inside a `HookRegistry R`.

### `HookOrder`

```tess
HookOrder = newtype struct { .dep_rank: I32 = 0, .priority: I32 = 0, .reg_seq: U64 = 0 }
```

Deterministic total ordering key `(dep_rank, priority, reg_seq)` for Hook Chain entries.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.dep_rank` | `I32` | Dependency topological rank (lower runs earlier; host/core typically `0`). |
| `.priority` | `I32` | Explicit priority within a dependency rank (lower runs earlier; default `0`). |
| `.reg_seq` | `U64` | Monotonic registration sequence assigned by `HookRegistry` to break ties deterministically. |

### `HookPhase`

```tess
HookPhase = HookPhase
```

Execution phase of a Hook Chain interceptor.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.before` | `0` | Runs before `around` and `base` in forward `(dep_rank, priority, reg_seq)` order. |
| `.around` | `1` | Wraps `base` in nested `(dep_rank, priority, reg_seq)` order via `HookNext.next`. |
| `.after` | `2` | Runs after `around` and `base` in forward `(dep_rank, priority, reg_seq)` order. |

### `HookPoint`

```tess
HookPoint : fun In: Type, Out: Type -> Type
```

Typed handle for a named Hook Chain point with portable input type `In` and output type `Out`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.id` | `HookPointId` | Underlying hook point identifier inside its `HookRegistry`. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `define` | `fun $Rr: Region, $R: Region, reg: ptr Rr (HookRegistry R), $Rn: Region, name: ptr Rn slice U8 -> HookPoint In Out with [/ctrl/Err, /mem/Read Rr, /mem/Write Rr, /mem/Read Rn, /mem/Read R, /mem/Write R, Alloc R]` | Define (or look up) this typed hook point in `reg` under `name`. |
| `addBefore` | `fun self: HookPoint In Out, $Rr: Region, $R: Region, reg: ptr Rr (HookRegistry R), owner_id: U32, dep_rank: I32, priority: I32, f: ptr 'Constant (fun In -> In with [/ctrl/Err]) -> HookHandle with [/ctrl/Err, /mem/Read R, /mem/Read Rr, /mem/Write Rr, /mem/Write R, Alloc R]` | Register a stateless native `before` interceptor `(In -> In)`. |
| `addBeforeCtx` | `fun self: HookPoint In Out, $Rr: Region, $R: Region, reg: ptr Rr (HookRegistry R), owner_id: U32, dep_rank: I32, priority: I32, $Ctx: Type, ctx: ptr R Ctx, f: ptr 'Constant (fun ptr R Ctx, In -> In with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R]) -> HookHandle with [/ctrl/Err, /mem/Read R, /mem/Read Rr, /mem/Write Rr, /mem/Write R, Alloc R]` | Register a stateful native `before` interceptor `(ptr R Ctx, In -> In)`. |
| `addAround` | `fun self: HookPoint In Out, $Rr: Region, $R: Region, reg: ptr Rr (HookRegistry R), owner_id: U32, dep_rank: I32, priority: I32, f: ptr 'Constant (fun U32, In -> Out with [/ctrl/Err, HookNext]) -> HookHandle with [/ctrl/Err, /mem/Read R, /mem/Read Rr, /mem/Write Rr, /mem/Write R, Alloc R]` | Register a stateless native `around` interceptor `(chain_token: U32, In -> Out with [HookNext])`. |
| `addAroundCtx` | `fun self: HookPoint In Out, $Rr: Region, $R: Region, reg: ptr Rr (HookRegistry R), owner_id: U32, dep_rank: I32, priority: I32, $Ctx: Type, ctx: ptr R Ctx, f: ptr 'Constant (fun ptr R Ctx, U32, In -> Out with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R, HookNext]) -> HookHandle with [/ctrl/Err, /mem/Read R, /mem/Read Rr, /mem/Write Rr, /mem/Write R, Alloc R]` | Register a stateful native `around` interceptor `(ptr R Ctx, chain_token: U32, In -> Out with [HookNext])`. |
| `addAfter` | `fun self: HookPoint In Out, $Rr: Region, $R: Region, reg: ptr Rr (HookRegistry R), owner_id: U32, dep_rank: I32, priority: I32, f: ptr 'Constant (fun In, Out -> Out with [/ctrl/Err]) -> HookHandle with [/ctrl/Err, /mem/Read R, /mem/Read Rr, /mem/Write Rr, /mem/Write R, Alloc R]` | Register a stateless native `after` interceptor `(In, Out -> Out)`. |
| `addAfterCtx` | `fun self: HookPoint In Out, $Rr: Region, $R: Region, reg: ptr Rr (HookRegistry R), owner_id: U32, dep_rank: I32, priority: I32, $Ctx: Type, ctx: ptr R Ctx, f: ptr 'Constant (fun ptr R Ctx, In, Out -> Out with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R]) -> HookHandle with [/ctrl/Err, /mem/Read R, /mem/Read Rr, /mem/Write Rr, /mem/Write R, Alloc R]` | Register a stateful native `after` interceptor `(ptr R Ctx, In, Out -> Out)`. |
| `addGuest` | `fun self: HookPoint In Out, $Rr: Region, $R: Region, reg: ptr Rr (HookRegistry R), owner_id: U32, phase: HookPhase, dep_rank: I32, priority: I32, guest_id: U32, $Rn: Region, export_name: ptr Rn slice U8 -> HookHandle with [/ctrl/Err, /mem/Read R, /mem/Read Rr, /mem/Write Rr, /mem/Write R, Alloc R, /mem/Read Rn]` | Register a guest-implemented hook export on this point for `phase`. |
| `invokeWithDispatch` | `fun self: HookPoint In Out, $Rr: Region, $R: Region, reg: ptr Rr (HookRegistry R), base_fn: ptr 'Constant (fun In -> Out with [/ctrl/Err]), input: In -> Out with [/ctrl/Err, /mem/Read R, /mem/Read Rr, /mem/Write Rr, /mem/Write R, Alloc R, GuestHookDispatch R]` | Execute this typed Hook Chain with an ambient `GuestHookDispatch R` handler. |
| `invokeCtxWithDispatch` | `fun self: HookPoint In Out, $Rr: Region, $R: Region, reg: ptr Rr (HookRegistry R), $Ctx: Type, ctx: ptr R Ctx, base_fn: ptr 'Constant (fun ptr R Ctx, In -> Out with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R]), input: In -> Out with [/ctrl/Err, /mem/Read R, /mem/Read Rr, /mem/Write Rr, /mem/Write R, Alloc R, GuestHookDispatch R]` | Execute this typed Hook Chain with a stateful base handler and an ambient `GuestHookDispatch R` handler. |
| `invoke` | `fun self: HookPoint In Out, $Rr: Region, $R: Region, reg: ptr Rr (HookRegistry R), base_fn: ptr 'Constant (fun In -> Out with [/ctrl/Err]), input: In -> Out with [/ctrl/Err, /mem/Read R, /mem/Read Rr, /mem/Write Rr, /mem/Write R, Alloc R]` | Execute this typed Hook Chain for native-only hooks (fails if any `.guest` hook is attached). |
| `invokeCtx` | `fun self: HookPoint In Out, $Rr: Region, $R: Region, reg: ptr Rr (HookRegistry R), $Ctx: Type, ctx: ptr R Ctx, base_fn: ptr 'Constant (fun ptr R Ctx, In -> Out with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R]), input: In -> Out with [/ctrl/Err, /mem/Read R, /mem/Read Rr, /mem/Write Rr, /mem/Write R, Alloc R]` | Execute this typed Hook Chain with a stateful base handler for native-only hooks. |

### `HookPointId`

```tess
HookPointId = newtype U32
```

Opaque handle identifying a registered hook point inside a `HookRegistry R`.

### `HookRawFn`

```tess
HookRawFn : fun R: Region -> Type
```

Type-erased native hook callback function pointer stored in `HookRegistry R`.

### `HookRegistry`

```tess
HookRegistry : fun R: Region -> Type
```

Deterministic cross-boundary Hook Chain registry supporting `before`, re-entrant `around`,
and `after` interceptors ordered by `(dep_rank, priority, reg_seq)` with owner-scoped cleanup.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.points` | `ArrayList R (HookPointMeta R)` | Defined hook point metadata entries. |
| `.entries` | `ArrayList R (HookEntry R)` | Active registered hook entries across all points and owners. |
| `.active_chains` | `ArrayList R (ActiveChainFrame R)` | Stack of currently executing `around` chain frames for re-entrant `tess.hook/next` dispatch. |
| `.next_reg_seq` | `U64` | Monotonic registration sequence counter for tie-breaking `HookOrder.reg_seq`. |
| `.next_handle` | `U64` | Monotonic handle counter for `HookHandle`. |
| `.next_token` | `U32` | Monotonic active chain token counter for `HookNext.next`. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun () -> HookRegistry R` | Initialize an empty hook registry. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (HookRegistry R) -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Release all hook points, registered entries (invoking owned context destructors), and active frames. |
| `definePoint` | `fun $Rs: Region, self: ptr Rs (HookRegistry R), $Rn: Region, name: ptr Rn slice U8, in_size: U32, out_size: U32 -> HookPointId with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R, /mem/Read Rn]` | Define (or look up an existing) named hook point with raw byte payload sizes `in_size` and `out_size`. |
| `findPoint` | `fun $Rs: Region, self: ptr Rs (HookRegistry R), $Rn: Region, name: ptr Rn slice U8 -> opt HookPointId with [/mem/Read R, /mem/Read Rs, /mem/Read Rn]` | Look up a defined hook point ID by name, or `null`. |
| `registerNative` | `fun $Rs: Region, self: ptr Rs (HookRegistry R), point_id: HookPointId, owner_id: U32, phase: HookPhase, dep_rank: I32, priority: I32, cb: ptr 'Constant (fun opt ptr R Opaque, U32, ptr R slice U8, ptr R slice U8, ptr R slice U8 -> U32 with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R, HookNext]), user_ctx: opt ptr R Opaque, drop_fn: opt ptr 'Constant (fun ptr R Opaque -> () with [/mem/Read R, /mem/Write R, Alloc R]) -> HookHandle with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Register a raw native hook callback on `point_id` with explicit `(dep_rank, priority)` ordering. |
| `registerGuest` | `fun $Rs: Region, self: ptr Rs (HookRegistry R), point_id: HookPointId, owner_id: U32, phase: HookPhase, dep_rank: I32, priority: I32, guest_id: U32, $Rn: Region, export_name: ptr Rn slice U8 -> HookHandle with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R, /mem/Read Rn]` | Register a guest-implemented hook (dispatched via `GuestHookDispatch R`) on `point_id`. |
| `unregister` | `fun $Rs: Region, self: ptr Rs (HookRegistry R), handle: HookHandle -> Bool with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Unregister a single hook by `handle`, returning `true` if found and removed. |
| `removeOwner` | `fun $Rs: Region, self: ptr Rs (HookRegistry R), owner_id: U32 -> USize with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Remove every hook registered under `owner_id`, returning the number of hooks detached. |
| `countByOwner` | `fun $Rs: Region, self: ptr Rs (HookRegistry R), owner_id: U32 -> USize with [/mem/Read R, /mem/Read Rs]` | Return the number of hooks currently registered for `owner_id`. |
| `countForPoint` | `fun $Rs: Region, self: ptr Rs (HookRegistry R), point_id: HookPointId -> USize with [/mem/Read R, /mem/Read Rs]` | Return the number of hooks currently registered on `point_id`. |
| `stepAround` | `fun $Rs: Region, self: ptr Rs (HookRegistry R), chain_token: U32, in_bytes: ptr R slice U8, out_buf: ptr R slice U8 -> U32 with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R, GuestHookDispatch R]` | Advance the active `around` chain identified by `chain_token` (invoking the next `around` interceptor or the base handler at the end of the chain). Host bridges call this directly from their `"tess.hook"/"next"` Wasm callback. |
| `invokeRawWithDispatch` | `fun $Rs: Region, self: ptr Rs (HookRegistry R), point_id: HookPointId, base_fn: ptr 'Constant (fun opt ptr R Opaque, ptr R slice U8, ptr R slice U8 -> U32 with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R]), base_ctx: opt ptr R Opaque, $Ri: Region, in_bytes: ptr Ri slice U8, $Ro: Region, out_buf: ptr Ro slice U8 -> U32 with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R, /mem/Read Ri, /mem/Read Ro, GuestHookDispatch R, /mem/Write Ro]` | Execute the full raw Hook Chain (`before` -> nested `around` -> `base` -> `after`) for `point_id` using an ambient `GuestHookDispatch R` handler. |
| `invokeRaw` | `fun $Rs: Region, self: ptr Rs (HookRegistry R), point_id: HookPointId, base_fn: ptr 'Constant (fun opt ptr R Opaque, ptr R slice U8, ptr R slice U8 -> U32 with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R]), base_ctx: opt ptr R Opaque, $Ri: Region, in_bytes: ptr Ri slice U8, $Ro: Region, out_buf: ptr Ro slice U8 -> U32 with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R, /mem/Read Ri, /mem/Read Ro, /mem/Write Ro]` | Execute the raw Hook Chain for native-only hooks (fails if a `.guest` hook is encountered). |

### `ImportFuncInfo`

```tess
ImportFuncInfo : fun R: Region -> Type
```

Metadata for an imported Wasm function declared in `.tess-abi.json`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.name` | `ArrayList R U8` | Internal or display function name. |
| `.module` | `ArrayList R U8` | Wasm import module namespace. |
| `.symbol` | `ArrayList R U8` | Wasm import symbol name. |
| `.has_sret` | `Bool` | True when the function uses an indirect `sret` pointer. |
| `.wasm_params` | `ArrayList R ValType` | Lowered WebAssembly parameter value types. |
| `.wasm_results` | `ArrayList R ValType` | Lowered WebAssembly result value types. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $Rs: Region, self: ptr Rs (ImportFuncInfo R) -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Release all owned buffers in this imported function descriptor. |

### `ImportedMemoryInfo`

```tess
ImportedMemoryInfo : fun R: Region -> Type
```

Metadata for an imported Wasm linear memory declared in `.tess-abi.json`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.name` | `ArrayList R U8` | Display or region name of the imported memory. |
| `.module` | `ArrayList R U8` | Wasm import module namespace. |
| `.symbol` | `ArrayList R U8` | Wasm import symbol name. |
| `.wasm_index` | `U32` | Assigned Wasm memory index. |
| `.initial_pages` | `U32` | Minimum page count required by the guest. |
| `.has_max` | `Bool` | True when the guest specifies an upper page limit. |
| `.max_pages` | `U32` | Maximum page count when `has_max` is `true`. |
| `.access` | `MemAccess` | Static read/write access summary scanned from guest MIR. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $Rs: Region, self: ptr Rs (ImportedMemoryInfo R) -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Release all owned byte buffers in this descriptor. |

### `LifecycleHooks`

```tess
LifecycleHooks = LifecycleHooks
```

Standardized Layer 1 guest lifecycle hook presence flags.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.on_load` | `Bool` | Guest exports `on_load`. |
| `.on_unload` | `Bool` | Guest exports `on_unload`. |
| `.on_reload` | `Bool` | Guest exports `on_reload`. |
| `.export_state` | `Bool` | Guest exports `export_state`. |
| `.import_state` | `Bool` | Guest exports `import_state`. |
| `.on_init` | `Bool` | Guest exports legacy compatibility alias `on_init`. |

### `MemAccess`

```tess
MemAccess = MemAccess
```

Static read/write access mode for an imported Wasm linear memory.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.none` | `0` | Memory is neither read nor written. |
| `.read` | `1` | Memory is only read. |
| `.write` | `2` | Memory is only written. |
| `.read_write` | `3` | Memory is both read and written. |

### `MemRule`

```tess
MemRule : fun R: Region -> Type
```

Imported linear memory policy rule entry inside a `PolicySpec R`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.module` | `ArrayList R U8` | Wasm import module namespace. |
| `.symbol` | `ArrayList R U8` | Wasm import symbol name. |
| `.policy` | `CapPolicy` | Policy applied to this memory import. |
| `.max_access` | `MemAccess` | Maximum permitted access mode for the guest. |
| `.has_max_pages` | `Bool` | True when a maximum page count ceiling is enforced. |
| `.max_pages` | `U32` | Maximum permitted guest `max_pages` / `initial_pages` ceiling. |
| `.reason` | `ArrayList R U8` | Optional reason string for `.deny` diagnostics. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $Rs: Region, self: ptr Rs (MemRule R) -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Release owned string buffers for this memory rule. |

### `ParamMemoryMap`

```tess
ParamMemoryMap : fun R: Region -> Type
```

Maps a capability operation parameter or result pointer/slice to its Wasm memory index.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.is_result` | `Bool` | True when this entry describes the operation result rather than a parameter. |
| `.param_index` | `U32` | Zero-based parameter index when `is_result` is `false`. |
| `.wasm_index` | `U32` | Wasm memory index referenced by this pointer or slice. |
| `.name` | `ArrayList R U8` | Display name of the referenced memory. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $Rs: Region, self: ptr Rs (ParamMemoryMap R) -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Release the owned memory name buffer. |

### `PolicySpec`

```tess
PolicySpec : fun R: Region -> Type
```

Pure-Tess declarative capability, memory, signature, and type layout policy specification.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.cap_rules` | `ArrayList R (CapRule R)` | Per-capability policy rules (`.allow`, `.deny`, `.mock`, `.attenuate`). |
| `.mem_rules` | `ArrayList R (MemRule R)` | Per-imported-memory policy and access-attenuation rules. |
| `.provided_funcs` | `ArrayList R (FuncSigSpec R)` | Registered host function imports and their Wasm signatures. |
| `.expected_types` | `ArrayList R (TypeExpectation R)` | Expected shared composite type layout hashes. |
| `.allow_tess_hook` | `Bool` | Allow built-in `tess.hook` imports automatically when hook dispatch is attached. |
| `.allow_tess_rt` | `Bool` | Allow built-in `tess_rt` runtime imports automatically. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun () -> PolicySpec R` | Create an empty default-deny policy specification. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (PolicySpec R) -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Release all memory owned by this policy specification. |
| `findCapRule` | `fun $Rs: Region, self: ptr Rs (PolicySpec R), $Ra: Region, abi_name: ptr Ra slice U8 -> opt ptr R (do ByteBuf = ArrayList R U8; CapRule R) with [/mem/Read R, /mem/Read Rs, /mem/Read Ra]` | Find an existing capability rule for `abi_name`, or `null`. |
| `setCapPolicy` | `fun $Rs: Region, self: ptr Rs (PolicySpec R), $Ra: Region, abi_name: ptr Ra slice U8, policy: CapPolicy, $Rr: Region, reason: ptr Rr slice U8 -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R, /mem/Read Ra, /mem/Read Rr]` | Set or replace the `CapPolicy` rule for capability `abi_name`. |
| `allowCap` | `fun $Rs: Region, self: ptr Rs (PolicySpec R), $Ra: Region, abi_name: ptr Ra slice U8 -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R, /mem/Read Ra]` | Mark capability `abi_name` as `.allow`. |
| `denyCap` | `fun $Rs: Region, self: ptr Rs (PolicySpec R), $Ra: Region, abi_name: ptr Ra slice U8, $Rr: Region, reason: ptr Rr slice U8 -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R, /mem/Read Ra, /mem/Read Rr]` | Mark capability `abi_name` as `.deny` with diagnostic `reason`. |
| `mockCap` | `fun $Rs: Region, self: ptr Rs (PolicySpec R), $Ra: Region, abi_name: ptr Ra slice U8 -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R, /mem/Read Ra]` | Mark capability `abi_name` as `.mock`. |
| `attenuateCap` | `fun $Rs: Region, self: ptr Rs (PolicySpec R), $Ra: Region, abi_name: ptr Ra slice U8 -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R, /mem/Read Ra]` | Mark capability `abi_name` as `.attenuate`. |
| `findMemRule` | `fun $Rs: Region, self: ptr Rs (PolicySpec R), $Rm: Region, mod_name: ptr Rm slice U8, $Ry: Region, sym_name: ptr Ry slice U8 -> opt ptr R (do ByteBuf = ArrayList R U8; MemRule R) with [/mem/Read R, /mem/Read Rs, /mem/Read Rm, /mem/Read Ry]` | Find a memory rule for `(mod_name, sym_name)`, or `null`. |
| `allowMemory` | `fun $Rs: Region, self: ptr Rs (PolicySpec R), $Rm: Region, mod_name: ptr Rm slice U8, $Ry: Region, sym_name: ptr Ry slice U8, max_access: MemAccess, max_pages: opt U32 -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R, /mem/Read Rm, /mem/Read Ry]` | Allow imported memory `(mod_name, sym_name)` up to `max_access` and optional `max_pages`. |
| `attenuateMemory` | `fun $Rs: Region, self: ptr Rs (PolicySpec R), $Rm: Region, mod_name: ptr Rm slice U8, $Ry: Region, sym_name: ptr Ry slice U8, max_access: MemAccess -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R, /mem/Read Rm, /mem/Read Ry]` | Attenuate an imported memory `(mod_name, sym_name)` to a narrower `max_access` mode (such as `.read`). |
| `denyMemory` | `fun $Rs: Region, self: ptr Rs (PolicySpec R), $Rm: Region, mod_name: ptr Rm slice U8, $Ry: Region, sym_name: ptr Ry slice U8, $Rr: Region, reason: ptr Rr slice U8 -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R, /mem/Read Rm, /mem/Read Ry, /mem/Read Rr]` | Deny an imported memory `(mod_name, sym_name)` with diagnostic `reason`. |
| `registerFuncSig` | `fun $Rs: Region, self: ptr Rs (PolicySpec R), $Rm: Region, mod_name: ptr Rm slice U8, $Ry: Region, sym_name: ptr Ry slice U8, $Rp: Region, wasm_params: ptr Rp slice ValType, $Rr: Region, wasm_results: ptr Rr slice ValType -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R, /mem/Read Rm, /mem/Read Ry, /mem/Read Rp, /mem/Read Rr]` | Record a host-provided function import `(mod_name, sym_name)` and its Wasm signature. |
| `findFuncSig` | `fun $Rs: Region, self: ptr Rs (PolicySpec R), $Rm: Region, mod_name: ptr Rm slice U8, $Ry: Region, sym_name: ptr Ry slice U8 -> opt ptr R (do ByteBuf = ArrayList R U8; ValList = ArrayList R ValType; FuncSigSpec R) with [/mem/Read R, /mem/Read Rs, /mem/Read Rm, /mem/Read Ry]` | Find a registered host function signature by `(mod_name, sym_name)`, or `null`. |
| `expectTypeHash` | `fun $Rs: Region, self: ptr Rs (PolicySpec R), $Rn: Region, name: ptr Rn slice U8, layout_hash: U64, size_bytes: U64, align_bytes: U64, check_size_align: Bool -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R, /mem/Read Rn]` | Require that if the manifest mentions composite type `name`, its `layout_hash` (and optional size/align) matches. |
| `expectType` | `fun $Rs: Region, self: ptr Rs (PolicySpec R), T: Type -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Require layout compatibility with compile-time portable type `T` using `/refl/layoutHash`. |

### `TypeExpectation`

```tess
TypeExpectation : fun R: Region -> Type
```

Host expectation for a shared composite type's layout hash, size, and alignment.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.name` | `ArrayList R U8` | Composite type name as recorded in `.tess-abi.json`. |
| `.layout_hash` | `U64` | Expected canonical 64-bit `layout_hash`. |
| `.size_bytes` | `U64` | Expected byte size when `check_size_align` is `true`. |
| `.align_bytes` | `U64` | Expected byte alignment when `check_size_align` is `true`. |
| `.check_size_align` | `Bool` | When `true`, also require exact `size_bytes` and `align_bytes` parity. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $Rs: Region, self: ptr Rs (TypeExpectation R) -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Release owned type name buffer. |

### `TypeInfo`

```tess
TypeInfo : fun R: Region -> Type
```

Layout reflection metadata for a reachable composite type in `.tess-abi.json`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.name` | `ArrayList R U8` | Display name of the type. |
| `.kind` | `ArrayList R U8` | Structural kind string (e.g. `"struct"`, `"union"`, `"enum"`). |
| `.size_bytes` | `U64` | Total byte size on the guest target. |
| `.align_bytes` | `U64` | Required byte alignment on the guest target. |
| `.layout_hash` | `U64` | Canonical 64-bit structural layout hash. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $Rs: Region, self: ptr Rs (TypeInfo R) -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Release all owned byte buffers in this descriptor. |

### `ValType`

```tess
ValType = ValType
```

WebAssembly value type recorded in `.tess-abi.json` signatures.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.i32` | `0` | 32-bit integer value (`i32`). |
| `.i64` | `1` | 64-bit integer value (`i64`). |
| `.f32` | `2` | 32-bit floating-point value (`f32`). |
| `.f64` | `3` | 64-bit floating-point value (`f64`). |
| `.v128` | `4` | 128-bit SIMD vector value (`v128`). |
| `.exnref` | `5` | WebAssembly exception reference (`exnref`). |
| `.other` | `6` | Other or unrecognized WebAssembly value type. |

### `ValidationIssue`

```tess
ValidationIssue : fun R: Region -> Type
```

Single structured diagnostic entry inside a `ValidationReport R`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.kind` | `ValidationIssueKind` | Category of validation failure. |
| `.subject` | `ArrayList R U8` | Affected capability, import, memory, or type name. |
| `.detail` | `ArrayList R U8` | Human-readable explanation of the failure. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $Rs: Region, self: ptr Rs (ValidationIssue R) -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Release owned string buffers for this issue. |

### `ValidationIssueKind`

```tess
ValidationIssueKind = ValidationIssueKind
```

Category of validation error reported in a `ValidationReport R`.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.missing_capability` | `0` | Guest requires a capability or import not provided or mocked by the host. |
| `.denied_capability` | `1` | Guest requires a capability or import explicitly denied by host policy. |
| `.missing_memory` | `2` | Guest imports a linear memory not provided by the host. |
| `.memory_access_violation` | `3` | Guest memory access mode or page limit violates host policy or attenuation. |
| `.layout_hash_mismatch` | `4` | Shared type `layout_hash`, size, or alignment differs from host expectation or prior manifest. |
| `.signature_mismatch` | `5` | Provided or mocked function Wasm signature does not match the manifest requirement. |
| `.incompatible_reload` | `6` | Reload manifest is incompatible with the currently loaded guest manifest. |

### `ValidationReport`

```tess
ValidationReport : fun R: Region -> Type
```

Collection of validation issues produced by `validateManifest` or `validateReload`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.issues` | `ArrayList R (ValidationIssue R)` | Recorded validation errors in discovery order. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `ValidationReport R` | Empty passing validation report. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (ValidationReport R) -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Release all issues and owned buffers in this report. |
| `isOk` | `fun $Rs: Region, self: ptr Rs (ValidationReport R) -> Bool with [/mem/Read Rs]` | Return `true` when zero validation issues were recorded. |
| `errorCount` | `fun $Rs: Region, self: ptr Rs (ValidationReport R) -> USize with [/mem/Read Rs]` | Return the total number of validation issues recorded. |
| `hasKind` | `fun $Rs: Region, self: ptr Rs (ValidationReport R), kind: ValidationIssueKind -> Bool with [/mem/Read R, /mem/Read Rs]` | Return `true` when at least one recorded issue matches `kind`. |
| `addIssue` | `fun $Rs: Region, self: ptr Rs (ValidationReport R), kind: ValidationIssueKind, $Rsub: Region, subject: ptr Rsub slice U8, $Rdet: Region, detail: ptr Rdet slice U8 -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Rsub, Alloc R, /mem/Read Rdet]` | Append a new validation issue to this report. |
| `formatInto` | `fun $Rs: Region, self: ptr Rs (ValidationReport R), $Ro: Region, $Ra: Region, out: ptr Ro (ArrayList Ra U8) -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Read Ra, /mem/Read Ro, /mem/Write Ro, /mem/Write Ra, Alloc Ra]` | Format all recorded issues as newline-separated human-readable lines into `out`. |
| `requireOk` | `fun $Rs: Region, self: ptr Rs (ValidationReport R) -> () with [/ctrl/Err, /mem/Read Rs]` | Unwind with `/ctrl/Err` (`'ValidationFailed`) when this report contains any issues. |

## Functions

### `callNext`

```tess
callNext : fun Out: Type, chain_token: U32, $In: Type, input: In -> Out
    with [HookNext]
```

Typed convenience wrapper around `HookNext.next` for portable fixed-size value types `In` and `Out`.

### `capPolicyName`

```tess
capPolicyName : fun p: CapPolicy -> ptr 'Constant slice U8
```

Return the canonical string name of a `CapPolicy`.

### `memAccessAllowsRead`

```tess
memAccessAllowsRead : fun a: MemAccess -> Bool
```

Return `true` when `a` includes read access.

### `memAccessAllowsWrite`

```tess
memAccessAllowsWrite : fun a: MemAccess -> Bool
```

Return `true` when `a` includes write access.

### `memAccessIsSubsetOf`

```tess
memAccessIsSubsetOf : fun a: MemAccess, limit: MemAccess -> Bool
```

Return `true` when every permission in `a` is permitted by `limit`.

### `memAccessName`

```tess
memAccessName : fun a: MemAccess -> ptr 'Constant slice U8
```

Return the canonical JSON string name for a `MemAccess` mode.

### `parseMemAccess`

```tess
parseMemAccess : fun $Rs: Region, s: ptr Rs slice U8 -> MemAccess
    with [/mem/Read Rs]
```

Parse an access mode string (`"none"`, `"read"`, `"write"`, or `"read_write"`).

### `parseShadersFromWasm`

```tess
parseShadersFromWasm : fun
    R: Region
    $Rw: Region
    wasm_bytes: ptr Rw slice U8
-> ArrayList R struct { .name: ptr Rw slice U8, .target: U32 = 0, .spv_hash: U64 = 0, .manifest_json: ptr Rw slice U8, .spv_bytes: ptr Rw slice U8 }
    with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R, /mem/Read Rw]
```

Extract and decode all inline shaders embedded in a `.wasm` binary's `tess.shaders` custom section.

### `parseShadersSection`

```tess
parseShadersSection : fun
    R: Region
    $Rw: Region
    sec_bytes: ptr Rw slice U8
-> ArrayList R struct { .name: ptr Rw slice U8, .target: U32 = 0, .spv_hash: U64 = 0, .manifest_json: ptr Rw slice U8, .spv_bytes: ptr Rw slice U8 }
    with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R, /mem/Read Rw]
```

Decode all inline shader entries from a `tess.shaders` (`TSSH` v1) custom section payload.

### `parseValType`

```tess
parseValType : fun $Rs: Region, s: ptr Rs slice U8 -> ValType
    with [/mem/Read Rs]
```

Parse a WebAssembly value type name (`"i32"`, `"i64"`, `"f32"`, `"f64"`, `"v128"`, `"exnref"`).

### `readAbiSection`

```tess
readAbiSection : fun
    $Rw: Region
    wasm_bytes: ptr Rw slice U8
-> opt ptr Rw slice U8
    with [/mem/Read Rw]
```

Locate and return the embedded `tess.abi` custom section JSON bytes inside a `.wasm` binary, or `null`.

### `readCustomSection`

```tess
readCustomSection : fun
    $Rw: Region
    wasm_bytes: ptr Rw slice U8
    $Rn: Region
    section_name: ptr Rn slice U8
-> opt ptr Rw slice U8
    with [/mem/Read Rw, /mem/Read Rn]
```

Locate a named WebAssembly custom section (section ID 0) inside a `.wasm` binary buffer,
returning a zero-copy slice of its raw payload bytes (excluding the section name), or `null`.

### `readModSection`

```tess
readModSection : fun
    $Rw: Region
    wasm_bytes: ptr Rw slice U8
-> opt ptr Rw slice U8
    with [/mem/Read Rw]
```

Locate and return the embedded `tess.mod` custom section JSON bytes inside a `.wasm` binary, or `null`.

### `readShadersSection`

```tess
readShadersSection : fun
    $Rw: Region
    wasm_bytes: ptr Rw slice U8
-> opt ptr Rw slice U8
    with [/mem/Read Rw]
```

Locate and return the raw `tess.shaders` custom section bytes inside a `.wasm` binary, or `null`.

### `valTypeFromWasmKindByte`

```tess
valTypeFromWasmKindByte : fun b: U8 -> ValType
```

Convert a `TessValKind` byte (`0=i32, 1=i64, 2=f32, 3=f64`) back into `ValType`.

### `valTypeName`

```tess
valTypeName : fun vt: ValType -> ptr 'Constant slice U8
```

Return the canonical ABI string name for a `ValType`.

### `valTypeToWasmKindByte`

```tess
valTypeToWasmKindByte : fun vt: ValType -> opt U8
```

Convert scalar Wasm value types to their Wasmtime `TessValKind` byte (`0=i32, 1=i64, 2=f32, 3=f64`).

### `validateManifest`

```tess
validateManifest : fun
    R: Region
    $Rm: Region
    $R1: Region
    manifest: ptr Rm (AbiManifest R1)
    $Rp: Region
    $R2: Region
    policy: ptr Rp (PolicySpec R2)
-> do IssueList = ArrayList R (do ByteBuf = ArrayList R U8; ValidationIssue R); ValidationReport R
    with [
        /ctrl/Err
        /mem/Read R
        /mem/Write R
        Alloc R
        /mem/Read R1
        /mem/Read Rm
        /mem/Read Rp
        /mem/Read R2
    ]
```

Validate a guest `AbiManifest` against a declarative `PolicySpec`, returning a structured `ValidationReport R`.

### `validateReload`

```tess
validateReload : fun
    R: Region
    $Ro: Region
    $R1: Region
    old_manifest: ptr Ro (AbiManifest R1)
    $Rn: Region
    $R2: Region
    new_manifest: ptr Rn (AbiManifest R2)
-> do IssueList = ArrayList R (do ByteBuf = ArrayList R U8; ValidationIssue R); ValidationReport R
    with [
        /ctrl/Err
        /mem/Read R
        /mem/Write R
        Alloc R
        /mem/Read R1
        /mem/Read Ro
        /mem/Read Rn
        /mem/Read R2
    ]
```

Validate that `new_manifest` can safely hot-reload over `old_manifest` without breaking
persistent imported memories or shared composite type layouts.

### `validationIssueKindName`

```tess
validationIssueKindName : fun k: ValidationIssueKind -> ptr 'Constant slice U8
```

Return a short canonical identifier string for a `ValidationIssueKind`.


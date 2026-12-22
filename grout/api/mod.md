# Module `/grout/mod`

Public `/grout/mod` facade exporting pure-Tess mod manifests, SemVer constraints,
and the two-tier `ModOrchestrator` (`declare` -> `wire` -> `ready`).

| Item | Kind | Summary |
| --- | --- | --- |
| [`AbiWirePlan`](#abiwireplan) | Type | Resolved Tier-1 ABI wiring plan passed to `ModWasmBackend.instantiateMod` for one Wasm guest. |
| [`CrossGuestRoute`](#crossguestroute) | Type | Single resolved Tier-1 cross-mod ABI route mapping a consumer import `(abi_name, wasm_symbol)` to an upstream provider mod's Wasm export or native capability handler. |
| [`GroutMod`](#groutmod) | Effect | Unified Layer 2 mod coordination boundary effect (`effect [/attr/abi "grout.mod"]`). Discharges natively via `ModPhaseCtx.runWithGroutMod` or lowers to `"grout.mod"` Wasm imports. |
| [`HookPointAnchor`](#hookpointanchor) | Type | Tracks the primary `RegisteredHook` entity for a hook point so subsequent hooks record `OverridesHook`. |
| [`HostRefs`](#hostrefs) | Type | References to the host Meta-World, HookRegistry, and AssetServer operated on by `ModOrchestrator`. |
| [`ModDep`](#moddep) | Type | Owned runtime mod dependency entry inside a `ModManifest R`. |
| [`ModDepData`](#moddepdata) | Type | Target-neutral declarative dependency record for pure-Tess `mod.data.tess` files. |
| [`ModDiag`](#moddiag) | Type | Single structured diagnostic recorded in an `OrchestratorReport R`. |
| [`ModDiagKind`](#moddiagkind) | Type | Diagnostic category emitted by `ModOrchestrator` during DAG resolution, wiring, or unload. |
| [`ModHandle`](#modhandle) | Type | Unique 32-bit handle identifying a mod registered inside `ModOrchestrator`. |
| [`ModManifest`](#modmanifest) | Type | Owned runtime mod manifest parsed from `mod.data.tess`, `tess.mod` Wasm custom section, or constructed natively. |
| [`ModManifestData`](#modmanifestdata) | Type | Target-neutral declarative mod manifest schema for pure-Tess `mod.data.tess` files (loadable zero-copy via `/comptime/embedAsset` or `.tesspack` bundles). |
| [`ModOrchestrator`](#modorchestrator) | Type | Two-tier mod orchestrator coordinating Tier-1 DAG resolution & ABI wiring, Tier-2 `declare` -> `wire` -> `ready` mutual coordination, and relational `OwnedBy`/`DependsOn` unload. |
| [`ModPhase`](#modphase) | Type | Startup orchestration phase of `ModOrchestrator`. |
| [`ModPhaseCtx`](#modphasectx) | Type | Execution context passed to native extensions during `declare`, `wire`, `ready`, and `unload` phases. |
| [`ModPhaseFn`](#modphasefn) | Type | Phase callback signature for native extensions participating in `declare`, `wire`, `ready`, and `unload`. |
| [`ModSummary`](#modsummary) | Type | Lightweight non-recursive summary of one registered mod exposed to `ModPhaseCtx`. |
| [`ModWasmBackend`](#modwasmbackend) | Effect | Algebraic effect abstracting the host WebAssembly runtime (`EnvBuilder` / Wasmtime or JS host) so `ModOrchestrator` remains 100% freestanding across `native` and `wasm32`. |
| [`NativeExtensionDesc`](#nativeextensiondesc) | Type | Registration descriptor for a trusted native or built-in extension. |
| [`NativeServiceI32Fn`](#nativeservicei32fn) | Type | Type-erased native Tier-2 service callback `(ctx, arg0, arg1) -> I32`. |
| [`OrchestratorReport`](#orchestratorreport) | Type | Collection of structured diagnostics produced during DAG resolution and Tier-1 wiring. |
| [`ProvidedCapability`](#providedcapability) | Type | Meta-World component attached to capability entities linked via `ProvidesCap` and `OwnedBy`. |
| [`SemVer`](#semver) | Type | Semantic Version triple (`MAJOR.MINOR.PATCH`) matching `ExtensionMeta` version fields. |
| [`ServiceEntry`](#serviceentry) | Type | Tier-2 late-bound service descriptor published during Phase 1 (`declare`) and queried in Phase 2 (`wire`). |
| [`ServiceKind`](#servicekind) | Type | Storage category of a Tier-2 late-bound service registered during `.declare`. |
| [`VersionClause`](#versionclause) | Type | Single SemVer comparator clause inside a `VersionReq`. |
| [`VersionReq`](#versionreq) | Type | Compound SemVer requirement consisting of up to 4 comma-separated comparator clauses. |
| [`VersionReqOp`](#versionreqop) | Type | Comparison operator used by one SemVer requirement clause. |
| [`WasmModDesc`](#wasmmoddesc) | Type | Registration descriptor for a sandboxed WebAssembly guest mod. |
| [`modDiagKindName`](#moddiagkindname) | Function | Return a canonical short identifier string for a `ModDiagKind`. |
| [`mod_manifest_schema_version`](#mod_manifest_schema_version) | Constant | Current canonical `tess.mod` JSON schema version. |
| [`module_version`](#module_version) | Constant | Version tag of the `/grout/mod` module contract. |
| [`readModSection`](#readmodsection) | Function | Locate and return the embedded `tess.mod` custom section JSON bytes inside a `.wasm` binary, or `null`. |
| [`runNativeOnly`](#runnativeonly) | Function | Discharge `ModWasmBackend RM` for native-only hosts (fails cleanly if a `.wasm` mod is instantiated). |
| [`syncAssetRegistry`](#syncassetregistry) | Function | Sync `AssetRegistry` summary entity inside `MetaWorld` with `AssetServer`. |

## Effects

### `GroutMod`

```tess
GroutMod = effect
```

Unified Layer 2 mod coordination boundary effect (`effect [/attr/abi "grout.mod"]`).
Discharges natively via `ModPhaseCtx.runWithGroutMod` or lowers to `"grout.mod"` Wasm imports.

**Operations**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `currentPhase` | `fun () -> U32` | Return the current `ModPhase` discriminant (`0=declare`, `1=wire`, `2=ready`, `3=running`). |
| `isModLoaded` | `fun $R: Region, ptr R slice U8 -> Bool with [/mem/Read R]` | Return `true` when mod `id` is currently loaded and active. |
| `defineHookPoint` | `fun $R: Region, ptr R slice U8, U32, U32 -> U32 with [/mem/Read R]` | Define (or look up) a named Hook Chain point during `.declare`, returning its `HookPointId` raw value. |
| `attachHook` | `fun $R: Region, ptr R slice U8, U8, I32, $R1: Region, ptr R1 slice U8 -> U64 with [/mem/Read R, /mem/Read R1]` | Attach a guest hook export (`phase`: `0=before`, `1=around`, `2=after`) onto `point_name`. |
| `publishService` | `fun $R: Region, ptr R slice U8, $R1: Region, ptr R1 slice U8 -> Bool with [/mem/Read R, /mem/Read R1]` | Publish a Tier-2 late-bound guest service endpoint during `.declare`, returning `true` on success. |
| `hasService` | `fun $R: Region, ptr R slice U8 -> Bool with [/mem/Read R]` | Return `true` when Tier-2 service `service_name` has been published by any active mod. |
| `callServiceI32` | `fun $R: Region, ptr R slice U8, I32, I32 -> I32 with [/mem/Read R]` | Invoke a Tier-2 late-bound service `(arg0, arg1) -> I32` published by a native or Wasm peer. |

### `ModWasmBackend`

```tess
ModWasmBackend = effect Region
```

Algebraic effect abstracting the host WebAssembly runtime (`EnvBuilder` / Wasmtime or JS host)
so `ModOrchestrator` remains 100% freestanding across `native` and `wasm32`.

**Operations**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `instantiateMod` | `fun ptr Self slice U8, ptr Self slice U8, ptr Self (AbiManifest Self), ptr Self (AbiWirePlan Self), struct { .owner_id: U32 = 0, .default_policy: enum [Attr backing U8] { .allow = 0, .deny = 1, .mock = 2, .attenuate = 3 } = .deny, .allow_fs_read: Bool = false, .allow_fs_write: Bool = false, .allow_net: Bool = false, .allow_ecs_write: Bool = true, .allow_gpu: Bool = false, .policy_hash: U64 = 0 }, U32, I32 -> U32 with [/ctrl/Err, /mem/Read Self, /mem/Write Self, Alloc Self]` | Validate and instantiate a Wasm mod using its binary, parsed `AbiManifest`, resolved Tier-1 `AbiWirePlan`, `PermissionPolicy`, `owner_id`, and `dep_rank`, returning a non-zero `guest_id`. |
| `callModPhase` | `fun U32, ptr 'Constant slice U8 -> () with [/ctrl/Err, /mem/Read Self, /mem/Write Self, Alloc Self]` | Invoke a zero-argument lifecycle or phase export on `guest_id` (such as `"mod_declare"`). |
| `callModServiceI32` | `fun U32, ptr Self slice U8, I32, I32 -> I32 with [/ctrl/Err, /mem/Read Self, /mem/Write Self, Alloc Self]` | Invoke a Tier-2 late-bound guest service export `(I32, I32) -> I32` on `guest_id`. |
| `dropMod` | `fun U32 -> () with [/mem/Read Self, /mem/Write Self, Alloc Self]` | Drop the live Wasm instance and detach bridge state for `guest_id`. |

## Types

### `AbiWirePlan`

```tess
AbiWirePlan : fun R: Region -> Type
```

Resolved Tier-1 ABI wiring plan passed to `ModWasmBackend.instantiateMod` for one Wasm guest.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.routes` | `ArrayList R (CrossGuestRoute R)` | Cross-mod ABI forwarding routes to install on the consumer guest's `EnvBuilder`. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `AbiWirePlan R` | Empty wiring plan. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (AbiWirePlan R) -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Release all routes and owned buffers in this plan. |
| `len` | `fun $Rs: Region, self: ptr Rs (AbiWirePlan R) -> USize with [/mem/Read Rs]` | Return the number of resolved cross-mod ABI routes. |
| `findRoute` | `fun $Rs: Region, self: ptr Rs (AbiWirePlan R), $Ra: Region, abi_name: ptr Ra slice U8, $Ro: Region, op_name: ptr Ro slice U8 -> opt ptr R (CrossGuestRoute R) with [/mem/Read R, /mem/Read Rs, /mem/Read Ra, /mem/Read Ro]` | Look up a resolved route by `(abi_name, op_name)`, or `null`. |

### `CrossGuestRoute`

```tess
CrossGuestRoute : fun R: Region -> Type
```

Single resolved Tier-1 cross-mod ABI route mapping a consumer import `(abi_name, wasm_symbol)`
to an upstream provider mod's Wasm export or native capability handler.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.abi_name` | `ArrayList R U8` | Boundary ABI capability namespace (e.g. `"mod_a.api"`). |
| `.op_name` | `ArrayList R U8` | Tess effect operation name. |
| `.wasm_symbol` | `ArrayList R U8` | Lowered Wasm import symbol name (e.g. `"compute"` or `"compute$mem1"`). |
| `.provider_mod_id` | `ArrayList R U8` | Upstream provider mod identifier. |
| `.provider_guest_id` | `U32` | Live provider Wasm guest ID (`0` when `provider_is_native` is `true`). |
| `.provider_is_native` | `Bool` | Whether the provider is a native extension rather than a Wasm guest. |
| `.provider_export` | `ArrayList R U8` | Resolved export symbol name on the provider Wasm guest. |
| `.wasm_params` | `ArrayList R enum [Attr backing U8] { .i32 = 0, .i64 = 1, .f32 = 2, .f64 = 3, .v128 = 4, .exnref = 5, .other = 6 }` | Lowered WebAssembly parameter types. |
| `.wasm_results` | `ArrayList R enum [Attr backing U8] { .i32 = 0, .i64 = 1, .f32 = 2, .f64 = 3, .v128 = 4, .exnref = 5, .other = 6 }` | Lowered WebAssembly result types. |
| `.slice_slot_mask` | `U32` | Bitmask of Memory 0 `(ptr, len)` slice parameter slots for cross-guest marshaling. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $Rs: Region, self: ptr Rs (CrossGuestRoute R) -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Release all owned buffers in this route descriptor. |

### `HookPointAnchor`

```tess
HookPointAnchor : fun RM: Region -> Type
```

Tracks the primary `RegisteredHook` entity for a hook point so subsequent hooks record `OverridesHook`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.name` | `ArrayList RM U8` | Hook point name. |
| `.point_id` | `HookPointId` | Layer 1 `HookPointId`. |
| `.first_hook_entity` | `opt EntityId` | First hook entity attached to this point (target for `OverridesHook` edges). |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $Rs: Region, self: ptr Rs (HookPointAnchor RM) -> () with [/mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Write Rs, Alloc RM]` | Release the owned name buffer. |

### `HostRefs`

```tess
HostRefs : fun RM: Region -> Type
```

References to the host Meta-World, HookRegistry, and AssetServer operated on by `ModOrchestrator`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.meta` | `ptr RM (MetaWorld RM)` | Host/App Meta-World tracking extensions, hooks, packs, and relations. |
| `.hooks` | `ptr RM (HookRegistry RM)` | Shared Layer 1 Hook Registry backing schedule and cross-mod Hook Chains. |
| `.assets` | `ptr RM (AssetServer RM)` | Layer 2 AssetServer mounting mod `.tesspack` bundles and blobs. |

### `ModDep`

```tess
ModDep : fun R: Region -> Type
```

Owned runtime mod dependency entry inside a `ModManifest R`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.id` | `ArrayList R U8` | Target mod identifier. |
| `.version_req_raw` | `ArrayList R U8` | Raw SemVer requirement text as declared in the manifest. |
| `.version_req` | `VersionReq` | Parsed SemVer requirement used during Tier-1 DAG validation. |
| `.optional` | `Bool` | Whether this dependency is optional. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $Rs: Region, self: ptr Rs (ModDep R) -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Release all owned string buffers in this dependency entry. |
| `clone` | `fun $Rs: Region, self: ptr Rs (ModDep R) -> ModDep R with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, Alloc R]` | Deep-copy this dependency entry into region `R`. |
| `idSlice` | `fun $Rs: Region, self: ptr Rs (ModDep R) -> ptr R slice U8 with [/mem/Read Rs]` | Borrow the dependency mod identifier as a UTF-8 slice. |
| `versionReqSlice` | `fun $Rs: Region, self: ptr Rs (ModDep R) -> ptr R slice U8 with [/mem/Read Rs]` | Borrow the raw SemVer requirement text as a UTF-8 slice. |

### `ModDepData`

```tess
ModDepData = ModDepData
```

Target-neutral declarative dependency record for pure-Tess `mod.data.tess` files.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.id` | `RelStr` | Unique identifier of the dependency mod. |
| `.version_req` | `RelStr` | SemVer constraint string (e.g. `"^1.0.0"`, `">=0.2.0, <1.0.0"`, or `"*"`). |
| `.optional` | `Bool` | When `true`, absence of this dependency is tolerated rather than failing DAG resolution. |

### `ModDiag`

```tess
ModDiag : fun R: Region -> Type
```

Single structured diagnostic recorded in an `OrchestratorReport R`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.kind` | `ModDiagKind` | Diagnostic category. |
| `.mod_id` | `ArrayList R U8` | Affected mod identifier (or cycle summary subject). |
| `.detail` | `ArrayList R U8` | Human-readable diagnostic explanation. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $Rs: Region, self: ptr Rs (ModDiag R) -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Release owned string buffers for this diagnostic. |

### `ModDiagKind`

```tess
ModDiagKind = ModDiagKind
```

Diagnostic category emitted by `ModOrchestrator` during DAG resolution, wiring, or unload.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.duplicate_mod_id` | `0` | Two registered mods share the same manifest `id`. |
| `.missing_dependency` | `1` | A required dependency mod is missing from the orchestrator. |
| `.version_mismatch` | `2` | A dependency mod is present but its SemVer does not satisfy the declared `VersionReq`. |
| `.dependency_cycle` | `3` | A directed cycle was detected in the Tier-1 dependency graph. |
| `.duplicate_capability_provider` | `4` | Two mods declare the same ABI effect namespace in `.provides`. |
| `.unordered_capability_dep` | `5` | A mod imports a capability provided by another mod not ordered earlier in the DAG. |
| `.missing_export` | `6` | A provider Wasm mod does not export a symbol required by a dependent mod's capability op. |
| `.signature_mismatch` | `7` | A provider export's Wasm signature does not match the consumer's capability op signature. |
| `.capability_denied` | `8` | A mod requests or imports a capability denied by its `PermissionPolicy`. |
| `.has_dependents` | `9` | An unload was rejected because active dependent mods still depend on this mod. |

### `ModHandle`

```tess
ModHandle = newtype U32
```

Unique 32-bit handle identifying a mod registered inside `ModOrchestrator`.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `invalid` | `ModHandle` | Sentinel invalid mod handle (`0`). |
| `raw` | `fun self: ModHandle -> U32` | Return the underlying 32-bit handle value. |
| `isValid` | `fun self: ModHandle -> Bool` | Return `true` when this handle is non-zero. |

### `ModManifest`

```tess
ModManifest : fun R: Region -> Type
```

Owned runtime mod manifest parsed from `mod.data.tess`, `tess.mod` Wasm custom section, or constructed natively.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.schema_version` | `U32` | Manifest schema version (currently `1`). |
| `.id` | `ArrayList R U8` | Globally unique mod identifier. |
| `.version` | `SemVer` | Parsed SemVer version of this mod. |
| `.entry` | `ArrayList R U8` | Relative entry path declared by the mod. |
| `.deps` | `ArrayList R (ModDep R)` | Declared required and optional mod dependencies. |
| `.provides` | `ArrayList R (ArrayList R U8)` | ABI capability namespaces (`effect [/attr/abi "..."]`) exported by this mod. |
| `.requested_caps` | `ArrayList R (ArrayList R U8)` | Host or upstream capability namespaces requested by this mod. |
| `.assets` | `ArrayList R (ArrayList R U8)` | `.tesspack` asset bundle paths declared by this mod. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun $Ri: Region, id: ptr Ri slice U8, version: SemVer -> ModManifest R with [/ctrl/Err, /mem/Read R, /mem/Read Ri, /mem/Write R, Alloc R]` | Construct a minimal programmatic `ModManifest` with `id` and `version`. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (ModManifest R) -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Release all heap buffers owned by this manifest. |
| `clone` | `fun $Rs: Region, self: ptr Rs (ModManifest R) -> ModManifest R with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, Alloc R]` | Deep-copy this `ModManifest` into region `R`. |
| `idSlice` | `fun $Rs: Region, self: ptr Rs (ModManifest R) -> ptr R slice U8 with [/mem/Read Rs]` | Borrow this mod's identifier as a UTF-8 slice. |
| `entrySlice` | `fun $Rs: Region, self: ptr Rs (ModManifest R) -> ptr R slice U8 with [/mem/Read Rs]` | Borrow this mod's entry path as a UTF-8 slice. |
| `setEntry` | `fun $Rs: Region, self: ptr Rs (ModManifest R), $Re: Region, entry: ptr Re slice U8 -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Re, Alloc R]` | Set or replace this mod's entry path. |
| `addDep` | `fun $Rs: Region, self: ptr Rs (ModManifest R), $Rd: Region, dep_id: ptr Rd slice U8, $Rv: Region, version_req: ptr Rv slice U8 -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Rd, Alloc R, /mem/Read Rv]` | Add a required dependency on `dep_id` matching SemVer constraint `version_req`. |
| `addOptionalDep` | `fun $Rs: Region, self: ptr Rs (ModManifest R), $Rd: Region, dep_id: ptr Rd slice U8, $Rv: Region, version_req: ptr Rv slice U8 -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Rd, Alloc R, /mem/Read Rv]` | Add an optional dependency on `dep_id` matching SemVer constraint `version_req`. |
| `addDepWithFlag` | `fun $Rs: Region, self: ptr Rs (ModManifest R), $Rd: Region, dep_id: ptr Rd slice U8, $Rv: Region, version_req: ptr Rv slice U8, optional: Bool -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Rd, Alloc R, /mem/Read Rv]` | Add a dependency entry with explicit `optional` flag. |
| `addProvides` | `fun $Rs: Region, self: ptr Rs (ModManifest R), $Ra: Region, abi_name: ptr Ra slice U8 -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Ra, Alloc R]` | Declare an ABI effect namespace provided by this mod (e.g. `"mod_a.api"`). |
| `addRequestedCap` | `fun $Rs: Region, self: ptr Rs (ModManifest R), $Rc: Region, cap_name: ptr Rc slice U8 -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Rc, Alloc R]` | Declare a host or upstream capability namespace requested by this mod. |
| `addAsset` | `fun $Rs: Region, self: ptr Rs (ModManifest R), $Ra: Region, asset_path: ptr Ra slice U8 -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Ra, Alloc R]` | Declare a `.tesspack` asset bundle path associated with this mod. |
| `providesCapability` | `fun $Rs: Region, self: ptr Rs (ModManifest R), $Ra: Region, abi_name: ptr Ra slice U8 -> Bool with [/mem/Read R, /mem/Read Rs, /mem/Read Ra]` | Return `true` when this mod declares `abi_name` in `.provides`. |
| `requestsCapability` | `fun $Rs: Region, self: ptr Rs (ModManifest R), $Rc: Region, cap_name: ptr Rc slice U8 -> Bool with [/mem/Read R, /mem/Read Rs, /mem/Read Rc]` | Return `true` when this mod declares `cap_name` in `.requested_caps`. |
| `findDep` | `fun $Rs: Region, self: ptr Rs (ModManifest R), $Rd: Region, dep_id: ptr Rd slice U8 -> opt ptr R (ModDep R) with [/mem/Read R, /mem/Read Rs, /mem/Read Rd]` | Look up a declared dependency by `dep_id`, or return `null`. |
| `validate` | `fun $Rs: Region, self: ptr Rs (ModManifest R) -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs]` | Validate structural invariants (non-empty ID, no self-dependency, no duplicate dep IDs). |
| `fromData` | `fun $Rd: Region, data: ptr Rd ModManifestData -> ModManifest R with [/ctrl/Err, /mem/Read R, /mem/Read Rd, /mem/Write R, Alloc R]` | Construct an owned `ModManifest R` from a zero-copy `ModManifestData` (loaded via `/comptime/embedAsset` or a `.tesspack` bundle). |
| `parseJson` | `fun $Rj: Region, json_bytes: ptr Rj slice U8 -> ModManifest R with [/ctrl/Err, /mem/Read R, /mem/Read Rj, /mem/Write R, Alloc R]` | Parse a canonical `tess.mod` JSON payload into an owned `ModManifest R`. |
| `parseFromWasm` | `fun $Rw: Region, wasm_bytes: ptr Rw slice U8 -> opt (ModManifest R) with [/ctrl/Err, /mem/Read R, /mem/Read Rw, /mem/Write R, Alloc R]` | Extract and parse the embedded `tess.mod` custom section from a `.wasm` binary, or return `null`. |
| `toJson` | `fun $Rs: Region, self: ptr Rs (ModManifest R), $Ro: Region, $Ra: Region, out: ptr Ro (ArrayList Ra U8) -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Read Ro, /mem/Read Ra, /mem/Write Ro, /mem/Write Ra, Alloc Ra]` | Serialize this manifest into canonical `tess.mod` UTF-8 JSON bytes inside `out`. |

### `ModManifestData`

```tess
ModManifestData = ModManifestData
```

Target-neutral declarative mod manifest schema for pure-Tess `mod.data.tess` files
(loadable zero-copy via `/comptime/embedAsset` or `.tesspack` bundles).

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.id` | `RelStr` | Globally unique mod identifier (e.g. `"demo.combat"`). |
| `.version` | `RelStr` | Mod semantic version string (`"MAJOR.MINOR.PATCH"`). |
| `.entry` | `RelStr` | Relative source or artifact entry path. |
| `.deps` | `RelSlice ModDepData` | Required and optional mod dependencies. |
| `.provides` | `RelSlice RelStr` | ABI effect namespaces exported by this mod for Tier-1 cross-mod wiring. |
| `.requested_caps` | `RelSlice RelStr` | Host or upstream mod capability namespaces requested by this mod. |
| `.assets` | `RelSlice RelStr` | `.tesspack` asset bundle paths or virtual asset mounts declared by this mod. |

### `ModOrchestrator`

```tess
ModOrchestrator : fun RM: Region -> Type
```

Two-tier mod orchestrator coordinating Tier-1 DAG resolution & ABI wiring, Tier-2
`declare` -> `wire` -> `ready` mutual coordination, and relational `OwnedBy`/`DependsOn` unload.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.mods` | `ArrayList RM (ModRecord RM)` | All registered mod records. |
| `.topo_order` | `ArrayList RM USize` | Computed topological load order (indices into `.mods`). |
| `.cap_providers` | `ArrayList RM (CapProviderEntry RM)` | Capability provider registry mapping ABI namespaces to owning mod slots. |
| `.shared` | `opt ptr RM struct { .services: ArrayList RM (ServiceEntry RM) = ArrayList RM (ServiceEntry RM) { .data: null, .count: 0, .capacity: 0 }, .hook_anchors: ArrayList RM (HookPointAnchor RM) = ArrayList RM (HookPointAnchor RM) { .data: null, .count: 0, .capacity: 0 }, .summaries: ArrayList RM (ModSummary RM) = ArrayList RM (ModSummary RM) { .data: null, .count: 0, .capacity: 0 }, .sealed: Bool = false, .asset_reg_entity: opt EntityId = null }` | Heap-allocated shared phase tables in `RM` so `ModPhaseCtx` borrows genuine `ptr RM` pointers. |
| `.next_handle` | `U32` | Next unique mod handle counter. |
| `.next_owner_id` | `U32` | Next unique extension owner ID counter (`1..`). |
| `.next_reg_order` | `U32` | Next registration sequence counter for deterministic Kahn tie-breaking. |
| `.phase` | `ModPhase` | Current orchestration lifecycle phase. |
| `.bootstrapped` | `Bool` | True after `bootstrap` completes successfully. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun () -> ModOrchestrator RM with [/ctrl/Err, /mem/Read RM, /mem/Write RM, Alloc RM]` | Initialize an empty `ModOrchestrator`. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (ModOrchestrator RM) -> () with [/mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Write Rs, Alloc RM]` | Release all orchestrator tables, manifests, wire plans, and services. |
| `registerNative` | `fun $Rs: Region, self: ptr Rs (ModOrchestrator RM), desc: struct { .manifest: ModManifest RM, .kind: enum [Attr backing U8] { .builtin = 0, .native = 1, .wasm = 2 } = .native, .policy: struct { .owner_id: U32 = 0, .default_policy: enum [Attr backing U8] { .allow = 0, .deny = 1, .mock = 2, .attenuate = 3 } = .deny, .allow_fs_read: Bool = false, .allow_fs_write: Bool = false, .allow_net: Bool = false, .allow_ecs_write: Bool = true, .allow_gpu: Bool = false, .policy_hash: U64 = 0 } = struct { .owner_id: U32 = 0, .default_policy: enum [Attr backing U8] { .allow = 0, .deny = 1, .mock = 2, .attenuate = 3 } = .deny, .allow_fs_read: Bool = false, .allow_fs_write: Bool = false, .allow_net: Bool = false, .allow_ecs_write: Bool = true, .allow_gpu: Bool = false, .policy_hash: U64 = 0 } { .default_policy: .allow, .allow_ecs_write: true, .owner_id: 0, .allow_fs_read: false, .allow_fs_write: false, .allow_net: false, .allow_gpu: false, .policy_hash: 0 }, .user_ctx: opt ptr RM Opaque = null, .on_declare: opt ptr 'Constant (fun ptr RM (ModPhaseCtx RM), opt ptr RM Opaque -> () with [/ctrl/Err, /mem/Read RM, /mem/Write RM, Alloc RM, ModWasmBackend RM]) = null, .on_wire: opt ptr 'Constant (fun ptr RM (ModPhaseCtx RM), opt ptr RM Opaque -> () with [/ctrl/Err, /mem/Read RM, /mem/Write RM, Alloc RM, ModWasmBackend RM]) = null, .on_ready: opt ptr 'Constant (fun ptr RM (ModPhaseCtx RM), opt ptr RM Opaque -> () with [/ctrl/Err, /mem/Read RM, /mem/Write RM, Alloc RM, ModWasmBackend RM]) = null, .on_unload: opt ptr 'Constant (fun ptr RM (ModPhaseCtx RM), opt ptr RM Opaque -> () with [/ctrl/Err, /mem/Read RM, /mem/Write RM, Alloc RM, ModWasmBackend RM]) = null } -> ModHandle with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Write Rs, Alloc RM]` | Register a trusted native or built-in extension before `bootstrap`. |
| `registerWasm` | `fun $Rs: Region, self: ptr Rs (ModOrchestrator RM), desc: (do ByteBuf = ArrayList RM U8; struct { .manifest: opt (ModManifest RM) = null, .wasm_bytes: ArrayList RM U8 = ArrayList RM U8 { .data: null, .count: 0, .capacity: 0 }, .sidecar_abi_json: ArrayList RM U8 = ArrayList RM U8 { .data: null, .count: 0, .capacity: 0 }, .policy: struct { .owner_id: U32 = 0, .default_policy: enum [Attr backing U8] { .allow = 0, .deny = 1, .mock = 2, .attenuate = 3 } = .deny, .allow_fs_read: Bool = false, .allow_fs_write: Bool = false, .allow_net: Bool = false, .allow_ecs_write: Bool = true, .allow_gpu: Bool = false, .policy_hash: U64 = 0 } = struct { .owner_id: U32 = 0, .default_policy: enum [Attr backing U8] { .allow = 0, .deny = 1, .mock = 2, .attenuate = 3 } = .deny, .allow_fs_read: Bool = false, .allow_fs_write: Bool = false, .allow_net: Bool = false, .allow_ecs_write: Bool = true, .allow_gpu: Bool = false, .policy_hash: U64 = 0 } { .default_policy: .deny, .allow_ecs_write: true, .owner_id: 0, .allow_fs_read: false, .allow_fs_write: false, .allow_net: false, .allow_gpu: false, .policy_hash: 0 } }) -> ModHandle with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Write Rs, Alloc RM]` | Register a sandboxed WebAssembly guest mod before `bootstrap`. If `desc.manifest` is `null`, extracts the embedded `tess.mod` custom section automatically. |
| `findModSlot` | `fun $Rs: Region, self: ptr Rs (ModOrchestrator RM), $Ri: Region, id: ptr Ri slice U8 -> opt USize with [/mem/Read RM, /mem/Read Rs, /mem/Read Ri]` | Look up the slot index of an active mod by string `id`, or `null`. |
| `isModActive` | `fun $Rs: Region, self: ptr Rs (ModOrchestrator RM), $Ri: Region, id: ptr Ri slice U8 -> Bool with [/mem/Read RM, /mem/Read Rs, /mem/Read Ri]` | Return `true` when mod `id` is currently active. |
| `activeModCount` | `fun $Rs: Region, self: ptr Rs (ModOrchestrator RM) -> USize with [/mem/Read RM, /mem/Read Rs]` | Return the number of currently active mods. |
| `modEntity` | `fun $Rs: Region, self: ptr Rs (ModOrchestrator RM), $Ri: Region, id: ptr Ri slice U8 -> opt EntityId with [/mem/Read RM, /mem/Read Rs, /mem/Read Ri]` | Return the Meta-World `EntityId` for active mod `id`, or `null`. |
| `modOwnerId` | `fun $Rs: Region, self: ptr Rs (ModOrchestrator RM), $Ri: Region, id: ptr Ri slice U8 -> opt U32 with [/mem/Read RM, /mem/Read Rs, /mem/Read Ri]` | Return the assigned `owner_id` for active mod `id`, or `null`. |
| `modDepRank` | `fun $Rs: Region, self: ptr Rs (ModOrchestrator RM), $Ri: Region, id: ptr Ri slice U8 -> opt I32 with [/mem/Read RM, /mem/Read Rs, /mem/Read Ri]` | Return the computed topological `dep_rank` for active mod `id`, or `null`. |
| `modGuestId` | `fun $Rs: Region, self: ptr Rs (ModOrchestrator RM), $Ri: Region, id: ptr Ri slice U8 -> opt U32 with [/mem/Read RM, /mem/Read Rs, /mem/Read Ri]` | Return the assigned Wasm `guest_id` for active mod `id`, or `null`. |
| `modWirePlan` | `fun $Rs: Region, self: ptr Rs (ModOrchestrator RM), $Ri: Region, id: ptr Ri slice U8 -> opt ptr RM (AbiWirePlan RM) with [/mem/Read RM, /mem/Read Rs, /mem/Read Ri]` | Borrow the resolved Tier-1 `AbiWirePlan` for active Wasm mod `id`, or `null`. |
| `modPolicy` | `fun $Rs: Region, self: ptr Rs (ModOrchestrator RM), $Ri: Region, id: ptr Ri slice U8 -> opt struct { .owner_id: U32 = 0, .default_policy: enum [Attr backing U8] { .allow = 0, .deny = 1, .mock = 2, .attenuate = 3 } = .deny, .allow_fs_read: Bool = false, .allow_fs_write: Bool = false, .allow_net: Bool = false, .allow_ecs_write: Bool = true, .allow_gpu: Bool = false, .policy_hash: U64 = 0 } with [/mem/Read RM, /mem/Read Rs, /mem/Read Ri]` | Return the `PermissionPolicy` attached to active mod `id`, or `null`. |
| `modAbiManifest` | `fun $Rs: Region, self: ptr Rs (ModOrchestrator RM), $Ri: Region, id: ptr Ri slice U8 -> opt ptr RM (AbiManifest RM) with [/mem/Read RM, /mem/Read Rs, /mem/Read Ri]` | Borrow the parsed Schema v2 `AbiManifest` for active Wasm mod `id`, or `null`. |
| `setRegistriesSealed` | `fun $Rs: Region, self: ptr Rs (ModOrchestrator RM), sealed: Bool -> () with [/mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Write Rs]` | Toggle the Tier-2 registry-sealed flag (used by `/grout/reload` around single-mod `declare`/`wire`). |
| `detachOwnerForReload` | `fun $Rs: Region, self: ptr Rs (ModOrchestrator RM), host: struct { .meta: ptr RM (MetaWorld RM), .hooks: ptr RM (HookRegistry RM), .assets: ptr RM (AssetServer RM) }, $Ri: Region, mod_id: ptr Ri slice U8 -> () with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Write Rs, /mem/Read Ri, Alloc RM]` | Detach an active mod's Layer 1 hooks, Meta-World `RegisteredHook` entities, and Tier-2 services in preparation for hot reload while preserving its Meta-World mod entity, `DependsOn` edges, and mounted packs. |
| `commitWasmReload` | `fun $Rs: Region, self: ptr Rs (ModOrchestrator RM), host: struct { .meta: ptr RM (MetaWorld RM), .hooks: ptr RM (HookRegistry RM), .assets: ptr RM (AssetServer RM) }, $Ri: Region, mod_id: ptr Ri slice U8, new_guest_id: U32, $Rw: Region, new_wasm_bytes: ptr Rw slice U8, new_abi_in: AbiManifest RM -> () with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Write Rs, /mem/Read Ri, Alloc RM, /mem/Read Rw]` | Commit a hot-reloaded Wasm instance, binary, and parsed `AbiManifest` into an active mod record. |
| `findModPhaseExport` | `fun $Rs: Region, self: ptr Rs (ModOrchestrator RM), $Ri: Region, mod_id: ptr Ri slice U8, primary: ptr 'Constant slice U8, fallback: ptr 'Constant slice U8 -> opt ptr 'Constant slice U8 with [/mem/Read RM, /mem/Read Rs, /mem/Read Ri]` | Find a phase export name (`primary` or `fallback`) on an active Wasm mod's `AbiManifest`. |
| `currentPhase` | `fun $Rs: Region, self: ptr Rs (ModOrchestrator RM) -> ModPhase with [/mem/Read Rs]` | Return the current orchestration `ModPhase`. |
| `isSealed` | `fun $Rs: Region, self: ptr Rs (ModOrchestrator RM) -> Bool with [/mem/Read RM, /mem/Read Rs]` | Return `true` when Tier-2 registries have been sealed prior to Phase 3 (`ready`). |
| `hasService` | `fun $Rs: Region, self: ptr Rs (ModOrchestrator RM), $Rn: Region, name: ptr Rn slice U8 -> Bool with [/mem/Read RM, /mem/Read Rs, /mem/Read Rn]` | Return `true` when Tier-2 service `name` is currently published. |
| `topoOrderSlice` | `fun $Rs: Region, self: ptr Rs (ModOrchestrator RM) -> ptr RM slice USize with [/mem/Read Rs]` | Borrow the computed topological load order (indices into registered mods). |
| `modIdAt` | `fun $Rs: Region, self: ptr Rs (ModOrchestrator RM), slot: USize -> ptr RM slice U8 with [/mem/Read RM, /mem/Read Rs]` | Borrow the mod identifier at slot index `slot`. |
| `resolveGraph` | `fun $Rs: Region, self: ptr Rs (ModOrchestrator RM) -> OrchestratorReport RM with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Write Rs, Alloc RM]` | Validate manifests, SemVer constraints, duplicate IDs/providers, and compute the deterministic topological load order (`dep_rank` and `topo_order`). |
| `bootstrap` | `fun $Rs: Region, self: ptr Rs (ModOrchestrator RM), host: struct { .meta: ptr RM (MetaWorld RM), .hooks: ptr RM (HookRegistry RM), .assets: ptr RM (AssetServer RM) } -> OrchestratorReport RM with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Write Rs, Alloc RM, ModWasmBackend RM]` | Execute the full two-tier bootstrap lifecycle: Tier-1 DAG resolution and SemVer checks, Host Meta-World entity/relation spawning, Tier-1 cross-mod ABI wiring and Wasm instantiation, and Tier-2 deterministic `declare` -> `wire` -> seal -> `ready` phases. |
| `unloadMod` | `fun $Rs: Region, self: ptr Rs (ModOrchestrator RM), host: struct { .meta: ptr RM (MetaWorld RM), .hooks: ptr RM (HookRegistry RM), .assets: ptr RM (AssetServer RM) }, $Ri: Region, mod_id: ptr Ri slice U8, cascade: Bool -> USize with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Write Rs, /mem/Read Ri, Alloc RM, ModWasmBackend RM]` | Cleanly unload mod `mod_id` using Meta-World `DependsOn` and `OwnedBy` queries. |
| `unloadAll` | `fun $Rs: Region, self: ptr Rs (ModOrchestrator RM), host: struct { .meta: ptr RM (MetaWorld RM), .hooks: ptr RM (HookRegistry RM), .assets: ptr RM (AssetServer RM) } -> USize with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Write Rs, Alloc RM, ModWasmBackend RM]` | Unload all remaining active mods in reverse topological order. |

### `ModPhase`

```tess
ModPhase = ModPhase
```

Startup orchestration phase of `ModOrchestrator`.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.declare` | `0` | Phase 1: mods register components, hook points, asset schemas, and late-bound services. |
| `.wire` | `1` | Phase 2: mods query optional peer services and attach cross-mod Hook Chain interceptors. |
| `.ready` | `2` | Phase 3: registries are sealed and mods finalize startup invariants. |
| `.running` | `3` | Steady-state runtime execution after bootstrap completes. |

### `ModPhaseCtx`

```tess
ModPhaseCtx : fun RM: Region -> Type
```

Execution context passed to native extensions during `declare`, `wire`, `ready`, and `unload` phases.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.host` | `struct { .meta: ptr RM (MetaWorld RM), .hooks: ptr RM (HookRegistry RM), .assets: ptr RM (AssetServer RM) }` | Host Meta-World, HookRegistry, and AssetServer references. |
| `.services` | `ptr RM (ArrayList RM (ServiceEntry RM))` | Shared Tier-2 late-bound service table. |
| `.hook_anchors` | `ptr RM (ArrayList RM (HookPointAnchor RM))` | Shared hook-point anchor table for `OverridesHook` relation tracking. |
| `.summaries` | `ptr RM (ArrayList RM (ModSummary RM))` | Shared active mod summaries table. |
| `.sealed` | `ptr RM Bool` | Pointer to orchestrator registry-sealed flag. |
| `.asset_reg_entity` | `ptr RM opt EntityId` | Pointer to optional Meta-World `AssetRegistry` summary entity. |
| `.phase` | `ModPhase` | Currently executing startup phase. |
| `.owner_id` | `U32` | Owner ID of the mod currently executing. |
| `.dep_rank` | `I32` | Topological dependency rank of the mod currently executing. |
| `.entity` | `EntityId` | Meta-World entity of the mod currently executing. |
| `.guest_id` | `U32` | Wasm guest ID of the mod currently executing (`0` for native extensions). |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `currentPhase` | `fun $Rs: Region, self: ptr Rs (ModPhaseCtx RM) -> ModPhase with [/mem/Read Rs]` | Return the current startup orchestration phase. |
| `ownerId` | `fun $Rs: Region, self: ptr Rs (ModPhaseCtx RM) -> U32 with [/mem/Read Rs]` | Return the active mod's numeric `owner_id`. |
| `depRank` | `fun $Rs: Region, self: ptr Rs (ModPhaseCtx RM) -> I32 with [/mem/Read Rs]` | Return the active mod's computed topological `dep_rank`. |
| `modEntity` | `fun $Rs: Region, self: ptr Rs (ModPhaseCtx RM) -> EntityId with [/mem/Read Rs]` | Return the active mod's Meta-World `EntityId`. |
| `metaPtr` | `fun $Rs: Region, self: ptr Rs (ModPhaseCtx RM) -> ptr RM (MetaWorld RM) with [/mem/Read Rs]` | Borrow the Host `MetaWorld`. |
| `hooksPtr` | `fun $Rs: Region, self: ptr Rs (ModPhaseCtx RM) -> ptr RM (HookRegistry RM) with [/mem/Read Rs]` | Borrow the shared Layer 1 `HookRegistry`. |
| `assetsPtr` | `fun $Rs: Region, self: ptr Rs (ModPhaseCtx RM) -> ptr RM (AssetServer RM) with [/mem/Read Rs]` | Borrow the Layer 2 `AssetServer`. |
| `isModLoaded` | `fun $Rs: Region, self: ptr Rs (ModPhaseCtx RM), $Ri: Region, id: ptr Ri slice U8 -> Bool with [/mem/Read RM, /mem/Read Rs, /mem/Read Ri]` | Return `true` when mod `id` is currently loaded and active. |
| `modVersion` | `fun $Rs: Region, self: ptr Rs (ModPhaseCtx RM), $Ri: Region, id: ptr Ri slice U8 -> opt SemVer with [/mem/Read RM, /mem/Read Rs, /mem/Read Ri]` | Return the SemVer of active mod `id`, or `null` if not loaded. |
| `modDepRank` | `fun $Rs: Region, self: ptr Rs (ModPhaseCtx RM), $Ri: Region, id: ptr Ri slice U8 -> opt I32 with [/mem/Read RM, /mem/Read Rs, /mem/Read Ri]` | Return the topological `dep_rank` of active mod `id`, or `null` if not loaded. |
| `defineHookPoint` | `fun $Rs: Region, self: ptr Rs (ModPhaseCtx RM), $Rn: Region, name: ptr Rn slice U8, in_size: U32, out_size: U32 -> HookPointId with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Read Rn, Alloc RM]` | Define (or look up) a raw named Hook Chain point during `.declare` (fails if registries are sealed). |
| `defineTypedHookPoint` | `fun $Rs: Region, self: ptr Rs (ModPhaseCtx RM), In: Type, Out: Type, $Rn: Region, name: ptr Rn slice U8 -> HookPoint In Out with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, Alloc RM, /mem/Read Rn]` | Define (or look up) a typed `/ext/HookPoint In Out` during `.declare`. |
| `attachNativeBefore` | `fun $Rs: Region, self: ptr Rs (ModPhaseCtx RM), In: Type, Out: Type, $Rn: Region, point_name: ptr Rn slice U8, priority: I32, f: ptr 'Constant (fun In -> In with [/ctrl/Err]) -> HookHandle with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, Alloc RM, /mem/Read Rn]` | Attach a stateless native `before` interceptor to `point_name`, recording `RegisteredHook`, `OwnedBy`, and `OverridesHook`. |
| `attachNativeBeforeCtx` | `fun $Rs: Region, self: ptr Rs (ModPhaseCtx RM), In: Type, Out: Type, $Rn: Region, point_name: ptr Rn slice U8, priority: I32, $Ctx: Type, ctx: ptr RM Ctx, f: ptr 'Constant (fun ptr RM Ctx, In -> In with [/ctrl/Err, /mem/Read RM, /mem/Write RM, Alloc RM]) -> HookHandle with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, Alloc RM, /mem/Read Rn]` | Attach a stateful native `before` interceptor to `point_name`. |
| `attachNativeAround` | `fun $Rs: Region, self: ptr Rs (ModPhaseCtx RM), In: Type, Out: Type, $Rn: Region, point_name: ptr Rn slice U8, priority: I32, f: ptr 'Constant (fun U32, In -> Out with [/ctrl/Err, HookNext]) -> HookHandle with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, Alloc RM, /mem/Read Rn]` | Attach a stateless native `around` interceptor to `point_name`. |
| `attachNativeAroundCtx` | `fun $Rs: Region, self: ptr Rs (ModPhaseCtx RM), In: Type, Out: Type, $Rn: Region, point_name: ptr Rn slice U8, priority: I32, $Ctx: Type, ctx: ptr RM Ctx, f: ptr 'Constant (fun ptr RM Ctx, U32, In -> Out with [/ctrl/Err, /mem/Read RM, /mem/Write RM, Alloc RM, HookNext]) -> HookHandle with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, Alloc RM, /mem/Read Rn]` | Attach a stateful native `around` interceptor to `point_name`. |
| `attachNativeAfter` | `fun $Rs: Region, self: ptr Rs (ModPhaseCtx RM), In: Type, Out: Type, $Rn: Region, point_name: ptr Rn slice U8, priority: I32, f: ptr 'Constant (fun In, Out -> Out with [/ctrl/Err]) -> HookHandle with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, Alloc RM, /mem/Read Rn]` | Attach a stateless native `after` interceptor to `point_name`. |
| `attachNativeAfterCtx` | `fun $Rs: Region, self: ptr Rs (ModPhaseCtx RM), In: Type, Out: Type, $Rn: Region, point_name: ptr Rn slice U8, priority: I32, $Ctx: Type, ctx: ptr RM Ctx, f: ptr 'Constant (fun ptr RM Ctx, In, Out -> Out with [/ctrl/Err, /mem/Read RM, /mem/Write RM, Alloc RM]) -> HookHandle with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, Alloc RM, /mem/Read Rn]` | Attach a stateful native `after` interceptor to `point_name`. |
| `attachGuestHook` | `fun $Rs: Region, self: ptr Rs (ModPhaseCtx RM), $Rn: Region, point_name: ptr Rn slice U8, phase: enum [Attr backing U8] { .before = 0, .around = 1, .after = 2 }, priority: I32, guest_id: U32, $Re: Region, export_name: ptr Re slice U8 -> HookHandle with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Read Rn, Alloc RM, /mem/Read Re]` | Attach a guest-implemented hook export onto `point_name`, recording `RegisteredHook`, `OwnedBy`, and `OverridesHook`. |
| `publishNativeService` | `fun $Rs: Region, self: ptr Rs (ModPhaseCtx RM), $Rn: Region, name: ptr Rn slice U8, native_ptr: opt ptr RM Opaque, i32_fn: opt ptr 'Constant (fun opt ptr RM Opaque, I32, I32 -> I32 with [/ctrl/Err, /mem/Read RM, /mem/Write RM, Alloc RM]) -> Bool with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Read Rn, Alloc RM]` | Publish a native Tier-2 late-bound service during `.declare` (returns `false` if already published). |
| `publishGuestService` | `fun $Rs: Region, self: ptr Rs (ModPhaseCtx RM), $Rn: Region, name: ptr Rn slice U8, guest_id: U32, $Re: Region, export_name: ptr Re slice U8 -> Bool with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Read Rn, Alloc RM, /mem/Read Re]` | Publish a Wasm guest Tier-2 late-bound service endpoint during `.declare`. |
| `hasService` | `fun $Rs: Region, self: ptr Rs (ModPhaseCtx RM), $Rn: Region, name: ptr Rn slice U8 -> Bool with [/mem/Read RM, /mem/Read Rs, /mem/Read Rn]` | Return `true` when Tier-2 service `name` is published. |
| `findNativeServicePtr` | `fun $Rs: Region, self: ptr Rs (ModPhaseCtx RM), $Rn: Region, name: ptr Rn slice U8 -> opt ptr RM Opaque with [/mem/Read RM, /mem/Read Rs, /mem/Read Rn]` | Look up the opaque native context pointer for a `.native` Tier-2 service, or `null`. |
| `callServiceI32` | `fun $Rs: Region, self: ptr Rs (ModPhaseCtx RM), $Rn: Region, name: ptr Rn slice U8, arg0: I32, arg1: I32 -> I32 with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Read Rn, Alloc RM, ModWasmBackend RM]` | Invoke a Tier-2 late-bound `(I32, I32) -> I32` service transparently across native and Wasm providers. |
| `mountPackBytes` | `fun $Rs: Region, self: ptr Rs (ModPhaseCtx RM), $Rn: Region, name: ptr Rn slice U8, $Rb: Region, bytes: ptr Rb slice U8, priority: I32 -> MountId with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Read Rn, Alloc RM, /mem/Read Rb]` | Mount heap-owned `.tesspack` bytes on `AssetServer` under this mod's ownership (`LoadedPack` + `OwnedBy`). |
| `mountEmbeddedPack` | `fun $Rs: Region, self: ptr Rs (ModPhaseCtx RM), $Rn: Region, name: ptr Rn slice U8, pv: PackView 'Constant, priority: I32 -> MountId with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Read Rn, Alloc RM]` | Mount a compile-time embedded `'Constant` `.tesspack` view under this mod's ownership. |
| `runWithGroutMod` | `fun $Rs: Region, self: ptr Rs (ModPhaseCtx RM), $Out: Type, $Rest: Row, body: (fun () -> Out with [GroutMod, ...Rest]) -> Out with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, Alloc RM, ModWasmBackend RM, ...Rest]` | Discharge the `GroutMod` boundary effect natively against this `ModPhaseCtx`. |

### `ModPhaseFn`

```tess
ModPhaseFn : fun RM: Region -> Type
```

Phase callback signature for native extensions participating in `declare`, `wire`, `ready`, and `unload`.

### `ModSummary`

```tess
ModSummary : fun RM: Region -> Type
```

Lightweight non-recursive summary of one registered mod exposed to `ModPhaseCtx`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.id` | `ArrayList RM U8` | Mod identifier string. |
| `.version` | `SemVer` | Parsed semantic version. |
| `.kind` | `enum [Attr backing U8] { .builtin = 0, .native = 1, .wasm = 2 }` | Execution kind (`.builtin`, `.native`, `.wasm`). |
| `.state` | `enum [Attr backing U8] { .declared = 0, .wired = 1, .ready = 2, .unloaded = 3, .failed = 4 }` | Current lifecycle state. |
| `.dep_rank` | `I32` | Computed topological dependency rank. |
| `.owner_id` | `U32` | Assigned unique owner ID. |
| `.guest_id` | `U32` | Assigned Wasm guest ID (`0` for native mods). |
| `.entity` | `EntityId` | Backing Meta-World entity ID. |
| `.active` | `Bool` | True while this mod is active and not unloaded. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $Rs: Region, self: ptr Rs (ModSummary RM) -> () with [/mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Write Rs, Alloc RM]` | Release the owned identifier buffer. |

### `NativeExtensionDesc`

```tess
NativeExtensionDesc : fun RM: Region -> Type
```

Registration descriptor for a trusted native or built-in extension.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.manifest` | `ModManifest RM` | Mod manifest declaring ID, SemVer, dependencies, provided capabilities, and assets. |
| `.kind` | `enum [Attr backing U8] { .builtin = 0, .native = 1, .wasm = 2 }` | Execution kind (`.native` or `.builtin`). |
| `.policy` | `struct { .owner_id: U32 = 0, .default_policy: enum [Attr backing U8] { .allow = 0, .deny = 1, .mock = 2, .attenuate = 3 } = .deny, .allow_fs_read: Bool = false, .allow_fs_write: Bool = false, .allow_net: Bool = false, .allow_ecs_write: Bool = true, .allow_gpu: Bool = false, .policy_hash: U64 = 0 }` | Capability permission policy attached to this extension's Meta-World entity. |
| `.user_ctx` | `opt ptr RM Opaque` | Optional opaque context pointer passed to phase callbacks. |
| `.on_declare` | `opt ptr 'Constant (fun ptr RM (ModPhaseCtx RM), opt ptr RM Opaque -> () with [/ctrl/Err, /mem/Read RM, /mem/Write RM, Alloc RM, ModWasmBackend RM])` | Optional Phase 1 (`declare`) callback. |
| `.on_wire` | `opt ptr 'Constant (fun ptr RM (ModPhaseCtx RM), opt ptr RM Opaque -> () with [/ctrl/Err, /mem/Read RM, /mem/Write RM, Alloc RM, ModWasmBackend RM])` | Optional Phase 2 (`wire`) callback. |
| `.on_ready` | `opt ptr 'Constant (fun ptr RM (ModPhaseCtx RM), opt ptr RM Opaque -> () with [/ctrl/Err, /mem/Read RM, /mem/Write RM, Alloc RM, ModWasmBackend RM])` | Optional Phase 3 (`ready`) callback. |
| `.on_unload` | `opt ptr 'Constant (fun ptr RM (ModPhaseCtx RM), opt ptr RM Opaque -> () with [/ctrl/Err, /mem/Read RM, /mem/Write RM, Alloc RM, ModWasmBackend RM])` | Optional cleanup callback invoked during relational unload. |

### `NativeServiceI32Fn`

```tess
NativeServiceI32Fn : fun RM: Region -> Type
```

Type-erased native Tier-2 service callback `(ctx, arg0, arg1) -> I32`.

### `OrchestratorReport`

```tess
OrchestratorReport : fun R: Region -> Type
```

Collection of structured diagnostics produced during DAG resolution and Tier-1 wiring.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.diags` | `ArrayList R (ModDiag R)` | Recorded diagnostics in discovery order. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `OrchestratorReport R` | Empty passing report. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (OrchestratorReport R) -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Release all diagnostics and owned buffers. |
| `isOk` | `fun $Rs: Region, self: ptr Rs (OrchestratorReport R) -> Bool with [/mem/Read Rs]` | Return `true` when zero diagnostics were recorded. |
| `errorCount` | `fun $Rs: Region, self: ptr Rs (OrchestratorReport R) -> USize with [/mem/Read Rs]` | Return the number of recorded diagnostics. |
| `hasKind` | `fun $Rs: Region, self: ptr Rs (OrchestratorReport R), kind: ModDiagKind -> Bool with [/mem/Read R, /mem/Read Rs]` | Return `true` when at least one diagnostic matches `kind`. |
| `addDiag` | `fun $Rs: Region, self: ptr Rs (OrchestratorReport R), kind: ModDiagKind, $Rm: Region, mod_id: ptr Rm slice U8, $Rd: Region, detail: ptr Rd slice U8 -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Rm, Alloc R, /mem/Read Rd]` | Append a new diagnostic entry. |
| `formatInto` | `fun $Rs: Region, self: ptr Rs (OrchestratorReport R), $Ro: Region, $Ra: Region, out: ptr Ro (ArrayList Ra U8) -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Read Ro, /mem/Read Ra, /mem/Write Ro, /mem/Write Ra, Alloc Ra]` | Format all recorded diagnostics as newline-separated lines into `out`. |
| `requireOk` | `fun $Rs: Region, self: ptr Rs (OrchestratorReport R) -> () with [/ctrl/Err, /mem/Read Rs]` | Unwind with `/ctrl/Err` (`'OrchestrationFailed`) when this report contains errors. |

### `ProvidedCapability`

```tess
ProvidedCapability = ProvidedCapability
```

Meta-World component attached to capability entities linked via `ProvidesCap` and `OwnedBy`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.abi_hash` | `U64` | Deterministic 64-bit FNV-1a hash of `abi_name`. |
| `.abi_name` | `ShortName` | Provided ABI effect namespace (e.g. `"mod_a.api"`). |
| `.provider_owner_id` | `U32` | Owner identifier of the extension providing this capability. |

### `SemVer`

```tess
SemVer = newtype struct { .major: U16 = 0, .minor: U16 = 0, .patch: U16 = 0 }
```

Semantic Version triple (`MAJOR.MINOR.PATCH`) matching `ExtensionMeta` version fields.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.major` | `U16` | Major version number (breaking API changes). |
| `.minor` | `U16` | Minor version number (backwards-compatible feature additions). |
| `.patch` | `U16` | Patch version number (backwards-compatible bug fixes). |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `zero` | `SemVer` | Zero sentinel version (`0.0.0`). |
| `make` | `fun major: U16, minor: U16, patch: U16 -> SemVer` | Construct a `SemVer` directly from `(major, minor, patch)`. |
| `parse` | `fun $Rs: Region, raw: ptr Rs slice U8 -> SemVer with [/ctrl/Err, /mem/Read Rs]` | Parse a `"MAJOR.MINOR.PATCH"` (or `"vMAJOR.MINOR.PATCH"`) version string. |
| `formatInto` | `fun self: SemVer, $Ro: Region, $R: Region, out: ptr Ro (ArrayList R U8) -> () with [/ctrl/Err, /mem/Read Ro, /mem/Read R, /mem/Write Ro, /mem/Write R, Alloc R]` | Format this `SemVer` as `"MAJOR.MINOR.PATCH"` into `out`. |

### `ServiceEntry`

```tess
ServiceEntry : fun RM: Region -> Type
```

Tier-2 late-bound service descriptor published during Phase 1 (`declare`) and queried in Phase 2 (`wire`).

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.name` | `ArrayList RM U8` | Unique service identifier (e.g. `"blacksmith.forge"`). |
| `.owner_id` | `U32` | Owner extension identifier for relational cleanup on unload. |
| `.kind` | `ServiceKind` | Backing service kind (`.native` or `.guest`). |
| `.native_ptr` | `opt ptr RM Opaque` | Opaque native service context or vtable pointer (when `.native`). |
| `.native_i32_fn` | `opt ptr 'Constant (fun opt ptr RM Opaque, I32, I32 -> I32 with [/ctrl/Err, /mem/Read RM, /mem/Write RM, Alloc RM])` | Optional native `(I32, I32) -> I32` invocation endpoint (when `.native`). |
| `.guest_id` | `U32` | Owning Wasm guest ID (when `.guest`). |
| `.export_name` | `ArrayList RM U8` | Exported Wasm function name (when `.guest`). |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $Rs: Region, self: ptr Rs (ServiceEntry RM) -> () with [/mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Write Rs, Alloc RM]` | Release owned string buffers for this service entry. |

### `ServiceKind`

```tess
ServiceKind = ServiceKind
```

Storage category of a Tier-2 late-bound service registered during `.declare`.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.native` | `0` | Service backed by a native pointer/function. |
| `.guest` | `1` | Service backed by a Wasm guest export. |

### `VersionClause`

```tess
VersionClause = VersionClause
```

Single SemVer comparator clause inside a `VersionReq`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.op` | `VersionReqOp` | Comparison operator. |
| `.ver` | `SemVer` | Reference semantic version. |

### `VersionReq`

```tess
VersionReq = newtype struct { .clauses: BoundedArray VersionClause 4 = BoundedArray VersionClause 4 { .buffer: undefined, .count: 0 } }
```

Compound SemVer requirement consisting of up to 4 comma-separated comparator clauses.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.clauses` | `BoundedArray VersionClause 4` | Comparator clauses that must all hold simultaneously. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `any` | `VersionReq` | Wildcard requirement matching any `SemVer`. |
| `parse` | `fun $Rs: Region, raw: ptr Rs slice U8 -> VersionReq with [/ctrl/Err, /mem/Read Rs]` | Parse a SemVer requirement string (e.g. `"*"`, `"^1.2.0"`, `"~0.4.1"`, `">=1.0.0, <2.0.0"`). |
| `matches` | `fun self: VersionReq, ver: SemVer -> Bool` | Return `true` when `ver` satisfies every comparator clause in this requirement. |

### `VersionReqOp`

```tess
VersionReqOp = VersionReqOp
```

Comparison operator used by one SemVer requirement clause.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.any` | `0` | Wildcard (`*`) matching any version. |
| `.exact` | `1` | Exact version match (`=M.m.p` or bare `M.m.p`). |
| `.caret` | `2` | Caret compatibility range (`^M.m.p`). |
| `.tilde` | `3` | Tilde patch range (`~M.m.p`). |
| `.gte` | `4` | Greater than or equal (`>=M.m.p`). |
| `.gt` | `5` | Strictly greater than (`>M.m.p`). |
| `.lte` | `6` | Less than or equal (`<=M.m.p`). |
| `.lt` | `7` | Strictly less than (`<M.m.p`). |

### `WasmModDesc`

```tess
WasmModDesc : fun RM: Region -> Type
```

Registration descriptor for a sandboxed WebAssembly guest mod.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.manifest` | `opt (ModManifest RM)` | Optional explicit `ModManifest`; when `null`, auto-extracted from the embedded `tess.mod` custom section. |
| `.wasm_bytes` | `ArrayList RM U8` | Compiled `.wasm` binary bytes (ownership transferred to `ModOrchestrator`). |
| `.sidecar_abi_json` | `ArrayList RM U8` | Optional sidecar `.tess-abi.json` bytes (when empty, falls back to embedded `tess.abi`). |
| `.policy` | `struct { .owner_id: U32 = 0, .default_policy: enum [Attr backing U8] { .allow = 0, .deny = 1, .mock = 2, .attenuate = 3 } = .deny, .allow_fs_read: Bool = false, .allow_fs_write: Bool = false, .allow_net: Bool = false, .allow_ecs_write: Bool = true, .allow_gpu: Bool = false, .policy_hash: U64 = 0 }` | Capability permission policy enforced for this guest mod. |

## Constants

### `mod_manifest_schema_version`

```tess
mod_manifest_schema_version : U32
```

Current canonical `tess.mod` JSON schema version.

### `module_version`

```tess
module_version : U32
```

Version tag of the `/grout/mod` module contract.

## Functions

### `modDiagKindName`

```tess
modDiagKindName : fun k: ModDiagKind -> ptr 'Constant slice U8
```

Return a canonical short identifier string for a `ModDiagKind`.

### `readModSection`

```tess
readModSection : fun
    $Rw: Region
    wasm_bytes: ptr Rw slice U8
-> opt ptr Rw slice U8
    with [/mem/Read Rw]
```

Locate and return the embedded `tess.mod` custom section JSON bytes inside a `.wasm` binary, or `null`.

### `runNativeOnly`

```tess
runNativeOnly : fun
    RM: Region
    $Out: Type
    $Rest: Row
    body: (fun () -> Out with [ModWasmBackend RM, ...Rest])
-> Out
    with [/ctrl/Err, ...Rest]
```

Discharge `ModWasmBackend RM` for native-only hosts (fails cleanly if a `.wasm` mod is instantiated).

### `syncAssetRegistry`

```tess
syncAssetRegistry : fun
    $Rm: Region
    $RM: Region
    meta: ptr Rm (MetaWorld RM)
    $Ra: Region
    assets: ptr Ra (AssetServer RM)
    $Re: Region
    reg_entity: ptr Re opt EntityId
-> ()
    with [
        /ctrl/Err
        /mem/Read Rm
        /mem/Read RM
        /mem/Read Ra
        /mem/Write RM
        Alloc RM
        /mem/Read Re
        /mem/Write Re
    ]
```

Sync `AssetRegistry` summary entity inside `MetaWorld` with `AssetServer`.


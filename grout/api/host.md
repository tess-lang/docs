# Module `/grout/host`

Opt-in Layer 2 native Wasmtime and `/tess/embed` host module (`/grout/host`).

Intentionally excluded from freestanding `/grout` (`src/lib.tess`) so `--target=wasm32`
mods and browser hosts incur zero Wasmtime/compiler dependency overhead.

| Item | Kind | Summary |
| --- | --- | --- |
| [`EmbedCompiler`](#embedcompiler) | Type | In-process `/tess/embed` compiler wrapper supporting per-mod `package.tess` manifests and both Wasm32 guest and `.tesspack` asset hot reload. |
| [`ExtraEnvConfigFn`](#extraenvconfigfn) | Type | Optional Layer 3 callback invoked during `EnvBuilder` setup to register engine-specific capabilities. |
| [`GuestSlot`](#guestslot) | Type | Live instantiated Wasm32 guest entry tracked by `WasmHostContext`. |
| [`ModPolicyEntry`](#modpolicyentry) | Type | Per-mod `/ext/PolicySpec 'C` override stored on `WasmHostContext`. |
| [`NativeHostRunner`](#nativehostrunner) | Type | Zero-overhead native `where` runner composing Layer 2 `GroutEcs`, `GroutEcsSlab`, `GroutEvents`, `GroutTime`, and `GroutInput` directly onto host memory. |
| [`WasmHandlerBox`](#wasmhandlerbox) | Type | Heap-pinned descriptor binding one Wasm guest event handler slot to its `WasmHostContext`. |
| [`WasmHost`](#wasmhost) | Type | Unified Layer 2 native Wasmtime + ECS + Mod + Asset + Hot-Reload host container. |
| [`WasmHostContext`](#wasmhostcontext) | Type | Shared native host state referenced by Wasmtime callbacks, `ModWasmBackend`, and `GuestSwapBackend`. |
| [`WasmHostState`](#wasmhoststate) | Type | Heap-pinned state owned by `WasmHost`. |
| [`baseModPolicy`](#basemodpolicy) | Function | Build a standard `/ext/PolicySpec 'C` granting core ECS, slab, events, time, mod, hooks, and read-write `("grout", "ecs")` linear memory while denying input and GPU capabilities. |
| [`configureGroutEnv`](#configuregroutenv) | Function | Configure a Layer 1 `EnvBuilder 'C` for standard Layer 2 capabilities plus any `extra_env_fn` hook. |
| [`default_ecs_initial_pages`](#default_ecs_initial_pages) | Constant | Default initial Wasm 64 KiB page count for the shared `("grout", "ecs")` linear memory. |
| [`default_ecs_max_pages`](#default_ecs_max_pages) | Constant | Default maximum Wasm 64 KiB page count for the shared `("grout", "ecs")` linear memory. |
| [`fullHostPolicy`](#fullhostpolicy) | Function | Build a `/ext/PolicySpec 'C` granting all standard Layer 2 capabilities (ECS, events, time, input, window, gfx, mod). |
| [`inputModPolicy`](#inputmodpolicy) | Function | Build a `/ext/PolicySpec 'C` granting core ECS/events/time plus `"grout.input"` while denying GPU access. |
| [`isCapPermitted`](#iscappermitted) | Function | Return `true` when `policy` permits capability namespace `cap` (not denied and present). |
| [`module_version`](#module_version) | Constant | Version tag of the `/grout/host` module contract. |
| [`readCallerMem0`](#readcallermem0) | Function | Borrow a bounds-checked slice from the active Wasm caller's default Memory 0. |
| [`runGuestSwapBackend`](#runguestswapbackend) | Function | Discharge Layer 2 `/grout/reload/GuestSwapBackend 'C` against `hctx` for atomic Wasm hot reload. |
| [`runModWasmBackend`](#runmodwasmbackend) | Function | Discharge Layer 2 `/grout/mod/ModWasmBackend 'C` against `hctx` using Layer 1 `EnvBuilder`. |
| [`summarizePolicy`](#summarizepolicy) | Function | Convert a `/ext/PolicySpec 'C` into a portable Meta-World `/grout/ecs/PermissionPolicy` summary. |

## Types

### `EmbedCompiler`

```tess
EmbedCompiler = newtype struct { .compiler: Compiler 'C, .default_manifest: ArrayList 'C U8 = ArrayList 'C U8 { .data: null, .count: 0, .capacity: 0 }, .mod_manifests: ArrayList 'C struct { .mod_id: ArrayList 'C U8 = ArrayList 'C U8 { .data: null, .count: 0, .capacity: 0 }, .manifest_path: ArrayList 'C U8 = ArrayList 'C U8 { .data: null, .count: 0, .capacity: 0 } } = ArrayList 'C struct { .mod_id: ArrayList 'C U8 = ArrayList 'C U8 { .data: null, .count: 0, .capacity: 0 }, .manifest_path: ArrayList 'C U8 = ArrayList 'C U8 { .data: null, .count: 0, .capacity: 0 } } { .data: null, .count: 0, .capacity: 0 } }
```

In-process `/tess/embed` compiler wrapper supporting per-mod `package.tess` manifests
and both Wasm32 guest and `.tesspack` asset hot reload.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.compiler` | `Compiler 'C` | Underlying Layer 1 in-process compiler instance. |
| `.default_manifest` | `ArrayList 'C U8` | Default `package.tess` manifest path used when no per-mod override is registered. |
| `.mod_manifests` | `ArrayList 'C struct { .mod_id: ArrayList 'C U8 = ArrayList 'C U8 { .data: null, .count: 0, .capacity: 0 }, .manifest_path: ArrayList 'C U8 = ArrayList 'C U8 { .data: null, .count: 0, .capacity: 0 } }` | Per-mod manifest overrides keyed by `mod_id`. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun $Rs: Region, stdlib_root: str Rs, $Rm: Region, manifest_path: str Rm, mode: enum { .debug, .release_safe, .release_fast } -> EmbedCompiler with [/ctrl/Err, /mem/Read Rs, /mem/Read Rm, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Initialize an in-process Wasm32/asset compiler configured with `stdlib_root` and `manifest_path`. |
| `deinit` | `fun $R: Region, self: ptr R EmbedCompiler -> () with [/mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Release all owned manifest paths and the underlying compiler instance. |
| `registerModManifest` | `fun $R: Region, self: ptr R EmbedCompiler, $Ri: Region, mod_id: str Ri, $Rm: Region, manifest_path: str Rm -> () with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read Ri, /mem/Read Rm, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Register a per-mod `package.tess` manifest path so in-process reloads embed that mod's `tess.mod` section. |
| `setModManifestJson` | `fun $R: Region, self: ptr R EmbedCompiler, $Rj: Region, json_bytes: str Rj -> () with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read Rj, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Override the embedded `tess.mod` JSON payload for subsequent compilations. |
| `clearModManifest` | `fun $R: Region, self: ptr R EmbedCompiler -> () with [/mem/Read R, /mem/Write R]` | Clear any explicit `tess.mod` JSON override. |
| `compileAssetPack` | `fun $R: Region, self: ptr R EmbedCompiler, $Re: Region, $Rp: Region, $Rf: Region, entries: ptr Re slice struct { .virtual_path: str Rp, .source_path: str Rf } -> CompileArtifact 'C with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read Re, /mem/Read Rp, /mem/Read Rf, Alloc 'C, /mem/Read 'C, /mem/Write 'C, FsRead 'C]` | Compile a `.tesspack` asset bundle in-process from declarative `.asset.tess` and raw asset files. |
| `runGuestCompiler` | `fun $R: Region, self: ptr R EmbedCompiler, $Out: Type, $Rest: Row, body: (fun -> Out with [GuestCompiler 'C, ...Rest]) -> Out with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C, FsRead 'C, ...Rest]` | Discharge `/grout/reload/GuestCompiler 'C` using in-process `/tess/embed/Compiler`. |
| `runAssetCompiler` | `fun $R: Region, self: ptr R EmbedCompiler, $Out: Type, $Rest: Row, body: (fun -> Out with [AssetCompiler 'C, ...Rest]) -> Out with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C, FsRead 'C, ...Rest]` | Discharge `/grout/reload/AssetCompiler 'C` using in-process `/tess/embed/Compiler`. |
| `run` | `fun $R: Region, self: ptr R EmbedCompiler, $Out: Type, $Rest: Row, body: (fun -> Out with [GuestCompiler 'C, ...Rest]) -> Out with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C, FsRead 'C, ...Rest]` | Convenience alias discharging `/grout/reload/GuestCompiler 'C`. |

### `ExtraEnvConfigFn`

```tess
ExtraEnvConfigFn = ExtraEnvConfigFn
```

Optional Layer 3 callback invoked during `EnvBuilder` setup to register engine-specific capabilities.

### `GuestSlot`

```tess
GuestSlot = GuestSlot
```

Live instantiated Wasm32 guest entry tracked by `WasmHostContext`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.active` | `Bool` | `true` while this slot holds a live guest instance. |
| `.guest_id` | `U32` | Monotonic host-assigned guest identifier. |
| `.owner_id` | `U32` | Meta-World owner ID associated with this guest. |
| `.mod_id` | `ArrayList 'C U8` | Mod identifier string. |
| `.guest` | `opt ptr 'C (WasmGuest 'C)` | Live `WasmGuest 'C` instance pointer. |
| `.env` | `opt ptr 'C (EnvBuilder 'C)` | Backing `EnvBuilder 'C` kept alive for host callback trampolines. |

### `ModPolicyEntry`

```tess
ModPolicyEntry = ModPolicyEntry
```

Per-mod `/ext/PolicySpec 'C` override stored on `WasmHostContext`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.mod_id` | `ArrayList 'C U8` | Target mod identifier string. |
| `.policy` | `PolicySpec 'C` | Capability and memory policy enforced on instantiation and hot reload. |

### `NativeHostRunner`

```tess
NativeHostRunner = newtype struct { .world: ptr 'C (World 'C 'C), .time: opt ptr 'C FrameTime = null, .input: opt ptr 'C InputState = null, .owner_id: U32 = 1 }
```

Zero-overhead native `where` runner composing Layer 2 `GroutEcs`, `GroutEcsSlab`, `GroutEvents`,
`GroutTime`, and `GroutInput` directly onto host memory.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.world` | `ptr 'C (World 'C 'C)` | Active simulation ECS world. |
| `.time` | `opt ptr 'C FrameTime` | Optional attached `FrameTime` state. |
| `.input` | `opt ptr 'C InputState` | Optional attached `InputState`. |
| `.owner_id` | `U32` | Owner ID assigned to native ECS event handlers. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun world: ptr 'C (World 'C 'C), owner_id: U32 -> NativeHostRunner` | Initialize a `NativeHostRunner` bound to `world` and `owner_id`. |
| `attachTime` | `fun $R: Region, self: ptr R NativeHostRunner, t: ptr 'C FrameTime -> () with [/mem/Write R]` | Attach `FrameTime` for `runTime` / `runAll`. |
| `attachInput` | `fun $R: Region, self: ptr R NativeHostRunner, inp: ptr 'C InputState -> () with [/mem/Write R]` | Attach `InputState` for `runInput` / `runAll`. |
| `setOwnerId` | `fun $R: Region, self: ptr R NativeHostRunner, owner_id: U32 -> () with [/mem/Write R]` | Update the owner ID assigned to newly registered native event handlers. |
| `runWorld` | `fun self: ptr 'C NativeHostRunner, $O: Type, $Rest: Row, body: (fun -> O with [GroutEcs, GroutEcsSlab, ...Rest]) -> O with [/ctrl/Err, Alloc 'C, /mem/Read 'C, /mem/Write 'C, ...Rest]` | Discharge `[GroutEcs, GroutEcsSlab]` directly against `self.world`. |
| `runEvents` | `fun self: ptr 'C NativeHostRunner, $O: Type, $Rest: Row, body: (fun -> O with [GroutEvents, ...Rest]) -> O with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, Alloc 'C, /mem/Read 'C, /mem/Write 'C, ...Rest]` | Discharge `GroutEvents` directly against `self.world`. |
| `runTime` | `fun $R: Region, self: ptr R NativeHostRunner, $O: Type, $Rest: Row, body: (fun -> O with [GroutTime, ...Rest]) -> O with [/ctrl/Err, /mem/Read R, /mem/Read 'C, ...Rest]` | Discharge `GroutTime` directly against `self.time`. |
| `runInput` | `fun $R: Region, self: ptr R NativeHostRunner, $O: Type, $Rest: Row, body: (fun -> O with [GroutInput, ...Rest]) -> O with [/ctrl/Err, /mem/Read R, /mem/Read 'C, ...Rest]` | Discharge `GroutInput` directly against `self.input`. |
| `runAll` | `fun self: ptr 'C NativeHostRunner, $O: Type, $Rest: Row, body: (fun -> O with [GroutEcs, GroutEcsSlab, GroutEvents, GroutTime, GroutInput, ...Rest]) -> O with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, Alloc 'C, /mem/Read 'C, /mem/Write 'C, ...Rest]` | Discharge all standard Layer 2 SDK effects (`GroutEcs`, `GroutEcsSlab`, `GroutEvents`, `GroutTime`, `GroutInput`). |

### `WasmHandlerBox`

```tess
WasmHandlerBox = WasmHandlerBox
```

Heap-pinned descriptor binding one Wasm guest event handler slot to its `WasmHostContext`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.host_ctx` | `ptr 'C Opaque` | Opaque pointer to the owning `WasmHostContext`. |
| `.guest_id` | `U32` | Active guest ID inside `WasmHostContext`. |
| `.owner_id` | `U32` | Owner extension ID for automatic handler cleanup on unload/reload. |
| `.guest_slot` | `U32` | Guest-local handler slot index passed to `grout_dispatch_event`. |
| `.comp_size` | `U32` | Component byte size staged into guest Memory 0 scratch (`0` for ZST tags). |
| `.ev_size` | `U32` | Event payload byte size staged into guest Memory 0 scratch. |

### `WasmHost`

```tess
WasmHost = newtype struct { .state: opt ptr 'C WasmHostState = null }
```

Unified Layer 2 native Wasmtime + ECS + Mod + Asset + Hot-Reload host container.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.state` | `opt ptr 'C WasmHostState` | Heap-allocated host state in `'C`. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun -> WasmHost with [/host/Interop, /ctrl/Err, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Initialize a `WasmHost` with default 16..1024 Wasm pages for the shared `("grout", "ecs")` memory. |
| `initWithPages` | `fun initial_pages: U32, max_pages: U32 -> WasmHost with [/host/Interop, /ctrl/Err, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Initialize a `WasmHost` with explicit initial and max Wasm 64 KiB page counts for `("grout", "ecs")`. |
| `initReloader` | `fun $R: Region, self: ptr R WasmHost, cfg: struct { .poll_interval: Duration = Duration.fromMs 250, .debounce_window: Duration = /op/convert Duration 0, .migration_policy: struct { .allow_field_addition: Bool = true, .allow_field_removal: Bool = true, .allow_field_reorder: Bool = true, .allow_numeric_widening: Bool = true, .allow_int_to_float_widening: Bool = true, .reset_incompatible_to_default: Bool = false } = struct { .allow_field_addition: Bool = true, .allow_field_removal: Bool = true, .allow_field_reorder: Bool = true, .allow_numeric_widening: Bool = true, .allow_int_to_float_widening: Bool = true, .reset_incompatible_to_default: Bool = false } { .allow_field_addition: true, .allow_field_removal: true, .allow_field_reorder: true, .allow_numeric_widening: true, .allow_int_to_float_widening: true, .reset_incompatible_to_default: false }, .dev_mode: Bool = true } -> ptr 'C (GuestReloader 'C) with [/ctrl/Err, /mem/Read R, Alloc 'C, /mem/Read 'C, /mem/Write 'C, Clock]` | Initialize the attached `/grout/reload/GuestReloader 'C` using ambient `/time/Clock`. |
| `initAssetReloader` | `fun $R: Region, self: ptr R WasmHost, cfg: struct { .poll_interval: Duration = Duration.fromMs 400, .debounce_window: Duration = /op/convert Duration 0 } -> ptr 'C (AssetReloader 'C) with [/ctrl/Err, /mem/Read R, Alloc 'C, /mem/Read 'C, /mem/Write 'C, Clock]` | Initialize the attached `/grout/reload/AssetReloader 'C` using ambient `/time/Clock`. |
| `deinit` | `fun $R: Region, self: ptr R WasmHost -> () with [/host/Interop, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Release all guests, reloaders, ECS world, app subsystems, and Wasmtime runtime. |
| `statePtr` | `fun $R: Region, self: ptr R WasmHost -> ptr 'C WasmHostState with [/ctrl/Err, /mem/Read R]` | Borrow the heap-pinned `WasmHostState`. |
| `world` | `fun $R: Region, self: ptr R WasmHost -> ptr 'C (World 'C 'C) with [/ctrl/Err, /mem/Read R]` | Borrow the simulation `World 'C 'C`. |
| `app` | `fun $R: Region, self: ptr R WasmHost -> ptr 'C (App 'C 'C) with [/ctrl/Err, /mem/Read R]` | Borrow the concrete Layer 2 `App 'C 'C`. |
| `metaWorld` | `fun $R: Region, self: ptr R WasmHost -> ptr 'C (MetaWorld 'C) with [/ctrl/Err, /mem/Read R, /mem/Read 'C]` | Borrow the Host `MetaWorld`. |
| `hooks` | `fun $R: Region, self: ptr R WasmHost -> ptr 'C (HookRegistry 'C) with [/ctrl/Err, /mem/Read R, /mem/Read 'C]` | Borrow the shared Layer 1 `HookRegistry 'C`. |
| `assets` | `fun $R: Region, self: ptr R WasmHost -> ptr 'C (AssetServer 'C) with [/ctrl/Err, /mem/Read R, /mem/Read 'C]` | Borrow the Layer 2 `AssetServer 'C`. |
| `orchestrator` | `fun $R: Region, self: ptr R WasmHost -> ptr 'C (ModOrchestrator 'C) with [/ctrl/Err, /mem/Read R, /mem/Read 'C]` | Borrow the Layer 2 `ModOrchestrator 'C`. |
| `reloader` | `fun $R: Region, self: ptr R WasmHost -> ptr 'C (GuestReloader 'C) with [/ctrl/Err, /mem/Read R, /mem/Read 'C]` | Borrow the initialized `GuestReloader 'C`. |
| `assetReloader` | `fun $R: Region, self: ptr R WasmHost -> ptr 'C (AssetReloader 'C) with [/ctrl/Err, /mem/Read R, /mem/Read 'C]` | Borrow the initialized `AssetReloader 'C`. |
| `runtime` | `fun $R: Region, self: ptr R WasmHost -> ptr 'C WasmRuntime with [/ctrl/Err, /mem/Read R]` | Borrow the underlying `WasmRuntime`. |
| `hookBridge` | `fun $R: Region, self: ptr R WasmHost -> ptr 'C HookHostBridge with [/ctrl/Err, /mem/Read R, /mem/Read 'C]` | Borrow the `HookHostBridge`. |
| `hostContext` | `fun $R: Region, self: ptr R WasmHost -> ptr 'C WasmHostContext with [/ctrl/Err, /mem/Read R, /mem/Read 'C]` | Borrow the `WasmHostContext`. |
| `time` | `fun $R: Region, self: ptr R WasmHost -> ptr 'C FrameTime with [/ctrl/Err, /mem/Read R]` | Borrow the per-frame `FrameTime`. |
| `input` | `fun $R: Region, self: ptr R WasmHost -> ptr 'C InputState with [/ctrl/Err, /mem/Read R]` | Borrow the portable `InputState`. |
| `nativeRunner` | `fun $R: Region, self: ptr R WasmHost -> ptr 'C NativeHostRunner with [/ctrl/Err, /mem/Read R, /mem/Read 'C]` | Borrow the `NativeHostRunner`. |
| `setExtraEnvHook` | `fun $R: Region, self: ptr R WasmHost, hook_fn: opt ExtraEnvConfigFn, user_data: opt ptr 'C Opaque -> () with [/ctrl/Err, /mem/Read R, /mem/Read 'C, /mem/Write 'C]` | Register an extra Layer 3 capability callback invoked during `EnvBuilder` setup. |
| `setNetEngine` | `fun $R: Region, self: ptr R WasmHost, net_engine: opt ptr 'C (NetEngine 'C) -> () with [/ctrl/Err, /mem/Read R, /mem/Read 'C, /mem/Write 'C]` | Attach a host-owned `NetEngine 'C` to back `"grout.net"` for permitted Wasm mods. |
| `ensureEcsHeadroom` | `fun $R: Region, self: ptr R WasmHost, min_free_bytes: U32 -> () with [/host/Interop, /ctrl/Err, /mem/Read R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Ensure the shared `("grout", "ecs")` linear memory has at least `min_free_bytes` free. |
| `flush` | `fun $R: Region, self: ptr R WasmHost -> () with [/host/Interop, /ctrl/Err, /mem/Read R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Ensure ECS headroom and atomically flush all staged world commands. |
| `advanceFrame` | `fun $R: Region, self: ptr R WasmHost, dt: F32, now_ns: I128 -> () with [/ctrl/Err, /mem/Read R, /mem/Read 'C, /mem/Write 'C]` | Advance frame timing state and swap double-buffered event queues for a new frame. |
| `registerWasmMod` | `fun $R: Region, self: ptr R WasmHost, $Rw: Region, wasm_bytes: str Rw, policy: PolicySpec 'C -> ModHandle with [/ctrl/Err, /mem/Read R, /mem/Read Rw, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Register a Wasm32 mod (auto-reading embedded `tess.mod` + `tess.abi` custom sections). |
| `registerWasmModWithManifest` | `fun $R: Region, self: ptr R WasmHost, manifest: ModManifest 'C, $Rw: Region, wasm_bytes: str Rw, policy: PolicySpec 'C -> ModHandle with [/ctrl/Err, /mem/Read R, /mem/Read Rw, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Register a Wasm32 mod with an explicit `ModManifest 'C` (for fixtures without a `tess.mod` section). |
| `registerNativeMod` | `fun $R: Region, self: ptr R WasmHost, desc: struct { .manifest: ModManifest 'C, .kind: enum [Attr backing U8] { .builtin = 0, .native = 1, .wasm = 2 } = .native, .policy: struct { .owner_id: U32 = 0, .default_policy: enum [Attr backing U8] { .allow = 0, .deny = 1, .mock = 2, .attenuate = 3 } = .deny, .allow_fs_read: Bool = false, .allow_fs_write: Bool = false, .allow_net: Bool = false, .allow_ecs_write: Bool = true, .allow_gpu: Bool = false, .policy_hash: U64 = 0 } = struct { .owner_id: U32 = 0, .default_policy: enum [Attr backing U8] { .allow = 0, .deny = 1, .mock = 2, .attenuate = 3 } = .deny, .allow_fs_read: Bool = false, .allow_fs_write: Bool = false, .allow_net: Bool = false, .allow_ecs_write: Bool = true, .allow_gpu: Bool = false, .policy_hash: U64 = 0 } { .default_policy: .allow, .allow_ecs_write: true, .owner_id: 0, .allow_fs_read: false, .allow_fs_write: false, .allow_net: false, .allow_gpu: false, .policy_hash: 0 }, .user_ctx: opt ptr 'C Opaque = null, .on_declare: opt ptr 'Constant (fun ptr 'C (ModPhaseCtx 'C), opt ptr 'C Opaque -> () with [/ctrl/Err, /mem/Read 'C, /mem/Write 'C, Alloc 'C, ModWasmBackend 'C]) = null, .on_wire: opt ptr 'Constant (fun ptr 'C (ModPhaseCtx 'C), opt ptr 'C Opaque -> () with [/ctrl/Err, /mem/Read 'C, /mem/Write 'C, Alloc 'C, ModWasmBackend 'C]) = null, .on_ready: opt ptr 'Constant (fun ptr 'C (ModPhaseCtx 'C), opt ptr 'C Opaque -> () with [/ctrl/Err, /mem/Read 'C, /mem/Write 'C, Alloc 'C, ModWasmBackend 'C]) = null, .on_unload: opt ptr 'Constant (fun ptr 'C (ModPhaseCtx 'C), opt ptr 'C Opaque -> () with [/ctrl/Err, /mem/Read 'C, /mem/Write 'C, Alloc 'C, ModWasmBackend 'C]) = null } -> ModHandle with [/ctrl/Err, /mem/Read R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Register a trusted native extension into `ModOrchestrator`. |
| `bootstrap` | `fun $R: Region, self: ptr R WasmHost -> OrchestratorReport 'C with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Resolve DAG dependencies, validate capabilities, instantiate Wasm mods via `EnvBuilder`, and run deterministic `declare` -> `wire` -> `ready` bootstrap + `app.startup`. |
| `unloadMod` | `fun $R: Region, self: ptr R WasmHost, $Rm: Region, mod_id: str Rm, cascade: Bool -> USize with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read R, /mem/Read Rm, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Unload a mod cleanly using Meta-World `DependsOn` / `OwnedBy` queries. |
| `findGuest` | `fun $R: Region, self: ptr R WasmHost, $Rm: Region, mod_id: str Rm -> opt ptr 'C (WasmGuest 'C) with [/ctrl/Err, /mem/Read R, /mem/Read Rm, /mem/Read 'C]` | Look up the live `WasmGuest` instance for loaded mod `mod_id`. |
| `callModVoid` | `fun $R: Region, self: ptr R WasmHost, $Rm: Region, mod_id: str Rm, $Re: Region, export_name: str Re -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read Rm, /mem/Read Re, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Call a void export on loaded Wasm mod `mod_id`. |
| `callModTick` | `fun $R: Region, self: ptr R WasmHost, $Rm: Region, mod_id: str Rm, dt: F32 -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read Rm, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Call `on_tick(dt: F32)` (or `tick(dt: F32)`) on loaded Wasm mod `mod_id`. |
| `callModI32` | `fun $R: Region, self: ptr R WasmHost, $Rm: Region, mod_id: str Rm, $Re: Region, export_name: str Re -> I32 with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read Rm, /mem/Read Re, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Call a zero-arg `I32`-returning export on loaded Wasm mod `mod_id`. |
| `tickAllWasmMods` | `fun $R: Region, self: ptr R WasmHost, dt: F32 -> () with [/host/Interop, /ctrl/Err, /mem/Read R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Call `on_tick(dt)` on every loaded Wasm mod in topological order. |
| `stepAppFrame` | `fun $R: Region, self: ptr R WasmHost, dt: F32 -> U32 with [/host/Interop, /ctrl/Err, /mem/Read R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Execute `/grout/app` schedules (`fixed_update`, `frame_update`, `render`) with live `HookHostBridge`. |
| `pollHotReloads` | `fun $R: Region, self: ptr R WasmHost, $Re: Region, events_out: ptr Re (ArrayList 'C (GuestReloadEvent 'C)) -> U32 with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read R, /mem/Read Re, /mem/Write Re, Alloc 'C, /mem/Read 'C, /mem/Write 'C, Clock, GuestCompiler 'C, FsRead 'C, ReloadMigrationHook 'C, ShaderPipelineSwapper 'C]` | Poll watched guest mods via `/grout/reload/GuestReloader`. |
| `reloadModNow` | `fun $R: Region, self: ptr R WasmHost, $Rm: Region, mod_id: str Rm -> GuestReloadEvent 'C with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read R, /mem/Read Rm, Alloc 'C, /mem/Read 'C, /mem/Write 'C, GuestCompiler 'C, FsRead 'C, ReloadMigrationHook 'C, ShaderPipelineSwapper 'C]` | Trigger an immediate hot reload of `mod_id` via `/grout/reload/GuestReloader`. |
| `pollAssetReloads` | `fun $R: Region, self: ptr R WasmHost, $Re: Region, events_out: ptr Re (ArrayList 'C (AssetReloadEvent 'C)) -> U32 with [/ctrl/Err, /mem/Read R, /mem/Read Re, /mem/Write Re, Alloc 'C, /mem/Read 'C, /mem/Write 'C, Clock, FsRead 'C, AssetCompiler 'C]` | Poll watched `.tesspack` asset packs via `/grout/reload/AssetReloader`. |

### `WasmHostContext`

```tess
WasmHostContext = newtype struct { .rt: ptr 'C WasmRuntime, .hook_bridge: ptr 'C HookHostBridge, .world: ptr 'C (World 'C 'C), .ecs_mem_id: U32, .time: ptr 'C FrameTime, .input: ptr 'C InputState, .audio: opt ptr 'C (AudioEngine 'C) = null, .images: opt ptr 'C (ImageStore 'C) = null, .gltfs: opt ptr 'C (GltfStore 'C) = null, .net: opt ptr 'C (NetEngine 'C) = null, .extra_env_fn: opt ExtraEnvConfigFn = null, .extra_env_user_data: opt ptr 'C Opaque = null, .current_guest_id: U32 = 0, .current_owner_id: U32 = 0, .active_ev_ctxs: array 32 opt ptr 'C (EventContext 'C 'C) = /op/repeat (array 32 opt ptr 'C (EventContext 'C 'C)) (array 1 opt ptr 'C (EventContext 'C 'C) [null]) 32, .ev_depth: U32 = 0, .cursors: QueryCursorTable 'C = QueryCursorTable 'C { .cursors: ArrayList 'C struct { .active: Bool = false, .spec: struct { .n_comps: U32 = 0, .c0: IdU32 'Component = /op/convert (IdU32 'Component) 0, .c1: IdU32 'Component = /op/convert (IdU32 'Component) 0, .c2: IdU32 'Component = /op/convert (IdU32 'Component) 0, .c3: IdU32 'Component = /op/convert (IdU32 'Component) 0, .filter: QueryFilter = QueryFilter { .with_ids: BoundedArray (IdU32 'Component) 8 { .buffer: undefined, .count: 0 }, .without_ids: BoundedArray (IdU32 'Component) 8 { .buffer: undefined, .count: 0 } } } = struct { .n_comps: U32 = 0, .c0: IdU32 'Component = /op/convert (IdU32 'Component) 0, .c1: IdU32 'Component = /op/convert (IdU32 'Component) 0, .c2: IdU32 'Component = /op/convert (IdU32 'Component) 0, .c3: IdU32 'Component = /op/convert (IdU32 'Component) 0, .filter: QueryFilter = QueryFilter { .with_ids: BoundedArray (IdU32 'Component) 8 { .buffer: undefined, .count: 0 }, .without_ids: BoundedArray (IdU32 'Component) 8 { .buffer: undefined, .count: 0 } } } { .n_comps: 0, .c0: /op/convert (IdU32 'Component) 0, .c1: /op/convert (IdU32 'Component) 0, .c2: /op/convert (IdU32 'Component) 0, .c3: /op/convert (IdU32 'Component) 0, .filter: QueryFilter { .with_ids: BoundedArray (IdU32 'Component) 8 { .buffer: undefined, .count: 0 }, .without_ids: BoundedArray (IdU32 'Component) 8 { .buffer: undefined, .count: 0 } } }, .next_arch: U32 = 0 } { .data: null, .count: 0, .capacity: 0 } }, .wasm_handlers: ArrayList 'C (ptr 'C WasmHandlerBox) = ArrayList 'C (ptr 'C WasmHandlerBox) { .data: null, .count: 0, .capacity: 0 }, .guests: ArrayList 'C GuestSlot = ArrayList 'C GuestSlot { .data: null, .count: 0, .capacity: 0 }, .policies: ArrayList 'C ModPolicyEntry = ArrayList 'C ModPolicyEntry { .data: null, .count: 0, .capacity: 0 }, .next_guest_id: U32 = 1, .staged_active: Bool = false, .staged_guest: opt ptr 'C (WasmGuest 'C) = null, .staged_env: opt ptr 'C (EnvBuilder 'C) = null, .staged_owner_id: U32 = 0, .staged_mod_id: ArrayList 'C U8 = ArrayList 'C U8 { .data: null, .count: 0, .capacity: 0 } }
```

Shared native host state referenced by Wasmtime callbacks, `ModWasmBackend`, and `GuestSwapBackend`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.rt` | `ptr 'C WasmRuntime` | Backing Wasmtime runtime. |
| `.hook_bridge` | `ptr 'C HookHostBridge` | Shared Hook Chain guest bridge. |
| `.world` | `ptr 'C (World 'C 'C)` | Active simulation ECS world backed by the `("grout", "ecs")` linear memory. |
| `.ecs_mem_id` | `U32` | Wasmtime memory ID for `("grout", "ecs")`. |
| `.time` | `ptr 'C FrameTime` | Active per-frame timing state. |
| `.input` | `ptr 'C InputState` | Active portable keyboard/mouse input state. |
| `.audio` | `opt ptr 'C (AudioEngine 'C)` | Optional host-owned audio engine bridged onto `"grout.audio"` when permitted by policy. |
| `.images` | `opt ptr 'C (ImageStore 'C)` | Optional host-owned image store bridged onto `"grout.image"` when permitted by policy. |
| `.gltfs` | `opt ptr 'C (GltfStore 'C)` | Optional host-owned glTF store bridged onto `"grout.gltf"` when permitted by policy. |
| `.net` | `opt ptr 'C (NetEngine 'C)` | Optional host-owned networking engine bridged onto `"grout.net"` when permitted by policy. |
| `.extra_env_fn` | `opt ExtraEnvConfigFn` | Optional Layer 3 hook to attach custom capabilities during `EnvBuilder` setup. |
| `.extra_env_user_data` | `opt ptr 'C Opaque` | Opaque user pointer forwarded to `extra_env_fn`. |
| `.current_guest_id` | `U32` | Currently executing guest ID (used by re-entrant callbacks). |
| `.current_owner_id` | `U32` | Currently executing owner ID (used by `GroutEvents.onEvent`). |
| `.active_ev_ctxs` | `array 32 opt ptr 'C (EventContext 'C 'C)` | Stack of active re-entrant ECS `EventContext` pointers. |
| `.ev_depth` | `U32` | Current depth of `active_ev_ctxs`. |
| `.cursors` | `QueryCursorTable 'C` | Shared ECS batch query cursor table. |
| `.wasm_handlers` | `ArrayList 'C (ptr 'C WasmHandlerBox)` | Allocated `WasmHandlerBox` records owned by this host context. |
| `.guests` | `ArrayList 'C GuestSlot` | Active and retired Wasm guest slots. |
| `.policies` | `ArrayList 'C ModPolicyEntry` | Registered per-mod `PolicySpec` overrides. |
| `.next_guest_id` | `U32` | Next monotonic guest ID counter. |
| `.staged_active` | `Bool` | `true` while a hot-reload candidate is staged awaiting `commitSwap`. |
| `.staged_guest` | `opt ptr 'C (WasmGuest 'C)` | Staged candidate `WasmGuest 'C`. |
| `.staged_env` | `opt ptr 'C (EnvBuilder 'C)` | Staged candidate `EnvBuilder 'C`. |
| `.staged_owner_id` | `U32` | Owner ID of the staged candidate. |
| `.staged_mod_id` | `ArrayList 'C U8` | Mod ID of the staged candidate. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $R: Region, self: ptr R WasmHostContext -> () with [/host/Interop, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Release all guests, policies, staged instances, cursors, and event handler boxes. |
| `setExtraEnvHook` | `fun $R: Region, self: ptr R WasmHostContext, hook_fn: opt ExtraEnvConfigFn, user_data: opt ptr 'C Opaque -> () with [/mem/Write R]` | Register or replace the extra Layer 3 capability hook invoked during `EnvBuilder` setup. |
| `setModPolicy` | `fun $R: Region, self: ptr R WasmHostContext, $Rm: Region, mod_id: str Rm, policy: PolicySpec 'C -> () with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read Rm, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Store or replace the explicit `/ext/PolicySpec 'C` for `mod_id`. |
| `findModPolicy` | `fun $R: Region, self: ptr R WasmHostContext, $Rm: Region, mod_id: str Rm -> opt ptr 'C (PolicySpec 'C) with [/mem/Read R, /mem/Read Rm, /mem/Read 'C]` | Look up an explicit `/ext/PolicySpec 'C` registered for `mod_id`, or `null`. |
| `clearStaged` | `fun $R: Region, self: ptr R WasmHostContext -> () with [/host/Interop, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Discard any staged hot-reload candidate instance. |
| `findGuestSlotPtr` | `fun $R: Region, self: ptr R WasmHostContext, guest_id: U32 -> opt ptr 'C GuestSlot with [/mem/Read R, /mem/Read 'C]` | Look up an active `GuestSlot` by host-assigned `guest_id`. |
| `findGuestSlotByModId` | `fun $R: Region, self: ptr R WasmHostContext, $Rm: Region, mod_id: str Rm -> opt ptr 'C GuestSlot with [/mem/Read R, /mem/Read Rm, /mem/Read 'C]` | Look up an active `GuestSlot` by `mod_id`. |
| `activeEvCtx` | `fun $R: Region, self: ptr R WasmHostContext -> opt ptr 'C (EventContext 'C 'C) with [/mem/Read R]` | Borrow the innermost active ECS `EventContext`, or `null` outside event dispatch. |
| `pushEvCtx` | `fun $R: Region, self: ptr R WasmHostContext, ctx: ptr 'C (EventContext 'C 'C) -> () with [/mem/Read R, /mem/Write R]` | Push a re-entrant ECS `EventContext` onto the active stack. |
| `popEvCtx` | `fun $R: Region, self: ptr R WasmHostContext -> () with [/mem/Read R, /mem/Write R]` | Pop the innermost ECS `EventContext` from the active stack. |
| `ensureEcsHeadroom` | `fun $R: Region, self: ptr R WasmHostContext, min_free_bytes: U32 -> () with [/host/Interop, /ctrl/Err, /mem/Read R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Ensure the Wasmtime `("grout", "ecs")` linear memory has at least `min_free_bytes` available. |

### `WasmHostState`

```tess
WasmHostState = WasmHostState
```

Heap-pinned state owned by `WasmHost`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.rt` | `WasmRuntime` | Wasmtime runtime instance. |
| `.ecs_mem_id` | `U32` | Wasmtime memory ID backing `("grout", "ecs")`. |
| `.app` | `App 'C 'C` | Concrete Layer 2 `App 'C 'C` (`MetaWorld`, `HookRegistry`, `AssetServer`, `ModOrchestrator`). |
| `.world` | `World 'C 'C` | Primary simulation ECS world backed by `ecs_mem_id`. |
| `.time` | `FrameTime` | Per-frame timing snapshot. |
| `.input` | `InputState` | Portable keyboard/mouse input state. |
| `.hook_bridge` | `opt ptr 'C HookHostBridge` | Shared Hook Chain bridge between native and Wasm guests. |
| `.host_ctx` | `opt ptr 'C WasmHostContext` | Wasmtime callback & lifecycle host context. |
| `.native_runner` | `opt ptr 'C NativeHostRunner` | Trusted native SDK effect runner. |
| `.reloader` | `opt ptr 'C (GuestReloader 'C)` | Optional live Wasm guest hot reloader. |
| `.asset_reloader` | `opt ptr 'C (AssetReloader 'C)` | Optional live `.tesspack` asset hot reloader. |

## Constants

### `default_ecs_initial_pages`

```tess
default_ecs_initial_pages : U32
```

Default initial Wasm 64 KiB page count for the shared `("grout", "ecs")` linear memory.

### `default_ecs_max_pages`

```tess
default_ecs_max_pages : U32
```

Default maximum Wasm 64 KiB page count for the shared `("grout", "ecs")` linear memory.

### `module_version`

```tess
module_version : U32
```

Version tag of the `/grout/host` module contract.

## Functions

### `baseModPolicy`

```tess
baseModPolicy : fun -> PolicySpec 'C
    with [/ctrl/Err, Alloc 'C, /mem/Read 'C, /mem/Write 'C]
```

Build a standard `/ext/PolicySpec 'C` granting core ECS, slab, events, time, mod, hooks,
and read-write `("grout", "ecs")` linear memory while denying input and GPU capabilities.

### `configureGroutEnv`

```tess
configureGroutEnv : fun
    env: ptr 'C (EnvBuilder 'C)
    hctx: ptr 'C WasmHostContext
    policy: ptr 'C (PolicySpec 'C)
    wire_plan: opt ptr 'C (AbiWirePlan 'C)
    consumer_mf: opt ptr 'C (AbiManifest 'C)
-> ()
    with [/host/Interop, /ctrl/Err, Alloc 'C, /mem/Read 'C, /mem/Write 'C]
```

Configure a Layer 1 `EnvBuilder 'C` for standard Layer 2 capabilities plus any `extra_env_fn` hook.

### `fullHostPolicy`

```tess
fullHostPolicy : fun -> PolicySpec 'C
    with [/ctrl/Err, Alloc 'C, /mem/Read 'C, /mem/Write 'C]
```

Build a `/ext/PolicySpec 'C` granting all standard Layer 2 capabilities (ECS, events, time, input, window, gfx, mod).

### `inputModPolicy`

```tess
inputModPolicy : fun -> PolicySpec 'C
    with [/ctrl/Err, Alloc 'C, /mem/Read 'C, /mem/Write 'C]
```

Build a `/ext/PolicySpec 'C` granting core ECS/events/time plus `"grout.input"` while denying GPU access.

### `isCapPermitted`

```tess
isCapPermitted : fun
    policy: ptr 'C (PolicySpec 'C)
    $Rc: Region
    cap: str Rc
-> Bool
    with [/mem/Read Rc, /mem/Read 'C]
```

Return `true` when `policy` permits capability namespace `cap` (not denied and present).

### `readCallerMem0`

```tess
readCallerMem0 : fun caller: opt ptr 'C Opaque, ptr_off: U32, len: U32 -> str 'C
    with [/host/Interop, /ctrl/Err]
```

Borrow a bounds-checked slice from the active Wasm caller's default Memory 0.

### `runGuestSwapBackend`

```tess
runGuestSwapBackend : fun
    hctx: ptr 'C WasmHostContext
    orch: ptr 'C (ModOrchestrator 'C)
    $Out: Type
    $Rest: Row
    body: (fun -> Out with [GuestSwapBackend 'C, ...Rest])
-> Out
    with [
        /host/Interop
        /ctrl/Err
        /mem/Read 'Shared
        /mem/Write 'Shared
        Alloc 'C
        /mem/Read 'C
        /mem/Write 'C
        ...Rest
    ]
```

Discharge Layer 2 `/grout/reload/GuestSwapBackend 'C` against `hctx` for atomic Wasm hot reload.

### `runModWasmBackend`

```tess
runModWasmBackend : fun
    hctx: ptr 'C WasmHostContext
    $Out: Type
    $Rest: Row
    body: (fun -> Out with [ModWasmBackend 'C, ...Rest])
-> Out
    with [
        /host/Interop
        /ctrl/Err
        /mem/Read 'Shared
        /mem/Write 'Shared
        Alloc 'C
        /mem/Read 'C
        /mem/Write 'C
        ...Rest
    ]
```

Discharge Layer 2 `/grout/mod/ModWasmBackend 'C` against `hctx` using Layer 1 `EnvBuilder`.

### `summarizePolicy`

```tess
summarizePolicy : fun
    $Rp: Region
    spec: ptr Rp (PolicySpec 'C)
-> struct { .owner_id: U32 = 0, .default_policy: enum [Attr backing U8] { .allow = 0, .deny = 1, .mock = 2, .attenuate = 3 } = .deny, .allow_fs_read: Bool = false, .allow_fs_write: Bool = false, .allow_net: Bool = false, .allow_ecs_write: Bool = true, .allow_gpu: Bool = false, .policy_hash: U64 = 0 }
    with [/mem/Read Rp, /mem/Read 'C]
```

Convert a `/ext/PolicySpec 'C` into a portable Meta-World `/grout/ecs/PermissionPolicy` summary.


# Module `/grout/reload`

Public `/grout/reload` facade exporting `/refl` `FieldSchema` migration,
unified guest hot reload (`GuestReloader`), live asset pack reload (`AssetReloader`),
and native `.so`/`.dylib`/`.dll` reload (`NativeReloader`).

| Item | Kind | Summary |
| --- | --- | --- |
| [`AssetCompiler`](#assetcompiler) | Effect | Algebraic effect abstracting in-process (`/tess/embed`), CLI, or mock `.tesspack` compilation. |
| [`AssetReloadEvent`](#assetreloadevent) | Type | Structured event record emitted for each asset reload attempt by `AssetReloader`. |
| [`AssetReloadOutcome`](#assetreloadoutcome) | Type | High-level outcome of attempting to poll or reload one watched `.tesspack` mount. |
| [`AssetReloader`](#assetreloader) | Type | Live mtime-polled hot reloader for declarative `.asset.tess` / `.tesspack` bundles. |
| [`AssetReloaderConfig`](#assetreloaderconfig) | Type | Configuration parameters for `AssetReloader RM`. |
| [`AssetSourcePair`](#assetsourcepair) | Type | Borrowed virtual-to-source path pair passed to `AssetReloader.watchPack`. |
| [`AssetWatchInput`](#assetwatchinput) | Type | One watched declarative asset source entry mapping a virtual `res://` path to a filesystem path. |
| [`AssetWatchStats`](#assetwatchstats) | Type | Read-only reload statistics for one watched `.tesspack` mount. |
| [`CliGuestCompiler`](#cliguestcompiler) | Type | Subprocess CLI compiler adapter discharging `GuestCompiler RM` via `tess build --target=wasm32`. |
| [`CliSharedLibCompiler`](#clisharedlibcompiler) | Type | Subprocess CLI compiler adapter discharging `SharedLibCompiler RM` via `tess build --target=native --emit=sharedlib`. |
| [`CompiledAssetPack`](#compiledassetpack) | Type | Compilation artifact returned by `AssetCompiler.compilePack`. |
| [`CompiledWasm`](#compiledwasm) | Type | Compilation artifact returned by `GuestCompiler.compileWasmSource`. |
| [`ComponentMigrationResult`](#componentmigrationresult) | Type | Return value of typed `migrateComponent` combining the updated handle and statistics. |
| [`DualModeExtension`](#dualmodeextension) | Type | Unified registration descriptor for first-party modules supporting dev-mode Wasm hot reload and release-mode static trusted native linkage. |
| [`DynLibLoader`](#dynlibloader) | Effect | Algebraic effect abstracting OS dynamic library loading (`dlopen`/`LoadLibrary`) and C-ABI symbol calls so `NativeReloader` remains 100% freestanding and mock-testable on `native` and `wasm32`. |
| [`FieldMigrationOp`](#fieldmigrationop) | Type | Classification of how a single destination field is populated during migration. |
| [`FieldMigrationPlan`](#fieldmigrationplan) | Type | Precomputed, validated migration program transforming raw value bytes from one `TypeSchema` to another. |
| [`FieldMigrationStep`](#fieldmigrationstep) | Type | Single precomputed field copy, numeric widening, or default-fill instruction. |
| [`GuestCompiler`](#guestcompiler) | Effect | Algebraic effect abstracting in-process (`libtess` / `/tess/embed`), CLI, or mock Wasm compilation. |
| [`GuestReloadEvent`](#guestreloadevent) | Type | Structured event record emitted for each reload attempt by `GuestReloader`. |
| [`GuestReloadOutcome`](#guestreloadoutcome) | Type | High-level outcome of attempting to poll or reload one watched guest mod. |
| [`GuestReloader`](#guestreloader) | Type | Live watcher and atomic hot-reload coordinator for Wasm guest mods and inline shaders. |
| [`GuestReloaderConfig`](#guestreloaderconfig) | Type | Configuration parameters for `GuestReloader RM`. |
| [`GuestSwapBackend`](#guestswapbackend) | Effect | Algebraic effect abstracting Wasmtime/JS instance staging, state transfer, and atomic swap. |
| [`GuestWatchStats`](#guestwatchstats) | Type | Read-only snapshot of one watched guest mod's reload statistics. |
| [`LibTessCCompiler`](#libtessccompiler) | Type | In-process `libtess.a` C-ABI compiler adapter discharging `GuestCompiler 'C` with zero subprocesses. Unused by `wasm32` or hosts that do not link `libtess.a` (eliminated by DCE). |
| [`MigrationPolicy`](#migrationpolicy) | Type | Policy controlling which structural and numeric schema transformations are permitted. |
| [`MigrationReport`](#migrationreport) | Type | Summary statistics produced by migrating a component, resource, or snapshot. |
| [`MigrationStatus`](#migrationstatus) | Type | High-level outcome of a component or resource schema migration. |
| [`NativeModuleDesc`](#nativemoduledesc) | Type | Registration descriptor passed to `NativeReloader.loadModule`. |
| [`NativeModuleStats`](#nativemodulestats) | Type | Read-only snapshot of one loaded native host module's statistics. |
| [`NativeReloadEvent`](#nativereloadevent) | Type | Structured event emitted for each reload attempt by `NativeReloader`. |
| [`NativeReloadOutcome`](#nativereloadoutcome) | Type | High-level outcome of polling or reloading a native shared-library host module. |
| [`NativeReloader`](#nativereloader) | Type | Versioned `--emit=sharedlib` native host module reloader managing `dlopen`/`LoadLibrary` swaps and state handoff against a `PersistentShell RM`. |
| [`NativeReloaderConfig`](#nativereloaderconfig) | Type | Configuration for `NativeReloader RM`. |
| [`NativeSymbolNames`](#nativesymbolnames) | Type | C-ABI symbol names resolved by `NativeReloader` from a `--emit=sharedlib` host module. |
| [`PersistentShell`](#persistentshell) | Type | Thin persistent host shell owning long-lived references and state handoff storage across native `.so`/`.dll` reloads. |
| [`ReloadMigrationHook`](#reloadmigrationhook) | Effect | Algebraic effect invoked between `on_unload` and `commitSwap` to run `/refl` `FieldSchema` migrations. |
| [`ResourceMigrationResult`](#resourcemigrationresult) | Type | Return value of typed `migrateResource` combining the updated handle and statistics. |
| [`ShaderPipelineSwapper`](#shaderpipelineswapper) | Effect | Algebraic effect receiving changed inline shaders decoded from a reloaded `.wasm`'s `tess.shaders` section. |
| [`SharedLibCompiler`](#sharedlibcompiler) | Effect | Algebraic effect compiling a native `.tess` host module into a versioned `.so`/`.dylib`/`.dll`. |
| [`buildVersionedLibPath`](#buildversionedlibpath) | Function | Build a versioned shared-library output path `<cache_dir>/<name>_v<gen><ext>`. |
| [`default_handoff_cap_bytes`](#default_handoff_cap_bytes) | Constant | Default host-owned state handoff buffer capacity in bytes (64 KiB). |
| [`deserializeWorldMigrating`](#deserializeworldmigrating) | Function | Deserialize a `"KITWORLD"` v1 snapshot into `world`, automatically migrating any component or singleton resource whose embedded snapshot `TypeSchema` differs from `world`'s registered schema. |
| [`migrateComponent`](#migratecomponent) | Function | Typed helper migrating registered component `stable_name` in `world` to type `T` with `default_val`. |
| [`migrateComponentSchema`](#migratecomponentschema) | Function | Migrate all live archetype columns of a component in `world` to `new_schema_in` (takes ownership). Validates the full `FieldMigrationPlan` atomically before mutating any slab or registry state. |
| [`migrateResource`](#migrateresource) | Function | Typed helper migrating registered portable resource `stable_name` in `world` to type `T` with `default_val`. |
| [`migrateResourceSchema`](#migrateresourceschema) | Function | Migrate a live portable singleton resource in `world` to `new_schema_in` (takes ownership). |
| [`module_version`](#module_version) | Constant | Version tag of the `/grout/reload` module contract. |
| [`native_module_abi_version`](#native_module_abi_version) | Constant | Canonical C-ABI contract version checked against `tess_host_mod_abi_version`. |
| [`runHostDynLibLoader`](#runhostdynlibloader) | Function | Discharge `DynLibLoader RM` against real OS dynamic loading (`/host/dlOpen`, `/host/dlSym`, `/host/dlClose`, `/host/dlError`). |
| [`runNoopMigrationHook`](#runnoopmigrationhook) | Function | Discharge `ReloadMigrationHook RM` as a no-op when no schema migrations are pending. |
| [`runNoopShaderSwapper`](#runnoopshaderswapper) | Function | Discharge `ShaderPipelineSwapper RM` as a no-op for headless or non-GPU hosts. |
| [`sharedLibExtension`](#sharedlibextension) | Function | Return the canonical dynamic shared library file extension for `os` (`".so"`, `".dylib"`, or `".dll"`). |
| [`validateCandidatePolicy`](#validatecandidatepolicy) | Function | Validate a candidate Wasm `AbiManifest` against an existing manifest (if present) and `PermissionPolicy`. |

## Effects

### `AssetCompiler`

```tess
AssetCompiler = effect Region
```

Algebraic effect abstracting in-process (`/tess/embed`), CLI, or mock `.tesspack` compilation.

**Operations**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `compilePack` | `fun ptr Self slice (AssetWatchInput Self) -> CompiledAssetPack Self with [/ctrl/Err, /mem/Read Self, /mem/Write Self, Alloc Self, FsRead Self]` | Compile `inputs` into a fresh `.tesspack` binary bundle. |

### `DynLibLoader`

```tess
DynLibLoader = effect Region
```

Algebraic effect abstracting OS dynamic library loading (`dlopen`/`LoadLibrary`) and C-ABI symbol calls
so `NativeReloader` remains 100% freestanding and mock-testable on `native` and `wasm32`.

**Operations**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `dlOpen` | `fun ptr Self slice U8 -> opt U64 with [/mem/Read Self, /mem/Write Self, Alloc Self]` | Load dynamic library at `path`, returning a non-zero opaque handle token or `null` on failure. |
| `dlSym` | `fun U64, ptr Self slice U8 -> opt U64 with [/mem/Read Self, /mem/Write Self, Alloc Self]` | Look up exported symbol `symbol` inside loaded library `handle`, returning a non-zero token or `null`. |
| `dlClose` | `fun U64 -> Bool with [/mem/Read Self, /mem/Write Self, Alloc Self]` | Unload dynamic library `handle`, returning `true` on success. |
| `dlLastError` | `fun ptr Self (ArrayList Self U8) -> () with [/ctrl/Err, /mem/Read Self, /mem/Write Self, Alloc Self]` | Append the most recent dynamic-loader error string into `out`. |
| `callAbiVersion` | `fun U64 -> U32 with [/ctrl/Err, /mem/Read Self, /mem/Write Self, Alloc Self]` | Invoke resolved `abi_version` symbol `sym_token` (`fun () -> U32`). |
| `callLifecycle` | `fun U64, opt ptr 'C Opaque -> I32 with [/ctrl/Err, /mem/Read Self, /mem/Write Self, Alloc Self]` | Invoke resolved `on_load` or `on_unload` symbol `sym_token` (`fun shell -> I32`). |
| `callOnReload` | `fun U64, opt ptr 'C Opaque, ptr Self slice U8 -> I32 with [/ctrl/Err, /mem/Read Self, /mem/Write Self, Alloc Self]` | Invoke resolved `on_reload` symbol `sym_token` passing `state_bytes` (`fun shell, ptr, len -> I32`). |
| `callExportState` | `fun U64, opt ptr 'C Opaque, ptr Self (ArrayList Self U8), USize -> I32 with [/ctrl/Err, /mem/Read Self, /mem/Write Self, Alloc Self]` | Invoke resolved `export_state` symbol `sym_token`, writing captured bytes into `out_state`; return status (`0` = ok). |
| `callStep` | `fun U64, opt ptr 'C Opaque, F32 -> I32 with [/ctrl/Err, /mem/Read Self, /mem/Write Self, Alloc Self]` | Invoke resolved `step` symbol `sym_token` (`fun shell, dt -> I32`). |

### `GuestCompiler`

```tess
GuestCompiler = effect Region
```

Algebraic effect abstracting in-process (`libtess` / `/tess/embed`), CLI, or mock Wasm compilation.

**Operations**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `compileWasmSource` | `fun ptr Self slice U8, ptr Self slice U8, ptr Self slice U8 -> CompiledWasm Self with [/ctrl/Err, /mem/Read Self, /mem/Write Self, Alloc Self, FsRead Self]` | Compile in-memory Tess `source_bytes` (read from `source_path`) into a Wasm32 guest artifact. |

### `GuestSwapBackend`

```tess
GuestSwapBackend = effect Region
```

Algebraic effect abstracting Wasmtime/JS instance staging, state transfer, and atomic swap.

**Operations**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `stageWasm` | `fun ptr Self slice U8, ptr Self slice U8, ptr Self (AbiManifest Self), struct { .owner_id: U32 = 0, .default_policy: enum [Attr backing U8] { .allow = 0, .deny = 1, .mock = 2, .attenuate = 3 } = .deny, .allow_fs_read: Bool = false, .allow_fs_write: Bool = false, .allow_net: Bool = false, .allow_ecs_write: Bool = true, .allow_gpu: Bool = false, .policy_hash: U64 = 0 }, U32, I32 -> U32 with [/ctrl/Err, /mem/Read Self, /mem/Write Self, Alloc Self]` | Compile and link a candidate Wasm instance on an isolated linker before tearing down the old instance. |
| `discardStaged` | `fun U32 -> () with [/mem/Read Self, /mem/Write Self, Alloc Self]` | Drop an uncommitted staged instance on rollback. |
| `exportState` | `fun U32, ptr Self (ArrayList Self U8) -> Bool with [/ctrl/Err, /mem/Read Self, /mem/Write Self, Alloc Self]` | Capture outgoing guest state via `export_state` into `out_state`; return `true` if state was captured. |
| `callLifecycle` | `fun U32, ptr 'Constant slice U8 -> () with [/ctrl/Err, /mem/Read Self, /mem/Write Self, Alloc Self]` | Invoke a zero-argument lifecycle or phase export on `guest_id` (e.g. `"on_unload"`, `"mod_declare"`, `"on_reload"`). |
| `commitSwap` | `fun ptr Self slice U8, U32, U32 -> () with [/ctrl/Err, /mem/Read Self, /mem/Write Self, Alloc Self]` | Commit the swap from `old_guest_id` to `new_guest_id`, dropping the old instance and linker. |
| `importState` | `fun U32, ptr Self slice U8 -> () with [/ctrl/Err, /mem/Read Self, /mem/Write Self, Alloc Self]` | Restore captured state bytes onto the newly swapped `guest_id` via `import_state`. |

### `ReloadMigrationHook`

```tess
ReloadMigrationHook = effect Region
```

Algebraic effect invoked between `on_unload` and `commitSwap` to run `/refl` `FieldSchema` migrations.

**Operations**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `migrateBeforeSwap` | `fun ptr Self slice U8, ptr Self (AbiManifest Self), ptr Self (ArrayList Self U8) -> U32 with [/ctrl/Err, /mem/Read Self, /mem/Write Self, Alloc Self]` | Migrate live ECS worlds or exported state snapshots for `mod_id`; return number of schemas migrated. |

### `ShaderPipelineSwapper`

```tess
ShaderPipelineSwapper = effect Region
```

Algebraic effect receiving changed inline shaders decoded from a reloaded `.wasm`'s `tess.shaders` section.

**Operations**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `swapShader` | `fun ptr Self slice U8, struct { .name: ptr Self slice U8, .target: U32 = 0, .spv_hash: U64 = 0, .manifest_json: ptr Self slice U8, .spv_bytes: ptr Self slice U8 } -> () with [/ctrl/Err, /mem/Read Self, /mem/Write Self, Alloc Self]` | Rebuild and atomically swap GPU pipelines for `entry` (unwinding `/ctrl/Err` rolls back to the prior pipeline). |

### `SharedLibCompiler`

```tess
SharedLibCompiler = effect Region
```

Algebraic effect compiling a native `.tess` host module into a versioned `.so`/`.dylib`/`.dll`.

**Operations**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `compileSharedLib` | `fun ptr Self slice U8, ptr Self slice U8, ptr Self (ArrayList Self U8) -> Bool with [/ctrl/Err, /mem/Read Self, /mem/Write Self, Alloc Self, FsRead Self, FsWrite Self]` | Compile `source_path` to a shared library at `out_lib_path`; append diagnostics to `diag_out` and return `true` on success. |

## Types

### `AssetReloadEvent`

```tess
AssetReloadEvent : fun RM: Region -> Type
```

Structured event record emitted for each asset reload attempt by `AssetReloader`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.mount_id` | `MountId` | Mounted pack identifier affected by this event. |
| `.outcome` | `AssetReloadOutcome` | Reload outcome classification. |
| `.generation` | `U32` | Active mount generation counter after the attempt. |
| `.detail` | `ArrayList RM U8` | Human-readable diagnostic or summary message. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $Rs: Region, self: ptr Rs (AssetReloadEvent RM) -> () with [/mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Write Rs, Alloc RM]` | Release owned diagnostic buffer. |

### `AssetReloadOutcome`

```tess
AssetReloadOutcome = AssetReloadOutcome
```

High-level outcome of attempting to poll or reload one watched `.tesspack` mount.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.unchanged` | `0` | No watched asset source file changed. |
| `.debouncing` | `1` | File change observed, waiting for `debounce_window` to settle. |
| `.reloaded` | `2` | Pack recompiled and atomically swapped in `AssetServer`. |
| `.compile_failed` | `3` | Compilation failed; prior mounted pack remains active. |
| `.reload_failed` | `4` | `AssetServer.reloadPackBytes` rejected the compiled bundle; prior pack remains active. |

### `AssetReloader`

```tess
AssetReloader : fun RM: Region -> Type
```

Live mtime-polled hot reloader for declarative `.asset.tess` / `.tesspack` bundles.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.config` | `AssetReloaderConfig` | Poller cadence and debounce settings. |
| `.entries` | `ArrayList RM (AssetWatchEntry RM)` | Registered watched pack entries. |
| `.last_poll` | `Instant` | Monotonic timestamp of the most recent poll sweep. |
| `.poll_initialized` | `Bool` | Whether `last_poll` has been initialized against `/time/Clock`. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun config: AssetReloaderConfig -> AssetReloader RM with [Clock]` | Initialize an `AssetReloader` with `config`, recording the initial clock reading. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (AssetReloader RM) -> () with [/mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Write Rs, Alloc RM]` | Release all watch entries and owned path buffers. |
| `watchPack` | `fun $Rs: Region, self: ptr Rs (AssetReloader RM), mount_id: MountId, $Rsl: Region, $Rv: Region, $Rp: Region, sources: ptr Rsl slice struct { .virtual_path: ptr Rv slice U8, .source_path: ptr Rp slice U8 } -> () with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Write Rs, /mem/Read Rsl, Alloc RM, /mem/Read Rv, /mem/Read Rp, FsRead RM]` | Register `sources` to watch and recompile into mounted pack `mount_id` on change. |
| `unwatchPack` | `fun $Rs: Region, self: ptr Rs (AssetReloader RM), mount_id: MountId -> Bool with [/mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Write Rs]` | Stop watching pack `mount_id`, returning `true` if it was actively watched. |
| `watchStats` | `fun $Rs: Region, self: ptr Rs (AssetReloader RM), mount_id: MountId -> opt AssetWatchStats with [/mem/Read RM, /mem/Read Rs]` | Return reload statistics for watched pack `mount_id`, or `null` if not watched. |
| `reloadPackNow` | `fun $Rs: Region, self: ptr Rs (AssetReloader RM), $Ra: Region, assets: ptr Ra (AssetServer RM), mount_id: MountId -> AssetReloadEvent RM with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Write Rs, /mem/Read Ra, Alloc RM, /mem/Write Ra, FsRead RM, AssetCompiler RM]` | Trigger an immediate recompile and reload of watched pack `mount_id`. |
| `poll` | `fun $Rs: Region, self: ptr Rs (AssetReloader RM), $Ra: Region, assets: ptr Ra (AssetServer RM), $Re: Region, events_out: ptr Re (ArrayList RM (AssetReloadEvent RM)) -> U32 with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Write Rs, /mem/Read Ra, Alloc RM, /mem/Write Ra, /mem/Read Re, /mem/Write Re, FsRead RM, Clock, AssetCompiler RM]` | Poll all watched packs via `/fs/FsRead` + `/time/Clock`, reloading settled changes into `assets`. |

### `AssetReloaderConfig`

```tess
AssetReloaderConfig = AssetReloaderConfig
```

Configuration parameters for `AssetReloader RM`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.poll_interval` | `Duration` | Minimum monotonic interval between filesystem mtime polls. |
| `.debounce_window` | `Duration` | Quiet period after an observed mtime change before recompiling (`Duration.zero` = immediate). |

### `AssetSourcePair`

```tess
AssetSourcePair : fun Rv: Region, Rs: Region -> Type
```

Borrowed virtual-to-source path pair passed to `AssetReloader.watchPack`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.virtual_path` | `ptr Rv slice U8` | Virtual path inside the `.tesspack` bundle. |
| `.source_path` | `ptr Rs slice U8` | Source file path on disk or in `MemoryFs`. |

### `AssetWatchInput`

```tess
AssetWatchInput : fun RM: Region -> Type
```

One watched declarative asset source entry mapping a virtual `res://` path to a filesystem path.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.virtual_path` | `ArrayList RM U8` | Virtual path inside the compiled `.tesspack` bundle (e.g. `"config.asset.tess"`). |
| `.source_path` | `ArrayList RM U8` | Source file path watched via `/fs/FsRead RM`. |
| `.last_mtime_ns` | `I128` | Last observed modification timestamp in nanoseconds. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $Rs: Region, self: ptr Rs (AssetWatchInput RM) -> () with [/mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Write Rs, Alloc RM]` | Release owned string buffers. |

### `AssetWatchStats`

```tess
AssetWatchStats = AssetWatchStats
```

Read-only reload statistics for one watched `.tesspack` mount.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.generation` | `U32` | Active mount generation counter. |
| `.rebuild_count` | `U32` | Total successful pack reloads completed. |
| `.fail_count` | `U32` | Total failed reload attempts. |

### `CliGuestCompiler`

```tess
CliGuestCompiler : fun RM: Region -> Type
```

Subprocess CLI compiler adapter discharging `GuestCompiler RM` via `tess build --target=wasm32`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.tess_bin` | `ArrayList RM U8` | Path to the `tess` CLI executable. |
| `.stdlib_root` | `ArrayList RM U8` | Optional `--stdlib-root` override path. |
| `.manifest_path` | `ArrayList RM U8` | Optional `--manifest` `package.tess` path. |
| `.scratch_dir` | `ArrayList RM U8` | Temporary directory for scratch `.wasm` compilation outputs. |
| `.seq` | `U64` | Monotonic counter producing unique scratch filenames. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun $R1: Region, tess_bin: ptr R1 slice U8, $R2: Region, stdlib_root: ptr R2 slice U8, $R3: Region, manifest_path: ptr R3 slice U8, $R4: Region, scratch_dir: ptr R4 slice U8 -> CliGuestCompiler RM with [/ctrl/Err, /mem/Read RM, /mem/Read R1, /mem/Write RM, /mem/Read R2, Alloc RM, /mem/Read R4, /mem/Read R3]` | Initialize a `CliGuestCompiler` targeting `tess_bin` and `scratch_dir`. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (CliGuestCompiler RM) -> () with [/mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Write Rs, Alloc RM]` | Release all owned path buffers. |
| `run` | `fun $Rs: Region, self: ptr Rs (CliGuestCompiler RM), $Out: Type, $Rest: Row, body: (fun () -> Out with [GuestCompiler RM, ...Rest]) -> Out with [/host/Interop, /ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Write Rs, Alloc RM, FsRead RM, FsWrite RM, Process RM, ...Rest]` | Execute `body` with `GuestCompiler RM` discharged via `tess build --target=wasm32`. |

### `CliSharedLibCompiler`

```tess
CliSharedLibCompiler : fun RM: Region -> Type
```

Subprocess CLI compiler adapter discharging `SharedLibCompiler RM` via `tess build --target=native --emit=sharedlib`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.tess_bin` | `ArrayList RM U8` | Path to the `tess` CLI executable. |
| `.stdlib_root` | `ArrayList RM U8` | Optional `--stdlib-root` override path. |
| `.manifest_path` | `ArrayList RM U8` | Optional `--manifest` `package.tess` path. |
| `.mode_flag` | `ArrayList RM U8` | Optional `-Dmode=...` build mode flag (e.g. `"debug"` or `"release-safe"`). |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun $R1: Region, tess_bin: ptr R1 slice U8, $R2: Region, stdlib_root: ptr R2 slice U8, $R3: Region, manifest_path: ptr R3 slice U8 -> CliSharedLibCompiler RM with [/ctrl/Err, /mem/Read RM, /mem/Read R1, /mem/Write RM, /mem/Read R2, Alloc RM, /mem/Read R3]` | Initialize a `CliSharedLibCompiler` targeting `tess_bin`. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (CliSharedLibCompiler RM) -> () with [/mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Write Rs, Alloc RM]` | Release all owned path buffers. |
| `run` | `fun $Rs: Region, self: ptr Rs (CliSharedLibCompiler RM), $Out: Type, $Rest: Row, body: (fun () -> Out with [SharedLibCompiler RM, ...Rest]) -> Out with [/host/Interop, /ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, Alloc RM, Process RM, ...Rest]` | Execute `body` with `SharedLibCompiler RM` discharged via `tess build --target=native --emit=sharedlib`. |

### `CompiledAssetPack`

```tess
CompiledAssetPack : fun RM: Region -> Type
```

Compilation artifact returned by `AssetCompiler.compilePack`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.ok` | `Bool` | `true` when `.tesspack` compilation succeeded. |
| `.pack_bytes` | `ArrayList RM U8` | Compiled binary `.tesspack` payload bytes. |
| `.diagnostics` | `ArrayList RM U8` | Human-readable compiler diagnostics. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $Rs: Region, self: ptr Rs (CompiledAssetPack RM) -> () with [/mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Write Rs, Alloc RM]` | Release owned byte buffers. |

### `CompiledWasm`

```tess
CompiledWasm : fun RM: Region -> Type
```

Compilation artifact returned by `GuestCompiler.compileWasmSource`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.ok` | `Bool` | `true` when compilation succeeded without errors. |
| `.wasm_bytes` | `ArrayList RM U8` | Emitted `.wasm` module bytes (with embedded `tess.abi` / `tess.shaders` / `tess.mod`). |
| `.abi_json` | `ArrayList RM U8` | Optional sidecar `.tess-abi.json` reflection manifest bytes. |
| `.diagnostics` | `ArrayList RM U8` | Human-readable compiler diagnostics. |
| `.error_count` | `U32` | Total error count reported by the compiler. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $Rs: Region, self: ptr Rs (CompiledWasm RM) -> () with [/mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Write Rs, Alloc RM]` | Release all owned byte buffers. |

### `ComponentMigrationResult`

```tess
ComponentMigrationResult : fun T: Type -> Type
```

Return value of typed `migrateComponent` combining the updated handle and statistics.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.component` | `Component T` | Typed handle for the migrated component. |
| `.report` | `MigrationReport` | Statistics describing the performed migration. |

### `DualModeExtension`

```tess
DualModeExtension : fun RM: Region -> Type
```

Unified registration descriptor for first-party modules supporting dev-mode Wasm hot reload
and release-mode static trusted native linkage.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.native_desc` | `struct { .manifest: ModManifest RM, .kind: enum [Attr backing U8] { .builtin = 0, .native = 1, .wasm = 2 } = .native, .policy: struct { .owner_id: U32 = 0, .default_policy: enum [Attr backing U8] { .allow = 0, .deny = 1, .mock = 2, .attenuate = 3 } = .deny, .allow_fs_read: Bool = false, .allow_fs_write: Bool = false, .allow_net: Bool = false, .allow_ecs_write: Bool = true, .allow_gpu: Bool = false, .policy_hash: U64 = 0 } = struct { .owner_id: U32 = 0, .default_policy: enum [Attr backing U8] { .allow = 0, .deny = 1, .mock = 2, .attenuate = 3 } = .deny, .allow_fs_read: Bool = false, .allow_fs_write: Bool = false, .allow_net: Bool = false, .allow_ecs_write: Bool = true, .allow_gpu: Bool = false, .policy_hash: U64 = 0 } { .default_policy: .allow, .allow_ecs_write: true, .owner_id: 0, .allow_fs_read: false, .allow_fs_write: false, .allow_net: false, .allow_gpu: false, .policy_hash: 0 }, .user_ctx: opt ptr RM Opaque = null, .on_declare: opt ptr 'Constant (fun ptr RM (ModPhaseCtx RM), opt ptr RM Opaque -> () with [/ctrl/Err, /mem/Read RM, /mem/Write RM, Alloc RM, ModWasmBackend RM]) = null, .on_wire: opt ptr 'Constant (fun ptr RM (ModPhaseCtx RM), opt ptr RM Opaque -> () with [/ctrl/Err, /mem/Read RM, /mem/Write RM, Alloc RM, ModWasmBackend RM]) = null, .on_ready: opt ptr 'Constant (fun ptr RM (ModPhaseCtx RM), opt ptr RM Opaque -> () with [/ctrl/Err, /mem/Read RM, /mem/Write RM, Alloc RM, ModWasmBackend RM]) = null, .on_unload: opt ptr 'Constant (fun ptr RM (ModPhaseCtx RM), opt ptr RM Opaque -> () with [/ctrl/Err, /mem/Read RM, /mem/Write RM, Alloc RM, ModWasmBackend RM]) = null }` | Trusted native extension descriptor used when `GuestReloaderConfig.dev_mode` is `false`. |
| `.wasm_source_path` | `ArrayList RM U8` | Source `.tess` entry path compiled to `.wasm` when `dev_mode` is `true`. |
| `.dep_paths` | `ArrayList RM (ArrayList RM U8)` | Additional watched dependency paths (shared types, inline shaders, manifests) in dev mode. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinitPaths` | `fun $Rs: Region, self: ptr Rs (DualModeExtension RM) -> () with [/mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Write Rs, Alloc RM]` | Release owned path buffers (does not deinit `native_desc` if already transferred). |

### `FieldMigrationOp`

```tess
FieldMigrationOp = FieldMigrationOp
```

Classification of how a single destination field is populated during migration.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.copy_exact` | `0` | Copy exact byte range from source offset to destination offset. |
| `.widen_uint_to_uint` | `1` | Zero-extend a narrower unsigned integer into a wider unsigned integer. |
| `.widen_sint_to_sint` | `2` | Sign-extend a narrower signed integer into a wider signed integer. |
| `.widen_uint_to_sint` | `3` | Zero-extend a narrower unsigned integer into a strictly wider signed integer. |
| `.widen_float_to_float` | `4` | Losslessly widen a narrower IEEE-754 float (`F16`/`F32`) to a wider float (`F32`/`F64`). |
| `.widen_int_to_float` | `5` | Losslessly convert an exact-precision integer into `F32` or `F64`. |
| `.fill_default` | `6` | Populate an added or reset field from captured `/refl/defaults` bytes (or zero bytes). |

### `FieldMigrationPlan`

```tess
FieldMigrationPlan : fun RM: Region -> Type
```

Precomputed, validated migration program transforming raw value bytes from one `TypeSchema` to another.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.identical` | `Bool` | `true` when source and destination schemas have identical layout hash and byte size. |
| `.old_size` | `U32` | Byte size of a source value. |
| `.new_size` | `U32` | Byte size of a destination value. |
| `.new_align` | `U32` | Required alignment of a destination value. |
| `.added_fields` | `U32` | Count of newly added fields in the destination schema. |
| `.removed_fields` | `U32` | Count of dropped fields from the source schema. |
| `.reordered_fields` | `U32` | Count of matched fields whose byte offset changed. |
| `.widened_fields` | `U32` | Count of matched fields losslessly widened to a larger numeric type. |
| `.reset_fields` | `U32` | Count of incompatible fields reset to defaults under `reset_incompatible_to_default`. |
| `.steps` | `ArrayList RM FieldMigrationStep` | Ordered field-level copy/widen/default instructions. |
| `.default_instance` | `ArrayList RM U8` | Optional full default instance bytes captured from the destination schema. |
| `.default_pool` | `ArrayList RM U8` | Cloned default value byte pool for per-field `.fill_default` steps. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $R: Region, self: ptr R (FieldMigrationPlan RM) -> () with [/mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Release all heap buffers owned by this migration plan. |
| `identity` | `fun sz: U32, al: U32 -> FieldMigrationPlan RM` | Construct an identity (no-op) plan for a schema of size `sz` and alignment `al`. |
| `build` | `fun $Ro: Region, old_sc: ptr Ro (TypeSchema RM), $Rn: Region, new_sc: ptr Rn (TypeSchema RM), policy: MigrationPolicy -> FieldMigrationPlan RM with [/ctrl/Err, /mem/Read RM, /mem/Read Ro, /mem/Write RM, /mem/Read Rn, Alloc RM]` | Build and validate a migration plan from `old_sc` to `new_sc` under `policy`. |
| `migrateValue` | `fun $Rs: Region, self: ptr Rs (FieldMigrationPlan RM), $Rsrc: Region, src: ptr Rsrc slice U8, $Rdst: Region, dst: ptr Rdst slice U8 -> () with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Read Rsrc, /mem/Read Rdst, /mem/Write Rdst]` | Transform one raw value `src` into `dst` according to this precomputed plan. |

### `FieldMigrationStep`

```tess
FieldMigrationStep = FieldMigrationStep
```

Single precomputed field copy, numeric widening, or default-fill instruction.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.op` | `FieldMigrationOp` | Operation to execute for this field. |
| `.src_off` | `U32` | Byte offset in the source struct (`0` for `.fill_default`). |
| `.src_size` | `U32` | Byte size of the source field (`0` for `.fill_default`). |
| `.dst_off` | `U32` | Byte offset in the destination struct. |
| `.dst_size` | `U32` | Byte size of the destination field. |
| `.src_signed` | `Bool` | Whether the source integer is signed (used by `.widen_int_to_float`). |
| `.default_off` | `U32` | Offset of per-field default bytes in `FieldMigrationPlan.default_pool`. |
| `.default_len` | `U32` | Length of per-field default bytes (`0` when zero-initialized). |

### `GuestReloadEvent`

```tess
GuestReloadEvent : fun RM: Region -> Type
```

Structured event record emitted for each reload attempt by `GuestReloader`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.mod_id` | `ArrayList RM U8` | Identifier of the affected mod. |
| `.outcome` | `GuestReloadOutcome` | Reload outcome classification. |
| `.generation` | `U64` | Active generation counter after the attempt. |
| `.shaders_swapped` | `U32` | Number of inline shaders swapped via `ShaderPipelineSwapper`. |
| `.shaders_skipped` | `U32` | Number of inline shaders skipped because their `spv_hash` was unchanged. |
| `.schemas_migrated` | `U32` | Number of ECS schemas migrated via `ReloadMigrationHook`. |
| `.detail` | `ArrayList RM U8` | Human-readable diagnostic or summary message. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $Rs: Region, self: ptr Rs (GuestReloadEvent RM) -> () with [/mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Write Rs, Alloc RM]` | Release owned string buffers. |

### `GuestReloadOutcome`

```tess
GuestReloadOutcome = GuestReloadOutcome
```

High-level outcome of attempting to poll or reload one watched guest mod.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.unchanged` | `0` | No watched source or dependency file changed. |
| `.debouncing` | `1` | File change observed, waiting for `debounce_window` to settle. |
| `.reloaded` | `2` | Guest recompiled, verified, migrated, swapped, and inline shaders updated. |
| `.compile_failed` | `3` | Compilation failed; prior live guest remains active. |
| `.policy_denied` | `4` | ABI reload check or `PermissionPolicy` denied the candidate; prior guest remains active. |
| `.stage_failed` | `5` | Staging/instantiation failed; prior live guest remains active. |
| `.migration_failed` | `6` | `/refl` schema migration failed; staged guest discarded and prior guest remains active. |
| `.swap_failed` | `7` | Atomic swap or post-swap lifecycle failed. |
| `.shader_swap_failed` | `8` | Guest swapped cleanly, but one or more inline shader `HotPipeline` swaps failed and rolled back. |

### `GuestReloader`

```tess
GuestReloader : fun RM: Region -> Type
```

Live watcher and atomic hot-reload coordinator for Wasm guest mods and inline shaders.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.config` | `GuestReloaderConfig` | Poller cadence, debounce, migration policy, and dev/release mode switch. |
| `.entries` | `ArrayList RM (GuestWatchEntry RM)` | Registered guest watch entries. |
| `.last_poll` | `Instant` | Monotonic timestamp of the most recent poll sweep. |
| `.poll_initialized` | `Bool` | Whether `last_poll` has been initialized against `/time/Clock`. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun config: GuestReloaderConfig -> GuestReloader RM with [Clock]` | Initialize a `GuestReloader` with `config`, recording the initial clock reading. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (GuestReloader RM) -> () with [/mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Write Rs, Alloc RM]` | Release all watch entries and cached shader tables. |
| `watchMod` | `fun $Rs: Region, self: ptr Rs (GuestReloader RM), $Rm: Region, mod_id: ptr Rm slice U8, $Rp: Region, source_path: ptr Rp slice U8, $Rd: Region, $Rd2: Region, dep_paths: ptr Rd slice ptr Rd2 slice U8 -> () with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Write Rs, /mem/Read Rm, Alloc RM, /mem/Read Rd, /mem/Read Rp, /mem/Read Rd2, FsRead RM]` | Register a source file (and optional dependency paths) for live hot reload of `mod_id`. |
| `seedShadersFromWasm` | `fun $Rs: Region, self: ptr Rs (GuestReloader RM), $Rm: Region, mod_id: ptr Rm slice U8, $Rw: Region, wasm_bytes: ptr Rw slice U8 -> U32 with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Write Rs, /mem/Read Rm, Alloc RM, /mem/Read Rw]` | Seed initial inline shader hashes from a mod's initial `.wasm` binary so unchanged shaders skip swaps on first reload. |
| `unwatchMod` | `fun $Rs: Region, self: ptr Rs (GuestReloader RM), $Rm: Region, mod_id: ptr Rm slice U8 -> Bool with [/mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Write Rs, /mem/Read Rm]` | Stop watching `mod_id`, returning `true` if it was actively watched. |
| `watchStats` | `fun $Rs: Region, self: ptr Rs (GuestReloader RM), $Rm: Region, mod_id: ptr Rm slice U8 -> opt GuestWatchStats with [/mem/Read RM, /mem/Read Rs, /mem/Read Rm]` | Return reload statistics for watched mod `mod_id`, or `null` if not watched. |
| `lastError` | `fun $Rs: Region, self: ptr Rs (GuestReloader RM), $Rm: Region, mod_id: ptr Rm slice U8 -> ptr RM slice U8 with [/mem/Read RM, /mem/Read Rs, /mem/Read Rm]` | Return the most recent error message recorded for watched mod `mod_id`. |
| `registerDualMode` | `fun $Rs: Region, self: ptr Rs (GuestReloader RM), $Ro: Region, orch: ptr Ro (ModOrchestrator RM), desc_in: DualModeExtension RM -> ModHandle with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Write Rs, /mem/Read Ro, Alloc RM, /mem/Write Ro, FsRead RM, GuestCompiler RM]` | Register a first-party dual-mode extension: compiles & watches as hot-reloadable Wasm when `config.dev_mode` is `true`, or links statically as a trusted native extension in release mode. |
| `reloadModNow` | `fun $Rs: Region, self: ptr Rs (GuestReloader RM), host: struct { .meta: ptr RM (MetaWorld RM), .hooks: ptr RM (HookRegistry RM), .assets: ptr RM (AssetServer RM) }, $Ro: Region, orch: ptr Ro (ModOrchestrator RM), $Rm: Region, mod_id: ptr Rm slice U8 -> GuestReloadEvent RM with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Write Rs, /mem/Read Ro, Alloc RM, /mem/Read Rm, /mem/Write Ro, FsRead RM, ReloadMigrationHook RM, ShaderPipelineSwapper RM, GuestCompiler RM, GuestSwapBackend RM]` | Force an immediate reload of watched mod `mod_id` regardless of poll interval or mtime. |
| `poll` | `fun $Rs: Region, self: ptr Rs (GuestReloader RM), host: struct { .meta: ptr RM (MetaWorld RM), .hooks: ptr RM (HookRegistry RM), .assets: ptr RM (AssetServer RM) }, $Ro: Region, orch: ptr Ro (ModOrchestrator RM), $Re: Region, events_out: ptr Re (ArrayList RM (GuestReloadEvent RM)) -> U32 with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Write Rs, /mem/Read Ro, Alloc RM, /mem/Read Re, /mem/Write Re, /mem/Write Ro, FsRead RM, ReloadMigrationHook RM, ShaderPipelineSwapper RM, Clock, GuestCompiler RM, GuestSwapBackend RM]` | Poll all watched guest mods via `/fs/FsRead` + `/time/Clock`, reloading settled changes and appending events into `events_out`. Returns the number of mods successfully reloaded. |

### `GuestReloaderConfig`

```tess
GuestReloaderConfig = GuestReloaderConfig
```

Configuration parameters for `GuestReloader RM`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.poll_interval` | `Duration` | Minimum monotonic interval between filesystem mtime polls. |
| `.debounce_window` | `Duration` | Quiet period after an observed mtime change before recompiling (`Duration.zero` = immediate). |
| `.migration_policy` | `MigrationPolicy` | Default `/refl` `FieldSchema` migration policy. |
| `.dev_mode` | `Bool` | When `true`, first-party `DualModeExtension`s run as hot-reloadable Wasm; when `false`, they link statically as native plugins. |

### `GuestWatchStats`

```tess
GuestWatchStats = GuestWatchStats
```

Read-only snapshot of one watched guest mod's reload statistics.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.generation` | `U64` | Active generation counter (`1` before first reload). |
| `.rebuild_count` | `U32` | Total successful hot reloads completed. |
| `.fail_count` | `U32` | Total failed reload attempts (compile, policy, stage, migration, or shader errors). |
| `.shader_count` | `U32` | Number of distinct inline shaders cached for this mod. |

### `LibTessCCompiler`

```tess
LibTessCCompiler = newtype struct { .handle: opt ptr 'C Opaque = null }
```

In-process `libtess.a` C-ABI compiler adapter discharging `GuestCompiler 'C` with zero subprocesses.
Unused by `wasm32` or hosts that do not link `libtess.a` (eliminated by DCE).

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.handle` | `opt ptr 'C Opaque` | Opaque `TessCompiler*` handle allocated by `tess_compiler_new`. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun stdlib_root: ptr 'C slice U8, manifest_path: ptr 'C slice U8, release_safe: Bool -> LibTessCCompiler with [/host/Interop, /ctrl/Err, /mem/Read 'C]` | Create a new in-process `libtess` compiler configured with `stdlib_root` and optional `manifest_path`. |
| `deinit` | `fun $Rs: Region, self: ptr Rs LibTessCCompiler -> () with [/host/Interop, /mem/Read Rs, /mem/Write Rs]` | Free the underlying `TessCompiler*` handle. |
| `compileSource` | `fun $Rs: Region, self: ptr Rs LibTessCCompiler, source_path: ptr 'C slice U8, source_bytes: ptr 'C slice U8 -> CompiledWasm 'C with [/host/Interop, /ctrl/Err, /mem/Read Rs, /mem/Read 'C, /mem/Write 'C, Alloc 'C]` | Compile in-memory Tess `source_bytes` to `.wasm` + `.tess-abi.json` in process. |
| `run` | `fun $Rs: Region, self: ptr Rs LibTessCCompiler, $Out: Type, $Rest: Row, body: (fun () -> Out with [GuestCompiler 'C, ...Rest]) -> Out with [/host/Interop, /ctrl/Err, /mem/Read Rs, /mem/Read 'C, /mem/Write 'C, Alloc 'C, ...Rest]` | Execute `body` with `GuestCompiler 'C` discharged in-process by this `libtess` compiler. |

### `MigrationPolicy`

```tess
MigrationPolicy = MigrationPolicy
```

Policy controlling which structural and numeric schema transformations are permitted.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.allow_field_addition` | `Bool` | Permit newly added fields in the target schema (initialized via `/refl/defaults` or zeroed). |
| `.allow_field_removal` | `Bool` | Permit dropping fields present in the source schema but absent in the target schema. |
| `.allow_field_reorder` | `Bool` | Permit fields whose byte offset changed between source and target schemas. |
| `.allow_numeric_widening` | `Bool` | Permit lossless numeric widening (`U8->U16/U32/U64`, `I8->I16/I32/I64`, `U_w->I_k` for `w<k`, `F16->F32/F64`, `F32->F64`). |
| `.allow_int_to_float_widening` | `Bool` | Permit lossless exact integer-to-float widening (`U8/I8/U16/I16->F32`, `<=32-bit int->F64`). |
| `.reset_incompatible_to_default` | `Bool` | When `true`, incompatibly typed fields reset to their default bytes instead of failing with `'IncompatibleSchema`. |

### `MigrationReport`

```tess
MigrationReport = MigrationReport
```

Summary statistics produced by migrating a component, resource, or snapshot.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.status` | `MigrationStatus` | High-level migration outcome. |
| `.rows_migrated` | `U32` | Number of live entity rows or resource instances transformed. |
| `.archetypes_migrated` | `U32` | Number of archetypes whose column buffers were rebuilt. |
| `.added_fields` | `U32` | Count of newly added fields initialized via defaults/zeros. |
| `.removed_fields` | `U32` | Count of dropped fields omitted from the destination layout. |
| `.reordered_fields` | `U32` | Count of matched fields whose byte offset changed. |
| `.widened_fields` | `U32` | Count of matched fields losslessly widened to a larger numeric type. |
| `.reset_fields` | `U32` | Count of incompatible fields reset to defaults under `reset_incompatible_to_default`. |

### `MigrationStatus`

```tess
MigrationStatus = MigrationStatus
```

High-level outcome of a component or resource schema migration.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.unchanged` | `0` | Schemas had identical layout hash and size; no data movement occurred. |
| `.migrated` | `1` | Existing live storage was migrated to the new schema. |
| `.registered_new` | `2` | Type was not previously registered and was registered directly. |

### `NativeModuleDesc`

```tess
NativeModuleDesc : fun RM: Region -> Type
```

Registration descriptor passed to `NativeReloader.loadModule`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.name` | `ArrayList RM U8` | Logical module name (used to name `<cache_dir>/<name>_v<gen><ext>`). |
| `.source_path` | `ArrayList RM U8` | Primary `.tess` source path compiled with `--emit=sharedlib`. |
| `.dep_paths` | `ArrayList RM (ArrayList RM U8)` | Optional additional watched dependency paths. |
| `.cache_dir` | `ArrayList RM U8` | Directory where versioned `.so`/`.dylib`/`.dll` artifacts are written. |
| `.symbols` | `NativeSymbolNames` | C-ABI symbol names exported by this module. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $Rs: Region, self: ptr Rs (NativeModuleDesc RM) -> () with [/mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Write Rs, Alloc RM]` | Release owned string buffers. |

### `NativeModuleStats`

```tess
NativeModuleStats = NativeModuleStats
```

Read-only snapshot of one loaded native host module's statistics.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.generation` | `U64` | Active reload generation (`1` on initial load). |
| `.rebuild_count` | `U32` | Total successful hot reloads completed. |
| `.fail_count` | `U32` | Total failed reload attempts. |
| `.loaded` | `Bool` | Whether a dynamic library handle is currently loaded. |

### `NativeReloadEvent`

```tess
NativeReloadEvent : fun RM: Region -> Type
```

Structured event emitted for each reload attempt by `NativeReloader`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.name` | `ArrayList RM U8` | Logical name of the native host module. |
| `.outcome` | `NativeReloadOutcome` | Reload attempt outcome. |
| `.generation` | `U64` | Active generation counter after the attempt. |
| `.lib_path` | `ArrayList RM U8` | Versioned library path attempted or currently active. |
| `.detail` | `ArrayList RM U8` | Human-readable diagnostic or summary message. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $Rs: Region, self: ptr Rs (NativeReloadEvent RM) -> () with [/mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Write Rs, Alloc RM]` | Release owned string buffers. |

### `NativeReloadOutcome`

```tess
NativeReloadOutcome = NativeReloadOutcome
```

High-level outcome of polling or reloading a native shared-library host module.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.unchanged` | `0` | No watched source or dependency changed. |
| `.debouncing` | `1` | File change observed, awaiting `debounce_window`. |
| `.reloaded` | `2` | New versioned `.so`/`.dylib`/`.dll` compiled, verified, swapped, and old handle closed. |
| `.compile_failed` | `3` | `--emit=sharedlib` compilation failed; prior library remains loaded and active. |
| `.load_failed` | `4` | `dlOpen` failed; prior library remains loaded and active. |
| `.abi_mismatch` | `5` | `tess_host_mod_abi_version` mismatched expected version; new library closed and prior kept. |
| `.init_failed` | `6` | Incoming `on_reload` / `on_load` returned non-zero status. |

### `NativeReloader`

```tess
NativeReloader : fun RM: Region -> Type
```

Versioned `--emit=sharedlib` native host module reloader managing `dlopen`/`LoadLibrary` swaps
and state handoff against a `PersistentShell RM`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.config` | `NativeReloaderConfig` | Watcher cadence, ABI version expectation, and shared-library extension. |
| `.entries` | `ArrayList RM (NativeModuleEntry RM)` | Registered native host modules. |
| `.last_poll` | `Instant` | Monotonic timestamp of the most recent poll sweep. |
| `.poll_initialized` | `Bool` | Whether `last_poll` has been initialized. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun config: NativeReloaderConfig -> NativeReloader RM with [Clock]` | Initialize a `NativeReloader` with `config`. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (NativeReloader RM) -> () with [/mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Write Rs, Alloc RM]` | Release entry metadata buffers (call `unloadAll` first to cleanly close loaded OS handles). |
| `loadModule` | `fun $Rs: Region, self: ptr Rs (NativeReloader RM), $Rsh: Region, shell: ptr Rsh (PersistentShell RM), desc_in: NativeModuleDesc RM -> USize with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Write Rs, /mem/Read Rsh, Alloc RM, /mem/Write Rsh, FsRead RM, FsWrite RM, DynLibLoader RM, SharedLibCompiler RM]` | Compile, ABI-check, `dlOpen`, and invoke `on_load` for a new native host module (takes ownership of `desc_in`). |
| `callStep` | `fun $Rs: Region, self: ptr Rs (NativeReloader RM), $Rn: Region, name: ptr Rn slice U8, $Rsh: Region, shell: ptr Rsh (PersistentShell RM), dt: F32 -> I32 with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Read Rn, Alloc RM, /mem/Read Rsh, DynLibLoader RM]` | Invoke the `step` callback on loaded native module `name`, returning its status code. |
| `resolveSymbol` | `fun $Rs: Region, self: ptr Rs (NativeReloader RM), $Rn: Region, name: ptr Rn slice U8, $Rsym: Region, symbol: ptr Rsym slice U8 -> opt U64 with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Read Rn, Alloc RM, /mem/Read Rsym, DynLibLoader RM]` | Dynamically resolve an arbitrary exported symbol from loaded native module `name`. |
| `moduleStats` | `fun $Rs: Region, self: ptr Rs (NativeReloader RM), $Rn: Region, name: ptr Rn slice U8 -> opt NativeModuleStats with [/mem/Read RM, /mem/Read Rs, /mem/Read Rn]` | Return reload statistics for native module `name`, or `null` if unknown. |
| `currentLibPath` | `fun $Rs: Region, self: ptr Rs (NativeReloader RM), $Rn: Region, name: ptr Rn slice U8 -> ptr RM slice U8 with [/mem/Read RM, /mem/Read Rs, /mem/Read Rn]` | Return the active versioned shared-library path for native module `name`. |
| `lastError` | `fun $Rs: Region, self: ptr Rs (NativeReloader RM), $Rn: Region, name: ptr Rn slice U8 -> ptr RM slice U8 with [/mem/Read RM, /mem/Read Rs, /mem/Read Rn]` | Return the most recent error message recorded for native module `name`. |
| `reloadModuleNow` | `fun $Rs: Region, self: ptr Rs (NativeReloader RM), $Rsh: Region, shell: ptr Rsh (PersistentShell RM), $Rn: Region, name: ptr Rn slice U8 -> NativeReloadEvent RM with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Write Rs, /mem/Read Rsh, Alloc RM, /mem/Write Rsh, /mem/Read Rn, FsRead RM, FsWrite RM, DynLibLoader RM, SharedLibCompiler RM]` | Force an immediate reload of native module `name` regardless of poll interval or mtime. |
| `poll` | `fun $Rs: Region, self: ptr Rs (NativeReloader RM), $Rsh: Region, shell: ptr Rsh (PersistentShell RM), $Re: Region, events_out: ptr Re (ArrayList RM (NativeReloadEvent RM)) -> U32 with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Write Rs, /mem/Read Rsh, Alloc RM, /mem/Write Rsh, /mem/Read Re, /mem/Write Re, FsRead RM, FsWrite RM, Clock, DynLibLoader RM, SharedLibCompiler RM]` | Poll all watched native host modules via `/fs/FsRead` + `/time/Clock`, reloading settled changes. |
| `unloadModule` | `fun $Rs: Region, self: ptr Rs (NativeReloader RM), $Rsh: Region, shell: ptr Rsh (PersistentShell RM), $Rn: Region, name: ptr Rn slice U8 -> Bool with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Write Rs, /mem/Read Rsh, Alloc RM, /mem/Read Rn, FsWrite RM, DynLibLoader RM]` | Cleanly invoke `on_unload`, close the OS handle, and remove the versioned library for `name`. |
| `unloadAll` | `fun $Rs: Region, self: ptr Rs (NativeReloader RM), $Rsh: Region, shell: ptr Rsh (PersistentShell RM) -> USize with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Write Rs, /mem/Read Rsh, Alloc RM, FsWrite RM, DynLibLoader RM]` | Cleanly unload all active native host modules in reverse load order. |

### `NativeReloaderConfig`

```tess
NativeReloaderConfig = NativeReloaderConfig
```

Configuration for `NativeReloader RM`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.poll_interval` | `Duration` | Minimum monotonic interval between filesystem mtime polls. |
| `.debounce_window` | `Duration` | Quiet period after an observed mtime change before recompiling (`Duration.zero` = immediate). |
| `.expected_abi_version` | `U32` | Expected C-ABI contract version (`native_module_abi_version` by default). |
| `.lib_ext` | `ptr 'Constant slice U8` | Shared library filename extension (`".so"`, `".dylib"`, or `".dll"`). |
| `.cleanup_old_files` | `Bool` | Whether to remove superseded versioned `.so`/`.dylib`/`.dll` files after `dlClose`. |

### `NativeSymbolNames`

```tess
NativeSymbolNames = NativeSymbolNames
```

C-ABI symbol names resolved by `NativeReloader` from a `--emit=sharedlib` host module.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.abi_version` | `ptr 'Constant slice U8` | Optional `fun () -> U32` returning the module's ABI contract version. |
| `.on_load` | `ptr 'Constant slice U8` | Optional `fun shell: opt ptr 'C Opaque -> I32` invoked on initial load (`0` = ok). |
| `.on_unload` | `ptr 'Constant slice U8` | Optional `fun shell: opt ptr 'C Opaque -> I32` invoked prior to unloading (`0` = ok). |
| `.on_reload` | `ptr 'Constant slice U8` | Optional `fun shell: opt ptr 'C Opaque, state_ptr: opt ptr 'C buffer U8, state_len: USize -> I32` invoked after swap (`0` = ok). |
| `.export_state` | `ptr 'Constant slice U8` | Optional `fun shell: opt ptr 'C Opaque, out_buf: opt ptr 'C buffer U8, cap: USize, out_len: opt ptr 'C USize -> I32` capturing state before unload. |
| `.step` | `ptr 'Constant slice U8` | Optional `fun shell: opt ptr 'C Opaque, dt: F32 -> I32` per-tick host module entry point. |

### `PersistentShell`

```tess
PersistentShell : fun RM: Region -> Type
```

Thin persistent host shell owning long-lived references and state handoff storage across native `.so`/`.dll` reloads.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.meta` | `opt ptr RM (MetaWorld RM)` | Optional pointer to the long-lived Host `MetaWorld`. |
| `.hooks` | `opt ptr RM (HookRegistry RM)` | Optional pointer to the shared Layer 1 `HookRegistry`. |
| `.assets` | `opt ptr RM (AssetServer RM)` | Optional pointer to the Layer 2 `AssetServer`. |
| `.primary_world_opaque` | `opt ptr 'C Opaque` | Opaque pointer to the primary Simulation World or host subsystem bundle. |
| `.user_context` | `opt ptr 'C Opaque` | Opaque user-defined host context (e.g., OS window, GPU device, swapchain). |
| `.generation` | `U64` | Monotonic reload generation counter incremented on each native module swap. |
| `.state_handoff` | `ArrayList RM U8` | Persistent host-owned scratch buffer transferring `export_state` bytes into `on_reload`. |
| `.handoff_cap` | `USize` | Maximum capacity in bytes allocated for `export_state` handoff. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun user_context: opt ptr 'C Opaque -> PersistentShell RM` | Initialize an empty persistent shell with optional `user_context`. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (PersistentShell RM) -> () with [/mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Write Rs, Alloc RM]` | Release the state handoff buffer owned by this shell. |
| `callbackShellPtr` | `fun $Rs: Region, self: ptr Rs (PersistentShell RM) -> opt ptr 'C Opaque with [/mem/Read Rs]` | Borrow the shell pointer passed to native module lifecycle callbacks (defaults to `user_context` or `primary_world_opaque`). |

### `ResourceMigrationResult`

```tess
ResourceMigrationResult : fun T: Type -> Type
```

Return value of typed `migrateResource` combining the updated handle and statistics.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.resource` | `Resource T` | Typed handle for the migrated resource. |
| `.report` | `MigrationReport` | Statistics describing the performed migration. |

## Constants

### `default_handoff_cap_bytes`

```tess
default_handoff_cap_bytes : USize
```

Default host-owned state handoff buffer capacity in bytes (64 KiB).

### `module_version`

```tess
module_version : U32
```

Version tag of the `/grout/reload` module contract.

### `native_module_abi_version`

```tess
native_module_abi_version : U32
```

Canonical C-ABI contract version checked against `tess_host_mod_abi_version`.

## Functions

### `buildVersionedLibPath`

```tess
buildVersionedLibPath : fun
    RM: Region
    $Rc: Region
    cache_dir: ptr Rc slice U8
    $Rn: Region
    name: ptr Rn slice U8
    generation: U64
    $Re: Region
    ext: ptr Re slice U8
-> ArrayList RM U8
    with [
        /ctrl/Err
        /mem/Read RM
        /mem/Read Rc
        /mem/Write RM
        /mem/Read Rn
        Alloc RM
        /mem/Read Re
    ]
```

Build a versioned shared-library output path `<cache_dir>/<name>_v<gen><ext>`.

### `deserializeWorldMigrating`

```tess
deserializeWorldMigrating : fun
    $Rw: Region
    $RM: Region
    $RSlab: Region
    world: ptr Rw (World RM RSlab)
    $RB: Region
    bytes: ptr RB slice U8
    $RMap: Region
    remap_out: ptr RMap (HashMapCustom RM EntityId EntityId ((Hash EntityId).hash) ((Hash EntityId).eql))
    policy: MigrationPolicy
    $RRep: Region
    report_out: ptr RRep MigrationReport
-> struct { .version: U32 = 0, .world_id: WorldId = /op/convert WorldId 0, .flags: U32 = 0, .entity_count: U32 = 0 }
    with [
        /ctrl/Err
        /mem/Read Rw
        /mem/Read RM
        /mem/Read RSlab
        /mem/Write RM
        Alloc RM
        /mem/Write RSlab
        /mem/Read RMap
        /mem/Read RB
        /mem/Write RMap
        /mem/Read RRep
        /mem/Write RRep
    ]
```

Deserialize a `"KITWORLD"` v1 snapshot into `world`, automatically migrating any component or
singleton resource whose embedded snapshot `TypeSchema` differs from `world`'s registered schema.

### `migrateComponent`

```tess
migrateComponent : fun
    $Rw: Region
    $RM: Region
    $RSlab: Region
    world: ptr Rw (World RM RSlab)
    T: Type
    $Rn: Region
    stable_name: ptr Rn slice U8
    default_val: T
    policy: MigrationPolicy
-> struct { .component: Component T, .report: MigrationReport = MigrationReport { .status: .unchanged, .rows_migrated: 0, .archetypes_migrated: 0, .added_fields: 0, .removed_fields: 0, .reordered_fields: 0, .widened_fields: 0, .reset_fields: 0 } }
    with [
        /ctrl/Err
        /mem/Read Rw
        /mem/Read RM
        /mem/Read RSlab
        /mem/Write RM
        Alloc RM
        /mem/Write RSlab
        /mem/Read Rn
    ]
```

Typed helper migrating registered component `stable_name` in `world` to type `T` with `default_val`.

### `migrateComponentSchema`

```tess
migrateComponentSchema : fun
    $Rw: Region
    $RM: Region
    $RSlab: Region
    world: ptr Rw (World RM RSlab)
    new_schema_in: TypeSchema RM
    policy: MigrationPolicy
-> MigrationReport
    with [
        /ctrl/Err
        /mem/Read Rw
        /mem/Read RM
        /mem/Read RSlab
        /mem/Write RM
        Alloc RM
        /mem/Write RSlab
    ]
```

Migrate all live archetype columns of a component in `world` to `new_schema_in` (takes ownership).
Validates the full `FieldMigrationPlan` atomically before mutating any slab or registry state.

### `migrateResource`

```tess
migrateResource : fun
    $Rw: Region
    $RM: Region
    $RSlab: Region
    world: ptr Rw (World RM RSlab)
    T: Type
    $Rn: Region
    stable_name: ptr Rn slice U8
    default_val: T
    policy: MigrationPolicy
-> struct { .resource: Resource T, .report: MigrationReport = MigrationReport { .status: .unchanged, .rows_migrated: 0, .archetypes_migrated: 0, .added_fields: 0, .removed_fields: 0, .reordered_fields: 0, .widened_fields: 0, .reset_fields: 0 } }
    with [
        /ctrl/Err
        /mem/Read Rw
        /mem/Read RM
        /mem/Read RSlab
        /mem/Write RM
        Alloc RM
        /mem/Write RSlab
        /mem/Read Rn
    ]
```

Typed helper migrating registered portable resource `stable_name` in `world` to type `T` with `default_val`.

### `migrateResourceSchema`

```tess
migrateResourceSchema : fun
    $Rw: Region
    $RM: Region
    $RSlab: Region
    world: ptr Rw (World RM RSlab)
    new_schema_in: TypeSchema RM
    policy: MigrationPolicy
-> MigrationReport
    with [
        /ctrl/Err
        /mem/Read Rw
        /mem/Read RM
        /mem/Read RSlab
        /mem/Write RM
        Alloc RM
        /mem/Write RSlab
    ]
```

Migrate a live portable singleton resource in `world` to `new_schema_in` (takes ownership).

### `runHostDynLibLoader`

```tess
runHostDynLibLoader : fun
    RM: Region
    $Out: Type
    $Rest: Row
    body: (fun () -> Out with [DynLibLoader RM, ...Rest])
-> Out
    with [
        /host/Interop
        /ctrl/Err
        /mem/Read RM
        /mem/Write RM
        Alloc RM
        ...Rest
    ]
```

Discharge `DynLibLoader RM` against real OS dynamic loading (`/host/dlOpen`, `/host/dlSym`, `/host/dlClose`, `/host/dlError`).

### `runNoopMigrationHook`

```tess
runNoopMigrationHook : fun
    RM: Region
    $Out: Type
    $Rest: Row
    body: (fun () -> Out with [ReloadMigrationHook RM, ...Rest])
-> Out
    with [...Rest]
```

Discharge `ReloadMigrationHook RM` as a no-op when no schema migrations are pending.

### `runNoopShaderSwapper`

```tess
runNoopShaderSwapper : fun
    RM: Region
    $Out: Type
    $Rest: Row
    body: (fun () -> Out with [ShaderPipelineSwapper RM, ...Rest])
-> Out
    with [...Rest]
```

Discharge `ShaderPipelineSwapper RM` as a no-op for headless or non-GPU hosts.

### `sharedLibExtension`

```tess
sharedLibExtension : fun
    os: enum { .unknown, .linux, .macos, .windows }
-> ptr 'Constant slice U8
```

Return the canonical dynamic shared library file extension for `os` (`".so"`, `".dylib"`, or `".dll"`).

### `validateCandidatePolicy`

```tess
validateCandidatePolicy : fun
    RM: Region
    $Ro: Region
    old_manifest: opt ptr Ro (AbiManifest RM)
    $Rn: Region
    new_manifest: ptr Rn (AbiManifest RM)
    policy: struct { .owner_id: U32 = 0, .default_policy: enum [Attr backing U8] { .allow = 0, .deny = 1, .mock = 2, .attenuate = 3 } = .deny, .allow_fs_read: Bool = false, .allow_fs_write: Bool = false, .allow_net: Bool = false, .allow_ecs_write: Bool = true, .allow_gpu: Bool = false, .policy_hash: U64 = 0 }
    $Re: Region
    err_out: ptr Re (ArrayList RM U8)
-> Bool
    with [
        /ctrl/Err
        /mem/Read RM
        /mem/Read Ro
        /mem/Write RM
        /mem/Read Rn
        Alloc RM
        /mem/Read Re
        /mem/Write Re
    ]
```

Validate a candidate Wasm `AbiManifest` against an existing manifest (if present) and `PermissionPolicy`.


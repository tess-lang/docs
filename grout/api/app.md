# Module `/grout/app`

Public `/grout/app` facade exporting concrete realtime application schedules
(`startup`, `fixed_update`, `frame_update`, `render`, `reload`, `shutdown`), `App RM RSlab`, and `FrameTime` / `GroutTime`.

| Item | Kind | Summary |
| --- | --- | --- |
| [`App`](#app) | Type | Concrete realtime application container uniting `MetaWorld`, `HookRegistry`, `AssetServer`, `ModOrchestrator`, Simulation Worlds, and the six canonical Hook Chain schedules. |
| [`AppSchedules`](#appschedules) | Type | Pre-defined typed Layer 1 `HookPoint` handles for all six concrete app schedules. |
| [`AppState`](#appstate) | Type | Heap-boxed internal state for `App RM RSlab` ensuring stable `ptr RM` references for `HostRefs`. |
| [`FixedStepCtx`](#fixedstepctx) | Type | Portable payload passed to `"app.fixed_update"` schedule hooks. |
| [`FrameCtx`](#framectx) | Type | Portable payload passed to `"app.frame_update"` schedule hooks. |
| [`FrameTime`](#frametime) | Type | Per-frame monotonic timing snapshot advanced once per rendered frame by the host. |
| [`GroutTime`](#grouttime) | Effect | Compiler-lowered boundary effect (`"grout.time"`) exposing frame timing to mods and systems. |
| [`HostApp`](#hostapp) | Type | Canonical desktop host application alias living in `'C` with Simulation Worlds in `'Ecs`. |
| [`ReloadCtx`](#reloadctx) | Type | Portable payload passed to `"app.reload"` schedule hooks. |
| [`RenderCtx`](#renderctx) | Type | Portable payload passed to `"app.render"` schedule hooks. |
| [`ScheduleKind`](#schedulekind) | Type | Enumeration of the six concrete Layer 2 realtime application schedules. |
| [`ShutdownCtx`](#shutdownctx) | Type | Portable payload passed to `"app.shutdown"` schedule hooks. |
| [`StartupCtx`](#startupctx) | Type | Portable payload passed to `"app.startup"` schedule hooks. |
| [`deltaSeconds`](#deltaseconds) | Function | Return the current frame delta time in seconds via `GroutTime`. |
| [`elapsedSeconds`](#elapsedseconds) | Function | Return total accumulated elapsed time in seconds via `GroutTime`. |
| [`frameNumber`](#framenumber) | Function | Return the current monotonic frame counter via `GroutTime`. |
| [`module_version`](#module_version) | Constant | Version tag of the `/grout/app` module contract. |
| [`nowNs`](#nowns) | Function | Return the current monotonic frame timestamp in nanoseconds via `GroutTime`. |
| [`runWithFrameTime`](#runwithframetime) | Function | Discharge `GroutTime` natively against a `FrameTime` struct via a zero-overhead `where` handler. |
| [`scheduleName`](#schedulename) | Function | Return the canonical Hook Chain point name for a `ScheduleKind`. |
| [`schedule_fixed_update`](#schedule_fixed_update) | Constant | Canonical hook point name for the fixed-timestep simulation schedule. |
| [`schedule_frame_update`](#schedule_frame_update) | Constant | Canonical hook point name for the variable-timestep frame update schedule. |
| [`schedule_reload`](#schedule_reload) | Constant | Canonical hook point name for the live hot-reload notification schedule. |
| [`schedule_render`](#schedule_render) | Constant | Canonical hook point name for the render submission schedule. |
| [`schedule_shutdown`](#schedule_shutdown) | Constant | Canonical hook point name for the graceful shutdown schedule. |
| [`schedule_startup`](#schedule_startup) | Constant | Canonical hook point name for the application startup schedule. |

## Effects

### `GroutTime`

```tess
GroutTime = effect
```

Compiler-lowered boundary effect (`"grout.time"`) exposing frame timing to mods and systems.

**Operations**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deltaSeconds` | `fun () -> F32` | Return the current frame delta time in seconds. |
| `elapsedSeconds` | `fun () -> F64` | Return total accumulated elapsed time in seconds since host startup. |
| `frameNumber` | `fun () -> U64` | Return the current monotonic frame counter. |
| `nowNs` | `fun () -> I64` | Return the current monotonic frame timestamp truncated to signed 64-bit nanoseconds. |

## Types

### `App`

```tess
App : fun RM: Region, RSlab: Region -> Type
```

Concrete realtime application container uniting `MetaWorld`, `HookRegistry`, `AssetServer`,
`ModOrchestrator`, Simulation Worlds, and the six canonical Hook Chain schedules.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.state` | `opt ptr RM struct { .meta: MetaWorld RM, .hooks: HookRegistry RM, .assets: AssetServer RM, .orchestrator: ModOrchestrator RM, .schedules: AppSchedules, .sim_worlds: ArrayList RM struct { .id: WorldId = /op/convert WorldId 2, .meta_entity: EntityId = /op/convert EntityId 0, .world: World RM RSlab, .active: Bool = true } = ArrayList RM struct { .id: WorldId = /op/convert WorldId 2, .meta_entity: EntityId = /op/convert EntityId 0, .world: World RM RSlab, .active: Bool = true } { .data: null, .count: 0, .capacity: 0 }, .next_world_id: U32 = 1, .fixed_hz: U32 = 60, .fixed_dt: F32 = 0.0166667, .max_fixed_steps: U32 = 8, .accumulator: F32 = 0.0, .tick: U64 = 0, .frame: U64 = 0, .elapsed_s: F64 = 0.0, .viewport_width: U32 = 0, .viewport_height: U32 = 0, .started: Bool = false, .shut_down: Bool = false }` | Heap-allocated application state in region `RM`. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun fixed_hz: U32 -> App RM RSlab with [/ctrl/Err, /mem/Read RM, /mem/Write RM, Alloc RM]` | Initialize a new `App` with fixed simulation frequency `fixed_hz` (`0` disables fixed stepping). |
| `deinit` | `fun $Rs: Region, self: ptr Rs (App RM RSlab) -> () with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Write Rs, Alloc RM, /mem/Read RSlab, /mem/Write RSlab]` | Release all simulation worlds, orchestrator state, hooks, assets, and Meta-World storage. |
| `hostRefs` | `fun $Rs: Region, self: ptr Rs (App RM RSlab) -> struct { .meta: ptr RM (MetaWorld RM), .hooks: ptr RM (HookRegistry RM), .assets: ptr RM (AssetServer RM) } with [/ctrl/Err, /mem/Read Rs]` | Build a `mod/HostRefs RM` view pointing to this app's `MetaWorld`, `HookRegistry`, and `AssetServer`. |
| `metaPtr` | `fun $Rs: Region, self: ptr Rs (App RM RSlab) -> ptr RM (MetaWorld RM) with [/ctrl/Err, /mem/Read Rs]` | Borrow this app's Host `MetaWorld`. |
| `hooksPtr` | `fun $Rs: Region, self: ptr Rs (App RM RSlab) -> ptr RM (HookRegistry RM) with [/ctrl/Err, /mem/Read Rs]` | Borrow this app's shared Layer 1 `HookRegistry`. |
| `assetsPtr` | `fun $Rs: Region, self: ptr Rs (App RM RSlab) -> ptr RM (AssetServer RM) with [/ctrl/Err, /mem/Read Rs]` | Borrow this app's Layer 2 `AssetServer`. |
| `orchestratorPtr` | `fun $Rs: Region, self: ptr Rs (App RM RSlab) -> ptr RM (ModOrchestrator RM) with [/ctrl/Err, /mem/Read Rs]` | Borrow this app's `ModOrchestrator`. |
| `schedules` | `fun $Rs: Region, self: ptr Rs (App RM RSlab) -> AppSchedules with [/ctrl/Err, /mem/Read RM, /mem/Read Rs]` | Return this app's typed `AppSchedules` handles. |
| `setViewport` | `fun $Rs: Region, self: ptr Rs (App RM RSlab), width: U32, height: U32 -> () with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM]` | Update the logical viewport dimensions passed to `"app.render"` hooks. |
| `setMaxFixedSteps` | `fun $Rs: Region, self: ptr Rs (App RM RSlab), max_steps: U32 -> () with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM]` | Configure the maximum number of fixed steps executed per `stepFrame`. |
| `tickCount` | `fun $Rs: Region, self: ptr Rs (App RM RSlab) -> U64 with [/ctrl/Err, /mem/Read RM, /mem/Read Rs]` | Return the current fixed-update tick count. |
| `frameCount` | `fun $Rs: Region, self: ptr Rs (App RM RSlab) -> U64 with [/ctrl/Err, /mem/Read RM, /mem/Read Rs]` | Return the current rendered frame count. |
| `createSimWorld` | `fun $Rs: Region, self: ptr Rs (App RM RSlab), $Rn: Region, name: ptr Rn slice U8, owner: opt EntityId -> WorldId with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Read Rn, Alloc RM, /mem/Read RSlab, /mem/Write RSlab]` | Create and register a new Simulation World in this app and its Host `MetaWorld`. |
| `simWorldPtr` | `fun $Rs: Region, self: ptr Rs (App RM RSlab), world_id: WorldId -> opt ptr RM (World RM RSlab) with [/ctrl/Err, /mem/Read RM, /mem/Read Rs]` | Look up a managed Simulation World pointer by `world_id`, or `null`. |
| `addNativeExtension` | `fun $Rs: Region, self: ptr Rs (App RM RSlab), desc: struct { .manifest: ModManifest RM, .kind: enum [Attr backing U8] { .builtin = 0, .native = 1, .wasm = 2 } = .native, .policy: struct { .owner_id: U32 = 0, .default_policy: enum [Attr backing U8] { .allow = 0, .deny = 1, .mock = 2, .attenuate = 3 } = .deny, .allow_fs_read: Bool = false, .allow_fs_write: Bool = false, .allow_net: Bool = false, .allow_ecs_write: Bool = true, .allow_gpu: Bool = false, .policy_hash: U64 = 0 } = struct { .owner_id: U32 = 0, .default_policy: enum [Attr backing U8] { .allow = 0, .deny = 1, .mock = 2, .attenuate = 3 } = .deny, .allow_fs_read: Bool = false, .allow_fs_write: Bool = false, .allow_net: Bool = false, .allow_ecs_write: Bool = true, .allow_gpu: Bool = false, .policy_hash: U64 = 0 } { .default_policy: .allow, .allow_ecs_write: true, .owner_id: 0, .allow_fs_read: false, .allow_fs_write: false, .allow_net: false, .allow_gpu: false, .policy_hash: 0 }, .user_ctx: opt ptr RM Opaque = null, .on_declare: opt ptr 'Constant (fun ptr RM (ModPhaseCtx RM), opt ptr RM Opaque -> () with [/ctrl/Err, /mem/Read RM, /mem/Write RM, Alloc RM, ModWasmBackend RM]) = null, .on_wire: opt ptr 'Constant (fun ptr RM (ModPhaseCtx RM), opt ptr RM Opaque -> () with [/ctrl/Err, /mem/Read RM, /mem/Write RM, Alloc RM, ModWasmBackend RM]) = null, .on_ready: opt ptr 'Constant (fun ptr RM (ModPhaseCtx RM), opt ptr RM Opaque -> () with [/ctrl/Err, /mem/Read RM, /mem/Write RM, Alloc RM, ModWasmBackend RM]) = null, .on_unload: opt ptr 'Constant (fun ptr RM (ModPhaseCtx RM), opt ptr RM Opaque -> () with [/ctrl/Err, /mem/Read RM, /mem/Write RM, Alloc RM, ModWasmBackend RM]) = null } -> ModHandle with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, Alloc RM]` | Register a trusted native or built-in extension with the application orchestrator. |
| `addWasmMod` | `fun $Rs: Region, self: ptr Rs (App RM RSlab), desc: (do ByteBuf = ArrayList RM U8; struct { .manifest: opt (ModManifest RM) = null, .wasm_bytes: ArrayList RM U8 = ArrayList RM U8 { .data: null, .count: 0, .capacity: 0 }, .sidecar_abi_json: ArrayList RM U8 = ArrayList RM U8 { .data: null, .count: 0, .capacity: 0 }, .policy: struct { .owner_id: U32 = 0, .default_policy: enum [Attr backing U8] { .allow = 0, .deny = 1, .mock = 2, .attenuate = 3 } = .deny, .allow_fs_read: Bool = false, .allow_fs_write: Bool = false, .allow_net: Bool = false, .allow_ecs_write: Bool = true, .allow_gpu: Bool = false, .policy_hash: U64 = 0 } = struct { .owner_id: U32 = 0, .default_policy: enum [Attr backing U8] { .allow = 0, .deny = 1, .mock = 2, .attenuate = 3 } = .deny, .allow_fs_read: Bool = false, .allow_fs_write: Bool = false, .allow_net: Bool = false, .allow_ecs_write: Bool = true, .allow_gpu: Bool = false, .policy_hash: U64 = 0 } { .default_policy: .deny, .allow_ecs_write: true, .owner_id: 0, .allow_fs_read: false, .allow_fs_write: false, .allow_net: false, .allow_gpu: false, .policy_hash: 0 } }) -> ModHandle with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, Alloc RM]` | Register a sandboxed Wasm32 guest mod with the application orchestrator. |
| `addScheduleGuest` | `fun $Rs: Region, self: ptr Rs (App RM RSlab), kind: ScheduleKind, owner_id: U32, phase: enum [Attr backing U8] { .before = 0, .around = 1, .after = 2 }, dep_rank: I32, priority: I32, guest_id: U32, $Re: Region, export_name: ptr Re slice U8 -> HookHandle with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, Alloc RM, /mem/Read Re]` | Register a guest hook export on one of the six concrete app schedules. |
| `startupWithBackend` | `fun $Rs: Region, self: ptr Rs (App RM RSlab) -> OrchestratorReport RM with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, Alloc RM, GuestHookDispatch RM, ModWasmBackend RM]` | Bootstrap all registered mods (`DAG` -> `declare` -> `wire` -> `ready`) and execute `"app.startup"` using an ambient `ModWasmBackend RM` and `/ext/GuestHookDispatch RM`. |
| `startup` | `fun $Rs: Region, self: ptr Rs (App RM RSlab) -> OrchestratorReport RM with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, Alloc RM]` | Bootstrap all native extensions and execute `"app.startup"` without a Wasm backend. |
| `runFixedUpdateWithDispatch` | `fun $Rs: Region, self: ptr Rs (App RM RSlab) -> () with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, Alloc RM, GuestHookDispatch RM]` | Execute a single `"app.fixed_update"` tick with an ambient `/ext/GuestHookDispatch RM`. |
| `runFrameUpdateWithDispatch` | `fun $Rs: Region, self: ptr Rs (App RM RSlab), dt: F32, alpha: F32 -> () with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, Alloc RM, GuestHookDispatch RM]` | Execute a single `"app.frame_update"` pass with an ambient `/ext/GuestHookDispatch RM`. |
| `runRenderWithDispatch` | `fun $Rs: Region, self: ptr Rs (App RM RSlab), alpha: F32 -> () with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, Alloc RM, GuestHookDispatch RM]` | Execute a single `"app.render"` pass with an ambient `/ext/GuestHookDispatch RM`. |
| `stepFrameWithDispatch` | `fun $Rs: Region, self: ptr Rs (App RM RSlab), dt: F32 -> U32 with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, Alloc RM, GuestHookDispatch RM]` | Advance one realtime frame by `dt` seconds (`0..=max_fixed_steps` fixed updates -> `frame_update` -> `render`), returning the number of fixed updates executed this frame. |
| `stepFrame` | `fun $Rs: Region, self: ptr Rs (App RM RSlab), dt: F32 -> U32 with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, Alloc RM]` | Advance one realtime frame for native-only hooks (`fixed_update` -> `frame_update` -> `render`). |
| `triggerReloadWithDispatch` | `fun $Rs: Region, self: ptr Rs (App RM RSlab), owner_id: U32, generation: U64 -> () with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, Alloc RM, GuestHookDispatch RM]` | Fire the `"app.reload"` Hook Chain with an ambient `/ext/GuestHookDispatch RM`. |
| `triggerReload` | `fun $Rs: Region, self: ptr Rs (App RM RSlab), owner_id: U32, generation: U64 -> () with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, Alloc RM]` | Fire the `"app.reload"` Hook Chain for native-only hooks. |
| `unloadModWithBackend` | `fun $Rs: Region, self: ptr Rs (App RM RSlab), $Ri: Region, mod_id: ptr Ri slice U8, cascade: Bool -> USize with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Read Ri, Alloc RM, ModWasmBackend RM]` | Cleanly unload mod `mod_id` through the orchestrator using Meta-World `DependsOn`/`OwnedBy` queries. |
| `unloadMod` | `fun $Rs: Region, self: ptr Rs (App RM RSlab), $Ri: Region, mod_id: ptr Ri slice U8, cascade: Bool -> USize with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Read Ri, Alloc RM]` | Cleanly unload a native mod without an active Wasm backend. |
| `shutdownWithBackend` | `fun $Rs: Region, self: ptr Rs (App RM RSlab), exit_code: I32 -> USize with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, Alloc RM, GuestHookDispatch RM, ModWasmBackend RM]` | Fire `"app.shutdown"` and unload all remaining active mods in reverse topological order. |
| `shutdown` | `fun $Rs: Region, self: ptr Rs (App RM RSlab), exit_code: I32 -> USize with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, Alloc RM]` | Fire `"app.shutdown"` and unload all remaining native extensions. |

### `AppSchedules`

```tess
AppSchedules = AppSchedules
```

Pre-defined typed Layer 1 `HookPoint` handles for all six concrete app schedules.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.startup` | `HookPoint StartupCtx ()` | `"app.startup"` (`StartupCtx -> ()`) hook point. |
| `.fixed_update` | `HookPoint FixedStepCtx ()` | `"app.fixed_update"` (`FixedStepCtx -> ()`) hook point. |
| `.frame_update` | `HookPoint FrameCtx ()` | `"app.frame_update"` (`FrameCtx -> ()`) hook point. |
| `.render` | `HookPoint RenderCtx ()` | `"app.render"` (`RenderCtx -> ()`) hook point. |
| `.reload` | `HookPoint ReloadCtx ()` | `"app.reload"` (`ReloadCtx -> ()`) hook point. |
| `.shutdown` | `HookPoint ShutdownCtx ()` | `"app.shutdown"` (`ShutdownCtx -> ()`) hook point. |

### `AppState`

```tess
AppState : fun RM: Region, RSlab: Region -> Type
```

Heap-boxed internal state for `App RM RSlab` ensuring stable `ptr RM` references for `HostRefs`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.meta` | `MetaWorld RM` | Host/App Meta-World storing extensions, windows, sim worlds, hooks, and packs. |
| `.hooks` | `HookRegistry RM` | Shared Layer 1 Hook Registry backing all schedules and cross-mod hook chains. |
| `.assets` | `AssetServer RM` | Layer 2 AssetServer mounting `.tesspack` bundles and blobs. |
| `.orchestrator` | `ModOrchestrator RM` | Two-tier mod orchestrator managing DAG wiring, `declare`/`wire`/`ready`, and unload. |
| `.schedules` | `AppSchedules` | Typed handles for the six concrete app schedule hook points. |
| `.sim_worlds` | `ArrayList RM struct { .id: WorldId = /op/convert WorldId 2, .meta_entity: EntityId = /op/convert EntityId 0, .world: World RM RSlab, .active: Bool = true }` | Managed Simulation Worlds tracked by this application. |
| `.next_world_id` | `U32` | Next simulation `WorldId` counter. |
| `.fixed_hz` | `U32` | Target fixed update frequency in Hz (`60` by default). |
| `.fixed_dt` | `F32` | Fixed timestep duration (`1.0 / fixed_hz`, or `0.0` when `fixed_hz == 0`). |
| `.max_fixed_steps` | `U32` | Maximum fixed steps executed in a single `stepFrame` to prevent spiral-of-death. |
| `.accumulator` | `F32` | Remaining unconsumed fixed-timestep accumulator in seconds. |
| `.tick` | `U64` | Monotonic fixed-update tick counter. |
| `.frame` | `U64` | Monotonic frame counter. |
| `.elapsed_s` | `F64` | Accumulated elapsed time in seconds. |
| `.viewport_width` | `U32` | Current viewport width in pixels (`0` headless). |
| `.viewport_height` | `U32` | Current viewport height in pixels (`0` headless). |
| `.started` | `Bool` | True after `startup` succeeds. |
| `.shut_down` | `Bool` | True after `shutdown` has run. |

### `FixedStepCtx`

```tess
FixedStepCtx = FixedStepCtx
```

Portable payload passed to `"app.fixed_update"` schedule hooks.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.tick` | `U64` | Zero-based monotonic fixed tick counter. |
| `.fixed_dt` | `F32` | Fixed timestep duration in seconds. |
| `.elapsed_s` | `F64` | Total accumulated simulation time in seconds. |

### `FrameCtx`

```tess
FrameCtx = FrameCtx
```

Portable payload passed to `"app.frame_update"` schedule hooks.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.frame` | `U64` | Zero-based monotonic rendered frame counter. |
| `.dt` | `F32` | Frame delta time in seconds. |
| `.alpha` | `F32` | Fixed-timestep interpolation factor in `[0.0, 1.0)`. |
| `.elapsed_s` | `F64` | Total accumulated wall/simulation time in seconds. |

### `FrameTime`

```tess
FrameTime = newtype struct { .dt: F32 = 0.0, .elapsed: F64 = 0.0, .frame: U64 = 0, .now_ns: I128 = 0 }
```

Per-frame monotonic timing snapshot advanced once per rendered frame by the host.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.dt` | `F32` | Elapsed seconds for the current frame. |
| `.elapsed` | `F64` | Total accumulated elapsed seconds since startup. |
| `.frame` | `U64` | Monotonic 1-based rendered frame counter. |
| `.now_ns` | `I128` | Host monotonic clock timestamp in nanoseconds for the current frame. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `advance` | `fun $R: Region, self: ptr R FrameTime, dt: F32, now_ns: I128 -> () with [/mem/Read R, /mem/Write R]` | Advance this frame clock by `dt` seconds at monotonic timestamp `now_ns`. |

### `HostApp`

```tess
HostApp = HostApp
```

Canonical desktop host application alias living in `'C` with Simulation Worlds in `'Ecs`.

### `ReloadCtx`

```tess
ReloadCtx = ReloadCtx
```

Portable payload passed to `"app.reload"` schedule hooks.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.owner_id` | `U32` | Owner extension ID that was reloaded (`0` for host-wide asset reload). |
| `.generation` | `U64` | New reload generation counter of the reloaded extension or mount. |
| `.reload_epoch` | `U64` | Current `AssetServer` reload epoch counter. |

### `RenderCtx`

```tess
RenderCtx = RenderCtx
```

Portable payload passed to `"app.render"` schedule hooks.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.frame` | `U64` | Current frame index matching `FrameCtx.frame`. |
| `.alpha` | `F32` | Interpolation factor in `[0.0, 1.0)` for smoothed rendering. |
| `.width` | `U32` | Viewport width in pixels (`0` in headless mode). |
| `.height` | `U32` | Viewport height in pixels (`0` in headless mode). |

### `ScheduleKind`

```tess
ScheduleKind = ScheduleKind
```

Enumeration of the six concrete Layer 2 realtime application schedules.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.startup` | `0` | One-shot startup schedule executed immediately after mod bootstrap. |
| `.fixed_update` | `1` | Deterministic fixed-timestep simulation tick schedule. |
| `.frame_update` | `2` | Per-frame variable-timestep update schedule. |
| `.render` | `3` | Per-frame render extraction and submission schedule. |
| `.reload` | `4` | Hot-reload lifecycle notification schedule. |
| `.shutdown` | `5` | Graceful application shutdown schedule. |

### `ShutdownCtx`

```tess
ShutdownCtx = ShutdownCtx
```

Portable payload passed to `"app.shutdown"` schedule hooks.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.frame` | `U64` | Total frames executed prior to shutdown. |
| `.exit_code` | `I32` | Requested application exit status code (`0` = normal exit). |

### `StartupCtx`

```tess
StartupCtx = StartupCtx
```

Portable payload passed to `"app.startup"` schedule hooks.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.sim_world_id` | `WorldId` | Primary simulation world identifier (`WorldId.sim_first` by default). |
| `.mod_count` | `U32` | Number of active mods bootstrapped before startup. |

## Constants

### `module_version`

```tess
module_version : U32
```

Version tag of the `/grout/app` module contract.

### `schedule_fixed_update`

```tess
schedule_fixed_update : ptr 'Constant slice U8
```

Canonical hook point name for the fixed-timestep simulation schedule.

### `schedule_frame_update`

```tess
schedule_frame_update : ptr 'Constant slice U8
```

Canonical hook point name for the variable-timestep frame update schedule.

### `schedule_reload`

```tess
schedule_reload : ptr 'Constant slice U8
```

Canonical hook point name for the live hot-reload notification schedule.

### `schedule_render`

```tess
schedule_render : ptr 'Constant slice U8
```

Canonical hook point name for the render submission schedule.

### `schedule_shutdown`

```tess
schedule_shutdown : ptr 'Constant slice U8
```

Canonical hook point name for the graceful shutdown schedule.

### `schedule_startup`

```tess
schedule_startup : ptr 'Constant slice U8
```

Canonical hook point name for the application startup schedule.

## Functions

### `deltaSeconds`

```tess
deltaSeconds : fun () -> F32 with [GroutTime]
```

Return the current frame delta time in seconds via `GroutTime`.

### `elapsedSeconds`

```tess
elapsedSeconds : fun () -> F64 with [GroutTime]
```

Return total accumulated elapsed time in seconds via `GroutTime`.

### `frameNumber`

```tess
frameNumber : fun () -> U64 with [GroutTime]
```

Return the current monotonic frame counter via `GroutTime`.

### `nowNs`

```tess
nowNs : fun () -> I64 with [GroutTime]
```

Return the current monotonic frame timestamp in nanoseconds via `GroutTime`.

### `runWithFrameTime`

```tess
runWithFrameTime : fun
    $Rt: Region
    time: ptr Rt FrameTime
    $Out: Type
    $Rest: Row
    body: (fun () -> Out with [GroutTime, ...Rest])
-> Out
    with [/mem/Read Rt, ...Rest]
```

Discharge `GroutTime` natively against a `FrameTime` struct via a zero-overhead `where` handler.

### `scheduleName`

```tess
scheduleName : fun kind: ScheduleKind -> ptr 'Constant slice U8
```

Return the canonical Hook Chain point name for a `ScheduleKind`.


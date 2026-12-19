# Tess Grout Architecture & Developer Guide

**`grout`** is Tess's first-party **Layer 2** portable application kit ([`tess-lang/grout`](https://github.com/tess-lang/grout)). Built strictly on top of Tess Core and the freestanding standard library (`base/`), it provides the reusable building blocks for extensible realtime applications and moddable games across **native desktops** (`x86_64` / `aarch64`) and **web browsers** (`wasm32` + WebGPU)—without tying Tess Core to any single graphics engine.

See also the **[Kit Quick Reference](reference.md)** and the generated **[Grout API Reference](api/index.md)**.

---

## 1. Architecture & Layering

In Tess's three-layer ecosystem, `grout` sits between the language/compiler (Layer 1) and opinionated engines or applications (Layer 3, such as Mosaic):

```text
Layer 3: Applications & Engines (e.g. Mosaic Vulkan 1.3 bindless renderer, games, tools)
──────────────────────────────────────────────────────────────────────────────────────────
Layer 2: `grout` (Portable Native + Web App Kit)
  /grout/ecs     Multi-World SoA ECS, shared SlabAllocator, MetaWorld, `"grout.ecs"` / `"grout.ecs.slab"` / `"grout.events"` SDKs
  /grout/asset   AssetServer resource, .tesspack mounting, res:// handles, hot invalidation
  /grout/mod     ModManifest (tess.mod), SemVer solver, Tier-1 DAG + Tier-2 declare/wire/ready
  /grout/app     Realtime App schedules (startup, fixed_update, frame_update, render, reload, shutdown), FrameTime / `"grout.time"`
  /grout/reload  /refl FieldSchema migration, GuestReloader, AssetReloader, NativeReloader (.so/.dll)
  /grout/gfx     Portable `"grout.gfx"` inline-shader/resource contract + TrustedPluginCallbacks
  /grout/window  Vendored GLFW 3.4 (/thread/Affinity 'Main) + `"grout.window"` / `"grout.input"` + browser <canvas>/DOM helpers
  /grout/host    Opt-in native Wasmtime + `/tess/embed` host adapter (WasmHost, NativeHostRunner, EmbedCompiler)
──────────────────────────────────────────────────────────────────────────────────────────
Layer 1: Tess Core (`tess` + freestanding `base/`)
  effect [/attr/abi], tess.abi/tess.shaders/tess.mod, /ext EnvBuilder & Hook Chains,
  inline `shader [attrs].`, pure-Tess `*.asset.tess` / `/asset` / `.tesspack`, `/host/dl*`
```

### Core Design Principles

1. **Dual-Target Extension Parity:** Every Layer 2 capability (`GroutEcs`, `GroutEcsSlab`, `GroutEvents`, `GroutTime`, `GroutMod`, `GroutGfx`, `GroutWindow`, `GroutInput`) is defined as a compiler-lowered boundary effect (`effect [/attr/abi "grout.*"].`). The exact same extension source compiles to:
   - **Trusted native code**, discharged at zero overhead by local `where` handlers (`runWithWorld`, `runWithWorldAndSlab`, `runEventsWithWorld`, `runWithFrameTime`, `runWithGfxRecorder`, `runWithWindowState`, `runWithInputState`, `runPluginHost`, `NativeHostRunner`).
   - **Sandboxed Wasm32 modules**, lowered automatically to typed Wasm imports with an embedded Schema v2 `tess.abi` capability manifest, runnable on both native Wasmtime (`/grout/host/WasmHost`) and browsers (`tess-runtime.mjs`).
2. **Multi-World Separation ("Extensions as Entities"):**
   - The **Host/App Meta-World** (`MetaWorld RM`, canonical host alias `HostMetaWorld = MetaWorld 'C`) represents the running application itself: loaded extensions, simulation worlds, OS windows, registered hooks, and mounted `.tesspack` bundles are ECS entities connected by `DependsOn`, `OwnedBy`, `OverridesHook`, and `ProvidesCap` relations.
   - **Simulation Worlds** (`World RM RSlab`) hold pure gameplay/document data with zero live OS or Wasm handles—multiple concurrent worlds share a single offset-addressed `SlabAllocator RM RSlab` (such as a host-managed `EcsMem` / `("kit", "ecs")` Wasm linear memory), transfer entities and subtrees between worlds, and serialize cleanly to self-describing binary snapshots.
3. **Freestanding Core + Opt-In Native Host:** The seven freestanding modules imported via `/kit` (`ecs`, `asset`, `mod`, `app`, `reload`, `gfx`, `window`) compile cleanly on both `native` and `wasm32` with zero Wasmtime or compiler dependencies. Native desktop hosts opt into `/grout/host` explicitly to bridge Layer 1 Wasmtime (`WasmRuntime` / `EnvBuilder`) and in-process `/tess/embed` compilation onto `App`, `World`, `AssetServer`, `GuestReloader`, and `AssetReloader`.
4. **Deterministic Effect-Driven Testing:** Filesystem watching, clocking, compilation, dynamic loading, and GPU command recording are all abstracted behind algebraic effects (`/fs/FsRead`, `/time/Clock`, `GuestCompiler`, `AssetCompiler`, `DynLibLoader`, `GroutGfx`). Almost the entire `grout` suite runs deterministically on both `native` and `wasm32` using `/fs/MemoryFs`, `/time/StepClock`, and `GfxRecorder`.

---

## 2. Getting Started

Add `grout` as a dependency in your project's `package.tess`:

```tess noplay
{
    .name = "my_app"
    .version = "0.1.0"
    .src = "src"
    .entry = "src/main.tess"
    .deps = {
        .kit = "../kit"
    }
}
```

Then import any Layer 2 subsystem through `/grout/...`:

```tess noplay
ecs = /grout/ecs
asset = /grout/asset
mod = /grout/mod
app = /grout/app
reload = /grout/reload
gfx = /grout/gfx
win = /grout/window
host = /grout/host ;; opt-in native Wasmtime + /tess/embed host adapter
```

Run `grout`'s verification suite from the `grout/` directory:

```sh
# Full verification (native tests, wasm32 tests, .so reload, vendored GLFW 3.4, WebGPU host smoke)
tess build --base-root ../base

# List all available build.tess steps
tess build --list-steps --base-root ../base
```

---

## 3. Multi-World ECS (`/grout/ecs`)

Full API: [`/grout/ecs`](api/ecs.md).

`/grout/ecs` implements an archetypal Structure-of-Arrays (SoA) ECS parameterized over two independent regions:

- **`RM` (Metadata Region):** Host-side registries, archetype tables, relation indices, command queues, and event buses (typically `'C` on native hosts).
- **`RSlab` (Data Slab Region):** Dense component columns and portable singleton resources addressed by 32-bit offsets inside a `SlabAllocator RM RSlab`. For standalone native worlds, `RSlab` may equal `RM` (`World 'C 'C`); for Wasm-shared simulation worlds, `RSlab` is a shared host-managed linear memory region (`EcsMem` = `external "grout"/"ecs" Region`) so both native host systems and sandboxed Wasm guests can read dense component arrays without serialization copies.

### Core Workflow

```tess noplay
ecs = /grout/ecs

Position = struct { .x: F32 = 0.0, .y: F32 = 0.0 }
Velocity = struct { .dx: F32 = 0.0, .dy: F32 = 0.0 }
SimConfig = struct { .gravity: F32 = -9.8 }

stepSimulation = fun () -> () with [/mem/ReadWrite 'C, /mem/Alloc 'C, /ctrl/Err].
    world = local (ecs/World 'C 'C).init ()
    defer (world.deinit () catch ())

    c_pos = world.registerComponent Position "game.Position"
    c_vel = world.registerComponent Velocity "game.Velocity"
    r_cfg = world.registerResource SimConfig "game.SimConfig"
    world.insertResource r_cfg SimConfig{ .gravity = -9.8 }

    ;; Structural mutations are staged in a FIFO CommandQueue and applied atomically on flush()
    e = world.spawn ()
    world.add e c_pos Position{ .x = 1.0, .y = 10.0 }
    world.add e c_vel Velocity{ .dx = 0.5, .dy = 0.0 }
    world.flush ()

    ;; Zero-copy batch iteration over dense RSlab SoA columns
    world.query2 c_pos c_vel. fun ents, positions, velocities.
        i = local USize 0
        while i < ents.len.
            positions[i].x <- positions[i].x + velocities[i].dx
            positions[i].y <- positions[i].y + velocities[i].dy
            i <- i + 1
```

### Key Capabilities

- **Shared Multi-World Slab (`SlabAllocator RM RSlab`):** Create multiple concurrent simulation worlds sharing one allocator via `World.initWithSharedSlab world_id slab_ptr` (or attach an external host buffer via `World.initWithBuffer` + `syncExternalBuffer`). A 64-byte guard prefix reserves offset `0` as the null/invalid sentinel.
- **Bevy-Style Singleton Resources:** `registerResource` / `insertResource` / `getResource` store portable resources in `RSlab` (accessible to Wasm guests and included in snapshots). Host-only singletons containing live pointers or allocators (such as `AssetServer RM`) use `registerHostResource` / `insertHostResource` / `getHostResource` in `RM` and are automatically excluded from portable snapshots.
- **Bidirectional Non-Fragmenting Relations (`RelationStore`):** Register `.exclusive` (e.g., `Parent`, `OwnedBy`) or `.many` (e.g., `DependsOn`) relations with `registerRelation`. Relations never split archetypes and support O(1) outgoing (`targetsOf` / `targetOf`) and incoming (`sourcesOf`) queries.
- **Archetype-Cached Hierarchical Events (`EventBus`):** `onEvent` / `onTagEvent` register prioritized handlers (`priority_first` .. `priority_last`) owned by an `owner_id` (making mod unload a single `removeHandlersByOwner` call). `fire` caches dispatch plans per archetype and supports `.self_only`, `.cascade_down`, `.bubble_up`, and `.both` propagation along any relation.
- **Entity & Subtree Transfer:** `transferEntity` and `transferSubtree` / `transferSubtreeWithMap` move entities and entire parent-child hierarchies cleanly between concurrent `World`s, remapping internal relation edges and matching component schemas by name.
- **Self-Describing Snapshots:** `serializeWorld` writes a binary snapshot embedding every portable component and resource's comptime `/refl`-derived `TypeSchema` (`FieldSchema` names, offsets, sizes, scalar kinds, default bytes, and `layout_hash`). `deserializeWorld` validates and restores exact matches, while `/grout/reload/deserializeWorldMigrating` migrates snapshots across struct layout changes.
- **Host Meta-World (`MetaWorld RM`):** Wraps `World RM RM` with pre-registered meta components (`ExtensionMeta`, `WindowHandle`, `SimWorldHandle`, `PermissionPolicy`, `RegisteredHook`, `LoadedPack`, `AssetRegistry`) and relations (`DependsOn`, `OwnedBy`, `OverridesHook`, `ProvidesCap`), turning extension inspection and cascading unload into standard ECS queries.
- **Dual-Target Boundary SDKs (`GroutEcs`, `GroutEcsSlab`, `GroutEvents`):**
  - `GroutEcs` (`effect [/attr/abi "grout.ecs"]`) exposes portable entity, component, resource, relation, and cursor-backed chunked query operations (`queryBegin` / `queryNext` / `queryEnd` → `ChunkDesc`, backed by `QueryCursorTable`). Ergonomic typed wrappers (`sdkSpawn`, `sdkAdd`, `sdkRead`, `sdkWrite`, `sdkGet`, `sdkQuery1`..`sdkQuery4`, plus `In` variants over any slab region) compile identically for native and `wasm32`.
  - `GroutEcsSlab` (`effect [/attr/abi "grout.ecs.slab"]`) + `EcsMem` (`external "grout"/"ecs" Region`) expose zero-copy direct pointer/slice access into the shared ECS slab (`slabBase`, `ptrFromSlabBase`, `sliceFromSlabBase`), returning `0` inside Wasm32 guests and the native slab base address on native hosts (`runSlabWithWorld`, `runWithWorldAndSlab`).
  - `GroutEvents` (`effect [/attr/abi "grout.events"]`) exposes synchronous hierarchical ECS event registration and firing (`sdkOnEvent`, `sdkOnTagEvent`, `sdkFire`, `dispatchEvent`, `runEventsWithWorld`) across native and `wasm32` mods using fixed-width `WirePropagation` descriptors.

---

## 4. Declarative Asset Server (`/grout/asset`)

Full API: [`/grout/asset`](api/asset.md).

`/grout/asset` layers a runtime `AssetServer RM` resource over Layer 1's freestanding `/asset` zero-copy `.tesspack` format:

- **Priority Shadowing Mounts:** Mount multiple sources with integer priorities (higher priority overrides lower priority, enabling base game packs + mod overrides + live dev hot-reload overrides):
  - `mountEmbeddedPack` / `mountEmbeddedPackBytes` — zero-copy `'Constant` `.tesspack` bundles (e.g. from `/comptime/embedAsset`).
  - `mountPackBytes` — owned `RM`-allocated `.tesspack` buffers read from disk or network.
  - `mountEmbeddedTyped` / `mountEmbeddedRaw` / `mountOwnedRaw` — single embedded or owned assets bound to a virtual path (`"res://..."`).
- **Typed Zero-Copy Lookups:** `getTyped T path`, `getTypedById T id`, and `getTypedByHandle T h` verify `/refl/layoutHash T` and alignment before returning an `AssetRef RM T` (`.read ()`, `.asEmbedded ()`, `.asOwned ()`), while `getBytes` / `getBytesById` return `AssetBytes RM`.
- **Atomic Hot-Reload Invalidation:** `reloadPackBytes` and `reloadOwnedRaw` swap payloads in place, bump affected per-asset `assetGeneration` counters and the global `reloadEpoch`, and emit `AssetEvent` records (`.mounted`, `.unmounted`, `.reloaded`, `.invalidated`) so renderers and gameplay systems refresh derived GPU resources cleanly.

---

## 5. Two-Tier Mod Orchestration (`/grout/mod`)

Full API: [`/grout/mod`](api/mod.md).

`/grout/mod` coordinates native extensions and sandboxed Wasm mods deterministically on top of Layer 1 `EnvBuilder`, Hook Chains, and `MetaWorld`.

### Pure-Tess Mod Manifests (`mod.data.tess` / `tess.mod`)

Each mod declares its metadata as a pure-Tess declarative data file (`ModManifestData`) or inline `package.tess` `.mod` table, compiled into the `.wasm` binary's `tess.mod` custom section:

```tess noplay
m = /grout/mod

m/ModManifestData{
    .id = "demo.combat"
    .version = "1.2.3"
    .entry = "src/combat.tess"
    .deps = [
        m/ModDepData{ .id = "demo.core", .version_req = "^1.0.0", .optional = false }
        m/ModDepData{ .id = "demo.audio", .version_req = ">=0.4.0, <1.0.0", .optional = true }
    ]
    .provides = ["demo.combat.api"]
    .requested_caps = ["grout.ecs", "grout.mod", "app.log"]
    .assets = ["assets/combat.tesspack"]
}
```

`SemVer` and `VersionReq` support standard comparison operators (`=`, `>`, `>=`, `<`, `<=`, `^`, `~`) and comma-separated conjunctions.

### Two-Tier Coordination (`ModOrchestrator RM`)

Every registered native extension (`registerNative`) or Wasm mod (`registerWasm`) becomes an `ExtensionMeta` entity in the Host Meta-World. Calling `startAll` executes two clean tiers:

1. **Tier 1 — Direct Typed DAG Resolution & Cross-Guest Wiring:**
   - Validates missing required dependencies, SemVer incompatibilities, duplicate providers, and dependency cycles (producing structured `OrchestratorReport` / `ModDiag` diagnostics).
   - Computes a deterministic topological load order (`dep_rank`, used directly as the primary tie-breaker in Layer 1 `HookOrder`).
   - Builds an `AbiWirePlan` routing Mod B's `effect [/attr/abi "mod_a.api"]` imports directly to Mod A's exports via `EnvBuilder` cross-guest trampolines (`ModWasmBackend` on Wasm) or direct `where` handlers (native).
2. **Tier 2 — Staged Registration for Mutual Dependencies (`declare` → `wire` → `ready`):**
   - **`.declare`:** Mods register exported components, events, asset schemas, Hook Chain points (`GroutMod.defineHookPoint`), and late-bound Tier-2 services (`GroutMod.publishService`).
   - **`.wire`:** Mods query optional peer mods (`GroutMod.isModLoaded`, `GroutMod.hasService`), attach `before`/`around`/`after` Hook Chain interceptors (`GroutMod.attachHook`), and wire mutual recipes/interactions without cyclic linking.
   - **`.ready`:** Registries seal and mods finalize startup invariants before entering `.running`.
3. **Relational Unload (`unloadMod`):** Queries the Meta-World's `DependsOn` and `OwnedBy` relations to reject (or cascade-unload) dependent mods, detach every registered hook (`HookRegistry.removeOwner`), unmount owned `.tesspack` packs, drop Wasm instances, and despawn owned Meta-World entities atomically.

---

## 6. Application Lifecycle, Schedules & Time (`/grout/app`)

Full API: [`/grout/app`](api/app.md).

`/grout/app` combines `MetaWorld RM`, `/ext/HookRegistry RM`, `AssetServer RM`, `ModOrchestrator RM`, and managed simulation worlds into a concrete realtime `App RM RSlab` (host alias `HostApp = App 'C 'C`):

| Schedule Constant | Context Type | Role |
|---|---|---|
| `schedule_startup` (`"app.startup"`) | `StartupCtx` | Runs once after `ModOrchestrator.startAll` reaches `.ready` |
| `schedule_fixed_update` (`"app.fixed_update"`) | `FixedStepCtx` | Fixed-timestep simulation ticks (`fixed_hz`, clamped by `max_fixed_steps` to prevent spiral-of-death) |
| `schedule_frame_update` (`"app.frame_update"`) | `FrameCtx` | Per-frame variable-dt input, camera, and UI update with interpolation `alpha` |
| `schedule_render` (`"app.render"`) | `RenderCtx` | Frame rendering pass with viewport dimensions and interpolation `alpha` |
| `schedule_reload` (`"app.reload"`) | `ReloadCtx` | Broadcast whenever an extension or asset pack reloads (`owner_id`, `generation`) |
| `schedule_shutdown` (`"app.shutdown"`) | `ShutdownCtx` | Clean teardown before unloading all mods in reverse topological order |

All six schedules are standard Layer 1 `HookPoint`s, so native systems (`addNativeExtension`) and Wasm mods (`addWasmMod` / `addScheduleGuest`) attach ordered `before`, `around`, and `after` interceptors onto any schedule seamlessly.

### Frame Timing (`FrameTime` & `GroutTime`)

`/grout/app` also provides a dual-target monotonic frame clock:

- **`FrameTime`:** Host-owned snapshot (`dt`, `elapsed`, `frame`, `now_ns`) updated once per frame via `FrameTime.advance dt now_ns`.
- **`GroutTime` (`effect [/attr/abi "grout.time"]`):** Exposes `deltaSeconds`, `elapsedSeconds`, `frameNumber`, and `nowNs` to both native systems (discharged via `runWithFrameTime`) and Wasm32 mods (bridged automatically by `/grout/host/WasmHost`).

---

## 7. Unified Hot Reload & `/refl` Migration (`/grout/reload`)

Full API: [`/grout/reload`](api/reload.md).

`/grout/reload` delivers live state-preserving iteration across sandboxed guest mods, declarative `.tesspack` assets, and native host libraries.

### `/refl` `FieldSchema` Migration

When a component or singleton resource struct changes between reloads or saved snapshots, `FieldMigrationPlan.build` compares old and new `/refl`-derived `TypeSchema`s field-by-field and migrates live ECS archetype columns (`migrateComponent` / `migrateComponentSchema`), resources (`migrateResource` / `migrateResourceSchema`), or serialized worlds (`deserializeWorldMigrating`):

- **Identical fields:** Direct byte copy even when fields are **reordered**.
- **Added fields:** Populated automatically from the new type's `/refl/defaults` bytes.
- **Removed fields:** Dropped cleanly without corrupting neighboring columns.
- **Lossless numeric widening (opt-in via `MigrationPolicy`):** Widens matching fields cleanly (e.g., `I16` → `I32`/`I64`, `U8` → `U32`/`U64`, `F32` → `F64`) while rejecting lossy narrowing unless explicitly permitted.

### Guest Hot Reload (`GuestReloader RM`)

Monitors watched source trees via `/fs/FsRead` + `/time/Clock` (with configurable debounce, testable deterministically via `MemoryFs` + `StepClock`):

1. Recompiles changed `.tess` mods via `GuestCompiler` (`/grout/host/EmbedCompiler` in-process via `/tess/embed`, `LibTessCCompiler` via `libtess`, or `CliGuestCompiler` via `tess build`).
2. Validates the candidate `.wasm` binary's `tess.abi` manifest against the mod's `/ext/PolicySpec` (`validateCandidatePolicy`) before touching live state.
3. Calls `export_state` / `on_unload`, runs optional `/refl` schema migration (`ReloadMigrationHook`), swaps the Wasm instance via `GuestSwapBackend`, and re-runs `declare` → `wire` → `on_reload` → `import_state`.
4. Extracts embedded inline shaders from the new `.wasm`'s `tess.shaders` (`TSSH` v1) section and compares `spv_hash` values; any changed shader triggers live `ShaderPipelineSwapper` (`HotPipeline`) replacement without recreating unchanged pipelines.
5. `DualModeExtension` lets first-party modules run as hot-reloadable Wasm guests in dev mode and link statically as trusted native extensions in release builds.

### Live Asset Pack Hot Reload (`AssetReloader RM`)

`AssetReloader RM` watches declarative `.asset.tess` and raw asset files bound to an `AssetServer RM` mount (`watchPack` with `AssetSourcePair` entries):

1. Polls source file mtimes via `/fs/FsRead` + `/time/Clock` with configurable `poll_interval` and `debounce_window` (`AssetReloaderConfig`).
2. Recompiles dirty packs through the `AssetCompiler RM` effect (discharged in-process by `/grout/host/EmbedCompiler.runAssetCompiler` on native hosts or mocked in freestanding tests).
3. Atomically swaps the mounted `.tesspack` via `AssetServer.reloadPackBytes`, emits structured `AssetReloadEvent` records, and leaves the prior pack active if compilation or validation fails.

### Native Host Hot Reload (`NativeReloader RM` & `PersistentShell RM`)

For native-only host modules (such as custom Vulkan render passes or C FFI adapters):

1. A thin **`PersistentShell RM`** owns long-lived OS/hardware state (window, GPU device, swapchain, ECS storage, Meta-World) across reloads.
2. **`NativeReloader RM`** compiles changed host modules with `--emit=sharedlib` into **versioned** library paths (`buildVersionedLibPath`, avoiding OS `dlopen` path caching and Windows DLL file-locking), loads them via `DynLibLoader` (`runHostDynLibLoader` backed by `/host/dlOpen` / `dlSym` / `dlClose` / `dlError`), runs an explicit state-handoff ABI (`tess_module_export_state` → `tess_module_unload` → `tess_module_load` → `tess_module_import_state`), and unloads the prior generation cleanly.

---

## 8. Portable Graphics Contract & Trusted Plugins (`/grout/gfx`)

Full API: [`/grout/gfx`](api/gfx.md).

`/grout/gfx` defines a minimal portable GPU contract compatible with both desktop Vulkan 1.3 (e.g., Mosaic) and browser WebGPU ([`examples/web-host/`](https://github.com/tess-lang/grout/tree/main/examples/web-host)):

- **`GroutGfx = effect [/attr/abi "grout.gfx"]`:** Covers inline shader registration (`registerShader`, `replaceShader` for `HotPipeline` live reload, `destroyShader`), buffers (`createBuffer`, `writeBuffer`, `destroyBuffer`), 2D textures & samplers, render/compute pipelines, bind groups, render/compute passes (`beginRenderPass`..`endRenderPass`, `setPipeline`, `setBindGroup`, `setVertexBuffer`, `setIndexBuffer`, `setPushConstants`, `draw`, `drawIndexed`, `dispatch`).
- **Ergonomic Helpers:**
  - `registerShaderBlob` registers any `/gpu/ShaderBlob` (or implicitly coerced `/gpu/Shader` from an inline `shader.` block).
  - `registerEmbeddedShader` registers a `ShaderSectionEntry` decoded directly from a `.wasm`'s `tess.shaders` custom section.
  - `writeUniform` / `pushConstants` serialize typed Tess structs directly into GPU buffers or push-constant ranges.
  - `withRenderPass` / `withComputePass` guarantee balanced `endRenderPass` / `endComputePass` calls via `defer`.
- **Freestanding Testing & Hot-Swap Bridge:** `GfxRecorder RM` + `runWithGfxRecorder` records every `GroutGfx` call into an inspectable command log on both native and `wasm32`, and `runRecorderShaderSwapper` connects `GuestReloader`'s `ShaderPipelineSwapper` directly to `GfxRecorder` / `GroutGfx.replaceShader`.
- **Trusted Native Plugin Facade (`TrustedPluginCallbacks`):** Bundles `PluginEffects = [GroutEcs, GroutGfx, GroutWindow, GroutInput, /ctrl/Err]` so the same plugin entrypoints (`on_load`, `on_frame`, `on_render`, `on_unload`) run natively via `runPluginHost` / `makeDualModeExtension` or as a sandboxed `.wasm` guest.

---

## 9. Zero-Dep Windowing & Input (`/grout/window`)

Full API: [`/grout/window`](api/window.md).

`/grout/window` provides portable windowing and keyboard/pointer input across desktop and browser hosts:

- **Boundary Effects:** `GroutWindow` (`effect [/attr/abi "grout.window"]`) and `GroutInput` (`effect [/attr/abi "grout.input"]`), dischargeable in tests or embedded hosts via freestanding `WindowState` + `runWithWindowState` or standalone `InputState` + `runWithInputState`.
- **Compile-Time Main-Thread Safety:** Native desktop backends (`GlfwRuntime`, `GlfwWindow`, `runGlfwWindow`) require `with [/thread/Affinity 'Main]`, preventing accidental window/event-loop calls from worker threads at compile time. `GlfwRuntime.requiredVulkanExtensions` queries the platform Vulkan WSI instance extensions directly from GLFW.
- **Zero-External-Dep Vendored GLFW 3.4:** GLFW 3.4 C sources are vendored directly in `grout/deps/glfw/` and compiled on demand into a cached static library (`grout/tess-out/lib/libglfw.a`) by `grout/build.tess` (`tess build glfw`). Because GLFW 3.4 loads X11, Wayland, Win32, Cocoa, and Vulkan dynamically at runtime (`dlopen`/`LoadLibrary`), desktop apps require no preinstalled GLFW system packages.
- **Browser `<canvas>` / DOM Helpers (`web_backend`):** `computeCanvasSurface`, `applyBrowserResize`, `domCodeToKeyCode`, and `domButtonToMouseButton` bridge browser DPR scaling and DOM `KeyboardEvent.code` / `MouseEvent.button` values directly into `WindowState` / `GroutWindow` / `GroutInput`.

---

## 10. Opt-In Native Wasmtime & Embed Host (`/grout/host`)

Full API: [`/grout/host`](api/host.md).

Desktop applications and Layer 3 engines (such as Mosaic) that want native Wasm32 mod execution and sub-second in-process hot reload import `/grout/host` directly. Keeping `/grout/host` out of freestanding `grout/src/lib.tess` guarantees zero Wasmtime or compiler linkage overhead for `wasm32` mods and browser hosts.

- **`WasmHost` & `WasmHostContext`:** Own a Layer 1 `WasmRuntime`, `App 'C 'C`, shared `("kit", "ecs")` linear memory synced directly onto the active simulation `World 'C 'C`, `FrameTime`, `InputState`, `GuestReloader 'C`, and `AssetReloader 'C`. Automatically wire `"grout.ecs"`, `"grout.ecs.slab"`, `"grout.events"`, `"grout.time"`, `"grout.input"`, `"grout.mod"`, and `"tess.hook"` into Layer 1 `EnvBuilder` (`configureGroutEnv`, `runModWasmBackend`, `runGuestSwapBackend`).
- **Capability Policies:** Ready-to-use `/ext/PolicySpec 'C` constructors (`baseModPolicy`, `inputModPolicy`, `fullHostPolicy`) plus `isCapPermitted` and `summarizePolicy`.
- **Layer 3 Extension Hook (`ExtraEnvConfigFn`):** Allows engines to register engine-specific capabilities (for example, `"mosaic.render"`) onto `WasmHost`'s `EnvBuilder` without duplicating any Layer 2 Wasm hosting or ECS slab plumbing.
- **`NativeHostRunner`:** Zero-overhead native `where` runner composing `GroutEcs`, `GroutEcsSlab`, `GroutEvents`, `GroutTime`, and `GroutInput` directly onto host memory so dual-mode extensions run identically natively or as Wasm32 guests.
- **`EmbedCompiler`:** Wraps Layer 1 `/tess/embed/Compiler` with per-mod `package.tess` manifest routing (`registerModManifest`) and discharges both `/grout/reload/GuestCompiler 'C` (`runGuestCompiler` / `run`) and `/grout/reload/AssetCompiler 'C` (`runAssetCompiler`) in-process without spawning external CLI subprocesses.

---

## 11. Dual-Target Example: `examples/web-host/`

[`grout/examples/web-host/`](https://github.com/tess-lang/grout/tree/main/examples/web-host) proves end-to-end portability by compiling a single mod (`demo_mod.tess`) containing:
- A pure-Tess `.asset.tess` configuration embedded via `/comptime/embedAsset "palette.asset.tess"`.
- An inline `.spirv32` vertex + fragment `shader.` sharing a `std140` `FrameUniforms` struct across CPU, Wasm32, SPIR-V, and WGSL.
- Portable `GroutEcs`, `GroutGfx`, `GroutWindow`, and `GroutInput` gameplay/rendering logic.
- A re-entrant `HookNext` (`"tess.hook"`) `around` hook interceptor.

The exact same source runs:
1. **Natively** as a trusted plugin inside `grout/test/gfx_contract_test.tess` via `runPluginHost`.
2. **In the browser (WebGPU)** as a single `demo_mod.wasm` binary loaded by `tess-runtime.mjs` `EnvBuilder`, extracting `tess.abi` and `tess.shaders`, translating SPIR-V 1.6 → WGSL in-browser via `naga.wasm`, and executing live WebGPU rendering and interactive input.

```sh
(cd grout && ../tess/tess-out/bin/tess build web-host --base-root ../base)
(cd grout && ../tess/tess-out/bin/tess build test-web-host --base-root ../base)
node grout/examples/web-host/serve.mjs
```

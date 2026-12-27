# Module `/mosaic/plugin/host`

Mosaic Layer 3 `PluginHost` wrapping Layer 2 `/grout/host/WasmHost` with Mosaic's
2D `"mosaic.render"` Wasm capability callbacks, native `Render` discharge, and policy presets.

| Item | Kind | Summary |
| --- | --- | --- |
| [`PluginHost`](#pluginhost) | Type | Mosaic Layer 3 plugin host combining `/grout/host/WasmHost`, a 2D `RenderQueue 'C`, and automatic `EngineEvents` lifecycle & input dispatch. |
| [`appPluginPolicy`](#apppluginpolicy) | Function | Build a `/ext/PolicySpec 'C` for full app/render plugins (all Layer 2 caps + `"mosaic.render"`). |
| [`default_ecs_initial_pages`](#default_ecs_initial_pages) | Constant |  |
| [`default_ecs_max_pages`](#default_ecs_max_pages) | Constant |  |
| [`gameplayModPolicy`](#gameplaymodpolicy) | Function | Build a `/ext/PolicySpec 'C` for gameplay behavior mods (ECS/events/time, denies input and `"mosaic.render"`). |
| [`gameplayPluginPolicy`](#gameplaypluginpolicy) | Function | Build a `/ext/PolicySpec 'C` for gameplay plugins (ECS/events/time + `"grout.input"`, denies `"mosaic.render"`). |

## Types

### `PluginHost`

```tess
PluginHost = newtype struct { .grout_host: WasmHost = WasmHost { .state: null }, .render: opt ptr 'C RenderQueue = null, .ev_tracker: opt ptr 'C EngineEventTracker = null }
```

Mosaic Layer 3 plugin host combining `/grout/host/WasmHost`, a 2D `RenderQueue 'C`,
and automatic `EngineEvents` lifecycle & input dispatch.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.grout_host` | `WasmHost` |  |
| `.render` | `opt ptr 'C RenderQueue` |  |
| `.ev_tracker` | `opt ptr 'C EngineEventTracker` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun -> PluginHost with [/host/Interop, /ctrl/Err, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Initialize a `PluginHost` with default 16..1024 Wasm pages for the shared `("grout", "ecs")` memory. |
| `initWithPages` | `fun initial_pages: U32, max_pages: U32 -> PluginHost with [/host/Interop, /ctrl/Err, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Initialize a `PluginHost` with explicit initial and max Wasm 64 KiB page counts for `("grout", "ecs")`. |
| `deinit` | `fun $R: Region, self: ptr R PluginHost -> () with [/host/Interop, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `initReloader` | `fun $R: Region, self: ptr R PluginHost, cfg: GuestReloaderConfig -> ptr 'C (GuestReloader 'C) with [/ctrl/Err, /mem/Read R, Alloc 'C, /mem/Read 'C, /mem/Write 'C, Clock]` |  |
| `initAssetReloader` | `fun $R: Region, self: ptr R PluginHost, cfg: AssetReloaderConfig -> ptr 'C (AssetReloader 'C) with [/ctrl/Err, /mem/Read R, Alloc 'C, /mem/Read 'C, /mem/Write 'C, Clock]` |  |
| `world` | `fun $R: Region, self: ptr R PluginHost -> ptr 'C (World 'C 'C) with [/ctrl/Err, /mem/Read R]` |  |
| `app` | `fun $R: Region, self: ptr R PluginHost -> ptr 'C (App 'C 'C) with [/ctrl/Err, /mem/Read R]` |  |
| `metaWorld` | `fun $R: Region, self: ptr R PluginHost -> ptr 'C (MetaWorld 'C) with [/ctrl/Err, /mem/Read R, /mem/Read 'C]` |  |
| `hooks` | `fun $R: Region, self: ptr R PluginHost -> ptr 'C (HookRegistry 'C) with [/ctrl/Err, /mem/Read R, /mem/Read 'C]` |  |
| `assets` | `fun $R: Region, self: ptr R PluginHost -> ptr 'C (AssetServer 'C) with [/ctrl/Err, /mem/Read R, /mem/Read 'C]` |  |
| `orchestrator` | `fun $R: Region, self: ptr R PluginHost -> ptr 'C (ModOrchestrator 'C) with [/ctrl/Err, /mem/Read R, /mem/Read 'C]` |  |
| `reloader` | `fun $R: Region, self: ptr R PluginHost -> ptr 'C (GuestReloader 'C) with [/ctrl/Err, /mem/Read R, /mem/Read 'C]` |  |
| `assetReloader` | `fun $R: Region, self: ptr R PluginHost -> ptr 'C (AssetReloader 'C) with [/ctrl/Err, /mem/Read R, /mem/Read 'C]` |  |
| `runtime` | `fun $R: Region, self: ptr R PluginHost -> ptr 'C WasmRuntime with [/ctrl/Err, /mem/Read R]` |  |
| `hookBridge` | `fun $R: Region, self: ptr R PluginHost -> ptr 'C HookHostBridge with [/ctrl/Err, /mem/Read R, /mem/Read 'C]` |  |
| `hostContext` | `fun $R: Region, self: ptr R PluginHost -> ptr 'C WasmHostContext with [/ctrl/Err, /mem/Read R, /mem/Read 'C]` |  |
| `time` | `fun $R: Region, self: ptr R PluginHost -> ptr 'C FrameTime with [/ctrl/Err, /mem/Read R]` |  |
| `input` | `fun $R: Region, self: ptr R PluginHost -> ptr 'C InputState with [/ctrl/Err, /mem/Read R]` |  |
| `attachAudio` | `fun $R: Region, self: ptr R PluginHost, engine: opt ptr 'C (AudioEngine 'C) -> () with [/ctrl/Err, /mem/Read R, /mem/Read 'C, /mem/Write 'C]` | Attach (or detach with `null`) a host-owned `/grout/audio/AudioEngine 'C` to bridge `"grout.audio"` for Wasm plugins. |
| `attachImages` | `fun $R: Region, self: ptr R PluginHost, images: opt ptr 'C (ImageStore 'C) -> () with [/ctrl/Err, /mem/Read R, /mem/Read 'C, /mem/Write 'C]` | Attach (or detach with `null`) a host-owned `/grout/image/ImageStore 'C` to bridge `"grout.image"` for Wasm plugins. |
| `attachGltfs` | `fun $R: Region, self: ptr R PluginHost, gltfs: opt ptr 'C (GltfStore 'C) -> () with [/ctrl/Err, /mem/Read R, /mem/Read 'C, /mem/Write 'C]` | Attach (or detach with `null`) a host-owned `/grout/gltf/GltfStore 'C` to bridge `"grout.gltf"` for Wasm plugins. |
| `attachNet` | `fun $R: Region, self: ptr R PluginHost, net_engine: opt ptr 'C (NetEngine 'C) -> () with [/ctrl/Err, /mem/Read R, /mem/Read 'C, /mem/Write 'C]` | Attach (or detach with `null`) a host-owned `/grout/net/NetEngine 'C` to bridge `"grout.net"` for Wasm plugins. |
| `renderQueue` | `fun $R: Region, self: ptr R PluginHost -> ptr 'C RenderQueue with [/ctrl/Err, /mem/Read R]` |  |
| `engineEvents` | `fun $R: Region, self: ptr R PluginHost -> EngineEvents with [/ctrl/Err, /mem/Read R, /mem/Read 'C]` | Return the pre-registered built-in Mosaic `EngineEvents` handle bundle. |
| `sendEvent` | `fun $R: Region, self: ptr R PluginHost, $E: Type, ev: Event E, value: E -> () with [/ctrl/Err, /mem/Read R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Enqueue a typed event onto the active simulation world's double-buffered queue. |
| `fireGlobalEvent` | `fun $R: Region, self: ptr R PluginHost, $E: Type, ev: Event E, $Rp: Region, payload: ptr Rp E -> EventResult with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read R, /mem/Write Rp, /mem/Read Rp, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Synchronously fire a typed global event on the active simulation world. |
| `readEvents` | `fun $R: Region, self: ptr R PluginHost, $E: Type, ev: Event E, $Rc: Region, cursor: ptr Rc EventCursor, $Rest: Row, body: (fun E -> () with [...Rest]) -> U32 with [/ctrl/Err, /mem/Read R, /mem/Write Rc, /mem/Read Rc, /mem/Read 'C, ...Rest]` | Read all unread queued events for `ev` starting from `cursor`, advancing `cursor` automatically. |
| `nativeRunner` | `fun $R: Region, self: ptr R PluginHost -> ptr 'C NativeHostRunner with [/ctrl/Err, /mem/Read R, /mem/Read 'C]` |  |
| `runNativeRender` | `fun $R: Region, self: ptr R PluginHost, $O: Type, $Rest: Row, body: (fun -> O with [Render, ...Rest]) -> O with [/ctrl/Err, /mem/Read R, Alloc 'C, /mem/Read 'C, /mem/Write 'C, ...Rest]` | Discharge Mosaic's `Render` effect natively against this host's `RenderQueue 'C`. |
| `runAllNative` | `fun $R: Region, self: ptr R PluginHost, $O: Type, $Rest: Row, body: (fun -> O with [GroutEcs, GroutEcsSlab, GroutEvents, GroutInput, GroutTime, Render, ...Rest]) -> O with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read R, Alloc 'C, /mem/Read 'C, /mem/Write 'C, ...Rest]` | Discharge all Layer 2 SDK effects plus Mosaic's `Render` effect natively. |
| `ensureEcsHeadroom` | `fun $R: Region, self: ptr R PluginHost, min_free_bytes: U32 -> () with [/host/Interop, /ctrl/Err, /mem/Read R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `flush` | `fun $R: Region, self: ptr R PluginHost -> () with [/host/Interop, /ctrl/Err, /mem/Read R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `setRenderContext` | `fun $R: Region, self: ptr R PluginHost, atlas_img: U32, white_img: U32, default_samp: U32, viewport_w: U32, viewport_h: U32 -> () with [/ctrl/Err, /mem/Read R, /mem/Read 'C, /mem/Write 'C]` |  |
| `beginFrame` | `fun $R: Region, self: ptr R PluginHost, dt: F32, now_ns: I128 -> () with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `endFrame` | `fun $R: Region, self: ptr R PluginHost, drawn_quads: U32, alloc_used_bytes: U64 -> () with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Emit `FrameEndEvent` with render and allocator telemetry after frame submission. |
| `registerWasmMod` | `fun $R: Region, self: ptr R PluginHost, $Rw: Region, wasm_bytes: str Rw, policy: PolicySpec 'C -> ModHandle with [/ctrl/Err, /mem/Read R, /mem/Read Rw, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `registerWasmModWithManifest` | `fun $R: Region, self: ptr R PluginHost, manifest: ModManifest 'C, $Rw: Region, wasm_bytes: str Rw, policy: PolicySpec 'C -> ModHandle with [/ctrl/Err, /mem/Read R, /mem/Read Rw, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `registerNativeMod` | `fun $R: Region, self: ptr R PluginHost, desc: struct { .manifest: ModManifest 'C, .kind: enum [Attr backing U8] { .builtin = 0, .native = 1, .wasm = 2 } = .native, .policy: struct { .owner_id: U32 = 0, .default_policy: enum [Attr backing U8] { .allow = 0, .deny = 1, .mock = 2, .attenuate = 3 } = .deny, .allow_fs_read: Bool = false, .allow_fs_write: Bool = false, .allow_net: Bool = false, .allow_ecs_write: Bool = true, .allow_gpu: Bool = false, .policy_hash: U64 = 0 } = struct { .owner_id: U32 = 0, .default_policy: enum [Attr backing U8] { .allow = 0, .deny = 1, .mock = 2, .attenuate = 3 } = .deny, .allow_fs_read: Bool = false, .allow_fs_write: Bool = false, .allow_net: Bool = false, .allow_ecs_write: Bool = true, .allow_gpu: Bool = false, .policy_hash: U64 = 0 } { .default_policy: .allow, .allow_ecs_write: true, .owner_id: 0, .allow_fs_read: false, .allow_fs_write: false, .allow_net: false, .allow_gpu: false, .policy_hash: 0 }, .user_ctx: opt ptr 'C Opaque = null, .on_declare: opt ptr 'Constant (fun ptr 'C (ModPhaseCtx 'C), opt ptr 'C Opaque -> () with [/ctrl/Err, /mem/Read 'C, /mem/Write 'C, Alloc 'C, ModWasmBackend 'C]) = null, .on_wire: opt ptr 'Constant (fun ptr 'C (ModPhaseCtx 'C), opt ptr 'C Opaque -> () with [/ctrl/Err, /mem/Read 'C, /mem/Write 'C, Alloc 'C, ModWasmBackend 'C]) = null, .on_ready: opt ptr 'Constant (fun ptr 'C (ModPhaseCtx 'C), opt ptr 'C Opaque -> () with [/ctrl/Err, /mem/Read 'C, /mem/Write 'C, Alloc 'C, ModWasmBackend 'C]) = null, .on_unload: opt ptr 'Constant (fun ptr 'C (ModPhaseCtx 'C), opt ptr 'C Opaque -> () with [/ctrl/Err, /mem/Read 'C, /mem/Write 'C, Alloc 'C, ModWasmBackend 'C]) = null } -> ModHandle with [/ctrl/Err, /mem/Read R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `bootstrap` | `fun $R: Region, self: ptr R PluginHost -> OrchestratorReport 'C with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `unloadMod` | `fun $R: Region, self: ptr R PluginHost, $Rm: Region, mod_id: str Rm, cascade: Bool -> USize with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read R, /mem/Read Rm, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `findGuest` | `fun $R: Region, self: ptr R PluginHost, $Rm: Region, mod_id: str Rm -> opt ptr 'C (WasmGuest 'C) with [/ctrl/Err, /mem/Read R, /mem/Read Rm, /mem/Read 'C]` |  |
| `callModVoid` | `fun $R: Region, self: ptr R PluginHost, $Rm: Region, mod_id: str Rm, $Re: Region, export_name: str Re -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read Rm, /mem/Read Re, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `callModTick` | `fun $R: Region, self: ptr R PluginHost, $Rm: Region, mod_id: str Rm, dt: F32 -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read Rm, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `callModI32` | `fun $R: Region, self: ptr R PluginHost, $Rm: Region, mod_id: str Rm, $Re: Region, export_name: str Re -> I32 with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read Rm, /mem/Read Re, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `tickAllWasmMods` | `fun $R: Region, self: ptr R PluginHost, dt: F32 -> () with [/host/Interop, /ctrl/Err, /mem/Read R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `stepAppFrame` | `fun $R: Region, self: ptr R PluginHost, dt: F32 -> U32 with [/host/Interop, /ctrl/Err, /mem/Read R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` |  |
| `pollHotReloads` | `fun $R: Region, self: ptr R PluginHost, $Re: Region, events_out: ptr Re (ArrayList 'C (GuestReloadEvent 'C)) -> U32 with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read R, /mem/Read Re, /mem/Write Re, Alloc 'C, /mem/Read 'C, /mem/Write 'C, Clock, FsRead 'C, GuestCompiler 'C, ShaderPipelineSwapper 'C, ReloadMigrationHook 'C]` |  |
| `reloadModNow` | `fun $R: Region, self: ptr R PluginHost, $Rm: Region, mod_id: str Rm -> GuestReloadEvent 'C with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read R, /mem/Read Rm, Alloc 'C, /mem/Read 'C, /mem/Write 'C, FsRead 'C, GuestCompiler 'C, ShaderPipelineSwapper 'C, ReloadMigrationHook 'C]` |  |
| `pollAssetReloads` | `fun $R: Region, self: ptr R PluginHost, $Re: Region, events_out: ptr Re (ArrayList 'C (AssetReloadEvent 'C)) -> U32 with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read R, /mem/Read Re, /mem/Write Re, Alloc 'C, /mem/Read 'C, /mem/Write 'C, Clock, FsRead 'C, AssetCompiler 'C]` |  |

## Constants

### `default_ecs_initial_pages`

```tess
default_ecs_initial_pages : U32
```

### `default_ecs_max_pages`

```tess
default_ecs_max_pages : U32
```

## Functions

### `appPluginPolicy`

```tess
appPluginPolicy : fun -> PolicySpec 'C
    with [/ctrl/Err, Alloc 'C, /mem/Read 'C, /mem/Write 'C]
```

Build a `/ext/PolicySpec 'C` for full app/render plugins (all Layer 2 caps + `"mosaic.render"`).

### `gameplayModPolicy`

```tess
gameplayModPolicy : fun -> PolicySpec 'C
    with [/ctrl/Err, Alloc 'C, /mem/Read 'C, /mem/Write 'C]
```

Build a `/ext/PolicySpec 'C` for gameplay behavior mods (ECS/events/time, denies input and `"mosaic.render"`).

### `gameplayPluginPolicy`

```tess
gameplayPluginPolicy : fun -> PolicySpec 'C
    with [/ctrl/Err, Alloc 'C, /mem/Read 'C, /mem/Write 'C]
```

Build a `/ext/PolicySpec 'C` for gameplay plugins (ECS/events/time + `"grout.input"`, denies `"mosaic.render"`).


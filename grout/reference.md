# Tess Grout Quick Reference

Concise module-by-module quick reference for **`grout`**, imported via `/grout/*` when `grout` is declared in `package.tess`.

For narrative architecture walkthroughs see the **[Grout Architecture & Developer Guide](guide.md)**. For complete item-by-item signatures and field/method tables see the generated **[Grout API Reference](api/index.md)**.

---

## Boundary Effects Summary

Every cross-boundary Layer 2 capability is declared as an `effect [/attr/abi "..."]` so guest `.wasm` modules emit typed imports + Schema v2 `tess.abi` capability requirements while native hosts discharge them via zero-cost `where` handlers.

| Effect | ABI Namespace | Module | Native Handler |
|---|---|---|---|
| `GroutEcs` | `"grout.ecs"` | [`/grout/ecs`](api/ecs.md) | `runWithWorld`, `runWithWorldAndSlab`, `NativeHostRunner` |
| `GroutEcsSlab` | `"grout.ecs.slab"` | [`/grout/ecs`](api/ecs.md) | `runSlabWithWorld`, `runWithWorldAndSlab`, `NativeHostRunner` |
| `GroutEvents` | `"grout.events"` | [`/grout/ecs`](api/ecs.md) | `runEventsWithWorld`, `NativeHostRunner` |
| `GroutTime` | `"grout.time"` | [`/grout/app`](api/app.md) | `runWithFrameTime`, `NativeHostRunner` |
| `GroutMod` | `"grout.mod"` | [`/grout/mod`](api/mod.md) | `ModOrchestrator` phase runner |
| `GroutGfx` | `"grout.gfx"` | [`/grout/gfx`](api/gfx.md) | `runWithGfxRecorder` / engine Vulkan or WebGPU backend |
| `GroutWindow` | `"grout.window"` | [`/grout/window`](api/window.md) | `runWithWindowState`, `runWindowOnMainThread`, `runGlfwWindow` |
| `GroutInput` | `"grout.input"` | [`/grout/window`](api/window.md) | `runWithInputState`, `runWithWindowState`, `runGlfwWindow`, `NativeHostRunner` |
| `GroutAudio` | `"grout.audio"` | [`/grout/audio`](api/audio.md) | `runWithAudioEngine`, `WasmHost` (`attachAudio`) |
| `GroutImage` | `"grout.image"` | [`/grout/image`](api/image.md) | `runWithImageStore`, `WasmHost` (`attachImages`) |
| `GroutGltf` | `"grout.gltf"` | [`/grout/gltf`](api/gltf.md) | `runWithGltfStore`, `WasmHost` (`attachGltfs`) |

*(Layer 1's re-entrant `HookNext` uses `"tess.hook"` from `/ext`, and shared ECS linear memory uses `EcsMem = external "grout"/"ecs" Region`.)*

---

## `/grout/ecs` — Multi-World Archetypal SoA ECS

Generated API: [`/grout/ecs`](api/ecs.md) · Source: [`src/ecs.tess`](https://github.com/tess-lang/grout/blob/main/src/ecs.tess).

### Core Identity & Descriptor Types

| Type | Description |
|---|---|
| `EntityId` | Generation-checked 64-bit entity handle (`index` + `generation`, `0` = invalid) |
| `WorldId` | 32-bit simulation world identifier (`0` reserved, `1` = Meta-World, `>= 2` = Simulation Worlds) |
| `ComponentId`, `ResourceId`, `EventId`, `RelationId`, `ArchetypeId` | Typed 32-bit registry handles |
| `Component T`, `Resource T`, `Event E` | Phantom-typed handles carrying compile-time payload type `T` / `E` |
| `Relation`, `RelationKind` | Named entity-to-entity relation handle (`.exclusive` or `.many`) |
| `Priority` | Handler ordering (`priority_first`, `priority_early`, `priority_normal`, `priority_late`, `priority_last`) |
| `Propagation`, `PropagationKind` | Hierarchical event routing (`.self_only`, `.cascade_down`, `.bubble_up`, `.both`) |
| `EventResult` | Handler return value (`.continue`, `.stop`, `.veto`) |
| `TypeSchema RM`, `FieldSchema`, `ScalarKind` | Comptime `/refl`-derived runtime layout & default-bytes metadata |
| `SlabAllocator RM RSlab` | Offset-addressed linear slab allocator (64-byte `guard_prefix_bytes`, shared across multiple concurrent worlds) |

### `World RM RSlab`

| Group | Key Methods / Functions |
|---|---|
| **Lifecycle** | `init`, `initWithId`, `initWithCapacity`, `initWithBuffer`, `initWithSharedSlab`, `deinit`, `worldId`, `slabPtr`, `slabBase`, `syncExternalBuffer` |
| **Registration** | `registerComponent`, `registerComponentWithDefault`, `registerHostComponent`, `registerComponentRaw`, `registerResource`, `registerResourceWithDefault`, `registerHostResource`, `registerResourceRaw`, `registerEvent`, `registerHostEvent`, `registerEventRaw`, `registerRelation`, `componentSchema`, `resourceSchema` |
| **Entities & Commands** | `spawn`, `despawn`, `add`, `addTag`, `remove`, `addRaw`, `removeRaw`, `link`, `unlink`, `unlinkAll`, `flush`, `isAlive`, `entityCount` |
| **Direct Access** | `get`, `has`, `getCompOffset`, `hasCompId`, `readCompRaw`, `writeCompRaw` |
| **Resources** | `insertResource`, `insertResourceRaw`, `insertHostResource`, `getResource`, `getHostResource`, `readResourceRaw`, `getResourceOffset`, `hasResource`, `hasResourceId`, `removeResource`, `removeResourceId`, `resourceCount` |
| **Relations** | `targetsOf`, `targetOf`, `sourcesOf`, `hasEdge` |
| **Events** | `onEvent`, `onTagEvent`, `onEventRaw`, `onEventRawOwned`, `removeHandlersByOwner`, `fire`, `fireRaw` |
| **Queries** | `QueryFilter` (`.none`, `.with`, `.without`), `queryFiltered`, `query1`..`query4`, `query1Filtered`..`query4Filtered` |
| **Transfer & Snapshots** | `transferEntity`, `transferSubtree`, `transferSubtreeWithMap`, `serializeWorld`, `deserializeWorld`, `inspectSnapshotHeader` |

### Host Meta-World (`MetaWorld RM` / `HostMetaWorld`)

- **Components:** `ExtensionMeta` (`ExtensionKind`, `ExtensionState`), `WindowHandle`, `SimWorldHandle`, `PermissionPolicy`, `RegisteredHook`, `LoadedPack`, `AssetRegistry`.
- **Relations:** `DependsOn`, `OwnedBy`, `OverridesHook`, `ProvidesCap` (accessible via `MetaHandles`).
- **Methods:** `init`, `deinit`, `worldPtr`, `flush`, `spawnExtension`, `spawnSimWorld`, `spawnWindow`, `spawnHook`, `spawnLoadedPack`, `addDependency`, `addHookOverride`, `addCapabilityProvider`, `ownedBy`, `dependentsOf`, `dependenciesOf`, `hookOverridesOf`, `capabilitiesProvidedBy`.

### Dual-Target SDKs (`GroutEcs`, `GroutEcsSlab`, `GroutEvents`)

- **`GroutEcs` (`"grout.ecs"`):** Operations `activeWorld`, `registerComponent`, `registerResource`, `registerEvent`, `registerRelation`, `spawn`, `despawn`, `addRaw`, `removeRaw`, `readRaw`, `writeRaw`, `hasComp`, `getCompOffset`, `insertResourceRaw`, `readResourceRaw`, `removeResourceRaw`, `hasResource`, `getResourceOffset`, `link`, `unlink`, `unlinkAll`, `targetOf`, `hasEdge`, `flush`, `isAlive`, `entityCount`, `queryBegin` (`QuerySpec`), `queryNext` (`ChunkDesc`), `queryEnd` (cursor table: `QueryCursor`, `QueryCursorTable`).
- **`GroutEcsSlab` (`"grout.ecs.slab"`) & `EcsMem`:** `EcsMem = external "grout"/"ecs" Region`, `slabBase`, `slabBaseIn`, `ptrFromSlabBase`, `sliceFromSlabBase`. Typed SDK helpers: `sdkRegister*`, `sdkSpawn`, `sdkDespawn`, `sdkAdd`, `sdkAddTag`, `sdkRemove`, `sdkRead`, `sdkWrite`, `sdkGet`, `sdkGetIn`, `sdkHas`, `sdkInsertResource`, `sdkReadResource`, `sdkRemoveResource`, `sdkLink`, `sdkUnlink`, `sdkUnlinkAll`, `sdkFlush`, `sdkIsAlive`, `sdkEntityCount`, `sdkTargetOf`, `sdkHasEdge`, `sdkQuery1`..`sdkQuery4` (+ `Filtered` / `FilteredIn`). Native runners: `runWithWorld`, `runSlabWithWorld`, `runWithWorldAndSlab`.
- **`GroutEvents` (`"grout.events"`):** `WirePropagation`, `packPropagation`/`unpackPropagation`, `SdkHandlerFn`, `SdkTagHandlerFn`, `SdkErasedHandlerFn`, `sdkOnEvent`, `sdkOnTagEvent`, `sdkFire`, `dispatchEvent`, `dispatchEventRaw`, `resetSdkHandlers`, `runEventsWithWorld`.

---

## `/grout/asset` — Declarative Asset Server

Generated API: [`/grout/asset`](api/asset.md) · Source: [`src/asset.tess`](https://github.com/tess-lang/grout/blob/main/src/asset.tess).

| Type | Description |
|---|---|
| `AssetServer RM` | Singleton host resource managing prioritized `.tesspack` and raw/typed mounts (`DefaultAssetServer = AssetServer 'C`) |
| `MountId`, `MountKind`, `MountInfo` | Handle and metadata for mounted packs and single-asset overrides |
| `AssetRef RM T` | Zero-copy typed lookup handle (`.read ()`, `.isEmbedded ()`, `.asEmbedded ()`, `.asOwned ()`) |
| `AssetBytes RM` | Zero-copy raw byte lookup handle (`.len ()`, `.isEmpty ()`, `.eql`, `.contains`, `.copyTo`) |
| `AssetEvent`, `AssetEventKind` | Change log records (`.mounted`, `.unmounted`, `.reloaded`, `.invalidated`) |

### `AssetServer RM` Methods

- **Lifecycle:** `init`, `deinit`, `activeMountCount`, `totalEntryCount`, `mountInfo`
- **Mounting:** `mountEmbeddedPack`, `mountEmbeddedPackBytes`, `mountPackBytes`, `mountEmbeddedTyped`, `mountEmbeddedRaw`, `mountOwnedRaw`, `unmount`
- **Lookups:** `contains`, `containsId`, `getBytes`, `getBytesById`, `getTyped`, `getTypedById`, `getTypedByHandle`
- **Hot Reload & Events:** `reloadPackBytes`, `reloadOwnedRaw`, `invalidateId`, `invalidatePath`, `invalidateMount`, `assetGeneration`, `pathGeneration`, `reloadEpoch`, `eventsSlice`, `clearEvents`

---

## `/grout/mod` — Two-Tier Mod Orchestrator

Generated API: [`/grout/mod`](api/mod.md) · Source: [`src/mod.tess`](https://github.com/tess-lang/grout/blob/main/src/mod.tess).

### Manifest & SemVer Types

| Type / Function | Description |
|---|---|
| `ModManifestData`, `ModDepData` | Pure-Tess declarative schema for `mod.data.tess` / `package.tess` `.mod` |
| `ModManifest RM`, `ModDep RM` | Parsed runtime manifest (`parseJson`, `parseFromWasm`, `toJson`) |
| `readModSection` | Extracts raw `tess.mod` JSON custom section from `.wasm` bytes |
| `SemVer` | Semantic version (`major`, `minor`, `patch`; `parse`, `cmp`, `eql`) |
| `VersionReq`, `VersionClause`, `VersionReqOp` | SemVer requirement parser & matcher (`=`, `>`, `>=`, `<`, `<=`, `^`, `~`, comma-separated clauses) |

### `ModOrchestrator RM` & `GroutMod`

| Type / Effect | Description |
|---|---|
| `ModHandle`, `ModPhase` | Loaded mod handle and lifecycle phase (`.declared`, `.wired`, `.ready`, `.running`) |
| `NativeExtensionDesc RM`, `WasmModDesc RM` | Registration descriptors (`manifest`, phase callbacks / `.wasm` bytes, capability `PolicySpec`) |
| `OrchestratorReport RM`, `ModDiag`, `ModDiagKind` | Structured Tier-1/Tier-2 startup diagnostics (missing dep, version mismatch, cycle, duplicate provider, capability denied) |
| `AbiWirePlan RM`, `CrossGuestRoute RM` | Resolved Tier-1 cross-guest `effect [/attr/abi]` import-to-export routing plan |
| `ModWasmBackend` | Host effect bridging Wasmtime or browser instantiation (`runNativeOnly` for native-only hosts) |
| `GroutMod` (`effect [/attr/abi "grout.mod"]`) | `currentPhase`, `isModLoaded`, `defineHookPoint`, `attachHook`, `publishService`, `hasService`, `callServiceI32` |
| `ModOrchestrator RM` | `init`, `deinit`, `registerNative`, `registerWasm`, `startAll`, `unloadMod`, `summary`, `wirePlan`, `hostRefs` |

---

## `/grout/app` — Realtime Application Lifecycle & Time

Generated API: [`/grout/app`](api/app.md) · Source: [`src/app.tess`](https://github.com/tess-lang/grout/blob/main/src/app.tess).

| Type / Constant | Description |
|---|---|
| `App RM RSlab` / `HostApp` | Unified host container owning `MetaWorld`, `HookRegistry`, `AssetServer`, `ModOrchestrator`, and managed `SimWorld`s (`HostApp = App 'C 'C`) |
| `ScheduleKind`, `AppSchedules` | Typed handles to the 6 standard schedules (`schedule_startup`, `schedule_fixed_update`, `schedule_frame_update`, `schedule_render`, `schedule_reload`, `schedule_shutdown`) |
| `StartupCtx`, `FixedStepCtx`, `FrameCtx`, `RenderCtx`, `ReloadCtx`, `ShutdownCtx` | Schedule hook payloads |
| `FrameTime`, `GroutTime` (`"grout.time"`) | Monotonic per-frame clock snapshot (`.advance dt now_ns`) and dual-target boundary effect (`deltaSeconds`, `elapsedSeconds`, `frameNumber`, `nowNs`, `runWithFrameTime`) |

### `App RM RSlab` Methods

- **Setup:** `init fixed_hz`, `deinit`, `setViewport`, `setMaxFixedSteps`, `createSimWorld`, `simWorldPtr`
- **Subsystem Access:** `hostRefs`, `metaPtr`, `hooksPtr`, `assetsPtr`, `orchestratorPtr`, `schedules`, `tickCount`, `frameCount`
- **Extensions:** `addNativeExtension`, `addWasmMod`, `addScheduleGuest`, `unloadMod` / `unloadModWithBackend`
- **Execution:** `startup` / `startupWithBackend`, `stepFrame` / `stepFrameWithDispatch`, `runFixedUpdateWithDispatch`, `runFrameUpdateWithDispatch`, `runRenderWithDispatch`, `triggerReload` / `triggerReloadWithDispatch`, `shutdown` / `shutdownWithBackend`

---

## `/grout/reload` — Unified Hot Reload & `/refl` Migration

Generated API: [`/grout/reload`](api/reload.md) · Source: [`src/reload.tess`](https://github.com/tess-lang/grout/blob/main/src/reload.tess).

### `/refl` Schema Migration

| Type / Function | Description |
|---|---|
| `MigrationPolicy` | Controls lossless widening, strictness, and unknown-field handling |
| `FieldMigrationPlan RM`, `FieldMigrationStep`, `FieldMigrationOp` | Compiled per-field copy/widen/default plan between two `TypeSchema`s |
| `MigrationReport RM`, `MigrationStatus` | Summary of migrated entities, added/removed/reordered/widened fields |
| `migrateComponent` / `migrateComponentSchema` | Migrates all live archetype columns for a component in place |
| `migrateResource` / `migrateResourceSchema` | Migrates a live singleton resource in place |
| `deserializeWorldMigrating` | Deserializes a snapshot while automatically migrating changed component and resource schemas |

### Guest Hot Reload (`GuestReloader RM`)

- **Effects & Backends:** `GuestCompiler` (`LibTessCCompiler`, `CliGuestCompiler`, or `/grout/host/EmbedCompiler`), `GuestSwapBackend`, `ReloadMigrationHook` (`runNoopMigrationHook`), `ShaderPipelineSwapper` (`runNoopShaderSwapper`).
- **Types:** `CompiledWasm RM`, `GuestReloaderConfig`, `GuestReloadOutcome`, `GuestReloadEvent RM`, `GuestWatchStats`, `DualModeExtension RM`.
- **Functions & Methods:** `validateCandidatePolicy`, `GuestReloader.init`, `deinit`, `watchMod`, `seedShadersFromWasm`, `unwatchMod`, `registerDualMode`, `reloadModNow`, `poll`, `watchStats`, `lastError`.

### Live Asset Pack Hot Reload (`AssetReloader RM`)

- **Effects & Types:** `AssetCompiler RM`, `AssetWatchInput RM`, `AssetSourcePair Rv Rs`, `CompiledAssetPack RM`, `AssetReloadOutcome`, `AssetReloadEvent RM`, `AssetReloaderConfig`, `AssetWatchStats`.
- **Methods:** `AssetReloader.init`, `deinit`, `watchPack`, `unwatchPack`, `reloadPackNow`, `poll`, `watchStats`, `lastError`.

### Native Shared-Library Hot Reload (`NativeReloader RM`)

- **Persistent Shell:** `PersistentShell RM` (`init`, `deinit`, `callbackShellPtr`) holding long-lived OS/GPU/ECS state across reloads.
- **Effects & Backends:** `DynLibLoader` (`runHostDynLibLoader` via `/host/dlOpen` / `dlSym` / `dlClose` / `dlError`), `SharedLibCompiler` (`CliSharedLibCompiler` invoking `tess build --emit=sharedlib`).
- **Helpers & Types:** `native_module_abi_version`, `sharedLibExtension`, `buildVersionedLibPath`, `NativeSymbolNames`, `NativeReloaderConfig`, `NativeModuleDesc RM`, `NativeReloadOutcome`, `NativeReloadEvent RM`, `NativeModuleStats`, `NativeReloader RM`.

---

## `/grout/gfx` — Portable Graphics Contract & Trusted Plugins

Generated API: [`/grout/gfx`](api/gfx.md) · Source: [`src/gfx.tess`](https://github.com/tess-lang/grout/blob/main/src/gfx.tess).

| Category | Exports |
|---|---|
| **Handles** | `ShaderHandle`, `BufferHandle`, `TextureHandle`, `SamplerHandle`, `PipelineHandle`, `BindGroupHandle` |
| **Descriptors & Enums** | `TextureFormat`, `buf_usage_*`, `tex_usage_*`, `FilterMode`, `AddressMode`, `PrimitiveTopology`, `BlendMode`, `CullMode`, `LoadOp`, `StoreOp`, `BindResourceKind`, `BufferDesc`, `TextureDesc`, `SamplerDesc`, `RenderPipelineDesc`, `ComputePipelineDesc`, `BindEntry`, `RenderPassDesc` |
| **Boundary Effect** | `GroutGfx` (`effect [/attr/abi "grout.gfx"]`): `registerShader`, `replaceShader`, `destroyShader`, `createBuffer`, `writeBuffer`, `destroyBuffer`, `createTexture`, `writeTexture`, `destroyTexture`, `createSampler`, `destroySampler`, `createRenderPipeline`, `createComputePipeline`, `destroyPipeline`, `createBindGroup`, `destroyBindGroup`, `beginRenderPass`, `endRenderPass`, `beginComputePass`, `endComputePass`, `setPipeline`, `setBindGroup`, `setVertexBuffer`, `setIndexBuffer`, `setPushConstants`, `draw`, `drawIndexed`, `dispatch` |
| **Helpers** | `registerShaderBlob`, `registerEmbeddedShader`, `writeUniform`, `pushConstants`, `withRenderPass`, `withComputePass` |
| **Recorder & Hot-Swap** | `GfxRecorder RM`, `RecordedShader`, `RecordedBuffer`, `RecordedPipeline`, `RecordedCommand`, `RecordedCommandKind`, `runWithGfxRecorder`, `runRecorderShaderSwapper` |
| **Trusted Plugins** | `PluginEffects`, `PluginRuntimeMode`, `PluginLifecycleFn`, `PluginFrameFn`, `PluginRenderFn`, `TrustedPluginCallbacks`, `TrustedHostContext RM RSlab`, `makeHostContext`, `runPluginHost`, `invokeTrustedLoad`, `invokeTrustedFrame`, `invokeTrustedRender`, `invokeTrustedUnload`, `makeDualModeExtension` |

---

## `/grout/window` — Vendored GLFW 3.4 & Browser Canvas Windowing

Generated API: [`/grout/window`](api/window.md) · Source: [`src/window.tess`](https://github.com/tess-lang/grout/blob/main/src/window.tess).

| Category | Exports |
|---|---|
| **Types & Constants** | `WindowId`, `KeyCode` (`key_a`..`key_z`, `key_0`..`key_9`, `key_space`, `key_escape`, `key_enter`, `key_tab`, `key_up`/`down`/`left`/`right`, `key_shift`/`ctrl`/`alt`), `MouseButton` (`mouse_left`/`right`/`middle`), `WindowPlatform`, `WindowFlags`, `WindowStrings`, `WindowConfig`, `InputState`, `WindowState` |
| **Boundary Effects** | `GroutWindow` (`"grout.window"`: `width`, `height`, `framebufferWidth`, `framebufferHeight`, `contentScale`, `shouldClose`, `requestClose`, `setTitle`, `pollEvents`), `GroutInput` (`"grout.input"`: `isKeyDown`, `isKeyPressed`, `mouseX`, `mouseY`, `isMouseDown`, `scrollY`) |
| **Helpers & Handlers** | `windowSize`, `framebufferSize`, `mousePos`, `isKeyDown`, `isKeyPressed`, `isMouseDown`, `scrollY`, `runWithInputState`, `runWithWindowState`, `runWindowOnMainThread` (`with [/thread/Affinity 'Main]`) |
| **Native GLFW 3.4 Backend** | `GlfwVersion`, `GlfwRuntime` (including `requiredVulkanExtensions`), `GlfwWindow`, `runGlfwWindow` (all `with [/thread/Affinity 'Main]`, backed by vendored `grout/deps/glfw/`) |
| **Browser Backend Helpers** | `WebCanvasConfig`, `BrowserSurfaceInfo`, `computeCanvasSurface`, `applyBrowserResize`, `domCodeToKeyCode`, `domButtonToMouseButton` |

---

## `/grout/gltf` — Freestanding glTF 2.0 & GLB v2 Subsystem

Generated API: [`/grout/gltf`](api/gltf.md) · Source: [`src/gltf.tess`](https://github.com/tess-lang/grout/blob/main/src/gltf.tess).

| Category | Exports |
|---|---|
| **Document & Handles** | `GltfId`, `GltfDocument R`, `GltfNode`, `GltfMesh`, `GltfPrimitive`, `GltfMaterial`, `GltfPbrMetallicRoughness`, `GltfTexture`, `GltfImage`, `GltfSampler`, `GltfSkin`, `GltfAnimation`, `GltfCamera`, `GltfScene`, `GltfAabb` |
| **Parsing & Writing** | `isGlb`, `parseGlb`, `parseGltf`, `parseGltfWithResolver`, `parseAuto`, `GltfBuilder R`, `encodeGlb`, `encodeGltfJson`, `base64Encode`, `base64Decode`, `parseDataUri` |
| **Accessors & Geometry** | `readScalarF32Array`, `readVec2Array`, `readVec3Array`, `readVec4Array`, `readMat4Array`, `readIndicesU32`, `readJointsU16`, `extractPrimitiveGeometry`, `generateNormals`, `generateTangents`, `applyMorphTargets`, `applySkinning`, `packVertex`, `evaluateSceneBounds`, `GltfMeshData R`, `GltfVertex`, `GltfPackedVertex`, `GltfMaterialPacked` |
| **Scene, Skinning & Animation** | `composeTrsMat4`, `decomposeMat4`, `mat4Inverse`, `quatSlerp`, `evaluateSceneTransforms`, `cameraProjectionMat4`, `evaluateSkinMatrices`, `animationDuration`, `sampleAnimation`, `GltfPose R`, `GltfSkinPalette R` |
| **Grout Bridges & Store** | `inferImageColorSpace`, `decodeGltfImage` (`/grout/image`), `registerGltfComponents`, `spawnSceneIntoWorld`, `syncGltfWorldTransforms` (`/grout/ecs`), `GltfStore R` (`loadFromAssetServer`), `GroutGltf` (`"grout.gltf"`), `runWithGltfStore`, `gltf_pbr_shader`, `GltfDrawHeader`, `GltfBatchVertex`, `GltfDrawBatchUniform`, `uploadHostGltfImageToGfx` |

---

## `/grout/host` — Opt-In Native Wasmtime & Embed Host

Generated API: [`/grout/host`](api/host.md) · Source: [`src/host.tess`](https://github.com/tess-lang/grout/blob/main/src/host.tess).

*(Excluded from freestanding `grout/src/lib.tess`; import `/grout/host` explicitly in native desktop hosts.)*

| Category | Exports |
|---|---|
| **Host Container** | `WasmHost`, `WasmHostState`, `WasmHostContext`, `GuestSlot`, `ModPolicyEntry`, `WasmHandlerBox`, `default_ecs_initial_pages`, `default_ecs_max_pages` |
| **Env & Policies** | `ExtraEnvConfigFn`, `configureGroutEnv`, `readCallerMem0`, `isCapPermitted`, `baseModPolicy`, `inputModPolicy`, `fullHostPolicy`, `summarizePolicy` |
| **Effect Runners** | `runModWasmBackend`, `runGuestSwapBackend`, `NativeHostRunner` |
| **In-Process Compiler** | `EmbedCompiler` (`init`, `deinit`, `registerModManifest`, `setModManifestJson`, `clearModManifest`, `compileAssetPack`, `runGuestCompiler`, `runAssetCompiler`, `run`) |

---

## `grout/build.tess` CLI Steps

Run from `grout/` via `tess build <step> --base-root ../base`:

| Step | Purpose |
|---|---|
| `default` / `test` | Run the complete `grout` verification suite (native, wasm32, `.so` reload, GLFW 3.4, and WebGPU host smoke) |
| `test-native` | Run freestanding `grout/test/*_test.tess` suite on native target |
| `test-wasm` | Run freestanding `grout/test/*_test.tess` suite on `wasm32` target (Wasmtime) |
| `test-native-so` | Run native `--emit=sharedlib` `.so` hot-reload integration test |
| `glfw` | Build vendored GLFW 3.4 static library (`grout/tess-out/lib/libglfw.a`) |
| `test-glfw` | Compile and run native vendored GLFW 3.4 smoke test |
| `web-host` | Compile `examples/web-host/demo_mod.tess` to `.wasm` and stage WebGPU host assets |
| `test-web-host` | Run WebGPU host smoke suite (`tess.abi`, `tess.shaders` → `naga.wasm` WGSL, `EnvBuilder`, Hook Chains) |
| `check` | Typecheck and lower `grout/src/lib.tess` for both `native` and `wasm32` |
| `fmt-check` | Verify canonical Tess formatting across `grout/src`, `grout/test`, `grout/examples`, `build.tess`, and `package.tess` |

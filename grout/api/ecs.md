# Module `/grout/ecs`

Public `/grout/ecs` facade exporting the Multi-World ECS, Meta-World, schemas, and `"grout.ecs"` / `"grout.ecs.slab"` / `"grout.events"` SDKs.

| Item | Kind | Summary |
| --- | --- | --- |
| [`Archetype`](#archetype) | Type | One SoA archetype table storing all entities sharing an identical sorted component set. |
| [`ArchetypeId`](#archetypeid) | Type | Dense runtime identifier for a stored archetype table. |
| [`ArchetypeStore`](#archetypestore) | Type | Collection of all archetypes belonging to one `World RM RSlab`. |
| [`AssetRegistry`](#assetregistry) | Type | Component summarizing the host `AssetServer` state inside the Meta-World. |
| [`ChunkDesc`](#chunkdesc) | Type | Batch chunk descriptor returned by `GroutEcs.queryNext` for zero-copy SoA iteration over `'Ecs`. |
| [`Column`](#column) | Type | Descriptor for one SoA component column inside an `Archetype`. |
| [`Command`](#command) | Type | One deferred structural command staged in `CommandQueue`. |
| [`CommandQueue`](#commandqueue) | Type | Strictly FIFO deferred structural command queue in region `RM`. |
| [`CommandTag`](#commandtag) | Type | Tag discriminating deferred structural commands in `CommandQueue`. |
| [`Component`](#component) | Type | Phantom-typed handle to a registered component of payload type `T`. |
| [`ComponentId`](#componentid) | Type | Dense runtime identifier for a registered component type. |
| [`ComponentInfo`](#componentinfo) | Type | Metadata describing a registered component type. |
| [`DispatchEntry`](#dispatchentry) | Type | One sorted entry in an archetype's cached event dispatch plan. |
| [`DispatchPlan`](#dispatchplan) | Type | Cached per-(archetype, event) sorted handler dispatch list. |
| [`EcsMem`](#ecsmem) | Constant | Shared persistent ECS linear-memory region: - On `--target=wasm32`, imports host linear memory `("grout", "ecs")`. - On `--target=native`, aliases the host's ECS slab backing buffer via `GroutEcsSlab.slabBaseAddr`. |
| [`EntityAllocator`](#entityallocator) | Type | Generation-checked allocator for `EntityId` slots in region `RM`. |
| [`EntityId`](#entityid) | Type | Generation-checked 64-bit entity identifier (`low 32 = slot index`, `high 32 = generation`). Generation starts at `1` so `EntityId 0` (`null_entity`) is never a live entity. |
| [`EntitySlot`](#entityslot) | Type | Metadata slot indexed by `EntityId.index ()`. |
| [`EntityState`](#entitystate) | Type | Lifecycle state of an entity slot in `EntityAllocator`. |
| [`ErasedHandlerFn`](#erasedhandlerfn) | Type | Shorthand erased handler pointer specialized for `EventContext RM RSlab`. |
| [`Event`](#event) | Type | Phantom-typed handle to a registered event of payload type `E`. |
| [`EventBus`](#eventbus) | Type | Archetype-cached synchronous hierarchical event bus, global handlers, and queued channels. |
| [`EventContext`](#eventcontext) | Type | Context passed to synchronous event handlers for zero-copy reads, resource/relation queries, deferred commands, queued event emission, and re-entrant nested event firing without ambient allocation. |
| [`EventCursor`](#eventcursor) | Type | Monotonic per-reader cursor tracking the next unread queued event sequence number. |
| [`EventId`](#eventid) | Type | Dense runtime identifier for a registered event type. |
| [`EventInfo`](#eventinfo) | Type | Metadata describing a registered event payload type. |
| [`EventQueueStore`](#eventqueuestore) | Type | Double-buffered per-`EventId` queued event store with per-reader sequence cursors. |
| [`EventResult`](#eventresult) | Type | Control-flow outcome returned by synchronous hierarchical event handlers. |
| [`ExtensionKind`](#extensionkind) | Type | Execution model of a loaded extension entity in the Meta-World. |
| [`ExtensionMeta`](#extensionmeta) | Type | Component describing a loaded native or Wasm extension in the Host Meta-World. |
| [`ExtensionState`](#extensionstate) | Type | Lifecycle state of an extension entity across two-tier mod orchestration. |
| [`FieldSchema`](#fieldschema) | Type | Metadata describing one field of a reflected `struct` or `newtype` struct. |
| [`FreeBlock`](#freeblock) | Type | One free byte range inside the linear slab. |
| [`GlobalHandlerFn`](#globalhandlerfn) | Type | Shorthand global event handler pointer specialized for `EventContext RM RSlab`. |
| [`GroutEcs`](#groutecs) | Effect | Compiler-lowered boundary effect (`"grout.ecs"`) exposing portable multi-world ECS operations. |
| [`GroutEcsSlab`](#groutecsslab) | Effect | Boundary effect exposing the base address of the shared `EcsMem` slab. Returns `0` inside Wasm32 guests (offset 0 of imported `"grout"/"ecs"` memory) and the native host slab base pointer inside native builds. |
| [`GroutEvents`](#groutevents) | Effect | Compiler-lowered boundary effect (`"grout.events"`) for synchronous hierarchical, global, and double-buffered queued ECS events. |
| [`HostMetaWorld`](#hostmetaworld) | Type | Canonical Host/App Meta-World living in `'C` (`World 'C 'C`). |
| [`LoadedPack`](#loadedpack) | Type | Component representing a mounted `.tesspack` bundle or blob in the Host Meta-World. |
| [`MetaHandles`](#metahandles) | Type | Pre-registered component and relation handles for a `MetaWorld`. |
| [`MetaWorld`](#metaworld) | Type | Host/App Meta-World parameterized by region `RM` (backed by `World RM RM`). |
| [`MigrateResult`](#migrateresult) | Type | Outcome of migrating an entity row from one archetype to another. |
| [`PermissionPolicy`](#permissionpolicy) | Type | Component recording capability permission policy attached to an extension entity. |
| [`Priority`](#priority) | Type | Handler execution priority (lower runs earlier; ties break by registration order). |
| [`Propagation`](#propagation) | Type | Propagation policy attached to every `World.fire` / `EventContext.fire` call. |
| [`PropagationKind`](#propagationkind) | Type | Direction of graph traversal when firing a hierarchical event. |
| [`QueryCursor`](#querycursor) | Type | Active archetype iteration cursor backing `GroutEcs.queryBegin`/`queryNext`/`queryEnd`. |
| [`QueryCursorTable`](#querycursortable) | Type | Reusable query cursor table shared by native `runWithWorld` and Wasm host bridges. |
| [`QueryFilter`](#queryfilter) | Type | Optional `.with` / `.without` archetype signature filter for batch queries. |
| [`QuerySpec`](#queryspec) | Type | Batch query specification passed to `GroutEcs.queryBegin`. |
| [`RegisteredHook`](#registeredhook) | Type | Component representing a hook entry registered in a Layer 1 `HookRegistry`. |
| [`Relation`](#relation) | Type | Typed handle to a registered entity-to-entity relationship. |
| [`RelationId`](#relationid) | Type | Dense runtime identifier for a registered relation type. |
| [`RelationInfo`](#relationinfo) | Type | Metadata describing a registered entity-to-entity relationship. |
| [`RelationKey`](#relationkey) | Type | Composite map key `(entity, relation)` indexing forward and reverse adjacency lists. |
| [`RelationKind`](#relationkind) | Type | Cardinality constraint for a registered entity-to-entity relationship. |
| [`RelationStore`](#relationstore) | Type | Bidirectional adjacency index for entity-to-entity relationships in region `RM`. |
| [`Resource`](#resource) | Type | Phantom-typed handle to a registered singleton resource of type `T`. |
| [`ResourceId`](#resourceid) | Type | Dense runtime identifier for a registered singleton resource type. |
| [`ResourceInfo`](#resourceinfo) | Type | Metadata describing a registered singleton resource type. |
| [`ResourceSlot`](#resourceslot) | Type | One stored singleton slot inside `ResourceStore`. |
| [`ResourceStore`](#resourcestore) | Type | Singleton resource storage owned by a `World RM RSlab`. |
| [`ScalarKind`](#scalarkind) | Type | Structural category of a reflected field type (enables lossless numeric widening during migration). |
| [`SdkErasedHandlerFn`](#sdkerasedhandlerfn) | Type | Type-erased handler thunk stored in the per-module dispatch table. |
| [`SdkEventReader`](#sdkeventreader) | Type | Ergonomic per-reader cursor wrapper for consuming a typed queued event channel. |
| [`SdkGlobalHandlerFn`](#sdkglobalhandlerfn) | Type | Typed callback signature for dual-target world-level (global) event handlers. |
| [`SdkHandlerFn`](#sdkhandlerfn) | Type | Typed callback signature for dual-target non-tag component event handlers. |
| [`SdkStatefulGlobalHandlerFn`](#sdkstatefulglobalhandlerfn) | Type | Typed callback signature for dual-target stateful world-level (global) event handlers. |
| [`SdkStatefulHandlerFn`](#sdkstatefulhandlerfn) | Type | Typed callback signature for dual-target stateful non-tag component event handlers. |
| [`SdkTagHandlerFn`](#sdktaghandlerfn) | Type | Typed callback signature for dual-target zero-sized tag component event handlers. |
| [`ShortName`](#shortname) | Type | Fixed-capacity inline UTF-8 label (up to 64 bytes) with target-invariant portable layout. |
| [`SimWorldHandle`](#simworldhandle) | Type | Component representing an active Simulation World tracked by the Host Meta-World. |
| [`SlabAllocMeta`](#slaballocmeta) | Type | Ownership metadata recorded for each live slab allocation. |
| [`SlabAllocator`](#slaballocator) | Type | Offset-addressed coalescing slab allocator parameterized by metadata region `RM` and data region `RSlab`. |
| [`SnapshotHeader`](#snapshotheader) | Type | Decoded header summary of a `"KITWORLD"` binary snapshot. |
| [`TagHandlerFn`](#taghandlerfn) | Type | Shorthand tag handler pointer specialized for `EventContext RM RSlab`. |
| [`TypeRegistry`](#typeregistry) | Type | Runtime registry mapping stable names to component, resource, event, and relation IDs and schemas. |
| [`TypeSchema`](#typeschema) | Type | Runtime schema descriptor derived at compile time via `/refl/*` for a registered ECS type. |
| [`TypedHandlerFn`](#typedhandlerfn) | Type | Shorthand typed component handler pointer specialized for `EventContext RM RSlab`. |
| [`WindowHandle`](#windowhandle) | Type | Component representing an active OS or web canvas window in the Host Meta-World. |
| [`WirePropagation`](#wirepropagation) | Type | Fixed-width 48-byte portable propagation wire descriptor passed across `grout.events`. |
| [`World`](#world) | Type | Multi-world archetypal SoA ECS container parameterized over metadata region `RM` and slab region `RSlab`. |
| [`WorldId`](#worldid) | Type | Unique 32-bit identifier distinguishing concurrent worlds sharing a slab allocator. |
| [`default_initial_bytes`](#default_initial_bytes) | Constant | Default initial backing slab capacity in bytes (64 KiB). |
| [`deserializeWorld`](#deserializeworld) | Function | Deserialize a `"KITWORLD"` binary snapshot into `world`, populating `remap_out` with `old -> new` IDs. |
| [`dispatchEvent`](#dispatchevent) | Function | Standard single-line export trampoline (`public grout_dispatch_event = /grout/ecs/dispatchEvent`) invoked by Wasm hosts when firing a guest-registered component or global ECS event handler. |
| [`dispatchEventRaw`](#dispatcheventraw) | Function | Direct pointer dispatch helper used by zero-copy native `where` runners. |
| [`each1Filtered`](#each1filtered) | Function | Iterate all non-empty archetypes containing `c0` and matching `filter`. |
| [`each2Filtered`](#each2filtered) | Function | Iterate all non-empty archetypes containing `(c0, c1)` and matching `filter`. |
| [`each3Filtered`](#each3filtered) | Function | Iterate all non-empty archetypes containing `(c0, c1, c2)` and matching `filter`. |
| [`each4Filtered`](#each4filtered) | Function | Iterate all non-empty archetypes containing `(c0, c1, c2, c3)` and matching `filter`. |
| [`eachFiltered`](#eachfiltered) | Function | Iterate all non-empty archetypes matching `filter`, yielding dense `entities` slices. |
| [`eventResultFromU32`](#eventresultfromu32) | Function | Decode a wire `U32` back into an `EventResult`. |
| [`eventResultToU32`](#eventresulttou32) | Function | Encode an `EventResult` into its stable wire `U32` representation. |
| [`guard_prefix_bytes`](#guard_prefix_bytes) | Constant | Reserved prefix bytes (`0..15`) so offset `0` is always the sentinel for unallocated/ZST blocks. |
| [`hashSignature`](#hashsignature) | Function | Compute a canonical FNV-1a signature hash over a sorted slice of `ComponentId`s. |
| [`inspectSnapshotHeader`](#inspectsnapshotheader) | Function | Validate and parse the 24-byte `"KITWORLD"` snapshot header without modifying any world. |
| [`packPropagation`](#packpropagation) | Function | Pack a `Propagation` descriptor into its fixed-width `WirePropagation` representation. |
| [`priority_early`](#priority_early) | Constant | Early standard event handler priority (`-100`). |
| [`priority_first`](#priority_first) | Constant | Earliest standard event handler priority (`-1000`). |
| [`priority_last`](#priority_last) | Constant | Latest standard event handler priority (`1000`). |
| [`priority_late`](#priority_late) | Constant | Late standard event handler priority (`100`). |
| [`priority_normal`](#priority_normal) | Constant | Default event handler priority (`0`). |
| [`propKindFromU32`](#propkindfromu32) | Function | Decode a wire `U32` back into a `PropagationKind`. |
| [`propKindToU32`](#propkindtou32) | Function | Encode a `PropagationKind` into its stable wire `U32` representation. |
| [`ptrFromSlabBase`](#ptrfromslabbase) | Function | Convert a 32-bit slab offset relative to `base` into a typed zero-copy pointer. |
| [`resetSdkHandlers`](#resetsdkhandlers) | Function | Clear all local event dispatch slots (used on Wasm reload or fresh native test setup). |
| [`runEventsWithWorld`](#runeventswithworld) | Function | Discharge `GroutEvents` natively against `world` with handler ownership tagged by `owner_id`. |
| [`runSlabWithWorld`](#runslabwithworld) | Function | Discharge `GroutEcsSlab` natively against `world`'s backing `SlabAllocator`. |
| [`runWithWorld`](#runwithworld) | Function | Discharge `GroutEcs` natively against `world` via a zero-overhead `where` handler. |
| [`runWithWorldAndSlab`](#runwithworldandslab) | Function | Discharge both `GroutEcs` and `GroutEcsSlab` natively against `world`. |
| [`sdkAdd`](#sdkadd) | Function | Stage adding or upserting typed component `comp` on entity `e` through `GroutEcs`. |
| [`sdkAddTag`](#sdkaddtag) | Function | Stage attaching a zero-sized tag component `comp` on entity `e` through `GroutEcs`. |
| [`sdkClearQueue`](#sdkclearqueue) | Function | Clear all queued events for `ev`. |
| [`sdkDespawn`](#sdkdespawn) | Function | Stage despawning entity `e` through `GroutEcs`. |
| [`sdkEntityCount`](#sdkentitycount) | Function | Return the number of alive entities in the active world through `GroutEcs`. |
| [`sdkFire`](#sdkfire) | Function | Synchronously fire a typed event `ev` on `target` with in-place payload mutation. |
| [`sdkFireGlobal`](#sdkfireglobal) | Function | Synchronously fire a typed world-level (global) event `ev` with in-place payload mutation. |
| [`sdkFireSelf`](#sdkfireself) | Function | Synchronously fire a typed event `ev` on `target` only (`Propagation.selfOnly ()`). |
| [`sdkFlush`](#sdkflush) | Function | Flush all staged commands atomically through `GroutEcs`. |
| [`sdkGet`](#sdkget) | Function | Zero-copy direct pointer lookup into the shared `EcsMem` slab (`null` if absent or ZST tag). |
| [`sdkGetIn`](#sdkgetin) | Function | Zero-copy direct pointer lookup into the ECS slab in region `RSlab` (`null` if absent or ZST tag). |
| [`sdkHas`](#sdkhas) | Function | Return `true` when alive entity `e` has component `comp`. |
| [`sdkHasEdge`](#sdkhasedge) | Function | Return `true` when edge `src --rel--> dst` exists through `GroutEcs`. |
| [`sdkInsertResource`](#sdkinsertresource) | Function | Insert or overwrite a typed portable singleton resource `res` through `GroutEcs`. |
| [`sdkIsAlive`](#sdkisalive) | Function | Return `true` when entity `e` is alive through `GroutEcs`. |
| [`sdkLink`](#sdklink) | Function | Stage linking `src --rel--> dst` through `GroutEcs`. |
| [`sdkOnEvent`](#sdkonevent) | Function | Register a typed non-tag component event handler through `GroutEvents`. |
| [`sdkOnEventWith`](#sdkoneventwith) | Function | Register a stateful typed component event handler passing `state_ptr` on every invocation. |
| [`sdkOnGlobal`](#sdkonglobal) | Function | Register a typed world-level (global) event handler through `GroutEvents`. |
| [`sdkOnGlobalWith`](#sdkonglobalwith) | Function | Register a stateful world-level (global) event handler passing `state_ptr` on every invocation. |
| [`sdkOnTagEvent`](#sdkontagevent) | Function | Register a typed zero-sized tag component event handler through `GroutEvents`. |
| [`sdkQuery1`](#sdkquery1) | Function | Unfiltered batch 1-component SoA query yielding zero-copy `EcsMem` slices. |
| [`sdkQuery1Filtered`](#sdkquery1filtered) | Function | Batch 1-component SoA query yielding zero-copy `EcsMem` slices. |
| [`sdkQuery1FilteredIn`](#sdkquery1filteredin) | Function | Batch 1-component SoA query yielding zero-copy slices in `RSlab`. |
| [`sdkQuery2`](#sdkquery2) | Function | Unfiltered batch 2-component SoA query yielding zero-copy `EcsMem` slices. |
| [`sdkQuery2Filtered`](#sdkquery2filtered) | Function | Batch 2-component SoA query yielding zero-copy `EcsMem` slices. |
| [`sdkQuery2FilteredIn`](#sdkquery2filteredin) | Function | Batch 2-component SoA query yielding zero-copy slices in `RSlab`. |
| [`sdkQuery3`](#sdkquery3) | Function | Unfiltered batch 3-component SoA query yielding zero-copy `EcsMem` slices. |
| [`sdkQuery3Filtered`](#sdkquery3filtered) | Function | Batch 3-component SoA query yielding zero-copy `EcsMem` slices. |
| [`sdkQuery3FilteredIn`](#sdkquery3filteredin) | Function | Batch 3-component SoA query yielding zero-copy slices in `RSlab`. |
| [`sdkQuery4`](#sdkquery4) | Function | Unfiltered batch 4-component SoA query yielding zero-copy `EcsMem` slices. |
| [`sdkQuery4Filtered`](#sdkquery4filtered) | Function | Batch 4-component SoA query yielding zero-copy `EcsMem` slices. |
| [`sdkQuery4FilteredIn`](#sdkquery4filteredin) | Function | Batch 4-component SoA query yielding zero-copy slices in `RSlab`. |
| [`sdkQueuedCount`](#sdkqueuedcount) | Function | Return the number of unread queued events for `ev` starting from `cursor`. |
| [`sdkRead`](#sdkread) | Function | Read a typed copy of component `comp` from entity `e` through `GroutEcs` (`null` if absent). |
| [`sdkReadEvents`](#sdkreadevents) | Function | Iterate all unread queued events for `ev` starting from `cursor`, advancing `cursor` automatically. |
| [`sdkReadResource`](#sdkreadresource) | Function | Read a typed copy of portable singleton resource `res` through `GroutEcs` (`null` if absent). |
| [`sdkRegisterComponent`](#sdkregistercomponent) | Function | Register a portable component `T` through `GroutEcs`. |
| [`sdkRegisterEvent`](#sdkregisterevent) | Function | Register a portable event `E` through `GroutEcs`. |
| [`sdkRegisterRelation`](#sdkregisterrelation) | Function | Register a relationship through `GroutEcs`. |
| [`sdkRegisterResource`](#sdkregisterresource) | Function | Register a portable singleton resource `T` through `GroutEcs`. |
| [`sdkRemove`](#sdkremove) | Function | Stage removing component `comp` from entity `e` through `GroutEcs`. |
| [`sdkRemoveResource`](#sdkremoveresource) | Function | Remove a typed portable singleton resource `res` through `GroutEcs`. |
| [`sdkSend`](#sdksend) | Function | Enqueue a typed event `value` onto the double-buffered channel for `ev`. |
| [`sdkSpawn`](#sdkspawn) | Function | Reserve and stage spawning a fresh `EntityId` through `GroutEcs`. |
| [`sdkTargetOf`](#sdktargetof) | Function | Return the exclusive or first target of `(src, rel)` through `GroutEcs`. |
| [`sdkUnlink`](#sdkunlink) | Function | Stage unlinking `src --rel--> dst` through `GroutEcs`. |
| [`sdkUnlinkAll`](#sdkunlinkall) | Function | Stage removing all outgoing edges `(src, rel, *)` through `GroutEcs`. |
| [`sdkWrite`](#sdkwrite) | Function | Write a typed component value in place on alive entity `e` through `GroutEcs`. |
| [`serializeWorld`](#serializeworld) | Function | Serialize `world` into a self-describing `"KITWORLD"` binary snapshot appended to `out`. |
| [`slabBase`](#slabbase) | Function | Return a raw buffer pointer to byte 0 of the shared `EcsMem` slab. |
| [`slabBaseIn`](#slabbasein) | Function | Return a raw buffer pointer to byte 0 of the active ECS slab in region `RSlab`. |
| [`sliceFromSlabBase`](#slicefromslabbase) | Function | Convert a 32-bit slab offset and element count relative to `base` into a zero-copy typed slice. |
| [`snapshot_magic`](#snapshot_magic) | Constant | Eight-byte snapshot file header magic (`"KITWORLD"`). |
| [`snapshot_version`](#snapshot_version) | Constant | Current snapshot binary format version. |
| [`transferEntity`](#transferentity) | Function | Move a single alive entity (and all its portable components) from `src` to `dst`, despawning it from `src`. |
| [`transferSubtree`](#transfersubtree) | Function | Move `root` and its entire transitive incoming-`rel` subtree (e.g. `ChildOf`) from `src` to `dst`, returning the new root `EntityId` in `dst`. |
| [`transferSubtreeWithMap`](#transfersubtreewithmap) | Function | Move `root` and its entire transitive incoming-`rel` subtree (e.g. `ChildOf`) from `src` to `dst`, preserving all portable components and all internal relationship edges, and populating `remap_out`. |
| [`unpackPropagation`](#unpackpropagation) | Function | Unpack a `WirePropagation` back into a `Propagation` descriptor. |

## Effects

### `GroutEcs`

```tess
GroutEcs = effect
```

Compiler-lowered boundary effect (`"grout.ecs"`) exposing portable multi-world ECS operations.

**Operations**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `activeWorld` | `fun () -> WorldId` | Return the `WorldId` of the active simulation world bound to this execution context. |
| `registerComponent` | `fun $R: Region, ptr R slice U8, U64, U32, U32 -> ComponentId with [/mem/Read R]` | Register a portable component type by stable name and layout metadata. |
| `registerResource` | `fun $R: Region, ptr R slice U8, U64, U32, U32 -> ResourceId with [/mem/Read R]` | Register a portable singleton resource type by stable name and layout metadata. |
| `registerEvent` | `fun $R: Region, ptr R slice U8, U64, U32, U32 -> EventId with [/mem/Read R]` | Register a portable event payload type by stable name and layout metadata. |
| `registerRelation` | `fun $R: Region, ptr R slice U8, RelationKind -> Relation with [/mem/Read R]` | Register a named entity-to-entity relationship. |
| `spawn` | `fun () -> EntityId` | Reserve a fresh `EntityId` and stage its spawn. |
| `despawn` | `fun EntityId -> ()` | Stage despawning entity `e`. |
| `addRaw` | `fun EntityId, ComponentId, $R: Region, ptr R slice U8 -> () with [/mem/Read R]` | Stage adding or upserting raw component bytes for `cid` on entity `e`. |
| `removeRaw` | `fun EntityId, ComponentId -> ()` | Stage removing component `cid` from entity `e`. |
| `readRaw` | `fun EntityId, ComponentId, $R: Region, ptr R slice U8 -> U32 with [/mem/Write R]` | Copy component `cid` bytes from alive entity `e` into `out_buf`, returning byte count copied (`0` if absent/tag). |
| `writeRaw` | `fun EntityId, ComponentId, $R: Region, ptr R slice U8 -> Bool with [/mem/Read R]` | Overwrite component `cid` on alive entity `e` in place, returning `true` on success. |
| `hasComp` | `fun EntityId, ComponentId -> Bool` | Return `true` when `e` is alive and has component `cid`. |
| `getCompOffset` | `fun EntityId, ComponentId -> U32` | Return the 32-bit slab byte offset of `cid` on entity `e` (`0` if absent or tag). |
| `insertResourceRaw` | `fun ResourceId, $R: Region, ptr R slice U8 -> () with [/mem/Read R]` | Insert or overwrite raw bytes for portable singleton resource `rid`. |
| `readResourceRaw` | `fun ResourceId, $R: Region, ptr R slice U8 -> U32 with [/mem/Write R]` | Copy portable singleton resource `rid` bytes into `out_buf`, returning byte count copied (`0` if absent). |
| `removeResourceRaw` | `fun ResourceId -> Bool` | Remove portable singleton resource `rid`, returning `true` if it was present. |
| `hasResource` | `fun ResourceId -> Bool` | Return `true` when resource `rid` is currently present. |
| `getResourceOffset` | `fun ResourceId -> U32` | Return the 32-bit slab byte offset of portable resource `rid` (`0` if absent or ZST). |
| `link` | `fun EntityId, Relation, EntityId -> ()` | Stage linking `src --rel--> dst`. |
| `unlink` | `fun EntityId, Relation, EntityId -> ()` | Stage unlinking `src --rel--> dst`. |
| `unlinkAll` | `fun EntityId, Relation -> ()` | Stage removing all outgoing edges `(src, rel, *)`. |
| `targetOf` | `fun EntityId, Relation -> opt EntityId` | Return the exclusive or first target of `(src, rel)`. |
| `hasEdge` | `fun EntityId, Relation, EntityId -> Bool` | Return `true` when edge `src --rel--> dst` exists. |
| `flush` | `fun () -> ()` | Flush all staged commands atomically. |
| `isAlive` | `fun EntityId -> Bool` | Return `true` when entity `e` is alive. |
| `entityCount` | `fun () -> U32` | Return the number of alive entities in the active world. |
| `queryBegin` | `fun QuerySpec -> U32` | Begin iterating matching archetype chunks for `spec`, returning an opaque cursor handle. |
| `queryNext` | `fun U32 -> opt ChunkDesc` | Advance query cursor `qh` and return the next non-empty `ChunkDesc`, or `null` when done. |
| `queryEnd` | `fun U32 -> ()` | Release query cursor `qh`. |

### `GroutEcsSlab`

```tess
GroutEcsSlab = effect
```

Boundary effect exposing the base address of the shared `EcsMem` slab.
Returns `0` inside Wasm32 guests (offset 0 of imported `"grout"/"ecs"` memory) and the
native host slab base pointer inside native builds.

**Operations**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `slabBaseAddr` | `fun () -> U64` | Return the raw byte-0 address of the active ECS slab (`0` in Wasm32 guests). |

### `GroutEvents`

```tess
GroutEvents = effect
```

Compiler-lowered boundary effect (`"grout.events"`) for synchronous hierarchical,
global, and double-buffered queued ECS events.

**Operations**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `onEvent` | `fun ComponentId, EventId, I32, U32, U32, U32 -> ()` | Bind component handler table `slot` on `(comp_id, ev_id, prio)` with sizes `(comp_size, ev_size)`. |
| `onGlobalEvent` | `fun EventId, I32, U32, U32 -> ()` | Bind world-level (global) handler table `slot` on `(ev_id, prio)` with payload size `ev_size`. |
| `fireRaw` | `fun EventId, EntityId, $R: Region, ptr R slice U8, $R1: Region, ptr R1 slice U8 -> U32 with [/mem/Read R, /mem/Write R, /mem/Read R1]` | Synchronously fire event `ev_id` on `target`, mutating `payload` bytes in place. |
| `fireGlobalRaw` | `fun EventId, $R: Region, ptr R slice U8 -> U32 with [/mem/Read R, /mem/Write R]` | Synchronously fire global (world-level) event `ev_id`, mutating `payload` bytes in place. |
| `sendRaw` | `fun EventId, $R: Region, ptr R slice U8 -> () with [/mem/Read R]` | Enqueue raw event bytes onto the double-buffered channel for `ev_id`. |
| `readCount` | `fun EventId, U64 -> U32` | Return the number of unread queued events for `ev_id` with `seq >= since_seq`. |
| `readAt` | `fun EventId, U64, U32, $R: Region, ptr R slice U8 -> U64 with [/mem/Write R]` | Copy the `idx`-th unread queued event (`seq >= since_seq`) into `out_buf`, returning `seq + 1` or `0`. |
| `clearQueue` | `fun EventId -> ()` | Clear both buffers of the queued event channel for `ev_id`. |

## Types

### `Archetype`

```tess
Archetype : fun RM: Region, RSlab: Region -> Type
```

One SoA archetype table storing all entities sharing an identical sorted component set.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.id` | `ArchetypeId` | Dense identifier of this archetype inside its `ArchetypeStore`. |
| `.sig_hash` | `U64` | Signature hash of `comp_ids`. |
| `.comp_ids` | `ArrayList RM (IdU32 'Component)` | Sorted ascending component identifiers belonging to this archetype. |
| `.columns` | `ArrayList RM Column` | SoA columns aligned 1-to-1 with `comp_ids`. |
| `.entities_offset` | `U32` | 32-bit byte offset of the dense `EntityId` array in `RSlab`. |
| `.entities_byte_cap` | `U32` | Allocated byte capacity of the `EntityId` array in `RSlab`. |
| `.count` | `U32` | Number of live entity rows currently stored. |
| `.capacity` | `U32` | Row capacity currently reserved across `entities` and non-tag columns. |
| `.add_edges` | `HashMapCustom RM (IdU32 'Component) (IdU32 'Archetype) (fun self: IdU32 'Component -> U64. do x0 = /op/mul_wrap (/op/convert U64 (14695981039346656037 bxor /op/convert U64 (/op/convert U32 self))) (/op/convert U64 11400714819323198485); x1 = x0 bxor x0 bshr 30; x2 = /op/mul_wrap (/op/convert U64 x1) (/op/convert U64 13787848793156543929); x2 bxor x2 bshr 27) (fun a: IdU32 'Component, b: IdU32 'Component -> Bool. /op/convert U32 a == /op/convert U32 b)` | Cached O(1) `add` component transition edges. |
| `.remove_edges` | `HashMapCustom RM (IdU32 'Component) (IdU32 'Archetype) (fun self: IdU32 'Component -> U64. do x0 = /op/mul_wrap (/op/convert U64 (14695981039346656037 bxor /op/convert U64 (/op/convert U32 self))) (/op/convert U64 11400714819323198485); x1 = x0 bxor x0 bshr 30; x2 = /op/mul_wrap (/op/convert U64 x1) (/op/convert U64 13787848793156543929); x2 bxor x2 bshr 27) (fun a: IdU32 'Component, b: IdU32 'Component -> Bool. /op/convert U32 a == /op/convert U32 b)` | Cached O(1) `remove` component transition edges. |
| `.dispatch_plan_index` | `HashMapCustom RM (IdU32 'Event) U32 (fun self: IdU32 'Event -> U64. do x0 = /op/mul_wrap (/op/convert U64 (14695981039346656037 bxor /op/convert U64 (/op/convert U32 self))) (/op/convert U64 11400714819323198485); x1 = x0 bxor x0 bshr 30; x2 = /op/mul_wrap (/op/convert U64 x1) (/op/convert U64 13787848793156543929); x2 bxor x2 bshr 27) (fun a: IdU32 'Event, b: IdU32 'Event -> Bool. /op/convert U32 a == /op/convert U32 b)` | Map from `EventId` to index in `dispatch_plans`. |
| `.dispatch_plans` | `ArrayList RM (DispatchPlan RM)` | Cached per-event handler dispatch plans. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $R: Region, self: ptr R (Archetype RM RSlab), $RMem: Region, slab: ptr RMem (SlabAllocator RM RSlab), world_id: WorldId -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, /mem/Read RMem, Alloc RM, /mem/Write RMem]` | Release all slab allocations owned by `world_id` and all metadata lists. |
| `findColumn` | `fun $R: Region, self: ptr R (Archetype RM RSlab), comp_id: ComponentId -> opt U32 with [/mem/Read RM, /mem/Read R]` | Binary search `comp_ids` (sorted ascending) for `comp_id`. |
| `hasComponent` | `fun $R: Region, self: ptr R (Archetype RM RSlab), comp_id: ComponentId -> Bool with [/mem/Read RM, /mem/Read R]` | Return `true` when this archetype contains `comp_id`. |
| `signatureEquals` | `fun $R: Region, self: ptr R (Archetype RM RSlab), $RS: Region, sorted_ids: ptr RS slice ComponentId -> Bool with [/mem/Read RM, /mem/Read R, /mem/Read RS]` | Return `true` when this archetype's signature matches `sorted_ids` exactly. |
| `ensureRowCapacity` | `fun $R: Region, self: ptr R (Archetype RM RSlab), $RMem: Region, slab: ptr RMem (SlabAllocator RM RSlab), world_id: WorldId, needed: U32 -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Read RSlab, /mem/Write RM, /mem/Write R, /mem/Read RMem, Alloc RM, /mem/Write RSlab, /mem/Write RMem]` | Ensure backing `RSlab` arrays for `entities` and non-tag columns hold at least `needed` rows. |
| `entitySlice` | `fun $R: Region, self: ptr R (Archetype RM RSlab), $RMem: Region, slab: ptr RMem (SlabAllocator RM RSlab) -> ptr RSlab slice EntityId with [/mem/Read R, /mem/Read RMem]` | Borrow the dense `EntityId` slice in `RSlab` for all live rows of this archetype. |
| `columnSlice` | `fun $R: Region, self: ptr R (Archetype RM RSlab), $RMem: Region, slab: ptr RMem (SlabAllocator RM RSlab), T: Type, col_idx: U32 -> ptr RSlab slice T with [/mem/Read RM, /mem/Read R, /mem/Read RMem]` | Borrow a typed zero-copy `RSlab` slice for column `col_idx`. |
| `columnPtrAt` | `fun $R: Region, self: ptr R (Archetype RM RSlab), $RMem: Region, slab: ptr RMem (SlabAllocator RM RSlab), T: Type, col_idx: U32, row: U32 -> ptr RSlab T with [/mem/Read RM, /mem/Read R, /mem/Read RMem]` | Borrow a typed pointer to row `row` of column `col_idx`. |
| `readColumnRaw` | `fun $R: Region, self: ptr R (Archetype RM RSlab), $RMem: Region, slab: ptr RMem (SlabAllocator RM RSlab), col_idx: U32, row: U32 -> ptr RSlab slice U8 with [/mem/Read RM, /mem/Read R, /mem/Read RMem]` | Borrow the raw byte slice of column `col_idx` at `row` (empty for tag columns). |
| `writeColumnRaw` | `fun $R: Region, self: ptr R (Archetype RM RSlab), $RMem: Region, slab: ptr RMem (SlabAllocator RM RSlab), col_idx: U32, row: U32, $RB: Region, src_bytes: ptr RB slice U8 -> () with [/mem/Read RM, /mem/Read R, /mem/Read RMem, /mem/Write RSlab, /mem/Read RB]` | Write raw bytes into column `col_idx` at `row` (no-op for tag columns). |
| `pushEntityRow` | `fun $R: Region, self: ptr R (Archetype RM RSlab), $RMem: Region, slab: ptr RMem (SlabAllocator RM RSlab), world_id: WorldId, entity: EntityId -> U32 with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Read RSlab, /mem/Write RM, /mem/Write R, /mem/Read RMem, Alloc RM, /mem/Write RSlab, /mem/Write RMem]` | Allocate a new row at the end of this archetype and record `entity`. |
| `swapRemoveRow` | `fun $R: Region, self: ptr R (Archetype RM RSlab), $RMem: Region, slab: ptr RMem (SlabAllocator RM RSlab), row: U32 -> opt EntityId with [/mem/Read RM, /mem/Read R, /mem/Read RSlab, /mem/Write R, /mem/Read RMem, /mem/Write RSlab]` | O(1) swap-remove `row`, returning the moved `EntityId` if `row` was not the last row. |
| `getOrCreateDispatchPlan` | `fun $R: Region, self: ptr R (Archetype RM RSlab), event_id: EventId -> ptr RM (DispatchPlan RM) with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Look up or allocate a mutable cached `DispatchPlan` slot for `event_id`. |

### `ArchetypeId`

```tess
ArchetypeId = ArchetypeId
```

Dense runtime identifier for a stored archetype table.

### `ArchetypeStore`

```tess
ArchetypeStore : fun RM: Region, RSlab: Region -> Type
```

Collection of all archetypes belonging to one `World RM RSlab`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.archetypes` | `ArrayList RM (Archetype RM RSlab)` |  |
| `.sig_buckets` | `ArrayList RM (ArrayList RM (IdU32 'Archetype))` |  |
| `.by_sig_hash` | `HashMapCustom RM U64 U32 (fun self: U64 -> U64. (fun h: U64, v: U64 -> U64. (fun h: U64, v: U64 -> U64. do x0 = (fun T: Type, T, T -> T. /op/mul_wrap (/op/convert T a) (/op/convert T b)) U64 (h bxor v) 11400714819323198485; x1 = x0 bxor x0 bshr 30; x2 = (fun T: Type, T, T -> T. /op/mul_wrap (/op/convert T a) (/op/convert T b)) U64 x1 13787848793156543929; x2 bxor x2 bshr 27) h v) 14695981039346656037 self) (fun a: U64, b: U64 -> Bool. a == b)` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun () -> ArchetypeStore RM RSlab with [/ctrl/Err, /mem/Read RM, /mem/Write RM, Alloc RM]` | Initialize with archetype `0` representing the empty signature `[]`. |
| `deinit` | `fun $R: Region, self: ptr R (ArchetypeStore RM RSlab), $RMem: Region, slab: ptr RMem (SlabAllocator RM RSlab), world_id: WorldId -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, /mem/Read RMem, Alloc RM, /mem/Write RMem]` | Release every archetype's slab allocations and metadata structures. |
| `len` | `fun $R: Region, self: ptr R (ArchetypeStore RM RSlab) -> U32 with [/mem/Read R]` | Return the number of stored archetypes (including the empty archetype `0`). |
| `getPtr` | `fun $R: Region, self: ptr R (ArchetypeStore RM RSlab), id: ArchetypeId -> ptr RM (Archetype RM RSlab) with [/mem/Read R]` | Borrow a mutable pointer to archetype `id`. |
| `getOrCreate` | `fun $R: Region, self: ptr R (ArchetypeStore RM RSlab), $RS: Region, sorted_ids: ptr RS slice ComponentId, $RR: Region, reg: ptr RR (TypeRegistry RM) -> ArchetypeId with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, /mem/Read RS, Alloc RM, /mem/Read RR]` | Find or create the archetype with exact sorted signature `sorted_ids`. |
| `getAddTarget` | `fun $R: Region, self: ptr R (ArchetypeStore RM RSlab), arch_id: ArchetypeId, comp_id: ComponentId, $RR: Region, reg: ptr RR (TypeRegistry RM) -> ArchetypeId with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM, /mem/Read RR]` | Follow or populate the cached `add_edges[comp_id]` transition from `arch_id`. |
| `getRemoveTarget` | `fun $R: Region, self: ptr R (ArchetypeStore RM RSlab), arch_id: ArchetypeId, comp_id: ComponentId, $RR: Region, reg: ptr RR (TypeRegistry RM) -> ArchetypeId with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM, /mem/Read RR]` | Follow or populate the cached `remove_edges[comp_id]` transition from `arch_id`. |
| `migrateRow` | `fun $R: Region, self: ptr R (ArchetypeStore RM RSlab), src_id: ArchetypeId, src_row: U32, dst_id: ArchetypeId, entity: EntityId, $RMem: Region, slab: ptr RMem (SlabAllocator RM RSlab), world_id: WorldId, extra_comp_id: opt ComponentId, $RB: Region, extra_bytes: ptr RB slice U8 -> MigrateResult with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Read RSlab, /mem/Write RM, /mem/Write R, Alloc RM, /mem/Write RSlab, /mem/Read RMem, /mem/Write RMem, /mem/Read RB]` | Migrate an entity row from `src_id` to `dst_id` via sorted merge-join and swap-remove `src_row`. |

### `AssetRegistry`

```tess
AssetRegistry = AssetRegistry
```

Component summarizing the host `AssetServer` state inside the Meta-World.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.mount_count` | `U32` | Number of active mounts in `AssetServer`. |
| `.asset_count` | `U32` | Total indexed asset entries across mounts. |
| `.reload_epoch` | `U64` | Monotonic hot-reload epoch counter. |

### `ChunkDesc`

```tess
ChunkDesc = ChunkDesc
```

Batch chunk descriptor returned by `GroutEcs.queryNext` for zero-copy SoA iteration over `'Ecs`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.entities_off` | `U32` | 32-bit byte offset of the dense `EntityId` array in the ECS slab. |
| `.col0_off` | `U32` | 32-bit byte offset of component column `0` in the ECS slab. |
| `.col1_off` | `U32` | 32-bit byte offset of component column `1` in the ECS slab. |
| `.col2_off` | `U32` | 32-bit byte offset of component column `2` in the ECS slab. |
| `.col3_off` | `U32` | 32-bit byte offset of component column `3` in the ECS slab. |
| `.count` | `U32` | Number of live entity rows in this chunk. |

### `Column`

```tess
Column = Column
```

Descriptor for one SoA component column inside an `Archetype`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.comp_id` | `ComponentId` | Registered component identifier for this column. |
| `.elem_size` | `U32` | Element size in bytes (`0` for tag components). |
| `.elem_align` | `U32` | Required element alignment in bytes. |
| `.slab_offset` | `U32` | 32-bit byte offset of the column buffer inside `RSlab` (`0` if unallocated or tag). |
| `.byte_cap` | `U32` | Currently allocated capacity in bytes. |

### `Command`

```tess
Command = Command
```

One deferred structural command staged in `CommandQueue`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.tag` | `CommandTag` | Command operation kind. |
| `.entity` | `EntityId` | Primary subject entity. |
| `.target` | `EntityId` | Target entity for relationship operations. |
| `.comp_id` | `ComponentId` | Component identifier for add/remove operations. |
| `.rel` | `Relation` | Relationship descriptor for link/unlink operations. |
| `.payload_offset` | `U32` | Byte offset of staged component bytes in `CommandQueue.payloads`. |
| `.payload_size` | `U32` | Byte length of staged component bytes. |

### `CommandQueue`

```tess
CommandQueue : fun RM: Region -> Type
```

Strictly FIFO deferred structural command queue in region `RM`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.commands` | `ArrayList RM Command` |  |
| `.payloads` | `ArrayList RM U8` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `CommandQueue RM` | Empty command queue. |
| `deinit` | `fun $R: Region, self: ptr R (CommandQueue RM) -> () with [/mem/Read R, /mem/Write R, Alloc RM]` | Release command and payload buffers. |
| `clear` | `fun $R: Region, self: ptr R (CommandQueue RM) -> () with [/mem/Read R, /mem/Write R]` | Clear queued commands and payloads without freeing capacity. |
| `len` | `fun $R: Region, self: ptr R (CommandQueue RM) -> USize with [/mem/Read R]` | Return the number of queued commands. |
| `isEmpty` | `fun $R: Region, self: ptr R (CommandQueue RM) -> Bool with [/mem/Read R]` | Return `true` when no commands are queued. |
| `spawn` | `fun $R: Region, self: ptr R (CommandQueue RM), $RA: Region, alloc: ptr RA (EntityAllocator RM) -> EntityId with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, /mem/Read RA, Alloc RM, /mem/Write RA]` | Reserve a new `EntityId` immediately and enqueue its deferred insertion. |
| `spawnPreallocated` | `fun $R: Region, self: ptr R (CommandQueue RM), $RA: Region, alloc: ptr RA (EntityAllocator RM) -> EntityId with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, /mem/Read RA, Alloc RM, /mem/Write RA]` | Reserve a preallocated `EntityId` and enqueue its deferred insertion. |
| `appendFrom` | `fun $R: Region, self: ptr R (CommandQueue RM), $RO: Region, other: ptr RO (CommandQueue RM) -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, /mem/Read RO, Alloc RM]` | Append all queued commands and payloads from `other` into `self` in FIFO order. |
| `despawn` | `fun $R: Region, self: ptr R (CommandQueue RM), e: EntityId -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Enqueue entity despawn. |
| `add` | `fun $R: Region, self: ptr R (CommandQueue RM), e: EntityId, $T: Type, comp: Component T, value: T -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Enqueue adding (or upserting) a typed component value on entity `e`. |
| `addTag` | `fun $R: Region, self: ptr R (CommandQueue RM), e: EntityId, $T: Type, comp: Component T -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Attach a zero-sized tag component to entity `e`. |
| `remove` | `fun $R: Region, self: ptr R (CommandQueue RM), e: EntityId, $T: Type, comp: Component T -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Enqueue removal of component `comp` from entity `e`. |
| `addRaw` | `fun $R: Region, self: ptr R (CommandQueue RM), e: EntityId, comp_id: ComponentId, $RB: Region, bytes: ptr RB slice U8 -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM, /mem/Read RB]` | Enqueue adding raw component bytes for `comp_id` on entity `e`. |
| `removeRaw` | `fun $R: Region, self: ptr R (CommandQueue RM), e: EntityId, comp_id: ComponentId -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Enqueue removal of `comp_id` from entity `e`. |
| `link` | `fun $R: Region, self: ptr R (CommandQueue RM), src: EntityId, rel: Relation, dst: EntityId -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Enqueue adding directed relationship edge `src --rel--> dst`. |
| `unlink` | `fun $R: Region, self: ptr R (CommandQueue RM), src: EntityId, rel: Relation, dst: EntityId -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Enqueue removing directed relationship edge `src --rel--> dst`. |
| `unlinkAll` | `fun $R: Region, self: ptr R (CommandQueue RM), src: EntityId, rel: Relation -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Enqueue removing all outgoing edges `(src, rel, *)`. |
| `payloadSlice` | `fun $R: Region, self: ptr R (CommandQueue RM), off: U32, size: U32 -> ptr RM slice U8 with [/mem/Read R]` | Borrow the staged payload byte slice for `(off, size)`. |

### `CommandTag`

```tess
CommandTag = CommandTag
```

Tag discriminating deferred structural commands in `CommandQueue`.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.spawn` | `0` |  |
| `.despawn` | `1` |  |
| `.add_comp` | `2` |  |
| `.remove_comp` | `3` |  |
| `.link` | `4` |  |
| `.unlink` | `5` |  |
| `.unlink_all` | `6` |  |

### `Component`

```tess
Component : fun T: Type -> Type
```

Phantom-typed handle to a registered component of payload type `T`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.id` | `ComponentId` | Runtime component identifier. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `fromId` | `fun id: ComponentId -> Component T` | Wrap a raw `ComponentId` as a typed `Component T`. |
| `rawId` | `fun self: Component T -> ComponentId` | Return the underlying `ComponentId`. |

### `ComponentId`

```tess
ComponentId = ComponentId
```

Dense runtime identifier for a registered component type.

### `ComponentInfo`

```tess
ComponentInfo = ComponentInfo
```

Metadata describing a registered component type.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.id` | `ComponentId` | Assigned dense runtime component identifier. |
| `.name_off` | `U32` | Byte offset of the stable name inside `TypeRegistry.name_bytes`. |
| `.name_len` | `U32` | Byte length of the stable name. |
| `.name_hash` | `U64` | 64-bit FNV-1a hash of the stable name. |
| `.layout_hash` | `U64` | Canonical `/refl/layoutHash` of the component type. |
| `.size` | `U32` | Byte size of the component (`0` for tag components). |
| `.align` | `U32` | Required byte alignment. |
| `.is_tag` | `Bool` | Whether this component is zero-sized. |
| `.is_portable` | `Bool` | Whether this component has a target-invariant portable layout. |

### `DispatchEntry`

```tess
DispatchEntry = DispatchEntry
```

One sorted entry in an archetype's cached event dispatch plan.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.col_idx` | `U32` | Index of the matching component column in `Archetype.columns`. |
| `.handler_idx` | `U32` | Index of the handler entry in `EventBus.handlers`. |
| `.priority` | `I32` | Execution priority (lower runs earlier). |
| `.order` | `U32` | Registration tie-breaker order. |
| `.is_tag` | `Bool` | Whether the matching component is zero-sized. |

### `DispatchPlan`

```tess
DispatchPlan : fun RM: Region -> Type
```

Cached per-(archetype, event) sorted handler dispatch list.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.entries` | `ArrayList RM DispatchEntry` | Sorted dispatch entries. |
| `.version` | `U64` | Event bus version for which this plan was built. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `DispatchPlan RM` | Empty dispatch plan. |
| `deinit` | `fun $R: Region, self: ptr R (DispatchPlan RM) -> () with [/mem/Read R, /mem/Write R, Alloc RM]` | Release backing storage for this dispatch plan. |

### `EntityAllocator`

```tess
EntityAllocator : fun RM: Region -> Type
```

Generation-checked allocator for `EntityId` slots in region `RM`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.slots` | `ArrayList RM EntitySlot` |  |
| `.freelist` | `ArrayList RM U32` |  |
| `.alive_count` | `U32` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `EntityAllocator RM` | Empty entity allocator. |
| `deinit` | `fun $R: Region, self: ptr R (EntityAllocator RM) -> () with [/mem/Read R, /mem/Write R, Alloc RM]` | Release all backing arrays owned by this allocator. |
| `aliveCount` | `fun $R: Region, self: ptr R (EntityAllocator RM) -> U32 with [/mem/Read R]` | Return the number of currently `.alive` entities. |
| `reserve` | `fun $R: Region, self: ptr R (EntityAllocator RM) -> EntityId with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Reserve a fresh generation-checked `EntityId` immediately in `.pending` state. |
| `reservePreallocated` | `fun $R: Region, self: ptr R (EntityAllocator RM) -> EntityId with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R]` | Reserve a fresh `EntityId` from preallocated `slots` capacity without allocating. |
| `getSlotPtr` | `fun $R: Region, self: ptr R (EntityAllocator RM), e: EntityId -> opt ptr RM EntitySlot with [/mem/Read RM, /mem/Read R]` | Look up the generation-validated `EntitySlot` pointer for `e`. |
| `isAlive` | `fun $R: Region, self: ptr R (EntityAllocator RM), e: EntityId -> Bool with [/mem/Read RM, /mem/Read R]` | Return `true` when `e` is currently `.alive`. |
| `isPending` | `fun $R: Region, self: ptr R (EntityAllocator RM), e: EntityId -> Bool with [/mem/Read RM, /mem/Read R]` | Return `true` when `e` is currently `.pending`. |
| `isAliveOrPending` | `fun $R: Region, self: ptr R (EntityAllocator RM), e: EntityId -> Bool with [/mem/Read RM, /mem/Read R]` | Return `true` when `e` is either `.alive` or `.pending`. |
| `activate` | `fun $R: Region, self: ptr R (EntityAllocator RM), e: EntityId, arch_id: ArchetypeId, row: U32 -> () with [/mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R]` | Transition a `.pending` entity to `.alive` at `(arch_id, row)`. |
| `setLocation` | `fun $R: Region, self: ptr R (EntityAllocator RM), e: EntityId, arch_id: ArchetypeId, row: U32 -> () with [/mem/Read RM, /mem/Read R, /mem/Write RM]` | Update an `.alive` entity's archetype and row after migration or swap-remove. |
| `free` | `fun $R: Region, self: ptr R (EntityAllocator RM), e: EntityId -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Release a `.pending` or `.alive` entity slot, incrementing generation (skipping `0`). |

### `EntityId`

```tess
EntityId = newtype U64
```

Generation-checked 64-bit entity identifier (`low 32 = slot index`, `high 32 = generation`).
Generation starts at `1` so `EntityId 0` (`null_entity`) is never a live entity.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `null_entity` | `EntityId` | Sentinel invalid entity identifier (`0`). |
| `make` | `fun idx: U32, gen: U32 -> EntityId` | Construct an `EntityId` from its 32-bit slot index and non-zero generation counter. |
| `raw` | `fun self: EntityId -> U64` | Return the underlying packed 64-bit integer value. |
| `index` | `fun self: EntityId -> U32` | Return the 32-bit slot index component. |
| `generation` | `fun self: EntityId -> U32` | Return the 32-bit generation component. |
| `isNull` | `fun self: EntityId -> Bool` | Return `true` when this identifier is the sentinel `null_entity`. |
| `hash` | `fun self: EntityId -> U64` | Compute a 64-bit FNV-1a hash of this entity identifier. |
| `eql` | `fun a: EntityId, b: EntityId -> Bool` | Return `true` when two entity identifiers have identical slot indices and generations. |

### `EntitySlot`

```tess
EntitySlot = EntitySlot
```

Metadata slot indexed by `EntityId.index ()`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.generation` | `U32` | Generation counter (always `>= 1`). |
| `.state` | `EntityState` | Current lifecycle state. |
| `.archetype_id` | `ArchetypeId` | Archetype containing this entity when `.alive`. |
| `.row` | `U32` | Row index inside `archetype_id` when `.alive`. |

### `EntityState`

```tess
EntityState = EntityState
```

Lifecycle state of an entity slot in `EntityAllocator`.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.free` | `0` | Slot is unallocated and available on the free list. |
| `.pending` | `1` | Entity identifier was reserved via `spawn` and awaits `flush ()`. |
| `.alive` | `2` | Entity is live and stored in an archetype row. |

### `ErasedHandlerFn`

```tess
ErasedHandlerFn : fun RM: Region, RSlab: Region -> Type
```

Shorthand erased handler pointer specialized for `EventContext RM RSlab`.

### `Event`

```tess
Event : fun E: Type -> Type
```

Phantom-typed handle to a registered event of payload type `E`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.id` | `EventId` | Runtime event identifier. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `fromId` | `fun id: EventId -> Event E` | Wrap a raw `EventId` as a typed `Event E`. |
| `rawId` | `fun self: Event E -> EventId` | Return the underlying `EventId`. |

### `EventBus`

```tess
EventBus : fun RM: Region, RSlab: Region -> Type
```

Archetype-cached synchronous hierarchical event bus, global handlers, and queued channels.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.handlers` | `ArrayList RM struct { .comp_id: ComponentId, .event_id: EventId, .priority: I32, .order: U32, .func: ptr 'Constant (fun ptr RM (EventContext RM RSlab), EntityId, opt ptr RSlab Opaque, ptr RM Opaque, U64 -> EventResult with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read RM, /mem/Read RSlab, /mem/Write RM, /mem/Write RSlab]), .user_data: U64, .owner_id: U32 = 0, .active: Bool = true }` |  |
| `.event_ids` | `ArrayList RM (IdU32 'Event)` |  |
| `.event_buckets` | `ArrayList RM (ArrayList RM U32)` |  |
| `.by_event` | `HashMapCustom RM (IdU32 'Event) U32 (fun self: IdU32 'Event -> U64. do x0 = /op/mul_wrap (/op/convert U64 (14695981039346656037 bxor /op/convert U64 (/op/convert U32 self))) (/op/convert U64 11400714819323198485); x1 = x0 bxor x0 bshr 30; x2 = /op/mul_wrap (/op/convert U64 x1) (/op/convert U64 13787848793156543929); x2 bxor x2 bshr 27) (fun a: IdU32 'Event, b: IdU32 'Event -> Bool. /op/convert U32 a == /op/convert U32 b)` |  |
| `.global_handlers` | `ArrayList RM struct { .comp_id: ComponentId, .event_id: EventId, .priority: I32, .order: U32, .func: ptr 'Constant (fun ptr RM (EventContext RM RSlab), EntityId, opt ptr RSlab Opaque, ptr RM Opaque, U64 -> EventResult with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read RM, /mem/Read RSlab, /mem/Write RM, /mem/Write RSlab]), .user_data: U64, .owner_id: U32 = 0, .active: Bool = true }` |  |
| `.global_buckets` | `ArrayList RM (ArrayList RM U32)` |  |
| `.global_by_event` | `HashMapCustom RM (IdU32 'Event) U32 (fun self: IdU32 'Event -> U64. do x0 = /op/mul_wrap (/op/convert U64 (14695981039346656037 bxor /op/convert U64 (/op/convert U32 self))) (/op/convert U64 11400714819323198485); x1 = x0 bxor x0 bshr 30; x2 = /op/mul_wrap (/op/convert U64 x1) (/op/convert U64 13787848793156543929); x2 bxor x2 bshr 27) (fun a: IdU32 'Event, b: IdU32 'Event -> Bool. /op/convert U32 a == /op/convert U32 b)` |  |
| `.queues` | `EventQueueStore RM` |  |
| `.version` | `U64` |  |
| `.built_version` | `U64` |  |
| `.built_arch_count` | `U32` |  |
| `.plan_rebuilds` | `U64` |  |
| `.plan_cache_hits` | `U64` |  |
| `.scratch_buf` | `ptr RM slice U8` |  |
| `.scratch` | `FixedBufferAllocator RM` |  |
| `.cmd_buf` | `ptr RM slice U8` |  |
| `.cmd_alloc` | `FixedBufferAllocator RM` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun () -> EventBus RM RSlab` | Initialize an empty `EventBus` (scratch buffers allocate lazily on first dispatch). |
| `deinit` | `fun $R: Region, self: ptr R (EventBus RM RSlab) -> () with [/mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Release all handler tables, queued event buffers, and scratch buffers. |
| `handlerCount` | `fun $R: Region, self: ptr R (EventBus RM RSlab) -> U32 with [/mem/Read R]` | Return total registered component handler slots. |
| `globalHandlerCount` | `fun $R: Region, self: ptr R (EventBus RM RSlab) -> U32 with [/mem/Read R]` | Return total registered global handler slots. |
| `onEventRawOwned` | `fun $R: Region, self: ptr R (EventBus RM RSlab), comp_id: ComponentId, event_id: EventId, priority: I32, func: ptr 'Constant (fun ptr RM (EventContext RM RSlab), EntityId, opt ptr RSlab Opaque, ptr RM Opaque, U64 -> EventResult with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read RM, /mem/Read RSlab, /mem/Write RM, /mem/Write RSlab]), user_data: U64, owner_id: U32 -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Register an erased component handler tagged with `owner_id` (`0` = host, `> 0` = extension ID). |
| `onEventRaw` | `fun $R: Region, self: ptr R (EventBus RM RSlab), comp_id: ComponentId, event_id: EventId, priority: I32, func: ptr 'Constant (fun ptr RM (EventContext RM RSlab), EntityId, opt ptr RSlab Opaque, ptr RM Opaque, U64 -> EventResult with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read RM, /mem/Read RSlab, /mem/Write RM, /mem/Write RSlab]), user_data: U64 -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Register an erased component handler (`owner_id = 0`). |
| `onGlobalEventRawOwned` | `fun $R: Region, self: ptr R (EventBus RM RSlab), event_id: EventId, priority: I32, func: ptr 'Constant (fun ptr RM (EventContext RM RSlab), EntityId, opt ptr RSlab Opaque, ptr RM Opaque, U64 -> EventResult with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read RM, /mem/Read RSlab, /mem/Write RM, /mem/Write RSlab]), user_data: U64, owner_id: U32 -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Register an erased world-level (global) handler tagged with `owner_id`, kept sorted by `(priority, order)`. |
| `onGlobalEventRaw` | `fun $R: Region, self: ptr R (EventBus RM RSlab), event_id: EventId, priority: I32, func: ptr 'Constant (fun ptr RM (EventContext RM RSlab), EntityId, opt ptr RSlab Opaque, ptr RM Opaque, U64 -> EventResult with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read RM, /mem/Read RSlab, /mem/Write RM, /mem/Write RSlab]), user_data: U64 -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Register an erased global handler (`owner_id = 0`). |
| `removeHandlersByOwner` | `fun $R: Region, self: ptr R (EventBus RM RSlab), owner_id: U32 -> U32 with [/mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R]` | Deactivate all component and global handlers owned by `owner_id` and invalidate cached dispatch plans. |
| `onEvent` | `fun $R: Region, self: ptr R (EventBus RM RSlab), $CompT: Type, comp: Component CompT, $EvT: Type, ev: Event EvT, priority: I32, handler: ptr 'Constant (fun ptr RM (EventContext RM RSlab), EntityId, ptr RSlab CompT, ptr RM EvT -> EventResult with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read RM, /mem/Write RM, /mem/Read RSlab, /mem/Write RSlab]) -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Register a typed synchronous event handler for a non-tag component. |
| `onTagEvent` | `fun $R: Region, self: ptr R (EventBus RM RSlab), $CompT: Type, comp: Component CompT, $EvT: Type, ev: Event EvT, priority: I32, handler: ptr 'Constant (fun ptr RM (EventContext RM RSlab), EntityId, ptr RM EvT -> EventResult with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read RM, /mem/Write RM, /mem/Read RSlab, /mem/Write RSlab]) -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Register a typed synchronous event handler for a zero-sized tag component. |
| `onGlobalEvent` | `fun $R: Region, self: ptr R (EventBus RM RSlab), $EvT: Type, ev: Event EvT, priority: I32, handler: ptr 'Constant (fun ptr RM (EventContext RM RSlab), ptr RM EvT -> EventResult with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read RM, /mem/Write RM, /mem/Read RSlab, /mem/Write RSlab]) -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Register a typed synchronous global (world-level) event handler. |
| `ensurePlans` | `fun $R: Region, self: ptr R (EventBus RM RSlab), archetypes: ptr RM (ArchetypeStore RM RSlab) -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Lazily compile/refresh cached per-archetype dispatch plans when handlers or archetypes change. |
| `fireRawWith` | `fun self: ptr RM (EventBus RM RSlab), world_id: WorldId, slab: ptr RM (SlabAllocator RM RSlab), registry: ptr RM (TypeRegistry RM), entities: ptr RM (EntityAllocator RM), archetypes: ptr RM (ArchetypeStore RM RSlab), relations: ptr RM (RelationStore RM), resources: ptr RM (ResourceStore RM RSlab), commands: ptr RM (CommandQueue RM), staged_sends: ptr RM (StagedSendQueue RM), cmd_alloc: ptr RM (FixedBufferAllocator RM), event_id: EventId, target: EntityId, payload_raw: ptr RM Opaque, prop: Propagation, depth: U32, fire_fn: ptr 'Constant (fun ptr RM Opaque, IdU32 'Event, EntityId, ptr RM Opaque, Propagation, U32 -> EventResult with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read RM, /mem/Read RSlab, /mem/Write RM, /mem/Write RSlab]), fire_global_fn: ptr 'Constant (fun ptr RM Opaque, IdU32 'Event, ptr RM Opaque, U32 -> EventResult with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read RM, /mem/Read RSlab, /mem/Write RM, /mem/Write RSlab]) -> EventResult with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read RM, /mem/Read RSlab, /mem/Write RM, /mem/Write RSlab]` | Cycle-safe, re-entrant BFS event propagation from `target` according to `prop`. |
| `fireGlobalRawWith` | `fun self: ptr RM (EventBus RM RSlab), world_id: WorldId, slab: ptr RM (SlabAllocator RM RSlab), registry: ptr RM (TypeRegistry RM), entities: ptr RM (EntityAllocator RM), archetypes: ptr RM (ArchetypeStore RM RSlab), relations: ptr RM (RelationStore RM), resources: ptr RM (ResourceStore RM RSlab), commands: ptr RM (CommandQueue RM), staged_sends: ptr RM (StagedSendQueue RM), cmd_alloc: ptr RM (FixedBufferAllocator RM), event_id: EventId, payload_raw: ptr RM Opaque, depth: U32, fire_fn: ptr 'Constant (fun ptr RM Opaque, IdU32 'Event, EntityId, ptr RM Opaque, Propagation, U32 -> EventResult with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read RM, /mem/Read RSlab, /mem/Write RM, /mem/Write RSlab]), fire_global_fn: ptr 'Constant (fun ptr RM Opaque, IdU32 'Event, ptr RM Opaque, U32 -> EventResult with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read RM, /mem/Read RSlab, /mem/Write RM, /mem/Write RSlab]) -> EventResult with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read RM, /mem/Read RSlab, /mem/Write RM, /mem/Write RSlab]` | Re-entrant world-level (global) event dispatch in `(priority, order)` sequence. |
| `fireBus` | `fun self: ptr RM (EventBus RM RSlab), world_id: WorldId, slab: ptr RM (SlabAllocator RM RSlab), registry: ptr RM (TypeRegistry RM), entities: ptr RM (EntityAllocator RM), archetypes: ptr RM (ArchetypeStore RM RSlab), relations: ptr RM (RelationStore RM), resources: ptr RM (ResourceStore RM RSlab), commands: ptr RM (CommandQueue RM), event_id: EventId, target: EntityId, payload_raw: ptr RM Opaque, prop: Propagation, depth: U32 -> EventResult with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read RM, /mem/Read RSlab, /mem/Write RM, Alloc RM, /mem/Write RSlab]` | Top-level entry point called by `World.fire` / `World.fireRaw`. |
| `fireGlobalBus` | `fun self: ptr RM (EventBus RM RSlab), world_id: WorldId, slab: ptr RM (SlabAllocator RM RSlab), registry: ptr RM (TypeRegistry RM), entities: ptr RM (EntityAllocator RM), archetypes: ptr RM (ArchetypeStore RM RSlab), relations: ptr RM (RelationStore RM), resources: ptr RM (ResourceStore RM RSlab), commands: ptr RM (CommandQueue RM), event_id: EventId, payload_raw: ptr RM Opaque, depth: U32 -> EventResult with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read RM, /mem/Read RSlab, /mem/Write RM, Alloc RM, /mem/Write RSlab]` | Top-level entry point called by `World.fireGlobal` / `World.fireGlobalRaw`. |

### `EventContext`

```tess
EventContext : fun RM: Region, RSlab: Region -> Type
```

Context passed to synchronous event handlers for zero-copy reads, resource/relation queries,
deferred commands, queued event emission, and re-entrant nested event firing without ambient allocation.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.world_id` | `WorldId` |  |
| `.slab` | `ptr RM (SlabAllocator RM RSlab)` |  |
| `.registry` | `ptr RM (TypeRegistry RM)` |  |
| `.entities` | `ptr RM (EntityAllocator RM)` |  |
| `.archetypes` | `ptr RM (ArchetypeStore RM RSlab)` |  |
| `.relations` | `ptr RM (RelationStore RM)` |  |
| `.resources` | `ptr RM (ResourceStore RM RSlab)` |  |
| `.commands` | `ptr RM (CommandQueue RM)` |  |
| `.queues` | `ptr RM (EventQueueStore RM)` |  |
| `.staged_sends` | `ptr RM (StagedSendQueue RM)` |  |
| `.cmd_alloc` | `ptr RM (FixedBufferAllocator RM)` |  |
| `.scratch` | `ptr RM (FixedBufferAllocator RM)` |  |
| `.bus_raw` | `ptr RM Opaque` |  |
| `.fire_fn` | `ptr 'Constant (fun ptr RM Opaque, IdU32 'Event, EntityId, ptr RM Opaque, Propagation, U32 -> EventResult with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read RM, /mem/Read RSlab, /mem/Write RM, /mem/Write RSlab])` |  |
| `.fire_global_fn` | `ptr 'Constant (fun ptr RM Opaque, IdU32 'Event, ptr RM Opaque, U32 -> EventResult with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read RM, /mem/Read RSlab, /mem/Write RM, /mem/Write RSlab])` |  |
| `.origin` | `EntityId` |  |
| `.current` | `EntityId` |  |
| `.event_id` | `EventId` |  |
| `.depth` | `U32` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `isAlive` | `fun $R: Region, self: ptr R (EventContext RM RSlab), e: EntityId -> Bool with [/mem/Read RM, /mem/Read R]` | Return `true` when `e` is currently alive. |
| `entityCount` | `fun $R: Region, self: ptr R (EventContext RM RSlab) -> U32 with [/mem/Read RM, /mem/Read R]` | Return the count of currently alive entities. |
| `get` | `fun $R: Region, self: ptr R (EventContext RM RSlab), e: EntityId, $T: Type, comp: Component T -> opt ptr RSlab T with [/mem/Read RM, /mem/Read R]` | Borrow a typed zero-copy component pointer in `RSlab` for an alive entity. |
| `has` | `fun $R: Region, self: ptr R (EventContext RM RSlab), e: EntityId, $T: Type, comp: Component T -> Bool with [/mem/Read RM, /mem/Read R]` | Return `true` when `e` is alive and has component `comp`. |
| `getCompOffset` | `fun $R: Region, self: ptr R (EventContext RM RSlab), e: EntityId, comp_id: ComponentId -> U32 with [/mem/Read RM, /mem/Read R]` | Return the 32-bit slab byte offset of `comp_id` on entity `e` (`0` if absent or tag). |
| `hasCompId` | `fun $R: Region, self: ptr R (EventContext RM RSlab), e: EntityId, comp_id: ComponentId -> Bool with [/mem/Read RM, /mem/Read R]` | Return `true` when `e` is alive and has raw `comp_id`. |
| `hasResource` | `fun $R: Region, self: ptr R (EventContext RM RSlab), res_id: ResourceId -> Bool with [/mem/Read RM, /mem/Read R]` | Return `true` when singleton resource `res_id` is present. |
| `getResourceOffset` | `fun $R: Region, self: ptr R (EventContext RM RSlab), res_id: ResourceId -> U32 with [/mem/Read RM, /mem/Read R]` | Return the 32-bit slab offset of portable resource `res_id` (`0` if absent or ZST). |
| `readResourceRaw` | `fun $R: Region, self: ptr R (EventContext RM RSlab), res_id: ResourceId, $Ro: Region, out_buf: ptr Ro slice U8 -> U32 with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Read RSlab, /mem/Write Ro]` | Copy portable resource `res_id` bytes into `out_buf`, returning bytes copied (`0` if absent). |
| `targetsOf` | `fun $R: Region, self: ptr R (EventContext RM RSlab), src: EntityId, rel: Relation -> ptr RM slice EntityId with [/mem/Read RM, /mem/Read R]` | Return all outgoing targets of `(src, rel)`. |
| `targetOf` | `fun $R: Region, self: ptr R (EventContext RM RSlab), src: EntityId, rel: Relation -> opt EntityId with [/mem/Read RM, /mem/Read R]` | Return the exclusive or first target of `(src, rel)`. |
| `sourcesOf` | `fun $R: Region, self: ptr R (EventContext RM RSlab), dst: EntityId, rel: Relation -> ptr RM slice EntityId with [/mem/Read RM, /mem/Read R]` | Return all incoming sources targeting `(dst, rel)`. |
| `hasEdge` | `fun $R: Region, self: ptr R (EventContext RM RSlab), src: EntityId, rel: Relation, dst: EntityId -> Bool with [/mem/Read RM, /mem/Read R]` | Return `true` when edge `src --rel--> dst` exists. |
| `spawn` | `fun $R: Region, self: ptr R (EventContext RM RSlab) -> EntityId with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM]` | Stage spawning a new entity from preallocated slot headroom. |
| `despawn` | `fun $R: Region, self: ptr R (EventContext RM RSlab), e: EntityId -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM]` | Stage despawning entity `e`. |
| `add` | `fun $R: Region, self: ptr R (EventContext RM RSlab), e: EntityId, $T: Type, comp: Component T, value: T -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM]` | Stage adding or upserting component `comp` on entity `e`. |
| `addTag` | `fun $R: Region, self: ptr R (EventContext RM RSlab), e: EntityId, $T: Type, comp: Component T -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM]` | Stage attaching a zero-sized tag component `comp` on entity `e`. |
| `remove` | `fun $R: Region, self: ptr R (EventContext RM RSlab), e: EntityId, $T: Type, comp: Component T -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM]` | Stage removing component `comp` from entity `e`. |
| `addRaw` | `fun $R: Region, self: ptr R (EventContext RM RSlab), e: EntityId, comp_id: ComponentId, $RB: Region, bytes: ptr RB slice U8 -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Read RB]` | Stage adding raw component bytes for `comp_id` on entity `e`. |
| `removeRaw` | `fun $R: Region, self: ptr R (EventContext RM RSlab), e: EntityId, comp_id: ComponentId -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM]` | Stage removing raw `comp_id` from entity `e`. |
| `link` | `fun $R: Region, self: ptr R (EventContext RM RSlab), src: EntityId, rel: Relation, dst: EntityId -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM]` | Stage adding relationship edge `src --rel--> dst`. |
| `unlink` | `fun $R: Region, self: ptr R (EventContext RM RSlab), src: EntityId, rel: Relation, dst: EntityId -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM]` | Stage removing relationship edge `src --rel--> dst`. |
| `unlinkAll` | `fun $R: Region, self: ptr R (EventContext RM RSlab), src: EntityId, rel: Relation -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM]` | Stage removing all outgoing edges `(src, rel, *)`. |
| `sendRaw` | `fun $R: Region, self: ptr R (EventContext RM RSlab), ev_id: EventId, $Rp: Region, payload: ptr Rp slice U8 -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Read Rp]` | Stage emitting a raw queued event into the world's double-buffered `EventQueueStore`. |
| `send` | `fun $R: Region, self: ptr R (EventContext RM RSlab), $E: Type, ev: Event E, value: E -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM]` | Stage emitting a typed queued event into the world's double-buffered `EventQueueStore`. |
| `readEventCount` | `fun $R: Region, self: ptr R (EventContext RM RSlab), ev_id: EventId, since_seq: U64 -> U32 with [/mem/Read RM, /mem/Read R]` | Return the number of unread queued events for `ev_id` with `seq >= since_seq`. |
| `readEventAt` | `fun $R: Region, self: ptr R (EventContext RM RSlab), ev_id: EventId, since_seq: U64, idx: U32, $Ro: Region, out_buf: ptr Ro slice U8 -> U64 with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write Ro]` | Read the `idx`-th unread queued event (`seq >= since_seq`) into `out_buf`, returning `seq + 1` or `0`. |
| `fire` | `fun $R: Region, self: ptr R (EventContext RM RSlab), $E: Type, ev: Event E, target: EntityId, $RP: Region, payload: ptr RP E, prop: Propagation -> EventResult with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read RM, /mem/Read R, /mem/Read RSlab, /mem/Write RM, /mem/Write RSlab, /mem/Read RP, /mem/Write RP]` | Fire a re-entrant nested sub-event against `target`, mutating `payload` in place. |
| `fireRaw` | `fun $R: Region, self: ptr R (EventContext RM RSlab), ev_id: EventId, target: EntityId, $RP: Region, payload_bytes: ptr RP slice U8, prop: Propagation -> EventResult with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read RM, /mem/Read R, /mem/Read RSlab, /mem/Write RM, /mem/Write RSlab, /mem/Read RP, /mem/Write RP]` | Fire a re-entrant nested sub-event using an opaque byte slice, mutating it in place. |
| `fireGlobal` | `fun $R: Region, self: ptr R (EventContext RM RSlab), $E: Type, ev: Event E, $RP: Region, payload: ptr RP E -> EventResult with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read RM, /mem/Read R, /mem/Read RSlab, /mem/Write RM, /mem/Write RSlab, /mem/Read RP, /mem/Write RP]` | Fire a re-entrant nested global (world-level) event, mutating `payload` in place. |
| `fireGlobalRaw` | `fun $R: Region, self: ptr R (EventContext RM RSlab), ev_id: EventId, $RP: Region, payload_bytes: ptr RP slice U8 -> EventResult with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read RM, /mem/Read R, /mem/Read RSlab, /mem/Write RM, /mem/Read RP, /mem/Write RSlab, /mem/Write RP]` | Fire a re-entrant nested global (world-level) event from raw payload bytes, mutating them in place. |

### `EventCursor`

```tess
EventCursor = newtype U64
```

Monotonic per-reader cursor tracking the next unread queued event sequence number.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `zero` | `EventCursor` | Initial cursor positioned before the first queued event. |
| `raw` | `fun self: EventCursor -> U64` | Return the underlying 64-bit sequence number. |

### `EventId`

```tess
EventId = EventId
```

Dense runtime identifier for a registered event type.

### `EventInfo`

```tess
EventInfo = EventInfo
```

Metadata describing a registered event payload type.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.id` | `EventId` | Assigned dense runtime event identifier. |
| `.name_off` | `U32` | Byte offset of the stable name inside `TypeRegistry.name_bytes`. |
| `.name_len` | `U32` | Byte length of the stable name. |
| `.name_hash` | `U64` | 64-bit FNV-1a hash of the stable name. |
| `.layout_hash` | `U64` | Canonical `/refl/layoutHash` of the event payload type. |
| `.size` | `U32` | Byte size of the event payload. |
| `.align` | `U32` | Required byte alignment. |
| `.is_portable` | `Bool` | Whether this event payload has a portable layout. |

### `EventQueueStore`

```tess
EventQueueStore : fun RM: Region -> Type
```

Double-buffered per-`EventId` queued event store with per-reader sequence cursors.

Calling `swapAll` once per frame keeps events readable across a full two-frame window
(`prev` + `curr`) so every reader sees each event exactly once regardless of tick order.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.channels` | `ArrayList RM struct { .event_id: IdU32 'Event = /op/convert (IdU32 'Event) 0, .prev: EventHalfBuf RM = EventHalfBuf RM { .metas: ArrayList RM struct { .seq: U64 = 0, .offset: U32 = 0, .size: U32 = 0 } { .data: null, .count: 0, .capacity: 0 }, .bytes: ArrayList RM U8 { .data: null, .count: 0, .capacity: 0 } }, .curr: EventHalfBuf RM = EventHalfBuf RM { .metas: ArrayList RM struct { .seq: U64 = 0, .offset: U32 = 0, .size: U32 = 0 } { .data: null, .count: 0, .capacity: 0 }, .bytes: ArrayList RM U8 { .data: null, .count: 0, .capacity: 0 } }, .next_seq: U64 = 1 }` |  |
| `.by_event` | `HashMapCustom RM (IdU32 'Event) U32 (fun self: IdU32 'Event -> U64. do x0 = /op/mul_wrap (/op/convert U64 (14695981039346656037 bxor /op/convert U64 (/op/convert U32 self))) (/op/convert U64 11400714819323198485); x1 = x0 bxor x0 bshr 30; x2 = /op/mul_wrap (/op/convert U64 x1) (/op/convert U64 13787848793156543929); x2 bxor x2 bshr 27) (fun a: IdU32 'Event, b: IdU32 'Event -> Bool. /op/convert U32 a == /op/convert U32 b)` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `EventQueueStore RM` | Empty queued event store. |
| `deinit` | `fun $R: Region, self: ptr R (EventQueueStore RM) -> () with [/mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Release all queued event buffers and channel indices. |
| `sendRaw` | `fun $R: Region, self: ptr R (EventQueueStore RM), event_id: EventId, $Rp: Region, payload: ptr Rp slice U8 -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, /mem/Read Rp, Alloc RM]` | Append raw event bytes for `event_id` to the current frame's buffer. |
| `countSince` | `fun $R: Region, self: ptr R (EventQueueStore RM), event_id: EventId, since_seq: U64 -> U32 with [/mem/Read RM, /mem/Read R]` | Return the number of unread queued events for `event_id` with `seq >= since_seq`. |
| `readAtSince` | `fun $R: Region, self: ptr R (EventQueueStore RM), event_id: EventId, since_seq: U64, idx: U32, $Ro: Region, out_buf: ptr Ro slice U8 -> U64 with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write Ro]` | Copy the `idx`-th unread event (`seq >= since_seq`) into `out_buf`, returning `seq + 1` or `0`. |
| `clear` | `fun $R: Region, self: ptr R (EventQueueStore RM), event_id: EventId -> () with [/mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R]` | Clear both buffers of `event_id` while keeping its monotonic sequence counter. |
| `swapAll` | `fun $R: Region, self: ptr R (EventQueueStore RM) -> () with [/mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R]` | Advance the double-buffer frame boundary for all event channels without freeing backing capacity. |

### `EventResult`

```tess
EventResult = EventResult
```

Control-flow outcome returned by synchronous hierarchical event handlers.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.continue` | `0` | Keep invoking subsequent handlers and propagating across relations. |
| `.stop` | `1` | Halt further handlers and propagation (handled/consumed, not vetoed). |
| `.veto` | `2` | Halt further handlers and propagation and report the action as vetoed. |

### `ExtensionKind`

```tess
ExtensionKind = ExtensionKind
```

Execution model of a loaded extension entity in the Meta-World.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.builtin` | `0` | Built-in host subsystem. |
| `.native` | `1` | Statically or dynamically linked trusted native plugin. |
| `.wasm` | `2` | Sandboxed Wasm32 guest module. |

### `ExtensionMeta`

```tess
ExtensionMeta = ExtensionMeta
```

Component describing a loaded native or Wasm extension in the Host Meta-World.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.id_hash` | `U64` | Deterministic 64-bit hash of the extension ID. |
| `.name` | `ShortName` | Human-readable extension identifier (up to 64 bytes). |
| `.version_major` | `U16` | SemVer major version. |
| `.version_minor` | `U16` | SemVer minor version. |
| `.version_patch` | `U16` | SemVer patch version. |
| `.kind` | `ExtensionKind` | Execution kind (`.builtin`, `.native`, `.wasm`). |
| `.state` | `ExtensionState` | Current orchestration lifecycle state. |
| `.dep_rank` | `I32` | Topological dependency rank (`0` = root/host). |
| `.owner_id` | `U32` | Unique numeric owner ID used by HookRegistry and EventBus cleanup. |

### `ExtensionState`

```tess
ExtensionState = ExtensionState
```

Lifecycle state of an extension entity across two-tier mod orchestration.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.declared` | `0` | Manifest discovered and entity created. |
| `.wired` | `1` | Tier-1/Tier-2 dependencies wired. |
| `.ready` | `2` | Active and running. |
| `.unloaded` | `3` | Cleanly unloaded. |
| `.failed` | `4` | Failed validation or startup. |

### `FieldSchema`

```tess
FieldSchema = FieldSchema
```

Metadata describing one field of a reflected `struct` or `newtype` struct.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.name_off` | `U32` | Byte offset of the field name inside `TypeSchema.string_pool`. |
| `.name_len` | `U32` | Byte length of the field name. |
| `.type_name_off` | `U32` | Byte offset of the field's `/refl/typeName` inside `TypeSchema.string_pool`. |
| `.type_name_len` | `U32` | Byte length of the field's type name. |
| `.offset` | `U32` | Byte offset of the field within its enclosing struct. |
| `.bit_offset` | `U32` | Bit offset of the field within its enclosing struct (for bitpacked structs). |
| `.size` | `U32` | Byte size of the field type. |
| `.align` | `U32` | Required byte alignment of the field type. |
| `.layout_hash` | `U64` | Canonical `/refl/layoutHash` of the field type. |
| `.kind` | `ScalarKind` | Structural category of the field type. |
| `.bit_width` | `U16` | Bit width for integer/float fields (`0` for non-numeric fields). |
| `.has_default` | `Bool` | Whether the field declaration specified a default value. |
| `.default_off` | `U32` | Byte offset of captured default value bytes in `TypeSchema.default_pool`. |
| `.default_len` | `U32` | Byte length of captured default value bytes (`0` when not captured). |

### `FreeBlock`

```tess
FreeBlock = FreeBlock
```

One free byte range inside the linear slab.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.offset` | `U32` | Byte offset from the start of the slab. |
| `.size` | `U32` | Size of this free block in bytes. |

### `GlobalHandlerFn`

```tess
GlobalHandlerFn : fun RM: Region, RSlab: Region, EvT: Type -> Type
```

Shorthand global event handler pointer specialized for `EventContext RM RSlab`.

### `HostMetaWorld`

```tess
HostMetaWorld = HostMetaWorld
```

Canonical Host/App Meta-World living in `'C` (`World 'C 'C`).

### `LoadedPack`

```tess
LoadedPack = LoadedPack
```

Component representing a mounted `.tesspack` bundle or blob in the Host Meta-World.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.mount_id` | `U32` | Identifier returned by `AssetServer`. |
| `.name` | `ShortName` | Human-readable mount name. |
| `.entry_count` | `U32` | Number of entries in the mounted pack. |
| `.byte_len` | `U32` | Total byte length of the mounted pack. |
| `.generation` | `U32` | Reload generation counter of this mount. |
| `.embedded` | `Bool` | Whether this mount points to compile-time embedded `'Constant` bytes. |

### `MetaHandles`

```tess
MetaHandles = MetaHandles
```

Pre-registered component and relation handles for a `MetaWorld`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.extension_meta` | `Component ExtensionMeta` | `ExtensionMeta` component handle. |
| `.window_handle` | `Component WindowHandle` | `WindowHandle` component handle. |
| `.sim_world_handle` | `Component SimWorldHandle` | `SimWorldHandle` component handle. |
| `.permission_policy` | `Component PermissionPolicy` | `PermissionPolicy` component handle. |
| `.registered_hook` | `Component RegisteredHook` | `RegisteredHook` component handle. |
| `.loaded_pack` | `Component LoadedPack` | `LoadedPack` component handle. |
| `.asset_registry` | `Component AssetRegistry` | `AssetRegistry` component handle. |
| `.depends_on` | `Relation` | Many-to-many dependency edge (`dependent --DependsOn--> dependency`). |
| `.owned_by` | `Relation` | Exclusive ownership edge (`resource/hook/pack --OwnedBy--> owner_extension`). |
| `.overrides_hook` | `Relation` | Many-to-many hook interception edge (`hook_entity --OverridesHook--> target_entity`). |
| `.provides_cap` | `Relation` | Many-to-many capability provision edge (`provider_extension --ProvidesCap--> capability_entity`). |

### `MetaWorld`

```tess
MetaWorld : fun RM: Region -> Type
```

Host/App Meta-World parameterized by region `RM` (backed by `World RM RM`).

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.world` | `World RM RM` | Backing ECS world storing all host/app metadata entities. |
| `.handles` | `MetaHandles` | Pre-registered handles for standard Meta-World components and relations. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun () -> MetaWorld RM with [/ctrl/Err, /mem/Read RM, /mem/Write RM, Alloc RM]` | Initialize a new `MetaWorld` with `WorldId.meta_world` and all standard components and relations registered. |
| `deinit` | `fun $R: Region, self: ptr R (MetaWorld RM) -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Release all Meta-World storage. |
| `worldPtr` | `fun $R: Region, self: ptr R (MetaWorld RM) -> ptr R (World RM RM) with [/mem/Read R]` | Borrow the underlying `World RM RM` for direct queries, commands, and resources. |
| `flush` | `fun $R: Region, self: ptr R (MetaWorld RM) -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Apply staged commands in the Meta-World. |
| `spawnExtension` | `fun $R: Region, self: ptr R (MetaWorld RM), meta: ExtensionMeta, policy: PermissionPolicy -> EntityId with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Spawn an extension entity with `ExtensionMeta` and `PermissionPolicy`, flushing immediately. |
| `spawnSimWorld` | `fun $R: Region, self: ptr R (MetaWorld RM), sim: SimWorldHandle, owner: opt EntityId -> EntityId with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Spawn a Simulation World descriptor entity, optionally linked via `OwnedBy`. |
| `spawnWindow` | `fun $R: Region, self: ptr R (MetaWorld RM), win: WindowHandle, owner: opt EntityId -> EntityId with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Spawn a Window descriptor entity, optionally linked via `OwnedBy`. |
| `spawnHook` | `fun $R: Region, self: ptr R (MetaWorld RM), hook: RegisteredHook, owner: EntityId -> EntityId with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Spawn a `RegisteredHook` entity owned by `owner`. |
| `spawnLoadedPack` | `fun $R: Region, self: ptr R (MetaWorld RM), pack: LoadedPack, owner: EntityId -> EntityId with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Spawn a `LoadedPack` entity owned by `owner`. |
| `addDependency` | `fun $R: Region, self: ptr R (MetaWorld RM), dependent: EntityId, dependency: EntityId -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Link `dependent --DependsOn--> dependency` and flush. |
| `addHookOverride` | `fun $R: Region, self: ptr R (MetaWorld RM), hook_entity: EntityId, target_entity: EntityId -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Link `hook_entity --OverridesHook--> target_entity` and flush. |
| `addCapabilityProvider` | `fun $R: Region, self: ptr R (MetaWorld RM), provider: EntityId, cap_entity: EntityId -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Link `provider --ProvidesCap--> capability_entity` and flush. |
| `ownedBy` | `fun $R: Region, self: ptr R (MetaWorld RM), owner: EntityId -> ptr RM slice EntityId with [/ctrl/Err, /mem/Read RM, /mem/Read R]` | Return all entities directly owned by `owner` (`entity --OwnedBy--> owner`). |
| `dependentsOf` | `fun $R: Region, self: ptr R (MetaWorld RM), ext: EntityId -> ptr RM slice EntityId with [/ctrl/Err, /mem/Read RM, /mem/Read R]` | Return all extensions that directly depend on `ext` (`other --DependsOn--> ext`). |
| `dependenciesOf` | `fun $R: Region, self: ptr R (MetaWorld RM), ext: EntityId -> ptr RM slice EntityId with [/ctrl/Err, /mem/Read RM, /mem/Read R]` | Return all dependencies of `ext` (`ext --DependsOn--> dep`). |
| `hookOverridesOf` | `fun $R: Region, self: ptr R (MetaWorld RM), target: EntityId -> ptr RM slice EntityId with [/ctrl/Err, /mem/Read RM, /mem/Read R]` | Return all hook entities overriding `target`. |
| `capabilitiesProvidedBy` | `fun $R: Region, self: ptr R (MetaWorld RM), provider: EntityId -> ptr RM slice EntityId with [/ctrl/Err, /mem/Read RM, /mem/Read R]` | Return all capabilities provided by `provider`. |

### `MigrateResult`

```tess
MigrateResult = MigrateResult
```

Outcome of migrating an entity row from one archetype to another.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.dst_row` | `U32` | Destination row index inside the target archetype. |
| `.moved_src_entity` | `opt EntityId` | Entity moved into the vacated source row via swap-remove, if any. |

### `PermissionPolicy`

```tess
PermissionPolicy = PermissionPolicy
```

Component recording capability permission policy attached to an extension entity.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.owner_id` | `U32` | Owner extension identifier. |
| `.default_policy` | `enum [Attr backing U8] { .allow = 0, .deny = 1, .mock = 2, .attenuate = 3 }` | Default policy applied to unmentioned capabilities. |
| `.allow_fs_read` | `Bool` | Whether filesystem read capability is permitted. |
| `.allow_fs_write` | `Bool` | Whether filesystem write capability is permitted. |
| `.allow_net` | `Bool` | Whether network capability is permitted. |
| `.allow_ecs_write` | `Bool` | Whether mutable ECS writes are permitted. |
| `.allow_gpu` | `Bool` | Whether GPU shader/resource registration is permitted. |
| `.policy_hash` | `U64` | Deterministic policy digest for reload change detection. |

### `Priority`

```tess
Priority = I32
```

Handler execution priority (lower runs earlier; ties break by registration order).

### `Propagation`

```tess
Propagation = newtype struct { .kind: PropagationKind = .self_only, .rels: BoundedArray RelationId 8 = BoundedArray (IdU32 'Relation) 8 { .buffer: undefined, .count: 0 }, .include_self: Bool = true, .max_depth: U32 = 64 }
```

Propagation policy attached to every `World.fire` / `EventContext.fire` call.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.kind` | `PropagationKind` | Traversal direction along relationship edges. |
| `.rels` | `BoundedArray RelationId 8` | Relationship identifiers traversed during propagation (up to 8). |
| `.include_self` | `Bool` | Whether the origin target entity itself receives the event. |
| `.max_depth` | `U32` | Maximum edge hop depth from the origin entity. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `selfOnly` | `fun () -> Propagation` | Construct a propagation policy targeting only the origin entity. |
| `cascadeDown1` | `fun r0: Relation -> Propagation` | Construct a downward cascade policy over one relationship. |
| `cascadeDown2` | `fun r0: Relation, r1: Relation -> Propagation` | Construct a downward cascade policy over two relationships. |
| `cascadeDown` | `fun $R: Region, rels: ptr R slice Relation -> Propagation with [/ctrl/Err, /mem/Read R]` | Construct a downward cascade policy over up to 8 relationships. |
| `bubbleUp1` | `fun r0: Relation -> Propagation` | Construct an upward bubble policy over one relationship. |
| `bubbleUp2` | `fun r0: Relation, r1: Relation -> Propagation` | Construct an upward bubble policy over two relationships. |
| `bubbleUp` | `fun $R: Region, rels: ptr R slice Relation -> Propagation with [/ctrl/Err, /mem/Read R]` | Construct an upward bubble policy over up to 8 relationships. |
| `both1` | `fun r0: Relation -> Propagation` | Construct a bidirectional propagation policy over one relationship. |
| `excludeSelf` | `fun self: Propagation -> Propagation` | Return a copy of this policy that skips invoking handlers on the origin entity. |
| `withMaxDepth` | `fun self: Propagation, max_d: U32 -> Propagation` | Return a copy of this policy with an explicit hop depth limit. |

### `PropagationKind`

```tess
PropagationKind = PropagationKind
```

Direction of graph traversal when firing a hierarchical event.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.self_only` | `0` | Fire only on the target entity. |
| `.cascade_down` | `1` | Walk incoming/reverse edges (`source --rel--> target` => `target -> sources`). |
| `.bubble_up` | `2` | Walk outgoing/forward edges (`source --rel--> target` => `source -> targets`). |
| `.both` | `3` | Walk both incoming and outgoing edges of the listed relations. |

### `QueryCursor`

```tess
QueryCursor = QueryCursor
```

Active archetype iteration cursor backing `GroutEcs.queryBegin`/`queryNext`/`queryEnd`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.active` | `Bool` | `true` while this cursor slot is currently checked out. |
| `.spec` | `QuerySpec` | Requested component columns and archetype filter. |
| `.next_arch` | `U32` | Next archetype index to inspect on `queryNext`. |

### `QueryCursorTable`

```tess
QueryCursorTable : fun RM: Region -> Type
```

Reusable query cursor table shared by native `runWithWorld` and Wasm host bridges.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.cursors` | `ArrayList RM QueryCursor` | Backing array of active and recycled query cursors. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `QueryCursorTable RM` | Construct an empty `QueryCursorTable`. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (QueryCursorTable RM) -> () with [/mem/Read Rs, /mem/Write Rs, Alloc RM]` | Release all backing cursor storage. |
| `begin` | `fun $Rs: Region, self: ptr Rs (QueryCursorTable RM), spec: QuerySpec -> U32 with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Write Rs, Alloc RM]` | Allocate or reuse a cursor for `spec`, returning its 1-based opaque handle. |
| `next` | `fun $Rs: Region, self: ptr Rs (QueryCursorTable RM), $Rw: Region, $RSlab: Region, world: ptr Rw (World RM RSlab), qh: U32 -> opt ChunkDesc with [/ctrl/Err, /mem/Read RM, /mem/Read Rs, /mem/Write RM, /mem/Read Rw]` | Advance cursor `qh` against `world`, returning the next matching chunk or `null`. |
| `end` | `fun $Rs: Region, self: ptr Rs (QueryCursorTable RM), qh: U32 -> () with [/mem/Read RM, /mem/Read Rs, /mem/Write RM]` | Release cursor handle `qh` for reuse. |

### `QueryFilter`

```tess
QueryFilter = newtype struct { .with_ids: BoundedArray ComponentId 8 = BoundedArray (IdU32 'Component) 8 { .buffer: undefined, .count: 0 }, .without_ids: BoundedArray ComponentId 8 = BoundedArray (IdU32 'Component) 8 { .buffer: undefined, .count: 0 } }
```

Optional `.with` / `.without` archetype signature filter for batch queries.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.with_ids` | `BoundedArray ComponentId 8` | Required component identifiers (up to 8). |
| `.without_ids` | `BoundedArray ComponentId 8` | Excluded component identifiers (up to 8). |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `none` | `QueryFilter` | Unfiltered query descriptor matching all archetypes. |
| `withComp` | `fun self: QueryFilter, $T: Type, comp: Component T -> QueryFilter with [/ctrl/Err]` | Require that matched archetypes contain component `comp`. |
| `withCompId` | `fun self: QueryFilter, comp_id: ComponentId -> QueryFilter with [/ctrl/Err]` | Require that matched archetypes contain raw `comp_id`. |
| `withoutComp` | `fun self: QueryFilter, $T: Type, comp: Component T -> QueryFilter with [/ctrl/Err]` | Exclude archetypes containing component `comp`. |
| `withoutCompId` | `fun self: QueryFilter, comp_id: ComponentId -> QueryFilter with [/ctrl/Err]` | Exclude archetypes containing raw `comp_id`. |
| `matches` | `fun $R: Region, self: ptr R QueryFilter, $RM: Region, $RSlab: Region, arch: ptr RM (Archetype RM RSlab) -> Bool with [/mem/Read R, /mem/Read RM]` | Return `true` when `arch` satisfies every `.with` and `.without` constraint. |

### `QuerySpec`

```tess
QuerySpec = QuerySpec
```

Batch query specification passed to `GroutEcs.queryBegin`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.n_comps` | `U32` | Number of requested component columns (`0..=4`). |
| `.c0` | `ComponentId` | Requested component column `0`. |
| `.c1` | `ComponentId` | Requested component column `1`. |
| `.c2` | `ComponentId` | Requested component column `2`. |
| `.c3` | `ComponentId` | Requested component column `3`. |
| `.filter` | `QueryFilter` | Optional `.with`/`.without` archetype filter. |

### `RegisteredHook`

```tess
RegisteredHook = RegisteredHook
```

Component representing a hook entry registered in a Layer 1 `HookRegistry`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.hook_point_hash` | `U64` | FNV-1a hash of the target hook point name. |
| `.hook_name` | `ShortName` | Target hook point name. |
| `.phase` | `enum [Attr backing U8] { .before = 0, .around = 1, .after = 2 }` | Hook execution phase (`.before`, `.around`, `.after`). |
| `.priority` | `I32` | Priority within the extension's dependency rank. |
| `.reg_seq` | `U64` | Monotonic registration sequence assigned by `HookRegistry`. |
| `.owner_id` | `U32` | Owner extension identifier. |
| `.active` | `Bool` | Whether this hook is currently active. |

### `Relation`

```tess
Relation = newtype struct { .id: RelationId, .kind: RelationKind }
```

Typed handle to a registered entity-to-entity relationship.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.id` | `RelationId` | Runtime relation identifier. |
| `.kind` | `RelationKind` | Cardinality constraint of this relationship. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `rawId` | `fun self: Relation -> RelationId` | Return the underlying `RelationId`. |

### `RelationId`

```tess
RelationId = RelationId
```

Dense runtime identifier for a registered relation type.

### `RelationInfo`

```tess
RelationInfo = RelationInfo
```

Metadata describing a registered entity-to-entity relationship.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.id` | `RelationId` | Assigned dense runtime relation identifier. |
| `.name_off` | `U32` | Byte offset of the stable name inside `TypeRegistry.name_bytes`. |
| `.name_len` | `U32` | Byte length of the stable name. |
| `.name_hash` | `U64` | 64-bit FNV-1a hash of the stable name. |
| `.kind` | `RelationKind` | Cardinality constraint of this relationship. |

### `RelationKey`

```tess
RelationKey = newtype struct { .entity: EntityId, .rel: RelationId }
```

Composite map key `(entity, relation)` indexing forward and reverse adjacency lists.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.entity` | `EntityId` | Subject or target entity. |
| `.rel` | `RelationId` | Relationship identifier. |

### `RelationKind`

```tess
RelationKind = RelationKind
```

Cardinality constraint for a registered entity-to-entity relationship.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.exclusive` | `0` | Many-to-one: each `(source, rel)` has at most one target. |
| `.multi` | `1` | Many-to-many: each `(source, rel)` has a deduplicated set of targets. |

### `RelationStore`

```tess
RelationStore : fun RM: Region -> Type
```

Bidirectional adjacency index for entity-to-entity relationships in region `RM`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.edge_lists` | `ArrayList RM (ArrayList RM EntityId)` |  |
| `.forward` | `HashMapCustom RM RelationKey U32 (fun k: RelationKey -> U64. do h = do x0 = /op/mul_wrap (/op/convert U64 (14695981039346656037 bxor /op/convert U64 (k.entity))) (/op/convert U64 11400714819323198485); x1 = x0 bxor x0 bshr 30; x2 = /op/mul_wrap (/op/convert U64 x1) (/op/convert U64 13787848793156543929); x2 bxor x2 bshr 27; do x0 = /op/mul_wrap (/op/convert U64 (h bxor /op/convert U64 (/op/convert U32 (k.rel)))) (/op/convert U64 11400714819323198485); x1 = x0 bxor x0 bshr 30; x2 = /op/mul_wrap (/op/convert U64 x1) (/op/convert U64 13787848793156543929); x2 bxor x2 bshr 27) (fun a: RelationKey, b: RelationKey -> Bool. if /op/convert U64 (a.entity) == /op/convert U64 (b.entity). /op/convert U32 (a.rel) == /op/convert U32 (b.rel) else false)` |  |
| `.reverse` | `HashMapCustom RM RelationKey U32 (fun k: RelationKey -> U64. do h = do x0 = /op/mul_wrap (/op/convert U64 (14695981039346656037 bxor /op/convert U64 (k.entity))) (/op/convert U64 11400714819323198485); x1 = x0 bxor x0 bshr 30; x2 = /op/mul_wrap (/op/convert U64 x1) (/op/convert U64 13787848793156543929); x2 bxor x2 bshr 27; do x0 = /op/mul_wrap (/op/convert U64 (h bxor /op/convert U64 (/op/convert U32 (k.rel)))) (/op/convert U64 11400714819323198485); x1 = x0 bxor x0 bshr 30; x2 = /op/mul_wrap (/op/convert U64 x1) (/op/convert U64 13787848793156543929); x2 bxor x2 bshr 27) (fun a: RelationKey, b: RelationKey -> Bool. if /op/convert U64 (a.entity) == /op/convert U64 (b.entity). /op/convert U32 (a.rel) == /op/convert U32 (b.rel) else false)` |  |
| `.rel_id_lists` | `ArrayList RM (ArrayList RM (IdU32 'Relation))` |  |
| `.out_rels` | `HashMapCustom RM EntityId U32 (fun self: EntityId -> U64. do x0 = /op/mul_wrap (/op/convert U64 (14695981039346656037 bxor /op/convert U64 self)) (/op/convert U64 11400714819323198485); x1 = x0 bxor x0 bshr 30; x2 = /op/mul_wrap (/op/convert U64 x1) (/op/convert U64 13787848793156543929); x2 bxor x2 bshr 27) (fun a: EntityId, b: EntityId -> Bool. /op/convert U64 a == /op/convert U64 b)` |  |
| `.in_rels` | `HashMapCustom RM EntityId U32 (fun self: EntityId -> U64. do x0 = /op/mul_wrap (/op/convert U64 (14695981039346656037 bxor /op/convert U64 self)) (/op/convert U64 11400714819323198485); x1 = x0 bxor x0 bshr 30; x2 = /op/mul_wrap (/op/convert U64 x1) (/op/convert U64 13787848793156543929); x2 bxor x2 bshr 27) (fun a: EntityId, b: EntityId -> Bool. /op/convert U64 a == /op/convert U64 b)` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `RelationStore RM` | Empty relationship store. |
| `deinit` | `fun $R: Region, self: ptr R (RelationStore RM) -> () with [/mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Release all edge lists and index maps. |
| `outgoingRelsOf` | `fun $R: Region, self: ptr R (RelationStore RM), src: EntityId -> ptr RM slice RelationId with [/mem/Read RM, /mem/Read R]` | Return the slice of relation IDs with outgoing edges from `src`. |
| `targetsOfId` | `fun $R: Region, self: ptr R (RelationStore RM), src: EntityId, rel_id: RelationId -> ptr RM slice EntityId with [/mem/Read RM, /mem/Read R]` | Return all outgoing targets of `(src, rel_id)`. |
| `targetsOf` | `fun $R: Region, self: ptr R (RelationStore RM), src: EntityId, rel: Relation -> ptr RM slice EntityId with [/mem/Read RM, /mem/Read R]` | Return all outgoing targets of `(src, rel)`. |
| `targetOf` | `fun $R: Region, self: ptr R (RelationStore RM), src: EntityId, rel: Relation -> opt EntityId with [/mem/Read RM, /mem/Read R]` | Return the single target of an exclusive (or first target of a multi) relation. |
| `sourcesOfId` | `fun $R: Region, self: ptr R (RelationStore RM), dst: EntityId, rel_id: RelationId -> ptr RM slice EntityId with [/mem/Read RM, /mem/Read R]` | Return all incoming sources targeting `(dst, rel_id)`. |
| `sourcesOf` | `fun $R: Region, self: ptr R (RelationStore RM), dst: EntityId, rel: Relation -> ptr RM slice EntityId with [/mem/Read RM, /mem/Read R]` | Return all incoming sources targeting `(dst, rel)`. |
| `hasEdge` | `fun $R: Region, self: ptr R (RelationStore RM), src: EntityId, rel: Relation, dst: EntityId -> Bool with [/mem/Read RM, /mem/Read R]` | Return `true` when directed edge `src --rel--> dst` exists. |
| `unlinkById` | `fun $R: Region, self: ptr R (RelationStore RM), src: EntityId, rel_id: RelationId, dst: EntityId -> () with [/mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R]` | Remove a single directed edge `src --rel_id--> dst` from forward and reverse indices. |
| `unlink` | `fun $R: Region, self: ptr R (RelationStore RM), src: EntityId, rel: Relation, dst: EntityId -> () with [/mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R]` | Remove directed edge `src --rel--> dst`. |
| `unlinkAllById` | `fun $R: Region, self: ptr R (RelationStore RM), src: EntityId, rel_id: RelationId -> () with [/mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R]` | Remove all outgoing edges `(src, rel_id, *)`. |
| `unlinkAll` | `fun $R: Region, self: ptr R (RelationStore RM), src: EntityId, rel: Relation -> () with [/mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R]` | Remove all outgoing edges `(src, rel, *)`. |
| `link` | `fun $R: Region, self: ptr R (RelationStore RM), src: EntityId, rel: Relation, dst: EntityId -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Add directed edge `src --rel--> dst`. |
| `removeAllForEntity` | `fun $R: Region, self: ptr R (RelationStore RM), e: EntityId -> () with [/mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R]` | Remove every outgoing and incoming edge touching `e`. |

### `Resource`

```tess
Resource : fun T: Type -> Type
```

Phantom-typed handle to a registered singleton resource of type `T`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.id` | `ResourceId` | Runtime resource identifier. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `fromId` | `fun id: ResourceId -> Resource T` | Wrap a raw `ResourceId` as a typed `Resource T`. |
| `rawId` | `fun self: Resource T -> ResourceId` | Return the underlying `ResourceId`. |

### `ResourceId`

```tess
ResourceId = ResourceId
```

Dense runtime identifier for a registered singleton resource type.

### `ResourceInfo`

```tess
ResourceInfo = ResourceInfo
```

Metadata describing a registered singleton resource type.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.id` | `ResourceId` | Assigned dense runtime resource identifier. |
| `.name_off` | `U32` | Byte offset of the stable name inside `TypeRegistry.name_bytes`. |
| `.name_len` | `U32` | Byte length of the stable name. |
| `.name_hash` | `U64` | 64-bit FNV-1a hash of the stable name. |
| `.layout_hash` | `U64` | Canonical `/refl/layoutHash` of the resource type. |
| `.size` | `U32` | Byte size of the resource type. |
| `.align` | `U32` | Required byte alignment. |
| `.is_portable` | `Bool` | Whether this resource is portable (slab-backed and serializable) or host-only (`RM`-backed). |

### `ResourceSlot`

```tess
ResourceSlot : fun RM: Region -> Type
```

One stored singleton slot inside `ResourceStore`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.res_id` | `ResourceId` | Registered resource identifier. |
| `.present` | `Bool` | Whether a value is currently present in this slot. |
| `.is_portable` | `Bool` | Whether this resource is stored in `RSlab` (portable) or `RM` (host-only). |
| `.size` | `U32` | Byte size of the resource value. |
| `.align` | `U32` | Required alignment in bytes. |
| `.slab_offset` | `U32` | 32-bit byte offset in `RSlab` for portable non-ZST resources. |
| `.host_ptr` | `opt ptr RM Opaque` | Heap pointer in `RM` for host-only resources. |
| `.host_destroy` | `opt ptr 'Constant (fun ptr RM Opaque -> () with [/mem/Read RM, /mem/Write RM, Alloc RM])` | Typed `/mem/destroy` thunk for `host_ptr`. |

### `ResourceStore`

```tess
ResourceStore : fun RM: Region, RSlab: Region -> Type
```

Singleton resource storage owned by a `World RM RSlab`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.slots` | `ArrayList RM struct { .res_id: IdU32 'Resource = /op/convert (IdU32 'Resource) 0, .present: Bool = false, .is_portable: Bool = true, .size: U32 = 0, .align: U32 = 1, .slab_offset: U32 = 0, .host_ptr: opt ptr RM Opaque = null, .host_destroy: opt ptr 'Constant (fun ptr RM Opaque -> () with [/mem/Read RM, /mem/Write RM, Alloc RM]) = null }` |  |
| `.by_id` | `HashMapCustom RM (IdU32 'Resource) U32 (fun self: IdU32 'Resource -> U64. do x0 = /op/mul_wrap (/op/convert U64 (14695981039346656037 bxor /op/convert U64 (/op/convert U32 self))) (/op/convert U64 11400714819323198485); x1 = x0 bxor x0 bshr 30; x2 = /op/mul_wrap (/op/convert U64 x1) (/op/convert U64 13787848793156543929); x2 bxor x2 bshr 27) (fun a: IdU32 'Resource, b: IdU32 'Resource -> Bool. /op/convert U32 a == /op/convert U32 b)` |  |
| `.live_count` | `U32` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `ResourceStore RM RSlab` | Empty resource store. |
| `deinit` | `fun $R: Region, self: ptr R (ResourceStore RM RSlab), $RMem: Region, slab: ptr RMem (SlabAllocator RM RSlab), world_id: WorldId -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, /mem/Read RMem, Alloc RM, /mem/Write RMem]` | Release all slab allocations, host boxes, and slot maps. |
| `liveCount` | `fun $R: Region, self: ptr R (ResourceStore RM RSlab) -> U32 with [/mem/Read R]` | Return the number of currently present singleton resources. |
| `hasById` | `fun $R: Region, self: ptr R (ResourceStore RM RSlab), res_id: ResourceId -> Bool with [/mem/Read RM, /mem/Read R]` | Return `true` when resource `res_id` is currently inserted. |
| `insertRaw` | `fun $R: Region, self: ptr R (ResourceStore RM RSlab), $RMem: Region, slab: ptr RMem (SlabAllocator RM RSlab), world_id: WorldId, $RR: Region, reg: ptr RR (TypeRegistry RM), res_id: ResourceId, $RB: Region, bytes: ptr RB slice U8 -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Read RSlab, /mem/Write RM, /mem/Write R, /mem/Read RMem, Alloc RM, /mem/Write RSlab, /mem/Write RMem, /mem/Read RR, /mem/Read RB]` | Insert or overwrite a portable resource by raw bytes in `RSlab`. |
| `insert` | `fun $R: Region, self: ptr R (ResourceStore RM RSlab), $RMem: Region, slab: ptr RMem (SlabAllocator RM RSlab), world_id: WorldId, $RR: Region, reg: ptr RR (TypeRegistry RM), $T: Type, res: Resource T, value: T -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Read RSlab, /mem/Write RM, /mem/Write R, /mem/Read RMem, Alloc RM, /mem/Write RSlab, /mem/Write RMem, /mem/Read RR]` | Insert or overwrite a typed portable resource in `RSlab`. |
| `insertHost` | `fun $R: Region, self: ptr R (ResourceStore RM RSlab), $RR: Region, reg: ptr RR (TypeRegistry RM), $T: Type, res: Resource T, value: T -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, /mem/Read RR, Alloc RM]` | Insert or overwrite a typed host-only resource in `RM`. |
| `get` | `fun $R: Region, self: ptr R (ResourceStore RM RSlab), $RMem: Region, slab: ptr RMem (SlabAllocator RM RSlab), $T: Type, res: Resource T -> opt ptr RSlab T with [/mem/Read RM, /mem/Read R, /mem/Read RMem]` | Borrow a typed pointer into `RSlab` for a live portable resource. |
| `getHost` | `fun $R: Region, self: ptr R (ResourceStore RM RSlab), $T: Type, res: Resource T -> opt ptr RM T with [/mem/Read RM, /mem/Read R]` | Borrow a typed pointer into `RM` for a live host-only resource. |
| `getOffset` | `fun $R: Region, self: ptr R (ResourceStore RM RSlab), res_id: ResourceId -> U32 with [/mem/Read RM, /mem/Read R]` | Return the 32-bit slab offset of a live portable resource (`0` if absent or ZST). |
| `readRaw` | `fun $R: Region, self: ptr R (ResourceStore RM RSlab), $RMem: Region, slab: ptr RMem (SlabAllocator RM RSlab), res_id: ResourceId -> opt ptr RSlab slice U8 with [/mem/Read RM, /mem/Read R, /mem/Read RMem]` | Borrow the raw byte slice in `RSlab` of a live portable resource. |
| `removeById` | `fun $R: Region, self: ptr R (ResourceStore RM RSlab), $RMem: Region, slab: ptr RMem (SlabAllocator RM RSlab), world_id: WorldId, res_id: ResourceId -> Bool with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, /mem/Read RMem, Alloc RM, /mem/Write RMem]` | Remove a live resource (portable or host-only), returning `true` if it was present. |

### `ScalarKind`

```tess
ScalarKind = ScalarKind
```

Structural category of a reflected field type (enables lossless numeric widening during migration).

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.unit` | `0` | Zero-sized unit `()`. |
| `.bool` | `1` | Boolean `Bool`. |
| `.uint` | `2` | Unsigned integer (`U8`, `U16`, `U32`, `U64`, etc.). |
| `.sint` | `3` | Signed integer (`I8`, `I16`, `I32`, `I64`, etc.). |
| `.float` | `4` | IEEE-754 floating-point scalar (`F16`, `F32`, `F64`, `F128`). |
| `.enum_val` | `5` | Enumerated tag type. |
| `.struct_val` | `6` | Nested struct type. |
| `.union_val` | `7` | Union type. |
| `.array_val` | `8` | Fixed-length array type. |
| `.vec_val` | `9` | SIMD vector type. |
| `.opt_val` | `10` | Optional `opt T` type. |
| `.newtype_val` | `11` | Nominal `newtype` wrapper. |
| `.opaque_other` | `12` | Pointer, slice, or other non-scalar type. |

### `SdkErasedHandlerFn`

```tess
SdkErasedHandlerFn = SdkErasedHandlerFn
```

Type-erased handler thunk stored in the per-module dispatch table.

### `SdkEventReader`

```tess
SdkEventReader : fun E: Type -> Type
```

Ergonomic per-reader cursor wrapper for consuming a typed queued event channel.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.event` | `Event E` | Target event handle. |
| `.cursor` | `EventCursor` | Next unread sequence number. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun ev: Event E -> SdkEventReader E` | Create a reader positioned at the beginning of `ev`'s active buffer window. |
| `count` | `fun $R: Region, self: ptr R (SdkEventReader E) -> U32 with [/mem/Read R, GroutEvents]` | Return the number of currently unread events for this reader. |
| `read` | `fun $R: Region, self: ptr R (SdkEventReader E), $Rest: Row, body: (fun E -> () with [...Rest]) -> U32 with [/mem/Read R, /mem/Write R, GroutEvents, ...Rest]` | Iterate every unread event and advance the internal cursor; returns the count read. |
| `clear` | `fun $R: Region, self: ptr R (SdkEventReader E) -> () with [/mem/Read R, GroutEvents]` | Clear the underlying channel queue. |

### `SdkGlobalHandlerFn`

```tess
SdkGlobalHandlerFn : fun EvT: Type -> Type
```

Typed callback signature for dual-target world-level (global) event handlers.

### `SdkHandlerFn`

```tess
SdkHandlerFn : fun CompT: Type, EvT: Type -> Type
```

Typed callback signature for dual-target non-tag component event handlers.

### `SdkStatefulGlobalHandlerFn`

```tess
SdkStatefulGlobalHandlerFn : fun EvT: Type, StateT: Type -> Type
```

Typed callback signature for dual-target stateful world-level (global) event handlers.

### `SdkStatefulHandlerFn`

```tess
SdkStatefulHandlerFn : fun CompT: Type, EvT: Type, StateT: Type -> Type
```

Typed callback signature for dual-target stateful non-tag component event handlers.

### `SdkTagHandlerFn`

```tess
SdkTagHandlerFn : fun EvT: Type -> Type
```

Typed callback signature for dual-target zero-sized tag component event handlers.

### `ShortName`

```tess
ShortName = newtype struct { .buf: BoundedArray U8 64 = BoundedArray U8 64 { .buffer: undefined, .count: 0 } }
```

Fixed-capacity inline UTF-8 label (up to 64 bytes) with target-invariant portable layout.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.buf` | `BoundedArray U8 64` | Inline UTF-8 byte buffer. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `ShortName` | Empty label. |
| `fromSlice` | `fun $R: Region, s: ptr R slice U8 -> ShortName with [/mem/Read R]` | Construct a `ShortName` from a UTF-8 slice (truncating cleanly at 64 bytes if longer). |
| `asSlice` | `fun $R: Region, self: ptr R ShortName -> ptr R slice U8 with [/mem/Read R]` | Borrow the stored UTF-8 bytes as a slice. |
| `eqlSlice` | `fun $R: Region, self: ptr R ShortName, $Ro: Region, other: ptr Ro slice U8 -> Bool with [/mem/Read R, /mem/Read Ro]` | Return `true` when the stored label equals `other`. |

### `SimWorldHandle`

```tess
SimWorldHandle = SimWorldHandle
```

Component representing an active Simulation World tracked by the Host Meta-World.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.world_id` | `WorldId` | Unique `WorldId` of the simulation world. |
| `.name` | `ShortName` | Human-readable world name. |
| `.world_ptr_raw` | `U64` | Opaque host pointer token for the live `World` instance. |
| `.active` | `Bool` | Whether the simulation world is currently stepping. |
| `.fixed_hz` | `U32` | Fixed update tick rate in Hz (`0` = variable only). |

### `SlabAllocMeta`

```tess
SlabAllocMeta = SlabAllocMeta
```

Ownership metadata recorded for each live slab allocation.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.owner` | `WorldId` | World that owns this block. |
| `.size` | `U32` | Byte size of the allocation. |

### `SlabAllocator`

```tess
SlabAllocator : fun RM: Region, RSlab: Region -> Type
```

Offset-addressed coalescing slab allocator parameterized by metadata region `RM` and data region `RSlab`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.base` | `opt ptr RSlab buffer U8` | Base pointer to the contiguous linear buffer in `RSlab`. |
| `.capacity` | `U32` | Total capacity of the linear buffer in bytes. |
| `.owns_backing` | `Bool` | Whether this allocator owns the backing buffer via `/mem/Alloc RM`. |
| `.bytes_used` | `U32` | Total currently allocated bytes across all worlds. |
| `.free_blocks` | `ArrayList RM FreeBlock` | Offset-sorted coalesced list of free regions. |
| `.alloc_owners` | `HashMapCustom RM U32 SlabAllocMeta (fun self: U32 -> U64. (fun h: U64, v: U32 -> U64. (fun h: U64, v: U64 -> U64. do x0 = (fun T: Type, T, T -> T. /op/mul_wrap (/op/convert T a) (/op/convert T b)) U64 (h bxor v) 11400714819323198485; x1 = x0 bxor x0 bshr 30; x2 = (fun T: Type, T, T -> T. /op/mul_wrap (/op/convert T a) (/op/convert T b)) U64 x1 13787848793156543929; x2 bxor x2 bshr 27) h (/op/convert U64 v)) 14695981039346656037 self) (fun a: U32, b: U32 -> Bool. a == b)` | Live allocation table keyed by byte offset for per-world ownership verification. |
| `.world_bytes` | `HashMapCustom RM WorldId U32 (fun self: WorldId -> U64. do x0 = /op/mul_wrap (/op/convert U64 (14695981039346656037 bxor /op/convert U64 (/op/convert U32 self))) (/op/convert U64 11400714819323198485); x1 = x0 bxor x0 bshr 30; x2 = /op/mul_wrap (/op/convert U64 x1) (/op/convert U64 13787848793156543929); x2 bxor x2 bshr 27) (fun a: WorldId, b: WorldId -> Bool. /op/convert U32 a == /op/convert U32 b)` | Per-world live byte usage accounting. |
| `.world_quotas` | `HashMapCustom RM WorldId U32 (fun self: WorldId -> U64. do x0 = /op/mul_wrap (/op/convert U64 (14695981039346656037 bxor /op/convert U64 (/op/convert U32 self))) (/op/convert U64 11400714819323198485); x1 = x0 bxor x0 bshr 30; x2 = /op/mul_wrap (/op/convert U64 x1) (/op/convert U64 13787848793156543929); x2 bxor x2 bshr 27) (fun a: WorldId, b: WorldId -> Bool. /op/convert U32 a == /op/convert U32 b)` | Optional per-world byte quotas (`0` or absent = unlimited). |
| `.live_offsets` | `ArrayList RM U32` | Tracked live offsets to support `freeAllForWorld` reclamation. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `initOwned` | `fun initial_bytes: U32 -> SlabAllocator RM RSlab with [/ctrl/Err, /mem/Read RM, /mem/Write RM, Alloc RM]` | Create an owned growable `RSlab` linear heap allocated via ambient `/mem/Alloc RM`. |
| `initExternal` | `fun buf: ptr RSlab slice U8 -> SlabAllocator RM RSlab with [/ctrl/Err, /mem/Read RM, /mem/Write RM, Alloc RM]` | Wrap an externally owned `RSlab` linear memory buffer (e.g., a Wasmtime linear memory). |
| `deinit` | `fun $R: Region, self: ptr R (SlabAllocator RM RSlab) -> () with [/mem/Read R, /mem/Write R, Alloc RM]` | Release all allocator metadata and owned backing memory. |
| `syncExternalBacking` | `fun $R: Region, self: ptr R (SlabAllocator RM RSlab), buf: ptr RSlab slice U8 -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Update external `RSlab` base pointer and capacity after the host grows linear memory. |
| `basePtr` | `fun $R: Region, self: ptr R (SlabAllocator RM RSlab) -> opt ptr RSlab buffer U8 with [/mem/Read R]` | Return the current base pointer into `RSlab`. |
| `bytesUsed` | `fun $R: Region, self: ptr R (SlabAllocator RM RSlab) -> U32 with [/mem/Read R]` | Return total allocated bytes across all worlds. |
| `bytesUsedBy` | `fun $R: Region, self: ptr R (SlabAllocator RM RSlab), world_id: WorldId -> U32 with [/mem/Read RM, /mem/Read R]` | Return live bytes currently owned by `world_id`. |
| `setWorldQuota` | `fun $R: Region, self: ptr R (SlabAllocator RM RSlab), world_id: WorldId, max_bytes: U32 -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Set an optional maximum byte quota for `world_id` (`0` clears the quota). |
| `bytesCapacity` | `fun $R: Region, self: ptr R (SlabAllocator RM RSlab) -> U32 with [/mem/Read R]` | Return the total linear slab capacity in bytes. |
| `freeBlockCount` | `fun $R: Region, self: ptr R (SlabAllocator RM RSlab) -> USize with [/mem/Read R]` | Return the number of coalesced free blocks. |
| `bytesFree` | `fun $R: Region, self: ptr R (SlabAllocator RM RSlab) -> U32 with [/mem/Read RM, /mem/Read R]` | Return the sum of all free block sizes in bytes. |
| `ownerOf` | `fun $R: Region, self: ptr R (SlabAllocator RM RSlab), off: U32 -> opt WorldId with [/mem/Read RM, /mem/Read R]` | Return the `WorldId` that owns the allocation starting at `off`, or `null` if unallocated. |
| `insertFreeBlock` | `fun $R: Region, self: ptr R (SlabAllocator RM RSlab), off: U32, size: U32 -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Insert `[off, off + size)` into the offset-sorted free list and coalesce neighbors. |
| `allocBytesFor` | `fun $R: Region, self: ptr R (SlabAllocator RM RSlab), world_id: WorldId, byte_len: U32, align: U32 -> U32 with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Read RSlab, /mem/Write RM, /mem/Write R, Alloc RM, /mem/Write RSlab]` | Allocate `byte_len` aligned bytes owned by `world_id` (`0` when `byte_len == 0`). |
| `freeBytesFor` | `fun $R: Region, self: ptr R (SlabAllocator RM RSlab), world_id: WorldId, off: U32, byte_len: U32 -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Return `[off, off + byte_len)` owned by `world_id` to the coalescing free list. |
| `reallocBytesFor` | `fun $R: Region, self: ptr R (SlabAllocator RM RSlab), world_id: WorldId, old_off: U32, old_len: U32, new_len: U32, align: U32 -> U32 with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Read RSlab, /mem/Write RM, /mem/Write R, Alloc RM, /mem/Write RSlab]` | Resize a block owned by `world_id`, extending in-place into an adjacent free block when possible. |
| `freeAllForWorld` | `fun $R: Region, self: ptr R (SlabAllocator RM RSlab), world_id: WorldId -> U32 with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Reclaim every live allocation owned by `world_id` without disturbing sibling worlds. |
| `rawSlice` | `fun $R: Region, self: ptr R (SlabAllocator RM RSlab), off: U32, byte_len: U32 -> ptr RSlab slice U8 with [/mem/Read R]` | Borrow a raw `RSlab` byte slice starting at `off`. |
| `sliceAt` | `fun $R: Region, self: ptr R (SlabAllocator RM RSlab), T: Type, off: U32, count: U32 -> ptr RSlab slice T with [/mem/Read R]` | Borrow a typed zero-copy `RSlab` slice of `count` elements of `T` starting at `off`. |
| `ptrAt` | `fun $R: Region, self: ptr R (SlabAllocator RM RSlab), T: Type, off: U32, index: U32 -> ptr RSlab T with [/mem/Read R]` | Borrow a typed pointer to element `index` of a `T` column at `off`. |
| `opaquePtrAt` | `fun $R: Region, self: ptr R (SlabAllocator RM RSlab), off: U32, elem_size: U32, index: U32 -> opt ptr RSlab Opaque with [/mem/Read R]` | Borrow an opaque pointer to element `index` of a column with stride `elem_size`. |

### `SnapshotHeader`

```tess
SnapshotHeader = SnapshotHeader
```

Decoded header summary of a `"KITWORLD"` binary snapshot.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.version` | `U32` | Format version (`snapshot_version`). |
| `.world_id` | `WorldId` | Source `WorldId` recorded when the snapshot was written. |
| `.flags` | `U32` | Reserved header flags (`0`). |
| `.entity_count` | `U32` | Total number of serialized alive entities. |

### `TagHandlerFn`

```tess
TagHandlerFn : fun RM: Region, RSlab: Region, EvT: Type -> Type
```

Shorthand tag handler pointer specialized for `EventContext RM RSlab`.

### `TypeRegistry`

```tess
TypeRegistry : fun RM: Region -> Type
```

Runtime registry mapping stable names to component, resource, event, and relation IDs and schemas.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.components` | `ArrayList RM ComponentInfo` |  |
| `.comp_schemas` | `ArrayList RM (TypeSchema RM)` |  |
| `.comp_by_name` | `HashMapCustom RM U64 U32 (fun self: U64 -> U64. (fun h: U64, v: U64 -> U64. (fun h: U64, v: U64 -> U64. do x0 = (fun T: Type, T, T -> T. /op/mul_wrap (/op/convert T a) (/op/convert T b)) U64 (h bxor v) 11400714819323198485; x1 = x0 bxor x0 bshr 30; x2 = (fun T: Type, T, T -> T. /op/mul_wrap (/op/convert T a) (/op/convert T b)) U64 x1 13787848793156543929; x2 bxor x2 bshr 27) h v) 14695981039346656037 self) (fun a: U64, b: U64 -> Bool. a == b)` |  |
| `.resources` | `ArrayList RM ResourceInfo` |  |
| `.res_schemas` | `ArrayList RM (TypeSchema RM)` |  |
| `.res_by_name` | `HashMapCustom RM U64 U32 (fun self: U64 -> U64. (fun h: U64, v: U64 -> U64. (fun h: U64, v: U64 -> U64. do x0 = (fun T: Type, T, T -> T. /op/mul_wrap (/op/convert T a) (/op/convert T b)) U64 (h bxor v) 11400714819323198485; x1 = x0 bxor x0 bshr 30; x2 = (fun T: Type, T, T -> T. /op/mul_wrap (/op/convert T a) (/op/convert T b)) U64 x1 13787848793156543929; x2 bxor x2 bshr 27) h v) 14695981039346656037 self) (fun a: U64, b: U64 -> Bool. a == b)` |  |
| `.events` | `ArrayList RM EventInfo` |  |
| `.event_schemas` | `ArrayList RM (TypeSchema RM)` |  |
| `.event_by_name` | `HashMapCustom RM U64 U32 (fun self: U64 -> U64. (fun h: U64, v: U64 -> U64. (fun h: U64, v: U64 -> U64. do x0 = (fun T: Type, T, T -> T. /op/mul_wrap (/op/convert T a) (/op/convert T b)) U64 (h bxor v) 11400714819323198485; x1 = x0 bxor x0 bshr 30; x2 = (fun T: Type, T, T -> T. /op/mul_wrap (/op/convert T a) (/op/convert T b)) U64 x1 13787848793156543929; x2 bxor x2 bshr 27) h v) 14695981039346656037 self) (fun a: U64, b: U64 -> Bool. a == b)` |  |
| `.relations` | `ArrayList RM RelationInfo` |  |
| `.rel_by_name` | `HashMapCustom RM U64 U32 (fun self: U64 -> U64. (fun h: U64, v: U64 -> U64. (fun h: U64, v: U64 -> U64. do x0 = (fun T: Type, T, T -> T. /op/mul_wrap (/op/convert T a) (/op/convert T b)) U64 (h bxor v) 11400714819323198485; x1 = x0 bxor x0 bshr 30; x2 = (fun T: Type, T, T -> T. /op/mul_wrap (/op/convert T a) (/op/convert T b)) U64 x1 13787848793156543929; x2 bxor x2 bshr 27) h v) 14695981039346656037 self) (fun a: U64, b: U64 -> Bool. a == b)` |  |
| `.name_bytes` | `ArrayList RM U8` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `TypeRegistry RM` | Empty `TypeRegistry`. |
| `deinit` | `fun $R: Region, self: ptr R (TypeRegistry RM) -> () with [/mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Release all heap buffers and schemas owned by this registry. |
| `nameSlice` | `fun $R: Region, self: ptr R (TypeRegistry RM), off: U32, len: U32 -> ptr RM slice U8 with [/mem/Read R]` | Return the UTF-8 name slice at `(off, len)`. |
| `componentCount` | `fun $R: Region, self: ptr R (TypeRegistry RM) -> U32 with [/mem/Read R]` | Return the number of registered component types. |
| `resourceCount` | `fun $R: Region, self: ptr R (TypeRegistry RM) -> U32 with [/mem/Read R]` | Return the number of registered resource types. |
| `eventCount` | `fun $R: Region, self: ptr R (TypeRegistry RM) -> U32 with [/mem/Read R]` | Return the number of registered event types. |
| `relationCount` | `fun $R: Region, self: ptr R (TypeRegistry RM) -> U32 with [/mem/Read R]` | Return the number of registered relation types. |
| `getComponentInfo` | `fun $R: Region, self: ptr R (TypeRegistry RM), id: ComponentId -> ComponentInfo with [/ctrl/Err, /mem/Read RM, /mem/Read R]` | Return metadata for component `id`. |
| `getComponentSchema` | `fun $R: Region, self: ptr R (TypeRegistry RM), id: ComponentId -> ptr RM (TypeSchema RM) with [/ctrl/Err, /mem/Read R]` | Borrow the `TypeSchema` for component `id`. |
| `getResourceInfo` | `fun $R: Region, self: ptr R (TypeRegistry RM), id: ResourceId -> ResourceInfo with [/ctrl/Err, /mem/Read RM, /mem/Read R]` | Return metadata for resource `id`. |
| `getResourceSchema` | `fun $R: Region, self: ptr R (TypeRegistry RM), id: ResourceId -> ptr RM (TypeSchema RM) with [/ctrl/Err, /mem/Read R]` | Borrow the `TypeSchema` for resource `id`. |
| `getEventInfo` | `fun $R: Region, self: ptr R (TypeRegistry RM), id: EventId -> EventInfo with [/ctrl/Err, /mem/Read RM, /mem/Read R]` | Return metadata for event `id`. |
| `getEventSchema` | `fun $R: Region, self: ptr R (TypeRegistry RM), id: EventId -> ptr RM (TypeSchema RM) with [/ctrl/Err, /mem/Read R]` | Borrow the `TypeSchema` for event `id`. |
| `getRelationInfo` | `fun $R: Region, self: ptr R (TypeRegistry RM), id: RelationId -> RelationInfo with [/ctrl/Err, /mem/Read RM, /mem/Read R]` | Return metadata for relation `id`. |
| `findComponentByName` | `fun $R: Region, self: ptr R (TypeRegistry RM), $RN: Region, name: ptr RN slice U8 -> opt ComponentId with [/mem/Read RM, /mem/Read R, /mem/Read RN]` | Look up a registered component by exact stable name. |
| `findResourceByName` | `fun $R: Region, self: ptr R (TypeRegistry RM), $RN: Region, name: ptr RN slice U8 -> opt ResourceId with [/mem/Read RM, /mem/Read R, /mem/Read RN]` | Look up a registered resource by exact stable name. |
| `findRelationByName` | `fun $R: Region, self: ptr R (TypeRegistry RM), $RN: Region, name: ptr RN slice U8 -> opt Relation with [/mem/Read RM, /mem/Read R, /mem/Read RN]` | Look up a registered relation by exact stable name. |
| `registerComponentWithSchema` | `fun $R: Region, self: ptr R (TypeRegistry RM), schema_in: TypeSchema RM -> ComponentId with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Register a component using a prebuilt `TypeSchema` (takes ownership of `schema`). |
| `replaceComponentSchema` | `fun $R: Region, self: ptr R (TypeRegistry RM), id: ComponentId, schema_in: TypeSchema RM -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Replace an existing component's metadata and `TypeSchema` in place after hot-reload migration. |
| `registerComponentRaw` | `fun $R: Region, self: ptr R (TypeRegistry RM), $RN: Region, name: ptr RN slice U8, layout_hash: U64, size: U32, align: U32 -> ComponentId with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, /mem/Read RN, Alloc RM]` | Register a component from raw layout metadata (used across Wasm/SDK boundaries). |
| `registerComponent` | `fun $R: Region, self: ptr R (TypeRegistry RM), T: Type, $RN: Region, name: ptr RN slice U8 -> Component T with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, /mem/Read RN, Alloc RM]` | Register a portable (wasm32/native invariant) component type `T` with its `/refl` schema. |
| `registerComponentWithDefault` | `fun $R: Region, self: ptr R (TypeRegistry RM), T: Type, $RN: Region, name: ptr RN slice U8, default_val: T -> Component T with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, /mem/Read RN, Alloc RM]` | Register a portable component type `T` while capturing per-field default bytes from `default_val`. |
| `registerHostComponent` | `fun $R: Region, self: ptr R (TypeRegistry RM), T: Type, $RN: Region, name: ptr RN slice U8 -> Component T with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, /mem/Read RN, Alloc RM]` | Escape hatch for host-only components holding target-width pointers or slices. |
| `registerResourceWithSchema` | `fun $R: Region, self: ptr R (TypeRegistry RM), schema_in: TypeSchema RM -> ResourceId with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Register a resource using a prebuilt `TypeSchema` (takes ownership of `schema`). |
| `replaceResourceSchema` | `fun $R: Region, self: ptr R (TypeRegistry RM), id: ResourceId, schema_in: TypeSchema RM -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Replace an existing resource's metadata and `TypeSchema` in place after hot-reload migration. |
| `registerResourceRaw` | `fun $R: Region, self: ptr R (TypeRegistry RM), $RN: Region, name: ptr RN slice U8, layout_hash: U64, size: U32, align: U32 -> ResourceId with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, /mem/Read RN, Alloc RM]` | Register a portable resource from raw layout metadata. |
| `registerResource` | `fun $R: Region, self: ptr R (TypeRegistry RM), T: Type, $RN: Region, name: ptr RN slice U8 -> Resource T with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, /mem/Read RN, Alloc RM]` | Register a portable (slab-backed, serializable) singleton resource type `T`. |
| `registerResourceWithDefault` | `fun $R: Region, self: ptr R (TypeRegistry RM), T: Type, $RN: Region, name: ptr RN slice U8, default_val: T -> Resource T with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, /mem/Read RN, Alloc RM]` | Register a portable singleton resource type `T` while capturing default bytes from `default_val`. |
| `registerHostResource` | `fun $R: Region, self: ptr R (TypeRegistry RM), T: Type, $RN: Region, name: ptr RN slice U8 -> Resource T with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, /mem/Read RN, Alloc RM]` | Register a host-only singleton resource type `T` (stored in `RM`, excluded from pure snapshots). |
| `registerEventWithSchema` | `fun $R: Region, self: ptr R (TypeRegistry RM), schema_in: TypeSchema RM -> EventId with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Register an event using a prebuilt `TypeSchema` (takes ownership of `schema`). |
| `registerEventRaw` | `fun $R: Region, self: ptr R (TypeRegistry RM), $RN: Region, name: ptr RN slice U8, layout_hash: U64, size: U32, align: U32 -> EventId with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, /mem/Read RN, Alloc RM]` | Register an event payload from raw layout metadata. |
| `registerEvent` | `fun $R: Region, self: ptr R (TypeRegistry RM), E: Type, $RN: Region, name: ptr RN slice U8 -> Event E with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, /mem/Read RN, Alloc RM]` | Register a portable (wasm32/native invariant) event payload type `E`. |
| `registerHostEvent` | `fun $R: Region, self: ptr R (TypeRegistry RM), E: Type, $RN: Region, name: ptr RN slice U8 -> Event E with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, /mem/Read RN, Alloc RM]` | Escape hatch for host-only events holding target-width pointers or slices. |
| `registerRelation` | `fun $R: Region, self: ptr R (TypeRegistry RM), $RN: Region, name: ptr RN slice U8, kind: RelationKind -> Relation with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, /mem/Read RN, Alloc RM]` | Register a named entity-to-entity relationship (`.exclusive` or `.multi`). |

### `TypeSchema`

```tess
TypeSchema : fun RM: Region -> Type
```

Runtime schema descriptor derived at compile time via `/refl/*` for a registered ECS type.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.name_off` | `U32` | Byte offset of the stable registered name in `string_pool`. |
| `.name_len` | `U32` | Byte length of the stable registered name. |
| `.type_name_off` | `U32` | Byte offset of `/refl/typeName T` in `string_pool`. |
| `.type_name_len` | `U32` | Byte length of `/refl/typeName T`. |
| `.layout_hash` | `U64` | Canonical `/refl/layoutHash` of the type. |
| `.size` | `U32` | Byte size of the type. |
| `.align` | `U32` | Required byte alignment of the type. |
| `.is_portable` | `Bool` | Whether the type has a target-invariant portable layout. |
| `.is_tag` | `Bool` | Whether the type is zero-sized (tag component). |
| `.is_bitpacked` | `Bool` | Whether the underlying struct is `/attr/bitpacked`. |
| `.has_default_instance` | `Bool` | Whether full default instance bytes were captured in `default_pool`. |
| `.default_instance_off` | `U32` | Byte offset of the full default instance bytes in `default_pool`. |
| `.default_instance_len` | `U32` | Byte length of the full default instance bytes. |
| `.fields` | `ArrayList RM FieldSchema` | Reflected field descriptors in declaration order. |
| `.string_pool` | `ArrayList RM U8` | Concatenated UTF-8 string pool for names and type names. |
| `.default_pool` | `ArrayList RM U8` | Concatenated default value byte pool for the struct and its fields. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $R: Region, self: ptr R (TypeSchema RM) -> () with [/mem/Read R, /mem/Write R, Alloc RM]` | Release all heap buffers owned by this schema. |
| `fromType` | `fun T: Type, $Rn: Region, stable_name: ptr Rn slice U8 -> TypeSchema RM with [/ctrl/Err, /mem/Read RM, /mem/Read Rn, /mem/Write RM, Alloc RM]` | Construct a `TypeSchema` from compile-time `/refl/*` metadata for type `T`. |
| `fromTypeWithDefault` | `fun T: Type, $Rn: Region, stable_name: ptr Rn slice U8, default_val: T -> TypeSchema RM with [/ctrl/Err, /mem/Read RM, /mem/Read Rn, /mem/Write RM, Alloc RM]` | Construct a `TypeSchema` for `T` and capture exact per-field default bytes from `default_val` (e.g. `T{}` / `T{ .../refl/defaults }`). |
| `fromRaw` | `fun $Rn: Region, stable_name: ptr Rn slice U8, layout_hash: U64, size: U32, align: U32 -> TypeSchema RM with [/ctrl/Err, /mem/Read RM, /mem/Read Rn, /mem/Write RM, Alloc RM]` | Construct a minimal raw schema (0 fields) for dynamic or guest-registered types. |
| `clone` | `fun $R: Region, self: ptr R (TypeSchema RM) -> TypeSchema RM with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, Alloc RM]` | Deep-copy this schema into a fresh `TypeSchema RM`. |
| `name` | `fun $R: Region, self: ptr R (TypeSchema RM) -> ptr RM slice U8 with [/mem/Read R]` | Return the stable registered name of this schema. |
| `typeName` | `fun $R: Region, self: ptr R (TypeSchema RM) -> ptr RM slice U8 with [/mem/Read R]` | Return the reflected `/refl/typeName` string of this schema. |
| `fieldCount` | `fun $R: Region, self: ptr R (TypeSchema RM) -> USize with [/mem/Read R]` | Return the number of reflected fields. |
| `fieldAt` | `fun $R: Region, self: ptr R (TypeSchema RM), idx: USize -> FieldSchema with [/ctrl/Err, /mem/Read RM, /mem/Read R]` | Return field descriptor `idx`. |
| `fieldName` | `fun $R: Region, self: ptr R (TypeSchema RM), f: FieldSchema -> ptr RM slice U8 with [/mem/Read R]` | Return the UTF-8 name of field `f`. |
| `fieldTypeName` | `fun $R: Region, self: ptr R (TypeSchema RM), f: FieldSchema -> ptr RM slice U8 with [/mem/Read R]` | Return the reflected type name of field `f`. |
| `fieldDefaultBytes` | `fun $R: Region, self: ptr R (TypeSchema RM), f: FieldSchema -> ptr RM slice U8 with [/mem/Read R]` | Return the captured default byte slice for field `f` (empty if not captured). |
| `defaultInstanceBytes` | `fun $R: Region, self: ptr R (TypeSchema RM) -> ptr RM slice U8 with [/mem/Read R]` | Return the captured default bytes for the whole struct (empty if not captured). |
| `findFieldByName` | `fun $R: Region, self: ptr R (TypeSchema RM), $Rt: Region, target: ptr Rt slice U8 -> opt FieldSchema with [/mem/Read RM, /mem/Read R, /mem/Read Rt]` | Find a field descriptor by exact UTF-8 field name. |
| `encodeBinary` | `fun $R: Region, self: ptr R (TypeSchema RM), $Ro: Region, out: ptr Ro (ArrayList RM U8) -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Read Ro, Alloc RM, /mem/Write Ro]` | Encode this `TypeSchema` in canonical little-endian binary format onto `out`. |
| `decodeBinary` | `fun $R: Region, src: ptr R slice U8, $Rp: Region, pos: ptr Rp USize -> TypeSchema RM with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Read Rp, Alloc RM, /mem/Write Rp]` | Decode a `TypeSchema` from `src` starting at `pos.*`, advancing `pos.*`. |

### `TypedHandlerFn`

```tess
TypedHandlerFn : fun RM: Region, RSlab: Region, CompT: Type, EvT: Type -> Type
```

Shorthand typed component handler pointer specialized for `EventContext RM RSlab`.

### `WindowHandle`

```tess
WindowHandle = WindowHandle
```

Component representing an active OS or web canvas window in the Host Meta-World.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.window_id` | `U32` | Logical window identifier. |
| `.width` | `U32` | Window width in pixels. |
| `.height` | `U32` | Window height in pixels. |
| `.is_primary` | `Bool` | Whether this is the primary application window. |
| `.is_open` | `Bool` | Whether the window is currently open. |
| `.native_handle` | `U64` | Opaque host handle token (`0` on headless/web). |

### `WirePropagation`

```tess
WirePropagation = WirePropagation
```

Fixed-width 48-byte portable propagation wire descriptor passed across `grout.events`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.kind` | `U32` | Encoded `PropagationKind` discriminant (`0`..`3`). |
| `.include_self` | `U32` | Non-zero when the target entity itself is included in propagation. |
| `.max_depth` | `U32` | Maximum relation traversal depth. |
| `.n_rels` | `U32` | Number of valid relation IDs in `rels`. |
| `.rels` | `array 8 U32` | Fixed array of up to 8 relation IDs traversed during propagation. |

### `World`

```tess
World : fun RM: Region, RSlab: Region -> Type
```

Multi-world archetypal SoA ECS container parameterized over metadata region `RM` and slab region `RSlab`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.state` | `opt ptr RM struct { .world_id: WorldId, .slab: ptr RM (SlabAllocator RM RSlab), .owns_slab: Bool, .registry: TypeRegistry RM, .entities: EntityAllocator RM, .archetypes: ArchetypeStore RM RSlab, .relations: RelationStore RM, .resources: ResourceStore RM RSlab, .bus: EventBus RM RSlab, .commands: CommandQueue RM }` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `EventCtx` | `EventContext @0.0 @0.1` |  |
| `ErasedHandlerFn` | `ptr 'Constant (fun ptr @1.0 (EventContext @1.0 @1.1), EntityId, opt ptr @1.1 Opaque, ptr @1.0 Opaque, U64 -> EventResult with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read @1.0, /mem/Write @1.0, /mem/Read @1.1, /mem/Write @1.1])` |  |
| `SlabType` | `SlabAllocator @0.0 @0.1` |  |
| `init` | `fun () -> World RM RSlab with [/ctrl/Err, /mem/Read RM, /mem/Write RM, Alloc RM]` | Create a standalone `World` with default `WorldId.sim_first` and an owned 64 KiB slab. |
| `initWithId` | `fun world_id: WorldId -> World RM RSlab with [/ctrl/Err, /mem/Read RM, /mem/Write RM, Alloc RM]` | Create a standalone `World` with an explicit `world_id` and an owned 64 KiB slab. |
| `initWithCapacity` | `fun world_id: WorldId, initial_bytes: U32 -> World RM RSlab with [/ctrl/Err, /mem/Read RM, /mem/Write RM, Alloc RM]` | Create a standalone `World` with an owned growable `RSlab` slab of `initial_bytes`. |
| `initWithBuffer` | `fun world_id: WorldId, buf: ptr RSlab slice U8 -> World RM RSlab with [/ctrl/Err, /mem/Read RM, /mem/Write RM, Alloc RM]` | Create a `World` backed by an external `RSlab` linear memory slice. |
| `initWithSharedSlab` | `fun world_id: WorldId, slab_ptr: ptr RM (SlabAllocator RM RSlab) -> World RM RSlab with [/ctrl/Err, /mem/Read RM, /mem/Write RM, Alloc RM]` | Create a `World` sharing an externally managed `SlabAllocator RM RSlab` isolated by `world_id`. |
| `deinit` | `fun $R: Region, self: ptr R (World RM RSlab) -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Write R, Alloc RM]` | Release all world state and free every slab allocation owned by this world. |
| `statePtr` | `fun $R: Region, self: ptr R (World RM RSlab) -> ptr RM struct { .world_id: WorldId, .slab: ptr RM (SlabAllocator RM RSlab), .owns_slab: Bool, .registry: TypeRegistry RM, .entities: EntityAllocator RM, .archetypes: ArchetypeStore RM RSlab, .relations: RelationStore RM, .resources: ResourceStore RM RSlab, .bus: EventBus RM RSlab, .commands: CommandQueue RM } with [/ctrl/Err, /mem/Read R]` | Borrow the internal `State` pointer, failing if uninitialized or deinited. |
| `worldId` | `fun $R: Region, self: ptr R (World RM RSlab) -> WorldId with [/ctrl/Err, /mem/Read RM, /mem/Read R]` | Return this world's unique `WorldId`. |
| `slabPtr` | `fun $R: Region, self: ptr R (World RM RSlab) -> ptr RM (SlabAllocator RM RSlab) with [/ctrl/Err, /mem/Read RM, /mem/Read R]` | Borrow the underlying `SlabAllocator RM RSlab` pointer. |
| `registryPtr` | `fun $R: Region, self: ptr R (World RM RSlab) -> ptr RM (TypeRegistry RM) with [/ctrl/Err, /mem/Read R]` | Borrow the underlying `TypeRegistry RM` pointer. |
| `slabBase` | `fun $R: Region, self: ptr R (World RM RSlab) -> opt ptr RSlab buffer U8 with [/ctrl/Err, /mem/Read RM, /mem/Read R]` | Return the current `RSlab` linear memory base pointer. |
| `syncExternalBuffer` | `fun $R: Region, self: ptr R (World RM RSlab), buf: ptr RSlab slice U8 -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, Alloc RM]` | Synchronize an external `RSlab` buffer after host linear memory growth. |
| `registerComponent` | `fun $R: Region, self: ptr R (World RM RSlab), T: Type, $RN: Region, name: ptr RN slice U8 -> Component T with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Read RN, Alloc RM]` | Register a portable component type `T` with comptime `/refl` schema metadata. |
| `registerComponentWithDefault` | `fun $R: Region, self: ptr R (World RM RSlab), T: Type, $RN: Region, name: ptr RN slice U8, default_val: T -> Component T with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Read RN, Alloc RM]` | Register a portable component type `T` while capturing `/refl/defaults` bytes from `default_val`. |
| `registerHostComponent` | `fun $R: Region, self: ptr R (World RM RSlab), T: Type, $RN: Region, name: ptr RN slice U8 -> Component T with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Read RN, Alloc RM]` | Register a host-only component type `T` (excluded from pure snapshots). |
| `registerComponentRaw` | `fun $R: Region, self: ptr R (World RM RSlab), $RN: Region, name: ptr RN slice U8, layout_hash: U64, size: U32, align: U32 -> IdU32 'Component with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Read RN, Alloc RM]` | Register a component from raw layout metadata. |
| `registerResource` | `fun $R: Region, self: ptr R (World RM RSlab), T: Type, $RN: Region, name: ptr RN slice U8 -> Resource T with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Read RN, Alloc RM]` | Register a portable (slab-backed, serializable) singleton resource type `T`. |
| `registerResourceWithDefault` | `fun $R: Region, self: ptr R (World RM RSlab), T: Type, $RN: Region, name: ptr RN slice U8, default_val: T -> Resource T with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Read RN, Alloc RM]` | Register a portable singleton resource type `T` while capturing default bytes from `default_val`. |
| `registerHostResource` | `fun $R: Region, self: ptr R (World RM RSlab), T: Type, $RN: Region, name: ptr RN slice U8 -> Resource T with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Read RN, Alloc RM]` | Register a host-only singleton resource type `T` (stored in `RM`, skipped in pure snapshots). |
| `registerResourceRaw` | `fun $R: Region, self: ptr R (World RM RSlab), $RN: Region, name: ptr RN slice U8, layout_hash: U64, size: U32, align: U32 -> IdU32 'Resource with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Read RN, Alloc RM]` | Register a portable resource from raw layout metadata. |
| `registerEvent` | `fun $R: Region, self: ptr R (World RM RSlab), E: Type, $RN: Region, name: ptr RN slice U8 -> Event E with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Read RN, Alloc RM]` | Register a portable event payload type `E`. |
| `registerHostEvent` | `fun $R: Region, self: ptr R (World RM RSlab), E: Type, $RN: Region, name: ptr RN slice U8 -> Event E with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Read RN, Alloc RM]` | Register a host-only event payload type `E`. |
| `registerEventRaw` | `fun $R: Region, self: ptr R (World RM RSlab), $RN: Region, name: ptr RN slice U8, layout_hash: U64, size: U32, align: U32 -> IdU32 'Event with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Read RN, Alloc RM]` | Register an event payload from raw layout metadata. |
| `registerRelation` | `fun $R: Region, self: ptr R (World RM RSlab), $RN: Region, name: ptr RN slice U8, kind: RelationKind -> Relation with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Read RN, Alloc RM]` | Register a named entity-to-entity relationship. |
| `componentSchema` | `fun $R: Region, self: ptr R (World RM RSlab), $T: Type, comp: Component T -> ptr RM (TypeSchema RM) with [/ctrl/Err, /mem/Read RM, /mem/Read R]` | Borrow the reflected `TypeSchema` for component `comp`. |
| `resourceSchema` | `fun $R: Region, self: ptr R (World RM RSlab), $T: Type, res: Resource T -> ptr RM (TypeSchema RM) with [/ctrl/Err, /mem/Read RM, /mem/Read R]` | Borrow the reflected `TypeSchema` for resource `res`. |
| `insertResource` | `fun $R: Region, self: ptr R (World RM RSlab), $T: Type, res: Resource T, value: T -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Read RSlab, /mem/Write RM, Alloc RM, /mem/Write RSlab]` | Insert or overwrite a portable singleton resource `res` in `RSlab`. |
| `insertResourceRaw` | `fun $R: Region, self: ptr R (World RM RSlab), res_id: ResourceId, $RB: Region, bytes: ptr RB slice U8 -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Read RSlab, /mem/Write RM, /mem/Read RB, Alloc RM, /mem/Write RSlab]` | Insert or overwrite a portable singleton resource from raw bytes in `RSlab`. |
| `insertHostResource` | `fun $R: Region, self: ptr R (World RM RSlab), $T: Type, res: Resource T, value: T -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, Alloc RM]` | Insert or overwrite a host-only singleton resource `res` in `RM`. |
| `getResource` | `fun $R: Region, self: ptr R (World RM RSlab), $T: Type, res: Resource T -> opt ptr RSlab T with [/ctrl/Err, /mem/Read RM, /mem/Read R]` | Borrow a typed pointer in `RSlab` to a live portable singleton resource. |
| `getHostResource` | `fun $R: Region, self: ptr R (World RM RSlab), $T: Type, res: Resource T -> opt ptr RM T with [/ctrl/Err, /mem/Read RM, /mem/Read R]` | Borrow a typed pointer in `RM` to a live host-only singleton resource. |
| `readResourceRaw` | `fun $R: Region, self: ptr R (World RM RSlab), res_id: ResourceId -> opt ptr RSlab slice U8 with [/ctrl/Err, /mem/Read RM, /mem/Read R]` | Borrow raw bytes in `RSlab` of a live portable singleton resource. |
| `getResourceOffset` | `fun $R: Region, self: ptr R (World RM RSlab), res_id: ResourceId -> U32 with [/ctrl/Err, /mem/Read RM, /mem/Read R]` | Return the 32-bit slab offset of a live portable resource (`0` if absent or ZST). |
| `hasResource` | `fun $R: Region, self: ptr R (World RM RSlab), $T: Type, res: Resource T -> Bool with [/ctrl/Err, /mem/Read RM, /mem/Read R]` | Return `true` when resource `res` is currently inserted. |
| `hasResourceId` | `fun $R: Region, self: ptr R (World RM RSlab), res_id: ResourceId -> Bool with [/ctrl/Err, /mem/Read RM, /mem/Read R]` | Return `true` when raw resource `res_id` is currently inserted. |
| `removeResource` | `fun $R: Region, self: ptr R (World RM RSlab), $T: Type, res: Resource T -> Bool with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, Alloc RM]` | Remove singleton resource `res`, returning `true` if it was present. |
| `removeResourceId` | `fun $R: Region, self: ptr R (World RM RSlab), res_id: ResourceId -> Bool with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, Alloc RM]` | Remove singleton resource `res_id`, returning `true` if it was present. |
| `resourceCount` | `fun $R: Region, self: ptr R (World RM RSlab) -> U32 with [/ctrl/Err, /mem/Read RM, /mem/Read R]` | Return the number of currently present singleton resources. |
| `spawn` | `fun $R: Region, self: ptr R (World RM RSlab) -> EntityId with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, Alloc RM]` | Reserve a fresh `EntityId` and stage its deferred spawn. |
| `despawn` | `fun $R: Region, self: ptr R (World RM RSlab), e: EntityId -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, Alloc RM]` | Stage despawning entity `e`. |
| `add` | `fun $R: Region, self: ptr R (World RM RSlab), e: EntityId, $T: Type, comp: Component T, value: T -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, Alloc RM]` | Stage adding or upserting component `comp` on entity `e`. |
| `addTag` | `fun $R: Region, self: ptr R (World RM RSlab), e: EntityId, $T: Type, comp: Component T -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, Alloc RM]` | Stage attaching a zero-sized tag component `comp` on entity `e`. |
| `remove` | `fun $R: Region, self: ptr R (World RM RSlab), e: EntityId, $T: Type, comp: Component T -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, Alloc RM]` | Stage removing component `comp` from entity `e`. |
| `addRaw` | `fun $R: Region, self: ptr R (World RM RSlab), e: EntityId, comp_id: ComponentId, $RB: Region, bytes: ptr RB slice U8 -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, Alloc RM, /mem/Read RB]` | Stage adding raw component bytes for `comp_id` on entity `e`. |
| `removeRaw` | `fun $R: Region, self: ptr R (World RM RSlab), e: EntityId, comp_id: ComponentId -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, Alloc RM]` | Stage removing raw `comp_id` from entity `e`. |
| `link` | `fun $R: Region, self: ptr R (World RM RSlab), src: EntityId, rel: Relation, dst: EntityId -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, Alloc RM]` | Stage linking directed relationship edge `src --rel--> dst`. |
| `unlink` | `fun $R: Region, self: ptr R (World RM RSlab), src: EntityId, rel: Relation, dst: EntityId -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, Alloc RM]` | Stage unlinking directed relationship edge `src --rel--> dst`. |
| `unlinkAll` | `fun $R: Region, self: ptr R (World RM RSlab), src: EntityId, rel: Relation -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, Alloc RM]` | Stage removing all outgoing edges `(src, rel, *)`. |
| `flush` | `fun $R: Region, self: ptr R (World RM RSlab) -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Read RSlab, /mem/Write RM, Alloc RM, /mem/Write RSlab]` | Apply all queued structural mutations atomically in strict FIFO order. |
| `despawnImmediate` | `fun $R: Region, self: ptr R (World RM RSlab), e: EntityId -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Read RSlab, /mem/Write RM, Alloc RM, /mem/Write RSlab]` | Immediately despawn an alive entity (used internally by transfer helpers). |
| `isAlive` | `fun $R: Region, self: ptr R (World RM RSlab), e: EntityId -> Bool with [/ctrl/Err, /mem/Read RM, /mem/Read R]` | Return `true` when `e` is currently alive. |
| `isPending` | `fun $R: Region, self: ptr R (World RM RSlab), e: EntityId -> Bool with [/ctrl/Err, /mem/Read RM, /mem/Read R]` | Return `true` when `e` is reserved and awaiting `flush ()`. |
| `entityCount` | `fun $R: Region, self: ptr R (World RM RSlab) -> U32 with [/ctrl/Err, /mem/Read RM, /mem/Read R]` | Return the number of currently alive entities. |
| `archetypeCount` | `fun $R: Region, self: ptr R (World RM RSlab) -> U32 with [/ctrl/Err, /mem/Read RM, /mem/Read R]` | Return the number of stored archetypes (including the empty archetype). |
| `eventBus` | `fun $R: Region, self: ptr R (World RM RSlab) -> ptr RM (EventBus RM RSlab) with [/ctrl/Err, /mem/Read R]` | Borrow the event bus pointer. |
| `archetypesPtr` | `fun $R: Region, self: ptr R (World RM RSlab) -> ptr RM (ArchetypeStore RM RSlab) with [/ctrl/Err, /mem/Read R]` | Borrow the archetype store pointer. |
| `resourcesPtr` | `fun $R: Region, self: ptr R (World RM RSlab) -> ptr RM (ResourceStore RM RSlab) with [/ctrl/Err, /mem/Read R]` | Borrow the singleton resource store pointer. |
| `getCompOffset` | `fun $R: Region, self: ptr R (World RM RSlab), e: EntityId, comp_id: ComponentId -> U32 with [/ctrl/Err, /mem/Read RM, /mem/Read R]` | Return the 32-bit slab byte offset of `comp_id` on entity `e` (`0` if absent or tag). |
| `hasCompId` | `fun $R: Region, self: ptr R (World RM RSlab), e: EntityId, comp_id: ComponentId -> Bool with [/ctrl/Err, /mem/Read RM, /mem/Read R]` | Return `true` when `e` is alive and has raw `comp_id`. |
| `readCompRaw` | `fun $R: Region, self: ptr R (World RM RSlab), e: EntityId, comp_id: ComponentId, $Ro: Region, out_buf: ptr Ro slice U8 -> U32 with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Read RSlab, /mem/Write Ro]` | Read raw component bytes for `comp_id` on entity `e` into `out_buf`, returning bytes copied. |
| `writeCompRaw` | `fun $R: Region, self: ptr R (World RM RSlab), e: EntityId, comp_id: ComponentId, $Rd: Region, data: ptr Rd slice U8 -> Bool with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RSlab, /mem/Read Rd]` | Overwrite an existing component `comp_id` on an alive entity in place, returning `true` on success. |
| `get` | `fun $R: Region, self: ptr R (World RM RSlab), e: EntityId, $T: Type, comp: Component T -> opt ptr RSlab T with [/ctrl/Err, /mem/Read RM, /mem/Read R]` | Borrow a zero-copy typed component pointer in `RSlab` for an alive entity. |
| `has` | `fun $R: Region, self: ptr R (World RM RSlab), e: EntityId, $T: Type, comp: Component T -> Bool with [/ctrl/Err, /mem/Read RM, /mem/Read R]` | Return `true` when `e` is alive and has component `comp`. |
| `targetsOf` | `fun $R: Region, self: ptr R (World RM RSlab), src: EntityId, rel: Relation -> ptr RM slice EntityId with [/ctrl/Err, /mem/Read RM, /mem/Read R]` | Return all outgoing targets of `(src, rel)`. |
| `targetOf` | `fun $R: Region, self: ptr R (World RM RSlab), src: EntityId, rel: Relation -> opt EntityId with [/ctrl/Err, /mem/Read RM, /mem/Read R]` | Return the exclusive or first target of `(src, rel)`. |
| `sourcesOf` | `fun $R: Region, self: ptr R (World RM RSlab), dst: EntityId, rel: Relation -> ptr RM slice EntityId with [/ctrl/Err, /mem/Read RM, /mem/Read R]` | Return all incoming sources targeting `(dst, rel)`. |
| `hasEdge` | `fun $R: Region, self: ptr R (World RM RSlab), src: EntityId, rel: Relation, dst: EntityId -> Bool with [/ctrl/Err, /mem/Read RM, /mem/Read R]` | Return `true` when directed edge `src --rel--> dst` exists. |
| `onEvent` | `fun $R: Region, self: ptr R (World RM RSlab), $CompT: Type, comp: Component CompT, $EvT: Type, ev: Event EvT, priority: I32, handler: ptr 'Constant (fun ptr RM (EventContext RM RSlab), EntityId, ptr RSlab CompT, ptr RM EvT -> EventResult with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read RM, /mem/Write RM, /mem/Read RSlab, /mem/Write RSlab]) -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, Alloc RM]` | Register a typed synchronous event handler on component `comp`. |
| `onTagEvent` | `fun $R: Region, self: ptr R (World RM RSlab), $CompT: Type, comp: Component CompT, $EvT: Type, ev: Event EvT, priority: I32, handler: ptr 'Constant (fun ptr RM (EventContext RM RSlab), EntityId, ptr RM EvT -> EventResult with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read RM, /mem/Write RM, /mem/Read RSlab, /mem/Write RSlab]) -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, Alloc RM]` | Register a typed synchronous event handler on zero-sized tag component `comp`. |
| `onEventRaw` | `fun $R: Region, self: ptr R (World RM RSlab), comp_id: ComponentId, event_id: EventId, priority: I32, func: ptr 'Constant (fun ptr RM (EventContext RM RSlab), EntityId, opt ptr RSlab Opaque, ptr RM Opaque, U64 -> EventResult with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read RM, /mem/Read RSlab, /mem/Write RM, /mem/Write RSlab]), user_data: U64 -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, Alloc RM]` | Register an erased event handler (`owner_id = 0`). |
| `onEventRawOwned` | `fun $R: Region, self: ptr R (World RM RSlab), comp_id: ComponentId, event_id: EventId, priority: I32, func: ptr 'Constant (fun ptr RM (EventContext RM RSlab), EntityId, opt ptr RSlab Opaque, ptr RM Opaque, U64 -> EventResult with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read RM, /mem/Read RSlab, /mem/Write RM, /mem/Write RSlab]), user_data: U64, owner_id: U32 -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, Alloc RM]` | Register an erased event handler tagged with `owner_id`. |
| `onGlobalEvent` | `fun $R: Region, self: ptr R (World RM RSlab), $EvT: Type, ev: Event EvT, priority: I32, handler: ptr 'Constant (fun ptr RM (EventContext RM RSlab), ptr RM EvT -> EventResult with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read RM, /mem/Write RM, /mem/Read RSlab, /mem/Write RSlab]) -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, Alloc RM]` | Register a typed synchronous global (world-level) event handler. |
| `onGlobalEventRaw` | `fun $R: Region, self: ptr R (World RM RSlab), event_id: EventId, priority: I32, func: ptr 'Constant (fun ptr RM (EventContext RM RSlab), EntityId, opt ptr RSlab Opaque, ptr RM Opaque, U64 -> EventResult with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read RM, /mem/Read RSlab, /mem/Write RM, /mem/Write RSlab]), user_data: U64 -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, Alloc RM]` | Register an erased global event handler (`owner_id = 0`). |
| `onGlobalEventRawOwned` | `fun $R: Region, self: ptr R (World RM RSlab), event_id: EventId, priority: I32, func: ptr 'Constant (fun ptr RM (EventContext RM RSlab), EntityId, opt ptr RSlab Opaque, ptr RM Opaque, U64 -> EventResult with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read RM, /mem/Read RSlab, /mem/Write RM, /mem/Write RSlab]), user_data: U64, owner_id: U32 -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, Alloc RM]` | Register an erased global event handler tagged with `owner_id`. |
| `removeHandlersByOwner` | `fun $R: Region, self: ptr R (World RM RSlab), owner_id: U32 -> U32 with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM]` | Deactivate all event handlers belonging to `owner_id`. |
| `fireRaw` | `fun $R: Region, self: ptr R (World RM RSlab), ev_id: EventId, target: EntityId, $RP: Region, payload_bytes: ptr RP slice U8, prop: Propagation -> EventResult with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read RM, /mem/Read R, /mem/Read RSlab, /mem/Write RM, Alloc RM, /mem/Write RSlab, /mem/Read RP, /mem/Write RP]` | Fire a raw event synchronously on `target` with propagation `prop`, mutating `payload_bytes` in place. |
| `fire` | `fun $R: Region, self: ptr R (World RM RSlab), $E: Type, ev: Event E, target: EntityId, $RP: Region, payload: ptr RP E, prop: Propagation -> EventResult with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read RM, /mem/Read R, /mem/Read RSlab, /mem/Write RM, Alloc RM, /mem/Write RSlab, /mem/Read RP, /mem/Write RP]` | Fire a typed event synchronously on `target` with propagation `prop`, mutating `payload` in place. |
| `fireGlobalRaw` | `fun $R: Region, self: ptr R (World RM RSlab), ev_id: EventId, $RP: Region, payload_bytes: ptr RP slice U8 -> EventResult with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read RM, /mem/Read R, /mem/Read RSlab, /mem/Write RM, /mem/Read RP, Alloc RM, /mem/Write RSlab, /mem/Write RP]` | Fire a raw world-level (global) event synchronously, mutating `payload_bytes` in place. |
| `fireGlobal` | `fun $R: Region, self: ptr R (World RM RSlab), $E: Type, ev: Event E, $RP: Region, payload: ptr RP E -> EventResult with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read RM, /mem/Read R, /mem/Read RSlab, /mem/Write RM, Alloc RM, /mem/Write RSlab, /mem/Read RP, /mem/Write RP]` | Fire a typed world-level (global) event synchronously, mutating `payload` in place. |
| `sendRaw` | `fun $R: Region, self: ptr R (World RM RSlab), ev_id: EventId, $Rp: Region, payload: ptr Rp slice U8 -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, /mem/Read Rp, Alloc RM]` | Enqueue raw event bytes onto the double-buffered channel for `ev_id`. |
| `send` | `fun $R: Region, self: ptr R (World RM RSlab), $E: Type, ev: Event E, value: E -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM, Alloc RM]` | Enqueue a typed event value onto the double-buffered channel for `ev`. |
| `readEventCount` | `fun $R: Region, self: ptr R (World RM RSlab), ev_id: EventId, since_seq: U64 -> U32 with [/ctrl/Err, /mem/Read RM, /mem/Read R]` | Return the number of unread queued events for `ev_id` with `seq >= since_seq`. |
| `readEventAt` | `fun $R: Region, self: ptr R (World RM RSlab), ev_id: EventId, since_seq: U64, idx: U32, $Ro: Region, out_buf: ptr Ro slice U8 -> U64 with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write Ro]` | Copy the `idx`-th unread queued event (`seq >= since_seq`) into `out_buf`, returning `seq + 1` or `0`. |
| `readEvents` | `fun $R: Region, self: ptr R (World RM RSlab), $E: Type, ev: Event E, $Rc: Region, cursor: ptr Rc EventCursor, $Rest: Row, body: (fun E -> () with [...Rest]) -> U32 with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Read Rc, /mem/Write Rc, ...Rest]` | Iterate all unread queued events for `ev` starting at `cursor`, advancing `cursor` automatically. |
| `clearEventQueue` | `fun $R: Region, self: ptr R (World RM RSlab), ev_id: EventId -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM]` | Clear both buffers of the queued event channel for `ev_id`. |
| `swapEventQueues` | `fun $R: Region, self: ptr R (World RM RSlab) -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Write RM]` | Advance the double-buffer frame boundary for all queued event channels. |
| `queryFiltered` | `fun $R: Region, self: ptr R (World RM RSlab), filter: QueryFilter, $Rest: Row, body: (fun ptr RSlab slice EntityId -> () with [...Rest]) -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, ...Rest]` | Iterate all non-empty archetypes matching `filter`, yielding dense `entities` slices. |
| `query1` | `fun $R: Region, self: ptr R (World RM RSlab), $T0: Type, c0: Component T0, $Rest: Row, body: (fun ptr RSlab slice EntityId, ptr RSlab slice T0 -> () with [...Rest]) -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, ...Rest]` | Iterate all non-empty archetypes containing `c0`. |
| `query1Filtered` | `fun $R: Region, self: ptr R (World RM RSlab), $T0: Type, c0: Component T0, filter: QueryFilter, $Rest: Row, body: (fun ptr RSlab slice EntityId, ptr RSlab slice T0 -> () with [...Rest]) -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, ...Rest]` | Iterate all non-empty archetypes containing `c0` and matching `filter`. |
| `query2` | `fun $R: Region, self: ptr R (World RM RSlab), $T0: Type, c0: Component T0, $T1: Type, c1: Component T1, $Rest: Row, body: (fun ptr RSlab slice EntityId, ptr RSlab slice T0, ptr RSlab slice T1 -> () with [...Rest]) -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, ...Rest]` | Iterate all non-empty archetypes containing `(c0, c1)`. |
| `query2Filtered` | `fun $R: Region, self: ptr R (World RM RSlab), $T0: Type, c0: Component T0, $T1: Type, c1: Component T1, filter: QueryFilter, $Rest: Row, body: (fun ptr RSlab slice EntityId, ptr RSlab slice T0, ptr RSlab slice T1 -> () with [...Rest]) -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, ...Rest]` | Iterate all non-empty archetypes containing `(c0, c1)` and matching `filter`. |
| `query3` | `fun $R: Region, self: ptr R (World RM RSlab), $T0: Type, c0: Component T0, $T1: Type, c1: Component T1, $T2: Type, c2: Component T2, $Rest: Row, body: (fun ptr RSlab slice EntityId, ptr RSlab slice T0, ptr RSlab slice T1, ptr RSlab slice T2 -> () with [...Rest]) -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, ...Rest]` | Iterate all non-empty archetypes containing `(c0, c1, c2)`. |
| `query3Filtered` | `fun $R: Region, self: ptr R (World RM RSlab), $T0: Type, c0: Component T0, $T1: Type, c1: Component T1, $T2: Type, c2: Component T2, filter: QueryFilter, $Rest: Row, body: (fun ptr RSlab slice EntityId, ptr RSlab slice T0, ptr RSlab slice T1, ptr RSlab slice T2 -> () with [...Rest]) -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, ...Rest]` | Iterate all non-empty archetypes containing `(c0, c1, c2)` and matching `filter`. |
| `query4` | `fun $R: Region, self: ptr R (World RM RSlab), $T0: Type, c0: Component T0, $T1: Type, c1: Component T1, $T2: Type, c2: Component T2, $T3: Type, c3: Component T3, $Rest: Row, body: (fun ptr RSlab slice EntityId, ptr RSlab slice T0, ptr RSlab slice T1, ptr RSlab slice T2, ptr RSlab slice T3 -> () with [...Rest]) -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, ...Rest]` | Iterate all non-empty archetypes containing `(c0, c1, c2, c3)`. |
| `query4Filtered` | `fun $R: Region, self: ptr R (World RM RSlab), $T0: Type, c0: Component T0, $T1: Type, c1: Component T1, $T2: Type, c2: Component T2, $T3: Type, c3: Component T3, filter: QueryFilter, $Rest: Row, body: (fun ptr RSlab slice EntityId, ptr RSlab slice T0, ptr RSlab slice T1, ptr RSlab slice T2, ptr RSlab slice T3 -> () with [...Rest]) -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, ...Rest]` | Iterate all non-empty archetypes containing `(c0, c1, c2, c3)` and matching `filter`. |
| `serializeWorld` | `fun $R: Region, self: ptr R (World RM RSlab), $Ro: Region, out: ptr Ro (ArrayList RM U8) -> () with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Read RSlab, /mem/Write RM, /mem/Read Ro, Alloc RM, /mem/Write Ro]` | Serialize this world's portable components, resources, entities, and relations into `out`. |
| `deserializeWorld` | `fun $R: Region, self: ptr R (World RM RSlab), $RB: Region, bytes: ptr RB slice U8, $RMap: Region, remap_out: ptr RMap (HashMapCustom RM EntityId EntityId ((Hash EntityId).hash) ((Hash EntityId).eql)) -> SnapshotHeader with [/ctrl/Err, /mem/Read RM, /mem/Read R, /mem/Read RSlab, /mem/Write RM, /mem/Read RB, Alloc RM, /mem/Write RSlab, /mem/Read RMap, /mem/Write RMap]` | Deserialize a `"KITWORLD"` binary snapshot into this world, recording `old -> new` entity remappings. |

### `WorldId`

```tess
WorldId = newtype U32
```

Unique 32-bit identifier distinguishing concurrent worlds sharing a slab allocator.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `invalid` | `WorldId` | Sentinel invalid world identifier (`0`). |
| `meta_world` | `WorldId` | Reserved identifier for the Host/App Meta-World (`1`). |
| `sim_first` | `WorldId` | First identifier reserved for user Simulation Worlds (`2`). |
| `raw` | `fun self: WorldId -> U32` | Return the underlying 32-bit integer value. |
| `isValid` | `fun self: WorldId -> Bool` | Return `true` when this world identifier is non-zero. |

## Constants

### `EcsMem`

```tess
EcsMem : Region
```

Shared persistent ECS linear-memory region:
- On `--target=wasm32`, imports host linear memory `("grout", "ecs")`.
- On `--target=native`, aliases the host's ECS slab backing buffer via `GroutEcsSlab.slabBaseAddr`.

### `default_initial_bytes`

```tess
default_initial_bytes : U32
```

Default initial backing slab capacity in bytes (64 KiB).

### `guard_prefix_bytes`

```tess
guard_prefix_bytes : U32
```

Reserved prefix bytes (`0..15`) so offset `0` is always the sentinel for unallocated/ZST blocks.

### `priority_early`

```tess
priority_early : I32
```

Early standard event handler priority (`-100`).

### `priority_first`

```tess
priority_first : I32
```

Earliest standard event handler priority (`-1000`).

### `priority_last`

```tess
priority_last : I32
```

Latest standard event handler priority (`1000`).

### `priority_late`

```tess
priority_late : I32
```

Late standard event handler priority (`100`).

### `priority_normal`

```tess
priority_normal : I32
```

Default event handler priority (`0`).

### `snapshot_magic`

```tess
snapshot_magic : ptr 'Constant slice U8
```

Eight-byte snapshot file header magic (`"KITWORLD"`).

### `snapshot_version`

```tess
snapshot_version : U32
```

Current snapshot binary format version.

## Functions

### `deserializeWorld`

```tess
deserializeWorld : fun
    $Rw: Region
    $RM: Region
    $RSlab: Region
    world: ptr Rw (World RM RSlab)
    $RB: Region
    bytes: ptr RB slice U8
    $RMap: Region
    remap_out: ptr RMap (HashMapCustom RM EntityId EntityId ((Hash EntityId).hash) ((Hash EntityId).eql))
-> SnapshotHeader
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
    ]
```

Deserialize a `"KITWORLD"` binary snapshot into `world`, populating `remap_out` with `old -> new` IDs.

### `dispatchEvent`

```tess
dispatchEvent : fun
    slot: U32
    entity_raw: U64
    comp_addr: U32
    ev_addr: U32
-> U32
    with [
        /ctrl/Err
        /mem/Read 'Shared
        /mem/Write 'Shared
        GroutEcs
        GroutEvents
    ]
```

Standard single-line export trampoline (`public grout_dispatch_event = /grout/ecs/dispatchEvent`)
invoked by Wasm hosts when firing a guest-registered component or global ECS event handler.

### `dispatchEventRaw`

```tess
dispatchEventRaw : fun
    slot: U32
    entity_raw: U64
    comp_raw: opt ptr 'Shared Opaque
    ev_raw: ptr 'Shared Opaque
-> U32
    with [
        /ctrl/Err
        /mem/Read 'Shared
        /mem/Write 'Shared
        GroutEcs
        GroutEvents
    ]
```

Direct pointer dispatch helper used by zero-copy native `where` runners.

### `each1Filtered`

```tess
each1Filtered : fun
    $RA: Region
    $RM: Region
    $RSlab: Region
    archetypes: ptr RA (ArchetypeStore RM RSlab)
    $RMem: Region
    slab: ptr RMem (SlabAllocator RM RSlab)
    $T0: Type
    c0: Component T0
    filter: QueryFilter
    $Rest: Row
    body: (fun ptr RSlab slice EntityId, ptr RSlab slice T0 -> () with [...Rest])
-> ()
    with [/mem/Read RA, /mem/Read RM, /mem/Read RMem, ...Rest]
```

Iterate all non-empty archetypes containing `c0` and matching `filter`.

### `each2Filtered`

```tess
each2Filtered : fun
    $RA: Region
    $RM: Region
    $RSlab: Region
    archetypes: ptr RA (ArchetypeStore RM RSlab)
    $RMem: Region
    slab: ptr RMem (SlabAllocator RM RSlab)
    $T0: Type
    c0: Component T0
    $T1: Type
    c1: Component T1
    filter: QueryFilter
    $Rest: Row
    body: (fun ptr RSlab slice EntityId, ptr RSlab slice T0, ptr RSlab slice T1 -> () with [...Rest])
-> ()
    with [/mem/Read RA, /mem/Read RM, /mem/Read RMem, ...Rest]
```

Iterate all non-empty archetypes containing `(c0, c1)` and matching `filter`.

### `each3Filtered`

```tess
each3Filtered : fun
    $RA: Region
    $RM: Region
    $RSlab: Region
    archetypes: ptr RA (ArchetypeStore RM RSlab)
    $RMem: Region
    slab: ptr RMem (SlabAllocator RM RSlab)
    $T0: Type
    c0: Component T0
    $T1: Type
    c1: Component T1
    $T2: Type
    c2: Component T2
    filter: QueryFilter
    $Rest: Row
    body: (fun ptr RSlab slice EntityId, ptr RSlab slice T0, ptr RSlab slice T1, ptr RSlab slice T2 -> () with [...Rest])
-> ()
    with [/mem/Read RA, /mem/Read RM, /mem/Read RMem, ...Rest]
```

Iterate all non-empty archetypes containing `(c0, c1, c2)` and matching `filter`.

### `each4Filtered`

```tess
each4Filtered : fun
    $RA: Region
    $RM: Region
    $RSlab: Region
    archetypes: ptr RA (ArchetypeStore RM RSlab)
    $RMem: Region
    slab: ptr RMem (SlabAllocator RM RSlab)
    $T0: Type
    c0: Component T0
    $T1: Type
    c1: Component T1
    $T2: Type
    c2: Component T2
    $T3: Type
    c3: Component T3
    filter: QueryFilter
    $Rest: Row
    body: (fun ptr RSlab slice EntityId, ptr RSlab slice T0, ptr RSlab slice T1, ptr RSlab slice T2, ptr RSlab slice T3 -> () with [...Rest])
-> ()
    with [/mem/Read RA, /mem/Read RM, /mem/Read RMem, ...Rest]
```

Iterate all non-empty archetypes containing `(c0, c1, c2, c3)` and matching `filter`.

### `eachFiltered`

```tess
eachFiltered : fun
    $RA: Region
    $RM: Region
    $RSlab: Region
    archetypes: ptr RA (ArchetypeStore RM RSlab)
    $RMem: Region
    slab: ptr RMem (SlabAllocator RM RSlab)
    filter: QueryFilter
    $Rest: Row
    body: (fun ptr RSlab slice EntityId -> () with [...Rest])
-> ()
    with [/mem/Read RA, /mem/Read RM, /mem/Read RMem, ...Rest]
```

Iterate all non-empty archetypes matching `filter`, yielding dense `entities` slices.

### `eventResultFromU32`

```tess
eventResultFromU32 : fun v: U32 -> EventResult
```

Decode a wire `U32` back into an `EventResult`.

### `eventResultToU32`

```tess
eventResultToU32 : fun r: EventResult -> U32
```

Encode an `EventResult` into its stable wire `U32` representation.

### `hashSignature`

```tess
hashSignature : fun $R: Region, sorted_ids: ptr R slice ComponentId -> U64
    with [/mem/Read R]
```

Compute a canonical FNV-1a signature hash over a sorted slice of `ComponentId`s.

### `inspectSnapshotHeader`

```tess
inspectSnapshotHeader : fun $R: Region, bytes: ptr R slice U8 -> SnapshotHeader
    with [/ctrl/Err, /mem/Read R]
```

Validate and parse the 24-byte `"KITWORLD"` snapshot header without modifying any world.

### `packPropagation`

```tess
packPropagation : fun prop: Propagation -> WirePropagation
```

Pack a `Propagation` descriptor into its fixed-width `WirePropagation` representation.

### `propKindFromU32`

```tess
propKindFromU32 : fun v: U32 -> PropagationKind
```

Decode a wire `U32` back into a `PropagationKind`.

### `propKindToU32`

```tess
propKindToU32 : fun k: PropagationKind -> U32
```

Encode a `PropagationKind` into its stable wire `U32` representation.

### `ptrFromSlabBase`

```tess
ptrFromSlabBase : fun
    T: Type
    $RSlab: Region
    base: ptr RSlab buffer U8
    off: U32
-> ptr RSlab T
```

Convert a 32-bit slab offset relative to `base` into a typed zero-copy pointer.

### `resetSdkHandlers`

```tess
resetSdkHandlers : fun () -> () with [/mem/Read 'Shared, /mem/Write 'Shared]
```

Clear all local event dispatch slots (used on Wasm reload or fresh native test setup).

### `runEventsWithWorld`

```tess
runEventsWithWorld : fun
    $Rw: Region
    $RM: Region
    $RSlab: Region
    world: ptr Rw (World RM RSlab)
    owner_id: U32
    $Out: Type
    $Rest: Row
    body: (fun () -> Out with [GroutEvents, ...Rest])
-> Out
    with [
        /host/Interop
        /ctrl/Err
        /mem/Read 'Shared
        /mem/Write 'Shared
        /mem/Read Rw
        /mem/Read RM
        /mem/Read RSlab
        /mem/Write RM
        Alloc RM
        /mem/Write RSlab
        ...Rest
    ]
```

Discharge `GroutEvents` natively against `world` with handler ownership tagged by `owner_id`.

### `runSlabWithWorld`

```tess
runSlabWithWorld : fun
    $Rw: Region
    $RM: Region
    $RSlab: Region
    world: ptr Rw (World RM RSlab)
    $Out: Type
    $Rest: Row
    body: (fun () -> Out with [GroutEcsSlab, ...Rest])
-> Out
    with [/ctrl/Err, /mem/Read Rw, /mem/Read RM, ...Rest]
```

Discharge `GroutEcsSlab` natively against `world`'s backing `SlabAllocator`.

### `runWithWorld`

```tess
runWithWorld : fun
    $Rw: Region
    $RM: Region
    $RSlab: Region
    world: ptr Rw (World RM RSlab)
    $Out: Type
    $Rest: Row
    body: (fun () -> Out with [GroutEcs, ...Rest])
-> Out
    with [
        /ctrl/Err
        /mem/Read Rw
        /mem/Read RM
        /mem/Read RSlab
        /mem/Write RM
        Alloc RM
        /mem/Write RSlab
        ...Rest
    ]
```

Discharge `GroutEcs` natively against `world` via a zero-overhead `where` handler.

### `runWithWorldAndSlab`

```tess
runWithWorldAndSlab : fun
    $Rw: Region
    $RM: Region
    $RSlab: Region
    world: ptr Rw (World RM RSlab)
    $Out: Type
    $Rest: Row
    body: (fun () -> Out with [GroutEcs, GroutEcsSlab, ...Rest])
-> Out
    with [
        /ctrl/Err
        /mem/Read Rw
        /mem/Read RM
        /mem/Read RSlab
        /mem/Write RM
        Alloc RM
        /mem/Write RSlab
        ...Rest
    ]
```

Discharge both `GroutEcs` and `GroutEcsSlab` natively against `world`.

### `sdkAdd`

```tess
sdkAdd : fun e: EntityId, $T: Type, comp: Component T, value: T -> ()
    with [GroutEcs]
```

Stage adding or upserting typed component `comp` on entity `e` through `GroutEcs`.

### `sdkAddTag`

```tess
sdkAddTag : fun e: EntityId, $T: Type, comp: Component T -> ()
    with [/ctrl/Err, GroutEcs]
```

Stage attaching a zero-sized tag component `comp` on entity `e` through `GroutEcs`.

### `sdkClearQueue`

```tess
sdkClearQueue : fun $E: Type, ev: Event E -> () with [GroutEvents]
```

Clear all queued events for `ev`.

### `sdkDespawn`

```tess
sdkDespawn : fun e: EntityId -> () with [GroutEcs]
```

Stage despawning entity `e` through `GroutEcs`.

### `sdkEntityCount`

```tess
sdkEntityCount : fun () -> U32 with [GroutEcs]
```

Return the number of alive entities in the active world through `GroutEcs`.

### `sdkFire`

```tess
sdkFire : fun
    $E: Type
    ev: Event E
    target: EntityId
    $RP: Region
    payload: ptr RP E
    prop: Propagation
-> EventResult
    with [/mem/Read RP, /mem/Write RP, GroutEvents]
```

Synchronously fire a typed event `ev` on `target` with in-place payload mutation.

### `sdkFireGlobal`

```tess
sdkFireGlobal : fun
    $E: Type
    ev: Event E
    $RP: Region
    payload: ptr RP E
-> EventResult
    with [/mem/Read RP, /mem/Write RP, GroutEvents]
```

Synchronously fire a typed world-level (global) event `ev` with in-place payload mutation.

### `sdkFireSelf`

```tess
sdkFireSelf : fun
    $E: Type
    ev: Event E
    target: EntityId
    $RP: Region
    payload: ptr RP E
-> EventResult
    with [/mem/Read RP, /mem/Write RP, GroutEvents]
```

Synchronously fire a typed event `ev` on `target` only (`Propagation.selfOnly ()`).

### `sdkFlush`

```tess
sdkFlush : fun () -> () with [GroutEcs]
```

Flush all staged commands atomically through `GroutEcs`.

### `sdkGet`

```tess
sdkGet : fun e: EntityId, $T: Type, comp: Component T -> opt ptr EcsMem T
    with [GroutEcs, GroutEcsSlab]
```

Zero-copy direct pointer lookup into the shared `EcsMem` slab (`null` if absent or ZST tag).

### `sdkGetIn`

```tess
sdkGetIn : fun
    RSlab: Region
    e: EntityId
    $T: Type
    comp: Component T
-> opt ptr RSlab T
    with [GroutEcs, GroutEcsSlab]
```

Zero-copy direct pointer lookup into the ECS slab in region `RSlab` (`null` if absent or ZST tag).

### `sdkHas`

```tess
sdkHas : fun e: EntityId, $T: Type, comp: Component T -> Bool with [GroutEcs]
```

Return `true` when alive entity `e` has component `comp`.

### `sdkHasEdge`

```tess
sdkHasEdge : fun src: EntityId, rel: Relation, dst: EntityId -> Bool
    with [GroutEcs]
```

Return `true` when edge `src --rel--> dst` exists through `GroutEcs`.

### `sdkInsertResource`

```tess
sdkInsertResource : fun $T: Type, res: Resource T, value: T -> ()
    with [GroutEcs]
```

Insert or overwrite a typed portable singleton resource `res` through `GroutEcs`.

### `sdkIsAlive`

```tess
sdkIsAlive : fun e: EntityId -> Bool with [GroutEcs]
```

Return `true` when entity `e` is alive through `GroutEcs`.

### `sdkLink`

```tess
sdkLink : fun src: EntityId, rel: Relation, dst: EntityId -> () with [GroutEcs]
```

Stage linking `src --rel--> dst` through `GroutEcs`.

### `sdkOnEvent`

```tess
sdkOnEvent : fun
    $CompT: Type
    comp: Component CompT
    $EvT: Type
    ev: Event EvT
    prio: I32
    handler: ptr 'Constant (fun EntityId, ptr 'Shared CompT, ptr 'Shared EvT -> EventResult with [/ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, GroutEcs, GroutEvents])
-> ()
    with [/ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, GroutEvents]
```

Register a typed non-tag component event handler through `GroutEvents`.

### `sdkOnEventWith`

```tess
sdkOnEventWith : fun
    $CompT: Type
    comp: Component CompT
    $EvT: Type
    ev: Event EvT
    prio: I32
    $StateT: Type
    state_ptr: ptr 'Shared StateT
    handler: ptr 'Constant (fun EntityId, ptr 'Shared CompT, ptr 'Shared EvT, ptr 'Shared StateT -> EventResult with [/ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, GroutEcs, GroutEvents])
-> ()
    with [/ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, GroutEvents]
```

Register a stateful typed component event handler passing `state_ptr` on every invocation.

### `sdkOnGlobal`

```tess
sdkOnGlobal : fun
    $EvT: Type
    ev: Event EvT
    prio: I32
    handler: ptr 'Constant (fun ptr 'Shared EvT -> EventResult with [/ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, GroutEcs, GroutEvents])
-> ()
    with [/ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, GroutEvents]
```

Register a typed world-level (global) event handler through `GroutEvents`.

### `sdkOnGlobalWith`

```tess
sdkOnGlobalWith : fun
    $EvT: Type
    ev: Event EvT
    prio: I32
    $StateT: Type
    state_ptr: ptr 'Shared StateT
    handler: ptr 'Constant (fun ptr 'Shared EvT, ptr 'Shared StateT -> EventResult with [/ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, GroutEcs, GroutEvents])
-> ()
    with [/ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, GroutEvents]
```

Register a stateful world-level (global) event handler passing `state_ptr` on every invocation.

### `sdkOnTagEvent`

```tess
sdkOnTagEvent : fun
    $CompT: Type
    comp: Component CompT
    $EvT: Type
    ev: Event EvT
    prio: I32
    handler: ptr 'Constant (fun EntityId, ptr 'Shared EvT -> EventResult with [/ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, GroutEcs, GroutEvents])
-> ()
    with [/ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, GroutEvents]
```

Register a typed zero-sized tag component event handler through `GroutEvents`.

### `sdkQuery1`

```tess
sdkQuery1 : fun
    $T0: Type
    c0: Component T0
    $Rest: Row
    body: (fun ptr EcsMem slice EntityId, ptr EcsMem slice T0 -> () with [GroutEcs, GroutEcsSlab, ...Rest])
-> ()
    with [GroutEcs, GroutEcsSlab, ...Rest]
```

Unfiltered batch 1-component SoA query yielding zero-copy `EcsMem` slices.

### `sdkQuery1Filtered`

```tess
sdkQuery1Filtered : fun
    $T0: Type
    c0: Component T0
    filter: QueryFilter
    $Rest: Row
    body: (fun ptr EcsMem slice EntityId, ptr EcsMem slice T0 -> () with [GroutEcs, GroutEcsSlab, ...Rest])
-> ()
    with [GroutEcs, GroutEcsSlab, ...Rest]
```

Batch 1-component SoA query yielding zero-copy `EcsMem` slices.

### `sdkQuery1FilteredIn`

```tess
sdkQuery1FilteredIn : fun
    RSlab: Region
    $T0: Type
    c0: Component T0
    filter: QueryFilter
    $Rest: Row
    body: (fun ptr RSlab slice EntityId, ptr RSlab slice T0 -> () with [GroutEcs, GroutEcsSlab, ...Rest])
-> ()
    with [GroutEcs, GroutEcsSlab, ...Rest]
```

Batch 1-component SoA query yielding zero-copy slices in `RSlab`.

### `sdkQuery2`

```tess
sdkQuery2 : fun
    $T0: Type
    c0: Component T0
    $T1: Type
    c1: Component T1
    $Rest: Row
    body: (fun ptr EcsMem slice EntityId, ptr EcsMem slice T0, ptr EcsMem slice T1 -> () with [GroutEcs, GroutEcsSlab, ...Rest])
-> ()
    with [GroutEcs, GroutEcsSlab, ...Rest]
```

Unfiltered batch 2-component SoA query yielding zero-copy `EcsMem` slices.

### `sdkQuery2Filtered`

```tess
sdkQuery2Filtered : fun
    $T0: Type
    c0: Component T0
    $T1: Type
    c1: Component T1
    filter: QueryFilter
    $Rest: Row
    body: (fun ptr EcsMem slice EntityId, ptr EcsMem slice T0, ptr EcsMem slice T1 -> () with [GroutEcs, GroutEcsSlab, ...Rest])
-> ()
    with [GroutEcs, GroutEcsSlab, ...Rest]
```

Batch 2-component SoA query yielding zero-copy `EcsMem` slices.

### `sdkQuery2FilteredIn`

```tess
sdkQuery2FilteredIn : fun
    RSlab: Region
    $T0: Type
    c0: Component T0
    $T1: Type
    c1: Component T1
    filter: QueryFilter
    $Rest: Row
    body: (fun ptr RSlab slice EntityId, ptr RSlab slice T0, ptr RSlab slice T1 -> () with [GroutEcs, GroutEcsSlab, ...Rest])
-> ()
    with [GroutEcs, GroutEcsSlab, ...Rest]
```

Batch 2-component SoA query yielding zero-copy slices in `RSlab`.

### `sdkQuery3`

```tess
sdkQuery3 : fun
    $T0: Type
    c0: Component T0
    $T1: Type
    c1: Component T1
    $T2: Type
    c2: Component T2
    $Rest: Row
    body: (fun ptr EcsMem slice EntityId, ptr EcsMem slice T0, ptr EcsMem slice T1, ptr EcsMem slice T2 -> () with [GroutEcs, GroutEcsSlab, ...Rest])
-> ()
    with [GroutEcs, GroutEcsSlab, ...Rest]
```

Unfiltered batch 3-component SoA query yielding zero-copy `EcsMem` slices.

### `sdkQuery3Filtered`

```tess
sdkQuery3Filtered : fun
    $T0: Type
    c0: Component T0
    $T1: Type
    c1: Component T1
    $T2: Type
    c2: Component T2
    filter: QueryFilter
    $Rest: Row
    body: (fun ptr EcsMem slice EntityId, ptr EcsMem slice T0, ptr EcsMem slice T1, ptr EcsMem slice T2 -> () with [GroutEcs, GroutEcsSlab, ...Rest])
-> ()
    with [GroutEcs, GroutEcsSlab, ...Rest]
```

Batch 3-component SoA query yielding zero-copy `EcsMem` slices.

### `sdkQuery3FilteredIn`

```tess
sdkQuery3FilteredIn : fun
    RSlab: Region
    $T0: Type
    c0: Component T0
    $T1: Type
    c1: Component T1
    $T2: Type
    c2: Component T2
    filter: QueryFilter
    $Rest: Row
    body: (fun ptr RSlab slice EntityId, ptr RSlab slice T0, ptr RSlab slice T1, ptr RSlab slice T2 -> () with [GroutEcs, GroutEcsSlab, ...Rest])
-> ()
    with [GroutEcs, GroutEcsSlab, ...Rest]
```

Batch 3-component SoA query yielding zero-copy slices in `RSlab`.

### `sdkQuery4`

```tess
sdkQuery4 : fun
    $T0: Type
    c0: Component T0
    $T1: Type
    c1: Component T1
    $T2: Type
    c2: Component T2
    $T3: Type
    c3: Component T3
    $Rest: Row
    body: (fun ptr EcsMem slice EntityId, ptr EcsMem slice T0, ptr EcsMem slice T1, ptr EcsMem slice T2, ptr EcsMem slice T3 -> () with [GroutEcs, GroutEcsSlab, ...Rest])
-> ()
    with [GroutEcs, GroutEcsSlab, ...Rest]
```

Unfiltered batch 4-component SoA query yielding zero-copy `EcsMem` slices.

### `sdkQuery4Filtered`

```tess
sdkQuery4Filtered : fun
    $T0: Type
    c0: Component T0
    $T1: Type
    c1: Component T1
    $T2: Type
    c2: Component T2
    $T3: Type
    c3: Component T3
    filter: QueryFilter
    $Rest: Row
    body: (fun ptr EcsMem slice EntityId, ptr EcsMem slice T0, ptr EcsMem slice T1, ptr EcsMem slice T2, ptr EcsMem slice T3 -> () with [GroutEcs, GroutEcsSlab, ...Rest])
-> ()
    with [GroutEcs, GroutEcsSlab, ...Rest]
```

Batch 4-component SoA query yielding zero-copy `EcsMem` slices.

### `sdkQuery4FilteredIn`

```tess
sdkQuery4FilteredIn : fun
    RSlab: Region
    $T0: Type
    c0: Component T0
    $T1: Type
    c1: Component T1
    $T2: Type
    c2: Component T2
    $T3: Type
    c3: Component T3
    filter: QueryFilter
    $Rest: Row
    body: (fun ptr RSlab slice EntityId, ptr RSlab slice T0, ptr RSlab slice T1, ptr RSlab slice T2, ptr RSlab slice T3 -> () with [GroutEcs, GroutEcsSlab, ...Rest])
-> ()
    with [GroutEcs, GroutEcsSlab, ...Rest]
```

Batch 4-component SoA query yielding zero-copy slices in `RSlab`.

### `sdkQueuedCount`

```tess
sdkQueuedCount : fun $E: Type, ev: Event E, cursor: EventCursor -> U32
    with [GroutEvents]
```

Return the number of unread queued events for `ev` starting from `cursor`.

### `sdkRead`

```tess
sdkRead : fun e: EntityId, $T: Type, comp: Component T -> opt T with [GroutEcs]
```

Read a typed copy of component `comp` from entity `e` through `GroutEcs` (`null` if absent).

### `sdkReadEvents`

```tess
sdkReadEvents : fun
    $E: Type
    ev: Event E
    $Rc: Region
    cursor: ptr Rc EventCursor
    $Rest: Row
    body: (fun E -> () with [...Rest])
-> U32
    with [/mem/Read Rc, /mem/Write Rc, GroutEvents, ...Rest]
```

Iterate all unread queued events for `ev` starting from `cursor`, advancing `cursor` automatically.

### `sdkReadResource`

```tess
sdkReadResource : fun $T: Type, res: Resource T -> opt T with [GroutEcs]
```

Read a typed copy of portable singleton resource `res` through `GroutEcs` (`null` if absent).

### `sdkRegisterComponent`

```tess
sdkRegisterComponent : fun
    T: Type
    $R: Region
    name: ptr R slice U8
-> Component T
    with [/ctrl/Err, /mem/Read R, GroutEcs]
```

Register a portable component `T` through `GroutEcs`.

### `sdkRegisterEvent`

```tess
sdkRegisterEvent : fun E: Type, $R: Region, name: ptr R slice U8 -> Event E
    with [/ctrl/Err, /mem/Read R, GroutEcs]
```

Register a portable event `E` through `GroutEcs`.

### `sdkRegisterRelation`

```tess
sdkRegisterRelation : fun
    $R: Region
    name: ptr R slice U8
    kind: RelationKind
-> Relation
    with [/mem/Read R, GroutEcs]
```

Register a relationship through `GroutEcs`.

### `sdkRegisterResource`

```tess
sdkRegisterResource : fun
    T: Type
    $R: Region
    name: ptr R slice U8
-> Resource T
    with [/ctrl/Err, /mem/Read R, GroutEcs]
```

Register a portable singleton resource `T` through `GroutEcs`.

### `sdkRemove`

```tess
sdkRemove : fun e: EntityId, $T: Type, comp: Component T -> () with [GroutEcs]
```

Stage removing component `comp` from entity `e` through `GroutEcs`.

### `sdkRemoveResource`

```tess
sdkRemoveResource : fun $T: Type, res: Resource T -> Bool with [GroutEcs]
```

Remove a typed portable singleton resource `res` through `GroutEcs`.

### `sdkSend`

```tess
sdkSend : fun $E: Type, ev: Event E, value: E -> () with [GroutEvents]
```

Enqueue a typed event `value` onto the double-buffered channel for `ev`.

### `sdkSpawn`

```tess
sdkSpawn : fun () -> EntityId with [GroutEcs]
```

Reserve and stage spawning a fresh `EntityId` through `GroutEcs`.

### `sdkTargetOf`

```tess
sdkTargetOf : fun src: EntityId, rel: Relation -> opt EntityId with [GroutEcs]
```

Return the exclusive or first target of `(src, rel)` through `GroutEcs`.

### `sdkUnlink`

```tess
sdkUnlink : fun src: EntityId, rel: Relation, dst: EntityId -> ()
    with [GroutEcs]
```

Stage unlinking `src --rel--> dst` through `GroutEcs`.

### `sdkUnlinkAll`

```tess
sdkUnlinkAll : fun src: EntityId, rel: Relation -> () with [GroutEcs]
```

Stage removing all outgoing edges `(src, rel, *)` through `GroutEcs`.

### `sdkWrite`

```tess
sdkWrite : fun e: EntityId, $T: Type, comp: Component T, value: T -> Bool
    with [GroutEcs]
```

Write a typed component value in place on alive entity `e` through `GroutEcs`.

### `serializeWorld`

```tess
serializeWorld : fun
    $Rw: Region
    $RM: Region
    $RSlab: Region
    world: ptr Rw (World RM RSlab)
    $Ro: Region
    out: ptr Ro (ArrayList RM U8)
-> ()
    with [
        /ctrl/Err
        /mem/Read Rw
        /mem/Read RM
        /mem/Read RSlab
        /mem/Write RM
        Alloc RM
        /mem/Read Ro
        /mem/Write Ro
    ]
```

Serialize `world` into a self-describing `"KITWORLD"` binary snapshot appended to `out`.

### `slabBase`

```tess
slabBase : fun () -> ptr EcsMem buffer U8 with [GroutEcsSlab]
```

Return a raw buffer pointer to byte 0 of the shared `EcsMem` slab.

### `slabBaseIn`

```tess
slabBaseIn : fun RSlab: Region -> ptr RSlab buffer U8 with [GroutEcsSlab]
```

Return a raw buffer pointer to byte 0 of the active ECS slab in region `RSlab`.

### `sliceFromSlabBase`

```tess
sliceFromSlabBase : fun
    T: Type
    $RSlab: Region
    base: ptr RSlab buffer U8
    off: U32
    count: U32
-> ptr RSlab slice T
```

Convert a 32-bit slab offset and element count relative to `base` into a zero-copy typed slice.

### `transferEntity`

```tess
transferEntity : fun
    $Rs: Region
    $RM: Region
    $RSlabA: Region
    src: ptr Rs (World RM RSlabA)
    $Rd: Region
    $RSlabB: Region
    dst: ptr Rd (World RM RSlabB)
    entity: EntityId
-> EntityId
    with [
        /ctrl/Err
        /mem/Read Rs
        /mem/Read RM
        /mem/Read RSlabA
        /mem/Write RM
        Alloc RM
        /mem/Write RSlabA
        /mem/Read Rd
        /mem/Read RSlabB
        /mem/Write RSlabB
    ]
```

Move a single alive entity (and all its portable components) from `src` to `dst`, despawning it from `src`.

### `transferSubtree`

```tess
transferSubtree : fun
    $Rs: Region
    $RM: Region
    $RSlabA: Region
    src: ptr Rs (World RM RSlabA)
    $Rd: Region
    $RSlabB: Region
    dst: ptr Rd (World RM RSlabB)
    root: EntityId
    rel: Relation
-> EntityId
    with [
        /ctrl/Err
        /mem/Read Rs
        /mem/Read RM
        /mem/Read RSlabA
        /mem/Write RM
        Alloc RM
        /mem/Write RSlabA
        /mem/Read Rd
        /mem/Read RSlabB
        /mem/Write RSlabB
    ]
```

Move `root` and its entire transitive incoming-`rel` subtree (e.g. `ChildOf`) from `src` to `dst`,
returning the new root `EntityId` in `dst`.

### `transferSubtreeWithMap`

```tess
transferSubtreeWithMap : fun
    $Rs: Region
    $RM: Region
    $RSlabA: Region
    src: ptr Rs (World RM RSlabA)
    $Rd: Region
    $RSlabB: Region
    dst: ptr Rd (World RM RSlabB)
    root: EntityId
    rel: Relation
    $RMap: Region
    remap_out: ptr RMap (HashMapCustom RM EntityId EntityId ((Hash EntityId).hash) ((Hash EntityId).eql))
-> EntityId
    with [
        /ctrl/Err
        /mem/Read Rs
        /mem/Read RM
        /mem/Read RSlabA
        /mem/Write RM
        Alloc RM
        /mem/Write RSlabA
        /mem/Read Rd
        /mem/Read RSlabB
        /mem/Write RSlabB
        /mem/Read RMap
        /mem/Write RMap
    ]
```

Move `root` and its entire transitive incoming-`rel` subtree (e.g. `ChildOf`) from `src` to `dst`,
preserving all portable components and all internal relationship edges, and populating `remap_out`.

### `unpackPropagation`

```tess
unpackPropagation : fun wp: WirePropagation -> Propagation with [/ctrl/Err]
```

Unpack a `WirePropagation` back into a `Propagation` descriptor.


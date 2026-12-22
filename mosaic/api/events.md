# Module `/mosaic/events`

Unified Mosaic event facade (`/mosaic/events`) and portable engine/lifecycle event types.

Freestanding dual-target module shared identically across the native host and sandboxed
Wasm32 mods. Combines:
- Synchronous hierarchical component cascades (`on`, `onWith`, `onTag`, `fire`, `fireDown`, `fireUp`)
- Synchronous world-level global handlers (`onGlobal`, `onGlobalWith`, `fireGlobal`)
- Double-buffered cursor-tracked queued event channels (`send`, `read`, `EventReader`)
- Built-in portable `EngineEvents` automatically dispatched by `PluginHost`.

| Item | Kind | Summary |
| --- | --- | --- |
| [`AssetReloadedEvent`](#assetreloadedevent) | Type | Portable event emitted whenever a watched `.tesspack` asset mount completes or fails a live reload. |
| [`CharInputEvent`](#charinputevent) | Type | Portable event emitted for each typed UTF-32 Unicode scalar value. |
| [`Component`](#component) | Type |  |
| [`EngineEvents`](#engineevents) | Type | Bundle of typed `Event` handles for all built-in Mosaic engine and lifecycle events. |
| [`EntityId`](#entityid) | Type | Re-exported core event handle and control-flow types. |
| [`Event`](#event) | Type |  |
| [`EventCursor`](#eventcursor) | Type |  |
| [`EventId`](#eventid) | Type |  |
| [`EventReader`](#eventreader) | Type | Ergonomic per-reader cursor wrapper for consuming a typed queued event channel. |
| [`EventResult`](#eventresult) | Type |  |
| [`FrameBeginEvent`](#framebeginevent) | Type | Portable event emitted at the beginning of each rendered frame by `PluginHost.beginFrame`. |
| [`FrameEndEvent`](#frameendevent) | Type | Portable event emitted at the end of each rendered frame by `PluginHost.endFrame`. |
| [`GlobalHandlerFn`](#globalhandlerfn) | Type |  |
| [`GroutEcs`](#groutecs) | Effect |  |
| [`GroutEvents`](#groutevents) | Effect |  |
| [`HandlerFn`](#handlerfn) | Type | Dual-target callback function pointer types. |
| [`KeyEvent`](#keyevent) | Type | Portable event emitted on keyboard press, repeat, or release transitions. |
| [`ModReloadedEvent`](#modreloadedevent) | Type | Portable event emitted whenever a watched Wasm32 mod completes or fails a live reload. |
| [`MouseButtonEvent`](#mousebuttonevent) | Type | Portable event emitted on mouse button press or release transitions. |
| [`MouseMoveEvent`](#mousemoveevent) | Type | Portable event emitted when the pointer coordinates change. |
| [`MouseScrollEvent`](#mousescrollevent) | Type | Portable event emitted when a non-zero mouse scroll wheel delta occurs. |
| [`Priority`](#priority) | Type |  |
| [`Propagation`](#propagation) | Type |  |
| [`Relation`](#relation) | Type |  |
| [`StatefulGlobalHandlerFn`](#statefulglobalhandlerfn) | Type |  |
| [`StatefulHandlerFn`](#statefulhandlerfn) | Type |  |
| [`TagHandlerFn`](#taghandlerfn) | Type |  |
| [`WindowResizeEvent`](#windowresizeevent) | Type | Portable event emitted when the primary render viewport changes dimensions. |
| [`clearQueue`](#clearqueue) | Function | Clear both buffers of the queued event channel for `ev`. |
| [`dispatch`](#dispatch) | Function | Single-line Wasm32 guest dispatch export alias (`public grout_dispatch_event = /mosaic/events/dispatch`). |
| [`fire`](#fire) | Function | Synchronously fire `ev` on `target` with explicit propagation `prop`, mutating `payload` in place. |
| [`fireDown`](#firedown) | Function | Synchronously fire `ev` cascading down one relationship `r0`. |
| [`fireDown2`](#firedown2) | Function | Synchronously fire `ev` cascading down two relationships `r0` and `r1`. |
| [`fireGlobal`](#fireglobal) | Function | Synchronously fire a world-level (global) event, mutating `payload` in place. |
| [`fireSelf`](#fireself) | Function | Synchronously fire `ev` on `target` only (`Propagation.selfOnly ()`). |
| [`fireUp`](#fireup) | Function | Synchronously fire `ev` bubbling up one relationship `r0` (including `target`). |
| [`fireUpExcludeSelf`](#fireupexcludeself) | Function | Synchronously fire `ev` bubbling up one relationship `r0`, excluding `target` itself. |
| [`modIdHash`](#modidhash) | Function | Compute the canonical 64-bit FNV-1a hash matching `ModReloadedEvent.mod_id_hash`. |
| [`on`](#on) | Function | Register a typed component event handler. |
| [`onGlobal`](#onglobal) | Function | Register a typed world-level (global) event handler. |
| [`onGlobalWith`](#onglobalwith) | Function | Register a stateful world-level (global) event handler passing `state_ptr` on every invocation. |
| [`onTag`](#ontag) | Function | Register a typed zero-sized tag component event handler. |
| [`onWith`](#onwith) | Function | Register a stateful typed component event handler passing `state_ptr` on every invocation. |
| [`priority_early`](#priority_early) | Constant |  |
| [`priority_first`](#priority_first) | Constant | Standard event handler priorities (lower runs earlier; ties break by registration order). |
| [`priority_last`](#priority_last) | Constant |  |
| [`priority_late`](#priority_late) | Constant |  |
| [`priority_normal`](#priority_normal) | Constant |  |
| [`queuedCount`](#queuedcount) | Function | Return the number of unread queued events for `ev` starting at `cursor`. |
| [`read`](#read) | Function | Iterate all unread queued events for `ev`, advancing `cursor` automatically. |
| [`register`](#register) | Function | Idempotently register or look up all built-in Mosaic `EngineEvents` through `GroutEcs`. |
| [`registerOnWorld`](#registeronworld) | Function | Idempotently register all built-in Mosaic `EngineEvents` directly on a concrete host `World`. |
| [`resetHandlers`](#resethandlers) | Function | Clear all local SDK event dispatch slots (used in native tests or manual re-registration). |
| [`send`](#send) | Function | Enqueue a typed event onto the double-buffered per-frame event channel for `ev`. |

## Effects

### `GroutEcs`

```tess
GroutEcs = effect
```

**Operations**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `activeWorld` | `fun -> WorldId` |  |
| `registerComponent` | `fun $R: Region, ptr R slice U8, U64, U32, U32 -> IdU32 'Component with [/mem/Read R]` |  |
| `registerResource` | `fun $R: Region, ptr R slice U8, U64, U32, U32 -> IdU32 'Resource with [/mem/Read R]` |  |
| `registerEvent` | `fun $R: Region, ptr R slice U8, U64, U32, U32 -> EventId with [/mem/Read R]` |  |
| `registerRelation` | `fun $R: Region, ptr R slice U8, enum [Attr backing U8] { .exclusive = 0, .multi = 1 } -> Relation with [/mem/Read R]` |  |
| `spawn` | `fun -> EntityId` |  |
| `despawn` | `fun EntityId -> ()` |  |
| `addRaw` | `fun EntityId, IdU32 'Component, $R: Region, ptr R slice U8 -> () with [/mem/Read R]` |  |
| `removeRaw` | `fun EntityId, IdU32 'Component -> ()` |  |
| `readRaw` | `fun EntityId, IdU32 'Component, $R: Region, ptr R slice U8 -> U32 with [/mem/Write R]` |  |
| `writeRaw` | `fun EntityId, IdU32 'Component, $R: Region, ptr R slice U8 -> Bool with [/mem/Read R]` |  |
| `hasComp` | `fun EntityId, IdU32 'Component -> Bool` |  |
| `getCompOffset` | `fun EntityId, IdU32 'Component -> U32` |  |
| `insertResourceRaw` | `fun IdU32 'Resource, $R: Region, ptr R slice U8 -> () with [/mem/Read R]` |  |
| `readResourceRaw` | `fun IdU32 'Resource, $R: Region, ptr R slice U8 -> U32 with [/mem/Write R]` |  |
| `removeResourceRaw` | `fun IdU32 'Resource -> Bool` |  |
| `hasResource` | `fun IdU32 'Resource -> Bool` |  |
| `getResourceOffset` | `fun IdU32 'Resource -> U32` |  |
| `link` | `fun EntityId, Relation, EntityId -> ()` |  |
| `unlink` | `fun EntityId, Relation, EntityId -> ()` |  |
| `unlinkAll` | `fun EntityId, Relation -> ()` |  |
| `targetOf` | `fun EntityId, Relation -> opt EntityId` |  |
| `hasEdge` | `fun EntityId, Relation, EntityId -> Bool` |  |
| `flush` | `fun -> ()` |  |
| `isAlive` | `fun EntityId -> Bool` |  |
| `entityCount` | `fun -> U32` |  |
| `queryBegin` | `fun struct { .n_comps: U32 = 0, .c0: IdU32 'Component = /op/convert (IdU32 'Component) 0, .c1: IdU32 'Component = /op/convert (IdU32 'Component) 0, .c2: IdU32 'Component = /op/convert (IdU32 'Component) 0, .c3: IdU32 'Component = /op/convert (IdU32 'Component) 0, .filter: QueryFilter = QueryFilter { .with_ids: BoundedArray (IdU32 'Component) 8 { .buffer: undefined, .count: 0 }, .without_ids: BoundedArray (IdU32 'Component) 8 { .buffer: undefined, .count: 0 } } } -> U32` |  |
| `queryNext` | `fun U32 -> opt struct { .entities_off: U32 = 0, .col0_off: U32 = 0, .col1_off: U32 = 0, .col2_off: U32 = 0, .col3_off: U32 = 0, .count: U32 = 0 }` |  |
| `queryEnd` | `fun U32 -> ()` |  |

### `GroutEvents`

```tess
GroutEvents = effect
```

**Operations**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `onEvent` | `fun IdU32 'Component, EventId, I32, U32, U32, U32 -> ()` |  |
| `onGlobalEvent` | `fun EventId, I32, U32, U32 -> ()` |  |
| `fireRaw` | `fun EventId, EntityId, $R: Region, ptr R slice U8, $R1: Region, ptr R1 slice U8 -> U32 with [/mem/Read R, /mem/Write R, /mem/Read R1]` |  |
| `fireGlobalRaw` | `fun EventId, $R: Region, ptr R slice U8 -> U32 with [/mem/Read R, /mem/Write R]` |  |
| `sendRaw` | `fun EventId, $R: Region, ptr R slice U8 -> () with [/mem/Read R]` |  |
| `readCount` | `fun EventId, U64 -> U32` |  |
| `readAt` | `fun EventId, U64, U32, $R: Region, ptr R slice U8 -> U64 with [/mem/Write R]` |  |
| `clearQueue` | `fun EventId -> ()` |  |

## Types

### `AssetReloadedEvent`

```tess
AssetReloadedEvent = AssetReloadedEvent
```

Portable event emitted whenever a watched `.tesspack` asset mount completes or fails a live reload.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.mount_id` | `U32` | Raw `MountId` of the affected `.tesspack` mount. |
| `.generation` | `U32` | Active mount generation after the reload attempt. |
| `.outcome` | `U32` | Encoded `AssetReloadOutcome` discriminant (`2` = reloaded). |

### `CharInputEvent`

```tess
CharInputEvent = CharInputEvent
```

Portable event emitted for each typed UTF-32 Unicode scalar value.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.codepoint` | `U32` | Typed UTF-32 Unicode scalar value. |

### `Component`

```tess
Component : fun T: Type -> Type
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.id` | `IdU32 'Component` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `fromId` | `fun id: IdU32 'Component -> @1.0` |  |
| `rawId` | `fun self: @1.0 -> IdU32 'Component` |  |

### `EngineEvents`

```tess
EngineEvents = EngineEvents
```

Bundle of typed `Event` handles for all built-in Mosaic engine and lifecycle events.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.frame_begin` | `Event FrameBeginEvent` | Frame begin lifecycle event (`"mosaic.event.FrameBegin"`). |
| `.frame_end` | `Event FrameEndEvent` | Frame end telemetry event (`"mosaic.event.FrameEnd"`). |
| `.window_resize` | `Event WindowResizeEvent` | Viewport resize notification (`"mosaic.event.WindowResize"`). |
| `.key` | `Event KeyEvent` | Keyboard edge transition event (`"mosaic.event.Key"`). |
| `.char_input` | `Event CharInputEvent` | Typed UTF-32 character event (`"mosaic.event.CharInput"`). |
| `.mouse_move` | `Event MouseMoveEvent` | Pointer motion event (`"mosaic.event.MouseMove"`). |
| `.mouse_button` | `Event MouseButtonEvent` | Mouse button edge transition event (`"mosaic.event.MouseButton"`). |
| `.mouse_scroll` | `Event MouseScrollEvent` | Mouse wheel scroll delta event (`"mosaic.event.MouseScroll"`). |
| `.mod_reloaded` | `Event ModReloadedEvent` | Wasm32 mod hot-reload lifecycle event (`"mosaic.event.ModReloaded"`). |
| `.asset_reloaded` | `Event AssetReloadedEvent` | `.tesspack` asset pack hot-reload event (`"mosaic.event.AssetReloaded"`). |

### `EntityId`

```tess
EntityId = newtype U64
```

Re-exported core event handle and control-flow types.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `null_entity` | `/op/convert @0.0 0` |  |
| `make` | `fun idx: U32, gen: U32 -> @1.0` |  |
| `raw` | `fun self: @1.0 -> U64` |  |
| `index` | `fun self: @1.0 -> U32` |  |
| `generation` | `fun self: @1.0 -> U32` |  |
| `isNull` | `fun self: @1.0 -> Bool` |  |
| `hash` | `fun self: @1.0 -> U64` |  |
| `eql` | `fun a: @1.0, b: @1.0 -> Bool` |  |

### `Event`

```tess
Event : fun E: Type -> Type
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.id` | `EventId` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `fromId` | `fun id: EventId -> @1.0` |  |
| `rawId` | `fun self: @1.0 -> EventId` |  |

### `EventCursor`

```tess
EventCursor = newtype U64
```

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `zero` | `/op/convert @0.0 0` |  |
| `raw` | `fun self: @1.0 -> U64` |  |

### `EventId`

```tess
EventId = EventId
```

### `EventReader`

```tess
EventReader : fun E: Type -> Type
```

Ergonomic per-reader cursor wrapper for consuming a typed queued event channel.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.event` | `Event @0.0` |  |
| `.cursor` | `EventCursor` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun ev: Event @1.0 -> @1.1` |  |
| `count` | `fun $R: Region, self: ptr R @1.1 -> U32 with [/mem/Read R, GroutEvents]` |  |
| `read` | `fun $R: Region, self: ptr R @1.1, $Rest: Row, body: (fun @2.0 -> () with [...Rest]) -> U32 with [/mem/Read R, /mem/Write R, GroutEvents, ...Rest]` |  |
| `clear` | `fun $R: Region, self: ptr R @1.1 -> () with [/mem/Read R, GroutEvents]` |  |

### `EventResult`

```tess
EventResult = EventResult
```

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.continue` | `0` |  |
| `.stop` | `1` |  |
| `.veto` | `2` |  |

### `FrameBeginEvent`

```tess
FrameBeginEvent = FrameBeginEvent
```

Portable event emitted at the beginning of each rendered frame by `PluginHost.beginFrame`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.frame` | `U64` | Monotonic frame counter. |
| `.dt` | `F32` | Frame delta time in seconds. |
| `.elapsed` | `F64` | Total elapsed time in seconds. |
| `.now_ns` | `I64` | Monotonic timestamp in nanoseconds. |
| `.viewport_w` | `U32` | Active viewport width in pixels. |
| `.viewport_h` | `U32` | Active viewport height in pixels. |

### `FrameEndEvent`

```tess
FrameEndEvent = FrameEndEvent
```

Portable event emitted at the end of each rendered frame by `PluginHost.endFrame`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.frame` | `U64` | Monotonic frame counter matching `FrameBeginEvent.frame`. |
| `.dt` | `F32` | Frame delta time in seconds. |
| `.drawn_quads` | `U32` | Number of instanced quads rendered during this frame. |
| `.alloc_used_bytes` | `U64` | Current GPU allocator used bytes from `VulkanAllocator.stats`. |

### `GlobalHandlerFn`

```tess
GlobalHandlerFn : fun EvT: Type -> Type
```

### `HandlerFn`

```tess
HandlerFn : fun CompT: Type, EvT: Type -> Type
```

Dual-target callback function pointer types.

### `KeyEvent`

```tess
KeyEvent = KeyEvent
```

Portable event emitted on keyboard press, repeat, or release transitions.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.key` | `U16` | Portable `/grout/window/KeyCode` key identifier. |
| `.pressed` | `Bool` | `true` on the frame the key transitioned from up to down (or repeated). |
| `.repeat` | `Bool` | `true` when generated by OS key-repeat while held. |
| `.down` | `Bool` | `true` while the key is currently held down. |
| `.released` | `Bool` | `true` on the frame the key transitioned from down to up. |

### `ModReloadedEvent`

```tess
ModReloadedEvent = ModReloadedEvent
```

Portable event emitted whenever a watched Wasm32 mod completes or fails a live reload.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.mod_id_hash` | `U64` | 64-bit FNV-1a hash of the reloaded mod identifier string (`modIdHash`). |
| `.generation` | `U32` | Active mod generation after the reload attempt. |
| `.outcome` | `U32` | Encoded `GuestReloadOutcome` discriminant (`2` = reloaded). |
| `.shaders_swapped` | `U32` | Number of inline SPIR-V shaders swapped during the reload. |

### `MouseButtonEvent`

```tess
MouseButtonEvent = MouseButtonEvent
```

Portable event emitted on mouse button press or release transitions.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.button` | `U8` | Portable `/grout/window/MouseButton` identifier (`0` = left, `1` = right, `2` = middle). |
| `.pressed` | `Bool` | `true` on press transition. |
| `.released` | `Bool` | `true` on release transition. |
| `.x` | `F32` | Pointer horizontal coordinate in logical window space. |
| `.y` | `F32` | Pointer vertical coordinate in logical window space. |

### `MouseMoveEvent`

```tess
MouseMoveEvent = MouseMoveEvent
```

Portable event emitted when the pointer coordinates change.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.x` | `F32` | Pointer horizontal coordinate in logical window space. |
| `.y` | `F32` | Pointer vertical coordinate in logical window space. |

### `MouseScrollEvent`

```tess
MouseScrollEvent = MouseScrollEvent
```

Portable event emitted when a non-zero mouse scroll wheel delta occurs.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.scroll_x` | `F32` | Horizontal scroll delta. |
| `.scroll_y` | `F32` | Vertical scroll delta. |
| `.x` | `F32` | Pointer horizontal coordinate in logical window space. |
| `.y` | `F32` | Pointer vertical coordinate in logical window space. |

### `Priority`

```tess
Priority = I32
```

### `Propagation`

```tess
Propagation = newtype struct { .kind: enum [Attr backing U8] { .self_only = 0, .cascade_down = 1, .bubble_up = 2, .both = 3 } = .self_only, .rels: BoundedArray (IdU32 'Relation) 8 = BoundedArray (IdU32 'Relation) 8 { .buffer: undefined, .count: 0 }, .include_self: Bool = true, .max_depth: U32 = 64 }
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.kind` | `enum [Attr backing U8] { .self_only = 0, .cascade_down = 1, .bubble_up = 2, .both = 3 }` |  |
| `.rels` | `BoundedArray (IdU32 'Relation) 8` |  |
| `.include_self` | `Bool` |  |
| `.max_depth` | `U32` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `selfOnly` | `fun -> @1.0` |  |
| `cascadeDown1` | `fun r0: Relation -> @1.0` |  |
| `cascadeDown2` | `fun r0: Relation, r1: Relation -> @1.0` |  |
| `cascadeDown` | `fun $R: Region, rels: ptr R slice Relation -> @1.0 with [/ctrl/Err, /mem/Read R]` |  |
| `bubbleUp1` | `fun r0: Relation -> @1.0` |  |
| `bubbleUp2` | `fun r0: Relation, r1: Relation -> @1.0` |  |
| `bubbleUp` | `fun $R: Region, rels: ptr R slice Relation -> @1.0 with [/ctrl/Err, /mem/Read R]` |  |
| `both1` | `fun r0: Relation -> @1.0` |  |
| `excludeSelf` | `fun self: @1.0 -> @1.0` |  |
| `withMaxDepth` | `fun self: @1.0, max_d: U32 -> @1.0` |  |

### `Relation`

```tess
Relation = newtype struct { .id: IdU32 'Relation, .kind: enum [Attr backing U8] { .exclusive = 0, .multi = 1 } }
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.id` | `IdU32 'Relation` |  |
| `.kind` | `enum [Attr backing U8] { .exclusive = 0, .multi = 1 }` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `rawId` | `fun self: @1.0 -> IdU32 'Relation` |  |

### `StatefulGlobalHandlerFn`

```tess
StatefulGlobalHandlerFn : fun EvT: Type, StateT: Type -> Type
```

### `StatefulHandlerFn`

```tess
StatefulHandlerFn : fun CompT: Type, EvT: Type, StateT: Type -> Type
```

### `TagHandlerFn`

```tess
TagHandlerFn : fun EvT: Type -> Type
```

### `WindowResizeEvent`

```tess
WindowResizeEvent = WindowResizeEvent
```

Portable event emitted when the primary render viewport changes dimensions.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.width` | `U32` | New viewport width in pixels. |
| `.height` | `U32` | New viewport height in pixels. |
| `.prev_width` | `U32` | Previous viewport width in pixels. |
| `.prev_height` | `U32` | Previous viewport height in pixels. |

## Constants

### `priority_early`

```tess
priority_early : I32
```

### `priority_first`

```tess
priority_first : I32
```

Standard event handler priorities (lower runs earlier; ties break by registration order).

### `priority_last`

```tess
priority_last : I32
```

### `priority_late`

```tess
priority_late : I32
```

### `priority_normal`

```tess
priority_normal : I32
```

## Functions

### `clearQueue`

```tess
clearQueue : fun $E: Type, ev: Event E -> () with [GroutEvents]
```

Clear both buffers of the queued event channel for `ev`.

### `dispatch`

```tess
dispatch : fun slot: U32, entity_raw: U64, comp_addr: U32, ev_addr: U32 -> U32
    with [
        /ctrl/Err
        /mem/Read 'Shared
        /mem/Write 'Shared
        GroutEcs
        GroutEvents
    ]
```

Single-line Wasm32 guest dispatch export alias (`public grout_dispatch_event = /mosaic/events/dispatch`).

### `fire`

```tess
fire : fun
    $E: Type
    ev: Event E
    target: EntityId
    $RP: Region
    payload: ptr RP E
    prop: Propagation
-> EventResult
    with [/mem/Read RP, /mem/Write RP, GroutEvents]
```

Synchronously fire `ev` on `target` with explicit propagation `prop`, mutating `payload` in place.

### `fireDown`

```tess
fireDown : fun
    $E: Type
    ev: Event E
    target: EntityId
    $RP: Region
    payload: ptr RP E
    r0: Relation
-> EventResult
    with [/mem/Read RP, /mem/Write RP, GroutEvents]
```

Synchronously fire `ev` cascading down one relationship `r0`.

### `fireDown2`

```tess
fireDown2 : fun
    $E: Type
    ev: Event E
    target: EntityId
    $RP: Region
    payload: ptr RP E
    r0: Relation
    r1: Relation
-> EventResult
    with [/mem/Read RP, /mem/Write RP, GroutEvents]
```

Synchronously fire `ev` cascading down two relationships `r0` and `r1`.

### `fireGlobal`

```tess
fireGlobal : fun
    $E: Type
    ev: Event E
    $RP: Region
    payload: ptr RP E
-> EventResult
    with [/mem/Read RP, /mem/Write RP, GroutEvents]
```

Synchronously fire a world-level (global) event, mutating `payload` in place.

### `fireSelf`

```tess
fireSelf : fun
    $E: Type
    ev: Event E
    target: EntityId
    $RP: Region
    payload: ptr RP E
-> EventResult
    with [/mem/Read RP, /mem/Write RP, GroutEvents]
```

Synchronously fire `ev` on `target` only (`Propagation.selfOnly ()`).

### `fireUp`

```tess
fireUp : fun
    $E: Type
    ev: Event E
    target: EntityId
    $RP: Region
    payload: ptr RP E
    r0: Relation
-> EventResult
    with [/mem/Read RP, /mem/Write RP, GroutEvents]
```

Synchronously fire `ev` bubbling up one relationship `r0` (including `target`).

### `fireUpExcludeSelf`

```tess
fireUpExcludeSelf : fun
    $E: Type
    ev: Event E
    target: EntityId
    $RP: Region
    payload: ptr RP E
    r0: Relation
-> EventResult
    with [/mem/Read RP, /mem/Write RP, GroutEvents]
```

Synchronously fire `ev` bubbling up one relationship `r0`, excluding `target` itself.

### `modIdHash`

```tess
modIdHash : fun $Rm: Region, mod_id: ptr Rm slice U8 -> U64 with [/mem/Read Rm]
```

Compute the canonical 64-bit FNV-1a hash matching `ModReloadedEvent.mod_id_hash`.

### `on`

```tess
on : fun
    $CompT: Type
    comp: Component CompT
    $EvT: Type
    ev: Event EvT
    prio: I32
    handler: ptr 'Constant (fun EntityId, ptr 'Shared CompT, ptr 'Shared EvT -> EventResult with [/ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, GroutEcs, GroutEvents])
-> ()
    with [/ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, GroutEvents]
```

Register a typed component event handler.

### `onGlobal`

```tess
onGlobal : fun
    $EvT: Type
    ev: Event EvT
    prio: I32
    handler: ptr 'Constant (fun ptr 'Shared EvT -> EventResult with [/ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, GroutEcs, GroutEvents])
-> ()
    with [/ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, GroutEvents]
```

Register a typed world-level (global) event handler.

### `onGlobalWith`

```tess
onGlobalWith : fun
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

### `onTag`

```tess
onTag : fun
    $CompT: Type
    comp: Component CompT
    $EvT: Type
    ev: Event EvT
    prio: I32
    handler: ptr 'Constant (fun EntityId, ptr 'Shared EvT -> EventResult with [/ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, GroutEcs, GroutEvents])
-> ()
    with [/ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, GroutEvents]
```

Register a typed zero-sized tag component event handler.

### `onWith`

```tess
onWith : fun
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

### `queuedCount`

```tess
queuedCount : fun $E: Type, ev: Event E, cursor: EventCursor -> U32
    with [GroutEvents]
```

Return the number of unread queued events for `ev` starting at `cursor`.

### `read`

```tess
read : fun
    $E: Type
    ev: Event E
    $Rc: Region
    cursor: ptr Rc EventCursor
    $Rest: Row
    body: (fun E -> () with [...Rest])
-> U32
    with [/mem/Read Rc, /mem/Write Rc, GroutEvents, ...Rest]
```

Iterate all unread queued events for `ev`, advancing `cursor` automatically.

### `register`

```tess
register : fun -> EngineEvents with [/ctrl/Err, GroutEcs]
```

Idempotently register or look up all built-in Mosaic `EngineEvents` through `GroutEcs`.

### `registerOnWorld`

```tess
registerOnWorld : fun
    $Rw: Region
    $RM: Region
    $RSlab: Region
    world: ptr Rw (World RM RSlab)
-> EngineEvents
    with [/ctrl/Err, /mem/Read Rw, /mem/Read RM, /mem/Write RM, Alloc RM]
```

Idempotently register all built-in Mosaic `EngineEvents` directly on a concrete host `World`.

### `resetHandlers`

```tess
resetHandlers : fun -> () with [/mem/Read 'Shared, /mem/Write 'Shared]
```

Clear all local SDK event dispatch slots (used in native tests or manual re-registration).

### `send`

```tess
send : fun $E: Type, ev: Event E, value: E -> () with [GroutEvents]
```

Enqueue a typed event onto the double-buffered per-frame event channel for `ev`.


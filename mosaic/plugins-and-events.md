# Mosaic Plugins & Event System

Mosaic pairs Layer 1's capability-gated Wasmtime embedding (`EnvBuilder`, Hook Chains, and Schema v2 `tess.abi`) with Layer 2's Multi-World ECS, `ModOrchestrator`, and `/mosaic/events`. The result is a single programming model where host code and sandboxed Wasm32 extensions compile from identical Tess source files and interact through typed events rather than ad-hoc string callbacks.

## `PluginHost` and Capability Isolation

`PluginHost` (`mosaic/src/plugin/host.tess`) wraps `/grout/host/WasmHost`, attaches Mosaic's `"mosaic.render"` boundary capability (`RenderQueue 'C`), and drives automatic `EngineEvents` emission every frame.

Because every guest's required capabilities are declared statically in its `tess.abi` manifest, the host grants only the permissions a mod actually needs and rejects unauthorized imports deterministically at load time.

### Standard Policy Presets

| Preset | Allowed Capabilities | Denied Capabilities | Typical Role |
|---|---|---|---|
| `gameplayModPolicy ()` | `grout.ecs`, `grout.ecs.slab`, `grout.events`, `grout.time`, `grout.mod`, `tess.hook`, `("grout", "ecs")` RW | `grout.input`, `grout.gfx`, `mosaic.render` | Pure rules and behavior mods (combat rules, status effects, hooks) |
| `gameplayPluginPolicy ()` | All of `gameplayModPolicy` + `grout.input` | `grout.gfx`, `mosaic.render` | Player-controlled gameplay and AI simulation mods |
| `appPluginPolicy ()` | All Layer 2 capabilities + `mosaic.render` | None | Render, camera, and UI mods submitting 2D quads |

### The `"mosaic.render"` Boundary Effect

Mods that hold the `"mosaic.render"` capability submit quads and camera updates through `mosaic/src/sdk/render.tess`:

```tess noplay
public Render = effect [/attr/abi "mosaic.render"].
    setClearColor : fun r: F32, g: F32, b: F32, a: F32 -> ()
    setCamera : fun x: F32, y: F32, zoom: F32 -> ()
    submitQuadRaw : fun q_bytes: ptr $R slice U8 -> () with [/mem/Read R]
    viewportWidth : fun () -> U32
    viewportHeight : fun () -> U32
    atlasImage : fun () -> U32
    whiteImage : fun () -> U32
    defaultSampler : fun () -> U32
```

Higher-level wrappers (`setClearColor`, `setCamera`, `submitQuad`, `submitRect`, `viewportSize`, `atlasImage`, `whiteImage`, `defaultSampler`) compile to Wasm32 imports in sandboxed builds and to direct `where` handlers (`runRender` and `PluginHost.runAllNative`) in native builds.

### Mod Lifecycle and Safe Hot Reload

Every Wasm32 mod embeds a declarative `mod.data.tess` (`tess.mod`) manifest alongside its Schema v2 `tess.abi` section:

1. **DAG dependency linking:** `ModOrchestrator` topologically sorts mods by SemVer dependencies and wires direct cross-guest ABI capabilities.
2. **Staged initialization:** `bootstrap ()` executes `mod_declare`, then `mod_wire`, then `mod_ready` across all mods in topological order. Separating schema declaration from handler wiring lets mutually interacting mods bind each other's components and events without cyclic module links.
3. **Transactional hot reload:** `GuestReloader` (`PluginHost.pollHotReloads` and `reloadModNow`) recompiles modified mods in-process through `EmbedCompiler`, checks ABI compatibility against live schemas (`validateReload`), instantiates the replacement on an isolated linker, deactivates prior event handlers and hooks by `owner_id`, commits the swap atomically, and rolls back if compilation or ABI validation fails.

## The Mosaic Event System (`/mosaic/events`)

Different engine interactions have different timing and ownership needs. A combat damage modifier needs to intercept and mutate a hit synchronously before health is subtracted, whereas a key-press listener should never miss an event just because its mod ticked after input polling.

`/mosaic/events` (`mosaic/src/events.tess`) builds on Layer 2's `EventBus` and `GroutEvents` (`effect [/attr/abi "grout.events"]`) to cover all three patterns with identical APIs across native host code and Wasm32 mods:

1. **Synchronous hierarchical component cascades:** Archetype-cached, prioritized, relation-propagated events that mutate a payload in place with `.continue`, `.stop`, and `.veto` control flow (for example damage reduction, movement checks, or visual tint stacks).
2. **Synchronous global (world-level) events:** Entity-less broadcast handlers ordered by `(priority, registration_order)` with `.continue`, `.stop`, and `.veto` control flow and automatic `owner_id` cleanup on mod unload.
3. **Double-buffered cursor-tracked queued event channels:** Decoupled producer/consumer channels where multiple independent readers consume events across frames without stealing from each other or depending on system execution order.

### The `"grout.events"` Boundary Effect ABI

```tess noplay
public GroutEvents = effect [/attr/abi "grout.events"].
    onEvent : fun comp_id: ComponentId, ev_id: EventId, prio: Priority, slot: U32, comp_size: U32, ev_size: U32 -> ()
    onGlobalEvent : fun ev_id: EventId, prio: Priority, slot: U32, ev_size: U32 -> ()
    fireRaw : fun ev_id: EventId, target: EntityId, payload: ptr $Rp slice U8, prop: ptr $Rq slice U8 -> U32
        with [/mem/ReadWrite Rp, /mem/Read Rq]
    fireGlobalRaw : fun ev_id: EventId, payload: ptr $Rp slice U8 -> U32
        with [/mem/ReadWrite Rp]
    sendRaw : fun ev_id: EventId, payload: ptr $Rp slice U8 -> ()
        with [/mem/Read Rp]
    readCount : fun ev_id: EventId, since_seq: U64 -> U32
    readAt : fun ev_id: EventId, since_seq: U64, idx: U32, out_buf: ptr $Ro slice U8 -> U64
        with [/mem/Write Ro]
    clearQueue : fun ev_id: EventId -> ()
```

Any Wasm32 mod that registers component or global handlers exports a single one-line trampoline that dispatches both component handlers (`comp_addr != 0`) and global/tag handlers (`comp_addr == 0`):

```tess noplay
public grout_dispatch_event = /mosaic/events/dispatch
```

### Stateful Handlers (`Ev/onWith` and `Ev/onGlobalWith`)

Handlers frequently need access to the mod's registered component and event handles. Passing a typed `'Shared` state pointer (such as `@g_handles`) directly into `Ev/onWith` or `Ev/onGlobalWith` keeps callback signatures clean and strongly typed:

```tess noplay
Ev = /mosaic/events
Ecs = /grout/ecs

private g_handles : MyHandles = shared undefined

public armorDamage : Ev/StatefulHandlerFn Armor BeforeApplyDamage MyHandles = fun _entity, armor, ev, h.
    def_v = armor.defense
    ev.amount <- if ev.amount > def_v. ev.amount - def_v else 0
    when armor.thorns > 0, ev.attacker_raw != 0.
        attacker = Ecs/EntityId ev.attacker_raw
        when Ecs/sdkRead attacker h.hp_c is val ahp.
            _ = Ecs/sdkWrite attacker h.hp_c Health{ .hp = ahp.hp - armor.thorns, .max_hp = ahp.max_hp }
    .continue

public mod_wire = fun () -> () with [Ecs/GroutEcs, Ecs/GroutEvents, /mem/ReadWrite 'Shared, /ctrl/Err].
    Ev/resetHandlers ()
    g_handles <- registerHandles ()
    Ev/onWith g_handles.armor_c g_handles.dmg_ev Ev/priority_early @g_handles armorDamage
```

Inside both native (`nativeEventTrampoline`) and Wasm32 handlers, callbacks have full access to `GroutEcs` (`sdkSpawn`, `sdkDespawn`, `sdkAdd`, `sdkRemove`, `sdkRead`, `sdkWrite`, `sdkHas`, `sdkReadResource`, `sdkLink`, `sdkUnlink`, `sdkEntityCount`) and `GroutEvents` (re-entrant `Ev/fire*`, `Ev/fireGlobal`, `Ev/send`, `Ev/read`).

### Synchronous Hierarchical and Global Firing

| Helper | Semantics |
|---|---|
| `Ev/fire ev target @payload prop` | Synchronous dispatch with an explicit `Propagation` policy |
| `Ev/fireSelf ev target @payload` | Fires only on `target` (`Propagation.selfOnly ()`) |
| `Ev/fireDown ev target @payload rel` | Cascades down incoming edges of `rel` (such as equipment or status effects) |
| `Ev/fireDown2 ev target @payload r0 r1` | Cascades down two relations in cycle-safe BFS order |
| `Ev/fireUp ev target @payload rel` | Bubbles up outgoing edges of `rel`, including `target` |
| `Ev/fireUpExcludeSelf ev target @payload rel` | Bubbles up outgoing edges of `rel`, skipping `target` |
| `Ev/fireGlobal ev @payload` | Fires world-level global handlers registered with `Ev/onGlobal` or `Ev/onGlobalWith` |

Every synchronous fire returns an `EventResult`:

- `.continue`: keep running remaining handlers and propagation hops.
- `.stop`: halt remaining handlers and propagation (event handled, not rejected).
- `.veto`: halt remaining handlers and propagation and signal rejection to the caller.

Handlers run in ascending `Priority` (`priority_first = -1000`, `priority_early = -100`, `priority_normal = 0`, `priority_late = 100`, `priority_last = 1000`) with deterministic registration-order tie-breaking.

### Double-Buffered Queued Event Channels

Each `EventId` owns an independent double-buffered queue (`prev` and `curr`) stamped with a monotonic 64-bit sequence counter (`next_seq`):

- **Two-frame visibility:** At the start of each frame, `PluginHost.beginFrame` calls `world.swapEventQueues ()`, clearing the older `prev` buffer and promoting `curr` to `prev` with no heap deallocation. Every sent event stays readable for a full two-frame window regardless of mod tick order.
- **Independent multi-reader cursors:** Each consumer keeps its own `EventCursor` (or `Ev/EventReader T`). Calling `reader.read` yields only events with `seq >= cursor` and advances `cursor` automatically, so multiple host systems and Wasm32 mods can observe the same event stream independently:

```tess noplay
private g_key_reader : Ev/EventReader Ev/KeyEvent = shared (Ev/EventReader Ev/KeyEvent).init ((Ev/Event Ev/KeyEvent).fromId (Ev/EventId 0))

;; Inside mod_declare:
eng = Ev/register ()
g_key_reader <- (Ev/EventReader Ev/KeyEvent).init eng.key

;; Inside on_tick:
_ = (@g_key_reader).read. fun ke.
    when ke.pressed, ke.key == /grout/window/key_space.
        ;; trigger jump or projectile
        ()
```

## Built-In Portable `EngineEvents`

`PluginHost.init` registers 8 canonical engine and lifecycle events on the simulation world automatically. Mods bind the exact same handles via `eng = /mosaic/events/register ()`, and host code reads them via `host.engineEvents ()`. Every payload satisfies `[/refl/isPortableLayout]` for identical native and Wasm32 memory layouts:

| Handle Field | Registered Name | Payload Type | Emitted When | Delivery |
|---|---|---|---|---|
| `frame_begin` | `"mosaic.event.FrameBegin"` | `FrameBeginEvent` (`frame`, `dt`, `elapsed`, `now_ns`, `viewport_w`, `viewport_h`) | `PluginHost.beginFrame` | Queued + Global fire |
| `frame_end` | `"mosaic.event.FrameEnd"` | `FrameEndEvent` (`frame`, `dt`, `drawn_quads`, `alloc_used_bytes`) | `PluginHost.endFrame` | Queued + Global fire |
| `window_resize` | `"mosaic.event.WindowResize"` | `WindowResizeEvent` (`width`, `height`, `prev_width`, `prev_height`) | `PluginHost.beginFrame` on viewport change | Queued + Global fire |
| `key` | `"mosaic.event.Key"` | `KeyEvent` (`key`, `pressed`, `down`, `released`) | `PluginHost.beginFrame` on key edge transitions | Queued |
| `mouse_button` | `"mosaic.event.MouseButton"` | `MouseButtonEvent` (`button`, `pressed`, `released`, `x`, `y`) | `PluginHost.beginFrame` on button edge transitions | Queued |
| `mouse_scroll` | `"mosaic.event.MouseScroll"` | `MouseScrollEvent` (`scroll_x`, `scroll_y`, `x`, `y`) | `PluginHost.beginFrame` when scroll delta is non-zero | Queued |
| `mod_reloaded` | `"mosaic.event.ModReloaded"` | `ModReloadedEvent` (`mod_id_hash`, `generation`, `outcome`, `shaders_swapped`) | `PluginHost.pollHotReloads` / `reloadModNow` | Queued + Global fire |
| `asset_reloaded` | `"mosaic.event.AssetReloaded"` | `AssetReloadedEvent` (`mount_id`, `generation`, `outcome`) | `PluginHost.pollAssetReloads` | Queued + Global fire |

Use `/mosaic/events/modIdHash "my.mod.id"` to match `ModReloadedEvent.mod_id_hash` without allocating strings across the Wasm boundary.

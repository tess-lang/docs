# Mosaic Plugin & Event Specification

Mosaic combines Layer 1's capability-gated Wasmtime embedding (`EnvBuilder`, Hook Chains, Schema v2 `tess.abi`), Layer 2's Multi-World ECS and two-tier `ModOrchestrator` (`/grout/mod`), and Mosaic's reworked unified event system (`/mosaic/events`) so host systems and sandboxed Wasm32 extensions share **identical source code and event ergonomics**.

---

## 1. `PluginHost` & Capability Isolation

`PluginHost` (`mosaic/src/plugin/host.tess`) wraps `/grout/host/WasmHost` and attaches Mosaic's `"mosaic.render"` boundary capability (`RenderQueue 'C`) plus automatic `EngineEvents` tracking.

### Standard Policy Presets

| Preset | Allowed Capabilities | Denied Capabilities | Typical Role |
|---|---|---|---|
| `gameplayModPolicy ()` | `grout.ecs`, `grout.ecs.slab`, `grout.events`, `grout.time`, `grout.mod`, `tess.hook`, `("grout", "ecs")` RW | `grout.input`, `grout.gfx`, `mosaic.render` | Pure rules/behavior mods (damage, status effects, hooks) |
| `gameplayPluginPolicy ()` | All of `gameplayModPolicy` + `grout.input` | `grout.gfx`, `mosaic.render` | Player-controlled gameplay & AI simulation mods |
| `appPluginPolicy ()` | All Layer 2 caps + `mosaic.render` | None | Render/UI/camera mods submitting quads |

Unauthorized capability imports are rejected deterministically at instantiation time by Layer 1's `EnvBuilder`.

### `"mosaic.render"` Boundary Effect (`mosaic/src/sdk/render.tess`)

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

Ergonomic wrappers (`setClearColor`, `setCamera`, `submitQuad`, `submitRect`, `viewportSize`, `atlasImage`, `whiteImage`, `defaultSampler`) compile identically to Wasm32 imports and to zero-overhead native `where` handlers (`runRender` / `PluginHost.runAllNative`).

### Mod Lifecycle & Reload Safety

Every Wasm32 mod embeds a declarative `mod.data.tess` (`tess.mod`) manifest and Schema v2 `tess.abi` section:

1. **Tier-1 DAG resolution:** `ModOrchestrator` topologically sorts mods by SemVer dependencies and wires direct cross-guest ABI capabilities.
2. **Tier-2 staged registration:** `bootstrap ()` executes `mod_declare` → `mod_wire` → `mod_ready` across all mods in topological order, avoiding cyclic linking while allowing mutual ECS/event/hook interactions.
3. **Live hot reload:** `GuestReloader` (`PluginHost.pollHotReloads` / `reloadModNow`) recompiles modified mods in-process via `EmbedCompiler`, verifies ABI compatibility against live schemas (`validateReload`), stages the candidate Wasm instance on an isolated linker, deactivates prior event handlers and hooks by `owner_id`, commits the swap atomically, and rolls back if compilation or ABI verification fails.

---

## 2. Reworked Mosaic Event System (`/mosaic/events`)

`/mosaic/events` (`mosaic/src/events.tess`) builds on Layer 2's extended `EventBus` and `GroutEvents` (`effect [/attr/abi "grout.events"]`) to provide **three complementary event patterns** with identical APIs across native host code and Wasm32 mods:

1. **Synchronous Hierarchical Component Cascades** — archetype-cached, prioritized, relation-propagated, in-place mutable events with `.continue` / `.stop` / `.veto` control flow (combat modifiers, movement permission checks, visual tint stacks).
2. **Synchronous Global (World-Level) Events** — entity-less world broadcast handlers ordered by `(priority, registration_order)` with `.continue` / `.stop` / `.veto` control flow and automatic `owner_id` cleanup.
3. **Double-Buffered Cursor-Tracked Queued Event Channels** — decoupled producer/consumer per-frame event queues where multiple independent readers consume events without stealing from each other or losing events to system tick ordering.

### 2.1 `"grout.events"` Boundary Effect ABI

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

Wasm32 mods that register component or global handlers export a single one-line trampoline:

```tess noplay
public grout_dispatch_event = /mosaic/events/dispatch
```

Both component handlers (`comp_addr != 0`) and global/tag handlers (`comp_addr == 0`) dispatch through this single export.

### 2.2 Stateful Handlers (`Ev/onWith` & `Ev/onGlobalWith`)

Instead of mirroring raw `U32` component/event IDs into global `shared` variables, mods pass a typed `'Shared` state pointer (such as their registered handle bundle `@g_handles`) directly at registration time:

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

### 2.3 Synchronous Hierarchical & Global Firing

| Helper | Semantics |
|---|---|
| `Ev/fire ev target @payload prop` | Synchronous dispatch with explicit `Propagation` |
| `Ev/fireSelf ev target @payload` | Fires only on `target` (`Propagation.selfOnly ()`) |
| `Ev/fireDown ev target @payload rel` | Cascades down incoming edges of `rel` (e.g. equipment, status effects) |
| `Ev/fireDown2 ev target @payload r0 r1` | Cascades down two relations in BFS order (cycle-safe) |
| `Ev/fireUp ev target @payload rel` | Bubbles up outgoing edges of `rel` (including `target`) |
| `Ev/fireUpExcludeSelf ev target @payload rel` | Bubbles up outgoing edges of `rel`, skipping `target` |
| `Ev/fireGlobal ev @payload` | Fires world-level global handlers registered via `Ev/onGlobal` / `Ev/onGlobalWith` |

Every synchronous fire returns an `EventResult`:
- `.continue` — keep running remaining handlers and propagation hops.
- `.stop` — halt remaining handlers/propagation (consumed, not vetoed).
- `.veto` — halt remaining handlers/propagation and report rejection to the caller.

Handlers execute in ascending `Priority` (`priority_first = -1000`, `priority_early = -100`, `priority_normal = 0`, `priority_late = 100`, `priority_last = 1000`) with deterministic registration-order tie-breaking.

### 2.4 Double-Buffered Queued Event Channels (`Ev/send` & `Ev/EventReader`)

Each `EventId` has an independent double-buffered channel (`prev` + `curr` buffers) with a monotonic 64-bit sequence counter (`next_seq`):

- **Double-buffer lifecycle:** `WasmHost.advanceFrame` (called automatically by `PluginHost.beginFrame`) calls `world.swapEventQueues ()`, clearing old `prev` and swapping `curr` → `prev` with zero heap deallocation. Every emitted event therefore remains visible for a **full two-frame window** regardless of mod topological execution order.
- **Multi-reader cursors:** Each consumer maintains its own `EventCursor` (or `Ev/EventReader T`). Calling `reader.read` delivers only events with `seq >= cursor` and advances `cursor` automatically, so multiple independent host systems and Wasm32 mods can read the same channel without duplicates or interference:

```tess noplay
private g_key_reader : Ev/EventReader Ev/KeyEvent = shared (Ev/EventReader Ev/KeyEvent).init ((Ev/Event Ev/KeyEvent).fromId (Ev/EventId 0))

;; Inside mod_declare:
eng = Ev/register ()
g_key_reader <- (Ev/EventReader Ev/KeyEvent).init eng.key

;; Inside on_tick:
_ = (@g_key_reader).read. fun ke.
    when ke.pressed, ke.key == /grout/window/key_space.
        ;; handle jump / fire trigger
        ()
```

---

## 3. Built-In Portable `EngineEvents`

`PluginHost.init` automatically registers all 8 canonical engine/lifecycle events on the simulation world. Mods bind the exact same handles via `eng = /mosaic/events/register ()`, and hosts access them via `host.engineEvents ()`. Every payload satisfies `[/refl/isPortableLayout]` for identical native and Wasm32 layouts.

| Handle Field | Registered Name | Payload Type | Emitted When | Delivery |
|---|---|---|---|---|
| `frame_begin` | `"mosaic.event.FrameBegin"` | `FrameBeginEvent` (`frame`, `dt`, `elapsed`, `now_ns`, `viewport_w`, `viewport_h`) | `PluginHost.beginFrame` | Queued + Global fire |
| `frame_end` | `"mosaic.event.FrameEnd"` | `FrameEndEvent` (`frame`, `dt`, `drawn_quads`, `alloc_used_bytes`) | `PluginHost.endFrame` | Queued + Global fire |
| `window_resize` | `"mosaic.event.WindowResize"` | `WindowResizeEvent` (`width`, `height`, `prev_width`, `prev_height`) | `PluginHost.beginFrame` on viewport change | Queued + Global fire |
| `key` | `"mosaic.event.Key"` | `KeyEvent` (`key`, `pressed`, `down`, `released`) | `PluginHost.beginFrame` on key edge transitions | Queued |
| `mouse_button` | `"mosaic.event.MouseButton"` | `MouseButtonEvent` (`button`, `pressed`, `released`, `x`, `y`) | `PluginHost.beginFrame` on button edge transitions | Queued |
| `mouse_scroll` | `"mosaic.event.MouseScroll"` | `MouseScrollEvent` (`scroll_x`, `scroll_y`, `x`, `y`) | `PluginHost.beginFrame` when scroll delta != 0 | Queued |
| `mod_reloaded` | `"mosaic.event.ModReloaded"` | `ModReloadedEvent` (`mod_id_hash`, `generation`, `outcome`, `shaders_swapped`) | `PluginHost.pollHotReloads` / `reloadModNow` | Queued + Global fire |
| `asset_reloaded` | `"mosaic.event.AssetReloaded"` | `AssetReloadedEvent` (`mount_id`, `generation`, `outcome`) | `PluginHost.pollAssetReloads` | Queued + Global fire |

Use `/mosaic/events/modIdHash "my.mod.id"` to match `ModReloadedEvent.mod_id_hash` without allocating strings across the Wasm boundary.

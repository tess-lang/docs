# Module `/mosaic/server`

Headless Layer 3 multiplayer server runtime (`/mosaic/server`) with zero GLFW/Vulkan dependencies.

Owns a heap-pinned `/grout/net/NetServer 'C`, a standalone `/grout/ecs/World 'C 'Ecs`, and a
deterministic fixed-timestep accumulator (`SnapshotClock`). Runs identically as a standalone
dedicated server (`runLoop`) or embedded non-blockingly inside a Listen-Server client (`step`).

| Item | Kind | Summary |
| --- | --- | --- |
| [`Server`](#server) | Type | Headless Layer 3 multiplayer server managing network peers, ECS world state, and fixed simulation ticks. |
| [`ServerConfig`](#serverconfig) | Type | Configuration for a headless `mosaic/Server` instance. |
| [`ServerTickCtx`](#servertickctx) | Type | Per-tick context passed to `Server.step` / `Server.runLoop` simulation callbacks. |

## Types

### `Server`

```tess
Server = newtype struct { .net_box: opt ptr 'C slice (NetServer 'C) = null, .world_box: opt ptr 'C slice (World 'C 'Ecs) = null, .clock: SnapshotClock = SnapshotClock { .sim_hz: 60, .snapshot_hz: 20, .interp_delay_ms: 100 }, .tick_num: U32 = 0, .max_fixed_steps: U32 = 8, .last_step_ms: U64 = 0, .has_stepped: Bool = false, .accum_sec: F32 = 0.0, .running: Bool = true }
```

Headless Layer 3 multiplayer server managing network peers, ECS world state, and fixed simulation ticks.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.net_box` | `opt ptr 'C slice (NetServer 'C)` | Heap-pinned `NetServer 'C` (`1`-element slice for pointer stability). |
| `.world_box` | `opt ptr 'C slice (World 'C 'Ecs)` | Heap-pinned headless `World 'C 'Ecs` (`1`-element slice for pointer stability). |
| `.clock` | `SnapshotClock` | Simulation and snapshot cadence configuration. |
| `.tick_num` | `U32` | Current authoritative tick counter. |
| `.max_fixed_steps` | `U32` | Maximum fixed steps per `step` call. |
| `.last_step_ms` | `U64` | Previous `step` timestamp in milliseconds. |
| `.has_stepped` | `Bool` | Whether `step` has been invoked at least once. |
| `.accum_sec` | `F32` | Residual fractional time accumulator in seconds. |
| `.running` | `Bool` | Active flag controlling `runLoop`. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun cfg: ServerConfig -> Server with [/ctrl/Err, Alloc 'C, /mem/Read 'C, /mem/Write 'C, Net 'C]` | Bind a headless `Server` using `cfg` (no windowing or GPU initialization). |
| `deinit` | `fun $R: Region, self: ptr R Server -> () with [/mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C, Net 'C]` | Disconnect all active peers, close the server socket, and release ECS world memory. |
| `netPtr` | `fun $R: Region, self: ptr R Server -> ptr 'C (NetServer 'C) with [/ctrl/Err, /mem/Read R]` | Borrow the underlying heap-pinned `NetServer 'C`. |
| `worldPtr` | `fun $R: Region, self: ptr R Server -> ptr 'C (World 'C 'Ecs) with [/ctrl/Err, /mem/Read R]` | Borrow the server's headless ECS simulation `World 'C 'Ecs`. |
| `localAddr` | `fun $R: Region, self: ptr R Server -> SocketAddr with [/ctrl/Err, /mem/Read R, /mem/Read 'C, Net 'C]` | Return the bound local socket address. |
| `localPort` | `fun $R: Region, self: ptr R Server -> U16 with [/ctrl/Err, /mem/Read R, /mem/Read 'C, Net 'C]` | Return the bound local UDP port (useful when binding with `.port = 0`). |
| `connectedCount` | `fun $R: Region, self: ptr R Server -> USize with [/mem/Read R, /mem/Read 'C]` | Return the number of currently connected peers. |
| `tickNumber` | `fun $R: Region, self: ptr R Server -> U32 with [/mem/Read R]` | Return the current authoritative simulation tick number. |
| `stop` | `fun $R: Region, self: ptr R Server -> () with [/mem/Read R, /mem/Write R]` | Signal `runLoop` to exit cleanly after the current step. |
| `isRunning` | `fun $R: Region, self: ptr R Server -> Bool with [/mem/Read R]` | Return `true` while the server has not been stopped. |
| `step` | `fun $R: Region, self: ptr R Server, now_ms: U64, $RestEv: Row, on_event: (fun ptr 'C (NetServer 'C), ptr 'C (World 'C 'Ecs), ptr 'C (ServerEvent 'C), U64 -> () with [/ctrl/Err, Alloc 'C, /mem/Read 'C, /mem/Write 'C, Net 'C, ...RestEv]), $RestTk: Row, on_tick: (fun ServerTickCtx -> () with [/ctrl/Err, Alloc 'C, /mem/Read 'C, /mem/Write 'C, Net 'C, ...RestTk]) -> U32 with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C, Net 'C, ...RestTk, ...RestEv]` | Perform one non-blocking server advance at `now_ms`: drains network I/O, dispatches all peer/message events to `on_event`, and executes fixed-rate simulation ticks via `on_tick`. Returns ticks executed. |
| `runLoop` | `fun $R: Region, self: ptr R Server, $RestEv: Row, on_event: (fun ptr 'C (NetServer 'C), ptr 'C (World 'C 'Ecs), ptr 'C (ServerEvent 'C), U64 -> () with [/ctrl/Err, Alloc 'C, /mem/Read 'C, /mem/Write 'C, Net 'C, ...RestEv]), $RestTk: Row, on_tick: (fun ServerTickCtx -> () with [/ctrl/Err, Alloc 'C, /mem/Read 'C, /mem/Write 'C, Net 'C, ...RestTk]) -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C, Clock, Net 'C, ...RestEv, ...RestTk]` | Run a blocking dedicated-server main loop until `self.stop ()` is called. |

### `ServerConfig`

```tess
ServerConfig = ServerConfig
```

Configuration for a headless `mosaic/Server` instance.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.bind_host` | `str 'Constant` | IPv4/IPv6 bind address (`"0.0.0.0"` for all interfaces, `"127.0.0.1"` for loopback). |
| `.port` | `U16` | UDP listen port (`0` selects an OS-assigned ephemeral port). |
| `.tick_hz` | `U32` | Authoritative simulation tick frequency in Hz. |
| `.snapshot_hz` | `U32` | State snapshot broadcast frequency in Hz. |
| `.max_peers` | `U32` | Maximum simultaneously connected peers. |
| `.max_fixed_steps` | `U32` | Upper bound on fixed simulation ticks executed per `step` call (spiral-of-death guard). |
| `.channel_cfg` | `ChannelConfig` | Underlying reliable/unreliable UDP game channel configuration. |

### `ServerTickCtx`

```tess
ServerTickCtx = ServerTickCtx
```

Per-tick context passed to `Server.step` / `Server.runLoop` simulation callbacks.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.tick` | `U32` | Monotonic authoritative server simulation tick index. |
| `.dt` | `F32` | Fixed simulation timestep in seconds (`1.0 / tick_hz`). |
| `.now_ms` | `U64` | Current server timestamp in milliseconds. |
| `.emit_snapshot` | `Bool` | `true` when this tick falls on the configured snapshot emission cadence (`snapshot_hz`). |
| `.net` | `ptr 'C (NetServer 'C)` | Borrowed pointer to the server's active `NetServer 'C`. |
| `.world` | `ptr 'C (World 'C 'Ecs)` | Borrowed pointer to the server's headless ECS simulation `World 'C 'Ecs`. |


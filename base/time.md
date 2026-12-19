# Module `/time`

Signed 128-bit nanosecond durations, monotonic instants, UTC wall-clock timestamps,
and ambient `Clock` / `WallClock` effects (`/time/*`).

```tess
/time/host_clock.run. fun ().
    t0 = /time/now ()
    dt = /time/elapsed t0
    _ = dt.asMs ()
```

| Item | Kind | Summary |
| --- | --- | --- |
| [`Clock`](#clock) | Effect | Ambient tail-resumptive monotonic clock effect. |
| [`Duration`](#duration) | Type | Signed nanosecond duration (`I128`), immune to year-2262 overflow and subtraction underflow. |
| [`FixedClock`](#fixedclock) | Type | Deterministic constant-time monotonic clock handler for tests. |
| [`FixedWallClock`](#fixedwallclock) | Type | Deterministic constant-time UTC wall-clock handler for tests. |
| [`HostClock`](#hostclock) | Type | Host runtime monotonic clock handler backed by `/host/clockNow128`. |
| [`HostWallClock`](#hostwallclock) | Type | Host runtime UTC wall-clock handler backed by `/host/clockWallNs128`. |
| [`Instant`](#instant) | Type | Monotonic point in time measured in signed 128-bit nanoseconds. |
| [`StepClock`](#stepclock) | Type | Deterministic advancing monotonic clock handler for tests and replays. |
| [`Timestamp`](#timestamp) | Type | Wall-clock UTC timestamp in signed 128-bit nanoseconds since Unix epoch (`1970-01-01T00:00:00Z`). Supports pre-1970 negative timestamps and dates well past year 2262 with nanosecond precision. |
| [`WallClock`](#wallclock) | Effect | Ambient tail-resumptive UTC wall-clock effect. |
| [`elapsed`](#elapsed) | Function | Elapsed non-negative `Duration` since `earlier` via ambient `Clock`. |
| [`host_clock`](#host_clock) | Constant | Pre-instantiated host monotonic clock handler. |
| [`host_wall_clock`](#host_wall_clock) | Constant | Pre-instantiated host UTC wall-clock handler. |
| [`now`](#now) | Function | Query current monotonic `Instant` via ambient `Clock`. |
| [`nowNs`](#nowns) | Function | Query current monotonic timestamp in nanoseconds via ambient `Clock`. |
| [`sleep`](#sleep) | Function | Sleep for at least `d` duration (no-op for non-positive durations, ceiling millisecond resolution). |
| [`sleepMs`](#sleepms) | Function | Sleep for at least `ms` milliseconds. |
| [`wallNow`](#wallnow) | Function | Query current host UTC wall-clock `Timestamp`. |
| [`wallNowAmbient`](#wallnowambient) | Function | Query current UTC `Timestamp` via ambient `WallClock`. |
| [`wallNowNs`](#wallnowns) | Function | Query current host UTC wall-clock timestamp in signed 128-bit nanoseconds since Unix epoch. |

## Effects

### `Clock`

```tess
Clock = effect
```

Ambient tail-resumptive monotonic clock effect.

**Operations**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `nowNs` | `fun () -> I128` | Return the current monotonic timestamp in signed 128-bit nanoseconds. |

### `WallClock`

```tess
WallClock = effect
```

Ambient tail-resumptive UTC wall-clock effect.

**Operations**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `wallNowNs` | `fun () -> I128` | Return the current UTC wall-clock timestamp in signed 128-bit nanoseconds since Unix epoch. |

## Types

### `Duration`

```tess
Duration = newtype I128
```

Signed nanosecond duration (`I128`), immune to year-2262 overflow and subtraction underflow.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `zero` | `Duration` | Zero duration. |
| `fromNs` | `fun ns: I128 -> Duration` | Construct a `Duration` from nanoseconds. |
| `fromUs` | `fun us: I128 -> Duration` | Construct a `Duration` from microseconds. |
| `fromMs` | `fun ms: I128 -> Duration` | Construct a `Duration` from milliseconds. |
| `fromSecs` | `fun s: I128 -> Duration` | Construct a `Duration` from whole seconds. |
| `fromSecsF64` | `fun s: F64 -> Duration` | Construct a `Duration` from fractional seconds (truncated to nanoseconds). |
| `asNs` | `fun self: Duration -> I128` | Return total signed nanoseconds. |
| `asUs` | `fun self: Duration -> I128` | Return whole microseconds (truncated toward zero). |
| `asMs` | `fun self: Duration -> I128` | Return whole milliseconds (truncated toward zero). |
| `asSecs` | `fun self: Duration -> I128` | Return whole seconds (truncated toward zero). |
| `asMsF64` | `fun self: Duration -> F64` | Return duration as floating-point milliseconds. |
| `asSecsF64` | `fun self: Duration -> F64` | Return duration as floating-point seconds. |
| `isNegative` | `fun self: Duration -> Bool` | Return `true` when this duration is strictly negative. |
| `abs` | `fun self: Duration -> Duration` | Return the absolute (non-negative) magnitude of this duration. |
| `add` | `fun self: Duration, other: Duration -> Duration` | Add two durations. |
| `sub` | `fun self: Duration, other: Duration -> Duration` | Subtract `other` from `self` (may produce a negative duration). |
| `subSaturating` | `fun self: Duration, other: Duration -> Duration` | Subtract `other` from `self`, clamping negative results to `Duration.zero`. |
| `mul` | `fun self: Duration, k: I128 -> Duration` | Scale this duration by an integer factor. |
| `div` | `fun self: Duration, k: I128 -> Duration` | Divide this duration by a non-zero integer divisor. |

### `FixedClock`

```tess
FixedClock = newtype struct { .now_ns: I128 = 0 }
```

Deterministic constant-time monotonic clock handler for tests.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.now_ns` | `I128` | Constant monotonic nanosecond reading returned on every query. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun ns: I128 -> FixedClock` | Create a `FixedClock` fixed at `ns` nanoseconds. |
| `run` | `fun self: FixedClock, $O: Type, $Rest: Row, body: (fun () -> O with [Clock, ...Rest]) -> O with [...Rest]` | Execute `body` with `Clock` always returning `self.now_ns`. |

### `FixedWallClock`

```tess
FixedWallClock = newtype struct { .wall_ns: I128 = 0 }
```

Deterministic constant-time UTC wall-clock handler for tests.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.wall_ns` | `I128` | Constant UTC nanosecond timestamp returned on every query. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun ns: I128 -> FixedWallClock` | Create a `FixedWallClock` fixed at `ns` nanoseconds since Unix epoch. |
| `run` | `fun self: FixedWallClock, $O: Type, $Rest: Row, body: (fun () -> O with [WallClock, ...Rest]) -> O with [...Rest]` | Execute `body` with `WallClock` always returning `self.wall_ns`. |

### `HostClock`

```tess
HostClock = newtype ()
```

Host runtime monotonic clock handler backed by `/host/clockNow128`.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `run` | `fun self: HostClock, $O: Type, $Rest: Row, body: (fun () -> O with [Clock, ...Rest]) -> O with [/host/Interop, ...Rest]` | Execute `body` with `Clock` backed by the host monotonic clock. |

### `HostWallClock`

```tess
HostWallClock = newtype ()
```

Host runtime UTC wall-clock handler backed by `/host/clockWallNs128`.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `run` | `fun self: HostWallClock, $O: Type, $Rest: Row, body: (fun () -> O with [WallClock, ...Rest]) -> O with [/host/Interop, ...Rest]` | Execute `body` with `WallClock` backed by the host UTC wall clock. |

### `Instant`

```tess
Instant = newtype I128
```

Monotonic point in time measured in signed 128-bit nanoseconds.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `fromNs` | `fun ns: I128 -> Instant` | Construct an `Instant` from raw nanoseconds. |
| `asNs` | `fun self: Instant -> I128` | Return raw monotonic nanoseconds. |
| `since` | `fun self: Instant, earlier: Instant -> Duration` | Non-negative elapsed duration since `earlier` (clamped to `Duration.zero` if `self <= earlier`). |
| `diff` | `fun self: Instant, other: Instant -> Duration` | Signed duration difference `self - other` (negative when `self < other`). |
| `add` | `fun self: Instant, d: Duration -> Instant` | Advance this instant by duration `d`. |
| `sub` | `fun self: Instant, d: Duration -> Instant` | Shift this instant backward by duration `d`. |

### `StepClock`

```tess
StepClock = newtype struct { .now_ns: I128 = 0, .step_ns: I128 = 1 }
```

Deterministic advancing monotonic clock handler for tests and replays.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.now_ns` | `I128` | Next monotonic nanosecond reading to return. |
| `.step_ns` | `I128` | Nanosecond increment applied after each `Clock.nowNs` query. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun start_ns: I128, step_ns: I128 -> StepClock` | Create a `StepClock` starting at `start_ns` and advancing by `step_ns` per query. |
| `advance` | `fun $R: Region, self: ptr R StepClock, delta_ns: I128 -> () with [/mem/Write R, /mem/Read R]` | Advance the current clock reading by `delta_ns` nanoseconds. |
| `run` | `fun $R: Region, self: ptr R StepClock, $O: Type, $Rest: Row, body: (fun () -> O with [Clock, ...Rest]) -> O with [/mem/Write R, /mem/Read R, ...Rest]` | Execute `body` with `Clock` advancing by `self.step_ns` on every query. |

### `Timestamp`

```tess
Timestamp = newtype I128
```

Wall-clock UTC timestamp in signed 128-bit nanoseconds since Unix epoch (`1970-01-01T00:00:00Z`).
Supports pre-1970 negative timestamps and dates well past year 2262 with nanosecond precision.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `epoch` | `Timestamp` | Unix epoch (`1970-01-01T00:00:00Z`). |
| `fromNs` | `fun ns: I128 -> Timestamp` | Construct a `Timestamp` from signed nanoseconds since Unix epoch. |
| `fromSecs` | `fun s: I64 -> Timestamp` | Construct a `Timestamp` from signed seconds since Unix epoch. |
| `fromSecNsec` | `fun sec: I64, nsec: U32 -> Timestamp` | Construct a `Timestamp` from `(sec, nsec)` components (`0 <= nsec < 1_000_000_000`). |
| `asNs` | `fun self: Timestamp -> I128` | Return signed nanoseconds since Unix epoch. |
| `asSecs` | `fun self: Timestamp -> I64` | Return whole seconds since Unix epoch (floor-divided toward $-\infty$). |
| `subsecNanos` | `fun self: Timestamp -> U32` | Return the non-negative nanosecond offset within the second (`0 ..< 1_000_000_000`). |
| `since` | `fun self: Timestamp, other: Timestamp -> Duration` | Signed duration between `self` and `other` (`self - other`). |
| `add` | `fun self: Timestamp, d: Duration -> Timestamp` | Shift this timestamp forward by duration `d`. |
| `sub` | `fun self: Timestamp, d: Duration -> Timestamp` | Shift this timestamp backward by duration `d`. |

## Constants

### `host_clock`

```tess
host_clock : HostClock
```

Pre-instantiated host monotonic clock handler.

### `host_wall_clock`

```tess
host_wall_clock : HostWallClock
```

Pre-instantiated host UTC wall-clock handler.

## Functions

### `elapsed`

```tess
elapsed : fun earlier: Instant -> Duration with [Clock]
```

Elapsed non-negative `Duration` since `earlier` via ambient `Clock`.

### `now`

```tess
now : fun () -> Instant with [Clock]
```

Query current monotonic `Instant` via ambient `Clock`.

### `nowNs`

```tess
nowNs : fun () -> I128 with [Clock]
```

Query current monotonic timestamp in nanoseconds via ambient `Clock`.

### `sleep`

```tess
sleep : fun d: Duration -> () with [/host/Interop]
```

Sleep for at least `d` duration (no-op for non-positive durations, ceiling millisecond resolution).

### `sleepMs`

```tess
sleepMs : fun ms: U64 -> () with [/host/Interop]
```

Sleep for at least `ms` milliseconds.

### `wallNow`

```tess
wallNow : fun () -> Timestamp with [/host/Interop]
```

Query current host UTC wall-clock `Timestamp`.

### `wallNowAmbient`

```tess
wallNowAmbient : fun () -> Timestamp with [WallClock]
```

Query current UTC `Timestamp` via ambient `WallClock`.

### `wallNowNs`

```tess
wallNowNs : fun () -> I128 with [/host/Interop]
```

Query current host UTC wall-clock timestamp in signed 128-bit nanoseconds since Unix epoch.


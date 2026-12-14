# Module `/async`

Colorless cooperative async I/O and structured concurrency built on one-shot `/ctrl/Cont`
effects, OS readiness polling, non-blocking pipes, nurseries, and worker thread pools.

```tess
/time/host_clock.run. fun ().
    ans = /async/blockOn. fun ().
        /async/sleep (/time/Duration.fromMs 10)
        I32 42
    _ = ans
```

| Item | Kind | Summary |
| --- | --- | --- |
| [`Async`](#async) | Effect | Colorless cooperative async suspension effect. Functions using `with [Async]` compose transparently with ordinary synchronous code and `defer`/`unwind defer`. |
| [`AsyncEffects`](#asynceffects) | Type | Standard effect row available inside concurrent async child tasks. |
| [`FdWait`](#fdwait) | Type | Descriptor wait request with an optional monotonic deadline. |
| [`Nursery`](#nursery) | Type | Structured concurrency scope managing concurrent `Async` child tasks with automatic cancellation and join-on-exit. |
| [`POLL_ERROR`](#poll_error) | Constant | Readiness flag reported when a descriptor encounters hangup or error. |
| [`POLL_READ`](#poll_read) | Constant | Readiness interest bitmask constants for `Poller`. |
| [`POLL_WRITE`](#poll_write) | Constant | Readiness interest flag for writable descriptors. |
| [`Pipe`](#pipe) | Type | Non-blocking OS pipe with synchronous `try*` and cooperative `Async` read/write helpers. |
| [`PollEvent`](#pollevent) | Type | Readiness event returned by `Poller.wait`. |
| [`Poller`](#poller) | Type | OS readiness poller backed by `epoll` (Linux) or `kqueue` (macOS). |
| [`RaceResult`](#raceresult) | Type | Winner of a two-way `race` between concurrent async tasks. |
| [`SuspendReason`](#suspendreason) | Type | Reason an async computation suspended to its executor. |
| [`ThreadPool`](#threadpool) | Type | Fixed-size OS thread pool backed by a bounded MPMC work channel. |
| [`WakeResult`](#wakeresult) | Type | Outcome delivered when an executor resumes an `Async.suspend` continuation. |
| [`blockOn`](#blockon) | Function | Execute an async computation to completion on the current thread, preserving caller `Affinity` and ambient effects. |
| [`join2`](#join2) | Function | Run two async tasks concurrently and return `(a, b)`; if either unwinds, cancels the sibling immediately. |
| [`nursery`](#nursery-1) | Function | Run `body` inside a structured `Nursery R`; waits for all spawned tasks before returning, cancelling siblings if `body` or any child unwinds. |
| [`race`](#race) | Function | Run two async tasks concurrently, cancelling the loser (running its `unwind defer`) as soon as either finishes. |
| [`sleep`](#sleep) | Function | Suspend the current async task for duration `dur`. |
| [`sleepUntil`](#sleepuntil) | Function | Suspend the current async task until monotonic instant `deadline`. |
| [`waitReadable`](#waitreadable) | Function | Suspend until OS descriptor `fd` is readable. |
| [`waitWritable`](#waitwritable) | Function | Suspend until OS descriptor `fd` is writable. |
| [`withTimeout`](#withtimeout) | Function | Run `body` with a monotonic timeout `dur`; abandons the continuation (triggering `unwind defer`) and returns `null` if time expires. |
| [`yieldNow`](#yieldnow) | Function | Cooperatively yield execution back to the async executor. |

## Effects

### `Async`

```tess
Async = effect
```

Colorless cooperative async suspension effect.
Functions using `with [Async]` compose transparently with ordinary synchronous code and `defer`/`unwind defer`.

**Operations**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `suspend` | `fun SuspendReason, $T: Type, /ctrl/Cont WakeResult T -> T` | Suspend execution until the executor satisfies `reason` and resumes `k`. |

## Types

### `AsyncEffects`

```tess
AsyncEffects : Row
```

Standard effect row available inside concurrent async child tasks.

### `FdWait`

```tess
FdWait = FdWait
```

Descriptor wait request with an optional monotonic deadline.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.fd` | `I32` | OS file descriptor to wait on. |
| `.deadline` | `opt Instant` | Optional deadline after which the wait reports `.timed_out`. |

### `Nursery`

```tess
Nursery : fun R: Region -> Type
```

Structured concurrency scope managing concurrent `Async` child tasks with automatic cancellation and join-on-exit.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `cancel` | `fun $Rs: Region, self: ptr Rs (Nursery R) -> () with [/host/Interop, /mem/Read Rs, /mem/Read 'C, /mem/Write 'C]` | Request cancellation of all tasks running in this nursery. |
| `isCancelled` | `fun $Rs: Region, self: ptr Rs (Nursery R) -> Bool with [/host/Interop, /mem/Read Rs, /mem/Read 'C]` | Return `true` if this nursery has been cancelled. |
| `spawn` | `fun $Rs: Region, self: ptr Rs (Nursery R), $Arg: Type, arg: Arg, erase entry: (fun Arg -> () with AsyncEffects) -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R, /mem/Read 'C, /mem/Write 'C]` | Spawn a concurrent `Async` child task inside this nursery. If the child unwinds with `/ctrl/Err`, all sibling tasks are cancelled immediately and their `unwind defer` blocks run. |

### `Pipe`

```tess
Pipe = newtype private ...
```

Non-blocking OS pipe with synchronous `try*` and cooperative `Async` read/write helpers.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun () -> Pipe with [/host/Interop, /ctrl/Err]` | Create a new non-blocking OS pipe. |
| `deinit` | `fun $R: Region, self: ptr R Pipe -> () with [/host/Interop, /mem/Read R, /mem/Write R]` | Close both ends of the pipe if still open. |
| `closeRead` | `fun $R: Region, self: ptr R Pipe -> () with [/host/Interop, /mem/Read R, /mem/Write R]` | Close the read end of the pipe. |
| `closeWrite` | `fun $R: Region, self: ptr R Pipe -> () with [/host/Interop, /mem/Read R, /mem/Write R]` | Close the write end of the pipe. |
| `readFd` | `fun $R: Region, self: ptr R Pipe -> I32 with [/mem/Read R]` | Return the underlying read file descriptor. |
| `writeFd` | `fun $R: Region, self: ptr R Pipe -> I32 with [/mem/Read R]` | Return the underlying write file descriptor. |
| `tryRead` | `fun $Rp: Region, self: ptr Rp Pipe, $Rb: Region, dst: ptr Rb slice U8 -> opt USize with [/host/Interop, /ctrl/Err, /mem/Read Rp, /mem/Write Rb]` | Attempt a non-blocking read into `dst`; returns `null` if no bytes are currently available. |
| `tryWrite` | `fun $Rp: Region, self: ptr Rp Pipe, $Rb: Region, src: ptr Rb slice U8 -> opt USize with [/host/Interop, /ctrl/Err, /mem/Read Rp, /mem/Read Rb]` | Attempt a non-blocking write from `src`; returns `null` if the pipe buffer is currently full. |
| `readAsync` | `fun $Rp: Region, self: ptr Rp Pipe, $Rb: Region, dst: ptr Rb slice U8 -> USize with [/host/Interop, /ctrl/Err, /mem/Read Rp, /mem/Write Rb, Async]` | Cooperatively wait until readable and read bytes into `dst`. |
| `writeAsync` | `fun $Rp: Region, self: ptr Rp Pipe, $Rb: Region, src: ptr Rb slice U8 -> USize with [/host/Interop, /ctrl/Err, /mem/Read Rp, /mem/Read Rb, Async]` | Cooperatively wait until writable and write bytes from `src`. |

### `PollEvent`

```tess
PollEvent = PollEvent
```

Readiness event returned by `Poller.wait`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.token` | `U64` | Caller-supplied user token associated with the registered descriptor. |
| `.events` | `U32` | Bitmask of `POLL_READ`, `POLL_WRITE`, and `POLL_ERROR`. |
| `.pad` | `U32` | Padding to match the 16-byte C runtime layout. |

### `Poller`

```tess
Poller = newtype private ...
```

OS readiness poller backed by `epoll` (Linux) or `kqueue` (macOS).

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun () -> Poller with [/host/Interop, /ctrl/Err]` | Create a new OS readiness poller instance. |
| `deinit` | `fun $R: Region, self: ptr R Poller -> () with [/host/Interop, /mem/Read R, /mem/Write R]` | Close the underlying OS poller descriptor. |
| `add` | `fun $R: Region, self: ptr R Poller, fd: I32, events: U32, token: U64 -> () with [/host/Interop, /ctrl/Err, /mem/Read R]` | Register or update readiness interest `events` for `fd` with user `token`. |
| `remove` | `fun $R: Region, self: ptr R Poller, fd: I32 -> () with [/host/Interop, /mem/Read R]` | Remove `fd` from this poller. |
| `wait` | `fun $Rp: Region, self: ptr Rp Poller, $Ro: Region, out: ptr Ro slice PollEvent, timeout: opt Duration -> USize with [/host/Interop, /ctrl/Err, /mem/Read Rp, /mem/Write Ro]` | Block until events arrive or `timeout` expires, writing ready events into `out` and returning the count. |

### `RaceResult`

```tess
RaceResult : fun A: Type, B: Type -> Type
```

Winner of a two-way `race` between concurrent async tasks.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.first` | `A` | The first task completed first. |
| `.second` | `B` | The second task completed first. |

### `SuspendReason`

```tess
SuspendReason = SuspendReason
```

Reason an async computation suspended to its executor.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.yield_now` | `()` | Cooperatively yield to allow other tasks to make progress. |
| `.sleep_until` | `Instant` | Sleep until the specified monotonic instant. |
| `.fd_read` | `FdWait` | Wait until `fd` becomes readable (or optional deadline expires). |
| `.fd_write` | `FdWait` | Wait until `fd` becomes writable (or optional deadline expires). |

### `ThreadPool`

```tess
ThreadPool : fun R: Region -> Type
```

Fixed-size OS thread pool backed by a bounded MPMC work channel.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun worker_count: USize, queue_cap: USize -> ThreadPool R with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, Alloc R, /mem/Read 'C, /mem/Write 'C, Alloc 'C]` | Start a thread pool with `worker_count` OS worker threads (clamped to at least 1). |
| `submit` | `fun $Rp: Region, self: ptr Rp (ThreadPool R), $Arg: Type, arg: Arg, erase entry: (fun Arg -> () with ThreadEffects) -> Bool with [/host/Interop, /ctrl/Err, /mem/Read Rp, /mem/Read 'C, /mem/Write 'C]` | Submit a job `entry arg` to the thread pool; returns `false` if the pool has been shut down. |
| `deinit` | `fun $Rp: Region, self: ptr Rp (ThreadPool R) -> () with [/host/Interop, /mem/Read R, /mem/Read Rp, /mem/Write R, /mem/Write Rp, Alloc R, /mem/Read 'C, /mem/Write 'C, Alloc 'C]` | Close the work queue, wait for all queued jobs and worker threads to finish, and free pool resources. |

### `WakeResult`

```tess
WakeResult = WakeResult
```

Outcome delivered when an executor resumes an `Async.suspend` continuation.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.ready` |  | Requested timer, yield, or descriptor readiness completed. |
| `.timed_out` |  | Associated deadline expired before readiness occurred. |
| `.cancelled` |  | Enclosing task or nursery was cancelled. |

## Constants

### `POLL_ERROR`

```tess
POLL_ERROR : U32
```

Readiness flag reported when a descriptor encounters hangup or error.

### `POLL_READ`

```tess
POLL_READ : U32
```

Readiness interest bitmask constants for `Poller`.

### `POLL_WRITE`

```tess
POLL_WRITE : U32
```

Readiness interest flag for writable descriptors.

## Functions

### `blockOn`

```tess
blockOn : fun
    $O: Type
    $Rest: Row
    body: (fun () -> O with [Clock, Async, ...Rest])
-> O
    with [/host/Interop, Clock, ...Rest]
```

Execute an async computation to completion on the current thread, preserving caller `Affinity` and ambient effects.

### `join2`

```tess
join2 : fun
    $ArgA: Type
    $ArgB: Type
    $A: Type
    $B: Type
    arg_a: ArgA
    erase task_a: (fun ArgA -> A with AsyncEffects)
    arg_b: ArgB
    erase task_b: (fun ArgB -> B with AsyncEffects)
-> (A, B)
    with [/host/Interop, /ctrl/Err, /mem/Read 'C, /mem/Write 'C, Alloc 'C]
```

Run two async tasks concurrently and return `(a, b)`; if either unwinds, cancels the sibling immediately.

### `nursery`

```tess
nursery : fun
    R: Region
    $O: Type
    $E: Row
    body: (fun $R1: Region, ptr R1 (Nursery R) -> O with [/mem/Read R1, /mem/Write R1, ...E])
-> O
    with [
        /host/Interop
        /ctrl/Err
        /mem/Read R
        /mem/Write R
        Alloc R
        /mem/Read 'C
        /mem/Write 'C
        Alloc 'C
        ...E
    ]
```

Run `body` inside a structured `Nursery R`; waits for all spawned tasks before returning,
cancelling siblings if `body` or any child unwinds.

### `race`

```tess
race : fun
    $ArgA: Type
    $ArgB: Type
    $A: Type
    $B: Type
    arg_a: ArgA
    erase task_a: (fun ArgA -> A with AsyncEffects)
    arg_b: ArgB
    erase task_b: (fun ArgB -> B with AsyncEffects)
-> union [Attr tag enum { .first, .second }] { .first: A, .second: B }
    with [/host/Interop, /ctrl/Err, /mem/Read 'C, /mem/Write 'C, Alloc 'C]
```

Run two async tasks concurrently, cancelling the loser (running its `unwind defer`) as soon as either finishes.

### `sleep`

```tess
sleep : fun dur: Duration -> () with [Clock, Async]
```

Suspend the current async task for duration `dur`.

### `sleepUntil`

```tess
sleepUntil : fun deadline: Instant -> () with [Async]
```

Suspend the current async task until monotonic instant `deadline`.

### `waitReadable`

```tess
waitReadable : fun fd: I32 -> () with [Async]
```

Suspend until OS descriptor `fd` is readable.

### `waitWritable`

```tess
waitWritable : fun fd: I32 -> () with [Async]
```

Suspend until OS descriptor `fd` is writable.

### `withTimeout`

```tess
withTimeout : fun
    dur: Duration
    $O: Type
    $Rest: Row
    body: (fun () -> O with [Clock, Async, ...Rest])
-> opt O
    with [Clock, Async, ...Rest]
```

Run `body` with a monotonic timeout `dur`; abandons the continuation (triggering `unwind defer`) and returns `null` if time expires.

### `yieldNow`

```tess
yieldNow : fun () -> () with [Async]
```

Cooperatively yield execution back to the async executor.


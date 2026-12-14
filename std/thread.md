# Module `/thread`

Native multi-threading, hardware atomics, futex-backed synchronization primitives,
scoped threads, bounded MPMC channels, and zero-cost compile-time thread affinity.

```tess
h = local /thread/spawn (I32 21). fun n: I32 -> I32 with /thread/ThreadEffects.
    n * 2
res = h.join ()
```

| Item | Kind | Summary |
| --- | --- | --- |
| [`Affinity`](#affinity) | Effect | Compile-time thread-affinity capability marker parameterized by a role symbol (for example, `'Main` or `'Render`). Functions requiring `Affinity Tag` cannot be called from threads spawned without that tag. |
| [`Atomic`](#atomic) | Type | Lock-free atomic wrapper for 1-, 2-, 4-, or 8-byte scalar or thin-pointer types. |
| [`Barrier`](#barrier) | Type | Reusable thread barrier synchronizing a fixed number of threads at each phase. |
| [`CasResult`](#casresult) | Type | Result of an atomic compare-and-exchange operation. |
| [`Channel`](#channel) | Type | Bounded multi-producer, multi-consumer (MPMC) blocking channel. |
| [`Condvar`](#condvar) | Type | Futex-backed condition variable paired with a `Mutex`. |
| [`JoinHandle`](#joinhandle) | Type | Handle to a spawned OS thread returning a value of type `Ret`. |
| [`MemoryOrder`](#memoryorder) | Type | Memory ordering constraints for atomic loads, stores, RMW operations, and fences. |
| [`Mutex`](#mutex) | Type | Futex-backed mutual exclusion lock protecting an inner value of type `T`. |
| [`Once`](#once) | Type | One-time thread-safe initialization primitive. |
| [`RecvStatus`](#recvstatus) | Type | Result of a non-blocking channel receive attempt. |
| [`RwLock`](#rwlock) | Type | Futex-backed reader-writer lock allowing concurrent readers or a single exclusive writer. |
| [`Scope`](#scope) | Type | Structured thread scope that borrows region `Borrow` safely and joins every spawned thread before exiting. |
| [`Semaphore`](#semaphore) | Type | Futex-backed counting semaphore. |
| [`SendStatus`](#sendstatus) | Type | Result of a non-blocking channel send attempt. |
| [`ThreadEffects`](#threadeffects) | Type | Standard effect row available inside newly spawned OS threads. |
| [`ThreadId`](#threadid) | Type | Unique identifier for an OS thread (`ThreadId 1` is always the process main thread). |
| [`atomicFence`](#atomicfence) | Function | Emit a standalone atomic memory fence with the specified ordering. |
| [`availableParallelism`](#availableparallelism) | Function | Return the number of available logical hardware threads (at least 1). |
| [`currentId`](#currentid) | Function | Return the current OS thread's unique identifier. |
| [`futexWait`](#futexwait) | Function | Park the calling thread while `addr` holds `expected` (returns `false` on timeout). |
| [`futexWake`](#futexwake) | Function | Wake up to `count` threads parked on `addr`. |
| [`isMainThread`](#ismainthread) | Function | Return `true` when executing on the process main OS thread. |
| [`onMainThread`](#onmainthread) | Function | Assert once that execution is on the main OS thread and discharge `Affinity 'Main` for `body`. |
| [`scope`](#scope-1) | Function | Run `body` with a `Scope R Borrow`, guaranteeing all child threads are joined before `Borrow` ends. |
| [`spawn`](#spawn) | Function | Spawn a new OS thread running `entry arg`; rejects functions requiring foreign `Affinity` or stack-local regions. |
| [`spawnAffined`](#spawnaffined) | Function | Spawn a dedicated OS thread that discharges `Affinity Tag` for `entry arg`. |
| [`yieldNow`](#yieldnow) | Function | Hint the OS scheduler to yield the current thread's time slice. |

## Effects

### `Affinity`

```tess
Affinity = effect Symbol
```

Compile-time thread-affinity capability marker parameterized by a role symbol (for example, `'Main` or `'Render`).
Functions requiring `Affinity Tag` cannot be called from threads spawned without that tag.

**Operations**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `check` | `fun () -> ()` | Verify that the current thread carries affinity `Tag` (no-op once discharged at thread entry). |

## Types

### `Atomic`

```tess
Atomic : fun T: Type -> Type
```

Lock-free atomic wrapper for 1-, 2-, 4-, or 8-byte scalar or thin-pointer types.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun v: T -> Atomic T` | Construct a new atomic value initialized to `v`. |
| `load` | `fun $R: Region, self: ptr R (Atomic T), order: MemoryOrder -> T with [/host/Interop, /mem/Read R]` | Load the current value atomically with `order`. |
| `store` | `fun $R: Region, self: ptr R (Atomic T), v: T, order: MemoryOrder -> () with [/host/Interop, /mem/Write R]` | Store `v` atomically with `order`. |
| `swap` | `fun $R: Region, self: ptr R (Atomic T), v: T, order: MemoryOrder -> T with [/host/Interop, /mem/Read R, /mem/Write R]` | Atomically replace the stored value with `v` and return the previous value. |
| `compareExchange` | `fun $R: Region, self: ptr R (Atomic T), expected: T, desired: T, success_order: MemoryOrder, failure_order: MemoryOrder -> union [Attr tag enum { .ok, .err }] { .ok: T, .err: T } with [/host/Interop, /mem/Read R, /mem/Write R]` | Atomically compare against `expected` and exchange with `desired`, returning `.ok prev` or `.err actual`. |
| `tryCompareExchange` | `fun $R: Region, self: ptr R (Atomic T), expected: T, desired: T, success_order: MemoryOrder, failure_order: MemoryOrder -> Bool with [/host/Interop, /mem/Read R, /mem/Write R]` | Atomically compare against `expected` and exchange with `desired`, returning `true` on success. |
| `fetchAdd` | `fun $R: Region, self: ptr R (Atomic T), v: T, order: MemoryOrder -> T with [/host/Interop, /mem/Read R, /mem/Write R]` | Atomically add `v` (wrapping) and return the previous value. |
| `fetchSub` | `fun $R: Region, self: ptr R (Atomic T), v: T, order: MemoryOrder -> T with [/host/Interop, /mem/Read R, /mem/Write R]` | Atomically subtract `v` (wrapping) and return the previous value. |
| `fetchAnd` | `fun $R: Region, self: ptr R (Atomic T), v: T, order: MemoryOrder -> T with [/host/Interop, /mem/Read R, /mem/Write R]` | Atomically bitwise-AND with `v` and return the previous value. |
| `fetchOr` | `fun $R: Region, self: ptr R (Atomic T), v: T, order: MemoryOrder -> T with [/host/Interop, /mem/Read R, /mem/Write R]` | Atomically bitwise-OR with `v` and return the previous value. |
| `fetchXor` | `fun $R: Region, self: ptr R (Atomic T), v: T, order: MemoryOrder -> T with [/host/Interop, /mem/Read R, /mem/Write R]` | Atomically bitwise-XOR with `v` and return the previous value. |

### `Barrier`

```tess
Barrier = newtype private ...
```

Reusable thread barrier synchronizing a fixed number of threads at each phase.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun n: U32 -> Barrier` | Create a barrier that releases once `n` threads arrive (clamped to at least 1). |
| `wait` | `fun $R: Region, self: ptr R Barrier -> Bool with [/host/Interop, /mem/Read R, /mem/Write R]` | Block until all `total` threads reach the barrier; returns `true` for the single leader thread. |

### `CasResult`

```tess
CasResult : fun T: Type -> Type
```

Result of an atomic compare-and-exchange operation.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.ok` | `T` | Exchange succeeded and returned the previous value. |
| `.err` | `T` | Exchange failed and returned the observed current value. |

### `Channel`

```tess
Channel : fun R: Region, T: Type -> Type
```

Bounded multi-producer, multi-consumer (MPMC) blocking channel.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun capacity: USize -> Channel R T with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R]` | Allocate a bounded channel with `capacity` slots (clamped to at least 1). |
| `deinit` | `fun $R2: Region, self: ptr R2 (Channel R T) -> () with [/host/Interop, /mem/Read R, /mem/Read R2, /mem/Write R, /mem/Write R2, Alloc R]` | Free the channel's ring buffer storage; caller must ensure no concurrent waiters remain. |
| `send` | `fun $R2: Region, self: ptr R2 (Channel R T), v: T -> Bool with [/host/Interop, /mem/Read R, /mem/Read R2, /mem/Write R, /mem/Write R2]` | Send `v` into the channel, blocking while full; returns `false` if closed. |
| `trySend` | `fun $R2: Region, self: ptr R2 (Channel R T), v: T -> SendStatus with [/host/Interop, /mem/Read R, /mem/Read R2, /mem/Write R, /mem/Write R2]` | Try to send `v` without blocking. |
| `recv` | `fun $R2: Region, self: ptr R2 (Channel R T) -> opt T with [/host/Interop, /mem/Read R, /mem/Read R2, /mem/Write R, /mem/Write R2]` | Receive the next item, blocking while empty; returns `null` when closed and drained. |
| `tryRecv` | `fun $R2: Region, self: ptr R2 (Channel R T) -> union [Attr tag enum { .item, .empty, .closed }] { .item: T, .empty: (), .closed: () } with [/host/Interop, /mem/Read R, /mem/Read R2, /mem/Write R, /mem/Write R2]` | Try to receive an item without blocking. |
| `close` | `fun $R2: Region, self: ptr R2 (Channel R T) -> () with [/host/Interop, /mem/Read R2, /mem/Write R2]` | Close the channel and wake all blocked senders and receivers. |
| `isClosed` | `fun $R2: Region, self: ptr R2 (Channel R T) -> Bool with [/host/Interop, /mem/Read R2, /mem/Write R2]` | Return `true` if the channel has been closed. |

### `Condvar`

```tess
Condvar = newtype private ...
```

Futex-backed condition variable paired with a `Mutex`.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun () -> Condvar` | Create a new condition variable. |
| `wait` | `fun $Rc: Region, self: ptr Rc Condvar, $Rm: Region, $T: Type, mutex: ptr Rm (Mutex T) -> () with [/host/Interop, /mem/Read Rc, /mem/Write Rc, /mem/Read Rm, /mem/Write Rm]` | Atomically release `mutex`, sleep until notified, and re-acquire `mutex` before returning. |
| `waitTimeout` | `fun $Rc: Region, self: ptr Rc Condvar, $Rm: Region, $T: Type, mutex: ptr Rm (Mutex T), timeout: Duration -> Bool with [/host/Interop, /mem/Read Rc, /mem/Write Rc, /mem/Read Rm, /mem/Write Rm]` | Atomically release `mutex` and wait up to `timeout`; returns `false` if the timeout expired. |
| `notifyOne` | `fun $R: Region, self: ptr R Condvar -> () with [/host/Interop, /mem/Read R, /mem/Write R]` | Wake one thread waiting on this condition variable. |
| `notifyAll` | `fun $R: Region, self: ptr R Condvar -> () with [/host/Interop, /mem/Read R, /mem/Write R]` | Wake all threads waiting on this condition variable. |

### `JoinHandle`

```tess
JoinHandle : fun Ret: Type -> Type
```

Handle to a spawned OS thread returning a value of type `Ret`.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `join` | `fun $R: Region, self: ptr R (JoinHandle Ret) -> Ret with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read 'C, /mem/Write 'C, Alloc 'C]` | Wait for the thread to finish, return its result, or propagate any `/ctrl/Error` it unwound. |
| `detach` | `fun $R: Region, self: ptr R (JoinHandle Ret) -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read 'C, /mem/Write 'C]` | Detach the thread so its OS and packet resources are reclaimed when it exits. |

### `MemoryOrder`

```tess
MemoryOrder = MemoryOrder
```

Memory ordering constraints for atomic loads, stores, RMW operations, and fences.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.relaxed` | `0` | No synchronization or ordering constraints beyond atomicity. |
| `.acquire` | `1` | Prevents later reads and writes from being reordered before this operation. |
| `.release` | `2` | Prevents earlier reads and writes from being reordered after this operation. |
| `.acq_rel` | `3` | Combines acquire and release semantics for read-modify-write operations. |
| `.seq_cst` | `4` | Sequentially consistent global ordering across all threads. |

### `Mutex`

```tess
Mutex : fun T: Type -> Type
```

Futex-backed mutual exclusion lock protecting an inner value of type `T`.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun v: T -> Mutex T` | Create a new unlocked mutex protecting `v`. |
| `lockRaw` | `fun $R: Region, self: ptr R (Mutex T) -> () with [/host/Interop, /mem/Read R, /mem/Write R]` | Acquire the mutex, blocking if currently held by another thread. |
| `tryLockRaw` | `fun $R: Region, self: ptr R (Mutex T) -> Bool with [/host/Interop, /mem/Read R, /mem/Write R]` | Attempt to acquire the mutex without blocking; returns `true` if acquired. |
| `unlockRaw` | `fun $R: Region, self: ptr R (Mutex T) -> () with [/host/Interop, /mem/Read R, /mem/Write R]` | Release the mutex previously acquired via `lockRaw` or `tryLockRaw`. |
| `valuePtrRaw` | `fun $R: Region, self: ptr R (Mutex T) -> ptr R T with [/mem/Read R]` | Return a pointer to the inner value; caller must hold the lock. |
| `withLock` | `fun $R: Region, self: ptr R (Mutex T), $O: Type, $E: Row, body: (fun ptr R T -> O with [...E]) -> O with [/host/Interop, /mem/Read R, /mem/Write R, ...E]` | Acquire the mutex, run `body` with a pointer to the inner value, and always unlock on exit or unwind. |
| `tryWithLock` | `fun $R: Region, self: ptr R (Mutex T), $O: Type, $E: Row, body: (fun ptr R T -> O with [...E]) -> opt O with [/host/Interop, /mem/Read R, /mem/Write R, ...E]` | Try to acquire the mutex without blocking; runs `body` and returns `val result` if acquired, or `null`. |

### `Once`

```tess
Once = newtype private ...
```

One-time thread-safe initialization primitive.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun () -> Once` | Create a new uninitialized `Once` cell. |
| `isCompleted` | `fun $R: Region, self: ptr R Once -> Bool with [/host/Interop, /mem/Read R]` | Return `true` if initialization has already completed. |
| `callOnce` | `fun $R: Region, self: ptr R Once, $E: Row, body: (fun () -> () with [...E]) -> () with [/host/Interop, /mem/Read R, /mem/Write R, ...E]` | Run `body` at most once across all calling threads; concurrent callers wait until completion. |

### `RecvStatus`

```tess
RecvStatus : fun T: Type -> Type
```

Result of a non-blocking channel receive attempt.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.item` | `T` | Item was dequeued from the channel. |
| `.empty` | `()` | Channel is currently empty but still open. |
| `.closed` | `()` | Channel is closed and all buffered items have been drained. |

### `RwLock`

```tess
RwLock : fun T: Type -> Type
```

Futex-backed reader-writer lock allowing concurrent readers or a single exclusive writer.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun v: T -> RwLock T` | Create a new unlocked reader-writer lock protecting `v`. |
| `withRead` | `fun $R: Region, self: ptr R (RwLock T), $O: Type, $E: Row, body: (fun ptr R T -> O with [...E]) -> O with [/host/Interop, /mem/Read R, /mem/Write R, ...E]` | Acquire shared read access, invoke `body`, and always release on exit or unwind. |
| `withWrite` | `fun $R: Region, self: ptr R (RwLock T), $O: Type, $E: Row, body: (fun ptr R T -> O with [...E]) -> O with [/host/Interop, /mem/Read R, /mem/Write R, ...E]` | Acquire exclusive write access, invoke `body`, and always release on exit or unwind. |

### `Scope`

```tess
Scope : fun R: Region, Borrow: Region -> Type
```

Structured thread scope that borrows region `Borrow` safely and joins every spawned thread before exiting.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `spawn` | `fun $Rs: Region, self: ptr Rs (Scope R Borrow), $Arg: Type, arg: Arg, erase entry: (fun Arg -> () with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, /mem/Read Borrow, /mem/Write Borrow, Clock, WallClock, /mem/Read 'C, /mem/Write 'C, Alloc 'C]) -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R, /mem/Read 'C, /mem/Write 'C]` | Spawn a child thread inside this scope that may safely read and write region `Borrow`. |

### `Semaphore`

```tess
Semaphore = newtype private ...
```

Futex-backed counting semaphore.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun initial: U32 -> Semaphore` | Create a semaphore initialized with `initial` permits. |
| `acquire` | `fun $R: Region, self: ptr R Semaphore -> () with [/host/Interop, /mem/Read R, /mem/Write R]` | Acquire one permit, blocking until one becomes available. |
| `tryAcquire` | `fun $R: Region, self: ptr R Semaphore -> Bool with [/host/Interop, /mem/Read R, /mem/Write R]` | Try to acquire one permit without blocking; returns `true` on success. |
| `release` | `fun $R: Region, self: ptr R Semaphore, count: U32 -> () with [/host/Interop, /mem/Read R, /mem/Write R]` | Release `count` permits and wake waiting threads. |

### `SendStatus`

```tess
SendStatus = SendStatus
```

Result of a non-blocking channel send attempt.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.sent` |  | Item was enqueued into the channel. |
| `.full` |  | Channel buffer is currently full. |
| `.closed` |  | Channel has been closed. |

### `ThreadEffects`

```tess
ThreadEffects : Row
```

Standard effect row available inside newly spawned OS threads.

### `ThreadId`

```tess
ThreadId = newtype U64
```

Unique identifier for an OS thread (`ThreadId 1` is always the process main thread).

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `asU64` | `fun self: ThreadId -> U64` | Return the raw 64-bit thread identifier. |

## Functions

### `atomicFence`

```tess
atomicFence : fun order: MemoryOrder -> () with [/host/Interop]
```

Emit a standalone atomic memory fence with the specified ordering.

### `availableParallelism`

```tess
availableParallelism : fun () -> USize with [/host/Interop]
```

Return the number of available logical hardware threads (at least 1).

### `currentId`

```tess
currentId : fun () -> ThreadId with [/host/Interop]
```

Return the current OS thread's unique identifier.

### `futexWait`

```tess
futexWait : fun
    $R: Region
    addr: ptr R (Atomic U32)
    expected: U32
    timeout: opt Duration
-> Bool
    with [/host/Interop, /mem/Read R]
```

Park the calling thread while `addr` holds `expected` (returns `false` on timeout).

### `futexWake`

```tess
futexWake : fun $R: Region, addr: ptr R (Atomic U32), count: U32 -> ()
    with [/host/Interop, /mem/Read R]
```

Wake up to `count` threads parked on `addr`.

### `isMainThread`

```tess
isMainThread : fun () -> Bool with [/host/Interop]
```

Return `true` when executing on the process main OS thread.

### `onMainThread`

```tess
onMainThread : fun
    $O: Type
    $Rest: Row
    body: (fun () -> O with [Affinity 'Main, ...Rest])
-> O
    with [/host/Interop, /ctrl/Err, ...Rest]
```

Assert once that execution is on the main OS thread and discharge `Affinity 'Main` for `body`.

### `scope`

```tess
scope : fun
    R: Region
    Borrow: Region
    $O: Type
    $E: Row
    body: (fun $R1: Region, ptr R1 (Scope R Borrow) -> O with [/mem/Read R1, /mem/Write R1, ...E])
-> O
    with [
        /host/Interop
        /ctrl/Err
        /mem/Read R
        /mem/Write R
        Alloc R
        /mem/Read 'C
        /mem/Write 'C
        ...E
    ]
```

Run `body` with a `Scope R Borrow`, guaranteeing all child threads are joined before `Borrow` ends.

### `spawn`

```tess
spawn : fun
    $Arg: Type
    $Ret: Type
    arg: Arg
    erase entry: (fun Arg -> Ret with ThreadEffects)
-> JoinHandle Ret
    with [/host/Interop, /ctrl/Err, /mem/Read 'C, /mem/Write 'C]
```

Spawn a new OS thread running `entry arg`; rejects functions requiring foreign `Affinity` or stack-local regions.

### `spawnAffined`

```tess
spawnAffined : fun
    erase Tag: Symbol
    $Arg: Type
    $Ret: Type
    arg: Arg
    erase entry: (fun Arg -> Ret with [/host/Interop, /ctrl/Err, /mem/Read 'Shared, /mem/Write 'Shared, Clock, WallClock, /mem/Read 'C, /mem/Write 'C, Alloc 'C, Affinity Tag])
-> JoinHandle Ret
    with [/host/Interop, /ctrl/Err, /mem/Read 'C, /mem/Write 'C]
```

Spawn a dedicated OS thread that discharges `Affinity Tag` for `entry arg`.

### `yieldNow`

```tess
yieldNow : fun () -> () with [/host/Interop]
```

Hint the OS scheduler to yield the current thread's time slice.


# Module `/process`

Effect-first subprocess execution (`Process R`, `Command R`, `HostProcess R`, `MockProcess R`) (`/process/*`).

Uses NUL-delimited UTF-8 `argv` packing across the `tess_rt/proc_run_ext` boundary
(no shell interpolation, executes via `execvp`, portable across native and Wasm32).

```tess
(/process/hostProcess 'C).run. fun ().
    cmd = local (/process/Command 'C).init "echo"
    defer cmd.deinit ()
    cmd.arg "hello"
    out = local cmd.runCapture ()
    defer out.deinit ()
```

| Item | Kind | Summary |
| --- | --- | --- |
| [`CaptureResult`](#captureresult) | Type | Result returned by raw `Process.runCaptureRaw` with captured byte counts. |
| [`CapturedOutput`](#capturedoutput) | Type | Owned stdout/stderr slices captured from a child process in region `R`. |
| [`Child`](#child) | Type | Handle to a spawned background child process. |
| [`Command`](#command) | Type | Fluent argv builder for running subprocesses via ambient `Process R`. |
| [`HostProcess`](#hostprocess) | Type | Host process runner backed by `tess_rt/proc_run_ext`. |
| [`MockProcess`](#mockprocess) | Type | Deterministic in-memory mock process runner for unit testing build and reload pipelines. |
| [`Process`](#process) | Effect | Ambient subprocess execution capability targeting argv and capture buffer region `R`. |
| [`ProcessStatus`](#processstatus) | Type | Low-level subprocess launch status returned by raw `Process` operations. |
| [`RawCaptureMeta`](#rawcapturemeta) | Type | 24-byte target-invariant capture metadata layout. |
| [`RawProcExtMeta`](#rawprocextmeta) | Type | 32-byte target-invariant extended subprocess metadata shared with `tess_rt/proc_run_ext`. |
| [`RunResult`](#runresult) | Type | Result returned by raw `Process.runRaw` (`status` and child `exit_code`). |
| [`TimedRunResult`](#timedrunresult) | Type | Exit code, wall-clock duration, and peak RSS reported by `Command.runTimed`. |
| [`WaitResult`](#waitresult) | Type | Result returned when reaping any completed child process via `waitAny`. |
| [`hostProcess`](#hostprocess-1) | Function | Construct a `HostProcess R` handler targeting region `R`. |
| [`waitAny`](#waitany) | Function | Wait for any child process to terminate; returns `null` if no children remain. |

## Effects

### `Process`

```tess
Process = effect Region
```

Ambient subprocess execution capability targeting argv and capture buffer region `R`.

**Operations**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `runRaw` | `fun ptr Self slice U8 -> RunResult` | Launch a NUL-packed argv command inheriting stdio and return its launch status and exit code. |
| `runCaptureRaw` | `fun ptr Self slice U8, ptr Self slice U8, ptr Self slice U8 -> CaptureResult` | Launch a NUL-packed argv command capturing stdout and stderr into the provided buffers. |

## Types

### `CaptureResult`

```tess
CaptureResult = CaptureResult
```

Result returned by raw `Process.runCaptureRaw` with captured byte counts.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.status` | `ProcessStatus` | Launch outcome status. |
| `.exit_code` | `I32` | Process exit status code (valid when `.status == .ok`). |
| `.stdout_len` | `USize` | Number of bytes written into the stdout buffer. |
| `.stderr_len` | `USize` | Number of bytes written into the stderr buffer. |

### `CapturedOutput`

```tess
CapturedOutput : fun R: Region -> Type
```

Owned stdout/stderr slices captured from a child process in region `R`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.exit_code` | `I32` | Child process exit status code. |
| `.stdout` | `ptr R slice U8` | Captured standard output bytes allocated in region `R`. |
| `.stderr` | `ptr R slice U8` | Captured standard error bytes allocated in region `R`. |
| `.max_rss_kb` | `U64` | Peak resident set size of the child process in kibibytes. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $R2: Region, self: ptr R2 (CapturedOutput R) -> () with [/mem/Read R2, /mem/Write R2, Alloc R]` | Free the captured `stdout` and `stderr` buffers in region `R`. |

### `Child`

```tess
Child = newtype struct { .pid: I64 = 0 }
```

Handle to a spawned background child process.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.pid` | `I64` | Operating system process identifier. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `kill` | `fun self: Child -> () with [/host/Interop]` | Terminate the child process immediately. |
| `wait` | `fun self: Child -> I32 with [/host/Interop, /ctrl/Err]` | Block until the child process exits and return its exit code. |

### `Command`

```tess
Command : fun R: Region -> Type
```

Fluent argv builder for running subprocesses via ambient `Process R`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.argv_packed` | `ArrayList R U8` | NUL-delimited executable and argument list. |
| `.cwd_buf` | `ArrayList R U8` | Optional working directory path override. |
| `.env_packed` | `ArrayList R U8` | NUL-delimited `KEY=VAL` / `!KEY` environment overrides. |
| `.stdin_buf` | `ArrayList R U8` | Optional bytes piped to the child's standard input. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun $RP: Region, program: ptr RP slice U8 -> Command R with [/ctrl/Err, /mem/Read R, /mem/Read RP, /mem/Write R, Alloc R]` | Construct a new command targeting executable `program`. |
| `deinit` | `fun $R2: Region, self: ptr R2 (Command R) -> () with [/mem/Read R2, /mem/Write R2, Alloc R]` | Release all argument, environment, working-directory, and stdin buffers. |
| `arg` | `fun $R2: Region, self: ptr R2 (Command R), $RA: Region, value: ptr RA slice U8 -> () with [/ctrl/Err, /mem/Read R, /mem/Read R2, /mem/Write R, /mem/Write R2, Alloc R, /mem/Read RA]` | Append a single command-line argument (must not contain NUL bytes). |
| `setCwd` | `fun $R2: Region, self: ptr R2 (Command R), $RC: Region, dir: ptr RC slice U8 -> () with [/ctrl/Err, /mem/Read R, /mem/Read R2, /mem/Write R, /mem/Write R2, Alloc R, /mem/Read RC]` | Set the child process working directory to `dir`. |
| `setEnv` | `fun $R2: Region, self: ptr R2 (Command R), $RK: Region, key: ptr RK slice U8, $RV: Region, val_s: ptr RV slice U8 -> () with [/ctrl/Err, /mem/Read R, /mem/Read R2, /mem/Write R, /mem/Write R2, Alloc R, /mem/Read RK, /mem/Read RV]` | Set environment variable `key` to `val_s` in the child process. |
| `unsetEnv` | `fun $R2: Region, self: ptr R2 (Command R), $RK: Region, key: ptr RK slice U8 -> () with [/ctrl/Err, /mem/Read R, /mem/Read R2, /mem/Write R, /mem/Write R2, Alloc R, /mem/Read RK]` | Remove environment variable `key` from the child process environment. |
| `setStdin` | `fun $R2: Region, self: ptr R2 (Command R), $RI: Region, bytes: ptr RI slice U8 -> () with [/ctrl/Err, /mem/Read R, /mem/Read R2, /mem/Write R, /mem/Write R2, Alloc R, /mem/Read RI]` | Provide raw bytes to be written to the child process's standard input. |
| `runTimed` | `fun $R2: Region, self: ptr R2 (Command R) -> TimedRunResult with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read R2]` | Execute with cwd/env/stdin support and return exit code, wall time, and peak RSS. |
| `runExt` | `fun $R2: Region, self: ptr R2 (Command R) -> I32 with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read R2]` | Execute with cwd/env/stdin support, inheriting stdout and stderr. |
| `runExtChecked` | `fun $R2: Region, self: ptr R2 (Command R) -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read R2]` | Execute with cwd/env/stdin support and unwind `/ctrl/Error` on non-zero exit. |
| `runCaptureExtSized` | `fun $R2: Region, self: ptr R2 (Command R), max_bytes: USize -> CapturedOutput R with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read R2, /mem/Write R, Alloc R]` | Execute with cwd/env/stdin support and capture up to `max_bytes` each of stdout and stderr. |
| `runCaptureExt` | `fun $R2: Region, self: ptr R2 (Command R) -> CapturedOutput R with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read R2, /mem/Write R, Alloc R]` | Execute with cwd/env/stdin support and capture up to 1 MiB each of stdout and stderr. |
| `spawnToFile` | `fun $R2: Region, self: ptr R2 (Command R), $RL: Region, log_path: ptr RL slice U8 -> Child with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read R2, /mem/Read RL]` | Spawn as a background process, redirecting combined stdout and stderr to `log_path`. |
| `spawnToFiles` | `fun $R2: Region, self: ptr R2 (Command R), $RO: Region, out_path: ptr RO slice U8, $RE: Region, err_path: ptr RE slice U8 -> Child with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read R2, /mem/Read RO, /mem/Read RE]` | Spawn as a background process, redirecting stdout and stderr to separate files. |
| `run` | `fun $R2: Region, self: ptr R2 (Command R) -> I32 with [/ctrl/Err, /mem/Read R2, Process R]` | Execute the command via ambient `Process R` and return its process exit code. |
| `runChecked` | `fun $R2: Region, self: ptr R2 (Command R) -> () with [/ctrl/Err, /mem/Read R2, Process R]` | Execute the command and unwind `/ctrl/Error` if its exit code is non-zero. |
| `runCaptureSized` | `fun $R2: Region, self: ptr R2 (Command R), max_bytes: USize -> CapturedOutput R with [/ctrl/Err, /mem/Read R, /mem/Read R2, /mem/Write R, Alloc R, Process R]` | Execute the command and capture up to `max_bytes` each of stdout and stderr in region `R`. |
| `runCapture` | `fun $R2: Region, self: ptr R2 (Command R) -> CapturedOutput R with [/ctrl/Err, /mem/Read R, /mem/Read R2, /mem/Write R, Alloc R, Process R]` | Execute the command and capture up to 256 KiB each of stdout and stderr in region `R`. |

### `HostProcess`

```tess
HostProcess : fun R: Region -> Type
```

Host process runner backed by `tess_rt/proc_run_ext`.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `run` | `fun self: HostProcess R, $O: Type, $Rest: Row, body: (fun () -> O with [Process R, ...Rest]) -> O with [/host/Interop, /mem/Read R, /mem/Write R, ...Rest]` | Execute `body` with `Process R` backed by the host operating system. |

### `MockProcess`

```tess
MockProcess : fun R: Region -> Type
```

Deterministic in-memory mock process runner for unit testing build and reload pipelines.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.next_status` | `ProcessStatus` | Configured status returned by the next mock invocation. |
| `.next_exit_code` | `I32` | Configured exit code returned by the next mock invocation. |
| `.call_count` | `U32` | Total number of subprocess invocations recorded. |
| `.last_argv` | `ArrayList R U8` | NUL-packed argv bytes from the most recent invocation. |
| `.next_stdout` | `ArrayList R U8` | Configured stdout bytes returned by the next `runCaptureRaw` call. |
| `.next_stderr` | `ArrayList R U8` | Configured stderr bytes returned by the next `runCaptureRaw` call. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun () -> MockProcess R` | Create a new `MockProcess R` initialized to return exit code `0`. |
| `deinit` | `fun $R2: Region, self: ptr R2 (MockProcess R) -> () with [/mem/Read R2, /mem/Write R2, Alloc R]` | Release all internal capture and recorded-argv buffers. |
| `setNextExit` | `fun $R2: Region, self: ptr R2 (MockProcess R), code: I32 -> () with [/mem/Write R2]` | Configure the exit code returned by subsequent invocations (sets status to `.ok`). |
| `setNextStatus` | `fun $R2: Region, self: ptr R2 (MockProcess R), status: ProcessStatus -> () with [/mem/Write R2]` | Configure the launch status returned by subsequent invocations. |
| `setNextOutput` | `fun $R2: Region, self: ptr R2 (MockProcess R), $RO: Region, out_s: ptr RO slice U8, $RE: Region, err_s: ptr RE slice U8 -> () with [/ctrl/Err, /mem/Read R, /mem/Read R2, /mem/Write R, /mem/Write R2, Alloc R, /mem/Read RO, /mem/Read RE]` | Configure the stdout and stderr payloads returned by subsequent capture calls. |
| `lastPackedArgv` | `fun $R2: Region, self: ptr R2 (MockProcess R) -> ptr R slice U8 with [/mem/Read R2]` | Return the NUL-packed argv slice recorded from the most recent invocation. |
| `run` | `fun $R2: Region, self: ptr R2 (MockProcess R), $O: Type, $Rest: Row, body: (fun () -> O with [Process R, ...Rest]) -> O with [/mem/Read R, /mem/Read R2, /mem/Write R, /mem/Write R2, Alloc R, ...Rest]` | Execute `body` with `Process R` handled by this mock runner. |

### `ProcessStatus`

```tess
ProcessStatus = ProcessStatus
```

Low-level subprocess launch status returned by raw `Process` operations.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.ok` |  | Subprocess launched and completed normally. |
| `.permission_denied` |  | Subprocess execution was blocked by sandbox permissions. |
| `.spawn_failed` |  | OS failed to spawn the requested executable. |

### `RawCaptureMeta`

```tess
RawCaptureMeta = RawCaptureMeta
```

24-byte target-invariant capture metadata layout.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.exit_code` | `I32` | Child process exit status code. |
| `._pad` | `I32` | Explicit 4-byte alignment padding. |
| `.stdout_len` | `U64` | Number of stdout bytes written into the capture buffer. |
| `.stderr_len` | `U64` | Number of stderr bytes written into the capture buffer. |

### `RawProcExtMeta`

```tess
RawProcExtMeta = RawProcExtMeta
```

32-byte target-invariant extended subprocess metadata shared with `tess_rt/proc_run_ext`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.exit_code` | `I32` | Child process exit status code. |
| `._pad` | `I32` | Explicit 4-byte alignment padding. |
| `.stdout_len` | `U64` | Number of stdout bytes written into the capture buffer. |
| `.stderr_len` | `U64` | Number of stderr bytes written into the capture buffer. |
| `.max_rss_kb` | `U64` | Peak resident set size of the child process in kibibytes. |

### `RunResult`

```tess
RunResult = RunResult
```

Result returned by raw `Process.runRaw` (`status` and child `exit_code`).

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.status` | `ProcessStatus` | Launch outcome status. |
| `.exit_code` | `I32` | Process exit status code (valid when `.status == .ok`). |

### `TimedRunResult`

```tess
TimedRunResult = TimedRunResult
```

Exit code, wall-clock duration, and peak RSS reported by `Command.runTimed`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.exit_code` | `I32` | Child process exit status code. |
| `.wall_ns` | `U64` | Elapsed wall-clock execution duration in nanoseconds. |
| `.max_rss_kb` | `U64` | Peak resident set size of the child process in kibibytes. |

### `WaitResult`

```tess
WaitResult = WaitResult
```

Result returned when reaping any completed child process via `waitAny`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.pid` | `I64` | Process identifier of the reaped child. |
| `.exit_code` | `I32` | Exit status code of the reaped child. |

## Functions

### `hostProcess`

```tess
hostProcess : fun R: Region -> HostProcess R
```

Construct a `HostProcess R` handler targeting region `R`.

### `waitAny`

```tess
waitAny : fun () -> opt WaitResult with [/host/Interop]
```

Wait for any child process to terminate; returns `null` if no children remain.


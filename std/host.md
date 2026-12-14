# Module `/host`

Host runtime primitives: CLI args, process exit, monotonic/wall clocks, stdin,
native sandbox capability checks, and capability-gated environment/filesystem access.

| Item | Kind | Summary |
| --- | --- | --- |
| [`DynLibHandle`](#dynlibhandle) | Type | Opaque handle to a dynamically loaded native shared library (`.so`, `.dylib`, or `.dll`). |
| [`HostArch`](#hostarch) | Type | Host CPU architecture returned by `/host/arch`. |
| [`HostOs`](#hostos) | Type | Host operating system family returned by `/host/os`. |
| [`Interop`](#interop) | Effect | Effect required for calling external host/runtime functions (e.g. I/O). |
| [`arch`](#arch) | Function | Return the host CPU architecture. |
| [`arg`](#arg) | Function | Return the `idx`-th CLI passthrough argument (empty slice if out of bounds). |
| [`argsCount`](#argscount) | Function | Return the number of CLI passthrough arguments supplied after `--`. |
| [`argv0`](#argv0) | Function | Return the raw `argv[0]` executable invocation name. |
| [`clockNow`](#clocknow) | Function | Monotonic clock timestamp in nanoseconds (`I64`, wrapping after ~292 years). |
| [`clockNow128`](#clocknow128) | Function | Monotonic clock timestamp in signed 128-bit nanoseconds with zero overflow UB. |
| [`clockWallNs`](#clockwallns) | Function | Wall-clock UTC timestamp in nanoseconds since Unix epoch (`I64`, overflows in year 2262). |
| [`clockWallNs128`](#clockwallns128) | Function | Wall-clock UTC timestamp in signed 128-bit nanoseconds since Unix epoch (1970-01-01T00:00:00Z). |
| [`cpuCount`](#cpucount) | Function | Return the number of logical CPU cores available on the host (at least `1`). |
| [`dlClose`](#dlclose) | Function | Unload a dynamic library handle previously returned by `dlOpen`, returning `true` on success. |
| [`dlError`](#dlerror) | Function | Copy the most recent thread-local dynamic-loader error message into `dst`, returning bytes written. |
| [`dlOpen`](#dlopen) | Function | Load a native shared library at `path` via `dlopen` (POSIX) or `LoadLibraryA` (Windows). Returns `null` if sandbox permissions deny reading `path` or if loading fails (inspect `dlError`). |
| [`dlSym`](#dlsym) | Function | Resolve exported symbol `symbol` from a loaded dynamic library handle, or return `null`. |
| [`envGet`](#envget) | Function | Read an environment variable (requires `--allow-env` when sandboxed). Unwinds `/ctrl/Error` (`'NotFound` or `'PermissionDenied`). |
| [`exit`](#exit) | Function | Terminate execution cleanly with host exit code `code & 0xFF`. |
| [`isTty`](#istty) | Function | Return `true` when standard file descriptor (`0`=stdin, `1`=stdout, `2`=stderr) is an interactive TTY. |
| [`os`](#os) | Function | Return the host operating system. |
| [`readFile`](#readfile) | Function | Read a file's contents (requires `--allow-read` when sandboxed). Unwinds `/ctrl/Error` (`'IoError` or `'PermissionDenied`). |
| [`sandboxCanEnv`](#sandboxcanenv) | Function | Return `true` when the native sandbox (`TESS_SANDBOX_MODE=1`) permits reading environment variable `key`. |
| [`sandboxCanRead`](#sandboxcanread) | Function | Return `true` when the native sandbox (`TESS_SANDBOX_MODE=1`) permits reading `path`. |
| [`sandboxCanRun`](#sandboxcanrun) | Function | Return `true` when the native sandbox (`TESS_SANDBOX_MODE=1`) permits spawning subprocesses. |
| [`sandboxCanWrite`](#sandboxcanwrite) | Function | Return `true` when the native sandbox (`TESS_SANDBOX_MODE=1`) permits writing `path`. |
| [`sleepMs`](#sleepms) | Function | Sleep for at least `ms` milliseconds. |
| [`stdinRead`](#stdinread) | Function | Read up to `buf.len` bytes from host stdin; return bytes read (`0` on EOF). |
| [`writeFile`](#writefile) | Function | Write bytes to a file (requires `--allow-write` when sandboxed). Unwinds `/ctrl/Error` (`'IoError` or `'PermissionDenied`). |

## Effects

### `Interop`

```tess
Interop = effect
```

Effect required for calling external host/runtime functions (e.g. I/O).

## Types

### `DynLibHandle`

```tess
DynLibHandle = DynLibHandle
```

Opaque handle to a dynamically loaded native shared library (`.so`, `.dylib`, or `.dll`).

### `HostArch`

```tess
HostArch = HostArch
```

Host CPU architecture returned by `/host/arch`.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.unknown` |  | Unrecognized CPU architecture. |
| `.x86_64` |  | 64-bit x86 (`amd64`). |
| `.aarch64` |  | 64-bit ARM (`arm64`). |
| `.riscv64` |  | 64-bit RISC-V (`rv64`). |

### `HostOs`

```tess
HostOs = HostOs
```

Host operating system family returned by `/host/os`.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.unknown` |  | Unrecognized operating system. |
| `.linux` |  | Linux operating system. |
| `.macos` |  | macOS (Darwin) operating system. |
| `.windows` |  | Microsoft Windows operating system. |

## Functions

### `arch`

```tess
arch : fun () -> HostArch with [/host/Interop]
```

Return the host CPU architecture.

### `arg`

```tess
arg : fun idx: USize -> ptr 'Constant slice U8 with [/host/Interop]
```

Return the `idx`-th CLI passthrough argument (empty slice if out of bounds).

### `argsCount`

```tess
argsCount : fun () -> USize with [/host/Interop]
```

Return the number of CLI passthrough arguments supplied after `--`.

### `argv0`

```tess
argv0 : fun () -> ptr 'Constant slice U8 with [/host/Interop]
```

Return the raw `argv[0]` executable invocation name.

### `clockNow`

```tess
clockNow : fun () -> I64 with [/host/Interop]
```

Monotonic clock timestamp in nanoseconds (`I64`, wrapping after ~292 years).

### `clockNow128`

```tess
clockNow128 : fun () -> I128 with [/host/Interop]
```

Monotonic clock timestamp in signed 128-bit nanoseconds with zero overflow UB.

### `clockWallNs`

```tess
clockWallNs : fun () -> I64 with [/host/Interop]
```

Wall-clock UTC timestamp in nanoseconds since Unix epoch (`I64`, overflows in year 2262).

### `clockWallNs128`

```tess
clockWallNs128 : fun () -> I128 with [/host/Interop]
```

Wall-clock UTC timestamp in signed 128-bit nanoseconds since Unix epoch (1970-01-01T00:00:00Z).

### `cpuCount`

```tess
cpuCount : fun () -> USize with [/host/Interop]
```

Return the number of logical CPU cores available on the host (at least `1`).

### `dlClose`

```tess
dlClose : fun handle: DynLibHandle -> Bool with [/host/Interop]
```

Unload a dynamic library handle previously returned by `dlOpen`, returning `true` on success.

### `dlError`

```tess
dlError : fun $R: Region, dst: ptr R slice U8 -> USize
    with [/host/Interop, /mem/Write R]
```

Copy the most recent thread-local dynamic-loader error message into `dst`, returning bytes written.

### `dlOpen`

```tess
dlOpen : fun $R: Region, path: ptr R slice U8 -> DynLibHandle
    with [/host/Interop, /mem/Read R]
```

Load a native shared library at `path` via `dlopen` (POSIX) or `LoadLibraryA` (Windows).
Returns `null` if sandbox permissions deny reading `path` or if loading fails (inspect `dlError`).

### `dlSym`

```tess
dlSym : fun
    handle: DynLibHandle
    $R: Region
    symbol: ptr R slice U8
-> DynLibHandle
    with [/host/Interop, /mem/Read R]
```

Resolve exported symbol `symbol` from a loaded dynamic library handle, or return `null`.

### `envGet`

```tess
envGet : fun $R: Region, key: ptr R slice U8 -> ptr 'Constant slice U8
    with [/host/Interop, /ctrl/Err, /mem/Read R]
```

Read an environment variable (requires `--allow-env` when sandboxed).
Unwinds `/ctrl/Error` (`'NotFound` or `'PermissionDenied`).

### `exit`

```tess
exit : fun code: I32 -> () with [/host/Interop]
```

Terminate execution cleanly with host exit code `code & 0xFF`.

### `isTty`

```tess
isTty : fun fd: I32 -> Bool with [/host/Interop]
```

Return `true` when standard file descriptor (`0`=stdin, `1`=stdout, `2`=stderr) is an interactive TTY.

### `os`

```tess
os : fun () -> HostOs with [/host/Interop]
```

Return the host operating system.

### `readFile`

```tess
readFile : fun $R: Region, path: ptr R slice U8 -> ptr 'Constant slice U8
    with [/host/Interop, /ctrl/Err, /mem/Read R]
```

Read a file's contents (requires `--allow-read` when sandboxed).
Unwinds `/ctrl/Error` (`'IoError` or `'PermissionDenied`).

### `sandboxCanEnv`

```tess
sandboxCanEnv : fun $Rk: Region, key: ptr Rk slice U8 -> Bool
    with [/host/Interop, /mem/Read Rk]
```

Return `true` when the native sandbox (`TESS_SANDBOX_MODE=1`) permits reading environment variable `key`.

### `sandboxCanRead`

```tess
sandboxCanRead : fun $Rp: Region, path: ptr Rp slice U8 -> Bool
    with [/host/Interop, /mem/Read Rp]
```

Return `true` when the native sandbox (`TESS_SANDBOX_MODE=1`) permits reading `path`.

### `sandboxCanRun`

```tess
sandboxCanRun : fun () -> Bool with [/host/Interop]
```

Return `true` when the native sandbox (`TESS_SANDBOX_MODE=1`) permits spawning subprocesses.

### `sandboxCanWrite`

```tess
sandboxCanWrite : fun $Rp: Region, path: ptr Rp slice U8 -> Bool
    with [/host/Interop, /mem/Read Rp]
```

Return `true` when the native sandbox (`TESS_SANDBOX_MODE=1`) permits writing `path`.

### `sleepMs`

```tess
sleepMs : fun ms: U64 -> () with [/host/Interop]
```

Sleep for at least `ms` milliseconds.

### `stdinRead`

```tess
stdinRead : fun $R: Region, buf: ptr R slice U8 -> USize
    with [/host/Interop, /mem/Read R, /mem/Write R]
```

Read up to `buf.len` bytes from host stdin; return bytes read (`0` on EOF).

### `writeFile`

```tess
writeFile : fun
    $R1: Region
    path: ptr R1 slice U8
    $R2: Region
    data: ptr R2 slice U8
-> ()
    with [/host/Interop, /ctrl/Err, /mem/Read R1, /mem/Read R2]
```

Write bytes to a file (requires `--allow-write` when sandboxed).
Unwinds `/ctrl/Error` (`'IoError` or `'PermissionDenied`).


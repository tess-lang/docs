# Module `/build`

Tess build system API (`/build/*`) for native cached DAG `build.tess` scripts and sandboxed Wasmtime builds.

Supports:
- Native cached DAG `build.tess` scripts (`Builder`, `BuildCtx`, `StepId`, `NativeBuildEffects`)
  executed directly by core zero-dependency `tess build [step] [-Dkey=val] [-- <args>]`.
- Legacy Tier 2 sandboxed Wasmtime `build.tess` scripts (`Build`, `BuildEffects`,
  `log`, `outDir`, `step`, `writeArtifact`, `readInput`, `compileWasm`) via `--sandbox`.

```tess
public build = fun b: ptr $R (/build/Builder R) -> () with (/build/NativeBuildEffects R).
    s_app = b.addNamedTask "app" "Build main binary" buildApp
    _ = b.aliasStep "default" "Default build step" s_app
```

See the **[Build System Guide](../build-guide.md)** for a walkthrough of `package.tess` manifests,
native cached DAG `build.tess` scripts, recipes, and `--sandbox` Wasmtime builds.

| Item | Kind | Summary |
| --- | --- | --- |
| [`Build`](#build) | Effect | Capability effect token representing controlled Tier 2 build actions. |
| [`BuildCtx`](#buildctx) | Type | Runtime context passed to every step callback (`TaskFn R`) and accessible from `Builder R`. |
| [`BuildEffects`](#buildeffects) | Type | Convenience effect row covering sandboxed build actions, host interop, and build errors. |
| [`Builder`](#builder) | Type | DAG build orchestrator passed to `public build = fun b: ptr $R (/build/Builder R) -> () with (/build/NativeBuildEffects R)`. |
| [`NativeBuildEffects`](#nativebuildeffects) | Type | Standard effect row for native `build.tess` scripts and step callbacks. |
| [`StepId`](#stepid) | Type | Opaque identifier referencing a build DAG step registered on `Builder`. |
| [`TaskFn`](#taskfn) | Type | Function type for native `build.tess` step callbacks (`fun ctx: ptr R (BuildCtx R) -> () with (NativeBuildEffects R)`). |
| [`compileWasm`](#compilewasm) | Function | Compile a Tess source file relative to the project root into a `.wasm` artifact in sandboxed mode. |
| [`log`](#log) | Function | Print a build log message to stderr in sandboxed mode. |
| [`outDir`](#outdir) | Function | Return the project's configured artifact output directory (`out_dir`) in sandboxed mode. |
| [`readInput`](#readinput) | Function | Read a project input file relative to the `package.tess` root directory in sandboxed mode. |
| [`step`](#step) | Function | Return the requested build step name (`"default"` unless `tess build <step>` was invoked) in sandboxed mode. |
| [`writeArtifact`](#writeartifact) | Function | Write a generated artifact file relative to `out_dir` in sandboxed mode. |

## Effects

### `Build`

```tess
Build = effect
```

Capability effect token representing controlled Tier 2 build actions.

## Types

### `BuildCtx`

```tess
BuildCtx : fun R: Region -> Type
```

Runtime context passed to every step callback (`TaskFn R`) and accessible from `Builder R`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.root_dir` | `ArrayList R U8` | Project root directory containing `package.tess`. |
| `.out_dir` | `ArrayList R U8` | Configured artifact output directory. |
| `.cache_dir` | `ArrayList R U8` | Build cache directory path. |
| `.compiler_path` | `ArrayList R U8` | Path to the invoking `tess` compiler executable. |
| `.stdlib_root` | `ArrayList R U8` | Optional `--stdlib-root` override path. |
| `.step_name` | `ArrayList R U8` | Requested CLI build step name. |
| `.build_mode` | `ArrayList R U8` | Default build mode inherited from `--mode`. |
| `.list_steps` | `Bool` | Whether `--list-steps` was passed on the command line. |
| `.verbose` | `Bool` | Whether verbose logging (`-v` / `--verbose`) is enabled. |
| `.defines` | `ArrayList R (DefineEntry R)` | Parsed `-Dkey=value` build option entries. |
| `.passthrough` | `ArrayList R (ArrayList R U8)` | Raw CLI arguments forwarded after `--`. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `initFromEnv` | `fun () -> BuildCtx R with [Build, /ctrl/Err, /mem/Read R, /mem/Write R, Alloc R, FsRead R, FsWrite R, Process R]` | Initialize a `BuildCtx R` from the `TESS_BUILD_*` environment variables and CLI args. |
| `deinit` | `fun $R2: Region, self: ptr R2 (BuildCtx R) -> () with [/mem/Read R, /mem/Read R2, /mem/Write R, /mem/Write R2, Alloc R]` | Free all owned strings, options, and passthrough arguments held by this context. |
| `rootDir` | `fun $R2: Region, self: ptr R2 (BuildCtx R) -> ptr R slice U8 with [/mem/Read R2]` | Return the project root directory slice. |
| `outDir` | `fun $R2: Region, self: ptr R2 (BuildCtx R) -> ptr R slice U8 with [/mem/Read R2]` | Return the configured artifact output directory slice. |
| `cacheDir` | `fun $R2: Region, self: ptr R2 (BuildCtx R) -> ptr R slice U8 with [/mem/Read R2]` | Return the build cache directory slice. |
| `compiler` | `fun $R2: Region, self: ptr R2 (BuildCtx R) -> ptr R slice U8 with [/mem/Read R2]` | Return the path to the active `tess` compiler executable. |
| `stdlibRoot` | `fun $R2: Region, self: ptr R2 (BuildCtx R) -> ptr R slice U8 with [/mem/Read R2]` | Return the active `--stdlib-root` override (or empty slice when unset). |
| `stepName` | `fun $R2: Region, self: ptr R2 (BuildCtx R) -> ptr R slice U8 with [/mem/Read R2]` | Return the requested CLI step name (defaults to `"default"`). |
| `mode` | `fun $R2: Region, self: ptr R2 (BuildCtx R) -> ptr R slice U8 with [/mem/Read R, /mem/Read R2]` | Return the active build mode (`-Dmode=...` overrides `--mode`). |
| `isVerbose` | `fun $R2: Region, self: ptr R2 (BuildCtx R) -> Bool with [/mem/Read R2]` | Return `true` when verbose output was requested. |
| `hostOs` | `fun $R2: Region, self: ptr R2 (BuildCtx R) -> HostOs with [Build, /mem/Read R2]` | Return the host operating system. |
| `hostArch` | `fun $R2: Region, self: ptr R2 (BuildCtx R) -> HostArch with [Build, /mem/Read R2]` | Return the host CPU architecture. |
| `cppStdLib` | `fun $R2: Region, self: ptr R2 (BuildCtx R) -> ptr 'Constant slice U8 with [Build, /mem/Read R2]` | Return the platform C++ standard library link name (`"c++"` on macOS, `"stdc++"` elsewhere). |
| `resolveCc` | `fun $R2: Region, self: ptr R2 (BuildCtx R) -> ptr 'Constant slice U8 with [Build, /mem/Read R2]` | Resolve the C compiler executable from `$CC` (defaults to `"cc"`). |
| `resolveCxx` | `fun $R2: Region, self: ptr R2 (BuildCtx R) -> ptr 'Constant slice U8 with [Build, /mem/Read R2]` | Resolve the C++ compiler executable from `$CXX` (defaults to `"c++"`). |
| `resolveAr` | `fun $R2: Region, self: ptr R2 (BuildCtx R) -> ptr 'Constant slice U8 with [Build, /mem/Read R2]` | Resolve the static archiver executable from `$AR` (defaults to `"ar"`). |
| `option` | `fun $R2: Region, self: ptr R2 (BuildCtx R), $Rk: Region, key: ptr Rk slice U8 -> opt ptr R slice U8 with [/mem/Read R, /mem/Read R2, /mem/Read Rk]` | Query a `-Dkey=value` build option, returning the last matching value if repeated. |
| `optionOr` | `fun $R2: Region, self: ptr R2 (BuildCtx R), $Rk: Region, key: ptr Rk slice U8, $Rf: Region, fallback: ptr Rf slice U8 -> ArrayList R U8 with [/ctrl/Err, /mem/Read R, /mem/Read R2, /mem/Write R, Alloc R, /mem/Read Rk, /mem/Read Rf]` | Query a `-Dkey=value` build option as an owned string, falling back to `fallback`. |
| `optionBool` | `fun $R2: Region, self: ptr R2 (BuildCtx R), $Rk: Region, key: ptr Rk slice U8, default_val: Bool -> Bool with [/mem/Read R, /mem/Read R2, /mem/Read Rk]` | Query a boolean `-Dkey[=true\|false\|1\|0]` build option. |
| `passthroughCount` | `fun $R2: Region, self: ptr R2 (BuildCtx R) -> USize with [/mem/Read R2]` | Return the number of passthrough CLI arguments forwarded after `--`. |
| `passthroughArg` | `fun $R2: Region, self: ptr R2 (BuildCtx R), idx: USize -> ptr R slice U8 with [/mem/Read R, /mem/Read R2]` | Return the `idx`-th passthrough CLI argument forwarded after `--`. |
| `path` | `fun $R2: Region, self: ptr R2 (BuildCtx R), $Rp: Region, rel: ptr Rp slice U8 -> ArrayList R U8 with [/ctrl/Err, /mem/Read R, /mem/Read R2, /mem/Write R, Alloc R, /mem/Read Rp]` | Resolve a path relative to the project root directory. |
| `outPath` | `fun $R2: Region, self: ptr R2 (BuildCtx R), $Rp: Region, rel: ptr Rp slice U8 -> ArrayList R U8 with [/ctrl/Err, /mem/Read R, /mem/Read R2, /mem/Write R, Alloc R, /mem/Read Rp]` | Resolve a path relative to the configured `out_dir`. |
| `log` | `fun $R2: Region, self: ptr R2 (BuildCtx R), $Rm: Region, msg: ptr Rm slice U8 -> () with [Build, /mem/Read R2, /mem/Read Rm]` | Print a formatted build progress line (`==> <msg>`) to stdout. |
| `isStaleOne` | `fun $R2: Region, self: ptr R2 (BuildCtx R), $Ro: Region, out_path: ptr Ro slice U8, $Ri: Region, $Rs: Region, inputs: ptr Ri slice ptr Rs slice U8 -> Bool with [/mem/Read R2, /mem/Read Ro, FsRead R, /mem/Read Ri, /mem/Read Rs]` | Return `true` if `out_path` does not exist or any path in `inputs` is newer than `out_path`. |
| `writeFileIfChanged` | `fun $R2: Region, self: ptr R2 (BuildCtx R), $Rp: Region, path: ptr Rp slice U8, $Rd: Region, data: ptr Rd slice U8 -> Bool with [/ctrl/Err, /mem/Read R, /mem/Read R2, /mem/Write R, Alloc R, /mem/Read Rp, FsRead R, FsWrite R, /mem/Read Rd]` | Write `data` to `path` only if missing or changed, returning `true` when written. |
| `hasTool` | `fun $R2: Region, self: ptr R2 (BuildCtx R), $Rp: Region, prog: ptr Rp slice U8 -> Bool with [Build, /ctrl/Err, /mem/Read R, /mem/Read R2, /mem/Write R, Alloc R, /mem/Read Rp]` | Return `true` if `prog` is available on `PATH` (`where.exe` on Windows, `which` on Unix). |
| `tessCmd` | `fun $R2: Region, self: ptr R2 (BuildCtx R) -> Command R with [/ctrl/Err, /mem/Read R, /mem/Read R2, /mem/Write R, Alloc R]` | Create a `/process/Command R` initialized to the active `tess` compiler binary. |
| `addStdlibFlag` | `fun $R2: Region, self: ptr R2 (BuildCtx R), $Rc: Region, cmd: ptr Rc (Command R) -> () with [/ctrl/Err, /mem/Read R, /mem/Read R2, /mem/Write R, Alloc R, /mem/Read Rc, /mem/Write Rc]` | Append `--stdlib-root <path>` to a `tess` command when `stdlib_root` is set. |
| `runChecked` | `fun $R2: Region, self: ptr R2 (BuildCtx R), $Rc: Region, cmd: ptr Rc (Command R), label: ptr 'Constant slice U8 -> () with [Build, /ctrl/Err, /mem/Read R, /mem/Read R2, /mem/Read Rc]` | Run a command inheriting stdio and unwind `'BuildStepFailed` on non-zero exit. |
| `buildCargoRelease` | `fun $R2: Region, self: ptr R2 (BuildCtx R), $Rm: Region, manifest_path: ptr Rm slice U8, $Rt: Region, target_dir: ptr Rt slice U8, $Ro: Region, out_artifact: ptr Ro slice U8, $Rtg: Region, rust_target: opt ptr Rtg slice U8, $Ri: Region, $Rs: Region, watch_inputs: ptr Ri slice ptr Rs slice U8 -> () with [Build, /ctrl/Err, /mem/Read R, /mem/Read R2, /mem/Write R, Alloc R, /mem/Read Rm, FsRead R, FsWrite R, /mem/Read Rt, /mem/Read Ro, Process R, /mem/Read Rtg, /mem/Read Ri, /mem/Read Rs]` | Build a Rust staticlib or Wasm artifact via `cargo build --release` when stale. |
| `collectFilesWithExt` | `fun $R2: Region, self: ptr R2 (BuildCtx R), $Rd: Region, dir: ptr Rd slice U8, $Re: Region, ext: ptr Re slice U8, $Ro: Region, out: ptr Ro (ArrayList R (ArrayList R U8)) -> () with [/ctrl/Err, /mem/Read R, /mem/Read R2, /mem/Write R, Alloc R, /mem/Read Rd, /mem/Write Ro, FsRead R, /mem/Read Re, /mem/Read Ro]` | Recursively collect files matching suffix `ext` inside `dir` in sorted lexicographical order. |
| `packAssets` | `fun $R2: Region, self: ptr R2 (BuildCtx R), $Ro: Region, out_path: ptr Ro slice U8, $Rr: Region, asset_root: opt ptr Rr slice U8, $Ri: Region, $Rs: Region, inputs: ptr Ri slice ptr Rs slice U8, $Rw: Region, $Rws: Region, watch_dirs: ptr Rw slice ptr Rws slice U8 -> () with [Build, /ctrl/Err, /mem/Read R, /mem/Read R2, /mem/Write R, Alloc R, /mem/Read Ro, FsRead R, FsWrite R, /mem/Read Rr, /mem/Read Ri, /mem/Read Rw, Process R, /mem/Read Rws, /mem/Read Rs]` | Pack declarative data files (`*.data.tess`/`*.asset.tess`) and raw assets into a `.tesspack` bundle when stale, invoking `tess pack`. |

### `BuildEffects`

```tess
BuildEffects : Row
```

Convenience effect row covering sandboxed build actions, host interop, and build errors.

### `Builder`

```tess
Builder : fun R: Region -> Type
```

DAG build orchestrator passed to `public build = fun b: ptr $R (/build/Builder R) -> () with (/build/NativeBuildEffects R)`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.ctx_val` | `BuildCtx R` | Embedded runtime build context. |
| `.steps` | `ArrayList R (StepNode R)` | Registered DAG step nodes indexed by `StepId`. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `initFromEnv` | `fun () -> Builder R with [Build, /ctrl/Err, /mem/Read R, /mem/Write R, Alloc R, FsRead R, FsWrite R, Process R]` | Initialize a `Builder R` from the `TESS_BUILD_*` environment variables. |
| `deinit` | `fun $R2: Region, self: ptr R2 (Builder R) -> () with [/mem/Read R, /mem/Read R2, /mem/Write R, /mem/Write R2, Alloc R]` | Release all build steps and owned context buffers. |
| `ctx` | `fun $R2: Region, self: ptr R2 (Builder R) -> ptr R2 (BuildCtx R)` | Return a pointer to the underlying `BuildCtx R`. |
| `step` | `fun $R2: Region, self: ptr R2 (Builder R), $Rn: Region, name: ptr Rn slice U8, $Rd: Region, desc: ptr Rd slice U8 -> StepId with [/ctrl/Err, /mem/Read R, /mem/Read R2, /mem/Write R, /mem/Write R2, Alloc R, /mem/Read Rn, /mem/Read Rd]` | Declare or look up a top-level CLI step shown by `tess build --list-steps`. |
| `addTask` | `fun $R2: Region, self: ptr R2 (Builder R), $Rn: Region, name: ptr Rn slice U8, erase fn_cb: (fun ptr R (BuildCtx R) -> () with [Build, /ctrl/Err, /mem/Read R, /mem/Write R, Alloc R, FsRead R, FsWrite R, Process R]) -> StepId with [/ctrl/Err, /mem/Read R, /mem/Read R2, /mem/Write R, /mem/Write R2, Alloc R, /mem/Read Rn]` | Register an internal task step hidden from `--list-steps`. |
| `addNamedTask` | `fun $R2: Region, self: ptr R2 (Builder R), $Rn: Region, name: ptr Rn slice U8, $Rd: Region, desc: ptr Rd slice U8, erase fn_cb: (fun ptr R (BuildCtx R) -> () with [Build, /ctrl/Err, /mem/Read R, /mem/Write R, Alloc R, FsRead R, FsWrite R, Process R]) -> StepId with [/ctrl/Err, /mem/Read R, /mem/Read R2, /mem/Write R, /mem/Write R2, Alloc R, /mem/Read Rn, /mem/Read Rd]` | Register a top-level named CLI step backed directly by a `TaskFn R`. |
| `addAssetPack` | `fun $R2: Region, self: ptr R2 (Builder R), $Rn: Region, name: ptr Rn slice U8, $Rd: Region, desc: ptr Rd slice U8, $Ro: Region, out_rel: ptr Ro slice U8, $Rr: Region, root_rel: ptr Rr slice U8, $Ri: Region, $Rs: Region, inputs: ptr Ri slice ptr Rs slice U8 -> StepId with [/ctrl/Err, /mem/Read R, /mem/Read R2, /mem/Write R, /mem/Write R2, Alloc R, /mem/Read Rn, /mem/Read Rd, /mem/Read Ro, /mem/Read Rr, /mem/Read Ri, /mem/Read Rs]` | Register a named build step that compiles declarative data files and raw assets into a `.tesspack` bundle. `out_rel` is resolved relative to `out_dir` (unless absolute); `root_rel` (when non-empty) strips that prefix from virtual paths. |
| `addAssetPackInput` | `fun $R2: Region, self: ptr R2 (Builder R), sid: StepId, $Ri: Region, input_spec: ptr Ri slice U8 -> () with [/ctrl/Err, /mem/Read R, /mem/Read R2, /mem/Write R, /mem/Write R2, /mem/Read Ri, Alloc R]` | Append an additional input file, directory, or `"vpath=path"` mapping to an asset pack step. |
| `addAssetPackWatch` | `fun $R2: Region, self: ptr R2 (Builder R), sid: StepId, $Rw: Region, watch_dir: ptr Rw slice U8 -> () with [/ctrl/Err, /mem/Read R, /mem/Read R2, /mem/Write R, /mem/Write R2, /mem/Read Rw, Alloc R]` | Append an extra schema directory (containing `.tess` files) to watch for staleness on an asset pack step. |
| `dependOn` | `fun $R2: Region, self: ptr R2 (Builder R), parent: StepId, child: StepId -> () with [/ctrl/Err, /mem/Read R, /mem/Read R2, /mem/Write R, Alloc R]` | Declare that `parent` depends on `child` so `child` runs before `parent`. |
| `aliasStep` | `fun $R2: Region, self: ptr R2 (Builder R), $Rn: Region, name: ptr Rn slice U8, $Rd: Region, desc: ptr Rd slice U8, target: StepId -> StepId with [/ctrl/Err, /mem/Read R, /mem/Read R2, /mem/Write R, /mem/Write R2, Alloc R, /mem/Read Rn, /mem/Read Rd]` | Declare a named CLI alias step that depends on `target`. |
| `runNode` | `fun self: ptr R (Builder R), sid: StepId -> () with [Build, /ctrl/Err, /mem/Read R, /mem/Write R, Alloc R, FsRead R, FsWrite R, Process R]` | Execute step `sid` and all of its transitive dependencies once, detecting cycles. |
| `printSteps` | `fun $R2: Region, self: ptr R2 (Builder R) -> () with [Build, /mem/Read R, /mem/Read R2]` | Print all named top-level steps and descriptions (used by `tess build --list-steps`). |
| `execute` | `fun self: ptr R (Builder R) -> () with [Build, /ctrl/Err, /mem/Read R, /mem/Write R, Alloc R, FsRead R, FsWrite R, Process R]` | Execute the requested CLI step (or list steps when `--list-steps` was passed). |

### `NativeBuildEffects`

```tess
NativeBuildEffects : fun R: Region -> Row
```

Standard effect row for native `build.tess` scripts and step callbacks.

### `StepId`

```tess
StepId = newtype USize
```

Opaque identifier referencing a build DAG step registered on `Builder`.

### `TaskFn`

```tess
TaskFn : fun R: Region -> Type
```

Function type for native `build.tess` step callbacks (`fun ctx: ptr R (BuildCtx R) -> () with (NativeBuildEffects R)`).

## Functions

### `compileWasm`

```tess
compileWasm : fun
    $R1: Region
    entry_rel: ptr R1 slice U8
    $R2: Region
    out_rel: ptr R2 slice U8
-> ()
    with [Build, /ctrl/Err, /mem/Read R1, /mem/Read R2]
```

Compile a Tess source file relative to the project root into a `.wasm` artifact in sandboxed mode.

### `log`

```tess
log : fun $R: Region, msg: ptr R slice U8 -> () with [Build, /mem/Read R]
```

Print a build log message to stderr in sandboxed mode.

### `outDir`

```tess
outDir : fun () -> ptr 'Constant slice U8 with [Build]
```

Return the project's configured artifact output directory (`out_dir`) in sandboxed mode.

### `readInput`

```tess
readInput : fun $R: Region, rel_path: ptr R slice U8 -> ptr 'Constant slice U8
    with [Build, /ctrl/Err, /mem/Read R]
```

Read a project input file relative to the `package.tess` root directory in sandboxed mode.

### `step`

```tess
step : fun () -> ptr 'Constant slice U8 with [Build]
```

Return the requested build step name (`"default"` unless `tess build <step>` was invoked) in sandboxed mode.

### `writeArtifact`

```tess
writeArtifact : fun
    $R1: Region
    rel_path: ptr R1 slice U8
    $R2: Region
    data: ptr R2 slice U8
-> ()
    with [Build, /ctrl/Err, /mem/Read R1, /mem/Read R2]
```

Write a generated artifact file relative to `out_dir` in sandboxed mode.


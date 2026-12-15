# Tess Build System Guide (`std/build`)

Tess ships a self-contained, zero-external-dependency build system inspired by Zig's `build.zig`, written in Tess itself. Simple projects need only a declarative `package.tess` manifest; projects with code generation, shader compilation, vendored C/C++/Rust dependencies, multi-target outputs, or custom workflows add a `build.tess` (or modular `build/package.tess`) script driven by `/build/*`.

---

## Architecture: `package.tess` and `build.tess`

Tess separates **declarative package metadata** from **imperative build orchestration**:

| File | Role | When to use |
|---|---|---|
| **`package.tess`** | Package name, version, source root (`src`), dependencies, default targets (`native`, `wasm32`, `spv`), link flags, optional `.mod` manifest (for `tess.mod` Wasm embedding), and optional `build = "build.tess"` | Always present at the project root |
| **`build.tess`** | Single-file native cached DAG build script exporting `public build = fun b: ptr $R (/build/Builder R) -> () with (/build/NativeBuildEffects R)` | Custom steps, vendored C/C++/Cargo libs, shaders, codegen, multi-artifact builds |
| **`build/package.tess` + `build/main.tess`** | Multi-file build package with `~/` module imports (e.g. `build/runtime.tess`, `build/publish.tess`) | Large projects (such as the Tess compiler itself) |

When you run `tess build [step] [-Dkey=val] [-- <args>]`:

1. **Manifest discovery:** `tess` searches upward from the current directory for `package.tess` (unless `--manifest <path>` or `--no-manifest` is passed).
2. **Script detection:** If `package.tess` declares `build = "..."` (or `build.tess` / `build/main.tess` exists alongside `package.tess`), `tess` enters **native build-script mode** unless `--no-build-script` is given.
3. **2-Level SHA-256 build-runner caching:**
   - **Level 1 (Source fingerprint):** `tess` hashes the build script, every transitively imported module (including `build/*.tess` and `std/build.tess`), the active `tess` compiler binary identity, and the target triple into `.tess-cache/build-runner-<hash>`.
   - **Level 2 (Cached native runner):** On cache hit, `tess` executes the cached runner binary directly with **zero recompilation overhead**. On cache miss, `tess` compiles a thin entry wrapper around your `build` function once, atomically stores the runner binary, and executes it.
4. **DAG execution:** The runner builds your step graph via `Builder R`, checks for dependency cycles, and runs the requested step (`"default"` when omitted) or lists all named steps (`--list-steps`).

---

## Quick Start

### 1. Minimal `package.tess` (No Build Script Needed)

```tess noplay
{
    .name = "hello"
    .version = "0.1.0"
    .src = "src"
    .out_dir = "tess-out"
    .targets = {
        .app = {
            .entry = "src/main.tess"
            .kind = .exe
            .target = .native
            .link_libs = ["m"]
        }
    }
}
```

Build directly with `tess build` (or `tess build --target-name=app --mode=release-safe`).

### 2. Adding a Native `build.tess`

Point `package.tess` at `build.tess` (or place `build.tess` at the project root):

```tess noplay
{
    .name = "my_app"
    .version = "0.1.0"
    .src = "src"
    .build = "build.tess"
}
```

Then write `build.tess`:

```tess noplay
;;; Project build graph for `my_app`.

private buildApp = fun ctx: ptr $R (/build/BuildCtx R) -> () with (/build/NativeBuildEffects R).
    mode = ctx.mode ()
    ctx.log "Building my_app..."
    cmd = local ctx.tessCmd ()
    defer cmd.deinit ()
    cmd.arg "build"
    cmd.arg "--no-build-script"
    cmd.arg "--mode"
    cmd.arg mode
    ctx.addStdlibFlag @cmd
    out_bin = local ctx.outPath "bin/my_app"
    defer out_bin.deinit ()
    cmd.arg "-o"
    cmd.arg (out_bin.slice ())
    cmd.arg "src/main.tess"
    ctx.runChecked @cmd "failed to build my_app"

private runTests = fun ctx: ptr $R (/build/BuildCtx R) -> () with (/build/NativeBuildEffects R).
    cmd = local ctx.tessCmd ()
    defer cmd.deinit ()
    cmd.arg "test"
    cmd.arg "--target=native"
    ctx.addStdlibFlag @cmd
    ctx.runChecked @cmd "tests failed"

public build = fun b: ptr $R (/build/Builder R) -> () with (/build/NativeBuildEffects R).
    s_app = b.addNamedTask "app" "Build the main executable" buildApp
    _ = b.aliasStep "default" "Build the default target (app)" s_app

    s_test = b.addNamedTask "test" "Build and run native test suite" runTests
    b.dependOn s_test s_app
```

Inspect and run your build graph:

```sh
tess build --list-steps
tess build                        # runs "default" -> "app"
tess build test -Dmode=debug      # builds "app" first, then runs "test"
tess build app -- --custom-flag   # forwards `--custom-flag` as passthrough args
```

### 3. Multi-File Build Packages (`build/package.tess`)

When a build script grows beyond a single file, place a nested `build/package.tess` alongside `build/main.tess` and set `.build = "build/main.tess"` in the root `package.tess`:

```text
my_project/
├── package.tess        # .build = "build/main.tess"
├── build/
│   ├── package.tess    # { .name = "my_project_build", .src = "." }
│   ├── main.tess       # exports `public build = fun b: ...`
│   ├── shaders.tess    # imported as `~/shaders`
│   └── codegen.tess    # imported as `~/codegen`
└── src/
```

Every `~/` module inside `build/` is tracked automatically by the Level 1 SHA-256 fingerprint, so editing `build/shaders.tess` rebuilds the cached runner automatically.

---

## `Builder R` DAG Orchestration

`Builder R` manages a directed acyclic graph of named CLI steps and internal tasks:

| Method | Signature | Behavior |
|---|---|---|
| **`ctx`** | `fun self: ptr $R2 Self -> ptr R2 (BuildCtx R)` | Access the `BuildCtx R` (options, paths, compiler, host OS/arch) while constructing the graph |
| **`step`** | `fun self, name, desc -> StepId` | Declare or look up a named top-level CLI step shown by `--list-steps` (grouping/umbrella step) |
| **`addTask`** | `fun self, name, erase fn_cb: TaskFn R -> StepId` | Register an internal task (hidden from `--list-steps`) backed by a `TaskFn R` |
| **`addNamedTask`** | `fun self, name, desc, erase fn_cb: TaskFn R -> StepId` | Register a top-level named CLI step backed directly by a `TaskFn R` |
| **`addAssetPack`** | `fun self, name, desc, out_rel, root_rel, inputs -> StepId` | Register a cached named CLI step that packs `*.data.tess` / `*.asset.tess` and raw files into a zero-copy `.tesspack` bundle via `tess pack` |
| **`dependOn`** | `fun self, parent: StepId, child: StepId -> ()` | Declare `parent` depends on `child` (`child` executes before `parent`; duplicates ignored) |
| **`aliasStep`** | `fun self, name, desc, target: StepId -> StepId` | Register a named CLI alias step that depends on `target` |
| **`printSteps`** | `fun self -> ()` | Print all named top-level steps and descriptions to stdout |
| **`execute`** | `fun self -> ()` | Run the requested step in topological order (or print steps when `--list-steps` is set) |

### Cycle Detection & Deduplication

- Each `StepNode` tracks a 3-state traversal marker (`0 = unvisited`, `1 = visiting`, `2 = done`).
- Shared diamond dependencies (e.g. both `shaders` and `app` depend on `codegen`) execute **at most once** per invocation.
- Dependency cycles fail immediately with `/ctrl/Error{ .tag = 'BuildCycle, .msg = "cyclic step dependency detected in build.tess" }`.

### Standard Build Effect Row

Every `build` entry point and `TaskFn R` callback uses `NativeBuildEffects R`:

```tess noplay
public NativeBuildEffects = fun R: Region -> Row.
    [
        /mem/ReadWrite R
        /mem/Alloc R
        /fs/FsRead R
        /fs/FsWrite R
        /process/Process R
        /host/Interop
        /ctrl/Err
    ]
```

Because `TaskFn R` callbacks are wrapped automatically with `/mem/systemAllocator R`, `/fs/hostFsRead R`, `/fs/hostFsWrite R`, and `/process/hostProcess R`, your step functions have full region-safe filesystem and subprocess capabilities out of the box (and native `build.tess` runners build without requiring `libc` on Linux/Windows).

---

## `BuildCtx R` Reference

`BuildCtx R` is populated from the environment variables injected by `tess build` (`TESS_BUILD_ROOT`, `TESS_BUILD_OUT`, `TESS_BUILD_CACHE`, `TESS_BUILD_COMPILER`, `TESS_BUILD_STDLIB`, `TESS_BUILD_STEP`, `TESS_BUILD_MODE`, `TESS_BUILD_DEF_*`) and passed to every `TaskFn R`.

### Paths & Environment

| Method | Description |
|---|---|
| **`rootDir ()`** | Project root directory containing `package.tess` |
| **`outDir ()`** | Configured output directory (default `tess-out`) |
| **`cacheDir ()`** | Build cache directory (default `.tess-cache`) |
| **`path rel`** | Join `rel` onto `rootDir ()` (returns an owned `ArrayList R U8`) |
| **`outPath rel`** | Join `rel` onto `outDir ()` (returns an owned `ArrayList R U8`) |
| **`compiler ()`** | Path to the active `tess` compiler binary invoking this build |
| **`stdlibRoot ()`** | Active `--stdlib-root` override (empty string if using default discovery) |
| **`stepName ()`** | Requested CLI step name (default `"default"`) |
| **`mode ()`** | Active build mode (`-Dmode=...` overrides `--mode`; default `"release-safe"`) |
| **`isVerbose ()`** | `true` when `tess build -v` / `--verbose` was passed |

### Build Options (`-Dkey=value`) & Passthrough Arguments (`-- ...`)

| Method | Description |
|---|---|
| **`option key`** | Return `opt ptr R slice U8` for `-Dkey=value` (last value wins if repeated; bare `-Dkey` yields `"true"`) |
| **`optionOr key fallback`** | Return owned string for `-Dkey=value`, or `fallback` when unset |
| **`optionBool key default_val`** | Parse boolean `-Dkey` (`"false"`, `"0"`, `"no"` → `false`; any other value → `true`; unset → `default_val`) |
| **`passthroughCount ()`** | Number of arguments forwarded after `--` |
| **`passthroughArg idx`** | Retrieve the `idx`-th passthrough argument slice |

### Host Toolchain & Platform Probes

| Method | Description |
|---|---|
| **`hostOs ()`** | Host operating system (`/host/HostOs`: `.linux`, `.macos`, `.windows`, `.unknown`) |
| **`hostArch ()`** | Host CPU architecture (`/host/HostArch`: `.x86_64`, `.aarch64`, `.riscv64`, `.unknown`) |
| **`cppStdLib ()`** | Platform C++ standard library flag (`"c++"` on macOS, `"stdc++"` elsewhere) |
| **`resolveCc ()`** | C compiler from `$CC`, defaulting to `"cc"` |
| **`resolveCxx ()`** | C++ compiler from `$CXX`, defaulting to `"c++"` |
| **`resolveAr ()`** | Archiver from `$AR`, defaulting to `"ar"` |
| **`hasTool prog`** | Probe whether `prog` is available on `PATH` (`which` on Unix, `where.exe` on Windows) |

### Incremental Builds, Filesystem & Subprocess Helpers

| Method | Description |
|---|---|
| **`log msg`** | Print a formatted `==> <msg>` progress line to stdout |
| **`isStaleOne out_path inputs`** | Return `true` if `out_path` does not exist or any path in `inputs` has a newer `mtime_ns` |
| **`writeFileIfChanged path data`** | Write `data` to `path` (creating parent dirs) only when missing or content differs; preserves `mtime` on no-op so downstream steps stay cached |
| **`collectFilesWithExt dir ext out`** | Recursively collect files ending in `ext` under `dir`, sorted deterministically in lexicographical order |
| **`tessCmd ()`** | Create a `/process/Command R` pre-initialized to `ctx.compiler ()` |
| **`addStdlibFlag @cmd`** | Append `--stdlib-root <path>` when `ctx.stdlibRoot ()` is non-empty |
| **`runChecked @cmd label`** | Execute `cmd` inheriting stdio and unwind `'BuildStepFailed` if exit status is non-zero |
| **`packAssets out_path asset_root inputs watch_dirs`** | Run `tess pack` incrementally (skipping rebuild when `out_path` is newer than all inputs, watched schema `.tess` files, and `package.tess`) |
| **`buildCargoRelease ...`** | Run `cargo build --release` only when `out_artifact` is stale relative to `watch_inputs` |

---

## Recipes

### 1. Compiling Native, Wasm32, and SPIR-V Targets

*(Tip: for shaders shared directly with CPU/Wasm code, prefer inline `shader.` / `shader [/attr/target .spirv64].` blocks inside `.tess` modules—they compile automatically with the enclosing binary or `.wasm` module and embed SPIR-V + reflection into `'Constant` data and `tess.shaders`. Use standalone `.shader.tess` build steps when emitting separate `.spv` files on disk.)*

```tess noplay
private buildShader = fun ctx: ptr $R (/build/BuildCtx R) -> () with (/build/NativeBuildEffects R).
    src = local ctx.path "src/shaders/scene.shader.tess"
    defer src.deinit ()
    spv = local ctx.outPath "scene.shader.spv"
    defer spv.deinit ()
    inputs = local [src.slice ()]
    unless ctx.isStaleOne (spv.slice ()) inputs[0 ..< 1]. return

    ctx.log "Compiling SPIR-V shader..."
    cmd = local ctx.tessCmd ()
    defer cmd.deinit ()
    cmd.arg "build"
    cmd.arg "--no-build-script"
    cmd.arg "--target=spv"
    ctx.addStdlibFlag @cmd
    cmd.arg "-o"
    cmd.arg (spv.slice ())
    cmd.arg (src.slice ())
    ctx.runChecked @cmd "shader compilation failed"

private buildPluginWasm = fun ctx: ptr $R (/build/BuildCtx R) -> () with (/build/NativeBuildEffects R).
    ctx.log "Compiling Wasm32 plugin..."
    cmd = local ctx.tessCmd ()
    defer cmd.deinit ()
    cmd.arg "build"
    cmd.arg "--no-build-script"
    cmd.arg "--target=wasm32"
    cmd.arg "--mode"
    cmd.arg (ctx.mode ())
    ctx.addStdlibFlag @cmd
    out_wasm = local ctx.outPath "plugins/mod.wasm"
    defer out_wasm.deinit ()
    cmd.arg "-o"
    cmd.arg (out_wasm.slice ())
    cmd.arg "src/mod_entry.tess"
    ctx.runChecked @cmd "wasm32 plugin build failed"
```

### 2. Compiling & Archiving Vendored C / C++ Libraries

```tess noplay
private buildVendorC = fun ctx: ptr $R (/build/BuildCtx R) -> () with (/build/NativeBuildEffects R).
    c_src = local ctx.path "vendor/foo.c"
    defer c_src.deinit ()
    obj = local ctx.outPath "obj/foo.o"
    defer obj.deinit ()
    lib = local ctx.outPath "lib/libfoo.a"
    defer lib.deinit ()

    inputs = local [c_src.slice ()]
    unless ctx.isStaleOne (lib.slice ()) inputs[0 ..< 1]. return

    obj_dir = local ctx.outPath "obj"
    defer obj_dir.deinit ()
    lib_dir = local ctx.outPath "lib"
    defer lib_dir.deinit ()
    /fs/mkdir R (obj_dir.slice ())
    /fs/mkdir R (lib_dir.slice ())

    ctx.log "Compiling vendor/foo.c..."
    cc = local (/process/Command R).init (ctx.resolveCc ())
    defer cc.deinit ()
    cc.arg "-std=c11"
    cc.arg "-O2"
    cc.arg "-c"
    cc.arg (c_src.slice ())
    cc.arg "-o"
    cc.arg (obj.slice ())
    ctx.runChecked @cc "C compilation failed"

    ar = local (/process/Command R).init (ctx.resolveAr ())
    defer ar.deinit ()
    ar.arg "rcs"
    ar.arg (lib.slice ())
    ar.arg (obj.slice ())
    ctx.runChecked @ar "archiving libfoo.a failed"
```

### 3. Deterministic Code Generation (`writeFileIfChanged`)

Use `ctx.writeFileIfChanged` whenever generating `.tess` source files (tables, embedded assets, version constants) so unchanged outputs do not invalidate downstream compilation caches:

```tess noplay
private genVersion = fun ctx: ptr $R (/build/BuildCtx R) -> () with (/build/NativeBuildEffects R).
    ver = local ctx.optionOr "version" "0.1.0"
    defer ver.deinit ()

    buf = local (/mem/ArrayList R U8).empty
    defer buf.deinit ()
    buf.appendSlice ";;; Auto-generated build metadata.\n\npublic version = \""
    buf.appendSlice (ver.slice ())
    buf.appendSlice "\"\n"

    dst = local ctx.path "src/gen_version.tess"
    defer dst.deinit ()
    when ctx.writeFileIfChanged (dst.slice ()) (buf.slice ()).
        ctx.log "Updated src/gen_version.tess"
```

### 4. Packing Declarative Assets into `.tesspack` Bundles (`addAssetPack` / `packAssets`)

Compile pure-Tess declarative data files (`*.data.tess` / `*.asset.tess`) and raw binary assets into a target-neutral, zero-copy `.tesspack` bundle directly from `build.tess`:

```tess noplay
public build = fun b: ptr $R (/build/Builder R) -> () with (/build/NativeBuildEffects R).
    inputs = local ["assets"]
    s_assets = b.addAssetPack
        "assets"
        "Compile declarative assets into tess-out/game.tesspack"
        "game.tesspack"
        "assets"
        inputs[0 ..< 1]
    _ = b.aliasStep "default" "Build assets" s_assets
```

For custom freshness tracking (e.g. watching additional schema source directories alongside `package.tess`), call `ctx.packAssets` directly inside a task callback.

For Wasm32 mod packages, add `.mod = "mod.data.tess"` (or an inline `.mod = { ... }` table) to `package.tess` so `tess build --target=wasm32` automatically embeds the canonical mod manifest into the `tess.mod` Wasm custom section.

### 5. Cross-Compilation & Release Distribution

Pass `--target=<triple>` (or read `-Dtarget=...` / `-Dmode=...`) and emit portable C11 or native binaries into `out_dir/dist/`:

```tess noplay
private buildDist = fun ctx: ptr $R (/build/BuildCtx R) -> () with (/build/NativeBuildEffects R).
    triple = local ctx.optionOr "target" "native"
    defer triple.deinit ()
    out_bin = local ctx.outPath "dist/my_app"
    defer out_bin.deinit ()

    cmd = local ctx.tessCmd ()
    defer cmd.deinit ()
    cmd.arg "build"
    cmd.arg "--no-build-script"
    cmd.arg "--mode"
    cmd.arg (ctx.mode ())
    cmd.arg "--target"
    cmd.arg (triple.slice ())
    ctx.addStdlibFlag @cmd
    cmd.arg "-o"
    cmd.arg (out_bin.slice ())
    cmd.arg "src/main.tess"
    ctx.runChecked @cmd "dist build failed"
```

---

## Sandboxed Wasmtime Mode (`--sandbox`)

For untrusted third-party packages or strict hermetic builds, `tess build --sandbox` compiles `build.tess` to Wasm32 and executes it inside a Wasmtime sandbox with zero ambient filesystem, network, or subprocess access.

In sandboxed mode, scripts export:

```tess noplay
public build = fun () -> () with /build/BuildEffects.
    src = /build/readInput "assets/shader.glsl"
    /build/log "Embedding shader asset..."
    /build/writeArtifact "gen/shader_copy.glsl" src
    /build/compileWasm "src/plugin.tess" "plugin.wasm"
```

Sandboxed host primitives enforce path confinement automatically:

| Function | Behavior & Isolation Guarantee |
|---|---|
| **`/build/log msg`** | Writes a log line to stderr |
| **`/build/outDir ()`** | Returns the project's configured `out_dir` |
| **`/build/step ()`** | Returns the requested step name (`"default"` unless `tess build <step>` was invoked) |
| **`/build/readInput rel_path`** | Reads a file relative to the project root; fails with `'PermissionDenied` on path traversal outside root |
| **`/build/writeArtifact rel_path data`** | Writes a generated artifact relative to `out_dir`; fails with `'PermissionDenied` if path escapes `out_dir` |
| **`/build/compileWasm entry_rel out_rel`** | Compiles a Tess entry file inside the project root into a `.wasm` artifact under `out_dir` |

---

## CLI Quick Reference

| Command | Effect |
|---|---|
| `tess build` | Run the `"default"` step of `build.tess`, or build the default `package.tess` target if no build script exists |
| `tess build <step>` | Execute named step `<step>` and all its transitive DAG dependencies |
| `tess build --list-steps` | List all named top-level steps declared on `Builder` |
| `tess build <step> -Dkey=val` | Pass build options readable via `ctx.option`, `ctx.optionOr`, and `ctx.optionBool` |
| `tess build <step> -- <args...>` | Forward raw CLI arguments readable via `ctx.passthroughCount` / `ctx.passthroughArg` |
| `tess build --no-build-script` | Bypass `build.tess` and invoke the compiler directly on manifest/entry targets |
| `tess build --sandbox` | Execute `build.tess` inside the hermetic Wasmtime sandbox (`--sandbox` requires the full `tess` binary with Wasmtime) |
| `tess build --offline --locked` | Build strictly offline from `./vendor/` or `~/.tess/pkg/` and require `package.lock.tess` to match `package.tess` |
| `tess build --override-dep kit=../kit` | Override a direct or transitive dependency with a local path without editing `package.tess` |
| `tess pkg fetch \| update \| vendor \| hash \| tree \| verify` | Fetch, update, vendor, hash, inspect, or verify hash-pinned git/tarball dependencies and `package.lock.tess` |

For the complete generated API signatures, see the **[`/build` Standard Library Reference](std/build.md)**.

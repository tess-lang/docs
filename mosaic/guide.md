# Mosaic Developer Guide

**Mosaic** is a bindless **Vulkan 1.3 + Wasmtime + ECS** 2D/3D engine written in pure Tess ([`tess-lang/mosaic`](https://github.com/tess-lang/mosaic)). It sits at **Layer 3** of the Tess ecosystem—built directly on Tess Core (`tess/` + freestanding `base/`) and the portable Layer 2 App Kit (`grout/`)—with **zero C++ dependencies** (replacing AMD VMA with a pure-Tess O(1) TLSF Vulkan sub-allocator).

See also:
- **[Architecture & Vulkan Allocator](architecture.md)** — Engine startup lifecycle, pure-Tess `VulkanAllocator` internals, and shared `("grout", "ecs")` linear memory.
- **[Bindless Renderer & Shaders](renderer.md)** — Single-descriptor-set bindless Vulkan 1.3, Buffer Device Address (BDA), inline SPIR-V shaders, `/grout/gfx`, `Renderer2D`, and hot-reloadable `.so` render passes.
- **[Plugin & Event Specification](plugins-and-events.md)** — `PluginHost`, capability policies, `"mosaic.render"` ABI, synchronous hierarchical/global events, double-buffered queued event channels, and built-in `EngineEvents`.
- **[Mosaic API Reference](api/index.md)** — Generated module-by-module API reference (`tess doc`).

---

## 1. Where Mosaic Fits

```text
Layer 3: Mosaic (`mosaic/`)
  Pure-Tess Vulkan 1.3 TLSF sub-allocator, bindless GPU context & CommandBuffer,
  inline SPIR-V 1.6 HotPipeline, /grout/gfx Vulkan backend, Renderer2D,
  HotRenderPass (.so), PluginHost ("mosaic.render"), and EngineEvents.
───────────────────────────────────────────────────────────────────────────────
Layer 2: Grout (`grout/`)
  Multi-World SoA ECS, AssetServer (.tesspack), ModOrchestrator, App schedules,
  GuestReloader / AssetReloader / NativeReloader, /grout/gfx, GLFW 3.4 /grout/window,
  and /grout/host (WasmHost, NativeHostRunner, EmbedCompiler).
───────────────────────────────────────────────────────────────────────────────
Layer 1: Tess Core (`tess/` + freestanding `base/`)
  Staged dependent types, capability regions, algebraic effects, effect [/attr/abi],
  EnvBuilder, Hook Chains, inline `shader [/attr/target .spirv64].`, *.asset.tess.
```

---

## 2. Quick Start

### Prerequisites

- **Tess toolchain (`tess`)** installed via `tessup` (or built from `tess/`).
- **Vulkan 1.3 loader & driver** (e.g. `libvulkan`, Mesa RADV/ANV/lavapipe, or NVIDIA/AMD drivers). Validation layers (`VK_LAYER_KHRONOS_VALIDATION`) are recommended for development and automatically used when present.
- **Rust (`cargo`)** only when building the bundled Wasmtime static library (`tess/deps/wasmtime`); **no C++ compiler or `libstdc++` is required**.

### Build & Run Commands

From `mosaic/` (with sibling `../tess`, `../base`, and `../grout` checkouts):

```sh
# List every task in mosaic/build.tess
tess build --list-steps

# Build dependencies, shaders, assets, Wasm32 plugins, and run the full test suite
tess build test

# Build & run the minimal single-file bindless Vulkan + inline SPIR-V demo
tess build run-demo

# Build & run the interactive 2D dungeon sandbox (Wasm32 hot-reload + .so HUD overlay)
tess build run-sandbox
```

Pass runtime flags to an example after `--`:

```sh
# Run the exact same 3 sandbox mods compiled natively via NativeHostRunner
tess build run-sandbox -- --native

# Disable the live file watcher or the native .so HUD overlay pass
tess build run-sandbox -- --no-watch
tess build run-sandbox -- --no-overlay
```

Set `MOSAIC_VALIDATION=1` to enable Vulkan validation layers during interactive runs:

```sh
MOSAIC_VALIDATION=1 tess build run-sandbox
```

---

## 3. Using Mosaic as a Package Dependency

Add `mosaic` (and its siblings `grout` / `tess`) to your project's `package.tess`:

```tess noplay
{
    .name = "my_game"
    .version = "0.1.0"
    .src = "src"
    .entry = "src/main.tess"
    .target = "native"
    .deps = {
        .mosaic = "../mosaic"
        .grout = "../grout"
        .tess = "../tess"
    }
    .c_headers = [
        "<stdio.h>"
        "<stdlib.h>"
        "<math.h>"
        "<vulkan/vulkan.h>"
        "\"tess_wasmtime.h\""
    ]
    .include_dirs = [
        "../mosaic/bindgen"
        "../tess/deps/wasmtime"
    ]
    .lib_dirs = [
        "../mosaic/tess-out"
        "../grout/tess-out/lib"
    ]
    .libs = [
        "glfw"
        "tess_wasmtime"
        "vulkan"
        "m"
        "dl"
        "pthread"
    ]
}
```

Import Mosaic subsystems through `/mosaic/...`:

```tess noplay
Api = /mosaic/api
Client = /mosaic/client/Client
Frame = /mosaic/frame
PH = /mosaic/plugin/host
Ev = /mosaic/events
R2D = /mosaic/render2d/batch
```

---

## 4. Minimal Host Loop

A complete Mosaic desktop host creates a `Client` (managing GLFW 3.4, Vulkan instance, device, pure-Tess `VulkanAllocator`, primary window/swapchain, and double-buffered command buffers) alongside a `PluginHost`:

```tess noplay
host = local PH/PluginHost.init ()
defer (host.deinit () catch ())

client = local Client.init Api/Config{
    .validation = true
    .application_name = "my_game"
    .application_version = Api/engine_version
    .main_window = {
        .title = "My Mosaic Game"
        .width = 1280
        .height = 720
        .flags = Api/default_window_flags
        .../refl/defaults
    }
    .../refl/defaults
}
defer client.deinit ()

gpu = client.gpu orelse unreachable
mw = client.main_window orelse unreachable
mw.show ()

frame_index = local U64 0
while not mw.shouldClose ().
    client.pollEvents ()
    mw.pollInput (host.input ())

    ext = mw.extent ()
    host.setRenderContext atlas_h white_h samp_h ext[0] ext[1]
    host.beginFrame dt now_ns
    host.tickAllWasmMods dt
    host.flush ()

    fid = Frame/idFromIndex frame_index
    cmd = client.getCommandBuffer fid
    drawn = local U32 0
    _ = mw.withFrame fid cmd. fun tgt.
        drawn <- renderer.renderQueue fid cmd tgt.target (host.renderQueue ()) elapsed_sec
        ()
    host.endFrame drawn (gpu.allocatorStats ()).used_bytes
    frame_index <- frame_index + 1

gpu.waitDeviceIdle ()
```

Notice that application host code imports **zero Vulkan, GLFW, or Wasmtime FFI symbols** directly.

---

## 5. Five-Axis Live Hot Reload

Mosaic's sandbox (`mosaic/examples/sandbox/`) demonstrates five independent live hot-reload axes running concurrently without restarting the process:

1. **Declarative `.asset.tess` / `.tesspack` reload:** Edit `examples/sandbox/assets/sandbox_config.asset.tess` (e.g. `.title` or `.camera_zoom`) and save. `AssetReloader` + `EmbedCompiler` recompile `sandbox.tesspack` in-process, atomically swap the mount in `AssetServer`, emit `AssetReloadedEvent`, and update the window title, size, and zoom immediately.
2. **Sandboxed Wasm32 mod reload (ECS intact):** Press `1` in the sandbox to toggle PhaseShift (cyan aura), then change `registerV1 ()` to `registerV2 ()` in `examples/sandbox/mods/behavior/main.tess` and save. `GuestReloader` validates the new Schema v2 `tess.abi` manifest, stages the new Wasm instance, swaps event handlers cleanly by `owner_id`, emits `ModReloadedEvent`, and turns the aura violet-gold with zero entity loss.
3. **Inline SPIR-V shader hot-swap:** Inline `shader [/attr/target .spirv64].` blobs embedded in `.wasm` `tess.shaders` custom sections are hashed (`spv_hash`) and atomically swapped via `VulkanGfxBackend` / `HotPipeline` with rollback on invalid SPIR-V or push-constant mismatch.
4. **Disk-watched SPIR-V shaders:** Standalone `.spv` + `.tess-spv.json` pairs watched by `HotPipeline.init` poll mtimes and rebuild pipelines cleanly while keeping the previous valid pipeline active on error.
5. **Native `--emit=sharedlib` `.so` render passes:** Edit `examples/sandbox/overlay_pass.tess` (e.g. change `accent_r`/`accent_g`/`accent_b`) and save. `HotRenderPass` (`NativeReloader`) compiles a versioned `.so`, hands off state via `export_state` → `on_reload`, and swaps the HUD pass live.

### Sandbox Controls

| Key | Action |
|---|---|
| `WASD` / Arrows / `HJKL` | Move hero and bump-attack adjacent enemies |
| `Space` | Fire an arcane bolt projectile |
| `1` | Toggle **PhaseShift** (damage immunity, phase through cracked walls, rotating aura) |
| `2` | Toggle **Burning** (ember tint + amplified damage) |
| `3` | Spawn a goblin + spark burst |
| `R` | Restore hero HP |
| `Tab` | Toggle the native `.so` HUD overlay pass |
| `Escape` | Quit cleanly |

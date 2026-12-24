# Tess Documentation

Canonical language and ecosystem documentation for **Tess** (`https://tess-lang.dev/docs/`).

## Language & Toolchain

- **[Guided Walkthrough](walkthrough.md):** Progressive tour of Tess syntax, places and regions, algebraic effects, first-class `patt` extractors, orphan-free interfaces, and multi-target builds (`wasm32`, native SSA/C11, SPIR-V).
- **[Quick Reference](reference.md):** Concise cheatsheet covering installation (`tessup` and source bootstrap), CLI commands, operator precedence and spacing rules, types, attributes, conversions, and the base library (`/` modules).
- **[Build System Guide](build-guide.md):** Guide to `package.tess` manifests, native cached DAG `build.tess` scripts (`/build/*`), vendored native dependencies, and `--sandbox` Wasmtime builds.
- **[Base Library API Reference](base/index.md):** Generated Markdown API documentation for the Prelude, compiler intrinsics, and all 25 base library modules (`tess doc --base`).
- **[Language Specification](spec.md):** Complete formal specification of lexical/layout syntax, elaboration & NbE typechecking, Non-Goals, Runtime MIR, backends, ABI/artifact schemas, CLI driver, host runtime, and LSP 3.17.

## Coming from Another Language

- **[Tess for C Programmers](guides/from-c.md):** Regions and slices vs. raw pointers, explicit conversions, `defer` and `/ctrl/Err`, `external "c"`, and `tess bindgen`.
- **[Tess for Zig Programmers](guides/from-zig.md):** Staged dependent types (NbE) vs. `comptime`, algebraic `/mem/Alloc` effects, orphan-free interfaces, and `build.tess`.
- **[Tess for Rust Programmers](guides/from-rust.md):** Capability regions vs. borrow checking, algebraic effects vs. `Result`/`async`, scoped interfaces vs. global traits, and explicit `defer` cleanup.

## Layer 2 App Kit (Grout)

- **[Tess Grout Architecture & Developer Guide](grout/guide.md):** Walkthrough of the first-party portable Layer 2 App Kit ([`tess-lang/grout`](https://github.com/tess-lang/grout)): Multi-World ECS, `AssetServer`, two-tier `ModOrchestrator`, `App` schedules & `GroutTime`, unified hot reload (`GuestReloader`, `AssetReloader`, `NativeReloader`, `/refl` migration), portable `/grout/gfx`, `/grout/ui`, vendored GLFW 3.4 `/grout/window`, and opt-in native `/grout/host`.
- **[Tess Grout Quick Reference](grout/reference.md):** Concise overview of all 9 `/grout/*` modules, compiler-lowered boundary effects, and `grout/build.tess` steps.
- **[Tess Grout API Reference](grout/api/index.md):** Generated Markdown API documentation for all 9 `/grout/*` modules (`/grout/app`, `/grout/asset`, `/grout/ecs`, `/grout/gfx`, `/grout/host`, `/grout/mod`, `/grout/reload`, `/grout/ui`, `/grout/window`).

## Layer 3 Engine (Mosaic)

- **[Mosaic Developer Guide](mosaic/guide.md):** Quickstart, package setup, host loop, and 5-axis live hot-reload walkthrough for the pure-Tess Vulkan 1.3 + Wasmtime + ECS engine ([`tess-lang/mosaic`](https://github.com/tess-lang/mosaic)).
- **[Mosaic Architecture & Vulkan Sub-Allocator](mosaic/architecture.md):** Two-phase `Client`/`Window` lifecycle, Vulkan 1.3 baseline, pure-Tess O(1) TLSF `VulkanAllocator`, and shared `("grout", "ecs")` linear memory.
- **[Mosaic Bindless Renderer & Shaders](mosaic/renderer.md):** Global bindless descriptor model, Buffer Device Address (BDA), dynamic rendering, inline SPIR-V 1.6 `HotPipeline`, `/grout/gfx` backend, `Renderer2D`, and native `.so` `HotRenderPass`.
- **[Mosaic Plugin & Event Specification](mosaic/plugins-and-events.md):** `PluginHost`, capability policies, `"mosaic.render"` ABI, unified synchronous/global/queued `/mosaic/events` API, and built-in portable `EngineEvents`.
- **[Mosaic API Reference](mosaic/api/index.md):** Generated Markdown API documentation for Mosaic's public subsystems (`/mosaic/api`, `/mosaic/client`, `/mosaic/events`, `/mosaic/frame`, `/mosaic/gpu`, `/mosaic/plugin/host`, `/mosaic/render2d`, `/mosaic/sdk/render`, `/mosaic/ui`, `/mosaic/window`).

## Standalone UI Framework (Slate)

- **[Slate Developer Guide](slate/guide.md):** Quickstart, immediate-mode `effect Ui` & `UiContext R` guide, 6-pass layout/inline-flow walkthrough, single-class `StyleSheet` theming, bundled Noto Sans + Mono typography, and Mosaic Vulkan 1.3 / Grout WebGPU+WebGL2 SDF rendering.
- **[Slate Quick Reference](slate/reference.md):** Concise overview of all 5 `/slate/*` modules (`/slate/core`, `/slate/widgets`, `/slate/text`, `/slate/font`, `/slate/testing`) and `slate/` verification steps.
- **[Slate API Reference](slate/api/index.md):** Generated Markdown API documentation for all 5 `/slate/*` modules (`tess doc --manifest slate/package.tess`).
- **[Slate Design Document](slate/design.md):** Full architectural specification of Slate's layout, text shaping, theming, and renderer contract.

## Standalone Compiler Infrastructure (`mica/` & `granite/`)

- **[Mica API Reference](mica/api/index.md):** Generated Markdown API documentation and `doc-index.json` for `/mica/x86_64` and `/mica/aarch64` (`tess doc --manifest mica/package.tess`).
- **[Granite API Reference](granite/api/index.md):** Generated Markdown API documentation and `doc-index.json` for the freestanding SSA compiler backend (`tess doc --manifest granite/package.tess`).

## Ecosystem Stability Tiers

| Package | Layer | Stability Tier | Notes |
|---|---|---|---|
| `base/` | Layer 1 | Freezing for `v1.0` | Core freestanding and host-layered modules (`/ctrl`, `/mem`, `/ops`, `/math`, `/fixed`, `/str`, `/unicode`, `/io`, `/fs`, `/asset`, `/ext`, etc.). |
| `mica/`, `granite/` | Layer 1 (Infra) | Freezing for `v1.0` | Standalone ISA and SSA libraries with versioned C11 headers (`libmica_*`, `libgranite`). |
| `grout/` | Layer 2 | Provisional (stabilizing) | Portable App Kit; boundary effect ABIs (`"grout.*"`) follow Schema v2 manifests. |
| `slate/` | Layer 2 (UI) | Provisional (stabilizing) | Immediate-mode UI core, text shaping, font engine, and starter widgets. |
| `mosaic/` | Layer 3 | Active development | Opinionated Vulkan 1.3 game engine driving `v1.0` proof points. |

## License

Licensed under the **zlib License** (see [LICENSE](LICENSE)).

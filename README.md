# Tess Documentation

Canonical language documentation for the **Tess** programming language (`https://tess-lang.dev/docs/`).

## Documents

- **[Guided Walkthrough](walkthrough.md)** — Progressive tour of Tess syntax, places and regions, algebraic effects, first-class `patt` extractors, orphan-free interfaces, and multi-target builds (`wasm32`, native SSA/C11, SPIR-V).
- **[Quick Reference](reference.md)** — Concise cheatsheet covering installation (`tessup` and source bootstrap), CLI commands, operator precedence and spacing rules, types, attributes, conversions, and the standard library (`/` modules).
- **[Build System Guide](build-guide.md)** — Guide to `package.tess` manifests, native cached DAG `build.tess` scripts (`/build/*`), vendored C/C++/Cargo dependencies, and `--sandbox` Wasmtime builds.
- **[Base Library API Reference](base/index.md)** — Generated Markdown API documentation for the Prelude, compiler intrinsics, and all 24 base library modules (`tess doc --base`).
- **[Language Specification](spec.md)** — Complete formal specification of lexical/layout syntax, elaboration & NbE typechecking, Runtime MIR, backends, CLI driver, host runtime, and LSP 3.17.

## Layer 2 App Kit (Grout)

- **[Tess Grout Architecture & Developer Guide](grout/guide.md)** — Walkthrough of the first-party portable Layer 2 App Kit ([`tess-lang/grout`](https://github.com/tess-lang/grout)): Multi-World ECS, `AssetServer`, two-tier `ModOrchestrator`, `App` schedules & `GroutTime`, unified hot reload (`GuestReloader`, `AssetReloader`, `NativeReloader`, `/refl` migration), portable `/grout/gfx`, vendored GLFW 3.4 `/grout/window`, and opt-in native `/grout/host`.
- **[Tess Grout Quick Reference](grout/reference.md)** — Concise overview of all 8 `/grout/*` modules, compiler-lowered boundary effects (`"grout.ecs"`, `"grout.ecs.slab"`, `"grout.events"`, `"grout.time"`, `"grout.mod"`, `"grout.gfx"`, `"grout.window"`, `"grout.input"`), and `grout/build.tess` steps.
- **[Tess Grout API Reference](grout/api/index.md)** — Generated Markdown API documentation for all 8 `/grout/*` modules (`/grout/app`, `/grout/asset`, `/grout/ecs`, `/grout/gfx`, `/grout/host`, `/grout/mod`, `/grout/reload`, `/grout/window`).

## Layer 3 Engine (Mosaic)

- **[Mosaic Developer Guide](mosaic/guide.md)** — Quickstart, package setup, host loop, and 5-axis live hot-reload walkthrough for the pure-Tess Vulkan 1.3 + Wasmtime + ECS engine ([`tess-lang/mosaic`](https://github.com/tess-lang/mosaic)).
- **[Mosaic Architecture & Vulkan Sub-Allocator](mosaic/architecture.md)** — Two-phase `Client`/`Window` lifecycle, required Vulkan 1.3 baseline, pure-Tess O(1) TLSF `VulkanAllocator` (zero C++/VMA), and shared `("grout", "ecs")` linear memory.
- **[Mosaic Bindless Renderer & Shaders](mosaic/renderer.md)** — Global bindless descriptor model, Buffer Device Address (BDA), dynamic rendering, inline SPIR-V 1.6 `HotPipeline`, `/grout/gfx` backend, `Renderer2D`, and native `.so` `HotRenderPass`.
- **[Mosaic Plugin & Event Specification](mosaic/plugins-and-events.md)** — `PluginHost`, capability policies, `"mosaic.render"` ABI, reworked unified synchronous/global/queued `/mosaic/events` API, and built-in portable `EngineEvents`.
- **[Mosaic API Reference](mosaic/api/index.md)** — Generated Markdown API documentation for Mosaic's public subsystems (`/mosaic/api`, `/mosaic/client`, `/mosaic/events`, `/mosaic/frame`, `/mosaic/gpu`, `/mosaic/plugin/host`, `/mosaic/render2d`, `/mosaic/sdk/render`, `/mosaic/window`).

## Standalone UI Framework (Slate)

- **[Slate Design Document](slate/design.md)** — Architectural specification for the standalone freestanding immediate-mode UI framework (`slate/`): 6-pass layout solver (logical LTR/RTL flex, flex-wrap, rich BiDi inline flow, floating overlays with collision & modal focus trapping), single-class `StyleSheet` inheritance, pure-Tess UAX #9/14/24 & OpenType GSUB/GPOS shaping (HarfBuzz dev oracle), pure-Tess `.ttf` rasterization, starter widgets, Mosaic Vulkan & Grout WebGPU SDF renderers, and Phase 4 UI DSL baseline.

## License

Licensed under the **zlib License** — see [LICENSE](LICENSE).

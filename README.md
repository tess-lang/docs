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

## License

Licensed under the **zlib License** — see [LICENSE](LICENSE).

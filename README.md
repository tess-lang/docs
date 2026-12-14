# Tess Documentation

Canonical language documentation for the **Tess** programming language (`https://tess-lang.dev/docs/`).

## Documents

- **[Guided Walkthrough](walkthrough.md)** — Progressive tour of Tess syntax, places and regions, algebraic effects, first-class `patt` extractors, orphan-free interfaces, and multi-target builds (`wasm32`, native QBE/C11, SPIR-V).
- **[Quick Reference](reference.md)** — Concise cheatsheet covering installation (`tessup` and source bootstrap), CLI commands, operator precedence and spacing rules, types, attributes, conversions, and the standard library (`/` modules).
- **[Build System Guide](build-guide.md)** — Guide to `package.tess` manifests, native cached DAG `build.tess` scripts (`/build/*`), vendored C/C++/Cargo dependencies, and `--sandbox` Wasmtime builds.
- **[Standard Library API Reference](std/index.md)** — Generated Markdown API documentation for the Prelude, compiler intrinsics, and all 23 standard library modules (`tess doc --stdlib`).
- **[Language Specification](spec.md)** — Complete formal specification of lexical/layout syntax, elaboration & NbE typechecking, Runtime MIR, backends, CLI driver, host runtime, and LSP 3.17.

## Layer 2 App Kit

- **[Tess Kit Architecture & Developer Guide](kit/guide.md)** — Walkthrough of the first-party portable Layer 2 App Kit ([`tess-lang/kit`](https://github.com/tess-lang/kit)): Multi-World ECS, `AssetServer`, two-tier `ModOrchestrator`, `App` schedules & `KitTime`, unified hot reload (`GuestReloader`, `AssetReloader`, `NativeReloader`, `/refl` migration), portable `/kit/gfx`, vendored GLFW 3.4 `/kit/window`, and opt-in native `/kit/host`.
- **[Tess Kit Quick Reference](kit/reference.md)** — Concise overview of all 8 `/kit/*` modules, compiler-lowered boundary effects (`"kit.ecs"`, `"kit.ecs.slab"`, `"kit.events"`, `"kit.time"`, `"kit.mod"`, `"kit.gfx"`, `"kit.window"`, `"kit.input"`), and `kit/build.tess` steps.
- **[Tess Kit API Reference](kit/api/index.md)** — Generated Markdown API documentation for all 8 `/kit/*` modules (`/kit/app`, `/kit/asset`, `/kit/ecs`, `/kit/gfx`, `/kit/host`, `/kit/mod`, `/kit/reload`, `/kit/window`).

## License

Licensed under the **zlib License** — see [LICENSE](LICENSE).

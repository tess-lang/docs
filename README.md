# Tess Documentation

Canonical language documentation for the **Tess** programming language (`https://tess-lang.dev/docs/`).

## Documents

- **[Guided Walkthrough](walkthrough.md)** — Progressive tour of Tess syntax, places and regions, algebraic effects, first-class `patt` extractors, orphan-free interfaces, and multi-target builds (`wasm32`, native QBE/C11, SPIR-V).
- **[Quick Reference](reference.md)** — Concise cheatsheet covering installation (`tessup` and source bootstrap), CLI commands, operator precedence and spacing rules, types, attributes, conversions, and the standard library (`/` modules).
- **[Build System Guide](build-guide.md)** — Guide to `package.tess` manifests, native cached DAG `build.tess` scripts (`/build/*`), vendored C/C++/Cargo dependencies, and `--sandbox` Wasmtime builds.
- **[Standard Library API Reference](std/index.md)** — Generated Markdown API documentation for the Prelude, compiler intrinsics, and all 23 standard library modules (`tess doc --stdlib`).
- **[Language Specification](spec.md)** — Complete formal specification of lexical/layout syntax, elaboration & NbE typechecking, Runtime MIR, backends, CLI driver, host runtime, and LSP 3.17.

## Layer 2 App Kit

- **[Tess Kit Documentation](https://github.com/tess-lang/kit/tree/main/docs)** — Architecture guide and API reference for the first-party portable Layer 2 App Kit (`/kit/ecs`, `/kit/asset`, `/kit/mod`, `/kit/app`, `/kit/reload`, `/kit/gfx`, `/kit/window`) across native desktops and WebGPU browsers.

## License

Licensed under the **zlib License** — see [LICENSE](LICENSE).

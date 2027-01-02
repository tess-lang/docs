# Tess Specification

This document is the complete specification of the **Tess** programming
language and toolchain: lexical, layout, and surface syntax; static and dynamic
language semantics; the lexical Prelude, compiler intrinsics, and base
library (`base/*.tess`); Runtime MIR, optimization, WebAssembly (`wasm32`),
SPIR-V (`spirv32`/`spirv64`), and native (`native`/`x86_64`/`aarch64` via the
self-hosted SSA backend or C11) code generation; the self-hosted `tess` CLI
driver, project manifest, test runner, debugger, linter, search engine, and
host runtime; and the self-hosted `tess lsp` Language Server Protocol (LSP 3.17)
server.

## Table of Contents

- [Language Overview & Design Philosophy](#language-overview--design-philosophy)
  - [Phase-Directed Staged Dependent Evaluation](#phase-directed-staged-dependent-evaluation)
  - [Bidirectional Typechecking & Polar Algebraic Subtyping](#bidirectional-typechecking--polar-algebraic-subtyping)
  - [Capability-Based Regions & First-Class Places](#capability-based-regions--first-class-places)
  - [Row-Polymorphic Algebraic Effects with Cost-Stratified Lowering](#row-polymorphic-algebraic-effects-with-cost-stratified-lowering)
  - [First-Class, Orphan-Free Interfaces & Static Dispatch](#first-class-orphan-free-interfaces--static-dispatch)
  - [Pointer-to-DST Composition & Uniform Attribute Rows](#pointer-to-dst-composition--uniform-attribute-rows)
  - [Syntax, Pattern Matching & Target Architecture](#syntax-pattern-matching--target-architecture)
  - [Non-Goals: What Tess Is Not Trying to Do](#non-goals-what-tess-is-not-trying-to-do)
- [**Lexical, Layout & Surface Syntax**](#lexical-layout--surface-syntax)
  - [Frontend Pipeline Overview](#frontend-pipeline-overview)
  - [Source Encoding & Line Structure](#source-encoding--line-structure)
  - [Lexical Grammar](#lexical-grammar)
    - [Trivia & Token Attachment](#trivia--token-attachment)
    - [Escaped Tokens (`\...`)](#escaped-tokens-)
    - [Identifiers & Reserved Keywords](#identifiers--reserved-keywords)
    - [Numeric Literals](#numeric-literals)
    - [Codepoint & String Literals](#codepoint--string-literals)
    - [Operators & Punctuation](#operators--punctuation)
  - [Spacing & Layout Model](#spacing--layout-model)
    - [Token Adjacency (`Spacing`)](#token-adjacency-spacing)
    - [Dominator Guard (`domGuard`)](#dominator-guard-domguard)
    - [Blocks & Indentation](#blocks--indentation)
    - [Juxtaposition Application](#juxtaposition-application)
  - [Precedence, Associativity & Spacing-Sensitive Operators](#precedence-associativity--spacing-sensitive-operators)
    - [Precedence Hierarchy](#precedence-hierarchy)
    - [Spacing-Sensitive Operator Matrix](#spacing-sensitive-operator-matrix)
    - [Trailing-Dot Block Calls (`lhs. body`)](#trailing-dot-block-calls-lhs-body)
  - [Compound & Keyword Constructs](#compound--keyword-constructs)
    - [Delimited Compounds & Labels](#delimited-compounds--labels)
    - [Control Flow, Loops, Jumps & `defer`](#control-flow-loops-jumps--defer)
    - [Callables & Type/Interface Declarations](#callables--typeinterface-declarations)
    - [Prefix Keywords, Constructors & Header Modifiers](#prefix-keywords-constructors--header-modifiers)
  - [CST-to-AST Reduction (`Reducer`)](#cst-to-ast-reduction-reducer)
  - [Error Recovery & Canonical Formatting](#error-recovery--canonical-formatting)
    - [Frontend Multi-Error Recovery](#frontend-multi-error-recovery)
    - [Canonical Formatting (`tess fmt`)](#canonical-formatting-tess-fmt)
- [**Language Semantics**](#language-semantics)
  - [Overview, Compilation Model & Notation](#overview-compilation-model--notation)
    - [Semantic Pillars](#semantic-pillars)
    - [Semantic Phases](#semantic-phases)
    - [Notation & Metavariables](#notation--metavariables)
  - [Bindings, Scope, Staging, Evaluation Order & Mutual Recursion](#bindings-scope-staging-evaluation-order--mutual-recursion)
    - [Variable Stages & Implicity (`BoundConfig`)](#variable-stages--implicity-boundconfig)
    - [Phase-Directed Staging Boundary](#phase-directed-staging-boundary)
    - [Evaluation Order & Sequencing](#evaluation-order--sequencing)
    - [Binding Mutability Classes](#binding-mutability-classes)
    - [Out-of-Order Visibility & Tarjan SCC Mutual Recursion](#out-of-order-visibility--tarjan-scc-mutual-recursion)
  - [Compile-Time Evaluation & Normalization (NbE)](#compile-time-evaluation--normalization-nbe)
    - [Semantic Domain & Reduction Rules](#semantic-domain--reduction-rules)
    - [Built-In Compile-Time Reductions](#built-in-compile-time-reductions)
    - [Termination & Divergence Guards](#termination--divergence-guards)
  - [Type System, Polar Subtyping & Peer Resolution](#type-system-polar-subtyping--peer-resolution)
    - [Type Universe & Staging Classification](#type-universe--staging-classification)
    - [Bidirectional Typechecking (`infer` / `check`)](#bidirectional-typechecking-infer--check)
    - [Dependent Application, Implicit Arguments, Inline Binders & Variadics](#dependent-application-implicit-arguments-inline-binders--variadics)
    - [Polar Algebraic Subtyping (`simple-sub`) & Unification](#polar-algebraic-subtyping-simple-sub--unification)
    - [Peer Type Resolution (`peer(T₁, T₂)`)](#peer-type-resolution-peert-t)
  - [Collection & Memory Type Constructors, DSTs & Attribute Rows (`/attr/*`)](#collection--memory-type-constructors-dsts--attribute-rows-attr)
    - [Core Design Principles](#core-design-principles)
    - [The `/attr` Namespace](#the-attr-namespace)
    - [Surface Syntax & Positional Grammar](#surface-syntax--positional-grammar)
    - [Attribute Support Matrix & Validation Rules](#attribute-support-matrix--validation-rules)
    - [Canonical Core IR Representation](#canonical-core-ir-representation)
  - [Memory Model, Regions, Mutability, Places & Validity](#memory-model-regions-mutability-places--validity)
    - [Regions, Aliasing & Scoped Lifetimes](#regions-aliasing--scoped-lifetimes)
    - [First-Class Comptime Places (`Place R T`), Auto-Read Coercion & Addressability](#first-class-comptime-places-place-r-t-auto-read-coercion--addressability)
    - [Capability-Checked Memory Access](#capability-checked-memory-access)
    - [Indexing, Slicing, `/ops/Index` & Sentinel Rules](#indexing-slicing-opsindex--sentinel-rules)
    - [Method Receiver Sugar (`x.method args...`)](#method-receiver-sugar-xmethod-args)
    - [`undefined`, `unreachable`, `trap` & Memory Validity](#undefined-unreachable-trap--memory-validity)
  - [Value Construction, Defaults & Explicit Conversions](#value-construction-defaults--explicit-conversions)
    - [Struct & Union Construction (`T { ... }`, `.tag expr`)](#struct--union-construction-t----tag-expr)
    - [Sequence & Tuple Construction](#sequence--tuple-construction)
    - [Tier 1 — Implicit Lossless Coercions & Type Prefixing (`T expr`)](#tier-1--implicit-lossless-coercions--type-prefixing-t-expr)
    - [Tier 2 — Fallible / Lossy Value Conversions (`/refl/convert` & `/refl/convertChecked`)](#tier-2--fallible--lossy-value-conversions-reflconvert--reflconvertchecked)
    - [Tier 3 — Bit Reinterpretation, `/unsafe/Transmute` & Low-Level Intrinsics](#tier-3--bit-reinterpretation-unsafetransmute--low-level-intrinsics)
  - [Algebraic Effects, Handlers & Unified `defer`](#algebraic-effects-handlers--unified-defer)
    - [Effect Classes & Continuation Styles](#effect-classes--continuation-styles)
    - [Strict Effect Checking](#strict-effect-checking)
    - [`where` Blocks, `catch` Sugar & `/unsafe/eraseAction`](#where-blocks-catch-sugar--unsafeeraseaction)
    - [Unified `defer` (Scope-Exit `where`)](#unified-defer-scope-exit-where)
  - [Control Flow, `select` & Pattern Matching](#control-flow-select--pattern-matching)
    - [Conditionals & Branchless `select`](#conditionals--branchless-select)
    - [Loops & Region-Labeled Control Flow](#loops--region-labeled-control-flow)
    - [Diverging Expressions & Optional Unwrapping](#diverging-expressions--optional-unwrapping)
    - [Pattern Matching (`match`, `is`, `patt`)](#pattern-matching-match-is-patt)
  - [Interfaces, Instances & Static Dispatch](#interfaces-instances--static-dispatch)
    - [First-Class Interfaces, Nominal Identity & Instances](#first-class-interfaces-nominal-identity--instances)
    - [Orphan-Free Scoping & Three-Tier Resolution Priority](#orphan-free-scoping--three-tier-resolution-priority)
    - [Canonical `/ops/*` Operator Dispatch & Static Monomorphization](#canonical-ops-operator-dispatch--static-monomorphization)
  - [Arithmetic, Bitwise, Floating-Point & Runtime Safety](#arithmetic-bitwise-floating-point--runtime-safety)
    - [Integer Arithmetic Modes](#integer-arithmetic-modes)
    - [Bitwise & Shift Operators & Intrinsics (`/instr/*`)](#bitwise--shift-operators--intrinsics-instr)
    - [Floating-Point Semantics (`F16`, `F32`, `F64`, `F128`)](#floating-point-semantics-f16-f32-f64-f128)
    - [Compile-Time Range Propagation](#compile-time-range-propagation)
  - [Monomorphization, Closures & Runtime Lowering](#monomorphization-closures--runtime-lowering)
    - [Monomorphization & Comptime-Only Rejection](#monomorphization--comptime-only-rejection)
    - [Runtime Numeric Concretization](#runtime-numeric-concretization)
    - [Non-Escaping Stack-Allocated Closures](#non-escaping-stack-allocated-closures)
  - [Data Layout, Reflection & Target ABI](#data-layout-reflection--target-abi)
    - [Parameterized `DataLayout` & Targets](#parameterized-datalayout--targets)
    - [Type Layout Formulas](#type-layout-formulas)
    - [Layout Reflection Intrinsics (`/refl/*`)](#layout-reflection-intrinsics-refl)
    - [Target Memory Spaces & Target ABIs](#target-memory-spaces--target-abis)
  - [Modules, Visibility, Prelude & FFI](#modules-visibility-prelude--ffi)
    - [Path Roots & Resolution](#path-roots--resolution)
    - [Built-In Prelude & Intrinsic Namespaces](#built-in-prelude--intrinsic-namespaces)
    - [Visibility & Encapsulation](#visibility--encapsulation)
    - [Foreign Function Interface (Wasm & C FFI)](#foreign-function-interface-wasm--c-ffi)
- [**Prelude, Intrinsics & Standard Library**](#prelude-intrinsics--standard-library)
  - [Resolution & Layering Model](#resolution--layering-model)
  - [Lexical Prelude](#lexical-prelude)
  - [Compiler-Only Intrinsic Namespaces](#compiler-only-intrinsic-namespaces)
    - [`/instr/*` — Low-Level Arithmetic, Bitwise, Shift & Cast Ops](#instr--low-level-arithmetic-bitwise-shift--cast-ops)
    - [`/refl/*` — Layout Reflection & Explicit Conversions](#refl--layout-reflection--explicit-conversions)
    - [`/attr/*` — Type, Pointer, Memory & Shader Attributes](#attr--type-pointer-memory--shader-attributes)
    - [`/ops/*` — Operator Interfaces & String Helpers](#ops--operator-interfaces--string-helpers)
    - [`/unsafe/*` & `/comptime/*`](#unsafe--comptime)
  - [`/ctrl/*` — Control Flow, Errors & Standard Effects](#ctrl--control-flow-errors--standard-effects)
  - [`/mem/*` — Memory, Slices, Alignment & Containers](#mem--memory-slices-alignment--containers)
  - [`/math/*` — Math Constants, Float Ops & Integer Helpers](#math--math-constants-float-ops--integer-helpers)
  - [`/fixed/*` — Pure-Integer Fixed-Point Math & Linear Algebra](#fixed--pure-integer-fixed-point-math--linear-algebra)
  - [`/bits/*` — Bit-Manipulation, Alignment, Endian, LEB128 & Byte Cursor](#bits--bit-manipulation-alignment-endian-leb128--byte-cursor)
  - [`/hash/*` — Hashing, `Hash` Interface & SHA-256](#hash--hashing-hash-interface--sha-256)
  - [`/c/*` — C ABI Interop & Allocator](#c--c-abi-interop--allocator)
  - [`/asset/*` — Pure-Tess Declarative Data Files, Zero-Copy Relative Types & `.tesspack`](#asset--pure-tess-declarative-data-files-zero-copy-relative-types--tesspack)
  - [`/gpu/*` — SPIR-V Barriers, Sampling & Inline Shader Reflection](#gpu--spir-v-barriers-sampling--inline-shader-reflection)
  - [`/unicode/*` — Unicode 18.0.0 Encoding, Properties, Width, Graphemes & Normalization](#unicode--unicode-1800-encoding-properties-width-graphemes--normalization)
  - [`/str/*` — Strings, ASCII & Numeric Parsing/Formatting](#str--strings-ascii--numeric-parsingformatting)
  - [`/io/*` — Algebraic Byte-Stream Effects (`In` / `Out`) & Value Formatting](#io--algebraic-byte-stream-effects-in--out--value-formatting)
  - [`/fs/*` — Split Effect-First Filesystem (`FsRead` / `FsWrite`)](#fs--split-effect-first-filesystem-fsread--fswrite)
  - [`/process/*` — Effect-First Subprocess Execution](#process--effect-first-subprocess-execution)
  - [`/time/*` — 128-bit Monotonic & Wall-Clock Time](#time--128-bit-monotonic--wall-clock-time)
  - [`/thread/*` — Multi-Threading, Atomics, Sync Primitives & Thread Affinity](#thread--multi-threading-atomics-sync-primitives--thread-affinity)
  - [`/async/*` — Colorless Async I/O & Structured Concurrency](#async--colorless-async-io--structured-concurrency)
  - [`/json/*` — Streaming Scanner, Flat DOM & Writer](#json--streaming-scanner-flat-dom--writer)
  - [`/markdown/*` — Pure-Tess CommonMark/GFM Renderer](#markdown--pure-tess-commonmarkgfm-renderer)
  - [`/ext/*` — Extension ABI Manifests, Capability Policies & Hook Chains](#ext--extension-abi-manifests-capability-policies--hook-chains)
  - [`/testing/*` — Test Assertions](#testing--test-assertions)
  - [`/host/*` — Host Runtime, Dynamic Loading & Capability-Gated I/O](#host--host-runtime-dynamic-loading--capability-gated-io)
  - [`/build/*` — Tier 2 Build Script API](#build--tier-2-build-script-api)
- [**Backend, MIR Optimizer & Codegen**](#backend-mir-optimizer--codegen)
  - [Backend Pipeline Overview](#backend-pipeline-overview)
  - [Runtime MIR Representation](#runtime-mir-representation)
  - [MIR Optimizer](#mir-optimizer)
    - [Levels, Safety Invariants & Compaction](#levels-safety-invariants--compaction)
    - [Pass 1 — Constant Folding, Algebraic Identities & CFG Pruning](#pass-1--constant-folding-algebraic-identities--cfg-pruning)
    - [Pass 2 — Function & Module Dead Code Elimination](#pass-2--function--module-dead-code-elimination)
    - [Pass 3 — Stack-Slot Promotion & Struct SROA](#pass-3--stack-slot-promotion--struct-sroa)
    - [Pass 4 — Multi-Memory-Aware Load/Store Forwarding & DSE](#pass-4--multi-memory-aware-loadstore-forwarding--dse)
    - [Pass 5 — Closure Devirtualization & Bottom-Up Inlining](#pass-5--closure-devirtualization--bottom-up-inlining)
    - [Pass 6 — Trivial `try_table` & EH Simplification](#pass-6--trivial-try_table--eh-simplification)
    - [Pass 7 — SIMD128 Loop Auto-Vectorization](#pass-7--simd128-loop-auto-vectorization)
    - [Pass 8 — Structural MirType Canonicalization & Bisimulation ICF](#pass-8--structural-mirtype-canonicalization--bisimulation-icf)
    - [Pass 9 — Path-Sensitive Interval Narrowing & Relational Bounds-Check Elimination](#pass-9--path-sensitive-interval-narrowing--relational-bounds-check-elimination)
  - [Wasm32 Code Generation](#wasm32-code-generation)
    - [Multi-Memory Lowering](#multi-memory-lowering)
    - [Shadow Stack, Wasm EH & WasmFX](#shadow-stack-wasm-eh--wasmfx)
    - [Native SIMD128 (`v128`) Lowering](#native-simd128-v128-lowering)
    - [Emitter-Level Optimizations (`EmitOptions.optimize`)](#emitter-level-optimizations-emitoptionsoptimize)
    - [Embedded Custom Sections (`tess.abi`, `tess.shaders`, `tess.mod`) & Schema v2 ABI](#embedded-custom-sections-tessabi-tessshaders-tessmod--schema-v2-abi)
  - [SPIR-V Code Generation](#spir-v-code-generation)
    - [Targets, Storage Classes & Shader Attributes](#targets-storage-classes--shader-attributes)
    - [GPU Optimization & Legality Verification](#gpu-optimization--legality-verification)
    - [Binary Layout, Type Lowering & Control Flow](#binary-layout-type-lowering--control-flow)
    - [Inline Shaders (`shader [attrs].`)](#inline-shaders-shader-attrs)
    - [Disassembly, Validation & CLI / Playground Integration](#disassembly-validation--cli--playground-integration)
  - [Native SSA Code Generation](#native-ssa-code-generation)
    - [Type & Aggregate Lowering, SysV AMD64, Win64 & AAPCS64 ABI](#type--aggregate-lowering-sysv-amd64-win64--aapcs64-abi)
    - [SSA Lowering, Braun-Hack Register Allocation & Direct Object Emission](#ssa-lowering-braun-hack-register-allocation--direct-object-emission)
    - [Pure-Tess Native Runtime & Native Driver](#pure-tess-native-runtime--native-driver)
  - [Native C11 Code Generation](#native-c11-code-generation)
    - [Type Layout, `_Static_assert` & Disjoint-Region `restrict`](#type-layout-_static_assert--disjoint-region-restrict)
    - [Runtime Preamble, Exception Handling & One-Shot Fiber Runtime](#runtime-preamble-exception-handling--one-shot-fiber-runtime)
    - [Native C FFI (`external "c"`) & Native `tess_rt` Shims](#native-c-ffi-external-c--native-tess_rt-shims)
    - [C Compiler Driver & C-Header Bindgen](#c-compiler-driver--c-header-bindgen)
  - [Binaryen `wasm-opt` Post-Pass](#binaryen-wasm-opt-post-pass)
  - [SPIRV-Tools `spirv-opt` & `spirv-val` Post-Pass](#spirv-tools-spirv-opt--spirv-val-post-pass)
  - [Build Mode & Playground Matrix](#build-mode--playground-matrix)
  - [Verification & Differential Testing](#verification--differential-testing)
- [**Driver & Toolchain**](#driver--toolchain)
  - [Driver Overview & Design Philosophy](#driver-overview--design-philosophy)
  - [Configuration Precedence & Environment Variables](#configuration-precedence--environment-variables)
    - [Recognized Environment Variables](#recognized-environment-variables)
  - [Project Model & `package.tess` Manifest](#project-model--packagetess-manifest)
    - [Root Discovery](#root-discovery)
    - [Directory Layout](#directory-layout)
    - [Hybrid Evaluation Model](#hybrid-evaluation-model)
    - [Declarative `package.tess` Schema](#declarative-packagetess-schema)
    - [Local & Hash-Pinned Remote Dependency Resolution (`/<pkg>/...`)](#local--hash-pinned-remote-dependency-resolution-pkg)
  - [CLI Grammar, Build Modes & Flag Hygiene](#cli-grammar-build-modes--flag-hygiene)
    - [General Synopsis](#general-synopsis)
    - [Build Modes & Safety](#build-modes--safety)
    - [Strict Per-Command Flag Validation](#strict-per-command-flag-validation)
    - [Shared Compilation & Output Flags](#shared-compilation--output-flags)
  - [Subcommand Specifications](#subcommand-specifications)
    - [`tess build`](#tess-build)
    - [`tess run`](#tess-run)
    - [`tess check`](#tess-check)
    - [`tess test`](#tess-test)
    - [`tess dump`](#tess-dump)
    - [`tess fmt`](#tess-fmt)
    - [`tess lint`](#tess-lint)
    - [`tess pack`](#tess-pack)
    - [`tess pkg`](#tess-pkg)
    - [`tess debug`](#tess-debug)
    - [`tess doc`](#tess-doc)
    - [`tess search`](#tess-search)
    - [`tess repl`](#tess-repl)
    - [`tess watch`](#tess-watch)
    - [`tess init`](#tess-init)
    - [`tess clean`](#tess-clean)
    - [`tess bindgen`](#tess-bindgen)
    - [`tess lsp`](#tess-lsp)
    - [`tess version` & `tess help`](#tess-version--tess-help)
  - [Testing Model (`test` Visibility & `tess test`)](#testing-model-test-visibility--tess-test)
    - [`test` Visibility Marker](#test-visibility-marker)
    - [Test Discovery & Execution](#test-discovery--execution)
  - [Diagnostics, Multi-Error Recovery & Output Formats](#diagnostics-multi-error-recovery--output-formats)
    - [Driver Multi-Error Recovery](#driver-multi-error-recovery)
    - [Human Diagnostic Format (`--error-format=human`)](#human-diagnostic-format---error-formathuman)
    - [Short Format (`--error-format=short`)](#short-format---error-formatshort)
    - [JSON Format (`--error-format=json`)](#json-format---error-formatjson)
  - [Embedded Host Runtime (`tess_rt`) & Capability Model](#embedded-host-runtime-tess_rt--capability-model)
    - [Built-in `tess_rt` Host Imports](#built-in-tess_rt-host-imports)
    - [Direct `.wasm` Execution](#direct-wasm-execution)
    - [Capability Gating](#capability-gating)
  - [Interactive REPL (`tess repl`)](#interactive-repl-tess-repl)
    - [Line Editing & Terminal UI](#line-editing--terminal-ui)
    - [Session-Accumulation Execution Model](#session-accumulation-execution-model)
    - [Meta-Commands](#meta-commands)
  - [Formatter (`tess fmt`) & Watch Mode (`tess watch`)](#formatter-tess-fmt--watch-mode-tess-watch)
    - [Formatter (`tess fmt`)](#formatter-tess-fmt)
    - [Watch Mode (`tess watch` / `-w`)](#watch-mode-tess-watch---w)
  - [Caching, Artifacts & Cleanliness](#caching-artifacts--cleanliness)
    - [`.tess-cache/`](#tess-cache)
  - [Binary Packaging, Portability, Self-Hosting & LSP Integration](#binary-packaging-portability-self-hosting--lsp-integration)
    - [Single-Binary Release & `tessup` Toolchain Manager](#single-binary-release--tessup-toolchain-manager)
    - [Dev Builds (`min` vs `tess`) & `tess lsp`](#dev-builds-min-vs-tess--tess-lsp)
    - [Self-Hosting & Portable C11 Stage 0 Bootstrap](#self-hosting--portable-c11-stage-0-bootstrap)
    - [ABI & Artifact Versioning Matrix](#abi--artifact-versioning-matrix)
  - [Exit Codes](#exit-codes)
- [**Language Server Protocol (LSP)**](#language-server-protocol-lsp)
  - [LSP Overview & Packaging](#lsp-overview--packaging)
  - [LSP CLI Flags & Environment](#lsp-cli-flags--environment)
  - [Transport, Framing & Lifecycle](#transport-framing--lifecycle)
    - [JSON-RPC 2.0 Framing](#json-rpc-20-framing)
    - [Initialization & Position Encoding](#initialization--position-encoding)
    - [Shutdown & Exit Codes](#shutdown--exit-codes)
  - [Document Sync, Virtual Overlays & Project Discovery](#document-sync-virtual-overlays--project-discovery)
    - [Incremental Document Store & URIs](#incremental-document-store--uris)
    - [Project & Stdlib Resolution](#project--stdlib-resolution)
    - [Cross-File Virtual Overlays](#cross-file-virtual-overlays)
  - [Analysis Pipeline, Diagnostics & Snapshot Caching](#analysis-pipeline-diagnostics--snapshot-caching)
    - [Diagnostic Cadence: Frontend-Only vs MIR Lowering](#diagnostic-cadence-frontend-only-vs-mir-lowering)
  - [Supported LSP 3.17 Capabilities](#supported-lsp-317-capabilities)
    - [Live Diagnostics (`textDocument/publishDiagnostics`)](#live-diagnostics-textdocumentpublishdiagnostics)
    - [Navigation & Refactoring](#navigation--refactoring)
    - [Authoring Assistance](#authoring-assistance)
    - [Syntax & Structure](#syntax--structure)
  - [Editor Integration & Configuration](#editor-integration--configuration)

## Language Overview & Design Philosophy

**Tess** is a statically typed, low-level systems programming language combining
staged dependent types, polar algebraic subtyping, capability-based regions, and
algebraic effects with direct, zero-overhead compilation. It uses neither a
garbage collector nor a borrow checker. Metaprogramming, memory safety, control
flow, and polymorphism share a small set of compile-time abstractions that erase
and monomorphize completely before code generation.

### Phase-Directed Staged Dependent Evaluation

Types, memory regions, effect/constraint/attribute rows, tables, and interfaces
are first-class compile-time values evaluated via capture-avoiding
**Normalization by Evaluation (NbE)**
[§NbE](#compile-time-evaluation--normalization-nbe).
To keep runtime costs explicit, Tess enforces a strict **phase-directed staging
boundary** [§Staging](#phase-directed-staging-boundary): every binding and
parameter carries an orthogonal stage (`.compilation` vs. `.runtime`) and
implicity (`.explicit` vs. `.implicit`), and expressions in mandatory
compile-time positions (types, attribute rows, array lengths, `erase` bindings)
must be pure and free of runtime captures. Order-independent definitions and
mutual recursion across functions, patterns, newtypes, interfaces, and effects
resolve automatically via Tarjan Strongly Connected Components
[§SCC](#out-of-order-visibility--tarjan-scc-mutual-recursion). Before code
generation, all polymorphism, variadic packs, and compile-time values are
monomorphized and erased; any comptime-only type reaching a runtime position is
rejected statically
[§Monomorphization](#monomorphization--comptime-only-rejection).

### Bidirectional Typechecking & Polar Algebraic Subtyping

Tess pairs bidirectional `infer`/`check` typechecking
[§Typechecking](#bidirectional-typechecking-infer--check) with a
**`simple-sub`-style polar algebraic subtyping** engine
[§Subtyping](#polar-algebraic-subtyping-simple-sub--unification) supporting
bounded metavariables, polar extrusion, cyclic-safe instantiation, and
compile-time unions (`|`) and intersections (`&`). Numeric literals and
expressions are tracked over an interval lattice (`range_int` and `range_float`)
with compile-time interval propagation
[§Ranges](#compile-time-range-propagation), concretizing at runtime to
exact-width integers (`1..=256` bits) or IEEE-754 floats (`F16`–`F128`)
[§Concretization](#runtime-numeric-concretization). Lossless numeric widenings
(`U8 <: U16 <: U32 <: USize <: U64`, `F16 <: F32 <: F64 <: F128`, lossless
`enum <: bit_int`) coerce implicitly, while lossy or narrowing conversions
require `/refl/convert` or `/refl/convertChecked`
[§Coercions](#tier-1--implicit-lossless-coercions--type-prefixing-t-expr)
[§Conversions](#tier-2--fallible--lossy-value-conversions-reflconvert--reflconvertchecked).
Symmetric branches join via **peer type resolution**
[§Peer](#peer-type-resolution-peert-t).

### Capability-Based Regions & First-Class Places

Instead of borrow-checker aliasing exclusivity, Tess models memory safety with
**static region tags and capability effects**
[§Memory](#memory-model-regions-mutability-places--validity). Every pointer
`ptr R [attrs] P` is indexed by a compile-time `Region` (`'Constant`, `'Shared`,
named user regions, frame-local skolems, or lexically scoped `:'Foo` regions).
Multiple pointers into the same region may alias freely; read and write access
are checked statically against `/mem/Read R` and `/mem/Write R` in the enclosing
effect row (`'Constant` reads are pure and writes are forbidden). Mutable stack
(`local`) and static (`shared`) storage produce first-class compile-time
**`Place R T`** handles
[§Places](#first-class-comptime-places-place-r-t-auto-read-coercion--addressability).
Lifetime safety is enforced via **skolem non-escape** (`SkolemEscape`),
preventing pointers, places, and non-escaping stack-allocated closures
[§Closures](#non-escaping-stack-allocated-closures) from outliving their
defining region or stack frame.

### Row-Polymorphic Algebraic Effects with Cost-Stratified Lowering

Side effects are modeled as first-class `effect` interfaces tracked in
unordered, open **effect rows** (`with [...]`) and handled lexically via `where`
blocks, with `defer` unified as scope-exit handling
[§Effects](#algebraic-effects-handlers--unified-defer). Effects are stratified
into four runtime-cost tiers:
- **Phantom capability effects** (`/mem/Read`, `/mem/Write`, `/host/Interop`,
  `/unsafe/Transmute`): statically checked and erased at runtime.
- **Abort / exception effects** (`/ctrl/Unwind`, `-> Never`): lowered to native
  WebAssembly Exception Handling (`try_table` / `throw`) on `wasm32`,
  status-return unwinding with a cold TLS payload sideband on native targets
  (`native` and `c`), or `Private`-state caught unwinding on `spirv32`/`spirv64`,
  with no `setjmp` or continuation allocation.
- **Tail-resumptive effects**: lowered to direct evidence passing with no stack
  switching.
- **One-shot (affine) delimited continuations** (`/ctrl/Cont`): statically
  verified affine along every control-flow path and lowered to **WasmFX stack
  switching** (`cont` / `suspend` / `resume`) on disjoint shadow-stack slabs on
  `wasm32`, or an **x86_64/aarch64 fiber runtime** on native targets, running
  active `defer` cleanups in LIFO order on abandonment.

### First-Class, Orphan-Free Interfaces & Static Dispatch

Interfaces unify typeclass-style constraints and effects as generative,
first-class expressions (`interface`, `instance`)
[§Interfaces](#interfaces-instances--static-dispatch). To eliminate global
orphan conflicts, Tess forbids ambient module-exported unnamed instances and
resolves constraints in three tiers: (1) innermost lexical scope (`use`,
`where`, in-scope constraints, and superinterface entailment), (2) default
instances attached to the target `newtype`'s `with` scope, and (3) default
instances on the `interface` itself plus overridable built-in `/ops/*`
primitive instances. All interface and operator dispatch resolves statically in
Core IR and monomorphizes into direct calls with zero vtable overhead.

### Pointer-to-DST Composition & Uniform Attribute Rows

Low-level data representation uses a uniform collection and memory constructor
grammar parameterized by first-class, row-composable **attribute rows**
(`/attr/*`)
[§Attributes](#collection--memory-type-constructors-dsts--attribute-rows-attr).
Contiguous sequences form three tiers: statically sized `array N T`, fat-pointer
`ptr R slice T` (with `str R` shorthand for `ptr R slice U8`), and thin-pointer
`ptr R buffer T`, where `slice` and `buffer` are true unsized Dynamically Sized
Types (DSTs) valid only behind `ptr`. Alignment, pointer/length bit-widths,
sentinels, `bitpacked` structs (with `/attr/host` bit-offset pointers), enum
backings, and union tags are checked as closed attribute rows and queryable at
compile time via target-parameterized layout reflection
[§Reflection](#layout-reflection-intrinsics-refl).

### Syntax, Pattern Matching & Target Architecture

Tess uses a lossless, spacing- and indentation-sensitive Pratt grammar anchored
by dominator guards rather than synthetic indent/dedent tokens
[§Syntax](#lexical-layout--surface-syntax), paired with juxtaposition calls,
trailing-dot block calls, exhaustive Maranget-style pattern matching, and
first-class pattern extractors (`patt`)
[§Patterns](#pattern-matching-match-is-patt). Programs lower through a closed,
verified **Runtime MIR** [§MIR](#runtime-mir-representation)
[§Optimizer](#mir-optimizer) to three backend families:
- **Native machine code (`native` / `x86_64` / `aarch64`)** via the default
  self-hosted **Native SSA** backend (`granite` + `mica`)
  [§Native SSA](#native-ssa-code-generation) or the opt-in **C11** backend
  [§C11](#native-c11-code-generation).
- **WebAssembly (`wasm32`)** with multi-memory regions, Wasm EH, WasmFX, and
  SIMD128 [§Wasm32](#wasm32-code-generation).
- **SPIR-V 1.6 (`spirv32` / `spirv64`)** for standalone and inline Vulkan and
  WebGPU shaders [§SPIR-V](#spir-v-code-generation).

### Non-Goals: What Tess Is Not Trying to Do

Because Tess uses terminology from programming-language theory (staged dependent
types, Normalization by Evaluation, algebraic subtyping, capability regions, and
algebraic effects), readers occasionally assume goals the language deliberately
rejects. Tess is explicitly **not** trying to be:

- **A total theorem prover or proof assistant.** Tess is not Coq, Lean, or Agda.
  It intentionally uses `Type : Type` with fuel-bounded NbE rather than a
  stratified universe hierarchy, termination/totality checking, or Curry-Howard
  proof obligations. Dependent types in Tess exist to make systems
  metaprogramming (generic layouts, typed shader/asset reflection, comptime
  formatting, and type synthesis) regular and statically checked, not to
  mechanize mathematical proofs.
- **A borrow-checker / affine-ownership language.** Tess does not enforce
  aliasing XOR mutability (`&T` vs. `&mut T`). Pointers inside the same region
  may alias freely; memory safety is enforced through explicit `/mem/Read` and
  `/mem/Write` capabilities and skolem non-escape for scoped regions and stack
  closures.
- **A garbage-collected managed runtime or dynamic scripting language.** Memory
  allocation, layout, and cleanup (`defer` / `.deinit ()`) are always explicit.
  There is no background GC, no hidden RAII destructor insertion, and no
  dynamic runtime reflection outside opt-in compile-time `/refl/*` descriptors.
- **An arbitrary syntax-rewriting macro language.** Staged comptime evaluation,
  `/refl/make*` type synthesis, `effect`, `using`, `fun.`, and defaulted
  parameters cover declarative APIs and derives without token/AST macros, so
  parsing stays deterministic, `tess fmt` stays canonical, and `tess lsp` stays
  fast.

## Lexical, Layout & Surface Syntax

> **Scope:** Source encoding and line structure, lexical grammar and trivia
> attachment, spacing- and layout-sensitive Pratt parsing, CST-to-AST reduction,
> multi-error recovery, and canonical formatting (`tess fmt`).

### Frontend Pipeline Overview

```text
UTF-8 Source (.tess)
  │
  ▼  SourceFile.init
Validated UTF-8 buffer + LineInfo table (byte ranges & indentation)
  │
  ▼  Lexer
Lossless TokenDoc (semantic lexeme + leading/trailing trivia)
  │
  ▼  Pratt & Layout Parser
Concrete Syntax Tree (CstDoc: precedence, layout blocks, spacing)
  │
  ▼  Reducer
Normalized Abstract Syntax Tree (AstDoc)
```

- **Lossless CST:** Every `Token` retains its exact byte `Span` plus `leading`
  and `trailing` trivia slices (`space`, `linebreak`, `comment`, `shebang`), allowing
  `tess fmt` and `tess lsp` to operate directly on the token stream and CST
  without losing comments or layout.
- **No separate off-side lexer pass:** Tess does **not** synthesize
  `INDENT`/`DEDENT` tokens in the lexer. Instead, the Pratt parser queries each
  token's `(line, column, indent)` directly from `SourceFile.lines` (`LineInfo`)
  via the dominator guard ([Dominator Guard (`domGuard`)](#dominator-guard-domguard)).

### Source Encoding & Line Structure

Source-encoding and line-table rules:

- **UTF-8:** Source files must be valid UTF-8. Invalid byte sequences fail with
  `BadEncoding`.
- **Size limit:** Source byte offsets use `u24` (`Source.Index`), limiting a
  single source file to `16,777,216` bytes (`2^24`).
- **No hard tabs:** ASCII tab (`\t`, `U+0009`) is rejected anywhere in raw
  source text with `BadEncoding`. Only ASCII space (`' '`, `U+0020`) is valid
  indentation. (`tess fmt` pre-normalizes `\t` outside string/codepoint literals
  to 4 spaces before parsing.)
- **Line endings:** Lines are delimited by LF (`\n`, `U+000A`). (`tess fmt`
  pre-normalizes CRLF/CR to LF.)
- **Line indentation (`LineInfo.indent`):** For each line, `indent` is the count
  of leading `' '` bytes from the start of the line up to the first non-space
  codepoint. Every byte offset on a line shares that line's `indent` in
  `PositionInfo = { ed_pos: (line, column), indent }`.

### Lexical Grammar

Tokenization and trivia rules:

The lexer dispatches at each byte position in the following priority order:
1. Spaces (`' '+`) → `.space` trivia
2. Linebreaks (`'\n'+`) → `.linebreak` trivia
3. Line comments (`;;...`) → `.comment` trivia
4. File-initial shebang (`#!...` at byte offset `0` only) → `.shebang` trivia
5. Optional leading escape backslash (`\`) setting `Token.Style = .escaped`
6. Numeric literal (`bin_int`, `hex_int`, `dec_int`, `dec_float`, `sci_float`)
7. Identifier or reserved keyword (`name` / `Keyword`)
8. Codepoint literal (`codepoint`)
9. String literal (`string`)
10. Longest-match operator (`Operator`)

Any other character produces `BadLexis` (`unrecognized token in input`).

#### Trivia & Token Attachment

| Trivia Tag | Pattern | Notes |
|---|---|---|
| `space` | `' '+` | Contiguous run of ASCII space (`0x20`). |
| `linebreak` | `'\n'+` | Contiguous run of LF (`0x0A`). |
| `comment` | `';;' [^\n]*` | Runs to (but does not consume) `\n` or EOF. `;;;` is conventionally used for doc comments (surfaced by `tess lsp` hover/completion). |
| `shebang` | `'#!' [^\n]*` | Recognized **only** at byte offset `0` (line 1, column 1, with no leading whitespace). Runs to (but does not consume) `\n` or EOF, enabling executable scripts such as `#!/usr/bin/env -S tess run`. |

**Attachment rule:** Between two consecutive semantic tokens `T_prev` and
`T_next`, accumulated trivia is split immediately after the **first**
`linebreak` lexeme:
- Everything up to and including that first `linebreak` (e.g., same-line
  trailing spaces, inline `;;` comments, and the newline) attaches to
  `T_prev.trailing`.
- Everything after that first `linebreak` (e.g., blank lines, leading doc
  comments, and indentation spaces on `T_next`'s line) attaches to
  `T_next.leading`.
- If no `linebreak` occurs between `T_prev` and `T_next`, all intervening trivia
  attaches to `T_prev.trailing`.
- Trivia before the first semantic token attaches to `tokens[0].leading`; trivia
  after the final semantic token attaches to `tokens[last].trailing`. A file
  with only trivia produces a single `.sentinel` token holding that trivia in
  `leading`.

#### Escaped Tokens (`\...`)

Prefixing any non-trivia lexeme with `\` (e.g., `\fun`, `\if`, `\1`, `\+`) sets
`Token.Identity.style = .escaped` on that lexeme:
- In the parser, any `.escaped` token is unconditionally treated as an atomic
  prefix `.element` (`Nud.atom`) and never as an infix/postfix operator (`led`
  returns `null`).
- In the reducer, any `.escaped` `.element` reduces to `Tree.Tag.name`, allowing
  reserved keywords or numeric/operator tokens to be used as ordinary
  identifiers.

#### Identifiers & Reserved Keywords

- **Identifier (`name`):**
  ```text
  name ::= (Unicode XID_Start | '_') (Unicode XID_Continue)*
  ```
- **Reserved keywords (`Token.Keyword`, 67 keywords):** Matched via exact trie
  lookup (`Token.kw_trie`) over scanned names:

| Category | Keywords |
|---|---|
| **Literal / sentinel atoms** | `undefined`, `true`, `false`, `inf`, `nan`, `null`, `trap`, `unreachable` |
| **Visibility & headers** | `public`, `private`, `protected`, `test`, `use`, `using`, `infer`, `erase` |
| **Storage & patterns** | `local`, `shared`, `val` |
| **Type & value constructors** | `newtype`, `struct`, `union`, `enum`, `opt`, `ptr`, `vec`, `array`, `slice`, `buffer`, `select` |
| **Callables, modules & abstraction** | `fun`, `patt`, `interface`, `effect`, `instance`, `impl`, `external`, `shader` |
| **Control flow & effects** | `do`, `if`, `else`, `when`, `unless`, `match`, `while`, `loop`, `until`, `break`, `continue`, `return`, `unwind`, `defer`, `catch`, `orelse` |
| **Clauses, logical & bitwise ops** | `with`, `where`, `in`, `not`, `and`, `or`, `bnot`, `band`, `bor`, `bxor`, `bshl`, `bshr`, `is` |

> **Note:** Built-in constructor keywords (`struct`, `union`, `enum`, `opt`,
> `ptr`, `vec`, `array`, `slice`, `buffer`, `select`) carry
> `is_constructor = true` in the parser
> ([Prefix Keywords, Constructors & Header Modifiers](#prefix-keywords-constructors--header-modifiers))
> and are accepted as bare names in `isSimpleName` positions (such as `.struct`,
> `x.ptr`, or `opt = ...`).

#### Numeric Literals

Underscore `_` is allowed as a visual digit separator in continuation positions
(`bin_cont`, `dec_cont`, `hex_cont`).

| Token Tag | Grammar | Rules |
|---|---|---|
| `bin_int` | `'0b' [01_]+` | At least one `bin_cont` character after `0b`. |
| `hex_int` | `'0x' [0-9a-fA-F_]+` | At least one `hex_cont` character after `0x`. |
| `dec_int` | `'0' \| [1-9][0-9_]*` | Leading zeros (e.g. `00`, `01`, `0_1`) are rejected. |
| `dec_float` | `dec_int '.' [0-9_]+` | If `.` is not followed by `[0-9_]`, the lexer backtracks and emits `dec_int` (so `0..<10` and `1.foo` lex unambiguously). |
| `sci_float` | `dec_float [eE] [+-]? [0-9_]+` | Requires at least one exponent digit. |

Trailing `Unicode XID_Continue` characters immediately following any numeric
literal (e.g. `42u32` or `0x1g`) are rejected with `BadLexis`.

#### Codepoint & String Literals

- **Codepoint literal (`codepoint`):**
  ```text
  codepoint ::= '\'' ( <non-control, non-'\''> | '\' escape ) '\''
  ```
  If `'` does not form a complete single-codepoint literal (for example `'Foo`
  or `''`), the lexer backtracks so `'` is lexed as the symbol prefix operator
  instead.
- **String literal (`string`):**
  ```text
  string ::= '"' ( <non-control, non-'"'> | '\' escape )* '"'
  ```
  Raw Unicode control characters (including literal `\n` or `\r`) are forbidden
  inside string and codepoint literals.
- **Escape sequences (`completeEscape`):**

| Escape | Meaning |
|---|---|
| `\0`, `\\`, `\'`, `\"` | NUL, backslash, single quote, double quote |
| `\r`, `\n`, `\t`, `\v`, `\a` | CR, LF, HT, VT, BEL |
| `\xHH` | Exact 2 ASCII hex digits |
| `\u{H[H_]*}` | Unicode scalar value: 1+ ASCII hex digits (with optional `_` after the first hex digit); surrogate and `> U+10FFFF` validation occurs in elaboration |

#### Operators & Punctuation

Matched by longest-prefix lookup over all 41 operators:

```text
3-char:  ...   ../   ..<   ..=
2-char:  ~/    .*    .?    ++    --    **    ->    =>    <-    ==    !=    <=    >=
1-char:  .  '  :  =  ,  ;  [  ]  (  )  {  }  ^  +  -  *  /  %  <  >  |  &  $  @
```

- `&` is the comptime type-intersection operator (`A & B`, symmetric spacing enforced); `&&` is rejected as `BadLexis`.
- Escaped tokens (`\name`, `\keyword`, `\"str"`, `\123`) lex as ordinary `.name` identifiers.
- Integer symbol literals (`'0`, `'1`) reduce to `.symbol` nodes alongside identifier symbols (`'Foo`).

### Spacing & Layout Model

Spacing and indentation layout rules:

#### Token Adjacency (`Spacing`)

For any candidate token `tk`, the parser computes a 2-bit `Spacing` value from
byte adjacency (`Range.adjacent`, i.e., zero intervening bytes: no spaces,
newlines, or comments):

```text
touches_left  = (prev_range.b == tk.range.a)
touches_right = (tk.range.b   == next_range.a)
```

In `parsePrefix`, `prev_range` is the immediately preceding token in the
document (or `null` at BOF). In `parseExpr`'s infix loop, `prev_range` is
`lhs.bits.range`.

#### Dominator Guard (`domGuard`)

Every expression and block parses relative to a **dominator**
`dom: PositionInfo` (`line`, `indent`). A candidate token `tk` may belong to the
construct anchored at `dom` if and only if:

```text
domGuard(dom, tk)  ⟺  tk.indent > dom.indent  ∨  tk.line == dom.line  ∨  tk.line == lhs_end_line
```

- Tokens on the **same line** as `dom`, or on the **closing line** (`lhs_end_line`) of a multi-line `lhs` (enabling `Point{\n    .x = 1\n}.x`), always pass `domGuard`.
- Tokens on a **later line** pass `domGuard` only if their line's indentation is
  **strictly greater** than `dom.indent`.
- When an expression finishes an infix or prefix step, the next
  infix/juxtaposition candidate is checked against `nodeDom(&lhs)` (the position
  of `lhs`'s first byte).

#### Blocks & Indentation

Block bodies (`parseBlockBody`) take an anchor dominator `dom`, an intra-line
`separator` (`;` for statement blocks, `,` for delimited compounds and header
argument lists), and a binding power `bp`:

1. **Inline body (`next.line == dom.line`):**
   - Parses one or more expressions on `dom.line`, separated by `separator`.
   - Trailing `separator` before a newline or closing delimiter is allowed.
2. **Indented body (`next.line > dom.line`):**
   - Requires `next.indent > dom.indent`; otherwise the block is empty (or fails
     if a body is required).
   - `next`'s indentation becomes the block's `block_indent`.
   - `parseBlockItems` parses items as long as `tk.indent >= block_indent`:
     - Each line may contain one expression, or multiple expressions separated
       by same-line `separator` tokens.
     - A trailing `separator` at the end of a line is consumed and advances to
       the next line.
3. **Top-level document (`parseDocument`):**
   - Anchors at the first token's `indent` (`root_dom`) and parses top-level
     items with `;` as optional intra-line separator until EOF.

#### Juxtaposition Application

When `parseExpr` has an `lhs` and the next token `tk` passes
`domGuard(nodeDom(&lhs), tk)` and is **not** consumed as an infix operator:

1. **Tight collection juxtaposition (`bp < .member` (120)):** When `tk` is an
   unescaped `{` or `(` with `touches_left == true`, the parser parses the
   delimited compound via `parsePrefix` and wraps `[lhs, rhs]` in a
   non-flattening 2-child `.tight_juxt` CST node (left-associative alongside
   `.field`, `/path`, `xs[i]`, `p.*`, `x.?`, and `args...`). Both `.tight_juxt`
   and `.juxt` reduce identically to `.app(lhs, rhs)` in the AST, so
   `.ok Foo{}`, `Foo{ .x = 1 }.x`, `@Foo{}`, `.ok f()`, and `f(x)(y)` require no
   outer parentheses, while `Foo{} bar` and `f() a b` parse as `(Foo {}) bar`
   and `(f ()) a b` rather than flattening.
2. **Spaced juxtaposition (`bp < .juxtaposition` (100)):** When
   `syntax.validPrefix(spacing, tk.identity)` is true, the parser parses `rhs`
   and appends it to a flattened `.juxt` CST node:
   - **Same-line argument:** `rhs` is parsed with `bp = .juxtaposition` (so
     `f a b` parses as `juxt[f, a, b]`, while `f a + b` parses as `(f a) + b`).
   - **Indented next-line argument
     (`tk.line > lhs_end_line && tk.indent > lhs_dom.indent`):** `rhs` is parsed
     with `bp = .all` (allowing multi-line indented argument expressions
     containing lower-precedence operators such as `=`, `->`, or `with`).

### Precedence, Associativity & Spacing-Sensitive Operators

Operator precedence and adjacency rules:

#### Precedence Hierarchy

Higher numeric values bind tighter. Operators with associativity **`none`**
cannot be chained with any operator of the same precedence level (e.g.,
`a == b == c` and `a < b < c` are parse errors).

| Level | Name | Role / Operators | Associativity |
|---:|---|---|---|
| `0` | `all` | Root / statement / delimited item floor | — |
| `6` | `modifier` | Prefix modifiers: `public`, `private`, `protected`, `test`, `use`, `erase`, `infer` | prefix |
| `8` | `clause` | Clause floor (`where`, `with`, `until` contexts) | — |
| `9` | `arm` | `=>` | none |
| `10` | `assignment` | `=`, `<-` | none |
| `11` | `storage` | `local`, `shared` | prefix |
| `12` | `block_dot` | Trailing-dot block call `lhs. body` | custom (infix) |
| `13` | `header` | Keyword header expressions (`fun`/`if`/`while`/`match` headers) | — |
| `15` | `action` | `catch`, `orelse`, `in` | left |
| `20` | `logical` | `and`, `or` | left |
| `25` | `logical_not` | `not` | prefix |
| `30` | `equality` | `==`, `!=`, `is` | none |
| `35` | `pat_or` | `\|` (or-patterns in `match` / `is`, and comptime type union `A \| B`) | left |
| `37` | `type_inter` | `&` (comptime type intersection `A & B`) | left |
| `40` | `comparison` | `<`, `<=`, `>`, `>=` | none |
| `50` | `row_mut` | `++`, `--`, `**` | left |
| `60` | `range` | `..<`, `..=` | none |
| `62` | `bit_or` | `bor` | left |
| `64` | `bit_xor` | `bxor` | left |
| `66` | `bit_and` | `band` | left |
| `67` | `bit_not` | `bnot` | prefix |
| `68` | `bit_shift` | `bshl`, `bshr` | left |
| `70` | `addition` | `+`, `-` (infix, spaced) | left |
| `80` | `multiplication` | `*`, `%`, `/` (infix, spaced) | left |
| `90` | `exponentiation` | `^` | right |
| `93` | `arrow` | `->` (handled in `fun`/`patt` continuations) | — |
| `96` | `annotation` | `:` (infix, `!touches_right`; RHS binding floor `34` so `x: 0 ..< N` and `v: A \| B` parse without parens) | right |
| `98` | `prefix_keyword` | `impl`, `val` (patterns), and constructors (`struct`, `union`, `enum`, `opt`, `ptr`, `vec`, `array`, `slice`, `buffer`, `str`, `select`) | prefix |
| `100` | `juxtaposition` | Function / type application (`f a b`) | left (flat `juxt`) |
| `110` | `inline_prefix` | `+x`, `-x`, `...x`, `@x` (tight right) | prefix |
| `120` | `member` | `x.y`, `x/y`, `x[y]`, `x{...}`, `x(...)`, `x...`, `x.*`, `x.?`, `'Sym`, `.tag`, `$T`, `/p`, `~/p`, `../p` | left / prefix / postfix |
| `255` | `atom` | Literals, names, escaped tokens, `undefined`, `true`, `false`, `inf`, `nan`, `null`, `trap`, `unreachable` | atom |

#### Spacing-Sensitive Operator Matrix

Tess uses whitespace adjacency to disambiguate prefix, infix, postfix, and
path/member operators without ambiguity. In the table below, `L` =
`touches_left`, `R` = `touches_right`, `Err` = `InvalidSpacing` parse error, and
`none` = rejected in that role (allowing juxtaposition or expression termination).

| Operator | Prefix (`nud`) | Infix / Postfix (`led`) | Examples |
|---|---|---|---|
| `.` | `R` → enumerant (`.member`); `!R` → `Err` | `L && R` → member select (`.member`); `L && !R` → block-dot call (`.block_dot`); `!L && R` → `none` (juxtaposes `.foo`); `!L && !R` → `Err` | `.ok`, `p.x`, `f a. body`, `f .ok` |
| `/` | `R` → root scope (`.member`); `!R` → `Err` | `L && R` → path select (`.member`); `L && !R` → `Err`; `!L && R` → `none` (juxtaposes `/mod`); `!L && !R` → division (`.multiplication`) | `/ctrl/Unwind`, `a / b`, `f /math/pi` |
| `~/`, `../` | `R` → package / parent scope (`.member`); `!R` → `Err` | `none` | `~/util/foo`, `../../bar` |
| `'` | `R` → symbol (`.member`); `!R` → `Err` | `none` | `'Shared`, `'Foo` |
| `$` | `R` → implicit infer binder (`.member`); `!R` → `Err` | `none` | `ptr $R U8` |
| `@` | `R` → address-of place (`.inline_prefix`); `!R` → `Err` | `L` → `Err`; `!L` → `none` (juxtaposes `@x`) | `@x`, `f @x y`, `@a[i]` |
| `.*`, `.?` | `none` | `L` → postfix dereference / optional unwrap (`.member`); `!L` → `Err` | `p.*`, `p.* <- v`, `opt_x.?` |
| `+`, `-` | `R` → unary `abs`/`neg` (`.inline_prefix`); `!R` → `none` | `!L && !R` → add/sub (`.addition`); `!L && R` → `none` (juxtaposes `-x`); `L` → `Err` | `-1`, `(-1)`, `a - b`, `f -1` |
| `:` | `R` → labeled expr `:'L expr`; `!R` → `none` | `!R` → type annotation (`.annotation`, right); `L && R` → `Err`; `!L && R` → `none` (juxtaposes `:'L`) | `x: I32`, `:'Loop loop ...`, `(:'S do ...)` |
| `...` | `R` → prefix splat (`.inline_prefix`); `!R` → `none` | `L` → postfix splat (`.member`, postfix); otherwise `none` | `...Rest`, `args...`, `(f args...)` |
| `[` | any → list/row literal `[...]` | `L` → subscript `x[i]` (`.member`); `!L` → `none` (juxtaposes `[...]`) | `a[0]`, `f [1, 2]` |
| `{` | any → table/record literal `{...}` | `L` → tight juxtaposition `x{...}` (`.member`, `.tight_juxt`); `!L` → `none` (juxtaposes `{...}`) | `.ok Foo{}`, `Foo{ .x = 1 }.x`, `f { .a = 1 }` |
| `(` | any → unit `()` / group `(e)` / tuple `(a, b)` | `L` → tight juxtaposition `x(...)` (`.member`, `.tight_juxt`, passes single unit/value/tuple arg); `!L` → `none` (juxtaposes `(...)`) | `.ok f()`, `f(x)(y)`, `Pair(1, 2)`, `f (a + b)` |

#### Trailing-Dot Block Calls (`lhs. body`)

When `.` appears in infix position with `touches_left && !touches_right`, it has
low binding power (`.block_dot = 12`) and invokes `contBlockBody` (`;` separator,
`bp = .all`):

```tess
;; inline or indented block becomes the final argument to `lhs`:
each xs.
    fun x. println x
```

`Reducer.reduceDotCall` flattens `lhs` if it is already an `app`, and appends
the body (wrapped in `block` if multi-statement) as the final argument.

### Compound & Keyword Constructs

Every multi-part keyword construct is defined via `Syntax.Continuation`
combinators in the Pratt parser:

#### Delimited Compounds & Labels

- **Parentheses `( ... )`, Brackets `[ ... ]`, Braces `{ ... }`:** Parse via
  `contCompoundBlock(.op_comma, close_delim)`: items separated by `,` and/or
  newlines (indented below the opening delimiter) with optional trailing `,`,
  followed by the matching closing delimiter.
- **Subscript `lhs[idx]`:** Requires `touches_left` on
  `[`; parses a single expression at `.all` followed by `]`.
- **Labeled expression `:'Label expr`:** Requires
  `!touches_left && touches_right` on `:`; parses the label at `.inline_prefix`
  (typically `'Name`) followed by the labeled expression at `.all`.

#### Control Flow, Loops, Jumps & `defer`

Optional trailing clauses (`where`, `else`, `until`, `with`, `->`) only attach
on a subsequent line if `clause.indent >= head.indent` (same-line clauses always
attach).

| Construct | Grammar |
|---|---|
| `do` | `do <block-body(;)> [where <block-body(;)>]` |
| `defer` | `defer <block-body(;)>` |
| `using` | `using [<param-list(,)> =] <call-expr>` (statement-level CPS desugaring wrapping the remainder of the enclosing block into a trailing `fun`) |
| `if` | `if <header-args(,)> . <dot-body(;)> [where <arms>] else <dot-body(;)> [where <arms>]` |
| `when` / `unless` | `(when \| unless) <header-args(,)> . <dot-body(;)> [where <arms>]` |
| `match` | `match <header-args(,)> . <dot-body(;)> [where <arms>]` |
| `while` | `while <header-args(,)> . <dot-body(;)> [where <arms>] [else <dot-body(;)> [where <arms>]]` |
| `loop` | `loop <dot-body(;)> [where <arms>] [until <header-args(,)>] [else <dot-body(;)> [where <arms>]]` |
| `break` / `continue` | `(break \| continue) [:<label>] [<multi-block(,)>]` |
| `return` / `unwind` | `(return \| unwind) [<multi-block(,)>]` |

Notes:
- `<header-args(,)>` parses a comma/newline sequence at `bp = .header` (13).
- `<dot-body(;)>` parses a semicolon/newline sequence at `bp = .all` (0) plus an
  optional `where <block-body(;)>`.
- Filtered `defer` forms (`return defer body`, `unwind defer body`,
  `unwind ErrType defer body`) parse through `return` / `unwind` and are
  normalized by `Reducer`
  ([CST-to-AST Reduction (`Reducer`)](#cst-to-ast-reduction-reducer)).

#### Callables & Type/Interface Declarations

| Construct | Grammar |
|---|---|
| `fun` | `fun [<header-args(,)>] [-> <expr@header>] [with <expr@header>] [. <dot-body(;)> [where <arms>]]` (zero-arg forms may omit `()`, e.g. `fun. body`, `fun -> Ret`, `fun with [Effs]. body`) |
| `patt` | `patt <header-args(,)> [-> <expr@header>] [with <expr@header>] [. <dot-body(;)> [where <arms>]]` |
| `newtype` | `newtype <expr@all> [with <block-body(;)>]` |
| `interface` | `interface [<header-args(,)>] [with <expr@header>] . <dot-body(;)> [where <arms>] [with <block-body(;)>]` |
| `effect` | `effect [<header-args(,)>] [<attr-row>] . <dot-body(;)> [where <arms>] [with <block-body(;)>]` |
| `instance` | `instance [<header-args(,)>] [with <expr@header>] . <dot-body(;)> [where <arms>]` |
| `shader` | `shader [<attr-row>] . <dot-body(;)>` (inline SPIR-V compilation unit; `shader` degrades to a name after `.`, `'`, or `/`) |
| `external` | `external <expr@inline_prefix> <expr@all>` (imports: `external "env"/"console_log" fun ...`; exports: `external "c"/"sym" fun ... . body`, `external "sym" shared ...`) |

> **Note:** `<expr@header>` uses `prec_header = 13` (strictly above `prec_block_dot = 12`) so `->` and `with` clauses never swallow the trailing body dot `.`.

#### Prefix Keywords, Constructors & Header Modifiers

- **Header modifiers (`rbp = .modifier` = 6):** `public`, `private`, `protected`,
  `test`, `use`, `erase`, `infer` bind looser than `=`, `:`, and `->`, so
  `public x: I32 = 42` parses as `public (x: I32 = 42)`.
- **Storage allocators (`rbp = .storage` = 11):** `local`, `shared` bind just
  above `=`/`<-` (`10`) and looser than `.`/action/logical/arithmetic, so
  `x = local a + b` and `x = local opt_v orelse fallback` parse as
  `x = local (a + b)` and `x = local (opt_v orelse fallback)` while
  `x = local I32 0` continues to parse as `x = local (I32 0)`.
- **Prefix keywords (`rbp = .prefix_keyword` = 98):** `impl` and `val` bind
  tighter than `:` and `->`, looser than juxtaposition (so `x: impl Show -> ()`,
  `x is val .ok v`, and explicit optional wrapping `val expr` work naturally).
- **Tight prefix & postfix place/optional operators:** `@x` (`rbp = .inline_prefix`
  = 110, requires `touches_right`) takes the address of a place without swallowing
  following juxtaposed arguments (`f @x y` = `f (@x) y`, `@a[i]` = `@(a[i])`);
  `p.*` and `opt_x.?` (`lbp = .member` = 120, requires `touches_left`) postfix-dereference
  a pointer or unwrap an optional (`p.* <- v`, `p.* + 1`, `opt_x.?.field`).
- **Constructor keywords (`rbp = .prefix_keyword`, `is_constructor = true`):**
  `struct`, `union`, `enum`, `opt`, `ptr`, `vec`, `array`, `slice`, `buffer`,
  `str`, `select`.
  - Normally parse a following operand at `.prefix_keyword`.
  - Any keyword parsed at `bp == .member` (after `.`, `'`, or `/`) degrades
    into an atomic member/enumerant/symbol/path name (so `.continue`,
    `.null`, `.true`, `x.ptr`, `x.type`, `'if`, and `mod/bshl` require no `\`
    escape). Constructor keywords also degrade to first-class `.builtin_con`
    references when no operand follows.

### CST-to-AST Reduction (`Reducer`)

CST-to-AST normalization rules:

`Reducer` lowers the CST (`Syntax.Node`) into a uniform `Tree` AST before
elaboration:

| CST Form | Reduced `Tree.Tag` & Normalization |
|---|---|
| `()` | `.unit` |
| `(e)` (single operand, no comma) | Unwrapped directly to `reduce(e)` |
| `(e,)` / `(e1, e2, ...)` | `.het_list` (1-tuple or `n`-tuple type/value) |
| `[e1, ...]` | `.hom_list` (array, vec, slice, or effect/attribute `Row`) |
| `{ ... }` | `.table` (struct/enum/union body or compile-time table) |
| `juxt[f, a, b]` / `tight_juxt[f, a]` | `.app(f, a, b)` / `.app(f, a)` |
| `lhs. body` (block-dot) | `.app(lhs..., body)` (flattening if `lhs` is already `.app`) |
| `seq[...]` / `do ...` | `.block(...)` |
| `do body where arms...` / `<body_with_where>` | `.where(body, arms...)` |
| `fun` / `patt` with `. body` | `.function` / `.pattern` |
| `fun` / `patt` without `. body` | `.fun_type` / `.patt_type` |
| `return defer body` | `.defer((.symbol "return"), body)` |
| `unwind defer body` | `.defer((.symbol "unwind"), body)` |
| `unwind E defer body` | `.defer((.unwind E), body)` |
| `break :'L v` / `continue :'L` | `.break((.label 'L), v)` / `.continue((.label 'L))` |
| `../../foo` | Left-nested `.path_select(.path_select(.parent_scope, .parent_scope), .name "foo")` |
| `interface` / `effect` / `instance` | Canonical operands `[header_args_or_unit, header_with_or_unit, body, (optional trailing_with_block)]` |
| `+x` / `-x` (prefix) | `.abs(x)` / `.neg(x)` |
| `@x` (prefix, tight right) | `.addr_expr(x)` |
| `p.*` / `x.?` (postfix, tight left) | `.deref_expr(p)` / `.unwrap_expr(x)` |
| `x/y` (tight left) vs `x / y` (spaced) | `.path_select(x, y)` vs `.div(x, y)` |
| `x.y` (tight both) vs `.y` (prefix) | `.member_select(x, y)` vs `.enumerant(y)` |
| Escaped token `\tok` | `.name` |

**`isSimpleName` positions:** In `x = y`, `x : T`, `x.field`, `x/seg`, `'sym`,
`.tag`, and `$T`, bare constructor keywords (`struct`, `ptr`, etc.) and escaped
tokens are lowered as `.name` nodes rather than constructor applications.

### Error Recovery & Canonical Formatting

#### Frontend Multi-Error Recovery

Used by `tess check`, `tess build`, and `tess lsp`:
- **`Lexer.scanSourceRecovering`:** Records each `BadLexis` diagnostic into
  `diag_sink` and advances past the offending codepoint to continue scanning.
- **`Parser.parseTokenDocRecovering`:** On `BadSyntax` in a top-level item,
  records the diagnostic and calls `syncToNextTopLevel`, skipping tokens until a
  subsequent line with `indent <= root_indent`.
- **`Reducer.parseAndReduceSourceRecovering`:** Reduces each surviving top-level
  CST node independently, collecting all reduction errors before returning.

#### Canonical Formatting (`tess fmt`)

The canonical CST formatter operates in four passes:

1. **Pre-normalization:** Converts CRLF/CR to LF and expands `\t` outside
   string/codepoint literals to 4 spaces.
2. **CST validation:** Refuses to rewrite any file that fails
   `Parser.parseSource`.
3. **Token/trivia emission rules:**
   - Leading indentation is preserved as spaces; trailing whitespace on every
     line is stripped.
   - Runs of 2+ consecutive blank lines collapse to a single blank line; leading
     blank lines at BOF and trailing blank lines at EOF are stripped; non-empty
     files end with a single `\n`.
   - Empty braces stay tight (`{}`); non-empty braces receive single interior
     spaces (`{ .x = 1 }`).
   - No space immediately after `(` or `[`, nor immediately before `)`, `]`,
     `,`, or `;`.
   - Single space after `,` and `;` when followed by another token on the same
     line.
   - Canonical token-level rewrites preserve semantics while normalizing surface
     style: removing redundant outer parameter parentheses on `fun` headers and
     omitting empty `()` on zero-arg `fun` (`fun.`, `fun -> ...`, `fun with ...`),
     stripping redundant trailing `.` before `fun` literals (`lhs. fun ...` →
     `lhs fun ...`), stripping redundant grouping parentheses around
     self-delimiting subexpressions, dropping trailing single-line commas, and
     canonicalizing `Type { ... }` to tight `Type{ ... }`.
   - All other intra-line token pairs preserve presence/absence of whitespace
     (collapsing multi-spaces to 1 space) so spacing-sensitive operators
     ([Spacing-Sensitive Operator Matrix](#spacing-sensitive-operator-matrix))
     never change meaning.
   - All `;;` / `;;;` comments and a leading `#!` shebang line are preserved
     verbatim (with trailing spaces trimmed).
4. **Idempotence:** `format(format(src)) == format(src)` for all valid Tess
   sources.

## Language Semantics

> **Scope:** Static and dynamic semantics: lexical scoping, staging and
> compile-time evaluation (NbE), types and polar algebraic subtyping,
> collection/memory constructors and attribute rows (`/attr/*`), regions and
> memory safety, algebraic effects and `defer`, control flow and pattern
> matching, interfaces and instances, arithmetic/bitwise/floating-point rules,
> monomorphization and closure lowering, data layout and target ABI, and
> modules/FFI.

### Overview, Compilation Model & Notation

#### Semantic Pillars

As introduced in
[Language Overview & Design Philosophy](#language-overview--design-philosophy),
the static and dynamic semantics of Tess rest on six core pillars:
- **Staged NbE:** Phase-directed compile-time evaluation over first-class types,
  regions, rows, tables, and interfaces, with full erasure and monomorphization.
- **Polar Subtyping:** `simple-sub`-style bounded metavariables, numeric
  interval lattices, peer resolution, and explicit lossless conversions.
- **Region Capabilities:** Static region tags (`'Constant`, `'Shared`, named,
  frame, and scoped `:'Foo`), `/mem/Read`/`/mem/Write` capabilities, first-class
  `Place R T` handles, and skolem non-escape safety.
- **Cost-Stratified Effects:** Row-polymorphic algebraic effects lowering across
  erased capabilities, Wasm EH aborts, evidence-passed tail-resumptive ops, and
  affine WasmFX continuations.
- **Orphan-Free Interfaces:** First-class generative interfaces/instances with
  three-tier lexical/scope resolution and static dispatch.
- **Explicit Memory Layout:** Pointer-to-DST composition (`ptr` +
  `slice`/`buffer`) and uniform `/attr/*` rows lowering to closed Runtime MIR
  and `wasm32`.

#### Semantic Phases

A Tess program passes through three semantic strata:

| Phase | Domain | Key Responsibilities |
|---|---|---|
| **1. Elaboration & Typechecking** | Surface `Tree` → Hash-consed Core IR (`Value`) | Name resolution, Tarjan SCC mutual recursion, bidirectional `infer`/`check`, polar subtyping, effect/capability tracking, interface/instance conformance & dispatch recording, NbE reduction. |
| **2. Staging & MIR Lowering** | Core IR → Closed Runtime MIR (`mir.Module`) | Monomorphization of polymorphic, variadic, and `erase`/comptime parameters; erasure of comptime-only values and capability effects; rejection of comptime-only types at runtime; `range_int`/`range_float` concretization; non-escaping closure capture analysis & lambda lifting; structured CFG, Wasm EH, and WasmFX continuation lowering. |
| **3. Target Codegen** | Runtime MIR → Target Binary (`.wasm`) | Target-parameterized layout materialization, multi-memory region assignment, shadow-stack allocation, multi-value flattening / `sret` / EH tag / WasmFX continuation ABI, arithmetic/bitwise/float instruction emission. |

#### Notation & Metavariables

Throughout this specification:
- `Γ ⊢ e ⇒ T ! ε`: In context `Γ`, expression `e` **infers** type `T` with
  effect/constraint row `ε`.
- `Γ ⊢ e ⇐ T ! ε`: In context `Γ`, expression `e` **checks** against expected
  type `T` with effect/constraint row `ε`.
- `Γ ⊢ T₁ <: T₂`: Directional polar subtyping (`T₁` is a subtype of `T₂`).
- `Γ ⊢ T₁ ≡ T₂`: Definitional / structural equality (invariant unification
  modulo NbE normalization).
- `peer(T₁, T₂) = T`: Symmetric peer type resolution joining two branch/operand
  types.
- `canConvert(T₁, T₂)`: Explicit lossless structural convertibility predicate
  (`T₂ expr` / `/refl/convert`).
- `layout_D(T) = (size_bits, align_bytes)`: Target layout of `T` under
  `DataLayout` `D`.
- Placeholder expressions are written `e`, `expr`, `x`, `v`, `rhs` (never
  reserved keywords such as `val`, `in`, or `is`).

### Bindings, Scope, Staging, Evaluation Order & Mutual Recursion

#### Variable Stages & Implicity (`BoundConfig`)

Every function or type parameter carries an orthogonal
`BoundConfig = (stage, implicity)`:

| Surface Parameter Syntax | `stage` | `implicity` | Semantics |
|---|---|---|---|
| `x: T` (runtime-representable `T`) | `.runtime` | `.explicit` | Explicit runtime argument; preserved in Runtime MIR. |
| `x: K` (comptime-only `K`, e.g. `Type`, `Region`, `Row`, `Attr`) | `.compilation` | `.explicit` | Implicitly `erase`; explicit at call site, specialized and erased before runtime. |
| `erase x: T` | `.compilation` | `.explicit` | Explicitly compile-time-only even when `T` is runtime-representable (e.g. `erase N: U32`); specialized and erased before runtime. |
| `$x` (inline) / `$x: T` / `infer x: T` | `.compilation` | `.implicit` | Implicit compile-time parameter; filled automatically at call sites via fresh metavariables. `$` binds tightly (`.member`, e.g. `ptr $R slice $T`) and infers its kind from position at its first occurrence, while `infer` / `erase` bind at `.header` and also support grouped headers (`infer (A: Type, B: Type)`, `erase (N: U32, M: U32)`). |

Inside Core IR, variables belong to three disjoint namespaces:
1. **De Bruijn indices (`.index`):** Bound variables inside closed Core IR
   binders (`Pi`, `Function`, `Sequence`, `RecGroup`, `Interface`, `Instance`),
   counting outward from the innermost binder.
2. **De Bruijn levels (`.level`):** Open, in-scope variables counting inward
   from the outermost scope, used when entering binders during elaboration,
   unification, and NbE (including acting as rigid skolems for polymorphic
   parameters and escape checks).
3. **Metavariables (`.meta`):** Unification and subtyping variables created at a
   lexical scope depth `lvl`, preventing capture of inner `.level` variables.

#### Phase-Directed Staging Boundary

Tess enforces **phase-directed staging**:
1. **Mandatory compile-time positions:** Every expression appearing in a type
   expression, `erase`/`infer` argument, `with` effect/constraint row,
   constructor attribute row `[...]`, array/vec length, `**` repetition count,
   `shared` static initializer, non-`shared` top-level definition, or bare
   top-level expression statement **must** be pure (no runtime effects) and must
   not reference runtime variables or runtime storage. Runtime-only control flow
   (`trap`, `unreachable`, `return`, `while`, `loop`, `defer`) is rejected in
   `in_comptime` contexts.
   - **Capture-based function staging:** A closed `fun` literal (capturing no
     outer runtime variables) is a valid compile-time value even when its own
     body uses runtime parameters, `local` slots, loops, or runtime effects when
     invoked at runtime; capturing an outer runtime variable in a compile-time
     position is rejected.
   - **Comptime-returning functions:** Any function whose explicit or inferred
     return type is comptime-only (e.g. `fun n: U32. array n U8`) automatically
     promotes its parameters to `.compilation` and requires a pure compile-time
     body.
2. **Explicit block-level comptime bindings (`erase x = expr`):** Forces `expr`
   to evaluate at compile time inside a lexical block (or
   `newtype`/`interface`/`effect` `with` scope), finalizes/generalizes its type,
   and erases `x` before runtime lowering, making `x` available in subsequent
   types, attribute rows, and `erase` arguments within that scope.
3. **Runtime optimization:** Pure runtime expressions whose operands happen to
   be statically known may be partially evaluated / constant-folded as an
   optimization, provided observable side effects and trapping behavior are
   strictly preserved.

#### Evaluation Order & Sequencing

- **Call-by-value, left-to-right:** Statements in a lexical `do` / indented
  block (`Sequence`), function arguments, binary operands, `select` operands,
  and constructor fields evaluate strictly left-to-right.
- **Short-circuiting forms:** `and`, `or`, `if`/`else`, `when`, `unless`, and
  `match` arms evaluate lazily; untaken branches are never evaluated.
- **Block value:** A block evaluates to the value of its final expression. If a
  block is empty or ends in a definition (`=`), `erase` binding, or `use`, its
  value is `()` (`unit`).
- **Lexical shadowing:** Inner bindings shadow outer bindings of the same name
  within their lexical scope.

#### Binding Mutability Classes

| Form | Storage Class | Binding Type | Region | Addressable (`@`) | Assignable (`<-`) | Effects on Read / Write |
|---|---|---|---|---|---|---|
| `x = expr` (non-`Place`) | Immutable binding | `T` | None | No | No | Pure (`[]`) |
| `erase x = expr` | Compile-time immutable binding | `T` | None | No | No | Pure (`[]`); erased at runtime |
| `x = local expr` / `x: T = local expr` | Mutable frame stack slot | `Place Frame#N T` | Current frame skolem (`Frame#N` or `'Foo`) | Yes | Yes | `/mem/Read Frame#N` / `/mem/Write Frame#N` (discharged on frame exit) |
| `x = shared expr` / `x: T = shared expr` / `x: Place 'Shared T = shared expr` | Mutable static global (comptime-staged handle) | `Place 'Shared T` | `'Shared` | Yes | Yes | `/mem/Read 'Shared` / `/mem/Write 'Shared` |

Because `local` and `shared` bindings have type `Place R T`, an unannotated
`y = x` aliases the same place purely (no read effect), whereas an annotated
`y: T = x` triggers auto-read coercion
([First-Class Comptime Places (`Place R T`), Auto-Read Coercion & Addressability](#first-class-comptime-places-place-r-t-auto-read-coercion--addressability))
to take an immutable value snapshot.

#### Out-of-Order Visibility & Tarjan SCC Mutual Recursion

Order-independent declarations and mutual recursion apply in three scopes:
1. Top-level module documents,
2. `newtype ... with`, `interface ... with`, and `effect ... with` associated
   scopes,
3. Maximal contiguous runs of distinct-name `fun` / `patt` / `newtype`
   definitions inside a lexical block.

Rules:
1. **Dependency extraction:** Free-reference edges are collected from each
   definition's optional type annotation (`ty_edges`) and right-hand side
   (`rhs_edges`), tracking all local binders (juxtaposed and grouped parameter
   lists, inline `$T` / `(T: Type)` / `(S: impl Iface)` binders, pattern
   bindings, `while x in xs`, and `where` handler bindings). Because UFCS
   (`x.m`) resolves `m` in the receiver type's `newtype ... with` scope rather
   than the enclosing lexical scope, `.member_select` adds a dependency edge
   only inside a `newtype ... with` group (excluding the `newtype`'s underlying
   struct fields). Duplicate names in the same group are a compile error.
2. **Topological SCC decomposition:** Tarjan's algorithm orders Strongly
   Connected Components in reverse topological order (dependencies first).
3. **Non-recursive singletons:** Elaborated sequentially. Generalizable
   metavariables created at `depth + 1` record a polymorphic generalization
   level (`poly_lvl`), so each use site instantiates fresh copies via
   `instantiateType`.
4. **Recursive SCCs (`RecGroup` + `Fix`):**
   - Supports self-recursive functions/patterns, mutually recursive
     functions/patterns, recursive `newtype`s, and mixed `fun` + `patt` +
     `newtype` + `interface` + `effect` mutual recursion (including unannotated
     recursive type inference). Unguarded superinterface header cycles among
     `interface` declarations are rejected.
   - Type-level dependency cycles that require infinite by-value size (e.g. a
     `newtype` containing itself directly rather than behind `ptr`) are rejected
     during elaboration.
   - Closed mutual groups are represented canonically by `RecGroup` and
     `Fix(group, member_index)`.

### Compile-Time Evaluation & Normalization (NbE)

Tess uses capture-avoiding **Normalization by Evaluation (NbE)** to evaluate
compile-time expressions, dependent types, type-level functions, attribute rows,
and reflection queries.

#### Semantic Domain & Reduction Rules

- **Values & Closures:** `Function`, `Pi`, `Fix`, `Newtype`, `Interface`, and
  `Instance` capture their lexical semantic environment (`Sem.Env`) when
  containing open `.index` variables, and remain closed ground values otherwise.
- **Weak Head Normal Form (`whnf`) & Full Normalization (`norm`):**
  - **β-reduction:** Applying a `Function` closure to arguments pushes an
    evaluation frame and evaluates the body.
  - **`Sequence` staging preservation:** Pure compile-time bindings (scalars,
    types, tables, rows, functions, builtins, closures, and pure
    `Op.construct`/`Op.variant`/`Op.convert` composites) substitute directly
    into `Sem.Env`. If *any* statement reduces to a runtime/effectful/neutral
    term (e.g. `alloc_local`, `Branch`, `Block`, neutral call), the `Sequence`
    is preserved with CBV rigid bindings so side effects and evaluation order
    are never reordered or dropped.
  - **`Branch` reduction:** Evaluates its condition first; if `true` or `false`,
    evaluates only the selected branch. If the condition is neutral, returns a
    suspended `.branch`.
  - **`Block` (`where` / `defer`) reduction:** A non-`DeferAll` block whose body
    reduces to a pure compile-time value (which cannot invoke an effect) applies
    its `/ctrl/Return` handler at compile time if one is present (e.g.
    `42 where /ctrl/Return x => .okay x` reduces to `.okay 42`, preserving the
    `Block` if the resulting handler application is not a pure comptime value),
    or reduces directly to the pure body value when no `/ctrl/Return` handler is
    present. A `DeferAll` block is **never** erased even when its body reduces
    to a ground value, because its cleanup thunk must execute on normal exit.
  - **`Op.with_instances`:** Pushes explicitly resolved `Instance` values onto
    `Sem.Env.active_instances` while evaluating the wrapped call expression.
  - **`Op.match_is`:** Evaluates the scrutinee while preserving pattern IR
    verbatim.

#### Built-In Compile-Time Reductions

NbE folds the following operations whenever their operands reduce to concrete
values:
- Scalar arithmetic, bitwise, shift, comparison, and boolean `not` ops (plus
  Unicode codepoint literals `'a'`, `'\xHH'`, `'\u{...}'`, typed as untyped
  integer singletons `range_int(cp, cp)` with surrogate / `> U+10FFFF`
  validation),
- Container/row/table/string concatenation (`++`), element/key removal (`--`),
  and repetition (`**`, with compile-time non-negative integer count for
  strings, arrays, vectors, and comptime lists; also lowers runtime array/vec
  splats `[x] ** N`), rejecting duplicate keys in tables and conflicting
  attribute keys in attribute rows,
- Layout reflection ops (`/refl/sizeOf`, `/refl/bitSizeOf`, `/refl/alignOf`,
  `/refl/offsetOf`, `/refl/bitOffsetOf`),
- Member projection (`select_member`) on tables, structs, newtype scopes, and
  resolved instances,
- Subscript projection (`select_expr`) on concrete arrays, tables, and strings,
- Interface operator dispatch when a concrete instance resolves.

#### Termination & Divergence Guards

- **Recursion unfolding cap:** `max_rec_depth = 1024` bounds `Fix` unfolding
  during NbE.
- **Reduction step fuel:** `max_nbe_steps = 500_000` bounds total NbE evaluation
  steps per module (e.g. guarding against non-terminating `Type : Type`
  self-application such as Girard's paradox). When fuel is exhausted, NbE
  halts and emits an explicit `nbe_fuel_exhausted` compile error rather
  than hanging or overflowing the stack.
- **Stuck-branch depth guard:** Prevents exponential or unbounded unfolding
  inside suspended branches on neutral conditions.

### Type System, Polar Subtyping & Peer Resolution

#### Type Universe & Staging Classification

Types are first-class compile-time values inhabiting `Type`, partitioned into
**comptime-only** types (which must be specialized or erased before MIR
lowering) and **runtime-representable** types (which have a target `Layout` and
may appear in MIR).

##### Comptime-Only Types & Kinds

| Type / Builtin | Meaning |
|---|---|
| `Type` | Universe of types (`Type : Type`; compile-time Normalization by Evaluation uses bounded reduction fuel to guarantee termination) |
| `Region` | Static memory region tag kind |
| `Effect` | Effect tag kind |
| `Constraint` | Interface constraint kind |
| `Attr` | First-class type attribute kind (elements of attribute `Row`s) |
| `Interface`, `Instance`, `Handler` | First-class interface/instance/handler kinds |
| `Row` | Unordered set of elements (effects, constraints, or attributes) with optional open `...Rest` tails |
| `Table` | Order-preserving compile-time key/value map with `...` splice support |
| `Pack` | Order-preserving compile-time positional sequence (`[...]`) allowing duplicates and `...` splices |
| `Module` | First-class module/namespace handle |
| `Place R T` (`place`) | First-class compile-time handle to a mutable runtime storage place in region `R` holding type `T` (erased/monomorphized before MIR; invariant in `R` and `T`) |
| `Alignment`, `Layout` | Target alignment and layout metadata values |
| `Source`, `Diagnostic` | Compiler source/diagnostic metadata types |
| `Symbol` (`'Foo`) | Compile-time symbolic tag kind (`Symbol <: Region`; used for regions, error tags, loop labels, and comptime pattern matching) |
| `Pattern` (`patt A -> B [with [Eff]]`) | Pattern extractor type `Pattern(In, Out, Effects)` tracking non-`Reject` effects |
| `Variadic` (`...T`) | Variadic parameter pack (homogeneous `...T` when `T : Type`, or heterogeneous positional pack when `T : Pack`) |
| `Any` | Top type (`T <: Any` for all `T`) |
| `A \| B` (`type_union`), `A & B` (`type_inter`) | Comptime algebraic union and intersection types |

##### Runtime-Representable Types

| Type / Builtin | Surface Forms / Prelude Aliases | Notes |
|---|---|---|
| `()` (`unit`) | `()` | Zero-sized unit type (`0` bits, align `1`). |
| `Never` (`never`) | `Never` | Uninhabited bottom type (`Never <: T` for all `T`; `0` bits). |
| `undefined` | `undefined` | Uninitialized poison/placeholder value (`0` bits). |
| `Bool` (`bool`) | `Bool` (`true`, `false`) | `1` bit, align `1`. |
| `bit_int(signed, bits)` | `U8`..`U256`, `I8`..`I256`, `USize`, `ISize`, `/comptime/bitInt signed bits` | Exact width `1 <= bits <= 256`; `USize`/`ISize` use `DataLayout.ptr_bits`. |
| `range_int(lo, hi)` | Integer literals (`42 : 42 ..= 42`), bounded range types `lo ..= hi` / `lo ..< hi`, `/comptime/rangeInt lo hi`, `Nat`, `Int` | Closed `i256` interval `[lo, hi]` (empty/inverted ranges normalize to `Never`); shrinks to `bit_int` at runtime ([Runtime Numeric Concretization](#runtime-numeric-concretization)). |
| `bit_float(bits)` | `F16`, `F32`, `F64`, `F128`, `/comptime/bitFloat bits` | IEEE-754 binary floating-point types (`bits ∈ {16, 32, 64, 128}`). |
| `range_float(lo, hi)` | Float literals, `inf`, `nan`, bounded range types `lo ..= hi`, `/comptime/rangeFloat lo hi`, `Float` | `f128` interval (empty/inverted normalizes to `Never`; float `..<` and `NaN` bounds are rejected); defaults to `F32` at runtime ([Runtime Numeric Concretization](#runtime-numeric-concretization)). |
| `Enumerant` | `Enumerant` supertype; singleton `.foo` in type position; `null` | Singleton tag type `.foo <: Enumerant`; subtype of matching `enum` (or `opt T` for `null`). |
| `Range(T)` | `Range T` (Prelude); value expressions `lo ..< hi`, `lo ..= hi` | Exclusive / inclusive iterable range over element type `T` (covariant: `Range A <: Range B` iff `A <: B`). |
| `ptr R [attrs] P` | `ptr R T`, `ptr R slice T`, `ptr R buffer T`, `ptr R Opaque` | Sole address/region-bearing type (string literals coerce to `str 'Constant` ≡ `ptr 'Constant slice U8`). |
| `str R` | `str 'Constant`, `str $R` | Transparent prefix shorthand definitionally equal to `ptr R slice U8` (first-class constructor `str : fun Region -> Type`). |
| `slice [attrs] T` | Valid only behind `ptr` | Unsized DST fat-pointer pointee `{ ptr, len }`. |
| `buffer [attrs] T` | Valid only behind `ptr` | Unsized DST thin-pointer pointee (unknown length). |
| `Opaque` (`opaque`) | Valid only behind `ptr` | Unsized opaque thin-pointer pointee (unknown size/representation, natural alignment `1`; `ptr R Opaque` models C `void*`, and `newtype Opaque` creates distinct nominal opaque types). |
| `array N [attrs] T` | `array 4 U8`, `array 4 [/attr/sentinel 0] U8` | Statically sized contiguous sequence. |
| `vec N [attrs] T` | `vec 4 F32` | Statically sized SIMD vector. |
| `opt T` (`optional`) | `opt T` | Null-pointer niche for thin `ptr`/`buffer`; tagged byte otherwise ([Type Layout Formulas](#type-layout-formulas)). |
| `struct [attrs] { ... }` | Named structs, tuples `(A,)`, `(A, B)` | Tuples are structs with integer keys `0, 1, ...` (`()` is the 0-tuple unit; `(A,)` is a 1-tuple). |
| `enum [attrs] { ... }` | `enum { .a, .b }`, `enum [/attr/backing U16] { ... }` | Discriminated tag enumeration. |
| `union [attrs] { ... }` | Untagged `union { ... }`, `union [/attr/tagged] { ... }`, `union [/attr/tag E] { ... }` | Sum / untagged union type. |
| `newtype T [with ...]` | Nominal wrapper around `T` with `Self` and associated scope | Distinct nominal identity in subtyping/unification; unwraps for layout and explicit conversion. |
| `fun (...) -> R [with ε]` (`Pi`) | Dependent function types & closures | Runtime closures are non-escaping stack-allocated pairs `{ fn_idx, env_ptr }` ([Non-Escaping Stack-Allocated Closures](#non-escaping-stack-allocated-closures)). |

> Attribute rules, DST placement, and positional grammar for `ptr`, `slice`, `buffer`, `array`, `vec`, `struct`, `enum`, and `union` are specified in [Collection & Memory Type Constructors, DSTs & Attribute Rows (`/attr/*`)](#collection--memory-type-constructors-dsts--attribute-rows-attr).

#### Bidirectional Typechecking (`infer` / `check`)

- **Checking mode (`⇐`)** propagates expected types into:
  - Lambdas (`fun a, b. ...`): inferring unannotated parameter types, return
    types, and effect rows from the expected `Pi` type.
  - Braced blocks `{ ... }`: disambiguating struct/union value construction vs.
    type tables.
  - Bracketed lists `[...]`: disambiguating `Row` (effect/constraint/attribute),
    `Pack` (ordered positional comptime sequence), and `array` / `vec` / `ptr R slice` / `variadic` literals.
  - Parenthesized tuples `(a,)` / `(a, b)`: disambiguating tuple types vs. tuple values.
  - Function types (`fun (A, B) -> C`, `fun (A,) -> C`): parenthesized unnamed tuples denote a single tuple parameter; multi-parameter function types omit outer parens (`fun A, B -> C`) or use parameter declarations (`fun (a: A, b: B) -> C`).
  - **Inference holes (`_`):** In type and compile-time term positions (e.g. `array _ str 'Constant`, `vec _ F32`, `opt _`, `str _`, explicit compile-time call arguments), `_` elaborates to a fresh unification metavariable solved from surrounding context (such as an initializer literal or expected type). Any `_` hole that remains unsolved at its enclosing binding, signature, or type definition boundary is a compile-time error (implicit polymorphism uses `$Name`, never `_`). Attribute-drop wildcards (`Base -- [/attr/k _]`) retain their key-drop semantics.
  - Union variant shorthand `.tag payload` (and bare `.tag` for unit variants) when checked against a `union` type (or single-level `opt`).
  - `newtype` decl literals: bare `.member` and constructor calls `.ctor args...` checked against a concrete `newtype` (or single-level `opt`), resolving static members in the `newtype`'s `with` scope with full `private`/`protected` visibility enforcement and nominal type checking (accessible underlying `enum`/`union` variants take precedence on `newtype (enum ...)` / `newtype (union ...)`).
  - Numeric literals, `null`, and enumerants `.foo`.
  - Symmetric peer checking across binary `/ops/*` operators (`==`, `!=`, `<`, `+`, `and`, `or`, etc.), `orelse`/`catch` fallbacks, and unannotated `if`/`else` branches: when one side is a check-sensitive form (`.member`, `.ctor args...`, `.tag payload`, `{ ... }`, `[...]`, `val x`, `/refl/convert` / `bitCast`) and the other resolves to a concrete peer type, that type is propagated into the check-sensitive side.
- **Subsumption:** Falling back from `check(e, expected)` to `infer(e) ⇒ actual`
  asserts `Γ ⊢ actual <: expected`.
- **Infer-mode defaults:**
  - Empty `[]` infers as the empty `Row`.
  - Non-empty `[e₀, ...]` inspects `e₀` (or leading `...` splice): if `e₀` is an
    `Effect`, `Row`, `Constraint`, `Attr`, or `Interface` application, it
    elaborates as a `Row`; otherwise it infers a homogeneous `array N T` using
    `peer` across elements.
  - `(e₀, e₁, ...)` infers a tuple type if all operands have type `Type`, and a
    tuple value otherwise.

#### Dependent Application, Implicit Arguments, Inline Binders & Variadics

When applying a `Pi` function `f` to explicit arguments:
1. **Implicit parameters (`$T`, `infer T`, hoisted inline binders):** For each
   `.implicit` parameter in the `Pi` telescope, a fresh metavariable `?m` of the
   parameter's substituted type is inserted before checking subsequent
   arguments.
2. **Inline binder hoisting:** Parameter types, return types, `with` rows, and
   `instance` headers may declare inline binders hoisted into the enclosing `Pi`
   (or `instance`) telescope as implicit `.compilation` parameters:
   - **Idiomatic bare `$Name` binders:** Prefixing a name with `$` at its **first**
     occurrence introduces a fresh implicit compile-time parameter whose kind is
     inferred directly from syntactic position (`ptr $R Self` -> `Region`,
     `ptr $R slice $T` -> `Region` & `Type`, `array $N $T` -> `Nat` & `Type`,
     `ptr $Rx (Ctx $Rd $Re Rx)` -> `Rx, Rd, Re : Region`, `with [/fs/FsRead $R]`
     -> `Region`, `with [...$Rest]` / `with $E` -> `Row`, `-> $O` -> `Type`).
     All subsequent references in remaining parameters, return types, `with`
     clauses, and the body use bare `Name` (writing `$Name` twice binds two
     distinct implicit parameters).
   - **Explicitly annotated inline kind binders:** `ptr (R: Region) Self`,
     `/ctrl/Unwind (U: Type)`, and `...Rest: Row` remain accepted equivalents
     when annotating the kind inline.
   - **Inline constraints (`impl`):** supports both named `(S: impl ...)` and
     anonymous `impl ...` forms, unified across nominal interfaces
     (`impl /ops/Add`, `impl Selection R T`), structural `with`-scope
     requirements (`impl { foo: fun Self -> I32 with E }`), and `newtype`
     structural constraints (`impl newtype U`,
     `impl newtype _ with { foo: ... }`, `impl newtype U with { foo: ... }`).
     Structural constraints synthesize instances on demand from concrete
     `newtype` scopes (including underlying-type conversion and struct-field
     projection when `U` is given) and delegate across subsuming abstract
     witnesses.
   - **Nested `fun_type` hoisting:** Inside a parameter's `fun` type, variadic
     packs (`...I: Pack`), return binders (`-> $O` / `-> (O: Type)`), and effect
     binders (`with [/ctrl/Unwind $U, ...$Rest]` / `with $E`) hoist into the
     enclosing function scope; inline `$R`/`$T` binders inside a nested `fun`
     type's *input* parameters remain local to that callback (rank-2).
3. **Variadic packs (`...` / `Pack`):**
   - `Pack` is an unparameterized compile-time ordered positional sequence kind
     (sibling to unordered `Row` and keyed `Table`), supporting duplicates,
     auto-flattening splices (`[A, ...Rest, B]`), and open-pack prefix/suffix
     unification.
   - Variadic parameter packs (`...I: Pack`, `...args: I`) and postfix splats
     (`args...`, `I...`) are strictly compile-time heterogeneous packs.
   - Known-length packs (`variadic([T₀, ..., Tₖ₋₁])`), unit `()` (0 args),
     tuples `(T,)` / `(A, B)` (`n` args), and fixed-length `array`/`vec` values
     may be splatted directly (`f args...`) into both fixed-arity and variadic
     calls (including functions with implicit/comptime parameters or mixed
     non-splat arguments). Splatting an unknown-length pack into a fixed-arity
     function is a compile error.
   - Materializing a closed pack of arity `n` collapses bijectively to the
     corresponding `n`-tuple (`[] → ()`, `[T] → (T,)`, `[A, B] → (A, B)`). At
     monomorphization, concrete pack arguments flatten into fixed-arity
     parameter lists / tuple returns (and may be captured across nested
     closures); unspecialized variadic packs cannot survive into Runtime MIR.
4. **Defaulted trailing parameters (declaration-level):**
   - Function definitions (`fun ... . body`, including module functions, local
     functions, recursive/mutually recursive SCC functions, and `newtype`
     methods) may attach pure default expressions to strictly trailing explicit
     parameters (`param: T = expr`). Function types (`fun a: I32 = 0 -> I32`),
     `interface`/`effect` method declarations, `patt` extractors, `infer`/`$`
     implicit parameters, and functions with variadic `...args` reject default
     values.
   - Default expressions require an explicit parameter type annotation (unless
     checked against an expected `Pi` type), are elaborated once in the callee's
     defining scope with bidirectional checking against the parameter type (so
     `desc: Config = {}`, `opt_x: opt I32 = null`, and `.ltr` work directly),
     must be pure (zero runtime effects), and may reference outer compile-time
     definitions and earlier compile-time/implicit parameters, but never earlier
     runtime parameters or runtime locals (preventing side-effect duplication).
   - Defaults are stored on `FuncData.defaults` (not on `PiData`), keeping
     function subtyping, NbE equality, and invariant thin C-ABI function
     pointers unchanged. At direct, UFCS method, recursive, and splatted call
     sites, omitted trailing explicit parameters are filled with their
     instantiated default terms during elaboration (`f ()` and `x.m ()` unwrap
     `()` when zero additional explicit arguments are required and the next
     parameter is not `()`), producing ordinary saturated Core IR applications
     with zero MIR or backend overhead.
5. **Tuple/unit call sugar:** Calling a 0-explicit-param function as `f ()`
   unwraps `()`, and calling an `n`-param (`n ≥ 2`) function as `f (a, b)`
   unwraps the `n`-element tuple (explicit 1-tuples `(x,)` are never unwrapped).
   Calling a 1-param method as `x.method ()` passes only the receiver `x`.
   Consistently, calling a variadic function with an unsolved pack meta `?I` or
   homogeneous element type `...xs: T` unwraps `f ()` to 0 arguments (`?I := []`)
   and `f (a, b)` (`n ≥ 2`) to multiple arguments (`?I := [A, B]`, unless `T`
   itself expects unit or a tuple of that arity).
6. **Chained saturated juxtaposition application:**
   - Although spaced juxtaposition `f a₁ ... aₙ` parses into a flat list-based
     `.app` node (and under-application does not auto-curry), when a `Pi`
     callee consumes all of its explicit parameters (or a leading zero-arg `()`
     invocation marker) and trailing arguments remain in the same `.app`, the
     elaborator evaluates the saturated call and chains the remaining arguments:
     - If the result has type `Type` and exactly one trailing argument remains,
       it applies ordinary type construction/conversion (`MyStruct 'R {}` ≡
       `(MyStruct 'R) {}`, `ArrayList 'R U8 {}`, `FixedArr 3 U8 [1, 2, 3]`,
       `Wrap 'R 42`, `ZeroBox () {}`, `Pair args... {}`).
     - If the result has a callable `Pi` or `ptr R (fun ...)` type, it chains
       application onto the remaining arguments (`CurriedBox 'R I32 {}`,
       `pickOp true 10`, `getAdder () 1`).
     - Zero-explicit-arg callees never auto-invoke without `()` (`ZeroBox {}`
       and `getAdder 5` fail with `"too many arguments in application"`), and
       non-callable results or excess trailing arguments after a constructed
       type likewise fail with `"too many arguments in application"`.
7. **Constraint resolution & effect propagation:** After arguments are checked
   and metas finalized, `Pi.context` is instantiated. Constraint qualifiers
   (`Interface.kind == .constraint`) resolve against active instances
   ([Interfaces, Instances & Static Dispatch](#interfaces-instances--static-dispatch))
   and are recorded via `Op.with_instances`; unresolved concrete constraints are
   a compile error, while abstract constraints and remaining effects propagate
   into the call's output effect row.

#### Polar Algebraic Subtyping (`simple-sub`) & Unification

Tess uses a `simple-sub`-style polar algebraic subtyping engine
(`Γ ⊢ lhs <: rhs`) with atomic rollback (`saveSlots`/`restoreSlots`) on failure.

##### Bounded Metavariables, Polar Extrusion & Finalization

- Each type- or row-kinded metavariable `?m` at scope depth `lvl` records lower
  bounds (`lowers`), upper bounds (`uppers`), and a `numeric_closed` flag (set
  on arithmetic result metas). Non-type/non-row metas (array lengths, regions,
  attribute scalars) solve invariantly via `solveMeta`.
- **Constraint propagation:** Recording `L <: ?m` checks `L <: U` for every
  `U ∈ ?m.uppers`; recording `?m <: U` checks `L <: U` for every
  `L ∈ ?m.lowers`. Cycle caches guarantee termination on recursive bounds.
- **Polar extrusion (`extrude`):** When a term containing variables at depth
  `> target_lvl` flows into a bound of `?m` at `target_lvl`:
  - Rigid skolems with `level >= target_lvl` fail with **`SkolemEscape`**.
  - Inner metavariables with `level > target_lvl` copy to fresh metavariables at
    `target_lvl` respecting variance/polarity (flipping polarity across
    contravariant `Pi` inputs).
- **Coalescing & finalization (`finalizeMetas`):** Leaving a binder or
  generalizing coalesces lower bounds via union (`|`) / numeric range join and
  upper bounds via intersection (`&`), solving uniquely determined variables to
  concrete types.

##### Subtyping Rules (`Γ ⊢ A <: B`)

1. **Reflexivity, Bottom & Top:** `T <: T`, `Never <: T`, `T <: Any`.
2. **Comptime Unions & Intersections (comptime-only types, rejected at runtime):**
   - `(A₁ | A₂) <: B` iff `A₁ <: B` and `A₂ <: B`.
   - `A <: (B₁ & B₂)` iff `A <: B₁` and `A <: B₂`.
   - `A <: (B₁ | B₂)` if `A <: B₁` or `A <: B₂` (backtracking with rollback; non-merged interval splitting is not distributed).
   - `(A₁ & A₂) <: B` if `A₁ <: B` or `A₂ <: B` (backtracking with rollback).
   - **Definitional (`≡`) vs semantic (`==`) float equality:** Term interning compares raw `F128` bit patterns, so `0.0` and `-0.0` are definitionally distinct (`Tag 0.0 ≠ Tag (-0.0)`) while `NaN ≡ NaN` holds by reflexivity; numeric range comparisons (`range_float`) use IEEE-754 order.
3. **Dependent Functions (`Pi`) & Thin Function Pointers (`ptr R (fun ...)`):**
   - `fun (xᵢ: Aᵢ) -> R₁ with ε₁ <: fun (xᵢ: Bᵢ) -> R₂ with ε₂` iff arities and
     `BoundConfig`s match, inputs are **contravariant** (`Bᵢ <: Aᵢ`), results
     are **covariant** (`R₁ <: R₂`), and effect rows unify or subsume
     (`ε₁ ⊆ ε₂`).
   - Leading implicit parameters on a polymorphic `Pi` instantiate to fresh
     metavariables when checked against a monomorphic or trailing-variadic `Pi`
     (`try read_ptr p`).
   - Homogeneous variadic functions obey sound contravariant subtyping:
     `fun (...xs: T) -> R₁ <: fun (A₀, ..., Aₖ₋₁) -> R₂` iff `Aᵢ <: T` for all
     `i` and `R₁ <: R₂` (and the unsound reverse direction
     `fun (A₀, ...) -> R <: fun (...xs: T) -> R'` is rejected).
   - **Thin function pointers (`ptr R (fun (...) -> Ret with [...])`):** A
     pointer to a monomorphic `Pi` type lowers to a single-word C-ABI function
     pointer (`mir.Type.Kind.fn_ref`) with a null-pointer niche in
     `opt ptr R (fun ...)` (`NULL` = `null`). Thin function pointers are
     **invariant** in parameter and return types (`Pi₁` and `Pi₂` must have
     identical ABI signatures, since thin function pointers cannot insert
     widening/coercion thunks at indirect call sites); only static code-region
     widening (`'Constant -> 'Constant | 'C`) is permitted (and effect rows
     must match so unwinding vs non-unwinding native ABIs stay identical). `@my_fn` yields `ptr 'Constant (fun ...)` (coercible to
     `'Constant` or `'C`, and rejected for arbitrary mutable regions). Direct
     calls `pfn(args...)` and `(pfn.*)(args...)` invoke the function pointer via
     `call_indirect`, governed solely by the function's `with [...]` row (no
     `/mem/Read R` required). Capturing closures are rejected when lowered to a
     thin function pointer; non-capturing functions carrying tail-resumptive
     effects lower as thin function pointers (with `can_unwind = true`),
     since Stratum 3 evidence lives in TLS rather than hidden parameters.
4. **Numeric Range Lattice:**
   - `range_int(a, b) <: range_int(c, d)` iff `a >= c` and `b <= d`.
   - `range_int(a, b) <: bit_int(signed, w)` iff `[a, b]` fits inside the
     representable range of `bit_int(signed, w)` (`[-2^(w-1), 2^(w-1)-1]` if
     signed; `[0, 2^w - 1]` if unsigned, `1 <= w <= 256`). Symbolic bounds are
     not silently accepted.
   - `bit_int(signed, w) <: range_int(c, d)` iff the representable domain of
     `bit_int(signed, w)` is contained within `[c, d]` (excluding `U256`, whose
     upper bound `2^256 - 1` exceeds the signed `i256` interval domain).
   - `range_int(a, b) <: bit_float(w)` holds when `a` and `b` are concrete
     integer bounds (allowing integer literals in float contexts).
   - `Range A <: Range B` iff `A <: B` (covariant iterable range types).
   - `range_float(a, b) <: range_float(c, d)` iff `a >= c` and `b <= d`.
   - `range_float(a, b) <: bit_float(w)` holds for all valid `bit_float` widths.
   - Portable lossless widening holds implicitly
     (`U8 <: U16 <: U32 <: USize <: U64`, `F16 <: F32 <: F64 <: F128`, lossless
     `enum <: bit_int`); narrowing, sign changes, and target-dependent
     `USize <: U32` require `/refl/convert` or `/refl/convertChecked`
     ([Tier 1: Implicit Lossless Coercions & Type Prefixing (`T expr`)](#tier-1--implicit-lossless-coercions--type-prefixing-t-expr)).
5. **Optionals (Single-Level Coercion & Explicit `val expr`):**
   - `null <: opt B`.
   - `opt A <: opt B` iff `A <: B` (strictly **single-level**; does not
     implicitly collapse or nest an extra `opt` layer).
   - `A <: opt B` iff `A` is **not** an `opt` type and `A <: B` (single-level
     value-to-optional promotion).
   - Multi-level optional construction (`opt (opt T)`) requires explicit `val expr`
     wrapping (`val null : opt (opt I32)`, `val (val 5) : opt (opt I32)`) so
     `null` vs `val null` is never ambiguous across comptime NbE and Runtime MIR.
6. **Enumerants:**
   - `.k <: Enumerant` for any singleton enumerant `.k`.
   - `.k <: enum Attrs VTable` iff `.k ∈ VTable`.
   - `.k <: Newtype(Body)` (including `Fix(Newtype)`) iff `.k <: Body`.
7. **Pointers & DSTs (`ptr R₁ A₁ P₁ <: ptr R₂ A₂ P₂`):**
   - **Regions are invariant:** `R₁ ≡ R₂`.
   - **Pointer `bitSize` and `host` are invariant:** `A₁.bitSize ≡ A₂.bitSize`
     and `A₁.host ≡ A₂.host` (both present and equal, or both absent).
   - **Alignment weakening:** `effAlign(A₁, P₁) >= effAlign(A₂, P₂)`, where
     omitted `/attr/align` uses the natural alignment of `P` (element `E` for
     `slice`/`buffer`, or `1` for `Opaque` / `newtype Opaque`).
     - Valid:
       `ptr R [/attr/align .page] U32 <: ptr R U32 <: ptr R [/attr/align 1] U32`.
     - Rejected: `ptr R [/attr/align 1] U32 <: ptr R U32`.
   - **Pointee compatibility** (checked even when the outer `ptr` attribute row
     is open/symbolic):
     - `array N AA₁ E₁ <: slice SA₂ E₂` (when `/attr/host` is absent): `E₁ ≡ E₂`
       and **sentinel weakening** holds (`sentinel(v) <: none`;
       `sentinel(v₁) <: sentinel(v₂)` iff `v₁ ≡ v₂`; `none <: sentinel(v)` is
       rejected; writable `array [sentinel]` decay to sentinel-bearing `buffer`
       is rejected because overwriting the sentinel breaks the invariant).
       Transparently coerces the thin array pointer to a fat slice `{ ptr, N }`
       at runtime.
     - `array N₁ AA₁ E₁ <: array N₂ AA₂ E₂`: `N₁ ≡ N₂`, `E₁ ≡ E₂`, array
       type-level `/attr/align` is invariant, and **sentinel weakening** holds
       identically.
     - `slice SA₁ E₁ <: slice SA₂ E₂`: `E₁ ≡ E₂`, `SA₁.bitSize ≡ SA₂.bitSize`
       (length half invariant), and **sentinel weakening** holds identically.
     - `buffer BA₁ E₁ <: buffer BA₂ E₂`: `E₁ ≡ E₂`, and **sentinel weakening**
       holds identically.
     - Single-element `ptr R E` and `ptr R (buffer E)` are **not** implicitly
       interchangeable; converting between them requires explicit `/refl/bitCast`
       (with `/unsafe/Transmute`).
     - `P₁ <: Opaque` (thin-pointer type erasure, when `/attr/host` is absent,
       `P₂` is bare `Opaque`, and `P₁` does not unwrap to fat `slice`): any thin
       pointer in region `R` (sized `T`, `buffer`, `Opaque`, or
       `newtype Opaque`) coerces implicitly to `ptr R Opaque` subject to
       alignment weakening (`effAlign(A₁, P₁) >= effAlign(A₂, Opaque)`). Nominal
       `newtype Opaque` targets remain invariant (`ptr R HandleA` is not a
       subtype of `ptr R HandleB`). Reverse conversion (`ptr R Opaque` →
       `ptr R T`) requires `/refl/bitCast`.
     - Other sized pointees: invariant (`P₁ ≡ P₂`).
   - **String literals:** A string literal of `N` UTF-8 bytes has type
     `ptr 'Constant (array N [/attr/sentinel 0] U8)` (null-terminated in
     immutable constant data), which transparently coerces via the rules above
     to `ptr 'Constant (array N U8)`,
     `ptr 'Constant (slice [/attr/sentinel 0] U8)`, and
     `ptr 'Constant slice U8`.
8. **Fallback Invariance:** All other type constructors (`bit_int`, `bit_float`,
   `array`, `vec`, `struct`, `union`, `enum`, `Newtype`, `Fix`) fall back to
   invariant unification (`≡`).

##### Open `Row` & Open `Table` Unification

- **Rows (`Row`):** Unordered sets of elements plus optional open tail variables
  (`...Rest`). Unifying a one-sided open row solves its tail to the remaining
  elements; unifying two open rows allocates a fresh shared tail variable. **Row
  subsumption (`checkRowSubsumes`)** checks that a body's inferred effects are
  contained in its declared `with` row.
- **Tables (`Table`):** Order-preserving maps supporting `...` splices. Unifying
  an open table with a closed table matches prefix/suffix entries and binds the
  splice variable to the remaining sub-table.
- **Packs (`Pack`):** Order-preserving positional sequences allowing duplicates
  and `...` splices (auto-flattening nested concrete packs). Unifying a
  single-splice open pack with a closed pack matches prefix/suffix elements and
  binds the splice variable to the remaining sub-pack.

#### Peer Type Resolution (`peer(T₁, T₂)`)

Used when joining symmetric branches (`if`/`else`, `match` arms, loop `break` +
`else`, `select` arms, `catch`/`where` arms, binary operands, range bounds, and
array literals):
1. `peer(T, T) = T`; `peer(Never, T) = peer(T, Never) = T`.
2. If either side is an unsolved meta, solve it to the other side.
3. `peer(range_int(a, b), range_int(c, d)) = range_int(min(a, c), max(b, d))`.
4. `peer(range_int, bit_int)`: returns `bit_int` if the range fits in `bit_int`;
   else returns `range_int` if `bit_int`'s full domain fits inside `range_int`
   (e.g. `U32` + `Nat` → `Nat`); else `RangeMismatch`.
5.
   `peer(range_float(a, b), range_float(c, d)) = range_float(min(a, c), max(b, d))`;
   `peer(range_float, bit_float) = bit_float`;
   `peer(range_int, bit_float) = bit_float` when every integer in the range is
   exactly representable in the float's significand (e.g. `x + 1` or `x > 0` on
   `F32`).
6. `peer(opt T, opt U) = opt (peer(T, U))`; `peer(opt T, null) = opt T`;
   `peer(opt T, U) = opt (peer(T, U))`; `peer(T, null) = opt T`.
7. `peer(.k, enum _ VTable) = enum _ VTable` if `.k ∈ VTable`; likewise through
   `Newtype(enum ...)`.
8. `peer(vec N A₁ E₁, vec N A₂ E₂) = vec N A₁ (peer(E₁, E₂))` when `A₁ ≡ A₂`;
   `peer(vec N A E, S) = peer(S, vec N A E) = vec N A (peer(E, S))` for scalar
   `S` (lane-wise scalar broadcast).
9. `peer(ptr R P₁ (array N₁ A₁ E), ptr R P₂ (array N₂ A₂ E))` (when `N₁ ≠ N₂`)
   and `peer(ptr R P₁ (array N A₁ E), ptr R P₂ (slice S₂ E))` (when `bitSize`
   matches and `/attr/host` is absent) widen to `ptr R P' (slice S' E)`,
   preserving a matching sentinel if both sides share it and weakening alignment
   to `min(effAlign₁, effAlign₂)` (enabling `if cond. "hi" else "hello"` and
   `["a", "bc"]`).
10. `peer(ptr R P₁ T, ptr R P₂ Opaque)` and `peer(ptr R P₁ Opaque, ptr R P₂ T)`
    (when `T` is not fat `slice`, `bitSize` matches, and `/attr/host` is absent)
    widen to `ptr R P' Opaque` with weakened alignment
    `min(effAlign₁, effAlign₂)`.
11. Otherwise falls back to invariant unification `T₁ ≡ T₂`.

### Collection & Memory Type Constructors, DSTs & Attribute Rows (`/attr/*`)

#### Core Design Principles

1. **Uniform first-class attribute rows:** Every optional modifier on collection
   and memory type constructors is passed as an `Attr` element inside an
   optional `Row` argument (`[/attr/align .page, /attr/bitSize 16]`, or a
   `Row`-typed expression/variable). Omitting the attribute row uses the
   constructor's default attributes (equivalent to `[]`).
2. **Row-polymorphic attribute composition:** Because attribute collections are
   genuine `Row`s of `Attr` elements, they compose with standard row operators
   (`++`, `--`) and open row splices (`[...BaseAttrs, /attr/align 16]`).
3. **Pointer-to-DST composition:**
   - `ptr R [attrs] Pointee` is the sole address- and region-bearing type
     constructor.
   - `slice [attrs] Elem`, `buffer [attrs] Elem`, and `Opaque` are **unsized
     Dynamically Sized Types (DSTs)** carrying neither a `Region` nor
     `/attr/align`. They are valid **only** as pointees of `ptr` (directly or
     through a `newtype`), never as standalone runtime values. (`newtype Opaque`
     creates distinct nominal opaque types for C handles such as
     `VkInstance_T = newtype Opaque; VkInstance = opt ptr 'C VkInstance_T`.)
   - Contiguous sequences form a 3-tier hierarchy:
     - `array N [attrs] T`: statically known length `N` (sized value type),
     - `ptr R [pattrs] slice [sattrs] T`: runtime-known length (fat pointer
       `{ ptr, len }`),
     - `ptr R [pattrs] buffer [battrs] T`: unknown length (thin pointer `ptr`).

#### The `/attr` Namespace

Every item in `/attr` is a compile-time value or function producing a
first-class `Attr` element (usable inside attribute `Row`s `[...]`):

| Path | Kind | Signature / Value | Attribute Key |
|---|---|---|---|
| `/attr/align` | comptime fn | `fun a: Alignment \| Nat \| .page -> Attr` | `align` |
| `/attr/bitSize` | comptime fn | `fun n: Nat -> Attr` | `bitSize` |
| `/attr/host` | comptime fn | `fun (bit_offset: Nat, host_size: Nat) -> Attr` | `host` |
| `/attr/sentinel` | comptime fn | `fun s: Any -> Attr` | `sentinel` |
| `/attr/bitpacked` | comptime value | `Attr` | `bitpacked` |
| `/attr/tagged` | comptime value | `Attr` | `tag` (`.auto`) |
| `/attr/tag` | comptime fn | `fun E: Type -> Attr` | `tag` |
| `/attr/backing` | comptime fn | `fun B: Type -> Attr` | `backing` |
| `/attr/abi` | comptime fn | `fun name: ptr 'Constant slice U8 -> Attr` | `abi` |
| `/attr/target` | comptime fn | `fun t: .spirv32 \| .spirv64 -> Attr` | `target` |

> Additional domain-specific attributes live in `/attr/*` for Wasm imported regions (`/attr/minPages`, `/attr/maxPages`) and SPIR-V shaders (`/attr/std140`, `/attr/std430`, `/attr/scalar`, `/attr/stage`, `/attr/workgroupSize`, `/attr/binding`, `/attr/location`, `/attr/builtin`, `/attr/pushConstant`, `/attr/flat`, `/attr/noPerspective`); see [`/attr/*`](#attr--type-pointer-memory--shader-attributes) and [SPIR-V Code Generation](#spir-v-code-generation).

#### Surface Syntax & Positional Grammar

Every collection and memory constructor follows the uniform positional shape:
**`<required leading args> [optional attr_row] <body or elem>`**.

When no attributes are needed, the attribute row is omitted (`ptr R T`,
`struct { ... }`). When attributes are provided, a single `Row` expression (a
`[...]` literal or any `Row`-typed expression `A`) occupies the attribute
position. Inline binders (e.g.
`ptr $R [/attr/align 16] slice [/attr/sentinel 0] U8`) follow the exact
same grammar. Bare built-in constructors (`(opt)`, `(ptr)`, `(array)`, `(vec)`,
`(slice)`, `(buffer)`, `(struct)`, `(union)`, `(enum)`, `(select)`) elaborate to
first-class functions with their fully expanded signatures.

| Constructor | Sized? | Default Syntax | Attributed Syntax | Examples |
|---|:---:|---|---|---|
| `ptr` | Yes | `ptr <R> <P>` | `ptr <R> <AttrRow> <P>` | `ptr R [/attr/align .page, /attr/bitSize 16] U8`, `ptr R [/attr/bitSize 16] slice [/attr/bitSize 16] U8` |
| `buffer` | No (DST) | `buffer <T>` | `buffer <AttrRow> <T>` | `ptr R buffer [/attr/sentinel 0] U8`, `ptr R [/attr/align 16] buffer U32` |
| `slice` | No (DST) | `slice <T>` | `slice <AttrRow> <T>` | `ptr R slice [/attr/sentinel 0] U8`, `ptr R slice [...SAttrs] U8` |
| `array` | Yes | `array <N> <T>` | `array <N> <AttrRow> <T>` | `array 4 [/attr/sentinel 0] U8`, `array 8 [/attr/align 16] F32` |
| `vec` | Yes | `vec <N> <T>` | `vec <N> <AttrRow> <T>` | `vec 4 [/attr/align 32] F32` |
| `struct` | Yes | `struct <body>` | `struct <AttrRow> <body>` | `struct [/attr/bitpacked] { .a: Bool, .b: U8 }`, `struct [/attr/align 16] { .x: U32 }` |
| `union` | Yes | `union <body>` | `union <AttrRow> <body>` | `union [/attr/tagged] { .ok: I32, .err: Bool }`, `union [/attr/tag Kind] { .a: U8, .b: U32 }` |
| `enum` | Yes | `enum <body>` | `enum <AttrRow> <body>` | `enum [/attr/backing U16] { .a, .b }`, `enum [/attr/align 4] { .x, .y }` |

#### Attribute Support Matrix & Validation Rules

| Attribute | `ptr` | `buffer` | `slice` | `array` | `vec` | `struct` | `union` | `enum` |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| `/attr/align` | pointee | No | No | type floor | type floor | type floor | type floor | type floor |
| `/attr/bitSize` | addr half | No | len half | No | No | No | No | No |
| `/attr/host` | bit-offset | No | No | No | No | No | No | No |
| `/attr/sentinel` | No | Yes | Yes | Yes | No | No | No | No |
| `/attr/bitpacked` | No | No | No | No | No | Yes | No | No |
| `/attr/tagged` / `/attr/tag` | No | No | No | No | No | No | Yes | No |
| `/attr/backing` | No | No | No | No | No | No | No | Yes |

##### Elaboration-Time Validation (Hard Compile Errors)

1. **Closed built-in attribute set & allowlist:** Only keys from the built-in
   `/attr/*` set are valid. Any key not in the constructor's allowlist fails
   elaboration (`attribute '<k>' is not supported on '<ctor>'`).
2. **Duplicate-key rejection & explicit splice override:** Specifying the same
   attribute key more than once directly in the same literal
   (`[/attr/align 8, /attr/align 16]`, `[/attr/align 8, /attr/align 8]`) or
   merging two rows with conflicting keys (`baseA ++ baseB`,
   `[...baseA, ...baseB]`) is a compile error (preserving unordered `Row`
   commutativity). In a bracketed row literal `[...]`, explicit direct
   attributes override keys contributed by `...base` splices in the same literal
   (desugaring `[...base, /attr/align 16]` and `[/attr/align 16, ...base]` to
   `[...(base -- [/attr/align _]), /attr/align 16]`, which works for both
   concrete and open generic `Row` parameters). Explicit key removal via
   `base -- [/attr/align _]` is also supported directly in NbE.
3. **DST (unsized) placement:** Bare `slice`, `buffer`, and `Opaque` (or
   `newtype` / recursive `Fix` wrappers around them, including block-local type
   aliases) are rejected in `struct` fields, `union` variants, `array`/`vec`
   elements, `opt` payloads, function parameter/return types, inline binders,
   `local`/`shared` bindings, `.*` dereference targets, method receiver auto-derefs,
   `/refl/sizeOf`/`bitSizeOf`/`alignOf`, `/refl/bitCast`, and MIR runtime
   lowering outside `ptr` pointees.
4. **Per-attribute value validation & eager canonicalization:**
   - **`align`:** Eagerly validated and canonicalized at `/attr/align`: positive
     power-of-two `Integer` canonicalizes to `Layout.Alignment`,
     `/mem/Alignment/page` canonicalizes to `.page`. Zero, negative, or
     non-power-of-two integers fail eagerly (wildcards `_` pass through for `--`
     removal and are rejected on constructors).
   - **`bitSize`:** Eagerly validated at `/attr/bitSize` (`1 <= N <= 256` at
     elaboration and `1 <= N <= DataLayout.ptr_bits` at layout/MIR lowering).
     Applies to the address half on `ptr` and the length half on `slice`.
   - **`host`:** Zig-style bit-offset pointer attribute
     `/attr/host bit_offset host_size` (bit offset `0 <= bit_offset`, host byte
     size `1 <= host_size <= 32`) on `ptr` to bitpacked-compatible sized
     pointees only (forbidden on DSTs). Requires
     `bit_offset + bitSizeOf(Pointee) <= host_size * 8`; eagerly canonicalized
     and omitted whenever `bit_offset == 0` and `bitSizeOf(Pointee) % 8 == 0`.
     Taking `@bp.field` on a `bitpacked` struct keeps the Zig-style host
     base pointer `&bp` and attaches `/attr/host` (omitting it when
     canonicalizable).
   - **`sentinel`:** Typechecked against the sequence's `ElemType`. Mismatched
     sentinel types fail elaboration immediately.
   - **`bitpacked`:** Presence enables Zig-style bitpacked layout on `struct` up
     to 256 bits. Allowed field types are `Bool`, `bit_int`, `bit_float`
     (`F16`/`F32`/`F64`/`F128`), `enum`, thin `ptr`/`buffer`, null-pointer-niche
     `opt`, nested `bitpacked` structs, zero-sized `unit`/`never`, and
     `Newtype`/`Fix` wrappers around them.
   - **`tag`:** Must be `.auto` (synthesizes an anonymous `enum` over variant
     keys, both at elaboration and lazily post-monomorphization) or a valid
     `enum` type whose keys cover all concrete union variants.
   - **`backing`:** Must be a valid `bit_int` type (unwrapping `Newtype`/`Fix`),
     and all concrete enum discriminants must fit within its representable
     range. Explicit enum discriminants (`= <val>`) require `/attr/backing`, and
     duplicate discriminant values are rejected.
   - **`abi`:** Valid only on an `effect` header (`effect [/attr/abi "ns.cap"].`).
     Requires a non-empty compile-time UTF-8 string naming the capability
     namespace; enforces tail-resumptive FFI-safe operation signatures and
     `Region`-kinded op-level comptime parameters.
   - **`target`:** Valid only on an inline `shader` block header
     (`shader [/attr/target .spirv32 | .spirv64].`). Defaults to `.spirv32` when
     omitted.

#### Canonical Core IR Representation

All 8 constructors store their attributes as a canonical `Row` of `Attr`
elements (or normalized `AttrRow` / symbolic row variable when polymorphic),
defaulting to `Row.empty`:

| Builtin | Core IR Arguments | Arity |
|---|---|:---:|
| `.ptr` | `(Region, AttrRow, PointeeType)` | 3 |
| `.slice` | `(AttrRow, ElemType)` | 2 |
| `.buffer` | `(AttrRow, ElemType)` | 2 |
| `.array` | `(Len, AttrRow, ElemType)` | 3 |
| `.vec` | `(Len, AttrRow, ElemType)` | 3 |
| `.struct_ty` | `(AttrRow, FieldTypesTable, DefaultsTable)` | 3 |
| `.union_ty` | `(AttrRow, VariantTable)` | 2 |
| `.enum_ty` | `(AttrRow, ValueTable)` | 2 |

### Memory Model, Regions, Mutability, Places & Validity

#### Regions, Aliasing & Scoped Lifetimes

A `Region` is a purely compile-time tag identifying a memory domain:
- **`'Constant`:** Immutable global constant data (e.g. string literals,
  `ptr 'Constant slice U8`). Reads from `'Constant` are pure
  (`/mem/Read 'Constant` is automatically discharged in effect rows, including
  when region-polymorphic functions instantiate `R = 'Constant`); writes to
  `'Constant` are a compile error.
- **`'Shared`:** Mutable `shared` globals (reads/writes require
  `/mem/Read 'Shared` and `/mem/Write 'Shared`).
- **Named user regions (e.g. `'Storage`):** Distinct symbolic memory spaces. On
  targets with multi-memory enabled (e.g. `wasm32`), each distinct named region
  lowers to a dedicated linear memory (`MemoryId(1..N)`).
- **Frame-local skolem regions (`Frame#N`):** Fresh region tag assigned to each
  function activation frame for its `local` stack slots.
- **Lexically scoped fresh regions (`:'Foo <expr>`):** Prefixing any expression
  (typically `do`, `while`, or `loop`) with `:'Foo` (where `'Foo` is a symbol
  literal other than `'Constant` or `'Shared`) simultaneously introduces a fresh
  lexically scoped `Region` skolem and attaches `'Foo` as a control-flow label
  for that scope
  ([Loops & Region-Labeled Control Flow](#loops--region-labeled-control-flow)):
  - **Local storage binding:** `local` bindings and local array slices created
    inside `:'Foo <expr>` reside in `'Foo`'s fresh region skolem (so
    `x = local 1` has `@x : ptr 'Foo ...`, and reading/writing `x` emits
    `/mem/Read 'Foo` / `/mem/Write 'Foo`).
  - **First-class region reference:** Within the scope, the symbol `'Foo`
    resolves to that fresh rigid `Region` skolem (and may be passed to
    region-polymorphic types/functions such as `ptr 'Foo T` or
    `VArray 'Foo U32 1024`, or aliased via `R = 'Foo`). Nested `:'Foo`
    introduces a distinct fresh skolem shadowing the outer `'Foo`.
  - **Skolem non-escape safety (`SkolemEscape`):** Because `'Foo` is bound at
    the scope's binder depth, any value or type mentioning `'Foo` (such as
    `ptr 'Foo T`) is statically prevented from escaping via the scope's result
    type, a `break` value, an outer mutable variable/metavariable, `return`, or
    an unhandled escaping effect (e.g. `unwind (ptr 'Foo T)`). Closures that
    capture any outer binding whose type or storage region mentions `'Foo` must
    mention `'Foo` in their signature or effects (automatically attaching
    `/mem/Read 'Foo` when `'Foo` does not already appear in parameter types,
    return type, or effect rows), allowing local higher-order calls inside
    `:'Foo` while blocking any escape via `SkolemEscape`.
  - **Automatic capability discharge:** Exiting `:'Foo` automatically discharges
    `/mem/Read 'Foo`, `/mem/Write 'Foo`, and `/mem/EndRegion 'Foo` from the
    scope's effect row.
  - **Dynamic re-entrancy soundness:** Each dynamic entry of `:'Foo` preserves
    distinct runtime handler identity for region-parameterized effects (tail-
    resumptive, abort, and resumptive). Non-reentrant scoped regions use zero-
    argument static TLS evidence slots; re-entrant scoped regions whose outer
    effect is live across recursion automatically lower to a stack-allocated
    per-entry evidence table (`reg_ctx`) with alpha-normalized region arguments
    so inner handlers never shadow outer callers' regions.
- **Capability-based aliasing (no borrow exclusivity):** Multiple pointers into
  the same region `R` may freely alias. Read and write access are governed
  solely by static `/mem/Read R` and `/mem/Write R` capabilities in the
  enclosing effect row rather than exclusive-reference borrow rules.

#### First-Class Comptime Places (`Place R T`), Auto-Read Coercion & Addressability

Mutable storage bindings (`local` and `shared`) produce first-class compile-time
place handles of type **`Place R T`** (a comptime-only type that is
automatically `.compilation`-staged in function parameters and
erased/monomorphized before Runtime MIR):
- **`shared` places (`Place 'Shared T`):** Bound at `.compilation` stage as
  closed, identity-bearing `Op.alloc_shared` terms. They may be aliased at
  top-level (`public foo = storage`), passed to and returned from compile-time
  functions (`pick`, `make_inc`), and stored in compile-time `Table`s; MIR
  deduplicates all aliases to the same underlying `GlobalId` (staying a
  `.wasm_global` unless `@` promotes it to linear memory).
- **`local` places (`Place Frame#N T` or `Place 'Foo T`):** Bound at `.runtime`
  stage to the enclosing frame's stack slot. Inside the same scope, unannotated
  `alias = x` aliases the same slot purely while annotated `snap: T = x` copies
  the current value; because `R` appears in `Place R T`, `SkolemEscape`
  automatically prevents a `local` place from escaping its region scope. Inside
  runtime `while`/`loop` bodies, each syntactic `local` binding maps to one
  hoisted function-frame `StackSlot` reused across iterations (so `@x` aliases
  across iterations, and runtime closures cannot be assigned into outer `local`
  places from inside a loop); inside `erase while`, unrolling allocates distinct
  slots per iteration. Local `shared` declarations inside functions cannot
  reference scoped/frame region skolems or local type parameters.
- **Auto-read coercion:** Naming a `Place R T` binding is pure
  (no `/mem/Read R`). Whenever a `Place R T` is checked against a non-`Place`
  expected type (other than `Any` or an unsolved comptime meta) or used in a
  value-consuming expression (operators, `if`/`match`/`is`/`select`/`val`,
  conversions, `.*`, `.?`, indexing/field reads, or runtime polymorphic calls),
  elaboration wraps it in `Op.read_place` of type `T` and attaches `/mem/Read R`
  (which is rejected in `in_comptime` contexts, so `public bad = storage + 1`
  and `array storage U8` remain compile errors).

A **place expression** denotes a memory location with
`(term, ty, region, writable, align)`:
1. Any binding or expression of type `Place R T`, including `local`/`shared`
   bindings, top-level/local aliases, module items, comptime `Table` fields
   (`cells.b <- v`), and comptime combinator results (`(pick false s1 s2) <- v`)
   (`region = R`, `writable = R ≠ 'Constant`, natural alignment of `T`).
   Immutable non-`Place` bindings are rejected by `@` and `<-`.
2. Explicit pointer dereference `p.*` where `p : ptr R A T` and `T` is sized
   (`region = R`, `writable = R ≠ 'Constant`, preserves `p`'s `/attr/align`).
3. Field projection `base.field`:
   - If `base` is a module handle or comptime `Table` whose member has type
     `Place R T`: yields that place directly.
   - If `base : ptr R A S` (or a `Place` holding such a pointer; auto-deref
     through pointer to struct/newtype-struct): yields field place in region `R`
     (`writable = R ≠ 'Constant`, alignment `base_align` at offset 0 or
     `min(base_align, offset_align)`).
   - Otherwise `base` must itself be a struct/newtype-struct place, inheriting
     `base.region`, `base.writable`, and field-clamped alignment.
4. Subscript projection `base[i]` (unsigned integer or non-negative `range_int`
   index):
   - `base : ptr R A (slice/buffer/array ...)` (unwrapping `Newtype` pointees,
     auto-reading if `base` is a `Place` holding a pointer): yields element
     place in region `R` (`writable = R ≠ 'Constant`, alignment `base_align` at
     static `i == 0` or `min(base_align, stride_align)`).
   - `base` is an addressable `array` place: yields element place inheriting
     `base.region` and `base.writable` without reading the whole array.
5. Any expression evaluating to `ptr R A T` (for assignment targets such as
   `self.get index <- v`), implicitly dereferenced in region `R` preserving
   alignment.

Taking `@place` preserves Zig-style under- and over-alignment (using
symbolic `Op.min` / `/math/min` when `base_align` is polymorphic, reducing in
NbE upon monomorphization) and omits `/attr/align` only when it equals the
pointee's natural alignment.

#### Capability-Checked Memory Access

- **Reads** (reading a mutable `local`/`shared` binding, `p.*`, `p.field`,
  indexing `ptr R (slice/buffer/array)`, or iterating `while x in slice_ptr`)
  require `/mem/Read R`.
- **Writes** (`place <- expr`) require `/mem/Write R` (element writes
  `arr[i] <- expr` on `local`/`shared` arrays do not require `/mem/Read R`).
- **Region teardown** (`/mem/EndRegion/end ()`) requires `/mem/EndRegion R`.
- **Shorthand:** `/mem/ReadWrite R = [/mem/Read R, /mem/Write R]`.
- **Frame-local discharge:** Exiting a function body automatically discharges
  `/mem/Read Frame#N` and `/mem/Write Frame#N` for that frame's own skolem
  region.

#### Indexing, Slicing, `/ops/Index` & Sentinel Rules

- **Trapping bounds checks by default (consistent with `+`/`-`/`*`/`/`):**
  Built-in indexing (`x[i]`, `x[i] <- v`), slicing (`x[lo ..< hi]`,
  `x[lo ..= hi]`), and `/mem/move` do **not** add `/ctrl/Reject` to the effect
  row. Out-of-bounds indices/ranges or mismatched slice lengths **trap** in
  `.safe` builds (and are elided in `.unchecked` builds). For
  fallible/recoverable bounds checking, use `/mem/getChecked`,
  `/mem/getPtrChecked`, `/mem/sliceChecked`, or `/mem/moveChecked` (each
  carrying `with [/ctrl/Reject]`).
- **Unsigned indices & ranges:** Built-in indexing and slicing across `array`,
  `vec`, `ptr R slice`, and `ptr R buffer` require unsigned `bit_int` or
  non-negative `range_int` index/bound types (signed index types are rejected at
  compile time).
- **Custom container subscripting (`/ops/Index`):**
  - `/ops/Index (Self, Idx)` declares `Result : Type`, `Effects : Row = []`,
    required
    `getChecked : fun (self: Self, idx: Idx) -> Result with [/ctrl/Reject, ...Effects]`,
    and defaulted trapping
    `get : fun (self: Self, idx: Idx) -> Result with [...Effects] = fun (self, idx). getChecked self idx catch unreachable`.
  - For non-builtin targets (e.g. `ArrayList`, `BoundedArray`), `xs[i]`
    dispatches through `/ops/Index.get` with automatic `@` on addressable
    receivers (`local`, `shared`, or pointer-dereferenced fields like
    `self.slots[i]`) and lossless `U8`/`U16`/`U32` index widening. When `Result`
    is a sized `ptr R T`, value contexts automatically dereference to `T`
    (adding `/mem/Read R`), while place contexts (`xs[i] <- v`, `xs[i].field`,
    `@xs[i]`) use the returned pointer directly.
- **Element indexing (`x[i]`):**
  - **Reads on sentinel-terminated `array N [/attr/sentinel s] T` or
    `ptr R slice [/attr/sentinel s] T`:** allow `0 <= i <= len` (`i > len` traps
    in `.safe` mode).
  - **Reads on non-sentinel `array` or `ptr R slice`:** require `0 <= i < len`
    (`i >= len` traps in `.safe` mode).
  - **`ptr R buffer T` indexing and writes:** carry no length and perform no
    bounds check.
  - **Writes (`x[i] <- expr`):** **always** require `0 <= i < len` even when a
    sentinel is present, preserving the sentinel invariant.
  - **Dynamic index alignment:** Indexing a `ptr R (slice/buffer)` at dynamic
    index `i` uses effective alignment `min(align_override, stride_align)` (kept
    symbolic via `Op.min` when `align_override` is polymorphic).
- **Slicing (`x[lo ..< hi]` / `x[lo ..= hi]`):**
  - Produces a `ptr R slice T` (stripping `/attr/sentinel` from the resulting
    slice type while preserving pointer/length `/attr/bitSize`).
  - Clamps pointee alignment to `min(base_align, stride_align)` whenever `lo` is
    dynamic or non-zero (preserving symbolic `/attr/align A` as
    `min A stride_align`, reduced in NbE upon monomorphization).
  - Traps in `.safe` mode on out-of-bounds or inverted (`lo > hi`) ranges unless
    statically proven within `[0, len]`.
- **Sequence `.len` and `.ptr` member projections:**
  - `x.len` on `array N [attrs] T`, `vec N [attrs] T`,
    `ptr R [pattrs] (array N [aattrs] T)`, and
    `ptr R [pattrs] (vec N [vattrs] T)` evaluates purely to `N`
    (`range_int(N, N)` when `N` is concrete, or `USize`).
  - `s.len` on `ptr R [pattrs] (slice [sattrs] T)` extracts the slice length
    purely (`USize`, or `bit_int(false, B)` when `sattrs` specifies
    `/attr/bitSize B`; folds to `range_int(N, N)` in NbE on string/array
    literals).
  - `s.ptr` on `ptr R [pattrs] (slice [sattrs] T)` and
    `ptr R [pattrs] (array N [aattrs] T)` extracts the thin buffer pointer
    `ptr R [pattrs] (buffer [battrs] T)` (preserving `/attr/sentinel` if
    present).

#### Method Receiver Sugar (`x.method args...`)

When `x` is not a `Type` or `Module` and `method` resolves in the
`Newtype.scope` of `x`'s type (unwrapping `Place R T` and/or `ptr R A T`), or in
an active/default `Interface` instance or witness for `x` (including
`ptr R Self` instances in `Newtype.scope`):
1. If `method`'s first explicit parameter expects `Place R Self` and
   `x : Place R Self`: `x` is passed directly as a place without reading.
2. If `method`'s first explicit parameter expects `ptr R Self` and `x` is a
   non-pointer (or a `Place` holding a non-pointer): `x` is automatically
   adjusted via `@x` (requiring `x` to be an addressable place; otherwise
   compile error).
3. If `method`'s first explicit parameter expects `Self` by value: a `Place`
   receiver is auto-read via `Op.read_place`, and a `ptr R A Self` receiver is
   automatically adjusted via `x.*`, adding `/mem/Read R`.
4. Calling `x.method ()` on a method whose only explicit parameter is `self`
   passes no extra arguments.

#### `undefined`, `unreachable`, `trap` & Memory Validity

Tess distinguishes deterministic safety traps from Undefined Behavior (UB) via a
configurable build-mode safety setting (`SafetyMode`: `safe` default, or
`unchecked` via `--safety=unchecked` / `--unchecked` / `--release-fast`):

| Construct / Violation | Safe / Checked Builds (`safe`, default) | Unchecked / Release-Fast Builds (`unchecked`) |
|---|---|---|
| `trap` | Unconditional runtime trap (MIR `.trap`, Wasm `unreachable`). | Unconditional runtime trap (MIR `.trap`, Wasm `unreachable`). |
| `unreachable` | Deterministic runtime trap (MIR `.trap`). | **Undefined Behavior** (MIR `.unreachable_hint`; optimizer may assume branch is dead). |
| Reading / copying `undefined` | Produces debug poison bit patterns (`0xAA` byte fill, `0xAAAAAAAA` scalars/pointers, quiet `NaN` floats, including static/constant `undef`); copying/storing alone is not immediate UB, and memory loads of `Bool`/sub-byte `enum`/tagged `union` tags preserve poison bits. | Produces uninstrumented zero/unspecified bit patterns without poison fills. |
| Observing `undefined` (branching/`not`/`select`/`br_if` on `Bool`, dereferencing `ptr`, switching on `enum`/`union`/`opt` tag, indexing) | Deterministic trap (instrumented checks on `Bool > 1`, tagged `opt` presence `> 1`, full-width `opt(.null_pointer_niche) == 0xAAAA_AAAA`, exhaustive `match` `.trap` fallthrough, and null/aligned/OOB `ptr` deref). | **Undefined Behavior**. |
| Violating pointer alignment, nullness, liveness, or non-null niche validity | Deterministic trap on null (`ptr == 0`) and misalignment (`(ptr & (align - 1)) != 0`) for `load`/`store`/`load_bits`/`store_bits`; Wasm OOB trap for 32-bit `0xAAAA_AAAA` (narrow `/attr/bitSize < 32` pointers skip poison-value traps to avoid false-trapping valid addresses). | **Undefined Behavior**. |

### Value Construction, Defaults & Explicit Conversions

#### Struct & Union Construction (`T { ... }`, `.tag expr`)

- **Struct / newtype-struct construction (`T { .f₁ = e₁, ... }` and checked
  `{ .f₁ = e₁, ... }`):**
  - In explicit `T { ... }` construction, every field `.f` in `T` must be
    supplied explicitly, via a table splice `...tbl`, or by splicing
    `.../refl/defaults` (filling omitted fields that declare default expressions
    in `T`'s `DefaultsTable`). When an anonymous table `{ ... }` is checked
    (`⇐`) directly against an expected `struct` type `T`, omitted fields with
    defaults in `T`'s `DefaultsTable` are filled automatically.
  - Missing fields without defaults, unknown fields, and duplicate fields are
    compile errors.
- **Union construction:**
  - Explicit form `U { .variant = expr }` or `U { .unit_variant }` (exactly 1
    entry).
  - Shorthand form `.variant expr` when checked (`⇐`) against an expected
    `union` type.

#### Sequence & Tuple Construction

- `T [e₀, e₁, ...]` (or `[e₀, ...]` checked against `array N`, `vec N`,
  `ptr R slice`, or `variadic`) checks each element against the element type and
  enforces exact length matching for `array N` and `vec N`.
- `(e₀,)` (1-tuple) and `(e₀, e₁, ...)` (`n`-tuple) construct tuple values
  whose type is a `struct` with integer keys `0, 1, ...` (or check against a
  matching tuple struct type of the same arity).

#### Tier 1 — Implicit Lossless Coercions & Type Prefixing (`T expr`)

Tess uses a **3-tier conversion model**:
- **Tier 1 (Lossless):** Implicit via subtyping and peer resolution, or forced
  explicitly via type prefixing `T expr` (required for nominal `newtype`
  wrapping/unwrapping and structural struct/enum/union conversions).
- **Tier 2 (Fallible / Lossy Semantic Value Conversion):**
  `/refl/convert [T] expr` (trapping in `.safe` mode on
  out-of-range/NaN/invalid-discriminant) and `/refl/convertChecked [T] expr`
  (unwinding `/ctrl/Reject`).
- **Tier 3 (Bit Reinterpretation & Low-Level Intrinsics):**
  `/refl/bitCast [T] expr` and explicit wrapping/saturating `/instr/*` ops.

**Implicit Tier 1 subtyping (`Src <: Dst`):**
- **Portable lossless numeric widening:**
  - `U8 <: U16 <: U32 <: USize <: U64 <: U128 <: U256` and
    `I8 <: I16 <: I32 <: ISize <: I64 <: I128 <: I256`
  - `U_w <: I_k` when `w < k` (including `U8/U16 <: ISize` and
    `USize <: I128/I256`)
  - **`USize` / `ISize` portability:** `USize <: U32` and `ISize <: I32` are
    **disallowed implicitly even on 32-bit targets (`wasm32`)**, and
    `U64 <: USize` / `I64 <: ISize` are disallowed implicitly even on 64-bit
    targets, so cross-target code always narrows explicitly via `/refl/convert`.
  - `range_int → bit_int` when the interval fits; `range_float → bit_float`;
    `F16 <: F32 <: F64 <: F128`.
- **Lossless enum widening:** `enum → bit_int` when the backing/tag type
  losslessly widens to `bit_int`.
- **Same-region pointer decay:** `ptr R (array N E) <: ptr R (slice E)`,
  `ptr R (array N E) <: ptr R (buffer E)` (when no writable sentinel invariant
  is violated), `ptr R T <: ptr R Opaque`, and single-level composition with
  `A <: opt B` (e.g. `sl.ptr` passes directly to `opt ptr 'C T`). Single-element
  `ptr R E` and `ptr R (buffer E)` are not implicitly interchangeable.
- **Nominal `newtype` safety:** `newtype` wrapping and unwrapping are **never**
  implicit; they always require explicit `T expr`.

Explicit Tier 1 prefixing `T expr` is validated statically by
`canConvert(Src, Dst)` and supports every implicit Tier 1 subtyping coercion
(including `null → opt B`, `A → opt B`, `opt A → opt B`,
`.variant → enum`/`union`, `undefined → T`, `Never → T`, and function-pointer
coercions) plus:
1. **Identity & Unification:** `Src ≡ Dst`.
2. **Newtypes (including recursive `Fix(Newtype)`):** wrapping/unwrapping across
   arbitrary newtype layers.
3. **Structural Struct / Enum / Union Conversions:** identical key sets with
   field/variant-wise `canConvert`.
4. **Explicit pointer attribute conversions** within the same region (without
   fabricating sentinels).

#### Tier 2 — Fallible / Lossy Value Conversions (`/refl/convert` & `/refl/convertChecked`)

`/refl/convert [DstType] expr` and `/refl/convertChecked [DstType] expr` (both
supporting 1-argument bidirectional inference when `DstType` is known from
context) perform checked semantic value conversions validated by
`canValueConvert(Src, Dst)`:
- **Integer ↔ Integer** (narrowing, sign changes, `USize → U32`, `U64 → USize`):
  traps in `.safe` mode (`convert`) or unwinds `/ctrl/Reject` (`convertChecked`)
  if the runtime value does not fit in `DstType`.
- **Integer → Float:** IEEE-754 round-to-nearest-even.
- **Float → Integer:** truncation toward zero; traps in `.safe` mode (`convert`)
  or unwinds `/ctrl/Reject` (`convertChecked`) on `NaN`, `±Inf`, or out-of-range
  values.
- **Float → Float narrowing** (`F64 → F32 → F16`): IEEE-754 rounding.
- **Integer → Closed Enum:** validates that the runtime integer matches a
  defined variant discriminant of `DstType`; traps in `.safe` mode (`convert`)
  or unwinds `/ctrl/Reject` (`convertChecked`) on invalid discriminants.
- **Vector lane-wise conversions** (`vec N S → vec N D`).

#### Tier 3 — Bit Reinterpretation, `/unsafe/Transmute` & Low-Level Intrinsics

- **`/unsafe/Transmute` capability effect:** A zero-cost phantom capability
  effect (erased before Runtime MIR; **not** included in `/ctrl/BuiltinEffects`)
  required by operations that cross type, memory, or validity invariants:
  - Invariant-crossing `/refl/bitCast` (non-numeric casts, pointer casts, casts
    into `Bool`/closed `enum`/tagged `union`/tagged `opt`/aligned `ptr`; pure
    equal-width `bit_int`/`bit_float`/numeric-`vec` bitcasts remain pure).
  - Reading, writing, or taking field addresses of **untagged** `union` variants
    at runtime (`u.v`, `u.v <- val`, `@u.v`, `/refl/field`, `/refl/fieldPtr`).
  - Unchecked `buffer` pointer indexing (`buf[i]`) and slicing
    (`buf[lo ..< hi]`).
  Propagate via `with [/unsafe/Transmute]` or discharge at verified unsafe
  boundaries with `/unsafe/eraseAction`.
- `/refl/bitCast [T] expr`: zero-cost bit-pattern reinterpretation between two
  concrete runtime types with identical `bitSizeOf` (compile error on size
  mismatch; emits `/unsafe/Transmute` whenever invariants could be crossed).
- `/instr/castWrap T expr`: explicit two's-complement truncating/wrapping
  integer cast (pure, never traps).
- `/instr/castSat T expr` / `/instr/floatToIntSat T expr`: saturating integer
  casts clamping to `[MIN_T, MAX_T]` (pure).
- `/instr/castChecked`, `/instr/intToFloat`, `/instr/floatToInt`,
  `/instr/floatToIntChecked`: low-level explicit-type intrinsics.

### Algebraic Effects, Handlers & Unified `defer`

#### Effect Classes & Continuation Styles

Tess models effects as first-class `Interface`s with `kind = .effect`
(expression-only `effect` definitions bound with `=`, mirroring `interface`,
e.g., `Counter = effect. ...`, `State = effect (T: Type). ...`, or
`Ask = effect T. ...`), tracked in unordered row-polymorphic `Row`s
(`with [...]`):

1. **Zero-cost capability / phantom effects:**
   - `/mem/Read R`, `/mem/Write R`, `/mem/EndRegion R`, `/host/Interop`.
   - Statically tracked and checked in `Row`s; completely erased before runtime
     with zero overhead.
2. **Non-resumptive (abort / exception) effects (`-> Never`):**
   - `/ctrl/Unwind E` (including `Reject = /ctrl/Unwind ()` and
     `Error = /ctrl/Unwind /ctrl/Error`), plus user-defined `effect` operations
     whose (instantiated) return type is `Never` (e.g.,
     `fail : fun code: I32 -> Never`, or a parameterized
     `Gen = effect (R: Type). op : fun -> R` instantiated as `Gen Never`).
   - Invoked directly as calls (`Fail.fail code`) or via `unwind`.
   - Handled in `where` arms without a continuation
     (`Fail.fail code => fallback`, `Fail.fail => handler_fn`, returning
     `result_ty`).
   - Lowered directly to WebAssembly Exception Handling (`tag`, `try_table`,
     `throw`, `throw_ref`) with zero continuation allocation.
3. **Tail-resumptive effects (direct-style, Koka `fun`):**
   - User-defined `effect` operations declared as ordinary functions whose
     (instantiated) return type is non-`Never` (e.g., `get : fun -> T`,
     `put : fun v: T -> ()`).
   - Invoked directly as ordinary calls (`(State I32).get ()`,
     `(State I32).put x`).
   - Handled in `where` arms without a continuation
     (`(State I32).get () => cur`, returning the operation's `Reply` type
     directly to the caller). Handler arms execute in the enclosing effect
     context (not under sibling arms of the same `where`).
   - Lowered via a **thread-local effect-indexed linked-list handler stack**
     (`MirGlobal` with `.ev_slot = k`, lowered to TLS evidence heads via
     `tess_rt_ev_heads_ptr` / `.tbss` on Native SSA, `TESS_RT_TLS void* tess_ev_heads[N]` on C11, and scalar
     mutable `i32` Wasm globals on Wasm32) with **zero hidden evidence parameters**
     and **zero stack switching or continuation allocation**. Each `where` block
     pushes a stack-allocated `EvNode { prev, cl }` onto `tess_ev_heads[k]` and
     restores `prev` on normal exit, early `return`/`break`/`continue` (via
     `defer_stack`), and unwind (via `catch_all_ref`, elided by `eh_opt` when
     non-throwing). Handler arms that perform outer tail-resumptive effects
     capture the enclosing head pointer (`ptr U8`) and temporarily swap it
     around their body; Stratum 4 fibers snapshot and swap `tess_ev_heads`
     automatically across context switches (`tess_cont_step` on native,
     continuation slab bottom on WasmFX). Because every call preserves
     `tess_ev_heads`, `mem_opt` forwards and CSEs `ev_slot` loads across calls
     and preserves closure devirtualization through inlining.
   - **Boundary effects (`effect [/attr/abi "ns.cap"].`):** An `effect` header may
     carry an optional attribute row containing `/attr/abi "ns.cap"` (non-empty
     compile-time string). Boundary effects are restricted to tail-resumptive
     operations (forbidding `/ctrl/Cont` and `-> Never` abort ops) whose
     specialized runtime parameter and return types are FFI-safe (scalars,
     `enum`, `struct`, `union`, `array`, `vec`, `opt` of FFI-safe, `ptr R T`,
     `ptr R slice T`, `ptr R buffer T`, `ptr R Opaque`; rejecting `Place`,
     runtime closures, `Interface`, `Effect`, and `/ctrl/Cont`). Op-level
     compile-time parameters must have kind `Region` (`$R`). On `wasm32`,
     `public` exports may leave `[/attr/abi ...]` effects uncaught in their
     `with [...]` row (unannotated uncaught effects on `public` Wasm exports
     remain compile errors): MIR lowering synthesizes external imports
     `(module = "ns.cap", symbol = op)` (or `op$memN` for non-default memory
     `N`), binds evidence slots at export entry trampolines when unset (preserving
     any enclosing local `where` handler and restoring on return/unwind), records
     `MirCapability` metadata in `.tess-abi.json` Schema v2 (`"capabilities"`
     and standardized `"lifecycle"` `{ on_load, on_unload, on_reload,
     export_state, import_state, on_init }`), and embeds the minified manifest in
     a `tess.abi` WebAssembly custom section (`EmitOptions.embed_abi_section =
     true`, readable via pure-Tess `readCustomSection`). On native targets
     (`native`/`c`), `/attr/abi` is metadata-only so ordinary `where` handlers run
     with zero overhead.
   - **Host `EnvBuilder`, capability policies & generic Hook Chains (`/ext/*`,
     `/tess/embed`, `tess/host/js/tess-runtime.mjs`):**
     - Freestanding `/ext` parses Schema v1/v2 `AbiManifest R` from embedded
       `tess.abi` custom sections or sidecar JSON, validates capability/memory
       policies (`CapPolicy`: `.allow`, `.deny`, `.mock`, `.attenuate`) and
       composite `layout_hash` expectations into `ValidationReport R`, and
       provides deterministic `HookRegistry R` / `HookPoint In Out` chains
       (`before` forward → nested `around` → `base` → `after` forward) ordered
       by `(dep_rank, priority, reg_seq)` with owner-scoped `removeOwner`.
     - Re-entrant cross-Wasm `around` chains use the built-in
       `HookNext = effect [/attr/abi "tess.hook"].` (`next : fun chain_token: U32,
       in_bytes: ptr $R slice U8, out_buf: ptr R slice U8 -> U32 with [/mem/ReadWrite R]`)
       and the `/ext/callNext Out chain_token input` helper.
     - Both native Wasmtime (`EnvBuilder R`, `WasmMarshal`, `WasmGuest R`,
       `HookHostBridge` in `/tess/embed`) and browser/Node.js
       (`EnvBuilder`, `HookRegistry`, `TessHostInstance` in
       `tess/host/js/tess-runtime.mjs`) validate manifests, enforce policies
       (including auto-generated zero-returning stubs for `.mock` capabilities
       and read-only memory attenuation), wire re-entrant `"tess.hook"/"next"`
       chains, and execute atomic reloads (`export_state` → `on_unload` →
       owner hook cleanup → swap → `import_state` → `on_reload` / `on_load` /
       compat `on_init`).
4. **One-shot (affine) delimited resumptive effects (`/ctrl/Cont`, Koka
   `ctl`):**
   - User-defined `effect` operations declared with a trailing continuation
     parameter `/ctrl/Cont Reply $R -> R` (e.g.,
     `emit : fun v: T, k: /ctrl/Cont Bool $R -> R`, where `$R : Type` is a
     fresh return-type parameter not occurring in other parameters, `Reply`, or
     the effect row; forbidden both when `Reply` is `Never` and when a
     parameterized effect instantiates `Reply` to `Never`).
   - Invoked directly like ordinary effect calls (`(/ctrl/Yield I32).emit v`,
     passing only the non-continuation arguments and receiving `Reply`), or
     referenced standalone as a first-class effectful function
     (`f = (/ctrl/Yield I32).emit`).
   - Handled in `where` arms receiving a directly callable one-shot
     deep-handler continuation `k : /ctrl/Cont Reply Result` (unannotated in
     inline arms `Eff.op arg k => expr`, `Eff.op (a, b) k => expr`,
     `Eff.op (arg, k) => expr`, or lambda/named handlers
     `Eff.op => fun arg, k. expr` / `Eff.op => myHandler`).
   - Continuations (`/ctrl/Cont Reply Result`) are statically verified
     **one-shot (affine)** and non-escaping: a handler or continuation-taking
     function may invoke `k` **at most once** along every control-flow path
     (mutually exclusive `if`/`match` branches and loop `else` clauses allowed;
     sequential double-call, loop body/condition/until invocation, body +
     `/ctrl/Return` or body + `defer` double-use, closure capture, nested
     tail-resumptive/multi-shot arms, returning `Cont`, storing `Cont` in
     memory/aggregates/pointers/optionals, and aliasing/escape are compile
     errors).
   - Lowered directly to **WebAssembly Stack Switching / WasmFX** (`cont`,
     `cont.new`, `cont.bind`, `suspend`, `resume`, and `resume_throw` with an
     internal abort tag on abandoned continuations so `defer` blocks unwind
     while bypassing user `catch` blocks). Each active continuation
     executes on its own disjoint shadow-stack slab (allocated from a dedicated
     pool on entry and freed on every normal, unwinding, or non-local exit), and
     continuation results are written via the handler environment slot so
     arbitrarily large aggregates (`indirect_mem`) require no WasmFX `sret`.
   - **Static payload ceiling (`<= 256` bytes):** Across all targets, `/ctrl/Unwind E`
     payloads, non-resumptive abort effect payloads, and resumptive `/ctrl/Cont`
     suspend payloads, reply values, continuation results, and bound frame
     arguments are statically limited to `<= 256` bytes (compile error if
     exceeded; pass larger payloads by pointer).
   - Effect type arguments are normalized before handler completeness checks,
     effect discharge, and runtime operation identity hashing (so aliases like
     `T = I32` match `(State T)` with `(State I32)`).

#### Strict Effect Checking

A function body's inferred effect row `ε_body` (after discharging its own
frame-local `Frame#N` read/write effects) must be **subsumed** by its declared
`with [...]` row `ε_decl` (`checkRowSubsumes(ε_decl, ε_body)`). Undeclared
escaping effects are a compile error.

#### `where` Blocks, `catch` Sugar & `/unsafe/eraseAction`

A `where` expression evaluates `body` under a handler table, producing
`Block(body, escaping_effects, handlers, result_ty)`:

- **Supported handler arms:**
  - **Specific effect arm:** `Eff => handler` (value matching `result_ty` or
    function taking payload `E` and returning `result_ty`).
  - **Wildcard effect arm:** `/ctrl/Unwind _ => fallback` catches and
    discharges all `/ctrl/Unwind ...` effects from `body` (valid for 0, 1, or
    multiple distinct unwind payload types; never swallows internal
    continuation-abort or non-local control-flow tags).
  - **Payload-binding arm:** `/ctrl/Unwind u => expr` binds the unwound
    payload `u` (shadowing outer non-`Type` value bindings; if an outer binding
    named `u` has type `Type`, it is interpreted as catching that type `u`
    rather than binding a variable, so use explicit `/ctrl/Unwind E => fun u. ...`
    when shadowing a type name) and discharges the matching unwind effect;
    requires `body` to emit **exactly one** distinct `/ctrl/Unwind E` payload
    type (0 or 2+ distinct unwind payload types are compile errors; use
    `/ctrl/Unwind _` or explicit `/ctrl/Unwind E => fun u. ...` arms instead).
  - **Return arm:** `/ctrl/Return o => expr` intercepts normal completion of
    `body` (transforming the block's result type, shadowing outer value
    bindings). Executes **outside** the `where` block's exception/abort handler
    scope so unwinds raised by `/ctrl/Return` propagate outward rather than
    being caught by sibling `/ctrl/Unwind` or abort arms.
  - **Control flow (`return`, `break`, `continue`):**
    - Inside a `where` **body**, `return` targets the enclosing function (or
      enclosing `where` handler arm), unwinding any active/abandoned
      continuation's `defer` and `unwind defer` cleanups and enclosing `defer` /
      `return defer` cleanups in exact LIFO order without triggering user
      `catch` arms.
    - Inside a `where` **handler arm** (tail-resumptive, abort, `/ctrl/Unwind`,
      `/ctrl/Return`, or resumptive), `return` is **arm-local**: it exits that
      handler arm with its arm result (`Reply` for tail-resumptive arms, or the
      `where` block's `result_ty` for abort/unwind/return/resumptive arms),
      running arm-local `defer` / `return defer` cleanups (and aborting an
      unused one-shot continuation in resumptive arms) without returning from
      the enclosing function. Unwinds raised inside a tail-resumptive arm bypass
      sibling abort/`/ctrl/Unwind` arms of the same `where` block and propagate
      to enclosing handlers.
    - `break` and `continue` targeting an enclosing loop or labeled region scope
      (`:'Foo`) are supported uniformly inside both `where` bodies and handler
      arms, unwinding any abandoned continuation's `defer` and `unwind defer`
      cleanups and exited scope `defer`s in LIFO order without triggering user
      `catch` arms.
  - **User effect operation arms (completeness-checked across all operations of
    the handled effect):**
    - *Non-resumptive (`-> Never`):* `Eff.op arg => fallback` (or
      `Eff.op => fun arg. fallback` / `Eff.op => handler_fn`) returns
      `result_ty`.
    - *Tail-resumptive:* `Eff.op arg => reply_expr` (or
      `Eff.op => fun arg. reply_expr` / `Eff.op => handler_fn`) returns the
      operation's `Reply` type directly without capturing a continuation.
    - *Resumptive (`/ctrl/Cont`, one-shot):* `Eff.op arg k => expr` (or
      `Eff.op () k => expr` / `Eff.op (a, b) k => expr` /
      `Eff.op (arg, k) => expr` / `Eff.op => fun arg, k. expr` /
      `Eff.op => handler_fn`) invokes directly callable deep-handler
      continuation `k reply` (`k : /ctrl/Cont Reply Result`) at most once.
      Nested resumptive handlers preserve distinct outer continuation bindings
      by variable identity.
  - **Instance arm:** `instance Iface T. ...` locally installs an interface
    instance for `body` (evaluated in a fresh lexical scope before `body`,
    rejecting same-scope conflicts).
  - **Bare handler, runner, partial-call & instance value arms:** A bare
    expression without `=>` in `where` is resolved top-to-bottom
    (outermost-to-innermost, preserving relative order with contiguous runs of
    inline `=>`/`instance` arms):
    - *`Instance` value:* `my_inst` or `/ops/Eq.derive T` activates the instance
      in the `where` scope.
    - *Handler value with `.run`:* Any value, `ptr`, or `Place` whose type
      defines `run` taking `(self, body: fun -> $O with [...])` (e.g.
      `/c/c_allocator`, `/mem/systemAllocator 'C`, `/time/host_clock`,
      `/fs/hostFsRead 'C`, `FixedClock.init ns`, `arena`, `@step_clock`) wraps
      the inner scope as `h.run (fun. inner)`.
    - *Runner function or partial runner/method call:* Any function taking a
      single zero-argument thunk (e.g. `/thread/onMainThread`) or a partial
      function/method call missing its trailing zero-argument thunk (e.g.
      `stream.runOut 'Log`, `renderer.runTextShaper`, `ui_ctx.runFrame @inp`,
      `withStyleSheet sheet`) wraps the inner scope as `f args... (fun. inner)`.
    - Because handler and runner arms desugar via closure application, `return`
      inside the wrapped body exits the handler closure (returning through the
      wrapper) and `break`/`continue` to outer loops cannot cross it.
- **Discarded statement position & `-> ()` block-tail discard:** In statement-discard position (non-last statements of a block, and bodies of `when`/`unless`/`while`/`loop`/`defer`), `if`/`else if`/`else` and `match` elaborate each branch independently without requiring a common peer type, producing `()` (or `Never` if all branches diverge). In `-> ()` function/closure tails, calls (including `using`-desugared calls, which pre-unify an identity-returning callback's `$O` meta with `()`), `if`/`else`, `match`, `block`, `label`, `where`, `catch`, and `orelse` discard non-unit runtime results (excluding affine `/ctrl/Cont` and comptime-only types), while bare literals, variables, `return expr`, `: ()` annotations, and `()` parameters remain strictly checked against `()`.
- **`using` statement flattening (CPS desugaring):** Inside any statement block
  (`do`, `fun`, `if`/`else`, `when`/`unless`, `while`, `loop`, `defer`, or
  trailing-dot `lhs.`), `using call` desugars the remainder of the enclosing
  block into `call (fun. rest...)`, and `using a, b = call` (with optional type
  annotations) desugars into `call (fun a, b. rest...)`. `using` must be
  followed by at least one statement in the same block and is rejected outside
  statement blocks. Because it desugars to a `fun` closure, `return` exits that
  closure and `break`/`continue` cannot cross it.
- **Effect discharge (`dischargeContext`):**
  `ε_escaping = (ε_body \ ε_handled) ∪ ε_handlers`
- **`catch` sugar:** `expr catch fallback` is equivalent to
  `do expr where /ctrl/Unwind _ => fallback`, discharging all `Unwind`/`Reject`
  effects from `expr` and joining result types via `peer(T_expr, T_fallback)`.
- **`/unsafe/eraseAction`:** `/unsafe/eraseAction expr` suppresses static effect
  propagation for `expr` (returning `effects = []`) for trusted low-level
  FFI/vmem boundaries.

#### Unified `defer` (Scope-Exit `where`)

`defer` is sugar over scope-exit effect handling (`Block` wrapping the remainder
of the enclosing lexical block):

| Surface Form | Internal Handler Key | Executes On |
|---|---|---|
| `defer <block>` | `'DeferAll` | **All** scope exits: normal fallthrough, `break`, `continue`, `return`, `unwind`, and abandoned one-shot continuations. |
| `return defer <block>` | `'DeferReturn` | `return` exits only. |
| `unwind defer <block>` | `'DeferUnwind` | Any `unwind` exit (or abandoned continuation abort). |
| `unwind <ErrType> defer <block>` | `'DeferUnwind(/ctrl/Unwind ErrType)` | Unwind exits matching `ErrType`. |

- **LIFO order:** Multiple `defer` statements in a block nest outside-in around
  the remaining statements, so cleanup thunks execute in reverse declaration
  order.
- **Interaction with control flow & resumptive continuations:** Suspending
  across a resumptive effect call that later resumes does **not** run `defer`
  blocks; `defer` and `unwind defer` run only when the scope actually exits
  (including if a handler drops a one-shot continuation without calling `k`,
  which unwinds/aborts the suspended frame). Non-local `return`, `break`, and
  `continue` escaping a `defer` body, as well as uncaught `/ctrl/Unwind`, abort
  effects, and resumptive (`/ctrl/Cont`) effects escaping a `defer` body, are
  **statically rejected** at compile time (tail-resumptive effects, memory
  effects, and locally caught unwinds remain permitted).
- **Effects:** Effects performed by cleanup blocks propagate into the enclosing
  scope's effect row.

### Control Flow, `select` & Pattern Matching

#### Conditionals & Branchless `select`

- **`if cond. then_expr else else_expr`:** `cond` checks as `Bool`; result type
  is `peer(T_then, T_else)` (or expected type); effects are
  `ε_cond ∪ ε_then ∪ ε_else`.
- **`when cond. body` / `unless cond. body`:** Single-branch guarded execution
  returning `()`. Supports pattern-binding guards such as
  `when expr is (val xs). body`.
- **`a and b` / `a or b` / `not a`:** On `Bool` (when not locally overridden via
  `/ops/And`/`/ops/Or`), `and`/`or` lower to short-circuiting `Branch` (folding
  at compile time if `a` is constant). On `vec N Bool`, they operate lane-wise
  (matching SIMD comparisons returning `vec N Bool`). Custom types and generic
  witnesses dispatch through `/ops/And` (`land`), `/ops/Or` (`lor`), and
  `/ops/Not` (`lnot`).
- **`select cond a b` (branchless / SIMD select):**
  - Evaluates `cond`, `a`, and `b` eagerly (left-to-right); effects are
    `ε_cond ∪ ε_a ∪ ε_b`. Because both operands execute unconditionally,
    `select` does **not** perform path-sensitive refinement.
  - **Scalar form:** `cond : Bool`, `a : T`, `b : T` (joined via `peer`) →
    returns `a` if `cond` else `b` (type `T`), lowering to Wasm `select` /
    SPIR-V `OpSelect`.
  - **SIMD vector form:** `cond : vec N Bool`, `a : vec N T`, `b : vec N T` →
    lane-wise selection returning `vec N T` (`result[i] = a[i]` if `cond[i]`
    else `b[i]`), lowering to SIMD bitselect / SPIR-V `OpSelect`.
- **Path-sensitive dependent & range refinement:**
  - Across every lazy conditional evaluation point (`if`, `when`/`unless`
    including block fallthrough after a diverging `Never` guard or
    one-arm-diverging `if`, `match`, short-circuit `and`/`or`, comma
    condition chains, `while` body + `else`, and `loop ... until` `else`),
    Tess extracts value/equality facts (`b`, `not cond`, `x == lit`, `x != lit`,
    `x is pat`, concrete `match` patterns, and complementary `Bool` catch-all
    arms) and `range_int` comparison bounds (`<`, `<=`, `>`, `>=` in either
    operand order) strictly for **immutable** variables (never mutable `Place`s).
  - Within each refined scope, Tess substitutes active facts and normalizes via
    NbE into the expected branch type, the enclosing `return` type, and any
    in-scope bindings whose types depend on the refined variable, enabling
    dependent return/parameter types (e.g. `fun erase b: Bool -> (if b. I32 else Bool)`,
    `match k. .int => ...`, and dependent GATs). During MIR lowering,
    compile-time-known branches, matches, `pat_branch` chains, `while false`,
    and dead code following folded diverging guards are folded away before
    lowering unreachable arms.

#### Loops & Region-Labeled Control Flow

| Form | Semantics & Result Type |
|---|---|
| `:'Foo <expr>` | Introduces a fresh scoped `Region` `'Foo` ([Regions, Aliasing & Scoped Lifetimes](#regions-aliasing--scoped-lifetimes)) and labels `<expr>` (a `do` block, `while`, `loop`, `if`, `match`, etc.) for early exit via `break :'Foo [val]` (and `continue :'Foo` when `<expr>` is a loop). |
| `while cond. body [else else_expr]` | Pre-tested loop while `cond : Bool` holds. |
| `while x in iter. body [else else_expr]` | Iterates `x` over `array`, `ptr R array`, `vec`, `Range`, or `ptr R slice` (adding `/mem/Read R` for pointers/slices); supports comma-separated guard conditions (`while x in iter, cond.`). Prefix with `erase` (`erase while ...`) for compile-time loop unrolling over `Pack`/comptime ranges. |
| `loop body [until cond] [else else_expr]` | Post-tested loop; if no `until` and no `break`, result type is `Never`. |

- **Unified region labels (`:'Foo <expr>`):**
  - Prefixing a loop (`:'Outer while cond. ...`, `:'Outer loop ...`) or a
    block/expression (`:'Tmp do ...`) with `:'Foo` (no space between `:` and
    `'Foo`) binds `'Foo` as both a fresh `Region` skolem (so `local` allocations
    inside live in `'Foo` and cannot escape) and a jump target.
  - In `break :<reg> [expr]` and `continue :<reg>`, `<reg>` is evaluated at
    compile time as a `Region` expression (typically `:'Foo`, or an alias `:R`
    where `R = 'Foo`) and matched against enclosing region-labeled scopes.
- **`break [:<reg>] [expr]`:**
  - Without a label: exits the innermost enclosing **loop** (skipping any
    enclosing non-loop `:'Foo do ...` scopes).
  - With a label `:<reg>`: exits the matching enclosing labeled loop or labeled
    block (`:'Foo do ...`).
  - Constrains `expr` (default `()`) into the target's `break_ty` (rejecting any
    value whose type mentions an exited scoped region via `SkolemEscape`),
    executes all active `DeferAll` cleanup blocks inside the exited scopes in
    LIFO order, and has expression type `Never`.
- **`continue [:<reg>]`:**
  - Jumps to the next iteration of the innermost enclosing loop (or the labeled
    enclosing loop matching `<reg>`), executing active `DeferAll` cleanups in
    LIFO order; inside `loop body until cond`, `continue` jumps to the
    `until cond` post-condition check (like C/Java `do ... while`); expression
    type is `Never`. Targeting a non-loop labeled block with `continue` is a
    compile error.
  - Function/closure boundaries (`fun`, `patt`) clear the enclosing loop/label
    stack; `break` and `continue` cannot cross closure boundaries.
- **Result typing:**
  - **Labeled non-loop expression (`:'Foo do ...`):** If no `break :'Foo`
    occurs, equals the body's type; if `break :'Foo expr` occurs, equals
    `break_ty` when the body diverges (`Never`), or `peer(break_ty, T_body)` (or
    the expected type in checking mode) otherwise.
  - **Loops with `else`:** `peer(break_ty, T_else)` if any `break` occurred,
    else `T_else`.
  - **Loops without `else` on `while` / `while in`:** if `break expr` occurred
    with non-`()` type `T`, result type is `opt T` (`null` on normal
    exhaustion); otherwise `()`.
  - **Loops without `else` on `loop`:** `break_ty` if `break` occurred, `()` if
    `until` present, `Never` if neither.

#### Diverging Expressions & Optional Unwrapping

- **`return [expr]`:** Valid inside a function body or `where` handler arm;
  checks `expr` (default `()`) against the innermost enclosing function's or
  `where` arm's return type (exiting that function or handler arm locally,
  running active `defer` / `return defer` cleanups in LIFO order); expression
  type is `Never`.
- **`unwind [payload]`:** Aborts with `/ctrl/Unwind T_payload` (default `()` →
  `Reject`), adding that effect; expression type is `Never`.
- **`trap` / `unreachable`:** Type `Never` (see
  [`undefined`, `unreachable`, `trap` & Memory Validity](#undefined-unreachable-trap--memory-validity)
  for runtime/UB semantics).
- **`expr.?`:** Postfix optional unwrap. Unwraps `expr : opt T` to `T`, adding
  `Reject` (`/ctrl/Unwind ()`). Unwinds `Reject` at runtime if `expr` is `null`.
  (`val expr` explicitly wraps `expr : T` into `opt T`; `val pat` destructures
  an optional in patterns.)
- **`expr orelse fallback`:** Lazy optional fallback (`prec_action = 15`). If
  `expr : opt T` is present, yields its unwrapped value without evaluating
  `fallback`; if `null`, evaluates `fallback` (which may be a value joined via
  `peer(T, T_fallback)` or a diverging control-flow expression such as
  `return`, `break`, `continue`, `unwind`, or `unreachable`).

#### Pattern Matching (`match`, `is`, `patt`)

- **`expr is pat`:** Returns `Bool` testing whether `expr` matches `pat`.
- **Condition-bound `is` & `and` chains:** In `if`, `when`, `while`, and
  standalone `and` expressions, pattern bindings introduced by `expr is pat`
  thread left-to-right across `and` chains
  (`if a is val x and b is val y and x == y. ...`,
  `while cur is val v and v > 0. ...`, `ok = a is val x and x > 0`).
  Duplicate binding names across the chain are rejected. Bindings do **not**
  leak into `or`, `not`, `unless`, or `else` branches.
- **`match scrutinee. pat₁ => body₁ ...`:** Evaluates arms top-to-bottom,
  binding matched variables in the winning arm's scope. Result type checks
  against expected type or joins across arms via `peer`. Matching on an untagged
  `union` is rejected unless the scrutinee value is compile-time known.
- **Supported patterns:**
  - Wildcard `_` (irrefutable, no bindings) and variable binding `x`
    (irrefutable, binds `x : T_scrutinee`),
  - Unit `()` and tuple destructuring `(p₀, p₁, ...)` (rejecting duplicate
    binding names),
  - Boolean literals `true`, `false`,
  - Optional patterns `null` and `val inner_pat`,
  - Enumerants `.tag` (validated against `enum`/tagged `union` keys; rejected on
    non-enum/non-union types),
  - Union variant patterns `.tag inner_pat` (extracting variant payload),
  - Integer literals (including negated `-1`), codepoint literals,
  - String literals `"..."` matching byte slices `ptr R (slice [attrs] U8)`
    (adding `/mem/Read R`), pointers to byte arrays
    `ptr R (array N [attrs] U8)` (adding `/mem/Read R`), and fixed byte arrays
    `array N [attrs] U8` (including sentinel-terminated variants),
  - Symbol literals `'Bar` requiring `Symbol` or `Region` scrutinees (evaluated
    at compile time),
  - Struct destructuring `{ .f₁ = p₁, ... }` (rejecting duplicate binding
    names),
  - Or-patterns `p₁ | p₂` (both alternatives must bind identical variable names
    with compatible types).
- **Mandatory Exhaustiveness Checking (Maranget-style recursive):** Every
  `match` must be statically exhaustive across nested patterns:
  - `Never`: vacuously exhaustive.
  - `()`: satisfied by `()` or wildcard.
  - `Bool`: must cover both `true` and `false`.
  - `opt T`: must cover `null` and recursively cover `T` under `val`.
  - Closed `enum` / tagged `union`: must cover every concrete variant key (and
    recursively each union variant's payload type). Open tables with `...`
    splices require a wildcard `_`.
  - Closed `struct` / tuple: single product constructor checked recursively
    across field columns (e.g., `{ .b = true }` and `{ .b = false }` exhaust
    `struct { .x: I32, .b: Bool }`).
  - Finite concrete `range_int(lo, hi)` (small bounded intervals): exhaustive
    when every integer in `[lo, hi]` is covered by literal arms.
  - All other types (integers, strings, symbols, regions, open/generic types):
    require a wildcard `_` or binding arm.
- **First-class patterns (`patt`):** Pattern extractor functions of surface type
  `patt In -> Out [with [Effects]]` (or polymorphic `fun ... -> patt In -> Out`):
  - `Effects` tracks all **non-`Reject`** effects; match failure (`opt Out`
    return or `/ctrl/Reject` unwind) is always discharged by `match`/`is`.
    Unannotated `patt In -> Out` defaults to `with []`, and explicit
    `/ctrl/Reject` in a `patt` type's `with [...]` is normalized away.
  - Subtyping is contravariant in `In` and covariant in `Out` and `Effects`.
  - Comptime-closed `patt`s (including recursive `Fix` extractors) specialize
    directly at compile time with zero closure overhead. Note that `patt` types
    are comptime-only, so parameterized pattern factories
    (`fun d: I32 -> patt I32 -> I32`) promote their parameters to `.compilation`
    stage. Local `patt`s may also capture outer runtime variables (by value for
    immutable bindings, by stack-slot pointer for mutable `local`s) and be used
    directly or passed to higher-order `fun (p: patt ...)` parameters as
    non-escaping stack-allocated closures
    ([Non-Escaping Stack-Allocated Closures](#non-escaping-stack-allocated-closures));
    they cannot escape their defining frame via return values, globals, or outer
    memory.

### Interfaces, Instances & Static Dispatch

#### First-Class Interfaces, Nominal Identity & Instances

Interfaces unify constraints/typeclasses (`.constraint`) and effects (`.effect`)
as pure first-class expressions bound with `=` (deriving their debug name from
the binding site, with no separate named declaration syntax):
- **Interface definition
  (`interface [params...] [with [superinterfaces...]]. decls [with scope_items]`):**
  - Parameterless form (`Add = interface. ...`) always implicitly binds
    `Self : Type` (no kind inference).
  - Parameterized form (`Pair = interface A, B. ...`,
    `Pair = interface (A: Type, B: Type). ...`, `RegTag = interface Self: Region.`,
    or `Functor = interface F: (fun Type -> Type). ...`, supporting implicit
    `$K`/`infer K` params) elaborates all header parameters at
    `stage = .compilation` (`in_comptime = true`); explicit parameter
    annotations accept any compile-time kind or `Pi` type, and unannotated
    parameters default to `Type`.
  - Optional header `with [...]` declares **superinterface constraints** (e.g.,
    `Ord = interface with [/ops/Eq Self]. ...`). Defining an instance of a
    sub-interface statically verifies all superinterfaces resolve, and having a
    sub-interface constraint/witness in scope entails its superinterfaces.
  - Body entries declare required associated types, rows, compile-time metadata,
    **Generic Associated Types (GATs)** / associated compile-time constructors
    (`Out : Type`, `Rebind : fun Type -> Type`, `Ref : fun Region -> Type`,
    `ReadEffs : fun Region -> Row`, dependent `Bucket : fun (k: Key) -> Type`),
    and values/methods (`add : fun a: Self, b: Self -> Result with [...Effects]`),
    or defaults (`Result = Self`, `Effects : Row = []`,
    `Pair : fun Type -> Type = fun U: Type -> Type. (Elem, U)`, default methods
    calling required/other methods). Because Tess's parameterized types are
    ordinary NbE-reducing compile-time functions rather than rigid Haskell-style
    type constructors, `Self : Type` interfaces with associated types and GATs
    are the idiomatic pattern for container- and region-polymorphic abstractions
    (preserving first-order unification, Tier 2 `newtype` defaults, `impl`
    shorthand, and UFCS). All declarations bind symbolically via the interface's
    self-instance so instances can override defaults and abstract witnesses
    (`with [/ops/Add S]`, `with [Mappable C]`) keep projections like
    `(/ops/Add S).Result` and `(Mappable C).Rebind B` symbolic rather than
    collapsing them to defaults.
  - Optional trailing `with` scope holds unnamed default instances (attached to
    the interface itself) and/or named namespaced constants.
- **Nominal identity:** Every syntactic `interface` / `effect` expression
  carries a fresh generative ID (`sameIdentity` compares nominal ID plus
  instantiated signature so distinct definitions with identical bodies never
  collide, while applicative comptime factories `Make I32` vs `Make I64` remain
  distinct and `I` vs `I.withScope(...)` remain identical).
- **Instance definition
  (`instance [leading_params...] Iface Args... [with [prereqs...]]. defs`):**
  - First-class value expression (`x = instance ...`, `use instance ...`,
    `where instance ...`, or returned from comptime functions). Does not take a
    trailing `with` block.
  - Supports monomorphic (`instance /ops/Add I32. ...`), inline `$`
    parameterized (`instance Format (ptr $R slice U8). ...`,
    `instance Show (opt $T) with [Show T]. ...`,
    `instance Show (opt (T: impl Show)). ...`), and leading parameterized
    (`instance (T: Type) Show (opt T) with [Show T]. ...`) instances, as well as
    explicit or inferred implicit interface arguments.
  - **Order-independent associated metadata, GATs & completeness checking:**
    Associated compile-time metadata declarations (`Type`, `Row`, `Region`,
    `Attr`, `Symbol`, `Effect`, `Constraint`, `Pack`, `Table`, `Interface`,
    `Instance`, `Alignment`, `Layout`) and **Generic Associated Types (GATs)** /
    associated compile-time constructors (nested `Pi` types whose final return
    type is one of those pure metadata kinds, excluding runtime-backed handles
    such as `Place`, `Pattern`, and `Handler`), together with their interface
    defaults, are elaborated in **interface declaration order** in Pass 1 with
    dependent expected kinds instantiated against the interface arguments and
    earlier associated members, regardless of member order in the instance body.
    Pass 2 then checks every value/method definition against its signature with
    all Pass-1 associated metadata and GATs resolved, and Pass 3 fills omitted
    default methods or rejects missing declarations.

#### Orphan-Free Scoping & Three-Tier Resolution Priority

Tess prevents orphan conflicts by forbidding ambient global/module-exported
unnamed instances:
- **Ownership in `with` scopes:**
  - Unnamed default `instance` inside `interface I ... with` must implement `I`.
  - Unnamed default `instance` inside `newtype N ... with` must have `Self`/`N`
    as at least one direct top-level argument of the target interface
    application.
  - Named bindings (`alt = instance ...`) inside `with` scopes are ordinary
    namespaced constants with no ownership restriction.
- **Lexical activation (`use` and `where`) & statement rules:**
  - Named instances are ordinary first-class values (exportable from modules
    like any other binding) and take effect **only** when explicitly activated
    via `use` (block-local or module-private top-level) or `where`.
  - Top-level `use my_impl` activates `my_impl` across definitions in that
    module (order-independent) and is strictly **module-private**, never
    exported or leaked to importing modules.
  - Bare top-level expressions must have type `()` (rejecting bare top-level
    `instance` and other discarded top-level values), and non-final bare
    (discarded) `instance` statements inside `do` blocks are rejected.
    Single-statement `do use inst` stays strictly scoped to the `do` block.
- **Shadowing vs. ambiguity:** An inner lexical `use` or `where` instance
  shadows an outer one. Declaring or `use`-ing two conflicting instances
  for the same `Iface Args` at the **exact same** lexical scope level is a
  compile error.

Instance resolution searches strictly in three tiers:
1. **Lexical scope (innermost first):** Explicit `use` bindings (monomorphic or
   parameterized), enclosing `where` instance arms, in-scope `with [Iface ...]`
   / `(S: impl Iface)` constraint witnesses, and **superinterface entailment** from
   any active instance/witness. Parameterized instance prerequisites
   (`with [Show T]`) resolve recursively against all tiers including in-scope
   witnesses.
2. **Implementee `Newtype.scope`:** Default instances in the `with` block of the
   target `Newtype` (or `Fix(Newtype)`).
3. **Target `Interface.scope` & built-in primitive `/ops/*`:** Default instances
   in the `with` block of `Iface` itself, followed by on-demand built-in
   `/ops/*` instances for primitive types (`bit_int`, `bit_float`, `range_int`,
   `range_float`, `Bool`, `()`, `enum`, `enumerant`, `ptr`, `opt`, `vec`), which
   remain overridable locally via Tier 1 `use`/`where`.

#### Functional Constraints, Refined/Multi-Bound `impl` & Comptime Deriving

- **Associated-type equality & row subsumption constraints:** `with [...]` rows
  accept compile-time equality constraints (`(/ops/Add T).Result == T`,
  `constrain_eq`) and row subsumption constraints
  (`(/io/Format T).Effects <= [/mem/Read R]`, `constrain_sub_row`, reusing
  `<=` on `Row`s). Inside the constrained body, active equalities rewrite
  symbolic associated projections via NbE (`Tc.eq_facts`), and active
  subsumptions extend row-inclusion checks (`Tc.sub_row_facts`). At call sites
  and conditional instance instantiation, all functional constraints are
  verified against concrete or in-scope facts. All functional constraints are
  erased before MIR/codegen with zero runtime cost.
- **Compile-time `Bool` predicate constraints:** `with [...]` also accepts pure
  compile-time `Bool` expressions (`with [N > 0]`, `with [/math/isPowerOfTwo N]`).
  Active predicates are recorded for path-sensitive refinement inside the
  function body and must evaluate to `true` (or be entailed by an active
  predicate/range bound) at every call site.
- **Refined & multi-bound `impl`:** Inline `impl` parameter constraints support:
  - Associated refinement tables: `impl /ops/Add { .Result = Self }`
    and row subsumption `impl /io/Format { .Effects <= [/mem/Read R] }`
    (where `Self` binds the constrained type variable).
  - Multi-bound lists: `impl [/io/Format, /ops/Eq]` (each item may itself carry
    a refinement table).
- **Mapped constraint/effect rows (`/refl/mapRow`):**
  `/refl/mapRow pack (fun x. ...)` (`Op.map_row`) maps a compile-time `Pack`
  (such as `/refl/fields T` or `/refl/variants T`) into a flattened `Row` of
  constraints or effects, supporting pointwise subsumption
  (`map_row(P, F1) <= map_row(P, F2)` when `∀x. F1(x) <= F2(x)`).
- **Pure-Tess compile-time instance deriving:**
  - `newtype ... with` scopes accept both `use <expr>` and bare `<expr>`
    whenever `<expr>` evaluates at compile time to a concrete `.inst` value
    (checked for `Self` ownership and duplicates just like explicit `instance`
    blocks). During `newtype ... with` elaboration, `Self` is registered in
    `Tc.pending_newtypes` so `/refl/*` queries inspect its name and underlying
    representation.
  - Conditional 0-parameter instances inside parameterized newtypes (e.g.,
    `Pair = fun A, B -> Type. newtype ... with /ops/Eq.derive Self`) check
    `inst.context` at every resolution site.
  - Standard library derivers are ordinary pure-Tess compile-time functions:
    `/ops/Eq.derive` (`/ops/deriveEq`), `/ops/Ord.derive` (`/ops/deriveOrd`),
    `/hash/Hash.derive` (`/hash/deriveHash`), and `/io/Format.derive`
    (`/io/deriveFormat`), supporting structs, tagged unions, enums, newtypes,
    generic conditional deriving, and effect propagation.

#### Canonical `/ops/*` Operator Dispatch & Static Monomorphization

All overloadable operators dispatch through canonical arity-1 (`Self : Type`)
interfaces under `/ops/*` (with symmetric bidirectional operand checking when one
side is a check-sensitive form such as `.default`, `.some 5`, `{ .x = 1 }`, or
`[1, 2]`, and peer resolution across operands so e.g. `vec * scalar` peers to
`vec * coerce(scalar)`). Arithmetic, logical, bitwise,
and shift `/ops/*` interfaces are strictly pure (`with []`), while read-polymorphic
value interfaces (`/ops/Eq`, `/ops/Ord`, `/ops/Index`, `/hash/Hash`, `/io/Format`)
provide an associated `Effects : Row = []` (methods declared `with [...Effects]`),
so pure instances omit `Effects`, pointer/slice instances opt in (`Effects = [/mem/Read R]`),
and dispatched method effects propagate directly into the caller:

| Category | Interface | Operator(s) | Required / Default Members |
|---|---|---|---|
| **Arithmetic (binary)** | `/ops/Add`, `Sub`, `Mul`, `Div`, `Rem`, `Pow` | `+`, `-`, `*`, `/`, `%`, `^` | `Result = Self`, `add`/`sub`/`mul`/`div`/`rem`/`pow` (pure) |
| **Arithmetic (unary)** | `/ops/Neg`, `/ops/Abs` | unary `-`, unary `+` | `Result = Self`, `neg` / `abs` (pure) |
| **Logical** (`Bool` & `vec N Bool`) | `/ops/Not`, `/ops/And`, `/ops/Or` | `not`, `and`, `or` | `Result = Self`, `lnot` / `land` / `lor` (pure) |
| **Bitwise & shifts** | `/ops/BitNot`, `BitAnd`, `BitOr`, `BitXor`, `Shl`, `Shr` | `bnot`, `band`, `bor`, `bxor`, `bshl`, `bshr` | `Result = Self`, `bitNot`/`bitAnd`/`bitOr`/`bitXor`/`shl`/`shr` (pure) |
| **Equality** | `/ops/Eq` | `==`, `!=` | `Result = Bool`, `Effects = []`, `eq`, default `ne = not (eq a b)` |
| **Ordering** | `/ops/Ord` (`with [/ops/Eq Self]`) | `<`, `<=`, `>`, `>=` | inherits `(/ops/Eq Self).Result`, `Effects = (/ops/Eq Self).Effects`, `lt`, defaults `gt = lt b a`, `le = (lt a b) or (eq a b)`, `ge = (lt b a) or (eq a b)` (IEEE-754 NaN-sound & `vec`-compatible) |

- Primitive numeric, boolean, and `vec` operations fall back directly to
  built-in MIR/NbE ops when no Tier 1/2/user override applies (preserving
  `range_int` interval inference and `Bool` short-circuiting), while still
  satisfying generic `impl /ops/*` constraints via Tier 3 synthesis.
- Resolved instances and constraint witnesses are recorded explicitly in Core IR
  (`Op.with_instances` on constrained calls; `select_member(inst, method)` on
  dispatched operators) and statically monomorphized into direct function calls
  with zero dynamic vtable overhead.

### Arithmetic, Bitwise, Floating-Point & Runtime Safety

#### Integer Arithmetic Modes

| Family | Surface / Intrinsics | Overflow / Div-by-Zero Behavior | Effects |
|---|---|---|---|
| **Default (Trapping)** | `+`, `-`, `*`, `/`, `%`, `^`, unary `-`, unary `+`, `/instr/add`..`neg`, `/instr/abs`, `/instr/mulAdd` | **Traps** (Wasm `unreachable`) on signed/unsigned overflow (including `abs(MIN)`, `pow`, and `mulAdd`), negative integer `pow` exponent, `MIN / -1`, or division/remainder by zero. | `[]` |
| **Checked-Effect** | `/instr/addChecked`, `subChecked`, `mulChecked`, `divChecked`, `remChecked`, `negChecked` | Unwinds with `Reject` (`/ctrl/Unwind ()`). | `[Reject]` |
| **Wrapping** | `/instr/addWrap`, `subWrap`, `mulWrap`, `negWrap` | Two's-complement wrap-around modulo `2^bits`. | `[]` |
| **Saturating** | `/instr/addSat`, `subSat`, `mulSat` | Clamps result to `[MIN, MAX]` of the target `bit_int`. | `[]` |

Additional math intrinsics in `/instr/*` include `min`, `max`, `abs`, `mulAdd`,
and unary float intrinsics `floor`, `round`, `ceil`, `trunc`, `sin`, `cos`,
`tan`, plus polymorphic `/math/min` and `/math/max`. All integer bit widths
`1 <= bits <= 256` (including non-byte-multiple widths such as `U7`, `I10`,
`U100`, `U243`, and wide `I128`/`U128`/`I256`/`U256`) are supported uniformly
across arithmetic, bitwise, shift, comparison, and conversion operations.

#### Bitwise & Shift Operators & Intrinsics (`/instr/*`)

Surface keyword operators (`band`, `bor`, `bxor`, `bnot`, `bshl`, `bshr`) dispatch
through `/ops/BitAnd`..`/ops/Shr` (with built-in primitive lowering on integers
and integer vectors); explicit-type low-level forms and checked/wrapping shift
variants live in `/instr/*`:
- **Bitwise logic & bit-manipulation (pure):** `band` (`/instr/bitAnd`), `bor`
  (`/instr/bitOr`), `bxor` (`/instr/bitXor`), `bnot` (`/instr/bitNot`),
  `/instr/rotl`, `/instr/rotr`, `/instr/clz`, `/instr/ctz`, `/instr/popcnt` (on
  narrow signed `I1`/`I2`, `clz`/`ctz`/`popcnt` trap if the bit count `bits`
  exceeds `signedMax(bits)`).
- **Shifts (`bshl`/`bshr`; logical for unsigned, arithmetic for signed):**
  - **Default (`bshl`/`bshr`, `/instr/shl`, `/instr/shr`):** Traps if
    `shift_amount >= bit_width` or `shift_amount < 0` (pure).
  - **Checked (`/instr/shlChecked`, `/instr/shrChecked`):** Unwinds with
    `Reject` if `shift_amount >= bit_width` or `shift_amount < 0`
    (`with [Reject]`).
  - **Wrapping (`/instr/shlWrap`, `/instr/shrWrap`):** Reduces unsigned bit
    representation of `shift_amount` modulo `bit_width` (pure).

#### Floating-Point Semantics (`F16`, `F32`, `F64`, `F128`)

- Floats follow **IEEE-754 binary** arithmetic semantics identically at compile
  time (NbE, rounded to the target `bit_float` width after each operation) and
  runtime: overflow produces `±inf`, invalid operations (e.g. `0.0 / 0.0`)
  produce `nan`, and float operations do not trap.
- Float `%` (`/instr/rem`) computes the exact IEEE-754 truncated-division
  remainder (`fmod`, preserving the sign of the dividend including `-0.0` and
  returning `x` for `rem(x, ±inf)`).
- `/instr/round` rounds to nearest integer with ties to even
  (`roundNearestEven`); `/instr/trunc` truncates toward zero; `/instr/min` and
  `/instr/max` propagate `NaN` and order `-0.0 < +0.0`.
- Comparisons follow IEEE-754 ordering (`nan != nan`, all ordered comparisons
  with `nan` return `false`, `-0.0 == +0.0`).
- Canonical vs. arithmetic NaN payload bits are target-dependent (matching
  WebAssembly's relaxed NaN nondeterminism).
- On `wasm32`, `F32` and `F64` lower directly to native Wasm ops (with pure Wasm
  helpers for `rem`, `sin`, `cos`, `tan`, and `pow`); `F16` and `F128` lower via
  exact soft-float helpers without double-rounding.

#### Compile-Time Range Propagation

When both operands of `+`, `-`, `*`, `/`, `%`, `min`, or `max` have `range_int`
types `[a, b]` and `[c, d]`, type synthesis computes a sound `i256` output
interval:
- `[a, b] + [c, d] = [a +| c, b +| d]`
- `[a, b] - [c, d] = [a -| d, b -| c]`
- `[a, b] * [c, d] = [min(ac, ad, bc, bd), max(ac, ad, bc, bd)]`
- `[a, b] / [c, d]` (when `c > 0` or `d < 0`) =
  `[min(a/c, a/d, b/c, b/d), max(a/c, a/d, b/c, b/d)]` (with saturating division
  on `minInt(i256) / -1`)
- `[a, b] % [c, d]` (when `c > 0` or `d < 0`) = exact truncated-division
  remainder interval bounded by `max(|c|, |d|) - 1` and dividend sign
- `min([a, b], [c, d]) = [min(a, c), min(b, d)]`,
  `max([a, b], [c, d]) = [max(a, c), max(b, d)]`

### Monomorphization, Closures & Runtime Lowering

#### Monomorphization & Comptime-Only Rejection

- **Full monomorphization:** Polymorphic definitions (`poly_lvl`),
  `erase`/`infer` parameters (`Stage.compilation`), variadic packs (`...`),
  first-class `patt` extractors, and dependent type/region/attribute arguments
  are specialized at concrete call sites and erased before codegen.
- **Comptime-only rejection:** Any comptime-only type (`type_union`,
  `type_inter`, `Any`, `Type`, `Row`, `Table`, `Pack`, `Region`, `Place`, `Effect`,
  `Constraint`, `Attr`, `Interface`, `Instance`, `Handler`, `Module`, `Symbol`,
  `Layout`, `Alignment`, `Source`, `Diagnostic`, `patt ... -> ...`, variadic packs),
  unsolved metavariable, or bare unsized DST (`slice`/`buffer` outside `ptr`)
  reaching a runtime value or signature position is a hard compile error.
- **Built-in `/ctrl/Error` lowering:** The comptime `.tag : Symbol` field of
  `/ctrl/Error` is erased during MIR lowering, preserving `{ .msg: String }` so
  `/ctrl/Unwind /ctrl/Error` lowers directly.

#### Runtime Numeric Concretization

- **`range_int(lo, hi)` shrinking:** Unconstrained `range_int(lo, hi)` reaching
  runtime lowers to the smallest fitting `bit_int(signed, bits)`:
  - `lo > hi`: compile error (empty range).
  - `lo >= 0`: `signed = false`, `bits = max(1, bit_width(hi))`.
  - `lo < 0`: `signed = true`,
    `bits = 1 + max(bit_width(~lo), bit_width(max(0, hi)))`.
  - **Warning** if `bits > 64`; **compile error** if `bits > 256`.
- **`range_float(lo, hi)` defaulting:** Unconstrained `range_float` reaching
  runtime defaults to `F32` (aligning with Tess's tri-target Native/Wasm/GPU
  single-precision default; untyped float literals keep full `f128` comptime
  precision until concretized, and `F32 <: F64 <: F128` widens implicitly).

#### Non-Escaping Stack-Allocated Closures

- **Comptime higher-order specialization:** Functions taking
  `erase`/monomorphized function parameters specialize away completely at
  compile time.
- **Runtime closures:** Function literals with concrete runtime signatures lower
  via lambda lifting:
  1. Free runtime variables from enclosing frames are collected: immutable
     locals capture **by value**; mutable `local` stack slots capture **by
     stack-slot address**.
  2. The capture environment packs into an aligned `StackSlot` in the defining
     frame's shadow stack (zero-capture closures use a canonical zero-sized unit
     slot).
  3. The closure body lifts to a private top-level MIR function taking `env_ptr`
     as parameter 0.
  4. The runtime closure value is a two-word pair `{ fn_idx, env_ptr }`.
- **Static non-escape enforcement (`ClosureEscape`):** Closures (and any
  aggregate/optional/pointer transitively containing a closure) **cannot
  escape** their defining stack frame via `return`, function return types,
  `unwind` payloads, `shared` globals, or stores into outer/non-local memory
  regions.

### Data Layout, Reflection & Target ABI

#### Parameterized `DataLayout` & Targets

| Target | `ptr_bits` | `ptr_align` | `endian` | `max_scalar_align` | `max_vector_align` | Multi-Memory | Exception Handling |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **`wasm32` (Primary)** | 32 | 4 | little | 16 | 16 | Enabled | Enabled (Wasm EH) |
| **`x86_64` (`native`)** | 64 | 8 | little | 16 | 64 | Disabled | Enabled (status-return + TLS sideband) |
| **`aarch64` (`native`)** | 64 | 8 | little | 16 | 16 | Disabled | Enabled (status-return + TLS sideband) |
| `spirv32` | 32 | 4 | little | 16 | 16 | Disabled | Caught-only (`Private` state) |
| `spirv64` | 64 | 8 | little | 16 | 16 | Disabled | Caught-only (`Private` state) |

`Target.hostNative()` resolves `--target=native` to `Target.aarch64` on AArch64
hosts and `Target.x86_64` otherwise.

Helper formulas:
- `scalarAlignment(bytes) = ceilPow2(clamp(bytes, 1, max_scalar_align))`
- `vectorAlignment(bytes) = ceilPow2(clamp(bytes, 1, max_vector_align))`

#### Type Layout Formulas

Compile-time layout reflection and Runtime MIR compute identical bit-precise
`(size, alignment)` layouts:

1. **Zero-sized types (`unit`, `undefined`, `never`):** `size = 0`, `align = 1`.
2. **`Bool`:** `size = 1`, `align = 1`.
3. **`bit_int(_, b)` & `bit_float(b)`:** `size = b`,
   `align = scalarAlignment(ceil(b / 8))`.
4. **Bare `slice` / `buffer` / `Opaque`:** Unsized (no layout).
5. **Thin pointer (`ptr R PAttrs Pointee` where `Pointee` is sized, `buffer`, or
   `Opaque` / `newtype Opaque`):**
   - `ptr_bits = PAttrs.bitSize ?? ptr_bits`
     (`1 <= ptr_bits <= DataLayout.ptr_bits`).
   - `/attr/align` specifies **pointee** alignment and does not alter the
     pointer's own size/alignment.
   - `size = ptr_bits`, `align = scalarAlignment(ceil(ptr_bits / 8))`.
6. **Fat slice pointer (`ptr R PAttrs (slice SAttrs Elem)`):**
   - `ptr_bits = PAttrs.bitSize ?? ptr_bits`,
     `len_bits = SAttrs.bitSize ?? ptr_bits`.
   - `ptr_bytes = ceil(ptr_bits / 8)`, `ptr_align = scalarAlignment(ptr_bytes)`.
   - `len_bytes = ceil(len_bits / 8)`, `len_align = scalarAlignment(len_bytes)`.
   - `len_byte_off = alignForward(ptr_bytes, len_align)`,
     `slice_align = max(ptr_align, len_align)`.
   - `size = alignForward(len_byte_off + len_bytes, slice_align) * 8`,
     `align = slice_align`.
7. **`array N Attrs Elem`:**
   - `total_elems = N + (1 if Attrs.sentinel != null else 0)`.
   - `elem_stride = alignForward(ceil(elem.size / 8), elem.align)`.
   - `final_align = max(elem.align, Attrs.align ?? 1)`.
   - `size = alignForward(elem_stride * total_elems, final_align) * 8`,
     `align = final_align`.
8. **`vec N Attrs Elem`:**
   - `total_bits = N * elem.size`, `vec_bytes = ceil(total_bits / 8)`,
     `natural_align = elem.align` inside `struct [/attr/scalar]`, else
     `vectorAlignment(vec_bytes)`.
   - `final_align = max(natural_align, Attrs.align ?? 1)`.
   - `padded_bytes = alignForward(vec_bytes, final_align)`.
   - `size = padded_bytes * 8` if `padded_bytes > vec_bytes`, else `total_bits`;
     `align = final_align`. (Thus `vec 3 F32` has `size = 128` bits / `16` bytes
     and `align = 16` in default/`std140`/`std430` layout, matching its element
     stride, while packing to `96` bits / `12` bytes with `align = 4` inside
     `struct [/attr/scalar]`.)
   - Lanes pack contiguously at exact bit offset `lane * elem.size` (including
     sub-byte `Bool`/`U4` and non-byte-multiple `U12` element widths), with any
     tail padding bytes zero-filled on construction and vector operations.
9. **`struct Attrs Fields Defaults`:**
   - **Standard:** Each field aligns to `field.align` byte boundary;
     `final_align = max(max_field_align, Attrs.align ?? 1)`;
     `size = alignForward(ceil(bit_offset / 8), final_align) * 8`.
   - **Bitpacked (`/attr/bitpacked`):** Zig-style bitpacked layout up to 256
     bits (`Bool`, `bit_int`, `bit_float`, `enum`, thin `ptr`/`buffer`, niche
     `opt`, nested `bitpacked` structs). Fields pack contiguously at exact bit
     offsets with zero inter-field padding; `size = bit_offset <= 256`,
     `align = max(scalarAlignment(ceil(bit_offset / 8)), Attrs.align ?? 1)`.
10. **`union Attrs Variants`:**
    - `max_payload_bits = max(v.size)`, `max_align = max(v.align)`.
    - **Untagged:** `final_align = max(max_align, Attrs.align ?? 1)`,
      `size = alignForward(ceil(max_payload_bits / 8), final_align) * 8`.
    - **Tagged (`/attr/tagged` or `/attr/tag TagEnum`):** Tag placed after
      payload at `alignForward(ceil(max_payload_bits / 8), tag.align)`;
      `final_align = max(max_align, tag.align, Attrs.align ?? 1)`;
      `size = alignForward(tag_end_bytes, final_align) * 8`.
11. **`enum Attrs Values`:**
    - With `/attr/backing B`: uses `B`'s bit-size and natural alignment; all
      discriminants must fit in `B` and be unique.
    - Without `/attr/backing`: explicit `= <val>` discriminants are forbidden;
      `tag_bits = 0` if `count <= 1` (zero-sized in memory; its integer
      conversion/reflection backing type is `U1` with value `0`), else
      `ceil(log2(count))`; `natural_align = scalarAlignment(ceil(tag_bits / 8))`.
    - `final_align = max(natural_align, Attrs.align ?? 1)`, `size = base.size`,
      `align = final_align`.
12. **`opt T`:**
    - **Null-pointer niche (`.null_pointer_niche`):** Applies when `T`
      (unwrapping `Newtype`s) is a thin `ptr`, `ptr R buffer`, or thin `fn_ref`.
      Bit pattern `0` encodes `null`; non-zero encodes the payload. Runtime
      allocators reserve address `0` (bytes `0..15` in Wasm linear memory and
      page `0..4095` in native `vmem`) so valid pointers are never `0`. Layout
      is identical to `T`.
    - **Tagged (`.tagged`):** Applies to all other types (including fat
      `ptr R slice`). Payload at byte offset `0`, 1-byte boolean presence tag
      (`0 = null`, `1 = present`) at `ceil(T.size / 8)`, padded to `T.align`.
13. **`Newtype` / recursive `Fix(Newtype)`:** Transparently delegates to `body`;
    infinite by-value cycles have no layout and are rejected.

#### Layout Reflection Intrinsics (`/refl/*`)

- `/refl/sizeOf T`: byte size `ceil(layout(T).size / 8)`.
- `/refl/bitSizeOf T`: exact bit size `layout(T).size`.
- `/refl/alignOf T`: `layout(T).alignment` (`Alignment`).
- `/refl/offsetOf T .field`: byte offset `bitOffset / 8` of `.field` (or
  `'field` / tuple index `Nat`) in struct `T`.
- `/refl/bitOffsetOf T .field`: exact bit offset of `.field` (or `'field` /
  tuple index `Nat`) in struct `T`.
- `/refl/strify x`: compile-time string representation (`String`) of any
  compile-time type or value `x` (`fun (erase x: Any) -> String`; `Symbol`
  values render without a leading `'`).

#### Structural Reflection (`/refl/*`) & `erase while`

- **Structural descriptors & type queries:**
  - Prelude descriptor types: `/refl/FieldInfo` (`name`, `ty`, `offset`,
    `bit_offset`, `has_default`), `/refl/VariantInfo` (`name`, `ty`,
    `discriminant`), and `/refl/TypeInfo` (tagged union covering `int`,
    `float`, `bool`, `unit`, `never`, `struct`, `union`,
    `enum`, `array`, `vec`, `slice`, `buffer`,
    `ptr`, `opt`, `newtype`, `fun`, `opaque`,
    `comptime`).
  - `/refl/typeInfo T -> /refl/TypeInfo`, `/refl/typeName T -> String`,
    `/refl/fields T -> Pack`, `/refl/variants T -> Pack`,
    `/refl/underlying T -> Type` (transparently value-convertible with `T`),
    `/refl/implements Iface T -> Bool`, `/refl/mapRow pack fn -> Row`,
    `/refl/packLen pack -> Nat`, `/refl/packGet pack idx -> Any`,
    `/refl/toPack seq -> Pack`, `/refl/mapPack pack fn -> Pack`,
    `/refl/packFold pack init fn -> R`, `/refl/tableKeys tbl -> Pack`,
    `/refl/tableHas tbl key -> Bool`, `/refl/tableGet tbl key -> Any`,
    `/refl/tablePut tbl key val -> Table`, `/refl/mapTable tbl fn -> Table`,
    `/refl/asSymbol x -> opt Symbol`, `/refl/asInt x -> opt I64`.
  - Matching on `/refl/typeInfo T` refines `T` (and `/refl/typeInfo T`) inside
    each arm so dependent generic functions over `T` (such as pure-Tess
    `/ops/swizzle` in `base/ops.tess`) typecheck soundly without unsafe casts.
  - Base library helpers (`base/refl.tess`): `/refl/fieldCount T`,
    `/refl/variantCount T`, `/refl/hasField T 'name`,
    `/refl/fieldConstraints T C`, `/refl/variantConstraints T C`.
- **Typed runtime projection & construction:**
  - `/refl/field x f`: projects field `f : /refl/FieldInfo` (or `Symbol`) from
    struct/newtype `x` with dependent type `f.ty`.
  - `/refl/fieldPtr p f`: projects `ptr R f.ty` from `p : ptr R T`.
  - `/refl/asVariant x v`: projects `opt v.ty` from tagged union `x` for
    `v : /refl/VariantInfo`.
  - `/refl/makeVariant U v payload`: constructs tagged union `U` at variant `v`.
  - `/refl/buildVec pack fn`, `/refl/buildArray pack fn`,
    `/refl/buildStruct tbl fn`: constructs a runtime `vec`, `array`, or
    `struct` directly from a compile-time `Pack` or `Table` and element/field
    builder function (lowering straight to `.make_vec` / `.make_array` /
    `.make_struct` MIR).
  - `/refl/tagName x`: returns `ptr 'Constant slice U8` active variant name for
    an `enum` or tagged `union`.
- **Compile-time unrolled loops (`erase while x in iter. body [else ...]`):**
  - Binds `x` at `.compilation` stage over a compile-time `Pack` (e.g.,
    `/refl/fields T`, `/refl/variants T`), array, or integer range.
  - Typechecked **once at definition time**: per-element constraint witnesses
    and functional constraints are entailed from any enclosing
    `/refl/mapRow iter pred`, and `x`-dependent effects are lifted into
    `/refl/mapRow iter (fun x. eff)` so rigid variables never escape.
  - Unrolled during MIR lowering into straight-line MIR with zero runtime loop
    or reflection descriptor overhead (`continue` branches to the next unrolled
    iteration; `break` exits the unrolled block).

#### Target Memory Spaces & Target ABIs

- **Multi-memory mapping:** `MemoryId(0)` holds the shadow stack, `'Constant`
  immutable data segments, and `'Shared` mutable globals. Distinct named user
  regions intern to `MemoryId(1..N)` when `Target.multi_memory.enabled` is true,
  or collapse to `MemoryId(0)` otherwise (native targets retain `MemoryId`
  provenance in MIR, which the C11 backend uses to emit `restrict` qualifiers on
  uniquely-regioned pointer parameters).
- **Wasm32 internal representation (`InternalRepr`):**
  - `.void`: ZSTs (`unit`, `never`, 0/1-variant enums, 0-byte aggregates).
  - `.scalar(ValType)`: `bool` (`i32`), `int <= 32b` (`i32`), `int 33..=64b`
    (`i64`), `f16`/`f32` (`f32`), `f64` (`f64`), thin
    `ptr`/`buffer`/`fn_ref`/`opt(.null_pointer_niche)` (`i32`), `enum` with
    `<= 64b` backing, `exn_ref` (`exnref`).
  - `.pair`: fat `ptr R slice` (`(ptr: i32, len: i32)`) and `closure`
    (`(fn_idx: i32, env_ptr: i32)`).
  - `.mem`: aggregates (`struct`, `union`, `opt(.tagged)`, `array`, `vec`,
    `int > 64b`, `f128`) stored in exact `Layout` byte order in the function's
    Memory 0 shadow-stack frame.
- **Wasm32 call / return / EH boundary representation (`BoundaryRepr` &
  `TagPayloadRepr`):**
  - `.void` → 0 Wasm values; `.scalar` → 1 Wasm value; `.pair` → 2 `i32` values.
  - **Small flat `.mem` (`<= 4` scalar atoms):** flattened into up to 4 Wasm
    multi-value parameters/results.
  - **Large `.mem` (`> 4` atoms):** passed by Memory 0 pointer (`i32`); returned
    via hidden leading `sret: i32` pointer. For EH tags (`TagPayloadRepr`),
    serialized into packed `i64` words so unwinding never leaves dangling
    shadow-stack pointers.
- **Native ABI (`x86_64` / `aarch64`):** Follows the platform SysV AMD64 /
  AAPCS64 C ABI across both native backends:
  - **Native SSA (default, `--backend=native`):** Lowers Runtime MIR directly
    into standalone freestanding `granite/` IR (built on `mica/`), performs pruned
    SSA construction, GVN/DCE/LICM/SCCP, Braun-Hack SSA two-phase register
    allocation, and direct ELF64 / Mach-O 64 / COFF-PE64 machine-code object
    emission matching exact SysV AMD64, Win64, and AAPCS64 C ABIs, lowering
    `external "c"` directly to unmangled symbol calls (see
    [Native SSA Code Generation](#native-ssa-code-generation)).
  - **C11 (`--backend=c`):** Lowers MIR types to exact-layout C11 `typedef`s
    (`_Alignas` + explicit padding, verified by `_Static_assert`), passes thin
    pointers as `uint8_t*` and aggregates by C11 value, uses C stack frames
    (`_Alignas(N) uint8_t __frame[M]`) for addressable `StackSlot`s, and lowers
    `external "c"` directly to unmangled C calls (see
    [Native C11 Code Generation](#native-c11-code-generation)).
- **Attribute codegen enforcement:**
  - `/attr/align` propagates exact `log2(align)` hints into Wasm memory
    load/store instructions (clamped on dynamic indexing to
    `min(align_override, stride_align)`), aligned `alloc*` / dynamic
    over-alignment in Native SSA, and `_Alignas(N)` in C11.
  - `/attr/bitSize` loads/stores `ceil(bits / 8)` bytes and masks to exact bit
    widths on both pointer and slice-length halves (including constant
    serialization and multi-value flattening).
  - `/attr/sentinel` is materialized at `len * stride_bytes` in both runtime
    array construction and static data serialization.
- **SPIR-V target constraints:** Operates on a reduced runtime subset without
  multi-memory, EH, or continuations; addressable `StackSlot`s map to
  `OpVariable Function`.

### Modules, Visibility, Prelude & FFI

#### Path Roots & Resolution

| Prefix | Meaning | Resolution Order |
|---|---|---|
| `/` | Compiler intrinsics, base library & external packages root | Built-in intrinsic namespaces first, then base/virtual `/` modules (`/<pkg>/...` isolates package `<pkg>`, while single-segment `/mod` belongs to `"base"`). |
| `~/` | Current package root | Longest-prefix module path relative to `package_root_dir` (`.tess` files or virtual modules). |
| `../` | Parent module directory | Relative to current module's directory within its package (supports chained `../../foo`, preserves `/` root inside `/`-rooted modules, and is a compile error when already at the package root). |

- Cyclic module imports are detected and rejected as compile errors.
- Modules are first-class compile-time handles (`Builtin.module`) supporting
  chained `/` path selection and `.` member selection (including addressable
  `shared` globals across modules via `~/other/g <- v`, `m.g <- v`, and
  `@~/other/g`).
- Project root discovery (`package.tess`) and local `/<pkg>/...` package
  dependency mapping are specified in
  [Project Model & `package.tess` Manifest](#project-model--packagetess-manifest).

#### Built-In Prelude & Intrinsic Namespaces

Every module automatically receives the built-in lexical Prelude
(kinds/meta-types, fixed-width and comptime numeric types, and `Selection` with
default `U32`/`USize`/`Range` instances) and the root `/` namespace:

- **Compiler intrinsic namespaces:** `/instr/*`, `/refl/*`, `/attr/*`,
  `/ctrl/*`, `/mem/*`, `/host/*`, `/ops/*`, `/unsafe/*`, `/math/*`,
  `/testing/*`, `/comptime/*`.
- **Base library modules (`base/*.tess`, overridable via
  `--base-root` / `--stdlib-root` / `$TESS_BASE_ROOT` / `$TESS_STDLIB_ROOT`):**
  `/asset`, `/async`, `/bits`, `/build`, `/c`, `/ctrl`, `/ext`, `/fixed`, `/fs`,
  `/gpu`, `/hash`, `/host`, `/io`, `/json`, `/markdown`, `/math`, `/mem`, `/ops`,
  `/process`, `/refl`, `/str`, `/testing`, `/thread`, `/time`, `/unicode`
  (extending any same-named intrinsic namespace while compiler intrinsics retain
  precedence).

For the complete symbol, signature, effect, and error-tag reference of the
Prelude, compiler intrinsics, and standard library, see
[Prelude, Intrinsics & Standard Library](#prelude-intrinsics--standard-library).

#### Visibility & Encapsulation

Top-level module items carry one of four visibility levels:
- **`public`:** Accessible from any module; runtime functions and `shared`
  globals are exported from the emitted Wasm module.
- **`protected` (default):** Accessible within the same package.
- **`private`:** Accessible only within the defining module.
- **`test`:** Module-private test declaration (not importable by other modules,
  with full access to `private` and `protected` items in the defining module).
  Typechecked normally during elaboration, excluded from MIR lowering and
  codegen in regular builds, and lowered as isolated test entry points under
  `tess test` (see
  [Testing Model (`test` Visibility & `tess test`)](#testing-model-test-visibility--tess-test)).

#### Foreign Function Interface (Wasm & C FFI)

- **Wasm imports:** `external "mod"/"sym" <fun_type>` declares an external
  runtime function mapped directly to a Wasm import `("mod", "sym")` using the
  Wasm32 ABI derived from `<fun_type>`.
- **Exported externals (functions & `shared` globals):** Top-level `external`
  declarations carrying a defined function body (`fun ... . body`) or a
  `shared` mutable global (`shared ...`) export an unmangled foreign symbol
  under `"c"/"sym"`, `"wasm"/"sym"`, or target-neutral bare `"sym"`:
  - **`external "c"/"sym"`:** Emits an unmangled, non-`static` C-ABI symbol
    `sym` on native targets (Native SSA external ELF/Mach-O/COFF symbol, C11
    external-linkage `sym`) and exports `"sym"` on Wasm. `sym` must be a valid
    C identifier (`[A-Za-z_][A-Za-z0-9_]*`), and uncaught unwinding/resumptive
    effects are forbidden (handle/catch internally so the exported symbol has a
    pure C ABI).
  - **`external "sym"` (bare):** Target-neutral export: unmangled C-ABI export
    on native targets (forbidding uncaught unwinding and requiring a valid C
    identifier) and Wasm export `"sym"` on Wasm.
  - **`external "wasm"/"sym"`:** Exports `"sym"` (any non-empty UTF-8 string)
    from the Wasm module (with standard Wasm EH support) without polluting the
    native C linker namespace.
  - Exported externals are monomorphic, top-level only (cannot be combined with
    `erase`, `test`, `patt`, or GPU shaders), pinned across MIR DCE/inlining/
    function merging, and propagated from transitively imported modules.
  - On native library builds (`.a`, `.so`, `.dylib`, `.dll`), scalar exported
    globals emit compile-time static initializers in `.data` and modules with
    runtime-initialized aggregate globals emit a `__attribute__((constructor))`
    auto-initializer. On Wasm, exported non-scalar or address-taken `shared`
    globals export an immutable `i32` Wasm global holding their linear-memory
    address.
- **Native C FFI (`external "c"/"sym"`):** On native targets
  (`--target=native|x86_64|aarch64`), `external "c"/"sym" <fun_type>` lowers
  directly to an unmangled C ABI call to `sym` (direct symbol call by platform ABI
  in Native SSA without needing C headers, or an unmangled C call with an emitted
  `extern` prototype unless `--c-header` supplies the declaration or `sym` is a
  standard C library symbol in `--backend=c`). Pair with `-L`, `-l` (plus
  `--c-header` and `-I` when using `--backend=c`) and `tess bindgen --lang=tess`
  to generate typed bindings from C headers (see
  [Native C FFI (`external "c"`) & Native `tess_rt` Shims](#native-c-ffi-external-c--native-tess_rt-shims)).
- **Host runtime boundary:** Pure memory/control intrinsics lower directly to
  MIR instructions (`/mem/move` → `mem_copy`, `/ctrl/branchHint` → branch hint,
  `/mem/EndRegion/end` → no-op), while `/ctrl/fail`, `/ctrl/assert`,
  `/testing/expect`, `/testing/expectEqual`, `/io/Format`, `/str/concat`, and
  `/mem/Map/*` live in regular Tess under `base/`. Irreducible OS/host leaf calls
  (`stdout_write`, `stderr_write`, `stdin_read`, `args_*`, `clock_*`, `env_get`,
  `fs_*`, `proc_*`, `vmem_map`, `vmem_unmap`, `vmem_protect`) are declared in
  `base/*.tess` as fixed-ABI `external "tess_rt"/"..."` functions backed by
  host-runtime callbacks on Wasmtime/Playground, cached pure-Tess `libtess_rt.a`
  (`tess/runtime/*.tess`) on `--backend=native`, or `tess/runtime/tess_rt.{h,c}`
  on `--backend=c`. `env/console_log` takes `(ptr: i32, len: i32)` on Wasm32
  (Playground/JS compatibility). See
  [Embedded Host Runtime (`tess_rt`) & Capability Model](#embedded-host-runtime-tess_rt--capability-model)
  for the full `tess_rt` host ABI and capability model.

## Prelude, Intrinsics & Standard Library

> **Scope:** Built-in lexical Prelude, compiler intrinsic namespaces, and
> base library modules (`base/*.tess`) under `/`.

### Resolution & Layering Model

Every Tess module receives:
1. **Lexical Prelude ([Lexical Prelude](#lexical-prelude)):** Bound
   automatically in the outermost scope of every module (shadowable by local
   definitions).
2. **Root `/` Namespace:** Resolved in strict order:
   1. **Built-in compiler intrinsic namespaces (10):** `/instr`, `/refl`,
      `/attr`, `/ctrl`, `/mem`, `/host`, `/ops`, `/unsafe`, `/math`,
      `/comptime`. (`/testing` is a pure base-library module in
      `base/testing.tess`.)
   2. **Base library modules (25, `base/*.tess`):** `/asset`, `/async`, `/bits`,
      `/build`, `/c`, `/ctrl`, `/ext`, `/fixed`, `/fs`, `/gpu`, `/hash`,
      `/host`, `/io`, `/json`, `/markdown`, `/math`, `/mem`, `/ops`, `/process`,
      `/refl`, `/str`, `/testing`, `/thread`, `/time`, `/unicode`, resolved on
      disk by the CLI (`--base-root` / `--stdlib-root` → `$TESS_BASE_ROOT` /
      `$TESS_STDLIB_ROOT` → auto-discovered `base/` walking upward from the
      running `tess` executable or cwd), and embedded directly into the browser
      Playground's `tess.wasm` compiler. When a name shares a root with an
      intrinsic namespace (e.g. `/ctrl`, `/mem`, `/ops`, `/math`, `/host`,
      `/refl`), compiler intrinsics take precedence and `base/<mod>.tess`
      extends the same namespace.
   3. **Local package dependencies (`/<pkg>/...`):** Declared in `package.tess`
      (cannot shadow built-in namespaces; see
      [Local & Hash-Pinned Remote Dependency Resolution (`/<pkg>/...`)](#local--hash-pinned-remote-dependency-resolution-pkg)).

### Lexical Prelude

Automatically bound in every module:

| Category | Bindings | Notes |
|---|---|---|
| **Kinds & meta-types** | `Type`, `Symbol`, `Region`, `Place`, `Effect`, `Constraint`, `Interface`, `Instance`, `Handler`, `Attr`, `Row`, `Table`, `Pack`, `Module`, `Layout`, `Alignment`, `Source`, `Diagnostic`, `Any` | `Place : fun (R: Region, T: Type) -> Type`; all others inhabit `Type`. |
| **Core runtime primitives** | `Bool`, `Never`, `Opaque` | `Opaque` is an unsized pointee valid only behind `ptr`; UTF-8 byte slices use `ptr R slice U8`. |
| **Fixed-width integers** | `U8`, `U16`, `U32`, `U64`, `U128`, `U256`, `I8`, `I16`, `I32`, `I64`, `I128`, `I256`, `USize`, `ISize` | `USize`/`ISize` match `DataLayout.ptr_bits`. |
| **Fixed-width floats** | `F16`, `F32`, `F64`, `F128` | IEEE-754 binary floats. |
| **Comptime ranges** | `Nat`, `Int`, `Float` | `Nat = range_int(0, max_i256)`, `Int = range_int(min_i256, max_i256)`, `Float = range_float(-inf, inf)`. |
| **Indexing interface** | `Selection` | Built-in constraint `Selection R T S { Result: Type }` with default instances for `U32`, `USize` (`Result = ptr R T`), and `Range I` (`Result = ptr R slice T`). |

### Compiler-Only Intrinsic Namespaces

#### `/instr/*` — Low-Level Arithmetic, Bitwise, Shift & Cast Ops

All `/instr/*` arithmetic, bitwise, shift, and math intrinsics take an explicit
leading compile-time type parameter `T: Type` (e.g. `/instr/addWrap U32 a b`).
See
[Arithmetic, Bitwise, Floating-Point & Runtime Safety](#arithmetic-bitwise-floating-point--runtime-safety)
for exact overflow, trapping, and IEEE-754 semantics.

| Group | Intrinsics | Effects |
|---|---|---|
| **Trapping arithmetic** | `add`, `sub`, `mul`, `mulAdd`, `div`, `rem`, `neg`, `abs` | `[]` (traps on overflow/div-by-zero in `.safe` mode) |
| **Checked arithmetic** | `addChecked`, `subChecked`, `mulChecked`, `divChecked`, `remChecked`, `negChecked` | `[/ctrl/Reject]` |
| **Wrapping arithmetic** | `addWrap`, `subWrap`, `mulWrap`, `negWrap` | `[]` |
| **Saturating arithmetic** | `addSat`, `subSat`, `mulSat` | `[]` |
| **Math & float** | `min`, `max`, `floor`, `round`, `ceil`, `trunc`, `sin`, `cos`, `tan` | `[]` |
| **Bitwise & bit-count** | `bitAnd`, `bitOr`, `bitXor`, `bitNot`, `rotl`, `rotr`, `clz`, `ctz`, `popcnt` | `[]` |
| **Shifts** | `shl`, `shr` (trapping); `shlChecked`, `shrChecked` (`[/ctrl/Reject]`); `shlWrap`, `shrWrap` (modulo bit width) | `[]` or `[/ctrl/Reject]` |
| **Conversions** | `castWrap`, `castChecked` (`[/ctrl/Reject]`), `castSat`, `intToFloat`, `floatToInt`, `floatToIntChecked` (`[/ctrl/Reject]`), `floatToIntSat` | `[]` or `[/ctrl/Reject]` |
| **Wasm32 linear memory** | `wasmHeapBase : fun -> USize`, `wasmMemorySize : fun -> USize`, `wasmMemoryGrow : fun (delta_pages: USize) -> I32` (returns previous page count or `-1` on failure; Wasm32-only, zero host imports) | `[]` |
| **Hardware atomics** | `atomicLoad`, `atomicStore`, `atomicXchg`, `atomicRmw`, `atomicCas`, `atomicFence` (explicit `T` in `8/16/32/64`-bit integer types and ordering `0..4`) | `[/mem/Read R]` / `[/mem/Write R]` / `[/mem/ReadWrite R]` |
| **Low-level traps & frames** | `trap : fun -> Never`, `unreachable : fun -> Never`, `frameAddress : fun -> USize`, `returnAddress : fun -> USize` | `[]` |

#### `/refl/*` — Layout Reflection & Explicit Conversions

See
[Tier 1: Implicit Lossless Coercions & Type Prefixing (`T expr`)](#tier-1--implicit-lossless-coercions--type-prefixing-t-expr),
[Tier 2: Fallible / Lossy Value Conversions (`/refl/convert` & `/refl/convertChecked`)](#tier-2--fallible--lossy-value-conversions-reflconvert--reflconvertchecked),
and
[Layout Reflection Intrinsics (`/refl/*`)](#layout-reflection-intrinsics-refl)
for full rules.

| Intrinsic | Signature / Role |
|---|---|
| `/refl/sizeOf` | `fun (T: Type) -> range_int(0, max_u32)`: byte size of `T`. |
| `/refl/bitSizeOf` | `fun (T: Type) -> range_int(0, max_u32)`: exact bit size of `T`. |
| `/refl/alignOf` | `fun (T: Type) -> Alignment`: required byte alignment of `T`. |
| `/refl/offsetOf` | `fun (T: Type, field: Any) -> range_int(0, max_u32)`: byte offset of struct field/index. |
| `/refl/bitOffsetOf` | `fun (T: Type, field: Any) -> range_int(0, max_u32)`: exact bit offset of struct field/index. |
| `/refl/strify` | `fun (erase x: Any) -> ptr 'Constant slice U8`: compile-time string representation of any comptime value or type. |
| `/refl/symbol` | `fun (s: str 'Constant) -> Symbol`: synthesize a compile-time `Symbol` from a non-empty compile-time string. |
| `/refl/makeStruct` | `fun (fields: Table \| Pack, attrs: Row = [], defaults: Table = {}) -> Type`: synthesize a `struct` type from compile-time descriptors with full layout, attribute, and default validation. |
| `/refl/makeEnum` | `fun (variants: Table \| Pack, attrs: Row = []) -> Type`: synthesize an `enum` type from compile-time descriptors (`Table`, `Symbol` pack, or `{ .name, .discriminant? }` pack) with backing and uniqueness validation. |
| `/refl/makeUnion` | `fun (variants: Table \| Pack, attrs: Row = []) -> Type`: synthesize a tagged or untagged `union` type from compile-time descriptors with tag and layout validation. |
| `/refl/convert` | Tier-2 fallible/lossy value conversion (`canValueConvert`; traps in `.safe` mode on out-of-range/NaN/invalid-discriminant). |
| `/refl/convertChecked` | Tier-2 checked value conversion (`canValueConvert`; unwinds `/ctrl/Reject` on failure). |
| `/refl/bitCast` | Raw bit reinterpretation between equal-bit-size types (emits `/unsafe/Transmute` when crossing invariants). |
| `/refl/defaults` | Table splice token (`.../refl/defaults`) expanding struct default field values. |
| `/refl/typeInfo`, `/refl/typeName`, `/refl/underlying`, `/refl/fields`, `/refl/variants`, `/refl/implements`, `/refl/mapRow`, `/refl/packLen`, `/refl/packGet`, `/refl/toPack`, `/refl/mapPack`, `/refl/packFold`, `/refl/tableKeys`, `/refl/tableHas`, `/refl/tableGet`, `/refl/tablePut`, `/refl/mapTable`, `/refl/asSymbol`, `/refl/asInt` | Structural type descriptors and comptime pack/table/row/key reflection. |
| `/refl/field`, `/refl/fieldPtr`, `/refl/buildVec`, `/refl/buildArray`, `/refl/buildStruct`, `/refl/structInit`, `/refl/tag`, `/refl/tagName`, `/refl/asVariant`, `/refl/makeVariant`, `/refl/unionInit`, `/refl/layoutHash` | Typed runtime field/variant/aggregate projection and construction (`/refl/layoutHash` hashes physical layout, erasing pointer regions and `newtype` wrappers; untagged `union` reads/writes emit `/unsafe/Transmute`). |

#### `/attr/*` — Type, Pointer, Memory & Shader Attributes

See
[Attribute Support Matrix & Validation Rules](#attribute-support-matrix--validation-rules)
for the complete applicability matrix and validation rules.

| Attribute | Signature | Purpose |
|---|---|---|
| `/attr/align` | `fun (v: Alignment \| Nat \| .page) -> Attr` | Explicit byte alignment on types or pointees. |
| `/attr/bitSize` | `fun (v: Nat) -> Attr` | Exact bit width for pointers or slice lengths. |
| `/attr/host` | `fun (bit_offset: Nat, host_size: Nat) -> Attr` | Bit-offset pointer into a `bitpacked` host storage unit. |
| `/attr/sentinel` | `fun (v: Any) -> Attr` | Sentinel terminator element on `array`, `slice`, or `buffer`. |
| `/attr/bitpacked` | `Attr` | Bit-packed `struct` layout (zero inter-field padding, `<= 256` bits). |
| `/attr/tagged` | `Attr` | Auto-generated discriminant tag on `union`. |
| `/attr/tag` | `fun (E: Type) -> Attr` | Explicit `enum` tag type on `union`. |
| `/attr/backing` | `fun (B: Type) -> Attr` | Underlying integer backing type on `enum`. |
| `/attr/minPages`, `/attr/maxPages` | `fun (n: Nat) -> Attr` | Wasm multi-memory initial/maximum page bounds on region declarations. |
| `/attr/abi` | `fun (name: ptr 'Constant slice U8) -> Attr` | Wasm/host boundary capability namespace on an `effect` header. |
| `/attr/naked` | `Attr` | Emit a naked function (no prologue/epilogue; body must be `/unsafe/asm`). |
| `/attr/threadLocal` | `Attr` | Emit a thread-local (`shared [/attr/threadLocal]`) global (`.tbss`/`.tdata` / Mach-O TLV). |
| `/attr/variadic` | `fun (fixed_count: Nat) -> Attr` | Variadic C FFI import (`external "c"`) with `fixed_count` leading fixed parameters. |
| `/attr/stage`, `/attr/workgroupSize`, `/attr/binding`, `/attr/location`, `/attr/builtin`, `/attr/std140`, `/attr/std430`, `/attr/scalar`, `/attr/target` | GPU shader attributes | SPIR-V entry-point stages, compute dimensions, descriptor bindings, stage I/O locations, builtins, buffer layout rules, and inline `shader [/attr/target .spirv32 \| .spirv64].` target selection. |

#### `/ops/*` — Operator Interfaces & String Helpers

- **Canonical operator interfaces** (each parameterized by `Self: Type` with
  associated `Result` and `Effects` defaults; see
  [Interfaces, Instances & Static Dispatch](#interfaces-instances--static-dispatch)):
  - Binary (`Result = Self`, `Effects = []`): `Add` (`add`), `Sub` (`sub`),
    `Mul` (`mul`), `Div` (`div`), `Rem` (`rem`), `Pow` (`pow`), `And` (`land`),
    `Or` (`lor`), `BitAnd` (`bitAnd`), `BitOr` (`bitOr`), `BitXor` (`bitXor`),
    `Shl` (`shl`), `Shr` (`shr`).
  - Unary (`Result = Self`, `Effects = []`): `Neg` (`neg`), `Abs` (`abs`), `Not`
    (`lnot`), `BitNot` (`bitNot`).
  - Equality, ordering & indexing: `Eq` (`Result = Bool`, `eq`, default `ne`), `Ord`
    (superinterface `Eq Self`, `lt`, defaults `gt`, `le`, `ge`), `Index`
    (`getChecked`, default trapping `get`).
- **Universal swizzle (`/ops/swizzle`):** Compile-time component projection and
  reconstruction across `vec N T`, `array N T`, `struct`, tuples, `newtype`s,
  comptime `Table`s, and `Pack`s (supporting `xyzw`/`rgba`/`stpq`, numeric
  indices, and field names).
- **Compile-time concatenation:** `++` is strictly compile-time (for strings,
  effect rows, and tables); for runtime string concatenation use
  `/str/concat R a b` (`with [/mem/Alloc R, ...]`), and for zero-allocation value
  formatting use `/io/Format` (`Writer.printVal`/`printlnVal` or
  `/io/toStringAlloc`).

#### `/unsafe/*` & `/comptime/*`

- `/unsafe/Transmute`: zero-cost phantom capability effect (erased before MIR;
  not in `/ctrl/BuiltinEffects`) emitted by invariant-crossing `/refl/bitCast`,
  runtime untagged `union` access, and unchecked `buffer` indexing/slicing.
- `/unsafe/eraseAction`: unsafely erases an action's effect row without
  handling it (used at verified low-level `/mem/Map/*`, FFI, and `/unsafe/Transmute`
  boundaries).
- `/unsafe/asm Ret { .template = "...", .outputs = { ... }, .inputs = { ... }, .symbols = { ... }, .clobbers = [...], .volatile = true }`:
  typed inline assembly (emits `/unsafe/Transmute`), parsed and encoded
  directly in-process by `mica/` (`x86_64` Intel syntax and `aarch64`) and
  lowered through `granite/` register allocation with fixed-register constraints,
  symbol relocations, clobber masks, and `[/attr/naked]` support.
- `/comptime/compileError : fun (msg: str 'Constant) -> Never`: emits a
  user-defined compile-time diagnostic with `msg` when evaluated in a live
  compile-time branch, type constructor, or `with [...]` predicate (inert in
  dead `if`/`when`/`match` branches; surfaces in CLI and `tess lsp`
  diagnostics).
- `/comptime/SourceLoc` & `/comptime/srcLoc`: compile-time call-site source
  location struct (`{ .file: str 'Constant, .line: U32, .col: U32 }`) and
  intrinsic returning the caller's source location (also usable as a defaulted
  parameter `loc: /comptime/SourceLoc = /comptime/srcLoc ()` for implicit
  call-site tracking).
- `/comptime/targetOs`, `/comptime/targetArch`, `/comptime/noLibc`,
  `/comptime/enableDl`, `/comptime/enableFibers`: compile-time target and build
  configuration queries (evaluated in NbE to enumerants / `Bool` for dead-branch
  elimination in pure-Tess OS/runtime code).
- `/comptime/bitInt : fun (signed: Bool, bits: Nat) -> Type`: constructs an
  arbitrary-width integer type (`1 <= bits <= 256`).
- `/comptime/bitFloat : fun (bits: Nat) -> Type`,
  `/comptime/rangeInt : fun (lo: Int, hi: Int) -> Type`,
  `/comptime/rangeFloat : fun (lo: Float, hi: Float) -> Type`: construct
  fixed-width IEEE float and bounded numeric range types.
- `/comptime/embedFile path`: embeds the raw bytes of a file at compile time
  (resolving relative paths against the calling `.tess` source file via
  `SourceLoader` and recording the dependency for incremental cache
  invalidation) as `ptr 'Constant (array N [/attr/sentinel 0] U8)`, which
  coerces to `ptr 'Constant slice U8` and `/c/CStr`.
- `/comptime/embedAsset path`: compiles a pure declarative data file
  (`*.data.tess` / `*.asset.tess`) at compile time via `elaborateDataFile` +
  the canonical little-endian zero-copy packer and returns an aligned
  `ptr 'Constant T` directly into the constant data segment; on a pre-built
  `.tesspack` bundle, validates the bundle at compile time and returns a
  zero-copy `/asset/PackView 'Constant`. Records embedded file and transitive
  schema module dependencies for incremental caching.

### `/ctrl/*` — Control Flow, Errors & Standard Effects

Combines compiler intrinsics with `base/ctrl.tess`.

#### `/ctrl` Compiler Intrinsics
- `Unwind : Effect(E: Type)`: built-in exception unwinding effect.
- `Return : Effect(T: Type)`: normal-return interception effect in `where`
  blocks.
- `Cont : fun Reply: Type, Result: Type -> Type`: directly callable one-shot
  (affine, non-escaping) delimited continuation handle used to declare and
  handle resumptive effect operations.
- `Error : Type`: `struct { .tag: Symbol, .msg: ptr 'Constant slice U8 }`.
- `Reject : Effect`: alias for `/ctrl/Unwind ()`.
- `BuiltinEffects : Row`:
  `[/ctrl/Unwind /ctrl/Error, /ctrl/Reject, /mem/Read 'Shared, /mem/Write 'Shared, /host/Interop]`.
- `fail : fun (erase tag: Symbol, msg: ptr 'Constant slice U8) -> Never with [/ctrl/Unwind /ctrl/Error]`.
- `assert : fun (erase tag: Symbol, cond: Bool, msg: ptr 'Constant slice U8) -> () with [/ctrl/Unwind /ctrl/Error]`.
- `branchHint : fun (erase hint: enum { .likely, .unlikely }) -> ()`: optimizer
  branch likelihood hint.

#### `/ctrl` Standard Library Exports
- `Err : Effect`: shorthand alias for `/ctrl/Unwind /ctrl/Error`.
- `Failure : Row`: `[Err, /ctrl/Reject]`.
- `Result E T`: `newtype union [/attr/tagged] { .okay: T, .error: E }` with
  methods:
  - `.isOkay () -> Bool`, `.isError () -> Bool`
  - `.unwrap () -> T with [/ctrl/Unwind E]`
  - `.unwrapOr fallback -> T`
- `try`: variadic wrapper
  `fun f: (fun ...I: Pack -> $O with [/ctrl/Unwind $U, ...$Rest]), ...args: I -> Result U O with Rest`,
  converting `/ctrl/Unwind U` into `.error u` and normal returns into `.okay o`.
- `Some`: polymorphic pattern extractor
  `patt x: opt $T -> T with [/ctrl/Reject]`.
- **Standard algebraic effects:**
  - `State T`: tail-resumptive state (`get : fun -> T`,
    `put : fun v: T -> ()`).
  - `Fail E`: aborting failure (`fail : fun code: E -> Never`).
  - `Yield T`: one-shot WasmFX generator
    (`emit : fun v: T, k: /ctrl/Cont Bool $R -> R`).

### `/mem/*` — Memory, Slices, Alignment & Containers

Combines compiler intrinsics with the `/mem` standard library module (`base/mem.tess`).

#### `/mem` Compiler Intrinsics
- `Read : Effect(R: Region)`, `Write : Effect(R: Region)`,
  `EndRegion : Effect(R: Region)`.
- `EndRegion/end : fun -> () with [/mem/EndRegion $R]`.
- `ReadWrite : fun R: Region -> Row`: returns `[/mem/Read R, /mem/Write R]`.
- `Alignment/page`: target page alignment (`4096`) with
  `.alignFwd : fun n: $T -> USize`.
- `move : fun dst: ptr $R_dst slice $T, src: ptr $R_src slice T -> () with [/mem/Write R_dst, /mem/Read R_src]`:
  overlap-safe bulk copy (lowers to MIR `mem_copy`; traps in `.safe` if
  lengths differ). `moveChecked` unwinds `/ctrl/Reject` instead of trapping.
- `Map/map`, `Map/unmap`, `Map/protect`: virtual-memory mapping primitives
  (backed by `tess_rt/vmem_*`; `map`/`protect` unwind `/ctrl/Error`).

#### `/mem` Standard Library Exports

| Export | Signature | Effects |
|---|---|---|
| `len`, `isEmpty` | `fun s: ptr $R slice $T -> USize / Bool` | `[]` |
| `alignForward`, `alignBackward`, `isAligned` | `fun addr_val: USize, alignment: USize -> USize / Bool` | `[]` |
| `copy`, `copyChecked` | `fun dst: ptr $R_dst slice $T, src: ptr $R_src slice T -> ()` | `[/mem/Write R_dst, /mem/Read R_src]` (`copyChecked` adds `/ctrl/Reject`) |
| `fill` | `fun dst: ptr $R slice $T, value: T -> ()` | `[/mem/Write R]` |
| `eql`, `startsWith`, `endsWith` | `fun a: ptr $R1 slice $T, b: ptr $R2 slice T -> Bool` | `[/mem/Read R1, /mem/Read R2]` |
| `indexOf` | `fun haystack: ptr $R slice $T, needle: T -> opt USize` | `[/mem/Read R]` |
| `sort` | `fun slice: ptr $R slice $T, less: (fun a: T, b: T -> Bool with [...$Eff]) -> ()` | `[/mem/ReadWrite R, ...Eff]` |

- **`BoundedArray T N`:** Inline fixed-capacity growable array
  (`struct { .buffer: array N T, .count: U32 }`), usable in `local` frames with
  zero heap/vmem allocation.
  - Members: `empty`, `.len`, `.isEmpty`, `.clear`, `.append`
    (`[/mem/ReadWrite R, /ctrl/Reject]`), `.pop` (`-> opt T`), `.get`, `.set`,
    `.slice` (`-> ptr R slice T`), plus `/ops/Index` (`arr[i]`).
- **`VArray R T N`:** Virtual-memory backed dynamic array mapped into region `R`
  with maximum capacity `N` (grows by doubling from `min(N, 1024)`).
  - Members: `empty`, `.len`, `.isEmpty`, `.clear`, `.deinit`
    (`[.../mem/ReadWrite R2, /mem/EndRegion R]`), `.ensureCapacity`,
    `.addSlots`, `.delSlots`, `.insert`, `.remove`, `.append`, `.pop`, `.get`
    (supports `Selection R T S` indexing & slicing), `.slice`.
- **`ArrayList R T`, `HashMapCustom`, `HashMap R K V with [/hash/Hash K]`:**
  Allocator-backed dynamic array (`impl /ops/Index`), custom-hash map, and
  interface-constrained open-addressing hash map (`.get`, `.getPtr`,
  `.getOrPut`, `.put`, `.remove`, `.contains`).
- **`BitSet R`:** Growable dense bitset backed by `ArrayList R U64` (`empty`,
  `initCapacity`, `deinit`, `clear`, `bitCapacity`, `ensureBits`, `isSet`,
  `set`, `unset`, `toggle`, `count`, `unionWith`, `intersectWith`).
- **`FreeListAllocator R` & `WasmAllocator`:** Boundary-tag coalescing
  segregated free-list allocator (`initRegion`, `initSlice`, `extendRegion`,
  `usedBytes`, `freeBytes`, `.run` discharging `/mem/Alloc R`) and freestanding
  Wasm32 linear-memory 0 allocator (`WasmAllocator`, `.run` discharging
  `/mem/Alloc 'Shared`) backed directly by `/instr/wasmHeapBase`,
  `/instr/wasmMemorySize`, and `/instr/wasmMemoryGrow` with zero Wasm imports.
- **`StringInterner R` & `InternId`:** Contiguous arena-backed byte-slice
  interner with region-polymorphic `.intern` / `.lookup` and $O(1)$ `.get`
  (`InternId` implements `/hash/Hash`).

### `/math/*` — Math Constants, Float Ops & Integer Helpers

Defined in `base/math.tess`. All functions are pure (`with []`).

| Category | Exports |
|---|---|
| **Constants (`Float`)** | `pi`, `tau`, `e` |
| **Polymorphic comparisons** | `min`, `max`, `clamp (x: $T, lo: T, hi: T) -> T` |
| **Polymorphic float/math wrappers** | `abs`, `floor`, `ceil`, `round`, `trunc`, `sqrt`, `rsqrt`, `sin`, `cos`, `tan`, `exp`, `exp2`, `log`, `log2`, `pow`, `fma (a: $T, b: T, c: T) -> T`, `isNan (x: $T) -> Bool`, `isInf (x: $T) -> Bool`, `radians`, `degrees`, `fract`, `lerp`, `mix`, `step`, `smoothstep` |
| **Generic SIMD linalg (`vec $N $T`)** | `Vec2..4` (`F32`), `DVec2..4` (`F64`), `IVec2..4` (`I32`), `UVec2..4` (`U32`), constructors `vec2..uvec4`, `splat`, `dot`, `lengthSq`, `length`, `distanceSq`, `distance`, `normalize`, `normalizeFast`, `reflect`, `refract`, `cross`, `Mat2`, `Mat3`, `Mat4`, `Quat` |
| **Integer utilities** | `divCeil (U32, U32) -> U32`, `divCeil64 (U64, U64) -> U64`, `gcd (U32, U32) -> U32`, `lcm (U32, U32) -> U32`, `isPowerOfTwo (n: $T) -> Bool`, `log2Int (U32) -> U32`, `nextPowerOfTwo (U32) -> U32`, `minInt (erase T: Type) -> T`, `maxInt (erase T: Type) -> T` |

### `/fixed/*` — Pure-Integer Fixed-Point Math & Linear Algebra

Defined in `base/fixed.tess`. Freestanding, float-free deterministic fixed-point
arithmetic across `x86_64`, `aarch64`, and `wasm32`:

- **Generic fixed-point type (`Fixed S Frac`):** Parameterized by signed or
  unsigned backing integer `S` and fractional bit count `Frac`, with standard
  aliases `Q16_16`, `Q24_8`, `Q2_30`, `Q32_32`, `Q48_16`, `UQ16_16`, and
  `UQ32_32`.
- **Arithmetic & conversions:** Trapping, saturating, wrapping, and checked
  operations (`add`, `sub`, `mul`, `div`, `rem`, `neg`, `abs`, `floor`, `ceil`,
  `round`, `trunc`, `fract`, `lerp`, `clamp`), plus integer/decimal conversion
  and pure-integer `/io/Format` and `/hash/Hash` instances.
- **Pure-integer roots & transcendentals:** 128-bit Q2.62 `sqrt`, `rsqrt`,
  `sin`, `cos`, `tan`, `atan`, `atan2`, `exp`, `log`, and `pow` with zero
  floating-point instructions.
- **Fixed-point linear algebra:** Generic `Vec2`, `Vec3`, `Vec4`, and `Quat`
  over any `Fixed S Frac`.

### `/bits/*` — Bit-Manipulation, Alignment, Endian, LEB128 & Byte Cursor

Defined in `base/bits.tess`:

- **Shifts & rotations:** `bshlWrap`, `bshrWrap`, `rotl`, `rotr` (`fun a: $T, b: T -> T`).
- **Bit counting & alignment:** `clz`, `ctz`, `popcnt` (`fun a: $T -> T`), `alignUp` (`fun v: $T, align: T -> T`).
- **Bitmask flags:** `hasFlag`, `hasAllFlags` (`fun flags: $T, mask: T -> Bool`), `clearFlag` (`fun flags: $T, mask: T -> T`).
- **Endian & LEB128 codecs:** `readLeU16`/`U32`/`U64`, `writeLeU16`/`U32`/`U64`, `readBeU16`/`U32`/`U64`, `writeBeU16`/`U32`/`U64`, `appendLeU16`/`U32`/`U64`, `appendBeU16`/`U32`/`U64`, `appendUleb128`, `appendSleb128`, and bounds-checked cursor `ByteReader R` (`init`, `remaining`, `isAtEnd`, `readBytes`, `readU8`, `readLeU16`/`U32`/`U64`, `readBeU16`/`U32`/`U64`, `readUleb128`, `readSleb128`).

### `/hash/*` — Hashing, `Hash` Interface & SHA-256

Defined in `base/hash.tess`:

- **FNV-1a & mixing:** `fnv_offset`, `fnv_prime`, `mixU64`, `fnvMixByte`, `fnvMixU32`, `fnvMixU64`, `fnv1aBytes` (`with [/mem/Read R]`), `fnv1aValue`.
- **`Hash` interface:** `hash : fun self: Self -> U64` (used by `/mem/HashMap`), with built-in instances for scalars and slices.
- **SHA-256:** `Sha256Digest` (`array 32 U8`), `Sha256Hex` (`array 64 U8`), streaming `Sha256` state, plus one-shot `sha256Bytes` and `sha256Hex` (`with [/mem/Read Rd]`).

### `/c/*` — C ABI Interop & Allocator

Defined in `base/c.tess` for native C FFI (`external "c"`):

- **Types & raw libc imports:** `CStr` (`opt ptr 'C buffer [/attr/sentinel 0] U8`), `malloc`, `calloc`, `realloc`, `free`, `memcpy`, `memset`, `memcmp`, `strlen`, `strcmp`, `puts`.
- **Pointer & C-string helpers:** `asCPtr`, `asCOpaque`, `cStr`, `cStrToSlice`, `cStrEql`.
- **Allocator:** `CAllocator R` (`.run` discharging `/mem/Alloc R`), `cAllocator R`, and default `c_allocator : CAllocator 'C`.

### `/asset/*` — Pure-Tess Declarative Data Files, Zero-Copy Relative Types & `.tesspack`

Defined in `base/asset.tess` (freestanding across `x86_64`, `aarch64`, and `wasm32`):

- **Pure-Tess data files (`*.data.tess`, `*.asset.tess`, unifying `package.tess` and `*.bindgen.tess`):** Consist of zero or more leading pure `=` bindings (module aliases, constants, pure helpers) followed by a single root expression. Strict data purity forbids `external`, `shared`, escaping `local` places, runtime effects, and non-data root types (`ptr`, `slice`, `buffer`, `USize`/`ISize`, closures, untagged unions, comptime kinds, or untyped `Table` on typed asset files). String literals `"..."`, list literals `[...]`, and `"res://..."` URI literals check directly against `/asset/RelStr`, `/asset/RelSlice T`, and `/asset/Handle T` (and single-level `opt` wrappers thereof). Supported natively by `tess check`, `tess fmt`, `tess pack`, `tess lsp` (hover, go-to-definition, multi-line field/tag completion, manifest key completion, and diagnostics), `/build/Builder.addAssetPack`, and `/tess/embed` (`compileDataFile`, `compileDataSource`, `compileAssetPack`).
- **Target-neutral 8-byte types:**
  - `AssetId` (`newtype U64`, align 8): deterministic FNV-1a 64-bit hash of normalized virtual paths (stripping optional `"res://"` and leading slashes, normalizing `\` → `/`; `0` reserved for `invalid`).
  - `Handle T` (`newtype struct { .id: AssetId }`, 8 bytes, align 8): phantom-typed asset reference whose `/refl/layoutHash` discriminates nominal targets while remaining identical across `x86_64` and `wasm32`.
  - `RelStr` (`newtype struct { .rel_off: I32, .len: U32 }`, 8 bytes, align 4) and `RelSlice T` (`newtype struct { .rel_off: I32, .len: U32 }`, 8 bytes, align 4): self-relative byte-offset pointers (`asSlice`, `asSliceChecked`, `get`) whose `/refl/layoutHash` discriminates element type `T`.
- **`.tesspack` v1 binary format & `PackView R`:** Canonical little-endian bundle with a 32-byte header (`"TESSPACK"`, version `1`, flags `0`, `entry_count`, `dir_offset`, `total_size`, `max_align`), a 40-byte-per-entry directory sorted by `(path_hash, path)`, NUL-terminated path table, and `data_align`-aligned payloads. `PackView.open` validates the header and directory in place with zero allocations; `getTyped T path` and `getTypedByHandle T h` verify `kind == .typed_data`, `/refl/layoutHash T`, root size, and in-memory alignment before returning a zero-copy `ptr R T`.

### `/gpu/*` — SPIR-V Barriers, Sampling & Inline Shader Reflection

Defined in `base/gpu.tess` for standalone and inline `spirv32` / `spirv64` shaders (vector types, constructors `vec2`..`uvec4`, and vector math live directly in `/math/*`):

- **Synchronization, pointers, textures, storage images & atomics:** `workgroupBarrier`, `storageBarrier`, `DevicePtr`, `DeviceBuf`, `Image2D`, `StorageImage2D`, `Sampler`, `sample2d`, `sample2dLod`, `imageLoad`, `imageStore`, `atomicAdd`, `atomicMin`, `atomicMax`, `atomicExchange`, `atomicCAS`.
- **Inline shader reflection & erasure:** `ShaderTarget`, `ShaderStage`, `BindingKind`, `StageDesc`, `BindingDesc`, `PushConstantDesc`, runtime `ShaderBlob` (`name`, `target`, `spirv: ptr 'Constant slice U32`, `stages`, `bindings`, `push_constant`, `manifest_json`, `spv_hash`), and comptime-typed `Shader PC BindingTypeFn HasBindingFn HasStageFn` (`PushConstant`, `bindingType set bind`, `hasBinding set bind`, `hasStage stage`, `.blob`, plus implicit `Shader <: ShaderBlob`).
- **Inline `shader [attrs].` units:** Hard keyword `shader` (auto-degrades after `.`, `'`, `/`) opens a lexical child scope inheriting enclosing pure structs/constants/helpers while rejecting CPU/Wasm runtime captures. Defaults to `.spirv32` (opt-in `[/attr/target .spirv64]`), lowers through the GPU pipeline (`optimizeForGpu` → `verify_gpu` → `spv/emitter` → `spv/manifest`) with original source spans, materializes 4-byte-aligned SPIR-V words and reflection tables as `'Constant` data segments, and registers public/named inline shaders in the `tess.shaders` (`TSSH` v1) Wasm custom section and `.tess-abi.json` `"shaders"` summary.

### `/unicode/*` — Unicode 18.0.0 Encoding, Properties, Width, Graphemes & Normalization

Defined in `base/unicode.tess` with compact binary 3-stage lookup tables (`base/unicode_data/*.bin`, embedded via `/comptime/embedFile`) generated from the official Unicode 18.0.0 UCD (`tess build unicode-gen`):

- **UTF-8 & UTF-16:** `unicode_version`, `isScalar`, `DecodedCp`, `utf8SeqLen`, `utf8CodepointLen`, `decodeUtf8`, `encodeUtf8`, `appendUtf8`, `isValidUtf8`, `countCodepoints`, `Utf8Iter` / `utf8Iter`, `isSurrogate`/`isHighSurrogate`/`isLowSurrogate`, `decodeSurrogatePair`, `utf16LenForCodepoint`, `utf16Len`, `encodeUtf16`, `decodeUtf16`.
- **Categories & properties:** `GeneralCategory` (all 30 UCD categories), `generalCategory`, `isXidStart`, `isXidContinue`, `isWhitespace`, `isDefaultIgnorable`, `isControl` (`C*`), `isLetter`, `isUppercase`, `isLowercase`, `isTitlecase`, `isMark`, `isNumber`, `isDecimalDigit`, `isPunctuation`, `isSymbol`, `isSeparator`, plus ASCII radix helpers.
- **Case & display width:** `toUpper`, `toLower`, `toTitle`, `caseFold`, `eqlIgnoreCase`, and UAX #11 `charWidth` / `strWidth`.
- **UAX #29 grapheme clusters & normalization:** `GraphemeBreak`, `graphemeBreak`, `GraphemeIter` / `graphemeIter`, `graphemeCount`, `combiningClass`, `normalizeNfd`, and `normalizeNfc` (including Hangul algorithmic decomposition/composition).

### `/str/*` — Strings, ASCII & Numeric Parsing/Formatting

Defined in `base/str.tess`:

| Category | Exports | Effects |
|---|---|---|
| **Allocation** | `concat (R, a, b)` (`-> ptr R slice U8`, caller frees via `/mem/free`) | `[/mem/Read R1, /mem/Read R2, /mem/ReadWrite R, /mem/Alloc R, /ctrl/Err]` |
| **Queries** | `len`, `isEmpty` (`[]`); `eql`, `cmp`, `startsWith`, `endsWith`, `indexOf`, `contains` (`[/mem/Read R1, /mem/Read R2]`); `indexOfByte` (`[/mem/Read R]`) | See left |
| **ASCII (`U8`)** | `isDigit`, `isHexDigit`, `hexDigitLower`, `hexDigitUpper`, `parseHexDigit`, `isUpper`, `isLower`, `isAlpha`, `isAlphanumeric`, `isWhitespace`, `toLower`, `toUpper` | `[]` |
| **Trimming** | `trimStart`, `trimEnd`, `trim` (`ptr R slice U8 -> ptr R slice U8`) | `[/mem/Read R]` |
| **Checked numeric parsing** | `parseU32`, `parseU64`, `parseI32`, `parseI64`, `parseHexU64`, `parseF64` (`ptr R slice U8 -> U32/U64/I32/I64/F64`): unwinds `/ctrl/Reject` on empty input, invalid syntax, or overflow | `[/mem/Read R, /ctrl/Reject]` |
| **Buffer formatting** | `formatInt`, `formatUInt`, `formatHex`, `formatHexUpper`, `formatRadixU64`, `formatRadixU256`, `formatI256`, `formatU256`, `formatF64`, `formatF64Fixed`, `formatF64Exp` (`fun buf: ptr $R slice U8, v: ... -> ptr R slice U8`): stack-buffer formatting into caller buffer; unwinds `/ctrl/Reject` if `buf` is too small | `[/mem/ReadWrite R, /ctrl/Reject]` |

### `/io/*` — Algebraic Byte-Stream Effects (`In` / `Out`) & Value Formatting

Defined in `base/io.tess`:

- **Split symbol-tagged ambient stream effects:**
  - `In (Tag: Symbol)` (`readChunk : fun (max_len: U8) -> Chunk`) and
    `Out (Tag: Symbol)` (`writeChunk : fun (chunk: Chunk) -> ()`), using
    stack-passed 64-byte `Chunk` values so handlers remain region-agnostic.
  - Standard stream tags: `'Stdin`, `'Stdout`, `'Stderr`, `'Log`, `'Fmt`.
  - Top-level helpers over `Out Tag`: `write`, `writeByte`, `writeLine`,
    `writeInt`, `writeUInt`, `writeHex`, `writeF64`, `writeRepeat`,
    `writeSpaces`, `printVal`, `printlnVal`.
  - Top-level helpers over `In Tag`: `read`, `readAll`, `readNoEof` (unwinds
    `/ctrl/Reject`), `readByte` (`-> opt U8`), and `readAllAlloc R Tag`
    (drains into an allocator-backed slice via ambient `/mem/Alloc R`).
  - Scoped handler helpers: `withStdout`, `withStderr`, `withStdin`,
    `withArrayListOut`, `withSliceIn`, plus `host_stdin`, `host_stdout`, and
    `host_stderr`.
- **Value formatting (`Format`) & staged compile-time formatting (`*Fmt`):**
  - `Format` interface (`Effects : Row = []`, `format : fun self: Self -> () with [Out 'Fmt, ...Effects]`),
    default instances for all scalar, range, deterministic float, pointer (`str R`, C-string, byte array, and address formatting), and `opt T` types,
    compile-time deriver `Format.derive` / `deriveFormat`, and `toStringAlloc`.
  - Pure-Tess compile-time-checked formatting built on `erase` format strings, variadic `Pack` indexing, and `/comptime/compileError`:
    `fmt Tag fmt_str args...`, `fmtLine Tag fmt_str args...`, zero-alloc truncating `bufFmt buf fmt_str args...`, overflow-checked `bufFmtChecked buf fmt_str args...` (`with [/ctrl/Reject]`), `allocFmt R fmt_str args...`, `appendFmt list fmt_str args...`, `printFmt` / `printlnFmt`, and `Stdout`/`Stderr` `.printFmt`/`.printlnFmt`.
    Supports `{{`/`}}` literal braces, `{}` sequential and `{0}` positional indexing (reordering/reuse allowed; unused arguments rejected), and `[[fill]align][sign][#][0][width][.precision][type]` specifiers (`d`, `x`, `X`, `b`, `o`, `f`, `e`, `E`, `c`, `p`, `s`) validated against argument types at compile time with zero runtime format-string parsing.
- **Buffered, growable & host streams:**
  - `BufWriter RBuf Tag` (`bufWriter`, `flush`, `.writeAll`, `.runOut`),
    `BufReader RBuf Tag` (`bufReader`, `readLine`, `.read`, `.runIn`),
    `ArrayListWriter RList RPtr` (`arrayListWriter`, `.runOut`),
    `FixedBufferStream RBuf` (`.write`, `.read`, `.runOut`, `.runIn`).
  - Direct host handles: `Stdin` / `stdin`, `Stdout` / `stdout`, `Stderr` /
    `stderr` (each with `.runIn`/`.runOut` and direct methods), plus
    convenience `print` / `println` (`with [/mem/Read R, /host/Interop]`).

### `/fs/*` — Split Effect-First Filesystem (`FsRead` / `FsWrite`)

Defined in `base/fs.tess`:

- **Split ambient capability effects:**
  - `FsRead (R: Region)` (`statRaw`, `openReadRaw`, `readRaw`, `closeReadRaw`,
    `cwdRaw`, `realpathRaw`, `listDirRaw`): read-only filesystem capability
    targeting buffer region `R`.
  - `FsWrite (R: Region)` (`openWriteRaw`, `writeRaw`, `closeWriteRaw`,
    `renameRaw`, `removeRaw`, `mkdirRaw`): write-only filesystem capability
    targeting buffer region `R`.
  - Read and write permissions are strictly separated at the type/effect-row
    level; a function requesting `FsRead R` cannot invoke `FsWrite R` operations
    (and vice versa).
- **Streaming file handles:**
  - `FileReader R` (`.read`, `.readAll`, `.readByte`, `.runIn` discharging
    `/io/In Tag`) and `FileWriter R` (`.write`, `.writeAll`, `.runOut`
    discharging `/io/Out Tag`).
  - Scoped RAII helpers: `withReader` and `withWriter` open a handle, pass a
    `FileReader R` / `FileWriter R` to the callback, and guarantee `defer`
    cleanup on normal exit or unwind.
- **High-level helpers:**
  - `stat`, `exists`, `mtimeNs`, `cwd`, `realpath`, `readDirPacked` +
    `DirIter`/`dirIter` (`with [FsRead R, ...]`), `readFile` (allocates contents
    via ambient `/mem/Alloc R`), `writeFile`, `writeBytes`, `rename`, `remove`,
    `mkdir` (creates missing parent directories), `chmod`, `setExecutable`,
    `symlink` (idempotently replaces existing links), `copyFile`, `removeTree`,
    and `copyDirRecursive`.
  - Pure path helpers: `pathIsAbsolute`, `pathDirname`, `pathBasename`,
    `pathExtension`, and `pathJoin`.
- **Handlers:**
  - `HostFsRead R` / `hostFsRead R` and `HostFsWrite R` / `hostFsWrite R`:
    backed by handle-based `tess_rt/fs_*` shims (with growable file handle
    tables on both native and Wasmtime).
  - `MemoryFs R`: in-memory virtual filesystem with `.putFile`, `.deinit`, and
    strictly separate `.runRead` and `.runWrite` handlers for deterministic
    testing.

### `/process/*` — Effect-First Subprocess Execution

Defined in `base/process.tess`:

- **Ambient capability effect:** `Process (R: Region)` with `runRaw` (exit code)
  and `runCaptureRaw` (exit code + captured stdout/stderr into region `R`).
- **Command builder & captured output:** `Command R` (`.init`, `.deinit`,
  `.arg`, `.setCwd`, `.setEnv`, `.unsetEnv`, `.setStdin`, `.run`, `.runChecked`,
  `.runCapture`, `.runCaptureSized`, `.runExt`, `.runExtChecked`,
  `.runCaptureExt`, `.runCaptureExtSized`, `.runTimed`, `.spawnToFile`),
  `CapturedOutput R` (`.exit_code`, `.stdout`, `.stderr`, `.deinit`),
  `TimedRunResult` (`.exit_code`, `.wall_ns`, `.max_rss_kb`), and `Child`
  (`.wait`, `.kill`).
- **Handlers:** `HostProcess R` / `hostProcess R` (backed by `tess_rt/proc_run`
  and `tess_rt/proc_run_capture`) and deterministic `MockProcess R`
  (`.setNextExit`, `.setNextStatus`, `.setNextOutput`, `.lastPackedArgv`).

### `/time/*` — 128-bit Monotonic & Wall-Clock Time

Defined in `base/time.tess` with overflow-free `I128` nanosecond precision (handling dates far before 1970 and well past 2262 without UB):

- **Value types:**
  - `Duration` (signed `I128` nanoseconds): `zero`, `fromNs`, `fromUs`, `fromMs`,
    `fromSecs`, `fromSecsF64`, `asNs`, `asUs`, `asMs`, `asSecsF64`, `add`,
    `sub`, `subSaturating`, `mul`, `div`, `neg`, `abs`.
  - `Instant` (monotonic `I128` nanoseconds): `fromNs`, `asNs`, `since`, `add`,
    `sub`, `lt`, `le`, `eq`.
  - `Timestamp` (Unix epoch `I128` nanoseconds): `epoch`, `fromNs`, `fromSecs`,
    `asNs`, `asSecs`, `since`, `add`, `sub`.
- **Ambient effects & handlers:**
  - `Clock` (`nowNs : fun -> I128`), `WallClock` (`wallNowNs : fun -> I128`),
    convenience `now ()`, `elapsed since`, `wallNow ()`, `wallNowNs ()`.
  - `HostClock` / `host_clock` (backed by `tess_rt/clock_now_parts`),
    `HostWallClock` / `host_wall_clock` (backed by `tess_rt/clock_wall_parts`),
    `FixedClock`, `FixedWallClock`, and `StepClock`.

### `/thread/*` — Multi-Threading, Atomics, Sync Primitives & Thread Affinity

Defined in `base/thread.tess` on top of C11 atomics, POSIX/Win32 OS threads, and kernel futex primitives (`SYS_futex` on Linux, 64-bucket `pthread_cond`/`SRWLOCK` fallback on macOS/Windows):

- **Atomics:** `MemoryOrder` (`.relaxed`, `.acquire`, `.release`, `.acq_rel`, `.seq_cst`), `CasResult T`, `atomicFence`, and `Atomic T` (`newtype private T` for 1/2/4/8-byte scalars and thin pointers with `.init`, `.load`, `.store`, `.swap`, `.compareExchange`, `.tryCompareExchange`, `.fetchAdd`, `.fetchSub`, `.fetchAnd`, `.fetchOr`, `.fetchXor`).
- **Futex-backed synchronization:** `futexWait`, `futexWake`, `Mutex T` (`.withLock`, `.tryWithLock`, `.lockRaw`/`.unlockRaw`, unlocking automatically on `unwind`), `Condvar` (`.wait`, `.waitTimeout`, `.notifyOne`, `.notifyAll`), `RwLock T` (`.withRead`, `.withWrite`), `Once` (`.callOnce`, `.isCompleted`), `Barrier` (`.wait`), `Semaphore` (`.acquire`, `.tryAcquire`, `.release`), and bounded MPMC `Channel R T` (`.init`, `.deinit`, `.send`, `.trySend`, `.recv`, `.tryRecv`, `.close`, `.isClosed`).
- **OS threads & scoped threads:** `ThreadId`, `currentId ()`, `isMainThread ()`, `yieldNow ()`, `availableParallelism ()`, `ThreadEffects`, `JoinHandle Ret` (`.join`, `.detach`), `spawn` (rejects foreign `Affinity` and stack-local regions at compile time), and `Scope R Borrow` / `scope` (borrows caller region `Borrow` safely and joins all children in `defer`).
- **Compile-time thread affinity:** `Affinity = effect Tag: Symbol.` with `onMainThread` (verifies `isMainThread ()` once and discharges `Affinity 'Main`) and `spawnAffined Tag` (discharges `Affinity Tag` on a dedicated OS thread).

### `/async/*` — Colorless Async I/O & Structured Concurrency

Defined in `base/async.tess` on top of one-shot `/ctrl/Cont` effects and OS readiness polling (`poll`/`epoll`/`kqueue`):

- **Colorless `Async` effect:** `FdWait`, `SuspendReason` (`.yield_now`, `.sleep_until`, `.fd_read`, `.fd_write`), `WakeResult` (`.ready`, `.timed_out`, `.cancelled`), `Async` effect (`suspend`), `AsyncEffects`, `yieldNow`, `sleep`, `sleepUntil`, `waitReadable`, `waitWritable`, and composable `withTimeout` (abandons `/ctrl/Cont` on timeout so `defer` and `unwind defer` execute in LIFO order).
- **Executors & structured concurrency:** `blockOn` (zero-allocation single-task event loop preserving caller `Affinity`), `Nursery R` / `nursery` (cancels and wakes sibling tasks on failure, triggering `unwind defer` via continuation abandonment, and joins all children on exit), `race`, `join2`, and `ThreadPool R` (fixed worker pool over `/thread/Channel`).
- **Non-blocking I/O & readiness polling:** `Pipe` (`.init`, `.deinit`, `.tryRead`, `.tryWrite`, `.readAsync`, `.writeAsync`) and `Poller` / `PollEvent` (`POLL_READ`, `POLL_WRITE`, `POLL_ERROR`).

### `/json/*` — Streaming Scanner, Flat DOM & Writer

Defined in `base/json.tess`:

- **Pull scanner (zero-allocation):** `Scanner R` / `scanner src`, `Token`,
  `TokenKind`, `.next ()`, and iterative `.skipValue ()` (64-level nesting
  limit).
- **Flat single-`deinit` DOM:** `Document R` / `parse R src` (allocating flat
  node/item/entry/string arrays via ambient `/mem/Alloc R`, iterative 64-level
  parser with full string/Unicode `\uXXXX` unescaping), `NodeId`, `NodeKind`,
  `Node`, `.root`, `.kind`, `.isNull`, `.asBool`, `.asI64`, `.asU64`, `.asF64`,
  `.asStr`, `.arrayLen`, `.arrayGet`, `.objectLen`, `.getField`, `.deinit`.
- **Streaming writer helpers:** `writeNull`, `writeBool`, `writeInt`,
  `writeUInt`, and RFC 8259-escaped `writeString` targeting ambient `/io/Out Tag`
  (plus direct `ArrayList` helpers `writeNullBuf`, `writeBoolBuf`, `writeIntBuf`,
  `writeUIntBuf`, and `writeStringBuf`).

### `/markdown/*` — Pure-Tess CommonMark/GFM Renderer

Defined in `base/markdown.tess` (freestanding across native and `wasm32`):

- **Renderer (`render R src opts -> RenderedDoc R`):** Parses CommonMark and
  GitHub-Flavored Markdown (ATX/Setext headings with deterministic anchor slugs,
  fenced/indented code blocks with optional fence metadata, GFM tables,
  blockquotes, ordered/unordered/task lists, inline emphasis/code/links/images,
  and raw HTML passthrough when enabled) into HTML plus a nested Table of
  Contents (`RenderedDoc { .html, .toc }`).
- **Utilities:** `RenderOptions` (`toc_depth`, `external_links_blank`,
  `allow_raw_html`, `default_noplay`, CSS class hooks) and `appendHtmlEscaped`.

### `/ext/*` — Extension ABI Manifests, Capability Policies & Hook Chains

Defined in `base/ext.tess` (freestanding across `x86_64`, `aarch64`, and `wasm32`):

- **Wasm custom section readers:** `readCustomSection` (pure-Tess LEB128 Wasm binary parser), `readAbiSection` (`"tess.abi"`), `readShadersSection` (`"tess.shaders"`), `readModSection` (`"tess.mod"`), `ShaderSectionEntry`, `decodeShadersSection`, and `extractShadersFromWasm` (zero-copy decoding of `TSSH` v1 inline shaders).
- **Schema v1/v2 ABI manifest (`AbiManifest R`):** `parse`, `parseFromWasm`, `parseFromWasmOrJson`, `findExport`, `findImport`, `findCapability`, `findMemory`, `findShader`, `hasLifecycle`. Captures `"capabilities"`, `"memories"`, `"exports"`, `"imports"`, `"shaders"`, composite `layout_hash`, and standardized `"lifecycle"` hooks (`on_load`, `on_unload`, `on_reload`, `export_state`, `import_state`, compat `on_init`).
- **Declarative capability policy validation:** `CapPolicy` (`.allow`, `.deny`, `.mock`, `.attenuate`), `MemoryPolicy` (`.allow`, `.deny`, `.read_only`), `PolicySpec R` (per-capability policies, default policy, per-memory policies, expected `layout_hash`es), `ValidationReport R`, `validateManifest`, and `validateReload`.
- **Deterministic cross-boundary Hook Chains:** `HookPhase` (`.before`, `.around`, `.after`), `HookOrder` (`(dep_rank, priority, reg_seq)`), `HookPoint In Out`, `HookRegistry R` (`registerBefore`, `registerAround`, `registerAfter`, `removeOwner`, `invoke`), `HookNext = effect [/attr/abi "tess.hook"].` (`next`), `callNext`, and `GuestHookDispatch R` for re-entrant cross-Wasm `around` chains.

### `/testing/*` — Test Assertions

Combines compiler intrinsics (`expect`, `expectEqual`) with
`/testing` (`base/testing.tess`). All assertions unwind `/ctrl/Error` on
failure.

| Export | Signature | Effects |
|---|---|---|
| `expect` | `fun cond: Bool -> ()` | `[/ctrl/Err]` |
| `expectEqual` | `fun expected: $T, actual: T -> ()` | `[/ctrl/Err]` |
| `expectFalse` | `fun cond: Bool -> ()` | `[/ctrl/Err]` |
| `expectNotEqual` | `fun a: $T, b: T -> ()` | `[/ctrl/Err]` |
| `expectSliceEqual` | `fun expected: ptr $R1 slice $T, actual: ptr $R2 slice T -> ()` | `[/mem/Read R1, /mem/Read R2, /ctrl/Err]` |
| `expectEqualStrings` | `fun expected: ptr $R1 slice U8, actual: ptr $R2 slice U8 -> ()` | `[/mem/Read R1, /mem/Read R2, /ctrl/Err]` |
| `expectUnwind` | `fun f: (fun ...I -> $O with [/ctrl/Unwind $U, ...$Rest]), ...args: I -> ()` | `[/ctrl/Err, ...Rest]` |

### `/host/*` — Host Runtime, Dynamic Loading & Capability-Gated I/O

Combines compiler intrinsic `Interop : Effect` with
`/host` (`base/host.tess`). See
[Embedded Host Runtime (`tess_rt`) & Capability Model](#embedded-host-runtime-tess_rt--capability-model)
for host ABI and capability flags.

| Export | Signature | Effects | Capability / Error Tags |
|---|---|---|---|
| `stdinRead` | `fun buf: ptr $R slice U8 -> USize` | `[/mem/ReadWrite R, /host/Interop]` | Always allowed (`0` on EOF) |
| `argsCount` | `fun -> USize` | `[/host/Interop]` | Always allowed (args after `--`) |
| `arg` | `fun idx: USize -> ptr 'Constant slice U8` | `[/host/Interop]` | Always allowed (`""` if out of bounds) |
| `argv0` | `fun -> ptr 'Constant slice U8` | `[/host/Interop]` | Always allowed (native `argv[0]`) |
| `os` | `fun -> HostOs` | `[/host/Interop]` | Always allowed (`.linux`, `.macos`, `.windows`, `.unknown`) |
| `arch` | `fun -> HostArch` | `[/host/Interop]` | Always allowed (`.x86_64`, `.aarch64`, `.riscv64`, `.unknown`) |
| `cpuCount` | `fun -> USize` | `[/host/Interop]` | Always allowed (logical hardware threads, `>= 1`) |
| `exit` | `fun code: I32 -> ()` | `[/host/Interop]` | Always allowed (`code & 0xFF`) |
| `clockNow` / `clockNow128` | `fun -> I64` / `I128` | `[/host/Interop]` | Always allowed (monotonic ns) |
| `clockWallNs` / `clockWallNs128` | `fun -> I64` / `I128` | `[/host/Interop]` | Always allowed (Unix epoch UTC ns) |
| `sleepMs` | `fun ms: U64 -> ()` | `[/host/Interop]` | Always allowed |
| `isTty` | `fun fd: I32 -> Bool` | `[/host/Interop]` | Always allowed (`0` stdin, `1` stdout, `2` stderr) |
| `sandboxCanRead` / `Write` / `Env` / `Run` | `fun ... -> Bool` | `[/mem/Read R, /host/Interop]` | Query active native/Wasm capability policy |
| `envGet` | `fun key: ptr $R slice U8 -> ptr 'Constant slice U8` | `[/mem/Read R, /host/Interop, /ctrl/Err]` | `--allow-env`; unwinds `'PermissionDenied` or `'NotFound` |
| `readFile` | `fun path: ptr $R slice U8 -> ptr 'Constant slice U8` | `[/mem/Read R, /host/Interop, /ctrl/Err]` | `--allow-read`; unwinds `'PermissionDenied` or `'IoError` |
| `writeFile` | `fun path: ptr $R1 slice U8, data: ptr $R2 slice U8 -> ()` | `[/mem/Read R1, /mem/Read R2, /host/Interop, /ctrl/Err]` | `--allow-write`; unwinds `'PermissionDenied` or `'IoError` |
| `DynLibHandle` | `opt ptr 'C Opaque` | — | Opaque native dynamic library handle (`null` on load failure or `wasm32`) |
| `dlOpen` | `fun path: ptr $R slice U8 -> DynLibHandle` | `[/mem/Read R, /host/Interop]` | Native POSIX `dlopen(RTLD_NOW \| RTLD_LOCAL)` / Windows `LoadLibraryA`; returns `null` on `wasm32` |
| `dlSym` | `fun handle: DynLibHandle, symbol: ptr $R slice U8 -> opt ptr 'C Opaque` | `[/mem/Read R, /host/Interop]` | Native `dlsym` / `GetProcAddress`; returns `null` on `wasm32` or missing symbol |
| `dlClose` | `fun handle: DynLibHandle -> Bool` | `[/host/Interop]` | Native `dlclose` / `FreeLibrary`; returns `false` on `wasm32` or `null` handle |
| `dlError` | `fun dst: ptr $R slice U8 -> USize` | `[/mem/Write R, /host/Interop]` | Copy last platform loader error (`dlerror` / `FormatMessageA`) into `dst`; returns byte count |

### `/build/*` — Tier 2 Build Script API

Defined in `base/build.tess` for `.build = "build.tess"` (or
`.build = "build/main.tess"`) scripts linked from `package.tess`
([Hybrid Evaluation Model](#hybrid-evaluation-model)). Supports both the
default **native cached DAG build runner** (works in zero-dependency core
`tess`, cached under `.tess-cache/build/`) and the opt-in **Wasmtime sandboxed
build API** (`--sandbox` or `.build_sandbox = true` in `package.tess`).

- **Native DAG Build API (default, core `tess`):**
  - Entrypoint signature:
    `public build = fun b: ptr $R (/build/Builder R) -> () with (/build/NativeBuildEffects R).`
  - `NativeBuildEffects : Region -> Row`: `[/mem/ReadWrite R, /mem/Alloc R, /fs/FsRead R, /fs/FsWrite R, /process/Process R, /host/Interop, /ctrl/Err]`.
  - `Builder R`: `.step`, `.addTask`, `.addNamedTask`, `.addAssetPack`, `.dependOn`, `.aliasStep`,
    `.ctx`, `.printSteps`, `.execute` (topological DFS with 3-color cycle
    detection raising `'BuildCycle`).
  - `BuildCtx R`: `.rootDir`, `.outDir`, `.cacheDir`, `.compiler`, `.stdlibRoot`,
    `.stepName`, `.mode`, `.isVerbose`, `.hostOs`, `.hostArch`, `.cppStdLib`,
    `.resolveCc`, `.resolveCxx`, `.resolveAr`, `.option`, `.optionOr`,
    `.optionBool`, `.passthroughCount`, `.passthroughArg`, `.path`, `.outPath`,
    `.log`, `.isStaleOne`, `.writeFileIfChanged`, `.hasTool`, `.tessCmd`,
    `.addStdlibFlag`, `.runChecked`, `.buildCargoRelease`, `.collectFilesWithExt`,
    `.packAssets`.
- **Sandboxed Wasmtime API (`--sandbox` / `.build_sandbox = true` / 0-arg `build` compatibility form):**
  - **`Build`**: capability effect token (alias for `/host/Interop`).
  - **`BuildEffects : Row`**: `[Build, /ctrl/Unwind /ctrl/Error]`.

| Export | Signature | Effects | Error Tags |
|---|---|---|---|
| `log` | `fun msg: ptr $R slice U8 -> ()` | `[/mem/Read R, Build]` | — |
| `outDir` | `fun -> ptr 'Constant slice U8` | `[Build]` | — |
| `step` | `fun -> ptr 'Constant slice U8` | `[Build]` | none (`"default"` unless `tess build <step>`) |
| `readInput` | `fun rel_path: ptr $R slice U8 -> ptr 'Constant slice U8` | `[/mem/Read R, ...BuildEffects]` | `'PermissionDenied` (escapes project root), `'IoError` |
| `writeArtifact` | `fun (rel_path: ptr R1 slice U8, data: ptr R2 slice U8) -> ()` | `[/mem/Read R1, /mem/Read R2, ...BuildEffects]` | `'PermissionDenied` (escapes `out_dir`), `'IoError` |
| `compileWasm` | `fun (entry_rel: ptr R1 slice U8, out_rel: ptr R2 slice U8) -> ()` | `[/mem/Read R1, /mem/Read R2, ...BuildEffects]` | `'PermissionDenied` (escapes root/`out_dir`), `'BuildError` |

## Backend, MIR Optimizer & Codegen

> **Scope:** Compiler backend pipeline from closed Runtime MIR through the
> MIR optimizer, direct Wasm32 binary emitter, direct SPIR-V 1.6 GPU shader
> emitter and disassembler, default self-hosted native SSA backend, opt-in native C11
> backend, optional Binaryen `wasm-opt` and SPIRV-Tools `spirv-opt`/`spirv-val`
> post-passes, and the browser Playground optimization interface.

### Backend Pipeline Overview

```text
Core IR (monomorphized, staged, zonked)
  │
  ▼  Core -> MIR Lowering
Runtime MIR (arena-owned, closed types, explicit MemoryId/TagId/StackSlot)
  │
  ├───────────────────────────────────────┬───────────────────────────────────────┐
  │  wasm32                               │  spirv32 / spirv64                    │  native / x86_64 / aarch64
  ▼  optimizeModule                       ▼  optimizeForGpu                       ▼  optimizeModule
Optimized Runtime MIR                   GPU-Optimized Runtime MIR               Optimized Runtime MIR
  │                                       │                                       │
  ▼  verifyModule                         ▼  verifyGpuModule                      ▼  verifyModule
Verified Runtime MIR                    GPU-Legal Runtime MIR                   Verified Runtime MIR
  │                                       │                                       │
  ▼  Wasm32 Emitter                       ▼  SPIR-V Emitter                       ├─ default (`--backend=native`): Native SSA Backend (`granite/` + `mica/`)
Wasm32 Binary (multi-mem+EH+WasmFX+SIMD) SPIR-V 1.6 Binary (`.spv`)              │    → SSA IR (`.ssa`) → Direct `.o`/`.obj` (ELF64/Mach-O/COFF)
  │                                       │                                       │    → thin runtime `.c` + `${CC:-cc}` linker
  ▼  wasm-opt [none|O1..Oz]               ▼  spirv-opt [none|O|Os]                └─ opt-in (`--backend=c`): C11 Emitter
Final `.wasm` Binary                    Final `.spv` Binary                          → Deterministic C11 Source (`.c`)
  │                                       │                                          → `${CC:-cc}`
  ▼  wasmparser / wasm-opt (`--validate`) ▼  spirv-val (`--validate`)                → Native Exe / `.a` / `.so`/`.dylib`
```

**Design principles:**
- **`--debug` stays strictly 1-to-1 unoptimized:** Under `--debug`, MIR
  optimization is `.none`, Wasm emitter optimizations are disabled
  (`EmitOptions.optimize = false`), `wasm-opt` / `spirv-opt` are `.none`,
  and native C compilation uses `-O0 -g`. This keeps MIR, WAT, SPIR-V, SSA IR,
  and C dumps directly readable and predictable for debugging.
- **Zero external dependencies in the core backend:** The MIR optimizer and all
  four codegen backends (`wasm32`, `spirv`, `native` SSA + `mica/`, and `c`) are
  100% pure Tess and compile to freestanding `wasm32` for the browser
  Playground (`tess.wasm`, zero imports) and zero-dependency `tess-min` CLI
  builds, with no external C compiler backend, assembler, or vendored C codegen
  library required.
- **Exact `SafetyMode` preservation:** Every optimization pass and backend
  preserves `.safe` traps (overflow, div-by-zero, null/alignment checks, `0xAA`
  poison bool/optional checks) and `Reject` / `Unwind` exceptions identically to
  unoptimized execution.

### Runtime MIR Representation

Runtime MIR is a closed, target-aware, structured 3-address IR:

- **Region-owned tables:** `MirModule R` stores all finalized tables (`types`,
  `memories`, `tags`, `globals`, `data_segments`, `consts`, `functions`) and
  optimization rewrites in region `R`, freed as a unit on `deinit()`.
- **Dense typed handles:** `TypeId`, `MemoryId`, `TagId`, `GlobalId`, `DataId`,
  `ConstId`, `FuncId`, `LocalId`, `StackSlotId`, `RegionId`, `LabelId`,
  `InstId`.
- **Storage tiers:**
  - `InstId`: single-assignment temporaries grouped into lexically nested
    `Region`s (`insts`, `result: opt InstId`).
  - `LocalId`: non-addressable function parameters (`0..sig.params.len`) and
    body locals (`local_get` / `local_set`, plus EH/WasmFX catch/resume payload
    slots), with optional `range_bounds: opt IntBounds` metadata preserving
    `range_int` constraints without altering `MirTypeId` layout identity.
  - `StackSlotId`: addressable frame-allocated slots in `default_memory` (Memory
    `0`) accessed via `slot_addr`, also carrying optional `range_bounds` (plus
    `ret_range_bounds` on `MirFunction`).
- **Verifier:** `verifyModule` validates all handle bounds, type/memory
  agreement, lexical region/label scoping, and `exn_ref` non-escape.

### MIR Optimizer

#### Levels, Safety Invariants & Compaction

| Level (`--mir-opt`) | Pipeline |
|---|---|
| `none` (`0`, `off`) | No-op (module untouched). |
| `basic` (`1`) | Phantom-throws pruning → per-function local cleanup (`eh_opt` → `const_fold` → `sroa` → `mem_opt` → `interval` → `dce` to fixpoint) + module-level dead-function `dce`. |
| `full` (`2`) | Phantom-throws pruning → per-function local cleanup → structural `MirType` canonicalization + bisimulation ICF (`merge_funcs`) + `dce` → closure devirtualization & small-function inlining + post-inline local cleanup → SIMD128 loop auto-vectorization (Wasm32 and native Granite targets) + post-vec local cleanup → post-inline `merge_funcs` → module-level dead-function `dce`. |

- **Effect classification:** `instEffects` classifies every instruction into
  `reads_mem`, `writes_mem`, `may_throw`, `may_trap`, `control_flow`, and
  `wasmfx`. Pure/removable checks respect `mod.safety` (e.g., `mul_trap` is
  `may_trap = true` and is never deleted by DCE when unused, whereas `mul_wrap`
  is pure).
- **Body compaction (`compactBody` / `compactBodyFull`):** Rebuilds a
  `DefinedBody` into the module region, prunes unreachable `Region`s and their
  dead instructions, resolves transitive `InstId` substitutions, renumbers
  surviving `InstId`s, `LabelId`s, `RegionId`s, and unreferenced non-parameter
  `LocalId`s (when `num_params` is supplied) densely, drops unreferenced
  `StackSlot`s, and recomputes tight aligned `frame_offset`s and
  `frame_size_bytes`.
- **Per-pass verification:** Setting `OptOptions.verify_each_pass = true` runs
  `verifyModule` after every pass.

#### Pass 1 — Constant Folding, Algebraic Identities & CFG Pruning

The constant folder performs:

- **Overflow-safe scalar folding:** Folds `<= 64`-bit integer and `Bool`
  `unary`/`binary` operations. For `*_trap` and `*_checked` ops, folding only
  occurs when the exact `i128` result fits within the type's `[min, max]` range
  and division/remainder divisors are non-zero (and not `min / -1`), preserving
  runtime traps and `Reject` throws.
- **Algebraic identities:** `x + 0 → x`, `x - 0 → x`, `x * 1 → x`, `x * 0 → 0`,
  `x / 1 → x`, `x % 1 → 0`, `x & 0 → 0`, `x | 0 → x`, `x ^ 0 → x`, `!!x → x`,
  integer-only comparison negation `!(a < b) → a >= b` (and duals `<=`/`>`/`==`/`!=`,
  never applied to floating-point comparisons so IEEE-754 `NaN` semantics are
  preserved), and `select(const_bool, b, c) → b/c`.
- **Pointer arithmetic folding:** `ptr_offset(base, 0) → base`,
  `ptr_offset(ptr_offset(p, a), b) → ptr_offset(p, a + b)`, and
  `ptr_index(base, const_i, stride) → ptr_offset(base, const_i * stride)`.
- **Aggregate & DST projections:** `extract_field(make_struct(...), i)`,
  `extract_elem(make_array/make_vec(...), const_i)`,
  `slice_ptr`/`slice_len(make_slice(...))`,
  `opt_is_some`/`opt_unwrap_unchecked(opt_some/opt_none)`, and
  `union_tag(union_init(...))`.
- **Constant `if_expr` pruning:** Splices the taken region directly into its
  parent region when `cond` is a known `const_bool`, leaving the dead branch for
  DCE.

#### Pass 2 — Function & Module Dead Code Elimination

Dead code elimination operates at two scopes:

- **Function-level (`dce.runFn`):**
  1. Truncates unreachable instructions after unconditional terminators (`br`,
     `ret`, `trap`, `unreachable_hint`, `throw`, `throw_ref`).
  2. Drops write-only `local_set` instructions whose `LocalId` has zero
     `local_get` reads and is not bound by a `Label` catch/resume slot.
  3. Runs a backward liveness worklist from reachable region results and
     non-removable instructions, then compacts via `util.compactBody`.
  4. Iterated to fixpoint (up to 4 iterations) so cascading dead locals (e.g. a
     devirtualized closure local) are eliminated.
- **Module-level (`dce.runModule`):**
  - BFS reachability from roots (`entry_func`, `visibility == .public`,
    `visibility == .test_vis`, and `ConstValue.func_ref`) across `call_direct`,
    `func_ref`, `make_closure`, and `cont_new`.
  - Compacts `mod.functions` and remaps all surviving `FuncId` references and
    `mod.entry_func`.

#### Pass 3 — Stack-Slot Promotion & Struct SROA

Tess lowers mutable `local` bindings into `StackSlot`s in Memory `0`.
Scalar Replacement of Aggregates (`sroa`) performs intra-procedural escape
analysis over `slot_addr` and `ptr_offset` chains:

- **Scalar / pair promotion:** Any non-escaping `StackSlot` of scalar or pair
  type accessed solely by whole-slot `load`/`store` in `default_memory` is
  promoted to a fresh mutable `LocalId` (inheriting any `slot.range_bounds`
  metadata).
- **Struct SROA:** Any non-escaping `.standard` `struct_ty` `StackSlot` (with
  `1..8` scalar/pair byte-aligned fields) accessed by field-offset
  `load`/`store`, whole-slot `store(slot_addr, make_struct(...))`, or whole-slot
  `load(slot_addr)` is scalarized into per-field mutable `LocalId`s. Whole-slot
  `load` expands to per-field `local_get` + `make_struct`, which the subsequent
  `const_fold` + `dce` collapses directly into the single needed `local_get`.
- **WasmFX/EH soundness:** Because Wasm locals are preserved across `try_table`
  and per-continuation WasmFX stacks, promoting non-escaping `StackSlot`s to
  `LocalId`s is sound even across `try_table` and `effect_suspend`.
- Compaction drops promoted `StackSlot`s, often reducing `frame_size_bytes` to
  `0` and eliminating the entire `$__sp` shadow-stack frame in codegen.

#### Pass 4 — Multi-Memory-Aware Load/Store Forwarding & DSE

Within each straight-line `Region`, memory optimization tracks known values
keyed by `(MemoryId, BaseRef, byte_offset, TypeId)`, where `BaseRef`
canonicalizes `slot_addr`, `global_addr`, immutable `local_get`, and arbitrary
pointer `InstId`s through `ptr_offset` chains:

- **Multi-memory disjointness:** Distinct `MemoryId`s (e.g. `default_memory`
  Memory `0` vs `'Storage` Memory `1`) are guaranteed non-aliasing. Writes
  (`store`, `store_bits`, `mem_copy`, `mem_fill`) to one `MemoryId` never
  invalidate cached loads/stores in any other `MemoryId`.
- **Store-to-load forwarding & redundant load elimination:** Replaces repeated
  `load`s from the same `(MemoryId, BaseRef, offset, ty)` with the known value.
  Because the prior dominating access in the same straight-line region already
  executed any `.safe` null/alignment check, forwarding is safe in both `.safe`
  and `.unchecked` modes.
- **Local dead-store elimination (DSE):** Eliminates an earlier unobserved
  `store` when overwritten by a later `store` to the exact same key with no
  intervening aliasing read, call, or trapping/throwing instruction.

#### Pass 5 — Closure Devirtualization & Bottom-Up Inlining

Enabled at `--mir-opt=full`:

- **Devirtualization (`devirtualizeFn`):**
  - Traces `call_closure` / `call_indirect` callees through single-assignment
    `local_get`s.
  - Rewrites `call_closure(make_closure(f, env), args)` →
    `call_direct(f, [env, args...])` and `call_indirect(func_ref(f), args)` →
    `call_direct(f, args)`.
- **Bottom-up SCC traversal & batched inlining (`inlineIntoCaller`):**
  - Builds the module direct-call graph, computes per-callee call-site counts
    and pinned/address-taken flags, and runs iterative Tarjan's SCC so callees
    are processed before callers and direct/mutual recursion cycles are never
    unrolled.
  - Evaluates non-recursive, non-WasmFX, non-GPU `.defined` callees with a
    tiered weighted cost/benefit model:
    - **Tiny net-shrinking wrappers** (`effective_cost <= 12`,
      `raw_insts <= 24`, no loop, `frame <= 64B`): always inlined up to a
      safety ceiling (`16384` insts).
    - **Single-caller private functions** (`call_site_count == 1`, not pinned,
      `raw_insts <= 400`): prioritized in Tier 0 (zero net code-size growth).
    - **Devirtualized closure bodies** (`is_closure_body`,
      `effective_cost <= 120`, `raw_insts <= 256`): prioritized in Tier 0.
    - **Normal multi-caller functions** (`effective_cost <= threshold`,
      `raw_insts <= 160`, caller cap `min(4096, init_insts * 4 + 512)`), with
      bonuses for loop-interior sites, constant/stack-slot/callable arguments,
      aggregate ABI signatures, and unwinding callees, plus cold-region
      suppression and a stack-frame guard for recursive callers.
  - **Direct immutable parameter substitution:** Immutable callee parameters
    (never written by `local_set` or bound by catch/resume labels) substitute
    directly with the caller's resolved argument `InstId`, exposing `slot_addr`,
    constants, and closures directly to `sroa`, `mem_opt`, `const_fold`, and
    second-order `devirtualizeFn` without creating `MirLocal` copies.
  - **Blockless splicing:** Callees with zero `.ret` instructions or a single
    trailing `.ret` at the end of their entry region splice directly into the
    caller's region without allocating a `block`/`ret_label`; only callees with
    early returns wrap the cloned entry region in `block($inline_ret, ...)`
    rewriting `ret(v)` → `br($inline_ret, v)`.
  - **Batched compaction & immediate bottom-up cleanup:** All selected sites in
    a caller are inlined before a single `compactBodyFull` pass, followed by
    second-order `devirtualizeFn` (and a follow-up inline pass if new direct
    closure calls appear) and immediate per-function local cleanup (`eh_opt` →
    `const_fold` → `sroa` → `mem_opt` → `interval` → `dce`) before updating the function's
    `CalleeSummary` for its callers.

#### Pass 6 — Trivial `try_table` & EH Simplification

Exception-handling simplification runs at the start of per-function local
cleanup at both `basic` and `full` levels:

- **Trivial `catch trap` / `catch unreachable` collapse:** Matches structured
  `block` + `try_table` wrappers whose catch handler immediately traps or
  executes `unreachable_hint` (with or without an outer abort-tag rethrow block)
  and splices the `try_table` body directly into the enclosing region, rewriting
  `throw` instructions inside the body to `.trap` / `.unreachable_hint`.
  Collapse is restricted to bodies containing no calls, no nested `try_table`,
  no `throw_ref`, no WasmFX continuation ops, no checked arithmetic ops
  (`*_checked`), no throws of the abort tag, and no branches targeting the
  eliminated wrapper labels.
- **Unchecked guard elimination:** Removes dead `if (cond) { unreachable_hint }`
  guards (emitted only in `.unchecked` mode) by replacing them with
  `.const_unit`, enabling downstream `dce` and `loop_vec` to clean up or
  vectorize guarded loops.

#### Pass 7 — SIMD128 Loop Auto-Vectorization

Enabled at `--mir-opt=full` for Wasm32 (`wasm32`) and native Granite targets
(`x86_64` SSE2/SSE4.1 and `aarch64` AdvSIMD/NEON), followed by a
post-vectorization local cleanup. Explicitly disabled for GPU SPIR-V targets
(`spirv32`/`spirv64`, which execute SIMT and forbid logical pointer bitcasts)
and for the portable C11 backend (`--backend=c` / `stage0`, which opts out via
`OptOptions.enable_loop_vec = false`):

- **Region-based static disjointness:** Exploits Tess's static region
  isolation with zero runtime overlap checks. On multi-memory Wasm32, named
  regions carry distinct `MemoryId`s; on flat-memory native targets (and for
  lexical `Frame#*` regions in `default_memory`), MIR lowering preserves static
  region identity on `MirLocal.alias_region` while monomorphization
  alpha-renames region-parameter equivalence classes (`f 'A 'B` vs `f 'A 'A`),
  ICF (`merge_funcs`) preserves canonical alias-region partitions, and
  `inline` remaps callee regions through call-site argument domains. Writes to
  one non-zero alias domain are statically guaranteed non-aliasing with
  accesses in any other non-zero domain; `'Shared`, `'Constant`, and same-frame
  regions conservatively reject vectorization.
- **Vectorized loop shape (`VF = 4`):** Transforms counted scalar loops over
  32-bit or 64-bit integer induction variables (with either
  `bool_not(lt(iv, trip))` or `ge(iv, trip)` exit headers) over contiguous
  indexed loads and stores of 4-byte scalars (`F32`, `I32`, `U32`) and
  homogeneous 1-, 2-, or 4-field byte-aligned `.standard` structs (e.g.
  `Position { x: F32, y: F32 }`, `Health { current: I32 }`) into 128-bit `vec 4`
  SIMD main loops plus a scalar tail epilogue for `trip_count % 4`. Because
  Pass 9 (`interval`) eliminates statically proven slice bounds and induction
  counter traps, guarded disjoint-region loops vectorize directly in
  `release-safe` (`.safe`) mode without requiring `.unchecked`.
- **Hardware SIMD lowering:** On Wasm32, `vec 4` operations lower to Wasm
  SIMD128 `v128` instructions; on native targets, `tess/src/native/` holds
  128-bit vector values directly in Granite `.v128` SSA registers and emits
  hardware SSE2/SSE4.1 (`x86_64`) and AdvSIMD/NEON (`aarch64`) instructions,
  preserving deterministic IEEE-754 `minimumNumber`/`maximumNumber` semantics
  for floating-point `min`/`max`.
- **Supported loop bodies:**
  - Lane-uniform elementwise arithmetic, bitwise, `min`/`max`, and unary
    operations, plus loop-invariant scalar broadcasts.
  - Loop-invariant `if` guards (e.g. `if with_hp != 0`).
  - Per-lane predicated conditional updates (e.g.
    `if h.current > 0 { hp[i] <- h.current - k }`), lowered to branchless SIMD
    comparisons and `select` (`v128.bitselect`).

#### Pass 8 — Structural MirType Canonicalization & Bisimulation ICF

Enabled at `--mir-opt=full`, running both before inlining (to prevent inlining
divergence across duplicate monomorphizations) and before final module-level DCE:

- **Phantom-throws pruning & canonicalization:** Computes a direct-call
  fixpoint of actually reachable thrown `TagId`s per defined function
  (conservatively retaining declared `throws` when opaque throwers like
  `throw_ref`, `call_indirect`, `call_closure`, `effect_suspend`, or
  `cont_resume*` are present), strips phantom tags inherited from open caller
  effect rows, and sorts surviving tags canonically. This also lets Wasm EH
  elide unnecessary `try_table` frame guards on non-throwing functions.
- **Co-inductive `MirType` canonicalization:** Runs partition refinement
  (bisimulation) over `MirTypeTable` to merge structurally equivalent types (in
  particular recursive placeholder types such as `newtype` structs with `Self` methods
  monomorphized across default-memory regions `'Shared`, `'Constant`,
  and `'Frame#*`, plus nominal integer wrappers like `IdU32`/`InternId`), while
  preserving distinct `debug_name`s on nominal structs, enums, and unions for
  ABI manifests and SPIR-V debug info.
- **Co-inductive identical function merging (ICF):** Runs partition refinement
  over defined non-GPU functions, equating functions with identical signatures,
  `range_int` bounds metadata (`ret_range_bounds`, `slot.range_bounds`,
  `local.range_bounds`), frames, locals, labels, regions, and instructions up to equivalence classes of
  referenced `FuncId`s (`call_direct`, `func_ref`, `make_closure`, `cont_new`,
  and constant `.func_ref`/`.aggregate` values). Conservative `throws` metadata
  from merged duplicates is unioned onto the canonical representative. Handles
  mutually recursive SCC cycles, pins `public`/`test`/entry/external/GPU
  roots, rewrites private duplicate references to the canonical representative,
  and relies on `dce` to reclaim the unreachable duplicates.
- **Read-only data deduplication:** `MirModule.addData` interns read-only
  `DataSegment`s by `(memory, alignment, bytes)` so identical string/constant
  literals across monomorphizations share a single `DataId` and `ConstId`.

#### Pass 9 — Path-Sensitive Interval Narrowing & Relational Bounds-Check Elimination

Enabled in per-function local cleanup at both `--mir-opt=basic` and
`--mir-opt=full` (iterated with `const_fold` and `eh_opt` after `mem_opt` and
before `dce`), `interval` (`~/mir/opt/interval`) runs a target-independent
hybrid abstract interpreter over structured MIR regions:

- **Numeric interval & `range_int` domain:** Tracks exact `I128` closed
  intervals `[lo, hi]` seeded from `MirType` integer widths (`bit_int`),
  preserved `IntBounds` metadata (`range_bounds` on locals/slots and
  `ret_range_bounds` on callees), constants, arithmetic (`add`/`sub`/`mul`/
  `div`/`rem`/`neg`), saturating ops, bitwise masks (`bit_and`, `bit_or`),
  `min`/`max`, shifts (`shl`/`shr`), `clz`/`ctz`/`popcnt`, `select`, and
  integer casts.
- **Versioned symbolic difference bounds:** Assigns each `MirLocal` a
  monotonically incremented version (`SymKey { kind: .inst | .local_val | .slice_len_local, id, ver }`)
  on every `local_set`, control-flow join, and loop entry so stale relational
  facts can never alias reassigned locals. Maintains affine expressions
  (`base + offset`), non-wrapping difference expressions (`a - b`), `make_slice`
  length propagation, and a bounded 64-entry difference-bound table
  (`lhs <= rhs + delta`) with 2-hop transitivity.
- **Path-sensitive guards & short-circuit boolean provenance:** Refines both
  numeric intervals and relational difference bounds along `if_expr`, `br_if`,
  and `switch_int` branches. Tracks path-sensitive `BoolFact` provenance across
  `if` joins so short-circuiting `and` / `or` guards (e.g.
  `when a.len != b.len or a.len != out.len. return`) propagate every conjunct
  along the surviving path.
- **Sound 2-pass verified loop fixpoints:** Classifies monotonic induction
  variables (`add_trap`/`sub_trap` constant steps), seeds candidate loop-entry
  bounds and inductive relational invariants (`i <= sl.len`), and dry-runs the
  loop body (up to 2 rounds, snapshotting enclosing `block` accumulators) to
  verify backedge preservation before committing any rewrites, falling back to
  conservative type-bound widening whenever a backedge fails preservation.
- **Verified rewrites:**
  - Rewrites statically proved integer comparisons to `.const_bool`, letting
    `const_fold` + `dce` prune unreachable bounds-check `if (cond) { trap }`
    branches.
  - Lowers proven-in-range `add`/`sub`/`mul`/`neg`/`shl`/`shr` `*_trap` and
    `*_checked` instructions to pure `*_wrap` counterparts (including
    unsigned relational non-overflow proofs such as `pos + 64` under
    `data.len - pos >= 64`).
  - Lowers proven-in-range `int_cast_trap`/`int_cast_checked` to
    `int_extend`/`int_trunc`.

### Wasm32 Code Generation

#### Multi-Memory Lowering

- **Static region resolution:** `Target.wasm32` enables
  `multi_memory = true`. Frame skolems (`Frame#*`), `'Shared`, `'Constant`, and
  `.undefined` map to `default_memory` (Memory `0`); distinct named regions
  (e.g. `'Storage`) intern to dedicated linear memories (`MemoryId(1..N)`).
- **Wasm module layout:** Imported
  memories are indexed before defined memories (`mem_map`). Each memory reserves
  `[0..16)` as a null guard, tracks its own static data cursor and page count,
  and is exported (`"memory"` for Memory `0`, region name for named memories).
  Active data segments use flag `0` for Wasm memory `0` and flag `2` +
  `uleb32(mem_idx)` for `mem_idx != 0`.
- **Instruction encoding:**
  - Encodes `mem_idx == 0` as `(clamped_align, offset)` and
    `mem_idx != 0` with multi-memory flag `0x40`:
    `(clamped_align | 0x40, mem_idx, offset)`.
  - Scalar/pair loads & stores and bitfield `load_bits`/`store_bits` emit
    directly against `wasmMemIdx(memory)`.
  - Aggregate (`.mem`) loads & stores copy between the target memory and the
    shadow stack in Memory `0` via cross-memory `memory.copy` (`0xFC 0x0A`).
  - `/mem/move` (`mem_copy`) and `mem_fill` lower directly to multi-memory
    `memory.copy` and `memory.fill`.

#### Shadow Stack, Wasm EH & WasmFX

- **Shadow stack & limit guards:** Global `0` (`$__sp`, mutable `i32`) grows
  downward in Memory `0` above static data; Global `1` (`$__heap_base`, exported)
  marks the heap start; a mutable `$__stack_limit` global tracks the lower bound
  of the active stack (main static data end or active WasmFX slab bottom above
  its saved TLS evidence header). Frame-allocating prologues check
  `$__sp <u $__stack_limit` and trap on stack/slab overflow instead of corrupting
  static data or evidence headers. Functions with non-empty frames allocate a
  16-byte-aligned frame in the prologue and restore `$__sp` on `ret`, caught
  unwind, and normal fallthrough.
- **Standardized Wasm EH:** Uses `tag` section `13`, `exnref`, `try_table`,
  `throw`, and `throw_ref`. Tag `0` is always `Reject`.
- **WasmFX stack switching:** When resumptive effects (`cont_new`, `cont_bind`,
  `cont_resume`, `cont_resume_throw`, `effect_suspend`) are present, the emitter
  allocates Global `2` (`$__cont_slab_free_mask`) and a 32 × 32 KiB continuation
  shadow-stack slab pool in Memory `0` (supporting up to 32 concurrently live
  continuations; attempting to allocate a 33rd live continuation traps). TLS
  evidence pointers are saved/swapped across `cont_resume` so `mem_opt` can
  safely forward evidence-slot reads across suspension points.

#### Native SIMD128 (`v128`) Lowering

SIMD vector lowering for Wasm32:

- **Scalar `v128` representation (`isWasmV128Vec`):** 128-bit primitive
  `vec` types (`4×F32`, `2×F64`, `4×I32`/`U32`, `2×I64`/`U64`, `8×I16`/`U16`,
  `16×I8`/`U8`) lower directly to Wasm scalar `v128` values rather than
  shadow-stack `.mem` aggregates.
- **Native SIMD128 instructions:** Emits `v128.const`, `v128.load` /
  `v128.store` (multi-memory aware), lane splats/extracts/replaces, and
  lane-wise SIMD arithmetic, comparisons, and bitwise operations
  (`v128.and`/`or`/`xor`/`not`).
- **Fused `v128.bitselect`:** When a vector comparison is consumed exclusively
  by `select`, Wasm codegen skips bitmask materialization and fuses
  `select(cmp(v_lhs, v_rhs), b, c)` directly into the `v128` lane comparison
  followed by `v128.bitselect`.

#### Emitter-Level Optimizations (`EmitOptions.optimize`)

Enabled automatically for `--release` and `--release-fast` (disabled under
`--debug`):

1. **Addressing-mode folding (`memarg.offset`):**
   - Tracks constant `slot_addr`, `global_addr`, and `ptr_offset` chains.
   - Folds byte offsets directly into Wasm `memarg.offset` on `load` / `store`
     (eliding intermediate `i32.add` + locals when only consumed by folded
     memory ops). In `.safe` mode, skips redundant null/alignment checks for
     provably non-null, aligned frame/static addresses.
2. **Non-throwing frame `try_table` elision (`bodyMayThrow`):**
   - When a function has a shadow-stack frame (`has_frame`) but cannot throw any
     Wasm exception (no `throw`/`throw_ref`, no checked arithmetic/casts, no
     WasmFX ops, no throwing/indirect/closure calls), emits plain `$__sp`
     prologue/epilogue without the
     `block (result exnref) (try_table (catch_all_ref 0) ...)` wrapper.
3. **Liveness-based Wasm local reuse:**
   - Walks the structured region tree to compute `(def_pos, last_use_pos)` live
     intervals for every `InstId` (extending intervals across enclosing
     `loop`s).
   - Pools temporary Wasm locals in per-`ValType` free lists (`i32`, `i64`,
     `f32`, `f64`, `exnref`) via linear-scan expiration.
4. **Immutable `local_get` aliasing & inline scalar constants:**
   - `local_get` of any MIR local with zero writes aliases `local_storage[lid]`
     directly (zero extra Wasm locals, zero copies).
   - Scalar constants (`const_bool`, scalar `const_i64`, `const_f64`,
     `func_ref`) rematerialize directly onto the Wasm operand stack at each
     consumer.

#### Embedded Custom Sections (`tess.abi`, `tess.shaders`, `tess.mod`) & Schema v2 ABI

Wasm32 binaries carry self-describing metadata in standard WebAssembly custom
sections (section ID `0`) so native (`libtess` / `/tess/embed`) and browser
(`tess/host/js/tess-runtime.mjs`) hosts can validate capabilities, load inline
shaders, and resolve mod dependencies directly from a single `.wasm` file
without mandatory sidecar JSON files:

1. **`tess.abi` (Schema v2 JSON ABI manifest):**
   - Emitted by default (`EmitOptions.embed_abi_section = true`) as minified
     JSON matching `--emit-abi`'s `.tess-abi.json` Schema v2 (`schema_version =
     2`).
   - Records `"memories"` (default and imported multi-memory regions with
     `read` / `write` / `read_write` access and page bounds), `"exports"`,
     `"imports"`, `"capabilities"` (boundary `effect [/attr/abi "ns.cap"]`
     namespaces, ops, Wasm/Tess signatures, and memory specialization),
     `"lifecycle"` (`on_load`, `on_unload`, `on_reload`, `export_state`,
     `import_state`, compat `on_init`), `"shaders"` summaries, and composite
     `layout_hash`es.
2. **`tess.shaders` (`TSSH` v1 binary shader table):**
   - Emitted whenever a module contains one or more public/named inline
     `shader [attrs].` units (`EmitOptions.embed_shaders_section = true`).
   - Little-endian binary wire format:
     - 4-byte ASCII magic `"TSSH"`, `u32 version = 1`, `u32 shader_count`.
     - Per shader entry: `u32 name_len`, `name` (UTF-8), `u32 target` (`0 =
       spirv32`, `1 = spirv64`), `u64 spv_hash`, `u32 manifest_len`,
       `manifest_json` (UTF-8), `u32 spv_len`, `spv_bytes` (raw SPIR-V 1.6
       bytes).
   - Decoded with zero copies via `/ext/decodeShadersSection` /
     `/ext/extractShadersFromWasm` or `tess-runtime.mjs` `extractShaders`.
3. **`tess.mod` (Mod manifest JSON):**
   - Emitted when `package.tess` specifies `.mod = "mod.data.tess"` or an inline
     `.mod = { ... }` table (`EmitOptions.mod_manifest_json`), encoding the
     canonical JSON mod manifest (`id`, `version`, `deps`, `provides`,
     `requested_caps`, `assets`) readable via `/ext/readModSection`.
4. **Native (`/tess/embed`) & JS (`tess-runtime.mjs`) Host Embedding:**
   - `/tess/embed` exposes `Compiler R` (`compileWasm`, `compileDataFile`,
     `compileDataSource`, `compileAssetPack`), `WasmRuntime`, `EnvBuilder R`
     (`provide`, `provideFunc`, `provideMemory`, `provideGuestForwarding`,
     `deny`, `mock`, `attenuate`, `validateManifest`, `instantiate`, `reload`),
     `WasmMarshal`, `WasmGuest R`, `HookHostBridge`, and `readCustomSection`.
   - `tess/host/js/tess-runtime.mjs` mirrors `readCustomSection`, Schema v2
     validation, `EnvBuilder`, cross-guest capability forwarding, `HookRegistry`
     (with re-entrant `tess.hook/next`), and `extractShaders` for browser and
     Node.js hosts.

### SPIR-V Code Generation

#### Targets, Storage Classes & Shader Attributes

- **Target profiles:**
  - `Target.spirv32`: 32-bit pointers (`ptr_bits = 32`, `ptr_align = 4`),
    `OpMemoryModel Logical GLSL450` descriptor-set addressing (universal across
    Vulkan 1.3 and WebGPU).
  - `Target.spirv64`: 64-bit pointers (`ptr_bits = 64`, `ptr_align = 8`),
    enabling Vulkan 1.3+ bindless Buffer Device Addresses
    (`OpCapability PhysicalStorageBufferAddresses`,
    `OpExtension "SPV_KHR_physical_storage_buffer"`,
    `OpMemoryModel PhysicalStorageBuffer64 GLSL450`) whenever `ptr` or `buffer`
    types appear outside top-level descriptor blocks.
- **Regions as SPIR-V storage classes:** Named regions on `shared` globals map
  directly to SPIR-V storage classes while reusing Tess's `/mem/Read` and
  `/mem/Write` effect checking:
  - `'Uniform` → `Uniform` (read-only; `/mem/Write 'Uniform` is statically
    rejected).
  - `'Storage` → `StorageBuffer` (automatically decorated `NonWritable` when
    only `/mem/Read 'Storage` is used).
  - `'PushConstant` → `PushConstant` (read-only).
  - `'Workgroup` → `Workgroup` (compute shared memory).
  - `'Input` / `'Output` → `Input` / `Output` stage interface variables
    (`'Input` is read-only).
  - Other `shared` globals → `Private`; function-local `local` variables and
    `StackSlot`s → `Function` (`OpVariable Function` hoisted to the entry
    block).
- **Shader & layout attributes (`/attr/*`):**
  - Entry-point function `with` row attributes:
    `/attr/stage (.vertex | .fragment | .compute)` and
    `/attr/workgroupSize X Y Z` (positive compile-time integers; valid only with
    `/attr/stage .compute`).
  - Interface global & struct-field attributes: `/attr/binding set binding`,
    `/attr/location N`, `/attr/flat`, `/attr/noPerspective`, and `/attr/builtin`
    (`.position`, `.fragCoord`, `.vertexIndex`, `.instanceIndex`,
    `.globalInvocationId`, `.localInvocationId`, `.workgroupId`,
    `.numWorkgroups`, `.localInvocationIndex`). Struct fields may carry
    per-field shader I/O attributes (`.rect [/attr/flat]: vec 4 F32`,
    `.pos [/attr/builtin .position]: vec 4 F32`, `.tint [/attr/noPerspective]: vec 4 F32`,
    `.extra [/attr/location 5, /attr/flat]: F32`). Binding a struct type to
    `shared 'Output [attrs] Varyings` / `shared 'Input [attrs] Varyings`
    declares a **shader stage interface struct**: non-builtin fields receive
    auto-assigned sequential locations from the optional base `[/attr/location N]`
    (default `0`), nested structs flatten recursively, and `optimizeForGpu`
    scalarizes the struct global into per-field SPIR-V `OpVariable`s for
    universal Vulkan 1.3, WebGPU (`naga` → WGSL), and WebGL2 (`naga` → GLSL ES 300)
    compatibility. `verifyGpuModule` additionally rejects overlapping stage
    locations, un-decorated integer fragment inputs (requiring `/attr/flat`),
    and dynamic pointer escapes of stage interface structs.
  - Buffer struct layout attributes: `/attr/std140`, `/attr/std430`, and
    `/attr/scalar` (mutually exclusive with each other and with
    `/attr/bitpacked`; validated during layout checking so
    Tess's `/refl/*` offsets match emitted SPIR-V `Offset` and `ArrayStride`
    decorations).
- **GPU standard library (`/gpu/*`):** Provides
  compute barriers (`workgroupBarrier`, `storageBarrier`), physical device
  buffer pointers (`DevicePtr`, `DeviceBuf`), sampled & storage images
  (`Image2D`, `StorageImage2D`, `Sampler`, `sample2d`, `sample2dLod`,
  `imageLoad`, `imageStore`), and 32-bit integer compute atomics (`atomicAdd`,
  `atomicMin`, `atomicMax`, `atomicExchange`, `atomicCAS` over `'Device`,
  `'Storage`, and `'Workgroup` pointers); vector types, constructors, and math
  helpers live directly in `/math/*`.

#### GPU Optimization & Legality Verification

Before SPIR-V emission, GPU targets run a mandatory two-stage pipeline:
1. **`optimizeForGpu`:**
   Dispatches on the configured `--mir-opt` level so SPIR-V codegen always
   receives devirtualized, GPU-legal MIR:
   - `.none`: runs only GPU-legality closure devirtualization (`devirtualizeFn`
     + `dce/runFn`) and module-level dead-function `dce` (no constant folding or
     inlining).
   - `.basic`: runs local cleanup (`eh_opt`, `const_fold`, `sroa`, `mem_opt`,
     `interval`, `dce`) plus closure devirtualization and post-devirtualization cleanup and
     module-level dead-function `dce`.
   - `.full`: runs the full single-pass `optimizeModule(.full)` pipeline
     (including small-function inlining and post-devirtualization cleanup;
     `loop_vec` is skipped for SPIR-V GPU targets).
   - **Stage interface scalarization (`gpu_io_scalarize`):** Runs unconditionally
     across all optimization levels (`.none`, `.basic`, `.full`) to rewrite
     struct-typed `'Input`/`'Output` globals into per-field scalar/vector/array
     globals with resolved sequential locations and interpolation/builtin
     decorations, followed by local cleanup and `dce`.
2. **`verifyGpuModule`:** Statically rejects
   constructs illegal in Vulkan / WebGPU SPIR-V with targeted diagnostics:
   - **WasmFX continuations:** `cont_new`, `cont_bind`, `cont_resume`,
     `cont_resume_throw`, `effect_suspend`, `cont_stack_alloc`,
     `cont_stack_free`, and `cont_ref` types.
   - **Uncaught shader entry-point unwinding:** Whole-module 4-stratum unwind
     analysis (`~/mir/opt/eh_analysis`) verifies that no `@stage` entry point
     can unwind uncaught. Caught `/ctrl/Unwind`, `x.?` / `opt T`, `defer` /
     `unwind defer`, throwing helper functions, `try_table` / `throw` /
     `throw_ref`, `exn_ref`, and checked arithmetic/casts (`*_checked`) are all
     permitted as long as every entry point catches them.
   - **Recursion:** 3-color DFS call-graph cycle check across `call_direct`.
   - **Dynamic closures & function pointers:** Surviving `make_closure`,
     `call_closure`, `call_indirect`, `closure`, and `fn_ref` types after
     devirtualization.
   - **External host imports:** Any `Function` with `.external` body (`tess_rt`
     or arbitrary FFI).
   - **Unsupported scalar & pointer types:** `F128`, integer types wider than 64
     bits, and `Opaque` / `ptr ... Opaque` pointers.

#### Binary Layout, Type Lowering & Control Flow

- **Ordered SPIR-V 1.6 module builder:** Emits
  the 5-word SPIR-V 1.6 header (`0x07230203` magic, version `1.6`, generator ID,
  SSA ID bound, schema `0`) followed by sections in strict SPIR-V §2.4 order:
  capabilities (`Shader`, plus `Int64`, `Float16`, `Float64`, and
  `PhysicalStorageBufferAddresses` emitted on demand), extensions,
  `GLSL.std.450` extended instruction import, `OpMemoryModel`, `OpEntryPoint`
  (automatically collecting all transitively referenced module-scope
  `OpVariable` interface IDs per SPIR-V 1.4+), `OpExecutionMode`
  (`OriginUpperLeft` for `.fragment`, `LocalSize X Y Z` for `.compute`),
  optional `OpName` debug names (`emit_debug_names`), decorations
  (`OpDecorate` / `OpMemberDecorate`), deduplicated types/constants/globals,
  and function definitions.
- **Structural type & constant interner:**
  - Lowers MIR types under three layout modes (`.value` for SSA / `Function`-local,
    `.member` for nested inside an interface block, and `.block` for an outermost
    interface block), automatically emitting `Block`, `Offset`, and `ArrayStride`
    decorations on interface/buffer structs and arrays.
  - Wraps non-struct `Uniform`, `StorageBuffer`, and `PushConstant` globals
    (such as bare `buffer (vec 4 F32)`) in a synthetic 1-member
    `Block`-decorated `OpTypeStruct` with `Offset 0` and transparently unwraps
    the leading `0` index in `OpAccessChain`.
  - Widens narrow range-shrunk integer types (`<= 32` bits) to 32-bit SPIR-V
    integers for WebGPU / Shader capability compatibility.
  - Lowers `buffer T` to `OpTypeRuntimeArray` (in descriptor blocks) or
    `OpTypePointer PhysicalStorageBuffer` (on `spirv64`).
- **Structured CFG & instruction lowering:**
  - Lowers MIR structured control flow (`if_expr`, `loop`, `block`,
    `switch_int`, `try_table`) directly to SPIR-V structured CFGs using
    `OpSelectionMerge`, `OpLoopMerge`, `OpBranchConditional`, and `OpSwitch`,
    with `Function`-scope variables bridging multi-predecessor block/branch
    result values and a `Function`-scope `%__spv_br_target` cascade variable
    enforcing SPIR-V §2.11.1 single-level `OpLoopMerge` exits when `try_table`
    or multi-level `br` is present.
  - Lowers caught unwinding (`try_table`, `throw`, `throw_ref`, `exn_ref`,
    `*_checked` arithmetic/casts, and unwinding helper calls) via per-invocation
    `Private` state variables (`__spv_eh_active: Bool`, `__spv_eh_tag: U32`, and
    one typed `Private` payload variable per used non-void `TagId`, all
    registered in `OpEntryPoint`'s interface list per SPIR-V 1.4+), with inline
    checked overflow/div0/shift/cast guards throwing `reject_tag`.
  - Lowers pointer provenance (`global_addr`, `slot_addr`, `ptr_offset`,
    `ptr_index`) to typed `OpAccessChain` / `OpPtrAccessChain` chains.
  - Lowers transcendental and math intrinsics (`sqrt`, `rsqrt`, `sin`, `cos`,
    `tan`, `exp`, `exp2`, `log`, `log2`, `floor`, `ceil`, `round`, `trunc`,
    `abs`, `min`, `max`, `pow`) to `GLSL.std.450` `OpExtInst`, compute barriers
    to `OpControlBarrier` (`workgroupBarrier`) and `OpMemoryBarrier`
    (`storageBarrier`), texture & storage image operations to
    `OpImageSampleImplicitLod` (`sample2d`), `OpImageSampleExplicitLod`
    (`sample2dLod`), `OpImageRead` (`imageLoad`), and `OpImageWrite`
    (`imageStore`, emitting `StorageImageReadWithoutFormat` /
    `StorageImageWriteWithoutFormat` / `StorageImageArrayNonUniformIndexing` on
    demand), and 32-bit GPU atomics to `OpAtomicIAdd`, `OpAtomicSMin`/`UMin`,
    `OpAtomicSMax`/`UMax`, `OpAtomicExchange`, and `OpAtomicCompareExchange`
    scoped to `Workgroup` or `Device`.

#### Inline Shaders (`shader [attrs].`)

CPU and Wasm32 modules may declare inline multi-target SPIR-V compilation units
directly alongside host or guest code using the hard keyword `shader`:

```tess noplay
Uniforms = struct [/attr/std140] {
    .time: F32
    .resolution: vec 2 F32
}

wave_shader = shader.
    uniforms = shared 'Uniform [/attr/binding 0 0] Uniforms
    pixels = shared 'Storage [/attr/binding 0 1] (buffer (vec 4 F32))
    gid = shared 'Input [/attr/builtin .globalInvocationId] (vec 3 U32)

    public compMain = fun -> () with [
        /attr/stage .compute
        /attr/workgroupSize 8 8 1
        /mem/Read 'Uniform, /mem/Read 'Input, /mem/ReadWrite 'Storage
    ].
        ...
```

- **Lexical child scope & isolation:** An inline `shader` block inherits enclosing
  pure bindings, type declarations (`std140`/`std430`/`scalar` structs, enums,
  constants), and pure helper functions from the enclosing module while
  isolating GPU storage globals (`'Uniform`, `'Storage`, `'PushConstant`,
  `'Input`, `'Output`, `'Workgroup`) and statically rejecting captures of
  CPU/Wasm runtime locals or mutable globals.
- **Target selection:** Defaults to `.spirv32` (portable across Vulkan 1.3 and
  WebGPU); pass `shader [/attr/target .spirv64].` to opt into 64-bit pointers
  and `'Device` Buffer Device Addresses.
- **Compilation & constant materialization:** Lowers through the standard GPU
  pipeline (`optimizeForGpu` → `verifyGpuModule` → `spv/emitter` →
  `spv/manifest`) preserving original source spans for diagnostics. Materializes
  4-byte-aligned SPIR-V words (`ptr 'Constant slice U32`), stage/binding/push-constant
  reflection tables, JSON manifest, and deterministic `spv_hash` directly into
  the enclosing module's `'Constant` data segment.
- **Comptime-typed `/gpu/Shader` & runtime `/gpu/ShaderBlob` erasure:**
  Evaluates at compile time to a typed `/gpu/Shader` descriptor exposing
  comptime queries (`PushConstant`, `bindingType set bind`, `hasBinding set
  bind`, `hasStage stage`) and `.blob`, with implicit subtyping
  `Shader <: ShaderBlob` so heterogeneous shaders pass uniformly into runtime
  graphics loaders. On Wasm32, public/named inline shaders are also embedded
  into the `tess.shaders` (`TSSH` v1) custom section and summarized in
  `.tess-abi.json`'s `"shaders"` array.

#### Disassembly, Validation & CLI / Playground Integration

- **Pure-Tess disassembler:** Decodes SPIR-V
  binary word streams into human-readable textual SPIR-V assembly
  (`%id = Op...`), with zero external tool dependencies.
- **CLI driver:**
  - `tess build --target=spirv32|spirv64 shader.tess [-o shader.spv] [--validate]`
    emits a `.spv` binary (default extension `.spv`) and, when `--validate` is
    passed, validates it via `spirv-val --target-env vulkan1.3 --scalar-block-layout`.
  - `tess dump spv shader.tess` compiles for `spirv32` (unless `--target` is
    explicitly given) and prints the disassembled SPIR-V text.
- **Browser Playground:**
  Automatically detects modules containing `/attr/stage` entry points (or
  explicit `FLAG_TARGET_SPIRV32`), compiles them to SPIR-V 1.6 in-browser,
  translates SPIR-V to WGSL via bundled `naga.wasm`,
  and executes live vertex, fragment, and compute shaders on WebGPU.

### Native SSA Code Generation

**Default native backend** for `--target=native|x86_64|x86_64-windows|aarch64`
(selectable explicitly via `--backend=native` or `.backend = "native"` in
`package.tess`), built on the standalone freestanding `granite/` compiler backend
and `mica/` instruction encoder (`x86_64` and `aarch64`), lowering any closed,
verified Runtime MIR module directly into a native object file (`.o`/`.obj`)
and linking/archiving it with the **100% pure-Tess native runtime** (`tess/runtime/*.tess`,
compiled in-process via `granite/` + `mica/` into cached `tess_rt_<hash>.o` /
`libtess_rt_<hash>.a` via `granite/`'s native GNU/BSD `.a` archiver):
- `ssa_module` / direct object bytes: lowers Runtime MIR into `granite/` basic-block
  SSA IR with block parameters, runs pruned SSA `mem2reg`, SCCP, GVN, DCE
  (including dead block-parameter pruning), LICM, and Braun-Hack SSA two-phase
  register allocation, then encodes machine code via `mica/` directly into
  **ELF64** (Linux/BSD, with DWARF `.eh_frame` CIE/FDE, ELF TLS, and PIC
  `.data.rel.ro` support), **Mach-O 64** (macOS, including native `__thread_vars`
  TLV), or **COFF/PE64** (Windows, with Win64 SEH `.pdata`/`.xdata` unwind
  tables and 4 KiB `__chkstk` stack probing) without invoking any external
  assembler, external `ar`, or runtime `cc -c` compilation.
- **Zero-C native runtime & archiver:** All startup wrappers (`main`, test
  runner, `lib_auto_init`), `tess_rt` OS/threading/fiber/EH/backtrace/heap/soft-math
  helpers, and GNU (`/` + `//`) / BSD (`__.SYMDEF SORTED` + `#1/<len>`) static
  library `.a` archives are emitted directly in pure Tess. On `--backend=native`,
  `cc` is used strictly as a linker for executables and shared libraries, while
  `--emit=staticlib` requires neither `cc` nor `ar`.

`EmitOptions`:
- `emit_main_wrapper: Bool = false`: emits the native SSA `main(argc, argv)`
  entry wrapper directly into the object file.
- `emit_test_runner_main: Bool = false`: emits the native SSA `main` test
  dispatcher used by `tess test --target=native` directly into the object file.
- `emit_tess_rt: Bool = true`: links/archives the pure-Tess native runtime.
- `emit_static_asserts: Bool = true`: reserved for C11 backend parity.

#### Type & Aggregate Lowering, SysV AMD64, Win64 & AAPCS64 ABI

Native ABI rules:

- **Scalar ABI spellings:** `unit`, `never`, and 0-byte aggregates are `.void`
  and omitted from parameter lists. `Bool` → `i8` (zero-extended); signed/unsigned
  ints `<= 8` bits → `i8`, `9..=16` bits → `i16`, `17..=32` bits → `i32`,
  `33..=64` bits → `i64`; thin pointers (`ptr`, `buffer`, `fn_ref`, niche `opt ptr`)
  → `ptr` (`i64`); `F16` → `i16` (IEEE-754 storage bits converted via
  `tess_f16_to_f32`/`tess_f32_to_f16`); `F32` → `f32`; `F64` → `f64`.
- **Exact platform C-ABI aggregate classification:** Every by-value aggregate
  (`struct`, `union`, `slice`, `closure`, `array`, `vec`, tagged `opt`,
  `int > 64b`, `F128`) is registered in `granite/` with exact `DataLayout` fields
  and classified per target ABI so `external "c"` calls match host C compilers
  identically:
  - **SysV AMD64 (`x86_64` Linux/macOS):** Eightbyte classification (`INTEGER`
    vs `SSE` vs `MEMORY`) across nested structs and untagged unions up to 16 B
    in GP/XMM registers, `sret` hidden pointer for larger or `MEMORY`-classified
    aggregates.
  - **Win64 (`x86_64-windows`):** Power-of-two aggregates `<= 8 B` (1/2/4/8 B)
    passed/returned in a single GP register; all other aggregates passed by
    caller-copied hidden pointer and returned via `sret`, with 32-byte home
    shadow space and non-volatile `XMM6`–`XMM15` preservation.
  - **AAPCS64 (`aarch64` Linux/macOS):** Homogeneous Floating-Point Aggregates
    (HFAs up to 4 `F32`/`F64` lanes in `v0`–`v3`), `<= 16 B` composite passing in
    `x0`–`x7` / `x0`–`x1`, and `x8` indirect result pointer for larger aggregates.
- **Private-function internal ABI:** For module-private, non-exported,
  non-address-taken functions (`call_direct`-only), the native backend applies
  purely intra-module ABI optimizations while preserving standard C ABI on all
  exported, address-taken, and `cont_new` functions:
  1. **2-word pair scalarization:** `slice`, `closure`, and standard
     2-scalar-field structs `<= 16 B` are passed as two scalar parameters,
     skipping stack materialization when immutable.
  2. **By-reference large aggregates:** Non-scalarized aggregate parameters
     are passed as a single `ptr` (zero caller stack-arg copy; immutable params
     alias directly).
  3. **Packed scalar unwinding returns:** Unwinding private functions
     returning `<= 32`-bit scalars (`Bool`, `I8..I32`, `U8..U32`, `F16`, `F32`,
     small enums) return a single scalar `i64` (`zext val` on ok, `1 << 32` on
     unwind) instead of a two-field struct.

#### SSA Lowering, Braun-Hack Register Allocation & Direct Object Emission

Lowering and codegen rules:

- **SSA & stack-slot allocation:** Addressable MIR `StackSlot`s allocate a
  single aligned frame buffer (with dynamic pointer alignment
  `(raw + align - 1) & ~(align - 1)` when `align > 16`). Non-addressable MIR
  `LocalId`s allocate per-local slots promoted to pruned SSA values by `granite/`'s
  `mem2reg` pass even in functions containing `try_table` (no `setjmp`/`longjmp`).
- **Mid-end optimization & Braun-Hack SSA register allocation:** In optimized
  builds (`release-safe` / `release-fast`), `granite/` runs pruned SSA `mem2reg`,
  SCCP, GVN, DCE (with dead block-parameter pruning), and LICM before
  **Braun-Hack SSA two-phase register allocation** (Min-algorithm SSA spilling
  + chordal-graph coloring + parallel-move resolution using dedicated cycle-break
  and spill-to-spill scratch registers).
- **Direct instruction lowering & object encoding:** Native wrapping/bitwise/
  shift/float instructions, `switch_int` branch chains, XMM-unrolled small
  constant `memcpy`, direct/indirect calls, closures (`{ fn_ptr, env_ptr }`),
  and unmangled `external "c"` calls are encoded directly via `mica/` into
  relocatable ELF64 / Mach-O 64 / COFF-PE64 objects (both small and PIC code
  models for executables, static archives, and shared libraries). Trapping/
  checked/saturating arithmetic, 128-bit integer and `F128` ops, `F16`
  conversions, and bitfield `load_bits`/`store_bits` dispatch to the shared
  runtime companion helpers.
- **Status-return unwinding (`try_table`) & WasmFX continuations:** Module-wide
  4-stratum unwind analysis (`~/mir/opt/eh_analysis`) classifies every function
  as non-unwinding (standard C ABI, zero unwind checks) or unwinding:
  - Void-returning unwinding functions return `i32` (`0` = ok, `1` = unwound).
  - Scalar-returning unwinding functions return a small register-passed pair
    (`{ val, unwound }`), except private internal-ABI functions returning
    `<= 32`-bit scalars, which pack `(val, unwound)` into a single `i64`.
  - Aggregate-returning unwinding functions take a leading `ptr` out-pointer
    (before `env` and user params) and return `i32`.
  - Cold unwind payloads are stored in thread-local `tess_eh_cur` only on the
    cold throw/catch path via C-ABI bridge helpers (`tess_eh_set`,
    `tess_eh_set_ref_ptr`, `tess_eh_set_reject`, `tess_eh_take_cur`,
    `tess_eh_exn_payload`). WasmFX continuations reuse the x86_64/aarch64
    inline-assembly fiber runtime (`tess_cont_suspend`, `tess_cont_abort`,
    `tess_cont_take_throw`, `tess_cont_propagate_suspend`) with zero `setjmp`
    frames or handler-stack swapping.

#### Pure-Tess Native Runtime & Native Driver

- **100% pure-Tess native runtime (`tess/runtime/*.tess`):** On `--backend=native`,
  all native runtime primitives (unaligned/bulk memory ops, freestanding
  `memcpy`/`memmove`/`memset`/`memcmp`, hardware atomics, 128-bit & 256-bit
  integer and `F16`/`F128`/transcendental soft math, TLS, exception handling,
  `.tess_trace` backtraces, `__tess_dbg_rt` debugger anchor, WasmFX one-shot
  fibers with naked context-switch stubs, freestanding slab/bump heap, and
  Linux/macOS/Windows OS shims) are written in pure Tess and compiled directly
  via `granite/` + `mica/` into a cached relocatable object (`tess_rt_<hash>.o`)
  and static archive (`libtess_rt_<hash>.a`).
- **Hybrid Linux OS layer:** Shared Linux direct syscalls (`os_linux.tess`)
  power both `--libc=none` and `--libc=system`, delegating to host libc only for
  `malloc`/`calloc`/`realloc`/`free`, `pthread_*`, `dlopen`/`dlsym`/`dlclose`/`dlerror`,
  and `getenv` under `--libc=system`.
- **Portable C11 shim retained strictly for `--backend=c` and Stage 0:**
  `tess/runtime/tess_rt.{h,c}` is used exclusively when targeting `--backend=c`
  (including the single-file `stage0/tess0.c.xz` bootstrap seed); `--backend=c --libc=none`
  is rejected (use `--backend=native --libc=none` for freestanding binaries).
- **Pure-Tess compilation pipeline (zero external assembler, zero `ar`, zero runtime `cc -c`):**
  - Maps Tess target + OS (`TargetOs`: `.host`, `.linux`, `.macos`, `.windows`)
    to the `granite/` target (`x86_64-linux-elf`, `x86_64-macos-macho`,
    `x86_64-windows-coff`, `aarch64-linux-elf`, `aarch64-macos-macho`), compiles
    MIR → `granite/` → `.o`/`.obj` directly in-process, emits GNU/BSD `.a`
    static archives natively via `granite/src/obj/archive.tess`, and links
    executables or shared libraries against the cached pure-Tess `libtess_rt_<hash>.a`.
  - On Windows (`x86_64-windows`), emits Win64 SEH `.pdata`/`.xdata` unwind
    tables and 4 KiB `___chkstk_ms` / `__chkstk` stack probes, accessing TLS
    evidence heads via `tess_rt_ev_heads_ptr`.
  - When cross-targeting `--target=x86_64-windows` on Linux/macOS, the native
    driver resolves the Windows linker in order `$TESS_WIN_CC` →
    `zig cc -target x86_64-windows-gnu` → `x86_64-w64-mingw32-gcc` (no external
    `ar` needed for `.a` archives), and `tess run` / `tess test` execute `.exe`
    artifacts automatically under `$TESS_WINE` (default `wine` with `WINEDEBUG=-all`).

### Native C11 Code Generation

Opt-in native backend selected via `--backend=c`, `.backend = "c"` in
`package.tess`, or automatically when `--emit-c` or `-o *.c` is passed without
an explicit `--backend` (useful when full LLVM/GCC `-O2`/`-O3` C optimizations,
disjoint-region `restrict` auto-vectorization, portable C11 Stage 0 seed
generation via `tess build publish-stage0`, or `#include`-based C header macros/inline
functions are desired). Compiles any closed, verified Runtime MIR module for
`Target.x86_64` or `Target.aarch64` (`--target=native|x86_64|aarch64`) into
deterministic, warning-free C11 source.

`CEmitOptions`:
- `emit_main_wrapper: Bool = false`: emits a C
  `int main(int argc, char** argv)` wrapper that captures CLI arguments, calls
  idempotent `tess_init_globals()`, and invokes the module's entry function
  (`mod.entry_func` or `main`).
- `emit_tess_rt: Bool = true`: conditionally emits native C implementations for
  referenced `"tess_rt"` and `"env"/"console_log"` imports.
- `emit_static_asserts: Bool = true`: emits C11 `_Static_assert` checks
  validating `sizeof`/`_Alignof` on every generated typedef (enabled in `debug`
  and `release-safe`, disabled in `release-fast`).
- `c_headers`: extra C headers to `#include` at the top of the generated `.c`
  file (supplied via `--c-header`).

#### Type Layout, `_Static_assert` & Disjoint-Region `restrict`

C11 type and pointer-aliasing rules:

- **Exact-layout topological typedefs:** Emits all non-void aggregate, slice,
  tagged-optional, array, vector, union, closure, and function-pointer types
  (`tess_tN`) in valid C topological dependency order:
  - **Scalars & wide numerics:** `Bool` → `uint8_t`; integers `<= 64` bits →
    exact-width `<stdint.h>` types (`int8_t`..`uint64_t`) with bit-width
    masking/sign-extension helpers for arbitrary widths (`1..=256`); `65..=128`
    bits → `tess_i128` / `tess_u128` (`__int128`); `129..=256` bits →
    4×`uint64_t` `tess_i256` / `tess_u256` structs (emitted only when used);
    `F16` → `uint16_t` with portable IEEE-754 `tess_f16_to_f32` /
    `tess_f32_to_f16` helpers; `F32`/`F64`/`F128` → `float`/`double`/`tess_f128`
    (`__float128` or `long double`).
  - **Zero-sized types & niche optionals:** `unit`, `never`, and 0-byte
    aggregates lower to `void` and are omitted from C parameter lists. `opt T`
    with `.null_pointer_niche` lowers transparently to `uint8_t*` (`NULL` =
    `null`); `.tagged` optionals lower to `_Alignas`-aligned structs
    `{ T val; [pad]; uint8_t tag; }`.
  - **Structs, bitpacked structs, unions & arrays:** Standard structs lay out
    fields sorted by `bit_offset / 8` with explicit `_Alignas(N)` and
    `uint8_t _pad*[...]` gaps matching Tess's `DataLayout` byte-for-byte.
    `bitpacked` structs, `union`s, and over-strided arrays lower to aligned
    byte-array structs (`_Alignas(N) uint8_t bytes[M]`) accessed via `memcpy`
    and bit-precise `tess_load_bits_*`/`tess_store_bits_*` helpers, avoiding C
    strict-aliasing UB.
  - **Static layout verification:** Every non-`fn_ref` typedef emits
    `_Static_assert(sizeof(tess_tN) == S && _Alignof(tess_tN) == A, ...)` when
    `emit_static_asserts` is enabled, guaranteeing ABI parity with `/refl/*`
    layout reflection.
- **Disjoint-region `restrict` qualification (`Emitter.paramIsRestrict`):** Any
  raw pointer parameter (`ptr` / `buffer` / niche `opt ptr`) belonging to a
  static non-default region (`MemoryId != mod.default_memory`, excluding `'C`)
  is emitted with C11 `restrict` (`uint8_t* restrict pN`) **only** when no other
  parameter transitively reaches `my_mem` (scanning inside `opt`, `struct`,
  `array`, `union`, `slice`, and `closure` environments) and the function body
  does not access globals or opaque calls that may alias `my_mem`. This safely
  communicates Tess's static region disjointness to Clang/LLVM's alias analysis.
- **Stack frames & strict-aliasing safety:** Addressable `StackSlot`s allocate a
  single function-local `_Alignas(frame_align) uint8_t __frame[frame_size]`
  buffer. All memory `load` / `store` instructions use `memcpy` on `uint8_t*`
  addresses; `.safe` mode fills `const_undef` and `.undef` globals with `0xAA`
  poison bytes and traps on invalid `Bool` (`> 1`) or null/misaligned
  dereferences.

#### Runtime Preamble, Exception Handling & One-Shot Fiber Runtime

Runtime support rules:

- **Self-contained C11 preamble:** Emits portable
  helpers for `tess_trap()` (`__builtin_trap`), `tess_unreachable()`
  (`__builtin_unreachable`), trapping/checked/wrapping/saturating arithmetic
  (`<= 128` bits), bit-manipulation (`clz`, `ctz`, `popcnt`, `rotl`, `rotr`),
  bitfield load/store, and IEEE-754 `f16` conversion, using only standard
  C11/POSIX headers (`<stdint.h>`, `<stddef.h>`, `<stdbool.h>`, `<string.h>`,
  `<math.h>`, `<stdlib.h>`).
- **Status-return exception handling (zero `setjmp`/`longjmp`, zero `volatile`):**
  - Uses the exact same ABI as Native SSA via `~/mir/opt/eh_analysis`: non-unwinding
    functions keep standard C signatures; unwinding functions return `uint8_t`
    (void), `tess_eh_{w,l,s,d}` (scalar `{ val, unwound }`), or `uint8_t` with a
    leading `T* __ret` out-pointer (aggregate). Unwinding `fn_ref` typedefs carry
    `FnSig.can_unwind` separately from C-ABI `external` function pointers.
  - Cold unwind payloads live in a single thread-local slot
    (`_Thread_local tess_exn_t tess_eh_cur`, holding `tag: uint32_t`,
    `payload_size: uint64_t`, and `_Alignas(16) uint8_t payload[256]`) touched
    only on throw/catch.
  - `try_table` emits ordinary structured C blocks with a cold catch label
    (`goto eh_catch_N;` on `TESS_UNLIKELY(unwound)`), allowing the C compiler to
    keep all locals (`lN`) and label results (`lrN`) in registers without
    `volatile`.
  - `throw` lowers to `tess_eh_set(tag, &val, sizeof(val))` followed by a local
    `goto` or status return; checked arithmetic/cast failures call
    `tess_eh_set_reject()` (tag `0`).
- **Conditional one-shot WasmFX fiber runtime (`tess/runtime/tess_rt.{h,c}`):**
  - Enabled automatically in precompiled `libtess_rt.a` on x86_64/aarch64 and
    conditionally via `#define TESS_RT_ENABLE_FIBERS 1` in single-TU C11
    (`--backend=c`) **only** when `moduleUsesContinuations` detects continuation
    MIR ops (`effect_suspend`, `cont_new`, `cont_bind`, `cont_resume`,
    `cont_resume_throw`, `cont_stack_alloc`, `cont_stack_free`), keeping Stage 0
    `tess0.c` free of inline assembly.
  - Implements zero-dependency inline-assembly context switching
    (`tess_ctx_switch` + `tess_fiber_entry_asm`) for **x86_64 SysV ABI** (`rsp`,
    `rbp`, `rbx`, `r12`–`r15`, `rip` with 16-byte stack alignment), **x86_64
    Win64 ABI** (`%rcx`/`%rdx`, `rsp`, `rbp`, `rbx`, `rdi`, `rsi`, `r12`–`r15`,
    `rip`, TEB `%gs:0x08`/`%gs:0x10` stack bounds, `xmm6`–`xmm15`, and 32-byte
    shadow space), and **aarch64 AAPCS64** (`x19`–`x30`, `sp`, and callee-saved
    SIMD registers `d8`–`d15`).
  - Each `tess_cont_t` owns a 64 KiB heap-allocated stack
    (`TESS_FIBER_STACK_SIZE`), transfer/bind buffers
    (`_Alignas(16) uint8_t xfer[256]`, `bind_buf[256]`, matching the static
    256-byte unwind/continuation payload ceiling enforced across all targets),
    and an entry trampoline (`tess_cont_tramp_fN`) generated per `cont_new`
    target.
  - Unhandled `suspend_tag` values inside nested fibers propagate upward across
    fiber boundaries to the enclosing handler. Abandoned continuations
    (`cont_resume_throw` → `tess_cont_abort`) resume the fiber with
    `abort_throw = 1`, throwing `abort_tag` inside the suspended fiber to run
    all pending LIFO `defer` and `unwind defer` handlers before destroying the
    fiber stack.

#### Native C FFI (`external "c"`) & Native `tess_rt` Shims

Native C interop rules:

- **`external "c"/"sym"` direct C FFI:**
  - Symbols imported from module `"c"` emit unmangled C identifiers (`sym`) and
    `extern` linkage; defined functions and `shared` globals with
    `external "c"/"sym"` or bare `external "sym"` emit unmangled external
    definitions (`sym`) using the pure C ABI; other `public` defined Tess
    functions emit non-`static` mangled symbols (`tess_f<id>_<name>`) and
    non-`public` functions emit `static` symbols.
  - Automatic `extern` prototype emission is skipped when `--c-header` is
    provided (so the included header's prototype is authoritative) or when `sym`
    is a standard C library function (`strlen`, `malloc`, `free`, `memcpy`,
    `sin`, `cos`, `printf`, etc.).
- **Static C11 runtime library (`tess/runtime/tess_rt.{h,c}`):**
  - Embedded into the compiler (`src/runtime/embed_rt.tess`, generated by `tess build rt`).
  - Native SSA builds precompile and cache `libtess_rt_<hash>.a` once per `(tess_rt_hash, CC, target, mode, is_pic)` and emit only a thin per-module C companion (`tess_rt.h` + struct typedefs + native externs + continuation trampolines + `main`/test runner).
  - Single-TU C11 builds (`--backend=c` and Stage 0 `tess0.c`) emit `#define TESS_RT_STATIC 1` followed by `tess_rt.h` and `tess_rt.c` verbatim so the output remains a single self-contained C11 file.
  - All `external "tess_rt"/"<sym>"` declarations emit fixed symbol names `tess_rt_<sym>` with stable C-ABI scalar/pointer signatures:
    - I/O & host: `stdout_write`, `stderr_write`, `stdin_read`, `args_count`,
      `args_get`, `argv0`, `host_os`, `host_arch`, `exit`, `clock_now`
      (`CLOCK_MONOTONIC`), `clock_wall_ns`, `sleep_ms`, `isatty`, `env_get`
      (`getenv`).
    - Filesystem & process: `fs_read_file`, `fs_write_file`, `fs_stat`,
      `fs_open_read`, `fs_open_write`, `fs_read`, `fs_write`, `fs_close`,
      `fs_rename`, `fs_remove`, `fs_mkdir`, `fs_cwd`, `fs_realpath`,
      `fs_list_dir`, `fs_chmod`, `fs_symlink`, `proc_run`, `proc_run_capture`,
      `proc_run_ext`, `proc_spawn`, `proc_kill`, `proc_wait`.
    - Virtual memory: `vmem_map`, `vmem_unmap`, `vmem_protect` (backed by
      POSIX `mmap`/`munmap`/`mprotect`, or `VirtualAlloc`/`VirtualFree` on
      Windows).

#### C Compiler Driver & C-Header Bindgen

- **C compiler invocation:**
  - Invokes `${CC:-cc} -std=c11` (e.g. `cc`, `gcc`, or `clang`).
  - Optimization flags follow the build mode: `debug` → `-O0 -g`, `release-safe`
    → `-O2`, `release-fast` → `-O3`.
  - Artifact kind is inferred from the output path (`inferArtifactKind`):
    - **Executable (default):** links with `-I`, `-L`, `-l`, and `-lm` (and sets
      `emit_main_wrapper = true`).
    - **Static library (`.a`, `.lib`):** compiles with `-c` to a temporary `.o`
      and archives via `${AR:-ar} rcs`.
    - **Shared library (`.so`, `.dylib`, `.dll`):** compiles and links with
      `-shared -fPIC`.
    - **C source only (`.c`):** writes the generated C11 directly without
      invoking the C compiler.
- **C-header → Tess bindgen:**
  - Triggered by `tess bindgen --lang=tess <header.h>` (or automatically when
    the input path ends with `.h`/`.hpp`).
  - Runs the built-in self-hosted C99/C11 preprocessor (`preproc.tess`) and
    declaration parser (`parser.tess`) with target-aware predefined macros,
    built-in virtual freestanding C headers (`<stdint.h>`, `<stddef.h>`,
    `<stdbool.h>`, `<limits.h>`, `<float.h>`, `<stdarg.h>`, `<inttypes.h>`,
    `<stdalign.h>`), `-I` include directories, and `-D` defines, translating the
    parsed C declarations directly into a typed Tess module (with optional
    `.bindgen.tess` or JSON bind-and-patch overrides via `--config`):
    - Integer and string constants (`enum` items, `static const` integer
      constants, and object-like `#define` macros) → `public Name = ...`
    - Forward-declared opaque structs (`struct Foo;`) →
      `public Foo = newtype Opaque`, and opaque pointer handles
      (`typedef struct Foo_T* Handle;`) → `public Handle = opt ptr 'C Foo_T`
    - `void*` pointers and pointers to skipped/filtered records →
      `[opt] ptr 'C Opaque`
    - `struct`s / `union`s →
      `public Name = [newtype] struct/union { .field: Type, ... }` (detecting
      recursive cycles for `newtype` and skipping bitfield / transitively-skipped
      by-value structs)
    - Non-variadic external C function prototypes →
      `public Name = external "c"/"Name" fun (...) -> Ret with [/host/Interop]`
      (mapping `char*` / `const char*` C strings to
      `[opt] ptr 'C buffer [/attr/sentinel 0] U8`, `uint8_t*` to
      `[opt] ptr 'C U8`, and `void*` to `[opt] ptr 'C Opaque`)
    - C function pointers (`Ret (*PFN)(...)`, e.g. `PFN_vk*`) →
      `[opt] ptr 'C (fun (...) -> Ret with [/host/Interop])` (variadic `...` C
      function pointers fall back to `[opt] ptr 'C Opaque`)
    - Optional repeatable `--prefix <pfx>` filters emitted symbols by name
      prefix (e.g. `--prefix=vk --prefix=Vk`).

### Binaryen `wasm-opt` Post-Pass

In the native CLI driver (`tess build`, `tess run`, `tess test`,
`tess dump wat`), the optional Binaryen `wasm-opt` post-pass resolves `$WASM_OPT`
→ sibling `wasm-opt` next to `tess` → `wasm-opt` on `PATH` and invokes it with
all Tess
Wasm feature flags enabled (`--enable-multimemory`,
`--enable-exception-handling`, `--enable-gc`, `--enable-reference-types`,
`--enable-simd`, `--enable-bulk-memory`, `--enable-sign-ext`,
`--enable-mutable-globals`, `--enable-nontrapping-float-to-int`,
`--enable-multivalue`, `--enable-tail-call`, `--enable-typed-continuations`).

- **Flags:** `--wasm-opt` (defaults to `-O2`),
  `--wasm-opt=<none|O1|O2|O3|Os|Oz>`, `--no-wasm-opt`.
- **Validation order:** `wasm-opt` runs *before* `--validate` (in-process
  `wasmparser` in `tess`, or `wasm-opt -O0` fallback in `tess-min`), so
  validation verifies the final optimized binary.
- **Graceful fallback:**
  - When `wasm-opt` is not installed: errors if explicitly requested via
    `--wasm-opt`, or warns and emits unoptimized Wasm when auto-enabled by a
    release build mode.
  - If Binaryen rejects a module, the driver logs a concise one-line warning and
    falls back to the MIR+emitter-optimized Wasm binary.

### SPIRV-Tools `spirv-opt` & `spirv-val` Post-Pass

Mirroring `wasm-opt` for GPU targets (`--target=spirv32`, `--target=spirv64`,
and `tess dump spv`), the driver resolves
`$SPIRV_OPT` / `spirv-opt` and `$SPIRV_VAL` / `spirv-val` (env var → sibling
binary next to `tess` → `PATH`) and invokes them targeting `vulkan1.3` (with
`--scalar-block-layout` for validation).

- **Flags:** `--spirv-opt` (defaults to `-O`), `--spirv-opt=<none|O|Os>`,
  `--no-spirv-opt`.
- **Validation order:** `spirv-opt` runs *before* `--validate`, so validation
  verifies the final optimized binary.
- **Graceful fallback:**
  - When `spirv-opt` is not installed: errors if explicitly requested via
    `--spirv-opt`, or warns and emits unoptimized SPIR-V when auto-enabled by a
    release build mode.
  - If `spirv-opt` reports an error, the driver logs a concise one-line warning
    and falls back to the MIR-optimized SPIR-V binary.

### Build Mode & Playground Matrix

#### CLI Build Mode Defaults

| Mode | `SafetyMode` | `--mir-opt` | `EmitOptions.optimize` | `--wasm-opt` | `--spirv-opt` | Native (`SSA` / `C11`) | Export EH Tags |
|---|---|---|---|---|---|---|---|
| `debug` (`--debug`) | `.safe` | `none` | `false` | `none` | `none` | Native SSA `-O0` (or C `-O0 -g`); `_Static_assert` on | On |
| `release-safe` (`--release`, default) | `.safe` | `full` | `true` | `O2` | `O` | Native SSA opt + C rt `-O2` (or C `-O2`); `_Static_assert` on | On |
| `release-fast` (`--release-fast`) | `.unchecked` | `full` | `true` | `O3` | `O` | Native SSA opt + C rt `-O3` (or C `-O3`); `_Static_assert` off | Off |

#### Browser Playground

- Built directly by the self-hosted compiler via `tess build playground` into a
  zero-import freestanding `tess.wasm` module with the standard library
  embedded in-binary.
- `tess_compile` and `tess_dump` expose bitflags for `mirOpt` (`none` / `basic`
  / `full`), `optimizeEmitter`, and `unchecked`.
- The Playground toolbar provides an **Optimization** selector (`Debug (unopt)`,
  `Basic (MIR + Emit)`, `Release Safe`, `Release Fast`) and a **Compare** toggle
  that renders **WAT**, **WGSL**, **SPIR-V**, **MIR**, or **Binary**
  side-by-side for any two optimization levels with live byte-size / line-count
  deltas. In `Release Safe` and `Release Fast`, the Playground lazily loads
  optional `wasm-opt.wasm` (Binaryen) and `spirv-opt.wasm` (SPIRV-Tools)
  Wasm32-WASI sidecars.

### Verification & Differential Testing

- **Self-hosted compiler & backend unit tests (`tess build test-unit`):**
  - Frontend, Core IR, typechecker, and elaborator unit suites covering lexing,
    parsing, reduction, subtyping, elaboration, and NbE.
  - MIR lowering, verifier, and optimizer unit tests checking `compactBody`,
    constant folding, algebraic identities, DCE, stack-slot promotion, struct
    SROA, multi-memory forwarding, closure devirtualization, inlining, and
    bisimulation ICF (with per-pass verification enabled).
  - Backend, LSP, driver, and build-system unit suites for Wasm32, SPIR-V,
    native SSA/C11, LSP 3.17 protocol flows, and pure-Tess build graphs.
- **End-to-end CLI & cross-backend parity tests (`tess build test-cli`):**
  - Compiles and executes fixtures and `examples/` programs across Native SSA
    (`--backend=native`), C11 (`--backend=c`), Wasm32 (Wasmtime v51 via production
    `tess`), and SPIR-V 1.6,
    asserting identical stdout and exit codes across backends and optimization
    levels (`debug` / `release-safe` / `release-fast`), plus `fmt`, `bindgen`,
    `watch`, and `lsp` integration tests.
- **3-stage self-hosting fixed-point bootstrap (`tess build bootstrap`):**
  - Compiles `Stage 0 (C11 seed or prior tess) -> Stage 1 -> Stage 2 -> Stage 3`
    and verifies byte-for-byte identity between Stage 2 and Stage 3 emitted
    `.ssa`, `_rt.c`, and `.text` machine code.
- **Playground & site smoke suite (`tess-lang.dev/` `tess build test`):** Verifies
  `tess.wasm`, curated `examples/`, Markdown documentation snippets (`reference.md`,
  `walkthrough.md`), specification anchors, live hover, SPIR-V/opt sidecars,
  generated site pages/links, and JS multi-memory hot-reload in Node.js.

## Driver & Toolchain

> **Scope:** Design, CLI interface, project model (`package.tess` /
> `build.tess`), execution runtime (`tess_rt`), diagnostic formatting,
> interactive REPL, formatter, watch mode, caching, and packaging architecture
> of the `tess` compiler driver and integrated `tess lsp` server.

### Driver Overview & Design Philosophy

The `tess` driver is a **lightweight, project-aware toolchain** built around
four principles:

1. **Zero-config single-file workflow:** Running `tess run hello.tess`,
   `tess build hello.tess`, or `tess check hello.tess` works immediately on any
   standalone `.tess` file (or `-` for stdin) without requiring a manifest or
   project scaffolding.
2. **Project-aware when a `package.tess` exists:** Inside a directory tree
   containing `package.tess`, commands automatically discover the package root,
   source tree (`src/`), entry point (`src/main.tess`), local dependencies
   (`/<pkg>/...`), and build defaults, sharing that exact view with
   `tess lsp`.
3. **Self-contained, single-binary release:** The shipped release `tess` binary
   (packaged via `tess build dist` / `tess build release` and installed by
   `tessup`) is a single relocatable executable alongside `std/`. It statically
   embeds the self-hosted Native SSA backend (`granite/` + `mica/`), the LSP 3.17
   server (`tess lsp`), Wasmtime v51, in-process Wasm validation (`wasmparser`),
   in-process WAT disassembly (`wasmprinter`), and a pure-Tess POSIX raw-mode
   terminal line editor for `tess repl`. For fast local compiler development and
   zero-Rust bootstrapping, `tess build min` builds a pure-Tess zero-dependency
   minimal binary (`tess-out/bin/tess-min`, with Native SSA + `tess lsp`), while
   `tess build` links Wasmtime (`tess-out/bin/tess`).
4. **Effect-aligned capability security:** Both `package.tess` build hooks and
   `tess run` executions run in Wasmtime with explicit, driver-controlled host
   capabilities (default-deny filesystem/env access unless granted via CLI
   flags).

### Configuration Precedence & Environment Variables

All driver settings resolve according to the following strict precedence order
(highest to lowest):

1. **Explicit CLI flags** (e.g., `--mode`, `--target`, `--package-root`,
   `--color`)
2. **Environment variables** (`TESS_*` and standard terminal conventions)
3. **Project manifest** (`package.tess`, when discovered or specified via
   `--manifest`)
4. **Built-in driver defaults**

#### Recognized Environment Variables

| Variable | Effect |
|---|---|
| `TESS_STDLIB_ROOT` | Default `--stdlib-root <dir>` override for `/` standard library modules. |
| `TESS_HOME` | Override root Tess user directory (default: `~/.tess` on Unix, `%USERPROFILE%\.tess` on Windows). Package cache lives at `$TESS_HOME/pkg/`. |
| `TESS_PKG_CACHE_DIR` | Override content-addressed remote package cache directory (precedence: `$TESS_PKG_CACHE_DIR` → `$TESS_HOME/pkg` → `$TESSUP_HOME/pkg` → `~/.tess/pkg`). |
| `TESS_OFFLINE` | When set to `1`, `true`, or `yes`, enables `--offline` mode globally (forbids all network dependency fetches). |
| `TESS_CACHE_DIR` | Override location of the driver cache directory (default: `<project>/.tess-cache` or OS cache dir). |
| `TESS_COLOR` | Default `--color` mode (`auto`, `always`, `never`). |
| `NO_COLOR` | Standard [no-color.org](https://no-color.org/) convention: when set and non-empty, disables ANSI color under `--color=auto`. |
| `CLICOLOR_FORCE` | When set and non-zero, forces ANSI color under `--color=auto` (overridden by explicit `--color=never`). |
| `TESS_REPL_HISTORY` | Path to REPL history file (default: `$XDG_STATE_HOME/tess/repl_history` or `~/.tess_history`). |
| `CC` | Override the C compiler/assembler/linker invoked for `--target=native\|x86_64\|aarch64` (default: `cc`). |
| `AR` | Override the archiver invoked for `.a` static library outputs (default: `ar`). |
| `TESS_WIN_CC`, `TESS_WIN_AR` | Override the cross-C compiler/archiver for `--target=x86_64-windows` on non-Windows hosts (default: `zig cc -target x86_64-windows-gnu` / `zig ar`, falling back to `x86_64-w64-mingw32-gcc` / `-ar`). |
| `TESS_WINE` | Override the `wine` binary used by `tess run`/`tess test`/`tess build test-windows` when executing Windows `.exe` outputs on non-Windows hosts (default: `wine`). |
| `WASM_OPT` | Override the `wasm-opt` binary (default: sibling `wasm-opt` → `wasm-opt` on `PATH`). |
| `SPIRV_OPT`, `SPIRV_VAL` | Override `spirv-opt` / `spirv-val` (default: sibling binary → `PATH`). |

### Project Model & `package.tess` Manifest

#### Root Discovery

When a command is invoked:
- If `--manifest <path>` is provided, the driver loads that `package.tess`
  directly and treats its parent directory as the project root.
- Otherwise, the driver walks upward from the target input file's directory (or
  the current working directory if no file argument is given) until it finds a
  `package.tess` file or reaches the filesystem root.
- If `--no-manifest` is passed, manifest discovery is skipped and single-file
  mode is forced.

#### Directory Layout

Inside a `package.tess` project, the default layout is:

```text
my_project/
├── package.tess          # Declarative project manifest (pure comptime table `{ ... }`)
├── build.tess            # Optional effectful build script (linked via `.build` in `package.tess`)
├── src/                  # Default `~/` package root
│   └── main.tess         # Default entry module for `build`, `run`, `check`
├── test/                 # Optional dedicated test modules (in addition to inline `test` items in `src/`)
├── tess-out/             # Default build artifact output directory (gitignored)
└── .tess-cache/          # Content-addressed driver cache (gitignored)
```

In **single-file mode** (no `package.tess` found):
- `~/` resolves relative to the input file's parent directory (or `.` for stdin
  `-`).
- `tess build <file.tess>` writes `<stem>.wasm` alongside the input file (or
  `out.wasm` for stdin) unless `-o` is specified.

#### Hybrid Evaluation Model

Because `tess lsp` and core zero-dependency `tess` (`package.tess`) operate in
pure Tess without Wasmtime, project configuration separates declarative
metadata from effectful build logic across two tiers:

1. **Tier 1: Declarative Manifest (`package.tess`, NbE).** `package.tess` is a
   bare structural table expression `{ ... }` evaluated purely at compile time
   by the compiler's NbE engine. This guarantees that `tess lsp`, `tess check`,
   `tess fmt`, and core zero-dependency `tess` builds can resolve package name,
   source root, entry file, targets, defaults, and dependency paths
   instantaneously without Wasmtime.
2. **Tier 2: Optional Build Script (`.build = "build.tess"` or `"build/main.tess"`).**
   When custom build logic is needed, `package.tess` links out to a separate
   Tess build script (optionally inside a `build/` sub-package with its own
   `build/package.tess` for `~/...` helper modules). By default, core
   zero-dependency `tess` compiles the script natively via the self-hosted
   Native SSA backend (with `--backend=c` also available during cold Stage 0
   bootstraps), caches the runner binary in `.tess-cache/build/v1-<sha256>.bin`,
   and runs `public build = fun b: ptr $R (/build/Builder R) -> ()` with structured
   `-Dkey=val` options and step selection (`tess build [step]`, `--list-steps`).
   Passing `--sandbox` or setting `.build_sandbox = true` (or using the
   0-arg `public build = fun -> () with /build/BuildEffects` compatibility form)
   dispatches to the Wasmtime-sandboxed runner in production `tess`.

#### Declarative `package.tess` Schema

```tess
;;; example package.tess
{
    .name = "my_app",
    .version = "0.1.0",
    .src = "src",               ;; `~/` root relative to package.tess (default: "src")
    .entry = "src/main.tess",   ;; default entry module (default: "<src>/main.tess")
    .build = "build.tess",      ;; optional path to native (or sandboxed) build script
    .build_sandbox = false,     ;; optional: force Wasmtime sandbox for `.build` (default: false)
    .out_dir = "tess-out",      ;; artifact output dir (default: "tess-out")
    .target = "wasm32",         ;; default target (default: "wasm32")
    .backend = "native",        ;; default native codegen backend: "native" (default) | "c"
    .libc = "auto",             ;; optional native libc policy: "auto" (default) | "none" | "system"
    .mode = "debug",            ;; default build mode: "debug" | "release-safe" | "release-fast"
    .stack_size = 65536,        ;; default Wasm shadow stack in bytes
    .extra_heap_pages = 1,      ;; default extra 64 KiB heap pages
    .c_headers = [],            ;; default `--c-header` includes (relative to package.tess or system)
    .include_dirs = [],         ;; default `-I` include directories (resolved relative to package.tess)
    .lib_dirs = [],             ;; default `-L` library directories (resolved relative to package.tess)
    .libs = [],                 ;; default `-l` native libraries
    .link_cpp = false,          ;; link C++ stdlib (`-lc++` on macOS, `-lstdc++` on Linux)
    .targets = {                ;; optional named targets selectable via `--target-name=<name>`
        .tool = {
            .entry = "src/tool.tess",
            .target = "native",
            .mode = "release-safe",
            .libs = ["m"],
        },
    },
    .deps = {
        ;; local path shorthand or table: maps `/<dep_name>/...` to that package's `src` root
        .json = "../tess-json",
        .geom = { .path = "./vendor/geom" },
        ;; hash-pinned Git dependency (at most one of `.rev`, `.tag`, `.branch`; optional `.subdir`)
        .grout = {
            .git = "https://github.com/tess-lang/grout.git",
            .tag = "v0.3.0",
            .hash = "sha256-...",
        },
        ;; hash-pinned archive/tarball dependency (`.tar.gz`, `.tgz`, `.tar.xz`, `.tar.zst`, `.tar.bz2`, `.tar`, `.zip`)
        .sdk = {
            .url = "https://example.com/sdk-1.0.0.tar.gz",
            .hash = "sha256-...",
            .archive_hash = "sha256-...", ;; optional raw archive SHA-256 verified before extraction
            .strip_prefix = true,         ;; default: auto-unwrap single top-level directory
            .subdir = "packages/sdk",     ;; optional safe relative subdirectory
        },
    },
    .overrides = {              ;; optional root-level local path overrides applied to direct & transitive deps
        .grout = "../grout",
    },
    .vendor_dir = "vendor",     ;; optional vendor directory checked before `~/.tess/pkg/` (default: `<root>/vendor`)
    .lint = {                   ;; optional lint severity overrides for `tess lint` and `tess lsp`
        .style = "warn",        ;; group (`all`, `style`, `correctness`, `hygiene`, `perf`) or rule name
        .empty_catch = "allow", ;; levels: "allow" | "info" | "warn" | "deny"
    },
    .mod = "mod.data.tess",     ;; optional mod manifest path or inline `{ .id, .version, .deps, .provides, .requested_caps, .assets }` embedded into `tess.mod` Wasm custom section
}
```

#### Local & Hash-Pinned Remote Dependency Resolution (`/<pkg>/...`)

- Each entry in `package.deps` registers package `<dep>` under the `/` root
  namespace (`/<dep>/...`). Entries accept either a string path shorthand
  (`.foo = "../foo"`) or a dependency table (`{ .path = "..." }`,
  `{ .git = "...", .rev|.tag|.branch = "...", .hash = "sha256-...", .subdir = "..." }`,
  or `{ .url = "...", .hash = "sha256-...", .archive_hash = "sha256-...", .strip_prefix = true, .subdir = "..." }`).
- **Canonical tree hashing (`tess-pkg-tree-v1`):** `.hash` pins an OS-independent
  SHA-256 hash (`"sha256-<64-lowercase-hex>"`) computed over sorted POSIX
  relative paths and file contents (excluding `.git/`, `.tess-cache/`, and
  `tess-out/`, and rejecting symlinks that escape the package root). Because the
  hash covers the canonical extracted tree rather than compressed archive bytes,
  `.git` checkouts, `.url` tarballs, and vendored directories share one unified
  content-addressed identity under `~/.tess/pkg/sha256-<hex>/`.
- **Reproducible lockfile (`package.lock.tess`):** Pure-Tess table file
  (`{ .lock_version = 1, .packages = { ... } }`) written alongside `package.tess`
  whenever remote dependencies are resolved (evaluated via Tier-1 NbE and
  formatted canonically). Pass `--locked` to require an up-to-date lockfile
  without modifying it.
- **Resolution precedence & offline/vendored builds:**
  1. CLI `--override-dep <name>=<path>` overrides (highest precedence; applies
     to both direct and transitive dependencies).
  2. Root manifest `.overrides = { .name = "../path" }`.
  3. Direct local `.path` / string dependencies relative to the declaring
     `package.tess`.
  4. Vendored directory (`--vendor-dir` → `.vendor_dir` → `<root>/vendor/<name>`),
     hash-verified against the pinned `.hash`.
  5. Content-addressed global cache (`~/.tess/pkg/sha256-<hex>/`).
  6. On cache miss, CLI commands fetch via `git` or `curl` + `tar`/`unzip`
     (validating archive entry paths against traversal before extraction), verify
     cryptographic hashes, and atomically install into `~/.tess/pkg/`. Passing
     `--offline` (or `TESS_OFFLINE=1`), `tess lsp`, and embedded `libtess` never
     perform network I/O.
- **Package CLI (`tess pkg`):** `tess pkg fetch [url]`, `tess pkg update [deps...]`,
  `tess pkg vendor [-o <dir>]`, `tess pkg hash <path|url>`, `tess pkg tree`, and
  `tess pkg verify`.
- **Diamond deduplication, cycles & visibility:** Identical canonical roots or
  hashes deduplicate automatically; conflicting hashes for the same package name
  emit a manifest error unless resolved via `.overrides` or `--override-dep`.
  Package visibility (`protected` vs `public`), cycle detection, and built-in
  namespace shadowing checks apply uniformly across local, cached, and vendored
  packages.

### CLI Grammar, Build Modes & Flag Hygiene

#### General Synopsis

```text
tess <command> [options] [arguments] [-- <passthrough-args...>]
```

#### Build Modes & Safety

Rather than ad-hoc combinations of safety and optimization flags, the driver
defines three named **build modes**:

| Mode | Shorthand | `SafetyMode` | `DebugInfo` | MIR Opt | Emitter Opt | `wasm-opt` | `spirv-opt` | Native (`SSA` / `C11`) | MIR Verify | Export EH Tags | Intended Use |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `debug` | `--debug` | `.safe` | `full` | `none` | Off | `none` | `none` | Native SSA `-O0` (or C `-O0 -g`) | On | On | Local development, 1-to-1 MIR/WAT/SSA/C debugging |
| `release-safe` (`--release`, default) | `--release` | `.safe` | `line` | `full` | On | `O2` | `O` | Native SSA opt + C rt `-O2` (or C `-O2`) | On | On | Optimized default & production binaries with safety traps & stack traces intact |
| `release-fast` | `--release-fast` | `.unchecked` | `none` | `full` | On | `O3` | `O` | Native SSA opt + C rt `-O3` (or C `-O3`) | On | Off (unless `--export-tags`) | Maximum performance; unchecked arithmetic/bounds UB mode |

- `--mode=<debug|release-safe|release-fast>` sets the mode explicitly.
- `--debug-info=<none|line|full>` (shorthands `-g` = `full`, `--strip` = `none`) overrides the mode's debug metadata tier independently:
  - `none`: omits DWARF/CodeView, `.tess_trace`, `.tess_dbg`, and Wasm debug sections.
  - `line`: emits compact embedded `.tess_trace` (`TTRC` v1) tables for runtime stack traces, minimal DWARF v4 `.debug_line`/`.debug_info` (or CodeView `.debug$S` lines), and Wasm `"name"` custom section (preserving names via `wasm-opt -g`).
  - `full`: additionally emits DWARF v4 `.debug_loc` variable live-ranges (with `dsymutil` `.dSYM` on macOS), CodeView `.debug$T` + `.pdb` on Windows (`zig cc`/`clang`), `.tess_dbg` (`TDBG` v1) Tess-semantic metadata (variables, region capabilities, effect tags, evidence slots, continuation/effect frame notes), and Wasm Source Map v3 (`<out>.wasm.map` + `"sourceMappingURL"`).
- `--safety=<safe|unchecked>` overrides the mode's safety setting independently.
- `--mir-opt[=<none|basic|full>]` / `--no-mir-opt` overrides the self-hosted MIR
  optimizer level (see [MIR Optimizer](#mir-optimizer)).
- `--wasm-opt[=<none|O1|O2|O3|Os|Oz>]` / `--no-wasm-opt` overrides Binaryen's
  post-codegen `wasm-opt` pass (see
  [Binaryen `wasm-opt` Post-Pass](#binaryen-wasm-opt-post-pass)).
- `--spirv-opt[=<none|O|Os>]` / `--no-spirv-opt` overrides SPIRV-Tools'
  post-codegen `spirv-opt` pass (see
  [SPIRV-Tools `spirv-opt` & `spirv-val` Post-Pass](#spirv-tools-spirv-opt--spirv-val-post-pass)).
- `--no-verify` disables MIR verification (useful for compiler debugging only).
- `--export-tags` / `--no-export-tags` explicitly overrides EH tag export
  behavior.

#### Strict Per-Command Flag Validation

Every subcommand validates that all supplied flags are applicable to that
command. Passing an inapplicable flag (for example, `--stack-size` to
`tess check` or `--set-global` to `tess build`) exits with status `2` and prints
a clear error naming the flag and suggesting `tess help <command>`.

Both `--flag value` and `--flag=value` forms are supported for all value-taking
options. `--` terminates option parsing; `tess run`, `tess watch run`, and
`tess build` (forwarding passthrough args to `build.tess`) accept arguments
after `--`.

#### Shared Compilation & Output Flags

Common flags shared across compilation commands (`build`, `run`, `check`,
`test`, `dump`):

| Flag | Description |
|---|---|
| `--manifest <path>` | Explicit path to `package.tess` |
| `--no-manifest` | Ignore any `package.tess` and run in single-file mode |
| `--package-root <dir>` | Override `~/` package root directory |
| `--stdlib-root <dir>` | Override `/` standard library directory |
| `--package-name <name>` | Override package name for `protected` visibility checks |
| `--target <name>` | Target architecture (`wasm32`, `spirv32`, `spirv64`, `native`, `x86_64`, `x86_64-windows`, `aarch64`) |
| `--backend <name>` | Native codegen backend: `native` (default) or `c` |
| `--libc <mode>`, `--no-libc` | Native libc policy: `auto` (default: freestanding for pure-Tess Linux/Windows executables, system libc when using `/c/*`, `-l`/`-L`/`.c_headers`, `staticlib`/`sharedlib`, Linux `/host/dlOpen`, or macOS), `none` (`--no-libc`: require freestanding, error if unsupported), or `system` (always link platform libc) |
| `--mode <mode>` | Build mode: `debug`, `release-safe`, `release-fast` |
| `--debug` / `--release` / `--release-fast` | Mode shorthands |
| `--debug-info <level>`, `-g`, `--strip` | Debug info tier: `none` (`--strip`), `line`, or `full` (`-g`) |
| `--safety <mode>` | Override safety mode: `safe` or `unchecked` (also shorthands `--safe`, `--checked`, `--unchecked`) |
| `--mir-opt[=<level>]`, `--opt[=<level>]` | Run self-hosted MIR optimizer: `none`, `basic`, `full` |
| `--no-mir-opt` | Disable MIR optimizer (even in release modes) |
| `--no-verify` | Skip Runtime MIR verification |
| `--verify-each-pass` | Verify Runtime MIR after every individual optimization pass |
| `--timings` | Print phase timing breakdown to stderr |
| `--no-cache` | Bypass `.tess-cache/` and recompile from scratch |
| `-Werror`, `--warnings-as-errors` | Promote compiler warnings to errors |
| `--max-errors <N>` | Maximum errors printed before suppressing (default: `50`) |
| `--color <when>` | Diagnostic color: `auto` (default), `always`, `never` |
| `--error-format <fmt>` | Diagnostic format: `human` (default), `short`, `json` |
| `-v`, `--verbose` | Print per-stage timings and MIR/Wasm module statistics |
| `-q`, `--quiet` | Suppress warnings and non-essential output |
| `-h`, `--help` | Show command help |

### Subcommand Specifications

#### `tess build`

```text
tess build [file.tess] [options]
```

Compiles a Tess source file (or the `package.tess` project entry when omitted)
to a WebAssembly `.wasm` binary (default), a SPIR-V `.spv` shader
(`--target=spirv32|spirv64`), or a native binary/library
(`--target=native|x86_64|x86_64-windows|aarch64`, using the self-hosted **Native
SSA** backend by default or **C11** via `--backend=c`).

- **Input:** `<file.tess>`, `-` for stdin, or omitted inside a `package.tess`
  project (uses `package.entry`).
- **Output (`-o`, `--output <path>`):**
  - Inside a project: defaults to `<out_dir>/<package_name>.wasm` for `wasm32`,
    `<out_dir>/<package_name>.spv` for SPIR-V, or `<out_dir>/<package_name>` for
    native targets, creating `<out_dir>` if needed.
  - Single-file mode: defaults to `<stem>.wasm` (or `out.wasm` for stdin),
    `<stem>.spv` for SPIR-V, or `<stem>` for native targets.
  - For native targets, output extension selects the artifact kind: executable
    (default), static library (`.a`/`.lib`), shared library
    (`.so`/`.dylib`/`.dll`), `.ssa` (writes printed Native SSA IR without
    assembling/linking), or `.c` (writes emitted C11 without invoking the C
    compiler; automatically selects `--backend=c` when `--backend` is not
    explicitly given).
  - `-o -` writes raw output bytes to stdout.
- **Additional options:**
  - `--stack-size <bytes>` (default: `65536`)
  - `--extra-heap-pages <n>` (default: `1`)
  - `--export-tags` / `--no-export-tags`
  - `--wasm-opt[=<level>]` (`none`, `O1`, `O2`, `O3`, `Os`, `Oz`) /
    `--no-wasm-opt`
  - `--spirv-opt[=<level>]` (`none`, `O`, `Os`) / `--no-spirv-opt`
  - `--validate`: validate emitted Wasm in-process via `wasmparser` (or SPIR-V
    via `spirv-val`)
  - `--emit-abi[=<path>]`: also write a Schema v2 `.tess-abi.json` ABI manifest
    alongside the output (note: `.wasm` outputs also embed the minified Schema v2
    manifest in a `tess.abi` custom section by default)
  - `--emit-spv-manifest[=<path>]` / `--no-spv-manifest`: write or suppress the
    `.tess-spv.json` SPIR-V reflection manifest
  - `--emit <kind>`: select native artifact kind: `exe` (default), `staticlib`, or `sharedlib`
  - `--emit-header[=<path>]`: emit a standalone C11/C++17 header (`.h`) declaring all `external "c"` functions, globals, and transitively reachable types (`-std=c11 -Wpedantic` and `-std=c++17` clean):
    - `Bool` maps to `bool`; integers to `intN_t`/`uintN_t`; floats to `float`/`double`.
    - `ptr R Opaque` maps to `void*`, while nominal `newtype Opaque` types (e.g., `public Foo = newtype Opaque`) emit forward-declared opaque handles (`typedef struct Foo Foo;` -> `Foo*`).
    - Typed pointers and buffers (`ptr R T`, `ptr R buffer T`, nullable `opt ptr ...`) emit `T*`; NUL-terminated byte buffers (`buffer [/attr/sentinel 0] U8`, `/c/CStr`, `/c/ConstCStr`, `/c/NonNullConstCStr`) emit `char*` / `const char*`.
    - Capability-driven `const`: pointers in `'Constant` always emit `const T*`, and pointer parameters in region `R` of an `external "c"` function that declares `/mem/Read R` without `/mem/Write R` / `/mem/Alloc R` / `/mem/End R` emit `const T*`.
    - Named enums with `/attr/backing B` emit ABI-exact fixed-width typedefs (`typedef <C(B)> Name;`) paired with `SCREAMING_SNAKE_CASE` constants (`enum { NAME_VARIANT = ... };`, or `#define` for values outside `int32_t`).
    - Named structs, untagged unions, and `newtype` function pointers emit idiomatic named `typedef struct`/`typedef union`/callback declarations with real field/parameter names (sanitizing C/C++ keywords) and preceding `;;;` doc comments.
  - `--emit-ssa[=<path>]`: keep the printed Native SSA IR file (`.ssa`) on
    native builds (or write it to `<path>`)
  - `--emit-rt-c[=<path>]`: keep the companion C11 runtime file (`.rt.c`) on
    native SSA builds (or write it to `<path>`)
  - `--emit-c[=<path>]`: keep the intermediate generated `.c` file on native
    builds (or write it to `<path>`); automatically selects the C11 backend when
    `--backend` is not explicitly passed
  - `--c-header <header>`: `#include <header>` at the top of generated C11
    (repeatable; used with `--backend=c`)
  - `-I`, `--include-dir <dir>`: add C header search path passed to
    `${CC:-cc}` (repeatable)
  - `-L`, `--lib-dir <dir>`: add native library search path (repeatable)
  - `-l`, `--link-lib <lib>`: link against native library `<lib>` (repeatable)
  - `--target-name <name>`: select a named target from `package.tess` `.targets` (bypasses `.build` script)
  - `-D<key>[=<val>]` / `--set <key>[=<val>]`: pass build-script option to `build.tess` (repeatable)
  - `--list-steps`: list named steps registered by `build.tess`
  - `--sandbox`: force Wasmtime-sandboxed execution for `build.tess` (requires full `tess`)
  - `--no-build-script`: ignore `.build` in `package.tess` and compile directly
  - `--atomic`: write outputs via sibling temp file + atomic `rename` (emitting companion `.tess-abi.json`/`.tess-spv.json` before renaming)
  - `-w`, `--watch`: rebuild on source changes

#### `tess run`

```text
tess run [file.tess | file.wasm] [options] [-- <entry-args...>]
```

Compiles a Tess source file (or project entry) and executes it (source files may
begin with a `#!` shebang line such as `#!/usr/bin/env -S tess run` at byte
offset `0` for direct Unix script execution):
- On `wasm32` (default), compiles in memory and executes in the embedded
  Wasmtime v51 runtime (full `tess`). If the input has a `.wasm` extension,
  skips compilation and executes the precompiled WebAssembly binary directly
  using the same `tess_rt` host environment.
- On native targets (`--target=native|x86_64|x86_64-windows|aarch64`), compiles
  to a temporary native executable via the self-hosted Native SSA backend +
  `${CC:-cc}` linker (default, or `--backend=c`) with native `tess_rt` shims and
  a `main` wrapper,
  and spawns it directly with any passthrough arguments after `--` (works in
  minimal zero-dependency `tess-min` builds with no Wasmtime dependency).

- **Additional options:**
  - `--entry <name>`: exported function to invoke (default: `main`)
  - `--set-global NAME=VAL`: set an exported `shared` global before invoking
    entry (repeatable)
  - `--stack-size <bytes>`, `--extra-heap-pages <n>`, `--validate`
  - Native C FFI flags: `--c-header <header>`, `-I`/`--include-dir <dir>`,
    `-L`/`--lib-dir <dir>`, `-l`/`--link-lib <lib>`
  - **Capability flags** (Wasmtime execution; see
    [Capability Gating](#capability-gating)):
    - `--allow-read[=<path,...>]`
    - `--allow-write[=<path,...>]`
    - `--allow-env[=<var,...>]`
    - `--allow-all`
  - `-w`, `--watch`: recompile and re-run on source changes
- **Arguments after `--`:**
  - If the entry function takes scalar parameters (on `wasm32`), positional
    arguments after `--` are parsed and marshaled directly to the entry
    function's parameters (preserving script invocation).
  - All arguments after `--` are exposed to the program via `tess_rt/args_count`
    and `tess_rt/args_get` on both Wasm32 and native targets.
- **Return value & exit status:**
  - On `wasm32`, non-unit return values (scalars, byte slices/`String`, small
    flat aggregates) are formatted and printed to stdout followed by a newline,
    unless `-q` is set. On native targets, integer entry return values become
    the process exit code.
  - Exits `0` on normal return, `1` on trap / uncaught effect / runtime error,
    `2` on CLI/usage/entry mismatch, or the explicit exit code if the program
    calls `/host/exit` (`tess_rt/exit`).

#### `tess check`

```text
tess check [file.tess] [options]
```

Parses, elaborates, lowers to MIR, and verifies a file or project without
emitting `.wasm` bytes.

- **Additional options:**
  - `--frontend-only`: stop after elaboration/typechecking (skip MIR lowering
    and verification)
  - `-w`, `--watch`: re-check on source changes

#### `tess test`

```text
tess test [paths...] [options]
```

Discovers and runs `test`-visibility declarations (see
[Testing Model (`test` Visibility & `tess test`)](#testing-model-test-visibility--tess-test)).

- **Additional options:**
  - `--target <name>`: target architecture (`native` default, or
    `wasm32`/`x86_64`/`aarch64`; `wasm32` requires a full `tess` build with
    Wasmtime)
  - `--backend <name>`: native codegen backend for native tests (`native`
    default, or `c`)
  - `--filter <substr>`: run only tests whose qualified name contains
    `<substr>` (repeatable; logical OR)
  - `--list`: list discovered test names without executing them
  - `--fail-fast`: stop after the first failing test
  - `--jobs <n>`, `-j <n>`: max concurrent test workers (default: CPU count;
    `1` for serial)
  - `--no-capture`: stream test stdout/stderr live instead of capturing and
    displaying only on failure
  - Native C FFI flags: `--c-header <header>`, `-I`/`--include-dir <dir>`,
    `-L`/`--lib-dir <dir>`, `-l`/`--link-lib <lib>`
  - Capability flags (`--allow-read`, `--allow-write`, `--allow-env`,
    `--allow-run`, `--allow-all`)
  - `-w`, `--watch`: re-run tests on source changes

#### `tess dump`

```text
tess dump <stage> [file.tess] [options]
```

Dumps an intermediate compiler representation to stdout or `-o <path>`.

- **Stages:** `tokens`, `cst`, `ast`, `core`, `mir`, `wat`, `spv`, `c`, `ssa`,
  `abi`.
  - When dumping `mir` with `--mir-opt` set to `basic` or `full` (or via
    `--release` / `--release-fast`), `optimizeModule` runs before printing the MIR.
  - `spv` defaults to `--target=spirv32`, and `c` / `ssa` default to
    `--target=native` when `--target` is not explicitly specified.
- **Additional options:**
  - `-o, --output <path>`: write dump to file (`-` for stdout)
  - `--show-trivia`: include whitespace/comments in `tokens`
  - `--show-origin`: include byte-range origins in `tokens` / `cst` / `ast`
  - `--stack-size <bytes>`, `--extra-heap-pages <n>`, `--export-tags` /
    `--no-export-tags` (for `wat`)
  - `--c-header <header>`: `#include <header>` in dumped C11 (for `c`,
    repeatable)

#### `tess fmt`

```text
tess fmt [paths...] [options]
```

Formats Tess source files using the lossless CST formatter (see
[Formatter (`tess fmt`)](#formatter-tess-fmt)).

- **Additional options:**
  - `--check`: exit `0` if already formatted, `1` if any file would change
    (prints diffs/filenames)
  - `--stdout`: print formatted output to stdout instead of modifying files in
    place
  - `--stdin` (or `-`): read source from stdin and write formatted output to
    stdout

#### `tess lint`

```text
tess lint [paths...] [options]
```

Runs Tess's built-in syntactic and semantic linter across explicit `.tess` files,
directories, or the current `package.tess` project without compiling codegen
artifacts (`tess check` and `tess build` remain compiler-only).

- **Rule groups (`--list-rules` prints the full catalog):**
  - `style`: idiomatic Tess style (`redundant_parens`, `redundant_fun_unit`,
    `redundant_trailing_dot_fun`, `prefer_unless`, `prefer_guard_clause`,
    `negated_equality`, `bool_comparison`, `collapsible_when`,
    `prefer_str_shorthand`, `unused_import`, `unused_binding`, `unused_param`,
    `item_order`, `parenthesized_do`)
  - `correctness`: likely bugs and dead code (`self_comparison`,
    `self_assignment`, `duplicate_branch`, `constant_condition`,
    `unreachable_code`, `unnecessary_local`, `empty_catch` [default `warn`],
    `unknown_lint_directive`)
  - `hygiene`: effect and region hygiene (`redundant_read_write`,
    `redundant_unwind_error`, `broad_read_write`, `unused_effect`,
    `unused_region_label`, `redundant_unsafe_erase`)
  - `perf`: performance anti-patterns (`loop_local_alloc`,
    `redundant_slice_range`, `large_value_param`, `redundant_numeric_cast`)
- **Severity & configuration precedence (lowest to highest):**
  1. Built-in rule defaults (`allow`, `info`, `warn`, `deny`).
  2. `package.tess` `.lint = { .<rule_or_group> = "allow"|"info"|"warn"|"deny", ... }`.
  3. CLI flags (`-A`/`--allow`, `--info`, `-W`/`--warn`, `-D`/`--deny` applied
     left-to-right; `-Werror` promotes warnings to errors).
  4. In-file comment directives:
     - `;;! tess-lint: allow|info|warn|deny(rule_or_group, ...)`: file-level
       directive placed in the leading header block before the first
       non-comment token.
     - `;; tess-lint: allow|info|warn|deny(rule_or_group, ...)`: applies to the
       same line (trailing comment) or the immediately following top-level item,
       statement, or indented block.
- **Additional options:**
  - `-A`, `--allow <rule|group>`: silence a rule or group (`all`, `style`,
    `correctness`, `hygiene`, `perf`)
  - `--info <rule|group>`: set level to `info`
  - `-W`, `--warn <rule|group>`: set level to `warn`
  - `-D`, `--deny <rule|group>`: set level to `deny` (causes non-zero exit)
  - `-Werror`: promote all active warnings to errors
  - `--fix`: apply safe, non-overlapping auto-fixes in place (validates
    re-parse before writing)
  - `--fix-dry-run`: preview auto-fixes without modifying files on disk
  - `--list-rules`: print every rule's name, group, default level, fix
    availability, and summary, then exit `0`
  - `--error-format=human|short|json`: diagnostic output format (renders named
    rule codes such as `warning[unused_binding]`)
  - `-w`, `--watch`: re-run `tess lint` on file changes (equivalent to
    `tess watch lint`)
  - `--manifest <path>`, `--no-manifest`, `--stdlib-root <dir>`, `--base-root <dir>`,
    `--target <name>`

#### `tess pack`

```text
tess pack [options] -o <out.tesspack> <input | vpath=path>...
```

Compiles pure-Tess declarative data files (`*.data.tess` / `*.asset.tess`) and
raw binary asset files into a target-neutral, zero-copy `.tesspack` v1 bundle
loadable on `x86_64`, `aarch64`, and `wasm32` via `/asset/PackView.open`.

- **Inputs:** Each positional argument is either a file/directory `<path>`
  (mapped to a normalized virtual path relative to `--root`) or an explicit
  `<vpath>=<path>` mapping. Pure-Tess `*.data.tess` / `*.asset.tess` files are
  typechecked via `elaborateDataFile` and packed as `.typed_data` entries with
  `/refl/layoutHash` and alignment metadata; other files are stored as `.raw_bytes`
  entries.
- **Options:**
  - `-o`, `--output <file.tesspack>`: output bundle path (required)
  - `--root <dir>`: virtual path root for relative input paths
  - `--manifest <path>`: explicit `package.tess` for resolving `~/` and
    `/<dep>/` schema imports inside data files
  - `--base-root <dir>` / `--stdlib-root <dir>`: override base library root

#### `tess pkg`

```text
tess pkg <fetch|update|vendor|hash|tree|verify> [options]
```

Manages hash-pinned `.git` and `.url` package dependencies declared in
`package.tess`, canonical SHA-256 tree hashes in `package.lock.tess`, the local
cache (`~/.tess/pkg/`), and vendored source exports (`./vendor/`):

- `fetch`: download missing remote dependencies and verify lockfile hashes.
- `update [dep]`: refresh unlocked or floating remote dependencies and update
  `package.lock.tess`.
- `vendor [dir]`: copy resolved dependencies into `./vendor/` (or `dir`) for
  offline or air-gapped builds (`--offline`, `--vendor-dir <dir>`).
- `hash <url|path>`: compute the canonical SHA-256 tree hash of a directory,
  git ref (`--rev`, `--tag`, `--branch`, `--subdir`), or archive.
- `tree` (alias `list`): print the resolved dependency DAG.
- `verify`: verify every cached/vendored dependency matches `package.lock.tess`.

#### `tess debug`

```text
tess debug [bin|file.tess] [options] [-- args...]
```

Alias: `tess dbg`. Tess-aware native debugger consuming embedded `.tess_trace`
(`TTRC` v1) and `.tess_dbg` (`TDBG` v1) sections alongside DWARF v4 / CodeView
debug info:

- **Interactive CLI/REPL (Linux `ptrace`, `x86_64` & `aarch64`):** Source-level
  breakpoints, stepping (`step`/`next`/`finish`), backtraces across
  continuation boundaries, virtual threads for `/ctrl/Cont` continuations,
  `Effect Handlers` and `Capability Regions` inspection, and on-demand `/mica/*`
  disassembly.
- **`--inspect <bin>`:** Offline inspection of `.tess_trace`, `.tess_dbg`,
  function ranges, and machine-code disassembly without launching a target.
- **`--dap`:** Debug Adapter Protocol server over stdio for editor integration
  (used by `vscode-tess`).

#### `tess repl`

```text
tess repl [options]
```

Starts an interactive compile-and-run Tess REPL (full `tess`) backed by the
pure-Tess terminal line editor (see
[Interactive REPL (`tess repl`)](#interactive-repl-tess-repl)).

- **Additional options:**
  - `--load <file.tess>`: preload a file into the initial REPL session
    (repeatable)
  - `--no-history`: do not read or write the REPL history file
  - Shared compilation/package/capability flags

#### `tess watch`

```text
tess watch <check|build|run|test|lint> [command-options...]
```

Monitors the project/file dependency graph for filesystem changes and re-runs
the delegated subcommand (see
[Watch Mode (`tess watch` / `-w`)](#watch-mode-tess-watch---w)). Equivalent to
passing `-w` / `--watch` to `check`, `build`, `run`, `test`, or `lint`.

#### `tess doc`

```text
tess doc [paths...] [-o <dir|file>] [--base|--stdlib] [--include-protected] [--include-private] [--title <name>] [--no-index] [--index-base-url <url>]
```

Generates deterministic, GitHub-Flavored Markdown API reference pages and a
canonical `doc-index.json` (Schema v1) search index directly from Tess `;;;`
documentation comments and the compiler's elaborated `SemanticIndex` / Core IR
signatures (preserving readable type signatures, canonical type/region/effect
ASTs, struct/union fields, `newtype` methods, `interface` members, and `effect`
operations).

- **Input modes:**
  - `--base` (alias `--stdlib`): documents the Lexical Prelude, built-in compiler
    namespaces (`/instr`, `/refl`, `/attr`, `/comptime`, `/unsafe`), and every base
    library module under `--stdlib-root`, writing `index.md`, `prelude.md`,
    `<module>.md`, and `doc-index.json`.
  - Explicit `<file.tess>`: writes Markdown to stdout by default, or to `-o <file|dir>`.
  - Project / directory paths (or omitted path with `package.tess`): walks the
    package's `.tess` modules and writes `index.md`, per-module `.md` pages, and
    `doc-index.json` into `-o <dir>` (default: `docs/`).
- **Visibility, indexing & formatting options:**
  - By default documents `public` items only (`test` items are never documented).
  - `--include-protected`: also include `protected` items.
  - `--include-private`: also include `private` (and `protected`) items.
  - `--title <name>`: override the generated index title.
  - `--no-index`: suppress emitting `doc-index.json` in directory mode.
  - `--index-base-url <url>`: record a base URL prefix in `doc-index.json` for
    linking search results to hosted documentation pages.

#### `tess search`

```text
tess search [options] <query>
tess search --merge-index <out.json> <in1.json> [in2.json...]
```

Runs the `duckducktess` type-, capability-region-, effect-row-, and fuzzy-name
search engine over one or more `doc-index.json` databases (auto-discovering
`./doc-index.json` and `docs/**/doc-index.json` when `--index` is omitted).

- Supports fuzzy symbol/doc queries (`ArrayList.append`, `skyline glyph`),
  filter directives (`pkg:base`, `mod:/mem`, `kind:effect`), effect-row queries
  (`with [/mem/Alloc R]`, `with [/unsafe/Transmute]`), structural type + region
  + effect unification (`ptr $R slice U8 -> ... with [/mem/Read R]`,
  `ArrayList $R $T, $T -> ()`), and hybrid `name : sig` queries.
- `--index <path>` (repeatable), `--pkg <name>`, `--kind <fn|method|type|effect|iface|op|const>`,
  `--limit <n>`, `--json`, and `--merge-index <out.json>`.

#### `tess init`

```text
tess init [dir] [--name <pkg>] [--lib] [--force]
```

Scaffolds a new Tess project in `dir` (default: current directory `.`):
- Creates `package.tess` (using `--name` or the directory basename).
- Creates `src/main.tess` (or `src/lib.tess` with `--lib`) containing a minimal
  runnable starter and a sample `test` declaration.
- Creates or updates `.gitignore` with `tess-out/` and `.tess-cache/`.
- Refuses to overwrite existing files unless `--force` is passed.

#### `tess clean`

```text
tess clean [--all]
```

Removes `tess-out/` (or the configured `package.out_dir`) and `.tess-cache/` for
the current project. With `--all`, also clears any global driver cache
directory.

#### `tess bindgen`

```text
tess bindgen [--lang=zig|ts|c|rust|tess] [-o <path>] [options] <module.tess-abi.json | header.h>
```

Generates typed foreign bindings in either direction:
- **Host bindings from `.tess-abi.json` (`--lang=zig|ts|c|rust|tess`, default
  `zig`):** Generates typed host wrappers with compile-time layout assertions
  from a Tess ABI manifest (`tess build --emit-abi` or `tess dump abi`).
- **Tess C-FFI bindings from a C header (`--lang=tess` or `.h`/`.hpp` input):**
  Runs the built-in self-hosted pure-Tess C99/C11 preprocessor and declaration
  parser (zero external C/Zig toolchain dependency) to emit a typed Tess module
  containing constants, opaque handle `newtype`s, `struct`s/`union`s, function
  pointer typedefs, and `external "c"` function declarations with
  `with [/host/Interop]`.

- **Options:**
  - `--lang <lang>`: target language: `zig` (default), `ts`, `c`, `rust`, or
    `tess`
  - `-o`, `--output <path>`: write generated bindings to file (default: stdout)
  - `--target <name>`: target ABI/predefined macros (`x86_64-linux`,
    `x86_64-windows`, `aarch64`, `wasm32`, etc.) for C header bindgen
  - `-I`, `--include-dir <dir>`: C header include directory for `--lang=tess`
    (repeatable)
  - `-D<NAME>[=<VAL>]`: preprocessor macro definition for C header bindgen
    (repeatable)
  - `--prefix <pfx>`: keep only C symbols starting with `<pfx>` for
    `--lang=tess` (repeatable)
  - `--types-import <mod>`: shared Tess types module import for
    `bindgen --lang=tess`
  - `--c-ptr-mode <optional|nonnull>`: C pointer nullability for
    `bindgen --lang=tess` (default: `optional`)
  - `--c-string-mode <optional|nonnull>`: C string nullability for
    `bindgen --lang=tess` (default: `optional`)
  - `--config <file.tess|file.json>`: declarative Tess table (`.bindgen.tess`, evaluated via Tier-1 NbE) or JSON bind-and-patch overrides for C-header bindgen

#### `tess lsp`

```text
tess lsp [--stdio] [options]
```

Starts the Tess Language Server Protocol (LSP 3.17) server over stdio
(`tess lsp -h`/`--help` writes usage to `stderr` so stdout stays clean for
JSON-RPC). Automatically discovers `package.tess` in the client's workspace
root(s) (and probes `<exe_dir>/../base` and `<exe_dir>/../../base` when no local
`base/` exists) so module resolution (`~/`, `/<pkg>/...`), `protected`
visibility, and safety mode match the CLI driver exactly.

#### `tess version` & `tess help`

- `tess version` (`-V`, `--version`): prints `tess <version>` (full release
  build with Native SSA + Wasmtime, e.g. `tess 0.5.0`),
  `tess <version> (core)` (dev pure-Tess core build with Native SSA, no Wasmtime), or
  `tess <version> (stage0)` (cold C11 Stage 0 bootstrap binary).
- `tess help [command]` (`-h`, `--help`): prints general or per-command help
  text.

### Testing Model (`test` Visibility & `tess test`)

#### `test` Visibility Marker

Tess treats `test` as a **fourth visibility level** on top-level declarations
alongside `public`, `protected`, and `private`:

```tess
add = fun (a: I32, b: I32) -> I32. a + b

test add_basic = fun -> () with [/ctrl/Unwind /ctrl/Error].
    /testing/expectEqual (I32 5) (add 2 3)

test add_negative = fun -> () with [/ctrl/Unwind /ctrl/Error].
    /testing/expectEqual (I32 -1) (add 2 -3)
```

Semantics of `test` visibility:
1. **Access:** A `test` declaration is private to its defining module (cannot be
   imported by other modules) and has full access to `private` and `protected`
   items in the same module.
2. **Production builds (`build`, `run`):** `test`-visibility items are
   **excluded from MIR lowering and Wasm codegen** (zero binary size or runtime
   overhead). They are still typechecked during `tess check` and in `tess lsp`
   so tests never silently bit-rot.
3. **Test builds (`tess test`):** `test`-visibility functions in the discovered
   modules are selected as MIR lowering roots and exported under internal test
   entry names (`__tess_test_<module>_<name>`).
4. **Signature:** A runnable `test` declaration must be a zero-argument function
   returning `()` (or a zero-sized unit value) whose effect row is a subset of
   `/ctrl/BuiltinEffects` (including `/ctrl/Unwind /ctrl/Error` for `/testing/*`
   assertions and `/host/Interop`).

#### Test Discovery & Execution

- **Discovery:**
  - If explicit file/directory paths are passed to `tess test <paths...>`,
    discovers all `.tess` files under those paths.
  - Otherwise, in a `package.tess` project, walks `src/` and `test/` (if
    present) for all `.tess` files containing `test`-visibility declarations.
- **Isolation:** Each test executes in a **fresh Wasmtime instance** (on
  `wasm32`) or an **isolated child process** spawned from a compiled native test
  runner binary (on `--target=native|x86_64|aarch64`, via Native SSA by default
  or C11 via `--backend=c`), so `shared` globals and memory state never leak
  between tests.
- **Pass / Fail Determination:**
  - **Pass:** Test function returns normally.
  - **Fail:** Test fails a `/testing/expect*` assertion, unwinds an uncaught
    effect (e.g. `/ctrl/Error`), or hits a Wasm/native trap (e.g. integer
    overflow, out-of-bounds slice, `unreachable`).
- **Reporting:**
  - Captures stdout/stderr per test by default and prints it only for failing
    tests (unless `--no-capture` is set).
  - Prints a concise per-test status line (`PASS` / `FAIL` with duration) and a
    final summary (`N passed, M failed in X.XXs`), supporting
    `--error-format=json` for CI test reporters.

### Diagnostics, Multi-Error Recovery & Output Formats

#### Driver Multi-Error Recovery

The CLI driver shares the exact same multi-diagnostic collection pipeline as
the LSP server:
- Lexing, parsing, elaboration, and MIR lowering collect **all** recoverable
  diagnostics into a diagnostic list rather than aborting on the first error.
- Diagnostics are deduplicated and sorted by `(file, line, column)`.
- A configurable cap (default: `50` errors, overridable via `--max-errors <n>`)
  prevents runaway cascading output.

#### Human Diagnostic Format (`--error-format=human`)

Human-readable output renders:
- Severity badge (`error`, `warning`, `note`) with optional error code (e.g.
  `error[E0204]: ...`),
- File path and 1-based `line:col`,
- Source excerpt with line numbers, primary caret (`^~~~`) and secondary/related
  label spans,
- Multi-line span indicators when a span crosses lines,
- ANSI styling when enabled (`--color=auto` enables color iff stderr is a TTY
  and `NO_COLOR` is unset).

#### Short Format (`--error-format=short`)

One line per diagnostic for editor quickfix lists and grep-style tools:

```text
src/main.tess:14:9: error: type mismatch: expected `I32`, got `String`
```

#### JSON Format (`--error-format=json`)

Newline-delimited JSON (NDJSON) emitted to stderr (one object per diagnostic,
followed by a summary record) for CI pipelines, IDE integrations, and automated
tooling:

```json
{"kind":"diagnostic","level":"error","stage":"elaboration","file":"src/main.tess","line":14,"column":9,"end_line":14,"end_column":16,"message":"type mismatch: expected `I32`, got `String`","notes":[]}
{"kind":"summary","ok":false,"errors":1,"warnings":0}
```

### Embedded Host Runtime (`tess_rt`) & Capability Model

#### Built-in `tess_rt` Host Imports

The embedded runtime provides the canonical host implementation for
`tess run`, `tess test`, and `tess repl` (full `tess`):

| Module / Symbol | Signature (Wasm32) | Status | Behavior |
|---|---|---|---|
| `tess_rt/stdout_write` | `(ptr: i32, len: i32) -> ()` | Implemented | Write UTF-8/bytes from caller memory to host stdout |
| `tess_rt/stderr_write` | `(ptr: i32, len: i32) -> ()` | Implemented | Write UTF-8/bytes from caller memory to host stderr |
| `env/console_log` | `(ptr: i32, len: i32) -> ()` | Implemented | Write line to stdout (Playground/JS compatibility) |
| `tess_rt/vmem_map` | `(size: i32) -> (i32)` | Implemented | Page-aligned grow & allocate in target Wasm memory (returns `0` on failure) |
| `tess_rt/vmem_unmap` | `(ptr, size: i32) -> ()` | Implemented | Release virtual memory mapping (no-op in Wasm linear mem) |
| `tess_rt/vmem_protect` | `(ptr, size, flags: i32) -> (i32)` | Implemented | Page protection hint (returns `0` in Wasm linear mem) |
| `tess_rt/stdin_read` | `(dst_ptr, dst_len: i32) -> (i32)` | Implemented | Read host stdin into caller buffer; returns bytes read |
| `tess_rt/args_count` | `() -> (i32)` | Implemented | Number of CLI arguments passed after `--` |
| `tess_rt/args_get` | `(idx, out_len_ptr: i32) -> (i32)` | Implemented | Copy argument `idx` into Memory 0; writes length to `out_len_ptr`, returns pointer (`0` if OOB) |
| `tess_rt/argv0` | `(out_len_ptr: i32) -> (i32)` | Implemented | Writes `argv[0]` length to `out_len_ptr`, returns pointer (`0` if unavailable) |
| `tess_rt/host_os` | `() -> (i32)` | Implemented | Host OS code (`1`=Linux, `2`=macOS, `3`=Windows, `0`=unknown) |
| `tess_rt/host_arch` | `() -> (i32)` | Implemented | Host CPU arch code (`1`=x86_64, `2`=aarch64, `3`=riscv64, `0`=unknown) |
| `tess_rt/exit` | `(code: i32) -> ()` | Implemented | Terminate execution with host exit code `code & 0xFF` |
| `tess_rt/clock_now` | `() -> (i64)` | Implemented | Monotonic clock timestamp in nanoseconds |
| `tess_rt/clock_wall_ns` | `() -> (i64)` | Implemented | Wall-clock Unix timestamp in nanoseconds |
| `tess_rt/sleep_ms` | `(ms: i64) -> ()` | Implemented | Sleep current thread for `ms` milliseconds |
| `tess_rt/isatty` | `(fd: i32) -> (i32)` | Implemented | Returns `1` if fd (`0`=stdin, `1`=stdout, `2`=stderr) is a terminal, `0` otherwise |
| `tess_rt/cpu_count` | `() -> (i32)` | Implemented | Returns host logical CPU count (`>= 1`) |
| `tess_rt/term_raw_enter` | `() -> (i32)` | Implemented | Enter raw terminal input mode for interactive line editing (returns `0` on success) |
| `tess_rt/term_raw_exit` | `() -> ()` | Implemented | Restore saved terminal mode after `term_raw_enter` |
| `tess_rt/env_get` | `(kptr, klen, out_ptr, out_len: i32) -> (i32)` | Implemented | Read env var (capability-gated); writes `(ptr, len)` to out-pointers, returns status (`0`/`1`/`2`) |
| `tess_rt/fs_read_file` | `(pptr, plen, out_ptr, out_len: i32) -> (i32)` | Implemented | Read file bytes (capability-gated); writes `(ptr, len)` to out-pointers, returns status |
| `tess_rt/fs_write_file` | `(pptr, plen, dptr, dlen: i32) -> (i32)` | Implemented | Write file bytes (capability-gated); returns status code |
| `tess_rt/fs_stat` | `(pptr, plen, out_ptr: i32) -> (i32)` | Implemented | Stat file metadata (`size`, `mtime_ns`, `kind`, following symlinks) into 24-byte `out_ptr` (`--allow-read`) |
| `tess_rt/fs_lstat` | `(pptr, plen, out_ptr: i32) -> (i32)` | Implemented | Stat file/symlink metadata without following the final symlink into 24-byte `out_ptr` (`--allow-read`) |
| `tess_rt/fs_chmod` | `(pptr, plen, mode: i32) -> (i32)` | Implemented | Set POSIX file permission bits (`--allow-write`; no-op returning `0` on Windows) |
| `tess_rt/fs_symlink` | `(tptr, tlen, lptr, llen: i32) -> (i32)` | Implemented | Create symbolic link at `lptr` pointing to `tptr` (`--allow-write`) |
| `tess_rt/fs_open_read` | `(pptr, plen, out_handle: i32) -> (i32)` | Implemented | Open read-only file handle (`--allow-read`); writes handle to `out_handle`, returns status |
| `tess_rt/fs_open_write` | `(pptr, plen, out_handle: i32) -> (i32)` | Implemented | Open/create write-only file handle (`--allow-write`); writes handle to `out_handle`, returns status |
| `tess_rt/fs_read` | `(handle, dptr, dlen, out_count: i32) -> (i32)` | Implemented | Streaming read from open read handle into buffer; writes count to `out_count`, returns status |
| `tess_rt/fs_write` | `(handle, dptr, dlen, out_count: i32) -> (i32)` | Implemented | Streaming write from buffer to open write handle; writes count to `out_count`, returns status |
| `tess_rt/fs_close` | `(handle: i32) -> ()` | Implemented | Close an open file handle (automatically cleaned up on module exit) |
| `tess_rt/fs_rename` | `(p1, l1, p2, l2: i32) -> (i32)` | Implemented | Rename file/directory (`--allow-write`); returns status code |
| `tess_rt/fs_remove` | `(pptr, plen: i32) -> (i32)` | Implemented | Remove file (`--allow-write`); returns status code |
| `tess_rt/fs_mkdir` | `(pptr, plen: i32) -> (i32)` | Implemented | Create directory and missing parent directories (`--allow-write`); returns status code |
| `tess_rt/fs_cwd` | `(dptr, dlen, out_len: i32) -> (i32)` | Implemented | Write current working directory into buffer (`--allow-read`); writes length to `out_len`, returns status (`3` if buffer too small) |
| `tess_rt/fs_realpath` | `(pptr, plen, dptr, dlen, out_len: i32) -> (i32)` | Implemented | Resolve canonical absolute path into buffer (`--allow-read`); writes length to `out_len`, returns status (`3` if buffer too small) |
| `tess_rt/fs_list_dir` | `(pptr, plen, dptr, dlen, out_len: i32) -> (i32)` | Implemented | Pack NUL-delimited directory entry names into buffer (`--allow-read`); writes length to `out_len`, returns status (`3` if buffer too small) |
| `tess_rt/proc_run` | `(pptr, plen, out_exit: i32) -> (i32)` | Implemented | Execute NUL-delimited argv subprocess (`--allow-run`/`--allow-all`); writes exit code to `out_exit`, returns status |
| `tess_rt/proc_run_ext` | `(pptr, plen, cptr, clen, eptr, elen, iptr, ilen, optr, olen, epptr, eplen, mode, out_exit: i32) -> (i32)` | Implemented | Execute NUL-delimited argv subprocess with optional cwd, env overrides, and stdio redirection (`--allow-run`/`--allow-all`) |
| `tess_rt/proc_run_capture` | `(pptr, plen, optr, olen, eptr, elen, mptr: i32) -> (i32)` | Implemented | Execute NUL-delimited argv subprocess capturing stdout/stderr into caller buffers and 24-byte `RawCaptureMeta` (`--allow-run`/`--allow-all`) |
| `tess_rt/proc_spawn` | `(pptr, plen, cptr, clen, eptr, elen, out_handle: i32) -> (i32)` | Implemented | Spawn async subprocess (`--allow-run`/`--allow-all`); writes handle to `out_handle` |
| `tess_rt/proc_spawn_files` | `(pptr, plen, cptr, clen, eptr, elen, optr, olen, epptr, eplen, out_handle: i32) -> (i32)` | Implemented | Spawn async subprocess redirecting stdout/stderr to files; writes handle to `out_handle` (`--allow-run`/`--allow-all`) |
| `tess_rt/proc_kill` | `(handle: i32) -> (i32)` | Implemented | Terminate an async subprocess handle (`--allow-run`/`--allow-all`) |
| `tess_rt/proc_wait` | `(handle, out_exit: i32) -> (i32)` | Implemented | Wait for an async subprocess handle and write exit code to `out_exit` (`--allow-run`/`--allow-all`) |
| `tess_rt/proc_wait_any` | `(out_handle, out_exit: i32) -> (i32)` | Implemented | Wait for any active child subprocess; writes completed handle and exit code (`--allow-run`/`--allow-all`) |

#### Direct `.wasm` Execution

When `tess run <file.wasm>` is given a precompiled WebAssembly binary:
- The driver skips the Tess compiler pipeline and loads `<file.wasm>` directly
  into Wasmtime.
- Imports in `"tess_rt"` and `"env"` are bound automatically by inspecting the
  Wasm module's import section.
- `--entry <name>` (default `main`) is invoked with scalar CLI arguments parsed
  against the Wasm export's signature, and scalar results are printed unless
  `-q`.

#### Capability Gating

By default, programs executed via `tess run` or `tess test` on `wasm32` (and
native executions when `--allow-*` sandbox flags are passed) have access to
stdout, stderr, stdin, CLI args, monotonic clock, and linear memory, and are
**denied** filesystem, environment variable, and subprocess access. Interior
NUL (`\0`) bytes and dangling symlink escapes outside allowed prefixes are
unconditionally rejected.

| Flag | Grants |
|---|---|
| `--allow-read` / `--allow-read=<p1,p2>` | Read access to all paths or specified directory/file prefixes |
| `--allow-write` / `--allow-write=<p1,p2>` | Write access to all paths or specified directory/file prefixes |
| `--allow-env` / `--allow-env=<K1,K2>` | Read access to all or specified environment variables |
| `--allow-run` | Subprocess execution (`/process/*`) |
| `--allow-all` | Grants all host capabilities |

Attempting a denied operation returns a permission-denied error code to the Tess
stdlib wrapper (which unwinds `/ctrl/Error`) rather than silently succeeding or
crashing the host.

### Interactive REPL (`tess repl`)

`tess repl` provides an interactive session for exploring Tess expressions,
types, and stdlib APIs.

#### Line Editing & Terminal UI

Line editing, ANSI/CSI cursor navigation, 500-entry command history persistence,
and tab completion are powered by a **pure-Tess POSIX raw-mode terminal line
editor** (with automatic clean fallback when stdin is not a TTY).

- Primary prompt: `tess> `
- Continuation prompt (multiline): `  ..> `
- **Auto-multiline detection:** Because Tess is layout-sensitive, the REPL
  automatically continues reading lines when the input ends with a block opener
  (`.`), has unclosed delimiters (`(`, `[`, `{`), or has an indented block in
  progress; an empty line submits the accumulated block.

#### Session-Accumulation Execution Model

The REPL maintains an in-memory session document of accepted top-level
definitions (`x = ...`, `newtype`, `interface`, `instance`, `use`, etc.):
1. **Definition input:** Parsed and elaborated on top of the session. If valid,
   appended to the session; prints the bound name and inferred type.
2. **Expression input:** Wrapped as a synthetic entry function on top of the
   current session, compiled to Wasm, and executed in Wasmtime. Prints the
   formatted value and its inferred type (e.g., `42 : I32`). If compilation or
   execution fails, the error is displayed and the session remains unchanged.
3. **`shared` state note:** Each evaluation runs in a fresh Wasmtime instance
   over the accumulated pure/comptime definitions; mutable state is scoped to
   the current evaluation unless persisted via explicit `:load` files.

#### Meta-Commands

| Command | Action |
|---|---|
| `:type <expr>` / `:t <expr>` | Elaborate `<expr>` and print its inferred type and effect row without executing |
| `:ir <stage> <expr>` | Dump `tokens`, `cst`, `ast`, `core`, `mir`, or `wat` for `<expr>` |
| `:load <file.tess>` / `:l` | Load definitions from a `.tess` file into the current session |
| `:env` | List all bindings active in the REPL session with their types |
| `:reset` | Clear all session definitions |
| `:help` / `:h` | Show REPL help |
| `:quit` / `:q` | Exit the REPL (also Ctrl-D) |

### Formatter (`tess fmt`) & Watch Mode (`tess watch`)

#### Formatter (`tess fmt`)

`tess fmt` formats `.tess` files into canonical Tess style:
- Built directly on the lossless CST formatter (preserving comments and trivia).
- **Canonical rules:** 4-space indentation (tabs and CRLF normalized before
  formatting), normalized spacing around operators and delimiters (single
  interior spaces inside non-empty `{ ... }`, tight empty `{}`), canonical
  tight type-table construction (`Type { ... }` → `Type{ ... }` and
  `(TypeArgs) { ... }` → `(TypeArgs){ ... }`) with automatic stripping of
  redundant grouping parentheses (including single-line and aligned multiline
  `Type{ ... }` arguments and tight `f()`/`f(x)` arguments), blank lines
  separating multi-line indented blocks and control-flow statements/groups from
  surrounding siblings at the same indentation level (keeping single-line
  `defer` tight to preceding setup lines and grouping consecutive single-line
  `using`/`when`/`defer`), consistent layout-block alignment, trailing newline,
  and preservation of `;;` / `;;;` doc comments.
- **Modes:**
  - `tess fmt` (in a project): formats all `.tess` files in `package.tess`,
    `src/`, and `test/` in place.
  - `tess fmt <files/dirs...>`: formats specified files/directories in place.
  - `--check`: verifies formatting without writing; exits `1` if any file
    differs (ideal for CI).
  - `--stdout` / `--stdin`: stream-friendly modes for editor format-on-save
    integration.

#### Watch Mode (`tess watch` / `-w`)

`tess watch <check|build|run|test> [args...]` (or passing `-w` / `--watch`
directly to `check`, `build`, `run`, or `test`):
- Collects the exact set of source files (entry file, all imported `~/` and
  local `/<pkg>/...` modules, and `package.tess`).
- Watches those files/directories for modifications (using OS file notifications
  where available, with a lightweight polling fallback) with a short debounce
  window (~50ms).
- Clears the terminal (unless `--no-clear`), prints a timestamped header, and
  re-runs the command on each save.
- Automatically refreshes the watched file set when imports change.

### Caching, Artifacts & Cleanliness

#### `.tess-cache/`

To keep repeated `tess run`, `tess test`, and `tess watch` invocations fast:
- The driver maintains a content-addressed cache in `.tess-cache/` (within the
  project root, or `TESS_CACHE_DIR`).
- **Cache key:** SHA-256 hash of:
  - Compiler version & build configuration,
  - Target, native backend (`native`/`c`), build mode, safety mode, MIR opt level,
    `wasm-opt` level, stack size, extra heap pages, export-tags flag,
  - Canonical contents of `package.tess`, the root module, and all transitively
    imported `.tess` files (including stdlib overrides).
- **Cached artifacts:** Compiled `.wasm` binary and serialized MIR entry/export
  metadata needed by the host runtime.
- Passing `--no-cache` bypasses cache reads/writes; `tess clean` removes
  `.tess-cache/` and `tess-out/`.

### Binary Packaging, Portability, Self-Hosting & LSP Integration

#### Single-Binary Release & `tessup` Toolchain Manager

- **Release `tess` (`tess build dist` / `tess build release`):**
  Embeds the pure-Tess Native SSA backend (`granite/` + `mica/`) and links
  `deps/wasmtime/` (Rust staticlib shim backed by **`wasmtime` v51**,
  **`wasmparser`**, and **`wasmprinter`**) into a single relocatable executable
  `bin/tess` shipped alongside `base/`, `LICENSE`, and `THIRD_PARTY_NOTICES.txt`.
  No companion assembler, C codegen library, or `tess-lsp` symlink is needed.
- **`tessup` (`https://github.com/tess-lang/tessup`):** Self-hosted Rustup-style
  toolchain manager written in Tess. Installs and manages versioned `bin/tess` +
  `base/` toolchains under `$TESSUP_HOME` (default `~/.tess`), exposes a
  multi-call `tess` proxy on `PATH` supporting `+<toolchain>` overrides,
  `$TESSUP_TOOLCHAIN`, per-directory `.tess-version` files, local dev
  `tessup link`, SHA-256 verification, and `tessup self-update`. Prebuilt
  release targets: `linux-x86_64`, `linux-aarch64`, `macos-aarch64`, and
  `windows-x86_64`.

#### Dev Builds (`min` vs `tess`) & `tess lsp`

- **Fast minimal compiler (`tess build min`, `.targets.min`):** Produces
  `tess-out/bin/tess-min` with the pure-Tess Native SSA backend and `tess lsp`
  with zero Rust/Cargo, zero C++ requirement, and zero external C codegen libraries.
  Commands requiring Wasmtime (`run`/`test` on `wasm32`, `repl`, `dump wat`,
  `--sandbox` build scripts) exit with status `2` and point to
  `./tess-out/bin/tess build`.
- **Production compiler (`tess build`, `.targets.tess`):** Produces
  `tess-out/bin/tess` with Native SSA + Wasmtime v51 + `tess lsp`;
  `tess build dist` packages this binary as `bin/tess` alongside `base/` and
  verifies native SSA, native C11, Wasm32 execution, SPIR-V, and `tess lsp` in
  isolation from `/tmp`.
- **LSP (`tess lsp`):** Invoked directly as a subcommand of `tess`, sharing the
  exact same `package.tess` discovery and Tier 1 NbE metadata loader as the CLI.

#### Self-Hosting & Portable C11 Stage 0 Bootstrap

Tess is **100% self-hosted**, including its entire build system (zero `Makefile`
and zero shell scripts):

- **Portable C11 Stage 0 seed (`tess build publish-stage0` / `stage0`):**
  The self-hosted compiler emits a portable single-file C11 snapshot of itself
  (`tess --target=native --backend=c --emit-c`) compressed as `tess0.c.xz`.
  Bootstrapping from scratch on any POSIX host requires only a C11 compiler
  (`${CC:-cc}`) and `xz`: compile `tess0.c.xz` to
  `tess-out/bin/tess-stage0`, then run `./tess-out/bin/tess-stage0 build min`
  (which compiles `tess-out/bin/tess-min` directly via the self-hosted Native
  SSA backend with `tess lsp` and zero external codegen dependencies).
- **3-stage fixed-point verification (`tess build bootstrap -Dfixed-point-only=true` / `tess build bootstrap-all`):**
  Compiles `Stage 0 -> Stage 1 -> Stage 2 -> Stage 3` and proves byte-for-byte
  identity between Stage 2 and Stage 3 emitted Native SSA IR (`.ssa`), runtime
  companion (`_rt.c`), and compiled `.text` machine code.

#### ABI & Artifact Versioning Matrix

Every machine-readable manifest, binary container, and C embedding ABI emitted
by `tess` carries an explicit schema version or magic header validated on load:

| Artifact / ABI | Magic / Version Field | Current Version | Source of Truth | Compatibility Contract |
|---|---|---|---|---|
| `.tess-abi.json` / `tess.abi` | `"schema_version"` | `2` (readers accept `1` and `2`) | `tess/src/wasm/abi_manifest.tess` | Additive fields within v2; unknown major versions unwind `'UnsupportedAbiSchemaVersion`. |
| `.tess-spv.json` | `"schema_version"` | `1` | `tess/src/spv/manifest.tess` | Additive fields within v1; records stage/binding/push-constant layouts and SPIR-V hash. |
| `tess.shaders` Wasm section | `"TSSH"` magic + `u32` version | `1` | `base/ext.tess` | Binary container for embedded inline SPIR-V blobs and reflection metadata. |
| `.tesspack` asset bundle | `"TESSPACK"` magic + `u32` version | `1` | `tess/src/asset/packer.tess`, `base/asset.tess` | Target-neutral little-endian zero-copy container verified by `/refl/layoutHash` per entry. |
| `doc-index.json` | `"schema_version"` | `1` | `tess/src/driver/doc_index.tess` | Canonical Core IR signature index consumed by `tess search` and `duckducktess.wasm`. |
| `.tess_trace` backtrace table | `"TTRC"` magic + version | `1` | `granite/src/obj/tess_trace.tess` | Compact OS-independent PC-to-source and frame-name table for native traps/unwinds. |
| `.tess_dbg` metadata table | `"TDBG"` magic + version | `1` | `granite/src/obj/tess_dbg.tess` | Continuation, effect-handler, and capability-region metadata consumed by `tess debug`. |
| `package.lock.tess` | `.lock_version` | `1` | `tess/src/driver/pkg.tess` | Pure-Tess lockfile pinning canonical SHA-256 tree hashes of remote dependencies. |
| `libtess` C ABI (`tess.h`) | `tess_abi_version()` / `tess_lib_version()` | `1` | `tess/src/lib_c.tess` | Non-unwinding C11/C++17 embedding facade; numeric ABI version increments on breaking signature changes. |

### Exit Codes

| Code | Meaning |
|---|---|
| `0` | Success (compilation succeeded, checks passed, all tests passed, or `tess run` returned normally). |
| `1` | Compilation error, MIR verification failure, Wasm validation failure, test failure, `--check` formatting mismatch, or runtime trap / uncaught effect. |
| `2` | CLI usage error (unknown command, invalid/inapplicable flag, missing file), manifest error, I/O error, or Wasmtime-only feature invoked on core `tess` (`StubRuntime`). |
| `0..255` | Explicit exit code passed to `/host/exit` (`tess_rt/exit`) during `tess run`. |

## Language Server Protocol (LSP)

> **Scope:** Self-hosted Tess Language Server (`tess lsp`):
> transport and lifecycle, document synchronization and virtual module overlays,
> `package.tess` project discovery, diagnostic pipeline and snapshot caching,
> supported LSP 3.17 capabilities, and editor integration.

### LSP Overview & Packaging

The Tess Language Server is a **self-hosted (pure-Tess) LSP 3.17
implementation** built directly into `tess` as the `tess lsp` subcommand.
It shares the exact same Tier 1 NbE `package.tess` loader, elaborator,
`SemanticIndex`, and optional MIR lowering pass as the CLI compiler.

### LSP CLI Flags & Environment

```text
tess lsp [options]
```

| Flag | Description |
|---|---|
| `--stdio` | Communicate over stdio (default; accepted for editor client compatibility). |
| `--package-root <dir>` | Override `~/` package root directory. |
| `--stdlib-root <dir>` | Override `/` standard library fallback directory (defaults to `TESS_STDLIB_ROOT` if set). |
| `--package-name <name>` | Override package name for `protected` visibility checks. |
| `--frontend-only` | Stop after elaboration/typechecking (skip MIR lowering warnings). |
| `--no-lint` | Disable live `tess-lint` diagnostics and quick-fixes. |
| `--target <name>` | Target architecture (default: `wasm32`). |
| `--mode <mode>` | Build mode: `release-safe` (default), `debug`, `release-fast` (plus `--debug`, `--release`, `--release-fast`). |
| `--safety <mode>` | Explicit `SafetyMode` override: `safe` (default) or `unchecked`. |
| `-V`, `--version` | Print `tess <version>` and exit `0`. |
| `-h`, `--help` | Print usage to stderr and exit `0`. |

Invalid or incomplete CLI flags print an error to stderr and exit with status
`2`.

### Transport, Framing & Lifecycle

JSON-RPC framing and lifecycle rules:

#### JSON-RPC 2.0 Framing

- Standard LSP `Content-Length: N\r\n\r\n<UTF-8 JSON payload>` framing over
  stdin/stdout (buffered reader/writer).
- Header names are matched case-insensitively; additional headers such as
  `Content-Type` are accepted and ignored.
- Maximum single message size: `64 MiB` (`max_message_bytes`).
- Standard JSON-RPC / LSP error codes returned on protocol errors:
  - `-32700` (`parse_error`), `-32600` (`invalid_request`), `-32601`
    (`method_not_found`), `-32602` (`invalid_params`), `-32603`
    (`internal_error`), `-32002` (`server_not_initialized`), `-32800`
    (`request_cancelled`), `-32801` (`content_modified`).

#### Initialization & Position Encoding

On `initialize`:
1. **Position encoding negotiation:** Defaults to `"utf-16"`. If the
   client advertises `"utf-8"` in `capabilities.general.positionEncodings`, the
   server selects `"utf-8"` and echoes it in
   `InitializeResult.capabilities.positionEncoding`. UTF-16 conversions
   accurately count surrogate pairs (`cp > 0xFFFF` → 2 code units) and clamp
   out-of-bounds positions safely.
2. **Workspace root resolution:** Taken in order from `workspaceFolders[0].uri`
   → `rootUri` → `rootPath`.
3. **Initialization options:** Extracts optional `stdlibRoot` from
   `initializationOptions` (also updatable at runtime via
   `workspace/didChangeConfiguration`).
4. **Pre-initialization guard:** Requests received before `initialized` (other
   than `initialize`, `shutdown`, `exit`, `$/cancelRequest`, `$/setTrace`)
   return `-32002` (`server_not_initialized`).

#### Shutdown & Exit Codes

- `shutdown` marks `shutdown_requested = true` and replies with `null`;
  subsequent requests (except `exit`) return `-32600` (`invalid_request`).
- `exit` terminates the message loop and returns process exit code **`0`** if
  `shutdown` was received, or **`1`** otherwise (matching LSP 3.17).

### Document Sync, Virtual Overlays & Project Discovery

#### Incremental Document Store & URIs

Document synchronization rules:

- Advertises `TextDocumentSyncKind.incremental` (`2`) with `openClose: true` and
  `save: { includeText: false }`.
- `textDocument/didChange` applies ranged incremental edits (using the
  negotiated UTF-8/UTF-16 encoding) or full-document replacements when
  `range == null`.
- `file://` URIs decode percent-encoded sequences (`%XX`), strip optional
  `localhost` authority, and normalize Windows drive paths (`file:///C:/...` ↔
  `C:/...`).

#### Project & Stdlib Resolution

For each analyzed document:
1. **Manifest discovery:** Walks upward from the document's directory (or
   `workspace_root`) via `project/discover` and evaluates `package.tess` using
   Tier 1 NbE (`project/load`), sharing `src/`, `package_name`, `mode`
   (`SafetyMode`), and `/<pkg>/...` local dependencies with the CLI.
2. **Package root precedence:** `--package-root` CLI flag → `package.tess`
   `.src` → LSP `workspace_root` → document parent directory → `"."`.
3. **Stdlib root precedence:** Runtime configuration
   (`workspace/didChangeConfiguration` / `initializationOptions.stdlibRoot`) →
   `--stdlib-root` / `TESS_STDLIB_ROOT` → auto-detection of
   `<workspace_root>/base` (probing `base/ctrl.tess`) → auto-discovered `base/`
   relative to the `tess` binary.

#### Cross-File Virtual Overlays

- Every open buffer in the document store is mapped to its canonical module path
  (`~/...` relative to `pkg_root`, and `/...` relative to `stdlib_root` when
  applicable) and registered into `CompilerDb` virtual overlays before
  elaboration.
- Unsaved edits in one open `.tess` buffer are immediately visible to imports in
  other open buffers.
- On `didChange`, `didSave`, `didClose`, and `workspace/didChangeWatchedFiles`,
  the server uses the session's transitive import dependency graph to invalidate
  only affected modules and re-publish diagnostics for affected open dependents.
- Keystroke edits (`didChange`) on `package.tess` validate the manifest live as
  a compile-time expression without resetting the workspace; full workspace
  reloads happen on `didSave` or watched-file changes.

### Analysis Pipeline, Diagnostics & Snapshot Caching

On `didOpen`, `didChange`, `didSave`, `workspace/didChangeWatchedFiles`,
`workspace/didChangeWorkspaceFolders`, or an actual settings change in
`workspace/didChangeConfiguration`, the server runs:

1. **Source validation (`SourceFile.init`):**
   Validates UTF-8 and rejects hard tabs (`\t`), emitting an immediate encoding
   diagnostic at the exact offending position if validation fails.
2. **Lex + Parse + Reduce:** On syntax error, publishes the diagnostic, records
   the failing document version, and preserves the last healthy snapshot for
   read-only queries.
3. **Elaboration + Typechecking:**
   - Standard `.tess` modules run `elaborateSourceIndexed` with `SemanticIndex`
     and `DiagList` for multi-error recovery, then finalize the semantic index
     (zonking metavariables) and cache the resulting `IrModule` back into
     `CompilerDb`.
   - Manifest, bindgen, and declarative data files (`package.tess`,
     `*.bindgen.tess`, `*.data.tess`, `*.asset.tess`, and single-root table
     files) run `elaborateDataFile` / `evaluateComptimeExprIndexed` (enforcing
     strict data purity on typed data files and checking `"..."` / `[...]` /
     `"res://..."` against `/asset/RelStr` / `/asset/RelSlice T` /
     `/asset/Handle T`) and skip MIR lowering.
   - Inline `shader [attrs].` blocks inside standard `.tess` modules run the
     inline GPU elaboration and legality diagnostics during frontend analysis,
     providing semantic highlighting, hover, go-to-definition, and completion
     across both enclosing CPU/Wasm definitions and GPU storage globals.
4. **MIR Lowering on Save:** When elaboration succeeds with zero errors,
   `--frontend-only` / `tess.lsp.frontendOnly` is false, and the trigger is
   `didSave` (when `snap.mir_checked_version != doc.version`), the server runs
   MIR lowering to surface lowering errors and warnings, attributed to each
   function's owning source file and deduplicated across monomorphizations.
5. **Snapshot Caching:** Stores analyzed snapshots per URI keyed by document
   version and session `generation`. Subsequent read-only queries (`hover`,
   `definition`, `references`, `documentHighlight`, `prepareRename`, `rename`,
   `signatureHelp`, `inlayHint`, `semanticTokens/full`) hit the cache in O(1) as
   long as the snapshot matches. Closing a document (`didClose`) evicts its
   snapshot, publishes an empty diagnostic list, and refreshes any open
   dependents if the closed buffer differed from disk.

#### Diagnostic Cadence: Frontend-Only vs MIR Lowering

To keep typing latency low on large projects while still catching runtime
lowering invariants before compilation, the server splits analysis into two
phases:

1. **Frontend-only (`didOpen` / `didChange`, or `--frontend-only` /
   `tess.lsp.frontendOnly`):** runs immediately on every open and keystroke,
   covering all frontend checks and editor intelligence:
   - Lexing, parsing, UTF-8 encoding, and hard-tab errors.
   - Name resolution, imports, visibility, and module cycles.
   - Full dependent typechecking, generics, range narrowing, and conversions.
   - Effect checking, region/lifetime escape, mutability, and affine resume
     rules.
   - Pattern exhaustiveness and interface/instance resolution.
   - Compile-time evaluation errors (including `package.tess`,
     `*.bindgen.tess`, `*.data.tess`, `*.asset.tess`, and inline `shader` GPU
     legality diagnostics).
   - Full-fidelity hover, go-to-definition, references, rename, completion,
     signature help, inlay hints, and semantic tokens (none of these depend on
     MIR).
2. **MIR lowering (`didSave`, unless `--frontend-only` / `tess.lsp.frontendOnly`
   is set):** runs after error-free elaboration to surface runtime lowering
   diagnostics:
   - Runtime `range_int` width warnings and errors (e.g.,
     `runtime range_int shrinks to > 64 bits`, empty or over-256-bit runtime
     ranges), attributed to the callee's owning file/span and deduplicated
     across monomorphizations.
   - Monomorphization-only and MIR-lowering invariants (bitpacked field
     projection, pack/resume materialization, runtime `/instr/*` cast type
     constraints, non-representable runtime types, and closure/handler coercion
     errors).

Saving an unchanged file that was opened without MIR still runs MIR lowering
once (`snap.mir_checked_version != doc.version`); subsequent saves without edits
are no-ops. Backend, codegen, and linker diagnostics (Native SSA/Wasm/SPIR-V lowering,
GPU SPIR-V verifier, C linker symbols) are not run by the LSP; use `tess check`
or `tess build` for those.

### Supported LSP 3.17 Capabilities

| Capability | Method |
|---|---|
| Diagnostics | `textDocument/publishDiagnostics` |
| Code Actions (Quick Fixes) | `textDocument/codeAction` (`quickfix`) |
| Hover | `textDocument/hover` |
| Go to Definition | `textDocument/definition` |
| Find References | `textDocument/references` |
| Document Highlight | `textDocument/documentHighlight` |
| Prepare Rename & Rename | `textDocument/prepareRename`, `textDocument/rename` |
| Completion | `textDocument/completion` (triggers: `.`, `/`) |
| Signature Help | `textDocument/signatureHelp` (triggers: `" "`, `"("`, `","`) |
| Inlay Hints | `textDocument/inlayHint` |
| Document Symbols | `textDocument/documentSymbol` |
| Semantic Tokens (Full) | `textDocument/semanticTokens/full` |
| Folding Ranges | `textDocument/foldingRange` |
| Selection Ranges | `textDocument/selectionRange` |
| Formatting | `textDocument/formatting` |

#### Live Diagnostics (`textDocument/publishDiagnostics`)

- Compiler diagnostics carry `source: "tess"` and forward compiler error codes
  (e.g., `E0200`); live lint diagnostics (enabled by default unless `--no-lint`
  or `tess.lsp.lint.enable = false` is configured) carry `source: "tess-lint"`,
  named rule codes (e.g., `unused_binding`), and `DiagnosticTag.Unnecessary`
  (`tags: [1]`) on unused/unreachable findings.
- Tess severities map to LSP `DiagnosticSeverity` (`error = 1`, `warning = 2`,
  `information = 3`, `hint = 4`).
- Duplicate `(severity, source, span, message)` diagnostics are deduplicated
  before publishing, and diagnostics are capped per file.
- Secondary diagnostic notes with source origins are attached as
  `DiagnosticRelatedInformation` entries with resolved `file://` URIs.
- **Code Actions (`textDocument/codeAction`):** Returns `quickfix` actions
  matching the requested range, pairing structured auto-fix `WorkspaceEdit`s
  (marked `isPreferred: true`) with secondary `Allow '<rule>' with comment
  directive` actions that insert `;; tess-lint: allow(<rule>)` at the target
  line's indentation.

#### Navigation & Refactoring

Hover, navigation, and workspace refactoring features:

- **Hover:** Resolves the tightest reference or definition at the cursor
  (falling back to the innermost elaborated expression type). Renders a Markdown
  `tess` code fence with visibility (`public`/`protected`/`private`/`test`),
  parameter names (`debug_names`), zonked type (displaying `Place 'local T` /
  `Place 'Shared T` consistently), and effect row (using a scope-aware name map
  so builtin and local type/effect/row aliases display by alias), followed by any
  contiguous preceding `;;;` doc comments.
- **Go to Definition:** Navigates to `def.selection_origin` across the current
  file, `~/` package modules, local package dependencies, and filesystem-backed
  `/` stdlib modules. Returns `null` for compiler builtins.
- **Find References:** Resolves the symbol's canonical declaration identity and
  collects deduplicated references (including mutable place writes `x <- v` and
  the declaration when `context.includeDeclaration` is true) across the current
  file, all other open buffers in the session, and lazily indexed closed
  workspace `.tess` files.
- **Document Highlight:** Highlights all same-file occurrences of the symbol at
  the cursor, marking declarations and assignment targets as `write` (`3`) and
  uses as `read` (`2`).
- **Prepare Rename & Rename:** Rejects compiler builtins, stdlib symbols under
  `stdlib_root`, external package dependencies, and invalid/keyword new names.
  Computes a workspace-wide `WorkspaceEdit` grouping `TextEdit`s by URI across
  all open and closed workspace references and the declaration.

#### Authoring Assistance

- **Completion (`triggerCharacters: [".", "/"]`):**
  - If the document fails to parse because the cursor line is mid-edit, the
    server retries indexing with the current line blanked out
    (`<completion_patched>`) or falls back to the last healthy snapshot so
    preceding definitions remain available.
  - **Path completion (`/`, `/<ns>/`, `/<dep>/`, `~/`, `../`):** Completes
    compiler intrinsic namespaces (`/ctrl`, `/mem`, `/instr`, `/refl`, `/attr`,
    `/ops`, ...), stdlib modules/subdirectories, local `package.tess`
    dependencies, relative `../` sibling modules, and workspace `~/`
    modules/exports.
  - **Leading-dot & member completion (`.`, `receiver.`, `p.*.`, `x.?.`, `Type.`):**
    Completes leading-dot struct fields and enum/union variants from expected
    types (including multi-line struct/table literals in `*.data.tess`,
    `*.asset.tess`, and `package.tess` manifest keys such as `.mod`), steps
    through pointer dereference (`p.*.`) and optional unwrap (`x.?.`), filters
    static constructors off value receivers, and completes static methods on
    generic type constructors (`ArrayList.`).
  - **Lexical completion:** Completes in-scope `SemanticIndex` definitions
    (respecting shadowing and forward visibility), built-in prelude symbols
    (with types and docs), and language keywords, ordered with tiered `sortText`.
- **Signature Help (`triggerCharacters: [" ", "(", ","]`):**
  - Recognizes both parenthesized (`f(a, b)`) and juxtaposed (`f a b`,
    `f (a + b) c`, `expect. a b`) call syntax, with live-buffer fallback when
    typing an incomplete call line.
  - Formats the signature in idiomatic Tess (`name : fun p1: T1, p2: T2 -> Ret`)
    with real parameter names, scope-aware aliases, `;;;` doc comments, and
    `.implicit` / UFCS `self` parameter filtering.
- **Inlay Hints:**
  - Walks the AST within the requested viewport `range` and emits `: <type>`
    (`InlayHintKind.type`) on unannotated `.def`, pattern, `while in`, and
    `is val` bindings.
  - Elides redundant hints where the type is already explicit (including
    explicit `local`/`shared` bindings such as `i = local USize 0` and casts),
    displays `Place 'local T` / `Place 'Shared T` consistently where inferred,
    and truncates labels over 72 characters with `…` while attaching the full
    type in `tooltip`.

#### Syntax & Structure

Syntax features operate directly on `TokenStream` / `AstTree` and fall back
to lenient recovering lexing when elaboration, parsing, or lexing fails:

- **Document Symbols:** Emits hierarchical `DocumentSymbol` trees for top-level
  and nested bindings (`def`, `decl`), unwrapping generic type constructors
  (`fun ... -> Type. newtype/struct/union/enum/interface/effect`), emitting
  `instance` blocks, and classifying associated `with` / `interface` / `instance`
  functions as `method`.
- **Semantic Tokens (`full`):**
  - Uses lenient lexing so mid-edit unclosed strings or hard tabs do not blank
    highlighting, enriched by `SemanticIndex` when available (including
    `interface`, `region`, and `/ops/` intrinsics). Splits multi-line tokens
    per line and delta-encodes into monotonic 5-tuples.
- **Folding Ranges:** Emits folding ranges for standalone contiguous multi-line
  `;;` comment blocks and multi-line AST constructs (keeping standalone closing
  delimiters visible when folded).
- **Selection Ranges:** Returns nested `SelectionRange` chains expanding from
  the narrowest containing AST node outward to the document range.

### Editor Integration & Configuration

#### VS Code

The companion VS Code extension (`vscode-tess`) provides TextMate
grammars (`source.tess` and fenced Markdown `tess` code blocks), language
configuration, the `Tess: Restart Language Server` command (`tess.lsp.restart`),
and LSP client settings:

| Setting | Type | Default | Description |
|---|---|---|---|
| `tess.lsp.enable` | `boolean` | `true` | Enable or disable the Tess Language Server. |
| `tess.lsp.path` | `string` | `"tess"` | Path to `tess` (invoked as `tess lsp`). Also auto-detects `tess-out/bin/tess` in compiler workspaces. |
| `tess.lsp.args` | `string[]` | `[]` | Extra CLI arguments forwarded to the server. |
| `tess.lsp.stdlibRoot` | `string` | `""` | Optional `--stdlib-root` override. |
| `tess.lsp.frontendOnly` | `boolean` | `false` | Pass `--frontend-only` to skip MIR lowering warnings. |
| `tess.lsp.lint.enable` | `boolean` | `true` | Enable live `tess-lint` diagnostics and quick-fixes (passes `--no-lint` when `false`). |
| `tess.lsp.trace.server` | `"off" \| "messages" \| "verbose"` | `"off"` | JSON-RPC trace level in VS Code's Output panel. |

#### Neovim & Helix

Standard stdio LSP client configurations (`cmd = { 'tess', 'lsp' }`,
`filetypes = { 'tess' }`) are documented in the project README (`README.md`).

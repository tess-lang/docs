# Tess for Rust Programmers

This guide maps Rust concepts to Tess. The biggest mental shift is that Tess has **no borrow checker and no RAII `Drop`**: memory safety comes from static capability regions and scoped non-escape, control flow and capabilities use stratified algebraic effects, and cleanup is explicit via `defer`.

## Mental Model at a Glance

| Rust Concept | Tess Equivalent | Key Difference |
|---|---|---|
| `let x = ...;` / `let mut x = ...;` | `x = ...` / `x = local ...` | Mutable storage is explicitly `local` (stack) or `shared` (static) in a named region. |
| `&'a T` / `&'a mut T` | `ptr R T` + `/mem/Read R` or `/mem/ReadWrite R` | Mutability is a capability on the effect row; pointers in region `R` may alias freely. |
| `&'a [T]` / `&'a str` | `ptr R slice T` / `str R` | `str R` is shorthand for `ptr R slice U8`. |
| Lifetime `'a` non-escape | Scoped region `:'Scope` + skolem non-escape | Pointers and stack closures cannot escape their defining region, without XOR aliasing rules. |
| `Option<T>` | `opt T` (`val x` / `null`, `.?`, `orelse`) | Single-level implicit wrapping; null-pointer niche for pointers. |
| `Result<T, E>` + `?` | `with [/ctrl/Err]` (or `/ctrl/Unwind E`) + `catch` | Unwinding effects propagate automatically without `?` at every call site; `/ctrl/Result E T` also exists when storing errors as values. |
| `async fn` / `Future` | Colorless `/async/*` over `/ctrl/Cont` | One-shot continuations (fibers / WasmFX) avoid splitting APIs into sync vs. async halves. |
| `trait` / `impl` | `interface` / `instance` / `newtype ... with` | First-class, lexically scoped, orphan-free; no global coherence restrictions. |
| `Drop` trait (implicit RAII) | Explicit `defer x.deinit ()` / `unwind defer` | No hidden destructor calls at scope exit; resource lifetimes stay visible in code. |
| `unsafe { ... }` | `with [/unsafe/Transmute]` / `/unsafe/eraseAction` | Low-level invariant-crossing operations are tracked in the effect row like any other capability. |
| `crate` / `Cargo.toml` / `Cargo.lock` | Package / `package.tess` / `package.lock.tess` | Managed with `tess pkg` and built with `tess build` / `build.tess`. |

## Capability Regions Instead of a Borrow Checker

In Rust, safety is built on aliasing XOR mutability (`&T` vs. `&mut T`). That rule prevents data races and iterator invalidation, but makes cyclic graphs, overlapping slice writes, ECS arenas, and callback-heavy UI code require indices, `RefCell`, or `unsafe`.

Tess takes a different approach:

- **Aliasing is permitted within a region.** Multiple pointers or slices into region `R` can coexist and mutate `R` freely, provided the function holds `/mem/ReadWrite R`.
- **Capabilities are explicit per region.** A function with `with [/mem/Read R]` can read `R` and cannot mutate it. Two different region parameters `$Ra` and `$Rb` give distinct capability domains.
- **Scoped regions prevent use-after-return.** Entering `:'Scratch do ...` introduces a fresh skolem region `'Scratch` and discharges `/mem/ReadWrite 'Scratch` on exit. Any attempt to return a pointer, slice, or capturing closure referencing `'Scratch` fails at compile time.

```tess
addInto = fun dst: ptr $R slice I32, src: ptr R slice I32 -> ()
    with [/mem/ReadWrite R].
        i = local USize 0
        while i < dst.len, i < src.len.
            dst[i] <- dst[i] + src[i]
            i <- i + 1

test overlapping_slices = fun -> () with [/ctrl/Err].
    last = :'Buf do
        xs: array 4 I32 = local [1, 2, 3, 4]
        ;; `xs[1 ..< 4]` and `xs[0 ..< 3]` overlap in region `'Buf` without unsafe code
        addInto xs[1 ..< 4] xs[0 ..< 3]
        xs[3]
    /testing/expectEqual (I32 10) last
```

## Algebraic Effects Instead of `Result`, `async`, and Thread-Locals

In Rust, error propagation (`Result`), async suspension (`Future`), dependency injection, and capabilities (`unsafe`, I/O) are separate language mechanisms. Tess unifies them into unordered, row-polymorphic algebraic effects (`with [...]`), stratified by runtime cost:

1. **Phantom capabilities (`/mem/Read`, `/mem/Write`, `/host/Interop`, `/unsafe/Transmute`):** Checked statically and erased completely at runtime.
2. **Aborting effects (`/ctrl/Err`, `/ctrl/Reject`, `/ctrl/Unwind E`):** Propagate automatically through callers with no `?` noise, and lower to native status-return unwinding (cold TLS payload sideband) or Wasm EH. Use `catch` inline or `/ctrl/try` to convert an unwind into a `/ctrl/Result E T` value.
3. **Tail-resumptive effects (e.g. `/mem/Alloc R`, `/io/Out`, `/fs/FsRead`, `/time/Clock`):** Lower to direct evidence passing with zero heap allocation, making dependency injection and deterministic testing trivial via `where`.
4. **One-shot delimited continuations (`/ctrl/Cont`):** Statically verified affine along every branch and lowered to WasmFX stack switching or native fibers.

```tess
;; Handle filesystem reads in memory for tests without trait objects or mock packages
test deterministic_fs = fun -> () with [/mem/ReadWrite 'C, /host/Interop, /ctrl/Err].
    v = do
        mfs = local (/fs/MemoryFs 'C).empty
        defer mfs.deinit ()
        mfs.putFile "cfg.txt" "42" 1
        mfs.runRead fun.
            raw = /fs/readFile 'C "cfg.txt"
            defer when raw.len > 0. /mem/free raw
            /str/parseI32 raw catch 0
    where
        /c/c_allocator
    /testing/expectEqual (I32 42) v
```

## Orphan-Free Interfaces Instead of Global Traits

Rust traits are globally coherent: you cannot implement a foreign trait for a foreign type (the orphan rule), and each `(Trait, Type)` pair has at most one implementation in a program.

Tess uses **first-class, lexically scoped interfaces**:
- An `interface` is a compile-time value, and an `instance` is a value of that interface type.
- Resolution checks three scopes in order: (1) local lexical scope (`use`, `where`, in-scope constraints, superinterface entailment), (2) default instances attached to a `newtype ... with` block, and (3) default instances on the `interface` itself.
- Because instances are not ambiently exported across modules, two packages can define different `instance`s for the same `(Interface, Type)` pair without conflict, and every call monomorphizes statically.

```tess
Seconds = newtype F64 with
    instance /ops/Add Self.
        add = fun a: Self, b: Self -> Self.
            Self (F64 a + F64 b)

sumPair = fun a: (T: impl /ops/Add), b: T -> (/ops/Add T).Result.
    a + b
```

## Explicit Cleanup Instead of `Drop`

Tess does not run implicit destructors when a value goes out of scope. Instead, containers expose `.deinit ()` and callers pair acquisition with `defer` (runs on every exit) or `unwind defer` (runs only when an error unwinds before ownership is returned):

```tess
buildGreeting = fun R: Region, name: str $Rn -> /mem/ArrayList R U8
    with [/mem/Read Rn, /mem/ReadWrite R, /mem/Alloc R, /ctrl/Err].
        out = local (/mem/ArrayList R U8).empty
        unwind defer out.deinit ()
        out.appendSlice "hello, "
        out.appendSlice name
        out
```

This keeps control flow transparent: no hidden code runs at the end of a block unless a `defer` is visible in that scope.

## Packages vs. Crates

Tess refers to compilation units as **packages** (rather than crates):
- `package.tess` declares dependencies (`.path`, `.git`, or `.url`), entry points, target defaults, and `.lint` configuration.
- `package.lock.tess` records canonical SHA-256 tree hashes managed by `tess pkg <fetch|update|vendor|hash|tree|verify>`.
- Complex build steps live in `build.tess` using `/build/*` (replacing `build.rs` without external proc-macro crates).

## Further Reading

- [Guided Walkthrough](../walkthrough.md): progressive tour of Tess features.
- [Quick Reference](../reference.md): syntax, precedence, attributes, and CLI commands.
- [Language Specification](../spec.md): formal semantics and Non-Goals.

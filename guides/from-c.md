# Tess for C Programmers

This guide maps C concepts to idiomatic Tess. It assumes familiarity with C pointers, manual memory management, structs, header-based builds, and undefined behavior.

## Mental Model at a Glance

| C Concept | Tess Equivalent | Key Difference |
|---|---|---|
| `const T x = ...;` | `x = ...` | Bindings are immutable by default; numeric literals have exact range types. |
| `T x = ...;` (stack) | `x = local T ...` | Mutable stack storage is explicit and lives in a scoped region. |
| `static T g = ...;` | `g = shared 'Shared T ...` | Mutable globals live in region `'Shared` and require `/mem/Read` or `/mem/Write 'Shared`. |
| `T *p` (single object) | `ptr R T` | Non-null by default; nullable pointers are `opt ptr R T` (zero overhead via null niche). |
| `T *p, size_t n` | `ptr R slice T` | Fat pointer (`{ .ptr, .len }`) with bounds checking in `.safe` mode. |
| `T *p` (unchecked array) | `ptr R buffer T` | Thin pointer; indexing requires `/unsafe/Transmute`. |
| `const char *` | `str R` or `/c/CStr` | `str R` is `ptr R slice U8` (UTF-8, length-prefixed); `/c/CStr` is `opt ptr 'Constant buffer [/attr/sentinel 0] U8`. |
| `&x`, `*p`, `p->f` | `@x`, `p.*`, `p.f` | Field access auto-dereferences pointers (`p.f`). |
| `restrict` | Distinct regions `$Ra`, `$Rb` | Regions model aliasing domains statically; pointers in the same region may alias freely. |
| `goto cleanup;` | `defer` and `unwind defer` | LIFO cleanup runs on every exit path, including early `return` and error unwinds. |
| Error codes / `errno` | `/ctrl/Err` (`with [/ctrl/Err]`) | Typed unwinding lowered to status-return values (native) or Wasm EH; no `setjmp`. |
| Implicit casts | Tiered conversions | Lossless widening is implicit; lossy/narrowing casts require `/refl/convert` or `/refl/convertChecked`; reinterpreting bits uses `/refl/bitCast`. |
| `#include` + Make/CMake | `/` / `~/` modules + `package.tess` / `build.tess` | No header/source split or preprocessor; build graphs are written in Tess. |

## Storage, Pointers, and Regions

In C, any variable can have its address taken and any pointer can be read or written anywhere. In Tess, bindings are immutable values unless you allocate storage with `local` (stack) or `shared` (static). Every pointer carries a compile-time region tag (`R`), and any function that reads or writes through `ptr R ...` must list `/mem/Read R`, `/mem/Write R`, or `/mem/ReadWrite R` in its `with [...]` effect row.

```tess
fillRamp = fun dst: ptr $R slice I32, start: I32 -> () with [/mem/Write R].
    i = local USize 0
    while i < dst.len.
        dst[i] <- start + /refl/convert I32 i
        i <- i + 1

sumSlice = fun xs: ptr $R slice I32 -> I32 with [/mem/Read R].
    acc = local I32 0
    while x in xs.
        acc <- acc + x
    acc

test slices_and_regions = fun -> () with [/ctrl/Err].
    total = :'Scratch do
        buf: array 4 I32 = local [0, 0, 0, 0]
        fillRamp buf[..] 10
        sumSlice buf[..]
    /testing/expectEqual (I32 46) total
```

Key details for C programmers:

- **Aliasing is allowed inside a region.** Passing two overlapping slices from `buf` into the same function is valid as long as the caller holds `/mem/ReadWrite R`.
- **Pointers cannot escape their scope.** Returning `@buf[0]` out of `:'Scratch` is rejected at compile time (skolem non-escape), preventing dangling stack pointers without a borrow checker.
- **No pointer arithmetic on `ptr R T`.** Single-object pointers cannot be indexed. Use `ptr R slice T` for bounds-checked spans, or `ptr R buffer T` (with `/unsafe/Transmute`) when interfacing with C arrays whose length is tracked externally.
- **Null pointers are opt-in.** A `ptr R T` is always non-null. Nullable C pointers use `opt ptr R T`, which has the same pointer size and representation (`NULL` maps to `null`), and unwrap safely via `p orelse fallback` or `when p is val non_null.`.

## Arithmetic, Conversions, and Undefined Behavior

C leaves signed integer overflow undefined and permits silent narrowing conversions (`int` to `uint8_t`). Tess splits safety modes and conversion tiers explicitly:

- **Default checked math (`.safe`):** `+`, `-`, `*`, `/`, `%`, `bshl`, and `bshr` trap on overflow, divide-by-zero, or out-of-range shift counts in `--debug` and `--release` (`release-safe`) builds. Use `/instr/addWrap`, `/instr/addSat`, or `/instr/addChecked` when you specifically want wrapping, saturating, or fallible behavior.
- **Lossless widening is implicit:** `U8` widens to `U16`, `U32`, `USize`, or `U64`, and `F32` widens to `F64`.
- **Narrowing or sign-changing is explicit:** `/refl/convert U8 x` checks the range in `.safe` mode (trapping if out of range); `/refl/convertChecked U8 x` unwinds `/ctrl/Reject`; `/instr/castWrap U8 x` truncates unconditionally like a C cast.
- **Bit reinterpretation is explicit:** `/refl/bitCast U32 float_val` reinterprets raw bits between equal-sized types. Crossing type invariants (for example casting an integer to a pointer or an enum) emits `/unsafe/Transmute`, which must be declared in `with [/unsafe/Transmute]` or discharged at a verified boundary with `/unsafe/eraseAction`.

## Errors and `defer` Instead of `goto cleanup`

Instead of repeating teardown labels on every error path, attach cleanup with `defer` (runs on every exit) or `unwind defer` (runs only when unwinding an error):

```tess
loadScore = fun R: Region, path: str $Rp -> I32
    with [/mem/Read Rp, /mem/ReadWrite R, /mem/Alloc R, /fs/FsRead R, /ctrl/Err].
        bytes = /fs/readFile R path
        defer when bytes.len > 0. /mem/free bytes
        /str/parseI32 bytes catch /ctrl/fail 'BadScore "expected integer score"
```

Functions declare fallibility with `with [/ctrl/Err]` (shorthand for `/ctrl/Unwind /ctrl/Error`) or `with [/ctrl/Reject]` (for lightweight payload-free failure). Callers propagate errors automatically or handle them inline with `catch`:

```tess noplay
score = loadScore 'C "score.txt" catch 0
```

## Interoperating with C Libraries

Tess compiles directly to the native C ABI (`SysV AMD64`, `Win64`, `AAPCS64`) without wrappers or glue layers:

- **Calling C functions:** Declare `external "c"/"symbol_name" fun ... with [/host/Interop]`, and pass `-l<lib>` / `-L<dir>` (or wire them in `build.tess`). Variadic C functions use `[/attr/variadic N]`, where `N` is the number of fixed leading parameters.
- **Generating bindings from C headers:** Run `tess bindgen --lang=tess header.h -o bindings.tess`. The compiler includes a self-hosted C99/C11 preprocessor and declaration parser with no external Clang or Zig dependency.
- **Exposing Tess code to C:** Mark top-level functions or `shared` globals with `external "c"/"my_symbol"` (handling any errors internally so no unwind crosses the C boundary) and build with `tess build --target=native --emit=staticlib --emit-header` (or `--emit=sharedlib`). Tess emits both the archive/shared library and a pedantic C11/C++17 header.

```tess
;;; Exported directly with C linkage and declared in the generated `.h` file.
public add_pair = external "c"/"add_pair"
    fun a: I32, b: I32 -> I32.
        a + b
```

## Struct Layout and Bitfields

Standard `struct` definitions use deterministic C-compatible natural alignment, queryable at compile time via `/refl/sizeOf`, `/refl/alignOf`, and `/refl/offsetOf`. When you need exact bit-level layouts (wire protocols, hardware registers), use `struct [/attr/bitpacked] { ... }` with arbitrary-width integer types such as `/comptime/bitInt false 3`, avoiding C bitfield implementation-defined ordering.

## Further Reading

- [Guided Walkthrough](../walkthrough.md): progressive tour of Tess features.
- [Quick Reference](../reference.md): operator precedence, syntax, attributes, and CLI commands.
- [Build System Guide](../build-guide.md): replacing Make/CMake with `package.tess` and `build.tess`.

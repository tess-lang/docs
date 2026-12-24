# Tess for Zig Programmers

This guide maps Zig idioms to Tess. If you already like Zig's explicit allocators, `comptime`, `defer`/`errdefer`, `.?`/`orelse`, and `build.zig`, most of Tess's systems ergonomics will feel familiar while its region, effect, and interface systems generalize several patterns Zig handles by convention.

## Mental Model at a Glance

| Zig Concept | Tess Equivalent | Key Difference |
|---|---|---|
| `const x = ...;` / `var x = ...;` | `x = ...` / `x = local ...` | `local` creates mutable stack storage in a static region; `shared` creates mutable static storage. |
| `&x`, `p.*`, `x.?`, `x orelse d` | `@x`, `p.*`, `x.?`, `x orelse d` | Address-of uses `@x` (tight prefix); dereference and optional ops match Zig closely. |
| `[]const T` / `[]T` | `ptr R slice T` + `/mem/Read R` or `/mem/ReadWrite R` | Read/write permissions live on the function's effect row rather than the pointer type. |
| `[*]T` / `[*:0]const u8` | `ptr R buffer T` / `ptr R buffer [/attr/sentinel 0] U8` | Unchecked buffer indexing requires `unsafe`. |
| `comptime T: type` | `T: Type` or inline `$T` | Types, regions, rows, and interfaces are evaluated by Normalization by Evaluation (NbE); `$T` binds implicitly at first use. |
| `std.mem.Allocator` param | `with [/mem/Alloc R]` + `where` | Allocators are algebraic effects passed lexically via `where`, not threaded through every intermediate signature. |
| `error{...}!T` + `try` | `with [/ctrl/Err]` (or custom `Unwind E`) | Errors propagate automatically in effect rows and catch inline with `catch` or `where`. |
| `defer` / `errdefer` | `defer` / `unwind defer` | Unified as scope-exit handlers in the effect system. |
| `anytype` duck typing | `interface` / `instance` + `impl` | First-class, orphan-free static dispatch with checked signatures and associated types. |
| `packed struct` | `struct [/attr/bitpacked]` | Supports arbitrary `1..=256`-bit integers and `/attr/host` bit-offset pointers. |
| `build.zig` + `build.zig.zon` | `build.tess` + `package.tess` | Pure-Tess declarative manifests, hash-pinned `package.lock.tess`, and cached DAG build scripts. |

## Surface Syntax Differences

Tess borrows Zig's postfix dereference (`p.*`), optional unwrap (`x.?`), and lazy fallback (`x orelse fallback`), while using significant space indentation and juxtaposition calls instead of braces and parenthesized argument lists:

```tess
;; Zig:
;; fn clamp(x: i32, lo: i32, hi: i32) i32 {
;;     if (x < lo) return lo;
;;     if (x > hi) return hi;
;;     return x;
;; }

clamp = fun x: I32, lo: I32, hi: I32 -> I32.
    when x < lo. return lo
    when x > hi. return hi
    x
```

A few small details to keep in mind:
- **No parentheses on call arguments or control-flow headers:** Write `clamp x 0 10` instead of `clamp(x, 0, 10)`, and `when a < b, c > 0.` (comma-separated conditions) instead of `if (a < b and c > 0)`.
- **Zero-argument calls take `()`:** Calling a zero-arg function is `list.len ()` (while defining one omits `()`: `fun -> USize.`).
- **Trailing `.` passes a final expression or block:** `/testing/expect. clamp 15 0 10 == 10` avoids wrapping the expression in parentheses.
- **Struct literals bind tightly when unspaced:** Write `Point{ .x = 1, .y = 2 }` (or `{ .x = 1, .y = 2 }` when the target type is known).

## Allocators via Effects Instead of Explicit Threading

In Zig, every function that might allocate takes an `allocator: std.mem.Allocator` parameter. In Tess, allocation is an algebraic effect (`/mem/Alloc R`) tied to a region `R`. Intermediate functions simply list `/mem/Alloc R` in `with [...]`, and callers supply any allocator handler (heap, arena, bump, fixed-buffer, or custom) in a `where` block:

```tess
joinTwice = fun R: Region, s: str $Rs -> /mem/ArrayList R U8
    with [/mem/Read Rs, /mem/ReadWrite R, /mem/Alloc R, /ctrl/Err].
        out = local (/mem/ArrayList R U8).empty
        unwind defer out.deinit ()
        out.appendSlice s
        out.appendSlice s
        out

test allocator_effects = fun -> () with [/ctrl/Err].
    :'Work do
        buf = local (array 128 U8) undefined
        fba = local (/mem/FixedBufferAllocator 'Work).init buf[..]
        do
            res = local joinTwice 'Work "tess"
            defer res.deinit ()
            /testing/expect. /str/eql (res.slice ()) "tesstess"
        where
            @fba
```

Notice what `:'Work` buys you on top of Zig's `FixedBufferAllocator`: if `joinTwice` or any helper tried to return a pointer into `'Work` past the end of the `:'Work` block, the compiler rejects it statically.

## `comptime` vs. Staged Dependent Evaluation (NbE)

Both Zig and Tess run compile-time code using the same language rather than a separate macro syntax, and both erase compile-time types and values before codegen. The main difference is how generics are checked:

- Zig checks `comptime` functions lazily at each call site (like C++ templates).
- Tess checks polymorphic functions **once at definition time** using bidirectional typechecking, polar subtyping, and NbE, while still letting you compute types from values, reflect on struct fields with `/refl/*`, synthesize new `struct`/`enum`/`union` types with `/refl/makeStruct` / `/refl/makeEnum` / `/refl/makeUnion`, and emit custom diagnostics with `/comptime/compileError`.
- Inline `$Name` binds implicit type, region, or effect-row parameters at their first occurrence (`fun xs: ptr $R slice $T -> () with [/mem/Read R]`), avoiding noisy leading generic parameter lists.

## `anytype` vs. Orphan-Free Interfaces

Where Zig reaches for `anytype` plus `comptime` assertions (or manual vtable structs), Tess provides first-class `interface` and `instance` declarations:

```tess
Meter = newtype F32 with
    instance /ops/Add Self.
        add = fun a: Self, b: Self -> Self.
            Self (F32 a + F32 b)

doubleVal = fun x: (T: impl /ops/Add) -> (/ops/Add T).Result.
    x + x
```

Instances resolve lexically (`use`, `where`, or a `newtype`'s `with` block) and monomorphize statically, giving you checked generic contracts with zero vtable overhead and no global orphan conflicts.

## Formatting and Reflection

Tess's `/io/fmt` / `/io/printlnFmt` family mirrors `std.fmt` in validating format strings at compile time (`erase` format strings + variadic `Pack` indexing + `/io/Format` instances), with zero runtime format-string parsing.

## Build System (`package.tess` and `build.tess`)

If you know `build.zig`, `build.tess` will be immediately recognizable:
- `package.tess` is the declarative manifest (analogous to `build.zig.zon`), paired with hash-pinned `package.lock.tess` and `tess pkg`.
- `build.tess` defines a cached DAG of build steps using `/build/*` (compilations, custom tasks, native C libraries, shader steps, tests). See the [Build System Guide](../build-guide.md).

## Further Reading

- [Guided Walkthrough](../walkthrough.md): full feature tour.
- [Quick Reference](../reference.md): precedence ladder, spacing rules, and stdlib cheatsheet.
- [Build System Guide](../build-guide.md): `package.tess` and `build.tess` workflows.

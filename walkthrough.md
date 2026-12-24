# Guided Walkthrough

A progressive, runnable tour of **Tess**: installation, layout syntax, places and capability regions, algebraic effects, pattern extractors, orphan-free interfaces, and multi-target compilation (`wasm32`, native SSA/C11, and SPIR-V). See also the [Quick Reference](reference.md), migration guides for [C](guides/from-c.md), [Zig](guides/from-zig.md), and [Rust](guides/from-rust.md), and [Non-Goals](spec.md#non-goals-what-tess-is-not-trying-to-do).

## Installing Tess (`tessup`)

Install the Tess toolchain manager (`tessup`) and the latest compiler release:

```sh
# Linux & macOS
curl -fsSL https://tess-lang.dev/install.sh | sh
```

```powershell
# Windows (PowerShell)
irm https://tess-lang.dev/install.ps1 | iex
```

This installs `tessup` and a single self-contained `tess` binary (self-hosted native SSA & C11 codegen, embedded Wasmtime, SPIR-V shaders, REPL, and `tess lsp`) alongside `base/` under `~/.tess`.

Manage installed toolchains with `tessup`:

```sh
tessup install latest         # install the latest release
tessup install edge           # install the rolling main-branch pre-release
tessup install 0.6.0          # install a specific version
tessup default 0.6.0          # switch the default toolchain
tessup list                   # list installed toolchains (--remote for releases)
tessup show                   # inspect active toolchain and home directory
tessup update                 # update to the newest release (or `tessup update edge`)
tess +0.6.0 version           # run a single command with a specific toolchain
```

You can also pin a project's toolchain by placing a version name (such as `0.6.0`) in a `.tess-version` file at the project root, or link a local compiler build with `tessup link dev path/to/tess-out/dist`.

## Howdy, Tess

Start a project with `tess init` or write a single `.tess` file directly:

```tess
public main = fun -> () with [/host/Interop].
    /io/stdout.println "howdy, tess!"
```

Run it directly on Wasmtime or as a native binary (you can also place a `#!` shebang such as `#!/usr/bin/env -S tess run` on line 1 for executable scripts):

```sh
tess run hello.tess                # wasm32 (default)
tess run --target=native hello.tess
```

Notice two things right away:
1. **No imports header needed:** Standard-library modules and compiler intrinsics live uniformly under `/` (`/io/stdout`, `/str/eql`, `/mem/ArrayList`).
2. **Effects are explicit in the signature:** Printing talks to the host runtime, so `main` declares `with [/host/Interop]`. Pure functions omit `with` (equivalent to `with []`).

Tests live right alongside your code using the `test` visibility keyword and run in isolated instances via `tess test`:

```tess
add = fun a: I32, b: I32 -> I32. a + b

test add_basics = fun -> () with [/ctrl/Err].
    /testing/expect. add 2 3 == 5
    /testing/expectEqual (I32 -1) (add 2 -3)
```

`test` declarations have access to `private` and `protected` items in the same module, are typechecked by `tess check` and `tess lsp`, and are completely stripped from regular `tess build` binaries.


## Syntax & Layout Rhythm

Tess is **space-indented** (hard tabs are forbidden) and designed around **juxtaposition** rather than parenthesis-heavy call syntax.

### Juxtaposition, Indented Arguments & Trailing Dots

Calls separate the function and its arguments with spaces. Zero-argument calls pass unit `()`:

```tess
clamp = fun x: I32, lo: I32, hi: I32 -> I32.
    if x < lo. lo
    else if x > hi. hi
    else x

test call_forms = fun -> () with [/ctrl/Err].
    ;; Flat juxtaposition
    a = clamp 15 0 10

    ;; Indented lines act as parenthesized arguments
    b = clamp
        10 + 5
        0
        5 + 5

    ;; Trailing `.` passes the rest of the line (or an indented block) as the last argument
    /testing/expect. a == b
    /testing/expectEqual (I32 10).
        tmp = a + b
        tmp / 2
```

Notice the difference between `f a b` and `f. a b`:
- `f a b` passes two arguments (`a` and `b`) to `f`.
- `f. a b` passes one argument (`a b`) to `f` (like Haskell's `$`).
- `f.` followed by an indented block evaluates the statements in order (discarding intermediate values, accumulating effects) and passes the final value to `f`.

### Defaulted Trailing Parameters

Function definitions (and `newtype` methods) can declare pure compile-time default expressions on strictly trailing explicit parameters, eliminating noisy `{}` config arguments while keeping function types (`Pi`) and thin function pointers unchanged:

```tess
FormatOpts = struct {
    .scale: I32 = 1
    .bias: I32 = 0
}

adjust = fun x: I32, opts: FormatOpts = {} -> I32.
    x * opts.scale + opts.bias

test default_trailing_params = fun -> () with [/ctrl/Err].
    /testing/expectEqual (I32 7) (adjust 7)
    /testing/expectEqual (I32 15) (adjust 7 { .scale = 2, .bias = 1 })
```

### Spacing-Sensitive Operators & Clean Precedence

Tess uses whitespace adjacency (`touches_left` / `touches_right`) to keep syntax unambiguous without noisy delimiters:

- **Spaced vs. tight `-` / `+` / `/`:** `a - b` is subtraction and `a / b` is division; tight `-1` is unary negation (so `add 2 -3` needs no parens) and tight `/math/pi` or `~/util/foo` is path selection.
- **`not` and `bnot` sit right where you expect:**
  - `not` binds tighter than `and`/`or` and looser than `==`/`!=`/`is`:
    - `not a and b` parses as `(not a) and b`
    - `not x == y` parses as `not (x == y)`
    - `not x is .ok` parses as `not (x is .ok)`
  - `bnot` sits just above `band`/`bxor`/`bor` and below `bshl`/`+`/`*`:
    - `x band bnot mask` parses as `x band (bnot mask)`
    - `bnot align - 1` parses as `bnot (align - 1)`
    - `bnot 1 bshl n` parses as `bnot (1 bshl n)`

```tess
alignDown = fun addr_val: U32, align: U32 -> U32.
    addr_val band bnot align - 1

test operator_precedence = fun -> () with [/ctrl/Err].
    /testing/expectEqual (U32 16) (alignDown 23 8)
    flag = false
    /testing/expect. not flag and 2 != 3
```


## Values, Places & Mutability

Every `=` binding in Tess is **immutable**. Instead of mutable bindings, Tess provides **first-class compile-time places** (`Place R T`), created by two storage allocators:

- **`local`** allocates a mutable stack/register slot in the current frame (or enclosing scoped region).
- **`shared`** allocates a mutable global in region `'Shared`.

Both `local` and `shared` bind just above `=` (`prec_storage = 11`), so initializer expressions like `x = local a + b` or `x = local opt_v orelse 0` need no parentheses.

```tess
counter = shared I32 0

test places_and_pointers = fun -> () with [/mem/ReadWrite 'Shared, /ctrl/Err].
    ;; `x` has type `Place Frame#N I32`
    x = local I32 10

    ;; Unannotated binding aliases the same place purely (no read effect)
    alias = x
    alias <- alias + 5
    /testing/expectEqual (I32 15) x

    ;; Annotating a value type triggers auto-read coercion (takes a snapshot)
    snap: I32 = x
    x <- 99
    /testing/expectEqual (I32 15) snap
    /testing/expectEqual (I32 99) x

    ;; Explicit pointer with tight prefix `@`, dereference with postfix `.*`
    p = @x
    p.* <- p.* + 1
    /testing/expectEqual (I32 100) x

    ;; `shared` globals live in region `'Shared`
    counter <- counter + 1
    /testing/expectEqual (I32 1) counter
```

Because `@` binds tightly (`110`, above juxtaposition `100` and below member `.` / `[]` `120`) and `.*` is postfix at member level (`120`), pointer code stays clean:

- `bump @x 1` passes `@x` and `1` as two separate arguments (no `(@x)` needed).
- `@arr[i]` takes the address of element `i`; `arr[0 ..< n]` and full-slice `arr[..]` (or `@arr[..]`) slice an array place directly into `ptr R slice T` without copying. Taking `@val` of a pure compile-time constant expression yields `ptr 'Constant T` directly.
- `p.* <- p.* + 1` reads, adds, and writes through `p` with zero parens.
- Struct fields (`p.x`), slice/array indexing (`p[i]`), and methods (`p.bump ()`) auto-dereference pointers automatically, so you only write `.*` when reading/writing a bare pointer variable directly.


## Types, Ranges & Data Modeling

### Bounded Range Types, Path Narrowing & 3-Tier Conversions

Integer literals carry compile-time **interval types** (`42 : 42 ..= 42`), and you can spell bounded range types directly in type annotations using `lo ..= hi` (inclusive) or `lo ..< hi` (exclusive). Arithmetic and control-flow checks (`if`, `when`, `unless`, `while`) narrow these intervals statically so values can pass directly into bounded APIs without runtime casts:

```tess
;; Only accepts values statically known to lie in 0 ..= 9
digitToAscii = fun d: 0 ..= 9 -> U8.
    U8 '0' + d

;; Path narrowing proves `x` lies in `0 ..= 9` after the guard
tryFormatDigit = fun x: 0 ..= 255 -> opt U8.
    when x > 9. return null
    digitToAscii x

;; Dependent bounded index into a fixed-length array
getAt = fun arr: ptr $R (array $N I32), idx: 0 ..< N -> I32 with [/mem/Read R].
    arr[idx]

test range_types_and_narrowing = fun -> () with [/ctrl/Err].
    /testing/expect. tryFormatDigit 7 is val ch and ch == U8 '7'
    /testing/expect. tryFormatDigit 12 is null

    xs = local (array 4 I32) [10, 20, 30, 40]
    /testing/expectEqual (I32 30) (getAt @xs 2)
```

Unconstrained intervals shrink to the smallest fitting exact-width integer (`1..=256` bits) at runtime. You can also spell arbitrary integer/float bit widths via `/comptime/bitInt` and `/comptime/bitFloat`, singleton enumerant types via `.tag` (and their supertype `Enumerant`), and comptime type unions (`A | B`) and intersections (`A & B`).

Conversions follow three strict tiers:

1. **Tier 1 (Lossless):** Portable widenings (`U8 <: U16 <: U32 <: USize <: U64`, `F16 <: F32 <: F64 <: F128`, `enum <: bit_int`) happen implicitly. `USize` ↔ `U32` and `U64` ↔ `USize` are *never* implicit, keeping code portable across 32-bit Wasm and 64-bit native targets. Explicit type prefixing (`T expr`) wraps/unwraps `newtype`s and forces structural conversions.
2. **Tier 2 (Fallible / Lossy):** `/refl/convert [T] expr` checks the runtime value and traps in `.safe` mode on overflow/NaN/invalid-enum; `/refl/convertChecked [T] expr` unwinds `/ctrl/Reject` instead.
3. **Tier 3 (Raw Bits / Wrapping):** `/refl/bitCast [T] expr` reinterprets bits between equal-bit-size types (pure for numeric-to-numeric bitcasts; emits `/unsafe/Transmute` whenever invariants could be crossed); `/instr/castWrap` / `/instr/castSat` truncate or saturate without trapping.

Default integer arithmetic (`+`, `-`, `*`, `/`, `%`, `^`, `bshl`, `bshr`) traps on overflow, division by zero, or invalid shift counts in `.safe` builds. Use `/instr/addChecked` (`with [/ctrl/Reject]`), `/instr/addWrap`, or `/instr/addSat` when you want explicit behavior.

### Structs, Enums, Tagged Unions & Newtypes

```tess
Point = struct {
    .x: F64 = 0.0
    .y: F64 = 0.0
}

Color = enum [/attr/backing U8] {
    .red = 1
    .green = 2
    .blue = 3
}

Shape = union [/attr/tagged] {
    .circle: F64
    .rect: (F64, F64)
    .empty: ()
}

;; `newtype` creates a distinct nominal type with associated methods (`Self`)
Counter = newtype struct {
    .value: I32 = 0
} with
    init = fun start: I32 -> Self.
        Self{ .value = start }

    ;; Takes `ptr R Self`: calling `c.inc 5` on a `local Counter` passes `@c` automatically
    inc = fun self: ptr $R Self, delta: I32 -> I32 with [/mem/ReadWrite R].
        self.value <- self.value + delta
        self.value

    get = fun self: Self -> I32.
        self.value

test data_modeling = fun -> () with [/ctrl/Err].
    ;; `.../refl/defaults` fills omitted fields that declare defaults; unspaced `Type{ ... }` binds tightly at `member` (120)
    p = Point{ .x = 3.0, .../refl/defaults }
    /testing/expectEqual 0.0 p.y
    /testing/expectEqual 3.0 Point{ .x = 3.0 }.x

    c: Color = .green
    /testing/expectEqual (U8 2) (U8 c)

    s: Shape = .circle 2.0
    area = match s.
        .circle r => /math/pi * r * r
        .rect (w, h) => w * h
        .empty => 0.0
    /testing/expect. area > 12.0

    ctr = local Counter.init 10
    _ = ctr.inc 5
    /testing/expectEqual (I32 15) (ctr.get ())
```

### Optionals: `opt T`, `orelse`, and `.?`

`opt T` uses a zero-overhead null-pointer niche for thin pointers/buffers and a 1-byte presence tag otherwise. Values coerce into a single `opt T` level automatically; `null` is the absent value, and nested optionals (`opt (opt T)`) use explicit `val expr` wrapping (`val null`, `val (val 5)`).

```tess
findEven = fun n: I32 -> opt I32.
    if n % 2 == 0. n else null

unwrapOrDouble = fun x: opt I32 -> I32.
    ;; `orelse` lazily evaluates a fallback value or control-flow jump (`return`, `break`, `unwind`)
    x orelse 0

requireEven = fun n: I32 -> I32 with [/ctrl/Reject].
    ;; Postfix `.?` unwraps `opt T`, unwinding `/ctrl/Reject` if `null`
    (findEven n).?

test optionals = fun -> () with [/ctrl/Err].
    /testing/expectEqual (I32 4) (unwrapOrDouble (findEven 4))
    /testing/expectEqual (I32 0) (unwrapOrDouble (findEven 3))
    /testing/expectEqual (I32 6) (requireEven 6 catch -1)
    /testing/expectEqual (I32 -1) (requireEven 5 catch -1)
```


## Control Flow & Pattern Matching

### Conditionals, `select`, and Loops

- Use `if cond. a else b` when producing a value (branch types join via peer resolution).
- Use `when cond. body` and `unless cond. body` for single-branch `()` guards.
- In `if`, `when`, and `while` headers, comma-separated conditions act as conjunctions that bind looser than `or` (`when a or b, c or d.`, `when x is val v, v > 0.`), avoiding parentheses around `or` clauses.
- Use `select cond a b` for eager branchless selection (works on both scalar `Bool` and SIMD `vec N Bool`).
- `while` and `loop` support optional `else` clauses (evaluated only when the loop completes without `break`). A `while` with `break v` and no `else` returns `opt T` (`null` if the loop finishes normally).

```tess
firstOver = fun xs: ptr $R slice I32, limit: I32 -> opt I32 with [/mem/Read R].
    while x in xs.
        when x > limit. break x

sumTo = fun n: I32 -> I32.
    acc = local I32 0
    i = local I32 1
    while i <= n.
        acc <- acc + i
        i <- i + 1
    acc

test control_flow = fun -> () with [/ctrl/Err].
    /testing/expectEqual (I32 15) (sumTo 5)

    nums = local [I32 2, 7, 11, 3]
    found = firstOver nums[..] 8
    /testing/expectEqual (I32 11) (found orelse -1)

    ;; Branchless scalar select
    max2 = fun a: I32, b: I32 -> I32. select (a > b) a b
    /testing/expectEqual (I32 5) (max2 3 5)
```

### Exhaustive `match`, `is`-Chains & First-Class `patt`

Every `match` is statically verified for exhaustiveness across `Bool`, `opt`, `enum`, tagged `union`, tuples, and structs. Pattern bindings introduced by `expr is pat` thread left-to-right across `and` chains without extra parentheses.

You can also define reusable first-class **pattern extractors** with `patt` (returning `opt Out` or unwinding `/ctrl/Reject`):

```tess
Positive = patt x: I32 -> I32 with [/ctrl/Reject].
    if x > 0. x else unwind ()

classify = fun a: opt I32, b: opt I32 -> I32.
    ;; Pattern bindings thread through comma-separated conditions
    when a is val x, b is val y, x == y.
        return x * 10
    match a.
        null => 0
        val Positive p => p
        val _ => -1

test patterns = fun -> () with [/ctrl/Err].
    /testing/expectEqual (I32 40) (classify 4 4)
    /testing/expectEqual (I32 7) (classify 7 null)
    /testing/expectEqual (I32 -1) (classify -3 null)
    /testing/expectEqual (I32 0) (classify null 5)
```


## Regions, Memory & DSTs

Instead of a borrow checker with aliasing exclusivity, Tess tracks memory safety with **static region tags** and **capability effects**:

- Multiple pointers into the same region `R` may freely alias.
- Reading through a pointer in `R` requires `/mem/Read R`; writing requires `/mem/Write R` (shorthand: `/mem/ReadWrite R`).
- **Inline `$` region & type binders:** Writing `$R` inside a parameter type (like `xs: ptr $R slice I32` or `self: ptr $R Self`) introduces `R` as an implicit `Region` parameter inferred at call sites, with no separate `$R: Region` parameter needed. Use `$` only on the **first** occurrence; subsequent parameters, return types, `with [...]` clauses, and the body refer to bare `R` (e.g., `fun dst: ptr $R slice I32, src: ptr R slice I32 -> () with [/mem/ReadWrite R]`). The same inline `$` mechanism works for `$T` types, `...$Rest` effect rows, and `instance` headers (`instance Format (ptr $R slice U8)`).
- Reads from `'Constant` (string literals, constant data) are automatically discharged as pure; writes to `'Constant` are compile errors.
- Frame-local stack slots live in a fresh skolem region `Frame#N` that automatically discharges on function return, and **skolem non-escape (`SkolemEscape`)** statically prevents any pointer into a local frame from escaping!

### Scoped Regions (`:'Foo`) & Unified `defer`

Prefixing any block or loop with `:'Foo` simultaneously introduces a fresh scoped region `'Foo` (with automatic capability discharge and non-escape safety) and a jump label for `break :'Foo` / `continue :'Foo`:

```tess
test scoped_regions_and_defer = fun -> () with [/ctrl/Err].
    log_sum = local I32 0

    result = :'Scratch do
        ;; `tmp` lives in region `'Scratch`; `@tmp` cannot escape this block
        tmp = local I32 10
        defer log_sum <- log_sum + 1
        defer log_sum <- log_sum * 2

        p: ptr 'Scratch I32 = @tmp
        p.* <- p.* + 32
        p.*    ;; returning the I32 value is fine; returning `p` would fail with SkolemEscape

    ;; `defer` runs in LIFO order: (0 * 2) + 1 == 1
    /testing/expectEqual (I32 42) result
    /testing/expectEqual (I32 1) log_sum
```

Tess unifies all scope-exit cleanup under `defer`:
- `defer body`: runs on **all** exits (normal, `break`, `continue`, `return`, `unwind`, or abandoned continuations).
- `return defer body`: runs on `return` exits only.
- `unwind defer body` / `unwind E defer body`: runs on unwinding exits (including abandoned continuations, or matching payload type `E`) only.
- Non-local jumps (`return`, `break`, `continue`) and uncaught unwinds/aborts/resumptive effects escaping a `defer` body are statically rejected.

### Contiguous Sequences (`array`, `slice`, `buffer`) & `/attr/*`

Contiguous memory forms a 3-tier hierarchy where `slice` and `buffer` are unsized Dynamically Sized Types (DSTs) valid only behind `ptr`:

- `array N [attrs] T`: statically sized value (`[1, 2, 3]`, `[U8 0] ** 64`); use `_` to infer length from an initializer (`labels : array _ str 'Constant = ["a", "b"]`)
- `ptr R [pattrs] slice [sattrs] T`: fat pointer `{ ptr, len }` with runtime length (trapping bounds checks in `.safe` mode); `str R` is a transparent shorthand for `ptr R slice U8` (`str 'Constant`, `str $R`)
- `ptr R [pattrs] buffer [battrs] T`: thin unknown-length pointer (C-style raw buffer; unchecked `buf[i]` / `buf[lo ..< hi]` indexing/slicing requires `/unsafe/Transmute`)

Optional attributes are composed as first-class `Row`s of `/attr/*` values (`/attr/align`, `/attr/bitSize`, `/attr/sentinel`, `/attr/bitpacked`, `/attr/tagged`, `/attr/tag`, `/attr/backing`):

```tess
PacketFlags = struct [/attr/bitpacked] {
    .ack: Bool = false
    .prio: /comptime/bitInt false 3 = 0
    .kind: /comptime/bitInt false 4 = 0
}

sumSlice = fun xs: ptr $R slice I32 -> I32 with [/mem/Read R].
    total = local I32 0
    while v in xs.
        total <- total + v
    total

test sequences_and_attrs = fun -> () with [/ctrl/Err].
    /testing/expectEqual (U32 1) (/refl/sizeOf PacketFlags)
    /testing/expectEqual (U32 8) (/refl/bitSizeOf PacketFlags)

    ;; `ptr R array N T` coerces implicitly to `ptr R slice T`
    arr = local [I32 10, 20, 30]
    /testing/expectEqual (I32 60) (sumSlice @arr)

    ;; Slicing narrows the view without copying
    /testing/expectEqual (I32 50) (sumSlice arr[1 ..< 3])
```


## Algebraic Effects & Handlers

Side effects in Tess are first-class `effect` interfaces tracked in open effect rows (`with [Eff, ...Rest]`) and handled lexically with `where`. Tess stratifies effects into **four cost tiers** so you only pay for what you use:

1. **Capabilities** (`/mem/Read R`, `/mem/Write R`, `/host/Interop`): checked statically, **erased completely** at runtime.
2. **Abort / exceptions (`-> Never`)** (`/ctrl/Unwind E`, `/ctrl/Reject`, `/ctrl/Err`): lowered directly to native Wasm EH (`try_table`/`throw`) on `wasm32`, status-return unwinding with a cold thread-local payload sideband on native (`native`/`c`), or caught-only `Private`-state unwinding on SPIR-V shaders.
3. **Tail-resumptive effects** (`effect` ops returning a non-`Never` value): lowered via direct evidence-passing with **zero stack switching**.
4. **One-shot delimited continuations** (`effect` ops with trailing `k: /ctrl/Cont Reply $R -> R`): statically verified affine (`k` called at most once per path) and lowered to WasmFX stack switching or native fibers.

### Tier 2: Unwinding, `catch`, and `/ctrl/try`

```tess
safeDiv = fun a: I32, b: I32 -> I32 with [/ctrl/Reject].
    when b == 0. unwind ()
    a / b

test unwind_and_catch = fun -> () with [/ctrl/Err].
    ;; `catch` discharges any `/ctrl/Unwind` with a fallback
    /testing/expectEqual (I32 5) (safeDiv 10 2 catch -1)
    /testing/expectEqual (I32 -1) (safeDiv 10 0 catch -1)

    ;; `/ctrl/try` turns an unwinding call into a `/ctrl/Result E T`
    r = /ctrl/try safeDiv 10 0
    /testing/expect. r.isError ()
```

### Tier 3: Tail-Resumptive Custom Effects

Operations declared as ordinary functions inside `effect` are invoked like normal calls and handled directly in `where` without capturing a continuation:

```tess
Tick = effect.
    next : fun -> U32

threeTicks = fun -> U32 with [Tick].
    a = Tick.next ()
    b = Tick.next ()
    c = Tick.next ()
    a + b + c

test tail_resumptive_effect = fun -> () with [/ctrl/Err].
    n = local U32 1
    total = do threeTicks () where
        Tick.next () => do
            cur: U32 = n
            n <- cur + 1
            cur
    /testing/expectEqual (U32 6) total
```

Annotating a tail-resumptive `effect` with `[/attr/abi "ns.cap"]` lets `public` Wasm exports leave the effect uncaught so the compiler lowers its operations directly to typed Wasm imports (`("ns.cap", "op")`, specializing non-default memories as `op$memN`) and embeds a Schema v2 capability manifest in the `tess.abi` custom section, while remaining metadata-only for zero-cost `where` handlers on native:

```tess
AppLog = effect [/attr/abi "app.log"].
    info : fun msg: ptr $R slice U8 -> () with [/mem/Read R]

test boundary_effect_local_handler = fun -> () with [/ctrl/Err].
    total = local USize 0
    buf = local [U8 'o', U8 'k']
    do
        AppLog.info "boot"
        AppLog.info (@buf)[0 ..< 2]
    where
        AppLog.info msg => total <- total + msg.len
    /testing/expectEqual (USize 6) total
```

### Flattening Scopes & Stacking Handlers (`using` and `where` Values)

To avoid staircase indentation when stacking scoped wrappers or effect runners, Tess provides two complementary idioms:

- **`using`** desugars the remainder of the enclosing block into a call's trailing `fun` (`using withScope a`, `using x = withVal 10`, `using a, b = withPair 1 2`).
- **Bare values in `where`** stack `.run`-method handlers (`/c/c_allocator`, `/time/FixedClock.init 100`, stateful `Place`/`ptr` handlers), runner functions (`/thread/onMainThread`), partial calls (`writer.runOut 'Log`), and `Instance` values in top-to-bottom (outermost-to-innermost) order alongside inline `=>` arms:

```tess
Step = effect.
    take : fun -> I32

StepCounter = newtype struct {
    .cur: I32 = 0
} with
    init = fun start: I32 -> Self. { .cur = start }
    run = fun self: ptr $Rs Self, body: fun -> $O with [Step, ...$Rest] -> O
        with [/mem/ReadWrite Rs, ...Rest].
            body () where
                Step.take () => do
                    v = self.cur
                    self.cur <- v + 1
                    v

withScaled = fun factor: I32, body: fun v: I32 -> $O with [Step, ...$Rest] -> O
    with [Step, ...Rest].
        body (Step.take () * factor)

test using_and_where_handler_values = fun -> () with [/ctrl/Err].
    ctr = local StepCounter.init 10
    total = do
        using a = withScaled 2
        using b = withScaled 3
        a + b + /instr/castWrap I32 (/time/nowNs ())
    where
        ctr
        /time/FixedClock.init 5
    ;; a = 10 * 2 = 20, b = 11 * 3 = 33, clock = 5
    /testing/expectEqual (I32 58) total
```

### Tier 4: One-Shot Delimited Continuations (`/ctrl/Cont`)

Operations declared with a trailing `/ctrl/Cont Reply $R -> R` parameter (like `/ctrl/Yield T` in the standard library) suspend the computation and hand a directly callable, one-shot continuation `k : /ctrl/Cont Reply Result` to the enclosing `where` handler. Dropping `k` runs all suspended `defer` blocks:

```tess
emitRange = fun lo: I32, hi: I32 -> () with [/ctrl/Yield I32].
    i = local lo
    while i < hi.
        keep_going = (/ctrl/Yield I32).emit i
        unless keep_going. break
        i <- i + 1

test oneshot_generator = fun -> () with [/ctrl/Err].
    sum = local I32 0
    count = local I32 0
    do
        emitRange 1 100
    where
        (/ctrl/Yield I32).emit v k => do
            sum <- sum + v
            count <- count + 1
            ;; Stop early after 4 items (or abandon `k` directly)
            k (count < 4)
    ;; 1 + 2 + 3 + 4 == 10
    /testing/expectEqual (I32 10) sum
```

### Concurrency: Native Threads & Colorless Async

Tess's regions and algebraic effects extend directly to both parallel OS threads (`/thread/*`) and colorless cooperative concurrency (`/async/*`):

- **Native threads (`/thread/*`):** Provides lock-free `Atomic T`, futex-backed `Mutex`, `RwLock`, `Condvar`, bounded MPMC `Channel`, `spawn`, and region-checked `/thread/scope` (which lets worker threads borrow parent stack regions safely and joins before scope exit). Thread confinement is enforced statically via the zero-cost `/thread/Affinity Tag` effect (for example, requiring `/thread/Affinity 'Main` on windowing entry points).
- **Colorless async (`/async/*`):** Built directly on Tier 4 `/ctrl/Cont` continuations via the `/async/Async` effect, with no `async`/`await` coloring. Functions suspend through `yieldNow`, `sleep`, or non-blocking `Pipe`/`Poller` I/O, run under `/async/blockOn` (preserving caller thread affinity), and compose structured concurrency with `/async/nursery`, `/async/join2`, `/async/race`, and `ThreadPool`.

```tess noplay
;; Compile-time main-thread confinement (zero runtime cost)
pollWindowEvents = fun -> () with [/thread/Affinity 'Main, /host/Interop].
    ()

;; Native scoped threads + colorless cooperative async
demoConcurrency = fun -> () with [/mem/ReadWrite 'C, /host/Interop, /ctrl/Err].
    /c/c_allocator.run fun.
        /time/host_clock.run fun.
            ;; Native OS thread with JoinHandle
            worker = local /thread/spawn (I32 21) fun n: I32 -> I32 with /thread/ThreadEffects.
                n * 2
            /testing/expectEqual (I32 42) (worker.join ())

            ;; Colorless structured async (`join2` runs both tasks concurrently)
            pair = /async/join2
                (I32 10)
                (fun x: I32 -> I32 with /async/AsyncEffects.
                    /async/sleep (/time/Duration.fromMs 5)
                    x + 1)
                (I32 20)
                (fun y: I32 -> I32 with /async/AsyncEffects.
                    /async/sleep (/time/Duration.fromMs 5)
                    y * 2)
            /testing/expectEqual (I32 11) pair.0
            /testing/expectEqual (I32 40) pair.1

            ;; Discharge `'Main` affinity on the main thread
            /thread/onMainThread fun.
                pollWindowEvents ()
```


## Interfaces, Generics & Compile-Time Evaluation

### Polymorphism, `erase` & NbE

Types, regions, rows, attributes, and interfaces are all first-class compile-time values evaluated via **Normalization by Evaluation (NbE)**. Every generic parameter, `erase` value, and `interface` dispatch is completely monomorphized and erased before codegen:

```tess
;; Comptime type-level function returning a sized array type
PairOf = fun T: Type -> Type. array 2 T

;; Inline implicit type param `$T` (kind inferred from `array N $T`) and explicit `erase` length
first = fun erase N: USize, xs: array N $T -> T.
    xs[0]

test comptime_and_reflection = fun -> () with [/ctrl/Err].
    p: PairOf I32 = [10, 20]
    /testing/expectEqual (I32 10) (first 2 p)

    ;; Layout reflection is evaluated at compile time
    /testing/expectEqual (U32 8) (/refl/sizeOf (PairOf I32))
```

### First-Class, Orphan-Free Interfaces

Interfaces are first-class expressions bound with `=`. To eliminate global orphan conflicts, Tess forbids ambient exported unnamed instances and resolves constraints strictly in **three tiers**:

1. **Lexical scope** (`use inst`, `where instance ...`, or in-scope `with [Iface ...]` / `impl` witnesses)
2. **Target `newtype`'s `with` scope** (unnamed default instances where `Self` is a direct argument)
3. **Target `interface`'s `with` scope** and built-in `/ops/*` primitive instances

```tess
Vec2 = newtype struct {
    .x: I32
    .y: I32
} with
    ;; Tier 2 default operator instance attached to `Vec2`
    instance /ops/Add Self.
        add = fun a, b. Self{ .x = a.x + b.x, .y = a.y + b.y }

    instance /ops/Eq Self.
        eq = fun a, b. a.x == b.x and a.y == b.y

;; Custom interface with a named instance activated lexically via `use`
Describe = interface.
    label : fun self: Self -> ptr 'Constant slice U8

vec2_desc = instance Describe Vec2.
    label = fun _. "Vec2"

tagOf = fun x: (T: impl Describe) -> ptr 'Constant slice U8.
    (Describe T).label x

test interfaces_and_ops = fun -> () with [/ctrl/Err].
    a = Vec2{ .x = 1, .y = 2 }
    b = Vec2{ .x = 3, .y = 4 }
    /testing/expect. a + b == Vec2{ .x = 4, .y = 6 }

    use vec2_desc
    /testing/expectEqualStrings "Vec2" (tagOf a)
```

### Functional Constraints, Reflection & Comptime Deriving

`impl` bounds accept inline associated-type refinements (`{ .Result = Self, .Effects <= [...] }`) and multi-bound lists (`impl [A, B]`), while `with [...]` clauses also accept associated-type equalities, row subsumption (`<=`), and compile-time `Bool` predicates (`N > 0`, `/math/isPowerOfTwo N`). Together with `/refl/*` and `erase while`, instance deriving is implemented as ordinary pure-Tess compile-time functions with zero macro magic:

```tess
;; Pure-Tess comptime deriving inside `newtype ... with` (bare or with `use`)
Point = newtype struct {
    .x: I32
    .y: I32
} with
    /ops/Eq.derive Self
    /ops/Ord.derive Self
    /hash/Hash.derive Self
    /io/Format.derive Self

;; Generic conditional deriving: `Pair A B` implements `Eq` iff both `A` and `B` do
Pair = fun A: Type, B: Type -> Type.
    newtype struct {
        .first: A
        .second: B
    } with
        use /ops/Eq.derive Self
        use /io/Format.derive Self

;; Refined `impl` and compile-time `Bool` predicate constraint
doubleAdd = fun x: (T: impl /ops/Add{ .Result = Self }) -> T.
    x + x

firstNonEmpty = fun erase N: USize, xs: array N I32 -> I32 with [N > 0].
    xs[0]

;; Custom reflection helper unrolled completely at compile time
sumI32Fields = fun x: $T -> I32.
    total = local I32 0
    erase while f in /refl/fields T.
        when f.ty == I32.
            total <- total + /refl/field x f
    total

test constraints_reflection_and_deriving = fun -> () with [/ctrl/Err].
    p1 = Point{ .x = 1, .y = 2 }
    p2 = Point{ .x = 1, .y = 5 }
    /testing/expect. p1 == Point{ .x = 1, .y = 2 }
    /testing/expect. p1 < p2
    /testing/expectEqual (I32 3) (sumI32Fields p1)
    /testing/expectEqual (USize 2) (/refl/fieldCount Point)
    /testing/expectEqualStrings "Point" (/refl/typeName Point)
    /testing/expect. /refl/implements /hash/Hash Point

    pr = (Pair I32 Bool){ .first = 7, .second = true }
    /testing/expect. pr == (Pair I32 Bool){ .first = 7, .second = true }

    /testing/expectEqual (I32 14) (doubleAdd (I32 7))
    xs : array 2 I32 = [10, 20]
    /testing/expectEqual (I32 10) (firstNonEmpty 2 xs)
```

### Comptime Type Synthesis, Diagnostics & Staged Formatting

Beyond inspecting existing types, `/refl/makeStruct`, `/refl/makeEnum`, `/refl/makeUnion`, and `/refl/symbol` synthesize new types directly inside NbE from compile-time `Table`/`Pack` descriptors, while `/comptime/compileError` emits user-authored diagnostics from live comptime branches or `with [...]` predicates (remaining inert in dead branches). On top of the same staged comptime primitives, `/io/fmt`, `/io/bufFmt`, `/io/bufFmtChecked`, `/io/allocFmt`, `/io/appendFmt`, and `/io/printFmt` parse and type-check format strings completely at compile time:

```tess
Particle = struct {
    .x: F32
    .y: F32
    .mass: U32
}

;; Synthesize a Structure-of-Arrays slice layout from any struct type
SoA = fun R: Region, T: Type -> Type.
    match /refl/typeInfo T.
        .struct si => do
            erase col_fields = /refl/mapPack si.fields (fun f: /refl/FieldInfo.
                { .name = f.name, .ty = ptr R slice f.ty }
            )
            /refl/makeStruct col_fields
        _ => /comptime/compileError ("SoA requires a struct type, got " ++ /refl/typeName T)

test comptime_type_synthesis_and_staged_fmt = fun -> () with [/ctrl/Err].
    :'S do
        xs = local (array _ F32) [1.0, 2.0]
        ys = local (array _ F32) [3.0, 4.0]
        ms = local (array _ U32) [10, 20]
        soa : SoA 'S Particle = {
            .x = xs[..]
            .y = ys[..]
            .mass = ms[..]
        }
        /testing/expectEqual (U32 20) soa.mass[1]

        buf = local [U8 0] ** 64
        msg = /io/bufFmt buf[..] "p0=({:.1f}, {:.1f}) mass={:#x}" soa.x[0] soa.y[0] soa.mass[1]
        /testing/expectEqualStrings "p0=(1.0, 3.0) mass=0x14" msg
```


## Testing, Targets & FFI

### Project Structure & Build System (`package.tess`)

A Tess project is configured by a declarative `package.tess` file, a pure compile-time table evaluated directly by NbE:

```tess noplay
{
    .name = "my_app"
    .version = "0.1.0"
    .src = "src"
    .entry = "src/main.tess"
    .target = "wasm32"
    .mode = "debug"
    .deps = {
        .geom = "../geom"    ;; available as `/geom/...`
    }
}
```

Within `src/`, modules resolve package-local paths via `~/...` and sibling/parent modules via `../...`. Top-level bindings default to `protected` (visible across the current package); mark external APIs `public` and module internals `private`.

> **Custom Build Scripts (`build.tess`):** For native cached DAG build steps (`/build/*`), multi-file build packages, vendored C/C++/Cargo dependencies, deterministic code generation, and `--sandbox` Wasmtime builds, see the **[Build System Guide (`base/build`)](build-guide.md)**.

### Inline Shaders & Declarative Assets

Use the `shader.` keyword (default `.spirv32`; opt in to `shader [/attr/target .spirv64].` for `'Device` pointers) to compile SPIR-V 1.6 shaders inline inside CPU or Wasm32 modules, sharing `std140`/`std430` structs, stage interface structs (`'Input`/`'Output` structs with per-field `/attr/flat`, `/attr/noPerspective`, `/attr/location`, and `/attr/builtin` attributes that the compiler scalarizes automatically), and pure helper functions directly with host or guest code. An inline shader evaluates at compile time to a typed `/gpu/Shader` descriptor that coerces implicitly to runtime `/gpu/ShaderBlob` (and embeds into the `tess.shaders` Wasm custom section):

```tess
WaveParams = struct [/attr/std140] {
    .scale: F32
    .bias: F32
}

QuadVaryings = struct {
    .uv [/attr/noPerspective]: vec 2 F32
    .kind [/attr/flat]: U32
}

scaleWave = fun x: F32, s: F32, b: F32 -> F32.
    x * s + b

wave_compute = shader.
    params = shared 'Uniform [/attr/binding 0 0] WaveParams
    out_buf = shared 'Storage [/attr/binding 0 1] (buffer F32)
    gid = shared 'Input [/attr/builtin .globalInvocationId] (vec 3 U32)

    public compMain = fun -> () with [
        /attr/stage .compute
        /attr/workgroupSize 8 1 1
        /mem/Read 'Uniform
        /mem/Read 'Input
        /mem/ReadWrite 'Storage
        /unsafe/Transmute
    ].
        p: WaveParams = params
        idx = USize (gid[0])
        out_buf[idx] <- scaleWave (/refl/convert F32 (gid[0])) p.scale p.bias

quad_shader = shader.
    v_out = shared 'Output [/attr/location 0] QuadVaryings
    v_in = shared 'Input [/attr/location 0] QuadVaryings
    out_color = shared 'Output [/attr/location 0] (vec 4 F32)

    public vertMain = fun -> () with [/attr/stage .vertex, /mem/Write 'Output].
        v_out <- QuadVaryings{ .uv = [0.5, 0.5], .kind = 1 }

    public fragMain = fun -> () with [/attr/stage .fragment, /mem/Read 'Input, /mem/Write 'Output].
        v = v_in
        a = if v.kind == 1. 1.0 else 0.0
        out_color <- [v.uv[0], v.uv[1], 0.0, a]

test inline_shader_reflection = fun -> () with [/ctrl/Err].
    ;; Comptime reflection queries on `/gpu/Shader`
    /testing/expect. wave_compute.hasStage .compute
    /testing/expect. wave_compute.hasBinding 0 0
    /testing/expectEqual (/refl/sizeOf WaveParams) (/refl/sizeOf (wave_compute.bindingType 0 0))
    /testing/expect. quad_shader.hasStage .vertex and quad_shader.hasStage .fragment

    ;; Implicit coercion to runtime `/gpu/ShaderBlob` with embedded SPIR-V words
    blob : /gpu/ShaderBlob = wave_compute
    /testing/expect. blob.spirv.len > 5
    /testing/expectEqual (U32 0x07230203) blob.spirv[0]
```

Pure-Tess declarative data files (`*.data.tess` / `*.asset.tess`) share the same compiler and LSP, using optional leading `=` imports/constants followed by a single typed root expression with target-neutral 8-byte `/asset/RelStr`, `/asset/RelSlice T`, and `/asset/Handle T`:

```tess noplay
;; palette.asset.tess: checked against `Palette` with full `tess fmt` and `tess lsp` support
schema = ~/palette_schema

schema/Palette{
    .title = "Orbital Wave"
    .tags = ["sci-fi", "neon"]
    .shader = "res://shaders/wave.spv"
}
```

Compile data files and raw binary assets into zero-copy `.tesspack` bundles with `tess pack` (or `/build/Builder.addAssetPack`) and open them with `/asset/PackView.open` + `getTyped`, or embed them directly into `'Constant` memory with `/comptime/embedAsset "palette.asset.tess"`.

### Targets, Build Modes & C FFI

Tess compiles the same language across three target families:

- **WebAssembly (`--target=wasm32`, default):** Direct binary emission with multi-memory (distinct named regions become isolated Wasm linear memories), Wasm EH, WasmFX continuations, and SIMD128.
- **Native (`--target=native` / `x86_64` / `x86_64-windows` / `aarch64`):** Uses the self-hosted **Native SSA** backend (`granite/` + `mica/`) by default (`--backend=native`, emitting ELF64 / Mach-O 64 / COFF-PE64 object files, GNU/BSD `.a` archives, and the 100% pure-Tess native runtime directly with zero external assembler, zero `ar`, and zero runtime `cc -c` compilation, using `cc` strictly as a linker and zero `cc`/`ar` for `--emit=staticlib`) or deterministic **C11** (`--backend=c`, libc-hosted only; `--libc=none` requires `--backend=native`) with status-return unwinding and fiber support. Pure-Tess executables default to freestanding (`--libc=auto`, also `--libc=none`/`--no-libc` or `--libc=system`): direct Linux syscalls (`-nostdlib -static -no-pie`, zero shared libraries) on Linux, pure Win32 (`KERNEL32.dll` only) on Windows, and Apple `libSystem` on macOS, while automatically opting into host `libc` / dynamic loading when using `/c/*`, external native libraries (`-l`/`-L`), or `/host/dlOpen` on Linux. Produce executables (default), static archives (`--emit=staticlib`), or shared libraries (`--emit=sharedlib`, or `.kind` in `package.tess`), optionally generating a matching C11 header with `--emit-header`.
- **GPU Shaders (`--target=spirv32` / `spirv64` & inline `shader [attrs].`):** Direct SPIR-V 1.6 emission using `/gpu/*` with caught-only unwinding (`.?`, `catch`, `defer`, and checked ops inside shaders). Use inline `shader.` (default `.spirv32`) or `shader [/attr/target .spirv64].` directly inside CPU/Wasm modules to share `std140`/`std430` structs and pure math helpers, yielding a comptime-typed `/gpu/Shader` that coerces implicitly to `/gpu/ShaderBlob` and embeds in `tess.shaders` on Wasm32.
- **Declarative Assets (`*.data.tess` / `*.asset.tess`, `/asset/*`, `.tesspack`):** Write typed pure-Tess data files with optional leading `=` imports/constants and a single typed root expression using `/asset/RelStr`, `/asset/RelSlice T`, and `/asset/Handle T` (`"..."`, `[...]`, `"res://..."`). Compile sidecar zero-copy `.tesspack` bundles via `tess pack` or `/build/Builder.addAssetPack` (loaded with `/asset/PackView.open` + `getTyped`), or embed compiled data files and packs directly into `'Constant` memory with `/comptime/embedAsset`.

Foreign functions and globals are imported and exported directly with `external`:

```tess
;; Import a native C function (`external "c"/"sym"` with a function type)
c_abs = external "c"/"abs" fun x: I32 -> I32 with [/host/Interop]

;; Export an unmangled C-ABI / Wasm function (`external "c"/"sym"` or bare `"sym"` with a body)
public add = external "c"/"tess_add" fun a: I32, b: I32 -> I32.
    a + b

;; Export an unmangled `shared` global (static C symbol on native, Wasm global export on Wasm)
public counter = external "c"/"tess_counter" shared I32 0
```

And every compilation command supports three clear build modes:

| Mode | Flag | Safety Traps | Optimization |
|---|---|---:|---|
| Debug (default) | `--debug` | On (`.safe`) | Off (1-to-1 MIR/codegen) |
| Release Safe | `--release` | On (`.safe`) | Full MIR + target optimization |
| Release Fast | `--release-fast` | Off (`.unchecked`) | Full + unchecked UB fast paths |

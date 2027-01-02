# Quick Reference

Concise reference for **Tess** installation, CLI commands, syntax, operator precedence, types, attributes, conversions, effects, interfaces, and base library (`/` modules). For a guided tour see the [Walkthrough](walkthrough.md); for migration guides see [C](guides/from-c.md), [Zig](guides/from-zig.md), and [Rust](guides/from-rust.md).

## Quick Install (`tessup`)

Install the prebuilt Tess toolchain (`tess` + `base/` + `tess lsp`) via [`tessup`](https://github.com/tess-lang/tessup):

```bash title=install
# Linux & macOS
curl -fsSL https://tess-lang.dev/install.sh | sh

# Windows (PowerShell)
irm https://tess-lang.dev/install.ps1 | iex
```

## Building from Source

The compiler is self-hosted and bootstraps from a single portable C11 seed (`tess0.c.xz`) using only `cc` (linker + Stage 0 seed) and `xz`:

```bash title=bootstrap
git clone https://github.com/tess-lang/tess.git
git clone https://github.com/tess-lang/stage0.git
cd tess
mkdir -p tess-out/bin
xz -dc ../stage0/tess0.c.xz | ${CC:-cc} -std=c11 -O1 -x c - -lm -o tess-out/bin/tess-stage0
./tess-out/bin/tess-stage0 build min
./tess-out/bin/tess-min build
```

Once built, run or compile files across targets directly from the CLI:

```bash title=cli
./tess-out/bin/tess run --target=native examples/basics/hello.tess
./tess-out/bin/tess run --target=x86_64-windows examples/effects/generators.tess
./tess-out/bin/tess build --target=wasm32 --emit-abi examples/basics/interface.tess
./tess-out/bin/tess build --target=spirv32 --validate examples/shaders/sdf_raymarch.tess
./tess-out/bin/tess test --target=native --manifest package.tess
./tess-out/bin/tess build test-windows
```


## CLI, Projects & Testing

* **Project manifest (`package.tess`), lockfile (`package.lock.tess`) & declarative data files (`*.data.tess` / `*.asset.tess`):** Pure compile-time files consisting of optional pure `=` aliases/imports/constants followed by a single root expression. `package.tess` evaluates to a manifest table `{ .name = "app", .src = "src", .entry = "src/main.tess", .target = "wasm32", .kind = "exe", .deps = { .foo = "../foo", .bar = { .git = "...", .tag = "v0.2.0", .hash = "sha256-..." }, .baz = { .url = "https://.../baz.tar.gz", .hash = "sha256-..." } }, .overrides = { .bar = "../bar" }, .lint = { .style = "warn", .empty_catch = "allow" }, .mod = { ... } | "mod.data.tess" }` (`.kind` accepts `"exe"`, `"staticlib"`, or `"sharedlib"` on native targets; remote `.git`/`.url` dependencies pin canonical SHA-256 tree hashes in `package.lock.tess` and cache under `~/.tess/pkg/`; optional `.lint` configures rule/group severities for `tess lint` and `tess lsp`; optional `.mod` embeds a canonical `tess.mod` Wasm custom section; optionally links `.build = "build.tess"`). Typed `*.data.tess` / `*.asset.tess` files enforce strict data purity, accept `"..."` / `[...]` / `"res://..."` directly for `/asset/RelStr` / `/asset/RelSlice T` / `/asset/Handle T`, and compile to target-neutral zero-copy `.tesspack` bundles or `/comptime/embedAsset` constants.
* **Common commands:**
    - `tess init [dir]`: scaffold `package.tess` + `src/main.tess` (`--lib` for library)
    - `tess check [file]`: lex, parse, elaborate, lower & verify MIR (`--frontend-only` skips MIR)
    - `tess build [file]`: compile to `.wasm` (default), native executable/library (`--target=native|x86_64|x86_64-windows|aarch64`, `--backend=native|c`, `--libc=auto|none|system` / `--no-libc`, `--debug-info=none|line|full` / `-g` / `--strip`, `--emit=exe|staticlib|sharedlib`, `--emit-header[=<path>]`, `--emit-ssa[=<path>]`), or SPIR-V (`--target=spirv32|spirv64`)
    - `tess run [file] [-- args...]`: compile and run (Wasmtime on `wasm32`, direct exec on `native`, Wine on `--target=x86_64-windows` from Linux/macOS; capability flags `--allow-read`, `--allow-write`, `--allow-env`, `--allow-run`, `--allow-all` enforced on both Wasm32 and native)
    - `tess debug [bin|file.tess] [-- args...]` (alias `tess dbg`): Tess-aware native debugger (interactive Linux `ptrace` CLI/REPL with continuation/effect/region inspection and `/mica/*` disassembly, `--inspect` offline `.tess_trace`/`.tess_dbg` inspector, `--dap` Debug Adapter Protocol server for VS Code)
    - `tess test [paths...]`: run all `test`-visibility declarations in isolated processes (native default) or Wasmtime instances (`--target=wasm32`; `--filter`, `--list`, `--fail-fast`, `-j N`, `--error-format=human|short|json`)
    - `tess fmt [paths...]`: canonical lossless formatter (`--check`, `--stdout`, `--stdin`; includes blank-line spacing around multi-line indented blocks and control-flow groups)
    - `tess lint [paths...]`: built-in syntactic & semantic linter (`-A`/`--allow`, `-W`/`--warn`, `-D`/`--deny`, `--info`, `--fix`, `--fix-dry-run`, `--list-rules`, `--error-format=human|short|json`, `-Werror`, `-w`/`--watch`; includes `empty_catch`, `parenthesized_do`, and `item_order` with `--fix`; configurable via `package.tess` `.lint` and `;; tess-lint:` / `;;! tess-lint:` comment directives)
    - `tess pack -o <out.tesspack> [--root <dir>] <inputs...>`: compile `*.data.tess` / `*.asset.tess` files and raw assets into a zero-copy `.tesspack` binary bundle
    - `tess pkg <fetch|update|vendor|hash|tree|verify>`: manage hash-pinned git/tarball dependencies, `package.lock.tess`, `~/.tess/pkg/` cache, and `./vendor/` SDK exports (project flags: `--offline`, `--locked`, `--override-dep <name>=<path>`, `--vendor-dir <dir>`)
    - `tess doc [paths...]`: generate Markdown API docs and `doc-index.json` search index from `;;;` comments and elaborated signatures (`-o <dir|file>`, `--base`/`--stdlib`, `--include-protected`, `--include-private`, `--title <name>`, `--no-index`, `--index-base-url <url>`)
    - `tess search <query>`: Hoogle-style fuzzy name, type, capability-region, and effect-row search (`duckducktess`) across `doc-index.json` databases (`--index <path>`, `--pkg <name>`, `--kind <k>`, `--limit <n>`, `--json`, `--merge-index <out> <in...>`)
    - `tess dump <stage> [file]`: inspect `tokens`, `cst`, `ast`, `core`, `mir`, `wat`, `spv`, `ssa`, `c`, `abi`
    - `tess repl` / `tess watch <cmd>` / `tess bindgen` / `tess lsp` / `tess clean`
* **Build modes & debug info:**
    - `--release` (`release-safe`, default): `.safe` traps on, full MIR/target optimization, `--debug-info=line` (compact `.tess_trace` stack traces + line tables, Wasm `"name"` section)
    - `--debug`: `.safe` traps on, unoptimized 1-to-1 MIR/codegen, `--debug-info=full` (DWARF v4 / CodeView+PDB + `.tess_trace` + `.tess_dbg`, Wasm `"name"` + `.wasm.map`)
    - `--release-fast`: `.unchecked` (overflow/bounds/unreachable become UB), maximum optimization, `--debug-info=none` (zero debug overhead; override with `-g` / `--debug-info=line|full` or strip with `--strip`)
* **Built-in tests:**
    > ```tess
    > test math_basics = fun -> () with [/ctrl/Err].
    >     /testing/expect. 2 + 2 == 4
    >     /testing/expectEqual (I32 9) (3 * 3)
    > ```


## Syntax, Layout & Modules

* **Indentation & layout:** Tess uses **significant indentation** with spaces only (hard tabs are rejected). Lexical dominance is based on whole-line indentation rather than a token's column origin, and applies to multi-line juxtaposition calls.
* **Comments & shebang:** `;;` for developer comments, `;;;` for documentation comments, and an optional `#!` shebang line at byte offset `0` (e.g. `#!/usr/bin/env -S tess run`) for executable scripts.
* **Keywords & escaping:** Escaping any keyword or symbol with `\` (e.g. `\fun`, `\if`) treats it as an ordinary identifier. Keywords after `.`, `'`, or `/` (such as `.null`, `x.ptr`, `some_module/bshl`) degrade automatically to names and need no `\`.
* **Module paths:**
    - `/`: standard library, external dependencies, and compiler intrinsics (`/io/stdout`, `/str/concat`, `/ctrl/BuiltinEffects`)
    - `~/`: package-local modules rooted at `src/` (`~/bar/y`)
    - `../`: sibling and parent modules relative to the current module (`../y`)
* **Declarations & visibility:**
    - `x = 1` declares an immutable binding (with singleton interval type `1..=1`); annotate a type with `:` (`x: I32 = 1`).
    - Top-level visibility qualifiers: `protected` (default, package-visible), `public` (exported across packages and host runtimes), `private` (module-private), and `test` (module-private test entry run by `tess test`).
    - Foreign imports & exports (`external`): bodyless `external "mod"/"sym" fun ...` or `external "mod"/"sym" [attrs] Region` imports a foreign function or Wasm memory; top-level `external "c"/"sym"`, `external "wasm"/"sym"`, or bare `external "sym"` with a `fun ... . body` or `shared ...` exports an unmangled C-ABI / Wasm symbol (C-ABI exports forbid uncaught unwinding/resumptive effects).
    - Staging qualifiers: `erase` forces compile-time evaluation and erasure before runtime; `infer` (or tight-binding `$Name`) marks an implicit compile-time parameter.


## Operators, Precedence & Spacing

* **Checked arithmetic:** `+`, `-`, `*`, `/`, `%`, `^`, `bshl`, and `bshr` trap on overflow, division by zero, or invalid shift counts in `.safe` mode; use `/instr/*Checked` (unwinds `/ctrl/Reject`), `/instr/*Wrap`, or `/instr/*Sat`.
* **Logical & bitwise notes:** `not` (`25`) binds tighter than `and`/`or` (`20`) and looser than `==`/`!=`/`is` (`30`), so `not x and y` parses as `(not x) and y`. Bitwise operators are keywords (`bor`, `bxor`, `band`, `bnot`, `bshl`, `bshr`); `bnot` (`67`) sits above `band`/`bxor`/`bor` and below `bshl`/`+`/`*`, so `x band bnot mask` and `bnot align - 1` need no parens.

### Precedence Ladder

Higher numbers bind tighter. Operators with associativity `none` cannot be chained at the same precedence (e.g. `a == b == c` and `a < b < c` are syntax errors).

| Level | Name | Operators / Forms | Assoc |
|---:|---|---|---|
| `0` | `all` | Statements, delimited items | — |
| `6` | `modifier` | `public`, `private`, `protected`, `test`, `use`, `erase`, `infer` | prefix |
| `8` | `clause` | Clause floor (`where`, `with`, `until`) | — |
| `9` | `arm` | `=>` | none |
| `10` | `assignment` | `=`, `<-` | none |
| `11` | `storage` | `local`, `shared` | prefix |
| `12` | `block_dot` | `lhs. body` (trailing-dot call) | infix |
| `13` | `header` | Keyword headers (`fun`, `if`, `while`, `match`, ...) | — |
| `15` | `action` | `catch`, `orelse`, `in` | left |
| `20` | `logical` | `and`, `or` | left |
| `25` | `logical_not` | `not` | prefix |
| `30` | `equality` | `==`, `!=`, `is` | none |
| `35` | `pat_or` | `\|` (or-patterns & comptime type union `A \| B`) | left |
| `37` | `type_inter` | `&` (comptime type intersection `A & B`) | left |
| `40` | `comparison` | `<`, `<=`, `>`, `>=` | none |
| `50` | `row_mut` | `++`, `--`, `**` | left |
| `60` | `range` | `..<`, `..=` | none |
| `62` | `bit_or` | `bor` | left |
| `64` | `bit_xor` | `bxor` | left |
| `66` | `bit_and` | `band` | left |
| `67` | `bit_not` | `bnot` | prefix |
| `68` | `bit_shift` | `bshl`, `bshr` | left |
| `70` | `addition` | `+`, `-` (spaced) | left |
| `80` | `multiplication` | `*`, `%`, `/` (spaced) | left |
| `90` | `exponentiation` | `^` | right |
| `93` | `arrow` | `->` (in `fun` / `patt` signatures) | — |
| `96` | `annotation` | `:` (`!touches_right`; RHS floor `34` so `x: 0 ..< N` and `v: A \| B` need no parens) | right |
| `98` | `prefix_keyword` | `impl`, `val`, prefix `...`, constructors (`struct`, `union`, `enum`, `opt`, `ptr`, `vec`, `array`, `slice`, `buffer`, `str`, `select`) | prefix |
| `100` | `juxtaposition` | Function / type application (`f a b`) | left |
| `110` | `inline_prefix` | `+x`, `-x`, `@x` (`touches_right`) | prefix |
| `120` | `member` | `x.y`, `x/y`, `x[i]`, `x{...}`, `x(...)`, `x...`, `x.*`, `x.?`, `'Sym`, `.tag`, `$T`, `/p`, `~/p`, `../p` | left / pre / post |
| `255` | `atom` | Literals, identifiers, `\escaped`, `undefined`, `true`, `false`, `inf`, `nan`, `null`, `trap`, `unreachable` | atom |

### Spacing-Sensitive Tokens

Tess uses byte-adjacency (`L` = touches left, `R` = touches right) to disambiguate operators:

| Token | Meaning by Spacing | Examples |
|---|---|---|
| `.` | Prefix `R` = enumerant / `newtype` decl literal; Infix `L && R` = member select; Infix `L && !R` = trailing-dot block call | `.ok`, `.default`, `.fromU32 7`, `p.x`, `f a. body` |
| `/` | Prefix `R` = root scope; Infix `L && R` = path select; Infix `!L && !R` = division | `/mem/copy`, `a / b` |
| `~/`, `../` | Prefix `R` = package / parent scope | `~/util/log`, `../types` |
| `'`, `$` | Prefix `R` = symbol literal / implicit `$T` binder | `'Shared`, `ptr $R U8` |
| `@` | Prefix `R` (and `!L`) = address-of place | `@x`, `f @x y`, `@a[i]` |
| `.*`, `.?` | Postfix `L` = pointer dereference / optional unwrap | `p.*`, `p.* <- v`, `opt_x.?` |
| `+`, `-` | Prefix `R` = unary abs/neg; Infix `!L && !R` = add/sub | `-1`, `f -1`, `a - b` |
| `:` | Prefix `!L && R` = region label; Infix `!R` = type annotation | `:'Tmp do ...`, `x: I32` |
| `...` | Prefix `R` = variadic / splice; Postfix `L` = argument splat | `...Rest`, `args...`, `(f args...)` |
| `[` | Infix `L` = subscript/slice; otherwise list/row literal | `xs[i]`, `f [1, 2]` |
| `{` | Tight `L` = tight juxtaposition at `120`; otherwise table/record literal | `.ok Foo{}`, `Foo{ .x = 1 }.x`, `f { .a = 1 }` |
| `(` | Tight `L` = tight juxtaposition at `120` (passes unit/value/tuple arg); otherwise group/tuple | `.ok f()`, `f(x)(y)`, `Pair(1, 2)`, `f (a + b)` |


## Places, Pointers & Regions

* **Places (`Place R T`):** Instead of mutable declarations, Tess uses compile-time place expressions (similar to OCaml's `ref`) that compile to register/stack slots and static globals. Both storage allocators bind loosely (`11`, just above `=`/`<-`, so `x = local a + b` needs no parens):
    - `local` creates a register/stack slot in the current frame skolem or enclosing `:'Foo` region (`x = local I32 100` has type `Place R I32`).
    - `shared` creates a mutable data-segment global in region `'Shared` (`x = shared "hello"` has type `Place 'Shared ptr 'Constant array 5 [/attr/sentinel 0] U8`).
* **Aliasing, reads & writes:** Copying an unannotated place binding aliases the same storage purely (`y = x`); writing mutates it (`y <- 2`, emitting `/mem/Write R`); value-consuming expressions or type-annotated bindings (`v: I32 = x`) auto-read it (emitting `/mem/Read R`). Multiple pointers into the same region may freely alias.
* **Pointers & dereference:** Tight prefix `@x` takes a typed pointer `ptr R T` (`f @x y`, `@arr[i]`); postfix `p.*` explicitly reads or writes through a pointer (`p.* <- p.* + 1`). Field access (`p.x`), indexing (`p[i]`), and method calls (`p.m ()`) auto-dereference pointers automatically.
* **Scoped regions (`:'Foo`):** Prefixing a block or loop (`:'Scratch do ...`, `:'Outer while cond. ...`) introduces a fresh scoped `Region` that automatically discharges `/mem/Read`, `/mem/Write`, and `/mem/EndRegion` on exit, prevents local pointers from escaping (`SkolemEscape`), and doubles as a jump label for `break :'Foo` / `continue :'Outer`.

> ```tess
> bump = fun p: ptr $R I32 -> () with [/mem/ReadWrite R].
>     p.* <- p.* + 1
>
> test places_and_regions = fun -> () with [/ctrl/Err].
>     result: I32 = :'Scratch do
>         x = local I32 10
>         y = x               ;; pure place alias
>         y <- 20
>         bump @x             ;; `@x : ptr 'Scratch I32`
>         x                   ;; expected type `I32` auto-reads `x`; returning `Place` or `@x` fails with SkolemEscape
>     /testing/expectEqual (I32 21) result
> ```


## Types, Constructors & Attributes

### Primitive & Comptime Types

* **Core runtime primitives:** `()` (unit, 0 bits), `Bool` (1 bit), `Never` (bottom type, 0 bits), `Opaque` (unsized C-`void*` pointee, valid only behind `ptr`)
* **Fixed-width integers (`1..=256` bits):** `U8`, `U16`, `U32`, `U64`, `U128`, `U256`, `I8`, `I16`, `I32`, `I64`, `I128`, `I256`, `USize`, `ISize`, or arbitrary `/comptime/bitInt signed bits`
* **IEEE-754 floats:** `F16`, `F32`, `F64`, `F128`, or `/comptime/bitFloat bits`
* **Bounded interval range types (compile-time & path narrowing):**
    - Integer literals carry exact singleton ranges (`42 : 42 ..= 42`); arithmetic and control-flow path narrowing propagate intervals, and unconstrained runtime intervals shrink to the smallest fitting `bit_int`. Untyped float literals carry `f128`-precision `range_float` at comptime and default to `F32` if unconstrained at runtime (widening implicitly to `F64`/`F128` when expected).
    - Spell bounded integer or float range types directly in type position with `lo ..= hi` or `lo ..< hi` (e.g. `fun d: 0 ..= 9 -> U8`, `fun i: 0 ..< N -> T`), or via `/comptime/rangeInt lo hi` and `/comptime/rangeFloat lo hi`. Empty/inverted ranges normalize to `Never`; float `..<` and `NaN` bounds are rejected.
    - Prelude range aliases: `Nat`, `Int`, `Float`, plus the iterable `Range T` type (`lo ..< hi` / `lo ..= hi` in value position).
* **Singleton enumerants & comptime algebraic types:**
    - `Enumerant` is the supertype of singleton enumerant types; `.foo` in type position denotes the exact singleton type of `.foo` (e.g. `fun mode: .fast | .safe -> ...`).
    - Comptime type union `A | B` and type intersection `A & B` compose types at compile time (e.g. `Alignment | Nat | .page`).
* **Comptime-only types & kinds** (must be specialized/erased before runtime): `Type`, `Region`, `Place R T`, `Effect`, `Constraint`, `Attr`, `Row`, `Table`, `Pack`, `Interface`, `Instance`, `Handler`, `Module`, `Symbol`, `Layout`, `Alignment`, `Source`, `Diagnostic`, `Any`

### Composite, Sequence & Memory Constructors

Every collection/memory constructor has the uniform shape `<required leading args> [optional AttrRow] <body or elem>`:

| Constructor | Sized? | Default Form | Attributed Form | Notes |
|---|:---:|---|---|---|
| `ptr` | Yes | `ptr R P` | `ptr R [attrs] P` | Sole address- & region-bearing type |
| `str` | Yes | `str R` | — | Transparent shorthand for `ptr R slice U8` (`str 'Constant`, `str $R`) |
| `slice` | DST | `slice T` | `slice [attrs] T` | Fat pointer `{ ptr, len }` behind `ptr` |
| `buffer` | DST | `buffer T` | `buffer [attrs] T` | Thin unknown-length pointer behind `ptr` |
| `array` | Yes | `array N T` | `array N [attrs] T` | Fixed-length contiguous sequence value |
| `vec` | Yes | `vec N T` | `vec N [attrs] T` | Fixed-length SIMD vector (`vec 4 F32`) |
| `opt` | Yes | `opt T` | — | Null-pointer niche for thin `ptr`/`buffer`; tagged byte otherwise. Implicit `T <: opt T` wraps at most one level; use `val expr` for explicit wrapping (e.g. `val null : opt (opt T)`). |
| `struct` | Yes | `struct { .x: I32 = 0 }` | `struct [attrs] { ... }` | Product type with optional field defaults; tuples `(A,)`, `(A, B)` are integer-keyed structs |
| `enum` | Yes | `enum { .a, .b }` | `enum [attrs] { .a = 1 }` | Discriminated tag; explicit `= val` requires `/attr/backing` |
| `union` | Yes | `union { .i: I32, .f: F32 }` | `union [/attr/tagged] { ... }` | Untagged by default; add `/attr/tagged` or `/attr/tag E` for sum types |
| `newtype` | Yes | `newtype [private\|protected] T [with ...]` | — | Distinct nominal type wrapping `T`, with `Self` and associated methods/instances; `private`/`protected` hides the underlying representation outside its module/package |

* **Strings & Unicode:**
    - A string literal `"hi"` (or Zig-style raw `\\...` multiline string literal, joining consecutive `\\` lines with `\n`) has type `ptr 'Constant array N [/attr/sentinel 0] U8`, which coerces implicitly to `ptr 'Constant slice [/attr/sentinel 0] U8` and `str 'Constant` (`ptr 'Constant slice U8`).
    - **`_` inference holes:** `_` in type and compile-time term positions creates a fresh unification hole inferred from context (e.g. `labels : array _ str 'Constant = ["a", "b"]`, `local (array _ U8) [1, 2, 3]`, `x : opt _ = I32 42`). Unsolved `_` holes are compile errors (use `$Name` for implicit generic parameters).
    - Full **Unicode 18.0.0 UCD** support is built into `/unicode/*` with zero external dependencies: UTF-8/UTF-16 codecs (`decodeUtf8`, `encodeUtf8`, `utf8Iter`, `decodeUtf16`, `encodeUtf16`), `GeneralCategory`, XID identifier predicates (`isXidStart`, `isXidContinue`), full case mapping & folding (`toUpper`, `toLower`, `toTitle`, `caseFold`, `eqlIgnoreCase`), UAX #11 East Asian display widths (`charWidth`, `strWidth`), UAX #29 extended grapheme clusters (`graphemeIter`, `graphemeCount`), canonical combining classes, and NFD/NFC normalization (`normalizeNfd`, `normalizeNfc`). Byte-oriented and ASCII helpers live in `/str/*`.
* **Sequence projections:** `s.len` extracts length purely (for `array`, `vec`, `ptr R slice`); `s.ptr` extracts `ptr R buffer T` (preserving `/attr/sentinel`).
* **Bounds checks, full slices & unchecked buffers:** Built-in `xs[i]`, `xs[lo ..< hi]` / `xs[lo ..= hi]`, and full-range `xs[..]` on `array`/`vec`/`slice` require unsigned/non-negative indices and trap out-of-bounds in `.safe` mode (no `/ctrl/Reject`); use `/mem/getChecked` / `/mem/sliceChecked` for recoverable checks. Full-range `xs[..]` slices an entire `array`, array `Place`, `ptr R array`, or `ptr R slice` without repeating its length (emitting a zero-copy `'Constant` slice for compile-time constant arrays, and rejecting unknown-length `buffer`s), and `@const_val` yields `ptr 'Constant T` for pure compile-time constants (coercing `ptr 'Constant array N T <: ptr 'Constant slice T`). Indexing or slicing an unknown-length `ptr R buffer T` emits `/unsafe/Transmute`.

### Attribute Rows (`/attr/*`)

Attributes are first-class `Attr` values composed in unordered `Row`s (`++`, `--`, `[...Base, /attr/align 16]`). Direct attributes in `[...]` override matching keys from `...Base` splices in the same literal (desugaring via `Base -- [/attr/k _]`, including for open generic `Row` parameters), while duplicate direct keys (`[/attr/align 8, /attr/align 16]`) and conflicting merges (`RowA ++ RowB`, `[...RowA, ...RowB]`) are compile errors.

| Attribute | Applies To | Meaning |
|---|---|---|
| `/attr/align a` | `ptr` (pointee), `array`, `vec`, `struct`, `union`, `enum` (type floor) | Power-of-two byte alignment or `.page` (`/mem/Alignment/page`) |
| `/attr/bitSize n` | `ptr` (addr half), `slice` (len half) | Exact bit width (`1 <= n <= ptr_bits`) |
| `/attr/host bit_off host_bytes` | `ptr` (sized pointee) | Zig-style bit-offset pointer into a `bitpacked` host unit |
| `/attr/sentinel v` | `array`, `slice`, `buffer` | Trailing sentinel element (reads allow `0 <= i <= len`, writes `0 <= i < len`) |
| `/attr/bitpacked` | `struct` | Zero-padding bit-packed layout (`<= 256` bits) |
| `/attr/tagged` / `/attr/tag E` | `union` | Synthesized or explicit `enum` discriminant tag |
| `/attr/backing B` | `enum` | Underlying `bit_int` representation (required for explicit discriminants) |
| `/attr/abi name` | `effect` | Compiler-lowered Wasm/host boundary capability namespace (`effect [/attr/abi "ns.cap"].`) |
| `/attr/location n` / `/attr/flat` / `/attr/noPerspective` / `/attr/builtin b` | GPU `'Input`/`'Output` `shared` or `struct` fields | SPIR-V stage interface location, interpolation qualifier, or `BuiltIn` (struct-typed `'Input`/`'Output` globals auto-assign sequential locations and scalarize to per-field SPIR-V variables) |
| `/attr/target t` | `shader` | Inline shader SPIR-V target (`.spirv32` default, `.spirv64` opt-in for `'Device` BDA) |
| `/attr/naked` | `fun` (`with [...]`) | Emit a naked function without compiler prologue/epilogue (body must be `/unsafe/asm`) |
| `/attr/threadLocal` | `shared` | Emit a thread-local storage (`.tbss`/`.tdata` / Mach-O TLV) static global |
| `/attr/variadic n` | `external "c"` `fun` | C variadic FFI import with `n` fixed leading parameters |

### Value Construction & 3-Tier Conversions

* **Structs:** `Point{ .x = 1, .y = 2 }`, `MyStruct 'R { .x = 1 }`, or `Point{ .x = 1, .../refl/defaults }` to fill declared defaults; anonymous `{ .x = 1 }` fills defaults automatically when checked against an expected struct type. Saturated generic type applications chain directly with trailing `{ ... }`, `[ ... ]`, or conversion values (`MyStruct 'R {}` ≡ `(MyStruct 'R) {}`, `ArrayList 'R U8 {}`). Unspaced `Type{ ... }` binds at `120` (`member`), so `.ok Point{ .x = 1 }`, `Point{ .x = 1 }.x`, and `.ok (MyStruct 'R){}` need no outer parentheses.
* **Unions:** Explicit `Shape{ .circle = 3.0 }` (or `Shape{ .empty }` for unit payloads), or shorthand `.circle 3.0` when checked against an expected union type.
* **Arrays / vectors:** `[1, 2, 3]` (peer-resolved homogeneous `array`), `vec 4 F32 [1.0, 2.0, 3.0, 4.0]`, or repetition splat `[U8 0] ** 64`.
* **Conversions:**
    - **Tier 1 (Lossless):** Implicit widening (`U8 <: U16 <: U32 <: USize <: U64`, `I8 <: ... <: I64`, `U_w <: I_k` when `w < k`, `F16 <: F32 <: F64 <: F128`, `enum <: bit_int`, `ptr R array N T <: ptr R slice T`, `ptr R T <: ptr R Opaque`, single-level `T <: opt T`, alignment/sentinel weakening). Note `USize <: U32` and `U64 <: USize` are **never** implicit, double-nested `opt (opt T)` requires explicit `val expr` / `val p`, and `ptr R E <-> ptr R (buffer E)` is not implicit (use `/refl/bitCast` under `/unsafe/Transmute` or `s.ptr`). Use explicit type prefixing `T expr` to wrap/unwrap `newtype`s or force structural conversions.
    - **Tier 2 (Fallible / Lossy):** `/refl/convert [T] expr` (traps in `.safe` mode on out-of-range/NaN/invalid-enum) and `/refl/convertChecked [T] expr` (unwinds `/ctrl/Reject`). The target type `T` may be omitted when known from context.
    - **Tier 3 (Raw Bits & Wrapping):** `/refl/bitCast [T] expr` (equal `bitSizeOf`; pure for full-domain numeric `bit_int`/`bit_float` and `vec N` thereof, emits `/unsafe/Transmute` for invariant-crossing types such as pointers, `Bool`, `enum`, `opt`, or structs), `/instr/castWrap T expr`, `/instr/castSat T expr`, `/instr/floatToIntSat T expr`.


## Functions, Calls & Staging

* **Call syntax:**
    - Use **juxtaposition** (`f a b`; `f ()` for zero-arg calls). Saturated calls that evaluate to a `Type` or callable chain trailing juxtaposed arguments directly (`MyStruct 'R {}` ≡ `(MyStruct 'R) {}`, `MyZero () {}`, `makeAdder 10 20`; zero-arg callees still require explicit `()`). Unspaced `{...}` and `(...)` bind tightly at `120` (`member`), so `.ok Foo{}`, `Foo{ .x = 1 }.x`, `.ok f()`, and `buf.appendSlice out.slice()` need no outer parentheses (`f(a, b)` still passes a single 2-tuple `(a, b)`).
    - Indented lines act as parenthesized arguments:
        > ```tess noplay
        > f
        >     x y
        >     z w
        > ```
        > is equivalent to `f (x y) (z w)`.
    - A **trailing dot** (`.`) opens either a same-line continuation (`f. x y` ≡ `f (x y)`) or an indented `do` block passed as the final argument:
        > ```tess noplay
        > f.
        >     g x
        >     g y
        > ```
        > is equivalent to `f (do g x; g y)` (`g x` discards its value and accumulates effects; `g y` is the argument).
* **Function definitions & `using` flattening:** Omit outer parens around parameter lists, omit `()` on zero-arg functions/types (`fun.`, `fun -> Ret`, `fun with [...]`), and juxtapose trailing closures directly (`withHeap fun.`, `f a fun x. x + 1`). To flatten stacked scoped callbacks inside a block without staircase indentation, use Koka-style `using` (`using withScope a`, `using tgt = mw.withFrame fid cmd`, `using a, b = withPair x`), which desugars the rest of the enclosing block into the call's trailing `fun` argument (note: `return` inside the tail exits that closure and `break`/`continue` cannot cross it):
    > ```tess
    > add = fun a: I32, b: I32 -> I32. a + b
    > greet = fun -> () with [/host/Interop]. /io/stdout.println "hi"
    > double = fun x. x * 2    ;; inferred when checked against expected Pi type
    > ```
* **Compile-time & implicit parameters:**
    - Comptime-only kinds (`Type`, `Region`, `Row`, `Attr`, `Place R T`) are implicitly `erase` (explicit at call sites, specialized & erased before runtime)
    - `erase n: U32` forces a runtime-representable parameter to be explicit and compile-time-only
    - **Inline `$` binders (idiomatic):** Prefix an implicit parameter's **first** occurrence with `$` (`ptr $R slice $T`, `opt $T`, `ptr $Rx (Ctx $Rd Rx)`, `fun -> $O with [Clock, ...$Rest]`, `instance Format (ptr $R slice U8)`). Its kind (`Region`, `Type`, `Row`, `Nat`, etc.) is inferred from position and hoisted automatically; subsequent uses in the signature, `with` clause, and body reference `R`/`T`/`Rest` bare (writing `$R` twice binds two distinct parameters).
    - Leading `$T: Type` / `infer T: Type` and parenthesized `(R: Region)` remain valid when you want an explicit kind annotation or upfront binder.
    - Inline constraints: `fun x: (T: impl /ops/Add) -> T. x + x`, refined `impl /ops/Add { .Result = Self }`, row-subsumed `impl /io/Format { .Effects <= [/mem/Read R] }`, multi-bound `impl [/io/Format, /ops/Eq]`, or structural `impl { .len: fun Self -> USize }`
    - Functional constraints in `with [...]`: associated type equality (`(/ops/Add T).Result == T`), row subsumption (`(/io/Format T).Effects <= [/mem/Read R]`), compile-time `Bool` predicates (`N > 0`, `2 * (N + 1) >= 2`, `/math/isPowerOfTwo N`, automatically entailed via sound `I256` interval arithmetic and linear-difference cancellation over variable types and active predicates), and mapped packs (`...(/refl/mapRow (/refl/fields T) (fun f. /ops/Eq f.ty))`)
* **Block-level comptime:** `erase k = expr` forces compile-time NbE evaluation inside a block so `k` can be used in types or array lengths.
* **Defaulted trailing parameters:** Function definitions (including `newtype` methods and recursive SCC functions) may declare pure compile-time default expressions on strictly trailing explicit parameters (`fun text: str $R, desc: LabelDesc = {} -> ElementId.`, `fun a: I32, b: I32 = 10 -> I32.`). Defaults require a type annotation (unless checked against an expected `Pi` type), may reference earlier comptime/implicit parameters (not earlier runtime parameters or runtime effects), cannot be combined with variadic `...args` or `infer` parameters, and live on the function definition rather than its `Pi` type (erased when passing a function value or taking a thin function pointer `@f`). Calling an all-defaulted function or receiver-only method with `()` (`f ()`, `x.m ()`) fills all defaults when the leading parameter is not `()`.
* **Variadics:** `fun ...I: Pack, ...args: I -> ...` with postfix splat `f args...` (also splats `()`, tuples `(T,)`/`(A, B)`, and fixed arrays/vecs into fixed-arity and variadic calls). `Pack` is an ordered positional comptime sequence (`[A, ...Rest, B]`). Fully monomorphized at compile time.
* **Closures & function pointers:**
    - Runtime closures are non-escaping stack-allocated `{ fn_idx, env_ptr }` pairs (cannot escape via `return`, `unwind`, `shared`, or outer regions)
    - Non-capturing functions coerce to thin C-ABI function pointers `ptr R (fun (...) -> Ret with [...])` (or take `@my_fn : ptr 'Constant (fun ...)`). Thin function pointers are **invariant** in parameter and return types (only code-region widening `'Constant -> 'Constant | 'C` applies).
* **Methods & UFCS:** Definitions inside `newtype ... with` are callable as `x.method a b` (`x.method ()` for receiver-only methods). The compiler automatically adjusts receivers (`@x` for `ptr R Self` params, auto-read/`x.*` for by-value `Self` params, direct pass for `Place R Self`).


## Control Flow & Pattern Matching

* **Conditionals & branchless select:**
    - `if cond. then_expr else else_expr`: returns `peer(T_then, T_else)` in value position; in discarded statement position (non-last block statements, `when`/`unless`/`while`/`loop`/`defer` bodies) and `-> ()` block tails, heterogeneous branches (and tail calls / `using` blocks) discard to `()` (or `Never` when all branches diverge) without weakening strict `T <: ()` checking for literals, variables, `return`, annotations, or parameters
    - `when cond. body` / `unless cond. body`: single-branch guards returning `()`
    - Comma-separated header conditions (`when a or b, c or d.`, `if x is val v, v > 0.`) act as conjunctions that compose with `or` and `is` bindings without parentheses
    - `select cond a b`: eager branchless select on `Bool` (scalar) or `vec N Bool` (SIMD lane-wise); does not path-refine since both operands execute
    - **Path-sensitive refinement:** `if`, `when`/`unless` (including fallthrough after diverging guards), `match`, short-circuit `and`/`or`, `while`, and `loop ... until` refine immutable variables' dependent types (`expected`, `return`, and dependent bindings) and `range_int` bounds via NbE, with comptime dead-arm folding in MIR
* **Loops:**
    - `while cond. body [else else_expr]`: pre-tested loop
    - `while x in iter. body [else else_expr]`: iterates `array`, `vec`, `Range`, or `ptr R slice` (adds `/mem/Read R`)
    - `erase while x in iter. body [else else_expr]`: compile-time unrolled loop over a comptime `Pack` (`/refl/fields T`, `/refl/variants T`), array, or integer range; typechecked once at definition time with witness entailment & effect lifting from enclosing `/refl/mapRow`, then unrolled into straight-line MIR with zero runtime loop overhead
    - `loop body [until cond] [else else_expr]`: post-tested loop (`Never` if no `until` and no `break`)
    - `while` without `else` returns `opt T` if `break v` supplies a non-unit value (`null` on exhaustion), else `()`
    - Prefix any loop or `do` block with a scoped region label (`:'Outer while ...`) to target it with `break :'Outer [val]` / `continue :'Outer`
* **Diverging & optionals:**
    - `return [expr]`, `break [:'L] [expr]`, `continue [:'L]`, `unwind [payload]`, `trap` (always traps), `unreachable` (traps in `.safe`, UB in `.unchecked`): all have type `Never`
    - `opt_x.?` unwraps `opt T` → `T` (unwinding `/ctrl/Reject` if `null`)
    - `opt_x orelse fallback` lazily evaluates `fallback` (value or diverging jump like `return null` / `break`) if `opt_x` is `null`
* **Pattern matching (`match`, `is`, `patt`):**
    - `match scrutinee.` arms are checked top-to-bottom and **must be exhaustive** (Maranget checking across `Bool`, `opt`, `enum`, tagged `union`, `struct`/tuples, `()`)
    - Patterns: `_`, `x`, `()`, `(p0, p1)`, `true`/`false`, `null`, `val p`, `.tag`, `.tag p`, ints/codepoints/strings/symbols, `{ .f = p }`, or-patterns `p1 | p2`, and custom `patt` extractors
    - `expr is pat` returns `Bool`; pattern bindings thread left-to-right across `and` chains (or comma-separated `if`/`when`/`while` headers) without parens:
        > ```tess noplay
        > when lookup k is val v, v > 0.
        >     process v
        > ```

### First-Class Pattern Extractors (`patt`)

* **Definition & type:** `patt x: In -> Out [with [Effs]]. body` has type `patt In -> Out [with [NonRejectEffs]]`.
    - Signal match failure either by returning `opt Out` (`null` on mismatch) or by declaring `with [/ctrl/Reject]` and calling `unwind ()` (or `x.?`).
    - Match failure is discharged automatically by `match` and `is`; any other declared effects propagate to the matching site.
* **Composition & usage:**
    - Use extractors directly in `match` arms and `is` guards, nesting them inside `val`, structs, tuples, unions, or other extractors (`val Positive (DivBy 3 q) => ...`).
    - Unit-output extractors (`-> opt ()` or `-> () with [/ctrl/Reject]`) act as zero-binder predicates (`IsZero => 0`).
    - Parameterized extractor factories are ordinary functions returning `patt In -> Out`, and higher-order functions can accept `p: patt In -> Out`.
    - Comptime-closed `patt`s specialize directly with zero closure overhead; capturing local `patt`s are non-escaping stack-allocated closures.

> ```tess
> Positive = patt x: I32 -> I32 with [/ctrl/Reject].
>     if x > 0. x else unwind ()
>
> DivBy = fun d: I32 -> (patt I32 -> I32).
>     patt x: I32 -> opt I32.
>         if (x / d) * d == x. x / d else null
>
> classify = fun a: opt I32 -> I32.
>     match a.
>         null => 0
>         val Positive (DivBy 3 q) => q * 10
>         val Positive p => p
>         val _ => -1
> ```


## Algebraic Effects, Handlers & `defer`

Effects are first-class `effect` interfaces tracked in unordered, open effect rows (`with [Eff1, ...Rest]`). Every function body's inferred effects must be subsumed by its declared `with [...]` row (frame-local `Frame#N` and `'Constant` reads discharge automatically).

### Four Cost-Stratified Classes

1. **Zero-cost capability effects** (`/mem/Read R`, `/mem/Write R`, `/mem/EndRegion R`, `/host/Interop`, `/unsafe/Transmute`): statically verified, completely erased before runtime. `/unsafe/Transmute` is **not** in `/ctrl/BuiltinEffects` and must be explicitly propagated (`with [/unsafe/Transmute]`) or discharged via `/unsafe/eraseAction`; it is required by invariant-crossing `/refl/bitCast`, untagged `union` field reads/writes/`@u.v`/`/refl/field`/`/refl/fieldPtr`, and unchecked `buffer[i]` / `buffer[lo ..< hi]` indexing/slicing.
2. **Abort / exception effects (`-> Never`)** (`/ctrl/Unwind E`, `/ctrl/Reject`, `/ctrl/Err`, or `effect` ops returning `Never`): lowered directly to native Wasm EH (`try_table`/`throw`) on `wasm32`, status-return unwinding with a cold thread-local payload sideband on native (`native`/`c`), or caught-only `Private`-state unwinding on SPIR-V (`spirv32`/`spirv64`; entry points must catch all unwinds). Unwind and abort payload types are statically bounded to `<= 256` bytes across all targets (pass larger payloads via pointer/box).
3. **Tail-resumptive effects** (`effect` ops returning a non-`Never` type): called like normal functions (`Counter.next ()`), lowered via direct evidence-passing with zero stack switching. Annotating an `effect` header with `[/attr/abi "ns.cap"]` (`effect [/attr/abi "app.log"].`) opts it into compiler-lowered Wasm boundary imports (tail-resumptive FFI-safe ops only; region-polymorphic `$R` ops specialize per Wasm memory index as `op` for default memory and `op$memN` for non-default memories, recorded in `.tess-abi.json` Schema v2 and embedded in the `tess.abi` Wasm custom section; metadata-only on native).
4. **One-shot (affine) delimited continuations** (`effect` ops ending in `k: /ctrl/Cont Reply $R -> R`): invoked directly (`(Yield T).emit v`), handled with an unannotated, directly callable affine continuation `k : /ctrl/Cont Reply Result` (`k reply`), lowered directly to WasmFX stack switching (or native fibers). Suspend payloads, reply types, body results, and bound frames are statically bounded to `<= 256` bytes across all targets.

### Handling (`where`, `catch`) & Scope Exit (`defer`)

> ```tess
> Counter = effect.
>     next : fun -> U32
>
> runCounter = fun f: fun -> U32 with [Counter] -> U32.
>     n = local U32 0
>     do f () where
>         Counter.next () => do
>             cur: U32 = n
>             n <- cur + 1
>             cur
> ```

* **`where` arms:**
    - `Eff.op arg => expr` (abort or tail-resumptive; use `=> do` for multi-line arm bodies)
    - `Eff.op arg k => expr` or `Eff.op => handler_fn` (resumptive `/ctrl/Cont` op; `k : /ctrl/Cont Reply Result` is directly callable and may be invoked at most once per path)
    - `/ctrl/Unwind u => expr` (binds payload when body has 1 unwind type) or `/ctrl/Unwind _ => fallback` (catches all unwinds)
    - `/ctrl/Return o => expr` (transforms normal completion; runs outside sibling unwind handlers)
    - `instance Iface T. ...` or a bare `Instance` expression (`my_inst`, `/ops/Eq.derive T`) (locally installs an interface instance for the body)
    - Bare handler/runner values (evaluated top-to-bottom = outermost-to-innermost, composable with inline `=>` arms): `.run`-method handlers (`/c/c_allocator`, `/mem/systemAllocator 'C`, `/time/host_clock`, `/fs/hostFsRead 'C`, `arena`, `@step_clock`), runner functions (`/thread/onMainThread`), and partial runner/method calls (`stream.runOut 'Log`, `renderer.runTextShaper`, `withStyleSheet sheet`)
    - `return` inside a `where` handler arm is **arm-local** (exits that arm, not the enclosing function)
* **`catch` sugar:** `expr catch fallback` is shorthand for `do expr where /ctrl/Unwind _ => fallback`.
* **Unified `defer` (LIFO order):**
    - `defer block`: runs on **all** exits (normal, `break`, `continue`, `return`, `unwind`, abandoned continuations)
    - `return defer block`: runs on `return` exits only
    - `unwind defer block` / `unwind ErrType defer block`: runs on `unwind` (or matching unwind type) and when an unresumed one-shot `/ctrl/Cont` is abandoned
    - Non-local `return`, `break`, `continue`, and uncaught unwinding/abort/resumptive effects escaping a `defer` body are statically rejected (nested loops/lambdas inside `defer` may still `break`/`return` locally); suspending does not trigger `defer` unless the continuation is abandoned

### Concurrency & Async (`/thread/*`, `/async/*`)

* **Native threads & synchronization (`/thread/*`):**
    - Hardware atomics (`Atomic T` with `MemoryOrder`, `compareExchange`, `fetchAdd`/RMW, `atomicFence`) and futex-backed synchronization (`Mutex T`, `RwLock T`, `Condvar`, `Once`, `Barrier`, `Semaphore`, bounded MPMC `Channel R T`).
    - OS threads via `/thread/spawn` (`JoinHandle Ret`) and region-checked scoped threads via `/thread/scope` (`Scope R Borrow`), which safely borrow enclosing stack regions and join all workers before scope exit.
    - **Compile-time thread affinity:** `/thread/Affinity Tag` (e.g., `/thread/Affinity 'Main` discharged via `/thread/onMainThread` or `spawnAffined`) is a zero-cost capability effect that statically prevents calling main-thread-only APIs (such as windowing/UI) from background threads.
* **Colorless cooperative async (`/async/*`):**
    - Built directly on Tier 4 one-shot `/ctrl/Cont` continuations via the `/async/Async` effect: any function declaring `with [/async/Async]` can call `/async/yieldNow`, `/async/sleep`, `/async/waitReadable`, `/async/waitWritable`, or `/async/withTimeout` without `async`/`await` syntax or function coloring.
    - Drive async computations with `/async/blockOn` (which preserves the caller's `/thread/Affinity`), compose OS readiness polling with non-blocking `Pipe` and `Poller` (`epoll`/`kqueue`), coordinate structured concurrent tasks with `/async/nursery` (auto-cancelling siblings and running `unwind defer` cleanups on error), `/async/join2`, `/async/race`, and offload blocking work to `ThreadPool R`.


## Interfaces & Instances

* **Interfaces** are pure generative first-class expressions bound with `=` (parameterless `interface.` always binds `Self : Type`; explicit headers like `interface Self: Region.` or `interface F: (fun Type -> Type).` accept any comptime kind or `Pi` type):
    > ```tess
    > Show = interface.           ;; implicit Self: Type
    >     show : fun self: Self -> ptr 'Constant slice U8
    >
    > Ord = interface with [/ops/Eq Self].
    >     lt : fun a: Self, b: Self -> Bool
    >     gt = fun a: Self, b: Self -> Bool. lt b a
    > ```
* **Associated types & GATs:** Interfaces may declare associated metadata (`Type`, `Row`, `Region`, `Effect`, `Attr`, `Symbol`, etc.) and Generic Associated Types / comptime constructors (`Rebind : fun Type -> Type`, `Ref : fun Region -> Type`, `ReadEffs : fun Region -> Row`), elaborated in interface declaration order before method signatures; `Self : Type` + GATs is the idiomatic pattern for container- and region-polymorphic interfaces.
* **Instances** are first-class values (`instance [params...] Iface Args... [with [prereqs...]]. defs`), statically resolved and monomorphized with zero vtable overhead.
* **Orphan-free 3-tier resolution** (no ambient module-exported unnamed instances):
    1. **Innermost lexical scope:** explicit `use inst` (block-local or module-private top-level), `where instance ...`, in-scope `with [Iface ...]` / `impl` witnesses, and superinterface entailment.
    2. **Target `newtype`'s `with` scope:** default unnamed instances where `Self` is a direct argument.
    3. **Target `interface`'s `with` scope & built-in `/ops/*` primitive instances.**
* **Compile-time instance deriving:** Standard derivers are ordinary pure-Tess comptime functions returning `Instance` values, invoked inside `newtype ... with` (bare `/ops/Eq.derive Self` or `use /ops/Eq.derive Self`, preserving `Self` ownership and duplicate checks) or in any lexical block via `use /ops/Eq.derive PlainStruct`. Built-in derivers: `/ops/Eq.derive` (`deriveEq`), `/ops/Ord.derive` (`deriveOrd`), `/hash/Hash.derive` (`deriveHash`), and `/io/Format.derive` (`deriveFormat`), supporting structs, tagged unions, enums, newtypes, generic conditional deriving, and effect propagation.
* **Canonical `/ops/*` interfaces** (arity-1 `Self : Type`, with symmetric bidirectional operand checking for check-sensitive forms like `.default`, `.some 5`, `{ .x = 1 }`, `[1, 2]`; all accept associated `Result` and `Effects = []`):
    - Arithmetic: `Add` (`+`), `Sub` (`-`), `Mul` (`*`), `Div` (`/`), `Rem` (`%`), `Pow` (`^`), `Neg` (`-x`), `Abs` (`+x`)
    - Logical: `Not` (`not`), `And` (`and`), `Or` (`or`)
    - Bitwise & shifts: `BitNot` (`bnot`), `BitAnd` (`band`), `BitOr` (`bor`), `BitXor` (`bxor`), `Shl` (`bshl`), `Shr` (`bshr`)
    - Comparison & indexing: `Eq` (`==`, `!=`), `Ord` (`<`, `<=`, `>`, `>=`), `Index` (`xs[i]` via `getChecked` + default trapping `get`)


## Low-Level & Inline Assembly

Tess exposes typed inline assembly (`/unsafe/asm`), naked functions (`/attr/naked`), thread-local globals (`/attr/threadLocal`), hardware atomics (`/instr/atomic*`), and compile-time target queries (`/comptime/targetOs`, `/comptime/targetArch`, `/comptime/noLibc`) directly in-process via `mica/` and `granite/`, with no external assembler.

### Inline Assembly (`/unsafe/asm`)

Unlike GCC/Rust string-list inline assembly, Tess inline assembly takes an explicit **return type** and a single **specification table**, and emits `/unsafe/Transmute` (which must be propagated in `with [/unsafe/Transmute]` or discharged with `/unsafe/eraseAction`):

> ```tess noplay
> ;; Single output with fixed register constraints (Linux x86_64/aarch64 syscall)
> sys1 = fun n: I64, a1: I64 -> I64 with [/unsafe/Transmute].
>     if /comptime/targetArch == .x86_64.
>         /unsafe/asm I64 {
>             .template = "syscall"
>             .outputs = { .r = "=rax" }
>             .inputs = { .n = ("rax", n), .a1 = ("rdi", a1) }
>             .clobbers = ["rcx", "r11", "memory"]
>         }
>     else
>         /unsafe/asm I64 {
>             .template = "svc #0"
>             .outputs = { .r = "=x0" }
>             .inputs = { .n = ("x8", n), .a1 = ("x0", a1) }
>             .clobbers = ["memory"]
>         }
>
> ;; Allocatable register operands (`"=r"` / `"r"`) and `{name}` substitution
> addAsm = fun a: U64, b: U64 -> U64 with [/unsafe/Transmute].
>     /unsafe/asm U64 {
>         .template = "mov {out}, {x}; add {out}, {y}"
>         .outputs = { .out = "=&r" }
>         .inputs = { .x = ("r", a), .y = ("r", b) }
>         .clobbers = ["cc"]
>     }
>
> ;; Multiple outputs return a struct whose fields match `.outputs` keys
> RdtscPair = struct { .lo: U64, .hi: U64 }
> rdtsc = fun -> RdtscPair with [/unsafe/Transmute].
>     /unsafe/asm RdtscPair {
>         .template = "rdtsc"
>         .outputs = { .lo = "=rax", .hi = "=rdx" }
>     }
> ```

* **Specification table fields:**
    - `.template` *(required)*: compile-time string of instructions separated by `;` or `\n` (Intel syntax on `x86_64`, standard AAPCS64 syntax on `aarch64`). Substitute named operands and symbols with `{name}`; local numeric labels (`1:` with `1f` / `1b` branch targets) are supported.
    - `.outputs`: optional table `{ .name = "=constraint", ... }`. Constraints begin with `=` (add `&` for early-clobber, e.g. `"=&r"`): `"=r"` (any GPR), `"=f"` (any FPR/XMM), or a fixed register name (`"=rax"`, `"=rdx"`, `"=xmm0"`, `"=x0"`, `"=v0"`, ...).
    - `.inputs`: optional table `{ .name = ("constraint", expr), ... }`. Constraints are `"r"` (any GPR), `"f"` (any FPR/XMM), `"i"` (compile-time integer immediate), or a fixed register name (`"rdi"`, `"rsi"`, `"x8"`, ...). Input expressions must have scalar or pointer type.
    - `.symbols`: optional table `{ .name = target, ... }` binding `{name}` to a function, `external "c"` symbol, `shared` global, or raw symbol name string (`"my_c_sym"`) for direct `call`/`bl`/RIP-relative relocations.
    - `.clobbers`: optional list of compile-time strings naming clobbered GPRs/FPRs, `"memory"` (compiler memory barrier), or `"cc"` / `"flags"`.
    - `.volatile`: optional compile-time `Bool` (defaults to `true`, preventing reordering or dead-code elimination).
* **Return type mapping (`RetType` in `/unsafe/asm RetType { ... }`):**
    - **0 outputs:** `()` or `Never` (inside `[/attr/naked]` functions, any declared return type is accepted).
    - **1 output:** a scalar/pointer type directly, or a single-field struct `{ .out_name: T }`.
    - **2+ outputs:** a struct whose field names match every key declared in `.outputs`.

### Naked Functions (`[/attr/naked]`) & Thread-Local Storage

* **Naked functions:** Add `/attr/naked` to a function's `with [...]` row to omit the compiler prologue and epilogue. The body must be `/unsafe/asm` (or `if /comptime/...` branches selecting `/unsafe/asm`) and cannot declare `.inputs` or `.outputs`: parameters and return values live directly in the target ABI registers:
    > ```tess noplay
    > entryStub = external "c"/"my_entry" fun -> () with [/attr/naked, /unsafe/Transmute].
    >     /unsafe/asm () {
    >         .template = "xor rbp, rbp; mov rdi, r12; call {tramp}; ud2"
    >         .symbols = { .tramp = "my_trampoline" }
    >     }
    > ```
* **Thread-local globals:** `shared [/attr/threadLocal] T init` emits a per-thread static global (ELF `.tbss`/`.tdata`, COFF `.tls$`, Mach-O `__thread_vars` TLV).


## Base Library & Intrinsics

Browse the full generated API documentation in the **[Base Library API Reference](base/index.md)** (generated via `tess doc --base`).

* **Lexical Prelude (always in scope):** Kinds (`Type`, `Region`, `Place`, `Effect`, `Constraint`, `Attr`, `Row`, `Table`, `Pack`, `Interface`, `Instance`, `Handler`, `Module`, `Symbol`, `Layout`, `Alignment`, `Source`, `Diagnostic`, `Any`), `Bool`, `Never`, `Opaque`, `U8..U256`, `I8..I256`, `USize`, `ISize`, `F16..F128`, `Nat`, `Int`, `Float`, `Range`, `Enumerant`, `Selection`.

| Namespace | Highlights |
|---|---|
| **`/instr/*`** | Explicit-type low-level ops (`add`/`sub`/`mul`/`div`/`rem`/`neg`/`abs`/`mulAdd`, `*Checked`, `*Wrap`, `*Sat`, `min`/`max`/`floor`/`round`/`ceil`/`trunc`/`sin`/`cos`/`tan`, `bitAnd`/`bitOr`/`bitXor`/`bitNot`/`rotl`/`rotr`/`clz`/`ctz`/`popcnt`, `shl`/`shr`/`*Checked`/`*Wrap`, `castWrap`/`castChecked`/`castSat`/`intToFloat`/`floatToInt*`, hardware atomics `atomicLoad`/`atomicStore`/`atomicXchg`/`atomicRmw`/`atomicCas`/`atomicFence`, low-level `trap`/`unreachable`/`frameAddress`/`returnAddress`, Wasm `wasmHeapBase`/`wasmMemorySize`/`wasmMemoryGrow`) |
| **`/refl/*`** | `sizeOf`, `bitSizeOf`, `alignOf`, `offsetOf`, `bitOffsetOf`, `layoutHash`, `strify`, `symbol`, `convert`, `convertChecked`, `bitCast`, `defaults`, `TypeInfo`/`FieldInfo`/`VariantInfo`, `typeInfo`, `typeName`, `fields`, `variants`, `underlying`, `implements`, `mapRow`, `packLen`, `packGet`, `toPack`, `mapPack`, `packFold`, `tableKeys`, `tableHas`, `tableGet`, `tablePut`, `mapTable`, `asSymbol`, `asInt`, `makeStruct`, `makeEnum`, `makeUnion`, `buildVec`, `buildArray`, `buildStruct`, `field`, `fieldPtr`, `asVariant`, `makeVariant`, `tagName`, `fieldCount`, `variantCount`, `hasField`, `fieldConstraints`, `variantConstraints` |
| **`/attr/*`** | `align`, `bitSize`, `host`, `sentinel`, `bitpacked`, `tagged`, `tag`, `backing`, `std140`, `std430`, `scalar`, `stage`, `workgroupSize`, `location`, `binding`, `builtin`, `pushConstant`, `flat`, `noPerspective`, `minPages`, `maxPages`, `abi`, `target`, `naked`, `threadLocal`, `variadic` |
| **`/ops/*`** | Operator interfaces (`Add`..`Index`), pure-Tess derivers (`Eq.derive`/`deriveEq`, `Ord.derive`/`deriveOrd`), and universal `/ops/swizzle` over vectors, arrays, structs, tuples, tables, and packs defined in `base/ops.tess` |
| **`/unsafe/*`, `/comptime/*`** | `/unsafe/Transmute`, `/unsafe/eraseAction`, `/unsafe/asm`, `/comptime/compileError`, `/comptime/SourceLoc`, `/comptime/srcLoc`, `/comptime/bitInt`, `/comptime/bitFloat`, `/comptime/rangeInt`, `/comptime/rangeFloat`, `/comptime/embedFile`, `/comptime/embedAsset`, `/comptime/targetOs`, `/comptime/targetArch`, `/comptime/noLibc`, `/comptime/enableDl`, `/comptime/enableFibers` |
| **`/ctrl/*`** | `Unwind`, `Return`, `Cont`, `Error`, `Reject`, `Err` (`Unwind Error`), `Failure`, `BuiltinEffects`, `fail`, `assert`, `branchHint`, `Result E T`, `try`, `Some` (`patt`), `State T`, `Fail E`, `Yield T` |
| **`/mem/*`** | `Read R`, `Write R`, `ReadWrite R`, `EndRegion R`, `Alignment/page`, `move`/`moveChecked`, `Map/*`, `len`, `isEmpty`, `copy`, `copyFromBytes`, `fill`, `eql`, `startsWith`, `endsWith`, `indexOf`, `sort`, `BoundedArray T N`, `VArray R T N`, `ArrayList R T` (`fromSlice`, `clone`), `HashMap R K V`, `SlotMap R T` (`SlotHandle`), `BitSet R`, `FreeListAllocator R`, `WasmAllocator`, `SystemAllocator R` / `systemAllocator R` / `system_allocator` (freestanding OS heap), `rtAllocRaw`/`rtFreeRaw`, `StringInterner R` |
| **`/math/*`** | Cross-platform deterministic float math (`pi`, `tau`, `e`, `frac_pi_2`, `ln2`, `sqrt2`, `min`, `max`, `minPropagate`, `maxPropagate`, `clamp`, `abs`, `floor`, `ceil`, `round`, `roundEven`, `trunc`, `rem`, `fma`, `sqrt`, `rsqrt`, `sin`, `cos`, `tan`, `sincos`, `asin`, `acos`, `atan`, `atan2`, `exp`, `exp2`, `expm1`, `log`, `log2`, `log10`, `log1p`, `pow`, `cbrt`, `hypot`, `sinh`, `cosh`, `tanh`, `copysign`, `ldexp`, `frexp`, `nextAfter`, `canonicalize`, `canonicalizeZero`, `totalCmp`, `totalEq`, `totalHash`, `DetF32`, `DetF64`), SIMD linear algebra (`Vec2`..`UVec4`, `Mat2`..`Mat4`, `Quat`), and integer helpers (`divCeil`, `gcd`, `lcm`, `isPowerOfTwo`, `log2Int`, `nextPowerOfTwo`, `minInt`, `maxInt`) |
| **`/fixed/*`** | Freestanding pure-integer fixed-point math (`Fixed S Frac`, `Q16_16`, `Q24_8`, `Q2_30`, `Q32_32`, `Q48_16`, `UQ16_16`, `UQ32_32`, `convert`/`convertChecked`/`convertSat`, trapping/`*Sat`/`*Wrap`/`*Checked` arithmetic, float-free `I128`/`U128` Q2.62 `sqrt`/`rsqrt`/`hypot`/`sin`/`cos`/`tan`/`sincos`/`atan`/`atan2`/`asin`/`acos`/`exp`/`exp2`/`log`/`log2`/`pow`, pure-integer `/io/Format` & `/hash/Hash`) and fixed-point linear algebra (`Vec2`, `Vec3`, `Vec4`, `Quat`, `Vec*Q16`, `Vec*Q32`, `Vec*Q48`, `QuatQ16`, `QuatQ32`) |
| **`/bits/*`** | `bshlWrap`, `bshrWrap`, `rotl`, `rotr`, `clz`, `ctz`, `popcnt`, `alignUp`, `hasFlag`, `hasAllFlags`, `clearFlag`, endian & LEB128 codecs (`readLeU*`/`writeLeU*`/`readBeU*`/`writeBeU*`, `appendLeU*`/`appendBeU*`, `appendUleb128`/`appendSleb128`, `ByteReader R`) |
| **`/hash/*`** | `Hash` interface + `Hash.derive`/`deriveHash`, FNV-1a (`fnv1aBytes`, `fnv1aConst`, `fnv1aValue`, `mixU64`), call-site `SourceLoc` UID generators (`uid`, `uidWith`, `uidLabel`, `uidFromLoc`), SHA-256 (`Sha256`, `sha256Bytes`, `sha256Hex`) |
| **`/str/*`** | `concat` (region-allocated), `len`, `isEmpty`, `eql`, `cmp`, `startsWith`, `endsWith`, `indexOf`, `indexOfByte`, `contains`, ASCII & hex helpers (`isDigit`, `isHexDigit`, `hexDigitLower`/`Upper`, `parseHexDigit`, `toLower`, ...), `trim*`, `parseU32`/`U64`/`I32`/`I64`/`HexU64`/`HexU64Prefixed`/`F64` (`with [/ctrl/Reject]`), `formatInt`/`UInt`/`Hex`/`HexUpper`/`RadixU64`/`RadixU256`/`I256`/`U256`/`F64`/`F64Fixed`/`F64Exp` |
| **`/unicode/*`** | Official Unicode 18.0.0 UCD: UTF-8/UTF-16 (`decodeUtf8`, `encodeUtf8`, `utf8Iter`, `utf16Len`, `decodeUtf16`, `encodeUtf16`), `GeneralCategory`, `isXidStart`/`Continue`/`Whitespace`/`Control`, `toUpper`/`Lower`/`Title`/`caseFold`/`eqlIgnoreCase`, UAX #11 `charWidth`/`strWidth`, UAX #29 `graphemeIter`/`graphemeCount`, `combiningClass`, `normalizeNfd`/`normalizeNfc` |
| **`/io/*`** | `Format` (+ `Format.derive`/`deriveFormat`), compile-time-checked formatting (`fmt`, `fmtLine`, `bufFmt`, `bufFmtChecked`, `allocFmt`, `appendFmt`, `printFmt`, `printlnFmt`), `printVal`/`printlnVal`, `toStringAlloc`, split stream effects `In Tag`/`Out Tag` (`'Stdin`, `'Stdout`, `'Stderr`, `'Log`, `'Fmt`), `BufReader`/`BufWriter`, `ArrayListWriter`, `FixedBufferStream`, `stdin`/`stdout`/`stderr`, `print`/`println` |
| **`/fs/*`** | Split capability effects `FsRead R` / `FsWrite R`, `FileReader`/`FileWriter`, `withReader`/`withWriter`, `stat`, `lstat`, `exists`, `readFile`, `writeFile`, `mkdir`, `rename`, `remove`, `removeTree`, `pathJoin`/`Dirname`/`Basename`/`Extension`, `HostFsRead`/`Write`, `MemoryFs` |
| **`/process/*`** | `Process R` effect, `Command R` builder (`.arg`, `.setCwd`, `.setEnv`, `.run`, `.runCapture`), `HostProcess`, `MockProcess` |
| **`/time/*`** | `I128`-backed `Duration`, `Instant`, `Timestamp` (Unix epoch ns), `Clock`/`WallClock` effects (`now`, `elapsed`, `wallNow`, `wallNowNs`), `HostClock`, `HostWallClock`, `FixedClock`, `FixedWallClock`, `StepClock` |
| **`/thread/*`** | Lock-free `Atomic T` (`MemoryOrder`, `CasResult`, `atomicFence`), futex-backed `Mutex T`, `RwLock T`, `Condvar`, `Once`, `Barrier`, `Semaphore`, bounded MPMC `Channel R T`, `ThreadId`, `JoinHandle Ret`, `spawn`, `spawnAffined`, `Scope R Borrow` / `scope`, compile-time `Affinity Tag` effect + `onMainThread` |
| **`/async/*`** | Colorless `Async` `/ctrl/Cont` effect (`yieldNow`, `sleep`, `sleepUntil`, `waitReadable`, `waitWritable`, `withTimeout`), `blockOn` (preserves caller `Affinity`), non-blocking `Pipe` & `Poller` (`epoll`/`kqueue`), structured `Nursery R` / `nursery`, `race`, `join2`, `ThreadPool R` |
| **`/net/*`** | Capability-scoped `Net R` & `Dns` effects, `IpV4`/`IpV6`/`IpAddr`/`SocketAddr`/`IpNet`, non-blocking & colorless `/async/Async` `TcpStream R`/`TcpListener R`/`UdpSocket R`, pure-Tess RFC 1035 DNS (`hostDns`), and freestanding `MemoryNet R` (`NetSimConfig` loss/reorder/duplicate simulation) |
| **`/crypto/*`** | Constant-time primitives (`ctEq`, `secureZero`), OS CSPRNG (`Random` effect, `hostRandom`, `fillBytes`), Base64 & PEM (`PemIter`), `Sha1`/`Sha256`/`Sha384`/`Sha512`, `Hmac*`, `hkdf*`, `ChaCha20Poly1305`, `Aes128Gcm`/`Aes256Gcm`, `X25519`, `Ed25519`, `P-256`/`P-384` ECDHE & ECDSA, and Montgomery `RSA-PSS`/`RSA-PKCS1v1.5` |
| **`/tls/*`** | Pure-Tess RFC 8446 TLS 1.3 (`TlsStream R`, `ClientConfig`, `ServerConfig`, `TrustStore R`, `loadSystemRoots`, strict DER & X.509 v3 chain + RFC 6125 hostname verification, `KeyUpdate`, zero C dependencies) |
| **`/http/*`** | RFC 3986 `Uri R` (`parseUri`, `resolveRelative`, `percentEncode`/`Decode`), strict HTTP/1.1 `Headers R` & smuggling-resistant chunked codec, `Client R` (`get`, `post`, `send`, streaming `getStream`, automatic `gzip`/`deflate`, safe cross-origin redirects), and `Server R` (`serveOne`, `serveOneTls`, `serveStaticDir`) |
| **`/ws/*`** | Pure-Tess RFC 6455 WebSocket (`WebSocket R`, `connect`, `acceptUpgrade`, `sendText`/`sendBinary`/`sendPing`/`close`/`recv`, auto-pong, fragmentation reassembly, UTF-8 text validation) |
| **`/json/*`** | Zero-alloc pull `Scanner R`, flat single-`deinit` DOM (`Document R`, `/json/parse R src`, typed `requireField`/`requireStr`/`requireU64`/`requireU32`/`requireBool`), RFC 8259 streaming writer helpers |
| **`/c/*`** | `CStr`, `ConstCStr`, `NonNullConstCStr`, libc imports (`malloc`, `free`, `memcpy`, `strlen`, ...), `asCPtr`, `cStr`, `cStrToSlice`, `CAllocator R`, `c_allocator` |
| **`/gpu/*`** | SPIR-V barriers (`workgroupBarrier`/`storageBarrier`), `DevicePtr`/`DeviceBuf`, `Image2D`/`StorageImage2D`/`Sampler`/`sample2d`/`sample2dLod`/`imageLoad`/`imageStore`, 32-bit compute atomics (`atomicAdd`/`atomicMin`/`atomicMax`/`atomicExchange`/`atomicCAS`), inline `shader [attrs].` reflection & runtime erasure (`ShaderTarget`, `ShaderStage`, `BindingKind`, `StageDesc`, `BindingDesc`, `PushConstantDesc`, `ShaderBlob`, comptime-typed `Shader` with `Shader <: ShaderBlob`); vector constructors & linear algebra live in `/math/*` |
| **`/testing/*`** | `expect`, `expectEqual`, `expectFalse`, `expectNotEqual`, `expectSliceEqual`, `expectEqualStrings`, `expectUnwind` (all unwind `/ctrl/Error`) |
| **`/host/*`** | `Interop` effect, `stdinRead`, `argsCount`, `arg`, `argv0`, `os`, `arch`, `exit`, `clockNow`, capability-gated `envGet`, `readFile`, `writeFile`, dynamic loader `dlOpen`/`dlSym`/`dlClose`/`dlError` |
| **`/ext/*`** | Freestanding Layer 1 extension primitives: `readCustomSection`/`readAbiSection`/`readShadersSection`/`readModSection`, Schema v2 `AbiManifest R`, `CapPolicy` (`.allow`/`.deny`/`.mock`/`.attenuate`), `PolicySpec R`, `ValidationReport R` (`validateManifest`/`validateReload`), `HookRegistry R`, `HookPoint In Out`, `HookPhase` (`.before`/`.around`/`.after`), `HookOrder` (`(dep_rank, priority, reg_seq)`), `HookNext` (`effect [/attr/abi "tess.hook"]`), `callNext`, and `GuestHookDispatch R` |
| **`/asset/*`** | Freestanding target-neutral zero-copy asset types (`AssetId`, `Handle T`, 8-byte self-relative `RelStr` & `RelSlice T`) and `.tesspack` v1 bundle reader (`PackView R` with `open`, `getBytes`, `getTyped`, `getTypedById`, `getTypedByHandle` verifying `/refl/layoutHash` and alignment) |
| **`/build/*`** | Native DAG `Builder R` / `BuildCtx R` (`NativeBuildEffects R`, `addAssetPack` / `packAssets`) and sandboxed Wasmtime `Build` API (`readInput`, `writeArtifact`, `compileWasm`); see the **[Build System Guide](build-guide.md)** |

For Layer 2 portable application building blocks (Multi-World ECS, `AssetServer`, two-tier `ModOrchestrator`, `App` schedules, unified hot reload, `/grout/gfx`, `/grout/ui`, `/grout/window`, and `/grout/host`), see the **[Tess Grout Guide](grout/guide.md)**, **[Grout Quick Reference](grout/reference.md)**, and **[Grout API Reference](grout/api/index.md)**.

For the standalone freestanding immediate-mode UI framework (`slate/`, with BiDi/OpenType text shaping, bundled Noto Sans/Mono typography, and GPU SDF renderers), see the **[Slate Developer Guide](slate/guide.md)**, **[Slate Quick Reference](slate/reference.md)**, and **[Slate API Reference](slate/api/index.md)**.

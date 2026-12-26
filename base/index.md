# Tess Base Library Reference

Generated with `tess doc --base`.

- [**Lexical Prelude**](prelude.md) — built-in types, kinds, numeric primitives, and constructors available without imports.

## Modules

| Module | Description |
| --- | --- |
| [`/asset`](asset.md) | Target-neutral zero-copy asset types (`/asset/*`) and `.tesspack` binary bundle reader. |
| [`/async`](async.md) | Colorless cooperative async I/O and structured concurrency built on one-shot `/ctrl/Cont` effects, OS readiness polling, non-blocking pipes, nurseries, and worker thread pools. |
| [`/attr`](attr.md) | Compile-time type, layout, alignment, and representation attributes. |
| [`/bits`](bits.md) | Polymorphic bit manipulation, alignment, endian, LEB128, and byte-cursor utilities (`/bits/*`). |
| [`/build`](build.md) | Tess build system API (`/build/*`) for native cached DAG `build.tess` scripts and sandboxed Wasmtime builds. |
| [`/c`](c.md) | Standard C FFI memory, string, and pointer interop utilities (`/c/*`). |
| [`/compress`](compress.md) | Freestanding pure-Tess CRC-32, Adler-32, DEFLATE (RFC 1951), and zlib (RFC 1950) compression (`/compress/*`). |
| [`/comptime`](comptime.md) | Compile-time type constructors (`bitInt`, `bitFloat`, `rangeInt`, `rangeFloat`). |
| [`/crypto`](crypto.md) | Freestanding pure-Tess cryptographic primitives (`/crypto/*`). |
| [`/ctrl`](ctrl.md) | Standard control-flow, error-handling, pattern-extraction, and algebraic-effect utilities (`/ctrl/*`). |
| [`/ext`](ext.md) | Layer 1 extension ABI manifest parser, declarative capability policy validator, and deterministic cross-boundary Hook Chains (`/ext/*`). |
| [`/fixed`](fixed.md) | Cross-platform-deterministic pure-integer fixed-point math and linear algebra (`/fixed/*`). |
| [`/fs`](fs.md) | Split read-only (`FsRead`) and write-only (`FsWrite`) filesystem effects, streaming `FileReader`/`FileWriter` adapters discharging `/io/In` and `/io/Out`, metadata queries (`stat`/`mtimeNs`), and an in-memory `MemoryFs` virtual filesystem. |
| [`/gpu`](gpu.md) | GPU shader barriers, texture sampling, device pointers, and inline shader reflection (`/gpu/*`). |
| [`/hash`](hash.md) | Standard hashing utilities (`/hash/*`), SHA-256, and the `/hash/Hash` interface. |
| [`/host`](host.md) | Host runtime primitives: CLI args, process exit, monotonic/wall clocks, stdin, native sandbox capability checks, and capability-gated environment/filesystem access. |
| [`/http`](http.md) | Pure-Tess RFC 3986 URI, strict HTTP/1.1 & HTTPS (TLS 1.3) client and server (`/http/*`). |
| [`/instr`](instr.md) | Low-level checked, wrapping, saturating, bitwise, and floating-point scalar/vector intrinsics. |
| [`/io`](io.md) | Algebraic byte-stream effects (`In Tag`, `Out Tag`), buffered stream transformers, concrete host/memory handles, and value formatting (`Format`). |
| [`/json`](json.md) | Lightweight RFC 8259 JSON scanner, flat single-deinit DOM (`Document R`), and streaming JSON writer helpers over `/io/Out Tag`. |
| [`/markdown`](markdown.md) | Freestanding CommonMark and GitHub Flavored Markdown (GFM) to HTML and TOC renderer (`/markdown/*`). |
| [`/math`](math.md) | Cross-platform-deterministic floating-point math, canonical float wrappers (`DetF32`, `DetF64`), SIMD vector/matrix/quaternion linear algebra, and integer helpers (`/math/*`). |
| [`/mem`](mem.md) | Standard memory, slice, alignment, and region-aware container utilities (`/mem/*`). |
| [`/net`](net.md) | Cross-platform capability-based TCP/UDP sockets, IPv4/IPv6/CIDR addresses, pure-Tess RFC 1035 DNS, colorless `/async/Async` readiness integration, and freestanding `MemoryNet` testing (`/net/*`). |
| [`/ops`](ops.md) | Standard operator interfaces (`/ops/*`) and compile-time derivers for `/ops/Eq` and `/ops/Ord`. |
| [`/process`](process.md) | Effect-first subprocess execution (`Process R`, `Command R`, `HostProcess R`, `MockProcess R`) (`/process/*`). |
| [`/refl`](refl.md) | Compile-time reflection utilities (`/refl/*`) built atop compiler reflection primitives. |
| [`/str`](str.md) | Standard string, byte-slice, ASCII, and integer/float parsing and formatting utilities (`/str/*`). |
| [`/testing`](testing.md) | Standard test assertion helpers (`/testing/*`). |
| [`/thread`](thread.md) | Native multi-threading, hardware atomics, futex-backed synchronization primitives, scoped threads, bounded MPMC channels, and zero-cost compile-time thread affinity. |
| [`/time`](time.md) | Signed 128-bit nanosecond durations, monotonic instants, UTC wall-clock timestamps, and ambient `Clock` / `WallClock` effects (`/time/*`). |
| [`/tls`](tls.md) | Freestanding pure-Tess RFC 8446 TLS 1.3 client & server, ASN.1 DER, and X.509 v3 verifier (`/tls/*`). |
| [`/unicode`](unicode.md) | Unicode 18.0.0 encoding, property lookup, display width, grapheme segmentation, case folding, and normalization. |
| [`/unsafe`](unsafe.md) | Explicit unsafe escape hatches (e.g. effect erasure). |
| [`/ws`](ws.md) | Pure-Tess RFC 6455 WebSocket framing, `ws://`/`wss://` client, and HTTP server upgrade (`/ws/*`). |

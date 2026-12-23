# Module `/io`

Algebraic byte-stream effects (`In Tag`, `Out Tag`), buffered stream transformers,
concrete host/memory handles, and value formatting (`Format`).

```tess
greet = fun name: ptr $R slice U8, count: U32 -> () with [/mem/Read R, /io/Out 'Log].
    /io/write 'Log "hello, "
    /io/write 'Log name
    /io/write 'Log " #"
    /io/printVal 'Log count

demo = fun -> () with [/ctrl/Err].
    buf = local [U8 0] ** 64
    stream = local /io/fixedBufferStream buf[0 ..< 64]
    stream.runOut 'Log fun. greet "tess" 1
    /testing/expect. /str/eql (stream.getWritten ()) "hello, tess #1"
```

| Item | Kind | Summary |
| --- | --- | --- |
| [`ArrayListWriter`](#arraylistwriter) | Type | Growable byte writer appending into a caller-owned `/mem/ArrayList RList U8`. |
| [`BufReader`](#bufreader) | Type | Buffered input adapter filling from ambient `In Tag` into a caller-provided slice `ptr RBuf slice U8`. |
| [`BufWriter`](#bufwriter) | Type | Buffered output adapter batching writes into a caller-provided slice `ptr RBuf slice U8` before flushing to ambient `Out Tag`. |
| [`Chunk`](#chunk) | Type | Fixed-size stack byte chunk allowing region-agnostic `In Tag` / `Out Tag` effect operations. |
| [`FixedBufferStream`](#fixedbufferstream) | Type | In-memory fixed buffer stream over `ptr RBuf slice U8`. |
| [`Format`](#format) | Interface | Zero-allocation value formatting interface emitting UTF-8 bytes to ambient `Out 'Fmt`. |
| [`HostStderr`](#hoststderr) | Type | Host handler discharging `Out 'Stderr` into direct host `stderr`. |
| [`HostStdin`](#hoststdin) | Type | Host handler discharging `In 'Stdin` from direct host `stdin`. |
| [`HostStdout`](#hoststdout) | Type | Host handler discharging `Out 'Stdout` into direct host `stdout`. |
| [`In`](#in) | Effect | Ambient read-only byte-stream effect tagged by `Tag` (e.g. `In 'Stdin`). |
| [`Out`](#out) | Effect | Ambient write-only byte-stream effect tagged by `Tag` (e.g. `Out 'Stdout`, `Out 'Stderr`, `Out 'Log`, `Out 'Fmt`). |
| [`Stderr`](#stderr) | Type | Direct host standard error stream handle. |
| [`Stdin`](#stdin) | Type | Direct host standard input stream handle. |
| [`Stdout`](#stdout) | Type | Direct host standard output stream handle. |
| [`allocFmt`](#allocfmt) | Function | Format `fmt_str` with compile-time-checked arguments into a newly allocated byte slice in region `R`. |
| [`appendFmt`](#appendfmt) | Function | Append `fmt_str` formatted with compile-time-checked arguments into `list`. |
| [`arrayListWriter`](#arraylistwriter-1) | Function | Construct an `ArrayListWriter` appending written bytes to `list`. |
| [`bufFmt`](#buffmt) | Function | Format `fmt_str` with compile-time-checked arguments into caller-provided `buf`, truncating on overflow and returning the written sub-slice without allocating. |
| [`bufFmtChecked`](#buffmtchecked) | Function | Format `fmt_str` with compile-time-checked arguments into caller-provided `buf`, unwinding `/ctrl/Reject` if the formatted output exceeds `buf.len`. |
| [`bufReader`](#bufreader-1) | Function | Construct a `BufReader` reading from `In Tag` with scratch buffer `buf`. |
| [`bufWriter`](#bufwriter-1) | Function | Construct a `BufWriter` flushing to `Out Tag` with scratch buffer `buf`. |
| [`deriveFormat`](#deriveformat) | Function | Alias for `/io/Format.derive`. |
| [`fixedBufferStream`](#fixedbufferstream-1) | Function | Construct a `FixedBufferStream RBuf` over caller-provided slice `buf`. |
| [`fmt`](#fmt) | Function | Format `fmt_str` with compile-time-checked arguments into ambient `Out Tag`. |
| [`fmtLine`](#fmtline) | Function | Format `fmt_str` with compile-time-checked arguments followed by `\n` into ambient `Out Tag`. |
| [`host_stderr`](#host_stderr) | Constant | Pre-instantiated `HostStderr` handler. |
| [`host_stdin`](#host_stdin) | Constant | Pre-instantiated `HostStdin` handler. |
| [`host_stdout`](#host_stdout) | Constant | Pre-instantiated `HostStdout` handler. |
| [`print`](#print) | Function | Write a byte slice directly to host `stdout`. |
| [`printFmt`](#printfmt) | Function | Format `fmt_str` with compile-time-checked arguments directly to host `stdout`. |
| [`printVal`](#printval) | Function | Format value `v` to ambient `Out Tag`. |
| [`println`](#println) | Function | Write a byte slice followed by `\n` directly to host `stdout`. |
| [`printlnFmt`](#printlnfmt) | Function | Format `fmt_str` with compile-time-checked arguments followed by `\n` directly to host `stdout`. |
| [`printlnVal`](#printlnval) | Function | Format value `v` followed by `\n` to ambient `Out Tag`. |
| [`read`](#read) | Function | Read bytes from ambient `In Tag` into a slice in any region `R`. |
| [`readAll`](#readall) | Function | Read until `dst` is full or ambient `In Tag` reaches EOF; returns total bytes read. |
| [`readAllAlloc`](#readallalloc) | Function | Drain ambient `In Tag` to EOF into a newly allocated slice in region `R` via `/mem/Alloc R`. |
| [`readByte`](#readbyte) | Function | Read a single byte from ambient `In Tag`, returning `null` at EOF. |
| [`readNoEof`](#readnoeof) | Function | Read exactly `dst.len` bytes from ambient `In Tag`, unwinding `/ctrl/Reject` on premature EOF. |
| [`stderr`](#stderr-1) | Constant | Pre-instantiated direct host `stderr` handle. |
| [`stdin`](#stdin-1) | Constant | Pre-instantiated direct host `stdin` handle. |
| [`stdout`](#stdout-1) | Constant | Pre-instantiated direct host `stdout` handle. |
| [`toStringAlloc`](#tostringalloc) | Function | Format any `Format` value into a newly allocated byte slice in region `R` via ambient `/mem/Alloc R`. |
| [`withArrayListOut`](#witharraylistout) | Function | Discharge `Out Tag` by appending written bytes into `list`. |
| [`withSliceIn`](#withslicein) | Function | Discharge `In Tag` from an immutable byte slice `src`. |
| [`withStderr`](#withstderr) | Function | Discharge `Out Tag` to direct host `stderr`. |
| [`withStdin`](#withstdin) | Function | Discharge `In Tag` from direct host `stdin`. |
| [`withStdout`](#withstdout) | Function | Discharge `Out Tag` to direct host `stdout`. |
| [`write`](#write) | Function | Write a byte slice from any region `R` to ambient `Out Tag`. |
| [`writeByte`](#writebyte) | Function | Write a single byte to ambient `Out Tag`. |
| [`writeF64`](#writef64) | Function | Write a 64-bit floating-point number to ambient `Out Tag`. |
| [`writeHex`](#writehex) | Function | Write a lowercase hexadecimal unsigned 64-bit integer to ambient `Out Tag`. |
| [`writeInt`](#writeint) | Function | Write a decimal signed 64-bit integer to ambient `Out Tag`. |
| [`writeLine`](#writeline) | Function | Write a byte slice followed by `\n` to ambient `Out Tag`. |
| [`writeRepeat`](#writerepeat) | Function | Write byte `b` repeated `count` times to ambient `Out Tag`. |
| [`writeSpaces`](#writespaces) | Function | Write `count` ASCII space bytes to ambient `Out Tag`. |
| [`writeUInt`](#writeuint) | Function | Write a decimal unsigned 64-bit integer to ambient `Out Tag`. |

## Effects

### `In`

```tess
In = effect Symbol
```

Ambient read-only byte-stream effect tagged by `Tag` (e.g. `In 'Stdin`).

**Operations**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `readChunk` | `fun U8 -> Chunk` | Read up to `max_len` bytes (capped at 64) from the stream, returning an empty chunk at EOF. |

### `Out`

```tess
Out = effect Symbol
```

Ambient write-only byte-stream effect tagged by `Tag` (e.g. `Out 'Stdout`, `Out 'Stderr`, `Out 'Log`, `Out 'Fmt`).

**Operations**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `writeChunk` | `fun Chunk -> ()` | Write the active bytes of `chunk` to the output stream. |

## Interfaces

### `Format`

```tess
Format = interface Type
```

Zero-allocation value formatting interface emitting UTF-8 bytes to ambient `Out 'Fmt`.

**Members**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `Effects` | `Row` | Optional effect row permitted by this operator implementation. |
| `format` | `fun Self -> () with [Out 'Fmt, ...Self.Effects]` | Format `self` as UTF-8 bytes into ambient `Out 'Fmt`. |

## Types

### `ArrayListWriter`

```tess
ArrayListWriter : fun RList: Region, RPtr: Region -> Type
```

Growable byte writer appending into a caller-owned `/mem/ArrayList RList U8`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.list` | `ptr RPtr (ArrayList RList U8)` | Target byte list receiving appended writes. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun list: ptr RPtr (ArrayList RList U8) -> ArrayListWriter RList RPtr` | Construct an `ArrayListWriter` targeting `list`. |
| `write` | `fun self: ArrayListWriter RList RPtr, $Rs: Region, bytes: str Rs -> USize with [/ctrl/Err, /mem/Read RList, /mem/Read RPtr, /mem/Write RList, /mem/Read Rs, Alloc RList, /mem/Write RPtr]` | Append `bytes` to the underlying list and return `bytes.len`. |
| `writeAll` | `fun self: ArrayListWriter RList RPtr, $Rs: Region, bytes: str Rs -> () with [/ctrl/Err, /mem/Read RList, /mem/Read RPtr, /mem/Write RList, /mem/Read Rs, Alloc RList, /mem/Write RPtr]` | Append all bytes in `bytes` to the underlying list. |
| `writeByte` | `fun self: ArrayListWriter RList RPtr, b: U8 -> () with [/ctrl/Err, /mem/Read RList, /mem/Read RPtr, /mem/Write RList, Alloc RList, /mem/Write RPtr]` | Append a single byte `b` to the underlying list. |
| `writeInt` | `fun self: ArrayListWriter RList RPtr, v: I64 -> () with [/ctrl/Err, /mem/Read RList, /mem/Read RPtr, /mem/Write RList, Alloc RList, /mem/Write RPtr]` | Append signed 64-bit integer `v` formatted in decimal to the underlying list. |
| `writeUInt` | `fun self: ArrayListWriter RList RPtr, v: U64 -> () with [/ctrl/Err, /mem/Read RList, /mem/Read RPtr, /mem/Write RList, Alloc RList, /mem/Write RPtr]` | Append unsigned 64-bit integer `v` formatted in decimal to the underlying list. |
| `writeHex` | `fun self: ArrayListWriter RList RPtr, v: U64 -> () with [/ctrl/Err, /mem/Read RList, /mem/Read RPtr, /mem/Write RList, Alloc RList, /mem/Write RPtr]` | Append unsigned 64-bit integer `v` formatted in lowercase hexadecimal to the underlying list. |
| `writeF64` | `fun self: ArrayListWriter RList RPtr, v: F64 -> () with [/ctrl/Err, /mem/Read RList, /mem/Read RPtr, /mem/Write RList, Alloc RList, /mem/Write RPtr]` | Append 64-bit floating-point value `v` to the underlying list. |
| `writeRepeat` | `fun self: ArrayListWriter RList RPtr, b: U8, count: USize -> () with [/ctrl/Err, /mem/Read RList, /mem/Read RPtr, /mem/Write RList, Alloc RList, /mem/Write RPtr]` | Append byte `b` repeated `count` times to the underlying list. |
| `writeSpaces` | `fun self: ArrayListWriter RList RPtr, count: USize -> () with [/ctrl/Err, /mem/Read RList, /mem/Read RPtr, /mem/Write RList, Alloc RList, /mem/Write RPtr]` | Append `count` ASCII space bytes to the underlying list. |
| `print` | `fun self: ArrayListWriter RList RPtr, $Rs: Region, s: str Rs -> () with [/ctrl/Err, /mem/Read RList, /mem/Read RPtr, /mem/Write RList, /mem/Read Rs, Alloc RList, /mem/Write RPtr]` | Append byte slice `s` to the underlying list. |
| `println` | `fun self: ArrayListWriter RList RPtr, $Rs: Region, s: str Rs -> () with [/ctrl/Err, /mem/Read RList, /mem/Read RPtr, /mem/Write RList, /mem/Read Rs, Alloc RList, /mem/Write RPtr]` | Append byte slice `s` followed by `\n` to the underlying list. |
| `printVal` | `fun self: ArrayListWriter RList RPtr, $T: Type, v: T -> () with [/ctrl/Err, /mem/Read RList, /mem/Read RPtr, /mem/Write RList, Alloc RList, /mem/Write RPtr, Format T, ...(Format T).Effects]` | Format `v` using its `Format` instance and append the output to the underlying list. |
| `printlnVal` | `fun self: ArrayListWriter RList RPtr, $T: Type, v: T -> () with [/ctrl/Err, /mem/Read RList, /mem/Read RPtr, /mem/Write RList, Alloc RList, /mem/Write RPtr, Format T, ...(Format T).Effects]` | Format `v` followed by `\n` and append the output to the underlying list. |
| `runOut` | `fun self: ArrayListWriter RList RPtr, erase Tag: Symbol, $O: Type, $Rest: Row, body: (fun -> O with [Out Tag, ...Rest]) -> O with [/ctrl/Err, /mem/Read RList, /mem/Read RPtr, /mem/Write RList, Alloc RList, /mem/Write RPtr, ...Rest]` | Discharge ambient `Out Tag` by appending written chunks to the underlying list. |

### `BufReader`

```tess
BufReader : fun RBuf: Region, erase Tag: Symbol -> Type
```

Buffered input adapter filling from ambient `In Tag` into a caller-provided slice `ptr RBuf slice U8`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.buf` | `str RBuf` | Caller-supplied scratch slice holding prefetched input bytes. |
| `.start` | `USize` | Index of the first unread byte in `.buf`. |
| `.end` | `USize` | Exclusive end index of valid buffered bytes in `.buf`. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun buf: str RBuf -> BufReader RBuf Tag` | Construct a `BufReader` backed by scratch slice `buf`. |
| `buffered` | `fun $R2: Region, self: ptr R2 (BufReader RBuf Tag) -> USize with [/mem/Read R2]` | Return the number of unread bytes currently buffered. |
| `fill` | `fun $R2: Region, self: ptr R2 (BufReader RBuf Tag) -> USize with [/mem/Read RBuf, /mem/Write RBuf, /mem/Write R2, /mem/Read R2, In Tag]` | Refill the internal buffer from ambient `In Tag` when empty, returning available byte count. |
| `read` | `fun $R2: Region, self: ptr R2 (BufReader RBuf Tag), $Ro: Region, out_buf: str Ro -> USize with [/mem/Read RBuf, /mem/Write RBuf, /mem/Write R2, /mem/Read R2, In Tag, /mem/Write Ro]` | Read up to `out_buf.len` bytes from the buffer or underlying `In Tag`, returning the count read. |
| `readAll` | `fun $R2: Region, self: ptr R2 (BufReader RBuf Tag), $Ro: Region, out_buf: str Ro -> USize with [/mem/Read RBuf, /mem/Write RBuf, /mem/Write R2, /mem/Read R2, In Tag, /mem/Write Ro]` | Read repeatedly into `out_buf` until full or EOF, returning total bytes read. |
| `readNoEof` | `fun $R2: Region, self: ptr R2 (BufReader RBuf Tag), $Ro: Region, out_buf: str Ro -> () with [/ctrl/Reject, /mem/Read RBuf, /mem/Write RBuf, /mem/Write R2, /mem/Read R2, In Tag, /mem/Write Ro]` | Read exactly `out_buf.len` bytes, unwinding `/ctrl/Reject` on premature EOF. |
| `readByte` | `fun $R2: Region, self: ptr R2 (BufReader RBuf Tag) -> opt U8 with [/mem/Read RBuf, /mem/Write RBuf, /mem/Write R2, /mem/Read R2, In Tag]` | Read a single byte from the buffered stream, returning `null` at EOF. |
| `readLine` | `fun $R2: Region, self: ptr R2 (BufReader RBuf Tag), $RDst: Region, dst: str RDst -> opt str RDst with [/ctrl/Reject, /mem/Read RBuf, /mem/Write RBuf, /mem/Write R2, /mem/Read R2, /mem/Read RDst, In Tag, /mem/Write RDst]` | Read one line (up to `\n`, stripping trailing `\n` and `\r\n`) into `dst`; returns `null` at clean EOF, or unwinds `/ctrl/Reject` if the line exceeds `dst.len`. |
| `runIn` | `fun $R2: Region, self: ptr R2 (BufReader RBuf Tag), erase InnerTag: Symbol, $O: Type, $Rest: Row, body: (fun -> O with [In InnerTag, ...Rest]) -> O with [/mem/Read RBuf, /mem/Write RBuf, /mem/Write R2, /mem/Read R2, In Tag, ...Rest]` | Discharge ambient `In InnerTag` by reading chunks through this buffered reader. |

### `BufWriter`

```tess
BufWriter : fun RBuf: Region, erase Tag: Symbol -> Type
```

Buffered output adapter batching writes into a caller-provided slice `ptr RBuf slice U8`
before flushing to ambient `Out Tag`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.buf` | `str RBuf` | Caller-supplied scratch slice holding buffered output bytes. |
| `.pos` | `USize` | Number of unflushed bytes currently stored in `.buf`. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun buf: str RBuf -> BufWriter RBuf Tag` | Construct a `BufWriter` backed by scratch slice `buf`. |
| `buffered` | `fun $R2: Region, self: ptr R2 (BufWriter RBuf Tag) -> USize with [/mem/Read R2]` | Return the number of unflushed bytes currently buffered. |
| `flush` | `fun $R2: Region, self: ptr R2 (BufWriter RBuf Tag) -> () with [/mem/Read RBuf, /mem/Write R2, /mem/Read R2, Out Tag]` | Flush all buffered bytes to ambient `Out Tag` and reset the buffer position. |
| `writeAll` | `fun $R2: Region, self: ptr R2 (BufWriter RBuf Tag), $Rs: Region, bytes: str Rs -> () with [/mem/Read RBuf, /mem/Write RBuf, /mem/Write R2, /mem/Read R2, /mem/Read Rs, Out Tag]` | Write all bytes in `bytes` through the buffer, flushing to ambient `Out Tag` as needed. |
| `runOut` | `fun $R2: Region, self: ptr R2 (BufWriter RBuf Tag), erase InnerTag: Symbol, $O: Type, $Rest: Row, body: (fun -> O with [Out InnerTag, ...Rest]) -> O with [/mem/Read RBuf, /mem/Write RBuf, /mem/Write R2, /mem/Read R2, Out Tag, ...Rest]` | Discharge ambient `Out InnerTag` through this buffered writer, flushing on exit. |

### `Chunk`

```tess
Chunk = Chunk
```

Fixed-size stack byte chunk allowing region-agnostic `In Tag` / `Out Tag` effect operations.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.data` | `array 64 U8` | Fixed-capacity 64-byte payload storage. |
| `.len` | `U8` | Number of valid payload bytes in `.data` (at most 64). |

### `FixedBufferStream`

```tess
FixedBufferStream : fun RBuf: Region -> Type
```

In-memory fixed buffer stream over `ptr RBuf slice U8`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.buffer` | `str RBuf` | Backing fixed-capacity byte slice in region `RBuf`. |
| `.pos` | `USize` | Current read/write byte cursor offset within `.buffer`. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun buf: str RBuf -> FixedBufferStream RBuf` | Construct a `FixedBufferStream` positioned at offset 0 of `buf`. |
| `reset` | `fun $R2: Region, self: ptr R2 (FixedBufferStream RBuf) -> () with [/mem/Write R2]` | Reset the stream cursor back to offset 0. |
| `getWritten` | `fun $R2: Region, self: ptr R2 (FixedBufferStream RBuf) -> str RBuf with [/mem/Read R2]` | Return the prefix slice of bytes written so far (`buffer[0 ..< pos]`). |
| `write` | `fun $R2: Region, self: ptr R2 (FixedBufferStream RBuf), $Rs: Region, bytes: str Rs -> USize with [/mem/Write RBuf, /mem/Write R2, /mem/Read R2, /mem/Read Rs]` | Copy as many bytes from `bytes` as fit in the remaining buffer, returning the count written. |
| `writeAll` | `fun $R2: Region, self: ptr R2 (FixedBufferStream RBuf), $Rs: Region, bytes: str Rs -> () with [/mem/Write RBuf, /mem/Write R2, /mem/Read R2, /mem/Read Rs]` | Write bytes from `bytes` up to remaining buffer capacity, silently truncating on overflow. |
| `writeAllChecked` | `fun $R2: Region, self: ptr R2 (FixedBufferStream RBuf), $Rs: Region, bytes: str Rs -> () with [/ctrl/Err, /mem/Write RBuf, /mem/Write R2, /mem/Read R2, /mem/Read Rs]` | Write all bytes from `bytes`, failing with `'WriteZero` if the buffer fills before completion. |
| `writeByte` | `fun $R2: Region, self: ptr R2 (FixedBufferStream RBuf), b: U8 -> () with [/mem/Write RBuf, /mem/Write R2, /mem/Read R2]` | Write a single byte `b` if buffer space remains. |
| `read` | `fun $R2: Region, self: ptr R2 (FixedBufferStream RBuf), $Ro: Region, out_buf: str Ro -> USize with [/mem/Read RBuf, /mem/Write R2, /mem/Read R2, /mem/Write Ro]` | Read up to `out_buf.len` unread bytes from the buffer and return the count read. |
| `readAll` | `fun $R2: Region, self: ptr R2 (FixedBufferStream RBuf), $Ro: Region, out_buf: str Ro -> USize with [/mem/Read RBuf, /mem/Write R2, /mem/Read R2, /mem/Write Ro]` | Read unread bytes into `out_buf` until full or buffer end, returning total bytes read. |
| `readNoEof` | `fun $R2: Region, self: ptr R2 (FixedBufferStream RBuf), $Ro: Region, out_buf: str Ro -> () with [/ctrl/Reject, /mem/Read RBuf, /mem/Write R2, /mem/Read R2, /mem/Write Ro]` | Read exactly `out_buf.len` bytes from the buffer, unwinding `/ctrl/Reject` on premature end. |
| `readByte` | `fun $R2: Region, self: ptr R2 (FixedBufferStream RBuf) -> opt U8 with [/mem/Read RBuf, /mem/Write R2, /mem/Read R2]` | Read the next byte from the buffer, returning `null` at end of buffer. |
| `runOut` | `fun $R2: Region, self: ptr R2 (FixedBufferStream RBuf), erase Tag: Symbol, $O: Type, $Rest: Row, body: (fun -> O with [Out Tag, ...Rest]) -> O with [/mem/Write RBuf, /mem/Write R2, /mem/Read R2, ...Rest]` | Discharge ambient `Out Tag` by appending chunks into this buffer stream. |
| `runIn` | `fun $R2: Region, self: ptr R2 (FixedBufferStream RBuf), erase Tag: Symbol, $O: Type, $Rest: Row, body: (fun -> O with [In Tag, ...Rest]) -> O with [/mem/Read RBuf, /mem/Write R2, /mem/Read R2, ...Rest]` | Discharge ambient `In Tag` by reading chunks from this buffer stream. |

### `HostStderr`

```tess
HostStderr = newtype ()
```

Host handler discharging `Out 'Stderr` into direct host `stderr`.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `run` | `fun self: HostStderr, $O: Type, $Rest: Row, body: (fun -> O with [Out 'Stderr, ...Rest]) -> O with [/host/Interop, ...Rest]` | Execute `body` with `Out 'Stderr` discharged to host `stderr`. |

### `HostStdin`

```tess
HostStdin = newtype ()
```

Host handler discharging `In 'Stdin` from direct host `stdin`.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `run` | `fun self: HostStdin, $O: Type, $Rest: Row, body: (fun -> O with [In 'Stdin, ...Rest]) -> O with [/host/Interop, ...Rest]` | Execute `body` with `In 'Stdin` discharged from host `stdin`. |

### `HostStdout`

```tess
HostStdout = newtype ()
```

Host handler discharging `Out 'Stdout` into direct host `stdout`.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `run` | `fun self: HostStdout, $O: Type, $Rest: Row, body: (fun -> O with [Out 'Stdout, ...Rest]) -> O with [/host/Interop, ...Rest]` | Execute `body` with `Out 'Stdout` discharged to host `stdout`. |

### `Stderr`

```tess
Stderr = newtype ()
```

Direct host standard error stream handle.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `write` | `fun self: Stderr, $R: Region, bytes: str R -> USize with [/host/Interop, /mem/Read R]` | Write `bytes` directly to host `stderr` and return `bytes.len`. |
| `writeAll` | `fun self: Stderr, $R: Region, bytes: str R -> () with [/host/Interop, /mem/Read R]` | Write all bytes in `bytes` directly to host `stderr`. |
| `writeByte` | `fun self: Stderr, b: U8 -> () with [/host/Interop]` | Write a single byte `b` directly to host `stderr`. |
| `writeInt` | `fun self: Stderr, v: I64 -> () with [/host/Interop]` | Write signed 64-bit integer `v` in decimal directly to host `stderr`. |
| `writeUInt` | `fun self: Stderr, v: U64 -> () with [/host/Interop]` | Write unsigned 64-bit integer `v` in decimal directly to host `stderr`. |
| `writeHex` | `fun self: Stderr, v: U64 -> () with [/host/Interop]` | Write unsigned 64-bit integer `v` in lowercase hexadecimal directly to host `stderr`. |
| `writeF64` | `fun self: Stderr, v: F64 -> () with [/host/Interop]` | Write 64-bit floating-point value `v` directly to host `stderr`. |
| `print` | `fun self: Stderr, $R: Region, s: str R -> () with [/host/Interop, /mem/Read R]` | Write byte slice `s` directly to host `stderr`. |
| `println` | `fun self: Stderr, $R: Region, s: str R -> () with [/host/Interop, /mem/Read R]` | Write byte slice `s` followed by `\n` directly to host `stderr`. |
| `printVal` | `fun self: Stderr, $T: Type, v: T -> () with [/host/Interop, Format T, ...(Format T).Effects]` | Format `v` using its `Format` instance directly to host `stderr`. |
| `printlnVal` | `fun self: Stderr, $T: Type, v: T -> () with [/host/Interop, Format T, ...(Format T).Effects]` | Format `v` followed by `\n` directly to host `stderr`. |
| `printFmt` | `fun self: Stderr, erase fmt_str: str 'Constant, $I: Pack, args: ...I -> () with [/host/Interop, if /op/refl_pack_fold (if 0 >= fmt_str.len. [] else parseFmtNonEmpty fmt_str 0 0 []) true (fun erase acc: Bool, erase _: USize, erase st: FmtStep -> Bool. if st.is_lit. acc else if st.arg_idx >= /op/pack_len I. /op/compile_error ("format placeholder references argument " ++ /op/strify (st.arg_idx) ++ ", but only " ++ /op/strify (/op/pack_len I) ++ " argument(s) provided") else if acc. do _0 = if if st.spec.alt. if st.spec.kind != .hex_lo. if st.spec.kind != .hex_hi. if st.spec.kind != .bin. st.spec.kind != .oct else false else false else false else false. /op/compile_error "alternate form '#' in format specifier requires ':x', ':X', ':b', or ':o'" else (); _1 = if if if st.spec.plus. not fmtIsIntType (/op/pack_get I (st.arg_idx)) else false. not fmtIsFloatType (/op/pack_get I (st.arg_idx)) else false. /op/compile_error ("sign flag '+' requires a numeric type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))) else (); _2 = if if if st.spec.zero_pad. not fmtIsIntType (/op/pack_get I (st.arg_idx)) else false. not fmtIsFloatType (/op/pack_get I (st.arg_idx)) else false. /op/compile_error ("zero-padding '0' requires a numeric type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))) else (); _3 = /op/match (st.spec.kind) [[.default, if if if st.spec.has_precision. not fmtIsFloatType (/op/pack_get I (st.arg_idx)) else false. not fmtIsStrType (/op/pack_get I (st.arg_idx)) else false. /op/compile_error ("precision specifier requires a floating-point or string type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))) else (), false], [.dec, if fmtIsIntType (/op/pack_get I (st.arg_idx)). () else /op/compile_error ("format specifier ':d' requires an integer type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))), false], [.hex_lo, if fmtIsIntType (/op/pack_get I (st.arg_idx)). () else /op/compile_error ("format specifier ':x' requires an integer type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))), false], [.hex_hi, if fmtIsIntType (/op/pack_get I (st.arg_idx)). () else /op/compile_error ("format specifier ':X' requires an integer type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))), false], [.bin, if fmtIsIntType (/op/pack_get I (st.arg_idx)). () else /op/compile_error ("format specifier ':b' requires an integer type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))), false], [.oct, if fmtIsIntType (/op/pack_get I (st.arg_idx)). () else /op/compile_error ("format specifier ':o' requires an integer type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))), false], [.fixed, if fmtIsFloatType (/op/pack_get I (st.arg_idx)). () else /op/compile_error ("format specifier ':f' requires a floating-point type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))), false], [.exp_lo, if fmtIsFloatType (/op/pack_get I (st.arg_idx)). () else /op/compile_error ("format specifier ':e' requires a floating-point type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))), false], [.exp_hi, if fmtIsFloatType (/op/pack_get I (st.arg_idx)). () else /op/compile_error ("format specifier ':E' requires a floating-point type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))), false], [.char, if fmtIsIntType (/op/pack_get I (st.arg_idx)). () else /op/compile_error ("format specifier ':c' requires an integer codepoint type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))), false], [.ptr, if fmtIsPtrType (/op/pack_get I (st.arg_idx)). () else /op/compile_error ("format specifier ':p' requires a pointer type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))), false], [.str, if fmtIsStrType (/op/pack_get I (st.arg_idx)). () else /op/compile_error ("format specifier ':s' requires a string type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))), false]] (); true else false) Bool. fmtCheckAllArgsUsed (if 0 >= fmt_str.len. [] else parseFmtNonEmpty fmt_str 0 0 []) 0 (/op/pack_len I) else false, .../refl/mapRow I (fun T: Type -> Any. Format T), .../refl/mapRow I (fun T: Type -> Any. (Format T).Effects)]` | Format `fmt_str` with compile-time-checked arguments directly to host `stderr`. |
| `printlnFmt` | `fun self: Stderr, erase fmt_str: str 'Constant, $I: Pack, args: ...I -> () with [/host/Interop, if /op/refl_pack_fold (if 0 >= fmt_str.len. [] else parseFmtNonEmpty fmt_str 0 0 []) true (fun erase acc: Bool, erase _: USize, erase st: FmtStep -> Bool. if st.is_lit. acc else if st.arg_idx >= /op/pack_len I. /op/compile_error ("format placeholder references argument " ++ /op/strify (st.arg_idx) ++ ", but only " ++ /op/strify (/op/pack_len I) ++ " argument(s) provided") else if acc. do _0 = if if st.spec.alt. if st.spec.kind != .hex_lo. if st.spec.kind != .hex_hi. if st.spec.kind != .bin. st.spec.kind != .oct else false else false else false else false. /op/compile_error "alternate form '#' in format specifier requires ':x', ':X', ':b', or ':o'" else (); _1 = if if if st.spec.plus. not fmtIsIntType (/op/pack_get I (st.arg_idx)) else false. not fmtIsFloatType (/op/pack_get I (st.arg_idx)) else false. /op/compile_error ("sign flag '+' requires a numeric type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))) else (); _2 = if if if st.spec.zero_pad. not fmtIsIntType (/op/pack_get I (st.arg_idx)) else false. not fmtIsFloatType (/op/pack_get I (st.arg_idx)) else false. /op/compile_error ("zero-padding '0' requires a numeric type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))) else (); _3 = /op/match (st.spec.kind) [[.default, if if if st.spec.has_precision. not fmtIsFloatType (/op/pack_get I (st.arg_idx)) else false. not fmtIsStrType (/op/pack_get I (st.arg_idx)) else false. /op/compile_error ("precision specifier requires a floating-point or string type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))) else (), false], [.dec, if fmtIsIntType (/op/pack_get I (st.arg_idx)). () else /op/compile_error ("format specifier ':d' requires an integer type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))), false], [.hex_lo, if fmtIsIntType (/op/pack_get I (st.arg_idx)). () else /op/compile_error ("format specifier ':x' requires an integer type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))), false], [.hex_hi, if fmtIsIntType (/op/pack_get I (st.arg_idx)). () else /op/compile_error ("format specifier ':X' requires an integer type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))), false], [.bin, if fmtIsIntType (/op/pack_get I (st.arg_idx)). () else /op/compile_error ("format specifier ':b' requires an integer type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))), false], [.oct, if fmtIsIntType (/op/pack_get I (st.arg_idx)). () else /op/compile_error ("format specifier ':o' requires an integer type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))), false], [.fixed, if fmtIsFloatType (/op/pack_get I (st.arg_idx)). () else /op/compile_error ("format specifier ':f' requires a floating-point type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))), false], [.exp_lo, if fmtIsFloatType (/op/pack_get I (st.arg_idx)). () else /op/compile_error ("format specifier ':e' requires a floating-point type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))), false], [.exp_hi, if fmtIsFloatType (/op/pack_get I (st.arg_idx)). () else /op/compile_error ("format specifier ':E' requires a floating-point type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))), false], [.char, if fmtIsIntType (/op/pack_get I (st.arg_idx)). () else /op/compile_error ("format specifier ':c' requires an integer codepoint type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))), false], [.ptr, if fmtIsPtrType (/op/pack_get I (st.arg_idx)). () else /op/compile_error ("format specifier ':p' requires a pointer type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))), false], [.str, if fmtIsStrType (/op/pack_get I (st.arg_idx)). () else /op/compile_error ("format specifier ':s' requires a string type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))), false]] (); true else false) Bool. fmtCheckAllArgsUsed (if 0 >= fmt_str.len. [] else parseFmtNonEmpty fmt_str 0 0 []) 0 (/op/pack_len I) else false, .../refl/mapRow I (fun T: Type -> Any. Format T), .../refl/mapRow I (fun T: Type -> Any. (Format T).Effects)]` | Format `fmt_str` with compile-time-checked arguments followed by `\n` directly to host `stderr`. |
| `runOut` | `fun self: Stderr, erase Tag: Symbol, $O: Type, $Rest: Row, body: (fun -> O with [Out Tag, ...Rest]) -> O with [/host/Interop, ...Rest]` | Discharge ambient `Out Tag` by forwarding written chunks directly to host `stderr`. |

### `Stdin`

```tess
Stdin = newtype ()
```

Direct host standard input stream handle.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `read` | `fun self: Stdin, $R: Region, buf: str R -> USize with [/host/Interop, /mem/Read R, /mem/Write R]` | Read up to `buf.len` bytes directly from host `stdin` and return the count read. |
| `readAll` | `fun self: Stdin, $R: Region, buf: str R -> USize with [/host/Interop, /mem/Read R, /mem/Write R]` | Read repeatedly from host `stdin` until `buf` is full or EOF, returning total bytes read. |
| `readByte` | `fun self: Stdin -> opt U8 with [/host/Interop]` | Read a single byte directly from host `stdin`, returning `null` at EOF. |
| `runIn` | `fun self: Stdin, erase Tag: Symbol, $O: Type, $Rest: Row, body: (fun -> O with [In Tag, ...Rest]) -> O with [/host/Interop, ...Rest]` | Discharge ambient `In Tag` by reading chunks directly from host `stdin`. |

### `Stdout`

```tess
Stdout = newtype ()
```

Direct host standard output stream handle.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `write` | `fun self: Stdout, $R: Region, bytes: str R -> USize with [/host/Interop, /mem/Read R]` | Write `bytes` directly to host `stdout` and return `bytes.len`. |
| `writeAll` | `fun self: Stdout, $R: Region, bytes: str R -> () with [/host/Interop, /mem/Read R]` | Write all bytes in `bytes` directly to host `stdout`. |
| `writeByte` | `fun self: Stdout, b: U8 -> () with [/host/Interop]` | Write a single byte `b` directly to host `stdout`. |
| `writeInt` | `fun self: Stdout, v: I64 -> () with [/host/Interop]` | Write signed 64-bit integer `v` in decimal directly to host `stdout`. |
| `writeUInt` | `fun self: Stdout, v: U64 -> () with [/host/Interop]` | Write unsigned 64-bit integer `v` in decimal directly to host `stdout`. |
| `writeHex` | `fun self: Stdout, v: U64 -> () with [/host/Interop]` | Write unsigned 64-bit integer `v` in lowercase hexadecimal directly to host `stdout`. |
| `writeF64` | `fun self: Stdout, v: F64 -> () with [/host/Interop]` | Write 64-bit floating-point value `v` directly to host `stdout`. |
| `print` | `fun self: Stdout, $R: Region, s: str R -> () with [/host/Interop, /mem/Read R]` | Write byte slice `s` directly to host `stdout`. |
| `println` | `fun self: Stdout, $R: Region, s: str R -> () with [/host/Interop, /mem/Read R]` | Write byte slice `s` followed by `\n` directly to host `stdout`. |
| `printVal` | `fun self: Stdout, $T: Type, v: T -> () with [/host/Interop, Format T, ...(Format T).Effects]` | Format `v` using its `Format` instance directly to host `stdout`. |
| `printlnVal` | `fun self: Stdout, $T: Type, v: T -> () with [/host/Interop, Format T, ...(Format T).Effects]` | Format `v` followed by `\n` directly to host `stdout`. |
| `printFmt` | `fun self: Stdout, erase fmt_str: str 'Constant, $I: Pack, args: ...I -> () with [/host/Interop, if /op/refl_pack_fold (if 0 >= fmt_str.len. [] else parseFmtNonEmpty fmt_str 0 0 []) true (fun erase acc: Bool, erase _: USize, erase st: FmtStep -> Bool. if st.is_lit. acc else if st.arg_idx >= /op/pack_len I. /op/compile_error ("format placeholder references argument " ++ /op/strify (st.arg_idx) ++ ", but only " ++ /op/strify (/op/pack_len I) ++ " argument(s) provided") else if acc. do _0 = if if st.spec.alt. if st.spec.kind != .hex_lo. if st.spec.kind != .hex_hi. if st.spec.kind != .bin. st.spec.kind != .oct else false else false else false else false. /op/compile_error "alternate form '#' in format specifier requires ':x', ':X', ':b', or ':o'" else (); _1 = if if if st.spec.plus. not fmtIsIntType (/op/pack_get I (st.arg_idx)) else false. not fmtIsFloatType (/op/pack_get I (st.arg_idx)) else false. /op/compile_error ("sign flag '+' requires a numeric type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))) else (); _2 = if if if st.spec.zero_pad. not fmtIsIntType (/op/pack_get I (st.arg_idx)) else false. not fmtIsFloatType (/op/pack_get I (st.arg_idx)) else false. /op/compile_error ("zero-padding '0' requires a numeric type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))) else (); _3 = /op/match (st.spec.kind) [[.default, if if if st.spec.has_precision. not fmtIsFloatType (/op/pack_get I (st.arg_idx)) else false. not fmtIsStrType (/op/pack_get I (st.arg_idx)) else false. /op/compile_error ("precision specifier requires a floating-point or string type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))) else (), false], [.dec, if fmtIsIntType (/op/pack_get I (st.arg_idx)). () else /op/compile_error ("format specifier ':d' requires an integer type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))), false], [.hex_lo, if fmtIsIntType (/op/pack_get I (st.arg_idx)). () else /op/compile_error ("format specifier ':x' requires an integer type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))), false], [.hex_hi, if fmtIsIntType (/op/pack_get I (st.arg_idx)). () else /op/compile_error ("format specifier ':X' requires an integer type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))), false], [.bin, if fmtIsIntType (/op/pack_get I (st.arg_idx)). () else /op/compile_error ("format specifier ':b' requires an integer type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))), false], [.oct, if fmtIsIntType (/op/pack_get I (st.arg_idx)). () else /op/compile_error ("format specifier ':o' requires an integer type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))), false], [.fixed, if fmtIsFloatType (/op/pack_get I (st.arg_idx)). () else /op/compile_error ("format specifier ':f' requires a floating-point type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))), false], [.exp_lo, if fmtIsFloatType (/op/pack_get I (st.arg_idx)). () else /op/compile_error ("format specifier ':e' requires a floating-point type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))), false], [.exp_hi, if fmtIsFloatType (/op/pack_get I (st.arg_idx)). () else /op/compile_error ("format specifier ':E' requires a floating-point type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))), false], [.char, if fmtIsIntType (/op/pack_get I (st.arg_idx)). () else /op/compile_error ("format specifier ':c' requires an integer codepoint type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))), false], [.ptr, if fmtIsPtrType (/op/pack_get I (st.arg_idx)). () else /op/compile_error ("format specifier ':p' requires a pointer type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))), false], [.str, if fmtIsStrType (/op/pack_get I (st.arg_idx)). () else /op/compile_error ("format specifier ':s' requires a string type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))), false]] (); true else false) Bool. fmtCheckAllArgsUsed (if 0 >= fmt_str.len. [] else parseFmtNonEmpty fmt_str 0 0 []) 0 (/op/pack_len I) else false, .../refl/mapRow I (fun T: Type -> Any. Format T), .../refl/mapRow I (fun T: Type -> Any. (Format T).Effects)]` | Format `fmt_str` with compile-time-checked arguments directly to host `stdout`. |
| `printlnFmt` | `fun self: Stdout, erase fmt_str: str 'Constant, $I: Pack, args: ...I -> () with [/host/Interop, if /op/refl_pack_fold (if 0 >= fmt_str.len. [] else parseFmtNonEmpty fmt_str 0 0 []) true (fun erase acc: Bool, erase _: USize, erase st: FmtStep -> Bool. if st.is_lit. acc else if st.arg_idx >= /op/pack_len I. /op/compile_error ("format placeholder references argument " ++ /op/strify (st.arg_idx) ++ ", but only " ++ /op/strify (/op/pack_len I) ++ " argument(s) provided") else if acc. do _0 = if if st.spec.alt. if st.spec.kind != .hex_lo. if st.spec.kind != .hex_hi. if st.spec.kind != .bin. st.spec.kind != .oct else false else false else false else false. /op/compile_error "alternate form '#' in format specifier requires ':x', ':X', ':b', or ':o'" else (); _1 = if if if st.spec.plus. not fmtIsIntType (/op/pack_get I (st.arg_idx)) else false. not fmtIsFloatType (/op/pack_get I (st.arg_idx)) else false. /op/compile_error ("sign flag '+' requires a numeric type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))) else (); _2 = if if if st.spec.zero_pad. not fmtIsIntType (/op/pack_get I (st.arg_idx)) else false. not fmtIsFloatType (/op/pack_get I (st.arg_idx)) else false. /op/compile_error ("zero-padding '0' requires a numeric type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))) else (); _3 = /op/match (st.spec.kind) [[.default, if if if st.spec.has_precision. not fmtIsFloatType (/op/pack_get I (st.arg_idx)) else false. not fmtIsStrType (/op/pack_get I (st.arg_idx)) else false. /op/compile_error ("precision specifier requires a floating-point or string type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))) else (), false], [.dec, if fmtIsIntType (/op/pack_get I (st.arg_idx)). () else /op/compile_error ("format specifier ':d' requires an integer type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))), false], [.hex_lo, if fmtIsIntType (/op/pack_get I (st.arg_idx)). () else /op/compile_error ("format specifier ':x' requires an integer type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))), false], [.hex_hi, if fmtIsIntType (/op/pack_get I (st.arg_idx)). () else /op/compile_error ("format specifier ':X' requires an integer type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))), false], [.bin, if fmtIsIntType (/op/pack_get I (st.arg_idx)). () else /op/compile_error ("format specifier ':b' requires an integer type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))), false], [.oct, if fmtIsIntType (/op/pack_get I (st.arg_idx)). () else /op/compile_error ("format specifier ':o' requires an integer type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))), false], [.fixed, if fmtIsFloatType (/op/pack_get I (st.arg_idx)). () else /op/compile_error ("format specifier ':f' requires a floating-point type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))), false], [.exp_lo, if fmtIsFloatType (/op/pack_get I (st.arg_idx)). () else /op/compile_error ("format specifier ':e' requires a floating-point type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))), false], [.exp_hi, if fmtIsFloatType (/op/pack_get I (st.arg_idx)). () else /op/compile_error ("format specifier ':E' requires a floating-point type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))), false], [.char, if fmtIsIntType (/op/pack_get I (st.arg_idx)). () else /op/compile_error ("format specifier ':c' requires an integer codepoint type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))), false], [.ptr, if fmtIsPtrType (/op/pack_get I (st.arg_idx)). () else /op/compile_error ("format specifier ':p' requires a pointer type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))), false], [.str, if fmtIsStrType (/op/pack_get I (st.arg_idx)). () else /op/compile_error ("format specifier ':s' requires a string type, got " ++ /op/type_name (/op/pack_get I (st.arg_idx))), false]] (); true else false) Bool. fmtCheckAllArgsUsed (if 0 >= fmt_str.len. [] else parseFmtNonEmpty fmt_str 0 0 []) 0 (/op/pack_len I) else false, .../refl/mapRow I (fun T: Type -> Any. Format T), .../refl/mapRow I (fun T: Type -> Any. (Format T).Effects)]` | Format `fmt_str` with compile-time-checked arguments followed by `\n` directly to host `stdout`. |
| `runOut` | `fun self: Stdout, erase Tag: Symbol, $O: Type, $Rest: Row, body: (fun -> O with [Out Tag, ...Rest]) -> O with [/host/Interop, ...Rest]` | Discharge ambient `Out Tag` by forwarding written chunks directly to host `stdout`. |

## Constants

### `host_stderr`

```tess
host_stderr : HostStderr
```

Pre-instantiated `HostStderr` handler.

### `host_stdin`

```tess
host_stdin : HostStdin
```

Pre-instantiated `HostStdin` handler.

### `host_stdout`

```tess
host_stdout : HostStdout
```

Pre-instantiated `HostStdout` handler.

### `stderr`

```tess
stderr : Stderr
```

Pre-instantiated direct host `stderr` handle.

### `stdin`

```tess
stdin : Stdin
```

Pre-instantiated direct host `stdin` handle.

### `stdout`

```tess
stdout : Stdout
```

Pre-instantiated direct host `stdout` handle.

## Functions

### `allocFmt`

```tess
allocFmt : fun
    R: Region
    erase fmt_str: str 'Constant
    $I: Pack
    ...args: I
-> str R with [
    /mem/ReadWrite R
    /mem/Alloc R
    /ctrl/Err
    validateFmt fmt_str I
    ...(/refl/mapRow I (fun T: Type. Format T))
    ...(/refl/mapRow I (fun T: Type. (Format T).Effects))
]
```

Format `fmt_str` with compile-time-checked arguments into a newly allocated byte slice in region `R`.

### `appendFmt`

```tess
appendFmt : fun
    list: ptr $RPtr (/mem/ArrayList $RList U8)
    erase fmt_str: str 'Constant
    $I: Pack
    ...args: I
-> () with [
    /mem/ReadWrite RPtr
    /mem/ReadWrite RList
    /mem/Alloc RList
    /ctrl/Err
    validateFmt fmt_str I
    ...(/refl/mapRow I (fun T: Type. Format T))
    ...(/refl/mapRow I (fun T: Type. (Format T).Effects))
]
```

Append `fmt_str` formatted with compile-time-checked arguments into `list`.

### `arrayListWriter`

```tess
arrayListWriter : fun
    $RPtr: Region
    $RList: Region
    list: ptr RPtr (ArrayList RList U8)
-> ArrayListWriter RList RPtr
```

Construct an `ArrayListWriter` appending written bytes to `list`.

### `bufFmt`

```tess
bufFmt : fun
    buf: str $RBuf
    erase fmt_str: str 'Constant
    $I: Pack
    ...args: I
-> str RBuf with [
    /mem/ReadWrite RBuf
    validateFmt fmt_str I
    ...(/refl/mapRow I (fun T: Type. Format T))
    ...(/refl/mapRow I (fun T: Type. (Format T).Effects))
]
```

Format `fmt_str` with compile-time-checked arguments into caller-provided `buf`, truncating on overflow
and returning the written sub-slice without allocating.

### `bufFmtChecked`

```tess
bufFmtChecked : fun
    buf: str $RBuf
    erase fmt_str: str 'Constant
    $I: Pack
    ...args: I
-> str RBuf with [
    /mem/ReadWrite RBuf
    /ctrl/Reject
    validateFmt fmt_str I
    ...(/refl/mapRow I (fun T: Type. Format T))
    ...(/refl/mapRow I (fun T: Type. (Format T).Effects))
]
```

Format `fmt_str` with compile-time-checked arguments into caller-provided `buf`, unwinding `/ctrl/Reject`
if the formatted output exceeds `buf.len`.

### `bufReader`

```tess
bufReader : fun
    erase Tag: Symbol
    $RBuf: Region
    buf: str RBuf
-> BufReader RBuf Tag
```

Construct a `BufReader` reading from `In Tag` with scratch buffer `buf`.

### `bufWriter`

```tess
bufWriter : fun
    erase Tag: Symbol
    $RBuf: Region
    buf: str RBuf
-> BufWriter RBuf Tag
```

Construct a `BufWriter` flushing to `Out Tag` with scratch buffer `buf`.

### `deriveFormat`

```tess
deriveFormat : fun T: Type -> Format T
```

Alias for `/io/Format.derive`.

### `fixedBufferStream`

```tess
fixedBufferStream : fun $RBuf: Region, buf: str RBuf -> FixedBufferStream RBuf
```

Construct a `FixedBufferStream RBuf` over caller-provided slice `buf`.

### `fmt`

```tess
fmt : fun
    Tag: Symbol
    erase fmt_str: str 'Constant
    $I: Pack
    ...args: I
-> () with [
    Out Tag
    validateFmt fmt_str I
    ...(/refl/mapRow I (fun T: Type. Format T))
    ...(/refl/mapRow I (fun T: Type. (Format T).Effects))
]
```

Format `fmt_str` with compile-time-checked arguments into ambient `Out Tag`.

Supports `{{`/`}}` literal braces, `{}` sequential and `{0}` positional placeholders,
and `[[fill]align][sign][#][0][width][.precision][type]` specifiers (`d`, `x`, `X`, `b`,
`o`, `f`, `e`, `E`, `c`, `p`, `s`), validated at compile time via `/comptime/compileError`.

### `fmtLine`

```tess
fmtLine : fun
    Tag: Symbol
    erase fmt_str: str 'Constant
    $I: Pack
    ...args: I
-> () with [
    Out Tag
    validateFmt fmt_str I
    ...(/refl/mapRow I (fun T: Type. Format T))
    ...(/refl/mapRow I (fun T: Type. (Format T).Effects))
]
```

Format `fmt_str` with compile-time-checked arguments followed by `\n` into ambient `Out Tag`.

### `print`

```tess
print : fun $R: Region, s: str R -> () with [/host/Interop, /mem/Read R]
```

Write a byte slice directly to host `stdout`.

### `printFmt`

```tess
printFmt : fun
    erase fmt_str: str 'Constant
    $I: Pack
    ...args: I
-> () with [
    /host/Interop
    validateFmt fmt_str I
    ...(/refl/mapRow I (fun T: Type. Format T))
    ...(/refl/mapRow I (fun T: Type. (Format T).Effects))
]
```

Format `fmt_str` with compile-time-checked arguments directly to host `stdout`.

### `printVal`

```tess
printVal : fun erase Tag: Symbol, $T: Type, v: T -> ()
    with [Out Tag, Format T, ...(Format T).Effects]
```

Format value `v` to ambient `Out Tag`.

### `println`

```tess
println : fun $R: Region, s: str R -> () with [/host/Interop, /mem/Read R]
```

Write a byte slice followed by `\n` directly to host `stdout`.

### `printlnFmt`

```tess
printlnFmt : fun
    erase fmt_str: str 'Constant
    $I: Pack
    ...args: I
-> () with [
    /host/Interop
    validateFmt fmt_str I
    ...(/refl/mapRow I (fun T: Type. Format T))
    ...(/refl/mapRow I (fun T: Type. (Format T).Effects))
]
```

Format `fmt_str` with compile-time-checked arguments followed by `\n` directly to host `stdout`.

### `printlnVal`

```tess
printlnVal : fun erase Tag: Symbol, $T: Type, v: T -> ()
    with [Out Tag, Format T, ...(Format T).Effects]
```

Format value `v` followed by `\n` to ambient `Out Tag`.

### `read`

```tess
read : fun erase Tag: Symbol, $R: Region, dst: str R -> USize
    with [/mem/Write R, In Tag]
```

Read bytes from ambient `In Tag` into a slice in any region `R`.

### `readAll`

```tess
readAll : fun erase Tag: Symbol, $R: Region, dst: str R -> USize
    with [/mem/Write R, In Tag]
```

Read until `dst` is full or ambient `In Tag` reaches EOF; returns total bytes read.

### `readAllAlloc`

```tess
readAllAlloc : fun R: Region, erase Tag: Symbol -> str R
    with [/ctrl/Err, /mem/Write R, /mem/Read R, Alloc R, In Tag]
```

Drain ambient `In Tag` to EOF into a newly allocated slice in region `R` via `/mem/Alloc R`.

### `readByte`

```tess
readByte : fun erase Tag: Symbol -> opt U8 with [In Tag]
```

Read a single byte from ambient `In Tag`, returning `null` at EOF.

### `readNoEof`

```tess
readNoEof : fun erase Tag: Symbol, $R: Region, dst: str R -> ()
    with [/ctrl/Reject, /mem/Write R, In Tag]
```

Read exactly `dst.len` bytes from ambient `In Tag`, unwinding `/ctrl/Reject` on premature EOF.

### `toStringAlloc`

```tess
toStringAlloc : fun R: Region, $T: Type, v: T -> str R
    with [
        /ctrl/Err
        /mem/Write R
        /mem/Read R
        Alloc R
        Format T
        ...(Format T).Effects
    ]
```

Format any `Format` value into a newly allocated byte slice in region `R` via ambient `/mem/Alloc R`.

### `withArrayListOut`

```tess
withArrayListOut : fun
    erase Tag: Symbol
    $RPtr: Region
    $RList: Region
    list: ptr RPtr (ArrayList RList U8)
    $O: Type
    $Rest: Row
    body: (fun -> O with [Out Tag, ...Rest])
-> O
    with [
        /ctrl/Err
        /mem/Read RPtr
        /mem/Read RList
        /mem/Write RPtr
        /mem/Write RList
        Alloc RList
        ...Rest
    ]
```

Discharge `Out Tag` by appending written bytes into `list`.

### `withSliceIn`

```tess
withSliceIn : fun
    erase Tag: Symbol
    $Rs: Region
    src: str Rs
    $O: Type
    $Rest: Row
    body: (fun -> O with [In Tag, ...Rest])
-> O
    with [/mem/Read Rs, ...Rest]
```

Discharge `In Tag` from an immutable byte slice `src`.

### `withStderr`

```tess
withStderr : fun
    erase Tag: Symbol
    $O: Type
    $Rest: Row
    body: (fun -> O with [Out Tag, ...Rest])
-> O
    with [/host/Interop, ...Rest]
```

Discharge `Out Tag` to direct host `stderr`.

### `withStdin`

```tess
withStdin : fun
    erase Tag: Symbol
    $O: Type
    $Rest: Row
    body: (fun -> O with [In Tag, ...Rest])
-> O
    with [/host/Interop, ...Rest]
```

Discharge `In Tag` from direct host `stdin`.

### `withStdout`

```tess
withStdout : fun
    erase Tag: Symbol
    $O: Type
    $Rest: Row
    body: (fun -> O with [Out Tag, ...Rest])
-> O
    with [/host/Interop, ...Rest]
```

Discharge `Out Tag` to direct host `stdout`.

### `write`

```tess
write : fun erase Tag: Symbol, $R: Region, s: str R -> ()
    with [/mem/Read R, Out Tag]
```

Write a byte slice from any region `R` to ambient `Out Tag`.

### `writeByte`

```tess
writeByte : fun erase Tag: Symbol, b: U8 -> () with [Out Tag]
```

Write a single byte to ambient `Out Tag`.

### `writeF64`

```tess
writeF64 : fun erase Tag: Symbol, v: F64 -> () with [Out Tag]
```

Write a 64-bit floating-point number to ambient `Out Tag`.

### `writeHex`

```tess
writeHex : fun erase Tag: Symbol, v: U64 -> () with [Out Tag]
```

Write a lowercase hexadecimal unsigned 64-bit integer to ambient `Out Tag`.

### `writeInt`

```tess
writeInt : fun erase Tag: Symbol, v: I64 -> () with [Out Tag]
```

Write a decimal signed 64-bit integer to ambient `Out Tag`.

### `writeLine`

```tess
writeLine : fun erase Tag: Symbol, $R: Region, s: str R -> ()
    with [/mem/Read R, Out Tag]
```

Write a byte slice followed by `\n` to ambient `Out Tag`.

### `writeRepeat`

```tess
writeRepeat : fun erase Tag: Symbol, b: U8, count: USize -> () with [Out Tag]
```

Write byte `b` repeated `count` times to ambient `Out Tag`.

### `writeSpaces`

```tess
writeSpaces : fun erase Tag: Symbol, count: USize -> () with [Out Tag]
```

Write `count` ASCII space bytes to ambient `Out Tag`.

### `writeUInt`

```tess
writeUInt : fun erase Tag: Symbol, v: U64 -> () with [Out Tag]
```

Write a decimal unsigned 64-bit integer to ambient `Out Tag`.


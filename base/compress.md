# Module `/compress`

Freestanding pure-Tess CRC-32, Adler-32, DEFLATE (RFC 1951), and zlib (RFC 1950) compression (`/compress/*`).

Provides zero-dependency checksums, decompression (`inflateRaw`, `inflateZlib`), and
LZ77 + Huffman compression (`deflateRaw`, `deflateZlib`) usable identically on native and `wasm32`.

| Item | Kind | Summary |
| --- | --- | --- |
| [`adler32`](#adler32) | Function | Compute the RFC 1950 Adler-32 checksum of `data`. |
| [`adler32Update`](#adler32update) | Function | Update a running RFC 1950 Adler-32 checksum with `data` (pass `1` as initial `adler`). |
| [`crc32`](#crc32) | Function | Compute the IEEE 802.3 CRC-32 checksum of `data`. |
| [`crc32Update`](#crc32update) | Function | Update a running IEEE 802.3 CRC-32 checksum with `data` (pass `0` as initial `crc`). |
| [`default_max_inflate_bytes`](#default_max_inflate_bytes) | Constant | Default maximum decompressed output size in bytes (`256 MiB`) guarding against unbounded expansion. |
| [`deflateGzip`](#deflategzip) | Function | Compress `src` into a newly allocated RFC 1952 gzip byte list in `R`. |
| [`deflateGzipInto`](#deflategzipinto) | Function | Compress `src` into an RFC 1952 gzip stream, appending bytes to `out`. |
| [`deflateRaw`](#deflateraw) | Function | Compress `src` into a newly allocated raw RFC 1951 DEFLATE byte list in `R`. |
| [`deflateRawInto`](#deflaterawinto) | Function | Compress `src` into a raw RFC 1951 DEFLATE bitstream, appending bytes to `out`. `level == 0` emits uncompressed stored blocks; `level` in `1..=9` controls LZ77 search depth. |
| [`deflateZlib`](#deflatezlib) | Function | Compress `src` into a newly allocated RFC 1950 zlib byte list in `R`. |
| [`deflateZlibInto`](#deflatezlibinto) | Function | Compress `src` into an RFC 1950 zlib stream, appending bytes to `out`. |
| [`inflateGzip`](#inflategzip) | Function | Decompress an RFC 1952 gzip stream into a newly allocated byte list in `R`. |
| [`inflateGzipInto`](#inflategzipinto) | Function | Decompress an RFC 1952 gzip stream `src`, appending decompressed bytes to `out` and verifying CRC-32 and ISIZE. |
| [`inflateRaw`](#inflateraw) | Function | Decompress a raw RFC 1951 DEFLATE bitstream `src` into a newly allocated byte list in `R`. |
| [`inflateRawInto`](#inflaterawinto) | Function | Decompress a raw RFC 1951 DEFLATE bitstream `src`, appending output bytes to `out`. |
| [`inflateZlib`](#inflatezlib) | Function | Decompress an RFC 1950 zlib stream `src` into a newly allocated byte list in `R`. |
| [`inflateZlibInto`](#inflatezlibinto) | Function | Decompress an RFC 1950 zlib stream `src`, appending output bytes to `out`. |

## Constants

### `default_max_inflate_bytes`

```tess
default_max_inflate_bytes : USize
```

Default maximum decompressed output size in bytes (`256 MiB`) guarding against unbounded expansion.

## Functions

### `adler32`

```tess
adler32 : fun $R: Region, data: str R -> U32 with [/mem/Read R]
```

Compute the RFC 1950 Adler-32 checksum of `data`.

### `adler32Update`

```tess
adler32Update : fun adler: U32, $R: Region, data: str R -> U32
    with [/mem/Read R]
```

Update a running RFC 1950 Adler-32 checksum with `data` (pass `1` as initial `adler`).

### `crc32`

```tess
crc32 : fun $R: Region, data: str R -> U32 with [/mem/Read R]
```

Compute the IEEE 802.3 CRC-32 checksum of `data`.

### `crc32Update`

```tess
crc32Update : fun crc: U32, $R: Region, data: str R -> U32 with [/mem/Read R]
```

Update a running IEEE 802.3 CRC-32 checksum with `data` (pass `0` as initial `crc`).

### `deflateGzip`

```tess
deflateGzip : fun
    R: Region
    $Rs: Region
    src: str Rs
    level: U8 = 6
-> ArrayList R U8
    with [/ctrl/Err, /mem/Write R, /mem/Read R, /mem/Read Rs, Alloc R]
```

Compress `src` into a newly allocated RFC 1952 gzip byte list in `R`.

### `deflateGzipInto`

```tess
deflateGzipInto : fun
    $Rs: Region
    src: str Rs
    $Ro: Region
    $R: Region
    out: ptr Ro (ArrayList R U8)
    level: U8 = 6
-> ()
    with [
        /ctrl/Err
        /mem/Read R
        /mem/Read Rs
        /mem/Read Ro
        /mem/Write Ro
        /mem/Write R
        Alloc R
    ]
```

Compress `src` into an RFC 1952 gzip stream, appending bytes to `out`.

### `deflateRaw`

```tess
deflateRaw : fun
    R: Region
    $Rs: Region
    src: str Rs
    level: U8 = 6
-> ArrayList R U8
    with [/ctrl/Err, /mem/Write R, /mem/Read R, /mem/Read Rs, Alloc R]
```

Compress `src` into a newly allocated raw RFC 1951 DEFLATE byte list in `R`.

### `deflateRawInto`

```tess
deflateRawInto : fun
    $Rs: Region
    src: str Rs
    $Ro: Region
    $R: Region
    out: ptr Ro (ArrayList R U8)
    level: U8 = 6
-> ()
    with [
        /ctrl/Err
        /mem/Read R
        /mem/Read Rs
        /mem/Read Ro
        /mem/Write Ro
        /mem/Write R
        Alloc R
    ]
```

Compress `src` into a raw RFC 1951 DEFLATE bitstream, appending bytes to `out`.
`level == 0` emits uncompressed stored blocks; `level` in `1..=9` controls LZ77 search depth.

### `deflateZlib`

```tess
deflateZlib : fun
    R: Region
    $Rs: Region
    src: str Rs
    level: U8 = 6
-> ArrayList R U8
    with [/ctrl/Err, /mem/Write R, /mem/Read R, /mem/Read Rs, Alloc R]
```

Compress `src` into a newly allocated RFC 1950 zlib byte list in `R`.

### `deflateZlibInto`

```tess
deflateZlibInto : fun
    $Rs: Region
    src: str Rs
    $Ro: Region
    $R: Region
    out: ptr Ro (ArrayList R U8)
    level: U8 = 6
-> ()
    with [
        /ctrl/Err
        /mem/Read R
        /mem/Read Rs
        /mem/Read Ro
        /mem/Write Ro
        /mem/Write R
        Alloc R
    ]
```

Compress `src` into an RFC 1950 zlib stream, appending bytes to `out`.

### `inflateGzip`

```tess
inflateGzip : fun
    R: Region
    $Rs: Region
    src: str Rs
    max_output: USize = 268435456
-> ArrayList R U8
    with [/ctrl/Err, /mem/Write R, /mem/Read R, /mem/Read Rs, Alloc R]
```

Decompress an RFC 1952 gzip stream into a newly allocated byte list in `R`.

### `inflateGzipInto`

```tess
inflateGzipInto : fun
    $Rs: Region
    src: str Rs
    $Ro: Region
    $R: Region
    out: ptr Ro (ArrayList R U8)
    max_output: USize = 268435456
-> ()
    with [
        /ctrl/Err
        /mem/Read R
        /mem/Read Rs
        /mem/Read Ro
        /mem/Write Ro
        /mem/Write R
        Alloc R
    ]
```

Decompress an RFC 1952 gzip stream `src`, appending decompressed bytes to `out` and verifying CRC-32 and ISIZE.

### `inflateRaw`

```tess
inflateRaw : fun
    R: Region
    $Rs: Region
    src: str Rs
    max_bytes: USize = 268435456
-> ArrayList R U8
    with [/ctrl/Err, /mem/Write R, /mem/Read R, /mem/Read Rs, Alloc R]
```

Decompress a raw RFC 1951 DEFLATE bitstream `src` into a newly allocated byte list in `R`.

### `inflateRawInto`

```tess
inflateRawInto : fun
    $Rs: Region
    src: str Rs
    $Ro: Region
    $R: Region
    out: ptr Ro (ArrayList R U8)
    max_bytes: USize = 268435456
-> ()
    with [
        /ctrl/Err
        /mem/Read R
        /mem/Read Rs
        /mem/Read Ro
        /mem/Write Ro
        /mem/Write R
        Alloc R
    ]
```

Decompress a raw RFC 1951 DEFLATE bitstream `src`, appending output bytes to `out`.

### `inflateZlib`

```tess
inflateZlib : fun
    R: Region
    $Rs: Region
    src: str Rs
    max_bytes: USize = 268435456
    verify_checksum: Bool = true
-> ArrayList R U8
    with [/ctrl/Err, /mem/Write R, /mem/Read R, /mem/Read Rs, Alloc R]
```

Decompress an RFC 1950 zlib stream `src` into a newly allocated byte list in `R`.

### `inflateZlibInto`

```tess
inflateZlibInto : fun
    $Rs: Region
    src: str Rs
    $Ro: Region
    $R: Region
    out: ptr Ro (ArrayList R U8)
    max_bytes: USize = 268435456
    verify_checksum: Bool = true
-> ()
    with [
        /ctrl/Err
        /mem/Read R
        /mem/Read Rs
        /mem/Read Ro
        /mem/Write Ro
        /mem/Write R
        Alloc R
    ]
```

Decompress an RFC 1950 zlib stream `src`, appending output bytes to `out`.


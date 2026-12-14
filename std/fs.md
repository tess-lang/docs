# Module `/fs`

Split read-only (`FsRead`) and write-only (`FsWrite`) filesystem effects,
streaming `FileReader`/`FileWriter` adapters discharging `/io/In` and `/io/Out`,
metadata queries (`stat`/`mtimeNs`), and an in-memory `MemoryFs` virtual filesystem.

```tess
demo = fun R: Region -> () with [/mem/ReadWrite R, /mem/Alloc R, /ctrl/Err].
    vfs = local (/fs/MemoryFs R).empty
    defer vfs.deinit ()
    vfs.putFile "hello.txt" "world" 1
    data = vfs.runRead. fun (). /fs/readFile R "hello.txt"
    defer when data.len > 0. /mem/free data
    /testing/expect. /str/eql data "world"
```

| Item | Kind | Summary |
| --- | --- | --- |
| [`DirIter`](#diriter) | Type | Zero-allocation iterator over a NUL-delimited packed directory listing returned by `readDirPacked`. |
| [`FileKind`](#filekind) | Type | Filesystem entry kind returned by `stat` / `lstat`. |
| [`FileReader`](#filereader) | Type | Streaming read-only file handle backed by ambient `FsRead R`. |
| [`FileStat`](#filestat) | Type | Metadata record describing a filesystem entry's byte size, modification time, and kind. |
| [`FileWriter`](#filewriter) | Type | Streaming write-only file handle backed by ambient `FsWrite R`. |
| [`FsRead`](#fsread) | Effect | Read-only ambient filesystem capability targeting buffer region `R`. |
| [`FsStatus`](#fsstatus) | Type | Low-level status code returned by raw `FsRead` / `FsWrite` operations. |
| [`FsWrite`](#fswrite) | Effect | Write-only ambient filesystem capability targeting buffer region `R`. |
| [`Handle`](#handle) | Type | Opaque open file descriptor handle used by `FsRead` / `FsWrite` and `FileReader` / `FileWriter`. |
| [`HostFsRead`](#hostfsread) | Type | Host filesystem read-only handler backed by `tess_rt/fs_*` across any region `R` on Wasm32 and native targets. |
| [`HostFsWrite`](#hostfswrite) | Type | Host filesystem write-only handler backed by `tess_rt/fs_*` across any region `R` on Wasm32 and native targets. |
| [`MemoryFs`](#memoryfs) | Type | In-memory virtual filesystem (`MemoryFs R`) providing separate read-only and write-only handlers. |
| [`OpenResult`](#openresult) | Type | Raw result returned by `FsRead.openReadRaw` / `FsWrite.openWriteRaw`. |
| [`PathBuf`](#pathbuf) | Type | Stack-allocated path value allowing region-agnostic `FsRead` and `FsWrite` path arguments. |
| [`RawFileStat`](#rawfilestat) | Type | Target-invariant 24-byte stat layout shared with `tess_rt/fs_stat`. |
| [`StatResult`](#statresult) | Type | Raw result returned by `FsRead.statRaw` / `FsRead.lstatRaw`. |
| [`TransferResult`](#transferresult) | Type | Raw byte-transfer result returned by `FsRead.readRaw` / `FsWrite.writeRaw` / path-query ops. |
| [`chmod`](#chmod) | Function | Set POSIX file permission bits (for example `0o755` = `493`) on `path`. |
| [`copyDirRecursive`](#copydirrecursive) | Function | Recursively copy directory contents from `src_dir` into `dst_dir`. |
| [`copyFile`](#copyfile) | Function | Copy a single file from `src` to `dst`, creating missing parent directories as needed. |
| [`cwd`](#cwd) | Function | Query the current working directory into an allocated slice in region `R` via ambient `FsRead R`. |
| [`dirIter`](#diriter-1) | Function | Construct a `DirIter R` over a NUL-separated byte buffer returned by `readDirPacked`. |
| [`exists`](#exists) | Function | Return `true` when `path` exists and is readable via ambient `FsRead R`. |
| [`hostFsRead`](#hostfsread-1) | Function | Construct a `HostFsRead R` handler targeting region `R`. |
| [`hostFsWrite`](#hostfswrite-1) | Function | Construct a `HostFsWrite R` handler targeting region `R`. |
| [`lstat`](#lstat) | Function | Query file metadata without following a trailing symbolic link via ambient `FsRead R`. |
| [`mkdir`](#mkdir) | Function | Create directory `path` (including any missing parent directories) via ambient `FsWrite R`. |
| [`mtimeNs`](#mtimens) | Function | Query file modification timestamp in signed 128-bit nanoseconds via ambient `FsRead R`. |
| [`openRead`](#openread) | Function | Open a streaming read-only `FileReader R` backed by caller scratch slice `buf`. |
| [`openWrite`](#openwrite) | Function | Open a streaming write-only `FileWriter R` backed by caller scratch slice `buf`. |
| [`pathBasename`](#pathbasename) | Function | Return the final path component (filename) of `path`. |
| [`pathDirname`](#pathdirname) | Function | Return the parent directory portion of `path` (empty slice if `path` has no directory separator). |
| [`pathExtension`](#pathextension) | Function | Return the file extension including leading `.` (or empty slice if none). |
| [`pathIsAbsolute`](#pathisabsolute) | Function | Returns `true` if `path` is an absolute POSIX or Windows path. |
| [`pathJoin`](#pathjoin) | Function | Allocate and return the joined path `a/b` in region `R` (returns a copy of `b` if `b` is absolute). |
| [`readDirPacked`](#readdirpacked) | Function | Read directory entry names packed as NUL-terminated UTF-8 strings in region `R` via ambient `FsRead R`. Iterate over the returned slice with `DirIter`. |
| [`readFile`](#readfile) | Function | Read an entire file into a newly allocated `ptr R slice U8` via ambient `/mem/Alloc R` and `FsRead R`. The caller owns the returned slice and frees it via `/mem/free`. |
| [`realpath`](#realpath) | Function | Resolve the canonical absolute path of `path` into an allocated slice in region `R` via ambient `FsRead R`. |
| [`remove`](#remove) | Function | Remove the file, symlink, or empty directory at `path` via ambient `FsWrite R`. |
| [`removeTree`](#removetree) | Function | Recursively remove a file, symlink, or directory tree without following symlinks, returning `true` if removed. |
| [`rename`](#rename) | Function | Atomically rename `old_path` to `new_path` via ambient `FsWrite R`. |
| [`setExecutable`](#setexecutable) | Function | Mark `path` as executable (`0o755`). |
| [`stat`](#stat) | Function | Query file metadata (`size`, `mtime_ns`, `kind`) via ambient `FsRead R`. |
| [`symlink`](#symlink) | Function | Create (or replace) a symbolic link at `link_path` pointing to `target`. |
| [`withReader`](#withreader) | Function | Run `body` with an open `FileReader R`, closing the file on normal or error exit. |
| [`withWriter`](#withwriter) | Function | Run `body` with an open `FileWriter R`, closing the file on normal or error exit. |
| [`writeBytes`](#writebytes) | Function | Write bytes from any region `RD` (such as a `'Constant` string literal) using ambient `/mem/Alloc R` and `FsWrite R`. |
| [`writeFile`](#writefile) | Function | Write an entire slice `ptr R slice U8` to `path` via ambient `FsWrite R`. |

## Effects

### `FsRead`

```tess
FsRead = effect Region
```

Read-only ambient filesystem capability targeting buffer region `R`.

**Operations**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `statRaw` | `fun PathBuf -> StatResult` | Query metadata for `path`, following symbolic links. |
| `lstatRaw` | `fun PathBuf -> StatResult` | Query metadata for `path` without following a trailing symbolic link. |
| `openReadRaw` | `fun PathBuf -> OpenResult` | Open `path` for sequential reading and return a raw open result. |
| `readRaw` | `fun Handle, ptr Self slice U8 -> TransferResult` | Read up to `dst.len` bytes from `handle` into `dst`. |
| `closeReadRaw` | `fun Handle -> ()` | Close a read handle previously opened with `openReadRaw`. |
| `cwdRaw` | `fun ptr Self slice U8 -> TransferResult` | Write the current working directory path into `dst`. |
| `realpathRaw` | `fun PathBuf, ptr Self slice U8 -> TransferResult` | Resolve the canonical absolute path of `path` into `dst`. |
| `listDirRaw` | `fun PathBuf, ptr Self slice U8 -> TransferResult` | Write NUL-terminated entry names of directory `path` into `dst`. |

### `FsWrite`

```tess
FsWrite = effect Region
```

Write-only ambient filesystem capability targeting buffer region `R`.

**Operations**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `openWriteRaw` | `fun PathBuf -> OpenResult` | Create or truncate `path` for sequential writing and return a raw open result. |
| `writeRaw` | `fun Handle, ptr Self slice U8 -> TransferResult` | Write bytes from `data` to `handle` and return the transfer result. |
| `closeWriteRaw` | `fun Handle -> ()` | Close a write handle previously opened with `openWriteRaw`. |
| `renameRaw` | `fun PathBuf, PathBuf -> FsStatus` | Rename or move `old_path` to `new_path`. |
| `removeRaw` | `fun PathBuf -> FsStatus` | Delete the file, symlink, or empty directory at `path`. |
| `mkdirRaw` | `fun PathBuf -> FsStatus` | Create directory `path` and any missing parent directories. |

## Types

### `DirIter`

```tess
DirIter : fun R: Region -> Type
```

Zero-allocation iterator over a NUL-delimited packed directory listing returned by `readDirPacked`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.packed` | `ptr R slice U8` | Backing slice of NUL-terminated UTF-8 entry names. |
| `.pos` | `USize` | Current byte cursor within `.packed`. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun packed: ptr R slice U8 -> DirIter R` | Construct a `DirIter` positioned at the start of `packed`. |
| `next` | `fun $R2: Region, self: ptr R2 (DirIter R) -> opt ptr R slice U8 with [/mem/Read R, /mem/Read R2, /mem/Write R2]` | Return the next directory entry name slice, or `null` when exhausted. |

### `FileKind`

```tess
FileKind = FileKind
```

Filesystem entry kind returned by `stat` / `lstat`.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.unknown` |  | Entry type is unknown or unsupported. |
| `.file` |  | Regular file entry. |
| `.directory` |  | Directory entry. |
| `.symlink` |  | Symbolic link entry. |

### `FileReader`

```tess
FileReader : fun R: Region -> Type
```

Streaming read-only file handle backed by ambient `FsRead R`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.handle` | `Handle` | Underlying open read file handle. |
| `.buf` | `ptr R slice U8` | Caller-supplied scratch slice in region `R` used for cross-region reads. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun handle: Handle, buf: ptr R slice U8 -> FileReader R` | Construct a `FileReader` from an open `handle` and scratch slice `buf`. |
| `close` | `fun self: FileReader R -> () with [FsRead R]` | Close the underlying read file handle. |
| `readInto` | `fun self: FileReader R, dst: ptr R slice U8 -> USize with [/ctrl/Err, /mem/Write R, FsRead R]` | Zero-copy read directly into a slice in region `R`. |
| `read` | `fun self: FileReader R, $Ro: Region, out_buf: ptr Ro slice U8 -> USize with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write Ro, FsRead R]` | Read bytes into a slice in any region `Ro`. |
| `readAll` | `fun self: FileReader R, $Ro: Region, out_buf: ptr Ro slice U8 -> USize with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write Ro, FsRead R]` | Read repeatedly into `out_buf` until full or EOF, returning total bytes read. |
| `readByte` | `fun self: FileReader R -> opt U8 with [/ctrl/Err, /mem/Read R, /mem/Write R, FsRead R]` | Read a single byte from the file, returning `null` at EOF. |
| `runIn` | `fun self: FileReader R, erase Tag: Symbol, $O: Type, $Rest: Row, body: (fun () -> O with [In Tag, ...Rest]) -> O with [/ctrl/Err, /mem/Read R, /mem/Write R, FsRead R, ...Rest]` | Discharge ambient `/io/In Tag` by reading chunks from this file reader. |

### `FileStat`

```tess
FileStat = FileStat
```

Metadata record describing a filesystem entry's byte size, modification time, and kind.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.size` | `U64` | Entry size in bytes. |
| `.mtime_ns` | `I128` | Last modification time in signed nanoseconds since the Unix epoch. |
| `.kind` | `FileKind` | Filesystem entry kind. |

### `FileWriter`

```tess
FileWriter : fun R: Region -> Type
```

Streaming write-only file handle backed by ambient `FsWrite R`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.handle` | `Handle` | Underlying open write file handle. |
| `.buf` | `ptr R slice U8` | Caller-supplied scratch slice in region `R` used for cross-region writes. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun handle: Handle, buf: ptr R slice U8 -> FileWriter R` | Construct a `FileWriter` from an open `handle` and scratch slice `buf`. |
| `close` | `fun self: FileWriter R -> () with [FsWrite R]` | Close the underlying write file handle. |
| `writeFrom` | `fun self: FileWriter R, data: ptr R slice U8 -> USize with [/ctrl/Err, /mem/Read R, FsWrite R]` | Zero-copy write directly from a slice in region `R`. |
| `write` | `fun self: FileWriter R, $Rs: Region, bytes: ptr Rs slice U8 -> USize with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read Rs, FsWrite R]` | Write bytes from a slice in any region `Rs`. |
| `writeAll` | `fun self: FileWriter R, $Rs: Region, bytes: ptr Rs slice U8 -> () with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read Rs, FsWrite R]` | Write all bytes in `bytes` to the file, looping across partial writes. |
| `runOut` | `fun self: FileWriter R, erase Tag: Symbol, $O: Type, $Rest: Row, body: (fun () -> O with [Out Tag, ...Rest]) -> O with [/ctrl/Err, /mem/Read R, /mem/Write R, FsWrite R, ...Rest]` | Discharge ambient `/io/Out Tag` by writing chunks to this file writer. |

### `FsStatus`

```tess
FsStatus = FsStatus
```

Low-level status code returned by raw `FsRead` / `FsWrite` operations.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.ok` |  | Operation completed successfully. |
| `.not_found` |  | Target path or entry does not exist. |
| `.permission_denied` |  | Operation was denied by OS or sandbox permissions. |
| `.buffer_too_small` |  | Caller-supplied destination buffer was too small for the result. |
| `.io_error` |  | Unclassified I/O or invalid-handle failure occurred. |

### `Handle`

```tess
Handle = newtype U32
```

Opaque open file descriptor handle used by `FsRead` / `FsWrite` and `FileReader` / `FileWriter`.

### `HostFsRead`

```tess
HostFsRead : fun R: Region -> Type
```

Host filesystem read-only handler backed by `tess_rt/fs_*` across any region `R` on Wasm32 and native targets.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `run` | `fun self: HostFsRead R, $O: Type, $Rest: Row, body: (fun () -> O with [FsRead R, ...Rest]) -> O with [/host/Interop, /mem/Write R, ...Rest]` | Execute `body` with `FsRead R` discharged against the host filesystem. |

### `HostFsWrite`

```tess
HostFsWrite : fun R: Region -> Type
```

Host filesystem write-only handler backed by `tess_rt/fs_*` across any region `R` on Wasm32 and native targets.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `run` | `fun self: HostFsWrite R, $O: Type, $Rest: Row, body: (fun () -> O with [FsWrite R, ...Rest]) -> O with [/host/Interop, /mem/Read R, ...Rest]` | Execute `body` with `FsWrite R` discharged against the host filesystem. |

### `MemoryFs`

```tess
MemoryFs : fun R: Region -> Type
```

In-memory virtual filesystem (`MemoryFs R`) providing separate read-only and write-only handlers.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.entries` | `ArrayList R struct { .path: PathBuf = PathBuf { .data: /op/repeat (array 4096 U8) (array 1 U8 [/op/convert U8 0]) 4096, .len: 0 }, .data: ArrayList R U8 = ArrayList R U8 { .data: null, .count: 0, .capacity: 0 }, .mtime_ns: I128 = 1, .deleted: Bool = false }` | Stored virtual file entries. |
| `.slots` | `array 16 struct { .active: Bool = false, .is_write: Bool = false, .entry_idx: USize = 0, .cursor: USize = 0 }` | Fixed table of active open file handle slots. |
| `.clock_ns` | `I128` | Monotonic virtual modification-time clock in nanoseconds. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `MemoryFs R` | Empty in-memory filesystem with no files. |
| `deinit` | `fun $R2: Region, self: ptr R2 (MemoryFs R) -> () with [/mem/Read R, /mem/Read R2, /mem/Write R, /mem/Write R2, Alloc R]` | Release all stored file buffers and entry metadata in region `R`. |
| `findEntry` | `fun $R2: Region, self: ptr R2 (MemoryFs R), $RP: Region, path: ptr RP slice U8 -> opt USize with [/mem/Read R, /mem/Read R2, /mem/Read RP]` | Return the entry index for live file `path`, or `null` if not found. |
| `putFile` | `fun $R2: Region, self: ptr R2 (MemoryFs R), $RP: Region, path: ptr RP slice U8, $RD: Region, data: ptr RD slice U8, mtime_ns: I128 -> () with [/ctrl/Err, /mem/Read R, /mem/Read R2, /mem/Write R, /mem/Write R2, Alloc R, /mem/Read RP, /mem/Read RD]` | Insert or overwrite virtual file `path` with `data` and modification timestamp `mtime_ns`. |
| `allocSlot` | `fun $R2: Region, self: ptr R2 (MemoryFs R), entry_idx: USize, is_write: Bool -> opt Handle with [/mem/Read R2, /mem/Write R2]` | Allocate a free open-handle slot for `entry_idx`, returning `null` if all 16 slots are in use. |
| `runRead` | `fun $R2: Region, self: ptr R2 (MemoryFs R), $O: Type, $Rest: Row, body: (fun () -> O with [FsRead R, ...Rest]) -> O with [/mem/Read R, /mem/Read R2, /mem/Write R, /mem/Write R2, ...Rest]` | Discharge read-only `FsRead R` against this in-memory filesystem. |
| `runWrite` | `fun $R2: Region, self: ptr R2 (MemoryFs R), $O: Type, $Rest: Row, body: (fun () -> O with [FsWrite R, ...Rest]) -> O with [/mem/Read R, /mem/Read R2, /mem/Write R, /mem/Write R2, Alloc R, ...Rest]` | Discharge write-only `FsWrite R` against this in-memory filesystem. |

### `OpenResult`

```tess
OpenResult = OpenResult
```

Raw result returned by `FsRead.openReadRaw` / `FsWrite.openWriteRaw`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.status` | `FsStatus` | Status code produced by the open operation. |
| `.handle` | `Handle` | Opened file handle (valid when `.status == .ok`). |

### `PathBuf`

```tess
PathBuf = newtype struct { .data: array 4096 U8 = /op/repeat (array 4096 U8) (array 1 U8 [/op/convert U8 0]) 4096, .len: U16 = 0 }
```

Stack-allocated path value allowing region-agnostic `FsRead` and `FsWrite` path arguments.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.data` | `array 4096 U8` | Fixed-capacity UTF-8 path byte buffer. |
| `.len` | `U16` | Active byte length of the stored path. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `PathBuf` | Empty zero-length path buffer. |
| `fromSlice` | `fun $RP: Region, s: ptr RP slice U8 -> PathBuf with [/ctrl/Err, /mem/Read RP]` | Copy UTF-8 path bytes from `s` into a `PathBuf`, failing with `'PathTooLong` if `s.len > 4096`. |
| `slice` | `fun $R: Region, self: ptr R PathBuf -> ptr R slice U8 with [/mem/Read R]` | Borrow the active path bytes as a slice in region `R`. |

### `RawFileStat`

```tess
RawFileStat = RawFileStat
```

Target-invariant 24-byte stat layout shared with `tess_rt/fs_stat`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.size` | `U64` | File size in bytes. |
| `.mtime_sec` | `I64` | Whole seconds of the last modification timestamp since the Unix epoch. |
| `.mtime_nsec` | `U32` | Sub-second nanosecond offset of the last modification timestamp. |
| `.kind` | `U32` | Raw entry kind tag (`1` for file, `2` for directory, `3` for symlink, `0` for unknown). |

### `StatResult`

```tess
StatResult = StatResult
```

Raw result returned by `FsRead.statRaw` / `FsRead.lstatRaw`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.status` | `FsStatus` | Status code produced by the metadata query. |
| `.stat` | `FileStat` | Entry metadata (valid when `.status == .ok`). |

### `TransferResult`

```tess
TransferResult = TransferResult
```

Raw byte-transfer result returned by `FsRead.readRaw` / `FsWrite.writeRaw` / path-query ops.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.status` | `FsStatus` | Status code produced by the transfer or path query. |
| `.count` | `USize` | Number of bytes transferred, or required buffer length on `.buffer_too_small`. |

## Functions

### `chmod`

```tess
chmod : fun $RP: Region, path: ptr RP slice U8, mode: U32 -> ()
    with [/host/Interop, /ctrl/Err, /mem/Read RP]
```

Set POSIX file permission bits (for example `0o755` = `493`) on `path`.

### `copyDirRecursive`

```tess
copyDirRecursive : fun
    R: Region
    $RS: Region
    src_dir: ptr RS slice U8
    $RD: Region
    dst_dir: ptr RD slice U8
-> ()
    with [
        /ctrl/Err
        /mem/Read R
        /mem/Write R
        /mem/Read RD
        Alloc R
        /mem/Read RS
        FsRead R
        FsWrite R
    ]
```

Recursively copy directory contents from `src_dir` into `dst_dir`.

### `copyFile`

```tess
copyFile : fun
    R: Region
    $RS: Region
    src: ptr RS slice U8
    $RD: Region
    dst: ptr RD slice U8
-> ()
    with [
        /ctrl/Err
        /mem/Read R
        /mem/Write R
        /mem/Read RD
        Alloc R
        /mem/Read RS
        FsRead R
        FsWrite R
    ]
```

Copy a single file from `src` to `dst`, creating missing parent directories as needed.

### `cwd`

```tess
cwd : fun R: Region -> ptr R slice U8
    with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R, FsRead R]
```

Query the current working directory into an allocated slice in region `R` via ambient `FsRead R`.

### `dirIter`

```tess
dirIter : fun $R: Region, packed: ptr R slice U8 -> DirIter R
```

Construct a `DirIter R` over a NUL-separated byte buffer returned by `readDirPacked`.

### `exists`

```tess
exists : fun R: Region, $RP: Region, path: ptr RP slice U8 -> Bool
    with [/mem/Read RP, FsRead R]
```

Return `true` when `path` exists and is readable via ambient `FsRead R`.

### `hostFsRead`

```tess
hostFsRead : fun R: Region -> HostFsRead R
```

Construct a `HostFsRead R` handler targeting region `R`.

### `hostFsWrite`

```tess
hostFsWrite : fun R: Region -> HostFsWrite R
```

Construct a `HostFsWrite R` handler targeting region `R`.

### `lstat`

```tess
lstat : fun R: Region, $RP: Region, path: ptr RP slice U8 -> FileStat
    with [/ctrl/Err, /mem/Read RP, FsRead R]
```

Query file metadata without following a trailing symbolic link via ambient `FsRead R`.

### `mkdir`

```tess
mkdir : fun R: Region, $RP: Region, path: ptr RP slice U8 -> ()
    with [/ctrl/Err, /mem/Read RP, FsWrite R]
```

Create directory `path` (including any missing parent directories) via ambient `FsWrite R`.

### `mtimeNs`

```tess
mtimeNs : fun R: Region, $RP: Region, path: ptr RP slice U8 -> I128
    with [/ctrl/Err, /mem/Read RP, FsRead R]
```

Query file modification timestamp in signed 128-bit nanoseconds via ambient `FsRead R`.

### `openRead`

```tess
openRead : fun
    R: Region
    $RP: Region
    path: ptr RP slice U8
    buf: ptr R slice U8
-> FileReader R
    with [/ctrl/Err, /mem/Read RP, FsRead R]
```

Open a streaming read-only `FileReader R` backed by caller scratch slice `buf`.

### `openWrite`

```tess
openWrite : fun
    R: Region
    $RP: Region
    path: ptr RP slice U8
    buf: ptr R slice U8
-> FileWriter R
    with [/ctrl/Err, /mem/Read RP, FsWrite R]
```

Open a streaming write-only `FileWriter R` backed by caller scratch slice `buf`.

### `pathBasename`

```tess
pathBasename : fun $R: Region, path: ptr R slice U8 -> ptr R slice U8
    with [/mem/Read R]
```

Return the final path component (filename) of `path`.

### `pathDirname`

```tess
pathDirname : fun $R: Region, path: ptr R slice U8 -> ptr R slice U8
    with [/mem/Read R]
```

Return the parent directory portion of `path` (empty slice if `path` has no directory separator).

### `pathExtension`

```tess
pathExtension : fun $R: Region, path: ptr R slice U8 -> ptr R slice U8
    with [/mem/Read R]
```

Return the file extension including leading `.` (or empty slice if none).

### `pathIsAbsolute`

```tess
pathIsAbsolute : fun $R: Region, path: ptr R slice U8 -> Bool with [/mem/Read R]
```

Returns `true` if `path` is an absolute POSIX or Windows path.

### `pathJoin`

```tess
pathJoin : fun
    R: Region
    $R1: Region
    a: ptr R1 slice U8
    $R2: Region
    b: ptr R2 slice U8
-> ptr R slice U8
    with [
        /ctrl/Err
        /mem/Read R
        /mem/Write R
        /mem/Read R2
        Alloc R
        /mem/Read R1
    ]
```

Allocate and return the joined path `a/b` in region `R` (returns a copy of `b` if `b` is absolute).

### `readDirPacked`

```tess
readDirPacked : fun
    R: Region
    $RP: Region
    path: ptr RP slice U8
-> ptr R slice U8
    with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R, /mem/Read RP, FsRead R]
```

Read directory entry names packed as NUL-terminated UTF-8 strings in region `R` via ambient `FsRead R`.
Iterate over the returned slice with `DirIter`.

### `readFile`

```tess
readFile : fun R: Region, $RP: Region, path: ptr RP slice U8 -> ptr R slice U8
    with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R, /mem/Read RP, FsRead R]
```

Read an entire file into a newly allocated `ptr R slice U8` via ambient `/mem/Alloc R` and `FsRead R`.
The caller owns the returned slice and frees it via `/mem/free`.

### `realpath`

```tess
realpath : fun R: Region, $RP: Region, path: ptr RP slice U8 -> ptr R slice U8
    with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R, /mem/Read RP, FsRead R]
```

Resolve the canonical absolute path of `path` into an allocated slice in region `R` via ambient `FsRead R`.

### `remove`

```tess
remove : fun R: Region, $RP: Region, path: ptr RP slice U8 -> ()
    with [/ctrl/Err, /mem/Read RP, FsWrite R]
```

Remove the file, symlink, or empty directory at `path` via ambient `FsWrite R`.

### `removeTree`

```tess
removeTree : fun R: Region, $RP: Region, path: ptr RP slice U8 -> Bool
    with [
        /ctrl/Err
        /mem/Read R
        /mem/Write R
        Alloc R
        /mem/Read RP
        FsRead R
        FsWrite R
    ]
```

Recursively remove a file, symlink, or directory tree without following symlinks, returning `true` if removed.

### `rename`

```tess
rename : fun
    R: Region
    $R1: Region
    old_path: ptr R1 slice U8
    $R2: Region
    new_path: ptr R2 slice U8
-> ()
    with [/ctrl/Err, /mem/Read R2, /mem/Read R1, FsWrite R]
```

Atomically rename `old_path` to `new_path` via ambient `FsWrite R`.

### `setExecutable`

```tess
setExecutable : fun $RP: Region, path: ptr RP slice U8 -> ()
    with [/host/Interop, /ctrl/Err, /mem/Read RP]
```

Mark `path` as executable (`0o755`).

### `stat`

```tess
stat : fun R: Region, $RP: Region, path: ptr RP slice U8 -> FileStat
    with [/ctrl/Err, /mem/Read RP, FsRead R]
```

Query file metadata (`size`, `mtime_ns`, `kind`) via ambient `FsRead R`.

### `symlink`

```tess
symlink : fun
    $RT: Region
    target: ptr RT slice U8
    $RL: Region
    link_path: ptr RL slice U8
-> ()
    with [/host/Interop, /ctrl/Err, /mem/Read RT, /mem/Read RL]
```

Create (or replace) a symbolic link at `link_path` pointing to `target`.

### `withReader`

```tess
withReader : fun
    R: Region
    $RP: Region
    path: ptr RP slice U8
    buf: ptr R slice U8
    $O: Type
    $Rest: Row
    body: (fun FileReader R -> O with [...Rest])
-> O
    with [/ctrl/Err, /mem/Read RP, FsRead R, ...Rest]
```

Run `body` with an open `FileReader R`, closing the file on normal or error exit.

### `withWriter`

```tess
withWriter : fun
    R: Region
    $RP: Region
    path: ptr RP slice U8
    buf: ptr R slice U8
    $O: Type
    $Rest: Row
    body: (fun FileWriter R -> O with [...Rest])
-> O
    with [/ctrl/Err, /mem/Read RP, FsWrite R, ...Rest]
```

Run `body` with an open `FileWriter R`, closing the file on normal or error exit.

### `writeBytes`

```tess
writeBytes : fun
    R: Region
    $RP: Region
    path: ptr RP slice U8
    $RD: Region
    data: ptr RD slice U8
-> ()
    with [
        /ctrl/Err
        /mem/Read R
        /mem/Write R
        /mem/Read RD
        Alloc R
        /mem/Read RP
        FsWrite R
    ]
```

Write bytes from any region `RD` (such as a `'Constant` string literal) using ambient `/mem/Alloc R` and `FsWrite R`.

### `writeFile`

```tess
writeFile : fun
    $RP: Region
    path: ptr RP slice U8
    $R: Region
    data: ptr R slice U8
-> ()
    with [/ctrl/Err, /mem/Read RP, /mem/Read R, FsWrite R]
```

Write an entire slice `ptr R slice U8` to `path` via ambient `FsWrite R`.


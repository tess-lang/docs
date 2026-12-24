# Module `/granite/obj/archive`

Pure-Tess freestanding GNU and BSD static library (`.a`) archiver.

Parses defined global/weak symbols directly from ELF64, Mach-O 64, and COFF/PE64
object buffers and emits deterministic GNU (`/` + `//`) or BSD/Darwin
(`__.SYMDEF SORTED` + `#1/<len>`) archives with zero external `ar` dependency.

| Item | Kind | Summary |
| --- | --- | --- |
| [`ArchiveFormat`](#archiveformat) | Type | Archive format variant (`gnu` for ELF64/COFF, `bsd` for Mach-O 64). |
| [`ArchiveMember`](#archivemember) | Type | Input object member for archive emission. |
| [`emitArchive`](#emitarchive) | Function | Emits a complete static library archive (`.a`) into `out` from `members`. |
| [`formatForTarget`](#formatfortarget) | Function | Returns the canonical archive format for `target`. |

## Types

### `ArchiveFormat`

```tess
ArchiveFormat = ArchiveFormat
```

Archive format variant (`gnu` for ELF64/COFF, `bsd` for Mach-O 64).

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.gnu` | `0` |  |
| `.bsd` | `1` |  |

### `ArchiveMember`

```tess
ArchiveMember : fun Rn: Region, Rb: Region -> Type
```

Input object member for archive emission.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.name` | `str Rn` | Member archive filename (basename, e.g. `"foo.o"`). |
| `.bytes` | `str Rb` | Raw relocatable object file bytes (`.o` / `.obj`). |

## Functions

### `emitArchive`

```tess
emitArchive : fun
    R: Region
    format: ArchiveFormat
    $Rm: Region
    $Rn: Region
    $Rb: Region
    members: ptr Rm slice struct { .name: str Rn, .bytes: str Rb }
    $Ro: Region
    out: ptr Ro (ArrayList R U8)
-> ()
    with [
        /ctrl/Err
        /mem/Read Rn
        /mem/Write R
        /mem/Read R
        /mem/Read Rm
        Alloc R
        /mem/Read Rb
        /mem/Read Ro
        /mem/Write Ro
    ]
```

Emits a complete static library archive (`.a`) into `out` from `members`.

### `formatForTarget`

```tess
formatForTarget : fun target: Target -> ArchiveFormat
```

Returns the canonical archive format for `target`.


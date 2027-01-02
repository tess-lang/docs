# Module `/granite/obj/section`

Target-neutral relocatable object file representation (`ObjFile`, `ObjSection`, `ObjSym`, `ObjReloc`).

| Item | Kind | Summary |
| --- | --- | --- |
| [`ObjFile`](#objfile) | Type | Target-neutral relocatable object file assembled by a backend before container serialization. |
| [`ObjReloc`](#objreloc) | Type | Object relocation referencing an `ObjSym` by index inside `ObjFile.syms`. |
| [`ObjRelocKind`](#objrelockind) | Type | Target-neutral object relocation kind mapped to ELF64 / Mach-O / COFF codes during emission. |
| [`ObjSection`](#objsection) | Type | Object section owning emitted bytes (or zero-fill length for `.bss`/`.tbss`) and relocations. |
| [`ObjSym`](#objsym) | Type | Object symbol entry. |
| [`SectionKind`](#sectionkind) | Type | Section classification for object file emission (ELF64, Mach-O 64, COFF/PE64). |
| [`patchU32`](#patchu32) | Function | Patches a little-endian `U32` at byte offset `off` inside `buf`. |
| [`pushU16`](#pushu16) | Function | Appends a little-endian `U16` to `out`. |
| [`pushU32`](#pushu32) | Function | Appends a little-endian `U32` to `out`. |
| [`pushU64`](#pushu64) | Function | Appends a little-endian `U64` to `out`. |

## Types

### `ObjFile`

```tess
ObjFile : fun R: Region -> Type
```

Target-neutral relocatable object file assembled by a backend before container serialization.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.target` | `Target` |  |
| `.names` | `ArrayList R U8` |  |
| `.sections` | `ArrayList R (ObjSection R)` |  |
| `.syms` | `ArrayList R ObjSym` |  |
| `.sym_buckets` | `ArrayList R U32` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun target: Target -> ObjFile R` |  |
| `deinit` | `fun $R2: Region, self: ptr R2 (ObjFile R) -> () with [/mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, Alloc R]` |  |
| `internName` | `fun $R2: Region, self: ptr R2 (ObjFile R), $Rs: Region, s: str Rs -> U32 with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, /mem/Read Rs, Alloc R]` |  |
| `getName` | `fun $R2: Region, self: ptr R2 (ObjFile R), start: U32, len: U32 -> str R with [/mem/Read R2]` |  |
| `sectionName` | `fun $R2: Region, self: ptr R2 (ObjFile R), sec_idx: U32 -> str R with [/mem/Read R, /mem/Read R2]` |  |
| `symName` | `fun $R2: Region, self: ptr R2 (ObjFile R), sym_idx: U32 -> str R with [/mem/Read R, /mem/Read R2]` |  |
| `getOrCreateSection` | `fun $R2: Region, self: ptr R2 (ObjFile R), $Rn: Region, name: str Rn, kind: SectionKind, align: U32 -> U32 with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, /mem/Read Rn, Alloc R]` | Finds an existing section by exact name or creates a new one. |
| `getSectionPtr` | `fun $R2: Region, self: ptr R2 (ObjFile R), sec_idx: U32 -> ptr R (ObjSection R) with [/mem/Read R, /mem/Read R2]` |  |
| `rehashSyms` | `fun $R2: Region, self: ptr R2 (ObjFile R), new_cap: USize -> () with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, Alloc R]` |  |
| `getOrAddSym` | `fun $R2: Region, self: ptr R2 (ObjFile R), $Rn: Region, name: str Rn, kind: SymKind, linkage: Linkage, is_tls: Bool -> U32 with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, /mem/Read Rn, Alloc R]` | Finds a symbol by name or adds a new undefined/imported symbol entry in O(1) amortized time. |
| `defineSym` | `fun $R2: Region, self: ptr R2 (ObjFile R), sym_idx: U32, sec_idx: U32, offset: U64, size: U64 -> () with [/mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2]` |  |

### `ObjReloc`

```tess
ObjReloc = ObjReloc
```

Object relocation referencing an `ObjSym` by index inside `ObjFile.syms`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.offset` | `U64` |  |
| `.sym_idx` | `U32` |  |
| `.addend` | `I64` |  |
| `.kind` | `ObjRelocKind` |  |

### `ObjRelocKind`

```tess
ObjRelocKind = ObjRelocKind
```

Target-neutral object relocation kind mapped to ELF64 / Mach-O / COFF codes during emission.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.abs64` | `0` |  |
| `.pc32` | `1` |  |
| `.plt32` | `2` |  |
| `.gotpcrel` | `3` |  |
| `.tpoff32` | `4` |  |
| `.gottpoff` | `5` |  |
| `.arm64_call26` | `6` |  |
| `.arm64_jump26` | `7` |  |
| `.arm64_adr_prel_pg_hi21` | `8` |  |
| `.arm64_add_abs_lo12_nc` | `9` |  |
| `.arm64_adr_got_page` | `10` |  |
| `.arm64_ld64_got_lo12_nc` | `11` |  |
| `.arm64_tlsle_hi12` | `12` |  |
| `.arm64_tlsle_lo12` | `13` |  |
| `.coff_rel32` | `14` |  |
| `.coff_addr32nb` | `15` |  |
| `.coff_secrel` | `16` |  |
| `.abs32` | `17` |  |
| `.coff_section` | `18` |  |
| `.macho_x64_tlv` | `19` |  |
| `.macho_arm64_tlvp_page21` | `20` |  |
| `.macho_arm64_tlvp_pageoff12` | `21` |  |
| `.tlsgd` | `22` |  |
| `.arm64_tlsdesc_adr_page21` | `23` |  |
| `.arm64_tlsdesc_ld64_lo12` | `24` |  |
| `.arm64_tlsdesc_add_lo12` | `25` |  |
| `.arm64_tlsdesc_call` | `26` |  |

### `ObjSection`

```tess
ObjSection : fun R: Region -> Type
```

Object section owning emitted bytes (or zero-fill length for `.bss`/`.tbss`) and relocations.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.name_start` | `U32` |  |
| `.name_len` | `U32` |  |
| `.kind` | `SectionKind` |  |
| `.align` | `U32` |  |
| `.bytes` | `ArrayList R U8` |  |
| `.zero_len` | `U64` |  |
| `.relocs` | `ArrayList R ObjReloc` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `ObjSection R` |  |
| `deinit` | `fun $R2: Region, self: ptr R2 (ObjSection R) -> () with [/mem/Write R2, /mem/Read R2, Alloc R]` |  |
| `size` | `fun $R2: Region, self: ptr R2 (ObjSection R) -> U64 with [/mem/Read R2]` |  |
| `alignTo` | `fun $R2: Region, self: ptr R2 (ObjSection R), alignment: U32, fill_byte: U8 -> U64 with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R2, /mem/Read R2, Alloc R]` |  |

### `ObjSym`

```tess
ObjSym = ObjSym
```

Object symbol entry.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.name_start` | `U32` |  |
| `.name_len` | `U32` |  |
| `.kind` | `SymKind` |  |
| `.linkage` | `Linkage` |  |
| `.is_tls` | `Bool` |  |
| `.sec_idx` | `U32` |  |
| `.offset` | `U64` |  |
| `.size` | `U64` |  |

### `SectionKind`

```tess
SectionKind = SectionKind
```

Section classification for object file emission (ELF64, Mach-O 64, COFF/PE64).

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.text` | `0` |  |
| `.rodata` | `1` |  |
| `.data` | `2` |  |
| `.bss` | `3` |  |
| `.tdata` | `4` |  |
| `.tbss` | `5` |  |
| `.eh_frame` | `6` |  |
| `.pdata` | `7` |  |
| `.xdata` | `8` |  |
| `.custom_ro` | `9` |  |
| `.custom_rw` | `10` |  |
| `.debug` | `11` |  |
| `.init_array` | `12` |  |
| `.tlv_vars` | `13` |  |

## Functions

### `patchU32`

```tess
patchU32 : fun $Rb: Region, buf: str Rb, off: USize, v: U32 -> ()
    with [/mem/Write Rb]
```

Patches a little-endian `U32` at byte offset `off` inside `buf`.

### `pushU16`

```tess
pushU16 : fun
    $Ro: Region
    $R: Region
    out: ptr Ro (ArrayList R U8)
    v: U16
-> ()
    with [
        /ctrl/Err
        /mem/Write Ro
        /mem/Read Ro
        /mem/Read R
        /mem/Write R
        Alloc R
    ]
```

Appends a little-endian `U16` to `out`.

### `pushU32`

```tess
pushU32 : fun
    $Ro: Region
    $R: Region
    out: ptr Ro (ArrayList R U8)
    v: U32
-> ()
    with [
        /ctrl/Err
        /mem/Write Ro
        /mem/Read Ro
        /mem/Read R
        /mem/Write R
        Alloc R
    ]
```

Appends a little-endian `U32` to `out`.

### `pushU64`

```tess
pushU64 : fun
    $Ro: Region
    $R: Region
    out: ptr Ro (ArrayList R U8)
    v: U64
-> ()
    with [
        /ctrl/Err
        /mem/Write Ro
        /mem/Read Ro
        /mem/Read R
        /mem/Write R
        Alloc R
    ]
```

Appends a little-endian `U64` to `out`.


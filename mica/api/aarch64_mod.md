# Module `/mica/aarch64/mod`

Public Tess facade for the standalone `aarch64` encode / decode / disassemble library.

| Item | Kind | Summary |
| --- | --- | --- |
| [`AddrMode`](#addrmode) | Type | Load/Store addressing mode. |
| [`Arrangement`](#arrangement) | Type | AdvSIMD vector element arrangement specifier. |
| [`BarrierOpt`](#barrieropt) | Type | Memory barrier domain/access option (4-bit `CRm` encoding). |
| [`Cond`](#cond) | Type | ARMv8-A 4-bit condition code (`0..15`). |
| [`DecodeError`](#decodeerror) | Type | Error produced by `aarch64` decoding. |
| [`DecodedItem`](#decodeditem) | Type | Item yielded by `Disassembler.next`. |
| [`Disassembler`](#disassembler) | Type | Stateful streaming AArch64 disassembler over a byte slice. |
| [`EncodeError`](#encodeerror) | Type | Error produced by `aarch64` encoding. |
| [`ExtendKind`](#extendkind) | Type | Extended-register extension mode (`0..7`). |
| [`FormatOptions`](#formatoptions) | Type | Options controlling ARM UAL text disassembly formatting. |
| [`Instruction`](#instruction) | Type | Structured AArch64 (A64) instruction value. |
| [`Op`](#op) | Type | Canonical AArch64 opcode enum. |
| [`Reg`](#reg) | Type | Architectural AArch64 register identifier (`X`, `W`, `B`, `H`, `S`, `D`, `Q`, and `V` banks). |
| [`ShiftKind`](#shiftkind) | Type | Shifted-register shift type (`0..3`). |
| [`bits`](#bits) | Constant |  |
| [`dec`](#dec) | Constant |  |
| [`decode`](#decode) | Function | Decodes a single 32-bit AArch64 instruction word. |
| [`decodeBytes`](#decodebytes) | Function | Decodes a single 4-byte little-endian AArch64 instruction from `bytes[0 ..< 4]`. |
| [`disassembler`](#disassembler-1) | Function | Convenience constructor inferring the input slice region `R`. |
| [`enc`](#enc) | Constant |  |
| [`encode`](#encode) | Function | Encodes a single AArch64 instruction into its 32-bit hardware word. |
| [`encodeBytes`](#encodebytes) | Function | Encodes a single AArch64 instruction into 4 little-endian bytes inside `dst`. |
| [`fmt`](#fmt) | Constant |  |
| [`format`](#format) | Function | Formats `ix` in standard ARM UAL syntax with default options. |
| [`formatToSlice`](#formattoslice) | Function | Formats `ix` into a fixed caller-provided byte slice, returning the written byte count. |
| [`formatWith`](#formatwith) | Function | Formats `ix` in standard ARM UAL syntax to `Out Tag`. |
| [`inst`](#inst) | Constant |  |
| [`opName`](#opname) | Function | Returns the canonical ARM UAL base mnemonic for `op`. |
| [`parse`](#parse) | Constant |  |
| [`reg`](#reg-1) | Constant |  |
| [`regHwId`](#reghwid) | Function | Returns the 5-bit hardware encoding (`0..31`) of `r` (`sp`/`wsp`/`xzr`/`wzr` all encode as `31`). |
| [`regName`](#regname) | Function | Returns the canonical ARM UAL register name (e.g. `"x0"`, `"sp"`, `"d15"`, `"v0"`). |
| [`regWidth`](#regwidth) | Function | Returns the scalar register bit width (`8`, `16`, `32`, `64`, or `128`). |
| [`table`](#table) | Constant |  |

## Types

### `AddrMode`

```tess
AddrMode = AddrMode
```

Load/Store addressing mode.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.uoff` | `0` |  |
| `.unscaled` | `1` |  |
| `.pre` | `2` |  |
| `.post` | `3` |  |
| `.reg_off` | `4` |  |
| `.signed_off` | `5` |  |
| `.literal` | `6` |  |

### `Arrangement`

```tess
Arrangement = Arrangement
```

AdvSIMD vector element arrangement specifier.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.none` | `0` |  |
| `.b8` | `1` |  |
| `.b16` | `2` |  |
| `.h4` | `3` |  |
| `.h8` | `4` |  |
| `.s2` | `5` |  |
| `.s4` | `6` |  |
| `.d1` | `7` |  |
| `.d2` | `8` |  |

### `BarrierOpt`

```tess
BarrierOpt = BarrierOpt
```

Memory barrier domain/access option (4-bit `CRm` encoding).

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.oshld` | `1` |  |
| `.oshst` | `2` |  |
| `.osh` | `3` |  |
| `.nshld` | `5` |  |
| `.nshst` | `6` |  |
| `.nsh` | `7` |  |
| `.ishld` | `9` |  |
| `.ishst` | `10` |  |
| `.ish` | `11` |  |
| `.ld` | `13` |  |
| `.st` | `14` |  |
| `.sy` | `15` |  |

### `Cond`

```tess
Cond = Cond
```

ARMv8-A 4-bit condition code (`0..15`).

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.eq` | `0` |  |
| `.ne` | `1` |  |
| `.cs` | `2` |  |
| `.cc` | `3` |  |
| `.mi` | `4` |  |
| `.pl` | `5` |  |
| `.vs` | `6` |  |
| `.vc` | `7` |  |
| `.hi` | `8` |  |
| `.ls` | `9` |  |
| `.ge` | `10` |  |
| `.lt` | `11` |  |
| `.gt` | `12` |  |
| `.le` | `13` |  |
| `.al` | `14` |  |
| `.nv` | `15` |  |

### `DecodeError`

```tess
DecodeError = DecodeError
```

Error produced by `aarch64` decoding.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.truncated` | `1` |  |
| `.unknown_opcode` | `2` |  |
| `.invalid_bitmask` | `3` |  |
| `.invalid_operand` | `4` |  |

### `DecodedItem`

```tess
DecodedItem = DecodedItem
```

Item yielded by `Disassembler.next`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.offset` | `USize` |  |
| `.pc` | `U64` |  |
| `.word` | `U32` |  |
| `.inst` | `Instruction` |  |

### `Disassembler`

```tess
Disassembler : fun R: Region -> Type
```

Stateful streaming AArch64 disassembler over a byte slice.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.bytes` | `str R` |  |
| `.pos` | `USize` |  |
| `.base_pc` | `U64` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun bytes: str R, base_pc: U64 -> Disassembler R` |  |
| `offset` | `fun $Rs: Region, self: ptr Rs (Disassembler R) -> USize with [/mem/Read Rs]` |  |
| `remaining` | `fun $Rs: Region, self: ptr Rs (Disassembler R) -> USize with [/mem/Read Rs]` |  |
| `next` | `fun $Rs: Region, self: ptr Rs (Disassembler R) -> opt (Result DecodeError DecodedItem) with [/mem/Read R, /mem/Read Rs, /mem/Write Rs]` |  |

### `EncodeError`

```tess
EncodeError = EncodeError
```

Error produced by `aarch64` encoding.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.unsupported_op` | `1` |  |
| `.invalid_register` | `2` |  |
| `.immediate_out_of_range` | `3` |  |
| `.misaligned_offset` | `4` |  |
| `.invalid_bitmask` | `5` |  |
| `.invalid_mode` | `6` |  |
| `.buffer_too_small` | `7` |  |

### `ExtendKind`

```tess
ExtendKind = ExtendKind
```

Extended-register extension mode (`0..7`).

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.uxtb` | `0` |  |
| `.uxth` | `1` |  |
| `.uxtw` | `2` |  |
| `.uxtx` | `3` |  |
| `.sxtb` | `4` |  |
| `.sxth` | `5` |  |
| `.sxtw` | `6` |  |
| `.sxtx` | `7` |  |

### `FormatOptions`

```tess
FormatOptions = FormatOptions
```

Options controlling ARM UAL text disassembly formatting.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.pc` | `opt U64` | Optional instruction PC (renders PC-relative branch/adr/literal targets as hex addresses). |
| `.use_aliases` | `Bool` | Emit canonical ARM UAL aliases (`mov`, `cmp`, `mul`, `cset`, `lsl`, `stadd`, etc.) when true. |
| `.uppercase_hex` | `Bool` | Emit uppercase hex digits when true. |

### `Instruction`

```tess
Instruction = newtype struct { .op: Op = .nop, .rd: Reg = .x0, .rn: Reg = .x0, .rm: Reg = .x0, .ra: Reg = .x0, .imm: I64 = 0, .imm2: U16 = 0, .cond: Cond = .al, .shift: ShiftKind = .lsl, .extend: ExtendKind = .uxtx, .addr_mode: AddrMode = .uoff, .arr: Arrangement = .none, .flags: U8 = 0 }
```

Structured AArch64 (A64) instruction value.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.op` | `Op` | Canonical A64 opcode. |
| `.rd` | `Reg` | Primary destination or transfer register (`Rd` / `Rt`). |
| `.rn` | `Reg` | First source or base address register (`Rn`). |
| `.rm` | `Reg` | Second source, transfer pair, status, or index register (`Rm` / `Rt2` / `Rs`). |
| `.ra` | `Reg` | Third source or exclusive status register (`Ra` / `Rs` for `STXR`/`STXP`). |
| `.imm` | `I64` | Primary signed/unsigned immediate, byte offset, or logical bitmask value. |
| `.imm2` | `U16` | Secondary immediate (bitfield `imms`, shift amount, `hw`, `sysreg`, `nzcv`, lane index). |
| `.cond` | `Cond` | Condition code (for `B.cond`, `CSEL`/`CSINC`/`CSINV`/`CSNEG`, `CCMP`/`CCMN`, `FCSEL`, `FCCMP`). |
| `.shift` | `ShiftKind` | Shift kind (for shifted-register ops). |
| `.extend` | `ExtendKind` | Extend kind (for extended-register and register-offset memory ops). |
| `.addr_mode` | `AddrMode` | Memory addressing mode. |
| `.arr` | `Arrangement` | Vector arrangement (for AdvSIMD / NEON ops). |
| `.flags` | `U8` | Auxiliary encoding flags (bit 0 = reg-offset scaled `S`, bits 0..1 = BTI target). |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `nop` | `fun -> Instruction` | Builds `nop`. |
| `ret` | `fun rn: Reg -> Instruction` | Builds `ret` (default `x30`). |
| `movReg` | `fun rd: Reg, rm: Reg -> Instruction` | Builds `mov rd, rm` (register move via `orr rd, xzr/wzr, rm`, or `add rd, rn, #0` when SP is used). |
| `cmpImm` | `fun rn: Reg, imm: I64 -> Instruction` | Builds `cmp rn, #imm` (`subs xzr/wzr, rn, #imm`). |
| `cmpReg` | `fun rn: Reg, rm: Reg -> Instruction` | Builds `cmp rn, rm` (`subs xzr/wzr, rn, rm`). |
| `mul` | `fun rd: Reg, rn: Reg, rm: Reg -> Instruction` | Builds `mul rd, rn, rm` (`madd rd, rn, rm, xzr/wzr`). |
| `cset` | `fun rd: Reg, cond: Cond -> Instruction` | Builds `cset rd, cond` (`csinc rd, xzr/wzr, xzr/wzr, invert(cond)`). |
| `lslImm` | `fun rd: Reg, rn: Reg, shift: U8 -> Instruction` | Builds `lsl rd, rn, #shift` via canonical `ubfm`. |
| `lsrImm` | `fun rd: Reg, rn: Reg, shift: U8 -> Instruction` | Builds `lsr rd, rn, #shift` via canonical `ubfm`. |
| `asrImm` | `fun rd: Reg, rn: Reg, shift: U8 -> Instruction` | Builds `asr rd, rn, #shift` via canonical `sbfm`. |

### `Op`

```tess
Op = Op
```

Canonical AArch64 opcode enum.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.adr` | `0` |  |
| `.adrp` | `1` |  |
| `.add_imm` | `2` |  |
| `.adds_imm` | `3` |  |
| `.sub_imm` | `4` |  |
| `.subs_imm` | `5` |  |
| `.and_imm` | `6` |  |
| `.orr_imm` | `7` |  |
| `.eor_imm` | `8` |  |
| `.ands_imm` | `9` |  |
| `.movn` | `10` |  |
| `.movz` | `11` |  |
| `.movk` | `12` |  |
| `.sbfm` | `13` |  |
| `.bfm` | `14` |  |
| `.ubfm` | `15` |  |
| `.extr` | `16` |  |
| `.b` | `17` |  |
| `.bl` | `18` |  |
| `.b_cond` | `19` |  |
| `.cbz` | `20` |  |
| `.cbnz` | `21` |  |
| `.tbz` | `22` |  |
| `.tbnz` | `23` |  |
| `.br` | `24` |  |
| `.blr` | `25` |  |
| `.ret` | `26` |  |
| `.svc` | `27` |  |
| `.hvc` | `28` |  |
| `.smc` | `29` |  |
| `.brk` | `30` |  |
| `.hlt` | `31` |  |
| `.udf` | `32` |  |
| `.nop` | `33` |  |
| `.yield` | `34` |  |
| `.wfe` | `35` |  |
| `.wfi` | `36` |  |
| `.sev` | `37` |  |
| `.sevl` | `38` |  |
| `.csdb` | `39` |  |
| `.bti` | `40` |  |
| `.clrex` | `41` |  |
| `.dsb` | `42` |  |
| `.dmb` | `43` |  |
| `.isb` | `44` |  |
| `.mrs` | `45` |  |
| `.msr` | `46` |  |
| `.ldr_lit` | `47` |  |
| `.ldrsw_lit` | `48` |  |
| `.ldr_fp_lit` | `49` |  |
| `.stp` | `50` |  |
| `.ldp` | `51` |  |
| `.ldpsw` | `52` |  |
| `.stnp` | `53` |  |
| `.ldnp` | `54` |  |
| `.stp_fp` | `55` |  |
| `.ldp_fp` | `56` |  |
| `.stnp_fp` | `57` |  |
| `.ldnp_fp` | `58` |  |
| `.strb` | `59` |  |
| `.ldrb` | `60` |  |
| `.ldrsb` | `61` |  |
| `.strh` | `62` |  |
| `.ldrh` | `63` |  |
| `.ldrsh` | `64` |  |
| `.str` | `65` |  |
| `.ldr` | `66` |  |
| `.ldrsw` | `67` |  |
| `.sturb` | `68` |  |
| `.ldurb` | `69` |  |
| `.ldursb` | `70` |  |
| `.sturh` | `71` |  |
| `.ldurh` | `72` |  |
| `.ldursh` | `73` |  |
| `.stur` | `74` |  |
| `.ldur` | `75` |  |
| `.ldursw` | `76` |  |
| `.str_fp` | `77` |  |
| `.ldr_fp` | `78` |  |
| `.stur_fp` | `79` |  |
| `.ldur_fp` | `80` |  |
| `.stxrb` | `81` |  |
| `.ldxrb` | `82` |  |
| `.stxrh` | `83` |  |
| `.ldxrh` | `84` |  |
| `.stxr` | `85` |  |
| `.ldxr` | `86` |  |
| `.stlxrb` | `87` |  |
| `.ldaxrb` | `88` |  |
| `.stlxrh` | `89` |  |
| `.ldaxrh` | `90` |  |
| `.stlxr` | `91` |  |
| `.ldaxr` | `92` |  |
| `.stxp` | `93` |  |
| `.ldxp` | `94` |  |
| `.stlxp` | `95` |  |
| `.ldaxp` | `96` |  |
| `.stlrb` | `97` |  |
| `.ldarb` | `98` |  |
| `.stlrh` | `99` |  |
| `.ldarh` | `100` |  |
| `.stlr` | `101` |  |
| `.ldar` | `102` |  |
| `.cas` | `103` |  |
| `.casa` | `104` |  |
| `.casl` | `105` |  |
| `.casal` | `106` |  |
| `.casb` | `107` |  |
| `.casab` | `108` |  |
| `.caslb` | `109` |  |
| `.casalb` | `110` |  |
| `.cash` | `111` |  |
| `.casah` | `112` |  |
| `.caslh` | `113` |  |
| `.casalh` | `114` |  |
| `.swp` | `115` |  |
| `.swpa` | `116` |  |
| `.swpl` | `117` |  |
| `.swpal` | `118` |  |
| `.ldadd` | `119` |  |
| `.ldadda` | `120` |  |
| `.ldaddl` | `121` |  |
| `.ldaddal` | `122` |  |
| `.ldclr` | `123` |  |
| `.ldclra` | `124` |  |
| `.ldclrl` | `125` |  |
| `.ldclral` | `126` |  |
| `.ldeor` | `127` |  |
| `.ldeora` | `128` |  |
| `.ldeorl` | `129` |  |
| `.ldeoral` | `130` |  |
| `.ldset` | `131` |  |
| `.ldseta` | `132` |  |
| `.ldsetl` | `133` |  |
| `.ldsetal` | `134` |  |
| `.ldsmax` | `135` |  |
| `.ldsmaxa` | `136` |  |
| `.ldsmaxl` | `137` |  |
| `.ldsmaxal` | `138` |  |
| `.ldsmin` | `139` |  |
| `.ldsmina` | `140` |  |
| `.ldsminl` | `141` |  |
| `.ldsminal` | `142` |  |
| `.ldumax` | `143` |  |
| `.ldumaxa` | `144` |  |
| `.ldumaxl` | `145` |  |
| `.ldumaxal` | `146` |  |
| `.ldumin` | `147` |  |
| `.ldumina` | `148` |  |
| `.lduminl` | `149` |  |
| `.lduminal` | `150` |  |
| `.and_reg` | `151` |  |
| `.bic_reg` | `152` |  |
| `.orr_reg` | `153` |  |
| `.orn_reg` | `154` |  |
| `.eor_reg` | `155` |  |
| `.eon_reg` | `156` |  |
| `.ands_reg` | `157` |  |
| `.bics_reg` | `158` |  |
| `.add_reg` | `159` |  |
| `.adds_reg` | `160` |  |
| `.sub_reg` | `161` |  |
| `.subs_reg` | `162` |  |
| `.add_ext` | `163` |  |
| `.adds_ext` | `164` |  |
| `.sub_ext` | `165` |  |
| `.subs_ext` | `166` |  |
| `.adc` | `167` |  |
| `.adcs` | `168` |  |
| `.sbc` | `169` |  |
| `.sbcs` | `170` |  |
| `.ccmn_reg` | `171` |  |
| `.ccmp_reg` | `172` |  |
| `.ccmn_imm` | `173` |  |
| `.ccmp_imm` | `174` |  |
| `.csel` | `175` |  |
| `.csinc` | `176` |  |
| `.csinv` | `177` |  |
| `.csneg` | `178` |  |
| `.rbit` | `179` |  |
| `.rev16` | `180` |  |
| `.rev32` | `181` |  |
| `.rev` | `182` |  |
| `.clz` | `183` |  |
| `.cls` | `184` |  |
| `.udiv` | `185` |  |
| `.sdiv` | `186` |  |
| `.lslv` | `187` |  |
| `.lsrv` | `188` |  |
| `.asrv` | `189` |  |
| `.rorv` | `190` |  |
| `.crc32b` | `191` |  |
| `.crc32h` | `192` |  |
| `.crc32w` | `193` |  |
| `.crc32x` | `194` |  |
| `.crc32cb` | `195` |  |
| `.crc32ch` | `196` |  |
| `.crc32cw` | `197` |  |
| `.crc32cx` | `198` |  |
| `.madd` | `199` |  |
| `.msub` | `200` |  |
| `.smaddl` | `201` |  |
| `.smsubl` | `202` |  |
| `.smulh` | `203` |  |
| `.umaddl` | `204` |  |
| `.umsubl` | `205` |  |
| `.umulh` | `206` |  |
| `.fmov_reg` | `207` |  |
| `.fmov_gp_to_fp` | `208` |  |
| `.fmov_fp_to_gp` | `209` |  |
| `.fmov_imm` | `210` |  |
| `.fabs` | `211` |  |
| `.fneg` | `212` |  |
| `.fsqrt` | `213` |  |
| `.fcvt` | `214` |  |
| `.frintn` | `215` |  |
| `.frintp` | `216` |  |
| `.frintm` | `217` |  |
| `.frintz` | `218` |  |
| `.frinta` | `219` |  |
| `.frintx` | `220` |  |
| `.frinti` | `221` |  |
| `.fadd` | `222` |  |
| `.fsub` | `223` |  |
| `.fmul` | `224` |  |
| `.fdiv` | `225` |  |
| `.fmax` | `226` |  |
| `.fmin` | `227` |  |
| `.fmaxnm` | `228` |  |
| `.fminnm` | `229` |  |
| `.fmadd` | `230` |  |
| `.fmsub` | `231` |  |
| `.fnmadd` | `232` |  |
| `.fnmsub` | `233` |  |
| `.fcmp` | `234` |  |
| `.fcmpe` | `235` |  |
| `.fcmp_zero` | `236` |  |
| `.fcmpe_zero` | `237` |  |
| `.fccmp` | `238` |  |
| `.fccmpe` | `239` |  |
| `.fcsel` | `240` |  |
| `.scvtf` | `241` |  |
| `.ucvtf` | `242` |  |
| `.fcvtzs` | `243` |  |
| `.fcvtzu` | `244` |  |
| `.fcvtas` | `245` |  |
| `.fcvtau` | `246` |  |
| `.fcvtms` | `247` |  |
| `.fcvtmu` | `248` |  |
| `.fcvtps` | `249` |  |
| `.fcvtpu` | `250` |  |
| `.fcvtns` | `251` |  |
| `.fcvtnu` | `252` |  |
| `.dup_gen` | `253` |  |
| `.umov` | `254` |  |
| `.smov` | `255` |  |
| `.ins_gen` | `256` |  |
| `.add_vec` | `257` |  |
| `.sub_vec` | `258` |  |
| `.mul_vec` | `259` |  |
| `.mla_vec` | `260` |  |
| `.mls_vec` | `261` |  |
| `.and_vec` | `262` |  |
| `.orr_vec` | `263` |  |
| `.eor_vec` | `264` |  |
| `.bic_vec` | `265` |  |
| `.bsl_vec` | `266` |  |
| `.bit_vec` | `267` |  |
| `.bif_vec` | `268` |  |
| `.not_vec` | `269` |  |
| `.neg_vec` | `270` |  |
| `.abs_vec` | `271` |  |
| `.cmeq_vec` | `272` |  |
| `.cmgt_vec` | `273` |  |
| `.cmge_vec` | `274` |  |
| `.cmhi_vec` | `275` |  |
| `.cmhs_vec` | `276` |  |
| `.cmtst_vec` | `277` |  |
| `.fadd_vec` | `278` |  |
| `.fsub_vec` | `279` |  |
| `.fmul_vec` | `280` |  |
| `.fdiv_vec` | `281` |  |
| `.fmla_vec` | `282` |  |
| `.fmls_vec` | `283` |  |
| `.fsqrt_vec` | `284` |  |
| `.fabs_vec` | `285` |  |
| `.fneg_vec` | `286` |  |
| `.fmin_vec` | `287` |  |
| `.fmax_vec` | `288` |  |
| `.fcmeq_vec` | `289` |  |
| `.fcmgt_vec` | `290` |  |
| `.fcmge_vec` | `291` |  |
| `.scvtf_vec` | `292` |  |
| `.ucvtf_vec` | `293` |  |
| `.fcvtzs_vec` | `294` |  |
| `.fcvtzu_vec` | `295` |  |
| `.cnt_vec` | `296` |  |
| `.addv_vec` | `297` |  |
| `.smaxv_vec` | `298` |  |
| `.sminv_vec` | `299` |  |
| `.umaxv_vec` | `300` |  |
| `.uminv_vec` | `301` |  |
| `.zip1_vec` | `302` |  |
| `.zip2_vec` | `303` |  |
| `.uzp1_vec` | `304` |  |
| `.uzp2_vec` | `305` |  |
| `.trn1_vec` | `306` |  |
| `.trn2_vec` | `307` |  |
| `.ext_vec` | `308` |  |
| `.tbl_vec` | `309` |  |

### `Reg`

```tess
Reg = Reg
```

Architectural AArch64 register identifier (`X`, `W`, `B`, `H`, `S`, `D`, `Q`, and `V` banks).

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.x0` | `0` |  |
| `.x1` | `1` |  |
| `.x2` | `2` |  |
| `.x3` | `3` |  |
| `.x4` | `4` |  |
| `.x5` | `5` |  |
| `.x6` | `6` |  |
| `.x7` | `7` |  |
| `.x8` | `8` |  |
| `.x9` | `9` |  |
| `.x10` | `10` |  |
| `.x11` | `11` |  |
| `.x12` | `12` |  |
| `.x13` | `13` |  |
| `.x14` | `14` |  |
| `.x15` | `15` |  |
| `.x16` | `16` |  |
| `.x17` | `17` |  |
| `.x18` | `18` |  |
| `.x19` | `19` |  |
| `.x20` | `20` |  |
| `.x21` | `21` |  |
| `.x22` | `22` |  |
| `.x23` | `23` |  |
| `.x24` | `24` |  |
| `.x25` | `25` |  |
| `.x26` | `26` |  |
| `.x27` | `27` |  |
| `.x28` | `28` |  |
| `.x29` | `29` |  |
| `.x30` | `30` |  |
| `.xzr` | `31` |  |
| `.sp` | `32` |  |
| `.w0` | `33` |  |
| `.w1` | `34` |  |
| `.w2` | `35` |  |
| `.w3` | `36` |  |
| `.w4` | `37` |  |
| `.w5` | `38` |  |
| `.w6` | `39` |  |
| `.w7` | `40` |  |
| `.w8` | `41` |  |
| `.w9` | `42` |  |
| `.w10` | `43` |  |
| `.w11` | `44` |  |
| `.w12` | `45` |  |
| `.w13` | `46` |  |
| `.w14` | `47` |  |
| `.w15` | `48` |  |
| `.w16` | `49` |  |
| `.w17` | `50` |  |
| `.w18` | `51` |  |
| `.w19` | `52` |  |
| `.w20` | `53` |  |
| `.w21` | `54` |  |
| `.w22` | `55` |  |
| `.w23` | `56` |  |
| `.w24` | `57` |  |
| `.w25` | `58` |  |
| `.w26` | `59` |  |
| `.w27` | `60` |  |
| `.w28` | `61` |  |
| `.w29` | `62` |  |
| `.w30` | `63` |  |
| `.wzr` | `64` |  |
| `.wsp` | `65` |  |
| `.b0` | `66` |  |
| `.b1` | `67` |  |
| `.b2` | `68` |  |
| `.b3` | `69` |  |
| `.b4` | `70` |  |
| `.b5` | `71` |  |
| `.b6` | `72` |  |
| `.b7` | `73` |  |
| `.b8` | `74` |  |
| `.b9` | `75` |  |
| `.b10` | `76` |  |
| `.b11` | `77` |  |
| `.b12` | `78` |  |
| `.b13` | `79` |  |
| `.b14` | `80` |  |
| `.b15` | `81` |  |
| `.b16` | `82` |  |
| `.b17` | `83` |  |
| `.b18` | `84` |  |
| `.b19` | `85` |  |
| `.b20` | `86` |  |
| `.b21` | `87` |  |
| `.b22` | `88` |  |
| `.b23` | `89` |  |
| `.b24` | `90` |  |
| `.b25` | `91` |  |
| `.b26` | `92` |  |
| `.b27` | `93` |  |
| `.b28` | `94` |  |
| `.b29` | `95` |  |
| `.b30` | `96` |  |
| `.b31` | `97` |  |
| `.h0` | `98` |  |
| `.h1` | `99` |  |
| `.h2` | `100` |  |
| `.h3` | `101` |  |
| `.h4` | `102` |  |
| `.h5` | `103` |  |
| `.h6` | `104` |  |
| `.h7` | `105` |  |
| `.h8` | `106` |  |
| `.h9` | `107` |  |
| `.h10` | `108` |  |
| `.h11` | `109` |  |
| `.h12` | `110` |  |
| `.h13` | `111` |  |
| `.h14` | `112` |  |
| `.h15` | `113` |  |
| `.h16` | `114` |  |
| `.h17` | `115` |  |
| `.h18` | `116` |  |
| `.h19` | `117` |  |
| `.h20` | `118` |  |
| `.h21` | `119` |  |
| `.h22` | `120` |  |
| `.h23` | `121` |  |
| `.h24` | `122` |  |
| `.h25` | `123` |  |
| `.h26` | `124` |  |
| `.h27` | `125` |  |
| `.h28` | `126` |  |
| `.h29` | `127` |  |
| `.h30` | `128` |  |
| `.h31` | `129` |  |
| `.s0` | `130` |  |
| `.s1` | `131` |  |
| `.s2` | `132` |  |
| `.s3` | `133` |  |
| `.s4` | `134` |  |
| `.s5` | `135` |  |
| `.s6` | `136` |  |
| `.s7` | `137` |  |
| `.s8` | `138` |  |
| `.s9` | `139` |  |
| `.s10` | `140` |  |
| `.s11` | `141` |  |
| `.s12` | `142` |  |
| `.s13` | `143` |  |
| `.s14` | `144` |  |
| `.s15` | `145` |  |
| `.s16` | `146` |  |
| `.s17` | `147` |  |
| `.s18` | `148` |  |
| `.s19` | `149` |  |
| `.s20` | `150` |  |
| `.s21` | `151` |  |
| `.s22` | `152` |  |
| `.s23` | `153` |  |
| `.s24` | `154` |  |
| `.s25` | `155` |  |
| `.s26` | `156` |  |
| `.s27` | `157` |  |
| `.s28` | `158` |  |
| `.s29` | `159` |  |
| `.s30` | `160` |  |
| `.s31` | `161` |  |
| `.d0` | `162` |  |
| `.d1` | `163` |  |
| `.d2` | `164` |  |
| `.d3` | `165` |  |
| `.d4` | `166` |  |
| `.d5` | `167` |  |
| `.d6` | `168` |  |
| `.d7` | `169` |  |
| `.d8` | `170` |  |
| `.d9` | `171` |  |
| `.d10` | `172` |  |
| `.d11` | `173` |  |
| `.d12` | `174` |  |
| `.d13` | `175` |  |
| `.d14` | `176` |  |
| `.d15` | `177` |  |
| `.d16` | `178` |  |
| `.d17` | `179` |  |
| `.d18` | `180` |  |
| `.d19` | `181` |  |
| `.d20` | `182` |  |
| `.d21` | `183` |  |
| `.d22` | `184` |  |
| `.d23` | `185` |  |
| `.d24` | `186` |  |
| `.d25` | `187` |  |
| `.d26` | `188` |  |
| `.d27` | `189` |  |
| `.d28` | `190` |  |
| `.d29` | `191` |  |
| `.d30` | `192` |  |
| `.d31` | `193` |  |
| `.q0` | `194` |  |
| `.q1` | `195` |  |
| `.q2` | `196` |  |
| `.q3` | `197` |  |
| `.q4` | `198` |  |
| `.q5` | `199` |  |
| `.q6` | `200` |  |
| `.q7` | `201` |  |
| `.q8` | `202` |  |
| `.q9` | `203` |  |
| `.q10` | `204` |  |
| `.q11` | `205` |  |
| `.q12` | `206` |  |
| `.q13` | `207` |  |
| `.q14` | `208` |  |
| `.q15` | `209` |  |
| `.q16` | `210` |  |
| `.q17` | `211` |  |
| `.q18` | `212` |  |
| `.q19` | `213` |  |
| `.q20` | `214` |  |
| `.q21` | `215` |  |
| `.q22` | `216` |  |
| `.q23` | `217` |  |
| `.q24` | `218` |  |
| `.q25` | `219` |  |
| `.q26` | `220` |  |
| `.q27` | `221` |  |
| `.q28` | `222` |  |
| `.q29` | `223` |  |
| `.q30` | `224` |  |
| `.q31` | `225` |  |
| `.v0` | `226` |  |
| `.v1` | `227` |  |
| `.v2` | `228` |  |
| `.v3` | `229` |  |
| `.v4` | `230` |  |
| `.v5` | `231` |  |
| `.v6` | `232` |  |
| `.v7` | `233` |  |
| `.v8` | `234` |  |
| `.v9` | `235` |  |
| `.v10` | `236` |  |
| `.v11` | `237` |  |
| `.v12` | `238` |  |
| `.v13` | `239` |  |
| `.v14` | `240` |  |
| `.v15` | `241` |  |
| `.v16` | `242` |  |
| `.v17` | `243` |  |
| `.v18` | `244` |  |
| `.v19` | `245` |  |
| `.v20` | `246` |  |
| `.v21` | `247` |  |
| `.v22` | `248` |  |
| `.v23` | `249` |  |
| `.v24` | `250` |  |
| `.v25` | `251` |  |
| `.v26` | `252` |  |
| `.v27` | `253` |  |
| `.v28` | `254` |  |
| `.v29` | `255` |  |
| `.v30` | `256` |  |
| `.v31` | `257` |  |

### `ShiftKind`

```tess
ShiftKind = ShiftKind
```

Shifted-register shift type (`0..3`).

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.lsl` | `0` |  |
| `.lsr` | `1` |  |
| `.asr` | `2` |  |
| `.ror` | `3` |  |

## Constants

### `bits`

```tess
bits : Module
```

### `dec`

```tess
dec : Module
```

### `enc`

```tess
enc : Module
```

### `fmt`

```tess
fmt : Module
```

### `inst`

```tess
inst : Module
```

### `parse`

```tess
parse : Module
```

### `reg`

```tess
reg : Module
```

### `table`

```tess
table : Module
```

## Functions

### `decode`

```tess
decode : fun word: U32 -> Result DecodeError Instruction
```

Decodes a single 32-bit AArch64 instruction word.

### `decodeBytes`

```tess
decodeBytes : fun $R: Region, bytes: str R -> Result DecodeError Instruction
    with [/mem/Read R]
```

Decodes a single 4-byte little-endian AArch64 instruction from `bytes[0 ..< 4]`.

### `disassembler`

```tess
disassembler : fun $R: Region, bytes: str R, base_pc: U64 -> Disassembler R
```

Convenience constructor inferring the input slice region `R`.

### `encode`

```tess
encode : fun ix: Instruction -> Result EncodeError U32
```

Encodes a single AArch64 instruction into its 32-bit hardware word.

### `encodeBytes`

```tess
encodeBytes : fun
    $R: Region
    dst: str R
    ix: Instruction
-> Result EncodeError U8
    with [/mem/Write R]
```

Encodes a single AArch64 instruction into 4 little-endian bytes inside `dst`.

### `format`

```tess
format : fun erase Tag: Symbol, ix: Instruction -> () with [Out Tag]
```

Formats `ix` in standard ARM UAL syntax with default options.

### `formatToSlice`

```tess
formatToSlice : fun
    $R: Region
    buf: str R
    ix: Instruction
    opts: FormatOptions
-> USize
    with [/mem/Read R, /mem/Write R]
```

Formats `ix` into a fixed caller-provided byte slice, returning the written byte count.

### `formatWith`

```tess
formatWith : fun erase Tag: Symbol, ix: Instruction, opts: FormatOptions -> ()
    with [Out Tag]
```

Formats `ix` in standard ARM UAL syntax to `Out Tag`.

### `opName`

```tess
opName : fun op: Op -> str 'Constant
```

Returns the canonical ARM UAL base mnemonic for `op`.

### `regHwId`

```tess
regHwId : fun r: Reg -> U8
```

Returns the 5-bit hardware encoding (`0..31`) of `r` (`sp`/`wsp`/`xzr`/`wzr` all encode as `31`).

### `regName`

```tess
regName : fun r: Reg -> str 'Constant
```

Returns the canonical ARM UAL register name (e.g. `"x0"`, `"sp"`, `"d15"`, `"v0"`).

### `regWidth`

```tess
regWidth : fun r: Reg -> U16
```

Returns the scalar register bit width (`8`, `16`, `32`, `64`, or `128`).


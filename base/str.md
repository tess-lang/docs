# Module `/str`

Standard string, byte-slice, ASCII, and integer/float parsing and formatting utilities (`/str/*`).

```tess
trimmed = /str/trim "  42  "
parsed = /str/parseU64 trimmed catch 0
```

| Item | Kind | Summary |
| --- | --- | --- |
| [`cmp`](#cmp) | Function | Lexicographic byte comparison: returns `< 0`, `0`, or `> 0`. |
| [`concat`](#concat) | Function | Allocate a new byte slice in region `R` containing `a` followed by `b`. |
| [`contains`](#contains) | Function | Returns `true` if `needle` occurs anywhere inside `haystack`. |
| [`endsWith`](#endswith) | Function | Returns `true` if `s` ends with byte slice `suffix`. |
| [`eql`](#eql) | Function | Returns `true` if `a` and `b` have identical byte contents. |
| [`formatF64`](#formatf64) | Function | formats an IEEE-754 `F64` into `buf` (`%g`-style, 6 significant digits) and returns the written sub-slice |
| [`formatF64Exp`](#formatf64exp) | Function | Format an IEEE-754 `F64` into `buf` in scientific notation (`e` or `E`) with `prec` fractional digits (clamped to `0..=17`). |
| [`formatF64Fixed`](#formatf64fixed) | Function | Format an IEEE-754 `F64` into `buf` in fixed-point decimal notation with `prec` fractional digits (clamped to `0..=18`). |
| [`formatHex`](#formathex) | Function | formats an unsigned 64-bit integer into `buf` in lowercase base 16 and returns the written sub-slice |
| [`formatHexUpper`](#formathexupper) | Function | Format an unsigned 64-bit integer into `buf` in uppercase base 16 and return the written sub-slice. |
| [`formatI256`](#formati256) | Function | formats a signed 256-bit integer into `buf` in base 10 and returns the written sub-slice |
| [`formatInt`](#formatint) | Function | formats a signed 64-bit integer into `buf` in base 10 and returns the written sub-slice |
| [`formatRadixU256`](#formatradixu256) | Function | Format an unsigned 256-bit integer into `buf` in base `radix` (`2`, `8`, `10`, or `16`) and return the written sub-slice. |
| [`formatRadixU64`](#formatradixu64) | Function | Format an unsigned 64-bit integer into `buf` in base `radix` (`2`, `8`, `10`, or `16`) and return the written sub-slice. |
| [`formatU256`](#formatu256) | Function | formats an unsigned 256-bit integer into `buf` in base 10 and returns the written sub-slice |
| [`formatUInt`](#formatuint) | Function | formats an unsigned 64-bit integer into `buf` in base 10 and returns the written sub-slice |
| [`hexDigitLower`](#hexdigitlower) | Function | Convert the low 4 bits of `nibble` into a lowercase ASCII hex digit (`'0'..'9'`, `'a'..'f'`). |
| [`hexDigitUpper`](#hexdigitupper) | Function | Convert the low 4 bits of `nibble` into an uppercase ASCII hex digit (`'0'..'9'`, `'A'..'F'`). |
| [`indexOf`](#indexof) | Function | Index of the first occurrence of `needle` in `haystack`, or `null` if absent. |
| [`indexOfByte`](#indexofbyte) | Function | Index of the first occurrence of byte `b` in `s`, or `null` if absent. |
| [`isAlpha`](#isalpha) | Function | Returns `true` for ASCII alphabetic letters. |
| [`isAlphanumeric`](#isalphanumeric) | Function | Returns `true` for ASCII letters or decimal digits. |
| [`isDigit`](#isdigit) | Function | Returns `true` for ASCII decimal digits `'0'..'9'`. |
| [`isEmpty`](#isempty) | Function | Returns `true` if `s` has length 0. |
| [`isHexDigit`](#ishexdigit) | Function | Returns `true` for ASCII hexadecimal digits `'0'..'9'`, `'a'..'f'`, `'A'..'F'`. |
| [`isLower`](#islower) | Function | Returns `true` for ASCII lowercase letters `'a'..'z'`. |
| [`isUpper`](#isupper) | Function | Returns `true` for ASCII uppercase letters `'A'..'Z'`. |
| [`isWhitespace`](#iswhitespace) | Function | Returns `true` for ASCII whitespace (`' '`, `'\t'`, `'\n'`, `'\r'`). |
| [`len`](#len) | Function | Byte length of `s`. |
| [`parseF64`](#parsef64) | Function | parses a decimal floating-point number (`[+-]?digits(.digits)?([eE][+-]?digits)?`) into `F64` |
| [`parseHexDigit`](#parsehexdigit) | Function | Parse an ASCII hexadecimal digit `'0'..'9'`, `'a'..'f'`, `'A'..'F'` into `0..15`, or `null` if invalid. |
| [`parseHexU64`](#parsehexu64) | Function | parses an unsigned hexadecimal integer (without `0x` prefix) into `U64` |
| [`parseHexU64Prefixed`](#parsehexu64prefixed) | Function | Parse an unsigned hexadecimal integer with an optional `0x` or `0X` prefix into `U64`. |
| [`parseI32`](#parsei32) | Function | Parse a base-10 signed 32-bit integer (optional leading `+`/`-`), unwinding `/ctrl/Reject` on error or overflow. |
| [`parseI64`](#parsei64) | Function | Parse a base-10 signed 64-bit integer (optional leading `+`/`-`), unwinding `/ctrl/Reject` on error or overflow. |
| [`parseU32`](#parseu32) | Function | Parse a base-10 unsigned 32-bit integer, unwinding `/ctrl/Reject` on invalid syntax or overflow. |
| [`parseU64`](#parseu64) | Function | Parse a base-10 unsigned 64-bit integer, unwinding `/ctrl/Reject` on invalid syntax or overflow. |
| [`startsWith`](#startswith) | Function | Returns `true` if `s` starts with byte slice `prefix`. |
| [`toLower`](#tolower) | Function | Convert an ASCII uppercase byte to lowercase (leaves other bytes unchanged). |
| [`toUpper`](#toupper) | Function | Convert an ASCII lowercase byte to uppercase (leaves other bytes unchanged). |
| [`trim`](#trim) | Function | Strip leading and trailing ASCII whitespace from `s` without allocating. |
| [`trimEnd`](#trimend) | Function | Strip trailing ASCII whitespace from `s` without allocating. |
| [`trimStart`](#trimstart) | Function | Strip leading ASCII whitespace from `s` without allocating. |

## Functions

### `cmp`

```tess
cmp : fun $R1: Region, a: str R1, $R2: Region, b: str R2 -> I32
    with [/mem/Read R1, /mem/Read R2]
```

Lexicographic byte comparison: returns `< 0`, `0`, or `> 0`.

### `concat`

```tess
concat : fun R: Region, $R1: Region, a: str R1, $R2: Region, b: str R2 -> str R
    with [
        /ctrl/Err
        /mem/Read R2
        /mem/Write R
        /mem/Read R
        /mem/Read R1
        Alloc R
    ]
```

Allocate a new byte slice in region `R` containing `a` followed by `b`.

### `contains`

```tess
contains : fun
    $R1: Region
    haystack: str R1
    $R2: Region
    needle: str R2
-> Bool
    with [/mem/Read R1, /mem/Read R2]
```

Returns `true` if `needle` occurs anywhere inside `haystack`.

### `endsWith`

```tess
endsWith : fun $R1: Region, s: str R1, $R2: Region, suffix: str R2 -> Bool
    with [/mem/Read R1, /mem/Read R2]
```

Returns `true` if `s` ends with byte slice `suffix`.

### `eql`

```tess
eql : fun $R1: Region, a: str R1, $R2: Region, b: str R2 -> Bool
    with [/mem/Read R1, /mem/Read R2]
```

Returns `true` if `a` and `b` have identical byte contents.

### `formatF64`

```tess
formatF64 : fun $R: Region, buf: str R, val_in: F64 -> str R
    with [/ctrl/Reject, /mem/Write R, /mem/Read R]
```

formats an IEEE-754 `F64` into `buf` (`%g`-style, 6 significant digits) and returns the written sub-slice

### `formatF64Exp`

```tess
formatF64Exp : fun
    $R: Region
    buf: str R
    val_in: F64
    prec: USize
    upper: Bool
-> str R
    with [/ctrl/Reject, /mem/Write R, /mem/Read R]
```

Format an IEEE-754 `F64` into `buf` in scientific notation (`e` or `E`) with `prec` fractional digits (clamped to `0..=17`).

### `formatF64Fixed`

```tess
formatF64Fixed : fun $R: Region, buf: str R, val_in: F64, prec: USize -> str R
    with [/ctrl/Reject, /mem/Write R, /mem/Read R]
```

Format an IEEE-754 `F64` into `buf` in fixed-point decimal notation with `prec` fractional digits (clamped to `0..=18`).

### `formatHex`

```tess
formatHex : fun $R: Region, buf: str R, val_in: U64 -> str R
    with [/ctrl/Reject, /mem/Write R, /mem/Read R]
```

formats an unsigned 64-bit integer into `buf` in lowercase base 16 and returns the written sub-slice

### `formatHexUpper`

```tess
formatHexUpper : fun $R: Region, buf: str R, val_in: U64 -> str R
    with [/ctrl/Reject, /mem/Write R, /mem/Read R]
```

Format an unsigned 64-bit integer into `buf` in uppercase base 16 and return the written sub-slice.

### `formatI256`

```tess
formatI256 : fun $R: Region, buf: str R, val_in: I256 -> str R
    with [/ctrl/Reject, /mem/Write R, /mem/Read R]
```

formats a signed 256-bit integer into `buf` in base 10 and returns the written sub-slice

### `formatInt`

```tess
formatInt : fun $R: Region, buf: str R, val_in: I64 -> str R
    with [/ctrl/Reject, /mem/Write R, /mem/Read R]
```

formats a signed 64-bit integer into `buf` in base 10 and returns the written sub-slice

### `formatRadixU256`

```tess
formatRadixU256 : fun
    $R: Region
    buf: str R
    val_in: U256
    radix: U8
    upper: Bool
-> str R
    with [/ctrl/Reject, /mem/Write R, /mem/Read R]
```

Format an unsigned 256-bit integer into `buf` in base `radix` (`2`, `8`, `10`, or `16`) and return the written sub-slice.

### `formatRadixU64`

```tess
formatRadixU64 : fun
    $R: Region
    buf: str R
    val_in: U64
    radix: U8
    upper: Bool
-> str R
    with [/ctrl/Reject, /mem/Write R, /mem/Read R]
```

Format an unsigned 64-bit integer into `buf` in base `radix` (`2`, `8`, `10`, or `16`) and return the written sub-slice.

### `formatU256`

```tess
formatU256 : fun $R: Region, buf: str R, val_in: U256 -> str R
    with [/ctrl/Reject, /mem/Write R, /mem/Read R]
```

formats an unsigned 256-bit integer into `buf` in base 10 and returns the written sub-slice

### `formatUInt`

```tess
formatUInt : fun $R: Region, buf: str R, val_in: U64 -> str R
    with [/ctrl/Reject, /mem/Write R, /mem/Read R]
```

formats an unsigned 64-bit integer into `buf` in base 10 and returns the written sub-slice

### `hexDigitLower`

```tess
hexDigitLower : fun nibble: U8 -> U8
```

Convert the low 4 bits of `nibble` into a lowercase ASCII hex digit (`'0'..'9'`, `'a'..'f'`).

### `hexDigitUpper`

```tess
hexDigitUpper : fun nibble: U8 -> U8
```

Convert the low 4 bits of `nibble` into an uppercase ASCII hex digit (`'0'..'9'`, `'A'..'F'`).

### `indexOf`

```tess
indexOf : fun
    $R1: Region
    haystack: str R1
    $R2: Region
    needle: str R2
-> opt USize
    with [/mem/Read R1, /mem/Read R2]
```

Index of the first occurrence of `needle` in `haystack`, or `null` if absent.

### `indexOfByte`

```tess
indexOfByte : fun $R: Region, s: str R, b: U8 -> opt USize with [/mem/Read R]
```

Index of the first occurrence of byte `b` in `s`, or `null` if absent.

### `isAlpha`

```tess
isAlpha : fun c: U8 -> Bool
```

Returns `true` for ASCII alphabetic letters.

### `isAlphanumeric`

```tess
isAlphanumeric : fun c: U8 -> Bool
```

Returns `true` for ASCII letters or decimal digits.

### `isDigit`

```tess
isDigit : fun c: U8 -> Bool
```

Returns `true` for ASCII decimal digits `'0'..'9'`.

### `isEmpty`

```tess
isEmpty : fun $R: Region, s: str R -> Bool
```

Returns `true` if `s` has length 0.

### `isHexDigit`

```tess
isHexDigit : fun c: U8 -> Bool
```

Returns `true` for ASCII hexadecimal digits `'0'..'9'`, `'a'..'f'`, `'A'..'F'`.

### `isLower`

```tess
isLower : fun c: U8 -> Bool
```

Returns `true` for ASCII lowercase letters `'a'..'z'`.

### `isUpper`

```tess
isUpper : fun c: U8 -> Bool
```

Returns `true` for ASCII uppercase letters `'A'..'Z'`.

### `isWhitespace`

```tess
isWhitespace : fun c: U8 -> Bool
```

Returns `true` for ASCII whitespace (`' '`, `'\t'`, `'\n'`, `'\r'`).

### `len`

```tess
len : fun $R: Region, s: str R -> USize
```

Byte length of `s`.

### `parseF64`

```tess
parseF64 : fun $R: Region, s: str R -> F64 with [/ctrl/Reject, /mem/Read R]
```

parses a decimal floating-point number (`[+-]?digits(.digits)?([eE][+-]?digits)?`) into `F64`

### `parseHexDigit`

```tess
parseHexDigit : fun c: U8 -> opt U8
```

Parse an ASCII hexadecimal digit `'0'..'9'`, `'a'..'f'`, `'A'..'F'` into `0..15`, or `null` if invalid.

### `parseHexU64`

```tess
parseHexU64 : fun $R: Region, s: str R -> U64 with [/ctrl/Reject, /mem/Read R]
```

parses an unsigned hexadecimal integer (without `0x` prefix) into `U64`

### `parseHexU64Prefixed`

```tess
parseHexU64Prefixed : fun $R: Region, s: str R -> U64
    with [/ctrl/Reject, /mem/Read R]
```

Parse an unsigned hexadecimal integer with an optional `0x` or `0X` prefix into `U64`.

### `parseI32`

```tess
parseI32 : fun $R: Region, s: str R -> I32 with [/ctrl/Reject, /mem/Read R]
```

Parse a base-10 signed 32-bit integer (optional leading `+`/`-`), unwinding `/ctrl/Reject` on error or overflow.

### `parseI64`

```tess
parseI64 : fun $R: Region, s: str R -> I64 with [/ctrl/Reject, /mem/Read R]
```

Parse a base-10 signed 64-bit integer (optional leading `+`/`-`), unwinding `/ctrl/Reject` on error or overflow.

### `parseU32`

```tess
parseU32 : fun $R: Region, s: str R -> U32 with [/ctrl/Reject, /mem/Read R]
```

Parse a base-10 unsigned 32-bit integer, unwinding `/ctrl/Reject` on invalid syntax or overflow.

### `parseU64`

```tess
parseU64 : fun $R: Region, s: str R -> U64 with [/ctrl/Reject, /mem/Read R]
```

Parse a base-10 unsigned 64-bit integer, unwinding `/ctrl/Reject` on invalid syntax or overflow.

### `startsWith`

```tess
startsWith : fun $R1: Region, s: str R1, $R2: Region, prefix: str R2 -> Bool
    with [/mem/Read R1, /mem/Read R2]
```

Returns `true` if `s` starts with byte slice `prefix`.

### `toLower`

```tess
toLower : fun c: U8 -> U8
```

Convert an ASCII uppercase byte to lowercase (leaves other bytes unchanged).

### `toUpper`

```tess
toUpper : fun c: U8 -> U8
```

Convert an ASCII lowercase byte to uppercase (leaves other bytes unchanged).

### `trim`

```tess
trim : fun $R: Region, s: str R -> str R with [/mem/Read R]
```

Strip leading and trailing ASCII whitespace from `s` without allocating.

### `trimEnd`

```tess
trimEnd : fun $R: Region, s: str R -> str R with [/mem/Read R]
```

Strip trailing ASCII whitespace from `s` without allocating.

### `trimStart`

```tess
trimStart : fun $R: Region, s: str R -> str R with [/mem/Read R]
```

Strip leading ASCII whitespace from `s` without allocating.


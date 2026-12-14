# Module `/unicode`

Unicode 18.0.0 encoding, property lookup, display width, grapheme segmentation, case folding, and normalization.

Tables are generated from the official Unicode 18.0.0 UCD (`https://www.unicode.org/Public/18.0.0/ucd/`)
via `tess build unicode-gen` and stored as compact 3-stage lookup and binary-search tables so unused
subsystems are dead-code eliminated at link time.

```tess
count = /unicode/graphemeCount "e\u0301🎉"
width = /unicode/strWidth "hello 世界"
```

| Item | Kind | Summary |
| --- | --- | --- |
| [`DecodedCp`](#decodedcp) | Type | A decoded Unicode scalar value together with the number of code units consumed. |
| [`GeneralCategory`](#generalcategory) | Type | Unicode General Category (`gc`) enumeration covering all 30 UCD categories. |
| [`GraphemeBreak`](#graphemebreak) | Type | UAX #29 Grapheme_Cluster_Break property values used for grapheme cluster segmentation. |
| [`GraphemeIter`](#graphemeiter) | Type | Iterator yielding UAX #29 extended grapheme cluster slices from a UTF-8 string. |
| [`Utf8Iter`](#utf8iter) | Type | Streaming UTF-8 codepoint iterator over a borrowed byte slice. |
| [`appendUtf8`](#appendutf8) | Function | Append scalar `cp` encoded as UTF-8 to `out`, substituting `U+FFFD` for non-scalar values. |
| [`caseFold`](#casefold) | Function | Map `cp` to its Unicode Simple/Common case-folded scalar value. |
| [`charWidth`](#charwidth) | Function | Return the terminal cell display width (`0`, `1`, or `2`) of scalar `cp` per UAX #11. |
| [`combiningClass`](#combiningclass) | Function | Return the Unicode Canonical Combining Class (`0..255`) of codepoint `cp`. |
| [`countCodepoints`](#countcodepoints) | Function | Count the number of Unicode codepoints in `bytes`, treating each invalid byte as one replacement character. |
| [`decodeSurrogatePair`](#decodesurrogatepair) | Function | Combine a UTF-16 high and low surrogate pair into a supplementary Unicode scalar value. |
| [`decodeUtf16`](#decodeutf16) | Function | Decode one valid UTF-16 codepoint starting at `pos`; return `null` on lone surrogate or end of slice. |
| [`decodeUtf8`](#decodeutf8) | Function | Decode one valid UTF-8 codepoint starting at `pos`; return `null` on invalid UTF-8 or end of slice. |
| [`encodeUtf16`](#encodeutf16) | Function | Encode scalar `cp` into UTF-16 code units in `dst`, returning the unit count written or `null` if invalid or too small. |
| [`encodeUtf8`](#encodeutf8) | Function | Encode scalar `cp` into `dst` as UTF-8, returning the number of bytes written or `null` if invalid or too small. |
| [`eqlIgnoreCase`](#eqlignorecase) | Function | Compare two UTF-8 strings for equality under Unicode simple/common case folding. |
| [`generalCategory`](#generalcategory-1) | Function | Return the Unicode General Category of codepoint `cp`. |
| [`graphemeBreak`](#graphemebreak-1) | Function | Return the UAX #29 `Grapheme_Cluster_Break` property for codepoint `cp`. |
| [`graphemeCount`](#graphemecount) | Function | Count the number of UAX #29 extended grapheme clusters in UTF-8 string `s`. |
| [`graphemeIter`](#graphemeiter-1) | Function | Create a UAX #29 extended grapheme cluster iterator over `s`. |
| [`isBinCont`](#isbincont) | Function | Return `true` when `cp` is an ASCII binary digit or underscore separator. |
| [`isBinDigit`](#isbindigit) | Function | Return `true` when `cp` is an ASCII binary digit (`'0'` or `'1'`). |
| [`isControl`](#iscontrol) | Function | Return `true` when `cp` is in General Category `C*` (`Cc \| Cf \| Cn \| Co \| Cs`). |
| [`isDecCont`](#isdeccont) | Function | Return `true` when `cp` is an ASCII decimal digit or underscore separator. |
| [`isDecDigit`](#isdecdigit) | Function | Return `true` when `cp` is an ASCII decimal digit (`'0'..'9'`). |
| [`isDecimalDigit`](#isdecimaldigit) | Function | Return `true` when `cp` is a decimal digit (`Nd`). |
| [`isDefaultIgnorable`](#isdefaultignorable) | Function | Return `true` when `cp` has the Unicode `Default_Ignorable_Code_Point` property. |
| [`isHexCont`](#ishexcont) | Function | Return `true` when `cp` is an ASCII hexadecimal digit or underscore separator. |
| [`isHexDigit`](#ishexdigit) | Function | Return `true` when `cp` is an ASCII hexadecimal digit (`'0'..'9'`, `'a'..'f'`, or `'A'..'F'`). |
| [`isHighSurrogate`](#ishighsurrogate) | Function | Return `true` when `u` is a UTF-16 high (leading) surrogate (`0xD800..0xDBFF`). |
| [`isLetter`](#isletter) | Function | Return `true` when `cp` is a Unicode letter (`Lu \| Ll \| Lt \| Lm \| Lo`). |
| [`isLowSurrogate`](#islowsurrogate) | Function | Return `true` when `u` is a UTF-16 low (trailing) surrogate (`0xDC00..0xDFFF`). |
| [`isLowercase`](#islowercase) | Function | Return `true` when `cp` is a lowercase letter (`Ll`). |
| [`isMark`](#ismark) | Function | Return `true` when `cp` is a combining mark (`Mn \| Mc \| Me`). |
| [`isNumber`](#isnumber) | Function | Return `true` when `cp` is a Unicode number (`Nd \| Nl \| No`). |
| [`isPunctuation`](#ispunctuation) | Function | Return `true` when `cp` is punctuation (`Pc \| Pd \| Ps \| Pe \| Pi \| Pf \| Po`). |
| [`isScalar`](#isscalar) | Function | Return `true` when `cp` is a valid Unicode scalar value (not a surrogate and at most `U+10FFFF`). |
| [`isSeparator`](#isseparator) | Function | Return `true` when `cp` is a separator (`Zs \| Zl \| Zp`). |
| [`isSurrogate`](#issurrogate) | Function | Return `true` when `u` is a UTF-16 surrogate code unit (`0xD800..0xDFFF`). |
| [`isSymbol`](#issymbol) | Function | Return `true` when `cp` is a symbol (`Sm \| Sc \| Sk \| So`). |
| [`isTitlecase`](#istitlecase) | Function | Return `true` when `cp` is a titlecase letter (`Lt`). |
| [`isUppercase`](#isuppercase) | Function | Return `true` when `cp` is an uppercase letter (`Lu`). |
| [`isValidUtf8`](#isvalidutf8) | Function | Return `true` when the entire byte slice `bytes` is well-formed UTF-8. |
| [`isWhitespace`](#iswhitespace) | Function | Return `true` when `cp` has the Unicode `White_Space` property. |
| [`isXidContinue`](#isxidcontinue) | Function | Return `true` when `cp` has the Unicode `XID_Continue` identifier continuation property. |
| [`isXidStart`](#isxidstart) | Function | Return `true` when `cp` has the Unicode `XID_Start` identifier start property. |
| [`max_codepoint`](#max_codepoint) | Constant | Highest valid Unicode scalar value (`U+10FFFF`). |
| [`normalizeNfc`](#normalizenfc) | Function | Normalize UTF-8 string `s` to Unicode Canonical Composition form (NFC). |
| [`normalizeNfd`](#normalizenfd) | Function | Normalize UTF-8 string `s` to Unicode Canonical Decomposition form (NFD). |
| [`replacement_char`](#replacement_char) | Constant | Unicode Replacement Character (`U+FFFD`). |
| [`strWidth`](#strwidth) | Function | Return the total terminal cell display width of UTF-8 string `s`. |
| [`toLower`](#tolower) | Function | Map `cp` to its Unicode Simple Lowercase equivalent. |
| [`toTitle`](#totitle) | Function | Map `cp` to its Unicode Simple Titlecase equivalent. |
| [`toUpper`](#toupper) | Function | Map `cp` to its Unicode Simple Uppercase equivalent. |
| [`unicode_version`](#unicode_version) | Constant | Official Unicode Character Database version embedded in this module. |
| [`utf16Len`](#utf16len) | Function | Return the number of UTF-16 code units equivalent to UTF-8 slice `bytes`. |
| [`utf16LenForCodepoint`](#utf16lenforcodepoint) | Function | Return the number of UTF-16 code units (`1` or `2`) required to encode scalar `cp`. |
| [`utf8CodepointLen`](#utf8codepointlen) | Function | Return the UTF-8 encoded byte length (`1..4`) of scalar `cp`, or `0` if `cp` is not a valid scalar value. |
| [`utf8Iter`](#utf8iter-1) | Function | Create a `Utf8Iter` over `bytes`. |
| [`utf8SeqLen`](#utf8seqlen) | Function | Return the expected UTF-8 byte sequence length (`1..4`) for leading byte `b0`, or `0` if invalid. |

## Types

### `DecodedCp`

```tess
DecodedCp = DecodedCp
```

A decoded Unicode scalar value together with the number of code units consumed.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.cp` | `U32` | Decoded Unicode scalar value. |
| `.len` | `U8` | Number of input code units consumed (`1..4` for UTF-8, `1..2` for UTF-16). |

### `GeneralCategory`

```tess
GeneralCategory = GeneralCategory
```

Unicode General Category (`gc`) enumeration covering all 30 UCD categories.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.cn` |  | Unassigned (`Cn`). |
| `.lu` |  | Uppercase letter (`Lu`). |
| `.ll` |  | Lowercase letter (`Ll`). |
| `.lt` |  | Titlecase letter (`Lt`). |
| `.lm` |  | Modifier letter (`Lm`). |
| `.lo` |  | Other letter (`Lo`). |
| `.mn` |  | Nonspacing mark (`Mn`). |
| `.mc` |  | Spacing mark (`Mc`). |
| `.me` |  | Enclosing mark (`Me`). |
| `.nd` |  | Decimal number (`Nd`). |
| `.nl` |  | Letter number (`Nl`). |
| `.no` |  | Other number (`No`). |
| `.pc` |  | Connector punctuation (`Pc`). |
| `.pd` |  | Dash punctuation (`Pd`). |
| `.ps` |  | Open punctuation (`Ps`). |
| `.pe` |  | Close punctuation (`Pe`). |
| `.pi` |  | Initial punctuation (`Pi`). |
| `.pf` |  | Final punctuation (`Pf`). |
| `.po` |  | Other punctuation (`Po`). |
| `.sm` |  | Math symbol (`Sm`). |
| `.sc` |  | Currency symbol (`Sc`). |
| `.sk` |  | Modifier symbol (`Sk`). |
| `.so` |  | Other symbol (`So`). |
| `.zs` |  | Space separator (`Zs`). |
| `.zl` |  | Line separator (`Zl`). |
| `.zp` |  | Paragraph separator (`Zp`). |
| `.cc` |  | Control character (`Cc`). |
| `.cf` |  | Format character (`Cf`). |
| `.cs` |  | Surrogate codepoint (`Cs`). |
| `.co` |  | Private-use codepoint (`Co`). |

### `GraphemeBreak`

```tess
GraphemeBreak = GraphemeBreak
```

UAX #29 Grapheme_Cluster_Break property values used for grapheme cluster segmentation.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.other` |  | Default property (`Other`). |
| `.cr` |  | Carriage return (`CR`). |
| `.lf` |  | Line feed (`LF`). |
| `.control` |  | Control character (`Control`). |
| `.extend` |  | Extending character (`Extend`). |
| `.zwj` |  | Zero-width joiner (`ZWJ`). |
| `.regional_indicator` |  | Regional indicator symbol (`Regional_Indicator`). |
| `.prepend` |  | Prepend character (`Prepend`). |
| `.spacing_mark` |  | Spacing combining mark (`SpacingMark`). |
| `.l` |  | Hangul leading jamo (`L`). |
| `.v` |  | Hangul vowel jamo (`V`). |
| `.t` |  | Hangul trailing jamo (`T`). |
| `.lv` |  | Hangul LV syllable (`LV`). |
| `.lvt` |  | Hangul LVT syllable (`LVT`). |
| `.ext_pict` |  | Extended pictographic emoji (`Extended_Pictographic`). |

### `GraphemeIter`

```tess
GraphemeIter : fun R: Region -> Type
```

Iterator yielding UAX #29 extended grapheme cluster slices from a UTF-8 string.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.bytes` | `ptr R slice U8` | Borrowed UTF-8 byte slice. |
| `.pos` | `USize` | Current byte offset into `bytes`. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `next` | `fun $Rs: Region, self: ptr Rs (GraphemeIter R) -> opt ptr R slice U8 with [/mem/Read R, /mem/Read Rs, /mem/Write Rs]` | Return the next extended grapheme cluster slice, or `null` at end of input. |

### `Utf8Iter`

```tess
Utf8Iter : fun R: Region -> Type
```

Streaming UTF-8 codepoint iterator over a borrowed byte slice.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.bytes` | `ptr R slice U8` | Borrowed UTF-8 byte slice. |
| `.pos` | `USize` | Current byte offset into `bytes`. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `next` | `fun $Rs: Region, self: ptr Rs (Utf8Iter R) -> opt U32 with [/mem/Read R, /mem/Read Rs, /mem/Write Rs]` | Decode the next scalar value, replacing any invalid byte with `U+FFFD`. |
| `nextStrict` | `fun $Rs: Region, self: ptr Rs (Utf8Iter R) -> opt DecodedCp with [/mem/Read R, /mem/Read Rs, /mem/Write Rs]` | Decode the next valid UTF-8 codepoint and its byte length, returning `null` at EOF or on invalid UTF-8. |

## Constants

### `max_codepoint`

```tess
max_codepoint : U32
```

Highest valid Unicode scalar value (`U+10FFFF`).

### `replacement_char`

```tess
replacement_char : U32
```

Unicode Replacement Character (`U+FFFD`).

### `unicode_version`

```tess
unicode_version : ptr 'Constant slice U8
```

Official Unicode Character Database version embedded in this module.

## Functions

### `appendUtf8`

```tess
appendUtf8 : fun
    $Ro: Region
    $R: Region
    out: ptr Ro (ArrayList R U8)
    cp: U32
-> ()
    with [
        /ctrl/Err
        /mem/Read Ro
        /mem/Write Ro
        /mem/Read R
        /mem/Write R
        Alloc R
    ]
```

Append scalar `cp` encoded as UTF-8 to `out`, substituting `U+FFFD` for non-scalar values.

### `caseFold`

```tess
caseFold : fun cp: U32 -> U32
```

Map `cp` to its Unicode Simple/Common case-folded scalar value.

### `charWidth`

```tess
charWidth : fun cp: U32 -> U8
```

Return the terminal cell display width (`0`, `1`, or `2`) of scalar `cp` per UAX #11.

### `combiningClass`

```tess
combiningClass : fun cp: U32 -> U8
```

Return the Unicode Canonical Combining Class (`0..255`) of codepoint `cp`.

### `countCodepoints`

```tess
countCodepoints : fun $R: Region, bytes: ptr R slice U8 -> USize
    with [/mem/Read R]
```

Count the number of Unicode codepoints in `bytes`, treating each invalid byte as one replacement character.

### `decodeSurrogatePair`

```tess
decodeSurrogatePair : fun hi: U16, lo: U16 -> opt U32
```

Combine a UTF-16 high and low surrogate pair into a supplementary Unicode scalar value.

### `decodeUtf16`

```tess
decodeUtf16 : fun
    $R: Region
    units: ptr R slice U16
    pos: USize
-> opt DecodedCp
    with [/mem/Read R]
```

Decode one valid UTF-16 codepoint starting at `pos`; return `null` on lone surrogate or end of slice.

### `decodeUtf8`

```tess
decodeUtf8 : fun $R: Region, bytes: ptr R slice U8, pos: USize -> opt DecodedCp
    with [/mem/Read R]
```

Decode one valid UTF-8 codepoint starting at `pos`; return `null` on invalid UTF-8 or end of slice.

### `encodeUtf16`

```tess
encodeUtf16 : fun cp: U32, $R: Region, dst: ptr R slice U16 -> opt U8
    with [/mem/Write R]
```

Encode scalar `cp` into UTF-16 code units in `dst`, returning the unit count written or `null` if invalid or too small.

### `encodeUtf8`

```tess
encodeUtf8 : fun cp: U32, $R: Region, dst: ptr R slice U8 -> opt U8
    with [/mem/Write R]
```

Encode scalar `cp` into `dst` as UTF-8, returning the number of bytes written or `null` if invalid or too small.

### `eqlIgnoreCase`

```tess
eqlIgnoreCase : fun
    $Ra: Region
    a: ptr Ra slice U8
    $Rb: Region
    b: ptr Rb slice U8
-> Bool
    with [/mem/Read Ra, /mem/Read Rb]
```

Compare two UTF-8 strings for equality under Unicode simple/common case folding.

### `generalCategory`

```tess
generalCategory : fun cp: U32 -> GeneralCategory
```

Return the Unicode General Category of codepoint `cp`.

### `graphemeBreak`

```tess
graphemeBreak : fun cp: U32 -> GraphemeBreak
```

Return the UAX #29 `Grapheme_Cluster_Break` property for codepoint `cp`.

### `graphemeCount`

```tess
graphemeCount : fun $R: Region, s: ptr R slice U8 -> USize with [/mem/Read R]
```

Count the number of UAX #29 extended grapheme clusters in UTF-8 string `s`.

### `graphemeIter`

```tess
graphemeIter : fun $R: Region, s: ptr R slice U8 -> GraphemeIter R
```

Create a UAX #29 extended grapheme cluster iterator over `s`.

### `isBinCont`

```tess
isBinCont : fun cp: U32 -> Bool
```

Return `true` when `cp` is an ASCII binary digit or underscore separator.

### `isBinDigit`

```tess
isBinDigit : fun cp: U32 -> Bool
```

Return `true` when `cp` is an ASCII binary digit (`'0'` or `'1'`).

### `isControl`

```tess
isControl : fun cp: U32 -> Bool
```

Return `true` when `cp` is in General Category `C*` (`Cc | Cf | Cn | Co | Cs`).

### `isDecCont`

```tess
isDecCont : fun cp: U32 -> Bool
```

Return `true` when `cp` is an ASCII decimal digit or underscore separator.

### `isDecDigit`

```tess
isDecDigit : fun cp: U32 -> Bool
```

Return `true` when `cp` is an ASCII decimal digit (`'0'..'9'`).

### `isDecimalDigit`

```tess
isDecimalDigit : fun cp: U32 -> Bool
```

Return `true` when `cp` is a decimal digit (`Nd`).

### `isDefaultIgnorable`

```tess
isDefaultIgnorable : fun cp: U32 -> Bool
```

Return `true` when `cp` has the Unicode `Default_Ignorable_Code_Point` property.

### `isHexCont`

```tess
isHexCont : fun cp: U32 -> Bool
```

Return `true` when `cp` is an ASCII hexadecimal digit or underscore separator.

### `isHexDigit`

```tess
isHexDigit : fun cp: U32 -> Bool
```

Return `true` when `cp` is an ASCII hexadecimal digit (`'0'..'9'`, `'a'..'f'`, or `'A'..'F'`).

### `isHighSurrogate`

```tess
isHighSurrogate : fun u: U16 -> Bool
```

Return `true` when `u` is a UTF-16 high (leading) surrogate (`0xD800..0xDBFF`).

### `isLetter`

```tess
isLetter : fun cp: U32 -> Bool
```

Return `true` when `cp` is a Unicode letter (`Lu | Ll | Lt | Lm | Lo`).

### `isLowSurrogate`

```tess
isLowSurrogate : fun u: U16 -> Bool
```

Return `true` when `u` is a UTF-16 low (trailing) surrogate (`0xDC00..0xDFFF`).

### `isLowercase`

```tess
isLowercase : fun cp: U32 -> Bool
```

Return `true` when `cp` is a lowercase letter (`Ll`).

### `isMark`

```tess
isMark : fun cp: U32 -> Bool
```

Return `true` when `cp` is a combining mark (`Mn | Mc | Me`).

### `isNumber`

```tess
isNumber : fun cp: U32 -> Bool
```

Return `true` when `cp` is a Unicode number (`Nd | Nl | No`).

### `isPunctuation`

```tess
isPunctuation : fun cp: U32 -> Bool
```

Return `true` when `cp` is punctuation (`Pc | Pd | Ps | Pe | Pi | Pf | Po`).

### `isScalar`

```tess
isScalar : fun cp: U32 -> Bool
```

Return `true` when `cp` is a valid Unicode scalar value (not a surrogate and at most `U+10FFFF`).

### `isSeparator`

```tess
isSeparator : fun cp: U32 -> Bool
```

Return `true` when `cp` is a separator (`Zs | Zl | Zp`).

### `isSurrogate`

```tess
isSurrogate : fun u: U16 -> Bool
```

Return `true` when `u` is a UTF-16 surrogate code unit (`0xD800..0xDFFF`).

### `isSymbol`

```tess
isSymbol : fun cp: U32 -> Bool
```

Return `true` when `cp` is a symbol (`Sm | Sc | Sk | So`).

### `isTitlecase`

```tess
isTitlecase : fun cp: U32 -> Bool
```

Return `true` when `cp` is a titlecase letter (`Lt`).

### `isUppercase`

```tess
isUppercase : fun cp: U32 -> Bool
```

Return `true` when `cp` is an uppercase letter (`Lu`).

### `isValidUtf8`

```tess
isValidUtf8 : fun $R: Region, bytes: ptr R slice U8 -> Bool with [/mem/Read R]
```

Return `true` when the entire byte slice `bytes` is well-formed UTF-8.

### `isWhitespace`

```tess
isWhitespace : fun cp: U32 -> Bool
```

Return `true` when `cp` has the Unicode `White_Space` property.

### `isXidContinue`

```tess
isXidContinue : fun cp: U32 -> Bool
```

Return `true` when `cp` has the Unicode `XID_Continue` identifier continuation property.

### `isXidStart`

```tess
isXidStart : fun cp: U32 -> Bool
```

Return `true` when `cp` has the Unicode `XID_Start` identifier start property.

### `normalizeNfc`

```tess
normalizeNfc : fun R: Region, $Rs: Region, s: ptr Rs slice U8 -> ArrayList R U8
    with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R, /mem/Read Rs]
```

Normalize UTF-8 string `s` to Unicode Canonical Composition form (NFC).

### `normalizeNfd`

```tess
normalizeNfd : fun R: Region, $Rs: Region, s: ptr Rs slice U8 -> ArrayList R U8
    with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R, /mem/Read Rs]
```

Normalize UTF-8 string `s` to Unicode Canonical Decomposition form (NFD).

### `strWidth`

```tess
strWidth : fun $R: Region, s: ptr R slice U8 -> USize with [/mem/Read R]
```

Return the total terminal cell display width of UTF-8 string `s`.

### `toLower`

```tess
toLower : fun cp: U32 -> U32
```

Map `cp` to its Unicode Simple Lowercase equivalent.

### `toTitle`

```tess
toTitle : fun cp: U32 -> U32
```

Map `cp` to its Unicode Simple Titlecase equivalent.

### `toUpper`

```tess
toUpper : fun cp: U32 -> U32
```

Map `cp` to its Unicode Simple Uppercase equivalent.

### `utf16Len`

```tess
utf16Len : fun $R: Region, bytes: ptr R slice U8 -> USize with [/mem/Read R]
```

Return the number of UTF-16 code units equivalent to UTF-8 slice `bytes`.

### `utf16LenForCodepoint`

```tess
utf16LenForCodepoint : fun cp: U32 -> USize
```

Return the number of UTF-16 code units (`1` or `2`) required to encode scalar `cp`.

### `utf8CodepointLen`

```tess
utf8CodepointLen : fun cp: U32 -> U8
```

Return the UTF-8 encoded byte length (`1..4`) of scalar `cp`, or `0` if `cp` is not a valid scalar value.

### `utf8Iter`

```tess
utf8Iter : fun $R: Region, bytes: ptr R slice U8 -> Utf8Iter R
```

Create a `Utf8Iter` over `bytes`.

### `utf8SeqLen`

```tess
utf8SeqLen : fun b0: U8 -> U8
```

Return the expected UTF-8 byte sequence length (`1..4`) for leading byte `b0`, or `0` if invalid.


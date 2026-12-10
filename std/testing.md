# Module `/testing`

Standard test assertion helpers (`/testing/*`).

| Item | Kind | Summary |
| --- | --- | --- |
| [`expect`](#expect) | Function | Assert that `cond` is `true`, unwinding `'ExpectationFailed` otherwise. |
| [`expectEqual`](#expectequal) | Function | Assert that `expected == actual`, unwinding `'ExpectEqualFailed` otherwise. |
| [`expectEqualStrings`](#expectequalstrings) | Function | Assert that two UTF-8 byte slices have identical contents. |
| [`expectFalse`](#expectfalse) | Function | Assert that `cond` is `false`. |
| [`expectNotEqual`](#expectnotequal) | Function | Assert that `a != b`. |
| [`expectSliceEqual`](#expectsliceequal) | Function | Assert that two slices have equal length and element-wise equal contents. |
| [`expectUnwind`](#expectunwind) | Function | Assert that invoking `f args...` unwinds via `/ctrl/Unwind`. |

## Functions

### `expect`

```tess
expect : fun cond: Bool -> () with [/ctrl/Err]
```

Assert that `cond` is `true`, unwinding `'ExpectationFailed` otherwise.

### `expectEqual`

```tess
expectEqual : fun $T: Type, expected: T, actual: T -> () with [/ctrl/Err]
```

Assert that `expected == actual`, unwinding `'ExpectEqualFailed` otherwise.

### `expectEqualStrings`

```tess
expectEqualStrings : fun
    $R1: Region
    expected: ptr R1 slice U8
    $R2: Region
    actual: ptr R2 slice U8
-> ()
    with [/ctrl/Err, /mem/Read R1, /mem/Read R2]
```

Assert that two UTF-8 byte slices have identical contents.

### `expectFalse`

```tess
expectFalse : fun cond: Bool -> () with [/ctrl/Err]
```

Assert that `cond` is `false`.

### `expectNotEqual`

```tess
expectNotEqual : fun $T: Type, a: T, b: T -> () with [/ctrl/Err]
```

Assert that `a != b`.

### `expectSliceEqual`

```tess
expectSliceEqual : fun
    $R1: Region
    $T: Type
    expected: ptr R1 slice T
    $R2: Region
    actual: ptr R2 slice T
-> ()
    with [/ctrl/Err, /mem/Read R1, /mem/Read R2]
```

Assert that two slices have equal length and element-wise equal contents.

### `expectUnwind`

```tess
expectUnwind : fun
    $I: Pack
    $O: Type
    $U: Type
    $Rest: Row
    f: (fun ...I -> O with [/ctrl/Unwind U, ...Rest])
    args: ...I
-> ()
    with [/ctrl/Err, ...Rest]
```

Assert that invoking `f args...` unwinds via `/ctrl/Unwind`.


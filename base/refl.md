# Module `/refl`

Compile-time reflection utilities (`/refl/*`) built atop compiler reflection primitives.

| Item | Kind | Summary |
| --- | --- | --- |
| [`FieldInfo`](#fieldinfo) | Type | Compile-time descriptor for a struct field (`name`, `ty`, `offset`, `bit_offset`, `has_default`). |
| [`TypeInfo`](#typeinfo) | Type | Compile-time tagged union describing the structural kind and metadata of a type. |
| [`VariantInfo`](#variantinfo) | Type | Compile-time descriptor for a union or enum variant (`name`, `ty`, `discriminant`). |
| [`alignOf`](#alignof) | Function | Returns the required byte alignment of type `T`. |
| [`asInt`](#asint) | Function | Extracts an `I64` from a compile-time integer value, returning `null` otherwise. |
| [`asSymbol`](#assymbol) | Function | Extracts a `Symbol` from a compile-time `Symbol` or `Enumerant`, returning `null` otherwise. |
| [`asVariant`](#asvariant) | Constant | Extracts a tagged union payload as `opt v.ty` for a compile-time `VariantInfo` descriptor. |
| [`bitCast`](#bitcast) | Constant | Reinterprets the raw bit representation of a value as another type of equal bit size. |
| [`bitOffsetOf`](#bitoffsetof) | Function | Returns the bit offset of `field` within struct type `T`. |
| [`bitSizeOf`](#bitsizeof) | Function | Returns the exact bit size of type `T` for the current target. |
| [`buildArray`](#buildarray) | Constant | Constructs an `array N R` by applying a compile-time-unrolled builder function to each element of a `Pack`. |
| [`buildStruct`](#buildstruct) | Constant | Constructs an anonymous `struct` (or tuple) by applying a dependent builder function to each value of a compile-time `Table`. |
| [`buildVec`](#buildvec) | Constant | Constructs a `vec N R` by applying a compile-time-unrolled builder function to each element of a `Pack`. |
| [`convert`](#convert) | Constant | Performs a value conversion (trapping in `.safe` mode on out-of-range narrowing, float->int OOB/NaN, or invalid enum discriminant). |
| [`convertChecked`](#convertchecked) | Constant | Performs a checked value conversion, unwinding with `/ctrl/Reject` on out-of-range narrowing, float->int OOB/NaN, or invalid enum discriminant. |
| [`defaults`](#defaults) | Constant | Returns the table of default field values for a struct type. |
| [`field`](#field) | Constant | Projects a struct field by compile-time `FieldInfo` descriptor (with dependent type `f.ty`) or `Symbol`. |
| [`fieldConstraints`](#fieldconstraints) | Type | Maps a type-level constraint constructor `C` across every field type of `T`. |
| [`fieldCount`](#fieldcount) | Function | Number of fields on a struct (or newtype wrapping a struct); `0` for other types. |
| [`fieldPtr`](#fieldptr) | Constant | Projects a typed pointer `ptr R f.ty` to a struct field by compile-time `FieldInfo` descriptor or `Symbol`. |
| [`fields`](#fields) | Function | Returns a compile-time `Pack` of `FieldInfo` descriptors for struct or newtype-struct `T`. |
| [`hasField`](#hasfield) | Function | Returns `true` if struct (or newtype over struct) `T` declares a field named `field_name`. |
| [`implements`](#implements) | Function | Returns `true` if type `T` implements interface `Iface` in the current lexical scope. |
| [`isPortableLayout`](#isportablelayout) | Function | Returns `true` if `T` has a target-invariant, portable memory layout (no target-width pointers, slices, or closures). |
| [`layoutHash`](#layouthash) | Function | Returns the canonical 64-bit structural layout hash of type `T` for the current target. |
| [`makeEnum`](#makeenum) | Type | Synthesizes an `enum` type from a compile-time `Table` or `Pack` of variant symbols/descriptors, with optional `attrs` (e.g. `/attr/backing`). |
| [`makeStruct`](#makestruct) | Type | Synthesizes a `struct` type from a compile-time `Table` or `Pack` of field descriptors, with optional layout `attrs` and `defaults` table. |
| [`makeUnion`](#makeunion) | Type | Synthesizes a `union` type from a compile-time `Table` or `Pack` of variant descriptors, with optional `attrs` (e.g. `/attr/tagged` or `/attr/tag`). |
| [`makeVariant`](#makevariant) | Constant | Constructs a tagged union value of type `T` for a compile-time `VariantInfo` descriptor and payload. |
| [`mapPack`](#mappack) | Function | Maps a compile-time function over every element of a `Pack`, returning a new `Pack`. |
| [`mapRow`](#maprow) | Type | Maps a compile-time function over a `Pack` and flattens the resulting elements/rows into a single `Row`. |
| [`mapTable`](#maptable) | Function | Maps a compile-time function over every value of a `Table`, preserving keys. |
| [`offsetOf`](#offsetof) | Function | Returns the byte offset of `field` within struct type `T`. |
| [`packFold`](#packfold) | Constant | Folds a compile-time `Pack` left-to-right via `(acc, idx, elem) -> next_acc`, returning the accumulated value. |
| [`packGet`](#packget) | Function | Returns the `i`-th element of a compile-time `Pack`. |
| [`packLen`](#packlen) | Function | Returns the number of elements in a compile-time `Pack`. |
| [`sizeOf`](#sizeof) | Function | Returns the byte size of type `T` for the current target. |
| [`strify`](#strify) | Function | Formats a compile-time value as a `String`. |
| [`symbol`](#symbol) | Function | Interns a non-empty compile-time string as a `Symbol` (inverse of `/refl/strify`). |
| [`tableGet`](#tableget) | Function | Looks up `key` (`Symbol`, `Enumerant`, or integer) in a compile-time `Table`. |
| [`tableHas`](#tablehas) | Function | Returns `true` if compile-time `Table` `tbl` contains `key`. |
| [`tableKeys`](#tablekeys) | Function | Returns a compile-time `Pack` of keys (`Symbol` or integer) in a `Table`. |
| [`tablePut`](#tableput) | Function | Returns a new compile-time `Table` with `key` mapped to `val`. |
| [`tagName`](#tagname) | Constant | Returns the active variant name string (`ptr 'Constant slice U8`) of an `enum` or tagged `union` value. |
| [`toPack`](#topack) | Function | Normalizes a compile-time `Pack`, `Row`, or array literal into a closed `Pack`. |
| [`typeInfo`](#typeinfo-1) | Function | Returns the compile-time `TypeInfo` descriptor for type `T`. |
| [`typeName`](#typename) | Function | Returns the compile-time name string of type `T`. |
| [`underlying`](#underlying) | Type | Unwraps one `newtype` layer from `T`, returning `T` unchanged if not a `newtype`. |
| [`variantConstraints`](#variantconstraints) | Type | Maps a type-level constraint constructor `C` across every variant payload type of `T`. |
| [`variantCount`](#variantcount) | Function | Number of variants on a union or enum (or newtype wrapping one); `0` for other types. |
| [`variants`](#variants) | Function | Returns a compile-time `Pack` of `VariantInfo` descriptors for enum, union, or newtype-union/enum `T`. |

## Types

### `FieldInfo`

```tess
FieldInfo = struct { .name: Symbol, .ty: Type, .offset: U64, .bit_offset: U64, .has_default: Bool }
```

Compile-time descriptor for a struct field (`name`, `ty`, `offset`, `bit_offset`, `has_default`).

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.name` | `Symbol` | Field identifier symbol. |
| `.ty` | `Type` | Type of this struct field. |
| `.offset` | `U64` | Byte offset of the field from the start of the struct. |
| `.bit_offset` | `U64` | Bit offset of the field (used by bitpacked structs). |
| `.has_default` | `Bool` | Whether this field declares a default value. |

### `TypeInfo`

```tess
TypeInfo = union [Attr tag enum { .unit, .bool, .never, .int, .float, .struct, .union, .enum, .newtype, .array, .vec, .slice, .buffer, .ptr, .opt, .fun, .opaque, .comptime }] { .unit: (), .bool: (), .never: (), .int: struct { .signed: Bool, .bits: U16 }, .float: struct { .bits: U16 }, .struct: struct { .fields: Pack, .is_tuple: Bool, .is_bitpacked: Bool }, .union: struct { .variants: Pack, .is_tagged: Bool }, .enum: struct { .variants: Pack, .backing: Type }, .newtype: struct { .name: str 'Constant, .underlying: Type }, .array: struct { .len: U64, .elem: Type, .attrs: Row }, .vec: struct { .len: U64, .elem: Type, .attrs: Row }, .slice: struct { .elem: Type, .attrs: Row }, .buffer: struct { .elem: Type, .attrs: Row }, .ptr: struct { .region: Region, .pointee: Type, .attrs: Row }, .opt: struct { .elem: Type }, .fun: (), .opaque: (), .comptime: () }
```

Compile-time tagged union describing the structural kind and metadata of a type.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.unit` | `()` | The unit type `()`. |
| `.bool` | `()` | The boolean type `Bool`. |
| `.never` | `()` | The bottom uninhabited type `Never`. |
| `.int` | `struct { .signed: Bool, .bits: U16 }` | Signedness and bit width of an integer type. |
| `.float` | `struct { .bits: U16 }` | Bit width of a floating-point type. |
| `.struct` | `struct { .fields: Pack, .is_tuple: Bool, .is_bitpacked: Bool }` | Field descriptors and layout flags of a struct type. |
| `.union` | `struct { .variants: Pack, .is_tagged: Bool }` | Variant descriptors and tagged flag of a union type. |
| `.enum` | `struct { .variants: Pack, .backing: Type }` | Variant descriptors and backing integer type of an enum. |
| `.newtype` | `struct { .name: str 'Constant, .underlying: Type }` | Nominal name and underlying type of a newtype. |
| `.array` | `struct { .len: U64, .elem: Type, .attrs: Row }` | Element count and element type of a fixed-size array. |
| `.vec` | `struct { .len: U64, .elem: Type, .attrs: Row }` | Lane count and scalar element type of a SIMD vector. |
| `.slice` | `struct { .elem: Type, .attrs: Row }` | Element type of a dynamically sized slice. |
| `.buffer` | `struct { .elem: Type, .attrs: Row }` | Element type of an unsized buffer. |
| `.ptr` | `struct { .region: Region, .pointee: Type, .attrs: Row }` | Memory region and pointee type of a pointer. |
| `.opt` | `struct { .elem: Type }` | Wrapped inner type of an optional `opt T`. |
| `.fun` | `()` | A function or closure type. |
| `.opaque` | `()` | An opaque FFI type (`Opaque`). |
| `.comptime` | `()` | A compile-time-only type (such as `Type`, `Region`, `Symbol`, or `Row`). |

### `VariantInfo`

```tess
VariantInfo = struct { .name: Symbol, .ty: Type, .discriminant: I256 }
```

Compile-time descriptor for a union or enum variant (`name`, `ty`, `discriminant`).

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.name` | `Symbol` | Variant identifier symbol. |
| `.ty` | `Type` | Payload type of the variant (`()` for unit variants). |
| `.discriminant` | `I256` | Integer discriminant value assigned to this variant. |

### `fieldConstraints`

```tess
fieldConstraints : fun T: Type, erase C: (fun Type -> Type) -> Row
```

Maps a type-level constraint constructor `C` across every field type of `T`.

### `makeEnum`

```tess
makeEnum : fun erase variants: Table | Pack, attrs: Row = [] -> Type
```

Synthesizes an `enum` type from a compile-time `Table` or `Pack` of variant symbols/descriptors, with optional `attrs` (e.g. `/attr/backing`).

### `makeStruct`

```tess
makeStruct : fun
    erase fields: Table | Pack
    attrs: Row = []
    defaults: Table = {}
-> Type
```

Synthesizes a `struct` type from a compile-time `Table` or `Pack` of field descriptors, with optional layout `attrs` and `defaults` table.

### `makeUnion`

```tess
makeUnion : fun erase variants: Table | Pack, attrs: Row = [] -> Type
```

Synthesizes a `union` type from a compile-time `Table` or `Pack` of variant descriptors, with optional `attrs` (e.g. `/attr/tagged` or `/attr/tag`).

### `mapRow`

```tess
mapRow : fun Pack, erase (fun erase Any -> Any) -> Row
```

Maps a compile-time function over a `Pack` and flattens the resulting elements/rows into a single `Row`.

### `underlying`

```tess
underlying : fun Type -> Type
```

Unwraps one `newtype` layer from `T`, returning `T` unchanged if not a `newtype`.

### `variantConstraints`

```tess
variantConstraints : fun T: Type, erase C: (fun Type -> Type) -> Row
```

Maps a type-level constraint constructor `C` across every variant payload type of `T`.

## Constants

### `asVariant`

```tess
asVariant : Any
```

Extracts a tagged union payload as `opt v.ty` for a compile-time `VariantInfo` descriptor.

### `bitCast`

```tess
bitCast : Any
```

Reinterprets the raw bit representation of a value as another type of equal bit size.

### `buildArray`

```tess
buildArray : Any
```

Constructs an `array N R` by applying a compile-time-unrolled builder function to each element of a `Pack`.

### `buildStruct`

```tess
buildStruct : Any
```

Constructs an anonymous `struct` (or tuple) by applying a dependent builder function to each value of a compile-time `Table`.

### `buildVec`

```tess
buildVec : Any
```

Constructs a `vec N R` by applying a compile-time-unrolled builder function to each element of a `Pack`.

### `convert`

```tess
convert : Any
```

Performs a value conversion (trapping in `.safe` mode on out-of-range narrowing, float->int OOB/NaN, or invalid enum discriminant).

### `convertChecked`

```tess
convertChecked : Any
```

Performs a checked value conversion, unwinding with `/ctrl/Reject` on out-of-range narrowing, float->int OOB/NaN, or invalid enum discriminant.

### `defaults`

```tess
defaults : Table
```

Returns the table of default field values for a struct type.

### `field`

```tess
field : Any
```

Projects a struct field by compile-time `FieldInfo` descriptor (with dependent type `f.ty`) or `Symbol`.

### `fieldPtr`

```tess
fieldPtr : Any
```

Projects a typed pointer `ptr R f.ty` to a struct field by compile-time `FieldInfo` descriptor or `Symbol`.

### `makeVariant`

```tess
makeVariant : Any
```

Constructs a tagged union value of type `T` for a compile-time `VariantInfo` descriptor and payload.

### `packFold`

```tess
packFold : Any
```

Folds a compile-time `Pack` left-to-right via `(acc, idx, elem) -> next_acc`, returning the accumulated value.

### `tagName`

```tess
tagName : Any
```

Returns the active variant name string (`ptr 'Constant slice U8`) of an `enum` or tagged `union` value.

## Functions

### `alignOf`

```tess
alignOf : fun Type -> Alignment
```

Returns the required byte alignment of type `T`.

### `asInt`

```tess
asInt : fun erase Any -> opt I64
```

Extracts an `I64` from a compile-time integer value, returning `null` otherwise.

### `asSymbol`

```tess
asSymbol : fun erase Any -> opt Symbol
```

Extracts a `Symbol` from a compile-time `Symbol` or `Enumerant`, returning `null` otherwise.

### `bitOffsetOf`

```tess
bitOffsetOf : fun Type, erase Any -> 0 ..= 4294967295
```

Returns the bit offset of `field` within struct type `T`.

### `bitSizeOf`

```tess
bitSizeOf : fun Type -> 0 ..= 4294967295
```

Returns the exact bit size of type `T` for the current target.

### `fieldCount`

```tess
fieldCount : fun T: Type -> USize
```

Number of fields on a struct (or newtype wrapping a struct); `0` for other types.

### `fields`

```tess
fields : fun Type -> Pack
```

Returns a compile-time `Pack` of `FieldInfo` descriptors for struct or newtype-struct `T`.

### `hasField`

```tess
hasField : fun T: Type, erase field_name: Symbol -> Bool
```

Returns `true` if struct (or newtype over struct) `T` declares a field named `field_name`.

### `implements`

```tess
implements : fun erase Any, Type -> Bool
```

Returns `true` if type `T` implements interface `Iface` in the current lexical scope.

### `isPortableLayout`

```tess
isPortableLayout : fun Type -> Bool
```

Returns `true` if `T` has a target-invariant, portable memory layout (no target-width pointers, slices, or closures).

### `layoutHash`

```tess
layoutHash : fun Type -> U64
```

Returns the canonical 64-bit structural layout hash of type `T` for the current target.

### `mapPack`

```tess
mapPack : fun Pack, erase (fun erase Any -> Any) -> Pack
```

Maps a compile-time function over every element of a `Pack`, returning a new `Pack`.

### `mapTable`

```tess
mapTable : fun Table, erase (fun erase Any -> Any) -> Table
```

Maps a compile-time function over every value of a `Table`, preserving keys.

### `offsetOf`

```tess
offsetOf : fun Type, erase Any -> 0 ..= 4294967295
```

Returns the byte offset of `field` within struct type `T`.

### `packGet`

```tess
packGet : fun Pack, erase Nat -> Any
```

Returns the `i`-th element of a compile-time `Pack`.

### `packLen`

```tess
packLen : fun Pack -> 0 ..= 4294967295
```

Returns the number of elements in a compile-time `Pack`.

### `sizeOf`

```tess
sizeOf : fun Type -> 0 ..= 4294967295
```

Returns the byte size of type `T` for the current target.

### `strify`

```tess
strify : fun erase Any -> str 'Constant
```

Formats a compile-time value as a `String`.

### `symbol`

```tess
symbol : fun erase s: str 'Constant -> Symbol
```

Interns a non-empty compile-time string as a `Symbol` (inverse of `/refl/strify`).

### `tableGet`

```tess
tableGet : fun Table, erase Any -> Any
```

Looks up `key` (`Symbol`, `Enumerant`, or integer) in a compile-time `Table`.

### `tableHas`

```tess
tableHas : fun Table, erase Any -> Bool
```

Returns `true` if compile-time `Table` `tbl` contains `key`.

### `tableKeys`

```tess
tableKeys : fun Table -> Pack
```

Returns a compile-time `Pack` of keys (`Symbol` or integer) in a `Table`.

### `tablePut`

```tess
tablePut : fun Table, erase Any, erase Any -> Table
```

Returns a new compile-time `Table` with `key` mapped to `val`.

### `toPack`

```tess
toPack : fun erase Any -> Pack
```

Normalizes a compile-time `Pack`, `Row`, or array literal into a closed `Pack`.

### `typeInfo`

```tess
typeInfo : fun
    Type
-> union [Attr tag enum { .unit, .bool, .never, .int, .float, .struct, .union, .enum, .newtype, .array, .vec, .slice, .buffer, .ptr, .opt, .fun, .opaque, .comptime }] { .unit: (), .bool: (), .never: (), .int: struct { .signed: Bool, .bits: U16 }, .float: struct { .bits: U16 }, .struct: struct { .fields: Pack, .is_tuple: Bool, .is_bitpacked: Bool }, .union: struct { .variants: Pack, .is_tagged: Bool }, .enum: struct { .variants: Pack, .backing: Type }, .newtype: struct { .name: str 'Constant, .underlying: Type }, .array: struct { .len: U64, .elem: Type, .attrs: Row }, .vec: struct { .len: U64, .elem: Type, .attrs: Row }, .slice: struct { .elem: Type, .attrs: Row }, .buffer: struct { .elem: Type, .attrs: Row }, .ptr: struct { .region: Region, .pointee: Type, .attrs: Row }, .opt: struct { .elem: Type }, .fun: (), .opaque: (), .comptime: () }
```

Returns the compile-time `TypeInfo` descriptor for type `T`.

### `typeName`

```tess
typeName : fun Type -> str 'Constant
```

Returns the compile-time name string of type `T`.

### `variantCount`

```tess
variantCount : fun T: Type -> USize
```

Number of variants on a union or enum (or newtype wrapping one); `0` for other types.

### `variants`

```tess
variants : fun Type -> Pack
```

Returns a compile-time `Pack` of `VariantInfo` descriptors for enum, union, or newtype-union/enum `T`.


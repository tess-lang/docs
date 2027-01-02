# Module `/instr`

Low-level checked, wrapping, saturating, bitwise, and floating-point scalar/vector intrinsics.

| Item | Kind | Summary |
| --- | --- | --- |
| [`Image2D`](#image2d) | Type | Opaque 2D sampled image descriptor handle (SPIR-V `OpTypeImage` 2D). |
| [`Sampler`](#sampler) | Type | Opaque GPU texture sampler descriptor handle (SPIR-V `OpTypeSampler`). |
| [`StorageImage2D`](#storageimage2d) | Type | Opaque 2D storage image descriptor handle (SPIR-V `OpTypeImage` 2D, Sampled=2). |
| [`abs`](#abs) | Function | Computes the absolute value of `a` of type `T`. |
| [`add`](#add) | Function | Adds `a` and `b` of type `T`, trapping on overflow in safe mode. |
| [`addChecked`](#addchecked) | Function | Adds `a` and `b` of type `T`, unwinding with `/ctrl/Reject` on overflow. |
| [`addSat`](#addsat) | Function | Saturating addition of `a` and `b` of type `T`, clamping on overflow. |
| [`addWrap`](#addwrap) | Function | Two's-complement wrapping addition of `a` and `b` of type `T`. |
| [`atomicCas`](#atomiccas) | Constant | Atomically compares `*p` against `*expected`, replacing with `desired` on match or updating `*expected` on failure, returning `Bool`. |
| [`atomicFence`](#atomicfence) | Function | Emits a hardware memory fence with ordering `order` (`0..4`). |
| [`atomicLoad`](#atomicload) | Constant | Atomically loads a scalar integer of type `T` from pointer `p` with memory ordering `order` (`0..4`). |
| [`atomicRmw`](#atomicrmw) | Constant | Atomically performs a read-modify-write (`0=add, 1=sub, 2=and, 3=or, 4=xor`) on `*p` with `v`, returning the previous value. |
| [`atomicStore`](#atomicstore) | Constant | Atomically stores a scalar integer `v` of type `T` to pointer `p` with memory ordering `order` (`0..4`). |
| [`atomicXchg`](#atomicxchg) | Constant | Atomically exchanges a scalar integer of type `T` at pointer `p` with `v`, returning the previous value. |
| [`bitAnd`](#bitand) | Function | Bitwise AND of `a` and `b` of type `T`. |
| [`bitNot`](#bitnot) | Function | Bitwise NOT (one's complement) of `a` of type `T`. |
| [`bitOr`](#bitor) | Function | Bitwise OR of `a` and `b` of type `T`. |
| [`bitXor`](#bitxor) | Function | Bitwise XOR of `a` and `b` of type `T`. |
| [`castChecked`](#castchecked) | Function | Checked integer conversion to `T`, unwinding with `/ctrl/Reject` if out of range. |
| [`castSat`](#castsat) | Function | Saturating integer conversion to `T`, clamping out-of-range values. |
| [`castWrap`](#castwrap) | Function | Truncating or sign/zero-extending wrapping integer conversion to `T`. |
| [`ceil`](#ceil) | Function | Rounds floating-point `a` up toward positive infinity. |
| [`clz`](#clz) | Function | Counts the number of leading zero bits in `a`. |
| [`cos`](#cos) | Function | Computes the cosine of `a` (in radians). |
| [`ctz`](#ctz) | Function | Counts the number of trailing zero bits in `a`. |
| [`div`](#div) | Function | Divides `a` by `b` of type `T`, trapping on division by zero or signed overflow. |
| [`divChecked`](#divchecked) | Function | Divides `a` by `b` of type `T`, unwinding with `/ctrl/Reject` on division by zero or overflow. |
| [`exp`](#exp) | Function | Computes the natural exponential `e^a`. |
| [`exp2`](#exp2) | Function | Computes the base-2 exponential `2^a`. |
| [`floatToInt`](#floattoint) | Function | Truncates a floating-point value to integer type `T`, trapping if out of range or NaN. |
| [`floatToIntChecked`](#floattointchecked) | Function | Converts a floating-point value to integer type `T`, unwinding with `/ctrl/Reject` if out of range or NaN. |
| [`floatToIntSat`](#floattointsat) | Function | Saturating conversion from a floating-point value to integer type `T`. |
| [`floor`](#floor) | Function | Rounds floating-point `a` down toward negative infinity. |
| [`frameAddress`](#frameaddress) | Function | Returns the current function's hardware frame pointer (`rbp` / `x29`) as a `USize`. |
| [`gpuAtomicAdd`](#gpuatomicadd) | Constant | Atomically adds `val` to a 32-bit integer in GPU `'Device`, `'Storage`, or `'Workgroup` memory. |
| [`gpuAtomicCAS`](#gpuatomiccas) | Constant | Atomically compares `*p` with `expected`, swaps in `desired` on match, and returns the previous value. |
| [`gpuAtomicExchange`](#gpuatomicexchange) | Constant | Atomically exchanges `*p` with `val` in GPU `'Device`, `'Storage`, or `'Workgroup` memory. |
| [`gpuAtomicMax`](#gpuatomicmax) | Constant | Atomically computes `max(*p, val)` in GPU `'Device`, `'Storage`, or `'Workgroup` memory. |
| [`gpuAtomicMin`](#gpuatomicmin) | Constant | Atomically computes `min(*p, val)` in GPU `'Device`, `'Storage`, or `'Workgroup` memory. |
| [`imageLoad`](#imageload) | Function | Reads a texel from a 2D storage image at unsigned integer pixel coordinates `coord`. |
| [`imageStore`](#imagestore) | Function | Writes a texel into a 2D storage image at unsigned integer pixel coordinates `coord`. |
| [`intToFloat`](#inttofloat) | Function | Converts an integer to floating-point type `T`. |
| [`log`](#log) | Function | Computes the natural logarithm `ln(a)`. |
| [`log2`](#log2) | Function | Computes the base-2 logarithm `log2(a)`. |
| [`max`](#max) | Function | Returns the larger of `a` and `b` of type `T`. |
| [`min`](#min) | Function | Returns the smaller of `a` and `b` of type `T`. |
| [`mul`](#mul) | Function | Multiplies `a` and `b` of type `T`, trapping on overflow in safe mode. |
| [`mulAdd`](#muladd) | Function | Computes `a * b + c` of type `T` (fused multiply-add for floats). |
| [`mulChecked`](#mulchecked) | Function | Multiplies `a` and `b` of type `T`, unwinding with `/ctrl/Reject` on overflow. |
| [`mulSat`](#mulsat) | Function | Saturating multiplication of `a` and `b` of type `T`, clamping on overflow. |
| [`mulWrap`](#mulwrap) | Function | Two's-complement wrapping multiplication of `a` and `b` of type `T`. |
| [`neg`](#neg) | Function | Negates `a` of type `T`, trapping on signed overflow. |
| [`negChecked`](#negchecked) | Function | Negates `a` of type `T`, unwinding with `/ctrl/Reject` on signed overflow. |
| [`negWrap`](#negwrap) | Function | Two's-complement wrapping negation of `a` of type `T`. |
| [`not`](#not) | Function | Logical negation of boolean or boolean-vector `a` of type `T`. |
| [`popcnt`](#popcnt) | Function | Counts the number of set (`1`) bits in `a`. |
| [`rem`](#rem) | Function | Computes the remainder of `a / b` of type `T`, trapping on division by zero. |
| [`remChecked`](#remchecked) | Function | Computes `a % b` of type `T`, unwinding with `/ctrl/Reject` on division by zero. |
| [`returnAddress`](#returnaddress) | Function | Returns the current function's return address as a `USize`. |
| [`rotl`](#rotl) | Function | Rotates the bits of `a` left by `b` positions. |
| [`rotr`](#rotr) | Function | Rotates the bits of `a` right by `b` positions. |
| [`round`](#round) | Function | Rounds floating-point `a` to the nearest integer. |
| [`rsqrt`](#rsqrt) | Function | Computes the reciprocal square root `1 / sqrt(a)`. |
| [`sample2d`](#sample2d) | Function | Samples a 2D texture using a separate image and sampler at normalized coordinates `uv`. |
| [`sample2dLod`](#sample2dlod) | Function | Samples a 2D texture at normalized coordinates `uv` and explicit mip level `lod`. |
| [`shl`](#shl) | Function | Shifts `a` left by `b` bits, trapping if the shift count is out of range. |
| [`shlChecked`](#shlchecked) | Function | Shifts `a` left by `b` bits, unwinding with `/ctrl/Reject` if the shift count is out of range. |
| [`shlWrap`](#shlwrap) | Function | Shifts `a` left by `b` bits modulo the bit width of `T`. |
| [`shr`](#shr) | Function | Shifts `a` right by `b` bits (arithmetic for signed, logical for unsigned). |
| [`shrChecked`](#shrchecked) | Function | Shifts `a` right by `b` bits, unwinding with `/ctrl/Reject` if the shift count is out of range. |
| [`shrWrap`](#shrwrap) | Function | Shifts `a` right by `b` bits modulo the bit width of `T`. |
| [`sin`](#sin) | Function | Computes the sine of `a` (in radians). |
| [`sqrt`](#sqrt) | Function | Computes the square root of `a`. |
| [`storageBarrier`](#storagebarrier) | Function | Orders storage buffer memory accesses across invocations in the workgroup. |
| [`sub`](#sub) | Function | Subtracts `b` from `a` of type `T`, trapping on overflow in safe mode. |
| [`subChecked`](#subchecked) | Function | Subtracts `b` from `a` of type `T`, unwinding with `/ctrl/Reject` on overflow. |
| [`subSat`](#subsat) | Function | Saturating subtraction of `b` from `a` of type `T`, clamping on overflow. |
| [`subWrap`](#subwrap) | Function | Two's-complement wrapping subtraction of `b` from `a` of type `T`. |
| [`tan`](#tan) | Function | Computes the tangent of `a` (in radians). |
| [`trap`](#trap) | Function | Immediately executes a hardware trap instruction (`ud2` / `brk #0` / `unreachable`). |
| [`trunc`](#trunc) | Function | Truncates floating-point `a` toward zero. |
| [`unreachable`](#unreachable) | Function | Marks a control-flow path as statically unreachable. |
| [`wasmHeapBase`](#wasmheapbase) | Function | Returns the Wasm32 linear memory 0 `$__heap_base` byte address. |
| [`wasmMemoryGrow`](#wasmmemorygrow) | Function | Grows Wasm32 linear memory 0 by `delta_pages` 64 KiB pages (`memory.grow 0`), returning the previous page count or `-1` on failure. |
| [`wasmMemorySize`](#wasmmemorysize) | Function | Returns the current size of Wasm32 linear memory 0 in 64 KiB pages (`memory.size 0`). |
| [`workgroupBarrier`](#workgroupbarrier) | Function | Synchronizes all invocations in the workgroup and flushes workgroup memory. |

## Types

### `Image2D`

```tess
Image2D = Image2D
```

Opaque 2D sampled image descriptor handle (SPIR-V `OpTypeImage` 2D).

### `Sampler`

```tess
Sampler = Sampler
```

Opaque GPU texture sampler descriptor handle (SPIR-V `OpTypeSampler`).

### `StorageImage2D`

```tess
StorageImage2D = StorageImage2D
```

Opaque 2D storage image descriptor handle (SPIR-V `OpTypeImage` 2D, Sampled=2).

## Constants

### `atomicCas`

```tess
atomicCas : Any
```

Atomically compares `*p` against `*expected`, replacing with `desired` on match or updating `*expected` on failure, returning `Bool`.

### `atomicLoad`

```tess
atomicLoad : Any
```

Atomically loads a scalar integer of type `T` from pointer `p` with memory ordering `order` (`0..4`).

### `atomicRmw`

```tess
atomicRmw : Any
```

Atomically performs a read-modify-write (`0=add, 1=sub, 2=and, 3=or, 4=xor`) on `*p` with `v`, returning the previous value.

### `atomicStore`

```tess
atomicStore : Any
```

Atomically stores a scalar integer `v` of type `T` to pointer `p` with memory ordering `order` (`0..4`).

### `atomicXchg`

```tess
atomicXchg : Any
```

Atomically exchanges a scalar integer of type `T` at pointer `p` with `v`, returning the previous value.

### `gpuAtomicAdd`

```tess
gpuAtomicAdd : Any
```

Atomically adds `val` to a 32-bit integer in GPU `'Device`, `'Storage`, or `'Workgroup` memory.

### `gpuAtomicCAS`

```tess
gpuAtomicCAS : Any
```

Atomically compares `*p` with `expected`, swaps in `desired` on match, and returns the previous value.

### `gpuAtomicExchange`

```tess
gpuAtomicExchange : Any
```

Atomically exchanges `*p` with `val` in GPU `'Device`, `'Storage`, or `'Workgroup` memory.

### `gpuAtomicMax`

```tess
gpuAtomicMax : Any
```

Atomically computes `max(*p, val)` in GPU `'Device`, `'Storage`, or `'Workgroup` memory.

### `gpuAtomicMin`

```tess
gpuAtomicMin : Any
```

Atomically computes `min(*p, val)` in GPU `'Device`, `'Storage`, or `'Workgroup` memory.

## Functions

### `abs`

```tess
abs : fun T: Type, T -> T
```

Computes the absolute value of `a` of type `T`.

### `add`

```tess
add : fun T: Type, T, T -> T
```

Adds `a` and `b` of type `T`, trapping on overflow in safe mode.

### `addChecked`

```tess
addChecked : fun T: Type, T, T -> T with [/ctrl/Reject]
```

Adds `a` and `b` of type `T`, unwinding with `/ctrl/Reject` on overflow.

### `addSat`

```tess
addSat : fun T: Type, T, T -> T
```

Saturating addition of `a` and `b` of type `T`, clamping on overflow.

### `addWrap`

```tess
addWrap : fun T: Type, T, T -> T
```

Two's-complement wrapping addition of `a` and `b` of type `T`.

### `atomicFence`

```tess
atomicFence : fun U32 -> ()
```

Emits a hardware memory fence with ordering `order` (`0..4`).

### `bitAnd`

```tess
bitAnd : fun T: Type, T, T -> T
```

Bitwise AND of `a` and `b` of type `T`.

### `bitNot`

```tess
bitNot : fun T: Type, T -> T
```

Bitwise NOT (one's complement) of `a` of type `T`.

### `bitOr`

```tess
bitOr : fun T: Type, T, T -> T
```

Bitwise OR of `a` and `b` of type `T`.

### `bitXor`

```tess
bitXor : fun T: Type, T, T -> T
```

Bitwise XOR of `a` and `b` of type `T`.

### `castChecked`

```tess
castChecked : fun T: Type, $U: Type, U -> T with [/ctrl/Reject]
```

Checked integer conversion to `T`, unwinding with `/ctrl/Reject` if out of range.

### `castSat`

```tess
castSat : fun T: Type, $U: Type, U -> T
```

Saturating integer conversion to `T`, clamping out-of-range values.

### `castWrap`

```tess
castWrap : fun T: Type, $U: Type, U -> T
```

Truncating or sign/zero-extending wrapping integer conversion to `T`.

### `ceil`

```tess
ceil : fun T: Type, T -> T
```

Rounds floating-point `a` up toward positive infinity.

### `clz`

```tess
clz : fun T: Type, T -> T
```

Counts the number of leading zero bits in `a`.

### `cos`

```tess
cos : fun T: Type, T -> T
```

Computes the cosine of `a` (in radians).

### `ctz`

```tess
ctz : fun T: Type, T -> T
```

Counts the number of trailing zero bits in `a`.

### `div`

```tess
div : fun T: Type, T, T -> T
```

Divides `a` by `b` of type `T`, trapping on division by zero or signed overflow.

### `divChecked`

```tess
divChecked : fun T: Type, T, T -> T with [/ctrl/Reject]
```

Divides `a` by `b` of type `T`, unwinding with `/ctrl/Reject` on division by zero or overflow.

### `exp`

```tess
exp : fun T: Type, T -> T
```

Computes the natural exponential `e^a`.

### `exp2`

```tess
exp2 : fun T: Type, T -> T
```

Computes the base-2 exponential `2^a`.

### `floatToInt`

```tess
floatToInt : fun T: Type, $U: Type, U -> T
```

Truncates a floating-point value to integer type `T`, trapping if out of range or NaN.

### `floatToIntChecked`

```tess
floatToIntChecked : fun T: Type, $U: Type, U -> T with [/ctrl/Reject]
```

Converts a floating-point value to integer type `T`, unwinding with `/ctrl/Reject` if out of range or NaN.

### `floatToIntSat`

```tess
floatToIntSat : fun T: Type, $U: Type, U -> T
```

Saturating conversion from a floating-point value to integer type `T`.

### `floor`

```tess
floor : fun T: Type, T -> T
```

Rounds floating-point `a` down toward negative infinity.

### `frameAddress`

```tess
frameAddress : fun () -> USize
```

Returns the current function's hardware frame pointer (`rbp` / `x29`) as a `USize`.

### `imageLoad`

```tess
imageLoad : fun StorageImage2D, vec 2 U32 -> vec 4 F32
```

Reads a texel from a 2D storage image at unsigned integer pixel coordinates `coord`.

### `imageStore`

```tess
imageStore : fun StorageImage2D, vec 2 U32, vec 4 F32 -> ()
```

Writes a texel into a 2D storage image at unsigned integer pixel coordinates `coord`.

### `intToFloat`

```tess
intToFloat : fun T: Type, $U: Type, U -> T
```

Converts an integer to floating-point type `T`.

### `log`

```tess
log : fun T: Type, T -> T
```

Computes the natural logarithm `ln(a)`.

### `log2`

```tess
log2 : fun T: Type, T -> T
```

Computes the base-2 logarithm `log2(a)`.

### `max`

```tess
max : fun T: Type, T, T -> T
```

Returns the larger of `a` and `b` of type `T`.

### `min`

```tess
min : fun T: Type, T, T -> T
```

Returns the smaller of `a` and `b` of type `T`.

### `mul`

```tess
mul : fun T: Type, T, T -> T
```

Multiplies `a` and `b` of type `T`, trapping on overflow in safe mode.

### `mulAdd`

```tess
mulAdd : fun T: Type, T, T, T -> T
```

Computes `a * b + c` of type `T` (fused multiply-add for floats).

### `mulChecked`

```tess
mulChecked : fun T: Type, T, T -> T with [/ctrl/Reject]
```

Multiplies `a` and `b` of type `T`, unwinding with `/ctrl/Reject` on overflow.

### `mulSat`

```tess
mulSat : fun T: Type, T, T -> T
```

Saturating multiplication of `a` and `b` of type `T`, clamping on overflow.

### `mulWrap`

```tess
mulWrap : fun T: Type, T, T -> T
```

Two's-complement wrapping multiplication of `a` and `b` of type `T`.

### `neg`

```tess
neg : fun T: Type, T -> T
```

Negates `a` of type `T`, trapping on signed overflow.

### `negChecked`

```tess
negChecked : fun T: Type, T -> T with [/ctrl/Reject]
```

Negates `a` of type `T`, unwinding with `/ctrl/Reject` on signed overflow.

### `negWrap`

```tess
negWrap : fun T: Type, T -> T
```

Two's-complement wrapping negation of `a` of type `T`.

### `not`

```tess
not : fun T: Type, T -> T
```

Logical negation of boolean or boolean-vector `a` of type `T`.

### `popcnt`

```tess
popcnt : fun T: Type, T -> T
```

Counts the number of set (`1`) bits in `a`.

### `rem`

```tess
rem : fun T: Type, T, T -> T
```

Computes the remainder of `a / b` of type `T`, trapping on division by zero.

### `remChecked`

```tess
remChecked : fun T: Type, T, T -> T with [/ctrl/Reject]
```

Computes `a % b` of type `T`, unwinding with `/ctrl/Reject` on division by zero.

### `returnAddress`

```tess
returnAddress : fun () -> USize
```

Returns the current function's return address as a `USize`.

### `rotl`

```tess
rotl : fun T: Type, T, T -> T
```

Rotates the bits of `a` left by `b` positions.

### `rotr`

```tess
rotr : fun T: Type, T, T -> T
```

Rotates the bits of `a` right by `b` positions.

### `round`

```tess
round : fun T: Type, T -> T
```

Rounds floating-point `a` to the nearest integer.

### `rsqrt`

```tess
rsqrt : fun T: Type, T -> T
```

Computes the reciprocal square root `1 / sqrt(a)`.

### `sample2d`

```tess
sample2d : fun Image2D, Sampler, vec 2 F32 -> vec 4 F32
```

Samples a 2D texture using a separate image and sampler at normalized coordinates `uv`.

### `sample2dLod`

```tess
sample2dLod : fun Image2D, Sampler, vec 2 F32, F32 -> vec 4 F32
```

Samples a 2D texture at normalized coordinates `uv` and explicit mip level `lod`.

### `shl`

```tess
shl : fun T: Type, T, T -> T
```

Shifts `a` left by `b` bits, trapping if the shift count is out of range.

### `shlChecked`

```tess
shlChecked : fun T: Type, T, T -> T with [/ctrl/Reject]
```

Shifts `a` left by `b` bits, unwinding with `/ctrl/Reject` if the shift count is out of range.

### `shlWrap`

```tess
shlWrap : fun T: Type, T, T -> T
```

Shifts `a` left by `b` bits modulo the bit width of `T`.

### `shr`

```tess
shr : fun T: Type, T, T -> T
```

Shifts `a` right by `b` bits (arithmetic for signed, logical for unsigned).

### `shrChecked`

```tess
shrChecked : fun T: Type, T, T -> T with [/ctrl/Reject]
```

Shifts `a` right by `b` bits, unwinding with `/ctrl/Reject` if the shift count is out of range.

### `shrWrap`

```tess
shrWrap : fun T: Type, T, T -> T
```

Shifts `a` right by `b` bits modulo the bit width of `T`.

### `sin`

```tess
sin : fun T: Type, T -> T
```

Computes the sine of `a` (in radians).

### `sqrt`

```tess
sqrt : fun T: Type, T -> T
```

Computes the square root of `a`.

### `storageBarrier`

```tess
storageBarrier : fun () -> ()
```

Orders storage buffer memory accesses across invocations in the workgroup.

### `sub`

```tess
sub : fun T: Type, T, T -> T
```

Subtracts `b` from `a` of type `T`, trapping on overflow in safe mode.

### `subChecked`

```tess
subChecked : fun T: Type, T, T -> T with [/ctrl/Reject]
```

Subtracts `b` from `a` of type `T`, unwinding with `/ctrl/Reject` on overflow.

### `subSat`

```tess
subSat : fun T: Type, T, T -> T
```

Saturating subtraction of `b` from `a` of type `T`, clamping on overflow.

### `subWrap`

```tess
subWrap : fun T: Type, T, T -> T
```

Two's-complement wrapping subtraction of `b` from `a` of type `T`.

### `tan`

```tess
tan : fun T: Type, T -> T
```

Computes the tangent of `a` (in radians).

### `trap`

```tess
trap : fun () -> Never
```

Immediately executes a hardware trap instruction (`ud2` / `brk #0` / `unreachable`).

### `trunc`

```tess
trunc : fun T: Type, T -> T
```

Truncates floating-point `a` toward zero.

### `unreachable`

```tess
unreachable : fun () -> Never
```

Marks a control-flow path as statically unreachable.

### `wasmHeapBase`

```tess
wasmHeapBase : fun () -> USize
```

Returns the Wasm32 linear memory 0 `$__heap_base` byte address.

### `wasmMemoryGrow`

```tess
wasmMemoryGrow : fun USize -> I32
```

Grows Wasm32 linear memory 0 by `delta_pages` 64 KiB pages (`memory.grow 0`), returning the previous page count or `-1` on failure.

### `wasmMemorySize`

```tess
wasmMemorySize : fun () -> USize
```

Returns the current size of Wasm32 linear memory 0 in 64 KiB pages (`memory.size 0`).

### `workgroupBarrier`

```tess
workgroupBarrier : fun () -> ()
```

Synchronizes all invocations in the workgroup and flushes workgroup memory.


# Module `/math`

Cross-platform-deterministic floating-point math, canonical float wrappers (`DetF32`, `DetF64`),
SIMD vector/matrix/quaternion linear algebra, and integer helpers (`/math/*`).

On CPU and WebAssembly targets (`x86_64`, `aarch64`, `wasm32`), floating-point operations
execute pure-Tess IEEE-754 algorithms with canonicalized quiet NaN (`0x7FC0_0000` /
`0x7FF8_0000_0000_0000`), producing bit-for-bit identical results across architectures and
libc configurations. On SPIR-V GPU targets (`.spirv32`, `.spirv64`), GPU-supported functions
dispatch directly to `/instr/*` (`GLSL.std.450`).

```tess
a: /math/Vec3 = [1.0, 2.0, 3.0]
n = /math/normalize a
m = /math/Mat4.translation [1.0, 0.0, -5.0]
s = /math/sin (F64 1.25)
```

| Item | Kind | Summary |
| --- | --- | --- |
| [`DVec2`](#dvec2) | Type | Two-component double-precision floating-point vector. |
| [`DVec3`](#dvec3) | Type | Three-component double-precision floating-point vector. |
| [`DVec4`](#dvec4) | Type | Four-component double-precision floating-point vector. |
| [`DetF32`](#detf32) | Type | Canonical cross-platform deterministic 32-bit IEEE-754 float. |
| [`DetF64`](#detf64) | Type | Canonical cross-platform deterministic 64-bit IEEE-754 float. |
| [`FrexpResult`](#frexpresult) | Type | Decomposed floating-point representation returned by `frexp` (`x = mantissa * 2^exp`). |
| [`IVec2`](#ivec2) | Type | Two-component signed 32-bit integer vector. |
| [`IVec3`](#ivec3) | Type | Three-component signed 32-bit integer vector. |
| [`IVec4`](#ivec4) | Type | Four-component signed 32-bit integer vector. |
| [`Mat2`](#mat2) | Type | Column-major 2x2 single-precision matrix (`cols[c]` is column `c`). |
| [`Mat3`](#mat3) | Type | Column-major 3x3 single-precision matrix (`cols[c]` is column `c`). |
| [`Mat4`](#mat4) | Type | Column-major 4x4 single-precision matrix (`cols[c]` is column `c`, Vulkan/GLSL clip-space compatible). |
| [`Quat`](#quat) | Type | Unit quaternion `(x, y, z, w)` representing a 3D rotation. |
| [`SinCos`](#sincos) | Type | Simultaneous sine and cosine pair returned by `sincos`. |
| [`UVec2`](#uvec2) | Type | Two-component unsigned 32-bit integer vector. |
| [`UVec3`](#uvec3) | Type | Three-component unsigned 32-bit integer vector. |
| [`UVec4`](#uvec4) | Type | Four-component unsigned 32-bit integer vector. |
| [`Vec2`](#vec2) | Type | Two-component single-precision floating-point vector. |
| [`Vec3`](#vec3) | Type | Three-component single-precision floating-point vector. |
| [`Vec4`](#vec4) | Type | Four-component single-precision floating-point vector. |
| [`abs`](#abs) | Function | Absolute value of `x` (canonicalizes NaN for floats on CPU/Wasm). |
| [`acos`](#acos) | Function | Arccosine of `x` in $[0, \pi]$ (returns canonical qNaN when $\|x\| > 1$). |
| [`asin`](#asin) | Function | Arcsine of `x` in $[-\pi/2, \pi/2]$ (returns canonical qNaN when $\|x\| > 1$). |
| [`atan`](#atan) | Function | Arctangent of `x` in $[-\pi/2, \pi/2]$. |
| [`atan2`](#atan2) | Function | Four-quadrant arctangent of `y / x` in $[-\pi, \pi]$. |
| [`canonicalize`](#canonicalize) | Function | Canonicalize any NaN payload or sign bit to positive quiet NaN (`0x7FC0_0000` / `0x7FF8_0000_0000_0000`). |
| [`canonicalizeZero`](#canonicalizezero) | Function | Canonicalize any NaN to positive quiet NaN and normalize `-0.0` to `+0.0`. |
| [`cbrt`](#cbrt) | Function | Cube root $\sqrt[3]{x}$. |
| [`ceil`](#ceil) | Function | Smallest integer value greater than or equal to `x`. |
| [`clamp`](#clamp) | Function | Clamp `x` to the inclusive interval `[lo, hi]`. |
| [`copysign`](#copysign) | Function | Return a value with the magnitude of `mag` and the sign bit of `sgn`. |
| [`cos`](#cos) | Function | Cosine of `x` (radians). |
| [`cosh`](#cosh) | Function | Hyperbolic cosine $\cosh(x)$. |
| [`cross`](#cross) | Function | 3D vector cross product generic over floating-point scalar type `T`. |
| [`degrees`](#degrees) | Function | Convert radians to degrees. |
| [`distance`](#distance) | Function | Euclidean distance between two N-dimensional floating-point vectors. |
| [`distanceSq`](#distancesq) | Function | Squared Euclidean distance between two N-dimensional vectors. |
| [`divCeil`](#divceil) | Function | Ceiling integer division $\lceil a / b \rceil$ for `U32`. |
| [`divCeil64`](#divceil64) | Function | Ceiling integer division $\lceil a / b \rceil$ for `U64`. |
| [`dot`](#dot) | Function | Generic N-dimensional vector dot product, statically unrolled over `0 ..< N`. |
| [`dvec2`](#dvec2-1) | Function | Construct a 2-lane `F64` vector `[x, y]`. |
| [`dvec3`](#dvec3-1) | Function | Construct a 3-lane `F64` vector `[x, y, z]`. |
| [`dvec4`](#dvec4-1) | Function | Construct a 4-lane `F64` vector `[x, y, z, w]`. |
| [`e`](#e) | Constant | Euler's number $e \approx 2.718281828459045\ldots$ |
| [`exp`](#exp) | Function | Natural exponential $e^x$. |
| [`exp2`](#exp2) | Function | Base-2 exponential $2^x$. |
| [`expm1`](#expm1) | Function | Cancellation-free $e^x - 1$. |
| [`floor`](#floor) | Function | Largest integer value less than or equal to `x`. |
| [`fma`](#fma) | Function | Fused multiply-add (`a * b + c`) with a single IEEE-754 rounding step. |
| [`frac_1_pi`](#frac_1_pi) | Constant | Reciprocal pi ($1 / \pi \approx 0.3183098861837907\ldots$). |
| [`frac_1_sqrt2`](#frac_1_sqrt2) | Constant | Reciprocal square root of 2 ($1 / \sqrt{2} \approx 0.7071067811865476\ldots$). |
| [`frac_2_pi`](#frac_2_pi) | Constant | Twice reciprocal pi ($2 / \pi \approx 0.6366197723675814\ldots$). |
| [`frac_pi_2`](#frac_pi_2) | Constant | Half pi ($\pi / 2 \approx 1.5707963267948966\ldots$). |
| [`frac_pi_4`](#frac_pi_4) | Constant | Quarter pi ($\pi / 4 \approx 0.7853981633974483\ldots$). |
| [`fract`](#fract) | Function | Fractional part of `x` (`x - floor(x)`). |
| [`frexp`](#frexp) | Function | Decompose `x` into normalized significand `mantissa` in $[0.5, 1.0)$ and base-2 exponent `exp`. |
| [`gcd`](#gcd) | Function | Greatest common divisor of `a_in` and `b_in` via Euclid's algorithm. |
| [`hypot`](#hypot) | Function | Overflow- and underflow-safe Euclidean norm $\sqrt{x^2 + y^2}$. |
| [`isFinite`](#isfinite) | Function | Returns `true` if floating-point value `x` is neither NaN nor infinite. |
| [`isInf`](#isinf) | Function | Returns `true` if floating-point value `x` is $+\infty$ or $-\infty$. |
| [`isNan`](#isnan) | Function | Returns `true` if floating-point value `x` is NaN. |
| [`isNormal`](#isnormal) | Function | Returns `true` if floating-point value `x` is a non-zero normal IEEE-754 number. |
| [`isPowerOfTwo`](#ispoweroftwo) | Function | Returns `true` if `n` is a positive power of two. |
| [`isSignNegative`](#issignnegative) | Function | Returns `true` if the IEEE-754 sign bit of `x` is set (including `-0.0` and negative NaN). |
| [`isSubnormal`](#issubnormal) | Function | Returns `true` if floating-point value `x` is a non-zero subnormal IEEE-754 number. |
| [`ivec2`](#ivec2-1) | Function | Construct a 2-lane `I32` vector `[x, y]`. |
| [`ivec3`](#ivec3-1) | Function | Construct a 3-lane `I32` vector `[x, y, z]`. |
| [`ivec4`](#ivec4-1) | Function | Construct a 4-lane `I32` vector `[x, y, z, w]`. |
| [`lcm`](#lcm) | Function | Least common multiple of `a` and `b` (`0` if either operand is `0`). |
| [`ldexp`](#ldexp) | Function | Scale `x` by $2^{\text{exp}}$ using exact IEEE-754 exponent adjustment. |
| [`length`](#length) | Function | Euclidean length of an N-dimensional floating-point vector. |
| [`lengthSq`](#lengthsq) | Function | Squared Euclidean length of an N-dimensional vector. |
| [`lerp`](#lerp) | Function | Linear interpolation between `a` and `b` by factor `t` (`a + (b - a) * t`). |
| [`ln10`](#ln10) | Constant | Natural logarithm of 10 ($\ln 10 \approx 2.302585092994046\ldots$). |
| [`ln2`](#ln2) | Constant | Natural logarithm of 2 ($\ln 2 \approx 0.6931471805599453\ldots$). |
| [`log`](#log) | Function | Natural logarithm $\ln(x)$. |
| [`log10`](#log10) | Function | Base-10 logarithm $\log_{10}(x)$. |
| [`log10_e`](#log10_e) | Constant | Base-10 logarithm of $e$ ($\log_{10} e \approx 0.4342944819032518\ldots$). |
| [`log1p`](#log1p) | Function | Cancellation-free $\ln(1 + x)$. |
| [`log2`](#log2) | Function | Base-2 logarithm $\log_2(x)$. |
| [`log2Int`](#log2int) | Function | Floor base-2 logarithm of `n` (`0` for `n == 0`). |
| [`log2_e`](#log2_e) | Constant | Base-2 logarithm of $e$ ($\log_2 e \approx 1.4426950408889634\ldots$). |
| [`max`](#max) | Function | Larger of `a` and `b` (IEEE-754 `maximumNumber` for floats: non-NaN wins, `-0.0 < +0.0`, canonical qNaN). |
| [`maxInt`](#maxint) | Function | Maximum representable value of fixed-width integer type `T`. |
| [`maxPropagate`](#maxpropagate) | Function | Larger of `a` and `b` with NaN propagation (IEEE-754 `maximum`: returns canonical qNaN if either operand is NaN). |
| [`min`](#min) | Function | Smaller of `a` and `b` (IEEE-754 `minimumNumber` for floats: non-NaN wins, `-0.0 < +0.0`, canonical qNaN). |
| [`minInt`](#minint) | Function | Minimum representable value of fixed-width integer type `T`. |
| [`minPropagate`](#minpropagate) | Function | Smaller of `a` and `b` with NaN propagation (IEEE-754 `minimum`: returns canonical qNaN if either operand is NaN). |
| [`mix`](#mix) | Function | Alias for `lerp` matching GLSL/WGSL `mix`. |
| [`nextAfter`](#nextafter) | Function | Return the next representable IEEE-754 floating-point value from `from` in the direction of `to`. |
| [`nextPowerOfTwo`](#nextpoweroftwo) | Function | Smallest power of two greater than or equal to `n` (`0` on `U32` overflow). |
| [`normalize`](#normalize) | Function | Zero-safe unit-length normalization of an N-dimensional floating-point vector. |
| [`normalizeFast`](#normalizefast) | Function | Fast GPU-style unit-length normalization via reciprocal square root (`rsqrt`). |
| [`phi`](#phi) | Constant | Golden ratio ($\varphi = (1 + \sqrt{5}) / 2 \approx 1.618033988749895\ldots$). |
| [`pi`](#pi) | Constant | Archimedes' constant $\pi \approx 3.141592653589793\ldots$ |
| [`pow`](#pow) | Function | Exponentiation `x ^ y`. |
| [`qnan_f32`](#qnan_f32) | Constant | Canonical positive quiet NaN for `F32`. |
| [`qnan_f32_bits`](#qnan_f32_bits) | Constant | Canonical positive quiet NaN bit pattern for `F32` (`0x7FC0_0000`). |
| [`qnan_f64`](#qnan_f64) | Constant | Canonical positive quiet NaN for `F64`. |
| [`qnan_f64_bits`](#qnan_f64_bits) | Constant | Canonical positive quiet NaN bit pattern for `F64` (`0x7FF8_0000_0000_0000`). |
| [`radians`](#radians) | Function | Convert degrees to radians. |
| [`reflect`](#reflect) | Function | Reflect incident N-dimensional vector `i` about unit surface normal `n`. |
| [`refract`](#refract) | Function | Refract incident N-dimensional unit vector `i` through unit normal `n` with index ratio `eta`. |
| [`rem`](#rem) | Function | Exact IEEE-754 truncated floating-point remainder (`fmod`). |
| [`round`](#round) | Function | Round `x` to the nearest integer (halfway cases away from zero). |
| [`roundEven`](#roundeven) | Function | Round `x` to the nearest integer with halfway cases rounded to the nearest even integer (IEEE-754 RNE). |
| [`rsqrt`](#rsqrt) | Function | Reciprocal square root (`1 / sqrt(x)`). |
| [`scalbn`](#scalbn) | Function | Alias for `ldexp`. |
| [`sin`](#sin) | Function | Sine of `x` (radians). |
| [`sincos`](#sincos-1) | Function | Simultaneous sine and cosine of `x` (radians) computed from a single range reduction. |
| [`sinh`](#sinh) | Function | Hyperbolic sine $\sinh(x)$. |
| [`smoothstep`](#smoothstep) | Function | Smooth Hermite interpolation between `0.0` and `1.0` across `[edge0, edge1]`. |
| [`splat`](#splat) | Function | Construct an N-lane vector with every lane set to `x`. |
| [`sqrt`](#sqrt) | Function | Square root of `x`. |
| [`sqrt2`](#sqrt2) | Constant | Square root of 2 ($\sqrt{2} \approx 1.4142135623730951\ldots$). |
| [`step`](#step) | Function | Step function returning `0.0` when `x < edge`, else `1.0`. |
| [`tan`](#tan) | Function | Tangent of `x` (radians). |
| [`tanh`](#tanh) | Function | Hyperbolic tangent $\tanh(x)$. |
| [`tau`](#tau) | Constant | Full circle constant $\tau = 2\pi \approx 6.283185307179586\ldots$ |
| [`totalCmp`](#totalcmp) | Function | Total ordering comparison (`-1`, `0`, `+1`) on canonicalized IEEE-754 floats (`-inf < finite < -0.0 < +0.0 < +inf < qNaN`). |
| [`totalEq`](#totaleq) | Function | Total bit-exact equality on canonicalized IEEE-754 floats (treats all NaNs as equal and distinguishes `-0.0` from `+0.0`). |
| [`totalHash`](#totalhash) | Function | Deterministic 64-bit hash over the canonicalized IEEE-754 bit pattern of `x`. |
| [`totalOrderKeyF32`](#totalorderkeyf32) | Function | Order-preserving unsigned 32-bit key for `F32` after NaN canonicalization (`-inf < finite < -0.0 < +0.0 < +inf < qNaN`). |
| [`totalOrderKeyF64`](#totalorderkeyf64) | Function | Order-preserving unsigned 64-bit key for `F64` after NaN canonicalization (`-inf < finite < -0.0 < +0.0 < +inf < qNaN`). |
| [`trunc`](#trunc) | Function | Truncate the fractional part of `x` toward zero. |
| [`uvec2`](#uvec2-1) | Function | Construct a 2-lane `U32` vector `[x, y]`. |
| [`uvec3`](#uvec3-1) | Function | Construct a 3-lane `U32` vector `[x, y, z]`. |
| [`uvec4`](#uvec4-1) | Function | Construct a 4-lane `U32` vector `[x, y, z, w]`. |
| [`vec2`](#vec2-1) | Function | Construct a 2-lane `F32` vector `[x, y]`. |
| [`vec3`](#vec3-1) | Function | Construct a 3-lane `F32` vector `[x, y, z]`. |
| [`vec4`](#vec4-1) | Function | Construct a 4-lane `F32` vector `[x, y, z, w]`. |
| [`vec4ToArray`](#vec4toarray) | Function | Convert a 4-lane `F32` vector into a fixed 4-element C-ABI array. |

## Types

### `DVec2`

```tess
DVec2 = DVec2
```

Two-component double-precision floating-point vector.

### `DVec3`

```tess
DVec3 = DVec3
```

Three-component double-precision floating-point vector.

### `DVec4`

```tess
DVec4 = DVec4
```

Four-component double-precision floating-point vector.

### `DetF32`

```tess
DetF32 = newtype F32
```

Canonical cross-platform deterministic 32-bit IEEE-754 float.

Normalizes `-0.0` to `+0.0` and canonicalizes all NaNs to `0x7FC0_0000` on every construction
and operation, ensuring lawful total `Eq`, `Ord`, and `Hash` for deterministic simulation,
lockstep replay checksums, and map keys.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `zero` | `DetF32` | Additive identity `+0.0`. |
| `one` | `DetF32` | Multiplicative identity `1.0`. |
| `nan_val` | `DetF32` | Canonical positive quiet NaN (`0x7FC0_0000`). |
| `inf_pos` | `DetF32` | Positive infinity. |
| `inf_neg` | `DetF32` | Negative infinity. |
| `pi_val` | `DetF32` | Archimedes' constant $\pi$. |
| `tau_val` | `DetF32` | Full circle constant $\tau = 2\pi$. |
| `e_val` | `DetF32` | Euler's number $e$. |
| `fromFloat` | `fun x: F32 -> DetF32` | Wrap an `F32`, canonicalizing NaN and normalizing `-0.0` to `+0.0`. |
| `toFloat` | `fun self: DetF32 -> F32` | Unwrap to a plain `F32`. |
| `fromBits` | `fun bits: U32 -> DetF32` | Construct from raw IEEE-754 `U32` bits (canonicalizing NaN and `-0.0`). |
| `toBits` | `fun self: DetF32 -> U32` | Return the canonical IEEE-754 `U32` bit pattern. |
| `fromI32` | `fun n: I32 -> DetF32` | Convert an `I32` to `DetF32`. |
| `fromI64` | `fun n: I64 -> DetF32` | Convert an `I64` to `DetF32`. |
| `toI32Trunc` | `fun self: DetF32 -> I32` | Truncate toward zero to `I32`, trapping on out-of-range or NaN in `.safe` mode. |
| `toI32Sat` | `fun self: DetF32 -> I32` | Saturating truncation toward zero to `I32`. |
| `isNan` | `fun self: DetF32 -> Bool` | Returns `true` when `self` is canonical NaN. |
| `isInf` | `fun self: DetF32 -> Bool` | Returns `true` when `self` is $+\infty$ or $-\infty$. |
| `isFinite` | `fun self: DetF32 -> Bool` | Returns `true` when `self` is finite. |
| `min` | `fun self: DetF32, other: DetF32 -> DetF32` | Smaller of `self` and `other` (non-NaN wins). |
| `max` | `fun self: DetF32, other: DetF32 -> DetF32` | Larger of `self` and `other` (non-NaN wins). |
| `clamp` | `fun self: DetF32, lo: DetF32, hi: DetF32 -> DetF32` | Clamp `self` to `[lo, hi]`. |
| `floor` | `fun self: DetF32 -> DetF32` | Floor toward $-\infty$. |
| `ceil` | `fun self: DetF32 -> DetF32` | Ceiling toward $+\infty$. |
| `trunc` | `fun self: DetF32 -> DetF32` | Truncate toward zero. |
| `round` | `fun self: DetF32 -> DetF32` | Round to nearest integer (ties away from zero). |
| `roundEven` | `fun self: DetF32 -> DetF32` | Round to nearest integer (ties to even). |
| `sqrt` | `fun self: DetF32 -> DetF32` | Square root. |
| `rsqrt` | `fun self: DetF32 -> DetF32` | Reciprocal square root. |
| `fma` | `fun self: DetF32, b: DetF32, c: DetF32 -> DetF32` | Exact single-rounded fused multiply-add `self * b + c`. |
| `sin` | `fun self: DetF32 -> DetF32` | Sine (radians). |
| `cos` | `fun self: DetF32 -> DetF32` | Cosine (radians). |
| `tan` | `fun self: DetF32 -> DetF32` | Tangent (radians). |
| `asin` | `fun self: DetF32 -> DetF32` | Arcsine. |
| `acos` | `fun self: DetF32 -> DetF32` | Arccosine. |
| `atan` | `fun self: DetF32 -> DetF32` | Arctangent. |
| `atan2` | `fun self: DetF32, x: DetF32 -> DetF32` | Four-quadrant arctangent `atan2(self, x)`. |
| `exp` | `fun self: DetF32 -> DetF32` | Natural exponential $e^{\text{self}}$. |
| `exp2` | `fun self: DetF32 -> DetF32` | Base-2 exponential $2^{\text{self}}$. |
| `expm1` | `fun self: DetF32 -> DetF32` | Cancellation-free $e^{\text{self}} - 1$. |
| `log` | `fun self: DetF32 -> DetF32` | Natural logarithm. |
| `log2` | `fun self: DetF32 -> DetF32` | Base-2 logarithm. |
| `log10` | `fun self: DetF32 -> DetF32` | Base-10 logarithm. |
| `log1p` | `fun self: DetF32 -> DetF32` | Cancellation-free $\ln(1 + \text{self})$. |
| `pow` | `fun self: DetF32, other: DetF32 -> DetF32` | Power `self ^ other`. |
| `cbrt` | `fun self: DetF32 -> DetF32` | Cube root. |
| `hypot` | `fun self: DetF32, y: DetF32 -> DetF32` | Overflow-safe hypotenuse $\sqrt{\text{self}^2 + y^2}$. |
| `sinh` | `fun self: DetF32 -> DetF32` | Hyperbolic sine. |
| `cosh` | `fun self: DetF32 -> DetF32` | Hyperbolic cosine. |
| `tanh` | `fun self: DetF32 -> DetF32` | Hyperbolic tangent. |
| `lerp` | `fun self: DetF32, other: DetF32, t: DetF32 -> DetF32` | Linear interpolation `self + (other - self) * t`. |

### `DetF64`

```tess
DetF64 = newtype F64
```

Canonical cross-platform deterministic 64-bit IEEE-754 float.

Normalizes `-0.0` to `+0.0` and canonicalizes all NaNs to `0x7FF8_0000_0000_0000` on every
construction and operation, ensuring lawful total `Eq`, `Ord`, and `Hash` for deterministic
simulation, lockstep replay checksums, and map keys.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `zero` | `DetF64` | Additive identity `+0.0`. |
| `one` | `DetF64` | Multiplicative identity `1.0`. |
| `nan_val` | `DetF64` | Canonical positive quiet NaN (`0x7FF8_0000_0000_0000`). |
| `inf_pos` | `DetF64` | Positive infinity. |
| `inf_neg` | `DetF64` | Negative infinity. |
| `pi_val` | `DetF64` | Archimedes' constant $\pi$. |
| `tau_val` | `DetF64` | Full circle constant $\tau = 2\pi$. |
| `e_val` | `DetF64` | Euler's number $e$. |
| `fromFloat` | `fun x: F64 -> DetF64` | Wrap an `F64`, canonicalizing NaN and normalizing `-0.0` to `+0.0`. |
| `toFloat` | `fun self: DetF64 -> F64` | Unwrap to a plain `F64`. |
| `fromBits` | `fun bits: U64 -> DetF64` | Construct from raw IEEE-754 `U64` bits (canonicalizing NaN and `-0.0`). |
| `toBits` | `fun self: DetF64 -> U64` | Return the canonical IEEE-754 `U64` bit pattern. |
| `fromI32` | `fun n: I32 -> DetF64` | Convert an `I32` to `DetF64`. |
| `fromI64` | `fun n: I64 -> DetF64` | Convert an `I64` to `DetF64`. |
| `toI64Trunc` | `fun self: DetF64 -> I64` | Truncate toward zero to `I64`, trapping on out-of-range or NaN in `.safe` mode. |
| `toI64Sat` | `fun self: DetF64 -> I64` | Saturating truncation toward zero to `I64`. |
| `isNan` | `fun self: DetF64 -> Bool` | Returns `true` when `self` is canonical NaN. |
| `isInf` | `fun self: DetF64 -> Bool` | Returns `true` when `self` is $+\infty$ or $-\infty$. |
| `isFinite` | `fun self: DetF64 -> Bool` | Returns `true` when `self` is finite. |
| `min` | `fun self: DetF64, other: DetF64 -> DetF64` | Smaller of `self` and `other` (non-NaN wins). |
| `max` | `fun self: DetF64, other: DetF64 -> DetF64` | Larger of `self` and `other` (non-NaN wins). |
| `clamp` | `fun self: DetF64, lo: DetF64, hi: DetF64 -> DetF64` | Clamp `self` to `[lo, hi]`. |
| `floor` | `fun self: DetF64 -> DetF64` | Floor toward $-\infty$. |
| `ceil` | `fun self: DetF64 -> DetF64` | Ceiling toward $+\infty$. |
| `trunc` | `fun self: DetF64 -> DetF64` | Truncate toward zero. |
| `round` | `fun self: DetF64 -> DetF64` | Round to nearest integer (ties away from zero). |
| `roundEven` | `fun self: DetF64 -> DetF64` | Round to nearest integer (ties to even). |
| `sqrt` | `fun self: DetF64 -> DetF64` | Square root. |
| `rsqrt` | `fun self: DetF64 -> DetF64` | Reciprocal square root. |
| `fma` | `fun self: DetF64, b: DetF64, c: DetF64 -> DetF64` | Exact single-rounded fused multiply-add `self * b + c`. |
| `sin` | `fun self: DetF64 -> DetF64` | Sine (radians). |
| `cos` | `fun self: DetF64 -> DetF64` | Cosine (radians). |
| `tan` | `fun self: DetF64 -> DetF64` | Tangent (radians). |
| `asin` | `fun self: DetF64 -> DetF64` | Arcsine. |
| `acos` | `fun self: DetF64 -> DetF64` | Arccosine. |
| `atan` | `fun self: DetF64 -> DetF64` | Arctangent. |
| `atan2` | `fun self: DetF64, x: DetF64 -> DetF64` | Four-quadrant arctangent `atan2(self, x)`. |
| `exp` | `fun self: DetF64 -> DetF64` | Natural exponential $e^{\text{self}}$. |
| `exp2` | `fun self: DetF64 -> DetF64` | Base-2 exponential $2^{\text{self}}$. |
| `expm1` | `fun self: DetF64 -> DetF64` | Cancellation-free $e^{\text{self}} - 1$. |
| `log` | `fun self: DetF64 -> DetF64` | Natural logarithm. |
| `log2` | `fun self: DetF64 -> DetF64` | Base-2 logarithm. |
| `log10` | `fun self: DetF64 -> DetF64` | Base-10 logarithm. |
| `log1p` | `fun self: DetF64 -> DetF64` | Cancellation-free $\ln(1 + \text{self})$. |
| `pow` | `fun self: DetF64, other: DetF64 -> DetF64` | Power `self ^ other`. |
| `cbrt` | `fun self: DetF64 -> DetF64` | Cube root. |
| `hypot` | `fun self: DetF64, y: DetF64 -> DetF64` | Overflow-safe hypotenuse $\sqrt{\text{self}^2 + y^2}$. |
| `sinh` | `fun self: DetF64 -> DetF64` | Hyperbolic sine. |
| `cosh` | `fun self: DetF64 -> DetF64` | Hyperbolic cosine. |
| `tanh` | `fun self: DetF64 -> DetF64` | Hyperbolic tangent. |
| `lerp` | `fun self: DetF64, other: DetF64, t: DetF64 -> DetF64` | Linear interpolation `self + (other - self) * t`. |

### `FrexpResult`

```tess
FrexpResult : fun T: Type -> Type
```

Decomposed floating-point representation returned by `frexp` (`x = mantissa * 2^exp`).

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.mantissa` | `T` | Normalized significand in `[0.5, 1.0)` (or `0`, `±inf`, `NaN` unchanged). |
| `.exp` | `I32` | Base-2 exponent (`0` for zero, infinity, and NaN). |

### `IVec2`

```tess
IVec2 = IVec2
```

Two-component signed 32-bit integer vector.

### `IVec3`

```tess
IVec3 = IVec3
```

Three-component signed 32-bit integer vector.

### `IVec4`

```tess
IVec4 = IVec4
```

Four-component signed 32-bit integer vector.

### `Mat2`

```tess
Mat2 = newtype struct { .cols: array 2 Vec2 = array 2 Vec2 [Vec2 [1.0, 0.0], Vec2 [0.0, 1.0]] }
```

Column-major 2x2 single-precision matrix (`cols[c]` is column `c`).

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.cols` | `array 2 Vec2` | Column vectors `cols[0]` and `cols[1]` in column-major order. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `identity` | `Mat2` | 2x2 identity matrix. |
| `fromCols` | `fun c0: Vec2, c1: Vec2 -> Mat2` | Construct a `Mat2` from column vectors `c0` and `c1`. |
| `rotation` | `fun angle: F32 -> Mat2` | Construct a 2D counter-clockwise rotation matrix by `angle` radians. |
| `mulVec` | `fun self: Mat2, v: Vec2 -> Vec2` | Multiply this matrix by a 2D column vector. |
| `mul` | `fun self: Mat2, other: Mat2 -> Mat2` | Multiply this matrix by another `Mat2`. |
| `transpose` | `fun self: Mat2 -> Mat2` | Matrix transpose. |
| `det` | `fun self: Mat2 -> F32` | Matrix determinant. |
| `inverse` | `fun self: Mat2 -> opt Mat2` | Matrix inverse, returning `null` when singular (`det == 0`). |

### `Mat3`

```tess
Mat3 = newtype struct { .cols: array 3 Vec3 = array 3 Vec3 [Vec3 [1.0, 0.0, 0.0], Vec3 [0.0, 1.0, 0.0], Vec3 [0.0, 0.0, 1.0]] }
```

Column-major 3x3 single-precision matrix (`cols[c]` is column `c`).

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.cols` | `array 3 Vec3` | Column vectors `cols[0..2]` in column-major order. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `identity` | `Mat3` | 3x3 identity matrix. |
| `fromCols` | `fun c0: Vec3, c1: Vec3, c2: Vec3 -> Mat3` | Construct a `Mat3` from column vectors `c0`, `c1`, and `c2`. |
| `mulVec` | `fun self: Mat3, v: Vec3 -> Vec3` | Multiply this matrix by a 3D column vector. |
| `mul` | `fun self: Mat3, other: Mat3 -> Mat3` | Multiply this matrix by another `Mat3`. |
| `transpose` | `fun self: Mat3 -> Mat3` | Matrix transpose. |
| `det` | `fun self: Mat3 -> F32` | Matrix determinant. |

### `Mat4`

```tess
Mat4 = newtype struct { .cols: array 4 Vec4 = array 4 Vec4 [Vec4 [1.0, 0.0, 0.0, 0.0], Vec4 [0.0, 1.0, 0.0, 0.0], Vec4 [0.0, 0.0, 1.0, 0.0], Vec4 [0.0, 0.0, 0.0, 1.0]] }
```

Column-major 4x4 single-precision matrix (`cols[c]` is column `c`, Vulkan/GLSL clip-space compatible).

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.cols` | `array 4 Vec4` | Column vectors `cols[0..3]` in column-major order. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `identity` | `Mat4` | 4x4 identity matrix. |
| `fromCols` | `fun c0: Vec4, c1: Vec4, c2: Vec4, c3: Vec4 -> Mat4` | Construct a `Mat4` from column vectors `c0`, `c1`, `c2`, and `c3`. |
| `mulVec` | `fun self: Mat4, v: Vec4 -> Vec4` | Multiply this matrix by a 4D column vector. |
| `mul` | `fun self: Mat4, other: Mat4 -> Mat4` | Multiply this matrix by another `Mat4`. |
| `transpose` | `fun self: Mat4 -> Mat4` | Matrix transpose. |
| `translation` | `fun t: Vec3 -> Mat4` | Construct a 3D translation matrix. |
| `scale` | `fun s: Vec3 -> Mat4` | Construct a 3D non-uniform scale matrix. |
| `rotationX` | `fun angle: F32 -> Mat4` | Construct a 3D rotation matrix about the X axis by `angle` radians. |
| `rotationY` | `fun angle: F32 -> Mat4` | Construct a 3D rotation matrix about the Y axis by `angle` radians. |
| `rotationZ` | `fun angle: F32 -> Mat4` | Construct a 3D rotation matrix about the Z axis by `angle` radians. |
| `orthographic` | `fun left: F32, right: F32, bottom: F32, top: F32, near: F32, far: F32 -> Mat4` | Right-handed orthographic projection matrix mapping depth `[near, far]` to `[0, 1]`. |
| `perspective` | `fun fov_y_rad: F32, aspect: F32, near: F32, far: F32 -> Mat4` | Right-handed perspective projection matrix mapping depth `[near, far]` to `[0, 1]`. |
| `lookAt` | `fun eye: Vec3, target: Vec3, up: Vec3 -> Mat4` | Right-handed view matrix looking from `eye` toward `target` with up direction `up`. |

### `Quat`

```tess
Quat = newtype struct { .v: Vec4 = Vec4 [0.0, 0.0, 0.0, 1.0] }
```

Unit quaternion `(x, y, z, w)` representing a 3D rotation.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.v` | `Vec4` | Quaternion components `[x, y, z, w]` where `w` is the scalar part. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `identity` | `Quat` | Identity rotation quaternion `[0, 0, 0, 1]`. |
| `fromXYZW` | `fun x: F32, y: F32, z: F32, w: F32 -> Quat` | Construct a quaternion from raw `(x, y, z, w)` components. |
| `fromAxisAngle` | `fun axis: Vec3, angle: F32 -> Quat` | Construct a unit quaternion rotating by `angle` radians around `axis`. |
| `normalize` | `fun self: Quat -> Quat` | Normalize this quaternion to unit length (falling back to identity on zero length). |
| `conjugate` | `fun self: Quat -> Quat` | Quaternion conjugate (`[-x, -y, -z, w]`), equal to the inverse for unit quaternions. |
| `mul` | `fun self: Quat, other: Quat -> Quat` | Hamilton product composing rotations `self` followed by `other`. |
| `rotateVec3` | `fun self: Quat, p: Vec3 -> Vec3` | Rotate a 3D vector by this unit quaternion. |
| `toMat4` | `fun self: Quat -> Mat4` | Convert this unit quaternion into a column-major 4x4 rotation matrix. |
| `nlerp` | `fun a: Quat, b: Quat, t: F32 -> Quat` | Normalized linear interpolation (shortest-arc) between two unit quaternions. |

### `SinCos`

```tess
SinCos : fun T: Type -> Type
```

Simultaneous sine and cosine pair returned by `sincos`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.sin` | `T` | Sine component `sin(x)`. |
| `.cos` | `T` | Cosine component `cos(x)`. |

### `UVec2`

```tess
UVec2 = UVec2
```

Two-component unsigned 32-bit integer vector.

### `UVec3`

```tess
UVec3 = UVec3
```

Three-component unsigned 32-bit integer vector.

### `UVec4`

```tess
UVec4 = UVec4
```

Four-component unsigned 32-bit integer vector.

### `Vec2`

```tess
Vec2 = Vec2
```

Two-component single-precision floating-point vector.

### `Vec3`

```tess
Vec3 = Vec3
```

Three-component single-precision floating-point vector.

### `Vec4`

```tess
Vec4 = Vec4
```

Four-component single-precision floating-point vector.

## Constants

### `e`

```tess
e : Float
```

Euler's number $e \approx 2.718281828459045\ldots$

### `frac_1_pi`

```tess
frac_1_pi : Float
```

Reciprocal pi ($1 / \pi \approx 0.3183098861837907\ldots$).

### `frac_1_sqrt2`

```tess
frac_1_sqrt2 : Float
```

Reciprocal square root of 2 ($1 / \sqrt{2} \approx 0.7071067811865476\ldots$).

### `frac_2_pi`

```tess
frac_2_pi : Float
```

Twice reciprocal pi ($2 / \pi \approx 0.6366197723675814\ldots$).

### `frac_pi_2`

```tess
frac_pi_2 : Float
```

Half pi ($\pi / 2 \approx 1.5707963267948966\ldots$).

### `frac_pi_4`

```tess
frac_pi_4 : Float
```

Quarter pi ($\pi / 4 \approx 0.7853981633974483\ldots$).

### `ln10`

```tess
ln10 : Float
```

Natural logarithm of 10 ($\ln 10 \approx 2.302585092994046\ldots$).

### `ln2`

```tess
ln2 : Float
```

Natural logarithm of 2 ($\ln 2 \approx 0.6931471805599453\ldots$).

### `log10_e`

```tess
log10_e : Float
```

Base-10 logarithm of $e$ ($\log_{10} e \approx 0.4342944819032518\ldots$).

### `log2_e`

```tess
log2_e : Float
```

Base-2 logarithm of $e$ ($\log_2 e \approx 1.4426950408889634\ldots$).

### `phi`

```tess
phi : Float
```

Golden ratio ($\varphi = (1 + \sqrt{5}) / 2 \approx 1.618033988749895\ldots$).

### `pi`

```tess
pi : Float
```

Archimedes' constant $\pi \approx 3.141592653589793\ldots$

### `qnan_f32`

```tess
qnan_f32 : F32
```

Canonical positive quiet NaN for `F32`.

### `qnan_f32_bits`

```tess
qnan_f32_bits : U32
```

Canonical positive quiet NaN bit pattern for `F32` (`0x7FC0_0000`).

### `qnan_f64`

```tess
qnan_f64 : F64
```

Canonical positive quiet NaN for `F64`.

### `qnan_f64_bits`

```tess
qnan_f64_bits : U64
```

Canonical positive quiet NaN bit pattern for `F64` (`0x7FF8_0000_0000_0000`).

### `sqrt2`

```tess
sqrt2 : Float
```

Square root of 2 ($\sqrt{2} \approx 1.4142135623730951\ldots$).

### `tau`

```tess
tau : Float
```

Full circle constant $\tau = 2\pi \approx 6.283185307179586\ldots$

## Functions

### `abs`

```tess
abs : fun $T: Type, x: T -> T
```

Absolute value of `x` (canonicalizes NaN for floats on CPU/Wasm).

### `acos`

```tess
acos : fun $T: Type, x: T -> T
```

Arccosine of `x` in $[0, \pi]$ (returns canonical qNaN when $|x| > 1$).

### `asin`

```tess
asin : fun $T: Type, x: T -> T
```

Arcsine of `x` in $[-\pi/2, \pi/2]$ (returns canonical qNaN when $|x| > 1$).

### `atan`

```tess
atan : fun $T: Type, x: T -> T
```

Arctangent of `x` in $[-\pi/2, \pi/2]$.

### `atan2`

```tess
atan2 : fun $T: Type, y: T, x: T -> T
```

Four-quadrant arctangent of `y / x` in $[-\pi, \pi]$.

### `canonicalize`

```tess
canonicalize : fun $T: Type, x: T -> T
```

Canonicalize any NaN payload or sign bit to positive quiet NaN (`0x7FC0_0000` / `0x7FF8_0000_0000_0000`).

### `canonicalizeZero`

```tess
canonicalizeZero : fun $T: Type, x: T -> T
```

Canonicalize any NaN to positive quiet NaN and normalize `-0.0` to `+0.0`.

### `cbrt`

```tess
cbrt : fun $T: Type, x: T -> T
```

Cube root $\sqrt[3]{x}$.

### `ceil`

```tess
ceil : fun $T: Type, x: T -> T
```

Smallest integer value greater than or equal to `x`.

### `clamp`

```tess
clamp : fun $T: Type, x: T, lo: T, hi: T -> T
```

Clamp `x` to the inclusive interval `[lo, hi]`.

### `copysign`

```tess
copysign : fun $T: Type, mag: T, sgn: T -> T
```

Return a value with the magnitude of `mag` and the sign bit of `sgn`.

### `cos`

```tess
cos : fun $T: Type, x: T -> T
```

Cosine of `x` (radians).

### `cosh`

```tess
cosh : fun $T: Type, x: T -> T
```

Hyperbolic cosine $\cosh(x)$.

### `cross`

```tess
cross : fun $T: Type, a: vec 3 T, b: vec 3 T -> vec 3 T
```

3D vector cross product generic over floating-point scalar type `T`.

### `degrees`

```tess
degrees : fun $T: Type, rad: T -> T
```

Convert radians to degrees.

### `distance`

```tess
distance : fun $N: Nat, $T: Type, a: vec N T, b: vec N T -> T with [N > 0]
```

Euclidean distance between two N-dimensional floating-point vectors.

### `distanceSq`

```tess
distanceSq : fun $N: Nat, $T: Type, a: vec N T, b: vec N T -> T with [N > 0]
```

Squared Euclidean distance between two N-dimensional vectors.

### `divCeil`

```tess
divCeil : fun a: U32, b: U32 -> U32
```

Ceiling integer division $\lceil a / b \rceil$ for `U32`.

### `divCeil64`

```tess
divCeil64 : fun a: U64, b: U64 -> U64
```

Ceiling integer division $\lceil a / b \rceil$ for `U64`.

### `dot`

```tess
dot : fun $N: Nat, $T: Type, a: vec N T, b: vec N T -> T with [N > 0]
```

Generic N-dimensional vector dot product, statically unrolled over `0 ..< N`.

### `dvec2`

```tess
dvec2 : fun x: F64, y: F64 -> DVec2
```

Construct a 2-lane `F64` vector `[x, y]`.

### `dvec3`

```tess
dvec3 : fun x: F64, y: F64, z: F64 -> DVec3
```

Construct a 3-lane `F64` vector `[x, y, z]`.

### `dvec4`

```tess
dvec4 : fun x: F64, y: F64, z: F64, w: F64 -> DVec4
```

Construct a 4-lane `F64` vector `[x, y, z, w]`.

### `exp`

```tess
exp : fun $T: Type, x: T -> T
```

Natural exponential $e^x$.

### `exp2`

```tess
exp2 : fun $T: Type, x: T -> T
```

Base-2 exponential $2^x$.

### `expm1`

```tess
expm1 : fun $T: Type, x: T -> T
```

Cancellation-free $e^x - 1$.

### `floor`

```tess
floor : fun $T: Type, x: T -> T
```

Largest integer value less than or equal to `x`.

### `fma`

```tess
fma : fun $T: Type, a: T, b: T, c: T -> T
```

Fused multiply-add (`a * b + c`) with a single IEEE-754 rounding step.

### `fract`

```tess
fract : fun $T: Type, x: T -> T
```

Fractional part of `x` (`x - floor(x)`).

### `frexp`

```tess
frexp : fun $T: Type, x: T -> struct { .mantissa: T, .exp: I32 = 0 }
```

Decompose `x` into normalized significand `mantissa` in $[0.5, 1.0)$ and base-2 exponent `exp`.

### `gcd`

```tess
gcd : fun a_in: U32, b_in: U32 -> U32
```

Greatest common divisor of `a_in` and `b_in` via Euclid's algorithm.

### `hypot`

```tess
hypot : fun $T: Type, x: T, y: T -> T
```

Overflow- and underflow-safe Euclidean norm $\sqrt{x^2 + y^2}$.

### `isFinite`

```tess
isFinite : fun $T: Type, x: T -> Bool
```

Returns `true` if floating-point value `x` is neither NaN nor infinite.

### `isInf`

```tess
isInf : fun $T: Type, x: T -> Bool
```

Returns `true` if floating-point value `x` is $+\infty$ or $-\infty$.

### `isNan`

```tess
isNan : fun $T: Type, x: T -> Bool
```

Returns `true` if floating-point value `x` is NaN.

### `isNormal`

```tess
isNormal : fun $T: Type, x: T -> Bool
```

Returns `true` if floating-point value `x` is a non-zero normal IEEE-754 number.

### `isPowerOfTwo`

```tess
isPowerOfTwo : fun $T: Type, n: T -> Bool
```

Returns `true` if `n` is a positive power of two.

### `isSignNegative`

```tess
isSignNegative : fun $T: Type, x: T -> Bool
```

Returns `true` if the IEEE-754 sign bit of `x` is set (including `-0.0` and negative NaN).

### `isSubnormal`

```tess
isSubnormal : fun $T: Type, x: T -> Bool
```

Returns `true` if floating-point value `x` is a non-zero subnormal IEEE-754 number.

### `ivec2`

```tess
ivec2 : fun x: I32, y: I32 -> IVec2
```

Construct a 2-lane `I32` vector `[x, y]`.

### `ivec3`

```tess
ivec3 : fun x: I32, y: I32, z: I32 -> IVec3
```

Construct a 3-lane `I32` vector `[x, y, z]`.

### `ivec4`

```tess
ivec4 : fun x: I32, y: I32, z: I32, w: I32 -> IVec4
```

Construct a 4-lane `I32` vector `[x, y, z, w]`.

### `lcm`

```tess
lcm : fun a: U32, b: U32 -> U32
```

Least common multiple of `a` and `b` (`0` if either operand is `0`).

### `ldexp`

```tess
ldexp : fun $T: Type, x: T, exp_val: I32 -> T
```

Scale `x` by $2^{\text{exp}}$ using exact IEEE-754 exponent adjustment.

### `length`

```tess
length : fun $N: Nat, $T: Type, v: vec N T -> T with [N > 0]
```

Euclidean length of an N-dimensional floating-point vector.

### `lengthSq`

```tess
lengthSq : fun $N: Nat, $T: Type, v: vec N T -> T with [N > 0]
```

Squared Euclidean length of an N-dimensional vector.

### `lerp`

```tess
lerp : fun $T: Type, a: T, b: T, t: T -> T
```

Linear interpolation between `a` and `b` by factor `t` (`a + (b - a) * t`).

### `log`

```tess
log : fun $T: Type, x: T -> T
```

Natural logarithm $\ln(x)$.

### `log10`

```tess
log10 : fun $T: Type, x: T -> T
```

Base-10 logarithm $\log_{10}(x)$.

### `log1p`

```tess
log1p : fun $T: Type, x: T -> T
```

Cancellation-free $\ln(1 + x)$.

### `log2`

```tess
log2 : fun $T: Type, x: T -> T
```

Base-2 logarithm $\log_2(x)$.

### `log2Int`

```tess
log2Int : fun n: U32 -> U32
```

Floor base-2 logarithm of `n` (`0` for `n == 0`).

### `max`

```tess
max : fun $T: Type, a: T, b: T -> T
```

Larger of `a` and `b` (IEEE-754 `maximumNumber` for floats: non-NaN wins, `-0.0 < +0.0`, canonical qNaN).

### `maxInt`

```tess
maxInt : fun T: Type -> T
```

Maximum representable value of fixed-width integer type `T`.

### `maxPropagate`

```tess
maxPropagate : fun $T: Type, a: T, b: T -> T
```

Larger of `a` and `b` with NaN propagation (IEEE-754 `maximum`: returns canonical qNaN if either operand is NaN).

### `min`

```tess
min : fun $T: Type, a: T, b: T -> T
```

Smaller of `a` and `b` (IEEE-754 `minimumNumber` for floats: non-NaN wins, `-0.0 < +0.0`, canonical qNaN).

### `minInt`

```tess
minInt : fun T: Type -> T
```

Minimum representable value of fixed-width integer type `T`.

### `minPropagate`

```tess
minPropagate : fun $T: Type, a: T, b: T -> T
```

Smaller of `a` and `b` with NaN propagation (IEEE-754 `minimum`: returns canonical qNaN if either operand is NaN).

### `mix`

```tess
mix : fun $T: Type, a: T, b: T, t: T -> T
```

Alias for `lerp` matching GLSL/WGSL `mix`.

### `nextAfter`

```tess
nextAfter : fun $T: Type, from: T, to: T -> T
```

Return the next representable IEEE-754 floating-point value from `from` in the direction of `to`.

### `nextPowerOfTwo`

```tess
nextPowerOfTwo : fun n: U32 -> U32
```

Smallest power of two greater than or equal to `n` (`0` on `U32` overflow).

### `normalize`

```tess
normalize : fun $N: Nat, $T: Type, v: vec N T -> vec N T with [N > 0]
```

Zero-safe unit-length normalization of an N-dimensional floating-point vector.

### `normalizeFast`

```tess
normalizeFast : fun $N: Nat, $T: Type, v: vec N T -> vec N T with [N > 0]
```

Fast GPU-style unit-length normalization via reciprocal square root (`rsqrt`).

### `pow`

```tess
pow : fun $T: Type, x: T, y: T -> T
```

Exponentiation `x ^ y`.

### `radians`

```tess
radians : fun $T: Type, deg: T -> T
```

Convert degrees to radians.

### `reflect`

```tess
reflect : fun $N: Nat, $T: Type, i: vec N T, n: vec N T -> vec N T with [N > 0]
```

Reflect incident N-dimensional vector `i` about unit surface normal `n`.

### `refract`

```tess
refract : fun $N: Nat, $T: Type, i: vec N T, n: vec N T, eta: T -> vec N T
    with [N > 0]
```

Refract incident N-dimensional unit vector `i` through unit normal `n` with index ratio `eta`.

### `rem`

```tess
rem : fun $T: Type, a: T, b: T -> T
```

Exact IEEE-754 truncated floating-point remainder (`fmod`).

### `round`

```tess
round : fun $T: Type, x: T -> T
```

Round `x` to the nearest integer (halfway cases away from zero).

### `roundEven`

```tess
roundEven : fun $T: Type, x: T -> T
```

Round `x` to the nearest integer with halfway cases rounded to the nearest even integer (IEEE-754 RNE).

### `rsqrt`

```tess
rsqrt : fun $T: Type, x: T -> T
```

Reciprocal square root (`1 / sqrt(x)`).

### `scalbn`

```tess
scalbn : fun $T: Type, x: T, exp_val: I32 -> T
```

Alias for `ldexp`.

### `sin`

```tess
sin : fun $T: Type, x: T -> T
```

Sine of `x` (radians).

### `sincos`

```tess
sincos : fun $T: Type, x: T -> struct { .sin: T, .cos: T }
```

Simultaneous sine and cosine of `x` (radians) computed from a single range reduction.

### `sinh`

```tess
sinh : fun $T: Type, x: T -> T
```

Hyperbolic sine $\sinh(x)$.

### `smoothstep`

```tess
smoothstep : fun $T: Type, edge0: T, edge1: T, x: T -> T
```

Smooth Hermite interpolation between `0.0` and `1.0` across `[edge0, edge1]`.

### `splat`

```tess
splat : fun erase N: Nat, $T: Type, x: T -> vec N T with [N > 0]
```

Construct an N-lane vector with every lane set to `x`.

### `sqrt`

```tess
sqrt : fun $T: Type, x: T -> T
```

Square root of `x`.

### `step`

```tess
step : fun $T: Type, edge: T, x: T -> T
```

Step function returning `0.0` when `x < edge`, else `1.0`.

### `tan`

```tess
tan : fun $T: Type, x: T -> T
```

Tangent of `x` (radians).

### `tanh`

```tess
tanh : fun $T: Type, x: T -> T
```

Hyperbolic tangent $\tanh(x)$.

### `totalCmp`

```tess
totalCmp : fun $T: Type, a: T, b: T -> I8
```

Total ordering comparison (`-1`, `0`, `+1`) on canonicalized IEEE-754 floats (`-inf < finite < -0.0 < +0.0 < +inf < qNaN`).

### `totalEq`

```tess
totalEq : fun $T: Type, a: T, b: T -> Bool
```

Total bit-exact equality on canonicalized IEEE-754 floats (treats all NaNs as equal and distinguishes `-0.0` from `+0.0`).

### `totalHash`

```tess
totalHash : fun $T: Type, x: T -> U64
```

Deterministic 64-bit hash over the canonicalized IEEE-754 bit pattern of `x`.

### `totalOrderKeyF32`

```tess
totalOrderKeyF32 : fun x: F32 -> U32
```

Order-preserving unsigned 32-bit key for `F32` after NaN canonicalization (`-inf < finite < -0.0 < +0.0 < +inf < qNaN`).

### `totalOrderKeyF64`

```tess
totalOrderKeyF64 : fun x: F64 -> U64
```

Order-preserving unsigned 64-bit key for `F64` after NaN canonicalization (`-inf < finite < -0.0 < +0.0 < +inf < qNaN`).

### `trunc`

```tess
trunc : fun $T: Type, x: T -> T
```

Truncate the fractional part of `x` toward zero.

### `uvec2`

```tess
uvec2 : fun x: U32, y: U32 -> UVec2
```

Construct a 2-lane `U32` vector `[x, y]`.

### `uvec3`

```tess
uvec3 : fun x: U32, y: U32, z: U32 -> UVec3
```

Construct a 3-lane `U32` vector `[x, y, z]`.

### `uvec4`

```tess
uvec4 : fun x: U32, y: U32, z: U32, w: U32 -> UVec4
```

Construct a 4-lane `U32` vector `[x, y, z, w]`.

### `vec2`

```tess
vec2 : fun x: F32, y: F32 -> Vec2
```

Construct a 2-lane `F32` vector `[x, y]`.

### `vec3`

```tess
vec3 : fun x: F32, y: F32, z: F32 -> Vec3
```

Construct a 3-lane `F32` vector `[x, y, z]`.

### `vec4`

```tess
vec4 : fun x: F32, y: F32, z: F32, w: F32 -> Vec4
```

Construct a 4-lane `F32` vector `[x, y, z, w]`.

### `vec4ToArray`

```tess
vec4ToArray : fun v: Vec4 -> array 4 F32
```

Convert a 4-lane `F32` vector into a fixed 4-element C-ABI array.


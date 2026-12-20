# Module `/fixed`

Cross-platform-deterministic pure-integer fixed-point math and linear algebra (`/fixed/*`).

Provides generic `Fixed S Frac` numbers (backed by signed or unsigned integers up to 64 bits
with `Frac` fractional bits), ergonomic aliases (`Q16_16`, `Q24_8`, `Q2_30`, `Q32_32`, `Q48_16`,
`UQ16_16`, `UQ32_32`), 100% float-free roots and transcendentals computed in `I128`/`U128`
Q2.62 intermediate precision, and deterministic fixed-point vectors and quaternions (`Vec2`,
`Vec3`, `Vec4`, `Quat`) for simulation, physics, lockstep networking, and replay.

Default arithmetic operators (`+`, `-`, `*`, `/`, `%`, `-x`, `+x`) trap on overflow or
division by zero in `.safe` mode, matching Tess integer semantics, with symmetric truncation
toward zero for `*` and `/` (`(-a) * b == -(a * b)`). Explicit `*Sat`, `*Wrap`, `*Checked`,
`mulFloor`, and `mulRound` methods are provided alongside full `/hash/Hash` and pure-integer
`/io/Format` instances.

| Item | Kind | Summary |
| --- | --- | --- |
| [`Fixed`](#fixed) | Type | Generic pure-integer fixed-point number backed by integer type `S` with `Frac` fractional bits. |
| [`Q16_16`](#q16_16) | Type | Signed 32-bit Q16.16 fixed-point number (`[-32768, 32768)`, step $2^{-16}$). |
| [`Q24_8`](#q24_8) | Type | Signed 32-bit Q24.8 fixed-point number (`[-8388608, 8388608)`, step $2^{-8}$). |
| [`Q2_30`](#q2_30) | Type | Signed 32-bit Q2.30 fixed-point number (`[-2, 2)`, step $2^{-30}$, suited for unit vectors and angles). |
| [`Q32_32`](#q32_32) | Type | Signed 64-bit Q32.32 fixed-point number (`[-2.14e9, 2.14e9)`, step $2^{-32}$, recommended for 3D physics). |
| [`Q48_16`](#q48_16) | Type | Signed 64-bit Q48.16 fixed-point number (`[-1.4e14, 1.4e14)`, step $2^{-16}$, suited for large world coordinates). |
| [`Quat`](#quat) | Type | Deterministic unit quaternion `(x, y, z, w)` parameterized over signed `Fixed S Frac`. |
| [`QuatQ16`](#quatq16) | Type | Unit quaternion with `Q16_16` components. |
| [`QuatQ32`](#quatq32) | Type | Unit quaternion with `Q32_32` components. |
| [`SinCos`](#sincos) | Type | Simultaneous sine and cosine pair returned by fixed-point `sincos`. |
| [`UQ16_16`](#uq16_16) | Type | Unsigned 32-bit UQ16.16 fixed-point number (`[0, 65536)`, step $2^{-16}$). |
| [`UQ32_32`](#uq32_32) | Type | Unsigned 64-bit UQ32.32 fixed-point number (`[0, 4.29e9)`, step $2^{-32}$). |
| [`Vec2`](#vec2) | Type | Two-component deterministic fixed-point vector parameterized over `Fixed S Frac`. |
| [`Vec2Q16`](#vec2q16) | Type | 2D vector with `Q16_16` components. |
| [`Vec2Q32`](#vec2q32) | Type | 2D vector with `Q32_32` components. |
| [`Vec2Q48`](#vec2q48) | Type | 2D vector with `Q48_16` components. |
| [`Vec3`](#vec3) | Type | Three-component deterministic fixed-point vector parameterized over `Fixed S Frac`. |
| [`Vec3Q16`](#vec3q16) | Type | 3D vector with `Q16_16` components. |
| [`Vec3Q32`](#vec3q32) | Type | 3D vector with `Q32_32` components. |
| [`Vec3Q48`](#vec3q48) | Type | 3D vector with `Q48_16` components. |
| [`Vec4`](#vec4) | Type | Four-component deterministic fixed-point vector parameterized over `Fixed S Frac`. |
| [`Vec4Q16`](#vec4q16) | Type | 4D vector with `Q16_16` components. |
| [`Vec4Q32`](#vec4q32) | Type | 4D vector with `Q32_32` components. |
| [`convert`](#convert) | Function | Convert `x` from `Fixed SrcS SrcFrac` to `Fixed DstS DstFrac` by exact bit-shift rescaling, trapping on overflow. |
| [`convertChecked`](#convertchecked) | Function | Checked conversion from `Fixed SrcS SrcFrac` to `Fixed DstS DstFrac`, unwinding `/ctrl/Reject` on overflow. |
| [`convertSat`](#convertsat) | Function | Saturating conversion from `Fixed SrcS SrcFrac` to `Fixed DstS DstFrac`. |
| [`e`](#e) | Function | Euler's number $e$ in fixed-point format `Fixed S Frac`. |
| [`fracPi2`](#fracpi2) | Function | Half pi ($\pi / 2$) in fixed-point format `Fixed S Frac`. |
| [`fracPi4`](#fracpi4) | Function | Quarter pi ($\pi / 4$) in fixed-point format `Fixed S Frac`. |
| [`ln2`](#ln2) | Function | Natural logarithm of 2 ($\ln 2$) in fixed-point format `Fixed S Frac`. |
| [`pi`](#pi) | Function | Archimedes' constant $\pi$ in fixed-point format `Fixed S Frac`. |
| [`sqrt2`](#sqrt2) | Function | Square root of 2 ($\sqrt{2}$) in fixed-point format `Fixed S Frac`. |
| [`tau`](#tau) | Function | Full circle constant $\tau = 2\pi$ in fixed-point format `Fixed S Frac`. |

## Types

### `Fixed`

```tess
Fixed : fun S: Type, erase Frac: Nat -> Type
```

Generic pure-integer fixed-point number backed by integer type `S` with `Frac` fractional bits.

`S` may be any signed or unsigned fixed-width integer of `8`, `16`, `32`, or `64` bits,
with `1 <= Frac <= bits - 2` (signed) or `1 <= Frac <= bits - 1` (unsigned) so `0`, `1`,
and `0.5` are always representable.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.raw` | `S` | Raw scaled backing integer (`value = raw / 2^Frac`). |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `Storage` | `@0.0` |  |
| `frac_bits` | `U32` | Number of fractional bits (`Frac`). |
| `is_signed` | `Bool` | Whether the backing storage is signed. |
| `zero` | `Fixed S Frac` | Additive identity `0`. |
| `one` | `Fixed S Frac` | Multiplicative identity `1`. |
| `half` | `Fixed S Frac` | One half (`0.5`). |
| `eps` | `Fixed S Frac` | Smallest positive representable step (`2^-Frac`). |
| `min_val` | `Fixed S Frac` | Minimum representable value. |
| `max_val` | `Fixed S Frac` | Maximum representable value. |
| `fromRaw` | `fun raw: S -> Fixed S Frac` | Construct from a raw pre-scaled backing integer. |
| `toRaw` | `fun self: Fixed S Frac -> S` | Extract the raw scaled backing integer. |
| `fromInt` | `fun n: S -> Fixed S Frac` | Construct from an integer `n`, trapping on overflow in `.safe` mode. |
| `fromIntSat` | `fun n: S -> Fixed S Frac` | Saturating construction from integer `n`. |
| `fromIntChecked` | `fun n: S -> Fixed S Frac with [/ctrl/Reject]` | Checked construction from integer `n`, unwinding `/ctrl/Reject` on overflow. |
| `fromRatio` | `fun num: S, den: S -> Fixed S Frac` | Exact rational construction `num / den`, trapping on division by zero or overflow. |
| `fromRatioSat` | `fun num: S, den: S -> Fixed S Frac` | Saturating rational construction `num / den` (traps only when `den == 0`). |
| `fromRatioChecked` | `fun num: S, den: S -> Fixed S Frac with [/ctrl/Reject]` | Checked rational construction `num / den`, unwinding `/ctrl/Reject` on division by zero or overflow. |
| `fromF64` | `fun x: F64 -> Fixed S Frac` | Deterministic conversion from `F64` via exact IEEE-754 bit extraction, trapping on NaN, Inf, or overflow. |
| `fromF64Checked` | `fun x: F64 -> Fixed S Frac with [/ctrl/Reject]` | Checked deterministic conversion from `F64`, unwinding `/ctrl/Reject` on NaN, Inf, or out-of-range. |
| `fromF64Sat` | `fun x: F64 -> Fixed S Frac` | Saturating deterministic conversion from `F64` (NaN maps to `zero`). |
| `fromF32` | `fun x: F32 -> Fixed S Frac` | Deterministic conversion from `F32`, trapping on NaN, Inf, or overflow. |
| `fromF32Checked` | `fun x: F32 -> Fixed S Frac with [/ctrl/Reject]` | Checked deterministic conversion from `F32`, unwinding `/ctrl/Reject` on NaN, Inf, or out-of-range. |
| `fromF32Sat` | `fun x: F32 -> Fixed S Frac` | Saturating deterministic conversion from `F32` (NaN maps to `zero`). |
| `toF64` | `fun self: Fixed S Frac -> F64` | Convert to IEEE-754 `F64` deterministically. |
| `toF32` | `fun self: Fixed S Frac -> F32` | Convert to IEEE-754 `F32` deterministically. |
| `toIntTrunc` | `fun self: Fixed S Frac -> S` | Truncate fractional part toward zero to integer `S`. |
| `toIntFloor` | `fun self: Fixed S Frac -> S` | Floor toward $-\infty$ to integer `S`. |
| `toIntCeil` | `fun self: Fixed S Frac -> S` | Ceiling toward $+\infty$ to integer `S`. |
| `toIntRound` | `fun self: Fixed S Frac -> S` | Round to nearest integer `S` (halfway cases away from zero). |
| `addChecked` | `fun self: Fixed S Frac, other: Fixed S Frac -> Fixed S Frac with [/ctrl/Reject]` | Checked addition, unwinding `/ctrl/Reject` on overflow. |
| `addSat` | `fun self: Fixed S Frac, other: Fixed S Frac -> Fixed S Frac` | Saturating addition. |
| `addWrap` | `fun self: Fixed S Frac, other: Fixed S Frac -> Fixed S Frac` | Wrapping addition. |
| `subChecked` | `fun self: Fixed S Frac, other: Fixed S Frac -> Fixed S Frac with [/ctrl/Reject]` | Checked subtraction, unwinding `/ctrl/Reject` on overflow. |
| `subSat` | `fun self: Fixed S Frac, other: Fixed S Frac -> Fixed S Frac` | Saturating subtraction. |
| `subWrap` | `fun self: Fixed S Frac, other: Fixed S Frac -> Fixed S Frac` | Wrapping subtraction. |
| `mul` | `fun self: Fixed S Frac, other: Fixed S Frac -> Fixed S Frac` | Multiplication with symmetric truncation toward zero, trapping on overflow in `.safe` mode. |
| `mulFloor` | `fun self: Fixed S Frac, other: Fixed S Frac -> Fixed S Frac` | Multiplication using fast floor arithmetic right shift (`>> Frac`), trapping on overflow. |
| `mulRound` | `fun self: Fixed S Frac, other: Fixed S Frac -> Fixed S Frac` | Multiplication with symmetric round-half-away-from-zero, trapping on overflow. |
| `mulChecked` | `fun self: Fixed S Frac, other: Fixed S Frac -> Fixed S Frac with [/ctrl/Reject]` | Checked multiplication (symmetric truncation), unwinding `/ctrl/Reject` on overflow. |
| `mulSat` | `fun self: Fixed S Frac, other: Fixed S Frac -> Fixed S Frac` | Saturating multiplication (symmetric truncation). |
| `mulRoundSat` | `fun self: Fixed S Frac, other: Fixed S Frac -> Fixed S Frac` | Saturating multiplication with symmetric round-half-away-from-zero. |
| `mulWrap` | `fun self: Fixed S Frac, other: Fixed S Frac -> Fixed S Frac` | Wrapping multiplication (symmetric truncation). |
| `div` | `fun self: Fixed S Frac, other: Fixed S Frac -> Fixed S Frac` | Division with symmetric truncation toward zero, trapping on division by zero or overflow. |
| `divChecked` | `fun self: Fixed S Frac, other: Fixed S Frac -> Fixed S Frac with [/ctrl/Reject]` | Checked division, unwinding `/ctrl/Reject` on division by zero or overflow. |
| `divSat` | `fun self: Fixed S Frac, other: Fixed S Frac -> Fixed S Frac` | Saturating division (traps only on division by zero). |
| `rem` | `fun self: Fixed S Frac, other: Fixed S Frac -> Fixed S Frac` | Remainder `self % other`, trapping on division by zero. |
| `remChecked` | `fun self: Fixed S Frac, other: Fixed S Frac -> Fixed S Frac with [/ctrl/Reject]` | Checked remainder, unwinding `/ctrl/Reject` on division by zero. |
| `negChecked` | `fun self: Fixed S Frac -> Fixed S Frac with [/ctrl/Reject]` | Checked negation, unwinding `/ctrl/Reject` on signed `min_val` overflow. |
| `negSat` | `fun self: Fixed S Frac -> Fixed S Frac` | Saturating negation (`min_val` clamps to `max_val`). |
| `negWrap` | `fun self: Fixed S Frac -> Fixed S Frac` | Wrapping negation. |
| `absChecked` | `fun self: Fixed S Frac -> Fixed S Frac with [/ctrl/Reject]` | Checked absolute value, unwinding `/ctrl/Reject` on signed `min_val` overflow. |
| `absSat` | `fun self: Fixed S Frac -> Fixed S Frac` | Saturating absolute value (`min_val` clamps to `max_val`). |
| `floor` | `fun self: Fixed S Frac -> Fixed S Frac` | Largest integer-valued fixed-point number less than or equal to `self`. |
| `ceil` | `fun self: Fixed S Frac -> Fixed S Frac` | Smallest integer-valued fixed-point number greater than or equal to `self`. |
| `trunc` | `fun self: Fixed S Frac -> Fixed S Frac` | Truncate fractional bits toward zero. |
| `round` | `fun self: Fixed S Frac -> Fixed S Frac` | Round to nearest integer-valued fixed-point number (halfway cases away from zero). |
| `fract` | `fun self: Fixed S Frac -> Fixed S Frac` | Fractional part `self - floor(self)` in `[0, 1)`. |
| `signum` | `fun self: Fixed S Frac -> Fixed S Frac` | Sign of `self` (`-1`, `0`, or `+1` for signed; `0` or `+1` for unsigned). |
| `min` | `fun self: Fixed S Frac, other: Fixed S Frac -> Fixed S Frac` | Smaller of `self` and `other`. |
| `max` | `fun self: Fixed S Frac, other: Fixed S Frac -> Fixed S Frac` | Larger of `self` and `other`. |
| `clamp` | `fun self: Fixed S Frac, lo: Fixed S Frac, hi: Fixed S Frac -> Fixed S Frac` | Clamp `self` to `[lo, hi]`. |
| `lerp` | `fun self: Fixed S Frac, other: Fixed S Frac, t: Fixed S Frac -> Fixed S Frac` | Linear interpolation `self + (other - self) * t` computed in widened precision. |
| `dot2` | `fun ax: Fixed S Frac, ay: Fixed S Frac, bx: Fixed S Frac, by: Fixed S Frac -> Fixed S Frac` | Widened 2-component dot product `ax * bx + ay * by` with a single final rounding step. |
| `dot3` | `fun ax: Fixed S Frac, ay: Fixed S Frac, az: Fixed S Frac, bx: Fixed S Frac, by: Fixed S Frac, bz: Fixed S Frac -> Fixed S Frac` | Widened 3-component dot product `ax * bx + ay * by + az * bz` with a single final rounding step. |
| `dot4` | `fun ax: Fixed S Frac, ay: Fixed S Frac, az: Fixed S Frac, aw: Fixed S Frac, bx: Fixed S Frac, by: Fixed S Frac, bz: Fixed S Frac, bw: Fixed S Frac -> Fixed S Frac` | Widened 4-component dot product with a single final rounding step. |
| `sqrtChecked` | `fun self: Fixed S Frac -> Fixed S Frac with [/ctrl/Reject]` | Exact pure-integer square root, unwinding `/ctrl/Reject` when `self < 0`. |
| `sqrt` | `fun self: Fixed S Frac -> Fixed S Frac` | Exact pure-integer square root, trapping when `self < 0`. |
| `rsqrt` | `fun self: Fixed S Frac -> Fixed S Frac` | Pure-integer reciprocal square root (`1 / sqrt(self)`), trapping when `self <= 0`. |
| `hypot` | `fun self: Fixed S Frac, y: Fixed S Frac -> Fixed S Frac` | Overflow-safe pure-integer hypotenuse $\sqrt{\text{self}^2 + y^2}$. |
| `sincos` | `fun self: Fixed S Frac -> struct { .sin: (Fixed S Frac), .cos: (Fixed S Frac) }` | Pure-integer simultaneous sine and cosine of `self` (radians). |
| `sin` | `fun self: Fixed S Frac -> Fixed S Frac` | Pure-integer sine of `self` (radians). |
| `cos` | `fun self: Fixed S Frac -> Fixed S Frac` | Pure-integer cosine of `self` (radians). |
| `tan` | `fun self: Fixed S Frac -> Fixed S Frac` | Pure-integer tangent of `self` (radians), trapping at poles (`cos(self) == 0`). |
| `atan` | `fun self: Fixed S Frac -> Fixed S Frac` | Pure-integer arctangent of `self` in $[-\pi/2, \pi/2]$. |
| `atan2` | `fun self: Fixed S Frac, x: Fixed S Frac -> Fixed S Frac` | Pure-integer four-quadrant arctangent `atan2(self, x)` in $[-\pi, \pi]$. |
| `asin` | `fun self: Fixed S Frac -> Fixed S Frac` | Pure-integer arcsine of `self` in $[-\pi/2, \pi/2]$, trapping when $\|x\| > 1$. |
| `acos` | `fun self: Fixed S Frac -> Fixed S Frac` | Pure-integer arccosine of `self` in $[0, \pi]$, trapping when $\|x\| > 1$. |
| `exp` | `fun self: Fixed S Frac -> Fixed S Frac` | Pure-integer natural exponential $e^{\text{self}}$, trapping on overflow. |
| `exp2` | `fun self: Fixed S Frac -> Fixed S Frac` | Pure-integer base-2 exponential $2^{\text{self}}$, trapping on overflow. |
| `log` | `fun self: Fixed S Frac -> Fixed S Frac` | Pure-integer natural logarithm $\ln(\text{self})$, trapping when `self <= 0`. |
| `log2` | `fun self: Fixed S Frac -> Fixed S Frac` | Pure-integer base-2 logarithm $\log_2(\text{self})$, trapping when `self <= 0`. |
| `pow` | `fun self: Fixed S Frac, exponent: Fixed S Frac -> Fixed S Frac` | Pure-integer exponentiation `self ^ exponent` (for positive `self`, `self == 0` with `exponent >= 0`, or `exponent == 0`). |

### `Q16_16`

```tess
Q16_16 = Q16_16
```

Signed 32-bit Q16.16 fixed-point number (`[-32768, 32768)`, step $2^{-16}$).

### `Q24_8`

```tess
Q24_8 = Q24_8
```

Signed 32-bit Q24.8 fixed-point number (`[-8388608, 8388608)`, step $2^{-8}$).

### `Q2_30`

```tess
Q2_30 = Q2_30
```

Signed 32-bit Q2.30 fixed-point number (`[-2, 2)`, step $2^{-30}$, suited for unit vectors and angles).

### `Q32_32`

```tess
Q32_32 = Q32_32
```

Signed 64-bit Q32.32 fixed-point number (`[-2.14e9, 2.14e9)`, step $2^{-32}$, recommended for 3D physics).

### `Q48_16`

```tess
Q48_16 = Q48_16
```

Signed 64-bit Q48.16 fixed-point number (`[-1.4e14, 1.4e14)`, step $2^{-16}$, suited for large world coordinates).

### `Quat`

```tess
Quat : fun S: Type, erase Frac: Nat -> Type
```

Deterministic unit quaternion `(x, y, z, w)` parameterized over signed `Fixed S Frac`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.x` | `Fixed S Frac` | X imaginary component. |
| `.y` | `Fixed S Frac` | Y imaginary component. |
| `.z` | `Fixed S Frac` | Z imaginary component. |
| `.w` | `Fixed S Frac` | W real (scalar) component. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `identity` | `Quat S Frac` | Identity rotation quaternion `(0, 0, 0, 1)`. |
| `fromXYZW` | `fun x: Fixed S Frac, y: Fixed S Frac, z: Fixed S Frac, w: Fixed S Frac -> Quat S Frac` | Construct from raw `(x, y, z, w)` components. |
| `fromAxisAngle` | `fun axis: Vec3 S Frac, angle: Fixed S Frac -> Quat S Frac` | Construct a unit quaternion rotating by `angle` radians around `axis`. |
| `normalize` | `fun self: Quat S Frac -> Quat S Frac` | Normalize to unit length (falling back to identity on zero length). |
| `conjugate` | `fun self: Quat S Frac -> Quat S Frac` | Quaternion conjugate `(-x, -y, -z, w)`. |
| `mul` | `fun self: Quat S Frac, other: Quat S Frac -> Quat S Frac` | Hamilton product composing rotations `self` followed by `other`. |
| `rotateVec3` | `fun self: Quat S Frac, p: Vec3 S Frac -> Vec3 S Frac` | Rotate a 3D fixed-point vector `p` by this unit quaternion. |
| `nlerp` | `fun a: Quat S Frac, b: Quat S Frac, t: Fixed S Frac -> Quat S Frac` | Shortest-arc normalized linear interpolation between `a` and `b` by factor `t`. |
| `toF32` | `fun self: Quat S Frac -> Quat` | Convert to floating-point `/math/Quat`. |
| `fromF32` | `fun q: Quat -> Quat S Frac` | Construct from floating-point `/math/Quat`. |

### `QuatQ16`

```tess
QuatQ16 = QuatQ16
```

Unit quaternion with `Q16_16` components.

### `QuatQ32`

```tess
QuatQ32 = QuatQ32
```

Unit quaternion with `Q32_32` components.

### `SinCos`

```tess
SinCos : fun F: Type -> Type
```

Simultaneous sine and cosine pair returned by fixed-point `sincos`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.sin` | `F` | Sine component `sin(x)`. |
| `.cos` | `F` | Cosine component `cos(x)`. |

### `UQ16_16`

```tess
UQ16_16 = UQ16_16
```

Unsigned 32-bit UQ16.16 fixed-point number (`[0, 65536)`, step $2^{-16}$).

### `UQ32_32`

```tess
UQ32_32 = UQ32_32
```

Unsigned 64-bit UQ32.32 fixed-point number (`[0, 4.29e9)`, step $2^{-32}$).

### `Vec2`

```tess
Vec2 : fun S: Type, erase Frac: Nat -> Type
```

Two-component deterministic fixed-point vector parameterized over `Fixed S Frac`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.x` | `Fixed S Frac` | X component. |
| `.y` | `Fixed S Frac` | Y component. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `zero` | `Vec2 S Frac` | Zero vector `(0, 0)`. |
| `fromXY` | `fun x: Fixed S Frac, y: Fixed S Frac -> Vec2 S Frac` | Construct a vector `(x, y)`. |
| `splat` | `fun v: Fixed S Frac -> Vec2 S Frac` | Construct a vector with both components set to `v`. |
| `fromF32` | `fun v: Vec2 -> Vec2 S Frac` | Construct from an `F32` SIMD vector `/math/Vec2`. |
| `toF32` | `fun self: Vec2 S Frac -> Vec2` | Convert to an `F32` SIMD vector `/math/Vec2`. |
| `fromF64` | `fun v: DVec2 -> Vec2 S Frac` | Construct from an `F64` SIMD vector `/math/DVec2`. |
| `toF64` | `fun self: Vec2 S Frac -> DVec2` | Convert to an `F64` SIMD vector `/math/DVec2`. |
| `scale` | `fun self: Vec2 S Frac, s: Fixed S Frac -> Vec2 S Frac` | Multiply every component by scalar `s`. |
| `divScalar` | `fun self: Vec2 S Frac, s: Fixed S Frac -> Vec2 S Frac` | Divide every component by scalar `s`. |
| `dot` | `fun self: Vec2 S Frac, other: Vec2 S Frac -> Fixed S Frac` | Widened dot product `self . other`. |
| `perpDot` | `fun self: Vec2 S Frac, other: Vec2 S Frac -> Fixed S Frac` | 2D scalar cross product (`self.x * other.y - self.y * other.x`). |
| `lengthSq` | `fun self: Vec2 S Frac -> Fixed S Frac` | Squared Euclidean length. |
| `length` | `fun self: Vec2 S Frac -> Fixed S Frac` | Overflow-safe Euclidean length via pure-integer `hypot`. |
| `distanceSq` | `fun self: Vec2 S Frac, other: Vec2 S Frac -> Fixed S Frac` | Squared Euclidean distance to `other`. |
| `distance` | `fun self: Vec2 S Frac, other: Vec2 S Frac -> Fixed S Frac` | Euclidean distance to `other`. |
| `normalize` | `fun self: Vec2 S Frac -> Vec2 S Frac` | Zero-safe unit-length normalization. |
| `min` | `fun self: Vec2 S Frac, other: Vec2 S Frac -> Vec2 S Frac` | Component-wise minimum. |
| `max` | `fun self: Vec2 S Frac, other: Vec2 S Frac -> Vec2 S Frac` | Component-wise maximum. |
| `clamp` | `fun self: Vec2 S Frac, lo: Vec2 S Frac, hi: Vec2 S Frac -> Vec2 S Frac` | Component-wise clamp to `[lo, hi]`. |
| `lerp` | `fun self: Vec2 S Frac, other: Vec2 S Frac, t: Fixed S Frac -> Vec2 S Frac` | Component-wise linear interpolation toward `other` by factor `t`. |
| `reflect` | `fun self: Vec2 S Frac, n: Vec2 S Frac -> Vec2 S Frac` | Reflect `self` about unit surface normal `n`. |

### `Vec2Q16`

```tess
Vec2Q16 = Vec2Q16
```

2D vector with `Q16_16` components.

### `Vec2Q32`

```tess
Vec2Q32 = Vec2Q32
```

2D vector with `Q32_32` components.

### `Vec2Q48`

```tess
Vec2Q48 = Vec2Q48
```

2D vector with `Q48_16` components.

### `Vec3`

```tess
Vec3 : fun S: Type, erase Frac: Nat -> Type
```

Three-component deterministic fixed-point vector parameterized over `Fixed S Frac`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.x` | `Fixed S Frac` | X component. |
| `.y` | `Fixed S Frac` | Y component. |
| `.z` | `Fixed S Frac` | Z component. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `zero` | `Vec3 S Frac` | Zero vector `(0, 0, 0)`. |
| `fromXYZ` | `fun x: Fixed S Frac, y: Fixed S Frac, z: Fixed S Frac -> Vec3 S Frac` | Construct a vector `(x, y, z)`. |
| `splat` | `fun v: Fixed S Frac -> Vec3 S Frac` | Construct a vector with all components set to `v`. |
| `fromF32` | `fun v: Vec3 -> Vec3 S Frac` | Construct from an `F32` SIMD vector `/math/Vec3`. |
| `toF32` | `fun self: Vec3 S Frac -> Vec3` | Convert to an `F32` SIMD vector `/math/Vec3`. |
| `fromF64` | `fun v: DVec3 -> Vec3 S Frac` | Construct from an `F64` SIMD vector `/math/DVec3`. |
| `toF64` | `fun self: Vec3 S Frac -> DVec3` | Convert to an `F64` SIMD vector `/math/DVec3`. |
| `scale` | `fun self: Vec3 S Frac, s: Fixed S Frac -> Vec3 S Frac` | Multiply every component by scalar `s`. |
| `divScalar` | `fun self: Vec3 S Frac, s: Fixed S Frac -> Vec3 S Frac` | Divide every component by scalar `s`. |
| `dot` | `fun self: Vec3 S Frac, other: Vec3 S Frac -> Fixed S Frac` | Widened dot product `self . other`. |
| `cross` | `fun self: Vec3 S Frac, other: Vec3 S Frac -> Vec3 S Frac` | 3D vector cross product `self x other`. |
| `lengthSq` | `fun self: Vec3 S Frac -> Fixed S Frac` | Squared Euclidean length. |
| `length` | `fun self: Vec3 S Frac -> Fixed S Frac` | Overflow-safe Euclidean length via pure-integer `hypot`. |
| `distanceSq` | `fun self: Vec3 S Frac, other: Vec3 S Frac -> Fixed S Frac` | Squared Euclidean distance to `other`. |
| `distance` | `fun self: Vec3 S Frac, other: Vec3 S Frac -> Fixed S Frac` | Euclidean distance to `other`. |
| `normalize` | `fun self: Vec3 S Frac -> Vec3 S Frac` | Zero-safe unit-length normalization. |
| `min` | `fun self: Vec3 S Frac, other: Vec3 S Frac -> Vec3 S Frac` | Component-wise minimum. |
| `max` | `fun self: Vec3 S Frac, other: Vec3 S Frac -> Vec3 S Frac` | Component-wise maximum. |
| `clamp` | `fun self: Vec3 S Frac, lo: Vec3 S Frac, hi: Vec3 S Frac -> Vec3 S Frac` | Component-wise clamp to `[lo, hi]`. |
| `lerp` | `fun self: Vec3 S Frac, other: Vec3 S Frac, t: Fixed S Frac -> Vec3 S Frac` | Component-wise linear interpolation toward `other` by factor `t`. |
| `reflect` | `fun self: Vec3 S Frac, n: Vec3 S Frac -> Vec3 S Frac` | Reflect `self` about unit surface normal `n`. |

### `Vec3Q16`

```tess
Vec3Q16 = Vec3Q16
```

3D vector with `Q16_16` components.

### `Vec3Q32`

```tess
Vec3Q32 = Vec3Q32
```

3D vector with `Q32_32` components.

### `Vec3Q48`

```tess
Vec3Q48 = Vec3Q48
```

3D vector with `Q48_16` components.

### `Vec4`

```tess
Vec4 : fun S: Type, erase Frac: Nat -> Type
```

Four-component deterministic fixed-point vector parameterized over `Fixed S Frac`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.x` | `Fixed S Frac` | X component. |
| `.y` | `Fixed S Frac` | Y component. |
| `.z` | `Fixed S Frac` | Z component. |
| `.w` | `Fixed S Frac` | W component. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `zero` | `Vec4 S Frac` | Zero vector `(0, 0, 0, 0)`. |
| `fromXYZW` | `fun x: Fixed S Frac, y: Fixed S Frac, z: Fixed S Frac, w: Fixed S Frac -> Vec4 S Frac` | Construct a vector `(x, y, z, w)`. |
| `splat` | `fun v: Fixed S Frac -> Vec4 S Frac` | Construct a vector with all components set to `v`. |
| `fromF32` | `fun v: Vec4 -> Vec4 S Frac` | Construct from an `F32` SIMD vector `/math/Vec4`. |
| `toF32` | `fun self: Vec4 S Frac -> Vec4` | Convert to an `F32` SIMD vector `/math/Vec4`. |
| `scale` | `fun self: Vec4 S Frac, s: Fixed S Frac -> Vec4 S Frac` | Multiply every component by scalar `s`. |
| `divScalar` | `fun self: Vec4 S Frac, s: Fixed S Frac -> Vec4 S Frac` | Divide every component by scalar `s`. |
| `dot` | `fun self: Vec4 S Frac, other: Vec4 S Frac -> Fixed S Frac` | Widened dot product `self . other`. |
| `lengthSq` | `fun self: Vec4 S Frac -> Fixed S Frac` | Squared Euclidean length. |
| `length` | `fun self: Vec4 S Frac -> Fixed S Frac` | Overflow-safe Euclidean length via pure-integer `hypot`. |
| `normalize` | `fun self: Vec4 S Frac -> Vec4 S Frac` | Zero-safe unit-length normalization. |
| `lerp` | `fun self: Vec4 S Frac, other: Vec4 S Frac, t: Fixed S Frac -> Vec4 S Frac` | Component-wise linear interpolation toward `other` by factor `t`. |

### `Vec4Q16`

```tess
Vec4Q16 = Vec4Q16
```

4D vector with `Q16_16` components.

### `Vec4Q32`

```tess
Vec4Q32 = Vec4Q32
```

4D vector with `Q32_32` components.

## Functions

### `convert`

```tess
convert : fun
    DstS: Type
    erase DstFrac: Nat
    $SrcS: Type
    $SrcFrac: Nat
    x: Fixed SrcS SrcFrac
-> Fixed DstS DstFrac
    with [
        /op/match (/op/type_info DstS) [[/op/variant union [Attr tag .auto] { .unit: (), .bool: (), .never: (), .int: struct { .signed: Bool, .bits: U16 }, .float: struct { .bits: U16 }, .struct: struct { .fields: Pack, .is_tuple: Bool, .is_bitpacked: Bool }, .union: struct { .variants: Pack, .is_tagged: Bool }, .enum: struct { .variants: Pack, .backing: Type }, .newtype: struct { .name: ptr 'Constant slice U8, .underlying: Type }, .array: struct { .len: U64, .elem: Type }, .vec: struct { .len: U64, .elem: Type }, .slice: struct { .elem: Type }, .buffer: struct { .elem: Type }, .ptr: struct { .region: Region, .pointee: Type }, .opt: struct { .elem: Type }, .fun: (), .opaque: (), .comptime: () } int ii, fun ii: struct { .signed: Bool, .bits: U16 } -> Bool. if if if if if ii.bits == 8. true else ii.bits == 16. true else ii.bits == 32. true else ii.bits == 64. DstFrac >= 1 else false. DstFrac <= (if ii.signed. /op/convert I256 (ii.bits - 2) else /op/convert I256 (ii.bits - 1)) else false, true], [/op/pat_wildcard, false, false]] Bool
        /op/match (/op/type_info SrcS) [[/op/variant union [Attr tag .auto] { .unit: (), .bool: (), .never: (), .int: struct { .signed: Bool, .bits: U16 }, .float: struct { .bits: U16 }, .struct: struct { .fields: Pack, .is_tuple: Bool, .is_bitpacked: Bool }, .union: struct { .variants: Pack, .is_tagged: Bool }, .enum: struct { .variants: Pack, .backing: Type }, .newtype: struct { .name: ptr 'Constant slice U8, .underlying: Type }, .array: struct { .len: U64, .elem: Type }, .vec: struct { .len: U64, .elem: Type }, .slice: struct { .elem: Type }, .buffer: struct { .elem: Type }, .ptr: struct { .region: Region, .pointee: Type }, .opt: struct { .elem: Type }, .fun: (), .opaque: (), .comptime: () } int ii, fun ii: struct { .signed: Bool, .bits: U16 } -> Bool. if if if if if ii.bits == 8. true else ii.bits == 16. true else ii.bits == 32. true else ii.bits == 64. SrcFrac >= 1 else false. SrcFrac <= (if ii.signed. /op/convert I256 (ii.bits - 2) else /op/convert I256 (ii.bits - 1)) else false, true], [/op/pat_wildcard, false, false]] Bool
    ]
```

Convert `x` from `Fixed SrcS SrcFrac` to `Fixed DstS DstFrac` by exact bit-shift rescaling, trapping on overflow.

### `convertChecked`

```tess
convertChecked : fun
    DstS: Type
    erase DstFrac: Nat
    $SrcS: Type
    $SrcFrac: Nat
    x: Fixed SrcS SrcFrac
-> Fixed DstS DstFrac
    with [
        /ctrl/Reject
        /op/match (/op/type_info DstS) [[/op/variant union [Attr tag .auto] { .unit: (), .bool: (), .never: (), .int: struct { .signed: Bool, .bits: U16 }, .float: struct { .bits: U16 }, .struct: struct { .fields: Pack, .is_tuple: Bool, .is_bitpacked: Bool }, .union: struct { .variants: Pack, .is_tagged: Bool }, .enum: struct { .variants: Pack, .backing: Type }, .newtype: struct { .name: ptr 'Constant slice U8, .underlying: Type }, .array: struct { .len: U64, .elem: Type }, .vec: struct { .len: U64, .elem: Type }, .slice: struct { .elem: Type }, .buffer: struct { .elem: Type }, .ptr: struct { .region: Region, .pointee: Type }, .opt: struct { .elem: Type }, .fun: (), .opaque: (), .comptime: () } int ii, fun ii: struct { .signed: Bool, .bits: U16 } -> Bool. if if if if if ii.bits == 8. true else ii.bits == 16. true else ii.bits == 32. true else ii.bits == 64. DstFrac >= 1 else false. DstFrac <= (if ii.signed. /op/convert I256 (ii.bits - 2) else /op/convert I256 (ii.bits - 1)) else false, true], [/op/pat_wildcard, false, false]] Bool
        /op/match (/op/type_info SrcS) [[/op/variant union [Attr tag .auto] { .unit: (), .bool: (), .never: (), .int: struct { .signed: Bool, .bits: U16 }, .float: struct { .bits: U16 }, .struct: struct { .fields: Pack, .is_tuple: Bool, .is_bitpacked: Bool }, .union: struct { .variants: Pack, .is_tagged: Bool }, .enum: struct { .variants: Pack, .backing: Type }, .newtype: struct { .name: ptr 'Constant slice U8, .underlying: Type }, .array: struct { .len: U64, .elem: Type }, .vec: struct { .len: U64, .elem: Type }, .slice: struct { .elem: Type }, .buffer: struct { .elem: Type }, .ptr: struct { .region: Region, .pointee: Type }, .opt: struct { .elem: Type }, .fun: (), .opaque: (), .comptime: () } int ii, fun ii: struct { .signed: Bool, .bits: U16 } -> Bool. if if if if if ii.bits == 8. true else ii.bits == 16. true else ii.bits == 32. true else ii.bits == 64. SrcFrac >= 1 else false. SrcFrac <= (if ii.signed. /op/convert I256 (ii.bits - 2) else /op/convert I256 (ii.bits - 1)) else false, true], [/op/pat_wildcard, false, false]] Bool
    ]
```

Checked conversion from `Fixed SrcS SrcFrac` to `Fixed DstS DstFrac`, unwinding `/ctrl/Reject` on overflow.

### `convertSat`

```tess
convertSat : fun
    DstS: Type
    erase DstFrac: Nat
    $SrcS: Type
    $SrcFrac: Nat
    x: Fixed SrcS SrcFrac
-> Fixed DstS DstFrac
    with [
        /op/match (/op/type_info DstS) [[/op/variant union [Attr tag .auto] { .unit: (), .bool: (), .never: (), .int: struct { .signed: Bool, .bits: U16 }, .float: struct { .bits: U16 }, .struct: struct { .fields: Pack, .is_tuple: Bool, .is_bitpacked: Bool }, .union: struct { .variants: Pack, .is_tagged: Bool }, .enum: struct { .variants: Pack, .backing: Type }, .newtype: struct { .name: ptr 'Constant slice U8, .underlying: Type }, .array: struct { .len: U64, .elem: Type }, .vec: struct { .len: U64, .elem: Type }, .slice: struct { .elem: Type }, .buffer: struct { .elem: Type }, .ptr: struct { .region: Region, .pointee: Type }, .opt: struct { .elem: Type }, .fun: (), .opaque: (), .comptime: () } int ii, fun ii: struct { .signed: Bool, .bits: U16 } -> Bool. if if if if if ii.bits == 8. true else ii.bits == 16. true else ii.bits == 32. true else ii.bits == 64. DstFrac >= 1 else false. DstFrac <= (if ii.signed. /op/convert I256 (ii.bits - 2) else /op/convert I256 (ii.bits - 1)) else false, true], [/op/pat_wildcard, false, false]] Bool
        /op/match (/op/type_info SrcS) [[/op/variant union [Attr tag .auto] { .unit: (), .bool: (), .never: (), .int: struct { .signed: Bool, .bits: U16 }, .float: struct { .bits: U16 }, .struct: struct { .fields: Pack, .is_tuple: Bool, .is_bitpacked: Bool }, .union: struct { .variants: Pack, .is_tagged: Bool }, .enum: struct { .variants: Pack, .backing: Type }, .newtype: struct { .name: ptr 'Constant slice U8, .underlying: Type }, .array: struct { .len: U64, .elem: Type }, .vec: struct { .len: U64, .elem: Type }, .slice: struct { .elem: Type }, .buffer: struct { .elem: Type }, .ptr: struct { .region: Region, .pointee: Type }, .opt: struct { .elem: Type }, .fun: (), .opaque: (), .comptime: () } int ii, fun ii: struct { .signed: Bool, .bits: U16 } -> Bool. if if if if if ii.bits == 8. true else ii.bits == 16. true else ii.bits == 32. true else ii.bits == 64. SrcFrac >= 1 else false. SrcFrac <= (if ii.signed. /op/convert I256 (ii.bits - 2) else /op/convert I256 (ii.bits - 1)) else false, true], [/op/pat_wildcard, false, false]] Bool
    ]
```

Saturating conversion from `Fixed SrcS SrcFrac` to `Fixed DstS DstFrac`.

### `e`

```tess
e : fun S: Type, erase Frac: Nat -> Fixed S Frac
    with [/op/match (/op/type_info S) [[/op/variant union [Attr tag .auto] { .unit: (), .bool: (), .never: (), .int: struct { .signed: Bool, .bits: U16 }, .float: struct { .bits: U16 }, .struct: struct { .fields: Pack, .is_tuple: Bool, .is_bitpacked: Bool }, .union: struct { .variants: Pack, .is_tagged: Bool }, .enum: struct { .variants: Pack, .backing: Type }, .newtype: struct { .name: ptr 'Constant slice U8, .underlying: Type }, .array: struct { .len: U64, .elem: Type }, .vec: struct { .len: U64, .elem: Type }, .slice: struct { .elem: Type }, .buffer: struct { .elem: Type }, .ptr: struct { .region: Region, .pointee: Type }, .opt: struct { .elem: Type }, .fun: (), .opaque: (), .comptime: () } int ii, fun ii: struct { .signed: Bool, .bits: U16 } -> Bool. if if if if if ii.bits == 8. true else ii.bits == 16. true else ii.bits == 32. true else ii.bits == 64. Frac >= 1 else false. Frac <= (if ii.signed. /op/convert I256 (ii.bits - 2) else /op/convert I256 (ii.bits - 1)) else false, true], [/op/pat_wildcard, false, false]] Bool]
```

Euler's number $e$ in fixed-point format `Fixed S Frac`.

### `fracPi2`

```tess
fracPi2 : fun S: Type, erase Frac: Nat -> Fixed S Frac
    with [/op/match (/op/type_info S) [[/op/variant union [Attr tag .auto] { .unit: (), .bool: (), .never: (), .int: struct { .signed: Bool, .bits: U16 }, .float: struct { .bits: U16 }, .struct: struct { .fields: Pack, .is_tuple: Bool, .is_bitpacked: Bool }, .union: struct { .variants: Pack, .is_tagged: Bool }, .enum: struct { .variants: Pack, .backing: Type }, .newtype: struct { .name: ptr 'Constant slice U8, .underlying: Type }, .array: struct { .len: U64, .elem: Type }, .vec: struct { .len: U64, .elem: Type }, .slice: struct { .elem: Type }, .buffer: struct { .elem: Type }, .ptr: struct { .region: Region, .pointee: Type }, .opt: struct { .elem: Type }, .fun: (), .opaque: (), .comptime: () } int ii, fun ii: struct { .signed: Bool, .bits: U16 } -> Bool. if if if if if ii.bits == 8. true else ii.bits == 16. true else ii.bits == 32. true else ii.bits == 64. Frac >= 1 else false. Frac <= (if ii.signed. /op/convert I256 (ii.bits - 2) else /op/convert I256 (ii.bits - 1)) else false, true], [/op/pat_wildcard, false, false]] Bool]
```

Half pi ($\pi / 2$) in fixed-point format `Fixed S Frac`.

### `fracPi4`

```tess
fracPi4 : fun S: Type, erase Frac: Nat -> Fixed S Frac
    with [/op/match (/op/type_info S) [[/op/variant union [Attr tag .auto] { .unit: (), .bool: (), .never: (), .int: struct { .signed: Bool, .bits: U16 }, .float: struct { .bits: U16 }, .struct: struct { .fields: Pack, .is_tuple: Bool, .is_bitpacked: Bool }, .union: struct { .variants: Pack, .is_tagged: Bool }, .enum: struct { .variants: Pack, .backing: Type }, .newtype: struct { .name: ptr 'Constant slice U8, .underlying: Type }, .array: struct { .len: U64, .elem: Type }, .vec: struct { .len: U64, .elem: Type }, .slice: struct { .elem: Type }, .buffer: struct { .elem: Type }, .ptr: struct { .region: Region, .pointee: Type }, .opt: struct { .elem: Type }, .fun: (), .opaque: (), .comptime: () } int ii, fun ii: struct { .signed: Bool, .bits: U16 } -> Bool. if if if if if ii.bits == 8. true else ii.bits == 16. true else ii.bits == 32. true else ii.bits == 64. Frac >= 1 else false. Frac <= (if ii.signed. /op/convert I256 (ii.bits - 2) else /op/convert I256 (ii.bits - 1)) else false, true], [/op/pat_wildcard, false, false]] Bool]
```

Quarter pi ($\pi / 4$) in fixed-point format `Fixed S Frac`.

### `ln2`

```tess
ln2 : fun S: Type, erase Frac: Nat -> Fixed S Frac
    with [/op/match (/op/type_info S) [[/op/variant union [Attr tag .auto] { .unit: (), .bool: (), .never: (), .int: struct { .signed: Bool, .bits: U16 }, .float: struct { .bits: U16 }, .struct: struct { .fields: Pack, .is_tuple: Bool, .is_bitpacked: Bool }, .union: struct { .variants: Pack, .is_tagged: Bool }, .enum: struct { .variants: Pack, .backing: Type }, .newtype: struct { .name: ptr 'Constant slice U8, .underlying: Type }, .array: struct { .len: U64, .elem: Type }, .vec: struct { .len: U64, .elem: Type }, .slice: struct { .elem: Type }, .buffer: struct { .elem: Type }, .ptr: struct { .region: Region, .pointee: Type }, .opt: struct { .elem: Type }, .fun: (), .opaque: (), .comptime: () } int ii, fun ii: struct { .signed: Bool, .bits: U16 } -> Bool. if if if if if ii.bits == 8. true else ii.bits == 16. true else ii.bits == 32. true else ii.bits == 64. Frac >= 1 else false. Frac <= (if ii.signed. /op/convert I256 (ii.bits - 2) else /op/convert I256 (ii.bits - 1)) else false, true], [/op/pat_wildcard, false, false]] Bool]
```

Natural logarithm of 2 ($\ln 2$) in fixed-point format `Fixed S Frac`.

### `pi`

```tess
pi : fun S: Type, erase Frac: Nat -> Fixed S Frac
    with [/op/match (/op/type_info S) [[/op/variant union [Attr tag .auto] { .unit: (), .bool: (), .never: (), .int: struct { .signed: Bool, .bits: U16 }, .float: struct { .bits: U16 }, .struct: struct { .fields: Pack, .is_tuple: Bool, .is_bitpacked: Bool }, .union: struct { .variants: Pack, .is_tagged: Bool }, .enum: struct { .variants: Pack, .backing: Type }, .newtype: struct { .name: ptr 'Constant slice U8, .underlying: Type }, .array: struct { .len: U64, .elem: Type }, .vec: struct { .len: U64, .elem: Type }, .slice: struct { .elem: Type }, .buffer: struct { .elem: Type }, .ptr: struct { .region: Region, .pointee: Type }, .opt: struct { .elem: Type }, .fun: (), .opaque: (), .comptime: () } int ii, fun ii: struct { .signed: Bool, .bits: U16 } -> Bool. if if if if if ii.bits == 8. true else ii.bits == 16. true else ii.bits == 32. true else ii.bits == 64. Frac >= 1 else false. Frac <= (if ii.signed. /op/convert I256 (ii.bits - 2) else /op/convert I256 (ii.bits - 1)) else false, true], [/op/pat_wildcard, false, false]] Bool]
```

Archimedes' constant $\pi$ in fixed-point format `Fixed S Frac`.

### `sqrt2`

```tess
sqrt2 : fun S: Type, erase Frac: Nat -> Fixed S Frac
    with [/op/match (/op/type_info S) [[/op/variant union [Attr tag .auto] { .unit: (), .bool: (), .never: (), .int: struct { .signed: Bool, .bits: U16 }, .float: struct { .bits: U16 }, .struct: struct { .fields: Pack, .is_tuple: Bool, .is_bitpacked: Bool }, .union: struct { .variants: Pack, .is_tagged: Bool }, .enum: struct { .variants: Pack, .backing: Type }, .newtype: struct { .name: ptr 'Constant slice U8, .underlying: Type }, .array: struct { .len: U64, .elem: Type }, .vec: struct { .len: U64, .elem: Type }, .slice: struct { .elem: Type }, .buffer: struct { .elem: Type }, .ptr: struct { .region: Region, .pointee: Type }, .opt: struct { .elem: Type }, .fun: (), .opaque: (), .comptime: () } int ii, fun ii: struct { .signed: Bool, .bits: U16 } -> Bool. if if if if if ii.bits == 8. true else ii.bits == 16. true else ii.bits == 32. true else ii.bits == 64. Frac >= 1 else false. Frac <= (if ii.signed. /op/convert I256 (ii.bits - 2) else /op/convert I256 (ii.bits - 1)) else false, true], [/op/pat_wildcard, false, false]] Bool]
```

Square root of 2 ($\sqrt{2}$) in fixed-point format `Fixed S Frac`.

### `tau`

```tess
tau : fun S: Type, erase Frac: Nat -> Fixed S Frac
    with [/op/match (/op/type_info S) [[/op/variant union [Attr tag .auto] { .unit: (), .bool: (), .never: (), .int: struct { .signed: Bool, .bits: U16 }, .float: struct { .bits: U16 }, .struct: struct { .fields: Pack, .is_tuple: Bool, .is_bitpacked: Bool }, .union: struct { .variants: Pack, .is_tagged: Bool }, .enum: struct { .variants: Pack, .backing: Type }, .newtype: struct { .name: ptr 'Constant slice U8, .underlying: Type }, .array: struct { .len: U64, .elem: Type }, .vec: struct { .len: U64, .elem: Type }, .slice: struct { .elem: Type }, .buffer: struct { .elem: Type }, .ptr: struct { .region: Region, .pointee: Type }, .opt: struct { .elem: Type }, .fun: (), .opaque: (), .comptime: () } int ii, fun ii: struct { .signed: Bool, .bits: U16 } -> Bool. if if if if if ii.bits == 8. true else ii.bits == 16. true else ii.bits == 32. true else ii.bits == 64. Frac >= 1 else false. Frac <= (if ii.signed. /op/convert I256 (ii.bits - 2) else /op/convert I256 (ii.bits - 1)) else false, true], [/op/pat_wildcard, false, false]] Bool]
```

Full circle constant $\tau = 2\pi$ in fixed-point format `Fixed S Frac`.


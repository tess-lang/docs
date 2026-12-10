# Module `/math`

Standard mathematical constants, rounding, transcendentals, SIMD vector/matrix linear algebra, and integer helpers (`/math/*`).

```tess
a: /math/Vec3 = [1.0, 2.0, 3.0]
n = /math/normalize a
m = /math/Mat4.fromTranslation [1.0, 0.0, -5.0]
```

| Item | Kind | Summary |
| --- | --- | --- |
| [`DVec2`](#dvec2) | Type | Two-component double-precision floating-point vector. |
| [`DVec3`](#dvec3) | Type | Three-component double-precision floating-point vector. |
| [`DVec4`](#dvec4) | Type | Four-component double-precision floating-point vector. |
| [`IVec2`](#ivec2) | Type | Two-component signed 32-bit integer vector. |
| [`IVec3`](#ivec3) | Type | Three-component signed 32-bit integer vector. |
| [`IVec4`](#ivec4) | Type | Four-component signed 32-bit integer vector. |
| [`Mat2`](#mat2) | Type | Column-major 2x2 single-precision matrix (`cols[c]` is column `c`). |
| [`Mat3`](#mat3) | Type | Column-major 3x3 single-precision matrix (`cols[c]` is column `c`). |
| [`Mat4`](#mat4) | Type | Column-major 4x4 single-precision matrix (`cols[c]` is column `c`, Vulkan/GLSL clip-space compatible). |
| [`Quat`](#quat) | Type | Unit quaternion `(x, y, z, w)` representing a 3D rotation. |
| [`UVec2`](#uvec2) | Type | Two-component unsigned 32-bit integer vector. |
| [`UVec3`](#uvec3) | Type | Three-component unsigned 32-bit integer vector. |
| [`UVec4`](#uvec4) | Type | Four-component unsigned 32-bit integer vector. |
| [`Vec2`](#vec2) | Type | Two-component single-precision floating-point vector. |
| [`Vec3`](#vec3) | Type | Three-component single-precision floating-point vector. |
| [`Vec4`](#vec4) | Type | Four-component single-precision floating-point vector. |
| [`abs`](#abs) | Function | Absolute value of `x`. |
| [`ceil`](#ceil) | Function | Smallest integer value greater than or equal to `x`. |
| [`clamp`](#clamp) | Function | Clamp `x` to the inclusive interval `[lo, hi]`. |
| [`cos`](#cos) | Function | Cosine of `x` (radians). |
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
| [`floor`](#floor) | Function | Largest integer value less than or equal to `x`. |
| [`fma`](#fma) | Function | Fused multiply-add (`a * b + c`) with a single rounding step. |
| [`fract`](#fract) | Function | Fractional part of `x` (`x - floor(x)`). |
| [`gcd`](#gcd) | Function | Greatest common divisor of `a_in` and `b_in` via Euclid's algorithm. |
| [`isInf`](#isinf) | Function | Returns `true` if floating-point value `x` is $+\infty$ or $-\infty$. |
| [`isNan`](#isnan) | Function | Returns `true` if floating-point value `x` is NaN. |
| [`isPowerOfTwo`](#ispoweroftwo) | Function | Returns `true` if `n` is a positive power of two. |
| [`ivec2`](#ivec2-1) | Function | Construct a 2-lane `I32` vector `[x, y]`. |
| [`ivec3`](#ivec3-1) | Function | Construct a 3-lane `I32` vector `[x, y, z]`. |
| [`ivec4`](#ivec4-1) | Function | Construct a 4-lane `I32` vector `[x, y, z, w]`. |
| [`lcm`](#lcm) | Function | Least common multiple of `a` and `b` (`0` if either operand is `0`). |
| [`length`](#length) | Function | Euclidean length of an N-dimensional floating-point vector. |
| [`lengthSq`](#lengthsq) | Function | Squared Euclidean length of an N-dimensional vector. |
| [`lerp`](#lerp) | Function | Linear interpolation between `a` and `b` by factor `t` (`a + (b - a) * t`). |
| [`log`](#log) | Function | Natural logarithm $\ln(x)$. |
| [`log2`](#log2) | Function | Base-2 logarithm $\log_2(x)$. |
| [`log2Int`](#log2int) | Function | Floor base-2 logarithm of `n` (`0` for `n == 0`). |
| [`max`](#max) | Function | Returns the maximum of `a` and `b`. |
| [`maxInt`](#maxint) | Function | Maximum representable value of fixed-width integer type `T`. |
| [`min`](#min) | Function | Returns the minimum of `a` and `b`. |
| [`minInt`](#minint) | Function | Minimum representable value of fixed-width integer type `T`. |
| [`mix`](#mix) | Function | Alias for `lerp` matching GLSL/WGSL `mix`. |
| [`nextPowerOfTwo`](#nextpoweroftwo) | Function | Smallest power of two greater than or equal to `n` (`0` on `U32` overflow). |
| [`normalize`](#normalize) | Function | Zero-safe unit-length normalization of an N-dimensional floating-point vector. |
| [`normalizeFast`](#normalizefast) | Function | Fast GPU-style unit-length normalization via reciprocal square root (`rsqrt`). |
| [`pi`](#pi) | Constant | Archimedes' constant $\pi \approx 3.141592653589793\ldots$ |
| [`pow`](#pow) | Function | Exponentiation `x ^ y`. |
| [`radians`](#radians) | Function | Convert degrees to radians. |
| [`reflect`](#reflect) | Function | Reflect incident N-dimensional vector `i` about unit surface normal `n`. |
| [`refract`](#refract) | Function | Refract incident N-dimensional unit vector `i` through unit normal `n` with index ratio `eta`. |
| [`round`](#round) | Function | Round `x` to the nearest integer (halfway cases away from zero). |
| [`rsqrt`](#rsqrt) | Function | Reciprocal square root (`1 / sqrt(x)`). |
| [`sin`](#sin) | Function | Sine of `x` (radians). |
| [`smoothstep`](#smoothstep) | Function | Smooth Hermite interpolation between `0.0` and `1.0` across `[edge0, edge1]`. |
| [`splat`](#splat) | Function | Construct an N-lane vector with every lane set to `x`. |
| [`sqrt`](#sqrt) | Function | Square root of `x`. |
| [`step`](#step) | Function | Step function returning `0.0` when `x < edge`, else `1.0`. |
| [`tan`](#tan) | Function | Tangent of `x` (radians). |
| [`tau`](#tau) | Constant | Full circle constant $\tau = 2\pi \approx 6.283185307179586\ldots$ |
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

### `pi`

```tess
pi : Float
```

Archimedes' constant $\pi \approx 3.141592653589793\ldots$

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

Absolute value of `x`.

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

### `cos`

```tess
cos : fun $T: Type, x: T -> T
```

Cosine of `x` (radians).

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

### `floor`

```tess
floor : fun $T: Type, x: T -> T
```

Largest integer value less than or equal to `x`.

### `fma`

```tess
fma : fun $T: Type, a: T, b: T, c: T -> T
```

Fused multiply-add (`a * b + c`) with a single rounding step.

### `fract`

```tess
fract : fun $T: Type, x: T -> T
```

Fractional part of `x` (`x - floor(x)`).

### `gcd`

```tess
gcd : fun a_in: U32, b_in: U32 -> U32
```

Greatest common divisor of `a_in` and `b_in` via Euclid's algorithm.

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

### `isPowerOfTwo`

```tess
isPowerOfTwo : fun $T: Type, n: T -> Bool
```

Returns `true` if `n` is a positive power of two.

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
max : fun $T: Type, T, T -> T
```

Returns the maximum of `a` and `b`.

### `maxInt`

```tess
maxInt : fun T: Type -> T
```

Maximum representable value of fixed-width integer type `T`.

### `min`

```tess
min : fun $T: Type, T, T -> T
```

Returns the minimum of `a` and `b`.

### `minInt`

```tess
minInt : fun T: Type -> T
```

Minimum representable value of fixed-width integer type `T`.

### `mix`

```tess
mix : fun $T: Type, a: T, b: T, t: T -> T
```

Alias for `lerp` matching GLSL/WGSL `mix`.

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

### `round`

```tess
round : fun $T: Type, x: T -> T
```

Round `x` to the nearest integer (halfway cases away from zero).

### `rsqrt`

```tess
rsqrt : fun $T: Type, x: T -> T
```

Reciprocal square root (`1 / sqrt(x)`).

### `sin`

```tess
sin : fun $T: Type, x: T -> T
```

Sine of `x` (radians).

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


# Module `/gpu`

GPU shader barriers, texture sampling, and thin aliases to generic `/math/*` vector operations.

Generic vector types, constructors, and linear algebra (`Vec2`–`Vec4`, `Mat2`–`Mat4`, `Quat`,
`dot`, `length`, `normalize`, `normalizeFast`, `cross`, `mix`, `lerp`, `reflect`, `refract`)
live in `/math/*`.

| Item | Kind | Summary |
| --- | --- | --- |
| [`BindingDesc`](#bindingdesc) | Type | Reflected metadata for one descriptor set/binding global. |
| [`BindingKind`](#bindingkind) | Type | Descriptor binding classification reflected from a SPIR-V shader. |
| [`DeviceBuf`](#devicebuf) | Type | Typed 64-bit GPU device pointer to an unsized storage/vertex/instance buffer of `T`. |
| [`DevicePtr`](#deviceptr) | Type | Typed 64-bit GPU device pointer to a single value `T` (`PhysicalStorageBuffer64` on `.spirv64`). |
| [`Image2D`](#image2d) | Type | Opaque 2D GPU sampled-image descriptor handle. |
| [`PushConstantDesc`](#pushconstantdesc) | Type | Reflected metadata for a shader push-constant block (`'PushConstant`). |
| [`Sampler`](#sampler) | Type | Opaque GPU texture sampler descriptor handle. |
| [`Shader`](#shader) | Type | Comptime-typed inline shader descriptor wrapping a runtime `ShaderBlob`. |
| [`ShaderBlob`](#shaderblob) | Type | Runtime-erased compiled SPIR-V shader binary and structured reflection payload. |
| [`ShaderStage`](#shaderstage) | Type | GPU pipeline stage of a shader entry point. |
| [`ShaderTarget`](#shadertarget) | Type | SPIR-V compilation target selected for an inline `shader` unit. |
| [`StageDesc`](#stagedesc) | Type | Reflected metadata for one shader entry point. |
| [`cross`](#cross) | Function | 3D vector cross product. |
| [`dot`](#dot) | Function | Generic N-dimensional vector dot product. |
| [`dot2`](#dot2) | Function | 2D vector dot product. |
| [`dot3`](#dot3) | Function | 3D vector dot product. |
| [`dot4`](#dot4) | Function | 4D vector dot product. |
| [`exp`](#exp) | Function | Polymorphic scalar or vector natural exponential (`e^x`). |
| [`exp2`](#exp2) | Function | Polymorphic scalar or vector base-2 exponential (`2^x`). |
| [`fract`](#fract) | Function | Fractional part of `x` (`x - floor(x)`). |
| [`ivec2`](#ivec2) | Function | Construct a 2-lane `I32` vector `[x, y]`. |
| [`ivec3`](#ivec3) | Function | Construct a 3-lane `I32` vector `[x, y, z]`. |
| [`ivec4`](#ivec4) | Function | Construct a 4-lane `I32` vector `[x, y, z, w]`. |
| [`length`](#length) | Function | Generic N-dimensional vector Euclidean length. |
| [`length2`](#length2) | Function | Euclidean length of a 2D vector. |
| [`length3`](#length3) | Function | Euclidean length of a 3D vector. |
| [`length4`](#length4) | Function | Euclidean length of a 4D vector. |
| [`log`](#log) | Function | Polymorphic scalar or vector natural logarithm (`ln(x)`). |
| [`log2`](#log2) | Function | Polymorphic scalar or vector base-2 logarithm (`log2(x)`). |
| [`mix`](#mix) | Function | Linear interpolation between `a` and `b` by factor `t`. |
| [`mix3`](#mix3) | Function | Component-wise linear interpolation between 3D vectors `a` and `b` by `t`. |
| [`normalize`](#normalize) | Function | Fast GPU unit-length normalization via reciprocal square root. |
| [`normalize2`](#normalize2) | Function | Unit-length normalized 2D vector via reciprocal square root. |
| [`normalize3`](#normalize3) | Function | Unit-length normalized 3D vector via reciprocal square root. |
| [`normalize4`](#normalize4) | Function | Unit-length normalized 4D vector via reciprocal square root. |
| [`pow`](#pow) | Function | Floating-point exponentiation `x^y`. |
| [`reflect`](#reflect) | Function | Reflect incident vector `i` about unit surface normal `n`. |
| [`reflect3`](#reflect3) | Function | Reflect incident 3D vector `i` about unit surface normal `n`. |
| [`refract`](#refract) | Function | Refract incident unit vector `i` through unit normal `n` with index ratio `eta`. |
| [`refract3`](#refract3) | Function | Refract incident 3D unit vector `i` through surface normal `n` with index ratio `eta`. |
| [`rsqrt`](#rsqrt) | Function | Polymorphic scalar or vector reciprocal square root (`1 / sqrt(x)`). |
| [`sample2d`](#sample2d) | Function | Sample a 2D texture `img` using sampler `samp` at normalized coordinates `uv`. |
| [`smoothstep`](#smoothstep) | Function | Smooth Hermite interpolation between `0.0` and `1.0` across `[edge0, edge1]`. |
| [`sqrt`](#sqrt) | Function | Polymorphic scalar or vector square root. |
| [`step`](#step) | Function | Step function returning `0.0` if `x < edge` else `1.0`. |
| [`storageBarrier`](#storagebarrier) | Function | Compute storage-buffer memory visibility barrier. |
| [`uvec2`](#uvec2) | Function | Construct a 2-lane `U32` vector `[x, y]`. |
| [`uvec3`](#uvec3) | Function | Construct a 3-lane `U32` vector `[x, y, z]`. |
| [`uvec4`](#uvec4) | Function | Construct a 4-lane `U32` vector `[x, y, z, w]`. |
| [`vec2`](#vec2) | Function | Construct a 2-lane `F32` vector `[x, y]`. |
| [`vec3`](#vec3) | Function | Construct a 3-lane `F32` vector `[x, y, z]`. |
| [`vec4`](#vec4) | Function | Construct a 4-lane `F32` vector `[x, y, z, w]`. |
| [`workgroupBarrier`](#workgroupbarrier) | Function | Compute workgroup execution and shared-memory synchronization barrier. |

## Types

### `BindingDesc`

```tess
BindingDesc = BindingDesc
```

Reflected metadata for one descriptor set/binding global.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.name` | `ptr 'Constant slice U8` | Shader global identifier name. |
| `.set` | `U32` | Descriptor set index. |
| `.binding` | `U32` | Descriptor binding index within `set`. |
| `.kind` | `BindingKind` | Classified descriptor resource kind. |
| `.runtime_array` | `Bool` | `true` when backed by an unsized runtime array (`buffer T`). |
| `.non_writable` | `Bool` | `true` when the shader never writes through this storage binding. |
| `.type_name` | `ptr 'Constant slice U8` | Canonical Tess/SPIR-V type name of the bound resource. |
| `.size_bytes` | `U64` | Byte size of the bound block type (0 for opaque handles or runtime arrays). |
| `.align_bytes` | `U64` | Byte alignment of the bound block type. |
| `.layout_hash` | `U64` | Layout hash matching `/refl/layoutHash` for shared CPU/GPU struct validation. |

### `BindingKind`

```tess
BindingKind = BindingKind
```

Descriptor binding classification reflected from a SPIR-V shader.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.uniform_buffer` | `0` | Uniform buffer (`'Uniform`). |
| `.storage_buffer` | `1` | Storage buffer (`'Storage`). |
| `.sampled_image` | `2` | Single sampled 2D image (`'UniformConstant` `Image2D`). |
| `.sampler` | `3` | Single texture sampler (`'UniformConstant` `Sampler`). |
| `.sampled_image_array` | `4` | Unsized bindless sampled image array (`'UniformConstant` `buffer Image2D`). |
| `.sampler_array` | `5` | Unsized bindless sampler array (`'UniformConstant` `buffer Sampler`). |
| `.uniform_constant` | `6` | Generic uniform constant descriptor. |
| `.uniform_constant_array` | `7` | Generic unsized uniform constant array descriptor. |

### `DeviceBuf`

```tess
DeviceBuf : fun T: Type -> Type
```

Typed 64-bit GPU device pointer to an unsized storage/vertex/instance buffer of `T`.

### `DevicePtr`

```tess
DevicePtr : fun T: Type -> Type
```

Typed 64-bit GPU device pointer to a single value `T` (`PhysicalStorageBuffer64` on `.spirv64`).

### `Image2D`

```tess
Image2D = Image2D
```

Opaque 2D GPU sampled-image descriptor handle.

### `PushConstantDesc`

```tess
PushConstantDesc = PushConstantDesc
```

Reflected metadata for a shader push-constant block (`'PushConstant`).

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.name` | `ptr 'Constant slice U8` | Shader global identifier name. |
| `.type_name` | `ptr 'Constant slice U8` | Canonical type name of the push-constant struct. |
| `.offset` | `U32` | Byte offset of the push-constant block (always 0). |
| `.size_bytes` | `U32` | Total size in bytes of the push-constant block. |
| `.align_bytes` | `U32` | Byte alignment of the push-constant block. |
| `.layout_hash` | `U64` | Layout hash matching `/refl/layoutHash` on the shared CPU struct type. |

### `Sampler`

```tess
Sampler = Sampler
```

Opaque GPU texture sampler descriptor handle.

### `Shader`

```tess
Shader : fun
    PC: Type
    erase BindingTypeFn: (fun erase Nat, erase Nat -> Type)
    erase HasBindingFn: (fun erase Nat, erase Nat -> Bool)
    erase HasStageFn: (fun erase ShaderStage -> Bool)
-> Type
```

Comptime-typed inline shader descriptor wrapping a runtime `ShaderBlob`.

Carries compile-time reflection (`PushConstant`, `bindingType`, `hasBinding`, `hasStage`) and
coerces implicitly to `ShaderBlob` (erasing compile-time metadata with zero runtime cost).

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.blob` | `ShaderBlob` | Runtime-erased SPIR-V binary and structured reflection payload. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `PushConstant` | `@0.0` |  |
| `bindingType` | `@0.1` |  |
| `hasBinding` | `fun erase Nat, erase Nat -> Bool` | Compile-time predicate returning `true` when a binding exists at `(set, bind)`. |
| `hasStage` | `fun erase ShaderStage -> Bool` | Compile-time predicate returning `true` when the shader defines an entry point for `stage`. |

### `ShaderBlob`

```tess
ShaderBlob = ShaderBlob
```

Runtime-erased compiled SPIR-V shader binary and structured reflection payload.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.name` | `ptr 'Constant slice U8` | Shader identifier name (enclosing binding name or `"<shader>"`). |
| `.target` | `ShaderTarget` | Target architecture compiled for this shader (`.spirv32` or `.spirv64`). |
| `.spirv` | `ptr 'Constant slice U32` | 4-byte-aligned compiled SPIR-V 1.6 words ready for Vulkan or WebGPU translation. |
| `.stages` | `ptr 'Constant slice StageDesc` | Entry-point stage descriptors declared by this shader. |
| `.bindings` | `ptr 'Constant slice BindingDesc` | Descriptor set/binding declarations reflected from this shader. |
| `.push_constant` | `opt PushConstantDesc` | Optional push-constant block metadata, or `null` when no push constants are declared. |
| `.manifest_json` | `ptr 'Constant slice U8` | Compact `.tess-spv.json` reflection manifest matching `spirv`. |
| `.spv_hash` | `U64` | Deterministic 64-bit Wyhash over the shader interface and layout hashes. |

### `ShaderStage`

```tess
ShaderStage = ShaderStage
```

GPU pipeline stage of a shader entry point.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.vertex` | `0` | Vertex shader entry point (`/attr/stage .vertex`). |
| `.fragment` | `1` | Fragment shader entry point (`/attr/stage .fragment`). |
| `.compute` | `2` | Compute shader entry point (`/attr/stage .compute`). |

### `ShaderTarget`

```tess
ShaderTarget = ShaderTarget
```

SPIR-V compilation target selected for an inline `shader` unit.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.spirv32` | `0` | 32-bit Logical SPIR-V 1.6 (Vulkan + WebGPU compatible default). |
| `.spirv64` | `1` | 64-bit PhysicalStorageBuffer64 SPIR-V 1.6 (bindless `'Device` pointer support). |

### `StageDesc`

```tess
StageDesc = StageDesc
```

Reflected metadata for one shader entry point.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.name` | `ptr 'Constant slice U8` | Exported entry-point symbol name. |
| `.stage` | `ShaderStage` | Pipeline stage of the entry point. |
| `.workgroup_size` | `array 3 U32` | Compute workgroup dimensions `(X, Y, Z)` (defaults to `[1, 1, 1]` for non-compute stages). |

## Functions

### `cross`

```tess
cross : fun $T: Type, a: vec 3 T, b: vec 3 T -> vec 3 T
```

3D vector cross product.

### `dot`

```tess
dot : fun $N: Nat, $T: Type, a: vec N T, b: vec N T -> T with [N > 0]
```

Generic N-dimensional vector dot product.

### `dot2`

```tess
dot2 : fun a: Vec2, b: Vec2 -> F32
```

2D vector dot product.

### `dot3`

```tess
dot3 : fun a: Vec3, b: Vec3 -> F32
```

3D vector dot product.

### `dot4`

```tess
dot4 : fun a: Vec4, b: Vec4 -> F32
```

4D vector dot product.

### `exp`

```tess
exp : fun $T: Type, x: T -> T
```

Polymorphic scalar or vector natural exponential (`e^x`).

### `exp2`

```tess
exp2 : fun $T: Type, x: T -> T
```

Polymorphic scalar or vector base-2 exponential (`2^x`).

### `fract`

```tess
fract : fun $T: Type, x: T -> T
```

Fractional part of `x` (`x - floor(x)`).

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

### `length`

```tess
length : fun $N: Nat, $T: Type, v: vec N T -> T with [N > 0]
```

Generic N-dimensional vector Euclidean length.

### `length2`

```tess
length2 : fun v: Vec2 -> F32
```

Euclidean length of a 2D vector.

### `length3`

```tess
length3 : fun v: Vec3 -> F32
```

Euclidean length of a 3D vector.

### `length4`

```tess
length4 : fun v: Vec4 -> F32
```

Euclidean length of a 4D vector.

### `log`

```tess
log : fun $T: Type, x: T -> T
```

Polymorphic scalar or vector natural logarithm (`ln(x)`).

### `log2`

```tess
log2 : fun $T: Type, x: T -> T
```

Polymorphic scalar or vector base-2 logarithm (`log2(x)`).

### `mix`

```tess
mix : fun $T: Type, a: T, b: T, t: T -> T
```

Linear interpolation between `a` and `b` by factor `t`.

### `mix3`

```tess
mix3 : fun a: Vec3, b: Vec3, t: F32 -> Vec3
```

Component-wise linear interpolation between 3D vectors `a` and `b` by `t`.

### `normalize`

```tess
normalize : fun $N: Nat, $T: Type, v: vec N T -> vec N T with [N > 0]
```

Fast GPU unit-length normalization via reciprocal square root.

### `normalize2`

```tess
normalize2 : fun v: Vec2 -> Vec2
```

Unit-length normalized 2D vector via reciprocal square root.

### `normalize3`

```tess
normalize3 : fun v: Vec3 -> Vec3
```

Unit-length normalized 3D vector via reciprocal square root.

### `normalize4`

```tess
normalize4 : fun v: Vec4 -> Vec4
```

Unit-length normalized 4D vector via reciprocal square root.

### `pow`

```tess
pow : fun $T: Type, x: T, y: T -> T
```

Floating-point exponentiation `x^y`.

### `reflect`

```tess
reflect : fun $N: Nat, $T: Type, i: vec N T, n: vec N T -> vec N T with [N > 0]
```

Reflect incident vector `i` about unit surface normal `n`.

### `reflect3`

```tess
reflect3 : fun i: Vec3, n: Vec3 -> Vec3
```

Reflect incident 3D vector `i` about unit surface normal `n`.

### `refract`

```tess
refract : fun $N: Nat, $T: Type, i: vec N T, n: vec N T, eta: T -> vec N T
    with [N > 0]
```

Refract incident unit vector `i` through unit normal `n` with index ratio `eta`.

### `refract3`

```tess
refract3 : fun i: Vec3, n: Vec3, eta: F32 -> Vec3
```

Refract incident 3D unit vector `i` through surface normal `n` with index ratio `eta`.

### `rsqrt`

```tess
rsqrt : fun $T: Type, x: T -> T
```

Polymorphic scalar or vector reciprocal square root (`1 / sqrt(x)`).

### `sample2d`

```tess
sample2d : fun img: Image2D, samp: Sampler, uv: Vec2 -> Vec4
```

Sample a 2D texture `img` using sampler `samp` at normalized coordinates `uv`.

### `smoothstep`

```tess
smoothstep : fun $T: Type, edge0: T, edge1: T, x: T -> T
```

Smooth Hermite interpolation between `0.0` and `1.0` across `[edge0, edge1]`.

### `sqrt`

```tess
sqrt : fun $T: Type, x: T -> T
```

Polymorphic scalar or vector square root.

### `step`

```tess
step : fun $T: Type, edge: T, x: T -> T
```

Step function returning `0.0` if `x < edge` else `1.0`.

### `storageBarrier`

```tess
storageBarrier : fun () -> ()
```

Compute storage-buffer memory visibility barrier.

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

### `workgroupBarrier`

```tess
workgroupBarrier : fun () -> ()
```

Compute workgroup execution and shared-memory synchronization barrier.


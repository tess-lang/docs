# Module `/gpu`

GPU shader barriers, texture sampling, device pointers, and inline shader reflection (`/gpu/*`).

Generic vector types, constructors, and linear algebra (`Vec2`–`Vec4`, `vec2`–`uvec4`,
`Mat2`–`Mat4`, `Quat`, `dot`, `length`, `normalize`, `normalizeFast`, `cross`, `mix`, `lerp`,
`step`, `smoothstep`, `reflect`, `refract`) live in `/math/*`.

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
| [`StorageImage2D`](#storageimage2d) | Type | Opaque 2D GPU storage-image descriptor handle (read/write in compute shaders). |
| [`atomicAdd`](#atomicadd) | Constant | Atomically add `val` to a 32-bit integer at `p` (`'Device`, `'Storage`, or `'Workgroup`), returning the previous value. |
| [`atomicCAS`](#atomiccas) | Constant | Atomically compare `*p` with `expected`, replace with `desired` if equal, and return the previous value. |
| [`atomicExchange`](#atomicexchange) | Constant | Atomically replace `*p` with `val` (`U32` or `I32`), returning the previous value. |
| [`atomicMax`](#atomicmax) | Constant | Atomically replace `*p` with `max(*p, val)` (`U32` or `I32`), returning the previous value. |
| [`atomicMin`](#atomicmin) | Constant | Atomically replace `*p` with `min(*p, val)` (`U32` or `I32`), returning the previous value. |
| [`imageLoad`](#imageload) | Function | Read a texel from a 2D storage image `img` at unsigned integer pixel coordinates `coord`. |
| [`imageStore`](#imagestore) | Function | Write `value` into a 2D storage image `img` at unsigned integer pixel coordinates `coord`. |
| [`sample2d`](#sample2d) | Function | Sample a 2D texture `img` using sampler `samp` at normalized coordinates `uv`. |
| [`sample2dLod`](#sample2dlod) | Function | Sample a 2D texture `img` using sampler `samp` at normalized coordinates `uv` and explicit mip level `lod`. |
| [`storageBarrier`](#storagebarrier) | Function | Compute storage-buffer memory visibility barrier. |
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
| `.name` | `str 'Constant` | Shader global identifier name. |
| `.set` | `U32` | Descriptor set index. |
| `.binding` | `U32` | Descriptor binding index within `set`. |
| `.kind` | `BindingKind` | Classified descriptor resource kind. |
| `.runtime_array` | `Bool` | `true` when backed by an unsized runtime array (`buffer T`). |
| `.non_writable` | `Bool` | `true` when the shader never writes through this storage binding. |
| `.type_name` | `str 'Constant` | Canonical Tess/SPIR-V type name of the bound resource. |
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
| `.storage_image` | `8` | Single 2D storage image (`'UniformConstant` `StorageImage2D`). |
| `.storage_image_array` | `9` | Unsized bindless 2D storage image array (`'UniformConstant` `buffer StorageImage2D`). |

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
| `.name` | `str 'Constant` | Shader global identifier name. |
| `.type_name` | `str 'Constant` | Canonical type name of the push-constant struct. |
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
| `.name` | `str 'Constant` | Shader identifier name (enclosing binding name or `"<shader>"`). |
| `.target` | `ShaderTarget` | Target architecture compiled for this shader (`.spirv32` or `.spirv64`). |
| `.spirv` | `ptr 'Constant slice U32` | 4-byte-aligned compiled SPIR-V 1.6 words ready for Vulkan or WebGPU translation. |
| `.stages` | `ptr 'Constant slice StageDesc` | Entry-point stage descriptors declared by this shader. |
| `.bindings` | `ptr 'Constant slice BindingDesc` | Descriptor set/binding declarations reflected from this shader. |
| `.push_constant` | `opt PushConstantDesc` | Optional push-constant block metadata, or `null` when no push constants are declared. |
| `.manifest_json` | `str 'Constant` | Compact `.tess-spv.json` reflection manifest matching `spirv`. |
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
| `.name` | `str 'Constant` | Exported entry-point symbol name. |
| `.stage` | `ShaderStage` | Pipeline stage of the entry point. |
| `.workgroup_size` | `array 3 U32` | Compute workgroup dimensions `(X, Y, Z)` (defaults to `[1, 1, 1]` for non-compute stages). |

### `StorageImage2D`

```tess
StorageImage2D = StorageImage2D
```

Opaque 2D GPU storage-image descriptor handle (read/write in compute shaders).

## Constants

### `atomicAdd`

```tess
atomicAdd : Any
```

Atomically add `val` to a 32-bit integer at `p` (`'Device`, `'Storage`, or `'Workgroup`), returning the previous value.

### `atomicCAS`

```tess
atomicCAS : Any
```

Atomically compare `*p` with `expected`, replace with `desired` if equal, and return the previous value.

### `atomicExchange`

```tess
atomicExchange : Any
```

Atomically replace `*p` with `val` (`U32` or `I32`), returning the previous value.

### `atomicMax`

```tess
atomicMax : Any
```

Atomically replace `*p` with `max(*p, val)` (`U32` or `I32`), returning the previous value.

### `atomicMin`

```tess
atomicMin : Any
```

Atomically replace `*p` with `min(*p, val)` (`U32` or `I32`), returning the previous value.

## Functions

### `imageLoad`

```tess
imageLoad : fun img: StorageImage2D, coord: vec 2 U32 -> vec 4 F32
```

Read a texel from a 2D storage image `img` at unsigned integer pixel coordinates `coord`.

### `imageStore`

```tess
imageStore : fun img: StorageImage2D, coord: vec 2 U32, value: vec 4 F32 -> ()
```

Write `value` into a 2D storage image `img` at unsigned integer pixel coordinates `coord`.

### `sample2d`

```tess
sample2d : fun img: Image2D, samp: Sampler, uv: vec 2 F32 -> vec 4 F32
```

Sample a 2D texture `img` using sampler `samp` at normalized coordinates `uv`.

### `sample2dLod`

```tess
sample2dLod : fun
    img: Image2D
    samp: Sampler
    uv: vec 2 F32
    lod: F32
-> vec 4 F32
```

Sample a 2D texture `img` using sampler `samp` at normalized coordinates `uv` and explicit mip level `lod`.

### `storageBarrier`

```tess
storageBarrier : fun -> ()
```

Compute storage-buffer memory visibility barrier.

### `workgroupBarrier`

```tess
workgroupBarrier : fun -> ()
```

Compute workgroup execution and shared-memory synchronization barrier.


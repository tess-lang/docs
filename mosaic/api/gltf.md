# Module `/mosaic/gltf`

Mosaic Layer 3 glTF 2.0 facade (`/mosaic/gltf`) built directly on Layer 2 `/grout/gltf`.

Re-exports portable glTF 2.0 / GLB parsing, accessor decoding, geometry processing, scene/skin/
animation evaluation, writing, and `"grout.gltf"`, and provides:
- `MosaicGltf` — RAII desktop wrapper owning a heap-pinned `GltfStore 'C` (for `PluginHost.attachGltfs`)
- Vulkan 1.3 BDA + Bindless data management & renderer (`GpuVertex`, `GpuSkinVertex`, `GpuMaterial`,
  `GpuSceneUniform`, `GpuDrawCall`, `GltfPushConstants`, `GpuModel`, `GltfAnimator`, `OrbitCamera`,
  `GltfRenderer`, `mosaic_gltf_shader`, `stage_grid_shader`).

| Item | Kind | Summary |
| --- | --- | --- |
| [`AccessorType`](#accessortype) | Type |  |
| [`AlphaMode`](#alphamode) | Type |  |
| [`AnimPath`](#animpath) | Type |  |
| [`AttributeSemantic`](#attributesemantic) | Type |  |
| [`CameraKind`](#camerakind) | Type |  |
| [`ComponentType`](#componenttype) | Type |  |
| [`GltfAabb`](#gltfaabb) | Type |  |
| [`GltfAnimator`](#gltfanimator) | Type | Per-instance skeletal animation and pose state sharing an immutable `GpuModel`. |
| [`GltfBuilder`](#gltfbuilder) | Type |  |
| [`GltfDocument`](#gltfdocument) | Type |  |
| [`GltfGpuStats`](#gltfgpustats) | Type | Live BDA memory and draw telemetry snapshot for UI inspectors and tests. |
| [`GltfId`](#gltfid) | Type |  |
| [`GltfMeshData`](#gltfmeshdata) | Type |  |
| [`GltfPose`](#gltfpose) | Type |  |
| [`GltfPushConstants`](#gltfpushconstants) | Type | 64-byte Vulkan 1.3 push constant root binding all BDA buffers for one rendered `GpuModel`. |
| [`GltfRenderer`](#gltfrenderer) | Type | Vulkan 1.3 BDA + Bindless 3D glTF renderer with per-frame persistently mapped rings and `D32_SFLOAT` depth target. |
| [`GltfSkinPalette`](#gltfskinpalette) | Type |  |
| [`GltfStore`](#gltfstore) | Type |  |
| [`GltfVertex`](#gltfvertex) | Type |  |
| [`GpuDrawCall`](#gpudrawcall) | Type | 176-byte per-draw record stored in a persistently mapped per-frame BDA `SliceRingBuffer`. |
| [`GpuMaterial`](#gpumaterial) | Type | 96-byte static `DEVICE_LOCAL` BDA PBR metallic-roughness material stored in `GpuModel.materials`. |
| [`GpuModel`](#gpumodel) | Type | Immutable GPU-resident glTF 2.0 model owning `DEVICE_LOCAL` BDA mega-buffers and bindless textures. |
| [`GpuPrimitiveRange`](#gpuprimitiverange) | Type | Metadata locating one uploaded mesh primitive inside a `GpuModel`'s unified BDA mega-buffers. |
| [`GpuSceneUniform`](#gpusceneuniform) | Type | 144-byte per-frame scene camera & lighting uniform stored in a persistently mapped BDA `RingBuffer`. |
| [`GpuSkinVertex`](#gpuskinvertex) | Type | 32-byte static `DEVICE_LOCAL` BDA skinning influence record stored in `GpuModel.skin_vertices`. |
| [`GpuVertex`](#gpuvertex) | Type | 64-byte static `DEVICE_LOCAL` BDA vertex stored in `GpuModel.vertices`. |
| [`GridPushConstants`](#gridpushconstants) | Type | 32-byte push constant root for the procedural ground stage grid shader. |
| [`GroutGltf`](#groutgltf) | Effect |  |
| [`Interpolation`](#interpolation) | Type |  |
| [`Material`](#material) | Type |  |
| [`MosaicGltf`](#mosaicgltf) | Type | Scoped Layer 3 native glTF store owning a heap-pinned `/grout/gltf/GltfStore 'C`. |
| [`NodeTrs`](#nodetrs) | Type |  |
| [`OrbitCamera`](#orbitcamera) | Type | Smooth spherical orbit camera tailored for Vulkan 1.3 clip space (Y-down, Z `[0, 1]`). |
| [`PrimitiveMode`](#primitivemode) | Type |  |
| [`animationDuration`](#animationduration) | Function |  |
| [`encodeGlb`](#encodeglb) | Function |  |
| [`encodeGltfJson`](#encodegltfjson) | Function |  |
| [`evaluateSceneBounds`](#evaluatescenebounds) | Function |  |
| [`evaluateSceneTransforms`](#evaluatescenetransforms) | Function |  |
| [`evaluateSkinMatrices`](#evaluateskinmatrices) | Function |  |
| [`extractPrimitiveGeometry`](#extractprimitivegeometry) | Function |  |
| [`gltf_shader`](#gltf_shader) | Constant |  |
| [`isGlb`](#isglb) | Function |  |
| [`mat_flag_alpha_mask`](#mat_flag_alpha_mask) | Constant | Material flag bit: alpha cutout (`alpha_mode == .mask`). |
| [`mat_flag_base_tex`](#mat_flag_base_tex) | Constant | Material flag bit: material has a valid `base_color_tex`. |
| [`mat_flag_double_sided`](#mat_flag_double_sided) | Constant | Material flag bit: `double_sided`. |
| [`mat_flag_emissive_tex`](#mat_flag_emissive_tex) | Constant | Material flag bit: material has a valid `emissive_tex`. |
| [`mat_flag_mr_tex`](#mat_flag_mr_tex) | Constant | Material flag bit: material has a valid `mr_tex` (G=roughness, B=metallic). |
| [`mat_flag_normal_tex`](#mat_flag_normal_tex) | Constant | Material flag bit: material has a valid tangent-space `normal_tex`. |
| [`mat_flag_occlusion_tex`](#mat_flag_occlusion_tex) | Constant | Material flag bit: material has a valid `occlusion_tex` (R=AO). |
| [`mat_flag_unlit`](#mat_flag_unlit) | Constant | Material flag bit: `KHR_materials_unlit`. |
| [`max_gltf_docs`](#max_gltf_docs) | Constant |  |
| [`mosaic_gltf_shader`](#mosaic_gltf_shader) | Constant | Inline `.spirv64` BDA + bindless PBR metallic-roughness shader with hardware GPU skeletal skinning. |
| [`parseAuto`](#parseauto) | Function |  |
| [`parseGlb`](#parseglb) | Function |  |
| [`parseGltf`](#parsegltf) | Function |  |
| [`parseGltfWithResolver`](#parsegltfwithresolver) | Function |  |
| [`renderer`](#renderer) | Constant |  |
| [`runWithGltfStore`](#runwithgltfstore) | Function |  |
| [`sampleAnimation`](#sampleanimation) | Function |  |
| [`stage_grid_shader`](#stage_grid_shader) | Constant | Procedural anti-aliased ground stage grid inline `.spirv64` shader for 3D model viewers. |
| [`types`](#types) | Constant |  |
| [`unskinned_sentinel`](#unskinned_sentinel) | Constant | Sentinel `skin_base` value indicating an unskinned draw call (`0xFFFF_FFFF`). |

## Effects

### `GroutGltf`

```tess
GroutGltf = effect
```

**Operations**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `parseBytes` | `fun $R: Region, str R -> GltfId with [/mem/Read R]` |  |
| `unload` | `fun GltfId -> ()` |  |
| `sceneCount` | `fun GltfId -> U32` |  |
| `defaultScene` | `fun GltfId -> U32` |  |
| `nodeCount` | `fun GltfId -> U32` |  |
| `meshCount` | `fun GltfId -> U32` |  |
| `primitiveCount` | `fun GltfId, U32 -> U32` |  |
| `materialCount` | `fun GltfId -> U32` |  |
| `imageCount` | `fun GltfId -> U32` |  |
| `skinCount` | `fun GltfId -> U32` |  |
| `animationCount` | `fun GltfId -> U32` |  |
| `primitiveMaterial` | `fun GltfId, U32, U32 -> I32` |  |
| `primitiveVertexCount` | `fun GltfId, U32, U32 -> U32` |  |
| `primitiveIndexCount` | `fun GltfId, U32, U32 -> U32` |  |
| `readPrimitiveVertices` | `fun GltfId, U32, U32, $R: Region, str R -> U32 with [/mem/Write R]` |  |
| `readPrimitiveIndices` | `fun GltfId, U32, U32, $R: Region, str R -> U32 with [/mem/Write R]` |  |
| `readSceneBounds` | `fun GltfId, $R: Region, str R -> Bool with [/mem/Write R]` |  |
| `readMaterial` | `fun GltfId, U32, $R: Region, str R -> Bool with [/mem/Write R]` |  |
| `imageByteLen` | `fun GltfId, U32 -> U32` |  |
| `readImageBytes` | `fun GltfId, U32, $R: Region, str R -> U32 with [/mem/Write R]` |  |
| `animationDuration` | `fun GltfId, U32 -> F32` |  |
| `evaluatePose` | `fun GltfId, U32, I32, F32, Bool -> Bool` |  |
| `nodeMesh` | `fun GltfId, U32 -> I32` |  |
| `nodeSkin` | `fun GltfId, U32 -> I32` |  |
| `readNodeWorldMatrix` | `fun GltfId, U32, $R: Region, str R -> Bool with [/mem/Write R]` |  |
| `readSkinnedPrimitiveVertices` | `fun GltfId, U32, U32, $R: Region, str R -> U32 with [/mem/Write R]` |  |

## Types

### `AccessorType`

```tess
AccessorType = AccessorType
```

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.scalar` | `0` |  |
| `.vec2` | `1` |  |
| `.vec3` | `2` |  |
| `.vec4` | `3` |  |
| `.mat2` | `4` |  |
| `.mat3` | `5` |  |
| `.mat4` | `6` |  |

### `AlphaMode`

```tess
AlphaMode = AlphaMode
```

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.opaque` | `0` |  |
| `.mask` | `1` |  |
| `.blend` | `2` |  |

### `AnimPath`

```tess
AnimPath = AnimPath
```

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.translation` | `0` |  |
| `.rotation` | `1` |  |
| `.scale` | `2` |  |
| `.weights` | `3` |  |

### `AttributeSemantic`

```tess
AttributeSemantic = AttributeSemantic
```

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.position` | `0` |  |
| `.normal` | `1` |  |
| `.tangent` | `2` |  |
| `.texcoord_0` | `3` |  |
| `.texcoord_1` | `4` |  |
| `.color_0` | `5` |  |
| `.joints_0` | `6` |  |
| `.weights_0` | `7` |  |
| `.custom` | `8` |  |

### `CameraKind`

```tess
CameraKind = CameraKind
```

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.perspective` | `0` |  |
| `.orthographic` | `1` |  |

### `ComponentType`

```tess
ComponentType = ComponentType
```

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.i8` | `5120` |  |
| `.u8` | `5121` |  |
| `.i16` | `5122` |  |
| `.u16` | `5123` |  |
| `.u32` | `5125` |  |
| `.f32` | `5126` |  |

### `GltfAabb`

```tess
GltfAabb = newtype struct { .min: vec 3 F32 = vec 3 F32 [1e+30, 1e+30, 1e+30], .max: vec 3 F32 = vec 3 F32 [-1e+30, -1e+30, -1e+30] }
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.min` | `vec 3 F32` |  |
| `.max` | `vec 3 F32` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `@0.0 { .min: vec 3 F32 [1e+30, 1e+30, 1e+30], .max: vec 3 F32 [-1e+30, -1e+30, -1e+30] }` |  |
| `isValid` | `fun self: @1.0 -> Bool` |  |
| `expandPoint` | `fun $Rs: Region, self: ptr Rs @1.0, p: vec 3 F32 -> () with [/mem/Read Rs, /mem/Write Rs]` |  |
| `expandAabb` | `fun $Rs: Region, self: ptr Rs @1.0, other: @1.0 -> () with [/mem/Read Rs, /mem/Write Rs]` |  |
| `center` | `fun self: @1.0 -> vec 3 F32` |  |
| `extents` | `fun self: @1.0 -> vec 3 F32` |  |
| `radius` | `fun self: @1.0 -> F32` |  |
| `transform` | `fun self: @1.0, m: Mat4 -> @1.0` |  |

### `GltfAnimator`

```tess
GltfAnimator = newtype struct { .active_anim: I32 = 0, .time_sec: F32 = 0.0, .duration: F32 = 0.0, .speed: F32 = 1.0, .playing: Bool = true, .looping: Bool = true, .pose: GltfPose 'C = GltfPose 'C { .local_trs: ArrayList 'C NodeTrs { .data: null, .count: 0, .capacity: 0 }, .local_matrices: ArrayList 'C Mat4 { .data: null, .count: 0, .capacity: 0 }, .world_matrices: ArrayList 'C Mat4 { .data: null, .count: 0, .capacity: 0 }, .use_matrix: ArrayList 'C Bool { .data: null, .count: 0, .capacity: 0 }, .morph_weights: ArrayList 'C F32 { .data: null, .count: 0, .capacity: 0 }, .morph_offsets: ArrayList 'C U32 { .data: null, .count: 0, .capacity: 0 }, .morph_counts: ArrayList 'C U32 { .data: null, .count: 0, .capacity: 0 } } }
```

Per-instance skeletal animation and pose state sharing an immutable `GpuModel`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.active_anim` | `I32` | Active animation clip index (`-1` for rest bind pose). |
| `.time_sec` | `F32` | Current playback timestamp in seconds. |
| `.duration` | `F32` | Duration of the active animation clip in seconds. |
| `.speed` | `F32` | Playback speed multiplier (`1.0` default). |
| `.playing` | `Bool` | Whether playback advances automatically each frame. |
| `.looping` | `Bool` | Whether playback loops seamlessly at `duration`. |
| `.pose` | `GltfPose 'C` | Reusable evaluated CPU pose buffer. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun $Rm: Region, model: ptr Rm GpuModel, initial_anim: I32 -> GltfAnimator with [/ctrl/Err, /mem/Read Rm, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Initialize an animator bound to `model`, selecting animation `initial_anim` when available. |
| `deinit` | `fun $Rs: Region, self: ptr Rs GltfAnimator -> () with [/mem/Read Rs, /mem/Write Rs, Alloc 'C]` | Release CPU pose buffers. |
| `selectAnimation` | `fun $Rs: Region, self: ptr Rs GltfAnimator, $Rm: Region, model: ptr Rm GpuModel, anim_idx: I32 -> () with [/ctrl/Err, /mem/Read Rs, /mem/Read Rm, /mem/Write Rs, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Select animation clip `anim_idx` (`-1` for bind rest pose) and reset playback clock to `0.0`. |
| `update` | `fun $Rs: Region, self: ptr Rs GltfAnimator, $Rm: Region, model: ptr Rm GpuModel, dt: F32 -> () with [/ctrl/Err, /mem/Read Rs, /mem/Read Rm, /mem/Write Rs, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Advance animation time by `dt` seconds and evaluate `pose` world transforms. |

### `GltfBuilder`

```tess
GltfBuilder : fun R: Region -> Type
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.doc` | `GltfDocument @0.0` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun -> @1.1 with [/ctrl/Err, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `deinit` | `fun $Rs: Region, self: ptr Rs @2.1 -> () with [/mem/Read Rs, /mem/Write Rs, Alloc @2.0]` |  |
| `addBufferView` | `fun $Rs: Region, self: ptr Rs @1.1, $Rb: Region, bytes: str Rb, target: enum [Attr backing U16] { .none = 0, .array_buffer = 34962, .element_array_buffer = 34963 } = .none, byte_stride: U32 = 0 -> U32 with [/ctrl/Err, /mem/Read Rs, /mem/Read Rb, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `addFloatAccessor` | `fun $Rs: Region, self: ptr Rs @1.1, at: AccessorType, $Rf: Region, floats: ptr Rf slice F32, target: enum [Attr backing U16] { .none = 0, .array_buffer = 34962, .element_array_buffer = 34963 } = .none -> U32 with [/ctrl/Err, /mem/Read Rs, /mem/Read Rf, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `addIndexAccessor` | `fun $Rs: Region, self: ptr Rs @1.1, $Ri: Region, indices: ptr Ri slice U32 -> U32 with [/ctrl/Err, /mem/Read Rs, /mem/Read Ri, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `addMesh` | `fun $Rs: Region, self: ptr Rs @1.1, $Rn: Region, name: str Rn, $Rv: Region, verts: ptr Rv slice GltfVertex, $Ri: Region, indices: ptr Ri slice U32, material: opt U32 = null, include_uv0: Bool = true, include_joints: Bool = false -> U32 with [/ctrl/Err, /mem/Read Rs, /mem/Read Rn, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0, /mem/Read Rv, /mem/Read Ri]` |  |
| `addImageBytes` | `fun $Rs: Region, self: ptr Rs @1.1, $Rn: Region, name: str Rn, $Rm: Region, mime_type: str Rm, $Rb: Region, bytes: str Rb -> U32 with [/ctrl/Err, /mem/Read Rs, /mem/Read Rn, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0, /mem/Read Rm, /mem/Read Rb]` |  |
| `addSampler` | `fun $Rs: Region, self: ptr Rs @1.1, samp: struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .mag_filter: enum [Attr backing U16] { .unspecified = 0, .nearest = 9728, .linear = 9729, .nearest_mipmap_nearest = 9984, .linear_mipmap_nearest = 9985, .nearest_mipmap_linear = 9986, .linear_mipmap_linear = 9987 } = .unspecified, .min_filter: enum [Attr backing U16] { .unspecified = 0, .nearest = 9728, .linear = 9729, .nearest_mipmap_nearest = 9984, .linear_mipmap_nearest = 9985, .nearest_mipmap_linear = 9986, .linear_mipmap_linear = 9987 } = .unspecified, .wrap_s: enum [Attr backing U16] { .clamp_to_edge = 33071, .mirrored_repeat = 33648, .repeat = 10497 } = .repeat, .wrap_t: enum [Attr backing U16] { .clamp_to_edge = 33071, .mirrored_repeat = 33648, .repeat = 10497 } = .repeat } -> U32 with [/ctrl/Err, /mem/Read Rs, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `addTexture` | `fun $Rs: Region, self: ptr Rs @1.1, image_idx: U32, sampler_idx: opt U32 = null -> U32 with [/ctrl/Err, /mem/Read Rs, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `addMaterial` | `fun $Rs: Region, self: ptr Rs @1.1, $Rn: Region, name: str Rn, $Rm: Region, mat: ptr Rm Material -> U32 with [/ctrl/Err, /mem/Read Rs, /mem/Read Rn, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0, /mem/Read Rm]` |  |
| `addCamera` | `fun $Rs: Region, self: ptr Rs @1.1, $Rn: Region, name: str Rn, cam: struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .kind: CameraKind = .perspective, .perspective: struct { .aspect_ratio: F32 = 0.0, .yfov: F32 = 0.785398, .zfar: F32 = 0.0, .znear: F32 = 0.1 } = struct { .aspect_ratio: F32 = 0.0, .yfov: F32 = 0.785398, .zfar: F32 = 0.0, .znear: F32 = 0.1 } { .aspect_ratio: 0.0, .yfov: 0.785398, .zfar: 0.0, .znear: 0.1 }, .orthographic: struct { .xmag: F32 = 1.0, .ymag: F32 = 1.0, .zfar: F32 = 100.0, .znear: F32 = 0.1 } = struct { .xmag: F32 = 1.0, .ymag: F32 = 1.0, .zfar: F32 = 100.0, .znear: F32 = 0.1 } { .xmag: 1.0, .ymag: 1.0, .zfar: 100.0, .znear: 0.1 } } -> U32 with [/ctrl/Err, /mem/Read Rs, /mem/Read Rn, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `addNodeWithChildren` | `fun $Rs: Region, self: ptr Rs @1.1, $Rn: Region, name: str Rn, trs: NodeTrs, mesh: opt U32, camera: opt U32, skin: opt U32, $Rc: Region, children: ptr Rc slice U32 -> U32 with [/ctrl/Err, /mem/Read Rs, /mem/Read Rn, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0, /mem/Read Rc]` |  |
| `addNode` | `fun $Rs: Region, self: ptr Rs @1.1, $Rn: Region, name: str Rn, trs: NodeTrs = NodeTrs { .translation: vec 3 F32 [0.0, 0.0, 0.0], .rotation: Quat { .v: vec 4 F32 [0.0, 0.0, 0.0, 1.0] }, .scale: vec 3 F32 [1.0, 1.0, 1.0] }, mesh: opt U32 = null, camera: opt U32 = null, skin: opt U32 = null -> U32 with [/ctrl/Err, /mem/Read Rs, /mem/Read Rn, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `addScene` | `fun $Rs: Region, self: ptr Rs @1.1, $Rn: Region, name: str Rn, $Rr: Region, roots: ptr Rr slice U32 -> U32 with [/ctrl/Err, /mem/Read Rs, /mem/Read Rn, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0, /mem/Read Rr]` |  |
| `addSkin` | `fun $Rs: Region, self: ptr Rs @1.1, $Rn: Region, name: str Rn, $Rj: Region, joints: ptr Rj slice U32, ibm_accessor: opt U32 = null, skeleton: opt U32 = null -> U32 with [/ctrl/Err, /mem/Read Rs, /mem/Read Rn, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0, /mem/Read Rj]` |  |
| `addAnimation` | `fun $Rs: Region, self: ptr Rs @1.1, $Rn: Region, name: str Rn, $Rsa: Region, samplers: ptr Rsa slice struct { .input: U32 = 0, .output: U32 = 0, .interpolation: Interpolation = .linear }, $Rch: Region, channels: ptr Rch slice struct { .sampler: U32 = 0, .target_node: opt U32 = null, .target_path: AnimPath = .translation } -> U32 with [/ctrl/Err, /mem/Read Rs, /mem/Read Rn, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0, /mem/Read Rsa, /mem/Read Rch]` |  |
| `buildGlb` | `fun $Rs: Region, self: ptr Rs @1.1 -> ArrayList @1.0 U8 with [/ctrl/Err, /mem/Read Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `buildGltfJson` | `fun $Rs: Region, self: ptr Rs @1.1 -> ArrayList @1.0 U8 with [/ctrl/Err, /mem/Read Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |

### `GltfDocument`

```tess
GltfDocument : fun R: Region -> Type
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.asset_version` | `struct { .start: U32 = 0, .len: U32 = 0 }` |  |
| `.asset_generator` | `struct { .start: U32 = 0, .len: U32 = 0 }` |  |
| `.asset_copyright` | `struct { .start: U32 = 0, .len: U32 = 0 }` |  |
| `.default_scene` | `opt U32` |  |
| `.strings` | `ArrayList @0.0 U8` |  |
| `.bin_data` | `ArrayList @0.0 U8` |  |
| `.buffers` | `ArrayList @0.0 struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .uri: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .byte_length: U32 = 0, .data: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .resolved: Bool = false }` |  |
| `.buffer_views` | `ArrayList @0.0 struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .buffer: U32 = 0, .byte_offset: U32 = 0, .byte_length: U32 = 0, .byte_stride: U32 = 0, .target: enum [Attr backing U16] { .none = 0, .array_buffer = 34962, .element_array_buffer = 34963 } = .none }` |  |
| `.accessors` | `ArrayList @0.0 struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .buffer_view: opt U32 = null, .byte_offset: U32 = 0, .component_type: ComponentType = .f32, .normalized: Bool = false, .count: U32 = 0, .accessor_type: AccessorType = .scalar, .sparse: opt U32 = null, .has_min: Bool = false, .has_max: Bool = false, .min_vals: array 16 F32 = /op/repeat (array 16 F32) (array 1 F32 [/op/convert F32 0.0]) 16, .max_vals: array 16 F32 = /op/repeat (array 16 F32) (array 1 F32 [/op/convert F32 0.0]) 16 }` |  |
| `.sparse_accessors` | `ArrayList @0.0 struct { .count: U32 = 0, .indices_buffer_view: U32 = 0, .indices_byte_offset: U32 = 0, .indices_component_type: ComponentType = .u16, .values_buffer_view: U32 = 0, .values_byte_offset: U32 = 0 }` |  |
| `.samplers` | `ArrayList @0.0 struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .mag_filter: enum [Attr backing U16] { .unspecified = 0, .nearest = 9728, .linear = 9729, .nearest_mipmap_nearest = 9984, .linear_mipmap_nearest = 9985, .nearest_mipmap_linear = 9986, .linear_mipmap_linear = 9987 } = .unspecified, .min_filter: enum [Attr backing U16] { .unspecified = 0, .nearest = 9728, .linear = 9729, .nearest_mipmap_nearest = 9984, .linear_mipmap_nearest = 9985, .nearest_mipmap_linear = 9986, .linear_mipmap_linear = 9987 } = .unspecified, .wrap_s: enum [Attr backing U16] { .clamp_to_edge = 33071, .mirrored_repeat = 33648, .repeat = 10497 } = .repeat, .wrap_t: enum [Attr backing U16] { .clamp_to_edge = 33071, .mirrored_repeat = 33648, .repeat = 10497 } = .repeat }` |  |
| `.images` | `ArrayList @0.0 struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .uri: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .mime_type: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .buffer_view: opt U32 = null, .data: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .resolved: Bool = false }` |  |
| `.textures` | `ArrayList @0.0 struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .sampler: opt U32 = null, .source: opt U32 = null, .basisu_source: opt U32 = null }` |  |
| `.materials` | `ArrayList @0.0 Material` |  |
| `.meshes` | `ArrayList @0.0 struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .primitives: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .weights: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 } }` |  |
| `.primitives` | `ArrayList @0.0 struct { .attributes: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .indices: opt U32 = null, .material: opt U32 = null, .mode: PrimitiveMode = .triangles, .targets: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 } }` |  |
| `.primitive_attributes` | `ArrayList @0.0 struct { .semantic: AttributeSemantic = .custom, .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .accessor: U32 = 0 }` |  |
| `.morph_targets` | `ArrayList @0.0 struct { .attributes: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 } }` |  |
| `.morph_attributes` | `ArrayList @0.0 struct { .semantic: AttributeSemantic = .custom, .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .accessor: U32 = 0 }` |  |
| `.weights` | `ArrayList @0.0 F32` |  |
| `.cameras` | `ArrayList @0.0 struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .kind: CameraKind = .perspective, .perspective: struct { .aspect_ratio: F32 = 0.0, .yfov: F32 = 0.785398, .zfar: F32 = 0.0, .znear: F32 = 0.1 } = struct { .aspect_ratio: F32 = 0.0, .yfov: F32 = 0.785398, .zfar: F32 = 0.0, .znear: F32 = 0.1 } { .aspect_ratio: 0.0, .yfov: 0.785398, .zfar: 0.0, .znear: 0.1 }, .orthographic: struct { .xmag: F32 = 1.0, .ymag: F32 = 1.0, .zfar: F32 = 100.0, .znear: F32 = 0.1 } = struct { .xmag: F32 = 1.0, .ymag: F32 = 1.0, .zfar: F32 = 100.0, .znear: F32 = 0.1 } { .xmag: 1.0, .ymag: 1.0, .zfar: 100.0, .znear: 0.1 } }` |  |
| `.nodes` | `ArrayList @0.0 struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .trs: NodeTrs = NodeTrs { .translation: vec 3 F32 [0.0, 0.0, 0.0], .rotation: Quat { .v: vec 4 F32 [0.0, 0.0, 0.0, 1.0] }, .scale: vec 3 F32 [1.0, 1.0, 1.0] }, .has_matrix: Bool = false, .matrix: Mat4 = Mat4 { .cols: array 4 vec 4 F32 [vec 4 F32 [1.0, 0.0, 0.0, 0.0], vec 4 F32 [0.0, 1.0, 0.0, 0.0], vec 4 F32 [0.0, 0.0, 1.0, 0.0], vec 4 F32 [0.0, 0.0, 0.0, 1.0]] }, .children: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .parent: opt U32 = null, .mesh: opt U32 = null, .camera: opt U32 = null, .skin: opt U32 = null, .weights: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 } }` |  |
| `.node_children` | `ArrayList @0.0 U32` |  |
| `.scenes` | `ArrayList @0.0 struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .nodes: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 } }` |  |
| `.scene_nodes` | `ArrayList @0.0 U32` |  |
| `.skins` | `ArrayList @0.0 struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .inverse_bind_matrices: opt U32 = null, .skeleton: opt U32 = null, .joints: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 } }` |  |
| `.skin_joints` | `ArrayList @0.0 U32` |  |
| `.animations` | `ArrayList @0.0 struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .samplers: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .channels: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 } }` |  |
| `.anim_samplers` | `ArrayList @0.0 struct { .input: U32 = 0, .output: U32 = 0, .interpolation: Interpolation = .linear }` |  |
| `.anim_channels` | `ArrayList @0.0 struct { .sampler: U32 = 0, .target_node: opt U32 = null, .target_path: AnimPath = .translation }` |  |
| `.extensions_used` | `ArrayList @0.0 struct { .start: U32 = 0, .len: U32 = 0 }` |  |
| `.extensions_required` | `ArrayList @0.0 struct { .start: U32 = 0, .len: U32 = 0 }` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `@0.1 { .asset_version: struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .asset_generator: struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .asset_copyright: struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .default_scene: null, .strings: ArrayList @0.0 U8 { .data: null, .count: 0, .capacity: 0 }, .bin_data: ArrayList @0.0 U8 { .data: null, .count: 0, .capacity: 0 }, .buffers: ArrayList @0.0 struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .uri: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .byte_length: U32 = 0, .data: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .resolved: Bool = false } { .data: null, .count: 0, .capacity: 0 }, .buffer_views: ArrayList @0.0 struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .buffer: U32 = 0, .byte_offset: U32 = 0, .byte_length: U32 = 0, .byte_stride: U32 = 0, .target: enum [Attr backing U16] { .none = 0, .array_buffer = 34962, .element_array_buffer = 34963 } = .none } { .data: null, .count: 0, .capacity: 0 }, .accessors: ArrayList @0.0 struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .buffer_view: opt U32 = null, .byte_offset: U32 = 0, .component_type: ComponentType = .f32, .normalized: Bool = false, .count: U32 = 0, .accessor_type: AccessorType = .scalar, .sparse: opt U32 = null, .has_min: Bool = false, .has_max: Bool = false, .min_vals: array 16 F32 = /op/repeat (array 16 F32) (array 1 F32 [/op/convert F32 0.0]) 16, .max_vals: array 16 F32 = /op/repeat (array 16 F32) (array 1 F32 [/op/convert F32 0.0]) 16 } { .data: null, .count: 0, .capacity: 0 }, .sparse_accessors: ArrayList @0.0 struct { .count: U32 = 0, .indices_buffer_view: U32 = 0, .indices_byte_offset: U32 = 0, .indices_component_type: ComponentType = .u16, .values_buffer_view: U32 = 0, .values_byte_offset: U32 = 0 } { .data: null, .count: 0, .capacity: 0 }, .samplers: ArrayList @0.0 struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .mag_filter: enum [Attr backing U16] { .unspecified = 0, .nearest = 9728, .linear = 9729, .nearest_mipmap_nearest = 9984, .linear_mipmap_nearest = 9985, .nearest_mipmap_linear = 9986, .linear_mipmap_linear = 9987 } = .unspecified, .min_filter: enum [Attr backing U16] { .unspecified = 0, .nearest = 9728, .linear = 9729, .nearest_mipmap_nearest = 9984, .linear_mipmap_nearest = 9985, .nearest_mipmap_linear = 9986, .linear_mipmap_linear = 9987 } = .unspecified, .wrap_s: enum [Attr backing U16] { .clamp_to_edge = 33071, .mirrored_repeat = 33648, .repeat = 10497 } = .repeat, .wrap_t: enum [Attr backing U16] { .clamp_to_edge = 33071, .mirrored_repeat = 33648, .repeat = 10497 } = .repeat } { .data: null, .count: 0, .capacity: 0 }, .images: ArrayList @0.0 struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .uri: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .mime_type: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .buffer_view: opt U32 = null, .data: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .resolved: Bool = false } { .data: null, .count: 0, .capacity: 0 }, .textures: ArrayList @0.0 struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .sampler: opt U32 = null, .source: opt U32 = null, .basisu_source: opt U32 = null } { .data: null, .count: 0, .capacity: 0 }, .materials: ArrayList @0.0 Material { .data: null, .count: 0, .capacity: 0 }, .meshes: ArrayList @0.0 struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .primitives: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .weights: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 } } { .data: null, .count: 0, .capacity: 0 }, .primitives: ArrayList @0.0 struct { .attributes: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .indices: opt U32 = null, .material: opt U32 = null, .mode: PrimitiveMode = .triangles, .targets: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 } } { .data: null, .count: 0, .capacity: 0 }, .primitive_attributes: ArrayList @0.0 struct { .semantic: AttributeSemantic = .custom, .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .accessor: U32 = 0 } { .data: null, .count: 0, .capacity: 0 }, .morph_targets: ArrayList @0.0 struct { .attributes: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 } } { .data: null, .count: 0, .capacity: 0 }, .morph_attributes: ArrayList @0.0 struct { .semantic: AttributeSemantic = .custom, .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .accessor: U32 = 0 } { .data: null, .count: 0, .capacity: 0 }, .weights: ArrayList @0.0 F32 { .data: null, .count: 0, .capacity: 0 }, .cameras: ArrayList @0.0 struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .kind: CameraKind = .perspective, .perspective: struct { .aspect_ratio: F32 = 0.0, .yfov: F32 = 0.785398, .zfar: F32 = 0.0, .znear: F32 = 0.1 } = struct { .aspect_ratio: F32 = 0.0, .yfov: F32 = 0.785398, .zfar: F32 = 0.0, .znear: F32 = 0.1 } { .aspect_ratio: 0.0, .yfov: 0.785398, .zfar: 0.0, .znear: 0.1 }, .orthographic: struct { .xmag: F32 = 1.0, .ymag: F32 = 1.0, .zfar: F32 = 100.0, .znear: F32 = 0.1 } = struct { .xmag: F32 = 1.0, .ymag: F32 = 1.0, .zfar: F32 = 100.0, .znear: F32 = 0.1 } { .xmag: 1.0, .ymag: 1.0, .zfar: 100.0, .znear: 0.1 } } { .data: null, .count: 0, .capacity: 0 }, .nodes: ArrayList @0.0 struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .trs: NodeTrs = NodeTrs { .translation: vec 3 F32 [0.0, 0.0, 0.0], .rotation: Quat { .v: vec 4 F32 [0.0, 0.0, 0.0, 1.0] }, .scale: vec 3 F32 [1.0, 1.0, 1.0] }, .has_matrix: Bool = false, .matrix: Mat4 = Mat4 { .cols: array 4 vec 4 F32 [vec 4 F32 [1.0, 0.0, 0.0, 0.0], vec 4 F32 [0.0, 1.0, 0.0, 0.0], vec 4 F32 [0.0, 0.0, 1.0, 0.0], vec 4 F32 [0.0, 0.0, 0.0, 1.0]] }, .children: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .parent: opt U32 = null, .mesh: opt U32 = null, .camera: opt U32 = null, .skin: opt U32 = null, .weights: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 } } { .data: null, .count: 0, .capacity: 0 }, .node_children: ArrayList @0.0 U32 { .data: null, .count: 0, .capacity: 0 }, .scenes: ArrayList @0.0 struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .nodes: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 } } { .data: null, .count: 0, .capacity: 0 }, .scene_nodes: ArrayList @0.0 U32 { .data: null, .count: 0, .capacity: 0 }, .skins: ArrayList @0.0 struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .inverse_bind_matrices: opt U32 = null, .skeleton: opt U32 = null, .joints: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 } } { .data: null, .count: 0, .capacity: 0 }, .skin_joints: ArrayList @0.0 U32 { .data: null, .count: 0, .capacity: 0 }, .animations: ArrayList @0.0 struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .samplers: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .channels: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 } } { .data: null, .count: 0, .capacity: 0 }, .anim_samplers: ArrayList @0.0 struct { .input: U32 = 0, .output: U32 = 0, .interpolation: Interpolation = .linear } { .data: null, .count: 0, .capacity: 0 }, .anim_channels: ArrayList @0.0 struct { .sampler: U32 = 0, .target_node: opt U32 = null, .target_path: AnimPath = .translation } { .data: null, .count: 0, .capacity: 0 }, .extensions_used: ArrayList @0.0 struct { .start: U32 = 0, .len: U32 = 0 } { .data: null, .count: 0, .capacity: 0 }, .extensions_required: ArrayList @0.0 struct { .start: U32 = 0, .len: U32 = 0 } { .data: null, .count: 0, .capacity: 0 } }` |  |
| `deinit` | `fun $Rs: Region, self: ptr Rs @2.1 -> () with [/mem/Read Rs, /mem/Write Rs, Alloc @2.0]` |  |
| `strSlice` | `fun $Rs: Region, self: ptr Rs @1.1, span: struct { .start: U32 = 0, .len: U32 = 0 } -> str @1.0 with [/mem/Read Rs]` |  |
| `byteSlice` | `fun $Rs: Region, self: ptr Rs @1.1, span: struct { .start: U32 = 0, .len: U32 = 0 } -> str @1.0 with [/mem/Read Rs]` |  |
| `bufferBytes` | `fun $Rs: Region, self: ptr Rs @1.1, buf_idx: U32 -> str @1.0 with [/ctrl/Err, /mem/Read Rs, /mem/Read @1.0]` |  |
| `bufferViewBytes` | `fun $Rs: Region, self: ptr Rs @1.1, bv_idx: U32 -> str @1.0 with [/ctrl/Err, /mem/Read Rs, /mem/Read @1.0]` |  |
| `imageBytes` | `fun $Rs: Region, self: ptr Rs @1.1, img_idx: U32 -> str @1.0 with [/ctrl/Err, /mem/Read Rs, /mem/Read @1.0]` |  |
| `meshPrimitives` | `fun $Rs: Region, self: ptr Rs @1.1, mesh_idx: U32 -> ptr @1.0 slice struct { .attributes: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .indices: opt U32 = null, .material: opt U32 = null, .mode: PrimitiveMode = .triangles, .targets: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 } } with [/ctrl/Err, /mem/Read Rs, /mem/Read @1.0]` |  |
| `primitiveAttrs` | `fun $Rs: Region, self: ptr Rs @1.1, prim: struct { .attributes: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .indices: opt U32 = null, .material: opt U32 = null, .mode: PrimitiveMode = .triangles, .targets: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 } } -> ptr @1.0 slice struct { .semantic: AttributeSemantic = .custom, .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .accessor: U32 = 0 } with [/mem/Read Rs]` |  |
| `findPrimitiveAttr` | `fun $Rs: Region, self: ptr Rs @1.1, prim: struct { .attributes: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .indices: opt U32 = null, .material: opt U32 = null, .mode: PrimitiveMode = .triangles, .targets: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 } }, sem: AttributeSemantic -> opt U32 with [/mem/Read Rs, /mem/Read @1.0]` |  |
| `primitiveMorphTargets` | `fun $Rs: Region, self: ptr Rs @1.1, prim: struct { .attributes: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .indices: opt U32 = null, .material: opt U32 = null, .mode: PrimitiveMode = .triangles, .targets: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 } } -> ptr @1.0 slice struct { .attributes: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 } } with [/mem/Read Rs]` |  |
| `morphTargetAttrs` | `fun $Rs: Region, self: ptr Rs @1.1, mt: struct { .attributes: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 } } -> ptr @1.0 slice struct { .semantic: AttributeSemantic = .custom, .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .accessor: U32 = 0 } with [/mem/Read Rs]` |  |
| `nodeChildren` | `fun $Rs: Region, self: ptr Rs @1.1, $Rn: Region, node: ptr Rn struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .trs: NodeTrs = NodeTrs { .translation: vec 3 F32 [0.0, 0.0, 0.0], .rotation: Quat { .v: vec 4 F32 [0.0, 0.0, 0.0, 1.0] }, .scale: vec 3 F32 [1.0, 1.0, 1.0] }, .has_matrix: Bool = false, .matrix: Mat4 = Mat4 { .cols: array 4 vec 4 F32 [vec 4 F32 [1.0, 0.0, 0.0, 0.0], vec 4 F32 [0.0, 1.0, 0.0, 0.0], vec 4 F32 [0.0, 0.0, 1.0, 0.0], vec 4 F32 [0.0, 0.0, 0.0, 1.0]] }, .children: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .parent: opt U32 = null, .mesh: opt U32 = null, .camera: opt U32 = null, .skin: opt U32 = null, .weights: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 } } -> ptr @1.0 slice U32 with [/mem/Read Rs, /mem/Read Rn]` |  |
| `sceneNodes` | `fun $Rs: Region, self: ptr Rs @1.1, scene_idx: U32 -> ptr @1.0 slice U32 with [/ctrl/Err, /mem/Read Rs, /mem/Read @1.0]` |  |
| `skinJoints` | `fun $Rs: Region, self: ptr Rs @1.1, skin_idx: U32 -> ptr @1.0 slice U32 with [/ctrl/Err, /mem/Read Rs, /mem/Read @1.0]` |  |
| `animationSamplers` | `fun $Rs: Region, self: ptr Rs @1.1, anim_idx: U32 -> ptr @1.0 slice struct { .input: U32 = 0, .output: U32 = 0, .interpolation: Interpolation = .linear } with [/ctrl/Err, /mem/Read Rs, /mem/Read @1.0]` |  |
| `animationChannels` | `fun $Rs: Region, self: ptr Rs @1.1, anim_idx: U32 -> ptr @1.0 slice struct { .sampler: U32 = 0, .target_node: opt U32 = null, .target_path: AnimPath = .translation } with [/ctrl/Err, /mem/Read Rs, /mem/Read @1.0]` |  |
| `activeSceneIndex` | `fun $Rs: Region, self: ptr Rs @1.1 -> opt U32 with [/mem/Read Rs]` |  |
| `textureImageIndex` | `fun $Rs: Region, self: ptr Rs @1.1, tex_idx: U32 -> opt U32 with [/mem/Read Rs, /mem/Read @1.0]` |  |

### `GltfGpuStats`

```tess
GltfGpuStats = GltfGpuStats
```

Live BDA memory and draw telemetry snapshot for UI inspectors and tests.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.vertex_count` | `U32` | Total vertices stored in the model's `DEVICE_LOCAL` vertex buffer. |
| `.index_count` | `U32` | Total triangulated indices stored in the model's `DEVICE_LOCAL` index buffer. |
| `.material_count` | `U32` | Number of PBR materials in the material table. |
| `.texture_count` | `U32` | Number of uploaded bindless textures. |
| `.joints_uploaded` | `U32` | Number of skinning joints uploaded in the current frame. |
| `.draw_count` | `U32` | Number of draw calls submitted in the current frame. |
| `.static_buffer_bytes` | `U64` | Total `DEVICE_LOCAL` buffer bytes owned by the model (vertices + skin + indices + materials). |
| `.vertex_bda` | `U64` | 64-bit Vulkan Buffer Device Address of the vertex mega-buffer. |
| `.index_bda` | `U64` | 64-bit Vulkan Buffer Device Address of the index mega-buffer. |
| `.skin_bda` | `U64` | 64-bit Vulkan Buffer Device Address of the skin influence buffer (`0` if unskinned). |

### `GltfId`

```tess
GltfId = newtype U32
```

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `invalid` | `/op/convert @0.0 0` |  |
| `make` | `fun slot: U32, generation: U32 -> @1.0` |  |
| `raw` | `fun self: @1.0 -> U32` |  |
| `isValid` | `fun self: @1.0 -> Bool` |  |
| `slot` | `fun self: @1.0 -> USize` |  |
| `generation` | `fun self: @1.0 -> U32` |  |

### `GltfMeshData`

```tess
GltfMeshData : fun R: Region -> Type
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.vertices` | `ArrayList @0.0 GltfVertex` |  |
| `.indices` | `ArrayList @0.0 U32` |  |
| `.aabb` | `GltfAabb` |  |
| `.material` | `opt U32` |  |
| `.mode` | `PrimitiveMode` |  |
| `.has_normals` | `Bool` |  |
| `.has_tangents` | `Bool` |  |
| `.has_uv0` | `Bool` |  |
| `.has_colors` | `Bool` |  |
| `.has_joints` | `Bool` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `@0.1 { .vertices: ArrayList @0.0 GltfVertex { .data: null, .count: 0, .capacity: 0 }, .indices: ArrayList @0.0 U32 { .data: null, .count: 0, .capacity: 0 }, .aabb: GltfAabb { .min: vec 3 F32 [1e+30, 1e+30, 1e+30], .max: vec 3 F32 [-1e+30, -1e+30, -1e+30] }, .material: null, .mode: .triangles, .has_normals: false, .has_tangents: false, .has_uv0: false, .has_colors: false, .has_joints: false }` |  |
| `deinit` | `fun $Rs: Region, self: ptr Rs @2.1 -> () with [/mem/Read Rs, /mem/Write Rs, Alloc @2.0]` |  |
| `triangleCount` | `fun $Rs: Region, self: ptr Rs @1.1 -> USize with [/mem/Read Rs]` |  |

### `GltfPose`

```tess
GltfPose : fun R: Region -> Type
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.local_trs` | `ArrayList @0.0 NodeTrs` |  |
| `.local_matrices` | `ArrayList @0.0 Mat4` |  |
| `.world_matrices` | `ArrayList @0.0 Mat4` |  |
| `.use_matrix` | `ArrayList @0.0 Bool` |  |
| `.morph_weights` | `ArrayList @0.0 F32` |  |
| `.morph_offsets` | `ArrayList @0.0 U32` |  |
| `.morph_counts` | `ArrayList @0.0 U32` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `@0.1 { .local_trs: ArrayList @0.0 NodeTrs { .data: null, .count: 0, .capacity: 0 }, .local_matrices: ArrayList @0.0 Mat4 { .data: null, .count: 0, .capacity: 0 }, .world_matrices: ArrayList @0.0 Mat4 { .data: null, .count: 0, .capacity: 0 }, .use_matrix: ArrayList @0.0 Bool { .data: null, .count: 0, .capacity: 0 }, .morph_weights: ArrayList @0.0 F32 { .data: null, .count: 0, .capacity: 0 }, .morph_offsets: ArrayList @0.0 U32 { .data: null, .count: 0, .capacity: 0 }, .morph_counts: ArrayList @0.0 U32 { .data: null, .count: 0, .capacity: 0 } }` |  |
| `deinit` | `fun $Rs: Region, self: ptr Rs @2.1 -> () with [/mem/Read Rs, /mem/Write Rs, Alloc @2.0]` |  |
| `nodeWeights` | `fun $Rs: Region, self: ptr Rs @1.1, node_idx: U32 -> ptr @1.0 slice F32 with [/mem/Read Rs, /mem/Read @1.0]` |  |

### `GltfPushConstants`

```tess
GltfPushConstants = GltfPushConstants
```

64-byte Vulkan 1.3 push constant root binding all BDA buffers for one rendered `GpuModel`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.scene` | `ptr 'Device GpuSceneUniform` | Per-frame `GpuSceneUniform` device pointer. |
| `.draws` | `ptr 'Device buffer GpuDrawCall` | Per-frame `GpuDrawCall` device buffer (indexed by `instanceIndex`). |
| `.vertices` | `ptr 'Device buffer GpuVertex` | Static `DEVICE_LOCAL` `GpuVertex` mega-buffer. |
| `.skin_vertices` | `ptr 'Device buffer GpuSkinVertex` | Static `DEVICE_LOCAL` `GpuSkinVertex` buffer (null/dummy when unskinned). |
| `.indices` | `ptr 'Device buffer U32` | Static `DEVICE_LOCAL` `U32` triangle index mega-buffer. |
| `.materials` | `ptr 'Device buffer GpuMaterial` | Static `DEVICE_LOCAL` `GpuMaterial` table. |
| `.joints` | `ptr 'Device buffer Mat4` | Per-frame `Mat4` skinning joint palette ring buffer. |
| `.flags` | `U32` | Optional model-level flags / reserved slot. |
| `.pad` | `U32` | Tail alignment padding (64 bytes total). |

### `GltfRenderer`

```tess
GltfRenderer = newtype struct { .pipe_cull: Pipeline GltfPushConstants = Pipeline GltfPushConstants { .raw: RawPipeline { .kind: .p2d, .handle: null, .layout: null, .push_constants: ArrayList 'C struct { .stageFlags: U32, .offset: U32, .size: U32 } { .data: null, .count: 0, .capacity: 0 } } }, .pipe_double: Pipeline GltfPushConstants = Pipeline GltfPushConstants { .raw: RawPipeline { .kind: .p2d, .handle: null, .layout: null, .push_constants: ArrayList 'C struct { .stageFlags: U32, .offset: U32, .size: U32 } { .data: null, .count: 0, .capacity: 0 } } }, .pipe_grid: Pipeline GridPushConstants = Pipeline GridPushConstants { .raw: RawPipeline { .kind: .p2d, .handle: null, .layout: null, .push_constants: ArrayList 'C struct { .stageFlags: U32, .offset: U32, .size: U32 } { .data: null, .count: 0, .capacity: 0 } } }, .frame_ring: RingBuffer GpuSceneUniform = RingBuffer GpuSceneUniform { .managed_buffer: RawBuffer { .storage_index: 0, .generation: 0 }, .base_ptr: null, .base_device_address: 0 }, .draw_ring: SliceRingBuffer GpuDrawCall = SliceRingBuffer GpuDrawCall { .managed_buffer: RawBuffer { .storage_index: 0, .generation: 0 }, .base_ptr: null, .base_device_address: 0, .cap_per_frame: 0 }, .joint_ring: SliceRingBuffer Mat4 = SliceRingBuffer Mat4 { .managed_buffer: RawBuffer { .storage_index: 0, .generation: 0 }, .base_ptr: null, .base_device_address: 0, .cap_per_frame: 0 }, .white_tex: Image = Image { .storage_index: 0, .generation: 0 }, .normal_tex: Image = Image { .storage_index: 0, .generation: 0 }, .sampler: Sampler = Sampler { .storage_index: 0 }, .depth_img: Image = Image { .storage_index: 0, .generation: 0 }, .depth_extent: vec 2 U32 = vec 2 U32 [0, 0], .has_depth: Bool = false, .batches: ArrayList 'C struct { .vertices_bda: U64 = 0, .skin_vertices_bda: U64 = 0, .indices_bda: U64 = 0, .materials_bda: U64 = 0, .first_draw: U32 = 0, .draw_count: U32 = 0 } = ArrayList 'C struct { .vertices_bda: U64 = 0, .skin_vertices_bda: U64 = 0, .indices_bda: U64 = 0, .materials_bda: U64 = 0, .first_draw: U32 = 0, .draw_count: U32 = 0 } { .data: null, .count: 0, .capacity: 0 }, .draw_meta: ArrayList 'C struct { .index_count: U32 = 0, .double_sided: Bool = false } = ArrayList 'C struct { .index_count: U32 = 0, .double_sided: Bool = false } { .data: null, .count: 0, .capacity: 0 }, .frame_draws: U32 = 0, .frame_joints: U32 = 0, .show_grid: Bool = true, .grid_y: F32 = 0.0, .grid_extent: F32 = 10.0, .grid_step: F32 = 1.0, .initialized: Bool = false }
```

Vulkan 1.3 BDA + Bindless 3D glTF renderer with per-frame persistently mapped rings and `D32_SFLOAT` depth target.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.pipe_cull` | `Pipeline GltfPushConstants` | Back-face culled `.d3d` PBR pipeline. |
| `.pipe_double` | `Pipeline GltfPushConstants` | Double-sided (`VK_CULL_MODE_NONE`) `.d3d_double_sided` PBR pipeline. |
| `.pipe_grid` | `Pipeline GridPushConstants` | Procedural ground stage grid `.d3d_double_sided` pipeline. |
| `.frame_ring` | `RingBuffer GpuSceneUniform` | Per-frame persistently mapped `GpuSceneUniform` BDA ring buffer. |
| `.draw_ring` | `SliceRingBuffer GpuDrawCall` | Per-frame persistently mapped `GpuDrawCall` BDA ring buffer. |
| `.joint_ring` | `SliceRingBuffer Mat4` | Per-frame persistently mapped `Mat4` skinning joint palette BDA ring buffer. |
| `.white_tex` | `Image` | 1x1 white RGBA8 bindless fallback texture. |
| `.normal_tex` | `Image` | 1x1 flat tangent-space normal `(128, 128, 255, 255)` bindless fallback texture. |
| `.sampler` | `Sampler` | Shared linear mipmap sampler. |
| `.depth_img` | `Image` | Swapchain-tracked `D32_SFLOAT` depth attachment image. |
| `.depth_extent` | `vec 2 U32` |  |
| `.has_depth` | `Bool` |  |
| `.batches` | `ArrayList 'C struct { .vertices_bda: U64 = 0, .skin_vertices_bda: U64 = 0, .indices_bda: U64 = 0, .materials_bda: U64 = 0, .first_draw: U32 = 0, .draw_count: U32 = 0 }` | Per-frame queued batches and draw metadata. |
| `.draw_meta` | `ArrayList 'C struct { .index_count: U32 = 0, .double_sided: Bool = false }` |  |
| `.frame_draws` | `U32` |  |
| `.frame_joints` | `U32` |  |
| `.show_grid` | `Bool` |  |
| `.grid_y` | `F32` |  |
| `.grid_extent` | `F32` |  |
| `.grid_step` | `F32` |  |
| `.initialized` | `Bool` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun $RG: Region, gpu: ptr RG Gpu, $RC: Region, cmd: ptr RC CommandBuffer, color_format: enum { .unknown, .r8_unorm, .r8g8_unorm, .r8g8b8a8_unorm, .r8g8b8a8_srgb, .b8g8r8a8_unorm, .b8g8r8a8_srgb, .r16g16b16a16_sfloat, .r32g32b32a32_sfloat, .bc1_rgba_unorm, .bc1_rgba_srgb, .bc3_unorm, .bc3_srgb, .bc4_unorm, .bc5_unorm, .bc7_unorm, .bc7_srgb, .d32_sfloat, .d24_unorm_s8_uint } -> GltfRenderer with [/host/Interop, /ctrl/Err, /mem/Read RG, /mem/Read RC, /mem/Write RC, /mem/Write RG, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Initialize pipelines, BDA rings, and fallback bindless textures for `color_format`. |
| `deinit` | `fun $Rs: Region, self: ptr Rs GltfRenderer, $RG: Region, gpu: ptr RG Gpu -> () with [/host/Interop, /mem/Read Rs, /mem/Read RG, /mem/Write RG, /mem/Write Rs, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Destroy pipelines, BDA rings, fallback textures, and depth attachment cleanly. |
| `whiteTexHandle` | `fun $Rs: Region, self: ptr Rs GltfRenderer -> ImageHandle with [/mem/Read Rs]` | Borrow the renderer's default bindless 1x1 white `ImageHandle` (for `GpuModel.uploadBytes`). |
| `normalTexHandle` | `fun $Rs: Region, self: ptr Rs GltfRenderer -> ImageHandle with [/mem/Read Rs]` | Borrow the renderer's default bindless 1x1 flat-normal `ImageHandle`. |
| `samplerHandle` | `fun $Rs: Region, self: ptr Rs GltfRenderer -> SamplerHandle with [/mem/Read Rs]` | Borrow the renderer's default linear `SamplerHandle`. |
| `beginFrame` | `fun $Rs: Region, self: ptr Rs GltfRenderer, frame_id: U32, $Ru: Region, scene: ptr Ru GpuSceneUniform -> () with [/ctrl/Err, /mem/Read Rs, /mem/Read Ru, /mem/Write Rs, /mem/Read 'C, /mem/Write 'C]` | Begin a new frame by writing `scene` into `frame_ring` and resetting per-frame draw/joint cursors. |
| `submitModel` | `fun $Rs: Region, self: ptr Rs GltfRenderer, frame_id: U32, $Rm: Region, model: ptr Rm GpuModel, $Ra: Region, animator: ptr Ra GltfAnimator, world_xform: Mat4, color_tint: vec 4 F32 -> () with [/ctrl/Err, /mem/Read Rs, /mem/Read Rm, /mem/Write Rs, /mem/Read Ra, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Submit all mesh nodes of `model` at `animator`'s evaluated pose into the current frame's BDA rings. Pass `color_tint = [r, g, b, strength]` (linear RGB, `strength` in `0..1`) for per-instance avatar recoloring. |
| `renderPass` | `fun $Rs: Region, self: ptr Rs GltfRenderer, $RG: Region, gpu: ptr RG Gpu, $RC: Region, cmd: ptr RC CommandBuffer, frame_id: U32, color_target: RenderTarget, clear_color: opt vec 4 F32 -> () with [/host/Interop, /ctrl/Err, /mem/Read Rs, /mem/Read RG, /mem/Write RG, /mem/Write Rs, /mem/Write RC, /mem/Read RC, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Record the depth-buffered 3D Vulkan 1.3 dynamic rendering pass for all submitted models. |
| `frameDrawCount` | `fun $Rs: Region, self: ptr Rs GltfRenderer -> U32 with [/mem/Read Rs]` | Return draw count submitted during the current frame. |
| `frameJointCount` | `fun $Rs: Region, self: ptr Rs GltfRenderer -> U32 with [/mem/Read Rs]` | Return skinning joint matrix count uploaded during the current frame. |

### `GltfSkinPalette`

```tess
GltfSkinPalette : fun R: Region -> Type
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.matrices` | `ArrayList @0.0 Mat4` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `@0.1 { .matrices: ArrayList @0.0 Mat4 { .data: null, .count: 0, .capacity: 0 } }` |  |
| `deinit` | `fun $Rs: Region, self: ptr Rs @2.1 -> () with [/mem/Read Rs, /mem/Write Rs, Alloc @2.0]` |  |

### `GltfStore`

```tess
GltfStore : fun R: Region -> Type
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.slots` | `ArrayList @0.0 struct { .alive: Bool = false, .generation: U32 = 1, .doc: GltfDocument @0.0 = GltfDocument @0.0 { .asset_version: struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .asset_generator: struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .asset_copyright: struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .default_scene: null, .strings: ArrayList @0.0 U8 { .data: null, .count: 0, .capacity: 0 }, .bin_data: ArrayList @0.0 U8 { .data: null, .count: 0, .capacity: 0 }, .buffers: ArrayList @0.0 struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .uri: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .byte_length: U32 = 0, .data: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .resolved: Bool = false } { .data: null, .count: 0, .capacity: 0 }, .buffer_views: ArrayList @0.0 struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .buffer: U32 = 0, .byte_offset: U32 = 0, .byte_length: U32 = 0, .byte_stride: U32 = 0, .target: enum [Attr backing U16] { .none = 0, .array_buffer = 34962, .element_array_buffer = 34963 } = .none } { .data: null, .count: 0, .capacity: 0 }, .accessors: ArrayList @0.0 struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .buffer_view: opt U32 = null, .byte_offset: U32 = 0, .component_type: ComponentType = .f32, .normalized: Bool = false, .count: U32 = 0, .accessor_type: AccessorType = .scalar, .sparse: opt U32 = null, .has_min: Bool = false, .has_max: Bool = false, .min_vals: array 16 F32 = /op/repeat (array 16 F32) (array 1 F32 [/op/convert F32 0.0]) 16, .max_vals: array 16 F32 = /op/repeat (array 16 F32) (array 1 F32 [/op/convert F32 0.0]) 16 } { .data: null, .count: 0, .capacity: 0 }, .sparse_accessors: ArrayList @0.0 struct { .count: U32 = 0, .indices_buffer_view: U32 = 0, .indices_byte_offset: U32 = 0, .indices_component_type: ComponentType = .u16, .values_buffer_view: U32 = 0, .values_byte_offset: U32 = 0 } { .data: null, .count: 0, .capacity: 0 }, .samplers: ArrayList @0.0 struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .mag_filter: enum [Attr backing U16] { .unspecified = 0, .nearest = 9728, .linear = 9729, .nearest_mipmap_nearest = 9984, .linear_mipmap_nearest = 9985, .nearest_mipmap_linear = 9986, .linear_mipmap_linear = 9987 } = .unspecified, .min_filter: enum [Attr backing U16] { .unspecified = 0, .nearest = 9728, .linear = 9729, .nearest_mipmap_nearest = 9984, .linear_mipmap_nearest = 9985, .nearest_mipmap_linear = 9986, .linear_mipmap_linear = 9987 } = .unspecified, .wrap_s: enum [Attr backing U16] { .clamp_to_edge = 33071, .mirrored_repeat = 33648, .repeat = 10497 } = .repeat, .wrap_t: enum [Attr backing U16] { .clamp_to_edge = 33071, .mirrored_repeat = 33648, .repeat = 10497 } = .repeat } { .data: null, .count: 0, .capacity: 0 }, .images: ArrayList @0.0 struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .uri: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .mime_type: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .buffer_view: opt U32 = null, .data: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .resolved: Bool = false } { .data: null, .count: 0, .capacity: 0 }, .textures: ArrayList @0.0 struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .sampler: opt U32 = null, .source: opt U32 = null, .basisu_source: opt U32 = null } { .data: null, .count: 0, .capacity: 0 }, .materials: ArrayList @0.0 Material { .data: null, .count: 0, .capacity: 0 }, .meshes: ArrayList @0.0 struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .primitives: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .weights: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 } } { .data: null, .count: 0, .capacity: 0 }, .primitives: ArrayList @0.0 struct { .attributes: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .indices: opt U32 = null, .material: opt U32 = null, .mode: PrimitiveMode = .triangles, .targets: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 } } { .data: null, .count: 0, .capacity: 0 }, .primitive_attributes: ArrayList @0.0 struct { .semantic: AttributeSemantic = .custom, .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .accessor: U32 = 0 } { .data: null, .count: 0, .capacity: 0 }, .morph_targets: ArrayList @0.0 struct { .attributes: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 } } { .data: null, .count: 0, .capacity: 0 }, .morph_attributes: ArrayList @0.0 struct { .semantic: AttributeSemantic = .custom, .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .accessor: U32 = 0 } { .data: null, .count: 0, .capacity: 0 }, .weights: ArrayList @0.0 F32 { .data: null, .count: 0, .capacity: 0 }, .cameras: ArrayList @0.0 struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .kind: CameraKind = .perspective, .perspective: struct { .aspect_ratio: F32 = 0.0, .yfov: F32 = 0.785398, .zfar: F32 = 0.0, .znear: F32 = 0.1 } = struct { .aspect_ratio: F32 = 0.0, .yfov: F32 = 0.785398, .zfar: F32 = 0.0, .znear: F32 = 0.1 } { .aspect_ratio: 0.0, .yfov: 0.785398, .zfar: 0.0, .znear: 0.1 }, .orthographic: struct { .xmag: F32 = 1.0, .ymag: F32 = 1.0, .zfar: F32 = 100.0, .znear: F32 = 0.1 } = struct { .xmag: F32 = 1.0, .ymag: F32 = 1.0, .zfar: F32 = 100.0, .znear: F32 = 0.1 } { .xmag: 1.0, .ymag: 1.0, .zfar: 100.0, .znear: 0.1 } } { .data: null, .count: 0, .capacity: 0 }, .nodes: ArrayList @0.0 struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .trs: NodeTrs = NodeTrs { .translation: vec 3 F32 [0.0, 0.0, 0.0], .rotation: Quat { .v: vec 4 F32 [0.0, 0.0, 0.0, 1.0] }, .scale: vec 3 F32 [1.0, 1.0, 1.0] }, .has_matrix: Bool = false, .matrix: Mat4 = Mat4 { .cols: array 4 vec 4 F32 [vec 4 F32 [1.0, 0.0, 0.0, 0.0], vec 4 F32 [0.0, 1.0, 0.0, 0.0], vec 4 F32 [0.0, 0.0, 1.0, 0.0], vec 4 F32 [0.0, 0.0, 0.0, 1.0]] }, .children: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .parent: opt U32 = null, .mesh: opt U32 = null, .camera: opt U32 = null, .skin: opt U32 = null, .weights: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 } } { .data: null, .count: 0, .capacity: 0 }, .node_children: ArrayList @0.0 U32 { .data: null, .count: 0, .capacity: 0 }, .scenes: ArrayList @0.0 struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .nodes: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 } } { .data: null, .count: 0, .capacity: 0 }, .scene_nodes: ArrayList @0.0 U32 { .data: null, .count: 0, .capacity: 0 }, .skins: ArrayList @0.0 struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .inverse_bind_matrices: opt U32 = null, .skeleton: opt U32 = null, .joints: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 } } { .data: null, .count: 0, .capacity: 0 }, .skin_joints: ArrayList @0.0 U32 { .data: null, .count: 0, .capacity: 0 }, .animations: ArrayList @0.0 struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .samplers: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .channels: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 } } { .data: null, .count: 0, .capacity: 0 }, .anim_samplers: ArrayList @0.0 struct { .input: U32 = 0, .output: U32 = 0, .interpolation: Interpolation = .linear } { .data: null, .count: 0, .capacity: 0 }, .anim_channels: ArrayList @0.0 struct { .sampler: U32 = 0, .target_node: opt U32 = null, .target_path: AnimPath = .translation } { .data: null, .count: 0, .capacity: 0 }, .extensions_used: ArrayList @0.0 struct { .start: U32 = 0, .len: U32 = 0 } { .data: null, .count: 0, .capacity: 0 }, .extensions_required: ArrayList @0.0 struct { .start: U32 = 0, .len: U32 = 0 } { .data: null, .count: 0, .capacity: 0 } }, .pose: GltfPose @0.0 = GltfPose @0.0 { .local_trs: ArrayList @0.0 NodeTrs { .data: null, .count: 0, .capacity: 0 }, .local_matrices: ArrayList @0.0 Mat4 { .data: null, .count: 0, .capacity: 0 }, .world_matrices: ArrayList @0.0 Mat4 { .data: null, .count: 0, .capacity: 0 }, .use_matrix: ArrayList @0.0 Bool { .data: null, .count: 0, .capacity: 0 }, .morph_weights: ArrayList @0.0 F32 { .data: null, .count: 0, .capacity: 0 }, .morph_offsets: ArrayList @0.0 U32 { .data: null, .count: 0, .capacity: 0 }, .morph_counts: ArrayList @0.0 U32 { .data: null, .count: 0, .capacity: 0 } }, .prim_cache: ArrayList @0.0 struct { .mesh_idx: U32 = 0, .prim_idx: U32 = 0, .data: GltfMeshData @0.0 = GltfMeshData @0.0 { .vertices: ArrayList @0.0 GltfVertex { .data: null, .count: 0, .capacity: 0 }, .indices: ArrayList @0.0 U32 { .data: null, .count: 0, .capacity: 0 }, .aabb: GltfAabb { .min: vec 3 F32 [1e+30, 1e+30, 1e+30], .max: vec 3 F32 [-1e+30, -1e+30, -1e+30] }, .material: null, .mode: .triangles, .has_normals: false, .has_tangents: false, .has_uv0: false, .has_colors: false, .has_joints: false } } = ArrayList @0.0 struct { .mesh_idx: U32 = 0, .prim_idx: U32 = 0, .data: GltfMeshData @0.0 = GltfMeshData @0.0 { .vertices: ArrayList @0.0 GltfVertex { .data: null, .count: 0, .capacity: 0 }, .indices: ArrayList @0.0 U32 { .data: null, .count: 0, .capacity: 0 }, .aabb: GltfAabb { .min: vec 3 F32 [1e+30, 1e+30, 1e+30], .max: vec 3 F32 [-1e+30, -1e+30, -1e+30] }, .material: null, .mode: .triangles, .has_normals: false, .has_tangents: false, .has_uv0: false, .has_colors: false, .has_joints: false } } { .data: null, .count: 0, .capacity: 0 } }` |  |
| `.active_count` | `U32` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun -> @1.1` |  |
| `deinit` | `fun $Rs: Region, self: ptr Rs @2.1 -> () with [/mem/Read Rs, /mem/Write Rs, /mem/Read @2.0, /mem/Write @2.0, Alloc @2.0]` |  |
| `activeCount` | `fun $Rs: Region, self: ptr Rs @1.1 -> U32 with [/mem/Read Rs]` |  |
| `insertDoc` | `fun $Rs: Region, self: ptr Rs @1.1, doc_in: GltfDocument @1.0 -> GltfId with [/ctrl/Err, /mem/Read Rs, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `loadBytes` | `fun $Rs: Region, self: ptr Rs @1.1, $Rb: Region, bytes: str Rb -> GltfId with [/ctrl/Err, /mem/Read Rs, /mem/Read Rb, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `loadFromAssetServer` | `fun $Rs: Region, self: ptr Rs @1.1, $Ra: Region, $RM: Region, server: ptr Ra (AssetServer RM), $Rp: Region, res_path: str Rp -> GltfId with [/ctrl/Err, /mem/Read Rs, /mem/Read Ra, /mem/Read RM, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0, /mem/Read Rp]` |  |
| `getDocPtr` | `fun $Rs: Region, self: ptr Rs @1.1, id: GltfId -> opt ptr @1.0 (GltfDocument @1.0) with [/mem/Read Rs, /mem/Read @1.0]` |  |
| `getPosePtr` | `fun $Rs: Region, self: ptr Rs @1.1, id: GltfId -> opt ptr @1.0 (GltfPose @1.0) with [/mem/Read Rs, /mem/Read @1.0]` |  |
| `getPrimitiveDataPtr` | `fun $Rs: Region, self: ptr Rs @1.1, id: GltfId, mesh_idx: U32, prim_idx: U32 -> opt ptr @1.0 (GltfMeshData @1.0) with [/ctrl/Err, /mem/Read Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `evaluatePose` | `fun $Rs: Region, self: ptr Rs @1.1, id: GltfId, scene_idx: U32, anim_idx: I32, time_sec: F32, looping: Bool -> Bool with [/ctrl/Err, /mem/Read Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `readMaterialPacked` | `fun $Rs: Region, self: ptr Rs @1.1, id: GltfId, mat_idx: U32 -> opt struct { .base_color_factor: array 4 F32 = array 4 F32 [1.0, 1.0, 1.0, 1.0], .emissive_cutoff: array 4 F32 = array 4 F32 [0.0, 0.0, 0.0, 0.5], .pbr_scalars: array 4 F32 = array 4 F32 [1.0, 1.0, 1.0, 1.0], .image_indices: array 4 I32 = array 4 I32 [-1, -1, -1, -1], .alpha_mode: U8 = 0, .double_sided: U8 = 0, .unlit: U8 = 0, .pad: U8 = 0, .occlusion_image: I32 = -1, .sampler_flags: U32 = 0, .pad2: U32 = 0 } with [/mem/Read Rs, /mem/Read @1.0]` |  |
| `evaluateNodePrimitivePacked` | `fun $Rs: Region, self: ptr Rs @1.1, id: GltfId, node_idx: U32, prim_idx: U32, $Ro: Region, out_packed: ptr Ro (ArrayList @1.0 struct { .pos_u: array 4 F32 = array 4 F32 [0.0, 0.0, 0.0, 0.0], .norm_v: array 4 F32 = array 4 F32 [0.0, 1.0, 0.0, 0.0], .tangent: array 4 F32 = array 4 F32 [1.0, 0.0, 0.0, 1.0], .color: array 4 F32 = array 4 F32 [1.0, 1.0, 1.0, 1.0] }) -> Bool with [/ctrl/Err, /mem/Read Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0, /mem/Write Ro, /mem/Read Ro]` |  |
| `imageBytes` | `fun $Rs: Region, self: ptr Rs @2.1, id: GltfId, img_idx: U32 -> str @2.0 with [/mem/Read Rs, /mem/Read @2.0]` |  |
| `sceneBounds` | `fun $Rs: Region, self: ptr Rs @1.1, id: GltfId -> GltfAabb with [/ctrl/Err, /mem/Read Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `unload` | `fun $Rs: Region, self: ptr Rs @1.1, id: GltfId -> Bool with [/mem/Read Rs, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |

### `GltfVertex`

```tess
GltfVertex = GltfVertex
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.position` | `vec 3 F32` |  |
| `.normal` | `vec 3 F32` |  |
| `.tangent` | `vec 4 F32` |  |
| `.uv0` | `vec 2 F32` |  |
| `.uv1` | `vec 2 F32` |  |
| `.color` | `vec 4 F32` |  |
| `.joints` | `array 4 U16` |  |
| `.weights` | `vec 4 F32` |  |

### `GpuDrawCall`

```tess
GpuDrawCall = GpuDrawCall
```

176-byte per-draw record stored in a persistently mapped per-frame BDA `SliceRingBuffer`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.model` | `Mat4` | World-space Model transform matrix. |
| `.normal_mat` | `Mat4` | Upper-left 3x3 world normal transform (column-major in `Mat4`). |
| `.first_index` | `U32` | Starting index offset inside `GpuModel.indices`. |
| `.base_vertex` | `U32` | Base vertex offset inside `GpuModel.vertices`. |
| `.material_index` | `U32` | Index into `GpuModel.materials`. |
| `.skin_base` | `U32` | Starting joint matrix offset in `GltfRenderer.joint_ring`, or `unskinned_sentinel` if unskinned. |
| `.skin_vertex_offset` | `U32` | Base offset inside `GpuModel.skin_vertices` when skinned. |
| `.pad0` | `U32` | Reserved alignment padding. |
| `.pad1` | `U32` | Reserved alignment padding. |
| `.pad2` | `U32` | Reserved alignment padding. |
| `.color_tint` | `vec 4 F32` | Per-instance linear RGB avatar tint in `.xyz` and luminance-preserving blend strength in `.w` (`0.0` = unmodified texture). |

### `GpuMaterial`

```tess
GpuMaterial = GpuMaterial
```

96-byte static `DEVICE_LOCAL` BDA PBR metallic-roughness material stored in `GpuModel.materials`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.base_color_factor` | `vec 4 F32` | Linear RGBA base color multiplier. |
| `.emissive_factor` | `vec 3 F32` | Linear RGB emissive factor (pre-multiplied by `emissive_strength`). |
| `.metallic_factor` | `F32` | Metallic factor in `[0, 1]`. |
| `.roughness_factor` | `F32` | Roughness factor in `[0, 1]`. |
| `.alpha_cutoff` | `F32` | Alpha mask cutoff threshold. |
| `.normal_scale` | `F32` | Tangent-space normal map scale. |
| `.occlusion_strength` | `F32` | Ambient occlusion strength. |
| `.base_color_tex` | `ImageHandle` | Bindless handle for base color sRGB texture. |
| `.mr_tex` | `ImageHandle` | Bindless handle for metallic-roughness linear texture. |
| `.normal_tex` | `ImageHandle` | Bindless handle for tangent-space normal map. |
| `.emissive_tex` | `ImageHandle` | Bindless handle for emissive sRGB texture. |
| `.occlusion_tex` | `ImageHandle` | Bindless handle for ambient occlusion linear texture. |
| `.sampler` | `SamplerHandle` | Bindless handle for texture sampler. |
| `.flags` | `U32` | Bitmask of `mat_flag_*` flags. |
| `.pad` | `U32` | Explicit 16-byte tail alignment padding. |

### `GpuModel`

```tess
GpuModel = newtype struct { .doc: GltfDocument 'C = GltfDocument 'C { .asset_version: struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .asset_generator: struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .asset_copyright: struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .default_scene: null, .strings: ArrayList 'C U8 { .data: null, .count: 0, .capacity: 0 }, .bin_data: ArrayList 'C U8 { .data: null, .count: 0, .capacity: 0 }, .buffers: ArrayList 'C struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .uri: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .byte_length: U32 = 0, .data: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .resolved: Bool = false } { .data: null, .count: 0, .capacity: 0 }, .buffer_views: ArrayList 'C struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .buffer: U32 = 0, .byte_offset: U32 = 0, .byte_length: U32 = 0, .byte_stride: U32 = 0, .target: enum [Attr backing U16] { .none = 0, .array_buffer = 34962, .element_array_buffer = 34963 } = .none } { .data: null, .count: 0, .capacity: 0 }, .accessors: ArrayList 'C struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .buffer_view: opt U32 = null, .byte_offset: U32 = 0, .component_type: ComponentType = .f32, .normalized: Bool = false, .count: U32 = 0, .accessor_type: AccessorType = .scalar, .sparse: opt U32 = null, .has_min: Bool = false, .has_max: Bool = false, .min_vals: array 16 F32 = /op/repeat (array 16 F32) (array 1 F32 [/op/convert F32 0.0]) 16, .max_vals: array 16 F32 = /op/repeat (array 16 F32) (array 1 F32 [/op/convert F32 0.0]) 16 } { .data: null, .count: 0, .capacity: 0 }, .sparse_accessors: ArrayList 'C struct { .count: U32 = 0, .indices_buffer_view: U32 = 0, .indices_byte_offset: U32 = 0, .indices_component_type: ComponentType = .u16, .values_buffer_view: U32 = 0, .values_byte_offset: U32 = 0 } { .data: null, .count: 0, .capacity: 0 }, .samplers: ArrayList 'C struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .mag_filter: enum [Attr backing U16] { .unspecified = 0, .nearest = 9728, .linear = 9729, .nearest_mipmap_nearest = 9984, .linear_mipmap_nearest = 9985, .nearest_mipmap_linear = 9986, .linear_mipmap_linear = 9987 } = .unspecified, .min_filter: enum [Attr backing U16] { .unspecified = 0, .nearest = 9728, .linear = 9729, .nearest_mipmap_nearest = 9984, .linear_mipmap_nearest = 9985, .nearest_mipmap_linear = 9986, .linear_mipmap_linear = 9987 } = .unspecified, .wrap_s: enum [Attr backing U16] { .clamp_to_edge = 33071, .mirrored_repeat = 33648, .repeat = 10497 } = .repeat, .wrap_t: enum [Attr backing U16] { .clamp_to_edge = 33071, .mirrored_repeat = 33648, .repeat = 10497 } = .repeat } { .data: null, .count: 0, .capacity: 0 }, .images: ArrayList 'C struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .uri: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .mime_type: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .buffer_view: opt U32 = null, .data: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .resolved: Bool = false } { .data: null, .count: 0, .capacity: 0 }, .textures: ArrayList 'C struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .sampler: opt U32 = null, .source: opt U32 = null, .basisu_source: opt U32 = null } { .data: null, .count: 0, .capacity: 0 }, .materials: ArrayList 'C Material { .data: null, .count: 0, .capacity: 0 }, .meshes: ArrayList 'C struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .primitives: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .weights: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 } } { .data: null, .count: 0, .capacity: 0 }, .primitives: ArrayList 'C struct { .attributes: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .indices: opt U32 = null, .material: opt U32 = null, .mode: PrimitiveMode = .triangles, .targets: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 } } { .data: null, .count: 0, .capacity: 0 }, .primitive_attributes: ArrayList 'C struct { .semantic: AttributeSemantic = .custom, .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .accessor: U32 = 0 } { .data: null, .count: 0, .capacity: 0 }, .morph_targets: ArrayList 'C struct { .attributes: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 } } { .data: null, .count: 0, .capacity: 0 }, .morph_attributes: ArrayList 'C struct { .semantic: AttributeSemantic = .custom, .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .accessor: U32 = 0 } { .data: null, .count: 0, .capacity: 0 }, .weights: ArrayList 'C F32 { .data: null, .count: 0, .capacity: 0 }, .cameras: ArrayList 'C struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .kind: CameraKind = .perspective, .perspective: struct { .aspect_ratio: F32 = 0.0, .yfov: F32 = 0.785398, .zfar: F32 = 0.0, .znear: F32 = 0.1 } = struct { .aspect_ratio: F32 = 0.0, .yfov: F32 = 0.785398, .zfar: F32 = 0.0, .znear: F32 = 0.1 } { .aspect_ratio: 0.0, .yfov: 0.785398, .zfar: 0.0, .znear: 0.1 }, .orthographic: struct { .xmag: F32 = 1.0, .ymag: F32 = 1.0, .zfar: F32 = 100.0, .znear: F32 = 0.1 } = struct { .xmag: F32 = 1.0, .ymag: F32 = 1.0, .zfar: F32 = 100.0, .znear: F32 = 0.1 } { .xmag: 1.0, .ymag: 1.0, .zfar: 100.0, .znear: 0.1 } } { .data: null, .count: 0, .capacity: 0 }, .nodes: ArrayList 'C struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .trs: NodeTrs = NodeTrs { .translation: vec 3 F32 [0.0, 0.0, 0.0], .rotation: Quat { .v: vec 4 F32 [0.0, 0.0, 0.0, 1.0] }, .scale: vec 3 F32 [1.0, 1.0, 1.0] }, .has_matrix: Bool = false, .matrix: Mat4 = Mat4 { .cols: array 4 vec 4 F32 [vec 4 F32 [1.0, 0.0, 0.0, 0.0], vec 4 F32 [0.0, 1.0, 0.0, 0.0], vec 4 F32 [0.0, 0.0, 1.0, 0.0], vec 4 F32 [0.0, 0.0, 0.0, 1.0]] }, .children: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .parent: opt U32 = null, .mesh: opt U32 = null, .camera: opt U32 = null, .skin: opt U32 = null, .weights: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 } } { .data: null, .count: 0, .capacity: 0 }, .node_children: ArrayList 'C U32 { .data: null, .count: 0, .capacity: 0 }, .scenes: ArrayList 'C struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .nodes: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 } } { .data: null, .count: 0, .capacity: 0 }, .scene_nodes: ArrayList 'C U32 { .data: null, .count: 0, .capacity: 0 }, .skins: ArrayList 'C struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .inverse_bind_matrices: opt U32 = null, .skeleton: opt U32 = null, .joints: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 } } { .data: null, .count: 0, .capacity: 0 }, .skin_joints: ArrayList 'C U32 { .data: null, .count: 0, .capacity: 0 }, .animations: ArrayList 'C struct { .name: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .samplers: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 }, .channels: struct { .start: U32 = 0, .len: U32 = 0 } = struct { .start: U32 = 0, .len: U32 = 0 } { .start: 0, .len: 0 } } { .data: null, .count: 0, .capacity: 0 }, .anim_samplers: ArrayList 'C struct { .input: U32 = 0, .output: U32 = 0, .interpolation: Interpolation = .linear } { .data: null, .count: 0, .capacity: 0 }, .anim_channels: ArrayList 'C struct { .sampler: U32 = 0, .target_node: opt U32 = null, .target_path: AnimPath = .translation } { .data: null, .count: 0, .capacity: 0 }, .extensions_used: ArrayList 'C struct { .start: U32 = 0, .len: U32 = 0 } { .data: null, .count: 0, .capacity: 0 }, .extensions_required: ArrayList 'C struct { .start: U32 = 0, .len: U32 = 0 } { .data: null, .count: 0, .capacity: 0 } }, .vertices: Buffer GpuVertex = Buffer GpuVertex { .raw: RawBuffer { .storage_index: 0, .generation: 0 }, .len: 0 }, .skin_vertices: Buffer GpuSkinVertex = Buffer GpuSkinVertex { .raw: RawBuffer { .storage_index: 0, .generation: 0 }, .len: 0 }, .has_skin_buf: Bool = false, .indices: Buffer U32 = Buffer U32 { .raw: RawBuffer { .storage_index: 0, .generation: 0 }, .len: 0 }, .materials: Buffer GpuMaterial = Buffer GpuMaterial { .raw: RawBuffer { .storage_index: 0, .generation: 0 }, .len: 0 }, .vertices_bda: U64 = 0, .skin_vertices_bda: U64 = 0, .indices_bda: U64 = 0, .materials_bda: U64 = 0, .textures: ArrayList 'C Image = ArrayList 'C Image { .data: null, .count: 0, .capacity: 0 }, .texture_valid: ArrayList 'C Bool = ArrayList 'C Bool { .data: null, .count: 0, .capacity: 0 }, .primitives: ArrayList 'C GpuPrimitiveRange = ArrayList 'C GpuPrimitiveRange { .data: null, .count: 0, .capacity: 0 }, .bounds: GltfAabb = GltfAabb { .min: vec 3 F32 [1e+30, 1e+30, 1e+30], .max: vec 3 F32 [-1e+30, -1e+30, -1e+30] }, .static_buffer_bytes: U64 = 0 }
```

Immutable GPU-resident glTF 2.0 model owning `DEVICE_LOCAL` BDA mega-buffers and bindless textures.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.doc` | `GltfDocument 'C` | Parsed CPU glTF document retained for hierarchy/animation/skin evaluation. |
| `.vertices` | `Buffer GpuVertex` | Static `DEVICE_LOCAL` BDA vertex mega-buffer. |
| `.skin_vertices` | `Buffer GpuSkinVertex` | Optional static `DEVICE_LOCAL` BDA skin influence buffer (allocated only when skinned). |
| `.has_skin_buf` | `Bool` | `true` when `skin_vertices` was allocated. |
| `.indices` | `Buffer U32` | Static `DEVICE_LOCAL` BDA `U32` triangle index mega-buffer. |
| `.materials` | `Buffer GpuMaterial` | Static `DEVICE_LOCAL` BDA PBR material table. |
| `.vertices_bda` | `U64` | Cached 64-bit BDA handles for zero-overhead per-frame push constant assembly. |
| `.skin_vertices_bda` | `U64` |  |
| `.indices_bda` | `U64` |  |
| `.materials_bda` | `U64` |  |
| `.textures` | `ArrayList 'C Image` | Bindless Vulkan 1.3 textures uploaded from embedded/external glTF images. |
| `.texture_valid` | `ArrayList 'C Bool` | Whether each entry in `textures` holds a valid GPU image. |
| `.primitives` | `ArrayList 'C GpuPrimitiveRange` | Per-primitive offsets into the unified mega-buffers. |
| `.bounds` | `GltfAabb` | Rest-pose world-space bounding box. |
| `.static_buffer_bytes` | `U64` | Aggregate `DEVICE_LOCAL` static buffer bytes owned by this model. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `GpuModel` | Empty uninitialized model. |
| `uploadBytes` | `fun $RG: Region, gpu: ptr RG Gpu, $RC: Region, cmd: ptr RC CommandBuffer, $RI: Region, img_reg: ptr RI (CodecRegistry 'C), default_white: ImageHandle, default_normal: ImageHandle, default_sampler: SamplerHandle, $Rb: Region, bytes: str Rb, generate_mips: Bool -> GpuModel with [/host/Interop, /ctrl/Err, /mem/Read RG, /mem/Read RC, /mem/Write RC, /mem/Write RG, /mem/Read RI, /mem/Read Rb, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Parse `glb_bytes` (or `.gltf` JSON), decode & mipmap embedded textures, and upload all geometry and materials into `DEVICE_LOCAL` BDA mega-buffers using `cmd` (which must be reset/recording). |
| `deinit` | `fun $Rs: Region, self: ptr Rs GpuModel, $RG: Region, gpu: ptr RG Gpu -> () with [/host/Interop, /mem/Read Rs, /mem/Read RG, /mem/Write RG, /mem/Write Rs, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Destroy all `DEVICE_LOCAL` BDA buffers, bindless textures, and CPU metadata owned by this model. |
| `animationCount` | `fun $Rs: Region, self: ptr Rs GpuModel -> U32 with [/mem/Read Rs]` | Return animation clip count of the loaded model. |
| `animationName` | `fun $Rs: Region, self: ptr Rs GpuModel, anim_idx: U32 -> str 'C with [/mem/Read Rs, /mem/Read 'C]` | Borrow the UTF-8 name slice of `animations[anim_idx]`. |
| `stats` | `fun $Rs: Region, self: ptr Rs GpuModel, draws: U32, joints: U32 -> GltfGpuStats with [/mem/Read Rs]` | Snapshot static BDA addresses and buffer sizes for telemetry display. |

### `GpuPrimitiveRange`

```tess
GpuPrimitiveRange = GpuPrimitiveRange
```

Metadata locating one uploaded mesh primitive inside a `GpuModel`'s unified BDA mega-buffers.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.mesh_index` | `U32` | Source glTF mesh index. |
| `.prim_index` | `U32` | Source glTF primitive index within the mesh. |
| `.first_index` | `U32` | Starting index offset inside `GpuModel.indices`. |
| `.index_count` | `U32` | Number of triangulated indices (`triangles * 3`). |
| `.base_vertex` | `U32` | Base vertex offset inside `GpuModel.vertices`. |
| `.skin_vertex_offset` | `U32` | Base vertex offset inside `GpuModel.skin_vertices` when `is_skinned` is `true`. |
| `.material_index` | `U32` | Index into `GpuModel.materials`. |
| `.is_skinned` | `Bool` | `true` when this primitive has `JOINTS_0`/`WEIGHTS_0` skin influences. |
| `.double_sided` | `Bool` | `true` when the material disables back-face culling. |

### `GpuSceneUniform`

```tess
GpuSceneUniform = GpuSceneUniform
```

144-byte per-frame scene camera & lighting uniform stored in a persistently mapped BDA `RingBuffer`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.view_proj` | `Mat4` | Vulkan clip-space View-Projection matrix (`cols[0..3]`). |
| `.camera_pos` | `vec 4 F32` | World-space camera eye position `[x, y, z, exposure]`. |
| `.light_dir` | `vec 4 F32` | Normalized key directional light vector `[lx, ly, lz, intensity]`. |
| `.light_color` | `vec 4 F32` | Linear RGB key light color + fill light intensity in `.w`. |
| `.ambient_sky` | `vec 4 F32` | Upper hemisphere sky ambient RGB + rim light strength in `.w`. |
| `.ambient_ground` | `vec 4 F32` | Lower hemisphere ground bounce RGB + debug mode (`0=PBR`, `1=Normals`, `2=Albedo`). |

### `GpuSkinVertex`

```tess
GpuSkinVertex = GpuSkinVertex
```

32-byte static `DEVICE_LOCAL` BDA skinning influence record stored in `GpuModel.skin_vertices`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.joints` | `vec 4 U32` | Up to four joint indices relative to the draw's `skin_base` palette offset. |
| `.weights` | `vec 4 F32` | Corresponding four normalized skinning weights. |

### `GpuVertex`

```tess
GpuVertex = GpuVertex
```

64-byte static `DEVICE_LOCAL` BDA vertex stored in `GpuModel.vertices`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.position` | `vec 3 F32` | Local-space position `[x, y, z]`. |
| `.u` | `F32` | Primary texture coordinate U. |
| `.normal` | `vec 3 F32` | Local-space unit normal `[nx, ny, nz]`. |
| `.v` | `F32` | Primary texture coordinate V. |
| `.tangent` | `vec 4 F32` | Local-space tangent `[tx, ty, tz, w]` (`w` is bitangent handedness sign). |
| `.color` | `vec 4 F32` | Linear RGBA vertex color multiplier. |

### `GridPushConstants`

```tess
GridPushConstants = GridPushConstants
```

32-byte push constant root for the procedural ground stage grid shader.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.scene` | `ptr 'Device GpuSceneUniform` | Per-frame `GpuSceneUniform` device pointer. |
| `.ground_y` | `F32` | Ground plane Y elevation. |
| `.half_extent` | `F32` | Half-extent of the ground stage quad in world units. |
| `.grid_step` | `F32` | Grid cell spacing in world units. |
| `.pad` | `F32` | Reserved padding. |

### `Interpolation`

```tess
Interpolation = Interpolation
```

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.linear` | `0` |  |
| `.step` | `1` |  |
| `.cubic_spline` | `2` |  |

### `Material`

```tess
Material = Material
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.name` | `struct { .start: U32 = 0, .len: U32 = 0 }` |  |
| `.pbr` | `struct { .base_color_factor: vec 4 F32 = vec 4 F32 [1.0, 1.0, 1.0, 1.0], .base_color_texture: opt struct { .index: U32 = 0, .tex_coord: U32 = 0, .transform: struct { .present: Bool = false, .offset: vec 2 F32 = vec 2 F32 [0.0, 0.0], .rotation: F32 = 0.0, .scale: vec 2 F32 = vec 2 F32 [1.0, 1.0], .tex_coord: opt U32 = null } = struct { .present: Bool = false, .offset: vec 2 F32 = vec 2 F32 [0.0, 0.0], .rotation: F32 = 0.0, .scale: vec 2 F32 = vec 2 F32 [1.0, 1.0], .tex_coord: opt U32 = null } { .present: false, .offset: vec 2 F32 [0.0, 0.0], .rotation: 0.0, .scale: vec 2 F32 [1.0, 1.0], .tex_coord: null } } = null, .metallic_factor: F32 = 1.0, .roughness_factor: F32 = 1.0, .metallic_roughness_texture: opt struct { .index: U32 = 0, .tex_coord: U32 = 0, .transform: struct { .present: Bool = false, .offset: vec 2 F32 = vec 2 F32 [0.0, 0.0], .rotation: F32 = 0.0, .scale: vec 2 F32 = vec 2 F32 [1.0, 1.0], .tex_coord: opt U32 = null } = struct { .present: Bool = false, .offset: vec 2 F32 = vec 2 F32 [0.0, 0.0], .rotation: F32 = 0.0, .scale: vec 2 F32 = vec 2 F32 [1.0, 1.0], .tex_coord: opt U32 = null } { .present: false, .offset: vec 2 F32 [0.0, 0.0], .rotation: 0.0, .scale: vec 2 F32 [1.0, 1.0], .tex_coord: null } } = null }` |  |
| `.normal_texture` | `opt struct { .info: struct { .index: U32 = 0, .tex_coord: U32 = 0, .transform: struct { .present: Bool = false, .offset: vec 2 F32 = vec 2 F32 [0.0, 0.0], .rotation: F32 = 0.0, .scale: vec 2 F32 = vec 2 F32 [1.0, 1.0], .tex_coord: opt U32 = null } = struct { .present: Bool = false, .offset: vec 2 F32 = vec 2 F32 [0.0, 0.0], .rotation: F32 = 0.0, .scale: vec 2 F32 = vec 2 F32 [1.0, 1.0], .tex_coord: opt U32 = null } { .present: false, .offset: vec 2 F32 [0.0, 0.0], .rotation: 0.0, .scale: vec 2 F32 [1.0, 1.0], .tex_coord: null } } = struct { .index: U32 = 0, .tex_coord: U32 = 0, .transform: struct { .present: Bool = false, .offset: vec 2 F32 = vec 2 F32 [0.0, 0.0], .rotation: F32 = 0.0, .scale: vec 2 F32 = vec 2 F32 [1.0, 1.0], .tex_coord: opt U32 = null } = struct { .present: Bool = false, .offset: vec 2 F32 = vec 2 F32 [0.0, 0.0], .rotation: F32 = 0.0, .scale: vec 2 F32 = vec 2 F32 [1.0, 1.0], .tex_coord: opt U32 = null } { .present: false, .offset: vec 2 F32 [0.0, 0.0], .rotation: 0.0, .scale: vec 2 F32 [1.0, 1.0], .tex_coord: null } } { .index: 0, .tex_coord: 0, .transform: struct { .present: Bool = false, .offset: vec 2 F32 = vec 2 F32 [0.0, 0.0], .rotation: F32 = 0.0, .scale: vec 2 F32 = vec 2 F32 [1.0, 1.0], .tex_coord: opt U32 = null } { .present: false, .offset: vec 2 F32 [0.0, 0.0], .rotation: 0.0, .scale: vec 2 F32 [1.0, 1.0], .tex_coord: null } }, .scale: F32 = 1.0 }` |  |
| `.occlusion_texture` | `opt struct { .info: struct { .index: U32 = 0, .tex_coord: U32 = 0, .transform: struct { .present: Bool = false, .offset: vec 2 F32 = vec 2 F32 [0.0, 0.0], .rotation: F32 = 0.0, .scale: vec 2 F32 = vec 2 F32 [1.0, 1.0], .tex_coord: opt U32 = null } = struct { .present: Bool = false, .offset: vec 2 F32 = vec 2 F32 [0.0, 0.0], .rotation: F32 = 0.0, .scale: vec 2 F32 = vec 2 F32 [1.0, 1.0], .tex_coord: opt U32 = null } { .present: false, .offset: vec 2 F32 [0.0, 0.0], .rotation: 0.0, .scale: vec 2 F32 [1.0, 1.0], .tex_coord: null } } = struct { .index: U32 = 0, .tex_coord: U32 = 0, .transform: struct { .present: Bool = false, .offset: vec 2 F32 = vec 2 F32 [0.0, 0.0], .rotation: F32 = 0.0, .scale: vec 2 F32 = vec 2 F32 [1.0, 1.0], .tex_coord: opt U32 = null } = struct { .present: Bool = false, .offset: vec 2 F32 = vec 2 F32 [0.0, 0.0], .rotation: F32 = 0.0, .scale: vec 2 F32 = vec 2 F32 [1.0, 1.0], .tex_coord: opt U32 = null } { .present: false, .offset: vec 2 F32 [0.0, 0.0], .rotation: 0.0, .scale: vec 2 F32 [1.0, 1.0], .tex_coord: null } } { .index: 0, .tex_coord: 0, .transform: struct { .present: Bool = false, .offset: vec 2 F32 = vec 2 F32 [0.0, 0.0], .rotation: F32 = 0.0, .scale: vec 2 F32 = vec 2 F32 [1.0, 1.0], .tex_coord: opt U32 = null } { .present: false, .offset: vec 2 F32 [0.0, 0.0], .rotation: 0.0, .scale: vec 2 F32 [1.0, 1.0], .tex_coord: null } }, .strength: F32 = 1.0 }` |  |
| `.emissive_texture` | `opt struct { .index: U32 = 0, .tex_coord: U32 = 0, .transform: struct { .present: Bool = false, .offset: vec 2 F32 = vec 2 F32 [0.0, 0.0], .rotation: F32 = 0.0, .scale: vec 2 F32 = vec 2 F32 [1.0, 1.0], .tex_coord: opt U32 = null } = struct { .present: Bool = false, .offset: vec 2 F32 = vec 2 F32 [0.0, 0.0], .rotation: F32 = 0.0, .scale: vec 2 F32 = vec 2 F32 [1.0, 1.0], .tex_coord: opt U32 = null } { .present: false, .offset: vec 2 F32 [0.0, 0.0], .rotation: 0.0, .scale: vec 2 F32 [1.0, 1.0], .tex_coord: null } }` |  |
| `.emissive_factor` | `vec 3 F32` |  |
| `.emissive_strength` | `F32` |  |
| `.alpha_mode` | `AlphaMode` |  |
| `.alpha_cutoff` | `F32` |  |
| `.double_sided` | `Bool` |  |
| `.unlit` | `Bool` |  |

### `MosaicGltf`

```tess
MosaicGltf = newtype struct { .store_box: opt ptr 'C slice (GltfStore 'C) = null }
```

Scoped Layer 3 native glTF store owning a heap-pinned `/grout/gltf/GltfStore 'C`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.store_box` | `opt ptr 'C slice (GltfStore 'C)` | Heap-pinned `GltfStore 'C` (`1`-element slice so `PluginHost` pointers stay stable). |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun -> MosaicGltf with [/ctrl/Err, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Initialize a new `MosaicGltf` store. |
| `deinit` | `fun $R: Region, self: ptr R MosaicGltf -> () with [/mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Release all resident glTF documents and store allocations. |
| `storePtr` | `fun $R: Region, self: ptr R MosaicGltf -> ptr 'C (GltfStore 'C) with [/ctrl/Err, /mem/Read R]` | Borrow a stable pointer to the underlying `GltfStore 'C` (for `PluginHost.attachGltfs`). |
| `run` | `fun $R: Region, self: ptr R MosaicGltf, $Out: Type, $Rest: Row, body: (fun -> Out with [GroutGltf, ...Rest]) -> Out with [/ctrl/Err, /mem/Read R, Alloc 'C, /mem/Read 'C, /mem/Write 'C, ...Rest]` | Discharge `GroutGltf` operations directly against this host `GltfStore 'C`. |
| `activeCount` | `fun $R: Region, self: ptr R MosaicGltf -> U32 with [/mem/Read R, /mem/Read 'C]` | Return the number of currently resident glTF documents in the store. |

### `NodeTrs`

```tess
NodeTrs = NodeTrs
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.translation` | `vec 3 F32` |  |
| `.rotation` | `Quat` |  |
| `.scale` | `vec 3 F32` |  |

### `OrbitCamera`

```tess
OrbitCamera = newtype struct { .target: vec 3 F32 = vec 3 F32 [0.0, 1.0, 0.0], .yaw: F32 = 0.45, .pitch: F32 = 0.28, .distance: F32 = 4.0, .fov_y: F32 = 0.785398, .auto_orbit: Bool = true, .home_target: vec 3 F32 = vec 3 F32 [0.0, 1.0, 0.0], .home_distance: F32 = 4.0 }
```

Smooth spherical orbit camera tailored for Vulkan 1.3 clip space (Y-down, Z `[0, 1]`).

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.target` | `vec 3 F32` | World-space focus target `[x, y, z]`. |
| `.yaw` | `F32` | Azimuth yaw angle in radians. |
| `.pitch` | `F32` | Elevation pitch angle in radians (`[-1.4, 1.4]`). |
| `.distance` | `F32` | Distance from `target`. |
| `.fov_y` | `F32` | Vertical field of view in radians. |
| `.auto_orbit` | `Bool` | Auto-turntable angular velocity (rad/s) when `auto_orbit` is enabled. |
| `.home_target` | `vec 3 F32` | Default framing target used by `reset ()`. |
| `.home_distance` | `F32` | Default framing distance used by `reset ()`. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `frameBounds` | `fun $Rs: Region, self: ptr Rs OrbitCamera, aabb: GltfAabb -> () with [/mem/Read Rs, /mem/Write Rs]` | Frame the camera cleanly around world-space bounding box `aabb`. |
| `reset` | `fun $Rs: Region, self: ptr Rs OrbitCamera -> () with [/mem/Read Rs, /mem/Write Rs]` | Reset camera back to its framed home orbit. |
| `dragOrbit` | `fun $Rs: Region, self: ptr Rs OrbitCamera, dx: F32, dy: F32 -> () with [/mem/Read Rs, /mem/Write Rs]` | Apply mouse drag deltas `(dx, dy)` in pixels to orbit yaw/pitch. |
| `dragPan` | `fun $Rs: Region, self: ptr Rs OrbitCamera, dx: F32, dy: F32 -> () with [/mem/Read Rs, /mem/Write Rs]` | Apply right-mouse pan deltas `(dx, dy)` in pixels relative to camera right/up vectors. |
| `zoom` | `fun $Rs: Region, self: ptr Rs OrbitCamera, scroll_y: F32 -> () with [/mem/Read Rs, /mem/Write Rs]` | Apply mouse wheel zoom step `scroll_y`. |
| `tick` | `fun $Rs: Region, self: ptr Rs OrbitCamera, dt: F32 -> () with [/mem/Read Rs, /mem/Write Rs]` | Advance auto-orbit turntable by `dt` seconds. |
| `eyePosition` | `fun $Rs: Region, self: ptr Rs OrbitCamera -> vec 3 F32 with [/mem/Read Rs]` | Compute current world-space camera eye position. |
| `viewProjMatrix` | `fun $Rs: Region, self: ptr Rs OrbitCamera, aspect: F32 -> Mat4 with [/mem/Read Rs]` | Compute Vulkan 1.3 clip-space View-Projection matrix (Y-flipped for Vulkan NDC, depth `[0, 1]`). |

### `PrimitiveMode`

```tess
PrimitiveMode = PrimitiveMode
```

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.points` | `0` |  |
| `.lines` | `1` |  |
| `.line_loop` | `2` |  |
| `.line_strip` | `3` |  |
| `.triangles` | `4` |  |
| `.triangle_strip` | `5` |  |
| `.triangle_fan` | `6` |  |

## Constants

### `gltf_shader`

```tess
gltf_shader : Module
```

### `mat_flag_alpha_mask`

```tess
mat_flag_alpha_mask : U32
```

Material flag bit: alpha cutout (`alpha_mode == .mask`).

### `mat_flag_base_tex`

```tess
mat_flag_base_tex : U32
```

Material flag bit: material has a valid `base_color_tex`.

### `mat_flag_double_sided`

```tess
mat_flag_double_sided : U32
```

Material flag bit: `double_sided`.

### `mat_flag_emissive_tex`

```tess
mat_flag_emissive_tex : U32
```

Material flag bit: material has a valid `emissive_tex`.

### `mat_flag_mr_tex`

```tess
mat_flag_mr_tex : U32
```

Material flag bit: material has a valid `mr_tex` (G=roughness, B=metallic).

### `mat_flag_normal_tex`

```tess
mat_flag_normal_tex : U32
```

Material flag bit: material has a valid tangent-space `normal_tex`.

### `mat_flag_occlusion_tex`

```tess
mat_flag_occlusion_tex : U32
```

Material flag bit: material has a valid `occlusion_tex` (R=AO).

### `mat_flag_unlit`

```tess
mat_flag_unlit : U32
```

Material flag bit: `KHR_materials_unlit`.

### `max_gltf_docs`

```tess
max_gltf_docs : USize
```

### `mosaic_gltf_shader`

```tess
mosaic_gltf_shader : Shader struct { .scene: ptr 'Device struct { .view_proj: Mat4 = Mat4 { .cols: array 4 vec 4 F32 [vec 4 F32 [1.0, 0.0, 0.0, 0.0], vec 4 F32 [0.0, 1.0, 0.0, 0.0], vec 4 F32 [0.0, 0.0, 1.0, 0.0], vec 4 F32 [0.0, 0.0, 0.0, 1.0]] }, .camera_pos: vec 4 F32 = vec 4 F32 [0.0, 1.5, 4.0, 1.0], .light_dir: vec 4 F32 = vec 4 F32 [0.55, 0.78, 0.42, 2.8], .light_color: vec 4 F32 = vec 4 F32 [1.0, 0.97, 0.92, 0.55], .ambient_sky: vec 4 F32 = vec 4 F32 [0.34, 0.44, 0.62, 0.22], .ambient_ground: vec 4 F32 = vec 4 F32 [0.11, 0.12, 0.15, 0.0] }, .draws: ptr 'Device buffer struct { .model: Mat4 = Mat4 { .cols: array 4 vec 4 F32 [vec 4 F32 [1.0, 0.0, 0.0, 0.0], vec 4 F32 [0.0, 1.0, 0.0, 0.0], vec 4 F32 [0.0, 0.0, 1.0, 0.0], vec 4 F32 [0.0, 0.0, 0.0, 1.0]] }, .normal_mat: Mat4 = Mat4 { .cols: array 4 vec 4 F32 [vec 4 F32 [1.0, 0.0, 0.0, 0.0], vec 4 F32 [0.0, 1.0, 0.0, 0.0], vec 4 F32 [0.0, 0.0, 1.0, 0.0], vec 4 F32 [0.0, 0.0, 0.0, 1.0]] }, .first_index: U32 = 0, .base_vertex: U32 = 0, .material_index: U32 = 0, .skin_base: U32 = 4294967295, .skin_vertex_offset: U32 = 0, .pad0: U32 = 0, .pad1: U32 = 0, .pad2: U32 = 0, .color_tint: vec 4 F32 = vec 4 F32 [1.0, 1.0, 1.0, 0.0] }, .vertices: ptr 'Device buffer GpuVertex, .skin_vertices: ptr 'Device buffer GpuSkinVertex, .indices: ptr 'Device buffer U32, .materials: ptr 'Device buffer struct [Attr scalar true] { .base_color_factor: vec 4 F32 = vec 4 F32 [1.0, 1.0, 1.0, 1.0], .emissive_factor: vec 3 F32 = vec 3 F32 [0.0, 0.0, 0.0], .metallic_factor: F32 = 0.0, .roughness_factor: F32 = 0.7, .alpha_cutoff: F32 = 0.5, .normal_scale: F32 = 1.0, .occlusion_strength: F32 = 1.0, .base_color_tex: ImageHandle = ImageHandle.fromIndex 0, .mr_tex: ImageHandle = ImageHandle.fromIndex 0, .normal_tex: ImageHandle = ImageHandle.fromIndex 0, .emissive_tex: ImageHandle = ImageHandle.fromIndex 0, .occlusion_tex: ImageHandle = ImageHandle.fromIndex 0, .sampler: SamplerHandle = SamplerHandle.fromIndex 0, .flags: U32 = 0, .pad: U32 = 0 }, .joints: ptr 'Device buffer Mat4, .flags: U32 = 0, .pad: U32 = 0 } (fun erase Nat, erase Nat -> Type. if N == 0. if M == 0. buffer Image2D else if N == 0. if M == 1. buffer Sampler else () else () else if N == 0. if M == 1. buffer Sampler else () else ()) (fun erase Nat, erase Nat -> Bool. if N == 0. if M == 0. true else if N == 0. if M == 1. true else false else false else if N == 0. if M == 1. true else false else false) (fun erase enum [Attr backing U8] { .vertex = 0, .fragment = 1, .compute = 2 } -> Bool. if a == .vertex. true else if a == .fragment. true else if a == .compute. false else false)
```

Inline `.spirv64` BDA + bindless PBR metallic-roughness shader with hardware GPU skeletal skinning.

### `renderer`

```tess
renderer : Module
```

### `stage_grid_shader`

```tess
stage_grid_shader : Shader struct { .scene: ptr 'Device struct { .view_proj: Mat4 = Mat4 { .cols: array 4 vec 4 F32 [vec 4 F32 [1.0, 0.0, 0.0, 0.0], vec 4 F32 [0.0, 1.0, 0.0, 0.0], vec 4 F32 [0.0, 0.0, 1.0, 0.0], vec 4 F32 [0.0, 0.0, 0.0, 1.0]] }, .camera_pos: vec 4 F32 = vec 4 F32 [0.0, 1.5, 4.0, 1.0], .light_dir: vec 4 F32 = vec 4 F32 [0.55, 0.78, 0.42, 2.8], .light_color: vec 4 F32 = vec 4 F32 [1.0, 0.97, 0.92, 0.55], .ambient_sky: vec 4 F32 = vec 4 F32 [0.34, 0.44, 0.62, 0.22], .ambient_ground: vec 4 F32 = vec 4 F32 [0.11, 0.12, 0.15, 0.0] }, .ground_y: F32 = 0.0, .half_extent: F32 = 12.0, .grid_step: F32 = 1.0, .pad: F32 = 0.0 } (fun erase Nat, erase Nat -> Type. ()) (fun erase Nat, erase Nat -> Bool. false) (fun erase enum [Attr backing U8] { .vertex = 0, .fragment = 1, .compute = 2 } -> Bool. if a == .vertex. true else if a == .fragment. true else if a == .compute. false else false)
```

Procedural anti-aliased ground stage grid inline `.spirv64` shader for 3D model viewers.

### `types`

```tess
types : Module
```

### `unskinned_sentinel`

```tess
unskinned_sentinel : U32
```

Sentinel `skin_base` value indicating an unskinned draw call (`0xFFFF_FFFF`).

## Functions

### `animationDuration`

```tess
animationDuration : fun
    RScratch: Region
    $Rd: Region
    $Rdoc: Region
    doc: ptr Rd (GltfDocument Rdoc)
    anim_idx: U32
-> F32
    with [
        /ctrl/Err
        /mem/Read RScratch
        /mem/Read Rdoc
        /mem/Write RScratch
        /mem/Read Rd
        Alloc RScratch
    ]
```

### `encodeGlb`

```tess
encodeGlb : fun
    R: Region
    $Rd: Region
    $Rdoc: Region
    doc: ptr Rd (GltfDocument Rdoc)
-> ArrayList R U8
    with [
        /ctrl/Err
        /mem/Read R
        /mem/Read Rdoc
        /mem/Write R
        /mem/Read Rd
        Alloc R
    ]
```

### `encodeGltfJson`

```tess
encodeGltfJson : fun
    R: Region
    $Rd: Region
    $Rdoc: Region
    doc: ptr Rd (GltfDocument Rdoc)
-> ArrayList R U8
    with [
        /ctrl/Err
        /mem/Read R
        /mem/Read Rdoc
        /mem/Write R
        /mem/Read Rd
        Alloc R
    ]
```

### `evaluateSceneBounds`

```tess
evaluateSceneBounds : fun
    RScratch: Region
    $Rd: Region
    $Rdoc: Region
    doc: ptr Rd (GltfDocument Rdoc)
    $Rp: Region
    $Rpose: Region
    pose: ptr Rp (GltfPose Rpose)
-> GltfAabb
    with [
        /ctrl/Err
        /mem/Read RScratch
        /mem/Read Rdoc
        /mem/Write RScratch
        /mem/Read Rd
        Alloc RScratch
        /mem/Read Rp
        /mem/Read Rpose
    ]
```

### `evaluateSceneTransforms`

```tess
evaluateSceneTransforms : fun
    R: Region
    $Rd: Region
    $Rdoc: Region
    doc: ptr Rd (GltfDocument Rdoc)
    scene_idx: opt U32 = null
-> GltfPose R
    with [
        /ctrl/Err
        /mem/Read R
        /mem/Read Rdoc
        /mem/Write R
        /mem/Read Rd
        Alloc R
    ]
```

### `evaluateSkinMatrices`

```tess
evaluateSkinMatrices : fun
    R: Region
    $Rd: Region
    $Rdoc: Region
    doc: ptr Rd (GltfDocument Rdoc)
    $Rp: Region
    $Rpose: Region
    pose: ptr Rp (GltfPose Rpose)
    skin_idx: U32
    mesh_node_idx: opt U32 = null
-> GltfSkinPalette R
    with [
        /ctrl/Err
        /mem/Read R
        /mem/Read Rdoc
        /mem/Write R
        /mem/Read Rd
        Alloc R
        /mem/Read Rp
        /mem/Read Rpose
    ]
```

### `extractPrimitiveGeometry`

```tess
extractPrimitiveGeometry : fun
    R: Region
    $Rd: Region
    $Rdoc: Region
    doc: ptr Rd (GltfDocument Rdoc)
    mesh_idx: U32
    prim_idx: U32
-> GltfMeshData R
    with [
        /ctrl/Err
        /mem/Read R
        /mem/Read Rdoc
        /mem/Write R
        /mem/Read Rd
        Alloc R
    ]
```

### `isGlb`

```tess
isGlb : fun $R: Region, bytes: str R -> Bool with [/mem/Read R]
```

### `parseAuto`

```tess
parseAuto : fun R: Region, $Rb: Region, bytes: str Rb -> GltfDocument R
    with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read Rb, Alloc R]
```

### `parseGlb`

```tess
parseGlb : fun R: Region, $Rb: Region, bytes: str Rb -> GltfDocument R
    with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read Rb, Alloc R]
```

### `parseGltf`

```tess
parseGltf : fun R: Region, $Rj: Region, json_bytes: str Rj -> GltfDocument R
    with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read Rj, Alloc R]
```

### `parseGltfWithResolver`

```tess
parseGltfWithResolver : fun
    R: Region
    $Rj: Region
    json_bytes: str Rj
    $Rest: Row
    resolver: (fun str R -> opt (ArrayList R U8) with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R, ...Rest])
-> GltfDocument R
    with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read Rj, Alloc R, ...Rest]
```

### `runWithGltfStore`

```tess
runWithGltfStore : fun
    $Rs: Region
    $Rm: Region
    st: ptr Rs (GltfStore Rm)
    $Out: Type
    $Rest: Row
    body: (fun -> Out with [GroutGltf, ...Rest])
-> Out
    with [
        /mem/Read Rs
        /mem/Write Rs
        /mem/Read Rm
        /mem/Write Rm
        Alloc Rm
        ...Rest
    ]
```

### `sampleAnimation`

```tess
sampleAnimation : fun
    RScratch: Region
    $Rd: Region
    $Rdoc: Region
    doc: ptr Rd (GltfDocument Rdoc)
    anim_idx: U32
    time_sec: F32
    looping: Bool
    $Rp: Region
    $R: Region
    pose: ptr Rp (GltfPose R)
-> ()
    with [
        /ctrl/Err
        /mem/Read RScratch
        /mem/Read Rdoc
        /mem/Write RScratch
        /mem/Read Rd
        Alloc RScratch
        /mem/Read R
        /mem/Read Rp
        /mem/Write R
    ]
```


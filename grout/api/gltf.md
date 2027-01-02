# Module `/grout/gltf`

Layer 2 freestanding glTF 2.0 and GLB v2 parsing, geometry processing, scene/skin/animation
evaluation, writing, and multi-host boundary module (`/grout/gltf`).

Provides:
- Flat, single-deinit `GltfDocument R`, full glTF 2.0 enums/PBR/camera/skin/animation data model, and generational `GltfId`
- Pure-Tess RFC 4648 Base64 codec, `data:` URI parser, and relative URI normalization (`base64`)
- Validating glTF 2.0 JSON and GLB v2 binary parser (`parseGlb`, `parseGltf`, `parseGltfWithResolver`, `parseAuto`) with `KHR_texture_transform`, `KHR_materials_unlit`, `KHR_materials_emissive_strength`, and `KHR_texture_basisu`
- Complete accessor decoding (`I8`/`U8`/`I16`/`U16`/`U32`/`F32`, normalized integers, interleaved `byteStride`, sparse accessors)
- Mesh geometry extraction, strip/fan triangulation, automatic smooth normal & Lengyel tangent generation, morph targets, and CPU linear-blend skinning
- Scene hierarchy evaluation, TRS <-> `Mat4` decomposition, camera projection, joint inverse-bind palettes, and `STEP`/`LINEAR`/`CUBICSPLINE` animation sampling
- Ergonomic `GltfBuilder R` and spec-compliant `.glb`/`.gltf` writers (`encodeGlb`, `encodeGltfJson`)
- First-class bridges for `/grout/image` (sRGB/linear inference + mipmaps), `/grout/ecs` (`spawnSceneIntoWorld`), `/grout/gfx` (`gltf_pbr_shader`), generational `GltfStore R`, and compiler-lowered `GroutGltf` (`"grout.gltf"`).

| Item | Kind | Summary |
| --- | --- | --- |
| [`Accessor`](#accessor) | Type | Typed view into a `BufferView` (or zero-filled/sparse virtual array). |
| [`AccessorType`](#accessortype) | Type | glTF 2.0 accessor element dimensionality. |
| [`AlphaMode`](#alphamode) | Type | glTF 2.0 material alpha rendering mode. |
| [`AnimPath`](#animpath) | Type | Target property animated by a glTF 2.0 animation channel. |
| [`Animation`](#animation) | Type | Named keyframe animation clip. |
| [`AnimationChannel`](#animationchannel) | Type | Binding from an `AnimationSampler` to a specific node and transform/weight path. |
| [`AnimationSampler`](#animationsampler) | Type | Keyframe timestamp and output value accessor pair inside an `Animation`. |
| [`AttributeSemantic`](#attributesemantic) | Type | Recognized glTF 2.0 vertex attribute semantics. |
| [`Buffer`](#buffer) | Type | Binary buffer record in a glTF 2.0 document. |
| [`BufferTarget`](#buffertarget) | Type | Optional GPU buffer binding target hint on a glTF buffer view. |
| [`BufferView`](#bufferview) | Type | Contiguous slice of a glTF `Buffer` with optional interleaved element stride. |
| [`ByteSpan`](#bytespan) | Type | Contiguous byte span referencing raw binary data in `GltfDocument.bin_data`. |
| [`Camera`](#camera) | Type | glTF 2.0 camera definition. |
| [`CameraKind`](#camerakind) | Type | glTF 2.0 camera projection kind. |
| [`CameraOrthographic`](#cameraorthographic) | Type | Orthographic camera parameters. |
| [`CameraPerspective`](#cameraperspective) | Type | Perspective camera parameters. |
| [`ComponentType`](#componenttype) | Type | glTF 2.0 accessor component scalar storage type matching WebGL/OpenGL enum codes. |
| [`DataUriHeader`](#datauriheader) | Type | Parsed header of a `data:[<mediatype>][;base64],<payload>` URI. |
| [`FilterMode`](#filtermode) | Type | glTF 2.0 sampler magnification/minification filter mode. |
| [`GltfAabb`](#gltfaabb) | Type | Axis-aligned 3D bounding box. |
| [`GltfBatchVertex`](#gltfbatchvertex) | Type | 32-byte `std140` vertex entry inside `GltfDrawBatchUniform`. |
| [`GltfBuilder`](#gltfbuilder) | Type | Ergonomic builder for programmatically constructing glTF 2.0 scenes and exporting `.glb` or `.gltf`. |
| [`GltfCameraRef`](#gltfcameraref) | Type | Component linking an ECS entity to a camera in a loaded glTF document. |
| [`GltfDocument`](#gltfdocument) | Type | Flat, single-deinit parsed glTF 2.0 document allocated in region `R`. |
| [`GltfDrawBatchUniform`](#gltfdrawbatchuniform) | Type | 12,544-byte `std140` uniform batch block (256-byte aligned, <= 16 KiB WebGL2 UBO minimum) carrying draw/material uniforms plus up to 128 triangles (384 vertices). |
| [`GltfDrawHeader`](#gltfdrawheader) | Type | 256-byte `std140` per-draw transform, material, and lighting header at the start of `GltfDrawBatchUniform`. |
| [`GltfEcsHandles`](#gltfecshandles) | Type | Pre-registered ECS component and relation handle bundle for `/grout/gltf` scenes. |
| [`GltfId`](#gltfid) | Type | Generational 32-bit handle identifying a host-resident glTF document inside `GltfStore` (`0` is invalid). |
| [`GltfImage`](#gltfimage) | Type | Embedded or external image asset referenced by glTF textures. |
| [`GltfLocalTransform`](#gltflocaltransform) | Type | Local transform component for a spawned glTF scene node. |
| [`GltfMaterialPacked`](#gltfmaterialpacked) | Type | Compact 64-byte C-ABI material summary transferred across `"grout.gltf"` boundary calls. |
| [`GltfMeshData`](#gltfmeshdata) | Type | Unpacked, triangulated geometry for one glTF `MeshPrimitive`. |
| [`GltfMeshRef`](#gltfmeshref) | Type | Component linking an ECS entity to a mesh (and optional skin) in a loaded glTF document. |
| [`GltfNodeName`](#gltfnodename) | Type | Short UTF-8 node name component attached to spawned glTF entities. |
| [`GltfPackedVertex`](#gltfpackedvertex) | Type | Compact 64-byte C-ABI render vertex transferred across `"grout.gltf"` boundary calls. |
| [`GltfPose`](#gltfpose) | Type | Evaluated per-node local TRS, local matrices, world matrices, and morph weights for a document. |
| [`GltfSkinPalette`](#gltfskinpalette) | Type | Evaluated joint skinning matrices (`inv(meshWorld) * jointWorld * inverseBindMatrix`) for one skin. |
| [`GltfStore`](#gltfstore) | Type | Host-side glTF 2.0 store managing generational `GltfId` handles in region `R`. |
| [`GltfVertex`](#gltfvertex) | Type | Full unpacked vertex produced by `extractPrimitiveGeometry`. |
| [`GltfWorldTransform`](#gltfworldtransform) | Type | World-space 4x4 transform component propagated from `GltfLocalTransform` down `ChildOf` trees. |
| [`GroutGltf`](#groutgltf) | Effect | Compiler-lowered boundary effect (`"grout.gltf"`) enabling Wasm mods to offload `.glb`/`.gltf` parsing, geometry unpacking, skeletal animation/skinning, and embedded image extraction to the host `GltfStore`. |
| [`IndexSpan`](#indexspan) | Type | Contiguous index range referencing a flat array inside `GltfDocument`. |
| [`Interpolation`](#interpolation) | Type | glTF 2.0 animation sampler interpolation algorithm. |
| [`Material`](#material) | Type | Complete glTF 2.0 material definition including standard Khronos PBR extensions. |
| [`Mesh`](#mesh) | Type | Named collection of `MeshPrimitive`s and optional default morph target weights. |
| [`MeshPrimitive`](#meshprimitive) | Type | Single renderable geometry primitive within a glTF `Mesh`. |
| [`MorphTarget`](#morphtarget) | Type | Morph target delta attribute range on a `MeshPrimitive`. |
| [`Node`](#node) | Type | Scene graph node in a glTF 2.0 document. |
| [`NodeTrs`](#nodetrs) | Type | Local decomposed translation, unit quaternion rotation, and scale transform. |
| [`NormalTextureInfo`](#normaltextureinfo) | Type | Normal map texture reference with scalar normal strength. |
| [`OcclusionTextureInfo`](#occlusiontextureinfo) | Type | Ambient occlusion texture reference with scalar strength. |
| [`PbrMetallicRoughness`](#pbrmetallicroughness) | Type | Core glTF 2.0 PBR metallic-roughness material parameters. |
| [`PrimitiveAttribute`](#primitiveattribute) | Type | One vertex attribute binding on a `MeshPrimitive` or `MorphTarget`. |
| [`PrimitiveMode`](#primitivemode) | Type | glTF 2.0 primitive rendering topology mode. |
| [`Sampler`](#sampler) | Type | Texture sampler filtering and wrapping configuration. |
| [`Scene`](#scene) | Type | Root scene listing top-level node indices. |
| [`Skin`](#skin) | Type | Skeletal skin binding joint nodes and optional inverse bind matrices. |
| [`SparseAccessor`](#sparseaccessor) | Type | Sparse override storage attached to a glTF `Accessor`. |
| [`StrSpan`](#strspan) | Type | Contiguous byte span referencing a UTF-8 string in `GltfDocument.strings`. |
| [`Texture`](#texture) | Type | glTF texture binding an image source and optional sampler. |
| [`TextureInfo`](#textureinfo) | Type | Reference to a glTF texture and UV coordinate set. |
| [`TextureTransform`](#texturetransform) | Type | UV transform from the `KHR_texture_transform` extension. |
| [`WrapMode`](#wrapmode) | Type | glTF 2.0 texture coordinate wrapping mode. |
| [`accessor`](#accessor-1) | Constant | Bounds-checked typed accessor and sparse-override reader submodule. |
| [`accessorComponentCount`](#accessorcomponentcount) | Function | Return the number of scalar components per element for `at`. |
| [`accessorElementByteSize`](#accessorelementbytesize) | Function | Return the packed byte size of one element of `(at, ct)`, accounting for glTF matrix column padding. |
| [`accessorTypeFromStr`](#accessortypefromstr) | Function | Parse a glTF accessor `"type"` string into `AccessorType`. |
| [`accessorTypeName`](#accessortypename) | Function | Return the canonical glTF `"type"` string for `at`. |
| [`animationDuration`](#animationduration) | Function | Compute the total duration in seconds of `animations[anim_idx]` across all its samplers. |
| [`applyMorphTargets`](#applymorphtargets) | Function | Apply weighted morph target deltas (`POSITION`/`NORMAL`/`TANGENT`) of `prim` onto `verts` in place. |
| [`applySkinning`](#applyskinning) | Function | Apply 4-bone CPU linear-blend skinning using `joint_matrices` from `src_verts` into `dst_verts`. |
| [`base64`](#base64) | Constant | Pure-Tess Base64 codec, `data:` URI parser, and relative URI path helper submodule. |
| [`cameraProjectionMat4`](#cameraprojectionmat4) | Function | Compute a Vulkan/WebGPU `[0, 1]`-depth right-handed projection matrix for `cam`. |
| [`componentByteSize`](#componentbytesize) | Function | Return byte size of one scalar component of `ct`. |
| [`componentTypeFromU32`](#componenttypefromu32) | Function | Convert a numeric glTF `componentType` code into `ComponentType`, or `null` when unknown. |
| [`composeTrsMat4`](#composetrsmat4) | Function | Compose a glTF local transform matrix `T * R * S` from `trs`. |
| [`contract`](#contract) | Constant | Compiler-lowered `GroutGltf` boundary effect and portable `/grout/gfx` PBR shader submodule. |
| [`decodeBase64`](#decodebase64) | Function | Decode RFC 4648 Base64 text into a newly allocated `ArrayList R U8`. |
| [`decodeBase64Into`](#decodebase64into) | Function | Decode RFC 4648 Base64 text (ignoring ASCII whitespace) into `out`, unwinding `/ctrl/Err` on invalid input. |
| [`decodeDataUriInto`](#decodedatauriinto) | Function | Decode the payload of a `data:` URI into `out` and return its parsed `DataUriHeader`. |
| [`decodeGltfImage`](#decodegltfimage) | Function | Decode `images[img_idx]` via `registry`, tagging the inferred color space and optionally generating a full mipmap chain when the decoded image has only 1 mip level. |
| [`decomposeMat4`](#decomposemat4) | Function | Decompose a column-major affine 4x4 matrix `m` into `NodeTrs` (handling negative-determinant reflection). |
| [`ecs_bridge`](#ecs_bridge) | Constant | `/grout/ecs` scene hierarchy spawning and transform propagation bridge submodule. |
| [`encodeBase64`](#encodebase64) | Function | Encode raw `bytes` as RFC 4648 Base64 into a newly allocated `ArrayList R U8`. |
| [`encodeBase64Into`](#encodebase64into) | Function | Encode raw `bytes` as RFC 4648 Base64 directly into `out`. |
| [`encodeGlb`](#encodeglb) | Function | Encode any `GltfDocument` into a spec-compliant 4-byte-aligned binary GLB v2 container. |
| [`encodeGltfJson`](#encodegltfjson) | Function | Encode any `GltfDocument` into a self-contained `.gltf` JSON document with Base64 `data:` URI buffer. |
| [`evaluateSceneBounds`](#evaluatescenebounds) | Function | Compute the world-space bounding box of all meshes referenced by nodes in `scenes[scene_idx]`. |
| [`evaluateSceneTransforms`](#evaluatescenetransforms) | Function | Allocate and evaluate a `GltfPose R` for `scene_idx` (or the default scene) at rest pose. |
| [`evaluateSkinMatrices`](#evaluateskinmatrices) | Function | Evaluate joint skinning matrices (`inv(meshWorld) * jointWorld * inverseBindMatrix`) for `skins[skin_idx]`. |
| [`extractPrimitiveGeometry`](#extractprimitivegeometry) | Function | Unpack `meshes[mesh_idx].primitives[prim_idx]` into unified `GltfMeshData R` with triangulated indices, tight `GltfAabb`, and synthesized normals/tangents when absent. |
| [`generateNormals`](#generatenormals) | Function | Compute smooth area-weighted vertex normals in place from triangle `indices` and vertex positions. |
| [`generateTangents`](#generatetangents) | Function | Compute orthogonal Lengyel/MikkTSpace-style vertex tangents `(tx, ty, tz, w)` in place. |
| [`geometry`](#geometry) | Constant | Mesh geometry unpacking, triangulation, normal/tangent synthesis, morphing, and CPU skinning submodule. |
| [`glb_chunk_bin`](#glb_chunk_bin) | Constant | Little-endian GLB binary buffer chunk type (`"BIN\0"`). |
| [`glb_chunk_json`](#glb_chunk_json) | Constant | Little-endian GLB JSON chunk type (`"JSON"`). |
| [`glb_magic`](#glb_magic) | Constant | Little-endian GLB v2 header magic (`"glTF"`). |
| [`glb_version`](#glb_version) | Constant | Supported GLB container version (`2`). |
| [`gltf_batch_max_tris`](#gltf_batch_max_tris) | Constant | Maximum triangles packed into one `std140` `GltfDrawBatchUniform` chunk (`384` vertices). |
| [`gltf_batch_max_verts`](#gltf_batch_max_verts) | Constant | Maximum vertices packed into one `std140` `GltfDrawBatchUniform` chunk (`128 * 3`). |
| [`gltf_none`](#gltf_none) | Constant | Sentinel index indicating an absent optional glTF index in packed/ABI records. |
| [`gltf_pbr_shader`](#gltf_pbr_shader) | Constant | Portable inline `.spirv32` metallic-roughness PBR shader compatible with Vulkan, WebGPU (WGSL), and WebGL2 (GLSL ES 300). |
| [`image_bridge`](#image_bridge) | Constant | `/grout/image` texture decoding, color-space inference, and mipmap bridge submodule. |
| [`inferImageColorSpace`](#inferimagecolorspace) | Function | Infer the appropriate `/grout/image/ColorSpace` for `images[img_idx]` from material usage. |
| [`initPose`](#initpose) | Function | Initialize a `GltfPose R` from the rest transforms and default morph weights of `doc`. |
| [`isDataUri`](#isdatauri) | Function | Return `true` when `uri` starts with `"data:"`. |
| [`isGlb`](#isglb) | Function | Return `true` when `bytes` begins with the 12-byte GLB v2 magic `"glTF"`. |
| [`loadAssetGltf`](#loadassetgltf) | Function | Parse an `/grout/asset/AssetBytes` view through `GroutGltf`. |
| [`mat4Inverse`](#mat4inverse) | Function | Compute the inverse of a general 4x4 matrix `m`, returning `null` when singular. |
| [`mat4ToCols`](#mat4tocols) | Function | Convert a column-major `/math/Mat4` into `array 4 (vec 4 F32)` for `GltfDrawHeader`. |
| [`max_gltf_docs`](#max_gltf_docs) | Constant | Maximum number of concurrently resident glTF documents in a `GltfStore`. |
| [`module_version`](#module_version) | Constant | Version tag of the `/grout/gltf` module contract. |
| [`packVertex`](#packvertex) | Function | Pack a `GltfVertex` into the compact 64-byte C-ABI `GltfPackedVertex` layout. |
| [`parseAuto`](#parseauto) | Function | Auto-detect GLB v2 binary container vs `.gltf` JSON and parse into a validated `GltfDocument R`. |
| [`parseDataUriHeader`](#parsedatauriheader) | Function | Parse a `data:` URI header into its MIME type, base64 flag, and payload slice. |
| [`parseGlb`](#parseglb) | Function | Parse a binary GLB v2 container into a validated `GltfDocument R`. |
| [`parseGltf`](#parsegltf) | Function | Parse a standalone `.gltf` JSON document (resolving inline `data:` URIs without external file I/O). |
| [`parseGltfWithResolver`](#parsegltfwithresolver) | Function | Parse a standalone `.gltf` JSON document with an external URI resolver callback (for `.bin` & images). |
| [`parser`](#parser) | Constant | Validating glTF 2.0 JSON and GLB v2 parser submodule. |
| [`percentDecodeInto`](#percentdecodeinto) | Function | Percent-decode `%XX` escapes in `src` directly into `out`. |
| [`quatSlerp`](#quatslerp) | Function | Shortest-arc spherical linear interpolation (`slerp`) between unit quaternions `a` and `b`. |
| [`readAccessorFloats`](#readaccessorfloats) | Function | Read all elements of accessor `acc_idx` as flat `F32` components (`count * component_count` floats), including zero-filled missing `bufferView`s and sparse accessor overrides. |
| [`readColorsRgba`](#readcolorsrgba) | Function | Read a `COLOR_0` accessor (`VEC3` RGB promoted to `alpha = 1.0`, or `VEC4` RGBA). |
| [`readHostMaterial`](#readhostmaterial) | Function | Helper reading a `GltfMaterialPacked` from `GroutGltf` for `(id, mat_idx)`. |
| [`readHostNodeMatrix`](#readhostnodematrix) | Function | Helper reading the evaluated world `Mat4` from `GroutGltf` for `(id, node_idx)`. |
| [`readHostSceneBounds`](#readhostscenebounds) | Function | Helper reading the evaluated world `GltfAabb` from `GroutGltf` for `id`. |
| [`readIndicesU32`](#readindicesu32) | Function | Read a `SCALAR` index accessor (`U8`, `U16`, or `U32`) into an `ArrayList R U32`. |
| [`readJointsU16`](#readjointsu16) | Function | Read a `JOINTS_0` `VEC4` accessor (`U8` or `U16`) into 4-element `U16` arrays. |
| [`readMat4Array`](#readmat4array) | Function | Read a `MAT4` accessor into column-major `/math/Mat4` values. |
| [`readScalarsF32`](#readscalarsf32) | Function | Read a `SCALAR` accessor as `F32` values. |
| [`readVec2Array`](#readvec2array) | Function | Read a `VEC2` accessor into an `ArrayList R /math/Vec2`. |
| [`readVec3Array`](#readvec3array) | Function | Read a `VEC3` accessor into an `ArrayList R /math/Vec3`. |
| [`readVec4Array`](#readvec4array) | Function | Read a `VEC4` accessor into an `ArrayList R /math/Vec4`. |
| [`readWeights`](#readweights) | Function | Read a `WEIGHTS_0` `VEC4` accessor (`F32`, normalized `U8`, or normalized `U16`) and normalize non-zero rows. |
| [`registerGltfComponents`](#registergltfcomponents) | Function | Register all standard glTF scene components and the exclusive `"ChildOf"` relation on `world`. |
| [`resetPose`](#resetpose) | Function | Reset `pose` back to the authored rest transforms and default morph weights of `doc`. |
| [`resolveRelativeUri`](#resolverelativeuri) | Function | Join a base directory path (e.g. `"models/hero"` or `"res://models"`) with a relative glTF URI. |
| [`runWithGltfStore`](#runwithgltfstore) | Function | Discharge `GroutGltf` directly against a freestanding `GltfStore Rm` (zero `/host/Interop`). |
| [`sampleAnimation`](#sampleanimation) | Function | Sample `animations[anim_idx]` at `time_sec` into `pose` (caller should follow with `updateWorldTransforms`). |
| [`scene`](#scene-1) | Constant | Scene transforms, camera projections, skeletal skin palettes, and animation sampling submodule. |
| [`spawnSceneIntoWorld`](#spawnsceneintoworld) | Function | Spawn all nodes of `scenes[scene_idx]` (or the default scene) into `world` with `ChildOf` links. |
| [`store`](#store) | Constant | Host-side generational `GltfStore R` and `AssetServer` loader submodule. |
| [`syncGltfWorldTransforms`](#syncgltfworldtransforms) | Function | Recompute `GltfWorldTransform` from `GltfLocalTransform` down `ChildOf` trees rooted at `roots`. |
| [`types`](#types) | Constant | Core glTF 2.0 data model, generational `GltfId`, `GltfDocument R`, and evaluation output types submodule. |
| [`updateWorldTransforms`](#updateworldtransforms) | Function | Iteratively propagate local transforms into world matrices across `scenes[scene_idx]` (or all roots). |
| [`uploadHostGltfImageToGfx`](#uploadhostgltfimagetogfx) | Function | Decode embedded image `(id, img_idx)` from `GroutGltf` through `GroutImage` and upload to `GroutGfx`. |
| [`writer`](#writer) | Constant | glTF 2.0 / GLB v2 binary & JSON writer and `GltfBuilder R` submodule. |

## Effects

### `GroutGltf`

```tess
GroutGltf = effect
```

Compiler-lowered boundary effect (`"grout.gltf"`) enabling Wasm mods to offload `.glb`/`.gltf`
parsing, geometry unpacking, skeletal animation/skinning, and embedded image extraction to the host `GltfStore`.

**Operations**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `parseBytes` | `fun $R: Region, str R -> GltfId with [/mem/Read R]` | Auto-detect `.glb` or `.gltf` bytes and parse into a host `GltfId` (`invalid` on error). |
| `unload` | `fun GltfId -> ()` | Release host glTF document `id`. |
| `sceneCount` | `fun GltfId -> U32` | Return scene count of `id`. |
| `defaultScene` | `fun GltfId -> U32` | Return default scene index (`0` if none explicitly set). |
| `nodeCount` | `fun GltfId -> U32` | Return node count of `id`. |
| `meshCount` | `fun GltfId -> U32` | Return mesh count of `id`. |
| `primitiveCount` | `fun GltfId, U32 -> U32` | Return primitive count of `meshes[mesh_idx]`. |
| `materialCount` | `fun GltfId -> U32` | Return material count of `id`. |
| `imageCount` | `fun GltfId -> U32` | Return image count of `id`. |
| `skinCount` | `fun GltfId -> U32` | Return skin count of `id`. |
| `animationCount` | `fun GltfId -> U32` | Return animation clip count of `id`. |
| `primitiveMaterial` | `fun GltfId, U32, U32 -> I32` | Return material index of `(mesh_idx, prim_idx)`, or `-1` when untextured/default. |
| `primitiveVertexCount` | `fun GltfId, U32, U32 -> U32` | Return unpacked vertex count of `(mesh_idx, prim_idx)`. |
| `primitiveIndexCount` | `fun GltfId, U32, U32 -> U32` | Return triangulated `U32` index count of `(mesh_idx, prim_idx)`. |
| `readPrimitiveVertices` | `fun GltfId, U32, U32, $R: Region, str R -> U32 with [/mem/Write R]` | Copy packed `GltfPackedVertex` bytes (64 B/vertex) of `(mesh_idx, prim_idx)` into `dst`, returning bytes written. |
| `readPrimitiveIndices` | `fun GltfId, U32, U32, $R: Region, str R -> U32 with [/mem/Write R]` | Copy triangulated little-endian `U32` index bytes of `(mesh_idx, prim_idx)` into `dst`, returning bytes written. |
| `readSceneBounds` | `fun GltfId, $R: Region, str R -> Bool with [/mem/Write R]` | Write 24 bytes (`min[3], max[3]` `F32`) of the current evaluated scene AABB into `dst`. |
| `readMaterial` | `fun GltfId, U32, $R: Region, str R -> Bool with [/mem/Write R]` | Write `GltfMaterialPacked` bytes for `materials[mat_idx]` into `dst`. |
| `imageByteLen` | `fun GltfId, U32 -> U32` | Return byte length of embedded image `img_idx` (`0` if invalid/unresolved). |
| `readImageBytes` | `fun GltfId, U32, $R: Region, str R -> U32 with [/mem/Write R]` | Copy raw PNG/JPEG/BMP/KTX2 bytes of `images[img_idx]` into `dst`, returning bytes copied. |
| `animationDuration` | `fun GltfId, U32 -> F32` | Return duration in seconds of `animations[anim_idx]`. |
| `evaluatePose` | `fun GltfId, U32, I32, F32, Bool -> Bool` | Evaluate rest (`anim_idx < 0`) or animated pose at `time_sec` on `scenes[scene_idx]`. |
| `nodeMesh` | `fun GltfId, U32 -> I32` | Return mesh index attached to `nodes[node_idx]`, or `-1` if none. |
| `nodeSkin` | `fun GltfId, U32 -> I32` | Return skin index attached to `nodes[node_idx]`, or `-1` if none. |
| `readNodeWorldMatrix` | `fun GltfId, U32, $R: Region, str R -> Bool with [/mem/Write R]` | Copy 64 bytes (column-major `Mat4`) of the evaluated world matrix of `nodes[node_idx]` into `dst`. |
| `readSkinnedPrimitiveVertices` | `fun GltfId, U32, U32, $R: Region, str R -> U32 with [/mem/Write R]` | Evaluate morphing + skeletal skinning for `(node_idx, prim_idx)` and copy packed `GltfPackedVertex` bytes into `dst`. |

## Types

### `Accessor`

```tess
Accessor = Accessor
```

Typed view into a `BufferView` (or zero-filled/sparse virtual array).

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.name` | `IndexSpan` | Optional accessor name. |
| `.buffer_view` | `opt U32` | Optional index into `GltfDocument.buffer_views` (`null` means zero-initialized base data). |
| `.byte_offset` | `U32` | Starting byte offset relative to `buffer_view`. |
| `.component_type` | `ComponentType` | Scalar storage type. |
| `.normalized` | `Bool` | Whether integer components are normalized to `[0, 1]` or `[-1, 1]`. |
| `.count` | `U32` | Number of elements in the accessor. |
| `.accessor_type` | `AccessorType` | Element dimensionality (`SCALAR`, `VEC2..4`, `MAT2..4`). |
| `.sparse` | `opt U32` | Optional index into `GltfDocument.sparse_accessors`. |
| `.has_min` | `Bool` | Whether `min_vals` was specified in JSON. |
| `.has_max` | `Bool` | Whether `max_vals` was specified in JSON. |
| `.min_vals` | `array 16 F32` | Per-component minimum values (up to 16 components). |
| `.max_vals` | `array 16 F32` | Per-component maximum values (up to 16 components). |

### `AccessorType`

```tess
AccessorType = AccessorType
```

glTF 2.0 accessor element dimensionality.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.scalar` | `0` | Single scalar component (`1`). |
| `.vec2` | `1` | Two-component vector (`2`). |
| `.vec3` | `2` | Three-component vector (`3`). |
| `.vec4` | `3` | Four-component vector (`4`). |
| `.mat2` | `4` | 2x2 column-major matrix (`4`). |
| `.mat3` | `5` | 3x3 column-major matrix (`9`). |
| `.mat4` | `6` | 4x4 column-major matrix (`16`). |

### `AlphaMode`

```tess
AlphaMode = AlphaMode
```

glTF 2.0 material alpha rendering mode.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.opaque` | `0` | Fully opaque material ignoring alpha (`"OPAQUE"`). |
| `.mask` | `1` | Binary alpha cutout using `alpha_cutoff` (`"MASK"`). |
| `.blend` | `2` | Standard alpha transparency blending (`"BLEND"`). |

### `AnimPath`

```tess
AnimPath = AnimPath
```

Target property animated by a glTF 2.0 animation channel.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.translation` | `0` | Node local translation (`Vec3`). |
| `.rotation` | `1` | Node local unit quaternion rotation (`Vec4` xyzw). |
| `.scale` | `2` | Node local non-uniform scale (`Vec3`). |
| `.weights` | `3` | Morph target weight vector (`F32[]`). |

### `Animation`

```tess
Animation = Animation
```

Named keyframe animation clip.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.name` | `IndexSpan` | Optional animation clip name. |
| `.samplers` | `IndexSpan` | Range into `GltfDocument.anim_samplers`. |
| `.channels` | `IndexSpan` | Range into `GltfDocument.anim_channels`. |

### `AnimationChannel`

```tess
AnimationChannel = AnimationChannel
```

Binding from an `AnimationSampler` to a specific node and transform/weight path.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.sampler` | `U32` | Sampler index relative to the owning `Animation.samplers`. |
| `.target_node` | `opt U32` | Optional target node index (`null` channels are ignored per glTF 2.0 spec). |
| `.target_path` | `AnimPath` | Animated property path (`.translation`, `.rotation`, `.scale`, `.weights`). |

### `AnimationSampler`

```tess
AnimationSampler = AnimationSampler
```

Keyframe timestamp and output value accessor pair inside an `Animation`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.input` | `U32` | Scalar `F32` timestamp accessor index (strictly increasing seconds). |
| `.output` | `U32` | Output value accessor index. |
| `.interpolation` | `Interpolation` | Interpolation algorithm (`.linear`, `.step`, `.cubic_spline`). |

### `AttributeSemantic`

```tess
AttributeSemantic = AttributeSemantic
```

Recognized glTF 2.0 vertex attribute semantics.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.position` | `0` | Vertex position (`POSITION`). |
| `.normal` | `1` | Vertex normal (`NORMAL`). |
| `.tangent` | `2` | Vertex tangent with bitangent sign (`TANGENT`). |
| `.texcoord_0` | `3` | Primary texture coordinate set (`TEXCOORD_0`). |
| `.texcoord_1` | `4` | Secondary texture coordinate set (`TEXCOORD_1`). |
| `.color_0` | `5` | Primary vertex color set (`COLOR_0`). |
| `.joints_0` | `6` | Primary skin joint indices (`JOINTS_0`). |
| `.weights_0` | `7` | Primary skin joint weights (`WEIGHTS_0`). |
| `.custom` | `8` | Other or application-specific custom attribute. |

### `Buffer`

```tess
Buffer = Buffer
```

Binary buffer record in a glTF 2.0 document.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.name` | `IndexSpan` | Optional buffer name in `GltfDocument.strings`. |
| `.uri` | `IndexSpan` | Optional URI string in `GltfDocument.strings`. |
| `.byte_length` | `U32` | Declared byte length of the buffer. |
| `.data` | `IndexSpan` | Resolved byte payload span in `GltfDocument.bin_data`. |
| `.resolved` | `Bool` | Whether `data` was resolved (GLB BIN chunk, `data:` URI, or external URI resolver). |

### `BufferTarget`

```tess
BufferTarget = BufferTarget
```

Optional GPU buffer binding target hint on a glTF buffer view.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.none` | `0` | Unspecified buffer target (`0`). |
| `.array_buffer` | `34962` | Vertex attribute buffer (`34962`). |
| `.element_array_buffer` | `34963` | Element index buffer (`34963`). |

### `BufferView`

```tess
BufferView = BufferView
```

Contiguous slice of a glTF `Buffer` with optional interleaved element stride.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.name` | `IndexSpan` | Optional buffer view name. |
| `.buffer` | `U32` | Index into `GltfDocument.buffers`. |
| `.byte_offset` | `U32` | Starting byte offset inside the referenced buffer. |
| `.byte_length` | `U32` | Byte length of the view. |
| `.byte_stride` | `U32` | Interleaved stride in bytes (`0` means tightly packed). |
| `.target` | `BufferTarget` | Optional WebGL/OpenGL buffer target hint. |

### `ByteSpan`

```tess
ByteSpan = IndexSpan
```

Contiguous byte span referencing raw binary data in `GltfDocument.bin_data`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.start` | `U32` | Starting byte offset in `GltfDocument.bin_data`. |
| `.len` | `U32` | Byte length of the binary range. |

### `Camera`

```tess
Camera = Camera
```

glTF 2.0 camera definition.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.name` | `IndexSpan` | Optional camera name. |
| `.kind` | `CameraKind` | Projection mode (`.perspective` or `.orthographic`). |
| `.perspective` | `CameraPerspective` | Perspective parameters (active when `kind == .perspective`). |
| `.orthographic` | `CameraOrthographic` | Orthographic parameters (active when `kind == .orthographic`). |

### `CameraKind`

```tess
CameraKind = CameraKind
```

glTF 2.0 camera projection kind.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.perspective` | `0` | Perspective projection (`"perspective"`). |
| `.orthographic` | `1` | Orthographic projection (`"orthographic"`). |

### `CameraOrthographic`

```tess
CameraOrthographic = CameraOrthographic
```

Orthographic camera parameters.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.xmag` | `F32` | Horizontal half-width magnification (`xmag`). |
| `.ymag` | `F32` | Vertical half-height magnification (`ymag`). |
| `.zfar` | `F32` | Far clipping plane distance. |
| `.znear` | `F32` | Near clipping plane distance. |

### `CameraPerspective`

```tess
CameraPerspective = CameraPerspective
```

Perspective camera parameters.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.aspect_ratio` | `F32` | Optional viewport aspect ratio (`width / height`; `0.0` means derive from viewport). |
| `.yfov` | `F32` | Vertical field of view in radians. |
| `.zfar` | `F32` | Optional far clipping plane distance (`0.0` means infinite far plane). |
| `.znear` | `F32` | Near clipping plane distance (`> 0`). |

### `ComponentType`

```tess
ComponentType = ComponentType
```

glTF 2.0 accessor component scalar storage type matching WebGL/OpenGL enum codes.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.i8` | `5120` | Signed 8-bit integer (`5120`). |
| `.u8` | `5121` | Unsigned 8-bit integer (`5121`). |
| `.i16` | `5122` | Signed 16-bit integer (`5122`). |
| `.u16` | `5123` | Unsigned 16-bit integer (`5123`). |
| `.u32` | `5125` | Unsigned 32-bit integer (`5125`). |
| `.f32` | `5126` | 32-bit IEEE 754 floating-point (`5126`). |

### `DataUriHeader`

```tess
DataUriHeader : fun R: Region -> Type
```

Parsed header of a `data:[<mediatype>][;base64],<payload>` URI.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.mime_type` | `str R` | Media type slice (empty when omitted). |
| `.is_base64` | `Bool` | `true` when `;base64` encoding was declared. |
| `.payload` | `str R` | Encoded payload slice following the first comma. |

### `FilterMode`

```tess
FilterMode = FilterMode
```

glTF 2.0 sampler magnification/minification filter mode.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.unspecified` | `0` | Unspecified host default (`0`). |
| `.nearest` | `9728` | Point sampling (`9728`). |
| `.linear` | `9729` | Linear filtering (`9729`). |
| `.nearest_mipmap_nearest` | `9984` | Nearest texel from nearest mip level (`9984`). |
| `.linear_mipmap_nearest` | `9985` | Linear texel from nearest mip level (`9985`). |
| `.nearest_mipmap_linear` | `9986` | Nearest texel interpolated across mip levels (`9986`). |
| `.linear_mipmap_linear` | `9987` | Trilinear mipmap filtering (`9987`). |

### `GltfAabb`

```tess
GltfAabb = newtype struct { .min: vec 3 F32 = vec 3 F32 [1e+30, 1e+30, 1e+30], .max: vec 3 F32 = vec 3 F32 [-1e+30, -1e+30, -1e+30] }
```

Axis-aligned 3D bounding box.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.min` | `vec 3 F32` | Minimum corner `[x, y, z]`. |
| `.max` | `vec 3 F32` | Maximum corner `[x, y, z]`. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `GltfAabb` | Empty inverted bounding box ready for point expansion. |
| `isValid` | `fun self: GltfAabb -> Bool` | Return `true` when at least one point has been included. |
| `expandPoint` | `fun $Rs: Region, self: ptr Rs GltfAabb, p: vec 3 F32 -> () with [/mem/Read Rs, /mem/Write Rs]` | Expand this AABB in place to enclose point `p`. |
| `expandAabb` | `fun $Rs: Region, self: ptr Rs GltfAabb, other: GltfAabb -> () with [/mem/Read Rs, /mem/Write Rs]` | Expand this AABB in place to enclose `other` (no-op if `other` is empty). |
| `center` | `fun self: GltfAabb -> vec 3 F32` | Return the center point of the AABB (`[0, 0, 0]` when empty). |
| `extents` | `fun self: GltfAabb -> vec 3 F32` | Return the half-extents of the AABB (`[0, 0, 0]` when empty). |
| `radius` | `fun self: GltfAabb -> F32` | Return the bounding sphere radius around `center ()`. |
| `transform` | `fun self: GltfAabb, m: Mat4 -> GltfAabb` | Return a new AABB enclosing all 8 corners of `self` transformed by `m`. |

### `GltfBatchVertex`

```tess
GltfBatchVertex = GltfBatchVertex
```

32-byte `std140` vertex entry inside `GltfDrawBatchUniform`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.pos_u` | `vec 4 F32` | Local position `[x, y, z]` and primary texture U coordinate. |
| `.norm_v` | `vec 4 F32` | Local normal `[nx, ny, nz]` and primary texture V coordinate. |

### `GltfBuilder`

```tess
GltfBuilder : fun R: Region -> Type
```

Ergonomic builder for programmatically constructing glTF 2.0 scenes and exporting `.glb` or `.gltf`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.doc` | `GltfDocument R` | Underlying document being assembled. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun -> GltfBuilder R with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R]` | Initialize an empty `GltfBuilder R` with one backing binary buffer. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (GltfBuilder R) -> () with [/mem/Read Rs, /mem/Write Rs, Alloc R]` | Release all builder allocations. |
| `addBufferView` | `fun $Rs: Region, self: ptr Rs (GltfBuilder R), $Rb: Region, bytes: str Rb, target: BufferTarget, byte_stride: U32 -> U32 with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Rb, Alloc R]` | Append raw 4-byte-aligned bytes to the builder's BIN chunk and return a new `BufferView` index. |
| `addFloatAccessor` | `fun $Rs: Region, self: ptr Rs (GltfBuilder R), at: AccessorType, $Rf: Region, floats: ptr Rf slice F32, target: BufferTarget -> U32 with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Rf, Alloc R]` | Append a typed `F32` slice as a new accessor, recording accurate min/max bounds. |
| `addIndexAccessor` | `fun $Rs: Region, self: ptr Rs (GltfBuilder R), $Ri: Region, indices: ptr Ri slice U32 -> U32 with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Ri, Alloc R]` | Append `U32` indices as a `SCALAR` `U32` accessor. |
| `addMesh` | `fun $Rs: Region, self: ptr Rs (GltfBuilder R), $Rn: Region, name: str Rn, $Rv: Region, verts: ptr Rv slice GltfVertex, $Ri: Region, indices: ptr Ri slice U32, material: opt U32, include_uv0: Bool, include_joints: Bool -> U32 with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Rn, Alloc R, /mem/Read Ri, /mem/Read Rv]` | Add a single-primitive mesh from `GltfVertex` and `U32` triangle indices, returning its mesh index. |
| `addImageBytes` | `fun $Rs: Region, self: ptr Rs (GltfBuilder R), $Rn: Region, name: str Rn, $Rm: Region, mime_type: str Rm, $Rb: Region, bytes: str Rb -> U32 with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Rn, Alloc R, /mem/Read Rb, /mem/Read Rm]` | Embed encoded image bytes (`"image/png"`, `"image/jpeg"`, `"image/ktx2"`) and return its image index. |
| `addSampler` | `fun $Rs: Region, self: ptr Rs (GltfBuilder R), samp: Sampler -> U32 with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Add a texture sampler and return its sampler index. |
| `addTexture` | `fun $Rs: Region, self: ptr Rs (GltfBuilder R), image_idx: U32, sampler_idx: opt U32 -> U32 with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Add a texture referencing `image_idx` and optional `sampler_idx`, returning its texture index. |
| `addMaterial` | `fun $Rs: Region, self: ptr Rs (GltfBuilder R), $Rn: Region, name: str Rn, $Rm: Region, mat: ptr Rm Material -> U32 with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Rn, Alloc R, /mem/Read Rm]` | Add a PBR `Material` with `name`, returning its material index. |
| `addCamera` | `fun $Rs: Region, self: ptr Rs (GltfBuilder R), $Rn: Region, name: str Rn, cam: Camera -> U32 with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Rn, Alloc R]` | Add a `Camera` with `name`, returning its camera index. |
| `addNodeWithChildren` | `fun $Rs: Region, self: ptr Rs (GltfBuilder R), $Rn: Region, name: str Rn, trs: NodeTrs, mesh: opt U32, camera: opt U32, skin: opt U32, $Rc: Region, children: ptr Rc slice U32 -> U32 with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Rn, Alloc R, /mem/Read Rc]` | Add a scene node with `name`, local `trs`, optional `mesh`/`camera`/`skin`, and child indices. |
| `addNode` | `fun $Rs: Region, self: ptr Rs (GltfBuilder R), $Rn: Region, name: str Rn, trs: NodeTrs, mesh: opt U32, camera: opt U32, skin: opt U32 -> U32 with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Rn, Alloc R]` | Add a leaf scene node with `name`, local `trs`, and optional `mesh`/`camera`/`skin`. |
| `addScene` | `fun $Rs: Region, self: ptr Rs (GltfBuilder R), $Rn: Region, name: str Rn, $Rr: Region, roots: ptr Rr slice U32 -> U32 with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Rn, Alloc R, /mem/Read Rr]` | Add a root `Scene` referencing `roots`, setting it as the default scene if none is set. |
| `addSkin` | `fun $Rs: Region, self: ptr Rs (GltfBuilder R), $Rn: Region, name: str Rn, $Rj: Region, joints: ptr Rj slice U32, ibm_accessor: opt U32, skeleton: opt U32 -> U32 with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Rn, Alloc R, /mem/Read Rj]` | Add a skeletal `Skin` with `joints` and optional `inverse_bind_matrices` accessor. |
| `addAnimation` | `fun $Rs: Region, self: ptr Rs (GltfBuilder R), $Rn: Region, name: str Rn, $Rsa: Region, samplers: ptr Rsa slice AnimationSampler, $Rch: Region, channels: ptr Rch slice AnimationChannel -> U32 with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Rn, Alloc R, /mem/Read Rch, /mem/Read Rsa]` | Add a keyframe `Animation` with `samplers` and `channels`, returning its animation index. |
| `buildGlb` | `fun $Rs: Region, self: ptr Rs (GltfBuilder R) -> ArrayList R U8 with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, Alloc R]` | Finalize and serialize the built document into a binary GLB v2 byte buffer. |
| `buildGltfJson` | `fun $Rs: Region, self: ptr Rs (GltfBuilder R) -> ArrayList R U8 with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, Alloc R]` | Finalize and serialize the built document into a self-contained `.gltf` JSON byte buffer. |

### `GltfCameraRef`

```tess
GltfCameraRef = GltfCameraRef
```

Component linking an ECS entity to a camera in a loaded glTF document.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.gltf_id` | `GltfId` | Host `GltfId` (or `GltfId.invalid` for standalone documents). |
| `.camera_index` | `U32` | Zero-based index into `GltfDocument.cameras`. |

### `GltfDocument`

```tess
GltfDocument : fun R: Region -> Type
```

Flat, single-deinit parsed glTF 2.0 document allocated in region `R`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.asset_version` | `IndexSpan` | Asset format version string (e.g. `"2.0"`). |
| `.asset_generator` | `IndexSpan` | Optional asset generator string. |
| `.asset_copyright` | `IndexSpan` | Optional asset copyright string. |
| `.default_scene` | `opt U32` | Optional default scene index (`scene` property in glTF root). |
| `.strings` | `ArrayList R U8` | Flat UTF-8 string pool backing all `StrSpan` fields. |
| `.bin_data` | `ArrayList R U8` | Flat binary payload pool backing all resolved `ByteSpan` ranges. |
| `.buffers` | `ArrayList R Buffer` | Binary buffer descriptors. |
| `.buffer_views` | `ArrayList R BufferView` | Buffer view descriptors. |
| `.accessors` | `ArrayList R Accessor` | Typed accessors. |
| `.sparse_accessors` | `ArrayList R SparseAccessor` | Sparse accessor overrides. |
| `.samplers` | `ArrayList R Sampler` | Texture samplers. |
| `.images` | `ArrayList R GltfImage` | Embedded or external image descriptors. |
| `.textures` | `ArrayList R Texture` | Texture bindings. |
| `.materials` | `ArrayList R Material` | PBR materials. |
| `.meshes` | `ArrayList R Mesh` | Named meshes. |
| `.primitives` | `ArrayList R MeshPrimitive` | Flattened mesh primitives. |
| `.primitive_attributes` | `ArrayList R PrimitiveAttribute` | Flattened primitive attribute bindings. |
| `.morph_targets` | `ArrayList R MorphTarget` | Flattened morph target descriptors. |
| `.morph_attributes` | `ArrayList R PrimitiveAttribute` | Flattened morph target delta attribute bindings. |
| `.weights` | `ArrayList R F32` | Flattened default mesh and node morph weights. |
| `.cameras` | `ArrayList R Camera` | Cameras. |
| `.nodes` | `ArrayList R Node` | Scene graph nodes. |
| `.node_children` | `ArrayList R U32` | Flattened child node index lists. |
| `.scenes` | `ArrayList R Scene` | Root scenes. |
| `.scene_nodes` | `ArrayList R U32` | Flattened scene root node index lists. |
| `.skins` | `ArrayList R Skin` | Skeletal skins. |
| `.skin_joints` | `ArrayList R U32` | Flattened skin joint node index lists. |
| `.animations` | `ArrayList R Animation` | Named animation clips. |
| `.anim_samplers` | `ArrayList R AnimationSampler` | Flattened animation samplers. |
| `.anim_channels` | `ArrayList R AnimationChannel` | Flattened animation channels. |
| `.extensions_used` | `ArrayList R IndexSpan` | Declared `extensionsUsed` names. |
| `.extensions_required` | `ArrayList R IndexSpan` | Declared `extensionsRequired` names. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `GltfDocument R` | Empty unparsed glTF document with zero heap allocations. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (GltfDocument R) -> () with [/mem/Read Rs, /mem/Write Rs, Alloc R]` | Release all flat arena buffers owned by this document. |
| `strSlice` | `fun $Rs: Region, self: ptr Rs (GltfDocument R), span: IndexSpan -> str R with [/mem/Read Rs]` | Borrow the UTF-8 string slice referenced by `span`. |
| `byteSlice` | `fun $Rs: Region, self: ptr Rs (GltfDocument R), span: IndexSpan -> str R with [/mem/Read Rs]` | Borrow the raw binary slice referenced by `span`. |
| `bufferBytes` | `fun $Rs: Region, self: ptr Rs (GltfDocument R), buf_idx: U32 -> str R with [/ctrl/Err, /mem/Read R, /mem/Read Rs]` | Borrow the resolved byte slice for buffer `buf_idx`, unwinding `/ctrl/Err` if unresolved or out of range. |
| `bufferViewBytes` | `fun $Rs: Region, self: ptr Rs (GltfDocument R), bv_idx: U32 -> str R with [/ctrl/Err, /mem/Read R, /mem/Read Rs]` | Borrow the byte slice of `buffer_views[bv_idx]`, bounds-checked against its backing buffer. |
| `imageBytes` | `fun $Rs: Region, self: ptr Rs (GltfDocument R), img_idx: U32 -> str R with [/ctrl/Err, /mem/Read R, /mem/Read Rs]` | Borrow the encoded image bytes for `images[img_idx]` (via `bufferView` or resolved `data`), or empty slice if unresolved. |
| `meshPrimitives` | `fun $Rs: Region, self: ptr Rs (GltfDocument R), mesh_idx: U32 -> ptr R slice MeshPrimitive with [/ctrl/Err, /mem/Read R, /mem/Read Rs]` | Borrow the slice of primitives belonging to `meshes[mesh_idx]`. |
| `primitiveAttrs` | `fun $Rs: Region, self: ptr Rs (GltfDocument R), prim: MeshPrimitive -> ptr R slice PrimitiveAttribute with [/mem/Read Rs]` | Borrow the vertex attribute bindings of `prim`. |
| `findPrimitiveAttr` | `fun $Rs: Region, self: ptr Rs (GltfDocument R), prim: MeshPrimitive, sem: AttributeSemantic -> opt U32 with [/mem/Read R, /mem/Read Rs]` | Look up the accessor index for a standard `AttributeSemantic` on `prim`, or `null` if absent. |
| `primitiveMorphTargets` | `fun $Rs: Region, self: ptr Rs (GltfDocument R), prim: MeshPrimitive -> ptr R slice MorphTarget with [/mem/Read Rs]` | Borrow the morph target descriptors of `prim`. |
| `morphTargetAttrs` | `fun $Rs: Region, self: ptr Rs (GltfDocument R), mt: MorphTarget -> ptr R slice PrimitiveAttribute with [/mem/Read Rs]` | Borrow the attribute bindings of a `MorphTarget`. |
| `nodeChildren` | `fun $Rs: Region, self: ptr Rs (GltfDocument R), $Rn: Region, node: ptr Rn Node -> ptr R slice U32 with [/mem/Read Rs, /mem/Read Rn]` | Borrow the child node index slice for `node`. |
| `sceneNodes` | `fun $Rs: Region, self: ptr Rs (GltfDocument R), scene_idx: U32 -> ptr R slice U32 with [/ctrl/Err, /mem/Read R, /mem/Read Rs]` | Borrow the root node index slice for `scenes[scene_idx]`. |
| `skinJoints` | `fun $Rs: Region, self: ptr Rs (GltfDocument R), skin_idx: U32 -> ptr R slice U32 with [/ctrl/Err, /mem/Read R, /mem/Read Rs]` | Borrow the joint node index slice for `skins[skin_idx]`. |
| `animationSamplers` | `fun $Rs: Region, self: ptr Rs (GltfDocument R), anim_idx: U32 -> ptr R slice AnimationSampler with [/ctrl/Err, /mem/Read R, /mem/Read Rs]` | Borrow the samplers slice for `animations[anim_idx]`. |
| `animationChannels` | `fun $Rs: Region, self: ptr Rs (GltfDocument R), anim_idx: U32 -> ptr R slice AnimationChannel with [/ctrl/Err, /mem/Read R, /mem/Read Rs]` | Borrow the channels slice for `animations[anim_idx]`. |
| `activeSceneIndex` | `fun $Rs: Region, self: ptr Rs (GltfDocument R) -> opt U32 with [/mem/Read Rs]` | Return the active scene index (`default_scene`, or `0` if scenes exist, else `null`). |
| `textureImageIndex` | `fun $Rs: Region, self: ptr Rs (GltfDocument R), tex_idx: U32 -> opt U32 with [/mem/Read R, /mem/Read Rs]` | Resolve the preferred image index for `textures[tex_idx]` (`KHR_texture_basisu` first, then `source`). |

### `GltfDrawBatchUniform`

```tess
GltfDrawBatchUniform = GltfDrawBatchUniform
```

12,544-byte `std140` uniform batch block (256-byte aligned, <= 16 KiB WebGL2 UBO minimum)
carrying draw/material uniforms plus up to 128 triangles (384 vertices).

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.header` | `GltfDrawHeader` | Per-draw transform, material, and lighting header. |
| `.verts` | `array 384 GltfBatchVertex` | Vertex stream for up to 128 triangles (`384` vertices). |

### `GltfDrawHeader`

```tess
GltfDrawHeader = GltfDrawHeader
```

256-byte `std140` per-draw transform, material, and lighting header at the start of `GltfDrawBatchUniform`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.mvp` | `array 4 vec 4 F32` | Column-major Model-View-Projection matrix (`cols[0..3]`). |
| `.model` | `array 4 vec 4 F32` | Column-major World Model matrix (`cols[0..3]`). |
| `.base_color` | `vec 4 F32` | Linear RGBA base color factor. |
| `.pbr_params` | `vec 4 F32` | `[metallic, roughness, alpha_cutoff, unlit_flag]`. |
| `.emissive_flags` | `vec 4 F32` | `[emissive_r, emissive_g, emissive_b, has_base_tex]`. |
| `.light_dir` | `vec 4 F32` | Normalized directional light vector `[lx, ly, lz, intensity]`. |
| `.camera_pos` | `vec 4 F32` | World-space camera eye position `[cx, cy, cz, exposure]`. |
| `.ambient_sky` | `vec 4 F32` | Sky hemisphere ambient RGB + strength. |
| `.ambient_ground` | `vec 4 F32` | Ground hemisphere ambient RGB + alpha_mask flag. |
| `.pad` | `vec 4 F32` | Explicit 16-byte tail alignment padding (256 bytes total). |

### `GltfEcsHandles`

```tess
GltfEcsHandles = GltfEcsHandles
```

Pre-registered ECS component and relation handle bundle for `/grout/gltf` scenes.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.node_name` | `Component GltfNodeName` | `GltfNodeName` component handle. |
| `.local_transform` | `Component GltfLocalTransform` | `GltfLocalTransform` component handle. |
| `.world_transform` | `Component GltfWorldTransform` | `GltfWorldTransform` component handle. |
| `.mesh_ref` | `Component GltfMeshRef` | `GltfMeshRef` component handle. |
| `.camera_ref` | `Component GltfCameraRef` | `GltfCameraRef` component handle. |
| `.child_of` | `Relation` | Exclusive parent-child relation (`child -> parent`). |

### `GltfId`

```tess
GltfId = newtype U32
```

Generational 32-bit handle identifying a host-resident glTF document inside `GltfStore` (`0` is invalid).

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `invalid` | `GltfId` | Sentinel invalid glTF document identifier (`0`). |
| `make` | `fun slot: U32, generation: U32 -> GltfId` | Pack a zero-based `slot` and 16-bit `generation` into a valid `GltfId`. |
| `raw` | `fun self: GltfId -> U32` | Return the raw 32-bit integer value. |
| `isValid` | `fun self: GltfId -> Bool` | Return `true` when this handle is non-zero. |
| `slot` | `fun self: GltfId -> USize` | Return the zero-based slot index (undefined for `invalid`). |
| `generation` | `fun self: GltfId -> U32` | Return the 16-bit generation tag. |

### `GltfImage`

```tess
GltfImage = GltfImage
```

Embedded or external image asset referenced by glTF textures.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.name` | `IndexSpan` | Optional image name. |
| `.uri` | `IndexSpan` | Optional URI string in `GltfDocument.strings`. |
| `.mime_type` | `IndexSpan` | Optional MIME type string (e.g. `"image/png"`, `"image/jpeg"`, `"image/ktx2"`). |
| `.buffer_view` | `opt U32` | Optional index into `GltfDocument.buffer_views` for embedded binary images. |
| `.data` | `IndexSpan` | Resolved image bytes span in `GltfDocument.bin_data` (when loaded from `data:` URI or resolver). |
| `.resolved` | `Bool` | Whether image bytes are available either via `buffer_view` or `data`. |

### `GltfLocalTransform`

```tess
GltfLocalTransform = GltfLocalTransform
```

Local transform component for a spawned glTF scene node.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.translation` | `vec 3 F32` | Local translation `[x, y, z]`. |
| `.rotation` | `Quat` | Local unit quaternion rotation `[x, y, z, w]`. |
| `.scale` | `vec 3 F32` | Local non-uniform scale `[sx, sy, sz]`. |
| `.matrix` | `Mat4` | Authored local 4x4 matrix (used directly when `use_matrix` is `true`). |
| `.use_matrix` | `Bool` | Whether `matrix` overrides TRS composition. |

### `GltfMaterialPacked`

```tess
GltfMaterialPacked = GltfMaterialPacked
```

Compact 64-byte C-ABI material summary transferred across `"grout.gltf"` boundary calls.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.base_color_factor` | `array 4 F32` | Linear RGBA base color factor. |
| `.emissive_cutoff` | `array 4 F32` | Linear RGB emissive factor (pre-multiplied by `emissive_strength`) and alpha cutoff in slot 3. |
| `.pbr_scalars` | `array 4 F32` | Metallic factor, roughness factor, normal scale, occlusion strength. |
| `.image_indices` | `array 4 I32` | Resolved image indices (`base_color`, `metallic_roughness`, `normal`, `emissive`; `-1` if absent). |
| `.alpha_mode` | `U8` | Alpha mode (`0=opaque`, `1=mask`, `2=blend`). |
| `.double_sided` | `U8` | Non-zero when `double_sided` is enabled. |
| `.unlit` | `U8` | Non-zero when `KHR_materials_unlit` is enabled. |
| `.pad` | `U8` | Reserved padding byte. |
| `.occlusion_image` | `I32` | Resolved occlusion image index (`-1` if absent). |
| `.sampler_flags` | `U32` | Base color sampler wrap S/T packed flags (`0` default repeat). |
| `.pad2` | `U32` | Explicit tail padding to 80 bytes. |

### `GltfMeshData`

```tess
GltfMeshData : fun R: Region -> Type
```

Unpacked, triangulated geometry for one glTF `MeshPrimitive`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.vertices` | `ArrayList R GltfVertex` | Unpacked per-vertex attributes. |
| `.indices` | `ArrayList R U32` | Triangulated `U32` vertex indices (length is a multiple of 3 for triangle primitives). |
| `.aabb` | `GltfAabb` | Local-space bounding box of `vertices`. |
| `.material` | `opt U32` | Optional material index from the source primitive. |
| `.mode` | `PrimitiveMode` | Original primitive topology mode. |
| `.has_normals` | `Bool` | `true` when `NORMAL` was present in the source glTF (rather than auto-generated). |
| `.has_tangents` | `Bool` | `true` when `TANGENT` was present in the source glTF (rather than auto-generated). |
| `.has_uv0` | `Bool` | `true` when `TEXCOORD_0` was present. |
| `.has_colors` | `Bool` | `true` when `COLOR_0` was present. |
| `.has_joints` | `Bool` | `true` when both `JOINTS_0` and `WEIGHTS_0` were present. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `GltfMeshData R` | Empty geometry record with zero allocations. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (GltfMeshData R) -> () with [/mem/Read Rs, /mem/Write Rs, Alloc R]` | Release vertex and index buffers. |
| `triangleCount` | `fun $Rs: Region, self: ptr Rs (GltfMeshData R) -> USize with [/mem/Read Rs]` | Return triangle count (`indices.len / 3`). |

### `GltfMeshRef`

```tess
GltfMeshRef = GltfMeshRef
```

Component linking an ECS entity to a mesh (and optional skin) in a loaded glTF document.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.gltf_id` | `GltfId` | Host `GltfId` (or `GltfId.invalid` for standalone documents). |
| `.mesh_index` | `U32` | Zero-based index into `GltfDocument.meshes`. |
| `.skin_index` | `I32` | Zero-based index into `GltfDocument.skins`, or `-1` when unskinned. |
| `.node_index` | `U32` | Original glTF node index in the source document. |

### `GltfNodeName`

```tess
GltfNodeName = GltfNodeName
```

Short UTF-8 node name component attached to spawned glTF entities.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.name` | `ShortName` | Truncated UTF-8 node name (`<= 31` bytes). |

### `GltfPackedVertex`

```tess
GltfPackedVertex = GltfPackedVertex
```

Compact 64-byte C-ABI render vertex transferred across `"grout.gltf"` boundary calls.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.pos_u` | `array 4 F32` | Position X, Y, Z and primary U coordinate. |
| `.norm_v` | `array 4 F32` | Normal X, Y, Z and primary V coordinate. |
| `.tangent` | `array 4 F32` | Tangent X, Y, Z and bitangent sign W. |
| `.color` | `array 4 F32` | Linear RGBA vertex color. |

### `GltfPose`

```tess
GltfPose : fun R: Region -> Type
```

Evaluated per-node local TRS, local matrices, world matrices, and morph weights for a document.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.local_trs` | `ArrayList R NodeTrs` | Current local TRS per node (updated by animation sampling). |
| `.local_matrices` | `ArrayList R Mat4` | Current local 4x4 matrix per node. |
| `.world_matrices` | `ArrayList R Mat4` | Evaluated world-space 4x4 matrix per node. |
| `.use_matrix` | `ArrayList R Bool` | Whether a node currently uses its authored `Node.matrix` rather than `local_trs`. |
| `.morph_weights` | `ArrayList R F32` | Evaluated per-node morph weights (indexed by `morph_offsets[node] .. +morph_counts[node]`). |
| `.morph_offsets` | `ArrayList R U32` | Starting offset into `morph_weights` for each node. |
| `.morph_counts` | `ArrayList R U32` | Number of morph weights for each node. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `GltfPose R` | Empty pose with zero allocations. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (GltfPose R) -> () with [/mem/Read Rs, /mem/Write Rs, Alloc R]` | Release all pose arrays. |
| `nodeWeights` | `fun $Rs: Region, self: ptr Rs (GltfPose R), node_idx: U32 -> ptr R slice F32 with [/mem/Read R, /mem/Read Rs]` | Borrow the evaluated morph weight slice for `node_idx`. |

### `GltfSkinPalette`

```tess
GltfSkinPalette : fun R: Region -> Type
```

Evaluated joint skinning matrices (`inv(meshWorld) * jointWorld * inverseBindMatrix`) for one skin.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.matrices` | `ArrayList R Mat4` | Final skinning matrices indexed by joint order in `Skin.joints`. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `GltfSkinPalette R` | Empty skin palette. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (GltfSkinPalette R) -> () with [/mem/Read Rs, /mem/Write Rs, Alloc R]` | Release the joint matrix array. |

### `GltfStore`

```tess
GltfStore : fun R: Region -> Type
```

Host-side glTF 2.0 store managing generational `GltfId` handles in region `R`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.slots` | `ArrayList R struct { .alive: Bool = false, .generation: U32 = 1, .doc: GltfDocument R = GltfDocument R { .asset_version: IndexSpan { .start: 0, .len: 0 }, .asset_generator: IndexSpan { .start: 0, .len: 0 }, .asset_copyright: IndexSpan { .start: 0, .len: 0 }, .default_scene: null, .strings: ArrayList R U8 { .data: null, .count: 0, .capacity: 0 }, .bin_data: ArrayList R U8 { .data: null, .count: 0, .capacity: 0 }, .buffers: ArrayList R Buffer { .data: null, .count: 0, .capacity: 0 }, .buffer_views: ArrayList R BufferView { .data: null, .count: 0, .capacity: 0 }, .accessors: ArrayList R Accessor { .data: null, .count: 0, .capacity: 0 }, .sparse_accessors: ArrayList R SparseAccessor { .data: null, .count: 0, .capacity: 0 }, .samplers: ArrayList R Sampler { .data: null, .count: 0, .capacity: 0 }, .images: ArrayList R GltfImage { .data: null, .count: 0, .capacity: 0 }, .textures: ArrayList R Texture { .data: null, .count: 0, .capacity: 0 }, .materials: ArrayList R Material { .data: null, .count: 0, .capacity: 0 }, .meshes: ArrayList R Mesh { .data: null, .count: 0, .capacity: 0 }, .primitives: ArrayList R MeshPrimitive { .data: null, .count: 0, .capacity: 0 }, .primitive_attributes: ArrayList R PrimitiveAttribute { .data: null, .count: 0, .capacity: 0 }, .morph_targets: ArrayList R MorphTarget { .data: null, .count: 0, .capacity: 0 }, .morph_attributes: ArrayList R PrimitiveAttribute { .data: null, .count: 0, .capacity: 0 }, .weights: ArrayList R F32 { .data: null, .count: 0, .capacity: 0 }, .cameras: ArrayList R Camera { .data: null, .count: 0, .capacity: 0 }, .nodes: ArrayList R Node { .data: null, .count: 0, .capacity: 0 }, .node_children: ArrayList R U32 { .data: null, .count: 0, .capacity: 0 }, .scenes: ArrayList R Scene { .data: null, .count: 0, .capacity: 0 }, .scene_nodes: ArrayList R U32 { .data: null, .count: 0, .capacity: 0 }, .skins: ArrayList R Skin { .data: null, .count: 0, .capacity: 0 }, .skin_joints: ArrayList R U32 { .data: null, .count: 0, .capacity: 0 }, .animations: ArrayList R Animation { .data: null, .count: 0, .capacity: 0 }, .anim_samplers: ArrayList R AnimationSampler { .data: null, .count: 0, .capacity: 0 }, .anim_channels: ArrayList R AnimationChannel { .data: null, .count: 0, .capacity: 0 }, .extensions_used: ArrayList R IndexSpan { .data: null, .count: 0, .capacity: 0 }, .extensions_required: ArrayList R IndexSpan { .data: null, .count: 0, .capacity: 0 } }, .pose: GltfPose R = GltfPose R { .local_trs: ArrayList R NodeTrs { .data: null, .count: 0, .capacity: 0 }, .local_matrices: ArrayList R Mat4 { .data: null, .count: 0, .capacity: 0 }, .world_matrices: ArrayList R Mat4 { .data: null, .count: 0, .capacity: 0 }, .use_matrix: ArrayList R Bool { .data: null, .count: 0, .capacity: 0 }, .morph_weights: ArrayList R F32 { .data: null, .count: 0, .capacity: 0 }, .morph_offsets: ArrayList R U32 { .data: null, .count: 0, .capacity: 0 }, .morph_counts: ArrayList R U32 { .data: null, .count: 0, .capacity: 0 } }, .prim_cache: ArrayList R struct { .mesh_idx: U32 = 0, .prim_idx: U32 = 0, .data: GltfMeshData R = GltfMeshData R { .vertices: ArrayList R GltfVertex { .data: null, .count: 0, .capacity: 0 }, .indices: ArrayList R U32 { .data: null, .count: 0, .capacity: 0 }, .aabb: GltfAabb { .min: vec 3 F32 [1e+30, 1e+30, 1e+30], .max: vec 3 F32 [-1e+30, -1e+30, -1e+30] }, .material: null, .mode: .triangles, .has_normals: false, .has_tangents: false, .has_uv0: false, .has_colors: false, .has_joints: false } } = ArrayList R struct { .mesh_idx: U32 = 0, .prim_idx: U32 = 0, .data: GltfMeshData R = GltfMeshData R { .vertices: ArrayList R GltfVertex { .data: null, .count: 0, .capacity: 0 }, .indices: ArrayList R U32 { .data: null, .count: 0, .capacity: 0 }, .aabb: GltfAabb { .min: vec 3 F32 [1e+30, 1e+30, 1e+30], .max: vec 3 F32 [-1e+30, -1e+30, -1e+30] }, .material: null, .mode: .triangles, .has_normals: false, .has_tangents: false, .has_uv0: false, .has_colors: false, .has_joints: false } } { .data: null, .count: 0, .capacity: 0 } }` | Generational resident glTF document slots. |
| `.active_count` | `U32` | Number of currently live glTF documents. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun -> GltfStore R` | Initialize an empty `GltfStore R`. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (GltfStore R) -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Release all resident glTF documents, cached geometries, and pose buffers. |
| `activeCount` | `fun $Rs: Region, self: ptr Rs (GltfStore R) -> U32 with [/mem/Read Rs]` | Return the number of currently resident glTF documents. |
| `insertDoc` | `fun $Rs: Region, self: ptr Rs (GltfStore R), doc_in: GltfDocument R -> GltfId with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Insert an already-parsed `GltfDocument R` into a generational slot, returning its `GltfId`. |
| `loadBytes` | `fun $Rs: Region, self: ptr Rs (GltfStore R), $Rb: Region, bytes: str Rb -> GltfId with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Rb, Alloc R]` | Auto-detect `.glb` or `.gltf` bytes and parse into a new resident `GltfId`. |
| `loadFromAssetServer` | `fun $Rs: Region, self: ptr Rs (GltfStore R), $Ra: Region, $RM: Region, server: ptr Ra (AssetServer RM), $Rp: Region, res_path: str Rp -> GltfId with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Ra, /mem/Read RM, Alloc R, /mem/Read Rp]` | Load a `.glb` or `.gltf` asset from `server` at `res_path`, resolving relative external URIs via `server`. |
| `getDocPtr` | `fun $Rs: Region, self: ptr Rs (GltfStore R), id: GltfId -> opt ptr R (GltfDocument R) with [/mem/Read R, /mem/Read Rs]` | Look up a live `GltfDocument R` pointer by `id`, or `null` if invalid/stale. |
| `getPosePtr` | `fun $Rs: Region, self: ptr Rs (GltfStore R), id: GltfId -> opt ptr R (GltfPose R) with [/mem/Read R, /mem/Read Rs]` | Look up the cached evaluated `GltfPose R` pointer for `id`, or `null` if invalid/stale. |
| `getPrimitiveDataPtr` | `fun $Rs: Region, self: ptr Rs (GltfStore R), id: GltfId, mesh_idx: U32, prim_idx: U32 -> opt ptr R (GltfMeshData R) with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, Alloc R]` | Retrieve (or lazily unpack & cache) `GltfMeshData R` for `(id, mesh_idx, prim_idx)`. |
| `evaluatePose` | `fun $Rs: Region, self: ptr Rs (GltfStore R), id: GltfId, scene_idx: U32, anim_idx: I32, time_sec: F32, looping: Bool -> Bool with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, Alloc R]` | Evaluate rest or animated pose (`anim_idx < 0` resets to rest pose) and update world transforms. |
| `readMaterialPacked` | `fun $Rs: Region, self: ptr Rs (GltfStore R), id: GltfId, mat_idx: U32 -> opt GltfMaterialPacked with [/mem/Read R, /mem/Read Rs]` | Pack `materials[mat_idx]` into fixed C-ABI `GltfMaterialPacked` layout. |
| `evaluateNodePrimitivePacked` | `fun $Rs: Region, self: ptr Rs (GltfStore R), id: GltfId, node_idx: U32, prim_idx: U32, $Ro: Region, out_packed: ptr Ro (ArrayList R GltfPackedVertex) -> Bool with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, Alloc R, /mem/Write Ro, /mem/Read Ro]` | Evaluate skinned (and/or morphed) vertices for `nodes[node_idx]` primitive `prim_idx` into `out_packed`. |
| `imageBytes` | `fun $Rs: Region, self: ptr Rs (GltfStore R), id: GltfId, img_idx: U32 -> str R with [/mem/Read R, /mem/Read Rs]` | Borrow embedded image bytes for `(id, img_idx)`, or empty slice when invalid/unresolved. |
| `sceneBounds` | `fun $Rs: Region, self: ptr Rs (GltfStore R), id: GltfId -> GltfAabb with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, Alloc R]` | Compute world-space bounding box of `id` at its current evaluated pose. |
| `unload` | `fun $Rs: Region, self: ptr Rs (GltfStore R), id: GltfId -> Bool with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Release the document at `id` and advance its slot generation to invalidate stale handles. |

### `GltfVertex`

```tess
GltfVertex = GltfVertex
```

Full unpacked vertex produced by `extractPrimitiveGeometry`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.position` | `vec 3 F32` | Local-space vertex position. |
| `.normal` | `vec 3 F32` | Unit surface normal (synthesized if absent in source primitive). |
| `.tangent` | `vec 4 F32` | Unit tangent `(tx, ty, tz)` plus handedness sign `w` (`+1` or `-1`). |
| `.uv0` | `vec 2 F32` | Primary texture coordinate (`TEXCOORD_0`). |
| `.uv1` | `vec 2 F32` | Secondary texture coordinate (`TEXCOORD_1`). |
| `.color` | `vec 4 F32` | Linear RGBA vertex color (`[1, 1, 1, 1]` default). |
| `.joints` | `array 4 U16` | Up to four skin joint indices (`JOINTS_0`). |
| `.weights` | `vec 4 F32` | Up to four normalized skin joint weights (`WEIGHTS_0`). |

### `GltfWorldTransform`

```tess
GltfWorldTransform = GltfWorldTransform
```

World-space 4x4 transform component propagated from `GltfLocalTransform` down `ChildOf` trees.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.matrix` | `Mat4` | Column-major world-space 4x4 transform matrix. |

### `IndexSpan`

```tess
IndexSpan = IndexSpan
```

Contiguous index range referencing a flat array inside `GltfDocument`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.start` | `U32` | Starting index in the target flat table. |
| `.len` | `U32` | Number of entries in the range. |

### `Interpolation`

```tess
Interpolation = Interpolation
```

glTF 2.0 animation sampler interpolation algorithm.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.linear` | `0` | Linear interpolation (slerp for rotations). |
| `.step` | `1` | Constant hold until the next keyframe. |
| `.cubic_spline` | `2` | Cubic Hermite spline with explicit in/out tangents. |

### `Material`

```tess
Material = Material
```

Complete glTF 2.0 material definition including standard Khronos PBR extensions.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.name` | `IndexSpan` | Optional material name. |
| `.pbr` | `PbrMetallicRoughness` | Metallic-roughness PBR parameters. |
| `.normal_texture` | `opt NormalTextureInfo` | Optional tangent-space normal map. |
| `.occlusion_texture` | `opt OcclusionTextureInfo` | Optional ambient occlusion texture (R channel). |
| `.emissive_texture` | `opt TextureInfo` | Optional emissive texture (sRGB encoded). |
| `.emissive_factor` | `vec 3 F32` | Linear RGB emissive factor (`[0, 0, 0]` default). |
| `.emissive_strength` | `F32` | `KHR_materials_emissive_strength` HDR multiplier (`1.0` default). |
| `.alpha_mode` | `AlphaMode` | Alpha compositing mode (`.opaque`, `.mask`, `.blend`). |
| `.alpha_cutoff` | `F32` | Alpha threshold used when `alpha_mode == .mask` (`0.5` default). |
| `.double_sided` | `Bool` | Whether back-face culling is disabled for this material. |
| `.unlit` | `Bool` | Whether `KHR_materials_unlit` is enabled on this material. |

### `Mesh`

```tess
Mesh = Mesh
```

Named collection of `MeshPrimitive`s and optional default morph target weights.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.name` | `IndexSpan` | Optional mesh name. |
| `.primitives` | `IndexSpan` | Range into `GltfDocument.primitives`. |
| `.weights` | `IndexSpan` | Range into `GltfDocument.weights` for default morph target weights. |

### `MeshPrimitive`

```tess
MeshPrimitive = MeshPrimitive
```

Single renderable geometry primitive within a glTF `Mesh`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.attributes` | `IndexSpan` | Range into `GltfDocument.primitive_attributes`. |
| `.indices` | `opt U32` | Optional index into `GltfDocument.accessors` for element indices. |
| `.material` | `opt U32` | Optional index into `GltfDocument.materials`. |
| `.mode` | `PrimitiveMode` | Topology mode (`.triangles` default). |
| `.targets` | `IndexSpan` | Range into `GltfDocument.morph_targets`. |

### `MorphTarget`

```tess
MorphTarget = MorphTarget
```

Morph target delta attribute range on a `MeshPrimitive`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.attributes` | `IndexSpan` | Range into `GltfDocument.morph_attributes` (`POSITION`/`NORMAL`/`TANGENT` deltas). |

### `Node`

```tess
Node = Node
```

Scene graph node in a glTF 2.0 document.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.name` | `IndexSpan` | Optional node name. |
| `.trs` | `NodeTrs` | Local TRS transform (decomposed from `matrix` when `has_matrix` is `true`). |
| `.has_matrix` | `Bool` | Whether an explicit 4x4 column-major `matrix` was authored in JSON. |
| `.matrix` | `Mat4` | Authored local 4x4 column-major matrix (identity when `has_matrix == false`). |
| `.children` | `IndexSpan` | Range into `GltfDocument.node_children`. |
| `.parent` | `opt U32` | Optional parent node index populated during validation (`null` for root nodes). |
| `.mesh` | `opt U32` | Optional index into `GltfDocument.meshes`. |
| `.camera` | `opt U32` | Optional index into `GltfDocument.cameras`. |
| `.skin` | `opt U32` | Optional index into `GltfDocument.skins`. |
| `.weights` | `IndexSpan` | Optional range into `GltfDocument.weights` overriding default mesh morph weights. |

### `NodeTrs`

```tess
NodeTrs = NodeTrs
```

Local decomposed translation, unit quaternion rotation, and scale transform.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.translation` | `vec 3 F32` | Local translation vector. |
| `.rotation` | `Quat` | Local unit quaternion rotation `[x, y, z, w]`. |
| `.scale` | `vec 3 F32` | Local non-uniform scale vector. |

### `NormalTextureInfo`

```tess
NormalTextureInfo = NormalTextureInfo
```

Normal map texture reference with scalar normal strength.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.info` | `TextureInfo` | Base texture index, coordinate set, and UV transform. |
| `.scale` | `F32` | Tangent-space X/Y normal scale multiplier (`1.0` default). |

### `OcclusionTextureInfo`

```tess
OcclusionTextureInfo = OcclusionTextureInfo
```

Ambient occlusion texture reference with scalar strength.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.info` | `TextureInfo` | Base texture index, coordinate set, and UV transform. |
| `.strength` | `F32` | Occlusion multiplier in `[0, 1]` (`1.0` default). |

### `PbrMetallicRoughness`

```tess
PbrMetallicRoughness = PbrMetallicRoughness
```

Core glTF 2.0 PBR metallic-roughness material parameters.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.base_color_factor` | `vec 4 F32` | Linear RGBA base color multiplier (`[1, 1, 1, 1]` default). |
| `.base_color_texture` | `opt TextureInfo` | Optional base color texture reference (sRGB encoded). |
| `.metallic_factor` | `F32` | Metallic factor in `[0, 1]` (`1.0` default). |
| `.roughness_factor` | `F32` | Roughness factor in `[0, 1]` (`1.0` default). |
| `.metallic_roughness_texture` | `opt TextureInfo` | Optional metallic-roughness texture reference (G=roughness, B=metallic, linear). |

### `PrimitiveAttribute`

```tess
PrimitiveAttribute = PrimitiveAttribute
```

One vertex attribute binding on a `MeshPrimitive` or `MorphTarget`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.semantic` | `AttributeSemantic` | Semantic classification of this attribute. |
| `.name` | `IndexSpan` | Raw glTF attribute key in `GltfDocument.strings` (e.g. `"POSITION"`, `"_CUSTOM"`). |
| `.accessor` | `U32` | Index into `GltfDocument.accessors`. |

### `PrimitiveMode`

```tess
PrimitiveMode = PrimitiveMode
```

glTF 2.0 primitive rendering topology mode.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.points` | `0` | Individual point primitives (`0`). |
| `.lines` | `1` | Independent line segments (`1`). |
| `.line_loop` | `2` | Closed line loop (`2`). |
| `.line_strip` | `3` | Connected line strip (`3`). |
| `.triangles` | `4` | Independent triangles (`4`, default). |
| `.triangle_strip` | `5` | Connected triangle strip (`5`). |
| `.triangle_fan` | `6` | Triangle fan sharing vertex 0 (`6`). |

### `Sampler`

```tess
Sampler = Sampler
```

Texture sampler filtering and wrapping configuration.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.name` | `IndexSpan` | Optional sampler name. |
| `.mag_filter` | `FilterMode` | Magnification filter. |
| `.min_filter` | `FilterMode` | Minification filter. |
| `.wrap_s` | `WrapMode` | Horizontal U wrapping mode. |
| `.wrap_t` | `WrapMode` | Vertical V wrapping mode. |

### `Scene`

```tess
Scene = Scene
```

Root scene listing top-level node indices.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.name` | `IndexSpan` | Optional scene name. |
| `.nodes` | `IndexSpan` | Range into `GltfDocument.scene_nodes`. |

### `Skin`

```tess
Skin = Skin
```

Skeletal skin binding joint nodes and optional inverse bind matrices.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.name` | `IndexSpan` | Optional skin name. |
| `.inverse_bind_matrices` | `opt U32` | Optional `MAT4` accessor index for inverse bind matrices. |
| `.skeleton` | `opt U32` | Optional skeleton root node index. |
| `.joints` | `IndexSpan` | Range into `GltfDocument.skin_joints` listing joint node indices. |

### `SparseAccessor`

```tess
SparseAccessor = SparseAccessor
```

Sparse override storage attached to a glTF `Accessor`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.count` | `U32` | Number of sparse elements that replace base accessor values. |
| `.indices_buffer_view` | `U32` | Buffer view holding sparse element indices. |
| `.indices_byte_offset` | `U32` | Byte offset within `indices_buffer_view`. |
| `.indices_component_type` | `ComponentType` | Component type of sparse indices (`.u8`, `.u16`, or `.u32`). |
| `.values_buffer_view` | `U32` | Buffer view holding replacement element values. |
| `.values_byte_offset` | `U32` | Byte offset within `values_buffer_view`. |

### `StrSpan`

```tess
StrSpan = IndexSpan
```

Contiguous byte span referencing a UTF-8 string in `GltfDocument.strings`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.start` | `U32` | Starting byte offset in `GltfDocument.strings`. |
| `.len` | `U32` | Byte length of the string. |

### `Texture`

```tess
Texture = Texture
```

glTF texture binding an image source and optional sampler.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.name` | `IndexSpan` | Optional texture name. |
| `.sampler` | `opt U32` | Optional index into `GltfDocument.samplers`. |
| `.source` | `opt U32` | Optional index into `GltfDocument.images` (standard PNG/JPEG source). |
| `.basisu_source` | `opt U32` | Optional KTX2 image index from `KHR_texture_basisu`. |

### `TextureInfo`

```tess
TextureInfo = TextureInfo
```

Reference to a glTF texture and UV coordinate set.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.index` | `U32` | Index into `GltfDocument.textures`. |
| `.tex_coord` | `U32` | Texture coordinate set index (`0` for `TEXCOORD_0`, `1` for `TEXCOORD_1`). |
| `.transform` | `TextureTransform` | Optional `KHR_texture_transform` parameters. |

### `TextureTransform`

```tess
TextureTransform = TextureTransform
```

UV transform from the `KHR_texture_transform` extension.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.present` | `Bool` | Whether `KHR_texture_transform` was present on the texture info. |
| `.offset` | `vec 2 F32` | UV translation offset `[u, v]`. |
| `.rotation` | `F32` | Counter-clockwise UV rotation in radians. |
| `.scale` | `vec 2 F32` | UV scale multiplier `[su, sv]`. |
| `.tex_coord` | `opt U32` | Optional texture coordinate set override. |

### `WrapMode`

```tess
WrapMode = WrapMode
```

glTF 2.0 texture coordinate wrapping mode.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.clamp_to_edge` | `33071` | Clamp coordinates to edge (`33071`). |
| `.mirrored_repeat` | `33648` | Mirror-repeat coordinates (`33648`). |
| `.repeat` | `10497` | Tile / repeat coordinates (`10497`, default). |

## Constants

### `accessor`

```tess
accessor : Module
```

Bounds-checked typed accessor and sparse-override reader submodule.

### `base64`

```tess
base64 : Module
```

Pure-Tess Base64 codec, `data:` URI parser, and relative URI path helper submodule.

### `contract`

```tess
contract : Module
```

Compiler-lowered `GroutGltf` boundary effect and portable `/grout/gfx` PBR shader submodule.

### `ecs_bridge`

```tess
ecs_bridge : Module
```

`/grout/ecs` scene hierarchy spawning and transform propagation bridge submodule.

### `geometry`

```tess
geometry : Module
```

Mesh geometry unpacking, triangulation, normal/tangent synthesis, morphing, and CPU skinning submodule.

### `glb_chunk_bin`

```tess
glb_chunk_bin : U32
```

Little-endian GLB binary buffer chunk type (`"BIN\0"`).

### `glb_chunk_json`

```tess
glb_chunk_json : U32
```

Little-endian GLB JSON chunk type (`"JSON"`).

### `glb_magic`

```tess
glb_magic : U32
```

Little-endian GLB v2 header magic (`"glTF"`).

### `glb_version`

```tess
glb_version : U32
```

Supported GLB container version (`2`).

### `gltf_batch_max_tris`

```tess
gltf_batch_max_tris : USize
```

Maximum triangles packed into one `std140` `GltfDrawBatchUniform` chunk (`384` vertices).

### `gltf_batch_max_verts`

```tess
gltf_batch_max_verts : USize
```

Maximum vertices packed into one `std140` `GltfDrawBatchUniform` chunk (`128 * 3`).

### `gltf_none`

```tess
gltf_none : U32
```

Sentinel index indicating an absent optional glTF index in packed/ABI records.

### `gltf_pbr_shader`

```tess
gltf_pbr_shader : Shader () (fun erase Nat, erase Nat -> Type. if N == 0. if M == 0. GltfDrawBatchUniform else if N == 0. if M == 1. Image2D else if N == 0. if M == 2. Sampler else () else () else if N == 0. if M == 2. Sampler else () else () else if N == 0. if M == 1. Image2D else if N == 0. if M == 2. Sampler else () else () else if N == 0. if M == 2. Sampler else () else ()) (fun erase Nat, erase Nat -> Bool. if N == 0. if M == 0. true else if N == 0. if M == 1. true else if N == 0. if M == 2. true else false else false else if N == 0. if M == 2. true else false else false else if N == 0. if M == 1. true else if N == 0. if M == 2. true else false else false else if N == 0. if M == 2. true else false else false) (fun erase enum [Attr backing U8] { .vertex = 0, .fragment = 1, .compute = 2 } -> Bool. if a == .vertex. true else if a == .fragment. true else if a == .compute. false else false)
```

Portable inline `.spirv32` metallic-roughness PBR shader compatible with Vulkan, WebGPU (WGSL), and WebGL2 (GLSL ES 300).

### `image_bridge`

```tess
image_bridge : Module
```

`/grout/image` texture decoding, color-space inference, and mipmap bridge submodule.

### `max_gltf_docs`

```tess
max_gltf_docs : USize
```

Maximum number of concurrently resident glTF documents in a `GltfStore`.

### `module_version`

```tess
module_version : U32
```

Version tag of the `/grout/gltf` module contract.

### `parser`

```tess
parser : Module
```

Validating glTF 2.0 JSON and GLB v2 parser submodule.

### `scene`

```tess
scene : Module
```

Scene transforms, camera projections, skeletal skin palettes, and animation sampling submodule.

### `store`

```tess
store : Module
```

Host-side generational `GltfStore R` and `AssetServer` loader submodule.

### `types`

```tess
types : Module
```

Core glTF 2.0 data model, generational `GltfId`, `GltfDocument R`, and evaluation output types submodule.

### `writer`

```tess
writer : Module
```

glTF 2.0 / GLB v2 binary & JSON writer and `GltfBuilder R` submodule.

## Functions

### `accessorComponentCount`

```tess
accessorComponentCount : fun at: AccessorType -> USize
```

Return the number of scalar components per element for `at`.

### `accessorElementByteSize`

```tess
accessorElementByteSize : fun at: AccessorType, ct: ComponentType -> USize
```

Return the packed byte size of one element of `(at, ct)`, accounting for glTF matrix column padding.

### `accessorTypeFromStr`

```tess
accessorTypeFromStr : fun $R: Region, s: str R -> opt AccessorType
    with [/mem/Read R]
```

Parse a glTF accessor `"type"` string into `AccessorType`.

### `accessorTypeName`

```tess
accessorTypeName : fun at: AccessorType -> str 'Constant
```

Return the canonical glTF `"type"` string for `at`.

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
        /mem/Read Rd
        /mem/Write RScratch
        /mem/Read Rdoc
        Alloc RScratch
    ]
```

Compute the total duration in seconds of `animations[anim_idx]` across all its samplers.

### `applyMorphTargets`

```tess
applyMorphTargets : fun
    RScratch: Region
    $Rd: Region
    $Rdoc: Region
    doc: ptr Rd (GltfDocument Rdoc)
    prim: MeshPrimitive
    $Rw: Region
    weights: ptr Rw slice F32
    $Rv: Region
    verts: ptr Rv slice GltfVertex
-> ()
    with [
        /ctrl/Err
        /mem/Read RScratch
        /mem/Read Rd
        /mem/Write RScratch
        /mem/Read Rdoc
        Alloc RScratch
        /mem/Read Rw
        /mem/Read Rv
        /mem/Write Rv
    ]
```

Apply weighted morph target deltas (`POSITION`/`NORMAL`/`TANGENT`) of `prim` onto `verts` in place.

### `applySkinning`

```tess
applySkinning : fun
    $Rs: Region
    src_verts: ptr Rs slice GltfVertex
    $Rj: Region
    joint_matrices: ptr Rj slice Mat4
    $Rd: Region
    dst_verts: ptr Rd slice GltfVertex
-> ()
    with [/mem/Read Rs, /mem/Read Rj, /mem/Write Rd]
```

Apply 4-bone CPU linear-blend skinning using `joint_matrices` from `src_verts` into `dst_verts`.

### `cameraProjectionMat4`

```tess
cameraProjectionMat4 : fun cam: Camera, aspect_override: F32 = 0.0 -> Mat4
```

Compute a Vulkan/WebGPU `[0, 1]`-depth right-handed projection matrix for `cam`.

### `componentByteSize`

```tess
componentByteSize : fun ct: ComponentType -> USize
```

Return byte size of one scalar component of `ct`.

### `componentTypeFromU32`

```tess
componentTypeFromU32 : fun code: U32 -> opt ComponentType
```

Convert a numeric glTF `componentType` code into `ComponentType`, or `null` when unknown.

### `composeTrsMat4`

```tess
composeTrsMat4 : fun trs: NodeTrs -> Mat4
```

Compose a glTF local transform matrix `T * R * S` from `trs`.

### `decodeBase64`

```tess
decodeBase64 : fun R: Region, $Rs: Region, src: str Rs -> ArrayList R U8
    with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, Alloc R]
```

Decode RFC 4648 Base64 text into a newly allocated `ArrayList R U8`.

### `decodeBase64Into`

```tess
decodeBase64Into : fun
    R: Region
    $Rs: Region
    src: str Rs
    $Ro: Region
    out: ptr Ro (ArrayList R U8)
-> ()
    with [
        /ctrl/Err
        /mem/Read R
        /mem/Read Rs
        /mem/Write R
        /mem/Read Ro
        Alloc R
        /mem/Write Ro
    ]
```

Decode RFC 4648 Base64 text (ignoring ASCII whitespace) into `out`, unwinding `/ctrl/Err` on invalid input.

### `decodeDataUriInto`

```tess
decodeDataUriInto : fun
    R: Region
    $Rs: Region
    uri: str Rs
    $Ro: Region
    out: ptr Ro (ArrayList R U8)
-> struct { .mime_type: str Rs, .is_base64: Bool = false, .payload: str Rs }
    with [
        /ctrl/Err
        /mem/Read R
        /mem/Read Rs
        /mem/Write R
        /mem/Read Ro
        Alloc R
        /mem/Write Ro
    ]
```

Decode the payload of a `data:` URI into `out` and return its parsed `DataUriHeader`.

### `decodeGltfImage`

```tess
decodeGltfImage : fun
    $Rr: Region
    $R: Region
    registry: ptr Rr (CodecRegistry R)
    $Rd: Region
    $Rdoc: Region
    doc: ptr Rd (GltfDocument Rdoc)
    img_idx: U32
    generate_mips: Bool = true
    mip_filter: enum [Attr backing U8] { .box = 0, .triangle = 1, .lanczos3 = 2, .kaiser = 3, .nearest = 4 } = .lanczos3
-> Image R
    with [
        /ctrl/Err
        /mem/Read Rr
        /mem/Read R
        /mem/Read Rd
        /mem/Write R
        Alloc R
        /mem/Read Rdoc
    ]
```

Decode `images[img_idx]` via `registry`, tagging the inferred color space and optionally
generating a full mipmap chain when the decoded image has only 1 mip level.

### `decomposeMat4`

```tess
decomposeMat4 : fun m: Mat4 -> NodeTrs
```

Decompose a column-major affine 4x4 matrix `m` into `NodeTrs` (handling negative-determinant reflection).

### `encodeBase64`

```tess
encodeBase64 : fun R: Region, $Rs: Region, bytes: str Rs -> ArrayList R U8
    with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, Alloc R]
```

Encode raw `bytes` as RFC 4648 Base64 into a newly allocated `ArrayList R U8`.

### `encodeBase64Into`

```tess
encodeBase64Into : fun
    R: Region
    $Rs: Region
    bytes: str Rs
    $Ro: Region
    out: ptr Ro (ArrayList R U8)
-> ()
    with [
        /ctrl/Err
        /mem/Read R
        /mem/Read Rs
        /mem/Write R
        /mem/Read Ro
        Alloc R
        /mem/Write Ro
    ]
```

Encode raw `bytes` as RFC 4648 Base64 directly into `out`.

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
        /mem/Read Rd
        /mem/Write R
        /mem/Read Rdoc
        Alloc R
    ]
```

Encode any `GltfDocument` into a spec-compliant 4-byte-aligned binary GLB v2 container.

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
        /mem/Read Rd
        /mem/Write R
        /mem/Read Rdoc
        Alloc R
    ]
```

Encode any `GltfDocument` into a self-contained `.gltf` JSON document with Base64 `data:` URI buffer.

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
        /mem/Read Rd
        /mem/Write RScratch
        /mem/Read Rdoc
        Alloc RScratch
        /mem/Read Rp
        /mem/Read Rpose
    ]
```

Compute the world-space bounding box of all meshes referenced by nodes in `scenes[scene_idx]`.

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
        /mem/Read Rd
        /mem/Write R
        /mem/Read Rdoc
        Alloc R
    ]
```

Allocate and evaluate a `GltfPose R` for `scene_idx` (or the default scene) at rest pose.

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
        /mem/Read Rd
        /mem/Write R
        /mem/Read Rdoc
        Alloc R
        /mem/Read Rp
        /mem/Read Rpose
    ]
```

Evaluate joint skinning matrices (`inv(meshWorld) * jointWorld * inverseBindMatrix`) for `skins[skin_idx]`.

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
        /mem/Read Rd
        /mem/Write R
        /mem/Read Rdoc
        Alloc R
    ]
```

Unpack `meshes[mesh_idx].primitives[prim_idx]` into unified `GltfMeshData R` with triangulated
indices, tight `GltfAabb`, and synthesized normals/tangents when absent.

### `generateNormals`

```tess
generateNormals : fun
    $Rv: Region
    verts: ptr Rv slice GltfVertex
    $Ri: Region
    indices: ptr Ri slice U32
-> ()
    with [/mem/Read Rv, /mem/Write Rv, /mem/Read Ri]
```

Compute smooth area-weighted vertex normals in place from triangle `indices` and vertex positions.

### `generateTangents`

```tess
generateTangents : fun
    RScratch: Region
    $Rv: Region
    verts: ptr Rv slice GltfVertex
    $Ri: Region
    indices: ptr Ri slice U32
    has_uv0: Bool
-> ()
    with [
        /ctrl/Err
        /mem/Read RScratch
        /mem/Read Rv
        /mem/Write RScratch
        /mem/Read Ri
        Alloc RScratch
        /mem/Write Rv
    ]
```

Compute orthogonal Lengyel/MikkTSpace-style vertex tangents `(tx, ty, tz, w)` in place.

### `inferImageColorSpace`

```tess
inferImageColorSpace : fun
    $Rd: Region
    $Rdoc: Region
    doc: ptr Rd (GltfDocument Rdoc)
    img_idx: U32
-> enum [Attr backing U8] { .srgb = 0, .linear = 1 }
    with [/mem/Read Rd, /mem/Read Rdoc]
```

Infer the appropriate `/grout/image/ColorSpace` for `images[img_idx]` from material usage.

Images referenced as `baseColorTexture` or `emissiveTexture` default to `.srgb`; data maps
(`normalTexture`, `metallicRoughnessTexture`, `occlusionTexture`) default to `.linear`.

### `initPose`

```tess
initPose : fun
    R: Region
    $Rd: Region
    $Rdoc: Region
    doc: ptr Rd (GltfDocument Rdoc)
-> GltfPose R
    with [
        /ctrl/Err
        /mem/Read R
        /mem/Read Rd
        /mem/Write R
        /mem/Read Rdoc
        Alloc R
    ]
```

Initialize a `GltfPose R` from the rest transforms and default morph weights of `doc`.

### `isDataUri`

```tess
isDataUri : fun $R: Region, uri: str R -> Bool with [/mem/Read R]
```

Return `true` when `uri` starts with `"data:"`.

### `isGlb`

```tess
isGlb : fun $R: Region, bytes: str R -> Bool with [/mem/Read R]
```

Return `true` when `bytes` begins with the 12-byte GLB v2 magic `"glTF"`.

### `loadAssetGltf`

```tess
loadAssetGltf : fun $Rm: Region, view: AssetBytes Rm -> GltfId
    with [/mem/Read Rm, GroutGltf]
```

Parse an `/grout/asset/AssetBytes` view through `GroutGltf`.

### `mat4Inverse`

```tess
mat4Inverse : fun m: Mat4 -> opt Mat4
```

Compute the inverse of a general 4x4 matrix `m`, returning `null` when singular.

### `mat4ToCols`

```tess
mat4ToCols : fun m: Mat4 -> array 4 vec 4 F32
```

Convert a column-major `/math/Mat4` into `array 4 (vec 4 F32)` for `GltfDrawHeader`.

### `packVertex`

```tess
packVertex : fun $Rv: Region, v: ptr Rv GltfVertex -> GltfPackedVertex
    with [/mem/Read Rv]
```

Pack a `GltfVertex` into the compact 64-byte C-ABI `GltfPackedVertex` layout.

### `parseAuto`

```tess
parseAuto : fun R: Region, $Rb: Region, bytes: str Rb -> GltfDocument R
    with [/ctrl/Err, /mem/Read R, /mem/Read Rb, /mem/Write R, Alloc R]
```

Auto-detect GLB v2 binary container vs `.gltf` JSON and parse into a validated `GltfDocument R`.

### `parseDataUriHeader`

```tess
parseDataUriHeader : fun
    $R: Region
    uri: str R
-> struct { .mime_type: str R, .is_base64: Bool = false, .payload: str R }
    with [/ctrl/Err, /mem/Read R]
```

Parse a `data:` URI header into its MIME type, base64 flag, and payload slice.

### `parseGlb`

```tess
parseGlb : fun R: Region, $Rb: Region, bytes: str Rb -> GltfDocument R
    with [/ctrl/Err, /mem/Read R, /mem/Read Rb, /mem/Write R, Alloc R]
```

Parse a binary GLB v2 container into a validated `GltfDocument R`.

### `parseGltf`

```tess
parseGltf : fun R: Region, $Rj: Region, json_bytes: str Rj -> GltfDocument R
    with [/ctrl/Err, /mem/Read R, /mem/Read Rj, /mem/Write R, Alloc R]
```

Parse a standalone `.gltf` JSON document (resolving inline `data:` URIs without external file I/O).

### `parseGltfWithResolver`

```tess
parseGltfWithResolver : fun
    R: Region
    $Rj: Region
    json_bytes: str Rj
    $Rest: Row
    resolver: (fun str R -> opt (ArrayList R U8) with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R, ...Rest])
-> GltfDocument R
    with [/ctrl/Err, /mem/Read R, /mem/Read Rj, /mem/Write R, Alloc R, ...Rest]
```

Parse a standalone `.gltf` JSON document with an external URI resolver callback (for `.bin` & images).

### `percentDecodeInto`

```tess
percentDecodeInto : fun
    R: Region
    $Rs: Region
    src: str Rs
    $Ro: Region
    out: ptr Ro (ArrayList R U8)
-> ()
    with [
        /ctrl/Err
        /mem/Read R
        /mem/Read Rs
        /mem/Write R
        /mem/Read Ro
        Alloc R
        /mem/Write Ro
    ]
```

Percent-decode `%XX` escapes in `src` directly into `out`.

### `quatSlerp`

```tess
quatSlerp : fun a: Quat, b: Quat, t: F32 -> Quat
```

Shortest-arc spherical linear interpolation (`slerp`) between unit quaternions `a` and `b`.

### `readAccessorFloats`

```tess
readAccessorFloats : fun
    R: Region
    $Rd: Region
    $Rdoc: Region
    doc: ptr Rd (GltfDocument Rdoc)
    acc_idx: U32
-> ArrayList R F32
    with [
        /ctrl/Err
        /mem/Read R
        /mem/Read Rd
        /mem/Write R
        /mem/Read Rdoc
        Alloc R
    ]
```

Read all elements of accessor `acc_idx` as flat `F32` components (`count * component_count` floats),
including zero-filled missing `bufferView`s and sparse accessor overrides.

### `readColorsRgba`

```tess
readColorsRgba : fun
    R: Region
    $Rd: Region
    $Rdoc: Region
    doc: ptr Rd (GltfDocument Rdoc)
    acc_idx: U32
-> ArrayList R (vec 4 F32)
    with [
        /ctrl/Err
        /mem/Read R
        /mem/Read Rd
        /mem/Write R
        /mem/Read Rdoc
        Alloc R
    ]
```

Read a `COLOR_0` accessor (`VEC3` RGB promoted to `alpha = 1.0`, or `VEC4` RGBA).

### `readHostMaterial`

```tess
readHostMaterial : fun id: GltfId, mat_idx: U32 -> opt GltfMaterialPacked
    with [GroutGltf]
```

Helper reading a `GltfMaterialPacked` from `GroutGltf` for `(id, mat_idx)`.

### `readHostNodeMatrix`

```tess
readHostNodeMatrix : fun id: GltfId, node_idx: U32 -> Mat4 with [GroutGltf]
```

Helper reading the evaluated world `Mat4` from `GroutGltf` for `(id, node_idx)`.

### `readHostSceneBounds`

```tess
readHostSceneBounds : fun id: GltfId -> GltfAabb with [GroutGltf]
```

Helper reading the evaluated world `GltfAabb` from `GroutGltf` for `id`.

### `readIndicesU32`

```tess
readIndicesU32 : fun
    R: Region
    $Rd: Region
    $Rdoc: Region
    doc: ptr Rd (GltfDocument Rdoc)
    acc_idx: U32
-> ArrayList R U32
    with [
        /ctrl/Err
        /mem/Read R
        /mem/Read Rd
        /mem/Write R
        /mem/Read Rdoc
        Alloc R
    ]
```

Read a `SCALAR` index accessor (`U8`, `U16`, or `U32`) into an `ArrayList R U32`.

### `readJointsU16`

```tess
readJointsU16 : fun
    R: Region
    $Rd: Region
    $Rdoc: Region
    doc: ptr Rd (GltfDocument Rdoc)
    acc_idx: U32
-> ArrayList R (array 4 U16)
    with [
        /ctrl/Err
        /mem/Read R
        /mem/Read Rd
        /mem/Write R
        /mem/Read Rdoc
        Alloc R
    ]
```

Read a `JOINTS_0` `VEC4` accessor (`U8` or `U16`) into 4-element `U16` arrays.

### `readMat4Array`

```tess
readMat4Array : fun
    R: Region
    $Rd: Region
    $Rdoc: Region
    doc: ptr Rd (GltfDocument Rdoc)
    acc_idx: U32
-> ArrayList R Mat4
    with [
        /ctrl/Err
        /mem/Read R
        /mem/Read Rd
        /mem/Write R
        /mem/Read Rdoc
        Alloc R
    ]
```

Read a `MAT4` accessor into column-major `/math/Mat4` values.

### `readScalarsF32`

```tess
readScalarsF32 : fun
    R: Region
    $Rd: Region
    $Rdoc: Region
    doc: ptr Rd (GltfDocument Rdoc)
    acc_idx: U32
-> ArrayList R F32
    with [
        /ctrl/Err
        /mem/Read R
        /mem/Read Rd
        /mem/Write R
        /mem/Read Rdoc
        Alloc R
    ]
```

Read a `SCALAR` accessor as `F32` values.

### `readVec2Array`

```tess
readVec2Array : fun
    R: Region
    $Rd: Region
    $Rdoc: Region
    doc: ptr Rd (GltfDocument Rdoc)
    acc_idx: U32
-> ArrayList R (vec 2 F32)
    with [
        /ctrl/Err
        /mem/Read R
        /mem/Read Rd
        /mem/Write R
        /mem/Read Rdoc
        Alloc R
    ]
```

Read a `VEC2` accessor into an `ArrayList R /math/Vec2`.

### `readVec3Array`

```tess
readVec3Array : fun
    R: Region
    $Rd: Region
    $Rdoc: Region
    doc: ptr Rd (GltfDocument Rdoc)
    acc_idx: U32
-> ArrayList R (vec 3 F32)
    with [
        /ctrl/Err
        /mem/Read R
        /mem/Read Rd
        /mem/Write R
        /mem/Read Rdoc
        Alloc R
    ]
```

Read a `VEC3` accessor into an `ArrayList R /math/Vec3`.

### `readVec4Array`

```tess
readVec4Array : fun
    R: Region
    $Rd: Region
    $Rdoc: Region
    doc: ptr Rd (GltfDocument Rdoc)
    acc_idx: U32
-> ArrayList R (vec 4 F32)
    with [
        /ctrl/Err
        /mem/Read R
        /mem/Read Rd
        /mem/Write R
        /mem/Read Rdoc
        Alloc R
    ]
```

Read a `VEC4` accessor into an `ArrayList R /math/Vec4`.

### `readWeights`

```tess
readWeights : fun
    R: Region
    $Rd: Region
    $Rdoc: Region
    doc: ptr Rd (GltfDocument Rdoc)
    acc_idx: U32
-> ArrayList R (vec 4 F32)
    with [
        /ctrl/Err
        /mem/Read R
        /mem/Read Rd
        /mem/Write R
        /mem/Read Rdoc
        Alloc R
    ]
```

Read a `WEIGHTS_0` `VEC4` accessor (`F32`, normalized `U8`, or normalized `U16`) and normalize non-zero rows.

### `registerGltfComponents`

```tess
registerGltfComponents : fun
    $Rw: Region
    $RM: Region
    $RSlab: Region
    world: ptr Rw (World RM RSlab)
-> GltfEcsHandles
    with [/ctrl/Err, /mem/Read Rw, /mem/Read RM, /mem/Write RM, Alloc RM]
```

Register all standard glTF scene components and the exclusive `"ChildOf"` relation on `world`.

### `resetPose`

```tess
resetPose : fun
    $Rd: Region
    $Rdoc: Region
    doc: ptr Rd (GltfDocument Rdoc)
    $Rp: Region
    $R: Region
    pose: ptr Rp (GltfPose R)
-> ()
    with [
        /mem/Read Rd
        /mem/Read Rdoc
        /mem/Read Rp
        /mem/Read R
        /mem/Write R
        /mem/Write Rp
    ]
```

Reset `pose` back to the authored rest transforms and default morph weights of `doc`.

### `resolveRelativeUri`

```tess
resolveRelativeUri : fun
    R: Region
    $Rb: Region
    base_dir: str Rb
    $Ru: Region
    rel_uri: str Ru
-> ArrayList R U8
    with [
        /ctrl/Err
        /mem/Read R
        /mem/Read Rb
        /mem/Write R
        /mem/Read Ru
        Alloc R
    ]
```

Join a base directory path (e.g. `"models/hero"` or `"res://models"`) with a relative glTF URI.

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
        /mem/Read Rm
        /mem/Write Rs
        /mem/Write Rm
        Alloc Rm
        ...Rest
    ]
```

Discharge `GroutGltf` directly against a freestanding `GltfStore Rm` (zero `/host/Interop`).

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
        /mem/Read Rd
        /mem/Write RScratch
        /mem/Read Rdoc
        Alloc RScratch
        /mem/Read R
        /mem/Read Rp
        /mem/Write R
    ]
```

Sample `animations[anim_idx]` at `time_sec` into `pose` (caller should follow with `updateWorldTransforms`).

### `spawnSceneIntoWorld`

```tess
spawnSceneIntoWorld : fun
    R: Region
    $Rw: Region
    $RM: Region
    $RSlab: Region
    world: ptr Rw (World RM RSlab)
    handles: GltfEcsHandles
    gltf_id: GltfId
    $Rd: Region
    $Rdoc: Region
    doc: ptr Rd (GltfDocument Rdoc)
    scene_idx: opt U32 = null
-> ArrayList R EntityId
    with [
        /ctrl/Err
        /mem/Read R
        /mem/Read Rw
        /mem/Write R
        /mem/Read RM
        /mem/Read RSlab
        Alloc R
        /mem/Write Rw
        /mem/Write RM
        /mem/Read Rdoc
        /mem/Write RSlab
        Alloc RM
        /mem/Read Rd
    ]
```

Spawn all nodes of `scenes[scene_idx]` (or the default scene) into `world` with `ChildOf` links.

Returns an `ArrayList R ecs/EntityId` indexed by glTF node index (`EntityId.invalid` for nodes
outside the requested scene).

### `syncGltfWorldTransforms`

```tess
syncGltfWorldTransforms : fun
    RScratch: Region
    $Rw: Region
    $RM: Region
    $RSlab: Region
    world: ptr Rw (World RM RSlab)
    handles: GltfEcsHandles
    $Rr: Region
    roots: ptr Rr slice EntityId
-> ()
    with [
        /ctrl/Err
        /mem/Read RScratch
        /mem/Read Rw
        /mem/Write RScratch
        /mem/Read RM
        /mem/Read RSlab
        Alloc RScratch
        /mem/Write Rw
        /mem/Write RM
        /mem/Read Rr
        /mem/Write RSlab
        Alloc RM
    ]
```

Recompute `GltfWorldTransform` from `GltfLocalTransform` down `ChildOf` trees rooted at `roots`.

### `updateWorldTransforms`

```tess
updateWorldTransforms : fun
    RScratch: Region
    $Rd: Region
    $Rdoc: Region
    doc: ptr Rd (GltfDocument Rdoc)
    $Rp: Region
    $R: Region
    pose: ptr Rp (GltfPose R)
    scene_idx: opt U32 = null
-> ()
    with [
        /ctrl/Err
        /mem/Read RScratch
        /mem/Read Rd
        /mem/Write RScratch
        /mem/Read Rdoc
        Alloc RScratch
        /mem/Read Rp
        /mem/Write R
        /mem/Read R
    ]
```

Iteratively propagate local transforms into world matrices across `scenes[scene_idx]` (or all roots).

### `uploadHostGltfImageToGfx`

```tess
uploadHostGltfImageToGfx : fun
    R: Region
    id: GltfId
    img_idx: U32
    generate_mips: Bool = true
-> TextureHandle
    with [
        /ctrl/Err
        /mem/Read R
        /mem/Write R
        Alloc R
        GroutGfx
        GroutImage
        GroutGltf
    ]
```

Decode embedded image `(id, img_idx)` from `GroutGltf` through `GroutImage` and upload to `GroutGfx`.


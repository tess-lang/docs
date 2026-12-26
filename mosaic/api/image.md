# Module `/mosaic/image`

Mosaic Layer 3 image facade (`/mosaic/image`) built directly on Layer 2 `/grout/image`.

Re-exports portable image types, pure-Tess codecs (BMP, PNG, JPEG, KTX2), CPU mipmap
generation, pluggable `CodecRegistry`, and `"grout.image"`, and provides:
- `MosaicImage` — an RAII desktop wrapper owning a heap-pinned `ImageStore 'C` (for `PluginHost.attachImages`)
- `uploadImage`, `uploadMipSlice`, and `MosaicImage.uploadHostImage` — direct multi-mip uploads
  into Mosaic's bindless Vulkan 1.3 `ImageStore` via `Gpu.createImageWithMips` + `CommandBuffer.syncImageMip`.

| Item | Kind | Summary |
| --- | --- | --- |
| [`AlphaMode`](#alphamode) | Type |  |
| [`CodecRegistry`](#codecregistry) | Type |  |
| [`ColorSpace`](#colorspace) | Type |  |
| [`DecodeFn`](#decodefn) | Type |  |
| [`DecodeInfoFn`](#decodeinfofn) | Type |  |
| [`EncodeFn`](#encodefn) | Type |  |
| [`EncodeOptions`](#encodeoptions) | Type |  |
| [`GroutImage`](#groutimage) | Effect |  |
| [`Image`](#image) | Type |  |
| [`ImageCodec`](#imagecodec) | Type |  |
| [`ImageId`](#imageid) | Type |  |
| [`ImageInfo`](#imageinfo) | Type |  |
| [`ImageKind`](#imagekind) | Type |  |
| [`ImageStore`](#imagestore) | Type |  |
| [`JpegSubsampling`](#jpegsubsampling) | Type |  |
| [`Ktx2Supercompression`](#ktx2supercompression) | Type |  |
| [`MipFilter`](#mipfilter) | Type |  |
| [`MipLevel`](#miplevel) | Type |  |
| [`MosaicImage`](#mosaicimage) | Type | Scoped Layer 3 native image runtime owning a heap-pinned `/grout/image/ImageStore 'C`. |
| [`PixelFormat`](#pixelformat) | Type |  |
| [`ProbeFn`](#probefn) | Type |  |
| [`bmpCodec`](#bmpcodec) | Function |  |
| [`convertFormat`](#convertformat) | Function |  |
| [`decodeBmp`](#decodebmp) | Function |  |
| [`decodeJpeg`](#decodejpeg) | Function |  |
| [`decodeKtx2`](#decodektx2) | Function |  |
| [`decodePng`](#decodepng) | Function |  |
| [`encodeBmp`](#encodebmp) | Function |  |
| [`encodeJpeg`](#encodejpeg) | Function |  |
| [`encodeKtx2`](#encodektx2) | Function |  |
| [`encodePng`](#encodepng) | Function |  |
| [`generateMipmaps`](#generatemipmaps) | Function |  |
| [`generateMipmapsMax`](#generatemipmapsmax) | Function |  |
| [`jpegCodec`](#jpegcodec) | Function |  |
| [`ktx2Codec`](#ktx2codec) | Function |  |
| [`loadAssetImage`](#loadassetimage) | Function |  |
| [`maxMipLevels`](#maxmiplevels) | Function |  |
| [`max_image_dim`](#max_image_dim) | Constant |  |
| [`max_images`](#max_images) | Constant |  |
| [`mipDimension`](#mipdimension) | Function |  |
| [`pixelFormatIsCompressed`](#pixelformatiscompressed) | Function |  |
| [`pixelFormatRowStride`](#pixelformatrowstride) | Function |  |
| [`pixelFormatSurfaceBytes`](#pixelformatsurfacebytes) | Function |  |
| [`pixelFormatToMosaic`](#pixelformattomosaic) | Function | Map `(PixelFormat, ColorSpace)` to a native Mosaic Vulkan `Format`, or `null` when conversion is needed. |
| [`pngCodec`](#pngcodec) | Function |  |
| [`probeBmp`](#probebmp) | Function |  |
| [`probeBmpInfo`](#probebmpinfo) | Function |  |
| [`probeJpeg`](#probejpeg) | Function |  |
| [`probeJpegInfo`](#probejpeginfo) | Function |  |
| [`probeKtx2`](#probektx2) | Function |  |
| [`probeKtx2Info`](#probektx2info) | Function |  |
| [`probePng`](#probepng) | Function |  |
| [`probePngInfo`](#probepnginfo) | Function |  |
| [`runWithImageStore`](#runwithimagestore) | Function |  |
| [`uploadHostImageToGfx`](#uploadhostimagetogfx) | Function |  |
| [`uploadImage`](#uploadimage) | Function | Upload every mip level of a CPU `/grout/image/Image` into a bindless Vulkan 1.3 `~/gpu/image/Image`. |
| [`uploadImageToGfx`](#uploadimagetogfx) | Function |  |
| [`uploadMipSlice`](#uploadmipslice) | Function | Upload a single mip level `level` of `img` as a standalone 1-mip bindless Vulkan `Image` (useful for explicit per-level mipmap visualization in UI tools). |

## Effects

### `GroutImage`

```tess
GroutImage = effect
```

**Operations**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `decodeAuto` | `fun $R: Region, str R -> ImageId with [/mem/Read R]` |  |
| `decodeAs` | `fun $R: Region, str R, $R1: Region, str R1 -> ImageId with [/mem/Read R, /mem/Read R1]` |  |
| `generateMipmaps` | `fun ImageId, MipFilter -> Bool` |  |
| `encodeAs` | `fun ImageId, $R: Region, str R, U8 -> U32 with [/mem/Read R]` |  |
| `readEncodedBytes` | `fun $R: Region, str R -> U32 with [/mem/Write R]` |  |
| `width` | `fun ImageId -> U32` |  |
| `height` | `fun ImageId -> U32` |  |
| `format` | `fun ImageId -> PixelFormat` |  |
| `colorSpace` | `fun ImageId -> ColorSpace` |  |
| `alphaMode` | `fun ImageId -> AlphaMode` |  |
| `mipLevels` | `fun ImageId -> U32` |  |
| `mipWidth` | `fun ImageId, U32 -> U32` |  |
| `mipHeight` | `fun ImageId, U32 -> U32` |  |
| `mipByteLen` | `fun ImageId, U32 -> U32` |  |
| `mipRowStride` | `fun ImageId, U32 -> U32` |  |
| `readMipBytes` | `fun ImageId, U32, $R: Region, str R -> U32 with [/mem/Write R]` |  |
| `unload` | `fun ImageId -> ()` |  |

## Types

### `AlphaMode`

```tess
AlphaMode = AlphaMode
```

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.straight` | `0` |  |
| `.premultiplied` | `1` |  |
| `.opaque` | `2` |  |

### `CodecRegistry`

```tess
CodecRegistry : fun R: Region -> Type
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.codecs` | `ArrayList @0.0 struct { .name: str 'Constant = "", .extensions: str 'Constant = "", .priority: I32 = 0, .probe: opt ptr 'Constant (fun str @1.0, opt ptr @1.0 Opaque -> Bool with [/mem/Read @1.0]) = null, .decode_info: opt ptr 'Constant (fun str @1.0, opt ptr @1.0 Opaque -> ImageInfo with [/ctrl/Err, /mem/Read @1.0]) = null, .decode: opt ptr 'Constant (fun str @1.0, opt ptr @1.0 Opaque -> Image @1.0 with [/ctrl/Err, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]) = null, .encode: opt ptr 'Constant (fun ptr @1.0 (Image @1.0), EncodeOptions, opt ptr @1.0 Opaque -> ArrayList @1.0 U8 with [/ctrl/Err, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]) = null, .user_data: opt ptr @0.0 Opaque = null }` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `fun -> @1.1` |  |
| `withBuiltins` | `fun -> @1.1 with [/ctrl/Err, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `deinit` | `fun $Rs: Region, self: ptr Rs @2.1 -> () with [/mem/Read Rs, /mem/Write Rs, Alloc @2.0]` |  |
| `count` | `fun $Rs: Region, self: ptr Rs @1.1 -> USize with [/mem/Read Rs]` |  |
| `codecAt` | `fun $Rs: Region, self: ptr Rs @1.1, idx: USize -> struct { .name: str 'Constant = "", .extensions: str 'Constant = "", .priority: I32 = 0, .probe: opt ptr 'Constant (fun str @2.0, opt ptr @2.0 Opaque -> Bool with [/mem/Read @2.0]) = null, .decode_info: opt ptr 'Constant (fun str @2.0, opt ptr @2.0 Opaque -> ImageInfo with [/ctrl/Err, /mem/Read @2.0]) = null, .decode: opt ptr 'Constant (fun str @2.0, opt ptr @2.0 Opaque -> Image @2.0 with [/ctrl/Err, /mem/Read @2.0, /mem/Write @2.0, Alloc @2.0]) = null, .encode: opt ptr 'Constant (fun ptr @2.0 (Image @2.0), EncodeOptions, opt ptr @2.0 Opaque -> ArrayList @2.0 U8 with [/ctrl/Err, /mem/Read @2.0, /mem/Write @2.0, Alloc @2.0]) = null, .user_data: opt ptr @1.0 Opaque = null } with [/ctrl/Err, /mem/Read Rs, /mem/Read @1.0]` |  |
| `register` | `fun $Rs: Region, self: ptr Rs @1.1, codec: struct { .name: str 'Constant = "", .extensions: str 'Constant = "", .priority: I32 = 0, .probe: opt ptr 'Constant (fun str @2.0, opt ptr @2.0 Opaque -> Bool with [/mem/Read @2.0]) = null, .decode_info: opt ptr 'Constant (fun str @2.0, opt ptr @2.0 Opaque -> ImageInfo with [/ctrl/Err, /mem/Read @2.0]) = null, .decode: opt ptr 'Constant (fun str @2.0, opt ptr @2.0 Opaque -> Image @2.0 with [/ctrl/Err, /mem/Read @2.0, /mem/Write @2.0, Alloc @2.0]) = null, .encode: opt ptr 'Constant (fun ptr @2.0 (Image @2.0), EncodeOptions, opt ptr @2.0 Opaque -> ArrayList @2.0 U8 with [/ctrl/Err, /mem/Read @2.0, /mem/Write @2.0, Alloc @2.0]) = null, .user_data: opt ptr @1.0 Opaque = null } -> () with [/ctrl/Err, /mem/Read Rs, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `unregister` | `fun $Rs: Region, self: ptr Rs @1.1, $Rn: Region, name: str Rn -> Bool with [/mem/Read Rs, /mem/Read Rn, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0]` |  |
| `findByName` | `fun $Rs: Region, self: ptr Rs @1.1, $Rn: Region, name: str Rn -> opt USize with [/mem/Read Rs, /mem/Read Rn, /mem/Read @1.0]` |  |
| `findByExtension` | `fun $Rs: Region, self: ptr Rs @1.1, $Rp: Region, path_or_ext: str Rp -> opt USize with [/mem/Read Rs, /mem/Read Rp, /mem/Read @1.0]` |  |
| `detectOwned` | `fun $Rs: Region, self: ptr Rs @1.1, bytes: str @1.0 -> opt USize with [/mem/Read Rs, /mem/Read @1.0]` |  |
| `detect` | `fun $Rs: Region, self: ptr Rs @1.1, $Rb: Region, bytes: str Rb -> opt USize with [/ctrl/Err, /mem/Read Rs, /mem/Read Rb, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `probeInfoOwned` | `fun $Rs: Region, self: ptr Rs @1.1, bytes: str @1.0 -> ImageInfo with [/ctrl/Err, /mem/Read Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `probeInfo` | `fun $Rs: Region, self: ptr Rs @1.1, $Rb: Region, bytes: str Rb -> ImageInfo with [/ctrl/Err, /mem/Read Rs, /mem/Read Rb, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `decodeOwned` | `fun $Rs: Region, self: ptr Rs @2.1, bytes: str @2.0 -> Image @2.0 with [/ctrl/Err, /mem/Read Rs, /mem/Read @2.0, /mem/Write @2.0, Alloc @2.0]` |  |
| `decode` | `fun $Rs: Region, self: ptr Rs @2.1, $Rb: Region, bytes: str Rb -> Image @2.0 with [/ctrl/Err, /mem/Read Rs, /mem/Read Rb, /mem/Read @2.0, /mem/Write @2.0, Alloc @2.0]` |  |
| `decodeAsOwned` | `fun $Rs: Region, self: ptr Rs @1.1, $Rn: Region, name_or_ext: str Rn, bytes: str @1.0 -> Image @1.0 with [/ctrl/Err, /mem/Read Rs, /mem/Read Rn, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `decodeAs` | `fun $Rs: Region, self: ptr Rs @1.1, $Rn: Region, name_or_ext: str Rn, $Rb: Region, bytes: str Rb -> Image @1.0 with [/ctrl/Err, /mem/Read Rs, /mem/Read Rn, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0, /mem/Read Rb]` |  |
| `decodeAsset` | `fun $Rs: Region, self: ptr Rs @1.1, $Rm: Region, view: AssetBytes Rm -> Image @1.0 with [/ctrl/Err, /mem/Read Rs, /mem/Read Rm, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `encode` | `fun $Rs: Region, self: ptr Rs @2.1, $Rn: Region, name_or_ext: str Rn, $Ri: Region, img: ptr Ri (Image @2.0), opts: EncodeOptions = EncodeOptions { .jpeg_quality: 85, .jpeg_subsampling: .yuv420, .png_compression: 6, .ktx2_supercompression: .zlib, .include_mipmaps: true } -> ArrayList @2.0 U8 with [/ctrl/Err, /mem/Read Rs, /mem/Read Rn, /mem/Read @2.0, /mem/Write @2.0, Alloc @2.0, /mem/Read Ri]` |  |
| `encodeForPath` | `fun $Rs: Region, self: ptr Rs @1.1, $Rp: Region, path: str Rp, $Ri: Region, img: ptr Ri (Image @1.0), opts: EncodeOptions = EncodeOptions { .jpeg_quality: 85, .jpeg_subsampling: .yuv420, .png_compression: 6, .ktx2_supercompression: .zlib, .include_mipmaps: true } -> ArrayList @1.0 U8 with [/ctrl/Err, /mem/Read Rs, /mem/Read Rp, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0, /mem/Read Ri]` |  |
| `readFile` | `fun $Rs: Region, self: ptr Rs @1.1, $Rp: Region, path: str Rp -> Image @1.0 with [/ctrl/Err, /mem/Read Rs, /mem/Read Rp, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0, FsRead @1.0]` |  |
| `writeFile` | `fun $Rs: Region, self: ptr Rs @1.1, $Rp: Region, path: str Rp, $Ri: Region, img: ptr Ri (Image @1.0), opts: EncodeOptions = EncodeOptions { .jpeg_quality: 85, .jpeg_subsampling: .yuv420, .png_compression: 6, .ktx2_supercompression: .zlib, .include_mipmaps: true } -> () with [/ctrl/Err, /mem/Read Rs, /mem/Read Rp, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0, /mem/Read Ri, FsWrite @1.0]` |  |

### `ColorSpace`

```tess
ColorSpace = ColorSpace
```

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.srgb` | `0` |  |
| `.linear` | `1` |  |

### `DecodeFn`

```tess
DecodeFn : fun R: Region -> Type
```

### `DecodeInfoFn`

```tess
DecodeInfoFn : fun R: Region -> Type
```

### `EncodeFn`

```tess
EncodeFn : fun R: Region -> Type
```

### `EncodeOptions`

```tess
EncodeOptions = EncodeOptions
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.jpeg_quality` | `U8` |  |
| `.jpeg_subsampling` | `JpegSubsampling` |  |
| `.png_compression` | `U8` |  |
| `.ktx2_supercompression` | `Ktx2Supercompression` |  |
| `.include_mipmaps` | `Bool` |  |

### `Image`

```tess
Image : fun R: Region -> Type
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.width` | `U32` |  |
| `.height` | `U32` |  |
| `.depth` | `U32` |  |
| `.mip_levels` | `U32` |  |
| `.array_layers` | `U32` |  |
| `.face_count` | `U32` |  |
| `.kind` | `ImageKind` |  |
| `.format` | `PixelFormat` |  |
| `.color_space` | `ColorSpace` |  |
| `.alpha_mode` | `AlphaMode` |  |
| `.mips` | `ArrayList @0.0 MipLevel` |  |
| `.data` | `ArrayList @0.0 U8` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `@0.1 { .width: 0, .height: 0, .depth: 1, .mip_levels: 1, .array_layers: 1, .face_count: 1, .kind: .tex_2d, .format: .rgba8_unorm, .color_space: .srgb, .alpha_mode: .straight, .mips: ArrayList @0.0 MipLevel { .data: null, .count: 0, .capacity: 0 }, .data: ArrayList @0.0 U8 { .data: null, .count: 0, .capacity: 0 } }` |  |
| `init2D` | `fun width: U32, height: U32, format: PixelFormat = .rgba8_unorm, color_space: ColorSpace = .srgb, alpha_mode: AlphaMode = .straight -> @1.1 with [/ctrl/Err, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `initWithLayout` | `fun width: U32, height: U32, depth: U32, mip_levels: U32, array_layers: U32, face_count: U32, kind: ImageKind, format: PixelFormat, color_space: ColorSpace = .srgb, alpha_mode: AlphaMode = .straight -> @1.1 with [/ctrl/Err, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `fromPixels2D` | `fun width: U32, height: U32, format: PixelFormat, $Rs: Region, src_pixels: str Rs, color_space: ColorSpace = .srgb, alpha_mode: AlphaMode = .straight -> @1.1 with [/ctrl/Err, /mem/Read Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `deinit` | `fun $Rs: Region, self: ptr Rs @2.1 -> () with [/mem/Read Rs, /mem/Write Rs, Alloc @2.0]` |  |
| `isValid` | `fun $Rs: Region, self: ptr Rs @1.1 -> Bool with [/mem/Read Rs]` |  |
| `isCompressed` | `fun $Rs: Region, self: ptr Rs @1.1 -> Bool with [/mem/Read Rs]` |  |
| `info` | `fun $Rs: Region, self: ptr Rs @1.1 -> ImageInfo with [/mem/Read Rs]` |  |
| `subresourceIndex` | `fun $Rs: Region, self: ptr Rs @1.1, level: U32, layer: U32, face: U32 -> opt USize with [/mem/Read Rs]` |  |
| `subresourceInfo` | `fun $Rs: Region, self: ptr Rs @1.1, level: U32, layer: U32 = 0, face: U32 = 0 -> MipLevel with [/ctrl/Err, /mem/Read Rs, /mem/Read @1.0]` |  |
| `mipInfo` | `fun $Rs: Region, self: ptr Rs @1.1, level: U32 -> MipLevel with [/ctrl/Err, /mem/Read Rs, /mem/Read @1.0]` |  |
| `subresourceSlice` | `fun $Rs: Region, self: ptr Rs @1.1, level: U32, layer: U32 = 0, face: U32 = 0 -> str @1.0 with [/ctrl/Err, /mem/Read Rs, /mem/Read @1.0]` |  |
| `mipSlice` | `fun $Rs: Region, self: ptr Rs @1.1, level: U32 -> str @1.0 with [/ctrl/Err, /mem/Read Rs, /mem/Read @1.0]` |  |
| `pixels` | `fun $Rs: Region, self: ptr Rs @1.1 -> str @1.0 with [/ctrl/Err, /mem/Read Rs, /mem/Read @1.0]` |  |
| `getPixelRgba8` | `fun $Rs: Region, self: ptr Rs @1.1, x: U32, y: U32 -> array 4 U8 with [/ctrl/Err, /mem/Read Rs, /mem/Read @1.0]` |  |
| `setPixelRgba8` | `fun $Rs: Region, self: ptr Rs @1.1, x: U32, y: U32, rgba: array 4 U8 -> () with [/ctrl/Err, /mem/Read Rs, /mem/Read @1.0, /mem/Write @1.0]` |  |

### `ImageCodec`

```tess
ImageCodec : fun R: Region -> Type
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.name` | `str 'Constant` |  |
| `.extensions` | `str 'Constant` |  |
| `.priority` | `I32` |  |
| `.probe` | `opt ptr 'Constant (fun str @0.0, opt ptr @0.0 Opaque -> Bool with [/mem/Read @0.0])` |  |
| `.decode_info` | `opt ptr 'Constant (fun str @0.0, opt ptr @0.0 Opaque -> ImageInfo with [/ctrl/Err, /mem/Read @0.0])` |  |
| `.decode` | `opt ptr 'Constant (fun str @0.0, opt ptr @0.0 Opaque -> Image @0.0 with [/ctrl/Err, /mem/Read @0.0, /mem/Write @0.0, Alloc @0.0])` |  |
| `.encode` | `opt ptr 'Constant (fun ptr @0.0 (Image @0.0), EncodeOptions, opt ptr @0.0 Opaque -> ArrayList @0.0 U8 with [/ctrl/Err, /mem/Read @0.0, /mem/Write @0.0, Alloc @0.0])` |  |
| `.user_data` | `opt ptr @0.0 Opaque` |  |

### `ImageId`

```tess
ImageId = newtype U32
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

### `ImageInfo`

```tess
ImageInfo = ImageInfo
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.width` | `U32` |  |
| `.height` | `U32` |  |
| `.depth` | `U32` |  |
| `.mip_levels` | `U32` |  |
| `.array_layers` | `U32` |  |
| `.face_count` | `U32` |  |
| `.kind` | `ImageKind` |  |
| `.format` | `PixelFormat` |  |
| `.color_space` | `ColorSpace` |  |
| `.alpha_mode` | `AlphaMode` |  |

### `ImageKind`

```tess
ImageKind = ImageKind
```

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.tex_2d` | `0` |  |
| `.tex_2d_array` | `1` |  |
| `.cubemap` | `2` |  |
| `.tex_3d` | `3` |  |

### `ImageStore`

```tess
ImageStore : fun R: Region -> Type
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.registry` | `CodecRegistry @0.0` |  |
| `.slots` | `ArrayList @0.0 struct { .alive: Bool = false, .generation: U32 = 1, .image: Image @0.0 = Image @0.0 { .width: 0, .height: 0, .depth: 1, .mip_levels: 1, .array_layers: 1, .face_count: 1, .kind: .tex_2d, .format: .rgba8_unorm, .color_space: .srgb, .alpha_mode: .straight, .mips: ArrayList @0.0 MipLevel { .data: null, .count: 0, .capacity: 0 }, .data: ArrayList @0.0 U8 { .data: null, .count: 0, .capacity: 0 } } }` |  |
| `.last_encoded` | `ArrayList @0.0 U8` |  |
| `.active_count` | `U32` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun -> @1.1 with [/ctrl/Err, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `deinit` | `fun $Rs: Region, self: ptr Rs @2.1 -> () with [/mem/Read Rs, /mem/Write Rs, /mem/Read @2.0, /mem/Write @2.0, Alloc @2.0]` |  |
| `registryPtr` | `fun $Rs: Region, self: ptr Rs @1.1 -> ptr Rs (CodecRegistry @1.0)` |  |
| `activeCount` | `fun $Rs: Region, self: ptr Rs @1.1 -> U32 with [/mem/Read Rs]` |  |
| `insertImage` | `fun $Rs: Region, self: ptr Rs @1.1, img: Image @1.0 -> ImageId with [/ctrl/Err, /mem/Read Rs, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `getPtr` | `fun $Rs: Region, self: ptr Rs @2.1, id: ImageId -> opt ptr @2.0 (Image @2.0) with [/mem/Read Rs, /mem/Read @2.0]` |  |
| `decodeAuto` | `fun $Rs: Region, self: ptr Rs @1.1, $Rb: Region, bytes: str Rb -> ImageId with [/ctrl/Err, /mem/Read Rs, /mem/Read Rb, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `decodeAs` | `fun $Rs: Region, self: ptr Rs @2.1, $Rf: Region, format_name: str Rf, $Rb: Region, bytes: str Rb -> ImageId with [/ctrl/Err, /mem/Read Rs, /mem/Read Rf, /mem/Write Rs, /mem/Read @2.0, /mem/Write @2.0, Alloc @2.0, /mem/Read Rb]` |  |
| `decodeAsset` | `fun $Rs: Region, self: ptr Rs @2.1, $Rm: Region, view: AssetBytes Rm -> ImageId with [/ctrl/Err, /mem/Read Rs, /mem/Read Rm, /mem/Write Rs, /mem/Read @2.0, /mem/Write @2.0, Alloc @2.0]` |  |
| `generateMipmaps` | `fun $Rs: Region, self: ptr Rs @1.1, id: ImageId, filter: MipFilter = .lanczos3 -> Bool with [/ctrl/Err, /mem/Read Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `encodeAs` | `fun $Rs: Region, self: ptr Rs @1.1, id: ImageId, $Rf: Region, format_name: str Rf, opts: EncodeOptions = EncodeOptions { .jpeg_quality: 85, .jpeg_subsampling: .yuv420, .png_compression: 6, .ktx2_supercompression: .zlib, .include_mipmaps: true } -> U32 with [/ctrl/Err, /mem/Read Rs, /mem/Read Rf, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `lastEncodedBytes` | `fun $Rs: Region, self: ptr Rs @1.1 -> str @1.0 with [/mem/Read Rs]` |  |
| `info` | `fun $Rs: Region, self: ptr Rs @2.1, id: ImageId -> opt ImageInfo with [/mem/Read Rs, /mem/Read @2.0]` |  |
| `mipInfo` | `fun $Rs: Region, self: ptr Rs @2.1, id: ImageId, level: U32 -> opt MipLevel with [/mem/Read Rs, /mem/Read @2.0]` |  |
| `mipBytes` | `fun $Rs: Region, self: ptr Rs @1.1, id: ImageId, level: U32 -> str @1.0 with [/mem/Read Rs, /mem/Read @1.0]` |  |
| `unload` | `fun $Rs: Region, self: ptr Rs @1.1, id: ImageId -> Bool with [/mem/Read Rs, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |

### `JpegSubsampling`

```tess
JpegSubsampling = JpegSubsampling
```

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.yuv444` | `0` |  |
| `.yuv420` | `1` |  |

### `Ktx2Supercompression`

```tess
Ktx2Supercompression = Ktx2Supercompression
```

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.none` | `0` |  |
| `.zlib` | `1` |  |

### `MipFilter`

```tess
MipFilter = MipFilter
```

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.box` | `0` |  |
| `.triangle` | `1` |  |
| `.lanczos3` | `2` |  |
| `.kaiser` | `3` |  |
| `.nearest` | `4` |  |

### `MipLevel`

```tess
MipLevel = MipLevel
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.level` | `U32` |  |
| `.layer` | `U32` |  |
| `.face` | `U32` |  |
| `.width` | `U32` |  |
| `.height` | `U32` |  |
| `.depth` | `U32` |  |
| `.offset` | `USize` |  |
| `.byte_len` | `USize` |  |
| `.row_stride` | `U32` |  |

### `MosaicImage`

```tess
MosaicImage = newtype struct { .store_box: opt ptr 'C slice (ImageStore 'C) = null }
```

Scoped Layer 3 native image runtime owning a heap-pinned `/grout/image/ImageStore 'C`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.store_box` | `opt ptr 'C slice (ImageStore 'C)` | Heap-pinned `ImageStore 'C` (`1`-element slice so `PluginHost` pointers stay stable). |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun -> MosaicImage with [/ctrl/Err, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Initialize a new `MosaicImage` store pre-populated with BMP, PNG, JPEG, and KTX2 codecs. |
| `deinit` | `fun $R: Region, self: ptr R MosaicImage -> () with [/mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Release all resident images, codec registry, and store allocation. |
| `storePtr` | `fun $R: Region, self: ptr R MosaicImage -> ptr 'C (ImageStore 'C) with [/ctrl/Err, /mem/Read R]` | Borrow a stable pointer to the underlying `ImageStore 'C` (for `PluginHost.attachImages`). |
| `registryPtr` | `fun $R: Region, self: ptr R MosaicImage -> ptr 'C (CodecRegistry 'C) with [/ctrl/Err, /mem/Read R]` | Borrow a mutable pointer to the underlying `CodecRegistry 'C` to register custom codecs. |
| `run` | `fun $R: Region, self: ptr R MosaicImage, $Out: Type, $Rest: Row, body: (fun -> Out with [GroutImage, ...Rest]) -> Out with [/ctrl/Err, /mem/Read R, Alloc 'C, /mem/Read 'C, /mem/Write 'C, ...Rest]` | Discharge `GroutImage` operations directly against this host `ImageStore 'C`. |
| `uploadHostImage` | `fun $R: Region, self: ptr R MosaicImage, $RG: Region, gpu: ptr RG Gpu, $RC: Region, cmd: ptr RC CommandBuffer, id: ImageId -> Image with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read RG, /mem/Write RG, /mem/Write RC, /mem/Read RC, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Upload all mip levels of a host-resident `ImageId` directly into a bindless Vulkan `Image`. |
| `activeCount` | `fun $R: Region, self: ptr R MosaicImage -> U32 with [/mem/Read R, /mem/Read 'C]` | Return the number of currently resident images in the store. |

### `PixelFormat`

```tess
PixelFormat = PixelFormat
```

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.r8_unorm` | `0` |  |
| `.rg8_unorm` | `1` |  |
| `.rgb8_unorm` | `2` |  |
| `.rgba8_unorm` | `3` |  |
| `.bgra8_unorm` | `4` |  |
| `.r16_unorm` | `5` |  |
| `.rgba16_unorm` | `6` |  |
| `.rgba16_float` | `7` |  |
| `.rgba32_float` | `8` |  |
| `.bc1_rgba_unorm` | `9` |  |
| `.bc3_rgba_unorm` | `10` |  |
| `.bc4_r_unorm` | `11` |  |
| `.bc5_rg_unorm` | `12` |  |
| `.bc6h_rgb_ufloat` | `13` |  |
| `.bc7_rgba_unorm` | `14` |  |
| `.etc2_rgba8_unorm` | `15` |  |
| `.astc_4x4_unorm` | `16` |  |

### `ProbeFn`

```tess
ProbeFn : fun R: Region -> Type
```

## Constants

### `max_image_dim`

```tess
max_image_dim : U32
```

### `max_images`

```tess
max_images : USize
```

## Functions

### `bmpCodec`

```tess
bmpCodec : fun
    R: Region
-> struct { .name: str 'Constant = "", .extensions: str 'Constant = "", .priority: I32 = 0, .probe: opt ptr 'Constant (fun str R, opt ptr R Opaque -> Bool with [/mem/Read R]) = null, .decode_info: opt ptr 'Constant (fun str R, opt ptr R Opaque -> ImageInfo with [/ctrl/Err, /mem/Read R]) = null, .decode: opt ptr 'Constant (fun str R, opt ptr R Opaque -> Image R with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R]) = null, .encode: opt ptr 'Constant (fun ptr R (Image R), EncodeOptions, opt ptr R Opaque -> ArrayList R U8 with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R]) = null, .user_data: opt ptr R Opaque = null }
```

### `convertFormat`

```tess
convertFormat : fun
    R: Region
    $Rs: Region
    $Rsrc: Region
    src: ptr Rs (Image Rsrc)
    dst_format: PixelFormat
    dst_color_space: ColorSpace
    dst_alpha_mode: AlphaMode = .straight
-> Image R
    with [
        /ctrl/Err
        /mem/Read R
        /mem/Read Rsrc
        /mem/Write R
        /mem/Read Rs
        Alloc R
    ]
```

### `decodeBmp`

```tess
decodeBmp : fun R: Region, $Rb: Region, bytes: str Rb -> Image R
    with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read Rb, Alloc R]
```

### `decodeJpeg`

```tess
decodeJpeg : fun R: Region, $Rb: Region, bytes: str Rb -> Image R
    with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read Rb, Alloc R]
```

### `decodeKtx2`

```tess
decodeKtx2 : fun R: Region, $Rb: Region, bytes: str Rb -> Image R
    with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read Rb, Alloc R]
```

### `decodePng`

```tess
decodePng : fun R: Region, $Rb: Region, bytes: str Rb -> Image R
    with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read Rb, Alloc R]
```

### `encodeBmp`

```tess
encodeBmp : fun
    R: Region
    $Ri: Region
    $Rimg: Region
    img: ptr Ri (Image Rimg)
    _opts: EncodeOptions = EncodeOptions { .jpeg_quality: 85, .jpeg_subsampling: .yuv420, .png_compression: 6, .ktx2_supercompression: .zlib, .include_mipmaps: true }
-> ArrayList R U8
    with [
        /ctrl/Err
        /mem/Read R
        /mem/Read Rimg
        /mem/Write R
        /mem/Read Ri
        Alloc R
    ]
```

### `encodeJpeg`

```tess
encodeJpeg : fun
    R: Region
    $Ri: Region
    $Rimg: Region
    img: ptr Ri (Image Rimg)
    opts: EncodeOptions = EncodeOptions { .jpeg_quality: 85, .jpeg_subsampling: .yuv420, .png_compression: 6, .ktx2_supercompression: .zlib, .include_mipmaps: true }
-> ArrayList R U8
    with [
        /ctrl/Err
        /mem/Read R
        /mem/Read Rimg
        /mem/Write R
        /mem/Read Ri
        Alloc R
    ]
```

### `encodeKtx2`

```tess
encodeKtx2 : fun
    R: Region
    $Ri: Region
    $Rimg: Region
    img: ptr Ri (Image Rimg)
    opts: EncodeOptions = EncodeOptions { .jpeg_quality: 85, .jpeg_subsampling: .yuv420, .png_compression: 6, .ktx2_supercompression: .zlib, .include_mipmaps: true }
-> ArrayList R U8
    with [
        /ctrl/Err
        /mem/Read R
        /mem/Read Rimg
        /mem/Write R
        /mem/Read Ri
        Alloc R
    ]
```

### `encodePng`

```tess
encodePng : fun
    R: Region
    $Ri: Region
    $Rimg: Region
    img: ptr Ri (Image Rimg)
    opts: EncodeOptions = EncodeOptions { .jpeg_quality: 85, .jpeg_subsampling: .yuv420, .png_compression: 6, .ktx2_supercompression: .zlib, .include_mipmaps: true }
-> ArrayList R U8
    with [
        /ctrl/Err
        /mem/Read R
        /mem/Read Rimg
        /mem/Write R
        /mem/Read Ri
        Alloc R
    ]
```

### `generateMipmaps`

```tess
generateMipmaps : fun
    R: Region
    $Rs: Region
    $Rsrc: Region
    src: ptr Rs (Image Rsrc)
    filter: MipFilter = .lanczos3
-> Image R
    with [
        /ctrl/Err
        /mem/Read R
        /mem/Read Rsrc
        /mem/Write R
        /mem/Read Rs
        Alloc R
    ]
```

### `generateMipmapsMax`

```tess
generateMipmapsMax : fun
    R: Region
    $Rs: Region
    $Rsrc: Region
    src: ptr Rs (Image Rsrc)
    max_levels: U32
    filter: MipFilter = .lanczos3
-> Image R
    with [
        /ctrl/Err
        /mem/Read R
        /mem/Read Rsrc
        /mem/Write R
        /mem/Read Rs
        Alloc R
    ]
```

### `jpegCodec`

```tess
jpegCodec : fun
    R: Region
-> struct { .name: str 'Constant = "", .extensions: str 'Constant = "", .priority: I32 = 0, .probe: opt ptr 'Constant (fun str R, opt ptr R Opaque -> Bool with [/mem/Read R]) = null, .decode_info: opt ptr 'Constant (fun str R, opt ptr R Opaque -> ImageInfo with [/ctrl/Err, /mem/Read R]) = null, .decode: opt ptr 'Constant (fun str R, opt ptr R Opaque -> Image R with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R]) = null, .encode: opt ptr 'Constant (fun ptr R (Image R), EncodeOptions, opt ptr R Opaque -> ArrayList R U8 with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R]) = null, .user_data: opt ptr R Opaque = null }
```

### `ktx2Codec`

```tess
ktx2Codec : fun
    R: Region
-> struct { .name: str 'Constant = "", .extensions: str 'Constant = "", .priority: I32 = 0, .probe: opt ptr 'Constant (fun str R, opt ptr R Opaque -> Bool with [/mem/Read R]) = null, .decode_info: opt ptr 'Constant (fun str R, opt ptr R Opaque -> ImageInfo with [/ctrl/Err, /mem/Read R]) = null, .decode: opt ptr 'Constant (fun str R, opt ptr R Opaque -> Image R with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R]) = null, .encode: opt ptr 'Constant (fun ptr R (Image R), EncodeOptions, opt ptr R Opaque -> ArrayList R U8 with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R]) = null, .user_data: opt ptr R Opaque = null }
```

### `loadAssetImage`

```tess
loadAssetImage : fun $Rm: Region, view: AssetBytes Rm -> ImageId
    with [/mem/Read Rm, GroutImage]
```

### `maxMipLevels`

```tess
maxMipLevels : fun width: U32, height: U32, depth: U32 = 1 -> U32
```

### `mipDimension`

```tess
mipDimension : fun base: U32, level: U32 -> U32
```

### `pixelFormatIsCompressed`

```tess
pixelFormatIsCompressed : fun fmt: PixelFormat -> Bool
```

### `pixelFormatRowStride`

```tess
pixelFormatRowStride : fun fmt: PixelFormat, width: U32 -> U32
```

### `pixelFormatSurfaceBytes`

```tess
pixelFormatSurfaceBytes : fun fmt: PixelFormat, width: U32, height: U32 -> USize
```

### `pixelFormatToMosaic`

```tess
pixelFormatToMosaic : fun fmt: PixelFormat, cs: ColorSpace -> opt Format
```

Map `(PixelFormat, ColorSpace)` to a native Mosaic Vulkan `Format`, or `null` when conversion is needed.

### `pngCodec`

```tess
pngCodec : fun
    R: Region
-> struct { .name: str 'Constant = "", .extensions: str 'Constant = "", .priority: I32 = 0, .probe: opt ptr 'Constant (fun str R, opt ptr R Opaque -> Bool with [/mem/Read R]) = null, .decode_info: opt ptr 'Constant (fun str R, opt ptr R Opaque -> ImageInfo with [/ctrl/Err, /mem/Read R]) = null, .decode: opt ptr 'Constant (fun str R, opt ptr R Opaque -> Image R with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R]) = null, .encode: opt ptr 'Constant (fun ptr R (Image R), EncodeOptions, opt ptr R Opaque -> ArrayList R U8 with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R]) = null, .user_data: opt ptr R Opaque = null }
```

### `probeBmp`

```tess
probeBmp : fun $R: Region, bytes: str R -> Bool with [/mem/Read R]
```

### `probeBmpInfo`

```tess
probeBmpInfo : fun $R: Region, bytes: str R -> ImageInfo
    with [/ctrl/Err, /mem/Read R]
```

### `probeJpeg`

```tess
probeJpeg : fun $R: Region, bytes: str R -> Bool with [/mem/Read R]
```

### `probeJpegInfo`

```tess
probeJpegInfo : fun $R: Region, bytes: str R -> ImageInfo
    with [/ctrl/Err, /mem/Read R]
```

### `probeKtx2`

```tess
probeKtx2 : fun $R: Region, bytes: str R -> Bool with [/mem/Read R]
```

### `probeKtx2Info`

```tess
probeKtx2Info : fun $R: Region, bytes: str R -> ImageInfo
    with [/ctrl/Err, /mem/Read R]
```

### `probePng`

```tess
probePng : fun $R: Region, bytes: str R -> Bool with [/mem/Read R]
```

### `probePngInfo`

```tess
probePngInfo : fun $R: Region, bytes: str R -> ImageInfo
    with [/ctrl/Err, /mem/Read R]
```

### `runWithImageStore`

```tess
runWithImageStore : fun
    $Rs: Region
    $Rm: Region
    st: ptr Rs (ImageStore Rm)
    $Out: Type
    $Rest: Row
    body: (fun -> Out with [GroutImage, ...Rest])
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

### `uploadHostImageToGfx`

```tess
uploadHostImageToGfx : fun
    R: Region
    id: ImageId
    usage: U32 = /op/convert U32 1 bshl 0 bor /op/convert U32 1 bshl 4
-> TextureHandle
    with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R, GroutGfx, GroutImage]
```

### `uploadImage`

```tess
uploadImage : fun
    $RG: Region
    gpu: ptr RG Gpu
    $RC: Region
    cmd: ptr RC CommandBuffer
    $Ri: Region
    $Rm: Region
    img: ptr Ri (Image Rm)
-> Image
    with [
        /host/Interop
        /ctrl/Err
        /mem/Read RG
        /mem/Read RC
        /mem/Write RC
        /mem/Write RG
        /mem/Read Ri
        /mem/Read Rm
        Alloc 'C
        /mem/Read 'C
        /mem/Write 'C
    ]
```

Upload every mip level of a CPU `/grout/image/Image` into a bindless Vulkan 1.3 `~/gpu/image/Image`.

Automatically promotes `.rgb8_unorm` or 16-bit integer formats to `.rgba8_unorm` for universal
sampled Vulkan texture compatibility.

### `uploadImageToGfx`

```tess
uploadImageToGfx : fun
    R: Region
    $Ri: Region
    $Rimg: Region
    img: ptr Ri (Image Rimg)
    usage: U32 = /op/convert U32 1 bshl 0 bor /op/convert U32 1 bshl 4
-> TextureHandle
    with [
        /ctrl/Err
        /mem/Read R
        /mem/Read Rimg
        /mem/Write R
        /mem/Read Ri
        Alloc R
        GroutGfx
    ]
```

### `uploadMipSlice`

```tess
uploadMipSlice : fun
    $RG: Region
    gpu: ptr RG Gpu
    $RC: Region
    cmd: ptr RC CommandBuffer
    $Ri: Region
    $Rm: Region
    img: ptr Ri (Image Rm)
    level: U32
-> Image
    with [
        /host/Interop
        /ctrl/Err
        /mem/Read RG
        /mem/Read RC
        /mem/Write RC
        /mem/Write RG
        /mem/Read Ri
        /mem/Read Rm
        Alloc 'C
        /mem/Read 'C
        /mem/Write 'C
    ]
```

Upload a single mip level `level` of `img` as a standalone 1-mip bindless Vulkan `Image`
(useful for explicit per-level mipmap visualization in UI tools).


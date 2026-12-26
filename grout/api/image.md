# Module `/grout/image`

Layer 2 freestanding image read/write, mipmap, and pluggable codec module (`/grout/image`).

Provides:
- Unified multi-mip / multi-layer `Image R` container (`PixelFormat`, `ColorSpace`, `AlphaMode`, `ImageKind`, `MipLevel`, `ImageInfo`, `EncodeOptions`, `ImageId`)
- Pure-Tess freestanding read/write codecs for BMP (`decodeBmp`, `encodeBmp`), PNG (`decodePng`, `encodePng`), JPEG (`decodeJpeg`, `encodeJpeg`), and KTX2 (`decodeKtx2`, `encodeKtx2`) sharing `/compress` zlib/DEFLATE & CRC-32
- sRGB-aware, alpha-weighted CPU mipmap chain generation (`generateMipmaps`, `generateMipmapsMax`) and pixel format conversion (`convertFormat`)
- Pluggable user-defined codec architecture (`ImageCodec R`, `CodecRegistry R`) with magic-byte detection, extension dispatch, `AssetBytes`, and `/fs` helpers
- Host-side generational `ImageStore R`, compiler-lowered `GroutImage` (`"grout.image"`) boundary effect, and `/grout/gfx` mipmap upload helpers (`uploadImageToGfx`, `uploadHostImageToGfx`).

| Item | Kind | Summary |
| --- | --- | --- |
| [`AlphaMode`](#alphamode) | Type | Alpha channel premultiplication convention. |
| [`CodecRegistry`](#codecregistry) | Type | Runtime registry of built-in and user-defined image codecs allocated in region `R`. |
| [`ColorSpace`](#colorspace) | Type | Transfer function / color space interpretation of color channels. |
| [`DecodeFn`](#decodefn) | Type | Full image decoder callback turning encoded bytes into an `Image R`. |
| [`DecodeInfoFn`](#decodeinfofn) | Type | Fast header-only metadata reader callback. |
| [`EncodeFn`](#encodefn) | Type | Full image encoder callback turning an `Image R` and `EncodeOptions` into encoded bytes. |
| [`EncodeOptions`](#encodeoptions) | Type | Format-agnostic encoding configuration passed to codecs and `CodecRegistry.encode`. |
| [`GroutImage`](#groutimage) | Effect | Compiler-lowered boundary effect (`"grout.image"`) enabling Wasm mods to offload image decoding, mipmap generation, encoding, and host custom codecs to the host `ImageStore`. |
| [`Image`](#image) | Type | Unified CPU-side image and mipmap container owned by allocator region `R`. |
| [`ImageCodec`](#imagecodec) | Type | Descriptor for one built-in or user-defined image codec registered in `CodecRegistry R`. |
| [`ImageId`](#imageid) | Type | Generational 32-bit handle identifying a host-resident image inside `ImageStore` (`0` is invalid). |
| [`ImageInfo`](#imageinfo) | Type | Lightweight header metadata returned by fast `probeInfo` or `Image.info`. |
| [`ImageKind`](#imagekind) | Type | Texture dimensionality and layering classification. |
| [`ImageStore`](#imagestore) | Type | Host-side image decoder/encoder store managing generational `ImageId` handles in region `R`. |
| [`JpegSubsampling`](#jpegsubsampling) | Type | Chroma subsampling mode for JPEG encoding. |
| [`Ktx2Supercompression`](#ktx2supercompression) | Type | Supercompression scheme applied to mip payloads when encoding KTX2 containers. |
| [`MipFilter`](#mipfilter) | Type | Resampling filter kernel used for CPU mipmap generation. |
| [`MipLevel`](#miplevel) | Type | Descriptor locating one subresource `(level, layer, face)` inside `Image.data`. |
| [`PixelFormat`](#pixelformat) | Type | Pixel or GPU block-compressed surface format stored in an `Image R`. |
| [`ProbeFn`](#probefn) | Type | Magic-byte sniffer callback returning `true` when `bytes` belongs to this codec. |
| [`VkFormatMapping`](#vkformatmapping) | Type | Decoded `(PixelFormat, ColorSpace)` pair mapped from a Vulkan `VkFormat` discriminant. |
| [`bmpCodec`](#bmpcodec) | Function | Construct the built-in Windows BMP `ImageCodec R`. |
| [`codec_bmp`](#codec_bmp) | Constant | Pure-Tess Windows BMP decoder and encoder submodule. |
| [`codec_jpeg`](#codec_jpeg) | Constant | Pure-Tess JPEG (SOF0/SOF1/SOF2) decoder and baseline encoder submodule. |
| [`codec_ktx2`](#codec_ktx2) | Constant | Pure-Tess KTX2 (Khronos Texture 2.0) decoder and encoder submodule. |
| [`codec_png`](#codec_png) | Constant | Pure-Tess PNG (RFC 2083) decoder and encoder submodule. |
| [`contract`](#contract) | Constant | Compiler-lowered `GroutImage` boundary effect and `/grout/gfx` upload helpers submodule. |
| [`convertFormat`](#convertformat) | Function | Convert every subresource of an uncompressed `Image` to a target pixel format, color space, and alpha mode, preserving all mip levels, array layers, and cubemap faces. |
| [`decodeBmp`](#decodebmp) | Function | Decode a BMP byte slice into an `Image R` (`.rgb8_unorm` for opaque or `.rgba8_unorm` for alpha). |
| [`decodeJpeg`](#decodejpeg) | Function | Decode a JPEG byte slice (`SOF0`, `SOF1`, or `SOF2`) into an `Image R` (`.r8_unorm` or `.rgb8_unorm`). |
| [`decodeKtx2`](#decodektx2) | Function | Decode a KTX2 container (including all mip levels, layers, faces, and zlib supercompression) into `Image R`. |
| [`decodePng`](#decodepng) | Function | Decode a PNG byte slice into a straight-alpha `Image R`. |
| [`encodeBmp`](#encodebmp) | Function | Encode mip level `0` of `img` into a Windows BMP byte buffer (24-bit BGR or 32-bit V4 BGRA). |
| [`encodeJpeg`](#encodejpeg) | Function | Encode mip level `0` of `img` into a JFIF Baseline (`SOF0`) JPEG byte buffer. |
| [`encodeKtx2`](#encodektx2) | Function | Encode `img` (including all mip levels when `opts.include_mipmaps == true`, array layers, cubemap faces, and optional Zlib supercompression) into a spec-compliant KTX2 v2.0 buffer. |
| [`encodePng`](#encodepng) | Function | Encode mip level `0` of `img` into a PNG byte buffer with adaptive per-row filtering. |
| [`f16ToF32`](#f16tof32) | Function | Decode an IEEE 754 binary16 bit pattern (`U16`) into `F32`. |
| [`f32ToF16`](#f32tof16) | Function | Encode an `F32` value into an IEEE 754 binary16 bit pattern (`U16`, round-to-nearest-even). |
| [`generateMipmaps`](#generatemipmaps) | Function | Generate a full mipmap chain down to `1x1` from mip level `0` of `src`. |
| [`generateMipmapsMax`](#generatemipmapsmax) | Function | Generate up to `max_levels` mipmap levels from mip level `0` of `src` using sRGB-aware linear filtering and alpha-weighted premultiplied resampling. |
| [`jpegCodec`](#jpegcodec) | Function | Construct the built-in JPEG `ImageCodec R`. |
| [`ktx2Codec`](#ktx2codec) | Function | Construct the built-in KTX2 `ImageCodec R`. |
| [`linearToSrgb`](#lineartosrgb) | Function | Convert a single linear light channel in `[0.0, 1.0]` to sRGB using the IEC 61966-2-1 curve. |
| [`linearToSrgbU8`](#lineartosrgbu8) | Function | Convert a linear `F32` sample in `[0.0, 1.0]` to a rounded 8-bit sRGB sample. |
| [`loadAssetImage`](#loadassetimage) | Function | Auto-detect and decode an `/grout/asset/AssetBytes` view via `GroutImage`. |
| [`maxMipLevels`](#maxmiplevels) | Function | Compute the full mipmap chain length for dimensions `(width, height, depth)`. |
| [`max_image_dim`](#max_image_dim) | Constant | Maximum accepted image dimension on decode (guards against corrupted header OOMs). |
| [`max_images`](#max_images) | Constant | Maximum number of concurrently resident images in an `ImageStore`. |
| [`mipDimension`](#mipdimension) | Function | Compute the dimension at mip level `level` (`max(1, base >> level)`). |
| [`mipmap`](#mipmap) | Constant | Pure-Tess pixel conversion and sRGB/alpha-aware CPU mipmap generation submodule. |
| [`module_version`](#module_version) | Constant | Version tag of the `/grout/image` module contract. |
| [`pixelFormatBlockHeight`](#pixelformatblockheight) | Function | Return block height in texels (`1` for uncompressed formats, `4` for 4x4 block-compressed formats). |
| [`pixelFormatBlockWidth`](#pixelformatblockwidth) | Function | Return block width in texels (`1` for uncompressed formats, `4` for 4x4 block-compressed formats). |
| [`pixelFormatBytesPerBlock`](#pixelformatbytesperblock) | Function | Return bytes per texel (uncompressed) or bytes per block (block-compressed). |
| [`pixelFormatChannels`](#pixelformatchannels) | Function | Return channel count (`1..4`) of `fmt`. |
| [`pixelFormatFromVk`](#pixelformatfromvk) | Function | Map a Vulkan `VkFormat` integer discriminant to `(PixelFormat, ColorSpace)`, or `null` if unsupported. |
| [`pixelFormatIsCompressed`](#pixelformatiscompressed) | Function | Return `true` when `fmt` is a GPU block-compressed format rather than raw uncompressed pixels. |
| [`pixelFormatRowStride`](#pixelformatrowstride) | Function | Compute tightly packed byte row stride for `width` texels in `fmt`. |
| [`pixelFormatSurfaceBytes`](#pixelformatsurfacebytes) | Function | Compute total tightly packed byte size of one 2D slice `(width, height)` in `fmt`. |
| [`pixelFormatToGfx`](#pixelformattogfx) | Function | Map `(PixelFormat, ColorSpace)` to a portable `/grout/gfx/TextureFormat`, or `null` if conversion is needed. |
| [`pixelFormatToVk`](#pixelformattovk) | Function | Map `(PixelFormat, ColorSpace)` to its canonical Vulkan `VkFormat` discriminant (for KTX2). |
| [`pngCodec`](#pngcodec) | Function | Construct the built-in PNG `ImageCodec R`. |
| [`probeBmp`](#probebmp) | Function | Fast magic-byte probe returning `true` when `bytes` begins with a valid BMP header. |
| [`probeBmpInfo`](#probebmpinfo) | Function | Parse BMP header metadata without decoding pixel data. |
| [`probeJpeg`](#probejpeg) | Function | Fast magic-byte probe returning `true` when `bytes` begins with the JPEG `SOI` + marker prefix. |
| [`probeJpegInfo`](#probejpeginfo) | Function | Parse JPEG header metadata (`SOF0`/`SOF1`/`SOF2`) without decoding entropy scans. |
| [`probeKtx2`](#probektx2) | Function | Fast magic-byte probe returning `true` when `bytes` begins with the 12-byte KTX2 identifier. |
| [`probeKtx2Info`](#probektx2info) | Function | Parse KTX2 header and Data Format Descriptor metadata without decompressing mip levels. |
| [`probePng`](#probepng) | Function | Fast magic-byte probe returning `true` when `bytes` begins with the 8-byte PNG signature. |
| [`probePngInfo`](#probepnginfo) | Function | Parse PNG header metadata (`IHDR`, `tRNS`, `sRGB`, `gAMA`) without decompressing `IDAT`. |
| [`registry`](#registry) | Constant | Pluggable `ImageCodec R` descriptor and `CodecRegistry R` submodule. |
| [`runWithImageStore`](#runwithimagestore) | Function | Discharge `GroutImage` directly against a freestanding `ImageStore Rm` (zero `/host/Interop`). |
| [`srgbToLinear`](#srgbtolinear) | Function | Convert a single sRGB channel in `[0.0, 1.0]` to linear light using the IEC 61966-2-1 curve. |
| [`srgbU8ToLinear`](#srgbu8tolinear) | Function | Fast LUT-backed conversion of an 8-bit sRGB sample to linear `F32`. |
| [`store`](#store) | Constant | Host-side generational `ImageStore R` submodule. |
| [`types`](#types) | Constant | Core pixel formats, mipmap descriptors, generational `ImageId`, and `Image R` submodule. |
| [`uploadHostImageToGfx`](#uploadhostimagetogfx) | Function | Upload all mip levels of a host-decoded `GroutImage` handle into a newly created `/grout/gfx/TextureHandle`. |
| [`uploadImageToGfx`](#uploadimagetogfx) | Function | Upload a freestanding CPU `Image R` (all mip levels) into a newly created `/grout/gfx/TextureHandle`. |

## Effects

### `GroutImage`

```tess
GroutImage = effect
```

Compiler-lowered boundary effect (`"grout.image"`) enabling Wasm mods to offload image
decoding, mipmap generation, encoding, and host custom codecs to the host `ImageStore`.

**Operations**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `decodeAuto` | `fun $R: Region, str R -> ImageId with [/mem/Read R]` | Auto-detect and decode encoded image bytes into a host `ImageId` (`invalid` on error). |
| `decodeAs` | `fun $R: Region, str R, $R1: Region, str R1 -> ImageId with [/mem/Read R, /mem/Read R1]` | Explicitly decode `bytes` using host codec `format_name`, returning `ImageId` (`invalid` on error). |
| `generateMipmaps` | `fun ImageId, MipFilter -> Bool` | Generate a full mipmap chain in place on host image `id` using `filter`. |
| `encodeAs` | `fun ImageId, $R: Region, str R, U8 -> U32 with [/mem/Read R]` | Encode host image `id` using `format_name` and `quality` (`1..=100`), returning encoded byte length (`0` on error). |
| `readEncodedBytes` | `fun $R: Region, str R -> U32 with [/mem/Write R]` | Copy bytes from the most recent `encodeAs` output into `dst`, returning bytes copied. |
| `width` | `fun ImageId -> U32` | Return base width in texels of `id` (`0` if invalid). |
| `height` | `fun ImageId -> U32` | Return base height in texels of `id` (`0` if invalid). |
| `format` | `fun ImageId -> PixelFormat` | Return `PixelFormat` of `id`. |
| `colorSpace` | `fun ImageId -> ColorSpace` | Return `ColorSpace` of `id`. |
| `alphaMode` | `fun ImageId -> AlphaMode` | Return `AlphaMode` of `id`. |
| `mipLevels` | `fun ImageId -> U32` | Return mipmap level count of `id` (`0` if invalid). |
| `mipWidth` | `fun ImageId, U32 -> U32` | Return width in texels of mip level `level` of `id` (`0` if out of range). |
| `mipHeight` | `fun ImageId, U32 -> U32` | Return height in texels of mip level `level` of `id` (`0` if out of range). |
| `mipByteLen` | `fun ImageId, U32 -> U32` | Return byte length of mip level `level` of `id` (`0` if out of range). |
| `mipRowStride` | `fun ImageId, U32 -> U32` | Return row byte stride of mip level `level` of `id` (`0` if out of range). |
| `readMipBytes` | `fun ImageId, U32, $R: Region, str R -> U32 with [/mem/Write R]` | Copy raw pixel/block bytes of `(id, level)` into `dst`, returning bytes copied. |
| `unload` | `fun ImageId -> ()` | Release host image `id`. |

## Types

### `AlphaMode`

```tess
AlphaMode = AlphaMode
```

Alpha channel premultiplication convention.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.straight` | `0` | Unassociated (straight) alpha where RGB is independent of alpha. |
| `.premultiplied` | `1` | Associated (premultiplied) alpha where RGB is already multiplied by alpha. |
| `.opaque` | `2` | Fully opaque image (no meaningful transparency). |

### `CodecRegistry`

```tess
CodecRegistry : fun R: Region -> Type
```

Runtime registry of built-in and user-defined image codecs allocated in region `R`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.codecs` | `ArrayList R struct { .name: str 'Constant = "", .extensions: str 'Constant = "", .priority: I32 = 0, .probe: opt ptr 'Constant (fun str R, opt ptr R Opaque -> Bool with [/mem/Read R]) = null, .decode_info: opt ptr 'Constant (fun str R, opt ptr R Opaque -> ImageInfo with [/ctrl/Err, /mem/Read R]) = null, .decode: opt ptr 'Constant (fun str R, opt ptr R Opaque -> Image R with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R]) = null, .encode: opt ptr 'Constant (fun ptr R (Image R), EncodeOptions, opt ptr R Opaque -> ArrayList R U8 with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R]) = null, .user_data: opt ptr R Opaque = null }` | Registered codecs sorted by descending `.priority` (ties favor later registrations). |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `fun -> CodecRegistry R` | Create an empty `CodecRegistry R` with no codecs registered. |
| `withBuiltins` | `fun -> CodecRegistry R with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R]` | Create a `CodecRegistry R` pre-populated with built-in PNG, JPEG, BMP, and KTX2 codecs. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (CodecRegistry R) -> () with [/mem/Read Rs, /mem/Write Rs, Alloc R]` | Release codec table memory. |
| `count` | `fun $Rs: Region, self: ptr Rs (CodecRegistry R) -> USize with [/mem/Read Rs]` | Return the number of registered codecs. |
| `codecAt` | `fun $Rs: Region, self: ptr Rs (CodecRegistry R), idx: USize -> struct { .name: str 'Constant = "", .extensions: str 'Constant = "", .priority: I32 = 0, .probe: opt ptr 'Constant (fun str R, opt ptr R Opaque -> Bool with [/mem/Read R]) = null, .decode_info: opt ptr 'Constant (fun str R, opt ptr R Opaque -> ImageInfo with [/ctrl/Err, /mem/Read R]) = null, .decode: opt ptr 'Constant (fun str R, opt ptr R Opaque -> Image R with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R]) = null, .encode: opt ptr 'Constant (fun ptr R (Image R), EncodeOptions, opt ptr R Opaque -> ArrayList R U8 with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R]) = null, .user_data: opt ptr R Opaque = null } with [/ctrl/Err, /mem/Read R, /mem/Read Rs]` | Return the codec descriptor at sorted index `idx`. |
| `register` | `fun $Rs: Region, self: ptr Rs (CodecRegistry R), codec: struct { .name: str 'Constant = "", .extensions: str 'Constant = "", .priority: I32 = 0, .probe: opt ptr 'Constant (fun str R, opt ptr R Opaque -> Bool with [/mem/Read R]) = null, .decode_info: opt ptr 'Constant (fun str R, opt ptr R Opaque -> ImageInfo with [/ctrl/Err, /mem/Read R]) = null, .decode: opt ptr 'Constant (fun str R, opt ptr R Opaque -> Image R with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R]) = null, .encode: opt ptr 'Constant (fun ptr R (Image R), EncodeOptions, opt ptr R Opaque -> ArrayList R U8 with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R]) = null, .user_data: opt ptr R Opaque = null } -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Register or replace a codec by `.name`, maintaining descending `.priority` probe order. |
| `unregister` | `fun $Rs: Region, self: ptr Rs (CodecRegistry R), $Rn: Region, name: str Rn -> Bool with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Rn]` | Remove a registered codec matching `name` (case-insensitive), returning `true` if removed. |
| `findByName` | `fun $Rs: Region, self: ptr Rs (CodecRegistry R), $Rn: Region, name: str Rn -> opt USize with [/mem/Read R, /mem/Read Rs, /mem/Read Rn]` | Look up a registered codec index by `.name` or extension (case-insensitive). |
| `findByExtension` | `fun $Rs: Region, self: ptr Rs (CodecRegistry R), $Rp: Region, path_or_ext: str Rp -> opt USize with [/mem/Read R, /mem/Read Rs, /mem/Read Rp]` | Look up a registered codec index by file path or extension (e.g. `"tex.ktx2"` or `"jpg"`). |
| `detectOwned` | `fun $Rs: Region, self: ptr Rs (CodecRegistry R), bytes: str R -> opt USize with [/mem/Read R, /mem/Read Rs]` | Auto-detect the highest-priority codec matching `bytes` (zero-copy when `bytes` is in `R`). |
| `detect` | `fun $Rs: Region, self: ptr Rs (CodecRegistry R), $Rb: Region, bytes: str Rb -> opt USize with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Read Rb, Alloc R]` | Auto-detect the highest-priority codec matching arbitrary-region `bytes`. |
| `probeInfoOwned` | `fun $Rs: Region, self: ptr Rs (CodecRegistry R), bytes: str R -> ImageInfo with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, Alloc R]` | Probe image header metadata using auto-detected codec (zero-copy for `str R`). |
| `probeInfo` | `fun $Rs: Region, self: ptr Rs (CodecRegistry R), $Rb: Region, bytes: str Rb -> ImageInfo with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Read Rb, Alloc R]` | Probe image header metadata from arbitrary-region `bytes`. |
| `decodeOwned` | `fun $Rs: Region, self: ptr Rs (CodecRegistry R), bytes: str R -> Image R with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, Alloc R]` | Decode `bytes` (`str R`, zero-copy) using magic-byte codec auto-detection. |
| `decode` | `fun $Rs: Region, self: ptr Rs (CodecRegistry R), $Rb: Region, bytes: str Rb -> Image R with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Read Rb, Alloc R]` | Decode arbitrary-region `bytes` using magic-byte codec auto-detection. |
| `decodeAsOwned` | `fun $Rs: Region, self: ptr Rs (CodecRegistry R), $Rn: Region, name_or_ext: str Rn, bytes: str R -> Image R with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Read Rn, Alloc R]` | Decode `bytes` (`str R`, zero-copy) explicitly with codec `name_or_ext`. |
| `decodeAs` | `fun $Rs: Region, self: ptr Rs (CodecRegistry R), $Rn: Region, name_or_ext: str Rn, $Rb: Region, bytes: str Rb -> Image R with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Read Rn, Alloc R, /mem/Read Rb]` | Decode arbitrary-region `bytes` explicitly with codec `name_or_ext`. |
| `decodeAsset` | `fun $Rs: Region, self: ptr Rs (CodecRegistry R), $Rm: Region, view: AssetBytes Rm -> Image R with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Read Rm, Alloc R]` | Decode an `/grout/asset/AssetBytes` view using magic-byte auto-detection. |
| `encode` | `fun $Rs: Region, self: ptr Rs (CodecRegistry R), $Rn: Region, name_or_ext: str Rn, $Ri: Region, img: ptr Ri (Image R), opts: EncodeOptions -> ArrayList R U8 with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Read Rn, Alloc R, /mem/Read Ri]` | Encode `img` using codec `name_or_ext` and `opts`. |
| `encodeForPath` | `fun $Rs: Region, self: ptr Rs (CodecRegistry R), $Rp: Region, path: str Rp, $Ri: Region, img: ptr Ri (Image R), opts: EncodeOptions -> ArrayList R U8 with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Read Rp, Alloc R, /mem/Read Ri]` | Encode `img` choosing the codec from `path`'s file extension (e.g. `"out.ktx2"`). |
| `readFile` | `fun $Rs: Region, self: ptr Rs (CodecRegistry R), $Rp: Region, path: str Rp -> Image R with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Read Rp, Alloc R, FsRead R]` | Read an image file via `/fs/FsRead R`, auto-detecting by magic bytes with extension fallback. |
| `writeFile` | `fun $Rs: Region, self: ptr Rs (CodecRegistry R), $Rp: Region, path: str Rp, $Ri: Region, img: ptr Ri (Image R), opts: EncodeOptions -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Read Rp, Alloc R, /mem/Read Ri, FsWrite R]` | Encode `img` by `path`'s extension and write it via `/fs/FsWrite R`. |

### `ColorSpace`

```tess
ColorSpace = ColorSpace
```

Transfer function / color space interpretation of color channels.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.srgb` | `0` | IEC 61966-2-1 sRGB transfer function (alpha remains linear). |
| `.linear` | `1` | Linear light intensity (used for normal maps, masks, HDR, data textures). |

### `DecodeFn`

```tess
DecodeFn : fun R: Region -> Type
```

Full image decoder callback turning encoded bytes into an `Image R`.

### `DecodeInfoFn`

```tess
DecodeInfoFn : fun R: Region -> Type
```

Fast header-only metadata reader callback.

### `EncodeFn`

```tess
EncodeFn : fun R: Region -> Type
```

Full image encoder callback turning an `Image R` and `EncodeOptions` into encoded bytes.

### `EncodeOptions`

```tess
EncodeOptions = EncodeOptions
```

Format-agnostic encoding configuration passed to codecs and `CodecRegistry.encode`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.jpeg_quality` | `U8` | JPEG quality level in `1..=100` (`85` by default). |
| `.jpeg_subsampling` | `JpegSubsampling` | JPEG chroma subsampling mode (`.yuv420` by default). |
| `.png_compression` | `U8` | PNG DEFLATE compression level in `0..=9` (`0` = stored, `6` = default). |
| `.ktx2_supercompression` | `Ktx2Supercompression` | KTX2 supercompression scheme (`.zlib` by default). |
| `.include_mipmaps` | `Bool` | When `true`, write all mip levels in formats that support mipmaps (KTX2). |

### `Image`

```tess
Image : fun R: Region -> Type
```

Unified CPU-side image and mipmap container owned by allocator region `R`.

Stores all mip levels, array layers, and cubemap faces in a single contiguous byte buffer
indexed by `.mips`, ordered `(level, layer, face)` from largest mip (`0`) to smallest.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.width` | `U32` | Base mip-level width in texels. |
| `.height` | `U32` | Base mip-level height in texels. |
| `.depth` | `U32` | Base mip-level depth in texels (`1` for 2D / cubemap images). |
| `.mip_levels` | `U32` | Number of mipmap levels stored (`>= 1`). |
| `.array_layers` | `U32` | Number of array layers (`>= 1`). |
| `.face_count` | `U32` | Number of cubemap faces (`1` normally, `6` for cubemaps). |
| `.kind` | `ImageKind` | Dimensionality classification. |
| `.format` | `PixelFormat` | Pixel or block-compressed surface format. |
| `.color_space` | `ColorSpace` | Color transfer space. |
| `.alpha_mode` | `AlphaMode` | Alpha premultiplication mode. |
| `.mips` | `ArrayList R MipLevel` | Subresource descriptors ordered `(level, layer, face)`. |
| `.data` | `ArrayList R U8` | Contiguous raw pixel / block payload bytes across all subresources. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `Image R` | Empty zero-dimension image. |
| `init2D` | `fun width: U32, height: U32, format: PixelFormat, color_space: ColorSpace, alpha_mode: AlphaMode -> Image R with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R]` | Allocate a zero-initialized single-mip 2D image with the given dimensions and format. |
| `initWithLayout` | `fun width: U32, height: U32, depth: U32, mip_levels: U32, array_layers: U32, face_count: U32, kind: ImageKind, format: PixelFormat, color_space: ColorSpace, alpha_mode: AlphaMode -> Image R with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R]` | Allocate a zero-initialized multi-mip / multi-layer / cubemap / 3D image layout. |
| `fromPixels2D` | `fun width: U32, height: U32, format: PixelFormat, $Rs: Region, src_pixels: str Rs, color_space: ColorSpace, alpha_mode: AlphaMode -> Image R with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read Rs, Alloc R]` | Construct a 2D image by copying tightly packed `src_pixels` into mip level `0`. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (Image R) -> () with [/mem/Read Rs, /mem/Write Rs, Alloc R]` | Release owned mip metadata and pixel buffers. |
| `isValid` | `fun $Rs: Region, self: ptr Rs (Image R) -> Bool with [/mem/Read Rs]` | Return `true` when the image has non-zero dimensions and allocated subresources. |
| `isCompressed` | `fun $Rs: Region, self: ptr Rs (Image R) -> Bool with [/mem/Read Rs]` | Return `true` when this image stores block-compressed GPU texel blocks. |
| `info` | `fun $Rs: Region, self: ptr Rs (Image R) -> ImageInfo with [/mem/Read Rs]` | Return a lightweight `ImageInfo` summary of this image. |
| `subresourceIndex` | `fun $Rs: Region, self: ptr Rs (Image R), level: U32, layer: U32, face: U32 -> opt USize with [/mem/Read Rs]` | Compute flat index inside `.mips` for `(level, layer, face)`. |
| `subresourceInfo` | `fun $Rs: Region, self: ptr Rs (Image R), level: U32, layer: U32, face: U32 -> MipLevel with [/ctrl/Err, /mem/Read R, /mem/Read Rs]` | Return the `MipLevel` metadata for `(level, layer, face)`. |
| `mipInfo` | `fun $Rs: Region, self: ptr Rs (Image R), level: U32 -> MipLevel with [/ctrl/Err, /mem/Read R, /mem/Read Rs]` | Return the `MipLevel` metadata for `(level, layer = 0, face = 0)`. |
| `subresourceSlice` | `fun $Rs: Region, self: ptr Rs (Image R), level: U32, layer: U32, face: U32 -> str R with [/ctrl/Err, /mem/Read R, /mem/Read Rs]` | Borrow the raw byte slice of subresource `(level, layer, face)`. |
| `mipSlice` | `fun $Rs: Region, self: ptr Rs (Image R), level: U32 -> str R with [/ctrl/Err, /mem/Read R, /mem/Read Rs]` | Borrow the raw byte slice of mip level `level` (`layer = 0, face = 0`). |
| `pixels` | `fun $Rs: Region, self: ptr Rs (Image R) -> str R with [/ctrl/Err, /mem/Read R, /mem/Read Rs]` | Borrow the raw byte slice of base mip level `0` (`layer = 0, face = 0`). |
| `getPixelRgba8` | `fun $Rs: Region, self: ptr Rs (Image R), x: U32, y: U32 -> array 4 U8 with [/ctrl/Err, /mem/Read R, /mem/Read Rs]` | Read one pixel at `(x, y)` from mip level `0` as `[R, G, B, A]` `U8` values (uncompressed 8-bit formats). |
| `setPixelRgba8` | `fun $Rs: Region, self: ptr Rs (Image R), x: U32, y: U32, rgba: array 4 U8 -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R]` | Write one `[R, G, B, A]` `U8` pixel at `(x, y)` in mip level `0` (uncompressed 8-bit formats). |

### `ImageCodec`

```tess
ImageCodec : fun R: Region -> Type
```

Descriptor for one built-in or user-defined image codec registered in `CodecRegistry R`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.name` | `str 'Constant` | Unique lowercase codec identifier (e.g. `"png"`, `"jpeg"`, `"bmp"`, `"ktx2"`, `"qoi"`). |
| `.extensions` | `str 'Constant` | Comma-separated lowercase file extensions without leading dots (e.g. `"jpg,jpeg"`). |
| `.priority` | `I32` | Auto-detection priority (higher probes earlier; built-ins use `0`). |
| `.probe` | `opt ptr 'Constant (fun str R, opt ptr R Opaque -> Bool with [/mem/Read R])` | Optional magic-byte probe callback for format auto-detection. |
| `.decode_info` | `opt ptr 'Constant (fun str R, opt ptr R Opaque -> ImageInfo with [/ctrl/Err, /mem/Read R])` | Optional fast header-only metadata probe callback (falls back to `decode` when `null`). |
| `.decode` | `opt ptr 'Constant (fun str R, opt ptr R Opaque -> Image R with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R])` | Optional image decoder callback. |
| `.encode` | `opt ptr 'Constant (fun ptr R (Image R), EncodeOptions, opt ptr R Opaque -> ArrayList R U8 with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R])` | Optional image encoder callback. |
| `.user_data` | `opt ptr R Opaque` | Optional opaque codec context pointer forwarded to all callbacks. |

### `ImageId`

```tess
ImageId = newtype U32
```

Generational 32-bit handle identifying a host-resident image inside `ImageStore` (`0` is invalid).

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `invalid` | `ImageId` | Sentinel invalid image identifier (`0`). |
| `make` | `fun slot: U32, generation: U32 -> ImageId` | Pack a zero-based `slot` and 16-bit `generation` into a valid `ImageId`. |
| `raw` | `fun self: ImageId -> U32` | Return the raw 32-bit integer value. |
| `isValid` | `fun self: ImageId -> Bool` | Return `true` when this handle is non-zero. |
| `slot` | `fun self: ImageId -> USize` | Return the zero-based slot index (undefined for `invalid`). |
| `generation` | `fun self: ImageId -> U32` | Return the 16-bit generation tag. |

### `ImageInfo`

```tess
ImageInfo = ImageInfo
```

Lightweight header metadata returned by fast `probeInfo` or `Image.info`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.width` | `U32` | Base mip-level width in texels. |
| `.height` | `U32` | Base mip-level height in texels. |
| `.depth` | `U32` | Base mip-level depth in texels (`1` for 2D / cubemaps). |
| `.mip_levels` | `U32` | Number of mipmap levels stored in the image (`>= 1`). |
| `.array_layers` | `U32` | Number of array layers (`>= 1`). |
| `.face_count` | `U32` | Number of cubemap faces (`1` normally, `6` for cubemaps). |
| `.kind` | `ImageKind` | Dimensionality classification. |
| `.format` | `PixelFormat` | Surface pixel or block-compressed format. |
| `.color_space` | `ColorSpace` | Color transfer space. |
| `.alpha_mode` | `AlphaMode` | Alpha premultiplication mode. |

### `ImageKind`

```tess
ImageKind = ImageKind
```

Texture dimensionality and layering classification.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.tex_2d` | `0` | Standard 2D image or mipmapped 2D texture. |
| `.tex_2d_array` | `1` | Array of 2D textures (`array_layers >= 1`). |
| `.cubemap` | `2` | Six-face cubemap (`face_count == 6`). |
| `.tex_3d` | `3` | Volumetric 3D texture (`depth >= 1`). |

### `ImageStore`

```tess
ImageStore : fun R: Region -> Type
```

Host-side image decoder/encoder store managing generational `ImageId` handles in region `R`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.registry` | `CodecRegistry R` | Pluggable codec registry (pre-populated with BMP, PNG, JPEG, and KTX2). |
| `.slots` | `ArrayList R struct { .alive: Bool = false, .generation: U32 = 1, .image: Image R = Image R { .width: 0, .height: 0, .depth: 1, .mip_levels: 1, .array_layers: 1, .face_count: 1, .kind: .tex_2d, .format: .rgba8_unorm, .color_space: .srgb, .alpha_mode: .straight, .mips: ArrayList R MipLevel { .data: null, .count: 0, .capacity: 0 }, .data: ArrayList R U8 { .data: null, .count: 0, .capacity: 0 } } }` | Generational resident image slots. |
| `.last_encoded` | `ArrayList R U8` | Scratch buffer holding the most recent `encodeAs` output for boundary reads. |
| `.active_count` | `U32` | Number of currently live images. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun -> ImageStore R with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R]` | Initialize an `ImageStore R` with built-in BMP, PNG, JPEG, and KTX2 codecs. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (ImageStore R) -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Release all resident images, the codec registry, and the scratch buffer. |
| `registryPtr` | `fun $Rs: Region, self: ptr Rs (ImageStore R) -> ptr Rs (CodecRegistry R)` | Borrow a mutable pointer to the underlying `CodecRegistry R` to register custom codecs. |
| `activeCount` | `fun $Rs: Region, self: ptr Rs (ImageStore R) -> U32 with [/mem/Read Rs]` | Return the number of currently resident images. |
| `insertImage` | `fun $Rs: Region, self: ptr Rs (ImageStore R), img: Image R -> ImageId with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Insert an already-constructed `Image R` into a generational slot, returning its `ImageId`. |
| `getPtr` | `fun $Rs: Region, self: ptr Rs (ImageStore R), id: ImageId -> opt ptr R (Image R) with [/mem/Read R, /mem/Read Rs]` | Look up a live `Image R` pointer by generational `ImageId`, or `null` if invalid/stale. |
| `decodeAuto` | `fun $Rs: Region, self: ptr Rs (ImageStore R), $Rb: Region, bytes: str Rb -> ImageId with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Rb, Alloc R]` | Auto-detect and decode `bytes` into a new resident `ImageId`. |
| `decodeAs` | `fun $Rs: Region, self: ptr Rs (ImageStore R), $Rf: Region, format_name: str Rf, $Rb: Region, bytes: str Rb -> ImageId with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Rf, Alloc R, /mem/Read Rb]` | Explicitly decode `bytes` using codec `format_name` into a new resident `ImageId`. |
| `decodeAsset` | `fun $Rs: Region, self: ptr Rs (ImageStore R), $Rm: Region, view: AssetBytes Rm -> ImageId with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Rm, Alloc R]` | Decode an `AssetBytes` view into a new resident `ImageId`. |
| `generateMipmaps` | `fun $Rs: Region, self: ptr Rs (ImageStore R), id: ImageId, filter: MipFilter -> Bool with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, Alloc R]` | Replace a resident image's mip chain in place with newly generated mipmaps. |
| `encodeAs` | `fun $Rs: Region, self: ptr Rs (ImageStore R), id: ImageId, $Rf: Region, format_name: str Rf, opts: EncodeOptions -> U32 with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Rf, Alloc R]` | Encode a resident image into `.last_encoded` using `format_name`, returning its byte length. |
| `lastEncodedBytes` | `fun $Rs: Region, self: ptr Rs (ImageStore R) -> str R with [/mem/Read Rs]` | Borrow the bytes produced by the most recent `encodeAs` call. |
| `info` | `fun $Rs: Region, self: ptr Rs (ImageStore R), id: ImageId -> opt ImageInfo with [/mem/Read R, /mem/Read Rs]` | Return `ImageInfo` for `id`, or `null` when invalid/stale. |
| `mipInfo` | `fun $Rs: Region, self: ptr Rs (ImageStore R), id: ImageId, level: U32 -> opt MipLevel with [/mem/Read R, /mem/Read Rs]` | Return `MipLevel` metadata for `(id, level, layer = 0, face = 0)`, or `null` when out of range. |
| `mipBytes` | `fun $Rs: Region, self: ptr Rs (ImageStore R), id: ImageId, level: U32 -> str R with [/mem/Read R, /mem/Read Rs]` | Borrow raw bytes of mip level `level` for `id`, or an empty slice when invalid/out of range. |
| `unload` | `fun $Rs: Region, self: ptr Rs (ImageStore R), id: ImageId -> Bool with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Release the image at `id` and advance its slot generation to invalidate stale handles. |

### `JpegSubsampling`

```tess
JpegSubsampling = JpegSubsampling
```

Chroma subsampling mode for JPEG encoding.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.yuv444` | `0` | 4:4:4 full-resolution chroma (highest quality, no color bleeding). |
| `.yuv420` | `1` | 4:2:0 2x2 chroma subsampling (smaller files, standard photographic default). |

### `Ktx2Supercompression`

```tess
Ktx2Supercompression = Ktx2Supercompression
```

Supercompression scheme applied to mip payloads when encoding KTX2 containers.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.none` | `0` | Uncompressed raw mip level payloads (`supercompressionScheme = 0`). |
| `.zlib` | `1` | RFC 1950 zlib-compressed mip level payloads (`supercompressionScheme = 3`). |

### `MipFilter`

```tess
MipFilter = MipFilter
```

Resampling filter kernel used for CPU mipmap generation.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.box` | `0` | Box average filter (exact 2x2 average for power-of-two sizes; polyphase box for NPOT). |
| `.triangle` | `1` | Bilinear tent / triangle filter. |
| `.lanczos3` | `2` | 3-lobe Lanczos windowed sinc filter (sharp default). |
| `.kaiser` | `3` | Kaiser windowed sinc filter (`beta = 4.0`, radius `3.0`, low ringing). |
| `.nearest` | `4` | Nearest-neighbor point sampling (ideal for pixel art or integer masks). |

### `MipLevel`

```tess
MipLevel = MipLevel
```

Descriptor locating one subresource `(level, layer, face)` inside `Image.data`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.level` | `U32` | Zero-based mipmap level (`0` is full resolution). |
| `.layer` | `U32` | Zero-based array layer index. |
| `.face` | `U32` | Zero-based cubemap face index (`0..5`). |
| `.width` | `U32` | Width in texels at this mip level (`>= 1`). |
| `.height` | `U32` | Height in texels at this mip level (`>= 1`). |
| `.depth` | `U32` | Depth in texels at this mip level (`>= 1`). |
| `.offset` | `USize` | Starting byte offset inside `Image.data`. |
| `.byte_len` | `USize` | Total byte length of this subresource inside `Image.data`. |
| `.row_stride` | `U32` | Row stride in bytes (for block-compressed formats, bytes per row of blocks). |

### `PixelFormat`

```tess
PixelFormat = PixelFormat
```

Pixel or GPU block-compressed surface format stored in an `Image R`.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.r8_unorm` | `0` | Single-channel 8-bit unsigned normalized red / grayscale (`1` byte/pixel). |
| `.rg8_unorm` | `1` | Two-channel 8-bit unsigned normalized RG / gray+alpha (`2` bytes/pixel). |
| `.rgb8_unorm` | `2` | Three-channel 8-bit unsigned normalized RGB (`3` bytes/pixel). |
| `.rgba8_unorm` | `3` | Four-channel 8-bit unsigned normalized RGBA (`4` bytes/pixel). |
| `.bgra8_unorm` | `4` | Four-channel 8-bit unsigned normalized BGRA (`4` bytes/pixel). |
| `.r16_unorm` | `5` | Single-channel 16-bit unsigned normalized red / grayscale (`2` bytes/pixel, native endian). |
| `.rgba16_unorm` | `6` | Four-channel 16-bit unsigned normalized RGBA (`8` bytes/pixel, native endian). |
| `.rgba16_float` | `7` | Four-channel 16-bit IEEE 754 half-float RGBA (`8` bytes/pixel). |
| `.rgba32_float` | `8` | Four-channel 32-bit IEEE 754 float RGBA (`16` bytes/pixel). |
| `.bc1_rgba_unorm` | `9` | Block-compressed BC1 / DXT1 4x4 RGBA (`8` bytes per 4x4 block). |
| `.bc3_rgba_unorm` | `10` | Block-compressed BC3 / DXT5 4x4 RGBA (`16` bytes per 4x4 block). |
| `.bc4_r_unorm` | `11` | Block-compressed BC4 / RGTC1 4x4 single-channel red (`8` bytes per 4x4 block). |
| `.bc5_rg_unorm` | `12` | Block-compressed BC5 / RGTC2 4x4 two-channel RG (`16` bytes per 4x4 block). |
| `.bc6h_rgb_ufloat` | `13` | Block-compressed BC6H / BPTC 4x4 unsigned HDR RGB (`16` bytes per 4x4 block). |
| `.bc7_rgba_unorm` | `14` | Block-compressed BC7 / BPTC 4x4 RGBA (`16` bytes per 4x4 block). |
| `.etc2_rgba8_unorm` | `15` | Block-compressed ETC2 4x4 RGBA8 (`16` bytes per 4x4 block). |
| `.astc_4x4_unorm` | `16` | Block-compressed ASTC 4x4 RGBA (`16` bytes per 4x4 block). |

### `ProbeFn`

```tess
ProbeFn : fun R: Region -> Type
```

Magic-byte sniffer callback returning `true` when `bytes` belongs to this codec.

### `VkFormatMapping`

```tess
VkFormatMapping = VkFormatMapping
```

Decoded `(PixelFormat, ColorSpace)` pair mapped from a Vulkan `VkFormat` discriminant.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.format` | `PixelFormat` | Mapped `PixelFormat`. |
| `.color_space` | `ColorSpace` | Inferred `ColorSpace`. |

## Constants

### `codec_bmp`

```tess
codec_bmp : Module
```

Pure-Tess Windows BMP decoder and encoder submodule.

### `codec_jpeg`

```tess
codec_jpeg : Module
```

Pure-Tess JPEG (SOF0/SOF1/SOF2) decoder and baseline encoder submodule.

### `codec_ktx2`

```tess
codec_ktx2 : Module
```

Pure-Tess KTX2 (Khronos Texture 2.0) decoder and encoder submodule.

### `codec_png`

```tess
codec_png : Module
```

Pure-Tess PNG (RFC 2083) decoder and encoder submodule.

### `contract`

```tess
contract : Module
```

Compiler-lowered `GroutImage` boundary effect and `/grout/gfx` upload helpers submodule.

### `max_image_dim`

```tess
max_image_dim : U32
```

Maximum accepted image dimension on decode (guards against corrupted header OOMs).

### `max_images`

```tess
max_images : USize
```

Maximum number of concurrently resident images in an `ImageStore`.

### `mipmap`

```tess
mipmap : Module
```

Pure-Tess pixel conversion and sRGB/alpha-aware CPU mipmap generation submodule.

### `module_version`

```tess
module_version : U32
```

Version tag of the `/grout/image` module contract.

### `registry`

```tess
registry : Module
```

Pluggable `ImageCodec R` descriptor and `CodecRegistry R` submodule.

### `store`

```tess
store : Module
```

Host-side generational `ImageStore R` submodule.

### `types`

```tess
types : Module
```

Core pixel formats, mipmap descriptors, generational `ImageId`, and `Image R` submodule.

## Functions

### `bmpCodec`

```tess
bmpCodec : fun
    R: Region
-> struct { .name: str 'Constant = "", .extensions: str 'Constant = "", .priority: I32 = 0, .probe: opt ptr 'Constant (fun str R, opt ptr R Opaque -> Bool with [/mem/Read R]) = null, .decode_info: opt ptr 'Constant (fun str R, opt ptr R Opaque -> ImageInfo with [/ctrl/Err, /mem/Read R]) = null, .decode: opt ptr 'Constant (fun str R, opt ptr R Opaque -> Image R with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R]) = null, .encode: opt ptr 'Constant (fun ptr R (Image R), EncodeOptions, opt ptr R Opaque -> ArrayList R U8 with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R]) = null, .user_data: opt ptr R Opaque = null }
```

Construct the built-in Windows BMP `ImageCodec R`.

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
        /mem/Read Rs
        /mem/Write R
        /mem/Read Rsrc
        Alloc R
    ]
```

Convert every subresource of an uncompressed `Image` to a target pixel format, color space,
and alpha mode, preserving all mip levels, array layers, and cubemap faces.

### `decodeBmp`

```tess
decodeBmp : fun R: Region, $Rb: Region, bytes: str Rb -> Image R
    with [/ctrl/Err, /mem/Read R, /mem/Read Rb, /mem/Write R, Alloc R]
```

Decode a BMP byte slice into an `Image R` (`.rgb8_unorm` for opaque or `.rgba8_unorm` for alpha).

### `decodeJpeg`

```tess
decodeJpeg : fun R: Region, $Rb: Region, bytes: str Rb -> Image R
    with [/ctrl/Err, /mem/Read R, /mem/Read Rb, /mem/Write R, Alloc R]
```

Decode a JPEG byte slice (`SOF0`, `SOF1`, or `SOF2`) into an `Image R` (`.r8_unorm` or `.rgb8_unorm`).

### `decodeKtx2`

```tess
decodeKtx2 : fun R: Region, $Rb: Region, bytes: str Rb -> Image R
    with [/ctrl/Err, /mem/Read R, /mem/Read Rb, /mem/Write R, Alloc R]
```

Decode a KTX2 container (including all mip levels, layers, faces, and zlib supercompression) into `Image R`.

### `decodePng`

```tess
decodePng : fun R: Region, $Rb: Region, bytes: str Rb -> Image R
    with [/ctrl/Err, /mem/Read R, /mem/Read Rb, /mem/Write R, Alloc R]
```

Decode a PNG byte slice into a straight-alpha `Image R`.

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
        /mem/Read Ri
        /mem/Write R
        /mem/Read Rimg
        Alloc R
    ]
```

Encode mip level `0` of `img` into a Windows BMP byte buffer (24-bit BGR or 32-bit V4 BGRA).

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
        /mem/Read Ri
        /mem/Write R
        /mem/Read Rimg
        Alloc R
    ]
```

Encode mip level `0` of `img` into a JFIF Baseline (`SOF0`) JPEG byte buffer.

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
        /mem/Read Ri
        /mem/Write R
        /mem/Read Rimg
        Alloc R
    ]
```

Encode `img` (including all mip levels when `opts.include_mipmaps == true`, array layers,
cubemap faces, and optional Zlib supercompression) into a spec-compliant KTX2 v2.0 buffer.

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
        /mem/Read Ri
        /mem/Write R
        /mem/Read Rimg
        Alloc R
    ]
```

Encode mip level `0` of `img` into a PNG byte buffer with adaptive per-row filtering.

### `f16ToF32`

```tess
f16ToF32 : fun h: U16 -> F32
```

Decode an IEEE 754 binary16 bit pattern (`U16`) into `F32`.

### `f32ToF16`

```tess
f32ToF16 : fun f: F32 -> U16
```

Encode an `F32` value into an IEEE 754 binary16 bit pattern (`U16`, round-to-nearest-even).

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
        /mem/Read Rs
        /mem/Write R
        /mem/Read Rsrc
        Alloc R
    ]
```

Generate a full mipmap chain down to `1x1` from mip level `0` of `src`.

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
        /mem/Read Rs
        /mem/Write R
        /mem/Read Rsrc
        Alloc R
    ]
```

Generate up to `max_levels` mipmap levels from mip level `0` of `src` using sRGB-aware
linear filtering and alpha-weighted premultiplied resampling.

### `jpegCodec`

```tess
jpegCodec : fun
    R: Region
-> struct { .name: str 'Constant = "", .extensions: str 'Constant = "", .priority: I32 = 0, .probe: opt ptr 'Constant (fun str R, opt ptr R Opaque -> Bool with [/mem/Read R]) = null, .decode_info: opt ptr 'Constant (fun str R, opt ptr R Opaque -> ImageInfo with [/ctrl/Err, /mem/Read R]) = null, .decode: opt ptr 'Constant (fun str R, opt ptr R Opaque -> Image R with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R]) = null, .encode: opt ptr 'Constant (fun ptr R (Image R), EncodeOptions, opt ptr R Opaque -> ArrayList R U8 with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R]) = null, .user_data: opt ptr R Opaque = null }
```

Construct the built-in JPEG `ImageCodec R`.

### `ktx2Codec`

```tess
ktx2Codec : fun
    R: Region
-> struct { .name: str 'Constant = "", .extensions: str 'Constant = "", .priority: I32 = 0, .probe: opt ptr 'Constant (fun str R, opt ptr R Opaque -> Bool with [/mem/Read R]) = null, .decode_info: opt ptr 'Constant (fun str R, opt ptr R Opaque -> ImageInfo with [/ctrl/Err, /mem/Read R]) = null, .decode: opt ptr 'Constant (fun str R, opt ptr R Opaque -> Image R with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R]) = null, .encode: opt ptr 'Constant (fun ptr R (Image R), EncodeOptions, opt ptr R Opaque -> ArrayList R U8 with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R]) = null, .user_data: opt ptr R Opaque = null }
```

Construct the built-in KTX2 `ImageCodec R`.

### `linearToSrgb`

```tess
linearToSrgb : fun c: F32 -> F32
```

Convert a single linear light channel in `[0.0, 1.0]` to sRGB using the IEC 61966-2-1 curve.

### `linearToSrgbU8`

```tess
linearToSrgbU8 : fun c: F32 -> U8
```

Convert a linear `F32` sample in `[0.0, 1.0]` to a rounded 8-bit sRGB sample.

### `loadAssetImage`

```tess
loadAssetImage : fun $Rm: Region, view: AssetBytes Rm -> ImageId
    with [/mem/Read Rm, GroutImage]
```

Auto-detect and decode an `/grout/asset/AssetBytes` view via `GroutImage`.

### `maxMipLevels`

```tess
maxMipLevels : fun width: U32, height: U32, depth: U32 = 1 -> U32
```

Compute the full mipmap chain length for dimensions `(width, height, depth)`.

### `mipDimension`

```tess
mipDimension : fun base: U32, level: U32 -> U32
```

Compute the dimension at mip level `level` (`max(1, base >> level)`).

### `pixelFormatBlockHeight`

```tess
pixelFormatBlockHeight : fun fmt: PixelFormat -> U32
```

Return block height in texels (`1` for uncompressed formats, `4` for 4x4 block-compressed formats).

### `pixelFormatBlockWidth`

```tess
pixelFormatBlockWidth : fun fmt: PixelFormat -> U32
```

Return block width in texels (`1` for uncompressed formats, `4` for 4x4 block-compressed formats).

### `pixelFormatBytesPerBlock`

```tess
pixelFormatBytesPerBlock : fun fmt: PixelFormat -> U32
```

Return bytes per texel (uncompressed) or bytes per block (block-compressed).

### `pixelFormatChannels`

```tess
pixelFormatChannels : fun fmt: PixelFormat -> U32
```

Return channel count (`1..4`) of `fmt`.

### `pixelFormatFromVk`

```tess
pixelFormatFromVk : fun vk_fmt: U32 -> opt VkFormatMapping
```

Map a Vulkan `VkFormat` integer discriminant to `(PixelFormat, ColorSpace)`, or `null` if unsupported.

### `pixelFormatIsCompressed`

```tess
pixelFormatIsCompressed : fun fmt: PixelFormat -> Bool
```

Return `true` when `fmt` is a GPU block-compressed format rather than raw uncompressed pixels.

### `pixelFormatRowStride`

```tess
pixelFormatRowStride : fun fmt: PixelFormat, width: U32 -> U32
```

Compute tightly packed byte row stride for `width` texels in `fmt`.

### `pixelFormatSurfaceBytes`

```tess
pixelFormatSurfaceBytes : fun fmt: PixelFormat, width: U32, height: U32 -> USize
```

Compute total tightly packed byte size of one 2D slice `(width, height)` in `fmt`.

### `pixelFormatToGfx`

```tess
pixelFormatToGfx : fun
    fmt: PixelFormat
    cs: ColorSpace
-> opt enum [Attr backing U8] { .rgba8_unorm = 0, .rgba8_srgb = 1, .bgra8_unorm = 2, .bgra8_srgb = 3, .rgba16_float = 4, .rgba32_float = 5, .r8_unorm = 6, .depth32_float = 7, .depth24_plus_stencil8 = 8, .surface_preferred = 9, .rg8_unorm = 10, .bc1_rgba_unorm = 11, .bc1_rgba_srgb = 12, .bc3_rgba_unorm = 13, .bc3_rgba_srgb = 14, .bc4_r_unorm = 15, .bc5_rg_unorm = 16, .bc7_rgba_unorm = 17, .bc7_rgba_srgb = 18 }
```

Map `(PixelFormat, ColorSpace)` to a portable `/grout/gfx/TextureFormat`, or `null` if conversion is needed.

### `pixelFormatToVk`

```tess
pixelFormatToVk : fun fmt: PixelFormat, cs: ColorSpace -> U32
```

Map `(PixelFormat, ColorSpace)` to its canonical Vulkan `VkFormat` discriminant (for KTX2).

### `pngCodec`

```tess
pngCodec : fun
    R: Region
-> struct { .name: str 'Constant = "", .extensions: str 'Constant = "", .priority: I32 = 0, .probe: opt ptr 'Constant (fun str R, opt ptr R Opaque -> Bool with [/mem/Read R]) = null, .decode_info: opt ptr 'Constant (fun str R, opt ptr R Opaque -> ImageInfo with [/ctrl/Err, /mem/Read R]) = null, .decode: opt ptr 'Constant (fun str R, opt ptr R Opaque -> Image R with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R]) = null, .encode: opt ptr 'Constant (fun ptr R (Image R), EncodeOptions, opt ptr R Opaque -> ArrayList R U8 with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R]) = null, .user_data: opt ptr R Opaque = null }
```

Construct the built-in PNG `ImageCodec R`.

### `probeBmp`

```tess
probeBmp : fun $R: Region, bytes: str R -> Bool with [/mem/Read R]
```

Fast magic-byte probe returning `true` when `bytes` begins with a valid BMP header.

### `probeBmpInfo`

```tess
probeBmpInfo : fun $R: Region, bytes: str R -> ImageInfo
    with [/ctrl/Err, /mem/Read R]
```

Parse BMP header metadata without decoding pixel data.

### `probeJpeg`

```tess
probeJpeg : fun $R: Region, bytes: str R -> Bool with [/mem/Read R]
```

Fast magic-byte probe returning `true` when `bytes` begins with the JPEG `SOI` + marker prefix.

### `probeJpegInfo`

```tess
probeJpegInfo : fun $R: Region, bytes: str R -> ImageInfo
    with [/ctrl/Err, /mem/Read R]
```

Parse JPEG header metadata (`SOF0`/`SOF1`/`SOF2`) without decoding entropy scans.

### `probeKtx2`

```tess
probeKtx2 : fun $R: Region, bytes: str R -> Bool with [/mem/Read R]
```

Fast magic-byte probe returning `true` when `bytes` begins with the 12-byte KTX2 identifier.

### `probeKtx2Info`

```tess
probeKtx2Info : fun $R: Region, bytes: str R -> ImageInfo
    with [/ctrl/Err, /mem/Read R]
```

Parse KTX2 header and Data Format Descriptor metadata without decompressing mip levels.

### `probePng`

```tess
probePng : fun $R: Region, bytes: str R -> Bool with [/mem/Read R]
```

Fast magic-byte probe returning `true` when `bytes` begins with the 8-byte PNG signature.

### `probePngInfo`

```tess
probePngInfo : fun $R: Region, bytes: str R -> ImageInfo
    with [/ctrl/Err, /mem/Read R]
```

Parse PNG header metadata (`IHDR`, `tRNS`, `sRGB`, `gAMA`) without decompressing `IDAT`.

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
        /mem/Read Rm
        /mem/Write Rs
        /mem/Write Rm
        Alloc Rm
        ...Rest
    ]
```

Discharge `GroutImage` directly against a freestanding `ImageStore Rm` (zero `/host/Interop`).

### `srgbToLinear`

```tess
srgbToLinear : fun c: F32 -> F32
```

Convert a single sRGB channel in `[0.0, 1.0]` to linear light using the IEC 61966-2-1 curve.

### `srgbU8ToLinear`

```tess
srgbU8ToLinear : fun v: U8 -> F32
```

Fast LUT-backed conversion of an 8-bit sRGB sample to linear `F32`.

### `uploadHostImageToGfx`

```tess
uploadHostImageToGfx : fun
    R: Region
    id: ImageId
    usage: U32 = /op/convert U32 1 bshl 0 bor /op/convert U32 1 bshl 4
-> TextureHandle
    with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R, GroutGfx, GroutImage]
```

Upload all mip levels of a host-decoded `GroutImage` handle into a newly created `/grout/gfx/TextureHandle`.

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
        /mem/Read Ri
        /mem/Write R
        /mem/Read Rimg
        Alloc R
        GroutGfx
    ]
```

Upload a freestanding CPU `Image R` (all mip levels) into a newly created `/grout/gfx/TextureHandle`.

Automatically promotes 24-bit `.rgb8_unorm` or 16-bit integer formats to `.rgba8_unorm` when
needed for portable Vulkan / WebGPU texture compatibility.


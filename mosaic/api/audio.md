# Module `/mosaic/audio`

Mosaic Layer 3 audio facade (`/mosaic/audio`) built directly on Layer 2 `/grout/audio`.

Re-exports portable audio handles, codecs (WAV, streaming QOA, Ogg Vorbis I), and the
`"grout.audio"` boundary effect, and provides `MosaicAudio` — an RAII desktop wrapper
owning a heap-pinned `AudioEngine 'C` and a live vendored `miniaudio` `NativeAudioDevice`.

| Item | Kind | Summary |
| --- | --- | --- |
| [`AttenuationModel`](#attenuationmodel) | Type |  |
| [`AudioBackendKind`](#audiobackendkind) | Type |  |
| [`AudioConfig`](#audioconfig) | Type |  |
| [`AudioEngine`](#audioengine) | Type |  |
| [`AudioFormat`](#audioformat) | Type |  |
| [`AudioStats`](#audiostats) | Type |  |
| [`BusId`](#busid) | Type |  |
| [`ClipId`](#clipid) | Type |  |
| [`DecodedPcm`](#decodedpcm) | Type |  |
| [`GroutAudio`](#groutaudio) | Effect |  |
| [`Listener3D`](#listener3d) | Type |  |
| [`MosaicAudio`](#mosaicaudio) | Type | Scoped Layer 3 native audio runtime owning a heap-pinned `AudioEngine 'C` and `NativeAudioDevice`. |
| [`NativeAudioDevice`](#nativeaudiodevice) | Type |  |
| [`PlayParams`](#playparams) | Type |  |
| [`QoaHeader`](#qoaheader) | Type |  |
| [`QoaStream`](#qoastream) | Type |  |
| [`VoiceId`](#voiceid) | Type |  |
| [`bus_master`](#bus_master) | Constant |  |
| [`bus_music`](#bus_music) | Constant |  |
| [`bus_sfx`](#bus_sfx) | Constant |  |
| [`bus_ui`](#bus_ui) | Constant |  |
| [`decodeOgg`](#decodeogg) | Function |  |
| [`decodeQoa`](#decodeqoa) | Function |  |
| [`decodeWav`](#decodewav) | Function |  |
| [`encodeQoa`](#encodeqoa) | Function |  |
| [`encodeWavPcm16`](#encodewavpcm16) | Function |  |
| [`loadAssetClip`](#loadassetclip) | Function |  |
| [`loadOgg`](#loadogg) | Function |  |
| [`loadQoa`](#loadqoa) | Function |  |
| [`loadWav`](#loadwav) | Function |  |
| [`parseQoaHeader`](#parseqoaheader) | Function |  |
| [`playClip`](#playclip) | Function |  |
| [`playWithParams`](#playwithparams) | Function |  |
| [`runWithAudioEngine`](#runwithaudioengine) | Function |  |
| [`runWithNativeAudioEngine`](#runwithnativeaudioengine) | Function |  |
| [`setListener`](#setlistener) | Function |  |

## Effects

### `GroutAudio`

```tess
GroutAudio = effect
```

**Operations**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `loadWavBytes` | `fun $R: Region, str R -> ClipId with [/mem/Read R]` |  |
| `loadQoaBytes` | `fun $R: Region, str R -> ClipId with [/mem/Read R]` |  |
| `loadOggBytes` | `fun $R: Region, str R -> ClipId with [/mem/Read R]` |  |
| `loadPcmF32` | `fun $R: Region, ptr R slice F32, U32, U32 -> ClipId with [/mem/Read R]` |  |
| `unloadClip` | `fun ClipId -> ()` |  |
| `play` | `fun ClipId, BusId, F32, F32, F32, Bool -> VoiceId` |  |
| `play3D` | `fun ClipId, BusId, F32, F32, Bool, F32, F32, F32, F32, F32 -> VoiceId` |  |
| `stop` | `fun VoiceId, F32 -> ()` |  |
| `setVoicePaused` | `fun VoiceId, Bool -> ()` |  |
| `setVoiceGain` | `fun VoiceId, F32, F32 -> ()` |  |
| `setVoicePitch` | `fun VoiceId, F32 -> ()` |  |
| `setVoicePan` | `fun VoiceId, F32 -> ()` |  |
| `setVoicePosition` | `fun VoiceId, F32, F32, F32 -> ()` |  |
| `isVoicePlaying` | `fun VoiceId -> Bool` |  |
| `setBusGain` | `fun BusId, F32, F32 -> ()` |  |
| `setBusMuted` | `fun BusId, Bool -> ()` |  |
| `setBusLowpass` | `fun BusId, F32 -> ()` |  |
| `setListener3D` | `fun F32, F32, F32, F32, F32, F32, F32, F32, F32 -> ()` |  |
| `stopAll` | `fun F32 -> ()` |  |
| `sampleRate` | `fun -> U32` |  |

## Types

### `AttenuationModel`

```tess
AttenuationModel = AttenuationModel
```

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.none` | `0` |  |
| `.inverse` | `1` |  |
| `.linear` | `2` |  |
| `.exponential` | `3` |  |

### `AudioBackendKind`

```tess
AudioBackendKind = AudioBackendKind
```

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.auto` | `0` |  |
| `.null_headless` | `1` |  |
| `.web_worklet` | `2` |  |

### `AudioConfig`

```tess
AudioConfig = AudioConfig
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.sample_rate` | `U32` |  |
| `.channels` | `U32` |  |
| `.period_frames` | `U32` |  |
| `.backend` | `AudioBackendKind` |  |

### `AudioEngine`

```tess
AudioEngine : fun R: Region -> Type
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.mixer_box` | `opt ptr @0.0 slice (AudioMixer @0.0)` |  |
| `.ring_box` | `opt ptr @0.0 slice AudioCmdRing` |  |
| `.clips` | `ArrayList @0.0 struct { .active: Bool = false, .gen: U32 = 0, .clip_id: ClipId = /op/convert ClipId 0, .storage: union [Attr tag enum { .none, .pcm, .qoa }] { .none: (), .pcm: ArrayList @0.0 F32, .qoa: ArrayList @0.0 U8 } = /op/variant union [Attr tag enum { .none, .pcm, .qoa }] { .none: (), .pcm: ArrayList @0.0 F32, .qoa: ArrayList @0.0 U8 } none () }` |  |
| `.retired` | `ArrayList @0.0 struct { .retire_seq: U64 = 0, .storage: union [Attr tag enum { .none, .pcm, .qoa }] { .none: (), .pcm: ArrayList @0.0 F32, .qoa: ArrayList @0.0 U8 } = /op/variant union [Attr tag enum { .none, .pcm, .qoa }] { .none: (), .pcm: ArrayList @0.0 F32, .qoa: ArrayList @0.0 U8 } none () }` |  |
| `.next_voice_gen` | `U32` |  |
| `.next_voice_slot` | `U32` |  |
| `.next_retire_seq` | `U64` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun sample_rate: U32 -> @1.1 with [/ctrl/Err, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `mixerPtr` | `fun $Rs: Region, self: ptr Rs @1.1 -> ptr @1.0 (AudioMixer @1.0) with [/mem/Read Rs]` |  |
| `ringPtr` | `fun $Rs: Region, self: ptr Rs @1.1 -> ptr @1.0 AudioCmdRing with [/mem/Read Rs]` |  |
| `deinit` | `fun $Rs: Region, self: ptr Rs @2.1 -> () with [/mem/Read Rs, /mem/Write Rs, /mem/Read @2.0, /mem/Write @2.0, Alloc @2.0]` |  |
| `sampleRate` | `fun $Rs: Region, self: ptr Rs @1.1 -> U32 with [/mem/Read Rs, /mem/Read @1.0]` |  |
| `allocVoiceId` | `fun $Rs: Region, self: ptr Rs @1.1 -> VoiceId with [/mem/Read Rs, /mem/Write Rs]` |  |
| `findFreeClipSlot` | `fun $Rs: Region, self: ptr Rs @1.1 -> USize with [/ctrl/Err, /mem/Read Rs, /mem/Read @1.0]` |  |
| `stagePcmClip` | `fun $Rs: Region, self: ptr Rs @1.1, pcm: DecodedPcm @1.0 -> struct { .clip_id: ClipId = /op/convert ClipId 0, .format: AudioFormat = .pcm_f32, .sample_rate: U32 = 48000, .channels: U32 = 1, .frame_count: U32 = 0, .data_addr: USize = 0, .byte_len: U32 = 0 } with [/ctrl/Err, /mem/Read Rs, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `stageQoaClip` | `fun $Rs: Region, self: ptr Rs @1.1, $Rb: Region, bytes: str Rb -> struct { .clip_id: ClipId = /op/convert ClipId 0, .format: AudioFormat = .pcm_f32, .sample_rate: U32 = 48000, .channels: U32 = 1, .frame_count: U32 = 0, .data_addr: USize = 0, .byte_len: U32 = 0 } with [/ctrl/Err, /mem/Read Rs, /mem/Read Rb, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `stageUnload` | `fun $Rs: Region, self: ptr Rs @1.1, clip_id: ClipId -> opt U64 with [/ctrl/Err, /mem/Read Rs, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `collectRetired` | `fun $Rs: Region, self: ptr Rs @1.1 -> USize with [/mem/Read Rs, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `collectRetiredAtomic` | `fun $Rs: Region, self: ptr Rs @1.1 -> USize with [/host/Interop, /mem/Read Rs, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `reclaimUpTo` | `fun $Rs: Region, self: ptr Rs @1.1, done_seq: U64 -> USize with [/mem/Read Rs, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `loadWavBytes` | `fun $Rs: Region, self: ptr Rs @1.1, $Rb: Region, bytes: str Rb -> ClipId with [/ctrl/Err, /mem/Read Rs, /mem/Read Rb, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `loadWavBytesAtomic` | `fun $Rs: Region, self: ptr Rs @1.1, $Rb: Region, bytes: str Rb -> ClipId with [/host/Interop, /ctrl/Err, /mem/Read Rs, /mem/Read Rb, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `loadQoaBytes` | `fun $Rs: Region, self: ptr Rs @1.1, $Rb: Region, bytes: str Rb -> ClipId with [/ctrl/Err, /mem/Read Rs, /mem/Read Rb, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `loadQoaBytesAtomic` | `fun $Rs: Region, self: ptr Rs @1.1, $Rb: Region, bytes: str Rb -> ClipId with [/host/Interop, /ctrl/Err, /mem/Read Rs, /mem/Read Rb, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `loadOggBytes` | `fun $Rs: Region, self: ptr Rs @1.1, $Rb: Region, bytes: str Rb -> ClipId with [/ctrl/Err, /mem/Read Rs, /mem/Read Rb, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `loadOggBytesAtomic` | `fun $Rs: Region, self: ptr Rs @1.1, $Rb: Region, bytes: str Rb -> ClipId with [/host/Interop, /ctrl/Err, /mem/Read Rs, /mem/Read Rb, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `loadPcmF32` | `fun $Rs: Region, self: ptr Rs @1.1, $Rp: Region, samples: ptr Rp slice F32, sample_rate: U32, channels: U32 -> ClipId with [/ctrl/Err, /mem/Read Rs, /mem/Read Rp, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `loadPcmF32Atomic` | `fun $Rs: Region, self: ptr Rs @1.1, $Rp: Region, samples: ptr Rp slice F32, sample_rate: U32, channels: U32 -> ClipId with [/host/Interop, /ctrl/Err, /mem/Read Rs, /mem/Read Rp, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `loadAutoBytes` | `fun $Rs: Region, self: ptr Rs @1.1, $Rb: Region, bytes: str Rb -> ClipId with [/ctrl/Err, /mem/Read Rs, /mem/Read Rb, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `loadAssetBytes` | `fun $Rs: Region, self: ptr Rs @1.1, $Rm: Region, view: AssetBytes Rm -> ClipId with [/ctrl/Err, /mem/Read Rs, /mem/Read Rm, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `unloadClip` | `fun $Rs: Region, self: ptr Rs @1.1, clip_id: ClipId -> () with [/ctrl/Err, /mem/Read Rs, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `unloadClipAtomic` | `fun $Rs: Region, self: ptr Rs @1.1, clip_id: ClipId -> () with [/host/Interop, /ctrl/Err, /mem/Read Rs, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `playWithParams` | `fun $Rs: Region, self: ptr Rs @1.1, clip_id: ClipId, $Rp: Region, params: ptr Rp PlayParams -> VoiceId with [/mem/Read Rs, /mem/Read Rp, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0]` |  |
| `playWithParamsAtomic` | `fun $Rs: Region, self: ptr Rs @1.1, clip_id: ClipId, $Rp: Region, params: ptr Rp PlayParams -> VoiceId with [/host/Interop, /mem/Read Rs, /mem/Read Rp, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0]` |  |
| `renderFrames` | `fun $Rs: Region, self: ptr Rs @2.1, $Ro: Region, out: ptr Ro slice F32, frame_count: U32 -> () with [/mem/Read Rs, /mem/Write Ro, /mem/Read @2.0, /mem/Write @2.0]` |  |
| `renderFramesAtomic` | `fun $Rs: Region, self: ptr Rs @2.1, $Ro: Region, out: ptr Ro slice F32, frame_count: U32 -> () with [/host/Interop, /mem/Read Rs, /mem/Write Ro, /mem/Read @2.0, /mem/Write @2.0]` |  |
| `stats` | `fun $Rs: Region, self: ptr Rs @1.1 -> AudioStats with [/mem/Read Rs, /mem/Read @1.0]` |  |

### `AudioFormat`

```tess
AudioFormat = AudioFormat
```

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.pcm_f32` | `0` |  |
| `.qoa_stream` | `1` |  |

### `AudioStats`

```tess
AudioStats = AudioStats
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.active_voices` | `U32` |  |
| `.clips_loaded` | `U32` |  |
| `.frames_rendered` | `U64` |  |
| `.commands_dropped` | `U64` |  |
| `.peak_l` | `F32` |  |
| `.peak_r` | `F32` |  |

### `BusId`

```tess
BusId = newtype U8
```

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `master` | `/op/convert @0.0 0` |  |
| `sfx` | `/op/convert @0.0 1` |  |
| `music` | `/op/convert @0.0 2` |  |
| `ui` | `/op/convert @0.0 3` |  |
| `raw` | `fun self: @1.0 -> U8` |  |
| `index` | `fun self: @1.0 -> USize` |  |

### `ClipId`

```tess
ClipId = newtype U32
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

### `DecodedPcm`

```tess
DecodedPcm : fun R: Region -> Type
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.samples` | `ArrayList @0.0 F32` |  |
| `.sample_rate` | `U32` |  |
| `.channels` | `U32` |  |
| `.frame_count` | `U32` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $Rs: Region, self: ptr Rs @2.1 -> () with [/mem/Read Rs, /mem/Write Rs, Alloc @2.0]` |  |
| `asSlice` | `fun $Rs: Region, self: ptr Rs @1.1 -> ptr @1.0 slice F32 with [/mem/Read Rs]` |  |

### `Listener3D`

```tess
Listener3D = Listener3D
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.pos` | `vec 3 F32` |  |
| `.forward` | `vec 3 F32` |  |
| `.up` | `vec 3 F32` |  |

### `MosaicAudio`

```tess
MosaicAudio = newtype struct { .engine_box: opt ptr 'C slice (AudioEngine 'C) = null, .device: NativeAudioDevice = NativeAudioDevice { .handle: null, .sample_rate: 48000, .channels: 2, .started: false } }
```

Scoped Layer 3 native audio runtime owning a heap-pinned `AudioEngine 'C` and `NativeAudioDevice`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.engine_box` | `opt ptr 'C slice (AudioEngine 'C)` | Heap-pinned `AudioEngine 'C` (`1`-element slice so OS callback pointers never move). |
| `.device` | `NativeAudioDevice` | Active vendored `miniaudio` playback device. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun cfg: AudioConfig -> MosaicAudio with [/host/Interop, /ctrl/Err, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Open and start a live desktop audio device using `cfg` (defaults to `.auto` at 48 kHz stereo). |
| `initHeadless` | `fun sample_rate: U32 -> MosaicAudio with [/host/Interop, /ctrl/Err, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Open a headless `ma_backend_null` audio runtime suitable for CI tests without sound hardware. |
| `deinit` | `fun $R: Region, self: ptr R MosaicAudio -> () with [/host/Interop, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Stop the hardware device cleanly before releasing all clip buffers and engine storage. |
| `enginePtr` | `fun $R: Region, self: ptr R MosaicAudio -> ptr 'C (AudioEngine 'C) with [/ctrl/Err, /mem/Read R]` | Borrow a stable pointer to the underlying `AudioEngine 'C` (for `PluginHost.attachAudio`). |
| `run` | `fun $R: Region, self: ptr R MosaicAudio, $Out: Type, $Rest: Row, body: (fun -> Out with [GroutAudio, ...Rest]) -> Out with [/host/Interop, /ctrl/Err, /mem/Read R, Alloc 'C, /mem/Read 'C, /mem/Write 'C, ...Rest]` | Discharge `GroutAudio` operations against this live multi-threaded native audio engine. |
| `collectRetired` | `fun $R: Region, self: ptr R MosaicAudio -> USize with [/host/Interop, /mem/Read R, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Reclaim retired clip buffers already drained by the audio thread (call once per frame). |
| `sampleRate` | `fun $R: Region, self: ptr R MosaicAudio -> U32 with [/mem/Read R]` | Return the negotiated hardware sample rate in Hz. |
| `stats` | `fun $R: Region, self: ptr R MosaicAudio -> AudioStats with [/mem/Read R, /mem/Read 'C]` | Snapshot live mixer telemetry (active voices, clips loaded, frames rendered, peak meters). |

### `NativeAudioDevice`

```tess
NativeAudioDevice = newtype struct { .handle: opt ptr 'C GroutAudioDevice = null, .sample_rate: U32 = 48000, .channels: U32 = 2, .started: Bool = false }
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.handle` | `opt ptr 'C GroutAudioDevice` |  |
| `.sample_rate` | `U32` |  |
| `.channels` | `U32` |  |
| `.started` | `Bool` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `version` | `fun -> struct { .major: U32 = 0, .minor: U32 = 0, .rev: U32 = 0 } with [/host/Interop]` |  |
| `open` | `fun engine: ptr 'C (AudioEngine 'C), cfg: AudioConfig = AudioConfig { .sample_rate: 48000, .channels: 2, .period_frames: 256, .backend: .auto } -> @1.0 with [/host/Interop, /ctrl/Err, /mem/Read 'C, /mem/Write 'C]` |  |
| `start` | `fun $Rs: Region, self: ptr Rs @1.0 -> () with [/host/Interop, /ctrl/Err, /mem/Read Rs, /mem/Write Rs]` |  |
| `stop` | `fun $Rs: Region, self: ptr Rs @1.0 -> () with [/host/Interop, /mem/Read Rs, /mem/Write Rs]` |  |
| `sampleRate` | `fun $Rs: Region, self: ptr Rs @1.0 -> U32 with [/mem/Read Rs]` |  |
| `channels` | `fun $Rs: Region, self: ptr Rs @1.0 -> U32 with [/mem/Read Rs]` |  |
| `backendId` | `fun $Rs: Region, self: ptr Rs @1.0 -> I32 with [/host/Interop, /mem/Read Rs]` |  |
| `close` | `fun $Rs: Region, self: ptr Rs @1.0 -> () with [/host/Interop, /mem/Read Rs, /mem/Write Rs]` |  |

### `PlayParams`

```tess
PlayParams = PlayParams
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.bus` | `BusId` |  |
| `.gain` | `F32` |  |
| `.pitch` | `F32` |  |
| `.pan` | `F32` |  |
| `.looping` | `Bool` |  |
| `.spatial` | `Bool` |  |
| `.pos` | `vec 3 F32` |  |
| `.ref_distance` | `F32` |  |
| `.max_distance` | `F32` |  |
| `.rolloff` | `F32` |  |
| `.attenuation` | `AttenuationModel` |  |
| `.fade_in_sec` | `F32` |  |
| `.priority` | `U8` |  |

### `QoaHeader`

```tess
QoaHeader = QoaHeader
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.total_samples` | `U32` |  |
| `.channels` | `U32` |  |
| `.sample_rate` | `U32` |  |
| `.full_frame_bytes` | `U32` |  |

### `QoaStream`

```tess
QoaStream = newtype struct { .frame_byte_off: USize = 8, .frame_start_sample: U32 = 0, .frame_samples: U32 = 0, .frame_bytes: USize = 0, .slice_idx: USize = 0, .buf_frames: USize = 0, .buf_start_sample: U32 = 0, .channels: U32 = 0, .total_samples: U32 = 0, .full_frame_bytes: USize = 0, .lms: array 2 struct { .history: array 4 I32 = array 4 I32 [0, 0, 0, 0], .weights: array 4 I32 = array 4 I32 [0, 0, 0, 0] } = array 2 struct { .history: array 4 I32 = array 4 I32 [0, 0, 0, 0], .weights: array 4 I32 = array 4 I32 [0, 0, 0, 0] } [struct { .history: array 4 I32 = array 4 I32 [0, 0, 0, 0], .weights: array 4 I32 = array 4 I32 [0, 0, 0, 0] } { .history: array 4 I32 [0, 0, 0, 0], .weights: array 4 I32 [0, 0, 0, 0] }, struct { .history: array 4 I32 = array 4 I32 [0, 0, 0, 0], .weights: array 4 I32 = array 4 I32 [0, 0, 0, 0] } { .history: array 4 I32 [0, 0, 0, 0], .weights: array 4 I32 [0, 0, 0, 0] }], .pcm_buf: array 40 F32 = /op/repeat (array 40 F32) (array 1 F32 [/op/convert F32 0.0]) 40, .frame_loaded: Bool = false }
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.frame_byte_off` | `USize` |  |
| `.frame_start_sample` | `U32` |  |
| `.frame_samples` | `U32` |  |
| `.frame_bytes` | `USize` |  |
| `.slice_idx` | `USize` |  |
| `.buf_frames` | `USize` |  |
| `.buf_start_sample` | `U32` |  |
| `.channels` | `U32` |  |
| `.total_samples` | `U32` |  |
| `.full_frame_bytes` | `USize` |  |
| `.lms` | `array 2 struct { .history: array 4 I32 = array 4 I32 [0, 0, 0, 0], .weights: array 4 I32 = array 4 I32 [0, 0, 0, 0] }` |  |
| `.pcm_buf` | `array 40 F32` |  |
| `.frame_loaded` | `Bool` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun hdr: QoaHeader -> @1.0` |  |
| `seek` | `fun $Rs: Region, self: ptr Rs @1.0, $Rb: Region, bytes: str Rb, sample_index: U32 -> Bool with [/mem/Read Rs, /mem/Read Rb, /mem/Write Rs]` |  |
| `loadFrame` | `fun $Rs: Region, self: ptr Rs @1.0, $Rb: Region, bytes: str Rb -> Bool with [/mem/Read Rs, /mem/Read Rb, /mem/Write Rs]` |  |
| `decodeNextSlice` | `fun $Rs: Region, self: ptr Rs @1.0, $Rb: Region, bytes: str Rb -> Bool with [/mem/Read Rs, /mem/Read Rb, /mem/Write Rs]` |  |
| `sampleAt` | `fun $Rs: Region, self: ptr Rs @1.0, $Rb: Region, bytes: str Rb, sample_index: U32 -> array 2 F32 with [/mem/Read Rs, /mem/Read Rb, /mem/Write Rs]` |  |

### `VoiceId`

```tess
VoiceId = newtype U32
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

## Constants

### `bus_master`

```tess
bus_master : U8
```

### `bus_music`

```tess
bus_music : U8
```

### `bus_sfx`

```tess
bus_sfx : U8
```

### `bus_ui`

```tess
bus_ui : U8
```

## Functions

### `decodeOgg`

```tess
decodeOgg : fun R: Region, $Rb: Region, bytes: str Rb -> DecodedPcm R
    with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read Rb, Alloc R]
```

### `decodeQoa`

```tess
decodeQoa : fun R: Region, $Rb: Region, bytes: str Rb -> DecodedPcm R
    with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read Rb, Alloc R]
```

### `decodeWav`

```tess
decodeWav : fun R: Region, $Rb: Region, bytes: str Rb -> DecodedPcm R
    with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read Rb, Alloc R]
```

### `encodeQoa`

```tess
encodeQoa : fun
    R: Region
    $Rs: Region
    samples: ptr Rs slice F32
    sample_rate: U32
    channels: U32
-> ArrayList R U8
    with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read Rs, Alloc R]
```

### `encodeWavPcm16`

```tess
encodeWavPcm16 : fun
    R: Region
    $Rs: Region
    samples: ptr Rs slice F32
    sample_rate: U32
    channels: U32
-> ArrayList R U8
    with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read Rs, Alloc R]
```

### `loadAssetClip`

```tess
loadAssetClip : fun $Rm: Region, view: AssetBytes Rm -> ClipId
    with [/mem/Read Rm, GroutAudio]
```

### `loadOgg`

```tess
loadOgg : fun $R: Region, bytes: str R -> ClipId with [/mem/Read R, GroutAudio]
```

### `loadQoa`

```tess
loadQoa : fun $R: Region, bytes: str R -> ClipId with [/mem/Read R, GroutAudio]
```

### `loadWav`

```tess
loadWav : fun $R: Region, bytes: str R -> ClipId with [/mem/Read R, GroutAudio]
```

### `parseQoaHeader`

```tess
parseQoaHeader : fun $R: Region, bytes: str R -> QoaHeader
    with [/ctrl/Err, /mem/Read R]
```

### `playClip`

```tess
playClip : fun clip: ClipId, gain: F32 = 1.0 -> VoiceId with [GroutAudio]
```

### `playWithParams`

```tess
playWithParams : fun
    clip: ClipId
    params: PlayParams = PlayParams { .bus: /op/convert BusId 1, .gain: 1.0, .pitch: 1.0, .pan: 0.0, .looping: false, .spatial: false, .pos: vec 3 F32 [0.0, 0.0, 0.0], .ref_distance: 1.0, .max_distance: 64.0, .rolloff: 1.0, .attenuation: .inverse, .fade_in_sec: 0.0, .priority: 128 }
-> VoiceId
    with [GroutAudio]
```

### `runWithAudioEngine`

```tess
runWithAudioEngine : fun
    $Re: Region
    $Rm: Region
    engine: ptr Re (AudioEngine Rm)
    $Out: Type
    $Rest: Row
    body: (fun -> Out with [GroutAudio, ...Rest])
-> Out
    with [
        /mem/Read Re
        /mem/Write Re
        /mem/Read Rm
        /mem/Write Rm
        Alloc Rm
        ...Rest
    ]
```

### `runWithNativeAudioEngine`

```tess
runWithNativeAudioEngine : fun
    $Re: Region
    $Rm: Region
    engine: ptr Re (AudioEngine Rm)
    $Out: Type
    $Rest: Row
    body: (fun -> Out with [GroutAudio, ...Rest])
-> Out
    with [
        /host/Interop
        /mem/Read Re
        /mem/Write Re
        /mem/Read Rm
        /mem/Write Rm
        Alloc Rm
        ...Rest
    ]
```

### `setListener`

```tess
setListener : fun l: Listener3D -> () with [GroutAudio]
```


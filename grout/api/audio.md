# Module `/grout/audio`

Layer 2 portable audio module (`/grout/audio`).

Provides:
- Portable audio handles, spatialization settings, and stats (`ClipId`, `VoiceId`, `BusId`, `PlayParams`, `Listener3D`, `AudioStats`)
- Pure-Tess freestanding decoders for WAV (`decodeWav`, `encodeWavPcm16`), QOA (`decodeQoa`, `encodeQoa`, `QoaStream`), and Ogg Vorbis I (`decodeOgg`)
- Lock-free SPSC command ring (`AudioCmdRing`) with freestanding and hardware-atomic modes
- Deterministic zero-allocation 64-voice / 16-bus stereo `F32` mixer (`AudioMixer`) with 3D spatialization, bus low-pass filters, and soft Master limiter
- Host-side `AudioEngine R` with epoch-based deferred clip retirement and `AssetServer` integration
- Compiler-lowered boundary effect `GroutAudio` (`"grout.audio"`) and native device-only `miniaudio` backend (`NativeAudioDevice`).

| Item | Kind | Summary |
| --- | --- | --- |
| [`AttenuationModel`](#attenuationmodel) | Type | Distance attenuation curve used by 3D spatialized voices. |
| [`AudioBackendKind`](#audiobackendkind) | Type | Native or browser audio output backend selector. |
| [`AudioClipDesc`](#audioclipdesc) | Type | Immutable clip descriptor transferred from the host thread to the audio thread. |
| [`AudioCmd`](#audiocmd) | Type | Command message enqueued from the game/host thread to the real-time audio mixer. |
| [`AudioCmdRing`](#audiocmdring) | Type | Bounded lock-free SPSC queue carrying `AudioCmd` messages and epoch retirement sequences. |
| [`AudioConfig`](#audioconfig) | Type | Device and mixer initialization configuration. |
| [`AudioEngine`](#audioengine) | Type | Host-side audio engine owning the pure-Tess `AudioMixer`, SPSC `AudioCmdRing`, and clip lifetimes. |
| [`AudioFormat`](#audioformat) | Type | Backing sample storage representation of a loaded audio clip. |
| [`AudioMixer`](#audiomixer) | Type | Freestanding deterministic stereo `F32` audio mixer (zero allocations during rendering), parameterized by the region `Rc` backing registered clip buffers. |
| [`AudioStats`](#audiostats) | Type | Snapshot of mixer runtime telemetry and peak levels. |
| [`BusId`](#busid) | Type | Mixing bus identifier (`0..15`). |
| [`ClipId`](#clipid) | Type | Generational 32-bit handle identifying a loaded audio clip (`0` is invalid). |
| [`DecodedPcm`](#decodedpcm) | Type | Owned interleaved `F32` PCM buffer returned by freestanding audio decoders. |
| [`GroutAudio`](#groutaudio) | Effect | Compiler-lowered boundary effect (`"grout.audio"`) exposing portable audio clip loading, 2D/3D voice playback, mixing buses, low-pass filtering, and 3D listener pose control. |
| [`Listener3D`](#listener3d) | Type | 3D audio listener pose in right-handed world space. |
| [`MiniaudioVersion`](#miniaudioversion) | Type | Unpacked upstream `miniaudio` version triple. |
| [`NativeAudioDevice`](#nativeaudiodevice) | Type | Scoped handle owning a live native `miniaudio` playback stream bound to a pinned `AudioEngine 'C`. |
| [`PlayCmd`](#playcmd) | Type | Payload for starting a 2D or 3D playback voice. |
| [`PlayParams`](#playparams) | Type | Playback parameters for starting a 2D or 3D voice. |
| [`QoaHeader`](#qoaheader) | Type | Parsed metadata from a QOA file header and its first frame header. |
| [`QoaStream`](#qoastream) | Type | Zero-allocation streaming QOA decoder state kept per active streaming voice. |
| [`VoiceId`](#voiceid) | Type | Generational 32-bit handle identifying a playing mixer voice (`0` is invalid). |
| [`bus_master`](#bus_master) | Constant | Built-in Master output bus identifier (`0`). |
| [`bus_music`](#bus_music) | Constant | Built-in music bus identifier (`2`, routed to Master). |
| [`bus_sfx`](#bus_sfx) | Constant | Built-in sound effects bus identifier (`1`, routed to Master). |
| [`bus_ui`](#bus_ui) | Constant | Built-in user interface audio bus identifier (`3`, routed to Master). |
| [`codec_ogg`](#codec_ogg) | Constant | Pure-Tess Ogg Vorbis I decoder submodule. |
| [`codec_qoa`](#codec_qoa) | Constant | Pure-Tess QOA streaming decoder and encoder submodule. |
| [`codec_wav`](#codec_wav) | Constant | Pure-Tess RIFF/WAVE decoder and PCM16 encoder submodule. |
| [`contract`](#contract) | Constant | Compiler-lowered `GroutAudio` boundary effect and handlers submodule. |
| [`decodeOgg`](#decodeogg) | Function | Decode an Ogg Vorbis I (`.ogg`) byte slice into normalized interleaved `F32` PCM (`1` or `2` channels). |
| [`decodeQoa`](#decodeqoa) | Function | Decode an entire QOA bitstream upfront into normalized interleaved `F32` PCM (`1` or `2` channels). |
| [`decodeWav`](#decodewav) | Function | Decode a RIFF/WAVE byte slice into normalized interleaved `F32` PCM (`1` or `2` channels). |
| [`encodeQoa`](#encodeqoa) | Function | Encode interleaved `F32` PCM (`1` or `2` channels) into a compliant QOA v1 byte buffer. |
| [`encodeWavPcm16`](#encodewavpcm16) | Function | Encode interleaved `F32` PCM (`[-1.0, 1.0]`) into a standard 16-bit PCM RIFF/WAVE byte buffer. |
| [`engine`](#engine) | Constant | Host-side `AudioEngine R` with deferred epoch retirement submodule. |
| [`loadAssetClip`](#loadassetclip) | Function | Auto-detect WAV (`RIFF`), QOA (`qoaf`), or Ogg Vorbis (`OggS`) from an `AssetBytes` view via `GroutAudio`. |
| [`loadOgg`](#loadogg) | Function | Decode an Ogg Vorbis I byte slice via `GroutAudio`. |
| [`loadQoa`](#loadqoa) | Function | Load a streaming QOA byte slice via `GroutAudio`. |
| [`loadWav`](#loadwav) | Function | Decode a WAV byte slice via `GroutAudio`. |
| [`max_buses`](#max_buses) | Constant | Maximum number of mixing buses in an `AudioMixer`. |
| [`max_clips`](#max_clips) | Constant | Maximum number of concurrently registered audio clips in an `AudioEngine`. |
| [`max_voices`](#max_voices) | Constant | Maximum number of concurrently active mixing voices in an `AudioMixer`. |
| [`miniaudio_ffi`](#miniaudio_ffi) | Constant | Raw C FFI bindings to vendored device-only `miniaudio` shim submodule. |
| [`mixer`](#mixer) | Constant | Deterministic zero-allocation stereo mixer and DSP submodule. |
| [`module_version`](#module_version) | Constant | Version tag of the `/grout/audio` module contract. |
| [`native_backend`](#native_backend) | Constant | Multi-threaded native `miniaudio` playback device backend submodule. |
| [`parseQoaHeader`](#parseqoaheader) | Function | Validate a QOA byte slice and return its header metadata without decoding samples. |
| [`playClip`](#playclip) | Function | Start playing a 2D sound effect clip on `BusId.sfx` at unity gain via `GroutAudio`. |
| [`playWithParams`](#playwithparams) | Function | Start playing a clip with a structured `PlayParams` configuration via `GroutAudio`. |
| [`ring`](#ring) | Constant | Lock-free SPSC command ring buffer submodule. |
| [`runWithAudioEngine`](#runwithaudioengine) | Function | Discharge `GroutAudio` directly against a freestanding `AudioEngine Rm` (zero `/host/Interop`). |
| [`runWithNativeAudioEngine`](#runwithnativeaudioengine) | Function | Discharge `GroutAudio` against a live multi-threaded native `AudioEngine Rm` using hardware atomics. |
| [`setListener`](#setlistener) | Function | Update the 3D audio listener from a `Listener3D` struct via `GroutAudio`. |
| [`types`](#types) | Constant | Portable value types, generational handles, and spatialization structs submodule. |

## Effects

### `GroutAudio`

```tess
GroutAudio = effect
```

Compiler-lowered boundary effect (`"grout.audio"`) exposing portable audio clip loading,
2D/3D voice playback, mixing buses, low-pass filtering, and 3D listener pose control.

**Operations**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `loadWavBytes` | `fun $R: Region, str R -> ClipId with [/mem/Read R]` | Decode a WAV byte slice and register it, returning a generational `ClipId` (`invalid` on error). |
| `loadQoaBytes` | `fun $R: Region, str R -> ClipId with [/mem/Read R]` | Register a QOA bitstream for streaming playback, returning a generational `ClipId`. |
| `loadOggBytes` | `fun $R: Region, str R -> ClipId with [/mem/Read R]` | Decode an Ogg Vorbis I byte slice and register it, returning a generational `ClipId`. |
| `loadPcmF32` | `fun $R: Region, ptr R slice F32, U32, U32 -> ClipId with [/mem/Read R]` | Register raw interleaved `F32` PCM samples (`1` or `2` channels), returning a `ClipId`. |
| `unloadClip` | `fun ClipId -> ()` | Unload a previously registered clip and stop any active voices reading it. |
| `play` | `fun ClipId, BusId, F32, F32, F32, Bool -> VoiceId` | Start playing a 2D voice on `bus`, returning its generational `VoiceId`. |
| `play3D` | `fun ClipId, BusId, F32, F32, Bool, F32, F32, F32, F32, F32 -> VoiceId` | Start playing a 3D spatialized voice on `bus`, returning its generational `VoiceId`. |
| `stop` | `fun VoiceId, F32 -> ()` | Fade out and stop a voice (`fade_out_sec <= 0.0` uses a 5 ms click-free ramp). |
| `setVoicePaused` | `fun VoiceId, Bool -> ()` | Pause or resume an active voice. |
| `setVoiceGain` | `fun VoiceId, F32, F32 -> ()` | Smoothly adjust an active voice's linear gain over `ramp_sec` seconds. |
| `setVoicePitch` | `fun VoiceId, F32 -> ()` | Update an active voice's pitch / playback speed multiplier. |
| `setVoicePan` | `fun VoiceId, F32 -> ()` | Update a non-spatial voice's stereo pan (`[-1.0, 1.0]`). |
| `setVoicePosition` | `fun VoiceId, F32, F32, F32 -> ()` | Update a 3D spatialized voice's world-space position. |
| `isVoicePlaying` | `fun VoiceId -> Bool` | Return `true` while `voice` is still active in the mixer. |
| `setBusGain` | `fun BusId, F32, F32 -> ()` | Smoothly adjust mixing bus `bus` gain over `ramp_sec` seconds. |
| `setBusMuted` | `fun BusId, Bool -> ()` | Mute or unmute mixing bus `bus`. |
| `setBusLowpass` | `fun BusId, F32 -> ()` | Set the 1-pole low-pass cutoff frequency in Hz for `bus` (`0.0` disables filtering). |
| `setListener3D` | `fun F32, F32, F32, F32, F32, F32, F32, F32, F32 -> ()` | Update the 3D audio listener pose (`pos`, `forward`, `up`). |
| `stopAll` | `fun F32 -> ()` | Fade out and stop every active voice. |
| `sampleRate` | `fun -> U32` | Return the active output sample rate in Hz. |

## Types

### `AttenuationModel`

```tess
AttenuationModel = AttenuationModel
```

Distance attenuation curve used by 3D spatialized voices.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.none` | `0` | No distance attenuation (constant gain regardless of distance). |
| `.inverse` | `1` | Inverse-distance rolloff (`ref / (ref + rolloff * (d - ref))`). |
| `.linear` | `2` | Linear rolloff reaching zero at `max_distance`. |
| `.exponential` | `3` | Exponential rolloff (`(d / ref) ^ (-rolloff)`). |

### `AudioBackendKind`

```tess
AudioBackendKind = AudioBackendKind
```

Native or browser audio output backend selector.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.auto` | `0` | Automatically select the best available platform audio backend. |
| `.null_headless` | `1` | Headless null device backend (real background timer callback, no sound hardware). |
| `.web_worklet` | `2` | Browser Web Audio `AudioWorklet` backend. |

### `AudioClipDesc`

```tess
AudioClipDesc = AudioClipDesc
```

Immutable clip descriptor transferred from the host thread to the audio thread.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.clip_id` | `ClipId` | Generational clip identifier assigned by `AudioEngine`. |
| `.format` | `AudioFormat` | Storage format (`pcm_f32` or `qoa_stream`). |
| `.sample_rate` | `U32` | Source sample rate in Hz. |
| `.channels` | `U32` | Source channel count (`1` or `2`). |
| `.frame_count` | `U32` | Total source frames per channel. |
| `.data_addr` | `USize` | Raw address of immutable host-owned sample or QOA bytes (`0` = empty; guarded by epoch retirement). |
| `.byte_len` | `U32` | Byte length of the backing buffer pointed to by `data_ptr`. |

### `AudioCmd`

```tess
AudioCmd = AudioCmd
```

Command message enqueued from the game/host thread to the real-time audio mixer.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.none` | `()` | No-op sentinel slot. |
| `.register_clip` | `AudioClipDesc` | Publish an immutable clip descriptor to the mixer's clip table. |
| `.unregister_clip` | `struct { .clip_id: ClipId, .retire_seq: U64 }` | Unregister a clip and stop any voices reading it, retiring at `retire_seq`. |
| `.play_voice` | `PlayCmd` | Start playing a voice with pre-allocated `VoiceId`. |
| `.stop_voice` | `struct { .voice_id: VoiceId, .fade_out_sec: F32 }` | Fade out and stop a voice (`fade_out_sec <= 0` uses a click-free 5 ms ramp). |
| `.set_voice_paused` | `struct { .voice_id: VoiceId, .paused: Bool }` | Pause or resume an active voice. |
| `.set_voice_gain` | `struct { .voice_id: VoiceId, .gain: F32, .ramp_sec: F32 }` | Smoothly update a voice's target linear gain. |
| `.set_voice_pitch` | `struct { .voice_id: VoiceId, .pitch: F32 }` | Update a voice's pitch / playback speed multiplier. |
| `.set_voice_pan` | `struct { .voice_id: VoiceId, .pan: F32 }` | Update a non-spatial voice's stereo pan (`[-1, 1]`). |
| `.set_voice_pos` | `struct { .voice_id: VoiceId, .pos: vec 3 F32 }` | Update a spatial voice's 3D world-space position. |
| `.set_bus_gain` | `struct { .bus: BusId, .gain: F32, .ramp_sec: F32 }` | Smoothly update a mixing bus's target gain. |
| `.set_bus_mute` | `struct { .bus: BusId, .muted: Bool }` | Mute or unmute a mixing bus. |
| `.set_bus_lowpass` | `struct { .bus: BusId, .cutoff_hz: F32 }` | Configure a mixing bus's 1-pole low-pass cutoff frequency in Hz (`0` or `>= nyquist` disables). |
| `.set_bus_parent` | `struct { .bus: BusId, .parent: BusId }` | Route a user bus (`bus != master`) into `parent` bus. |
| `.set_listener` | `Listener3D` | Update the 3D listener pose. |
| `.stop_all` | `F32` | Fade out and stop every active voice. |

### `AudioCmdRing`

```tess
AudioCmdRing = newtype struct { .head: U32 = 0, .tail: U32 = 0, .completed_seq: U64 = 0, .dropped_count: U64 = 0, .slots: array 128 AudioCmd = /op/repeat (array 128 AudioCmd) (array 1 AudioCmd [/op/variant AudioCmd none ()]) 128 }
```

Bounded lock-free SPSC queue carrying `AudioCmd` messages and epoch retirement sequences.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.head` | `U32` | Consumer read cursor (advanced strictly by the audio thread). |
| `.tail` | `U32` | Producer write cursor (advanced strictly by the host/game thread). |
| `.completed_seq` | `U64` | Latest epoch sequence observed and rendered past by the audio thread. |
| `.dropped_count` | `U64` | Cumulative commands dropped due to a full ring buffer. |
| `.slots` | `array 128 AudioCmd` | Fixed circular command storage (`cmd_ring_capacity` slots). |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `AudioCmdRing` | Construct an empty command ring. |
| `initAt` | `fun $R: Region, self: ptr R AudioCmdRing -> () with [/mem/Write R]` | Initialize a command ring in place without copying the slot array on the stack. |
| `len` | `fun $R: Region, self: ptr R AudioCmdRing -> U32 with [/mem/Read R]` | Return the number of queued commands (single-threaded / freestanding view). |
| `push` | `fun $R: Region, self: ptr R AudioCmdRing, cmd: AudioCmd -> Bool with [/mem/Read R, /mem/Write R]` | Enqueue `cmd` in single-threaded / freestanding mode. Returns `false` if the ring is full. |
| `pop` | `fun $R: Region, self: ptr R AudioCmdRing -> opt AudioCmd with [/mem/Read R, /mem/Write R]` | Dequeue the oldest command in single-threaded / freestanding mode. |
| `pushAtomic` | `fun $R: Region, self: ptr R AudioCmdRing, cmd: AudioCmd -> Bool with [/host/Interop, /mem/Read R, /mem/Write R]` | Enqueue `cmd` with acquire/release hardware atomics for multi-threaded native audio. |
| `popAtomic` | `fun $R: Region, self: ptr R AudioCmdRing -> opt AudioCmd with [/host/Interop, /mem/Read R, /mem/Write R]` | Dequeue the oldest command with acquire/release hardware atomics for multi-threaded native audio. |
| `publishCompletedSeq` | `fun $R: Region, self: ptr R AudioCmdRing, seq: U64 -> () with [/mem/Read R, /mem/Write R]` | Publish `seq` as completed (single-threaded / freestanding mode). |
| `completedSeq` | `fun $R: Region, self: ptr R AudioCmdRing -> U64 with [/mem/Read R]` | Read the latest completed retirement sequence (single-threaded / freestanding mode). |
| `publishCompletedSeqAtomic` | `fun $R: Region, self: ptr R AudioCmdRing, seq: U64 -> () with [/host/Interop, /mem/Read R, /mem/Write R]` | Publish `seq` as completed with `.release` ordering (multi-threaded native audio). |
| `completedSeqAtomic` | `fun $R: Region, self: ptr R AudioCmdRing -> U64 with [/host/Interop, /mem/Read R]` | Read the latest completed retirement sequence with `.acquire` ordering. |

### `AudioConfig`

```tess
AudioConfig = AudioConfig
```

Device and mixer initialization configuration.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.sample_rate` | `U32` | Target output sample rate in Hz (`48000` by default). |
| `.channels` | `U32` | Output channel count (`2` for stereo). |
| `.period_frames` | `U32` | Preferred hardware callback period in frames (`256` frames = ~5.3 ms at 48 kHz). |
| `.backend` | `AudioBackendKind` | Output backend selection. |

### `AudioEngine`

```tess
AudioEngine : fun R: Region -> Type
```

Host-side audio engine owning the pure-Tess `AudioMixer`, SPSC `AudioCmdRing`, and clip lifetimes.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.mixer_box` | `opt ptr R slice (AudioMixer R)` | Heap-pinned real-time deterministic stereo mixer (`1`-element slice in region `R`). |
| `.ring_box` | `opt ptr R slice AudioCmdRing` | Heap-pinned lock-free SPSC command ring (`1`-element slice in region `R`). |
| `.clips` | `ArrayList R struct { .active: Bool = false, .gen: U32 = 0, .clip_id: ClipId = /op/convert ClipId 0, .storage: union [Attr tag enum { .none, .pcm, .qoa }] { .none: (), .pcm: ArrayList R F32, .qoa: ArrayList R U8 } = /op/variant union [Attr tag enum { .none, .pcm, .qoa }] { .none: (), .pcm: ArrayList R F32, .qoa: ArrayList R U8 } none () }` | Host-side owned clip allocations (`max_clips` slots). |
| `.retired` | `ArrayList R struct { .retire_seq: U64 = 0, .storage: union [Attr tag enum { .none, .pcm, .qoa }] { .none: (), .pcm: ArrayList R F32, .qoa: ArrayList R U8 } = /op/variant union [Attr tag enum { .none, .pcm, .qoa }] { .none: (), .pcm: ArrayList R F32, .qoa: ArrayList R U8 } none () }` | Clip buffers awaiting safe reclamation after the audio thread advances past `retire_seq`. |
| `.next_voice_gen` | `U32` | Next monotonic voice generation counter. |
| `.next_voice_slot` | `U32` | Next round-robin voice handle slot counter. |
| `.next_retire_seq` | `U64` | Next monotonic epoch retirement sequence number. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun sample_rate: U32 -> AudioEngine R with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R]` | Initialize a new `AudioEngine R` configured for `sample_rate` Hz (heap-pins mixer & ring). |
| `mixerPtr` | `fun $Rs: Region, self: ptr Rs (AudioEngine R) -> ptr R (AudioMixer R) with [/mem/Read Rs]` | Borrow a mutable pointer to the heap-pinned `AudioMixer R`. |
| `ringPtr` | `fun $Rs: Region, self: ptr Rs (AudioEngine R) -> ptr R AudioCmdRing with [/mem/Read Rs]` | Borrow a mutable pointer to the heap-pinned `AudioCmdRing`. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (AudioEngine R) -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Release all active and retired clip allocations plus mixer/ring storage (stop native device first!). |
| `sampleRate` | `fun $Rs: Region, self: ptr Rs (AudioEngine R) -> U32 with [/mem/Read R, /mem/Read Rs]` | Return the configured output sample rate in Hz. |
| `allocVoiceId` | `fun $Rs: Region, self: ptr Rs (AudioEngine R) -> VoiceId with [/mem/Read Rs, /mem/Write Rs]` | Allocate a fresh generational `VoiceId`. |
| `findFreeClipSlot` | `fun $Rs: Region, self: ptr Rs (AudioEngine R) -> USize with [/ctrl/Err, /mem/Read R, /mem/Read Rs]` | Find a free clip slot index or fail with `'AudioClipTableFull`. |
| `stagePcmClip` | `fun $Rs: Region, self: ptr Rs (AudioEngine R), pcm: DecodedPcm R -> AudioClipDesc with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Register a decoded `DecodedPcm R` buffer and return `(ClipId, AudioClipDesc)` without enqueueing. |
| `stageQoaClip` | `fun $Rs: Region, self: ptr Rs (AudioEngine R), $Rb: Region, bytes: str Rb -> AudioClipDesc with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Rb, Alloc R]` | Stage an immutable QOA byte copy for zero-allocation streaming playback. |
| `stageUnload` | `fun $Rs: Region, self: ptr Rs (AudioEngine R), clip_id: ClipId -> opt U64 with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Prepare a clip unload by moving its storage into the deferred retirement queue. |
| `collectRetired` | `fun $Rs: Region, self: ptr Rs (AudioEngine R) -> USize with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Free all retired clip buffers whose `retire_seq <= completed_seq` (freestanding). |
| `collectRetiredAtomic` | `fun $Rs: Region, self: ptr Rs (AudioEngine R) -> USize with [/host/Interop, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Free all retired clip buffers observed past by the real-time audio thread (native atomic). |
| `reclaimUpTo` | `fun $Rs: Region, self: ptr Rs (AudioEngine R), done_seq: U64 -> USize with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Free retired entries up to `done_seq`. |
| `loadWavBytes` | `fun $Rs: Region, self: ptr Rs (AudioEngine R), $Rb: Region, bytes: str Rb -> ClipId with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Rb, Alloc R]` | Decode a WAV byte slice and register it in freestanding mode. |
| `loadWavBytesAtomic` | `fun $Rs: Region, self: ptr Rs (AudioEngine R), $Rb: Region, bytes: str Rb -> ClipId with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Rb, Alloc R]` | Decode a WAV byte slice and register it using atomic ring push (native multi-threaded). |
| `loadQoaBytes` | `fun $Rs: Region, self: ptr Rs (AudioEngine R), $Rb: Region, bytes: str Rb -> ClipId with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Rb, Alloc R]` | Register a QOA bitstream for zero-allocation streaming playback (freestanding). |
| `loadQoaBytesAtomic` | `fun $Rs: Region, self: ptr Rs (AudioEngine R), $Rb: Region, bytes: str Rb -> ClipId with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Rb, Alloc R]` | Register a QOA bitstream for streaming playback using atomic ring push. |
| `loadOggBytes` | `fun $Rs: Region, self: ptr Rs (AudioEngine R), $Rb: Region, bytes: str Rb -> ClipId with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Rb, Alloc R]` | Decode an Ogg Vorbis I byte slice and register it (freestanding). |
| `loadOggBytesAtomic` | `fun $Rs: Region, self: ptr Rs (AudioEngine R), $Rb: Region, bytes: str Rb -> ClipId with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Rb, Alloc R]` | Decode an Ogg Vorbis I byte slice and register it using atomic ring push. |
| `loadPcmF32` | `fun $Rs: Region, self: ptr Rs (AudioEngine R), $Rp: Region, samples: ptr Rp slice F32, sample_rate: U32, channels: U32 -> ClipId with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Rp, Alloc R]` | Copy interleaved `F32` PCM samples into a clip and register it (freestanding). |
| `loadPcmF32Atomic` | `fun $Rs: Region, self: ptr Rs (AudioEngine R), $Rp: Region, samples: ptr Rp slice F32, sample_rate: U32, channels: U32 -> ClipId with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Rp, Alloc R]` | Copy interleaved `F32` PCM samples into a clip and register it using atomic ring push. |
| `loadAutoBytes` | `fun $Rs: Region, self: ptr Rs (AudioEngine R), $Rb: Region, bytes: str Rb -> ClipId with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Rb, Alloc R]` | Auto-detect WAV (`RIFF`), QOA (`qoaf`), or Ogg Vorbis (`OggS`) from raw bytes and load. |
| `loadAssetBytes` | `fun $Rs: Region, self: ptr Rs (AudioEngine R), $Rm: Region, view: AssetBytes Rm -> ClipId with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Rm, Alloc R]` | Load an audio clip directly from a Layer 2 `AssetBytes RM` view (auto-detecting format). |
| `unloadClip` | `fun $Rs: Region, self: ptr Rs (AudioEngine R), clip_id: ClipId -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Unload `clip_id`, retiring its backing storage safely after the audio thread drains. |
| `unloadClipAtomic` | `fun $Rs: Region, self: ptr Rs (AudioEngine R), clip_id: ClipId -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Unload `clip_id` with atomic command submission for multi-threaded native audio. |
| `playWithParams` | `fun $Rs: Region, self: ptr Rs (AudioEngine R), clip_id: ClipId, params: PlayParams -> VoiceId with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs]` | Enqueue a voice start command in freestanding mode and return its generational `VoiceId`. |
| `playWithParamsAtomic` | `fun $Rs: Region, self: ptr Rs (AudioEngine R), clip_id: ClipId, params: PlayParams -> VoiceId with [/host/Interop, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs]` | Enqueue a voice start command with hardware atomics (native multi-threaded). |
| `renderFrames` | `fun $Rs: Region, self: ptr Rs (AudioEngine R), $Ro: Region, out: ptr Ro slice F32, frame_count: U32 -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Ro]` | Render `frame_count` interleaved stereo `F32` frames directly into `out` (freestanding). |
| `renderFramesAtomic` | `fun $Rs: Region, self: ptr Rs (AudioEngine R), $Ro: Region, out: ptr Ro slice F32, frame_count: U32 -> () with [/host/Interop, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Ro]` | Render `frame_count` stereo frames with atomic ring synchronization (native OS audio callback). |
| `stats` | `fun $Rs: Region, self: ptr Rs (AudioEngine R) -> AudioStats with [/mem/Read R, /mem/Read Rs]` | Snapshot current mixer telemetry and peak meters. |

### `AudioFormat`

```tess
AudioFormat = AudioFormat
```

Backing sample storage representation of a loaded audio clip.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.pcm_f32` | `0` | Decoded interleaved 32-bit floating-point PCM (`[-1.0, 1.0]`). |
| `.qoa_stream` | `1` | Compressed QOA bitstream decoded lazily in 20-sample slices during mixing. |

### `AudioMixer`

```tess
AudioMixer : fun Rc: Region -> Type
```

Freestanding deterministic stereo `F32` audio mixer (zero allocations during rendering),
parameterized by the region `Rc` backing registered clip buffers.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.sample_rate` | `U32` | Output sample rate in Hz. |
| `.clips` | `array 256 struct { .active: Bool = false, .desc: AudioClipDesc = AudioClipDesc { .clip_id: /op/convert ClipId 0, .format: .pcm_f32, .sample_rate: 48000, .channels: 1, .frame_count: 0, .data_addr: 0, .byte_len: 0 }, .qoa_hdr: QoaHeader = QoaHeader { .total_samples: 0, .channels: 0, .sample_rate: 0, .full_frame_bytes: 0 } }` | Registered clip descriptors indexed by `ClipId.slot ()`. |
| `.voices` | `array 64 struct { .active: Bool = false, .paused: Bool = false, .stopping: Bool = false, .voice_id: VoiceId = /op/convert VoiceId 0, .clip_id: ClipId = /op/convert ClipId 0, .bus: BusId = /op/convert BusId 1, .priority: U8 = 128, .phase: F64 = 0.0, .pitch: F32 = 1.0, .looping: Bool = false, .gain: F32 = 0.0, .target_gain: F32 = 1.0, .gain_step: F32 = 0.0, .pan: F32 = 0.0, .cur_pan_l: F32 = 1.0, .cur_pan_r: F32 = 1.0, .pan_initialized: Bool = false, .spatial: Bool = false, .pos: vec 3 F32 = vec 3 F32 [0.0, 0.0, 0.0], .ref_distance: F32 = 1.0, .max_distance: F32 = 64.0, .rolloff: F32 = 1.0, .attenuation: AttenuationModel = .inverse, .qoa_stream: QoaStream = QoaStream { .frame_byte_off: 8, .frame_start_sample: 0, .frame_samples: 0, .frame_bytes: 0, .slice_idx: 0, .buf_frames: 0, .buf_start_sample: 0, .channels: 0, .total_samples: 0, .full_frame_bytes: 0, .lms: array 2 struct { .history: array 4 I32 = array 4 I32 [0, 0, 0, 0], .weights: array 4 I32 = array 4 I32 [0, 0, 0, 0] } [struct { .history: array 4 I32 = array 4 I32 [0, 0, 0, 0], .weights: array 4 I32 = array 4 I32 [0, 0, 0, 0] } { .history: array 4 I32 [0, 0, 0, 0], .weights: array 4 I32 [0, 0, 0, 0] }, struct { .history: array 4 I32 = array 4 I32 [0, 0, 0, 0], .weights: array 4 I32 = array 4 I32 [0, 0, 0, 0] } { .history: array 4 I32 [0, 0, 0, 0], .weights: array 4 I32 [0, 0, 0, 0] }], .pcm_buf: /op/repeat (array 40 F32) (array 1 F32 [/op/convert F32 0.0]) 40, .frame_loaded: false } }` | Active voice pool (`max_voices` = 64). |
| `.buses` | `array 16 struct { .parent: BusId = /op/convert BusId 0, .gain: F32 = 1.0, .target_gain: F32 = 1.0, .gain_step: F32 = 0.0, .muted: Bool = false, .mute_gain: F32 = 1.0, .mute_target: F32 = 1.0, .mute_step: F32 = 0.0, .lowpass_hz: F32 = 0.0, .lp_alpha: F32 = 1.0, .lp_l: F32 = 0.0, .lp_r: F32 = 0.0 }` | Hierarchical mixing bus table (`max_buses` = 16). |
| `.listener` | `Listener3D` | Current 3D listener pose. |
| `.frames_rendered` | `U64` | Cumulative stereo frames rendered since initialization. |
| `.peak_l` | `F32` | Peak left amplitude of the most recent render block. |
| `.peak_r` | `F32` | Peak right amplitude of the most recent render block. |
| `.seen_retire_seq` | `U64` | Highest retirement sequence observed while draining commands. |
| `.bus_buf` | `array 4096 F32` | Reusable per-bus interleaved stereo sub-block scratch (`16 buses * 128 frames * 2 channels`). |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `initAt` | `fun $R: Region, self: ptr R (AudioMixer Rc), sample_rate: U32 -> () with [/mem/Write R]` | Initialize a mixer in place at `self` without putting `AudioMixer` on the stack. |
| `init` | `fun sample_rate: U32 -> AudioMixer Rc` | Create a fresh deterministic mixer configured for `sample_rate` Hz. |
| `isVoiceActive` | `fun $R: Region, self: ptr R (AudioMixer Rc), voice_id: VoiceId -> Bool with [/mem/Read R]` | Return `true` when `voice_id` currently matches an active voice slot. |
| `activeVoiceCount` | `fun $R: Region, self: ptr R (AudioMixer Rc) -> U32 with [/mem/Read R]` | Return the number of currently active voices. |
| `loadedClipCount` | `fun $R: Region, self: ptr R (AudioMixer Rc) -> U32 with [/mem/Read R]` | Return the number of currently registered clip slots. |
| `allocVoiceSlot` | `fun $R: Region, self: ptr R (AudioMixer Rc), priority: U8 -> opt USize with [/mem/Read R]` | Find a free voice slot or steal the lowest-priority / quietest active slot. |
| `applyCmd` | `fun $R: Region, self: ptr R (AudioMixer Rc), cmd: AudioCmd -> () with [/mem/Read R, /mem/Write R]` | Apply a single decoded command from `AudioCmdRing`. |
| `renderSubblock` | `fun $R: Region, self: ptr R (AudioMixer Rc), $Ro: Region, out: ptr Ro slice F32, frames: USize, $Rpl: Region, blk_peak_l: ptr Rpl F32, $Rpr: Region, blk_peak_r: ptr Rpr F32 -> () with [/mem/Read Rc, /mem/Read R, /mem/Write R, /mem/Write Ro, /mem/Read Rpl, /mem/Write Rpl, /mem/Read Rpr, /mem/Write Rpr]` |  |
| `renderFrames` | `fun $R: Region, self: ptr R (AudioMixer Rc), $Rr: Region, cmd_ring: ptr Rr AudioCmdRing, $Ro: Region, out: ptr Ro slice F32, frame_count: U32 -> () with [/mem/Read Rc, /mem/Read R, /mem/Write R, /mem/Read Rr, /mem/Write Rr, /mem/Write Ro]` | Drain `cmd_ring` and render `frame_count` interleaved stereo `F32` frames into `out` (freestanding). |
| `renderFramesAtomic` | `fun $R: Region, self: ptr R (AudioMixer Rc), $Rr: Region, cmd_ring: ptr Rr AudioCmdRing, $Ro: Region, out: ptr Ro slice F32, frame_count: U32 -> () with [/host/Interop, /mem/Read Rc, /mem/Read R, /mem/Write R, /mem/Read Rr, /mem/Write Rr, /mem/Write Ro]` | Drain `cmd_ring` with hardware atomics and render `frame_count` stereo frames (native OS audio thread). |

### `AudioStats`

```tess
AudioStats = AudioStats
```

Snapshot of mixer runtime telemetry and peak levels.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.active_voices` | `U32` | Number of currently active (non-finished) voices. |
| `.clips_loaded` | `U32` | Number of currently registered clips. |
| `.frames_rendered` | `U64` | Cumulative number of stereo frames rendered by the mixer. |
| `.commands_dropped` | `U64` | Cumulative commands dropped due to a full SPSC command ring. |
| `.peak_l` | `F32` | Peak absolute left-channel amplitude observed in the most recent render block. |
| `.peak_r` | `F32` | Peak absolute right-channel amplitude observed in the most recent render block. |

### `BusId`

```tess
BusId = newtype U8
```

Mixing bus identifier (`0..15`).

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `master` | `BusId` | Master output bus (`0`). |
| `sfx` | `BusId` | Sound effects bus (`1`). |
| `music` | `BusId` | Music bus (`2`). |
| `ui` | `BusId` | UI sound effects bus (`3`). |
| `raw` | `fun self: BusId -> U8` | Return the raw 8-bit bus index. |
| `index` | `fun self: BusId -> USize` | Return the zero-based bus index clamped to `0 ..< max_buses`. |

### `ClipId`

```tess
ClipId = newtype U32
```

Generational 32-bit handle identifying a loaded audio clip (`0` is invalid).

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `invalid` | `ClipId` | Sentinel invalid clip identifier (`0`). |
| `make` | `fun slot: U32, generation: U32 -> ClipId` | Pack a zero-based `slot` and 16-bit `generation` into a valid `ClipId`. |
| `raw` | `fun self: ClipId -> U32` | Return the raw 32-bit integer value. |
| `isValid` | `fun self: ClipId -> Bool` | Return `true` when this handle is non-zero. |
| `slot` | `fun self: ClipId -> USize` | Return the zero-based slot index (undefined for `invalid`). |
| `generation` | `fun self: ClipId -> U32` | Return the 16-bit generation tag. |

### `DecodedPcm`

```tess
DecodedPcm : fun R: Region -> Type
```

Owned interleaved `F32` PCM buffer returned by freestanding audio decoders.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.samples` | `ArrayList R F32` | Interleaved normalized floating-point samples (`frame_count * channels`). |
| `.sample_rate` | `U32` | Source sample rate in Hz. |
| `.channels` | `U32` | Source channel count (`1` for mono, `2` for stereo). |
| `.frame_count` | `U32` | Total number of multi-channel sample frames. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $Rs: Region, self: ptr Rs (DecodedPcm R) -> () with [/mem/Read Rs, /mem/Write Rs, Alloc R]` | Release the underlying sample buffer. |
| `asSlice` | `fun $Rs: Region, self: ptr Rs (DecodedPcm R) -> ptr R slice F32 with [/mem/Read Rs]` | Borrow the interleaved sample buffer as a slice. |

### `Listener3D`

```tess
Listener3D = Listener3D
```

3D audio listener pose in right-handed world space.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.pos` | `vec 3 F32` | Listener world-space position `[x, y, z]`. |
| `.forward` | `vec 3 F32` | Unit forward direction `[x, y, z]`. |
| `.up` | `vec 3 F32` | Unit up direction `[x, y, z]`. |

### `MiniaudioVersion`

```tess
MiniaudioVersion = MiniaudioVersion
```

Unpacked upstream `miniaudio` version triple.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.major` | `U32` | Major version (`0`). |
| `.minor` | `U32` | Minor version (`11`). |
| `.rev` | `U32` | Patch revision. |

### `NativeAudioDevice`

```tess
NativeAudioDevice = newtype struct { .handle: opt ptr 'C GroutAudioDevice = null, .sample_rate: U32 = 48000, .channels: U32 = 2, .started: Bool = false }
```

Scoped handle owning a live native `miniaudio` playback stream bound to a pinned `AudioEngine 'C`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.handle` | `opt ptr 'C GroutAudioDevice` | Raw opaque `GroutAudioDevice` pointer (`null` when closed). |
| `.sample_rate` | `U32` | Negotiated hardware sample rate in Hz. |
| `.channels` | `U32` | Negotiated hardware channel count. |
| `.started` | `Bool` | `true` while playback callbacks are actively running. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `version` | `fun -> MiniaudioVersion with [/host/Interop]` | Query the vendored `miniaudio` version without opening a device. |
| `open` | `fun engine: ptr 'C (AudioEngine 'C), cfg: AudioConfig -> NativeAudioDevice with [/host/Interop, /ctrl/Err, /mem/Read 'C, /mem/Write 'C]` | Open a native playback device attached to a pinned `AudioEngine 'C` (must outlive the device). |
| `start` | `fun $Rs: Region, self: ptr Rs NativeAudioDevice -> () with [/host/Interop, /ctrl/Err, /mem/Read Rs, /mem/Write Rs]` | Start invoking real-time audio callbacks on the OS audio thread. |
| `stop` | `fun $Rs: Region, self: ptr Rs NativeAudioDevice -> () with [/host/Interop, /mem/Read Rs, /mem/Write Rs]` | Stop real-time audio callbacks (blocks until any in-flight callback returns). |
| `sampleRate` | `fun $Rs: Region, self: ptr Rs NativeAudioDevice -> U32 with [/mem/Read Rs]` | Return the negotiated device sample rate in Hz. |
| `channels` | `fun $Rs: Region, self: ptr Rs NativeAudioDevice -> U32 with [/mem/Read Rs]` | Negotiated hardware channel count. |
| `backendId` | `fun $Rs: Region, self: ptr Rs NativeAudioDevice -> I32 with [/host/Interop, /mem/Read Rs]` | Return the active miniaudio backend identifier (`-1` if closed). |
| `close` | `fun $Rs: Region, self: ptr Rs NativeAudioDevice -> () with [/host/Interop, /mem/Read Rs, /mem/Write Rs]` | Stop and release the underlying `miniaudio` device and context cleanly. |

### `PlayCmd`

```tess
PlayCmd = PlayCmd
```

Payload for starting a 2D or 3D playback voice.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.voice_id` | `VoiceId` | Pre-allocated generational voice handle returned to the caller. |
| `.clip_id` | `ClipId` | Target clip handle. |
| `.params` | `PlayParams` | Playback parameters (bus, gain, pitch, pan, looping, 3D spatialization, fade-in). |

### `PlayParams`

```tess
PlayParams = PlayParams
```

Playback parameters for starting a 2D or 3D voice.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.bus` | `BusId` | Target mixing bus (`BusId.sfx` by default). |
| `.gain` | `F32` | Linear playback gain (`1.0` = unity). |
| `.pitch` | `F32` | Playback speed / pitch multiplier (`1.0` = original pitch). |
| `.pan` | `F32` | Stereo balance in `[-1.0, 1.0]` (`-1` = hard left, `0` = center, `1` = hard right). |
| `.looping` | `Bool` | When `true`, wrap seamlessly back to frame `0` on end-of-clip. |
| `.spatial` | `Bool` | When `true`, compute stereo panning and distance attenuation from `pos` and the 3D listener. |
| `.pos` | `vec 3 F32` | World-space emitter position `[x, y, z]` when `spatial == true`. |
| `.ref_distance` | `F32` | Reference distance at which 3D gain equals `1.0`. |
| `.max_distance` | `F32` | Maximum distance beyond which linear attenuation reaches `0.0` (and other curves clamp). |
| `.rolloff` | `F32` | Distance rolloff factor for `.inverse` and `.exponential` curves. |
| `.attenuation` | `AttenuationModel` | Distance attenuation curve when `spatial == true`. |
| `.fade_in_sec` | `F32` | Optional linear fade-in duration in seconds (`0.0` uses a 5 ms click-free ramp). |
| `.priority` | `U8` | Voice priority used when stealing an active slot at full polyphony (higher is kept). |

### `QoaHeader`

```tess
QoaHeader = QoaHeader
```

Parsed metadata from a QOA file header and its first frame header.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.total_samples` | `U32` | Total samples per channel in the file. |
| `.channels` | `U32` | Channel count (`1`..`qoa_max_channels`). |
| `.sample_rate` | `U32` | Sample rate in Hz. |
| `.full_frame_bytes` | `U32` | Byte size of a full 5120-sample QOA frame (used for O(1) seeking). |

### `QoaStream`

```tess
QoaStream = newtype struct { .frame_byte_off: USize = 8, .frame_start_sample: U32 = 0, .frame_samples: U32 = 0, .frame_bytes: USize = 0, .slice_idx: USize = 0, .buf_frames: USize = 0, .buf_start_sample: U32 = 0, .channels: U32 = 0, .total_samples: U32 = 0, .full_frame_bytes: USize = 0, .lms: array 2 struct { .history: array 4 I32 = array 4 I32 [0, 0, 0, 0], .weights: array 4 I32 = array 4 I32 [0, 0, 0, 0] } = array 2 struct { .history: array 4 I32 = array 4 I32 [0, 0, 0, 0], .weights: array 4 I32 = array 4 I32 [0, 0, 0, 0] } [struct { .history: array 4 I32 = array 4 I32 [0, 0, 0, 0], .weights: array 4 I32 = array 4 I32 [0, 0, 0, 0] } { .history: array 4 I32 [0, 0, 0, 0], .weights: array 4 I32 [0, 0, 0, 0] }, struct { .history: array 4 I32 = array 4 I32 [0, 0, 0, 0], .weights: array 4 I32 = array 4 I32 [0, 0, 0, 0] } { .history: array 4 I32 [0, 0, 0, 0], .weights: array 4 I32 [0, 0, 0, 0] }], .pcm_buf: array 40 F32 = /op/repeat (array 40 F32) (array 1 F32 [/op/convert F32 0.0]) 40, .frame_loaded: Bool = false }
```

Zero-allocation streaming QOA decoder state kept per active streaming voice.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.frame_byte_off` | `USize` | Byte offset of the current frame in the immutable QOA bitstream (`8` = first frame). |
| `.frame_start_sample` | `U32` | Sample index of the start of the currently loaded frame. |
| `.frame_samples` | `U32` | Number of samples per channel in the currently loaded frame. |
| `.frame_bytes` | `USize` | Byte size of the currently loaded frame. |
| `.slice_idx` | `USize` | Next slice index to decode within the current frame (`0..256`). |
| `.buf_frames` | `USize` | Number of valid stereo/mono frames currently cached in `pcm_buf`. |
| `.buf_start_sample` | `U32` | Start sample index (within the stream) of `pcm_buf[0]`. |
| `.channels` | `U32` | Channel count of the active stream (`1` or `2` emitted into `pcm_buf`). |
| `.total_samples` | `U32` | Total samples per channel in the file. |
| `.full_frame_bytes` | `USize` | Byte size of a full 5120-sample frame (for O(1) seeking). |
| `.lms` | `array 2 struct { .history: array 4 I32 = array 4 I32 [0, 0, 0, 0], .weights: array 4 I32 = array 4 I32 [0, 0, 0, 0] }` | Active per-channel LMS states for the currently loaded frame (supports mono/stereo directly). |
| `.pcm_buf` | `array 40 F32` | Decoded 20-frame interleaved F32 slice cache (`20 * 2 = 40` floats). |
| `.frame_loaded` | `Bool` | `true` after `frame_byte_off` has been initialized with a valid frame header. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun hdr: QoaHeader -> QoaStream` | Reset streaming state to frame `0` for a validated `QoaHeader`. |
| `seek` | `fun $Rs: Region, self: ptr Rs QoaStream, $Rb: Region, bytes: str Rb, sample_index: U32 -> Bool with [/mem/Read Rs, /mem/Write Rs, /mem/Read Rb]` | Seek to `sample_index` in O(1) using fixed full-frame byte offsets. |
| `loadFrame` | `fun $Rs: Region, self: ptr Rs QoaStream, $Rb: Region, bytes: str Rb -> Bool with [/mem/Read Rs, /mem/Write Rs, /mem/Read Rb]` | Load frame header and initial LMS states at `self.frame_byte_off`. |
| `decodeNextSlice` | `fun $Rs: Region, self: ptr Rs QoaStream, $Rb: Region, bytes: str Rb -> Bool with [/mem/Read Rs, /mem/Write Rs, /mem/Read Rb]` | Decode the next 20-sample slice of the current frame into `self.pcm_buf`. |
| `sampleAt` | `fun $Rs: Region, self: ptr Rs QoaStream, $Rb: Region, bytes: str Rb, sample_index: U32 -> array 2 F32 with [/mem/Read Rs, /mem/Write Rs, /mem/Read Rb]` | Fetch one normalized stereo `[l, r]` sample pair at `sample_index` from immutable QOA `bytes`. |

### `VoiceId`

```tess
VoiceId = newtype U32
```

Generational 32-bit handle identifying a playing mixer voice (`0` is invalid).

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `invalid` | `VoiceId` | Sentinel invalid voice identifier (`0`). |
| `make` | `fun slot: U32, generation: U32 -> VoiceId` | Pack a zero-based `slot` and 16-bit `generation` into a valid `VoiceId`. |
| `raw` | `fun self: VoiceId -> U32` | Return the raw 32-bit integer value. |
| `isValid` | `fun self: VoiceId -> Bool` | Return `true` when this handle is non-zero. |
| `slot` | `fun self: VoiceId -> USize` | Return the zero-based voice slot index (undefined for `invalid`). |
| `generation` | `fun self: VoiceId -> U32` | Return the 16-bit generation tag. |

## Constants

### `bus_master`

```tess
bus_master : U8
```

Built-in Master output bus identifier (`0`).

### `bus_music`

```tess
bus_music : U8
```

Built-in music bus identifier (`2`, routed to Master).

### `bus_sfx`

```tess
bus_sfx : U8
```

Built-in sound effects bus identifier (`1`, routed to Master).

### `bus_ui`

```tess
bus_ui : U8
```

Built-in user interface audio bus identifier (`3`, routed to Master).

### `codec_ogg`

```tess
codec_ogg : Module
```

Pure-Tess Ogg Vorbis I decoder submodule.

### `codec_qoa`

```tess
codec_qoa : Module
```

Pure-Tess QOA streaming decoder and encoder submodule.

### `codec_wav`

```tess
codec_wav : Module
```

Pure-Tess RIFF/WAVE decoder and PCM16 encoder submodule.

### `contract`

```tess
contract : Module
```

Compiler-lowered `GroutAudio` boundary effect and handlers submodule.

### `engine`

```tess
engine : Module
```

Host-side `AudioEngine R` with deferred epoch retirement submodule.

### `max_buses`

```tess
max_buses : USize
```

Maximum number of mixing buses in an `AudioMixer`.

### `max_clips`

```tess
max_clips : USize
```

Maximum number of concurrently registered audio clips in an `AudioEngine`.

### `max_voices`

```tess
max_voices : USize
```

Maximum number of concurrently active mixing voices in an `AudioMixer`.

### `miniaudio_ffi`

```tess
miniaudio_ffi : Module
```

Raw C FFI bindings to vendored device-only `miniaudio` shim submodule.

### `mixer`

```tess
mixer : Module
```

Deterministic zero-allocation stereo mixer and DSP submodule.

### `module_version`

```tess
module_version : U32
```

Version tag of the `/grout/audio` module contract.

### `native_backend`

```tess
native_backend : Module
```

Multi-threaded native `miniaudio` playback device backend submodule.

### `ring`

```tess
ring : Module
```

Lock-free SPSC command ring buffer submodule.

### `types`

```tess
types : Module
```

Portable value types, generational handles, and spatialization structs submodule.

## Functions

### `decodeOgg`

```tess
decodeOgg : fun R: Region, $Rb: Region, bytes: str Rb -> DecodedPcm R
    with [/ctrl/Err, /mem/Read R, /mem/Read Rb, /mem/Write R, Alloc R]
```

Decode an Ogg Vorbis I (`.ogg`) byte slice into normalized interleaved `F32` PCM (`1` or `2` channels).

### `decodeQoa`

```tess
decodeQoa : fun R: Region, $Rb: Region, bytes: str Rb -> DecodedPcm R
    with [/ctrl/Err, /mem/Read R, /mem/Read Rb, /mem/Write R, Alloc R]
```

Decode an entire QOA bitstream upfront into normalized interleaved `F32` PCM (`1` or `2` channels).

### `decodeWav`

```tess
decodeWav : fun R: Region, $Rb: Region, bytes: str Rb -> DecodedPcm R
    with [/ctrl/Err, /mem/Read R, /mem/Read Rb, /mem/Write R, Alloc R]
```

Decode a RIFF/WAVE byte slice into normalized interleaved `F32` PCM (`1` or `2` channels).

### `encodeQoa`

```tess
encodeQoa : fun
    R: Region
    $Rs: Region
    samples: ptr Rs slice F32
    sample_rate: U32
    channels: U32
-> ArrayList R U8
    with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, Alloc R]
```

Encode interleaved `F32` PCM (`1` or `2` channels) into a compliant QOA v1 byte buffer.

### `encodeWavPcm16`

```tess
encodeWavPcm16 : fun
    R: Region
    $Rs: Region
    samples: ptr Rs slice F32
    sample_rate: U32
    channels: U32
-> ArrayList R U8
    with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, Alloc R]
```

Encode interleaved `F32` PCM (`[-1.0, 1.0]`) into a standard 16-bit PCM RIFF/WAVE byte buffer.

### `loadAssetClip`

```tess
loadAssetClip : fun $Rm: Region, view: AssetBytes Rm -> ClipId
    with [/mem/Read Rm, GroutAudio]
```

Auto-detect WAV (`RIFF`), QOA (`qoaf`), or Ogg Vorbis (`OggS`) from an `AssetBytes` view via `GroutAudio`.

### `loadOgg`

```tess
loadOgg : fun $R: Region, bytes: str R -> ClipId with [/mem/Read R, GroutAudio]
```

Decode an Ogg Vorbis I byte slice via `GroutAudio`.

### `loadQoa`

```tess
loadQoa : fun $R: Region, bytes: str R -> ClipId with [/mem/Read R, GroutAudio]
```

Load a streaming QOA byte slice via `GroutAudio`.

### `loadWav`

```tess
loadWav : fun $R: Region, bytes: str R -> ClipId with [/mem/Read R, GroutAudio]
```

Decode a WAV byte slice via `GroutAudio`.

### `parseQoaHeader`

```tess
parseQoaHeader : fun $R: Region, bytes: str R -> QoaHeader
    with [/ctrl/Err, /mem/Read R]
```

Validate a QOA byte slice and return its header metadata without decoding samples.

### `playClip`

```tess
playClip : fun clip: ClipId, gain: F32 = 1.0 -> VoiceId with [GroutAudio]
```

Start playing a 2D sound effect clip on `BusId.sfx` at unity gain via `GroutAudio`.

### `playWithParams`

```tess
playWithParams : fun
    clip: ClipId
    params: PlayParams = PlayParams { .bus: /op/convert BusId 1, .gain: 1.0, .pitch: 1.0, .pan: 0.0, .looping: false, .spatial: false, .pos: vec 3 F32 [0.0, 0.0, 0.0], .ref_distance: 1.0, .max_distance: 64.0, .rolloff: 1.0, .attenuation: .inverse, .fade_in_sec: 0.0, .priority: 128 }
-> VoiceId
    with [GroutAudio]
```

Start playing a clip with a structured `PlayParams` configuration via `GroutAudio`.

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
        /mem/Read Rm
        /mem/Write Re
        /mem/Write Rm
        Alloc Rm
        ...Rest
    ]
```

Discharge `GroutAudio` directly against a freestanding `AudioEngine Rm` (zero `/host/Interop`).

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
        /mem/Read Rm
        /mem/Write Re
        /mem/Write Rm
        Alloc Rm
        ...Rest
    ]
```

Discharge `GroutAudio` against a live multi-threaded native `AudioEngine Rm` using hardware atomics.

### `setListener`

```tess
setListener : fun l: Listener3D -> () with [GroutAudio]
```

Update the 3D audio listener from a `Listener3D` struct via `GroutAudio`.


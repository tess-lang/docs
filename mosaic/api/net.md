# Module `/mosaic/net`

Mosaic Layer 3 networking facade (`/mosaic/net`) built directly on Layer 2 `/grout/net`.

Re-exports portable networking handles, delivery modes, `NetPolicy`, reliable/unreliable UDP
game channels, and the `"grout.net"` boundary effect, and provides `MosaicNet` — an RAII
desktop wrapper owning a heap-pinned `NetEngine 'C` ready for `WasmHost.setNetEngine`.

| Item | Kind | Summary |
| --- | --- | --- |
| [`ByteReader`](#bytereader) | Type |  |
| [`ByteWriter`](#bytewriter) | Type |  |
| [`ChannelConfig`](#channelconfig) | Type |  |
| [`ChannelMessage`](#channelmessage) | Type |  |
| [`DeliveryMode`](#deliverymode) | Type |  |
| [`GroutNet`](#groutnet) | Effect |  |
| [`HttpPollStatus`](#httppollstatus) | Type |  |
| [`HttpReqId`](#httpreqid) | Type |  |
| [`InputEntry`](#inputentry) | Type |  |
| [`InputRing`](#inputring) | Type |  |
| [`MosaicNet`](#mosaicnet) | Type | Scoped Layer 3 native networking runtime owning a heap-pinned `NetEngine 'C`. |
| [`NetEngine`](#netengine) | Type |  |
| [`NetPolicy`](#netpolicy) | Type |  |
| [`NetServer`](#netserver) | Type |  |
| [`NetTick`](#nettick) | Type |  |
| [`NetTransportKind`](#nettransportkind) | Type |  |
| [`PeerEvent`](#peerevent) | Type |  |
| [`PeerEventKind`](#peereventkind) | Type |  |
| [`PeerId`](#peerid) | Type |  |
| [`PeerSession`](#peersession) | Type |  |
| [`PeerState`](#peerstate) | Type |  |
| [`PeerStats`](#peerstats) | Type |  |
| [`ServerConfig`](#serverconfig) | Type |  |
| [`ServerEvent`](#serverevent) | Type |  |
| [`ServerId`](#serverid) | Type |  |
| [`SnapshotClock`](#snapshotclock) | Type |  |
| [`UdpChannelPeer`](#udpchannelpeer) | Type |  |
| [`UdpChannelServer`](#udpchannelserver) | Type |  |
| [`WsId`](#wsid) | Type |  |
| [`WsState`](#wsstate) | Type |  |
| [`channel_reliable_control`](#channel_reliable_control) | Constant |  |
| [`channel_unreliable_input`](#channel_unreliable_input) | Constant |  |
| [`channel_unreliable_state`](#channel_unreliable_state) | Constant |  |
| [`hostMatchesPattern`](#hostmatchespattern) | Function |  |
| [`httpGet`](#httpget) | Function |  |
| [`httpPost`](#httppost) | Function |  |
| [`lerpAngle`](#lerpangle) | Function |  |
| [`runWithNetEngine`](#runwithnetengine) | Function |  |
| [`sendChannel`](#sendchannel) | Function |  |
| [`seqGreaterThan`](#seqgreaterthan) | Function |  |
| [`serverBroadcast`](#serverbroadcast) | Function |  |
| [`serverSend`](#serversend) | Function |  |

## Effects

### `GroutNet`

```tess
GroutNet = effect
```

**Operations**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `httpRequest` | `fun U32, $R: Region, str R, $R1: Region, str R1, $R2: Region, str R2 -> HttpReqId with [/mem/Read R1, /mem/Read R, /mem/Read R2]` |  |
| `httpPoll` | `fun HttpReqId -> I32` |  |
| `httpStatus` | `fun HttpReqId -> U32` |  |
| `httpBodyLen` | `fun HttpReqId -> U32` |  |
| `httpReadBody` | `fun HttpReqId, U32, $R: Region, str R -> U32 with [/mem/Write R]` |  |
| `httpClose` | `fun HttpReqId -> ()` |  |
| `wsConnect` | `fun $R: Region, str R -> WsId with [/mem/Read R]` |  |
| `wsState` | `fun WsId -> U32` |  |
| `wsSendText` | `fun WsId, $R: Region, str R -> Bool with [/mem/Read R]` |  |
| `wsSendBinary` | `fun WsId, $R: Region, str R -> Bool with [/mem/Read R]` |  |
| `wsPeekLen` | `fun WsId -> I32` |  |
| `wsPeekIsText` | `fun WsId -> Bool` |  |
| `wsPop` | `fun WsId, $R: Region, str R -> U32 with [/mem/Write R]` |  |
| `wsClose` | `fun WsId, U32, $R: Region, str R -> () with [/mem/Read R]` |  |
| `udpConnect` | `fun $R: Region, str R, U32 -> PeerId with [/mem/Read R]` |  |
| `udpState` | `fun PeerId -> U32` |  |
| `udpSend` | `fun PeerId, U32, U32, $R: Region, str R -> Bool with [/mem/Read R]` |  |
| `udpPeekLen` | `fun PeerId -> I32` |  |
| `udpPeekChannel` | `fun PeerId -> U32` |  |
| `udpPop` | `fun PeerId, $R: Region, str R -> U32 with [/mem/Write R]` |  |
| `udpRttMs` | `fun PeerId -> U32` |  |
| `udpLossPermille` | `fun PeerId -> U32` |  |
| `udpClose` | `fun PeerId -> ()` |  |
| `udpListen` | `fun $R: Region, str R, U32 -> ServerId with [/mem/Read R]` |  |
| `udpServerLocalPort` | `fun ServerId -> U32` |  |
| `udpServerPeerCount` | `fun ServerId -> U32` |  |
| `udpServerPollEvent` | `fun ServerId -> U64` |  |
| `udpServerSend` | `fun ServerId, PeerId, U32, U32, $R: Region, str R -> Bool with [/mem/Read R]` |  |
| `udpServerBroadcast` | `fun ServerId, PeerId, U32, U32, $R: Region, str R -> U32 with [/mem/Read R]` |  |
| `udpServerPeekLen` | `fun ServerId -> I32` |  |
| `udpServerPeekPeer` | `fun ServerId -> PeerId` |  |
| `udpServerPeekChannel` | `fun ServerId -> U32` |  |
| `udpServerPop` | `fun ServerId, $R: Region, str R -> U32 with [/mem/Write R]` |  |
| `udpServerDisconnect` | `fun ServerId, PeerId -> Bool` |  |
| `udpServerClose` | `fun ServerId -> ()` |  |

## Types

### `ByteReader`

```tess
ByteReader : fun R: Region -> Type
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.src` | `str @0.0` |  |
| `.pos` | `USize` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun src: str @1.0 -> @1.1` |  |
| `remaining` | `fun $Rs: Region, self: ptr Rs @1.1 -> USize with [/mem/Read Rs]` |  |
| `isEof` | `fun $Rs: Region, self: ptr Rs @1.1 -> Bool with [/mem/Read Rs]` |  |
| `readU8` | `fun $Rs: Region, self: ptr Rs @1.1 -> U8 with [/ctrl/Err, /mem/Read Rs, /mem/Write Rs, /mem/Read @1.0]` |  |
| `readU16` | `fun $Rs: Region, self: ptr Rs @1.1 -> U16 with [/ctrl/Err, /mem/Read Rs, /mem/Write Rs, /mem/Read @1.0]` |  |
| `readU32` | `fun $Rs: Region, self: ptr Rs @1.1 -> U32 with [/ctrl/Err, /mem/Read Rs, /mem/Write Rs, /mem/Read @1.0]` |  |
| `readU64` | `fun $Rs: Region, self: ptr Rs @1.1 -> U64 with [/ctrl/Err, /mem/Read Rs, /mem/Write Rs, /mem/Read @1.0]` |  |
| `readI32` | `fun $Rs: Region, self: ptr Rs @1.1 -> I32 with [/ctrl/Err, /mem/Read Rs, /mem/Write Rs, /mem/Read @1.0]` |  |
| `readF32` | `fun $Rs: Region, self: ptr Rs @1.1 -> F32 with [/ctrl/Err, /mem/Read Rs, /mem/Write Rs, /mem/Read @1.0]` |  |
| `readVec3` | `fun $Rs: Region, self: ptr Rs @1.1 -> vec 3 F32 with [/ctrl/Err, /mem/Read Rs, /mem/Write Rs, /mem/Read @1.0]` |  |
| `readRaw` | `fun $Rs: Region, self: ptr Rs @1.1, n: USize -> str @1.0 with [/ctrl/Err, /mem/Read Rs, /mem/Write Rs]` |  |
| `readBytes` | `fun $Rs: Region, self: ptr Rs @1.1, max_len: USize = 65535 -> str @1.0 with [/ctrl/Err, /mem/Read Rs, /mem/Write Rs, /mem/Read @1.0]` |  |

### `ByteWriter`

```tess
ByteWriter : fun R: Region -> Type
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.buf` | `ArrayList @0.0 U8` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun -> @1.1` |  |
| `deinit` | `fun $Rs: Region, self: ptr Rs @2.1 -> () with [/mem/Read Rs, /mem/Write Rs, Alloc @2.0]` |  |
| `clear` | `fun $Rs: Region, self: ptr Rs @2.1 -> () with [/mem/Read Rs, /mem/Write Rs]` |  |
| `len` | `fun $Rs: Region, self: ptr Rs @2.1 -> USize with [/mem/Read Rs]` |  |
| `data` | `fun $Rs: Region, self: ptr Rs @1.1 -> str @1.0 with [/mem/Read Rs]` |  |
| `writeU8` | `fun $Rs: Region, self: ptr Rs @1.1, v: U8 -> () with [/ctrl/Err, /mem/Read Rs, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `writeU16` | `fun $Rs: Region, self: ptr Rs @1.1, v: U16 -> () with [/ctrl/Err, /mem/Read Rs, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `writeU32` | `fun $Rs: Region, self: ptr Rs @1.1, v: U32 -> () with [/ctrl/Err, /mem/Read Rs, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `writeU64` | `fun $Rs: Region, self: ptr Rs @1.1, v: U64 -> () with [/ctrl/Err, /mem/Read Rs, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `writeI32` | `fun $Rs: Region, self: ptr Rs @1.1, v: I32 -> () with [/ctrl/Err, /mem/Read Rs, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `writeF32` | `fun $Rs: Region, self: ptr Rs @1.1, v: F32 -> () with [/ctrl/Err, /mem/Read Rs, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `writeVec3` | `fun $Rs: Region, self: ptr Rs @1.1, v: vec 3 F32 -> () with [/ctrl/Err, /mem/Read Rs, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `writeRaw` | `fun $Rs: Region, self: ptr Rs @1.1, $Rd: Region, data: str Rd -> () with [/ctrl/Err, /mem/Read Rs, /mem/Read Rd, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `writeBytes` | `fun $Rs: Region, self: ptr Rs @1.1, $Rd: Region, data: str Rd -> () with [/ctrl/Err, /mem/Read Rs, /mem/Read Rd, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `writeStrBounded` | `fun $Rs: Region, self: ptr Rs @1.1, $Rd: Region, s: str Rd, max_bytes: USize -> () with [/ctrl/Err, /mem/Read Rs, /mem/Read Rd, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |

### `ChannelConfig`

```tess
ChannelConfig = ChannelConfig
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.mtu` | `U16` |  |
| `.heartbeat_ms` | `U64` |  |
| `.idle_timeout_ms` | `U64` |  |
| `.max_pending_reliable` | `USize` |  |
| `.max_reassembly_bytes` | `USize` |  |
| `.rate_bytes_per_sec` | `U32` |  |
| `.burst_bytes` | `U32` |  |
| `.cookie_secret` | `U64` |  |

### `ChannelMessage`

```tess
ChannelMessage : fun R: Region -> Type
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.peer` | `PeerId` |  |
| `.channel` | `U8` |  |
| `.mode` | `DeliveryMode` |  |
| `.payload` | `ArrayList @0.0 U8` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $Rs: Region, self: ptr Rs @2.1 -> () with [/mem/Read Rs, /mem/Write Rs, Alloc @2.0]` |  |
| `data` | `fun $Rs: Region, self: ptr Rs @1.1 -> str @1.0 with [/mem/Read Rs]` |  |

### `DeliveryMode`

```tess
DeliveryMode = newtype enum { .unreliable, .unreliable_sequenced, .reliable_ordered, .reliable_unordered }
```

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.unreliable` |  |  |
| `.unreliable_sequenced` |  |  |
| `.reliable_ordered` |  |  |
| `.reliable_unordered` |  |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `toU8` | `fun self: @1.0 -> U8` |  |
| `fromU8` | `fun v: U8 -> @1.0` |  |

### `HttpPollStatus`

```tess
HttpPollStatus = newtype enum { .pending, .done, .failed, .denied }
```

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.pending` |  |  |
| `.done` |  |  |
| `.failed` |  |  |
| `.denied` |  |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `toI32` | `fun self: @1.0 -> I32` |  |
| `fromI32` | `fun code: I32 -> @1.0` |  |

### `HttpReqId`

```tess
HttpReqId = newtype U32
```

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `invalid` | `/op/convert @0.0 0` |  |
| `isValid` | `fun self: @1.0 -> Bool` |  |
| `raw` | `fun self: @1.0 -> U32` |  |

### `InputEntry`

```tess
InputEntry : fun T: Type -> Type
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.seq` | `U32` |  |
| `.input` | `@0.0` |  |

### `InputRing`

```tess
InputRing : fun R: Region, T: Type -> Type
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.entries` | `ArrayList @0.0 struct { .seq: U32 = 0, .input: @0.1 }` |  |
| `.max_entries` | `USize` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun max_entries: USize = 128 -> @1.2` |  |
| `deinit` | `fun $Rs: Region, self: ptr Rs @2.2 -> () with [/mem/Read Rs, /mem/Write Rs, Alloc @2.0]` |  |
| `clear` | `fun $Rs: Region, self: ptr Rs @2.2 -> () with [/mem/Read Rs, /mem/Write Rs]` |  |
| `len` | `fun $Rs: Region, self: ptr Rs @2.2 -> USize with [/mem/Read Rs]` |  |
| `push` | `fun $Rs: Region, self: ptr Rs @1.2, seq: U32, input: @1.1 -> () with [/ctrl/Err, /mem/Read Rs, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `ackThrough` | `fun $Rs: Region, self: ptr Rs @1.2, ack_seq: U32 -> USize with [/mem/Read Rs, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0]` |  |
| `items` | `fun $Rs: Region, self: ptr Rs @1.2 -> ptr @1.0 slice struct { .seq: U32 = 0, .input: @1.1 } with [/mem/Read Rs]` |  |

### `MosaicNet`

```tess
MosaicNet = newtype struct { .engine_box: opt ptr 'C slice (NetEngine 'C) = null }
```

Scoped Layer 3 native networking runtime owning a heap-pinned `NetEngine 'C`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.engine_box` | `opt ptr 'C slice (NetEngine 'C)` | Heap-pinned `NetEngine 'C` (`1`-element slice so host callback pointers remain stable). |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun policy: NetPolicy 'C, channel_cfg: ChannelConfig -> MosaicNet with [/ctrl/Err, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Create a `MosaicNet` runtime enforcing `policy` and UDP `channel_cfg`. |
| `initDenyAll` | `fun -> MosaicNet with [/ctrl/Err, Alloc 'C, /mem/Read 'C, /mem/Write 'C]` | Create a strict deny-all `MosaicNet` instance suitable for offline/sandboxed hosts. |
| `deinit` | `fun $R: Region, self: ptr R MosaicNet -> () with [/mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C, Net 'C]` | Close all open HTTP/WebSocket/UDP sessions and release engine memory. |
| `enginePtr` | `fun $R: Region, self: ptr R MosaicNet -> ptr 'C (NetEngine 'C) with [/ctrl/Err, /mem/Read R]` | Borrow a stable pointer to the underlying `NetEngine 'C` (for `WasmHost.setNetEngine`). |
| `tick` | `fun $R: Region, self: ptr R MosaicNet, now_ms: U64 -> () with [/mem/Read R, Alloc 'C, /mem/Read 'C, /mem/Write 'C, Net 'C]` | Advance UDP game channel timers and receive queues at `now_ms`. |
| `run` | `fun $R: Region, self: ptr R MosaicNet, $Out: Type, $Rest: Row, body: (fun -> Out with [GroutNet, ...Rest]) -> Out with [/host/Interop, /ctrl/Err, /mem/Read R, Alloc 'C, /mem/Read 'C, /mem/Write 'C, WallClock, FsRead 'C, Dns, Random, Net 'C, ...Rest]` | Discharge `GroutNet` operations directly against this `MosaicNet` engine. |

### `NetEngine`

```tess
NetEngine : fun R: Region -> Type
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.policy` | `NetPolicy @0.0` |  |
| `.http_client` | `Client @0.0` |  |
| `.channel_cfg` | `ChannelConfig` |  |
| `.http_slots` | `ArrayList @0.0 struct { .active: Bool = false, .id: HttpReqId = /op/convert HttpReqId 0, .poll_status: HttpPollStatus = .pending, .http_status: U32 = 0, .body: ArrayList @0.0 U8 = ArrayList @0.0 U8 { .data: null, .count: 0, .capacity: 0 } }` |  |
| `.ws_slots` | `ArrayList @0.0 struct { .active: Bool = false, .id: WsId = /op/convert WsId 0, .state: WsState = .closed, .conn: opt (WebSocket @0.0) = null, .inbox: ArrayList @0.0 struct { .is_text: Bool = false, .data: ArrayList @0.0 U8 = ArrayList @0.0 U8 { .data: null, .count: 0, .capacity: 0 } } = ArrayList @0.0 struct { .is_text: Bool = false, .data: ArrayList @0.0 U8 = ArrayList @0.0 U8 { .data: null, .count: 0, .capacity: 0 } } { .data: null, .count: 0, .capacity: 0 } }` |  |
| `.udp_slots` | `ArrayList @0.0 struct { .active: Bool = false, .id: PeerId = /op/convert PeerId 0, .peer: opt (UdpChannelPeer @0.0) = null, .inbox: ArrayList @0.0 (ChannelMessage @0.0) = ArrayList @0.0 (ChannelMessage @0.0) { .data: null, .count: 0, .capacity: 0 } }` |  |
| `.udp_server_slots` | `ArrayList @0.0 struct { .active: Bool = false, .id: ServerId = /op/convert ServerId 0, .server: opt (UdpChannelServer @0.0) = null, .events: ArrayList @0.0 PeerEvent = ArrayList @0.0 PeerEvent { .data: null, .count: 0, .capacity: 0 }, .inbox: ArrayList @0.0 (ChannelMessage @0.0) = ArrayList @0.0 (ChannelMessage @0.0) { .data: null, .count: 0, .capacity: 0 } }` |  |
| `.last_now_ms` | `U64` |  |
| `.next_http_id` | `U32` |  |
| `.next_ws_id` | `U32` |  |
| `.next_peer_id` | `U32` |  |
| `.next_server_id` | `U32` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun policy: NetPolicy @2.0, channel_cfg: ChannelConfig = ChannelConfig { .mtu: 1200, .heartbeat_ms: 1000, .idle_timeout_ms: 10000, .max_pending_reliable: 256, .max_reassembly_bytes: 65536, .rate_bytes_per_sec: 262144, .burst_bytes: 16384, .cookie_secret: 6072351289722949204 } -> @2.1` |  |
| `deinit` | `fun $Rs: Region, self: ptr Rs @2.1 -> () with [/mem/Read Rs, /mem/Write Rs, /mem/Read @2.0, /mem/Write @2.0, Alloc @2.0, Net @2.0]` |  |
| `httpRequest` | `fun $Rs: Region, self: ptr Rs @1.1, method: U32, $Ru: Region, url: str Ru, $Rh: Region, headers_kv: str Rh, $Rb: Region, body: str Rb -> HttpReqId with [/host/Interop, /ctrl/Err, /mem/Read Rs, /mem/Read Ru, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0, /mem/Read Rh, /mem/Read Rb, WallClock, FsRead @1.0, Dns, Net @1.0, Random]` |  |
| `httpPoll` | `fun $Rs: Region, self: ptr Rs @1.1, req: HttpReqId -> I32 with [/mem/Read Rs, /mem/Read @1.0]` |  |
| `httpStatus` | `fun $Rs: Region, self: ptr Rs @1.1, req: HttpReqId -> U32 with [/mem/Read Rs, /mem/Read @1.0]` |  |
| `httpBodyLen` | `fun $Rs: Region, self: ptr Rs @1.1, req: HttpReqId -> U32 with [/mem/Read Rs, /mem/Read @1.0]` |  |
| `httpReadBody` | `fun $Rs: Region, self: ptr Rs @1.1, req: HttpReqId, offset: U32, $Rd: Region, dst: str Rd -> U32 with [/mem/Read Rs, /mem/Read @1.0, /mem/Write Rd]` |  |
| `httpClose` | `fun $Rs: Region, self: ptr Rs @1.1, req: HttpReqId -> () with [/mem/Read Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `wsConnect` | `fun $Rs: Region, self: ptr Rs @1.1, $Ru: Region, url: str Ru -> WsId with [/host/Interop, /ctrl/Err, /mem/Read Rs, /mem/Read Ru, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0, WallClock, FsRead @1.0, Dns, Net @1.0, Random]` |  |
| `wsState` | `fun $Rs: Region, self: ptr Rs @1.1, ws_id: WsId -> U32 with [/mem/Read Rs, /mem/Read @1.0]` |  |
| `wsSendText` | `fun $Rs: Region, self: ptr Rs @1.1, ws_id: WsId, $Rt: Region, text: str Rt -> Bool with [/host/Interop, /mem/Read Rs, /mem/Read Rt, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0, Net @1.0, Random]` |  |
| `wsSendBinary` | `fun $Rs: Region, self: ptr Rs @1.1, ws_id: WsId, $Rd: Region, data: str Rd -> Bool with [/host/Interop, /mem/Read Rs, /mem/Read Rd, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0, Net @1.0, Random]` |  |
| `wsPeekLen` | `fun $Rs: Region, self: ptr Rs @1.1, ws_id: WsId -> I32 with [/mem/Read Rs, /mem/Read @1.0]` |  |
| `wsPeekIsText` | `fun $Rs: Region, self: ptr Rs @1.1, ws_id: WsId -> Bool with [/mem/Read Rs, /mem/Read @1.0]` |  |
| `wsPop` | `fun $Rs: Region, self: ptr Rs @1.1, ws_id: WsId, $Rd: Region, dst: str Rd -> U32 with [/mem/Read Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0, /mem/Write Rd]` |  |
| `wsClose` | `fun $Rs: Region, self: ptr Rs @1.1, ws_id: WsId, code: U32, $Rr: Region, reason: str Rr -> () with [/host/Interop, /mem/Read Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0, /mem/Read Rr, Net @1.0, Random]` |  |
| `udpConnect` | `fun $Rs: Region, self: ptr Rs @1.1, $Rh: Region, host: str Rh, port: U32, now_ms: U64 = 0 -> PeerId with [/ctrl/Err, /mem/Read Rs, /mem/Read Rh, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0, Dns, Net @1.0]` |  |
| `tick` | `fun $Rs: Region, self: ptr Rs @2.1, now_ms: U64 -> () with [/mem/Read Rs, /mem/Write Rs, /mem/Read @2.0, /mem/Write @2.0, Alloc @2.0, Net @2.0]` |  |
| `udpState` | `fun $Rs: Region, self: ptr Rs @1.1, peer_id: PeerId -> U32 with [/mem/Read Rs, /mem/Read @1.0]` |  |
| `udpSend` | `fun $Rs: Region, self: ptr Rs @1.1, peer_id: PeerId, channel: U32, mode: U32, $Rd: Region, data: str Rd, now_ms: U64 = 0 -> Bool with [/mem/Read Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0, /mem/Read Rd, Net @1.0]` |  |
| `udpPeekLen` | `fun $Rs: Region, self: ptr Rs @1.1, peer_id: PeerId -> I32 with [/mem/Read Rs, /mem/Read @1.0]` |  |
| `udpPeekChannel` | `fun $Rs: Region, self: ptr Rs @1.1, peer_id: PeerId -> U32 with [/mem/Read Rs, /mem/Read @1.0]` |  |
| `udpPop` | `fun $Rs: Region, self: ptr Rs @1.1, peer_id: PeerId, $Rd: Region, dst: str Rd -> U32 with [/mem/Read Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0, /mem/Write Rd]` |  |
| `udpRttMs` | `fun $Rs: Region, self: ptr Rs @1.1, peer_id: PeerId -> U32 with [/mem/Read Rs, /mem/Read @1.0]` |  |
| `udpLossPermille` | `fun $Rs: Region, self: ptr Rs @1.1, peer_id: PeerId -> U32 with [/mem/Read Rs, /mem/Read @1.0]` |  |
| `udpClose` | `fun $Rs: Region, self: ptr Rs @1.1, peer_id: PeerId, now_ms: U64 = 0 -> () with [/mem/Read Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0, Net @1.0]` |  |
| `udpListen` | `fun $Rs: Region, self: ptr Rs @1.1, $Rh: Region, bind_host: str Rh, port: U32 -> ServerId with [/ctrl/Err, /mem/Read Rs, /mem/Read Rh, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0, Net @1.0]` |  |
| `udpServerLocalPort` | `fun $Rs: Region, self: ptr Rs @1.1, server_id: ServerId -> U32 with [/mem/Read Rs, /mem/Read @1.0, Net @1.0]` |  |
| `udpServerPeerCount` | `fun $Rs: Region, self: ptr Rs @1.1, server_id: ServerId -> U32 with [/mem/Read Rs, /mem/Read @1.0]` |  |
| `udpServerPollEvent` | `fun $Rs: Region, self: ptr Rs @1.1, server_id: ServerId -> U64 with [/mem/Read Rs, /mem/Read @1.0, /mem/Write @1.0]` |  |
| `udpServerSend` | `fun $Rs: Region, self: ptr Rs @1.1, server_id: ServerId, peer_id: PeerId, channel: U32, mode: U32, $Rd: Region, data: str Rd, now_ms: U64 = 0 -> Bool with [/mem/Read Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0, /mem/Read Rd, Net @1.0]` |  |
| `udpServerBroadcast` | `fun $Rs: Region, self: ptr Rs @1.1, server_id: ServerId, exclude_peer: PeerId, channel: U32, mode: U32, $Rd: Region, data: str Rd, now_ms: U64 = 0 -> U32 with [/mem/Read Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0, /mem/Read Rd, Net @1.0]` |  |
| `udpServerPeekLen` | `fun $Rs: Region, self: ptr Rs @1.1, server_id: ServerId -> I32 with [/mem/Read Rs, /mem/Read @1.0]` |  |
| `udpServerPeekPeer` | `fun $Rs: Region, self: ptr Rs @1.1, server_id: ServerId -> PeerId with [/mem/Read Rs, /mem/Read @1.0]` |  |
| `udpServerPeekChannel` | `fun $Rs: Region, self: ptr Rs @1.1, server_id: ServerId -> U32 with [/mem/Read Rs, /mem/Read @1.0]` |  |
| `udpServerPop` | `fun $Rs: Region, self: ptr Rs @1.1, server_id: ServerId, $Rd: Region, dst: str Rd -> U32 with [/mem/Read Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0, /mem/Write Rd]` |  |
| `udpServerDisconnect` | `fun $Rs: Region, self: ptr Rs @1.1, server_id: ServerId, peer_id: PeerId, now_ms: U64 = 0 -> Bool with [/mem/Read Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0, Net @1.0]` |  |
| `udpServerClose` | `fun $Rs: Region, self: ptr Rs @1.1, server_id: ServerId -> () with [/mem/Read Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0, Net @1.0]` |  |

### `NetPolicy`

```tess
NetPolicy : fun R: Region -> Type
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.allowed_hosts` | `ArrayList @0.0 (ArrayList @0.0 U8)` |  |
| `.allowed_ports` | `ArrayList @0.0 U16` |  |
| `.allow_http` | `Bool` |  |
| `.allow_https` | `Bool` |  |
| `.allow_ws` | `Bool` |  |
| `.allow_wss` | `Bool` |  |
| `.allow_udp` | `Bool` |  |
| `.allow_udp_listen` | `Bool` |  |
| `.allowed_listen_ports` | `ArrayList @0.0 U16` |  |
| `.allow_private_ips` | `Bool` |  |
| `.max_inflight_http` | `U32` |  |
| `.max_open_ws` | `U32` |  |
| `.max_udp_peers` | `U32` |  |
| `.max_udp_servers` | `U32` |  |
| `.max_peers_per_server` | `U32` |  |
| `.max_response_bytes` | `USize` |  |
| `.max_message_bytes` | `USize` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `denyAll` | `fun -> @1.1` |  |
| `init` | `fun -> @1.1` |  |
| `localhostDev` | `fun -> @1.1 with [/ctrl/Err, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `deinit` | `fun $Rs: Region, self: ptr Rs @2.1 -> () with [/mem/Read Rs, /mem/Write Rs, /mem/Read @2.0, /mem/Write @2.0, Alloc @2.0]` |  |
| `allowHost` | `fun $Rs: Region, self: ptr Rs @1.1, $Rp: Region, pattern: str Rp -> () with [/ctrl/Err, /mem/Read Rs, /mem/Read Rp, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `allowPort` | `fun $Rs: Region, self: ptr Rs @1.1, port: U16 -> () with [/ctrl/Err, /mem/Read Rs, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `allowListenPort` | `fun $Rs: Region, self: ptr Rs @1.1, port: U16 -> () with [/ctrl/Err, /mem/Read Rs, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `isHostAllowed` | `fun $Rs: Region, self: ptr Rs @1.1, $Rh: Region, host: str Rh -> Bool with [/mem/Read Rs, /mem/Read Rh, /mem/Read @1.0]` |  |
| `isPortAllowed` | `fun $Rs: Region, self: ptr Rs @1.1, port: U16, default_port: U16 -> Bool with [/mem/Read Rs, /mem/Read @1.0]` |  |
| `checkResolvedIp` | `fun $Rs: Region, self: ptr Rs @1.1, ip: IpAddr -> Bool with [/mem/Read Rs]` |  |
| `checkHttpUrl` | `fun $Rs: Region, self: ptr Rs @1.1, $Ru: Region, url: str Ru -> Bool with [/mem/Read Rs, /mem/Read Ru, /mem/Read @1.0]` |  |
| `checkWsUrl` | `fun $Rs: Region, self: ptr Rs @1.1, $Ru: Region, url: str Ru -> Bool with [/mem/Read Rs, /mem/Read Ru, /mem/Read @1.0]` |  |
| `checkUdpEndpoint` | `fun $Rs: Region, self: ptr Rs @1.1, $Rh: Region, host: str Rh, port: U16 -> Bool with [/mem/Read Rs, /mem/Read Rh, /mem/Read @1.0]` |  |
| `checkUdpListen` | `fun $Rs: Region, self: ptr Rs @1.1, $Rh: Region, bind_host: str Rh, port: U16 -> Bool with [/mem/Read Rs, /mem/Read Rh, /mem/Read @1.0]` |  |

### `NetServer`

```tess
NetServer : fun R: Region -> Type
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.kind` | `NetTransportKind` |  |
| `.udp` | `opt (UdpChannelServer @0.0)` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `bindUdp` | `fun bind_addr: SocketAddr, cfg: ServerConfig = ServerConfig { .max_peers: 32, .channel_cfg: ChannelConfig { .mtu: 1200, .heartbeat_ms: 1000, .idle_timeout_ms: 10000, .max_pending_reliable: 256, .max_reassembly_bytes: 65536, .rate_bytes_per_sec: 262144, .burst_bytes: 16384, .cookie_secret: 6072351289722949204 } } -> @1.1 with [/ctrl/Err, Net @1.0]` |  |
| `bindUdpHostPort` | `fun $Rh: Region, host: str Rh, port: U16, cfg: ServerConfig = ServerConfig { .max_peers: 32, .channel_cfg: ChannelConfig { .mtu: 1200, .heartbeat_ms: 1000, .idle_timeout_ms: 10000, .max_pending_reliable: 256, .max_reassembly_bytes: 65536, .rate_bytes_per_sec: 262144, .burst_bytes: 16384, .cookie_secret: 6072351289722949204 } } -> @1.1 with [/ctrl/Err, /mem/Read Rh, Net @1.0]` |  |
| `deinit` | `fun $Rs: Region, self: ptr Rs @2.1 -> () with [/mem/Read Rs, /mem/Write Rs, /mem/Read @2.0, /mem/Write @2.0, Alloc @2.0, Net @2.0]` |  |
| `localAddr` | `fun $Rs: Region, self: ptr Rs @2.1 -> SocketAddr with [/ctrl/Err, /mem/Read Rs, Net @2.0]` |  |
| `localPort` | `fun $Rs: Region, self: ptr Rs @1.1 -> U16 with [/ctrl/Err, /mem/Read Rs, Net @1.0]` |  |
| `maxPeers` | `fun $Rs: Region, self: ptr Rs @1.1 -> U32 with [/mem/Read Rs]` |  |
| `connectedCount` | `fun $Rs: Region, self: ptr Rs @2.1 -> USize with [/mem/Read Rs, /mem/Read @2.0]` |  |
| `isConnected` | `fun $Rs: Region, self: ptr Rs @2.1, peer_id: PeerId -> Bool with [/mem/Read Rs, /mem/Read @2.0]` |  |
| `peerStats` | `fun $Rs: Region, self: ptr Rs @2.1, peer_id: PeerId -> opt PeerStats with [/mem/Read Rs, /mem/Read @2.0]` |  |
| `peerAddr` | `fun $Rs: Region, self: ptr Rs @2.1, peer_id: PeerId -> opt SocketAddr with [/mem/Read Rs, /mem/Read @2.0]` |  |
| `tick` | `fun $Rs: Region, self: ptr Rs @2.1, now_ms: U64 -> () with [/ctrl/Err, /mem/Read Rs, /mem/Write Rs, /mem/Read @2.0, /mem/Write @2.0, Alloc @2.0, Net @2.0]` |  |
| `pollEvent` | `fun $Rs: Region, self: ptr Rs @2.1 -> opt (ServerEvent @2.0) with [/mem/Read Rs, /mem/Write Rs, /mem/Read @2.0, /mem/Write @2.0]` |  |
| `sendTo` | `fun $Rs: Region, self: ptr Rs @2.1, peer_id: PeerId, channel: U8, mode: DeliveryMode, $Rp: Region, payload: str Rp, now_ms: U64 -> () with [/ctrl/Err, /mem/Read Rs, /mem/Write Rs, /mem/Read @2.0, /mem/Write @2.0, Alloc @2.0, /mem/Read Rp, Net @2.0]` |  |
| `broadcast` | `fun $Rs: Region, self: ptr Rs @2.1, channel: U8, mode: DeliveryMode, $Rp: Region, payload: str Rp, now_ms: U64 -> U32 with [/mem/Read Rs, /mem/Write Rs, /mem/Read @2.0, /mem/Write @2.0, Alloc @2.0, /mem/Read Rp, Net @2.0]` |  |
| `broadcastExcept` | `fun $Rs: Region, self: ptr Rs @2.1, exclude_peer: PeerId, channel: U8, mode: DeliveryMode, $Rp: Region, payload: str Rp, now_ms: U64 -> U32 with [/mem/Read Rs, /mem/Write Rs, /mem/Read @2.0, /mem/Write @2.0, Alloc @2.0, /mem/Read Rp, Net @2.0]` |  |
| `disconnectPeer` | `fun $Rs: Region, self: ptr Rs @2.1, peer_id: PeerId, now_ms: U64 -> Bool with [/mem/Read Rs, /mem/Write Rs, /mem/Read @2.0, /mem/Write @2.0, Alloc @2.0, Net @2.0]` |  |

### `NetTick`

```tess
NetTick = newtype U32
```

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `zero` | `/op/convert @0.0 0` |  |
| `raw` | `fun self: @1.0 -> U32` |  |
| `next` | `fun self: @1.0 -> @1.0` |  |

### `NetTransportKind`

```tess
NetTransportKind = newtype enum { .udp }
```

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.udp` |  |  |

### `PeerEvent`

```tess
PeerEvent = PeerEvent
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.peer` | `PeerId` |  |
| `.kind` | `PeerEventKind` |  |

### `PeerEventKind`

```tess
PeerEventKind = newtype enum { .connected, .disconnected, .timed_out }
```

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.connected` |  |  |
| `.disconnected` |  |  |
| `.timed_out` |  |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `toU32` | `fun self: @1.0 -> U32` |  |
| `fromU32` | `fun v: U32 -> opt @1.0` |  |

### `PeerId`

```tess
PeerId = newtype U32
```

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `invalid` | `/op/convert @0.0 0` |  |
| `isValid` | `fun self: @1.0 -> Bool` |  |
| `raw` | `fun self: @1.0 -> U32` |  |

### `PeerSession`

```tess
PeerSession : fun R: Region -> Type
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.id` | `PeerId` |  |
| `.addr` | `SocketAddr` |  |
| `.state` | `PeerState` |  |
| `.cfg` | `ChannelConfig` |  |
| `.cookie` | `U64` |  |
| `.next_pkt_seq` | `U16` |  |
| `.next_msg_id` | `U16` |  |
| `.next_chan_seq` | `array 16 U16` |  |
| `.has_remote_seq` | `Bool` |  |
| `.remote_seq` | `U16` |  |
| `.remote_ack_bits` | `U32` |  |
| `.last_tx_ms` | `U64` |  |
| `.last_rx_ms` | `U64` |  |
| `.last_hs_ms` | `U64` |  |
| `.tokens` | `U64` |  |
| `.last_token_ms` | `U64` |  |
| `.stats` | `PeerStats` |  |
| `.pending` | `ArrayList @0.0 struct { .active: Bool = false, .seq: U16 = 0, .channel: U8 = 0, .mode: DeliveryMode = .reliable_ordered, .is_frag: Bool = false, .frag_idx: U8 = 0, .sent_ms: U64 = 0, .first_sent_ms: U64 = 0, .retransmits: U32 = 0, .wire: ArrayList @0.0 U8 = ArrayList @0.0 U8 { .data: null, .count: 0, .capacity: 0 } }` |  |
| `.channels` | `ArrayList @0.0 struct { .has_unrel_seq: Bool = false, .last_unrel_seq: U16 = 0, .next_ordered_seq: U16 = 0, .ordered_queue: ArrayList @0.0 struct { .seq: U16 = 0, .payload: ArrayList @0.0 U8 = ArrayList @0.0 U8 { .data: null, .count: 0, .capacity: 0 } } = ArrayList @0.0 struct { .seq: U16 = 0, .payload: ArrayList @0.0 U8 = ArrayList @0.0 U8 { .data: null, .count: 0, .capacity: 0 } } { .data: null, .count: 0, .capacity: 0 } }` |  |
| `.reassembly` | `ArrayList @0.0 struct { .active: Bool = false, .msg_id: U16 = 0, .channel: U8 = 0, .mode: DeliveryMode = .reliable_ordered, .frag_count: U8 = 0, .got_count: U8 = 0, .created_ms: U64 = 0, .frags: ArrayList @0.0 (ArrayList @0.0 U8) = ArrayList @0.0 (ArrayList @0.0 U8) { .data: null, .count: 0, .capacity: 0 }, .present: array 64 Bool = /op/repeat (array 64 Bool) (array 1 Bool [false]) 64 }` |  |
| `.inbox` | `ArrayList @0.0 (ChannelMessage @0.0)` |  |
| `.acked_count` | `U64` |  |
| `.lost_count` | `U64` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun id: PeerId, addr: SocketAddr, cfg: ChannelConfig, now_ms: U64 -> @1.1 with [/ctrl/Err, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0]` |  |
| `deinit` | `fun $Rs: Region, self: ptr Rs @2.1 -> () with [/mem/Read Rs, /mem/Write Rs, /mem/Read @2.0, /mem/Write @2.0, Alloc @2.0]` |  |
| `send` | `fun $Rs: Region, self: ptr Rs @1.1, $Ru: Region, sock: ptr Ru (UdpSocket @1.0), channel: U8, mode: DeliveryMode, $Rp: Region, payload: str Rp, now_ms: U64 -> () with [/ctrl/Err, /mem/Read Rs, /mem/Read Ru, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0, /mem/Read Rp, Net @1.0]` |  |
| `onPacket` | `fun $Rs: Region, self: ptr Rs @1.1, $Ru: Region, sock: ptr Ru (UdpSocket @1.0), $Rp: Region, pkt: str Rp, now_ms: U64 -> () with [/ctrl/Err, /mem/Read Rs, /mem/Read Ru, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0, /mem/Read Rp, Net @1.0]` |  |
| `tick` | `fun $Rs: Region, self: ptr Rs @1.1, $Ru: Region, sock: ptr Ru (UdpSocket @1.0), is_client: Bool, now_ms: U64 -> () with [/mem/Read Rs, /mem/Read Ru, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0, Net @1.0]` |  |
| `pollMessage` | `fun $Rs: Region, self: ptr Rs @1.1 -> opt (ChannelMessage @1.0) with [/mem/Read Rs, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0]` |  |
| `disconnect` | `fun $Rs: Region, self: ptr Rs @1.1, $Ru: Region, sock: ptr Ru (UdpSocket @1.0), now_ms: U64 -> () with [/mem/Read Rs, /mem/Read Ru, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0, Net @1.0]` |  |

### `PeerState`

```tess
PeerState = newtype enum { .disconnected, .connecting, .connected }
```

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.disconnected` |  |  |
| `.connecting` |  |  |
| `.connected` |  |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `toU32` | `fun self: @1.0 -> U32` |  |
| `fromU32` | `fun v: U32 -> @1.0` |  |

### `PeerStats`

```tess
PeerStats = PeerStats
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.rtt_ms` | `U32` |  |
| `.srtt_ms` | `U32` |  |
| `.rttvar_ms` | `U32` |  |
| `.rto_ms` | `U32` |  |
| `.loss_permille` | `U32` |  |
| `.tx_packets` | `U64` |  |
| `.rx_packets` | `U64` |  |
| `.tx_bytes` | `U64` |  |
| `.rx_bytes` | `U64` |  |
| `.retransmits` | `U64` |  |

### `ServerConfig`

```tess
ServerConfig = ServerConfig
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.max_peers` | `U32` |  |
| `.channel_cfg` | `ChannelConfig` |  |

### `ServerEvent`

```tess
ServerEvent : fun R: Region -> Type
```

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.peer_connected` | `PeerId` |  |
| `.peer_disconnected` | `PeerId` |  |
| `.peer_timed_out` | `PeerId` |  |
| `.message` | `ChannelMessage @0.0` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $Rs: Region, self: ptr Rs @2.1 -> () with [/mem/Read Rs, /mem/Write Rs, Alloc @2.0]` |  |

### `ServerId`

```tess
ServerId = newtype U32
```

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `invalid` | `/op/convert @0.0 0` |  |
| `isValid` | `fun self: @1.0 -> Bool` |  |
| `raw` | `fun self: @1.0 -> U32` |  |

### `SnapshotClock`

```tess
SnapshotClock = newtype struct { .sim_hz: U32 = 60, .snapshot_hz: U32 = 20, .interp_delay_ms: U32 = 100 }
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.sim_hz` | `U32` |  |
| `.snapshot_hz` | `U32` |  |
| `.interp_delay_ms` | `U32` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `simDt` | `fun self: @1.0 -> F32` |  |
| `snapshotIntervalTicks` | `fun self: @1.0 -> U32` |  |
| `shouldEmitSnapshot` | `fun self: @1.0, tick: U32 -> Bool` |  |
| `interpDelaySec` | `fun self: @1.0 -> F32` |  |

### `UdpChannelPeer`

```tess
UdpChannelPeer : fun R: Region -> Type
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.sock` | `UdpSocket @0.0` |  |
| `.session` | `PeerSession @0.0` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `connect` | `fun remote: SocketAddr, cfg: ChannelConfig = ChannelConfig { .mtu: 1200, .heartbeat_ms: 1000, .idle_timeout_ms: 10000, .max_pending_reliable: 256, .max_reassembly_bytes: 65536, .rate_bytes_per_sec: 262144, .burst_bytes: 16384, .cookie_secret: 6072351289722949204 }, now_ms: U64 = 0 -> @1.1 with [/ctrl/Err, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0, Net @1.0]` |  |
| `deinit` | `fun $Rs: Region, self: ptr Rs @2.1 -> () with [/mem/Read Rs, /mem/Write Rs, /mem/Read @2.0, /mem/Write @2.0, Alloc @2.0, Net @2.0]` |  |
| `state` | `fun $Rs: Region, self: ptr Rs @2.1 -> PeerState with [/mem/Read Rs]` |  |
| `isConnected` | `fun $Rs: Region, self: ptr Rs @1.1 -> Bool with [/mem/Read Rs]` |  |
| `stats` | `fun $Rs: Region, self: ptr Rs @2.1 -> PeerStats with [/mem/Read Rs]` |  |
| `send` | `fun $Rs: Region, self: ptr Rs @2.1, channel: U8, mode: DeliveryMode, $Rp: Region, payload: str Rp, now_ms: U64 -> () with [/ctrl/Err, /mem/Read Rs, /mem/Write Rs, /mem/Read @2.0, /mem/Write @2.0, Alloc @2.0, /mem/Read Rp, Net @2.0]` |  |
| `tick` | `fun $Rs: Region, self: ptr Rs @2.1, now_ms: U64 -> () with [/ctrl/Err, /mem/Read Rs, /mem/Write Rs, /mem/Read @2.0, /mem/Write @2.0, Alloc @2.0, Net @2.0]` |  |
| `pollMessage` | `fun $Rs: Region, self: ptr Rs @2.1 -> opt (ChannelMessage @2.0) with [/mem/Read Rs, /mem/Write Rs, /mem/Read @2.0, /mem/Write @2.0]` |  |
| `disconnect` | `fun $Rs: Region, self: ptr Rs @2.1, now_ms: U64 -> () with [/mem/Read Rs, /mem/Write Rs, /mem/Read @2.0, /mem/Write @2.0, Alloc @2.0, Net @2.0]` |  |

### `UdpChannelServer`

```tess
UdpChannelServer : fun R: Region -> Type
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.sock` | `UdpSocket @0.0` |  |
| `.cfg` | `ChannelConfig` |  |
| `.max_peers` | `U32` |  |
| `.peers` | `ArrayList @0.0 (PeerSession @0.0)` |  |
| `.events` | `ArrayList @0.0 PeerEvent` |  |
| `.next_peer_id` | `U32` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `bind` | `fun bind_addr: SocketAddr, cfg: ChannelConfig = ChannelConfig { .mtu: 1200, .heartbeat_ms: 1000, .idle_timeout_ms: 10000, .max_pending_reliable: 256, .max_reassembly_bytes: 65536, .rate_bytes_per_sec: 262144, .burst_bytes: 16384, .cookie_secret: 6072351289722949204 }, max_peers: U32 = 32 -> @2.1 with [/ctrl/Err, Net @2.0]` |  |
| `bindWithConfig` | `fun bind_addr: SocketAddr, scfg: ServerConfig = ServerConfig { .max_peers: 32, .channel_cfg: ChannelConfig { .mtu: 1200, .heartbeat_ms: 1000, .idle_timeout_ms: 10000, .max_pending_reliable: 256, .max_reassembly_bytes: 65536, .rate_bytes_per_sec: 262144, .burst_bytes: 16384, .cookie_secret: 6072351289722949204 } } -> @1.1 with [/ctrl/Err, Net @1.0]` |  |
| `localAddr` | `fun $Rs: Region, self: ptr Rs @2.1 -> SocketAddr with [/ctrl/Err, /mem/Read Rs, Net @2.0]` |  |
| `deinit` | `fun $Rs: Region, self: ptr Rs @2.1 -> () with [/mem/Read Rs, /mem/Write Rs, /mem/Read @2.0, /mem/Write @2.0, Alloc @2.0, Net @2.0]` |  |
| `maxPeers` | `fun $Rs: Region, self: ptr Rs @1.1 -> U32 with [/mem/Read Rs]` |  |
| `connectedCount` | `fun $Rs: Region, self: ptr Rs @1.1 -> USize with [/mem/Read Rs, /mem/Read @1.0]` |  |
| `isConnected` | `fun $Rs: Region, self: ptr Rs @1.1, peer_id: PeerId -> Bool with [/mem/Read Rs, /mem/Read @1.0]` |  |
| `peerStats` | `fun $Rs: Region, self: ptr Rs @1.1, peer_id: PeerId -> opt PeerStats with [/mem/Read Rs, /mem/Read @1.0]` |  |
| `peerAddr` | `fun $Rs: Region, self: ptr Rs @1.1, peer_id: PeerId -> opt SocketAddr with [/mem/Read Rs, /mem/Read @1.0]` |  |
| `sendTo` | `fun $Rs: Region, self: ptr Rs @1.1, peer_id: PeerId, channel: U8, mode: DeliveryMode, $Rp: Region, payload: str Rp, now_ms: U64 -> () with [/ctrl/Err, /mem/Read Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0, /mem/Read Rp, Net @1.0]` |  |
| `broadcast` | `fun $Rs: Region, self: ptr Rs @1.1, channel: U8, mode: DeliveryMode, $Rp: Region, payload: str Rp, now_ms: U64 -> U32 with [/mem/Read Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0, /mem/Read Rp, Net @1.0]` |  |
| `broadcastExcept` | `fun $Rs: Region, self: ptr Rs @1.1, exclude_peer: PeerId, channel: U8, mode: DeliveryMode, $Rp: Region, payload: str Rp, now_ms: U64 -> U32 with [/mem/Read Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0, /mem/Read Rp, Net @1.0]` |  |
| `disconnectPeer` | `fun $Rs: Region, self: ptr Rs @1.1, peer_id: PeerId, now_ms: U64 -> Bool with [/mem/Read Rs, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0, Alloc @1.0, Net @1.0]` |  |
| `pollEvent` | `fun $Rs: Region, self: ptr Rs @1.1 -> opt PeerEvent with [/mem/Read Rs, /mem/Write Rs, /mem/Read @1.0, /mem/Write @1.0]` |  |
| `tick` | `fun $Rs: Region, self: ptr Rs @2.1, now_ms: U64 -> () with [/ctrl/Err, /mem/Read Rs, /mem/Write Rs, /mem/Read @2.0, /mem/Write @2.0, Alloc @2.0, Net @2.0]` |  |
| `pollMessage` | `fun $Rs: Region, self: ptr Rs @2.1 -> opt (ChannelMessage @2.0) with [/mem/Read Rs, /mem/Read @2.0, /mem/Write @2.0]` |  |

### `WsId`

```tess
WsId = newtype U32
```

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `invalid` | `/op/convert @0.0 0` |  |
| `isValid` | `fun self: @1.0 -> Bool` |  |
| `raw` | `fun self: @1.0 -> U32` |  |

### `WsState`

```tess
WsState = newtype enum { .connecting, .open, .closing, .closed, .failed }
```

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.connecting` |  |  |
| `.open` |  |  |
| `.closing` |  |  |
| `.closed` |  |  |
| `.failed` |  |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `toU32` | `fun self: @1.0 -> U32` |  |
| `fromU32` | `fun v: U32 -> @1.0` |  |

## Constants

### `channel_reliable_control`

```tess
channel_reliable_control : U8
```

### `channel_unreliable_input`

```tess
channel_unreliable_input : U8
```

### `channel_unreliable_state`

```tess
channel_unreliable_state : U8
```

## Functions

### `hostMatchesPattern`

```tess
hostMatchesPattern : fun
    $Rh: Region
    host: str Rh
    $Rp: Region
    pattern: str Rp
-> Bool
    with [/mem/Read Rh, /mem/Read Rp]
```

### `httpGet`

```tess
httpGet : fun $Ru: Region, url: str Ru -> HttpReqId
    with [/mem/Read Ru, GroutNet]
```

### `httpPost`

```tess
httpPost : fun
    $Ru: Region
    url: str Ru
    $Rh: Region
    headers_kv: str Rh
    $Rb: Region
    body: str Rb
-> HttpReqId
    with [/mem/Read Ru, /mem/Read Rh, /mem/Read Rb, GroutNet]
```

### `lerpAngle`

```tess
lerpAngle : fun a: F32, b: F32, t: F32 -> F32
```

### `runWithNetEngine`

```tess
runWithNetEngine : fun
    $Re: Region
    $Rm: Region
    engine: ptr Re (NetEngine Rm)
    $Out: Type
    $Rest: Row
    body: (fun -> Out with [GroutNet, ...Rest])
-> Out
    with [
        /host/Interop
        /mem/Read Re
        /mem/Write Re
        /mem/Read Rm
        /mem/Write Rm
        Alloc Rm
        WallClock
        Dns
        Random
        Net Rm
        FsRead Rm
        ...Rest
    ]
```

### `sendChannel`

```tess
sendChannel : fun
    peer: PeerId
    channel: U8
    mode: DeliveryMode
    $Rd: Region
    data: str Rd
-> Bool
    with [/mem/Read Rd, GroutNet]
```

### `seqGreaterThan`

```tess
seqGreaterThan : fun a: U32, b: U32 -> Bool
```

### `serverBroadcast`

```tess
serverBroadcast : fun
    server: ServerId
    exclude_peer: PeerId
    channel: U8
    mode: DeliveryMode
    $Rd: Region
    data: str Rd
-> U32
    with [/mem/Read Rd, GroutNet]
```

### `serverSend`

```tess
serverSend : fun
    server: ServerId
    peer: PeerId
    channel: U8
    mode: DeliveryMode
    $Rd: Region
    data: str Rd
-> Bool
    with [/mem/Read Rd, GroutNet]
```


# Module `/grout/net`

Portable Layer 2 networking subsystem (`/grout/net`): capability-sandboxed `"grout.net"`
HTTP/WebSocket/UDP boundary effect, `NetPolicy` SSRF/listen guard, reliable/unreliable UDP
game channels, transport-agnostic `NetServer`, and binary codec/prediction helpers.

| Item | Kind | Summary |
| --- | --- | --- |
| [`ByteReader`](#bytereader) | Type | Bounds-checked little-endian binary packet reader returning `/ctrl/Err` on truncation. |
| [`ByteWriter`](#bytewriter) | Type | Growable little-endian binary packet writer backed by `/mem/ArrayList R U8`. |
| [`ChannelConfig`](#channelconfig) | Type | Configuration for reliable/unreliable UDP channels (`UdpChannelPeer` and `UdpChannelServer`). |
| [`ChannelMessage`](#channelmessage) | Type | Received message popped from a UDP channel peer or server. |
| [`DeliveryMode`](#deliverymode) | Type | Delivery semantics for a message sent over a `/grout/net` UDP channel. |
| [`GroutNet`](#groutnet) | Effect | Compiler-lowered boundary effect (`"grout.net"`) exposing capability-sandboxed asynchronous HTTP/HTTPS, WebSocket, and reliable/unreliable UDP game channels across native Wasmtime and browser WebGPU hosts. |
| [`HttpPollStatus`](#httppollstatus) | Type | Status code returned by `GroutNet.httpPoll`. |
| [`HttpReqId`](#httpreqid) | Type | Generational handle for an in-flight asynchronous HTTP/HTTPS request (`0` is invalid). |
| [`InputEntry`](#inputentry) | Type | Sequenced client input entry stored in an `InputRing` for prediction reconciliation. |
| [`InputRing`](#inputring) | Type | Bounded history ring of unacknowledged client inputs for server-authoritative prediction replay. |
| [`NetEngine`](#netengine) | Type | Host-side networking engine enforcing `NetPolicy R` and managing HTTP requests, WebSockets, and UDP peers. |
| [`NetPolicy`](#netpolicy) | Type | Host-side networking policy controlling allowed schemes, host patterns, ports, SSRF IP filtering, and quotas. |
| [`NetServer`](#netserver) | Type | Transport-agnostic multiplayer server managing connected peers, lifecycle events, and channel I/O. |
| [`NetTick`](#nettick) | Type | Deterministic simulation tick counter (`U32`, wrapping modularly across 32-bit boundaries). |
| [`NetTransportKind`](#nettransportkind) | Type | Active transport kind backing a `NetServer R` (extensible to WebSocket or dual transports). |
| [`PeerEvent`](#peerevent) | Type | Peer lifecycle transition notification popped from a server listener. |
| [`PeerEventKind`](#peereventkind) | Type | Lifecycle transition kind emitted by a multiplayer server for a peer. |
| [`PeerId`](#peerid) | Type | Generational handle for a connected reliable/unreliable UDP game peer (`0` is invalid). |
| [`PeerSession`](#peersession) | Type | Per-peer reliable/unreliable protocol state machine (shared by client peer and server peer table). |
| [`PeerState`](#peerstate) | Type | Connection lifecycle state for a UDP game peer (`PeerId`). |
| [`PeerStats`](#peerstats) | Type | Live RFC 6298 RTT and packet-loss telemetry for a UDP channel peer. |
| [`ServerConfig`](#serverconfig) | Type | Configuration for multiplayer servers (`UdpChannelServer` and `NetServer`). |
| [`ServerEvent`](#serverevent) | Type | Unified event popped from a `NetServer R` combining peer lifecycle transitions and channel payloads. |
| [`ServerId`](#serverid) | Type | Generational handle for a host-managed UDP game server listener (`0` is invalid). |
| [`SnapshotClock`](#snapshotclock) | Type | Server snapshot emission cadence and client interpolation delay calculator. |
| [`UdpChannelPeer`](#udpchannelpeer) | Type | Client-side reliable/unreliable UDP peer bound to an ephemeral local `/net/UdpSocket R`. |
| [`UdpChannelServer`](#udpchannelserver) | Type | Multi-peer UDP channel server multiplexing `PeerId` sessions on a single `/net/UdpSocket R`. |
| [`WsId`](#wsid) | Type | Generational handle for an active WebSocket connection (`0` is invalid). |
| [`WsState`](#wsstate) | Type | Connection lifecycle state for a managed WebSocket (`WsId`). |
| [`channel`](#channel) | Constant |  |
| [`channel_reliable_control`](#channel_reliable_control) | Constant | Canonical logical channel index for reliable control, join/leave, color, and chat messages. |
| [`channel_unreliable_input`](#channel_unreliable_input) | Constant | Canonical logical channel index for unreliable-sequenced client movement inputs. |
| [`channel_unreliable_state`](#channel_unreliable_state) | Constant | Canonical logical channel index for unreliable-sequenced world state snapshots. |
| [`codec`](#codec) | Constant |  |
| [`contract`](#contract) | Constant |  |
| [`engine`](#engine) | Constant |  |
| [`hostMatchesPattern`](#hostmatchespattern) | Function | Match a hostname `host` against an allowlist pattern (`"*"`, `"*.example.com"`, or exact `"api.example.com"`). |
| [`httpGet`](#httpget) | Function | Ergonomic helper starting an HTTP `GET` request via `GroutNet`. |
| [`httpPost`](#httppost) | Function | Ergonomic helper starting an HTTP `POST` request with raw `body` via `GroutNet`. |
| [`lerpAngle`](#lerpangle) | Function | Shortest-arc linear interpolation between two yaw angles in radians across the `-pi .. pi` seam. |
| [`policy`](#policy) | Constant |  |
| [`runWithNetEngine`](#runwithnetengine) | Function | Discharge `GroutNet` directly against a host `NetEngine R`. |
| [`sendChannel`](#sendchannel) | Function | Ergonomic helper sending a typed `DeliveryMode` message over a UDP game peer via `GroutNet`. |
| [`seqGreaterThan`](#seqgreaterthan) | Function | Return `true` when wrapping 32-bit sequence `a` is strictly newer than `b` (RFC 1982 half-space). |
| [`server`](#server) | Constant |  |
| [`serverBroadcast`](#serverbroadcast) | Function | Ergonomic helper broadcasting a typed `DeliveryMode` message from a bound server via `GroutNet`. |
| [`serverSend`](#serversend) | Function | Ergonomic helper sending a typed `DeliveryMode` message from a bound server to a specific peer via `GroutNet`. |
| [`types`](#types) | Constant |  |

## Effects

### `GroutNet`

```tess
GroutNet = effect
```

Compiler-lowered boundary effect (`"grout.net"`) exposing capability-sandboxed asynchronous HTTP/HTTPS,
WebSocket, and reliable/unreliable UDP game channels across native Wasmtime and browser WebGPU hosts.

**Operations**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `httpRequest` | `fun U32, $R: Region, str R, $R1: Region, str R1, $R2: Region, str R2 -> HttpReqId with [/mem/Read R, /mem/Read R1, /mem/Read R2]` | Submit an HTTP/HTTPS request (`method`: `0=GET, 1=POST, 2=PUT, 3=DELETE, 4=HEAD, 5=PATCH`). |
| `httpPoll` | `fun HttpReqId -> I32` | Poll request completion (`0=pending, 1=done, -1=failed, -2=denied`). |
| `httpStatus` | `fun HttpReqId -> U32` | Return HTTP status code of a completed request (or `0`). |
| `httpBodyLen` | `fun HttpReqId -> U32` | Return response body byte length of a completed request. |
| `httpReadBody` | `fun HttpReqId, U32, $R: Region, str R -> U32 with [/mem/Write R]` | Copy response body bytes starting at `offset` into `dst`, returning bytes written. |
| `httpClose` | `fun HttpReqId -> ()` | Release an HTTP request handle and its buffered response. |
| `wsConnect` | `fun $R: Region, str R -> WsId with [/mem/Read R]` | Open a WebSocket connection to `url` (`ws://` or `wss://`), returning `WsId.invalid` if denied. |
| `wsState` | `fun WsId -> U32` | Return the current connection state (`WsState.toU32`) of `ws_id`. |
| `wsSendText` | `fun WsId, $R: Region, str R -> Bool with [/mem/Read R]` | Send a UTF-8 text message on `ws_id`. |
| `wsSendBinary` | `fun WsId, $R: Region, str R -> Bool with [/mem/Read R]` | Send a binary message on `ws_id`. |
| `wsPeekLen` | `fun WsId -> I32` | Return the byte length of the next queued WebSocket message, or `-1` if none. |
| `wsPeekIsText` | `fun WsId -> Bool` | Return `true` when the next queued WebSocket message is a UTF-8 text message. |
| `wsPop` | `fun WsId, $R: Region, str R -> U32 with [/mem/Write R]` | Pop the next queued WebSocket message into `dst`, returning bytes copied. |
| `wsClose` | `fun WsId, U32, $R: Region, str R -> () with [/mem/Read R]` | Close `ws_id` with RFC 6455 close code and reason. |
| `udpConnect` | `fun $R: Region, str R, U32 -> PeerId with [/mem/Read R]` | Initiate a reliable/unreliable UDP game channel connection to `(host, port)`. |
| `udpState` | `fun PeerId -> U32` | Return peer connection state (`PeerState.toU32`). |
| `udpSend` | `fun PeerId, U32, U32, $R: Region, str R -> Bool with [/mem/Read R]` | Send a payload on `channel` (`0..15`) with delivery mode (`0..3`). |
| `udpPeekLen` | `fun PeerId -> I32` | Return the byte length of the next queued UDP message, or `-1` if none. |
| `udpPeekChannel` | `fun PeerId -> U32` | Return the channel index of the next queued UDP message. |
| `udpPop` | `fun PeerId, $R: Region, str R -> U32 with [/mem/Write R]` | Pop the next queued UDP message into `dst`, returning bytes copied. |
| `udpRttMs` | `fun PeerId -> U32` | Return latest smoothed RTT in milliseconds for `peer`. |
| `udpLossPermille` | `fun PeerId -> U32` | Return estimated packet loss rate in per-mille (`0..1000`) for `peer`. |
| `udpClose` | `fun PeerId -> ()` | Disconnect and release `peer`. |
| `udpListen` | `fun $R: Region, str R, U32 -> ServerId with [/mem/Read R]` | Bind a policy-gated UDP game server listener on `(bind_host, port)`, returning `ServerId.invalid` if denied. |
| `udpServerLocalPort` | `fun ServerId -> U32` | Return the bound local port of `server`, or `0` if invalid. |
| `udpServerPeerCount` | `fun ServerId -> U32` | Return the number of currently connected peers on `server`. |
| `udpServerPollEvent` | `fun ServerId -> U64` | Pop the next peer lifecycle event on `server` packed as `(kind << 32) \| peer_id`, or `0` if none. |
| `udpServerSend` | `fun ServerId, PeerId, U32, U32, $R: Region, str R -> Bool with [/mem/Read R]` | Send a payload from `server` to `peer` on `channel` with delivery `mode`. |
| `udpServerBroadcast` | `fun ServerId, PeerId, U32, U32, $R: Region, str R -> U32 with [/mem/Read R]` | Broadcast a payload from `server` to all connected peers except `exclude_peer` (`0` = all). |
| `udpServerPeekLen` | `fun ServerId -> I32` | Return byte length of next queued inbound message on `server`, or `-1` if empty. |
| `udpServerPeekPeer` | `fun ServerId -> PeerId` | Return sender `PeerId` of the next queued inbound message on `server`. |
| `udpServerPeekChannel` | `fun ServerId -> U32` | Return logical channel index of the next queued inbound message on `server`. |
| `udpServerPop` | `fun ServerId, $R: Region, str R -> U32 with [/mem/Write R]` | Pop the next queued inbound message on `server` into `dst`, returning bytes copied. |
| `udpServerDisconnect` | `fun ServerId, PeerId -> Bool` | Disconnect a peer from `server`. |
| `udpServerClose` | `fun ServerId -> ()` | Close and release `server`. |

## Types

### `ByteReader`

```tess
ByteReader : fun R: Region -> Type
```

Bounds-checked little-endian binary packet reader returning `/ctrl/Err` on truncation.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.src` | `str R` | Underlying immutable packet slice. |
| `.pos` | `USize` | Current byte cursor offset. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun src: str R -> ByteReader R` | Create a reader starting at offset `0` of `src`. |
| `remaining` | `fun $Rs: Region, self: ptr Rs (ByteReader R) -> USize with [/mem/Read Rs]` | Return the number of unread bytes remaining. |
| `isEof` | `fun $Rs: Region, self: ptr Rs (ByteReader R) -> Bool with [/mem/Read Rs]` | Return `true` when all bytes have been read. |
| `readU8` | `fun $Rs: Region, self: ptr Rs (ByteReader R) -> U8 with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write Rs]` | Read one unsigned 8-bit integer, failing with `'TruncatedPacket` on EOF. |
| `readU16` | `fun $Rs: Region, self: ptr Rs (ByteReader R) -> U16 with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write Rs]` | Read a little-endian unsigned 16-bit integer. |
| `readU32` | `fun $Rs: Region, self: ptr Rs (ByteReader R) -> U32 with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write Rs]` | Read a little-endian unsigned 32-bit integer. |
| `readU64` | `fun $Rs: Region, self: ptr Rs (ByteReader R) -> U64 with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write Rs]` | Read a little-endian unsigned 64-bit integer. |
| `readI32` | `fun $Rs: Region, self: ptr Rs (ByteReader R) -> I32 with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write Rs]` | Read a little-endian signed 32-bit integer. |
| `readF32` | `fun $Rs: Region, self: ptr Rs (ByteReader R) -> F32 with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write Rs]` | Read an IEEE-754 little-endian 32-bit float (rejecting NaN/Inf if desired by caller). |
| `readVec3` | `fun $Rs: Region, self: ptr Rs (ByteReader R) -> vec 3 F32 with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write Rs]` | Read a 3D float vector (`x, y, z`). |
| `readRaw` | `fun $Rs: Region, self: ptr Rs (ByteReader R), n: USize -> str R with [/ctrl/Err, /mem/Read Rs, /mem/Write Rs]` | Read `n` raw bytes as a borrowed subslice without copying. |
| `readBytes` | `fun $Rs: Region, self: ptr Rs (ByteReader R), max_len: USize -> str R with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write Rs]` | Read a `U16` length-prefixed byte slice, enforcing `max_len` to bound untrusted input. |

### `ByteWriter`

```tess
ByteWriter : fun R: Region -> Type
```

Growable little-endian binary packet writer backed by `/mem/ArrayList R U8`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.buf` | `ArrayList R U8` | Backing byte buffer. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun -> ByteWriter R` | Create an empty packet writer. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (ByteWriter R) -> () with [/mem/Read Rs, /mem/Write Rs, Alloc R]` | Release the underlying byte buffer. |
| `clear` | `fun $Rs: Region, self: ptr Rs (ByteWriter R) -> () with [/mem/Read Rs, /mem/Write Rs]` | Clear all written bytes while retaining allocated capacity. |
| `len` | `fun $Rs: Region, self: ptr Rs (ByteWriter R) -> USize with [/mem/Read Rs]` | Return the number of bytes currently written. |
| `data` | `fun $Rs: Region, self: ptr Rs (ByteWriter R) -> str R with [/mem/Read Rs]` | Borrow the encoded packet bytes as a slice. |
| `writeU8` | `fun $Rs: Region, self: ptr Rs (ByteWriter R), v: U8 -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Append an unsigned 8-bit integer. |
| `writeU16` | `fun $Rs: Region, self: ptr Rs (ByteWriter R), v: U16 -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Append a little-endian unsigned 16-bit integer. |
| `writeU32` | `fun $Rs: Region, self: ptr Rs (ByteWriter R), v: U32 -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Append a little-endian unsigned 32-bit integer. |
| `writeU64` | `fun $Rs: Region, self: ptr Rs (ByteWriter R), v: U64 -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Append a little-endian unsigned 64-bit integer. |
| `writeI32` | `fun $Rs: Region, self: ptr Rs (ByteWriter R), v: I32 -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Append a little-endian signed 32-bit integer. |
| `writeF32` | `fun $Rs: Region, self: ptr Rs (ByteWriter R), v: F32 -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Append an IEEE-754 little-endian 32-bit float. |
| `writeVec3` | `fun $Rs: Region, self: ptr Rs (ByteWriter R), v: vec 3 F32 -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Append a 3D float vector (`x, y, z`). |
| `writeRaw` | `fun $Rs: Region, self: ptr Rs (ByteWriter R), $Rd: Region, data: str Rd -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Rd, Alloc R]` | Append raw bytes without a length prefix. |
| `writeBytes` | `fun $Rs: Region, self: ptr Rs (ByteWriter R), $Rd: Region, data: str Rd -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Rd, Alloc R]` | Append a `U16` length-prefixed byte slice (fails with `'PayloadTooLarge` if `len > 65535`). |
| `writeStrBounded` | `fun $Rs: Region, self: ptr Rs (ByteWriter R), $Rd: Region, s: str Rd, max_bytes: USize -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Rd, Alloc R]` | Append a `U16` length-prefixed string truncated to at most `max_bytes`. |

### `ChannelConfig`

```tess
ChannelConfig = ChannelConfig
```

Configuration for reliable/unreliable UDP channels (`UdpChannelPeer` and `UdpChannelServer`).

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.mtu` | `U16` | Maximum UDP datagram size in bytes (safe Internet IPv4/IPv6 MTU default `1200`). |
| `.heartbeat_ms` | `U64` | Interval between keep-alive heartbeats in milliseconds. |
| `.idle_timeout_ms` | `U64` | Idle peer timeout in milliseconds before disconnecting. |
| `.max_pending_reliable` | `USize` | Maximum unacknowledged reliable packets queued per peer. |
| `.max_reassembly_bytes` | `USize` | Maximum reassembled fragmented message size in bytes (`64 KiB`). |
| `.rate_bytes_per_sec` | `U32` | Token-bucket pacing rate in bytes per second (`0` disables pacing). |
| `.burst_bytes` | `U32` | Token-bucket maximum burst capacity in bytes. |
| `.cookie_secret` | `U64` | Secret seed mixed into stateless handshake cookies (randomized on host when `0`). |

### `ChannelMessage`

```tess
ChannelMessage : fun R: Region -> Type
```

Received message popped from a UDP channel peer or server.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.peer` | `PeerId` | Sender peer handle (`PeerId 1` on single-peer client). |
| `.channel` | `U8` | Logical channel index (`0..15`). |
| `.mode` | `DeliveryMode` | Delivery semantics used for this message. |
| `.payload` | `ArrayList R U8` | Owned payload bytes in region `R`. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $Rs: Region, self: ptr Rs (ChannelMessage R) -> () with [/mem/Read Rs, /mem/Write Rs, Alloc R]` | Release the message payload buffer. |
| `data` | `fun $Rs: Region, self: ptr Rs (ChannelMessage R) -> str R with [/mem/Read Rs]` | Borrow payload bytes as a slice. |

### `DeliveryMode`

```tess
DeliveryMode = newtype enum { .unreliable, .unreliable_sequenced, .reliable_ordered, .reliable_unordered }
```

Delivery semantics for a message sent over a `/grout/net` UDP channel.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.unreliable` |  | Fire-and-forget datagram; may be dropped or reordered. |
| `.unreliable_sequenced` |  | Fire-and-forget datagram; packets older than the latest received sequence on the channel are dropped. |
| `.reliable_ordered` |  | Retransmitted until acknowledged and delivered strictly in send order on the channel. |
| `.reliable_unordered` |  | Retransmitted until acknowledged with duplicate suppression, delivered as soon as received. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `toU8` | `fun self: DeliveryMode -> U8` | Encode as its 2-bit wire integer (`0..3`). |
| `fromU8` | `fun v: U8 -> DeliveryMode` | Decode from a 2-bit wire integer (`0..3`). |

### `HttpPollStatus`

```tess
HttpPollStatus = newtype enum { .pending, .done, .failed, .denied }
```

Status code returned by `GroutNet.httpPoll`.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.pending` |  | Request is still in flight. |
| `.done` |  | Response completed and is ready to read via `httpStatus` / `httpReadBody`. |
| `.failed` |  | Request failed due to transport, TLS, timeout, or HTTP error. |
| `.denied` |  | Request was rejected by `NetPolicy` (host, scheme, port, SSRF, or quota). |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `toI32` | `fun self: HttpPollStatus -> I32` | Convert to boundary ABI `I32` (`0=pending`, `1=done`, `-1=failed`, `-2=denied`). |
| `fromI32` | `fun code: I32 -> HttpPollStatus` | Decode from boundary ABI `I32`. |

### `HttpReqId`

```tess
HttpReqId = newtype U32
```

Generational handle for an in-flight asynchronous HTTP/HTTPS request (`0` is invalid).

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `invalid` | `HttpReqId` | Invalid sentinel request handle. |
| `isValid` | `fun self: HttpReqId -> Bool` | Return `true` when this handle is non-zero. |
| `raw` | `fun self: HttpReqId -> U32` | Return the raw 32-bit integer value. |

### `InputEntry`

```tess
InputEntry : fun T: Type -> Type
```

Sequenced client input entry stored in an `InputRing` for prediction reconciliation.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.seq` | `U32` | Client-assigned monotonically increasing input sequence number. |
| `.input` | `T` | Input payload recorded for this tick. |

### `InputRing`

```tess
InputRing : fun R: Region, T: Type -> Type
```

Bounded history ring of unacknowledged client inputs for server-authoritative prediction replay.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.entries` | `ArrayList R struct { .seq: U32 = 0, .input: T }` | Ordered queue of unacknowledged inputs from oldest to newest. |
| `.max_entries` | `USize` | Maximum retained unacknowledged inputs (drops oldest on overflow). |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun max_entries: USize -> InputRing R T` | Create a new input prediction ring retaining up to `max_entries` unacknowledged inputs. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (InputRing R T) -> () with [/mem/Read Rs, /mem/Write Rs, Alloc R]` | Release backing storage. |
| `clear` | `fun $Rs: Region, self: ptr Rs (InputRing R T) -> () with [/mem/Read Rs, /mem/Write Rs]` | Clear all pending inputs (e.g. on disconnect or full reset). |
| `len` | `fun $Rs: Region, self: ptr Rs (InputRing R T) -> USize with [/mem/Read Rs]` | Return the number of unacknowledged inputs currently buffered. |
| `push` | `fun $Rs: Region, self: ptr Rs (InputRing R T), seq: U32, input: T -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Record a newly predicted input `(seq, input)`, evicting the oldest entry if full. |
| `ackThrough` | `fun $Rs: Region, self: ptr Rs (InputRing R T), ack_seq: U32 -> USize with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs]` | Discard all buffered inputs with sequence `<= ack_seq` (using wrapping sequence comparison). |
| `items` | `fun $Rs: Region, self: ptr Rs (InputRing R T) -> ptr R slice struct { .seq: U32 = 0, .input: T } with [/mem/Read Rs]` | Borrow the remaining unacknowledged input entries in chronological order for replay. |

### `NetEngine`

```tess
NetEngine : fun R: Region -> Type
```

Host-side networking engine enforcing `NetPolicy R` and managing HTTP requests, WebSockets, and UDP peers.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.policy` | `NetPolicy R` | Active capability & SSRF policy. |
| `.http_client` | `Client R` | Reusable HTTP/HTTPS client with cached OS CA trust store. |
| `.channel_cfg` | `ChannelConfig` | Channel configuration applied to newly connected UDP peers. |
| `.http_slots` | `ArrayList R struct { .active: Bool = false, .id: HttpReqId = /op/convert HttpReqId 0, .poll_status: HttpPollStatus = .pending, .http_status: U32 = 0, .body: ArrayList R U8 = ArrayList R U8 { .data: null, .count: 0, .capacity: 0 } }` |  |
| `.ws_slots` | `ArrayList R struct { .active: Bool = false, .id: WsId = /op/convert WsId 0, .state: WsState = .closed, .conn: opt (WebSocket R) = null, .inbox: ArrayList R struct { .is_text: Bool = false, .data: ArrayList R U8 = ArrayList R U8 { .data: null, .count: 0, .capacity: 0 } } = ArrayList R struct { .is_text: Bool = false, .data: ArrayList R U8 = ArrayList R U8 { .data: null, .count: 0, .capacity: 0 } } { .data: null, .count: 0, .capacity: 0 } }` |  |
| `.udp_slots` | `ArrayList R struct { .active: Bool = false, .id: PeerId = /op/convert PeerId 0, .peer: opt (UdpChannelPeer R) = null, .inbox: ArrayList R (ChannelMessage R) = ArrayList R (ChannelMessage R) { .data: null, .count: 0, .capacity: 0 } }` |  |
| `.udp_server_slots` | `ArrayList R struct { .active: Bool = false, .id: ServerId = /op/convert ServerId 0, .server: opt (UdpChannelServer R) = null, .events: ArrayList R PeerEvent = ArrayList R PeerEvent { .data: null, .count: 0, .capacity: 0 }, .inbox: ArrayList R (ChannelMessage R) = ArrayList R (ChannelMessage R) { .data: null, .count: 0, .capacity: 0 } }` |  |
| `.last_now_ms` | `U64` |  |
| `.next_http_id` | `U32` |  |
| `.next_ws_id` | `U32` |  |
| `.next_peer_id` | `U32` |  |
| `.next_server_id` | `U32` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun policy: NetPolicy R, channel_cfg: ChannelConfig -> NetEngine R` | Initialize a `NetEngine R` with `policy` (transfers ownership of `policy` into the engine). |
| `deinit` | `fun $Rs: Region, self: ptr Rs (NetEngine R) -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R, Net R]` | Close all active sockets/WebSockets/HTTP slots and free buffers. |
| `httpRequest` | `fun $Rs: Region, self: ptr Rs (NetEngine R), method: U32, $Ru: Region, url: str Ru, $Rh: Region, headers_kv: str Rh, $Rb: Region, body: str Rb -> HttpReqId with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Ru, Alloc R, /mem/Read Rh, /mem/Read Rb, WallClock, FsRead R, Dns, Net R, Random]` | Start an HTTP/HTTPS request subject to `NetPolicy` (returns `HttpReqId.invalid` if quota exceeded). |
| `httpPoll` | `fun $Rs: Region, self: ptr Rs (NetEngine R), req: HttpReqId -> I32 with [/mem/Read R, /mem/Read Rs]` | Poll the status of an HTTP request (`0=pending, 1=done, -1=failed, -2=denied`). |
| `httpStatus` | `fun $Rs: Region, self: ptr Rs (NetEngine R), req: HttpReqId -> U32 with [/mem/Read R, /mem/Read Rs]` | Return the HTTP status code of a completed request (or `0` if not done). |
| `httpBodyLen` | `fun $Rs: Region, self: ptr Rs (NetEngine R), req: HttpReqId -> U32 with [/mem/Read R, /mem/Read Rs]` | Return the buffered response body length of a completed request. |
| `httpReadBody` | `fun $Rs: Region, self: ptr Rs (NetEngine R), req: HttpReqId, offset: U32, $Rd: Region, dst: str Rd -> U32 with [/mem/Read R, /mem/Read Rs, /mem/Write Rd]` | Copy a slice of the completed response body starting at `offset` into `dst`, returning bytes copied. |
| `httpClose` | `fun $Rs: Region, self: ptr Rs (NetEngine R), req: HttpReqId -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, Alloc R]` | Release an HTTP request handle and its buffered response body. |
| `wsConnect` | `fun $Rs: Region, self: ptr Rs (NetEngine R), $Ru: Region, url: str Ru -> WsId with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Ru, Alloc R, WallClock, FsRead R, Dns, Net R, Random]` | Connect a managed WebSocket (`ws://`/`wss://`) subject to `NetPolicy`. |
| `wsState` | `fun $Rs: Region, self: ptr Rs (NetEngine R), ws_id: WsId -> U32 with [/mem/Read R, /mem/Read Rs]` | Return the connection state (`WsState.toU32`) of `ws_id`. |
| `wsSendText` | `fun $Rs: Region, self: ptr Rs (NetEngine R), ws_id: WsId, $Rt: Region, text: str Rt -> Bool with [/host/Interop, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Read Rt, Alloc R, Net R, Random]` | Send a UTF-8 text message on `ws_id`. |
| `wsSendBinary` | `fun $Rs: Region, self: ptr Rs (NetEngine R), ws_id: WsId, $Rd: Region, data: str Rd -> Bool with [/host/Interop, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Read Rd, Alloc R, Net R, Random]` | Send a binary message on `ws_id`. |
| `wsPeekLen` | `fun $Rs: Region, self: ptr Rs (NetEngine R), ws_id: WsId -> I32 with [/mem/Read R, /mem/Read Rs]` | Return the byte length of the next queued WebSocket message on `ws_id`, or `-1` if empty. |
| `wsPeekIsText` | `fun $Rs: Region, self: ptr Rs (NetEngine R), ws_id: WsId -> Bool with [/mem/Read R, /mem/Read Rs]` | Return `true` when the front queued message on `ws_id` is a UTF-8 text message. |
| `wsPop` | `fun $Rs: Region, self: ptr Rs (NetEngine R), ws_id: WsId, $Rd: Region, dst: str Rd -> U32 with [/mem/Read R, /mem/Read Rs, /mem/Write R, Alloc R, /mem/Write Rd]` | Pop the front queued WebSocket message on `ws_id` into `dst`, returning bytes written. |
| `wsClose` | `fun $Rs: Region, self: ptr Rs (NetEngine R), ws_id: WsId, code: U32, $Rr: Region, reason: str Rr -> () with [/host/Interop, /mem/Read R, /mem/Read Rs, /mem/Write R, Alloc R, /mem/Read Rr, Net R, Random]` | Close a WebSocket connection and release its buffers. |
| `udpConnect` | `fun $Rs: Region, self: ptr Rs (NetEngine R), $Rh: Region, host: str Rh, port: U32, now_ms: U64 -> PeerId with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Rh, Alloc R, Dns, Net R]` | Connect a UDP game channel peer to `(host, port)` subject to `NetPolicy`. |
| `tick` | `fun $Rs: Region, self: ptr Rs (NetEngine R), now_ms: U64 -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R, Net R]` | Drive timers and receive queues for all connected UDP peers and bound UDP servers at `now_ms`. |
| `udpState` | `fun $Rs: Region, self: ptr Rs (NetEngine R), peer_id: PeerId -> U32 with [/mem/Read R, /mem/Read Rs]` | Return connection state (`PeerState.toU32`) of `peer_id`. |
| `udpSend` | `fun $Rs: Region, self: ptr Rs (NetEngine R), peer_id: PeerId, channel: U32, mode: U32, $Rd: Region, data: str Rd, now_ms: U64 -> Bool with [/mem/Read R, /mem/Read Rs, /mem/Write R, Alloc R, /mem/Read Rd, Net R]` | Send a payload over `peer_id` on `channel` with delivery `mode`. |
| `udpPeekLen` | `fun $Rs: Region, self: ptr Rs (NetEngine R), peer_id: PeerId -> I32 with [/mem/Read R, /mem/Read Rs]` | Return byte length of next queued UDP message on `peer_id`, or `-1` if empty. |
| `udpPeekChannel` | `fun $Rs: Region, self: ptr Rs (NetEngine R), peer_id: PeerId -> U32 with [/mem/Read R, /mem/Read Rs]` | Return logical channel index of the front queued UDP message on `peer_id`. |
| `udpPop` | `fun $Rs: Region, self: ptr Rs (NetEngine R), peer_id: PeerId, $Rd: Region, dst: str Rd -> U32 with [/mem/Read R, /mem/Read Rs, /mem/Write R, Alloc R, /mem/Write Rd]` | Pop the front queued UDP message on `peer_id` into `dst`, returning bytes written. |
| `udpRttMs` | `fun $Rs: Region, self: ptr Rs (NetEngine R), peer_id: PeerId -> U32 with [/mem/Read R, /mem/Read Rs]` | Return latest smoothed RTT in milliseconds for `peer_id`. |
| `udpLossPermille` | `fun $Rs: Region, self: ptr Rs (NetEngine R), peer_id: PeerId -> U32 with [/mem/Read R, /mem/Read Rs]` | Return estimated packet loss rate in per-mille (`0..1000`) for `peer_id`. |
| `udpClose` | `fun $Rs: Region, self: ptr Rs (NetEngine R), peer_id: PeerId, now_ms: U64 -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, Alloc R, Net R]` | Disconnect and release `peer_id`. |
| `udpListen` | `fun $Rs: Region, self: ptr Rs (NetEngine R), $Rh: Region, bind_host: str Rh, port: U32 -> ServerId with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Rh, Alloc R, Net R]` | Bind a new UDP game server listener on `(bind_host, port)` subject to `NetPolicy`. |
| `udpServerLocalPort` | `fun $Rs: Region, self: ptr Rs (NetEngine R), server_id: ServerId -> U32 with [/mem/Read R, /mem/Read Rs, Net R]` | Return the bound local UDP port of `server_id`, or `0` if invalid. |
| `udpServerPeerCount` | `fun $Rs: Region, self: ptr Rs (NetEngine R), server_id: ServerId -> U32 with [/mem/Read R, /mem/Read Rs]` | Return the number of currently connected peers on `server_id`. |
| `udpServerPollEvent` | `fun $Rs: Region, self: ptr Rs (NetEngine R), server_id: ServerId -> U64 with [/mem/Read R, /mem/Read Rs, /mem/Write R]` | Pop the next peer lifecycle event on `server_id` packed as `(kind << 32) \| peer_id`, or `0` if none. |
| `udpServerSend` | `fun $Rs: Region, self: ptr Rs (NetEngine R), server_id: ServerId, peer_id: PeerId, channel: U32, mode: U32, $Rd: Region, data: str Rd, now_ms: U64 -> Bool with [/mem/Read R, /mem/Read Rs, /mem/Write R, Alloc R, /mem/Read Rd, Net R]` | Send a payload from `server_id` to `peer_id` on `channel` with delivery `mode`. |
| `udpServerBroadcast` | `fun $Rs: Region, self: ptr Rs (NetEngine R), server_id: ServerId, exclude_peer: PeerId, channel: U32, mode: U32, $Rd: Region, data: str Rd, now_ms: U64 -> U32 with [/mem/Read R, /mem/Read Rs, /mem/Write R, Alloc R, /mem/Read Rd, Net R]` | Broadcast a payload from `server_id` to all connected peers except `exclude_peer` (`0` = send to all). |
| `udpServerPeekLen` | `fun $Rs: Region, self: ptr Rs (NetEngine R), server_id: ServerId -> I32 with [/mem/Read R, /mem/Read Rs]` | Return byte length of next queued inbound message on `server_id`, or `-1` if empty. |
| `udpServerPeekPeer` | `fun $Rs: Region, self: ptr Rs (NetEngine R), server_id: ServerId -> PeerId with [/mem/Read R, /mem/Read Rs]` | Return the sender `PeerId` of the front queued message on `server_id`. |
| `udpServerPeekChannel` | `fun $Rs: Region, self: ptr Rs (NetEngine R), server_id: ServerId -> U32 with [/mem/Read R, /mem/Read Rs]` | Return the channel index of the front queued message on `server_id`. |
| `udpServerPop` | `fun $Rs: Region, self: ptr Rs (NetEngine R), server_id: ServerId, $Rd: Region, dst: str Rd -> U32 with [/mem/Read R, /mem/Read Rs, /mem/Write R, Alloc R, /mem/Write Rd]` | Pop the front queued message on `server_id` into `dst`, returning bytes written. |
| `udpServerDisconnect` | `fun $Rs: Region, self: ptr Rs (NetEngine R), server_id: ServerId, peer_id: PeerId, now_ms: U64 -> Bool with [/mem/Read R, /mem/Read Rs, /mem/Write R, Alloc R, Net R]` | Disconnect a connected `peer_id` from `server_id`. |
| `udpServerClose` | `fun $Rs: Region, self: ptr Rs (NetEngine R), server_id: ServerId -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, Alloc R, Net R]` | Close and release UDP server listener `server_id`. |

### `NetPolicy`

```tess
NetPolicy : fun R: Region -> Type
```

Host-side networking policy controlling allowed schemes, host patterns, ports, SSRF IP filtering, and quotas.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.allowed_hosts` | `ArrayList R (ArrayList R U8)` | Allowed host patterns (`"api.example.com"`, `"*.example.com"`, or `"*"`). Empty list denies all hosts. |
| `.allowed_ports` | `ArrayList R U16` | Allowed destination TCP/UDP ports (empty list permits standard `80`/`443` for HTTP/WS). |
| `.allow_http` | `Bool` | Allow plaintext `http://` requests (disabled by default; require `https://`). |
| `.allow_https` | `Bool` | Allow TLS 1.3 `https://` requests. |
| `.allow_ws` | `Bool` | Allow plaintext `ws://` connections (disabled by default; require `wss://`). |
| `.allow_wss` | `Bool` | Allow TLS 1.3 `wss://` connections. |
| `.allow_udp` | `Bool` | Allow UDP game channel connections. |
| `.allow_udp_listen` | `Bool` | Allow binding UDP server listeners (disabled by default for sandboxed mods). |
| `.allowed_listen_ports` | `ArrayList R U16` | Explicit allowlist of UDP bind ports permitted for server listeners. |
| `.allow_private_ips` | `Bool` | Allow connecting to loopback/private/link-local/metadata IPs (SSRF defense: `false` by default). |
| `.max_inflight_http` | `U32` | Maximum concurrent in-flight HTTP requests per mod. |
| `.max_open_ws` | `U32` | Maximum simultaneously open WebSocket connections per mod. |
| `.max_udp_peers` | `U32` | Maximum simultaneously connected UDP peers per mod. |
| `.max_udp_servers` | `U32` | Maximum simultaneously bound UDP server listeners per mod. |
| `.max_peers_per_server` | `U32` | Maximum peers accepted by each bound UDP server listener. |
| `.max_response_bytes` | `USize` | Maximum buffered HTTP response size in bytes (`8 MiB`). |
| `.max_message_bytes` | `USize` | Maximum single WebSocket or UDP message size in bytes (`1 MiB`). |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `denyAll` | `fun -> NetPolicy R` | Create a strict deny-all policy (zero hosts, zero plaintext, zero private IPs). |
| `init` | `fun -> NetPolicy R` | Create a secure default HTTPS/WSS policy with an empty host allowlist (caller adds allowed hosts). |
| `localhostDev` | `fun -> NetPolicy R with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R]` | Create a local-development policy allowing `127.0.0.1`, `::1`, and `localhost` over HTTP/WS/UDP and loopback UDP listen. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (NetPolicy R) -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Release allowlist storage. |
| `allowHost` | `fun $Rs: Region, self: ptr Rs (NetPolicy R), $Rp: Region, pattern: str Rp -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Rp, Alloc R]` | Add a host allowlist pattern (e.g. `"api.example.com"`, `"*.example.com"`, or `"*"`). |
| `allowPort` | `fun $Rs: Region, self: ptr Rs (NetPolicy R), port: U16 -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Explicitly permit connecting to destination `port`. |
| `allowListenPort` | `fun $Rs: Region, self: ptr Rs (NetPolicy R), port: U16 -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Explicitly permit binding a UDP server listener on `port` (`0` allows an ephemeral OS port). |
| `isHostAllowed` | `fun $Rs: Region, self: ptr Rs (NetPolicy R), $Rh: Region, host: str Rh -> Bool with [/mem/Read R, /mem/Read Rs, /mem/Read Rh]` | Return `true` when `host` matches at least one entry in `.allowed_hosts`. |
| `isPortAllowed` | `fun $Rs: Region, self: ptr Rs (NetPolicy R), port: U16, default_port: U16 -> Bool with [/mem/Read R, /mem/Read Rs]` | Return `true` when `port` is permitted by `.allowed_ports` (or is a default port when list is empty). |
| `checkResolvedIp` | `fun $Rs: Region, self: ptr Rs (NetPolicy R), ip: IpAddr -> Bool with [/mem/Read Rs]` | Validate a post-DNS resolved IP address against SSRF rules (blocks loopback/private/link-local/metadata by default). |
| `checkHttpUrl` | `fun $Rs: Region, self: ptr Rs (NetPolicy R), $Ru: Region, url: str Ru -> Bool with [/mem/Read R, /mem/Read Rs, /mem/Read Ru]` | Validate an HTTP/HTTPS URL against scheme, host allowlist, port, and literal-IP SSRF rules. |
| `checkWsUrl` | `fun $Rs: Region, self: ptr Rs (NetPolicy R), $Ru: Region, url: str Ru -> Bool with [/mem/Read R, /mem/Read Rs, /mem/Read Ru]` | Validate a WebSocket `ws://`/`wss://` URL against scheme, host allowlist, port, and literal-IP SSRF rules. |
| `checkUdpEndpoint` | `fun $Rs: Region, self: ptr Rs (NetPolicy R), $Rh: Region, host: str Rh, port: U16 -> Bool with [/mem/Read R, /mem/Read Rs, /mem/Read Rh]` | Validate a UDP endpoint `(host, port)` against `.allow_udp`, host allowlist, port, and literal-IP SSRF rules. |
| `checkUdpListen` | `fun $Rs: Region, self: ptr Rs (NetPolicy R), $Rh: Region, bind_host: str Rh, port: U16 -> Bool with [/mem/Read R, /mem/Read Rs, /mem/Read Rh]` | Validate a UDP server bind `(bind_host, port)` against `.allow_udp_listen`, bind address, and `.allowed_listen_ports`. |

### `NetServer`

```tess
NetServer : fun R: Region -> Type
```

Transport-agnostic multiplayer server managing connected peers, lifecycle events, and channel I/O.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.kind` | `NetTransportKind` | Active transport kind. |
| `.udp` | `opt (UdpChannelServer R)` | Underlying UDP channel server transport when `.kind == .udp`. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `bindUdp` | `fun bind_addr: SocketAddr, cfg: ServerConfig -> NetServer R with [/ctrl/Err, Net R]` | Bind a new UDP-backed `NetServer R` on `bind_addr`. |
| `bindUdpHostPort` | `fun $Rh: Region, host: str Rh, port: U16, cfg: ServerConfig -> NetServer R with [/ctrl/Err, /mem/Read Rh, Net R]` | Bind a new UDP-backed `NetServer R` on `(host, port)` (`"0.0.0.0"` / `"127.0.0.1"`, `port = 0` for ephemeral). |
| `deinit` | `fun $Rs: Region, self: ptr Rs (NetServer R) -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R, Net R]` | Release all active peer sessions and close the underlying transport socket. |
| `localAddr` | `fun $Rs: Region, self: ptr Rs (NetServer R) -> SocketAddr with [/ctrl/Err, /mem/Read Rs, Net R]` | Return the server's bound local socket address. |
| `localPort` | `fun $Rs: Region, self: ptr Rs (NetServer R) -> U16 with [/ctrl/Err, /mem/Read Rs, Net R]` | Return the bound local UDP/TCP port. |
| `maxPeers` | `fun $Rs: Region, self: ptr Rs (NetServer R) -> U32 with [/mem/Read Rs]` | Return the configured maximum peer limit. |
| `connectedCount` | `fun $Rs: Region, self: ptr Rs (NetServer R) -> USize with [/mem/Read R, /mem/Read Rs]` | Return the number of currently connected peers. |
| `isConnected` | `fun $Rs: Region, self: ptr Rs (NetServer R), peer_id: PeerId -> Bool with [/mem/Read R, /mem/Read Rs]` | Return `true` when `peer_id` is currently connected. |
| `peerStats` | `fun $Rs: Region, self: ptr Rs (NetServer R), peer_id: PeerId -> opt PeerStats with [/mem/Read R, /mem/Read Rs]` | Return live RTT and packet telemetry for `peer_id`, or `null` if unknown. |
| `peerAddr` | `fun $Rs: Region, self: ptr Rs (NetServer R), peer_id: PeerId -> opt SocketAddr with [/mem/Read R, /mem/Read Rs]` | Return the remote socket address of `peer_id`, or `null` if unknown. |
| `tick` | `fun $Rs: Region, self: ptr Rs (NetServer R), now_ms: U64 -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R, Net R]` | Advance non-blocking socket I/O, handshakes, retransmits, heartbeats, and idle timeouts at `now_ms`. |
| `pollEvent` | `fun $Rs: Region, self: ptr Rs (NetServer R) -> opt (ServerEvent R) with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs]` | Pop the next lifecycle transition or inbound message event, or `null` if none are queued. |
| `sendTo` | `fun $Rs: Region, self: ptr Rs (NetServer R), peer_id: PeerId, channel: U8, mode: DeliveryMode, $Rp: Region, payload: str Rp, now_ms: U64 -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R, /mem/Read Rp, Net R]` | Send a payload to a single connected `peer_id` on `channel` with delivery `mode`. |
| `broadcast` | `fun $Rs: Region, self: ptr Rs (NetServer R), channel: U8, mode: DeliveryMode, $Rp: Region, payload: str Rp, now_ms: U64 -> U32 with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R, /mem/Read Rp, Net R]` | Broadcast a payload to all connected peers, returning the count of peers sent to. |
| `broadcastExcept` | `fun $Rs: Region, self: ptr Rs (NetServer R), exclude_peer: PeerId, channel: U8, mode: DeliveryMode, $Rp: Region, payload: str Rp, now_ms: U64 -> U32 with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R, /mem/Read Rp, Net R]` | Broadcast a payload to all connected peers except `exclude_peer`, returning the count sent to. |
| `disconnectPeer` | `fun $Rs: Region, self: ptr Rs (NetServer R), peer_id: PeerId, now_ms: U64 -> Bool with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R, Net R]` | Disconnect `peer_id` and enqueue a `.peer_disconnected` event. |

### `NetTick`

```tess
NetTick = newtype U32
```

Deterministic simulation tick counter (`U32`, wrapping modularly across 32-bit boundaries).

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `zero` | `NetTick` | Initial zero tick. |
| `raw` | `fun self: NetTick -> U32` | Return the raw 32-bit tick counter. |
| `next` | `fun self: NetTick -> NetTick` | Return the next tick (`self + 1`, wrapping). |

### `NetTransportKind`

```tess
NetTransportKind = newtype enum { .udp }
```

Active transport kind backing a `NetServer R` (extensible to WebSocket or dual transports).

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.udp` |  | Reliable/unreliable UDP game channel server transport. |

### `PeerEvent`

```tess
PeerEvent = PeerEvent
```

Peer lifecycle transition notification popped from a server listener.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.peer` | `PeerId` | Peer handle affected by the lifecycle transition. |
| `.kind` | `PeerEventKind` | Kind of lifecycle transition that occurred. |

### `PeerEventKind`

```tess
PeerEventKind = newtype enum { .connected, .disconnected, .timed_out }
```

Lifecycle transition kind emitted by a multiplayer server for a peer.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.connected` |  | Peer completed handshake and is ready for channel messages. |
| `.disconnected` |  | Peer disconnected cleanly via a disconnect packet or server kick. |
| `.timed_out` |  | Peer stopped responding and exceeded `idle_timeout_ms`. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `toU32` | `fun self: PeerEventKind -> U32` | Encode as a non-zero boundary ABI integer (`1=connected`, `2=disconnected`, `3=timed_out`). |
| `fromU32` | `fun v: U32 -> opt PeerEventKind` | Decode from a boundary ABI integer (`1..3`), or `null` if invalid/empty (`0`). |

### `PeerId`

```tess
PeerId = newtype U32
```

Generational handle for a connected reliable/unreliable UDP game peer (`0` is invalid).

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `invalid` | `PeerId` | Invalid sentinel peer handle. |
| `isValid` | `fun self: PeerId -> Bool` | Return `true` when this handle is non-zero. |
| `raw` | `fun self: PeerId -> U32` | Return the raw 32-bit integer value. |

### `PeerSession`

```tess
PeerSession : fun R: Region -> Type
```

Per-peer reliable/unreliable protocol state machine (shared by client peer and server peer table).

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
| `.pending` | `ArrayList R struct { .active: Bool = false, .seq: U16 = 0, .channel: U8 = 0, .mode: DeliveryMode = .reliable_ordered, .is_frag: Bool = false, .frag_idx: U8 = 0, .sent_ms: U64 = 0, .first_sent_ms: U64 = 0, .retransmits: U32 = 0, .wire: ArrayList R U8 = ArrayList R U8 { .data: null, .count: 0, .capacity: 0 } }` |  |
| `.channels` | `ArrayList R struct { .has_unrel_seq: Bool = false, .last_unrel_seq: U16 = 0, .next_ordered_seq: U16 = 0, .ordered_queue: ArrayList R struct { .seq: U16 = 0, .payload: ArrayList R U8 = ArrayList R U8 { .data: null, .count: 0, .capacity: 0 } } = ArrayList R struct { .seq: U16 = 0, .payload: ArrayList R U8 = ArrayList R U8 { .data: null, .count: 0, .capacity: 0 } } { .data: null, .count: 0, .capacity: 0 } }` |  |
| `.reassembly` | `ArrayList R struct { .active: Bool = false, .msg_id: U16 = 0, .channel: U8 = 0, .mode: DeliveryMode = .reliable_ordered, .frag_count: U8 = 0, .got_count: U8 = 0, .created_ms: U64 = 0, .frags: ArrayList R (ArrayList R U8) = ArrayList R (ArrayList R U8) { .data: null, .count: 0, .capacity: 0 }, .present: array 64 Bool = /op/repeat (array 64 Bool) (array 1 Bool [false]) 64 }` |  |
| `.inbox` | `ArrayList R (ChannelMessage R)` |  |
| `.acked_count` | `U64` |  |
| `.lost_count` | `U64` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun id: PeerId, addr: SocketAddr, cfg: ChannelConfig, now_ms: U64 -> PeerSession R with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R]` | Initialize a fresh session targeting `addr` with `cfg`. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (PeerSession R) -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Free all queued reliable buffers, reorder queues, reassembly slots, and unread messages. |
| `send` | `fun $Rs: Region, self: ptr Rs (PeerSession R), $Ru: Region, sock: ptr Ru (UdpSocket R), channel: U8, mode: DeliveryMode, $Rp: Region, payload: str Rp, now_ms: U64 -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Ru, Alloc R, /mem/Read Rp, Net R]` | Queue and transmit an application payload on `channel` with delivery semantics `mode`. |
| `onPacket` | `fun $Rs: Region, self: ptr Rs (PeerSession R), $Ru: Region, sock: ptr Ru (UdpSocket R), $Rp: Region, pkt: str Rp, now_ms: U64 -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Ru, Alloc R, /mem/Read Rp, Net R]` | Process an incoming UDP datagram belonging to this peer session. |
| `tick` | `fun $Rs: Region, self: ptr Rs (PeerSession R), $Ru: Region, sock: ptr Ru (UdpSocket R), is_client: Bool, now_ms: U64 -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Ru, Alloc R, Net R]` | Drive handshake retries, RTO retransmissions, heartbeats, and idle timeout at timestamp `now_ms`. |
| `pollMessage` | `fun $Rs: Region, self: ptr Rs (PeerSession R) -> opt (ChannelMessage R) with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs]` | Pop the next received message from this peer's inbox, or `null` if empty. |
| `disconnect` | `fun $Rs: Region, self: ptr Rs (PeerSession R), $Ru: Region, sock: ptr Ru (UdpSocket R), now_ms: U64 -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Ru, Alloc R, Net R]` | Send a polite disconnect notification and mark the session `.disconnected`. |

### `PeerState`

```tess
PeerState = newtype enum { .disconnected, .connecting, .connected }
```

Connection lifecycle state for a UDP game peer (`PeerId`).

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.disconnected` |  | Not connected or timed out. |
| `.connecting` |  | Performing 3-way stateless-cookie handshake. |
| `.connected` |  | Handshake complete; channels are active. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `toU32` | `fun self: PeerState -> U32` | Convert to boundary ABI `U32`. |
| `fromU32` | `fun v: U32 -> PeerState` | Decode from boundary ABI `U32`. |

### `PeerStats`

```tess
PeerStats = PeerStats
```

Live RFC 6298 RTT and packet-loss telemetry for a UDP channel peer.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.rtt_ms` | `U32` | Most recent measured round-trip time in milliseconds. |
| `.srtt_ms` | `U32` | Smoothed round-trip time (SRTT) in milliseconds. |
| `.rttvar_ms` | `U32` | RTT variance estimate (RTTVAR) in milliseconds. |
| `.rto_ms` | `U32` | Current retransmission timeout (RTO) in milliseconds. |
| `.loss_permille` | `U32` | Estimated packet loss rate in per-mille (`0..1000`). |
| `.tx_packets` | `U64` | Total UDP datagrams transmitted. |
| `.rx_packets` | `U64` | Total UDP datagrams received. |
| `.tx_bytes` | `U64` | Total payload bytes transmitted. |
| `.rx_bytes` | `U64` | Total payload bytes received. |
| `.retransmits` | `U64` | Total reliable retransmissions triggered by RTO expiry. |

### `ServerConfig`

```tess
ServerConfig = ServerConfig
```

Configuration for multiplayer servers (`UdpChannelServer` and `NetServer`).

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.max_peers` | `U32` | Maximum simultaneously connected peers permitted by the server. |
| `.channel_cfg` | `ChannelConfig` | Underlying UDP reliable/unreliable channel parameters. |

### `ServerEvent`

```tess
ServerEvent : fun R: Region -> Type
```

Unified event popped from a `NetServer R` combining peer lifecycle transitions and channel payloads.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.peer_connected` | `PeerId` | A new peer completed handshake and joined the server. |
| `.peer_disconnected` | `PeerId` | A peer disconnected cleanly or was kicked by the server. |
| `.peer_timed_out` | `PeerId` | A peer timed out without heartbeats or traffic. |
| `.message` | `ChannelMessage R` | An inbound channel message arrived from a peer. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $Rs: Region, self: ptr Rs (ServerEvent R) -> () with [/mem/Read Rs, /mem/Write Rs, Alloc R]` | Release any heap payload owned by a `.message` event. |

### `ServerId`

```tess
ServerId = newtype U32
```

Generational handle for a host-managed UDP game server listener (`0` is invalid).

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `invalid` | `ServerId` | Invalid sentinel server handle. |
| `isValid` | `fun self: ServerId -> Bool` | Return `true` when this handle is non-zero. |
| `raw` | `fun self: ServerId -> U32` | Return the raw 32-bit integer value. |

### `SnapshotClock`

```tess
SnapshotClock = newtype struct { .sim_hz: U32 = 60, .snapshot_hz: U32 = 20, .interp_delay_ms: U32 = 100 }
```

Server snapshot emission cadence and client interpolation delay calculator.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.sim_hz` | `U32` | Authoritative simulation frequency in Hz (default `60`). |
| `.snapshot_hz` | `U32` | Snapshot broadcast frequency in Hz (default `20`). |
| `.interp_delay_ms` | `U32` | Client remote-entity interpolation render delay in milliseconds (default `100 ms`). |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `simDt` | `fun self: SnapshotClock -> F32` | Return the fixed simulation timestep in seconds (`1.0 / sim_hz`). |
| `snapshotIntervalTicks` | `fun self: SnapshotClock -> U32` | Return how many simulation ticks elapse between snapshot broadcasts (`sim_hz / snapshot_hz`, minimum `1`). |
| `shouldEmitSnapshot` | `fun self: SnapshotClock, tick: U32 -> Bool` | Return `true` when `tick` should emit a world state snapshot. |
| `interpDelaySec` | `fun self: SnapshotClock -> F32` | Return the interpolation render delay in seconds. |

### `UdpChannelPeer`

```tess
UdpChannelPeer : fun R: Region -> Type
```

Client-side reliable/unreliable UDP peer bound to an ephemeral local `/net/UdpSocket R`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.sock` | `UdpSocket R` |  |
| `.session` | `PeerSession R` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `connect` | `fun remote: SocketAddr, cfg: ChannelConfig, now_ms: U64 -> UdpChannelPeer R with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R, Net R]` | Bind an ephemeral UDP socket and initiate a 3-way cookie handshake with `remote`. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (UdpChannelPeer R) -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R, Net R]` | Close the UDP socket and release all session queues. |
| `state` | `fun $Rs: Region, self: ptr Rs (UdpChannelPeer R) -> PeerState with [/mem/Read Rs]` | Return current handshake / connection state. |
| `isConnected` | `fun $Rs: Region, self: ptr Rs (UdpChannelPeer R) -> Bool with [/mem/Read Rs]` | Return `true` when the 3-way handshake is complete and the peer is connected. |
| `stats` | `fun $Rs: Region, self: ptr Rs (UdpChannelPeer R) -> PeerStats with [/mem/Read Rs]` | Return live RTT / packet-loss statistics. |
| `send` | `fun $Rs: Region, self: ptr Rs (UdpChannelPeer R), channel: U8, mode: DeliveryMode, $Rp: Region, payload: str Rp, now_ms: U64 -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R, /mem/Read Rp, Net R]` | Send a message on `channel` with `mode`. |
| `tick` | `fun $Rs: Region, self: ptr Rs (UdpChannelPeer R), now_ms: U64 -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R, Net R]` | Drain incoming UDP packets and advance retransmission/heartbeat timers at `now_ms`. |
| `pollMessage` | `fun $Rs: Region, self: ptr Rs (UdpChannelPeer R) -> opt (ChannelMessage R) with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs]` | Pop the next received message, or `null` if none are queued. |
| `disconnect` | `fun $Rs: Region, self: ptr Rs (UdpChannelPeer R), now_ms: U64 -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R, Net R]` | Send a disconnect packet and close the session. |

### `UdpChannelServer`

```tess
UdpChannelServer : fun R: Region -> Type
```

Multi-peer UDP channel server multiplexing `PeerId` sessions on a single `/net/UdpSocket R`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.sock` | `UdpSocket R` |  |
| `.cfg` | `ChannelConfig` |  |
| `.max_peers` | `U32` |  |
| `.peers` | `ArrayList R (PeerSession R)` |  |
| `.events` | `ArrayList R PeerEvent` |  |
| `.next_peer_id` | `U32` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `bind` | `fun bind_addr: SocketAddr, cfg: ChannelConfig, max_peers: U32 -> UdpChannelServer R with [/ctrl/Err, Net R]` | Bind a new UDP channel server on `bind_addr` with optional `cfg` and `max_peers` cap. |
| `bindWithConfig` | `fun bind_addr: SocketAddr, scfg: ServerConfig -> UdpChannelServer R with [/ctrl/Err, Net R]` | Bind a new UDP channel server using a `ServerConfig`. |
| `localAddr` | `fun $Rs: Region, self: ptr Rs (UdpChannelServer R) -> SocketAddr with [/ctrl/Err, /mem/Read Rs, Net R]` | Return the server's bound local socket address. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (UdpChannelServer R) -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R, Net R]` | Release all peer sessions, pending events, and close the UDP socket. |
| `maxPeers` | `fun $Rs: Region, self: ptr Rs (UdpChannelServer R) -> U32 with [/mem/Read Rs]` | Return the configured maximum number of simultaneously connected peers. |
| `connectedCount` | `fun $Rs: Region, self: ptr Rs (UdpChannelServer R) -> USize with [/mem/Read R, /mem/Read Rs]` | Return the number of currently connected peers. |
| `isConnected` | `fun $Rs: Region, self: ptr Rs (UdpChannelServer R), peer_id: PeerId -> Bool with [/mem/Read R, /mem/Read Rs]` | Return `true` when `peer_id` is currently connected. |
| `peerStats` | `fun $Rs: Region, self: ptr Rs (UdpChannelServer R), peer_id: PeerId -> opt PeerStats with [/mem/Read R, /mem/Read Rs]` | Return live RTT and packet telemetry for `peer_id`, or `null` if unknown. |
| `peerAddr` | `fun $Rs: Region, self: ptr Rs (UdpChannelServer R), peer_id: PeerId -> opt SocketAddr with [/mem/Read R, /mem/Read Rs]` | Return the remote socket address of `peer_id`, or `null` if unknown. |
| `sendTo` | `fun $Rs: Region, self: ptr Rs (UdpChannelServer R), peer_id: PeerId, channel: U8, mode: DeliveryMode, $Rp: Region, payload: str Rp, now_ms: U64 -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, Alloc R, /mem/Read Rp, Net R]` | Send a message to a specific connected `peer_id`. |
| `broadcast` | `fun $Rs: Region, self: ptr Rs (UdpChannelServer R), channel: U8, mode: DeliveryMode, $Rp: Region, payload: str Rp, now_ms: U64 -> U32 with [/mem/Read R, /mem/Read Rs, /mem/Write R, Alloc R, /mem/Read Rp, Net R]` | Broadcast a message to all connected peers, returning the count of peers sent to. |
| `broadcastExcept` | `fun $Rs: Region, self: ptr Rs (UdpChannelServer R), exclude_peer: PeerId, channel: U8, mode: DeliveryMode, $Rp: Region, payload: str Rp, now_ms: U64 -> U32 with [/mem/Read R, /mem/Read Rs, /mem/Write R, Alloc R, /mem/Read Rp, Net R]` | Broadcast a message to all connected peers except `exclude_peer`, returning the count sent to. |
| `disconnectPeer` | `fun $Rs: Region, self: ptr Rs (UdpChannelServer R), peer_id: PeerId, now_ms: U64 -> Bool with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R, Net R]` | Politely disconnect `peer_id`, emit a `.disconnected` event, and return `true` if found. |
| `pollEvent` | `fun $Rs: Region, self: ptr Rs (UdpChannelServer R) -> opt PeerEvent with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs]` | Pop the next peer connect/disconnect/timeout lifecycle event, or `null` if none. |
| `tick` | `fun $Rs: Region, self: ptr Rs (UdpChannelServer R), now_ms: U64 -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R, Net R]` | Drain incoming UDP packets, complete stateless-cookie handshakes, emit lifecycle events, and tick all active peers. |
| `pollMessage` | `fun $Rs: Region, self: ptr Rs (UdpChannelServer R) -> opt (ChannelMessage R) with [/mem/Read R, /mem/Read Rs, /mem/Write R]` | Pop the next received message from any connected or draining peer, or `null` if none are queued. |

### `WsId`

```tess
WsId = newtype U32
```

Generational handle for an active WebSocket connection (`0` is invalid).

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `invalid` | `WsId` | Invalid sentinel WebSocket handle. |
| `isValid` | `fun self: WsId -> Bool` | Return `true` when this handle is non-zero. |
| `raw` | `fun self: WsId -> U32` | Return the raw 32-bit integer value. |

### `WsState`

```tess
WsState = newtype enum { .connecting, .open, .closing, .closed, .failed }
```

Connection lifecycle state for a managed WebSocket (`WsId`).

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.connecting` |  | Handshake is in progress. |
| `.open` |  | Connection is open and ready for text/binary frames. |
| `.closing` |  | Close handshake has been initiated. |
| `.closed` |  | Connection has closed cleanly. |
| `.failed` |  | Connection failed or was rejected by policy. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `toU32` | `fun self: WsState -> U32` | Convert to boundary ABI `U32`. |
| `fromU32` | `fun v: U32 -> WsState` | Decode from boundary ABI `U32`. |

## Constants

### `channel`

```tess
channel : Module
```

### `channel_reliable_control`

```tess
channel_reliable_control : U8
```

Canonical logical channel index for reliable control, join/leave, color, and chat messages.

### `channel_unreliable_input`

```tess
channel_unreliable_input : U8
```

Canonical logical channel index for unreliable-sequenced client movement inputs.

### `channel_unreliable_state`

```tess
channel_unreliable_state : U8
```

Canonical logical channel index for unreliable-sequenced world state snapshots.

### `codec`

```tess
codec : Module
```

### `contract`

```tess
contract : Module
```

### `engine`

```tess
engine : Module
```

### `policy`

```tess
policy : Module
```

### `server`

```tess
server : Module
```

### `types`

```tess
types : Module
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

Match a hostname `host` against an allowlist pattern (`"*"`, `"*.example.com"`, or exact `"api.example.com"`).

### `httpGet`

```tess
httpGet : fun $Ru: Region, url: str Ru -> HttpReqId
    with [/mem/Read Ru, GroutNet]
```

Ergonomic helper starting an HTTP `GET` request via `GroutNet`.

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

Ergonomic helper starting an HTTP `POST` request with raw `body` via `GroutNet`.

### `lerpAngle`

```tess
lerpAngle : fun a: F32, b: F32, t: F32 -> F32
```

Shortest-arc linear interpolation between two yaw angles in radians across the `-pi .. pi` seam.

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
        /mem/Read Rm
        /mem/Write Re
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

Discharge `GroutNet` directly against a host `NetEngine R`.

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

Ergonomic helper sending a typed `DeliveryMode` message over a UDP game peer via `GroutNet`.

### `seqGreaterThan`

```tess
seqGreaterThan : fun a: U32, b: U32 -> Bool
```

Return `true` when wrapping 32-bit sequence `a` is strictly newer than `b` (RFC 1982 half-space).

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

Ergonomic helper broadcasting a typed `DeliveryMode` message from a bound server via `GroutNet`.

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

Ergonomic helper sending a typed `DeliveryMode` message from a bound server to a specific peer via `GroutNet`.


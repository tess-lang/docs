# Module `/grout/net`

Portable Layer 2 networking subsystem (`/grout/net`): capability-sandboxed `"grout.net"`
HTTP/WebSocket/UDP boundary effect, `NetPolicy` SSRF guard, and reliable/unreliable UDP game channels.

| Item | Kind | Summary |
| --- | --- | --- |
| [`ChannelConfig`](#channelconfig) | Type | Configuration for reliable/unreliable UDP channels (`UdpChannelPeer` and `UdpChannelServer`). |
| [`ChannelMessage`](#channelmessage) | Type | Received message popped from a UDP channel peer or server. |
| [`DeliveryMode`](#deliverymode) | Type | Delivery semantics for a message sent over a `/grout/net` UDP channel. |
| [`GroutNet`](#groutnet) | Effect | Compiler-lowered boundary effect (`"grout.net"`) exposing capability-sandboxed asynchronous HTTP/HTTPS, WebSocket, and reliable/unreliable UDP game channels across native Wasmtime and browser WebGPU hosts. |
| [`HttpPollStatus`](#httppollstatus) | Type | Status code returned by `GroutNet.httpPoll`. |
| [`HttpReqId`](#httpreqid) | Type | Generational handle for an in-flight asynchronous HTTP/HTTPS request (`0` is invalid). |
| [`NetEngine`](#netengine) | Type | Host-side networking engine enforcing `NetPolicy R` and managing HTTP requests, WebSockets, and UDP peers. |
| [`NetPolicy`](#netpolicy) | Type | Host-side networking policy controlling allowed schemes, host patterns, ports, SSRF IP filtering, and quotas. |
| [`PeerId`](#peerid) | Type | Generational handle for a connected reliable/unreliable UDP game peer (`0` is invalid). |
| [`PeerSession`](#peersession) | Type | Per-peer reliable/unreliable protocol state machine (shared by client peer and server peer table). |
| [`PeerState`](#peerstate) | Type | Connection lifecycle state for a UDP game peer (`PeerId`). |
| [`PeerStats`](#peerstats) | Type | Live RFC 6298 RTT and packet-loss telemetry for a UDP channel peer. |
| [`UdpChannelPeer`](#udpchannelpeer) | Type | Client-side reliable/unreliable UDP peer bound to an ephemeral local `/net/UdpSocket R`. |
| [`UdpChannelServer`](#udpchannelserver) | Type | Multi-peer UDP channel server multiplexing `PeerId` sessions on a single `/net/UdpSocket R`. |
| [`WsId`](#wsid) | Type | Generational handle for an active WebSocket connection (`0` is invalid). |
| [`WsState`](#wsstate) | Type | Connection lifecycle state for a managed WebSocket (`WsId`). |
| [`channel`](#channel) | Constant |  |
| [`contract`](#contract) | Constant |  |
| [`engine`](#engine) | Constant |  |
| [`hostMatchesPattern`](#hostmatchespattern) | Function | Match a hostname `host` against an allowlist pattern (`"*"`, `"*.example.com"`, or exact `"api.example.com"`). |
| [`httpGet`](#httpget) | Function | Ergonomic helper starting an HTTP `GET` request via `GroutNet`. |
| [`httpPost`](#httppost) | Function | Ergonomic helper starting an HTTP `POST` request with raw `body` via `GroutNet`. |
| [`policy`](#policy) | Constant |  |
| [`runWithNetEngine`](#runwithnetengine) | Function | Discharge `GroutNet` directly against a host `NetEngine R`. |
| [`sendChannel`](#sendchannel) | Function | Ergonomic helper sending a typed `DeliveryMode` message over a UDP game peer via `GroutNet`. |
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

## Types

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
| `.next_http_id` | `U32` |  |
| `.next_ws_id` | `U32` |  |
| `.next_peer_id` | `U32` |  |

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
| `tick` | `fun $Rs: Region, self: ptr Rs (NetEngine R), now_ms: U64 -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, Alloc R, Net R]` | Drive timers and receive queues for all connected UDP peers at `now_ms`. |
| `udpState` | `fun $Rs: Region, self: ptr Rs (NetEngine R), peer_id: PeerId -> U32 with [/mem/Read R, /mem/Read Rs]` | Return connection state (`PeerState.toU32`) of `peer_id`. |
| `udpSend` | `fun $Rs: Region, self: ptr Rs (NetEngine R), peer_id: PeerId, channel: U32, mode: U32, $Rd: Region, data: str Rd, now_ms: U64 -> Bool with [/mem/Read R, /mem/Read Rs, /mem/Write R, Alloc R, /mem/Read Rd, Net R]` | Send a payload over `peer_id` on `channel` with delivery `mode`. |
| `udpPeekLen` | `fun $Rs: Region, self: ptr Rs (NetEngine R), peer_id: PeerId -> I32 with [/mem/Read R, /mem/Read Rs]` | Return byte length of next queued UDP message on `peer_id`, or `-1` if empty. |
| `udpPeekChannel` | `fun $Rs: Region, self: ptr Rs (NetEngine R), peer_id: PeerId -> U32 with [/mem/Read R, /mem/Read Rs]` | Return logical channel index of the front queued UDP message on `peer_id`. |
| `udpPop` | `fun $Rs: Region, self: ptr Rs (NetEngine R), peer_id: PeerId, $Rd: Region, dst: str Rd -> U32 with [/mem/Read R, /mem/Read Rs, /mem/Write R, Alloc R, /mem/Write Rd]` | Pop the front queued UDP message on `peer_id` into `dst`, returning bytes written. |
| `udpRttMs` | `fun $Rs: Region, self: ptr Rs (NetEngine R), peer_id: PeerId -> U32 with [/mem/Read R, /mem/Read Rs]` | Return latest smoothed RTT in milliseconds for `peer_id`. |
| `udpLossPermille` | `fun $Rs: Region, self: ptr Rs (NetEngine R), peer_id: PeerId -> U32 with [/mem/Read R, /mem/Read Rs]` | Return estimated packet loss rate in per-mille (`0..1000`) for `peer_id`. |
| `udpClose` | `fun $Rs: Region, self: ptr Rs (NetEngine R), peer_id: PeerId, now_ms: U64 -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, Alloc R, Net R]` | Disconnect and release `peer_id`. |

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
| `.allow_private_ips` | `Bool` | Allow connecting to loopback/private/link-local/metadata IPs (SSRF defense: `false` by default). |
| `.max_inflight_http` | `U32` | Maximum concurrent in-flight HTTP requests per mod. |
| `.max_open_ws` | `U32` | Maximum simultaneously open WebSocket connections per mod. |
| `.max_udp_peers` | `U32` | Maximum simultaneously connected UDP peers per mod. |
| `.max_response_bytes` | `USize` | Maximum buffered HTTP response size in bytes (`8 MiB`). |
| `.max_message_bytes` | `USize` | Maximum single WebSocket or UDP message size in bytes (`1 MiB`). |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `denyAll` | `fun -> NetPolicy R` | Create a strict deny-all policy (zero hosts, zero plaintext, zero private IPs). |
| `init` | `fun -> NetPolicy R` | Create a secure default HTTPS/WSS policy with an empty host allowlist (caller adds allowed hosts). |
| `localhostDev` | `fun -> NetPolicy R with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R]` | Create a local-development policy allowing `127.0.0.1`, `::1`, and `localhost` over HTTP/WS/UDP. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (NetPolicy R) -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Release allowlist storage. |
| `allowHost` | `fun $Rs: Region, self: ptr Rs (NetPolicy R), $Rp: Region, pattern: str Rp -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, /mem/Read Rp, Alloc R]` | Add a host allowlist pattern (e.g. `"api.example.com"`, `"*.example.com"`, or `"*"`). |
| `allowPort` | `fun $Rs: Region, self: ptr Rs (NetPolicy R), port: U16 -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R]` | Explicitly permit connecting to destination `port`. |
| `isHostAllowed` | `fun $Rs: Region, self: ptr Rs (NetPolicy R), $Rh: Region, host: str Rh -> Bool with [/mem/Read R, /mem/Read Rs, /mem/Read Rh]` | Return `true` when `host` matches at least one entry in `.allowed_hosts`. |
| `isPortAllowed` | `fun $Rs: Region, self: ptr Rs (NetPolicy R), port: U16, default_port: U16 -> Bool with [/mem/Read R, /mem/Read Rs]` | Return `true` when `port` is permitted by `.allowed_ports` (or is a default port when list is empty). |
| `checkResolvedIp` | `fun $Rs: Region, self: ptr Rs (NetPolicy R), ip: IpAddr -> Bool with [/mem/Read Rs]` | Validate a post-DNS resolved IP address against SSRF rules (blocks loopback/private/link-local/metadata by default). |
| `checkHttpUrl` | `fun $Rs: Region, self: ptr Rs (NetPolicy R), $Ru: Region, url: str Ru -> Bool with [/mem/Read R, /mem/Read Rs, /mem/Read Ru]` | Validate an HTTP/HTTPS URL against scheme, host allowlist, port, and literal-IP SSRF rules. |
| `checkWsUrl` | `fun $Rs: Region, self: ptr Rs (NetPolicy R), $Ru: Region, url: str Ru -> Bool with [/mem/Read R, /mem/Read Rs, /mem/Read Ru]` | Validate a WebSocket `ws://`/`wss://` URL against scheme, host allowlist, port, and literal-IP SSRF rules. |
| `checkUdpEndpoint` | `fun $Rs: Region, self: ptr Rs (NetPolicy R), $Rh: Region, host: str Rh, port: U16 -> Bool with [/mem/Read R, /mem/Read Rs, /mem/Read Rh]` | Validate a UDP endpoint `(host, port)` against `.allow_udp`, host allowlist, port, and literal-IP SSRF rules. |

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
| `.peers` | `ArrayList R (PeerSession R)` |  |
| `.next_peer_id` | `U32` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `bind` | `fun bind_addr: SocketAddr, cfg: ChannelConfig -> UdpChannelServer R with [/ctrl/Err, Net R]` | Bind a new UDP channel server on `bind_addr`. |
| `localAddr` | `fun $Rs: Region, self: ptr Rs (UdpChannelServer R) -> SocketAddr with [/ctrl/Err, /mem/Read Rs, Net R]` | Return the server's bound local socket address. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (UdpChannelServer R) -> () with [/mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R, Net R]` | Release all peer sessions and close the UDP socket. |
| `connectedCount` | `fun $Rs: Region, self: ptr Rs (UdpChannelServer R) -> USize with [/mem/Read R, /mem/Read Rs]` | Return the number of currently connected peers. |
| `sendTo` | `fun $Rs: Region, self: ptr Rs (UdpChannelServer R), peer_id: PeerId, channel: U8, mode: DeliveryMode, $Rp: Region, payload: str Rp, now_ms: U64 -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, Alloc R, /mem/Read Rp, Net R]` | Send a message to a specific connected `peer_id`. |
| `tick` | `fun $Rs: Region, self: ptr Rs (UdpChannelServer R), now_ms: U64 -> () with [/ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write R, /mem/Write Rs, Alloc R, Net R]` | Drain incoming UDP packets, complete stateless-cookie handshakes, and tick all active peers. |
| `pollMessage` | `fun $Rs: Region, self: ptr Rs (UdpChannelServer R) -> opt (ChannelMessage R) with [/mem/Read R, /mem/Read Rs, /mem/Write R]` | Pop the next received message from any connected peer, or `null` if none are queued. |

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


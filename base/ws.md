# Module `/ws`

Pure-Tess RFC 6455 WebSocket framing, `ws://`/`wss://` client, and HTTP server upgrade (`/ws/*`).

| Item | Kind | Summary |
| --- | --- | --- |
| [`DecodedFrame`](#decodedframe) | Type | Decoded single RFC 6455 frame view. |
| [`Message`](#message) | Type | High-level WebSocket message received from a peer. |
| [`Opcode`](#opcode) | Type | RFC 6455 WebSocket frame opcode. |
| [`WebSocket`](#websocket) | Type | Active RFC 6455 WebSocket connection (client or server) over an `HttpTransport R`. |
| [`computeAcceptKey`](#computeacceptkey) | Function | Compute the RFC 6455 §1.3 `Sec-WebSocket-Accept` value (`Base64(SHA-1(key \|\| GUID))`). |
| [`default_max_message_bytes`](#default_max_message_bytes) | Constant | Default maximum reassembled WebSocket message size (`16 MiB`). |
| [`encodeFrame`](#encodeframe) | Function | Encode a single RFC 6455 WebSocket frame into `out` (masking with `mask_key` when `is_masked == true`). |

## Types

### `DecodedFrame`

```tess
DecodedFrame : fun R: Region -> Type
```

Decoded single RFC 6455 frame view.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.fin` | `Bool` |  |
| `.opcode` | `Opcode` |  |
| `.masked` | `Bool` |  |
| `.payload` | `ArrayList R U8` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $Rs: Region, self: ptr Rs (DecodedFrame R) -> () with [/mem/Write Rs, /mem/Read Rs, Alloc R]` |  |

### `Message`

```tess
Message : fun R: Region -> Type
```

High-level WebSocket message received from a peer.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.opcode` | `Opcode` | Message opcode (`.text`, `.binary`, or `.close`). |
| `.close_code` | `U16` | Close status code when `.opcode == .close` (default `1000` normal closure). |
| `.payload` | `ArrayList R U8` | Message payload bytes (UTF-8 validated when `.opcode == .text`). |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $Rs: Region, self: ptr Rs (Message R) -> () with [/mem/Write Rs, /mem/Read Rs, Alloc R]` | Free the message payload buffer. |
| `data` | `fun $Rs: Region, self: ptr Rs (Message R) -> str R with [/mem/Read Rs]` | Borrow the payload bytes as a slice. |

### `Opcode`

```tess
Opcode = newtype enum { .continuation, .text, .binary, .close, .ping, .pong }
```

RFC 6455 WebSocket frame opcode.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.continuation` |  |  |
| `.text` |  |  |
| `.binary` |  |  |
| `.close` |  |  |
| `.ping` |  |  |
| `.pong` |  |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `toU8` | `fun self: Opcode -> U8` | Encode as its 4-bit wire opcode. |
| `fromU8` | `fun code: U8 -> opt Opcode` | Decode a 4-bit wire opcode. |

### `WebSocket`

```tess
WebSocket : fun R: Region -> Type
```

Active RFC 6455 WebSocket connection (client or server) over an `HttpTransport R`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.transport` | `HttpTransport R` |  |
| `.is_client` | `Bool` |  |
| `.max_message_bytes` | `USize` |  |
| `.rx_buf` | `ArrayList R U8` |  |
| `.rx_pos` | `USize` |  |
| `.closed` | `Bool` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $Rs: Region, self: ptr Rs (WebSocket R) -> () with [/mem/Write Rs, /mem/Read Rs, Alloc R, Net R]` | Free buffers and close the underlying TCP/TLS transport. |
| `sendText` | `fun $Rs: Region, self: ptr Rs (WebSocket R), $Rt: Region, text: str Rt -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write Rs, /mem/Read Rs, /mem/Read Rt, Alloc R, Random, Net R]` | Send a UTF-8 `.text` message. |
| `sendBinary` | `fun $Rs: Region, self: ptr Rs (WebSocket R), $Rd: Region, data: str Rd -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write Rs, /mem/Read Rs, /mem/Read Rd, Alloc R, Random, Net R]` | Send a `.binary` message. |
| `sendPing` | `fun $Rs: Region, self: ptr Rs (WebSocket R), $Rd: Region, data: str Rd -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write Rs, /mem/Read Rs, /mem/Read Rd, Alloc R, Random, Net R]` | Send a `.ping` control frame. |
| `close` | `fun $Rs: Region, self: ptr Rs (WebSocket R), code: U16, $Rr: Region, reason: str Rr -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read Rr, /mem/Write Rs, /mem/Read Rs, Alloc R, Random, Net R]` | Send a `.close` frame with RFC 6455 `code` (e.g. `1000`) and optional UTF-8 `reason`. |
| `recv` | `fun $Rs: Region, self: ptr Rs (WebSocket R) -> opt (Message R) with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write Rs, /mem/Read Rs, Alloc R, Random, Net R]` | Receive the next complete `.text`, `.binary`, or `.close` message (automatically answering `.ping` with `.pong` and reassembling fragmented frames). |
| `connect` | `fun $Rc: Region, client: ptr Rc (Client R), $Ru: Region, url: str Ru -> WebSocket R with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write Rc, /mem/Read Rc, /mem/Read Ru, Alloc R, WallClock, FsRead R, Random, Dns, Net R]` | Connect to a `ws://` or `wss://` endpoint using `client` for transport & TLS trust configuration. |
| `acceptUpgrade` | `fun $Rq: Region, req: ptr Rq (Request R), $Rw: Region, res: ptr Rw (ResponseWriter R) -> WebSocket R with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read Rq, /mem/Read Rw, Alloc R, /mem/Write Rw, Net R]` | Upgrade an incoming `/http/Request` on a server `ResponseWriter` into a server-side `WebSocket R`. |

## Constants

### `default_max_message_bytes`

```tess
default_max_message_bytes : USize
```

Default maximum reassembled WebSocket message size (`16 MiB`).

## Functions

### `computeAcceptKey`

```tess
computeAcceptKey : fun
    R: Region
    $Rk: Region
    client_key: str Rk
-> ArrayList R U8
    with [/ctrl/Err, /mem/Write R, /mem/Read R, /mem/Read Rk, Alloc R]
```

Compute the RFC 6455 §1.3 `Sec-WebSocket-Accept` value (`Base64(SHA-1(key || GUID))`).

### `encodeFrame`

```tess
encodeFrame : fun
    R: Region
    fin: Bool
    opcode: Opcode
    is_masked: Bool
    mask_key: array 4 U8
    $Rp: Region
    payload: str Rp
-> ArrayList R U8
    with [/ctrl/Err, /mem/Write R, /mem/Read R, Alloc R, /mem/Read Rp]
```

Encode a single RFC 6455 WebSocket frame into `out` (masking with `mask_key` when `is_masked == true`).


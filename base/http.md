# Module `/http`

Pure-Tess RFC 3986 URI, strict HTTP/1.1 & HTTPS (TLS 1.3) client and server (`/http/*`).

| Item | Kind | Summary |
| --- | --- | --- |
| [`BodyFraming`](#bodyframing) | Type | Body framing determined from HTTP/1.1 headers (rejects `Transfer-Encoding` + `Content-Length` smuggling). |
| [`Client`](#client) | Type | Reusable HTTP/1.1 & HTTPS (TLS 1.3) client caching the OS root CA trust store in region `R`. |
| [`ClientConfig`](#clientconfig) | Type | Configuration options for an HTTP/HTTPS `Client`. |
| [`Header`](#header) | Type | Owned HTTP header name/value pair stored in region `R`. |
| [`Headers`](#headers) | Type | Case-insensitive ordered list of HTTP headers stored in region `R`. |
| [`HttpTransport`](#httptransport) | Type | Unified stream transport abstracting plaintext TCP (`http://`/`ws://`) and TLS 1.3 (`https://`/`wss://`). |
| [`Method`](#method) | Type | Standard HTTP/1.1 request method. |
| [`Request`](#request) | Type | Incoming HTTP/1.1 request passed to a server handler. |
| [`Response`](#response) | Type | Buffered HTTP/1.1 response returned by `Client.send` / `Client.get` / `Client.post`. |
| [`ResponseWriter`](#responsewriter) | Type | Server response builder writing onto an `HttpTransport R`. |
| [`Server`](#server) | Type | HTTP/1.1 (and optional TLS 1.3 HTTPS) server bound to a `/net/TcpListener R`. |
| [`Uri`](#uri) | Type | Zero-copy parsed URI borrowing slices from the input string in region `R`. |
| [`client`](#client-1) | Constant |  |
| [`codec`](#codec) | Constant |  |
| [`eqIgnoreCase`](#eqignorecase) | Function | ASCII case-insensitive equality helper for HTTP header names and tokens. |
| [`mimeTypeForPath`](#mimetypeforpath) | Function | Map a file extension to its standard MIME `Content-Type`. |
| [`parseUri`](#parseuri) | Function | Parse an absolute `scheme://host[:port][/path][?query][#fragment]` URI (rejects control bytes & whitespace). |
| [`percentDecode`](#percentdecode) | Function | Percent-decode `src` per RFC 3986 (fails with `'InvalidUri` on malformed `%XX` escapes). |
| [`percentEncode`](#percentencode) | Function | Percent-encode `src` per RFC 3986 (leaving unreserved characters untouched). |
| [`resolveRelative`](#resolverelative) | Function | Resolve a `Location:` redirect reference `ref` relative to `base`, returning an absolute URL in `R`. |
| [`serveStaticDir`](#servestaticdir) | Function | Serve a static file from `root_dir` for request path `req_path` with path-traversal rejection. |
| [`server`](#server-1) | Constant |  |
| [`statusReason`](#statusreason) | Function | Return the standard HTTP/1.1 reason phrase for `status`. |
| [`uri`](#uri-1) | Constant |  |

## Types

### `BodyFraming`

```tess
BodyFraming = BodyFraming
```

Body framing determined from HTTP/1.1 headers (rejects `Transfer-Encoding` + `Content-Length` smuggling).

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.content_length` | `U64` | Fixed byte length from `Content-Length`. |
| `.chunked` | `()` | RFC 9112 `Transfer-Encoding: chunked`. |
| `.until_eof` | `()` | Read until TCP/TLS EOF (response without `Content-Length` or `chunked`). |
| `.none` | `()` | No body permitted (e.g. `HEAD`, `204`, `304`, `1xx`). |

### `Client`

```tess
Client : fun R: Region -> Type
```

Reusable HTTP/1.1 & HTTPS (TLS 1.3) client caching the OS root CA trust store in region `R`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.cfg` | `ClientConfig` | Client configuration. |
| `.trust_store` | `TrustStore R` | Trusted root CA certificate store used for `https://` connections. |
| `.roots_loaded` | `Bool` | `true` once `.trust_store` has loaded OS roots or custom certificates. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun cfg: ClientConfig -> Client R` | Create a new HTTP/HTTPS client with `cfg`. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (Client R) -> () with [/mem/Read R, /mem/Write R, /mem/Write Rs, /mem/Read Rs, Alloc R]` | Free the cached TLS trust store. |
| `loadSystemRoots` | `fun $Rs: Region, self: ptr Rs (Client R) -> USize with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write Rs, /mem/Read Rs, Alloc R, FsRead R]` | Explicitly load OS root CA certificates into this client's `TrustStore`. |
| `addRootDer` | `fun $Rs: Region, self: ptr Rs (Client R), $Rd: Region, der_bytes: str Rd -> () with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write Rs, /mem/Read Rs, /mem/Read Rd, Alloc R]` | Add a custom trusted DER root certificate (e.g. for local/private HTTPS testing). |
| `dial` | `fun $Rs: Region, self: ptr Rs (Client R), $Ru: Region, $Ruri: Region, parsed: ptr Ru (Uri Ruri) -> HttpTransport R with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read Ruri, /mem/Write Rs, /mem/Read Rs, /mem/Read Ru, Alloc R, WallClock, FsRead R, Random, Dns, Net R]` | Open an `HttpTransport R` (`plain` or `tls`) to `parsed` URI. |
| `send` | `fun $Rs: Region, self: ptr Rs (Client R), method: Method, $Ru: Region, url: str Ru, $Rh: Region, extra_headers: opt ptr Rh (Headers R), $Rb: Region, body: str Rb -> Response R with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read Ru, /mem/Write Rs, /mem/Read Rs, Alloc R, WallClock, FsRead R, /mem/Read Rh, /mem/Read Rb, Random, Dns, Net R]` | Execute an HTTP/HTTPS request, following redirects safely and buffering/decompressing the body. |
| `getStream` | `fun $Rs: Region, self: ptr Rs (Client R), $Ru: Region, url: str Ru, $Rh: Region, extra_headers: opt ptr Rh (Headers R), $E: Row, on_chunk: (fun str R -> () with [/ctrl/Err, /mem/Read R, /mem/Write R, Alloc R, ...E]) -> U16 with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write Rs, /mem/Read Rs, /mem/Read Ru, Alloc R, WallClock, FsRead R, /mem/Read Rh, Random, Dns, Net R, ...E]` | Stream an HTTP/HTTPS `GET` response directly to `on_chunk` without buffering the whole body in memory. Follows redirects safely and returns the final HTTP status code. |
| `get` | `fun $Rs: Region, self: ptr Rs (Client R), $Ru: Region, url: str Ru -> Response R with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write Rs, /mem/Read Rs, /mem/Read Ru, Alloc R, WallClock, FsRead R, Random, Dns, Net R]` | Convenience `GET` helper. |
| `post` | `fun $Rs: Region, self: ptr Rs (Client R), $Ru: Region, url: str Ru, $Rc: Region, content_type: str Rc, $Rb: Region, body: str Rb -> Response R with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write Rs, /mem/Read Rs, /mem/Read Ru, Alloc R, WallClock, FsRead R, /mem/Read Rc, /mem/Read Rb, Random, Dns, Net R]` | Convenience `POST` helper with `content_type` and `body`. |

### `ClientConfig`

```tess
ClientConfig = ClientConfig
```

Configuration options for an HTTP/HTTPS `Client`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.user_agent` | `str 'Constant` | Default `User-Agent` header value sent on every request unless overridden. |
| `.follow_redirects` | `Bool` | Follow `301`/`302`/`303`/`307`/`308` redirects automatically when `true`. |
| `.max_redirects` | `U32` | Maximum number of redirect hops permitted before failing with `'TooManyRedirects`. |
| `.accept_gzip` | `Bool` | Automatically advertise and decode `Content-Encoding: gzip, deflate`. |
| `.max_body_bytes` | `USize` | Maximum buffered response body bytes for `send`/`get`/`post`. |
| `.insecure_skip_verify` | `Bool` | Explicit opt-in to skip TLS certificate verification (testing/dev only). |

### `Header`

```tess
Header : fun R: Region -> Type
```

Owned HTTP header name/value pair stored in region `R`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.name` | `ArrayList R U8` | Header field name. |
| `.value` | `ArrayList R U8` | Header field value (trimmed of surrounding OWS). |

### `Headers`

```tess
Headers : fun R: Region -> Type
```

Case-insensitive ordered list of HTTP headers stored in region `R`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.items` | `ArrayList R struct { .name: ArrayList R U8 = ArrayList R U8 { .data: null, .count: 0, .capacity: 0 }, .value: ArrayList R U8 = ArrayList R U8 { .data: null, .count: 0, .capacity: 0 } }` | Ordered header entries preserving duplicates such as `Set-Cookie`. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `Headers R` | Create an empty header list. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (Headers R) -> () with [/mem/Read R, /mem/Write R, /mem/Write Rs, /mem/Read Rs, Alloc R]` | Free all owned header names and values. |
| `len` | `fun $Rs: Region, self: ptr Rs (Headers R) -> USize with [/mem/Read Rs]` | Return the number of header entries. |
| `append` | `fun $Rs: Region, self: ptr Rs (Headers R), $Rn: Region, name: str Rn, $Rv: Region, value: str Rv -> () with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write Rs, /mem/Read Rs, /mem/Read Rn, Alloc R, /mem/Read Rv]` | Append a header `(name, value)` without removing existing headers of the same name (rejects CRLF injection). |
| `set` | `fun $Rs: Region, self: ptr Rs (Headers R), $Rn: Region, name: str Rn, $Rv: Region, value: str Rv -> () with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write Rs, /mem/Read Rs, /mem/Read Rn, Alloc R, /mem/Read Rv]` | Replace all existing headers matching `name` (case-insensitively) with a single `(name, value)`. |
| `remove` | `fun $Rs: Region, self: ptr Rs (Headers R), $Rn: Region, name: str Rn -> () with [/mem/Read R, /mem/Write R, /mem/Write Rs, /mem/Read Rs, /mem/Read Rn, Alloc R]` | Remove all headers matching `name` case-insensitively. |
| `get` | `fun $Rs: Region, self: ptr Rs (Headers R), $Rn: Region, name: str Rn -> opt str R with [/mem/Read R, /mem/Read Rs, /mem/Read Rn]` | Return the first value matching `name` case-insensitively, or `null`. |
| `clone` | `fun $Rs: Region, self: ptr Rs (Headers R), strip_auth: Bool -> Headers R with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read Rs, Alloc R]` | Clone all headers into a new `Headers R` (optionally stripping `Authorization` and `Cookie` on cross-origin redirect). |

### `HttpTransport`

```tess
HttpTransport : fun R: Region -> Type
```

Unified stream transport abstracting plaintext TCP (`http://`/`ws://`) and TLS 1.3 (`https://`/`wss://`).

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.plain` | `TcpStream R` | Unencrypted TCP connection. |
| `.tls` | `TlsStream R` | TLS 1.3 encrypted stream. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `read` | `fun $Rs: Region, self: ptr Rs (HttpTransport R), dst: str R -> USize with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write Rs, /mem/Read Rs, Alloc R, Net R]` | Read bytes into `dst` (returns `0` on EOF). |
| `writeAll` | `fun $Rs: Region, self: ptr Rs (HttpTransport R), $Rp: Region, src: str Rp -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write Rs, /mem/Read Rs, /mem/Read Rp, Alloc R, Net R]` | Write all bytes in `src` to the underlying TCP or TLS transport. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (HttpTransport R) -> () with [/mem/Write Rs, /mem/Read Rs, Alloc R, Net R]` | Close and release underlying transport resources. |

### `Method`

```tess
Method = newtype enum { .get, .head, .post, .put, .delete, .patch, .options, .connect, .trace }
```

Standard HTTP/1.1 request method.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.get` |  |  |
| `.head` |  |  |
| `.post` |  |  |
| `.put` |  |  |
| `.delete` |  |  |
| `.patch` |  |  |
| `.options` |  |  |
| `.connect` |  |  |
| `.trace` |  |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `asStr` | `fun self: Method -> str 'Constant` | Return the canonical uppercase wire method name. |
| `parse` | `fun $R: Region, s: str R -> opt Method with [/mem/Read R]` | Parse an exact uppercase HTTP method token. |

### `Request`

```tess
Request : fun R: Region -> Type
```

Incoming HTTP/1.1 request passed to a server handler.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.method` | `Method` | HTTP method (`.get`, `.post`, ...). |
| `.target` | `ArrayList R U8` | Raw request target (e.g. `"/api/ping?x=1"`). |
| `.headers` | `Headers R` | Request headers. |
| `.body` | `ArrayList R U8` | Request body bytes. |
| `.peer` | `SocketAddr` | Remote client socket address. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $Rs: Region, self: ptr Rs (Request R) -> () with [/mem/Read R, /mem/Write R, /mem/Write Rs, /mem/Read Rs, Alloc R]` | Free target, headers, and body buffers. |
| `path` | `fun $Rs: Region, self: ptr Rs (Request R) -> str R with [/mem/Read R, /mem/Read Rs]` | Return the path portion of `.target` (stripping any `?query` suffix). |
| `query` | `fun $Rs: Region, self: ptr Rs (Request R) -> str R with [/mem/Read R, /mem/Read Rs]` | Return the query string portion of `.target` after `?` (empty if absent). |

### `Response`

```tess
Response : fun R: Region -> Type
```

Buffered HTTP/1.1 response returned by `Client.send` / `Client.get` / `Client.post`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.status` | `U16` | HTTP status code (e.g. `200`, `404`). |
| `.headers` | `Headers R` | Response headers. |
| `.body` | `ArrayList R U8` | Decoded response body bytes (after chunked & `gzip`/`deflate` decoding). |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $Rs: Region, self: ptr Rs (Response R) -> () with [/mem/Read R, /mem/Write R, /mem/Write Rs, /mem/Read Rs, Alloc R]` | Free response headers and body buffer. |
| `bodySlice` | `fun $Rs: Region, self: ptr Rs (Response R) -> str R with [/mem/Read Rs]` | Borrow the response body as a UTF-8 / byte slice. |

### `ResponseWriter`

```tess
ResponseWriter : fun R: Region -> Type
```

Server response builder writing onto an `HttpTransport R`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.transport` | `ptr R (HttpTransport R)` |  |
| `.headers` | `Headers R` |  |
| `.status` | `U16` |  |
| `.sent` | `Bool` |  |
| `.upgraded` | `Bool` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $Rs: Region, self: ptr Rs (ResponseWriter R) -> () with [/mem/Read R, /mem/Write R, /mem/Write Rs, /mem/Read Rs, Alloc R]` | Free any queued response headers. |
| `setStatus` | `fun $Rs: Region, self: ptr Rs (ResponseWriter R), code: U16 -> () with [/mem/Write Rs, /mem/Read Rs]` | Set the HTTP response status code. |
| `setHeader` | `fun $Rs: Region, self: ptr Rs (ResponseWriter R), $Rn: Region, name: str Rn, $Rv: Region, value: str Rv -> () with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write Rs, /mem/Read Rs, /mem/Read Rn, Alloc R, /mem/Read Rv]` | Set or replace a response header. |
| `sendBytes` | `fun $Rs: Region, self: ptr Rs (ResponseWriter R), status: U16, $Rc: Region, content_type: str Rc, $Rb: Region, body: str Rb -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read Rc, /mem/Write Rs, /mem/Read Rs, Alloc R, /mem/Read Rb, Net R]` | Write the complete HTTP/1.1 response with `body` bytes and `Content-Length`. |
| `sendText` | `fun $Rs: Region, self: ptr Rs (ResponseWriter R), status: U16, $Rt: Region, text: str Rt -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read Rt, /mem/Write Rs, /mem/Read Rs, Alloc R, Net R]` | Send a UTF-8 `text/plain` response. |
| `sendJson` | `fun $Rs: Region, self: ptr Rs (ResponseWriter R), status: U16, $Rj: Region, json_text: str Rj -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read Rj, /mem/Write Rs, /mem/Read Rs, Alloc R, Net R]` | Send an `application/json` response. |
| `hijackTransport` | `fun $Rs: Region, self: ptr Rs (ResponseWriter R) -> ptr R (HttpTransport R) with [/mem/Write Rs, /mem/Read Rs]` | Return a mutable pointer to the raw underlying transport (used for `101 Switching Protocols` WebSocket upgrades). |

### `Server`

```tess
Server : fun R: Region -> Type
```

HTTP/1.1 (and optional TLS 1.3 HTTPS) server bound to a `/net/TcpListener R`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.listener` | `TcpListener R` | Listening TCP socket. |
| `.max_body_bytes` | `USize` | Maximum request body bytes accepted per request (default 16 MiB). |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `bind` | `fun bind_addr: SocketAddr, max_body_bytes: USize -> Server R with [/ctrl/Err, Net R]` | Bind a new HTTP server on `bind_addr` (use port `0` for an ephemeral port). |
| `localAddr` | `fun $Rs: Region, self: ptr Rs (Server R) -> SocketAddr with [/ctrl/Err, /mem/Read Rs, Net R]` | Return the bound local socket address. |
| `serveOne` | `fun $Rs: Region, self: ptr Rs (Server R), $E: Row, handler: (fun $R: Region, ptr R (Request R), $R1: Region, ptr R1 (ResponseWriter R) -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R, /mem/Read R, /mem/Read R1, Alloc R, /mem/Write R1, Net R, ...E]) -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read Rs, Alloc R, Net R, ...E]` | Accept and serve exactly one plaintext HTTP connection. |
| `serveOneTls` | `fun $Rs: Region, self: ptr Rs (Server R), $Rc: Region, $Rd: Region, tls_cfg: struct { .certs_der: ptr Rc slice str Rd, .private_key: union [Attr tag enum { .ed25519, .ecdsa_p256 }] { .ed25519: array 32 U8, .ecdsa_p256: array 32 U8 } }, $E: Row, handler: (fun $R: Region, ptr R (Request R), $R1: Region, ptr R1 (ResponseWriter R) -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write R, /mem/Read R, /mem/Read R1, Alloc R, /mem/Write R1, Net R, ...E]) -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read Rd, /mem/Read Rs, /mem/Read Rc, Alloc R, Random, Net R, ...E]` | Accept and serve exactly one TLS 1.3 HTTPS connection. |
| `close` | `fun $Rs: Region, self: ptr Rs (Server R) -> () with [/mem/Write Rs, /mem/Read Rs, Net R]` | Close the listening socket. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (Server R) -> () with [/mem/Write Rs, /mem/Read Rs, Net R]` | Alias for `close`. |

### `Uri`

```tess
Uri : fun R: Region -> Type
```

Zero-copy parsed URI borrowing slices from the input string in region `R`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.scheme` | `str R` | URI scheme (e.g. `"http"`, `"https"`, `"ws"`, `"wss"`). |
| `.host` | `str R` | Hostname or bracket-stripped IPv6 literal. |
| `.is_ipv6_literal` | `Bool` | `true` if `.host` was enclosed in `[...]` (IPv6 literal). |
| `.port` | `opt U16` | Explicit port number if present in the URI. |
| `.path` | `str R` | Request path component (empty when omitted; `requestTarget` normalizes empty to `"/"`). |
| `.query` | `str R` | Optional query string (without leading `?`). |
| `.fragment` | `str R` | Optional fragment (without leading `#`). |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `effectivePort` | `fun $Rs: Region, self: ptr Rs (Uri R) -> U16 with [/mem/Read R, /mem/Read Rs]` | Return the effective TCP port, applying standard defaults (`80` for `http`/`ws`, `443` for `https`/`wss`). |
| `isTls` | `fun $Rs: Region, self: ptr Rs (Uri R) -> Bool with [/mem/Read R, /mem/Read Rs]` | Return `true` for TLS-secured schemes (`https`, `wss`, `wt`). |
| `sameOrigin` | `fun $Ra: Region, self: ptr Ra (Uri R), $Rb: Region, $R2: Region, other: ptr Rb (#0.0 R2) -> Bool with [/mem/Read R, /mem/Read R2, /mem/Read Ra, /mem/Read Rb]` | Return `true` when `other` shares the exact same `(scheme, host, effectivePort)` origin. |

## Constants

### `client`

```tess
client : Module
```

### `codec`

```tess
codec : Module
```

### `server`

```tess
server : Module
```

### `uri`

```tess
uri : Module
```

## Functions

### `eqIgnoreCase`

```tess
eqIgnoreCase : fun $Ra: Region, a: str Ra, $Rb: Region, b: str Rb -> Bool
    with [/mem/Read Ra, /mem/Read Rb]
```

ASCII case-insensitive equality helper for HTTP header names and tokens.

### `mimeTypeForPath`

```tess
mimeTypeForPath : fun $Rp: Region, path: str Rp -> str 'Constant
    with [/mem/Read Rp]
```

Map a file extension to its standard MIME `Content-Type`.

### `parseUri`

```tess
parseUri : fun $R: Region, raw: str R -> Uri R with [/ctrl/Err, /mem/Read R]
```

Parse an absolute `scheme://host[:port][/path][?query][#fragment]` URI (rejects control bytes & whitespace).

### `percentDecode`

```tess
percentDecode : fun R: Region, $Rs: Region, src: str Rs -> ArrayList R U8
    with [/ctrl/Err, /mem/Write R, /mem/Read R, /mem/Read Rs, Alloc R]
```

Percent-decode `src` per RFC 3986 (fails with `'InvalidUri` on malformed `%XX` escapes).

### `percentEncode`

```tess
percentEncode : fun R: Region, $Rs: Region, src: str Rs -> ArrayList R U8
    with [/ctrl/Err, /mem/Write R, /mem/Read R, /mem/Read Rs, Alloc R]
```

Percent-encode `src` per RFC 3986 (leaving unreserved characters untouched).

### `resolveRelative`

```tess
resolveRelative : fun
    R: Region
    $Rb: Region
    $Rbase: Region
    base: ptr Rb (Uri Rbase)
    $Rref: Region
    ref: str Rref
-> ArrayList R U8
    with [
        /ctrl/Err
        /mem/Write R
        /mem/Read R
        /mem/Read Rb
        /mem/Read Rbase
        Alloc R
        /mem/Read Rref
    ]
```

Resolve a `Location:` redirect reference `ref` relative to `base`, returning an absolute URL in `R`.

### `serveStaticDir`

```tess
serveStaticDir : fun
    R: Region
    $Rroot: Region
    root_dir: str Rroot
    $Rp: Region
    req_path: str Rp
    $Rw: Region
    res: ptr Rw (ResponseWriter R)
-> ()
    with [
        /host/Interop
        /ctrl/Err
        /mem/Read Rp
        /mem/Write R
        /mem/Read R
        /mem/Read Rroot
        Alloc R
        /mem/Write Rw
        FsRead R
        /mem/Read Rw
        Net R
    ]
```

Serve a static file from `root_dir` for request path `req_path` with path-traversal rejection.

### `statusReason`

```tess
statusReason : fun status: U16 -> str 'Constant
```

Return the standard HTTP/1.1 reason phrase for `status`.


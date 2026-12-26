# Tess Networking, TLS 1.3, HTTP, WebSocket & UDP Guide

Tess ships a zero-C-dependency, capability-scoped networking stack across all three architectural layers:

- **Layer 1 (`base/`):** `/net`, `/crypto`, `/tls`, `/http`, and `/ws` — works on Linux (both standard and `--libc=none`), macOS, Windows, and freestanding `wasm32` (via `/net/MemoryNet`).
- **Layer 2 (`grout/`):** `/grout/net` — compiler-lowered `"grout.net"` boundary effect for sandboxed Wasm32 mods, host-enforced `NetPolicy` allowlists & SSRF filtering, reliable/unreliable UDP game channels (`UdpChannelPeer` / `UdpChannelServer`), native Wasmtime host bridge, and browser `WebNetHost` (`fetch()`, `WebSocket`, `WebTransport`/WS fallback).
- **Layer 3 (`mosaic/`):** `/mosaic/net` — RAII `MosaicNet` desktop facade owning a heap-pinned `NetEngine 'C`.

## 1. Capability-Scoped Sockets & Colorless Async (`/net`)

Network access is gated by two explicit effects: `/net/Net R` (TCP/UDP sockets) and `/net/Dns` (host resolution). Discharge them with `/net/hostNet R` and `/net/hostDns` for live OS networking, or with `/net/MemoryNet R` for deterministic zero-syscall tests (including simulated packet loss, reordering, and duplication).

```tess
/net/hostNet 'C fun.
    ln = local (/net/TcpListener 'C).bind (/net/SocketAddr.localhostV4 0)
    defer ln.close ()
    addr = ln.localAddr ()

    client = local (/net/TcpStream 'C).connect addr
    defer client.close ()
    acc = ln.accept ()
    server = local acc.stream
    defer server.close ()

    client.writeBytes "hello"
    buf = local [U8 0] ** 16
    n = server.read buf[..]
```

Every blocking socket method also has a colorless `/async/Async` counterpart (`connectAsync`, `acceptAsync`, `readAsync`, `writeAllAsync`, `recvFromAsync`, `sendToAsync`) powered by `/async/waitReadable` and `/async/waitWritable`.

## 2. Pure-Tess Cryptography & TLS 1.3 (`/crypto`, `/tls`)

Tess implements RFC 8446 **TLS 1.3 only** directly in pure Tess with zero OpenSSL/C dependencies:

- **Cipher suites:** `TLS_CHACHA20_POLY1305_SHA256`, `TLS_AES_128_GCM_SHA256`, `TLS_AES_256_GCM_SHA384`.
- **Key exchange & signatures:** `X25519`, `secp256r1` (`P-256`), `secp384r1` (`P-384`), `Ed25519`, `ECDSA-P256/P384`, `RSA-PSS-SHA256/384/512`, `RSA-PKCS1v1.5`.
- **X.509 v3 verification:** strict DER parser, SAN DNS/IP matching (RFC 6125), `BasicConstraints` / `KeyUsage` / `ExtendedKeyUsage` checks, and OS CA trust store loading (`TrustStore.loadSystemRoots`).

## 3. HTTP/1.1, HTTPS & WebSocket (`/http`, `/ws`)

```tess
do
    /net/hostNet 'C fun.
        /net/hostDns fun.
            /crypto/hostRandom fun.
                client = local (/http/Client 'C).init ()
                defer client.deinit ()

                resp = local client.get "https://api.example.com/status"
                defer resp.deinit ()
                /io/stdout.println (resp.bodySlice ())
where
    /mem/systemAllocator 'C
    /fs/hostFsRead 'C
    /time/host_wall_clock
```

- **Streaming downloads:** `client.getStream url headers fun chunk. ...` streams arbitrarily large responses directly to disk or a parser without buffering the entire body.
- **Safety:** rejects `Transfer-Encoding` + `Content-Length` request smuggling, rejects CRLF header injection, strips `Authorization` and `Cookie` on cross-origin redirects, and enforces `serveStaticDir` path-traversal rejection (`403`).
- **WebSockets (`/ws`):** full RFC 6455 client (`WebSocket.connect`) and server upgrade (`WebSocket.acceptUpgrade`), automatic `ping`→`pong`, fragmentation reassembly, UTF-8 validation on `.text` frames, and close handshakes.

## 4. Sandboxed Mod Networking & UDP Game Channels (`/grout/net`)

Sandboxed Wasm32 mods cannot touch raw sockets; they import the `"grout.net"` boundary effect (`GroutNet`), which is **denied by default** in `baseModPolicy` and `inputModPolicy`. Hosts opt in explicitly and attach a `NetEngine 'C` governed by `NetPolicy 'C`:

- Host allowlists (`"api.example.com"`, `"*.example.com"`), scheme enforcement (`https://`/`wss://` by default), port allowlists, and post-DNS SSRF filtering blocking loopback, RFC 1918 private networks, link-local/cloud metadata (`169.254.169.254`), and IPv6 ULA/loopback addresses.
- **Reliable/unreliable UDP game channels:** `UdpChannelPeer` and `UdpChannelServer` implement a 16-byte wire header (`"GRNT"`), 3-way stateless-cookie handshake, 4 delivery modes (`.unreliable`, `.unreliable_sequenced`, `.reliable_ordered`, `.reliable_unordered`), 32-bit ACK bitfield, 1200-byte MTU fragmentation/reassembly, RFC 6298 SRTT/RTTVAR/RTO estimation, heartbeats, and token-bucket pacing — testable deterministically under loss/reorder/duplication via `/net/MemoryNet`.

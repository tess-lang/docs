# Module `/net`

Cross-platform capability-based TCP/UDP sockets, IPv4/IPv6/CIDR addresses, pure-Tess RFC 1035 DNS,
colorless `/async/Async` readiness integration, and freestanding `MemoryNet` testing (`/net/*`).

| Item | Kind | Summary |
| --- | --- | --- |
| [`AcceptedTcp`](#acceptedtcp) | Type | Accepted TCP connection pair returned by `TcpListener.accept`. |
| [`Dns`](#dns) | Effect | Ambient DNS hostname resolution capability. |
| [`DnsResolveResult`](#dnsresolveresult) | Type | Fixed-capacity result returned by `Dns.resolveRaw` (up to 16 IP addresses). |
| [`HostBuf`](#hostbuf) | Type | Stack-allocated hostname buffer for region-agnostic `Dns` queries. |
| [`IpAddr`](#ipaddr) | Type | Version-agnostic IP address (`IpV4` or `IpV6`). |
| [`IpNet`](#ipnet) | Type | CIDR IP network range (`addr/prefix_len`) for allowlist and SSRF filtering. |
| [`IpV4`](#ipv4) | Type | 32-bit IPv4 address stored in network byte order (`a.b.c.d`). |
| [`IpV6`](#ipv6) | Type | 128-bit IPv6 address stored in network byte order. |
| [`MemoryNet`](#memorynet) | Type | Freestanding virtual TCP/UDP/DNS network backed by memory in region `R`. |
| [`Net`](#net) | Effect | Ambient non-blocking socket capability targeting buffer region `R`. |
| [`NetAcceptResult`](#netacceptresult) | Type | Raw result returned by `Net.acceptRaw`. |
| [`NetAddrResult`](#netaddrresult) | Type | Raw result returned by `Net.localAddrRaw` and `Net.peerAddrRaw`. |
| [`NetOpenResult`](#netopenresult) | Type | Raw result returned by `Net.socketRaw`. |
| [`NetRecvFromResult`](#netrecvfromresult) | Type | Raw result returned by `Net.recvFromRaw`. |
| [`NetSimConfig`](#netsimconfig) | Type | Deterministic network impairment configuration for virtual UDP delivery in `MemoryNet`. |
| [`NetStatus`](#netstatus) | Type | Normalized status code returned by low-level `Net` and `Dns` operations. |
| [`NetTransferResult`](#nettransferresult) | Type | Raw result returned by `Net.sendRaw`, `Net.recvRaw`, and `Net.sendToRaw`. |
| [`RawSockAddr`](#rawsockaddr) | Type | Target-invariant 28-byte socket address wire layout shared with `tess_rt/net_*`. |
| [`ShutdownHow`](#shutdownhow) | Type | Direction argument for `TcpStream.shutdown`. |
| [`SockOpt`](#sockopt) | Type | Socket configuration option passed to `Net.setOptRaw`. |
| [`SocketAddr`](#socketaddr) | Type | IP socket endpoint combining an `IpAddr`, TCP/UDP `port`, and optional IPv6 `scope_id`. |
| [`SocketHandle`](#sockethandle) | Type | Opaque socket handle managed by an ambient `Net` handler. |
| [`TcpListener`](#tcplistener) | Type | Listening TCP server socket operating via ambient `Net R`. |
| [`TcpStream`](#tcpstream) | Type | Connected TCP stream operating on buffers in region `R` via ambient `Net R`. |
| [`UdpPacket`](#udppacket) | Type | Datagram received from `UdpSocket.recvFrom`. |
| [`UdpSocket`](#udpsocket) | Type | Non-blocking UDP datagram socket operating on buffers in region `R` via ambient `Net R`. |
| [`addr`](#addr) | Constant |  |
| [`dns`](#dns-1) | Constant |  |
| [`hostDns`](#hostdns) | Function | Discharge ambient `Dns` using OS `getaddrinfo` when available, falling back automatically to the pure-Tess RFC 1035 + `/etc/hosts` + `/etc/resolv.conf` stub resolver (including Linux `--libc=none`). |
| [`hostNet`](#hostnet) | Function | Discharge ambient `Net R` against live host OS sockets via `tess_rt/net_*`. |
| [`memory`](#memory) | Constant |  |
| [`queryDnsServer`](#querydnsserver) | Function | Query a single DNS server over UDP (with TCP fallback on TC=1) using pure-Tess RFC 1035 framing. |
| [`resolveHost`](#resolvehost) | Function | Resolve `host` via ambient `Dns`, returning all resolved IP addresses in a newly allocated list in `R`. |
| [`types`](#types) | Constant |  |

## Effects

### `Dns`

```tess
Dns = effect
```

Ambient DNS hostname resolution capability.

**Operations**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `resolveRaw` | `fun HostBuf -> DnsResolveResult` | Resolve `host` into up to 16 IPv4/IPv6 addresses. |

### `Net`

```tess
Net = effect Region
```

Ambient non-blocking socket capability targeting buffer region `R`.

**Operations**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `socketRaw` | `fun U8, U8 -> NetOpenResult` | Open a new non-blocking socket (`family`: `4` or `6`, `kind`: `1` = TCP, `2` = UDP). |
| `closeRaw` | `fun SocketHandle -> ()` | Close a socket handle. |
| `bindRaw` | `fun SocketHandle, SocketAddr -> NetStatus` | Bind `h` to local socket address `addr`. |
| `listenRaw` | `fun SocketHandle, I32 -> NetStatus` | Mark TCP socket `h` as passive listening with `backlog`. |
| `acceptRaw` | `fun SocketHandle -> NetAcceptResult` | Accept one queued incoming TCP connection without blocking. |
| `connectRaw` | `fun SocketHandle, SocketAddr -> NetStatus` | Initiate a non-blocking connection to `addr`. |
| `connectStatusRaw` | `fun SocketHandle -> NetStatus` | Query asynchronous connect completion status (`SO_ERROR`). |
| `sendRaw` | `fun SocketHandle, str Self -> NetTransferResult` | Send bytes from `src` over connected socket `h`. |
| `recvRaw` | `fun SocketHandle, str Self -> NetTransferResult` | Receive bytes into `dst` from connected socket `h`. |
| `sendToRaw` | `fun SocketHandle, str Self, SocketAddr -> NetTransferResult` | Send a datagram from `src` to `addr` via UDP socket `h`. |
| `recvFromRaw` | `fun SocketHandle, str Self -> NetRecvFromResult` | Receive a datagram into `dst` and capture sender address via UDP socket `h`. |
| `shutdownRaw` | `fun SocketHandle, ShutdownHow -> NetStatus` | Shut down read and/or write half of connected socket `h`. |
| `localAddrRaw` | `fun SocketHandle -> NetAddrResult` | Query the bound local address of `h`. |
| `peerAddrRaw` | `fun SocketHandle -> NetAddrResult` | Query the connected peer address of `h`. |
| `setOptRaw` | `fun SocketHandle, SockOpt, I32 -> NetStatus` | Set a socket option on `h`. |
| `pollFdRaw` | `fun SocketHandle -> opt I32` | Return an OS pollable descriptor for `/async/waitReadable` & `/async/waitWritable`, or `null` for virtual handlers. |

## Types

### `AcceptedTcp`

```tess
AcceptedTcp : fun R: Region -> Type
```

Accepted TCP connection pair returned by `TcpListener.accept`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.stream` | `TcpStream R` | Connected client stream. |
| `.peer` | `SocketAddr` | Remote client socket address. |

### `DnsResolveResult`

```tess
DnsResolveResult = DnsResolveResult
```

Fixed-capacity result returned by `Dns.resolveRaw` (up to 16 IP addresses).

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.status` | `NetStatus` | Operation status code. |
| `.addrs` | `array 16 IpAddr` | Resolved IPv4/IPv6 addresses (`[0 ..< .count]`). |
| `.count` | `U8` | Number of valid addresses populated in `.addrs`. |

### `HostBuf`

```tess
HostBuf = newtype struct { .data: array 256 U8 = /op/repeat (array 256 U8) (array 1 U8 [/op/convert U8 0]) 256, .len: U16 = 0 }
```

Stack-allocated hostname buffer for region-agnostic `Dns` queries.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.data` | `array 256 U8` | UTF-8 / ASCII hostname bytes (up to 255 bytes). |
| `.len` | `U16` | Active hostname length in bytes. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `fromSlice` | `fun $Rh: Region, s: str Rh -> HostBuf with [/ctrl/Err, /mem/Read Rh]` | Copy hostname bytes from `s` into a `HostBuf`, failing with `'InvalidDnsName` if empty or `> 255` bytes. |
| `slice` | `fun $R: Region, self: ptr R HostBuf -> str R with [/mem/Read R]` | Borrow the active hostname bytes in region `R`. |

### `IpAddr`

```tess
IpAddr = newtype union [Attr tag enum { .v4, .v6 }] { .v4: IpV4, .v6: IpV6 }
```

Version-agnostic IP address (`IpV4` or `IpV6`).

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.v4` | `IpV4` | IPv4 address variant. |
| `.v6` | `IpV6` | IPv6 address variant. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `parse` | `fun $R: Region, s: str R -> opt IpAddr with [/mem/Read R]` | Parse either an IPv4 or IPv6 address literal. |
| `isV4` | `fun self: IpAddr -> Bool` | Return `true` if this address is IPv4. |
| `isV6` | `fun self: IpAddr -> Bool` | Return `true` if this address is IPv6. |
| `isLoopback` | `fun self: IpAddr -> Bool` | Return `true` if this address is loopback (`127.0.0.0/8` or `::1`). |
| `isPrivate` | `fun self: IpAddr -> Bool` | Return `true` if this address is private (RFC 1918 / RFC 4193). |
| `isLinkLocal` | `fun self: IpAddr -> Bool` | Return `true` if this address is link-local (`169.254.0.0/16` or `fe80::/10`). |
| `isUnspecified` | `fun self: IpAddr -> Bool` | Return `true` if this address is unspecified (`0.0.0.0` or `::`). |
| `isMulticast` | `fun self: IpAddr -> Bool` | Return `true` if this address is multicast. |
| `isGlobalUnicast` | `fun self: IpAddr -> Bool` | Return `true` if this address is globally routable unicast (safe against SSRF). |

### `IpNet`

```tess
IpNet = newtype struct { .addr: IpAddr, .prefix_len: U8 }
```

CIDR IP network range (`addr/prefix_len`) for allowlist and SSRF filtering.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.addr` | `IpAddr` | Base network address. |
| `.prefix_len` | `U8` | Prefix length in bits (`0..=32` for IPv4, `0..=128` for IPv6). |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `parse` | `fun $R: Region, s: str R -> opt IpNet with [/mem/Read R]` | Parse a CIDR prefix string (e.g. `10.0.0.0/8` or `fe80::/10`). |
| `contains` | `fun self: IpNet, ip: IpAddr -> Bool` | Return `true` if `ip` belongs to this CIDR range. |

### `IpV4`

```tess
IpV4 = newtype struct { .octets: array 4 U8 = array 4 U8 [0, 0, 0, 0] }
```

32-bit IPv4 address stored in network byte order (`a.b.c.d`).

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.octets` | `array 4 U8` | Four network-order octets. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun a: U8, b: U8, c: U8, d: U8 -> IpV4` | Construct an IPv4 address from four octets. |
| `localhost` | `IpV4` | Loopback IPv4 address (`127.0.0.1`). |
| `unspecified` | `IpV4` | Unspecified IPv4 address (`0.0.0.0`). |
| `broadcast` | `IpV4` | Limited broadcast IPv4 address (`255.255.255.255`). |
| `toU32` | `fun self: IpV4 -> U32` | Convert to a big-endian 32-bit integer value. |
| `fromU32` | `fun v: U32 -> IpV4` | Construct from a big-endian 32-bit integer value. |
| `isLoopback` | `fun self: IpV4 -> Bool` | Return `true` if this address is in `127.0.0.0/8`. |
| `isUnspecified` | `fun self: IpV4 -> Bool` | Return `true` if this address is `0.0.0.0` (or in `0.0.0.0/8`). |
| `isBroadcast` | `fun self: IpV4 -> Bool` | Return `true` if this address is `255.255.255.255`. |
| `isPrivate` | `fun self: IpV4 -> Bool` | Return `true` if this address is in RFC 1918 private ranges (`10/8`, `172.16/12`, `192.168/16`). |
| `isLinkLocal` | `fun self: IpV4 -> Bool` | Return `true` if this address is in `169.254.0.0/16` (link-local / cloud metadata). |
| `isCgnat` | `fun self: IpV4 -> Bool` | Return `true` if this address is in `100.64.0.0/10` (RFC 6598 CGNAT). |
| `isMulticast` | `fun self: IpV4 -> Bool` | Return `true` if this address is in `224.0.0.0/4` (multicast). |
| `isGlobalUnicast` | `fun self: IpV4 -> Bool` | Return `true` if this address is globally routable unicast (safe against SSRF to internal networks). |
| `parse` | `fun $R: Region, s: str R -> opt IpV4 with [/mem/Read R]` | Parse a strict dotted-quad IPv4 literal (rejecting leading zeros and trailing bytes). |

### `IpV6`

```tess
IpV6 = newtype struct { .octets: array 16 U8 = /op/repeat (array 16 U8) (array 1 U8 [/op/convert U8 0]) 16 }
```

128-bit IPv6 address stored in network byte order.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.octets` | `array 16 U8` | Sixteen network-order octets. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `localhost` | `IpV6` | Loopback IPv6 address (`::1`). |
| `unspecified` | `IpV6` | Unspecified IPv6 address (`::`). |
| `fromSegments` | `fun segs: array 8 U16 -> IpV6` | Construct an IPv6 address from eight 16-bit big-endian segments. |
| `segments` | `fun self: IpV6 -> array 8 U16` | Extract the eight 16-bit big-endian segments. |
| `isLoopback` | `fun self: IpV6 -> Bool` | Return `true` if this address is `::1`. |
| `isUnspecified` | `fun self: IpV6 -> Bool` | Return `true` if this address is `::`. |
| `isMulticast` | `fun self: IpV6 -> Bool` | Return `true` if this address is in `ff00::/8` (multicast). |
| `isUniqueLocal` | `fun self: IpV6 -> Bool` | Return `true` if this address is in `fc00::/7` (unique local). |
| `isLinkLocal` | `fun self: IpV6 -> Bool` | Return `true` if this address is in `fe80::/10` (link-local). |
| `toIpv4Mapped` | `fun self: IpV6 -> opt IpV4` | If this address is IPv4-mapped (`::ffff:a.b.c.d`), return the embedded `IpV4`. |
| `isPrivate` | `fun self: IpV6 -> Bool` | Return `true` if this address is private (ULA or private IPv4-mapped). |
| `isGlobalUnicast` | `fun self: IpV6 -> Bool` | Return `true` if this address is globally routable unicast (safe against SSRF). |
| `parse` | `fun $R: Region, s: str R -> opt IpV6 with [/mem/Read R]` | Parse an RFC 4291 / 5952 IPv6 address literal (supporting `::` compression and trailing IPv4). |

### `MemoryNet`

```tess
MemoryNet : fun R: Region -> Type
```

Freestanding virtual TCP/UDP/DNS network backed by memory in region `R`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.sockets` | `ArrayList R struct { .in_use: Bool = false, .family: U8 = 4, .kind: U8 = 1, .bound: Bool = false, .listening: Bool = false, .connected: Bool = false, .shut_read: Bool = false, .shut_write: Bool = false, .local_addr: SocketAddr = SocketAddr { .ip: /op/variant IpAddr v4 (IpV4 { .octets: array 4 U8 [0, 0, 0, 0] }), .port: 0, .scope_id: 0 }, .peer_addr: SocketAddr = SocketAddr { .ip: /op/variant IpAddr v4 (IpV4 { .octets: array 4 U8 [0, 0, 0, 0] }), .port: 0, .scope_id: 0 }, .peer_idx: I32 = -1, .rx_buf: ArrayList R U8 = ArrayList R U8 { .data: null, .count: 0, .capacity: 0 }, .rx_head: USize = 0, .accept_queue: ArrayList R I32 = ArrayList R I32 { .data: null, .count: 0, .capacity: 0 }, .udp_queue: ArrayList R struct { .peer: SocketAddr = SocketAddr { .ip: /op/variant IpAddr v4 (IpV4 { .octets: array 4 U8 [0, 0, 0, 0] }), .port: 0, .scope_id: 0 }, .data: ArrayList R U8 = ArrayList R U8 { .data: null, .count: 0, .capacity: 0 } } = ArrayList R struct { .peer: SocketAddr = SocketAddr { .ip: /op/variant IpAddr v4 (IpV4 { .octets: array 4 U8 [0, 0, 0, 0] }), .port: 0, .scope_id: 0 }, .data: ArrayList R U8 = ArrayList R U8 { .data: null, .count: 0, .capacity: 0 } } { .data: null, .count: 0, .capacity: 0 } }` | Virtual socket slot table. |
| `.dns_entries` | `ArrayList R struct { .host: ArrayList R U8 = ArrayList R U8 { .data: null, .count: 0, .capacity: 0 }, .ip: IpAddr = /op/variant IpAddr v4 (IpV4 { .octets: array 4 U8 [127, 0, 0, 1] }) }` | Mock DNS host-to-IP records. |
| `.next_ephemeral_port` | `U16` | Next ephemeral port number assigned on port-0 binds. |
| `.sim` | `NetSimConfig` | Optional UDP packet impairment simulation settings. |
| `.rng_state` | `U64` | Internal PRNG state for deterministic impairment simulation. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `MemoryNet R` | Create an empty `MemoryNet R` with no packet impairments. |
| `withSim` | `fun sim: NetSimConfig -> MemoryNet R` | Create a `MemoryNet R` with the given deterministic UDP impairment `sim` configuration. |
| `setSim` | `fun $Rs: Region, self: ptr Rs (MemoryNet R), sim: NetSimConfig -> () with [/mem/Write Rs, /mem/Read Rs]` | Update the UDP packet impairment simulation settings. |
| `addHost` | `fun $Rs: Region, self: ptr Rs (MemoryNet R), $Rh: Region, host: str Rh, ip: IpAddr -> () with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write Rs, /mem/Read Rs, /mem/Read Rh, Alloc R]` | Register a mock DNS record mapping `host` to `ip`. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (MemoryNet R) -> () with [/mem/Read R, /mem/Write R, /mem/Write Rs, /mem/Read Rs, Alloc R]` | Release all virtual sockets, queued buffers, and DNS records. |
| `run` | `fun $Rs: Region, self: ptr Rs (MemoryNet R), Rb: Region, $O: Type, $Rest: Row, body: (fun -> O with [Dns, Net Rb, ...Rest]) -> O with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write Rs, /mem/Read Rs, /mem/Read Rb, Alloc R, /mem/Write Rb, ...Rest]` | Run `body` discharging both `Net Rb` and `Dns` against this in-memory virtual network. |

### `NetAcceptResult`

```tess
NetAcceptResult = NetAcceptResult
```

Raw result returned by `Net.acceptRaw`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.status` | `NetStatus` | Operation status code (`.would_block` when no peer is queued). |
| `.handle` | `SocketHandle` | Accepted peer socket handle. |
| `.peer` | `SocketAddr` | Remote peer socket address. |

### `NetAddrResult`

```tess
NetAddrResult = NetAddrResult
```

Raw result returned by `Net.localAddrRaw` and `Net.peerAddrRaw`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.status` | `NetStatus` | Operation status code. |
| `.addr` | `SocketAddr` | Socket endpoint address (valid when `.status == .ok`). |

### `NetOpenResult`

```tess
NetOpenResult = NetOpenResult
```

Raw result returned by `Net.socketRaw`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.status` | `NetStatus` | Operation status code. |
| `.handle` | `SocketHandle` | Newly allocated socket handle (valid when `.status == .ok`). |

### `NetRecvFromResult`

```tess
NetRecvFromResult = NetRecvFromResult
```

Raw result returned by `Net.recvFromRaw`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.status` | `NetStatus` | Operation status code. |
| `.count` | `USize` | Number of datagram bytes copied into caller buffer. |
| `.peer` | `SocketAddr` | Sender's socket address. |

### `NetSimConfig`

```tess
NetSimConfig = NetSimConfig
```

Deterministic network impairment configuration for virtual UDP delivery in `MemoryNet`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.drop_permille` | `U32` | Drop probability in permille (`0..=1000`, e.g. `150` = 15% packet loss). |
| `.duplicate_permille` | `U32` | Duplicate probability in permille (`0..=1000`, e.g. `50` = 5% duplication). |
| `.reorder_permille` | `U32` | Reorder probability in permille (`0..=1000`, swaps adjacent queued datagrams). |
| `.seed` | `U64` | Deterministic PRNG seed used for impairment rolls. |

### `NetStatus`

```tess
NetStatus = NetStatus
```

Normalized status code returned by low-level `Net` and `Dns` operations.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.ok` |  | Operation completed successfully. |
| `.would_block` |  | Non-blocking operation would block or connect is still in progress. |
| `.conn_refused` |  | Remote peer refused the connection. |
| `.conn_reset` |  | Connection was reset or broken by peer. |
| `.timed_out` |  | Operation timed out. |
| `.addr_in_use` |  | Local address or port is already in use. |
| `.addr_not_avail` |  | Requested local address is not available on this host. |
| `.net_unreach` |  | Network or host is unreachable. |
| `.invalid_arg` |  | Invalid socket handle, address, or option argument. |
| `.io_error` |  | Unclassified OS or transport I/O error. |
| `.unsupported` |  | Operation is unsupported on the active target or handler. |

### `NetTransferResult`

```tess
NetTransferResult = NetTransferResult
```

Raw result returned by `Net.sendRaw`, `Net.recvRaw`, and `Net.sendToRaw`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.status` | `NetStatus` | Operation status code (`.would_block` when no bytes can transfer immediately). |
| `.count` | `USize` | Number of bytes transferred (`0` on `recvRaw` with `.ok` indicates orderly EOF). |

### `RawSockAddr`

```tess
RawSockAddr = RawSockAddr
```

Target-invariant 28-byte socket address wire layout shared with `tess_rt/net_*`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.family` | `U8` | Address family (`4` for IPv4, `6` for IPv6, `0` for unspecified). |
| `.pad` | `U8` | Padding byte reserved for alignment. |
| `.port` | `U16` | Transport port number in host byte order. |
| `.addr` | `array 16 U8` | Address octets (first 4 bytes for IPv4, all 16 bytes for IPv6). |
| `.scope_id` | `U32` | IPv6 interface scope identifier. |
| `.flowinfo` | `U32` | IPv6 flow label in host byte order. |

### `ShutdownHow`

```tess
ShutdownHow = ShutdownHow
```

Direction argument for `TcpStream.shutdown`.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.read` |  | Shut down further reads (`SHUT_RD`). |
| `.write` |  | Shut down further writes (`SHUT_WR`). |
| `.both` |  | Shut down both reads and writes (`SHUT_RDWR`). |

### `SockOpt`

```tess
SockOpt = SockOpt
```

Socket configuration option passed to `Net.setOptRaw`.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.reuse_addr` |  | Allow binding an address in `TIME_WAIT` (`SO_REUSEADDR`). |
| `.no_delay` |  | Disable Nagle's algorithm on TCP sockets (`TCP_NODELAY`). |
| `.keep_alive` |  | Enable TCP keep-alive probes (`SO_KEEPALIVE`). |
| `.broadcast` |  | Permit UDP broadcast datagrams (`SO_BROADCAST`). |
| `.ipv6_only` |  | Restrict IPv6 sockets to IPv6 traffic only (`IPV6_V6ONLY`). |
| `.rcv_buf` |  | OS receive buffer size hint in bytes (`SO_RCVBUF`). |
| `.snd_buf` |  | OS send buffer size hint in bytes (`SO_SNDBUF`). |
| `.ttl` |  | IPv4 time-to-live hop limit (`IP_TTL`). |

### `SocketAddr`

```tess
SocketAddr = newtype struct { .ip: IpAddr = /op/variant IpAddr v4 (IpV4 { .octets: array 4 U8 [0, 0, 0, 0] }), .port: U16 = 0, .scope_id: U32 = 0 }
```

IP socket endpoint combining an `IpAddr`, TCP/UDP `port`, and optional IPv6 `scope_id`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.ip` | `IpAddr` | IP address component. |
| `.port` | `U16` | Port number (`0` requests an ephemeral OS-assigned port on `bind`). |
| `.scope_id` | `U32` | IPv6 interface scope identifier (`0` for IPv4 or global IPv6). |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `v4` | `fun a: U8, b: U8, c: U8, d: U8, port: U16 -> SocketAddr` | Construct an IPv4 socket address. |
| `v6` | `fun ip: IpV6, port: U16, scope_id: U32 -> SocketAddr` | Construct an IPv6 socket address. |
| `localhostV4` | `fun port: U16 -> SocketAddr` | Construct `127.0.0.1:port`. |
| `localhostV6` | `fun port: U16 -> SocketAddr` | Construct `[::1]:port`. |
| `parse` | `fun $R: Region, s: str R -> opt SocketAddr with [/mem/Read R]` | Parse `a.b.c.d:port` or `[ipv6]:port`. |
| `toRaw` | `fun self: SocketAddr -> RawSockAddr` | Encode this socket address into the target-invariant 28-byte runtime `RawSockAddr`. |
| `fromRaw` | `fun raw: RawSockAddr -> opt SocketAddr` | Decode a runtime `RawSockAddr` into a `SocketAddr`. |

### `SocketHandle`

```tess
SocketHandle = newtype I32
```

Opaque socket handle managed by an ambient `Net` handler.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `invalid` | `SocketHandle` | Sentinel invalid socket handle (`-1`). |
| `isValid` | `fun self: SocketHandle -> Bool` | Return `true` if this handle refers to an open socket (`>= 0`). |

### `TcpListener`

```tess
TcpListener : fun R: Region -> Type
```

Listening TCP server socket operating via ambient `Net R`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.handle` | `SocketHandle` | Underlying listening socket handle. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `bind` | `fun bind_addr: SocketAddr, backlog: I32 -> TcpListener R with [/ctrl/Err, Net R]` | Bind and listen on `bind_addr` with `SO_REUSEADDR` enabled (use port `0` for an ephemeral port). |
| `tryAccept` | `fun $Rs: Region, self: ptr Rs (TcpListener R) -> opt struct { .stream: TcpStream R, .peer: SocketAddr } with [/ctrl/Err, /mem/Read Rs, Net R]` | Non-blocking accept; returns `null` if no client connection is waiting. |
| `accept` | `fun $Rs: Region, self: ptr Rs (TcpListener R) -> struct { .stream: TcpStream R, .peer: SocketAddr } with [/host/Interop, /ctrl/Err, /mem/Read Rs, Net R]` | Blocking accept of the next incoming TCP client connection. |
| `acceptAsync` | `fun $Rs: Region, self: ptr Rs (TcpListener R) -> struct { .stream: TcpStream R, .peer: SocketAddr } with [/ctrl/Err, /mem/Read Rs, Async, Net R]` | Cooperative `/async/Async` accept of the next incoming TCP client connection. |
| `localAddr` | `fun $Rs: Region, self: ptr Rs (TcpListener R) -> SocketAddr with [/ctrl/Err, /mem/Read Rs, Net R]` | Return the bound local socket address (useful after binding to port `0`). |
| `close` | `fun $Rs: Region, self: ptr Rs (TcpListener R) -> () with [/mem/Write Rs, /mem/Read Rs, Net R]` | Close the listening socket. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (TcpListener R) -> () with [/mem/Write Rs, /mem/Read Rs, Net R]` | Alias for `close`. |

### `TcpStream`

```tess
TcpStream : fun R: Region -> Type
```

Connected TCP stream operating on buffers in region `R` via ambient `Net R`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.handle` | `SocketHandle` | Underlying socket handle (`SocketHandle.invalid` after close). |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `fromHandle` | `fun h: SocketHandle -> TcpStream R` | Wrap an already-connected socket handle. |
| `handle` | `fun $Rs: Region, self: ptr Rs (TcpStream R) -> SocketHandle with [/mem/Read Rs]` | Underlying socket handle (`SocketHandle.invalid` after close). |
| `connect` | `fun target: SocketAddr -> TcpStream R with [/host/Interop, /ctrl/Err, Net R]` | Establish a TCP connection to `addr` (blocking until connected or error). |
| `connectAsync` | `fun target: SocketAddr -> TcpStream R with [/ctrl/Err, Async, Net R]` | Establish a TCP connection to `addr` cooperatively under `/async/Async`. |
| `connectHost` | `fun $Rh: Region, host: str Rh, port: U16 -> TcpStream R with [/host/Interop, /ctrl/Err, /mem/Read Rh, Dns, Net R]` | Resolve `host` via ambient `Dns` and connect to the first reachable address on `port`. |
| `tryRead` | `fun $Rs: Region, self: ptr Rs (TcpStream R), dst: str R -> opt USize with [/ctrl/Err, /mem/Read Rs, Net R]` | Non-blocking read into `dst`; returns `null` if no bytes are currently ready, `0` on EOF. |
| `tryWrite` | `fun $Rs: Region, self: ptr Rs (TcpStream R), src: str R -> opt USize with [/ctrl/Err, /mem/Read Rs, Net R]` | Non-blocking write from `src`; returns `null` if the send buffer is currently full. |
| `read` | `fun $Rs: Region, self: ptr Rs (TcpStream R), dst: str R -> USize with [/host/Interop, /ctrl/Err, /mem/Read Rs, Net R]` | Blocking read into `dst` (returns `0` on orderly EOF). |
| `readAsync` | `fun $Rs: Region, self: ptr Rs (TcpStream R), dst: str R -> USize with [/ctrl/Err, /mem/Read Rs, Async, Net R]` | Cooperative `/async/Async` read into `dst` (returns `0` on orderly EOF). |
| `readExact` | `fun $Rs: Region, self: ptr Rs (TcpStream R), dst: str R -> Bool with [/host/Interop, /ctrl/Err, /mem/Read Rs, Net R]` | Blocking read until `dst` is completely filled; returns `false` on premature EOF. |
| `readExactAsync` | `fun $Rs: Region, self: ptr Rs (TcpStream R), dst: str R -> Bool with [/ctrl/Err, /mem/Read Rs, Async, Net R]` | Cooperative `/async/Async` read until `dst` is completely filled; returns `false` on premature EOF. |
| `write` | `fun $Rs: Region, self: ptr Rs (TcpStream R), src: str R -> USize with [/host/Interop, /ctrl/Err, /mem/Read Rs, Net R]` | Blocking write of `src`, returning bytes written. |
| `writeAsync` | `fun $Rs: Region, self: ptr Rs (TcpStream R), src: str R -> USize with [/ctrl/Err, /mem/Read Rs, Async, Net R]` | Cooperative `/async/Async` write of `src`, returning bytes written. |
| `writeAll` | `fun $Rs: Region, self: ptr Rs (TcpStream R), src: str R -> () with [/host/Interop, /ctrl/Err, /mem/Read Rs, Net R]` | Blocking write of every byte in `src`. |
| `writeAllAsync` | `fun $Rs: Region, self: ptr Rs (TcpStream R), src: str R -> () with [/ctrl/Err, /mem/Read Rs, Async, Net R]` | Cooperative `/async/Async` write of every byte in `src`. |
| `writeBytes` | `fun $Rs: Region, self: ptr Rs (TcpStream R), $Rd: Region, data: str Rd -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read Rs, /mem/Read Rd, Alloc R, Net R]` | Write bytes from any region `Rd` (such as `'Constant` string literals) using a temporary buffer in `R`. |
| `shutdown` | `fun $Rs: Region, self: ptr Rs (TcpStream R), how: ShutdownHow -> () with [/ctrl/Err, /mem/Read Rs, Net R]` | Shut down read and/or write halves of this TCP stream. |
| `setNoDelay` | `fun $Rs: Region, self: ptr Rs (TcpStream R), enabled: Bool -> () with [/ctrl/Err, /mem/Read Rs, Net R]` | Enable or disable `TCP_NODELAY`. |
| `setKeepAlive` | `fun $Rs: Region, self: ptr Rs (TcpStream R), enabled: Bool -> () with [/ctrl/Err, /mem/Read Rs, Net R]` | Enable or disable `SO_KEEPALIVE`. |
| `localAddr` | `fun $Rs: Region, self: ptr Rs (TcpStream R) -> SocketAddr with [/ctrl/Err, /mem/Read Rs, Net R]` | Return the local bound socket address. |
| `peerAddr` | `fun $Rs: Region, self: ptr Rs (TcpStream R) -> SocketAddr with [/ctrl/Err, /mem/Read Rs, Net R]` | Return the connected peer socket address. |
| `close` | `fun $Rs: Region, self: ptr Rs (TcpStream R) -> () with [/mem/Write Rs, /mem/Read Rs, Net R]` | Close the underlying TCP socket if still open. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (TcpStream R) -> () with [/mem/Write Rs, /mem/Read Rs, Net R]` | Alias for `close`. |
| `runIn` | `fun $Rs: Region, self: ptr Rs (TcpStream R), erase Tag: Symbol, $O: Type, $Rest: Row, body: (fun -> O with [In Tag, ...Rest]) -> O with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read Rs, Alloc R, Net R, ...Rest]` | Discharge ambient `/io/In Tag` by reading from this `TcpStream`. |
| `runOut` | `fun $Rs: Region, self: ptr Rs (TcpStream R), erase Tag: Symbol, $O: Type, $Rest: Row, body: (fun -> O with [Out Tag, ...Rest]) -> O with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read Rs, Alloc R, Net R, ...Rest]` | Discharge ambient `/io/Out Tag` by writing to this `TcpStream`. |

### `UdpPacket`

```tess
UdpPacket = UdpPacket
```

Datagram received from `UdpSocket.recvFrom`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.len` | `USize` | Number of datagram payload bytes written to caller buffer. |
| `.peer` | `SocketAddr` | Remote sender's socket address. |

### `UdpSocket`

```tess
UdpSocket : fun R: Region -> Type
```

Non-blocking UDP datagram socket operating on buffers in region `R` via ambient `Net R`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.handle` | `SocketHandle` | Underlying UDP socket handle. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `bind` | `fun bind_addr: SocketAddr -> UdpSocket R with [/ctrl/Err, Net R]` | Open and bind a UDP socket on `bind_addr` (use port `0` for an ephemeral port). |
| `connect` | `fun $Rs: Region, self: ptr Rs (UdpSocket R), peer: SocketAddr -> () with [/ctrl/Err, /mem/Read Rs, Net R]` | Associate a default remote peer address with this UDP socket. |
| `trySendTo` | `fun $Rs: Region, self: ptr Rs (UdpSocket R), src: str R, target: SocketAddr -> opt USize with [/ctrl/Err, /mem/Read Rs, Net R]` | Non-blocking datagram send to `target`; returns `null` if send buffer is full. |
| `tryRecvFrom` | `fun $Rs: Region, self: ptr Rs (UdpSocket R), dst: str R -> opt UdpPacket with [/ctrl/Err, /mem/Read Rs, Net R]` | Non-blocking datagram receive into `dst`; returns `null` if no datagram is queued. |
| `sendTo` | `fun $Rs: Region, self: ptr Rs (UdpSocket R), src: str R, target: SocketAddr -> USize with [/host/Interop, /ctrl/Err, /mem/Read Rs, Net R]` | Blocking datagram send to `target`. |
| `sendToAsync` | `fun $Rs: Region, self: ptr Rs (UdpSocket R), src: str R, target: SocketAddr -> USize with [/ctrl/Err, /mem/Read Rs, Async, Net R]` | Cooperative `/async/Async` datagram send to `target`. |
| `recvFrom` | `fun $Rs: Region, self: ptr Rs (UdpSocket R), dst: str R -> UdpPacket with [/host/Interop, /ctrl/Err, /mem/Read Rs, Net R]` | Blocking datagram receive into `dst`. |
| `recvFromAsync` | `fun $Rs: Region, self: ptr Rs (UdpSocket R), dst: str R -> UdpPacket with [/ctrl/Err, /mem/Read Rs, Async, Net R]` | Cooperative `/async/Async` datagram receive into `dst`. |
| `send` | `fun $Rs: Region, self: ptr Rs (UdpSocket R), src: str R -> USize with [/host/Interop, /ctrl/Err, /mem/Read Rs, Net R]` | Blocking send to the previously `connect`-ed remote peer. |
| `recv` | `fun $Rs: Region, self: ptr Rs (UdpSocket R), dst: str R -> USize with [/host/Interop, /ctrl/Err, /mem/Read Rs, Net R]` | Blocking receive from the previously `connect`-ed remote peer. |
| `setBroadcast` | `fun $Rs: Region, self: ptr Rs (UdpSocket R), enabled: Bool -> () with [/ctrl/Err, /mem/Read Rs, Net R]` | Enable or disable `SO_BROADCAST`. |
| `localAddr` | `fun $Rs: Region, self: ptr Rs (UdpSocket R) -> SocketAddr with [/ctrl/Err, /mem/Read Rs, Net R]` | Return the bound local socket address. |
| `close` | `fun $Rs: Region, self: ptr Rs (UdpSocket R) -> () with [/mem/Write Rs, /mem/Read Rs, Net R]` | Close the UDP socket. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (UdpSocket R) -> () with [/mem/Write Rs, /mem/Read Rs, Net R]` | Alias for `close`. |

## Constants

### `addr`

```tess
addr : Module
```

### `dns`

```tess
dns : Module
```

### `memory`

```tess
memory : Module
```

### `types`

```tess
types : Module
```

## Functions

### `hostDns`

```tess
hostDns : fun $O: Type, $Rest: Row, body: (fun -> O with [Dns, ...Rest]) -> O
    with [/host/Interop, ...Rest]
```

Discharge ambient `Dns` using OS `getaddrinfo` when available, falling back automatically to the
pure-Tess RFC 1035 + `/etc/hosts` + `/etc/resolv.conf` stub resolver (including Linux `--libc=none`).

### `hostNet`

```tess
hostNet : fun
    R: Region
    $O: Type
    $Rest: Row
    body: (fun -> O with [Net R, ...Rest])
-> O
    with [/host/Interop, /mem/Write R, /mem/Read R, ...Rest]
```

Discharge ambient `Net R` against live host OS sockets via `tess_rt/net_*`.

### `queryDnsServer`

```tess
queryDnsServer : fun
    R: Region
    server: SocketAddr
    $Rh: Region
    host: str Rh
    qtype: U16
    tx_id: U16
    timeout_ms: I64 = 2000
-> DnsReply R
    with [
        /host/Interop
        /ctrl/Err
        /mem/Write R
        /mem/Read R
        /mem/Read Rh
        Alloc R
        Net R
    ]
```

Query a single DNS server over UDP (with TCP fallback on TC=1) using pure-Tess RFC 1035 framing.

### `resolveHost`

```tess
resolveHost : fun R: Region, $Rh: Region, host: str Rh -> ArrayList R IpAddr
    with [/ctrl/Err, /mem/Write R, /mem/Read R, /mem/Read Rh, Alloc R, Dns]
```

Resolve `host` via ambient `Dns`, returning all resolved IP addresses in a newly allocated list in `R`.


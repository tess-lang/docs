# Module `/tls`

Freestanding pure-Tess RFC 8446 TLS 1.3 client & server, ASN.1 DER, and X.509 v3 verifier (`/tls/*`).

| Item | Kind | Summary |
| --- | --- | --- |
| [`CertSigAlg`](#certsigalg) | Type | Signature algorithm parsed from an X.509 `AlgorithmIdentifier`. |
| [`Certificate`](#certificate) | Type | Parsed zero-copy X.509 v3 certificate referencing DER bytes in region `R`. |
| [`CipherSuite`](#ciphersuite) | Type | Negotiated TLS 1.3 cipher suite. |
| [`ClientConfig`](#clientconfig) | Type | Configuration for initiating a TLS 1.3 client connection. |
| [`DerElem`](#derelem) | Type | Decoded DER TLV element borrowing zero-copy slices from the underlying buffer `R`. |
| [`DerReader`](#derreader) | Type | Stateful strict DER reader cursor over a byte slice in region `R`. |
| [`PrivateKey`](#privatekey) | Type | Parsed PKCS#8 private key supported by the pure-Tess TLS 1.3 server (`Ed25519` or `P-256`). |
| [`PublicKey`](#publickey) | Type | Parsed subject public key inside an X.509 certificate. |
| [`ServerConfig`](#serverconfig) | Type | Configuration for accepting TLS 1.3 connections as a server. |
| [`TlsStream`](#tlsstream) | Type | Encrypted RFC 8446 TLS 1.3 stream wrapping a `/net/TcpStream R`. |
| [`TrustStore`](#truststore) | Type | Collection of trusted DER root CA certificates stored in region `R`. |
| [`der`](#der) | Constant |  |
| [`handshake`](#handshake) | Constant |  |
| [`parseCertificate`](#parsecertificate) | Function | Parse a single DER-encoded X.509 v3 certificate in region `R`. |
| [`parsePrivateKeyDer`](#parseprivatekeyder) | Function | Parse a DER PKCS#8 `PrivateKeyInfo` (or SEC1 `ECPrivateKey`) into a `PrivateKey`. |
| [`record`](#record) | Constant |  |
| [`x509`](#x509) | Constant |  |

## Types

### `CertSigAlg`

```tess
CertSigAlg = CertSigAlg
```

Signature algorithm parsed from an X.509 `AlgorithmIdentifier`.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.rsa_pkcs1_sha256` |  |  |
| `.rsa_pkcs1_sha384` |  |  |
| `.rsa_pkcs1_sha512` |  |  |
| `.rsa_pss_sha256` |  |  |
| `.rsa_pss_sha384` |  |  |
| `.rsa_pss_sha512` |  |  |
| `.ecdsa_p256_sha256` |  |  |
| `.ecdsa_p384_sha384` |  |  |
| `.ed25519` |  |  |
| `.unsupported` |  |  |

### `Certificate`

```tess
Certificate : fun R: Region -> Type
```

Parsed zero-copy X.509 v3 certificate referencing DER bytes in region `R`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.tbs_raw` | `str R` | Raw TBSCertificate DER bytes covered by the issuer's signature. |
| `.issuer_raw` | `str R` | Raw DER `issuer` Name TLV bytes (used for parent matching). |
| `.subject_raw` | `str R` | Raw DER `subject` Name TLV bytes. |
| `.not_before` | `I64` | Validity start timestamp in Unix epoch seconds. |
| `.not_after` | `I64` | Validity end timestamp in Unix epoch seconds. |
| `.pub_key` | `union [Attr tag enum { .rsa, .ecdsa_p256, .ecdsa_p384, .ed25519 }] { .rsa: struct { .n: str R, .e: str R }, .ecdsa_p256: str R, .ecdsa_p384: str R, .ed25519: str R }` | Parsed subject public key. |
| `.sig_alg` | `CertSigAlg` | Outer certificate signature algorithm. |
| `.sig_bytes` | `str R` | Raw signature bytes (from outer BIT STRING). |
| `.is_ca` | `Bool` | `true` if `BasicConstraints.cA == TRUE`. |
| `.path_len` | `opt U32` | Optional `BasicConstraints.pathLenConstraint`. |
| `.has_key_usage` | `Bool` | `true` if `KeyUsage` extension was present. |
| `.key_cert_sign` | `Bool` | `true` if `KeyUsage.keyCertSign` bit is set. |
| `.has_eku` | `Bool` | `true` if `ExtendedKeyUsage` extension was present. |
| `.eku_server_auth` | `Bool` | `true` if `id-kp-serverAuth` was present in `ExtendedKeyUsage`. |
| `.san_der` | `str R` | Raw DER `SubjectAlternativeName` extension SEQUENCE body (empty if absent). |

### `CipherSuite`

```tess
CipherSuite = newtype enum { .aes_128_gcm_sha256, .aes_256_gcm_sha384, .chacha20_poly1305_sha256 }
```

Negotiated TLS 1.3 cipher suite.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.aes_128_gcm_sha256` |  | `TLS_AES_128_GCM_SHA256` (`0x1301`). |
| `.aes_256_gcm_sha384` |  | `TLS_AES_256_GCM_SHA384` (`0x1302`). |
| `.chacha20_poly1305_sha256` |  | `TLS_CHACHA20_POLY1305_SHA256` (`0x1303`). |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `fromCode` | `fun code: U16 -> opt CipherSuite` | Decode a 16-bit TLS cipher suite wire code. |
| `toCode` | `fun self: CipherSuite -> U16` | Encode as its 16-bit wire code. |
| `hashLen` | `fun self: CipherSuite -> USize` | Hash digest length in bytes (`32` for SHA-256 suites, `48` for SHA-384). |
| `keyLen` | `fun self: CipherSuite -> USize` | AEAD key length in bytes (`16` for AES-128, `32` for AES-256 and ChaCha20). |
| `isSha384` | `fun self: CipherSuite -> Bool` | Return `true` if this suite uses SHA-384. |

### `ClientConfig`

```tess
ClientConfig : fun Rp: Region, Rt: Region, Rn: Region -> Type
```

Configuration for initiating a TLS 1.3 client connection.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.server_name` | `str Rn` | Target DNS hostname or IP address for SNI and SAN verification. |
| `.alpn` | `str 'Constant` | Optional ALPN protocol identifier (e.g. `"http/1.1"`). |
| `.trust_store` | `opt ptr Rp (TrustStore Rt)` | Trusted root CA certificate store (`null` disables verification only if `.insecure_skip_verify = true`). |
| `.insecure_skip_verify` | `Bool` | Explicit opt-in to skip X.509 certificate verification (testing/dev only). |

### `DerElem`

```tess
DerElem : fun R: Region -> Type
```

Decoded DER TLV element borrowing zero-copy slices from the underlying buffer `R`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.tag` | `U8` | Raw DER tag octet. |
| `.raw` | `str R` | Complete TLV slice including tag and length bytes. |
| `.val_bytes` | `str R` | Payload value bytes (excluding tag and length header). |

### `DerReader`

```tess
DerReader : fun R: Region -> Type
```

Stateful strict DER reader cursor over a byte slice in region `R`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.src` | `str R` | Underlying DER byte slice. |
| `.pos` | `USize` | Current byte offset within `.src`. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun src: str R -> DerReader R` | Initialize a DER reader at offset 0 of `src`. |
| `isEmpty` | `fun $Rs: Region, self: ptr Rs (DerReader R) -> Bool with [/mem/Read Rs]` | Return `true` when all bytes have been consumed. |
| `remaining` | `fun $Rs: Region, self: ptr Rs (DerReader R) -> str R with [/mem/Read Rs]` | Return the unread remainder slice. |
| `peekTag` | `fun $Rs: Region, self: ptr Rs (DerReader R) -> opt U8 with [/mem/Read R, /mem/Read Rs]` | Peek the next DER tag byte without advancing, or `null` at EOF. |
| `next` | `fun $Rs: Region, self: ptr Rs (DerReader R) -> struct { .tag: U8 = 0, .raw: str R, .val_bytes: str R } with [/ctrl/Err, /mem/Read R, /mem/Write Rs, /mem/Read Rs]` | Read one strict TLV element, validating canonical definite-length DER encoding. |
| `expect` | `fun $Rs: Region, self: ptr Rs (DerReader R), expected_tag: U8 -> struct { .tag: U8 = 0, .raw: str R, .val_bytes: str R } with [/ctrl/Err, /mem/Read R, /mem/Write Rs, /mem/Read Rs]` | Read one element and verify its tag equals `expected_tag`. |
| `readSeq` | `fun $Rs: Region, self: ptr Rs (DerReader R) -> DerReader R with [/ctrl/Err, /mem/Read R, /mem/Write Rs, /mem/Read Rs]` | Read a `SEQUENCE` element and return a nested `DerReader R` over its body. |
| `readOptTag` | `fun $Rs: Region, self: ptr Rs (DerReader R), tag: U8 -> opt struct { .tag: U8 = 0, .raw: str R, .val_bytes: str R } with [/ctrl/Err, /mem/Read R, /mem/Write Rs, /mem/Read Rs]` | Read an optional context-specific element with exact tag byte `tag`, returning `null` if absent. |
| `readBitString` | `fun $Rs: Region, self: ptr Rs (DerReader R) -> str R with [/ctrl/Err, /mem/Read R, /mem/Write Rs, /mem/Read Rs]` | Read a `BIT STRING` with 0 unused trailing bits and return its inner byte slice. |
| `readUintBytes` | `fun $Rs: Region, self: ptr Rs (DerReader R) -> str R with [/ctrl/Err, /mem/Read R, /mem/Write Rs, /mem/Read Rs]` | Read an unsigned positive `INTEGER` as big-endian magnitude bytes (stripping a single canonical `0x00` sign byte). |
| `readU64` | `fun $Rs: Region, self: ptr Rs (DerReader R) -> U64 with [/ctrl/Err, /mem/Read R, /mem/Write Rs, /mem/Read Rs]` | Read a non-negative `INTEGER` fitting into `U64`. |

### `PrivateKey`

```tess
PrivateKey = PrivateKey
```

Parsed PKCS#8 private key supported by the pure-Tess TLS 1.3 server (`Ed25519` or `P-256`).

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.ed25519` | `array 32 U8` | 32-byte Ed25519 private seed. |
| `.ecdsa_p256` | `array 32 U8` | 32-byte big-endian NIST P-256 private scalar. |

### `PublicKey`

```tess
PublicKey : fun R: Region -> Type
```

Parsed subject public key inside an X.509 certificate.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.rsa` | `struct { .n: str R, .e: str R }` | RSA public key (`modulus`, `exponent` big-endian unsigned bytes). |
| `.ecdsa_p256` | `str R` | NIST P-256 uncompressed SEC1 public key (65 bytes). |
| `.ecdsa_p384` | `str R` | NIST P-384 uncompressed SEC1 public key (97 bytes). |
| `.ed25519` | `str R` | Ed25519 32-byte public key. |

### `ServerConfig`

```tess
ServerConfig : fun Rc: Region, Rd: Region -> Type
```

Configuration for accepting TLS 1.3 connections as a server.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.certs_der` | `ptr Rc slice str Rd` | Server DER certificate chain (`[0]` is leaf certificate). |
| `.private_key` | `PrivateKey` | Server private key matching `certs_der[0]` (`Ed25519` or `P-256`). |

### `TlsStream`

```tess
TlsStream : fun R: Region -> Type
```

Encrypted RFC 8446 TLS 1.3 stream wrapping a `/net/TcpStream R`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.tcp` | `TcpStream R` |  |
| `.suite` | `CipherSuite` |  |
| `.tx` | `TrafficCipher` |  |
| `.rx` | `TrafficCipher` |  |
| `.hs_buf` | `ArrayList R U8` |  |
| `.hs_pos` | `USize` |  |
| `.app_buf` | `ArrayList R U8` |  |
| `.app_pos` | `USize` |  |
| `.eof` | `Bool` |  |
| `.closed` | `Bool` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `cipherSuite` | `fun $Rs: Region, self: ptr Rs (TlsStream R) -> CipherSuite with [/mem/Read Rs]` | Return the negotiated TLS 1.3 cipher suite. |
| `connect` | `fun tcp: TcpStream R, $Rp: Region, $Rt: Region, $Rn: Region, cfg: struct { .server_name: str Rn, .alpn: str 'Constant = "", .trust_store: opt ptr Rp (TrustStore Rt) = null, .insecure_skip_verify: Bool = false } -> TlsStream R with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read Rn, /mem/Read Rp, /mem/Read Rt, Alloc R, WallClock, Random, Net R]` | Perform a TLS 1.3 client handshake over an already-connected `TcpStream R`. |
| `accept` | `fun tcp: TcpStream R, $Rc: Region, $Rd: Region, cfg: struct { .certs_der: ptr Rc slice str Rd, .private_key: PrivateKey } -> TlsStream R with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read Rc, /mem/Read Rd, Alloc R, Random, Net R]` | Accept an incoming TLS 1.3 client handshake over an already-accepted `TcpStream R`. |
| `read` | `fun $Rs: Region, self: ptr Rs (TlsStream R), $Rd: Region, dst: str Rd -> USize with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write Rs, /mem/Read Rs, Alloc R, /mem/Write Rd, Net R]` | Read decrypted application data into `dst` (returns `0` on clean EOF / `close_notify`). |
| `readExact` | `fun $Rs: Region, self: ptr Rs (TlsStream R), $Rd: Region, dst: str Rd -> Bool with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write Rs, /mem/Read Rs, Alloc R, /mem/Write Rd, Net R]` | Read exact `dst.len` decrypted bytes; returns `false` on EOF. |
| `writeAll` | `fun $Rs: Region, self: ptr Rs (TlsStream R), $Rp: Region, src: str Rp -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write Rs, /mem/Read Rs, /mem/Read Rp, Alloc R, Net R]` | Encrypt and send all bytes of `src` (fragmenting automatically into 16 KiB TLS records). |
| `close` | `fun $Rs: Region, self: ptr Rs (TlsStream R) -> () with [/host/Interop, /mem/Read R, /mem/Write R, /mem/Write Rs, /mem/Read Rs, Alloc R, Net R]` | Send a TLS `close_notify` alert, wipe traffic keys, and close the underlying TCP socket. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (TlsStream R) -> () with [/mem/Write Rs, /mem/Read Rs, Alloc R, Net R]` | Release all buffers, zero keys, and close the connection. |

### `TrustStore`

```tess
TrustStore : fun R: Region -> Type
```

Collection of trusted DER root CA certificates stored in region `R`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.roots` | `ArrayList R (ArrayList R U8)` | Owned DER-encoded trusted root certificates. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `TrustStore R` | Create an empty trust store. |
| `deinit` | `fun $Rs: Region, self: ptr Rs (TrustStore R) -> () with [/mem/Read R, /mem/Write R, /mem/Write Rs, /mem/Read Rs, Alloc R]` | Free all stored root certificates. |
| `len` | `fun $Rs: Region, self: ptr Rs (TrustStore R) -> USize with [/mem/Read Rs]` | Return the number of loaded trusted root certificates. |
| `addDer` | `fun $Rs: Region, self: ptr Rs (TrustStore R), $Rd: Region, der_bytes: str Rd -> () with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write Rs, /mem/Read Rs, /mem/Read Rd, Alloc R]` | Add a single DER-encoded root CA certificate to this store. |
| `loadPem` | `fun $Rs: Region, self: ptr Rs (TrustStore R), $Rp: Region, pem_bytes: str Rp -> USize with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write Rs, /mem/Read Rs, /mem/Read Rp, Alloc R]` | Parse all `CERTIFICATE` blocks from a PEM bundle and add them to this store. |
| `loadSystemRoots` | `fun $Rs: Region, self: ptr Rs (TrustStore R) -> USize with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Write Rs, /mem/Read Rs, Alloc R, FsRead R]` | Load the host OS root CA trust store (`$SSL_CERT_FILE`, Linux/macOS PEM bundles, or Windows `crypt32.dll`). |
| `verifyChain` | `fun $Rs: Region, self: ptr Rs (TrustStore R), $Rc: Region, $Rd: Region, chain_der: ptr Rc slice str Rd, $Rn: Region, server_name: str Rn, now_unix_sec: I64 -> struct { .tbs_raw: str Rd, .issuer_raw: str Rd, .subject_raw: str Rd, .not_before: I64 = 0, .not_after: I64 = 0, .pub_key: union [Attr tag enum { .rsa, .ecdsa_p256, .ecdsa_p384, .ed25519 }] { .rsa: struct { .n: str Rd, .e: str Rd }, .ecdsa_p256: str Rd, .ecdsa_p384: str Rd, .ed25519: str Rd }, .sig_alg: CertSigAlg = .unsupported, .sig_bytes: str Rd, .is_ca: Bool = false, .path_len: opt U32 = null, .has_key_usage: Bool = false, .key_cert_sign: Bool = false, .has_eku: Bool = false, .eku_server_auth: Bool = false, .san_der: str Rd } with [/ctrl/Err, /mem/Read R, /mem/Read Rd, /mem/Read Rs, /mem/Read Rc, /mem/Read Rn]` | Verify a server certificate chain (`chain_der[0]` is leaf, followed by intermediates) against `server_name` and `now_unix_sec`, returning the validated leaf certificate. |

## Constants

### `der`

```tess
der : Module
```

### `handshake`

```tess
handshake : Module
```

### `record`

```tess
record : Module
```

### `x509`

```tess
x509 : Module
```

## Functions

### `parseCertificate`

```tess
parseCertificate : fun
    $R: Region
    der_bytes: str R
-> struct { .tbs_raw: str R, .issuer_raw: str R, .subject_raw: str R, .not_before: I64 = 0, .not_after: I64 = 0, .pub_key: union [Attr tag enum { .rsa, .ecdsa_p256, .ecdsa_p384, .ed25519 }] { .rsa: struct { .n: str R, .e: str R }, .ecdsa_p256: str R, .ecdsa_p384: str R, .ed25519: str R }, .sig_alg: CertSigAlg = .unsupported, .sig_bytes: str R, .is_ca: Bool = false, .path_len: opt U32 = null, .has_key_usage: Bool = false, .key_cert_sign: Bool = false, .has_eku: Bool = false, .eku_server_auth: Bool = false, .san_der: str R }
    with [/ctrl/Err, /mem/Read R]
```

Parse a single DER-encoded X.509 v3 certificate in region `R`.

### `parsePrivateKeyDer`

```tess
parsePrivateKeyDer : fun $R: Region, der_bytes: str R -> PrivateKey
    with [/ctrl/Err, /mem/Read R]
```

Parse a DER PKCS#8 `PrivateKeyInfo` (or SEC1 `ECPrivateKey`) into a `PrivateKey`.


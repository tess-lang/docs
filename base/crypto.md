# Module `/crypto`

Freestanding pure-Tess cryptographic primitives (`/crypto/*`).

Provides constant-time primitives (`ctEq`, `secureZero`), CSPRNG (`Random`, `hostRandom`, `ChaChaRng`),
RFC 4648 Base64 & PEM decoding, SHA-1/256/384/512, HMAC, HKDF, TLS 1.3 key derivation,
ChaCha20-Poly1305, constant-time AES-128/256-GCM, X25519, Ed25519, P-256 ECDHE/ECDSA,
P-384 ECDSA, and RSA-PKCS1v1.5 / RSA-PSS verification.

| Item | Kind | Summary |
| --- | --- | --- |
| [`AesKey`](#aeskey) | Type | Expanded AES-128 or AES-256 round key schedule (`rounds` is `10` for AES-128, `14` for AES-256). |
| [`ChaChaRng`](#chacharng) | Type | Deterministic ChaCha20 DRBG implementing `Random` for reproducible tests and freestanding `wasm32`. |
| [`EntropyBlock`](#entropyblock) | Type | Fixed 64-byte entropy block returned by `Random.nextBlock` (allows region-agnostic callers). |
| [`PemBlock`](#pemblock) | Type | Decoded PEM block (`-----BEGIN <label>-----` ... `-----END <label>-----`). |
| [`PemIter`](#pemiter) | Type | Stateful iterator extracting decoded PEM blocks from a PEM bundle (such as a root CA bundle). |
| [`Poly1305`](#poly1305) | Type | Streaming RFC 8439 Poly1305 authenticator using constant-time 26-bit limb arithmetic. |
| [`Random`](#random) | Effect | Ambient cryptographic randomness capability (discharged by `hostRandom` on OS targets or `ChaChaRng` in deterministic tests). |
| [`RsaHash`](#rsahash) | Type | Hash algorithm selector for RSA signature verification. |
| [`Sha1`](#sha1) | Type | Legacy RFC 3174 SHA-1 hasher (intended strictly for RFC 6455 WebSocket `Sec-WebSocket-Accept`). |
| [`Sha256`](#sha256) | Type | Streaming FIPS 180-4 SHA-256 hasher. |
| [`Sha384`](#sha384) | Type | Streaming FIPS 180-4 SHA-384 hasher (used by `TLS_AES_256_GCM_SHA384` and ECDSA-P384). |
| [`Sha512`](#sha512) | Type | Streaming FIPS 180-4 SHA-512 hasher (also used by Ed25519 and RSA-SHA512). |
| [`aes`](#aes) | Constant |  |
| [`aes128GcmOpen`](#aes128gcmopen) | Function | Verify `tag` in constant time and decrypt `ciphertext` into `dst` with AES-128-GCM. |
| [`aes128GcmSeal`](#aes128gcmseal) | Function | Encrypt `plaintext` into `dst` with AES-128-GCM (12-byte `nonce`) and return the 16-byte tag. |
| [`aes256GcmOpen`](#aes256gcmopen) | Function | Verify `tag` in constant time and decrypt `ciphertext` into `dst` with AES-256-GCM. |
| [`aes256GcmSeal`](#aes256gcmseal) | Function | Encrypt `plaintext` into `dst` with AES-256-GCM (12-byte `nonce`) and return the 16-byte tag. |
| [`base64`](#base64) | Constant |  |
| [`base64Decode`](#base64decode) | Function | Decode standard RFC 4648 Base64 (rejects whitespace and invalid characters). |
| [`base64DecodePem`](#base64decodepem) | Function | Decode PEM-style Base64 ignoring ASCII whitespace (` `, `\t`, `\r`, `\n`). |
| [`base64Encode`](#base64encode) | Function | Encode `src` using standard RFC 4648 Base64 with `=` padding. |
| [`base64UrlDecode`](#base64urldecode) | Function | Decode RFC 4648 URL-safe Base64 (padded or unpadded). |
| [`base64UrlEncode`](#base64urlencode) | Function | Encode `src` using RFC 4648 URL-safe Base64 without padding. |
| [`chacha20`](#chacha20) | Constant |  |
| [`chacha20Block`](#chacha20block) | Function | Compute one 64-byte RFC 8439 ChaCha20 keystream block for 32-byte `key`, 12-byte `nonce`, and `counter`. |
| [`chacha20Poly1305Open`](#chacha20poly1305open) | Function | Verify `tag` in constant time and decrypt `ciphertext` into `dst` (zeros `dst` and fails with `'AuthFailed` on mismatch). |
| [`chacha20Poly1305Seal`](#chacha20poly1305seal) | Function | Encrypt `plaintext` into `dst` (same length) with RFC 8439 ChaCha20-Poly1305 and return the 16-byte tag. |
| [`chacha20Xor`](#chacha20xor) | Function | XOR `src` with the RFC 8439 ChaCha20 keystream starting at `counter`, writing into `dst` (may alias `src`). |
| [`ct`](#ct) | Constant |  |
| [`ctEq`](#cteq) | Function | Constant-time byte-slice equality (returns `false` immediately only when lengths differ). |
| [`curve25519`](#curve25519) | Constant |  |
| [`ec_nist`](#ec_nist) | Constant |  |
| [`ed25519PublicKey`](#ed25519publickey) | Function | Derive the 32-byte Ed25519 public key from a 32-byte private seed (RFC 8032). |
| [`ed25519Sign`](#ed25519sign) | Function | Sign `msg` with a 32-byte Ed25519 private `seed`, returning the 64-byte RFC 8032 signature `R \|\| S`. |
| [`ed25519Verify`](#ed25519verify) | Function | Verify an RFC 8032 Ed25519 `sig` (64 bytes) over `msg` against 32-byte `pub_key` (rejects malleable `S >= L`). |
| [`encodeDerEcdsaSig`](#encodederecdsasig) | Function | Encode raw big-endian `(r, s)` into an ASN.1 DER ECDSA signature (`SEQUENCE { INTEGER r, INTEGER s }`). |
| [`fillBytes`](#fillbytes) | Function | Fill `dst` in any region `R` with cryptographically secure random bytes from ambient `Random`. |
| [`hkdfExpandSha256`](#hkdfexpandsha256) | Function | Compute RFC 5869 HKDF-Expand with SHA-256 into `out` (`out.len <= 255 * 32`). |
| [`hkdfExpandSha384`](#hkdfexpandsha384) | Function | Compute RFC 5869 HKDF-Expand with SHA-384 into `out` (`out.len <= 255 * 48`). |
| [`hkdfExtractSha256`](#hkdfextractsha256) | Function | Compute RFC 5869 HKDF-Extract with SHA-256. |
| [`hkdfExtractSha384`](#hkdfextractsha384) | Function | Compute RFC 5869 HKDF-Extract with SHA-384. |
| [`hmacSha256`](#hmacsha256) | Function | Compute RFC 2104 HMAC-SHA256 over `key` and `msg`. |
| [`hmacSha384`](#hmacsha384) | Function | Compute RFC 2104 HMAC-SHA384 over `key` and `msg`. |
| [`hostRandom`](#hostrandom) | Function | Discharge ambient `Random` using the OS CSPRNG (`getrandom`, `arc4random_buf`, or `BCryptGenRandom`). |
| [`nextU16`](#nextu16) | Function | Generate a random `U16` from ambient `Random`. |
| [`nextU32`](#nextu32) | Function | Generate a random `U32` from ambient `Random`. |
| [`nextU64`](#nextu64) | Function | Generate a random `U64` from ambient `Random`. |
| [`p256Ecdhe`](#p256ecdhe) | Function | Compute the 32-byte P-256 ECDHE shared secret (`x` coordinate) with a 65-byte uncompressed peer public key. |
| [`p256PublicKey`](#p256publickey) | Function | Derive the 65-byte uncompressed SEC1 public key (`0x04 \|\| X \|\| Y`) from a 32-byte big-endian P-256 scalar. |
| [`p256SignRaw`](#p256signraw) | Function | Sign `msg` with a 32-byte P-256 private scalar using deterministic RFC 6979 nonce, returning 64-byte `r \|\| s`. |
| [`p256VerifyDer`](#p256verifyder) | Function | Verify a DER-encoded P-256 ECDSA-SHA256 signature over `msg` against 65-byte uncompressed `pub_key`. |
| [`p256VerifyRaw`](#p256verifyraw) | Function | Verify a P-256 ECDSA-SHA256 signature (`r \|\| s`, 64 bytes) over `msg` against 65-byte uncompressed `pub_key`. |
| [`p384VerifyDer`](#p384verifyder) | Function | Verify a DER-encoded P-384 ECDSA-SHA384 signature over `msg` against 97-byte uncompressed `pub_key`. |
| [`p384VerifyRaw`](#p384verifyraw) | Function | Verify a P-384 ECDSA-SHA384 signature (`r_be`, `s_be`, 48 bytes each) over `msg` against 97-byte uncompressed `pub_key`. |
| [`parseDerEcdsaSig`](#parsederecdsasig) | Function | Parse an ASN.1 DER-encoded ECDSA signature (`SEQUENCE { INTEGER r, INTEGER s }`) into fixed-width big-endian `r` and `s`. |
| [`random`](#random-1) | Constant |  |
| [`rsa`](#rsa) | Constant |  |
| [`rsaModExp`](#rsamodexp) | Function | Modular exponentiation `base^exp mod modulus` (public-key RSA verification, up to 4096-bit modulus). |
| [`rsaVerifyPkcs1v15`](#rsaverifypkcs1v15) | Function | Verify an RFC 8017 RSASSA-PKCS1-v1_5 signature over `msg` (modulus 1024..4096 bits). |
| [`rsaVerifyPss`](#rsaverifypss) | Function | Verify an RFC 8017 RSASSA-PSS signature over `msg` (salt length equal to hash digest length, as required by TLS 1.3). |
| [`secureZero`](#securezero) | Function | Securely zero sensitive key material (using atomic stores on native targets so dead-store elimination cannot elide the wipe). |
| [`sha`](#sha) | Constant |  |
| [`tls13ExpandLabelSha256`](#tls13expandlabelsha256) | Function | RFC 8446 §7.1 `HKDF-Expand-Label(Secret, Label, Context, Length)` for TLS 1.3 (SHA-256). |
| [`tls13ExpandLabelSha384`](#tls13expandlabelsha384) | Function | RFC 8446 §7.1 `HKDF-Expand-Label(Secret, Label, Context, Length)` for TLS 1.3 (SHA-384). |
| [`x25519`](#x25519) | Function | Compute a validated X25519 Diffie-Hellman shared secret (fails with `'InvalidKeyShare` if all-zero low-order point). |
| [`x25519PublicKey`](#x25519publickey) | Function | Derive the 32-byte X25519 public key from a 32-byte private scalar. |
| [`x25519Raw`](#x25519raw) | Function | RFC 7748 X25519 raw scalar multiplication `scalar * u_coord` (constant-time Montgomery ladder). |

## Effects

### `Random`

```tess
Random = effect
```

Ambient cryptographic randomness capability (discharged by `hostRandom` on OS targets or `ChaChaRng` in deterministic tests).

**Operations**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `nextBlock` | `fun -> EntropyBlock` | Produce 64 cryptographically secure random bytes. |

## Types

### `AesKey`

```tess
AesKey = newtype struct { .rk: array 60 U32 = /op/repeat (array 60 U32) (array 1 U32 [/op/convert U32 0]) 60, .rounds: USize = 10 }
```

Expanded AES-128 or AES-256 round key schedule (`rounds` is `10` for AES-128, `14` for AES-256).

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.rk` | `array 60 U32` |  |
| `.rounds` | `USize` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init128` | `fun $Rk: Region, key: ptr Rk array 16 U8 -> AesKey with [/mem/Read Rk]` | Expand a 16-byte AES-128 key. |
| `init256` | `fun $Rk: Region, key: ptr Rk array 32 U8 -> AesKey with [/mem/Read Rk]` | Expand a 32-byte AES-256 key. |
| `encryptBlock` | `fun $Rk: Region, self: ptr Rk AesKey, $Ri: Region, inp: ptr Ri array 16 U8 -> array 16 U8 with [/mem/Read Rk, /mem/Read Ri]` | Encrypt a single 16-byte block in constant time. |

### `ChaChaRng`

```tess
ChaChaRng = newtype struct { .key: array 32 U8 = /op/repeat (array 32 U8) (array 1 U8 [/op/convert U8 0]) 32, .counter: U64 = 0 }
```

Deterministic ChaCha20 DRBG implementing `Random` for reproducible tests and freestanding `wasm32`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.key` | `array 32 U8` | 32-byte ChaCha20 seed key. |
| `.counter` | `U64` | 64-bit monotonic block counter. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `fromSeed` | `fun seed: array 32 U8 -> ChaChaRng` | Initialize a deterministic ChaCha20 DRBG from a 32-byte seed. |
| `fromU64` | `fun seed: U64 -> ChaChaRng` | Initialize a deterministic ChaCha20 DRBG from a single 64-bit test seed. |
| `nextBlock` | `fun $R: Region, self: ptr R ChaChaRng -> EntropyBlock with [/mem/Write R, /mem/Read R]` | Generate the next 64-byte ChaCha20 keystream block. |
| `run` | `fun $R: Region, self: ptr R ChaChaRng, $O: Type, $Rest: Row, body: (fun -> O with [Random, ...Rest]) -> O with [/mem/Write R, /mem/Read R, ...Rest]` | Discharge ambient `Random` using this deterministic `ChaChaRng`. |

### `EntropyBlock`

```tess
EntropyBlock = EntropyBlock
```

Fixed 64-byte entropy block returned by `Random.nextBlock` (allows region-agnostic callers).

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.bytes` | `array 64 U8` | 64 cryptographically random bytes. |

### `PemBlock`

```tess
PemBlock : fun R: Region, Rs: Region -> Type
```

Decoded PEM block (`-----BEGIN <label>-----` ... `-----END <label>-----`).

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.label` | `str Rs` | PEM header label slice borrowing from the source PEM text (e.g. `"CERTIFICATE"`). |
| `.der` | `ArrayList R U8` | Decoded binary DER payload bytes. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $Rp: Region, self: ptr Rp (PemBlock R Rs) -> () with [/mem/Write Rp, /mem/Read Rp, Alloc R]` | Free the decoded DER payload buffer. |

### `PemIter`

```tess
PemIter : fun Rs: Region -> Type
```

Stateful iterator extracting decoded PEM blocks from a PEM bundle (such as a root CA bundle).

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.src` | `str Rs` | Source PEM bytes. |
| `.pos` | `USize` | Current byte scan cursor. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun src: str Rs -> PemIter Rs` | Create a PEM block iterator over `src`. |
| `next` | `fun $Rp: Region, self: ptr Rp (PemIter Rs), R: Region -> opt (PemBlock R Rs) with [/ctrl/Err, /mem/Read Rs, /mem/Write Rp, /mem/Read Rp, /mem/Read R, /mem/Write R, Alloc R]` | Decode and return the next PEM block, or `null` when no more blocks exist. |

### `Poly1305`

```tess
Poly1305 = newtype struct { .r: array 5 U32 = /op/repeat (array 5 U32) (array 1 U32 [/op/convert U32 0]) 5, .h: array 5 U32 = /op/repeat (array 5 U32) (array 1 U32 [/op/convert U32 0]) 5, .pad: array 4 U32 = /op/repeat (array 4 U32) (array 1 U32 [/op/convert U32 0]) 4, .buf: array 16 U8 = /op/repeat (array 16 U8) (array 1 U8 [/op/convert U8 0]) 16, .buf_len: USize = 0 }
```

Streaming RFC 8439 Poly1305 authenticator using constant-time 26-bit limb arithmetic.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.r` | `array 5 U32` |  |
| `.h` | `array 5 U32` |  |
| `.pad` | `array 4 U32` |  |
| `.buf` | `array 16 U8` |  |
| `.buf_len` | `USize` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun $Rk: Region, key: ptr Rk array 32 U8 -> Poly1305 with [/mem/Read Rk]` | Initialize a Poly1305 state from a 32-byte one-time key. |
| `update` | `fun $Rs: Region, self: ptr Rs Poly1305, $Rd: Region, data: str Rd -> () with [/mem/Write Rs, /mem/Read Rs, /mem/Read Rd]` | Feed `data` into this Poly1305 authenticator. |
| `pad16` | `fun $Rs: Region, self: ptr Rs Poly1305 -> () with [/mem/Write Rs, /mem/Read Rs]` | Pad with zero bytes to the next 16-byte boundary (used by AEAD ChaCha20-Poly1305). |
| `finalize` | `fun $Rs: Region, self: ptr Rs Poly1305 -> array 16 U8 with [/mem/Write Rs, /mem/Read Rs]` | Finalize and return the 16-byte Poly1305 authentication tag. |

### `RsaHash`

```tess
RsaHash = RsaHash
```

Hash algorithm selector for RSA signature verification.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.sha256` |  | SHA-256 (32-byte digest). |
| `.sha384` |  | SHA-384 (48-byte digest). |
| `.sha512` |  | SHA-512 (64-byte digest). |

### `Sha1`

```tess
Sha1 = newtype struct { .state: array 5 U32 = array 5 U32 [1732584193, 4023233417, 2562383102, 271733878, 3285377520], .buf: array 64 U8 = /op/repeat (array 64 U8) (array 1 U8 [/op/convert U8 0]) 64, .buf_len: USize = 0, .total_bytes: U64 = 0 }
```

Legacy RFC 3174 SHA-1 hasher (intended strictly for RFC 6455 WebSocket `Sec-WebSocket-Accept`).

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.state` | `array 5 U32` |  |
| `.buf` | `array 64 U8` |  |
| `.buf_len` | `USize` |  |
| `.total_bytes` | `U64` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun -> Sha1` | Create a fresh SHA-1 hasher. |
| `update` | `fun $Rs: Region, self: ptr Rs Sha1, $Rd: Region, data: str Rd -> () with [/mem/Write Rs, /mem/Read Rs, /mem/Read Rd]` | Feed `data` into this SHA-1 hasher. |
| `finalize` | `fun $Rs: Region, self: ptr Rs Sha1 -> array 20 U8 with [/mem/Write Rs, /mem/Read Rs]` | Finalize this hasher and return the 20-byte SHA-1 digest. |
| `hash` | `fun $Rd: Region, data: str Rd -> array 20 U8 with [/mem/Read Rd]` | One-shot SHA-1 digest of `data`. |

### `Sha256`

```tess
Sha256 = newtype struct { .state: array 8 U32 = array 8 U32 [1779033703, 3144134277, 1013904242, 2773480762, 1359893119, 2600822924, 528734635, 1541459225], .buf: array 64 U8 = /op/repeat (array 64 U8) (array 1 U8 [/op/convert U8 0]) 64, .buf_len: USize = 0, .total_bytes: U64 = 0 }
```

Streaming FIPS 180-4 SHA-256 hasher.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.state` | `array 8 U32` |  |
| `.buf` | `array 64 U8` |  |
| `.buf_len` | `USize` |  |
| `.total_bytes` | `U64` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun -> Sha256` | Create a fresh SHA-256 hasher. |
| `update` | `fun $Rs: Region, self: ptr Rs Sha256, $Rd: Region, data: str Rd -> () with [/mem/Write Rs, /mem/Read Rs, /mem/Read Rd]` | Feed `data` into this SHA-256 hasher. |
| `peekDigest` | `fun $Rs: Region, self: ptr Rs Sha256 -> array 32 U8 with [/mem/Read Rs]` | Finalize a copy of this hasher (non-destructive, ideal for TLS transcript hashing) and return the 32-byte digest. |
| `finalize` | `fun $Rs: Region, self: ptr Rs Sha256 -> array 32 U8 with [/mem/Write Rs, /mem/Read Rs]` | Finalize this hasher and return the 32-byte SHA-256 digest. |
| `hash` | `fun $Rd: Region, data: str Rd -> array 32 U8 with [/mem/Read Rd]` | One-shot SHA-256 digest of `data`. |

### `Sha384`

```tess
Sha384 = newtype struct { .inner: Sha512 = Sha512 { .state: array 8 U64 [14680500436340154072, 7105036623409894663, 10473403895298186519, 1526699215303891257, 7436329637833083697, 10282925794625328401, 15784041429090275239, 5167115440072839076], .buf: /op/repeat (array 128 U8) (array 1 U8 [/op/convert U8 0]) 128, .buf_len: 0, .total_lo: 0, .total_hi: 0 } }
```

Streaming FIPS 180-4 SHA-384 hasher (used by `TLS_AES_256_GCM_SHA384` and ECDSA-P384).

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.inner` | `Sha512` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun -> Sha384` | Create a fresh SHA-384 hasher. |
| `update` | `fun $Rs: Region, self: ptr Rs Sha384, $Rd: Region, data: str Rd -> () with [/mem/Write Rs, /mem/Read Rs, /mem/Read Rd]` | Feed `data` into this SHA-384 hasher. |
| `peekDigest` | `fun $Rs: Region, self: ptr Rs Sha384 -> array 48 U8 with [/mem/Read Rs]` | Finalize a copy without mutating this hasher (for TLS 1.3 transcript hashes). |
| `finalize` | `fun $Rs: Region, self: ptr Rs Sha384 -> array 48 U8 with [/mem/Write Rs, /mem/Read Rs]` | Finalize this hasher and return the 48-byte SHA-384 digest. |
| `hash` | `fun $Rd: Region, data: str Rd -> array 48 U8 with [/mem/Read Rd]` | One-shot SHA-384 digest of `data`. |

### `Sha512`

```tess
Sha512 = newtype struct { .state: array 8 U64 = array 8 U64 [7640891576956012808, 13503953896175478587, 4354685564936845355, 11912009170470909681, 5840696475078001361, 11170449401992604703, 2270897969802886507, 6620516959819538809], .buf: array 128 U8 = /op/repeat (array 128 U8) (array 1 U8 [/op/convert U8 0]) 128, .buf_len: USize = 0, .total_lo: U64 = 0, .total_hi: U64 = 0 }
```

Streaming FIPS 180-4 SHA-512 hasher (also used by Ed25519 and RSA-SHA512).

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.state` | `array 8 U64` |  |
| `.buf` | `array 128 U8` |  |
| `.buf_len` | `USize` |  |
| `.total_lo` | `U64` |  |
| `.total_hi` | `U64` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun -> Sha512` | Create a fresh SHA-512 hasher. |
| `update` | `fun $Rs: Region, self: ptr Rs Sha512, $Rd: Region, data: str Rd -> () with [/mem/Write Rs, /mem/Read Rs, /mem/Read Rd]` | Feed `data` into this SHA-512 hasher. |
| `finalize` | `fun $Rs: Region, self: ptr Rs Sha512 -> array 64 U8 with [/mem/Write Rs, /mem/Read Rs]` | Finalize this hasher and return the 64-byte SHA-512 digest. |
| `hash` | `fun $Rd: Region, data: str Rd -> array 64 U8 with [/mem/Read Rd]` | One-shot SHA-512 digest of `data`. |

## Constants

### `aes`

```tess
aes : Module
```

### `base64`

```tess
base64 : Module
```

### `chacha20`

```tess
chacha20 : Module
```

### `ct`

```tess
ct : Module
```

### `curve25519`

```tess
curve25519 : Module
```

### `ec_nist`

```tess
ec_nist : Module
```

### `random`

```tess
random : Module
```

### `rsa`

```tess
rsa : Module
```

### `sha`

```tess
sha : Module
```

## Functions

### `aes128GcmOpen`

```tess
aes128GcmOpen : fun
    $Rk: Region
    key: ptr Rk array 16 U8
    $Rn: Region
    nonce: ptr Rn array 12 U8
    $Ra: Region
    aad: str Ra
    $Rc: Region
    ciphertext: str Rc
    $Rt: Region
    tag: ptr Rt array 16 U8
    $Rd: Region
    dst: str Rd
-> ()
    with [
        /ctrl/Err
        /mem/Read Rk
        /mem/Read Rn
        /mem/Read Ra
        /mem/Read Rc
        /mem/Read Rt
        /mem/Write Rd
    ]
```

Verify `tag` in constant time and decrypt `ciphertext` into `dst` with AES-128-GCM.

### `aes128GcmSeal`

```tess
aes128GcmSeal : fun
    $Rk: Region
    key: ptr Rk array 16 U8
    $Rn: Region
    nonce: ptr Rn array 12 U8
    $Ra: Region
    aad: str Ra
    $Rp: Region
    plaintext: str Rp
    $Rd: Region
    dst: str Rd
-> array 16 U8
    with [
        /ctrl/Err
        /mem/Read Rk
        /mem/Read Rn
        /mem/Read Ra
        /mem/Read Rp
        /mem/Read Rd
        /mem/Write Rd
    ]
```

Encrypt `plaintext` into `dst` with AES-128-GCM (12-byte `nonce`) and return the 16-byte tag.

### `aes256GcmOpen`

```tess
aes256GcmOpen : fun
    $Rk: Region
    key: ptr Rk array 32 U8
    $Rn: Region
    nonce: ptr Rn array 12 U8
    $Ra: Region
    aad: str Ra
    $Rc: Region
    ciphertext: str Rc
    $Rt: Region
    tag: ptr Rt array 16 U8
    $Rd: Region
    dst: str Rd
-> ()
    with [
        /ctrl/Err
        /mem/Read Rk
        /mem/Read Rn
        /mem/Read Ra
        /mem/Read Rc
        /mem/Read Rt
        /mem/Write Rd
    ]
```

Verify `tag` in constant time and decrypt `ciphertext` into `dst` with AES-256-GCM.

### `aes256GcmSeal`

```tess
aes256GcmSeal : fun
    $Rk: Region
    key: ptr Rk array 32 U8
    $Rn: Region
    nonce: ptr Rn array 12 U8
    $Ra: Region
    aad: str Ra
    $Rp: Region
    plaintext: str Rp
    $Rd: Region
    dst: str Rd
-> array 16 U8
    with [
        /ctrl/Err
        /mem/Read Rk
        /mem/Read Rn
        /mem/Read Ra
        /mem/Read Rp
        /mem/Read Rd
        /mem/Write Rd
    ]
```

Encrypt `plaintext` into `dst` with AES-256-GCM (12-byte `nonce`) and return the 16-byte tag.

### `base64Decode`

```tess
base64Decode : fun R: Region, $Rs: Region, src: str Rs -> ArrayList R U8
    with [/ctrl/Err, /mem/Write R, /mem/Read R, /mem/Read Rs, Alloc R]
```

Decode standard RFC 4648 Base64 (rejects whitespace and invalid characters).

### `base64DecodePem`

```tess
base64DecodePem : fun R: Region, $Rs: Region, src: str Rs -> ArrayList R U8
    with [/ctrl/Err, /mem/Write R, /mem/Read R, /mem/Read Rs, Alloc R]
```

Decode PEM-style Base64 ignoring ASCII whitespace (` `, `\t`, `\r`, `\n`).

### `base64Encode`

```tess
base64Encode : fun R: Region, $Rs: Region, src: str Rs -> ArrayList R U8
    with [/ctrl/Err, /mem/Write R, /mem/Read R, /mem/Read Rs, Alloc R]
```

Encode `src` using standard RFC 4648 Base64 with `=` padding.

### `base64UrlDecode`

```tess
base64UrlDecode : fun R: Region, $Rs: Region, src: str Rs -> ArrayList R U8
    with [/ctrl/Err, /mem/Write R, /mem/Read R, /mem/Read Rs, Alloc R]
```

Decode RFC 4648 URL-safe Base64 (padded or unpadded).

### `base64UrlEncode`

```tess
base64UrlEncode : fun R: Region, $Rs: Region, src: str Rs -> ArrayList R U8
    with [/ctrl/Err, /mem/Write R, /mem/Read R, /mem/Read Rs, Alloc R]
```

Encode `src` using RFC 4648 URL-safe Base64 without padding.

### `chacha20Block`

```tess
chacha20Block : fun
    $Rk: Region
    key: ptr Rk array 32 U8
    counter: U32
    $Rn: Region
    nonce: ptr Rn array 12 U8
-> array 64 U8
    with [/mem/Read Rn, /mem/Read Rk]
```

Compute one 64-byte RFC 8439 ChaCha20 keystream block for 32-byte `key`, 12-byte `nonce`, and `counter`.

### `chacha20Poly1305Open`

```tess
chacha20Poly1305Open : fun
    $Rk: Region
    key: ptr Rk array 32 U8
    $Rn: Region
    nonce: ptr Rn array 12 U8
    $Ra: Region
    aad: str Ra
    $Rc: Region
    ciphertext: str Rc
    $Rt: Region
    tag: ptr Rt array 16 U8
    $Rd: Region
    dst: str Rd
-> ()
    with [
        /ctrl/Err
        /mem/Read Rk
        /mem/Read Rn
        /mem/Read Ra
        /mem/Read Rc
        /mem/Read Rt
        /mem/Write Rd
    ]
```

Verify `tag` in constant time and decrypt `ciphertext` into `dst` (zeros `dst` and fails with `'AuthFailed` on mismatch).

### `chacha20Poly1305Seal`

```tess
chacha20Poly1305Seal : fun
    $Rk: Region
    key: ptr Rk array 32 U8
    $Rn: Region
    nonce: ptr Rn array 12 U8
    $Ra: Region
    aad: str Ra
    $Rp: Region
    plaintext: str Rp
    $Rd: Region
    dst: str Rd
-> array 16 U8
    with [
        /ctrl/Err
        /mem/Read Rk
        /mem/Read Rn
        /mem/Read Ra
        /mem/Read Rp
        /mem/Read Rd
        /mem/Write Rd
    ]
```

Encrypt `plaintext` into `dst` (same length) with RFC 8439 ChaCha20-Poly1305 and return the 16-byte tag.

### `chacha20Xor`

```tess
chacha20Xor : fun
    $Rk: Region
    key: ptr Rk array 32 U8
    counter: U32
    $Rn: Region
    nonce: ptr Rn array 12 U8
    $Rs: Region
    src: str Rs
    $Rd: Region
    dst: str Rd
-> ()
    with [/ctrl/Err, /mem/Read Rn, /mem/Read Rk, /mem/Read Rs, /mem/Write Rd]
```

XOR `src` with the RFC 8439 ChaCha20 keystream starting at `counter`, writing into `dst` (may alias `src`).

### `ctEq`

```tess
ctEq : fun $Ra: Region, a: str Ra, $Rb: Region, b: str Rb -> Bool
    with [/mem/Read Ra, /mem/Read Rb]
```

Constant-time byte-slice equality (returns `false` immediately only when lengths differ).

### `ed25519PublicKey`

```tess
ed25519PublicKey : fun $Rs: Region, seed: ptr Rs array 32 U8 -> array 32 U8
    with [/mem/Read Rs]
```

Derive the 32-byte Ed25519 public key from a 32-byte private seed (RFC 8032).

### `ed25519Sign`

```tess
ed25519Sign : fun
    $Rs: Region
    seed: ptr Rs array 32 U8
    $Rm: Region
    msg: str Rm
-> array 64 U8
    with [/mem/Read Rs, /mem/Read Rm]
```

Sign `msg` with a 32-byte Ed25519 private `seed`, returning the 64-byte RFC 8032 signature `R || S`.

### `ed25519Verify`

```tess
ed25519Verify : fun
    $Rp: Region
    pub_key: str Rp
    $Rm: Region
    msg: str Rm
    $Rs: Region
    sig: str Rs
-> Bool
    with [/mem/Read Rp, /mem/Read Rm, /mem/Read Rs]
```

Verify an RFC 8032 Ed25519 `sig` (64 bytes) over `msg` against 32-byte `pub_key` (rejects malleable `S >= L`).

### `encodeDerEcdsaSig`

```tess
encodeDerEcdsaSig : fun
    $Rr: Region
    r_be: str Rr
    $Rs: Region
    s_be: str Rs
    $Ro: Region
    out: str Ro
-> USize
    with [/ctrl/Err, /mem/Read Rr, /mem/Read Rs, /mem/Write Ro]
```

Encode raw big-endian `(r, s)` into an ASN.1 DER ECDSA signature (`SEQUENCE { INTEGER r, INTEGER s }`).

### `fillBytes`

```tess
fillBytes : fun $R: Region, dst: str R -> () with [/mem/Write R, Random]
```

Fill `dst` in any region `R` with cryptographically secure random bytes from ambient `Random`.

### `hkdfExpandSha256`

```tess
hkdfExpandSha256 : fun
    $Rp: Region
    prk: str Rp
    $Ri: Region
    info: str Ri
    $Ro: Region
    out: str Ro
-> ()
    with [/ctrl/Err, /mem/Read Rp, /mem/Read Ri, /mem/Write Ro]
```

Compute RFC 5869 HKDF-Expand with SHA-256 into `out` (`out.len <= 255 * 32`).

### `hkdfExpandSha384`

```tess
hkdfExpandSha384 : fun
    $Rp: Region
    prk: str Rp
    $Ri: Region
    info: str Ri
    $Ro: Region
    out: str Ro
-> ()
    with [/ctrl/Err, /mem/Read Rp, /mem/Read Ri, /mem/Write Ro]
```

Compute RFC 5869 HKDF-Expand with SHA-384 into `out` (`out.len <= 255 * 48`).

### `hkdfExtractSha256`

```tess
hkdfExtractSha256 : fun
    $Rs: Region
    salt: str Rs
    $Ri: Region
    ikm: str Ri
-> array 32 U8
    with [/mem/Read Rs, /mem/Read Ri]
```

Compute RFC 5869 HKDF-Extract with SHA-256.

### `hkdfExtractSha384`

```tess
hkdfExtractSha384 : fun
    $Rs: Region
    salt: str Rs
    $Ri: Region
    ikm: str Ri
-> array 48 U8
    with [/mem/Read Rs, /mem/Read Ri]
```

Compute RFC 5869 HKDF-Extract with SHA-384.

### `hmacSha256`

```tess
hmacSha256 : fun
    $Rk: Region
    key: str Rk
    $Rm: Region
    msg: str Rm
-> array 32 U8
    with [/mem/Read Rk, /mem/Read Rm]
```

Compute RFC 2104 HMAC-SHA256 over `key` and `msg`.

### `hmacSha384`

```tess
hmacSha384 : fun
    $Rk: Region
    key: str Rk
    $Rm: Region
    msg: str Rm
-> array 48 U8
    with [/mem/Read Rk, /mem/Read Rm]
```

Compute RFC 2104 HMAC-SHA384 over `key` and `msg`.

### `hostRandom`

```tess
hostRandom : fun
    $O: Type
    $Rest: Row
    body: (fun -> O with [Random, ...Rest])
-> O
    with [/host/Interop, /ctrl/Err, ...Rest]
```

Discharge ambient `Random` using the OS CSPRNG (`getrandom`, `arc4random_buf`, or `BCryptGenRandom`).

### `nextU16`

```tess
nextU16 : fun -> U16 with [Random]
```

Generate a random `U16` from ambient `Random`.

### `nextU32`

```tess
nextU32 : fun -> U32 with [Random]
```

Generate a random `U32` from ambient `Random`.

### `nextU64`

```tess
nextU64 : fun -> U64 with [Random]
```

Generate a random `U64` from ambient `Random`.

### `p256Ecdhe`

```tess
p256Ecdhe : fun
    $Rs: Region
    secret_be: str Rs
    $Rp: Region
    peer_pub: str Rp
-> array 32 U8
    with [/ctrl/Err, /mem/Read Rs, /mem/Read Rp]
```

Compute the 32-byte P-256 ECDHE shared secret (`x` coordinate) with a 65-byte uncompressed peer public key.

### `p256PublicKey`

```tess
p256PublicKey : fun $Rs: Region, secret_be: str Rs -> array 65 U8
    with [/ctrl/Err, /mem/Read Rs]
```

Derive the 65-byte uncompressed SEC1 public key (`0x04 || X || Y`) from a 32-byte big-endian P-256 scalar.

### `p256SignRaw`

```tess
p256SignRaw : fun
    $Rs: Region
    secret_be: str Rs
    $Rm: Region
    msg: str Rm
-> array 64 U8
    with [/ctrl/Err, /mem/Read Rs, /mem/Read Rm]
```

Sign `msg` with a 32-byte P-256 private scalar using deterministic RFC 6979 nonce, returning 64-byte `r || s`.

### `p256VerifyDer`

```tess
p256VerifyDer : fun
    $Rp: Region
    pub_key: str Rp
    $Rm: Region
    msg: str Rm
    $Rs: Region
    der_sig: str Rs
-> Bool
    with [/mem/Read Rp, /mem/Read Rm, /mem/Read Rs]
```

Verify a DER-encoded P-256 ECDSA-SHA256 signature over `msg` against 65-byte uncompressed `pub_key`.

### `p256VerifyRaw`

```tess
p256VerifyRaw : fun
    $Rp: Region
    pub_key: str Rp
    $Rm: Region
    msg: str Rm
    $Rr: Region
    r_be: str Rr
    $Rs: Region
    s_be: str Rs
-> Bool
    with [/mem/Read Rp, /mem/Read Rm, /mem/Read Rr, /mem/Read Rs]
```

Verify a P-256 ECDSA-SHA256 signature (`r || s`, 64 bytes) over `msg` against 65-byte uncompressed `pub_key`.

### `p384VerifyDer`

```tess
p384VerifyDer : fun
    $Rp: Region
    pub_key: str Rp
    $Rm: Region
    msg: str Rm
    $Rs: Region
    der_sig: str Rs
-> Bool
    with [/mem/Read Rp, /mem/Read Rm, /mem/Read Rs]
```

Verify a DER-encoded P-384 ECDSA-SHA384 signature over `msg` against 97-byte uncompressed `pub_key`.

### `p384VerifyRaw`

```tess
p384VerifyRaw : fun
    $Rp: Region
    pub_key: str Rp
    $Rm: Region
    msg: str Rm
    $Rr: Region
    r_be: str Rr
    $Rs: Region
    s_be: str Rs
-> Bool
    with [/mem/Read Rp, /mem/Read Rm, /mem/Read Rr, /mem/Read Rs]
```

Verify a P-384 ECDSA-SHA384 signature (`r_be`, `s_be`, 48 bytes each) over `msg` against 97-byte uncompressed `pub_key`.

### `parseDerEcdsaSig`

```tess
parseDerEcdsaSig : fun
    $Rd: Region
    der: str Rd
    $Rr: Region
    out_r: str Rr
    $Rs: Region
    out_s: str Rs
-> Bool
    with [/mem/Read Rd, /mem/Write Rr, /mem/Write Rs]
```

Parse an ASN.1 DER-encoded ECDSA signature (`SEQUENCE { INTEGER r, INTEGER s }`) into fixed-width big-endian `r` and `s`.

### `rsaModExp`

```tess
rsaModExp : fun
    $Rb: Region
    base_be: str Rb
    $Re: Region
    exp_be: str Re
    $Rm: Region
    mod_be: str Rm
    $Ro: Region
    out_be: str Ro
-> Bool
    with [/mem/Read Rb, /mem/Read Re, /mem/Write Ro, /mem/Read Rm]
```

Modular exponentiation `base^exp mod modulus` (public-key RSA verification, up to 4096-bit modulus).

### `rsaVerifyPkcs1v15`

```tess
rsaVerifyPkcs1v15 : fun
    hash: RsaHash
    $Rm: Region
    mod_be: str Rm
    $Re: Region
    exp_be: str Re
    $Rmsg: Region
    msg: str Rmsg
    $Rs: Region
    sig: str Rs
-> Bool
    with [/mem/Read Re, /mem/Read Rm, /mem/Read Rmsg, /mem/Read Rs]
```

Verify an RFC 8017 RSASSA-PKCS1-v1_5 signature over `msg` (modulus 1024..4096 bits).

### `rsaVerifyPss`

```tess
rsaVerifyPss : fun
    hash: RsaHash
    $Rm: Region
    mod_be: str Rm
    $Re: Region
    exp_be: str Re
    $Rmsg: Region
    msg: str Rmsg
    $Rs: Region
    sig: str Rs
-> Bool
    with [/mem/Read Re, /mem/Read Rm, /mem/Read Rmsg, /mem/Read Rs]
```

Verify an RFC 8017 RSASSA-PSS signature over `msg` (salt length equal to hash digest length, as required by TLS 1.3).

### `secureZero`

```tess
secureZero : fun $R: Region, buf: str R -> () with [/mem/Write R]
```

Securely zero sensitive key material (using atomic stores on native targets so dead-store elimination cannot elide the wipe).

### `tls13ExpandLabelSha256`

```tess
tls13ExpandLabelSha256 : fun
    $Rs: Region
    secret: str Rs
    $Rl: Region
    label: str Rl
    $Rc: Region
    context: str Rc
    $Ro: Region
    out: str Ro
-> ()
    with [/ctrl/Err, /mem/Read Rs, /mem/Read Rl, /mem/Write Ro, /mem/Read Rc]
```

RFC 8446 §7.1 `HKDF-Expand-Label(Secret, Label, Context, Length)` for TLS 1.3 (SHA-256).

### `tls13ExpandLabelSha384`

```tess
tls13ExpandLabelSha384 : fun
    $Rs: Region
    secret: str Rs
    $Rl: Region
    label: str Rl
    $Rc: Region
    context: str Rc
    $Ro: Region
    out: str Ro
-> ()
    with [/ctrl/Err, /mem/Read Rs, /mem/Read Rl, /mem/Write Ro, /mem/Read Rc]
```

RFC 8446 §7.1 `HKDF-Expand-Label(Secret, Label, Context, Length)` for TLS 1.3 (SHA-384).

### `x25519`

```tess
x25519 : fun
    $Rs: Region
    secret: ptr Rs array 32 U8
    $Rp: Region
    peer_pub: ptr Rp array 32 U8
-> array 32 U8
    with [/ctrl/Err, /mem/Read Rs, /mem/Read Rp]
```

Compute a validated X25519 Diffie-Hellman shared secret (fails with `'InvalidKeyShare` if all-zero low-order point).

### `x25519PublicKey`

```tess
x25519PublicKey : fun $Rs: Region, secret: ptr Rs array 32 U8 -> array 32 U8
    with [/mem/Read Rs]
```

Derive the 32-byte X25519 public key from a 32-byte private scalar.

### `x25519Raw`

```tess
x25519Raw : fun
    $Rs: Region
    scalar: ptr Rs array 32 U8
    $Ru: Region
    u_coord: ptr Ru array 32 U8
-> array 32 U8
    with [/mem/Read Rs, /mem/Read Ru]
```

RFC 7748 X25519 raw scalar multiplication `scalar * u_coord` (constant-time Montgomery ladder).


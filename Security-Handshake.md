# Security Handshake

Before the BTU accepts assignment or projection, the phone must hold a session key the BTU agrees
on. This page describes how that key is obtained, checked and kept. The steps are described here;
the keys and cipher parameters stay in the code files listed at the end.

## Why there is a handshake

The BTU mints an AES-128 session key and hands it to the phone. On every connection the phone proves
it still holds that key. Only then does the session move on to [[Vehicle Identity]] and
[[Function Assignment]].

A few properties follow from how the exchange is built:

- **It is local.** No server, token, pre-shared secret or certificate is involved.
- **It is not authenticated.** The phone makes a fresh RSA key pair and sends the public modulus in
  the clear. The BTU signs nothing. Anyone in range who can bond with the bike can run it.
- **The cipher modes are fixed by the BTU.** RSA without padding and AES in ECB mode are what the
  BTU understands. A "better" mode such as OAEP, CBC or GCM breaks the link. OpenSAB copies these
  modes for compatibility. They are not a security choice.
- **Link confidentiality comes from the BLE bond**, not from this key. In OpenSAB the session key is
  used only for the validation step below. Assignment records and projection frames travel as plain
  bytes over the encrypted BLE link. See [[BLE Transport]].

## Steps

All three characteristics belong to the Security service. UUIDs are on the [[BLE Transport]] page.
Every write uses write-with-response. Every answer is fetched with a **read** of DataSource, not
through a notification.

### Step 0: check the status

1. **Phone reads `SecurityStatus`.** If the first byte is `0x01`, the BTU already holds a session
   key from an earlier exchange. The phone loads its stored key for this bike and goes straight to
   validation (step 4). Any other value means a full exchange (steps 1 to 3).

If the BTU reports `0x01` and the phone has no stored key for that bike, the session fails. The
phone cannot validate a key it does not have.

### Key exchange (first pairing, or when the BTU asks for it)

1. **Phone generates an RSA-1024 key pair.** The key pair is new for every exchange and is dropped
   once the exchange ends.
2. **Phone writes to Security ControlPoint:** one command byte `0x02` followed by the 128-byte RSA
   modulus. The modulus is big-endian, most significant byte first. If Java's encoding adds a
   leading `0x00` sign byte, the phone strips it. The write is 129 bytes, so it needs the large MTU.
3. **Phone reads Security DataSource.** The BTU answers with 128 bytes: a block encrypted with the
   phone's public key. A single-byte answer is an error code from the BTU, and any length other than
   128 is rejected.

   The phone decrypts the block with its private key (RSA, no padding). The plaintext is laid out
   like this:

   | Offset | Size | Content |
   |---|---|---|
   | 0 | 110 | Padding, ignored |
   | 110 | 16 | The AES-128 session key |
   | 126 | 2 | CRC-16/ARC of the 16 key bytes, little-endian |

   The phone computes the CRC of the 16 key bytes and compares it with the last two bytes. A
   mismatch aborts the handshake.

### Validation (every connection)

4. **Phone builds the validation command.** The plaintext is 3 bytes: the command byte `0x03`
   followed by the CRC-16/ARC of that single byte, little-endian. The phone encrypts it with the
   session key using AES-128 in ECB mode with PKCS#7 padding, which gives one 16-byte block.
5. **Phone writes to Security ControlPoint:** a 2-byte little-endian value of 1, followed by the
   16-byte encrypted block. The write is 18 bytes. The prefix must be little-endian. Java's
   `ByteBuffer` is big-endian by default, and the wrong order breaks this write.
6. **Phone reads Security DataSource.** The answer is a 2-byte prefix, which the phone skips,
   followed by AES data. The phone decrypts it with the session key (ECB). It tries PKCS#7 padding
   first and falls back to no padding. The decrypted bytes read:

   | Offset | Size | Content |
   |---|---|---|
   | 0 | 1 | Status. `1` means the key is accepted. Any other value is a rejection |
   | 1 | 4 | Increment id, signed 32-bit, little-endian |
   | 5 | ... | Padding, not read |

   The phone fails the session if the answer is 2 bytes or shorter, if the decrypted data is under
   5 bytes, or if the status is not 1.

The increment id comes back on every successful validation. OpenSAB logs it and keeps it on the
session object. Nothing in the protocol uses it afterwards.

```mermaid
sequenceDiagram
    autonumber
    participant Phone
    participant BTU
    Phone->>BTU: Read SecurityStatus
    alt Status is not 0x01
        Phone->>Phone: New RSA-1024 key pair
        Phone->>BTU: Write ControlPoint: 0x02 + modulus (129 B)
        Phone->>BTU: Read DataSource
        BTU-->>Phone: 128 B, RSA-encrypted (padding, AES key, CRC)
        Phone->>Phone: Decrypt, check CRC of the key
    else Status is 0x01
        Phone->>Phone: Load stored key for this bike
    end
    Phone->>BTU: Write ControlPoint: prefix + AES(0x03 + CRC) (18 B)
    Phone->>BTU: Read DataSource
    BTU-->>Phone: prefix + AES(status, increment id)
    Phone->>Phone: Status 1: store key, session secured
```

## Session key lifetime

- **Who creates it:** the BTU, during a key exchange. The phone never picks the key.
- **Where it lives on the phone:** in a per-bike entry keyed by the bike's Bluetooth address. The
  value is sealed with a key held in the Android Keystore, so the key never sits on disk in the clear
  (`sab/session/src/main/kotlin/com/opensab/sab/session/crypto/PersistentSecureKeyStore.kt`).
- **When it is written:** after every successful validation, whether the key came from a fresh
  exchange or from storage.
- **When it is reused:** on every connection where `SecurityStatus` reads `0x01`. It must still pass
  validation each time.
- **When it is discarded:** when the rider forgets the bike in OpenSAB's settings, or presses
  **Reset Session Keys**, which deletes the stored keys of every bike. Either way, if the BTU still
  reports `0x01`, the next session fails as described in step 0. A stored value
  that does not decode to exactly 16 bytes counts as missing, so a corrupt entry never produces a
  half-working session.

The RSA key pair lives only for the length of one exchange. It is never stored.

## Frame integrity

The protocol uses **CRC-16/ARC** as its checksum, the common CRC-16 also known as CRC-16/IBM. The
implementation is `sab/protocol/src/main/kotlin/com/opensab/sab/protocol/crypto/Crc16Arc.kt`.

- The CRC is 2 bytes and goes on the wire **little-endian**.
- It appears twice in this handshake: over the 16 key bytes in the RSA block, and over the one-byte
  validation command.
- The standard check value holds. The CRC of the ASCII digits one to nine is `0xBB3D`, as
  `Crc16ArcTest.calculateGoldenVectorStandardAscii` asserts. The CRC of an empty input is `0x0000`.

The assignment records and projection frames OpenSAB writes after the handshake carry no CRC. Their integrity check is the BTU's
receipt: a malformed frame comes back rejected, with the position of the offending byte. See
[[Receipts And Errors]].

A CRC mismatch is reported as its own exception type (`ChecksumMismatchException`). It is not one of
the security session exceptions, because a bad checksum is a wire-format fault, not a key problem.

## Where the constants live

Key sizes, cipher transformations, the RSA public exponent and the block layout (inside the handshake) are in the code, not
on this page:

| File | What it holds |
|---|---|
| `sab/protocol/src/main/kotlin/com/opensab/sab/protocol/crypto/SabCrypto.kt` | RSA key generation (size and exponent), modulus extraction, RSA and AES transformations |
| `sab/protocol/src/main/kotlin/com/opensab/sab/protocol/crypto/AesCipher.kt` | AES-128 in ECB mode without padding, for whole 16-byte blocks |
| `sab/protocol/src/main/kotlin/com/opensab/sab/protocol/crypto/Crc16Arc.kt` | The CRC-16/ARC table and its little-endian serialisation |
| `sab/session/src/main/kotlin/com/opensab/sab/session/crypto/DefaultSecuritySessionManager.kt` | The handshake itself: command bytes, write and read order, every check listed above |

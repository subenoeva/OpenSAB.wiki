# Security Handshake

Before accepting assignment or projection commands, the BTU requires the phone to prove it holds a
shared AES-128 session key. This page documents the key exchange, validation sequence, and key
storage lifecycle; exact cipher parameters live in the source files listed at the end.

## Why there is a handshake

The BTU generates an AES-128 session key and delivers it to the phone during initial pairing. On
every connection, the phone must prove it still holds that key before proceeding to
[[Vehicle Identity]] and [[Function Assignment]].

Protocol properties:

- **Local only:** no server, token, pre-shared secret, or certificate is involved.
- **Unauthenticated:** the phone generates a fresh RSA key pair and sends its public modulus in the
  clear. The BTU signs nothing, so any bonded device in range can complete the exchange.
- **Fixed cipher modes:** the BTU requires unpadded RSA and AES-128-ECB. OpenSAB uses these modes
  strictly for wire compatibility; OAEP, CBC, or GCM will break the handshake.
- **Validation only:** link confidentiality comes from the BLE bond (see [[BLE Transport]]).
  OpenSAB uses the session key only for the validation step below; assignment records and projection
  frames travel unencrypted over the bonded BLE link.

## Steps

All three characteristics belong to the Security service. UUIDs are on the [[BLE Transport]] page.
Every write uses write-with-response. Every answer is fetched with a **read** of DataSource, not
through a notification.

### Step 0: check the status

1. **Phone reads `SecurityStatus`.** If the first byte is `0x01`, the BTU already holds a session
   key from an earlier exchange. The phone loads its stored key for this bike and goes straight to
   validation (step 4). Any other value means a full exchange (steps 1 to 3).

If the BTU reports `0x01` and the phone has no stored key for that bike, validation cannot proceed
and the session fails.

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

The BTU generates the session key during key exchange; the phone never chooses it. OpenSAB stores
each key under the bike's Bluetooth address, sealed with an Android Keystore key so it never sits on
disk in the clear
(`sab/session/src/main/kotlin/com/opensab/sab/session/crypto/PersistentSecureKeyStore.kt`).

The key is persisted after every successful validation (whether freshly exchanged or loaded from
storage) and reused whenever `SecurityStatus` reads `0x01`, though it must still pass validation on
each connection. Any stored entry that does not decode to exactly 16 bytes is treated as missing so
a corrupt entry cannot produce a partial session.

Stored keys are removed when the rider forgets a bike in OpenSAB settings or triggers **Reset
Session Keys** (which deletes stored keys for all bikes). If the BTU still reports `0x01`
afterwards, the next session fails at step 0. The ephemeral RSA key pair lives only for a single
exchange and is never stored.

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

A CRC mismatch throws `ChecksumMismatchException` rather than a security session exception,
distinguishing wire corruption from key rejection.

## Where the constants live

Key sizes, cipher transformations, the RSA public exponent, and internal block layouts are defined
in the following files:

| File | What it holds |
|---|---|
| `sab/protocol/src/main/kotlin/com/opensab/sab/protocol/crypto/SabCrypto.kt` | RSA key generation (size and exponent), modulus extraction, RSA and AES transformations |
| `sab/protocol/src/main/kotlin/com/opensab/sab/protocol/crypto/AesCipher.kt` | AES-128 in ECB mode without padding, for whole 16-byte blocks |
| `sab/protocol/src/main/kotlin/com/opensab/sab/protocol/crypto/Crc16Arc.kt` | The CRC-16/ARC table and its little-endian serialisation |
| `sab/session/src/main/kotlin/com/opensab/sab/session/crypto/DefaultSecuritySessionManager.kt` | The handshake itself: command bytes, write and read order, every check listed above |

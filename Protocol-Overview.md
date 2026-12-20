# Protocol Overview

This section documents the Bluetooth Low Energy protocol between the phone and the motorcycle's
Bluetooth Telematics Unit (BTU): wire formats, packet ordering, and error handling. Every value on
these pages comes from OpenSAB's source code and tests; if a page disagrees with a cited source
file, the source file wins.

## The model

The BTU is a stateless BLE peripheral; all application logic and UI state live on the phone.

- The **BTU** (peripheral) draws the frames sent by the phone and reports raw handlebar button
  presses. It stores no menus, media, or navigation state.
- The **phone** (central) builds every screen, decides what each button press means, and owns all
  session state.
- No server, account, or cloud step is involved: pairing, the security handshake, screen projection,
  input, and firmware update all run over the local BLE link.

The protocol has two directions:

| Direction | Characteristic | What travels |
|---|---|---|
| Phone to BTU | DataCommunication ControlPoint (write) | Screen frames and control commands |
| BTU to phone | DataCommunication ControlPoint (notify) | A `Receipt` for every frame |
| BTU to phone | FunctionNotificationSource (notify) | One byte per handlebar event |

During an active session, the phone renders frames, writes them one at a time, and waits for each
receipt. Incoming button presses feed the active page, which updates state and triggers the next
frame.

## Layers

Connection setup walks through these layers in order; a failure in any layer aborts the session
before the next one starts.

| # | Layer | What it does | Page |
|---|---|---|---|
| 1 | BLE transport | Bond, connect, MTU 247, service discovery, one GATT operation in flight | [[BLE Transport]] |
| 2 | Security | Obtain and validate the AES-128 session key | [[Security Handshake]] |
| 3 | Identity | Read the six vehicle information characteristics and the firmware version | [[Vehicle Identity]] |
| 4 | Assignment | Register the function ids and colour palette the session will use | [[Function Assignment]] |
| 5 | SAB mode | Ask the cluster to hand its screen to the phone | [[SAB Mode]] |
| 6 | Projection | Write LIVE_SCREEN, MENU, POP_UP and ACTIVE_INDICATORS frames | [[Projection Frames]] |
| 6 | Receipts | Match each frame to its acknowledgement, read rejection positions | [[Receipts And Errors]] |
| 6 | Input | Turn one-byte notifications into handlebar events | [[Handlebar Input]] |

Reference pages:

- [[Enum Catalog]]: every command, body type, colour, icon and function id in one place.
- [[Firmware Update]]: the DFU service. It sits outside the normal session.

## A session, end to end

`DefaultSessionPipeline` brings up a session in the sequence below, pairing before opening GATT and
arming all notification channels before writing to the DataCommunication service.

```mermaid
sequenceDiagram
    autonumber
    participant Phone as Phone (OpenSAB)
    participant BTU as BTU (motorcycle)

    Note over Phone,BTU: Transport
    BTU-->>Phone: Advertisement carrying a SAB service UUID
    Phone->>BTU: Pair (bond) before any GATT connection
    Phone->>BTU: Connect GATT (LE)
    Phone->>BTU: Request MTU 247
    Phone->>BTU: Discover services
    Phone->>Phone: Open the Current Time Service server

    Note over Phone,BTU: Security
    Phone->>BTU: Read SecurityStatus
    alt Not yet secured
        Phone->>BTU: Write 0x02 + RSA modulus to Security ControlPoint
        Phone->>BTU: Read Security DataSource (RSA-encrypted AES key)
    else Already secured
        Phone->>Phone: Load the stored AES key for this bike
    end
    Phone->>BTU: Write AES-encrypted validation command
    Phone->>BTU: Read Security DataSource (status and increment id)

    Note over Phone,BTU: Identity
    Phone->>BTU: Read six VehicleInformation characteristics
    Phone->>BTU: Read DFU FirmwareVersion (optional)

    Note over Phone,BTU: Channels and assignment
    Phone->>BTU: Enable notifications (CCCD) on ControlPoint and FunctionNotificationSource
    Phone->>BTU: Write assignment records to AssignmentControl
    BTU-->>Phone: Assignment results (notify)

    Note over Phone,BTU: SAB mode and first screen
    Phone->>BTU: Write REQUEST_SAB_MODE (0x0A, requestId)
    BTU-->>Phone: Receipt for the request
    BTU-->>Phone: FunctionNotification 0x09 (SAB mode granted)
    Phone->>BTU: Write the first screen frame
    BTU-->>Phone: Receipt (status, optional error position)
```

Two details in the startup sequence require attention:

- The receipt of `REQUEST_SAB_MODE` does not grant the screen. Screen handover happens only when
  `0x09` arrives on FunctionNotificationSource; until then the cluster acknowledges frames without
  displaying them. See [[SAB Mode]].
- On subsequent connections the bond already exists and the Bluetooth stack encrypts the link
  automatically. The phone skips pairing and, when `SecurityStatus` reads `0x01`, skips key
  exchange. Key validation still runs on every connection.

While a session is active, the phone re-sends the active indicators mask every five seconds to keep
the link active.

## Reading this section

- **Bytes** are written in hexadecimal: `0x0A` in running text, and space-separated pairs
  (`0A 01`) in byte dumps. Values are unsigned (`0x00` to `0xFF`), even where Kotlin stores them in
  a signed `Byte`.
- **Byte order**: multi-byte integers in the protocol are little-endian, with three exceptions that
  go most significant byte first (big-endian):
  - the RSA modulus in the security handshake;
  - the 16-bit `requestId` of assignment records and of their results (see [[Function Assignment]]);
  - the 2-byte indicator mask of `ACTIVE_INDICATORS` (see [[Projection Frames]]).
- **Offsets** count from 0, starting at the first byte of the characteristic value.
- **`requestId`** is the second byte of every frame written to the DataCommunication ControlPoint.
  The BTU echoes it in the receipt, and that is how the phone matches a receipt to its frame.
  OpenSAB counts it from 1 to 255 and wraps back to 1 (`RequestIdGenerator.kt`).
- **Optional fields**: a field marked optional that has no value takes no byte at all. Writing
  `0x00` in its place shifts every later offset, and the BTU rejects the frame. See
  [[Projection Frames]].
- **Byte blocks** marked as vectors are copied from a unit test. The comment above each block names
  the test that proves those bytes.
- **Code paths** are relative to the repository root, for example
  `sab/protocol/src/main/kotlin/com/opensab/sab/protocol/ble/SabGattUuids.kt`.

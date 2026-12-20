# BLE Transport

The transport layer handles BLE connection setup, GATT reads and writes, and notification delivery
without interpreting frame payloads. This page covers the BTU's GATT table, connection sequence, and
transport constraints.

All UUIDs on this page are copied from
`sab/protocol/src/main/kotlin/com/opensab/sab/protocol/ble/SabGattUuids.kt`.

## Service and characteristics

The BTU exposes five custom 128-bit services. The "Used as" column says what OpenSAB does with each
characteristic.

| Service | UUID |
|---|---|
| Security | `592c1017-9c7b-4a35-aba6-f268592fb8fc` |
| Assignment | `f0746e98-61d6-4570-be7e-7635c65c21cb` |
| Data Communication | `8536e103-6771-4d4b-9702-287cb5e1340f` |
| Vehicle Information | `4d87b1ea-528b-4798-b002-e2e1442a2e86` |
| DFU | `0ea1bd92-5c48-41ad-9b8f-70da1bd08f35` |

| Characteristic | UUID | Service | Used as | Purpose |
|---|---|---|---|---|
| SecurityStatus | `a65b7152-589e-4933-a426-8f729bfad439` | Security | read | `0x01` means the BTU already holds a session key. See [[Security Handshake]] |
| Security ControlPoint | `4fa28b27-6938-48f8-980e-7c7c9acc6c1e` | Security | write | Key exchange and validation commands |
| Security DataSource | `ebb3656f-03a5-44ce-a22c-70cfccf5e247` | Security | read | Answers to those commands |
| AssignmentControl | `4f5fbe6b-474b-4820-833f-95bfbf525d9f` | Assignment | write, notify | Assignment records and their results. See [[Function Assignment]] |
| DataComm ControlPoint | `d2e23443-f1ad-4293-a70b-a9fd163f7b00` | Data Communication | write, notify | Frames out, receipts back. See [[Projection Frames]] and [[Receipts And Errors]] |
| FunctionNotificationSource | `6c060578-d1d9-460a-b86f-eb97f01b2227` | Data Communication | notify | Handlebar events and mode changes. See [[Handlebar Input]] |
| VehicleType | `5738696d-45b3-475f-81d8-cc685d56ec18` | Vehicle Information | read | See [[Vehicle Identity]] |
| DisplayCapability | `0ad39e0b-b78d-4252-9917-1aa31a915da7` | Vehicle Information | read | See [[Vehicle Identity]] |
| SwitchType | `ddd14e97-636d-4338-a798-94cf7ce13667` | Vehicle Information | read | See [[Vehicle Identity]] |
| CategoryId | `3f033888-0211-472e-9405-6525d4e4ddc7` | Vehicle Information | read | See [[Vehicle Identity]] |
| SeriesCode | `5074e0e8-006f-41ac-aa0f-de6e4649a830` | Vehicle Information | read | See [[Vehicle Identity]] |
| DestinationId | `55f7910b-8cda-458b-9b54-8a7da8cd79d4` | Vehicle Information | read | See [[Vehicle Identity]] |
| FirmwareVersion | `32c7720d-440a-47a8-a866-a8b6bea9eeb6` | DFU | read | Two-byte firmware version |
| DFU ControlPoint | `13561ecc-f5ed-4109-95c9-2040122b5810` | DFU | write | Firmware update opcodes. See [[Firmware Update]] |
| DFU Packet | `ec2f22ba-a682-42af-b439-68fa72177719` | DFU | write without response | Firmware image bytes |

In code, `CHAR_DATA_COMM_COMMAND` aliases the DataComm ControlPoint UUID.

### Write types

| Target | Write type | How the phone knows it landed |
|---|---|---|
| Security ControlPoint | with response | The GATT write response, then a read of DataSource |
| AssignmentControl | without response | An assignment result notification |
| DataComm ControlPoint | without response | A `Receipt` notification with the same `requestId`, awaited for 2 seconds |
| DFU ControlPoint | with response | The GATT write response |
| DFU Packet | without response | Nothing per packet |

Because DataComm and Assignment writes use write-without-response, the GATT layer gives no delivery
confirmation; the matching notification is the only acknowledgement.

### Scanning

The scanner (`app/src/main/java/com/opensab/app/ble/AndroidBleScanner.kt`) installs one low-latency
scan filter per SAB service UUID (all five). Android ORs multiple filters together.

Observed BTU advertisements include only the Vehicle Information service UUID, which matches the
filter list.

## MTU

OpenSAB requests an ATT MTU of **247** (`TARGET_MTU`), giving a 244-byte usable payload per write
(MTU minus 3).

- The transport requests 247 immediately after connecting GATT, before service discovery.
- The session pipeline checks again before the handshake and repeats the request once if the
  negotiated MTU is still below 247.
- If negotiation fails, the transport falls back to the default ATT MTU of 23 rather than dropping
  the link.

The first security write is 129 bytes (command byte plus 128-byte RSA modulus), so a full key
exchange requires the larger MTU.

## One operation in flight

Android's GATT client quietly drops a second operation when one is already pending. OpenSAB
therefore serialises **every** GATT operation, not only writes, through one queue:
`sab/session/src/main/kotlin/com/opensab/sab/session/ble/SerializedGattQueue.kt`.

- One mutex covers reads, writes, descriptor writes, MTU requests and service discovery.
- Each operation has a watchdog of **5 seconds** (`OPERATION_TIMEOUT`). When it expires, the queue
  throws an exception that names the operation and its target.
- The GATT connection itself has its own timeout of 15 seconds
  (`app/src/main/java/com/opensab/app/ble/AndroidGattTransport.kt`).

On top of the GATT queue, frames to the DataComm ControlPoint go one at a time. The next frame
leaves only after the receipt of the previous one arrives, or after its 2-second wait ends. This
keeps each `requestId` unambiguous. See [[Receipts And Errors]].

A watchdog timeout only means no callback arrived within the window; the BTU may still have
processed the operation.

## Notifications and CCCD

Turning notifications on takes two steps, and the BTU needs both:

1. Enable them locally with `setCharacteristicNotification`.
2. Write the Client Characteristic Configuration Descriptor (CCCD, `0x2902`) on the peer.

Without the descriptor write the BTU never starts sending. The values written
(`sab/session/src/main/kotlin/com/opensab/sab/session/ble/Cccd.kt`):

| Meaning | CCCD value |
|---|---|
| Notifications on | `01 00` |
| Indications on (only if the characteristic supports indicate) | `02 00` |
| Off | `00 00` |

The CCCD write goes through the same serialised queue as everything else. The pipeline arms every
notification channel (DataComm ControlPoint and FunctionNotificationSource) before it writes
anything to the Data Communication service. A receipt or a mode change that arrives before its
listener is armed would be lost.

When a listener stops while the link is still up, the transport writes `00 00` to disable
notifications. This write runs non-cancellably so a half-finished descriptor write cannot leave
Android's GATT stack busy and cause subsequent writes to fail.

Incoming notifications go through one shared buffer per link
(`sab/session/src/main/kotlin/com/opensab/sab/session/ble/NotificationRouter.kt`), filtered by
characteristic. The buffer holds 64 events. A subscriber that falls further behind loses the oldest
ones.

## Bonding

The BTU serves `SecurityStatus` only over an encrypted link. OpenSAB therefore pairs **before** it
opens the GATT connection
(`sab/session/src/main/kotlin/com/opensab/sab/session/ble/DeviceBonder.kt`):

1. If the device is already bonded, skip to the connection.
2. Otherwise, start listening for bond state changes, then ask the stack to create the bond.
3. Wait for the first state that is not "bonding". Bonded means success. Anything else is a failure
   that carries the stack's unbond reason.
4. Only then connect GATT.

The listener registers before issuing the bond request because the stack can emit the bonded
broadcast before the request call returns, and missed broadcasts are not replayed.

Observed pairing behaviour:

- Pairing uses LE legacy "Just Works" with no PIN, passkey, or confirmation dialog. The BTU responds
  with bonding only, without MITM protection or Secure Connections.
- The bonded broadcast arrives a few seconds after the native bond completes because the stack waits
  for service discovery first. In practice this takes about 5 seconds; the bond watchdog is set to
  **30 seconds** (`BOND_TIMEOUT`).
- On subsequent connections no pairing runs; the stack encrypts the link using the stored bond key
  as soon as GATT connects.

If the connection is attempted without a bond, the first read of `SecurityStatus` fails with an
authentication error, and the stack retries it on its own. The app may see only a timeout.

When bonding fails, OpenSAB does not remove the bond itself (the call is not in the public SDK). The
app tells the rider to forget the bike in the system Bluetooth settings and pair again.

## Current Time Service

The phone also runs a GATT server exposing the standard Bluetooth Current Time Service (`0x1805`)
for the duration of each session so the cluster can set its clock. Server code:
`app/src/main/java/com/opensab/app/ble/cts/AndroidCtsServer.kt`. Payloads:
`sab/protocol/src/main/kotlin/com/opensab/sab/protocol/ble/cts/CtsData.kt`.

| Characteristic | UUID | Properties | Payload |
|---|---|---|---|
| Current Time | `00002a2b-0000-1000-8000-00805f9b34fb` | read, notify | 10 bytes |
| Local Time Information | `00002a0f-0000-1000-8000-00805f9b34fb` | read | 2 bytes |

Current Time, 10 bytes:

| Offset | Size | Field |
|---|---|---|
| 0 | 2 | Year, little-endian |
| 2 | 1 | Month, 1 to 12 |
| 3 | 1 | Day, 1 to 31 |
| 4 | 1 | Hours, 0 to 23 |
| 5 | 1 | Minutes |
| 6 | 1 | Seconds |
| 7 | 1 | Day of week, 1 = Monday to 7 = Sunday |
| 8 | 1 | Fractions of a second, in 1/256 steps |
| 9 | 1 | Adjust reason: 0 on a read, 1 on a notification after a manual change |

Local Time Information, 2 bytes:

| Offset | Size | Field |
|---|---|---|
| 0 | 1 | Current UTC offset in 15-minute steps, summer time **included** |
| 1 | 1 | DST offset, always 0 |

The DST byte is always 0 because summer time is already in the first byte. Adding it again would put
the cluster clock an hour ahead. `CtsDataTest` covers both cases: in Madrid the zone byte is 8 in
July and 4 in January, and the DST byte is 0 both times.

The time is local time, taken from the phone. When the phone's time or time zone changes, the
server notifies every subscribed device with a fresh Current Time value.

## Link loss

When the transport transitions to disconnected during an active session, the session closes with a
link-loss error instead of reconnecting in place. See [[Session Lifecycle]] for recovery behaviour.

# Firmware Update

The BTU has a separate service for firmware updates. It sits outside the normal session: nothing in
[[Session Lifecycle]] depends on it.

## What the unit exposes

The DFU service has three characteristics (UUIDs on [[BLE Transport]]):

| Characteristic | Access | Use |
|---|---|---|
| FirmwareVersion | read | Two-byte version. OpenSAB reads it during [[Vehicle Identity]] |
| DFU ControlPoint | write | One-byte opcodes, listed below |
| DFU Packet | write without response | The image bytes |

The opcodes, from `sab/session/src/main/kotlin/com/opensab/sab/session/dfu/DFUState.kt`:

| Opcode | Name | Payload |
|---|---|---|
| `0x01` | `START_DFU` | The image size, 4 bytes, little-endian |
| `0x02` | `ABORT_DFU` | None |
| `0x03` | `APPLY_FIRMWARE` | None |

Projection frames also have a `FIRMWARE_UPDATE` command, `0x0B`, three bytes long: the command, the
`requestId` and one status byte (`FrameEncoder.kt`). See [[Projection Frames]].

## What OpenSAB does and does not do

`DefaultDFUManager` (`sab/session/src/main/kotlin/com/opensab/sab/session/dfu/DFUManager.kt`) runs
the transfer in this order:

1. Write `START_DFU` with the image size to the ControlPoint, with response.
2. Write the image to the Packet characteristic in chunks of 256 bytes, without response. The last
   chunk is whatever is left: a 600-byte image goes as 256, 256 and 88.
3. Write `APPLY_FIRMWARE` to the ControlPoint, with response.

Its state moves through `Idle`, `Preparing`, `Transferring` (with bytes sent and a percentage),
`Validating`, `Applying`, `Completed` and `Failed`. `abortUpdate` writes `ABORT_DFU` and returns to
`Idle`. An empty image is refused.

The manager is tested only against a mock transport
(`sab/session/src/test/kotlin/com/opensab/sab/session/dfu/DFUManagerTest.kt`), and nothing in the
app calls it. The `Validating` state is only a step in the state machine; the manager does not
read any answer from the BTU before it applies the image.

The only DFU operation the app performs on a real connection is reading FirmwareVersion.

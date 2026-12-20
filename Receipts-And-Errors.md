# Receipts And Errors

The BTU acknowledges every frame written to the DataCommunication ControlPoint with a receipt
notification on the same characteristic. Receipts are the sole protocol-level feedback for frame
writes and include the failing byte offset when a frame is rejected.

The parser is `sab/protocol/src/main/kotlin/com/opensab/sab/protocol/projection/Receipt.kt`. The
code that writes frames and waits for receipts is
`sab/session/src/main/kotlin/com/opensab/sab/session/projection/ControlPointGateway.kt`, used by
`ScreenProjector.kt` in the same directory.

## Receipt layout

A receipt is 3 or 4 bytes:

| Offset | Size | Field | Notes |
|---|---|---|---|
| 0 | 1 | Command | The command of the frame being answered |
| 1 | 1 | `requestId` | Copied from the frame |
| 2 | 1 | Status | See below |
| 3 | 0 or 1 | Error position | Present only in 4-byte receipts |

Status values the parser knows:

| Status | Name | Meaning |
|---|---|---|
| `0x01` | `SUCCESS` | Frame accepted |
| `0x00` | `SUCCESS_ALT` | Also treated as accepted |
| `0x0B` | `INVALID_COMMAND` | Rejected: unknown command |
| `0x0C` | `INVALID_PARAMETERS` | Rejected: a field could not be parsed |
| `0x0D` | `ALREADY_REGISTERED` | Rejected |

Any other status value is kept as `UNKNOWN` and counts as a rejection.

The parser refuses a notification shorter than 3 bytes, longer than 4 bytes, or with a command byte
that is not one of the known commands (see [[Projection Frames]]). A refused notification is
dropped and matches no frame.

An accepted screen frame, `requestId` 1:

<!-- vector: sab/protocol/src/test/kotlin/com/opensab/sab/protocol/projection/ReceiptParserTest.kt#parseGoldenVectorG5OkReceipt -->
```hex
01 01 01
```

A rejected screen frame, `requestId` 1, status `INVALID_PARAMETERS`, error position 4:

<!-- vector: sab/protocol/src/test/kotlin/com/opensab/sab/protocol/projection/ReceiptParserTest.kt#parseGoldenVectorG6ErrorReceiptWithPosition -->
```hex
01 01 0C 04
```

An accepted receipt only confirms that the BTU parsed the frame; in `HU_MODE`, the BTU still returns
success while the cluster discards the frame (see [[SAB Mode]]).

## errorPosition points at the guilty byte

The fourth byte of a rejection is the 0-based byte offset in the transmitted frame where the BTU
parser failed (offset 0 is the command byte, offset 1 is `requestId`).

`errorPosition` marks where parsing failed, which is not always where the encoding error occurred:

- For an invalid field value, `errorPosition` points directly at the offending byte (for example, a
  live screen carrying both a content icon and a second text line is rejected at the content icon
  byte).
- For a missing or extra optional byte, every subsequent field shifts by one. The parser continues
  until a shifted byte falls outside the valid range for the expected field and reports that later
  offset; the actual bug lies earlier in the frame.

If all shifted bytes happen to fall within valid ranges, the BTU accepts the frame and renders
fields read from the wrong offsets.

## Debugging a rejected frame

OpenSAB logs both halves of the evidence. Each frame goes out with a debug line that includes its
bytes in hex, for example:

```text
Transmitting base screen frame [38 bytes]: 01 05 0E ...
```

A rejection is logged as a warning:

```text
BTU rejected projection frame: commandId=0x01, requestId=5, status=0x0C, errorPosition=18
```

To find the field:

1. Take `requestId` from the rejection line.
2. Find the frame that was sent with that `requestId`. It is the second byte of the hex dump.
3. Count from 0 along that dump up to `errorPosition`.
4. Lay the frame out field by field with the tables in [[Projection Frames]], applying the
   optional-field and tint rules as you go. Note which field the BTU expected at that offset.
5. If the byte at that offset is a sensible value for the field you expected, look earlier for a
   missing or extra byte: an icon of `0x00` with a tint after it, a visible icon without one, a
   partial live screen action, or an empty text followed by a colour byte.

### Worked example: tints left out of a menu

A menu item with header `Music` was built with every tint absent, even behind the visible icons.
The icons were up `0x03`, down `0x04`, left `0x00`, right `0x02` and content `0x00`, and line 1 was
the track title. The header text takes offsets 3 to 9 (length, five letters, colour), so the body
type sits at 10 and the body background at 11. From offset 12:

| Offset | What the phone wrote | What the BTU expected there |
|---|---|---|
| 12 | Up icon `0x03` | Up icon |
| 13 | Down icon `0x04` | Up tint, because the up icon is visible |
| 14 | Left icon `0x00` | Down icon: none |
| 15 | Right icon `0x02` | Left icon, visible |
| 16 | Content icon `0x00` | Left tint |
| 17 | Line 1 length | Right icon, visible |
| 18 | First letter of the title | Right tint |

Because an ASCII letter is not a valid `ColorId`, the BTU rejected the frame with status `0x0C` and
`errorPosition` 18, even though the missing byte was the up tint at offset 13. Menu items with empty
text lines happened to land on `0x00` bytes and were accepted, rendering wrong icons. The encoder
now refuses any visible icon without its tint (see [[Projection Frames]]).

## Flow control

The BTU processes one frame at a time, so OpenSAB keeps at most one frame in flight on the
ControlPoint:

- All ControlPoint writes (screens, popups, dismisses, indicator masks, and `REQUEST_SAB_MODE`) go
  through `ControlPointGateway`.
- Callers queue FIFO behind a lock so each frame is written only after the previous one completes.
- After issuing a write without response, the gateway waits for a receipt matching both command and
  `requestId` before releasing the queue.
- If no matching receipt arrives within 2 seconds, the write fails with a timeout and the queue
  advances. A timeout is never treated as success, since it gives no confirmation that the cluster
  processed the frame.
- A rejection receipt logs the warning above and fails the write with its status and
  `errorPosition`.

The gateway subscribes to ControlPoint notifications once per session, and it waits for that
subscription to be active before the first write, so no receipt is lost. The GATT layer below it
also runs one operation at a time; see [[BLE Transport]].

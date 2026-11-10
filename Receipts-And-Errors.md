# Receipts And Errors

The BTU answers every frame written to the DataCommunication ControlPoint with a receipt, notified
on the same characteristic. The receipt is the only feedback the phone gets about a frame. When a
frame is wrong, it also says which byte the BTU could not read.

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

An accepted receipt tells the phone that the BTU parsed the frame. It does not tell it that the
cluster drew it: in `HU_MODE` the BTU accepts frames and the cluster ignores them. See
[[SAB Mode]].

## errorPosition points at the guilty byte

The fourth byte of a rejection is the offset, inside the frame the phone sent, of the byte the BTU
could not parse. Offsets count from 0 at the command byte, so position 1 is the `requestId`.

The position is where the parse failed, which is not always where the mistake is:

- When a field holds a value that is wrong in itself, the position points straight at it. A live
  screen that carries both a content icon and a second line of text is rejected at the content
  icon byte.
- When a field is missing or extra, every later field is read one byte off. The BTU keeps going
  until some shifted byte holds a value that cannot be what it expects there, and reports that
  offset. The real mistake is earlier.

If the shifted bytes happen to be acceptable, the BTU may accept the frame and draw it with values
read from the wrong fields. A frame that is accepted but looks wrong on the cluster is the same kind
of bug.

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

A letter is not a colour id, so the BTU answered status `0x0C` with error position 18. The mistake
was at offset 13, where the up tint was missing. Menu items whose text lines were empty ended the
shift on `0x00` bytes and were accepted, drawn with icons taken from the wrong fields. The encoder
refuses a visible icon without its tint (see [[Projection Frames]]).

## Flow control

The BTU handles one frame at a time, so OpenSAB never has more than one frame in flight on the
ControlPoint.

- **One writer.** `ControlPointGateway` is the only code that writes to the ControlPoint. Screens,
  popups, dismisses, indicator masks and the SAB mode request all go through it.
- **A queue.** Frames wait in first-in, first-out order behind a lock. A frame is written only when
  the one before it is finished.
- **Wait for the receipt.** After writing a frame (as a write without response), the gateway waits
  for the receipt whose command and `requestId` both match it. Then the next frame may go.
- **A 2 second watchdog.** If no matching receipt arrives within 2 seconds, the frame fails with a
  timeout and the queue moves on. A timeout is not counted as success: it says nothing about
  whether the cluster drew the frame.
- **Rejections are errors.** A receipt with a rejection status fails the frame with its status and
  error position, after the warning above is logged.

The gateway subscribes to ControlPoint notifications once per session, and it waits for that
subscription to be active before the first write, so no receipt is lost. The GATT layer below it
also runs one operation at a time; see [[BLE Transport]].

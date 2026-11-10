# Function Assignment

The BTU knows nothing about the app until the phone tells it. Assignment is that step: the phone
registers the handlebar functions it wants to hear about and the colour palette its frames will use.
It runs on every connection, after [[Vehicle Identity]] and before [[SAB Mode]].

## Why functions are assigned

Assignment has two halves.

- **Functions.** The phone registers each `FunctionId` it wants to receive. After that, a press of
  a registered button arrives as one byte on FunctionNotificationSource (see [[Handlebar Input]]).
  A function that is not registered does not produce notifications. This includes `MODE_SAB` and
  `MODE_HU`, the two ids that carry the [[SAB Mode]] verdict: without them the phone never learns
  that the cluster handed the screen over.
- **Colours.** Projection frames name colours by a one-byte `ColorId`. The colour records tell the
  BTU which RGB value each id stands for. See [[Projection Frames]].

Everything goes to one characteristic, **AssignmentControl** in the Assignment service (UUIDs on
[[BLE Transport]]). The phone writes records to it and the BTU notifies one result per record on
the same characteristic.

Code: `sab/protocol/src/main/kotlin/com/opensab/sab/protocol/assignment/` for the records and the
result parser, `sab/session/src/main/kotlin/com/opensab/sab/session/assignment/AssignmentManager.kt`
for the exchange.

## The request id

Every record except the end marker carries a 16-bit `requestId` in bytes 1 and 2. The BTU echoes it
in its result, and that is how the phone matches each result to its record.

Unlike the rest of the protocol, this field is **big-endian**: the high byte comes first. With
`requestId` `0x1234`, bytes 1 and 2 are `12 34`. OpenSAB keeps the two bytes in one type,
`RequestId16` (`AssignmentRecord.kt`), so the order is written in one place only.

OpenSAB numbers the records from 1 in every session. This counter is separate from the one-byte
`requestId` of projection frames.

All examples below use `requestId` `0x1234`.

## Function record

Five bytes. This is the record for every function except the two volume keys.

| Offset | Size | Content |
|---|---|---|
| 0 | 1 | Record type, `0x01` (function) |
| 1 | 1 | `requestId`, high byte |
| 2 | 1 | `requestId`, low byte |
| 3 | 1 | `FunctionId` |
| 4 | 1 | Function mode, `0x02` (plain function) |

A function record for `FunctionId` 5:

<!-- vector: sab/protocol/src/test/kotlin/com/opensab/sab/protocol/assignment/AssignmentRecordEncodingTest.kt#encodeFunctionRecordProducesExact5BytesMatchingGoldenVectorG1 -->
```hex
01 12 34 05 02
```

## HID volume records

The two volume keys are registered with a longer variant of the function record. It has the same
record type, `0x01`, but the function mode at offset 4 is `0x01`, and three more bytes follow with
a HID usage. The mode byte is what tells the two variants apart, and it sets the record length.

| Offset | Size | Content |
|---|---|---|
| 0 | 1 | Record type, `0x01` (function) |
| 1 | 1 | `requestId`, high byte |
| 2 | 1 | `requestId`, low byte |
| 3 | 1 | `FunctionId`: `0x05` volume up, `0x06` volume down |
| 4 | 1 | Function mode, `0x01` (HID) |
| 5 | 1 | HID usage page, `0x07` |
| 6 | 1 | HID usage: `0x80` volume up, `0x81` volume down |
| 7 | 1 | `0x00` |

In the USB HID usage tables, page `0x07` is Keyboard/Keypad, and within it `0x80` and `0x81` are
Keyboard Volume Up and Keyboard Volume Down. OpenSAB sends no other usages.

Volume up:

<!-- vector: sab/protocol/src/test/kotlin/com/opensab/sab/protocol/assignment/AssignmentRecordEncodingTest.kt#encodeFunctionHidVolumeUpProducesExact8BytesMatchingGoldenVectorG2 -->
```hex
01 12 34 05 01 07 80 00
```

Volume down:

<!-- vector: sab/protocol/src/test/kotlin/com/opensab/sab/protocol/assignment/AssignmentRecordEncodingTest.kt#encodeFunctionHidVolumeDownProducesExact8BytesMatchingGoldenVectorG3 -->
```hex
01 12 34 06 01 07 81 00
```

Presses of these keys still arrive as ordinary function bytes on FunctionNotificationSource,
`0x05` and `0x06`.

## Color record

Seven bytes. One record per palette slot.

| Offset | Size | Content |
|---|---|---|
| 0 | 1 | Record type, `0x02` (colour) |
| 1 | 1 | `requestId`, high byte |
| 2 | 1 | `requestId`, low byte |
| 3 | 1 | `ColorId` |
| 4 | 1 | Red |
| 5 | 1 | Green |
| 6 | 1 | Blue |

`ColorId` 2 (`NEGATIVE`) set to `#D64747`:

<!-- vector: sab/protocol/src/test/kotlin/com/opensab/sab/protocol/assignment/AssignmentRecordEncodingTest.kt#encodeColorRecordProducesExact7BytesMatchingGoldenVectorG4 -->
```hex
02 12 34 02 D6 47 47
```

The palette has 19 `ColorId` values, but only 17 are registered. `PURE_WHITE` (0) and `PURE_BLACK`
(1) are fixed colours of the cluster, not reassignable slots, so OpenSAB never sends a record for
them. The RGB value of every slot is in
`sab/protocol/src/main/kotlin/com/opensab/sab/protocol/assignment/ColorId.kt`, and the frames use
the same table.

## The batch

OpenSAB sends the same batch on every connection
(`sab/protocol/src/main/kotlin/com/opensab/sab/protocol/assignment/AssignmentBuilder.kt`), in
this order:

| Records | Size | Content |
|---|---|---|
| 2 | 8 bytes | HID records: volume up, volume down |
| 8 | 5 bytes | Function records: `PREVIOUS`, `NEXT`, `BACK`, `SELECT`, `VOLUME_MUTE`, `MENU`, `MODE_SAB`, `MODE_HU` |
| 17 | 7 bytes | Colour records, `ColorId` 2 to 18 |
| 1 | 1 byte | `END_ASSIGNMENT` (below) |

That is 27 records with a `requestId`, then the end marker.

The exchange runs like this (`AssignmentManager.kt`):

1. **Subscribe first.** The phone enables notifications on AssignmentControl and waits up to
   2 seconds for the subscription to be armed. If it is not, the phone still writes the batch, but
   every record will read as unanswered.
2. **One record per write.** Each record is a separate write without response. No record is longer
   than 8 bytes, so none ever needs splitting.
3. **Wait for its result.** After each write the phone waits up to 300 ms for the result carrying
   that `requestId`, then moves on to the next record whether or not it arrived.
4. **Close the batch** with `END_ASSIGNMENT`.

### Assignment result

For each record the BTU notifies a result on AssignmentControl. It is 4 or 5 bytes:

| Offset | Size | Content |
|---|---|---|
| 0 | 1 | Record type it answers: `0x01` function, `0x02` colour |
| 1 | 1 | `requestId`, high byte |
| 2 | 1 | `requestId`, low byte |
| 3 | 1 | Status |
| 4 | 1 | Error position. Optional |

| Status | Name | Meaning |
|---|---|---|
| `0x01` | `SUCCESS` | Record accepted |
| `0x0B` | `INVALID_ID` | The `FunctionId` or `ColorId` is out of range |
| `0x0C` | `INVALID_PARAMETERS` | The record is malformed. The error position names the byte |
| `0x0D` | `ALREADY_REGISTERED` | The BTU already holds this record from an earlier session |

`SUCCESS` and `ALREADY_REGISTERED` both count as accepted: either way the BTU holds the record.
Any other value is a rejection. The parser is in `AssignmentResult.kt`, the status list in
`AssignmentStatus.kt`.

OpenSAB does not abort the connection on a rejection or a missing result. It counts accepted,
rejected and unanswered records in an `AssignmentReport` and logs it. A clean run logs every
record accepted, for example 27 of 27. A missing `MODE_SAB` or `MODE_HU` record shows up later as
a [[SAB Mode]] that is never granted, so this report is the first thing to check when that
happens.

## END_ASSIGNMENT

The batch ends with a single byte, `0x03`, written to AssignmentControl:

<!-- vector: sab/protocol/src/test/kotlin/com/opensab/sab/protocol/assignment/AssignmentRecordEncodingTest.kt#encodeEndAssignmentSentinelProducesSingleByte0x03 -->
```hex
03
```

It is a separate write after the whole batch, never part of it. It carries no `requestId` and the
BTU does not answer it with an assignment result. The BTU does send a notification after it that
does not parse as a result, so OpenSAB logs one "unparseable AssignmentControl notification" per
batch. That line is expected.

## FunctionId and ColorId

The function ids registered here are the same bytes that come back on FunctionNotificationSource:

| `FunctionId` | Byte |
|---|---|
| `PREVIOUS` | `0x01` |
| `NEXT` | `0x02` |
| `BACK` | `0x03` |
| `SELECT` | `0x04` |
| `VOLUME_UP` | `0x05` |
| `VOLUME_DOWN` | `0x06` |
| `VOLUME_MUTE` | `0x07` |
| `MENU` | `0x08` |
| `MODE_SAB` | `0x09` |
| `MODE_HU` | `0x0A` |

Source: `sab/protocol/src/main/kotlin/com/opensab/sab/protocol/assignment/FunctionId.kt`. The
full list of `ColorId` values with their RGB, and every other id the protocol uses, is on
[[Enum Catalog]].

# Projection Frames

Everything the rider sees on the cluster is a frame the phone writes to the DataCommunication
ControlPoint. This page gives the byte layout of each frame. The BTU answers every frame with a
receipt, covered in [[Receipts And Errors]].

The encoder is `sab/protocol/src/main/kotlin/com/opensab/sab/protocol/projection/FrameEncoder.kt`.
The frame types are in `ProjectionFrame.kt` and the byte helpers in `ProjectionBuffer.kt`, in the
same directory.

## Commands

The first byte of every frame is the command. The second is the `requestId`.

| Command | Value | Frame |
|---|---|---|
| Screen | `0x01` | A full screen. A body type byte picks `MENU` (`0x01`) or `LIVE_SCREEN` (`0x02`) |
| `POP_UP` | `0x02` | A modal popup, or the dismiss frame |
| `ACTIVE_INDICATORS` | `0x03` | The status icons of the cluster top bar |
| `REQUEST_SAB_MODE` | `0x0A` | Asks for the screen. See [[SAB Mode]] |
| `FIRMWARE_UPDATE` | `0x0B` | Firmware update status. See [[Firmware Update]] |

Colour, icon and body type values are listed in [[Enum Catalog]].

## Encoding rules

A frame is a flat sequence of bytes with no length prefix and no padding. The BTU finds each field
by counting bytes from the start, so every rule below is about keeping that count right.

**Ids are one byte.** Colour ids and icon ids are written as a single unsigned byte. The same icon
value can mean different pictures in different frames: `0x01` is a left arrow both in a `MENU` and
in a `LIVE_SCREEN`, but they are separate icons. See [[Enum Catalog]].

**Text is length, bytes, colour.** Every text field is written as:

| Text | Bytes written |
|---|---|
| Empty or absent | One byte, `0x00`. No colour follows |
| Present | Length (1 byte), the UTF-8 bytes, then the colour id (1 byte) |

The colour is present exactly when the text is. The encoder refuses a text without a colour and a
colour without a text.

Text is cut to a byte budget before it is written:

| Field | Maximum UTF-8 bytes |
|---|---|
| Header text, content line 1, content line 2 | 30 |
| Popup text | 90 |

The cut happens on whole code points, so a multi-byte character is never split in half
(`ProjectionBuffer.truncateUtf8`).

**An absent optional field writes no byte at all.** Some fields are optional: the tint of an icon,
and the extra attributes of a live screen action. When one has no value, the encoder writes nothing
in its place, and every later field moves one byte forward (`ProjectionBuffer.putIdOrOmit`).

Writing `0x00` in place of an absent field is the most common way to break a frame. The extra byte
shifts every field after it by one. The BTU then reads each later field from the wrong byte and
rejects the frame at whatever offset first makes no sense. See [[Receipts And Errors]] for how to
find it.

**A tint travels only with its icon.** This is what tells the BTU whether the byte after an icon is
a tint or the next field:

| Icon | Tint | Bytes |
|---|---|---|
| `0x00` (no icon) | absent | 1: the icon byte |
| any other value | present | 2: the icon byte, then the tint |

For LIVE_SCREEN and MENU the encoder throws on any other combination. A visible icon without a tint
shortens the frame by one byte; an absent icon with a tint lengthens it. Either way every later
field is misread. The POP_UP encoder does not check the pair: it writes the tint whenever one is
set, so the caller must keep icon and tint consistent (see the POP_UP section below).

**Text and colours are adapted to the cluster before encoding.** On a cluster without a colour
display, OpenSAB folds text to plain ASCII and maps colours to black backgrounds and white
foregrounds. An absent colour stays absent, so the byte count does not change
(`sab/session/src/main/kotlin/com/opensab/sab/session/projection/VehicleFramePolicy.kt` and
`TextSanitizer.kt` in the same directory).

## LIVE_SCREEN

A live screen is a card with a header, an action button on each side and a content block in the
middle. Music, navigation, calls and weather use it.

Command `0x01`, body type `0x02`. Fields in order:

| # | Field | Size | Notes |
|---|---|---|---|
| 1 | Command | 1 | `0x01` |
| 2 | `requestId` | 1 | |
| 3 | Header background colour | 1 | |
| 4 | Header text | 1 or 2+n | Text rule, up to 30 bytes |
| 5 | Body type | 1 | `0x02` |
| 6 | Body background colour | 1 | |
| 7 | Left action icon | 1 | `0x00` for no left action |
| 8 | Left action icon tint | 0 or 1 | Only with a left action |
| 9 | Left action content icon | 0 or 1 | Only with a left action |
| 10 | Left action content icon tint | 0 or 1 | Only with a left action |
| 11 | Left action background colour | 0 or 1 | Only with a left action |
| 12 | Right action icon | 1 | `0x00` for no right action |
| 13-16 | Right action tint, content icon, content tint, background | 0 or 4 | Same rule as the left side |
| 17 | Content background colour | 1 | |
| 18 | Content icon | 1 | `0x00` for no icon |
| 19 | Content icon tint | 0 or 1 | Only with a content icon |
| 20 | Content line 1 | 1 or 2+n | Text rule, up to 30 bytes |
| 21 | Content line 2 | 1 or 2+n | Text rule, up to 30 bytes |

Only the first four offsets are fixed: command at 0, `requestId` at 1, header background at 2 and
the header text length at 3. Everything after the header text moves with its length.

### Action tuples: all or nothing

Each side action is a tuple of five bytes: icon, icon tint, content icon, content icon tint,
background colour.

- With the icon at `0x00`, the other four are absent and the action takes **1 byte**.
- With any other icon, all four must be present and the action takes **5 bytes**.

The encoder refuses a partial tuple. An empty action on one side is legal: the BTU accepts a live
screen with a left action and no right action.

### Content icon or second line, never both

A live screen carries either a content icon or a second line of content text. When content line 2
has text, the content icon must be `0x00`, and so its tint is absent. The BTU rejects a frame with
both, with status `0x0C` and an error position that points at the content icon byte. The encoder
does not check this. The screen presets in
`cluster/src/main/kotlin/com/opensab/cluster/LiveScreenPresets.kt` drop the icon whenever they fill
the second line.

### Vectors

The smallest live screen: `requestId` 1, black backgrounds (`0x01`), no header text, no actions, no
content icon, no content text. Twelve bytes, with every optional field absent:

<!-- vector: sab/protocol/src/test/kotlin/com/opensab/sab/protocol/projection/FrameEncodingGoldenTest.kt#encodeGoldenVectorG4LiveScreenMinimal -->
```hex
01 01 01 00 02 01 00 00 01 00 00 00
```

| Offset | Byte | Field |
|---|---|---|
| 0 | `01` | Command |
| 1 | `01` | `requestId` |
| 2 | `01` | Header background |
| 3 | `00` | Header text, empty |
| 4 | `02` | Body type `LIVE_SCREEN` |
| 5 | `01` | Body background |
| 6 | `00` | Left action icon, none: the tuple ends here |
| 7 | `00` | Right action icon, none: the tuple ends here |
| 8 | `01` | Content background |
| 9 | `00` | Content icon, none: no tint follows |
| 10 | `00` | Content line 1, empty |
| 11 | `00` | Content line 2, empty |

The music screen OpenSAB sends, with both actions filled: `requestId` 5, header `Music`, title
`Song`, artist `Artist`, paused. Thirty-eight bytes:

<!-- vector: cluster/src/test/kotlin/com/opensab/cluster/LiveScreenPresetsGoldenVectorTest.kt#encodeGoldenVectorG5LiveScreenFullActions -->
```hex
01 05 0E 05 4D 75 73 69 63 00 02 0E 01 01 03 00 0D 02 01 05 00 0D 0F 00 04 53 6F 6E 67 00 06 41 72 74 69 73 74 00
```

| Bytes | Field |
|---|---|
| `01 05` | Command, `requestId` 5 |
| `0E` | Header background, orange |
| `05 4D 75 73 69 63 00` | Header text: length 5, `Music`, colour `0x00` (white) |
| `02 0E` | Body type `LIVE_SCREEN`, body background orange |
| `01 01 03 00 0D` | Left action: arrow `0x01`, tint black, content icon play `0x03`, content tint white, background light orange `0x0D` |
| `02 01 05 00 0D` | Right action: arrow `0x02`, tint black, content icon next `0x05`, content tint white, background light orange |
| `0F` | Content background, dark orange |
| `00` | Content icon, none, because line 2 has text. No tint follows |
| `04 53 6F 6E 67 00` | Line 1: length 4, `Song`, white |
| `06 41 72 74 69 73 74 00` | Line 2: length 6, `Artist`, white |

## MENU

A menu screen has a header, four direction icons around the edges and a content block with one
icon and two lines of text. The root menu carousel uses it.

Command `0x01`, body type `0x01`. Fields in order:

| # | Field | Size | Notes |
|---|---|---|---|
| 1 | Command | 1 | `0x01` |
| 2 | `requestId` | 1 | |
| 3 | Header background colour | 1 | |
| 4 | Header text | 1 or 2+n | Text rule, up to 30 bytes |
| 5 | Body type | 1 | `0x01` |
| 6 | Body background colour | 1 | |
| 7 | Up icon | 1 | `0x00` for none |
| 8 | Up icon tint | 0 or 1 | Only with an up icon |
| 9 | Down icon | 1 | |
| 10 | Down icon tint | 0 or 1 | Only with a down icon |
| 11 | Left icon | 1 | |
| 12 | Left icon tint | 0 or 1 | Only with a left icon |
| 13 | Right icon | 1 | |
| 14 | Right icon tint | 0 or 1 | Only with a right icon |
| 15 | Content icon | 1 | |
| 16 | Content icon tint | 0 or 1 | Only with a content icon |
| 17 | Content line 1 | 1 or 2+n | Text rule, up to 30 bytes |
| 18 | Content line 2 | 1 or 2+n | Text rule, up to 30 bytes |

### Icon and tint

Each of the five icons (up, down, left, right, content) is followed by its tint only when the icon
is not `0x00`. A pair takes one byte without an icon and two with one. The encoder checks all five
pairs.

The content icon rule of the live screen holds here too: a menu item with a second line of text
must send the content icon as `0x00`, or the BTU rejects it at the content icon byte. The root menu
applies this in `cluster/src/main/kotlin/com/opensab/cluster/rootmenu/RootMenuPageProvider.kt`.

### Vector

`requestId` 8, header `Menu`, four direction icons and a content icon, all with tint `0x02`, and one
line of text, `Opcion 1`. Thirty-two bytes:

<!-- vector: sab/protocol/src/test/kotlin/com/opensab/sab/protocol/projection/FrameEncodingGoldenTest.kt#encodeGoldenVectorG8MenuScreenWithFourArrowsAndOneTextLine -->
```hex
01 08 01 04 4D 65 6E 75 02 01 01 01 02 02 02 03 02 04 02 05 02 08 4F 70 63 69 6F 6E 20 31 02 00
```

| Bytes | Field |
|---|---|
| `01 08` | Command, `requestId` 8 |
| `01` | Header background, black |
| `04 4D 65 6E 75 02` | Header text: length 4, `Menu`, colour `0x02` |
| `01 01` | Body type `MENU`, body background black |
| `01 02` | Up: icon `0x01`, tint `0x02` |
| `02 02` | Down: icon `0x02`, tint `0x02` |
| `03 02` | Left: icon `0x03`, tint `0x02` |
| `04 02` | Right: icon `0x04`, tint `0x02` |
| `05 02` | Content: icon `0x05`, tint `0x02` |
| `08 4F 70 63 69 6F 6E 20 31 02` | Line 1: length 8, `Opcion 1`, colour `0x02` |
| `00` | Line 2, empty |

## POP_UP

A popup is a modal message drawn over the current screen, with an icon, up to 90 bytes of text and
up to two buttons. No feature sends one today; the engine supports it.

Command `0x02`. Fields in order:

| # | Field | Size | Notes |
|---|---|---|---|
| 1 | Command | 1 | `0x02` |
| 2 | `requestId` | 1 | |
| 3 | Background colour | 1 | |
| 4 | Icon | 1 | |
| 5 | Icon tint | 0 or 1 | Absent when there is no tint |
| 6 | Text | 1 or 2+n | Text rule, up to 90 bytes |
| 7 | Action block | 0, 6 or 10 | See below |

### The action block

The action block follows different rules from the rest of the frame. It is either absent or
written in full, and inside it an absent value is written as `0x00` instead of being left out
(`ProjectionBuffer.putIdOrZero`).

| Buttons | Block | Bytes |
|---|---|---|
| None | absent | 0 |
| Left only | Left icon, left tint, left content icon, left content tint, left background, then right icon `0x00` | 6 |
| Left and right | The six bytes above with the real right icon, then right tint, right content icon, right content tint, right background | 10 |

A right button needs a left button. The encoder refuses a popup with only a right button.

OpenSAB colours popup buttons by side: the left one uses `NEGATIVE` for its tint and background,
the right one `POSITIVE`
(`sab/session/src/main/kotlin/com/opensab/sab/session/projection/ScreenProjector.kt`).

### Vector

`requestId` 7, black background, icon `0x0A` tinted `0x02`, text `Aviso` in colour `0x02`, one left
button. Eighteen bytes:

<!-- vector: sab/protocol/src/test/kotlin/com/opensab/sab/protocol/projection/FrameEncodingGoldenTest.kt#encodeGoldenVectorG7PopUpWithOneActionButton -->
```hex
02 07 01 0A 02 05 41 76 69 73 6F 02 15 02 16 02 03 00
```

| Bytes | Field |
|---|---|
| `02 07` | Command, `requestId` 7 |
| `01` | Background, black |
| `0A 02` | Icon `0x0A`, tint `0x02` |
| `05 41 76 69 73 6F 02` | Text: length 5, `Aviso`, colour `0x02` |
| `15 02 16 02 03` | Left button: icon `0x15`, tint `0x02`, content icon `0x16`, content tint `0x02`, background `0x03` |
| `00` | Right icon, none. The block ends here |

## DISMISS_MODAL

Closing a popup uses the `POP_UP` command with every field after the `requestId` at zero: no
background, no icon, empty text. The frame is always five bytes (`ProjectionFrame.DismissModal`).

<!-- vector: sab/protocol/src/test/kotlin/com/opensab/sab/protocol/projection/FrameEncodingGoldenTest.kt#encodeGoldenVectorG3DismissModal -->
```hex
02 22 00 00 00
```

Command `0x02`, `requestId` `0x22`, then three zero bytes.

## ACTIVE_INDICATORS

The top bar of the cluster shows status icons that stay on whatever screen is mounted. One frame
sets all of them at once. It is always four bytes:

| Offset | Size | Content |
|---|---|---|
| 0 | 1 | Command, `0x03` |
| 1 | 1 | `requestId` |
| 2 | 1 | Mask, high byte |
| 3 | 1 | Mask, low byte |

The mask is two bytes, high byte first. Every flag lives in the low byte, so OpenSAB writes the
high byte as `0x00`. The encoder sign-extends: a negative mask would write `0xFF` there, which no
real set of indicators produces.

| Indicator | Bit |
|---|---|
| `PHONE` | `0x01` |
| `NAVIGATION` | `0x02` |
| `MUSIC` | `0x04` |
| `MESSAGE` | `0x08` |
| `MUTE` | `0x10` |
| `NO_NETWORK` | `0x20` |

Flags combine with a bitwise OR
(`sab/protocol/src/main/kotlin/com/opensab/sab/protocol/projection/ActiveIndicator.kt`). With
`requestId` `0x10` and navigation plus music on (`0x02 | 0x04 = 0x06`):

<!-- vector: sab/protocol/src/test/kotlin/com/opensab/sab/protocol/projection/FrameEncodingGoldenTest.kt#encodeGoldenVectorG2ActiveIndicators -->
```hex
03 10 00 06
```

Because the frame carries the whole mask, a writer that sent only its own bit would clear the
others. OpenSAB has one owner of the mask,
`sab/session/src/main/kotlin/com/opensab/sab/session/projection/ActiveIndicatorsPublisher.kt`.
Sources turn their own indicator on or off through it, and it computes and writes the mask as one
step, so two changes cannot reach the cluster in the wrong order.

## Request ids

The `requestId` is the second byte of every frame. The BTU copies it into the receipt, which is how
the phone matches a receipt to its frame.

- It is one byte. OpenSAB counts from 1 to 255 and then wraps back to 1, so it never sends `0x00`
  (`sab/protocol/src/main/kotlin/com/opensab/sab/protocol/projection/RequestIdGenerator.kt`).
- There is one counter for every writer on the ControlPoint: screens, popups, dismisses, indicator
  masks and the SAB mode request all draw from it. Two counters could hand out the same id at the
  same time, and a receipt could be matched to the wrong frame.
- The counter is not reset between connections, so a trace can start at any value.

The function assignment channel has its own 16-bit id. See [[Function Assignment]].

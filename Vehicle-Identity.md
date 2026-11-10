# Vehicle Identity

Once the session is secured, the phone reads who the bike is. That identity decides how the bike is
named in the app and, together with what the rider declares, how much of the projection protocol
the cluster gets. The identity step runs right after the [[Security Handshake]] and before
[[Function Assignment]].

Code: `sab/session/src/main/kotlin/com/opensab/sab/session/vehicle/VehicleInfoReader.kt` (the reads)
and `sab/protocol/src/main/kotlin/com/opensab/sab/protocol/vehicle/` (the parsers and enums).

## Device Information Service

The standard Bluetooth Device Information Service (`0x180A`) holds text strings such as
manufacturer, model and firmware revision. OpenSAB has a model for it (`DeviceInformation.kt`: six
optional strings), but the current reader does **not** read it and stores no device information. No
part of the session depends on it.

The firmware version that matters comes from the DFU service instead (see below).

## VehicleInformation

The Vehicle Information service holds six read-only characteristics. UUIDs are on the
[[BLE Transport]] page. The phone reads them in this order, one at a time through the serialised
GATT queue:

| # | Characteristic | Wire format | Decoded as |
|---|---|---|---|
| 1 | VehicleType | 1 byte | Unsigned integer, kept as a number |
| 2 | DisplayCapability | Bit mask in the first byte | Raw bytes kept whole. See [From identity to capabilities](#from-identity-to-capabilities) |
| 3 | SwitchType | 1 byte | `SwitchType` enum |
| 4 | CategoryId | 1 byte | Unsigned integer, kept as a number |
| 5 | SeriesCode | 2 bytes, unsigned 16-bit little-endian | Four uppercase hex digits |
| 6 | DestinationId | 1 byte | `DestinationId` enum |

Then one optional read from the DFU service:

| Characteristic | Wire format | Decoded as |
|---|---|---|
| FirmwareVersion | 2 bytes: major, minor | Each byte as two decimal digits, joined by a dot |

Parsing rules (`VehicleInfoParsers.kt`, `FirmwareVersion.kt`):

- **Single-byte fields** use the first byte, read as unsigned. An empty value reads as 0.
- **SeriesCode** must be exactly 2 bytes. The two bytes form a little-endian 16-bit value, printed
  as four uppercase hex digits. Any other length gives an empty series code. A CB650R reads these
  two bytes, series `0536`:

<!-- vector: sab/protocol/src/test/kotlin/com/opensab/sab/protocol/vehicle/VehicleInformationParserTest.kt#parseSeriesCode_realFieldTelemetryCb650r_returns0536 -->
```hex
36 05
```

- **FirmwareVersion** needs at least 2 bytes, otherwise there is no version. Each byte is printed as
  a decimal number with two digits, so these bytes read as version `10.12`:

<!-- vector: sab/protocol/src/test/kotlin/com/opensab/sab/protocol/vehicle/FirmwareVersionParserTest.kt#parseVersionWithSingleDigitHexFormat -->
```hex
0A 0C
```

- **Signed bytes**: codes are compared as unsigned values. The byte Kotlin sees as `-1` is `0xFF`,
  the sentinel for "unknown" in both enums below.

OpenSAB does not decode VehicleType or CategoryId into named values. It keeps the numbers and
nothing depends on them.

## Destination and switch type

### DestinationId

DestinationId names the market the bike was built for. It is a catalogue of 35 markets, not a list
of continents (`DestinationId.kt`).

| Code | Market | Code | Market |
|---|---|---|---|
| 0 | Default | 18 | EU, type 2 |
| 1 | EU | 19 | France, type 2 |
| 2 | Germany | 20 | Germany, type 2 |
| 3 | France | 21 | Japan, type 2 |
| 4 | America | 22 | Latin America |
| 5 | California | 23 | Cambodia |
| 6 | Japan | 24 | Malaysia |
| 7 | Australia | 25 | Myanmar |
| 8 | Brazil | 26 | Singapore |
| 9 | Mexico | 27 | Russia |
| 10 | South Korea | 28 | Taiwan |
| 11 | Canada | 29 | Hong Kong |
| 12 | Switzerland | 30 | Gulf countries |
| 13 | Thailand | 31 | Philippines |
| 14 | China | 32 | Laos |
| 15 | Indonesia | 33 | Turkey |
| 16 | India | 34 | Peru |
| 17 | Vietnam | `0xFF` | Unknown |

OpenSAB shows the destination on the dashboard. Nothing in the session depends on it.

### SwitchType

SwitchType names the handlebar switchgear variant (`SwitchType.kt`):

| Code | Value |
|---|---|
| `0x00` | `RESERVED` |
| `0x01` | `TYPE_A` |
| `0x02` | `TYPE_B` |
| `0xFF` | `UNKNOWN` |

The names say nothing about how many directions or keys the switchgear has, because the protocol
does not say either. OpenSAB shows the value on the dashboard, and input handling does not change
with it. Button events are described in [[Handlebar Input]].

For both enums, a code outside the table decodes to `UNKNOWN` and logs a warning. It never fails
the identity step.

## From identity to capabilities

What the phone may send to a cluster comes from two sources. Neither is enough on its own
(`sab/session/src/main/kotlin/com/opensab/sab/session/vehicle/VehicleCapabilities.kt`).

**1. What the BTU declares: DisplayCapability.** The first byte is a bit mask:

| Bit | Mask | Name | What OpenSAB does with it |
|---|---|---|---|
| 0 | `0x01` | `INDICATOR` | Reads and logs it. Nothing depends on it |
| 1 | `0x02` | `POP_UP_DISPLAY` | Allows modal pop-ups (see below) |
| 2 | `0x04` | `MYSTERY_BOX` | Reads and logs it. Nothing depends on it |

These are bits, not a list of ids. A value of `0x07` declares all three, which is what a CB650R
reports. Only the first byte is read, and an empty value declares nothing.

**2. What the rider declares: the cluster display.** No characteristic says whether the panel is
a colour screen or a segment display. OpenSAB asks the rider when a new bike is paired and stores
the answer in the bike's profile (`VehicleProfile.kt`): `COLOR` or `SEGMENT`. The profile also holds
an optional name and a body style, which only change icons in the app.

The two combine into two flags:

| Flag | Rule |
|---|---|
| Colour | The rider declared `COLOR` |
| Modals | Colour **and** the BTU declared `POP_UP_DISPLAY` |

The stricter source wins. A segment cluster gets no colour and no modals, even if the BTU declares
`POP_UP_DISPLAY`. A colour cluster whose BTU does not declare the bit gets colour but no modals.

The capabilities are computed once per session, right after the identity read and before the first
frame goes out. A change to the profile in Settings applies from the next connection.

What changes on the wire (`sab/session/src/main/kotlin/com/opensab/sab/session/projection/VehicleFramePolicy.kt`):

- **Without colour**, every colour field collapses onto the two colours the protocol guarantees.
  Background fields become pure black and everything drawn on top becomes pure white. The choice
  follows the field's role, not the colour's brightness. A field with no value stays absent, so no
  byte offsets move. Text is folded to printable ASCII, since segment panels have no accented glyphs.
- **Without modals**, a pop-up the engine is asked to show lights the matching bit of the
  ACTIVE_INDICATORS frame instead. See [[Projection Frames]].

The degradation happens in one place, just before a frame is encoded. The pages that build frames
never know which cluster they are drawing for.

## Unknown bikes

OpenSAB has no catalogue of models. It never looks up a series code to decide what a bike can do. A
bike it has never seen works the same way as a known one:

- **Before any bike is identified**, and again after a session closes, the capabilities are
  permissive: colour, and all three DisplayCapability bits. Nothing is degraded until a cluster has
  been read.
- **A bike with no stored profile** (for example one paired before profiles existed) is treated as
  `COLOR` with a generic body style. The rider can correct it once in Settings.
- **The default name** is `Honda` followed by the series code, or `Honda Motorcycle` when the series
  code is empty. The rider can rename the bike.
- **Unknown enum codes** decode to `UNKNOWN` and never stop the session.
- **A missing firmware version** is not an error. The version is absent.

There is one hard requirement. All six Vehicle Information reads must succeed. If one of them fails
at the GATT level, the identity step fails and the session closes before assignment.

# Vehicle Identity

After the [[Security Handshake]] succeeds and before [[Function Assignment]], the phone reads the
bike's identity characteristics. Combined with the rider's saved display profile, these values
determine the bike's default display name and which projection features the cluster receives.

Code: `sab/session/src/main/kotlin/com/opensab/sab/session/vehicle/VehicleInfoReader.kt` (the reads)
and `sab/protocol/src/main/kotlin/com/opensab/sab/protocol/vehicle/` (the parsers and enums).

## Device Information Service

OpenSAB defines a six-field model (`DeviceInformation.kt`) for the standard Bluetooth Device
Information Service (`0x180A`), but `VehicleInfoReader` does not query it and nothing in the session
depends on it. Firmware version is read from the DFU service instead.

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

OpenSAB stores `VehicleType` and `CategoryId` as raw unsigned integers without decoding or branching
on them.

## Destination and switch type

### DestinationId

`DestinationId` (`DestinationId.kt`) encodes the bike's target market across 35 country and region
codes plus `0xFF` for unknown:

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

The protocol does not map `TYPE_A` or `TYPE_B` to a specific switch layout or button count. OpenSAB
displays the value on the dashboard without changing input handling (see [[Handlebar Input]]).

For both enums, any code outside the table decodes to `UNKNOWN` with a warning and does not fail the
identity step.

## From identity to capabilities

Cluster capabilities
(`sab/session/src/main/kotlin/com/opensab/sab/session/vehicle/VehicleCapabilities.kt`) combine two
inputs:

**1. BTU declaration (`DisplayCapability`).** Byte 0 is a bitmask:

| Bit | Mask | Name | What OpenSAB does with it |
|---|---|---|---|
| 0 | `0x01` | `INDICATOR` | Reads and logs it. Nothing depends on it |
| 1 | `0x02` | `POP_UP_DISPLAY` | Allows modal pop-ups (see below) |
| 2 | `0x04` | `MYSTERY_BOX` | Reads and logs it. Nothing depends on it |

Only byte 0 is read, and an empty value enables no flags. A value of `0x07` sets all three bits,
which is what a CB650R reports.

**2. Rider declaration (cluster display).** No GATT characteristic reports whether the panel is a
colour TFT or a segment display. OpenSAB asks the rider when pairing a new bike and stores the
choice in `VehicleProfile.kt` (`COLOR` or `SEGMENT`). The profile also holds an optional name and
body style used only for app UI icons.

The two inputs combine into two flags:

| Flag | Rule |
|---|---|
| Colour | The rider declared `COLOR` |
| Modals | Colour **and** the BTU declared `POP_UP_DISPLAY` |

Both conditions are required for modals: a segment cluster gets neither colour nor modals even if
`POP_UP_DISPLAY` is set, and a colour cluster without `POP_UP_DISPLAY` gets colour only.

Capabilities are computed once per session after the identity read and before the first frame is
sent. Profile changes in Settings take effect on the next connection.

Wire-level downgrades (`sab/session/src/main/kotlin/com/opensab/sab/session/projection/VehicleFramePolicy.kt`):

- **Without colour**, every colour field collapses onto the two colours the protocol guarantees:
  backgrounds become pure black and foregrounds become pure white, chosen by field role rather than
  colour brightness. Absent fields stay omitted so no byte offsets move. Text is folded to
  printable ASCII because segment panels lack accented glyphs.
- **Without modals**, any popup request sets the matching bit in `ACTIVE_INDICATORS` instead. See
  [[Projection Frames]].

Downgrading runs in a single pass right before encoding, keeping page implementations independent of
the target display hardware.

## Unknown bikes

OpenSAB maintains no model lookup table and never infers capabilities from `SeriesCode`. Unseen
bikes follow the same defaults:

- **Before identification** (and after a session closes), capabilities default to permissive (colour
  plus all three `DisplayCapability` bits) so nothing is downgraded until a cluster has been read.
- **A bike with no stored profile** (such as one paired before profiles existed) defaults to `COLOR`
  with a generic body style and can be updated in Settings.
- **The default name** is `Honda` followed by the series code, or `Honda Motorcycle` when the series
  code is empty.
- **Unknown enum codes** decode to `UNKNOWN` without aborting the session.
- **Firmware version** is optional; if absent, no version is recorded.

All six Vehicle Information reads are mandatory: a GATT failure on any one of them aborts the
identity step and closes the session before assignment.

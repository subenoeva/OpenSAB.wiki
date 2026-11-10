# Enum Catalog

Every id the protocol puts in a byte, in one place. The code is the source of truth: each table
below is copied from a Kotlin enum, and if a table and the code ever disagree, the code is right.

| Enum | Source |
|---|---|
| `FunctionId` | `sab/protocol/src/main/kotlin/com/opensab/sab/protocol/assignment/FunctionId.kt` |
| `ColorId` | `sab/protocol/src/main/kotlin/com/opensab/sab/protocol/assignment/ColorId.kt` |
| `AssignmentStatus` | `sab/protocol/src/main/kotlin/com/opensab/sab/protocol/assignment/AssignmentStatus.kt` |
| `IconId` | `sab/protocol/src/main/kotlin/com/opensab/sab/protocol/projection/IconId.kt` |
| `ActiveIndicator` | `sab/protocol/src/main/kotlin/com/opensab/sab/protocol/projection/ActiveIndicator.kt` |
| `CommandId`, `BodyType`, `ReceiptStatus` | `sab/protocol/src/main/kotlin/com/opensab/sab/protocol/projection/Receipt.kt` |
| `DestinationId` | `sab/protocol/src/main/kotlin/com/opensab/sab/protocol/vehicle/DestinationId.kt` |
| `SwitchType` | `sab/protocol/src/main/kotlin/com/opensab/sab/protocol/vehicle/SwitchType.kt` |

All values are one byte. They are shown in hex, except icon ids, which the code writes in decimal
and which are shown here in both.

## FunctionId

The handlebar functions. The same byte is registered in [[Function Assignment]] and comes back on
the notification described in [[Handlebar Input]].

| Value | Name | Meaning |
|---|---|---|
| `0x01` | `PREVIOUS` | Previous |
| `0x02` | `NEXT` | Next |
| `0x03` | `BACK` | Back |
| `0x04` | `SELECT` | Select |
| `0x05` | `VOLUME_UP` | Volume up |
| `0x06` | `VOLUME_DOWN` | Volume down |
| `0x07` | `VOLUME_MUTE` | Mute |
| `0x08` | `MENU` | Menu |
| `0x09` | `MODE_SAB` | SAB mode verdict, see [[SAB Mode]] |
| `0x0A` | `MODE_HU` | HU mode verdict, see [[SAB Mode]] |

## ColorId

The 19 palette colours. The RGB is the default the app registers for that id (see
[[Function Assignment]]); ids 0 and 1 are fixed cluster colours and are not registered.

| Value | Name | Default RGB |
|---|---|---|
| `0x00` | `PURE_WHITE` | `#FFFFFF` |
| `0x01` | `PURE_BLACK` | `#000000` |
| `0x02` | `NEGATIVE` | `#D64747` |
| `0x03` | `POSITIVE` | `#38A843` |
| `0x04` | `GREEN_LIGHT` | `#309A87` |
| `0x05` | `GREEN` | `#247365` |
| `0x06` | `GREEN_DARK` | `#0B2722` |
| `0x07` | `PURPLE_LIGHT` | `#7846A3` |
| `0x08` | `PURPLE` | `#57327A` |
| `0x09` | `PURPLE_DARK` | `#271637` |
| `0x0A` | `BLUE_LIGHT` | `#457AB1` |
| `0x0B` | `BLUE` | `#345C86` |
| `0x0C` | `BLUE_DARK` | `#121F2C` |
| `0x0D` | `ORANGE_LIGHT` | `#D8842B` |
| `0x0E` | `ORANGE` | `#AA6927` |
| `0x0F` | `ORANGE_DARK` | `#4C280A` |
| `0x10` | `GREY_LIGHT` | `#717171` |
| `0x11` | `GREY` | `#4B4B4B` |
| `0x12` | `GREY_DARK` | `#272727` |

## AssignmentStatus

The status in an assignment result. `SUCCESS` and `ALREADY_REGISTERED` count as accepted.
`UNKNOWN` is what the parser returns for any other byte; it is not sent by the BTU.

| Value | Name | Meaning |
|---|---|---|
| `0x01` | `SUCCESS` | Record accepted |
| `0x0B` | `INVALID_ID` | The `FunctionId` or `ColorId` is out of range |
| `0x0C` | `INVALID_PARAMETERS` | The record is malformed |
| `0x0D` | `ALREADY_REGISTERED` | The BTU already holds the record |
| `0xFF` | `UNKNOWN` | Parser fallback for an unlisted byte |

## Projection commands

`CommandId`, the first byte of every frame. See [[Projection Frames]].

| Value | Name | Meaning |
|---|---|---|
| `0x01` | `MYSTERY_BOX` | A full screen; a body type byte follows |
| `0x02` | `POP_UP` | A modal popup, or its dismiss |
| `0x03` | `ACTIVE_INDICATORS_CONTROL` | The top bar status icons |
| `0x0A` | `REQUEST_SAB_MODE` | Asks for the screen |
| `0x0B` | `FIRMWARE_UPDATE` | Firmware update status |

## Body types

`BodyType`, field 5 of a `MYSTERY_BOX` screen frame, right after the header text. Its offset
varies with the length of that text.

| Value | Name |
|---|---|
| `0x01` | `MENU` |
| `0x02` | `LIVE_SCREEN` |

## Receipt status

`ReceiptStatus`, the status byte of a receipt. See [[Receipts And Errors]]. `SUCCESS` and
`SUCCESS_ALT` both count as success; `UNKNOWN` is the parser fallback for an unlisted byte.

| Value | Name |
|---|---|
| `0x01` | `SUCCESS` |
| `0x00` | `SUCCESS_ALT` |
| `0x0B` | `INVALID_COMMAND` |
| `0x0C` | `INVALID_PARAMETERS` |
| `0x0D` | `ALREADY_REGISTERED` |
| `0xFF` | `UNKNOWN` |

## ActiveIndicator

Bits of the two-byte mask in the `ACTIVE_INDICATORS_CONTROL` frame. They combine with OR.

| Bit | Name |
|---|---|
| `0x01` | `PHONE` |
| `0x02` | `NAVIGATION` |
| `0x04` | `MUSIC` |
| `0x08` | `MESSAGE` |
| `0x10` | `MUTE` |
| `0x20` | `NO_NETWORK` |

## DestinationId

The market the bike was built for. See [[Vehicle Identity]].

| Value | Name |
|---|---|
| `0x00` | `DEFAULT` |
| `0x01` | `EU` |
| `0x02` | `GERMANY` |
| `0x03` | `FRANCE` |
| `0x04` | `AMERICA` |
| `0x05` | `CALIFORNIA` |
| `0x06` | `JAPAN` |
| `0x07` | `AUSTRALIA` |
| `0x08` | `BRAZIL` |
| `0x09` | `MEXICO` |
| `0x0A` | `SOUTH_KOREA` |
| `0x0B` | `CANADA` |
| `0x0C` | `SWITZERLAND` |
| `0x0D` | `THAILAND` |
| `0x0E` | `CHINA` |
| `0x0F` | `INDONESIA` |
| `0x10` | `INDIA` |
| `0x11` | `VIETNAM` |
| `0x12` | `EU_TYPE2` |
| `0x13` | `FRANCE_TYPE2` |
| `0x14` | `GERMANY_TYPE2` |
| `0x15` | `JAPAN_TYPE2` |
| `0x16` | `LATIN_AMERICA` |
| `0x17` | `CAMBODIA` |
| `0x18` | `MALAYSIA` |
| `0x19` | `MYANMAR` |
| `0x1A` | `SINGAPORE` |
| `0x1B` | `RUSSIA` |
| `0x1C` | `TAIWAN` |
| `0x1D` | `HONG_KONG` |
| `0x1E` | `GULF_COUNTRIES` |
| `0x1F` | `PHILIPPINES` |
| `0x20` | `LAOS` |
| `0x21` | `TURKEY` |
| `0x22` | `PERU` |
| `0xFF` | `UNKNOWN` |

## SwitchType

The handlebar switchgear variant. See [[Vehicle Identity]].

| Value | Name |
|---|---|
| `0x00` | `RESERVED` |
| `0x01` | `TYPE_A` |
| `0x02` | `TYPE_B` |
| `0xFF` | `UNKNOWN` |

## IconId

Icon ids are one byte, and they are scoped to the field that carries them, not to one flat list.
`MENU_ARROW_LEFT`, `LIVE_ARROW_LEFT`, `POPUP_ARROW_LEFT`, `LIVE_CANCEL_ONE_BUTTON`, `POPUP_CANCEL`
and `CALL` are all `0x01`; the cluster tells them apart by which field holds the byte. Do not
renumber a group to remove a collision. Looking a name up from a bare id is ambiguous; it is only
safe where the field is known. The groups below follow the order in the file, and `0x00`
(`IC_NONE`) means no icon.

### No icon

| Value | Decimal | Name |
|---|---|---|
| `0x00` | 0 | `IC_NONE` |

### System & Navigation Arrows

| Value | Decimal | Name |
|---|---|---|
| `0x01` | 1 | `MENU_ARROW_LEFT` |
| `0x02` | 2 | `MENU_ARROW_RIGHT` |
| `0x03` | 3 | `MENU_ARROW_UP` |
| `0x04` | 4 | `MENU_ARROW_DOWN` |
| `0x05` | 5 | `MENU_ARROW_RIGHT_BIG` |
| `0x01` | 1 | `LIVE_ARROW_LEFT` |
| `0x02` | 2 | `LIVE_ARROW_RIGHT` |
| `0x03` | 3 | `LIVE_ARROW_UP` |
| `0x04` | 4 | `LIVE_ARROW_DOWN` |
| `0x01` | 1 | `POPUP_ARROW_LEFT` |
| `0x02` | 2 | `POPUP_ARROW_RIGHT` |
| `0x03` | 3 | `POPUP_ARROW_UP` |
| `0x04` | 4 | `POPUP_ARROW_DOWN` |

### Live Screen & Popup Action Buttons

| Value | Decimal | Name |
|---|---|---|
| `0x01` | 1 | `LIVE_CANCEL_ONE_BUTTON` |
| `0x02` | 2 | `LIVE_HANG_UP_ONE_BUTTON` |
| `0x03` | 3 | `LIVE_PLAY` |
| `0x04` | 4 | `LIVE_PAUSE` |
| `0x05` | 5 | `LIVE_NEXT` |
| `0x06` | 6 | `LIVE_RETRY` |
| `0x07` | 7 | `LIVE_SEND` |
| `0x08` | 8 | `LIVE_CANCEL_TWO_BUTTONS` |
| `0x09` | 9 | `LIVE_ACCEPT` |
| `0x0A` | 10 | `LIVE_VOLUME_DOWN` |
| `0x0B` | 11 | `LIVE_VOLUME_UP` |
| `0x0C` | 12 | `LIVE_HANG_UP_TWO_BUTTONS` |
| `0x0D` | 13 | `LIVE_CALL` |
| `0x0E` | 14 | `LIVE_REPLY` |
| `0x0F` | 15 | `LIVE_NEGATIVE` |
| `0x01` | 1 | `POPUP_CANCEL` |
| `0x02` | 2 | `POPUP_HANGUP` |
| `0x03` | 3 | `POPUP_CALL` |
| `0x04` | 4 | `POPUP_PLAY` |
| `0x05` | 5 | `POPUP_PAUSE` |
| `0x06` | 6 | `POPUP_NEXT` |
| `0x07` | 7 | `POPUP_RETRY` |
| `0x08` | 8 | `POPUP_SEND` |
| `0x09` | 9 | `POPUP_ACCEPT` |
| `0x0A` | 10 | `POPUP_VOLUME_DOWN` |
| `0x0B` | 11 | `POPUP_VOLUME_UP` |
| `0x0C` | 12 | `POPUP_REPLY` |

### Main Menu Categories

| Value | Decimal | Name |
|---|---|---|
| `0x01` | 1 | `CALL` |
| `0x02` | 2 | `NAVIGATION` |
| `0x03` | 3 | `MUSIC` |
| `0x04` | 4 | `MESSAGE` |
| `0x05` | 5 | `VOLUME` |
| `0x06` | 6 | `SEARCH` |
| `0x07` | 7 | `MIC` |
| `0x08` | 8 | `REVIEW` |
| `0x09` | 9 | `SEND` |

### Weather

| Value | Decimal | Name |
|---|---|---|
| `0x0A` | 10 | `WEATHER_SUNNY` |
| `0x0B` | 11 | `WEATHER_CLEAR` |
| `0x0C` | 12 | `WEATHER_SUN_AND_CLOUD` |
| `0x0D` | 13 | `WEATHER_CLOUDY` |
| `0x0E` | 14 | `WEATHER_RAIN` |
| `0x0F` | 15 | `WEATHER_STORM` |
| `0x10` | 16 | `WEATHER_SNOW` |
| `0x11` | 17 | `WEATHER_FOG` |
| `0x5A` | 90 | `FORECAST` |
| `0x5B` | 91 | `NO_WEATHER` |

### Lane Guidance

| Value | Decimal | Name |
|---|---|---|
| `0x12` | 18 | `DA_LANE_DOTS` |
| `0x13` | 19 | `DA_LANE_STRAIGHT_TALL` |
| `0x14` | 20 | `DA_LANE_STRAIGHT` |
| `0x15` | 21 | `DA_LANE_STUB` |
| `0x16` | 22 | `DA_LANEGUIDANCE_TICK` |
| `0x17` | 23 | `DA_LANE_NORMAL_SHORT` |
| `0x18` | 24 | `DA_LANE_NORMAL` |
| `0x19` | 25 | `DA_LANE_SHARP_SHORT` |
| `0x1A` | 26 | `DA_LANE_SHARP` |
| `0x1B` | 27 | `DA_LANE_SLIGHT_TALL` |
| `0x1C` | 28 | `DA_LANE_SLIGHT` |
| `0x1D` | 29 | `DA_LANE_UTURN_SHORT` |
| `0x1E` | 30 | `DA_LANE_UTURN` |
| `0x1F` | 31 | `DA_LANE_NORMAL_SHORT_LEFT` |
| `0x20` | 32 | `DA_LANE_NORMAL_LEFT` |
| `0x21` | 33 | `DA_LANE_SHARP_SHORT_LEFT` |
| `0x22` | 34 | `DA_LANE_SHARP_LEFT` |
| `0x23` | 35 | `DA_LANE_SLIGHT_TALL_LEFT` |
| `0x24` | 36 | `DA_LANE_SLIGHT_LEFT` |
| `0x25` | 37 | `DA_LANE_UTURN_SHORT_LEFT` |
| `0x26` | 38 | `DA_LANE_UTURN_LEFT` |

### Turn-by-Turn Drive Assist Maneuvers

| Value | Decimal | Name |
|---|---|---|
| `0x27` | 39 | `DA_TURN_STRAIGHT` |
| `0x28` | 40 | `DA_TURN_ARRIVE` |
| `0x29` | 41 | `DA_TURN_DEPART` |
| `0x2A` | 42 | `DA_TURN_GENERIC_MERGE` |
| `0x2B` | 43 | `DA_TURN_MYLOCATION` |
| `0x2C` | 44 | `DA_TURN_RIGHT` |
| `0x2D` | 45 | `DA_TURN_SHARP_RIGHT` |
| `0x2E` | 46 | `DA_TURN_SLIGHT_RIGHT` |
| `0x2F` | 47 | `DA_TURN_UTURN` |
| `0x30` | 48 | `DA_TURN_FORK_RIGHT` |
| `0x31` | 49 | `DA_TURN_GENERIC_ROUNDABOUT` |
| `0x32` | 50 | `DA_TURN_RAMP_RIGHT` |
| `0x33` | 51 | `DA_TURN_ROUNDABOUT_EXIT` |
| `0x34` | 52 | `DA_TURN_ARRIVE_RIGHT` |
| `0x35` | 53 | `DA_TURN_LEFT` |
| `0x36` | 54 | `DA_TURN_SHARP_LEFT` |
| `0x37` | 55 | `DA_TURN_SLIGHT_LEFT` |
| `0x38` | 56 | `DA_TURN_UTURN_LEFT` |
| `0x39` | 57 | `DA_TURN_FORK_LEFT` |
| `0x3A` | 58 | `DA_TURN_GENERIC_ROUNDABOUT_LEFT` |
| `0x3B` | 59 | `DA_TURN_RAMP_LEFT` |
| `0x3C` | 60 | `DA_TURN_ROUNDABOUT_EXIT_LEFT` |
| `0x3D` | 61 | `DA_TURN_ARRIVE_LEFT` |

### Roundabouts Right

| Value | Decimal | Name |
|---|---|---|
| `0x3E` | 62 | `DA_TURN_ROUNDABOUT_1` |
| `0x3F` | 63 | `DA_TURN_ROUNDABOUT_2` |
| `0x40` | 64 | `DA_TURN_ROUNDABOUT_3` |
| `0x41` | 65 | `DA_TURN_ROUNDABOUT_4` |
| `0x42` | 66 | `DA_TURN_ROUNDABOUT_5` |
| `0x43` | 67 | `DA_TURN_ROUNDABOUT_6` |
| `0x44` | 68 | `DA_TURN_ROUNDABOUT_7` |
| `0x45` | 69 | `DA_TURN_ROUNDABOUT_8` |

### Roundabouts Left

| Value | Decimal | Name |
|---|---|---|
| `0x46` | 70 | `DA_TURN_ROUNDABOUT_1_LEFT` |
| `0x47` | 71 | `DA_TURN_ROUNDABOUT_2_LEFT` |
| `0x48` | 72 | `DA_TURN_ROUNDABOUT_3_LEFT` |
| `0x49` | 73 | `DA_TURN_ROUNDABOUT_4_LEFT` |
| `0x4A` | 74 | `DA_TURN_ROUNDABOUT_5_LEFT` |
| `0x4B` | 75 | `DA_TURN_ROUNDABOUT_6_LEFT` |
| `0x4C` | 76 | `DA_TURN_ROUNDABOUT_7_LEFT` |
| `0x4D` | 77 | `DA_TURN_ROUNDABOUT_8_LEFT` |

### Special Indicators

| Value | Decimal | Name |
|---|---|---|
| `0x4E` | 78 | `DA_TURN_FERRY` |
| `0x4F` | 79 | `DA_YENS` |
| `0x50` | 80 | `DA_CONSTRUCTION` |
| `0x51` | 81 | `DA_ROTATE` |
| `0x52` | 82 | `DA_ROTATE_LEFT` |
| `0x53` | 83 | `DA_FLAG_END` |
| `0x54` | 84 | `DA_FLAG_A` |
| `0x55` | 85 | `DA_FLAG_B` |

### Telephony, firmware update and volume

| Value | Decimal | Name |
|---|---|---|
| `0x56` | 86 | `DFU_WARNING` |
| `0x57` | 87 | `DFU_DOWNLOAD` |
| `0x58` | 88 | `DFU_UPLOAD` |
| `0x59` | 89 | `LOADING` |
| `0x5C` | 92 | `ACTIVE_NAVIGATION` |
| `0x5D` | 93 | `ACTIVE_CALL` |
| `0x5E` | 94 | `ACTIVE_MUSIC` |
| `0x5F` | 95 | `NEARBY_PLACES` |
| `0x60` | 96 | `FAVORITE_PLACE` |
| `0x61` | 97 | `NO_FAVORITE` |
| `0x62` | 98 | `PLACE_RESULT` |
| `0x63` | 99 | `NO_RESULTS` |
| `0x64` | 100 | `NO_NETWORK` |
| `0x65` | 101 | `CANCEL` |
| `0x66` | 102 | `NAVIGATION_ENDED` |
| `0x67` | 103 | `FAVORITE_CONTACT` |
| `0x68` | 104 | `CONTACT_RESULT` |
| `0x69` | 105 | `SIM` |
| `0x6A` | 106 | `HANG_UP` |
| `0x6B` | 107 | `INCOMING_CALL` |
| `0x6C` | 108 | `INCOMING_MESSAGE` |
| `0x6D` | 109 | `REPLY` |
| `0x6E` | 110 | `RETRY` |
| `0x6F` | 111 | `MUSIC_PLAYER` |
| `0x70` | 112 | `GAS_STATION` |
| `0x71` | 113 | `ATM` |
| `0x72` | 114 | `PARKING` |
| `0x73` | 115 | `CONVENIENCE_STORE` |
| `0x74` | 116 | `REPAIR_SHOP` |
| `0x75` | 117 | `VOLUME_STATIC` |
| `0x76` | 118 | `VOLUME_LEVEL_0` |
| `0x77` | 119 | `VOLUME_LEVEL_1` |
| `0x78` | 120 | `VOLUME_LEVEL_2` |
| `0x79` | 121 | `VOLUME_LEVEL_3` |
| `0x7A` | 122 | `VOLUME_LEVEL_4` |
| `0x7B` | 123 | `VOLUME_LEVEL_5` |

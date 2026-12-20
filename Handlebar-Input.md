# Handlebar Input

The BTU forwards raw handlebar button presses to the phone as single-byte function ids without
attaching screen context or semantics. This page documents the wire format and how OpenSAB
dispatches incoming events.

## One byte per press

Presses arrive as notifications on **FunctionNotificationSource**, in the DataCommunication service
(UUIDs on [[BLE Transport]]). The same characteristic carries the cluster's mode changes, see
[[SAB Mode]].

Each notification holds one byte, a `FunctionId`:

```
[ functionId : 1 byte ]
```

OpenSAB reads only the first byte of the value
(`sab/protocol/src/main/kotlin/com/opensab/sab/protocol/input/FunctionNotificationParser.kt`).

Two conditions must hold before any press arrives:

- **The function is registered.** The BTU only reports functions the phone registered during
  [[Function Assignment]]. A button whose function was not registered stays silent.
- **Notifications are armed.** The phone enables notifications on FunctionNotificationSource
  before anything is written to the DataCommunication service, and waits up to 2 seconds for the
  subscription to arm. If it times out, the connection fails, because without this subscription the
  phone receives neither button presses nor [[SAB Mode]] verdicts.

Code: `sab/session/src/main/kotlin/com/opensab/sab/session/input/InputDispatcher.kt`.

## Buttons 1-8 and modes 9-10

Ten values are defined: `0x01` through `0x08` report button presses, while `0x09` and `0x0A` report
cluster display mode transitions.

| Byte | `FunctionId` | Event |
|---|---|---|
| `0x01` | `PREVIOUS` | Button press |
| `0x02` | `NEXT` | Button press |
| `0x03` | `BACK` | Button press |
| `0x04` | `SELECT` | Button press |
| `0x05` | `VOLUME_UP` | Button press |
| `0x06` | `VOLUME_DOWN` | Button press |
| `0x07` | `VOLUME_MUTE` | Button press |
| `0x08` | `MENU` | Button press |
| `0x09` | `MODE_SAB` | Mode change: the cluster shows the phone's frames |
| `0x0A` | `MODE_HU` | Mode change: the cluster shows its own screens |

The parser turns each byte into a `HandlebarEvent`
(`sab/protocol/src/main/kotlin/com/opensab/sab/protocol/input/HandlebarEvent.kt`):

- `0x01` to `0x08` become `ButtonPressed`, carrying the `FunctionId`.
- `0x09` and `0x0A` become `ModeChanged`, carrying `SAB_MODE` or `HU_MODE`.

The cluster returning to its own screens arrives like this:

<!-- vector: sab/protocol/src/test/kotlin/com/opensab/sab/protocol/input/FunctionNotificationParserTest.kt#parseMode9And10ReturnsModeChangedEvent -->
```hex
0A
```

Names reflect logical functions rather than physical switches; mapping physical gestures to
`FunctionId` values happens inside the motorcycle's switchgear and BTU. On a CB650R, for example, a
short press left sends `BACK` (a long press left is reported to send `MENU`, though not yet
confirmed in a recorded session).

The byte values are the same ones registered during assignment. The full list lives in
`sab/protocol/src/main/kotlin/com/opensab/sab/protocol/assignment/FunctionId.kt` and on
[[Enum Catalog]].

## Invalid payloads

The parser returns no event for:

- an empty notification;
- `0x00`;
- any value from `0x0B` to `0xFF`.

<!-- vector: sab/protocol/src/test/kotlin/com/opensab/sab/protocol/input/FunctionNotificationParserTest.kt#parseInvalidOrEmptyPayloadReturnsNull -->
```hex
0B
```

OpenSAB logs unrecognized payloads in hex and drops them without disturbing the session or guessing
a fallback button.

## From event to action

Button interpretation lives entirely on the phone: `SELECT` always arrives as `0x04`, and its effect
depends on the currently active screen.

Every event goes into a single stream in `DefaultInputDispatcher`. From there:

1. **Mode changes** update the dashboard mode. This is the only place the mode is set.
2. **Presses** go to the projection engine
   (`cluster/src/main/kotlin/com/opensab/cluster/BaseStateManager.kt`), which handles them in
   this order:
   - **Outside `SAB_MODE` the press is ignored.** The cluster is showing its own screens, so the
     rider cannot see what a press would change.
   - **An open pop-up takes it first.** `SELECT` and `BACK` dismiss it. Any other press is
     swallowed while the pop-up is up
     (`cluster/src/main/kotlin/com/opensab/cluster/PopupManager.kt`).
   - **Otherwise the page on top of the stack gets it.** Its `onInput` returns a navigation action:
     open a page, go back, replace the page, interrupt it, return to the root menu, redraw, or
     nothing.

Because the page decides, one `FunctionId` can do different things on different pages. A page can
also treat two ids as the same control. In a list, for example, `PREVIOUS` and `VOLUME_UP` both
move the cursor up. See [[Writing A Page]] for the page contract and [[Using The Cluster]] for
what each button does in practice.

### Presses from the app

Button presses from the app's cluster mirror enter the same `DefaultInputDispatcher` stream as
`ButtonPressed` events, so the engine handles them identically to physical handlebar presses (event
source is recorded for logging only). Just like handlebar input, app presses are dropped unless the
cluster is in `SAB_MODE`.

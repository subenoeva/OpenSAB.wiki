# Handlebar Input

The BTU reports handlebar presses to the phone. It sends no meaning with them: no screen, no
action, only which function was pressed. This page describes that byte and how OpenSAB turns it
into an action.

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
  subscription to be armed. If it is not armed in time, the connection fails: a session that
  cannot hear the handlebar, or the [[SAB Mode]] verdict, is of no use.

Code: `sab/session/src/main/kotlin/com/opensab/sab/session/input/InputDispatcher.kt`.

## Buttons 1-8 and modes 9-10

The byte takes ten values. The first eight are presses. The last two are not presses at all: they
are the cluster reporting its display mode.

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

The names describe functions, not physical buttons. Which switch on the handlebar sends which byte
depends on the motorcycle's switchgear. On a CB650R, for example, a short press left sends `BACK`.
A long press left has been reported to send `MENU`, but no recorded session confirms it yet. Either
way the BTU tells presses apart, and the phone only sees the resulting byte.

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

OpenSAB logs such a payload as unrecognized, with its bytes in hex, and drops it. Nothing else
happens: the session keeps running and the next valid byte is handled normally. An unknown byte
never becomes a guessed button.

## From event to action

The motorcycle does not know what a button means. `SELECT` is the same byte whether the rider is
in a menu, on the music screen or looking at an incoming call. The phone decides what it does,
based on what it is showing at that moment.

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

The dashboard in the app mirrors the cluster screen and lets the user press its buttons.
Those presses enter the same stream as handlebar presses, as `ButtonPressed` events. The engine
cannot tell them apart, so the app and the cluster always react the same way to the same press.
An event records where it came from, but only for the log.

The dispatcher refuses an app press unless the cluster has granted `SAB_MODE`, for the same reason
the engine ignores handlebar presses outside it.

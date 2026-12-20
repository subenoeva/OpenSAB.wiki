# SAB Mode

The instrument cluster operates in two display modes: its native instrument UI (`HU_MODE`) and
phone-projected frames (`SAB_MODE`). This page covers requesting screen handover, reading the mode
verdict, and handling transitions back to native screens.

## HU_MODE and SAB_MODE

| Mode | Who owns the screen | What happens to projected frames |
|---|---|---|
| `HU_MODE` | The cluster. It shows its native screens, such as the tachometer | The BTU acknowledges them but the cluster does not show them |
| `SAB_MODE` | The phone | The cluster draws them |

The cluster boots in `HU_MODE`. OpenSAB holds the mode as `DashboardMode`
(`sab/protocol/src/main/kotlin/com/opensab/sab/protocol/input/HandlebarEvent.kt`), and every
session starts at `HU_MODE` on the phone side too.

Until the cluster enters `SAB_MODE`, projected frames are silently discarded even though the BTU
still returns success receipts for them. As a result, a session can log clean frame receipts while
the cluster continues showing the stock tachometer.

## Requesting SAB mode

The phone asks for the screen with the `REQUEST_SAB_MODE` command, `0x0A`. The frame is two bytes,
written to the DataCommunication ControlPoint:

| Offset | Size | Content |
|---|---|---|
| 0 | 1 | Command, `0x0A` |
| 1 | 1 | `requestId` |

With `requestId` 5 the frame reads:

<!-- vector: sab/protocol/src/test/kotlin/com/opensab/sab/protocol/projection/FrameEncodingGoldenTest.kt#encodeGoldenVectorG1RequestSabMode -->
```hex
0A 05
```

The request comes last in the connection. By the time it is written, the phone has:

1. armed notifications on FunctionNotificationSource and on the ControlPoint, so both the receipt
   and the verdict can arrive;
2. run [[Function Assignment]], which registers `MODE_SAB` and `MODE_HU` along with the buttons;
3. started the projection engine, which stays silent until the verdict.

See the session diagram on [[Protocol Overview]] for the full order
(`sab/session/src/main/kotlin/com/opensab/sab/session/DefaultSessionPipeline.kt`).

The request goes through the same ControlPoint path as every frame. The phone writes it and waits
up to 2 seconds for its receipt
(`sab/session/src/main/kotlin/com/opensab/sab/session/projection/ControlPointGateway.kt`). If
that fails, OpenSAB logs it and carries on with the connection.

The app's dashboard can ask again during a live session, for example after the cluster has gone
back to its own screens. That path writes the same two-byte frame
(`cluster/src/main/kotlin/com/opensab/cluster/ClusterHandoverCoordinator.kt`).

## The verdict arrives as a 0x09 notification, never in the receipt

`REQUEST_SAB_MODE` triggers two separate notifications; only the second reports whether the cluster
handed over the screen.

**The receipt** comes back on the ControlPoint, as for any frame. It carries the command, the same
`requestId` and a status. Here is a receipt accepting the request above:

<!-- vector: sab/protocol/src/test/kotlin/com/opensab/sab/protocol/projection/ReceiptParserTest.kt#parseRequestSabModeReceipt -->
```hex
0A 05 01
```

This only says the BTU received the command. It does **not** say the cluster handed the screen
over. See [[Receipts And Errors]] for the receipt layout.

**The verdict** arrives on FunctionNotificationSource, the characteristic that also carries
handlebar presses. It is a single byte:

| Byte | Meaning |
|---|---|
| `0x09` | The cluster is now in `SAB_MODE`. The phone owns the screen |
| `0x0A` | The cluster is in `HU_MODE`. It owns the screen |

<!-- vector: sab/protocol/src/test/kotlin/com/opensab/sab/protocol/input/FunctionNotificationParserTest.kt#parseMode9And10ReturnsModeChangedEvent -->
```hex
09
```

`DefaultInputDispatcher`
(`sab/session/src/main/kotlin/com/opensab/sab/session/input/InputDispatcher.kt`) is the sole owner
of `DashboardMode` and updates it strictly from `0x09` and `0x0A` notifications on
FunctionNotificationSource, never from ControlPoint receipts.

Two trace details to account for:

- **Initial mode push on subscribe:** a few milliseconds after the phone arms notifications on
  FunctionNotificationSource, the BTU pushes `0x0A`. This reports the cluster's current state rather
  than rejecting `REQUEST_SAB_MODE`, and may arrive while the request is in flight. OpenSAB records
  `HU_MODE` as reported.
- **Value `0x0A` is reused across characteristics:** written to ControlPoint it is
  `REQUEST_SAB_MODE`, whereas notified on FunctionNotificationSource it means `HU_MODE`.

When `0x09` arrives, the projection engine mounts its root page and writes the first frame. From
then on the cluster renders every projected frame.

## There is no way back

The protocol defines no inverse command to return the cluster to `HU_MODE`. Only the rider can exit
`SAB_MODE` from the motorcycle controls.

When the cluster takes the screen back, the BTU sends `0x0A` on FunctionNotificationSource.
OpenSAB then (`cluster/src/main/kotlin/com/opensab/cluster/BaseStateManager.kt`):

- stops writing page frames, because the cluster would not show them;
- keeps its navigation stack, so the same page comes back with the screen;
- stops the redraw and voice work of the page that was on screen, so the phone does not keep
  talking about a page the rider can no longer see;
- ignores handlebar presses until the next `0x09`.

When `0x09` arrives again, the engine projects the page that was active.

When the session ends, the phone-side mode is reset to `HU_MODE`, so a new connection never
inherits a grant from the previous one.

## Watching the mode

Because a missing grant is invisible in the receipts, OpenSAB watches for it.
`SabModeWatchdog` (`sab/session/src/main/kotlin/com/opensab/sab/session/input/SabModeWatchdog.kt`)
starts right after the request is written. After **10 seconds** (the **Wait for the Cluster Screen** setting) it checks the mode:

- If the mode is `SAB_MODE`, it does nothing.
- Otherwise, it logs a warning that no `0x09` arrived and invokes its callback. On the dashboard,
  this displays a prompt suggesting the rider press the handlebar d-pad (the protocol reports no
  reason for keeping `HU_MODE`).

The watchdog is strictly observational: it never changes `DashboardMode` or closes the session.
Callback behaviour depends on the caller:

| Started by | On timeout |
|---|---|
| The connection pipeline | Logs that the engine is running blind: frames are acknowledged but not shown |
| A request from the app's dashboard | Marks the request as denied, so the dashboard offers it again |

A new request cancels any active watchdog before starting its own, so only one runs at a time.

When the watchdog fires, check the [[Function Assignment]] report immediately preceding the request:
if `MODE_SAB` or `MODE_HU` was not accepted, the cluster will not emit `0x09`.

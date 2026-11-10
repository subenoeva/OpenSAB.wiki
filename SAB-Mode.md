# SAB Mode

The instrument cluster has two display modes. In one it draws its own screens. In the other it
draws the frames the phone sends. This page covers how the phone asks for the screen, how it learns
the answer and what happens when the rider takes the screen back.

## HU_MODE and SAB_MODE

| Mode | Who owns the screen | What happens to projected frames |
|---|---|---|
| `HU_MODE` | The cluster. It shows its native screens, such as the tachometer | The BTU acknowledges them but the cluster does not show them |
| `SAB_MODE` | The phone | The cluster draws them |

The cluster boots in `HU_MODE`. OpenSAB holds the mode as `DashboardMode`
(`sab/protocol/src/main/kotlin/com/opensab/sab/protocol/input/HandlebarEvent.kt`), and every
session starts at `HU_MODE` on the phone side too.

Until the cluster moves to `SAB_MODE`, every frame the phone writes is lost. The BTU still answers
each one with a normal receipt, so from the phone's side nothing looks wrong. This is how a session
can look healthy in the log while the rider sees the stock tachometer.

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

The BTU answers the request in two separate ways, and only one of them says anything about the
screen.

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

OpenSAB changes its mode only on one of these two bytes. `DefaultInputDispatcher`
(`sab/session/src/main/kotlin/com/opensab/sab/session/input/InputDispatcher.kt`) is the single
place that writes the mode, and it does so only from FunctionNotificationSource. Deriving the mode
from the receipt, or from anything else, gives a session that logs success while the cluster keeps
its own screen.

Two details matter when reading a trace:

- **The BTU reports its current mode when the phone subscribes.** A few milliseconds after the
  phone arms notifications on FunctionNotificationSource, the BTU pushes a `0x0A`. That byte is
  state, not a reply to the request, and it can arrive while the request is still in flight.
  OpenSAB does not discard it. It records `HU_MODE`, which is true at that moment.
- **The `0x0A` notification is not the `0x0A` command.** The same value means `REQUEST_SAB_MODE`
  when the phone writes it to the ControlPoint, and `HU_MODE` when the BTU sends it on
  FunctionNotificationSource. The characteristic tells them apart.

When `0x09` arrives, the projection engine mounts its root page and writes the first frame. From
then on the cluster draws every frame.

## There is no way back

The protocol has no command to return the cluster to `HU_MODE`. The phone can only ask for the
screen. Giving it back is the rider's decision, made on the motorcycle.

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
- If not, it logs a warning that no `0x09` arrived and the cluster still owns the screen, then
  calls its callback. The dashboard card then suggests pressing the d-pad on the handlebar. That is
  a suggestion and not a diagnosis: the protocol cannot tell the app why the cluster kept its screen.

The watchdog only observes. It never sets the mode and never closes the session. What the callback
does depends on who started it:

| Started by | On timeout |
|---|---|
| The connection pipeline | Logs that the engine is running blind: frames are acknowledged but not shown |
| A request from the app's dashboard | Marks the request as denied, so the dashboard offers it again |

A new request cancels the previous watchdog before starting its own, so only one runs at a time.

A watchdog warning is where to start reading the log, not a diagnosis. It says the cluster did not
hand the screen over within 10 seconds. One known cause is an incomplete assignment: if the
`MODE_SAB` and `MODE_HU` records are not accepted, the `0x09` does not arrive. The assignment
report just before the request shows it. See [[Function Assignment]].

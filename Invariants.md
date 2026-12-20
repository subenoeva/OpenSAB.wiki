# Invariants

Four constraints shape most of the protocol, session and engine code in OpenSAB. Each one reflects either a firmware quirk on the bike or a concurrency bug we hit during real sessions, so it helps to know them before modifying the stack.

## 1. The cluster boots in HU_MODE and discards frames until asked

Right after a BLE connection comes up, the cluster shows its own native instrument UI (`HU_MODE`). Any projection frame the phone sends in this state is acknowledged by the BTU and then silently dropped until the phone writes `REQUEST_SAB_MODE` (`0x0A`) and the cluster switches to `SAB_MODE`.

The cluster confirms the mode switch with a `0x09` notification on the function notification channel, never in the `Receipt` of the `0x0A` write. The `Receipt` only tells you the BTU accepted the request bytes; the cluster itself decides whether to hand over the screen. There is also no command to switch back to `HU_MODE`, because returning to the native dashboard is always initiated by the rider on the bike. See [[SAB Mode]] for the wire details.

Ignoring this leads to two subtle bugs:

- Treating a successful `0x0A` receipt as screen ownership causes the engine to send frames that get acknowledged and discarded, while the logs look completely healthy. `SabModeWatchdog` (`sab/session/src/main/kotlin/com/opensab/sab/session/input/SabModeWatchdog.kt`) watches for this exact failure mode (frames acknowledged with no `SAB_MODE` grant).
- Trying to add a software "exit to bike UI" command hits a dead end. When the cluster switches back to `HU_MODE`, `BaseStateManager` (`cluster/src/main/kotlin/com/opensab/cluster/BaseStateManager.kt`) pauses frame emission while keeping its navigation stack intact, then re-projects the active page automatically if `SAB_MODE` returns.

## 2. Optional null fields write zero bytes

In projection frames, an absent optional ID is omitted completely from the payload rather than encoded as `0x00`. The binary writer enforces this with `putIdOrOmit` in `sab/protocol/src/main/kotlin/com/opensab/sab/protocol/projection/ProjectionBuffer.kt`.

Because the wire format is positional, every field's offset depends on the exact length of everything before it. Dropping an optional field shortens the frame. Writing a stray `0x00` shifts every subsequent byte by one, causing the BTU to reject the frame and report the offending offset in `Receipt.errorPosition`.

A handful of structures deliberately work the other way: for example, the optional action block inside a pop-up frame is zero-filled rather than omitted. The encoder makes that difference explicit at every call site by using a separate helper, `putIdOrZero`. See [[Projection Frames]] for the layouts and [[Receipts And Errors]] for how `errorPosition` maps back to fields.

This positional sensitivity is why protocol encoder tests start from hand-checked byte vectors and verify the exact bytes written to the wire. Checking decoded model fields alone will not catch a shifted offset.

## 3. PageProvider is the unit of screen and owns its mirror

A `PageProvider` combines four responsibilities in one class: building the wire frame (`render`), producing the phone-side dashboard twin of that frame (`mirror`), turning a handlebar input into a `NavigationAction` (`onInput`), and exposing repaint triggers (`invalidations`).

`mirror()` deliberately has no default implementation. If a default existed, a contributor could add a new screen that compiles without dashboard support, leaving the rider with a handlebar function that is invisible or unreachable on the phone. Keeping `render()` and `mirror()` on the same instance also prevents them from drifting out of sync, since both read the same snapshot of state at the same instant.

`cluster/src/test/kotlin/com/opensab/cluster/PageProviderMirrorContractTest.kt` verifies these guarantees across pages: every enabled mirror action produces an effect, no reachable handlebar function is missing from the mirror, slots never collide, and mirror text matches the projected frame. See [[Writing A Page]] for the full walkthrough.

## 4. Every shared resource has a single owner

Every coroutine scope, timer, counter and BLE write path has one explicit owner documented in its KDoc:

- `SabSessionController` is the sole creator, closer and state publisher for every `SabSession`.
- `ControlPointGateway` is the sole writer to the DataCommunication ControlPoint characteristic.
- `SerializedGattQueue` is the sole entry point for starting GATT operations.

Most of the painful bugs we ran into in early garage testing came from split or unclear ownership rather than bad business logic. Each component behaved properly in isolation, so unit tests passed, while concurrent callers interleaved ControlPoint commands or raced teardown against reconnection. One race tore down BLE notifications while leaving the session scope alive, so the app reported "connected" while zero frames reached the cluster.

Along the same lines, avoid treating a timeout by itself as proof that an operation failed. We have already seen GATT, bonding and projection timeouts fire while the underlying operation still completed. Whenever possible, assert on the observable effect (a frame reaching the wire, a matching receipt, a state transition) instead of waiting on a clock.

See [[Session Lifecycle]] for the complete ownership map from scan to teardown.

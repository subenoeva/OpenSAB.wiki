# Session Lifecycle

This page traces a connection from the initial scan or auto-reconnect trigger through to the first projected frame, along with who owns each resource along the way. For the byte-level sequence on the wire, see [[Protocol Overview]].

## Overview

```mermaid
graph TD
    scan["Scan screen, dashboard or ACL receiver"] --> launcher["SessionLauncher"]
    launcher --> service["SabConnectionService"]
    service -->|"SessionCommand"| controller["SabSessionController"]
    controller --> session["SabSession"]
    controller --> pipeline["DefaultSessionPipeline"]
    pipeline --> parts["Session participants: engine, sources, indicators"]
```

`SabConnectionService` is the only component that submits commands to `SabSessionController`. UI screens, broadcast receivers and background triggers all go through `SessionLauncher` so session state always stays synchronized with the foreground service.

## From trigger to SessionCommand

1. A connection starts in one of three ways: the rider picks a bike on the scan screen (`sab/session/ble`), taps connect on the dashboard, or the ACL broadcast receiver notices a saved BTU connecting.
2. All three callers invoke `SessionLauncher` (`app/src/main/java/com/opensab/app/service/SessionLauncher.kt`) with a `SessionOrigin` (`SCANNER`, `RECEIVER` or `DASHBOARD`).
3. `SessionLauncher` starts `SabConnectionService` as a foreground service via an `Intent`.
4. `SabConnectionService.onStartCommand` converts the intent into a `SessionCommand` (`Start` or `Disconnect`) and hands it to `SabSessionController`.

`SabConnectionService` keeps the Android process alive while a bike is connected, maintains the ongoing foreground notification, and stops itself once the controller returns to an idle state with nothing live or pending.

## SabSessionController

`SabSessionController` (`sab/session/src/main/kotlin/com/opensab/sab/session/SabSessionController.kt`) owns every `SabSession` instance and publishes `SabSessionState` (`Disconnected`, `Connecting(step)`, `Connected` or `Error`).

- Commands are processed sequentially on the controller's own coroutine. `submit()` is non-suspending, so the UI thread, receivers and service can enqueue commands without blocking.
- A `Start` for a bike that is already connecting or connected is ignored. A `Start` for a different bike closes the active session first with reason `REPLACED`.
- The connection attempt runs in a separate job on the controller's scope. If a `Disconnect` arrives while Android is still bonding (which can take up to 30 seconds), the controller cancels the attempt job directly instead of blocking the command queue.
- Teardown requests go through the same command queue. A dropped link or pipeline error enqueues a close rather than tearing down inline, guaranteeing that a queued `Start` only begins after the previous session finishes closing and logging.

Every session closes with one of four reasons: `DISCONNECT`, `LINK_LOST`, `PIPELINE_FAILED` or `REPLACED`.

## Connection attempt: bond, link and pipeline

For a new session, the controller runs three stages in order:

1. **Bond.** Ensures the motorcycle is paired at the Android Bluetooth layer before opening a GATT link ([[BLE Transport]]).
2. **Link.** Opens the `GattTransport`. If the transport cannot connect, the failure records the unreachable address.
3. **Pipeline.** Hands the open link to `DefaultSessionPipeline` (`sab/session/src/main/kotlin/com/opensab/sab/session/DefaultSessionPipeline.kt`), which reports progress back to the controller as `Connecting(step)`:

| Step | What happens | Reference |
|---|---|---|
| `NEGOTIATING_MTU` | Requests MTU 247 if the stack has not already negotiated it | [[BLE Transport]] |
| `ESTABLISHING_SECURITY` | Runs the key exchange and validation handshake | [[Security Handshake]] |
| `READING_VEHICLE_IDENTITY` | Reads identity and firmware characteristics and resolves bike capabilities | [[Vehicle Identity]] |
| `ARMING_CHANNELS` | Starts `ControlPointGateway` and the input notification listener before writing commands | [[Handlebar Input]] |
| `RUNNING_ASSIGNMENT` | Registers dynamic function IDs and colour palette entries | [[Function Assignment]] |
| `STARTING_ADAPTERS` | Starts `ScreenProjector` | [[Projection Frames]] |

Once the pipeline finishes those steps, it writes `REQUEST_SAB_MODE`, starts `SabModeWatchdog`, launches the five-second active-indicators keep-alive loop, and begins monitoring the link ([[SAB Mode]]). If any stage throws, the controller tears down the partial session and publishes `Error`. On success, it starts all registered `SessionParticipant`s and publishes `Connected`.

## Session participants

A `SessionParticipant` represents a component whose lifetime matches a single session: the projection engine, phone-side data sources, indicator translators and paired-bike persistence. Each participant implements `onSessionStarted` and `onSessionClosing`.

- Participants start in a fixed order after the pipeline connects, and each registers its close hook immediately on startup.
- All session work launches inside `session.scope`; participants do not create independent coroutine scopes.
- During teardown, participants close in reverse order before `session.scope` is cancelled, and `onSessionClosing` must stay synchronous and launch no new coroutines.

`EngineParticipant` in `:cluster` starts `BaseStateManager` on `session.scope`. From that point on, handlebar presses flow from `InputDispatcher` as `HandlebarEvent`s into the active `PageProvider`, which returns a `NavigationAction` that causes the engine to render and send the next frame through `ScreenProjector`.

## Resource ownership map

| Resource | Owner | Teardown |
|---|---|---|
| Session registry and published `SabSessionState` | `SabSessionController` | Lives for the process |
| Individual `SabSession` lifecycle | `SabSessionController` | Other components call `requestClose(reason)` |
| Session coroutine scope (`session.scope`) | `SabSession` | Cancelled by `close()` after close hooks run |
| Active connection attempt job | `SabSessionController` (on the controller scope) | Cancelled on disconnect, replace or completion |
| Notification subscriptions and cleanup hooks | Registered on `SabSession` via `onClose` at acquisition time | Executed in reverse registration order |
| DataCommunication ControlPoint writes | `ControlPointGateway` (FIFO queue, mutex, receipt subscription, 2000 ms receipt wait) | Stopped when the session closes |
| Raw GATT operations | `SerializedGattQueue` (one operation in flight, guarded by a watchdog) | Cleared on transport close |
| Screen-grant observation | `SabModeWatchdog` observes; `InputDispatcher` is the sole writer of mode state | Cancelled with the session |
| Five-second indicators keep-alive | Coroutine launched by `DefaultSessionPipeline` on `session.scope` | Cancelled with `session.scope` |
| Projection request IDs | `RequestIdGenerator` (single counter) | Reused across frames |
| Foreground service and notification | `SabConnectionService` | Stops itself when the controller goes idle |

## Why single ownership matters here

Four practical rules hold that table together:

- One owner creates and closes each resource; every other consumer receives a reference to it.
- Callers that detect a failure request teardown instead of performing it directly. `SabSession.requestClose` enqueues a close command on `SabSessionController`, so simultaneous failures (like a link drop racing a manual disconnect) serialize cleanly and only the first one sees the session as live.
- `session.scope` is single-threaded/confined, so state mutated exclusively on that scope needs no extra locks.
- A job that may cancel a scope must live outside that scope, which is why the connection attempt job runs on the controller's scope rather than `session.scope`.

Split-ownership bugs rarely surface in isolated unit tests because each component looks fine on its own. For example, tearing down BLE notifications while leaving `session.scope` running leaves the app reporting "connected" even though nothing reaches the cluster. `SessionLifecycleE2eTest` in `:app` exercises the full stack and inspects the bytes written to the wire after the scan screen closes so those regressions get caught early ([[Building And Testing]]).

For the concise summary of these rules, see [[Invariants]].

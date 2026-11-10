# Session Lifecycle

This page follows one connection from the scan to the first projected frame, and names the owner of
every resource on the way. The wire order of the same steps is on [[Protocol Overview]].

## The path in one picture

```mermaid
graph TD
    scan["Scan screen, dashboard or ACL receiver"] --> launcher["SessionLauncher"]
    launcher --> service["SabConnectionService"]
    service -->|"SessionCommand"| controller["SabSessionController"]
    controller --> session["SabSession"]
    controller --> pipeline["DefaultSessionPipeline"]
    pipeline --> parts["Session participants: engine, sources, indicators"]
```

Only `SabConnectionService` reaches the controller. Nothing else in the app can open or close a
session, or publish its state.

## From the scan to a command

1. The rider scans (`sab/session/ble`) and picks a bike, or the app reconnects a saved bike when
   the ACL receiver sees the BTU connect, or the rider presses connect on the dashboard.
2. Each of those three goes through `SessionLauncher`
   (`app/src/main/java/com/opensab/app/service/SessionLauncher.kt`) with a `SessionOrigin`:
   `SCANNER`, `RECEIVER` or `DASHBOARD`. None of them talks to the controller directly.
3. `SessionLauncher` starts `SabConnectionService` as a foreground service with an intent.
4. `SabConnectionService.onStartCommand` decodes the intent into a `SessionCommand` (`Start` or
   `Disconnect`) and submits it. It never opens a session itself.

The service exists to keep the process alive while the bike is connected. It shows the ongoing
notification and stops itself when the controller reports it is idle, with nothing live or pending.

## The controller

`SabSessionController` (`sab/session/src/main/kotlin/com/opensab/sab/session/SabSessionController.kt`)
is the sole owner of every `SabSession` and of the published `SabSessionState`
(`Disconnected`, `Connecting(step)`, `Connected`, `Error`).

- Commands are queued and handled one at a time on the controller's own coroutine. `submit` never
  suspends, so the UI thread, the receiver and the service can fire and forget.
- A `Start` for the bike that is already live or connecting is ignored. A `Start` for another bike
  closes the old session first (`REPLACED`).
- The connection attempt runs as a separate job. A `Disconnect` that arrives while the bond is still
  being made cancels that job directly, so the queue is never stuck behind a bond that can take up
  to 30 seconds.
- Closes go through the same queue. A link loss or a failed attempt enqueues a close instead of
  closing where it happened, so a `Start` queued behind a close opens only after the old session
  has logged that it closed.

A session closes for one of four reasons: `DISCONNECT`, `LINK_LOST`, `PIPELINE_FAILED` or
`REPLACED`.

## The attempt: bond, link, pipeline

For a new session the controller runs three steps in order:

1. **Bond.** Make sure the bike is paired at the Android level, before any GATT connection
   ([[BLE Transport]]).
2. **Link.** Open the GATT transport. If it cannot, the failure names the address that was
   unreachable.
3. **Pipeline.** `DefaultSessionPipeline`
   (`sab/session/src/main/kotlin/com/opensab/sab/session/DefaultSessionPipeline.kt`) does the rest
   and reports each `ConnectionStep` to the controller, which publishes it as
   `Connecting(step)`:

| Step | What happens | Page |
|---|---|---|
| `NEGOTIATING_MTU` | Ask for MTU 247 if the stack has not already agreed | [[BLE Transport]] |
| `ESTABLISHING_SECURITY` | Handshake and validation | [[Security Handshake]] |
| `READING_VEHICLE_IDENTITY` | Read identity and firmware, adopt the bike's capabilities | [[Vehicle Identity]] |
| `ARMING_CHANNELS` | Start the ControlPoint gateway and the input listener before any write | [[Handlebar Input]] |
| `RUNNING_ASSIGNMENT` | Register function ids and colours | [[Function Assignment]] |
| `STARTING_ADAPTERS` | Start the screen projector | [[Projection Frames]] |

After that the pipeline sends `REQUEST_SAB_MODE`, starts the `SabModeWatchdog`, starts the
five-second indicators keep-alive and starts watching the link ([[SAB Mode]]). If the pipeline
throws, the controller closes the partial session and publishes `Error`.

On success the controller runs the session participants and publishes `Connected`.

## Participants

A `SessionParticipant` is a resource that lives exactly as long as one session: the projection
engine, the phone-side sources, the indicator translators, the saving of a newly paired bike. Each
one has `onSessionStarted` and `onSessionClosing`.

- They start in a fixed order once the pipeline has connected. Each one's closing action is
  registered the moment it starts.
- They launch work only into `session.scope`, never into a scope of their own.
- They close in reverse order, before the scope is cancelled. Closing must not launch anything.

The engine (`EngineParticipant` in `cluster`) starts `BaseStateManager` on the session scope. From
there a handlebar press flows: `InputDispatcher` emits a `HandlebarEvent`, the engine hands it to
the active page, the page answers with a `NavigationAction` and the engine writes the new frame
through `ScreenProjector`.

## Who owns what

| Resource | Owner | How it ends |
|---|---|---|
| The set of sessions and their published state | `SabSessionController` | Lives for the process |
| One session, its close | `SabSessionController` (nobody else creates or closes) | Others may only ask with `requestClose(reason)` |
| The session scope | `SabSession` | Cancelled by `close`, after close actions ran |
| The connection attempt job | `SabSessionController`, on its own scope | Cancelled by a disconnect, a replace or completion |
| Every notification subscription and every close action | Registered on the session with `onClose` at the moment of acquisition | Run in reverse order |
| The write path to the DataCommunication ControlPoint | `ControlPointGateway`: one FIFO queue, one mutex, one subscription, a 2000 ms wait for the matching receipt | Stopped by the session |
| GATT operations | `SerializedGattQueue`: one in flight at a time, with a watchdog | |
| The question "did the cluster grant the screen?" | `SabModeWatchdog` observes; the mode itself is written only by the input dispatcher | Cancelled by the session |
| The five-second keep-alive | A coroutine launched by the pipeline on the session scope | Dies with the scope |
| Request ids | `RequestIdGenerator`, one counter | |
| The foreground service and its notification | `SabConnectionService` | Stops itself when the controller is idle |

## Single ownership

The pattern behind that table is the reason the code is shaped as it is.

- One owner creates the resource and ends it. Everyone else receives it.
- A holder that only needs to end it asks. `SabSession.requestClose` does not close: it hands the
  request to the controller, which decides. Two racing closes (a link loss and a rider's
  disconnect) are then ordered on one queue, and only the one that still finds its session live
  wins.
- The session scope is confined: one coroutine runs at a time. Code on it needs no lock for state
  it alone mutates.
- A coroutine that needs to cancel a scope must not be a child of that scope. That is why the
  attempt job runs on the controller's scope, not on the session's.

The failures this prevents do not show in a unit test, because each piece in isolation is correct.
One example: a session whose notification subscriptions were torn down while its scope stayed alive
logged "connected" and then never delivered a frame. The `SessionLifecycleE2eTest` in `:app` reads
the bytes that reach the wire after the scan screen is gone to keep that from coming back
([[Building And Testing]]).

See [[Invariants]] for the one-line version.

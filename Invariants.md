# Invariants

Four facts explain the shape of a lot of code. Each one costs a bad afternoon if you meet it by
accident. For each: what it is, why it holds, and what breaks if you ignore it.

## 1. The cluster boots in HU_MODE and discards everything until asked

**What.** After a connection the cluster shows its own screens (`HU_MODE`). Every frame the phone
writes is acknowledged and then thrown away, until the phone writes `REQUEST_SAB_MODE` (`0x0A`) and
the cluster moves to `SAB_MODE`.

The answer arrives as a `0x09` notification on the function notification channel. It never arrives
in the `Receipt` of the request. There is no command to go back to `HU_MODE`: taking the screen
back is the rider's call, on the bike.

**Why.** The mode belongs to the cluster, and the receipt only says the BTU accepted the bytes. The
wire format is on [[SAB Mode]].

**What breaks.** Two mistakes.

- Treating the receipt of the request as the grant. The engine paints into a cluster that is still
  discarding every frame, and nothing in the log looks wrong. `SabModeWatchdog`
  (`sab/session/src/main/kotlin/com/opensab/sab/session/input/SabModeWatchdog.kt`) exists to flag
  exactly this: frames acknowledged, none shown.
- Looking for a "go back" command. There is none. While the cluster is in `HU_MODE` the engine
  suspends emission and keeps its state, then re-projects the current page when `SAB_MODE` returns
  (`cluster/src/main/kotlin/com/opensab/cluster/BaseStateManager.kt`).

## 2. An optional field set to null writes no byte at all

**What.** In a frame, an optional id that has no value is left out of the byte stream. It is not
written as `0x00`. The encoder helper is `putIdOrOmit`
(`sab/protocol/src/main/kotlin/com/opensab/sab/protocol/projection/ProjectionBuffer.kt`).

**Why.** The frame layouts are positional. A field's meaning depends on how many bytes came before
it, so an absent optional field shortens the frame.

**What breaks.** Writing `0x00` for a missing field shifts every later offset by one. The BTU
rejects the frame and reports the offset it rejected in `Receipt.errorPosition`. A few layouts do
the opposite on purpose: the optional action block of a pop-up is zero-filled, not omitted. The
encoder spells that out with a different helper, `putIdOrZero`, so the choice is always visible at
the call site. The layouts are on [[Projection Frames]] and the error positions on
[[Receipts And Errors]].

This is why encoder tests start from byte vectors and check the bytes that reach the wire. Only a
test of the bytes catches a misplaced offset.

## 3. A PageProvider is the unit of screen, and it owns its mirror

**What.** A page is one class that renders a frame (`render`), builds the phone-side twin of that
frame (`mirror`), translates a handlebar press into a navigation action (`onInput`) and can ask for
a repaint (`invalidations`). The mirror has no default implementation, so a page that forgets it
does not compile.

**Why.** The dashboard on the phone shows what the cluster shows and lets the rider press the same
buttons. If the frame and its twin came from two places, they would disagree sooner or later. With
one instance, one instant and one state, they cannot.

**What breaks.** A page with no mirror is a function the rider has on the handlebar and not on the
phone. A mirror built from separate state can show a screen the bike is not showing. The contract
test `cluster/src/test/kotlin/com/opensab/cluster/PageProviderMirrorContractTest.kt` checks that
every enabled action has an effect, that no reachable function is hidden, that no two actions
collide and that the mirror text matches the frame. The details are on [[Writing A Page]].

## 4. Every shared resource has one owner

**What.** A coroutine scope, a timer, a counter, a write path: each has one explicit owner, and the
class documentation names it. Examples:

- `SabSessionController` is the only class that creates a session, closes it and publishes its
  state.
- `ControlPointGateway` is the only writer to the DataCommunication ControlPoint.
- `SerializedGattQueue` is the only place a GATT operation is started.

**Why.** The real bugs in this project were never wrong logic. They were two owners for one thing,
or none. Each piece in isolation did the right thing, so no unit test saw them.

**What breaks.** A second writer to the ControlPoint interleaves commands the bike takes one at a
time. A second closer races the first and can leave a scope alive with its notifications already
torn down: the log says "connected" and no frame reaches the cluster. A timeout is not evidence
either. Three times a timeout coexisted with the operation working underneath, so measure the
effect, not the wait.

The full walk-through, with each owner named, is on [[Session Lifecycle]].

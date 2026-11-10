# Writing A Page

A page is the unit of screen on the cluster. This page explains the contract, shows the smallest
useful page and lists what to check before you send one. Read [[Invariants]] first if you have not:
the mirror rule below comes from there.

## The contract

`PageProvider` lives in `cluster/src/main/kotlin/com/opensab/cluster/PageProvider.kt`:

```kotlin
interface PageProvider {
    val name: String
    val onResumeBehavior: ResumeBehavior
    fun render(requestId: Int): ProjectionFrame
    fun onInput(functionId: FunctionId): NavigationAction
    fun mirror(): MirrorPage
    val invalidations: Flow<Unit>
}
```

| Member | What it is for |
|---|---|
| `name` | Stable identifier for logs and stack diagnostics. It is also the page name shown on the mirror. |
| `onResumeBehavior` | `RETAIN` keeps the page's internal state (for example a list cursor) when it comes back after another page or a modal covered it. `DISCARD` rebuilds it from scratch. |
| `render(requestId)` | Builds the `ProjectionFrame` to write. The engine passes the `requestId`, so a page never counts its own. |
| `onInput(functionId)` | Turns a handlebar press into a `NavigationAction`. |
| `mirror()` | The phone-side twin of `render`, for the dashboard. |
| `invalidations` | A flow of ticks. Each tick asks the engine to render the page again. |

### NavigationAction

`onInput` answers with what the engine should do to the page stack
(`cluster/src/main/kotlin/com/opensab/cluster/NavigationAction.kt`):

| Action | Effect |
|---|---|
| `Next(page)` | Push a subpage. |
| `Pop` | Remove this page and restore the one underneath. |
| `Replace(page)` | Swap the page on top without touching the history. |
| `Interrupt(page)` | Inject a page in the priority stack, as an incoming call does. |
| `Reset` | Clear every stack and return to the root page. |
| `Invalidate` | Leave the stack alone and project the active page again. |
| `None` | The press was consumed with no visible effect. |

### Invalidations

Build `invalidations` from the state the page reads. `redrawOn(vararg sources: StateFlow<*>)` in
`cluster/src/main/kotlin/com/opensab/cluster/PageInvalidations.kt` merges them into one tick flow. It
drops each source's current value on purpose: the engine already rendered with it when it mounted the
page, so replaying it would draw twice. A page with nothing to watch uses `emptyFlow()`.

## Why mirror has no default

The dashboard on the phone shows what the cluster shows, and its buttons send the same presses the
handlebar does. `mirror()` returns that picture: a title, the lines of text, the accent colour and
the list of actions.

It has no default implementation for two reasons.

- A default (an empty page, say) would let a new page compile without a mirror. That page would be a
  function the rider has on the handlebar and not on the phone.
- The frame and its twin have to come from the same instance at the same instant, or they drift
  apart. Making the page write both, in its own file, is the simplest way to guarantee it. Build
  the mirror from `render(MIRROR_REQUEST_ID)` so the text cannot differ from the frame.

`mirrorPageOf(name, frame, actions)` builds the `MirrorPage` from a frame. Each `MirrorAction` says
what the action means (`MirrorActionToken`), which handlebar function it sends and where it sits on
the card (`MirrorSlot`). A slot is unique inside a page. If the page routes several functions to
the same effect, the extra ones go in `aliases`.

## A minimal page

This page shows a warning header and lets the rider go back or return to the root menu. It is the
music error page reduced to the essentials: no speech, no timer, no volume. It compiles against the
interface above.

```kotlin
package com.opensab.cluster

import com.opensab.cluster.mirror.MIRROR_REQUEST_ID
import com.opensab.cluster.mirror.MirrorAction
import com.opensab.cluster.mirror.MirrorActionToken
import com.opensab.cluster.mirror.MirrorPage
import com.opensab.cluster.mirror.MirrorSlot
import com.opensab.cluster.mirror.mirrorPageOf
import com.opensab.sab.protocol.assignment.FunctionId
import com.opensab.sab.protocol.projection.ProjectionFrame
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.emptyFlow

class NoticePage(private val header: String) : PageProvider {

    override val name: String = "NoticePage"

    override val onResumeBehavior: ResumeBehavior = ResumeBehavior.DISCARD

    override val invalidations: Flow<Unit> = emptyFlow()

    override fun render(requestId: Int): ProjectionFrame =
        LiveScreenPresets.musicError(requestId = requestId, header = header)

    override fun mirror(): MirrorPage =
        mirrorPageOf(
            name,
            render(MIRROR_REQUEST_ID),
            actions = listOf(
                MirrorAction(MirrorActionToken.GO_BACK, FunctionId.BACK, MirrorSlot.LEFT),
                MirrorAction(MirrorActionToken.OPEN_ROOT_MENU, FunctionId.MENU, MirrorSlot.HEADER)
            )
        )

    override fun onInput(functionId: FunctionId): NavigationAction = when (functionId) {
        FunctionId.BACK -> NavigationAction.Pop
        FunctionId.MENU -> NavigationAction.Reset
        else -> NavigationAction.None
    }
}
```

The real page, `cluster/src/main/kotlin/com/opensab/cluster/music/MusicErrorPageProvider.kt`, adds
volume presses and a timer that pops it after a few seconds.

Points to notice:

- `render` takes the frame from `LiveScreenPresets`, which holds one function per screen layout.
  A new layout goes there so the frame is built in one place. The frame types themselves, and the
  rule about optional fields, are on [[Projection Frames]].
- Every function `onInput` reacts to is also a `MirrorAction`, either as its own action or as an
  alias. `BACK` and `MENU` are the two every page maps.
- The page holds no coroutine scope. It has no way to leak one.

### Pages that speak or work

Two optional interfaces in the same package add behaviour without giving the page a scope:

- `SpeakingPage` exposes what should be spoken while the page is mounted.
- `WorkingPage` has a `work()` that the engine runs while the page is mounted and cancels the moment
  it is not. It returns the navigation the page wants when the work ends. Do not wrap `work()` in a
  bare `runCatching`: cancelling is a normal end and the exception has to reach the job. See
  [[Contributing]].

Declare one only if the page does something. A page with nothing to do does not implement
`WorkingPage`.

## Getting the page onto the cluster

Pages are created by `PageProviderFactory`
(`cluster/src/main/kotlin/com/opensab/cluster/PageProviderFactory.kt`). Its implementation decides
which instances live for the whole session and which are created on demand. Add the creation
function there, and reach the page from an existing one with `Next` or `Replace`. The root menu
is `cluster/src/main/kotlin/com/opensab/cluster/rootmenu/RootMenuPageProvider.kt`.

Wording comes through `ClusterTextResolver` and `ClusterToken` in `cluster/text`, so the engine does
not know the phone's language. Cluster text has a byte budget, and a unit test checks it for every
translation.

## What to test

Test the page with plain JUnit. No Android is involved.

1. Call `render` with a request id and assert the frame fields you care about.
2. Call `onInput` for each function the page handles and assert the `NavigationAction`.
3. Add the page to `cluster/src/test/kotlin/com/opensab/cluster/PageProviderMirrorContractTest.kt`. It
   checks that every enabled mirror action does something, that no reachable function is missing
   from the mirror, that slots do not collide and that the mirror text equals the frame text.

If the page goes into the app, an end-to-end test in `:app` reads the bytes that reach the wire
([[Building And Testing]]).

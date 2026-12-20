# Writing A Page

A `PageProvider` represents one screen on the motorcycle cluster. This guide covers the interface contract, walks through a minimal implementation, and explains how to wire and test a new page. If you have not read [[Invariants]] yet, skim it first for the background on the mirror requirement.

## The PageProvider contract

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

| Member | Purpose |
|---|---|
| `name` | Stable identifier used in logs, stack diagnostics and the phone mirror. |
| `onResumeBehavior` | `RETAIN` preserves internal state (such as list selection) when the page resumes after another page or modal closes. `DISCARD` rebuilds it fresh. |
| `render(requestId)` | Produces the `ProjectionFrame` to send. The engine supplies `requestId`, so pages never track request counters themselves. |
| `onInput(functionId)` | Maps a handlebar `FunctionId` press to a `NavigationAction`. |
| `mirror()` | Produces the dashboard's phone-side representation of the same screen. |
| `invalidations` | Emits a `Unit` tick whenever backing state changes and the engine should re-render the page. |

### NavigationAction

`onInput` returns a `NavigationAction` (`cluster/src/main/kotlin/com/opensab/cluster/NavigationAction.kt`) telling the engine how to update the stack:

| Action | Effect |
|---|---|
| `Next(page)` | Push a subpage onto the active stack. |
| `Pop` | Remove the current page and restore the one beneath it. |
| `Replace(page)` | Swap the top page without modifying the rest of the stack. |
| `Interrupt(page)` | Push a page onto the priority stack (used for incoming calls and safety alerts). |
| `Reset` | Clear all stacks and return to the root menu. |
| `Invalidate` | Keep the stack unchanged and re-project the active page. |
| `None` | Consume the input with no navigation or redraw change. |

### Invalidations

Drive `invalidations` from the `StateFlow`s the page reads using `redrawOn(vararg sources: StateFlow<*>)` in `cluster/src/main/kotlin/com/opensab/cluster/PageInvalidations.kt`. `redrawOn` merges the flows and drops each source's initial replayed value (`drop(1)`), because the engine already called `render()` with that value when mounting the page. Notice the parameter type is `StateFlow<*>` rather than `Flow<*>` specifically so `drop(1)` cannot accidentally swallow a real event on a hot non-state flow. Static pages return `emptyFlow()`.

## Why mirror() has no default

The dashboard on the phone mirrors whatever the bike is currently displaying and exposes matching buttons that dispatch the same `FunctionId` values as the handlebar switches. `mirror()` returns that `MirrorPage` snapshot (title, text lines, accent colour and actions).

We intentionally left `mirror()` abstract without a default stub for two reasons:

- If a default existed, a new page could compile without exposing its controls to the dashboard, leaving phone users unable to operate a screen that works from the handlebars.
- Keeping `render()` and `mirror()` on the same `PageProvider` guarantees both read the exact same state at the same moment. Calling `render(MIRROR_REQUEST_ID)` inside `mirror()` ensures the mirrored text cannot drift away from the wire frame.

Use `mirrorPageOf(name, frame, actions)` to construct a `MirrorPage` from a rendered frame. Each `MirrorAction` pairs a semantic label (`MirrorActionToken`), the `FunctionId` it dispatches, and its card position (`MirrorSlot`). Slots must be unique within a page; if multiple handlebar functions trigger the same behaviour, list the extras in `aliases`.

## A minimal page

The example below displays a warning header and handles `BACK` and `MENU`. It is a stripped-down version of the music error screen (without speech, volume keys or an auto-dismiss timer) and compiles directly against `PageProvider`:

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

For the full production version with volume controls, TTS announcements and an auto-pop timer, look at `cluster/src/main/kotlin/com/opensab/cluster/music/MusicErrorPageProvider.kt`.

A few details worth following in every page:

- Build frames through `LiveScreenPresets` (or the corresponding menu/popup preset builder) so wire layouts stay centralized. See [[Projection Frames]] for frame formats and optional-field encoding.
- Map every `FunctionId` handled in `onInput` to a `MirrorAction` (either directly or via `aliases`). Almost every page handles `BACK` and `MENU`.
- Do not hold a `CoroutineScope` inside a page. Lifetime is managed by the engine so background work cannot outlive a popped screen.

### Pages that speak or run background work

Two optional interfaces in `com.opensab.cluster` let a page trigger TTS or run mounted work while keeping lifecycle ownership in `BaseStateManager`:

- `SpeakingPage` exposes `val speech: Flow<List<SpeechRequest>>`. The engine speaks emissions while the page is mounted and cuts off speech cleanly when the page is left.
- `WorkingPage` (internal to `:cluster`) defines `suspend fun work(): NavigationAction`. The engine launches `work()` once when the page mounts (not on redraws), cancels it as soon as the page unmounts, and applies the returned `NavigationAction` when `work()` finishes. Never wrap `work()` in a bare `runCatching`, because `CancellationException` must propagate when the engine unmounts the page (see [[Contributing]]).

Only implement `SpeakingPage` or `WorkingPage` when a page actually speaks or runs work.

## Wiring a page into the cluster

Pages are instantiated through `PageProviderFactory` (`cluster/src/main/kotlin/com/opensab/cluster/PageProviderFactory.kt`), which decides which pages live for the whole session and which are created on demand. Add a factory method there, then navigate to the new page with `NavigationAction.Next` or `NavigationAction.Replace` from an existing page (the top-level entry point is `cluster/src/main/kotlin/com/opensab/cluster/rootmenu/RootMenuPageProvider.kt`).

User-visible cluster text comes from `ClusterTextResolver` and `ClusterToken` in `cluster/text`, keeping Android string resources out of `:cluster`. Cluster text fields have strict byte budgets enforced across all translations by unit tests.

## Testing a new page

Page tests run as plain JVM JUnit tests in `:cluster`:

1. Call `render(requestId)` and assert the fields of the returned `ProjectionFrame`.
2. Call `onInput(functionId)` for every supported key and verify the returned `NavigationAction` and any side effects on fake domain managers.
3. Register the page in `cluster/src/test/kotlin/com/opensab/cluster/PageProviderMirrorContractTest.kt`. That contract suite verifies that every enabled mirror action has a real effect, no handled `FunctionId` is missing from the mirror, no two actions share a slot, and mirror text matches the rendered frame.

When wiring a new flow end to end into `:app`, add or extend a JVM end-to-end test in `app/src/test/java/com/opensab/app/e2e/` to inspect the bytes that actually reach the wire ([[Building And Testing]]).

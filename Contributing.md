# Contributing

Before writing code, read [[Architecture]], [[Invariants]] and [[Building And Testing]]. This page lays out the engineering conventions we follow and the practical reason behind each one.

If you ride a different Honda model and want to help expand compatibility without writing code, see [[Contributing Traces]]. Compatibility reports from untested Honda clusters are always welcome, as are independent client implementations built from our protocol docs (for instance, an iOS CoreBluetooth client written against [[Protocol Overview]]).

## Test first, starting from wire bytes

We follow strict TDD: write a failing test first, implement the minimum code to pass it, refactor, and make an atomic commit.

Whenever a change touches the BLE wire format, derive the failing test from **known byte vectors** taken from a capture or the protocol documentation, then build the encoder to match those bytes. Writing a test directly from your own implementation only verifies that the code agrees with itself, and we have had wire-format bugs pass unit tests that way in the past.

Do not delete tests to make a branch pass; the unit test suite should only grow or stay the same size.

## Single ownership of shared resources

Every coroutine scope, timer, counter and BLE write path must have one clear owner named in its KDoc: who creates it, who closes it, and who is only allowed to request a close. If that sentence is hard to write, the boundary probably needs another pass before merging.

Almost every tricky bug in this repository came from two components owning the same lifecycle rather than broken local logic, and isolated unit tests rarely catch those races. See [[Session Lifecycle]] for how the existing owners fit together.

Also avoid using timeouts as proof that an operation failed. We have seen GATT, bond and projection timeouts fire even when the operation succeeded underneath. Assert on the actual effect (bytes reaching the wire, a matching receipt, a state transition) instead of relying on elapsed time.

## Rules and disallowed patterns

| Avoid | Why | Use instead |
|---|---|---|
| Konsist | Its parser lags behind the Kotlin version we use and can fail silently, which is worse than having no check | Module boundaries enforced by Gradle/Kotlin, or ordinary unit tests |
| Robolectric | Pulling Android stubs onto the JVM classpath removes the structural pressure that keeps `:domain` and `:cluster` pure | Pure JVM tests above the adapter seam, plus real instrumented tests on a device when needed |
| Bare `runCatching` in `:sab:session` or BLE adapters | `runCatching` swallows `CancellationException`, letting cancelled coroutines keep running | `runCatchingCancellable` |
| `TODO()` | Compiles cleanly and crashes at runtime on a motorcycle | Finish the branch or leave the feature out |
| Constructor defaults hiding an injected dependency | Lets the app silently fall back to a stub if a Hilt binding goes missing | Pass production dependencies explicitly from Hilt modules; reserve defaults like `NoCuePlayer` and `NoInterruptions` for test harnesses |
| `Timber` outside `ui/` and log initialization | Bypassing `Log` drops entries from the on-device session journal | `com.opensab.logging.Log` |
| Mutating state outside an MVI reducer | Shared mutable UI state makes transitions hard to trace and test | Immutable `data class` / `sealed interface` models updated through the reducer |

Inside a `suspend` function, bare `runCatching` catches `CancellationException` and wraps it in a failed `Result`, breaking structured concurrency. Always use `runCatchingCancellable` in session, pipeline and BLE adapter code so cancellation propagates immediately.

Android adapters under `app/source/` stay thin on purpose so business logic can be tested as plain Kotlin without Robolectric or Konsist, leaving device or emulator tests for framework edge cases.

## Dependency injection

OpenSAB uses Hilt with one DI module per domain under `app/src/main/java/com/opensab/app/di/`.

A few engine classes accept test-friendly defaults such as `NoCuePlayer` or `NoInterruptions` so unit test harnesses do not have to wire audio or interruptions when testing unrelated pages. Production DI modules must always pass the real dependency explicitly so a missing binding fails the build instead of silently falling back to a no-op stub. Do not introduce new constructor defaults that production code could accidentally rely on.

## Logging

Write operational logs through `com.opensab.logging.Log`, which mirrors Timber's formatting API:

```kotlin
Log.i("Session command %s from %s (startId=%d)", kind, origin, startId)
Log.w(error, "SAB_MODE request did not succeed")
```

Use `Timber` directly only in `ui/` and in the logging setup classes (`OpenSabApplication`, `FileLoggingTree`, `TimberLogSink`). Everything else goes through `Log` so entries are captured in the session journal riders export from Settings ([[Troubleshooting]]).

Keep privacy in mind when adding log statements: session journals can already include contact names, phone numbers and message previews that reach the cluster, so avoid logging extra personal data unless it is strictly needed to diagnose a fault.

## Pull requests

- **Commits:** use Conventional Commits in English (`feat(cluster): ...`, `fix(session): ...`, `docs(wiki): ...`) with one atomic commit per green step. Explain why the change is needed alongside what changed.
- **Language:** write code, comments, KDoc, tests and commit messages in English.
- **Scope:** keep each pull request focused on a single topic. PRs are squashed on merge, so give the PR itself a semantic title.
- **KDoc:** focus on ownership, invariants, traps and rationale; skip narrating obvious code. Avoid linking from source comments to external or private documents.
- **Protocol updates:** if a real bike capture contradicts a protocol wiki page, update the wiki page in the same PR as the code change.
- **No personal data:** never include real Bluetooth MAC addresses, contact names, phone numbers or message contents in tests, fixtures, logs or PR descriptions. Use synthetic placeholders.

## Pre-PR checklist

1. Failing test written first (from byte vectors for any wire-format change).
2. Every new shared resource documents its single owner in KDoc.
3. No `TODO()`, no bare `runCatching` in session or BLE code, and no hidden production constructor defaults.
4. Operational logging goes through `com.opensab.logging.Log`.
5. `./gradlew unitTests` passes with no drop in test count, and `./gradlew :app:assembleDebug` succeeds.
6. Commit and PR messages follow Conventional Commits in English and explain the rationale.

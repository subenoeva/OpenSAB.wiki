# Contributing

Read [[Architecture]] and [[Invariants]] first, then [[Building And Testing]] to get a green build.
This page lists the working rules. Each comes with its reason, because a rule with no reason gets
argued with.

Riders with a different bike can help without writing code: see [[Contributing Traces]].

## Test first, starting from bytes

Development is strict TDD: a failing test, the minimum code to pass it, a refactor, then one atomic
commit.

For anything on the wire, the failing test starts from **byte vectors**, not from the implementation
you are about to write. Write the expected bytes by hand from what a trace or the protocol pages
show, then make the encoder produce them. A test derived from the code you have just written
proves that the code agrees with itself. Tests that encoded a wrong wire format have passed their
gate before.

The unit suite does not shrink. A change that deletes tests to go green is rejected.

## One owner per shared resource

Every coroutine scope, timer, counter and write path has one owner, named in the class's KDoc. When
you add one, write the sentence: who creates it, who ends it, who may only ask. If you cannot
write it, the design is not finished.

The reason is that the real bugs in this code base are ambiguous ownership, not wrong logic, and no
unit test sees them, because each piece in isolation does the right thing. The walk-through is on
[[Session Lifecycle]].

A timeout proves nothing. It has coexisted with a working operation more than once. Measure the
effect (a frame reached the wire, a receipt matched) and not the wait.

## Things that are not allowed

| Not allowed | Why | Do this instead |
|---|---|---|
| Konsist | Its parser lags the Kotlin version in use and would be wrong silently, which is worse than a check that never fails | Let the compiler and the module graph enforce it, or a plain test |
| Robolectric | It puts Android on the JVM classpath and removes the pressure that keeps the domain pure | Test platform code above the seam with pure tests, or on a real device |
| Bare `runCatching` in `:sab:session` or the BLE adapters | It also catches `CancellationException`, so cancelling a coroutine silently stops working | `runCatchingCancellable` |
| `TODO()` | It compiles and then throws at run time on a real bike | Finish it, or leave it out |
| Constructor defaults that hide an injected dependency | The Hilt graph stops being the single place that says what the app uses | Pass the real object explicitly from the module. Test-only stand-ins such as `NoCuePlayer` and `NoInterruptions` exist for harnesses |
| Timber outside `ui/` and the log installation | One logging path keeps the session journal complete | `com.opensab.logging.Log` |
| Mutation outside the MVI reducer | State that changes from anywhere cannot be reasoned about | `data class` and `sealed interface`, new state from the reducer |

Two of these deserve a sentence more.

**No Robolectric, no Konsist.** Platform code is small on purpose (see the adapters in
[[Architecture]]). What it does is tested on a device, and what it decides is tested as plain
Kotlin.

**Bare `runCatching`.** Inside a `suspend` function, `runCatching` turns a cancellation into a
failed `Result`. The coroutine then carries on after it was told to stop. `runCatchingCancellable`
rethrows the cancellation. There are two places where it matters most: the session code and the
BLE adapters.

## Dependency injection

Dependencies are injected with Hilt, and the graph is in `app/src/main/java/com/opensab/app/di/`,
one module per domain.

A constructor that gives a dependency a default value hides it from the graph. In the engine, a few
classes take a stand-in by default (`NoCuePlayer`, `NoInterruptions`) so a test harness that never
speaks does not have to declare a voice. Production never relies on that: the module passes the real
one explicitly, and the graph fails to build if the module stops providing it. Do not add a new
default that a production path could fall back on by accident.

## Logging

Log through `com.opensab.logging.Log`. It has the shape of Timber, so calls read the same:

```kotlin
Log.i("Session command %s from %s (startId=%d)", kind, origin, startId)
Log.w(error, "SAB_MODE request did not succeed")
```

Timber itself is for the UI layer and for installing the log sink. Everything else goes through
`Log`, which is what feeds the session journal that riders share ([[Troubleshooting]]).

Logs and journals contain names, numbers and message text. Do not log more personal data than you
need to explain a fault.

## Pull requests

- **Commits.** Semantic and in English: `feat(cluster): ...`, `fix(session): ...`, `docs(wiki): ...`.
  One atomic commit per green step. The message says why the change exists, not only what it does.
- **Language.** Code, comments, KDoc, tests and commit messages are in English.
- **Size.** Keep a pull request to one subject. It is squashed on merge, so the title should be a
  semantic commit message too.
- **KDoc.** Write it for what is not obvious: an owner, a trap, a reason. Do not narrate the code.
  Do not point from code to documents that live somewhere else.
- **Wire facts.** If a trace shows something different from what a protocol page says, fix the page
  in the same change as the code.
- **Personal data.** No addresses, names or message text in tests, logs or descriptions. Use
  placeholders.

## Checklist

1. A failing test came first, from byte vectors if it touches the wire.
2. Every new shared resource has a named owner in its KDoc.
3. No `TODO()`, no bare `runCatching` in session or BLE code, no new hidden constructor default.
4. Logging goes through `Log`.
5. `./gradlew unitTests` exits 0 and the test count did not drop; `./gradlew :app:assembleDebug`
   exits 0.
6. The commit message is semantic, in English, and says why.

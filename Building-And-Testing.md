# Building And Testing

How to build the app, run the tests and read the result. You need JDK 17 or newer and the Android SDK 37.
`local.properties` must point at the SDK (Android Studio writes it for you).

## Gradle commands

Run these from the project folder.

| Command | What it does |
|---|---|
| `./gradlew unitTests` | The whole unit suite, all seven modules, in one command |
| `./gradlew :cluster:test --tests "com.opensab.cluster.*"` | One package of one module |
| `./gradlew :cluster:test --tests "*NavigationStackTest"` | One class |
| `./gradlew :app:assembleDebug` | Build the debug APK, under `app/build/outputs/apk/debug/` |
| `./gradlew :app:connectedDebugAndroidTest` | Instrumented tests. Needs a device or emulator |
| `./gradlew koverHtmlReport` | Coverage report for the seven modules, at `app/build/reports/kover/html/index.html` |

`unitTests` takes several minutes on a cold build. `unitTests` also fails if a module has a unit-test
task that is not wired into it, so a new module cannot silently skip the suite.

A `--tests` filter that matches nothing fails the build. Use a package or class name that exists.

## Reading the result

**Do not pipe Gradle's output to judge the result.** A pipeline reports the exit code of its last
stage, so a `BUILD FAILED` piped through `tail` or `grep` reads as success. Look at Gradle's own
exit code first, then read the XML each module writes under `build/test-results/`. That also gives
the one-line summary:

```
find . -path '*/build/test-results/*' -name '*.xml' -not -path './build-logic/*' -print0 \
  | xargs -0 grep -ho 'tests="[0-9]*" skipped="[0-9]*" failures="[0-9]*" errors="[0-9]*"' \
  | awk -F'"' '{t+=$2;f+=$6;e+=$8} END {print "tests:",t,"failures:",f,"errors:",e}'
```

Two cautions about that count.

- After switching branches the folders still hold XML files from the old branch, and the total
  grows. Run `./gradlew clean` before you trust a number.
- After moving files between modules, add `--no-build-cache` so Gradle does not replay a stale result.

The suite does not shrink. Do not delete a test to make a build pass.

## Kinds of test

- **Unit tests** are JUnit 4, `kotlinx-coroutines-test` and Turbine. Names are camelCase sentences
  that state the case, for example `encodeGoldenVectorG4LiveScreenMinimal`. Each module tests
  its own code in `src/test`. Shared fakes live in each module's test fixtures, and other modules
  depend on them with `testFixtures(project(...))`.
- **Byte-level tests** in `:sab:protocol` start from known byte vectors, written before the encoder.
  See [[Contributing]].
- **JVM end-to-end tests** in `app/src/test/java/com/opensab/app/e2e/` assemble the real graph with
  doubles.
- **Instrumented tests** run on a device. Very little is covered this way; new UI is tested as pure
  logic on the JVM. Compose screens are not covered by instrumented tests.

No test uses Robolectric or Konsist. See [[Contributing]] for why.

## End-to-end tests

`SessionHarness` (`app/src/test/java/com/opensab/app/e2e/SessionHarness.kt`) wires the same pieces
`:app` uses at run time: the session controller, the pipeline, the engine, the pages, the sources
and the view models. It replaces only the edges: the GATT link, the bond, the launcher and the
platform sources, which are doubles.

`BtuSimulator` (`app/src/test/java/com/opensab/app/e2e/BtuSimulator.kt`) plays the motorcycle on top
of `MockGattTransport`. It answers the handshake, identity reads, assignments and every frame with a
receipt, and it lets a test emit a mode change or a handlebar press when the test wants.

The important property is that a test reads **the bytes that reach the wire**. Each write comes back
as a `WireFrame` with its command, its request id and the whole payload, so a test can argue about an
offset. That is the only way to catch a misplaced byte, which no isolated unit test sees. The
simulator also asserts that every write gets one receipt and that no request id is reused in a
session.

A typical test:

1. Build a `SessionHarness(backgroundScope)` and call `btu.boot()`.
2. Send an intent to a view model, such as connecting to a scanned device.
3. `runCurrent()` and assert the session state and the frames the simulator saw.
4. Have the simulator hand over the screen, press a function and assert what was painted.

`SessionLifecycleE2eTest` is a short example. The simulator's own tests are in `BtuSimulatorTest`.

## Harness traps

These cost time the first time.

- **`runTest` and infinite collectors.** If you pass `runTest`'s `TestScope` to a view model that
  collects forever, the test hangs for about a minute and fails with `UncompletedCoroutinesError`.
  Pass `backgroundScope` instead.
- **`advanceUntilIdle()` does not run `backgroundScope` work**, and it returns with the virtual
  clock still at 0. Use `runCurrent()`, and `advanceTimeBy(...)` for anything scheduled for later.
- **DataStore does not take repeated writes in JVM tests on every host.** The atomic rename behind
  each write fails when the destination already exists, and the error wrongly blames "multiple
  instances of DataStore". Use an in-memory `DataStore<Preferences>` for the logic. Keep a real
  file only for the test that proves data survives a restart, which writes once per instance.
- **A notification that arrives before its subscription is replayed by the simulator**, not lost. So
  "it arrived" never proves "it arrived in time". Do not use the simulator to argue about the order
  of a notification and a subscription.

## Before you send a change

1. `./gradlew unitTests` exits 0, and the XML summary shows no failures or errors.
2. `./gradlew :app:assembleDebug` exits 0.
3. The test count did not go down.

See [[Contributing]] for the rest.

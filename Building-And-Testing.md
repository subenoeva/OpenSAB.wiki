# Building And Testing

To build OpenSAB locally you need JDK 17 or newer and Android SDK 37, with `local.properties` pointing at your SDK directory (Android Studio generates this automatically).

## Build variants and side-by-side installs

Debug and release builds use different application IDs so you can test development APKs on the same phone without overwriting your daily release install:

- **Debug (`com.opensab.debug`, launcher label "OpenSAB Debug")**: adds `applicationIdSuffix = ".debug"` and `versionNameSuffix = "-debug"`, keeps multi-ABI support for x86_64 emulators, plants Timber's logcat tree, and includes debug-only garage tools such as the Cluster Hardware Lab.
- **Release (`com.opensab`, launcher label "OpenSAB")**: targets `arm64-v8a` for on-device local AI, keeps R8 minification off so the shipped bytecode matches what was tested on the bike, and builds unsigned unless the `OPENSAB_KEYSTORE*` signing environment variables are set.

## Gradle commands

Run these from the repository root:

| Command | What it does |
|---|---|
| `./gradlew unitTests` | Runs the full unit test suite across all seven modules |
| `./gradlew :cluster:test --tests "com.opensab.cluster.*"` | Runs one package in a module |
| `./gradlew :cluster:test --tests "*NavigationStackTest"` | Runs a single test class |
| `./gradlew :app:assembleDebug` | Builds the debug APK (`com.opensab.debug`) under `app/build/outputs/apk/debug/` |
| `./gradlew :app:assembleRelease` | Builds the release APK (`com.opensab`) under `app/build/outputs/apk/release/` |
| `./gradlew :app:connectedDebugAndroidTest` | Runs instrumented tests on a connected Android device or emulator |
| `./gradlew koverHtmlReport` | Generates an aggregate 7-module coverage report at `app/build/reports/kover/html/index.html` |

A cold `./gradlew unitTests` run takes a few minutes. The aggregate `unitTests` task also fails if any module defines a unit-test task that is not wired into it, so new modules cannot silently bypass CI. Note that a `--tests` filter matching zero tests fails the build.

## Checking test results reliably

**Do not pipe Gradle output when checking whether a run passed.** Shell pipelines return the exit code of the last command, so `BUILD FAILED` piped into `grep` or `tail` exits 0. Check Gradle's exit code directly, then summarize the JUnit XML reports written under each module's `build/test-results/`:

```bash
find . -path '*/build/test-results/*' -name '*.xml' -not -path './build-logic/*' -print0 \
  | xargs -0 grep -ho 'tests="[0-9]*" skipped="[0-9]*" failures="[0-9]*" errors="[0-9]*"' \
  | awk -F'"' '{t+=$2;f+=$6;e+=$8} END {print "tests:",t,"failures:",f,"errors:",e}'
```

Keep two Gradle quirks in mind when reading that summary:

- Switching branches leaves stale XML files from the previous branch inside `build/test-results/`, which inflates the count. Run `./gradlew clean` first if you want an exact total.
- After moving files across modules, pass `--no-build-cache` so Gradle does not replay cached results against the old layout.

Do not delete passing tests to get a green build.

## Test layers

- **Unit tests** use JUnit 4, `kotlinx-coroutines-test` and Turbine, with descriptive camelCase test names (`encodeGoldenVectorG4LiveScreenMinimal`). Shared fakes live in each module's `testFixtures` source set and are consumed via `testFixtures(project(...))`.
- **Byte-level tests** in `:sab:protocol` start from hand-verified byte vectors before writing or changing an encoder. See [[Contributing]].
- **JVM end-to-end tests** live in `app/src/test/java/com/opensab/app/e2e/` and wire the real production graph with doubles at the edges.
- **Instrumented tests** (`app/src/androidTest/`) cover narrow Android-only behaviours (encrypted preferences, PendingIntent edge cases and key Compose flows). Most UI and domain logic is tested on the JVM without Robolectric or Konsist (see [[Contributing]]).

## JVM end-to-end tests

`SessionHarness` (`app/src/test/java/com/opensab/app/e2e/SessionHarness.kt`) assembles the real production session controller, pipeline, projection engine, pages, sources and ViewModels, replacing only the outer boundaries (GATT transport, bonding, service launcher and Android platform adapters) with test doubles.

`BtuSimulator` (`app/src/test/java/com/opensab/app/e2e/BtuSimulator.kt`) emulates the motorcycle on top of `MockGattTransport`. It responds to the handshake, identity reads, function assignments and every projection frame with receipts, and lets tests inject mode transitions and handlebar presses on demand.

Because every write is captured as a `WireFrame` (command byte, request ID and raw payload), these tests verify the actual bytes reaching the wire and catch shifted offsets that isolated unit tests miss. The simulator also asserts that every write receives a single receipt and that no request ID is reused within a session.

A typical e2e test looks like this:

1. Construct `SessionHarness(backgroundScope)` and call `btu.boot()`.
2. Drive a ViewModel intent (such as connecting to a scanned bike).
3. Call `runCurrent()` and assert both the published session state and the `WireFrame`s received by the simulator.
4. Have the simulator grant `SAB_MODE`, inject a handlebar press, and assert the resulting frame.

`SessionLifecycleE2eTest` is a compact example to copy from; `BtuSimulatorTest` tests the simulator itself.

## Test harness gotchas

- **`runTest` and infinite collectors:** passing `runTest`'s main `TestScope` into a ViewModel that collects a `StateFlow` indefinitely hangs for roughly a minute and fails with `UncompletedCoroutinesError`. Pass `backgroundScope` instead.
- **`advanceUntilIdle()` skips `backgroundScope`:** it returns immediately without advancing `backgroundScope` jobs or the virtual clock. Use `runCurrent()`, plus `advanceTimeBy(...)` for delayed work.
- **Repeated DataStore writes in JVM tests:** on some hosts (especially Windows), DataStore's atomic file rename fails when overwriting an existing file and throws a misleading "multiple instances of DataStore" error. Use an in-memory `DataStore<Preferences>` for logic tests and keep real file-backed DataStore tests to one write per instance for restart-persistence checks.
- **Early notifications in `BtuSimulator`:** the simulator buffers notifications sent before a subscription is registered rather than dropping them. A passing delivery check in the simulator does not prove subscription ordering on real hardware.

## Cluster Hardware Lab (debug-only)

When bringing up an untested Honda cluster in the garage (bike stationary, ignition on, engine off), the debug build (`com.opensab.debug`) includes an internal **Cluster Hardware Lab** under `app/src/debug/java/com/opensab/app/debug/lab/`.

The lab takes an exclusive hold over an active `SAB_MODE` session through `LabWireGuard`, suspending the normal projection engine and status bar, and steps through scripted display probes (geometry, pop-ups, text limits, colour palettes, indicator bitmasks and icon atlases) while recording synchronized 720p30 rear-camera video. Each run writes a self-contained bundle with a passive GATT service inventory (`gatt_inventory.json`), per-frame probe and receipt records (`probes.jsonl`), camera timestamps (`camera_events.jsonl`) and a shareable summary (`summary.json`).

Two strict isolation guarantees keep the lab out of production builds and safe for the bike:

- **Zero footprint in release builds:** all lab code, `ClusterLabActivity`, CameraX dependencies (`debugImplementation`) and the `CAMERA` permission live exclusively in the `debug` source set and debug manifest. Release builds contain none of them.
- **Hard command allowlist and DFU block:** both `ControlPointGateway` and `LabRawFrameCodec.requireLabCommand` restrict lab transmissions to the three display commands (`0x01` MYSTERY_BOX, `0x02` POP_UP, `0x03` ACTIVE_INDICATORS_CONTROL) and explicitly block firmware update / DFU (`0x0B`).

## Before opening a pull request

1. `./gradlew unitTests` exits 0 and the XML summary reports zero failures and zero errors.
2. `./gradlew :app:assembleDebug` exits 0.
3. The total unit test count did not decrease.

See [[Contributing]] for code style, commit conventions and architectural rules.

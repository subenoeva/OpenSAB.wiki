# Architecture

OpenSAB is an Android application split into seven Gradle modules. Only `:app` is an Android module; the other six are plain Kotlin/JVM libraries.

The motorcycle's Bluetooth Telematics Unit (BTU) is a simple display and input peripheral. It renders the frames the phone sends and reports handlebar button presses back over BLE. All application logic lives on the phone, organized as a bottom-up stack of modules with explicit contracts between layers.

## Seven modules

Every module declares packages exclusively under its own root package, so you can tell which module owns a file from its package name.

| Module | Root package | What it contains |
|---|---|---|
| `:logging` | `com.opensab.logging` | `Log` (the logging facade used across the codebase) and `LogSink` |
| `:logging:journal` | `com.opensab.logging.journal` | Session journal storage: entries, parser, reader, retention and the zip exporter behind **Share this session** |
| `:sab:protocol` | `com.opensab.sab.protocol` | Pure wire formats with no I/O: GATT UUIDs, crypto primitives and CRC, function assignment records, input parsing, binary codecs for the four frame types and the `Receipt` parser |
| `:sab:session` | `com.opensab.sab.session` | Live BLE communication: the GATT queue, scanner and bond manager, security handshake, vehicle identity, function assignment, input dispatch, screen projector and session lifecycle (`SabSession`, `SabSessionController`) |
| `:domain` | `com.opensab.domain` | Pure JVM domain state and phone-side sources: `ai`, `audio`, `autoconnect`, `call`, `contacts`, `garage`, `geo`, `message`, `music`, `nav`, `notifications`, `ride`, `safety`, `settings`, `speech`, `update` and `weather` |
| `:cluster` | `com.opensab.cluster` | Projection engine and screen definitions: `BaseStateManager`, `NavigationStack`, `PopupManager` and `PageProvider` at the root; feature packages `ai`, `call`, `garage`, `message`, `music`, `nav`, `rootmenu`, `safety` and `weather`; supporting packages `icons`, `indicators`, `mirror` and `text` |
| `:app` | `com.opensab.app` | Android host: foreground service, Jetpack Compose UI, Hilt dependency graph and platform adapters |

The Android `namespace` is `com.opensab.app`. Build variants use separate application IDs so you can keep a stable build and a development build installed side by side on the same phone:

- **Release** uses `applicationId = "com.opensab"` and targets `arm64-v8a` (matching the native local-AI runtime on ARM64 devices).
- **Debug** adds `applicationIdSuffix = ".debug"` (`com.opensab.debug`, launcher label **OpenSAB Debug**) and keeps multi-ABI support so it runs on x86_64 emulators as well as phones.

### Layer breakdown

Paths below are relative to each module's root package.

| Area | Location | Role |
|---|---|---|
| BLE | `sab/session/ble` | `GattTransport`, `SerializedGattQueue` (one GATT operation in flight), MTU 247 negotiation, scanner and bonding |
| Crypto | `sab/protocol/crypto`, `sab/session/crypto` | RSA/AES/CRC primitives in `:sab:protocol`; handshake and key storage in `:sab:session` |
| Vehicle | `sab/session/vehicle` | Device identity reads, rider-declared `VehicleProfile` and cluster capabilities |
| Assignment | `sab/protocol/assignment` | Function ID and colour palette records; `AssignmentManager` executes them from `:sab:session` |
| Input | `sab/protocol/input`, `sab/session/input` | Single-byte notification parser (`HandlebarEvent`), `InputDispatcher` and `SabModeWatchdog` |
| Projection | `sab/protocol/projection`, `sab/session/projection` | Binary frame codecs and receipts; `ScreenProjector` and `PolicyScreenProjector` |
| Engine | `cluster` | Main projection loop, navigation stacks, pop-ups, mirror snapshots and feature pages |
| Sources | `domain` | Pure state models and managers for tracks, calls, messages, turns, rides, weather, local AI, garage controls and crash detection |
| Android | `app/service`, `app/ui`, `app/di`, `app/source` | Foreground service, Compose screens, Hilt modules and Android framework adapters |

## Module graph

An arrow means "depends on". Every module depends on `:logging`, which is omitted here to keep the diagram readable. `:sab:session` exposes `:sab:protocol` as an API dependency, and `:cluster` exposes `:domain`, `:sab:session` and `:sab:protocol`.

```mermaid
graph TD
    app[":app (Android)"] --> cluster[":cluster"]
    app --> domain[":domain"]
    app --> session[":sab:session"]
    app --> protocol[":sab:protocol"]
    app --> journal[":logging:journal"]
    cluster --> domain
    cluster --> session
    cluster --> protocol
    session --> protocol
```

Because `:domain` and `:sab:protocol` sit at the bottom of the graph and depend only on `:logging`, domain managers know nothing about BLE or cluster frame layouts, and protocol codecs know nothing about live GATT sessions. `:cluster` is the only module that depends on both sides, translating domain state into frames and handlebar inputs back into domain actions.

## Why the domain and engine stay pure JVM

None of the feature packages in `:domain` or `:cluster` have the Android SDK on their classpath. Keeping Android out at the Gradle level gives two practical benefits:

- Domain managers and cluster pages run under plain JUnit with coroutine test dispatchers and fakes, so the test suite stays fast and runs without an emulator or Robolectric.
- Every interaction with Android has to cross an explicit interface in `:domain`, implemented by a thin adapter in `:app`.

Because the module graph itself withholds Android classes, an accidental `android.*` import in `:domain` or `:cluster` fails compilation immediately rather than waiting for a lint pass or code review. Conventions that the compiler cannot enforce are documented on [[Contributing]].

## Platform adapters

Framework integrations live in `:app` under `app/src/main/java/com/opensab/app/source/<capability>`, covering `ai`, `audio`, `call`, `contacts`, `garage`, `message`, `music`, `nav`, `ride`, `safety`, `speech`, `text`, `update` and `weather`.

Each adapter implements a `:domain` interface using Android or JDK APIs:

- `AudioManagerVolumeSource` reads and adjusts device volume through `AudioManager`.
- `SystemMediaControllerAdapter` and `MediaSessionManagerSource` bridge Android's active media sessions.
- `OpenSabNotificationListenerService` listens for incoming media, navigation, call and message notifications.
- `source/text` resolves `ClusterToken` values from Android string resources so the engine stays independent of `Context` and `Resources`.

Adapters stay thin and focused on permissions, framework callbacks and Android lifecycles, while branching logic and state transitions live in `:domain` where unit tests can cover them directly.

The rest of `:app` follows the same separation:

- `app/service` contains `SabConnectionService` (the foreground service that owns session startup and teardown) and `SessionLauncher`. See [[Session Lifecycle]].
- `app/ui` implements Jetpack Compose screens with a per-screen MVI reducer. The dashboard renders the cluster mirror, a live phone-side copy of whatever is projected onto the bike ([[Writing A Page]]).
- `app/di` defines the Hilt dependency graph, split into one module per domain. See [[Contributing]] for the rules around constructor defaults.

## Where to go next

- Core design rules and common pitfalls: [[Invariants]]
- Connection pipeline and resource ownership: [[Session Lifecycle]]
- Implementing a new cluster screen: [[Writing A Page]]

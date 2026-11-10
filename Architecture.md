# Architecture

OpenSAB is an Android app built from seven Gradle modules. Only the last one, `:app`, is an Android
module. The other six are plain Kotlin/JVM libraries, and the build keeps them that way.

The design has one idea behind it. The motorcycle is a dumb peripheral: it draws the frames the
phone sends and reports which button was pressed. All the intelligence lives on the phone, so the
code is a stack of layers, each built on a contract the layer below already proves.

## Seven modules

Each module declares packages only under its own root. The package name tells you the module.

| Module | Root package | What it contains |
|---|---|---|
| `:logging` | `com.opensab.logging` | `Log`, the logging facade every other module writes through, and `LogSink` |
| `:logging:journal` | `com.opensab.logging.journal` | The session journal: entries, parser, reader, retention and the exporter behind **Share this session** |
| `:sab:protocol` | `com.opensab.sab.protocol` | Wire formats with no I/O: GATT UUIDs, crypto primitives and CRC, function assignment records, input parsing, the binary codecs for the four frame types and the `Receipt` parser |
| `:sab:session` | `com.opensab.sab.session` | Everything that talks to the bike: the GATT queue, scanner and bond, the handshake, vehicle identity, assignment, input dispatch, the screen projector, and the session itself (`SabSession`, `SabSessionController`) |
| `:domain` | `com.opensab.domain` | Phone-side sources, state only: music, call, message, navigation, weather, contacts, speech, audio, notifications, settings and auto-connect |
| `:cluster` | `com.opensab.cluster` | The projection engine and the pages: `BaseStateManager`, `NavigationStack`, `PopupManager`, `PageProvider` and one package per feature |
| `:app` | `com.opensab.app` | The Android application: services, Compose UI, Hilt graph and the platform adapters |

The Android `namespace` is `com.opensab.app`. The `applicationId` stays `com.opensab`.

### What lives where

The connection code is layered bottom-up. Paths are relative to each module's package root.

| Area | Where | Role |
|---|---|---|
| BLE | `sab/session/ble` | `GattTransport` and `SerializedGattQueue` (one GATT operation in flight), MTU 247, scanner, bond |
| Crypto | `sab/protocol/crypto`, `sab/session/crypto` | Primitives in the first, handshake and key store in the second |
| Vehicle | `sab/session/vehicle` | Identity, the rider-declared vehicle profile, capabilities |
| Assignment | `sab/protocol/assignment` | Function id and colour palette records; `AssignmentManager` runs them from `:sab:session` |
| Input | `sab/protocol/input`, `sab/session/input` | One byte to a `HandlebarEvent`; `InputDispatcher` and `SabModeWatchdog` |
| Projection | `sab/protocol/projection`, `sab/session/projection` | The frame codecs and receipts; `ScreenProjector` |
| Engine | `cluster` | The main loop, navigation, pop-ups and pages |
| Sources | `domain` | What the phone knows: the current track, the ringing call, the next turn |
| Android | `app/service`, `app/ui`, `app/di`, `app/source` | Foreground service, Compose, Hilt, platform adapters |

## Module graph

An arrow means "depends on". `:logging` is used by every module and is left out of the picture to
keep it readable. `:sab:session` exposes `:sab:protocol` in its own API, and `:cluster` exposes all
three libraries below it.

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

Two things follow from the graph.

- `:domain` and `:sab:protocol` sit at the bottom and depend on nothing but `:logging`. `:domain`
  knows nothing about the protocol, and `:sab:protocol` knows nothing about GATT sessions.
- Only `:cluster` looks at both sides. It turns domain state into frames. That is the one place
  where "what the phone knows" meets "what the cluster can draw".

## Why the domain is pure JVM

Each capability (music, calls, messages, navigation, weather) has a domain in `:domain` with no
Android on its classpath. The same holds for the whole engine in `:cluster`.

The reason is pressure. If a manager can call an Android API, sooner or later one will, and its
tests will need a device or an emulation of one. With the compiler refusing Android in these
modules:

- Domain and engine logic is tested with plain JUnit, coroutine test dispatchers and fakes. The
  suite is fast and runs anywhere.
- Every Android dependency is forced through a seam you can see: an interface in `:domain` and one
  adapter class in `:app`.
- A rule that would otherwise be "please do not import `android.*` here" is a build error.

The rule is enforced by the module graph and the compiler, not by a test that reads source files.
Anything the compiler cannot check stays a convention, listed on [[Contributing]].

## Platform adapters

The seam with the framework is one adapter per capability, kept in `:app` under
`app/src/main/java/com/opensab/app/source/<capability>`. The capabilities are `audio`, `call`,
`contacts`, `message`, `music`, `nav`, `speech`, `text` and `weather`.

An adapter implements an interface from `:domain` with an Android or JDK API. Examples:

- `AudioManagerVolumeSource` reads and sets the volume through `AudioManager`.
- `SystemMediaControllerAdapter` and `MediaSessionManagerSource` drive the active media session.
- `OpenSabNotificationListenerService` is the entry point for notification access.
- `source/text` reads the Android string tables, so the engine asks for wording by token
  (`ClusterToken`) and never touches `Resources`.

Adapters are thin on purpose. A decision belongs in the domain, where a test can reach it. What the
adapter owns is the awkward part: permissions, callbacks and the lifecycles of the platform.

The rest of `:app` follows the same split:

- `app/service` holds `SabConnectionService`, the foreground service that is the sole entry point
  into a session, and `SessionLauncher`. See [[Session Lifecycle]].
- `app/ui` is Compose with one MVI reducer per screen. The dashboard carries the cluster mirror, a
  phone-side copy of the screen the bike shows ([[Writing A Page]]).
- `app/di` is the Hilt graph, one module per domain. See [[Contributing]] for the rule about hidden
  defaults.

## Where to go next

- The four rules that explain most of the code: [[Invariants]].
- How a session is opened, and who owns each piece of it: [[Session Lifecycle]].
- Adding a screen to the cluster: [[Writing A Page]].

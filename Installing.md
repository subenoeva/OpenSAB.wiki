# Installing

OpenSAB is an Android app. It talks to the bike over Bluetooth Low Energy and needs no account, no
server and no root.

## Requirements

- **Android 8.0 (API 26) or newer.** This is the app's minimum version
  (`build-logic/src/main/kotlin/opensab.android.application.gradle.kts`).
- **A phone with Bluetooth Low Energy.** The app declares it as required, so Android will not
  install it on a phone without it.
- **A Honda motorcycle with a BTU.** See [[Compatible Bikes]].
- No Google account and no Google Play Services are needed. The app declares no dependency on them.
- Internet is used for one thing only: the weather forecast ([[Weather]]).

Some features need a newer Android. Incoming-call alerts need Android 12 or newer, and the
notification permission is asked for on Android 13 or newer. See [[Permissions]].

## With Obtainium (recommended)

[Obtainium](https://github.com/ImranR98/Obtainium) installs apps straight from their GitHub releases
and tells you when there is a new version.

1. Install Obtainium on the phone, from its page.
2. In Obtainium, tap **Add App**, paste `https://github.com/subenoeva/OpenSAB` and tap **Add**.
   On the phone, the **Get it on Obtainium** badge on the project's main page does the same.
3. Tap **Install**. New releases show up in Obtainium from then on, and install over the old one
   keeping your settings and paired bikes.

## Get the APK

There is no store listing. Each release on the project's **Releases** page carries a signed APK and
a `.sha256` file with its checksum. Download both, check that the checksum matches, and open the APK
on the phone. Later releases install over it and keep your settings and paired bikes.

A build you make yourself is signed with your own debug key, so it cannot update a release APK, or
the other way round: uninstall one before installing the other. A debug build is also the one that
records a session log for a bug report (see [[Contributing Traces]]).

To build it you need JDK 17 or newer and the Android SDK 37. From the project folder:

1. Run `./gradlew :app:assembleDebug`.
2. The APK is written under `app/build/outputs/apk/debug/`.
3. Copy it to the phone and open it, or run `./gradlew :app:installDebug` with the phone connected
   over USB debugging.

Android will ask you to allow installing apps from the source you used (a browser or a file
manager). More detail on building is on [[Building And Testing]].

## Coming from Honda's app

If the bike was paired with Honda's official app, uninstall that app and forget the bike in
Android's Bluetooth settings before you pair it with OpenSAB. See [[Pairing Your Bike]].

## First launch

1. Open OpenSAB. The first screen is **Permissions**, headed "Nothing here is required".

   ![The Permissions screen on first launch](images/permissions-first-launch.png)

2. Grant what you want. **Bluetooth** and **Bluetooth turned on** are the two that matter: without
   them nothing connects. Everything else only unlocks one feature each. See [[Permissions]].
3. Press **Continue**. The screen does not open again by itself; you can reach it later from
   **Settings**.
4. You land on the scan screen, "Motorcycle Discovery". Next step: [[Pairing Your Bike]].

![The scan screen](images/scan-screen.png)

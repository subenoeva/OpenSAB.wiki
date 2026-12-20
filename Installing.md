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
- Internet is used for the weather forecast ([[Weather]]), the map tiles of a ride's map fetched
  only when you open it ([[Ride Log]]), and optional in-app update checks against GitHub Releases
  (never while connected to the bike, and toggleable in [[Settings]]).

Some features need a newer Android. Incoming-call alerts need Android 12 or newer, and the
notification permission is asked for on Android 13 or newer. See [[Permissions]].

## Install from GitHub Releases

There is no store listing. Install OpenSAB once directly from GitHub Releases:

1. On your phone, open the [latest release](https://github.com/subenoeva/OpenSAB/releases/latest)
   and download the signed `.apk` (a `.sha256` checksum file is published alongside it).
2. Open the APK on your phone. Android will ask you to allow installing apps from the browser or
   file manager you used.

## Automatic in-app updates

After the initial install, OpenSAB updates itself directly from GitHub Releases — no third-party
updater app is needed:

1. On startup (only when not connected to the motorcycle), OpenSAB checks GitHub Releases for a
   newer version.
2. When an update is available, a banner appears on the home screen (and under **Settings › App
   updates**). Tap it to read the release notes and download the verified APK with live progress.
3. The first time you install an update from inside OpenSAB, the update sheet links straight to
   Android's **Install unknown apps** toggle for OpenSAB. Once enabled, tapping **Install** hands
   the verified APK directly to the Android package installer and keeps your settings and paired
   bikes.

You can check manually at any time or disable automatic startup checks under **Settings › App
updates**.

## Build from source

A build you make yourself is signed with your own debug key, so it cannot update a release APK, or
the other way round: uninstall one before installing the other. A debug build is also the one that
records a session log for a bug report (see [[Contributing Traces]]).

To build it you need JDK 17 or newer and the Android SDK 37. From the project folder:

1. Run `./gradlew :app:assembleDebug`.
2. The APK is written under `app/build/outputs/apk/debug/`.
3. Copy it to the phone and open it, or run `./gradlew :app:installDebug` with the phone connected
   over USB debugging.

More detail on building is on [[Building And Testing]].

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

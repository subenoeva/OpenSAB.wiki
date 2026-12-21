# Installing

OpenSAB is an Android app that talks directly to your bike over Bluetooth Low Energy. You do not need an account or root access to use it.

## Requirements

- **Android 8.0 (API 26) or newer** (`build-logic/src/main/kotlin/opensab.android.application.gradle.kts`).
- **64-bit (`arm64-v8a`) phone** for the release APK (`app/build.gradle.kts`). Almost every Android phone sold in the last several years is 64-bit ARM.
- **Bluetooth Low Energy.** The app declares BLE as required, so Android will block installation on devices without it.
- **A Honda motorcycle with a BTU.** See [[Compatible Bikes]].
- **No Google account or Google Play Services.** OpenSAB has no Play Services dependency.
- **Internet is optional.** The app only goes online for weather forecasts ([[Weather]]), ride map tiles when you open a saved ride ([[Ride Log]]), the optional local AI model download ([[Local AI]]), garage webhooks if you set them up ([[Garage Door]]), and optional in-app update checks against GitHub Releases (never while connected to the bike, and toggleable in [[Settings]]).

A few permissions and features depend on newer Android versions. Incoming-call alerts need Android 12 or newer, and Android 13 or newer asks for notification permission. See [[Permissions]] for the full breakdown.

## Install from GitHub Releases

OpenSAB is not on Google Play. Install it once from GitHub Releases:

1. On your phone, open the [latest release](https://github.com/subenoeva/OpenSAB/releases/latest) and download the signed `.apk` (a `.sha256` checksum file is published right beside it).
2. Open the downloaded APK. Android will ask you to allow installing apps from your browser or file manager.

## Built-in updates

Once installed, OpenSAB updates itself from GitHub Releases without a third-party store or updater app:

1. When you open the app, or after a ride once the bike disconnects, OpenSAB checks GitHub Releases for a newer version. It checks at most once a day and never while you're connected to the bike.
2. When an update is ready, a banner appears on the home screen and under **Settings › App updates**. Tap it to view the release notes and download the APK.
3. OpenSAB verifies the downloaded APK's SHA-256 checksum before handing it to Android's package installer. The first time you update in-app, it links straight to Android's **Install unknown apps** toggle for OpenSAB. Updating keeps all your settings and paired bikes.

If a new version turns up while the app is in the background (typically right after a ride), you get one silent notification for it: no sound, no vibration, and only once per version. Tapping it opens the release notes. Android 13 and later only show it if you allowed notifications for OpenSAB.

You can check manually anytime under **Settings › App updates**. Turning off **Check automatically** there stops both the background checks and the notification.

## Build from source

Debug builds use a separate application ID (`com.opensab.debug`) and show up in your launcher as **OpenSAB Debug**. You can keep a debug build installed **side by side** with the release APK (`com.opensab`) without uninstalling release. If you do keep both installed, turn **Auto-Connect to Motorcycle** off in the debug build so the two apps do not fight over the Bluetooth link when you turn the key.

Note that session logging is enabled by default in release builds as well (controllable in [[Settings]]), so you do not need a debug build just to capture a log for a bug report (see [[Contributing Traces]]). Debug builds are mainly for development, logcat output, and running the hardware lab tools.

To build from source, you need JDK 17 or newer and Android SDK 37. From the repository root:

1. Run `./gradlew :app:assembleDebug`.
2. Grab the APK from `app/build/outputs/apk/debug/`.
3. Copy it to your phone and install it, or run `./gradlew :app:installDebug` over USB debugging.

See [[Building And Testing]] for tests, emulators, and build details.

## Coming from Honda's official app

If your bike was previously paired with Honda's official app, uninstall that app (or at least disable its background auto-connect) and forget the bike in Android's Bluetooth settings before pairing with OpenSAB. BLE only allows one active GATT connection to the bike at a time. See [[Pairing Your Bike]].

## First launch

1. Open OpenSAB. The first screen is **Permissions**, headed "Nothing here is required".

   ![The Permissions screen on first launch](images/permissions-first-launch.png)

2. Grant what you need. **Bluetooth** and **Bluetooth turned on** are required to connect; everything else is optional and only unlocks its own feature. See [[Permissions]].
3. Tap **Continue**. This screen will not pop up again automatically, though you can always reopen it from **Settings**.
4. You land on the scan screen, "Motorcycle Discovery". Head to [[Pairing Your Bike]] next.

![The scan screen](images/scan-screen.png)

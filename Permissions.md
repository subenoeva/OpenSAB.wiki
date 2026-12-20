# Permissions

OpenSAB starts without forcing you to accept every permission up front. The **Permissions** screen opens on first launch and lists everything the app can ask for, along with what stops working if you leave it off. You can come back to it anytime from the top card in [[Settings]], which shows how many items are currently granted.

![The essential permissions, on first launch](images/permissions-first-launch.png)

![The feature permissions](images/permissions-features.png)

The screen splits permissions into two groups:

- **Essential**: needed to find and connect to the bike.
- **Features**: optional permissions that only affect the specific feature listed on that row.

If your version of Android does not support a given permission, its row appears as "Unavailable". Any permission you change directly in Android settings updates automatically the next time you return to OpenSAB.

## Essential

| Permission (on screen) | Used for | If you deny it |
|---|---|---|
| **Bluetooth** | Scanning for the bike and connecting to it. Android 12 and newer call this Nearby devices; older versions group it under Location. | The scan finds nothing and the app cannot connect. |
| **Bluetooth turned on** | The phone's Bluetooth switch (a system toggle rather than an app permission). | Nothing to scan for or connect to. |

## Features

| Permission (on screen) | Used for | If you deny it |
|---|---|---|
| **Notification access** | Reading music, call, message, and turn-by-turn navigation notifications to project them onto the cluster. | The cluster has no phone data to display. |
| **Unrestricted battery** | Keeping the background connection service alive so auto-connect triggers when you turn the key. | Android may kill the service and auto-connect stops responding. Manual connections still work. |
| **Display over other apps** | Launching your music player from the background while the phone is locked in a pocket. | Android blocks background playback starts until you unlock the phone. |
| **Notifications** (Android 13 and newer) | Showing the persistent status notification for the bike connection service. | The service still runs, but you get no status-bar notification to see its state or jump back into the app. |
| **Approximate location** | Fetching the local weather forecast (see [[Weather]]). | The Weather entry on the cluster stays empty. |
| **Precise location** | Recording your route in the ride log while connected (see [[Ride Log]]), and checking proximity for [[Garage Door]] geofences. Requested only while in use because the foreground connection service covers the ride; background location is never asked for. | Rides are not recorded and proximity geofences cannot fire. Everything else keeps working. |
| **Location turned on** | The phone's Location switch (a system toggle). | Weather, ride recording, and geofences have no location data even if location permissions are granted. |
| **Microphone** | Dictating message replies, new texts, contact names, and navigation destinations from the handlebar (see [[Messages]], [[Voice And Sounds]]). | Voice input is unavailable. Fixed quick replies and favourites still work. |
| **Contacts** | Looking up people by name when calling or composing an SMS. Read-only; nothing is modified. | Voice name lookup and favourites lists stay empty. |
| **Placing calls** | Dialling a contact from the handlebar (see [[Calls]]). | The Phone entry only displays incoming or active calls. |
| **Answering calls** | Fallback for phone apps that post a call notification without built-in answer actions. | Nothing currently relies on it. On Android versions older than 12, this row shows as "Unavailable" and calls cannot reach the cluster. |
| **Send SMS** | Sending new text messages from the handlebar ([[Messages]]) and dispatching automatic emergency SOS alerts if you enable [[Crash Detection]]. | The message compose menu stays closed and Crash Detection cannot send an emergency SMS. |

## Permissions outside the Permissions screen

Two more permissions are declared in the app manifest and do not appear in the Permissions list:

- **Install unknown apps** (`REQUEST_INSTALL_PACKAGES`): used only by the built-in GitHub Releases updater (see **App updates** in [[Settings]]). OpenSAB never asks for it on startup; Android only prompts you to enable "Allow from this source" if you explicitly download an update and tap **Install**.
- **Internet** (`INTERNET`): granted automatically by Android. OpenSAB uses the network only for weather forecasts (Open-Meteo), ride map tiles and satellite imagery when you open a ride map, optional local AI model downloads you start, optional GitHub Releases update checks, and any local or Home Assistant webhooks you configure for [[Garage Door]].

Each row on the Permissions screen tells you how it is granted ("Opens the Android dialog", "Opens a screen in Android settings", or "Opens the Android switch"). Some special permissions can only be toggled in Android's own settings screens.

Permissions are declared in `app/src/main/AndroidManifest.xml`, and the screen list is built in `app/src/main/java/com/opensab/app/ui/permissions/PermissionCatalog.kt`.

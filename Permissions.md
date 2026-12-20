# Permissions

The app never needs a permission to start. The **Permissions** screen lists everything it can ask
for and what stops working without each one. It opens on the first launch and can be reopened any
time from the top card in **Settings**, which shows how many are granted.

![The essential permissions, on first launch](images/permissions-first-launch.png)

![The feature permissions](images/permissions-features.png)

Two groups:

- **Essential**: without these there is no connection of any kind.
- **Features**: each one costs only what its own row says.

Rows Android cannot grant on your phone are shown as "Unavailable". A permission granted or refused
outside the app is picked up when you return to it.

## Essential

| Permission (on screen) | Used for | If you deny it |
|---|---|---|
| **Bluetooth** | Finding the bike and connecting to it. On Android 12 and newer this is the nearby-devices permission; on older versions Android calls it location | The scan finds nothing and no connection is made. Everything else depends on it |
| **Bluetooth turned on** | Not a permission: the phone's Bluetooth switch | Nothing to scan and nothing to connect to |

## Features

| Permission (on screen) | Used for | If you deny it |
|---|---|---|
| **Notification access** | Reading music, call, message and navigation notifications so they can reach the cluster | The cluster stays blank |
| **Unrestricted battery** | Keeping the connection service alive in the background so auto-connect can answer when you turn the key | Android may stop the service; auto-connect stops answering. Nothing else is lost |
| **Display over other apps** | Letting the app start your music player from the background while the phone is locked in a pocket | Android blocks that start |
| **Notifications** (Android 13 and newer) | Showing the notification of the connection service | The service runs with nothing visible to tap, so there is no way back into the app from the status bar |
| **Approximate location** | The weather forecast for where you are (see [[Weather]]) | The weather entry on the cluster stays empty |
| **Precise location** | The ride log: the route is recorded while the bike is connected (see [[Ride Log]]). Only while the app is in use; the connection service covers the ride, so background location is never asked for | No ride is recorded. Everything else keeps working |
| **Location turned on** | Not a permission: the phone's location switch | The forecast has nowhere to be asked for, even if the permission is granted |
| **Microphone** | Dictating a reply to a message from the handlebar (see [[Messages]], [[Voice And Sounds]]) | No dictated replies. The fixed quick replies keep working |
| **Contacts** | Finding who you are calling by name. Only read, never changed | Names are not looked up |
| **Placing calls** | Dialling from the handlebar (see [[Calls]]) | The phone entry only shows a call that is already up |
| **Answering calls** | A spare for dialers that publish a call without the actions to answer it | Nothing on the cluster depends on it today. On Android older than 12 the row is "Unavailable" and the cluster cannot be told about a call at all |
| **Send SMS** | Sending text messages from the handlebar | The messages compose menu stays closed |

The app also uses the internet, for the weather lookup and for the map tiles of a ride's map, fetched
only when you open it. Android grants that one without asking.

Each row says on it how it is granted: "Opens the Android dialog", "Opens a screen in Android
settings" or "Opens the Android switch". Some can only be changed in Android's own settings.

Where each permission is declared: `app/src/main/AndroidManifest.xml`. Where the screen builds its
list: `app/src/main/java/com/opensab/app/ui/permissions/PermissionCatalog.kt`.

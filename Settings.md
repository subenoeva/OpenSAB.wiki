# Settings

Open **Settings** from the **Settings** tab at the bottom of the app. Settings are organized into a hub with a Permissions card at the top and three groups below: **Bike & riding**, **While riding**, and **System**.

![The top of Settings](images/settings-top.png)

![Display and music settings](images/settings-display-music.png)

The tables below use the labels shown in the app. "Default" is what you get on a fresh install or after running **Reset All Settings**.

## Permissions

A summary card at the top shows "N of M granted · tap to review them" (M is 14 on Android 13 and newer, or 13 on older Android versions where the runtime Notifications permission does not exist). Tap it to open the [[Permissions]] screen.

## Bike & riding

### Bike & connection

#### Paired Motorcycles

Lists every bike you have connected to along with its series code.

- **Tap a bike** to edit its profile: **Name**, **Type** (Generic, Naked, Sport, Adventure, Touring, Custom, or Scooter), and **Cluster** (Colour or Segments). Switching the cluster type takes effect on the next connection ([[Compatible Bikes]]).
- **Bin icon** forgets the bike after confirmation ("Forget Motorcycle?") and deletes its saved session key. Use this carefully: if the motorcycle still holds its side of the key, pairing again may fail until you reset Bluetooth pairings on the bike itself.

#### Connectivity & Auto-Connect

| Setting | Effect | Default |
|---|---|---|
| **Auto-Connect to Motorcycle** | Connects automatically in the background when Android detects a saved bike's Bluetooth link ([[Pairing Your Bike]]) | On |
| **Auto-Disconnect on Shutdown** | Stops the background connection service when the link to the bike drops | On |
| **Wait for the Cluster Screen** | How long OpenSAB waits for the cluster to hand over its display before reporting it has not (6 to 30 seconds) | 10 s |

#### Time Server

| Setting | Effect | Default |
|---|---|---|
| **Motorcycle Clock Synchronization** | Exposes Android's current time over BLE Current Time Service so the cluster clock stays synced. Takes effect on the next connection | On |

### Display & cluster

| Setting | Effect | Default |
|---|---|---|
| **Keep Screen On While Riding** | Keeps the phone screen awake while mounted on the handlebar | On |
| **Show Over Lock Screen** | Displays the live dashboard over the lock screen without unlocking. Applies immediately | On |
| **Cluster menu** | Reorders or hides entries in the cluster's root carousel (Weather, Navigation, Phone, Messages, Music, Volume). Hold `≡` and drag to reorder, untick to hide, or tap **Reset**. At least one entry always stays visible | All six shown, factory order |
| **Application Theme** | System Default, Dark Theme (Recommended), or Light Theme | System Default |

### Ride log

Opens the dedicated ride log configuration screen: **Record rides** (default On), **GPS rate** (Precise, Balanced, or Saver), **Join sessions into one ride** (up to 60 minutes, or Don't join), **Keep rides** (Forever, One year, or Two years), **Units** (Kilometres or Miles), **Notice when a ride is saved**, **Show streets on ride maps**, **Trim start and end**, **Private zones**, storage usage, and **Delete the whole ride log**. See [[Ride Log]].

## While riding

### Audio, music & voice

#### Music & Media Integration

| Setting | Effect | Default |
|---|---|---|
| **Favorite Music Player** | The app launched when you press Select on Music with nothing playing | System Default / Active Player |
| **Play on start-up** | Pins a playlist, album, or saved library section for cold starts. Shown only for players that expose a browsable library | Whatever the player suggests |
| **Auto-Resume Playback** | Resumes your favourite player whenever the bike connects or reconnects, unless audio is already playing. Requires a chosen **Favorite Music Player** | Off |
| **Auto-pause on disconnect** | Automatically pauses music playback when the motorcycle disconnects | Off |
| **Handlebar Volume Control** | Lets handlebar volume buttons change media volume on the Music and Volume pages. Mute and list scrolling stay active even when this is off | On |
| **Mute action** | Chooses whether the Mute button runs **Pause music** or **Mute all** | Pause music |

See [[Music]]. Debug builds also include a **Test Headless Launch (5s)** button here to test starting music with the screen locked.

#### Sound Cues & Voice Guidance

| Setting | Effect | Default |
|---|---|---|
| **Sound cues** | Short confirmation and navigation tones, independent of spoken voice | On |
| **Voice verbosity** | **None** (silent), **Standard** (essential info), or **Advanced** (adds handlebar button hints) | Standard |

See [[Voice And Sounds]].

### Calls & messages

| Setting | Effect | Default |
|---|---|---|
| **Incoming Calls** | **Alert** takes over the cluster and rings; **Ignore** lights the status icon and leaves the call in the Phone menu | Alert |
| **Incoming Messages** | **Prompt** asks before reading; **Read** displays and reads immediately; **Ignore** lights the icon without interrupting | Prompt |
| **Quick Replies** | Customizes the four fixed answers offered on the cluster when dictation is not practical | Built-in defaults |
| **Keep Sent on Screen** | How long "Sent" stays visible after sending a message (1 to 10 seconds) | 2 s |

See [[Calls]] and [[Messages]].

### Navigation & weather

| Setting | Effect | Default |
|---|---|---|
| **Intercept GPS Notifications** | Reads Google Maps turn-by-turn guidance for the cluster. Turning it off clears an active turn on the next Maps update | On |
| **Temperature Unit** | Celsius or Fahrenheit for the weather page and carousel entry | Based on phone region until set |
| **Weather Check Interval** | How often OpenSAB checks whether to fetch a new forecast (5 to 60 minutes; actual fetches happen after 5 km or 45 minutes). Applies on the next connection | 15 min |

See [[Navigation]] and [[Weather]].

### Crash detection (eCall)

Configures on-device crash detection: enable/disable toggle, emergency contact name and SMS phone number, impact sensitivity (**Low (6G)**, **Normal (4.5G)**, or **High (3.5G)**), cancellation countdown duration, and a **Simulate alert (no SMS)** test button. Requires **Send SMS** to dispatch real alerts. See [[Crash Detection]].

### Garage & webhooks

Configures proximity prompts and handlebar-triggered Home Assistant or HTTP webhooks (name, URL, optional encrypted Bearer token, optional JSON body, optional arrival geofence coordinates and radius, plus a **Test** button). See [[Garage Door]].

## System

### Local AI

Manages the optional on-device AI model (device RAM/storage compatibility check, recommended open-license model downloads with SHA-256 verification, manual `.litertlm` / `.task` import, model testing, and removal) and individual feature switches: **Enable local AI**, **Summarize long messages**, **Contextual quick replies**, and **Automatic ride title & summary**. See [[Local AI]].

### Advanced & diagnostics

#### Session log

Local diagnostic session logging is **enabled by default in all builds** (both release and debug) so you can inspect or export logs straight from your phone when reporting a bug. Nothing is uploaded automatically.

| Setting | Effect | Default |
|---|---|---|
| **Record session log** | Saves per-session diagnostic logs locally on the phone | On |
| **Storage limit** | Cap for stored session logs: 25, 50, 100, or 200 MB. Older logs are trimmed when a session closes | 50 MB |
| **View sessions** | Opens the recorded sessions list to inspect frame counts, warnings, and export a ZIP via Android's share sheet | Action |

#### Diagnostics & protocol options

| Setting | Effect | Default |
|---|---|---|
| **Verbose Protocol Logging** | Writes every protocol frame sent to the bike byte by byte into the session log (and logcat in debug builds). Useful when reporting display bugs ([[Troubleshooting]]) | On in debug builds, off in release builds until enabled |
| **Ask Again on Every HU_MODE** | Experimental. While connecting, re-requests the screen each time the cluster reports its native mode, up to 5 seconds. Applies on the next connection | Off |
| **Project Without Confirmation** | Experimental. Sends screens after 5 seconds even if the cluster has not confirmed handover. Applies on the next connection | Off |
| **Reset Session Keys** | Deletes saved session keys for every paired bike after confirmation. Use only when troubleshooting a broken pairing, because a bike that still holds its side of the key may refuse to reconnect until reset on the bike | Action |
| **Reset All Settings** | Restores every preference to its factory default while keeping saved motorcycles. Clears the first-launch flag so the Permissions screen opens again on next start | Action |

Debug builds also show a Cluster Lab launcher in this section.

### App updates

Checks GitHub Releases directly for newer APKs, verifies the SHA-256 checksum after downloading, and hands the verified APK to Android's package installer when you tap **Install**. Includes **Check automatically** (on by default), which checks when you open the app or after a ride disconnects, at most once a day and never while connected to the bike. When a check run in the background finds a new version, you get one silent notification for it. Turn the toggle off and neither happens.

### About OpenSAB

Displays the installed version and opens **Licences and credits**, listing attributions and licences for map data, satellite imagery, elevation tiles, weather data, and open source libraries.

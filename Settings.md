# Settings

Open **Settings** with the gear on the scan screen. Sections appear in the order below. Each row
shows its current value or a switch.

![The top of Settings](images/settings-top.png)

![Display and music settings](images/settings-display-music.png)

Names are as they appear on screen, except section headings, which are shortened where the screen adds a technical suffix. "Default" is what you get on a fresh install or after
**Reset All Settings**.

## Permissions

One card showing "N of M granted" (M is 13 on Android 13 and newer, and 12 on older versions, which have no Notifications row). Tap it to open the [[Permissions]] screen.

## Connectivity & Auto-Connect

| Setting | Effect | Default |
|---|---|---|
| **Auto-Connect to Motorcycle** | Starts the connection by itself when the bike's Bluetooth link appears. Only for bikes already saved. See [[Pairing Your Bike]] | On |
| **Auto-Disconnect on Shutdown** | Stops the connection service when the link to the bike is lost | On |
| **Wait for the Cluster Screen** | How long the app waits for the cluster to hand over its screen before saying it has not, 6 to 30 seconds | 10 s |
| **Reset Session Keys** | Deletes the session keys saved for every bike. Asks for confirmation. A new key exchange only happens if the bike asks for one. If the bike still holds its side of the key, it may refuse to connect until its own pairing is reset. This has not been tried on a bike, so use it only when asked to | Action |

## Paired Motorcycles

Lists the saved bikes with their series code. Nothing is listed until a bike has connected once.

- **Tap a bike** to edit its profile: **Name**, **Type** (Generic, Naked, Sport, Adventure,
  Touring, Custom, Scooter) and **Cluster** (Colour or Segments). A change to the cluster applies on
  the next connection. See [[Compatible Bikes]].
- **Bin icon** forgets the bike after a confirmation ("Forget Motorcycle?"). It also deletes the
  bike's session key, so the same caution as **Reset Session Keys** applies: if the bike still holds
  its side of the key, pairing again from the app may fail until the bike's own pairing is reset.
  This has not been tried on a bike.

## Display & Motorcycle Cluster

| Setting | Effect | Default |
|---|---|---|
| **Keep Screen On While Riding** | The phone screen does not turn off | On |
| **Show Over Lock Screen** | Lets the app's live dashboard appear over the lock screen, so a phone in a handlebar mount shows it without unlocking. Off: the dashboard waits behind the lock screen. The change applies straight away | On |
| **Cluster menu** | Order and visibility of the cluster's main menu (Weather, Navigation, Phone, Messages, Music, Volume). Hold the handle and drag to reorder, untick to hide, **Reset** to restore. At least one entry always stays visible | All six shown, factory order |
| **Application Theme** | System Default, Dark Theme (Recommended) or Light Theme | System Default |

## Music & Media Integration

| Setting | Effect | Default |
|---|---|---|
| **Favorite Music Player** | The player started when you press SELECT on the bike | System Default / Active Player |
| **Play on start-up** | Which content the favourite player starts with. Shown only for players that let other apps browse their library | Whatever the player suggests |
| **Auto-Resume Playback** | Starts your favourite player each time the bike connects, reconnections included, unless something is already playing. Needs a **Favorite Music Player**: with the default "System Default / Active Player" nothing starts. See [[Music]] | Off |
| **Handlebar Volume Control** | Lets the handlebar's volume buttons change the phone's music volume on the music pages and on the Volume page. Off: those presses do nothing there. The mute button is separate and keeps working. Menus with a cursor are not affected: the same buttons still move the cursor. See [[Music]] | On |
| **Mute action** | What the mute button does: **Pause music** or **Mute all** | Pause music |

See [[Music]].

## Navigation & GPS (Turn-by-Turn)

| Setting | Effect | Default |
|---|---|---|
| **Intercept GPS Notifications** | Reads Google Maps turn-by-turn directions for the cluster. Off: Maps' guidance is ignored, and a turn already on the cluster is withdrawn when Maps posts its next guidance update, not at the moment you flip the switch | On |

See [[Navigation]].

## Weather

| Setting | Effect | Default |
|---|---|---|
| **Temperature Unit** | Celsius or Fahrenheit, for the weather page and the menu entry | Chosen from your phone's country until you pick one |
| **Weather Check Interval** | How often the app checks whether to fetch the forecast again, 5 to 60 minutes. A new forecast is fetched after 5 km or 45 minutes. Applies from the next connection | 15 min |

See [[Weather]].

## Messages

| Setting | Effect | Default |
|---|---|---|
| **Incoming Messages** | **Prompt**: asks, with the sender's name, before reading the message aloud. **Read**: shows and reads it at once. **Ignore**: does not interrupt the screen; the indicator lights up and the message stays in the menu | Prompt |
| **Quick Replies** | The fixed answers offered on the cluster when talking is not an option. You can edit them | The app's built-in replies |
| **Keep Sent on Screen** | How long the cluster shows "Sent" before giving the screen back, 1 to 10 seconds | 2 s |

See [[Messages]].

## Calls & Telephony

| Setting | Effect | Default |
|---|---|---|
| **Incoming Calls** | **Alert**: shows the caller on the cluster and rings through audio. **Ignore**: does not interrupt the screen; the phone indicator lights up and the call stays in the menu | Alert |

See [[Calls]].

## Sound Cues

| Setting | Effect | Default |
|---|---|---|
| **Sound cues** | Short tones for moving, entering a page and whether an action went through. Independent from the voice | On |

## Voice Guidance

| Setting | Effect | Default |
|---|---|---|
| **Voice verbosity** | **None**: completely silent (sound cues still follow their own switch). **Standard**: essential information only (calls, messages, weather). **Advanced**: adds contextual help for the handlebar buttons | Standard |

See [[Voice And Sounds]].

## Time Server

| Setting | Effect | Default |
|---|---|---|
| **Motorcycle Clock Synchronization** | The phone offers its current time to the bike so the cluster clock can follow it. Off: it does not. The change applies from the next connection, not to one already running | On |

## Diagnostics & About

| Setting | Effect | Default |
|---|---|---|
| **Verbose Protocol Logging** | Writes every frame sent to the bike, byte by byte, to the log. Only debug builds keep a log at all, so in a release build the switch changes nothing you can see. See [[Troubleshooting]] | On in debug builds, off in release builds until you choose |
| **OpenSAB Version** | Shows the version. Not a setting | |
| **Reset All Settings** | Restores every preference above to its default. Asks for confirmation. Saved motorcycles are kept. The whole settings record is cleared, so the first-launch Permissions screen appears again the next time the app starts | Action |

Debug builds of the app show extra rows (a session log and a test for starting music with the screen
off). Release builds do not.

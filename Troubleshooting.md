# Troubleshooting

Find your symptom in the table, then follow the link to the page that covers it. Only one bike, a
Honda CB650R, has been tested, so on other bikes some of these causes may not apply. If nothing here
fits, the last section of this page says how to collect a log and what to include in a report.

## Symptom, likely cause, what to do

| Symptom | Likely cause | What to do |
|---|---|---|
| Pairing fails right after switching from Honda's app | Honda's app is still installed, or Android keeps the old pairing | Uninstall Honda's app, forget the bike in Android's Bluetooth settings, then pair again ([[Pairing Your Bike]]) |
| The scan finds no bike | The ignition is off, the bike is too far away, Bluetooth or the **Bluetooth** permission is off, or the BTU is already connected to another phone | Ignition on, phone close. Check Bluetooth and the permission in [[Permissions]]. Disconnect the bike from any other phone, then scan again ([[Pairing Your Bike]]) |
| Pairing fails with "Could not pair with the motorcycle..." or "The motorcycle never finished pairing..." | The Android pairing request was missed, or an old pairing is stuck | Accept the request when it appears. If the message adds a reason, forget the bike in Android's Bluetooth settings and pair again ([[Pairing Your Bike]]) |
| "Connection failed. Try again." | The link dropped while the app was setting up the session | Try again from the scan screen. If it repeats, report it, with a log if your build can make one (below) |
| The app says it is connected, but the cluster still shows its own screens | The cluster has not switched to the phone's screens, or you took the screen back on the bike | On the dashboard, press **Take the screen** ("The cluster owns the screen"). If the card says the cluster has not handed over its screen, press the d-pad on the handlebar and ask again. The app cannot send the cluster back to its own screens, that is done on the bike ([[Pairing Your Bike]], [[SAB Mode]]) |
| The cluster stays blank while connected | **Notification access** is off, so nothing reaches the cluster | Grant it in [[Permissions]]. Music, calls, messages and navigation all depend on it |
| The connection drops when the phone is in a pocket or the screen is off | Android put the app to sleep | Allow **Unrestricted battery** in [[Permissions]], and keep **Notifications** granted on Android 13 and newer so the connection service has its notification |
| It does not reconnect when I turn the key | **Auto-Connect to Motorcycle** is off, the bike was never saved, or Android stopped the service | Check the switch in [[Settings]]. Pair the bike once from the scan screen. Allow **Unrestricted battery** ([[Pairing Your Bike]]) |
| It disconnected when I switched the bike off | Expected: **Auto-Disconnect on Shutdown** stops the connection service when the link is lost | Nothing to do. Turn the switch off in [[Settings]] if you want the service to stay |
| It still misbehaves after changing the bike | The saved profile does not match the bike | Check **Name**, **Type** and **Cluster** under **Paired Motorcycles** ([[Settings]]). Do not use **Reset Session Keys** or forget the bike to fix it: the bike may then refuse the phone until its own pairing is reset. Report the problem instead, with a log if your build can make one (below) |
| Colours look wrong or the cluster shows odd text | The cluster type in the bike's profile does not match the real display | Change **Cluster** under **Paired Motorcycles** ([[Compatible Bikes]]). It applies on the next connection |
| Music does not show on the cluster | **Notification access** is off, the player publishes no media controls, or nothing is playing | Grant access ([[Permissions]]). Start playback once from the player. The Music entry shows the title while it plays ([[Music]]) |
| Select on Music ends on "App Error" | The player did not start within 8 seconds | Start it once by hand. Allow **Display over other apps** for a start with the phone locked ([[Music]]) |
| **Play on start-up** is unavailable for a player | Spotify does not let other apps browse its library | Music still starts and is controlled. See [[Music]] |
| Google Maps does not guide, or the cluster shows "Select on phone" or "Unlock your phone" | The route needs a choice on the phone, or the phone was locked when the route was sent | Choose the place on the phone, or unlock it. Keep Maps open so a route from a locked phone is not lost ([[Navigation]]) |
| The cluster shows no turns while I navigate | Only Google Maps is read, and **Notification access** must be on | Use Google Maps with guidance running ([[Navigation]]) |
| The cluster shows "No navigation app" | Google Maps is not installed | Install it ([[Navigation]]) |
| I hear nothing | **Voice verbosity** is **None**, the phone has no text-to-speech voice for its language, the phone is silent or in Do Not Disturb, or a call is in progress | Set **Standard** or **Advanced** in [[Settings]]. Check the phone's text-to-speech settings and volume. The voice stays quiet during a call ([[Voice And Sounds]]) |
| I hear the voice but not the tones | **Sound cues** are off, or the channel the tones use is muted | Turn **Sound cues** on. The tones follow the notification volume, or the music volume with a headset connected ([[Voice And Sounds]]) |
| "I didn't catch that", "No network" or "Open OpenSAB for mic" | Nothing was heard, the phone's speech service needs a connection, or Android silenced the microphone | See the table of cluster lines in [[Voice And Sounds]]. For the last one, open the app on the phone once |
| Calls do not ring on the cluster | Older than Android 12, **Notification access** is off, or **Incoming Calls** is set to **Ignore** | See [[Calls]] |
| A message does not appear on the cluster | **Notification access** is off, or **Incoming Messages** is set to **Ignore** | See [[Messages]] |
| No ride is recorded | **Precise location** is missing: it was never asked for after an update, only approximate location is allowed, or it was denied. Or **Record rides** is off | Tap the card on the **Rides** tab, or the button on the ride chip. If Android no longer asks, turn on **Use precise location** in OpenSAB's Android settings. See [[Ride Log]] |
| No weather | **Approximate location** or the phone's location switch is off, or there is no internet | See [[Weather]] and [[Permissions]] |
| A handlebar press does something unexpected | Back and Select mean different things on each page | See [[Using The Cluster]] |
| The bike is one nobody has tested and things look odd | The cluster may differ from the CB650R | Get a log, and see [[Contributing Traces]] |

## Getting a log for a bug report

A log turns "it does not work" into something that can be fixed. It says how far the connection
got and what the bike answered.

### From the app

The app records each connection as a session and can share it. This works without a computer.

1. Reproduce the problem: connect, do the thing that fails, and leave the app open for a while.
2. Open **Settings** and find the **Session log** section.
3. Press **View sessions**. The list shows the newest session first. Each line says how many frames
   were sent and how many were rejected, and whether the screen came up ("screen in ... s" or "no
   screen"). **Only with ⚠** shows only the sessions that had a problem.
4. Open the session, or select several, and press **Share this session**, **Share** or **Share all**.
5. Read the **Before sharing** notice, then choose where to send the file.

The app builds one zip file and hands it to Android's share sheet. If it cannot build the file it
says "Could not build the file".

**Check the log before you attach it to a public issue.** The notice says it: "The log includes
names, numbers and message texts." That means contacts' names, phone numbers and the text of messages
that reached the cluster. Open the file, search for anything personal, and remove it. If you would
rather not post it, say so in the report and offer it privately.

The session log is only recorded by debug builds, which is what you get when you build the app from
source ([[Installing]]). If **Settings** has no **Session log** section, your build records nothing.
Install a debug build, reproduce the problem again and share that.

**On a release build there is no log to send.** Report without one, or install a debug build to
capture one. A report without a log is still useful if it says what you did and what you saw (see
the list at the end of this page).

### With adb, if you are comfortable with it

You need a computer with `adb` and USB debugging (or wireless debugging) on the phone. This gets the
app's lines from the phone's log. The app writes each line to both this log and the session log, but
only in a debug build: a release build writes almost nothing to either, so this is useful on a debug
build only.

```
adb logcat -c
```

Reproduce the problem, then, with the app still running:

```
adb logcat -d -v threadtime --pid=$(adb shell pidof com.opensab) > opensab-log.txt
```

The first command clears the phone's log buffer so the file holds only this attempt. The second
writes the lines from the app's process to `opensab-log.txt`. If the app was restarted after the
problem, the process id is new and the file will miss what came before. In that case leave out
`--pid=...` and search the full log for `opensab`. In Windows PowerShell, run
`adb shell pidof com.opensab` first and paste the number after `--pid=`.

The same warning applies: the file can contain names, numbers and message text. Read it and remove
them before posting.

For more detail, use **Verbose Protocol Logging** in [[Settings]]. It adds the frames sent to the bike,
byte by byte, which is worth attaching to a report about a screen that looks wrong. It is on by
default in debug builds. Only debug builds write this log at all, so in a release build the switch
changes nothing you can see.

### What to include in the report

- The bike model and year, and the phone model and Android version.
- What you did, what you expected and what happened.
- Whether it happens every time.
- The log, if your build can make one, once you have checked it for personal data.

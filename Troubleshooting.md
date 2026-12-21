# Troubleshooting

Look up your symptom in the table below and follow the link to the relevant feature page. Testing so far has focused on a Honda CB650R, so other Honda models may behave slightly differently. If your issue is not listed, the second half of this page explains how to share a session log and what details to include in a bug report.

## Common issues

| Symptom | Likely cause | What to try |
|---|---|---|
| Pairing fails right after switching from Honda's official app | Honda's app is still installed, or Android still holds the old pairing | Uninstall Honda's app, forget the `HONDA BTU...` entry in Android's Bluetooth settings, and pair again ([[Pairing Your Bike]]) |
| Scan finds no bike | Ignition is off, phone is out of range, Bluetooth or the Bluetooth permission is off, or the BTU is connected to another phone | Turn ignition on and move closer. Check Bluetooth and permissions in [[Permissions]]. Disconnect any other phone and scan again ([[Pairing Your Bike]]) |
| "Could not pair with the motorcycle..." or "The motorcycle never finished pairing..." | The Android pairing dialog was missed, or an old bond is stuck | Accept the Android pairing dialog when it appears. If the error includes a specific reason, forget the bike in Android Bluetooth settings and retry ([[Pairing Your Bike]]) |
| "Connection failed. Try again." | The BLE link dropped during session setup | Retry from the scan screen. If it repeats, share a session log (see below) |
| Connected, but the cluster stays on its own screens | The cluster has not handed over the display, or you switched back on the bike | Tap **Take the screen** on the dashboard. If the card says the cluster has not handed over its screen, press the handlebar d-pad once (this also clears any cluster warning) and ask again. Returning to native screens is always done on the bike ([[Pairing Your Bike]], [[SAB Mode]]) |
| Cluster stays blank while connected | **Notification access** is off | Grant **Notification access** in [[Permissions]]. Music, calls, messages, and navigation all require it |
| Connection drops when the phone is locked in a pocket | Android put OpenSAB to sleep | Grant **Unrestricted battery** in [[Permissions]], and keep **Notifications** enabled on Android 13+ so the foreground service stays visible |
| Does not auto-reconnect when turning the key | **Auto-Connect to Motorcycle** is off, the bike was never saved, or Android killed the service | Check **Auto-Connect to Motorcycle** under **Settings › Bike & connection**, make sure the bike was paired once via the scan screen, and allow **Unrestricted battery** ([[Pairing Your Bike]]) |
| Disconnects when turning the bike off | Normal behavior when **Auto-Disconnect on Shutdown** is on | Turn **Auto-Disconnect on Shutdown** off under **Settings › Bike & connection** if you want the service to remain active |
| Misbehaves after switching bikes | Saved bike profile does not match the current display | Check **Name**, **Type**, and **Cluster** under **Settings › Bike & connection › Paired Motorcycles** ([[Settings]]). Avoid resetting session keys or forgetting the bike unless asked, as the bike may refuse connections until its own pairing is cleared. Export a session log instead |
| Colours look wrong or text looks garbled | Cluster type in the bike profile does not match the hardware | Switch **Cluster** between Colour and Segments under **Paired Motorcycles** ([[Compatible Bikes]]); takes effect on the next connection |
| Music does not show on the cluster | **Notification access** is off, nothing is playing, or the player publishes no media session | Grant **Notification access** ([[Permissions]]) and start playback once in your player ([[Music]]) |
| Selecting Music shows "App Error" | The player did not respond within 8 seconds | Start the player once manually. Grant **Display over other apps** so OpenSAB can start it while locked ([[Music]]) |
| **Play on start-up** is greyed out | Spotify blocks other apps from browsing its library | Playback start and handlebar controls still work normally ([[Music]]) |
| Google Maps does not start, or cluster shows "Select on phone" / "Unlock your phone" | Maps needs you to pick among multiple results, or the phone was locked while Maps was closed | Pick the place on the phone, or unlock it. Keeping Google Maps open avoids dropped routes when locked ([[Navigation]]) |
| No turns appear while navigating | Guidance is inactive or from an unsupported app, or **Notification access** is off | Start turn-by-turn guidance in Google Maps, Organic Maps, or CoMaps and check [[Permissions]] ([[Navigation]]) |
| Cluster shows "No navigation app" when starting a route by voice | Google Maps is not installed | Install Google Maps ([[Navigation]]) |
| No spoken voice prompts | **Voice verbosity** is **None**, no TTS voice is installed, phone is muted / in Do Not Disturb, or a call is active | Set **Voice verbosity** to **Standard** or **Advanced** in [[Settings]], check Android TTS and volume, and remember voice stays silent during calls ([[Voice And Sounds]]) |
| Voice works, but no sound cues | **Sound cues** is off, or the cue audio channel is muted | Enable **Sound cues** in [[Settings]]. Cues use notification volume on speaker and media volume on a headset ([[Voice And Sounds]]) |
| "I didn't catch that", "No network", or "Open OpenSAB for mic" | No speech heard, speech recognizer needs data, or Android blocked background mic access | Check the microphone error table on [[Voice And Sounds]]. For "Open OpenSAB for mic", open the app once on the phone |
| Incoming calls do not ring on the cluster | Phone runs older than Android 12, **Notification access** is off, or **Incoming Calls** is set to **Ignore** | See [[Calls]] |
| Messages do not show on the cluster | **Notification access** is off, **Incoming Messages** is set to **Ignore**, or the app is not on the supported list | See [[Messages]] |
| Rides are not recorded | **Precise location** is missing (or only approximate is granted), or **Record rides** is off | Tap the prompt card on the **Rides** tab or the Bike tab ride chip. If Android does not show the dialog, enable **Use precise location** under OpenSAB's Android settings ([[Ride Log]]) |
| Weather stays empty | **Approximate location** or Android's Location toggle is off, or there is no internet connection | See [[Weather]] and [[Permissions]] |
| Handlebar button does something unexpected | Back and Select have different actions on different pages | Check the button tables on [[Using The Cluster]] |
| Untested bike model behaves oddly | Your cluster may expect different frames than a CB650R | Share a session log and see [[Contributing Traces]] |

## Getting a log for a bug report

A session log shows exactly how far the connection progressed, which frames were sent, and how the motorcycle responded.

### From inside the app (recommended, works on all builds)

Session logging is **enabled by default in both release and debug builds**, so you do not need a computer or a special build to capture a log. Everything stays locally on your phone until you choose to share it.

1. Open **Settings › Advanced & diagnostics › Session log** and verify that **Record session log** is turned on.
   - If you are reporting a screen layout, colour, or protocol issue, also switch on **Verbose Protocol Logging** right below it in **Advanced & diagnostics**. That adds byte-by-byte frame dumps to the session log (on by default in debug builds, off in release builds until you turn it on).
2. Reproduce the problem: connect to the bike, trigger the issue, and wait a few seconds.
3. Return to **Settings › Advanced & diagnostics › Session log** and tap **View sessions**.
4. Sessions are listed newest first, showing frame counts, rejected frames, and whether the cluster handed over its screen ("screen in ... s" or "no screen"). Toggle **Only with ⚠** to filter to sessions with errors.
5. Open the session (or select several) and tap **Share this session**, **Share**, or **Share all**.
6. Review the **Before sharing** notice and pick where to save or send the ZIP file. (If packaging fails, the app displays "Could not build the file".)

**Inspect the ZIP before posting it publicly.** As the notice warns, the log can include contact names, phone numbers, and message text that reached the cluster. Open the exported files, search for personal details, and redact them before attaching to a public issue. If you prefer not to post a log publicly, mention that in the issue and offer to share it privately.

### With adb (debug builds only)

If you built a debug APK from source and have a computer with `adb` and USB or wireless debugging enabled, you can also pull live logcat output. Release builds do not write to logcat, so use the in-app **Session log** above for release APKs.

Clear the buffer first:

```
adb logcat -c
```

Reproduce the problem, then dump the app's log while OpenSAB is still running:

```
adb logcat -d -v threadtime --pid=$(adb shell pidof com.opensab) > opensab-log.txt
```

If OpenSAB restarted after the failure, its process ID changed; drop `--pid=...` and filter the full dump for `opensab`. In Windows PowerShell, run `adb shell pidof com.opensab` separately and paste the number after `--pid=`.

Check and redact personal data (names, numbers, message text) before sharing `opensab-log.txt`.

### What to include in a bug report

- Bike model and year, plus phone model, Android version, and OpenSAB version.
- Steps to reproduce, what you expected, and what happened instead.
- Whether the problem happens every time or intermittently.
- The exported session log ZIP (with any personal data redacted).

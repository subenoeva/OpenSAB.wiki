# Music

The cluster shows what your phone's music player is playing and lets you pause, skip forward, and adjust volume from the handlebar. OpenSAB does not play audio files itself; it controls whichever player app you use through Android's standard media session APIs.

You need **Notification access** granted in [[Permissions]] so OpenSAB can read playback state from your player. Without it, the Music entry stays blank.

## What you see

On the root carousel, the Music entry displays the current track title and artist while audio is playing (see [[Using The Cluster]]).

Pressing Select opens one of two screens depending on whether audio is already playing:

- **Music page** (when playing): header "Music", track title on line 1, artist on line 2. If the player omits the track title, "Music" appears instead. The left action shows a play/pause icon and the right action shows next-track.
- **Loading page** (when paused, stopped, or closed): header "Loading" with a spinner while OpenSAB starts your player. As soon as audio begins, the screen switches to the Music page.

If the player fails to start within 8 seconds, the cluster displays **App Error** with a cancel icon, announces "Music app is not responding" (when voice is on), and exits automatically after 5 seconds. You can press Back sooner to leave.

The cluster's status icons indicate when music is playing and when audio is muted (either explicitly muted or turned down to zero).

## What you control

On the Music page:

| Press | Effect |
|---|---|
| Back | Play or pause |
| Select | Next track |
| Previous (or volume up) | Volume up (when **Handlebar Volume Control** is on) |
| Next (or volume down) | Volume down (when **Handlebar Volume Control** is on) |
| Mute | Pause or mute (see below) |
| Menu | Return to the root carousel |

Notice that Back toggles play/pause while Select skips to the next track. Because that can feel backwards at first, try it once while parked. There is no previous-track button mapping on the handlebar.

Volume buttons adjust Android's media stream. Opening the **Volume** entry on the carousel shows the current level as a percentage (or "Mute"). There, Previous and Next raise or lower volume (if **Handlebar Volume Control** is on), Select toggles mute, and Back returns to the carousel. Hitting 0% or 100% plays a short low tone.

Related options live under **Audio, music & voice** in [[Settings]]:

- **Mute action**: chooses what the Mute button does everywhere. **Pause music** (default) pauses or resumes playback while leaving navigation voice prompts audible. **Mute all** mutes the media volume stream.
- **Handlebar Volume Control** (on by default): controls whether volume presses adjust media volume on the Music and Volume pages. Turn it off if you prefer to ignore those presses there. The Mute button stays active either way, and cursor lists still use Previous/Next to scroll.

On the Loading and App Error pages, Back cancels, Mute keeps working, and volume presses follow **Handlebar Volume Control**.

## Choosing what plays

- **Favorite Music Player** ([[Settings]]): picks which app launches when you open Music with nothing playing. The default, "System Default / Active Player", targets whichever player was active most recently. If your chosen player is closed, OpenSAB starts it in the background even with the screen locked in your pocket. Grant **Display over other apps** in [[Permissions]] so Android allows this background launch.
- **Play on start-up**: lets you browse your favourite player's library on the phone and pin a specific playlist, album, or saved-songs collection so a cold start plays what you want instead of the player's default suggestion. The pin is stored per player and ignored if you switch favourites. If the pinned item fails to start, OpenSAB falls back to the player's default. Shuffle remains controlled by the player itself.
- **Auto-Resume Playback** (off by default): starts your favourite player automatically whenever the bike connects or reconnects, unless something is already playing. Requires a specific **Favorite Music Player**; nothing starts if it is left on "System Default / Active Player".
- **Auto-pause on disconnect** (off by default): automatically pauses music playback when the bike disconnects.

## Compatible players

Playback control works with almost any Android app that publishes a standard media session. When picking a favourite, OpenSAB filters its list to known music, podcast, audiobook, and radio apps, leaving out browsers, messengers, and video players.

Both Tidal and Spotify have been tested with OpenSAB. Start-up content pinning has been tested with Tidal.

## Known limits

- **Spotify blocks third-party library browsing**, so **Play on start-up** is disabled for it (the settings row notes that Spotify does not let other apps browse its library). Playback start and handlebar controls still work normally.
- If a player does not respond within 8 seconds, the cluster shows the App Error screen.
- Android can block cold starts when the phone is locked. If music fails to start from your pocket, check **Display over other apps** in [[Permissions]] or unlock the phone once.
- Skipping to the previous track is not supported from the handlebar.
- Displayed metadata comes straight from the player's media session; if a player leaves the title blank, the cluster shows "Music".

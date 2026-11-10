# Music

The cluster shows what your music player is playing and lets you pause, skip and change the volume
from the handlebar. OpenSAB does not play music itself. It talks to whichever player app you use
through Android's media controls.

The app needs **Notification access** to see the player's state (see [[Permissions]]). Without it the
Music entry has nothing to show.

## What you see

On the root carousel, the Music entry shows the track title and the artist while music is playing.
See [[Using The Cluster]].

Select on that entry opens one of two pages, depending on the player:

- **Music page**, when something is playing. Header "Music", the track title on the first line and
  the artist on the second. If the player gives no title, the header word stands in for it. The left
  action shows a play or pause icon and the right action shows a next-track icon.
- **Loading page**, when nothing is playing: a paused player, a stopped one, or none running. Header
  "Loading" with a spinner icon. The app starts playback and swaps this page for the music page as
  soon as audio plays.

If the player has not started within 8 seconds, the app shows **App Error** with a cancel icon,
says "Music app is not responding" (with the voice on) and goes back by itself after 5 seconds. You
can also leave with Back.

The cluster's status icons show music playing and muted (a mute state, or volume turned all the way
down).

## What you control

On the music page:

| Press | Effect |
|---|---|
| Back | Play or pause |
| Select | Next track |
| Previous (or volume up) | Volume up, if **Handlebar Volume Control** is on |
| Next (or volume down) | Volume down, if **Handlebar Volume Control** is on |
| Mute | Pause or mute, see below |
| Menu | Back to the carousel |

Back is play and pause and Select is the next track. That is the reverse of what the names suggest,
so it is worth trying once while parked. There is no previous-track press on the handlebar.

The volume is the phone's music volume. The **Volume** entry of the carousel opens a page that shows
the level as a percentage and an icon, or "Mute" when muted. Previous and Next raise and lower it
(while **Handlebar Volume Control** is on), Select toggles mute, Back returns to the carousel. A short low tone plays when you press up at the
top or down at the bottom.

**Mute action** in [[Settings]] decides what the mute press does everywhere: **Pause music** (the
default) pauses or resumes the player, which leaves navigation voice untouched, and **Mute all**
mutes the music volume.

**Handlebar Volume Control** in [[Settings]] (on by default) decides whether the volume presses change
the volume on the music pages and the Volume page. With it off they do nothing there. Mute is not part
of it and keeps working. Lists and menus with a cursor are unaffected: there the same presses move the
cursor.

On the loading and error pages, Back cancels. Mute keeps working, and the volume presses follow
**Handlebar Volume Control**.

## Choosing what plays

**Favorite Music Player** in [[Settings]] is the app that starts when you open Music with nothing
playing. The default, "System Default / Active Player", uses the player that was last active.

If the favourite is not running, the app starts it in the background, even with the screen off and
the phone in a pocket. Allow **Display over other apps** in [[Permissions]] for this to work with the
phone locked. Without it, Android may block the start until you unlock.

**Auto-Resume Playback** in [[Settings]] (off by default) starts the favourite player each time the
bike connects, including a reconnection after a drop, so music can begin without touching the
handlebar. It only works with a favourite chosen: with "System Default / Active Player" nothing
starts. If something is already playing, it leaves it alone.

**Play on start-up** in [[Settings]] picks what the favourite player starts with, so a cold start
does not always land on whatever the player suggests. You walk the player's library from the phone
and pin a playlist, an album or your saved songs. The choice is kept per player, and it is ignored
if you change the favourite. If the pinned item does not start, the app falls back to what the
player suggests. Pinning chooses **what** plays, not where it starts: shuffle is the player's own
setting and the app cannot switch it.

## Players

Control works with any player that publishes a media session, which is nearly every music app. The
app keeps a list of known players (streaming services, podcast and radio apps, local players) and
leaves out video apps, messengers and browsers when you pick a favourite.

Tidal and Spotify have both been used with the app. Only Tidal has been used to pin start-up content.

## Known limits

- **Spotify does not let other apps browse its library.** **Play on start-up** is therefore
  unavailable for it. The row explains this ("... does not let other apps browse its library"). Music
  still starts and is controlled, but it starts on what Spotify offers.
- A player that never answers ends on the error page after 8 seconds.
- A cold start with the phone locked can be blocked by Android. If music does not start from a
  pocket, unlock the phone once, and check **Display over other apps**.
- Skipping to the previous track is not available from the handlebar.
- The app reads Android's media controls, so it can show only what the player publishes. A player
  that leaves the title empty shows the word "Music" instead.

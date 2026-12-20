# Using The Cluster

Once OpenSAB connects and the instrument cluster hands over its screen (see [[SAB Mode]]), you control everything from the handlebar switch. This page covers the main menu, button behavior, incoming alerts, and riding with voice prompts. Feature-specific details live on [[Music]], [[Calls]], [[Messages]], [[Navigation]], [[Weather]], [[Voice And Sounds]], [[Crash Detection]], and [[Garage Door]].

Testing so far has been done on a Honda CB650R. Exact cluster layouts vary by bike model, so this page focuses on what the app sends and how it responds to handlebar inputs.

## The root carousel

The first screen OpenSAB projects is the **root carousel**, a vertical list showing one entry at a time. Its default order is:

1. Weather
2. Navigation
3. Phone
4. Messages
5. Music
6. Volume

You can reorder or hide entries under **Cluster menu** in [[Settings]], as long as at least one entry stays visible. Changes apply right away, even during an active session.

Each entry shows its name in the header and live status in the body:

| Entry | Body while active | Select opens |
|---|---|---|
| Weather | Current temperature, unit, and condition icon. Shows a "no weather" icon if no forecast has arrived yet. | The weather page (always openable so you can request a refresh). See [[Weather]]. |
| Navigation | Distance to the next turn and maneuver arrow while Google Maps is guiding. | The live guidance page when guiding, or the navigation menu otherwise. See [[Navigation]]. |
| Phone | Caller name or number with "Ringing" or "In Call" during a call. | The live call page during a call, or the call menu otherwise. See [[Calls]]. |
| Messages | Sender on line 1 and message preview on line 2 when an unread message is waiting. | The unread message if there is one, or the compose menu otherwise. See [[Messages]]. |
| Music | Track title and artist while playing. | Playback controls when music is playing, or starts your music player otherwise. See [[Music]]. |
| Volume | Blank. | The volume control page. |

Small directional arrows show where you can navigate: up when there is an entry above, down when there is one below, and right when pressing Select opens the entry. The list stops at the top and bottom instead of wrapping around; pressing past either end plays a short low tone if sound cues are on ([[Voice And Sounds]]).

The cluster's status indicators light up whenever a feature is active: music playing, muted, a call ringing or in progress, an unread message, or active turn-by-turn guidance. Even if you set calls or messages to **Ignore** in [[Settings]], their status indicator still lights up and you can still open them from the carousel.

## The switches

The bike reports ten input values to the app, eight of which are button presses: **Previous**, **Next**, **Back**, **Select**, **Menu**, **Volume up**, **Volume down**, and **Mute**. Which physical switch sends each code depends on the bike. On a CB650R, a short press left on the four-way switch sends Back, and a long press left is reported to send Menu (though that long press has not yet been verified in a recorded session; see [[Handlebar Input]] for the full map).

Button behavior depends on the active screen.

### On the carousel

| Press | Effect |
|---|---|
| Previous / Next | Move up or down through the entries |
| Select | Open the current entry |
| Menu | Repeat the spoken announcement for the current entry |
| Back, volume, mute | No effect |

### On a menu or list

The Phone, Messages, and Navigation menus, contact lists, and quick-reply lists share the same controls:

| Press | Effect |
|---|---|
| Previous / Next | Move the cursor up or down. In the Navigation menu, contact lists, and quick replies, the volume up/down buttons also move the cursor. |
| Select | Open or choose the highlighted item |
| Back | Go back one step |
| Menu | Jump straight back to the root carousel |

### On a feature page

Back and Select change meaning from one feature page to another. On the Music page, for instance, Back toggles play/pause and Select skips to the next track. Check each feature's page before riding so the buttons do what you expect.

Two rules stay consistent across nearly every feature page:

- **Menu** jumps back to the root carousel (and dismisses an interrupting message screen).
- **Previous / Next and the volume buttons** adjust the phone's media volume unless **Handlebar Volume Control** is turned off in [[Settings]]. **Mute** either pauses music or mutes media volume based on **Mute action** in [[Settings]] (default: pause).

The only exceptions are cursor lists (where Previous and Next move the highlight) and the carousel, Phone menu, and Messages menu (where the volume buttons do nothing).

## Menus, alerts, and interruptions

A **menu** is any list with a moving cursor: the root carousel, the Phone and Messages menus (voice or favourites), the Navigation menu (voice search), and the quick-reply list. With sound cues enabled, moving plays a short high tone and hitting the end of the list plays a lower tone.

The protocol also supports **pop-ups** (short overlays that dismiss on Select, Back, or after a few seconds), falling back to a status icon on clusters that do not support them. No current feature uses pop-ups.

Instead, time-sensitive events take over the full cluster screen as dedicated pages:

- **Incoming calls** take over the screen from any page when **Incoming Calls** is set to **Alert**. Select answers and Back declines. Once the call ends, the cluster returns to the screen you were on.
- **Incoming messages** take over the screen unless **Incoming Messages** is set to **Ignore**, either asking first (**Prompt**) or reading immediately (**Read**). Pressing Back returns to your previous screen and leaves the message unread, keeping its indicator lit and its entry available in the carousel.
- **Crash Detection** and **Garage Door** prompts can also appear on the cluster when those features are enabled (for example, a cancellable SOS countdown after a heavy impact or a one-press garage action when you approach home). See [[Crash Detection]] and [[Garage Door]].
- **Priority**: urgent alerts outrank lower-priority screens. If a call arrives while a message is on screen, the call takes over. New interruptions replace the current one rather than stacking up.

If you switch the bike back to its native tachometer or trip screens, OpenSAB pauses drawing and remembers where you were. When you return to SAB mode, you land on the same page. You can also tap **Take the screen** on the phone's dashboard to request the cluster display again ([[Pairing Your Bike]]).

While connected, the phone dashboard shows a live mirror of the cluster alongside on-screen buttons for every active handlebar action on the current page. Tapping those buttons sends the exact same commands as the physical switches.

## Riding without looking

With **Voice verbosity** set to **Standard** or **Advanced** in [[Settings]], OpenSAB reads out where you are as navigation guidance audio, ducking your music briefly while it speaks. See [[Voice And Sounds]] for details.

- **Carousel**: each step announces the entry and its status, such as "Weather, partly cloudy, 18 degrees", "Messages, message from Ana", "Music, playing [title]", "Navigation, guiding", "Phone", or "Volume". Empty entries say "Weather, no data", "Messages", or "Music".
- **Menus**: opening a menu announces its title once ("Phone", "Messages", or "Navigation") followed by the highlighted row ("Voice call", "Favorites", "Voice compose", "Voice search"). Unavailable rows say so explicitly ("Voice call, unavailable", "Favorites, empty").
- **Feature pages**: readings, forecasts, highlighted contacts, confirmations ("Message sent"), and errors ("I didn't catch that") are read aloud.
- **Advanced mode** appends button hints after each prompt, such as "Press Select to hear the forecast." or, on the Music page, "Select, next song. Back, pause. Up and down, volume."

Each new phrase immediately cuts off the previous one so you can scroll quickly without waiting. Returning to a menu or pressing Menu on the carousel repeats the current prompt. Voice prompts stay silent during an active phone call.

## Known limits

- Only a Honda CB650R has been tested on the road so far; other Honda clusters may behave slightly differently.
- Cluster text lines are limited to 30 bytes. Long titles, names, and messages are truncated on the display, though the voice reads the full text.
- Spoken menu prompts are verified by automated tests, but full helmet-audio road testing is still ongoing.

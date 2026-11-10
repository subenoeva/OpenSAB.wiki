# Using The Cluster

Once the app is connected and the cluster has switched to showing the phone's screens (see
[[SAB Mode]]), you work it from the handlebar switch. This page covers the main menu, what each
press does, how calls and messages take over the screen, and how to use the app without looking.
Each feature has its own page: [[Music]], [[Calls]], [[Messages]], [[Navigation]], [[Weather]] and
[[Voice And Sounds]].

Only one bike has been tested, a Honda CB650R. What the cluster looks like on a given bike has not
been captured for this guide, so this page describes what the app sends and how it reacts to your
presses.

## The root carousel

The first page the app sends is the **root carousel**: a vertical list with one entry shown at a
time. The default order is:

1. Weather
2. Navigation
3. Phone
4. Messages
5. Music
6. Volume

You can reorder the entries or hide some in **Cluster menu** in [[Settings]]. At least one entry
always stays visible. A change applies even while the page is on the cluster.

Each entry has a header (the name in the list above) and a body that shows live information:

| Entry | Body while there is something to show | Select opens |
|---|---|---|
| Weather | The temperature with its unit, and an icon for the conditions. With no reading yet, a "no weather" icon | The weather page. It is always open, so you can ask for a fresh reading even when none has arrived. See [[Weather]] |
| Navigation | While Google Maps is guiding: the distance to the next turn and the maneuver arrow | The live guidance page when guiding, otherwise the navigation menu. See [[Navigation]] |
| Phone | During a call: the caller's name or number, and "Ringing" or "In Call" | The live call when there is one, otherwise the call menu. See [[Calls]] |
| Messages | With an unread message: the sender on the first line and the text on the second | The message when there is an unread one, otherwise the compose menu. See [[Messages]] |
| Music | While playing: the track title and the artist | The player controls when music is playing, otherwise starts playback. See [[Music]] |
| Volume | Nothing extra | The volume page |

Small arrows show where you can go. An up arrow appears when there is an entry above, a down arrow
when there is one below, and a right arrow when Select opens the entry. The list does not wrap
around: at the first or last entry a press does nothing except play a short tone (see
[[Voice And Sounds]]).

The status icons of the cluster are lit while something is live: music playing, muted, a phone call
ringing or active, an unread message, navigation guiding. If you set calls or messages to
**Ignore** in [[Settings]], the icon still lights and the entry still works, but the screen is not
taken.

## The switches

The bike reports ten values to the app. Eight are presses: **Previous**, **Next**, **Back**,
**Select**, **Menu**, **Volume up**, **Volume down** and **Mute**. Which physical switch sends which
depends on the bike. On a CB650R a short press on the left of the four-way switch is Back. A long press
there is reported to be Menu, but this has not yet been confirmed in a recorded session
([[Handlebar Input]] has the full list). The tables below use the function
names.

What a press does depends on the page you are on.

### On the carousel

| Press | Effect |
|---|---|
| Previous / Next | Move to the entry above or below |
| Select | Open the entry |
| Menu | Say the current entry again (useful with the voice on) |
| Back, volume, mute | Nothing |

### On a menu or list

The Phone, Messages and Navigation menus, the list of contacts and the list of quick replies work
alike.

| Press | Effect |
|---|---|
| Previous / Next | Move up or down. On the Navigation menu, the contact list and the quick replies, the volume up and down buttons move the cursor too |
| Select | Open the row, or choose the item under the cursor |
| Back | One step back |
| Menu | Straight back to the carousel |

### On a feature page

Every feature page gives Back and Select a meaning of its own, and the same word does not always
mean the same thing. On the music page, for example, Back is play and pause and Select is the next
track. Read the page for the feature before you ride.

Two things hold on almost every feature page:

- **Menu** returns to the carousel. It also gives the screen back if a message had taken it.
- **Previous / Next and the volume buttons** change the phone's music volume (unless **Handlebar Volume Control** is off in [[Settings]]). **Mute** either pauses
  the music or mutes it, depending on **Mute action** in [[Settings]] (the default is pause).

The exceptions are lists, where Previous and Next move the cursor instead, and the carousel and the
Phone and Messages menus, where the volume buttons do nothing.

## Menus and pop-ups

A **menu** is a list with a cursor. The carousel is one. So are the Phone menu (call by voice or from
favourites), the Messages menu (the same two rows), the Navigation menu (voice search) and the list
of quick replies. Moving through a menu plays a short tone at each row and a lower one at the end
of the list, when sound cues are on.

A **pop-up** is a short message drawn over the current page. The app supports them: a pop-up closes
with Select or Back, or by itself after a few seconds, and while it is up it takes every other
press. On a bike that does not accept pop-ups, the app lights a status icon instead. No feature
uses pop-ups today, so you should not meet one.

What does interrupt you is a call or a message:

- A **ringing call** takes the whole screen as a page, whatever you were doing. Select answers and
  Back declines. When the call ends you are back where you were.
- An **unread message** takes the screen too, unless **Incoming Messages** is set to **Ignore**.
  Depending on that setting it either asks first or reads at once. Back gives the screen back and
  leaves the message unread: its icon stays lit and it stays in the carousel.
- A call outranks a message. If a message is on screen and a call arrives, the call takes over. A
  new claim on the screen replaces the old one; they do not stack.

If you take the cluster back to its own screens on the bike, the app stops drawing but keeps its
place. When the cluster shows the phone again you are on the same page. The dashboard in the app
has a **Take the screen** button for asking again (see [[Pairing Your Bike]]).

While connected, the dashboard also shows a copy of the cluster with a button for each press that
does something on the current page. Those buttons send the same presses as the handlebar.

## Riding without looking

With **Voice verbosity** on **Standard** or **Advanced** in [[Settings]], the app says where you
are. It speaks as navigation guidance audio and lowers the music while it talks. See
[[Voice And Sounds]] for the setting and the sounds.

- **Carousel.** Every move says the entry and its state, for example "Weather, partly cloudy, 18
  degrees", "Messages, message from Ana", "Music, playing" and the title, "Navigation, guiding",
  "Phone" or "Volume". With nothing to report: "Weather, no data", "Messages", "Music".
- **Menus.** Entering says the menu name once ("Phone", "Messages" or "Navigation") and then the
  row: "Voice call", "Favorites", "Voice compose", "Voice search". A row that cannot open says so:
  "Voice call, unavailable" or "Favorites, empty".
- **Pages.** Readings, forecasts, contact names under the cursor, results such as "Message sent" and
  failures such as "I didn't catch that" are spoken.
- **Advanced** adds what to press after each phrase, for example "Press Select to hear the forecast."
  or, on the music page, "Select, next song. Back, pause. Up and down, volume."

Each phrase is cut off by the next one, so you can scroll fast. When you return to a menu, or press
Menu on the carousel, the announcement is said again. Nothing is said during a phone call.

## Known limits

- Only a CB650R has been tested. Other bikes may differ in what the cluster can draw.
- Text on the cluster is short: each line is cut to 30 bytes. Long names or messages are truncated
  on the screen, although the voice reads the whole text.
- The spoken menu guide is covered by automated tests. It has not yet been confirmed on a bike with
  a helmet on.

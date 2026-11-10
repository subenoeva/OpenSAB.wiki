# Navigation

The cluster can show the next turn while Google Maps guides you, and you can start a route by voice
from the handlebar. OpenSAB does no routing of its own. Google Maps plans and guides, and the app
reads what Maps shows in its guidance notification.

**Only Google Maps is supported.** Waze, Calimoto and other navigation apps are not read.

The app needs **Notification access** to read the guidance (see [[Permissions]]). Voice search also
needs **Microphone**.

## What you see

While Maps is guiding, the app reads its notification: the distance to the next turn, the street or
instruction and the arrow Maps drew. The arrow is recognised by comparing it with
the arrow drawings of the installed Maps, so the maneuver does not depend on the language Maps
speaks. Notifications from Maps that are not guidance, such as a saved parking spot or a trip alert,
are ignored.

On the carousel, the Navigation entry shows the maneuver arrow and the distance (see
[[Using The Cluster]]).

Select on the entry opens the **live page**, with the header "Nav":

- The first line is the distance as Maps writes it, for example "90 m". With no distance it is the
  instruction text.
- The second line is the street. Maps writes the street inside its instruction. With Maps in
  Spanish, the app takes the street from after words such as "hacia" and "por". In other languages
  the second line is the whole instruction, for example "Turn left onto Main Street".
- The arrow appears only when there is no second line. The frame carries one or the other, so with a
  street on the second line the arrow shows on the carousel entry instead.
- The left action is a cancel icon and the right action a retry icon.

The arrows the app can draw cover going straight, slight, normal and sharp turns to each side, U-turns,
forks, ramps, merging, roundabouts (by angle, for driving on either side) and arriving at the
destination on the left or the right. An arrow the app cannot match is drawn as straight ahead.

When guidance ends the page goes back to standby, and the Navigation entry opens the menu again.

## What you control

On the live page:

| Press | Effect |
|---|---|
| Select | Repeat the direction by voice: the distance, the maneuver and the street |
| Back | Back to the carousel. Maps keeps guiding |
| Menu | Back to the carousel |
| Previous / Next, volume | Volume up and down |
| Mute | Pause or mute, per **Mute action** |

The spoken maneuver uses these words: "continue straight", "bear left", "turn left", "turn sharp
left", "bear right", "turn right", "turn sharp right", "make a U-turn", "at the roundabout" and "you
have arrived". Forks and ramps are spoken as "bear left" or "bear right". Merging and unrecognised
maneuvers have no word: only the distance and the street are spoken.

## Starting a route by voice

With no guidance running, Select on the Navigation entry opens the **navigation menu**, which has one
row: **Voice Search**.

1. Select on **Voice Search**. A tone plays when the microphone opens and the cluster shows
   "Listening...". Say the destination.
2. The cluster shows what it heard, split over two lines, with a retry on the left and an accept on
   the right. With the voice on, it reads the destination back. **Advanced** adds "Destination:
   ... For accurate destinations include street and city. Press Select to navigate or Back to retry."
3. Select starts the route. The cluster shows "Starting route...". Back listens again.
4. When Maps starts guiding, the cluster switches to the live page by itself.

The app does not look the destination up. It hands what you said to Google Maps, which decides what
place you meant. Say the street and the city for anything that is not a well-known place.

The route is started as a driving route.

If nothing was heard the cluster shows "Nothing understood". Microphone problems show the same
messages as on [[Calls]]. Select tries again and Back leaves. If Google Maps is not installed the
cluster shows "No navigation app" and says "No map app available".

### If guidance does not start

The app waits for Maps to start guiding. After 15 seconds without it, the cluster shows one of two
messages and keeps waiting:

- **"Select on phone"**, and with the voice on "Could not resolve destination": Maps needs you to
  choose among several places or did not understand the destination. Select or Back leaves.
- **"Unlock your phone"**, and with the voice on "Unlock your phone to start the route": the phone
  was locked when the route was sent.

The locked phone is a real case. When Maps is not already running, a phone that is locked drops the
route. Unlocking does not bring it back on its own. To cover this, the app sends the route again
each time you unlock the phone, at most twice. Once Maps is guiding, the cluster switches to the live
page. If you press Back first, unlocking sends nothing. This has been checked on a phone; it has not
been checked on a bike yet.

## Known limits

- Only Google Maps is read. Guidance from any other app is not shown.
- Guidance must be running in Maps. The cluster shows what Maps puts in its notification, not a map or
  the route line.
- Maps needs to be running for a route to start. From a locked phone, a Maps that is not already
  running loses the route until you unlock. Keep Maps open, or unlock once.
- Voice search does not check the destination. A vague name can be resolved to the wrong place, or
  to none.
- Routes always start in driving mode.
- The street line depends on the language of Maps. Outside Spanish it holds the whole instruction, so
  it is cut short on the cluster (each line is about 30 characters).
- Distances are shown as Maps writes them. The unit is Maps' own.

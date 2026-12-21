# Navigation

OpenSAB displays turn-by-turn guidance from active navigation notifications in Google Maps, Organic Maps, and CoMaps. To start a new route by voice from the handlebar, OpenSAB sends the destination to Google Maps.

You need **Notification access** to display turns ([[Permissions]]), and **Microphone** for voice destination search.

## What you see

During active guidance, OpenSAB reads the distance, street or instruction text, and turn arrow from the navigation notification. It matches the arrow bitmap against the source app's icon set, so turn icons work regardless of the app language. Reminders and trip alerts are ignored.

On the root carousel, the Navigation entry shows the next turn arrow and distance ([[Using The Cluster]]).

Pressing Select opens the **live navigation page** (header "Nav"):

- **Line 1**: the distance as the navigation app formats it (for example, "90 m"), or the instruction text when no distance is present.
- **Line 2**: the street name or instruction. When Google Maps is set to Spanish, OpenSAB extracts the street name after prepositions such as "hacia" and "por". In other languages, line 2 shows the full instruction (for example, "Turn left onto Main Street").
- **Arrow**: shown on the live page only when line 2 is empty, because the cluster frame carries either a second text line or an arrow. When a street name fills line 2, the arrow still appears on the carousel entry.
- **Actions**: left shows a cancel icon and right shows a retry icon.

Depending on the navigation app, maneuver arrows cover straight ahead, slight/normal/sharp left and right turns, U-turns, forks, ramps, merges, roundabouts (by exit angle for both right- and left-hand traffic), and arriving on the left or right. If the turn arrow is missing or unrecognized, the distance stays visible. The carousel shows a generic active-navigation icon and the live page shows the distance without an arrow.

When guidance ends, the live page returns to standby and pressing Select on Navigation opens the menu again.

## What you control

On the live navigation page:

| Press | Effect |
|---|---|
| Select | Speak the next turn aloud (distance, maneuver, and street) |
| Back | Return to the root carousel (the navigation app keeps guiding) |
| Menu | Return to the root carousel |
| Previous / Next, volume | Volume up and down |
| Mute | Pause or mute (per **Mute action**) |

Spoken maneuvers use short phrases: "continue straight", "bear left", "turn left", "turn sharp left", "bear right", "turn right", "turn sharp right", "make a U-turn", "at the roundabout", and "you have arrived". Forks and ramps are spoken as "bear left" or "bear right". Merges and unrecognized arrows omit the maneuver word and read only the distance and street.

## Starting a route by voice

When no route is active, pressing Select on Navigation opens the **navigation menu** with one entry: **Voice Search**.

1. Select **Voice Search**. A tone plays when the microphone opens and the cluster shows "Listening...". Say your destination.
2. The cluster shows the recognized text across two lines, with retry on the left and accept on the right. With voice enabled, OpenSAB reads it back. (**Advanced** adds "Destination: ... For accurate destinations include street and city. Press Select to navigate or Back to retry.")
3. Press Select to launch the route ("Starting route..."), or Back to dictate again.
4. Once Google Maps begins guiding, the cluster automatically switches to the live navigation page.

OpenSAB passes your spoken text straight to Google Maps without doing its own address lookup. Include both the street and city for places that are not widely known landmarks. Routes always start in driving mode.

If nothing was recognized, the cluster shows "Nothing understood". Microphone errors use the same messages listed on [[Calls]]. Press Select to try again, or Back to exit. If Google Maps is not installed, the cluster shows "No navigation app" and speaks "No map app available".

### If guidance does not start

If Google Maps does not begin guiding within 15 seconds, the cluster displays one of two prompts while continuing to wait:

- **"Select on phone"** (spoken: "Could not resolve destination"): Maps found multiple matches or could not locate the address and needs you to pick on screen. Press Select or Back to leave.
- **"Unlock your phone"** (spoken: "Unlock your phone to start the route"): the phone was locked when the route was sent.

When Google Maps is not already running in memory, Android drops navigation intents sent while the phone is locked, and unlocking alone does not resume them. To handle this, OpenSAB automatically re-sends the route when you unlock the phone (up to two times). Once Maps starts guiding, the cluster switches to the live page; if you press Back first, unlocking cancels the retry. This retry flow has been verified on a phone and is awaiting full on-bike testing.

## Known limits

- Starting a route by destination uses Google Maps. To use Organic Maps or CoMaps, start guidance in that app.
- Active turn-by-turn guidance must be running in Maps; the cluster displays notification instructions rather than a graphical map.
- If the phone is locked and Google Maps is closed, starting a route by voice requires unlocking once (or leaving Maps open before riding).
- Because OpenSAB does not validate destinations itself, vague voice queries can resolve to the wrong place or ask you to choose on the phone.
- Routes always launch in driving mode.
- Outside Spanish, line 2 holds the full Maps instruction and may be truncated to fit the cluster's ~30-character line limit.
- Distance units match the active navigation app.

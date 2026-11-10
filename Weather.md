# Weather

The cluster shows the current temperature and conditions for where you are, and the weather page
reads out the next few hours. The reading is kept up to date while you ride.

The app needs the **Approximate location** permission and the phone's location switch turned on
(see [[Permissions]]). Without them the weather entry stays empty.

## What you see

On the root carousel, the Weather entry shows an icon for the conditions and the temperature with its
unit, for example "18" followed by the unit symbol. With no reading yet it shows a "no weather" icon
and no text. See [[Using The Cluster]].

Select on that entry opens the **weather page**. The entry is always open, so you can ask for a fresh
reading even when none has arrived yet.

- Header "Weather".
- First line: the temperature with its unit, then the conditions in words: Clear, Mainly clear,
  Partly cloudy, Overcast, Fog, Rime fog, Drizzle, Freezing drizzle, Rain, Freezing rain, Snow, Snow
  grains, Rain showers, Snow showers, Thunderstorm, Thunderstorm with hail or Unknown.
- Second line: the name of the place. When the phone cannot give a place name, a forecast icon takes
  the second line's place.
- With no reading at all the page says "No Data".
- The left action is a cancel icon and the right action a retry icon.

Choose Celsius or Fahrenheit with **Temperature Unit** in [[Settings]]. Changing it fetches a new
reading at once.

## What you hear

This page is mostly for listening. With the voice on (**Standard** or **Advanced**, see
[[Voice And Sounds]]), entering it says:

1. "The weather in" and the place, when there is one.
2. "Now", the conditions and the temperature, for example "Now, partly cloudy, 18 degrees".
3. Up to three lines for later, three hours apart: "In 3 hours, rain, 15 degrees", then 6 and 9
   hours. Near the end of the data there can be fewer than three.

The hours are counted from the moment you hear the line, and lines about times that have already
passed are left out. The conditions are said in a simplified vocabulary: sunny, clear, cloudy, partly
cloudy, rain, storm, snow, fog. **Advanced** adds a hint after the first phrase.

## What you control

| Press | Effect |
|---|---|
| Select | Say the forecast again, and ask for a fresh reading |
| Back | Back to the carousel. This also stops the voice |
| Menu | Back to the carousel |
| Previous / Next, volume | Volume up and down |
| Mute | Pause or mute, per **Mute action** |

Select speaks what the app already has straight away. The fresh reading arrives in the background
and, when it does, the page redraws. A fresh reading is not requested again within a minute of the
last attempt.

## When it updates

- **At the start of a session.** The last reading saved on the phone is shown at once, if it is less
  than two hours old, while the app looks for a new one.
- **Every 15 minutes** after that.
- **When you have moved.** The app skips a check when you are less than 5 km from where the last
  reading was taken and the last reading is less than 45 minutes old. The online request is skipped
  while you are parked.
- **After a failed attempt**, it tries again in a minute instead of waiting 15.
- **When you press Select** on the weather page, at most once a minute.
- **When you change the temperature unit.**

Updates in the background are silent. They do not speak and do not interrupt the music. A failed
update never blanks the page: the last reading stays.

If the phone has no location fix, the app uses the place of the last reading and keeps looking for a
real one every minute.

## Where the data comes from

Weather comes from the Open-Meteo online service. It is the only online request the app makes
itself. The request carries your position rounded to two decimals, about a kilometre, and the
temperature unit. The place name comes from the phone's own place lookup, and it may be missing.

## Known limits

- It needs a location. With **Approximate location** denied, or the phone's location switch off, the
  weather entry stays empty.
- The app has only approximate location. On some phones the system has no recent fix for the app
  and the first reading of a session waits for the retry a minute later. When that happens, the
  place and temperature shown at first come from the last reading, not from where you are now. This
  was reproduced before a fix and has not yet been confirmed on a bike since.
- The place name is best effort and can be missing.
- The forecast is spoken. The cluster shows only the current reading, not the next hours.
- With no internet there is no update. The last reading stays.

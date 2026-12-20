# Weather

OpenSAB displays the current temperature and weather conditions on the cluster and reads out a short forecast for the next few hours, updating automatically as you ride.

Weather requires the **Approximate location** permission and Android's Location switch turned on ([[Permissions]]). Without them, the Weather entry stays empty.

## What you see

On the root carousel, the Weather entry displays a condition icon and the current temperature with its unit symbol. If no forecast has been fetched yet, it shows a "no weather" icon with no text ([[Using The Cluster]]).

Pressing Select opens the **weather page**, even when no data is loaded yet, so you can trigger a refresh at any time:

- **Header**: "Weather".
- **Line 1**: temperature and unit followed by the condition label (Clear, Mainly clear, Partly cloudy, Overcast, Fog, Rime fog, Drizzle, Freezing drizzle, Rain, Freezing rain, Snow, Snow grains, Rain showers, Snow showers, Thunderstorm, Thunderstorm with hail, or Unknown).
- **Line 2**: place name. If the phone cannot resolve a town or city name, a condition icon appears in its place.
- **No data**: displays "No Data" if no reading is available.
- **Actions**: left shows a cancel icon and right shows a retry icon.

You can switch between Celsius and Fahrenheit under **Navigation & weather** in [[Settings]]. Changing the unit triggers a fresh lookup right away.

## What you hear

With voice prompts set to **Standard** or **Advanced** ([[Voice And Sounds]]), opening the weather page reads out:

1. "The weather in [place]" (when a place name is available).
2. Current conditions: for example, "Now, partly cloudy, 18 degrees".
3. Up to three upcoming intervals spaced three hours apart: "In 3 hours, rain, 15 degrees", followed by 6 hours and 9 hours (fewer if near the end of the forecast window).

Intervals are counted from the moment you open the page, skipping past hours. Spoken conditions use simple words: sunny, clear, cloudy, partly cloudy, rain, storm, snow, and fog. **Advanced** mode appends a short button hint after the first phrase.

## What you control

| Press | Effect |
|---|---|
| Select | Repeat the spoken forecast and request a fresh reading |
| Back | Return to the root carousel and stop speaking |
| Menu | Return to the root carousel |
| Previous / Next, volume | Volume up and down |
| Mute | Pause or mute (per **Mute action**) |

Pressing Select speaks the current cached forecast immediately while requesting an update in the background. When the new reading arrives, the page refreshes. Manual refreshes are rate-limited to once per minute.

## When it updates

OpenSAB refreshes weather automatically under these rules:

- **Session start**: if a saved forecast is less than two hours old, it appears immediately while a fresh one is fetched.
- **Periodic checks**: every 15 minutes by default (adjustable from 5 to 60 minutes under **Weather Check Interval** in [[Settings]]).
- **Distance and age gate**: if you have moved less than 5 km since the last reading and it is under 45 minutes old, the network request is skipped so parked bikes do not poll unnecessarily.
- **After an error**: retries after 1 minute instead of waiting for the full interval.
- **Manual refresh**: pressing Select on the weather page (at most once per minute).
- **Unit change**: switching between Celsius and Fahrenheit.

Background refreshes are silent and never interrupt music. If a refresh fails, the last valid forecast stays on screen. If Android temporarily has no location fix, OpenSAB falls back to the last known coordinates and keeps checking for a new fix every minute.

## Where the data comes from

Forecasts come from [Open-Meteo](https://open-meteo.com) over HTTPS. Each request sends only your coordinates rounded to two decimal places (roughly 1 km precision) and your chosen temperature unit. Place names are resolved locally through Android's geocoder and may be omitted when offline.

## Known limits

- Requires **Approximate location**, Android's Location switch turned on, and an internet connection for updates.
- Because weather only requests approximate location, some phones do not have a fresh fix ready the instant a session begins. In that case, the initial reading comes from the last saved forecast until the 1-minute retry succeeds (a fix is in place and awaiting on-bike verification).
- Place names are best-effort and may be blank.
- The cluster only displays current conditions; the 3-, 6-, and 9-hour outlook is spoken by voice.
- Without internet access, the last saved reading remains visible until a connection returns.

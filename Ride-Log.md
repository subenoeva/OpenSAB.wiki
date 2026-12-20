# Ride Log

While your phone is connected to the bike, OpenSAB records your ride locally: GPS route, speed, altitude, estimated lean angle, stops, and key events along the way. Everything is stored on your phone and stays there unless you choose to export or share it.

Recording is enabled by default. You can turn it off under **Settings › Ride log › Record rides**, or toggle it directly from the ride chip on the **Bike** tab while connected.

## Location permission

Ride recording requires **Precise location** ([[Permissions]]). Approximate location works for weather, but it cannot trace a road accurately. If precise location is missing, everything else in OpenSAB keeps working normally and the app lets you know:

- The **Rides** tab displays a "Rides are not being recorded" card with a button to grant permission.
- The ride chip on the Bike tab shows the same prompt.
- Users upgrading from an older version without the ride log are prompted once on launch.

Tapping the button opens Android's location dialog so you can upgrade from approximate to precise. If Android stops showing the dialog after earlier denials, the button opens OpenSAB's system settings page instead: go to **Permissions › Location** and enable **Use precise location**.

## What gets recorded

- **Route**: GPS fixes from the phone, with obvious outliers and poor-accuracy jumps filtered out.
- **Telemetry**: speed, altitude (barometer-corrected on phones that have a pressure sensor), and estimated lean angle.
- **Stops**: where you stopped and how long each stop lasted.
- **Ride events**: phone calls, navigation starts and arrivals, tracks played, incoming messages, and weather updates shown on the cluster.

Recording starts when the bike connects and saves automatically when it disconnects. Short stops like refuelling or grabbing a coffee merge back into the same ride based on the gap you set under **Join sessions into one ride** in **Ride log** settings (up to 60 minutes, or disabled). If the phone battery gets critically low, OpenSAB closes and saves the ride so you do not lose it.

To reduce battery drain, GPS polling slows down when you are stopped, when the screen is off, or when battery is low. **GPS rate** in **Ride log** settings lets you pick between **Precise** (every second), **Balanced** (every second while moving, slower when stopped), and **Saver** (every 3 seconds or 10 metres).

## Exploring the Rides tab

- **Ride list**: grouped by month with distance, duration, and a route thumbnail. Search by title or notes, filter by bike, date range, or favourites, and multi-select rides to export or delete.
- **Ride detail**: interactive map coloured by speed, altitude, or estimated lean; synced telemetry charts that move a cursor along the map; stop markers and events; per-kilometre (or per-mile) splits; plus options to rename the ride, write notes, favourite it, merge it with the previous ride, or split a section out.
- **3D ride replay**: tap the replay button on a ride map to fly the camera along your route in 3D with a live telemetry readout showing speed, altitude, and distance as you go. You can pause, resume, or stop at any time.
- **Shareable ride card**: from a ride's share sheet, create a local PNG postcard with your route trace, key stats, and elevation profile, with the option to place one of your own photos behind it. The postcard automatically respects your privacy trim and private zones.
- **Optional AI ride notes**: if you enable on-device AI ([[Local AI]]), OpenSAB can write a title and short ride summary for you, either automatically when a ride ends or on demand via **Generate summary**. It runs locally on your phone using summary stats (distance, elevation, speed, stops, weather) and never uses GPS coordinates.
- **Statistics**: lifetime totals, personal records (longest ride, most climb, fastest, most lean, curviest), weekly/monthly/yearly distance charts, per-bike totals, and an all-rides overview map.

When a ride finishes, a notification shows the distance and time; tapping it opens the ride directly (you can disable this in **Ride log** settings).

## Privacy and exporting

You can export any ride as **GPX** (compatible with most route and mapping apps), **GeoJSON**, or **CSV**, or export your entire ride log as a **ZIP** file.

Two privacy controls protect sensitive locations such as your home or workplace before anything is exported or rendered onto a ride card:

- **Trim start and end**: removes a chosen distance from the beginning and end of every exported ride.
- **Private zones**: circles around specific coordinates whose GPS points are stripped from every export across all rides. You can manage zones under **Ride log** settings, or toggle a private zone for a ride's start or end right from the ride's share sheet or menu.

Deleted rides cannot be recovered. **Delete the whole ride log** asks you to type `DELETE` to confirm.

## Maps and network usage

When you open a ride map, OpenSAB renders it using MapLibre Native with two selectable layers:

- **Street map**: powered by [OpenFreeMap](https://openfreemap.org) (OpenStreetMap data), paired with 3D terrain hillshade relief (from AWS Open Data / Mapzen Terrain Tiles) and 3D extruded buildings when zoomed in.
- **Satellite view**: toggle between streets and satellite imagery directly on the map. Globally, satellite view uses the keyless [EOxCloudless](https://cloudless.eox.at) Sentinel-2 mosaic; for rides completely inside Spain, OpenSAB automatically switches to high-resolution [IGN PNOA](https://pnoa.ign.es) orthoimagery (with EOxCloudless underneath if you zoom out past Spain).

Map attributions appear behind the map info button and in full under **Settings › About OpenSAB › Licences and credits**.

Map tiles, elevation data, and satellite imagery are downloaded only when you open a map, and only for the region on screen. Your recorded route itself is never uploaded, and nothing is fetched while recording or in the background. Requests send a generic `OpenSAB/<version>` user agent with no personal identifiers. Areas you have already viewed are cached on the phone so they reload offline.

If you have no internet connection and no cached tiles, or if you switch off **Show streets on ride maps** in **Ride log** settings, OpenSAB draws your route on a clean plain background and makes zero map network requests.

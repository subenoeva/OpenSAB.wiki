# Ride Log

While the bike is connected, OpenSAB records the ride on your phone: where you went, how fast, how
high, where you stopped and what happened on the way. It needs nothing else: no account, no server,
no cloud. The rides stay on the phone until you export them or delete them.

The ride log is **on** when you install the app. To turn it off, open the **Settings** tab, then
**Ride log**, and switch off **Record rides**. You can also switch it off from the ride chip on the
bike screen while you ride.

It needs the **Precise location** permission (see [[Permissions]]). Approximate location, which is
enough for the weather, cannot draw a route. Without precise location nothing is recorded and
everything else keeps working, and the app says so:

- the **Rides** tab shows a card, "Rides are not being recorded", with a button to allow it;
- the ride chip on the bike screen says it needs precise location, with the same button;
- if you updated from a version without the ride log, the app asks once when it opens.

The button shows Android's dialog, which asks you to switch from approximate to precise if you had
allowed approximate. If Android no longer shows the dialog because you denied it before, the button
opens OpenSAB's page in Android settings instead: open **Permissions**, then **Location**, and turn
on **Use precise location**.

## What is recorded

- The route, from the phone's GPS. Fixes that are clearly wrong (a jump across town, a poor reading)
  are dropped.
- Speed, altitude (corrected with the phone's barometer when it has one) and an estimated lean angle.
- Stops, and when each one started and ended.
- What happened on the way: calls, navigation starts and arrivals, songs, messages received and the
  weather readings the cluster showed.

Recording follows the session: it starts when the bike connects and the ride is saved when it
disconnects. A short stop (refuelling, a coffee) joins the next part to the same ride; you choose how
long a stop can be in **Ride log** settings. When the battery is almost empty the ride is closed and
saved rather than lost.

To save battery the GPS asks for fewer fixes while you are stopped, while the screen is off or when
the battery runs low. **Ride log** settings let you trade precision for battery.

## The Rides tab

- **The list:** your rides by month, with distance, time and a small map of each one. Search by
  title or notes, filter by bike, dates or favourites, select several to export or delete.
- **A ride:** the map, coloured by speed, altitude or lean; charts that move a cursor on the map;
  stops and events; rename it, add notes, mark it as a favourite, join it with the previous ride or
  split a part off.
- **Statistics:** totals and records, distance per week, month or year, kilometres per bike, and all
  your rides on one map.

A notification tells you when a ride has been saved; tapping it opens the ride.

## Privacy and export

Export a ride as **GPX** (for most map and route apps), **GeoJSON** or **CSV**, or the whole log as a
ZIP. Before exporting you can hide the first and last metres of every ride, and add **private
zones**: circles around places such as home whose points never leave the phone. Both live in **Ride
log** settings; a ride's menu adds its start or end as a private zone.

Deleting is deleting: there is no bin. **Delete all rides** asks you to type a word first.

## Maps

A ride's map shows the streets under the route, with nothing to install or set up. The street map
comes from [OpenFreeMap](https://openfreemap.org), a free map service built on OpenStreetMap data,
and its credit stays visible in a corner of the map.

Besides the weather, the map tiles are the only thing that goes to the internet, and only when you
open a ride's map, for the area on screen: never the route itself, never in the background and never
while recording. The requests carry a
generic `OpenSAB/<version>` user agent and nothing that identifies you. Areas you have already seen
are kept on the phone, so they show again without a connection.

When there is no connection and nothing was kept, or if you switch off **Show streets on ride maps**
in **Ride log** settings, the route is drawn on its own over a plain background. Nothing is fetched
with the switch off.

# FAQ

## Do I need an account?

No. The app has no login, no server and no Google account requirement. It needs no root either.
See [[Installing]].

## Does it work without mobile data?

The connection between phone and bike is Bluetooth and does not use the internet. The app itself
uses the internet for two things: the weather forecast ([[Weather]]) and the map tiles of a ride's
map, fetched only when you open it ([[Ride Log]]). Other things depend on the
apps involved: Google Maps needs its own data or downloaded maps to guide, and on many phones
Android's speech recogniser needs a connection for voice input ([[Voice And Sounds]]).

## Is my bike compatible?

You need a Honda with a BTU (Bluetooth Telematics Unit). Only one bike has been tested, a CB650R.
Others may work, and nobody has confirmed it yet. See [[Compatible Bikes]], and
[[Contributing Traces]] if you try one.

## Is it official? Is it from Honda?

No. OpenSAB is free software under the GPL-3.0-or-later. It is not affiliated with, endorsed by or
supported by Honda Motor Co., Ltd.

## Will it use a lot of battery?

It keeps a Bluetooth link open and runs a background service while connected, and by default the
phone screen stays on while you ride (**Keep Screen On While Riding** in [[Settings]]). No
measurements have been made, so there is no figure to give. If your phone has a battery saver, allow
**Unrestricted battery** for the app or it may stop the connection ([[Permissions]]).

## Can I use another navigation app?

Not today. Only Google Maps is read, and only while it is guiding. Waze, Calimoto and others do not
show on the cluster. See [[Navigation]].

## Which music apps work?

Any player that publishes Android media controls, which is nearly every music app. Tidal and Spotify
have been tried. Spotify does not let other apps browse its library, so **Play on start-up** is not
available for it. See [[Music]].

## Why does it ask for notification access?

The app learns what is playing, who is calling, which message arrived and which turn Google Maps
shows by reading those apps' notifications. Without it the cluster stays blank. The app has no
server of its own and uses the internet only for the weather and for the map tiles of a ride's map,
when you open it. Every permission the app can ask for,
and what stops working without it, is listed in [[Permissions]]. None of them is needed to open the
app.

## Do I have to keep the app open?

Once the bike is paired, the app connects in the background when you turn the key, if
**Auto-Connect to Motorcycle** is on. For that to be reliable, allow **Unrestricted battery**. See
[[Pairing Your Bike]].

## The cluster shows its own screens. What now?

Press **Take the screen** on the dashboard. If that does not help, see [[Troubleshooting]].

## Something does not work. Where do I look?

[[Troubleshooting]] lists the common symptoms and explains how to get a log from the app to attach
to a bug report.

## How can I help?

Try the app on your bike and report what you see. A log from a bike nobody has tested is the most
useful thing you can send ([[Contributing Traces]]). To change the code, start with [[Contributing]]
and [[Building And Testing]].

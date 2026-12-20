# FAQ

## Does it work alongside the factory companion app?

OpenSAB is a standalone replacement. You should not let both apps auto-connect at the same time, because Bluetooth Low Energy only allows one active GATT connection to the bike. If the factory companion app grabs the link in the background, OpenSAB cannot connect (or gets kicked off). Uninstall it or turn off its background auto-connect, and forget the bike in Android Bluetooth settings before pairing with OpenSAB. See [[Pairing Your Bike]].

## Will there be an iOS version?

Not from the current maintainer, who does not have a Mac or an iPhone to build and test on. Contributors who want to build an iOS client are very welcome. The entire Bluetooth protocol, handshake, frame format, and handlebar input spec are documented in this wiki starting at [[Protocol Overview]], with byte-level test vectors you can validate against directly.

## Can OpenSAB disable E-Clutch or change bike/ECU settings?

No. Honda's Bluetooth unit only handles instrument cluster projection and left-hand switch inputs. It has no access to the ECU, E-Clutch, riding modes, traction control, or any bike configuration settings, so no phone app can change them over Bluetooth.

## Does it work outside Europe (miles / °F)?

Yes, as long as your bike actually has the Bluetooth module installed (some models, like certain US-market 650s, shipped without the BTU; see [[Compatible Bikes]]). Temperature defaults to `°F` on US-locale phones and `°C` everywhere else, and both temperature and [[Ride Log]] distance units (`km` / `miles`) can be changed in [[Settings]]. Turn-by-turn navigation distances are read straight from Google Maps notifications, so they match whatever units Google Maps uses.

## Do I need an account?

No. OpenSAB runs locally on your phone with no login, Google account, or root access required. See [[Installing]].

## Does it work without mobile data?

The phone-to-bike connection is local Bluetooth and needs no internet. OpenSAB itself only goes online for weather forecasts ([[Weather]]), ride map tiles when you open a saved ride ([[Ride Log]]), the optional local AI model download ([[Local AI]]), garage webhooks if you configure them ([[Garage Door]]), and optional GitHub Releases update checks.

Other apps have their own data needs: Google Maps needs mobile data or offline maps to navigate, and Android's speech recognizer often needs an internet connection for voice input ([[Voice And Sounds]]).

## Is my bike compatible?

You need a Honda motorcycle fitted with a BTU (Bluetooth Telematics Unit). So far only the 2024 CB650R has been tested end to end; other BTU-equipped Hondas may work, and reports from riders on other models are very welcome. See [[Compatible Bikes]] and [[Contributing Traces]].

## Is it official? Is it from Honda?

No. OpenSAB is free software licensed under GPL-3.0-or-later and has no affiliation with Honda Motor Co., Ltd.

## Will it use a lot of battery?

OpenSAB keeps a Bluetooth link and a foreground service running while you ride, and **Keep Screen On While Riding** is enabled by default in [[Settings]] (you can turn that off if your phone stays in a pocket). We have not run formal battery benchmarks yet. Whatever you choose, set OpenSAB to **Unrestricted battery** in Android settings so the OS does not kill the connection mid-ride ([[Permissions]]).

## Can I use another navigation app?

Not yet. Right now OpenSAB only parses active turn-by-turn notifications from Google Maps. Waze, Calimoto, and other navigation apps do not appear on the cluster. See [[Navigation]].

## Which music apps work?

Any player that publishes standard Android media session controls, which covers almost every music and podcast app. Tidal and Spotify have been tested. Spotify restricts external apps from browsing its library, so **Play on start-up** is unavailable for Spotify. See [[Music]].

## Why does it ask for notification access?

OpenSAB reads notifications from your music player, phone dialer, messaging apps, and Google Maps so it can show what is playing, who is calling, incoming messages, and upcoming turns on the cluster. Without notification access, those cluster screens stay empty. Every permission and what stops working without it is listed in [[Permissions]].

## Do I have to keep the app open?

No. Once paired, OpenSAB connects in the background when you turn the ignition on, provided **Auto-Connect to Motorcycle** is enabled and battery optimization is set to **Unrestricted**. See [[Pairing Your Bike]].

## The cluster shows its own screens instead of OpenSAB. What now?

Tap **Take the screen** on the dashboard. If the cluster still ignores projection frames, check [[Troubleshooting]].

## Something is broken. Where do I look?

Start with [[Troubleshooting]], which covers common symptoms and shows how to export a session log directly from the app to attach to a bug report.

## How can I help?

Try OpenSAB on your bike and tell us what happened. A session log from any Honda model other than the CB650R is the single most helpful thing you can send ([[Contributing Traces]]). If you want to contribute code, start with [[Contributing]] and [[Building And Testing]].

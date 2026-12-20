# Contributing Traces

OpenSAB has been field-tested on a Honda CB650R. If you ride another Honda equipped with a Bluetooth Telematics Unit (BTU), sharing a session log from a single connection is the fastest way to help expand support. A trace shows how far the handshake got, which identity values your bike reported, and whether any frame was rejected, without requiring you to write any code.

## What to include in a report

1. **A session log.** Session logging is **enabled by default in release builds as well as debug builds**, so you do not need to install a debug APK just to capture a log. Connect to your bike, cycle through a few screens (music, menu, a test notification or call if convenient), press a few handlebar buttons, then export the session from **Settings › Advanced › Sessions** (see [[Troubleshooting]] for step-by-step instructions). If you are investigating wrong colours, missing icons or malformed screens, turn on **Verbose Protocol Logging** in [[Settings]] beforehand so the journal records the raw frames.
2. **Bike details.** Exact Honda model and model year.
3. **App identity and profile.** The Bluetooth name shown during scanning, the cluster type you selected (colour TFT vs. monochrome), and any firmware version displayed by the app.
4. **Phone details.** Phone model and Android version.
5. **What actually happened on the dash.** Did the cluster switch into `SAB_MODE`? Was any text clipped, or did any icon or colour look wrong? Did the handlebar switches match what the screen showed? Confirming that everything worked cleanly is just as helpful as reporting a bug.

Open a new issue on the project tracker with those details and attach the exported log. Logs that end in a connection error or rejected frame are just as useful as working ones.

## Optional: deeper probing with the Cluster Hardware Lab

If you are a developer or comfortable sideloading a debug APK on an untested Honda model, you can install the debug build (`com.opensab.debug`, which installs side by side with the release app) and run the **Cluster Hardware Lab** in your garage with the bike stationary and the engine off.

The lab captures a passive GATT service inventory (`gatt_inventory.json`) alongside scripted display probes and their cluster receipts (`summary.json` and `probes.jsonl`), while keeping firmware-update commands (`0x0B`) hard-blocked. Attaching that summary archive gives us a complete picture of your cluster's capabilities in one run. See [[Building And Testing]] for how the lab is built and isolated.

## Scrub personal data before posting

Session logs can contain contact names, phone numbers and the text of messages or notifications that appeared on the cluster.

- Unzip and inspect the log before uploading it, and redact or replace any personal text with placeholders.
- Shorten your bike's Bluetooth MAC address to the first three octets (for example `AA:BB:CC:xx:xx:xx`) unless a maintainer asks for the full address.
- Avoid uploading a log captured while a private call or message was on screen unless you have stripped those lines out.
- If you prefer not to attach a log to a public issue, say so in the issue and offer to share it privately. Even a written report without a log is useful.

Anything attached to a public GitHub issue is publicly indexed, so treat every uploaded file accordingly.

## What happens with your trace

We compare your log against the documented protocol behaviour. When a bike behaves differently (a new identity value, a different display layout, or a frame rejection), we update both the protocol wiki pages and the app in the same change using your trace as the reference. See [[Compatible Bikes]] for currently known models, and [[Vehicle Identity]] or [[Receipts And Errors]] if you want to read the log lines yourself.

# Crash Detection

OpenSAB has a local crash detection (eCall) feature that watches your phone's accelerometer while you are connected to the bike. If it detects a heavy impact followed by stillness, it puts a countdown on the motorcycle cluster and sends an emergency SMS with your GPS location if you do not cancel it.

> **Known issue in v1.1.1 and earlier: the SOS may not be sent if the bike disconnects.** If the Bluetooth link drops after a crash, for example because the bike loses power or the phone is thrown clear, the countdown stops without warning and no SMS goes out. A fix is in progress. Until it is released, do not rely on this feature to call for help.
>
> Also check that the **SMS** permission is granted. The app does not warn you if it is missing, and without it the SOS cannot be sent. While the bike shows its own screens instead of OpenSAB, the countdown is not visible there and the handlebar buttons do not cancel it: use the phone.

It is **off by default**. Even when switched on, it only runs while a Bluetooth session with the bike is active, and only if you have entered an emergency phone number.

## How detection works

Detection uses a two-stage check to avoid false alarms from rough roads:

1. **Impact spike.** The accelerometer crosses the G-force threshold you picked: **Low (6G)**, **Normal (4.5G, default)**, or **High (3.5G)**.
2. **Post-impact stillness.** OpenSAB waits 1.5 seconds for tumbling to settle, then checks that the phone stays nearly still (within 0.35G of normal gravity) up to 5 seconds after the impact.

If you hit a deep pothole and keep riding, or drop your phone at a stop and pick it right up, the continued movement resets the detector and no alert fires.

## Countdown and cancellation

When a crash is detected, OpenSAB takes over the cluster with a red **SOS** screen showing `Crash? Cancel` and the remaining seconds, and plays periodic warning tones in your helmet (at the start, every 5 seconds, and on the last 3 seconds).

You can choose the countdown length in **Settings › Crash detection (eCall)**: **15s**, **30s** (default), **45s**, or **60s**.

- **From the handlebar:** pressing **any** button on the handlebar switch cancels the countdown immediately. You do not need to find a specific direction while wearing gloves.
- **From the phone:** open **Settings › Crash detection (eCall)** and tap **Cancel emergency SOS**.

If the countdown reaches zero without being cancelled, OpenSAB looks up your last known GPS position (waiting up to 3 seconds) and sends an SMS to your emergency contact:

```text
SOS OpenSAB: possible motorcycle crash detected (CB650R). Location: https://www.openstreetmap.org/?mlat=40.41678&mlon=-3.70379
```

If no GPS fix is available in time, it still sends the SMS and notes that GPS location was unavailable.

## Setup and permissions

1. Open **Settings › Crash detection (eCall)**.
2. Enter a contact name and **Emergency phone number (SMS)**.
3. Pick an **Impact sensitivity** and **Cancellation countdown**.
4. Switch **Detect motorcycle crashes** on.

Two Android permissions are needed for the full flow (see [[Permissions]]):

- **SMS (`SEND_SMS`)** so OpenSAB can dispatch the emergency text automatically.
- **Precise location (`ACCESS_FINE_LOCATION`)** so the SMS includes an OpenStreetMap link with your coordinates.

## Safe test mode

Before relying on crash detection on the road, test it in your garage. Under **Settings › Crash detection (eCall) › Safe test**, tap **Simulate alert (no SMS)**.

Simulation runs the real countdown, plays the helmet tones, and shows the red SOS screen on the cluster if the bike is connected, without sending any text message. Practice cancelling it from the handlebar switch with gloves on so you know what it looks and sounds like. If a real impact happens while a simulation is running, the real alert overrides the simulation.

## Honest limitations

A phone in a jacket pocket or handlebar mount is not a certified automotive eCall unit. Hard vibration from a rigid bar mount, dropping the phone onto asphalt with the ignition on, or a low-speed lowside that stays under the G-force threshold can produce false alarms or missed crashes. Sending the SMS also depends on cellular coverage, your SIM plan, and the phone surviving the crash intact. Treat this as a useful backup rather than a guarantee.

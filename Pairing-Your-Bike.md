# Pairing Your Bike

You only need to pair each bike once. After that, OpenSAB reconnects in the background when you turn the key (see Reconnecting automatically below).

## Before you start

- Install OpenSAB and grant the Bluetooth permission ([[Installing]], [[Permissions]]).
- If you previously used Honda's official app with this bike, uninstall it and forget the bike in Android's Bluetooth settings (look for a device named `HONDA BTU...`). Honda's official app can keep trying to connect in the background, and a leftover Android pairing causes OpenSAB's pairing to fail. Do this once before pairing with OpenSAB; after OpenSAB has paired, leave the bike in Android's Bluetooth list (see [[Troubleshooting]]).
- Turn Bluetooth on.
- Turn the bike's ignition on and keep the phone nearby so the BTU is powered.
- Watch your phone for an Android Bluetooth pairing prompt. On the CB650R, pairing does not ask for a PIN.

On a CB650R you do not need to put the bike into any special mode. OpenSAB scans for the BTU's Bluetooth service, and the bike appears as `HONDA BTU` followed by a short code. Other Honda models may require a pairing step on the instrument cluster itself. If your bike does not show up, check the troubleshooting section at the bottom of this page.

## Pairing step by step

1. Open OpenSAB. The scan screen is titled "Motorcycle Discovery".

   ![The scan screen before scanning](images/scan-screen.png)

2. Tap **Scan for Motorcycles**. The button switches to **Stop Scanning** and the list shows "Searching for Honda BTU clusters...". Discovered bikes appear under **Nearby Devices**.
3. Tap your bike. The first time you connect to it, OpenSAB asks **"Does your cluster show colours?"**. Pick **Yes, colour** or **No, it has segments**. You can change this later in [[Settings]] (see [[Compatible Bikes]]).
4. The card shows "Pairing with your motorcycle...". Accept the Android pairing dialog if it pops up, or tap the cancel button on the card to stop.
5. OpenSAB then runs through the connection sequence. The dashboard shows each step as it happens: negotiating packet size, establishing the secure session, reading the motorcycle identity, opening the notification channels, assigning the handlebar controls, and starting the system adapters. [[Session Lifecycle]] explains what each step does.
6. Once connected, the dashboard shows "Series: ... • SAB connected" and the bike appears under **Saved Motorcycles**.

Scan results with a live bike and a connected dashboard are omitted here because their details vary by model.

## What the cluster shows when SAB mode starts

When the bike powers up, the instrument cluster starts on its own screens and ignores anything the phone sends. As the final step of connecting, OpenSAB asks the cluster to hand over the display. The cluster sends a separate notification once it switches over (see [[SAB Mode]]).

After the switch, the cluster displays the app's main menu, showing whichever entries are enabled under **Cluster menu** in [[Settings]]. Use the handlebar switch to scroll and select ([[Using The Cluster]]).

If the cluster stays on its own screens, either the handover did not go through or you switched back on the bike. In that case the dashboard displays "The cluster owns the screen" with a **Take the screen** button so you can request it again. OpenSAB cannot hand the screen back to the bike; returning to the native display is always done from the bike's controls.

## Reconnecting automatically

Once a bike is paired, you do not need to open the scan screen again. When you turn on the ignition, Android detects the Bluetooth link to the BTU and OpenSAB connects in the background as long as:

- **Auto-Connect to Motorcycle** is enabled in [[Settings]] (on by default);
- the bike is saved in OpenSAB;
- the Bluetooth device name contains `HONDA BTU`.

When the link drops, such as when you turn off the ignition, **Auto-Disconnect on Shutdown** (also on by default) stops the background connection service.

For reliable auto-connect, grant **Unrestricted battery** in [[Permissions]]. If Android puts the app to sleep in the background, it will miss the connection when you turn the key.

## If pairing fails

If something goes wrong, the scan screen displays one of these messages:

| Message | What to try |
|---|---|
| Could not pair with the motorcycle. Check that it is on and in pairing mode. | Make sure the ignition is on and the phone is close. If the message includes a specific reason, forget the bike in Android's Bluetooth settings and try again. |
| The motorcycle never finished pairing. Accept the pairing request on the phone, and check the cluster is on. | Watch for the Android pairing prompt and accept it while the cluster is awake. |
| Could not reach the motorcycle. Check that it is on and within range. | Move closer to the bike with the ignition on. |
| Connection failed. Try again. | Try once more. If it keeps failing, check [[Troubleshooting]]. |
| Bluetooth permission missing | Grant Bluetooth access from the banner or in [[Permissions]]. |

If the bike never appears in the scan, confirm the ignition is on, the phone is nearby, Bluetooth and the Bluetooth permission are enabled, and the BTU is not already connected to another phone. Then scan again.

For other connection issues, see [[Troubleshooting]].

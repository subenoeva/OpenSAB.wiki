# Pairing Your Bike

Pairing happens once per bike. After that the phone reconnects on its own
(see Reconnecting automatically below).

## Before you start

- Install the app and grant Bluetooth ([[Installing]], [[Permissions]]).
- If you used Honda's official app with this bike, uninstall it and remove the bike from Android's
  Bluetooth settings (forget the device named `HONDA BTU...`). The official app can keep connecting
  to the bike, and an old pairing left in Android makes OpenSAB's pairing fail. Do this once, before
  the first pairing. After OpenSAB has paired, do not forget the bike again (see
  [[Troubleshooting]]).
- Turn Bluetooth on in Android.
- Switch the bike's ignition on and stay near it. The BTU has to be powered.
- Be ready to accept a Bluetooth pairing request on the phone if Android shows one. On the CB650R
  the pairing needs no PIN.

On the CB650R no step on the bike was needed: the app scans for the BTU's Bluetooth service and
the Android pairing needs no PIN. The bike shows up as `HONDA BTU` followed by a short code. On
other bikes the pairing may need something on the bike side; the failure message says "in pairing
mode". If your bike does not appear, see the last section of this page.

## Pairing step by step

1. Open OpenSAB. The scan screen is called "Motorcycle Discovery".

   ![The scan screen before scanning](images/scan-screen.png)

2. Press **Scan for Motorcycles**. The button changes to **Stop Scanning** and the list says
   "Searching for Honda BTU clusters...". Bikes appear under **Nearby Devices**.
3. Tap your bike. The first time, the app asks **"Does your cluster show colours?"**. Answer
   **Yes, colour** or **No, it has segments**. The answer is saved and can be changed later in
   [[Settings]] (see [[Compatible Bikes]]).
4. The card shows "Pairing with your motorcycle...". Accept the Android pairing request if it
   appears. You can cancel with the cancel button on the card.
5. The app then connects. The dashboard lists the steps as they run: negotiating packet size,
   establishing the secure session, reading the motorcycle identity, opening the notification
   channels, assigning the handlebar controls and starting the system adapters. See
   [[Session Lifecycle]] for what each one does.
6. When it finishes, the dashboard reads "Series: ... • SAB connected" and the bike is saved under
   **Saved Motorcycles**.

Scan results with a real bike and the dashboard while connected are not shown here. What they look
like depends on the bike.

## What the cluster shows when SAB mode starts

The cluster boots showing its own screens, and ignores everything the phone draws. The last thing
the app does when connecting is ask the cluster for its screen; the cluster answers with a separate
notification once it has switched (see [[SAB Mode]]).

Once it has switched, the cluster shows what the app sends. The first page the app sends is its
main menu, whose entries are the ones you left visible in **Cluster menu** in [[Settings]]. Use the
handlebar switch to move and select ([[Using The Cluster]]). What it looks like on a given bike has
not been captured for this guide.

If the cluster still shows its own screens, the switch did not happen or you took the screen back
on the bike. The dashboard then says "The cluster owns the screen", with a **Take the screen**
button that asks again. The app cannot send the cluster back to its own screens: that is done on the
bike.

## Reconnecting automatically

After the first pairing you do not need the scan screen. When you switch the ignition on, Android
reports the link to the BTU, and OpenSAB starts the connection in the background if all of these
hold:

- **Auto-Connect to Motorcycle** is on in [[Settings]] (it is by default);
- the bike is one the app has already saved;
- the device name contains `HONDA BTU`.

When the link drops, for example when you switch the bike off, **Auto-Disconnect on Shutdown**
(also on by default) stops the connection service.

For this to work reliably, allow **Unrestricted battery** in [[Permissions]]: a phone that puts the
app to sleep will not answer when you turn the key.

## If pairing fails

The app shows one of these messages on the scan screen:

| Message | What to try |
|---|---|
| Could not pair with the motorcycle. Check that it is on and in pairing mode. | Check the bike is on and close. If the message adds a reason, forget the bike in Android's Bluetooth settings and try again. |
| The motorcycle never finished pairing. Accept the pairing request on the phone, and check the cluster is on. | Watch for the Android pairing request and accept it. |
| Could not reach the motorcycle. Check that it is on and within range. | Move closer, ignition on. |
| Connection failed. Try again. | Try again; if it repeats, see [[Troubleshooting]]. |
| Bluetooth permission missing | Grant it from the banner or from [[Permissions]]. |

If the bike does not appear in the scan at all, check that it is on and close, that Bluetooth and the
Bluetooth permission are on, and that it is not already connected to another phone. Then scan again.

More cases are on [[Troubleshooting]].

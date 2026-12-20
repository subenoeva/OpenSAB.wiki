# Garage Door

OpenSAB can pop a one-press prompt on your motorcycle cluster as you ride up to your home, letting you open a garage door, gate, or Home Assistant automation straight from the handlebar switch without taking your gloves off.

## How it works

You configure one or more HTTP webhooks under **Settings › Garage & webhooks** and attach a GPS geofence to each one. While connected to the bike, OpenSAB watches your location (requires location permission; see [[Permissions]]).

When you ride from outside into a geofence:

1. A blue **Garage** screen appears on the cluster showing your action name and `Open?`.
2. Press **Select (Right)** on the handlebar switch to fire the webhook. The cluster shows a loading indicator, then `Opened` (with a confirmation tone) or `Error` (with a failure tone) for a couple of seconds before returning to your previous screen.
3. Press **Back (Left)** or **Previous (Up)** to dismiss the prompt without sending anything.

To keep the prompt from firing while you are warming the bike up in the driveway, OpenSAB has two anti-spam checks:

- If your first GPS fix of a session is already inside the geofence, the prompt stays quiet until you ride at least **100 meters** outside the boundary.
- After firing once, the same action will not prompt again until you leave by at least 100 meters past the radius and wait at least **5 minutes**.

## Setup

1. Open **Settings › Garage & webhooks** and switch **Enable garage proximity prompts** on.
2. Tap **Add webhook action** and fill in:
   - **Name:** short label displayed on the cluster (for example, `Home garage`).
   - **Webhook URL:** an `https://` endpoint or a local LAN `http://` URL.
   - **Method:** `POST` (default) or `GET`. `POST` accepts an optional JSON body sent as `application/json`.
   - **Bearer token (optional):** sent in the `Authorization: Bearer <token>` header.
   - **Prompt on arrival (geofence):** switch this on and set the latitude, longitude, and radius in meters (30 m to 2,000 m, default 150 m).
3. Save the action, then tap **Test** on its card right there in Settings. OpenSAB sends the live request (with an 8-second connect timeout and 10-second read/write timeout) and tells you whether it succeeded. Test from home before counting on it on the bike.

## Security of bearer tokens

Optional bearer tokens are not saved in plain settings files and are never written to app logs. OpenSAB encrypts them at rest using Android Keystore and binds each token to both the action ID and the URL origin (`scheme://host:port`). If you later change an action's URL to a different host or port, the stored token will not be sent to the new address.

## Home Assistant tips

Two setups work well with Home Assistant:

- **Webhook trigger (simplest):** create an automation with a Webhook trigger and point OpenSAB at `POST https://your-ha.example.com/api/webhook/<your-webhook-id>`. No bearer token or JSON body is needed.
- **REST API:** point OpenSAB at `POST https://your-ha.example.com/api/services/cover/open_cover`, paste a Long-Lived Access Token into **Bearer token**, and set the JSON body to `{"entity_id": "cover.garage_door"}`.

One practical catch: a local LAN address like `http://homeassistant.local:8123/...` only works once your phone has actually reconnected to your home Wi-Fi. If you set a 150-meter geofence so the door opens as you turn onto your street, your phone will still be on mobile data. In that case, use an HTTPS endpoint reachable over the internet (such as Nabu Casa or your own reverse proxy), or keep an always-on VPN like WireGuard or Tailscale running on the phone.

# Calls

OpenSAB lets you see incoming calls on the instrument cluster, answer or decline from the handlebar, and place calls by voice or from your starred favourites.

## What you need

- **Notification access** ([[Permissions]]): OpenSAB detects incoming calls from your phone app's call notification.
- **Android 12 or newer**: older Android versions do not expose standard call notifications that the app can read, so calls cannot be sent to the cluster.
- **Contacts** and **Placing calls**: needed to dial from the handlebar. Voice dialling also needs **Microphone**.

## Incoming calls

When **Incoming Calls** is set to **Alert** (the default in [[Settings]]), a ringing call takes over the cluster from whichever screen you were on:

- Header: "Phone".
- Line 1: caller's name, or their phone number if unknown.
- Line 2: "Ringing".
- Left action declines; right action answers.

| Press | While ringing | During the call |
|---|---|---|
| Select | Answer | No effect |
| Back | Decline | Hang up |
| Menu | Return to the root carousel | Return to the root carousel |
| Previous / Next, volume | Volume up and down | Volume up and down |
| Mute | Pause or mute (per **Mute action**) | Pause or mute (per **Mute action**) |

Once you answer, line 2 changes to "In Call". When the call ends, the cluster returns to the page you were viewing before.

Pressing Menu returns to the carousel without dropping the call. The Phone entry then displays the caller and "Ringing" or "In Call", and pressing Select brings the call page back up.

With voice prompts set to **Standard** or **Advanced**, OpenSAB announces "Call from [name/number]" (or "Incoming call" if neither is available). **Advanced** adds "Press Select to answer. Press Back to decline." Voice prompts stay muted while a call is active so the app never talks over your conversation.

If you set **Incoming Calls** to **Ignore**, calls do not take over the screen or trigger voice announcements. The Phone status indicator still lights up and the Phone carousel entry shows the call, so you can open it manually and press Select to answer (see [[Using The Cluster]]).

## Calling by voice

When no call is active, pressing Select on the Phone entry opens the **call menu** with two choices:

- **By voice**
- **Favorites**

If a row cannot be opened (missing permissions, or no starred contacts), it has no right arrow and announces "unavailable" or "empty" when voice is on. Permissions are checked every time you open the menu, so granting one in Android takes effect immediately.

To dial by voice:

1. Select **By voice**. A tone plays when the microphone opens and the cluster shows "Say a name". Speak the contact's name (phrases like "Call Ana", "phone Ana", or "llama a Ana" also work).
2. OpenSAB lists up to five matching entries one at a time, showing the number label (Mobile, Home, Work, Main, or Other) under the name. Use Previous and Next to scroll; each name is spoken aloud if voice is on.
3. Press Select to dial the highlighted entry. The cluster shows "Calling..." and then switches to the live call screen.
4. Press Back to listen again.

If nothing was recognized, the cluster shows "I didn't catch that". If no contact matches, it shows "Not in contacts" (and speaks "Could not find [what it heard]"). If placing the call fails, it shows "Call failed". In all three cases, Back retries.

If the microphone cannot start, the cluster shows a short reason: "No voice input", "No network", "Microphone error", "Voice service down", "Voice input error", "Microphone busy", "Language unsupported", or "Could not listen". If Android blocked the microphone because the session started in the background, the cluster displays "Open OpenSAB for mic"; opening the app once on the phone clears it.

Speech recognition uses Android's built-in service, which requires a data connection on many devices.

### How names are matched

OpenSAB queries Android's contact search and ranks results in order: exact full-name match, matches where every spoken word starts a word in the contact's name, matches where at least one word does, and substring matches. Ties favour starred contacts first, then alphabetical order. If a contact has multiple numbers, each number is listed (default first) up to the five-entry cap.

Phonetic or fuzzy matching is deliberately omitted. If recognition garbles a name badly, the app prefers saying "Not in contacts" over dialling the wrong person while you are riding.

## Calling a favourite

**Favorites** displays all contacts you have starred in Android's Contacts app in alphabetical order, including every phone number saved under each contact (with no five-entry cap). Scroll with Previous and Next, press Select to dial, and Back to leave. This works offline without using the microphone.

## Known limits

- OpenSAB hands outgoing calls to Android's telecom system and cannot verify whether the call actually connected. Whether outgoing calls placed this way always appear back on the cluster as a live call screen has not been tested on every dialer; even if the screen stays away, the call still goes through on the phone.
- Recent call history is not shown on the cluster; only voice dialling and starred favourites are available.
- On some Android versions, the microphone can be blocked if a session auto-connected while the app was in the background. A workaround is included, though it still needs road confirmation. If you see "Open OpenSAB for mic", open the app once.
- Dialer apps that do not post standard Android call notifications cannot be detected by OpenSAB.

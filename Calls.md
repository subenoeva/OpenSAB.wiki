# Calls

The cluster can ring for an incoming call and let you answer or decline from the handlebar. You can
also start a call by saying a name or by choosing a favourite.

## What you need

- **Notification access**. The app learns about calls from the notification the phone app posts,
  which is how it knows who is calling. See [[Permissions]].
- **Android 12 or newer.** Older versions have no call notification the app can read, so the cluster
  cannot be told about a call at all.
- To dial: **Contacts** and **Placing calls**. For voice dialling, also **Microphone**.

## Incoming calls

With **Incoming Calls** on **Alert** (the default in [[Settings]]), a ringing call takes the screen
whatever page you were on:

- Header "Phone".
- The caller's name, or the number when the name is unknown, on the first line. "Ringing" on the
  second.
- The left action declines and the right action answers.

| Press | While ringing | During the call |
|---|---|---|
| Select | Answer | Nothing |
| Back | Decline | Hang up |
| Menu | Back to the carousel | Back to the carousel |
| Previous / Next, volume | Volume up and down | Volume up and down |
| Mute | Pause or mute, per **Mute action** | The same |

When you answer, the second line changes to "In Call". When the call ends, the page goes away and
you are back on the page you left.

Menu takes you to the carousel and leaves the call running. The Phone entry then shows the caller and
"Ringing" or "In Call", and Select opens the call page again.

With the voice on (**Standard** or **Advanced**), the app says "Call from" and the name or the number, or
"Incoming call" when it has neither. **Advanced** adds "Press Select to answer. Press Back to decline." The
voice stays quiet during a call, so it does not talk into the conversation.

With **Incoming Calls** on **Ignore**, the screen is not taken and nothing is spoken. The Phone icon
lights up and the Phone entry shows the call. Select on it opens the call page, where Select answers.
See [[Using The Cluster]].

## Calling by voice

With no call up, Select on the Phone entry opens the **call menu**, which has two rows:

- **By voice**
- **Favorites**

A row that cannot open shows no right arrow and, with the voice on, is spoken as "unavailable" or
"empty". Voice needs both permissions above. Favourites also needs at least one starred contact.
Permissions are checked again each time you open the menu, so granting one in Android and coming
back is enough.

To call by voice:

1. Select on **By voice**. A tone plays when the microphone opens and the cluster shows "Say a name".
   Say the name. "Call Ana" works too, as do "phone Ana" and the Spanish "llama a Ana".
2. The cluster lists the matches, one at a time, with the kind of number under the name: Mobile,
   Home, Work, Main or Other. There are at most five entries. Previous and Next move the cursor. With
   the voice on, each name is spoken as you land on it.
3. Select calls the entry under the cursor. The cluster shows "Calling...", then the live call page.
4. Back listens again.

If nothing was heard the cluster says "I didn't catch that". If nobody matches: "Not in contacts",
and with the voice on, "Could not find" and what it heard. Back tries again. If the call cannot be
placed: "Call failed", and Back tries again.

If the microphone cannot open, the cluster names the reason: "No voice input", "No network",
"Microphone error", "Voice service down", "Voice input error", "Microphone busy", "Language
unsupported" or "Could not listen". When Android has blocked the microphone for a session started
in the background it says "Open OpenSAB for mic": open the app on the phone once.

Speech recognition is Android's own. On many phones it needs a network connection.

### How names are matched

The app asks Android's contact search and orders the answer. Best first: the whole name, then names
where every word you said starts a word of the name, then names where some word does, then names that
contain what you said. Ties go to your starred contacts and then to alphabetical order. A contact
with several numbers is offered with each number, default first, up to the five entries.

There is no sound-alike matching. If the name is spelt very differently from how the recogniser
heard it, the result is "Not in contacts" rather than a guess. A wrong person is worse than no
match on a motorcycle.

## Calling a favourite

**Favorites** lists the contacts you starred in your phone's Contacts app, in alphabetical order.
Every number of every starred contact is listed, with no limit of five. Previous and Next move, Select
calls, Back leaves the list. Nothing needs the microphone.

## Known limits

- The app hands the number to Android and cannot tell whether the call connected. Whether a call you
  placed then appears on the cluster as a live call has not been measured. If it does not, the call
  still goes through on the phone.
- Recent calls are not offered. Only voice and starred contacts are.
- The microphone can be blocked when the app has not been in front of you since the session started.
  A fix is in place for this, but it has not been confirmed on a bike. If you see "Open OpenSAB for
  mic", open the app once.
- A phone app that does not post a standard call notification cannot be seen by the app, so the
  cluster will not ring for it.

# Voice And Sounds

Besides the cluster screen, the app talks and beeps. The **voice** says where you are, reads messages
and forecasts and reports results. **Sound cues** are short tones that mark moving, entering a page,
success and failure. The microphone lets you dictate a name, a message or a destination. The voice
and the cues are separate settings.

## The voice

The voice is the phone's own text-to-speech. It speaks in the phone's language, and a message is
read in the language of its alphabet when the phone has a voice for it (see [[Messages]]). If the
phone has no text-to-speech engine, or has not downloaded the language, the app stays silent and the
cluster works as before.

**Voice verbosity** in [[Settings]] has three levels:

| Level | What is spoken |
|---|---|
| None | Nothing. Sound cues still follow their own switch |
| Standard | Where you are and what happened: the carousel entry, the menu row, a caller, a message, a forecast, results and failures |
| Advanced | The same, plus which press does what after each phrase. For example "Press Select to answer. Press Back to decline." |

What it says on each page is on the page for that feature: [[Using The Cluster]] for the carousel
and menus, [[Calls]], [[Messages]], [[Navigation]], [[Weather]] and [[Music]].

How it behaves:

- **One voice at a time.** A new phrase cuts the one before it, so you can scroll quickly.
- **Back and Menu stop it.** Leaving a page cancels what that page was saying.
- **It lowers the music while it talks**, and gives the audio back a moment after it finishes. The
  app plays it as navigation guidance audio. It does not change your volume.
- **It stays quiet during a phone call**, so it does not talk into the conversation. A call that is
  only ringing does not count.
- **Ignore modes are silent.** With **Incoming Calls** or **Incoming Messages** set to **Ignore**,
  nothing is spoken for them.

## Sound cues

Turn cues on or off with **Sound cues** in [[Settings]]. They are on by default. Nine tones, all
under 200 milliseconds so they do not lag behind your press. They are plain tones, easy to tell apart
with a helmet on:

| Cue | Tone | When it plays |
|---|---|---|
| Move | One short, high | The cursor moved in the carousel or a list |
| Edge | One short, low | The cursor is at the end of a list, or the volume is at its limit |
| Enter | Two notes rising | A page opened |
| Leave | Two notes falling | You went back a page |
| Success | Three notes rising | A call was placed, a reply was sent or a route started |
| Failure | Two notes falling, lower | Nothing was understood, or an action failed |
| Listen | One longer note | The microphone just opened: speak now |
| Link up | Two notes rising, lower than Enter | The phone linked to the bike |
| Link down | Two notes falling | The bike is gone |

Cues do not ask for audio focus. They sound on top of the music without lowering it, and they do not
follow the music volume: by default they play on the phone's notification channel, so lowering the
music with the handlebar does not silence them. Silent mode and Do Not Disturb do silence that
channel. When a headset or intercom is connected, cues play on the media channel instead, so they
follow the music volume. The route is checked at every cue.

The link-up tone waits up to 10 seconds for a headset to appear, because an intercom often joins
after the link is up. After that it plays wherever the phone routes it. The link tones are skipped
when the channel they would use is muted or at zero. The app never changes your volume to make a
tone audible.

## The microphone

Three features listen: calling by name ([[Calls]]), dictating a message ([[Messages]]) and voice
search ([[Navigation]]). Each one plays the Listen tone, then opens the microphone once. Saying
nothing is not an error: the cluster shows "I didn't catch that" and you can try again.

While listening, the app asks other audio to pause and asks Android for the Bluetooth voice route, so
a connected intercom's microphone can be used. Afterwards it hands the audio back. How well the helmet
microphone works depends on the intercom.

Recognition is Android's own speech service. On many phones it needs a network connection. When it
cannot listen, the cluster names the reason instead of staying blank:

| Cluster line | Meaning |
|---|---|
| No voice input | The phone has no speech recogniser |
| No network | The recogniser needs a connection |
| Microphone error, Microphone busy | Another app has the microphone, or it failed |
| Voice service down, Voice input error | The recogniser failed |
| Language unsupported | The recogniser does not know the language |
| Open OpenSAB for mic | Android has silenced the microphone for a session that started while the app was out of sight. Open the app on the phone once. With the voice on it says "The microphone is off. Open OpenSAB on the phone to turn it on." |
| Could not listen | Anything else |

Microphone permission is in [[Permissions]].

## Known limits

- The link-up tone can be missed if the intercom joins after the wait. The wait and the rule to skip
  it on a muted channel are in place but have not yet been confirmed on a bike.
- A microphone blocked for a session started in the background ("Open OpenSAB for mic") has a fix in
  place. It has not been confirmed on a bike yet.
- Cues follow the notification volume by default and the music volume with a headset connected. They
  can be quiet or silent if either is low. The app does not raise the volume.
- With no speech engine or language data on the phone, nothing is spoken.
- Messages are read in a voice matched by alphabet only. Spanish and French text uses your own voice
  language.
- Helmet microphones depend on the intercom. Only a CB650R and a Pixel 7 have been tried.

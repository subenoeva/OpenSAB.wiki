# Voice And Sounds

Alongside the cluster display, OpenSAB uses spoken voice prompts, short sound cues, and Android's microphone so you can operate it with your eyes on the road. Voice prompts and sound cues are controlled independently in [[Settings]].

## Voice guidance

OpenSAB uses your phone's built-in text-to-speech (TTS) engine. It speaks in your phone's system language, switching voices for non-Latin scripts on incoming messages when the phone has a matching voice installed (see [[Messages]]). If no TTS engine or language pack is installed, the app stays silent and the cluster continues working normally.

Under **Audio, music & voice** in [[Settings]], **Voice verbosity** has three levels:

| Level | What is spoken |
|---|---|
| None | Completely silent (sound cues still follow their own switch) |
| Standard | Where you are and what happened: carousel entries, menu rows, caller names, messages, weather forecasts, confirmations, and errors |
| Advanced | Everything in Standard, plus button hints after each phrase (for example, "Press Select to answer. Press Back to decline.") |

Each feature page documents its exact spoken phrases: [[Using The Cluster]], [[Calls]], [[Messages]], [[Navigation]], [[Weather]], and [[Music]].

Voice playback follows a few practical rules:

- **Interruptible**: a new announcement immediately cuts off the previous one so you can scroll fast through menus without waiting.
- **Cancel on exit**: pressing Back or Menu stops whatever the current page was reading.
- **Ducks music**: speech plays on the navigation guidance audio stream, temporarily lowering your music without changing your volume setting.
- **Silent on calls**: voice prompts stay muted during an active phone call so they never talk over the other person (a ringing call is still announced).
- **Respects Ignore modes**: when **Incoming Calls** or **Incoming Messages** is set to **Ignore**, nothing is spoken for them.

## Sound cues

Toggle **Sound cues** under **Audio, music & voice** in [[Settings]] (enabled by default). The app uses nine distinct tones, all under 200 ms so they stay crisp behind your button presses and remain easy to tell apart inside a helmet:

| Cue | Sound | When it plays |
|---|---|---|
| Move | One short high tone | Moving the cursor in the carousel or a list |
| Edge | One short low tone | Reaching the top/bottom of a list or a volume limit |
| Enter | Two rising notes | Opening a page |
| Leave | Two falling notes | Going back a page |
| Success | Three rising notes | Placing a call, sending a message, or starting a route |
| Failure | Two low falling notes | Recognition failed or an action could not complete |
| Listen | One longer note | Microphone opened and ready for speech |
| Link up | Two lower rising notes | Phone connected to the motorcycle |
| Link down | Two falling notes | Connection to the motorcycle dropped |

Sound cues never request audio focus, so they play cleanly over your music without ducking it. By default they use the notification audio channel, keeping them audible even if you lower music volume from the handlebar (though Silent mode and Do Not Disturb will mute that channel). When a Bluetooth headset or helmet intercom is connected, cues switch to the media channel so they match your helmet volume. OpenSAB checks the active audio route before every cue.

When the bike connects, the Link up tone waits up to 10 seconds for a helmet intercom to finish connecting before playing. Link tones are skipped if the target channel is muted or at zero; OpenSAB never changes your volume to force a tone through.

## The microphone

Three features use speech input: voice dialling ([[Calls]]), message dictation ([[Messages]]), and destination search ([[Navigation]]). Each plays the Listen tone and opens the microphone for a single utterance. Saying nothing is not treated as a crash; the cluster shows "I didn't catch that" and lets you retry.

While listening, OpenSAB pauses other audio and requests the Bluetooth voice route so your helmet intercom's microphone can be used, restoring normal audio once finished. Actual mic clarity depends on your intercom hardware.

Speech recognition runs through Android's system speech service, which requires internet access on many phones. When listening fails, the cluster displays the reason:

| Cluster line | Meaning |
|---|---|
| No voice input | The phone has no speech recognizer installed |
| No network | The speech recognizer needs an internet connection |
| Microphone error, Microphone busy | The microphone failed or is held by another app |
| Voice service down, Voice input error | Android's speech service returned an error |
| Language unsupported | The recognizer does not support the active language |
| Open OpenSAB for mic | Android blocked microphone access for a session that started in the background. Open OpenSAB once on the phone. (Spoken: "The microphone is off. Open OpenSAB on the phone to turn it on.") |
| Could not listen | Any other speech recognition failure |

Microphone access is managed in [[Permissions]].

## Known limits

- If your helmet intercom takes longer than 10 seconds to connect after the bike powers on, the Link up tone may play on the phone speaker or be missed. Both the wait and the mute-skip check still need broader on-bike testing.
- Background-started sessions can hit Android's microphone restriction ("Open OpenSAB for mic"). A workaround is included, though it is still awaiting road verification.
- Because cues follow notification volume on speaker and media volume on a headset, they will be quiet or silent if that stream is turned down.
- If no TTS engine or voice data is installed, no speech plays.
- Message language switching only detects non-Latin scripts; Latin-alphabet messages (such as French or Spanish) are read with your phone's default TTS voice.
- Intercom microphone behavior varies by brand; testing so far has used a Honda CB650R and a Pixel 7.

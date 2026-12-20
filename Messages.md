# Messages

OpenSAB displays incoming messages on the cluster, reads them aloud through your helmet audio, and lets you reply or send a new SMS from the handlebar.

You need **Notification access** to receive messages ([[Permissions]]). Voice replies also need **Microphone**, and composing a new text needs **Contacts** and **Send SMS**.

## Which messages reach the cluster

OpenSAB only reads notifications from a fixed list of messaging apps: WhatsApp, WhatsApp Business, Telegram, Signal, Messenger, LINE, Viber, WeChat, KakaoTalk, ICQ, Google Messages, Hangouts, and Samsung Messages. Other apps, such as banking alerts or delivery updates, never interrupt the cluster.

Summary notifications ("3 new messages"), ongoing notices like chat backups, and messages you just replied to on the phone are ignored. In group chats, the sender line shows the group name and the message body starts with the person's name.

## Reading messages

**Incoming Messages** in [[Settings]] controls what happens when a message arrives:

- **Prompt** (default): the cluster shows the sender and app name (for example, "WhatsApp"). With voice on, it asks "Message from Ana on WhatsApp. Shall I read it?" Press Select to read it, or Back to dismiss.
- **Read**: opens the message immediately and reads it aloud.
- **Ignore**: keeps your current screen untouched and stays silent. The message status icon lights up and the message waits in the Messages carousel entry.

The message screen shows "Messages" in the header, the sender on line 1, and the message text on line 2. The left action dismisses it; the right action (a reply icon) appears only when the notification supports direct replies.

| Press | Effect |
|---|---|
| Select | Open reply (when supported by the notification) |
| Back | Dismiss the screen; the message remains unread |
| Menu | Dismiss the screen and jump to the root carousel |
| Previous / Next, volume | Volume up and down |
| Mute | Pause or mute (per **Mute action**) |

Leaving a message unread keeps its status indicator lit and keeps the sender and preview visible in the Messages carousel entry so you can press Select to hear it again later. With **Advanced** voice prompts enabled, the app adds "Press Select to reply. Press Back to dismiss."

A newer message in the same conversation replaces the previous one on screen. Re-posted duplicates are ignored, and dismissing a notification on the phone clears it from the cluster.

Because cluster lines hold about 30 characters, long messages are truncated on the display while the voice reads them in full. Latin-script text is spoken in your phone's language; for Chinese, Japanese, Korean, Russian, Greek, Arabic, Hebrew, Thai, and Hindi, OpenSAB automatically switches to a matching TTS voice if installed.

## Replying

Pressing Select on a readable message opens the reply flow. Replies are sent back through the original messaging app into the same conversation, just like replying from an Android notification. If the messaging app did not attach a reply action (common on muted or grouped notifications), no reply icon appears.

1. A tone plays when the microphone opens and the cluster shows "Say your message". Speak your reply.
2. The cluster shows the recognized text and reads it back if voice is on. Press Select to send, or Back to dictate again. (**Advanced** adds "Press Select to send. Press Back to cancel.")
3. "Sending..." appears briefly, followed by "Sent". After the delay configured in **Keep Sent on Screen** (1 to 10 seconds, default 2 s), the cluster returns to your previous screen.

Nothing is sent until you press Select on the confirmation screen.

If dictation fails ("I didn't catch that" or any microphone error listed on [[Calls]]), press Back to retry. If sending fails ("Not sent"), Back retries sending the same text.

### Quick replies

When wind noise or traffic makes dictation impractical, press Select on the listening screen (or on "I didn't catch that", a microphone error, or "Not sent") to open **Quick Replies**. Four replies are built in ("On my way", "Can't talk now", "OK", and "Call you later"), and you can customize them under **Calls & messages** in [[Settings]].

Scroll with Previous and Next while the voice reads each option aloud. Press Select to send the highlighted reply, or Back to return. Sending always takes two presses (open the list, then pick a reply) to avoid accidental sends. If you clear all quick replies in settings, the defaults are restored.

## Optional Local AI assistance

If you enable on-device AI (see [[Local AI]]), two optional features help handle messages while riding without sending any text off your phone:

- **Summarize long messages**: reads a 1–2 sentence summary in your helmet ("Summary: ...") instead of reading a long wall of text word for word.
- **Contextual quick replies**: generates up to four short, cluster-safe reply suggestions tailored to the incoming message alongside your fixed quick replies.

Both toggles live under **Settings › Local AI** and stay completely off unless you download or import a local model.

## Writing a new message

When there is no unread message waiting, pressing Select on the Messages carousel entry opens the **compose menu** with **By voice** and **Favorites**. Both rows require **Contacts** and **Send SMS**; **By voice** also needs **Microphone**, and **Favorites** needs at least one starred contact. Unavailable rows show no right arrow and announce "unavailable" or "empty".

1. Pick a recipient the same way as in [[Calls]]: say a name and choose from the matches, or scroll through your starred favourites.
2. Dictate your message, confirm it, or pick a quick reply to send.

Composed messages go out as standard SMS text messages to the chosen phone number, not through WhatsApp or other chat apps.

## Known limits

- Only the messaging apps listed at the top of this page are supported.
- Direct replies only work when the messaging app exposes a reply action on its notification.
- Only one message appears on screen at a time; a newer arrival replaces it.
- Language detection for speech relies on character script, so Latin-alphabet languages like Spanish or French are read using your phone's default TTS voice.
- If Android blocks the microphone for a session started in the background ("Open OpenSAB for mic"), open OpenSAB once on the phone. A fix is in place, though still awaiting full on-bike confirmation.
- SMS confirmation means Android accepted the message for sending; it does not verify delivery to the recipient.

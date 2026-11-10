# Messages

The cluster can show a message that just arrived, read it out, and let you answer without touching
the phone. You can also write a new text message from the handlebar.

The app needs **Notification access** to see incoming messages (see [[Permissions]]). Replying by
voice needs **Microphone**. Writing a new message needs **Contacts** and **Send SMS**.

## Which messages reach the cluster

Only notifications from a fixed list of messaging apps: WhatsApp, WhatsApp Business, Telegram,
Signal, Messenger, LINE, Viber, WeChat, KakaoTalk, ICQ, Google Messages, Hangouts and Samsung
Messages. Anything else, such as a bot or a bank alert, never takes the screen.

Some notifications inside those apps are skipped: stacked summaries ("3 new messages"), ongoing
notices such as a backup, and a message you have just answered from the phone. In a group chat the
sender line shows the group name and the text starts with the person's name.

## Reading

**Incoming Messages** in [[Settings]] decides what happens when a message arrives:

- **Prompt** (the default). The cluster asks first. It shows the sender and the app name, for example
  "WhatsApp". With the voice on, it says "Message from Ana on WhatsApp. Shall I read it?" Select
  reads it. Back dismisses.
- **Read**. The cluster shows the message at once and the voice reads it.
- **Ignore**. The screen is not taken and nothing is spoken. The message icon lights up and the
  message waits in the Messages entry of the carousel.

The reading page has the header "Messages", the sender on the first line and the text on the second.
The left action dismisses the message. The right action, a reply icon, appears only when the message
can be answered (see below).

| Press | Effect |
|---|---|
| Select | Reply, when a reply is possible. Otherwise nothing |
| Back | Give the screen back. The message stays unread |
| Menu | The same, and go to the carousel |
| Previous / Next, volume | Volume up and down |
| Mute | Pause or mute, per **Mute action** |

"Stays unread" means the icon stays lit and the Messages entry keeps showing the sender and the text.
Select on that entry opens the message again. With the voice on, the text is read out in full.
**Advanced** adds "Press Select to reply. Press Back to dismiss."

A newer message from the same conversation replaces the one on screen. If the app re-posts the same
notification, it is not treated as new. A message you dismiss on the phone disappears from the
cluster.

Text on the cluster is short, about 30 characters per line. A long message is cut on the screen but
read in full by the voice. The voice speaks Latin-alphabet text in your own language. For Chinese,
Japanese, Korean, Russian, Greek, Arabic, Hebrew, Thai and Hindi it switches to a voice for that
language, if the phone has one.

## Replying

Select on the reading page opens the reply page. The reply goes through the messaging app the
message came from, into the same conversation, the same way as a reply typed from the notification.
The reply icon shows only when the app offered a reply for that notification. Not every app does, and
a stacked or muted conversation may not.

1. A tone plays when the microphone opens and the cluster says "Say your message". Speak.
2. The cluster shows what it heard and, with the voice on, says it back. Select sends. Back listens
   again. **Advanced** adds "Press Select to send. Press Back to cancel."
3. "Sending..." shows while the app hands the text over, then "Sent". After the time set in **Keep Sent
   on Screen** (1 to 10 seconds, 2 by default) the screen goes back to what you were doing.

Nothing is sent without a Select on the confirmation.

If something goes wrong:

- "I didn't catch that", or one of the microphone messages listed on [[Calls]]: Back tries again.
- "Not sent": Back sends the same words again.

### Quick replies

When you cannot talk, or would rather not, Select on any of the first screens (listening, "I didn't
catch that", a microphone error, "Not sent") opens the list of **Quick Replies**. The app ships four:
"On my way", "Can't talk now", "OK" and "Call you later". You can write your own in [[Settings]].

Previous and Next move through the list. The voice speaks each reply as you land on it. Select on a
reply sends it, and Back returns to where you were. Opening the list takes one press and sending
takes a second, so a slip does not send anything. If you emptied the list, the reply icon and the
Select press do nothing.

## Writing a new message

With no unread message, Select on the Messages entry opens the **compose menu**, with two rows:
**By voice** and **Favorites**. A row that cannot open shows no arrow and is spoken as "unavailable"
or "empty". The rows need **Contacts** and **Send SMS**. **By voice** also needs **Microphone**.
Favourites needs at least one starred contact.

1. Choose the recipient the same way as when calling: say a name and pick among the matches, or pick
   a starred contact. See [[Calls]].
2. Dictate the text, review it and send it. The faces are the same as when replying, including the
   quick replies.

This goes out as a normal text message (SMS) to the number you chose, not through a chat app.

## Known limits

- Only the apps listed above are read.
- A reply is possible only when the messaging app offers one for that notification. Otherwise the
  reading page has no reply icon and Select does nothing.
- One message is on screen at a time. A newer one replaces it.
- Long text is cut on the cluster and read in full by the voice. The voice guesses the language from
  the alphabet only, so Spanish and French text is read with your own voice language.
- The microphone can be blocked when the app has not been in front of you since the session started.
  A fix is in place, but it has not been confirmed on a bike. If you see "Open OpenSAB for mic", open
  the app once.
- The SMS route reports success when Android confirms the send. It does not tell you whether the
  other person received it.

# Contributing Traces

OpenSAB has been tested on one bike, a Honda CB650R. If you own another Honda with a Bluetooth
Telematics Unit, a log of one connection is the most useful thing you can send. It shows how far
your bike got through the session and what it answered, and that tells us which bikes work, which
need a different profile and where the protocol differs.

You do not need to write code.

## What to send

1. **A session log.** How to get one is on [[Troubleshooting]], under "Getting a log for a bug
   report". Use a **debug build** ([[Installing]]): a release build records nothing. Connect,
   go through a few screens on the cluster (music, a call or message if you can, the menu), press
   a few handlebar buttons, then share the session.
2. **The bike.** Model and year, as printed on the bike.
3. **What the app shows.** The bike's name as the app lists it, the cluster type it asked you to
   choose (colour or not), and the firmware version if the app displays one. Say what you chose.
4. **The phone.** Make, model and Android version.
5. **What the cluster did.** Did it switch to the phone's screens? Was any text cut off, or a
   colour or icon wrong? Did the handlebar buttons do what the page says? "It worked" is a useful
   answer too.

Put all of that in a new issue on the project's tracker. A log that ends in an error is as welcome
as one that works.

## Check the log before you send it

The log contains names, numbers and message text. Contacts' names, phone numbers and the text of
messages that reached the cluster can all be in it.

- Open the file and search for anything personal. Remove it or replace it with a placeholder.
- The bike's Bluetooth address is a device identifier. Cut it down to the first three pairs of
  digits (for example `AA:BB:CC:xx:xx:xx`) unless a maintainer asks for the rest.
- Do not attach a log made while someone else's call or message was on the screen unless you have
  cleaned it.
- If you would rather not post a log in public, say so in the issue and offer it privately. A
  report that says what you did and saw, without a log, is still worth sending.

Everything you send is public unless you say otherwise. Do not send anything you would not want to
find on a search page.

## What happens next

We compare your log with the protocol pages. If your bike differs (a different cluster display, a
different identity value, a frame the bike rejects), the difference goes into the page and the code
in the same change, with your log as the evidence. See [[Compatible Bikes]] for the bikes listed so
far, and [[Receipts And Errors]] and [[Vehicle Identity]] for what the log lines mean.

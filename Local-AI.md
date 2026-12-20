# Local AI

OpenSAB includes an optional on-device language model called **OpenSAB Assist** (fine-tuned from Qwen 2.5 0.5B Instruct under Apache 2.0). It is off by default and never downloads anything until you turn it on.

Once the model file is on your phone, everything runs locally on the CPU through the LiteRT-LM runtime. Inference stays completely offline with no cloud server or API keys. Message text, sender names, prompts, and generated replies never leave the phone and are not written to app logs.

## What it does

All three features can be toggled independently under **Settings › Local AI › Local AI features** once the model is installed:

- **Summarize long messages.** When an incoming message is long (280 characters or more), OpenSAB shortens it to a 1-2 sentence summary (up to 160 characters) before reading it into your helmet. If the model takes longer than 2.5 seconds or fails, OpenSAB falls back to normal message handling. See [[Messages]].
- **Contextual quick replies.** Suggests 2 to 4 short replies tailored to the incoming message, each trimmed to fit the cluster's 28-byte line limit, so you can answer from the handlebar switch. Generation is capped at 1.5 seconds so it never holds up the screen.
- **Automatic ride title and summary.** When a ride finishes, OpenSAB can write a short title (up to 48 characters) and note (up to 220 characters) in [[Ride Log]] from your trip stats without feeding GPS coordinates to the model. You can also trigger or regenerate a summary manually from any saved ride.

## Requirements

- A 64-bit (`arm64-v8a`) Android phone. 32-bit devices cannot load the native LiteRT-LM runtime.
- At least **4 GB of total RAM**. OpenSAB classifies your phone as Unsupported, Light (4-6 GB), Standard (7-11 GB), or High (12+ GB) and shows that summary right on the Local AI screen.
- Enough free storage for the model bundle plus **256 MiB** of headroom. The built-in `OpenSAB Assist 0.5B v1` INT8 bundle is about 510 MB. When you open **Settings › Local AI**, the app also checks a GitHub Releases manifest for newer compatible releases and shows the exact download size on the button before you start.

## Setup

1. Open **Settings › Local AI**.
2. Check the hardware summary line to confirm your phone has enough RAM and free storage.
3. Tap **Enable and download** (or switch **Enable local AI** on). If you are on mobile data, OpenSAB asks for confirmation before starting the download.
4. OpenSAB downloads the `.litertlm` bundle over HTTPS directly from OpenSAB's GitHub Releases and checks its SHA-256 checksum before installing it. Downloads from outside the official GitHub Releases path or with a mismatched checksum are rejected and deleted.

After installation, tap **Test model** to run a quick on-device health check. OpenSAB sends a tiny test prompt and prints how many seconds the model took to load and respond. That tells you right away whether your phone has enough free memory and speed to use it comfortably on a ride.

## Memory and removal

- When a ride starts with local AI enabled, OpenSAB preloads the model in the background so the first incoming message does not wait on a cold load.
- Before loading, OpenSAB checks that your phone has enough free RAM (at least 512 MiB, or the model size plus 384 MiB of headroom). If memory is tight, it skips loading and reports low memory instead of slowing down the phone.
- When the bike disconnects, or if Android signals memory pressure, OpenSAB unloads the model from RAM. Outside a ride, it also unloads automatically after 2 minutes of inactivity.

To remove it completely, open **Settings › Local AI** and tap the delete button next to **Test model**. Confirming deletes the `.litertlm` file from storage immediately and turns local AI off.

# Sabha Captions for Mac

Live Gujarati-to-English or English-to-Gujarati captions from a microphone, Dante feed, or audio playing in other Mac apps.

**[Download the Mac installer (0.2.22)](https://github.com/shubhjagani/sabha-captions-downloads/releases/download/v0.2.22/Sabha-Captions-0.2.22-arm64.dmg)** · [Latest release](https://github.com/shubhjagani/sabha-captions-downloads/releases/latest)

No GitHub account is required to download. This repository contains installers and installation instructions.

## Requirements

- Apple Silicon Mac (M1 or later), macOS 13 or later.
- Internet access for transcription and translation.

## Install

1. Download and open the DMG, then drag **Sabha Captions** into **Applications**.
2. Open Sabha Captions from Applications.
3. Click **Input** under the preview to choose a microphone, a Dante feed or **System audio**. For audio playing on your Mac, use **Set up System Audio** if macOS asks for permission.
4. Click **Start captions**. Click **Output** to choose your display or video hardware. Start the output separately.

The app is Developer ID signed as **Pause Inc** and notarized by Apple. It requires no separate Node.js installation or virtual audio driver for system audio.

The installer includes the configured shared Soniox project key; no key entry is required. Caption usage is billed to the shared project. A key already saved on your Mac takes precedence.

## Caption styles and Mac setups

Open **Presets** on the Mac to save up to six caption styles and six Mac setups. A setup includes caption appearance, translation, timing, audio input, Dante and video output settings.

To pair a phone, click **Remote control** in the Mac title bar and turn on **Allow**. Scan the QR code or enter the room code and PIN at [sabhacaptions.app/remote](https://sabhacaptions.app/remote).

Open **Appearance** on the Mac or **Caption appearance** on the remote. Drag a caption box to move it. Drag a corner sideways to change the width or vertically to change the number of visible rows. Font size stays fixed. Choose **Apply appearance** to change the output or **Discard** to leave it as it is.

New setups show three English rows and two Gujarati rows. Saved row counts stay the same. To give the audience more reading time, open **Appearance → Text**, increase **English visible rows**, and choose **Apply appearance**.

Choose **Save new** to keep a separate copy or **Update** to replace a saved preset. You can apply styles live. Stop captions and video outputs before recalling a full setup, then start the feeds you need.

## Automatic updates

Version 0.2.18 and later support automatic updates. The app checks shortly after launch and every six hours, downloads stable updates in the background, and installs them when you quit normally. It does not restart during a live caption session. Use **Sabha Captions → Check for Updates…** for a manual check or update status.

If you have version 0.2.17 or earlier, install this release manually once to enable future automatic updates. Keep the app in Applications.

[Release details and file checksum](https://github.com/shubhjagani/sabha-captions-downloads/releases/tag/v0.2.22)

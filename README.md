# Sabha Captions for Mac

Live Gujarati-to-English or English-to-Gujarati captions from a microphone, Dante feed, or audio playing in other Mac apps.

**[Download the Mac installer (0.2.20)](https://github.com/shubhjagani/sabha-captions-downloads/releases/download/v0.2.20/Sabha-Captions-0.2.20-arm64.dmg)** · [Latest release](https://github.com/shubhjagani/sabha-captions-downloads/releases/latest)

No GitHub account is required to download. This repository contains installers and installation instructions.

## Requirements

- Apple Silicon Mac (M1 or later), macOS 13 or later.
- Internet access for transcription and translation.

## Install

1. Download and open the DMG, then drag **Sabha Captions** into **Applications**.
2. Open Sabha Captions from Applications.
3. If you want to caption audio from other apps, choose **Set up System Audio** and follow the permission prompts. You can skip this step for a microphone or Dante feed.
4. Choose an audio input and click **Start captions**. Choose **System audio** to caption YouTube, music, or other apps. Microphone access is handled in the main audio input controls.

The app is Developer ID signed as **Pause Inc** and notarized by Apple. It requires no separate Node.js installation or virtual audio driver for system audio.

The installer includes the configured shared Soniox project key; no key entry is required. Caption usage is billed to the shared project. A key already saved on your Mac takes precedence.

## Caption styles and Mac setups

Open **Presets** on the Mac to save up to six caption styles and six Mac setups. A setup includes caption appearance, translation, timing, audio input, Dante and video output settings.

To control the Mac from your phone, open **Session → Remote control** and scan the pairing QR code. In **Appearance**, preview your changes and tap **Apply appearance**. You can switch styles while captions are live. Stop captions and video outputs before recalling a full setup, then start the outputs you want to use.

## Automatic updates

Version 0.2.18 and later support automatic updates. The app checks shortly after launch and every six hours, downloads stable updates in the background, and installs them when you quit normally. It does not restart during a live caption session. Use **Sabha Captions → Check for Updates…** for a manual check or update status.

If you have version 0.2.17 or earlier, install this release manually once to enable future automatic updates. Keep the app in Applications.

[Release details and file checksum](https://github.com/shubhjagani/sabha-captions-downloads/releases/tag/v0.2.20)

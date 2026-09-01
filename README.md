# Pumpkin Mac Dialer — releases

Download links and update feed for **Pumpkin Mac Dialer**, a cold-call console
for macOS that dials through your own iPhone.

This repository holds **binaries only**. The source is private.

## Install

Grab the latest `.dmg` from [Releases](../../releases/latest), open it, and drag
**Pumpkin Mac Dialer** to Applications.

The app is signed with an Apple Developer ID and notarized by Apple, so it opens
without security warnings.

On first launch macOS asks for two permissions, both of which the app needs to
place calls at all:

- **Automation** — to drive FaceTime, Messages and your browser.
- **Accessibility** — to confirm FaceTime's call dialog. Without it calls start
  but never connect.

## Requirements

macOS 11 (Big Sur) or later. Universal — runs natively on Apple Silicon and
Intel. Placing calls needs an iPhone signed into the same Apple account with
Wi-Fi Calling / "Calls from iPhone" enabled.

## Updates

The app checks here for new versions and installs them on next launch. You can
turn that off in **Settings → Desktop app**.

## Files in each release

| File | What it is |
|---|---|
| `*.dmg` | The installer — this is the one you want |
| `*-mac.zip` | Used by the in-app updater, not meant for manual download |
| `latest-mac.yml`, `*.blockmap` | Update metadata |

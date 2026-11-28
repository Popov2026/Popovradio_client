# Popov Radio — desktop app (Windows, Mac, Linux)

[Français](README.md) | **English**

**[Popov Radio](https://popovradio.fr)** is a 24/7 French web radio devoted to electronic
music, the demoscene and chip music: Amiga modules (`.mod`, `.xm`, `.s3m`), Commodore 64
SID, Atari ST YM, video game remixes… hosted by synthetic-voice presenters who introduce
the tracks live.

This page presents the **desktop app**: the [popovradio.fr](https://popovradio.fr) player
in a real window, with an icon, a compact mode and a few extras.

| System | File | Note |
|---|---|---|
| Windows 10 / 11 (64-bit) | [`PopovRadio.exe`](https://github.com/Popov2026/Popovradio_client/raw/main/release/PopovRadio.exe) | no installer: a single file |
| Windows 11 ARM | [`PopovRadio-arm64.exe`](https://github.com/Popov2026/Popovradio_client/raw/main/release/PopovRadio-arm64.exe) | Surface Pro X, Snapdragon… |
| macOS 11 and later | [`PopovRadio-mac.zip`](https://github.com/Popov2026/Popovradio_client/raw/main/release/PopovRadio-mac.zip) | Intel and Apple Silicon |
| Linux x86_64 | [`popovradio-linux-x86_64.tar.gz`](https://github.com/Popov2026/Popovradio_client/raw/main/release/popovradio-linux-x86_64.tar.gz) | WebKitGTK 4.1, no admin rights needed |

**Current version: 1.8.1**

> ℹ️ **This repository contains no source code.** Popov Radio and its apps are free but
> not open source: only ready-to-run programs are distributed. See [Licence](#licence).

### Download

- Click the file name in the table above: the download starts.
- Or the **⬇ APP** button of the player on [popovradio.fr](https://popovradio.fr): it
  offers the right file for your system, taken from here on GitHub.
- From the **[`release/`](release/)** folder of this repository (click a file, then the download icon).

![The Popov Radio player](captures/lecteur.png)

## Features

- **The whole popovradio.fr player**: live stream, current and upcoming track, history,
  votes, oscilloscope and VU meters, sleep timer.
- **Three window sizes**: **FULL**; **LITE**, a compact borderless strip; **ULTRA**,
  symbols only (▶/⏸ 📌 ⤢ ✕). In LITE and ULTRA, drag the window by the **⠿** handle.
- **📌 Always on top.**
- **🎨 Skins**: four looks for the player — the original neon one, **DOS Tracker** (blue
  80-column text screen, VGA font, ░▒▓ meters), **Win 3.1** (grey bevelled windows, LCD
  displays) and **Classique 97** (dark metal player, green display). Button 🎨 SKIN or the
  tray menu; works in LITE and ULTRA too. Original designs inspired by 90s module and MP3
  players: no image, logo or name from those programs is used.
- **Your own classic Winamp skins (.wsz)**: 🎨 SKIN → 📂 *Charger un skin .wsz…*. The window
  becomes the skin's player at its exact size; ▶/■, the tray icon and media keys control the
  radio; ✕ goes back to the previous skin. The skin player,
  [Webamp](https://github.com/captbaritone/webamp) (MIT licence), is downloaded from
  cdn.jsdelivr.net with an integrity check when you first pick a `.wsz` (Internet connection
  needed). No `.wsz` skin is supplied; Popov Radio is not affiliated with Winamp.
- **Tray icon** (Windows and Linux): current track, play / pause, always on top, start
  with the system, autoplay, quit. Closing the window keeps the radio playing (optional).
- **Keyboard media keys** (Windows).
- **Single instance**, **offline fallback** (built-in copy of the player),
  **new version notice**, **Mac app menu** (⌘Q, ⌘H, ⌘M, copy / paste).

![Skins](captures/skins.png)

## Installation

**Windows**: run `PopovRadio.exe`. If SmartScreen says "Windows protected your PC", click
**More info** then **Run anyway** (the program is not signed with a paid certificate).
Uses Microsoft Edge WebView2, already present on up-to-date Windows 10 and 11.

**Mac**: unzip, drag **Popov Radio** to **Applications**, then on first launch
**right-click → Open** (the app is not notarized). On macOS 15: **System Settings →
Privacy & Security → Open Anyway**.

**Linux**:

```sh
tar xzf popovradio-linux-x86_64.tar.gz
cd popovradio-linux-x86_64 && ./installer.sh
```

Needs WebKitGTK 4.1 (`libwebkit2gtk-4.1-0` on Debian / Ubuntu, `webkit2gtk4.1` on Fedora,
`webkit2gtk-4.1` on Arch). Uninstall with `./desinstaller.sh`.

## Updates and privacy

At start-up and every 6 hours the app reads [`release/version.json`](release/version.json)
on this page and shows a banner when a newer version exists. Downloads only come from
this GitHub page, and nothing is installed without your consent. No account, no ads, no tracker: the app
identifies itself as `PopovRadioWindows/1.8.1` (or `Mac`, `Linux`) only to count
listeners by player type.

## Thanks

Popov Radio would be nothing without the music. A huge thank you to the sites and artists
who gave their **permission to broadcast**:

- **[RKO — Remix.Kwed.Org](https://remix.kwed.org)**: the reference for Commodore 64
  music remixes;
- **[AmigaRemix](https://amigaremix.com)**: remixes of Amiga music;
- **[Remix64 — C64 Remix](https://remix64.com)**: Commodore 64 music remixes;
- **[OverClocked ReMix](https://ocremix.org)**: the long-standing video game remix
  community;
- **[Gibs](https://www.youtube.com/@gibs2b)**.

The tracks remain the property of their authors and are broadcast with the agreement of
these sites and artists. Thanks also to all the demoscene musicians whose modules are on
air.

- **[Webamp](https://github.com/captbaritone/webamp)** (Jordan Eldredge and contributors,
  MIT licence), which displays `.wsz` skins.
- **Anthropic Claude**, for help with the code.
- **Popov Radio**: Popov2026.

## Licence

**Freeware, proprietary.** © 2026 Popov2026. All rights reserved. Free to download and
use; the source code is not published; decompiling, modifying or selling the programs is
not permitted. Provided "as is", without warranty. Full text: [`LICENCE.txt`](LICENCE.txt).

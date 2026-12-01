<p align="center">
  <img src="icon.png" width="128" alt="NotchIsland icon">
</p>

<h1 align="center">NotchIsland</h1>

<p align="center">
  A Dynamic Island for the MacBook camera notch, Windows PCs and Android phones. Free to download and use.
</p>

<p align="center">
  <a href="../../releases/latest"><b>⬇ Download the latest version</b></a>
</p>

This repository only holds the downloads. Every version is on the [Releases](../../releases) page, with what's new in it.

## What it does

The island lives at the top of your screen, around the notch or camera, and opens into a panel with:

- **Now Playing** with synced lyrics, also on the desktop and the lock screen
- **Weather**, **Calendar** (with **Join** buttons for Zoom, Meet and Teams), **Sports** with live scores and alerts for your team
- **Timer & Focus**, **Notes**, **Shortcuts** and a **Drop Zone** for files
- **Ask Claude** and lyrics translation (with your own Anthropic API key)
- **Mirror** to check how you look before a call
- Themes, an edge glow in the album's colors, a wallpaper library, and locks for any widget (Touch ID, Windows Hello, or your phone's fingerprint, face or screen lock)
- On Mac and Windows: volume and brightness on the island, clipboard history, a System widget and dictation into any app

## Which file do I need?

| You have | Download | Needs |
| --- | --- | --- |
| A Mac | `NotchIsland-x.y.z.dmg` | macOS 10.15 Catalina or later, Apple silicon or Intel, with or without a notch |
| A Windows PC, most Intel and AMD | `NotchIsland-Windows-x.y.z-win-x64.zip` | Windows 10 (1809+) or 11 |
| A Windows PC with Snapdragon (Copilot+ PCs) | `NotchIsland-Windows-x.y.z-win-arm64.zip` | Windows 10 (1809+) or 11 |
| 32-bit Windows | `NotchIsland-Windows-x.y.z-win-x86.zip` | Windows 10 (1809+) |
| An Android phone | `NotchIsland-Android-x.y.z.apk` | Android 8.0 or newer |

Not sure which Windows file? Open **Settings › System › About** and look at **System type**. The wrong one shows "This app can't run on your PC".

## Install

### Mac

1. Open the `.dmg` and drag **NotchIsland** to **Applications**.
2. Open NotchIsland. A capsule icon appears in the menu bar.
3. If macOS says it can't verify the app, open **System Settings › Privacy & Security**, scroll down and click **Open Anyway**.

### Windows

1. Unzip the download into a folder you keep, for example `C:\Users\you\Apps\NotchIsland`. Keep the `Wallpapers` folder next to `NotchIsland.exe`.
2. Double-click `NotchIsland.exe`. A small black pill appears at the top centre of the screen.
3. If you see "Windows protected your PC", click **More info**, then **Run anyway**.

### Android

1. Open the `.apk` on your phone. Allow installs from your browser or file manager when Android asks.
2. Open NotchIsland and follow **Setup**.
3. On Android 13 and newer, if the Accessibility switch is greyed out: **Settings › Apps › NotchIsland › ⋮ › Allow restricted settings**.

## Privacy

No accounts and no analytics. Settings, notes and files stay on your device. NotchIsland only contacts the services behind its widgets: Open-Meteo (weather), ESPN (scores), LRCLIB (lyrics) and, only when you use a Claude feature, the Anthropic API with your own key.

## License

Free to download and use, at home or at work, and to share the official downloads unchanged. Modifying, redistributing or reusing NotchIsland without permission isn't allowed. See [LICENSE](LICENSE).

<p align="center"><img src="media/icon.png" width="96" alt=""></p>

# YouTube Music Player for VS Code

**English** · [한국어](README.ko.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md)

Listen to music with YouTube Music and YouTube, or watch videos on YouTube, right in VS Code. (An unofficial extension)

![Player, lists, queue and YouTube in the sidebar](docs/images/screenshots-en.png)

## Features

- **Find and play**: search for the songs and videos you want and play them.
- **A YouTube Music–like player**: a familiar player and queue in the sidebar, with shuffle and repeat.
- **YouTube in a VS Code tab**: watch YouTube videos in an editor tab.
- **Your library**: sign in once for your playlists, likes and subscriptions.
- **Status bar controls**: play, pause and skip from the status bar or with shortcuts.

## Getting started

1. Click the icon in the Activity Bar to open the sidebar.
2. Click `Open YouTube Music` or `Open YouTube`.
3. (Optional) Sign in to your Google account with the person icon at the top right.

**Requirements**: one of Chrome, Edge, Whale, Brave or Vivaldi. If your default browser is one of them it is used, otherwise Chrome or Edge is found (Windows comes with Edge). It plays YouTube off-screen, so no extra window shows up, and your everyday browser profile is not touched.

## Settings

| Setting | Default | Description |
| --- | --- | --- |
| `vscodeYoutube.player.display` | `vscode` | `vscode`: play inside VS Code · `window`: a small separate window |
| `vscodeYoutube.browser.path` | automatic | The browser executable to use as the player |
| `vscodeYoutube.statusBar.enabled` | `true` | Status bar player |
| `vscodeYoutube.language` | automatic | Display language (`en`, `ko`, `ja`, `zh-cn`). Empty: VS Code's language |
| `vscodeYoutube.video.fitToWindow` | `true` | On video pages, show just the video, filling the view |
| `vscodeYoutube.window.closeWithVSCode` | `true` | Close the player browser when VS Code closes |

## Commands

Find them in the Command Palette under `YouTube Music Player:`: open, play/pause, next, previous, shuffle, repeat, mute, volume up / down / set, account, display language, picture-in-picture, copy diagnostics. You can bind them to keys.

## Privacy

- Everything happens on your computer. No external servers or APIs, and no data is sent anywhere.
- Your sign-in is kept only in this extension's own browser profile. Signing out clears just those cookies.
- No ad blocking, downloading or getting around playback limits. It is the same as watching YouTube in your browser.

## Something wrong?

Run `YouTube Music Player: Copy Diagnostics` from the Command Palette: the status and recent logs are copied to the clipboard (user names and emails masked). Open a [GitHub issue](https://github.com/21HoKim/youtube-music-player-vscode/issues) with it and what happened.

> YouTube and YouTube Music are trademarks of Google LLC. This extension is an independent project, not affiliated with Google or YouTube.

<div align="center">
  <img src="assets/app-icon.svg" width="104" height="104" alt="Nox Music">
  <h1>Nox Music</h1>
  <p><strong>Your Spotify library and YouTube audio. One native Windows window.</strong></p>

  <p>
    <a href="https://github.com/devvv441/NoxMusic-releases/releases/latest"><img src="https://img.shields.io/github/v/release/devvv441/NoxMusic-releases?style=flat-square&label=release&color=DDFF47&labelColor=0F0D0B" alt="Latest release"></a>
    <img src="https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20x64-B3A99C?style=flat-square&labelColor=0F0D0B" alt="Windows 10 and 11, x64">
    <img src="https://img.shields.io/badge/installer-9.8%20MB-B3A99C?style=flat-square&labelColor=0F0D0B" alt="9.8 MB installer">
  </p>

  <p>
    <a href="https://noxmusic.pages.dev"><strong>Website</strong></a>
    ·
    <a href="https://github.com/devvv441/NoxMusic-releases/releases/latest"><strong>Download for Windows</strong></a>
    ·
    <a href="https://github.com/devvv441/NoxMusic-releases/releases">Release notes</a>
  </p>
</div>

---

Nox Music is a native Windows player for a Spotify library and YouTube audio. It is a
single small executable built with Direct2D and DirectWrite: no Electron shell, no bundled
browser, no account required to try it.

## What it does

- **Spotify, without the browser.** Your playlists, liked songs, albums and artists, in the app.
- **YouTube audio, no ads.** Each track is matched to the best available recording and streamed directly.
- **Discord status.** The playing song appears on your Discord profile as "Listening to Nox Music" with cover art, title, artists and a progress bar (off until you enable it in Settings).
- **Synced lyrics** with romanisation for Japanese, Korean and Cyrillic, plus a tap-along synchroniser.
- **Offline downloads** as tagged MP3s with cover art, saved under your Music folder.
- **Long-session tools:** ten-band equaliser, crossfade, loudness levelling, AutoEq headphone correction.
- **Podcasts and radio:** Apple Podcasts search, any RSS feed, and endless stations from five seeds.

## Download

The latest installer is on the [release page](https://github.com/devvv441/NoxMusic-releases/releases/latest).

| | |
| --- | --- |
| Version | 0.16.0 |
| Installer | `NoxMusic-0.16.0-setup.exe` · 10,259,456 bytes |
| Installer SHA-256 | `cf1c68d37f5b8d4337489174d9e02070800ee09254072e60eb7ea9e1c290e8cc` |
| Portable ZIP | `NoxMusic-0.16.0-win64.zip` · 8,647,063 bytes |
| Portable SHA-256 | `f1b3b7dd0bf818ef12a02d86015013f67da2cda80d19ca0cbae89179d2279b98` |
| Requirements | Windows 10 (1809+) or Windows 11, 64-bit |
| Install | Per-user, no admin prompt, no reboot |
| Data | Settings and library in `%LOCALAPPDATA%\NoxMusic` |

The build is not code-signed yet, so SmartScreen may say "Unknown publisher". Compare the
SHA-256 above before running the installer.

## Updates

Installed copies check the latest release in this repository once a day, and from
About when you press **Check for updates**. When a newer version exists, Nox Music
downloads it, verifies the package against the SHA-256 in the release notes, closes,
and reopens on the new version. Settings, downloads and the library are kept. The check
sends no account information.

## Security

Official builds are published only here and on https://noxmusic.pages.dev. Report a
vulnerability through a private security advisory on this repository or to
[@devvv441](https://github.com/devvv441). See [SECURITY.md](SECURITY.md).

## Source

The source repository is private. This repository carries only the installers, checksums
and release notes the updater reads.

## Developer

Built and maintained by **devvv441** · [github.com/devvv441](https://github.com/devvv441).

Nox Music is an independent player. Not affiliated with Spotify, YouTube, Google or Apple.

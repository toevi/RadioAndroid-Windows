# RadioA for Windows

Internet radio for Windows 11 — the desktop edition of **RadioAndroid** for Android. Your own station
list, a 10-band equalizer, the song that is playing with its album cover, skins, a VU meter that measures
the real sound, and a classic hi-fi look called **Vintage**. Free, no account, no ads.

## Get it

| Platform | Where |
|---|---|
| **Windows 11** (x64) | [![Get it from the Microsoft Store](https://img.shields.io/badge/Microsoft_Store-get_it-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)](https://apps.microsoft.com/detail/9NJPCB908XPS) |
| **Linux** (amd64, `.deb`) — RadioA for Linux | [![Download from GitHub Releases](https://img.shields.io/badge/GitHub_Releases-download_.deb-2E9E5B?style=for-the-badge&logo=linux&logoColor=white)](https://github.com/toevi/RadioA-Linux/releases/latest) |
| **Android** (phone, tablet, Android Auto) | [![Get it on Google Play](https://img.shields.io/badge/Google_Play-get_it-34A853?style=for-the-badge&logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.tmfgroup.radioandroid) |

RadioA for Windows is distributed **only through the Microsoft Store** (button above). A copy from anywhere else
may have been altered. Website: <https://toevi.github.io/RadioAndroid-Windows/>

## Screenshots

<p align="center">
  <img src="docs/17-vintage-szerokie.jpg" alt="Vintage player style in black across a wide window: cover, needle VU meters, dot-matrix display" width="820">
</p>

<p align="center">
  <img src="docs/15-vintage-black.png" alt="Vintage player, black" width="200">
  <img src="docs/14-vintage-silver.png" alt="Vintage player, silver" width="200">
  <img src="docs/01-player-waskie.jpg" alt="Modern player at phone width with a bar VU meter" width="200">
  <img src="docs/16-vintage-stacje.png" alt="Station grid in the Vintage style" width="200">
</p>

<p align="center">
  <img src="docs/10-player-szerokie.jpg" alt="Modern player in a wide window: cover on the left, VU meter and controls on the right" width="820">
</p>

More on the website: <https://toevi.github.io/RadioAndroid-Windows/#screenshots>

## What it is for

Listening to internet radio on a PC the way you listen on the phone: you add the stations you like by
their stream address, the app plays them, keeps the connection alive and shows what is on air. Close the
window and the radio keeps playing from the notification area.

- Plays Shoutcast / Icecast and HLS streams, reconnects by itself when the stream or the network drops.
- 10-band equalizer with your own presets; skins; Modern and **Vintage** player styles.
- Song title and album cover; sleep timer; media keys, Windows media controls and keyboard shortcuts.
- Playlists (PLS) and equalizer presets are file-compatible with the Android and Linux apps, both ways; skins with the Android app.

**Stations are yours to add.** On first start the list holds a few examples (SomaFM and France Musique)
so there is something to play straight away. The app hosts no streams of its own. **Find Stations** in the
station editor searches the free Radio Browser directory by name, country and genre; play a result before
you add it.

Everything technical — how the engine, the reconnect and the equalizer work, how the three apps differ and
which bugs each one had — is in the project's README: <https://github.com/toevi/RadioAndroidPro#readme>. The Windows edition uses the same engine
(libvlc) and the same file formats; it leaves out what only makes sense on a phone (Android Auto,
Bluetooth remote control). RadioA for Linux has its own page: <https://toevi.github.io/RadioA-Linux/>.

> **This repository is the app's home page and its documents — there is no source code here.**

## Licence and privacy

- **[PRIVACY.md](PRIVACY.md)** — privacy policy: the app collects no personal data, has no accounts,
  advertising or analytics.
- **Licence terms** are shown in the Microsoft Store before you install. The app is free for private
  use; it is not for sale or resale.
- **[THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt)** — the open-source components the app uses and
  their licences: **libvlc** (LGPL-2.1), LibVLCSharp, .NET MAUI and the Community Toolkit (MIT), Material
  Icons (Apache-2.0), the Doto font (SIL OFL-1.1).

## Author

Tomasz Masłowski (**toevi**) — a private, one-person project. If you would like to support it, the app's
coffee page and the website show how; it is entirely optional and unlocks nothing.

## Reporting a problem

Open an **[issue](../../issues/new/choose)** — say which app version and Windows version you have and
what happened; a screenshot helps. This page is public, so anything private goes by e-mail instead:
tomek.maselko@gmail.com.

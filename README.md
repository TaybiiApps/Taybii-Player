<div align="center">
  <img src="icon.webp" width="96" alt="Taybii Player icon">
  <h1>Taybii Player</h1>
  <p><strong>Your media. Completely offline.</strong></p>
  <p>Free, ad-free video and music player for Android.</p>
  <p><a href="https://github.com/TaybiiApps/Taybii-Player/releases/latest"><img src="https://img.shields.io/github/v/release/TaybiiApps/Taybii-Player?style=for-the-badge&color=0A84FF" alt="Latest release"></a> <a href="https://github.com/TaybiiApps/Taybii-Player/releases"><img src="https://img.shields.io/github/downloads/TaybiiApps/Taybii-Player/total?style=for-the-badge&color=0A84FF" alt="Downloads"></a> <img src="https://img.shields.io/badge/Android-ARM64-0A84FF?style=for-the-badge" alt="Android ARM64"></p>
  <h2><a href="https://github.com/TaybiiApps/Taybii-Player/releases/latest">⬇ Download Taybii Player</a></h2>
</div>

## Screenshots

<p align="center">
<img src="01-video-library.png" width="220" alt="Video library showcase">
<img src="02-music-library.png" width="220" alt="Music library showcase">
<img src="03-now-playing.png" width="220" alt="Now Playing showcase">
</p>
<p align="center">
<img src="04-picture-in-picture.png" width="220" alt="Picture-in-picture showcase">
<img src="05-developer.png" width="220" alt="Me and developer links showcase">
<img src="06-converter.png" width="220" alt="Local MP3 converter showcase">
</p>

*Promotional cards based on v1.2.5 screens, with illustrative media names and thumbnails to protect privacy.*

## Why Taybii Player?

A clean, lightweight media player for files you already have. No account, ads, or internet permission. Your media stays on your device.

| Feature | What you get |
| --- | --- |
| Video library | History, folders, playlists, search, sorting and selection |
| Music library | Songs, playlists, folders, albums, artists and shuffle |
| Background music (v1.2.6) | Keep listening when minimized or locked; Android notification and lock-screen media controls |
| Playback | Gestures for volume, brightness and seeking; speed, repeat, rotation, screen lock, audio and subtitle tracks |
| Picture-in-picture | Continue watching in a floating Android video window on supported devices |
| Media tools | Local MP3 conversion and supported MP4 clip export |
| Independent engine | AndroidX Media3 / ExoPlayer with Android platform decoders |

## Latest update: v1.2.6

Music now runs in a dedicated Media3 playback service. Android media notification and lock-screen/control-center controls follow the current track, including artwork, artist, progress and playback commands. Existing UI, video playback and converter are unchanged. [Release notes](https://github.com/TaybiiApps/Taybii-Player/releases/tag/v1.2.6).

## Download and install

1. Open [the latest release](https://github.com/TaybiiApps/Taybii-Player/releases/latest).
2. Download **Taybii-Player-1.2.6.apk** from Assets (4.47 MiB).
3. Open the APK and allow installation from that source if Android prompts. Grant media access when requested.
4. Install over v1.2.5 without uninstalling: the signing certificate is unchanged.

**Compatibility:** ARM64 Android; minimum Android 7 for playback, Android 10+ for MP3 export. Picture-in-picture requires device support. Codec support depends on Android and the device. The maintainer confirmed the background playback and media control fix on a POCO phone; broader device testing is ongoing. System media controls vary by device and settings.

SHA-256: 54d3c39bbc58e127999a015311711536ede04e3265acd6868d671d352174226b

## Privacy and credits

Taybii Player does not request internet permission. Its optional GitHub link opens an external browser only when tapped. Network streaming is not enabled.

Playback uses [AndroidX Media3 / ExoPlayer](https://github.com/androidx/media) (Apache 2.0) and Android platform codecs. MP3 conversion uses the separately linked [LAME 3.100](https://lame.sourceforge.io/) library (LGPL v2 or later). The release includes the upstream source archive, [LAME license](LAME-COPYING.txt) and library replacement/re-signing instructions in the [source and relink bundle](https://github.com/TaybiiApps/Taybii-Player/releases/download/v1.2.6/LAME-3.100-source-and-relink.zip). Original compiler flags are not retained. GitHub icon: [Octicons](https://github.com/primer/octicons) (MIT). The library license does not extend to unrelated app assets.

## Feedback

Found a reproducible issue or have an idea? [Open an issue](https://github.com/TaybiiApps/Taybii-Player/issues) with your app version, device, Android version and steps to reproduce. Please do not share private media or credentials.

---

<p align="center">Made by <strong><a href="https://github.com/TaybiiApps">TaybiiApps</a></strong> · <a href="https://github.com/TaybiiApps/Taybii-Share">Explore Taybii Share</a></p>

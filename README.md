<div align="center">

<img src="docs/images/logo.svg" width="88" height="88" alt="Rain logo">

<h1>Rain</h1>

**Your music, with every word in time.**

A desktop music player for Windows, with synced lyrics, a fullscreen stage,<br>
detailed sound controls and Discord presence. Free, with no account and no ads.

[Download for Windows](https://github.com/Rain-Music-App/rain/releases/latest/download/Rain-Setup.exe) &nbsp;·&nbsp;
[Website](https://tryrain.fun) &nbsp;·&nbsp;
[Releases](https://github.com/Rain-Music-App/rain/releases) &nbsp;·&nbsp;
[Discord](https://discord.gg/tryrain)

<br>

<img src="docs/images/home.webp" width="100%" alt="The Rain home screen: a personal greeting, mixes made for you and Essentials from your favorite artists">

</div>

<br>

## Features

**Listening**
- **Search and discovery.** Find any artist, album or track, then keep what you like in your library.
- **Daily Mixes.** Fresh playlists every day, built from the artists and songs you actually play.
- **Artist pages.** Each artist gets a page with their image, latest release, top songs, albums, singles and similar artists.
- **Autoplay.** When the queue runs out, Rain continues with similar tracks.

**Your library**
- **Local files.** Add music folders from your PC: MP3, FLAC, ALAC, AAC, OGG, Opus, WAV and AIFF, with covers and tags read automatically.
- **Playlist import.** Paste a public playlist link from Spotify, Apple Music, Deezer, YouTube or SoundCloud.

**On your desktop**
- **Mini player.** Cover, controls and synced lyrics in a compact bar that stays above your other windows.
- **Themes and wallpaper.** Four themes (Concrete, Night, Mist and Paper) and your own wallpaper behind the interface.
- **Three languages.** English, French and Russian.

No subscription, no account and no ads. On first launch, Rain asks for a language, a name and a theme, and that's it.

<br>

## Lyrics

Rain looks for lyrics as soon as a track starts: first in a `.lrc` file next to your local file or in its tags, then on [LRCLIB](https://lrclib.net).

Synced lyrics scroll with the song, line by line. Inside the current line, words fill in progressively as it is sung, so your eyes always know where the voice is. Lines further from the one being sung are softly blurred, so the current line stands out.

If the timing is off, you can shift lyrics earlier or later in 0.25 s steps. Text size, depth and background blur are adjustable.

<img src="docs/images/settings.webp" width="100%" alt="Full screen settings: visualizer modes Rain, Aura, Particles, Bars and None, frame rate, and lyric text size and depth with a live preview">

<br>

## Sound

Every setting applies live, without interrupting playback.

- **10-band equalizer** with built-in presets such as Flat, Bass+, Rap / Hip-hop, Drill / Trap, R&B, Pop and Rock. Save your own curves as presets.
- **Auto EQ** detects the style of each track and adjusts the curve on its own.
- **Bass anti-clipping** compresses the low end separately when you boost it, so the sound keeps its headroom.
- **Enhancer** adds air in the highs, a wider stereo image and a touch of body in the low end.
- **Volume leveling** plays every track at the same loudness.
- **Crossfade** and **soft pause** remove abrupt silences and cuts.
- **Output device** selection, without changing your Windows settings.
- **Streaming quality**: Maximum (best available stream, Opus up to 160 kb/s), Standard or Data saver.

A limiter always protects the signal from clipping.

<img src="docs/images/sound.webp" width="100%" alt="The Sound page: transitions between tracks with DJ mix selected, audio processing, and the 10-band equalizer with Auto EQ and genre presets">

<br>

## Full screen

The full screen stage puts the cover and the lyrics front and center, over a blurred version of the artwork. A visualizer can play behind them, in one of four modes: **Rain**, **Aura**, **Particles** or **Bars**. It can also be turned off.

The visualizer runs at 60, 30 or 15 frames per second, to balance smoothness and CPU use. With *Reduce motion* enabled, it stays still.

<img src="docs/images/fullscreen.webp" width="100%" alt="Full screen: the cover of Telegram 2 by Werenoi over a blurred version of the artwork, with the playback controls below">

<br>

## Discord

With Discord open on the same PC, your friends see what you're listening to on your profile.

- The track title, artist and album, with the cover art.
- The time elapsed and remaining.
- A paused state, or no status at all when the music stops.
- A choice of what appears next to your name in the member list: the title, the artist or Rain.
- If several Discord clients are open (Discord, PTB, Canary, Vesktop), you choose which one shows your activity.

Every line can be shown or hidden in Settings → Discord.

<br>

## Gallery

<img src="docs/images/artist.webp" width="100%" alt="An artist page with a full-width photo, the artist's name, latest release and top songs">

<br>

## Install

Rain runs on Windows 10 and Windows 11 (64-bit).

1. Download [**RainSetup.exe**](https://github.com/Rain-Music-App/rain/releases/latest/download/RainSetup.exe) from the [latest release](https://github.com/Rain-Music-App/rain/releases/latest).
2. Run it. Rain installs for your Windows account only, with no administrator rights, and adds Desktop and Start menu shortcuts.
3. Open Rain, then pick a language, a name and a theme.

Because the installer is not code-signed yet, Windows SmartScreen may show a warning. Click **More info**, then **Run anyway**.

Your playlists, library and settings are stored in `%APPDATA%\Rain`. They are kept if you uninstall Rain.

<br>

## Updates

Rain checks for a new version shortly after launch, then every four hours. When a new version is available, Rain downloads it in the background and checks its size and SHA-256 checksum. Then Rain shows **Update ready**.

Click **Restart** to update right away, or the update installs when you close Rain. Your data in `%APPDATA%\Rain` is never touched. Automatic updates apply to copies installed with `RainSetup.exe`, and you can turn them off in Settings.

<br>

## FAQ

<details>
<summary><b>Is Rain free?</b></summary>
<br>

Yes. There is no subscription, no paid tier and no advertising.

</details>

<details>
<summary><b>Do I need an account?</b></summary>
<br>

No. Rain only asks for a language, a name and a theme on first launch. Your library and settings stay on your PC.

</details>

<details>
<summary><b>Is Rain available on macOS or Linux?</b></summary>
<br>

Rain is released for Windows only.

</details>

<details>
<summary><b>What streaming quality is supported?</b></summary>
<br>

On *Maximum*, Rain plays the best available stream, which is Opus at up to 160 kb/s. Local files play in their original format.

</details>

<details>
<summary><b>Where does the online music come from?</b></summary>
<br>

Besides your local files, Rain searches and streams through unofficial access to YouTube Music, and reads public playlist pages for imports. This may go against those services' terms of use. You are responsible for how you use it. Rain is not affiliated with YouTube, Spotify, Apple Music, Deezer, SoundCloud or Discord.

</details>

<details>
<summary><b>Is Rain open source?</b></summary>
<br>

The source code is not published in this repository. Releases contain the Windows installer only.

</details>

<details>
<summary><b>How do I report a bug?</b></summary>
<br>

Open an [issue](https://github.com/Rain-Music-App/rain/issues) with your Rain version (Settings → About) and the steps to reproduce it, or ask on [Discord](https://discord.gg/tryrain).

</details>

<br>

## Credits

Rain is made by Rain Team.

It is built with [Electron](https://www.electronjs.org) and [music-metadata](https://github.com/Borewit/music-metadata). Lyrics come from [LRCLIB](https://lrclib.net), and online playback relies on [yt-dlp](https://github.com/yt-dlp/yt-dlp). The interface uses the Inter, Archivo and Roboto Flex typefaces, under the SIL Open Font License.

<br>

---

<div align="center">

<img src="docs/images/logo.svg" width="32" height="32" alt="Rain">

**Rain**, music that keeps time with you.

[tryrain.fun](https://tryrain.fun) &nbsp;·&nbsp;
[GitHub](https://github.com/Rain-Music-App) &nbsp;·&nbsp;
[Releases](https://github.com/Rain-Music-App/rain/releases) &nbsp;·&nbsp;
[Report a bug](https://github.com/Rain-Music-App/rain/issues)

</div>

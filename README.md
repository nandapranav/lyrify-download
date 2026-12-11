# Lyrify

**Website:** https://lyrify-app.vercel.app

Turns whatever your Mac is playing into an animated lyric show: scattered kinetic words in
album-art colors, a liquid blob that kicks with the bass, song-themed animations, and the
matching YouTube video.

Works with Apple Music, Spotify, YouTube Music and YouTube.

## Install
1. [Download Lyrify.zip](https://github.com/nandapranav/lyrify-download/releases/latest/download/Lyrify.zip) and unzip it.
2. Move `Lyrify.app` to Applications.
3. The app is not notarized by Apple, so macOS blocks the first launch. Open System Settings →
   Privacy & Security and choose **Open Anyway**.

Needs an Apple silicon Mac. Built and tested on macOS 27 only.

## Windows (beta)
[Download the Windows beta](https://github.com/nandapranav/lyrify-download/releases/download/v1.0-windows-beta/Lyrify-Windows-beta.zip). It has not been tested on a Windows PC yet. Instructions are in the zip.
There is no automatic YouTube video there: copy a video link and press `V`.

## Permissions
- **System audio:** measures loudness so the visuals move. Nothing is recorded.
- **Control Google Chrome:** finds the YouTube tab you are playing, to show the same video.

## What leaves your Mac
- Song title and artist go to [LRCLIB](https://lrclib.net) for lyrics.
- Keywords go to [Openverse](https://openverse.org) for background photos.
- With translation on, lyric lines your Mac can't translate go to MyMemory.
- Videos play in YouTube's embedded player.

## Controls
`L` full lyrics (click a line to fix timing) · `T` translation · `V` video · `D` dancers ·
`F` full screen · `G` glass · `[` `]` nudge timing · the **Customize** button for styles.

## Caveats
Reading what is playing relies on a private macOS interface, so a macOS update can break it.
Lyrics belong to their owners; this is a personal project.

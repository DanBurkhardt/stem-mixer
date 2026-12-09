# Stem Mixer

**Try it live: [stem-mixer.app](https://stem-mixer.app)**, free and private, with a demo song ready to play.

[![Stem Mixer playing a song: eight coloured tracks with waveforms, a highlighted play range and the transport controls](brand/png/site-preview-2400x1260.png)](https://stem-mixer.app)

A single-file web app for practicing along with song stems. Open a folder of stems, and every audio file becomes a track with its own volume, pan, mute and solo. Mute your own part and play along.

It was built for a cover band that splits songs with StemRoller and wanted something quicker than loading every song into GarageBand or Logic.

- No server, no build step, no dependencies. The whole app is `index.html`.
- Audio never leaves your computer. The browser reads the files from your disk and plays them from memory.

## Quick start

1. Open `index.html` in a browser (double-click it, or host it anywhere that serves static files).
2. Press **Open Stem Folder** on the start screen (or **Open stem folder** in the top bar) and pick a song's folder.
3. Mute your part and press Play.

The browser's file dialog may call this an "upload". Nothing is uploaded.

## Demo song

The start screen offers a demo song, "Locked and Loaded" by Max Impact, the rock band of the United States Air Force Band. The music is royalty free: [Max Impact Singles](https://www.music.af.mil/USAFBand/Multimedia/Albums/Max-Impact-Singles/).

- **Try demo song now** fetches the MP3 stems from `sample-music/max-impact-locked-and-loaded/` and opens them like a picked folder. This only works when the page is hosted (over http), not when opened from disk.
- **Download demo stems** gets the same stems as `sample-music/max-impact-locked-and-loaded.zip` (58 MB), to unzip and open with **Open stem folder**.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The app. Markup, styles, script and the guide graphics are all in this one file. |
| `favicon.ico` | Site icon, 16 to 256 px. Put it next to the page when hosting. |
| `favicon.svg` | The same icon as a vector, used by browsers that support it. |
| `favicon.gif` | Static 32×32 version of the same icon. |
| `sample-music/` | The demo song's MP3 stems and their zip. |
| `manifest.webmanifest` | Name, icons and preview for home-screen shortcuts and installed copies. |
| `brand/` | Logos, app icon and preview images. The site uses the files directly in `brand/`; `brand/svg/` and `brand/png/` are for social media and marketing. |

## Stem folders

The app expects one folder per song, with files named the way StemRoller writes them:

```
Artist - Song Title/
  Artist - Song Title - vocals.wav
  Artist - Song Title - drums.wav
  Artist - Song Title - bass.wav
  Artist - Song Title - other.wav
  Artist - Song Title - instrumental.wav
  Artist - Song Title - original.wav
```

- The track name is the last ` - ` part of the file name, in capitals (`VOCALS`, `DRUMS`, and so on). The rest becomes the song title.
- `instrumental` and `original` are full mixes, so they start muted.
- Accepted file types: `.wav`, `.mp3`, `.flac`, `.m4a`, `.aac`, `.ogg`, `.opus`, `.aif`, `.aiff`, as far as the browser can decode them.
- If you pick a parent folder that holds several song folders, a song picker appears in the top bar.
- Very large songs trigger a prompt that offers to skip the full mixes, because decoded audio takes far more memory than the files take on disk.

## Features

**Tracks**
- Volume fader, pan knob, mute and solo per track, plus a master fader.
- Click a track name to rename it (up to 28 characters). Clear the name to restore the original. The audio files are never renamed.
- Zoomable waveforms for every track.

**Transport**
- Play / pause, rewind, fast-forward, back to start.
- Play range: drag along the bar above the tracks to mark a section. Double-click the range to clear it.
- Repeat: loops the play range, or the whole song if no range is set.

**Click track and count-in**
- The tempo and beat positions are detected from the audio when a song loads, and a generated `CLICK` track is added. It starts muted.
- Corrections for when the detection is off: `÷2` and `×2` (half or double tempo), `½ SHIFT` (click lands on the off-beat), nudge in milliseconds, beats per bar, and `SET BAR 1`.
- Count-in: 1 to 8 clicks before the music starts, or off. Default is 4. It plays when you press Play, not when you jump around or when a loop restarts.
- If no steady beat is found, the click track and count-in are turned off for that song.

**Saved settings**
- **Save settings** stores the current song's mix: volume, pan, mute, solo, track names, play range, repeat and tempo corrections.
- When you open the same song again, the app asks whether to use the saved settings or the defaults.
- Clicking the STEM◆MIXER logo goes back to the start. If the mix has unsaved changes, it first asks whether to save them. Reloading or closing the tab with unsaved changes shows the browser's own "Leave site?" question.
- Settings live in a browser cookie when the page is hosted, and in `localStorage` when it is opened as a local file. They are tied to that browser on that computer.

**Themes**
- The default theme is flat, with a periwinkle accent and pastel track colours. It has a light and a dark mode.
- It follows the device's light or dark setting until you press the **Light** / **Dark** button next to **Guide**. From then on, that browser remembers your choice.
- **Classic theme**, the switch at the bottom right of the page, brings back the original look. The switch happens in place, so an open song keeps playing with its mix, and that browser remembers the choice.
- The picture in **Guide** matches the theme in use: classic, light or dark.
- Themes change colours only. Every control, the layout and the waveforms work the same in both.

**Built-in help**
- **Guide**: an annotated picture of the interface with ten numbered tips.
- **How it works**: how a playlist becomes stems, with a Basic view and a More technical view.

## Keyboard

| Key | Action |
| --- | --- |
| `Space` | Play / pause |
| `←` `→` | Skip 5 seconds |
| `Home` | Back to the start (of the play range, if one is set) |
| `R` | Repeat on / off |
| `I` `O` | Set the play range start / end at the playhead |
| `+` `-` | Zoom in / out |
| `Ctrl` or `⌘` + scroll | Zoom at the pointer |
| `Esc` | Close the Guide or How it works |

Also: click the timeline to jump, and double-click a fader or knob to reset it.

## How the stems are made

The app only plays stems. This is the workflow it was built around:

1. **Playlist.** A Spotify playlist of the songs to learn.
2. **Links.** Claude finds the studio version of each track on YouTube and lists the URLs.
3. **Audio.** `yt-dlp` saves each one as an MP3:
   ```
   yt-dlp -x --audio-format mp3 --audio-quality 0 "<watch URL>"
   ```
4. **Stems.** StemRoller splits each MP3 into separate instrument files, one folder per song.
5. **Practice.** Open a song's folder in Stem Mixer.

One person can do steps 1 to 4 for the whole band. Everyone else only needs the stem folders and this page.

Use audio you have the right to use. Downloading and sharing copyrighted recordings can breach a service's terms or copyright law, depending on where you are.

## Brand files

The wordmark is drawn as shapes, not typed in a font, so it looks the same everywhere and needs no font licence.

| Files | Use |
| --- | --- |
| `svg/stem-mixer-wordmark-for-dark-bg.svg`, `…-for-light-bg.svg`, `…-white.svg`, `…-black.svg` | The STEM◆MIXER wordmark, vector, transparent background. PNG copies at 1200 and 2400 px wide are in `png/`. |
| `svg/stem-mixer-app-icon.svg`, `png/stem-mixer-app-icon-1024.png`, `png/stem-mixer-app-icon-1024@3x.png` (3072 px) | App icon, square with no transparency, as app stores expect. The store rounds the corners. |
| `svg/stem-mixer-app-icon-rounded.svg`, `png/stem-mixer-app-icon-rounded-1024.png` | The same icon with rounded corners, for places that show it as is. |
| `svg/stem-mixer-symbol-transparent.svg` | The icon's lanes and playhead without the tile. |
| `svg/stem-mixer-favicon.svg` | Simplified icon for small sizes (browser tabs, 16 to 64 px). |
| `png/social-square-1080-dark.png`, `png/social-square-1080-light.png` | Square posts (1080 × 1080). |
| `png/social-avatar-400.png` | Profile picture (400 × 400). |
| `png/social-wide-1200x630-dark.png`, `png/social-wide-1200x630-light.png` | Link and post images (1200 × 630). |
| `png/social-header-1500x500.png` | X / Twitter header. |
| `png/social-banner-1584x396.png` | LinkedIn banner. |
| `png/social-16x9-1920x1080.png` | Slides, video and other 16:9 uses. |
| `png/site-preview-1200x630.png`, `png/site-preview-2400x1260.png` | The app playing the demo song. The site's link preview uses the 1200 × 630 copy in `brand/`. |

## Hosting

Copy `index.html`, `favicon.ico`, `favicon.svg`, `favicon.gif`, `manifest.webmanifest` and the `sample-music/` and `brand/` folders to any static host, keeping them side by side.

The live site is https://stem-mixer.app/. Link previews (in messages and social posts) need full addresses, so the `og:url`, `og:image`, `twitter:image` and `canonical` tags in `index.html` point there. Update them if the site moves.

The host only ever serves the page, its icons and the demo song. Visitors' audio files are read locally in their own browser and are not sent to the host.

## How it works inside

- **Playback:** Web Audio API. Each stem is decoded into an `AudioBuffer` and played through its own gain and stereo panner into a master gain. All stems start at the same audio-clock time, and loop passes are scheduled a few seconds ahead so loops stay tight.
- **Waveforms:** minimum and maximum peaks are precomputed at several resolutions and drawn on a canvas, only for the visible part of the timeline.
- **Beat detection:** an onset envelope, a tempo estimate that is allowed to drift over the song, then dynamic-programming beat tracking. Clicks are scheduled on the audio clock along that beat grid.
- **Settings:** stored under a key made from a hash of the song's file names, so the same folder is recognized next time.

## Status and limits

- Tested in headless Chrome with synthetic test stems. Not yet tested in Safari or Firefox, or tuned on real recordings.
- Beat detection can report half or double the real tempo. Use `÷2` / `×2` to fix it.
- Odd meters may lock to a plain quarter-note pulse.
- Stems are decoded fully into memory, so many long songs' worth of tracks need a lot of RAM. Closing the tab frees it.
- Not packaged as a Mac or Windows app yet. It is plain web files, so it can be wrapped later.

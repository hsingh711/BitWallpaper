# BitWallpaper

![BitWallpaper](assets/logo.svg)

A Windows 11 live wallpaper that redraws your picture as animated, coloured characters behind the
desktop icons, and pulses with your music.

## Features
- **Mix your own look**: pick a design (what the cells are), an animation (how the picture moves) and
  an optional overlay (a light effect on top). Any combination works. Then tune cell size, colour
  (picture colours, one colour, greyscale), brightness, speed, two sliders per animation and the
  overlay's strength.
  - Designs: ASCII English, Japanese katakana, Pixels, Braille dots, Block shading, Binary, Hex code,
    Halftone dots, Hatching lines, Circuit
  - Animations: Still, Drift, Rain, Wave, Scatter, Reveal
  - Overlays: None, Pulse, Dimming, Twinkle, Scanline, Glitch
- **Music reactive**: listens to what your speakers play (never the microphone). Every animation and
  overlay reacts to bass beats in its own way (scatter quickens, glitches burst, rain surges…).
- **Picture editor**: frame exactly the part of your picture you want (drag and zoom a frame the
  shape of your screen), rotate, mirror, and adjust brightness, contrast and saturation. Your original
  picture is never changed.
- **Info box**: a frosted-glass box with the time and date; while a song plays, its album art,
  title, artist, progress and tempo (BPM), with an edge that glows on the beat. Choose its corner,
  size and background opacity, or switch it off.
- **Settings window**: every option in one place, with a live preview. Changes show on the desktop
  as you make them; Save keeps them, Cancel puts things back.
- **Stays out of the way**: freezes completely while any app window is open or the screen is locked
  (each rule can be switched off), and shows a still frame on battery unless you allow animation.
  The settings window only runs while it's open.
- **Tray menu**: open settings (or double-click the icon), quick design / animation / overlay
  choices, music on/off, info box on/off, pause, quit.

## Requirements
- Windows 11, primary monitor (the settings window uses Microsoft Edge WebView2, built into Windows 11)

## Source code
The source code is private. This repository holds the project's description, logo and credits.

## Roadmap
| Phase | What | Status |
|---|---|---|
| 1 | Engine split into design and animation layers | Done |
| 2 | 10 designs: ASCII, katakana, pixels, braille, block shading, binary, hex, halftone, hatching, circuit | Done |
| 3 | 10 animations + overlays (pulse, dimming, twinkle, scanline, glitch) + per-animation beat reactions | Done |
| 4 | Settings window with live preview, all options, sliders, power rules | Done |
| 5 | Image editor: crop, zoom, rotate, flip, brightness, contrast, saturation | Done |
| 6 | Info box: time, date, song, artist, album art, BPM, progress, beat glow; adjustable opacity, size and corner | Done |

## Credits
The tempo (BPM) detection is a Rust port of the tempogram engine of
[realtime-bpm-analyzer](https://github.com/dlepaux/realtime-bpm-analyzer) by David Lepaux,
used under the Apache License 2.0 ([third_party/realtime-bpm-analyzer-LICENSE.md](third_party/realtime-bpm-analyzer-LICENSE.md)).

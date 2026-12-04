# DJAP - DJ Audio Processor

**Free loudness processing for DJs on Windows.** One track mastered loud, the next one quiet? DJAP brings every song
on every deck to the same loudness, with only 1.5 ms of delay.

[![DJAP in three minutes - watch on YouTube](https://img.youtube.com/vi/1PePjk0rk-Y/maxresdefault.jpg)](https://www.youtube.com/watch?v=1PePjk0rk-Y)

![The main window](https://raw.githubusercontent.com/hghaken/DJAP/main/docs/images/main.jpg)

## What it does

- **Two independent decks** (deck A and deck B), each with its own processing chain, loudness preset and EQ - or
  one channel for Windows' own sound.
- **Every song at the same loudness**, measured the broadcast way (ITU-R BS.1770 / EBU R 128, in LUFS).
- **The chain per deck:** leveller, noise reduction, compressor, MB Compressor, bass enhancer, exciter, de-esser, stereo width,
  soft clipper and a look-ahead true-peak limiter - every value adjustable, each with a short explanation.
- **Eight loudness presets**, from DAB+ (-23 LUFS) and Gentle (-18) to Very Loud (-10), and your own.
- **An EQ per deck:** bass, low-mid, presence, treble and up to six more bells (ten points), auto tone, sub bass and
  contour. The loudness stays the same.
- **A volume fader per channel:** L and R per deck, from 0 dB down to off after the limiter, linked (one fader for
  both) or each on its own;
  the Windows volume keys can move them. A Mono box per deck.
- **Low latency:** only the limiter's look-ahead adds delay (1.5 ms by default).
- **ASIO®, WASAPI, DirectSound or MME**, with latency and real-time health in view.
- **A plug-in for DJ software:** one deck per plug-in, the same sound and presets.
- **Meters and graphs:** LED bars, the gain of every stage, spectrum, compressor curve, loudness history, scope,
  goniometer.
- **Free and open source** (GPL-3.0-or-later). Updates from GitHub, installed after one click.

## Start here

1. [[Installation]] - download, setup, first start
2. [[DJ set-up]] - two decks through an ASIO interface
3. [[Windows sound]] - one channel for everything Windows plays, through a virtual audio cable
4. [[Plug-in]] - inside your DJ software
5. [[Loudness presets]] and [[EQ]] - choosing and changing the sound
6. [[Troubleshooting]] and [[FAQ]]

## Downloads and manuals

- **Setup:** [latest release](https://github.com/hghaken/DJAP/releases/latest) (`DJAP-Setup-<version>.exe`,
  Windows 10 / 11, 64-bit)
- **User manual:** [PDF](https://github.com/hghaken/DJAP/raw/main/docs/DJAP-Manual.pdf) -
  [online](https://github.com/hghaken/DJAP/blob/main/docs/manual.md)
- **Technical manual** (how every stage works, with formulas, measurements and sources):
  [PDF](https://github.com/hghaken/DJAP/raw/main/docs/DJAP-Technical-Manual.pdf) -
  [online](https://github.com/hghaken/DJAP/blob/main/docs/technical.md)

This wiki is a short guide; the manuals have every window, control and value.

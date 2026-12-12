# Plug-in for DJ software

The plug-in brings DJAP's processing into DJ software (or any program that loads VST®3 plug-ins): one deck per plug-in,
stereo in and stereo out, with the same chain, loudness presets and EQs as the program. The DJ software keeps the
audio interface; DJAP only processes what passes through it.

![The plug-in's window](https://raw.githubusercontent.com/hghaken/DJAP/main/docs/images/plugin.jpg)

## Installing and finding it

1. Choose *VST® plug-in for DJ software* on the setup's *Select Components* page (an installation for all users). It goes
   into `C:\Program Files\Common Files\VST3\DJAP\DJAP.vst3`.
2. Let the DJ software scan its plug-ins again and restart it. The DJ software must be 64-bit.
3. Put one plug-in on each deck (as an effect of that deck or channel), or one on the master. When the DJ software
   sends each deck to an output of its own (into the mixer of a controller or an external mixer), a plug-in on its
   master does not reach what you hear: put it on the decks.

The plug-in tells the DJ software its delay (the look-ahead, 1.5 ms by default), so the decks stay in time.

## The window

- **DJAP** and the version (a newer version is named there; right-click for About DJAP), **Analysis** and **Bypass**.
- **Bypass Off** (green): the channel is processed; **Bypass On** (red): the input goes out unprocessed, delayed by
  the look-ahead, at the window's Volume faders. The processing runs on unheard, so switching back is seamless; meanwhile the graphs are grey.
- **Analysis** opens the analysis window for this channel: the signal chain step by step, the compressor's curve,
  loudness and gains of the last 60 s, the scope and the goniometer.
- **Sound** with **Edit...**: the sound - a loudness preset with an EQ, as in the program - and the same Sound window,
  whose Loudness and EQ each have an Edit button for the loudness and EQ windows. Each plug-in remembers its sound.
- The **meter panel** (LED bars, the L and R volume faders with their Link box - linked, one fader for both - and
  **Mono**, this plug-in's own and remembered for it; the gain of each stage, the spectrum).
- A click on the **spectrum** opens the big spectrum window, as in the program: the four bass sliders, the EQ's points
  and the MB Compressor band handles to drag. It changes the plug-in's own values (the project keeps them; the presets in
  the lists stay as they are).
- **Right-click** anywhere on the window: **Setup...** (look-ahead, oversampling, **Deck 1 and deck 2 keep the same
  settings** - deck 1 leads, a change in either plug-in sets both, Bypass stays each deck's own - Show tooltips and the
  update check - the plug-in's own - and **Factory reset...**: the plug-in's loudness presets, EQs and sounds back as
  shipped and your own deleted, for every DJAP plug-in open in the DJ software, after a question that names them; a
  copy of the plug-in's settings file as it was is kept beside it, and the program's settings are not touched) and
  **About DJAP...** (version, licences, update check). The DJ software chooses the plug-in's audio devices.

## Presets and projects

- **The plug-in's settings are its own** (from 0.1.390 on): its sounds, loudness presets and EQs, its choices,
  window places, tooltips and update check are in `%APPDATA%\DJAP\DJAP-Plugin.ini`, apart from the program's
  `DJAP.ini` - a change in the one never changes the other. The first time it loads, that file starts as a copy of the
  program's settings, so the sounds and presets you made before are in both. Deck 1 and deck 2 share the plug-in's
  file and never overwrite each other's presets. The DJ software still sees the loudness preset and the EQ as two lists
  of the plug-in's parameters.
- Every value is a parameter the DJ software can show and automate.
- A project stores the values themselves, so it sounds the same on a computer without that preset. When its preset
  was changed since (in another plug-in), the project follows that change when it is loaded again;
  while the preset is unchanged, what was changed in the project itself (a bass slider, automation) stays. A set
  saved with a version before 0.1.253 takes its preset's values once when it is opened.
- Each plug-in remembers its own loudness preset, EQ, look-ahead, oversampling and Mono (the first one open,
  deck 1, and the second, deck 2), also in DJ software that keeps nothing of a plug-in between sessions. Its main
  window opens in the middle of the DJ software's main window, also with several monitors and when the DJ software
  shows its video on another screen. With a plug-in on two decks, their windows stand side by side in that middle
  (deck 1 left, deck 2 right), whichever you open first. Its other windows open on that screen too.
- On Windows 11 every window of a deck has a title bar in that deck's colour with white text: deck 1 blue, deck 2
  red - the DJ software's window around the plug-in and its Sound, loudness, EQ, spectrum and analysis windows. A third
  or fourth plug-in leaves the DJ software's window as it is. The program DJAP does the same for deck A and deck B.

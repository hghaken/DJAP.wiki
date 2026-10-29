# Plug-in for DJ software

The plug-in brings DJAP's processing into DJ software (or any program that loads VST®3 plug-ins): one deck per plug-in,
stereo in and stereo out, with the same chain, loudness presets and colours as the program. The DJ software keeps the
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

- **Oversampling**, **Look-ahead**, **Graphs**, **Bypass** and **About** (version, licences, update check).
- **Bypass Off** (green): the channel is processed; **Bypass On** (red): the input goes out unchanged, delayed by
  the look-ahead.
- **Graphs** opens the analysis window for this channel: the signal chain step by step, the compressor's curve,
  loudness and gains of the last 60 s, the scope and the goniometer.
- **Loudness** and **Colour**, each with **Edit...**: the same loudness and colour windows as the program.
- The four **bass sliders** and the **meter panel** (LED bars, the gain of each stage, the spectrum).

## Presets and projects

- The loudness preset and colour lists come from the program's settings file (`%APPDATA%\DJAP\DJAP.ini`); without the
  program the plug-in has the shipped ones. Program and plug-ins share your own presets and never overwrite each
  other's.
- Every value is a parameter the DJ software can show and automate.
- A project stores the values themselves, so it sounds the same on a computer without that preset.

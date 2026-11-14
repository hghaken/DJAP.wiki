# Installation

## What you need

- Windows 10 or 11, 64-bit.
- **Two decks:** an audio interface with an ASIO® driver and at least 4 inputs and 4 outputs (two stereo pairs each
  way).
- **One channel** (Windows' own sound): any sound card, plus a virtual audio cable such as VAC (Virtual Audio Cable®;
  the free Lite version is enough) - see [[Windows sound]].

No other software is needed: the programs carry their own runtime.

## Installing

1. Download `DJAP-Setup-<version>.exe` from the [latest release](https://github.com/hghaken/DJAP/releases/latest).
   Each release also has a `.sha256` file to check the download.
2. Run it. The setup is **not signed**, so Windows SmartScreen may warn before the first run: choose *More info*, then
   *Run anyway*.
3. The setup checks the computer first: the Windows components DJAP uses, Media Foundation (missing on the "N"
   editions of Windows - only the command-line program needs it), a virtual audio cable, and the ASIO drivers it
   finds. It shows what it found before installing.
4. **Select Components:** *DJAP* (the program) and the *VST® plug-in for DJ software*. Both are chosen by default.
5. Options: a desktop shortcut, and *Start DJAP in the notification area when Windows starts* (can be changed later).

DJAP is installed in `C:\Program Files\DJAP`, the plug-in in `C:\Program Files\Common Files\VST3\DJAP\`.

## The first start

At the first start the **Setup window** opens: choose two decks or one channel, the audio API, the devices or
channel pairs, and press **Start audio**. DJAP always asks before it opens an ASIO driver.

DJAP lives in the **notification area** (system tray): closing the window hides it there while the audio goes on.
Right-click the icon or the main window for *Setup...*, *Health...*, *About DJAP...* and *Shutdown*.

## Updates

With the daily check on (the default), DJAP asks GitHub once a day whether a newer version exists and tells you - the
main window's title bar then says "update 0.1.382 available", for example. Nothing is downloaded until you click **Install update** in the About window; DJAP then checks the download against
GitHub's checksum, installs it and starts again with your settings. The plug-in shows new versions too, and opens the
download page.

## Removing

Windows *Settings > Apps > DJAP > Uninstall*. Your settings in `%APPDATA%\DJAP` are kept unless you choose to delete
them.

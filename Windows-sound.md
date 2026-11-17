# Windows sound (one channel)

Not a DJ? DJAP can process everything Windows plays - browser, music player, video, streams - so every source plays
at the same loudness. It takes the sound from a **virtual audio cable** and sends it, processed, to your speakers.

## Step by step

1. Install a virtual audio cable such as **VAC** (Virtual Audio Cable®; the free Lite version is enough). It adds a
   playback device (*Line 1*) and a recording device of the same name connected to it.
2. In Windows' sound settings (the **Sound settings** button in DJAP's Setup window opens them) make the cable's
   playback device the **default playback device**. All Windows sound now
   goes into the cable.
3. In DJAP's Setup window choose **Processing: One channel**, **Audio API: WASAPI**, as **Input** the cable's recording
   device and as **Output** your speakers or headphones.
4. **Start audio.**

With one channel, DJAP follows the Windows volume and mute (the volume keys and the taskbar slider) by default: the
volume moves DJAP's Volume faders, the mute silences the output - otherwise the volume keys would turn the cable down
and the leveller would turn it back up.

## With an ASIO interface as the output

Keep the ASIO interface for the output and take the input from the cable: **Audio API: ASIO**, **Deck inputs: WASAPI
devices**. The two devices run on separate clocks; DJAP corrects the drift between them with a small buffer (about
15-25 ms with Windows' default 10 ms input; less with a shorter **Input period**).

![The Setup window with ASIO output and virtual cables as the deck inputs](https://raw.githubusercontent.com/hghaken/DJAP/main/docs/images/setup-wasapi-input.png)

## The cable's settings

The cable runs on a timer of its own: *Ms per int* in VAC's Control Panel. Set it to **3** with DJAP's *Input
period* at Windows' 10 ms or 8 ms, and to **1** for 6, 5 or 4 ms. Set both ends of the cable to the same sample rate
as the output, 24 bit. The
[user manual, section 3.6](https://github.com/hghaken/DJAP/blob/main/docs/manual.md) shows every setting with
pictures.

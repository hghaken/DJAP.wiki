# Troubleshooting

| Problem | What to do |
|---|---|
| **No sound** | Is the audio started (Setup window)? Are the right input and output pairs or devices chosen? Do the In bars move? If In moves and Out does not, check the output route and the amplifier. |
| **"Open driver" fails** | Another program (DJ software) may hold the ASIO driver. Close it or use another interface. |
| **A device shows "(not found)"** | The saved device is not connected, or it was chosen under another API. Choose it again. |
| **The sound stops when a Bluetooth headset goes away** | Choose a **Fallback 1 output** in the Setup window (WASAPI, DirectSound, MME): DJAP first tries the headset again (*Try again for*, 1 minute by default), then plays on the fallback, and goes back when the headset returns. A **Fallback 2 output** takes over when fallback 1 is not there either, after its own *Try again for* (also 1 minute by default). |
| **Dropouts, crackles** | Look at the Health window: late periods? Raise the buffer size, close heavy programs, set Windows' power plan to high performance, use fewer MB Compressor bands. |
| **The volume keys do nothing** | Switch on "The outputs follow the Windows volume" in the Setup window: the keys then move the Volume faders. |
| **The sound pumps or breathes** | In a loudness preset of your own, set the compressor's *Side-chain high-pass* to 150 Hz (the shipped presets have it). Then lower the MB Compressor amount or the compressor ratio, lengthen their release, or choose a gentler loudness preset. |
| **The volume drifts up and down within a song** | Widen the leveller's *Window* (Leveller tab): inside it the gain rests. |
| **A soft intro takes too long to come up** | Shorten *Quiet wait* and *Release* on the Leveller tab. |
| **Quiet passages come up too much** | Lower the leveller's range or speed. |
| **Everything sounds too dull / too sharp** | Try another [[EQ]] (Bright, Warm), or lower the exciter / de-esser. |
| **SmartScreen warns about the setup** | The setup is not signed: *More info*, then *Run anyway*. Check the download against the release's `.sha256` file if you like. |
| **The DJ software does not list the plug-in** | Was *VST® plug-in for DJ software* chosen in the setup, for all users? Is `C:\Program Files\Common Files\VST3\DJAP\DJAP.vst3` there? Rescan the plug-ins and restart the DJ software; it must be 64-bit. |
| **The update failed** | The Setup window says why; `%TEMP%\DJAP-update\setup.log` has the setup's log. The setup can always be downloaded and run by hand. |
| **DJAP closed unexpectedly** | Start `DJAP.exe --diag report.txt` from a command prompt; when it happens again, the file helps to find the cause - attach it to an [issue](https://github.com/hghaken/DJAP/issues). |

More in the [user manual, chapter 14](https://github.com/hghaken/DJAP/blob/main/docs/manual.md).

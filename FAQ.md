# FAQ

**What is LUFS?**
Loudness Units relative to Full Scale: how loud music sounds, measured the way broadcasters do (ITU-R BS.1770 /
EBU R 128). Streaming services play at about -14 LUFS; club masters are often -10 to -6. DJAP's meters show it
live, and every loudness preset has a target in LUFS.

**Is it the same as a limiter or a normaliser?**
No. A normaliser changes the gain of a whole file; a limiter only catches peaks. DJAP's leveller follows the music
while it plays and brings each song to the target, slowly enough not to pump, and holds during fades and breaks. The
compressor, MB Compressor and limiter after it make the sound even and keep it under the ceiling.

**How much delay does it add?**
Only the limiter's look-ahead: 1.5 ms by default (0, 1.5, 2, 3 or 5 ms). No other stage looks ahead; the filters are
IIR. With an input from another clock (a virtual cable under an ASIO output) a small drift buffer comes on top, and
the Setup window shows it.

**Does it work with my DJ software?**
As a [[Plug-in]] in any 64-bit DJ software that loads VST®3 plug-ins, or as a separate program between the decks and
the mixer through an ASIO® interface (see [[DJ set-up]]).

**Does it cost anything?**
No. DJAP is free and open source (GPL-3.0-or-later): use it, share it, change it.

**Can DJAP play mono, for a mono sound system?**
Yes: tick **Mono** under the Volume faders of a deck (each deck has its own; in the plug-in's window too). Left and
right are mixed and both outputs carry the same sound; the loudness stays on target. Off (stereo) by default.

**Who made it?**
Written with the AI assistant Claude (Anthropic), implemented from public standards and papers (the sources are in
the technical manual), and improved with outside reviews by Grok (xAI). Every decision and measurement is recorded in
the [design document](https://github.com/hghaken/DJAP/blob/main/docs/design.md).

**Where do I report a bug or ask for a feature?**
In the [issues](https://github.com/hghaken/DJAP/issues). For a crash, attach the report of `DJAP.exe --diag
report.txt`.

**Is it safe for my ears and speakers?**
DJAP can make sound louder than its source. Start with the volume low, and never set levels that can damage hearing
or equipment. DJAP is provided as is, without warranty.

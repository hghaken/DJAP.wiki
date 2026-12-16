# Loudness presets

## Sounds

Each deck chooses a **sound** in the main window: a loudness preset and an EQ together under one name. Twelve are
shipped, named after the provincial capitals of the Netherlands. The output is the loudness preset's target; the EQ
changes the tone, not the loudness:

| Sound | Loudness preset | EQ | Output | For |
|---|---|---|---|---|
| **Leeuwarden** | DAB+ | Neutral | -23 LUFS | broadcast: wide dynamics, each song's own tone |
| **Den Haag** | Gentle | Warm | -18 LUFS | background music, dinner: calm, fuller and softer |
| **Middelburg** | Gentle | Quiet | -18 LUFS | music played softly: bass and highs added (too much at a normal volume) |
| **Haarlem** | Light | Vocal | -16 LUFS | speech and singing in front |
| **Maastricht** | Light | Oldies | -16 LUFS | old recordings of the 60s and 70s |
| **Assen** | Web Stream | Less mid | -16 LUFS | a stream or MP3 / AAC: no clipping, ceiling -2 dBTP |
| **Zwolle** | Medium | Auto | -14 LUFS | all-round: each song's tone evened out |
| **Lelystad** | Medium | Neutral | -14 LUFS | the plain middle (a new deck's sound) |
| **Arnhem** | FM Station | Bright | about -13 LUFS | the sound of FM radio |
| **Utrecht** | Loud | Bass+ | -12 LUFS | parties: dense, punchy, more bass |
| **'s-Hertogenbosch** | Loud | Warm | -12 LUFS | parties, warmer |
| **Groningen** | Very Loud | Bass+ | -10 LUFS | clubs: very dense, more bass |

For a mix from deck to deck, give both decks sounds of the same output: Zwolle to Groningen jumps 4 dB.

The deck's **Edit...** button opens the **Sound window**: the sound's loudness preset and EQ, each with its list and
an **Edit...** button for the loudness or EQ window, and *Save as*, *Rename*, *Delete* and *Reset sound*. A change is
heard at once on every deck playing the sound and saved at once; your own sounds are kept with your presets.

![The Sound window](https://raw.githubusercontent.com/hghaken/DJAP/main/docs/images/sound.jpg)

**Factory reset.** The Setup window's **Factory reset...** puts every loudness preset, EQ and sound back as shipped
and deletes your own; a deck on one of your own sounds goes to Lelystad. DJAP asks first, naming what will be deleted,
and keeps a copy of the settings file as it was (`DJAP-before-factory-reset.ini`, beside it). The audio settings, the
Volume faders, Mono and Bypass stay; the plug-in keeps its own settings - its Setup window has the same button for
them.

## The loudness window

A loudness preset holds the target loudness and every value of every stage. In the Sound window, **Edit...** beside
the loudness preset opens the loudness window with a tab per stage, a slider, value, reset button and explanation per
value, and *Save as*, *Rename*, *Delete* and *Reset*. A tab in orange holds values that differ from their reset values
(the EQ window's tabs too).
The **Compressor** tab also draws what its values do: the curve, the attack and release, the level and the reduction of
the last seconds and what the side chain hears, with the deck's music behind them. The round marks can be dragged.
The compressor's values are set in these graphs; the tab has no sliders. In the Level and curve graph the curve
lies over the music's level of the last seconds, and the threshold, the ratio and the make-up are dashed lines
across both, the knee the shaded band: drag a line or a mark up and down, or turn the mouse wheel over its name in
the graph's top line. The attack, the release and the side-chain high-pass are set in their own graphs: drag the
mark or turn the mouse wheel over the graph. A small arrow beside each value sets it back.

The **MB Compressor** tab works the same way: its bands lie over the music's spectrum - drag the splits left and
right and each band's gain up and down, set the number of bands with - and + - and a second graph shows what the
stage does to one band (down above, lift below, maximum lift, amount), with a dot for each band at this moment.

The **Leveller** tab too: its first graph shows the last 30 seconds - the music as it would come out without the
leveller, the leveller's gain and the level that comes out - with the range, the window, hold below and after silence
as level lines to drag up and down and the quiet wait as an upright line to drag left and right. Attack, release and
speed each have a small graph of an example (10 dB too loud, 10 dB too soft, 3 dB too loud) with an upright line for
the time it takes.

The **Noise** tab too: its bands lie over the music's spectrum, each with its level at this moment as a thick line
against the threshold's level line - drag the threshold up or down and the splits left or right, set 4 bands or 1
with the 1 | 4 toggle. A curve shows the gain a band gets against its level (the threshold, the depth as its floor, the ratio
as its slope), and two small graphs the attack (a band opening when the music comes back) and the hold and release
(the music stops).

The **De-esser**, **Stereo width** and **Limiter** tabs too. The De-esser shows the highs of the last 4 seconds
against its threshold (drag it), a reduction curve with its maximum and the frequency over the spectrum with the shelf
it turns down. Stereo width shows the width over the frequency - drag the width, the bass width and the split - with
a stereo picture and the side / mid and correlation of the last minute. The Limiter shows the peaks of the last 4
seconds with the ceiling (drag it; what it cut is orange), the release and peaks in -> out.

On all these tabs every line's name in the graphs carries its value ("Threshold +2.0 LU", "Range 12.0 dB"), so you
read the value where you drag it.

![The Leveller tab](https://raw.githubusercontent.com/hghaken/DJAP/main/docs/images/leveller.jpg)

![The Noise tab](https://raw.githubusercontent.com/hghaken/DJAP/main/docs/images/noise.jpg)

![The MB Compressor tab](https://raw.githubusercontent.com/hghaken/DJAP/main/docs/images/mbcompressor.jpg)

![The De-esser tab](https://raw.githubusercontent.com/hghaken/DJAP/main/docs/images/deesser.jpg)

![The Stereo width tab](https://raw.githubusercontent.com/hghaken/DJAP/main/docs/images/width.jpg)

![The Limiter tab](https://raw.githubusercontent.com/hghaken/DJAP/main/docs/images/limiter.jpg)

![The Compressor tab](https://raw.githubusercontent.com/hghaken/DJAP/main/docs/images/compressor.jpg)

A loudness preset of your own resets to the values it was saved with: right after *Save as* nothing is bold, a later
change is, and its reset button goes back to what was saved. Save it over itself (*Save as* with its own name) to make
the values of that moment its reset values. The same holds for an EQ of your own.

![The loudness window](https://raw.githubusercontent.com/hghaken/DJAP/main/docs/images/preset.jpg)

## The shipped loudness presets

| Loudness preset | Output | Character |
|---|---|---|
| **DAB+** | -23 LUFS | Digital radio the EBU R 128 way: the music keeps its dynamics. Quiet next to the others: turn the amplifier up. |
| **Gentle** | -18 LUFS | Easy listening: songs brought to one loudness slowly and gently, most of the dynamics stay. |
| **Light** | -16 LUFS | A little more even and present than Gentle, still natural. |
| **Web Stream** | -16 LUFS | Internet radio, podcasts, MP3 / AAC: like Light without clipping, ceiling -2 dBTP. |
| **Medium** | -14 LUFS | The usual loudness of streaming services: even and full without sounding squashed. A good start. |
| **FM Station** | about -13 LUFS | The sound of an FM station: fast, dense, full low end, hard clipping, highs held down. |
| **Loud** | -12 LUFS | Dense and punchy: for parties and noisy rooms. |
| **Very Loud** | -10 LUFS | Close to modern club masters: very dense and loud, little dynamics left. |

All have a limiter ceiling of -1.0 dBTP except Web Stream (-2.0 dBTP). In the lists they appear from the quietest to
the loudest.

## The stages

| Stage | What it does |
|---|---|
| **Leveller** | Slow automatic gain that brings each song to the target; holds during fades, breakdowns and short pauses; after 2 seconds of silence it keeps the gain it has (the "After silence" setting: hold by default, or 0 .. 15 dB), so a new song starts as calmly as the last one ended. Inside its *Window* (1 dB around the target; 0 .. 3 dB) the gain rests, so it does not follow every phrase of a song. |
| **Noise** | Noise reduction (off in every shipped preset): hiss, hum and rumble turned down in pauses and quiet passages, in 4 bands with adjustable splits (or 1); music above its threshold passes untouched. |
| **Compressor** | Wide-band, soft knee, threshold relative to the target: evens out the loud parts. The bass does not drive it (side-chain high-pass at 150 Hz), so a kick does not pull the rest of the mix down with every beat. |
| **MB Compressor** | Multiband (1-7 bands): each band compared with its own recent level. |
| **Bass enhancer, exciter, de-esser, stereo width** | Optional stages that shape the sound. |
| **Soft clipper** | Rounds off the highest peaks before the limiter (oversampled). |
| **Limiter** | Look-ahead true-peak limiter: the output never passes the ceiling. |

The [technical manual](https://github.com/hghaken/DJAP/blob/main/docs/technical.md) explains each stage, with formulas
and measurements; the [user manual, chapter 6](https://github.com/hghaken/DJAP/blob/main/docs/manual.md) lists every
value.

## Tips

- Start with **Medium**; go to **Gentle** for background music, **Loud** or **Very Loud** for loud rooms.
- **Pumping or breathing?** In a preset of your own, set the compressor's *Side-chain high-pass* to 150 Hz (the shipped presets have it; a preset saved before 2026-11-12 still has 80 Hz, where the kick pulls the whole mix down). Then lower the MB Compressor amount or the compressor ratio, or choose a gentler preset.
- **The volume drifts within a song?** Widen the leveller's *Window*.
- **Limiter working hard all the time?** Lower the input gain, the clipper drive or the target.
- **Hiss or hum in an old recording?** Switch on the **Noise** tab's noise reduction and raise its threshold until the
  bands fall under its line in the pauses but not while the music plays (or the meter panel's Noise row fills in the
  pauses only).

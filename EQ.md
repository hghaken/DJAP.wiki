# EQ

Besides its loudness preset each deck has an **EQ**: the tone of the music, kept apart from its loudness. The
leveller keeps the loudness on target, so an EQ changes the balance, not the volume.

![The spectrum window with the EQ as a curve](https://raw.githubusercontent.com/hghaken/DJAP/main/docs/images/spectrum.jpg)

## The shipped EQs

| EQ | Values | Use |
|---|---|---|
| **Neutral** | everything off | The tone as it is. |
| **Warm** | bass +3, low-mid -1, treble -1.5 dB | Fuller and softer; bright or thin mixes, long listening. |
| **Bass+** | bass +5 dB | More bass, the rest unchanged. |
| **Less mid** | low-mid -3, presence -1.5 dB | Cleaner, less boxy. |
| **Bright** | presence +2, treble +3 dB | Clearer and more open for dull recordings. |
| **Vocal** | bass -1, low-mid -2, presence +2.5 dB | Voices forward: speech, vocals, karaoke. |
| **Oldies** | auto tone 70 %, sub bass 20 %, bass +1, treble +1 dB | Thin, flat old recordings of the 60s and 70s. |
| **Auto** | auto tone 100 % | Each song pulled towards a well-balanced production, at every EQ point in use. |
| **Quiet** | contour 60 % | Listening at a low volume: deep bass and highs added. |

## How many EQ points: Bands

The EQ always has four points - bass, low-mid, presence and treble - and its **Bands** (in the EQ window's Tone tab,
behind the title) says how many more:

- **MB** (the default): one more for each band of the deck's MB Compressor over four - with **5 bands** in the
  loudness preset the **mid** (1 kHz) comes in, with **6** the **low** (180 Hz) too, with **7** the **high** (5 kHz)
  too.
- **4 to 10**: a count of the EQ's own, whatever the loudness preset has - 5 the mid, 6 the low, 7 the high, **8** the
  **air** (12 kHz), **9** the **body** (600 Hz), **10** the **upper-mid** (1.8 kHz).

The **-** and **+** beside the count (or the mouse wheel over it) give one point less or more; the count the MB
Compressor gives is MB again.

Each point is set like the four. One the count leaves out is hidden and silent but keeps its values, and comes back as
it was. The four stay where they are, so the shipped EQs - and every EQ saved before Bands existed, which reads as
MB - sound the same. More points add no delay.

## Changing an EQ

- **The spectrum window** (click the spectrum in the main window): the EQ as a curve with a point per tone
  section - drag a point to change its frequency and gain, double-click to reset. The MB Compressor bands can be dragged
  there too. Its *Averaging* list sets how calm or how quick the spectrum lines are (0.3 s by default).
- **The EQ window** (in the Sound window - a deck's *Edit...* in the main window - *Edit...* beside the EQ): *Save as*,
  *Rename*, *Delete*, *Reset*, a tab per part. The **Tone** tab is the EQ curve over the music's spectrum with a point
  per section: drag it left or right for its frequency, up or down for its gain - or drag one of its dashed lines,
  the upright one for the frequency alone, the level one for the gain alone. Each point's name shows its values. The **Auto tone** tab shows the
  corrections of the EQ the deck plays over the last minute with the maximum, the amount as a slope with the EQ points in use where they are
  now, and the time - drag the marks. The auto tone measures each song at ten frequencies (60 Hz to 16 kHz) and
  corrects every point in use at its own frequency, up to the maximum (treble and air half as much); neighbouring
  points share the correction where they overlap, so the song gets about what one point alone would give there. Sub
  bass and Contour have a slider. Which EQ a deck plays is part of its sound (see
  [Loudness presets](Loudness-presets)).

![The Tone tab](https://raw.githubusercontent.com/hghaken/DJAP/main/docs/images/colour.jpg)

![The Auto tone tab](https://raw.githubusercontent.com/hghaken/DJAP/main/docs/images/autotone.jpg)
- **The bass sliders:** bass level, enhancer, width and frequency.

Changes are heard at once and saved.

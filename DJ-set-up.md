# DJ set-up (two decks)

DJAP takes the two decks as separate stereo signals and gives back two processed stereo signals:

```
deck A source -> interface inputs 1-2 -> DJAP deck A -> interface outputs 1-2 -> mixer / amplifier
deck B source -> interface inputs 3-4 -> DJAP deck B -> interface outputs 3-4 -> mixer / amplifier
```

Any input pair and any output pair can be chosen per deck in the Setup window, as long as the two decks use
different output pairs.

![The Setup window](https://raw.githubusercontent.com/hghaken/DJAP/main/docs/images/setup.jpg)

## Step by step

1. Right-click the main window, *Setup...*
2. **Processing:** *Two decks*. **Audio API:** *ASIO*. Choose the **ASIO driver** of your interface.
3. **Deck A** and **Deck B**: their input and output pairs.
4. **Sample rate** (the music's: 44.1 or 48 kHz) and **buffer size** (the driver's preferred one is a good start).
5. **Start audio.** The In and Out bars of both decks move.
6. Choose a [[loudness preset|Loudness presets]] and a [[EQ]] per deck in the main window.

## Where to take the deck signals from

- **Before the channel fader and crossfader (pre-fader)** is best: the leveller settles on a song while you pre-listen,
  and your fader moves are not "corrected".
- **After the fader** also works: the leveller's hold rule keeps fades and cuts from being pumped up.

EQ kills and filter sweeps look like level changes to the leveller; deep cuts are caught by its hold rule. A slower
leveller (loudness window, *Leveller > Speed*) makes lighter EQ moves less noticeable.

## One ASIO driver, one program

An ASIO driver usually serves one program at a time. If your DJ software uses the same interface through ASIO, DJAP
may not be able to open it, or opening it may take the interface away from the DJ software. Use a second interface,
route the DJ software's deck outputs through the interface's own mixer software, or use the [[Plug-in]] inside the DJ
software instead.

## Latency and health

Only the limiter's look-ahead adds delay (1.5 ms by default; 0, 1.5, 2, 3 or 5 ms). The **Health** window
(right-click the main window, *Health...*) shows the total latency, how heavy the periods are, and any late periods
(dropouts), with line graphs of the last hour - among them *Timing*: how late the audio's periods began and
how fast Windows wakes a waiting thread (a latency monitor; high values point at a driver holding the processor). If there are late periods: raise
the buffer size, close heavy programs, or set Windows' power plan to high performance.

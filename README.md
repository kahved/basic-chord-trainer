# 🎸 Chord Flow

**English** · [Türkçe](README.tr.md)

**Practice changing guitar chords without losing the beat.** Choose your chords, set a tempo and follow the highlighted card while the metronome keeps time. Repeat a tricky sequence or shuffle the chords for a new challenge.

![Desktop practice view with four chord diagrams, the current chord highlighted and playback controls below](docs/images/en/practice.png)

## Features

- Build a pool of up to 14 chords and practice randomized sequences.
- Follow the built-in metronome and replay the same sequence until the transitions feel smooth.
- Practice offline on a phone or computer. No installation or account required.

Chord Flow opens in Turkish if your browser’s primary language is Turkish. Otherwise, it opens in English. Use **TR** or **EN** in settings to override that choice on future visits.

## First exercise: two chords in one minute

Download and extract the project, then open [index.html](index.html) in your browser. No server or internet connection is needed.

1. In **Chord pool**, leave only **Em** and **Am** selected. Set **Chords / round** to **2**.
2. Set the tempo to **60 BPM**, **Note** to **Half** and **Duration** to **1 min**. You’ll have two seconds per chord.
3. Press **Start**. After the countdown, play the highlighted chord. The metronome clicks once per second. Play each chord for two beats and switch when the next card lights up.
4. When the minute ends, press **Repeat** to play the same sequence again. If both chords ring out clearly, increase the tempo by 5 BPM.

## Practice on your phone

<table>
  <tr><th>Choose your chords and tempo</th><th>Collapse settings and play</th></tr>
  <tr>
    <td align="center"><img src="docs/images/en/settings.png" width="300" alt="Mobile practice settings in light mode with tempo, note, duration and chord pool controls"></td>
    <td align="center"><img src="docs/images/en/dark-mode.png" width="300" alt="Four-chord practice session in dark mode on a phone"></td>
  </tr>
</table>

Tap the **speaker** to adjust the volume. Open settings to switch between light and dark themes or change the interface language.

## Customize your session

| Setting | How it works |
| --- | --- |
| **BPM** | Choose a tempo from 30 to 240 beats per minute. |
| **Note** | Set how long to play each chord. The metronome clicks on every beat at the selected BPM. At 60 BPM, a whole note lasts 4 seconds, a half note 2 seconds, a quarter note 1 second and an eighth note half a second. |
| **Chords / round** | Choose 2–14 distinct chords per round. The app draws them from your pool at random and loops that order throughout the session. |
| **Accent the first beat** | A higher click sounds when the first chord of a round lands on a metronome beat. |
| **Accent chord changes** | A distinct click marks chord changes, including those between beats. If both accents coincide, the first-beat accent plays. |
| **Duration** | Practice for 30 seconds, 1, 2, 3, 5 or 10 minutes, or choose Unlimited. |

**Start** draws a new sequence. **Pause** lets you resume where you left off. After you press **Stop** or the timer runs out, **Repeat** reuses the last sequence.

## Chord catalog

Before starting a session, open **All Chords** to check a fingering. Tap a card to enlarge its diagram and tap again to close it.

| Major | C | D | E | F | G | A | B |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Minor** | Cm | Dm | Em | Fm | Gm | Am | Bm |

## Technical notes

The HTML, CSS and JavaScript live in a single `index.html` file. Chord diagrams use SVG and the metronome uses the Web Audio API. The browser stores manual language and theme preferences locally when storage is available.

To deploy with GitHub Pages, publish from the root (`/`) of the `main` branch. No build step is required. The `docs/images/` directory contains only documentation screenshots.

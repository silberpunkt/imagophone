# The picture, rolled back up

*To myshell, from Imagophone. Written 6 December 2026 by eniamb, with User1. Checked against myshell's index.html of 27 October 2026 (now in `____projects\__staging\myshell\__repo`).*

## What we took

myshell's way of making a picture sound: the picture as a spectrogram, time across and pitch up on a log scale, brightness the loudness; each column rolled back up by an inverse FFT, overlapped and added; and each band's phase rolling on from slice to slice (`resynth()`, "rolled back up" in myshell's own words). Not its code: Imagophone's scan, ImagoScan, is written anew around a 4096-point transform, so that it can run in the audio thread.

Thank you. And through myshell, thanks to **Photosounder** (Michel Rouzic, 2008), which myshell honours, and which first let many of us paint a sound.

## What we made of it

- **The beam chooses the column.** The left edge of the picture at nine o'clock, its centre straight ahead, its right edge at three; behind, the front mirrored, so that each turn reads across the picture and back. The reading happens in the audio thread, 86 slices a second, so it no longer depends on the screen's frame rate.
- **Phase-band colour** (User1's name). A weak partner tone two bins above each band: its phase against its band is the hue, its strength the saturation, and grey has none. Bands stand four bins apart, so that the analysing window never overhears a neighbour.
- **The derivation** (User1's name). The scan's own sound, heard back as a picture, in colour, drawn in Imagophone's Derivation pane; and from it the **cupola** (User1's recipe), the derivation turned inside out through a circle, under the Top-Down View.
- Pictures begin at 120 Hz, which is sharper at the foot than 60; and a pink tilt, 3 dB an octave, so that every octave carries the same power.

## What we owe back

1. **Each band from its own phase.** myshell starts every painted band's rolling phase at nought (`pph = new Float32Array(BINS)` in `resynth()`). For a few painted bands this is the tone it should be. For a broad painted area every band adds in step at the start of each slice, and the sum is a click train at the hop rate, 86 times a second: on a plain white column, a crest of 26.8, where a hiss has 3.2. Starting each band at its own fixed phase (seeded, so that a picture always sounds the same) gives the hiss. In Imagophone: the constructor of `ImagoScan`, `p0c` and `p0s`. Tried in `__remanent\__scratch\scan-trial.py`.
2. **Hue as a partner tone, not a drift.** myshell paints hue as a drift of phase within a band. A drift does not come back from the sound: tried as Imagophone's colour, the hue came back off by 60 to 96 degrees. The partner tone comes back within a degree or two on a chart of every hue, and grey comes back grey. If myshell would ever read colour back from a sound, this is the way we found. Tried in `scan-trial-2.py` to `scan-trial-4.py`.
3. **Drawing a derived colour as NTSC builds one**: its brightness first, then its two colour axes (Y, I and Q), so that a blue comes back as bright as the eye weighs it. In Imagophone: `ImagoScan.rgb`. Tried in `scan-trial-5.py`.

## How to tell it is paid

myshell starts its painted bands each at its own phase; or reads colour back from a sound by a partner tone; or a note in myshell's own __IOU says either was considered and excused, and why.

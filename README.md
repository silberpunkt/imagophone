# Imagophone

*A radioscope for the ear.*

**[Imagophone turns a picture into sound, so that a scene can be heard. One page, no install, no network.](https://silberpunkt.github.io/imagophone/)**

Open it on the web at [silberpunkt.github.io/imagophone](https://silberpunkt.github.io/imagophone/), or open `imagophone.html`, and press Play. A beam turns round you like a radar's sweep, and what it points at sings. It was made blind-first: every control has a name, the Status at the foot is never silent, and the page can speak for itself.

[![Imagophone in Night, the Colour Chart playing: the Top-Down View on its cupola, the Front-On View, the Derivation in every hue, and the Spectrogram](pictures/imagophone%2C%20the%20colour%20chart%20playing%20.png)](https://silberpunkt.github.io/imagophone/)

*The Colour Chart, playing. The Derivation pane is not the picture: it is the picture heard back out of the sound.*

> I tell you I hear these images.
>
> User1

## How a picture is sung

The beam reads a picture a column at a time. Turning from nine o'clock through straight ahead to three, it crosses the picture from left to right; behind you it crosses back, the picture mirrored. Each column sings from its foot, low, to its head, high, from 120 Hz to 8 kHz. Brightness is loudness.

Colour is carried too, by what User1 named **phase-band colour**: beside each tone, a weak partner tone a little above it. The partner's phase against its tone is the hue; its strength is the saturation; grey has no partner at all. To the ear a colour is a soft shimmer and grey is plain.

Because the colour is truly in the sound, it can be read back out. That reading is **the derivation**, and the page draws it as it plays. On a chart of every hue the hue came back within 1.3 degrees; on photographs, within 1 to 9. Turned inside out through a circle, the derivation becomes **the cupola** that lies under the Top-Down View.

A picture may be one of the eleven that come with the page, one of your own, the camera (World-Cam), or a film from your disk (Open Movie), read as a picture that changes.

> Right now it is saying WOW. WOW. WOW. WOW.
>
> User1, of a silent cartoon of robots, sung

## The page, as the frame sees it

```
+------------------------------------------------------------------------------+
| Imagophone  File Listen View Help   A radioscope    Day Dusk Night [::] [[]] |
+------------------------------------------------------------------------------+
| [ > Play [Hold] ]  [ Voice [Say Where] ]  Sweep Speed  Volume  Treble  Bass v|
+------------------------------------------------------------------------------+
| [+ Add Marker] [- Remove Marker]   Marker Colour (Blue)  Marker Shape (o)   v|
+-------------+----------------------------------------------+-----------------+
| Drawing     | . Top-Down View ----. . Front-On View ----.  | The Chosen      |
|  Views      | |    the beam, on   | |  the derivation,  |  |  Marker         |
|  Ground     | |    the cupola     | |  and the line     |  |  Blue Circle,   |
| Source      | '-------------------' '-------------------'  |  ahead, 932 Hz  |
|  the picons | . Derivation --- the picture, heard back . .  | The Beam       |
|  World-Cam  | |          across, and back                |  | ahead and right|
|  Open Movie | '-----------------------------------------'  |  0.50 turns a s |
| Voices      | . Spectrogram ------------ 60 Hz to 8 kHz .  | Sound Specifics |
| Speech      | |              the whole sound            |  |  four small     |
| Keep        | '-----------------------------------------'  |  graphs         |
|             | What This Is                                 |                 |
+-------------+----------------------------------------------+-----------------+
| * Playing the picture: Colour Chart.     188 spokes a turn . 49 frames a sec |
+------------------------------------------------------------------------------+
```

The frame is this house's Bureau-Banana: a Titlebar, bars that fold, a Middle of three columns around the one thing that scrolls, and a Status. `[ > Play [Hold] ]` is a cassette deck's nesting: Hold only means something while playing. Say Where works with or without Voice.

What the ear meets, in order: the title and menus; the sound controls, with Play first; the markers; the views; the Inspector; What This Is, reachable as a heading; the Status.

## Keys

Tab to the Top-Down View. There, and only there, single keys act, so that the keyboard always belongs to the control that has it.

| Key | What it does |
|---|---|
| Space | plays and stops |
| H | holds the beam where it is; what it points at sounds on |
| W | says where the brightest light and each marker are |
| V | turns the voice on and off |
| Arrows | move the chosen marker; with Shift, finely |
| [ and ] | choose another marker |
| + | adds a marker |
| Delete | removes the chosen one |

The menus open with Enter, and Escape closes them.

## Things worth trying

- **Begin with the Colour Chart**, slowly, to learn the colours. Then Villa Arnaz.
- **Raise the Sweep Speed.** Near certain speeds (18.75, 15.63, 13.39, 11.72 turns a second, and on down) a whole number of slices makes one turn, the picture stands nearly still in the sound, and it has a melody. The slider's thumb changes colour there.
- **Scan Only** hushes the markers, so that the picture alone is heard.
- **Open Movie.** A film's cuts and fades are heard as sweeps; flat cartoon colour sounds like an old arcade.
- **Save 9 Seconds** keeps what you hear as a WAV file.
- **Day, Dusk, Night.** In Day the graphs are turned and the pictures are left alone.

## What it keeps and sends

It sends nothing. Pictures, films and the camera stay on your machine. In the browser's own storage it keeps your settings, the lamp, and the last pictures you opened, so that they are there next time; the red cut on a remembered picture removes it.

## How it is made

One file, `imagophone.html`, with everything in it. The sound is made on the audio thread by a small engine, ImagoScan: a 4096-point inverse transform, a slice every 512 samples, at 48 kHz on every machine so that a picture sounds the same everywhere. For a live picture the frame is squared and read on the GPU where there is one (WebGL2), without the page waiting for it; add `#cpu` to the address to do it all on the page.

Villa Arnaz and the nine pictures beside it were drawn by Flux from User1's own prompts, overpainted with Wan's image-to-video, and chosen frame by frame. These are illustrations and depict no living person. The Colour Chart is drawn by the page itself.

## How far it has been tried

By its makers, in the kit's Chromium, and by User1 in LibreWolf, where it sounded at 60 frames a second and made a film's frame ready in about 6 ms. A test Firefox with no sound device could not be made to play, so Gecko rests on that one machine. It has not been tried on a phone, nor with a screen reader by someone who needs one; both matter most, and both are still to come.

Still to come as well: head-sync, where the sound turns as your head turns.

## IOU, and thanks

The picture scan is the way of myshell, this house's homage to **Photosounder** (Michel Rouzic, 2008). The voice is **Ecouter**'s, spoken as **Obelus** speaks it. Colour riding as a phase beside brightness is how NTSC television carried it. What this page owes back to each is written in [`__IOU`](__IOU), and who it stands on, in [ATTRIBUTION.md](ATTRIBUTION.md).

> Get out of the way of delight.
>
> User1, a rule of the house

## Licence

MIT; see [LICENSE](LICENSE), kept also as [License .txt](License%20.txt), word for word. Ecouter and Obelus keep their own licences, beside them.

*Made by User1 (silberpunkt) and Eniamb.*

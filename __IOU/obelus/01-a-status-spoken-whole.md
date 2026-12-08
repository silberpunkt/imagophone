# A status, spoken whole

*To Obelus, from Imagophone. Written 6 December 2026 by eniamb, with User1. Checked against obelus.html at d9e4771 (18 November 2026).*

## What we took

Obelus' way of speaking a sentence that is not on its line: `lay()`, word for word; the second thread, made from the page's own scripts so that it works from disk, and the page laying the sentence itself when no thread can be had; the reading of a sentence into words and stops, after `sayOut()`; the room after the voice (Resound, tamed: 170 Hz lifted 3 dB, 2 dB taken above 4.2 kHz, the short scattered return let in at 0.85); each voice's song as Obelus sets it (`SONG_HERE`, `SONG_REST`); and speed as the speed of a tape. With these, Ecouter as Obelus carries it, inline and whole: the rules, the Lexillogue, the voicebox, the phones, the gust, the AIU score, the chain, the score ring and the voices.

Thank you. Imagophone is for hearing a picture without seeing it. It needed a voice that is there in every browser, even one that offers no speech of its own; that runs beside a canvas drawn sixty times a second without stalling it; and whose sound is in our own hands, so that the picture can step back while it speaks. Obelus had already made all three.

## What we made of it

Imagophone speaks its Status line: short sentences, each taking the place of the last.

- **The newest wins.** A status is one utterance. When a newer one comes, the older stops, whether it is still being laid or already speaking.
- **The thread is given one sentence at a time, and only from the newest status.** Obelus' `sayOut()` hands its second thread each request as it comes. Here a sentence took about a second to lay (1 to 2 s on the workspace it was tried on), so with an arrow key held the newest status would wait behind the stale. Now the thread is given only the next sentence wanted, and a status that has been replaced is never laid at all (`feed()` and the `busy` flag).
- **A status is laid a sentence at a time,** and its first sentence plays while the next is laid, with a breath of 0.18 s between: Obelus' Gromit, laying track just ahead, brought to the one-off path (`flow()`).
- **Whole sentences are remembered,** as Obelus remembers single words, so a status said before ("Paused: silent.") is said again at once.
- **Numbers are said in words** ("1.25" as "one point two five"). The word reader takes letters only, so a number was silent.
- **The picture steps back while the voice speaks:** the sweep's master gain falls to 40 in the hundred, and returns when the voice is done.

## What we owe back

For Obelus' own one-off sentences, `sayOut()` and `sound()`, if they come to want it:

1. A remembered sentence, not only a remembered word: the key Obelus already makes for a single word, made for the whole sentence. In Imagophone: `sayEcouter()` and `heard()`.
2. The thread given one sentence at a time from the newest request, so that a run of requests never queues the stale ahead of the newest. In Imagophone: `feed()`. Obelus' line keeps its own order and does not need this; it is only for `sayOut()`.
3. Numbers said in words before the word reader sees them. In Imagophone: `numbersSaid()`. Ecouter's own text reader, as Formaston carries it, already says digits ("1.25" as "one", a stop, "two five"), so this may be better settled by Ecouter than by a page.

Nothing here is needed by Obelus today. It is written down because it was learned by using Obelus' work.

## How to tell it is paid

Obelus' `sayOut()` remembers a whole sentence, or gives its thread one request at a time, or says numbers; or a note in Obelus' own __IOU says any of these was considered and excused, and why.

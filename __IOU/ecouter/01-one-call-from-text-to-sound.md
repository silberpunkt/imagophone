# One call from text to sound

*To Ecouter, from Imagophone. Written 6 December 2026 by eniamb, with User1. Checked against Ecouter as Obelus carries it (obelus.html at d9e4771, 18 November 2026) and as Formaston carries it (ecouter.min.js and ecouter-score.min.js, copied from Ecouter on 27 November 2026). Not checked against Ecouter's own repository.*

## What we took

All of Ecouter, as Obelus carries it: the letter-to-sound rules, the Lexillogue, the voicebox, the phones, the gust, the chain and its house finish, the score ring and the voices. It is Imagophone's voice. Every status the page writes can now be spoken by Obelus, Arthur, Rudolf, Phillippe, Nuage, Lauren, Miria or Blando.

Thank you. A page that turns pictures into sound, for people who cannot see them, can now speak to them in every browser, from its own hands, without asking the browser for a voice it may not have.

## What we made of it

See the IOU to Obelus beside this one, [A status, spoken whole](../obelus/01-a-status-spoken-whole.md): a status line spoken a sentence at a time, the newest winning.

## What we owe back

A question more than a change. Three of the house's pages now turn a line of English into Ecouter's sound, and by two different ways:

- **Formaston:** `SCORE.as(SCORE.fromCodes(codes(text), { tune: 'conduction' }), name, {})`, then `SCORE.say(score, { voice: CHAIN.settings(CHAIN.PRESETS[CHAIN.HOUSE_NAME]) })`.
- **Obelus, and now Imagophone:** `VOICES.as(SCORE.read(words, punct), name, dials)`, then the house finish by hand: `ECOUTER.settings`, `wear`, `frames`, `ECOUTER.cache` cleared, `ECOUTER.make`, and the tail trimmed by 0.12 s.

We have not compared the two by ear, and they may not sound the same. One call, something like `say(text, { voice, tone, song, steady, finish })`, returning the sound at 16 kHz, would let the next page take Ecouter's voice in a line, and would settle which of the two ways is the house's. Ecouter's text reader already says digits; one call would carry that to every page too.

## How to tell it is paid

Ecouter offers one call from text to sound; or a note in Ecouter's own notes or __IOU says which of the two ways is the house's, or that this was considered and excused, and why.

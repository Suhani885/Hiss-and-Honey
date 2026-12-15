# Hiss & Honey

A one-page launch site for a single recorded straight to tape.

> **Fictional.** The artist, credits, lyrics, dates and cover art are all sample content.

## Run it

Needs Node 24 (`nvm install && nvm use` picks it up from `.nvmrc`).

```bash
npm install
npm run dev      # http://localhost:4321
npm run build    # static site in dist/
npm run preview  # serve the build
```

## What's on the page

- **Hero:** tap the cover and the cassette slides out of its case. A countdown turns into "Out now" on release day.
- **Listen:** a 30-second waveform player with lyrics that light up in time, and a YouTube visualiser that loads only when tapped.
- **Liner notes and credits:** a cassette case that flips over to show the facts, and credit cards that stack as you scroll.
- **Little moments:** a once-per-visit rewind intro, a spinning date badge, a scrolling tape ribbon, a hand-drawn sign-off, hearts on pre-save, a VU wall that follows the cursor and a hold-to-rewind button in the footer.


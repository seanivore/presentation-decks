# Presentation Decks

Two HTML slide decks that presented AI voice marketing research to a client in 2025. The research behind them is Case I in `seanivore/voice-mkt-sfa`.

## The Decks

  + **Deploying Effective Voice AI Sales Reps**, at `/ai-voice-sales-development`
    - The first deck. It focuses the findings on trust, pacing, pitch, and inflection.
    - It includes an audio demo, played with a native audio player.
  + **Implementing Bland AI Voice Marketing Research**, at `/implement-ai-voice-marketing`
    - The second deck. It turns the research into actionable advice: challenges and solutions, scripts for urgency, financial safety, and tech trust, voice modulation, bracket notation, and indexes by customer type and strategy type.

The root page, `/`, links both decks and the case-study pages.

## Run It Locally

No build step.

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000/`. Locally, open a deck by its file name, such as `http://localhost:8000/ai-voice-sales-development.html`.

## How It's Built

  - Static HTML and CSS, with the styles in `assets/css/`.
  - `assets/js/slideshow.js` moves between slides with the arrow keys, the on-screen arrows, or a swipe.
  - Hosted on Vercel with `cleanUrls`, so `/ai-voice-sales-development` serves `ai-voice-sales-development.html`.

## Status

Built in May 2025, and finished. Kept as a record of the work.

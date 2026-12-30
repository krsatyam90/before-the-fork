# Before the Fork

A rider reaches two metro exits just as the signal drops. What information should still be on the screen?

This browser prototype pairs a saved exit with a recognizable landmark. It also shows when to stop displaying directions. The example station is fictional.

![An exit cue after three minutes and a request to check signs after eleven](fork.svg)

## Try it

Open `index.html` and move the simulated trip from three to eleven minutes. The arrow disappears. Try a reported closure or a step-free route with unknown lift status to see how the guidance changes.

To save a personal reminder across page reloads, run

```sh
python -m http.server 8080 --bind 127.0.0.1
```

Open [the local page](http://127.0.0.1:8080), enter an exit and landmark, and save the note. It stays in this browser and expires after ten minutes. The app has no live station, closure or lift data.

## How I’d evaluate it

I’d compare the saved cue with a screenshot and measure how often first-time riders choose a suitable exit on their first attempt. I’d also track backtracking and requests for help. The ten-minute cutoff is a hypothesis that needs field testing.

Run `node test.cjs` for the simulated states and reminder expiry. Run `python planning.py` for the illustrative sample-size calculation. The calculation uses assumed rates.

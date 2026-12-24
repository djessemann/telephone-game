# telephone sketch

A pass-the-device drawing and guessing game for one device and a room full of people.

Play: https://djessemann.github.io/telephone-game/

For 2 to 10 players on one device. Before each game you pick the number of players, turns per player and time per turn. With 2 players the game writes the first prompt.

On a phone or iPad, use "Add to Home Screen" to install it. It runs full screen and works offline after the first visit.

## Files

- `index.html` — the whole game (one self-contained file)
- `manifest.webmanifest`, `icons/` — home screen app setup
- `sw.js` — offline support (bump `VERSION` in it when you change files)
- `fonts/` — Archivo and Archivo Black, hosted locally so they work offline

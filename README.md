# The Lantern of Eldoria

An original, small 2D story-adventure browser game. Built with HTML, CSS and the Canvas 2D API; no build step or runtime dependency is required.

## Run locally

1. Extract the project folder.
2. Open `index.html` in a modern browser, or serve the folder with any static HTTP server (for example `python3 -m http.server 8000`).
3. Visit `http://localhost:8000`.

## Controls

- Move: `←` / `→` or `A` / `D`
- Interact / talk: `E`
- Pause / resume: `Esc` or the Pause button
- Touch: on-screen left, right and interact controls

Collect the three glowing fragments, then reach the ancient shrine on the right side of the forest. Speak with Mira, the forest keeper, to learn the story and your objective.

## Project structure

- `index.html` — semantic game shell, menus, dialogue, HUD and touch controls
- `styles.css` — responsive interface and visual styling
- `game.js` — movement, world state, proximity checks, drawing and input

## Art and audio provenance

All game-world visuals are original procedural Canvas drawings and CSS. Short sound cues are synthesized with the Web Audio API after user interaction. No third-party character art, music, logos, or commercial game assets are included. Google Fonts are optional remote typography; generic sans-serif and serif fallbacks are provided.

## Verification notes

The game includes a read-only `window.__GAME_TEST__.getState()` adapter for smoke testing. No network service, account, save server, or multiplayer backend is required in this initial version. Browser-specific and real-device touch testing should still be performed before release.

# Carom

Carom is a neon top-down paddle duel. Curve the ball with moving paddle hits and bank it through rotating obstacles.

## Run

`npm install` then `npm run dev`

Build the static production site with `npm run build`; it is written to `dist/`.

## Controls

- Solo: `W` / `S` (or arrows) move the left paddle.
- Versus: player one uses `W` / `S`; player two uses arrow keys.
- `P` or `Esc`: pause. `M`: mute. Backtick: diagnostic overlay.
- Menus: arrows or `W` / `S`, then `Enter` / `Space`.

The browser console also exposes `window.__carom`, a deterministic stepping and automation API for testing scenarios.

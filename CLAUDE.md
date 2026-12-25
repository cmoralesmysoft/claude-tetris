# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

No build, lint, package manager, or test suite. Nothing to install.

- Run: open `index.html` directly, or serve the folder statically (e.g. `python3 -m http.server 8000`, then `http://localhost:8000`). The README lists more options.
- Verify changes: reload the page in a browser and play. There are no automated tests, so a single-test command does not exist.

## Architecture

Vanilla JS Tetris, three files with no modules and no external dependencies:

- `index.html` defines the DOM the script depends on: `<canvas id="board">` (300×600), `<canvas id="next-canvas">`, the `#score`, `#lines`, `#level` spans, and the `#overlay` / `#restart-btn` pause/game-over overlay. `game.js` looks these up by ID at load time, so renaming an ID breaks the game silently.
- `style.css` holds the dark theme and overlay styles only. No logic.
- `game.js` (~300 lines, loaded last, wrapped in `'use strict'`) holds all state and logic as module-level `let`s (`board`, `current`, `next`, `score`, `lines`, `level`, `dropInterval`, etc.). `init()` resets everything and is also the restart handler.

Key coupling to keep in mind:

- **Board values double as color indices.** Cells hold `0` (empty) or the piece type `1`–`7`, and `COLORS[type]` gives the color. Piece `type` also indexes `PIECES`.
- **Canvas size is hardcoded in two places.** `COLS`/`ROWS`/`BLOCK` in `game.js` must match the `width`/`height` attributes in `index.html`.
- **Game loop is `requestAnimationFrame`-driven.** `loop(ts)` accumulates `dt` and gravity-drops the piece once `dropAccum >= dropInterval`. Every frame it calls `draw()`, which redraws the whole canvas (grid, locked board, ghost, current piece). Pause cancels the animation frame; resume calls `loop` directly.
- **Piece lifecycle:** `spawn()` promotes `next` to `current` and checks collision; a collision there calls `endGame()`. Locking goes `lockPiece()` → `merge()` → `clearLines()` → `spawn()`. Hard drop, soft drop, and gravity all converge on `lockPiece()`.
- **Collision is the single source of truth.** `collide(shape, ox, oy)` handles walls, floor, and locked cells. Movement, rotation (`tryRotate` with kicks `[0, -1, 1, -2, 2]`), ghost (`ghostY`), and gravity all go through it.
- **Scoring and level:** line clears score `LINE_SCORES[n] × level` using the level before that clear. Level then becomes `floor(lines / 10) + 1`, and `dropInterval = max(100, 1000 − (level − 1) × 90)`. Hard drop adds 2 per row, soft drop 1 per row.
- **Input:** one `keydown` listener. `KeyP` toggles pause and always works. Other keys are ignored while paused or game over. Space calls `preventDefault` to avoid page scroll.

## Language

The UI strings, README, and overlay text are in Spanish. Keep new user-facing text in Spanish to match. Code identifiers and comments are in English.

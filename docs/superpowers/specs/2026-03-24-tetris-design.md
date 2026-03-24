# Tetris — מלך האריות: Design Spec
**Date:** 2026-03-24
**Status:** Approved

---

## Overview

A browser-based Tetris clone built as a single HTML file, styled with a Lion King / African savanna aesthetic. The project is intended as a learning exercise for getting familiar with Claude Code.

---

## Technology

- **Stack:** Single HTML file — HTML + CSS + JavaScript (no frameworks, no build step)
- **Rendering:** HTML5 Canvas
- **Storage:** localStorage (high score persistence)
- **File:** `משחקים/tetris.html`

---

## Visual Design

### Color Palette — Lion King Theme
| Element | Color | Description |
|---------|-------|-------------|
| Page background | `#1a0a00` | Dark savanna night |
| Game board bg | `#2d1500` | Deep brown |
| Title / headings | `#f5a623` | Sunset gold |
| UI text | `#ffd700` | Gold |
| Ghost piece | `rgba(255,200,50,0.2)` | Faint gold shadow |
| Tetromino I | `#e8a020` | Warm amber |
| Tetromino O | `#f5c842` | Bright gold |
| Tetromino T | `#c0392b` | Deep red |
| Tetromino S | `#e67e22` | Orange |
| Tetromino Z | `#8b1a00` | Burnt sienna |
| Tetromino J | `#6e3b00` | Dark brown |
| Tetromino L | `#d4a017` | Ochre |

### Layout
```
┌─────────────────────────────────┐
│         TETRIS - מלך האריות      │
├──────────────────┬──────────────┤
│                  │  NEXT PIECE  │
│   Game Board     │  ──────────  │
│   10 × 20        │  SCORE       │
│   (300×600px)    │  LEVEL       │
│                  │  LINES       │
│                  │  ──────────  │
│                  │  HIGH SCORE  │
│                  │  ──────────  │
│                  │  [START]     │
│                  │  [PAUSE]     │
└──────────────────┴──────────────┘
         ← → ↓ ↑ / Space
```
- Board canvas: 300×600px (30px cell size, 10 cols × 20 rows)
- Side panel: 150px wide
- Font: monospace / pixel-style system font

---

## Game Logic

### Game Loop
- Driven by `requestAnimationFrame`
- Gravity tick interval starts at 800ms (Level 1), decreases 15% per level
- Each tick: attempt to move piece down → if blocked, lock piece → check lines → spawn next piece

### Tetrominoes
7 standard pieces (I, O, T, S, Z, J, L) defined as 4×4 rotation matrices. Each has a unique savanna color.

### Collision Detection
- Boundary checks (left, right, bottom walls)
- Board cell occupancy checks
- Used for: movement, rotation, locking, spawn validation

### Line Clearing
- Detect fully filled rows after piece lock
- Remove filled rows, shift everything above down
- Update line count → check for level up (every 10 lines)

### Game Over
- Triggered when a newly spawned piece immediately collides
- Animation: rows collapse downward one by one, from top to bottom

### Ghost Piece
- Calculated by projecting the current piece straight down until collision
- Rendered as a semi-transparent version of the piece

---

## Scoring (NES Standard)

| Lines Cleared | Points |
|---------------|--------|
| 1 | 100 × level |
| 2 | 300 × level |
| 3 | 500 × level |
| 4 (Tetris!) | 800 × level |

Soft drop (↓): +1 per cell
Hard drop (Space): +2 per cell

---

## Controls

| Key | Action |
|-----|--------|
| `←` | Move left |
| `→` | Move right |
| `↑` | Rotate clockwise |
| `↓` | Soft drop (faster fall) |
| `Space` | Hard drop (instant) |
| `P` | Pause / Resume |

---

## Features

- **Next piece preview** — shown in side panel
- **Score / Level / Lines** — displayed live in side panel
- **High score** — persisted in `localStorage`, shown in side panel
- **Pause** — freezes game loop, shows overlay
- **Game Over animation** — rows collapse downward one by one, top to bottom
- **Ghost piece** — faint shadow showing landing position

---

## Code Structure

All code lives in `tetris.html`, organized into clearly commented sections:

1. **HTML structure** — canvas element + side panel DOM
2. **CSS styles** — Lion King palette, layout, animations
3. **CONSTANTS** — board dimensions, cell size, colors, scoring table
4. **GAME STATE** — single state object: `{ board, currentPiece, nextPiece, score, level, lines, highScore, status }`
5. **TETROMINOES** — 7 piece definitions with rotation matrices and colors
6. **BOARD LOGIC** — `isValid()`, `lockPiece()`, `clearLines()`
7. **PIECE LOGIC** — `spawnPiece()`, `movePiece()`, `rotatePiece()`, `hardDrop()`
8. **RENDERING** — `drawBoard()`, `drawPiece()`, `drawGhost()`, `drawUI()`, `drawNextPiece()`
9. **INPUT HANDLER** — `keydown` event listener
10. **GAME LOOP** — `requestAnimationFrame` loop with delta-time gravity
11. **INIT** — `startGame()`, `pauseGame()`, `resetGame()`

**Design principle:** Each function has one clear responsibility. All mutable state lives in one object — easy to read and debug.

---

## File Structure

```
משחקים/
└── tetris.html
```

No dependencies. Open in any browser to play.

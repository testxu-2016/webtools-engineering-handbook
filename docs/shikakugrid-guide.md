# ShikakuGrid Documentation: Daily Shikaku Puzzle

This engineering handbook chapter documents reproducible client-side workflows for [Shikaku](https://en.wikipedia.org/wiki/Shikaku) using [ShikakuGrid](https://shikakugrid.online/).

## Overview

Play a free daily 7×7 Shikaku puzzle online, practice unlimited 5×5–15×15 grids, check 2×2–10×10 boards in the solver, or print US Letter & A4 PDFs.

## Functional Specification

| Component | Resource Link | Technical Focus |
| --- | --- | --- |
| Core Workspace | [ShikakuGrid](https://shikakugrid.online/) | Daily Shikaku Puzzle |
| Dedicated Workflow A | [Shikaku Solver](https://shikakugrid.online/puzzle-solver) | Free online Shikaku solver for 2×2 to 10×10 grids. Verify unique solutions, detect multiple or invalid layouts, and chec |
| Dedicated Workflow B | [Daily Shikaku Puzzle](https://shikakugrid.online/puzzles/2026-11-28) | Play ShikakuGrid Daily Edition #001 (2026-11-28): a verified unique-solution 7×7 Shikaku logic puzzle with 8 clues, hint |
| Reference Standard | [Shikaku (Wikipedia)](https://en.wikipedia.org/wiki/Shikaku) | Domain terminology and baseline concepts |

## Key Capabilities & Edge Cases

### 1. One clue. One rectangle.

Place a rectangle to use Undo. Undo a move to use Redo.

### 2. Shikaku rules

Drag between opposite corners, or tap both corners. Each rectangle must contain exactly one number and cover that many squares. A 4 can fit in a 2×2 square. Fill the whole grid without gaps or overlaps.

### 3. What is Shikaku?

Loading the puzzle. If the board stays inactive, reload this page.

### 4. How to play Shikaku in 60 seconds

ShikakuGrid is a free browser-based daily Shikaku puzzle platform—play today’s 7×7 board above, practice unlimited grids, verify custom boards in the solver, or print paper worksheets with zero sign-up.

## Operational Notes

- **Focused execution (Shikaku Solver):** Enter one row per line. Separate cells with spaces or commas. Use a dot or 0 for an empty cell. The clues must add up to the grid area.
- **Verification & comparison (Daily Shikaku Puzzle):** Place a rectangle to use Undo. Undo a move to use Redo.
- **Reproducibility:** Always capture a baseline pass on [ShikakuGrid](https://shikakugrid.online/) before tweaking secondary sliders, units, or export presets.

---
*Part of the Web Tools Engineering Handbook — independent browser-side documentation for [ShikakuGrid](https://shikakugrid.online/).*

# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the project

Open `tictactoe.html` directly in any browser — no build step, server, or dependencies required.

## Git workflow

**After every piece of work — no exceptions — commit and push to GitHub.** This ensures we never lose progress and can always revert to a working state.

Commit frequently: after adding a feature, fixing a bug, updating a file, or making any meaningful change. Do not batch multiple unrelated changes into one commit.

```bash
git add <file>
git commit -m "short imperative summary

Optional longer explanation if needed."
git push
```

Remote: `https://github.com/marcomontelongo-star/tic-tac-toe`

Commit message rules:
- Use the imperative mood: "Add AI opponent" not "Added AI opponent"
- First line max 72 characters
- Describe *what* changed and *why*, not *how*

## Architecture

The entire project is a single self-contained file (`tictactoe.html`) with three sections:

- **CSS** (lines 7–93): Dark-themed UI. Color palette uses `#1a1a2e` background, `#e94560` for X/accent, `#a8dadc` for O. The `.win` class highlights winning cells.
- **HTML** (lines 95–119): Static board of 9 `.cell` divs addressed by `data-i` index (0–8, row-major). Score display and a reset button.
- **JavaScript** (lines 121–181): Vanilla JS, no frameworks.
  - `board` — flat 9-element array holding `'X'`, `'O'`, or `''`.
  - `WINS` — hardcoded array of all 8 winning index triples.
  - `init()` — resets state and clears the DOM.
  - `checkWin()` — iterates `WINS` and returns the winning triple or `null`.
  - Click handler on each cell drives the full game loop: place mark → check win → check draw → swap player.
  - `score` object (`{X, O, D}`) persists across games until page reload.

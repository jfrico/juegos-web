# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository

**GitHub:** https://github.com/jfrico/juegos-web
**Remote:** HTTPS only — SSH host key verification fails on this machine.

## Git workflow

Every change must be committed and pushed:

```bash
git add <files>
git commit -m "descriptive message"
git push
```

Use clean, specific commit messages describing what was added and why. Default branch is `master`.

## Project structure

This is a collection of standalone browser games — each game is a single self-contained HTML file with no build step, no dependencies, and no server required. Open any file directly in a browser.

| File | Game |
|------|------|
| `tictactoe.html` | Tic Tac Toe — 2 player, score tracking |
| `ahorcado.html` | Hangman (El Ahorcado) — Spanish words, physical keyboard support |
| `serpientes_escaleras.html` | Snakes & Ladders — canvas board, animated pieces, 2 players |

## Architecture pattern

Each game follows the same pattern:
- **Single HTML file** — markup, `<style>`, and `<script>` all inline
- **No frameworks or libraries** — vanilla HTML/CSS/JS only
- **Canvas** for games requiring drawn graphics (serpientes_escaleras.html uses `CanvasRenderingContext2D`)
- **DOM manipulation** for simpler games (tictactoe, ahorcado)

When adding a new game, follow this pattern: one `.html` file, self-contained, no external assets.

## Design system

All games share a consistent visual theme:
- Background: `#1a1a2e` (dark navy)
- Primary accent: `#e94560` (red-pink)
- Secondary accent: `#a8dadc` (light blue)
- Card/panel background: `#16213e`
- Font: `'Segoe UI', sans-serif`

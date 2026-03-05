# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a single-file, vanilla HTML/CSS/JS web app — a two-player Tic Tac Toe game. There is no build system, package manager, or dependencies.

## Running the App

```bash
open index.html
```

## Architecture

Everything lives in `index.html`:
- **HTML**: Static 3×3 grid of `.cell` divs, a score display, and a status line.
- **CSS**: Dark-themed UI with hover/win highlight states, all inline in `<style>`.
- **JS**: Game logic inline in `<script>` — board state is a 9-element array, win detection checks against a static `WINS` constant (all 8 winning lines), and scores persist in a `scores` object across rounds.

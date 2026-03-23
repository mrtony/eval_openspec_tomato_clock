# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Pomodoro Timer — a minimalist, zero-dependency web timer built as a single `index.html` file (HTML + inline CSS + JS). No build tools, no package manager, no framework.

## Development

Open `index.html` directly in a browser. No build or install step required.

## Architecture

The entire app lives in `index.html` (~645 lines):

- **State**: Single `state` object holds all app state (mode, timeRemaining, totalTime, isRunning, completedCount, cycleCount, settings)
- **Timer**: `setInterval` at 250ms with `Date.now()` time-diff calculation (not fixed-interval decrement) for accuracy even when browser throttles background tabs
- **Rendering**: Direct DOM manipulation via `render()` function; no virtual DOM
- **Theming**: CSS custom properties (`--accent`, `--accent-dim`) swapped in JS; `transition: 0.5s` handles smooth color changes between work (red `#e74c3c`) and break (green `#2ecc71`)
- **Progress ring**: SVG `<circle>` with `stroke-dashoffset` proportional to remaining time
- **Audio**: Web Audio API `OscillatorNode` synthesizes a 4-note chime (C5→E5→G5→C6); `AudioContext` initialized on first user click to satisfy autoplay policies
- **Notifications**: Browser Notification API with in-page toast fallback
- **Persistence**: `localStorage` stores custom durations and today's completed count; auto-resets on date change

## OpenSpec Workflow

This project uses **OpenSpec** with the `spec-driven` schema for structured change management.

**Config**: `openspec/config.yaml`

**Main specs** (`openspec/specs/`):
- `timer-core` — countdown, start/pause/reset, auto-switch, long break every 4
- `timer-ui` — large display, SVG progress ring, red/green themes, fullscreen layout
- `timer-notifications` — Web Audio chime, Notification API, in-page fallback
- `timer-settings` — custom durations, today's count, localStorage persistence

**Common workflow**:
1. `/opsx:propose <description>` — create change with all artifacts
2. `/opsx:apply` — implement tasks
3. `/opsx:verify` — validate implementation against specs
4. `/opsx:sync` — sync delta specs to main specs
5. `/opsx:archive` — archive completed change

**Archived changes**: `openspec/changes/archive/`

## Git Conventions

- Conventional commits (`feat:`, `fix:`, `chore:`, etc.)
- Working branch: `master`

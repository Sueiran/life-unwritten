# Life Unwritten (此生何解)

> Life has no standard answer; every choice leaves an echo.

A browser-based life simulation game about wealth, relationships, and personal growth. Configure your starting point, navigate major life decisions, and watch how financial compounding, housing, companionship, and growth choices shape your path to age 90.

## Features

- **Configurable starting parameters**: Choose your starting age, assets, annual after-tax income, annual expenses, and financial independence goal mode (dynamic `25 × annual expenses` or custom inflation-adjusted target).
- **Rich life narrative & state tracking**: Branching choices across education, career, cities, housing, relationships, family, and personal growth, with ink-wash visuals, choice-specific transitions, and actual score previews.
- **Grounded financial engine**: Uses an inflation- and growth-adjusted annual compounding model with debt interest, bankruptcy checks, financial independence detection, and 300-path baseline Monte Carlo comparisons.
- **Local saves, rewind & replay**: Progress is saved automatically in browser `localStorage`. Rewind to a past decision, replay the same life with its original choices, start over from the same seed, or share a replay code/link.
- **Offline single-file build**: Play directly from `game/standalone.html` with no server, account, or installation required.

## Quick Start

### Play Offline

Open `game/standalone.html` directly in Chrome or Safari. No dependencies or internet connection required.

### Run the Web App Locally

```sh
npm ci
npm run dev
```

Build the production bundle (automatically syncs `game/` into `public/life-unwritten.html`, runs TypeScript checks, and builds into `dist/`):

```sh
npm run build
```

## Development & Testing

```sh
npm test             # Run Vitest and standalone game tests
npm run test:game    # Run standalone game regression tests
npm run build:game   # Rebuild game/standalone.html and sync public/life-unwritten.html
```

## Project Structure

- `game/` — Core game source (`index.html`, `app.js`, `style.css`, `finance.js`, `finance-source/`, assets, tests, and standalone builder).
- `game/standalone.html` — Ready-to-open single-file offline build.
- `public/life-unwritten.html` — Synced build served by the React/Vite shell.
- `src/App.tsx` — Web app entry embedding the game via same-origin iframe.
- `scripts/sync-integrated-game.cjs` — Rebuilds `game/standalone.html` and copies it to `public/life-unwritten.html`.
- `docs/INTEGRATED-GAME.md` — Integration overview and sync notes.

Detailed gameplay rules and financial formulas are documented in [game/README.md](game/README.md) (in Chinese).

## Privacy & Notes

- This is a simulation game for entertainment and reflection only, not financial advice.
- All saves and ending collections are stored locally in your browser.
- Share/replay codes contain the starting parameters, random seed, and choice history.

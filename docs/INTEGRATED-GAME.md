# Life Unwritten: Integrated Entry

The React/Vite app embeds the standalone game built from `game/` via a same-origin iframe, without reimplementing simulation logic.

- **Current source**: `game/` (offline entry: `game/standalone.html`).
- **Web app entry**: `src/App.tsx`, rendering `public/life-unwritten.html`.
- **Sync pipeline**: `predev` and `prebuild` run `scripts/sync-integrated-game.cjs` to rebuild `game/standalone.html` and copy it to `public/life-unwritten.html`.
- **Source of truth**: Financial formulas, simulation rules, and story logic live in `game/README.md`, `game/finance-source/`, and `game/app.js`.
- **Storage**: Saves and ending collections are stored locally in the browser (`localStorage`). The same-origin iframe shares the host origin's storage.
- **Parallel universes**: Monte Carlo baselines use the no-event financial engine across 300 paths and are not predictions of story-driven lives.

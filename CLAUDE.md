# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

- `npm start` — dev server at http://localhost:3000
- `npm test` — Jest/RTL in watch mode. Single test: `npm test -- --testPathPattern=App.test` or press `t`/`p` in the watcher. Non-watch: `CI=true npm test`.
- `npm run build` — production build into `build/`
- `npm run deploy` — runs `predeploy` (build) then `gh-pages -d build`, publishing to the `gh-pages` branch. The live site is hosted at the `homepage` URL in `package.json` (`https://samu1311.github.io/Pokedex`).

There is no separate lint script; ESLint runs as part of `react-scripts start`/`build` via the `react-app` config in `package.json`.

Note: `src/App.test.js` is the default CRA test and looks for "learn react" text that does not exist in the app, so it will fail until replaced.

## Architecture

Create React App (react-scripts 5.0.1) single-page app with three routes wired in `src/index.js` using **HashRouter** (required for GitHub Pages hosting under a project subpath):

- `/` → `Components/Main.js` — Pokédex browser
- `/legends` → `Components/Legends.js` — legendary-only list
- `/about` → `Components/About.js` — static info
- `Components/Header.js` renders above all routes.

### Data flow (Main → Pokedex → PokeInfo)

`Main.js` is the data owner for the main page:
1. On mount, fetches `/pokemon?limit=1000` from PokéAPI, then issues one follow-up request per result in `Promise.all` to get full records. Everything is held in `allPokeData`.
2. Filtering (by `selectedType` and debounced `searchTerm`, 500 ms debounce) and pagination (`POKEMON_PER_PAGE = 24`) are done **client-side** against `allPokeData` in a second `useEffect`. The `Next` button is only shown when the current page is full, so there is no total-count pagination.
3. `Pokedex.js` renders a grid of cards. It also applies its own `searchTerm.toLowerCase()` filter on top of the already-filtered `allPokemon` prop — be aware of this double filter when changing search behavior.
4. Clicking a card sets `selectedPoke` in `Main`, which mounts `PokeInfo.js` as a modal. `PokeInfo` then fetches species data and follows `evolution_chain.url` for the Evolutions tab, and lazily fetches move details (first 10) when the Moves tab opens.

`Legends.js` is independent: it fetches every species (limit=1000), filters `is_legendary`, and for each match makes two more requests. This page has no pagination and is intentionally slow on first load.

### Type colors

`Components/Colors.js` is the single source of truth for type → hex color. It uses CommonJS with dual exports:

```js
module.exports = type => colors[type] || '#777';  // default export: lookup function
module.exports.colors = colors;                    // named export: raw map
```

Consumers import via `import { colors } from './Colors'` and index with `colors[typeName]`. Keep both exports when editing.

### Deployment specifics

- `homepage` in `package.json` sets the CRA public path; changing the repo name or GH Pages URL requires updating this field.
- `HashRouter` is used (not `BrowserRouter`) so deep links work on GitHub Pages without server-side rewrites. Do not switch routers without also configuring a 404 fallback.
- Sprite and artwork images are loaded directly from `raw.githubusercontent.com/PokeAPI/sprites/...` by Pokémon ID, not from PokéAPI JSON responses.

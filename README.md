# Aegis of Ages

A browser real-time strategy game built with TypeScript, Vite, and Three.js, pairing a deterministic fixed-point integer simulation with procedural 3D graphics, an inline-SVG RTS HUD, procedural Web Audio synthesis, and skirmish AI opponents.

## Overview

The simulation core (`src/sim/`) runs completely headless in plain Node or the browser at a fixed `TICK_RATE = 20` Hz using `FP_ONE = 1024` integer fixed-point coordinates. `eslint.config.js` enforces determinism guards in `src/sim/**` and `src/bots/**` (forbidding `Date`, `Date.now`, `Math.random`, and `performance.now`), ensuring identical seeds and command logs yield identical 32-bit state hashes.

### Implemented Features

- **Two asymmetric civilizations (`src/sim/data/civs.ts`):** **English** and **French**, each with unique bonuses, unique units (`longbowman`, `royal_knight`, `arbaletrier`), and 6 age-up landmarks (2 per age transition).
- **Deterministic map & pathfinding (`src/sim/map/`):** Seeded terrain generation across `tiny` (80), `small` (112), `medium` (144), `large` (176), and `huge` (208) tile maps with `grassland`, `dry`, and `forest` presets, mirrored starting bases, stealth forests, resources, relics, sacred sites, and deterministic A\* pathfinding with owner-aware gates.
- **Economy, ages & systems (`src/sim/systems/`):** 9 simulation systems (`build`, `combat`, `fog`, `gather`, `movement`, `production`, `religion`, `trade`, `victory`) covering 18 unit definitions, 33 building definitions (including landmarks, walls, gates, keeps, and wonder), 48 technologies, 4 resources (`food`, `wood`, `gold`, `stone`), 200 population cap, relics, sacred sites, trade routes, fog of war, and 3 victory conditions (`Landmarks`, `Sacred Sites`, `Wonder`, plus elimination).
- **Skirmish AI (`src/bots/bot.ts`):** Multi-difficulty bot (`Easy`, `Intermediate`, `Hard`) managing villager distribution, farms, housing, age-up landmarks, counter-aware army composition, raid defense, and sacred-site pressure.
- **3D renderer, HUD & audio (`src/render/`, `src/ui/`, `src/audio/`):** Instanced WebGL2 Three.js renderer with procedural low-poly models and canvas textures, live minimap, classic bottom command-bar HUD, skirmish lobby, and Web Audio procedural sound synthesis (zero external media assets).
- **Automation & headless verification (`src/game/api.ts`, `scripts/headless-match.ts`):** `window.__game` and `window.__aegis` runtime APIs plus a standalone Node headless match runner.

See [`docs/SPEC.md`](docs/SPEC.md), [`docs/PROGRESS.md`](docs/PROGRESS.md), and [`docs/research/`](docs/research/) for full specifications and balance notes.

## Repository Structure

```text
├── docs/
│   ├── SPEC.md                     # Single source of truth for implemented unit/building/tech values
│   ├── PROGRESS.md                 # Development status, verified invariants, and known limitations
│   └── research/                   # Sourced AoE IV reference tables (units, buildings, combat, economy, etc.)
├── scripts/
│   └── headless-match.ts           # Headless Node match runner (`pnpm sim:headless`)
├── src/
│   ├── main.ts                     # App shell, lobby boot, resize handling, and window.__aegis
│   ├── audio/audio.ts              # Procedural Web Audio cues driven by state changes
│   ├── bots/bot.ts                 # Skirmish AI controller (Easy / Intermediate / Hard)
│   ├── game/                       # GameSession, InputController, SimulatedPlayer, window.__game API
│   ├── render/                     # Three.js renderer, procedural models, textures, terrain mesh, minimap
│   ├── sim/                        # Deterministic 20 Hz fixed-point engine (data, map, systems, world)
│   └── ui/                         # Skirmish menu and AoE-style HUD
├── tests/
│   ├── unit/                       # Vitest unit & full bot-match tests (`sim.test.ts`, `match.test.ts`)
│   └── e2e/                        # Playwright acceptance tests (golden path, shell, gameplay, match, pixels)
├── wrangler.jsonc                  # Cloudflare Workers static assets configuration (`./dist`)
└── .github/workflows/ci.yml        # pnpm CI: lint, typecheck, unit, build, deploy, and Playwright E2E
```

## Prerequisites & Installation

- Node.js 22+ (used in CI) and `pnpm` (v11.9.0; `pnpm-workspace.yaml` configures `allowBuilds` for `esbuild` and `workerd`)

```bash
pnpm install --frozen-lockfile
```

## Scripts & Usage

| Command | Description |
|---|---|
| `pnpm dev` | Start Vite dev server on port `5173` |
| `pnpm build` | Run `tsc -b` and build production bundle to `dist/` |
| `pnpm preview` | Preview the production build locally |
| `pnpm lint` | Run ESLint (with determinism rules on `src/sim/**` and `src/bots/**`) |
| `pnpm typecheck` | Run TypeScript type checks (`tsc -b --noEmit false --dry` or `tsc -p tsconfig.json --noEmit`) |
| `pnpm test` | Run all Vitest tests (`vitest run`) |
| `pnpm test:unit` | Run unit tests in `tests/unit` |
| `pnpm sim:headless` | Run a headless deterministic match in Node |
| `pnpm test:e2e` | Run Playwright E2E tests |
| `pnpm deploy` | Deploy `./dist` to Cloudflare Workers via `wrangler deploy` |

### Headless Simulation Runner

Run a headless match in Node with no DOM (`scripts/headless-match.ts`):

```bash
pnpm sim:headless -- --seed 42 --ticks 6000 --players 4 --victory landmarks
```

Supported flags: `--seed <n>`, `--ticks <n>`, `--players <n>`, `--size <tiny|small|medium|large|huge>`, `--victory <landmarks|sacred|wonder>`, `--quiet`.

### Playwright E2E

`playwright.config.ts` defaults `BASE_URL` to `https://aegis-of-ages.guhcostan.workers.dev`. To run against a local preview build instead:

```bash
pnpm build
pnpm preview --port 4173 --strictPort &
BASE_URL=http://localhost:4173 pnpm test:e2e
```

## Controls

Defined in `src/game/input.ts`, `src/game/session.ts`, and `src/ui/menu.ts`:

- **Selection & orders:** Left-click selects (`Shift` adds/toggles); left-drag box-selects; double-click selects all units of the same type; right-click issues contextual orders (move, attack, gather, garrison, relic) or places a pending building; `Shift` + right-click queues orders.
- **Camera:** `WASD`, arrow keys, screen-edge panning, or middle-mouse drag pans; mouse wheel zooms; `Q` / `E` rotates 45°; `Home` centers on your home base.
- **Hotkeys:**
  - `H`: Select / cycle Town Centers
  - `.`: Select next idle villager
  - `A`: Arm attack-move (then right-click target)
  - `S`: Stop selected units
  - `G` / `B`: Gather / build-menu hint
  - `Ctrl + 0..9` / `0..9`: Assign / recall control groups (`Shift` adds)
  - `Delete` / `Backspace`: Delete owned selection
  - `Escape`: Cancel pending build / disarm attack-move
  - Command card grid: `Q W E R / A S D / Z X C V F`

## Deployment (Cloudflare Workers)

`wrangler.jsonc` serves `./dist` as static assets with SPA fallback (`not_found_handling: "single-page-application"`).

In `.github/workflows/ci.yml`, pushes to `main` deploy automatically via `npx wrangler deploy` when `CLOUDFLARE_API_TOKEN` (and `CLOUDFLARE_ACCOUNT_ID`) are configured as repository secrets, and warn/skip deployment if the token is unset.

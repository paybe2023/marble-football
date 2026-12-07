# Marble Football — Tournament Generator

A physics-based marble football game that generates and plays full tournaments in the browser. National teams — represented by marbles in their flag colours — race, bounce and score their way through group stages and knockout brackets, with live presentation, commentary-style labels and built-in match recording.

Built with **Phaser 3** and **Vite**, with no paid APIs and no backend required for the production build.

![Stack](https://img.shields.io/badge/Phaser-3.90-blue) ![Vite](https://img.shields.io/badge/Vite-7-purple) ![JavaScript](https://img.shields.io/badge/JavaScript-ES%20Modules-yellow)

**▶ [Play the live demo](https://marblle-footbal.pages.dev/)** — the full tournament generator running in your browser, no install needed.

## Features

- **Tournament generator** — create tournaments from built-in presets or custom setups, with group stages, brackets and stage labels
- **Real physics matches** — marbles play in a 1920×1080 arena with configurable gravity, restitution and friction; first to the target score wins (default: 5)
- **National teams** — teams with flags and official colour palettes (the bundled example is a FIFA World Cup Group G: France, Senegal, Iraq, Norway), 2 active marbles per team
- **Broadcast-style presentation** — tournament presentation layer, stage labels and an audio mixer for a TV-match feel
- **Built-in recording** — record matches directly in the browser and export them for social media:
  - MP4/H.264 where the browser's MediaRecorder supports it natively
  - A genuine WebM recovery download on other browsers (never a renamed file)
  - An optional local conversion server (ffmpeg) for native MP4 conversion during development
- **Fully static production build** — deploy `dist/` anywhere; no Node server, localhost process or conversion backend required in production

## Used in production

Marble Football powers the marble football videos on the [Arshia YouTube channel](https://m.youtube.com/@arshia.channel) (@arshia.channel). Its 5 tournament videos earned **7,329 views — about 98% of the channel's 7,478 total views** (as of 6 December 2026):

- FIFA World Cup Marble Football | 8-Team Tournament — 2,045 views
- 1962 World Cup Replayed with Marbles — 2,005 views
- 1966 World Cup Replayed with Marbles — 1,251 views
- 1950 FIFA World Cup Marble Football Tournament — 1,164 views
- 1954 World Cup Replayed with Marbles — 864 views

For comparison, the channel's non-marble videos earned only 12–65 views each.

## Tech stack

| Part | Technology |
| --- | --- |
| Game engine | Phaser 3.90 |
| Build tool / dev server | Vite 7 |
| Language | JavaScript (ES Modules) |
| Recording / conversion | MediaRecorder, ffmpeg / ffprobe |
| Tests | Node.js built-in test runner (`node --test`) |
| Package manager | pnpm (lockfile included) |

## Quick start

```bash
pnpm install
pnpm dev        # dev server on http://127.0.0.1 (Vite)
```

Other scripts:

```bash
pnpm build      # production build into dist/
pnpm start      # serve the production build locally on port 4173
pnpm test       # run the test suite
```

## How it works

Match behaviour is driven by a single frozen config in `src/config.js` — tournament name, stage, target score, marbles per team, respawn timing, physics values, arena dimensions and the team list. Tournament flow (setup, constraints, presets, controller and presentation) is split into focused modules under `src/`, so new formats and team sets can be added without touching the match engine.

## Project structure

```text
.
├── index.html                  # Entry page — "Marble Football — Tournament Generator"
├── src/
│   ├── main.js                 # Game bootstrap and match scene
│   ├── config.js               # Match configuration (teams, physics, arena)
│   ├── team-data.js            # National team data
│   ├── tournament-*.js         # Setup, config, presets, constraints,
│   │                           # controller and presentation
│   ├── match-controller.js     # Match flow
│   ├── match-state.js          # Match state
│   ├── goal-detection.js       # Goal detection
│   ├── audio-mixer.js          # Audio mixing
│   ├── media-runtime.js        # Media / recording runtime
│   ├── mp4-converter.js        # MP4 conversion (client side)
│   └── recording-controller.js # Recording control
├── conversion-server.mjs       # Local ffmpeg conversion endpoint (dev)
├── server.mjs                  # Static server for the production build
├── test/                       # Node test suite (tournament, flags, goals,
│                               # match state, media runtime, presets…)
└── DEPLOYMENT.md               # Deployment guide
```

## Deployment

**Live demo:** [marblle-footbal.pages.dev](https://marblle-footbal.pages.dev/) — deployed on Cloudflare Pages.

Run `pnpm build` and publish the generated `dist/` directory:

- **Cloudflare Pages** — build command `npm run build`, output directory `dist`
- **Netlify** — build command `npm run build`, publish directory `dist`
- **Vercel** — framework preset Vite, build command `npm run build`, output directory `dist`

HTTPS is required by browsers for reliable media capture outside localhost. See [DEPLOYMENT.md](DEPLOYMENT.md) for details.

## Tests

The `test/` folder covers tournament logic, bracket presentation, flag resolution, goal detection, match state, media runtime, presets, stage labels and tournament constraints:

```bash
pnpm test
```

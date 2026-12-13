# CONTEXT.md — Project Context

> Background a future session needs but can't infer from code alone.
> Companion docs: `CLAUDE.md` (commands/architecture) · `PLAN.md` (roadmap) · `MEMORY.md` (dated decisions/lessons).

## What this is

A fresh Three.js canvas project started as an empty folder (`coding-project-folder`), scaffolded into a minimal playable starter, and published to GitHub. It is **not yet the real app** — the next step is defining and building that app (see `PLAN.md` Vision/Open questions). Treat the current rotating cube as a placeholder proving the render/serve loop works.

## Environment (important — shapes every tooling choice)

- **Device/OS:** Android via Termux + proot Linux. Project path: `/mnt/sdcard/coding-project-folder` (alias seen as `/storage/emulated/0/coding-project-folder`).
- **Node:** >= 18, ESM everywhere (`"type": "module"`).
- **GitHub:** account `8BitMainframe`, repo `8BitMainframe/threejs-canvas-starter` (public). `gh 2.107.0` available; auth via device flow (manual code entry at github.com/login/device — no clipboard utility installed).
- **Git quirks:**
  - Fresh repos hit `fatal: detected dubious ownership` → `git config --global --add safe.directory /mnt/sdcard/coding-project-folder`.
  - Default branch is currently `master` (git's built-in default in this setup). Renaming to `main` is a Phase 4 nicety, not starter scope.

## Why no Vite / bundler (the big constraint)

npm installs that create **bin symlinks fail** on this shared-storage filesystem:

```
npm error EACCES: permission denied, symlink '../nanoid/bin/nanoid.cjs' -> '.../node_modules/.bin/nanoid'
```

Vite (and many CLIs) depend on `.bin` symlinks, so `npm install -D vite` breaks mid-install. Consequences baked into the starter:

- **No bundler.** Browser resolves `three` via an **import map** in `index.html` → `/node_modules/three/build/three.module.js`.
- **Hand-rolled static server** (`server.js`, zero deps) instead of `vite dev`.
- If a future task needs a bundler, first solve/prove the symlink problem (e.g. install/run from internal Termux storage and copy/sync output, or use a symlink-free tool) — don't just add Vite and assume it works.

## Why the starter looks like this

- Goal was the smallest thing that runs Three.js in a canvas: one cube, lights, grid, resize handler, `requestAnimationFrame` loop.
- `pixelRatio` capped at 2 and sizes driven by `window.innerWidth/Height` — sensible defaults for a full-screen canvas on varied devices.
- Everything flat at repo root (`main.js`, `style.css`, `server.js`) on purpose: zero structure to refactor *from* once the real app concept lands (see `PLAN.md` Phase 1).

## Standing decisions (detail in `MEMORY.md`)

1. Import map over bundler (environment constraint above).
2. Zero-dependency Node static server for dev; not production infrastructure.
3. `node_modules/` and `.autohand/` gitignored from the first push; only 8 source/config files tracked initially.
4. Public GitHub repo from day one.

## Things that are deliberately absent

- No test runner, linter, formatter, or CI.
- No `src/` layout, TypeScript, framework, backend, or asset pipeline.
- No persistence (localStorage/server) — nothing to persist yet.
- No production build/deploy config.

Each absence is a Phase 2/3 decision in `PLAN.md`, not an oversight to "fix" unprompted.

## How to work in this repo

1. Read `PLAN.md` (where are we / what's next) and `MEMORY.md` (what we learned).
2. Run `npm start`, confirm the scene at http://localhost:5173 before editing.
3. Make the smallest change that moves the current phase forward; update `CLAUDE.md` if commands/architecture changed.
4. Commit with a short message (`init:`, `feat:`, `fix:` …); keep `node_modules/` out of git.

# PLAN.md — Roadmap & Task Plan

> Living plan for turning this Three.js starter into the actual app.
> Update checkboxes as work lands; move finished items to `MEMORY.md` with a date.
> Companion docs: `CLAUDE.md` (how the code works today) · `CONTEXT.md` (constraints) · `MEMORY.md` (decisions/lessons).

## Vision

- **What we're building:** _TBD — define the actual app here (one sentence + target user)._
- **Success looks like:** _TBD — e.g. "a playable/shareable Three.js scene at a public URL"._
- **Non-goals (for now):** _TBD — e.g. backend/accounts/multiplayer until the client is solid._

## Current state (baseline)

- [x] Three.js canvas starter (`main.js` cube + grid, resize, animation loop)
- [x] Zero-dependency static server (`server.js`, port 5173)
- [x] Import-map wiring for `three` (no bundler)
- [x] GitHub repo: https://github.com/8BitMainframe/threejs-canvas-starter
- [x] Project docs scaffolded (`CLAUDE.md`, `CONTEXT.md`, `MEMORY.md`, `README.md`, `AGENTS.md`)
- [ ] App concept defined (see Vision above)

## Phase 1 — Structure the real app

Goal: move from throwaway cube demo to a maintainable shape, without adding a build step prematurely.

- [ ] Decide app concept, scene contents, and interactions (write it under Vision)
- [ ] Split `main.js` into modules under `src/` as needed (e.g. scene/camera/renderer setup, objects, loop) — keep `index.html` entry + import map working
- [ ] Add real scene content: replace/remove demo cube + grid
- [ ] Input handling (mouse/touch/keyboard) for the app's core interaction — placeholder until concept is set
- [ ] Asset strategy: procedural vs. loaded models/textures (note: everything under project root is served statically)

Exit criteria: `npm start` serves the real (early) app; `CLAUDE.md` architecture section updated to match.

## Phase 2 — Core features

Fill in once Phase 1 concept is defined. Suggested buckets (rename/remove freely):

- [ ] _Core interaction / gameplay / visualization feature 1_
- [ ] _Core interaction / gameplay / visualization feature 2_
- [ ] UI overlay/HUD if needed (DOM over canvas; keep `style.css` as the home for it)
- [ ] State persistence if needed (localStorage first; no backend until justified)

Exit criteria: primary user flow works end-to-end on desktop + mobile viewport.

## Phase 3 — Quality & tooling

Only add what the app now actually needs — and validate on this device first (see `CONTEXT.md`: bin-symlink installs fail here).

- [ ] Decide on test approach (e.g. lightweight headless checks vs. a framework) — none exists today
- [ ] Lint/format config if the codebase grows past a few files
- [ ] Revisit bundler question (Vite etc.) only with a workaround for the symlink constraint, or document why import maps stay
- [ ] Performance pass: pixel-ratio cap, resize handling, geometry/material reuse

Exit criteria: documented commands in `CLAUDE.md`; `npm start` still works.

## Phase 4 — Ship

- [ ] Production serving decision (static host for `index.html`/`main.js`/`style.css`/`src/` + bundled-or-CDN `three`)
- [ ] README screenshots/demo link; final `CLAUDE.md`/`CONTEXT.md` refresh
- [ ] Rename default branch `master` → `main` if desired (repo + local together)

## Open questions

1. What is the app? (concept, audience, core interaction) — blocks Phase 1 details.
2. Desktop-only, mobile-first, or both?
3. Any persistence/backend needs, or pure client-side?
4. Must it build/deploy somewhere specific?

## Parking lot

- Ideas/snippets that don't fit a phase yet. Add freely; promote into a phase when ready.

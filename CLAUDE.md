# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

`threejs-canvas-starter` — minimal Three.js (WebGL) canvas starter, intended to grow into the actual app. Currently a single rotating cube on a `<canvas>`, served by a zero-dependency Node static server with no bundler / framework / test runner.

- Repo: https://github.com/8BitMainframe/threejs-canvas-starter (`8BitMainframe/threejs-canvas-starter`)
- Stack: Three.js `^0.187.0` (via import map), vanilla ES modules, Node >= 18
- Entry points: `index.html` → `main.js` (browser), `server.js` (dev server)
- Related docs: `PLAN.md` (roadmap), `CONTEXT.md` (why things are the way they are), `MEMORY.md` (decision log), `README.md` (human quickstart)

## Commands

Run from the project root (`/mnt/sdcard/coding-project-folder`).

```bash
npm start          # static server at http://localhost:5173 (server.js)
npm run dev        # same as npm start
node server.js     # direct; optional port: node server.js 8080
PORT=8080 npm start
```

- Open `http://localhost:5173` in a browser. The app **must** be served over `http://` — ES modules + import maps do not work from `file://`.
- There is **no** `npm test` or `npm run build` yet. Do not document/invoke them as if they exist. If adding tooling, first read the filesystem constraint in `CONTEXT.md` (symlinks fail here — Vite-style installs break).
- Install deps with `npm install three` only. Before committing, `node_modules/` must stay gitignored.

## Architecture

Flat, single-page, no build step:

| File | Role |
|---|---|
| `index.html` | Shell: `<canvas id="canvas">`, `style.css`, `<script type="importmap">` mapping `three` → `/node_modules/three/build/three.module.js`, then `<script type="module" src="main.js">`. |
| `main.js` | All app code (today): `Scene` (bg `0x111111`), `PerspectiveCamera` (45°, pos `0,2,5`), `WebGLRenderer` (`antialias`, pixelRatio capped at 2), ambient + directional lights, one blue `MeshStandardMaterial` cube + `GridHelper`, `resize` handler, `requestAnimationFrame` loop rotating the cube. No modules/classes yet — split into `src/` only when the real app needs it (see `PLAN.md` Phase 1). |
| `style.css` | Reset margins, full-viewport `#canvas` (`100vw/100vh`, `display:block`), black body bg. |
| `server.js` | Zero-dep `node:http` static server: serves project root, directory-traversal guard (`403` outside root after stripping leading `../`), MIME map, `cache-control: no-cache`, port from argv > `PORT` > `5173`. Not a production server. |
| `package.json` | `type: module`, `private: true`, scripts `start`/`dev` → `node server.js`, dep `three`. |

Data flow: browser loads `index.html` → import map resolves `three` from `node_modules` → `main.js` builds scene and renders every frame. No API calls, no state persistence, no assets.

## Conventions for future work

- Keep the zero-build property unless there's a concrete need: plain ES modules + import map first. Any bundler/dev-server change must be validated on this device (see `CONTEXT.md`).
- Naming: keep `index.html` / `main.js` / `style.css` entry names stable when moving code into `src/`; update the import map + `<script>` tag together.
- When adding files under `node_modules`-served paths, remember the static server serves the whole root and only blocks traversal outside it.
- Update docs with code changes: behavior → `CLAUDE.md` + `README.md`; roadmap/scope → `PLAN.md`; environment gotchas → `CONTEXT.md`; decisions/lessons → `MEMORY.md` (dated entry).

## Gotchas

- **Symlink installs fail on this filesystem** (`EACCES` on `node_modules/.bin/*`): tools that symlink bins (Vite, many CLIs) will not install/run here. That's why there's no Vite — see `CONTEXT.md` and `MEMORY.md`.
- **Git ownership**: fresh repos here trigger `dubious ownership`; add `git config --global --add safe.directory /mnt/sdcard/coding-project-folder` once.
- **First-commit hazard**: never `git add -A` before a `.gitignore` exists, or `node_modules/` (1000+ files) gets committed. `.gitignore` already covers `node_modules/`, `.autohand/`, env/logs/build output — keep it.
- `gh` device login needs a browser at https://github.com/login/device; the one-time code printed in the terminal must be entered manually (no clipboard tool here).

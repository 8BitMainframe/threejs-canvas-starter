# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Minimal Three.js canvas project — a modern WebGL 3D scene renderer built with Three.js (r158+) and served locally with a static Node.js server. All-in-one starter structure with no build tools or frameworks.

Source lives at `main.js`, `style.css`, `index.html`, with simple Node server (`server.js`). Node >= 18, ESM (`"type": "module"`).

## Commands

All run from the project root:

| Command | Purpose |
|---|---|
| `npm start` / `npm run dev` | Start static server at `http://localhost:5173` (`server.js`). |
| `npm test` | Not implemented (test infrastructure not included). |
| `npm run build` | Not implemented (build system not included). |

Open `http://localhost:5173` in a browser to view the Three.js scene.

## Architecture

### Client
- `index.html` — minimal HTML skeleton with `<canvas id="canvas">`, module script, and **import map** mapping `three` to `/node_modules/three/build/three.module.js`.
- `style.css` — centered canvas with full viewport, black background.
- `main.js` — creates Three.js scene: camera (Perspective, position 0,2,5), renderer (WebGL, resizes with window), scene (dark gray background), single blue rotating cube + grid helper.
- `main.js` structure: imports Three.js via import map, sets up scene/camera/renderer, adds ambient/directional lights, creates rotating mesh, starts animation loop with `requestAnimationFrame`.

### Server
- `server.js` — Node static file server (no external dependencies):
  - Serves all project files from root directory (including `node_modules/three` via import map)
  - Sets correct MIME types, cache headers, and CORS safety
  - Runs on port 5173 by default (configurable via CLI arg or `PORT` env var)

### Build / Runtime
- Pure ESM modules — no bundler, transpiler, or build step required
- Development workflow: edit files → save → refresh browser (no hot reload)
- Three.js loaded via import map from local `node_modules`
- Server runs Node.js directly — no npm packages beyond standard library

## Gotchas / Limitations

- No test infrastructure included — this is a minimal starter, not a testbed
- No build or bundling system — Three.js loaded via import map from local install
- No framework — vanilla JS/Three.js only
- Server runs from project root — serves all files directly, no virtualization
- CORS: server allows all origins by default — suitable for local dev only

## Design Constraints

- All files are served statically from the same origin — no AJAX/cross-origin requests
- Three.js loaded via import map from local `node_modules/three/build/three.module.js`
- Browser support: modern browsers with WebGL 2.0 support (all current browsers)
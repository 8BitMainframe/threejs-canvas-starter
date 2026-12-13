# threejs-canvas-starter

Minimal [Three.js](https://threejs.org) canvas project — a rotating cube rendered with WebGL, served by a zero-dependency Node static server. No bundler, no framework, no build step. This is a starter to grow the real app from (see [`PLAN.md`](PLAN.md)).

**Repo:** https://github.com/8BitMainframe/threejs-canvas-starter

## Quickstart

Requires Node >= 18.

```bash
npm install   # installs three (the only dependency)
npm start     # static server → http://localhost:5173
```

Open http://localhost:5173 in a browser. You'll see a blue cube rotating over a grid. Edit `main.js`, save, refresh the page to see changes.

## Commands

| Command | What it does |
|---|---|
| `npm start` / `npm run dev` | Serve the project at `http://localhost:5173` (`server.js`) |
| `node server.js 8080` | Same server on a custom port (`PORT=8080 npm start` also works) |

There is no test suite or production build yet — see [`PLAN.md`](PLAN.md) Phase 3/4.

## Project layout

```
index.html   Page shell: <canvas>, import map for `three`, loads main.js
main.js      Three.js scene: camera, renderer, lights, cube + grid, animation loop
style.css    Full-viewport canvas styles
server.js    Zero-dependency static file server (dev only)
```

## How Three.js is loaded

No bundler: `index.html` contains an import map mapping `three` to the locally installed ESM build (`node_modules/three/build/three.module.js`), and `main.js` does `import * as THREE from 'three'`. The static server serves everything from the project root, including `node_modules`.

> Why not Vite? On the development device (Android/shared storage), npm can't create the bin symlinks Vite needs, so installs fail. Details in [`CONTEXT.md`](CONTEXT.md).

## Docs

| File | For |
|---|---|
| [`CLAUDE.md`](CLAUDE.md) | AI coding agents: commands, architecture, gotchas |
| [`AGENTS.md`](AGENTS.md) | Other AI agents: pointer to the doc set |
| [`PLAN.md`](PLAN.md) | Roadmap and task checklist |
| [`CONTEXT.md`](CONTEXT.md) | Background, environment constraints, rationale |
| [`MEMORY.md`](MEMORY.md) | Dated decision/lesson log |

## License

Private starter (`"private": true` in `package.json`). Add a license when publishing for real.

# MEMORY.md — Project Memory / Decision Log

> Append-only log of decisions, lessons, and session outcomes future sessions should not have to rediscover.
> Newest first. Format per entry: `## YYYY-MM-DD — Title`, then **Decision/Outcome**, **Why**, **Applies to**.
> (This is the repo's project memory. Prefer updating this file over scattering notes elsewhere.)

## 2026-12-13 — Scaffold project docs

- **Outcome:** Added `PLAN.md`, `CONTEXT.md`, `MEMORY.md` (this file), `README.md`, `AGENTS.md`; rewrote `CLAUDE.md` to reference them and match the installed `three` version/commands.
- **Why:** User asked to scaffold the doc set before building the actual app, so future sessions start oriented.
- **Applies to:** All future work — keep the set current; see "How to update" at the bottom.

## 2026-12-13 — GitHub repo created

- **Outcome:** Local git repo initialized and pushed to https://github.com/8BitMainframe/threejs-canvas-starter (public, default branch `master`, first commit `b7085a6` — 8 files).
- **Why:** User request ("create a github repo for this project"); `gh` device login completed by user.
- **Applies to:** Pushes/pulls; branch rename to `main` still open (Phase 4 in `PLAN.md`).

## 2026-12-13 — `.gitignore` fixed an oversized first commit

- **Outcome:** First `git add -A` commit accidentally included `node_modules/` + `.autohand/` (1287 files). Removed with `git rm -r --cached` + commit `--amend` **before** anything was pushed; final commit has only the 8 intended files.
- **Why:** `.gitignore` didn't exist yet when files were first added.
- **Lesson:** Write/check `.gitignore` *before* the first `git add -A` in any new repo here.
- **Applies to:** Every new repo on this device.

## 2026-12-13 — Import map + static server instead of Vite

- **Decision:** Load Three.js via `<script type="importmap">` → `/node_modules/three/build/three.module.js`; dev server is the zero-dep `server.js`.
- **Why:** `npm install -D vite` fails here — `EACCES` creating bin symlinks in `node_modules/.bin/` on the shared-storage filesystem. Vite was tried and removed.
- **Applies to:** Any tooling/bundler proposal — must work around the symlink constraint first (see `CONTEXT.md`).

## 2026-12-13 — Git "dubious ownership" on this path

- **Outcome:** Needed `git config --global --add safe.directory /mnt/sdcard/coding-project-folder` before git would operate.
- **Applies to:** All repos under `/mnt/sdcard` on this device.

## 2026-12-13 — Starter scope frozen pending app definition

- **Decision:** Ship the minimal cube starter + docs; stop there until the actual app is defined.
- **Why:** User: "for now thats good till we build the actual app."
- **Applies to:** Next session starts at `PLAN.md` Phase 1 (define the app) — not at more starter polish.

---

## How to update this file

- Add an entry when: a decision is made, something breaks in an instructive way, or a phase finishes.
- Date it, keep it terse, link the relevant file/commit/PR where useful.
- Correct stale entries by adding a newer entry that supersedes them — don't silently rewrite history.
- Code patterns/architecture belong in `CLAUDE.md`, not here; here is the *why*.

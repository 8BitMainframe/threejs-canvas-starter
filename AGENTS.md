# AGENTS.md

Guidance for AI coding agents working in this repository.

Read these first, in order:

1. [`CLAUDE.md`](CLAUDE.md) — commands, architecture, conventions, gotchas
2. [`PLAN.md`](PLAN.md) — current phase, task checklist, open questions
3. [`CONTEXT.md`](CONTEXT.md) — environment constraints (why there's no Vite/bundler) and standing decisions
4. [`MEMORY.md`](MEMORY.md) — dated decisions and lessons; append when you learn something durable

Key facts:

- Three.js canvas starter; run with `npm start` → http://localhost:5173
- No test/build pipeline exists yet — don't invoke one
- Keep `node_modules/` out of git; never `git add -A` before checking `.gitignore`
- Update the relevant doc whenever commands, architecture, plans, or decisions change

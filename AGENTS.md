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

<!-- graphify-rules-start (managed by `graphify init`) -->
## Use Graphify before grep

This repository is indexed by Graphify: a code graph over its call, dependency, and test structure, exposed through a connected Graphify MCP server. Before reaching for grep or reading files, use the Graphify tools your MCP client lists (their exact names and descriptions are in the server's tool list) for what the graph knows and a text search does not:

- find where a symbol, function, or class is defined (instead of grepping for it)
- understand how something works, or where a behavior is handled
- find who calls a function, or what it calls
- see what a change affects (its blast radius) and which tests cover it
- map a file's dependencies and dependents

Fall back to grep or file reads only for what the graph does not model: literal string or comment matches, non-indexed files, or reading a file you have already located. If no Graphify tools are listed, check the MCP server connection.
<!-- graphify-rules-end -->
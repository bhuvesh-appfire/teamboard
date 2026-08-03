---
name: overview
description: Where to find TeamBoard's stack, layout, commands, and API surface — read this first
type: knowledge
scope: global
updated: '2026-08-03'
captured_sha: 954ac8ebcb7dafaa72672682a58e3bc82599f6e3
sources:
  - CLAUDE.md
  - README.md
  - package.json
---

Stack, directory layout, npm scripts, and the full API endpoint list are already
accurate and current in [CLAUDE.md](../../CLAUDE.md) and [README.md](../../README.md) —
read those first rather than re-deriving them here.

Facts confirmed in code but not called out in either doc:

- This is a single `package.json` at the repo root (no workspaces/monorepo
  tooling) — server and client dependencies are declared together, and
  `tsc` project references (`server/tsconfig.json`, `client/tsconfig.json`)
  are what actually separate the two builds.
- `data/` is created on demand by `getDb()` (`server/src/db.ts:14`) via
  `fs.mkdirSync(..., { recursive: true })` — it does not need to pre-exist,
  and `.gitignore` only excludes `data/*.db`, not the directory itself.
- Tests set `TEAMBOARD_DB_PATH=':memory:'` to bypass the file-backed DB
  entirely (see [testing conventions](../conventions/testing.md)).

For known rough edges in the current implementation (soft-delete that never
soft-deletes, unescaped CSV export, unvalidated `department`), see
[[gotchas]].

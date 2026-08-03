---
name: testing
description: How server tests are written — no framework, in-memory SQLite, real HTTP calls against an ephemeral Express server
type: convention
scope:
  - server/src/**
updated: '2026-08-03'
captured_sha: 954ac8ebcb7dafaa72672682a58e3bc82599f6e3
sources:
  - server/src/routes/members.test.ts
  - package.json
---

`pnpm test` runs `pnpm build` then `node --test "dist/server/**/*.test.js"`
(`package.json:16`) — tests are plain `.ts` files compiled alongside
production code, not a separate test build step. There is currently one
test file, `server/src/routes/members.test.ts`.

Conventions to follow when adding more:

- No test framework dependency — use Node's built-in `node:test` and
  `node:assert/strict`, matching the existing file.
- Isolate the DB with `process.env.TEAMBOARD_DB_PATH = ':memory:'` set at
  module load, **before** any route handler runs — `getDb()` is a lazy
  singleton (`server/src/db.ts:9`) that reads the env var on first call, so
  setting it after the first request is too late.
- Don't call the Express app in-process with a mock request/response —
  the existing pattern spins up a real HTTP server on an ephemeral port
  (`app.listen(0)`), issues a real `fetch()`, and closes the server in a
  `finally` block (`server/src/routes/members.test.ts:40-53`). Reuse the
  `call()` helper rather than inventing a second way to hit the router.
- A red test is allowed to stay red on `main` intentionally — see the
  department-validation test in `members.test.ts` and [[gotchas]]. If you
  encounter a failing test, check the file's header comment before assuming
  it's a regression; it may be tracking known, not-yet-implemented behavior.

---
name: testing
description: How TeamBoard tests are structured (Node test runner, in-memory SQLite, ephemeral HTTP server) and the intentional TM-105 red test
type: convention
scope: global
updated: '2026-08-06'
captured_sha: 954ac8ebcb7dafaa72672682a58e3bc82599f6e3
sources:
  - server/src/routes/members.test.ts
  - package.json
---

Tests use Node's built-in `node:test` + `node:assert/strict` — no Jest/Vitest dependency. `pnpm test` runs `pnpm build` first, then `node --test "dist/server/**/*.test.js"`, so tests execute against **compiled output**, not source directly; a stale `dist/` from a failed build can make tests appear to pass/fail against old code.

Pattern used in `server/src/routes/members.test.ts` for any new route test:
- Set `process.env.TEAMBOARD_DB_PATH = ':memory:'` at module load, before any `getDb()` call — `getDb()` is a lazy singleton (`server/src/db.ts:11`), so this only works if it happens before the first request.
- Build a bare `express()` app mounting just the router under test, not the full `server/src/index.ts` app (no `cors`, no port from env).
- Spin up the app with `app.listen(0)` per call, hit it with a real `fetch` over loopback, then `server.close()` in a `finally` — see the `call()` helper. This gives true HTTP behavior (status codes, JSON parsing errors) instead of mocking `req`/`res`.

**One test is intentionally failing on `main`**: `POST /api/members rejects an invalid department with 400`. This is not a flake or a broken test to fix by relaxing the assertion — see [[overview]] for why it's there (TM-105) and where the real fix belongs (the route handler, not the test).

When adding new test cases, keep the one-behavior-per-`test()` style already in the file rather than asserting multiple unrelated things in one `test()` block.

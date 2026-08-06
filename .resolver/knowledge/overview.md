---
name: overview
description: TeamBoard project purpose, stack, and the current intentional-CI-red state (TM-105) — read this first
type: knowledge
scope: global
updated: '2026-08-06'
captured_sha: 954ac8ebcb7dafaa72672682a58e3bc82599f6e3
sources:
  - CLAUDE.md
  - README.md
  - server/src/routes/members.test.ts
  - .github/workflows/ci.yml
  - server/src/routes/members.ts
---

For stack, layout, commands, and the endpoint list, see ../../CLAUDE.md and ../../README.md — both are accurate and current.

## CI is intentionally red pending TM-105

`server/src/routes/members.test.ts` has a test, `POST /api/members rejects an invalid department with 400`, that fails on `main` today. `POST /api/members` (`server/src/routes/members.ts:26`) performs no department validation — it inserts whatever string the caller sends. The test and `.github/workflows/ci.yml` both document this as deliberate: it's a real, readable failing check left in place for TM-105 (department validation) to resolve. **Do not "fix" this by loosening the test** — the fix belongs in the route handler (add a department allow-list/validation before the `INSERT`), not in the test assertion.

Seed data (`server/src/db.ts:37-44`) already has inconsistent department values that a future allow-list needs to reconcile: `Engineering` (Alice) vs `Eng` (David, Hiro) appear to be the same department spelled two ways.

## Error-shape gap: PATCH can leak a raw 500

CLAUDE.md's rule "API errors: `{ "error": string }` with appropriate HTTP status" is followed by `POST /api/members` (`members.ts:39-45`, catches the `UNIQUE` constraint and returns 409 JSON) but **not** by `PATCH /api/members/:id` (`members.ts:83-104`). A PATCH that sets `email` to one already in use throws inside the synchronous handler; Express's default error handler catches it and returns a non-JSON 500, diverging from the documented error contract. If you touch the PATCH handler, wrap the `UPDATE` in the same try/catch pattern used in POST.

## Hard delete despite `is_active` column

The `members` table has an `is_active` flag and `GET /api/members` filters on it, which reads like soft-delete support — but `DELETE /api/members/:id` (`members.ts:106-117`) issues a real `DELETE FROM members`, permanently removing the row. Nothing in the codebase ever sets `is_active = 0`. Treat `is_active` as currently vestigial/unused rather than a working soft-delete mechanism unless you're the one implementing it.

## CSV export does not escape fields

`GET /api/members/export` (`members.ts:48-58`) builds CSV rows with plain template-string interpolation and no quoting/escaping. A `name`, `email`, or `department` containing a comma or double quote will corrupt the CSV. Not currently exercised by any test.

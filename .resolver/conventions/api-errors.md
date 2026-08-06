---
name: api-errors
description: Server error-response contract for server/src/routes — the JSON error shape and where the current code diverges from it
type: convention
scope:
  - server/**
updated: '2026-08-06'
captured_sha: 954ac8ebcb7dafaa72672682a58e3bc82599f6e3
sources:
  - server/src/routes/members.ts
  - CLAUDE.md
---

The documented contract (see ../../CLAUDE.md) is `{ "error": string }` with an appropriate HTTP status, and parameterized `?` SQL placeholders — both followed consistently in `members.ts` for the routes that have error handling at all (404 on missing `:id` lookups, 400 on missing POST fields, 409 on duplicate email via a caught `UNIQUE` constraint error).

Diverges from CLAUDE.md: the stated `{ "error": string }` contract is not enforced for `PATCH /api/members/:id` (`server/src/routes/members.ts:83-104`) — unlike `POST`, it does not catch the SQLite `UNIQUE` constraint error when a PATCH sets `email` to one already used by another member, so that request surfaces as an uncaught throw and a non-JSON 500 from Express's default handler rather than a 409 JSON body.

If you add a new mutating route (or fix the PATCH case above), follow the POST handler's try/catch pattern: run the write inside a `try`, check `err instanceof Error && err.message.includes('UNIQUE')` to map to a 409, and rethrow anything else.

Field validation is currently minimal and inconsistent: `POST` checks only for presence (`!name || !email || ...`), not format — email format and `department` value are unchecked (see the TM-105 department-validation note in [[overview]]). `PATCH` doesn't validate at all and silently no-ops any field it doesn't recognize via `COALESCE`.

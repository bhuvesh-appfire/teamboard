---
name: gotchas
description: Rough edges in members.ts/db.ts that will bite the next change — soft-delete that isn't, unescaped CSV, unvalidated department
type: knowledge
scope:
  - server/src/**
updated: '2026-08-03'
captured_sha: 954ac8ebcb7dafaa72672682a58e3bc82599f6e3
sources:
  - server/src/routes/members.ts
  - server/src/db.ts
  - server/src/routes/members.test.ts
---

## `is_active` is never actually toggled off

`members` has an `is_active` column and `GET /api/members` filters on
`is_active = 1` (`server/src/routes/members.ts:20-22`), which reads like a
soft-delete design. But `DELETE /api/members/:id`
(`server/src/routes/members.ts:106-117`) does a real `DELETE FROM members`,
and `PATCH` only ever writes `name`/`email`/`role`/`department`
(`server/src/routes/members.ts:92-101`) — nothing in the codebase sets
`is_active` to `0`. In practice every row is always active; the filter is
currently a no-op. If a task asks for "restore a removed member" or
"deactivate without deleting," the soft-delete plumbing looks present but
isn't wired to anything — it has to be built, not just exposed.

## CSV export has no escaping

`GET /api/members/export` builds CSV by template-string concatenation
(`server/src/routes/members.ts:52-54`) with no quoting or escaping. A `name`,
`role`, or `department` containing a comma, quote, or newline will corrupt
the row (and downstream columns) for the "HR integration" this export feeds.
There's no test covering this today.

## Department validation is intentionally unimplemented — see `members.test.ts`

`server/src/routes/members.test.ts` has a test, `'POST /api/members rejects
an invalid department with 400'`, that is **intentionally red on `main`**
(explained in the file's header comment). `POST /api/members` currently
accepts any non-empty `department` string with no allow-list check
(`server/src/routes/members.ts:26-31`). This is tracked as TM-105. Before
adding the validation, note the seed data itself is inconsistent —
`'Engineering'` vs `'Eng'` (see [[data-model]]) — so a naive allow-list will
reject existing rows unless the canonical list/migration accounts for both.

---
name: data-model
description: TeamBoard's single-table SQLite schema (members) and the is_active/soft-delete gotcha — read before adding fields or queries
type: knowledge
scope: global
updated: '2026-08-06'
captured_sha: 954ac8ebcb7dafaa72672682a58e3bc82599f6e3
sources:
  - server/src/db.ts
---

```mermaid
erDiagram
  MEMBERS {
    INTEGER id PK
    TEXT name
    TEXT email UK
    TEXT role
    TEXT department
    TEXT start_date
    INTEGER is_active
    TEXT created_at
    TEXT updated_at
  }
```

Single table, defined inline in `server/src/db.ts:18-30` (no migration files — schema changes mean editing the `CREATE TABLE IF NOT EXISTS` string directly, and existing on-disk `data/team.db` files won't pick up column changes since the table already exists). `email` is `UNIQUE`; `POST` relies on the resulting SQLite `UNIQUE` constraint error rather than a pre-check query.

`is_active` defaults to `1` and `GET /api/members` filters on it, but nothing in the codebase ever writes `0` to it — see the hard-delete gotcha in [[overview]]. `department` has no enum/allow-list at the schema or application level (see the TM-105 note in [[overview]]); seed rows already mix `Engineering` and `Eng` for what reads as the same department.

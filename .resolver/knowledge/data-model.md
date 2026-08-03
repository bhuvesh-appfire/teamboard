---
name: data-model
description: The members table schema and the seed data quirks that matter for department-related changes
type: knowledge
scope: global
updated: '2026-08-03'
captured_sha: 954ac8ebcb7dafaa72672682a58e3bc82599f6e3
sources:
  - server/src/db.ts
---

Single-table schema, created inline in `getDb()` (`server/src/db.ts:18-30`) —
there is no separate migrations directory or schema file.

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

- `email` is the only column with a DB-level constraint (`UNIQUE`); `POST`
  catches the resulting SQLite error and maps it to `409` (`server/src/routes/members.ts:39-44`).
- `department` is a free-text `TEXT` column with no `CHECK` constraint, enum,
  or lookup table — the API currently accepts any non-empty string.
- The seed data inserted on first run (`server/src/db.ts:37-44`) is **not
  internally consistent** on department naming: it uses `'Engineering'` for
  Alice Chen but `'Eng'` for David Kim and Hiro Tanaka. Any future department
  allow-list or validation must decide which spelling is canonical, or the
  existing seed rows will violate it. See [[gotchas]].

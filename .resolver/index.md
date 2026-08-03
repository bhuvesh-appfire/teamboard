# .resolver index

## knowledge

- `knowledge/architecture.md` · global · How the client, server, and SQLite DB actually talk — real shape verified from source
- `knowledge/data-model.md` · global · The members table schema and the seed data quirks that matter for department-related changes
- `knowledge/gotchas.md` · server/src/** · Rough edges in members.ts/db.ts that will bite the next change — soft-delete that isn't, unescaped CSV, unvalidated department
- `knowledge/overview.md` · global · Where to find TeamBoard's stack, layout, commands, and API surface — read this first

## conventions

- `conventions/ingested-claude.md` · global · Team claude-md rules from CLAUDE.md
- `conventions/testing.md` · server/src/** · How server tests are written — no framework, in-memory SQLite, real HTTP calls against an ephemeral Express server

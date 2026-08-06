# .resolver index

## knowledge

- `knowledge/architecture.md` · global · Real component shape of TeamBoard (client, server, SQLite) and how they connect — read before touching cross-cutting code
- `knowledge/data-model.md` · global · TeamBoard's single-table SQLite schema (members) and the is_active/soft-delete gotcha — read before adding fields or queries
- `knowledge/overview.md` · global · TeamBoard project purpose, stack, and the current intentional-CI-red state (TM-105) — read this first

## conventions

- `conventions/api-errors.md` · server/** · Server error-response contract for server/src/routes — the JSON error shape and where the current code diverges from it
- `conventions/ingested-claude.md` · global · Team claude-md rules from CLAUDE.md
- `conventions/testing.md` · global · How TeamBoard tests are structured (Node test runner, in-memory SQLite, ephemeral HTTP server) and the intentional TM-105 red test

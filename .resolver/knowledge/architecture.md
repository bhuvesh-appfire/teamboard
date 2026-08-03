---
name: architecture
description: How the client, server, and SQLite DB actually talk — real shape verified from source
type: knowledge
scope: global
updated: '2026-08-03'
captured_sha: 954ac8ebcb7dafaa72672682a58e3bc82599f6e3
sources:
  - client/vite.config.ts
  - client/src/App.tsx
  - client/src/main.tsx
  - server/src/index.ts
  - server/src/routes/members.ts
  - server/src/db.ts
---

```mermaid
flowchart LR
    Browser -->|renders| App["App.tsx (React)"]
    App -->|"fetch /api/members*"| ViteProxy["Vite dev-server proxy\n(client/vite.config.ts)"]
    ViteProxy -->|"http://localhost:4060"| Express["Express app\n(server/src/index.ts)"]
    Express --> Router["membersRouter\n(server/src/routes/members.ts)"]
    Router -->|"getDb()"| SQLite["DatabaseSync\n(server/src/db.ts)"]
    SQLite --> File["data/team.db (file, gitignored)\nor ':memory:' in tests"]
```

Notes on the non-obvious edges:

- The client never talks to the server directly by hostname — in dev it
  fetches relative paths (`/api/members`) and Vite's `server.proxy` config
  (`client/vite.config.ts:8`) forwards `/api/*` to `http://localhost:4060`.
  There is no proxy config for production; `pnpm start` just serves the
  Express API, and the built client is not wired to be served by it (no
  `express.static` call in `server/src/index.ts`).
- `getDb()` is a lazy singleton (`server/src/db.ts:9-16`) — the DB is opened
  and seeded on the first request that needs it, not at process startup.
  Every route handler calls `getDb()` itself rather than receiving it
  injected.

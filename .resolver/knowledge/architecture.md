---
name: architecture
description: Real component shape of TeamBoard (client, server, SQLite) and how they connect — read before touching cross-cutting code
type: knowledge
scope: global
updated: '2026-08-06'
captured_sha: 954ac8ebcb7dafaa72672682a58e3bc82599f6e3
sources:
  - server/src/index.ts
  - server/src/routes/members.ts
  - server/src/db.ts
  - client/src/main.tsx
  - client/src/App.tsx
  - client/vite.config.ts
  - package.json
---

```mermaid
flowchart LR
  subgraph Client["client/src (Vite dev :5173)"]
    Main["main.tsx"] --> App["App.tsx"]
  end

  subgraph Server["server/src (Express :4060)"]
    Index["index.ts"] --> Router["routes/members.ts"]
    Router --> Db["db.ts (getDb)"]
  end

  Db --> SQLite[("data/team.db\n(node:sqlite DatabaseSync)")]

  App -- "fetch /api/members\n/api/members/stats\n/api/members/export\n(dev: Vite proxy)" --> Index
```

Two independent processes, no shared code between them — `client/src` and `server/src` only communicate over HTTP. In dev, `client/vite.config.ts` proxies `/api` to `http://localhost:4060`; there's no proxy config for production (the built client isn't served by the Express app in this repo — `pnpm build` only compiles `server/`).

`db.ts:getDb()` is a lazy singleton: the first call opens (and, if empty, seeds) the SQLite file at `data/team.db`, or an in-memory DB when `TEAMBOARD_DB_PATH=:memory:` (set by `members.test.ts`). Every route handler in `members.ts` calls `getDb()` per-request rather than holding a module-level reference.

The Hub is one Next.js and Payload application backed by PostgreSQL. The member interface lives in `spa/`; the staff console is at `/console`.

## Source

| Location | Purpose |
| --- | --- |
| `spa/src/App.jsx`, `spa/src/pages/` | Member routes and pages |
| `spa/src/features/platform/` | Work, decisions, membership, and platform screens |
| `spa/src/components/`, `spa/src/styles/` | Shared interface components and styles |
| `spa/shared/` | Shared contracts — slugs, protocol vocab, validation — used by the Hub and the content service |
| `src/app/` | Next.js pages and API entry points |
| `src/collections/` | Payload records and collection permissions |
| `src/endpoints/` | Hub API handlers |
| `src/lib/access.ts` | Account permissions and responsibility checks |
| `src/lib/`, `src/modules/` | Membership, content, search, notifications, and negotiation workflows |
| `src/db/migrations/` | PostgreSQL schema changes |
| `tests/` | Integration and browser tests |
| `scripts/` | Console seed, CI smoke checks, setup helpers, and assistant tools |
| `public/` | Icons, install support, and consultation pages |

Reuse shared interface components. Protect both custom endpoints and Payload’s generated APIs; hiding a button is not an access check.

The repository carries no data: vocabulary, catalogues, and course content are content documents or records read through the API, and tests provision their own accounts. Inner folders carry no README files — this wiki is the documentation home; keep the root README, `AGENTS.md`, `CONTRIBUTING.md`, and `SECURITY.md` as the only long-form repository documents.

## Content service

`mcp-content/` calls the Hub’s HTTP API using a Hub account. It does not connect to the database. `scripts/agent/hub-content-mcp.mjs` exposes the same tools to assistants that run a local process.

See [Agent tools](https://github.com/youngo-consitutency/hub/wiki/Agent-tools) and [Deployment](https://github.com/youngo-consitutency/hub/wiki/Deployment).

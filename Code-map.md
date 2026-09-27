# Code map

The repository has two applications and one small content service. Choose the relevant application before editing or testing.

## Root application

The browser runs React. It sends requests to the Express server, which checks access and reads or writes data. Production uses PostgreSQL; local development can fall back to public fixtures and local JSON files.

| Location | Purpose |
| --- | --- |
| `src/App.jsx` | Routes and page selection |
| `src/pages/` | Member, public, and staff pages |
| `src/features/platform/` | Work, decisions, membership, and platform screens |
| `src/components/`, `src/styles/` | Shared interface components and styles |
| `server/app.js`, `server/routes/` | Server setup and request handlers |
| `server/lib/access.js` | Account permissions and responsibility checks |
| `server/lib/` | Membership, content, search, notifications, and other workflows |
| `server/modules/platform/` | Shared work and responsibility services |
| `shared/` | Validation and definitions used by browser and server |
| `data/` | Reviewed public content; local private stores are ignored |
| `migrations/` | Ordered PostgreSQL changes for the root app |
| `tests/` | Root tests, including database checks |
| `scripts/` | Content checks, setup, imports, and operator commands |
| `public/` | Icons, install support, and consultation pages |
| `api/`, `vercel.json` | The separate Vercel preview entry point |

Reuse the shared interface before adding page-specific styles. Put access decisions on the server; hiding a button is not an access check.

## Hub v2

`hub-v2/src/collections/` defines Payload records. `src/endpoints/` provides the app’s API, `src/lib/access.ts` checks access, and `src/db/migrations/` owns its database changes. The copied member interface is in `hub-v2/spa/`.

This app has its own lockfile and tests. Root checks exclude it. Changes in root `src/` do not automatically update the copied interface; compare both when changing shared behaviour.

## Content service

`mcp-content/` calls the Hub’s HTTP API using a Hub account. It does not connect to the database. `scripts/agent/hub-content-mcp.mjs` exposes the same tools to assistants that run a local process.

See [Agent tools](https://github.com/youngo-consitutency/hub/wiki/Agent-tools), [Deployment](https://github.com/youngo-consitutency/hub/wiki/Deployment), and [Project status](https://github.com/youngo-consitutency/hub/wiki/Project-status) for boundaries and known limits.

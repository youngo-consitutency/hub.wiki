Assistants can help prepare information, but their access must stay within the account and task they were given. A tool connection is not permission to publish or make governance decisions.

## Content tools

Use a Hub account with the minimum responsibilities needed. Set `HUB_ORIGIN` explicitly and provide either `HUB_TOKEN` or `HUB_EMAIL` and `HUB_PASSWORD` through secret settings.

For an assistant that starts a local process, run from the repository root:

```sh
npm run mcp:content
```

For an HTTP connection there are two options:

- **Hosted (current):** the service runs as the Neon Function `hubmcp` on the production branch — `https://br-restless-tree-b5tqnv80-hubmcp.compute.c-7.us-east-2.aws.neon.tech/mcp` with `Authorization: Bearer <MCP_TOKEN>`. The entry point is `mcp-content/function/index.mjs` (Hono + `@hono/mcp` bridge to the same shared server); redeploy with `neon functions deploy hubmcp --src mcp-content/function --env KEY=...`. It signs in to the Hub with the `mcp-agent` account provisioned in the database.
- **Self-hosted:** deploy `mcp-content/` as a separate Node.js service on your platform of choice (`node server.mjs`, or a container) — keep it off the Hub web process. Locally it can run alongside the app through the `container-dev` compose profile (`docker compose --profile container-dev up mcp`), which installs `mcp-content` dependencies, exposes port 8080 and points `HUB_ORIGIN` at the compose `payload` service.

Set `HUB_ORIGIN` explicitly: the client has a default domain that may differ from the website you intend to use. Set a strong `MCP_TOKEN`; connect to `/mcp` using `Authorization: Bearer <MCP_TOKEN>`. The self-hosted default port is `8080` and health checks use `/healthz`. Prefer the bearer header over token-bearing URLs, which can appear in history and logs. Both entries fall back to `.env.local`/`.env` for credentials when the caller does not inject them.

Keep `MCP_ALLOW_ANONYMOUS` unset; turning it on lets callers use the configured Hub account without authenticating to this service. Never give this service `DATABASE_URL`. Transport auth, anonymous mode and the tools round trip are covered by `tests/int/mcp.int.spec.ts`.

Start with `whoami`, then `catalog_options` — it returns live working groups and the current vocabulary from the Hub’s content documents, so options reflect the database rather than anything bundled in the service. Available tools cover opportunities, resource suggestions, content drafts, review, publication, and existing content updates. The Hub API still checks permissions. Some updates can apply immediately for an authorised account, so confirm the tool’s effect before calling it.

## Search and research notes

Public questions go to `POST /api/intelligence/public/query`; signed-in questions use `POST /api/intelligence/query`. The website exposes search at `/search`.

Answers must keep their source links and a reminder to verify them. Private account records, credentials, guardian data, private messages, and personal account contact fields are excluded. Ordinary members get public evidence and their own allowed role context. Contact-channel evidence needs separate permission.

The allowed research-note write is `save_research_note`. It needs citations, duplicate-request protection, independent admin approval, and a separate application step. Query responses themselves do not change records.

## Negotiation proposals

Negotiation tracking and contribution code exists. That does not establish that all planned agent proposal permissions are implemented. Any agent proposal flow must preserve the exact source and target versions, evidence, review, and audit requirements in [AGENTS.md](https://github.com/youngo-consitutency/hub/blob/main/AGENTS.md).

Agents must not endorse positions, send submissions, approve their own work, or change official records directly. Human approval of content and authority to represent YOUNGO are separate decisions.

Code references: [HTTP service](https://github.com/youngo-consitutency/hub/blob/main/mcp-content/server.mjs), [local stdio entry](https://github.com/youngo-consitutency/hub/blob/main/scripts/agent/hub-content-mcp.mjs), [Hub API client](https://github.com/youngo-consitutency/hub/blob/main/mcp-content/lib/client.mjs), [Intelligence routes](https://github.com/youngo-consitutency/hub/blob/main/src/endpoints/misc.ts).

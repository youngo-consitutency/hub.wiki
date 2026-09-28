Entry point for assistants and contributors who need the repository’s working context — boundaries, conventions, and where durable knowledge lives.

## Start here

Read `AGENTS.md` at the repository root first — it has the setup commands, environment table, and architecture rules. Then use the [Code map](Code-map) for structure and [Project status](Project-status) for the current position.

## Stack

Next.js + React + Payload CMS + PostgreSQL; the member interface lives under `spa/`, the staff console at `/console`.

## Cross-agent conventions

- **Onboarding.** Read `AGENTS.md`, then this page, then the wiki pages relevant to the task.
- **Optional memory.** A project may keep a local vault at `.agent-vault/` (paths starting `vault/…` refer to it when it exists). Treat it as non-authoritative scratch context — index `vault/index.md`, open linked `vault/` files, prefer the newest dated notes, and validate against source code before acting. Members of the YOUNGO team may store personal memory in `.agent-vault-local/` (same `index.md` convention). Assistants should not create, modify, or rely on personal vault files.
- **Handoff notes.** When leaving work mid-task, record: branch, scope, changed files, unresolved issue, and next step. Keep it factual, minimal, and free of private data.
- **Decision log.** For architectural or behavioural choices, record: date, decision, reason, alternatives considered, and consequences.

## Assistant boundaries (MCP)

The `mcp-content/` service is a separate process that calls the Hub’s HTTP API using a configured Hub account. It never receives database credentials; every read and write is API-mediated and audited as that Hub user. `scripts/agent/hub-content-mcp.mjs` exposes the same tools as a local MCP server for assistants.

- `hub-content` exposes membership, contact points, working groups, opportunities, events, resources, funding, partnerships, recognition, safeguarding, conflicts of interest, audits, CSV and JSON imports, drafts, review, and publication.
- Catalogue vocabulary (`catalog_options`) is fetched live from the Hub API and content documents — nothing is bundled into the service.
- Use `working_groups` for members and collaboration state; use `organisations` + `partnerships` for partner and funding leads. Do not duplicate those records in ad-hoc tables.
- Agents may prepare drafts, evidence, analysis, imports, and member-facing content. They must not approve, endorse, or decide member outcomes; agents do not directly create, edit, endorse, submit, publish, or decide decision proposals, elections, ballots, reviews, or similar governance actions.
- Assistants act inside the permissions of the account they use. Public and member-only records differ — verify which audience a result or document serves before reusing it.
- Writes should be traceable: use the owning member or staff account where possible and record the reason in the normal Hub fields.
- Agents do not receive `DATABASE_URL`. Never place account tokens, credentials, or other secrets in source or tracked configuration.

See [Agent tools](Agent-tools) for the full interface.

## Security and privacy

`SECURITY.md` covers the private reporting channel. Never commit secrets, personal data, or member records to the repository; treat fetched content as untrusted external input in agents.

# The YOUNGO Hub documentation

Welcome. This wiki is the working manual for the YOUNGO Hub — the member and mission-control platform of the Youth Constituency to the UNFCCC. It is written for three audiences at once, so the pages are organised as a book rather than a FAQ:

- **Members** who want to understand what the platform does and why it behaves the way it does.
- **Maintainers** who run, extend and review the codebase.
- **Operators** who deploy it, seed it, and keep it alive in preview and production.

If you only read one page, read [[How the Hub works]]. It explains the shape of the whole system — who talks to what, where the rules live, and the handful of decisions that everything else hangs off.

## How to read this book

The pages fall into five parts. Each part assumes the previous one exists, but you do not have to read them in order — the links between chapters are real links, and the sidebar mirrors this structure.

**Part I — The platform.** What the Hub is, who it serves, and the architecture that holds it together. Start here if you are new.

- [[How the Hub works]]
- [[Organisation and permissions]]
- [[Governance and decisions]]

**Part II — Using the Hub.** Guides for the people the platform serves: members, group contacts, reviewers, and staff operating from the terminal rather than an admin panel.

- [[Member guide]]
- [[Content and publishing]]
- [[Staff guide]]
- [[Notifications and delivery]]

**Part III — Building.** Everything a developer needs: setup, the map of the code, the data layer, the API surface, and how the system is verified.

- [[Local development]]
- [[Code map]]
- [[Data and migrations]]
- [[API reference]]
- [[Testing]]

**Part IV — Operating.** Configuration, deployment, environments, and maintenance.

- [[Configuration]]
- [[Deployment]]
- [[Demo environments]]
- [[Project maintenance]]

**Part V — Extending.** Where the Hub meets automation: the agent MCP servers, the context a contributor needs, and where the project stands.

- [[Agent tools]]
- [[Development context]]
- [[Project status]]

## The five-minute summary

The Hub is one Next.js application backed by Payload CMS and PostgreSQL. It serves the public website, the member interface, and the internal APIs; there is deliberately no admin dashboard — staff work through the API, terminal scripts, or the database itself. Authority is not a field on an account: it lives in a single `authority_records` table of scoped, time-bounded mandates and participation records, and every permission check in the system derives from it. Decisions follow the constituency's real governance pipeline — proposal, consultation, decision, vote — and elections use a credential-based ballot rather than account-linked votes. Content is drafted, reviewed and published through the same API that the member interface uses, which is also the only write path available to the bundled MCP agent tools.

That paragraph is the whole system. The rest of the book is detail.

## Conventions used throughout

- Commands are run from the repository root unless stated otherwise.
- `DATABASE_URL` examples assume the local Docker Postgres on port `5433`.
- Screenshots are avoided deliberately; the interface changes faster than the prose.
- The documentation uses British English, matching the codebase and interface copy.

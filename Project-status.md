## Present in the code

The Hub is one Next.js/Payload application with membership and induction, working-group workspaces, content review, resources, opportunities, decisions, voting, elections, operational requests, staff tools and negotiation work. PostgreSQL stores its records.

[PR #12](https://github.com/youngo-consitutency/hub/pull/12) consolidates the former applications at the root. The member interface is in `spa/`, server code in `src/`, and the staff console at `/console`. Deployment status must be confirmed separately.

## Known limits

| Area | Current limit |
| --- | --- |
| Permissions | PR #15 added scoped roles, governance workflows and generated-API protections. This is not a complete independent audit; verify each sensitive workflow before using live member data |
| Member-data migration | Fresh-database migrations and demo tests do not establish that the former Express database has been transferred safely |
| Automated checks | The repository contains lint, build, API and Chromium checks. Test coverage and counts change; a passing run is not a complete permission or feature audit |
| Public clone | Some private negotiation material is not included; affected flows may be empty |
| Licence label | The package still says MIT while the repository licence is GPL-3.0; maintainers must resolve the inherited label |
| Ticket assistant | The older database tool has no audit record for updates and disables certificate verification |
| Agent proposals | Tracking and contribution code does not prove the full planned proposal and independent approval flow is complete |
| Live service | Passing checks do not confirm production data, mail, or deployment readiness; the Vercel project rename and seeded preview were reported by the maintainer |

Use [issues](https://github.com/youngo-consitutency/hub/issues) for bugs and proposed changes. The access and approval rules in AGENTS.md still apply.

## Interface and demo

The [Around YOUNGO update](https://github.com/youngo-consitutency/hub/pull/17) replaces the public landing page and improves shared layouts, resource browsing, session restoration and scoped management links. Its [hosted demo](https://youngo-hub-demo.vercel.app) uses a separate, schema-only Neon branch populated with fictional records. It does not establish that the live member service has been upgraded or migrated.

The change passed Node 22 and Node 24 CI, local API and browser checks, and desktop/mobile layout checks. The architecture and workflow diagrams are in [How the Hub works](https://github.com/youngo-consitutency/hub/wiki/How-the-Hub-works).

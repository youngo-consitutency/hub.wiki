## Present in the code

The Hub is one Next.js/Payload application with membership and induction, working-group workspaces, content review, resources, opportunities, decisions, voting, elections, operational requests, staff tools and negotiation work. PostgreSQL stores its records.

[PR #12](https://github.com/youngo-consitutency/hub/pull/12) consolidates the former applications at the root. The member interface is in `spa/`, server code in `src/`, and the staff console at `/console`. Deployment status must be confirmed separately.

## Known limits

| Area | Current limit |
| --- | --- |
| Permissions | PR #15 added scoped roles, governance workflows and generated-API protections. This is not a complete independent audit; verify each sensitive workflow before using live member data |
| Member-data migration | Fresh-database migrations and demo tests do not establish that the former Express database has been transferred safely |
| Automated checks | The repository contains lint, build, API and Chromium checks plus a pre-production smoke job and Sentry error capture. Test coverage and counts change; a passing run is not a complete permission or feature audit |
| Public clone | Some private negotiation material is not included; affected flows may be empty |
| Licence label | The package still says MIT while the repository licence is GPL-3.0; maintainers must resolve the inherited label |
| Ticket assistant | The older database tool has no audit record for updates and disables certificate verification |
| Agent proposals | Tracking and contribution code does not prove the full planned proposal and independent approval flow is complete |
| Live member records | The Vercel production address currently serves fictional demo data. The former member database has not been migrated or replaced |
| Deploy cadence | Merges do not deploy automatically — production is deployed manually with `vercel deploy --prod`, and `npm run migrate` must be applied to the target database before or alongside the release |

Use [issues](https://github.com/youngo-consitutency/hub/issues) for bugs and proposed changes. The access and approval rules in AGENTS.md still apply.

## Interface and demo

[PR #17](https://github.com/youngo-consitutency/hub/pull/17) improves shared layouts, resource browsing, session restoration and scoped management links. [PR #18](https://github.com/youngo-consitutency/hub/pull/18) makes the About YOUNGO page the public homepage and removes the alternative landing page and its generated image. Signed-in members retain their dashboard.

The [hosted demo](https://youngo-hub.vercel.app) runs in the original `youngo-hub` Vercel project. Its production environment uses a separate, schema-only Neon branch populated with fictional records. No additional Vercel project is needed. Email and push delivery are disabled, and the former member database is unchanged.

Node 22 and Node 24 CI passed for both changes. The latest deployment passed homepage and browser sign-in checks, and all 11 demo accounts signed in through the hosted API. This does not establish that every workflow is ready for real member records. Architecture and workflow diagrams are in [How the Hub works](https://github.com/youngo-consitutency/hub/wiki/How-the-Hub-works).

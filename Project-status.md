## Present in the code

The root application includes membership and onboarding, working-group workspaces, content review, organisation opportunities, resources, staff tools, notifications, cited search, and negotiation tracking and contributions. Public fixtures support some local flows; production requires PostgreSQL.

`hub-v2/` is a separate Next.js and Payload application. It carries its own API, copied member interface, migrations, and tests. The root Railway setup still targets the root application. Confirm the live service separately.

## Known limits

| Area | Current limit |
| --- | --- |
| Public clone | Private negotiation fixtures and some seed inputs are not included; affected tests or demo flows can be skipped or empty |
| Automated checks | The root workflow checks the root app; it does not establish that Hub v2 passes |
| Dependencies | [PR #9](https://github.com/youngo-consitutency/hub/pull/9) is merged. Root and Hub v2 audits reported zero vulnerabilities; repeat both checks when dependencies change. |
| Single-app migration | [PR #12](https://github.com/youngo-consitutency/hub/pull/12) is under review. Verify the [permission model](https://github.com/youngo-consitutency/hub/wiki/Organisation-and-permissions), endpoint tests, data migration, and deployment settings before switching production. |
| Hub v2 deployment | Docker expects standalone output that is not configured; Compose still uses a MongoDB starter setup despite the PostgreSQL app |
| Hub v2 licence label | The package currently says MIT while the root licence is GPL-3.0; maintainers must confirm the intended label before changing it |
| Feedback copying | The optional GitHub mirror can publish member-written text and an account identifier; it is not a privacy filter |
| Ticket assistant | The older database tool has no audit record for updates and disables certificate verification |
| Agent proposals | Tracking and contribution code is not proof that the full planned agent proposal and approval flow is complete |
| Live service | A repository check does not confirm deployed code, migrations, email, or member-data readiness |

## Choosing work

Use [issues](https://github.com/youngo-consitutency/hub/issues) for bugs and proposed changes. The access and approval rules in AGENTS.md still apply.

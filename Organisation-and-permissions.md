These are the intended role boundaries. The current code includes scoped assignments, decision and election workflows, operational requests and generated-API protections; each sensitive flow still needs verification against the applicable policy. Keep constituency mandates, Hub account access, and technical ownership separate.

## Constituency structure

Use the existing YOUNGO bodies: Council, Focal Points, the Global Coordination Team, operational teams, working groups, and their taskforces. Confirm each mandate through the relevant constituency process; a software role does not create one.

Record each appointment with the person, body, responsibility, approving authority, evidence, start date, and end date. A person can hold several scoped appointments. Ending an appointment should remove only the access it granted.

## Hub access

| Responsibility | Access to grant | Boundary |
| --- | --- | --- |
| Public visitor | Published events, resources, and public information | No private contacts or member records |
| Member | Own profile, permitted workspaces, and contribution tools | No access to other members’ registration details |
| Working-group contact | Manage their assigned group and its onboarding | No authority over other groups or global account roles |
| Membership Team | Review applications, renewals, and appeals | Sensitive registration fields only where needed for the case |
| Content editor | Prepare and revise drafts | Cannot approve their own work or publish by default |
| Content publisher | Review and publish permitted content | Approval belongs to an exact version and a different author |
| Partner organisation representative | Manage their organisation’s postings and seats | No global membership access; viewer seats cannot edit |
| Negotiation contributor or reviewer | Work on named tracks or projects | Drafting, review, application, endorsement, and transmission remain separate |
| Technical administrator | Maintain accounts, configuration, and incident recovery | Small named group; record privileged changes |
| Assistant or service account | Specific task, records, and actions | Expiry, revocation, audit records, and human approval where required |

Membership status determines basic eligibility. Appointments grant additional actions for a particular group or project. Neither a job title nor a hidden button is an access check.

Require access checks on the server for every read and change, including bulk actions, exports, file downloads, generated REST routes, and GraphQL. Derive the acting account from the session. Protect roles, assignments, approval status, and private fields from direct client edits. Public responses should select allowed fields explicitly.

For Payload, collection and field rules must protect its generated APIs as well as the custom Hub routes. Local API calls skip access checks by default; use `overrideAccess: false` with the acting user unless a reviewed internal operation deliberately supplies its own checks. See [Payload access control](https://payloadcms.com/docs/local-api/access-control).

## GitHub organisation

Keep the initial team structure small:

| Group | GitHub access | Purpose |
| --- | --- | --- |
| Two named owners | Organisation Owner | Recovery, billing, integrations, and security settings |
| Hub maintainers | Maintain on `hub` | Releases, issues, and repository upkeep |
| Developers | Write on `hub` | Branches, code review, and pull requests |
| Issue triage | Triage on `hub` | Reports, labels, and contributor support |
| Occasional contributors | Public forks | Propose changes without organisation membership |

Set the organisation’s base permission to **None**; the public repository remains readable. Grant additional access through teams, keep repository creation with owners, and require two-factor authentication once every current member has enrolled. Add a second owner who is authorised to hold the organisation’s assets and has independent recovery access.

GitHub’s built-in [repository roles](https://docs.github.com/en/organizations/managing-user-access-to-your-organizations-repositories/managing-repository-roles/repository-roles-for-an-organization) are enough to start. Avoid paid custom roles or a separate team for every topic. GitHub access must not automatically grant Hub staff access or production credentials.

Keep one approving review and an up-to-date branch as the normal merge rules. Only `unnobatroo` has a pull-request exception to these two requirements. Passing checks, resolved comments, and branch protections remain mandatory. Reconsider the exception once a second maintainer can review routinely.

## Hosting and operations

Use separate staging and production databases, credentials, and deployment environments. Give contributors local sample data. Restrict production deployment and secrets to named operators, and use a separate read-only role when support genuinely needs database access.

Name an owner and deputy for releases, membership operations, content publishing, and incident response. Review appointments and technical access every three months and at handover. Remove obsolete sessions, tokens, team access, and service grants when responsibilities end.

Before promoting the single-app migration, verify the access matrix with public, member, staff, cross-group, expired-assignment, and service-account tests. Include both custom endpoints and generated APIs. A passing build does not establish permission parity.

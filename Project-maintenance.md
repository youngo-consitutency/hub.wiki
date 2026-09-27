# Project maintenance

## Where things belong

| GitHub feature | Use it for |
| --- | --- |
| README | A short introduction and a working local start |
| Wiki | Member, contributor, and operator guides grouped by topic |
| Issues | Reproducible bugs and agreed work with a clear outcome |
| Discussions | Questions, early ideas, and broader design conversations |
| Pull requests | A focused change, review, and evidence from checks |
| Actions | Repeatable checks of the proposed code |
| Releases | Named versions with user-facing changes and upgrade notes |
| Security advisories | Private vulnerability reports and coordinated fixes |

Do not create a release just to make the page look complete. A release should identify a real reviewed version and describe any deployment or database steps.

## Branch rules

`main` requires a pull request, one approving review, resolved review conversations, and passing `Node 20.19.0` and `Node 22` checks from GitHub Actions. The branch must be current with `main` before merging. New changes dismiss older approvals. Force pushes and deletion are blocked, with no routine bypass.

Version tags matching `v*` cannot be moved or deleted. Create them only for an intentional release.

The workflow checks formatting without writing commits. It uses read-only repository permissions, exact action commit versions, and PostgreSQL 16 for database tests. A green root check is not evidence that Hub v2 passed its separate tests.

## Reviewing contributions

Read the [contribution guide](https://github.com/youngo-consitutency/hub/blob/main/CONTRIBUTING.md). Check that the change solves the stated problem, does not expose member information, includes suitable verification, and updates affected docs. Approval of code is not approval of an official YOUNGO position.

Use `bug`, `enhancement`, and `documentation` to describe the work. Use area labels for the root app, Hub v2, content, and infrastructure. Apply `good first issue` only after checking that a newcomer can complete the task with public information.

## Updating the wiki

The wiki is a separate Git repository:

```sh
git clone https://github.com/youngo-consitutency/hub.wiki.git
cd hub.wiki
```

Edit the relevant page, check its links, and update Home and the sidebar if the structure changes. Commit and push to the wiki’s default branch. Wiki changes do not go through the main repository’s pull request checks, so maintainers should review them before pushing.

Keep page names stable and avoid duplicating the same instructions across guides. For GitHub’s editing details, see [its wiki guide](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages).

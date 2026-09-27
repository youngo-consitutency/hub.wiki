## Branch rules

`main` requires a pull request, resolved review conversations, and passing `Node 20.19.0` and `Node 22` checks from GitHub Actions. Approvals are optional. Force pushes and deletion are blocked; these protections have no exceptions.

Auto-merge is enabled. Turn it on for a reviewed, ready pull request and GitHub will merge it once the checks pass. Branches do not need updating after every change to `main`; resolve conflicts when they occur. The former approval ruleset is disabled.

Version tags matching `v*` cannot be moved or deleted. Create them only for an intentional release.

The workflow checks formatting without writing commits. It uses read-only repository permissions, exact action commit versions, and PostgreSQL 16 for database tests. A green root check is not evidence that Hub v2 passed its separate tests.

## Releases

Release notes should name the commit, user-facing changes, and any database or deployment steps. Verify staging before production. A release tag is not deployment evidence.

## Updating the wiki

```sh
git clone https://github.com/youngo-consitutency/hub.wiki.git
cd hub.wiki
```

The wiki uses `master`. Review changes before pushing: the main repository’s branch rules do not cover it. GitHub displays the page title automatically, so do not repeat it as a Markdown heading.

Use British English. Keep page names stable, use `##` for sections, and check links after editing. Preserve identifiers, official titles, and quotations.

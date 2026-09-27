## Branch rules

`main` requires a pull request, resolved review conversations, and passing `Node 20.19.0` and `Node 22` checks from GitHub Actions. Force pushes and deletion are blocked. These protections have no exceptions.

A separate rule requires one approving review and a branch that is up to date with `main`. New changes dismiss older approvals, and someone other than the last pusher must approve. Only `unnobatroo` can bypass this rule, and only when merging a pull request. Passing checks remain mandatory for that account too.

Auto-merge is disabled because GitHub enables it for the whole repository, rather than for one account.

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

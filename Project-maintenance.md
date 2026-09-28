## Branch rules

`main` requires a pull request, resolved review conversations, and passing `Node 22` and `Node 24` checks from GitHub Actions. Force pushes and deletion are blocked. These protections have no exceptions.

A separate rule requires one approving review and a branch that is up to date with `main`. New changes dismiss older approvals, and someone other than the last pusher must approve. Only `unnobatroo` can bypass this rule, and only when merging a pull request. Passing checks remain mandatory for that account too.

Auto-merge is disabled because GitHub enables it for the whole repository, rather than for one account.

Version tags matching `v*` cannot be moved or deleted. Create them only for an intentional release.

The workflow uses read-only repository permissions, exact action commit versions, and a disposable PostgreSQL 16 database. It runs lint, build, migrations, seed, API and browser tests, and a production dependency audit on Node 22 and 24. A `Pre-production smoke` job then starts the built app against a fresh disposable database and verifies `/healthz`, the anonymous-auth rejection, generated-account login, an authenticated member read, and the API error-contract shape. A separate workflow runs CodeRabbit review on pull requests.

## Stacked pull requests

Keep branches small and stack dependent work: open the follow-up PR against the earlier branch rather than `main`. GitHub retargets each PR automatically as its base merges, so merge the chain in order from the bottom. Do not squash unrelated branches together to shortcut the chain.

## Releases

Release notes should name the commit, user-facing changes, and any database or deployment steps. Verify staging before production. A release tag is not deployment evidence.

## Updating the wiki

```sh
git clone https://github.com/youngo-consitutency/hub.wiki.git
cd hub.wiki
```

The wiki uses `master`. Review changes before pushing: the main repository’s branch rules do not cover it. GitHub displays the page title automatically, so do not repeat it as a Markdown heading.

Use British English. Keep page names stable, use `##` for sections, and check links after editing. Preserve identifiers, official titles, and quotations.

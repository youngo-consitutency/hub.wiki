Deploy the Next.js/Payload app from the repository root. Confirm the intended project, database, environment, and commit before deployment.

## Containers and other hosts

The checked-in `Dockerfile` produces a standalone build (`STANDALONE_BUILD=1`); `docker-compose.yml` runs the app with a local PostgreSQL service. On any host, run `npm run migrate` before the new release serves traffic, start with `npm start`, and point the health check at `/healthz`.

Set `DATABASE_URL`, `PAYLOAD_SECRET`, and `APP_BASE_URL`. Keep the HTTP content MCP as a separate service (the deployed instance is the `hubmcp` Neon Function on the production branch — see [Agent tools](Agent-tools)).

## Vercel

Use the Next.js framework and repository root. The former Express `vercel.json` entry point has been removed. Leave `STANDALONE_BUILD` unset.

Use the existing `youngo-hub` project in the `mashincar` scope. Its main address is [youngo-hub.vercel.app](https://youngo-hub.vercel.app). The production environment currently uses an isolated Neon database of fictional demo accounts and content, with delivery disabled. Do not create another project or seed the former member database.

After checks pass, deploy from the linked repository with `vercel deploy --prod --yes --scope mashincar`. A merge does not deploy this project automatically. Verify the address, sign-in and records after deployment.

Preview deployments get `DATABASE_URL` scoped to the preview environment — it points at the dedicated `preview` Neon branch, a copy of the demo dataset, so PR previews boot with working content but never touch production data. In addition the `Neon preview branch` workflow gives every pull request its own `pr-<number>` Neon branch and applies migrations to it, using the `NEON_API_KEY` secret and `NEON_PROJECT_ID` repository variable; the branch is deleted when the pull request closes.

`vercel.json` registers a daily cron (`0 6 * * *`) for `GET /api/cron/notifications-drain`, which retries queued email and push jobs that the post-response drain could not finish. Protect it with `CRON_SECRET`; Vercel attaches the secret automatically. Hobby plans reject sub-daily cron expressions outright — the whole deployment fails at build registration — so keep the schedule daily; the `after()` drain delivers immediately and the cron is only the retry backstop. New environment variables are snapshotted per deployment, so redeploy after adding secrets.

### Custom domain

`youngohub.org` and `www.youngohub.org` are assigned to the `youngo-hub` project (Vercel → Settings → Domains). The registrar still needs the DNS records Vercel supplies — `A youngohub.org → 76.76.21.21` (apex) and `A www.youngohub.org → 76.76.21.21` or a `CNAME www → cname.vercel-dns.com`; delegating nameservers to `ns1/ns2.vercel-dns.com` also works. Vercel issues the HTTPS certificate after verification. The former Railway deployment is retired — nothing in this repository deploys there.

`APP_BASE_URL` is already `https://youngohub.org` in production, so generated links stay correct when DNS flips. Preview deployments leave `APP_BASE_URL` unset and resolve `VERCEL_BRANCH_URL`/`VERCEL_URL` automatically, so links generated on previews point at the preview. See [Vercel's domain guide](https://vercel.com/docs/domains/set-up-custom-domain).

## Release checks

The Payload schema is separate from the former Express database. Verify any member-data transfer in staging, back up the source, test restoration, and record a rollback plan. Do not seed a member database.

Check sign-in, member and staff flows, permission boundaries, mail, and migration results. `/healthz` only confirms that the process responds; it does not test the database. CI’s `Pre-production smoke` job builds the app, starts it against a disposable database, and exercises `/healthz`, the auth gate, login, and an authenticated member read before a merge can pass.

Record the deployed commit and database changes. Reverting application code does not automatically undo a schema change.

Code references: [Dockerfile](https://github.com/youngo-consitutency/hub/blob/main/Dockerfile), [cron and headers](https://github.com/youngo-consitutency/hub/blob/main/vercel.json), [migrations](https://github.com/youngo-consitutency/hub/tree/main/src/db/migrations), [Next.js configuration](https://github.com/youngo-consitutency/hub/blob/main/next.config.ts).

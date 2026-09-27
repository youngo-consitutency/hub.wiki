Deploy the Next.js/Payload app from the repository root. Confirm the intended project, database, environment, and commit before deployment.

## Railway

Use the `youngo-hub` service explicitly, with staging before production. The checked-in configuration builds with `npm run build`, applies `npm run migrate` before deployment, starts with `npm start`, and checks `/healthz`.

Set `DATABASE_URL`, `PAYLOAD_SECRET`, `APP_BASE_URL`, and `APP_ORIGIN`. Route the domain to the port supplied by Railway. Keep the HTTP content MCP as a separate service.

## Vercel

Use the Next.js framework and repository root. The former Express `vercel.json` entry point has been removed. Leave `STANDALONE_BUILD` unset.

Use the existing `youngo-hub` project in the `mashincar` scope. Its main address is [youngo-hub.vercel.app](https://youngo-hub.vercel.app). The production environment currently uses an isolated Neon database of fictional demo accounts and content, with delivery disabled. Do not create another project or seed the former member database.

After checks pass, deploy from the linked repository with `vercel deploy --prod --yes --scope mashincar`. A merge does not deploy this project automatically. Verify the address, sign-in and records after deployment.

### Custom domain

In the project's **Settings → Domains**, add the domain you control, such as `youngohub.org`, and optionally `www.youngohub.org`. Copy the exact DNS records Vercel supplies into your existing DNS provider. Choose one main address and redirect the other to it. Vercel issues HTTPS certificates after verification.

Set `APP_BASE_URL` and `APP_ORIGIN` to the new main HTTPS address and redeploy so sign-in and generated links use it. Adding a domain alone does not change these application settings. See [Vercel's domain guide](https://vercel.com/docs/domains/set-up-custom-domain).

## Release checks

The Payload schema is separate from the former Express database. Verify any member-data transfer in staging, back up the source, test restoration, and record a rollback plan. Do not seed a member database.

Check sign-in, member and staff flows, permission boundaries, mail, and migration results. `/healthz` only confirms that the process responds; it does not test the database.

Record the deployed commit and database changes. Reverting application code does not automatically undo a schema change.

Code references: [Railway](https://github.com/youngo-consitutency/hub/blob/main/railway.json), [build installation](https://github.com/youngo-consitutency/hub/blob/main/nixpacks.toml), [migrations](https://github.com/youngo-consitutency/hub/blob/main/src/db/migrations/index.ts), [Next.js configuration](https://github.com/youngo-consitutency/hub/blob/main/next.config.ts).

Deploy the Next.js/Payload app from the repository root. Confirm the intended project, database, environment, and commit before deployment.

## Railway

Use the `youngo-hub` service explicitly, with staging before production. The checked-in configuration builds with `npm run build`, applies `npm run migrate` before deployment, starts with `npm start`, and checks `/healthz`.

Set `DATABASE_URL`, `PAYLOAD_SECRET`, `APP_BASE_URL`, and `APP_ORIGIN`. Route the domain to the port supplied by Railway. Keep the HTTP content MCP as a separate service.

## Vercel

Use the Next.js framework and repository root. The former Express `vercel.json` entry point has been removed. Leave `STANDALONE_BUILD` unset.

The maintainer reports that the project is now named `youngo-hub` and `youngo-hub.vercel.app` currently serves a seeded preview. Verify that project and its environment variables in Vercel before promotion. A merge and `vercel --prod` are separate operations; a production URL is not proof that the database or permissions are ready for member data.

## Release checks

The Payload schema is separate from the former Express database. Verify any member-data transfer in staging, back up the source, test restoration, and record a rollback plan. Do not seed a member database.

Check sign-in, member and staff flows, permission boundaries, mail, and migration results. `/healthz` only confirms that the process responds; it does not test the database.

Record the deployed commit and database changes. Reverting application code does not automatically undo a schema change.

Code references: [Railway](https://github.com/youngo-consitutency/hub/blob/main/railway.json), [build installation](https://github.com/youngo-consitutency/hub/blob/main/nixpacks.toml), [migrations](https://github.com/youngo-consitutency/hub/blob/main/src/db/migrations/index.ts), [Next.js configuration](https://github.com/youngo-consitutency/hub/blob/main/next.config.ts).

# Deployment

These steps describe the root application’s checked-in Railway setup. Confirm the actual service, database, and source repository before deploying. The code alone cannot tell you which commit is live.

## Railway

Use the `youngo-hub` service explicitly, with a staging environment before production. The source repository is `youngo-consitutency/hub`.

The root configuration:

1. Installs dependencies, including the packages needed to build.
2. Builds with `npm run build`.
3. Applies database changes with `npm run migrate` before deployment.
4. Starts with `npm start`.
5. Checks `/healthz`.

Set `DATABASE_URL`, `APP_ORIGIN`, and production mode. Route the public domain to the port Railway supplies. Keep the email worker and HTTP content service separate from the web service.

## Before and after a release

Check that the intended commit passed GitHub checks. Back up the database before database changes, test the restore process, and review the pending migrations. The root migration runner records completed files and applies each new file in a transaction; it does not provide an automatic downgrade command.

After staging, check sign-in, one representative member flow, staff access, and the health endpoint. Repeat the relevant checks after production deployment. `/healthz` reports the configured storage mode; it is not a full database or application test.

Record the deployed commit and any database changes in the release notes. If a release fails, restoring older application code may not undo a database change. Decide on rollback or a forward fix based on the migration.

## Preview deployment

`api/index.js` and `vercel.json` provide a separate preview path. `READ_ONLY_PREVIEW=1` blocks most changes, but consultation contributions can be accepted when durable database storage is configured. Do not describe the preview as completely read-only in that case.

A working preview does not prove that membership, mail, or staff tools are ready for production. Do not reuse historical preview links as evidence of current service status.

## Hub v2

The root Railway setup does not deploy `hub-v2/`. It has different dependencies, database migrations, and configuration. Its Docker and Compose files need further work; see the [hub-v2 README](https://github.com/youngo-consitutency/hub/blob/main/hub-v2/README.md).

Code references: [Railway configuration](https://github.com/youngo-consitutency/hub/blob/main/railway.json), [build installation](https://github.com/youngo-consitutency/hub/blob/main/nixpacks.toml), [migration runner](https://github.com/youngo-consitutency/hub/blob/main/scripts/database/migrate.js), [preview restrictions](https://github.com/youngo-consitutency/hub/blob/main/server/app.js).

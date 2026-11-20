The Hub deploys to Vercel with its database on Supabase. Pull requests get a Vercel preview that uses a separate preview database. This page covers the pipeline end to end: what deploys where, what a preview proves, and the runbook for the things that go wrong.

## The topology

```mermaid
flowchart TB
    subgraph GitHub
        PR[Pull request]
        Main[main branch]
    end

    subgraph CI["GitHub Actions"]
        Verify["verify.yml<br/>lint · build · tests · MCP smoke · types drift"]
        Backup["backup.yml<br/>nightly encrypted dump"]
    end

    subgraph Vercel
        Preview["Preview deployment<br/>per-PR URL"]
        Prod["Production<br/>youngo-hub.vercel.app"]
    end

    subgraph Supabase["Supabase project"]
        PreviewDB["hub_preview database<br/>(own limited role)"]
        ProdDB["postgres database"]
    end

    PR --> Verify
    PR --> Preview --> PreviewDB
    Main --> Prod --> ProdDB
    Backup --> ProdDB
```

Every PR runs `verify.yml`: lint, build, the integration tests against a Docker Postgres with the full migration chain, the MCP handshake, and a check that the committed `payload-types.ts` matches the collections. Dependabot PRs run the same checks.

## The preview contract

- **Its own database.** Previews use the `hub_preview` database, whose role has no access to the production tables. They share one database, so it is disposable by design.
- **Migrations.** A preview build runs `payload migrate` against that database only when `HUB_MIGRATE_PREVIEW=1` is set on the Preview environment (`scripts/ci/vercel-build.mjs`). Without it previews never migrate.
- **No outbound side effects.** Previews never send email or push (`deliveryDisabled()` is true when `VERCEL_ENV` is `preview`).
- **Content only.** Production holds no member accounts yet. Once it does, refresh the preview database with scrubbed data, never a straight copy.

## Deploying to production

Production is the `main` branch on the existing Vercel `youngo-hub` project; do not create a second Vercel project. A production build runs `payload migrate` first and aborts on failure, so a bad migration never goes live. The ordering:

1. Merge to `main`; Vercel starts the build.
2. The build applies pending migrations to the production database, then builds the app.
3. Verify `/healthz` and spot-check a real flow.

Migrations stay backwards-compatible within a deploy: a schema change that would break the running code is split across deploys (expand first, contract once nothing uses the old shape).

## The database connection

`DATABASE_URL` is the Supabase transaction pooler (port 6543), stored as a write-only Vercel secret. `DATABASE_CA` holds Supabase's public root certificate, so the app verifies the server; never turn TLS verification off. Advisory locks in the code are transaction-scoped, which is what makes the transaction pooler safe.

## The runbook

**Preview database is stale or broken.** Refill it from production: `FORCE=1 scripts/ops/copy-database.sh` with the production session URL as the source and the preview URL as the target (see [[Backups]]).

**A migration failed partway.** Migrations run in a transaction where possible, so a failure usually leaves the database untouched. Check `payload_migrations` for what applied, fix the file, redeploy.

**Production database lost or damaged.** Restore the newest nightly backup ([[Backups]]).

**Notifications aren't arriving.** Check the outbox first: rows in `queued` mean the cron drain isn't firing (cron is configured in `vercel.json`); rows in `failed` carry the SMTP error.

**A member lost access after deploy.** Almost always a record whose `ends_at` passed, or a migration that changed role strings; check `unmappedRecords` in their access profile.

**Rollback.** Vercel keeps previous deployments: promote the last good one. If a migration already ran, roll back the code first, then decide whether the migration's `down()` needs to run.

## Invariants worth restating

- One Vercel project and one production database; previews live in a separate database.
- The MCP content service deploys separately, with its own `MCP_TOKEN`.
- No deploy step prints secrets or reset URLs; `PRINT_ADMIN_RESET_URLS` is an emergency opt-in for bootstrap only.

Supabase's free plan keeps no backups, so the Hub takes its own. This page covers what runs, the one-time setup, and how to restore.

## What runs

`.github/workflows/backup.yml` runs every night at 03:15 UTC and on demand (Actions → Database backup → Run workflow). It dumps the `public` schema as plain SQL, removes the column options only Supabase's Postgres understands (`scripts/ops/strip-pg-attver.awk`, which never touches data rows), compresses the result, encrypts it with [age](https://age-encryption.org) and keeps it as a workflow artifact for 30 days. Only ciphertext is ever stored, so a downloaded artifact is useless without the private key.

## One-time setup

- **`BACKUP_DATABASE_URL`** (GitHub Actions secret): the Supabase *session* pooler URL (port 5432) for the production project, without a query string. The workflow adds `sslmode=verify-ca` and checks the server against Supabase's published CA.
- **The age private key** stays offline, in the organisation's password manager. The matching public key is in the workflow file. If the private key is lost, every backup is unreadable.
- GitHub pauses scheduled workflows after 60 days without repository activity; a red or missing run in the Actions tab is the signal to look.

## Restore

1. Download the `hub-backup` artifact from a run in the Actions tab and unzip it.
2. Decrypt and decompress: `age -d -i hub-backup.key hub-YYYY-MM-DD.sql.gz.age | gunzip > restore.sql`
3. Load it into an empty database: `psql -v ON_ERROR_STOP=1 "$TARGET_URL" < restore.sql`. The dump drops and recreates the `public` schema, so it also works on a fresh database.
4. Run `npm run migrate` against it if the backup predates the newest migrations; it only applies what is missing.
5. Check the result: table count, `payload_migrations`, and a few real pages.

The target needs Postgres 17 or newer, matching the source's major version.

**Rehearsal.** On 2026-11-20 a backup of the live database was decrypted and restored into a scratch Postgres 17: 106 tables, 40 migrations, all row counts matching. A wrong key is rejected. Repeat the rehearsal after changing the backup pipeline, and once a year regardless.

## Moving the database

`scripts/ops/copy-database.sh` copies one live database into another (an empty target unless `FORCE=1`) and compares row counts afterwards. Set `PG_IMAGE` to the source server's major version. It uses the same filter as the backups, which is what lets data leave Supabase for a plain Postgres, such as the self-hosted server in [[Hosting-and-costs]].

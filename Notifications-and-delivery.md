Email and push delivery never happen inside the request that triggered them. Broadcasts and push campaigns enqueue rows in `notification_outbox`, return `202 Accepted` with a tracking id, and deliver in the background.

## Queue lifecycle

Each outbox row is one delivery job: `channel` (`email` or `push`), recipient, payload, `attempts`, `available_at`, `lease_until`, and a `deduplication_key`. Delivery claims a batch with `FOR UPDATE SKIP LOCKED` and a lease so two workers cannot take the same row. Failures reschedule with exponential backoff; a job becomes terminally `failed` after five attempts. The claim index (`available_at`, claimed state) keeps scans cheap.

Two paths run the drain:

- **`after()`** — the API response returns first, then the same serverless invocation drains the fresh batch before shutting down. This is the normal delivery path.
- **`GET /api/cron/notifications-drain`** — the Vercel daily cron, bearer-protected by `CRON_SECRET`. It is the retry backstop for leases that expired or `after()` runs that ran out of time. Keep the schedule daily — Hobby plans reject sub-daily crons at deploy registration.

## Channels

- **Email** (`src/lib/email.ts`, `notifications.ts`) — SMTP via `SMTP_URL` or discrete host settings; connect/greet/socket timeouts are set so a dead relay cannot hang the drain. `EMAIL_RECIPIENT_ALLOWLIST` restricts recipients in non-production. Optional categories (`digest`, `deadline`, `announcement`) honour member unsubscribe state; unsubscribe links are signed tokens (`EMAIL_UNSUBSCRIBE_SECRET`, falling back to `PAYLOAD_SECRET`) served by `/api/notifications/unsubscribe`. Provider delivery events arrive at `POST /api/notifications/provider-events` (`EMAIL_WEBHOOK_SECRET` header).
- **Push** (`src/lib/push.ts`) — VAPID web push. Jobs are per account; the worker resolves subscriptions, calls `deliverPush`, and `pruneEndpoints` removes expired endpoints inside the delivery path. `POST /api/push/test` stays synchronous on purpose — it is a single-device diagnostic.

## Demos and safety

`HUB_DEMO_MODE=true` suppresses all application delivery. Member PII stays out of errors — send failures record a code, not an address. Queued rows are inspectable through the staff-facing outbox listing.

## Errors elsewhere

All API errors follow `{ error: { code, message, fields? } }` from `src/lib/respond.ts`. Unhandled 500s are captured to Sentry (when `SENTRY_DSN`/`NEXT_PUBLIC_SENTRY_DSN` are set) through a shared scrubber that strips credentials, cookies and member-identifying fields before events leave the process.

# Configuration

Keep credentials in your local environment or deployment service’s secret settings. Never put them in the wiki, a public issue, or a committed example.

## Root application

| Setting | When to use it |
| --- | --- |
| `DATABASE_URL` | PostgreSQL connection; required in production |
| `APP_ORIGIN` | Website origin used for links and allowed requests; required in production and normally HTTPS |
| `PORT` | Server port; defaults to 8787, or the port supplied by the host |
| `NODE_ENV` | Use `production` only with the production requirements set |
| `READ_ONLY_PREVIEW=1` | Blocks most writes for a preview; database-backed consultation contributions are an exception |
| `ADMIN_EMAILS` | Comma-separated verified accounts for the explicit admin setup command |
| `TEST_DATABASE_URL` | Separate disposable database used by integration tests |

`LOCAL_DEMO=1` has strict development-only checks: a loopback website origin and a loopback database named `youngo_local_demo`. Do not use demo account scripts against a live database.

## Email

The root application sends mail through an SMTP provider. The background worker runs with `npm run worker`. Before enabling optional email, configure the provider, domain authentication, privacy notice, and a staging recipient list.

| Setting | Purpose |
| --- | --- |
| `EMAIL_ENABLED=true` | Enable optional queued email after setup |
| `SMTP_HOST`, `SMTP_PORT` | Mail server and port; port defaults to 587 |
| `SMTP_USER`, `SMTP_PASS` | Provider credentials when needed |
| `SMTP_SECURE=true` | Implicit TLS, normally with port 465 |
| `EMAIL_FROM`, `EMAIL_REPLY_TO` | Sender and optional monitored reply address |
| `EMAIL_UNSUBSCRIBE_SECRET` | Sign unsubscribe links |
| `EMAIL_WEBHOOK_SECRET` | Authenticate delivery-event requests |
| `EMAIL_ADDRESS_HASH_SECRET` | Optional separate secret for address fingerprints |
| `EMAIL_RECIPIENT_ALLOWLIST` | Limit staging mail to named test addresses |
| `EMAIL_MAX_PER_SECOND` | Queue rate; default 1 |
| `EMAIL_MAX_PER_DAY` | Optional-email daily limit; default 500 |
| `EMAIL_WORKER_POLL_MS` | Queue check interval; default 15000 milliseconds |
| `EMAIL_MESSAGE_DOMAIN` | Optional domain for message identifiers |

Account verification and password-reset paths also use mail configuration; `EMAIL_ENABLED` is not a universal switch for every mail path. Use test addresses and a test relay locally.

## Push notifications

Run `npm run setup:push` to generate keys. Configure `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, and `VAPID_SUBJECT` on the server. Set `VITE_VAPID_PUBLIC_KEY` before building the browser app. Only the public key belongs in the browser.

## GitHub feedback copying

`GITHUB_ISSUE_TOKEN` and `GITHUB_ISSUE_https://github.com/youngo-consitutency/hub` enable automatic copying of feedback into issues. The current code includes the report text, page details, and a Hub account identifier. It does not remove sensitive information from the member’s free text. Leave this off for a public repository unless a separate approved process prevents private information from being published.

## Other applications

Hub v2 needs its own `DATABASE_URL` and `PAYLOAD_SECRET`; use its [README](https://github.com/youngo-consitutency/hub/blob/main/hub-v2/README.md). The content service uses `HUB_ORIGIN`, Hub account credentials, and `MCP_TOKEN`; see [Agent tools](https://github.com/youngo-consitutency/hub/wiki/Agent-tools).

Code references: [runtime checks](https://github.com/youngo-consitutency/hub/blob/main/server/lib/config.js), [mail transport](https://github.com/youngo-consitutency/hub/blob/main/server/lib/notifications/transport.js), [GitHub feedback copying](https://github.com/youngo-consitutency/hub/blob/main/server/lib/githubIssues.js).

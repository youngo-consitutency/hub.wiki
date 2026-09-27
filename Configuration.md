Keep credentials in your local environment or deployment service’s secret settings. Never commit them or put them in the wiki.

## Application

| Setting | Purpose |
| --- | --- |
| `DATABASE_URL` | Required PostgreSQL connection for this app’s schema |
| `PAYLOAD_SECRET` | Stable secret for Payload authentication |
| `APP_BASE_URL` | Public URL used in links and application requests |
| `HUB_DEMO_MODE=true` | Suppress application email and push delivery in an isolated demo |
| `NEXT_PUBLIC_HUB_DEMO=true` | Show the demo notice; set before building |
| `PORT` | Next.js server port; default 3000 or the host-provided port |
| `STANDALONE_BUILD=1` | Enable standalone output for Docker; omit for Vercel and `next start` |

Use separate databases and credentials for local work, previews, staging, and production. The former Express `READ_ONLY_PREVIEW`, `LOCAL_DEMO`, and admin-bootstrap settings do not establish protections in this application.

## Email

Configure `SMTP_URL`, or `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, and `SMTP_SECURE`. Set `EMAIL_FROM` to the approved sender. Use a test relay for staging. The current email transport does not enforce `EMAIL_RECIPIENT_ALLOWLIST`; do not rely on that legacy setting.

`EMAIL_UNSUBSCRIBE_SECRET` signs unsubscribe links; `EMAIL_WEBHOOK_SECRET` protects delivery-event requests. Verify every account-email and notification flow before enabling real delivery. The former `npm run worker` command is not present; campaigns currently run through application handlers.

## Push notifications

The server needs `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, and `VAPID_SUBJECT`. The app supplies the public key through its API. Keep the private key server-side. CI generates temporary keys without sending notifications.

## Content service

The separate service needs `HUB_ORIGIN`, Hub account credentials, and `MCP_TOKEN`. Never give it `DATABASE_URL`. See [Agent tools](https://github.com/youngo-consitutency/hub/wiki/Agent-tools).

Code references: [app configuration](https://github.com/youngo-consitutency/hub/blob/main/src/payload.config.ts), [email transport](https://github.com/youngo-consitutency/hub/blob/main/src/lib/email.ts), [notifications](https://github.com/youngo-consitutency/hub/blob/main/src/lib/notifications.ts).

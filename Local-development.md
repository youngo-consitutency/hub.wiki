## Setup

Use Node.js 22.13 or later in the Node 22 series, or Node 24, with PostgreSQL. `nvm install` and `nvm use` select `.nvmrc`.

```sh
git clone https://github.com/youngo-consitutency/hub.git
cd hub
npm ci
createdb youngo_dev
export DATABASE_URL='postgres://localhost:5432/youngo_dev'
export PAYLOAD_SECRET="$(openssl rand -hex 32)"
npm run migrate
npm run dev
```

Open <http://localhost:3000>. Keep the local secret stable between sessions. Set the connection string for your local PostgreSQL account. The application has no database-free fixture mode.

## Database

Use a fresh database for Payload. Its schema is separate from the former Express schema; a successful fresh-database migration does not import existing member data.

The repository carries no data — content, catalogues and accounts all live in the database. `npm run seed` only provisions a Payload console login when `CONSOLE_EMAIL` and `CONSOLE_PASSWORD` are set. Tests provision their own accounts and content with random credentials. Manage content through `/console`; never point test commands at a live member database.

## Commands

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the development app on port 3000 |
| `npm run check` | Lint and build, including type checks |
| `npm run build` | Build the Next.js application |
| `npm start` | Serve the built app |
| `npm run migrate` | Apply Payload database migrations |
| `npm run test:int` | Run API tests against a running, migrated app |
| `npm run test:e2e` | Run Chromium browser tests |
| `npm run mcp:content` | Run the content MCP over stdio for assistants |
| `npm run mcp:content:http` | Run the HTTP content service (default port 8080) |
| `docker compose --profile container-dev up mcp` | Run the hosted MCP connector in a container alongside the app |

Install the test browser with `npx playwright install chromium`. Tests create temporary accounts and may change records. Use `TEST_BASE_URL=http://localhost:3001` with a matching server to test on another port. Push tests also need temporary `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, and `VAPID_SUBJECT` values on the test server. The [CI workflow](https://github.com/youngo-consitutency/hub/blob/main/.github/workflows/verify.yml) shows the complete disposable setup.

## Troubleshooting

- Missing packages: run `npm ci` with development dependencies enabled.
- Database errors: check the local connection and run migrations before seeding.
- Sign-in failures: check the correct account collection, stable secret, and seeded account state.
- Empty negotiation pages: not all private demo material is included in a public clone.
- A locked workspace: check verification, onboarding, and assigned responsibilities.

# Local development

These commands run the root React and Express application. For the separate Next.js version, use the [hub-v2 README](https://github.com/youngo-consitutency/hub/blob/main/hub-v2/README.md).

## Quick start

Use Node.js 22.13 or later in the Node 22 series. If you use nvm, `nvm install` and `nvm use` select the version from `.nvmrc`.

```sh
git clone https://github.com/youngo-consitutency/hub.git
cd hub
npm ci
npm run dev-all
```

Open <http://localhost:5173>. Vite serves the browser app and forwards requests to Express on port `8787`.

Without `DATABASE_URL`, the root server uses public sample content and ignored JSON files under `data/`. Keep `NODE_ENV` out of production mode for this setup. A public clone does not contain all private demo material, so some pages can be empty.

## Add a local database

With PostgreSQL installed and your local database account configured:

```sh
createdb youngo_dev
export DATABASE_URL='postgres://localhost:5432/youngo_dev'
npm run migrate
npm run dev-all
```

Adjust the connection string if your local PostgreSQL needs a username or password. The root scripts read exported environment variables; placing values in `.env` alone does not load them automatically.

Use a separate database for tests:

```sh
createdb youngo_test
DATABASE_URL='postgres://localhost:5432/youngo_test' npm run migrate
TEST_DATABASE_URL='postgres://localhost:5432/youngo_test' npm test
```

Test code can create and remove records. Never point it at a member database.

## Useful commands

| Command | What it does |
| --- | --- |
| `npm run dev-all` | Start the browser app and server |
| `npm run check` | Run content, format, lint, type, test, and build checks |
| `npm run format` | Apply code formatting; review the diff afterwards |
| `npm run content:check` | Check the public fixture file and group list |
| `npm run build` | Build the browser app into `dist/` |
| `npm start` | Serve the built app and API, normally on port 8787 |

For a built local preview, run `npm run build` followed by `npm start`.

## Common problems

- **Missing Vite or another package:** run `npm ci` from the root, with development dependencies enabled.
- **Port already in use:** stop the older local server before restarting. `dev-all` fixes the API port at 8787.
- **Empty negotiation pages:** the private demo fixture is not shipped in a public clone. Use an appropriately prepared local database.
- **Skipped tests:** check whether `TEST_DATABASE_URL` or optional local fixtures are missing. A skip is not a pass.
- **A locked workspace:** check account verification, course completion, and assigned responsibilities.

See [Configuration](https://github.com/youngo-consitutency/hub/wiki/Configuration) for optional settings.

# Accessibility audits and local demo data

See [[Design-system]] for the design system and the accessibility bar.

The design system is documented on the [[Design-system]] page. Colours, radii and spacing live in `design/tokens/*.json` (editable in Figma with Tokens Studio) and are generated into CSS:

```sh
npm run design:build     # tokens -> src/member/styles/tokens.generated.css
npm run design:check     # fails if any colour pair or working-group theme is below WCAG 2.2 AA
HUB_URL=http://localhost:3000 npm run design:groups   # working groups that have no theme yet
```

Accessibility and layout are measured, not assumed. Against a local server (never the member database on port 5433):

```sh
# isolated database with fictional demo data
docker run -d --name youngo-design-pg -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=youngo_design -p 127.0.0.1:5440:5432 postgres:16
export DATABASE_URL=postgres://postgres:postgres@localhost:5440/youngo_design PAYLOAD_SECRET="$(openssl rand -hex 32)"
npm run migrate
DEMO_DATASET=../docs/Hub-demo/dataset.json npx tsx scripts/setup/seed-demo.ts --apply   # a dry run without --apply; refuses non-local or non-empty databases

npm run build && HUB_DISABLE_RATE_LIMIT=1 npm start &
A11Y_EMAIL=member@demo.test A11Y_PASSWORD=... npm run a11y   # axe at 320/390/820/1280 + keyboard, focus, text-spacing checks
```

`npm run types:ratchet` fails if the number of untyped `AnyValue` uses grows.

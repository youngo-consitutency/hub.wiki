# Architecture

One Next.js application serves the public website, the signed-in member app and a small content console. Payload CMS owns the data model and sessions. PostgreSQL holds everything. There is no separate API server.

```
Browser ─┬─ /, /our-work, /about, /signin …  Next pages (src/app/(site)), React from src/member
         ├─ /hub#/calendar …                  one Next page; the Hub routes itself in the URL hash
         ├─ /cms                              Payload admin, content editing only
         └─ /api/…                            Payload REST + our own endpoints (src/endpoints)
                                                │
                       Payload local API ───────┤─── raw SQL (pg pool) for the platform modules
                                                ▼
                                          PostgreSQL (Supabase in production)
```

## The request path

1. **Browser → `/api/<path>`.** `src/payload.config.ts` registers `domainEndpoints` (about 265 routes, one file per domain in `src/endpoints/`). Each handler is wrapped in `endpoint()` (`src/lib/respond.ts`), which turns thrown `ApiError`s into `{ error: { code, message, fields? } }` with the right status. Payload's own generated REST is on the same prefix but is closed for writes (`serverWrites` in `src/lib/collectionAccess.ts`); the one exception is the content console editing `content-documents`.
2. **Authenticate.** `accounts` is the only auth collection. Sign-in is `POST /api/auth/login` (rate limited, upgrades legacy scrypt hashes on first success) and sets an HttpOnly `payload-token` cookie. No token is kept in JavaScript.
3. **Authorise.** Handlers call guards from `src/lib/accounts.ts` (`requireVerifiedMember`, `requireCwMember`) and `src/lib/access.ts` (`getAccessProfile`, `hasCapability`). Authority is never read from a title on the account; it is derived (next section).
4. **Act.** The handler validates input (hand-written checks and, in places, zod), then writes through the Payload local API with `overrideAccess: true`, or through raw SQL for the platform modules. It writes an audit row (`src/lib/audit.ts`) for anything that matters.

## Who may do what: authority records

`authority-records` is the single source of power. Each row is time-bounded, scoped (platform, team, working group, body, organisation, negotiation) and evidenced. `AUTHORITY_ROLES` in `src/lib/authority.ts` is the controlled vocabulary: a role maps to capabilities, to a council seat, and may require active Constituency Work (`requiresCw`). `deriveAuthority()` turns the active rows into an `AccessProfile`: team roles, working-group assignments, council seats and a capability set such as `content.publish` or `council.vote`. Rows that match no role map are counted and denied, never widened. If every officer lapses, `scripts/setup/grant-authority.ts` is the audited way back in (see `AGENTS.md`).

Account state is separate from authority: `memberStatus`, `hubAccessStatus`, `membershipTrack` and `constituencyWorkStatus` decide whether someone is a verified member and whether they hold Constituency Work (`src/lib/accountStatus.ts`).

## Data

- **Payload collections** (`src/collections/`, 59) are the schema. Migrations are in `src/db/migrations/` and are the only way the schema changes. `src/payload-types.ts` is generated from them.
- **Raw SQL** (`requirePgPool`) is used where Payload's API is awkward: the decision/council platform (`src/modules/platform/`), negotiation tracking (`src/modules/negotiation/`), organisation seats, and anything needing a transaction across tables. About two thirds of data access goes through Payload and one third through SQL; both sit on the same database.
- **Content** (page copy, FAQs, policies, the course) lives in `content-documents`: JSON blobs read publicly and edited at `/cms` by accounts holding `content.publish`. The repository carries no content.

## The member interface (`src/member/`)

- **Routing.** Site pages are real Next routes. The signed-in app lives at `/hub` and keeps its own pages in the URL hash (`/hub#/calendar/some-event`), resolved by `src/member/hub/routes.tsx` against a route registry (`src/member/lib/routes.ts`) that also feeds the sidebar, tab bar and command palette, filtered by what the account may open. `src/member/lib/router.ts` decides whether a link is a real navigation or a hash change.
- **Data.** `src/member/lib/api.ts` wraps `fetch` and SWR. `useApi<T>(path)` uses the path as its cache key and returns `{ data, error, loading, retry }`; it does not show the previous result under a new path unless a list or search opts in with `{ keepPrevious: true }`, and it does not retry 4xx responses. A failed request throws an `ApiRequestError` (status, code, field errors); read it with `errorMessage`, `fieldErrors`, `errorCode` and `errorStatus` rather than casting. Pages render loading, error and empty states through `<Async query={...}>` in `components/ui.tsx`.
- **Response types.** `src/shared/contracts.ts` holds the response shapes the API views build and the UI renders (events, submissions, groups, people, the feed). Declare the type at the call site (`useApi<FeedResponse>('/feed')`) instead of annotating callbacks with `AnyValue`; add or adjust a contract when you change a view in `src/lib/content.ts` or `src/lib/views.ts`.
- **Errors.** Each Hub page renders inside a `react-error-boundary` keyed by its hash path (`src/member/hub/HubRoutes.tsx`), so one crash does not stick across navigation. A chunk that fails to load after a deploy triggers one reload.
- **Look.** See [[Design-system]]. Tokens are generated from `design/tokens/`.

## Typing conventions

`AnyValue` (an alias for `any`) is nearly gone; `npm run types:ratchet` fails if its count grows. Keep it that way:

- **Server data:** use Payload's generated types in `src/payload-types.ts`. `req.payload.find/findByID/create/update` already return typed documents for a literal collection slug, so do not cast them. A relationship field is `number` or the populated document: use `idOf` from `src/lib/narrow.ts`. A JSON column is not trustworthy: check `Array.isArray`/`typeof` before use. Raw SQL: declare a row interface and call `pool.query<Row>(...)`.
- **Untrusted input:** request bodies (`readBody`) are `Doc`, an object of unknown values. Narrow fields with `typeof` checks; never treat a body as typed.
- **What the client receives:** describe it once in `src/shared/contracts.ts` (events, groups, people, the feed, the content documents, and so on), next to the view function that builds it, and declare it at the call site: `useApi<FeedResponse>('/feed')`, `apiPost<{ note: string }>(...)`, `useDocument<PoliciesDoc>('policies')`. The type is a claim about the endpoint, so change both together.
- **The signed-in member** is `Account` (with `access: AccountAccess`) from `src/member/lib/types.ts`. Helpers that only read a few fields (`viewerOf`, `canManageGroups`) take a small structural type instead, so tests can pass partial accounts.
- **Components:** props use native element props (`ButtonProps extends ComponentPropsWithoutRef<'button'>`) rather than index signatures; handlers use `ChangeEvent`/`FormEvent`; failed requests are read with `errorMessage`/`fieldErrors`/`errorCode`, never `(e as any).message`.
- **No escape hatches:** no `!` non-null assertions, no `@ts-ignore`, and a cast only at a true boundary with a one-line comment saying why.

Typing a screen against the real response often finds bugs (a field the server never sends, an id compared as number against string). Fix them and say so in the pull request.

## Sign-up and email confirmation

Registering does not create an account. `POST /api/auth/register` validates the form, stores it encrypted in `pending_registrations` (24 hours, deleted on use) and emails a confirmation link; the reply is always the same `202 { pendingVerification: true }`, whether or not the address already has an account. If it does, the email says so and points to sign-in and password reset instead. Opening the link (`GET /api/auth/confirm-registration`) only shows a page, so mail scanners cannot trigger it; its button (`POST`) creates the account with the email already verified and signs the person in. Login and forgot-password do their slow work in the same time for unknown and known addresses. In production the form returns 503 if email is not configured; elsewhere the link is printed to the server log. Tests read sign-up emails from the folder in `HUB_CAPTURE_EMAIL_DIR` (set on the test server and in CI), never set it on a deployed environment.

## Security headers and caching

`next.config.ts` sets frame blocking (CSP `frame-ancestors 'none'` and `X-Frame-Options`), `nosniff`, a referrer policy and HSTS on every route. The service worker (`public/sw.js`) never caches `/cms` pages. Public endpoints read with `overrideAccess`, so they must strip members-only fields in the view (for example `draftUrl` in `submissionView`) and send the shared-cache header only for responses that carry nothing private.

## Things that happen without a request

- **Notifications.** Anything that should reach members is queued in `notification_outbox`. Delivery of email (nodemailer) and web push (`web-push`, `public/sw.js`) honours each member's preferences and normally runs right after the action; a daily cron (`/api/cron/notifications-drain`, 06:00) is the backstop that retries failures. The same slot purges expired guardian enquiries. Previews and `HUB_DELIVERY_DISABLED` never send.
- **Decisions.** `/api/cron/decisions-sweep` (06:30) closes consultations and votes whose windows have passed. Council decisions follow consultation, red/grey flags, consensus or a vote with quorum (`src/lib/decisions.ts`, `decisionRuntime.ts`). Elections are run on Belenios; the Hub keeps candidates, screening and results.
- **Sign-up cleanup.** `/api/cron/pending-registrations-purge` (07:00) deletes sign-ups nobody confirmed within 24 hours.
- Both crons authenticate with `CRON_SECRET`.

## Agents and the Intelligence adapter

- **Intelligence** (`POST /api/intelligence/query`, and Hub search) answers only from evidence the asker may see, with citations and a verification caveat. The hard rules are in `AGENTS.md`.
- **MCP.** `mcp-content/` (HTTP, also deployable as a Neon Function) and `mcp-youngo/` (gateway) let authorised agents add content and propose changes through the same HTTP API, so review queues and the audit trail still apply. They never receive `DATABASE_URL`.

## Deployment

Vercel project `youngo-hub`, Supabase Postgres (transaction pooler, TLS checked against `DATABASE_CA`). A production build runs `payload migrate` first, then `next build` (`scripts/ci/vercel-build.mjs`); previews migrate their own database only when `HUB_MIGRATE_PREVIEW=1` is set. CI is `.github/workflows/verify.yml`, and a nightly workflow backs the database up ([[Backups]]). What it costs and how far free tiers go: [[Hosting-and-costs]].

## Where to start for a change

| You want to…                    | Look at                                                                                         |
| ------------------------------- | ----------------------------------------------------------------------------------------------- |
| Add an API route                | a file in `src/endpoints/`, register it in `index.ts`, wrap in `endpoint()`, guard it, audit it |
| Change who can do something     | `AUTHORITY_ROLES` in `src/lib/authority.ts`                                                     |
| Add a field or table            | a collection in `src/collections/` plus a migration                                             |
| Add a Hub page                  | a page in `src/member/pages/`, an entry in `src/member/lib/routes.ts`                           |
| Change colours, radius, spacing | `design/tokens/*.json`, then `npm run design:build`                                             |
| Check accessibility             | `npm run a11y` against a local, disposable database                                             |

## Checks

`npm run check` runs token contrast, the `AnyValue` ratchet, unit tests, lint and a production build. `npm run test:int` needs a running server (started with `HUB_DISABLE_RATE_LIMIT=1`; push tests also need `VAPID_*` keys, which can be throwaway) and a migrated, disposable database (`*_test`, `*_ci`, `*_smoke`, `*_design` or `*_scratch`); the tests refuse anything else. The `AnyValue` ratchet fails if the count grows; run `node scripts/ops/any-ratchet.mjs --update` after you reduce it.

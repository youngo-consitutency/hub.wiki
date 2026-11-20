# Hosting and costs

How much it costs to run the Hub, how far the free tiers go, and what to do about it. Prices and limits were checked against each provider's own pages on 2026-11-19; they change, so recheck before committing. Anything not confirmed on an official page is marked **unverified**.

## Where things stand (2026-11-20)

Production moved from Neon to a Supabase free project the day Neon's free allowance ran out (its storage limit counts every branch, and the per-PR preview branches had filled it). The Supabase project uses the transaction pooler, verifies TLS with Supabase's CA (`DATABASE_CA`), refuses plaintext connections and has its Data API switched off. The Supabase free plan keeps no backups, so a nightly encrypted dump runs instead ([[Backups]]). Previews use a separate `hub_preview` database with its own limited role in the same instance. The plan for the long term is still the self-hosted server below; `scripts/ops/copy-database.sh` moves the data there.

## What the Hub runs on

| Piece                         | Used for                                                                              | Where it is configured                                          |
| ----------------------------- | ------------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| Vercel (project `youngo-hub`) | Next.js app, API routes, two daily crons                                              | `vercel.json`, `scripts/ci/vercel-build.mjs`                    |
| Supabase Postgres (free plan) | All data, including member photos and appeal proofs (`bytea` columns), rate limits    | `DATABASE_URL`, `DATABASE_CA`, `src/db/migrations`              |
| SMTP provider                 | Sign-in, reset, verification and notification email (any SMTP works, via `nodemailer`) | `SMTP_*`, `EMAIL_FROM`                                          |
| Web push                      | Browser notifications                                                                 | `VAPID_*` (keys you generate yourself, no provider)             |
| Sentry                        | Error reports (already scrubbed of personal data)                                     | `SENTRY_DSN`                                                    |
| GitHub                        | Code, CI, issue mirroring                                                             | `.github/workflows`                                             |
| MCP services, Hindsight       | Agent tools and memory (separate processes, optional)                                 | `mcp-content`, `mcp-youngo`, `HINDSIGHT_API_KEY`                |

Nothing else is a paid dependency: web push, the avatar library, rate limiting and search all run inside the app and database.

## How far the free tiers go

| Service              | Free limit (official unless marked)                                                                                                                           | Fit for ~3,700 members                                                                                                                                                                                                       |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Vercel Hobby         | 1M function invocations, 4 CPU-hours active CPU, 100 GB transfer, 300 s functions, 100 deploys/day. Terms: Hobby is for "personal or non-commercial use" only. | Usage probably fits if traffic stays modest (4 CPU-hours is the tightest number). **The terms are the real risk**: they don't mention nonprofits, so a community organisation is a grey area and Vercel can ask you to upgrade. |
| Neon Free (retired for production, 2026-11-20) | 100 CU-hours compute per month, 1 GB storage per project (20 GB across projects), compute sleeps after 5 minutes idle, 6 h restore window, no overage billing. | Storage is the question: photos and proofs live in the database. When storage or compute runs out, writes fail or compute stops until the next month. A 6-hour restore window is also thin for a member database.                |
| Brevo (email) free   | 300 emails per day (vendor claim, **unverified** against Brevo's help centre); SMTP relay may need support activation.                                         | Fits the Hub's design: the daily cron drains at most 200 queued notifications. A single announcement to all 3,700 members would take about 13 days at this cap.                                                              |
| Resend free          | 3,000 emails/month, 100/day (third-party figure, **unverified**).                                                                                             | Smaller than Brevo.                                                                                                                                                                                                          |
| Amazon SES           | $0.10 per 1,000 emails (third-party figure, **unverified**; AWS reportedly changed SES pricing in July 2026).                                                  | Effectively free at this volume (3,700 members is about 37 cents per full broadcast), but needs a verified domain and a request to leave the sandbox.                                                                       |
| Sentry Developer     | About 5,000 errors per month, one user (third-party figure, **unverified**).                                                                                  | Fits if errors stay rare; turn on sampling so a bug cannot burn the quota in an hour.                                                                                                                                       |
| GitHub               | Free for public repositories, including Actions minutes.                                                                                                      | Fits.                                                                                                                                                                                                                        |
| Cloudflare Workers   | 100,000 requests/day, 10 ms CPU per request, 5 cron triggers.                                                                                                 | Too small to host this app (Payload and Next.js need far more than 10 ms CPU). Useful only for a DNS/CDN layer in front.                                                                                                    |

## Three ways to run it

**A. Stay free: Vercel Hobby + Neon Free + Brevo + Sentry free (about $0/month).**
Works today at this size, with two real risks: Vercel can require Pro because the Hobby terms say non-commercial, and Neon Free's compute and storage caps can stop the database mid-month. Acceptable as a stopgap, not as the long-term home of a member database.

**B. Cheap managed: Vercel Pro + Neon paid (roughly $25 to $40/month, estimate).**
Pro is $20 per developer seat per month (viewer seats are free) and removes the non-commercial question. Neon's paid plans are usage-based with no monthly minimum, so the bill follows compute hours; the exact figure depends on traffic and should be read from Neon's pricing page, not this estimate. This is the lowest-effort path that is safe for real member data.

**C. Self-host: one VPS (about €6 to €10/month including backups, estimate).**
The repository already builds a standalone Docker image (`Dockerfile`, `docker-compose.yml`, `STANDALONE_BUILD=1`). One small VPS runs the app, Postgres and a reverse proxy with no per-request limits. Hetzner used to be the cheapest, but its official page now lists the 2 vCPU / 4 GB plan at €16.99 to €19.99 and shows every plan unavailable, so it is not an option today. Oracle's Always Free Arm instance is free but its allowance and idle-reclaim rules have changed (a halving in June 2026 is reported but **unverified**), so it is risky for the only copy of member data. The cost is people-time: you own updates, backups, monitoring and restores. Only choose this if someone will reliably do that.

## Other vendors compared (self-host and PaaS)

Prices from each vendor's own page on 2026-11-19 unless marked **unverified**; all exclude VAT.

| Option                                                  | Monthly cost for this app                                                                                                                        | Notes                                                                                                                                                                                                                                                   |
| ------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| DigitalOcean droplet, Postgres on the same machine      | $12 (1 vCPU, 2 GiB, 50 GiB) or $24 (2 vCPU, 4 GiB, 80 GiB), plus daily backups at 30% of the droplet price ($3.60 or $7.20)                       | About $16 to $31 all in. The cheapest sane size is the 2 GiB droplet; Next.js builds need more memory than that, so build the Docker image in CI and pull it, or add swap. Backups are the droplet's, not a database's: also dump Postgres off-site.   |
| DigitalOcean droplet plus managed Postgres              | Droplet $12 plus managed Postgres from about $15 (1 GiB, 1 vCPU, 10 GiB+ storage; storage is billed separately, so read the calculator)           | About $27 and up. You stop owning database upgrades and backups; DigitalOcean's page doesn't state retention or connection limits, so check before relying on it.                                                                                       |
| DigitalOcean nonprofit credits                          | Up to $2,500 one-time, valid one year                                                                                                            | Aimed at registered nonprofits (501(c)(3) or the local equivalent). I could not confirm the live status of the programme; ask DigitalOcean. Their Open Source Credits programme has stopped accepting applications.                                    |
| Hetzner (VPS)                                           | Official page: CPX22, 2 vCPU / 4 GB / 80 GB, €16.99 (Helsinki) or €19.99 (Germany), IPv4 included                                               | No longer the cheap default: the €5 plans seen in older articles are gone from the official page, and on 2026-11-19 every plan showed "currently unavailable". Skip unless it comes back in stock.                                                    |
| Fly.io, Render, Railway (PaaS)                          | Roughly $5 to $15 for a small always-on app with Postgres on Fly or Railway; Render about $7 for a web service plus a separate Postgres fee      | Third-party estimates that conflict (**unverified**). You get deploys and TLS without running a server, but the always-on, Postgres-heavy shape of this app makes usage billing hard to predict; their free tiers are not meant for a member database. |
| Oracle Cloud Always Free                                | $0                                                                                                                                               | Allowance and idle-reclaim rules have changed (**unverified** halving in June 2026). Not for the only copy of member data.                                                                                                                              |

**What a droplet changes.** You trade limits and the Hobby-terms question for responsibility: no per-request caps and a fixed bill, but you handle updates, TLS (use Caddy), firewall, backups and restores. The repository already supports it (`Dockerfile`, `docker-compose.yml`). Two things to remember if you leave Vercel: the cron jobs in `vercel.json` must be recreated (`deploy/crontab` does this: a host cron calling `/api/cron/notifications-drain`, `/api/cron/decisions-sweep` and `/api/cron/pending-registrations-purge` with `Authorization: Bearer $CRON_SECRET`), and set `TRUST_PROXY=1` so the rate limiter reads the client address from your reverse proxy.

**My ranking for a member database that must stay up and cheap:** (1) a small VPS (OVHcloud VPS-1/VPS-2 or a DigitalOcean droplet) with off-site backups, about $5 to $16 (see the next section); (2) Vercel Pro + Neon, about $25 to $40, if nobody wants to run a server; (3) the free stack only as a stopgap.

## The cheapest practical setup (research, 2026-11-19)

**Target: about $6 to $10 a month plus about $11 a year for the domain, no per-request limits.**

| Piece                  | Choice                                                                                                                                           | Cost (official page unless marked)                                                                                                  |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------- |
| Domain                 | Register `youngo-constituency.org` (or similar) at [Cloudflare Registrar](https://www.cloudflare.com/products/registrar/): sold at cost, free WHOIS privacy | About $11.20 a year for `.org` (third-party figure; the registry raised its wholesale price to $11.00 on 2026-06-01). Namecheap's renewal is about $19 a year, so avoid it. |
| DNS, CDN, TLS          | Cloudflare free plan in front of the server                                                                                                      | $0; also absorbs junk traffic and caches the public pages.                                                                          |
| Server                 | OVHcloud VPS-1 (2 vCores, 4 GB RAM, 40 GB NVMe, unlimited traffic), or VPS-2 (4 vCores, 8 GB, 75 GB) for headroom                               | From $4.54 or $8.50 a month. A daily backup of the previous 24 hours is included. Datacentre locations were not on the page: pick an EU one for GDPR.       |
| App and database       | `docker compose` on that server: the Hub image, Postgres 16, Caddy for TLS. Build the image in GitHub Actions and pull it, so the server never builds | $0 (GitHub Actions and GHCR are free for public repositories). The repository already has `Dockerfile` and `docker-compose.yml`. |
| Off-site backup        | Nightly `pg_dump` to a Cloudflare R2 bucket, kept 30 days                                                                                        | R2 free tier: 10 GB-month, then $0.015 per GB-month, no egress fees. A member database this size stays inside the free tier.        |
| Email sending          | Brevo free (300 a day, vendor claim) or Amazon SES                                                                                               | SES is $0.10 per 1,000 emails à la carte ($0.16 on the Essentials plan), so a full 3,700-member broadcast costs well under $1.      |
| Organisation mailboxes | [Google Workspace for Nonprofits](https://www.google.com/nonprofits/offerings/workspace/) (free, up to 2,000 users) or Cloudflare Email Routing (free forwarding) | $0, once Google verifies the organisation.                                                                                          |
| Errors and uptime      | Sentry free tier plus a free uptime pinger                                                                                                       | $0                                                                                                                                  |

**Total: about $5 to $9 a month for the server plus about $1 a month for the domain.** Compare: Vercel Pro ($20 per seat) plus Neon's paid plan (Launch is $0.106 per compute-hour and $0.35 per GB-month, so an always-on small database is about $22 a month by Neon's own example) comes to about $42 a month, with a 7-day restore window.

**What you take on:** updates, firewall, a tested restore, and recreating the two crons on the server's crontab (see "What a droplet changes" above). Run Postgres on the same VPS only with the nightly R2 dump and a restore rehearsed once; keep `TRUST_PROXY=1` behind Caddy and Cloudflare so the rate limiter sees real client addresses. Coolify or Dokploy add a web dashboard for deploys and scheduled backups, but they cost 1 to 4 GB of RAM and another thing to patch; plain `docker compose` plus Caddy is the smaller, easier-to-maintain choice.

**Moving from Vercel:** point the new domain at the server, set `APP_BASE_URL` to it, move `DATABASE_URL` and the secrets, run `npm run migrate` once, then switch DNS. Keep the Vercel deployment until the new site has run a week.

**Domain tips:** buy it in an organisation account (not a personal one), turn on registrar lock and auto-renew, and keep a second named contact. If you want mail on the domain, add SPF, DKIM and DMARC records for whichever sender you choose so notifications do not land in spam.

## Credits that could cover hosting for a year or more

These need a registered nonprofit, usually validated through TechSoup, and none applies if YOUNGO is not a legal entity:

- **Microsoft Azure:** a $2,000 annual grant (Microsoft's own nonprofit guide; one third-party page says $3,500, so trust Microsoft).
- **AWS:** nonprofit credits through TechSoup, amounts vary by country ($1,000, $2,000 or $5,000), valid 12 months.
- **Google Workspace for Nonprofits:** free mailboxes, as above. I could not confirm Google Cloud credits.
- **Vercel Open Source Program** and **DigitalOcean's nonprofit credits** (up to $2,500, one year) are listed in the next section.

Credits only pay for that provider, so using them means running the same compose stack on an Azure or AWS virtual machine. A small VM there costs more per month than OVHcloud, so the credits would cover roughly a year at best; weigh that against moving twice.

## Using a partner NGO's status

YOUNGO is a UNFCCC constituency, not a legal entity, so any programme that needs a registered nonprofit has to go through a partner organisation that is one. This is workable and common, with these conditions:

- **What the partner unlocks:** Google Workspace for Nonprofits (free mailboxes), the Azure ($2,000 a year) and AWS (via TechSoup) credits, DigitalOcean's nonprofit credits, TechSoup discounts, and the Vercel Open Source Program (fully open-source nonprofits can apply). Verification goes through TechSoup or each provider with the partner's registration documents.
- **Who owns the accounts:** the partner would be the account holder for anything it enrols. Make sure at least two named YOUNGO people have admin access (not only the partner's staff), and write down who can add or remove admins, so a change of partner never locks YOUNGO out of its own database or domain.
- **Credit terms:** credits usually must be used for the nonprofit's own programmes. Hosting the Hub under a partner's credits is fine only if the partner formally runs the Hub as its programme, so agree that in writing before building on it.
- **Data protection:** the Hub holds members' personal data, including minors' data (see the safeguarding and data-protection policies). Whoever owns the hosting account becomes a data processor or controller in GDPR terms. Put a short data-processing agreement in place with the partner, keep the server in the EU, and keep backups encrypted with a key held by YOUNGO's own named people.
- **The domain:** keep registering `youngo-constituency.org` yourself (or in an account jointly controlled by two named people), even if hosting runs through the partner. A domain is the one thing that cannot be rebuilt if access is lost.
- **Fallback:** the plan above (a small VPS at about $5 to $9 a month) costs so little that it can be paid directly if a partner's credits expire or the arrangement ends. Treat credits as a bonus, not the foundation.

## Money you can apply for

- **Vercel Open Source Program:** $3,600 in platform credits over three years. Fully open-source nonprofits can apply, and the Hub's public repository fits. Applications are currently closed; the page gives no reopening date, so check it regularly. Credits cover Vercel usage (Pro seats included), not Neon or email.
- **Neon:** the startup programme (up to $200K for VC-backed, up to $1,000 for self-funded) is for startups, and I found no nonprofit programme.
- **Sentry:** third-party pages say nonprofit and open-source discounts exist; the terms are **unverified**, so ask Sentry directly.
- A fund or donor covering hosting is realistic here, because the whole bill is small. The EUACC tools in this workspace can search EU programmes if you want to look for one.

## Measure before deciding

Run these read-only against the production database (a maintainer, never from an agent session) and read the usage pages in Vercel and the email provider:

```sql
SELECT pg_size_pretty(pg_database_size(current_database())) AS database_size;

SELECT relname, pg_size_pretty(pg_total_relation_size(oid)) AS size
FROM pg_class WHERE relkind = 'r' AND relnamespace = 'public'::regnamespace
ORDER BY pg_total_relation_size(oid) DESC LIMIT 10;

SELECT date_trunc('month', created_at) AS month, count(*) AS notifications
FROM notification_outbox GROUP BY 1 ORDER BY 1 DESC LIMIT 6;
```

Vercel: Usage tab for Active CPU hours, invocations and transfer over the last 30 days. Neon: the monthly CU-hours and storage. These four numbers decide between A, B and C.

## Cheap wins in the code

- **Keep the database small:** member photos and appeal proofs are stored as `bytea`. Resize photos on upload (`sharp` is already a dependency) and cap proof size; this alone decides whether Neon's 1 GB fits.
- **Email budget:** keep the drain at 300 per day or fewer on the free email tier, and send announcements as one digest rather than per event.
- **Fewer function calls:** the public catalogue endpoints already send a shared-cache header; extend that to any other read that carries nothing private, so the CDN answers instead of a function.
- **Sentry:** set a low error sample rate in production so one loop cannot exhaust the monthly quota.
- **Rate limiter:** it now keeps counters in Postgres (`rate_limits`), which adds a small write per limited request; at this size that is negligible, but it is one more reason compute must stay awake.

## Recommendation

Production is on path A today (Vercel plus a Supabase free database). Take the Vercel Open Source Program application as soon as it reopens, and plan to move to path B if Vercel asks for Pro or the Supabase free caps are hit. Keep path C as the fallback if funding is not found, because its running cost is small and the app already supports it. Whatever you pick, set up an off-site database backup first: Neon Free's six-hour restore window is not enough for a membership database.

Open decisions for the organisation: whether a member database should run on a free plan at all; who owns the Vercel, Neon and email accounts (an organisation account, not a personal one); and who is the named person for restores.

A demo is a running Hub with fictional accounts and records stored in a separate hosted database. It uses the normal sign-in, API and permission checks.

The current [hosted demo](https://youngo-hub.vercel.app) uses the original `youngo-hub` Vercel project. Its production address serves fictional data from an isolated Neon branch; a separate Vercel project is unnecessary.

## Isolation

Create an empty database with the current schema. For Neon, a **schema-only branch** copies the structure without copying member records. An ordinary branch may copy data too, so it is not equivalent.

Confirm the target host and verify that account and content tables are empty before importing anything. Never seed the live member database. Do not run initial migrations again against a schema-only copy that already contains the tables.

## Configuration

| Setting | Demo value |
| --- | --- |
| `DATABASE_URL` | The isolated demo database connection |
| `PAYLOAD_SECRET` | A separate, stable random secret |
| `APP_BASE_URL` | The demo deployment URL |
| `HUB_DEMO_MODE` | `true`; suppresses application email and push delivery |
| `NEXT_PUBLIC_HUB_DEMO` | `true` at build time; shows the demo notice |

Do not supply real mail, push or external-service credentials. The banner is a notice, not a permission boundary. Setting only the banner flag does not disable delivery.

## Accounts and records

Keep fictional identities, passwords and content in a private file outside the repository. Use reserved addresses such as `example.invalid`, label the environment clearly and use unrelated fictional names. Keep a manifest of imported record IDs so the dataset can be maintained without deleting unrelated records.

Provision accounts through Payload so passwords are hashed normally. The `scripts/lib/accountSpec.ts` helper also creates scoped assignments and induction progress; drive it from a throwaway script or `payload.create` calls in a controlled provisioning script. `npm run seed` only creates a Payload console login when `CONSOLE_EMAIL` and `CONSOLE_PASSWORD` are set — it never creates member accounts or content.

Load content through the authorised server tools or Payload’s Local API against the confirmed demo database. The Local API can bypass access checks, so it belongs in a controlled provisioning script, never a public endpoint or a browser bundle.

Include public events and resources, group assignments, proposals at different stages, an election and operational requests. The interface should still show honest empty, loading, error and access-denied states when records or permissions are absent.

## Verification and maintenance

Check sign-in with a normal member, a scoped contact and a reviewer. Confirm that a member cannot reach another role’s restricted actions, that public feeds omit private links and that no email or push message leaves the environment.

Keep credentials out of public documentation, screenshots and issue comments. Rotate shared demo passwords when access changes. Demo records do not prove a real election, policy approval or funding transfer has happened.

Refresh dates deliberately before demonstrations. Do not make old events appear current by silently shifting them in the interface.

# Deployment, integrations and operations — CarbonTrack

Status: **proposed runbook, not a record of an existing deployment**. No source repository, host, Shopify app, database or production URL exists yet. Runtime: one Next.js full-stack application with server-side Shopify import/calculation modules and PostgreSQL. Exact commands and variable names below are proposed and must be pinned to the implementation at M1.

## Client-owned prerequisites

- One Node.js-supported host/managed Next.js environment with HTTPS, one PostgreSQL database and private configuration/export storage if used.
- One client-owned Shopify store/app with the approved fields/scopes and order webhook or read method (CT-01), plus the approved badge/methodology surface. Checkout-extension eligibility must be confirmed; otherwise use the approved post-purchase/page surface.
- Client sustainability owner supplies factor source/version/formula/units/rounding (CT-02), missing weight/distance behavior (CT-03), badge wording/placement (CT-04), synthetic orders and acceptance signatory.
- The client pays Shopify, hosting and related fees directly. No carbon-accounting, offset or certification provider account is required.

## Provider-specific readiness

Close CT-01 to CT-04 before activation. Verify the Shopify connection/HMAC or approved read method, field mapping, factor approval and missing-input behavior in a development store with synthetic orders. Confirm the badge/methodology page and ensure no certified/offset claim appears. A provider or input failure must produce an honest unavailable/estimate-blocked state, not a fabricated footprint.

## Environment separation

Use separate synthetic development, staging and production stores, databases and factor versions. Proposed configuration names (final names are implementation-defined and must appear in a redacted `.env.example`):

- `APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET` — application origin, PostgreSQL and operator session.
- `SHOPIFY_SHOP_DOMAIN`, `SHOPIFY_API_KEY`, `SHOPIFY_API_SECRET`, `SHOPIFY_SCOPES`, `SHOPIFY_WEBHOOK_SECRET` — approved store access and webhook verification.
- `FACTOR_SET_VERSION`, `ESTIMATE_ROUNDING_MODE`, `MISSING_INPUT_POLICY` — approved calculation configuration.
- `BADGE_SURFACE`, `BADGE_PUBLISH_ENABLED` — approved post-purchase/page surface and publish guard.
- `BACKUP_RETENTION_DAYS`, `LOG_LEVEL` — recovery baseline and sanitized logging.

Never commit Shopify tokens, customer order data, factor approval evidence or session secrets. Use synthetic orders until production retention/access is approved.

## Proposed commands and deployment sequence

1. Pin Node.js and dependencies in the lockfile. Install with `npm ci`, run checks with `npm test` and build with `npm run build`.
2. Provision PostgreSQL. Back up before migration, then apply the controlled migration (proposed `npx prisma migrate deploy`). Restrict network and database access.
3. Deploy staging with `npm run start` behind HTTPS. Configure the Shopify development-store webhook/read path with raw-body HMAC verification where applicable. Run F1–F4 smoke and failure cases: denied scope, missing weight/distance, unapproved factor and publish failure.
4. Verify hand-calculated estimates for representative synthetic orders, factor/version/rounding, missing-input labels and methodology/badge output. Confirm no estimate appears for blocked inputs and no certified/offset wording is present.
5. Deploy production only after client approval. Record version, migration, factor version and smoke result. Keep the previous release for rollback; schema rollback may require a forward fix or restore.

## Backups, retention and recovery ownership

The client owner/technical contact owns database backups and Shopify/app recovery. Proposed baseline until CT-05 closes: daily encrypted PostgreSQL backups with seven daily copies, stored separately from production credentials. Restore at least one isolated sample before M3 and after material schema changes. Order/factor/estimate retention and deletion require written agreement. Recovery point/time and acceptable data loss are not sold as an SLA.

## Monitoring and cost control

Observe Shopify auth/webhook failures, import errors, blocked estimates, publish failures, database health and backup age. Alert through one client-approved channel without order payloads or secrets. Track Shopify/hosting usage against the approved cap; no offset or certification spend is implied.

## Minimal incident runbook

- **Shopify outage/expired token:** pause imports/publishing, preserve queued work, re-authorize and replay idempotently; verify no duplicate orders/estimates.
- **Incorrect factor/estimate:** unpublish the badge, preserve factor/version evidence, obtain sustainability-owner correction and identify affected estimates.
- **Order/data exposure:** revoke affected access/keys, stop public badge/data shares, preserve sanitized evidence and notify the client owner.
- **Bad deploy/migration:** stop writes, compare version/migration, roll back only if schema-compatible; otherwise forward-fix or restore with approval.

Support contact, production URL, actual commands, health path, observability destination and recovery test results are required at handover and currently **not supplied**.

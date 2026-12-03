# Architecture — CarbonTrack

Status: proposed minimal design for the ₹30,500 bounded pilot. No source code, migrations or runtime behavior is claimed to exist. Decision records are in `adr/`.

## Deployment shape and modules

**One Next.js full-stack application with server-side domain modules.** Modules: operator identity/Shopify connection → order import/validation → factor approval/versioning → estimate calculation/review → methodology/badge publish → public read-only badge → audit/error handling. Every mutation passes server-side validation and store-scope authorization. No certified-accounting, offset or universal checkout-injection module exists.

Data flow: verified Shopify order → input validation → approved factor version → decimal estimate → operator review → methodology/badge publish. Import/calculation is idempotent and retryable; publishing is an explicit operator action. Missing inputs or provider failures leave visible state and no fabricated estimate.

## Conceptual data model and access

- `Order(id,businessId,shopId,sourceOrderId,inputSnapshot,status,importedAt)` — Operator read; Worker create/update. Unique shop + source order ID.
- `FactorSet(id,businessId,name,source,status)` — Operator read/write/approve; Worker read.
- `FactorVersion(id,factorSetId,version,units,formula,values,rounding,approvedBy,approvedAt)` — Operator read/write/approve; Worker read. Immutable once used.
- `Estimate(id,orderId,factorVersionId,inputSnapshot,kgCO2e,assumptions,calculationVersion,status,reviewedBy)` — Operator read/review; Worker create/calculate; Public read only published fields.
- `Methodology(id,businessId,version,text,limitations,badgePlacement,status,publishedAt)` — Operator read/write/publish; Public read published only; Worker read.
- `ProviderEvent(id,businessId,providerEventId,payloadHash,processedAt)` — Worker create; unique provider event ID.
- `AuditEntry(actor,action,resource,timestamp,outcome)` — Operator read; service append. Redact Shopify tokens and buyer fields.

All entities carry stable IDs, business scope and created/updated timestamps. Estimates store the exact input/factor/calculation versions. Foreign keys prevent cross-store/order/factor relationships. Exact indexes/retention are implemented after CT-01 to CT-05 close.

## State flow and invariants

`imported → inputs_validated → estimated → reviewed → displayed`

- Valid import creates `imported`; duplicate source order IDs return the existing order.
- Inputs/factors valid: `imported → inputs_validated`; missing/invalid inputs remain `imported` with a visible reason.
- Successful calculation: `inputs_validated → estimated`; operator review: `estimated → reviewed`.
- Publish methodology/badge: `reviewed → displayed`; unpublish/retire removes public display without deleting evidence.
- Factor/input changes after estimation create a new estimate version and require re-review; old displayed versions remain auditable.

Reject actions that do not apply to the current state and use version guards on factor/estimate/publish mutations. A failed provider action preserves retryable state and visible evidence. No public badge view changes estimate or publish state.

## Security and privacy model

- Single-store scope. Every order, factor, estimate and methodology query checks business ownership; public routes expose only published estimate/methodology/limitations.
- Use one maintained operator auth mechanism with secure sessions. Worker may import/calculate but cannot approve factors or publish. Public has no admin/order access.
- Verify Shopify HMAC over the raw payload where webhooks are used, reject stale/replayed events and persist before acknowledging. Validate approved fields, units, formula and rounding; parameterize database access.
- Store Shopify tokens server-side and rotate at handover. Minimize buyer PII and keep it off public pages/logs. Record audit entries for import, factor approval, review, publish and denied attempts.
- Use development stores and synthetic orders until production approval. Agree retention/backup and provider terms before live orders.

## Product-specific safety / design decisions

- No certified green, audited-emissions or offset claim is made.
- Unverified factors cannot imply environmental certification; only the approved factor version is used.
- Missing weight/distance follows the approved block/fallback and never becomes an invented zero.
- Checkout-extension eligibility is a gate; otherwise the approved post-purchase/page surface is used.

These decisions are recorded with Status, Context, Decision and Consequences in `adr/`.

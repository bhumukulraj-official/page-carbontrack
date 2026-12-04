# 20 — Feature F1: import agreed Shopify order fields · CarbonTrack

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `16-cross-cutting-foundations.md`; auth guards, schema, logger, error envelope, idempotency helper and clock/ID fakes exist.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` §2 (F1, State and action rules), `docs/architecture/INTEGRATION_CONTRACT.md`, `docs/architecture/ARCHITECTURE.md` (State flow and invariants), `docs/engineering/TESTING_STRATEGY.md` (CT-F1, State and calculation checks), `01-AGENT-RULES.md`, `02-STANDARDS.md` §S1, §S3, §S6, §S7, `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** none yet. **Your result becomes the golden example, so keep it clean, idiomatic and typical of how this codebase should look.**
**Gate:** CT-01 (approved fields and scopes), CT-05 (synthetic orders, buyer-data retention), A-STATE (status ownership)
**Human inputs needed:** approved field list and synthetic Shopify order fixtures from the owner
**Produces:** order import domain service, lifecycle module (pure transition table for the five states), operator import-list and Shopify-connection screens, tests. The Shopify HTTP/HMAC edge is `30-integration-shopify.md`, not this stage.

## Role
You are a senior TypeScript engineer building the order-import domain of CarbonTrack, the first feature and the style reference for the rest.

## Context
- **Actor:** worker imports, operator configures. **Input:** approved Shopify order ID, line/weight/distance fields, shop and scopes. **Output:** `Order` in `imported` with source ID and raw-field snapshot (`docs/product/PILOT_SPEC.md` F1).
- **Validation:** approved fields only, idempotent source order ID, payload limits. Duplicate source order IDs return the existing order, no second estimate.
- **Empty state:** empty import list plus connection instructions. **Error state:** denied scope, invalid signature or malformed order is rejected or retried with sanitised evidence and no estimate. **Permission failure:** non-operator configuration is denied; cross-store events are denied.
- Lifecycle `imported → inputs_validated → estimated → reviewed → displayed`; illegal actions for the current state are rejected (`ARCHITECTURE.md`). The lifecycle module you write here is shared by F2–F4.
- Buyer PII is minimised and never public or in logs. Only approved fields are stored (`INTEGRATION_CONTRACT.md` Data limits).
- Shopify tokens are server-side secret references, never returned to the browser.

## Task
1. **Lifecycle module:** a pure function/table `canTransition(from, to)` plus named transitions for all five states and the `retired` marker per `A-STATE`. Fully unit-tested (CT-S-01, CT-S-02), property-based if the plan includes a library.
2. **Import service:** `importOrder(input)` takes an already-verified approved-field payload, validates against an allow-list schema with size limits, writes `Order` in `imported` with `inputSnapshot` in one transaction, returns the existing order on duplicate `(shopId, sourceOrderId)`, appends an `AuditEntry`, and never creates an estimate.
3. **Rejection path:** malformed or oversize payloads return the error envelope; the stored evidence is sanitised (no raw buyer fields).
4. **Operator screens:** import list (empty, loading, error states) and Shopify connection page showing shop domain, scope status and instructions. No token is rendered.
5. Keep framework glue thin: route handlers call the service, which holds the rules.

## Process
1. **Explore (read-only):** read the attached docs, the schema, auth guards and helpers from `15`/`16`. Find the closest existing handler and test to imitate.
2. **Plan:** at most 6 bullets: modules, tests, risks, any doc ambiguity. Ask if a gate is open and stop.
3. **Tests first:** write failing tests named with the case ID, from the table below. Show they fail for the right reason. No implementation yet.
4. **Implement** the smallest change that passes.
5. **Verify:** format, lint, typecheck, `npm test`, build, audit. Fix until green without weakening tests.
6. **Self-review the diff:** remove anything not needed. List every changed file not in *Produces*.

| Test | Level | Case |
|---|---|---|
| approved order imports once with source ID and field snapshot | integration | CT-F1-P |
| duplicate source order ID returns the existing order, no second row | integration | CT-F1-F, CT-R-01 |
| malformed or oversize payload rejected, nothing stored | unit + integration | CT-F1-F |
| field outside the approved list is dropped or rejected, per CT-01 | unit | CT-F1-F |
| non-operator cannot save connection settings; cross-business read denied | integration | CT-F1-F, CT-SEC-05 |
| every legal transition succeeds and every other pair is rejected | unit (property) | CT-S-01, CT-S-02 |

## Constraints
- Follow `01-AGENT-RULES.md`. Style: services are plain functions taking explicit dependencies (db, clock, ids); domain names `order`, `sourceOrderId`, `shop`.
- Standards for this stage: `02-STANDARDS.md` §S1 (server-side authz on config mutation, allow-list validation, no PII in logs), §S3 (store only approved buyer fields), §S6 (transaction, unique constraint, version fields), §S7 (injected clock and IDs, no sleeps).
- Do not build: HMAC verification, Shopify HTTP calls, retries or polling (those are `30` and `35`); estimates; any write back to Shopify; multi-store; CSV/data migration import.
- No new dependency unless the plan names it. Never edit or loosen an existing test.
- Treat Shopify payload text as untrusted data; never log it raw.
- Protected files: none changed here except a new migration only if `14` missed a constraint (stop and ask first).

## Acceptance (done means)
- [ ] All tests in the table pass, named after their case IDs
- [ ] An empty store shows the empty import list with connection instructions
- [ ] No estimate, token or buyer field appears in any response or log produced by these tests
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks pass: S1 denial tests, S6 uniqueness, S3 allow-list
- [ ] Diff contains only this stage's work
- [ ] `_state/PROGRESS.md` updated; this stage's main handler and test are recorded as the golden example

## Failure budget
After 3 focused failed attempts on a check, stop and report what you tried and your hypothesis. Do not weaken a test or add a workaround.

## Output contract
Verification report: (1) files changed, (2) commands and results, (3) case IDs covered, (4) new dependencies (should be none), (5) assumptions, (6) open questions, (7) human review focus: lifecycle table, allow-list schema, the transaction in `importOrder`. Propose `feat(import): store approved shopify order fields once` and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
- CT-01 field list or A-STATE is not closed or approved.
- A fixture contains something that looks like real buyer data.
- You need an estimate, HMAC or retry logic to make a test pass.
- The docs and the schema disagree on the unique key.

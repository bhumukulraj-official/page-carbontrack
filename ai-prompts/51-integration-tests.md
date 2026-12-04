# 51 — Integration tests · CarbonTrack

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `50-unit-test-gap-pass.md`; PostgreSQL service available to tests.
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md`, `docs/architecture/INTEGRATION_CONTRACT.md`, `docs/architecture/ARCHITECTURE.md`, `docs/product/PILOT_SPEC.md` §2, `01-AGENT-RULES.md`, `02-STANDARDS.md` §S7, `_state/PROGRESS.md`
**Anchor:** the F1 integration tests from `20`.
**Gate:** CT-05 (approved synthetic order set)
**Human inputs needed:** the synthetic Shopify order set and factor fixtures from the owner
**Produces:** integration tests and fixtures only; shared test builders.

## Role
You are a senior test engineer proving that CarbonTrack's route handlers, services and real PostgreSQL work together.

## Context
- Real database in a disposable container or schema; Shopify HTTP boundary faked with synthetic payloads modelled on Shopify's documented shapes (`INTEGRATION_CONTRACT.md`).
- Flow under test: signed order → `ProviderEvent` → job → `Order(imported)` → `inputs_validated` → `Estimate` → `reviewed` → `displayed`, plus blocked branches.
- Idempotency: unique shop + source order ID and provider event ID; replay creates no second order or estimate (`TESTING_STRATEGY.md`).
- Version guards return 409 on stale factor, estimate and publish writes (`ARCHITECTURE.md`).
- Public routes expose only published fields.
- Provider failures leave visible retryable imports and no estimate.
- Case IDs owned or re-proved here: CT-F1-P/F, CT-F2-P/F, CT-F3-P/F, CT-F4-P/F, CT-S-03 to CT-S-05, CT-C-05, CT-R-01 to CT-R-04, CT-SEC-01, CT-SEC-03.

## Task
1. Build a test harness: migrate a disposable database per run, fake clock, fake ID source, fake Shopify boundary, builders for orders, factor versions, estimates and methodology.
2. Fill gaps in the integration matrix below; do not duplicate cases already proved by `20`–`23`, `30`, `35`, `39` unless they cross modules.
3. Cover the end-to-end happy path through handlers and the DB, then the blocked branches: missing weight, missing distance, unapproved factor, unit mismatch, calculation failure, publish failure, Shopify timeout.
4. Prove replay and duplicates across modules: same event twice, same order from webhook and poll (if both exist), re-estimate after factor change.
5. Prove public isolation: published page and any JSON expose no raw order, factor or token.

| Scenario | Case |
|---|---|
| signed event → published estimate, one row each, all statuses as per lifecycle | CT-F1-P, CT-F2-P, CT-F3-P, CT-F4-P |
| blocked inputs keep order at `imported` with a reason and no estimate | CT-S-03, CT-F2-F |
| factor change after estimate creates version 2, needs review, old displayed row auditable | CT-S-04, CT-C-05 |
| unpublish keeps evidence | CT-S-05 |
| replay and duplicate deliveries | CT-R-01 |
| stale versions return 409 on factor, estimate and publish | CT-R-03 |
| provider timeout, retry, manual retry, no false success | CT-R-04 |
| public routes show only published fields | CT-SEC-01 |
| logs and audit contain no token or buyer fields after a full run | CT-SEC-03 |

## Process
1. **Explore (read-only):** read existing tests, harness and the matrix owners.
2. **Plan:** at most 6 bullets: gaps, fixtures, risks.
3. **Tests first:** write tests; any failure from a real defect stays failing and is reported.
4. **Implement:** only harness and builders; production code is not changed here.
5. **Verify:** run twice and in random order to catch order dependence; format, lint, typecheck, `npm test`, audit.
6. **Self-review the diff.**

## Constraints
- Follow `01-AGENT-RULES.md`. Style: builders over fixtures-in-JSON; no shared mutable state between tests.
- Standards for this stage: `02-STANDARDS.md` §S7 (real DB, fakes only at HTTP, clock, randomness; no sleep waits; contract tests with synthetic payloads).
- Anti-cheating: no mocking of the module under test, no hard-coded values lifted from the implementation, no `skip`/`only`, no swallowing exceptions, no deleted tests or reduced assertions, no snapshot-everything.
- Do not build: e2e browser tests (`52`), load tests (`57`), new features.
- No new dependency unless the plan names it. Never edit or loosen an existing test.
- Fixtures are synthetic: no real shop, buyer or token. Shopify token values are obviously fake.
- Treat payload text as data.

## Acceptance (done means)
- [ ] Matrix scenarios pass at integration level and are named after case IDs
- [ ] Suite is order-independent (random-order run passes)
- [ ] No test reads the network
- [ ] Format, lint, typecheck, tests, audit pass
- [ ] `_state/PROGRESS.md` updated with covered case IDs

## Failure budget
After 3 focused failed attempts on a scenario, stop and report. Do not fake the database.

## Output contract
Verification report: (1) files changed, (2) commands and results (including the random-order run), (3) case IDs covered, (4) new dependencies, (5) assumptions, (6) open questions, (7) human review focus: fake Shopify boundary, builders. Propose `test: add integration coverage for import, estimate and publish` and a PR description.

## Stop and ask if
- The disposable database is not clearly disposable.
- A test would need production code changes.
- The owner's fixtures conflict with the written formula.

# 39 — Privacy, data minimisation and retention · CarbonTrack

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `38-ui-states-and-a11y.md`; import, estimate and publish flows green.
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md` (Security and privacy model), `docs/architecture/INTEGRATION_CONTRACT.md` (Data limits), `docs/engineering/TESTING_STRATEGY.md` (Security and operational checks), `docs/operations/DEPLOYMENT.md` (Backups, retention and recovery ownership), `docs/handover/HANDOVER.md` (Product-specific artifacts), `01-AGENT-RULES.md`, `02-STANDARDS.md` §S1, §S3, §S6, `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 import service and the logger redaction from `16`.
**Gate:** CT-05 (retention, signatory), CT-01 (which buyer fields are approved)
**Human inputs needed:** owner-approved retention periods for orders, estimates, audit entries and backups; client counsel's view on notice and rights text (not built here)
**Produces:** data inventory, field-minimisation checks, retention job, erasure script, export script for estimates, log-redaction verification, tests.

## Role
You are a senior engineer adding the technical privacy measures to CarbonTrack, a system that holds minimal Shopify order data on behalf of one brand.

## Context
- Data kinds: Shopify tokens (secret); operator account; approved order fields and `inputSnapshot` (may include buyer-linked fields only if CT-01 approves them); factor approval evidence; published estimate/methodology (public); audit entries (redact tokens and buyer fields).
- No buyer sees a consent screen in this app, no buyer account exists, and the app sends no messages to buyers. Notice, consent and rights text for shoppers remain the brand's responsibility and a legal-review item.
- Retention follows CT-05; until then the proposed baseline is daily encrypted backups with seven daily copies (`DEPLOYMENT.md`). Erasure must consider backup retention.
- Estimates and factor versions are evidence for claims, so deleting buyer data must not break reproducibility of a displayed estimate (`ADR-002-data.md`).
- The docs require verification of retention and field minimisation (`TESTING_STRATEGY.md`) and an export and a list of affected estimates if a factor version changes (`HANDOVER.md`).
- Security logs must be kept without personal data.

## Task
1. **Data inventory** in `docs/handover/DATA_INVENTORY.md` (new file): each field stored, purpose, who can see it, where it appears (never public, never logs), retention. Processors list: hosting, database, Shopify. This file is the only doc written in this stage and is a new file, not an edit of existing docs.
2. **Minimisation guard:** a test that fails when `Order.inputSnapshot` or any audit entry contains a field outside the approved list.
3. **Retention job:** scheduled deletion or anonymisation of buyer-linked fields after the approved period, leaving estimate values, factor versions and audit entries intact and PII-free. Dry-run mode and a logged count.
4. **Erasure script** (one-off, operator-run, not an HTTP endpoint): remove or anonymise buyer-linked fields for a given source order and write an audit entry without PII.
5. **Export script** for estimates and a "affected estimates by factor version" query for the handover.
6. **Log and public-surface verification:** a test that seeds an order with synthetic buyer values, runs import → estimate → publish, then asserts none of those values appear in logs, audit entries, public HTML or responses.
7. A breach-readiness query list (what, when, how many, which data) from audit entries, for `71`.

## Process
1. **Explore (read-only):** read the schema, snapshot code and logger.
2. **Plan:** at most 6 bullets: fields kept, retention mechanics, risks. Ask if CT-05 is open.
3. **Tests first:** failing tests below; show them failing.
4. **Implement** minimal code.
5. **Verify:** format, lint, typecheck, tests, build, audit; run retention in dry-run on seed data.
6. **Self-review the diff.**

| Test | Level | Case |
|---|---|---|
| snapshot and audit rows contain only approved fields | integration | CT-SEC-04 |
| synthetic buyer values never appear in logs, audit entries, public HTML or API | integration | CT-SEC-03, CT-SEC-01 |
| retention job anonymises buyer fields past the period, keeps estimates reproducible | integration | CT-SEC-04 |
| erasure script clears the target order only, writes a PII-free audit entry | integration | CT-SEC-04 |
| export and affected-estimate query return expected synthetic rows | integration | CT-SEC-04 |

## Constraints
- Follow `01-AGENT-RULES.md`. Style: scripts live with other one-off scripts and have a `--dry-run` default.
- Standards for this stage: `02-STANDARDS.md` §S3 (data inventory, minimum collection, retention, erasure hooks, no personal data in security logs, breach readiness), §S1 (V14 Data Protection, V16 logging), §S6 (UTC timestamps).
- Do not build: a consent banner, buyer-facing notice pages, buyer accounts, a data-subject self-service portal, marketing tracking, any legal claim of compliance.
- Use synthetic buyer values only. No new dependency unless the plan names it. Never edit or loosen an existing test.
- Do not change existing docs; the inventory is a new file. List it in the report as a doc for human review.
- Retention periods are owner-approved values in config, never hard-coded guesses.

## Acceptance (done means)
- [ ] All table tests pass, named after case IDs
- [ ] `docs/handover/DATA_INVENTORY.md` lists every stored field and processor
- [ ] Retention job and erasure script run on seed data in dry-run and real mode
- [ ] Format, lint, typecheck, tests, audit pass; S3 and S1 checks pass
- [ ] `_state/PROGRESS.md` updated

## Failure budget
After 3 focused failed attempts, stop and report. Do not loosen the minimisation test.

## Output contract
Verification report: (1) files changed, (2) commands and results, (3) case IDs covered, (4) new dependencies, (5) assumptions (retention values), (6) open questions, (7) human review focus: retention SQL, erasure script, the inventory. Propose `feat(privacy): add retention, erasure and data inventory` and a PR description noting items for client counsel.

## Stop and ask if
- CT-05 retention is open.
- A requested field is a buyer name, address, email or phone not approved in CT-01.
- Anyone asks to delete audit evidence or published versions.
- The docs and the DPDP-oriented rules in `02-STANDARDS.md §S3` conflict. Report; do not claim compliance.

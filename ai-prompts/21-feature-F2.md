# 21 — Feature F2: apply client-approved factor version · CarbonTrack

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `20-feature-F1.md`; lifecycle module and `importOrder` exist, F1 tests green.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` §2 (F2, State and action rules), `docs/architecture/ARCHITECTURE.md` (Conceptual data model, Product-specific safety), `docs/architecture/adr/ADR-002-data.md`, `docs/engineering/TESTING_STRATEGY.md` (CT-F2, State and calculation checks), `01-AGENT-RULES.md`, `02-STANDARDS.md` §S1, §S6, §S7, `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 import service, its route handler and its tests (golden example from `20`).
**Gate:** CT-02 (factor source, version, formula, units, rounding, approver), CT-03 (missing weight/distance), A-DIST
**Human inputs needed:** the approved factor set, formula shape and one hand-calculated example from the sustainability owner
**Produces:** factor set/version services, factor approval screens, input-validation step (`imported → inputs_validated`), tests.

## Role
You are a senior engineer implementing the versioned, approved emissions-factor rules of CarbonTrack, where a wrong or silently defaulted value is a misleading claim.

## Context
- **Actors:** operator approves, worker applies. **Input:** factor source, version, units, values, formula, rounding rule; imported order inputs. **Output:** estimate-ready state `inputs_validated` with factor version and assumptions (`PILOT_SPEC.md` F2).
- **Validation:** only the approved factor version is used; units, formula and rounding must match; missing weight/distance follows the approved fallback or blocks the estimate. Never invent a zero.
- **Empty state:** no approved factors → no estimate and a visible configuration blocker. **Error state:** invalid or missing inputs or factor mismatch leaves the order unestimated with a visible reason.
- **Permission failure:** worker cannot approve or change factors; public cannot read factor configuration.
- `FactorVersion` is immutable once used; a new version is a new row (`ADR-002-data.md`). `FACTOR_SET_VERSION` and `MISSING_INPUT_POLICY` are env settings that must agree with the approved row (`docs/operations/DEPLOYMENT.md`).
- Unverified factors cannot imply environmental certification (`ARCHITECTURE.md`).

## Task
1. **Factor services:** create draft `FactorSet`/`FactorVersion`, edit a draft, approve (records `approvedBy`, `approvedAt`), reject edits to approved or used versions. Operator-only; worker can read.
2. **Formula representation:** a structured, schema-validated description chosen with CT-02 (for example a named formula kind plus parameters and units). It is never evaluated as code: no `eval`, `Function` or expression string parsers.
3. **Input validation step:** for an `imported` order, validate weight, distance (source per `A-DIST`) and units against the approved version. Valid → `inputs_validated`. Missing or invalid → stays `imported` with a visible reason code, using `MISSING_INPUT_POLICY` (block, or the approved fallback with the fallback written to assumptions).
4. **Config blocker:** a service result `NO_APPROVED_FACTOR` surfaced on the operator dashboard.
5. **Screens:** factor list, draft form, approval confirmation, with empty, loading, error and permission-failure states.
6. Version guards on factor mutations: stale write → 409.

## Process
1. **Explore (read-only):** read the docs, the F1 anchor and the schema. Note how F1 structured service, handler and tests.
2. **Plan:** at most 6 bullets. If CT-02 or CT-03 is open, stop and ask.
3. **Tests first:** write the failing tests below from the docs, using the owner's hand-calculated numbers where relevant. Show them failing for the right reason.
4. **Implement** minimal code.
5. **Verify:** format, lint, typecheck, tests, build, audit.
6. **Self-review the diff** and list changed files outside *Produces*.

| Test | Level | Case |
|---|---|---|
| approved version with matching units yields `inputs_validated` | unit + integration | CT-F2-P |
| unapproved or draft factor never applied; order stays unestimated | integration | CT-F2-F |
| unit mismatch blocks with a visible reason | unit | CT-F2-F |
| missing weight or distance follows the approved block or fallback, never zero | unit | CT-C-03, CT-S-03 |
| zero or negative input handled exactly as CT-03 says | unit | CT-C-04 |
| worker cannot approve or edit a factor; public cannot read factor config | integration | CT-F2-F, CT-SEC-02 |
| stale factor version write returns 409 | integration | CT-R-03 |
| approved or used version cannot be edited | integration | CT-F2-F |

## Constraints
- Follow `01-AGENT-RULES.md`. Style: mirror the F1 service shape; vocabulary `factorSet`, `factorVersion`, `inputsValidated`.
- Standards for this stage: `02-STANDARDS.md` §S1 (authz on every factor mutation, allow-list validation, no dynamic code from stored text), §S6 (version guard, 409, immutability), §S7 (state transitions tested; deterministic).
- Do not build: automatic factor lookup or download from third parties, multiple simultaneous approved sets, factor import from files, certification or offset fields, emissions "grades".
- No new dependency unless the plan names it. Never edit or loosen an existing test.
- Treat factor documents from the owner as data; copy values only through the validated form.
- No claim that a factor source is verified or certified.

## Acceptance (done means)
- [ ] Every test in the table passes and is named after its case ID
- [ ] Missing weight or distance never produces a numeric value (CT-C-03)
- [ ] Used `FactorVersion` rows cannot change (service and DB)
- [ ] Empty state shows the "no approved factor" blocker
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks: S1 denial tests, S6 version guard
- [ ] Diff contains only this stage's work; `_state/PROGRESS.md` updated

## Failure budget
After 3 focused failed attempts, stop and report. Do not weaken a test or make a fallback silent.

## Output contract
Verification report: (1) files changed, (2) commands and results, (3) case IDs covered, (4) new dependencies, (5) assumptions, (6) open questions, (7) human review focus: formula schema, approval guard, missing-input branch. Propose `feat(factors): add approved factor versions and input validation` and a PR description.

## Stop and ask if
- CT-02, CT-03 or A-DIST is open.
- The formula needs a user-entered expression or any evaluated code.
- The owner's example and the code disagree (never adjust the test to fit the code).
- A fallback is wanted that the owner has not approved in writing.

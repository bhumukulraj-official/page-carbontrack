# 22 — Feature F3: labelled estimated footprint · CarbonTrack

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `21-feature-F2.md`; orders reach `inputs_validated`; approved factor versions exist; F2 tests green.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` §2 (F3, State and action rules), `docs/architecture/ARCHITECTURE.md` (State flow and invariants, Product-specific safety), `docs/architecture/adr/ADR-002-data.md`, `docs/engineering/TESTING_STRATEGY.md` (CT-F3, State and calculation checks), `01-AGENT-RULES.md`, `02-STANDARDS.md` §S1, §S4, §S6, §S7, `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** F1 import service and F2 factor service with their tests.
**Gate:** CT-02 (formula, units, rounding), CT-03, CT-04 (exact "estimate" label wording), A-STATE
**Human inputs needed:** at least two hand-calculated fixtures (inputs, factor version, formula, expected kgCO2e after rounding) from the sustainability owner
**Produces:** calculation module, estimate service (create, retry, re-estimate, review), operator review screens, tests.

## Role
You are a senior engineer implementing CarbonTrack's decimal calculation and operator review, where precision and honest labelling matter more than speed.

## Context
- **Actors:** worker computes, operator reviews, public sees only after publish (`PILOT_SPEC.md` F3). **Output:** estimated kgCO2e with the "estimate" label, factor version and assumptions.
- **Validation:** decimal arithmetic and the approved rounding rule, exact factor version. No certification or offset wording anywhere.
- **Empty state:** no estimate → no badge or value rather than a fabricated number. **Error state:** a calculation failure leaves the order retryable and no public value. **Permission failure:** public cannot edit or publish; cross-store estimates denied.
- Transitions: `inputs_validated → estimated`, operator review `estimated → reviewed`. A factor or input change after estimation creates a new estimate version and requires re-review; older versions stay auditable (`ARCHITECTURE.md`).
- `Estimate(id, orderId, factorVersionId, inputSnapshot, kgCO2e, assumptions, calculationVersion, status, reviewedBy)`.
- Replay of the same order must yield one order and one estimate version (`TESTING_STRATEGY.md`).

## Task
1. **Calculation module:** a pure function `calculateEstimate(inputs, factorVersion)` using the plan's decimal library or `NUMERIC` semantics, never JavaScript floats. Returns kgCO2e rounded with the approved mode and decimals, plus an assumptions list (units, fallback used, factor source and version). Carries a `calculationVersion` constant bumped when the formula code changes.
2. **Estimate service:** create `Estimate` for an `inputs_validated` order in one transaction (idempotent on order + factor version + input snapshot hash), `reviewEstimate` by the operator, `reestimate` that creates version n+1 and returns the prior to a non-displayed state per `A-STATE`.
3. **Failure handling:** an exception during calculation stores a sanitised reason, leaves the order retryable and produces no kgCO2e value.
4. **Label:** one place defines the label text (CT-04 wording, for example "estimate"); a unit test asserts no public-facing string contains the banned words list from `13`'s claim scan.
5. **Operator review screen:** estimate value, label, factor version, assumptions, inputs; approve; empty, loading, error states.

## Process
1. **Explore (read-only):** read the docs, F1/F2 anchors and the schema.
2. **Plan:** at most 6 bullets: rounding approach, idempotency key, versioning, risks. Ask if CT-02 is open.
3. **Tests first:** write failing tests below using the owner's hand-calculated fixtures as expected values (taken from the owner, never from running the code). Show them failing.
4. **Implement** minimal code.
5. **Verify:** format, lint, typecheck, tests, build, audit.
6. **Self-review the diff:** list changed files outside *Produces*.

| Test | Level | Case |
|---|---|---|
| owner fixture 1 and 2 match expected kgCO2e at the approved rounding | unit | CT-F3-P, CT-C-01 |
| rounding boundary values (just below, at and above the half) per the approved mode | unit | CT-C-02 |
| estimate stores factor version, inputs, assumptions and calculationVersion | integration | CT-C-05 |
| calculation failure leaves the order retryable and no value | integration | CT-F3-F |
| no approved estimate → nothing shown to public | integration | CT-F3-F |
| public strings contain no "certified", "offset" or "audited" wording | unit | CT-CLAIM-01 |
| factor or input change creates version n+1 requiring review; old version still readable | integration | CT-S-04 |
| operator review moves `estimated → reviewed`; wrong state rejected | integration | CT-S-01, CT-S-02 |
| stale estimate version update returns 409 | integration | CT-R-03 |
| replaying the same order creates one estimate version | integration | CT-R-01 |

## Constraints
- Follow `01-AGENT-RULES.md`. Style: calculation stays pure; no `Math.round` or float multiplication on emission values.
- Standards for this stage: `02-STANDARDS.md` §S6 (NUMERIC and decimals, transaction, version guard), §S7 (deterministic, injected clock), §S1 (operator-only review, server authz), §S4 (review screen labels, error text, keyboard use).
- Do not build: certified accounting output, carbon-offset suggestions, aggregate dashboards or charts, estimates for orders with blocked inputs, historical recalculation of displayed versions without re-review.
- No new dependency unless the plan names it (the decimal library must be named there).
- Never edit or loosen an existing test; never copy expected numbers from your own output.
- Never show a value when status is below `reviewed`.

## Acceptance (done means)
- [ ] All table tests pass, named after case IDs
- [ ] Hand-calculated fixtures match exactly (value and digits)
- [ ] No float arithmetic on emission values (grep-able check added to the plan notes)
- [ ] Re-estimation requires re-review and keeps the previous version auditable
- [ ] Format, lint, typecheck, tests, audit pass; S6 and S1 checks pass
- [ ] Diff contains only this stage's work; `_state/PROGRESS.md` updated

## Failure budget
After 3 focused failed attempts on a check, stop and report. Do not adjust an expected number to match output.

## Output contract
Verification report: (1) files changed, (2) commands and results, (3) case IDs covered, (4) new dependencies, (5) assumptions, (6) open questions, (7) human review focus: rounding code, calculationVersion, the label constant. Propose `feat(estimates): calculate and review labelled estimates` and a PR description.

## Stop and ask if
- CT-02 or CT-04 wording is open.
- The owner supplies fixtures that disagree with the written formula.
- Anything suggests showing a number for an order with missing inputs.
- A request adds "offset", "neutral" or "certified" text.

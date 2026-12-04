# 50 — Unit test gap pass · CarbonTrack

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `39-privacy-consent-retention.md`; all build prompts merged and green.
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md` (State and calculation checks), `docs/product/PILOT_SPEC.md` §2 (State and action rules), `01-AGENT-RULES.md`, `02-STANDARDS.md` §S7, `_state/PROGRESS.md`
**Anchor:** the F3 calculation tests and the F1 lifecycle tests.
**Gate:** none
**Human inputs needed:** owner hand-calculated fixtures already supplied for `22` (reuse them; request more only if boundary cases are missing)
**Produces:** additional unit tests and test helpers only. No production code changes except an extracted pure function if the report justifies it and the human approves.

## Role
You are a senior test engineer finding untested pure logic in CarbonTrack and covering it with honest tests.

## Context
- Pure logic in this repo: the five-state lifecycle and its illegal transitions, `calculateEstimate`, rounding, missing-input policy, unit conversion, factor-version selection, backoff calculator, retry decisions, HMAC verification helper, redaction, public read-model projection, allow-list order schema, label constants.
- Calculation must be reproducible from input snapshot + factor version + calculationVersion (`docs/architecture/adr/ADR-002-data.md`).
- `TESTING_STRATEGY.md` asks for tests of factor version changes, decimal rounding, missing weight/distance, "zero/negative values if allowed" and a hand-calculated fixture.
- Unit tests must run fast with no I/O, no network, no database.
- Case IDs owned here: CT-S-01, CT-S-02, CT-C-01 to CT-C-04 (additional coverage), CT-R-03 logic.

## Task
1. Run the coverage report. List modules with untested branches, ranked by risk: calculation and rounding, lifecycle, missing-input policy, HMAC and stale window, redaction, public projection.
2. For each risky gap, add unit tests named after behaviour and case ID.
3. Lifecycle: exhaustively test every ordered pair of states; legal pairs pass, others fail. Add property-based tests if the stack's test tooling includes them.
4. Calculation: boundary values at rounding half-points (per the approved mode), zero input, very large and very small decimals, unit mismatch, fallback assumptions recorded.
5. Redaction and projection: fuzz-style table of keys and nested objects; assert no buyer field appears in the public projection.
6. Report any production bug found as a failing test plus a note; do not fix it here (fix goes through `90-bugfix.md`).

## Process
1. **Explore (read-only):** read tests and coverage output; identify the existing test style.
2. **Plan:** at most 6 bullets: gaps, tests, risks.
3. **Tests first:** add tests; run them. Tests that fail because of a real defect stay failing and are reported.
4. **Implement:** only helpers and test builders.
5. **Verify:** format, lint, typecheck, `npm test`, audit.
6. **Self-review the diff:** every new test asserts behaviour and has a readable failure message.

## Constraints
- Follow `01-AGENT-RULES.md`. Style: arrange-act-assert, one idea per test, small builders for orders and factor versions.
- Standards for this stage: `02-STANDARDS.md` §S7 (pyramid, determinism, injected clock and IDs, state-machine coverage, coverage as a finder not a score).
- Anti-cheating: no expected values copied from the implementation's output, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowed exceptions, no deleted tests or fewer assertions, no tests asserting a known bug as correct.
- Do not build: new features, new dependencies, integration or e2e tests (those are `51`, `52`).
- Do not edit existing tests; add new ones. If an existing test looks wrong, stop and explain.
- Expected numbers come from the owner's fixtures or hand calculation shown in the test comment with the source.

## Acceptance (done means)
- [ ] Every legal and illegal lifecycle transition is tested (CT-S-01, CT-S-02)
- [ ] Rounding boundary and missing-input tests pass (CT-C-01 to CT-C-04)
- [ ] Coverage of calculation and lifecycle modules shows every branch exercised
- [ ] Any suspected defect is listed with a failing test and not silently fixed
- [ ] Format, lint, typecheck, tests, audit pass
- [ ] `_state/PROGRESS.md` updated with covered case IDs

## Failure budget
After 3 focused failed attempts to make a justified test pass, stop and report the hypothesis. Do not weaken it.

## Output contract
Verification report: (1) files changed, (2) commands and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: expected-value sources in tests. Propose `test: cover lifecycle, rounding and projection gaps` and a PR description.

## Stop and ask if
- A hand-calculated fixture is missing for a boundary you need.
- Making a test pass would require changing production code.
- An existing test appears to contradict the docs.

# 54 — Concurrency, idempotency and resilience · CarbonTrack

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `53-negative-security-privacy-tests.md`.
**Attach / @-reference:** `docs/architecture/INTEGRATION_CONTRACT.md` (Idempotency, Failure/timeout, Retry), `docs/architecture/adr/ADR-004-shopify-sync.md`, `docs/architecture/ARCHITECTURE.md` (State flow and invariants), `docs/engineering/TESTING_STRATEGY.md` (State and calculation checks), `01-AGENT-RULES.md`, `02-STANDARDS.md` §S6, §S7, `_state/PROGRESS.md`
**Anchor:** the replay tests from `20` and `35`.
**Gate:** A-RETRY, A-STALE (values must be approved before limits are asserted)
**Human inputs needed:** none
**Produces:** concurrency and resilience tests only.

## Role
You are a senior test engineer proving CarbonTrack stays correct under duplicate, concurrent and failing conditions.

## Context
- Replay of the same Shopify order or event yields one order and one estimate version (`TESTING_STRATEGY.md`).
- `ProviderEvent` has a unique provider event ID; `Order` is unique by shop + source order ID.
- Version guards on factor, estimate and publish mutations return 409 when stale.
- A failed provider action keeps retryable state and visible evidence; retries use bounded exponential backoff; permanent failure stops for operator review.
- A factor or input change after estimation creates a new version needing re-review.
- Publishing is explicit; a failed publish leaves the prior published version unchanged.
- Incident drill from `docs/operations/DEPLOYMENT.md`: after an outage, replay idempotently and verify no duplicate orders or estimates.

## Task
Add deterministic tests, with the fake clock and ID source, for:
1. Two simultaneous deliveries of the same signed event → one `ProviderEvent`, one order, one estimate (CT-R-01, CT-R-02).
2. Two simultaneous deliveries of the same order with different event IDs → one order (CT-R-02).
3. Two operators' tabs (same operator) submitting approve-factor or publish with the same expected version → exactly one wins, the other gets 409 (CT-R-03).
4. Repeated publish with the same idempotency key → one published version (CT-R-03).
5. Re-estimation racing with review: review of a superseded estimate version is rejected (CT-S-04, CT-R-03).
6. Provider timeout during import, then success on retry → one order, one estimate, no false success shown between (CT-R-04).
7. Provider failure beyond the maximum attempts → permanent failure, visible, manual retry works (CT-R-04).
8. Outage drill: pause, queue several events, resume → each order once (CT-R-04).
9. Publish failure injected after methodology insert → previous published version still public (CT-F4-F).
10. Clock/ID determinism: the same inputs and injected clock yield identical estimate rows.

## Process
1. **Explore (read-only):** read the job claim code and the transaction boundaries.
2. **Plan:** at most 6 bullets: scenarios, how concurrency is forced deterministically, risks.
3. **Tests first:** write tests; real races found stay failing and are reported.
4. **Implement:** only test helpers (barriers, fault-injection wrappers at boundaries).
5. **Verify:** run each concurrency test 20 times locally to detect flakiness; then format, lint, typecheck, `npm test`, audit.
6. **Self-review the diff.**

## Constraints
- Follow `01-AGENT-RULES.md`. Style: use latches or barriers, never `sleep`.
- Standards for this stage: `02-STANDARDS.md` §S7 (deterministic, no sleep waits, flaky test = bug), §S6 (409 on stale write, idempotency key, transaction), §S5 (backoff with cap).
- Anti-cheating: no `skip`/`only`/`xfail`, no retries-until-green, no mocking the unit under test, no deleted tests, no loosened counts.
- Do not build: new retry features, locking schemes, queue infrastructure, production fixes (defects go to `90-bugfix.md`).
- No new dependency unless the plan names it. Never edit existing tests.
- Fault injection only at system boundaries (database failure injection through a wrapper in tests, HTTP fake).
- Synthetic data only.

## Acceptance (done means)
- [ ] All 10 scenarios exist, are named after case IDs, and pass or are logged as defects
- [ ] Each test passes 20 consecutive runs
- [ ] Assertions count rows in the database, not only return values
- [ ] Format, lint, typecheck, tests, audit pass
- [ ] `_state/PROGRESS.md` updated

## Failure budget
After 3 focused failed attempts to make a scenario deterministic, stop and report; do not add sleeps.

## Output contract
Verification report: (1) files changed, (2) commands and results (20-run loop), (3) case IDs covered, (4) new dependencies, (5) assumptions, (6) open questions and defects found, (7) human review focus: barrier helpers and fault injectors. Propose `test: add concurrency and replay scenarios` and a PR description.

## Stop and ask if
- Retry limits are not approved (`A-RETRY`).
- A test exposes a race that needs a design change.
- Fault injection would require changing production code.

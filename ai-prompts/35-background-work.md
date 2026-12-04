# 35 — Background work: jobs, retry and polling · CarbonTrack

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `30-integration-shopify.md`; `ProviderEvent` and job/attempt tables exist; imports can be enqueued.
**Attach / @-reference:** `docs/architecture/adr/ADR-004-shopify-sync.md`, `docs/architecture/INTEGRATION_CONTRACT.md` (Retry, Failure/timeout), `docs/architecture/ARCHITECTURE.md` (State flow and invariants), `docs/operations/DEPLOYMENT.md` (Monitoring and cost control, Minimal incident runbook), `01-AGENT-RULES.md`, `02-STANDARDS.md` §S5, §S6, §S7, `_state/PLAN.md`, `_state/SPEC-LOCK.md`
**Anchor:** the F1 service and the Shopify edge from `30`.
**Gate:** A-RETRY (attempts, delays, cap), CT-01 (webhook vs poll), plan decision on in-process vs separate runner
**Human inputs needed:** approval of retry numbers recorded as assumptions
**Produces:** job runner over the PostgreSQL job/attempt table, retry and permanent-failure handling, manual retry action, operator failure list, graceful shutdown, tests.

## Role
You are a senior backend engineer building the bounded, PostgreSQL-backed retry loop that ADR-004 specifies for CarbonTrack.

## Context
- Imports and calculations run through a bounded PostgreSQL-backed job/attempt record. Calculation stays synchronous after a validated import; publishing is an explicit operator action (`ADR-004-shopify-sync.md`).
- Source order ID is the idempotency key; manual retry reuses it (`INTEGRATION_CONTRACT.md` Retry).
- Transient failures retry with bounded exponential backoff; permanent failures stop for operator review; failures remain visible and retryable and never produce an estimate.
- Incident response: after a Shopify outage or expired token, pause imports, preserve queued work, re-authorise and replay idempotently with no duplicate orders or estimates (`DEPLOYMENT.md`).
- Processes must be stateless and shut down gracefully (`02-STANDARDS.md` §S5).
- Worker identity cannot approve factors or publish (`docs/product/PILOT_SPEC.md` roles).
- Scale is one store, so no external queue, no scheduler service.

## Task
1. **Claim loop:** select due jobs using row locking so two runners never process one job (`FOR UPDATE SKIP LOCKED` or the ORM equivalent verified in the installed version).
2. **Attempt handling:** record each attempt (start, outcome, sanitised error). Transient errors reschedule using the `16` backoff helper; after the configured maximum, mark `FAILED_PERMANENT` for operator review.
3. **Job types:** `import_order` (calls `importOrder` then input validation and calculation per `20`–`22`), and `poll_orders` only if CT-01 approved polling.
4. **Operator surface:** list of failed or retrying imports with reason code, attempts, next run and a "retry now" button that reuses the same source order ID.
5. **Pause switch** for outages, honoured by the loop.
6. **Graceful shutdown:** finish or release the claimed job, then exit.
7. **Runner mode** per the plan's decision: in-process interval or separate entrypoint, started by a documented command only.

## Process
1. **Explore (read-only):** read ADR-004, the job table and the F1/30 code.
2. **Plan:** at most 6 bullets: locking approach, runner mode, risks.
3. **Tests first:** failing tests below using a fake clock and ID source (no sleeps). Show them failing.
4. **Implement** minimal code.
5. **Verify:** format, lint, typecheck, tests, build, audit; run two runners against the test DB.
6. **Self-review the diff.**

| Test | Level | Case |
|---|---|---|
| transient failure retries with growing delay up to the cap, then permanent | unit + integration | CT-R-04 |
| permanent failure stops, is visible to the operator, produces no estimate | integration | CT-R-04, CT-F1-F |
| manual retry reuses source order ID and creates no duplicate order or estimate | integration | CT-R-01, CT-R-04 |
| two runners never process the same job | integration | CT-R-02 |
| pause switch stops claiming; resume replays idempotently | integration | CT-R-04 |
| shutdown signal releases the claimed job | integration | CT-R-04 |

## Constraints
- Follow `01-AGENT-RULES.md`. Style: runner is a plain function with injected clock, db and handlers.
- Standards for this stage: `02-STANDARDS.md` §S5 (timeouts, backoff with jitter and cap, graceful shutdown, no false success), §S6 (transaction around claim and state change), §S7 (no sleep-based waits, deterministic clock).
- Do not build: Redis, RabbitMQ or any external queue; cron services; a dead-letter UI beyond the failed list; auto-publishing; recurring reports; notifications to email or SMS.
- No new dependency unless the plan names it. Never edit or loosen an existing test.
- Do not log payloads; error text stored per job must be sanitised.
- No real Shopify calls in tests.

## Acceptance (done means)
- [ ] All table tests pass, named after case IDs
- [ ] Retry numbers are config values recorded as owner-approved assumptions
- [ ] Failed import list shows reason without buyer data
- [ ] Format, lint, typecheck, tests, audit pass; S5 and S6 checks pass
- [ ] Diff contains only this stage's work; `_state/PROGRESS.md` updated

## Failure budget
After 3 focused failed attempts on concurrency behaviour, stop and report. Do not add sleeps or global locks to hide a race.

## Output contract
Verification report: (1) files changed, (2) commands and results, (3) case IDs covered, (4) new dependencies, (5) assumptions (retry numbers, runner mode), (6) open questions, (7) human review focus: claim query, locking, backoff config. Propose `feat(jobs): add bounded retry runner for imports` and a PR description.

## Stop and ask if
- `A-RETRY` or the runner decision is open.
- Hosting forbids a long-running process (`A-HOST`).
- A design needs an external queue or scheduler.

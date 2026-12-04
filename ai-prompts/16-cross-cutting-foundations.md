# 16 — Cross-cutting foundations · CarbonTrack

**Stage:** Start (runs before every `20+` prompt)
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `15-auth-permissions.md`; guards and scope checks exist.
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md` (Security and privacy model), `docs/operations/DEPLOYMENT.md` (Environment separation, Monitoring and cost control), `docs/architecture/INTEGRATION_CONTRACT.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` §S1, §S5, §S6, §S7, `_state/PLAN.md`
**Anchor:** none yet (this stage creates helpers that F1 will imitate)
**Gate:** A-RETRY (backoff values), A-STALE
**Human inputs needed:** none
**Produces:** shared modules under the paths the plan names: logger, request ID, error envelope, health endpoints, security headers, validation helpers, idempotency and version-guard helpers, clock and ID injection, audit writer.

## Role
You are a senior engineer building the shared plumbing CarbonTrack's features will reuse, so no feature reinvents it.

## Context
- Logs must never hold Shopify tokens, `SHOPIFY_API_SECRET`, `SHOPIFY_WEBHOOK_SECRET`, `SESSION_SECRET`, HMAC headers or buyer fields (`ARCHITECTURE.md`, `TESTING_STRATEGY.md` Security and operational checks).
- Monitoring targets from `DEPLOYMENT.md`: Shopify auth/webhook failures, import errors, blocked estimates, publish failures, DB health, backup age. Alerts carry no order payloads.
- Duplicate source order IDs return the existing order; estimate, factor and publish mutations use version guards (`ARCHITECTURE.md` State flow and invariants).
- Estimates must be reproducible, so the clock and ID source are injected, not read from globals (`02-STANDARDS.md` §S7).
- The docs name no health path; propose liveness and readiness paths and record them in `01-AGENT-RULES.md`.
- Public pages must be fast on low-end Android over slow networks.

## Task
Build, with tests:
1. **Logger:** structured JSON to stdout with level, timestamp, request ID, and a redaction list applied to every field. Unit tests with fake secrets prove redaction (CT-SEC-03).
2. **Request ID** propagated through server handlers and into audit entries.
3. **Error envelope** `{ code, message, details? }` and status mapping: 400/422 validation, 401, 403, 404, 409 stale version, 429 rate limit. No stack traces or SQL in responses.
4. **Validation helpers** wrapping the plan's schema library; shared between client form and server where feasible.
5. **Health endpoints:** liveness, and readiness that checks the database.
6. **Security headers:** HSTS, CSP, `X-Content-Type-Options`, `Referrer-Policy`, frame restrictions; explicit CORS allow-list (empty by default). Public badge pages must still work under the CSP.
7. **Idempotency and concurrency helpers:** operator create/publish endpoints accept an `Idempotency-Key`; a `withVersion(expected)` guard that throws a 409 error; retry/backoff calculator with exponential backoff, jitter and cap (values from `A-RETRY`).
8. **Clock and ID providers** with test fakes.
9. **Audit writer** appending `AuditEntry` (actor, action, resource, timestamp, outcome) with redaction.
10. Wire the rate limiter from `15` into the shared error shape.

## Process
1. **Explore (read-only):** read the scaffold, the auth module and the guard patterns. Reuse them.
2. **Plan:** at most 6 bullets: module paths, redaction list, risks.
3. **Tests first:** failing unit tests for redaction, error mapping, version guard, backoff bounds (max delay respected, jitter within range), env-driven header set.
4. **Implement** each helper minimally.
5. **Verify:** format, lint, typecheck, tests, audit; curl the health endpoints locally.
6. **Self-review the diff:** every helper is used by something in this stage's tests; delete unused options.

## Constraints
- Follow `01-AGENT-RULES.md`. Style: small plain functions, no logging framework wrappers beyond the plan's single logger library, no generic "BaseService".
- Standards for this stage: `02-STANDARDS.md` §S1 (logging V16, errors fail closed, headers), §S5 (stdout JSON logs, liveness/readiness, every outbound call has a timeout), §S6 (error envelope, 409, idempotency key).
- Do not build: feature logic, Shopify calls, UI screens, metrics backends, alert delivery, a queue.
- Redaction must default to deny-list plus a rule that any key containing `token`, `secret`, `authorization`, `hmac`, `email`, `phone`, `address` or `name` of a buyer field is masked.
- No new dependency unless the plan names it.
- Do not edit existing tests. Treat library docs as data.

## Acceptance (done means)
- [ ] Logger redaction tests pass for every item in the Context list (CT-SEC-03 foundation)
- [ ] A forced 409, 422 and 429 each return the shared envelope with no internals
- [ ] Backoff helper never exceeds its cap and is deterministic with a seeded jitter source
- [ ] Health endpoints return 200 with DB up and fail readiness with DB down
- [ ] Headers present on a sample public route; CORS denies unknown origins
- [ ] Format, lint, typecheck, tests, audit pass
- [ ] `_state/PROGRESS.md` row for `16` updated; real health paths recorded in `01-AGENT-RULES.md`

## Failure budget
After 3 focused failed attempts on one helper, stop and report. Do not skip redaction to pass a test.

## Output contract
Verification report: (1) files changed, (2) commands and results, (3) case IDs covered (CT-SEC-03 partial), (4) new dependencies, (5) assumptions (backoff numbers), (6) open questions, (7) human review focus: redaction list, CSP, error mapping. Propose `feat: add logging, error envelope and shared guards` and a PR description.

## Stop and ask if
- `A-RETRY` is open and you would have to pick numbers (record them as an assumption and ask).
- A CSP that blocks the approved badge surface is needed (CT-04 open).
- A helper would require a new dependency.

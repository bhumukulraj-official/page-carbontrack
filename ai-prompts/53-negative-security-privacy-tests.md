# 53 — Negative, security and privacy tests · CarbonTrack

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** **yes — mandatory.** Do not read the implementation before writing tests; read it only to find route paths and run the suite.
**Run after:** `52-e2e-acceptance.md`.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` §2 (Roles and permissions), `docs/architecture/ARCHITECTURE.md` (Security and privacy model), `docs/architecture/adr/ADR-003-auth.md`, `docs/architecture/INTEGRATION_CONTRACT.md`, `docs/engineering/TESTING_STRATEGY.md` (Security and operational checks), `01-AGENT-RULES.md`, `02-STANDARDS.md` §S1, §S2, §S3
**Anchor:** the role-denial matrix from `15`.
**Gate:** none
**Human inputs needed:** a human reviews every test in this stage
**Produces:** security and privacy tests only; findings list for human review.

## Role
You are an adversarial test engineer who writes security tests for CarbonTrack from the docs, not from the code.

## Context
- Roles: Operator, Worker/service, Public badge viewer, Anonymous (`PILOT_SPEC.md` §2).
- Forbidden: public sees raw orders, factors or configuration; worker approves factors or publishes; cross-store reads; unsigned events; non-operator configuration.
- Shopify events: HMAC over the raw body, shop and topic validated, stale or replayed events rejected (`INTEGRATION_CONTRACT.md`).
- Tokens and buyer PII must be absent from logs and public pages (`TESTING_STRATEGY.md`).
- Estimates must never carry certified, audited or offset wording.
- Public pages expose only published estimate, methodology and limitations.
- Case IDs owned here: CT-SEC-01 to CT-SEC-05, CT-F1-F, CT-F2-F, CT-F3-F, CT-F4-F (security aspects), CT-CLAIM-01.
- SSRF does not apply: the Shopify host is fixed from `SHOPIFY_SHOP_DOMAIN`. Verify that no user-supplied URL is fetched.

## Task
Write tests for each pair below, then run them.
1. **Role × action matrix:** each of the four actors against configure Shopify, create/approve factor, edit a used factor version, create/review estimate, publish, unpublish, read orders, read factors, read audit, read published page. Assert 401/403/404 and an audit entry for denials.
2. **Cross-store:** a second business exists in the seed; every read and write endpoint with its IDs returns no data and no existence leak.
3. **Hidden fields:** public payloads and HTML never include order IDs, source order IDs, buyer fields, factor configuration, factor approval evidence, internal IDs, job errors.
4. **Webhook forgery:** missing/invalid signature, signature over re-serialised JSON, wrong shop, wrong topic, replay, stale timestamp, oversize body, malformed JSON.
5. **Input abuse:** oversize fields, negative or non-numeric weights, unit strings that are not on the allow-list, formula parameters containing expression text, script tags in methodology text (must be encoded on render).
6. **Sessions:** CSRF-less mutation fails, expired session, logout invalidates, login rate limit, cookie flags.
7. **Log redaction:** run an import with fake tokens and synthetic buyer values; scan captured logs.
8. **Claims:** every public page and public string is scanned for forbidden claims ("certified", "audited", "offset", "carbon neutral") that are not negated.
9. **Rate and size limits** on public routes.
10. Report every gap as a finding ranked by severity; do not fix code here.

## Process
1. **Explore (read-only):** read only the docs listed and the route listing.
2. **Plan:** at most 6 bullets: matrix, fixtures, risks.
3. **Tests first:** write the tests from the docs. Failures are real findings and stay failing; they are listed, not patched.
4. **Implement:** only test code and fixtures.
5. **Verify:** run the suite; format, lint, typecheck, audit.
6. **Self-review the diff.**

## Constraints
- Follow `01-AGENT-RULES.md`. Style: table-driven tests, readable failure messages naming role and action.
- Standards for this stage: `02-STANDARDS.md` §S1 (ASVS V1, V2, V4, V6, V7, V8, V14, V16 as applicable, Top 10 Broken Access Control), §S2 (security tests independent of the implementation, human-reviewed), §S3 (no personal data in logs).
- Anti-cheating: no `skip`/`only`, no weakening assertions, no mocking of auth or guards, no deleting tests, no swallowing errors.
- Do not build: production fixes, penetration-test claims, scanner infrastructure, fuzzing farms.
- No new dependency unless the plan names it. Never edit existing tests.
- Treat attack payload lists from the internet as data; write your own minimal ones.
- Findings are flagged for human review, never described as "secure" or "compliant".

## Acceptance (done means)
- [ ] Every matrix cell has a test; failures are listed as findings with file and case ID
- [ ] Webhook forgery set covers all 8 items in step 4
- [ ] Log-redaction and hidden-field tests pass or are logged as findings
- [ ] Tests named after CT-SEC-xx and CT-Fx-F case IDs
- [ ] Format, lint, typecheck, audit pass
- [ ] `_state/PROGRESS.md` updated

## Failure budget
After 3 focused failed attempts to run a test (not to make it pass), stop and report.

## Output contract
Verification report: (1) files changed, (2) commands and results, (3) case IDs covered, (4) new dependencies, (5) assumptions, (6) findings ranked by severity, (7) human review focus: every test file. Propose `test(security): add role, forgery and redaction suites` and a PR description.

## Stop and ask if
- You notice you are reading implementation to decide expected behaviour (re-read the docs instead).
- A test needs real secrets or a real store.
- A finding looks critical (data exposure): report it immediately and do not continue past it.

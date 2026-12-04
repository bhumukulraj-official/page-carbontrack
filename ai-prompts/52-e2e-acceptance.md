# 52 — End-to-end acceptance journeys · CarbonTrack

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `51-integration-tests.md`; app runs locally with seeded synthetic data.
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md` (Feature acceptance cases), `docs/product/PRD.md` (Main user journey), `docs/product/PILOT_SPEC.md` §2, `01-AGENT-RULES.md`, `02-STANDARDS.md` §S4, §S7, `_state/PROGRESS.md`
**Anchor:** the browser test runner named in `_state/PLAN.md`.
**Gate:** CT-05 (representative synthetic orders)
**Human inputs needed:** owner-approved synthetic orders; browser runner installed per the plan
**Produces:** a small set of browser e2e tests and their fixtures only.

## Role
You are a senior QA engineer writing the few browser journeys that prove CarbonTrack works for the operator and the public viewer.

## Context
- Main journey (`PRD.md`): operator connects Shopify and approves a factor set, the worker imports an order and computes an estimate, the operator reviews it and publishes the methodology and badge, a public viewer reads the published page.
- Missing input or provider failure remains visible and no value is invented.
- Roles: operator, public viewer, anonymous. Worker has no UI.
- The pyramid keeps most cases at unit and integration level; e2e is only for critical journeys (`02-STANDARDS.md` §S7).
- Test names embed the case ID from `TESTING_STRATEGY.md`.
- Shopify is a fake at the network edge; the database is a disposable seeded instance.
- Do not repeat cases already proved at a lower level.

## Task
Write exactly these journeys, each with the case IDs in its name:
1. `CT-F1-P` + `CT-F2-P` + `CT-F3-P` + `CT-F4-P`: operator logs in, approves a factor version, a signed synthetic order arrives, the estimate appears, operator reviews and publishes methodology and badge, public page shows the labelled estimate with factor version and assumptions and methodology link.
2. `CT-F1-F` + `CT-F2-F`: an order with missing weight is imported but shows a blocked reason and no estimate anywhere; public page shows nothing.
3. `CT-F4-F`: attempt to publish without methodology is blocked in the UI and server.
4. `CT-SEC-01`: anonymous visitor cannot reach operator routes; public page contains no order ID or buyer fields.
5. `CT-S-05`: unpublish removes the public display; operator still sees the evidence.
6. An axe check on each page the journeys visit (supports `02-STANDARDS.md` §S4; no separate case ID), run inside these tests, not as a separate suite.

## Process
1. **Explore (read-only):** read the e2e setup and the screens.
2. **Plan:** at most 6 bullets: journeys, selectors by role and label, risks.
3. **Tests first:** write journeys; they should fail where behaviour is missing and pass otherwise.
4. **Implement:** only test code and fixtures; if a UI element lacks an accessible name, report it instead of adding test-ids to hack around it (add `data-testid` only with human approval).
5. **Verify:** run the suite three times; format, lint, typecheck, `npm test`, e2e command from `01-AGENT-RULES.md`, audit.
6. **Self-review the diff.**

## Constraints
- Follow `01-AGENT-RULES.md`. Style: locate elements by role and label; no fixed sleeps; use the injected clock where the app supports it.
- Standards for this stage: `02-STANDARDS.md` §S7 (small set of E2E tests), §S4 (axe check in each visited page).
- Anti-cheating: no `skip`/`only`, no retry-until-green wrappers, no asserting on implementation details, no deleted tests, no mocking the app itself.
- Do not build: more than the journeys above, cross-browser matrices, visual regression suites, load tests, real Shopify calls, real payment of any kind.
- No new dependency unless the plan names it. Never edit or loosen an existing test.
- Use synthetic data only; the fake shop domain is obviously non-real.

## Acceptance (done means)
- [ ] The six journeys pass three consecutive runs
- [ ] Test names embed case IDs
- [ ] Each journey asserts absence of any "certified", "offset" or "audited" wording on public pages
- [ ] No test needs network access outside localhost
- [ ] Format, lint, typecheck, tests, audit pass
- [ ] `_state/PROGRESS.md` updated

## Failure budget
After 3 focused failed attempts on one journey, stop and report the observed state. Do not add waits or loosen assertions.

## Output contract
Verification report: (1) files changed, (2) commands and results, (3) case IDs covered, (4) new dependencies, (5) assumptions, (6) open questions, (7) human review focus: the journeys' assertions. Propose `test(e2e): add critical journeys for import to public badge` and a PR description.

## Stop and ask if
- A journey needs behaviour not implemented (report it as a defect).
- The runner requires installing a browser binary not named in the plan.
- A fixture would contain real shop or buyer data.

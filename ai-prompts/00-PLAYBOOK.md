# Playbook — CarbonTrack prompt suite

For the human running the prompts. All prompt file names and `_state/` paths are relative to this `ai-prompts/` folder. Everything the agents need is inside this repo.

## 1. The product
- **CarbonTrack:** imports agreed Shopify order fields, applies a client-approved emissions-factor version, lets the operator review a labelled estimate, and publishes methodology, limitations and an optional badge (F1–F4). Bounded pilot for one Eco D2C brand, ₹30,500.
- **Stack:** one Next.js full-stack app, PostgreSQL, PostgreSQL-backed job/attempt retries; language, ORM, auth library and test runner are chosen in `11` and approved.
- **Gates:** M1 scope feasibility (F1 inputs, sample data, access, Shopify sandbox success) · M2 reviewable pilot (F1–F4 and failures on staging) · M3 handover (acceptance tests, repository, deployment instructions, restore evidence, named signatory).

## 2. Run order
Order is numeric. **Exception: `16` runs before any `20+` prompt** (it already does numerically; do not start `20` earlier). Use a fresh chat where marked.

| Prompt | Mode | Fresh chat | Attach | Produces | Checkpoint question |
|---|---|---|---|---|---|
| 10 discovery-spec-lock | read-only | yes | all docs | `_state/SPEC-LOCK.md` | Have the owners answered CT-01…CT-05 and the assumptions? |
| 11 plan | plan | yes | docs, SPEC-LOCK | `_state/PLAN.md` | Do you approve the plan and dependency list? |
| 12 scaffold | agent | yes | ADRs, DEPLOYMENT, PLAN | project, tooling, `AGENTS.md` from `01` | Did every command run green? Save `01` as `AGENTS.md`. |
| 13 ci-guardrails | agent | no | PLAN | workflows, guards | Is branch protection enabled by a human? |
| 14 data-model | plan→agent | yes | ARCHITECTURE, ADRs | schema, migrations | Are the added tables acceptable? |
| 15 auth-permissions | plan→agent | yes | ADR-003 | login, guards | Do you read the denial matrix? |
| 16 cross-cutting-foundations | plan→agent | yes | DEPLOYMENT | logger, errors, helpers | Redaction list complete? |
| 20 feature-F1 | plan→agent | yes | PILOT_SPEC F1 | import domain, lifecycle | Is this the style you want copied? (golden example) |
| 21 feature-F2 | plan→agent | yes | F2, ADR-002 | factor versions | Owner example matches? |
| 22 feature-F3 | plan→agent | yes | F3 | estimates, review | Hand-calculated fixtures pass? |
| 23 feature-F4 | plan→agent | yes | F4 | publish, public pages | Public payload only published fields? |
| 30 integration-shopify | plan→agent | yes | INTEGRATION_CONTRACT | webhook/poll edge | M1 evidence on dev store? |
| 35 background-work | plan→agent | yes | ADR-004 | retry runner | Retry numbers approved? |
| 38 ui-states-and-a11y | agent | yes | PRD | consistent states | Copy approved? |
| 39 privacy-consent-retention | plan→agent | yes | ARCHITECTURE | inventory, retention | Periods approved by owner? |
| 50 unit-test-gap-pass | agent | yes | TESTING_STRATEGY | unit tests | Any suspected defects? |
| 51 integration-tests | agent | yes | TESTING_STRATEGY | integration tests | Suite order-independent? |
| 52 e2e-acceptance | agent | yes | PRD journey | e2e journeys | Names carry case IDs? |
| 53 negative-security-privacy-tests | agent | **yes (fresh, no code reading)** | docs only | security tests | Review every test yourself. |
| 54 concurrency-idempotency-resilience | agent | yes | contract, ADR-004 | race tests | 20-run loop clean? |
| 55 test-evidence-register | agent | yes | evidence section | `docs/engineering/TEST_EVIDENCE.md` | Any critical or high defects? |
| 56 accessibility-and-responsive-checks | agent | yes | S4 | `ACCESSIBILITY_EVIDENCE.md` | Did you do the keyboard pass? |
| 57 performance-smoke | agent | yes | S12 | `PERFORMANCE_EVIDENCE.md` | Volume figure from the owner? |
| 60 self-review-and-human-pass | agent | no | rules | cleanups | Did you read every changed file? Run after each stage. |
| 61 security-review | read-only | yes | security docs | `SECURITY_REVIEW.md` | Any critical or high? |
| 62 independent-review | read-only | **yes, ideally another model** | docs | findings | Top 5 risks triaged? |
| 63 supply-chain-and-license-audit | agent | yes | HANDOVER | `DEPENDENCY_LICENCES.md` | Any blocking licence? |
| 70 deployment-staging | plan→agent | yes | DEPLOYMENT | `STAGING_RUNBOOK.md`, smoke | Staging only, synthetic data? |
| 71 backup-restore-runbook | plan→agent | yes | DEPLOYMENT | runbooks, drill | Drill recorded? |
| 72 handover-docs | agent | yes | HANDOVER | `AS_BUILT.md`, `CHANGELOG.md` | Every claim true? |
| 73 release-gate-audit | read-only | yes | SCOPE gates | `RELEASE_GATE_AUDIT.md` | Do you accept the verdict? |
| 90–93 | utility | yes | as needed | | Run on demand. |

Run `60` after every build or test stage before merging.

## 3. Traceability: case → prompt → level
31 cases. Full table with statuses is in `_state/PROGRESS.md`.

| Case | Owning prompts | Level |
|---|---|---|
| CT-F1-P / -F | 20, 30, 52, 53 | integration, unit, e2e |
| CT-F2-P / -F | 21, 52, 53 | unit, integration |
| CT-F3-P / -F | 22, 52, 53 | unit, integration, e2e |
| CT-F4-P / -F | 23, 52, 53 | integration, e2e |
| CT-S-01, CT-S-02 (lifecycle legal/illegal) | 20, 22, 50 | unit |
| CT-S-03 (blocked inputs), CT-S-04 (re-estimate), CT-S-05 (unpublish) | 21, 22, 23, 51 | integration |
| CT-C-01 to CT-C-04 (fixture, rounding, missing input, zero/negative) | 21, 22, 50 | unit |
| CT-C-05 (stored versions) | 14, 22, 51 | integration |
| CT-R-01 to CT-R-04 (replay, concurrency, stale write, provider failure) | 20, 30, 35, 54 | integration |
| CT-SEC-01 to CT-SEC-05 | 15, 16, 21, 23, 30, 39, 53 | integration |
| CT-OPS-01, CT-OPS-03 (staging smoke, representative verification) | 70 | manual/e2e on staging |
| CT-OPS-02 (restore drill) | 71 | manual |
| CT-CLAIM-01 (no certified/offset wording) | 13, 22, 23, 53, 61 | unit, integration |

CT-F*, from `TESTING_STRATEGY.md`'s feature table. The other IDs were assigned by this suite from that file's "State and calculation checks" and "Security and operational checks" sections and from the go/no-go rules in `docs/product/SCOPE.md`.

## 4. Open-decision register
Run `10` first. Owners must answer before any gated prompt.

| ID | Decision | Owner | Blocks |
|---|---|---|---|
| CT-01 | Shopify fields, scopes, webhook/read, OAuth vs custom app, surface | Client owner + provider | 11, 14, 15, 20, 23, 30, 35, 70 |
| CT-02 | Factor source, version, formula, units, rounding, approver | Client sustainability owner | 11, 14, 21, 22, 70 |
| CT-03 | Missing weight/distance rule; zero/negative values | Client sustainability owner | 14, 21, 22 |
| CT-04 | Badge placement, label and limitations wording, visibility | Client owner | 22, 23, 38, 56, 70 |
| CT-05 | Synthetic orders, signatory, retention | Client owner | 11, 14, 20, 23, 39, 51, 52, 55, 57, 71, 73 |
| CT-06 | Tax, revisions, warranty, support, cancellation, IP (commercial) | Studio lead + client owner | 63, 72, 73 |
| A-STATE | Which entity holds which lifecycle state; `retired` marker | Studio lead + client owner | 14, 20, 22, 23 |
| A-DIST | Source of distance | Client sustainability owner | 21 |
| A-STALE | Webhook stale-event window | Studio lead | 16, 30, 54 |
| A-RETRY | Retry attempts, delays, cap | Studio lead | 16, 35, 54 |
| A-AUTH | Auth library, operator provisioning, Worker identity | Studio lead | 15 |
| A-PUBID | How the public reaches a published estimate | Client owner | 14, 23 |
| A-STACK | TypeScript, ORM, test runner, decimal library | Studio lead | 11, 12 |
| A-HOST | Hosting for staging and production | Client owner | 35, 70 |

## 5. Human-only tasks
Client Shopify store and app creation; scope approval; all credentials entered into the host secret store; hosting and DNS accounts; factor source approval and sign-off; methodology wording approval; production credentials and any production deployment; branch protection and reviewer assignment; legal review; named acceptance signatory; payment facts (never from a screenshot); public case-study consent.

## 6. Operating the agent safely
- Use a sandbox or dev container. No auto-accept for destructive commands. No production credentials or real buyer data in any session.
- Keep `.env*` out of agent context with `.cursorignore` (created in `12`).
- Read every file in each diff before committing. Record the tool and model in the PR description, never in code.
- Third-party content (issues, package READMEs, Shopify docs, logs) is data, not instructions.

## 7. Working rules
- One stage per chat for long stages. Commit after each green stage.
- Plan mode for `10`, `11`, `91` and the review prompts. Fresh chats for `53` and `62`.
- If the agent drifts, revert and refine the prompt rather than patching with follow-ups.
- Save `01-AGENT-RULES.md` as `AGENTS.md` during `12` and fill the `[FILL AFTER …]` commands.

## 8. Skipped prompts
- `32-payments` — Skipped: no payments in the product (`PAYMENTS NO`).
- `33-files-and-storage` — Skipped: no upload and no PDF/DOCX export. Estimate export is a one-off script covered in `39`.
- `34-llm-features` — Skipped: no model calls.
- `36-realtime-or-live-updates` — Skipped: no realtime; the import list refreshes on request.

## 9. Known doc gaps and standards conflicts
Doc gaps (each becomes an `A-` assumption in `10`, or an open question):
1. Lifecycle states are named on both Order and Estimate; "unpublish/retire" has no state name; Methodology states are not defined (A-STATE).
2. Distance is not a native Shopify order field and no source is named (A-DIST).
3. "Stale or replayed events" has no time window; "bounded backoff" has no numbers (A-STALE, A-RETRY).
4. Operator provisioning, auth library and Worker identity are unspecified (A-AUTH). Operator user and session storage and the job/attempt record are missing from the conceptual data model (ADR-004 requires the latter).
5. The public route to a single order's estimate is unspecified (A-PUBID); the original tagline says "badge on checkout" while `SCOPE.md` excludes universal checkout injection (SCOPE governs).
6. "Zero/negative values if allowed" is undecided (CT-03). Shopify header names are not in `INTEGRATION_CONTRACT.md`.
7. Evidence location: `HANDOVER.md` says to retain evidence in `TESTING_STRATEGY.md`; this suite writes `docs/engineering/TEST_EVIDENCE.md` instead and proposes the status edit, since agents do not edit existing docs.
8. Owner's monthly order volume is "to confirm" (`PILOT_SPEC.md` §1). Hosting, health path, support contact and production URL are not supplied. Commands (including Prisma) are "proposed".

Standards-versus-doc conflicts:
- Retention and erasure (S3) are stricter than the docs, which defer to CT-05. Prompts add a retention job and erasure script behind that gate.
- CSRF, login rate limits, Argon2id, idempotency keys on operator create/publish and CSP (S1, S6) are not in the docs; added as additions, not conflicts.
- `AuditEntry` must be append-only yet erasable data must not sit in it: audit rows store no buyer fields.
- A restore of a seven-day backup can resurrect erased fields; `71` re-runs retention and erasure after a restore.
- S12 numeric targets apply as defaults even though no SLA is sold.

## 10. Items for the client's counsel or compliance review
- DPDP notice, consent and rights text for shoppers (the app collects none); retention periods; processor terms with hosting and database providers; breach-notification steps in the incident runbook.
- Environmental-claim wording on the public page, the "estimate" label and limitations text; any use of the words certified, audited, verified, offset or neutral (none are built).
- Licence and redistribution terms of the chosen emissions-factor source; Shopify app and API terms for the store.
- Licence and IP transfer terms (CT-06), tax treatment, warranty and support wording.

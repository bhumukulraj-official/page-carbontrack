# Progress ledger — CarbonTrack

Build agents update this file at the end of every stage. Statuses: `NOT STARTED`, `IN PROGRESS`, `DONE`, `BLOCKED (reason)`. Case statuses: `NOT RUN`, `PASS`, `FAIL`. A case is `PASS` only with a recorded run in `docs/engineering/TEST_EVIDENCE.md`.

Golden example (set by `20`): _not yet recorded_

## Prompts

| Prompt | Stage | Status | Branch / commit | Notes |
|---|---|---|---|---|
| 10-discovery-spec-lock | Start | NOT STARTED | | |
| 11-plan | Start | NOT STARTED | | |
| 12-scaffold | Start | NOT STARTED | | |
| 13-ci-guardrails | Start | NOT STARTED | | |
| 14-data-model | Start | NOT STARTED | | |
| 15-auth-permissions | Start | NOT STARTED | | |
| 16-cross-cutting-foundations | Start | NOT STARTED | | |
| 20-feature-F1 | Build | NOT STARTED | | |
| 21-feature-F2 | Build | NOT STARTED | | |
| 22-feature-F3 | Build | NOT STARTED | | |
| 23-feature-F4 | Build | NOT STARTED | | |
| 30-integration-shopify | Build | NOT STARTED | | |
| 35-background-work | Build | NOT STARTED | | |
| 38-ui-states-and-a11y | Build | NOT STARTED | | |
| 39-privacy-consent-retention | Build | NOT STARTED | | |
| 50-unit-test-gap-pass | Test | NOT STARTED | | |
| 51-integration-tests | Test | NOT STARTED | | |
| 52-e2e-acceptance | Test | NOT STARTED | | |
| 53-negative-security-privacy-tests | Test | NOT STARTED | | |
| 54-concurrency-idempotency-resilience | Test | NOT STARTED | | |
| 55-test-evidence-register | Test | NOT STARTED | | |
| 56-accessibility-and-responsive-checks | Test | NOT STARTED | | |
| 57-performance-smoke | Test | NOT STARTED | | |
| 60-self-review-and-human-pass | Review | NOT STARTED | | run after each stage |
| 61-security-review | Review | NOT STARTED | | |
| 62-independent-review | Review | NOT STARTED | | |
| 63-supply-chain-and-license-audit | Review | NOT STARTED | | |
| 70-deployment-staging | Ship | NOT STARTED | | |
| 71-backup-restore-runbook | Ship | NOT STARTED | | |
| 72-handover-docs | Ship | NOT STARTED | | |
| 73-release-gate-audit | Ship | NOT STARTED | | |
| 90-bugfix, 91-change-request, 92-resume-context, 93-dependency-update | Utility | NOT STARTED | | run on demand |

Skipped by design (see `00-PLAYBOOK.md`): 32, 33, 34, 36.

## Acceptance cases

Cases CT-F1-P to CT-F4-F come from `docs/engineering/TESTING_STRATEGY.md`. Cases CT-S, CT-C, CT-R, CT-SEC, CT-OPS and CT-CLAIM are derived from its "State and calculation checks", "Security and operational checks" and `PILOT_SPEC.md` go/no-go rules.

| Case | What it proves | Owning prompt(s) | Level | Status |
|---|---|---|---|---|
| CT-F1-P | approved order imports once with source ID and snapshot | 20, 30, 52 | integration, e2e | NOT RUN |
| CT-F1-F | invalid HMAC/shop/scope, malformed, duplicate, unsigned, cross-store, non-operator config rejected | 20, 30, 53 | unit, integration | NOT RUN |
| CT-F2-P | approved factor version/formula/units/rounding gives validated inputs | 21, 52 | unit, integration | NOT RUN |
| CT-F2-F | unapproved factor, unit mismatch, missing input block; worker cannot approve | 21, 52, 53 | unit, integration | NOT RUN |
| CT-F3-P | estimate shows kgCO2e, "estimate" label, factor version, assumptions | 22, 52 | unit, integration, e2e | NOT RUN |
| CT-F3-F | calculation failure or missing input shows no public value; public cannot edit | 22, 53 | integration | NOT RUN |
| CT-F4-P | methodology and optional badge publish; only published fields public | 23, 52 | integration, e2e | NOT RUN |
| CT-F4-F | missing methodology blocks badge; publish failure keeps prior version; worker/public cannot publish | 23, 52, 53 | integration | NOT RUN |
| CT-S-01 | every legal lifecycle transition succeeds | 20, 22, 50 | unit (property) | NOT RUN |
| CT-S-02 | every illegal transition or wrong-state action rejected | 20, 22, 50 | unit (property) | NOT RUN |
| CT-S-03 | missing/invalid inputs leave order `imported` with a visible reason | 21, 51 | unit, integration | NOT RUN |
| CT-S-04 | factor/input change creates a new estimate version needing re-review | 22, 51, 54 | integration | NOT RUN |
| CT-S-05 | unpublish removes public display, evidence kept | 23, 51, 52 | integration, e2e | NOT RUN |
| CT-C-01 | hand-calculated fixture matches approved factor/formula/units/rounding | 22, 50 | unit | NOT RUN |
| CT-C-02 | decimal rounding at boundaries | 22, 50 | unit | NOT RUN |
| CT-C-03 | missing weight/distance follows approved block/fallback, never zero | 21, 50 | unit | NOT RUN |
| CT-C-04 | zero/negative values handled as CT-03 says | 21, 50 | unit | NOT RUN |
| CT-C-05 | estimate stores exact input, factor and calculation versions | 14, 22, 51 | integration | NOT RUN |
| CT-R-01 | replay of same order/event gives one order and one estimate version | 20, 30, 51, 54 | integration | NOT RUN |
| CT-R-02 | concurrent duplicate deliveries give one order | 35, 54 | integration | NOT RUN |
| CT-R-03 | stale factor/estimate/publish write returns 409; repeated publish idempotent | 21, 22, 23, 54 | integration | NOT RUN |
| CT-R-04 | provider failure retryable, bounded backoff, manual retry reuses source ID, no false success | 35, 51, 54 | integration | NOT RUN |
| CT-SEC-01 | public sees only published fields; raw orders/factors/config inaccessible | 23, 39, 51, 52, 53 | integration, e2e | NOT RUN |
| CT-SEC-02 | worker cannot approve factors or publish | 15, 21, 23, 53 | integration | NOT RUN |
| CT-SEC-03 | tokens and buyer PII absent from logs and public pages | 16, 30, 39, 51, 53 | unit, integration | NOT RUN |
| CT-SEC-04 | field minimisation and retention verified | 39 | integration | NOT RUN |
| CT-SEC-05 | cross-store access denied on every entity | 15, 20, 53 | integration | NOT RUN |
| CT-OPS-01 | staging smoke of F1–F4 and failure cases | 70 | manual/e2e on staging | NOT RUN |
| CT-OPS-02 | backup restore drill recorded | 71 | manual | NOT RUN |
| CT-OPS-03 | representative order/factor/estimate/badge verified on staging | 70 | manual | NOT RUN |
| CT-CLAIM-01 | no certified/audited/offset wording in any public output | 13, 22, 23, 53, 61 | unit, integration | NOT RUN |

## Decisions and deviations

_None recorded yet._

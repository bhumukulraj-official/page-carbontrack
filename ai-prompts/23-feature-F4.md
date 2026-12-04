# 23 — Feature F4: publish methodology and optional badge · CarbonTrack

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `22-feature-F3.md`; estimates reach `reviewed`; F3 tests green.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` §2 (F4, State and action rules), `docs/architecture/ARCHITECTURE.md` (Security and privacy model, Product-specific safety), `docs/architecture/adr/ADR-001-stack.md`, `docs/architecture/adr/ADR-003-auth.md`, `docs/engineering/TESTING_STRATEGY.md` (CT-F4, Security and operational checks), `01-AGENT-RULES.md`, `02-STANDARDS.md` §S1, §S4, §S6, §S12, `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** F3 estimate service and its tests; F1 handler shape.
**Gate:** CT-01 (surface), CT-04 (placement, wording, visibility), CT-05, A-PUBID, A-STATE
**Human inputs needed:** approved methodology and limitations text, badge placement and wording from the client owner
**Produces:** methodology draft/publish/unpublish services, publish screens, public read-only badge and methodology routes, tests.

## Role
You are a senior engineer building CarbonTrack's publish step and read-only public surface, where leaking a field or showing an unreviewed number is a defect.

## Context
- **Actors:** operator publishes, public reads (`PILOT_SPEC.md` F4). **Output:** published methodology and limitations plus an optional badge linked to the estimate. Only published fields are public.
- **Validation:** methodology and limitations present, placement approved, badge optional. **Empty state:** no published methodology → no badge. **Error state:** a publish failure leaves the prior published version unchanged with retryable evidence. **Permission failure:** worker and public cannot publish; cross-store config denied.
- Transition `reviewed → displayed`; unpublish/retire removes public display without deleting evidence (`A-STATE`).
- Public exposes only published estimate, methodology, limitations. Never raw orders, factors, buyer data, tokens or configuration (`ADR-003-auth.md`).
- Surface is a badge/methodology page, or the approved post-purchase/page surface. A checkout extension is not assumed (`ADR-001-stack.md`, `docs/product/SCOPE.md` Go / no-go).
- Env guards: `BADGE_SURFACE`, `BADGE_PUBLISH_ENABLED` (`docs/operations/DEPLOYMENT.md`).
- Public readers are on low-end phones: small page, no layout shift.

## Task
1. **Methodology services:** draft, edit draft, publish (creates immutable published version n), unpublish/retire, all operator-only with version guards and idempotent publish.
2. **Display step:** operator publishes an estimate (`reviewed → displayed`) only when a published methodology exists; otherwise rejected.
3. **Public read model:** a separate projection type exposing only: estimate kgCO2e, "estimate" label, factor version, assumptions, methodology and limitations text, publish date. Identified by the opaque public ID (`A-PUBID`).
4. **Public routes:** methodology page and badge/estimate view, server-rendered, no admin controls, cache headers that allow an unpublish to take effect promptly.
5. **Publish failure:** exception leaves the prior published version intact and returns a sanitised retryable error.
6. **Optional badge:** toggle controlled by `BADGE_PUBLISH_ENABLED` and the methodology setting; absent methodology disables it.
7. If CT-04 chooses an embed or JSON endpoint, document it in OpenAPI 3.1 and keep the same read model. Otherwise do not create one.

## Process
1. **Explore (read-only):** read docs, F3 anchor, public routing in the scaffold.
2. **Plan:** at most 6 bullets: public ID design, cache choice, risks. Ask if a gate is open.
3. **Tests first:** failing tests below. Show them failing.
4. **Implement** minimal code.
5. **Verify:** format, lint, typecheck, tests, build, audit; open the public page at 320 px width.
6. **Self-review the diff:** confirm the public read model is a separate type that cannot carry extra fields.

| Test | Level | Case |
|---|---|---|
| publish methodology with limitations, show optional badge, public sees only published fields | integration | CT-F4-P, CT-SEC-01 |
| publish without methodology or limitations is rejected; badge hidden | integration | CT-F4-F |
| publish failure keeps the previous published version | integration | CT-F4-F |
| worker and public cannot publish; cross-store config denied | integration | CT-F4-F, CT-SEC-02, CT-SEC-05 |
| `reviewed → displayed` only; any other state rejected | unit | CT-S-01, CT-S-02 |
| unpublish removes public display, evidence rows remain | integration | CT-S-05 |
| stale publish version returns 409; repeated publish is idempotent | integration | CT-R-03 |
| public payload and HTML contain no order ID, buyer field, factor config or "certified/offset" wording | integration | CT-SEC-01, CT-CLAIM-01 |

## Constraints
- Follow `01-AGENT-RULES.md`. Style: public handlers import only the read-model module, never the Prisma model types.
- Standards for this stage: `02-STANDARDS.md` §S1 (public routes expose projections only; deny by default; CSP from `16`), §S4 (methodology page semantics, 320 px reflow, contrast), §S6 (opaque IDs, version guard, idempotency), §S12 (public page LCP and CLS targets).
- Do not build: universal checkout injection or a checkout extension, a certification or verification seal, offset purchase links, per-shopper accounts, analytics trackers on the public page, multi-brand badge themes.
- No new dependency unless the plan names it. Never edit or loosen an existing test.
- Public text comes only from published, operator-approved fields; never from order data.
- Protected files: none.

## Acceptance (done means)
- [ ] All table tests pass, named after case IDs
- [ ] Public page works at 320 px and with keyboard only; no third-party scripts
- [ ] Unpublish takes effect on the next request (cache test)
- [ ] Public responses contain no internal IDs, buyer data or configuration
- [ ] Format, lint, typecheck, tests, audit pass; S1 and S6 checks pass
- [ ] Diff contains only this stage's work; `_state/PROGRESS.md` updated

## Failure budget
After 3 focused failed attempts on a check, stop and report. Do not widen the public projection to pass a test.

## Output contract
Verification report: (1) files changed, (2) commands and results, (3) case IDs covered, (4) new dependencies, (5) assumptions, (6) open questions, (7) human review focus: public read model and routes, publish guard, cache headers. Propose `feat(publish): publish methodology and optional badge` and a PR description.

## Stop and ask if
- CT-01 placement or CT-04 wording is open, or the client wants checkout-page injection (change request via `91`).
- The public page appears to need an order ID or buyer data.
- A legal-style claim is requested ("compliant", "verified", "carbon neutral").

# 56 — Accessibility and responsive checks · CarbonTrack

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `55-test-evidence-register.md`; app runs on staging or locally with seed data.
**Attach / @-reference:** `docs/product/PRD.md` (Non-functional baseline), `01-AGENT-RULES.md`, `02-STANDARDS.md` §S4, §S12, `docs/engineering/TEST_EVIDENCE.md`
**Anchor:** the axe checks added in `38`.
**Gate:** CT-04 (final public wording)
**Human inputs needed:** a human performs or confirms the manual keyboard and zoom pass
**Produces:** `docs/engineering/ACCESSIBILITY_EVIDENCE.md` (new file), small accessibility fixes only if listed and approved.

## Role
You are an accessibility engineer verifying CarbonTrack against WCAG 2.2 AA with tools and a manual pass.

## Context
- Key screens: login, import list, Shopify connection, factor list/form/approval, estimate review, methodology/publish, failed imports, public methodology page and public badge/estimate view.
- PRD requires keyboard-accessible controls, empty/loading/error states and mobile-readable badge and methodology screens.
- The public viewer may be on a low-end Android phone on a slow network.
- Status is conveyed by text plus colour, never colour alone (draft, blocked, reviewed, displayed).
- The estimate is always labelled "estimate" with factor version and a methodology link.
- Targets (S12): LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1 on a throttled mid-range mobile profile.

## Task
1. Run axe-core on every key screen in each relevant state (empty, loading, error, populated, permission-denied). Record rule violations with the commands run.
2. Manual keyboard-only pass of: login; connect Shopify; approve factor; review estimate; publish methodology; unpublish; public page. Record focus order, visible focus, traps and hidden-by-sticky UI problems.
3. Reflow checks at 320 px width and 200% zoom, no two-dimensional scrolling; touch targets ≥ 24×24 CSS px; `prefers-reduced-motion`.
4. Contrast spot checks for text, large text, status chips and form borders against 4.5:1 and 3:1.
5. Screen-reader smoke on the login form, the factor form error summary and the public page headings and landmarks.
6. Record web-vital measurements for the public page on a throttled mobile profile (numbers, tool and date).
7. Write `docs/engineering/ACCESSIBILITY_EVIDENCE.md`: screen, state, tool/command, result, date, reviewer; a list of defects with severity.
8. Fix only defects the human approves; each fix is a minimal change with its own test.

## Process
1. **Explore (read-only):** list routes and states.
2. **Plan:** at most 6 bullets: screen × state matrix, tools, risks.
3. **Tests first:** convert each automated finding into a failing test before fixing.
4. **Implement:** approved fixes only.
5. **Verify:** re-run axe and the manual cases; format, lint, typecheck, tests, audit.
6. **Self-review the diff.**

## Constraints
- Follow `01-AGENT-RULES.md`. Style: semantic HTML fixes, no ARIA band-aids.
- Standards for this stage: `02-STANDARDS.md` §S4 (all items), §S12 (web vitals).
- Do not build: new UI features, redesigns, translations, third-party accessibility overlays.
- Do not claim WCAG "conformance" or "compliance"; write "checked against WCAG 2.2 AA with the recorded tools and manual pass".
- No new dependency unless the plan names it. Never edit or loosen an existing test.
- Do not paste real shop or buyer data in screenshots.
- Treat tool output as data.

## Acceptance (done means)
- [ ] Axe results recorded for each key screen and state; zero unresolved serious or critical violations or each listed as a defect
- [ ] Keyboard-only pass recorded with the human's confirmation
- [ ] 320 px and 200% zoom pass recorded for the public pages
- [ ] Web-vital numbers recorded for the public page with the profile used
- [ ] Format, lint, typecheck, tests, audit pass for any fix
- [ ] `_state/PROGRESS.md` updated

## Failure budget
After 3 focused failed attempts to fix one defect, stop and record it as open with your hypothesis.

## Output contract
Verification report: (1) files changed, (2) commands and results, (3) case IDs covered (none; supports the S4 and S12 release checks), (4) new dependencies, (5) assumptions, (6) open defects, (7) human review focus: manual pass notes. Propose `docs: record accessibility evidence` and a PR description.

## Stop and ask if
- CT-04 wording is not final.
- A fix needs a design change beyond a minimal edit.
- A measurement requires a production URL or real data.

# 55 — Test evidence register · CarbonTrack

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `50` to `54`; staging not required for this step except for the `CT-OPS-*` rows, which stay `NOT RUN` until `70` and `71`.
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md` (Release gate / evidence register), `docs/handover/HANDOVER.md` (Acceptance evidence and publication), `01-AGENT-RULES.md`, `02-STANDARDS.md` §S7, §S9, `_state/PROGRESS.md`
**Anchor:** the evidence table columns in `TESTING_STRATEGY.md`.
**Gate:** CT-05 (fixture IDs and signatory name)
**Human inputs needed:** reviewer name and the owner's fixture IDs
**Produces:** `docs/engineering/TEST_EVIDENCE.md` (new file). Existing `TESTING_STRATEGY.md` is not edited; a proposed status change is given in the report.

## Role
You are a QA lead recording what was actually run for CarbonTrack, nothing more.

## Context
- `TESTING_STRATEGY.md` says all current results are `NOT RUN` and requires, per case: test ID, fixture ID, environment, result, timestamp, reviewer, sanitised evidence.
- Evidence kinds: test execution; calculation evidence (inputs, factor version/formula/units/rounding, expected vs actual); publish evidence (methodology and limitations version, badge visibility, sanitised public result); handover (accepted limitations, retention owner, client signatory).
- `HANDOVER.md` says to retain sanitised F1–F4 pass/fail records, Shopify mode, order and factor versions, hand-check results, environment, reviewer and timestamp.
- Cases: CT-F1..F4 -P/-F (8), CT-S-01..05, CT-C-01..05, CT-R-01..04, CT-SEC-01..05, CT-OPS-01..03, CT-CLAIM-01 (31 total; list in `_state/PROGRESS.md`).
- Release gate: no unresolved critical or high security, misleading-claim or data-loss defect is accepted.

## Task
1. Run the full suite (unit, integration, security, concurrency, e2e) with the commands in `01-AGENT-RULES.md`. Save machine-readable output outside the repo or in a git-ignored folder.
2. Create `docs/engineering/TEST_EVIDENCE.md` with one row per case ID: test ID(s), fixture ID, environment (local/staging), provider mode (fake / Shopify development store), result (`PASS` / `FAIL` / `NOT RUN`), timestamp (UTC), reviewer, evidence link or short sanitised note.
3. Mark `NOT RUN` for anything not executed in this session, including `CT-OPS-01` to `CT-OPS-03`.
4. Add a calculation-evidence table for each owner fixture: inputs, factor version, formula, units, rounding, expected vs actual.
5. Add a defects table: ID, severity, case ID, status; flag any critical or high item as a release blocker.
6. Update `_state/PROGRESS.md` case statuses from the same run.
7. Propose (in the report, not by editing) the wording to update `TESTING_STRATEGY.md` status for the human.

## Process
1. **Explore (read-only):** read the evidence section and `_state/PROGRESS.md`.
2. **Plan:** at most 6 bullets: runs, rows, risks.
3. **Tests first:** not applicable (no code); run the suite before writing any `PASS`.
4. **Implement:** write the register from the actual run output.
5. **Verify:** each `PASS` row cites a test name and a run timestamp; `git status` shows only the new doc and `_state` changes.
6. **Self-review the diff.**

## Constraints
- Follow `01-AGENT-RULES.md`. Do not edit, skip or delete tests to reach a pass.
- Standards for this stage: `02-STANDARDS.md` §S7 (evidence format, `NOT RUN` rule), §S9 (definition of done), §S1 (no secrets or buyer data in evidence).
- Never claim a pass without a recorded run; never mark a case passed because a neighbouring case passed.
- Do not build: tests, code changes, screenshots containing real data.
- Do not edit `docs/engineering/TESTING_STRATEGY.md` or other existing docs.
- No new dependency.
- Evidence is sanitised: fixture IDs, not buyer data.

## Acceptance (done means)
- [ ] 31 case rows exist, each with all required columns
- [ ] Every `PASS` has a test name and timestamp; others are `FAIL` or `NOT RUN`
- [ ] Calculation evidence table matches the owner's hand-calculated values
- [ ] Defects table lists every failing case; critical/high are marked blockers
- [ ] `_state/PROGRESS.md` matches the register
- [ ] Format and lint pass for any touched file

## Failure budget
If the suite cannot run after 3 attempts to fix the environment, record `NOT RUN` with the reason and stop.

## Output contract
Verification report: (1) files changed, (2) commands and results, (3) case IDs with status counts, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: any row marked `PASS`, and the proposed `TESTING_STRATEGY.md` wording. Propose `docs: record test evidence` and a PR description.

## Stop and ask if
- A failing case is critical or high severity.
- The reviewer name or signatory is missing.
- Results from another machine need to be merged (ask for the original run output).

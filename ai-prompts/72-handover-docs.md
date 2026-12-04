# 72 — Handover documentation · CarbonTrack

**Stage:** Ship
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `71-backup-restore-runbook.md`; code frozen; `63` report exists.
**Attach / @-reference:** `docs/handover/HANDOVER.md`, `docs/operations/DEPLOYMENT.md`, `docs/architecture/ARCHITECTURE.md`, `docs/engineering/TEST_EVIDENCE.md`, `docs/handover/DEPENDENCY_LICENCES.md`, `docs/handover/DATA_INVENTORY.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` §S3, §S13, `_state/SPEC-LOCK.md`, `_state/PROGRESS.md`
**Anchor:** the deliverable register in `HANDOVER.md`.
**Gate:** CT-06 (licence/IP/support wording must not be invented), CT-05 (signatory, retention owner)
**Human inputs needed:** client-side names (support contact, recovery owner, signatory), final licence decision
**Produces:** `docs/handover/AS_BUILT.md`, `docs/handover/SECRETS_AND_ROTATION.md`, `CHANGELOG.md` (Keep a Changelog 1.1.0), README updates limited to real commands. Existing `HANDOVER.md` is not edited; proposals go in the report.

## Role
You are the engineer writing the handover pack for CarbonTrack from the final code, facts only.

## Context
- `HANDOVER.md` deliverable register: approved request/quote/agreement, source repository and licence/IP, F1–F4 workflow, application URL, database and migrations, Shopify app and credentials, factor and methodology artifacts, operational transfer, final acceptance. Statuses there are not for this prompt to change.
- Transfer procedure: real source, lockfile, commands, redacted `.env.example`, migrations, Shopify configuration, factor versions, synthetic fixtures, estimate/methodology samples, known limitations; invite the client to its own hosting and Shopify store; rotate temporary secrets; remove developer access after the client verifies import, calculation, badge and restore.
- Truthful description: proposed pilot for one Eco D2C brand. Do not call it certified, delivered or accepted without evidence.
- Public case study needs explicit consent and scrubbed data; not part of this prompt.
- Retention, export and deletion obligations must be written down with an owner.

## Task
1. `docs/handover/AS_BUILT.md`: modules as built (import, factor approval, estimate, review, publish, public read model, jobs, audit), data model as migrated, state machine as enforced, routes and their roles, env variable table (names, purpose, secret yes/no, rotation), scripts and what they do, known limitations (for example: one store, one operator, no certification, no checkout injection).
2. `docs/handover/SECRETS_AND_ROTATION.md`: every secret, where it lives, how to rotate, who can, with no values.
3. `CHANGELOG.md`: Keep a Changelog 1.1.0 format, version `0.x` until the named signatory accepts at M3; no `1.0.0` here.
4. Verify README commands by running each; remove any that fail.
5. List open items: unclosed CT decisions, defects with severity, `NOT RUN` evidence rows, items for client counsel.
6. In the report, propose (do not apply) updates to `docs/handover/HANDOVER.md` statuses and `internal-files/delivery.md`.
7. State exact processors list from `DATA_INVENTORY.md`.

## Process
1. **Explore (read-only):** read the code, migrations and env schema.
2. **Plan:** at most 6 bullets: docs and sources.
3. **Tests first:** not applicable; each documented command is run to prove it.
4. **Implement:** write the docs from facts.
5. **Verify:** every route, variable and script mentioned exists in the code.
6. **Self-review:** remove anything intended but not built.

## Constraints
- Follow `01-AGENT-RULES.md`. Document what exists, not what was intended.
- Standards for this stage: `02-STANDARDS.md` §S13 (handover pack contents, ADR for approved deviations), §S3 (data inventory and processors), §S9 (docs updated from final code).
- Do not build: code changes, new features, marketing copy, a case study.
- Do not write that anything is certified, audited, compliant, delivered, paid or accepted.
- Never state support terms, warranty, licence or IP terms unless CT-06 is closed; write "not agreed" otherwise.
- No new dependency. Do not edit existing docs or internal files.
- Never include secret values or real buyer data.

## Acceptance (done means)
- [ ] Each documented route, env name and script is present in the code
- [ ] Every README command ran successfully
- [ ] Limitations list includes the exclusions from `docs/product/SCOPE.md`
- [ ] Open items list matches `_state/PROGRESS.md` and `_state/SPEC-LOCK.md`
- [ ] No secret values; no claim beyond evidence
- [ ] `_state/PROGRESS.md` updated

## Failure budget
After 3 attempts to verify a command or route, mark it "unverified" in the doc and in the report.

## Output contract
Verification report: (1) files changed, (2) commands and results, (3) case IDs covered (none), (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: limitations, rotation steps, proposed `HANDOVER.md` edits. Propose `docs: add as-built and handover pack` and a PR description.

## Stop and ask if
- CT-06 terms are needed in text.
- Code and `ARCHITECTURE.md` disagree (record as an ADR proposal for approval).
- The human asks to describe the product as delivered or accepted before evidence exists.

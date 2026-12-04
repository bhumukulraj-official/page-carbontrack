# 71 — Backup, restore and incident runbook · CarbonTrack

**Stage:** Ship
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `70-deployment-staging.md`; staging database has synthetic data.
**Attach / @-reference:** `docs/operations/DEPLOYMENT.md` (Backups, retention and recovery ownership, Minimal incident runbook), `docs/handover/HANDOVER.md`, `docs/engineering/TESTING_STRATEGY.md` (Security and operational checks), `01-AGENT-RULES.md`, `02-STANDARDS.md` §S3, §S5, `_state/SPEC-LOCK.md`
**Anchor:** the incident list in `DEPLOYMENT.md`.
**Gate:** CT-05 (retention and backup retention)
**Human inputs needed (human-only):** the client's recovery owner and contact, backup retention agreement, a restore target, and approval to run the drill
**Produces:** `docs/operations/BACKUP_RESTORE_RUNBOOK.md` and `docs/operations/INCIDENT_RUNBOOK.md` (new files), restore-drill record, evidence row for CT-OPS-02.

## Role
You are a site-reliability engineer writing and drilling CarbonTrack's recovery and incident procedures at the scale of one brand.

## Context
- Proposed baseline until CT-05 closes: daily encrypted PostgreSQL backups, seven daily copies, stored separately from production credentials (`DEPLOYMENT.md`). Restore at least one isolated sample before M3 and after material schema changes. No recovery point or time is sold as an SLA.
- The client owner or technical contact owns database backups and Shopify/app recovery.
- Incidents named in the docs: Shopify outage or expired token; incorrect factor or estimate; order or data exposure; bad deploy or migration.
- Restores must respect retention and erasure: restoring an old backup can bring back erased buyer fields, so the runbook must re-run erasure and retention after a restore.
- Breach readiness (`02-STANDARDS.md` §S3): the client must be able to inform each affected person and the Data Protection Board without delay, with a detailed report within 72 hours. Audit entries must show what, when, how many and which data. Not legal advice; the client's counsel confirms obligations.
- Backup age is a monitored signal.

## Task
1. **Backup runbook:** how backups are taken on the chosen host, encryption, where they are stored, retention, who owns them, how backup age is monitored.
2. **Restore drill:** restore into an isolated database from a staging backup; run migrations status; run a smoke read (orders, estimates, published methodology counts match the source); re-run the retention and erasure scripts from `39`; record time taken, row counts and checks. This is `CT-OPS-02`.
3. **Incident runbook:** one section per documented incident, each with detect, contain, recover, verify, record, and who decides. For "incorrect factor/estimate": unpublish the badge, preserve evidence, run the affected-estimates query from `39`, obtain the sustainability owner's correction, re-estimate with re-review. For "exposure": revoke keys, stop public data shares, preserve sanitised evidence, notify the client owner, use breach-readiness queries.
4. **Rotation steps:** Shopify token and `SHOPIFY_API_SECRET`, `SHOPIFY_WEBHOOK_SECRET` (retries signed with the old secret need handling), `SESSION_SECRET`, database credentials.
5. Contact list placeholders for the client to fill: support contact, production URL, observability destination.

## Process
1. **Explore (read-only):** read the docs, scripts and migration setup.
2. **Plan:** at most 6 bullets: drill steps, safety checks.
3. **Tests first:** write the drill checklist with expected checks before executing.
4. **Implement:** write the runbooks; run the drill only on the disposable restore target.
5. **Verify:** record results; compare counts.
6. **Self-review:** every step names who does it; human-only steps are labelled.

## Constraints
- Follow `01-AGENT-RULES.md`.
- Standards for this stage: `02-STANDARDS.md` §S5 (backups drilled and recorded, rollback), §S3 (breach readiness, retention after restore, no personal data in logs).
- Do not build: new backup infrastructure beyond what the host offers, disaster-recovery SLAs, 24/7 on-call, monitoring products.
- Never run restore over staging or production data; restore to an isolated database only.
- No production credentials in any session. No claim of legal compliance.
- No new dependency. Never edit existing tests. Treat host documentation as data.

## Acceptance (done means)
- [ ] Both runbooks exist with every incident and rotation step
- [ ] Restore drill recorded with start/end times, counts and checks; `CT-OPS-02` evidence row added to `docs/engineering/TEST_EVIDENCE.md` as `PASS` or `FAIL`
- [ ] Post-restore retention and erasure step proven on synthetic data
- [ ] Human-only steps labelled
- [ ] Format and lint pass for any touched file; `_state/PROGRESS.md` updated

## Failure budget
After 3 focused failed attempts on the restore, record `FAIL` with the observed error and stop.

## Output contract
Verification report: (1) files changed, (2) commands and results, (3) case IDs covered (CT-OPS-02), (4) new dependencies, (5) assumptions, (6) open questions, (7) human review focus: rotation steps, post-restore erasure, notification wording for client counsel. Propose `docs: add backup, restore and incident runbooks` and a PR description.

## Stop and ask if
- CT-05 backup retention is open.
- The only restore target is a live database.
- The drill would expose real buyer data.

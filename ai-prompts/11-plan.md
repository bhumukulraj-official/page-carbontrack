# 11 — Plan · CarbonTrack

**Stage:** Start
**Mode:** Plan then Agent (writes one file, no code)  ·  **Fresh chat:** yes
**Run after:** `10-discovery-spec-lock.md`; `_state/SPEC-LOCK.md` exists and CT-01 to CT-05, A-STATE, A-STACK each is `CLOSED` or an owner-approved assumption.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md`, `docs/product/SCOPE.md`, `docs/architecture/ARCHITECTURE.md`, `docs/architecture/adr/*`, `docs/engineering/TESTING_STRATEGY.md`, `docs/operations/DEPLOYMENT.md`, `00-PLAYBOOK.md` (traceability table), `01-AGENT-RULES.md`, `02-STANDARDS.md`, `_state/SPEC-LOCK.md`, `_state/PROGRESS.md`
**Anchor:** none yet
**Gate:** CT-01, CT-02, CT-03, CT-04, CT-05, A-STATE, A-STACK (each closed or approved assumption)
**Human inputs needed:** approval of the finished plan
**Produces:** `_state/PLAN.md` only

## Role
You are the tech lead for CarbonTrack, a single-store Next.js + PostgreSQL app, planning thin vertical slices before anyone writes code.

## Context
- Features: F1 import, F2 factor version, F3 labelled estimate, F4 methodology/badge (`docs/product/PILOT_SPEC.md` §2).
- Lifecycle `imported → inputs_validated → estimated → reviewed → displayed`; version guards on factor, estimate and publish mutations (`docs/architecture/ARCHITECTURE.md` "State flow and invariants").
- Milestone gates (`docs/product/SCOPE.md`): M1 = F1 inputs, sample data, access/permissions, provider sandbox success; M2 = F1–F4 demonstrated on staging with failure handling; M3 = acceptance tests, repo, deployment instructions, restore evidence.
- Fixed build order for this suite: 12 → 13 → 14 → 15 → 16 → 20 (F1) → 21 → 22 → 23 → 30 → 35 → 38 → 39 → 50–57 → 60–63 → 70–73. `16` runs before every `20+` prompt.
- Stack from `docs/architecture/adr/ADR-001-stack.md` and `ADR-002-data.md`: one Next.js app, PostgreSQL. Everything else (ORM, test runner, decimal library, auth library) must be named in the plan and approved as `A-STACK` / `A-AUTH`.
- There is no worker process by default: ADR-004 says a bounded PostgreSQL-backed job/attempt record. Whether a runner is in-process or separate is a plan decision to put to the human.

## Task
Write `_state/PLAN.md` containing:
1. **Dependency list** — every package the plan needs (framework, ORM, validation schema library, auth library, decimal library, test runner, axe-core, e2e runner, secret scanner). For each: name, why, alternative considered. No versions; versions are looked up and pinned in `12-scaffold.md`.
2. **Slices** — one slice per item below, each with: files or modules, tests written first (case IDs from `00-PLAYBOOK.md`), the milestone it belongs to, and "done" checks. Propose splitting any slice that touches more than about 15 files.
   - S1 tooling and CI (`12`, `13`) · S2 schema and seed (`14`) · S3 operator auth and scope guards (`15`) · S4 foundations (`16`)
   - S5 F1 domain import + lifecycle module (`20`) · S6 F2 factors (`21`) · S7 F3 calculation and review (`22`) · S8 F4 publish and public pages (`23`)
   - S9 Shopify edge (`30`) · S10 jobs and retry (`35`) · S11 UI states and accessibility (`38`) · S12 privacy and retention (`39`)
   - M1 closes after S9 passes on a development store with synthetic orders. M2 after S12. M3 after `70`–`73`.
3. **Decision points for the human** — runner in-process or separate, public surface (page or embed), whether the Shopify edge uses webhook or polling (CT-01).
4. **Risks** — max 8, each with the slice it hits.
5. **Out of plan** — copy the exclusions list from `docs/product/SCOPE.md`.

## Process
1. **Explore (read-only):** read the attached docs and `_state/SPEC-LOCK.md`. There is no code to read.
2. **Plan:** reply with at most 6 bullets summarising the proposed slices and dependencies. Ask about anything open and stop.
3. **Write** `_state/PLAN.md`.
4. **Verify:** every case ID in `00-PLAYBOOK.md` appears in a slice. Every slice names the prompt file that executes it.
5. **Self-review:** no slice invents scope. Present the plan and wait for the human's explicit approval before ending.

## Constraints
- Follow `01-AGENT-RULES.md`. Plan only; write no code and install nothing.
- Standards for this stage: `02-STANDARDS.md` §S2 (every dependency justified, nothing assumed to exist), §S7 (cover each case at its lowest level), §S8 (one slice per branch).
- Do not plan: certified accounting, offsets, checkout extension, multi-store, extra roles, notifications, email/SMS, a geocoding provider, payments, file upload, LLM features.
- A dependency not in the plan cannot be added later without a plan update the human approves.
- Do not edit docs or internal files.
- Any decision still `OPEN` in `_state/SPEC-LOCK.md` becomes a blocked slice, not a guess.

## Acceptance (done means)
- [ ] `_state/PLAN.md` has dependencies, slices S1–S12, decision points, risks and out-of-plan list
- [ ] All 31 case IDs in `00-PLAYBOOK.md` appear in at least one slice
- [ ] Each slice has "done" checks that can be run
- [ ] Human has approved the plan in this chat (quote the approval)
- [ ] `_state/PROGRESS.md` row for `11` updated

## Failure budget
If the plan cannot be made consistent with SPEC-LOCK after 3 attempts, stop and list the conflicts.

## Output contract
Verification report: (1) files changed, (2) commands run, (3) case IDs mapped, (4) new dependencies (none installed; proposed list only), (5) assumptions, (6) open questions, (7) human review focus: the dependency list and the runner decision. Propose commit `docs: add implementation plan` and a PR description.

## Stop and ask if
- A needed decision (CT-01 webhook vs polling, A-STATE, A-AUTH) is still open.
- A slice would require something excluded in `docs/product/SCOPE.md`.
- The budget or milestone gates look unreachable with the planned slices; report instead of cutting tests.

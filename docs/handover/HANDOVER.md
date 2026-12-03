# Handover — CarbonTrack

**Handover checklist. No delivery, payment, source transfer or client acceptance has occurred.** Budget: ₹30,500 provisional, not proof of paid work.

## Deliverable register

| Item | Current status | Evidence required |
|---|---|---|
| Approved request/quote/agreement | Not supplied | Signed scope, price/tax, revisions, support and schedule |
| Source repository and license/IP terms | Not built / not agreed | Real repository/archive, version/commit, dependency notices |
| F1–F4 workflow | Not implemented | Sanitized demonstration and pass/fail evidence for Shopify import, factor approval, estimates and methodology/badge |
| Live/staging application | Not deployed | HTTPS URL, operator access owner and smoke result |
| Database/schema and migrations | Proposed only | Migration files, export and tested isolated restore |
| Shopify app and credentials | Not configured | Client-owned store/app, approved fields/scopes and rotated secrets |
| Factor/methodology artifacts | Not approved | Factor source/version/formula/units/rounding and signed methodology/limitations |
| Operational transfer | Not performed | Commands, backup owner, monitoring and incident runbook |
| Final client acceptance | Not recorded | Named sustainability/owner signatory and approval date |

## Product-specific artifacts to verify

- Synthetic Shopify order import with approved fields, HMAC/read evidence and duplicate-event handling.
- Approved factor set/version and hand-checked estimate examples, including missing weight/distance behavior and rounding.
- Methodology/limitations page and optional badge on the approved surface, with no certified/offset claim.
- Publish/unpublish evidence and operator-only factor/publish permissions.
- Estimate retention/export evidence and a list of affected estimates if a factor version changes.

## Open integration/compliance gates

- CT-01: Shopify fields, scopes, webhook/read method and checkout/page placement — Client owner + provider — **Open — blocker**.
- CT-02: factor source/version/formula/units/rounding and approval owner — Client sustainability owner — **Open — blocker**.
- CT-03: missing weight/distance behavior and fallback/blocking rule — Client sustainability owner — **Open — blocker**.
- CT-04: badge placement, methodology/limitations wording and visibility — Client owner — **Open — blocker**.
- CT-05: representative synthetic orders, acceptance signatory and retention — Client owner — **Open — blocker**.
- CT-06: tax, revisions, warranty/support/cancellation and IP terms — Studio lead + Client owner — **Open — commercial gate**.

## Source and access transfer procedure

Transfer the actual source, lockfile, proposed commands, redacted `.env.example`, migrations, Shopify configuration, factor versions, synthetic fixtures, estimate/methodology samples and known limitations. Invite the client to its own hosting and Shopify store rather than emailing passwords. Rotate temporary Shopify/session secrets and remove developer access only after the client verifies import, calculation, badge and restore. Confirm order/factor/estimate export, retention and deletion obligations.

## Acceptance evidence and publication

Retain sanitized F1–F4 pass/fail records, Shopify mode, order/factor versions, hand-check results, environment and reviewer/timestamp in `../engineering/TESTING_STRATEGY.md`. Current truthful description: **proposed CarbonTrack pilot for one Eco D2C brand**. Do not call it built, certified or delivered until real evidence and client acceptance exist. A public case study needs explicit consent, scrubbed order data, licensed assets and real links; publish a curated draft, not this private handover bundle.

## Required decisions before contract

Name the acceptance owner; confirm Shopify access, factor/methodology ownership, badge surface, retention, supported environment, exclusions and tax; agree warranty/support/revision count, final IP/license terms and payment release criteria. Document unresolved limitations before acceptance instead of treating unchecked tasks as delivered.

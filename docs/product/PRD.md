# Product requirements — CarbonTrack

Status: proposed for client confirmation. Budget envelope: ₹30,500. BRD, per-feature behavior and open decisions: `PILOT_SPEC.md`.

## Business need and payer

Eco brands want to show an order-level footprint without a certified carbon-accounting engagement. The buyer is the founder/sustainability owner at one Eco D2C brand; the buyer pays the studio **₹30,500** and pays Shopify/hosting fees directly. Today the brand manually estimates from order weight/distance in spreadsheets or makes unsupported claims. The job is to import agreed Shopify order fields, apply a client-approved factor version and show a clearly labelled estimate with methodology. The buyer can show customers an order estimate and its assumptions.

## Users and intended result

- **Operator:** connects Shopify, approves factors, reviews estimates and publishes methodology/badge.
- **Worker/service:** imports orders, validates inputs and computes estimates; cannot approve factors or publish claims.
- **Public badge viewer:** sees only published estimate/methodology/limitations; no order or configuration access.
- **Anonymous/public:** no admin or order access. See `PILOT_SPEC.md` for the permission matrix.

## Pilot functional requirements

1. **F1:** Import agreed Shopify order fields with verified shop/scope and idempotent source order IDs.
2. **F2:** Apply a client-approved emissions factor version with explicit source, formula, units and rounding.
3. **F3:** Display a clearly labelled estimated order footprint with factor version and assumptions; missing inputs follow the approved block/fallback.
4. **F4:** Publish methodology and limitations beside an optional badge using only published fields.

## Main user journey

The operator connects Shopify and approves the factor set. The worker imports an order, validates inputs and computes an estimate. The operator reviews it and publishes the methodology/badge. A missing input or provider failure remains visible and no value is invented. Factor/input changes create a new estimate version and require re-review before display.

Domain lifecycle proposal: `imported → inputs_validated → estimated → reviewed → displayed`.

## Acceptance and success evidence

- Demonstrate F1–F4 using the pass/fail cases in `../engineering/TESTING_STRATEGY.md`; retain sanitized evidence in the handover checklist.
- Prove invalid HMAC/scope, missing weight/distance, unapproved factor, calculation failure, publish failure and public access boundaries before go-live.
- Prove a hand-calculated fixture matches the approved factor version/formula/units/rounding and that replaying an order does not duplicate an estimate.
- No certified green, audited-emissions or offset claims. Agree numeric targets using client-approved representative orders before acceptance.

## Dependencies and launch constraints

- The client supplies Shopify fields/scopes, factor source/version/formula/units/rounding, missing-input behavior and badge placement (`PILOT_SPEC.md` §3).
- No certified carbon accounting, offsets marketplace, universal Shopify checkout injection or audited emissions.
- Checkout-extension eligibility must be confirmed; otherwise use the approved post-purchase/page surface.

## Non-functional baseline

Use HTTPS, server-side secrets, least-privileged operator access, verified Shopify events, decimal arithmetic, input limits and audit trails for important writes. UI must expose empty/loading/error states, keyboard-accessible controls and mobile-readable badge/methodology screens. Baseline workload is one store and the approved factor set, not a multi-tenant carbon platform. Availability, response-time and recovery SLAs are not sold at this price.

## Decisions required before build

See `PILOT_SPEC.md` §3. CT-01 through CT-05 are unresolved build/acceptance blockers; CT-06 is a commercial gate.

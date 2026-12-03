# Pilot specification — CarbonTrack

Status: **Proposed for client confirmation**. Price: **₹30,500**. Buyer: Eco D2C Brand. This file supplies the BRD, FRD-level behavior and open-decision register. `PRD.md` remains the feature source; `SCOPE.md` remains the commercial boundary.

## 1. Business requirements (BRD)

### Business need, payer and current workflow

Eco brands want to show an order-level footprint without paying for a certified carbon-accounting engagement. The buyer is the founder/sustainability owner at one Eco D2C brand; the buyer pays the studio **₹30,500** and pays Shopify/hosting fees directly. Today the brand either makes unsupported claims or manually estimates from order weight/distance in spreadsheets. The job is to import agreed Shopify order fields, apply a client-approved factor version and show a clearly labelled estimate with methodology. The buyer can show its own customers an order estimate and the assumptions behind it. Success means F1–F4 pass on approved synthetic orders, missing inputs are handled honestly, and no certified/offset claim appears.

Current cost baseline to confirm before M1: orders per month, manual estimation/reporting minutes, current spreadsheet/consulting spend and Shopify/API usage. No numeric time, emissions-reduction or compliance saving is claimed.

### Constraints and assumptions

One store, one operator, one approved factor set/version, one badge/methodology page and one production environment. No certified carbon accounting, offsets marketplace, universal checkout injection or audited emissions. The client supplies Shopify fields/scopes, factor source/version/formula/units/rounding, missing weight/distance behavior and badge placement. Checkout-extension eligibility must be confirmed; otherwise the estimate is shown on the approved post-purchase/page surface.

## 2. FRD-level behavior

### Roles and permissions

- **Operator:** connects Shopify, approves factors, reviews estimates and publishes methodology/badge.
- **Worker/service:** imports orders, validates inputs and computes estimates; cannot approve factors or publish claims.
- **Public badge viewer:** sees only published estimate/methodology/limitations; no order or configuration access.
- **Anonymous/public:** no admin or order access.

### F1 — Import agreed Shopify order fields

- **Actor:** worker imports; operator configures.
- **Input:** approved Shopify order ID, line/weight/distance fields, shop/scopes and webhook/read cursor.
- **Output:** `Order` in `imported` state with source ID and raw-field snapshot.
- **Validation:** HMAC/shop/scope, approved fields only, idempotent source order ID and payload limits.
- **Empty state:** no orders shows an empty import list and connection instructions.
- **Error state:** denied scope, invalid signature or malformed order is rejected/retried with sanitized evidence and no estimate.
- **Permission failure:** unsigned/cross-store events and non-operator configuration are denied.

### F2 — Apply client-approved factor version

- **Actor:** operator approves; worker applies.
- **Input:** factor source, version, units, values, formula and rounding rule; imported order inputs.
- **Output:** `Estimate` in `inputs_validated`/`estimated` with factor version and assumptions.
- **Validation:** only the approved factor version is used; units/formula/rounding match; missing weight/distance follows the approved fallback or blocks the estimate.
- **Empty state:** no approved factors means no estimate and a configuration blocker.
- **Error state:** invalid/missing inputs or factor mismatch leaves the order unestimated with a visible reason; no zero/default value is invented.
- **Permission failure:** worker cannot approve/change factors; public cannot access factor configuration.

### F3 — Display labelled estimated footprint

- **Actor:** worker computes; operator reviews; public views after publish.
- **Input:** validated order inputs, factor version and approved label/rounding.
- **Output:** estimated kgCO2e with “estimate” label, factor version and assumptions.
- **Validation:** calculation uses approved decimal arithmetic/rounding and the exact factor version; no certification/offset wording.
- **Empty state:** no estimate shows no badge/value rather than a fabricated number.
- **Error state:** calculation failure leaves the order retryable and no public value.
- **Permission failure:** public cannot edit/publish; cross-store estimates are denied.

### F4 — Publish methodology and optional badge

- **Actor:** operator publishes; public badge viewer reads.
- **Input:** approved methodology, limitations, factor source/version, badge placement and visibility.
- **Output:** published methodology/limitations and optional badge linked to the estimate.
- **Validation:** methodology and limitations are present; badge is optional and uses only published fields; placement is approved.
- **Empty state:** no published methodology means the badge cannot be shown.
- **Error state:** publish failure leaves the prior published version unchanged and shows retryable evidence.
- **Permission failure:** worker/public cannot publish; cross-store badge configuration is denied.

### State and action rules

`imported → inputs_validated → estimated → reviewed → displayed`

- Valid import: creates `imported`; duplicate source order IDs return the existing order.
- Inputs/factors valid: `imported → inputs_validated`; missing/invalid inputs remain `imported` with a visible reason.
- Successful calculation: `inputs_validated → estimated`; operator review: `estimated → reviewed`.
- Publish methodology/badge: `reviewed → displayed`; unpublish/retire removes public display without deleting evidence.
- Factor/input changes after estimation create a new estimate version and require re-review; old displayed versions remain auditable.

## 3. Open decisions

| ID | Decision | Owner | Status | Due gate / build impact |
|---|---|---|---|---|
| CT-01 | Shopify fields, scopes, webhook/read method and checkout/page placement | Client owner + provider | **Open — blocker** | M1; blocks F1/F4 |
| CT-02 | Factor source, version, formula, units, rounding and approval owner | Client sustainability owner | **Open — blocker** | M1; blocks F2/F3 |
| CT-03 | Missing weight/distance behavior and fallback/blocking rule | Client sustainability owner | **Open — blocker** | M1; blocks F2/F3 |
| CT-04 | Badge placement, methodology/limitations wording and optional visibility | Client owner | **Open — blocker** | M2; blocks F4 |
| CT-05 | Representative synthetic orders, acceptance signatory and retention | Client owner | **Open — blocker** | M2/M3; blocks acceptance |
| CT-06 | Tax treatment, revisions, warranty/support/cancellation/IP | Studio lead + Client owner | **Open — commercial gate** | Blocks quote/contract |

Unresolved provider, factor, missing-input, badge and acceptance-owner items must be closed before a development prompt is treated as build-ready.

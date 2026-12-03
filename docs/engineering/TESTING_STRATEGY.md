# Testing and acceptance — CarbonTrack

Status: **cases defined; execution not yet recorded**. Use approved synthetic Shopify orders and factor fixtures. Every case needs fixture, environment, result, timestamp, reviewer and sanitized evidence.

## Feature acceptance cases

| ID | Feature | Pass case | Fail case |
|---|---|---|---|
| CT-F1-P / CT-F1-F | Shopify import | **Pass:** an approved order with agreed fields imports once with source ID and raw-field snapshot. | **Fail:** invalid HMAC/shop/scope, malformed order or duplicate event is rejected/deduplicated with no estimate; unsigned/cross-store/non-operator config is denied. |
| CT-F2-P / CT-F2-F | Approved factors | **Pass:** the approved factor version/formula/units/rounding produces the expected validated inputs and estimate. | **Fail:** unapproved factor, unit mismatch or missing weight/distance follows the approved block/fallback and never invents zero; worker cannot approve factors. |
| CT-F3-P / CT-F3-F | Labelled estimate | **Pass:** the estimate shows kgCO2e, “estimate” label, factor version and assumptions with approved rounding. | **Fail:** calculation failure or missing inputs shows no public value; no certified/offset wording appears; public cannot edit/publish. |
| CT-F4-P / CT-F4-F | Methodology/badge | **Pass:** approved methodology/limitations publish with the optional badge and only published fields are public. | **Fail:** missing methodology blocks the badge; publish failure preserves the prior version; worker/public cannot publish; cross-store config is denied. |

## State and calculation checks

- Verify every transition in `PILOT_SPEC.md` §"State and action rules", including missing inputs, re-estimation and unpublish.
- Test factor version changes, decimal rounding, missing weight/distance, zero/negative values if allowed and a known hand-calculated fixture.
- Replay the same Shopify order/event and confirm one order/estimate version; a factor/input change requires re-review before display.

## Security and operational checks

- Public sees only published estimate/methodology/limitations; raw orders, factors and configuration are inaccessible; worker cannot approve/publish.
- Shopify tokens and buyer PII are absent from logs/public pages; retention and field minimization are verified.
- Staging smoke, backup restore and one representative order/factor/estimate/badge verification are recorded before M3.

## Release gate / evidence register

No unresolved critical/high security, misleading-claim or data-loss defect is accepted. The client approves F1–F4, factor/methodology/placement and exclusions. All current results are **NOT RUN**.

| Evidence item | Required record |
|---|---|
| Test execution | Test ID, fixture ID, environment, result, timestamp and reviewer |
| Calculation evidence | Order inputs, factor version/formula/units/rounding and expected vs actual estimate |
| Publish evidence | Methodology/limitations version, badge visibility and sanitized public result |
| Handover | Accepted limitations, retention owner and client signatory |

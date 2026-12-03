# Integration contract — Shopify (CarbonTrack)

Status: **proposed; sandbox/live access not yet confirmed**. Owner: Client store owner + Studio lead. Close CT-01 before build.

| Item | Contract |
|---|---|
| Provider / direction | Shopify Admin API and/or approved webhook; inbound order data to CarbonTrack. No outbound order writes. |
| Sandbox vs live | Development store and synthetic orders first; live only after client approval. Checkout extension is not assumed; if ineligible, use the approved post-purchase/page surface. |
| Credentials / scopes | Minimal read scopes for the agreed order/line/weight/distance fields; token stored server-side as a secret reference and rotated at handover. |
| Webhook/callback | If used, verify HMAC over the raw payload, validate shop/topic, reject stale/replayed events and persist before acknowledging. If read/poll is approved, use the agreed cursor and the same idempotency key. |
| Idempotency | Unique shop + source order ID; replay returns the existing order and cannot create a second estimate. |
| Failure / timeout | Denied scope, invalid signature, malformed payload, timeout and rate limit leave a visible retryable import with sanitized error; no estimate is produced. |
| Retry | Bounded exponential backoff for transient failures; permanent failures stop for operator review. Manual retry reuses the source order ID. |
| Data limits | Only approved fields are stored; buyer PII is minimized and retention follows CT-05. No order data is exposed on the public badge/methodology page. |

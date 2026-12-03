# ADR-004 — Verified Shopify import with idempotent processing

- **Status:** Accepted
- **Context:** Shopify events can repeat and provider calls can fail. The estimate must not duplicate or be published from an unverified order.
- **Decision:** Use the approved Shopify webhook/read method with HMAC verification over the raw payload where webhooks are used, persist the source event/order ID before acknowledging, and process imports/calculations through a bounded PostgreSQL-backed job/attempt record. Use the source order ID as the idempotency key. Keep calculation synchronous after validated import; publishing is an explicit operator action.
- **Consequences:** Provider outages leave visible retryable imports and no false estimate. The operator reviews permanent failures. Checkout-extension or additional provider work requires new scope and provider review.

# ADR-003 — Operator and public badge-viewer authorization

- **Status:** Accepted
- **Context:** The operator controls Shopify, factors and publishing; the public may only see published methodology/badge content. There is no customer account.
- **Decision:** Use one maintained operator authentication mechanism with secure sessions and store-scoped authorization. Worker may import/calculate but cannot approve factors or publish. Public routes expose only published estimate/methodology/limitations fields and never raw orders or configuration.
- **Consequences:** No public admin or customer account is built. The client must own operator offboarding and Shopify token rotation. Multi-user or multi-store access needs a new ADR and price.

# ADR-001 — Next.js full-stack application

- **Status:** Accepted
- **Context:** CarbonTrack needs an operator configuration/review surface and a small public methodology/badge page for one store. It does not need a separate backend or a checkout extension unless eligibility is approved.
- **Decision:** Use one maintained Next.js full-stack application with server-side domain modules for Shopify import, factor approval, estimation and publishing. Keep the public badge/methodology read-only.
- **Consequences:** One deployment fits ₹30,500. The client must approve hosting and the display surface. A checkout extension or multi-store service requires a new ADR and scope/price review.

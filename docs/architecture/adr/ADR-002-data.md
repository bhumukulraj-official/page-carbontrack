# ADR-002 — PostgreSQL with versioned factors and estimates

- **Status:** Accepted
- **Context:** Estimates must be reproducible from the exact order inputs and factor version, and published claims must not change silently.
- **Decision:** Use PostgreSQL for `Order`, `FactorSet`, `FactorVersion`, `Estimate`, `Methodology`, `ProviderEvent` and `AuditEntry`. Store source order IDs uniquely, factors with units/formula/rounding and estimates with input snapshot, factor version, assumptions and calculation version. Use decimal arithmetic and the approved rounding rule.
- **Consequences:** Re-estimation creates a new version and requires re-review. The client must approve retention and factor ownership. Exact indexes/constraints are set after CT-01 to CT-03 close.

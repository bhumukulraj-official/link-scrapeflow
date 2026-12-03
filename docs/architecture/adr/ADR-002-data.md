# ADR-002 — PostgreSQL for targets, captures, prices and alerts

- **Status:** Accepted
- **Context:** Captures must be reproducible from target/selector versions, failed captures must not create prices, and alerts must not duplicate.
- **Decision:** Use PostgreSQL for `Target`, `AccessEvidence`, `Capture`, `PricePoint`, `ThresholdRule`, `ThresholdEvaluation`, `Notification`, `ProviderEvent` and `AuditEntry`. Store selector/schedule/parser/rule versions with captures/evaluations. Enforce the 20-target limit, unique target + schedule version capture, unique notification idempotency keys and unique provider event IDs.
- **Consequences:** Price history and alert evidence is auditable. The client must approve retention and maintenance ownership. Exact constraints/indexes are set after SF-01 to SF-06 close.

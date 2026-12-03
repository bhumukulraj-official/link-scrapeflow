# ADR-005 — Versioned threshold evaluation and idempotent notification

- **Status:** Accepted
- **Context:** Price parses and thresholds can change, and notification providers can time out or repeat callbacks.
- **Decision:** Evaluate thresholds only on successful captures using the approved comparison/currency/rounding and rule version. Persist the evaluation and an idempotency key before sending one notification per target/rule/trigger under SF-06. Verify delivery callbacks where available and store provider reference/status/sanitized error. Retry reuses the same key; provider status never changes price history.
- **Consequences:** Alerts are explainable and duplicate sends are prevented. The client must close threshold/destination/consent rules. Multiple channels, digests or automated repricing require new scope and review.

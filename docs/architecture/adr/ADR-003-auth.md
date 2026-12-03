# ADR-003 — Single-operator authorization

- **Status:** Accepted
- **Context:** The pilot has one operator and no public target submission, recipient portal or multi-tenant scraping service.
- **Decision:** Use one maintained operator authentication mechanism with secure sessions and operator-scoped authorization. Worker may fetch approved targets/evaluate/send but cannot add targets, approve access or change selectors/thresholds/destinations. Every target, capture, price and notification query checks operator ownership; anonymous access is denied.
- **Consequences:** No public scraping or cross-operator access is built. The client must own offboarding and target permissions. Multi-user or customer-facing targets need a new ADR and price.

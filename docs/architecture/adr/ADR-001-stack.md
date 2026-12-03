# ADR-001 — Next.js full-stack application with bounded capture worker

- **Status:** Accepted
- **Context:** ScrapeFlow needs one operator UI and a daily worker for up to 20 explicitly permitted public URLs. Unauthorized scraping, browser automation and bypass techniques are excluded.
- **Decision:** Use one maintained Next.js full-stack application with server-side domain modules and a bounded HTTP capture worker. Use a maintained HTML parser/selector engine, not a headless browser by default. Schedule one daily run per approved target and keep notification sending in the same worker boundary.
- **Consequences:** One deployment fits ₹29,000 and target behavior is constrained. The client must provide permission evidence and maintain selectors. Authenticated/JS-heavy targets, higher frequency or browser automation require new scope, security review and price.

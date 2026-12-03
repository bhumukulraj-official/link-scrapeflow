# ADR-004 — Allowlisted bounded HTTP capture with no bypass

- **Status:** Accepted
- **Context:** Outbound URL fetching creates SSRF, terms and reliability risks. Targets may change, block requests or present CAPTCHAs.
- **Decision:** Fetch only operator-approved HTTPS public URLs with DNS/IP validation, private-network blocking, redirect revalidation, host allowlisting, response size/time/content limits and a truthful approved user agent if required. Do not execute page JavaScript, solve CAPTCHAs, use proxies or bypass logins/controls. Parse with the approved selector/price rule; failures create no price point. Keep per-site permission/terms/robots evidence with the target.
- **Consequences:** Capture is bounded and auditable but some targets may be unsupported and must be disabled/re-scoped. The client owns permission and selector maintenance. Browser automation or authenticated targets require new scope and security/legal review.

# Integration contract — Notification provider and target-site access (ScrapeFlow)

Status: **proposed; provider, destination and per-site permission not yet confirmed**. Owner: Client operator + Studio lead. Close SF-01/SF-06 before build.

| Item | Contract |
|---|---|
| Provider / direction | One approved WhatsApp/SMS/email/Telegram provider for outbound threshold alerts; inbound delivery status where supported. Target sites are separate outbound HTTP reads only. |
| Sandbox vs live | Notification test mode and approved target fixtures first; live only after client approval and per-site permission evidence. |
| Credentials / scopes | Server-side notification secret reference with minimum send/status scopes; rotate at handover. Target credentials are not used. |
| Webhook/callback | Verify notification delivery webhook signature where supported, validate provider reference and persist before acknowledging. |
| Idempotency | Unique target + threshold rule + trigger + template version key; retry/callback cannot send a duplicate alert. |
| Failure / timeout | Invalid destination, denied template, timeout or rate limit leaves `failed` with sanitized retry state and no false success. |
| Retry | Bounded backoff for transient failures; permanent failures stop for operator review. Manual retry reuses the same key. |
| Target access | Only approved public HTTPS URLs; DNS/private-network checks, redirect revalidation, size/time/content limits, permission/terms/robots evidence. No login/CAPTCHA/JS/proxy bypass. |
| Data limits | Store matched text/price/currency/timestamp and sanitized errors; no full page bodies or personal data unless explicitly approved. |

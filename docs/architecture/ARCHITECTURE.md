# Architecture — ScrapeFlow

Status: proposed minimal design for the ₹29,000 bounded pilot. No source code, migrations or runtime behavior is claimed to exist. Decision records are in `adr/`.

## Deployment shape and modules

**One Next.js full-stack application with a bounded HTTP capture/notification worker.** Modules: operator identity/target permission evidence → URL/selector allowlist → daily schedule → bounded fetch/parse → price history/threshold evaluation → one notification → audit/maintenance. Every mutation passes server-side validation and operator-scope authorization. No headless browser, login/CAPTCHA/proxy bypass, arbitrary JavaScript or repricing module exists.

Data flow: approved target/selector → scheduled bounded HTTP capture → matched text/parsed price or visible failure → price point/history → versioned threshold evaluation → idempotent notification. Captures and notifications are queued/retryable; configuration is synchronous. Failed captures create no price and provider failures leave retryable state.

## Conceptual data model and access

- `Target(id,businessId,url,host,selector,status,accessEvidenceId,selectorVersion)` — Operator read/write/approve/disable; Worker read approved.
- `AccessEvidence(id,targetId,permissionSource,termsCheckedAt,robotsNote,approvedBy)` — Operator read/write; Worker read.
- `Capture(id,targetId,scheduleVersion,selectorVersion,status,matchedText,parsedPriceMinor,currency,sanitizedError,capturedAt)` — Operator read; Worker create. Unique target + schedule version.
- `PricePoint(id,targetId,captureId,priceMinor,currency,capturedAt)` — Operator read; Worker create from successful capture only. Unique capture.
- `ThresholdRule(id,businessId,targetId,version,comparison,value,currency,resetRule,status)` — Operator read/write; Worker read.
- `ThresholdEvaluation(id,pricePointId,ruleVersion,triggered,reason,createdAt)` — Operator read; Worker create.
- `Notification(id,evaluationId,channel,templateVersion,idempotencyKey,providerReference,status,sanitizedError,nextAttemptAt)` — Operator read/retry; Worker create/update. Unique idempotency key.
- `ProviderEvent(id,businessId,providerEventId,payloadHash,processedAt)` — Worker create; unique provider event ID.
- `AuditEntry(actor,action,resource,timestamp,outcome)` — Operator read; service append. Redact destination/provider secrets.

All entities carry stable IDs, business scope and created/updated timestamps. The 20-active-target limit is enforced. Captures/prices/evaluations retain target/selector/schedule/rule versions. Exact constraints/retention are implemented after SF-01 to SF-07 close.

## State flow and invariants

Target: `draft → approved → disabled`; capture: `scheduled → running → succeeded_or_failed`; alert: `evaluated → queued → sent_or_failed`

- Target approval requires permission evidence and a valid public URL/selector: `draft → approved`; disable stops future captures but preserves history.
- Schedule creates `scheduled`; worker claims `running`; success creates one price point and `succeeded`, failure creates `failed` with no price point.
- Threshold evaluation runs only on a successful new price point. A trigger creates one queued notification under SF-06; no trigger creates no notification.
- Provider status updates notification only. Retry reuses the same idempotency key and cannot duplicate alerts.
- Selector/target/threshold edits create versions and apply to future captures; old captures/alerts retain their versions.
- Broken selectors and provider failures remain visible for the maintenance owner; no bypass or fabricated value is allowed.

Reject invalid transitions and stale versions. A failed capture/notification leaves the prior state unchanged and visible for retry.

## Security and privacy model

- Single-operator scope. Every target, capture, price and notification query checks operator ownership; anonymous access is denied.
- Use one maintained operator auth mechanism with secure sessions. Worker may fetch approved targets/evaluate/send but cannot add targets, approve access or change selectors/thresholds/destinations.
- Allow only approved public HTTPS URLs. Validate DNS/IP, block private networks, revalidate redirects, limit size/time/content and use an approved truthful user agent if required. Do not execute JavaScript, solve CAPTCHAs, use proxies or bypass logins.
- Parameterize database access and escape rendered matched text. Record audit for target approval, capture, threshold, notification and denied attempts.
- Use approved fixtures/notification test mode until production approval. Agree retention/backup and per-site permission before live capture.

## Product-specific safety / design decisions

- Only up to 20 explicitly permitted public URLs are captured; permission/terms/robots evidence is retained.
- No unauthorized scraping, login/CAPTCHA bypass, rotating proxies or arbitrary JavaScript execution.
- Failed/ambiguous captures create no price point and never fabricate a value.
- Thresholds and notifications are versioned/idempotent; broken selectors have a named maintenance owner.

These decisions are recorded with Status, Context, Decision and Consequences in `adr/`.

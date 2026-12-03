# Deployment, integrations and operations — ScrapeFlow

Status: **proposed runbook, not a record of an existing deployment**. No source repository, host, notification provider, database or production URL exists yet. Runtime: one Next.js full-stack application with a bounded HTTP capture/notification worker and PostgreSQL. Exact commands and variable names below are proposed and must be pinned to the implementation at M1.

## Client-owned prerequisites

- One Node.js-supported host/managed Next.js environment with HTTPS and controlled outbound HTTP, one PostgreSQL database and private notification/export storage if used.
- Per-site permission/terms/robots evidence and the allowed URL list (SF-01). One approved notification provider/channel/template/destination (SF-06).
- Client operator supplies selectors/expected page structure/broken-selector maintenance owner (SF-02), daily schedule/time zone/manual capture/concurrency/timeout limits (SF-03), price/currency parsing/locale/rounding/cross-currency rule (SF-04), threshold comparison/baseline/rule version/trigger reset (SF-05), notification consent/deduplication (SF-06), representative permitted targets/fixtures, acceptance signatory and retention.
- The client pays notification-provider, hosting and message fees directly. No headless browser, login/CAPTCHA/proxy bypass, arbitrary JavaScript or repricing account is required.

## Provider-specific readiness

Close SF-01 to SF-06 before activation. Verify `../architecture/INTEGRATION_CONTRACT.md` for target-site permission and notification provider in test mode: allowed URL/selector, bounded fetch, threshold evaluation, notification delivery and duplicate handling. A fetch/parse/provider failure must leave a visible retry/maintenance state, not a fabricated price or notification.

## Environment separation

Use separate synthetic development, staging and production operators, databases, targets and notification destinations. Proposed configuration names (final names are implementation-defined and must appear in a redacted `.env.example`):

- `APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET` — application origin, PostgreSQL and operator session.
- `TARGET_URL_ALLOWLIST`, `TARGET_PERMISSION_EVIDENCE`, `TARGET_SELECTORS_JSON`, `SELECTOR_MAINTENANCE_OWNER` — approved targets and extraction.
- `CAPTURE_SCHEDULE_CRON`, `CAPTURE_TIME_ZONE`, `CAPTURE_CONCURRENCY`, `CAPTURE_TIMEOUT_SECONDS`, `CAPTURE_MAX_URLS=20` — bounded daily capture.
- `PRICE_PARSING_LOCALE`, `PRICE_CURRENCY_RULE`, `PRICE_ROUNDING_MODE`, `CROSS_CURRENCY_POLICY` — price normalization.
- `THRESHOLD_RULE_VERSION`, `THRESHOLD_BASELINE`, `THRESHOLD_COMPARISON`, `TRIGGER_RESET_RULE` — alert behavior.
- `NOTIFICATION_PROVIDER`, `NOTIFICATION_API_BASE_URL`, `NOTIFICATION_API_KEY`, `NOTIFICATION_CHANNEL`, `NOTIFICATION_TEMPLATE_ID`, `NOTIFICATION_DESTINATION`, `NOTIFICATION_WEBHOOK_SECRET`, `NOTIFICATION_MAX_ATTEMPTS` — approved notification path.
- `PRICE_HISTORY_RETENTION_DAYS`, `BACKUP_RETENTION_DAYS`, `LOG_LEVEL` — retention, recovery baseline and sanitized logging.

Never commit target credentials/cookies, price payloads with restricted terms, notification keys or session secrets. Use permitted synthetic/fixture targets until production permission/retention is approved.

## Proposed commands and deployment sequence

1. Pin Node.js and dependencies in the lockfile. Install with `npm ci`, run checks with `npm test` and build with `npm run build`.
2. Provision PostgreSQL and private notification/export storage if used. Back up before migration, then apply the controlled migration (proposed `npx prisma migrate deploy`). Restrict network, database and storage access.
3. Deploy staging with `npm run start` behind HTTPS and start the proposed capture/notification worker with `npm run worker`. Configure the notification test webhook with signature verification where supported. Run F1–F4 smoke and failure cases: disallowed URL, broken selector, timeout/invalid price, cross-currency ambiguity and duplicate/failed notification.
4. Verify up to 20 permitted URLs, daily schedule/time zone, bounded fetch/parse, hand-checked price history/threshold and one notification with provider status. Replay capture/notification and confirm no duplicate alert; confirm no login/CAPTCHA/proxy bypass or arbitrary JavaScript occurs.
5. Deploy production only after client approval. Record version, migration, target/selector/threshold/template versions and smoke result. Keep the previous release for rollback; schema rollback may require a forward fix or restore.

## Backups, retention and recovery ownership

The client operator/technical contact owns database backups, notification account recovery and target/price/notification retention. Proposed baseline until SF-07 closes: daily encrypted PostgreSQL backups with seven daily copies, stored separately from production credentials. Restore at least one isolated sample before M3 and after material schema changes. Target/permission/price/threshold/notification retention and deletion require written agreement. Recovery point/time and acceptable data loss are not sold as an SLA.

## Monitoring and cost control

Observe fetch/HTTP failures, broken selectors, parse/currency errors, threshold evaluations, notification failures/old jobs, database health and backup age. Alert through one client-approved channel without restricted page payloads or secrets. Track notification/hosting usage against the approved cap and pause capture/sends on repeated permanent failure, permission loss or budget exhaustion.

## Minimal incident runbook

- **Target permission/terms change:** stop capture for affected URLs, preserve permission evidence, obtain operator review and resume only after approval; never bypass blocks/CAPTCHA.
- **Broken selector/incorrect price:** pause affected threshold alerts, preserve page/selector/parse evidence, obtain operator correction and identify affected history before resuming.
- **Notification outage/expired credential:** pause sends, preserve queued alerts, rotate/re-authorize and replay idempotently; verify no duplicate notification.
- **Data exposure/bad deploy:** revoke affected access/keys, stop writes, compare version/migration and roll back only if schema-compatible; otherwise forward-fix or restore with approval.

Support contact, production URL, actual commands, health path, observability destination and recovery test results are required at handover and currently **not supplied**.

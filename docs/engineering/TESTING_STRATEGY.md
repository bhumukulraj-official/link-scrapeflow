# Testing and acceptance — ScrapeFlow

Status: **cases defined; execution not yet recorded**. Use approved target fixtures/permission evidence and notification test mode. Every case needs fixture, environment, provider mode, result, timestamp, reviewer and sanitized evidence.

## Feature acceptance cases

| ID | Feature | Pass case | Fail case |
|---|---|---|---|
| SF-F1-P / SF-F1-F | Permitted targets/selectors | **Pass:** the operator registers a valid permitted HTTPS URL/selector with access evidence; the 20-target limit holds. | **Fail:** disallowed/private URL, missing permission, invalid selector or the 21st active target leaves the target disabled; worker/anonymous cannot add/approve; cross-operator access is denied. |
| SF-F2-P / SF-F2-F | Daily capture | **Pass:** a scheduled capture stores matched text, parsed price/currency, selector/schedule version and timestamp. | **Fail:** HTTP denial, timeout, no selector match, ambiguous/failed parse creates `failed` and no price point; no JS/CAPTCHA/login/proxy bypass occurs; worker cannot change selectors; cross-operator access is denied. |
| SF-F3-P / SF-F3-F | Price history/threshold | **Pass:** successful captures form history and the approved threshold rule produces the expected trigger/reason/version. | **Fail:** failed captures create no price; currency mismatch/invalid rule leaves evaluation uncomputed; worker/anonymous cannot change thresholds; cross-operator history is denied. |
| SF-F4-P / SF-F4-F | Threshold notification | **Pass:** a trigger sends one approved notification with provider reference/status. | **Fail:** provider denial/timeout leaves failed/retryable state and no false success; duplicate evaluation/retry creates no second alert; worker cannot change destination; anonymous/cross-operator access is denied. |

## Fetch-safety, parsing and idempotency checks

- Verify every transition in `PILOT_SPEC.md` §"State and action rules", including disable, broken selector, no-trigger and provider failure.
- Test private IPs, DNS rebinding, redirects to blocked targets, credentials in URLs, oversized/slow responses and unsupported content.
- Test price locale/currency/rounding, missing/ambiguous prices, threshold boundary/reset and same-currency rules.
- Replay scheduled captures, threshold evaluations and provider callbacks; confirm one price point per schedule and one alert per trigger.

## Security and operational checks

- Anonymous/cross-operator users cannot read targets, captures, prices or notifications; worker cannot add/approve targets or change rules.
- Permission evidence, selector versions and sanitized errors are retained; full page bodies/personal data are not stored unless approved.
- Staging smoke, backup restore and one representative target/capture/price/threshold/notification verification are recorded before M3.

## Release gate / evidence register

No unresolved critical/high security, SSRF, unauthorized-target, price-integrity or duplicate-alert defect is accepted. The operator approves F1–F4, target permissions/selectors/parsing/thresholds/notification rules and exclusions. All current results are **NOT RUN**.

| Evidence item | Required record |
|---|---|
| Test execution | Test ID, fixture ID, environment, provider mode, result, timestamp and reviewer |
| Capture/price evidence | Target/selector/schedule version, matched text, parsed price and failure evidence |
| Threshold/notification evidence | Rule/version, comparison, idempotency key and provider status |
| Handover | Accepted limitations, maintenance/retention owner and client signatory |

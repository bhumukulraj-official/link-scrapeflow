# Pilot specification — ScrapeFlow

Status: **Proposed for client confirmation**. Price: **₹29,000**. Buyer: small e-commerce operator. This file supplies the BRD, FRD-level behavior and open-decision register. `PRD.md` remains the feature source; `SCOPE.md` remains the commercial boundary.

## 1. Business requirements (BRD)

### Business need, payer and current workflow

Small sellers manually check competitor prices and notice undercutting late. The buyer is one e-commerce operator; the buyer pays the studio **₹29,000** and pays notification-provider, hosting and message fees directly. Today the operator opens up to 20 approved pages, reads prices into a spreadsheet and compares them manually. The job is to capture approved selectors daily from up to 20 permitted URLs, keep price history/thresholds and send one threshold notification. The buyer can show a dated price history and an alert trail for explicitly permitted targets. Success means F1–F4 pass, target access rules are documented, parsing/thresholds are deterministic and broken selectors/notifications fail visibly without bypass or fabricated prices.

Current cost baseline to confirm before M1: approved URLs/check frequency, manual price-check and spreadsheet minutes, current monitoring/tool spend and notification volume. No numeric price-response, margin or time-saving improvement is claimed.

### Constraints and assumptions

One operator, up to 20 explicitly permitted public URLs, one selector per target, one daily schedule/time zone, one threshold rule set and one notification channel/template. No unauthorized scraping, login/CAPTCHA bypass, rotating proxies, arbitrary JavaScript execution or guaranteed competitor coverage. The client supplies per-site permission/terms/robots evidence, selectors, schedule, price/currency parsing, threshold comparison, notification provider and broken-selector maintenance owner.

## 2. FRD-level behavior

### Roles and permissions

- **Operator:** the only human role. Registers permitted targets/selectors, approves access evidence, runs/reviews captures, configures thresholds and notification destination.
- **Worker/service:** fetches allowlisted public URLs with bounded HTTP, parses prices, evaluates thresholds and sends approved notifications; cannot add targets, bypass controls or change selectors/thresholds.
- **Notification recipient:** receives the approved alert only; no app access.
- **Anonymous/public:** no access to targets, captures, prices, thresholds or notifications.

### F1 — Register up to 20 permitted URLs and selectors

- **Actor:** Operator.
- **Input:** target URL, permission/terms/robots evidence, CSS selector, label and optional expected currency.
- **Output:** `Target` in `approved`/`disabled` with access evidence and selector version.
- **Validation:** maximum 20 active targets, HTTPS public host, no credentials/private-network/redirects to blocked targets, selector syntax and permission evidence.
- **Empty state:** no targets shows an empty list and an add-target action.
- **Error state:** disallowed URL/permission/selector leaves the target disabled and shows a retryable error.
- **Permission failure:** worker/anonymous cannot add/approve targets or read another operator's targets.

### F2 — Capture daily selector price

- **Actor:** Worker on schedule; operator may run a manual capture under SF-03.
- **Input:** approved target/selector version, schedule/time zone and bounded HTTP response.
- **Output:** `Capture` in `succeeded` or `failed` with raw matched text, parsed price/currency, timestamp and sanitized error.
- **Validation:** content type/size/timeout, selector match, price/currency parser and one capture per target/schedule version; no JavaScript/CAPTCHA/login bypass.
- **Empty state:** no captures shows a true empty history and the next scheduled run.
- **Error state:** HTTP denial, timeout, no selector match, ambiguous price or parse failure leaves `failed` with evidence and no price point.
- **Permission failure:** worker cannot change target/selector; anonymous/cross-operator capture access is denied.

### F3 — Keep price history and thresholds

- **Actor:** Worker computes; operator configures/reviews.
- **Input:** successful captures, threshold rule (absolute/percentage/comparison), currency and optional baseline.
- **Output:** `PricePoint` history and `ThresholdEvaluation` with triggered/not-triggered reason and rule version.
- **Validation:** only successful captures, same-currency comparison or approved conversion rule (no live FX unless scoped), deterministic comparison and rounding.
- **Empty state:** no successful captures shows a true empty history and no threshold result.
- **Error state:** currency mismatch/invalid rule leaves the evaluation uncomputed and shows a retryable configuration error.
- **Permission failure:** worker/anonymous cannot change thresholds or read another operator's history.

### F4 — Send one threshold notification

- **Actor:** Worker sends after a trigger; operator may retry under SF-06.
- **Input:** triggered evaluation, approved channel/template/destination, consent/opt-out and idempotency key.
- **Output:** `Notification` in `queued`, `sent`, `delivered`, `failed` or `opted_out` with provider reference.
- **Validation:** one notification per target/rule/trigger under SF-06, valid destination/template and approved message fields.
- **Empty state:** no trigger/eligible destination means no send and no fabricated notification.
- **Error state:** provider timeout/denial leaves `failed` with sanitized retry state and no false success.
- **Permission failure:** worker cannot change threshold/destination; anonymous/cross-operator notification access is denied.

### State and action rules

Target: `draft → approved → disabled`; capture: `scheduled → running → succeeded_or_failed`; alert: `evaluated → queued → sent_or_failed`

- Target approval requires permission evidence and a valid public URL/selector: `draft → approved`; disable stops future captures but preserves history.
- Schedule creates `scheduled`; worker claims `running`; success creates one price point and `succeeded`, failure creates `failed` with no price point.
- Threshold evaluation runs only on a successful new price point. A trigger creates one queued notification under SF-06; no trigger creates no notification.
- Provider status updates notification only. Retry reuses the same idempotency key and cannot duplicate alerts.
- Selector/target/threshold edits create versions and apply to future captures; old captures/alerts retain their versions.
- Broken selectors and provider failures remain visible for the maintenance owner; no bypass or fabricated value is allowed.

## 3. Open decisions

| ID | Decision | Owner | Status | Due gate / build impact |
|---|---|---|---|---|
| SF-01 | Per-site permission/terms/robots evidence and allowed URL list | Client operator | **Open — blocker** | M1; blocks F1/F2 |
| SF-02 | Selectors, expected page structure and broken-selector maintenance owner | Client operator | **Open — blocker** | M1; blocks F2 |
| SF-03 | Daily schedule, time zone, manual capture and concurrency/timeout limits | Client operator + Studio lead | **Open — blocker** | M1; blocks F2 |
| SF-04 | Price/currency parsing, locale, rounding and cross-currency rule | Client operator | **Open — blocker** | M1; blocks F3 |
| SF-05 | Threshold comparison/baseline/rule version and trigger reset behavior | Client operator | **Open — blocker** | M2; blocks F3/F4 |
| SF-06 | Notification provider/channel/template/destination, consent and deduplication | Client operator + provider | **Open — blocker** | M1; blocks F4 |
| SF-07 | Representative permitted targets/fixtures, acceptance signatory and retention | Client owner | **Open — blocker** | M2/M3; blocks acceptance |
| SF-08 | Tax treatment, revisions, warranty/support/cancellation/IP | Studio lead + Client owner | **Open — commercial gate** | Blocks quote/contract |

Unresolved target permission, selectors, schedule, parsing, thresholds, notification and acceptance-owner items must be closed before a development prompt is treated as build-ready.

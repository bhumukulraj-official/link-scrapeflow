# Product requirements — ScrapeFlow

Status: proposed for client confirmation. Budget envelope: ₹29,000. BRD, per-feature behavior and open decisions: `PILOT_SPEC.md`.

## Business need and payer

Small sellers manually check competitor prices and notice undercutting late. The buyer is one e-commerce operator; the buyer pays the studio **₹29,000** and pays notification-provider, hosting and message fees directly. Today the operator opens up to 20 approved pages, reads prices into a spreadsheet and compares them manually. The job is to capture approved selectors daily from up to 20 permitted URLs, keep price history/thresholds and send one threshold notification. The buyer can show a dated price history and an alert trail for explicitly permitted targets.

## Users and intended result

- **Operator:** the only human role. Registers permitted targets/selectors, approves access evidence, reviews captures, configures thresholds and notification destination.
- **Worker/service:** fetches allowlisted public URLs with bounded HTTP, parses prices, evaluates thresholds and sends approved notifications; cannot add targets, bypass controls or change rules.
- **Notification recipient:** receives the approved alert only; no app access.
- **Anonymous/public:** no access. See `PILOT_SPEC.md` for the permission matrix.

## Pilot functional requirements

1. **F1:** Register up to 20 explicitly permitted public HTTPS URLs with access evidence and versioned selectors.
2. **F2:** Capture the approved selector daily with bounded HTTP, storing matched text/parsed price or a visible failure; failed captures create no price.
3. **F3:** Keep price history and evaluate versioned thresholds using approved currency/comparison/rounding.
4. **F4:** Send one idempotent threshold notification through the approved provider/channel with status and retry.

## Main user journey

The operator registers permitted targets and selectors with access evidence. The worker captures daily, stores successful price points and records broken selectors/failures visibly. A successful capture is evaluated against the threshold rule and a trigger sends one notification. No login/CAPTCHA/proxy bypass, arbitrary JavaScript or fabricated price is allowed.

Domain lifecycle proposal: target `draft → approved → disabled`; capture `scheduled → running → succeeded_or_failed`; alert `evaluated → queued → sent_or_failed`.

## Acceptance and success evidence

- Demonstrate F1–F4 using the pass/fail cases in `../engineering/TESTING_STRATEGY.md`; retain sanitized evidence in the handover checklist.
- Prove the 20-target boundary, SSRF/private-network/redirect controls, selector failures, price/currency parsing, threshold boundaries and idempotent alerts.
- Prove failed captures create no price, no bypass occurs and worker/anonymous cannot add targets or change rules.
- No unauthorized scraping, login/CAPTCHA bypass, rotating proxies, arbitrary JavaScript or guaranteed competitor coverage. Agree numeric targets using approved targets before acceptance.

## Dependencies and launch constraints

- The client supplies per-site permission/terms/robots evidence, selectors, schedule/time zone, price/currency parsing, threshold comparison, notification provider and broken-selector maintenance owner (`PILOT_SPEC.md` §3).
- One operator, up to 20 explicitly permitted public URLs, one selector per target, one daily schedule/time zone, one threshold rule set and one notification channel/template.
- No unauthorized scraping, login/CAPTCHA bypass, rotating proxies, arbitrary JavaScript execution or guaranteed competitor coverage.

## Non-functional baseline

Use HTTPS, server-side secrets, least-privileged operator access, outbound host allowlisting with private-network blocking, bounded fetch size/timeouts, input limits and audit trails for important writes. UI must expose empty/loading/error states, keyboard-accessible controls and mobile-readable price/alert screens. Baseline workload is 20 targets daily, not a scraping platform. Availability, response-time and recovery SLAs are not sold at this price.

## Decisions required before build

See `PILOT_SPEC.md` §3. SF-01 through SF-07 are unresolved build/acceptance blockers; SF-08 is a commercial gate.

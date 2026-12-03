# Handover — ScrapeFlow

**Handover checklist. No delivery, payment, source transfer or client acceptance has occurred.** Budget: ₹29,000 provisional, not proof of paid work.

## Deliverable register

| Item | Current status | Evidence required |
|---|---|---|
| Approved request/quote/agreement | Not supplied | Signed scope, price/tax, revisions, support and schedule |
| Source repository and license/IP terms | Not built / not agreed | Real repository/archive, version/commit, dependency notices |
| F1–F4 workflow | Not implemented | Sanitized demonstration and pass/fail evidence for permitted targets, daily capture, price/threshold history and notification |
| Live/staging application and worker | Not deployed | HTTPS URL, operator access and smoke result |
| Database/schema and migrations | Proposed only | Migration files, export and tested isolated restore |
| Target-site permissions and notification provider | Not configured | Client-owned permission evidence, provider/template/destination, test evidence and rotated secrets |
| Operational transfer | Not performed | Commands, scheduler/worker, monitoring, backup owner and incident runbook |
| Final client acceptance | Not recorded | Named operator/owner signatory and approval date |

## Product-specific artifacts to verify

- Up to 20 permitted URLs with per-site permission/terms/robots evidence and allowed selectors/expected structure.
- Daily schedule/time zone, manual capture, concurrency/timeout limits and broken-selector maintenance evidence.
- Price/currency parsing with locale/rounding/cross-currency rule and hand-checked price history.
- Threshold comparison/baseline/rule version/trigger reset and one notification with provider delivery/failure status; retry evidence shows no duplicate alert.
- Permission evidence: no login/CAPTCHA/proxy bypass, arbitrary JavaScript, repricing or unauthorized target access.

## Open integration/compliance gates

- SF-01: per-site permission/terms/robots evidence and allowed URL list — Client operator — **Open — blocker**.
- SF-02: selectors, expected page structure and broken-selector maintenance owner — Client operator — **Open — blocker**.
- SF-03: daily schedule, time zone, manual capture and concurrency/timeout limits — Client operator + Studio lead — **Open — blocker**.
- SF-04: price/currency parsing, locale, rounding and cross-currency rule — Client operator — **Open — blocker**.
- SF-05: threshold comparison/baseline/rule version and trigger reset behavior — Client operator — **Open — blocker**.
- SF-06: notification provider/channel/template/destination, consent and deduplication — Client operator + provider — **Open — blocker**.
- SF-07: representative permitted targets/fixtures, acceptance signatory and retention — Client owner — **Open — blocker**.
- SF-08: tax, revisions, warranty/support and IP terms — Studio lead + Client owner — **Open — commercial gate**.

## Source and access transfer procedure

Transfer the actual source, lockfile, proposed commands, worker/scheduler configuration, redacted `.env.example`, migrations, target/selector/threshold/template versions, permission evidence, synthetic fixtures, price/notification samples and known limitations. Invite the client to its own hosting and notification provider rather than emailing passwords. Rotate temporary provider/session secrets and remove developer access only after the client verifies capture, price/threshold, notification and restore. Confirm target/permission/price/threshold/notification export, retention and deletion obligations.

## Acceptance evidence and publication

Retain sanitized F1–F4 pass/fail records, provider test/live mode, target/capture/price/notification IDs, hand-check results, environment and reviewer/timestamp in `../engineering/TESTING_STRATEGY.md`. Current truthful description: **proposed ScrapeFlow permitted-target price-monitor pilot for one operator**. Do not call it built, universally permitted or delivered until real evidence and client acceptance exist. A public case study needs explicit consent, scrubbed target/price data, licensed assets and real links; publish a curated draft, not this private handover bundle.

## Required decisions before contract

Name the acceptance owner; confirm target permissions/selectors/schedule/price/threshold/notification rules, retention, supported environment, exclusions and tax; agree warranty/support/revision count, final IP/license terms and payment release criteria. Document unresolved limitations before acceptance instead of treating unchecked tasks as delivered.

# PROGRESS — ScrapeFlow

Build agents update this file at the end of every stage. Status values: `NOT STARTED`, `IN PROGRESS`, `DONE (commit <sha>)`, `BLOCKED (<reason>)`. Case status: `NOT RUN`, `PASS (<evidence ref>)`, `FAIL (<ref>)`. Never mark a case `PASS` without a recorded run.

## Golden example (filled by `20-feature-F1`)
Files, route handler, domain module and tests that later prompts imitate: _not yet recorded_

## Prompts

| Prompt | Stage | Status |
|---|---|---|
| 10-discovery-spec-lock | Start | NOT STARTED |
| 11-plan | Start | NOT STARTED |
| 12-scaffold | Start | NOT STARTED |
| 13-ci-guardrails | Start | NOT STARTED |
| 14-data-model | Start | NOT STARTED |
| 15-auth-permissions | Start | NOT STARTED |
| 16-cross-cutting-foundations | Start | NOT STARTED |
| 20-feature-F1 | Build | NOT STARTED |
| 21-feature-F2 | Build | NOT STARTED |
| 22-feature-F3 | Build | NOT STARTED |
| 23-feature-F4 | Build | NOT STARTED |
| 30-integration-notification-provider | Build | NOT STARTED |
| 31-integration-target-site-fetch | Build | NOT STARTED |
| 35-background-work | Build | NOT STARTED |
| 38-ui-states-and-a11y | Build | NOT STARTED |
| 39-privacy-consent-retention | Build | NOT STARTED |
| 50-unit-test-gap-pass | Test | NOT STARTED |
| 51-integration-tests | Test | NOT STARTED |
| 52-e2e-acceptance | Test | NOT STARTED |
| 53-negative-security-privacy-tests | Test | NOT STARTED |
| 54-concurrency-idempotency-resilience | Test | NOT STARTED |
| 55-test-evidence-register | Test | NOT STARTED |
| 56-accessibility-and-responsive-checks | Test | NOT STARTED |
| 57-performance-smoke | Test | NOT STARTED |
| 60-self-review-and-human-pass | Review | NOT STARTED |
| 61-security-review | Review | NOT STARTED |
| 62-independent-review | Review | NOT STARTED |
| 63-supply-chain-and-license-audit | Review | NOT STARTED |
| 70-deployment-staging | Ship | NOT STARTED |
| 71-backup-restore-runbook | Ship | NOT STARTED |
| 72-handover-docs | Ship | NOT STARTED |
| 73-release-gate-audit | Ship | NOT STARTED |
| 90-bugfix, 91-change-request, 92-resume-context, 93-dependency-update | Utility | on demand |

Skipped by design: 32-payments, 33-files-and-storage, 34-llm-features, 36-realtime-or-live-updates (see `00-PLAYBOOK.md §8`).

## Acceptance cases

Cases `SF-F*` come from `docs/engineering/TESTING_STRATEGY.md`. `SF-CHK-*`, `SF-SEC-*`, `SF-OPS-*` label the un-numbered checks in that file.

| Case | Owning prompt(s) | Level | Status |
|---|---|---|---|
| SF-F1-P | 20; 52 | unit + integration; e2e | NOT RUN |
| SF-F1-F | 20; 53 | unit + integration; integration | NOT RUN |
| SF-F2-P | 21; 52 | integration; e2e | NOT RUN |
| SF-F2-F | 21; 31; 53 | unit + integration; integration; integration | NOT RUN |
| SF-F3-P | 22; 52 | unit + integration; e2e | NOT RUN |
| SF-F3-F | 22; 53 | unit + integration; integration | NOT RUN |
| SF-F4-P | 23; 30; 52 | integration; contract; e2e | NOT RUN |
| SF-F4-F | 23; 30; 54; 53 | integration; contract; integration; integration | NOT RUN |
| SF-CHK-STATE | 20–23; 50 | unit / property | NOT RUN |
| SF-CHK-SSRF | 16; 31; 53 | unit; integration; integration | NOT RUN |
| SF-CHK-PARSE | 21; 22 | unit | NOT RUN |
| SF-CHK-REPLAY | 54; 21; 22; 30 | integration | NOT RUN |
| SF-SEC-AUTHZ | 15; 53 | integration | NOT RUN |
| SF-SEC-RETAIN | 14; 16; 39; 53 | integration | NOT RUN |
| SF-OPS-STAGING | 70; 71; 55 | manual evidence | NOT RUN |

## Decisions and deviations
_(empty)_

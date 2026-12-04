# 00 — Playbook · ScrapeFlow (human guide)

All paths are relative to the repo root. `_state/` means `ai-prompts/_state/`. This folder is self-contained: it needs only this repo's `docs/`, `internal-files/` and `ai-prompts/`.

## 1. Product, stack, gates

- **ScrapeFlow:** a single-operator competitor price tracker. It captures a CSS-selector price from up to 20 explicitly permitted public HTTPS URLs once a day, keeps price history, evaluates a versioned threshold and sends one idempotent notification. No scraping bypass of any kind. Budget ₹29,000 (provisional, `docs/product/SCOPE.md`).
- **Stack (from `docs/architecture/adr/ADR-001-stack.md`, `ADR-002-data.md`, `docs/operations/DEPLOYMENT.md`):** one Next.js full-stack app + a bounded HTTP capture/notification worker (`npm run worker`, proposed) + PostgreSQL (Prisma proposed). TypeScript is implied, not stated. Auth library, HTML parser library, host and notification provider are `OPEN`.
- **Gates (`docs/product/SCOPE.md`):** **M1** scope feasibility (F1 inputs, sample data, access/permissions, provider sandbox success). **M2** reviewable pilot (F1–F4 and failure handling on staging). **M3** handover (acceptance tests, repo/export, deployment instructions, restore evidence, named signatory).

## 2. Ordered run list

Run numerically. **Exception: `16` runs before any `20+` prompt.** Feature prompts `21` and `23` build against a port (`PageFetcher`, `Notifier`) with a fake; the real implementations arrive in `31` and `30`, and `35` wires the pipeline.

| Prompt | Mode | Fresh chat | Attach | Artifact | Checkpoint for you |
|---|---|---|---|---|---|
| `10-discovery-spec-lock` | Read-only | yes | all docs, 01, 02 | `_state/SPEC-LOCK.md` | Owner answers questions; approve each `ASSUMPTION` |
| `11-plan` | Plan | yes | docs, SPEC-LOCK | `_state/PLAN.md` | **Approve PLAN.md before running 12** |
| `12-scaffold` | Agent | yes | PLAN, 02 §S2/S5 | tooling, README, first commit | Run the README commands yourself |
| `13-ci-guardrails` | Agent | no | 12 output | CI, CODEOWNERS, PR template | Turn on branch protection (human) |
| `14-data-model` | Plan then Agent | no | ARCHITECTURE, ADR-002 | schema, migrations, seed | Read migration SQL and constraints |
| `15-auth-permissions` | Plan then Agent | no | ADR-003 | auth, sessions, role guards | Read every denial test |
| `16-cross-cutting-foundations` | Plan then Agent | no | 02 §S1/S5/S6 | logger, errors, health, URL guard | Confirm redaction list |
| `20-feature-F1` | Plan then Agent | no | PILOT_SPEC §F1 | F1 + **golden example** | Read F1 line by line |
| `21-feature-F2` … `23-feature-F4` | Plan then Agent | no | feature section, F1 anchor | features | Review each diff |
| `30-integration-notification-provider` | Plan then Agent | no | INTEGRATION_CONTRACT | provider client, callback | Supply sandbox credentials |
| `31-integration-target-site-fetch` | Plan then Agent | no | ADR-004 | bounded fetcher | Review SSRF tests |
| `35-background-work` | Plan then Agent | no | ARCHITECTURE | worker, schedule, retries | Check schedule config |
| `38-ui-states-and-a11y` | Agent | no | PRD NFRs | UI states | Try on a phone |
| `39-privacy-consent-retention` | Plan then Agent | no | SF-06/SF-07 answers | consent/retention | Legal review items (§10) |
| `50`–`52` | Agent | no | TESTING_STRATEGY | unit, integration, e2e | Review test names vs case IDs |
| `53-negative-security-privacy-tests` | Agent | **yes** | docs only (not the code) | negative tests | Review every test |
| `54`, `55`, `56`, `57` | Agent | no | TESTING_STRATEGY | tests, evidence, a11y, perf | Read the evidence register |
| `60`, `61` | Plan/Agent | no | diff | fixes | Read the diff |
| `62-independent-review` | Read-only | **yes** | docs, repo | findings only | Triage findings |
| `63-supply-chain-and-license-audit` | Agent | no | lockfile | audit report | Approve/replace flagged deps |
| `70`–`73` | Agent | no | DEPLOYMENT, HANDOVER | staging, runbooks, handover, gate audit | Sign-offs are human-only |
| `90`–`93` | as stated | `92`: yes | n/a | utilities | n/a |

## 3. Traceability (case → prompt → level)

Cases `SF-F*` come from `docs/engineering/TESTING_STRATEGY.md`. The bullets under "Fetch-safety…" and "Security and operational checks" in that file have no IDs, so this suite labels them `SF-CHK-*`, `SF-SEC-*`, `SF-OPS-*` (labels invented here; see gap G11).

| Case | Proving prompt(s) → level |
|---|---|
| SF-F1-P | 20 → unit + integration; 52 → e2e |
| SF-F1-F | 20 → unit (URL/selector/limit) + integration; 53 → integration |
| SF-F2-P | 21 → integration; 52 → e2e |
| SF-F2-F | 21 → unit + integration; 31 → integration; 53 → integration |
| SF-F3-P | 22 → unit + integration; 52 → e2e |
| SF-F3-F | 22 → unit + integration; 53 → integration |
| SF-F4-P | 23 → integration (fake provider); 30 → contract; 52 → e2e |
| SF-F4-F | 23 → integration; 30 → contract; 54 → integration; 53 → integration |
| SF-CHK-STATE (every transition in PILOT_SPEC "State and action rules") | 20–23 → unit per feature; 50 → unit/property |
| SF-CHK-SSRF (private IPs, DNS rebinding, redirects, URL credentials, oversize/slow, content type) | 16 → unit; 31 → integration; 53 → integration |
| SF-CHK-PARSE (locale/currency/rounding, missing/ambiguous price; threshold boundary/reset/same-currency) | 21 → unit (price parsing); 22 → unit (threshold) |
| SF-CHK-REPLAY (replay capture, evaluation, provider callback) | 54 → integration; 21/22/30 → integration |
| SF-SEC-AUTHZ (anonymous/cross-operator/worker denials) | 15 → integration; 53 → integration |
| SF-SEC-RETAIN (evidence, versions, sanitized errors retained; no page bodies/personal data) | 14, 16, 39 → integration; 53 → integration |
| SF-OPS-STAGING (staging smoke, restore, one representative end-to-end verification) | 70, 71 → manual evidence; 55 → register |

## 4. Open-decision register

Run `10` first. The owner must answer before any gated prompt runs. IDs are from `docs/product/PILOT_SPEC.md §3`.

| ID | Decision | Owner | Blocks |
|---|---|---|---|
| SF-01 | Per-site permission/terms/robots evidence, allowed URL list | Client operator | 11, 14, 20, 21, 31, 70 |
| SF-02 | Selectors, page structure, maintenance owner | Client operator | 20, 21, 38 |
| SF-03 | Daily schedule, time zone, manual capture, concurrency/timeouts | Client operator + Studio lead | 14, 16, 21, 31, 35, 54, 57 |
| SF-04 | Price/currency parsing, locale, rounding, cross-currency rule | Client operator | 14, 21, 22 |
| SF-05 | Threshold comparison, baseline, rule version, trigger reset | Client operator | 14, 22, 23, 54 |
| SF-06 | Provider, channel, template, destination, consent, dedup | Client operator + provider | 14, 23, 30, 35, 39 |
| SF-07 | Fixtures, acceptance signatory, retention | Client owner | 39, 51, 52, 55, 71, 73 |
| SF-08 | Tax, revisions, warranty/support/cancellation/IP | Studio lead + Client owner | 73 (reported only) |

## 5. Human-only tasks

Per-site permission/terms/robots evidence; selectors and the maintenance owner; notification provider account, sandbox credentials, template approval and production approval; hosting, domain, database and backup accounts; rotating secrets at handover; client sign-off and the named signatory; marking any payment received; branch protection and reviewer assignment; production deploy and DNS; legal review (§10).

## 6. Operating the agent safely

Use a sandbox or dev container. No auto-accept for destructive commands. No production credentials or real personal data in any session. Keep `.env*` out of agent context (`12` creates `.cursorignore`). Read every changed file before committing. Record the AI tool and model in each PR description (never in code). Never point an agent at a real competitor site until SF-01 evidence for that URL is recorded.

## 7. Working rules

One stage per chat for long stages. Commit after each green stage. Use Plan Mode for `10`, `11`, `91` and the review prompts. Run `53` and `62` in fresh chats. If the agent drifts, revert and refine the prompt instead of patching with follow-ups. Keep `_state/PROGRESS.md` current.

## 8. Skipped prompts

| Prompt | Reason |
|---|---|
| `32-payments` | `PAYMENTS = NO`: the app takes no payments (`docs/product/SCOPE.md`: studio payments are offline) |
| `33-files-and-storage` | `FILE_UPLOAD = NO`, `PDF_OR_DOCX_EXPORT = NO`: access evidence is text fields (`AccessEvidence.permissionSource`, `robotsNote`); no export feature in F1–F4. See gap G13 |
| `34-llm-features` | `LLM = NO` |
| `36-realtime-or-live-updates` | `REALTIME = NO`: captures and notifications are queued, instant prices are excluded |

## 9. Known doc gaps and standards conflicts

- **G1** No operator/user entity in the data model, yet `businessId` and `approvedBy` exist; auth library not named (ADR-003 says "one maintained mechanism").
- **G2** Capture uniqueness is "target + schedule version", which cannot allow a daily repeat if schedule version only changes on config edits. Assume a per-run slot key (needs owner approval).
- **G3** F1 says a failed registration "leaves the target disabled" but the lifecycle is `draft → approved → disabled`; no `disabled → approved` transition; "active" is undefined for the 20-target limit.
- **G4** Notification statuses (`queued, sent, delivered, failed, opted_out`) do not match the 3-step alert lifecycle; `delivered`/`opted_out` transitions are undefined.
- **G5** "Trigger" is undefined until SF-05 closes; the contract's idempotency key adds the template version, PILOT_SPEC does not.
- **G6** `DEPLOYMENT.md` lists targets, selectors, permission evidence and thresholds as env vars, but F1/F3 make them versioned database data.
- **G7** Docs say respect robots rules but do not say whether the app fetches `robots.txt`; user-agent string and "host allowlisting" are undefined.
- **G8** Webhook/callback support is "where supported"; the opt-out mechanism and consent record shape are undefined.
- **G9** Retention and erasure periods (incl. audit entries) are open under SF-07.
- **G10** A managed Next.js host may not run a long-lived worker or cron; hosting is `OPEN`.
- **G11** Fetch-safety and security/operational checks have no IDs.
- **G12** Language, ORM and HTML parser are not fixed.
- **G13** `DEPLOYMENT.md` mentions "private notification/export storage if used", but no feature needs it.
- **G14** "Show price history" has no format; build a plain table, no chart library.
- **Standards conflicts (baseline wins):** idempotency keys on operator create/send actions (S6), opaque public IDs (S6), Argon2id and CSRF (S1), health endpoints although no SLA is sold (S5), security-log retention (S3). `docs` exclusions are kept.

## 10. Items for the client's legal / compliance review

Rights to access and copy each competitor page (terms, robots, contract and copyright position per site); lawfulness of storing competitor price data; DPDP treatment of the notification destination and operator account (DPDP core obligations commence 13 May 2027, confirm with counsel); channel rules for the chosen messaging provider, consent and opt-out wording; retention and erasure periods; processor terms with the notification provider and host; dependency licences compatible with handover; tax and IP terms (SF-08). The suite never claims the product is compliant or secure.

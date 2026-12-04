# 14 — Data model · ScrapeFlow

**Stage:** Start
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `12-scaffold`, `13-ci-guardrails`; disposable test PostgreSQL works
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md` (Conceptual data model, State flow), `docs/architecture/adr/ADR-002-data.md`, `ADR-005-notification.md`, `docs/architecture/INTEGRATION_CONTRACT.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S3, §S6), `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`
**Anchor:** none yet
**Gate:** SF-03 (schedule slot key, G2), SF-04 (price/currency columns), SF-05 (reset rule column, G5), SF-06 (idempotency key composition, destination storage), SF-07 (retention), G1 (operator entity), G3 (active target definition), G4 (notification status set): each `CLOSED` or `ASSUMED` with owner approval in `_state/SPEC-LOCK.md`
**Human inputs needed:** approval of the constraint list below before migrations are applied
**Produces:** schema, reversible migrations, DB constraint tests, synthetic seed script, `docs/` untouched. New migrations only.

## Role
A senior backend engineer designing the PostgreSQL schema that makes ScrapeFlow's price-integrity and duplicate-alert guarantees hold even if application code is wrong.

## Context
- Entities (`ADR-002`): `Target(id,businessId,url,host,selector,status,accessEvidenceId,selectorVersion)`, `AccessEvidence(id,targetId,permissionSource,termsCheckedAt,robotsNote,approvedBy)`, `Capture(id,targetId,scheduleVersion,selectorVersion,status,matchedText,parsedPriceMinor,currency,sanitizedError,capturedAt)`, `PricePoint(id,targetId,captureId,priceMinor,currency,capturedAt)`, `ThresholdRule(id,businessId,targetId,version,comparison,value,currency,resetRule,status)`, `ThresholdEvaluation(id,pricePointId,ruleVersion,triggered,reason,createdAt)`, `Notification(id,evaluationId,channel,templateVersion,idempotencyKey,providerReference,status,sanitizedError,nextAttemptAt)`, `ProviderEvent(id,businessId,providerEventId,payloadHash,processedAt)`, `AuditEntry(actor,action,resource,timestamp,outcome)`.
- Required constraints: 20-active-target limit; unique capture per target + schedule version (gap G2: use a per-run slot, approved); unique `PricePoint.captureId`; unique `Notification.idempotencyKey`; unique `ProviderEvent.providerEventId`.
- All entities carry stable IDs, business scope and created/updated timestamps (`ARCHITECTURE.md`). Public IDs are opaque (`02-STANDARDS.md §S6`).
- Money is integer minor units plus currency code; timestamps `timestamptz` UTC.
- Data limits (`INTEGRATION_CONTRACT.md`): store matched text, price, currency, timestamp and sanitized errors; no full page bodies or personal data unless approved. The schema therefore has no column for page bodies.
- Failed captures must not have a `PricePoint`; evaluations exist only for successful price points.

## Task
Write the schema and migrations for all nine entities plus the operator identity and consent record approved in `SPEC-LOCK` (G1, G8), with: status check constraints (target `draft|approved|disabled`; capture `scheduled|running|succeeded|failed`; notification statuses per G4: `queued|sent|delivered|failed|opted_out`); a transactional or constraint-backed guard that at most 20 targets are active (definition from G3); a unique key for one capture per target and schedule slot; unique `PricePoint.captureId`; check that `Capture.status = 'succeeded'` is required for a price point (enforced by FK plus trigger or composite key); unique `Notification.idempotencyKey`; unique `ProviderEvent.providerEventId`; foreign keys with indexes; `selectorVersion` and `ruleVersion` columns that cannot be updated in place; an append-only `AuditEntry` (no update/delete permission for the app role if the stack allows); indexes on `(targetId, capturedAt)`, due captures by status and slot, `Notification(nextAttemptAt, status)`. Add a seed script with synthetic fixtures only (example.test hosts and invented prices). Write a down migration for each migration.

## Process
1. **Explore (read-only):** read the attached docs and the scaffold's DB setup.
2. **Plan:** at most 6 bullets (tables, constraints, indexes, migration order, risks). Ask if a gate is open.
3. **Tests first:** integration tests against the real test database proving each constraint rejects the bad case: 21st active target, second capture for the same slot, second price point for one capture, price point for a failed capture, duplicate idempotency key, duplicate provider event ID, status outside the set, in-place version update. Show them failing for the right reason.
4. **Implement:** smallest schema that passes; reversible migrations; run up, down, up.
5. **Verify:** format, lint, typecheck, integration tests, migration up/down/up, dependency audit.
6. **Self-review the diff:** remove unused columns and tables; list files not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: domain names, one concern per migration, no speculative columns, no comments restating column names.
- Standards: `§S6` (constraints in the DB as well as code, UTC, paise integers, opaque IDs, reversible migrations, FKs indexed), `§S3` (store only the destination and consent data needed; destination column is treated as personal data and masked in views and logs), `§S1` (parameterised access only).
- Do not build: columns for page bodies, cookies, credentials, proxy settings, FX rates (unless SF-04 scopes them), additional roles or tenants, billing tables, queue broker tables beyond what `PLAN.md` approves.
- No new dependencies beyond `PLAN.md`.
- Never edit an applied migration or an existing test; add new ones.
- Treat generated ORM output as data to review, not to trust.
- Protected files: applied migrations (do not touch), lockfile, config. This stage adds new migration files only.
- Seed data is synthetic; no real competitor names, URLs or phone numbers.

## Acceptance (done means)
- [ ] Constraint tests pass for every uniqueness, limit and status rule listed above (supports SF-F1-F 21st target, SF-F2-F no price on failure, SF-F4-F no duplicate alert, SF-CHK-REPLAY)
- [ ] Migrations run up, down and up cleanly on an empty database
- [ ] No column can hold a full page body; sanitized error fields have a length cap
- [ ] Format, lint, typecheck, tests and dependency audit pass (commands from `package.json`)
- [ ] Standards checks pass: S6 constraints and indexes, S3 destination handling
- [ ] Diff contains only this stage's work
- [ ] `_state/PROGRESS.md` updated (SF-SEC-RETAIN started)

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs now covered, (4) new dependencies (should be none), (5) assumptions made (for example the slot key definition), (6) open questions, (7) human review focus: migration SQL, constraints, append-only audit, destination column. Then propose one Conventional Commit message (`feat(db): add schema, constraints and synthetic seed`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record, protected files changed: no).

## Stop and ask if
Any listed gate is open; the owner's definition of "active target" or "schedule slot" is missing; a constraint cannot be expressed without schema features the plan did not approve; a migration would be destructive on a non-disposable database.

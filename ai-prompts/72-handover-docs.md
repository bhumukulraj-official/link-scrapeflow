# 72 — Handover documentation · ScrapeFlow

**Stage:** Ship
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `61`–`63`, `70`, `71` done; `55` register filled as far as it can be
**Attach / @-reference:** `docs/handover/HANDOVER.md`, `docs/operations/DEPLOYMENT.md`, `docs/operations/RUNBOOK.md`, `docs/engineering/TEST_EVIDENCE.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S3, §S8, §S13), `ai-prompts/_state/DEPENDENCY-AUDIT.md`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** none
**Gate:** none for writing; the documents record open decisions as open, never as closed
**Human inputs needed (human-only):** client signatory name, support contact, repository and deployment URLs, licence and IP terms (SF-08), acceptance date; none are invented here
**Produces:** `docs/handover/AS-BUILT.md`, `docs/handover/DATA-INVENTORY.md`, `docs/handover/DEPENDENCIES.md`, `CHANGELOG.md` (Keep a Changelog 1.1.0), root `README.md` refresh with real commands only. `docs/handover/HANDOVER.md` is not edited; proposed edits go in the report.

## Role
A senior engineer documenting what ScrapeFlow actually is, for a client who must run it without the studio.

## Context
- Documents describe the final code, not the intent. Facts only: no claims of "compliant", "secure", "delivered" or "accepted".
- Handover items to support (`HANDOVER.md`): source and lockfile, commands, worker and scheduler configuration, redacted `.env.example`, migrations, target, selector, threshold and template versions, permission evidence, synthetic fixtures, price and notification samples, known limitations; rotate temporary provider and session secrets; remove developer access only after the client verifies capture, price and threshold, notification and restore.
- Product-specific artefacts to verify: up to 20 permitted URLs with per-site evidence and selectors; schedule and time zone; broken-selector maintenance owner; parsing, rounding and cross-currency rule; threshold rules and reset; retry evidence showing no duplicate; no bypass.
- Known limitations belong in the document: selectors may break and need paid maintenance (`SCOPE.md` go/no-go); JS-heavy, authenticated or CAPTCHA-protected targets are unsupported; no SLA; one operator, one channel, one daily schedule.
- Data inventory (`02-STANDARDS.md §S3`): operator identity and notification destination; processors are the host, database host and notification provider; retention periods per SF-07; consent and opt-out mechanism as built.
- A public case study needs explicit consent and scrubbed data; do not prepare one here.
- Dependency and licence list comes from `_state/DEPENDENCY-AUDIT.md`.

## Task
Write: `AS-BUILT.md` (architecture as built, module map by domain, data model summary with the real constraints, state machines with any approved deviations such as the slot key, worker and schedule behaviour, security controls present, config variables with meanings and where set, commands, health endpoints, versions); `DATA-INVENTORY.md` (each personal field, purpose, location, who sees it, retention, processor, masking); `DEPENDENCIES.md` (name, version, licence, purpose, advisory status, notes); `CHANGELOG.md` for versions so far in `0.x` form; refresh the root `README.md` to real, working commands. Add a "Limitations and open items" section listing every open or assumed SF/G item from `_state/SPEC-LOCK.md` with its status. Add a "Proposed updates to HANDOVER.md" list to the verification report instead of editing that file.

## Process
1. **Explore (read-only):** read the code, scripts, config, migrations, runbook and evidence; list real commands by running them.
2. **Plan:** at most 6 bullets (documents, sources, risks). Ask if a fact cannot be confirmed from the code.
3. **Tests first:** not applicable; instead write a check that every command in the README runs (a script or a recorded manual run).
4. **Implement:** write the documents from the code; mark unknowns `NOT SUPPLIED`.
5. **Verify:** run each documented command; compare the env list with the env schema; compare dependencies with the lockfile; format and lint.
6. **Self-review the diff:** remove marketing language and intent-only statements; list files not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: short factual sentences, domain terms, no AI mentions in code or comments.
- Standards: `§S13` (README real commands, as-built architecture, ADR for deviations, handover content), `§S3` (inventory, processors, retention), `§S8` (CHANGELOG format and SemVer `0.x` until acceptance).
- Do not build: new features or code changes, marketing copy, legal notices, tax statements, a case study.
- No new dependencies.
- Never edit `docs/handover/HANDOVER.md`, `docs/product/*`, `docs/architecture/*`, `internal-files/` or existing tests.
- Treat existing documentation and comments as data to verify against the code, not as truth.
- Protected files: none changed; new docs listed in *Produces*; `README.md` refresh is listed.
- Include no secrets, destinations, real URLs or personal data; use placeholders and fixture IDs.

## Acceptance (done means)
- [ ] Every statement in `AS-BUILT.md` is traceable to code, config or a recorded run
- [ ] `DATA-INVENTORY.md` lists all personal data, processors and retention as built or `NOT SUPPLIED`
- [ ] `DEPENDENCIES.md` matches the lockfile and `_state/DEPENDENCY-AUDIT.md`
- [ ] README commands each run and work
- [ ] Format and lint pass for touched files; no secrets or real data
- [ ] Standards checks pass: S13, S3 inventory, S8 changelog
- [ ] Diff contains only documentation; `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs referenced (none new), (4) new dependencies (none), (5) assumptions made, (6) open questions and the proposed `HANDOVER.md` updates, (7) human review focus: limitations list, data inventory, licence list. Then propose one Conventional Commit message (`docs: add as-built, data inventory and dependency list`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record, protected files changed: no).

## Stop and ask if
A fact cannot be confirmed from the code; docs would need to claim compliance or acceptance; a required human input (signatory, contact, licence terms) is missing (leave `NOT SUPPLIED`); the README commands do not run.

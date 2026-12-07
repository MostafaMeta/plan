# Task Handoff — Monitoring, Readiness, Metrics, Failed Jobs, Team Alerts & Infrastructure (11.7)

**Last Updated:** 2026-12-07 21:25 +02:00
**Current Status:** Awaiting Approval (Stage 1 Plan Updated — Stage 2 NOT Approved)
**Current Workflow:** Stage 1
**Last Updated By:** Current task agent

## 1. Task Objective
- Implement readiness probe hardening (`GET /ready` with bounded timeouts and no `NODE_ENV=test` Redis skip), authorized `prom-client` metrics endpoint (`GET /metrics`), failed-jobs listing & audited retry, unified Meta Software team alerts (`src/modules/platform/alerts/` + `src/integrations/messaging-app/` log fake) for all four `FR-ADM-04` causes (account suspended/blocked, IP & domain blocklist listing, reconciliation mismatch, storage capacity ≥ 80%), and Infrastructure screen `11.7` (`§16 Infrastructure`) respecting `Architecture §5` module boundaries and `BR-26` Egypt data residency.
- Plan path: `AGENT/features/monitoring-alerts-infrastructure/IMPLEMENTATION_PLAN.md`
- Implementation report: Not created yet (Stage 2)
- Review report: None

## 2. Current State
- Stage 1 planning documents (`IMPLEMENTATION_PLAN.md` and `HANDOFF.md`) have been updated to incorporate all 8 confirmed planning decisions (`D1`–`D8`), verified schema/RBAC/status-change facts, the requested branch name (`feat/monitoring-alerts-infrastructure`), and the requested stash preservation procedure (`send-deferral-preserve`) along with its verified conflict risk.
- Last completed step: Verified `identity.prisma` (`StaffRole`/`StaffStatus`), `permissions.ts`, `tenant-status.service.ts` + all `tenant.update` paths, `setting.service.ts`, and `origin/main` absence of `subscription.service.send-deferral.test.ts`; updated `IMPLEMENTATION_PLAN.md` and `HANDOFF.md` only.
- Current approval boundary: **Hard stop at end of Stage 1.** User explicitly stated this update is **NOT approval to start Stage 2**. Waiting for user review of updated docs, answers to remaining details `Q1`–`Q5`, and explicit Stage 2 approval.

## 3. Completed Work
- Read-only verification against live source code and Prisma schema:
  - **D5 verified:** `prisma/schema/identity.prisma` (`StaffRole`: `super_admin | support | finance | deliverability | sales`; `StaffStatus`: `active | disabled`; `StaffUser.email` non-nullable `@unique`; no `locale` column). Matches `D5` roles exactly with zero mismatch.
  - **D6 verified:** `src/core/auth/permissions.ts` and `src/core/auth/staff-auth.ts` (`requireStaff` rejects unauthenticated with `401`, customer JWTs with `403`; `STAFF_PERMISSIONS_MATRIX` uses dot-notation actions with default-deny and `ALL_STAFF_ACTIONS` for `super_admin`).
  - **D7 verified:** Audited every `tenant.update`/`updateMany` in `src/`; `tenant-status.service.ts#changeStatus(tx, ...)` is the **sole** code path mutating `tenants.status`. Confirmed `Tenant.statusChangedAt` exists in schema while `DomainEvents["identity.tenant_status_changed"]` does not yet include `statusChangedAt`.
  - **D3 verified:** Confirmed `getSetting()` throws `NOT_FOUND` on missing keys (no silent default) and `setting.schemas.ts` already supports `.nullable()` settings; removed all meetings/participants/queue-depth scope from capacity alerts.
  - **Git risk verified:** Confirmed via `git ls-tree origin/main src/modules/billing/subscriptions/subscription.service.send-deferral.test.ts` that `subscription.service.send-deferral.test.ts` does **not** exist on `origin/main` (`30ddf65`) — applying a stash modifying it onto a branch created from `origin/main` will cause a `modify/delete` conflict and introduce an unrelated, uncompilable Billing test file.
- Updated **only** `AGENT/features/monitoring-alerts-infrastructure/IMPLEMENTATION_PLAN.md` and `AGENT/features/monitoring-alerts-infrastructure/HANDOFF.md`. Zero code, dependency, Prisma, DB, or Git state changes were made.

## 4. Remaining Work
- User review of updated `IMPLEMENTATION_PLAN.md` and `HANDOFF.md`, confirmation of remaining implementation details `Q1`–`Q5` (especially `Q4` on whether to keep `send-deferral-preserve` unapplied while on `feat/monitoring-alerts-infrastructure`), and explicit Stage 2 approval.
- Stage 2 (only after explicit approval): Execute approved Git preparation (`send-deferral-preserve`, branch `feat/monitoring-alerts-infrastructure` from fetched `origin/main`), install `prom-client`, implement approved plan, run permitted offline checks/tests, update Postman collection & docs, write `IMPLEMENTATION_REPORT.md` and `AGENT/PR/monitoring-alerts-infrastructure.md`.
- Pre-PR Verification Gate (optional, separate approval): `prisma migrate deploy`, `prisma generate`, `npm run db:seed`, and real MySQL/Redis integration tests.
- Stage 3 (separate approval + exact commit message): Git commit and push.
- Stage 4 (optional, separate approval): Live HTTP E2E verification.

## 5. Decisions and Questions
- **Confirmed planning decisions (Stage 1 planning only — NOT Stage 2 approval):**
  - **D1 (Option A):** Use `prom-client` (do not install until explicit Stage 2 approval).
  - **D2 (Option A):** `GET /metrics` protected by `Authorization: Bearer <METRICS_TOKEN>` (timing-safe) OR verified staff with `infrastructure.read`; `401` unauthenticated, `403` customer tokens / unauthorized staff.
  - **D3 (Option B):** **Storage capacity only** (`used / configuredTotal * 100`, 80% threshold in `platform_settings`); no meetings/participants/queue depth in capacity alert; never invent a fallback capacity when missing/invalid.
  - **D4 (Option A):** Return `bandwidth: null`, `serverLoad: null`, `unavailableMetrics: ["bandwidth", "serverLoad"]`; never substitute process-level metrics.
  - **D5 (Option A):** Active `staff_users` by cause-specific roles (`account_suspended`/`blocked`: `super_admin, support`; `ip`/`domain_blocklisted`: `super_admin, deliverability`; `reconciliation_mismatch`: `super_admin, finance`; `capacity_threshold_exceeded`: `super_admin`) + optional `alerts.team_emails` in `platform_settings`.
  - **D6 (Option A):** `infrastructure.read` (`super_admin`, `deliverability`, `support`); `infrastructure.queues.retry` (`super_admin` only); customer tokens refused (`403`).
  - **D7 (Option A):** Critical outbox listener on `identity.tenant_status_changed` in `platform.events.ts` carrying `statusChangedAt` for per-transition dedupe; alert only on `suspended`/`blocked`; preserve post-commit semantics; any optional fast path in `adminCustomerService.block()` must use the exact same `dedupeKey`.
  - **D8 (Option A):** Route both IP and domain blocklist listings through `raiseTeamAlert`; preserve `send.ip_blocklisted` / `send.domain_blocklisted` email templates; keep external messaging-app text strictly BR-26-safe (cause, severity, counts, internal IDs only).
  - **Git planning inputs:** Target feature branch `feat/monitoring-alerts-infrastructure`; requested stash name `send-deferral-preserve` for `src/modules/billing/subscriptions/subscription.service.send-deferral.test.ts` (conflict risk flagged in Q4).
- **Rejected proposals:**
  - D3 Option A/C (meetings, participants, and queue depth in capacity alerts) — explicitly excluded by user.
- **Pending questions (`IMPLEMENTATION_PLAN.md` §3.4):**
  - **Q1:** Seed `infrastructure.storage_capacity_bytes` as `null` in `platform.seed.ts` (recommended) vs omit row from seed?
  - **Q2:** Trigger storage capacity alert at `>= 80%` (recommended, matches existing `storage` module & BRD §19) vs strictly `> 80%`, with once-per-UTC-day dedupe?
  - **Q3:** Keep `METRICS_TOKEN` optional in `env.ts` (recommended; static auth fails closed when unset while staff auth still works) vs require it in `NODE_ENV=production`?
  - **Q4:** Keep `send-deferral-preserve` safely stashed (unapplied) while working on `feat/monitoring-alerts-infrastructure` (recommended — avoids guaranteed `modify/delete` conflict and broken unrelated Billing test since file does not exist on `origin/main`) vs attempt `git stash apply` onto `feat/monitoring-alerts-infrastructure`?
  - **Q5:** Rely solely on the critical outbox listener for `identity.tenant_status_changed` (recommended) vs also retain an optional post-commit fast-path call in `adminCustomerService.block()`?

## 6. Approvals and Restrictions
- **Explicitly approved:** Stage 1 discovery and planning-document updates only.
- **Unauthorized (strictly prohibited until separate explicit approval):**
  - Stage 2 implementation, editing any application/test/config/Postman code, or installing `prom-client`.
  - Any Git state-changing command (`git fetch`, `git checkout`, `git branch`, `git stash`, `git stash apply`, `git commit`, `git push`, `git merge`).
  - Any Prisma or database command (`prisma generate`, `prisma migrate`, `db:seed`, `db push`, live DB/Redis operations).

## 7. Git State
- **Current branch:** `feat/send-usage-overage` (tracking `origin/feat/send-usage-overage`)
- **HEAD commit:** `ecf1b00` (`feat(send): implement usage metering and overage billing`)
- **Remote `origin/main`:** `30ddf65` (`Merge pull request #77 from metasoftware-2030/feat/drive-share-links`)
- **Working-tree status (untouched by this task; observed via `git status --short --branch`):**
  - Pre-existing modified tracked files on `feat/send-usage-overage`:
    - `M src/modules/billing/subscriptions/subscription.service.send-deferral.test.ts` (`+93` lines; verified absent from `origin/main`)
    - `M src/modules/send/events/event.repository.ts` (observed in workspace at 21:25; unrelated to Monitoring)
    - `M src/modules/send/events/event.service.test.ts` (observed in workspace at 21:25; unrelated to Monitoring)
  - Untracked workspace directory: `?? .vscode/`
  - Stage 1 docs (under gitignored `AGENT/`): `AGENT/features/monitoring-alerts-infrastructure/IMPLEMENTATION_PLAN.md`, `AGENT/features/monitoring-alerts-infrastructure/HANDOFF.md`
- **Stashes:** 8 pre-existing stashes (`stash@{0}`..`stash@{7}`), untouched (`send-deferral-preserve` NOT created yet).
- **Commit/push status:** Not committed or pushed.

## 8. Verification Results
- Read-only verification executed:
  - Inspected `prisma/schema/identity.prisma` (`StaffRole`, `StaffStatus`, `StaffUser`, `Tenant.statusChangedAt`).
  - Inspected `src/modules/platform/settings/setting.service.ts`, `src/modules/identity/tenants/tenant.repository.ts`, `src/modules/identity/otp/otp.repository.ts`.
  - Searched all `tenant.update` occurrences across `src/`.
  - Read-only Git checks: `git ls-tree origin/main src/modules/billing/subscriptions/subscription.service.send-deferral.test.ts` (empty — file absent on `origin/main`) and `git diff --stat`.
- No build, lint, test, install, migration, Prisma generation, or Git-mutating commands executed.

## 9. Blockers and Risks
- **Verified Git stash apply conflict (`Q4`):** `src/modules/billing/subscriptions/subscription.service.send-deferral.test.ts` does not exist on `origin/main`. Applying `send-deferral-preserve` onto `feat/monitoring-alerts-infrastructure` will trigger a `modify/delete` conflict and add an unrelated Billing test referencing code absent on `origin/main`.
- **`redisConnection` has `maxRetriesPerRequest: null`:** `/ready` MUST enforce a per-check timeout with `clearTimeout`.
- **Legacy BullMQ `job.data` contains PII on `notifications` queue:** Failed-jobs listing MUST apply a strict ID-only sanitizer.
- **Queue count is 11, not 10:** Code must iterate `Object.values(QUEUE_NAMES)`.
- **Circular dependency risk:** `platform` must never import `identity/index.ts`, `storage/index.ts`, or `meetings/index.ts` (DI in `api.ts`/`worker.ts` + direct `db.staffUser` repository query).

## 10. Next Permitted Action
- **Stop and wait** for user review of `IMPLEMENTATION_PLAN.md` and `HANDOFF.md`, answers to `Q1`–`Q5`, and explicit Stage 2 approval.
- Do not execute any Stage 2 implementation, dependency install, Prisma operation, or Git state change until explicitly approved.

## 11. Evidence and References
- Plan: `AGENT/features/monitoring-alerts-infrastructure/IMPLEMENTATION_PLAN.md`
- Verified schema/code: `prisma/schema/identity.prisma` (lines 103, 396–440), `src/core/auth/permissions.ts`, `src/core/auth/staff-auth.ts`, `src/core/events/events.ts` (lines 39–44), `src/modules/identity/tenants/tenant-status.service.ts`, `src/modules/platform/settings/setting.service.ts`, `src/modules/identity/identity.public.ts` (lines 395–404).

## 12. Handoff Notes
- `origin/main` (`30ddf65`) contains `feat/drive-share-links` updates in `src/apps/api.ts`, `src/apps/worker.ts`, `src/core/logger/logger.ts`, and `src/modules/storage/index.ts` not present on `feat/send-usage-overage`. Re-read those files after branching `feat/monitoring-alerts-infrastructure` from fetched `origin/main` at Stage 2 start.
- `team_alerts` Prisma schema changes prepared in Stage 2 will require a separately approved Pre-PR Verification Gate to run `prisma migrate deploy` and `prisma generate`.

# Task Handoff — Monitoring, Readiness, Metrics, Failed Jobs, Team Alerts & Infrastructure (11.7)

**Last Updated:** 2026-12-07 21:42 +02:00
**Current Status:** Awaiting Approval (Stage 1 Plan Finalized with D1–D8 & Q1–Q5 — Stage 2 & Git Execution NOT Approved)
**Current Workflow:** Stage 1
**Last Updated By:** Current task agent

## 1. Task Objective
- Implement readiness probe hardening (`GET /ready` with bounded timeouts and no `NODE_ENV=test` Redis skip), authorized `prom-client` metrics endpoint (`GET /metrics` with optional `METRICS_TOKEN` + staff `infrastructure.read`), failed-jobs listing & audited retry, unified Meta Software team alerts (`src/modules/platform/alerts/` + `src/integrations/messaging-app/` log fake) for all four `FR-ADM-04` causes (account suspended/blocked via outbox listener only, IP & domain blocklist listing, reconciliation mismatch, storage-only capacity `>= 80%` with `capacity:storage:YYYY-MM-DD` UTC daily dedupe), and Infrastructure screen `11.7` (`§16 Infrastructure`) respecting `Architecture §5` module boundaries and `BR-26` Egypt data residency.
- Plan path: `AGENT/features/monitoring-alerts-infrastructure/IMPLEMENTATION_PLAN.md`
- Implementation report: Not created yet (Stage 2)
- Review report: None

## 2. Current State
- Stage 1 planning documents (`IMPLEMENTATION_PLAN.md` and `HANDOFF.md`) have been updated with all confirmed decisions (`D1`–`D8` and `Q1`–`Q5`) and read-only forensic inspection of all 4 current workspace items under `Q4=B`.
- Last completed step: Performed read-only inspection of `subscription.service.send-deferral.test.ts`, `event.repository.ts`, `event.service.test.ts`, `.vscode/settings.json`, and `.gitignore`; updated `IMPLEMENTATION_PLAN.md` and `HANDOFF.md` only.
- Current approval boundary: **Hard stop at end of Stage 1.** User explicitly stated this update is **NOT approval for Stage 2 or Git execution**. Eventual publication of `feat/monitoring-alerts-infrastructure` (including preserved workspace changes) is intended by the user but remains **unauthorized** until explicit Stage 2/Git and later Stage 3 approvals.

## 3. Completed Work
- Read-only code & schema verifications:
  - **D5/D6/D7/Q5 verified:** Confirmed `StaffRole`/`StaffStatus`/`StaffUser` in `prisma/schema/identity.prisma`, `STAFF_PERMISSIONS_MATRIX` in `src/core/auth/permissions.ts`, and confirmed `tenant-status.service.ts#changeStatus(tx, ...)` is the sole `tenants.status` mutation path.
  - **D3/Q1/Q2 verified:** Confirmed `getSetting()` throws `NOT_FOUND` on missing keys (no silent fallback) and `platform.seed.ts` supports `Prisma.JsonNull` for `infrastructure.storage_capacity_bytes = null`.
  - **Q4 workspace audit verified (read-only):**
    - `src/modules/billing/subscriptions/subscription.service.send-deferral.test.ts` (`+93` lines, 400 lines total): **absent from `origin/main`** AND tests `send-usage-overage` implementation code (`subscription.service.ts` C6 deferral, `409 SEND_OVERAGE_UNPAID`, `renewal-invoice-supersede.ts`) that is **also absent from `origin/main`**. Carrying only this test file onto an `origin/main`-based branch causes a `modify/delete` conflict and failing Jest tests (Blocker `B1`).
    - `src/modules/send/events/event.repository.ts` (`+4/-1` lines) & `src/modules/send/events/event.service.test.ts` (`+2/-1` lines): **present and identical on `origin/main`**, adding `{ maxWait: 15_000, timeout: 30_000 }` to `PrismaEventRepository.runResultTransaction` + unit test assertion. Zero external dependencies; clean apply onto `origin/main`.
    - `.vscode/settings.json` (untracked, 3 lines: `{ "python.terminal.useEnvFile": true }`): local Python IDE setting unrelated to this TypeScript backend; not in `.gitignore` (Blocker/Detail `B2`).
- Updated **only** `AGENT/features/monitoring-alerts-infrastructure/IMPLEMENTATION_PLAN.md` and `AGENT/features/monitoring-alerts-infrastructure/HANDOFF.md`. Zero code, dependency, Prisma, DB, or Git state changes were made.

## 4. Remaining Work
- User review of updated `IMPLEMENTATION_PLAN.md` and `HANDOFF.md`, direction on the two remaining Q4 execution details (`B1` Billing test dependency on `feat/send-usage-overage` implementation absent from `origin/main`; `B2` excluding vs publishing local `.vscode/settings.json`), and explicit Stage 2 / Git execution approval.
- Stage 2 (only after explicit approval): Execute approved Git preservation & branch creation (`feat/monitoring-alerts-infrastructure`), install `prom-client`, implement approved plan, run permitted offline checks/tests, verify zero lost workspace changes, update Postman collection & docs, write `IMPLEMENTATION_REPORT.md` and `AGENT/PR/monitoring-alerts-infrastructure.md`.
- Pre-PR Verification Gate (optional, separate approval): `prisma migrate deploy`, `prisma generate`, `npm run db:seed`, and real MySQL/Redis integration tests.
- Stage 3 (separate approval + exact commit message): Git commit and push.
- Stage 4 (optional, separate approval): Live HTTP E2E verification.

## 5. Decisions and Questions
- **Confirmed planning decisions (Stage 1 planning only — NOT Stage 2 / Git execution approval):**
  - **D1 (Option A):** Use `prom-client` (install only after explicit Stage 2 approval).
  - **D2 (Option A):** `GET /metrics` protected by timing-safe `Authorization: Bearer <METRICS_TOKEN>` OR verified staff with `infrastructure.read`; `401` unauthenticated, `403` customer tokens / unauthorized staff.
  - **D3 (Option B):** **Storage capacity only** (`used / configuredTotal * 100`, 80% threshold in `platform_settings`); no meetings/participants/queue depth; never invent fallback capacity.
  - **D4 (Option A):** Return `bandwidth: null`, `serverLoad: null`, `unavailableMetrics: ["bandwidth", "serverLoad"]`; never substitute process-level metrics.
  - **D5 (Option A):** Active `staff_users` by cause-specific roles + optional `alerts.team_emails` in `platform_settings`.
  - **D6 (Option A):** `infrastructure.read` (`super_admin`, `deliverability`, `support`); `infrastructure.queues.retry` (`super_admin` only); customer tokens refused (`403`).
  - **D7 (Option A) & Q5 (Option A):** Critical outbox listener on `identity.tenant_status_changed` in `platform.events.ts` carrying `Tenant.statusChangedAt` as the **single** alert trigger for `suspended`/`blocked` transitions. **No** direct fast path in `adminCustomerService.block()`.
  - **D8 (Option A):** Route both IP and domain blocklist listings through `raiseTeamAlert`; preserve `send.ip_blocklisted` / `send.domain_blocklisted` email templates; BR-26-safe external messaging-app text only.
  - **Q1 (Option A):** Seed `infrastructure.storage_capacity_bytes` as `null` (`Prisma.JsonNull`) in `prisma/seed/platform.seed.ts`; editable via platform settings; dashboard reports `unconfigured`; cron emits no alert using an assumed/fallback capacity.
  - **Q2 (Option A):** Trigger storage capacity alert at `>= 80%`; once-per-UTC-day dedupe using stable key `capacity:storage:YYYY-MM-DD`; safe against concurrent crons and retries.
  - **Q3 (Option A):** Keep `METRICS_TOKEN` optional in `env.ts`; when set, timing-safe Bearer match; when absent, token path fails closed while verified staff with `infrastructure.read` continues working; startup never depends on Prometheus.
  - **Q4 (Option B):** Preserve and carry current workspace changes into `feat/monitoring-alerts-infrastructure` (from fetched `origin/main`), with user intent to eventually publish them together with the branch (eventual publication NOT yet authorized). Previous recommendation to keep Billing stash unapplied has been removed.
- **Rejected proposals:**
  - D3 Option A/C (meetings/participants/queue depth in capacity alerts).
  - Q5 Option B (optional direct fast path in `adminCustomerService.block()`).
  - Q4 Option A (leaving workspace changes behind on `feat/send-usage-overage`).
- **Remaining blockers/details requiring user input (`IMPLEMENTATION_PLAN.md` §3.4):**
  - **B1:** `subscription.service.send-deferral.test.ts` depends on `feat/send-usage-overage` Billing implementation code that is absent from `origin/main` (carrying only the test file onto `origin/main` causes a `modify/delete` conflict AND guaranteed Jest test failures on the branch). Needs user direction between: (1) basing `feat/monitoring-alerts-infrastructure` on `feat/send-usage-overage` / waiting for its merge to `main`, (2) materializing the 400-line test file onto `origin/main`-based branch and explicitly accepting its failing tests until `send-usage-overage` merges, or (3) carrying the two clean Send files only while keeping `send-deferral-preserve` in stash for `feat/send-usage-overage`.
  - **B2:** Confirm keeping untracked local `.vscode/settings.json` (`{ "python.terminal.useEnvFile": true }`) untouched on disk and excluded from Git commits/pushes (Recommended A) vs tracking/publishing it (B).

## 6. Approvals and Restrictions
- **Explicitly approved:** Stage 1 discovery and planning-document updates only.
- **Unauthorized (strictly prohibited until separate explicit approval):**
  - Stage 2 implementation, editing any application/test/config/Postman code, or installing `prom-client`.
  - Any Git state-changing command (`git fetch`, `git pull`, `git checkout`, `git branch`, `git stash`, `git stash apply`, `git commit`, `git push`, `git merge`).
  - Any Prisma or database command (`prisma generate`, `prisma migrate`, `db:seed`, `db push`, live DB/Redis operations).

## 7. Git State
- **Current branch:** `feat/send-usage-overage` (tracking `origin/feat/send-usage-overage`)
- **HEAD commit:** `ecf1b00` (`feat(send): implement usage metering and overage billing`)
- **Remote `origin/main`:** `30ddf65` (`Merge pull request #77 from metasoftware-2030/feat/drive-share-links`)
- **Working-tree status (untouched by this task):**
  - Modified tracked files on `feat/send-usage-overage`:
    - `M src/modules/billing/subscriptions/subscription.service.send-deferral.test.ts` (`+93` lines; absent from `origin/main`; depends on `send-usage-overage` implementation absent from `origin/main`)
    - `M src/modules/send/events/event.repository.ts` (`+4/-1` lines; present and identical on `origin/main`)
    - `M src/modules/send/events/event.service.test.ts` (`+2/-1` lines; present and identical on `origin/main`)
  - Untracked workspace file: `?? .vscode/settings.json` (`{ "python.terminal.useEnvFile": true }`)
  - Stage 1 docs (under gitignored `AGENT/`): `AGENT/features/monitoring-alerts-infrastructure/IMPLEMENTATION_PLAN.md`, `AGENT/features/monitoring-alerts-infrastructure/HANDOFF.md`
- **Stashes:** 8 pre-existing stashes (`stash@{0}`..`stash@{7}`), untouched (no new stashes created).
- **Commit/push status:** Not committed or pushed.

## 8. Verification Results
- Read-only inspection commands executed:
  - `git ls-tree origin/main` & `git diff --stat HEAD origin/main` on `event.repository.ts`, `event.service.test.ts`, `subscription.service.send-deferral.test.ts`.
  - `git diff` on all 3 modified tracked files.
  - Read `.vscode/settings.json` and `.gitignore`.
- No build, lint, test, dependency install, Prisma, DB, or Git-mutating commands executed.

## 9. Blockers and Risks
- **B1 (Blocking for Q4=B execution on `origin/main`):** `subscription.service.send-deferral.test.ts` does not exist on `origin/main` AND imports/tests `send-usage-overage` Billing code (`C6`, `SEND_OVERAGE_UNPAID`, `renewal-invoice-supersede`) absent from `origin/main`. Applying it to an `origin/main`-based branch will both conflict (`modify/delete`) and fail Jest.
- **B2 (Hygiene for Q4=B):** `.vscode/settings.json` holds a local Python terminal setting (`python.terminal.useEnvFile: true`) unrelated to the TypeScript backend.
- **Technical monitoring risks (mitigated in plan):** `redisConnection` `maxRetriesPerRequest: null` hang (bounded timeout in `/ready`), legacy `notifications` PII in BullMQ `job.data` (ID-only sanitizer), 11 queues in `QUEUE_NAMES` (dynamic iteration), circular import hazard between `platform` and domain modules (composition-root DI + direct `db.staffUser` lookup).

## 10. Next Permitted Action
- **Stop and wait** for user review of `IMPLEMENTATION_PLAN.md` and `HANDOFF.md`, direction on `B1` and `B2`, and explicit authorization before starting Stage 2 or executing any Git operations.

## 11. Evidence and References
- Plan: `AGENT/features/monitoring-alerts-infrastructure/IMPLEMENTATION_PLAN.md`
- Verified workspace diffs: `src/modules/billing/subscriptions/subscription.service.send-deferral.test.ts` (lines 1–90, diff lines 305–400), `src/modules/send/events/event.repository.ts` (lines 435–445), `src/modules/send/events/event.service.test.ts` (lines 1440–1452), `.vscode/settings.json`, `.gitignore`.
- Verified schema/code: `prisma/schema/identity.prisma` (lines 103, 396–440), `src/core/auth/permissions.ts`, `src/core/auth/staff-auth.ts`, `src/core/events/events.ts`, `src/modules/identity/tenants/tenant-status.service.ts`, `src/modules/platform/settings/setting.service.ts`.

## 12. Handoff Notes
- `origin/main` (`30ddf65`) contains `feat/drive-share-links` updates in `src/apps/api.ts`, `src/apps/worker.ts`, `src/core/logger/logger.ts`, and `src/modules/storage/index.ts` not present on `feat/send-usage-overage`. Re-read those files after branching before editing them in Stage 2.
- `team_alerts` Prisma schema changes prepared in Stage 2 will require a separately approved Pre-PR Verification Gate to run `prisma migrate deploy` and `prisma generate`.

# Task Handoff — Monitoring, Readiness, Metrics, Failed Jobs, Team Alerts & Infrastructure (11.7)

**Last Updated:** 2026-12-07 21:52 +02:00
**Current Status:** Awaiting Approval (Stage 1 Plan Finalized with All Decisions D1–D8, Q1–Q5 & B1–B2 — Stage 2 & Git Execution NOT Approved)
**Current Workflow:** Stage 1
**Last Updated By:** Current task agent

## 1. Task Objective
- Implement readiness probe hardening (`GET /ready` with bounded timeouts and no `NODE_ENV=test` Redis skip), authorized `prom-client` metrics endpoint (`GET /metrics` with optional `METRICS_TOKEN` + staff `infrastructure.read`), failed-jobs listing & audited retry, unified Meta Software team alerts (`src/modules/platform/alerts/` + `src/integrations/messaging-app/` log fake) for all four `FR-ADM-04` causes (account suspended/blocked via outbox listener only, IP & domain blocklist listing, reconciliation mismatch, storage-only capacity `>= 80%` with `capacity:storage:YYYY-MM-DD` UTC daily dedupe), and Infrastructure screen `11.7` (`§16 Infrastructure`) respecting `Architecture §5` module boundaries and `BR-26` Egypt data residency.
- Plan path: `AGENT/features/monitoring-alerts-infrastructure/IMPLEMENTATION_PLAN.md`
- Implementation report: Not created yet (Stage 2)
- Review report: None

## 2. Current State
- Stage 1 planning documents (`IMPLEMENTATION_PLAN.md` and `HANDOFF.md`) are finalized with **all** decisions confirmed (`D1`–`D8`, `Q1`–`Q5`, `B1`–`B2`). Zero open planning questions remain.
- Last completed step: Recorded final **B1 — Option A** (base `feat/monitoring-alerts-infrastructure` on `feat/send-usage-overage`, not `origin/main`) and **B2** (user added `.vscode` to `.gitignore`; keep `.vscode/settings.json` unchanged on disk and never track/commit/publish; verify tracking status in future authorized Git inspection) in `IMPLEMENTATION_PLAN.md` and `HANDOFF.md` only, without executing any Git commands.
- Current approval boundary: **Hard stop at end of Stage 1.** Stage 2 implementation and Git execution are **NOT** approved yet. Eventual publication of `feat/monitoring-alerts-infrastructure` (including preserved workspace changes) is intended by the user but remains **unauthorized** until separate explicit approvals.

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
- User review of finalized `IMPLEMENTATION_PLAN.md` and `HANDOFF.md` and explicit Stage 2 / Git execution approval.
- Stage 2 (only after explicit approval): Verify `feat/send-usage-overage` locally/remotely + `.vscode` tracking status, execute backup/checksum/separate-stash preservation procedure, create `feat/monitoring-alerts-infrastructure` from `feat/send-usage-overage` (B1 Option A), re-apply preserved stashes without auto-resolving conflicts, install `prom-client`, implement approved plan, run permitted offline checks/tests, verify zero lost workspace changes, update Postman collection & docs, write `IMPLEMENTATION_REPORT.md` and `AGENT/PR/monitoring-alerts-infrastructure.md`.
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
  - **Q4 (Option B):** Preserve and carry current workspace changes into `feat/monitoring-alerts-infrastructure` (based on `feat/send-usage-overage` per **B1 — Option A**), with user intent to eventually publish them together with the branch (eventual publication NOT yet authorized).
  - **B1 (Option A):** Base `feat/monitoring-alerts-infrastructure` on `feat/send-usage-overage` (NOT `origin/main`) to keep the Billing implementation and `subscription.service.send-deferral.test.ts` together cleanly. Before any future branch creation, verify `feat/send-usage-overage` exists locally/remotely, inspect its latest commit and working-tree compatibility, confirm it is a suitable base, preserve all workspace changes using backup/checksum/diff/separate-stash procedures, and never auto-resolve conflicts or discard changes.
  - **B2 (`.vscode`):** User has added `.vscode` to `.gitignore`. Keep `.vscode/settings.json` unchanged on disk; never track, commit, or publish `.vscode` files. Because `.gitignore` does not untrack already-tracked files, verify `.vscode` tracking status during a future authorized Git inspection (no Git commands run now).
- **Rejected proposals:**
  - D3 Option A/C (meetings/participants/queue depth in capacity alerts).
  - Q5 Option B (optional direct fast path in `adminCustomerService.block()`).
  - Q4 Option A (leaving workspace changes behind on `feat/send-usage-overage`).
  - B1 Option 2/3 (basing `feat/monitoring-alerts-infrastructure` on `origin/main` despite `subscription.service.send-deferral.test.ts` depending on `feat/send-usage-overage`).
- **Remaining blockers/details requiring user input:** None. All planning questions (`D1`–`D8`, `Q1`–`Q5`, `B1`–`B2`) are resolved.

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
- **Working-tree status (last verified at 21:42; NO Git commands executed during 21:52 update):**
  - Modified tracked files previously observed on `feat/send-usage-overage`:
    - `M src/modules/billing/subscriptions/subscription.service.send-deferral.test.ts` (`+93` lines; compatible with `feat/send-usage-overage` base per B1 Option A)
    - `M src/modules/send/events/event.repository.ts` (`+4/-1` lines)
    - `M src/modules/send/events/event.service.test.ts` (`+2/-1` lines)
  - User-reported edit since 21:42 (unverified via Git per strict no-Git-command rule): `.gitignore` updated by user to add `.vscode`.
  - Local IDE file on disk: `.vscode/settings.json` (`{ "python.terminal.useEnvFile": true }`) — keep unchanged on disk; verify tracking status in future authorized Git inspection.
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
- **Pre-Stage-2 Git Verification Required (B1 & B2):**
  - Before creating `feat/monitoring-alerts-infrastructure` from `feat/send-usage-overage`, verify local/remote `feat/send-usage-overage` existence, latest commit, and working-tree compatibility (including the user's `.gitignore` update).
  - Verify `.vscode` tracking status (since `.gitignore` does not untrack already-tracked files) and ensure `.vscode/settings.json` stays unchanged on disk and never committed/published.
  - Because `feat/monitoring-alerts-infrastructure` will be based on `feat/send-usage-overage` rather than `origin/main` (`feat/drive-share-links`), `origin/main` commits from PR #77 will not be on this branch unless explicitly integrated later by the user.
- **Technical monitoring risks (mitigated in plan):** `redisConnection` `maxRetriesPerRequest: null` hang (bounded timeout in `/ready`), legacy `notifications` PII in BullMQ `job.data` (ID-only sanitizer), 11 queues in `QUEUE_NAMES` (dynamic iteration), circular import hazard between `platform` and domain modules (composition-root DI + direct `db.staffUser` lookup).

## 10. Next Permitted Action
- **Stop and wait** for explicit user approval to start Stage 2 and authorize the documented Git preparation steps (`feat/monitoring-alerts-infrastructure` from `feat/send-usage-overage`).
- Do not execute any Git operations, dependency installs, Prisma commands, or code changes until explicitly authorized.

## 11. Evidence and References
- Plan: `AGENT/features/monitoring-alerts-infrastructure/IMPLEMENTATION_PLAN.md`
- Verified workspace diffs: `src/modules/billing/subscriptions/subscription.service.send-deferral.test.ts` (lines 1–90, diff lines 305–400), `src/modules/send/events/event.repository.ts` (lines 435–445), `src/modules/send/events/event.service.test.ts` (lines 1440–1452), `.vscode/settings.json`, `.gitignore`.
- Verified schema/code: `prisma/schema/identity.prisma` (lines 103, 396–440), `src/core/auth/permissions.ts`, `src/core/auth/staff-auth.ts`, `src/core/events/events.ts`, `src/modules/identity/tenants/tenant-status.service.ts`, `src/modules/platform/settings/setting.service.ts`.

## 12. Handoff Notes
- Per **B1 — Option A**, `feat/monitoring-alerts-infrastructure` will be created from `feat/send-usage-overage` (NOT `origin/main`), so `origin/main` PR #77 (`feat/drive-share-links`) changes are not part of the base unless explicitly merged later by the user.
- User reported adding `.vscode` to `.gitignore`; verify exact working-tree diff and `.vscode` tracking status (`git ls-files .vscode`) during the first authorized Git inspection before branching.
- `team_alerts` Prisma schema changes prepared in Stage 2 will require a separately approved Pre-PR Verification Gate to run `prisma migrate deploy` and `prisma generate`.

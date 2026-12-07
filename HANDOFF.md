# Task Handoff — Monitoring, Readiness, Metrics, Failed Jobs, Team Alerts & Infrastructure (11.7)

**Last Updated:** 2026-12-07 16:28 +02:00
**Current Status:** Awaiting Approval
**Current Workflow:** Stage 1
**Last Updated By:** Current task agent

## 1. Task Objective
- Implement readiness probe hardening (`GET /ready` with bounded timeouts and no `NODE_ENV=test` Redis skip), authorized metrics endpoint (`src/core/monitoring/`), failed-jobs listing & audited retry, unified Meta Software team alerts (`src/modules/platform/alerts/` + `src/integrations/messaging-app/` log fake) for all four `FR-ADM-04` causes (account suspended/blocked, IP on blocklist, reconciliation mismatch, server capacity > 80%), and Infrastructure screen `11.7` (`§16 Infrastructure`) respecting `Architecture §5` module boundaries and `BR-26` Egypt data residency.
- Plan path: `AGENT/features/monitoring-alerts-infrastructure/IMPLEMENTATION_PLAN.md`
- Implementation report: Not created yet (Stage 2)
- Review report: None

## 2. Current State
- Stage 1 read-only discovery completed across BRD v1.8, Schema Lessons, Backend Architecture, `MailReal-Desktop-Complete.html` (screen `11.7`), `AGENT/project-context/`, Prisma schemas/seeds, and live source code.
- `IMPLEMENTATION_PLAN.md` saved with all 14 mandatory sections and 8 explicit decisions (`D1`–`D8`) requiring user confirmation.
- Last completed step: Saved Stage 1 `IMPLEMENTATION_PLAN.md` and `HANDOFF.md`.
- Current approval boundary: **Hard stop at end of Stage 1.** Waiting for explicit user confirmation on decisions `D1`–`D8`, explicit Stage 1 plan approval, exact new feature branch name, and instruction on handling the pre-existing uncommitted change on `feat/send-usage-overage`.

## 3. Completed Work
- Reviewed `AGENT/TASK_INSTRUCTIONS.md`, `.agents/skills/start-task/SKILL.md`, `AGENT/project-context/*`, `AGENT/foundation/brd_extracted.txt`, `AGENT/foundation/schema_lessons.txt`, `AGENT/foundation/architecture.txt`, and `AGENT/foundation/MailReal-Desktop-Complete.html` (screen `11.7`).
- Audited source code: `src/core/http/create-app.ts`, `src/core/queue/{queues,schedules,connection}.ts`, `src/core/monitoring/alert-sink.ts`, `src/core/auth/{staff-auth,permissions}.ts`, `src/core/logger/logger.ts`, `src/config/{env,constants}.ts`, `src/apps/{api,worker}.ts`, `src/modules/platform/*`, `src/modules/identity/tenants/tenant-status.service.ts`, `src/modules/identity/identity.public.ts`, `src/modules/billing/payments/reconciliation.service.ts`, `src/modules/billing/dunning/dunning.service.ts`, `src/modules/send/ip-pools/{blocklist.service,ip-pool.jobs,ip-pool.constants}.ts`, `src/modules/storage/{index,storage.jobs,pools/pool.service}.ts`, `src/modules/meetings/{index,admin-quality.routes,participants/participant.service}.ts`, `prisma/schema/{platform,storage,meetings}.prisma`, `prisma/seed/platform.seed.ts`, and `tests/integration/health.test.ts`.
- Created `AGENT/features/monitoring-alerts-infrastructure/IMPLEMENTATION_PLAN.md` and `AGENT/features/monitoring-alerts-infrastructure/HANDOFF.md` only. Zero application/schema/test/Git changes made.

## 4. Remaining Work
- Resolve decisions `D1`–`D8` with the user and obtain explicit Stage 1 approval + exact feature branch name.
- Stage 2: Create feature branch from fetched `origin/main` (preserving existing uncommitted user work), implement approved plan, run permitted offline checks/tests, update Postman collection & documentation, write `IMPLEMENTATION_REPORT.md` and `AGENT/PR/monitoring-alerts-infrastructure.md`.
- Pre-PR Verification Gate (optional, separate approval): `prisma migrate deploy`, `prisma generate`, `npm run db:seed`, and real MySQL/Redis integration tests.
- Stage 3 (separate approval + exact commit message): Git commit and push.
- Stage 4 (optional, separate approval): Live HTTP E2E verification.

## 5. Decisions and Questions
- **Confirmed user decisions:** None yet (Stage 1 just submitted).
- **Rejected proposals:** None.
- **Pending questions (documented in `IMPLEMENTATION_PLAN.md` §3.2):**
  - **D1:** Approve installing `prom-client` vs zero-dependency Prometheus formatter.
  - **D2:** Metrics endpoint path & authorization (`GET /metrics` with `METRICS_TOKEN` or staff token vs token-only vs `/admin/v1/metrics`).
  - **D3:** Server capacity (`> 80%`) scope (`storage_pools` + live `meetings`/`participants` in `platform_settings` vs storage-only vs + queue depth).
  - **D4:** Representation of `bandwidth` and `serverLoad` on screen 11.7 (`null` + `unavailableMetrics` vs omit vs single-node OS stats).
  - **D5:** Team alert email recipient routing (per-cause `staff_users` roles + optional `alerts.team_emails` setting vs setting-only vs `super_admin`-only).
  - **D6:** Staff RBAC (`infrastructure.read` for `super_admin`/`deliverability`/`support` + `infrastructure.queues.retry` for `super_admin` only vs `super_admin` for both).
  - **D7:** Account suspended/blocked trigger path (critical outbox listener on `identity.tenant_status_changed` + optional post-commit fast-path in `adminCustomerService.block` vs direct calls in every caller).
  - **D8:** Route both IP and domain blocklist listings in `handleBlocklistListed` through `raiseTeamAlert` vs IP-only.
  - **Git prerequisite:** Exact new feature branch name and how to preserve the pre-existing uncommitted change in `src/modules/billing/subscriptions/subscription.service.send-deferral.test.ts`.

## 6. Approvals and Restrictions
- **Explicitly approved:** Stage 1 discovery and planning only (via `/start-task`).
- **Unauthorized (strictly prohibited until separate explicit approval):**
  - Any Stage 2 code/schema/migration/seed/test/Postman edits or `npm install prom-client`.
  - Creating/switching Git branches, committing, or pushing.
  - Any Prisma DB commands (`prisma migrate`, `prisma generate`, `db:seed`, `db push`) or live DB/Redis operations.

## 7. Git State
- **Current branch:** `feat/send-usage-overage` (tracking `origin/feat/send-usage-overage`)
- **HEAD commit:** `ecf1b00` (`feat(send): implement usage metering and overage billing`)
- **Remote `origin/main`:** `30ddf65` (`Merge pull request #77 from metasoftware-2030/feat/drive-share-links`)
- **Working-tree status:**
  - Pre-existing modified tracked file (untouched by this task): `M src/modules/billing/subscriptions/subscription.service.send-deferral.test.ts`
  - New untracked Stage 1 docs created by this task: `AGENT/features/monitoring-alerts-infrastructure/IMPLEMENTATION_PLAN.md`, `AGENT/features/monitoring-alerts-infrastructure/HANDOFF.md`
- **Stashes:** 8 pre-existing stashes (`stash@{0}`..`stash@{7}`), untouched.
- **Commit/push status:** Not committed or pushed.

## 8. Verification Results
- Read-only inspection commands executed: `git status`, `git branch -a`, `git stash list`, `git log`, `git diff --stat HEAD origin/main`, file listings and source searches.
- No build, lint, test, migration, or Prisma generation commands executed (Stage 1 read-only restriction).

## 9. Blockers and Risks
- **Pre-existing uncommitted work on `feat/send-usage-overage`:** `src/modules/billing/subscriptions/subscription.service.send-deferral.test.ts` has uncommitted edits; switching to a new branch off `origin/main` without user guidance risks conflict or stray edits. Must be preserved cleanly before Stage 2 branch creation.
- **`redisConnection` has `maxRetriesPerRequest: null`:** Calling `redisConnection.ping()` without a timeout hangs forever when Redis is down; `/ready` MUST use a `Promise.race` timeout with `clearTimeout`.
- **Legacy BullMQ `job.data` contains PII on `notifications` queue:** Failed-jobs admin listing MUST sanitize `job.data` to ID-only keys so customer emails/phones/vars are never exposed.
- **Queue count is 11, not 10:** `src/core/queue/queues.ts` defines 11 queues (`kashier` and `meetings` included); code must iterate `Object.values(QUEUE_NAMES)`.
- **Circular dependency risk:** `identity`, `storage`, and `meetings` all import `platform/index.ts`; `platform` must NEVER import them (use DI in `src/apps/api.ts` and `src/apps/worker.ts` and direct `db.staffUser` lookup in `platform/alerts`).

## 10. Next Permitted Action
- Wait for the user's explicit responses on decisions `D1`–`D8`, explicit Stage 1 approval, exact new feature branch name, and guidance on the pre-existing uncommitted change on `feat/send-usage-overage`.
- If the user requests changes to the plan, update `IMPLEMENTATION_PLAN.md` (and this `HANDOFF.md`) and wait again.

## 11. Evidence and References
- Plan: `AGENT/features/monitoring-alerts-infrastructure/IMPLEMENTATION_PLAN.md`
- Key source files verified: `src/core/http/create-app.ts`, `src/core/queue/queues.ts`, `src/core/queue/connection.ts`, `src/core/monitoring/alert-sink.ts`, `src/modules/identity/tenants/tenant-status.service.ts`, `src/modules/billing/payments/reconciliation.service.ts`, `src/modules/send/ip-pools/ip-pool.jobs.ts`, `prisma/schema/platform.prisma`, `prisma/seed/platform.seed.ts`, `tests/integration/health.test.ts`.

## 12. Handoff Notes
- `origin/main` (`30ddf65`) contains `feat/drive-share-links` changes in `src/apps/api.ts`, `src/apps/worker.ts`, `src/core/logger/logger.ts`, and `src/modules/storage/index.ts` that are not on the currently checked-out `feat/send-usage-overage` branch. Re-read those 4 files after branching from `origin/main` at the start of Stage 2 before editing them.
- `team_alerts` Prisma schema changes prepared in Stage 2 will require a separately approved Pre-PR Verification Gate to run `prisma migrate deploy` and `prisma generate`.

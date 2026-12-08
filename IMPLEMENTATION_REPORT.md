# Implementation Report — Monitoring, Readiness, Metrics, Failed Jobs, Team Alerts & Infrastructure (11.7)

**Feature Folder:** `AGENT/features/monitoring-alerts-infrastructure/`
**Branch:** `feat/monitoring-alerts-infrastructure` (based on `feat/send-usage-overage` at `ecf1b006cf63c862d49b11aeaa1e50c569156075`)
**Stage:** Stage 2 — Implementation & Offline Verification Complete (Awaiting User Review; Pre-PR Verification Gate & Stage 3 NOT Authorized)
**Date:** 2026-12-08

---

## 1. Feature Overview

Implemented production readiness probing (`GET /ready`), protected Prometheus metrics exposition (`GET /metrics` via `prom-client`), BullMQ failed-jobs inspection with defensive ID-only PII sanitization and `super_admin` audited retry, unified two-channel Meta Software team alerts (`src/modules/platform/alerts/` + `src/integrations/messaging-app/` log fake) covering all four mandatory `FR-ADM-04` alert causes, and Staff Infrastructure screen `11.7 البنية التحتية` (`/admin/v1/infrastructure*`), strictly preserving modular-monolith boundaries (`Architecture §5`) and Egypt data residency (`BR-26` / `L-09`).

In accordance with explicitly approved **Q4=B**, **B1=Option A**, and **B2**, `feat/monitoring-alerts-infrastructure` was created from `feat/send-usage-overage` (`ecf1b00`) and cleanly carries over the preserved workspace edits (`src/modules/send/events/event.repository.ts`, `src/modules/send/events/event.service.test.ts`, `src/modules/billing/subscriptions/subscription.service.send-deferral.test.ts`, and `.gitignore`) with 100% verified SHA-256 byte identity while keeping `.vscode/settings.json` local and untracked.

---

## 2. Requirements Coverage

| Requirement / Decision | Coverage Summary | Status |
|---|---|---|
| **Architecture §17 / Readiness (`GET /ready`) + Guardrail 1** | Removed `NODE_ENV === "test"` Redis bypass; runs MySQL (`SELECT 1`) and Redis (`PING` -> `"PONG"`) in parallel with `READY_CHECK_TIMEOUT_MS` (default `2000ms`); fast-fails when `redisConnection.status` is not `"ready"`/`"wait"` and shares at most one in-flight `PING` promise so `maxRetriesPerRequest: null` never queues unbounded `PING`s; returns `503 { status: "unavailable", checks, failed }` without leaking driver error strings; `GET /health` remains `200`. | Implemented & unit/route tested |
| **Architecture §17 / Metrics (`GET /metrics`, D1=A, D2=A, Q3=A)** | Built with `prom-client` on a dedicated registry. Dual auth: timing-safe SHA-256 comparison against optional `METRICS_TOKEN` (fails closed when unset) OR `requireStaff` + `requireStaffCan("infrastructure.read")`. Rejects unauthenticated (`401`) and customer tokens / unauthorized staff (`403`). Tracks HTTP request count, latency histogram, and error count per normalized Express route pattern (`"unmatched"` for 404s) + `waiting`/`active`/`delayed`/`failed` gauges across all 11 BullMQ queues with zero PII (`BR-26`). | Implemented & unit/route tested |
| **Architecture §13 & `FR-ADM-02` / Failed Jobs & Retry (D6=A)** | `GET /admin/v1/infrastructure/queues/:queueName/failed` (`infrastructure.read`) lists failed jobs across any of the 11 queues with strict ID-only `sanitizeFailedJobData` projection. `POST .../failed/:jobId/retry` (`infrastructure.queues.retry`, `super_admin` only) invokes `job.retry("failed", { resetAttemptsMade: true })`, maps missing/non-failed states to `404 JOB_NOT_FOUND` / `409 JOB_NOT_FAILED`, and writes `audit_log` (`staff.failed_job_retried`, `actor_staff_id`). | Implemented & unit/route tested |
| **`FR-ADM-04`, `BR-26` (`L-09`), Architecture §13 & §14 / Unified Team Alerts + Guardrail 2 (D5=A)** | `raiseTeamAlert(...)` persists idempotent `team_alerts` rows (`UNIQUE(dedupe_key)`) and enqueues `team.alert` (`{ alertId }`, IDs only) post-commit on `notifications`. `processTeamAlertJob` delivers email (to active `staff_users` by cause-specific roles + optional `alerts.team_emails`, deduplicated) and BR-26 non-PII external text via `MessagingAppSender` (`LogMessagingAppSender` fake). Checkpoints `email_sent_at` and `messaging_app_sent_at` independently; on error, sets `status = 'failed'`, `failure_reason`, and `claimed_at = null` before rethrowing for immediate BullMQ retry. | Implemented & unit tested |
| **Cause 1 — Account Suspended / Blocked (D7=A, Q5=A)** | Single outbox-only path: `tenant-status.service.ts` includes `statusChangedAt` (`ISO 8601`) in `identity.tenant_status_changed`; critical listener in `platform.events.ts` (`worker.ts`) raises `account_suspended` / `account_blocked` (`super_admin`, `support`) deduplicated by `tenant-status:${tenantId}:${to}:${statusChangedAt}`. Zero fast path added to `adminCustomerService.block()`. | Implemented & unit tested |
| **Cause 2 — IP & Domain Blocklist Listing (D8=A + Guardrail 3)** | Migrated `handleBlocklistListed` in `src/modules/send/ip-pools/ip-pool.jobs.ts` onto `raiseTeamAlert` for both `ip` and `domain` targets (`super_admin`, `deliverability`), reusing `send.ip_blocklisted` / `send.domain_blocklisted` templates, resolving IP/domain text transiently in memory for internal Egypt email only, and keeping customer-facing `handleDomainSendBlocklisted` (`send.domain_blocklisted_owner`) completely untouched. | Implemented & unit tested |
| **Cause 3 — Reconciliation Mismatch (`ADM-FR-04`)** | `ReconciliationService.runForDate` calls `raiseTeamAlert` post-commit when `status === "mismatch"` (`super_admin`, `finance`, `dedupeKey: "reconciliation-mismatch:" + run.id`, counts/piasters/IDs only). | Implemented & unit tested |
| **Cause 4 — Storage Capacity `>= 80%` (`§19`, D3=B, Q1=A, Q2=A)** | Storage-only capacity check (`infrastructure-capacity-check` every 15 min on `maintenance`, `system_locks` single-runner). Evaluates `usedStorageBytes / configuredTotalStorageCapacityBytes * 100 >= thresholdPercent` (`80%`) using exact BigInt scaled arithmetic. Seeds `infrastructure.storage_capacity_bytes` as `null` (`Prisma.JsonNull`); never invents a fallback capacity (`unconfigured` / `invalid_config`); deduplicates once per UTC day via `capacity:storage:YYYY-MM-DD`; excludes meetings/participants/queues. | Implemented & unit tested |
| **BRD `§16` / Screen `11.7 البنية التحتية` (D4=A, D6=A)** | `GET /admin/v1/infrastructure` and `GET /admin/v1/infrastructure/alerts` return all 11 BullMQ queue counts, `failedJobsTotal`, `storage` totals (via `storage` module staff read), `liveMeetings` & quality summary (via `meetings` module staff read, display-only), `capacity` status, `latestAlerts`, and explicit `bandwidth: null`, `serverLoad: null`, `unavailableMetrics: ["bandwidth", "serverLoad"]`. | Implemented & unit/route tested |

---

## 3. Files Created/Modified

### Created Application, Schema & Migration Files
- `prisma/migrations/20261212120000_team_alerts/migration.sql` — Prepared SQL DDL for `team_alerts` (prepared only; not applied).
- `src/core/monitoring/metrics.ts` — `prom-client` registry, normalized route-pattern metric helpers, PII guard, and 11-queue BullMQ gauge collector.
- `src/core/monitoring/metrics.middleware.ts` — Express request duration/count/error instrumentation preserving matched route patterns across error unwinding.
- `src/core/monitoring/metrics.routes.ts` — `GET /metrics` router with dual `METRICS_TOKEN` (timing-safe) / staff `infrastructure.read` auth.
- `src/core/monitoring/failed-jobs.service.ts` — BullMQ 11-queue count collector, ID-only sanitized failed-job reader, and atomic failed-job retry service.
- `src/core/monitoring/index.ts` — Barrel exports for `src/core/monitoring/`.
- `src/integrations/messaging-app/messaging-app.interface.ts` — `MessagingAppSender` & `MessagingAppMessage` interface (`BR-26`).
- `src/integrations/messaging-app/log.messaging-app.ts` — `LogMessagingAppSender` fake adapter for dev/test.
- `src/integrations/messaging-app/index.ts` — Messaging-app provider factory (`MESSAGING_APP_PROVIDER=fake|real`).
- `src/modules/platform/alerts/team-alert.types.ts` — Team alert causes, severities, statuses, role-routing map, and DTO interfaces.
- `src/modules/platform/alerts/team-alert.repository.ts` — Parameterized `Prisma.sql` repository for `team_alerts`, active staff email lookup, and transient internal blocklist target resolution.
- `src/modules/platform/alerts/team-alert.service.ts` — `raiseTeamAlert(...)`, SHA-256 deduplication, post-commit job enqueue, and BR-26 external text builder.
- `src/modules/platform/alerts/team-alert.jobs.ts` — `processTeamAlertJob` two-channel idempotent delivery processor with immediate failure claim release.
- `src/modules/platform/alerts/capacity-check.service.ts` — Storage-only capacity status evaluator and `runInfrastructureCapacityCheck` single-runner cron handler.
- `src/modules/platform/admin/infrastructure.schemas.ts` — `.strict()` Zod validation schemas for `/admin/v1/infrastructure*`.
- `src/modules/platform/admin/infrastructure.service.ts` — Screen `11.7` service orchestrating DI-injected storage/meetings reads, queue counts, alerts, and audited job retries.
- `src/modules/platform/admin/infrastructure.controller.ts` — Express controllers for `/admin/v1/infrastructure*`.
- `src/modules/platform/admin/infrastructure.routes.ts` — Express router factory enforcing `requireStaff` and `requireStaffCan(...)`.

### Created Test Files
- `src/core/http/create-app.test.ts` — Readiness & liveness probe tests (timeouts, hanging fakes, disconnected fast-fail, single shared in-flight `PING`, `NODE_ENV=test` Redis check).
- `src/core/monitoring/metrics.test.ts` — Prometheus metrics exposition, route normalization, 11-queue gauges, zero-PII, and dual-auth tests.
- `src/core/monitoring/failed-jobs.service.test.ts` — Failed-jobs listing, PII stripping, retry reset, and `404`/`409` error mapping tests.
- `src/integrations/messaging-app/log.messaging-app.test.ts` — `LogMessagingAppSender` and provider selector tests.
- `src/modules/platform/alerts/team-alert.service.test.ts` — `raiseTeamAlert` deduplication and BR-26 external messaging-app non-PII tests.
- `src/modules/platform/alerts/team-alert.jobs.test.ts` — Two-channel delivery, duplicate-run no-op, partial-failure recovery, and `claimed_at = null` release tests.
- `src/modules/platform/alerts/capacity-check.service.test.ts` — Storage-only capacity threshold, `null`/missing/invalid fail-closed, UTC midnight dedupe rollover, and `system_locks` contention tests.
- `src/modules/platform/platform.events.test.ts` — Outbox listener tests for `identity.tenant_status_changed`.
- `src/modules/platform/admin/infrastructure.routes.test.ts` — Supertest route, validation, RBAC, and audit tests for `/admin/v1/infrastructure*`.
- `src/modules/meetings/meetings/meeting.infrastructure.test.ts` — Unit tests for `getInfrastructureLiveMeetings`.

### Modified Application, Config, Schema, Test & Postman Files
- `package.json`, `package-lock.json` — Added `prom-client@^15.1.3`.
- `src/config/env.ts`, `.env.example` — Added `READY_CHECK_TIMEOUT_MS`, optional `METRICS_TOKEN`, and `MESSAGING_APP_PROVIDER`.
- `src/core/auth/permissions.ts`, `src/core/auth/permissions.test.ts` — Added `infrastructure.read` and `infrastructure.queues.retry`.
- `src/core/errors/error-codes.ts`, `src/core/errors/messages.en.ts`, `src/core/errors/messages.ar.ts` — Added `QUEUE_NOT_FOUND`, `JOB_NOT_FOUND`, `JOB_NOT_FAILED`.
- `src/core/events/events.ts` — Added `statusChangedAt?: string` to `"identity.tenant_status_changed"`.
- `src/core/db/tenant-scope.ts` — Added `"TeamAlert"` to `PLATFORM_GLOBAL_MODELS`.
- `src/core/http/create-app.ts`, `tests/integration/health.test.ts` — Hardened `/ready`, wired `metricsMiddleware` and `/metrics`, updated health integration assertions.
- `src/core/logger/logger.ts` — Added `tenantId`, `userId`, `staffId`, and normalized `route` to `httpLogger.customProps`.
- `src/core/queue/schedules.ts` — Added `infrastructure-capacity-check` (`*/15 * * * *`) on `maintenance`.
- `prisma/schema/platform.prisma`, `prisma/README.md`, `prisma/seed/platform.seed.ts` — Added `TeamAlert` model, §30 constraint docs, 3 platform setting seeds, and 4 bilingual `team.alert.*` email templates.
- `src/modules/platform/settings/setting.schemas.ts`, `src/modules/platform/settings/setting.service.test.ts` — Registered and tested the 3 new platform settings keys.
- `src/modules/platform/platform.events.ts`, `src/modules/platform/index.ts` — Implemented `registerPlatformEventListeners()` and exported public platform alert symbols.
- `src/modules/identity/tenants/tenant-status.service.ts`, `src/modules/identity/tenants/tenant-status.service.test.ts` — Added `statusChangedAt` to emitted `identity.tenant_status_changed` outbox payload.
- `src/modules/send/ip-pools/ip-pool.jobs.ts`, `src/modules/send/ip-pools/ip-pool.jobs.test.ts` — Consolidated staff IP/domain blocklist alerts onto `raiseTeamAlert`, keeping `handleDomainSendBlocklisted` intact.
- `src/modules/billing/payments/reconciliation.service.ts`, `src/modules/billing/payments/reconciliation.service.test.ts` — Wired `raiseTeamAlert` on mismatch post-commit.
- `src/modules/storage/pools/pool.repository.ts`, `pool.repository.test.ts`, `pool.service.ts`, `pool.service.test.ts`, `src/modules/storage/index.ts` — Added `getInfrastructureStorageSummary()` + unit tests.
- `src/modules/meetings/meetings/meeting.repository.ts`, `meeting.service.ts`, `src/modules/meetings/index.ts` — Added `getInfrastructureLiveMeetings()`.
- `src/apps/api.ts`, `src/apps/worker.ts` — Wired `/admin/v1/infrastructure` routes, `team.alert` & `infrastructure-capacity-check` workers, and `registerPlatformEventListeners()`.
- `tests/setup/jest-env.ts` — Added `getJobCounts`, `getFailed`, `getFailedCount` to `MockQueue`.
- `docs/postman/Mail-Real all team.postman.json` — Updated `00 - Health & Diagnostics` (`/ready`, `/metrics`) and appended `42 - Admin Infrastructure & Monitoring (11.7)`.

### Preserved Pre-Existing Workspace Edits Carried Cleanly (Q4=B, B1=Option A, B2)
- `.gitignore` — Preserved user's `.vscode` ignore entry (`237` bytes, SHA-256 `7265BC70...`).
- `src/modules/send/events/event.repository.ts` — Preserved `{ maxWait: 15_000, timeout: 30_000 }` transaction options (`25916` bytes, SHA-256 `E2ADABD7...`).
- `src/modules/send/events/event.service.test.ts` — Preserved transaction-timeout unit assertion (`73857` bytes, SHA-256 `A47F9547...`).
- `src/modules/billing/subscriptions/subscription.service.send-deferral.test.ts` — Preserved `+93` lines of send-overage dunning/deferral tests (`20398` bytes, SHA-256 `A8F91F61...`).
- `.vscode/settings.json` — Unchanged on disk (`44` bytes, SHA-256 `77F1ADC2...`), confirmed untracked (`git ls-files .vscode` empty).

### Created/Updated AGENT Documentation Files (Gitignored `AGENT/`)
- `AGENT/api/testing/monitoring-alerts-infrastructure-api.md`
- `AGENT/project-context/API_ARCHITECTURE.md`
- `AGENT/project-context/BACKGROUND_JOBS_AND_EVENTS.md`
- `AGENT/project-context/MODULE_DEPENDENCIES.md`
- `AGENT/project-context/EXTERNAL_INTEGRATIONS.md`
- `AGENT/project-context/CONFIGURATION_REFERENCE.md`
- `AGENT/project-context/NOTIFICATIONS.md`
- `AGENT/PR/monitoring-alerts-infrastructure.md`
- `AGENT/features/monitoring-alerts-infrastructure/IMPLEMENTATION_PLAN.md`
- `AGENT/features/monitoring-alerts-infrastructure/IMPLEMENTATION_REPORT.md`
- `AGENT/features/monitoring-alerts-infrastructure/HANDOFF.md`

---

## 4. Architecture

- **Strict Acyclic Module Graph (`0` circular dependencies across `954` files):**
  - `src/core/monitoring/*` depends solely on `src/core/{queue,auth,errors,logger}` and `src/config/env.ts`.
  - `src/integrations/messaging-app/*` depends solely on `src/core/logger` and `src/config/env.ts`.
  - `src/modules/platform/alerts/*` sits inside `platform` (the lowest module per `Architecture §5`) and never imports `identity`, `billing`, `send`, `storage`, or `meetings`.
  - Domain callers (`billing/payments/reconciliation.service.ts`, `send/ip-pools/ip-pool.jobs.ts`) import `raiseTeamAlert` strictly downward from `src/modules/platform/index.ts`.
  - `identity` emits `identity.tenant_status_changed` via the transactional outbox (`tenant-status.service.ts`), consumed asynchronously by `registerPlatformEventListeners()` in `src/modules/platform/platform.events.ts` (`worker.ts`).
  - `storage` (`getInfrastructureStorageSummary`) and `meetings` (`getInfrastructureLiveMeetings`) query only their own tables (`storage_pools`, and `meetings` + `meeting_participants` + `meeting_quality_stats`) and are injected via dependency injection at `src/apps/api.ts` and `src/apps/worker.ts`.
  - `src/modules/platform/admin/infrastructure.routes.ts` is mounted directly in `src/apps/api.ts` (not re-exported from `src/modules/platform/index.ts`), matching `admin.routes.ts`, `overview.routes.ts`, and `support.routes.ts` so `auditService` usage never introduces an `identity <-> platform` import cycle.

---

## 5. Database Changes

### Prepared Source Files (NOT Executed Against Any Database)
1. **Prisma Schema (`prisma/schema/platform.prisma`):**
   - Added `TeamAlertCause` (`account_suspended`, `account_blocked`, `ip_blocklisted`, `domain_blocklisted`, `reconciliation_mismatch`, `capacity_threshold_exceeded`), `TeamAlertSeverity` (`warning`, `critical`), `TeamAlertStatus` (`queued`, `sending`, `sent`, `failed`), and `TeamAlert` (`@@map("team_alerts")`).
2. **Migration SQL (`prisma/migrations/20261212120000_team_alerts/migration.sql` & `prisma/README.md` §30):**
   - Creates `team_alerts` (`utf8mb4_0900_ai_ci`) with `PRIMARY KEY (id)`, `UNIQUE INDEX team_alerts_dedupe_key_uq (dedupe_key)`, composite indexes `team_alerts_created_id_idx (created_at, id)`, `team_alerts_cause_created_idx (cause, created_at)`, `team_alerts_status_created_idx (status, created_at)`, and three MySQL `CHECK` constraints (`team_alerts_attempts_chk`, `team_alerts_dedupe_key_format_chk`, `team_alerts_recipient_roles_array_chk`).
3. **Seed Source (`prisma/seed/platform.seed.ts`):**
   - Added idempotent `platformSetting.upsert` entries (`update: {}`) for `infrastructure.storage_capacity_bytes` (`Prisma.JsonNull`), `infrastructure.capacity_threshold_percent` (`80`), and `alerts.team_emails` (`[]`), plus bilingual `ar`/`en` email templates (`team.alert.account_suspended`, `team.alert.account_blocked`, `team.alert.reconciliation_mismatch`, `team.alert.capacity_threshold`).

### Executed Database Operations
- **None (`0`).** No `prisma migrate`, `prisma generate`, `npm run db:seed`, or `prisma db push` command was executed during Stage 1 or Stage 2.

---

## 6. Endpoints

| Method | Full Mounted Path | Auth & Permission | Summary |
|---|---|---|---|
| `GET` | `/ready` | Public | Parallel bounded MySQL + Redis readiness probe (`200` or `503` naming failed dependency(ies)). |
| `GET` | `/metrics` | Timing-safe `Bearer <METRICS_TOKEN>` OR `requireStaff` + `requireStaffCan("infrastructure.read")` | Prometheus `0.0.4` metrics for HTTP routes and all 11 BullMQ queues (zero PII). |
| `GET` | `/admin/v1/infrastructure` | `requireStaff` + `requireStaffCan("infrastructure.read")` | Screen `11.7` composite overview (queues, storage, capacity, live meetings, latest alerts, `bandwidth: null`, `serverLoad: null`, `unavailableMetrics`). |
| `GET` | `/admin/v1/infrastructure/alerts` | `requireStaff` + `requireStaffCan("infrastructure.read")` | Cursor-paginated `team_alerts` history (`?limit&cursor&cause`). |
| `GET` | `/admin/v1/infrastructure/queues/:queueName/failed` | `requireStaff` + `requireStaffCan("infrastructure.read")` | Offset-paginated failed BullMQ jobs with ID-only sanitized `data` (`?limit&offset`). |
| `POST` | `/admin/v1/infrastructure/queues/:queueName/failed/:jobId/retry` | `requireStaff` + `requireStaffCan("infrastructure.queues.retry")` (`super_admin` only) | Retries a failed BullMQ job (`resetAttemptsMade: true`) and records `audit_log` (`staff.failed_job_retried`). |

Full HTTP contracts, headers, query/path rules, and error payloads are documented in:
- `AGENT/api/testing/monitoring-alerts-infrastructure-api.md`
- `AGENT/PR/monitoring-alerts-infrastructure.md` (§3)
- `docs/postman/Mail-Real all team.postman.json` (folders `00 - Health & Diagnostics` and `42 - Admin Infrastructure & Monitoring (11.7)`, validated via `JSON.parse`)

---

## 7. Code Reuse

- **Express & Security Middleware:** `createApp`, `requireStaff`, `requireStaffCan`, `STAFF_PERMISSIONS_MATRIX`, `validate`, `requireAllowedOriginForCookieAuth`, `errorHandler`.
- **Queues, Schedules & Events:** `QUEUE_NAMES`, `queues`, `getQueue`, `SCHEDULED_JOBS`, `outbox.enqueue`, `eventBus.subscribeCritical`.
- **Settings, Templates, Email & Logging:** `getSetting`, `platformSettingValueSchemas`, `renderTemplate`, `emailSender`, `logger`, `httpLogger`, `logNotification`, `alertSink`.
- **Audit:** `auditService.record` (`FR-ADM-02`).
- **Existing Templates Preserved & Reused:** `send.ip_blocklisted`, `send.domain_blocklisted`, and customer-facing `send.domain_blocklisted_owner`.

---

## 8. Security and Concurrency

- **Fail-Closed Dual Auth on `GET /metrics` (`D2=A`, `Q3=A`):** Static token verification hashes both `METRICS_TOKEN` and the supplied Bearer token with SHA-256 before `crypto.timingSafeEqual` so neither token length nor content leaks via timing. When `METRICS_TOKEN` is unset, the static-token branch fails closed (`false`) and delegates to `requireStaff` + `requireStaffCan("infrastructure.read")`.
- **Staff RBAC & Customer Token Rejection (`D6=A`):** Customer JWTs receive `403 FORBIDDEN` on `/metrics` and all `/admin/v1/infrastructure*` routes; unauthenticated requests receive `401 UNAUTHORIZED`; `finance` and `sales` receive `403` on reads; all non-`super_admin` roles receive `403` on job retry.
- **BR-26 External Data Minimization (`§37.1`, `L-09`, `D8=A`):** `buildExternalMessagingAlertText` formats strictly allowlisted operational fields (cause, severity, counts, percentages, timestamps, `listName`, opaque UUIDs). Customer domain names, customer names, emails, phones, and message content are never stored in `team_alerts.details` and never transmitted to `MessagingAppSender`.
- **Defensive Failed-Job Payload Sanitization:** `sanitizeFailedJobData` projects allowlisted ID/scalar keys (`*Id`, `*Ids`, `task`, `kind`, `type`, `action`, `queue`, `version`, `month`, `date`, `threshold`, `count`, `status`, `attempt`) and drops email-shaped strings and PII/secret keys (`destination`, `vars`, `contactName`, `email`, `phone`, `token`, `secret`, `password`, `html`, `text`, `body`, `raw`).
- **Readiness Offline-Queue Protection (Guardrail 1):** `runSharedRedisPing()` rejects immediately when `redisConnection.status` is disconnected/reconnecting and deduplicates concurrent probes onto at most one in-flight `PING` promise.
- **Crash-Safe Two-Channel Alert Delivery & Immediate Retry Release (Guardrail 2):** `UNIQUE(dedupe_key)` prevents duplicate alert rows; deterministic `jobId: "team-alert-" + alert.id` deduplicates BullMQ enqueues; atomic conditional claim lease + independent `email_sent_at` / `messaging_app_sent_at` timestamps prevent duplicate sends on partial retry; `releaseFailedClaim` clears `claimed_at = NULL` with `status = 'failed'` before rethrowing so BullMQ exponential-backoff retries reclaim immediately.
- **Locking (`L1` → `L8` & `system_locks`):** Zero `L1`–`L8` customer entity locks are acquired by monitoring/infrastructure paths; `runInfrastructureCapacityCheck` uses `SELECT name FROM system_locks WHERE name = 'infrastructure_capacity_check' FOR UPDATE NOWAIT` to prevent overlapping cron runs across worker replicas.

---

## 9. Testing Results

### Executed & Passed (Offline Stage 2 Verification)

| Command | Result | Details |
|---|---|---|
| `npx prisma validate` | **PASSED** | `The schemas at prisma\schema are valid` (exit code `0`). |
| `npm run check:circular` | **PASSED** | `Processed 954 files — No circular dependency found!` (`0` cycles, exit code `0`). |
| `npm run typecheck` (`tsc --noEmit`) | **PASSED** | `0` TypeScript errors across the entire project (exit code `0`). |
| `npm run lint` (`eslint .`) | **PASSED** | `0` errors, `10` pre-existing `no-console` warnings in untouched `tools/staff-bootstrap.ts` (exit code `0`). |
| `npm test -- --runInBand` (20 targeted + staff-read + preserved Send & Billing suites) | **PASSED** | **`20 passed, 20 total` suites; `388 passed, 388 total` tests (`0 failed`, `0 todo`)** in `51.702s` (`task-368`). |
| Additional regression Jest suites (`mail.jobs.test.ts`, plus earlier 22-suite run `task-307` including `overview.routes.test.ts` / `admin.routes.test.ts`) | **PASSED** | `mail.jobs.test.ts` passed (`task-311`); earlier 22-suite verification (`task-307`) passed `22/22` suites (`416/416` tests). |
| Postman JSON validation (`JSON.parse`) | **PASSED** | `docs/postman/Mail-Real all team.postman.json` parsed cleanly (`42` folders, `23` collection variables, `LF` line endings preserved). |

**Exact 20 suites in final `--runInBand` verification (`task-368`, `388/388` passed):**
1. `src/core/http/create-app.test.ts`
2. `tests/integration/health.test.ts`
3. `src/core/monitoring/metrics.test.ts`
4. `src/core/monitoring/failed-jobs.service.test.ts`
5. `src/core/auth/permissions.test.ts`
6. `src/integrations/messaging-app/log.messaging-app.test.ts`
7. `src/modules/platform/alerts/team-alert.service.test.ts`
8. `src/modules/platform/alerts/team-alert.jobs.test.ts`
9. `src/modules/platform/alerts/capacity-check.service.test.ts`
10. `src/modules/platform/platform.events.test.ts`
11. `src/modules/platform/settings/setting.service.test.ts`
12. `src/modules/platform/admin/infrastructure.routes.test.ts`
13. `src/modules/identity/tenants/tenant-status.service.test.ts`
14. `src/modules/send/ip-pools/ip-pool.jobs.test.ts`
15. `src/modules/billing/payments/reconciliation.service.test.ts`
16. `src/modules/storage/pools/pool.repository.test.ts`
17. `src/modules/storage/pools/pool.service.test.ts`
18. `src/modules/meetings/meetings/meeting.infrastructure.test.ts`
19. `src/modules/send/events/event.service.test.ts` *(preserved workspace edit)*
20. `src/modules/billing/subscriptions/subscription.service.send-deferral.test.ts` *(preserved workspace edit)*

### Executed & Failed (Out-of-Scope Pre-Existing Wall-Clock Test Issue)
- `src/modules/meetings/meetings/meeting.service.test.ts` (untouched file, run during extra exploratory regression sweep `task-311`): `45 passed, 2 failed` out of `47` tests (`PATCH time change re-sends to every existing invitee with the new sequence jobId` at line `411` and `PATCH time change counts every re-send toward the daily invite cap` at line `478`). Both pre-existing tests hardcode `startsAt: "2026-12-01T09:00:00.000Z"` without mocking the system clock; because today is `2026-12-08`, `assertNotInThePast` throws `MEETING_IN_THE_PAST` (`422`). Left untouched to avoid unapproved out-of-scope edits; our new meetings staff read (`getInfrastructureLiveMeetings`) is tested and passing in `src/modules/meetings/meetings/meeting.infrastructure.test.ts`.

### Blocked / Not Executed in Stage 2 (Unverified Against Live MySQL & Real Redis)
- `npx prisma migrate deploy` (applying `20261212120000_team_alerts/migration.sql` and verifying live MySQL `CHECK` constraints and raw SQL queries against real MySQL 8) — **Not executed** (forbidden in Stage 2 without separate Pre-PR Verification Gate approval).
- `npx prisma generate` — **Not executed** (forbidden in Stage 2 without separate Pre-PR Verification Gate approval).
- `npm run db:seed` — **Not executed** (forbidden in Stage 2 without separate Pre-PR Verification Gate approval).
- `npm run test:integration:real` & live Redis/BullMQ 5-attempt failure + retry & stopping real Redis against `GET /ready` — **Not executed** (mocked/in-memory unit & Supertest suites do not substitute for real MySQL/Redis integration proof; requires separate Pre-PR Verification Gate or Stage 4 approval).

---

## 10. Pre-PR Verification Gate

- **Gate Status:** **Not requested, not approved, and not executed.**
- **Authorized Targets / Commands:** None yet.
- **Executed Operations:** Zero (`0`) database migrations, zero (`0`) `prisma generate` runs, zero (`0`) seed executions, and zero (`0`) live DB/Redis integration test runs were performed.
- **Recommended Pre-PR Verification Gate Scope (If User Chooses to Authorize Next):**
  1. Target non-production local/test MySQL + test Redis only.
  2. Run `npx prisma migrate deploy`, `npx prisma generate`, `npm run db:seed`, `npm run typecheck`, and real MySQL/Redis integration verification for `team_alerts`, `/ready`, `/metrics`, and failed-job retry, followed by deterministic test-row cleanup.

---

## 11. Unresolved Issues

1. **Pending Pre-PR Verification Gate (DB Migration, `prisma generate`, Seed & Live MySQL/Redis Proof):** `20261212120000_team_alerts/migration.sql` and `platform.seed.ts` additions are prepared in source only and require an explicitly authorized Pre-PR Verification Gate (or release deployment) to verify against live MySQL 8 and real Redis.
2. **Concrete External Messaging-App Provider (`MESSAGING_APP_PROVIDER=real`):** Per `Architecture §14` and `IMPLEMENTATION_PLAN.md` §1.2.4, `LogMessagingAppSender` (`fake`) is implemented for local/test environments while `real` fails closed until operations selects the concrete Egypt-compliant messaging channel.
3. **Out-of-Scope Pre-Existing Wall-Clock Failure in Untouched `meeting.service.test.ts`:** Lines `411` and `478` of untouched `src/modules/meetings/meetings/meeting.service.test.ts` hardcode `"2026-12-01T09:00:00.000Z"` as a future date without freezing `Date`, failing whenever run after `2026-12-01`. Left untouched per scope rules.
4. **Remote `origin/main` Advancement Awareness (`B1=Option A`):** During authorized `git fetch origin`, `origin/main` advanced `30ddf65..a6636aa` while `feat/send-usage-overage` remained at `ecf1b006cf63c862d49b11aeaa1e50c569156075`. Per confirmed `B1=Option A`, `feat/monitoring-alerts-infrastructure` is based on `feat/send-usage-overage` (`ecf1b00`) and was **not** merged or rebased onto `origin/main`.

---

## 12. Final Status

- **Stage 2 Implementation & Offline Verification:** **Complete.**
- All approved Stage 2 code, tests, guardrails, Postman updates (`JSON.parse` verified), project-context updates, API test documentation, PR description, implementation report, and handoff document are complete, and all 5 pre-existing workspace files match their pre-branch SHA-256 checksums byte-for-byte.
- **Current Hard Stop:** Stopped before any Pre-PR Verification Gate DB/Prisma operation and before any Stage 3 `git commit` / `git push`.

---

## 13. Questions & Answers

| ID / Topic | Question Raised | Confirmed Answer / Decision & Source | Impact on Plan, Scope & Implementation |
|---|---|---|---|
| **D1** (Metrics library) | Use `prom-client` (Option A) or hand-rolled text exposition (Option B)? | **Confirmed Option A (`prom-client`)** by user in Stage 1 & Stage 2 approval (rejected Option B). | Installed `prom-client@^15.1.3` in Stage 2 and built `src/core/monitoring/metrics.ts` using a dedicated `Registry`, `Counter`, `Histogram`, and `Gauge`. |
| **D2** (`GET /metrics` auth) | Protect `GET /metrics` with dual `METRICS_TOKEN` Bearer + staff `infrastructure.read` (Option A), token-only (Option B), or internal port (Option C)? | **Confirmed Option A** by user (rejected public access and single-path options). | Implemented `metricsAuthMiddleware` (`metrics.routes.ts`) accepting timing-safe `Bearer <METRICS_TOKEN>` OR `requireStaff` + `requireStaffCan("infrastructure.read")`; `401` unauthenticated, `403` customer JWT / unauthorized staff. |
| **Q3** (`METRICS_TOKEN` optionality) | Keep `METRICS_TOKEN` optional in `env.ts` with fail-closed static-token auth when unset (Option A) or require at startup (Option B)? | **Confirmed Option A** by user (rejected Option B). | Made `METRICS_TOKEN` optional (`min(16)` when non-empty; `""` normalized to `undefined`); API/Worker startup never depends on Prometheus being configured; unset token fails closed while staff auth still works. |
| **D3** (80% capacity scope) | Include meetings/participants/queue depth (Option A/C) or monitor **storage capacity only** (Option B)? | **Confirmed Option B (storage capacity only)** by user (explicitly rejected Options A & C). | `capacity-check.service.ts` evaluates `usedStorageBytes / configuredTotalStorageCapacityBytes * 100 >= thresholdPercent` only; live meetings remain display-only on screen `11.7`. |
| **Q1** (Initial storage capacity setting) | Seed `infrastructure.storage_capacity_bytes` as `null` (`Prisma.JsonNull`) with `unconfigured` status and zero invented fallbacks (Option A) or seed a default byte constant (Option B)? | **Confirmed Option A** by user (rejected Option B). | Seeded `infrastructure.storage_capacity_bytes` as `Prisma.JsonNull`; `GET /admin/v1/infrastructure` reports `status: "unconfigured"` (`invalid_config` if corrupted) and cron logs `warn`/`error` while emitting zero false alerts. |
| **Q2** (Capacity threshold & dedupe window) | Trigger at `>= 80%` with once-per-UTC-day dedupe key `capacity:storage:YYYY-MM-DD` (Option A)? | **Confirmed Option A** by user. | Implemented exact BigInt scaled comparison (`usedBytes * 10_000n >= totalBytes * thresholdScaled`) and daily UTC key `capacity:storage:${utcDate}` + `system_locks` single-runner lock. |
| **D4** (Unavailable host metrics on 11.7) | Return explicit `bandwidth: null`, `serverLoad: null`, `unavailableMetrics: ["bandwidth", "serverLoad"]` (Option A) or substitute Node `os.loadavg()` (Option B)? | **Confirmed Option A** by user (rejected Option B). | `AdminInfrastructureService.getOverview()` returns `bandwidth: null`, `serverLoad: null`, and `unavailableMetrics: ["bandwidth", "serverLoad"]`. |
| **D5** (Alert email recipient routing) | Route by cause-specific active `staff_users` roles + optional `alerts.team_emails` setting (Option A)? | **Confirmed Option A** by user. | Implemented `TEAM_ALERT_CAUSE_ROLES` (`super_admin` + `support` / `deliverability` / `finance`) + `alerts.team_emails` in `platform_settings` with case-insensitive email deduplication. |
| **D6** (Staff RBAC actions) | Add `infrastructure.read` (`super_admin`, `deliverability`, `support`) and `infrastructure.queues.retry` (`super_admin` only) (Option A)? | **Confirmed Option A** by user. | Added both actions to `src/core/auth/permissions.ts` (`25` total actions) and enforced on `/metrics` and `/admin/v1/infrastructure*`. |
| **D7 & Q5** (Account suspended/blocked trigger path) | Use critical outbox listener on `identity.tenant_status_changed` carrying `statusChangedAt` as the **single** trigger (D7=A, Q5=A) or also add a direct fast path in `adminCustomerService.block()` (Q5 Option B)? | **Confirmed D7=A & Q5=A (outbox-only single path)** by user (explicitly rejected Q5 Option B fast path). | Added `statusChangedAt` to `tenant-status.service.ts` outbox payload and registered critical listener in `platform.events.ts` (`worker.ts`); left `adminCustomerService.block()` untouched. |
| **D8 + Guardrail 3** (Blocklist alerts & customer notifications) | Consolidate staff IP + domain blocklist alerts in `handleBlocklistListed` onto `raiseTeamAlert` while keeping customer `handleDomainSendBlocklisted` (`send.domain_blocklisted_owner`) intact and external messaging text BR-26 non-PII (Option A)? | **Confirmed D8=A + Stage 2 Guardrail 3** by user. | Migrated only `handleBlocklistListed` onto `raiseTeamAlert`, kept `handleDomainSendBlocklisted` untouched, and kept customer domain names out of `team_alerts.details` and external messaging text. |
| **Q4 & B1** (Dirty workspace & branch base) | Leave dirty workspace edits behind (Q4=A) or carry them onto `feat/monitoring-alerts-infrastructure` (Q4=B), and base on `feat/send-usage-overage` (B1 Option A) vs `origin/main` (B1 Options 2/3)? | **Confirmed Q4=B & B1=Option A** by user (rejected Q4=A and `origin/main` bases because `subscription.service.send-deferral.test.ts` depends on `feat/send-usage-overage` Billing code). | Verified `feat/send-usage-overage` (`ecf1b00`), backed up checksums/patches, created `feat/monitoring-alerts-infrastructure` from `feat/send-usage-overage`, re-applied named stashes cleanly, and verified 100% SHA-256 byte identity. |
| **B2** (`.vscode/settings.json`) | How to handle local `.vscode/settings.json`? | **Confirmed B2** by user (user added `.vscode` to `.gitignore`; keep `.vscode/settings.json` local, unchanged, and untracked). | Verified `git ls-files .vscode` is empty, preserved `.gitignore` and `.vscode/settings.json` byte-for-byte, and confirmed `.vscode` remains untracked. |
| **Stage 2 Guardrails 1 & 2** | Prevent `/ready` unbounded Redis offline queue (`maxRetriesPerRequest: null`) and clear `claimed_at = null` on `processTeamAlertJob` failure for immediate BullMQ retry? | **Confirmed mandatory guardrails** in user's Stage 2 authorization prompt. | Implemented `runSharedRedisPing()` + disconnected status fast-fail in `create-app.ts` and `releaseFailedClaim` (`status = 'failed'`, `failure_reason`, `claimed_at = NULL`) in `team-alert.jobs.ts`, both verified with dedicated unit tests. |
| **Pending Questions** | Any remaining open questions? | **None.** | All planning and Stage 2 implementation questions are resolved. |

---

## 14. Problems Encountered & Resolutions

### Problem 1: Branch-Base Incompatibility for Preserved `subscription.service.send-deferral.test.ts`
1. **What the problem was:** Carrying the dirty workspace edit in `src/modules/billing/subscriptions/subscription.service.send-deferral.test.ts` (`+93` lines) onto a branch created from `origin/main` would trigger a Git `modify/delete` conflict and fail Jest compilation/execution.
2. **How and when discovered:** Discovered during Stage 1 read-only workspace forensic audit (`git ls-tree origin/main` & `git diff HEAD origin/main`).
3. **Root cause:** `subscription.service.send-deferral.test.ts` and the Billing `send-usage-overage` implementation it tests (`SEND_OVERAGE_UNPAID`, `renewal-invoice-supersede.ts`) exist on `feat/send-usage-overage` (`ecf1b00`) and had not yet been merged into `origin/main`.
4. **Solution implemented:** Surfaced Blocker `B1` in Stage 1; per user-confirmed `B1 = Option A`, created `feat/monitoring-alerts-infrastructure` from verified `feat/send-usage-overage` (`ecf1b00`) instead of `origin/main` and carried all preserved stashes cleanly without conflict.
5. **Affected files/modules:** Git branch base; `src/modules/billing/subscriptions/subscription.service.send-deferral.test.ts`.
6. **Verification:** `subscription.service.send-deferral.test.ts` applied with zero conflicts, matched pre-branch SHA-256 `A8F91F61931E6468D3C49E6503683F80A172BC0FF29D76C603FF5EC1D79D4DCB` (`20398` bytes), and passed 100% in Jest (`task-368`). *(Status: Implemented fix / approved branch-base decision.)*

### Problem 2: Windows Terminal Sandbox Network & `.git` Lock Restrictions During Git Prep and `npm install`
1. **What the problem was:** `git ls-remote`, `git fetch origin`, `git stash push`, `git checkout -b`, `git stash apply`, and `npm install prom-client` failed or hung inside the default Windows sandbox (`Could not resolve host: github.com`, `Permission denied` on `.git/FETCH_HEAD` / `.git/index.lock`, and npm registry connection hang in `task-76`).
2. **How and when discovered:** Discovered at the start of Stage 2 during authorized Git pre-flight and `prom-client` installation.
3. **Root cause:** Standard sandbox mode blocks outbound network access (`github.com`, `registry.npmjs.org`) and restricts `.git/` lock/ref mutations on Windows.
4. **Solution implemented:** Cancelled hung `task-76` and ran only those specific Git ref-mutating/remote commands and `npm install prom-client` with `BypassSandbox: true`, while executing all file processing, `prisma validate`, `check:circular`, `typecheck`, `lint`, Jest suites, and Postman validation inside the standard sandbox (`BypassSandbox: false`).
5. **Affected files/modules:** `.git/` branch & stash refs, `package.json`, `package-lock.json`.
6. **Verification:** Branch `feat/monitoring-alerts-infrastructure` created at `ecf1b00`, `prom-client@^15.1.3` installed cleanly (with `@prisma/client` postinstall skipped by npm `allowScripts`, ensuring zero unauthorized `prisma generate`), and all offline checks passed in sandbox (`task-367`, `task-368`). *(Status: Implemented resolution.)*

### Problem 3: PowerShell `{n}` Parsing & `core.autocrlf` Line-Ending Shift on `git stash apply`
1. **What the problem was:** Unquoted `git stash apply stash@{2}` failed in Windows PowerShell 5.1 (`error: unknown switch 'e'`), and after quoting `'stash@{2}'`, Git's `core.autocrlf` converted `src/modules/send/events/event.repository.ts` from `LF` (`25916` bytes) to `CRLF` (`26575` bytes), causing a checksum mismatch against the pre-branch baseline.
2. **How and when discovered:** Discovered immediately during Step 1.3 post-stash SHA-256 verification against `scratch/pre-branch-backup/checksums.json`.
3. **Root cause:** PowerShell interprets unquoted `{2}` as a script block/token, and Git on Windows rewrote working-tree line endings when applying the stash entry.
4. **Solution implemented:** Quoted stash identifiers (`'stash@{2}'`, `'stash@{1}'`, `'stash@{0}'`) and restored the exact raw bytes of `event.repository.ts` from `scratch/pre-branch-backup/src/modules/send/events/event.repository.ts`. Kept all 11 stashes untouched (`stash@{0}`..`stash@{10}`).
5. **Affected files/modules:** `src/modules/send/events/event.repository.ts`.
6. **Verification:** Re-ran `Get-FileHash -Algorithm SHA256` across all 5 pre-existing workspace files; every file matched `checksums.json` 100% (`event.repository.ts` = `25916` bytes, `E2ADABD7873FC3E620041ABA4BAF8BCD4A0E6326FB28038DE6C41210802A5E56`). *(Status: Implemented fix.)*

### Problem 4: Typing `team_alerts` Persistence Without Running Forbidden `prisma generate`
1. **What the problem was:** `prisma generate` is strictly prohibited in Stage 2, meaning `@prisma/client` in `node_modules` does not yet expose generated `db.teamAlert` delegates or `TeamAlert` TypeScript types.
2. **How and when discovered:** Anticipated in Stage 1 (§7.2) and addressed during Stage 2 repository implementation.
3. **Root cause:** Stage 2 hard gate forbids running `prisma generate` until an explicitly authorized Pre-PR Verification Gate.
4. **Solution implemented:** Defined domain types in `src/modules/platform/alerts/team-alert.types.ts` and implemented `PrismaTeamAlertRepository` (`team-alert.repository.ts`) using parameterized `Prisma.sql` (`$executeRaw` / `$queryRaw`), matching existing repository patterns in `send-usage-overage` and `send-ip-pools`.
5. **Affected files/modules:** `src/modules/platform/alerts/team-alert.types.ts`, `src/modules/platform/alerts/team-alert.repository.ts`.
6. **Verification:** `npx prisma validate` passed and `npm run typecheck` (`tsc --noEmit`) passed with `0` errors (`task-367`). *(Status: Implemented fix; live SQL execution still deferred to Pre-PR Verification Gate.)*

### Problem 5: Express 5 Sub-Router `req.baseUrl` Unwinding on Thrown `AppError`
1. **What the problem was:** When a sub-router route (such as `/api/v1/users/:id`) throws an `AppError`, Express unwinds `req.baseUrl` back to `""` before `errorHandler` finishes the response, which would record `route="/:id"` instead of `route="/api/v1/users/:id"` in Prometheus metrics and HTTP logs.
2. **How and when discovered:** Discovered while writing and running route-pattern normalization tests in `src/core/monitoring/metrics.test.ts`.
3. **Root cause:** Express router stack restores `req.baseUrl` as middleware exits during error propagation before `res.on("finish")` fires.
4. **Solution implemented:** Updated `metricsMiddleware` (`src/core/monitoring/metrics.middleware.ts`) to intercept `req.route` property assignment via `Object.defineProperty` and snapshot `req.baseUrl + route.path` at the exact moment Express matches a route, falling back to `"unmatched"` for unmatched 404 requests.
5. **Affected files/modules:** `src/core/monitoring/metrics.middleware.ts`, `src/core/monitoring/metrics.ts`, `src/core/logger/logger.ts`.
6. **Verification:** Verified in `src/core/monitoring/metrics.test.ts` for both `200` and `4xx`/`5xx` sub-router responses (`/api/v1/users/:id`) and unmatched 404s (`"unmatched"`). *(Status: Implemented fix.)*

### Problem 6: JSDoc `*/15 * * * *` Comment Termination, Missing Type Re-Export & `TypedEventBus` Test Helper Name
1. **What the problem was:** During initial Stage 2 compile/test checks:
   - Writing literal `*/15 * * * *` inside a `/** ... */` JSDoc comment in `capacity-check.service.ts` prematurely closed the block comment (`TS1109`/`TS1160`).
   - `platform.events.ts` imported `RaiseTeamAlertInput` from `team-alert.service.ts` before `team-alert.service.ts` re-exported it (`TS2724`).
   - `platform.events.test.ts` initially called `eventBus.clear()`, whereas `TypedEventBus` exposes `clearCriticalHandlersForTests(eventName)`.
2. **How and when discovered:** Discovered immediately during `npm run typecheck` and the first Jest run of `platform.events.test.ts`.
3. **Root cause:** `*/` token inside JSDoc prose; missing `export type` re-export; method-name mismatch on `TypedEventBus`.
4. **Solution implemented:** Replaced `*/15 * * * *` in JSDoc prose with `"every 15 minutes"`, re-exported `RaiseTeamAlertInput` & `RaiseTeamAlertResult` from `team-alert.service.ts`, and updated `platform.events.test.ts` to call `eventBus.clearCriticalHandlersForTests("identity.tenant_status_changed")`.
5. **Affected files/modules:** `src/modules/platform/alerts/capacity-check.service.ts`, `src/modules/platform/alerts/team-alert.service.ts`, `src/modules/platform/platform.events.test.ts`.
6. **Verification:** `npm run typecheck` passed with `0` errors (`task-367`) and `platform.events.test.ts` passed (`task-368`). *(Status: Implemented fix.)*

### Problem 7: Pre-Existing Hardcoded `"2026-12-01"` Date in Untouched `meeting.service.test.ts`
1. **What the problem was:** Running untouched `src/modules/meetings/meetings/meeting.service.test.ts` during an exploratory regression check (`task-311`) produced 2 failures out of 47 tests (`MEETING_IN_THE_PAST` at lines `411` and `478`).
2. **How and when discovered:** Discovered on `2026-12-08` when `task-311` ran `meeting.service.test.ts`.
3. **Root cause:** Two pre-existing reschedule unit tests in `meeting.service.test.ts` pass `startsAt: "2026-12-01T09:00:00.000Z"` while `MeetingService.updateMeeting` compares `startsAt` against live `new Date()` (`2026-12-08`). Once the calendar passed `2026-12-01`, those two assertions began failing with `422 MEETING_IN_THE_PAST`.
4. **Solution implemented / action taken:** Kept `src/modules/meetings/meetings/meeting.service.test.ts` untouched (out of approved scope), created a dedicated unit test suite `src/modules/meetings/meetings/meeting.infrastructure.test.ts` covering our new `getInfrastructureLiveMeetings` staff read, and documented this pre-existing test-hygiene issue in §9 and §11.
5. **Affected files/modules:** Untouched `src/modules/meetings/meetings/meeting.service.test.ts` (out of scope); new `src/modules/meetings/meetings/meeting.infrastructure.test.ts`.
6. **Verification:** `src/modules/meetings/meetings/meeting.infrastructure.test.ts` passed 100% (`3/3` tests in `task-368`). *(Status: Out-of-scope unresolved pre-existing test issue; requires separate test-hygiene fix.)*

---

## 15. Decisions & Changes History

1. **Stage 1 Initial Discovery & Plan Creation (`2026-12-07`):**
   - Audited BRD v1.8, Schema Lessons, Architecture, live routes/services/queues/schemas, and working-tree diffs (`11` BullMQ queues vs `10`; `maxRetriesPerRequest: null` hang on `/ready`; PII in legacy `notifications` job payloads; `platform` import-cycle constraints; dirty workspace files on `feat/send-usage-overage`).
   - Surfaced decisions `D1`–`D8` and follow-up clarifications `Q1`–`Q5`, `B1`, `B2`.
2. **Stage 1 Plan Revisions & Finalization (`2026-12-07`):**
   - **Adopted (explicit user confirmation):** `D1=A` (`prom-client`), `D2=A` & `Q3=A` (dual-auth `/metrics` with optional `METRICS_TOKEN` failing closed when unset), `D3=B` & `Q1=A` & `Q2=A` (storage-only capacity check at `>= 80%`, `infrastructure.storage_capacity_bytes` seeded as `null`, no fallback, `capacity:storage:YYYY-MM-DD` UTC daily dedupe), `D4=A` (`bandwidth: null`, `serverLoad: null`, `unavailableMetrics`), `D5=A` (per-cause active staff roles + `alerts.team_emails`), `D6=A` (`infrastructure.read` & `infrastructure.queues.retry`), `D7=A` & `Q5=A` (outbox-only `identity.tenant_status_changed` alert trigger with `statusChangedAt`), `D8=A` (unified staff IP + domain blocklist alerts via `raiseTeamAlert` with BR-26 non-PII external text), `Q4=B` & `B1=Option A` (base `feat/monitoring-alerts-infrastructure` on `feat/send-usage-overage` and carry workspace edits), and `B2` (`.vscode` in `.gitignore`, `.vscode/settings.json` kept local and untracked).
   - **Rejected alternatives (per explicit user confirmation):** Hand-rolled metrics exposition (`D1=B`); requiring `METRICS_TOKEN` at startup (`Q3=B`); including meetings, live participants, or queue depth in capacity alerts (`D3=A/C`); seeding an assumed default byte capacity (`Q1=B`); substituting Node process OS metrics for cluster load/bandwidth (`D4=B`); adding a second fast-path alert call in `adminCustomerService.block()` (`Q5=B`); basing on `origin/main` while carrying `subscription.service.send-deferral.test.ts` (`B1 Options 2/3`).
3. **Stage 2 Authorization & Guardrail Refinement (`2026-12-08`):**
   - User explicitly approved Stage 1 and authorized Stage 2 (`feat/monitoring-alerts-infrastructure` branch prep, `npm install prom-client`, implementation, offline checks, and Stage 2 docs) with 3 implementation guardrails: (1) `/ready` Redis offline-queue protection, (2) `processTeamAlertJob` `claimed_at = null` release on failure before rethrowing, and (3) preserving customer `send.domain_blocklisted_owner` notifications in `ip-pool.jobs.ts`.
   - Mounted `infrastructure.routes.ts` directly in `src/apps/api.ts` rather than exporting it through `src/modules/platform/index.ts` to preserve `0` circular dependencies (`auditService` in `identity`).

---

## 16. All Changes & Modifications History

### 16.1 Code Changes
| What Changed | Why | Affected Files / Modules | Status | Verification |
|---|---|---|---|---|
| Hardened `GET /ready` with parallel bounded timeouts, removed `NODE_ENV=test` Redis skip, added disconnected-status fast fail + single shared in-flight Redis `PING`, and mounted `metricsMiddleware` + `/metrics`. | Architecture §17 readiness requirement + Stage 2 Guardrail 1 (`maxRetriesPerRequest: null` safety). | `src/core/http/create-app.ts` | `implemented` | `create-app.test.ts`, `tests/integration/health.test.ts` (`388/388` run). |
| Created Prometheus metrics registry, route-capturing middleware, and dual-auth `GET /metrics` router. | `D1=A`, `D2=A`, `Q3=A`, `BR-26` zero-PII metrics across HTTP routes & all 11 BullMQ queues. | `src/core/monitoring/{metrics.ts, metrics.middleware.ts, metrics.routes.ts, index.ts}` | `implemented` | `metrics.test.ts` + `npm run check:circular` (`0` cycles). |
| Created BullMQ 11-queue counts collector, ID-only sanitized failed-job reader, and atomic failed-job retry service. | Architecture §13 failed-job inspection & retry without leaking legacy job PII. | `src/core/monitoring/failed-jobs.service.ts` | `implemented` | `failed-jobs.service.test.ts`, `infrastructure.routes.test.ts`. |
| Added `infrastructure.read` and `infrastructure.queues.retry` staff RBAC actions and `QUEUE_NOT_FOUND` / `JOB_NOT_FOUND` / `JOB_NOT_FAILED` bilingual errors. | `D6=A` scoped staff authorization and localized `ar`/`en` error handling. | `src/core/auth/permissions.ts`, `src/core/errors/{error-codes,messages.en,messages.ar}.ts` | `implemented` | `permissions.test.ts`, `infrastructure.routes.test.ts`. |
| Added additive `tenantId`, `userId`, `staffId`, and normalized `route` fields to `httpLogger.customProps`. | Architecture §17 structured HTTP log context. | `src/core/logger/logger.ts` | `implemented` | `npm run typecheck`, `create-app.test.ts`. |
| Built `MessagingAppSender` interface, `LogMessagingAppSender` fake, and `MESSAGING_APP_PROVIDER` selector (`fake` rejected in `production`). | Architecture §14 provider adapter pattern + `BR-26` external data residency boundary. | `src/integrations/messaging-app/{messaging-app.interface.ts, log.messaging-app.ts, index.ts}` | `implemented` | `log.messaging-app.test.ts`. |
| Built unified `raiseTeamAlert`, `PrismaTeamAlertRepository`, `processTeamAlertJob` (with Guardrail 2 `claimed_at = null` release), and `runInfrastructureCapacityCheck` (`*/15 * * * *`). | `FR-ADM-04`, `D3=B`, `D5=A`, `Q1=A`, `Q2=A` idempotent two-channel team alerting and storage-only capacity check. | `src/modules/platform/alerts/{team-alert.types, team-alert.repository, team-alert.service, team-alert.jobs, capacity-check.service}.ts`, `src/core/queue/schedules.ts` | `implemented` | `team-alert.service.test.ts`, `team-alert.jobs.test.ts`, `capacity-check.service.test.ts`. |
| Wired all 4 `FR-ADM-04` alert causes (outbox-only `identity.tenant_status_changed` with `statusChangedAt`, staff IP/domain `handleBlocklistListed` preserving customer `handleDomainSendBlocklisted`, post-commit `ReconciliationService` mismatch, and storage capacity cron). | `D7=A`, `Q5=A`, `D8=A`, Guardrail 3, `ADM-FR-04`. | `src/modules/platform/{platform.events.ts, index.ts}`, `src/modules/identity/tenants/tenant-status.service.ts`, `src/modules/send/ip-pools/ip-pool.jobs.ts`, `src/modules/billing/payments/reconciliation.service.ts` | `implemented` | `platform.events.test.ts`, `tenant-status.service.test.ts`, `ip-pool.jobs.test.ts`, `reconciliation.service.test.ts`. |
| Added boundary-respecting `getInfrastructureStorageSummary` (`storage`) and `getInfrastructureLiveMeetings` (`meetings`), built `/admin/v1/infrastructure*` MVC stack, and wired `api.ts` & `worker.ts`. | Screen `11.7` (`§16 Infrastructure`), `D4=A`, `D6=A`, `Architecture §5`. | `src/modules/storage/{index.ts, pools/pool.repository.ts, pools/pool.service.ts}`, `src/modules/meetings/{index.ts, meetings/meeting.repository.ts, meetings/meeting.service.ts}`, `src/modules/platform/admin/infrastructure.{schemas,service,controller,routes}.ts`, `src/apps/{api,worker}.ts` | `implemented` | `infrastructure.routes.test.ts`, `pool.repository.test.ts`, `pool.service.test.ts`, `meeting.infrastructure.test.ts`. |
| Registered Zod schemas for `infrastructure.storage_capacity_bytes`, `infrastructure.capacity_threshold_percent`, and `alerts.team_emails`. | `D3=B`, `D5=A`, `Q1=A` runtime validation on `PUT /admin/v1/settings/:key`. | `src/modules/platform/settings/setting.schemas.ts` | `implemented` | `setting.service.test.ts`. |
| Carried preserved `send` transaction timeout edit (`{ maxWait: 15_000, timeout: 30_000 }`). | Confirmed `Q4=B` & `B1=Option A` workspace preservation. | `src/modules/send/events/event.repository.ts` | `implemented` (carried) | SHA-256 checksum match + `event.service.test.ts`. |

### 16.2 Database-Related Changes
| What Changed | Why | Affected Files / Modules | Status | Verification |
|---|---|---|---|---|
| Added `TeamAlert` model & enums (`TeamAlertCause`, `TeamAlertSeverity`, `TeamAlertStatus`) and registered `"TeamAlert"` in `PLATFORM_GLOBAL_MODELS`. | Persist platform-wide `team_alerts` for deduplication, crash-safe delivery tracking, and screen `11.7` listing. | `prisma/schema/platform.prisma`, `src/core/db/tenant-scope.ts` | `prepared not applied` | `npx prisma validate` passed; `npm run typecheck` passed. |
| Created `20261212120000_team_alerts/migration.sql` with `UNIQUE(dedupe_key)`, composite indexes, and 3 MySQL `CHECK` constraints. | Enforce data integrity and format invariants at MySQL storage layer. | `prisma/migrations/20261212120000_team_alerts/migration.sql` | `prepared not applied` | SQL reviewed against `platform.prisma`; live `prisma migrate deploy` deferred to Pre-PR Gate. |
| Added seeds for `infrastructure.storage_capacity_bytes` (`null`), `infrastructure.capacity_threshold_percent` (`80`), `alerts.team_emails` (`[]`), and 4 bilingual `team.alert.*` email templates. | `Q1=A`, `Q2=A`, `D5=A` initial settings & bilingual email templates. | `prisma/seed/platform.seed.ts` | `prepared not applied` | `npm run typecheck` & `npm run lint` passed; `npm run db:seed` deferred to Pre-PR Gate. |

### 16.3 Implementation Plan Changes
| What Changed | Why | Affected Files / Modules | Status | Verification |
|---|---|---|---|---|
| Created Stage 1 plan and amended it across two Stage 1 review rounds to record confirmed `D1`–`D8`, `Q1`–`Q5`, `B1` (Option A), and `B2`. | Incorporate all explicit user decisions, storage-only capacity scope, outbox-only status trigger, and `feat/send-usage-overage` base preservation procedure before Stage 2. | `AGENT/features/monitoring-alerts-infrastructure/IMPLEMENTATION_PLAN.md` | `implemented` | Cross-checked against Stage 2 implementation & requirements table (§2). |

### 16.4 Documentation Changes
| What Changed | Why | Affected Files / Modules | Status | Verification |
|---|---|---|---|---|
| Documented `team_alerts` MySQL `CHECK` constraints (§30). | Keep `prisma/README.md` hand-written SQL constraints registry accurate. | `prisma/README.md` | `implemented` | Cross-checked against `migration.sql`. |
| Updated Postman collection (`00 - Health & Diagnostics` `/ready` + `/metrics`, new folder `42 - Admin Infrastructure & Monitoring (11.7)`, placeholder variables). | `§10.1` mandatory Stage 2 Postman update for changed/added HTTP endpoints. | `docs/postman/Mail-Real all team.postman.json` | `implemented` | `JSON.parse` validation passed (`42` folders, `LF` preserved). |
| Created endpoint testing guide, updated 6 `AGENT/project-context/*` docs, wrote 10-section PR description, this implementation report, and `HANDOFF.md`. | Stage 2 engineering & continuity documentation deliverables (§13). | `AGENT/api/testing/monitoring-alerts-infrastructure-api.md`, `AGENT/project-context/{API_ARCHITECTURE,BACKGROUND_JOBS_AND_EVENTS,MODULE_DEPENDENCIES,EXTERNAL_INTEGRATIONS,CONFIGURATION_REFERENCE,NOTIFICATIONS}.md`, `AGENT/PR/monitoring-alerts-infrastructure.md`, `AGENT/features/monitoring-alerts-infrastructure/{IMPLEMENTATION_REPORT,HANDOFF}.md` | `implemented` | Verified against actual code, routes, schemas, and test outputs. |

### 16.5 Test Changes
| What Changed | Why | Affected Files / Modules | Status | Verification |
|---|---|---|---|---|
| Added 10 new unit/route test suites and updated 7 existing test suites + `tests/setup/jest-env.ts` (`MockQueue` methods). | Full §12 offline coverage for `/ready`, `/metrics`, failed-jobs retry/sanitization, all 4 alert causes, guardrails 1–3, screen `11.7` RBAC, and `storage`/`meetings` staff reads. | All test files listed in §3 + `tests/setup/jest-env.ts` | `implemented` | `20/20` suites (`388/388` tests) passed in `task-368`. |
| Carried preserved Send & Billing test edits (`event.service.test.ts`, `subscription.service.send-deferral.test.ts`). | Confirmed `Q4=B` & `B1=Option A`. | `src/modules/send/events/event.service.test.ts`, `src/modules/billing/subscriptions/subscription.service.send-deferral.test.ts` | `implemented` (carried) | SHA-256 checksum match + passed in `task-368`. |

### 16.6 Configuration and Dependency Changes
| What Changed | Why | Affected Files / Modules | Status | Verification |
|---|---|---|---|---|
| Installed `prom-client@^15.1.3`. | Confirmed `D1=A` Prometheus metrics library. | `package.json`, `package-lock.json` | `implemented` | `metrics.test.ts`, `npm run typecheck`. |
| Added `READY_CHECK_TIMEOUT_MS`, optional `METRICS_TOKEN`, and `MESSAGING_APP_PROVIDER` env definitions and `.env.example` entries. | Readiness timeout config, `Q3=A` optional scraper token, and `Architecture §14` messaging-app adapter selection. | `src/config/env.ts`, `.env.example` | `implemented` | `npm run typecheck`, `metrics.test.ts`, `log.messaging-app.test.ts`. |
| Preserved `.gitignore` update adding `.vscode`. | Confirmed `B2` local IDE file ignore rule. | `.gitignore` | `implemented` (carried) | SHA-256 checksum match + `git ls-files .vscode` empty. |

### 16.7 Reverted or Abandoned Changes
| What Changed | Why | Affected Files / Modules | Status | Verification |
|---|---|---|---|---|
| Restored exact `LF` bytes of `src/modules/send/events/event.repository.ts` after `git stash apply` converted it to `CRLF`. | Preserve 100% byte-for-byte SHA-256 identity with pre-branch workspace state. | `src/modules/send/events/event.repository.ts` | `reverted` (CRLF conversion reverted to original LF bytes) | Verified SHA-256 `E2ADABD7873FC3E620041ABA4BAF8BCD4A0E6326FB28038DE6C41210802A5E56` (`25916` bytes). |

### 16.8 Other Modifications
| What Changed | Why | Affected Files / Modules | Status | Verification |
|---|---|---|---|---|
| Created branch `feat/monitoring-alerts-infrastructure` from `feat/send-usage-overage` (`ecf1b00`), retaining 3 named preservation stashes (`stash@{0}`..`stash@{2}`) alongside all 8 pre-existing stashes (`stash@{3}`..`stash@{10}`) and pre-branch backups in artifact `scratch/pre-branch-backup/`. | Authorized Stage 2 Git preparation (`Q4=B`, `B1=Option A`, `B2`) with zero-data-loss safety. | Local Git branch & stash refs; `<artifact-dir>/scratch/pre-branch-backup/` | `implemented` | `git branch --show-current`, `git stash list`, SHA-256 checksum verification. |

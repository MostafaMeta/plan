# Implementation Plan — Monitoring, Readiness, Metrics, Failed Jobs, Team Alerts & Infrastructure (11.7)

**Feature Folder:** `AGENT/features/monitoring-alerts-infrastructure/`
**Stage:** Stage 1 — Review & Planning (Final Decisions D1–D8 & Q1–Q5 Recorded; Awaiting Explicit Stage 2 / Git Execution Approval)
**Date:** 2026-12-07
**Requested Feature Branch:** `feat/monitoring-alerts-infrastructure` (from fetched `origin/main`, currently `30ddf65` — Merge PR #77 `feat/drive-share-links`)

---

## 1. Scope, Requirements, and Acceptance Criteria

### 1.1 Business Goal
Enable production-grade observability, load-balancer readiness probing, failed-job operations, unified Meta Software team alerting (email + messaging app), and the Staff Infrastructure screen (`11.7 البنية التحتية`), strictly complying with Egypt data residency (`BR-26` / `L-09`) and modular-monolith boundaries (`Architecture §5`).

### 1.2 Functional & Non-Functional Requirements
1. **Liveness & Readiness Probes (`src/core/http/create-app.ts`):**
   - Keep `GET /health` as a lightweight "process is up" liveness probe (`200 { status: "ok", uptime, timestamp }`, Architecture §17).
   - Fix `GET /ready`:
     - Remove the `NODE_ENV === "test"` Redis bypass so Redis is always checked.
     - Enforce a short per-dependency timeout (default `2000ms`, configurable via `READY_CHECK_TIMEOUT_MS` / `AppOptions`) on both MySQL (`SELECT 1`) and Redis (`PING` expecting `"PONG"`), running both checks in parallel and clearing timers on settlement.
     - Return `503` promptly when either check fails or hangs, **naming the failed part(s)** (e.g., `checks: { database: "ok" | "unavailable", redis: "ok" | "unavailable" }`, `failed: ["redis"]`) without leaking raw driver error messages or stack traces.
     - Support injectable readiness checkers in `createApp(options)` so unit/Jest tests can verify timeout behavior with a fake dependency that never resolves.
2. **Metrics Endpoint (`src/core/monitoring/` — Confirmed D1=A, D2=A, Q3=A):**
   - Use `prom-client` (dependency installation deferred until explicit Stage 2 approval).
   - Mount at `GET /metrics`, protected (never public), accepting either:
     1. `Authorization: Bearer <METRICS_TOKEN>` verified via timing-safe comparison for the Egypt-hosted Prometheus scraper (when `METRICS_TOKEN` is configured), **or**
     2. Verified staff authentication (`requireStaff`) with the `infrastructure.read` permission (works independently of `METRICS_TOKEN`).
   - Keep `METRICS_TOKEN` **optional** in `env.ts` so startup never depends on Prometheus being configured; when absent, the static Bearer token auth path **fails closed** while verified staff with `infrastructure.read` still succeeds.
   - Reject unauthenticated requests with `401` and customer tokens (or unauthorized staff roles) with `403`.
   - Track HTTP request count, request latency histogram, and error counts/rates per **Express route pattern** (e.g., `/api/v1/users/:id`, never raw URLs with UUIDs, tokens, or emails; unmatched 404s collapsed to a constant `"unmatched"` label).
   - Expose BullMQ job counts (`waiting`, `active`, `delayed`, `failed`) for **all 11 queues** declared in `src/core/queue/queues.ts` plus total failed jobs.
   - Metrics must **never** contain `tenantId`, `userId`, `email`, phone numbers, tokens, or other personal data (`BR-26`).
3. **Failed Jobs Inspection & Retry (`src/core/monitoring/` + `/admin/v1/infrastructure/queues/...` — Confirmed D6=A):**
   - Jobs exhausting all 5 attempts remain in BullMQ's failed list (`Architecture §13`, already configured in `src/core/queue/queues.ts`).
   - Staff API (`infrastructure.read`) to list failed jobs for a specific queue, returning `id`, `name`, `reason`, `attempts`, `maxAttempts`, `failedAt`, `createdAt`, and **ID-only sanitized `data`** (defensive projection so legacy jobs whose payloads contain emails/vars never leak PII).
   - Staff API (`infrastructure.queues.retry`, `super_admin` only) to retry a specific failed job (`job.retry("failed", { resetAttemptsMade: true })`), returning `404` if missing and `409` if not in `failed` state.
   - Every manual retry writes an `audit_log` entry with `actor_staff_id` (`FR-ADM-02`).
4. **Unified Team Alerts (`src/modules/platform/alerts/`) & Messaging-App Integration (`src/integrations/messaging-app/` — Confirmed D5=A, D8=A):**
   - Provide a single platform function `raiseTeamAlert(...)` exported from `src/modules/platform/index.ts`. Because `platform` is the lowest module (`Architecture §5`), `billing`, `send`, `identity`, and `platform` jobs can call it directly with `0` circular dependencies.
   - Persist raised alerts in a new `team_alerts` table (with `UNIQUE(dedupe_key)`) so Infrastructure page 11.7 can list the latest alerts and repeated calls / retried jobs are idempotent.
   - Dispatch delivery asynchronously via a job (`team.alert`, payload `{ alertId }` — IDs only) on `QUEUE_NAMES.NOTIFICATIONS`, strictly **after** the causing transaction has committed.
   - Deliver via **both** email (to active `staff_users` matching cause-specific roles + optional `alerts.team_emails` in `platform_settings`, deduplicated by normalized email) **and** the messaging-app integration (`MessagingAppSender`).
   - Delivery job is **safe to run twice** (`Architecture §13`): per-channel delivery timestamps (`email_sent_at`, `messaging_app_sent_at`) + atomic claim lease guarantee that a retry after partial failure only retries the unsent channel, and a duplicate run after completion is a pure no-op.
   - Build `src/integrations/messaging-app/` following `Architecture §14`: `MessagingAppSender` interface, `LogMessagingAppSender` fake for local/tests, and `MESSAGING_APP_PROVIDER` env selector (`fake` | `real`, where `real` throws not-implemented until the concrete messaging app is selected and `fake` is rejected in `production`).
   - **BR-26 Compliance (`§37.1`, `L-09`):** Alert text sent to an external messaging app contains **only** the cause code, severity, counts, timestamps, and internal IDs — **never** customer names, emails, phone numbers, customer domain names, or message content.
5. **Four Mandatory Alert Causes (`FR-ADM-04` — Confirmed D3=B, D7=A, D8=A, Q1=A, Q2=A, Q5=A):**
   - **Account suspended or blocked (D7=A, Q5=A — Outbox-Only Single Path):** Critical outbox listener on `identity.tenant_status_changed` in `src/modules/platform/platform.events.ts` (wired in `worker.ts`) is the **single** centralized trigger for all callers (`dunning`, `trialLifecycleSweep`, `admin.block`). Carry `Tenant.statusChangedAt` (`ISO 8601 UTC`) in the event payload for per-transition deduplication. Alert **only** on transitions to `suspended` or `blocked`. **Do NOT add** a direct fast path in `adminCustomerService.block()`.
   - **IP and domain blocklist listing (D8=A):** Migrate `src/modules/send/ip-pools/ip-pool.jobs.ts#handleBlocklistListed` onto `raiseTeamAlert(...)` for both `targetType: "ip"` and `targetType: "domain"`, preserving existing `send.ip_blocklisted` and `send.domain_blocklisted` email templates and restricting external messaging-app text strictly to BR-26-safe cause, severity, counts, and internal IDs (no customer domain names or PII).
   - **Reconciliation mismatch:** Wire `src/modules/billing/payments/reconciliation.service.ts` to call `raiseTeamAlert(...)` post-commit when `reconciliation_runs.status === "mismatch"` instead of log-only `alertSink`.
   - **Storage capacity alert (`>= 80%`, Confirmed D3=B, Q1=A, Q2=A):** **Storage capacity only** — compute `usedStorageBytes / configuredTotalStorageCapacityBytes * 100 >= thresholdPercent` (configured at `80%`) against `platform_settings` (`infrastructure.storage_capacity_bytes` seeded as `null` + `infrastructure.capacity_threshold_percent` seeded as `80`). **Do not** include meetings, live participants, or queue depth in this capacity alert. **Never** invent a fallback capacity when `null`/missing/invalid. Deduplicate once per UTC day using the stable key `capacity:storage:YYYY-MM-DD`.
6. **Infrastructure Page 11.7 (`§16 Infrastructure`, `MailReal-Desktop-Complete.html` screen `11.7` — Confirmed D4=A, D6=A, Q1=A):**
   - Staff endpoints under `/admin/v1/infrastructure`:
     - BullMQ queue counts (`waiting`, `active`, `delayed`, `failed`) across all 11 queues + total failed jobs (`core/monitoring`).
     - Latest team alerts (`platform` `team_alerts`, cursor-paginated / bounded latest list).
     - Total storage used (`storage` module's own staff read over `storage_pools` only) + storage capacity utilization state (explicitly reporting `unconfigured` when `infrastructure.storage_capacity_bytes` is `null` or missing).
     - Live meetings with active participants & quality summary (`meetings` module's own staff read over `meetings`, `meeting_participants`, `meeting_quality_stats` only) — display-only on screen 11.7, **not** part of the capacity alert.
     - Explicit `bandwidth: null`, `serverLoad: null`, and `unavailableMetrics: ["bandwidth", "serverLoad"]` (D4=A — never substitute process-level OS metrics as infrastructure-wide metrics).
   - Each module reads **only its own tables** (`Architecture §5`), composed via DI at `src/apps/api.ts` and `src/apps/worker.ts`.

### 1.3 Acceptance Criteria
- [ ] Stopping Redis (or using a hanging fake) makes `GET /ready` return `503` quickly naming `redis`, while `GET /health` still returns `200`.
- [ ] A MySQL failure or hang makes `GET /ready` return `503` quickly naming `database`, while `GET /health` still returns `200`.
- [ ] A job that fails 5 times appears in the queue's failed list (`GET /admin/v1/infrastructure/queues/:queueName/failed`) with sanitized ID-only data and can be retried (`POST .../retry`, `super_admin` only), creating an `audit_log` row with `actor_staff_id` and executing the job again.
- [ ] A suspended/blocked account (via `identity.tenant_status_changed` outbox listener only), an IP/domain blocklist listing (`listed = true`), a reconciliation mismatch, and storage capacity `>= 80%` each send **one** team alert by email (to active staff in cause-specific roles + optional `alerts.team_emails`) and through the messaging-app fake — even when the alert job runs twice or the capacity cron runs repeatedly in the same UTC day.
- [ ] `infrastructure.storage_capacity_bytes` is seeded as `null`; when `null`/missing/invalid, the dashboard reports `unconfigured`/`invalid_config` and the capacity cron never invents a fallback or emits false alerts.
- [ ] External messaging-app alert text contains only cause, severity, counts, and internal IDs (zero customer names, emails, domain names, or message content).
- [ ] `GET /metrics` exposes request count, latency per route pattern (e.g. `/api/v1/users/:id`), errors, and queue lengths for all 11 queues, carries zero tenant IDs or emails, keeps `METRICS_TOKEN` optional (token path fails closed when unset, staff auth with `infrastructure.read` still works), returns `401` when unauthenticated, and returns `403` for customer tokens or unauthorized staff roles.
- [ ] `GET /admin/v1/infrastructure` returns `bandwidth: null`, `serverLoad: null`, and `unavailableMetrics: ["bandwidth", "serverLoad"]` alongside real storage, live meetings, queues, failed jobs total, capacity status, and latest alerts.
- [ ] All staff `/admin/v1/infrastructure*` routes reject unauthenticated requests (`401`) and customer tokens (`403`), and enforce staff RBAC (`403`).
- [ ] `npm run check:circular` passes with `0` circular dependencies.

---

## 2. Review Findings & Relevant BRD / Schema Lesson References

### 2.1 BRD v1.8, Schema Lessons, Architecture & UI References
- **BRD `FR-ADM-02`:** Immutable audit log for every administrative action (who, what, when, on which customer/target).
- **BRD `FR-ADM-04`:** Instant team alerts (email + messaging app) on: account suspension/block, IP on a blocklist, reconciliation failure/mismatch, server capacity exceeding 80%.
- **BRD `§16` (Infrastructure module) & `MailReal-Desktop-Complete.html` screen `11.7 البنية التحتية`:**
  - Displays: total storage consumption (`التخزين الكلي` — used / total & %), live meetings (`اجتماعات جارية` — count + active participants), send/job queue counts (`طابور الإرسال`), meeting latency (`زمن الوصول للاجتماعات`), live meeting quality table (`جودة الاجتماعات الجارية`: meeting, participants, packet loss, latency, reconnects), queues, and alerts; notes *"داخل مصر بالكامل."*
- **BRD `§17` (Availability & Monitoring):** 99.9% availability; real-time monitoring and alerts for servers, queues, and error rates.
- **BRD `§18` (Infrastructure & Cost):** Separate components (MTA/IMAP, DB, Redis, object storage, media SFU, API behind load balancer, monitoring & logs).
- **BRD `§19` (Risks):** Storage running out -> scalable object storage and **alert at 80%**.
- **BRD `§34`:** Monitoring and alerts working for every component before launch.
- **BRD `BR-26` (`§37.1`) & `L-09`:** Every component processing or storing customer data — including backups, logs, and monitoring — runs inside Egypt; no customer PII sent outside Egypt.
- **Schema Lessons:**
  - `billing.reconciliation_runs`: daily Kashier vs platform reconciliation; any `status = mismatch` sends an instant team alert (`ADM-FR-04`).
  - `send.blocklist_checks` (`ADM-FR-04`, `DLV-FR-07`) & `send.ip_addresses.blocklisted`: automatic DNSBL check and instant alert on listing.
  - `identity.tenants.status`, `identity.staff_users`, `identity.audit_log` (`actor_staff_id`).
  - `storage.storage_pools`: per-tenant `mail` / `drive` `used_bytes`, `base_bytes`, `extra_bytes`.
  - `platform.platform_settings`: dynamic JSON platform config editable by staff (`Architecture §12`).
- **Architecture:**
  - `§5`: `platform` is the lowest module; each module reads only its own tables.
  - `§12`: Tunable operational thresholds live in `platform_settings`.
  - `§13`: 5 attempts with exponential backoff; failed jobs stay in failed list visible in admin panel; job data holds IDs only; every job is safe to run twice.
  - `§14`: Each external provider sits behind an interface in `src/integrations/<name>/` with real + fake adapters selected via `.env`.
  - `§17`: Pino JSON logs (`requestId`, `tenantId`, `userId`, `route`, `status`, `duration`; jobs log `jobId`); `GET /health` and `GET /ready`; metrics endpoint (`prom-client` `PROPOSED`); alerts from `§16` and `§17`.

### 2.2 Codebase Verification Findings (Verified Against Live Code & Schema)
1. **Queue count discrepancy (`11` vs `10`):**
   - `src/core/queue/queues.ts` declares **11** queues (`notifications`, `billing`, `kashier`, `provisioning`, `dns-verify`, `send-delivery`, `webhooks`, `recordings`, `meetings`, `exports`, `maintenance`). All monitoring/failed-job code iterates `Object.values(QUEUE_NAMES)` dynamically.
2. **Why `GET /ready` currently hangs on Redis outage:**
   - `src/core/queue/connection.ts` sets `maxRetriesPerRequest: null` (required by BullMQ), so `redisConnection.ping()` queues forever when Redis is unreachable.
   - `src/core/http/create-app.ts` also skips Redis when `env.NODE_ENV === "test"`.
   - `tests/integration/health.test.ts` currently asserts the old 503 shape and relies on the test-mode skip; it will be updated in Stage 2.
3. **D5 Verification — `StaffRole`, `StaffStatus`, and `StaffUser` schema (`prisma/schema/identity.prisma` lines 396–440):**
   - Verified `enum StaffRole { super_admin, support, finance, deliverability, sales }` — exact 1:1 match for every role in D5.
   - Verified `enum StaffStatus { active, disabled }` — active staff are filtered by `status: "active"`.
   - Verified `StaffUser` fields: `id`, `email` (non-nullable, `@unique`), `fullName`, `role`, `status`, `mustChangePassword` (no `locale` column; existing `STAFF_ALERT_LOCALE = "ar"`).
   - Verified existing `findActiveStaffByRoles(roles)` in `src/modules/identity/identity.public.ts:395-404` uses `{ status: "active", role: { in: roles } }`. No mismatch.
4. **D6 Verification — RBAC & permission conventions (`src/core/auth/permissions.ts` & `staff-auth.ts`):**
   - Verified `StaffPermissionAction` uses `<domain>.<action>` dot notation and `STAFF_PERMISSIONS_MATRIX` grants `ALL_STAFF_ACTIONS` to `super_admin` with explicit per-role sets for other roles and default-deny in `staffCan()`.
   - Verified `requireStaff` returns `401 UNAUTHORIZED` for missing/invalid tokens and `403 FORBIDDEN` for valid customer JWTs; `requireStaffCan` returns `403 FORBIDDEN` for unauthorized staff roles.
5. **D7 & Q5 Verification — Tenant status-change paths & `identity.tenant_status_changed` event schema:**
   - Audited **every** `tenant.update` / `tenant.updateMany` across `src/`: `tenant-status.service.ts#changeStatus(tx, ...)` is the **sole** code path mutating `tenants.status` (`otp.repository.ts:556` updates `trialEndsAt` only; `tenant.repository.ts:316` updates `allowedLoginMethods`/`require2fa` only).
   - Verified `Tenant.statusChangedAt` (`prisma/schema/identity.prisma:103`) already exists and is updated in `changeStatus`.
   - Verified `DomainEvents["identity.tenant_status_changed"]` (`src/core/events/events.ts:39-44`) does not yet carry `statusChangedAt`; we will add `statusChangedAt: statusChangedAt.toISOString()` to the event payload and use the critical outbox listener in `platform.events.ts` as the **single** trigger (no fast path in `adminCustomerService.block()`).
6. **D3, Q1 & Q2 Verification — `platform_settings` read behavior (`src/modules/platform/settings/setting.service.ts`):**
   - Verified `getSetting(key)` throws `AppError("NOT_FOUND", 404, { key })` when missing (no silent default) and caches reads for `60_000ms` on the default `db` client.
   - Verified existing nullable setting pattern (`billing.retention_coupon_code`, `catalog.sales_coupon_bounds` in `setting.schemas.ts`) and `Prisma.JsonNull` seed pattern (`prisma/seed/platform.seed.ts:11`).
7. **Existing alert paths to unify:**
   - `src/modules/billing/payments/reconciliation.service.ts:255` currently calls log-only `alertSink.sendAlert(...)`.
   - `src/modules/send/ip-pools/ip-pool.jobs.ts:150-190` (`handleBlocklistListed`) currently loops over `findActiveStaffByRoles(["deliverability", "super_admin"])` calling `notify()` + `alertSink.sendAlert(...)`. Moving both IP and domain listings to `raiseTeamAlert` eliminates duplicate email delivery.
8. **PII risk in legacy BullMQ `job.data`:**
   - Legacy `notifications` jobs (`send`, `sales.lead_created`) store `destination`, `contactName`, and `vars` in `job.data`. Failed-jobs listing must apply a strict ID-only sanitizer.
9. **Import cycle hazard (`platform` <-> domain modules):**
   - `identity`, `storage`, and `meetings` all import `platform/index.ts`. `platform/alerts` must never import them; `storage` and `meetings` staff readers are injected via DI at `src/apps/api.ts` and `src/apps/worker.ts`, and `platform/alerts` queries `db.staffUser` directly via an injectable repository.
10. **Q4 Forensic Verification of Current Workspace Changes (Read-Only):**
    - Current local branch: `feat/send-usage-overage` (`ecf1b00`). Target base: `origin/main` (`30ddf65`).
    - Inspected all 4 workspace items read-only (detailed in §3.3 below):
      1. `M src/modules/billing/subscriptions/subscription.service.send-deferral.test.ts` (`+93` lines): **absent from `origin/main`**, AND **depends on `send-usage-overage` implementation code that is also absent from `origin/main`** (`subscription.service.ts` C6 deferral, `409 SEND_OVERAGE_UNPAID`, `renewal-invoice-supersede.ts`, `error-codes.ts`).
      2. `M src/modules/send/events/event.repository.ts` (`+4/-1` lines): **present and identical on `origin/main`**; adds `{ maxWait: 15_000, timeout: 30_000 }` to `PrismaEventRepository.runResultTransaction`. Self-contained, zero extra dependencies.
      3. `M src/modules/send/events/event.service.test.ts` (`+2/-1` lines): **present and identical on `origin/main`**; asserts the `{ maxWait: 15_000, timeout: 30_000 }` transaction options. Self-contained, zero extra dependencies.
      4. `?? .vscode/settings.json` (`3` lines: `{ "python.terminal.useEnvFile": true }`): local VS Code Python extension preference, unrelated to this Node/TypeScript project, not tracked and not in `.gitignore`.

---

## 3. Confirmed Requirements, Decisions (D1–D8, Q1–Q5), and Remaining Blockers

### 3.1 Confirmed Planning Decisions (All D1–D8 & Q1–Q5 — Stage 1 Planning Only)

| ID | Confirmed Choice | Exact Planning Specification |
|---|---|---|
| **D1** | **Option A — `prom-client`** | Use `prom-client` for Prometheus exposition (`Counter`, `Histogram`, `Gauge`). **Do not install until explicit Stage 2 approval.** |
| **D2** | **Option A — `GET /metrics` (dual auth)** | Mount `GET /metrics` (never public) accepting either `Authorization: Bearer <METRICS_TOKEN>` (timing-safe comparison) or verified staff with `infrastructure.read`. Return `401` when unauthenticated and `403` for customer tokens or unauthorized staff roles. |
| **D3** | **Option B — Storage capacity only** | Monitor **storage capacity only**: `usedStorageBytes / configuredTotalStorageCapacityBytes * 100` against configured `80%` threshold in `platform_settings`. **Exclude** meetings, live participants, and queue depth from capacity alerts. **Never** invent a total storage capacity or fallback value when missing/invalid. |
| **D4** | **Option A — Explicit `null` + `unavailableMetrics`** | Return `bandwidth: null`, `serverLoad: null`, and `unavailableMetrics: ["bandwidth", "serverLoad"]` on `GET /admin/v1/infrastructure`. Never substitute process-level OS metrics as infrastructure-wide metrics. |
| **D5** | **Option A — Per-cause active staff roles + `alerts.team_emails`** | Route alert emails to active `staff_users` (`status = "active"`) by cause: `account_suspended`/`account_blocked` → `super_admin, support`; `ip_blocklisted`/`domain_blocklisted` → `super_admin, deliverability`; `reconciliation_mismatch` → `super_admin, finance`; `capacity_threshold_exceeded` → `super_admin`; plus optional `alerts.team_emails` in `platform_settings` (deduplicated by email). |
| **D6** | **Option A — Scoped staff RBAC** | Add `infrastructure.read` (`super_admin`, `deliverability`, `support`) and `infrastructure.queues.retry` (`super_admin` only) to `src/core/auth/permissions.ts`. Customer tokens are rejected with `403`. |
| **D7** | **Option A — Critical outbox listener** | Critical outbox listener on `identity.tenant_status_changed` in `src/modules/platform/platform.events.ts` (`worker.ts`), carrying `Tenant.statusChangedAt` for per-transition deduplication; alert only on transitions to `suspended` or `blocked`; post-commit delivery preserved. |
| **D8** | **Option A — Unified IP + domain blocklist alerts** | Route both IP and domain blocklist listings in `handleBlocklistListed` through `raiseTeamAlert`, preserving `send.ip_blocklisted` and `send.domain_blocklisted` email templates and restricting external messaging-app text strictly to BR-26-safe cause, severity, counts, and internal IDs only. |
| **Q1** | **Option A — Seed `infrastructure.storage_capacity_bytes` as `null`** | Seed `infrastructure.storage_capacity_bytes` with `Prisma.JsonNull` (`null`) in `prisma/seed/platform.seed.ts`; editable via `PUT /admin/v1/settings/infrastructure.storage_capacity_bytes` (`positiveInteger.nullable()`). Never invent a default capacity; dashboard reports `unconfigured` when `null`/missing; cron emits no alert using an assumed/fallback capacity. |
| **Q2** | **Option A — `>= 80%` + once-per-UTC-day dedupe** | Trigger when `usedStorageBytes / configuredTotalStorageCapacityBytes * 100 >= thresholdPercent` (exact BigInt check `usedBytes * 100n >= totalCapacityBytes * BigInt(thresholdPercent)` for integer threshold `80`, or exact scaled decimal math if fractional). Deduplicate once per UTC day using stable key `capacity:storage:YYYY-MM-DD` (see §3.2 for UTC boundary & concurrency guarantees). |
| **Q3** | **Option A — Optional `METRICS_TOKEN` (fail-closed token path)** | Keep `METRICS_TOKEN` optional in `env.ts` (min 16 chars when provided). Startup never depends on Prometheus. When set, allow timing-safe Bearer match; when absent, token auth path fails closed while verified staff with `infrastructure.read` continues working. Never allow unauthenticated access. |
| **Q4** | **Option B — Carry current workspace changes into `feat/monitoring-alerts-infrastructure`** | Preserve all current workspace changes and carry them into `feat/monitoring-alerts-infrastructure` (based on fetched `origin/main`), with intent to eventually publish them together with the branch (eventual publication **NOT** authorized yet; see §3.3 for exact preservation, verified Billing dependency conflict, and verification procedure). |
| **Q5** | **Option A — Outbox-only account status alerts (no fast path)** | Use the critical outbox listener on `identity.tenant_status_changed` as the **single** centralized path for all callers. **Do NOT** add any direct fast path in `adminCustomerService.block()`. |

### 3.2 Storage Capacity Configuration, UTC Boundary & Concurrency Spec (D3, Q1, Q2)
- **Settings in `platform_settings`:**
  - `infrastructure.storage_capacity_bytes`: seeded as `null` (`Prisma.JsonNull`), validated in `setting.schemas.ts` as `positiveInteger.nullable()`.
  - `infrastructure.capacity_threshold_percent`: seeded as `80`, validated as `z.number().finite().gt(0).max(100)`.
- **Missing / `null` / invalid handling (never invent fallback):**
  1. Missing (`NOT_FOUND`) or `null` `infrastructure.storage_capacity_bytes`:
     - `infrastructure-capacity-check` logs structured `warn` (`infrastructure_storage_capacity_not_configured`), emits **zero** alerts, exits cleanly.
     - `GET /admin/v1/infrastructure` returns `capacity: { configured: false, status: "unconfigured", usedBytes, totalCapacityBytes: null, usedPercent: null, thresholdPercent }`.
  2. Non-null invalid `infrastructure.storage_capacity_bytes` (`<= 0`, non-integer, wrong type) OR missing/invalid `infrastructure.capacity_threshold_percent`:
     - Fail closed: logs structured `error` (`infrastructure_capacity_config_invalid`), emits **zero** alerts, never uses any fallback value.
     - `GET /admin/v1/infrastructure` returns `capacity: { configured: false, status: "invalid_config", usedBytes, totalCapacityBytes: null, usedPercent: null, thresholdPercent: null }`.
- **Threshold evaluation & UTC day boundary (Q2=A):**
  - Capture a single timestamp `const evaluatedAt = now()` at evaluation start; compute `const utcDate = evaluatedAt.toISOString().slice(0, 10)` (`YYYY-MM-DD` in UTC).
  - Exact boundary check: `usedStorageBytes / configuredTotalStorageCapacityBytes * 100 >= thresholdPercent` (using BigInt-safe scaled arithmetic so large multi-TB byte values never lose precision).
  - Stable deduplication key: **`capacity:storage:${utcDate}`** (e.g., `capacity:storage:2026-12-07`), hashed into `team_alerts.dedupe_key` (`UNIQUE CHAR(64)`).
  - **UTC boundary behavior:** Within a single UTC calendar day (`00:00:00.000Z` through `23:59:59.999Z`), all 15-minute cron ticks (and any retries or overlapping worker runs) generate the identical key `capacity:storage:YYYY-MM-DD`, so at most **one** alert row and **one** email/messaging-app delivery occurs per UTC day. At `00:00:00.000Z` the next UTC day, if storage utilization is still `>= thresholdPercent`, `utcDate` advances to the next day and emits one fresh daily reminder alert.
  - **Concurrency safety:** Protected at two independent layers: (1) single-runner `system_locks` (`infrastructure_capacity_check`, `FOR UPDATE NOWAIT`) prevents overlapping cron runs; (2) `team_alerts.dedupe_key` `UNIQUE` constraint + deterministic BullMQ `jobId: "team-alert-" + alert.id` + per-channel delivery timestamps (`email_sent_at`, `messaging_app_sent_at`) guarantee idempotency even under simultaneous calls or BullMQ retries.

### 3.3 Q4 — Git Preservation, Dependency Audit & Conflict-Resolution Procedure (NOT Executed in Stage 1)
> **Strict Stage 1 Rule:** No Git state-changing commands (`fetch`, `pull`, `checkout`, `branch`, `stash`, `apply`, `commit`, `push`) have been or will be executed until explicit Stage 2 / Git execution approval. Eventual publication of the branch is intended by the user but remains **unauthorized** until a separate Stage 3 approval with the exact commit message.

#### A. Verified Inventory of Current Workspace Changes (Read-Only Inspection on `feat/send-usage-overage` `ecf1b00` vs `origin/main` `30ddf65`)

| # | Path | Status on `origin/main` | Exact Local Change | External / Missing Code Dependencies | Classification & Handling Assessment |
|---|---|---|---|---|---|
| 1 | `src/modules/billing/subscriptions/subscription.service.send-deferral.test.ts` | **ABSENT** (exists only on `feat/send-usage-overage`) | `+93` lines appended (total 400 lines in worktree) testing `send-overage-dunning` (`409 SEND_OVERAGE_UNPAID`, `assessment_pending`, renewal-invoice lock order) | **YES — BLOCKING COMPATIBILITY DEPENDENCY:** Both the base 307 lines and the new 93 lines test `send-usage-overage` implementation code (`subscription.service.ts` C6 Send deferral, `SEND_OVERAGE_UNPAID` in `error-codes.ts`, `renewal-invoice-supersede.ts`, `send-overage-hold.service.ts`) which is **absent from `origin/main`**. | **Modify/delete conflict guaranteed on stash apply.** Even if materialized as a new 400-line file on `origin/main`, its Jest tests **will fail** without the `feat/send-usage-overage` Billing implementation (see §3.3.C & Blocker B1 below). |
| 2 | `src/modules/send/events/event.repository.ts` | **PRESENT** (identical to `HEAD`) | `+4/-1` lines: passes `{ maxWait: 15_000, timeout: 30_000 }` to `db.$transaction` in `PrismaEventRepository.runResultTransaction` | **NONE** — fully self-contained; applies cleanly to `origin/main`. | Safe to carry into `feat/monitoring-alerts-infrastructure` with zero conflicts and zero extra files needed. |
| 3 | `src/modules/send/events/event.service.test.ts` | **PRESENT** (identical to `HEAD`) | `+2/-1` lines: asserts `db.$transaction` called with `{ maxWait: 15_000, timeout: 30_000 }` | **NONE** — matches item #2; applies cleanly to `origin/main`. | Safe to carry into `feat/monitoring-alerts-infrastructure` with zero conflicts and zero extra files needed. |
| 4 | `.vscode/settings.json` | **UNTRACKED** (not tracked in Git; not in `.gitignore`) | 3 lines: `{ "python.terminal.useEnvFile": true }` | **NONE** | **Local personal IDE setting** (Python extension option in a Node/TypeScript repo). Contains no secrets, but is **not** project configuration and should normally remain local/uncommitted rather than published to `origin` (see Blocker B2 below). |

#### B. Step-by-Step Preservation & Carry-Over Procedure (Executed ONLY After Explicit Stage 2 / Git Approval)
1. **Capture Read-Only Verification Baseline (before any Git mutation):**
   - Record exact SHA-256 checksums and full diffs (`git diff` + full copy of `subscription.service.send-deferral.test.ts` to `<artifact-dir>/scratch/pre-branch-backup/`) so zero bytes can ever be silently lost.
2. **Preserve Tracked Changes Without Discarding or Overwriting:**
   - Stash Send changes separately (cleanly applicable):
     `git stash push -m "send-events-tx-timeout-preserve" -- src/modules/send/events/event.repository.ts src/modules/send/events/event.service.test.ts`
   - Stash Billing change separately:
     `git stash push -m "send-deferral-preserve" -- src/modules/billing/subscriptions/subscription.service.send-deferral.test.ts`
   - Untracked `.vscode/settings.json` is left untouched on disk (never cleaned or deleted).
3. **Fetch Base & Create Target Feature Branch:**
   - `git fetch origin main`
   - Verify `feat/monitoring-alerts-infrastructure` does not already exist locally or remotely (stop and report if it does).
   - `git checkout -b feat/monitoring-alerts-infrastructure origin/main`
   - Verify active branch and clean tracked tree.
4. **Re-apply Preserved Changes Explicitly (No Auto-Ours / Auto-Theirs):**
   - Apply `send-events-tx-timeout-preserve` onto `feat/monitoring-alerts-infrastructure` (expected clean apply; verify LF line endings and exact diff match against Step 1 baseline).
   - Handle `send-deferral-preserve`:
     - Applying a stash whose file (`subscription.service.send-deferral.test.ts`) does not exist in `origin/main` triggers a **`CONFLICT (modify/delete)`**.
     - **Do NOT resolve automatically with ours/theirs.** Because our read-only audit already proved this test file depends on `send-usage-overage` implementation code absent from `origin/main` (Blocker B1), we will **stop and require explicit user direction** on which resolution to apply (see §3.4 Blocker B1) rather than introducing a silently failing test suite or dropping the file.
5. **Verify Zero Lost Changes & Final Branch Integrity:**
   - Compare every preserved file's diff/content on `feat/monitoring-alerts-infrastructure` against the Step 1 checksum/patch baseline (`git diff` + SHA-256 check).
   - Keep both named stashes intact (never `git stash drop`) until the user explicitly confirms everything is verified.
   - Before any future Stage 3 commit/push (which still requires separate explicit Stage 3 approval and exact commit message): run `git status`, `git diff`, `npm run typecheck`, `npm run lint`, `npm run check:circular`, and Jest suites covering both Monitoring and the carried Send/Billing files so every intended file is verified working and explicitly staged by path.

### 3.4 Remaining Blockers / Details Requiring User Input Before Stage 2 Execution

| ID | Blocker / Detail | Verified Fact & Impact | Options Requiring Your Decision |
|---|---|---|---|
| **B1** | **Billing test (`subscription.service.send-deferral.test.ts`) depends on `feat/send-usage-overage` implementation absent from `origin/main`** | Verified read-only: the 400-line test file (307 base lines + 93 new lines) tests `send-usage-overage` features (`C6` deferred Send upgrades, `409 SEND_OVERAGE_UNPAID`, `renewal-invoice-supersede.ts`) that do **not** exist in `origin/main` (`30ddf65`). Carrying ONLY this test file onto a branch based on `origin/main` will cause (1) a `modify/delete` conflict on stash apply, and (2) **guaranteed Jest test failures** on `feat/monitoring-alerts-infrastructure` (red CI). | **Option 1:** Carry the full 400-line `subscription.service.send-deferral.test.ts` onto `feat/monitoring-alerts-infrastructure` (materializing the file cleanly from `feat/send-usage-overage` + your `+93` lines) AND base `feat/monitoring-alerts-infrastructure` on `feat/send-usage-overage` (or wait until `feat/send-usage-overage` is merged into `origin/main`) so its Billing implementation dependencies are present and all tests pass.<br>**Option 2:** Create `feat/monitoring-alerts-infrastructure` from `origin/main`, materialize the full 400-line `subscription.service.send-deferral.test.ts` on it anyway, and accept that that test suite will fail on `origin/main` until `feat/send-usage-overage` is merged (must be explicitly acknowledged before execution).<br>**Option 3:** Carry the two clean Send files (`event.repository.ts`, `event.service.test.ts`) into `feat/monitoring-alerts-infrastructure` (from `origin/main`), and keep `send-deferral-preserve` intact in its named stash for `feat/send-usage-overage` rather than introducing a failing test onto `origin/main`. |
| **B2** | **Whether to publish local `.vscode/settings.json`** | Verified read-only: `.vscode/settings.json` contains only `{ "python.terminal.useEnvFile": true }` — a local Python editor setting unrelated to this TypeScript backend. | **Recommended A:** Keep `.vscode/settings.json` untouched on disk in your workspace, and **exclude** it from Git commits/pushes (never delete it).<br>**B:** Include `.vscode/settings.json` in the tracked files to be committed and pushed with `feat/monitoring-alerts-infrastructure`. |

---

## 4. Existing Functionality and Components to Reuse

- **`src/core/http/create-app.ts`:** Existing Express 5 app factory, middleware chain, `/health` and `/ready` probes.
- **`src/core/queue/queues.ts` & `src/core/queue/schedules.ts`:** Existing `QUEUE_NAMES`, `queues`, `getQueue`, and `SCHEDULED_JOBS` registration.
- **`src/core/auth/staff-auth.ts` & `src/core/auth/permissions.ts`:** Existing `requireStaff`, `requireStaffCan`, `STAFF_PERMISSIONS_MATRIX` (fail-closed; rejects customer JWTs with `403`, unauthenticated with `401`).
- **`src/core/http/validate.ts` & `src/core/http/pagination.ts`:** Existing Zod request validation middleware and cursor pagination conventions.
- **`src/core/logger/logger.ts`:** Existing Pino logger, redaction rules, `logNotification`, and `httpLogger`.
- **`src/core/monitoring/alert-sink.ts`:** Existing `AlertSink` interface / `LogAlertSink` (kept intact for low-level structured operational log alerts across `send/*`).
- **`src/core/events/event-bus.ts` & `src/core/events/outbox.ts`:** Existing transactional outbox and `eventBus.subscribeCritical(...)`.
- **`src/modules/identity/audit/audit.service.ts`:** Existing `auditService.record(...)` for `FR-ADM-02` staff audit logging.
- **`src/modules/platform/settings/setting.service.ts` & `setting.schemas.ts`:** Existing `getSetting`, `platformSettingRoutes`, and Admin settings Zod registry.
- **`src/modules/platform/notifications/template.renderer.ts`:** Existing `renderTemplate` for bilingual `ar`/`en` email rendering from `notification_templates`.
- **`src/integrations/email/index.ts`:** Existing `emailSender` (Send module in real mode, `logEmailSender` in dev/test).
- **`prisma/seed/platform.seed.ts`:** Existing `send.ip_blocklisted` and `send.domain_blocklisted` templates and platform settings seed pipeline.
- **`src/modules/storage/pools/` & `src/modules/meetings/`:** Extend each module's public `index.ts` with its own staff infrastructure read helper rather than querying foreign tables from `platform`.

---

## 5. Files / Modules to Create or Modify and Their Responsibilities

### 5.1 Core (`src/core/`)
| Action | File | Responsibility |
|---|---|---|
| Modify | `src/core/http/create-app.ts` | Add HTTP metrics middleware hook; fix `GET /ready` with parallel bounded timeouts, remove `NODE_ENV=test` Redis skip, return `503` naming failed part(s), support injectable `readiness` checkers and optional `/metrics` mount. |
| Create | `src/core/monitoring/metrics.ts` | `prom-client` registry (D1=A): HTTP request counter, latency histogram, error counter by normalized Express route pattern; BullMQ queue gauges (`waiting`, `active`, `delayed`, `failed`) across all 11 `QUEUE_NAMES` + failed jobs count; strict route normalization & PII guard (`unmatched` for 404s); `resetMetrics()` for tests. |
| Create | `src/core/monitoring/metrics.middleware.ts` | Express middleware timing each request and recording method, normalized route pattern (`baseUrl + route.path` or `"unmatched"`), and status code on response `finish`. |
| Create | `src/core/monitoring/metrics.routes.ts` | `GET /metrics` handler + dual auth guard (D2=A, Q3=A: timing-safe `Authorization: Bearer <METRICS_TOKEN>` when configured — failing closed when unset — OR `requireStaff` + `requireStaffCan("infrastructure.read")`; `401` unauthenticated, `403` customer token or unauthorized staff role); sets `Content-Type: text/plain; version=0.0.4; charset=utf-8` and `Cache-Control: no-store`. |
| Create | `src/core/monitoring/failed-jobs.service.ts` | BullMQ queue counts collector (all 11 `QUEUE_NAMES` with timeout), failed-jobs listing with strict ID-only `data` sanitizer, and failed-job retry (`job.retry("failed", { resetAttemptsMade: true })` with state verification). |
| Create | `src/core/monitoring/index.ts` | Public exports for monitoring metrics, middleware, routes, failed jobs service, and `alertSink`. |
| Modify | `src/core/auth/permissions.ts` | Add `infrastructure.read` (`super_admin`, `deliverability`, `support`) and `infrastructure.queues.retry` (`super_admin` only) to `StaffPermissionAction`, `ALL_STAFF_ACTIONS`, and `STAFF_PERMISSIONS_MATRIX` (D6=A). |
| Modify | `src/core/events/events.ts` | Add `statusChangedAt: string` to `"identity.tenant_status_changed"` payload for deterministic per-transition deduplication (D7=A, Q5=A). |
| Modify | `src/core/errors/error-codes.ts`, `messages.ar.ts`, `messages.en.ts` | Add `QUEUE_NOT_FOUND` (404), `JOB_NOT_FOUND` (404), `JOB_NOT_FAILED` (409) with bilingual `ar`/`en` messages. |
| Modify | `src/core/queue/schedules.ts` | Register `infrastructure-capacity-check` repeatable job on `maintenance` queue (`*/15 * * * *`). |
| Modify | `src/config/env.ts` & `.env.example` | Add `READY_CHECK_TIMEOUT_MS` (default `2000`, bounded `100..30000`), `METRICS_TOKEN` (optional string, min 16 chars if provided; Q3=A), `MESSAGING_APP_PROVIDER` (`"fake" \| "real"`, default `"fake"`, refused `"fake"` in `production`). |
| Modify | `src/core/logger/logger.ts` | (Additive, aligned with Architecture §17) Include `tenantId`, `userId`, `staffId`, and normalized `route` in `httpLogger.customProps` (preserving existing redaction & `/s/<token>` + `/invitations/<token>` masking from `origin/main`). |

### 5.2 Integrations (`src/integrations/messaging-app/`)
| Action | File | Responsibility |
|---|---|---|
| Create | `src/integrations/messaging-app/messaging-app.interface.ts` | `MessagingAppMessage` & `MessagingAppSender` interface with normative BR-26 PII prohibition JSDoc. |
| Create | `src/integrations/messaging-app/log.messaging-app.ts` | `LogMessagingAppSender` fake adapter logging via `logNotification({ channel: "messaging_app", ... })` and recording sent messages in memory for tests (`getSent()`, `reset()`). |
| Create | `src/integrations/messaging-app/index.ts` | Provider selector (`MESSAGING_APP_PROVIDER`: `"fake"` vs `"real"`), `getMessagingAppSender`, `setMessagingAppSender`, `resetMessagingAppSender`, and `messagingAppSender` proxy (matching `src/integrations/mail-server/index.ts`). |

### 5.3 Platform Alerts & Admin Infrastructure (`src/modules/platform/`)
| Action | File | Responsibility |
|---|---|---|
| Create | `src/modules/platform/alerts/team-alert.types.ts` | Closed `TeamAlertCause` union (`account_suspended`, `account_blocked`, `ip_blocklisted`, `domain_blocklisted`, `reconciliation_mismatch`, `capacity_threshold_exceeded`), severity, cause-to-role map (D5=A), input/DTO types. |
| Create | `src/modules/platform/alerts/team-alert.repository.ts` | Prisma repository for `team_alerts` (idempotent insert on `dedupe_key`, cursor-paginated latest list, atomic claim & per-channel completion updates, active `staff_users` email lookup by role). |
| Create | `src/modules/platform/alerts/team-alert.service.ts` | Single `raiseTeamAlert(input)` entry point: persists `team_alerts` row (idempotent on `dedupe_key`), enqueues `team.alert` (`{ alertId }`, IDs only) on `QUEUE_NAMES.NOTIFICATIONS`, and formats strictly BR-26 safe external messaging-app text (cause, severity, counts, internal IDs only). |
| Create | `src/modules/platform/alerts/team-alert.jobs.ts` | `TEAM_ALERT_JOB_NAME = "team.alert"` processor on `notifications` queue: atomic claim lease, resolves active staff emails by cause roles + optional `alerts.team_emails` (deduped), renders bilingual email via `notification_templates` and sends (recording `email_sent_at`), sends BR-26 safe message via `messagingAppSender` (recording `messaging_app_sent_at`), marks `sent` when both complete; completely idempotent on duplicate/retry execution. |
| Create | `src/modules/platform/alerts/capacity-check.service.ts` | **Storage-only capacity check (D3=B, Q1=A, Q2=A):** evaluates `usedStorageBytes / configuredTotalStorageCapacityBytes * 100 >= thresholdPercent` (`80%`) against `infrastructure.storage_capacity_bytes` (`null` until configured — never invents fallback) and `infrastructure.capacity_threshold_percent`; raises `capacity_threshold_exceeded` via `raiseTeamAlert` with stable key `capacity:storage:YYYY-MM-DD` (UTC). Single-runner guarded via `system_locks`. |
| Modify | `src/modules/platform/platform.events.ts` | Implement `registerPlatformEventListeners()` subscribing critically to `identity.tenant_status_changed` as the **sole** trigger for `suspended`/`blocked` transitions using `statusChangedAt` for per-transition deduplication (D7=A, Q5=A). |
| Modify | `src/modules/platform/settings/setting.schemas.ts` | Register Zod validation schemas for `infrastructure.capacity_threshold_percent` (`> 0 && <= 100`), `infrastructure.storage_capacity_bytes` (`positiveInteger.nullable()`, Q1=A), and `alerts.team_emails` (`z.array(z.string().email())`, D5=A). No meetings/queue capacity settings. |
| Modify | `src/modules/platform/index.ts` | Export `raiseTeamAlert`, `TEAM_ALERT_JOB_NAME`, `processTeamAlertJob`, `registerPlatformEventListeners`, `runInfrastructureCapacityCheck`, and team alert types. |
| Create | `src/modules/platform/admin/infrastructure.schemas.ts` | Zod schemas for queue name param (`ALL_QUEUE_NAMES`), jobId param, failed-jobs list query (`limit`, `offset`), and alerts list query (`limit`, `cursor`, `cause`). |
| Create | `src/modules/platform/admin/infrastructure.service.ts` | Aggregates DI-injected storage summary, DI-injected live meetings summary, BullMQ queue counts, latest `team_alerts`, storage capacity utilization status (`configured` / `unconfigured` / `invalid_config`), and `bandwidth: null` / `serverLoad: null` / `unavailableMetrics: ["bandwidth", "serverLoad"]` (D4=A); coordinates failed-jobs list and audited retry (`auditService.record` with `actor_staff_id`). |
| Create | `src/modules/platform/admin/infrastructure.controller.ts` | Express controllers following `admin.controller.ts` / `overview.controller.ts` conventions (`{ success: true, data, pagination? }`). |
| Create | `src/modules/platform/admin/infrastructure.routes.ts` | `createAdminInfrastructureRoutes(deps)` factory mounted on `/admin/v1/infrastructure` (`requireStaff` + `requireStaffCan("infrastructure.read" | "infrastructure.queues.retry")` + `validate(...)`). |

### 5.4 Domain Modules (Minimal, Boundary-Respecting Extensions)
| Action | File | Responsibility |
|---|---|---|
| Modify | `src/modules/identity/tenants/tenant-status.service.ts` | Capture `const statusChangedAt = new Date()` once, store on `tenants.status_changed_at`, and include `statusChangedAt: statusChangedAt.toISOString()` in `identity.tenant_status_changed` outbox payload (Q5=A; `adminCustomerService.block()` stays untouched). |
| Modify | `src/modules/billing/payments/reconciliation.service.ts` | On `status === "mismatch"`, after `this.repo.upsertRun(...)` commits, call `raiseTeamAlert(...)` (injectable dep, default from `platform/index.ts`) with `dedupeKey: "reconciliation-mismatch:" + run.id` and counts/IDs only. |
| Modify | `src/modules/send/ip-pools/ip-pool.jobs.ts` | Replace the per-staff `notifyFn` loop in `handleBlocklistListed` with a single `raiseTeamAlert(...)` call for both `ip` and `domain` listings (D8=A), preserving transition `dedupeKey`, `["deliverability", "super_admin"]` recipient roles, and existing `send.ip_blocklisted` / `send.domain_blocklisted` email templates. |
| Modify | `src/modules/storage/pools/pool.repository.ts`, `pool.service.ts`, `src/modules/storage/index.ts` | Add `getInfrastructureStorageSummary()` reading ONLY `storage_pools` (`SUM(used_bytes)`, `SUM(base_bytes + extra_bytes)`, pool count, grouped by `kind: mail | drive`, plus combined `totalUsedBytes`). |
| Modify | `src/modules/meetings/meetings/meeting.repository.ts`, `meeting.service.ts`, `src/modules/meetings/index.ts` | Add `getInfrastructureLiveMeetings()` reading ONLY `meetings`, `meeting_participants` (`left_at IS NULL`), and `meeting_quality_stats` for `status = "live"` meetings (counts, avg latency, and bounded list of live meetings with active participant counts & quality stats — for screen 11.7 display only). |

### 5.5 Composition Roots & Prisma
| Action | File | Responsibility |
|---|---|---|
| Modify | `src/apps/api.ts` | Wire `createAdminInfrastructureRoutes({ getStorageSummary: getInfrastructureStorageSummary, getLiveMeetings: getInfrastructureLiveMeetings })` onto `staffRouter` (`/admin/v1/infrastructure`); mount `metricsRoutes` onto `createApp(...)` (`/metrics`). |
| Modify | `src/apps/worker.ts` | Dispatch `TEAM_ALERT_JOB_NAME` (`team.alert`) on `QUEUE_NAMES.NOTIFICATIONS`; dispatch `INFRASTRUCTURE_CAPACITY_CHECK_JOB` on `QUEUE_NAMES.MAINTENANCE` (injecting `getInfrastructureStorageSummary` only — per D3=B); call `registerPlatformEventListeners()` in `startWorker()`. |
| Modify | `prisma/schema/platform.prisma` | Add `TeamAlertCause`, `TeamAlertSeverity`, `TeamAlertStatus` enums and `TeamAlert` (`team_alerts`) model. |
| Create | `prisma/migrations/<timestamp>_team_alerts/migration.sql` | Prepared SQL migration creating `team_alerts` with indexes and `UNIQUE(dedupe_key)` (prepared only in Stage 2 — **not** executed without Pre-PR Verification Gate approval). |
| Modify | `prisma/seed/platform.seed.ts` | Add idempotent seeds for `infrastructure.storage_capacity_bytes` (`Prisma.JsonNull` / `null`, Q1=A), `infrastructure.capacity_threshold_percent` (`80`, Q2=A), `alerts.team_emails` (`[]`, D5=A), and bilingual `ar`/`en` email templates (`team.alert.account_suspended`, `team.alert.account_blocked`, `team.alert.reconciliation_mismatch`, `team.alert.capacity_threshold`). |

---

## 6. Integrations and Dependencies

- **New npm package (Confirmed D1=A; NOT installed in Stage 1):** `prom-client` (installed only after explicit Stage 2 approval).
- **New internal integration adapter:** `src/integrations/messaging-app/` (`MessagingAppSender` + `LogMessagingAppSender`).
- **Existing integrations reused:** `emailSender` (`src/integrations/email/`), `db` (Prisma/MySQL), `redisConnection` & `queues` (ioredis/BullMQ).
- **Dependency DAG verification (zero cycles):**
  - `core/monitoring` → `core/queue`, `core/auth`, `core/logger`, `config/env` (never imports `modules/*`).
  - `integrations/messaging-app` → `core/logger`, `config/env` (never imports `modules/*`).
  - `platform/alerts` → `core/db`, `core/queue`, `core/logger`, `integrations/email`, `integrations/messaging-app`, `platform/settings`, `platform/notifications/template.renderer` (never imports `identity`, `billing`, `send`, `storage`, `meetings`).
  - `platform/admin/infrastructure.*` → `core/monitoring`, `core/auth`, `platform/alerts`, `platform/settings`, `identity/audit/audit.service.js` (same direct file import already used by `platform/notifications/notification.service.ts`), and receives `storage` + `meetings` readers via DI from `src/apps/api.ts`.
  - `billing`, `send`, `identity` → `platform/index.ts` (strictly downward to lowest module per Architecture §5).
  - `npm run check:circular` verified at `0` cycles.

---

## 7. Database and Prisma Schema Changes

### 7.1 New Model in `prisma/schema/platform.prisma`
```prisma
enum TeamAlertCause {
  account_suspended
  account_blocked
  ip_blocklisted
  domain_blocklisted
  reconciliation_mismatch
  capacity_threshold_exceeded
}

enum TeamAlertSeverity {
  warning
  critical
}

enum TeamAlertStatus {
  queued
  sending
  sent
  failed
}

/// Platform-wide operational alerts for the Meta Software team (FR-ADM-04, §16, §17).
/// No tenant_id FK (platform-wide table, Architecture §11.1).
/// `details` stores ONLY non-PII counts, codes, and internal IDs (BR-26).
model TeamAlert {
  id                  String            @id @default(uuid()) @db.Char(36)
  cause               TeamAlertCause
  severity            TeamAlertSeverity @default(critical)
  dedupeKey           String            @unique(map: "team_alerts_dedupe_key_uq") @map("dedupe_key") @db.Char(64)
  templateKey         String            @map("template_key") @db.VarChar(100)
  /// Staff roles targeted for email delivery (JSON string array, e.g. ["super_admin","finance"]).
  recipientRoles      Json              @map("recipient_roles")
  /// Strictly non-PII structured metadata: internal IDs, counts, percentages, list names, run dates.
  details             Json
  status              TeamAlertStatus   @default(queued)
  attempts            Int               @default(0)
  claimedAt           DateTime?         @map("claimed_at") @db.DateTime(3)
  emailSentAt         DateTime?         @map("email_sent_at") @db.DateTime(3)
  messagingAppSentAt  DateTime?         @map("messaging_app_sent_at") @db.DateTime(3)
  sentAt              DateTime?         @map("sent_at") @db.DateTime(3)
  failureReason       String?           @map("failure_reason") @db.VarChar(500)
  createdAt           DateTime          @default(now()) @map("created_at") @db.DateTime(3)
  updatedAt           DateTime          @updatedAt @map("updated_at") @db.DateTime(3)

  @@index([createdAt, id], map: "team_alerts_created_id_idx")
  @@index([cause, createdAt], map: "team_alerts_cause_created_idx")
  @@index([status, createdAt], map: "team_alerts_status_created_idx")
  @@map("team_alerts")
}
```

### 7.2 Migration & Prisma Generation Boundary
- During Stage 2, we will **only** edit `prisma/schema/platform.prisma`, prepare `prisma/migrations/<timestamp>_team_alerts/migration.sql`, and update `prisma/seed/platform.seed.ts`.
- **Forbidden in Stage 1 & Stage 2:** `prisma migrate deploy`, `prisma migrate dev`, `prisma generate`, `npm run db:seed`. Any typechecking or real-DB integration checks that depend on `prisma generate` or applying the `team_alerts` migration will be documented and deferred to a separately approved **Pre-PR Verification Gate**.

---

## 8. API Endpoints and Validation Changes

| Method | Full Path | Auth & Permission | Validation (Zod `.strict()`) | Purpose & Response |
|---|---|---|---|---|
| `GET` | `/health` | Public (liveness) | None | Unchanged: `200 { status: "ok", uptime, timestamp }`. |
| `GET` | `/ready` | Public (readiness) | None | Parallel MySQL `SELECT 1` + Redis `PING` with bounded timeout. `200 { status: "ready", checks: { database: "ok", redis: "ok" } }` or `503 { status: "unavailable", checks: { database, redis }, failed: [...] }`. |
| `GET` | `/metrics` | `Authorization: Bearer <METRICS_TOKEN>` (timing-safe when set; fails closed when unset) **OR** `requireStaff` + `requireStaffCan("infrastructure.read")` (D2=A, Q3=A) | None | `200 text/plain; version=0.0.4` Prometheus metrics (`prom-client`: request count, latency histogram, errors, all 11 BullMQ queue gauges). No PII. `401` unauthenticated, `403` customer token or unauthorized staff role. |
| `GET` | `/admin/v1/infrastructure` | `requireStaff` + `requireStaffCan("infrastructure.read")` (D6=A) | None | Screen 11.7 composite overview: `{ success: true, data: { queues, failedJobsTotal, storage, liveMeetings, capacity, latestAlerts, bandwidth: null, serverLoad: null, unavailableMetrics: ["bandwidth", "serverLoad"] } }`. |
| `GET` | `/admin/v1/infrastructure/alerts` | `requireStaff` + `requireStaffCan("infrastructure.read")` (D6=A) | `query`: `{ limit?: 1..100 (default 20), cursor?: string, cause?: TeamAlertCause }` | Cursor-paginated list of `team_alerts`: `{ success: true, data: [...], pagination: { nextCursor, limit } }`. |
| `GET` | `/admin/v1/infrastructure/queues/:queueName/failed` | `requireStaff` + `requireStaffCan("infrastructure.read")` (D6=A) | `params`: `{ queueName: z.enum(ALL_QUEUE_NAMES) }`, `query`: `{ limit?: 1..100 (default 20), offset?: int >= 0 (default 0) }` | Lists failed jobs in the specified queue: `{ success: true, data: [{ id, name, reason, attempts, maxAttempts, failedAt, createdAt, data }], pagination: { offset, limit, total } }`. `data` contains sanitized IDs/codes only. |
| `POST` | `/admin/v1/infrastructure/queues/:queueName/failed/:jobId/retry` | `requireStaff` + `requireStaffCan("infrastructure.queues.retry")` (`super_admin` only, D6=A) | `params`: `{ queueName: z.enum(ALL_QUEUE_NAMES), jobId: z.string().min(1).max(200) }` | Retries a failed BullMQ job (`resetAttemptsMade: true`) and writes `audit_log` (`staff.failed_job_retried`, `actor_staff_id`). `200 { success: true, data: { queueName, jobId, jobName, retried: true } }`. Errors: `404 JOB_NOT_FOUND`, `409 JOB_NOT_FAILED`. |

---

## 9. Authentication, Authorization, Security, and Tenant Isolation

- **Fail-Closed Staff Auth (D6=A):** Every `/admin/v1/infrastructure*` route mounts behind router-level `requireStaff` AND repeats `requireStaff` + `requireStaffCan(...)` on the route itself (matching `admin.routes.ts`). Unauthenticated requests → `401 UNAUTHORIZED`; customer JWTs → `403 FORBIDDEN`; unauthorized staff roles (`finance`, `sales` on read; non-`super_admin` on retry) → `403 FORBIDDEN`.
- **Metrics Endpoint Protection (D2=A, Q3=A):** `GET /metrics` refuses unauthenticated requests (`401`) and customer tokens (`403`). Static `METRICS_TOKEN` is optional in `env.ts`; when set, comparison uses `crypto.timingSafeEqual` over SHA-256 digests so token length and bytes never leak via timing. When `METRICS_TOKEN` is unset (or does not match), the static-token path fails closed and falls through to `requireStaff` + `requireStaffCan("infrastructure.read")` — which cleanly returns `403` for valid customer tokens and `401` for invalid/unknown tokens.
- **No Sensitive Data in Metrics or `/ready`:**
  - `/ready` never returns raw MySQL/Redis error messages or stack traces (only component names `"database"` / `"redis"` and `"ok"` / `"unavailable"`).
  - Metrics labels are restricted to `{ method, route, status_code }` and `{ queue, state }` — `route` is strictly the Express route pattern (`req.baseUrl + req.route.path`) or `"unmatched"` (never `req.originalUrl` or `req.path`), preventing both PII leaks and metric cardinality bombs.
- **BR-26 External Messaging-App Data Minimization (`§37.1`, `L-09`, D8=A):**
  - `buildExternalMessagingAlertText(...)` constructs messages strictly from an allowlist of non-PII fields (`cause`, `severity`, `alertId`, `tenantId`, `targetType`, `targetId`, `checkId`, `listName`, `runId`, `runDate`, `differencePiasters`, `mismatchCount`, `usedBytes`, `totalCapacityBytes`, `usedPercent`, `thresholdPercent`).
  - Explicitly forbids and asserts in unit tests that customer names, emails, phone numbers, customer domain names, and message bodies never appear in external messaging-app payloads.
- **Failed Jobs Data Sanitization:**
  - `sanitizeFailedJobData(raw)` projects only safe identifier/scalar keys (allowlisted suffixes/keys, e.g., `*Id`, `*Ids`, `task`, `kind`, `type`, `action`, `queue`, `version`, `month`, `date`, `threshold`, `count`) and drops all PII/secret keys (`email`, `phone`, `destination`, `vars`, `contactName`, `password`, `token`, `secret`, `html`, `text`, `body`, `raw`).
- **Tenant Isolation:**
  - All new endpoints are platform-wide staff endpoints (`/admin/v1/*`) and operational probes (`/health`, `/ready`, `/metrics`). No customer tenant data is exposed to another tenant; storage totals and live meetings aggregate platform-wide metadata for authorized Meta Software staff only (per Architecture §11.1 rule 5).
- **Audit Logging (`FR-ADM-02`):**
  - `POST /admin/v1/infrastructure/queues/:queueName/failed/:jobId/retry` records `audit_log` with `actor_staff_id = ctx.actor.staffId`, `action = "staff.failed_job_retried"`, `targetType = "queue_job"`, `targetId = "${queueName}:${jobId}"`, `after = { queueName, jobId, jobName }`.

---

## 10. Concurrency Risks, Invariants, Locking (`L1` → `L8`), Constraints, and Retry Strategy

1. **Alert Deduplication (`team_alerts.dedupe_key` UNIQUE):**
   - **Shared resource & invariant:** Each distinct operational alert cause instance (same tenant status transition `(tenantId, to, statusChangedAt)`, same blocklist check transition, same reconciliation mismatch `run.id`, same storage capacity UTC day `capacity:storage:YYYY-MM-DD`) must produce **at most one** `team_alerts` row and **at most one** delivery per channel (email + messaging app).
   - **Race condition:** Simultaneous outbox relay retries or overlapping 15-minute capacity-check workers calling `raiseTeamAlert` concurrently with the same logical key.
   - **Protection:** SHA-256 `dedupe_key CHAR(64)` with `UNIQUE` index `team_alerts_dedupe_key_uq`. `P2002` catches concurrent inserts and returns the existing alert cleanly. BullMQ enqueue uses deterministic `jobId: "team-alert-" + alert.id`.
2. **Idempotent / Crash-Safe Alert Delivery (`processTeamAlertJob`):**
   - **Race condition:** Job runs twice concurrently or retries after email succeeded but messaging-app failed (or vice versa).
   - **Protection:** Atomic conditional claim (`UPDATE team_alerts SET status = 'sending', claimed_at = NOW() WHERE id = ? AND status IN ('queued', 'failed')` or stale claim expiry > 5 min). Before each channel sends, check `emailSentAt === null` / `messagingAppSentAt === null`, and persist `emailSentAt = NOW()` immediately after email delivery succeeds and `messagingAppSentAt = NOW()` immediately after messaging-app succeeds. A second run after both timestamps are set is a guaranteed no-op.
3. **Storage Capacity Check Single-Runner Guard & UTC Day Consistency (Q2=A):**
   - Uses existing `system_locks` table (`SELECT name FROM system_locks WHERE name = 'infrastructure_capacity_check' FOR UPDATE NOWAIT` inside a transaction — same pattern as `withSendSystemLock`), preventing overlapping 15-minute cron runs across worker replicas.
   - Stable daily key `capacity:storage:YYYY-MM-DD` (derived from a single UTC timestamp per run) prevents repeated alerts within the same UTC day even across retries or worker restarts.
   - No `L1`–`L8` customer entity locks are acquired by monitoring, alerts, or infrastructure reads (strictly read-only aggregates on `storage_pools` / `meetings`).
4. **Concurrent Failed-Job Retry:**
   - Two staff clicking Retry on the same failed job simultaneously: BullMQ's atomic Lua `job.retry("failed", { resetAttemptsMade: true })` succeeds for only one caller and throws a state error for the second, mapped cleanly to `409 JOB_NOT_FAILED` (no duplicate audit row written when retry fails).

---

## 11. Error Handling, Logging, and Background-Job Behavior

- **Error Handling:** Use `AppError` with centralized bilingual error codes (`QUEUE_NOT_FOUND`, `JOB_NOT_FOUND`, `JOB_NOT_FAILED`, `UNAUTHORIZED`, `FORBIDDEN`, `VALIDATION_FAILED`).
- **Logging (`Architecture §17`):**
  - Keep Pino structured JSON logs; enhance `httpLogger.customProps` additively to include `tenantId`, `userId`, `staffId`, and normalized `route` (never logging raw tokens or secrets).
  - Preserve existing `worker.on("failed", ...)` listener and add structured logging inside `processTeamAlertJob` and `runInfrastructureCapacityCheck`.
- **Background Jobs:**
  - `team.alert` on `QUEUE_NAMES.NOTIFICATIONS`: payload `{ alertId }` (IDs only), inherits 5 attempts with exponential backoff (`1000ms`), stays in failed list if all 5 attempts fail (`removeOnFail: { count: 5000 }`).
  - `infrastructure-capacity-check` on `QUEUE_NAMES.MAINTENANCE`: repeatable cron `*/15 * * * *`, single-runner via `system_locks`, **storage-only (D3=B, Q1=A, Q2=A)**; skips cleanly with structured `warn`/`error` log when `infrastructure.storage_capacity_bytes` is `null`, missing, or invalid (never inventing a fallback value).
  - Worker registration: `registerPlatformEventListeners()` registered in `src/apps/worker.ts` (worker-only, matching Send/Billing/Domains/Mail listeners).

---

## 12. Automated Testing Strategy

All unit and supertest route tests run offline in Stage 2 (no DB migrations or live DB writes required):
1. **Readiness & Liveness (`src/core/http/create-app.test.ts` + updated `tests/integration/health.test.ts`):**
   - `GET /health` returns `200` even when MySQL and Redis fail.
   - `GET /ready` returns `200` when both succeed.
   - `GET /ready` returns `503` naming `"redis"` quickly when Redis rejects OR hangs (fake that never resolves).
   - `GET /ready` returns `503` naming `"database"` quickly when MySQL rejects OR hangs (fake that never resolves).
   - `GET /ready` returns `503` naming both `["database", "redis"]` when both fail, with zero leaked internal error strings.
   - Verified under `NODE_ENV=test` (proving the old test bypass is gone).
2. **Metrics (`src/core/monitoring/metrics.test.ts`):**
   - Records request count, latency histogram, and error count per normalized route pattern (e.g., `GET /api/v1/users/123e4567-...` produces label `route="/api/v1/users/:id"`, never raw UUID).
   - Unmatched 404 URLs (e.g., `/api/v1/unknown/user@example.com`) produce label `route="unmatched"` (never the email or raw path).
   - Exposes `waiting`, `active`, `delayed`, `failed` counts for all 11 queues in `QUEUE_NAMES` and failed job counts.
   - Asserts output body contains zero tenant IDs, zero emails, and zero raw UUIDs.
   - Authorization tests (D2=A, Q3=A): unauthenticated → `401`, customer JWT → `403`, wrong `METRICS_TOKEN` → `401`, valid `METRICS_TOKEN` → `200`, `METRICS_TOKEN` unset → token auth fails closed (`401`) while staff JWT with `infrastructure.read` (`super_admin`, `deliverability`, `support`) → `200`, unauthorized staff role (`finance`, `sales`) → `403`.
3. **Failed Jobs & Retry (`src/core/monitoring/failed-jobs.service.test.ts`):**
   - Simulates a job exhausting 5 attempts and appearing in the queue's failed list with sanitized ID-only `data` (verifying PII fields like `email`/`destination`/`vars` are stripped).
   - Retrying a failed job (`super_admin`) calls `job.retry("failed", { resetAttemptsMade: true })`, runs it again, and writes `audit_log` with `actor_staff_id`.
   - Non-`super_admin` staff (`support`, `deliverability`) and customer tokens receive `403` on retry.
   - Retrying missing job → `404 JOB_NOT_FOUND`; retrying non-failed job → `409 JOB_NOT_FAILED`; unknown queue → `422`.
4. **Team Alerts, Messaging-App Integration & Storage Capacity Check (`team-alert.service.test.ts`, `team-alert.jobs.test.ts`, `capacity-check.service.test.ts`, `log.messaging-app.test.ts`):**
   - Each alert cause (account suspended, account blocked, IP blocklisted, domain blocklisted, reconciliation mismatch, storage capacity `>= 80%`) raises one alert, persists once, and delivers via **both** email (to cause-specific active staff roles + `alerts.team_emails`) and messaging-app fake.
   - Running `processTeamAlertJob` twice sends only **one** email batch and **one** messaging-app message (second run is a no-op).
   - Partial failure test: if messaging-app throws on attempt 1 after email succeeded, attempt 2 sends ONLY messaging-app and does NOT duplicate email.
   - BR-26 assertion: external messaging-app text contains ONLY cause, severity, counts, and internal IDs — asserts zero customer names, emails, domain names, or message content.
   - Storage capacity check (D3=B, Q1=A, Q2=A): `< 80%` → no alert; exact `80%` and `> 80%` → raises one alert with key `capacity:storage:YYYY-MM-DD`; running again on the same UTC day deduplicates to one alert; advancing clock across UTC midnight (`YYYY-MM-(DD+1)`) raises a fresh alert; `null`/missing/invalid `infrastructure.storage_capacity_bytes` → logs warning/error and emits **zero** alerts (no fallback value); verifies meetings/participants/queues are never evaluated by capacity check.
5. **Caller Integration Tests (updated existing suites):**
   - `src/modules/identity/tenants/tenant-status.service.test.ts` + `platform.events.test.ts`: status change to `suspended` or `blocked` emits `statusChangedAt` and triggers one team alert via the outbox listener; change to `active` or `restricted` triggers none; `adminCustomerService.block()` does not invoke any separate fast-path alert.
   - `src/modules/send/ip-pools/ip-pool.jobs.test.ts`: `handleBlocklistListed` calls `raiseTeamAlert` once for both IP and domain listings (no duplicate direct `notify()` emails).
   - `src/modules/billing/payments/reconciliation.service.test.ts`: mismatch calls `raiseTeamAlert` once; clean run calls none.
6. **Infrastructure Page 11.7 Routes & Module Reads (`infrastructure.routes.test.ts`, `storage`, `meetings` unit tests):**
   - Returns queue counts (all 11 queues), failed jobs total, latest alerts, storage totals (from `storage` read), storage capacity status (`configured` / `unconfigured` / `invalid_config`), live meetings & participants (from `meetings` read), and `bandwidth: null`, `serverLoad: null`, `unavailableMetrics: ["bandwidth", "serverLoad"]` (D4=A).
   - Staff RBAC (D6=A): refuses unauthenticated (`401`), customer tokens (`403`), and unauthorized staff roles (`finance`, `sales` → `403`); allows `super_admin`, `deliverability`, `support` on read and `super_admin` only on retry.
7. **Offline Static & Structural Checks (Stage 2):**
   - `npx prisma validate`
   - `npm run check:circular` (`0` cycles)
   - `npm run lint`
   - `npm run typecheck` (noting any Prisma Client `TeamAlert` generation dependency)
   - Targeted Jest unit/route suites (including carried Send tests, and reporting Billing test compatibility per B1 resolution).
8. **Deferred to Separately Approved Pre-PR Verification Gate:**
   - `prisma migrate deploy` (apply `team_alerts` migration to authorized test DB), `prisma generate`, `npm run db:seed`, and live MySQL + real Redis integration tests (stopping/disconnecting real Redis against `/ready`, real BullMQ 5-attempt failure + retry).

---

## 13. Documentation Deliverables (Stage 2)

After explicit Stage 2 approval and implementation:
- `AGENT/PR/monitoring-alerts-infrastructure.md` (10-section PR template)
- `AGENT/features/monitoring-alerts-infrastructure/IMPLEMENTATION_REPORT.md` (with all 4 mandatory history sections)
- `AGENT/features/monitoring-alerts-infrastructure/HANDOFF.md` (12-section template, kept updated at every boundary)
- `AGENT/api/testing/monitoring-alerts-infrastructure-api.md` (full HTTP contracts for `/ready`, `/metrics`, `/admin/v1/infrastructure*`)
- `AGENT/project-context/` updates (`API_ARCHITECTURE.md`, `BACKGROUND_JOBS_AND_EVENTS.md`, `MODULE_DEPENDENCIES.md`, `EXTERNAL_INTEGRATIONS.md`, `CONFIGURATION_REFERENCE.md`, `NOTIFICATIONS.md`)
- `docs/postman/Mail-Real all team.postman.json` updated with the new/modified endpoints and JSON-validated.

---

## 14. Implementation Order and Dependencies (Executed Only After Explicit Stage 2 / Git Approval)

1. **Pre-Stage-2 Git Setup (per confirmed Q4=B & resolved B1/B2):** Capture read-only backup diffs/checksums, stash Send and Billing changes separately (`send-events-tx-timeout-preserve`, `send-deferral-preserve`), fetch `origin/main`, create `feat/monitoring-alerts-infrastructure` from `origin/main` (or confirmed base per B1), apply preserved changes with explicit conflict inspection (stopping if unresolved), verify zero lost bytes against baseline, and re-read `src/apps/{api,worker}.ts`, `src/core/logger/logger.ts`, and `src/modules/storage/index.ts` on the created branch.
2. **Dependencies & Config:** Install `prom-client` (D1=A); update `src/config/env.ts` (optional `METRICS_TOKEN`, Q3=A), `.env.example`, `src/core/errors/*`, `src/core/auth/permissions.ts` (D6=A).
3. **Database & Seed Files (source only, not executed):** Add `TeamAlert` model in `prisma/schema/platform.prisma`, prepare migration SQL, add settings (`infrastructure.storage_capacity_bytes = null`, `infrastructure.capacity_threshold_percent = 80`, `alerts.team_emails = []`) & email templates to `prisma/seed/platform.seed.ts` + `src/modules/platform/settings/setting.schemas.ts`.
4. **Core Readiness, Metrics & Failed Jobs:**
   - Fix `GET /ready` in `src/core/http/create-app.ts`.
   - Build `src/core/monitoring/{metrics,metrics.middleware,metrics.routes,failed-jobs.service,index}.ts` (D1=A, D2=A, Q3=A).
   - Add additive structured HTTP log fields to `src/core/logger/logger.ts`.
5. **Messaging-App Integration:** Build `src/integrations/messaging-app/{messaging-app.interface,log.messaging-app,index}.ts`.
6. **Platform Team Alerts & Storage Capacity Check:**
   - Build `src/modules/platform/alerts/{team-alert.types,team-alert.repository,team-alert.service,team-alert.jobs,capacity-check.service}.ts` (D3=B, D5=A, Q1=A, Q2=A).
   - Implement `src/modules/platform/platform.events.ts` (D7=A, Q5=A — outbox-only single path) and export via `src/modules/platform/index.ts`.
7. **Wire Alert Causes:**
   - `identity/tenants/tenant-status.service.ts` (`statusChangedAt` in outbox event).
   - `send/ip-pools/ip-pool.jobs.ts` (move IP + domain `handleBlocklistListed` onto `raiseTeamAlert`, D8=A).
   - `billing/payments/reconciliation.service.ts` (call `raiseTeamAlert` on mismatch).
8. **Module Staff Reads & Infrastructure Page 11.7:**
   - Add `getInfrastructureStorageSummary` in `src/modules/storage/`.
   - Add `getInfrastructureLiveMeetings` in `src/modules/meetings/`.
   - Build `src/modules/platform/admin/infrastructure.{schemas,service,controller,routes}.ts` (D4=A, D6=A).
   - Wire `src/apps/api.ts`, `src/apps/worker.ts`, and `src/core/queue/schedules.ts`.
9. **Tests & Verification:** Write and run all Jest tests, `prisma validate`, `check:circular`, `lint`, `typecheck`, verify carried workspace changes remain intact, update Postman collection (JSON-validated), and write all Stage 2 reports & handoff.

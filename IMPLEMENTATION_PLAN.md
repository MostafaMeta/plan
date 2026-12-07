# Implementation Plan — Monitoring, Readiness, Metrics, Failed Jobs, Team Alerts & Infrastructure (11.7)

**Feature Folder:** `AGENT/features/monitoring-alerts-infrastructure/`
**Stage:** Stage 1 — Review & Planning (Awaiting Explicit User Approval)
**Date:** 2026-12-07
**Target Base Branch:** `origin/main` (currently `30ddf65` — Merge PR #77 `feat/drive-share-links`)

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
2. **Metrics Endpoint (`src/core/monitoring/`):**
   - Track HTTP request count, request latency histogram, and error counts/rates per **Express route pattern** (e.g., `/api/v1/users/:id`, never raw URLs with UUIDs, tokens, or emails; unmatched 404s collapsed to a constant `"unmatched"` label).
   - Expose BullMQ job counts (`waiting`, `active`, `delayed`, `failed`) for **all queues** declared in `src/core/queue/queues.ts` (currently **11** queues — see §2 finding below) plus total failed jobs.
   - `prom-client` is `PROPOSED` in Architecture §17 and requires explicit user approval before installation (see Decision D1).
   - Endpoint must **not** be public (refuse unauthenticated requests and customer tokens — see Decision D2).
   - Metrics must **never** contain `tenantId`, `userId`, `email`, phone numbers, tokens, or other personal data (`BR-26`).
3. **Failed Jobs Inspection & Retry (`src/core/monitoring/` + `/admin/v1/infrastructure/queues/...`):**
   - Jobs exhausting all 5 attempts remain in BullMQ's failed list (`Architecture §13`, already configured in `src/core/queue/queues.ts`).
   - Staff API to list failed jobs for a specific queue, returning `id`, `name`, `reason`, `attempts`, `maxAttempts`, `failedAt`, `createdAt`, and **ID-only sanitized `data`** (defensive projection so legacy jobs whose payloads contain emails/vars never leak PII).
   - Staff API to retry a specific failed job (`job.retry("failed", { resetAttemptsMade: true })`), returning `404` if missing and `409` if not in `failed` state.
   - Every manual retry writes an `audit_log` entry with `actor_staff_id` (`FR-ADM-02`).
4. **Unified Team Alerts (`src/modules/platform/alerts/`) & Messaging-App Integration (`src/integrations/messaging-app/`):**
   - Provide a single platform function `raiseTeamAlert(...)` exported from `src/modules/platform/index.ts`. Because `platform` is the lowest module (`Architecture §5`), `billing`, `send`, `identity`, and `platform` jobs can call it directly with `0` circular dependencies.
   - Persist raised alerts in a new `team_alerts` table (with `UNIQUE(dedupe_key)`) so Infrastructure page 11.7 can list the latest alerts and repeated calls / retried jobs are idempotent.
   - Dispatch delivery asynchronously via a job (`team.alert`, payload `{ alertId }` — IDs only) on `QUEUE_NAMES.NOTIFICATIONS`, strictly **after** the causing transaction has committed.
   - Deliver via **both** email (using `emailSender` / `notification_templates`) **and** the messaging-app integration (`MessagingAppSender`).
   - Delivery job is **safe to run twice** (`Architecture §13`): per-channel delivery timestamps (`email_sent_at`, `messaging_app_sent_at`) + atomic claim lease guarantee that a retry after partial failure only retries the unsent channel, and a duplicate run after completion is a pure no-op.
   - Build `src/integrations/messaging-app/` following `Architecture §14`: `MessagingAppSender` interface, `LogMessagingAppSender` fake for local/tests, and `MESSAGING_APP_PROVIDER` env selector (`fake` | `real`, where `real` throws not-implemented until the concrete messaging app is selected and `fake` is rejected in `production`).
   - **BR-26 Compliance (`§37.1`, `L-09`):** Alert text sent to an external messaging app contains **only** the cause code, severity, counts, timestamps, and internal IDs — **never** customer names, emails, phone numbers, customer domain names, or message content.
5. **Four Mandatory Alert Causes (`FR-ADM-04`):**
   - **Account suspended or blocked:** Triggered by `identity`'s tenant status change (`tenants.status` -> `suspended` or `blocked`).
   - **IP on a blocklist:** Triggered when a `blocklist_checks` row is recorded with `listed = true` (`send.blocklist_listed`). Migrate the existing direct staff email loop in `src/modules/send/ip-pools/ip-pool.jobs.ts#handleBlocklistListed` onto `raiseTeamAlert(...)` so the team is alerted through one single path (no duplicate emails).
   - **Reconciliation mismatch:** Triggered when a `reconciliation_runs` row is saved with `status = "mismatch"`. Wire `src/modules/billing/payments/reconciliation.service.ts` to call `raiseTeamAlert(...)` post-commit instead of log-only `alertSink`.
   - **Server capacity above 80% (`FR-ADM-04`, `§19`):** Evaluated against limits/threshold stored in `platform_settings` (`Architecture §12`) by a scheduled `maintenance` job (scope confirmed via Decision D3).
6. **Infrastructure Page 11.7 (`§16 Infrastructure`, `MailReal-Desktop-Complete.html` screen `11.7`):**
   - Staff endpoint(s) under `/admin/v1/infrastructure`:
     - BullMQ queue counts (`waiting`, `active`, `delayed`, `failed`) across all queues + total failed jobs (`core/monitoring`).
     - Latest team alerts (`platform` `team_alerts`, cursor-paginated / bounded latest list).
     - Total storage used (`storage` module's own staff read over `storage_pools` only).
     - Live meetings with active participants & quality summary (`meetings` module's own staff read over `meetings`, `meeting_participants`, `meeting_quality_stats` only).
     - Capacity utilization status computed against `platform_settings`.
     - Explicit handling of `bandwidth` and `serverLoad` which have no database source (Decision D4).
   - Each module reads **only its own tables** (`Architecture §5`), composed via DI at `src/apps/api.ts` and `src/apps/worker.ts`.

### 1.3 Acceptance Criteria
- [ ] Stopping Redis (or using a hanging fake) makes `GET /ready` return `503` quickly naming `redis`, while `GET /health` still returns `200`.
- [ ] A MySQL failure or hang makes `GET /ready` return `503` quickly naming `database`, while `GET /health` still returns `200`.
- [ ] A job that fails 5 times appears in the queue's failed list (`GET /admin/v1/infrastructure/queues/:queueName/failed`) with sanitized ID-only data and can be retried (`POST .../retry`), creating an `audit_log` row with `actor_staff_id` and executing the job again.
- [ ] A suspended/blocked account, a blocklist listing (`listed = true`), a reconciliation mismatch, and capacity > 80% each send **one** team alert by email and through the messaging-app fake — even when the alert job runs twice.
- [ ] External messaging-app alert text contains only cause, counts, and internal IDs (zero customer names, emails, or message content).
- [ ] The metrics endpoint exposes request count, latency per route pattern (e.g. `/api/v1/users/:id`), errors, and queue lengths for all queues, carries zero tenant IDs or emails, and rejects unauthenticated requests and customer tokens.
- [ ] All staff `/admin/v1/infrastructure*` routes reject unauthenticated requests (`401`) and customer tokens (`403`), and enforce staff permissions (`403`).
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

### 2.2 Codebase Inspection Findings
1. **Queue count discrepancy (`11` vs `10`):**
   - Prompt mentions "each of the 10 queues in `core/queue/queues.ts`" (from Architecture §13), but `src/core/queue/queues.ts` actually declares **11** queues (`notifications`, `billing`, `kashier`, `provisioning`, `dns-verify`, `send-delivery`, `webhooks`, `recordings`, `meetings`, `exports`, `maintenance`).
   - **Resolution:** Iterate `Object.values(QUEUE_NAMES)` dynamically everywhere (metrics + failed-jobs validation + infrastructure summary) so all 11 queues are covered automatically.
2. **Why `GET /ready` currently hangs on Redis outage:**
   - `src/core/queue/connection.ts` creates `redisConnection` with `maxRetriesPerRequest: null` (required by BullMQ). When Redis is unreachable, `await redisConnection.ping()` queues indefinitely instead of rejecting.
   - `src/core/http/create-app.ts` also skips `redisConnection.ping()` when `env.NODE_ENV === "test"`, reporting `redis: "ok"` unconditionally.
   - Existing `tests/integration/health.test.ts` asserts the old 503 shape `{ status: "unavailable", error: "A readiness dependency is unavailable" }` and relies on `NODE_ENV=test` skipping Redis. It must be updated when `/ready` is fixed.
3. **Existing `src/core/monitoring/alert-sink.ts`:**
   - Already exists as a log-only `AlertSink` (`LogAlertSink`) used by `reconciliation.service.ts` and `send/*`.
   - `reconciliation.service.ts` currently calls `this.deps.alertSink.sendAlert({ name: "kashier_reconciliation_mismatch", ... })` — it logs an error but sends **no** email and **no** messaging-app alert.
4. **Existing duplicate team-email path in `send/ip-pools`:**
   - `src/modules/send/ip-pools/ip-pool.jobs.ts#handleBlocklistListed` already loops over `findActiveStaffByRoles(["deliverability", "super_admin"])` calling `notify()` with templates `send.ip_blocklisted` / `send.domain_blocklisted` (which are already seeded in `prisma/seed/platform.seed.ts` lines 1419-1441) AND calls `alertSink.sendAlert(...)`.
   - Per the task description (*"Where one of them already sends its own team email, move it to this path, so the team is alerted in one way only"*), `handleBlocklistListed` must be moved to `raiseTeamAlert(...)` so staff receive one unified alert (email + messaging app) rather than duplicate emails.
5. **Single canonical tenant status-change path (`identity`):**
   - Every tenant suspension/blocking flow (`dunning.service.ts` `suspended_d30`, `billing.jobs.ts` trial lifecycle sweep, `admin.service.ts` staff `block()`) calls `src/modules/identity/tenants/tenant-status.service.ts#changeStatus(tx, ...)`.
   - `changeStatus` runs inside the caller's open transaction and writes `outbox.add(tx, "identity.tenant_status_changed", { tenantId, from, to, reason })`.
   - `src/modules/platform/platform.events.ts` and `src/modules/platform/platform.jobs.ts` currently exist as empty files (`0` bytes) — ready for platform event listeners and jobs.
6. **PII risk in BullMQ `job.data` on legacy queues:**
   - While Architecture §13 says job data holds IDs only, existing `notifications` jobs (`send`, `sales.lead_created`) put `destination` (email/phone), `contactName`, and `vars` into `job.data`.
   - Therefore, the Failed Jobs list endpoint **must** apply a strict ID-only sanitizer to `job.data` before returning it to staff.
7. **Import cycle hazard (`platform` <-> `identity` / `storage` / `meetings`):**
   - `identity/identity.public.ts` imports `platform/index.ts`; `storage/pools/pool.service.ts` imports `platform/index.ts`; `meetings` imports `platform/index.ts`.
   - Therefore, `platform/alerts/` must **never** import `identity/index.ts`, `storage/index.ts`, `meetings/index.ts`, `billing/index.ts`, or `send/index.ts`.
   - Cross-module reads for Infrastructure 11.7 (`storage`, `meetings`) and capacity checks must be injected via composition-root factories in `src/apps/api.ts` and `src/apps/worker.ts` (matching `createAdminCatalogRoutes` in `src/apps/api.ts` lines 71-83).
   - Staff recipient email lookup inside `platform/alerts/` uses an injectable repository/dep querying `db.staffUser` directly (same pattern as `platform/admin/admin.repository.ts`), avoiding any `platform -> identity` import.
8. **Git State Observation (Context Recovery):**
   - Current local branch is `feat/send-usage-overage` (`ecf1b00`) with 1 uncommitted modified file: `src/modules/billing/subscriptions/subscription.service.send-deferral.test.ts`.
   - `origin/main` is at `30ddf65` (`feat/drive-share-links`). None of `create-app.ts`, `queues.ts`, `reconciliation.service.ts`, `ip-pool.jobs.ts`, `tenant-status.service.ts`, or `platform.prisma` differ between `HEAD` and `origin/main`, though `src/apps/api.ts`, `src/apps/worker.ts`, `src/core/logger/logger.ts`, and `src/modules/storage/index.ts` have `feat/drive-share-links` additions on `origin/main`.
   - Before Stage 2 begins, the uncommitted change in `subscription.service.send-deferral.test.ts` must be safely preserved (not discarded) and a fresh feature branch created from fetched `origin/main`.

---

## 3. Confirmed Requirements, Proposed Decisions, and Unresolved Questions

### 3.1 Confirmed Requirements (Fixed by Task, BRD, Schema Lessons & Architecture)
- Keep `GET /health` as process-up liveness check (`200`).
- Fix `GET /ready` with bounded timeout, no `NODE_ENV=test` Redis skip, `503` naming the failed part(s), tested with a hanging fake.
- Route labels in metrics use Express route pattern (e.g., `/api/v1/users/:id`), never raw URLs; zero tenant IDs/emails/PII in metrics; endpoint is not public.
- Failed jobs (after 5 attempts) can be listed per queue (`id`, `name`, `reason`, `attempts`, time, ID-only `data`) and retried by staff with an `audit_log` row carrying `actor_staff_id`.
- Single `platform` function raises team alerts; delivery runs on `notifications` queue after commit; sends both email and messaging-app alert; safe to run twice; messaging-app uses interface + log fake in `src/integrations/`.
- Four alert causes: account suspended/blocked, IP on blocklist (`listed = true`), reconciliation mismatch, server capacity > 80% (checked against `platform_settings`).
- Move existing blocklist team email path (`handleBlocklistListed`) onto the unified team alert path so no duplicate emails are sent.
- `BR-26`: messaging-app alert text carries only cause, counts, and internal IDs (no customer names, emails, or message content).
- Infrastructure page 11.7 composes queue counts + failed jobs (`core`), latest alerts (`platform`), total storage used (`storage`'s own read), and live meetings + participants (`meetings`'s own read) without cross-module table reads.

### 3.2 Unresolved Decisions Requiring Explicit User Confirmation

| ID | Topic | What Is Unclear & Why It Matters | Options | Recommendation |
|---|---|---|---|---|
| **D1** | **`prom-client` Installation** | `prom-client` is marked `PROPOSED` in Architecture §17 and not installed in `package.json`. Task explicitly requires approval before installing it. | **A.** Approve installing `prom-client` (`^15.x`) for standard Prometheus exposition (`Counter`, `Histogram`, `Gauge`).<br>**B.** Implement a zero-dependency in-process Prometheus text exposition formatter in `src/core/monitoring/`. | **Option A** — `prom-client` is standard, battle-tested, tiny, has zero native addons, and integrates directly with Egypt-hosted Prometheus/Grafana (`BR-26`). |
| **D2** | **Metrics Endpoint Path & Auth** | Task states metrics endpoint is "not public" and "cannot be reached without authorisation", but doesn't specify path or whether Prometheus uses a static scrape token vs staff JWT (staff JWTs expire every 60 min). | **A.** Mount `GET /metrics` accepting **either** `Authorization: Bearer <METRICS_TOKEN>` (timing-safe comparison for Prometheus scraper) **or** a verified staff token (`requireStaff` + `infrastructure.read`). Rejects missing/bad auth (`401`) and customer tokens (`403`).<br>**B.** `GET /metrics` with `METRICS_TOKEN` only (fail-closed if unset).<br>**C.** `GET /admin/v1/metrics` behind `requireStaff` + `infrastructure.read` only. | **Option A** — supports non-expiring Egypt-hosted Prometheus scraping via `METRICS_TOKEN` AND authenticated staff inspection, while strictly refusing unauthenticated callers (`401`) and customer tokens (`403`). |
| **D3** | **Server Capacity (`> 80%`) Scope & `platform_settings`** | Task explicitly marks *"what 'server capacity' covers, and where the capacity numbers come from"* as a decision, checked against `platform_settings`. | **A.** Check **platform storage** (`SUM(storage_pools.used_bytes)` for `mail` and `drive`, per BRD §19) **AND** **live meetings / live participants** (`meetings` / `meeting_participants`, per BRD §16/§18) against `platform_settings`: `infrastructure.capacity_threshold_percent` (`80`), `infrastructure.storage_capacity_bytes` (`{ mail, drive }`), `infrastructure.meetings_capacity` (`{ maxLiveMeetings, maxLiveParticipants }`) on a 15-min `maintenance` cron (`infrastructure-capacity-check`), deduped once per UTC day per resource (or per breach episode).<br>**B.** Storage capacity only (`mail` + `drive`).<br>**C.** Storage + meetings + BullMQ queue-depth limits in `platform_settings`. | **Option A** — directly covers both concrete DB-backed capacity dimensions in BRD §16/§18/§19 (`storage_pools` and live `meetings`) with editable `platform_settings` (seeded with clearly marked `TODO(ops)` defaults); OS CPU/RAM/disk stay in Egypt-hosted Prometheus `node_exporter`. |
| **D4** | **Bandwidth & Server Load on Screen 11.7** | Task explicitly flags that *"Bandwidth and server load have no source in the schema (see suggestions)"*. | **A.** Return `bandwidth: null` and `serverLoad: null` alongside `unavailableMetrics: ["bandwidth", "serverLoad"]` on `GET /admin/v1/infrastructure` so the frontend displays an honest "managed by external monitoring" state.<br>**B.** Omit `bandwidth` and `serverLoad` fields entirely.<br>**C.** Populate `serverLoad` from local Node `os.loadavg()` / `process.memoryUsage()` (reflects only one API node, not DB/mail/SFU) and keep `bandwidth: null`. | **Option A** — honest, explicit contract without misleading single-node numbers; keeps API shape forward-compatible for screen 11.7. |
| **D5** | **Team Alert Email Recipients** | Task specifies email + messaging app for the Meta Software team (`FR-ADM-04`), without fixing whether recipients come from `staff_users` roles, `platform_settings`, or both. | **A.** Route by cause to active `staff_users` roles (`account_suspended`/`account_blocked` → `["super_admin", "support"]`; `ip_blocklisted`/`domain_blocklisted` → `["super_admin", "deliverability"]`; `reconciliation_mismatch` → `["super_admin", "finance"]`; `capacity_threshold_exceeded` → `["super_admin"]`) **plus** any extra emails configured in `platform_settings` `alerts.team_emails` (`string[]`, default `[]`), deduplicated by email.<br>**B.** Send all alerts only to `platform_settings` `alerts.team_emails`.<br>**C.** Send all alerts only to all active `super_admin` staff. | **Option A** — preserves the existing D16 role routing for `deliverability`/`super_admin` on blocklists, routes finance mismatches to `finance`/`super_admin`, and lets ops optionally add a shared distribution address via `alerts.team_emails`. |
| **D6** | **Staff RBAC for Infrastructure & Failed Jobs** | `src/core/auth/permissions.ts` currently has no infrastructure/queue permissions. | **A.** Add `infrastructure.read` (granted to `super_admin`, `deliverability`, `support`) for `GET /admin/v1/infrastructure*` and `GET /metrics` (staff path), and `infrastructure.queues.retry` (granted to `super_admin` **only**) for `POST .../failed/:jobId/retry`.<br>**B.** Grant both `infrastructure.read` and `infrastructure.queues.retry` to `super_admin` only. | **Option A** — allows `support` and `deliverability` to monitor screen 11.7, alerts, and queue backlogs (consistent with `support` already having `meetings.quality.read`), while restricting job replay strictly to `super_admin`. |
| **D7** | **Trigger Mechanism for Account Suspended / Blocked** | `identity/tenants/tenant-status.service.ts#changeStatus(tx, ...)` runs inside the caller's open transaction and writes `identity.tenant_status_changed` to `outbox_events`. | **A.** Add `statusChangedAt` to `identity.tenant_status_changed` payload, register a critical outbox listener in `platform.events.ts` (`worker.ts`) calling `raiseTeamAlert(...)` when `to === "suspended" \| "blocked"` (covers `dunning`, `trialLifecycleSweep`, `admin.block`, and any future caller, guaranteed post-commit). Optionally also call `raiseTeamAlert` post-commit in `adminCustomerService.block()` with the exact same `dedupeKey` for zero-delay enqueue.<br>**B.** Call `raiseTeamAlert` directly post-commit in every caller (`dunning.service.ts`, `billing.jobs.ts`, `admin.service.ts`) with no outbox listener. | **Option A** — guaranteed post-commit via transactional outbox, zero chance of missing any suspension path or firing on rollback, and zero circular imports. |
| **D8** | **Domain Blocklist Listings Alongside IP Listings** | `send/ip-pools/ip-pool.jobs.ts#handleBlocklistListed` currently emails staff on BOTH `targetType: "ip"` and `targetType: "domain"`. | **A.** Route **both** IP and domain listings in `handleBlocklistListed` through `raiseTeamAlert(...)` (preserving existing `send.ip_blocklisted` and `send.domain_blocklisted` email templates, and keeping external messaging-app text strictly ID-only — no customer domain names for BR-26).<br>**B.** Route only `targetType: "ip"` through `raiseTeamAlert` and leave `domain` on the legacy `notify()` loop. | **Option A** — fulfills *"move it to this path, so the team is alerted in one way only"* cleanly without leaving a split notification mechanism in `ip-pool.jobs.ts`. |

> **Pre-Stage-2 Git Confirmation Also Needed:** Please provide the exact new feature branch name to create from `origin/main` after Stage 1 approval, and confirm how you would like the existing uncommitted change in `src/modules/billing/subscriptions/subscription.service.send-deferral.test.ts` on `feat/send-usage-overage` handled (we will not discard or auto-stash it without instruction).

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
| Create | `src/core/monitoring/metrics.ts` | Metrics registry (`prom-client` if D1=A, or custom formatter if D1=B): HTTP request counter, latency histogram, error counter/rate by normalized Express route pattern; BullMQ queue counts (`waiting`, `active`, `delayed`, `failed`) across all `QUEUE_NAMES`; strict route normalization & PII guard (`unmatched` for 404s); `resetMetrics()` for tests. |
| Create | `src/core/monitoring/metrics.middleware.ts` | Express middleware timing each request and recording method, normalized route pattern (`baseUrl + route.path` or `"unmatched"`), and status code on response `finish`. |
| Create | `src/core/monitoring/metrics.routes.ts` | `GET /metrics` handler + auth guard (`METRICS_TOKEN` timing-safe bearer OR `requireStaff` + `infrastructure.read`, per D2); sets `Content-Type: text/plain; version=0.0.4; charset=utf-8` and `Cache-Control: no-store`. |
| Create | `src/core/monitoring/failed-jobs.service.ts` | BullMQ queue counts collector (all `QUEUE_NAMES` with timeout), failed-jobs listing with strict ID-only `data` sanitizer, and failed-job retry (`job.retry("failed", { resetAttemptsMade: true })` with state verification). |
| Create | `src/core/monitoring/index.ts` | Public exports for monitoring metrics, middleware, routes, failed jobs service, and `alertSink`. |
| Modify | `src/core/auth/permissions.ts` | Add `infrastructure.read` and `infrastructure.queues.retry` to `StaffPermissionAction` and `STAFF_PERMISSIONS_MATRIX` (per D6). |
| Modify | `src/core/events/events.ts` | Add optional/additive `statusChangedAt?: string` (or required string) to `"identity.tenant_status_changed"` payload for deterministic per-transition deduplication. |
| Modify | `src/core/errors/error-codes.ts`, `messages.ar.ts`, `messages.en.ts` | Add `QUEUE_NOT_FOUND` (404), `JOB_NOT_FOUND` (404), `JOB_NOT_FAILED` (409) with bilingual `ar`/`en` messages. |
| Modify | `src/core/queue/schedules.ts` | Register `infrastructure-capacity-check` repeatable job on `maintenance` queue (`*/15 * * * *`). |
| Modify | `src/config/env.ts` & `.env.example` | Add `READY_CHECK_TIMEOUT_MS` (default `2000`, bounded `100..30000`), `METRICS_TOKEN` (optional string, min 16 chars if set), `MESSAGING_APP_PROVIDER` (`"fake" \| "real"`, default `"fake"`, refused `"fake"` in `production`). |
| Modify | `src/core/logger/logger.ts` | (Additive, aligned with Architecture §17) Include `tenantId`, `userId`, `staffId`, and normalized `route` in `httpLogger.customProps` (preserving existing redaction & URL token masking from `origin/main`). |

### 5.2 Integrations (`src/integrations/messaging-app/`)
| Action | File | Responsibility |
|---|---|---|
| Create | `src/integrations/messaging-app/messaging-app.interface.ts` | `MessagingAppMessage` & `MessagingAppSender` interface with normative BR-26 PII prohibition JSDoc. |
| Create | `src/integrations/messaging-app/log.messaging-app.ts` | `LogMessagingAppSender` fake adapter logging via `logNotification({ channel: "messaging_app", ... })` and recording sent messages in memory for tests (`getSent()`, `reset()`). |
| Create | `src/integrations/messaging-app/index.ts` | Provider selector (`MESSAGING_APP_PROVIDER`: `"fake"` vs `"real"`), `getMessagingAppSender`, `setMessagingAppSender`, `resetMessagingAppSender`, and `messagingAppSender` proxy (matching `src/integrations/mail-server/index.ts`). |

### 5.3 Platform Alerts & Admin Infrastructure (`src/modules/platform/`)
| Action | File | Responsibility |
|---|---|---|
| Create | `src/modules/platform/alerts/team-alert.types.ts` | Closed `TeamAlertCause` union (`account_suspended`, `account_blocked`, `ip_blocklisted`, `domain_blocklisted`, `reconciliation_mismatch`, `capacity_threshold_exceeded`), severity, input/DTO types. |
| Create | `src/modules/platform/alerts/team-alert.repository.ts` | Prisma repository for `team_alerts` (idempotent insert on `dedupe_key`, cursor-paginated latest list, atomic claim & per-channel completion updates, active staff email lookup by role). |
| Create | `src/modules/platform/alerts/team-alert.service.ts` | Single `raiseTeamAlert(input)` entry point: persists `team_alerts` row (idempotent on `dedupe_key`), enqueues `team.alert` (`{ alertId }`, IDs only) on `QUEUE_NAMES.NOTIFICATIONS`, and formats strictly BR-26 safe external messaging-app text (cause, counts, internal IDs only). |
| Create | `src/modules/platform/alerts/team-alert.jobs.ts` | `TEAM_ALERT_JOB_NAME = "team.alert"` processor on `notifications` queue: atomic claim lease, renders bilingual email via `notification_templates` (with safe fallback) and sends to resolved staff/team emails (recording `email_sent_at`), sends BR-26 safe message via `messagingAppSender` (recording `messaging_app_sent_at`), marks `sent` when both complete; completely idempotent on duplicate/retry execution. |
| Create | `src/modules/platform/alerts/capacity-check.service.ts` | Evaluates storage + live meetings utilization (per D3) against `platform_settings` (`infrastructure.capacity_threshold_percent`, `infrastructure.storage_capacity_bytes`, `infrastructure.meetings_capacity`), raising `capacity_threshold_exceeded` via `raiseTeamAlert` when utilization ≥ threshold. Single-runner guarded via `system_locks`. |
| Modify | `src/modules/platform/platform.events.ts` | Implement `registerPlatformEventListeners()` subscribing critically to `identity.tenant_status_changed` to call `raiseTeamAlert` on transitions to `suspended` or `blocked` (per D7). |
| Modify | `src/modules/platform/settings/setting.schemas.ts` | Register Zod validation schemas for `infrastructure.capacity_threshold_percent`, `infrastructure.storage_capacity_bytes`, `infrastructure.meetings_capacity`, and `alerts.team_emails`. |
| Modify | `src/modules/platform/index.ts` | Export `raiseTeamAlert`, `TEAM_ALERT_JOB_NAME`, `processTeamAlertJob`, `registerPlatformEventListeners`, `runInfrastructureCapacityCheck`, and team alert types. |
| Create | `src/modules/platform/admin/infrastructure.schemas.ts` | Zod schemas for queue name param, jobId param, failed-jobs list query (`limit`, `start`), and alerts list query (`limit`, `cursor`, `cause`). |
| Create | `src/modules/platform/admin/infrastructure.service.ts` | Aggregates DI-injected storage summary, DI-injected live meetings summary, BullMQ queue counts, latest `team_alerts`, capacity utilization, and `bandwidth`/`serverLoad` placeholders; coordinates failed-jobs list and audited retry (`auditService.record` with `actor_staff_id`). |
| Create | `src/modules/platform/admin/infrastructure.controller.ts` | Express controllers following `admin.controller.ts` / `overview.controller.ts` conventions (`{ success: true, data, pagination? }`). |
| Create | `src/modules/platform/admin/infrastructure.routes.ts` | `createAdminInfrastructureRoutes(deps)` factory mounted on `/admin/v1/infrastructure` (`requireStaff` + `requireStaffCan(...)` + `validate(...)`). |

### 5.4 Domain Modules (Minimal, Boundary-Respecting Extensions)
| Action | File | Responsibility |
|---|---|---|
| Modify | `src/modules/identity/tenants/tenant-status.service.ts` | Pass `statusChangedAt: now.toISOString()` in `identity.tenant_status_changed` outbox payload so each suspension/block transition has a deterministic dedupe key. |
| Modify | `src/modules/billing/payments/reconciliation.service.ts` | On `status === "mismatch"`, after `this.repo.upsertRun(...)` commits, call `raiseTeamAlert(...)` (injectable dep, default from `platform/index.ts`) with `dedupeKey: "reconciliation-mismatch:" + run.id` and counts/IDs only. |
| Modify | `src/modules/send/ip-pools/ip-pool.jobs.ts` | Replace the per-staff `notifyFn` loop in `handleBlocklistListed` with a single `raiseTeamAlert(...)` call (preserving transition `dedupeKey`, `["deliverability", "super_admin"]` recipient roles, and existing `send.ip_blocklisted` / `send.domain_blocklisted` email templates), eliminating duplicate alerting paths. |
| Modify | `src/modules/storage/pools/pool.repository.ts`, `pool.service.ts`, `src/modules/storage/index.ts` | Add `getInfrastructureStorageSummary()` reading ONLY `storage_pools` (`SUM(used_bytes)`, `SUM(base_bytes + extra_bytes)`, pool count, grouped by `kind: mail | drive`). |
| Modify | `src/modules/meetings/meetings/meeting.repository.ts`, `meeting.service.ts`, `src/modules/meetings/index.ts` | Add `getInfrastructureLiveMeetings()` reading ONLY `meetings`, `meeting_participants` (`left_at IS NULL`), and `meeting_quality_stats` for `status = "live"` meetings (counts, avg latency, and bounded list of live meetings with active participant counts & quality stats). |

### 5.5 Composition Roots & Prisma
| Action | File | Responsibility |
|---|---|---|
| Modify | `src/apps/api.ts` | Wire `createAdminInfrastructureRoutes({ getStorageSummary: getInfrastructureStorageSummary, getLiveMeetings: getInfrastructureLiveMeetings })` onto `staffRouter` (`/admin/v1/infrastructure`); mount `metricsRoutes` onto `createApp(...)` (`/metrics`). |
| Modify | `src/apps/worker.ts` | Dispatch `TEAM_ALERT_JOB_NAME` (`team.alert`) on `QUEUE_NAMES.NOTIFICATIONS`; dispatch `INFRASTRUCTURE_CAPACITY_CHECK_JOB` on `QUEUE_NAMES.MAINTENANCE` (injecting `getInfrastructureStorageSummary` & `getInfrastructureLiveMeetings`); call `registerPlatformEventListeners()` in `startWorker()`. |
| Modify | `prisma/schema/platform.prisma` | Add `TeamAlertCause`, `TeamAlertSeverity`, `TeamAlertStatus` enums and `TeamAlert` (`team_alerts`) model. |
| Create | `prisma/migrations/<timestamp>_team_alerts/migration.sql` | Prepared SQL migration creating `team_alerts` with indexes and `UNIQUE(dedupe_key)` (prepared only in Stage 2 — **not** executed without Pre-PR Verification Gate approval). |
| Modify | `prisma/seed/platform.seed.ts` | Add idempotent seeds for new `platform_settings` (`infrastructure.capacity_threshold_percent`, `infrastructure.storage_capacity_bytes`, `infrastructure.meetings_capacity`, `alerts.team_emails`) and bilingual `ar`/`en` email templates (`team.alert.account_suspended`, `team.alert.account_blocked`, `team.alert.reconciliation_mismatch`, `team.alert.capacity_threshold`). |

---

## 6. Integrations and Dependencies

- **New npm package (pending D1 approval):** `prom-client` (only installed after explicit Stage 1 approval of D1 = Option A).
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
- **Forbidden in Stage 1 & Stage 2:** `prisma migrate deploy`, `prisma migrate dev`, `prisma generate`, `npm run db:seed`. Any typechecking/integration tests that require newly generated Prisma Client types for `TeamAlert` will be explicitly flagged for a separately approved **Pre-PR Verification Gate** (or typed cleanly via repository interfaces while documenting the `prisma generate` prerequisite!).

---

## 8. API Endpoints and Validation Changes

| Method | Full Path | Auth & Permission | Validation (Zod `.strict()`) | Purpose & Response |
|---|---|---|---|---|
| `GET` | `/health` | Public (liveness) | None | Unchanged: `200 { status: "ok", uptime, timestamp }`. |
| `GET` | `/ready` | Public (readiness) | None | Parallel MySQL `SELECT 1` + Redis `PING` with bounded timeout. `200 { status: "ready", checks: { database: "ok", redis: "ok" } }` or `503 { status: "unavailable", checks: { database, redis }, failed: [...] }`. |
| `GET` | `/metrics` | `METRICS_TOKEN` Bearer **OR** `requireStaff` + `requireStaffCan("infrastructure.read")` (D2) | None | `200 text/plain; version=0.0.4` Prometheus metrics (request count, latency histogram, errors, all 11 BullMQ queue gauges). No PII. |
| `GET` | `/admin/v1/infrastructure` | `requireStaff` + `requireStaffCan("infrastructure.read")` | None | Screen 11.7 composite overview: `{ success: true, data: { queues, failedJobsTotal, storage, liveMeetings, capacity, latestAlerts, bandwidth, serverLoad, unavailableMetrics } }`. |
| `GET` | `/admin/v1/infrastructure/alerts` | `requireStaff` + `requireStaffCan("infrastructure.read")` | `query`: `{ limit?: 1..100 (default 20), cursor?: string, cause?: TeamAlertCause }` | Cursor-paginated list of `team_alerts`: `{ success: true, data: [...], pagination: { nextCursor, limit } }`. |
| `GET` | `/admin/v1/infrastructure/queues/:queueName/failed` | `requireStaff` + `requireStaffCan("infrastructure.read")` | `params`: `{ queueName: z.enum(ALL_QUEUE_NAMES) }`, `query`: `{ limit?: 1..100 (default 20), offset?: int >= 0 (default 0) }` | Lists failed jobs in the specified queue: `{ success: true, data: [{ id, name, reason, attempts, maxAttempts, failedAt, createdAt, data }], pagination: { offset, limit, total } }`. `data` contains sanitized IDs/codes only. |
| `POST` | `/admin/v1/infrastructure/queues/:queueName/failed/:jobId/retry` | `requireStaff` + `requireStaffCan("infrastructure.queues.retry")` | `params`: `{ queueName: z.enum(ALL_QUEUE_NAMES), jobId: z.string().min(1).max(200) }` | Retries a failed BullMQ job (`resetAttemptsMade: true`) and writes `audit_log` (`staff.failed_job_retried`, `actor_staff_id`). `200 { success: true, data: { queueName, jobId, jobName, retried: true } }`. Errors: `404 JOB_NOT_FOUND`, `409 JOB_NOT_FAILED`. |

---

## 9. Authentication, Authorization, Security, and Tenant Isolation

- **Fail-Closed Staff Auth:** Every `/admin/v1/infrastructure*` route mounts behind router-level `requireStaff` AND repeats `requireStaff` + `requireStaffCan(...)` on the route itself (matching `admin.routes.ts`). Unauthenticated requests → `401 UNAUTHENTICATED/UNAUTHORIZED`; customer JWTs → `403 FORBIDDEN`; unauthorized staff roles → `403 FORBIDDEN`.
- **Metrics Endpoint Protection:** `GET /metrics` refuses unauthenticated requests (`401`) and customer tokens (`403`). Static `METRICS_TOKEN` comparison uses `crypto.timingSafeEqual` over SHA-256 digests so token length and bytes never leak via timing.
- **No Sensitive Data in Metrics or `/ready`:**
  - `/ready` never returns raw MySQL/Redis error messages or stack traces (only component names `"database"` / `"redis"` and `"ok"` / `"unavailable"`).
  - Metrics labels are restricted to `{ method, route, status_code }` and `{ queue, state }` — `route` is strictly the Express route pattern (`req.baseUrl + req.route.path`) or `"unmatched"` (never `req.originalUrl` or `req.path`), preventing both PII leaks and metric cardinality bombs.
- **BR-26 External Messaging-App Data Minimization (`§37.1`, `L-09`):**
  - `buildExternalMessagingAlertText(...)` constructs messages strictly from an allowlist of non-PII fields (`cause`, `severity`, `alertId`, `tenantId`, `ipId`, `checkId`, `listName`, `runId`, `runDate`, `differencePiasters`, `mismatchCount`, `resource`, `usedPercent`, `thresholdPercent`).
  - Explicitly forbids and asserts in unit tests that customer names, emails, phone numbers, domain names, and message bodies never appear in external messaging-app payloads.
- **Failed Jobs Data Sanitization:**
  - `sanitizeFailedJobData(raw)` projects only safe identifier/scalar keys (allowlisted suffixes/keys, e.g., `*Id`, `*Ids`, `task`, `kind`, `type`, `action`, `queue`, `version`, `month`, `date`, `threshold`, `count`) and drops all PII/secret keys (`email`, `phone`, `destination`, `vars`, `contactName`, `password`, `token`, `secret`, `html`, `text`, `body`, `raw`), protecting staff UI and logs against legacy job payloads.
- **Tenant Isolation:**
  - All new endpoints are platform-wide staff endpoints (`/admin/v1/*`) and operational probes (`/health`, `/ready`, `/metrics`). No customer tenant data is ever returned to another tenant; live meetings and storage reads aggregate platform-wide metadata for authorized Meta Software staff only (per Architecture §11.1 rule 5).
- **Audit Logging (`FR-ADM-02`):**
  - `POST /admin/v1/infrastructure/queues/:queueName/failed/:jobId/retry` records `audit_log` with `actor_staff_id = ctx.actor.staffId`, `action = "staff.failed_job_retried"`, `targetType = "queue_job"`, `targetId = "${queueName}:${jobId}"`, `after = { queueName, jobId, jobName }`.

---

## 10. Concurrency Risks, Invariants, Locking (`L1` → `L8`), Constraints, and Retry Strategy

1. **Alert Deduplication (`team_alerts.dedupe_key` UNIQUE):**
   - **Shared resource & invariant:** Each distinct operational alert cause instance (same tenant status transition, same blocklist check transition, same reconciliation mismatch run, same capacity resource + UTC day) must produce **at most one** `team_alerts` row and **at most one** delivery per channel (email + messaging app).
   - **Race condition:** Simultaneous outbox relay retries, dual triggers, or overlapping capacity-check workers calling `raiseTeamAlert` concurrently with the same logical key.
   - **Protection:** SHA-256 `dedupe_key CHAR(64)` with `UNIQUE` index `team_alerts_dedupe_key_uq`. `P2002` catches concurrent inserts and returns the existing alert cleanly. BullMQ enqueue uses deterministic `jobId: "team-alert-" + alert.id`.
2. **Idempotent / Crash-Safe Alert Delivery (`processTeamAlertJob`):**
   - **Race condition:** Job runs twice concurrently or retries after email succeeded but messaging-app failed (or vice versa).
   - **Protection:** Atomic conditional claim (`UPDATE team_alerts SET status = 'sending', claimed_at = NOW() WHERE id = ? AND status IN ('queued', 'failed')` or stale claim expiry > 5 min). Before each channel sends, check `emailSentAt === null` / `messagingAppSentAt === null`, and persist `emailSentAt = NOW()` immediately after email delivery succeeds and `messagingAppSentAt = NOW()` immediately after messaging-app succeeds. A second run after both timestamps are set is a guaranteed no-op.
3. **Capacity Check Single-Runner Guard:**
   - Uses existing `system_locks` table (`SELECT name FROM system_locks WHERE name = 'infrastructure_capacity_check' FOR UPDATE NOWAIT` inside a transaction — same pattern as `withSendSystemLock`), preventing overlapping 15-minute cron runs across worker replicas.
   - No `L1`–`L8` customer entity locks are acquired by monitoring, alerts, or infrastructure reads (strictly read-only aggregates on `storage_pools` / `meetings`).
4. **Concurrent Failed-Job Retry:**
   - Two staff clicking Retry on the same failed job simultaneously: BullMQ's atomic Lua `job.retry("failed", { resetAttemptsMade: true })` succeeds for only one caller and throws a state error for the second, which we map cleanly to `409 JOB_NOT_FAILED` (no duplicate audit row written when retry does not succeed).

---

## 11. Error Handling, Logging, and Background-Job Behavior

- **Error Handling:** Use `AppError` with centralized bilingual error codes (`QUEUE_NOT_FOUND`, `JOB_NOT_FOUND`, `JOB_NOT_FAILED`, `UNAUTHORIZED`, `FORBIDDEN`, `VALIDATION_FAILED`).
- **Logging (`Architecture §17`):**
  - Keep Pino structured JSON logs; enhance `httpLogger.customProps` additively to include `tenantId`, `userId`, `staffId`, and normalized `route` (never logging raw tokens or secrets).
  - `worker.ts` already logs `{ queue, jobId, jobName }` on start/completed/failed; preserve existing `worker.on("failed", ...)` listener and add structured logging inside `processTeamAlertJob` and `runInfrastructureCapacityCheck`.
- **Background Jobs:**
  - `team.alert` on `QUEUE_NAMES.NOTIFICATIONS`: payload `{ alertId }` (IDs only), inherits 5 attempts with exponential backoff (`1000ms`), stays in failed list if all 5 attempts fail (`removeOnFail: { count: 5000 }`).
  - `infrastructure-capacity-check` on `QUEUE_NAMES.MAINTENANCE`: repeatable cron `*/15 * * * *`, single-runner via `system_locks`, fails gracefully with structured error log if `platform_settings` capacity keys are unset/null (never crashing the worker when a capacity ceiling is intentionally not yet configured).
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
   - Authorization tests: unauthenticated → `401`, customer JWT → `403`, wrong `METRICS_TOKEN` → `401`, valid `METRICS_TOKEN` → `200`, authorized staff JWT → `200`, unauthorized staff role → `403`.
3. **Failed Jobs & Retry (`src/core/monitoring/failed-jobs.service.test.ts`):**
   - Simulates a job exhausting 5 attempts and appearing in the queue's failed list with sanitized ID-only `data` (verifying PII fields like `email`/`destination`/`vars` are stripped).
   - Retrying a failed job calls `job.retry("failed", { resetAttemptsMade: true })`, runs it again, and writes `audit_log` with `actor_staff_id`.
   - Retrying missing job → `404 JOB_NOT_FOUND`; retrying non-failed job → `409 JOB_NOT_FAILED`; unknown queue → `422`.
4. **Team Alerts & Messaging-App Integration (`src/modules/platform/alerts/team-alert.service.test.ts`, `team-alert.jobs.test.ts`, `capacity-check.service.test.ts`, `src/integrations/messaging-app/log.messaging-app.test.ts`):**
   - Each alert cause (account suspended, account blocked, IP blocklisted, reconciliation mismatch, capacity > 80%) raises one alert, persists once, and delivers via **both** email and messaging-app fake.
   - Running `processTeamAlertJob` twice sends only **one** email batch and **one** messaging-app message (second run is a no-op).
   - Partial failure test: if messaging-app throws on attempt 1 after email succeeded, attempt 2 sends ONLY messaging-app and does NOT duplicate email.
   - BR-26 assertion: external messaging-app text contains ONLY cause, counts, and internal IDs — asserts zero customer names, emails, or message content.
   - Capacity check test: below 80% → no alert; at/above 80% against `platform_settings` → raises one alert (and running twice on same UTC day deduplicates to one alert).
5. **Caller Integration Tests (updated existing suites):**
   - `src/modules/identity/tenants/tenant-status.service.test.ts` + `platform.events.test.ts`: status change to `suspended` or `blocked` triggers one team alert; change to `active` or `restricted` triggers none.
   - `src/modules/send/ip-pools/ip-pool.jobs.test.ts`: `handleBlocklistListed` calls `raiseTeamAlert` once (no duplicate direct `notify()` emails).
   - `src/modules/billing/payments/reconciliation.service.test.ts`: mismatch calls `raiseTeamAlert` once; clean run calls none.
6. **Infrastructure Page 11.7 Routes & Module Reads (`src/modules/platform/admin/infrastructure.routes.test.ts`, `storage`, `meetings` unit tests):**
   - Returns queue counts, failed jobs total, latest alerts, storage totals (from `storage` read), live meetings & participants (from `meetings` read), capacity status, and `bandwidth`/`serverLoad` per D4.
   - Staff RBAC: refuses unauthenticated (`401`), customer tokens (`403`), and unauthorized staff roles (`403`).
7. **Offline Static & Structural Checks (Stage 2):**
   - `npx prisma validate`
   - `npm run check:circular` (`0` cycles)
   - `npm run lint`
   - `npm run typecheck` (noting any Prisma Client `TeamAlert` generation dependency if applicable)
   - Targeted Jest unit/route suites.
8. **Deferred to Separately Approved Pre-PR Verification Gate:**
   - `prisma migrate deploy` (apply `team_alerts` migration to authorized test DB), `prisma generate`, `npm run db:seed`, and live MySQL + real Redis integration tests (including stopping/disconnecting real Redis against `/ready` and running real BullMQ 5-attempt failure + retry).

---

## 13. Documentation Deliverables (Stage 2)

After Stage 1 approval and Stage 2 implementation:
- `AGENT/PR/monitoring-alerts-infrastructure.md` (10-section PR template)
- `AGENT/features/monitoring-alerts-infrastructure/IMPLEMENTATION_REPORT.md` (with all 4 mandatory history sections)
- `AGENT/features/monitoring-alerts-infrastructure/HANDOFF.md` (12-section template, kept updated at every boundary)
- `AGENT/api/testing/monitoring-alerts-infrastructure-api.md` (full HTTP contracts for `/ready`, `/metrics`, `/admin/v1/infrastructure*`)
- `AGENT/project-context/` updates (`API_ARCHITECTURE.md`, `BACKGROUND_JOBS_AND_EVENTS.md`, `MODULE_DEPENDENCIES.md`, `EXTERNAL_INTEGRATIONS.md`, `CONFIGURATION_REFERENCE.md`, `NOTIFICATIONS.md`)
- `docs/postman/Mail-Real all team.postman.json` updated with the new/modified endpoints and JSON-validated.

---

## 14. Implementation Order and Dependencies

1. **Pre-Stage-2 Git Setup (after explicit Stage 1 approval):** Preserve uncommitted work on `feat/send-usage-overage`, fetch `origin/main`, create user-named feature branch from `origin/main`.
2. **Dependencies & Config:** Install `prom-client` (if D1=A); update `src/config/env.ts`, `.env.example`, `src/core/errors/*`, `src/core/auth/permissions.ts`.
3. **Database & Seed Files (source only, not executed):** Add `TeamAlert` model in `prisma/schema/platform.prisma`, prepare migration SQL, add settings & email templates to `prisma/seed/platform.seed.ts` + `src/modules/platform/settings/setting.schemas.ts`.
4. **Core Readiness, Metrics & Failed Jobs:**
   - Fix `GET /ready` in `src/core/http/create-app.ts`.
   - Build `src/core/monitoring/{metrics,metrics.middleware,metrics.routes,failed-jobs.service,index}.ts`.
   - Add additive structured HTTP log fields to `src/core/logger/logger.ts`.
5. **Messaging-App Integration:** Build `src/integrations/messaging-app/{messaging-app.interface,log.messaging-app,index}.ts`.
6. **Platform Team Alerts & Capacity Check:**
   - Build `src/modules/platform/alerts/{team-alert.types,team-alert.repository,team-alert.service,team-alert.jobs,capacity-check.service}.ts`.
   - Implement `src/modules/platform/platform.events.ts` and export via `src/modules/platform/index.ts`.
7. **Wire Alert Causes:**
   - `identity/tenants/tenant-status.service.ts` (`statusChangedAt` in outbox event).
   - `send/ip-pools/ip-pool.jobs.ts` (move `handleBlocklistListed` onto `raiseTeamAlert`).
   - `billing/payments/reconciliation.service.ts` (call `raiseTeamAlert` on mismatch).
8. **Module Staff Reads & Infrastructure Page 11.7:**
   - Add `getInfrastructureStorageSummary` in `src/modules/storage/`.
   - Add `getInfrastructureLiveMeetings` in `src/modules/meetings/`.
   - Build `src/modules/platform/admin/infrastructure.{schemas,service,controller,routes}.ts`.
   - Wire `src/apps/api.ts`, `src/apps/worker.ts`, and `src/core/queue/schedules.ts`.
9. **Tests & Verification:** Write and run all Jest tests, `prisma validate`, `check:circular`, `lint`, `typecheck`, update Postman collection (JSON-validated), and write all Stage 2 reports & handoff.

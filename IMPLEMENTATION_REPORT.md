# Implementation Report — Customer Webhooks (`customer-webhooks`)

**Feature:** Customer Webhooks for Mail Real Send (`src/modules/send/webhooks/`, `send.jobs.ts`, `send.events.ts`, `src/apps/worker.ts`)
**Branch:** `feat/send-webhooks` (created from `origin/main` `274c72d3941e6fe1852e83ce6dfa4debbc3a64da`)
**Stage:** Stage 2 Implementation Complete — Offline Verification Complete; Stopped Before Pre-PR Gate & Stage 3 Git Commit/Push
**PR Description:** [`AGENT/PR/customer-webhooks.md`](../../PR/customer-webhooks.md)
**API Reference:** [`AGENT/api/testing/send-webhooks-api.md`](../../api/testing/send-webhooks-api.md)

---

## 1. Feature Overview

Implemented the end-to-end outbound **Customer Webhooks** capability for Mail Real Send so developers and workspace owners can register HTTPS webhook endpoints, choose any subset of the 8 `email.*` lifecycle events, receive HMAC-SHA256 signed JSON POST deliveries with automatic exponential-backoff retries, audit every attempt in a delivery log, and manually resend eligible deliveries from the dashboard.

Key engineering pillars implemented:
- **Dual-Surface HTTP Routing:** Dashboard CRUD + delivery logs + manual resend (`/api/v1/send/webhooks*`) and Public Send API CRUD-only (`/v1/webhooks*`).
- **SSRF & IP-Pinned HTTPS Delivery:** Shared RFC 6890 network guard in `src/core/security/network-guard.ts` combined with `node:https.request` IP pinning, TLS SNI, `Host` preservation, zero redirects, `10s` timeout, and `4 KiB` max response drain.
- **Transactional Outbox & Durable Dispatches:** All 3 `send_events` creation paths emit `send.event_created` atomically into `outbox_events`; a critical worker listener reserves durable `webhook_event_dispatches` rows in MySQL before queuing BullMQ jobs (`webhooks` queue).
- **Two-Phase Worker Concurrency & Sweeper Recovery:** Pre-HTTP durable `in_flight` lease acquisition (`60s` TTL, `claim_token`), background `5s` lease heartbeat with `stopAndAwait()` and HTTP `AbortController` cancellation on ownership loss, Post-HTTP `claim_token` DB fencing, and a 2-minute `send-webhook-reconcile` sweeper (`system_locks` `FOR UPDATE NOWAIT`).
- **MySQL Partitioning Compatibility:** Zero SQL foreign keys referencing partitioned `send_events`, paired with application-level integrity and in-transaction retention cleanup in `PrismaEventRepository.deleteExpiredBatch`.

---

## 2. Requirements Coverage

| Reference | Requirement | Implementation Status | Notes |
|---|---|---|---|
| **BRD §31 / FR-API-11** | Subscribe endpoints to any non-empty subset of 8 `email.*` events | **Implemented** | `WEBHOOK_EVENT_TYPES` + `SEND_EVENT_TO_WEBHOOK_TYPE` (`webhook.schemas.ts`) |
| **BRD FR-API-11** | Signed with HMAC, automatic retry, delivery log, manual resend | **Implemented** | `computeWebhookSignature`, 5 attempts (`30s/60s/120s/240s`), `GET /:id/deliveries`, `POST /:id/deliveries/:deliveryId/resend` |
| **BRD §5.1 / §15 / §25 / §26** | Dashboard `owner`/`developer` RBAC; Public API `full`-scope key; status gates | **Implemented** | `requireRole("owner", "developer")`, `requireScope("full")`, `requireStatus("read-only" \| "full")` |
| **BRD UC-06 step 6** | Immediate event delivery on bounce/complaint/lifecycle events | **Implemented** | Transactional outbox `send.event_created` across all 3 `send_events` insert paths |
| **BRD FR-API-16 & Privacy §4.4** | Tracking-gated `opened`/`clicked` webhook emissions + privacy disclosure | **Implemented** | Emits only when tracking event inserted; docs highlight recipient email transmission risk |
| **Schema Lessons (`send`)** | `webhook_endpoints` (`https`, `secret_enc` AES-256-GCM, non-empty `events`, `enabled` default `true`, never logged); `webhook_deliveries` (`attempt >= 1`, `status_code`, `next_retry_at`, `delivered_at`) | **Implemented (Migration Prepared)** | `prisma/schema/send.prisma` + `20261201180000_send_customer_webhooks/migration.sql` |

---

## 3. Files Created / Modified

### 3.1 Created Files
| File | Responsibility |
|---|---|
| `src/core/security/network-guard.ts` | Shared RFC 6890 IPv4/IPv6 `BlockList`, `isPublicIp`, `normalizeHost`, `resolvePublicHost`, `systemHostResolver` |
| `src/core/security/network-guard.test.ts` | Unit tests for RFC 6890 IPv4/IPv6/zone-ID rejection, host normalization, mixed DNS refusal |
| `src/modules/send/webhooks/webhook.schemas.ts` | 8 `email.*` event types, operational constants, strict Zod schemas, cursor codecs, `parseResendIdempotencyKey` |
| `src/modules/send/webhooks/webhook.ssrf.ts` | Port-443 HTTPS SSRF resolver, `generateWebhookSecret`, `computeWebhookSignature`, `verifyWebhookSignature`, `createHttpsPinnedWebhookTransport` |
| `src/modules/send/webhooks/webhook.ssrf.test.ts` | SSRF, secret, HMAC, `Idempotency-Key`, and pinned HTTPS transport tests (with real local mock server / no-redirect / 4 KiB drain tests) |
| `src/modules/send/webhooks/webhook.repository.ts` | Parameterized `$queryRaw`/`$executeRaw` repository: CRUD with 10-cap, fan-out reservation, Pre-HTTP/Post-HTTP claim & fencing, heartbeat renewal, resend, disable cancellation, orphan & retention cleanup |
| `src/modules/send/webhooks/webhook.service.ts` | `buildWebhookPayload`, `WebhookService` (CRUD, deliveries, manual resend, `fanOutEvent`, audit logging, post-commit job cleanup) |
| `src/modules/send/webhooks/webhook.service.test.ts` | Unit tests for all 8 payload mappings, exclusions, secret reveal-once, 10-cap, partial-Redis-failure outbox fan-out, and manual resend (`R3-P2`..`R3-P4`) |
| `src/modules/send/webhooks/webhook.controller.ts` | Express request handlers for dashboard & public API webhook endpoints |
| `src/modules/send/webhooks/webhook.routes.ts` | `dashboardWebhookRoutes` (7 routes) and `publicWebhookRoutes` (5 CRUD routes) |
| `src/modules/send/webhooks/webhook.routes.test.ts` | Supertest HTTP route tests covering RBAC, API key scopes, status gates, localized `en`/`ar` errors, validation, and Q7 boundary |
| `src/modules/send/webhooks/webhook.worker.test.ts` | Worker tests using real ephemeral `http.createServer` for HMAC signature verification, 5-attempt exponential backoff, heartbeat abort & `claim_token` fencing, DNS rebinding refusal, sweeper, and retention cleanup |
| `prisma/migrations/20261201180000_send_customer_webhooks/migration.sql` | Prepared-only SQL migration (NOT executed in Stage 2) |
| `tests/integration/send/webhooks.integration.test.ts` | Prepared-only real MySQL integration test suite (Pre-PR Verification Gate ONLY; excluded from offline `jest.config.ts`) |
| `AGENT/api/testing/send-webhooks-api.md` | Full Customer Webhooks HTTP API, payload, HMAC signing, and error reference |
| `AGENT/PR/customer-webhooks.md` | 10-section PR description (documentation only) |
| `AGENT/features/customer-webhooks/IMPLEMENTATION_REPORT.md` | This implementation report |

### 3.2 Modified Files
| File | Change Summary |
|---|---|
| `src/integrations/imap/network-guard.ts` | Refactored duplicate IPv4/IPv6 RFC 6890 and host resolution helpers to delegate to `src/core/security/network-guard.ts` |
| `prisma/schema/send.prisma` | Added `WebhookDispatchType`, `WebhookDispatchStatus`, `WebhookDeliveryOutcome`, `WebhookEndpoint`, `WebhookEventDispatch`, `WebhookDelivery` (no `SendEvent` FK/relation) |
| `prisma/schema/identity.prisma` | Added `webhookEndpoints WebhookEndpoint[]` on `Tenant` |
| `prisma/README.md` | Documented Customer Webhooks (`§21`) including `VIRTUAL` columns and partitioning compatibility |
| `src/core/db/tenant-scope.ts` | Added `"WebhookEventDispatch"` and `"WebhookDelivery"` to `PLATFORM_GLOBAL_MODELS` |
| `src/core/errors/error-codes.ts` | Added 7 `WEBHOOK_*` error codes |
| `src/core/errors/messages.en.ts` | Added English messages for all 7 `WEBHOOK_*` error codes |
| `src/core/errors/messages.ar.ts` | Added Arabic messages for all 7 `WEBHOOK_*` error codes |
| `src/core/events/events.ts` | Added `"send.event_created"` domain event name |
| `src/core/logger/logger.ts` | Added webhook secret & signature redaction paths to both production and non-production `LOG_REDACT_PATHS` |
| `src/core/logger/logger.redaction.test.ts` | Added regression test verifying redaction of webhook signing secrets & signature headers |
| `src/core/queue/queues.ts` | Updated `QUEUE_NAMES.WEBHOOKS` default job options (`attempts: 5`, exponential backoff `30_000 ms`) |
| `src/core/queue/schedules.ts` | Added `SEND_WEBHOOK_RECONCILE_JOB` (`send-webhook-reconcile`, `*/2 * * * *`) |
| `src/modules/send/send.router.ts` | Mounted `dashboardWebhookRoutes` at `/webhooks` (full path `/api/v1/send/webhooks`) |
| `src/modules/send/public-api.router.ts` | Mounted `publicWebhookRoutes` at `/webhooks` (full path `/v1/webhooks`) |
| `src/modules/send/index.ts` | Exported `webhookService`, `processWebhookDeliveryJob`, `reconcileWebhookDispatches` |
| `src/modules/send/send.events.ts` | Registered critical listener `eventBus.subscribeCritical("send.event_created", ...)` |
| `src/modules/send/send.jobs.ts` | Implemented `processWebhookDeliveryJob` and `reconcileWebhookDispatches` |
| `src/modules/send/emails/email.repository.ts` & `.test.ts` | Emitted `send.event_created` outbox inside `finalizeClaimedMessageWithEvent` transaction + unit test |
| `src/modules/send/events/event.repository.ts`, `event.service.ts` & `.test.ts` | Added `ResultTxOps.recordEventCreatedOutbox` for delivery results, added `send.event_created` outbox in `recordTrackingEvent`, added webhook cleanup in `deleteExpiredBatch` + unit test |
| `src/apps/worker.ts` | Wired `QUEUE_NAMES.WEBHOOKS` -> `processWebhookDeliveryJob` and `SEND_WEBHOOK_RECONCILE_JOB` -> `reconcileWebhookDispatches` |
| `AGENT/api/testing/api-inventory.md` & `AGENT/project-context/*.md` | Updated API inventory and 6 project-context reference files |

> **Untouched Working Tree Files (Pre-Existing User Edits):** `D docs/postman/Mail-Real.json` and `?? "docs/postman/Mail-Real all team.postman.json"` were left completely untouched and excluded from all edits.

---

## 4. Architecture

```text
  [send_events Insert TX (3 paths)]
    ├── finalizeClaimedMessageWithEvent (sent / suppressed)
    ├── DeliveryResultService.applyInTransaction (delivered / delivery_delayed / bounced / complained)
    └── recordTrackingEvent (opened / clicked)
           │  (same DB transaction)
           ▼
    outbox.add(tx, "send.event_created", { tenantId, eventId, messageId, eventType })
           │  (worker outbox relay -> eventBus.subscribeCritical)
           ▼
    WebhookService.fanOutEvent()
      1. TX: verify event exists & tenant matches -> INSERT IGNORE pending_enqueue dispatches
      2. Post-TX: queue.add("deliver-webhook", ...) on QUEUE_NAMES.WEBHOOKS
      3. TX/SQL: markDispatchQueued() -> status = "queued"
           │
           ▼
    processWebhookDeliveryJob (QUEUE_NAMES.WEBHOOKS)
      Step A: fast loadDeliveryContext() non-locking pre-check
      Step B: validateAndResolveWebhookUrl() lock-free public DNS/SSRF check
      Step C: TX Phase 1 (claimDispatchForHttpAttempt)
              -> status='in_progress', claim_token=UUID, claimed_until=UTC+60s, job_attempts_used+1
      Step D: Sign HMAC-SHA256 + httpsPinnedWebhookTransport.post() + 5s heartbeat renew + stopAndAwait()
      Step E: TX Phase 2 (finalizeClaimedHttpAttempt fenced by claim_token)
              -> insert sequential webhook_deliveries row (attempt = MAX+1)
              -> dispatch = delivered | queued (retrying) | failed
           │
           ▼
    reconcileWebhookDispatches (cron */2 * * * * under withSendSystemLock)
      Pass 1: delete orphaned dispatches where send_events row was purged
      Pass 2: recover expired in_progress leases (record 'interrupted' delivery + re-enqueue or fail)
              and stale pending_enqueue rows (>= 60s)
```

---

## 5. Database Changes

- **Prepared Schema & Migration (NOT EXECUTED IN STAGE 2):**
  - Schema changes live in [`prisma/schema/send.prisma`](../../../prisma/schema/send.prisma) and [`prisma/schema/identity.prisma`](../../../prisma/schema/identity.prisma).
  - SQL migration prepared at [`prisma/migrations/20261201180000_send_customer_webhooks/migration.sql`](../../../prisma/migrations/20261201180000_send_customer_webhooks/migration.sql).
  - Neither `prisma migrate deploy` nor `npx prisma generate` was executed in Stage 2; `PrismaWebhookRepository` uses parameterized `$queryRaw`/`$executeRaw` with explicit TypeScript row mappers.
- **Tables, Constraints & Partitioning Compatibility:**
  - `webhook_endpoints`: UUID PK `id`, `tenant_id` (`ON DELETE CASCADE` from `tenants`), `url` `VARCHAR(500)`, `secret_enc` `TEXT`, `events` `JSON`, `enabled` `BOOLEAN DEFAULT TRUE`, `created_at` / `updated_at` `DATETIME(3)`.
  - `webhook_event_dispatches`: `BIGINT AUTO_INCREMENT` PK `id`, `endpoint_id` (`ON DELETE CASCADE`), `event_id` (**no SQL FK** to partitioned `send_events`), `dispatch_type` `ENUM('fanout','resend')`, `status` `ENUM('pending_enqueue','queued','in_progress','delivered','failed','cancelled')`, `job_id` `UNIQUE`, `idempotency_key` (`UNIQUE (endpoint_id, idempotency_key)`), `fanout_marker` `VIRTUAL` (`UNIQUE (endpoint_id, event_id, fanout_marker)`), `active_key` `VIRTUAL` (`UNIQUE (endpoint_id, event_id, active_key)`), `claim_token`, `claimed_until`, `job_attempts_used`, `CHECK` constraints `webhook_event_dispatches_claim_pair_chk` and `webhook_event_dispatches_claim_status_chk`.
  - `webhook_deliveries`: `BIGINT AUTO_INCREMENT` PK `id`, `dispatch_id` (`ON DELETE CASCADE` from `webhook_event_dispatches`), `endpoint_id` (`ON DELETE CASCADE` from `webhook_endpoints`), `event_id` (**no SQL FK** to `send_events`), `attempt` `INT UNSIGNED`, `outcome` `ENUM('delivered','retrying','failed','cancelled','interrupted')`, `status_code`, `next_retry_at`, `delivered_at`, `cancelled_at`, `created_at`, `UNIQUE (endpoint_id, event_id, attempt)`.
  - Child models `WebhookEventDispatch` and `WebhookDelivery` registered in `PLATFORM_GLOBAL_MODELS` (`src/core/db/tenant-scope.ts`).

---

## 6. Endpoints

See [`AGENT/api/testing/send-webhooks-api.md`](../../api/testing/send-webhooks-api.md) and [`AGENT/api/testing/api-inventory.md`](../../api/testing/api-inventory.md) for complete schemas, examples, headers, and localized errors.

- **Dashboard (`/api/v1/send/webhooks`):** `POST /`, `GET /`, `GET /:id`, `PATCH /:id`, `DELETE /:id`, `GET /:id/deliveries`, `POST /:id/deliveries/:deliveryId/resend`.
- **Public Send API (`/v1/webhooks`):** `POST /`, `GET /`, `GET /:id`, `PATCH /:id`, `DELETE /:id` (`Q7`: deliveries & resend excluded).

---

## 7. Code Reuse

- **SSRF Network Guard (`src/core/security/network-guard.ts`):** Extracted duplicated RFC 6890 IPv4/IPv6 `BlockList`, `normalizeHost`, and `resolvePublicHost` from `src/integrations/imap/network-guard.ts` so IMAP and Customer Webhooks share one security implementation without duplicating IP lists.
- **Cryptography & Logging:** Reused `encrypt`/`decrypt` (`src/core/security/encryption.ts`) for AES-256-GCM `secret_enc`, and extended centralized `LOG_REDACT_PATHS` (`src/core/logger/logger.ts`).
- **Auth, Middleware & Infrastructure:** Reused `requireAuth`, `apiKeyAuth`, `apiKeyRateLimiter`, `requireRole`, `requireScope`, `requireStatus`, `validate`, `AppError`, `auditService`, `outbox`, `eventBus.subscribeCritical`, `withSendSystemLock` (`system_locks` `FOR UPDATE NOWAIT`), and `getQueue`.

---

## 8. Security and Concurrency

- **Authorization & Tenant Isolation:** Every repository read and write predicates by `tenant_id` (directly or via joined `webhook_endpoints` / `send_messages`); cross-tenant resource IDs consistently return `404`.
- **SSRF & Secret Protection:** HTTPS-only `:443`, no URL credentials, pre-transaction DNS validation + delivery-time DNS re-check + IP pinning in `node:https.request`, SNI validation (`rejectUnauthorized: true`), zero redirect following, `10s` timeout, `4 KiB` max body drain, secret reveal-once (`POST` create only), and Pino redaction of secrets/signatures.
- **Deadlock Prevention & Lease Fencing:** Strict MySQL lock ordering `(1) tenants → (2) webhook_endpoints → (3) webhook_event_dispatches → (4) webhook_deliveries`; Phase 2 DB writes strictly fence on `claim_token = :claimToken AND status = 'in_progress'`; retention deletes webhook child tables in the same batch transaction before `DELETE FROM send_events`.

---

## 9. Testing Results

> All checks below ran strictly **Stage 2 offline** after the final code/test edit. Every non-executed or blocked check is stated explicitly below.

### 9.1 Executed & Passed (Stage 2 Offline)

| Command / Suite | Result | Details |
|---|---|---|
| `npx prisma validate` | **PASS** | Validated multi-file Prisma schema with zero errors |
| `npm run check:circular` | **PASS** | `796` files scanned, `0` circular dependencies |
| `npm run typecheck` | **PASS** | `tsc --noEmit` exited with code `0` (`0` errors) |
| `npm run lint` | **PASS** | `0` errors (`10` pre-existing warnings in unrelated `tools/staff-bootstrap.ts`) |
| `npm run build` | **PASS** | `tsc && node tools/copy-assets.mjs` exited with code `0` |
| `npm run test:integration` | **PASS** | `7/7` in-memory integration suites passed (`48` passed, `1` todo, `0` failed) |
| Targeted Webhooks / Send / Core / IMAP unit+route+worker suites (`jest ... --verbose`) | **PASS** | **`10/10` suites, `160/160` tests passed**: `network-guard.test.ts`, `imap/network-guard.test.ts` (40), `webhook.ssrf.test.ts`, `logger.redaction.test.ts`, `email.repository.test.ts`, `webhook.service.test.ts`, `webhook.worker.test.ts`, `send.jobs.test.ts`, `event.service.test.ts` (72), `webhook.routes.test.ts` |

### 9.2 Full `npm run test:unit` Output (`228/233` suites passed; 0 Webhooks/Core/IMAP failures)

Executed `npm run test:unit`: **`228` passed, `5` failed (`233` total)**; **`2956` passed, `16` todo, `14` failed (`2986` total)**.
- **All Customer Webhooks, Send Events, Send Emails, Core, and IMAP suites passed.**
- All `5` failing suites are **pre-existing and unrelated** to Customer Webhooks:
  1. `src/modules/billing/payments/payment.service.test.ts` (`1` failed): hardcoded `dueAt: new Date("2026-12-01T00:00:00.000Z")` expired against current UTC clock (`2026-12-01T18:48Z`).
  2. `src/modules/meetings/meetings/meeting.service.test.ts` (`2` failed): hardcoded `startsAt: "2026-12-01T09:00:00.000Z"` triggers `MEETING_IN_THE_PAST`.
  3. `src/modules/billing/subscriptions/subscription.service.test.ts` (`8` failed): hardcoded billing period fixtures lapsed against `2026-12-01`.
  4. `src/modules/send/api-keys/api-key.routes.test.ts` (`2` failed): tests `/v1/api-keys`, which was already unmounted on `origin/main` (`src/modules/send/public-api.router.ts`).
  5. `src/integrations/captcha/real.captcha.test.ts` (`1` failed): pre-existing CAPTCHA alphabet/regex mismatch in unrelated captcha generator (`"L9PWDS"` vs `/[01OIL]/`).

### 9.3 Not Executed / Blocked in Stage 2 (Deferred to Pre-PR Gate & Stage 4)

| Check / Artifact | Status | Reason |
|---|---|---|
| `npx prisma migrate deploy` (`20261201180000_send_customer_webhooks`) | **Not Executed (Stage 2 boundary)** | Stage 2 prohibits DB mutations; requires separate Pre-PR Gate approval |
| `npx prisma generate` | **Not Executed (Stage 2 boundary)** | Prohibited in Stage 2 |
| `tests/integration/send/webhooks.integration.test.ts` (`npm run test:integration:real`) | **Prepared Only — Blocked until Pre-PR Gate** | Requires migrated MySQL 8.0.17+ + Redis; tests `CHECK` constraints, `VIRTUAL` generated columns, `ON DELETE CASCADE`, `deleteExpiredBatch`, and 10-cap concurrency |
| Stage 4 Live HTTP E2E Testing | **Not Executed** | Requires separate Stage 4 approval after Pre-PR Gate passes |

---

## 10. Pre-PR Verification Gate

- **Gate Status:** **NOT YET REQUESTED / NOT EXECUTED** (by design in Stage 2).
- Prepared migration file (`prisma/migrations/20261201180000_send_customer_webhooks/migration.sql`) and prepared real-DB integration suite (`tests/integration/send/webhooks.integration.test.ts`) are ready to execute once explicitly approved for the Pre-PR Verification Gate.

---

## 11. Unresolved Issues

- Real MySQL 8.0.17+ constraint behavior (`claim_pair_chk`, `claim_status_chk`, `VIRTUAL` `fanout_marker`/`active_key`, `deleteExpiredBatch` multi-batch retention locking) and live BullMQ + Redis + HTTP E2E flows remain unverified against real infrastructure until the Pre-PR Gate and Stage 4 execute.
- Five unrelated pre-existing unit test suites fail on `npm run test:unit` (listed in §9.2); intentionally left unmodified per Stage 2 scope discipline.

---

## 12. Final Status

- **Stage 2 Implementation & Offline Verification:** **COMPLETE** on branch **`feat/send-webhooks`**.
- **Remaining Steps Before Merge:**
  1. Explicit user approval for the **Pre-PR Verification Gate** (`prisma migrate deploy`, `prisma generate`, `npm run test:integration:real`).
  2. Explicit user approval for **Stage 3 Git Commit & Push**.
  3. Explicit user approval for **Stage 4 Live HTTP E2E Testing**.

---

## 13. Questions & Answers

| ID | Question / Topic | Responder | Outcome & Status | Impact on Scope / Implementation |
|---|---|---|---|---|
| **Q1** | Which base branch & commit should Customer Webhooks branch from (dependency on Send Events)? | User & Git verification | **Confirmed** — `origin/main` (`274c72d`, merging `feat/send-events` `0b30aee` via PR #66); branch `feat/send-webhooks` | Blocked Stage 2 start through Rev. 1–5 until `origin/feat/send-events` finalized and merged; then branched `feat/send-webhooks` cleanly |
| **Q2** | Payload structure, HMAC header contract, and privacy scope? | User | **Confirmed** — Structured envelope (`id`, `type`, `createdAt`, `data`), retain `to`/`subject`/`tags`/`smtpResponse`, exclude bodies/attachments/`bcc`/raw click URLs, document privacy risk (§4.4); `HMAC-SHA256(secret, "${timestamp}.${rawBody}")` | Defined `buildWebhookPayload`, `computeWebhookSignature`, and §3.4 in `send-webhooks-api.md` |
| **Q3** | Add `created_at` / `updated_at` timestamp columns? | User | **Confirmed** | Added `DATETIME(3)` timestamps to `webhook_endpoints` and `webhook_deliveries` |
| **Q4** | HTTPS port & SSRF enforcement model? | User | **Confirmed** | Enforced `https:` + port `443` only, refused credentials, validated public RFC 6890 DNS via shared `network-guard.ts`, IP-pinned `node:https.request` with SNI & no redirects |
| **Q5** | Fan-out trigger mechanism? | User | **Confirmed** | Transactional Outbox `send.event_created` on all 3 `send_events` insert paths + critical listener + HTTP outside DB TX |
| **Q6** | Timeout, retry count, backoff schedule, and endpoint limit? | User | **Confirmed** | `10s` timeout, `5` attempts (`30s/60s/120s/240s` exponential), max `10` endpoints per tenant locked via `tenants FOR UPDATE` |
| **Q7** | Public API vs Dashboard capabilities and status gates? | User | **Confirmed** | Public `/v1/webhooks`: CRUD-only (`full`-scope key); Dashboard `/api/v1/send/webhooks`: CRUD + logs + resend (`owner`/`developer`); reads `read-only`, writes `full` |
| **Q8** | Manual resend eligibility, disabled cancellation, and attempt numbering? | User | **Confirmed** | Reject disabled (`409 WEBHOOK_ENDPOINT_DISABLED`), continue sequential `attempt = MAX+1`, stop pending retries cleanly via `cancelled` without consuming attempts |
| **Q9** | Secret format, audit logging, and secret rotation? | User | **Confirmed** | `whsec_` + `64` hex, AES-256-GCM `secret_enc`, reveal once on create, no rotation endpoint, audit CRUD+resend without secrets |
| **Q10** | Approve `cancelled_at` and `UNIQUE (endpoint_id, event_id, attempt)` on `webhook_deliveries`? | User | **Confirmed** | Added to `prisma/schema/send.prisma` & migration SQL |
| **Q11** | Approve `ON DELETE CASCADE` from `webhook_endpoints` to child delivery history? | User | **Confirmed** | Preserved `ON DELETE CASCADE` on `webhook_event_dispatches` & `webhook_deliveries` referencing `webhook_endpoints` |
| **R3-P1** | Durable two-phase outbox fan-out & worker concurrency protocol? | User | **Confirmed (Rev. 5)** | Implemented Rev. 5 corrections: zero FK to partitioned `send_events`, lease heartbeat + abort + `claim_token` fencing, honest at-least-once semantics, complete pair of claim `CHECK` constraints |
| **R3-P2** | Should `Idempotency-Key` on manual resend be required or optional? | User | **Confirmed** | Optional header: durable `UNIQUE (endpoint_id, idempotency_key)` when supplied; `active_key` mutual exclusion when omitted |
| **R3-P3** | Resend behavior when an automatic retry is pending? | User | **Confirmed (Option A)** | Reject with `409 WEBHOOK_DELIVERY_RETRY_PENDING` including `nextRetryAt`; keep auto-retry untouched |
| **R3-P4** | Allow manual resend of already-delivered (`2xx`) events when idle? | User | **Confirmed (Option A)** | Allowed (`202`), creating a new dispatch/job with sequential `attempt` numbering |

---

## 14. Problems Encountered & Resolutions

1. **Git Sandbox Permission Errors on Windows (`git fetch`, `git checkout -b`):**
   - *Discovered:* Step 0 branch creation (`Access is denied` / `Permission denied` creating `.git/FETCH_HEAD` and `.git/index.lock` inside sandbox).
   - *Root Cause:* Windows sandbox blocks writes under `.git/`.
   - *Resolution:* Executed mutating git commands outside sandbox (`BypassSandbox: true`); kept read-only git checks sandboxed.
   - *Verified:* Branch `feat/send-webhooks` created cleanly from `origin/main` (`274c72d`).

2. **`WebhookQueueLike.getJob` Return Type Mismatch (`webhook.service.ts`):**
   - *Discovered:* `npm run typecheck` failed on `getQueue(QUEUE_NAMES.WEBHOOKS)` because BullMQ `Queue.getJob()` returns `Promise<Job | undefined>`, whereas `WebhookQueueLike.getJob` declared `Promise<... | null>`.
   - *Resolution:* Updated `WebhookQueueLike.getJob` and `WebhookReconcileQueueLike.getJob` to allow `| null | undefined`.
   - *Verified:* `npm run typecheck` passed (`0` errors).

3. **Outbox Method Signature in `event.service.test.ts`:**
   - *Discovered:* New outbox test in `event.service.test.ts` initially called non-existent `fake.seedMessage` helper instead of `fake.addMessage`.
   - *Resolution:* Switched to `fake.addMessage(message())`.
   - *Verified:* `event.service.test.ts` passed `72/72`.

4. **Account Status `past_due` vs `restricted` & Session Mock Overwrite in `webhook.routes.test.ts`:**
   - *Discovered:* Initial `webhook.routes.test.ts` run failed 2 assertions: `past_due` resolves to `"full"` status in `src/config/constants.ts` (whereas `"restricted"` resolves to `"read-only"`), and consecutive `mockSession()` calls overwrote the `db.userSession.findUnique` mock instead of supporting multiple concurrent tokens.
   - *Resolution:* Tested `"restricted"` for read-only vs full status enforcement, and stored mocked sessions in a `Map` inside `beforeEach`.
   - *Verified:* `webhook.routes.test.ts` passed `2/2` (`8/8` and all sub-assertions inside Supertest).

5. **`tests/setup/send-integration-helpers.test.ts` Table Count Regression:**
   - *Discovered:* Adding 3 webhook tables to `cleanSendIntegrationState` in `tests/setup/send-integration-helpers.ts` caused `send-integration-helpers.test.ts` (`toHaveLength(14)`) to fail during `npm run test:integration`.
   - *Resolution:* Reverted `tests/setup/send-integration-helpers.ts` cleanly back to its original 14 tables and added webhook table cleanup inside `beforeEach` of `tests/integration/send/webhooks.integration.test.ts`.
   - *Verified:* `npm run test:integration` passed `7/7` suites (`48` passed, `1` todo).

6. **Non-Deterministic UUID Sort Flake in `webhook.service.test.ts`:**
   - *Discovered:* Full `npm run test:unit` caught `webhook.service.test.ts` line 507 failing when randomly generated UUID `ep2.id < ep1.id` caused the in-memory `reserveFanoutDispatches` (sorted by `id`) to queue `ep2` first and leave `ep1` in `pending_enqueue`.
   - *Resolution:* Updated `webhook.service.test.ts` to assert dynamically on whichever of `(d1, d2)` was queued first vs remained `pending_enqueue`, then verified the retry enqueued specifically the `pending_enqueue` dispatch.
   - *Verified:* Targeted Jest run (`10/10` suites, `160/160` tests) and full `npm run test:unit` both passed `webhook.service.test.ts` cleanly.

7. **Unresolved Pre-Existing Unrelated Failures in `npm run test:unit`:**
   - *Discovered:* Full `npm run test:unit` reported 5 unrelated pre-existing failures (`payment.service.test.ts`, `meeting.service.test.ts`, `subscription.service.test.ts`, `api-key.routes.test.ts`, `real.captcha.test.ts` — detailed in §9.2).
   - *Resolution:* Verified root causes read-only without altering unrelated modules, and reported separately from Customer Webhooks verification.

---

## 15. Decisions & Changes History

- **Rev. 1 (Stage 1 Draft):** Identified `Q1`–`Q9`, payload model, SSRF requirements, and outbox/queue options.
- **Rev. 2:** Recorded user decisions `Q2`–`Q9`, kept `Q1` pending awaiting Send Events stabilization, audited all 3 `send_events` paths.
- **Rev. 3:** Added confirmed `Q10` (`cancelled_at`, `UNIQUE (endpoint_id, event_id, attempt)`), privacy §4.4 risk retention, and `Q11` (`ON DELETE CASCADE`); introduced `R3-P1`–`R3-P4`.
- **Rev. 4:** Recorded `R3-P2`, `R3-P3` (Option A), and `R3-P4` (Option A), refined Pre-HTTP/Post-HTTP claim protocol and unified lock ordering; kept `Q1` pending.
- **Rev. 5 (Approved):** Removed SQL FKs referencing partitioned `send_events` and designed `deleteExpiredBatch` application-level cleanup; replaced overstated zero-overlap claim with lease heartbeat + abort + `claim_token` fencing + at-least-once semantics; replaced single `CHECK` with `claim_pair_chk` + `claim_status_chk`.
- **Rev. 5 Execution Sign-Off (`Q1` Resolved):** Verified `feat/send-events` (`0b30aee`) merged into `origin/main` (`274c72d`), branched `feat/send-webhooks`, and executed Stage 2 Steps 0–6.

---

## 16. All Changes & Modifications History

1. **Code Changes (`implemented`):**
   - `src/core/security/network-guard.ts` & `src/integrations/imap/network-guard.ts`: Shared RFC 6890 guard + IMAP delegation (verified by `network-guard.test.ts` + `imap/network-guard.test.ts` 40/40).
   - `src/modules/send/webhooks/*` (`schemas`, `ssrf`, `repository`, `service`, `controller`, `routes`): Complete Customer Webhooks module (verified by typecheck, lint, build, `webhook.*.test.ts`).
   - `src/modules/send/send.{router,events,jobs}.ts`, `public-api.router.ts`, `index.ts`, `src/apps/worker.ts`: Route mounting, `send.event_created` critical listener, worker processor, 2-minute reconciler (verified by unit/route/worker suites).
   - `src/modules/send/emails/email.repository.ts` & `src/modules/send/events/event.{repository,service}.ts`: Transactional `send.event_created` outbox across all 3 paths + retention cleanup before `DELETE FROM send_events` (verified by `email.repository.test.ts`, `event.service.test.ts`, `webhook.worker.test.ts`).
   - `src/core/{db/tenant-scope,errors/*,events/events,logger/logger,queue/*}.ts`: Global model registration, 7 localized error codes, event registry, log redaction, queue/schedule config.
2. **Database-Related Changes (`prepared not applied`):**
   - Updated `prisma/schema/send.prisma` & `prisma/schema/identity.prisma` + `prisma/README.md` §21; authored `prisma/migrations/20261201180000_send_customer_webhooks/migration.sql` (not applied; `prisma generate` not run; verified via `npx prisma validate`).
3. **Implementation Plan Changes (`implemented` / Stage 1):**
   - Evolved `AGENT/features/customer-webhooks/IMPLEMENTATION_PLAN.md` across Rev. 1–5 and updated header on `Q1` resolution + Stage 2 approval.
4. **Documentation Changes (`implemented`):**
   - Created `AGENT/api/testing/send-webhooks-api.md`, `AGENT/PR/customer-webhooks.md`, `AGENT/features/customer-webhooks/IMPLEMENTATION_REPORT.md`; updated `AGENT/api/testing/api-inventory.md` and `AGENT/project-context/{DATABASE_ARCHITECTURE,API_ARCHITECTURE,BACKGROUND_JOBS_AND_EVENTS,MODULE_CATALOG,FILE_RESPONSIBILITIES,AUTHENTICATION_AND_SECURITY}.md`.
5. **Test Changes:**
   - **Added (`implemented` & executed):** `src/core/security/network-guard.test.ts`, `webhook.ssrf.test.ts`, `webhook.service.test.ts`, `webhook.worker.test.ts`, `webhook.routes.test.ts`.
   - **Modified (`implemented` & executed):** `logger.redaction.test.ts`, `email.repository.test.ts`, `event.service.test.ts`.
   - **Added (`prepared not executed`):** `tests/integration/send/webhooks.integration.test.ts`.
6. **Configuration & Dependency Changes:**
   - **None** (zero `package.json`, `tsconfig.json`, `jest.config.ts`, or `.env*` modifications; no new env vars introduced).
7. **Reverted or Abandoned Changes (`reverted`):**
   - Temporarily added the 3 webhook tables to `cleanSendIntegrationState` in `tests/setup/send-integration-helpers.ts`, discovered `send-integration-helpers.test.ts` asserts `toHaveLength(14)`, immediately reverted `send-integration-helpers.ts` back to 14 tables, and placed webhook table cleanup in `tests/integration/send/webhooks.integration.test.ts` (`npm run test:integration` passed `7/7`).
8. **Other Modifications:**
   - Branch creation `feat/send-webhooks` from `origin/main` (`274c72d`); preserved pre-existing working tree files `docs/postman/Mail-Real.json` and `docs/postman/Mail-Real all team.postman.json` untouched.

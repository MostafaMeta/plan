# Implementation Plan — Customer Webhooks (`customer-webhooks`) — Revision 2

**Status:** **Stage 1 — Revision 2 Under Review (`Q2`–`Q9` Confirmed; `Q1` Base Branch STILL PENDING — NO implementation, branch creation/switching, source edits, migrations, Prisma generation, seeds, DB operations, commit, or push authorized yet)**
**Revision History:**
- **Rev. 1 (2026-11-30):** Initial Stage 1 discovery across BRD v1.8, Schema Lessons, Architecture, Desktop Screen `9.8 Webhooks`, and existing codebase; surfaced `Q1`–`Q9`.
- **Rev. 2 (2026-12-01):** Incorporated confirmed user decisions `Q2`–`Q9`; kept `Q1` explicitly **PENDING** with exact verified `feat/send-events` branch/SHA/gate status; audited all 3 `send_events` insertion paths on `feat/send-events`; refined `node:https.request` IP-pinning / no-redirect SSRF design (port `443` only), concurrent 10-endpoint cap locking, concurrent resend sequential `attempt` allocation, and disabled/deleted endpoint retry cancellation model.

**Feature Folder:** `AGENT/features/customer-webhooks/`
**Target Modules:** `src/modules/send/webhooks/`, `src/modules/send/send.jobs.ts`, `src/modules/send/send.events.ts`, `src/modules/send/emails/email.repository.ts`, `src/modules/send/events/event.repository.ts`, `src/modules/send/events/event.service.ts`, `src/apps/worker.ts`, `src/modules/send/send.router.ts`, `src/modules/send/public-api.router.ts`, `src/core/security/`, `src/core/db/tenant-scope.ts`, `src/core/logger/logger.ts`, `prisma/schema/send.prisma`, `prisma/schema/identity.prisma`

---

## 1. Scope, Requirements, and Acceptance Criteria

### 1.1 Feature Scope
Implement outbound customer webhooks for Mail Real Send so customer applications can register HTTPS (`:443`) webhook endpoints, subscribe to any non-empty subset of the 8 `email.*` lifecycle events (BRD §31), receive HMAC-SHA256 signed POST notifications with automatic exponential-backoff retries (5 total attempts), inspect every attempt in a cursor-paginated delivery log, and manually resend deliveries from the dashboard (FR-API-11, UC-06 step 6, Screen `9.8 Webhooks`).

### 1.2 Confirmed Requirements
1. **Dashboard API (`/api/v1/send/webhooks`, `owner` & `developer`):** CRUD (`GET /`, `GET /:id`, `POST /`, `PATCH /:id`, `DELETE /:id`) + Delivery Log (`GET /:id/deliveries`, cursor-paginated, max `100`) + Manual Resend (`POST /:id/deliveries/:deliveryId/resend`).
2. **Public Send API (`/v1/webhooks`, `apiKeyAuth` + `requireScope("full")`):** CRUD **only** (`GET /`, `GET /:id`, `POST /`, `PATCH /:id`, `DELETE /:id`). Delivery logs and manual resend are **not** exposed on `/v1/webhooks` in this task (`Q7`).
3. **Validation & SSRF Protection (`Q4`):** `https://` on port `443` only; refuse credentials in URL; validate DNS resolution (rejecting all non-public RFC 6890 IPv4/IPv6 addresses) at create, update, and immediately before every delivery; pin the validated IP on `node:https.request` with TLS SNI + `Host` header; never follow redirects.
4. **Signing Secret (`Q9`):** Format `whsec_<64 lowercase hex chars>` (`crypto.randomBytes(32)`), encrypted at rest with AES-256-GCM (`secret_enc`), revealed once on `POST` creation, never returned later, never logged, **no secret rotation endpoint** in this task.
5. **Event Payload & HMAC Signature (`Q2`):** Structured event envelope (`id`, `type`, `createdAt`, `data` with safe event-specific metadata — zero bodies, attachments, `bcc`, or raw click destination URLs) signed over `${timestamp}.${rawBody}` with `X-MailReal-Timestamp` and `X-MailReal-Signature: t=<unix_sec>,v1=<hex_hmac_sha256>`.
6. **Transactional Outbox Fan-Out (`Q5`):** Every `send_events` insertion writes `outbox_events` (`send.event_created`) in the **same DB transaction**; a critical worker listener fans out one BullMQ `webhooks` job per matching enabled endpoint (`JSON_CONTAINS`) using deterministic BullMQ-safe `jobId` (IDs only in job data).
7. **Timeout, Retries, Backoff & Endpoint Cap (`Q6`):** `10s` HTTP timeout per attempt; `5` total attempts (initial + 4 retries at `30s, 60s, 120s, 240s`); max `10` endpoints per tenant enforced safely under concurrent creation via `tenants FOR UPDATE`.
8. **Manual Resend, Sequential Attempts & Disabled/Deleted Cancellation (`Q8`):** Reject manual resend on disabled endpoints (`409 WEBHOOK_ENDPOINT_DISABLED`); allocate sequential `attempt` numbers safely under concurrent resends (`UNIQUE (endpoint_id, event_id, attempt)` + `webhook_endpoints FOR UPDATE`); stop pending retries cleanly when an endpoint is disabled or deleted without consuming an attempt number or mislabeling as an HTTP failure.
9. **Schema, Cascade & Tenant Isolation (`Q3`):** Add `webhook_endpoints` (with `created_at`, `updated_at`) and `webhook_deliveries` (with `created_at` and nullable `cancelled_at` for cleanly representing halted retry chains), `ON DELETE CASCADE` from `send_events` and `webhook_endpoints`, register `"WebhookDelivery"` in `PLATFORM_GLOBAL_MODELS`, enforce `404` across tenants.

### 1.3 Acceptance Criteria
- [ ] An endpoint receives every subscribed `email.*` event with the exact structured envelope and valid `X-MailReal-Timestamp` + `X-MailReal-Signature` (`t=...,v1=...`) verifiable by the receiver.
- [ ] Failed deliveries (`5xx`, non-`2xx`, `3xx`, `10s` timeout, network error) retry automatically up to 5 total attempts (`30s, 60s, 120s, 240s`) with one `webhook_deliveries` row per attempt.
- [ ] Developers can resend a delivery from the dashboard log (continuing sequential `attempt` numbering safely under concurrency), and resend is rejected with `409 WEBHOOK_ENDPOINT_DISABLED` when disabled.
- [ ] Disabling or deleting an endpoint with pending retries halts remaining attempts cleanly without consuming extra attempt numbers or mislabeling the delivery as a failed HTTP attempt.
- [ ] Endpoints using `http://`, non-`443` ports, credentials in URL, or hosts resolving to private/loopback/link-local IPs are refused at create, update, and delivery time.
- [ ] Signing secret (`whsec_<64 hex>`) is returned once on create, stored only as AES-256-GCM `secret_enc`, and never appears in logs or audit records.
- [ ] Tenant B receives `404` on all of Tenant A's endpoints, delivery logs, and resend attempts.

---

## 2. Review Findings and Verified Repository / Dependency State

### 2.1 Verified State of Send Events Dependency (Required to Resolve `Q1`)
Inspected read-only via Git and repository files on `2026-12-01`:
- **Current Checked-Out Branch:** `feat/send-events` (local branch only; `origin/feat/send-events` does **not** exist on `origin`).
- **`HEAD` Commit SHA:** `6f89d2baa501e2639a4af620e10accbfa014d90b` (`6f89d2b Merge pull request #64 from metasoftware-2030/feat/send-emails`), which currently equals `origin/main` (`6f89d2b`).
- **Working Tree State on `feat/send-events`:** Send Events implementation (`src/modules/send/events/*`, `prisma/schema/send.prisma`, `prisma/migrations/20261201120000_send_events_recipient_dedupe_and_recipient_indexes/`, `email.repository.ts`, `send.jobs.ts`, `tests/integration/send/send-events.integration.test.ts`, etc.) is **uncommitted in the local working tree** (0 commits ahead of `6f89d2b`).
- **Send Events Verification Status (`AGENT/features/send-emails/send-events/IMPLEMENTATION_REPORT.md`):**
  - Stage 2 + post-review fixes (`A`, `B`, `D-I3`, `D-I4`, `D-I8`) complete; offline checks passed (`prisma validate`, `typecheck`, `lint`, `check:circular`, `build`, 12 focused suites `180/180`, mocked `test:integration` `48/48`).
  - **Pre-PR Verification Gate:** **IN PROGRESS — NOT PASSED** (DB migration deploy, `prisma generate`, `db:seed`, `test:integration:real`, and MVI/perf validation are prepared and held pending separate user approval).
  - **Stage 3 (Commit & Push):** **NOT EXECUTED** (no commit, no push, no PR merged).
- **Direct Dependency Impact:** Customer Webhooks integrates directly with Send Events' `send_events` schema (`recipient`, `dedupe_key`), all 3 `send_events` insertion paths (`email.repository.ts`, `event.repository.ts`, `event.service.ts`), and retention deletion (`deleteExpiredBatch` deleting `send_events`, which triggers `ON DELETE CASCADE` to `webhook_deliveries`). Therefore **`Q1` remains PENDING** until the user confirms whether Send Events will first complete its Pre-PR Gate + Stage 3 commit/merge, and which exact committed SHA/branch Customer Webhooks should branch from.

### 2.2 BRD, Schema Lessons, Architecture & UI Citations
- **BRD v1.8 (`AGENT/foundation/brd_extracted.txt`):** FR-API-11 (HMAC webhooks, retries, delivery log, resend button), §31 (CRUD `/v1/webhooks` & 8 `email.*` events), UC-06 step 6, §5.1 & §26 (`owner` & `developer`), §25 (account status access levels: `read-only` for GET, `full` for writes).
- **Desktop Screen `9.8 Webhooks` (`AGENT/foundation/MailReal-Desktop-Complete.html`):** Endpoints table (URL, Events, Status, Log link); Delivery log table (Event, Attempt, Response, Time — shown for both `200` and `500` rows — and Resend button).
- **Schema Lessons (`AGENT/foundation/schema_lessons.txt`):** `webhook_endpoints` (`id`, `tenant_id`, `url`, `secret_enc`, `events`, `enabled`) and `webhook_deliveries` (`id`, `endpoint_id`, `event_id`, `attempt`, `status_code`, `next_retry_at`, `delivered_at`), extended per confirmed `Q3` with `created_at`/`updated_at` and per `Q8` with nullable `cancelled_at`.
- **Backend Architecture (`AGENT/foundation/architecture.txt`):** §11 tenant isolation (`webhook_deliveries` global child table reached through `webhook_endpoints`), §13 `webhooks` queue (5 attempts, exponential backoff, IDs-only job data), §15 cursor pagination max `100`, §16 AES-256-GCM secrets.
- **Actual Codebase Findings:**
  - `src/modules/send/webhooks/*`: 5 empty `0`-byte files + placeholder `webhook.service.test.ts`.
  - `src/core/queue/queues.ts:12,53`: `QUEUE_NAMES.WEBHOOKS` already declared, but `src/apps/worker.ts:87-194` (`processJob`) has no `QUEUE_NAMES.WEBHOOKS` branch.
  - `src/integrations/imap/network-guard.ts:1-152`: Existing RFC 6890 IPv4/IPv6 `BlockList`, `isPublicIp()`, and `HostResolver` ready to extract to `src/core/security/network-guard.ts`.
  - `src/core/logger/logger.ts:37-159`: Redacts top-level `"secret"` only; needs nested webhook secret & signature header redaction paths.

---

## 3. Confirmed Decisions & Pending Question (`Q1`–`Q9` Decision Table)

| ID | Topic | Status | Decision / Current State |
| --- | --- | --- | --- |
| **Q1** | Git Base Branch | **PENDING** | Do **not** assume `feat/send-emails`, `feat/send-events`, or `main`. Current checked-out local branch is `feat/send-events` at HEAD `6f89d2baa501e2639a4af620e10accbfa014d90b` (`origin/main`, PR #64 `feat/send-emails` merged), with Send Events changes **uncommitted** and Pre-PR Gate **IN PROGRESS — NOT PASSED**. Awaiting user confirmation of the approved base branch/commit once Send Events readiness is decided. |
| **Q2** | Payload & Signature | **CONFIRMED (Option A + A)** | Structured event envelope `{ id, type, createdAt, data }` using `send_events.occurred_at` and safe event-specific metadata (no bodies, attachments, `bcc`, or raw click URLs). Timestamped HMAC-SHA256 headers: `X-MailReal-Timestamp: <unix_sec>` and `X-MailReal-Signature: t=<unix_sec>,v1=<hex_hmac_sha256>` over `${timestamp}.${rawBody}`. |
| **Q3** | Timestamp Columns | **CONFIRMED (Option A)** | Add `created_at` and `updated_at` (`DATETIME(3)`) to `webhook_endpoints`, and `created_at` (`DATETIME(3)`) to `webhook_deliveries` using project UTC conventions. |
| **Q4** | HTTPS Port & SSRF | **CONFIRMED (Option A)** | HTTPS **port `443` only**; reject credentials & non-public RFC 6890 IPv4/IPv6 addresses at create, update, and every delivery; pin validated IP in `node:https.request` with TLS SNI + `Host` header; do not follow redirects (no unsupported `redirect: "manual"` option). |
| **Q5** | Fan-Out Trigger | **CONFIRMED (Option A)** | **Transactional Outbox:** write `send.event_created` inside the same DB transaction as every `send_events` insert; critical worker listener performs idempotent fan-out with deterministic `jobId`; outbound HTTP strictly outside transactions. |
| **Q6** | Timeout, Retries, Backoff & Limit | **CONFIRMED** | `10s` HTTP timeout; **`5` total attempts** (1 initial + 4 retries); **`30s`** exponential backoff base (`30s, 60s, 120s, 240s`); max **`10` endpoints per tenant** enforced concurrency-safely (`tenants FOR UPDATE`). |
| **Q7** | API Surface & Auth | **CONFIRMED** | Dashboard `/api/v1/send/webhooks`: CRUD + delivery logs + manual resend (`owner`, `developer`). Public `/v1/webhooks`: **CRUD only** (`apiKeyAuth` + `requireScope("full")`; NO deliveries/resend). Reads use `requireStatus("read-only")`; writes use `requireStatus("full")`. |
| **Q8** | Resend, Attempts & Disabled/Deleted Stops | **CONFIRMED (A + A + Explicit)** | Reject manual resend on disabled endpoint (`409 WEBHOOK_ENDPOINT_DISABLED`); sequential `attempt` numbering continued safely under concurrent resends; stop pending retries cleanly on disable/delete without consuming an extra attempt number or mislabeling as an HTTP failure. |
| **Q9** | Secret Format, Audit & Rotation | **CONFIRMED** | `whsec_` + `64` lowercase hex chars (`crypto.randomBytes(32)`), AES-256-GCM encrypted (`secret_enc`), shown once on create, never returned again or logged, **NO secret rotation endpoint**. Audit `create`, `update`, `delete`, `resend` without secrets. |

---

## 4. Event-Type-to-Payload Mapping & Signature Verification (`Q2`)

### 4.1 Envelope Contract (Exact Match to `SendEvent` + `SendMessage`)
Every webhook HTTP `POST` body is UTF-8 JSON serialized once (`rawBody = JSON.stringify(payload)`) and transmitted verbatim so the receiver verifies the exact raw bytes:

```json
{
  "id": "12345",
  "type": "email.bounced",
  "createdAt": "2026-12-01T14:00:00.000Z",
  "data": { ... }
}
```

- `id`: `String(send_events.id)` (matches `events[].id` in `GET /v1/emails/:id` and `GET /api/v1/send/logs/:messageId`).
- `type`: `"email." + send_events.type` (exact BRD §31 event names).
- `createdAt`: `send_events.occurred_at.toISOString()` (UTC ISO-8601 timestamp from `send_events.occurred_at`).
- **Explicit Exclusions (Privacy & Security):** NEVER includes `html`, `text`, `attachments`, custom MIME `headers`, `bccAddresses`, `dedupe_key`, `urlHash`, or raw click destination URLs (`tracking.ts` never persists click URLs).

### 4.2 Exact Per-Event `data` Mapping (All 8 `SendEventType` Values)
Based on the verified `SendEvent` (`prisma/schema/send.prisma:167-180`) and `SendMessage` (`128-157`) models:

| `send_events.type` | Webhook `type` | `send_events.recipient` | Exact `data` Fields |
| --- | --- | --- | --- |
| `sent` | `email.sent` | `null` | `{ messageId, from, to, subject, tags, smtpResponse }` |
| `delivered` | `email.delivered` | normalized email | `{ messageId, from, to, subject, tags, recipient, smtpResponse }` |
| `delivery_delayed` | `email.delivery_delayed` | normalized email | `{ messageId, from, to, subject, tags, recipient, smtpResponse }` |
| `bounced` | `email.bounced` | normalized email | `{ messageId, from, to, subject, tags, recipient, bounceType, smtpResponse }` |
| `complained` | `email.complained` | normalized email | `{ messageId, from, to, subject, tags, recipient, smtpResponse }` |
| `opened` | `email.opened` | `null` | `{ messageId, from, to, subject, tags }` |
| `clicked` | `email.clicked` | `null` | `{ messageId, from, to, subject, tags }` *(never includes click URL)* |
| `suppressed` | `email.suppressed` | `null` | `{ messageId, from, to, subject, tags }` |

*Field types:* `messageId: string`, `from: string`, `to: string[]`, `subject: string`, `tags: Record<string, string> | null`, `recipient: string`, `bounceType: "hard" | "soft"`, `smtpResponse: string | null`.

### 4.3 Outbound Headers & Receiver Verification Specification
- **Headers sent on every webhook `POST`:**
  - `Content-Type: application/json; charset=utf-8`
  - `Content-Length: <Buffer.byteLength(rawBody, "utf8")>`
  - `User-Agent: MailReal-Webhooks/1.0`
  - `X-MailReal-Timestamp: <unix_epoch_seconds>` (integer UTC seconds at signing time)
  - `X-MailReal-Signature: t=<unix_epoch_seconds>,v1=<hex_hmac_sha256>`
  - `X-MailReal-Event-Id: <String(send_events.id)>`
  - `X-MailReal-Event-Type: email.<type>`
- **Signature Computation:**
  - `rawBodyBytes = Buffer.from(rawBody, "utf8")`
  - `signedInput = Buffer.concat([Buffer.from(`${timestamp}.`, "utf8"), rawBodyBytes])`
  - `v1 = crypto.createHmac("sha256", endpointPlaintextSecret).update(signedInput).digest("hex")`
- **Receiver-Side Verification Process (to be documented in `AGENT/api/testing/send-webhooks-api.md`):**
  1. Read raw HTTP request body bytes **before** JSON parsing.
  2. Parse `X-MailReal-Timestamp` and `t`, `v1` from `X-MailReal-Signature` (`t=<sec>,v1=<hex>`); verify `t === X-MailReal-Timestamp`.
  3. Reject stale/future timestamps outside replay tolerance (recommended: `|nowSec - Number(t)| <= 300`, i.e. 5 minutes).
  4. Recompute `expected = HMAC_SHA256(secret, `${t}.${rawBody}`)` as lowercase hex.
  5. Compare `Buffer.from(v1, "hex")` and `Buffer.from(expected, "hex")` using constant-time comparison (`crypto.timingSafeEqual`) after verifying equal byte lengths (`32` bytes).

---

## 5. Transactional Outbox Fan-Out & Complete Audit of `send_events` Insertion Paths (`Q5`)

### 5.1 Audited `send_events` Insertion Paths (100% Coverage Verified)
A complete grep of `src/` (`Select-String` across all non-test `.ts` files) verified **exactly 3** `INSERT INTO send_events` sites across the entire backend:

| # | Event Types | Exact Code Location | Transaction & Callers | Outbox Integration Plan |
| --- | --- | --- | --- | --- |
| **1** | `sent`, `suppressed` | `src/modules/send/emails/email.repository.ts:811-863` (`PrismaEmailRepository.finalizeClaimedMessageWithEvent`) | Single `db.$transaction`: updates `send_messages` (`sending -> sent\|suppressed\|failed`), then inserts `send_events` when `affected === 1 && params.event`. Callers in `src/modules/send/send.jobs.ts`: `finalizeSent` (lines `287`, `472`, `506`), pre-submit suppression (`379`), reconciler confirmed-sent (`657`). *(Note: `failed` calls omit `params.event` and insert no `send_events` row.)* | Inside the same `tx`, right after `INSERT INTO send_events` succeeds, run `SELECT LAST_INSERT_ID() AS id` and call `outbox.add(tx, "send.event_created", { tenantId: params.tenantId, eventId: String(eventId), messageId: params.messageId, eventType: params.event.type })`. |
| **2** | `delivered`, `delivery_delayed`, `bounced` (`hard`\|`soft`), `complained` | `src/modules/send/events/event.repository.ts:217-235` (`createResultTxOps(tx).insertEvent`), orchestrated by `DeliveryResultService.applyInTransaction` (`src/modules/send/events/event.service.ts:269-375`) | Single `db.$transaction` inside `withDeadlockRetry`: locks `send_messages`, inserts `send_events` (returning `{ outcome: "inserted", id }` or `"duplicate"`), updates message status, applies suppression, updates `send_usage_daily`. | Add `recordEventCreatedOutbox(payload)` to `ResultTxOps` (implemented via `outbox.add(tx, "send.event_created", ...)`) called inside `applyInTransaction` **only** when `inserted.outcome === "inserted"` (never on `"duplicate"` or dropped results). Deadlock/conflict rollbacks automatically roll back both `send_events` and `outbox_events`. |
| **3** | `opened`, `clicked` | `src/modules/send/events/event.repository.ts:386-412` (`PrismaEventRepository.recordTrackingEvent`), called by `TrackingService.recordOpen` / `recordClick` (`event.service.ts`) | Single `db.$transaction`: acquires `FOR SHARE` on `send_messages (id, created_at)` (preventing race with retention), inserts `send_events` (ignoring `ER_DUP_ENTRY` -> `"duplicate"`). | Extend the `FOR SHARE` select (`line 396`) to `SELECT id, tenant_id AS tenantId`; right after `INSERT INTO send_events` succeeds (never on `"duplicate"` or `"no_message"`), read `SELECT LAST_INSERT_ID() AS id` and call `outbox.add(tx, "send.event_created", { tenantId, eventId: String(eventId), messageId: input.messageId, eventType: input.type })`. |

### 5.2 Outbox Event Contract, Critical Listener & Relationship Between Artifacts
- **Domain Event (`src/core/events/events.ts`):**
  ```ts
  "send.event_created": {
    tenantId: string;
    eventId: string; // String(send_events.id) — IDs/primitives only (passes assertIdsOnlyPayload)
    messageId: string;
    eventType: string; // SendEventType literal (e.g. "bounced")
  };
  ```
- **Worker Critical Subscriber (`src/modules/send/send.events.ts`):**
  - Register `eventBus.subscribeCritical("send.event_created", async (payload) => webhookService.fanOutEvent(payload))` inside `registerSendEventListeners()` (started in `src/apps/worker.ts`).
  - `fanOutEvent({ tenantId, eventId, eventType })`:
    1. Queries `webhook_endpoints` via parameterized `Prisma.sql`: `WHERE tenant_id = ${tenantId} AND enabled = 1 AND JSON_CONTAINS(events, JSON_QUOTE(${`email.${eventType}`}))`.
    2. For each matching endpoint, enqueues onto `QUEUE_NAMES.WEBHOOKS`:
       - **Job Name:** `"deliver-webhook"`
       - **Job Data (IDs only):** `{ endpointId: ep.id, eventId, tenantId, trigger: "event" }`
       - **Deterministic BullMQ-safe `jobId` (no colons):** `webhook-${ep.id}-${eventId}`
       - **Options:** `{ attempts: 5, backoff: { type: "exponential", delay: 30_000 }, removeOnComplete: { count: 1000 }, removeOnFail: { count: 5000 } }`
- **Failure Recovery & Artifact Relationship:**
  - `send_events` (source of truth) + `outbox_events` (`send.event_created`) commit **atomically** in MySQL.
  - If Redis is temporarily unavailable when the outbox relay invokes the critical listener, `fanOutEvent` throws → `outbox_events.published_at` remains `NULL` → the outbox relay retries automatically.
  - If `fanOutEvent` succeeded for endpoint 1 and failed on endpoint 2, the outbox retry re-runs `fanOutEvent`; endpoint 1's deterministic `jobId = webhook-${ep1}-${eventId}` is deduplicated by BullMQ (no duplicate delivery), while endpoint 2 is enqueued cleanly.
  - Each BullMQ execution creates **one** `webhook_deliveries` row per actual HTTP attempt (linked via FK `endpoint_id` and `event_id ON DELETE CASCADE`), with outbound HTTP strictly outside DB transactions.

---

## 6. Endpoint Limit Enforcement Under Concurrency (`Q6`)

- **Invariant:** A tenant may have at most **`10`** rows in `webhook_endpoints`.
- **Concurrency-Safe Enforcement inside `WebhookService.createWebhook`:**
  1. Perform Zod validation and `validateAndResolveWebhookUrl()` (DNS + SSRF check) **outside** any DB transaction so network DNS latency never holds an InnoDB lock.
  2. Open a single `db.$transaction`:
     - **Lock parent tenant row first:** `SELECT id FROM tenants WHERE id = ${tenantId} FOR UPDATE` (serializes all concurrent `POST /webhooks` for the same tenant; zero lock contention across distinct tenants; respects existing lock hierarchy with no nested cross-module locks).
     - **Count under lock:** `SELECT COUNT(*) AS cnt FROM webhook_endpoints WHERE tenant_id = ${tenantId}`.
     - If `cnt >= 10`: throw `AppError("WEBHOOK_LIMIT_REACHED", 422, { limit: 10 })` (rolls back immediately).
     - **Insert endpoint** (`secret_enc = encrypt(secret)`), and **record `audit_log`** (`send.webhook.create`, excluding secret material) in the same transaction.
  3. Commit and return `201` with the one-time plaintext `secret`.

---

## 7. Retry Schedule, Timeout & Disabled/Deleted Cancellation Behavior (`Q6`, `Q8`)

### 7.1 Five-Total-Attempt Retry Schedule & `10s` Timeout
- **Total Attempts:** **`5`** (`jobAttemptIndex = job.attemptsMade + 1`, ranging `1..5`; `1` initial attempt + `4` automatic retries — NOT 5 retries after the initial attempt).
- **Per-Attempt HTTP Timeout:** **`10_000 ms` (10 seconds)** via `AbortController` + `setTimeout(..., 10_000)` wired to `node:https.request({ signal })` and `req.destroy()`.
- **Bounded Response Read:** Drain/discard response body capped at `4 KiB` (immediately destroy socket if exceeded) so a malicious/slow receiver cannot exhaust worker memory.
- **Exact Exponential Backoff Schedule (`baseDelayMs = 30_000`):**
  - BullMQ formula after failure of attempt $k \in \{1, 2, 3, 4\}$: $\text{delay}(k) = 30{,}000 \times 2^{k - 1}$ ms.

| Job Attempt ($k$) | Result | `webhook_deliveries.status_code` | `delivered_at` | `next_retry_at` | `cancelled_at` | BullMQ Action |
| --- | --- | --- | --- | --- | --- | --- |
| Any ($1..5$) | HTTP `200..299` | `200..299` | `UTC now` | `NULL` | `NULL` | Return cleanly (complete) |
| $k = 1$ | Non-`2xx` / `3xx` / timeout / net error | HTTP status or `NULL` | `NULL` | `now + 30s` | `NULL` | Throw retryable error |
| $k = 2$ | Non-`2xx` / `3xx` / timeout / net error | HTTP status or `NULL` | `NULL` | `now + 60s` | `NULL` | Throw retryable error |
| $k = 3$ | Non-`2xx` / `3xx` / timeout / net error | HTTP status or `NULL` | `NULL` | `now + 120s` | `NULL` | Throw retryable error |
| $k = 4$ | Non-`2xx` / `3xx` / timeout / net error | HTTP status or `NULL` | `NULL` | `now + 240s` | `NULL` | Throw retryable error |
| $k = 5$ (final) | Non-`2xx` / `3xx` / timeout / net error | HTTP status or `NULL` | `NULL` | `NULL` | `NULL` | Throw terminal error (failed) |
| Any ($1..5$) | Delivery-time SSRF refusal | `NULL` | `NULL` | `NULL` | `NULL` | Throw `UnrecoverableError` (no retry) |

*(Manual resend runs a new job with `attempts: 5`, `backoff: { type: "exponential", delay: 30_000 }`, while its DB `attempt` column continues sequentially from `MAX(attempt) + 1`.)*

### 7.2 Concurrent Sequential `attempt` Allocation (`Q8` Part 2)
- **Schema Guard:** `UNIQUE INDEX webhook_deliveries_endpoint_event_attempt_uq (endpoint_id, event_id, attempt)`.
- **Atomic Post-POST Recording Transaction:**
  1. Outbound HTTPS `POST` completes **outside** any transaction.
  2. Open a short (<5ms) recording `db.$transaction`:
     - Lock parent endpoint row: `SELECT id, enabled FROM webhook_endpoints WHERE id = ${endpointId} FOR UPDATE`.
     - If row no longer exists (endpoint deleted during POST): commit no-op and return cleanly.
     - Query `SELECT COALESCE(MAX(attempt), 0) AS maxAttempt FROM webhook_deliveries WHERE endpoint_id = ${endpointId} AND event_id = ${eventId}`.
     - Allocate `attempt = maxAttempt + 1`.
     - Compute `deliveredAt`, `nextRetryAt`, `cancelledAt` using the locked `endpoint.enabled` flag.
     - `INSERT INTO webhook_deliveries (...)` (catching MySQL FK `1452` if `send_events` was purged by retention concurrently → exit cleanly).
- **Concurrency Guarantee:** Two simultaneous manual resends execute their HTTP calls lock-free, then serialize briefly on `webhook_endpoints FOR UPDATE`, receiving strictly sequential `attempt = 6` and `attempt = 7` with zero collisions and zero wasted attempt numbers.

### 7.3 Disabled or Deleted Endpoint During Pending Retries (`Q8` Part 3)
1. **When Developer Disables Endpoint (`PATCH /webhooks/:id { enabled: false }`):**
   - Inside the same DB transaction as `UPDATE webhook_endpoints SET enabled = 0`:
     - Update any pending retry rows for that endpoint:
       `UPDATE webhook_deliveries SET next_retry_at = NULL, cancelled_at = UTC_TIMESTAMP(3) WHERE endpoint_id = ${id} AND delivered_at IS NULL AND next_retry_at IS NOT NULL`
     - Notice: **zero** new `webhook_deliveries` rows inserted, **zero** attempt numbers consumed!
   - Post-commit best-effort queue hygiene: scan/remove waiting/delayed BullMQ jobs on `QUEUE_NAMES.WEBHOOKS` matching `data.endpointId === id` (never fails the HTTP `PATCH` if Redis scan skips an active job, because the worker check below is authoritative).
2. **When Developer Deletes Endpoint (`DELETE /webhooks/:id`):**
   - `DELETE FROM webhook_endpoints WHERE id = ${id} AND tenant_id = ${tenantId}` cascades `ON DELETE CASCADE` to all `webhook_deliveries` rows.
   - Post-commit best-effort removal of waiting/delayed BullMQ jobs for `endpointId`.
3. **Worker Pre-POST State Check (`processWebhookDeliveryJob`):**
   - Before DNS resolution or HTTP POST, load the endpoint (`id, tenantId, url, secretEnc, enabled`).
   - If endpoint does **not exist** OR **`enabled === false`**:
     - If disabled, ensure any lingering `next_retry_at IS NOT NULL` rows for `(endpointId, eventId)` are marked `next_retry_at = NULL, cancelled_at = COALESCE(cancelled_at, UTC_TIMESTAMP(3))`.
     - Log `webhook_delivery_cancelled_endpoint_inactive`.
     - **Return cleanly (do NOT throw)** → BullMQ acknowledges and stops the job immediately; **no** retry scheduled, **no** HTTP call made, **no** new `webhook_deliveries` row inserted, **no** attempt number consumed.
4. **Race Where Endpoint Is Disabled or Deleted *During* an In-Flight HTTP POST:**
   - The HTTP attempt *was* transmitted over the wire.
   - Inside the post-POST recording transaction (`SELECT id, enabled FROM webhook_endpoints WHERE id = ? FOR UPDATE`):
     - **Deleted during POST:** `SELECT` returns empty → return cleanly (no retry, no error).
     - **Disabled during POST:**
       - If the in-flight POST returned `2xx`: record the actual delivered attempt (`status_code = 2xx`, `delivered_at = now`, `next_retry_at = NULL`, `cancelled_at = NULL`) and return cleanly.
       - If the in-flight POST failed (non-`2xx` / timeout / network error): record the actual attempt with its real `status_code`, `delivered_at = NULL`, **`next_retry_at = NULL`**, and **`cancelled_at = now`** (when further retries would otherwise have been planned, i.e., `jobAttemptIndex < 5`), then **return cleanly without throwing** so BullMQ does NOT schedule any further retries!
5. **Consistent Delivery Status Representation in API (`WebhookDeliveryDto`):**
   Every delivery row returned by `GET /api/v1/send/webhooks/:id/deliveries` exposes an explicit derived `status` field alongside `attempt`, `statusCode`, `deliveredAt`, `nextRetryAt`, `cancelledAt`, `createdAt`:
   - `deliveredAt !== null` → `status: "delivered"`
   - `cancelledAt !== null` → `status: "cancelled"` *(intentionally stopped because endpoint was disabled — never mislabeled as a terminal failed HTTP delivery)*
   - `nextRetryAt !== null` → `status: "retrying"`
   - otherwise (`deliveredAt === null && nextRetryAt === null && cancelledAt === null`) → `status: "failed"` *(exhausted all 5 attempts or blocked by SSRF)*

---

## 8. Complete SSRF, DNS Validation, IP Pinning, TLS & No-Redirect Design (`Q4`)

1. **Shared Core Guard (`src/core/security/network-guard.ts`):**
   - Extract `isPublicIp(ip)`, `normalizeHost(input)`, `HostResolver`, `systemHostResolver`, and the complete RFC 6890 IPv4 + IPv6 `BlockList` from `src/integrations/imap/network-guard.ts` (zero behavior change for IMAP; IMAP re-exports/imports from core).
   - Blocked IPv4 CIDRs: `0.0.0.0/8`, `10.0.0.0/8`, `100.64.0.0/10`, `127.0.0.0/8`, `169.254.0.0/16`, `172.16.0.0/12`, `192.0.0.0/24`, `192.0.2.0/24`, `192.31.196.0/24`, `192.52.193.0/24`, `192.88.99.0/24`, `192.168.0.0/16`, `192.175.48.0/24`, `198.18.0.0/15`, `198.51.100.0/24`, `203.0.113.0/24`, `224.0.0.0/4`, `240.0.0.0/4`.
   - Allowed IPv6: strictly Global Unicast `2000::/3` minus `2001::/23`, `2001:db8::/32`, `2002::/16`, `3fff::/20` (and rejecting zone IDs `%`), automatically blocking `::`, `::1`, `::ffff:0:0/96`, `64:ff9b::/96`, `fc00::/7`, `fe80::/10`, `ff00::/8`.
2. **Webhook URL Validation (`validateAndResolveWebhookUrl` in `src/modules/send/webhooks/webhook.ssrf.ts`):**
   - Parse with `new URL(rawUrl)`; reject malformed URLs (`invalid_url`).
   - Require `parsed.protocol === "https:"` (reject `http:`, `file:`, etc. → `scheme_not_https`).
   - Require `parsed.username === "" && parsed.password === ""` (`credentials_not_allowed`).
   - Require port **`443` only**: `parsed.port === "" || parsed.port === "443"` (`port_not_allowed`).
   - Normalize hostname via `normalizeHost(parsed.hostname)` (rejects `"localhost"`, single-label hosts, trailing-dot tricks, numeric-TLD octal/hex IP obfuscations like `0x7f.1` → `invalid_host`).
   - If hostname is an IP literal: verify `isPublicIp(host)` (`private_address`).
   - Otherwise resolve via `resolver(host)` (`dns.promises.lookup(host, { all: true, verbatim: true })`):
     - Empty or DNS failure → `unresolvable`.
     - Verify **every** resolved IP satisfies `isPublicIp(addr)` — a single private address refuses the host (`private_address`).
     - Select validated `{ address, family }` (`family: 4 | 6`).
   - Throw `AppError("WEBHOOK_URL_NOT_ALLOWED", 422, { reason })` on API create/update; throw `WebhookSsrfError(reason)` at delivery time (recorded as `status_code = NULL, next_retry_at = NULL`, converted to BullMQ `UnrecoverableError`).
3. **Delivery-Time IP Pinning, TLS SNI, `Host` Header & No Redirects (`sendPinnedWebhookRequest`):**
   - Re-run `validateAndResolveWebhookUrl(endpoint.url, resolver)` **immediately before every delivery attempt**.
   - Use **`node:https.request`** directly (NEVER `fetch`, and NEVER pass an unsupported `redirect: "manual"` option):
     - `protocol: "https:"`, `hostname: target.host`, `port: 443`, `path: target.pathAndQuery`, `method: "POST"`.
     - **IP Pinning (`lookup` option):** Custom `lookup(_hostname, opts, cb)` callback immediately returning the pre-validated `target.address` and `target.family` (handling both `{ all: true }` and single-address signatures cleanly in Node 20/22/24!) so the OS never performs a second DNS lookup (completely eliminating DNS-rebinding TOCTOU).
     - **TLS SNI & Certificate Verification:** `servername: isIP(target.host) ? undefined : target.host` and `rejectUnauthorized: true` (standard CA verification against `target.host`).
     - **`Host` Header:** Explicitly set `Host: target.host`.
     - **No Redirects:** `node:https.request` natively returns raw `301`/`302`/`303`/`307`/`308` responses without following `Location`; any status outside `200..299` (including `3xx`) is treated as a failed delivery attempt and triggers retry.
     - **Timeout:** Wire `AbortController` (`10_000 ms`) to `signal` + `req.destroy()` on abort.
   - **Testability (Zero Production Bypass):** `processWebhookDeliveryJob` accepts an injectable `WebhookHttpTransport` and `HostResolver` via its `deps` parameter (exact same pattern as `SendJobsDeps` in `send.jobs.ts`), allowing Jest tests to exercise a real ephemeral local `http.createServer` on `127.0.0.1` for end-to-end HMAC/500/retry/resend verification while keeping default SSRF validation 100% locked down with no env-var bypass.

---

## 9. Authorization & Tenant-Isolation Matrix (`Q7`, `Q8`, `Q9`)

| Surface | Method & Mounted Path | Auth Middleware | Status Gate (BRD §25) | Role / Scope Gate | Validation (`.strict()`) | Tenant Isolation & Cross-Tenant Behavior |
| --- | --- | --- | --- | --- | --- | --- |
| **Dashboard** | `GET /api/v1/send/webhooks` | `requireAuth` | `requireStatus("read-only")` | `requireRole("owner", "developer")` | Query `{ limit?: 1..100, cursor? }` | `WHERE tenant_id = ctx.actor.tenantId` |
| **Dashboard** | `POST /api/v1/send/webhooks` | `requireAuth` | `requireStatus("full")` | `requireRole("owner", "developer")` | Body `{ url, events[1..8], enabled? }` | Creates under `ctx.actor.tenantId`; locks `tenants` row (`FOR UPDATE`) for 10-cap; audits `send.webhook.create` |
| **Dashboard** | `GET /api/v1/send/webhooks/:id` | `requireAuth` | `requireStatus("read-only")` | `requireRole("owner", "developer")` | Params `{ id: uuid }` | `WHERE id = :id AND tenant_id = :tenantId` → `404 WEBHOOK_ENDPOINT_NOT_FOUND` |
| **Dashboard** | `PATCH /api/v1/send/webhooks/:id` | `requireAuth` | `requireStatus("full")` | `requireRole("owner", "developer")` | Params `{ id }`, Body `{ url?, events?, enabled? }` (min 1) | `WHERE id = :id AND tenant_id = :tenantId` → `404`; audits `send.webhook.update` |
| **Dashboard** | `DELETE /api/v1/send/webhooks/:id` | `requireAuth` | `requireStatus("full")` | `requireRole("owner", "developer")` | Params `{ id: uuid }` | `WHERE id = :id AND tenant_id = :tenantId` → `404`; audits `send.webhook.delete` |
| **Dashboard** | `GET /api/v1/send/webhooks/:id/deliveries` | `requireAuth` | `requireStatus("read-only")` | `requireRole("owner", "developer")` | Params `{ id }`, Query `{ limit?: 1..100, cursor? }` | Verifies endpoint `tenant_id = :tenantId` first → `404`; reads `webhook_deliveries` + `send_events.type` for that endpoint only |
| **Dashboard** | `POST /api/v1/send/webhooks/:id/deliveries/:deliveryId/resend` | `requireAuth` | `requireStatus("full")` | `requireRole("owner", "developer")` | Params `{ id: uuid, deliveryId: positiveBigIntStr }` | Verifies endpoint `tenant_id = :tenantId` (`404`), `enabled === true` (`409 WEBHOOK_ENDPOINT_DISABLED`), and delivery `endpoint_id = :id` (`404`); audits `send.webhook.resend`; returns `202` |
| **Public API** | `GET /v1/webhooks` | `apiKeyAuth`, `apiKeyRateLimiter` | `requireStatus("read-only")` | `requireScope("full")` | Query `{ limit?: 1..100, cursor? }` | `WHERE tenant_id = ctx.actor.tenantId` |
| **Public API** | `POST /v1/webhooks` | `apiKeyAuth`, `apiKeyRateLimiter` | `requireStatus("full")` | `requireScope("full")` | Body `{ url, events[1..8], enabled? }` | Same service + 10-cap + audit (`actorApiKeyId`) |
| **Public API** | `GET /v1/webhooks/:id` | `apiKeyAuth`, `apiKeyRateLimiter` | `requireStatus("read-only")` | `requireScope("full")` | Params `{ id: uuid }` | `404 WEBHOOK_ENDPOINT_NOT_FOUND` across tenants |
| **Public API** | `PATCH /v1/webhooks/:id` | `apiKeyAuth`, `apiKeyRateLimiter` | `requireStatus("full")` | `requireScope("full")` | Params `{ id }`, Body `{ url?, events?, enabled? }` | `404` across tenants; audits `send.webhook.update` |
| **Public API** | `DELETE /v1/webhooks/:id` | `apiKeyAuth`, `apiKeyRateLimiter` | `requireStatus("full")` | `requireScope("full")` | Params `{ id: uuid }` | `404` across tenants; audits `send.webhook.delete` |
| **Public API** | `*/deliveries*` / `*/resend` | **NOT MOUNTED** | — | — | — | Not exposed on `/v1/webhooks` (`404`, per `Q7`) |

- **Worker Defense-in-Depth:** `processWebhookDeliveryJob` verifies `send_messages.tenant_id === webhook_endpoints.tenant_id` before signing/sending.
- **No Secret Rotation Endpoint (`Q9`):** Explicitly omitted.

---

## 10. Database & Prisma Schema Changes (Prepared Only in Stage 2)

### 10.1 Prisma Schema Additions (`prisma/schema/send.prisma` & `identity.prisma`)
- `Tenant` (`prisma/schema/identity.prisma`): add `webhookEndpoints WebhookEndpoint[]`.
- `SendEvent` (`prisma/schema/send.prisma`): add `webhookDeliveries WebhookDelivery[]`.
- `WebhookEndpoint` (`@@map("webhook_endpoints")`):
  - `id String @id @default(uuid()) @db.Char(36)`
  - `tenantId String @map("tenant_id") @db.Char(36)` (FK → `tenants(id) ON DELETE CASCADE`)
  - `url String @db.Text`
  - `secretEnc String @map("secret_enc") @db.Text`
  - `events Json`
  - `enabled Boolean @default(true)`
  - `createdAt DateTime @default(now()) @map("created_at") @db.DateTime(3)` (`Q3`)
  - `updatedAt DateTime @updatedAt @map("updated_at") @db.DateTime(3)` (`Q3`)
  - Indexes: `@@index([tenantId, enabled], map: "webhook_endpoints_tenant_id_enabled_idx")`, `@@index([tenantId, createdAt, id], map: "webhook_endpoints_tenant_id_created_at_id_idx")`.
- `WebhookDelivery` (`@@map("webhook_deliveries")`, added to `PLATFORM_GLOBAL_MODELS` in `src/core/db/tenant-scope.ts`):
  - `id BigInt @id @default(autoincrement())`
  - `endpointId String @map("endpoint_id") @db.Char(36)` (FK → `webhook_endpoints(id) ON DELETE CASCADE`)
  - `eventId BigInt @map("event_id")` (FK → `send_events(id) ON DELETE CASCADE`)
  - `attempt Int`
  - `statusCode Int? @map("status_code")`
  - `nextRetryAt DateTime? @map("next_retry_at") @db.DateTime(3)`
  - `deliveredAt DateTime? @map("delivered_at") @db.DateTime(3)`
  - `cancelledAt DateTime? @map("cancelled_at") @db.DateTime(3)` *(persists intentional retry halt on endpoint disable per `Q8` Part 3)*
  - `createdAt DateTime @default(now()) @map("created_at") @db.DateTime(3)` (`Q3`)
  - Indexes:
    - `@@unique([endpointId, eventId, attempt], map: "webhook_deliveries_endpoint_event_attempt_uq")` *(enforces gap-free/race-free sequential attempt numbering per `Q8` Part 2)*
    - `@@index([endpointId, id], map: "webhook_deliveries_endpoint_id_id_idx")` *(cursor pagination)*
    - `@@index([endpointId, deliveredAt, nextRetryAt], map: "webhook_deliveries_endpoint_pending_retry_idx")` *(fast pending-retry cancellation on disable)*
    - `@@index([eventId], map: "webhook_deliveries_event_id_idx")` *(FK cascade from `send_events`)*
- **MySQL `8.0.16+` `CHECK` Constraints (in migration SQL + `prisma/README.md`):**
  - `webhook_endpoints_url_https_chk`: `CHECK (LOWER(LEFT(url, 8)) = 'https://')`
  - `webhook_endpoints_events_nonempty_chk`: `CHECK (JSON_TYPE(events) = 'ARRAY' AND JSON_LENGTH(events) > 0)`
  - `webhook_deliveries_attempt_chk`: `CHECK (attempt >= 1)`
  - `webhook_deliveries_status_code_chk`: `CHECK (status_code IS NULL OR (status_code >= 100 AND status_code <= 599))`
  - `webhook_deliveries_delivered_xor_cancelled_chk`: `CHECK (NOT (delivered_at IS NOT NULL AND cancelled_at IS NOT NULL))`

---

## 11. Files to Create or Modify & Module Boundaries

- **Shared Security & Core:**
  - Create `src/core/security/network-guard.ts` (+ `network-guard.test.ts`); refactor `src/integrations/imap/network-guard.ts` to delegate to it (zero IMAP behavior change).
  - Update `src/core/db/tenant-scope.ts` (`"WebhookDelivery"` in `PLATFORM_GLOBAL_MODELS`).
  - Update `src/core/logger/logger.ts` (+ `logger.redaction.test.ts`): add `*.secret`, `secretEnc`, `*.secretEnc`, `secret_enc`, `*.secret_enc`, `signingSecret`, `*.signingSecret`, `'req.headers["x-mailreal-signature"]'`.
  - Update `src/core/errors/error-codes.ts`, `messages.en.ts`, `messages.ar.ts`: add `WEBHOOK_URL_NOT_ALLOWED` (`422`), `WEBHOOK_ENDPOINT_NOT_FOUND` (`404`), `WEBHOOK_DELIVERY_NOT_FOUND` (`404`), `WEBHOOK_ENDPOINT_DISABLED` (`409`), `WEBHOOK_LIMIT_REACHED` (`422`).
  - Update `src/core/queue/queues.ts`: configure `webhooks` queue (`attempts: 5`, `backoff: { type: "exponential", delay: 30_000 }`).
  - Update `src/core/events/events.ts`: register `"send.event_created"`.
- **Webhooks Submodule (`src/modules/send/webhooks/`):**
  - Populate `webhook.schemas.ts`, `webhook.ssrf.ts` (new), `webhook.repository.ts`, `webhook.service.ts`, `webhook.controller.ts`, `webhook.routes.ts`, `webhook.service.test.ts`, and create `webhook.routes.test.ts`.
- **Send Outbox, Fan-Out, Routers & Worker:**
  - Update `src/modules/send/emails/email.repository.ts`, `src/modules/send/events/event.repository.ts`, and `src/modules/send/events/event.service.ts` to emit transactional `send.event_created` outbox rows on all 3 `send_events` insertion paths.
  - Update `src/modules/send/send.events.ts` (critical listener on `send.event_created` → `webhookService.fanOutEvent`).
  - Update `src/modules/send/send.jobs.ts` (`processWebhookDeliveryJob` + `WEBHOOK_DELIVERY_JOB_NAME`).
  - Update `src/modules/send/send.router.ts`, `public-api.router.ts`, `index.ts`.
  - Update `src/apps/worker.ts`: add `else if (queueName === QUEUE_NAMES.WEBHOOKS) { await processWebhookDeliveryJob(job); }`.
- **Schema, Migration & Tests:**
  - Update `prisma/schema/send.prisma`, `prisma/schema/identity.prisma`, `prisma/README.md`, prepare migration SQL (NOT applied in Stage 2).
  - Author `tests/integration/send/webhooks.integration.test.ts` (executed only in separate Pre-PR Gate).
- **Circular Dependency Guarantee:** `npm run check:circular` remains `0` cycles (`webhooks/*` imports only `src/core/*` and `auditService`; `send.jobs.ts` imports `webhooks/*` one-way; both IMAP and Webhooks depend downward on `src/core/security/network-guard.ts`).

---

## 12. Automated Testing Strategy

### 12.1 Offline Unit & Route Tests (Stage 2)
1. **`src/core/security/network-guard.test.ts` & existing `imap/network-guard.test.ts`:** RFC 6890 IPv4/IPv6 blocking (`127.0.0.1`, `10.0.0.1`, `169.254.169.254`, `172.16.0.1`, `192.168.1.1`, `::1`, `fc00::1`, `fe80::1`, `::ffff:127.0.0.1`), mixed public+private DNS answer rejection, port `443`-only enforcement, credentials rejection, `http://` rejection.
2. **`src/modules/send/webhooks/webhook.service.test.ts` (with real ephemeral local HTTP server inside Jest + DI transport/resolver):**
   - Delivered event → one signed POST; receiver verifies `X-MailReal-Timestamp` + `X-MailReal-Signature` (`t=...,v1=...`) over `${timestamp}.${rawBody}` using `secret`; envelope matches exact event-type mapping with zero bodies/attachments/click URLs.
   - `500` receiver → retried automatically (`30s, 60s, 120s, 240s`), 1 `webhook_deliveries` row per attempt, `next_retry_at` populated on attempts 1–4 and `NULL` on 5th final attempt.
   - `302` redirect receiver → NOT followed, treated as non-`2xx` failure and retried.
   - `10s` timeout → aborted cleanly, recorded with `status_code = null`.
   - Same event fanned out twice → 1 BullMQ job (`webhook-${endpointId}-${eventId}`); duplicate `send_events` insert writes 0 outbox rows.
   - `http://`, `:8443`, `https://localhost/...`, `https://10.0.0.1/...`, `https://169.254.169.254/...`, and hostname resolving to `10.0.0.1` refused at create/update AND delivery-time DNS rebinding refused with `UnrecoverableError`.
   - Unsubscribed event type → zero jobs/calls.
   - Resend → new job + sequential `attempt = prevMax + 1` (including concurrent resend test proving `attempt = 6` and `attempt = 7` with no duplicates); resend on disabled endpoint → `409 WEBHOOK_ENDPOINT_DISABLED`.
   - Endpoint disabled/deleted mid-retry → pending retries halted cleanly (`status: "cancelled"`, `nextRetryAt: null`, zero extra attempts consumed, no error thrown by worker); post-POST disable race records the in-flight attempt with `cancelledAt` and halts further retries.
   - Concurrent endpoint creation at 10-endpoint cap → 10 succeed, 11th receives `422 WEBHOOK_LIMIT_REACHED`.
   - Secret redaction → Pino log capture confirms `whsec_...` and `secretEnc` NEVER appear in logs or audit records.
   - Tenant isolation → Tenant B gets `404` on Tenant A's endpoints, deliveries, and resend.
3. **`src/modules/send/webhooks/webhook.routes.test.ts`:** Dashboard RBAC (`owner`/`developer` vs `admin`/`member` `403`), Public `/v1/webhooks` (`full` key vs `send_only` `403` vs JWT `401`, and `404` on `/v1/webhooks/:id/deliveries` & `resend`), `read-only` GET vs `full` write status checks, `.strict()` validation, bilingual `ar`/`en` errors.
4. **Regression tests:** `logger.redaction.test.ts`, `email.repository.test.ts`, `event.service.test.ts`, `send.jobs.test.ts`.

### 12.2 Real MySQL Integration Tests (Authored in Stage 2; Executed ONLY in Separate Pre-PR Gate)
- `tests/integration/send/webhooks.integration.test.ts`: verifies MySQL `8.0.16+` `CHECK` constraints, `JSON_CONTAINS` fan-out query, `UNIQUE (endpoint_id, event_id, attempt)`, `tenants FOR UPDATE` 10-endpoint cap under concurrency, and `ON DELETE CASCADE` when `send_events` (retention) or `webhook_endpoints` rows are deleted.

---

## 13. Documentation Deliverables (Stage 2)

1. `AGENT/api/testing/send-webhooks-api.md` (complete Dashboard + Public CRUD API reference, exact 8 event payload schemas, HMAC verification guide with Node.js/PHP examples, retry & cancellation semantics, localized error envelopes — FR-API-15).
2. `AGENT/api/testing/api-inventory.md` update.
3. `AGENT/project-context/` updates (`API_ARCHITECTURE.md`, `DATABASE_ARCHITECTURE.md`, `BACKGROUND_JOBS_AND_EVENTS.md`, `AUTHENTICATION_AND_SECURITY.md`, `MODULE_CATALOG.md`, `KNOWN_LIMITATIONS_AND_RISKS.md`).
4. `AGENT/PR/customer-webhooks.md` and `AGENT/features/customer-webhooks/IMPLEMENTATION_REPORT.md`.

---

## 14. Remaining Ambiguities, Risks, Dependencies & Implementation Order

### 14.1 Remaining Unresolved Item & Notes
1. **`Q1` — Git Base Branch (STILL PENDING — Blocker for Starting Stage 2):**
   - Local branch `feat/send-events` (`HEAD 6f89d2b`, identical to `origin/main`) holds uncommitted Send Events implementation whose Pre-PR Verification Gate is **IN PROGRESS — NOT PASSED** and Stage 3 has **NOT** run.
   - Customer Webhooks depends directly on `send_events` (`recipient`, `dedupe_key`), `event.repository.ts`, and `event.service.ts`.
   - **Action needed:** Confirm when/how Send Events will be committed (and whether its Pre-PR Gate will run first) and explicitly specify the exact base branch/commit SHA for `feat/customer-webhooks`.
2. **Additive Schema Detail Note (`cancelled_at` & `UNIQUE`):** To strictly satisfy confirmed `Q8` Parts 2 & 3 (sequential `attempt` allocation under concurrent resends + persisting `"cancelled"` retry-halt state even if an endpoint is later re-enabled without consuming an extra attempt number), Rev. 2 adds `cancelled_at DATETIME(3) NULL` and `UNIQUE (endpoint_id, event_id, attempt)` on `webhook_deliveries`. Please confirm you are happy with both additions when granting Stage 1 approval.
3. **Operational Risk — Real Delivery Latency & Memurai/Redis Compatibility:** As noted in `send-events/IMPLEMENTATION_REPORT.md`, local Redis runs Memurai `8.2.1` (BullMQ compatibility unverified on local Memurai vs. standalone Redis `8.2.11`). Pre-PR Gate for Customer Webhooks must target an explicitly approved MySQL `8.0.16+` + Redis environment.

### 14.2 Sequenced Stage 2 Implementation Order (ONLY After `Q1` Resolved & Explicit Stage 1 Approval)
1. **S1:** Shared `src/core/security/network-guard.ts` + IMAP refactor + Prisma schema (`send.prisma`, `identity.prisma`, `prisma/README.md`, `tenant-scope.ts`) + prepared migration SQL + localized error codes + Pino redaction paths.
2. **S2:** `webhook.schemas.ts`, `webhook.ssrf.ts` (`node:https.request` IP pinning, port `443` only, HMAC signer), `webhook.repository.ts`.
3. **S3:** `webhook.service.ts` (10-endpoint `FOR UPDATE` cap, audit logs, resend, disable retry cancellation, fan-out), `webhook.controller.ts`, `webhook.routes.ts`, router/index wiring.
4. **S4:** Transactional `send.event_created` outbox emission across all 3 `send_events` insertion paths (`email.repository.ts`, `event.repository.ts`, `event.service.ts`) + `send.events.ts` critical listener + `send.jobs.ts` `processWebhookDeliveryJob` + `queues.ts` (`30s` backoff, `5` attempts) + `worker.ts` `QUEUE_NAMES.WEBHOOKS` branch.
5. **S5:** Unit/route/local-HTTP-server tests (`network-guard.test.ts`, `webhook.service.test.ts`, `webhook.routes.test.ts`, redaction & outbox regressions) + prepared `tests/integration/send/webhooks.integration.test.ts` + offline checks (`prisma validate`, `check:circular`, `lint`, `typecheck`, `build`, Jest).
6. **S6:** API docs, `project-context` docs, PR doc, `IMPLEMENTATION_REPORT.md`, and hard stop before Pre-PR Verification Gate / Stage 3.

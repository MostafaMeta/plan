# Implementation Plan — Customer Webhooks (`customer-webhooks`) — Revision 3

**Status:** **Stage 1 — Revision 3 Under Review (`Q1` Base Branch STILL PENDING; New Rev. 3 Technical Proposals `R3-P1`–`R3-P4` Pending Review — NO implementation, branch creation/switching, source edits, Prisma edits, migrations, Prisma generation, seeds, DB operations, commit, or push authorized yet)**

**Revision History:**
- **Rev. 1 (2026-11-30):** Initial Stage 1 discovery across BRD v1.8, Schema Lessons, Architecture, Desktop Screen `9.8 Webhooks`, and codebase; surfaced `Q1`–`Q9`.
- **Rev. 2 (2026-12-01a):** Incorporated confirmed decisions `Q2`–`Q9`; verified `feat/send-events` uncommitted state (`6f89d2b`) keeping `Q1` pending; audited all 3 `send_events` insertion paths; refined `node:https.request` SSRF/IP-pinning, 10-endpoint cap locking, sequential attempt allocation, and disabled/deleted cancellation behavior.
- **Rev. 3 (2026-12-01b):** Recorded confirmed approvals for `cancelled_at` + `UNIQUE (endpoint_id, event_id, attempt)` schema additions, payload retention with explicit privacy/data-exposure risk documentation, and `ON DELETE CASCADE` delivery history removal on endpoint deletion; added durable MySQL outbox fan-out idempotency (`webhook_event_dispatches`), independent manual resend BullMQ Job IDs, resend request idempotency, and complete resend eligibility/state transition rules (`R3-P1`–`R3-P4` clearly marked as technical proposals awaiting review). Kept `Q1` explicitly **PENDING**.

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
5. **Event Payload & HMAC Signature (`Q2` + Rev. 3 Confirmation):** Structured event envelope (`id`, `type`, `createdAt`, `data` with safe event-specific metadata — retaining `to`, `subject`, `tags`, `smtpResponse` per decision, with privacy risks documented in §4.4; zero HTML/text bodies, attachments, `bcc`, or raw click destination URLs) signed over `${timestamp}.${rawBody}` with `X-MailReal-Timestamp` and `X-MailReal-Signature: t=<unix_sec>,v1=<hex_hmac_sha256>`.
6. **Transactional Outbox Fan-Out & Durable Idempotency (`Q5` + Rev. 3 §5):** Every `send_events` insertion writes `outbox_events` (`send.event_created`) in the **same DB transaction**; a critical worker listener performs durable DB-backed idempotent fan-out (`webhook_event_dispatches`, `R3-P1`) so reprocessed outbox events never duplicate deliveries even after BullMQ job eviction; outbound HTTP strictly outside transactions.
7. **Timeout, Retries, Backoff & Endpoint Cap (`Q6`):** `10s` HTTP timeout per attempt; `5` total attempts (1 initial + 4 retries at `30s, 60s, 120s, 240s`); max `10` endpoints per tenant enforced concurrency-safely via `tenants FOR UPDATE`.
8. **Manual Resend, Sequential Attempts & Disabled/Deleted Cancellation (`Q8` + Rev. 3 §7):** Reject manual resend on disabled endpoints (`409 WEBHOOK_ENDPOINT_DISABLED`); independent BullMQ Job IDs for resends; resend request idempotency & eligibility rules (`R3-P2`–`R3-P4`); concurrent-safe sequential `attempt` allocation (`UNIQUE (endpoint_id, event_id, attempt)` + `webhook_endpoints FOR UPDATE`); stop pending retries cleanly on disable/delete without consuming an attempt or mislabeling as an HTTP failure.
9. **Schema, Cascade & Tenant Isolation (`Q3` + Rev. 3 Confirmations):** Add `webhook_endpoints` (`created_at`, `updated_at`), `webhook_deliveries` (`created_at`, `cancelled_at`, `UNIQUE (endpoint_id, event_id, attempt)`), and proposed `webhook_event_dispatches` (`R3-P1`); `ON DELETE CASCADE` from `send_events` and `webhook_endpoints` (explicitly approved product decision: deleting an endpoint permanently deletes its delivery history); register global child tables in `PLATFORM_GLOBAL_MODELS`; enforce `404` across tenants.

### 1.3 Acceptance Criteria
- [ ] An endpoint receives every subscribed `email.*` event with the exact structured envelope and valid `X-MailReal-Timestamp` + `X-MailReal-Signature` (`t=...,v1=...`) verifiable by the receiver.
- [ ] Outbox reprocessing or partial fan-out failures never duplicate deliveries for already-fanned-out endpoints even after BullMQ removes completed jobs, and safely resume endpoints that were not enqueued.
- [ ] Failed deliveries (`5xx`, non-`2xx`, `3xx`, `10s` timeout, network error) retry automatically up to 5 total attempts (`30s, 60s, 120s, 240s`) with one `webhook_deliveries` row per attempt.
- [ ] Developers can resend eligible deliveries from the dashboard log with an independent BullMQ Job ID, request idempotency, overlap protection, and strictly sequential `attempt` numbering; resend on a disabled endpoint returns `409 WEBHOOK_ENDPOINT_DISABLED`.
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
  - Stage 2 + post-review fixes (`A`, `B`, `D-I3`, `D-I4`, `D-I8`) complete; offline checks passed.
  - **Pre-PR Verification Gate:** **IN PROGRESS — NOT PASSED** (DB migration deploy, `prisma generate`, `db:seed`, `test:integration:real`, and MVI/perf validation are prepared and held pending separate approval).
  - **Stage 3 (Commit & Push):** **NOT EXECUTED** (no commit, no push, no PR merged).
- **Direct Dependency Impact (`Q1` remains PENDING):** Customer Webhooks depends directly on Send Events' finalized `send_events` schema (`recipient`, `dedupe_key`), all 3 `send_events` insertion paths (`email.repository.ts`, `event.repository.ts`, `event.service.ts`), and retention deletion (`deleteExpiredBatch` cascading `send_events` → `webhook_deliveries` & `webhook_event_dispatches`). Stage 2 implementation MUST NOT start until Send Events fixes and its Pre-PR Gate are completed and approved and an exact base commit is confirmed.

### 2.2 Codebase & Outbox Relay Audit Findings
- **Outbox Relay Behavior (`src/core/events/outbox-relay.ts:29-72`):** `claimAndDispatchOne()` opens a DB transaction locking one `outbox_events` row (`FOR UPDATE SKIP LOCKED`), awaits `eventBus.publish(...)`, and marks `published_at = new Date()` on success; if a critical subscriber throws, `published_at` stays `NULL` for retry on a future poll cycle. Because `outbox_events` can be retried after partial fan-out or crashes before `published_at` commits, and because BullMQ `removeOnComplete` / `removeOnFail` evicts old jobs, **durable MySQL fan-out state (`webhook_event_dispatches`) is strictly required** (see §5.2).
- **Existing Idempotency Pattern (`src/core/http/idempotency.ts`):** Uses Redis (`24h` TTL) for generic mutating routes, whereas Send (`send_idempotency`) uses MySQL for durable idempotency. For webhook resend, storing `idempotency_key` directly on `webhook_event_dispatches` with `UNIQUE (endpoint_id, idempotency_key)` provides **MySQL-durable** idempotency without Redis volatility.
- **Reusable Components Verified:** `src/integrations/imap/network-guard.ts` (RFC 6890 IPv4/IPv6 `BlockList`), `src/core/security/encryption.ts` (AES-256-GCM), `src/core/queue/queues.ts` (`QUEUE_NAMES.WEBHOOKS`), `src/apps/worker.ts` (missing `QUEUE_NAMES.WEBHOOKS` branch), `src/core/db/tenant-scope.ts`, `src/core/logger/logger.ts`, `src/core/http/pagination.ts`, `auditService`.

---

## 3. Decisions & Proposals Register (Confirmed vs. Pending vs. Proposals for Review)

### 3.1 Confirmed Decisions & Pending Base Branch (`Q1`–`Q11`)

| ID | Topic | Status | Decision / Current State |
| --- | --- | --- | --- |
| **Q1** | Git Base Branch | **PENDING (Blocker)** | Do **not** assume or select a base branch yet. Current local branch is `feat/send-events` (`6f89d2b`, uncommitted, Pre-PR Gate **IN PROGRESS — NOT PASSED**). Must be based on the finalized and approved Send Events commit before Stage 2 starts. |
| **Q2** | Payload & Signature | **CONFIRMED** | Keep structured event envelope `{ id, type, createdAt, data }` and all 8 event-specific mappings unchanged (retaining `to`, `subject`, `tags`, `smtpResponse`; zero bodies/attachments/`bcc`/raw click URLs), with privacy/exposure risks explicitly documented (§4.4). Headers: `X-MailReal-Timestamp` + `X-MailReal-Signature: t=<sec>,v1=<hex_hmac_sha256>` over `${timestamp}.${rawBody}`. |
| **Q3** | Timestamp Columns | **CONFIRMED** | Add `created_at` & `updated_at` (`DATETIME(3)`) on `webhook_endpoints`; add `created_at` (`DATETIME(3)`) on `webhook_deliveries`. |
| **Q4** | HTTPS Port & SSRF | **CONFIRMED** | HTTPS **port `443` only**; RFC 6890 DNS validation at create, update, and every delivery; IP-pinned `node:https.request` with TLS SNI + `Host` header; no redirects (without unsupported `redirect: "manual"`). |
| **Q5** | Fan-Out Trigger | **CONFIRMED** | Transactional Outbox (`send.event_created`) written in the same DB transaction as every `send_events` insert; critical worker listener fans out jobs; outbound HTTP strictly outside DB transactions. *(Durable DB fan-out idempotency proposed in `R3-P1`.)* |
| **Q6** | Timeout, Retries, Backoff & Limit | **CONFIRMED** | `10s` HTTP timeout; **`5` total attempts** (1 initial + 4 retries); `30s` exponential backoff (`30s, 60s, 120s, 240s`); max **`10` endpoints per tenant** enforced concurrency-safely (`tenants FOR UPDATE`). |
| **Q7** | API Surface & Auth | **CONFIRMED** | Dashboard `/api/v1/send/webhooks`: CRUD + delivery logs + manual resend (`owner`, `developer`). Public `/v1/webhooks`: **CRUD only** (`apiKeyAuth`, `requireScope("full")`, no deliveries/resend). Reads `requireStatus("read-only")`; writes `requireStatus("full")`. |
| **Q8** | Resend, Attempts & Disabled/Deleted Stops | **CONFIRMED** | Reject resend on disabled endpoint (`409 WEBHOOK_ENDPOINT_DISABLED`); sequential `attempt` numbering continued safely under concurrency; stop pending retries cleanly on disable/delete without consuming an attempt or mislabeling as HTTP failure. |
| **Q9** | Secret Format, Audit & Rotation | **CONFIRMED** | `whsec_` + `64` lowercase hex chars (`crypto.randomBytes(32)`), AES-256-GCM `secret_enc`, shown once on create, never returned again or logged, **no secret rotation endpoint**. Audit `create`, `update`, `delete`, `resend` without secrets. |
| **Q10** | `webhook_deliveries` Schema Additions | **CONFIRMED (Rev. 3)** | Explicitly approved: `cancelled_at DATETIME(3) NULL` and `UNIQUE (endpoint_id, event_id, attempt)` on `webhook_deliveries`. |
| **Q11** | Endpoint Deletion & Delivery History | **CONFIRMED (Rev. 3)** | Explicitly approved product decision: `ON DELETE CASCADE` from `webhook_endpoints` to `webhook_deliveries` permanently deletes delivery history when an endpoint is deleted (no longer accessible via Dashboard API). |

### 3.2 New Revision 3 Technical Design Proposals (Awaiting User Review)

| ID | Topic | Proposed Design (Recommended) | Alternative / Trade-Off |
| --- | --- | --- | --- |
| **R3-P1** | Durable Outbox Fan-Out & Active-Dispatch Table (`webhook_event_dispatches`) | Add `webhook_event_dispatches` (no `tenant_id`, added to `PLATFORM_GLOBAL_MODELS`, `ON DELETE CASCADE` from `webhook_endpoints` & `send_events`) with VIRTUAL-generated `fanout_marker` `UNIQUE (endpoint_id, event_id, fanout_marker)` (permanent DB fan-out idempotency across BullMQ evictions) and VIRTUAL-generated `active_key` `UNIQUE (endpoint_id, event_id, active_key)` (guarantees at most 1 active/pending dispatch per `(endpoint, event)` at any time). | Trade-off: adds 1 small operational table (`~8` columns, cascades cleanly on retention/delete) in exchange for airtight DB-level fan-out idempotency, crash-safe partial-fan-out resumption, and zero-overlap resend fencing. |
| **R3-P2** | Manual Resend `Idempotency-Key` Header Requirement | Support **`Idempotency-Key` as optional** on `POST /api/v1/send/webhooks/:id/deliveries/:deliveryId/resend`, persisted in `webhook_event_dispatches.idempotency_key` (`UNIQUE (endpoint_id, idempotency_key)`): repeated requests with same key + same `eventId` replay `202` (`idempotentReplay: true`); same key + different `eventId` → `422 IDEMPOTENCY_KEY_REUSED`. Requests without `Idempotency-Key` are still protected from concurrent double-clicks by `UNIQUE (endpoint_id, event_id, active_key)` (`409 WEBHOOK_DELIVERY_ALREADY_IN_PROGRESS`). | Alternative: Make `Idempotency-Key` **mandatory** (`400 IDEMPOTENCY_KEY_REQUIRED` when omitted), matching `src/core/http/idempotency.ts`. Trade-off: optional is friendlier for simple curl/dashboard callers while still fully protecting UI/SDK retries when supplied. |
| **R3-P3** | Resending a Delivery Currently Waiting for an Automatic Retry | **Option A (Recommended — Strict Non-Overlap / Reject):** Reject with `409 WEBHOOK_DELIVERY_RETRY_PENDING` (including `nextRetryAt` in `details`) while an automatic retry is already scheduled. Zero race surface and simple mental model. | **Option B (Cancel & Replace Auto-Retry):** Atomically mark the waiting automatic dispatch `'cancelled'` (clearing `next_retry_at`, setting `cancelled_at` on its last attempt row), best-effort remove its BullMQ job, and enqueue a new immediate `'resend'` dispatch. Better UX during a 240s wait, slightly more complex state transitions. |
| **R3-P4** | Resending an Already-Delivered (`2xx`) Event | **Option A (Recommended — Allow Replay):** Allow manual resend of a previously `delivered` event (when no active dispatch is running), returning `202` and continuing sequential `attempt = MAX(attempt) + 1` (standard in Resend/Stripe when a customer's app needs to replay a missed/lost webhook). | **Option B (Reject):** Return `409 WEBHOOK_ALREADY_DELIVERED` to disallow replaying events that already succeeded with `2xx`. |

---

## 4. Event-Type-to-Payload Mapping, Signature Verification & Privacy Risks (`Q2`)

### 4.1 Envelope Contract (Unchanged — Confirmed in Rev. 3)
Every webhook HTTP `POST` body is UTF-8 JSON serialized once (`rawBody = JSON.stringify(payload)`) and transmitted verbatim so the receiver verifies the exact raw bytes:

```json
{
  "id": "12345",
  "type": "email.bounced",
  "createdAt": "2026-12-01T14:00:00.000Z",
  "data": { ... }
}
```

- `id`: `String(send_events.id)` (correlates directly with `events[].id` in `GET /v1/emails/:id` and `GET /api/v1/send/logs/:messageId`).
- `type`: `"email." + send_events.type` (exact BRD §31 event names).
- `createdAt`: `send_events.occurred_at.toISOString()` (UTC ISO-8601 timestamp from `send_events.occurred_at`).
- **Explicit Exclusions:** NEVER includes `html`, `text`, `attachments`, custom MIME `headers`, `bccAddresses`, `dedupe_key`, `urlHash`, or raw click destination URLs.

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

### 4.3 Outbound Headers & Receiver Verification Specification
- **Headers sent on every webhook `POST`:**
  - `Content-Type: application/json; charset=utf-8`
  - `Content-Length: <Buffer.byteLength(rawBody, "utf8")>`
  - `User-Agent: MailReal-Webhooks/1.0`
  - `X-MailReal-Timestamp: <unix_epoch_seconds>`
  - `X-MailReal-Signature: t=<unix_epoch_seconds>,v1=<hex_hmac_sha256>`
  - `X-MailReal-Event-Id: <String(send_events.id)>`
  - `X-MailReal-Event-Type: email.<type>`
- **Signature Computation:** `HMAC_SHA256(endpointPlaintextSecret, Buffer.concat([Buffer.from(`${timestamp}.`, "utf8"), Buffer.from(rawBody, "utf8")])).digest("hex")`.
- **Receiver Verification Process (documented in `AGENT/api/testing/send-webhooks-api.md`):**
  1. Capture exact raw HTTP body bytes before JSON parsing.
  2. Parse `X-MailReal-Timestamp` and `t`, `v1` from `X-MailReal-Signature`; verify `t === X-MailReal-Timestamp`.
  3. Enforce replay window (recommended `|nowSec - Number(t)| <= 300`, 5 minutes).
  4. Recompute `expected = HMAC_SHA256(secret, `${t}.${rawBody}`)` as lowercase hex and compare `Buffer.from(v1, "hex")` vs `Buffer.from(expected, "hex")` via `crypto.timingSafeEqual` (checking equal 32-byte lengths first).

### 4.4 Privacy & Data-Exposure Risks (Reviewed & Intentionally Retained)
The following privacy and data-exposure considerations were explicitly reviewed during Stage 1 and the payload fields above were **intentionally retained by user decision** (`Rev. 3 §3`):
1. **Full `to` Recipient List on Recipient-Specific Events:** When a single message addresses multiple `to` recipients, recipient-specific events (`email.delivered`, `email.delivery_delayed`, `email.bounced`, `email.complained`) carry both the affected `recipient` and the message's full `to` array (never `bcc`). Customer webhook receivers therefore receive sibling `to` addresses belonging to the same tenant's message.
2. **Email `subject` and `tags` Exposure:** Email subjects and custom tags may carry PII or sensitive business context (e.g., customer names, invoice IDs, or OTP-adjacent wording). Because webhook endpoints are HTTPS-only (`:443`), tenant-configured, and signed with per-endpoint HMAC secrets, transmitting `subject` and `tags` to the tenant's own registered endpoint is accepted; customer documentation (`AGENT/api/testing/send-webhooks-api.md`) will advise developers not to log raw webhook bodies unredacted if subjects/tags contain sensitive data.
3. **Technical / Potentially Sensitive Details in `smtpResponse`:** Raw receiving-MTA answers (`send_events.smtp_response`) can include remote mail server hostnames, policy URLs, queue IDs, or diagnostic text reflecting recipient mailbox state. This is explicitly required by BRD FR-API-09 / UC-06 so customer apps can inspect exact bounce/delivery diagnostics, and is intentionally retained without stripping.

---

## 5. Transactional Outbox Fan-Out & Durable DB Idempotency (`Q5`, `R3-P1`)

### 5.1 Audited `send_events` Insertion Paths (100% Coverage Verified)
Complete static audit of all non-test `.ts` files in `src/` confirmed **exactly 3** `INSERT INTO send_events` paths:

| # | Event Types | Exact Code Location | Transaction & Callers | Outbox Integration |
| --- | --- | --- | --- | --- |
| **1** | `sent`, `suppressed` | `src/modules/send/emails/email.repository.ts:811-863` (`finalizeClaimedMessageWithEvent`) | Single `db.$transaction`: updates `send_messages`, inserts `send_events` when `affected === 1 && params.event`. Callers in `send.jobs.ts`: `finalizeSent` (`287`, `472`, `506`), pre-submit suppression (`379`), reconciler confirmed-sent (`657`). (`failed` omits `event`.) | Inside the same `tx`, read `SELECT LAST_INSERT_ID() AS id` and call `outbox.add(tx, "send.event_created", { tenantId: params.tenantId, eventId: String(eventId), messageId: params.messageId, eventType: params.event.type })`. |
| **2** | `delivered`, `delivery_delayed`, `bounced` (`hard`\|`soft`), `complained` | `src/modules/send/events/event.repository.ts:217-235` (`createResultTxOps(tx).insertEvent`) via `DeliveryResultService.applyInTransaction` (`event.service.ts:269-375`) | Single `db.$transaction` inside `withDeadlockRetry`: locks `send_messages`, inserts `send_events` (`inserted` vs `duplicate`), updates status, suppression, usage counters. | Add `recordEventCreatedOutbox(payload)` to `ResultTxOps` (`outbox.add(tx, "send.event_created", ...)`), invoked **only** when `inserted.outcome === "inserted"` (never on `duplicate` or dropped results). Deadlock/conflict rollbacks atomically roll back both `send_events` and `outbox_events`. |
| **3** | `opened`, `clicked` | `src/modules/send/events/event.repository.ts:386-412` (`recordTrackingEvent`) via `TrackingService.recordOpen` / `recordClick` | Single `db.$transaction`: `FOR SHARE` on `send_messages (id, created_at)`, inserts `send_events` (duplicate → `"duplicate"`). | Extend `FOR SHARE` select to `SELECT id, tenant_id AS tenantId`; when insert succeeds (never on `duplicate` or `no_message`), read `LAST_INSERT_ID()` and call `outbox.add(tx, "send.event_created", { tenantId, eventId: String(eventId), messageId: input.messageId, eventType: input.type })`. |

### 5.2 Durable Fan-Out Idempotency Architecture (`R3-P1` — Proposal for Review)
**Why BullMQ `jobId` alone is insufficient:** BullMQ removes finished jobs under `removeOnComplete` / `removeOnFail` retention (or on Redis restart). If an outbox row is reprocessed after a partial failure or a crash prior to `outbox_events.published_at` commit, relying on BullMQ `jobId` deduplication alone could re-enqueue and double-deliver endpoints whose jobs were already evicted from Redis.

**Proposed MySQL-Durable Table: `webhook_event_dispatches`** *(global child table in `PLATFORM_GLOBAL_MODELS`, `ON DELETE CASCADE` from both `webhook_endpoints` and `send_events`):*
- `id BIGINT PK AUTO_INCREMENT`
- `endpoint_id CHAR(36) NOT NULL` (FK → `webhook_endpoints(id) ON DELETE CASCADE`)
- `event_id BIGINT NOT NULL` (FK → `send_events(id) ON DELETE CASCADE`)
- `dispatch_type ENUM('fanout', 'resend') NOT NULL`
- `status ENUM('pending_enqueue', 'queued', 'in_progress', 'delivered', 'failed', 'cancelled') NOT NULL DEFAULT 'pending_enqueue'`
- `job_id VARCHAR(128) NOT NULL` (`UNIQUE INDEX webhook_event_dispatches_job_id_uq (job_id)`)
- `idempotency_key VARCHAR(128) NULL` (`UNIQUE INDEX webhook_event_dispatches_endpoint_idem_uq (endpoint_id, idempotency_key)` — for manual resend HTTP idempotency)
- `fanout_marker TINYINT GENERATED ALWAYS AS (IF(dispatch_type = 'fanout', 1, NULL)) VIRTUAL` with **`UNIQUE INDEX webhook_event_dispatches_fanout_once_uq (endpoint_id, event_id, fanout_marker)`** — permanently guarantees **at most ONE** logical outbox fan-out per `(endpoint_id, event_id)` regardless of BullMQ retention or outbox reprocessing!
- `active_key TINYINT GENERATED ALWAYS AS (IF(status IN ('pending_enqueue', 'queued', 'in_progress'), 1, NULL)) VIRTUAL` with **`UNIQUE INDEX webhook_event_dispatches_one_active_uq (endpoint_id, event_id, active_key)`** — guarantees **at most ONE** active/pending logical dispatch per `(endpoint_id, event_id)` at any instant!
- `enqueued_at DATETIME(3) NULL`, `completed_at DATETIME(3) NULL`, `created_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)`, `updated_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)`

### 5.3 Fan-Out State Transitions, Transaction Boundaries & Failure Recovery
1. **Outbox Commit:** `send_events` + `outbox_events` (`send.event_created`) commit atomically in Transaction A.
2. **Critical Listener (`webhookService.fanOutEvent`) — Separate Short DB Transaction B (Durable Reservation):**
   - Query matching enabled endpoints: `SELECT id FROM webhook_endpoints WHERE tenant_id = ? AND enabled = 1 AND JSON_CONTAINS(events, JSON_QUOTE(?)) ORDER BY id ASC`.
   - For each matching `endpointId`, execute `INSERT IGNORE INTO webhook_event_dispatches (endpoint_id, event_id, dispatch_type, status, job_id, created_at, updated_at) VALUES (?, ?, 'fanout', 'pending_enqueue', ?, UTC_TIMESTAMP(3), UTC_TIMESTAMP(3))` with `job_id = webhook-fanout-${endpointId}-${eventId}` (deterministic, no colons).
   - Commit Transaction B immediately (separate from `outbox-relay.ts`'s `outbox_events` lock transaction so durable `pending_enqueue` rows survive even if Redis fails in Step 3!).
   - **Concurrency Protection:** If two outbox relays or concurrent callers ever invoke `fanOutEvent` for the same event, `UNIQUE (endpoint_id, event_id, fanout_marker)` guarantees zero duplicate fan-out rows.
3. **Queue Enqueue Loop (Strictly Outside Any DB Transaction):**
   - Load ONLY rows still in `status = 'pending_enqueue'` for `(event_id, dispatch_type = 'fanout')`.
   - Endpoints already in `'queued'`, `'in_progress'`, `'delivered'`, `'failed'`, or `'cancelled'` are **never re-enqueued**, even if BullMQ has already evicted their completed jobs!
   - For each `pending_enqueue` row:
     - Enqueue on `QUEUE_NAMES.WEBHOOKS`: job name `"deliver-webhook"`, data `{ dispatchId: String(row.id), endpointId: row.endpointId, eventId: String(eventId), tenantId, trigger: "fanout" }`, `jobId: row.jobId`, `{ attempts: 5, backoff: { type: "exponential", delay: 30_000 } }`.
     - Run short update: `UPDATE webhook_event_dispatches SET status = 'queued', enqueued_at = UTC_TIMESTAMP(3), updated_at = UTC_TIMESTAMP(3) WHERE id = ? AND status = 'pending_enqueue'`.
   - **Partial Failure Recovery:** If Redis fails on endpoint #2 after endpoint #1 succeeded, endpoint #1 is already `'queued'`, endpoint #2 remains `'pending_enqueue'`, `fanOutEvent` throws → `outbox-relay.ts` leaves `outbox_events.published_at = NULL` → next relay tick resumes ONLY endpoint #2!
   - **Crash Between `queue.add()` and `UPDATE status = 'queued'`:** When the worker starts executing `dispatchId`, it transitions `status` from `('pending_enqueue', 'queued') → 'in_progress'` (and then `'delivered' | 'failed' | 'cancelled'`). If the job has not yet run on retry, BullMQ deduplicates by `row.jobId`; if it already ran, MySQL already shows a non-`pending_enqueue` status so it is skipped permanently!
4. **Relationship Between Artifacts:**
   - `send_events` (1 row per email lifecycle event) → `outbox_events` (1 row per `send_events`) → `webhook_event_dispatches` (at most 1 `'fanout'` row per matching `(endpoint, event)`, plus 0..N `'resend'` rows) → BullMQ `webhooks` job (1 job per dispatch, IDs only) → `webhook_deliveries` (1..5 rows per dispatch, 1 row per actual HTTP attempt).

---

## 6. Endpoint Limit Enforcement Under Concurrency (`Q6`)

- **Invariant:** Maximum **`10`** `webhook_endpoints` per tenant.
- **Concurrency-Safe Protocol (`WebhookService.createWebhook`):**
  1. Perform Zod `.strict()` validation and `validateAndResolveWebhookUrl()` (DNS + SSRF) **outside** any DB transaction so network latency never holds DB locks.
  2. Open a single `db.$transaction`:
     - Lock the tenant row first: `SELECT id FROM tenants WHERE id = ${tenantId} FOR UPDATE` (serializes concurrent `POST /webhooks` for the same tenant; zero cross-tenant contention).
     - Count under lock: `SELECT COUNT(*) AS cnt FROM webhook_endpoints WHERE tenant_id = ${tenantId}`.
     - If `cnt >= 10` → throw `AppError("WEBHOOK_LIMIT_REACHED", 422, { limit: 10 })`.
     - Insert `webhook_endpoints` (`secret_enc = encrypt(secret)`) + record `audit_log` (`send.webhook.create`, no secret material) in the same transaction.
  3. Commit and return `201` with one-time plaintext `secret`.

---

## 7. Retry Schedule, Timeout, Manual Resend & Disabled/Deleted Cancellation (`Q6`, `Q8`, `R3-P2`–`R3-P4`)

### 7.1 Five-Total-Attempt Retry Schedule & `10s` Timeout (`Q6` Confirmed)
- **Total Attempts:** **`5` total delivery attempts** (`jobAttemptIndex = job.attemptsMade + 1`, `1..5`: 1 initial attempt + 4 automatic retries — NOT 5 retries after the initial attempt).
- **Per-Attempt HTTP Timeout:** **`10_000 ms` (10 seconds)** via `AbortController` + `setTimeout(..., 10_000)` wired to `node:https.request({ signal })` + `req.destroy()`.
- **Bounded Response Drain:** Cap response body read at `4 KiB` (destroy socket if larger) to prevent worker OOM.
- **Exact Exponential Backoff Schedule (`baseDelayMs = 30_000`):**
  - After failure of attempt $k \in \{1, 2, 3, 4\}$: $\text{delay}(k) = 30{,}000 \times 2^{k - 1}$ ms → **`30s`, `60s`, `120s`, `240s`**.

| Job Attempt ($k$) | Result | `status_code` | `delivered_at` | `next_retry_at` | `cancelled_at` | Dispatch Status | BullMQ Action |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Any ($1..5$) | HTTP `200..299` | `200..299` | `UTC now` | `NULL` | `NULL` | `delivered` | Complete cleanly |
| $k = 1$ | Non-`2xx` / `3xx` / timeout / net error | code or `NULL` | `NULL` | `now + 30s` | `NULL` | `queued` | Throw retryable error |
| $k = 2$ | Non-`2xx` / `3xx` / timeout / net error | code or `NULL` | `NULL` | `now + 60s` | `NULL` | `queued` | Throw retryable error |
| $k = 3$ | Non-`2xx` / `3xx` / timeout / net error | code or `NULL` | `NULL` | `now + 120s` | `NULL` | `queued` | Throw retryable error |
| $k = 4$ | Non-`2xx` / `3xx` / timeout / net error | code or `NULL` | `NULL` | `now + 240s` | `NULL` | `queued` | Throw retryable error |
| $k = 5$ (final) | Non-`2xx` / `3xx` / timeout / net error | code or `NULL` | `NULL` | `NULL` | `NULL` | `failed` | Throw terminal error |
| Any ($1..5$) | Delivery-time SSRF refusal | `NULL` | `NULL` | `NULL` | `NULL` | `failed` | Throw `UnrecoverableError` |

### 7.2 Manual Resend Design Clarifications (`#4A`, `#4B`, `#4C` — Proposals `R3-P2`–`R3-P4`)

#### **A. Independent BullMQ Job ID (`#4A`)**
- Automatic outbox fan-out uses `jobId = webhook-fanout-${endpointId}-${eventId}`.
- Manual resend **never** reuses or mutates the original automatic delivery Job ID.
- Instead, `resendDelivery` allocates a fresh `webhook_event_dispatches` row (`dispatch_type = 'resend'`, `BIGINT AUTO_INCREMENT` PK `dispatchId`) and assigns an independent, collision-free BullMQ Job ID: **`webhook-resend-${dispatchId}`** (hyphenated, zero colons `:`, globally unique across all endpoints, events, and repeated resends).
- Job payload remains IDs-only: `{ dispatchId: String(dispatchId), endpointId, eventId: String(eventId), tenantId, trigger: "resend" }`, with `{ attempts: 5, backoff: { type: "exponential", delay: 30_000 } }`.

#### **B. Resend Request Idempotency (`#4B`, Proposal `R3-P2`)**
Two MySQL-durable protection layers prevent duplicate resends from double-clicks, network retries, or concurrent requests:
1. **Explicit `Idempotency-Key` Header (Proposed Optional — `R3-P2`):**
   - Header: `Idempotency-Key` (trimmed string, `1..128` ASCII printable chars, no whitespace).
   - Stored durably on `webhook_event_dispatches.idempotency_key` with **`UNIQUE INDEX webhook_event_dispatches_endpoint_idem_uq (endpoint_id, idempotency_key)`** (scoped per endpoint, naturally retained until the event is purged by retention or the endpoint is deleted).
   - Inside `resendDelivery`'s locked transaction (`SELECT ... FROM webhook_endpoints WHERE id = ? AND tenant_id = ? FOR UPDATE`):
     - If a row already exists for `(endpoint_id, idempotency_key)`:
       - Same `event_id` → **idempotent replay**: if `status === 'pending_enqueue'`, finish enqueuing `job_id` post-commit; return **`202 { queued: true, dispatchId, jobId, endpointId, eventId, idempotentReplay: true }`** with **zero** new dispatch or duplicate job!
       - Different `event_id` → reject with **`422 IDEMPOTENCY_KEY_REUSED`**.
2. **Active-Dispatch Mutual Exclusion (Always Enforced — Even Without `Idempotency-Key`):**
   - Inside the same `webhook_endpoints FOR UPDATE` transaction, `resendDelivery` checks for any active dispatch (`status IN ('pending_enqueue', 'queued', 'in_progress')`) for `(endpoint_id, event_id)`, backed by **`UNIQUE (endpoint_id, event_id, active_key)`**.
   - Two simultaneous resend requests without the same `Idempotency-Key` serialize on `webhook_endpoints FOR UPDATE`: the 1st inserts the new `'resend'` dispatch and returns `202`; the 2nd sees the active dispatch (or `ER_DUP_ENTRY`) and receives **`409 WEBHOOK_DELIVERY_ALREADY_IN_PROGRESS`** — guaranteeing zero duplicate or overlapping resend jobs!

#### **C. Resend Eligibility & State Rules (`#4C`, Proposals `R3-P3` & `R3-P4`)**
Evaluated atomically inside `resendDelivery` under `SELECT id, enabled FROM webhook_endpoints WHERE id = ? AND tenant_id = ? FOR UPDATE`:

| Current State of Endpoint / `(endpoint_id, event_id)` | Result | HTTP Status & Error Code | Behavior / Pending Auto-Retry Interaction |
| --- | --- | --- | --- |
| Endpoint not found or belongs to another tenant | **Rejected** | `404 WEBHOOK_ENDPOINT_NOT_FOUND` | Tenant isolation (`404`). |
| Delivery ID not found for this endpoint | **Rejected** | `404 WEBHOOK_DELIVERY_NOT_FOUND` | Verifies `webhook_deliveries.endpoint_id = endpoint.id`. |
| Endpoint disabled (`enabled = false`) | **Rejected** | `409 WEBHOOK_ENDPOINT_DISABLED` | Confirmed (`Q8` Part 1); user must re-enable first. |
| Delivery currently being processed (`active dispatch status = 'in_progress'`) | **Rejected** | `409 WEBHOOK_DELIVERY_ALREADY_IN_PROGRESS` | Prevents overlapping HTTP attempts and concurrent attempt-number contention. |
| Delivery currently waiting for an automatic retry (`active dispatch status IN ('pending_enqueue', 'queued')`) | **Proposal `R3-P3`** | **Option A (Recommended):** `409 WEBHOOK_DELIVERY_RETRY_PENDING` (`details: { nextRetryAt }`)<br>**Option B:** `202 Accepted` (cancel & replace pending auto-retry) | **Option A:** Retains the scheduled automatic retry untouched; no overlap possible.<br>**Option B:** Atomically transitions waiting auto-retry dispatch to `'cancelled'` (sets `cancelled_at` / clears `next_retry_at` on last attempt row), best-effort removes old BullMQ job, and enqueues new `'resend'` dispatch; old job is fenced by `dispatch.status === 'cancelled'`. |
| Previously **failed** delivery (no active dispatch; e.g., exhausted 5 attempts or prior SSRF failure) | **Allowed** | `202 Accepted` | Creates new `'resend'` dispatch (`webhook-resend-${dispatchId}`), runs up to 5 attempts starting at `attempt = MAX(attempt) + 1`. |
| **Cancelled** delivery (no active dispatch; endpoint was disabled then re-enabled) | **Allowed** | `202 Accepted` | Creates new `'resend'` dispatch, continues sequential `attempt = MAX(attempt) + 1`. |
| Previously **delivered** (`2xx`) event (no active dispatch) | **Proposal `R3-P4`** | **Option A (Recommended):** `202 Accepted` (allow replay)<br>**Option B:** `409 WEBHOOK_ALREADY_DELIVERED` | **Option A:** Creates new `'resend'` dispatch continuing sequential `attempt = MAX(attempt) + 1` while preserving prior `delivered` attempt row.<br>**Option B:** Disallows replaying events that already succeeded. |
| Multiple simultaneous resend requests | **Serialized** | Same `Idempotency-Key` + same event → `202` replay; no key / different key → 1st `202`, others `409 WEBHOOK_DELIVERY_ALREADY_IN_PROGRESS` | Serialized by `webhook_endpoints FOR UPDATE` + `UNIQUE (endpoint_id, event_id, active_key)` + `UNIQUE (endpoint_id, idempotency_key)`. |

### 7.3 Sequential `attempt` Allocation & Disabled/Deleted Retry Cancellation (`Q8` + `Q10` Confirmed)
- **Strict Lock Order (Deadlock-Free):** `tenants` → `webhook_endpoints` → `webhook_event_dispatches` → `webhook_deliveries`. Outbound HTTP `POST` ALWAYS executes **outside** any transaction.
- **Worker Pre-POST Gate:** Inside a short transaction locking `webhook_event_dispatches WHERE id = ? FOR UPDATE` (plus reading `webhook_endpoints`):
  - If dispatch missing or `status IN ('cancelled', 'delivered', 'failed')` → return cleanly (zero HTTP call, zero row, zero attempt consumed).
  - If endpoint missing or `enabled === false` → mark `dispatch.status = 'cancelled', completed_at = UTC_TIMESTAMP(3)`, clear pending `webhook_deliveries.next_retry_at = NULL, cancelled_at = COALESCE(cancelled_at, UTC_TIMESTAMP(3))`, log `webhook_delivery_cancelled_endpoint_inactive`, and **return cleanly** (no throw, no retry, no extra attempt consumed).
  - Transition `dispatch.status = 'in_progress'` and commit before running DNS/SSRF + HTTP `POST`.
- **Worker Post-POST Recording Transaction:**
  - Lock `webhook_endpoints WHERE id = ? FOR UPDATE`, then `webhook_event_dispatches WHERE id = ? FOR UPDATE`.
  - If endpoint was deleted during POST → commit no-op, return cleanly (no throw, no retry).
  - Allocate `attempt = COALESCE(MAX(attempt), 0) + 1` (guarded by approved `UNIQUE (endpoint_id, event_id, attempt)`).
  - Determine `willRetry = !is2xx && !isSsrfBlocked && endpoint.enabled && dispatch.status !== 'cancelled' && jobAttemptIndex < 5`.
  - Insert `webhook_deliveries` (`attempt`, `status_code`, `delivered_at`, `next_retry_at`, `cancelled_at`, `created_at`), catching FK `1452` if `send_events` was purged by retention concurrently.
  - Update `webhook_event_dispatches.status` to `'delivered'`, `'queued'` (if `willRetry`), `'cancelled'` (if disabled/cancelled mid-flight), or `'failed'`.
- **When Developer Disables Endpoint (`PATCH /webhooks/:id { enabled: false }`):**
  - Same transaction locks `webhook_endpoints FOR UPDATE`, sets `enabled = 0`, marks active `webhook_event_dispatches` (`status IN ('pending_enqueue', 'queued')`) as `'cancelled'` (`completed_at = UTC_TIMESTAMP(3)`), and clears pending `webhook_deliveries` (`SET next_retry_at = NULL, cancelled_at = UTC_TIMESTAMP(3) WHERE endpoint_id = ? AND delivered_at IS NULL AND next_retry_at IS NOT NULL`) — zero new rows, zero attempts consumed.
  - Post-commit: best-effort removal of waiting/delayed BullMQ jobs using the exact `job_id` list from those cancelled dispatches! *(Much faster and cleaner than scanning the entire BullMQ queue!)*
- **When Developer Deletes Endpoint (`DELETE /webhooks/:id`, Confirmed `Q11`):**
  - Reads pending `job_id`s for that endpoint, deletes `webhook_endpoints` (`ON DELETE CASCADE` permanently removes all `webhook_deliveries` and `webhook_event_dispatches` — intentionally no history retained), audits `send.webhook.delete`, then best-effort removes those BullMQ `job_id`s.
- **API Delivery Status Representation (`WebhookDeliveryDto`):**
  - `deliveredAt !== null` → `status: "delivered"`
  - `cancelledAt !== null` → `status: "cancelled"` *(never mislabeled as a failed HTTP delivery)*
  - `nextRetryAt !== null` → `status: "retrying"`
  - otherwise → `status: "failed"`

---

## 8. Complete SSRF, DNS Validation, IP Pinning, TLS & No-Redirect Design (`Q4` Confirmed)

1. **Shared Core Guard (`src/core/security/network-guard.ts`):**
   - Extract `isPublicIp(ip)`, `normalizeHost(input)`, `HostResolver`, `systemHostResolver`, and the complete RFC 6890 IPv4 + IPv6 `BlockList` from `src/integrations/imap/network-guard.ts` (IMAP delegates to it with zero behavior change).
   - Blocks all non-public IPv4 (`0.0.0.0/8`, `10.0.0.0/8`, `100.64.0.0/10`, `127.0.0.0/8`, `169.254.0.0/16`, `172.16.0.0/12`, `192.0.0.0/24`, `192.0.2.0/24`, `192.168.0.0/16`, `198.18.0.0/15`, `198.51.100.0/24`, `203.0.113.0/24`, `224.0.0.0/4`, `240.0.0.0/4`, etc.) and restricts IPv6 strictly to Global Unicast `2000::/3` minus documentation/special ranges and zone IDs (automatically excluding `::`, `::1`, `::ffff:0:0/96`, `fc00::/7`, `fe80::/10`, `ff00::/8`).
2. **Webhook URL Validation (`validateAndResolveWebhookUrl` in `webhook.ssrf.ts`):**
   - Parse with `new URL(rawUrl)`; require `protocol === "https:"`; reject `username`/`password`; require **port `443` only** (`parsed.port === "" || parsed.port === "443"`).
   - Normalize hostname via `normalizeHost`; reject `"localhost"`, single-label names, numeric-TLD obfuscations.
   - Resolve via `dns.promises.lookup(host, { all: true, verbatim: true })` (or check IP literal); fail if empty/unresolvable or if **any** returned IP fails `isPublicIp()`.
   - Run on `POST`, `PATCH` (when `url` changes), AND immediately before **every** delivery attempt.
3. **IP-Pinned Outbound Request (`node:https.request`, No Redirects):**
   - Uses **`node:https.request`** directly (NEVER `fetch`, NEVER passes an unsupported `redirect: "manual"` option):
     - `protocol: "https:"`, `hostname: target.host`, `port: 443`, `path: target.pathAndQuery`, `method: "POST"`.
     - Custom `lookup(_hostname, opts, cb)` returns the pre-validated pinned `target.address` and `target.family` directly (handling both `{ all: true }` array callback and `(null, addr, family)` callback in Node 20/22/24) → closes DNS-rebinding TOCTOU completely.
     - TLS SNI & CA verification: `servername: isIP(target.host) ? undefined : target.host`, `rejectUnauthorized: true`.
     - Explicit `Host: target.host` header.
     - `node:https.request` natively never follows `3xx` redirects; `3xx` status codes are returned directly and treated as failed deliveries (retried).
     - Wired to `10_000 ms` `AbortController` timeout + `4 KiB` bounded response drain.
   - Injectable `WebhookHttpTransport` and `HostResolver` via `deps` DI for Jest tests against an ephemeral local `http.createServer` on `127.0.0.1` (zero production env-var bypass).

---

## 9. Authorization & Tenant-Isolation Matrix (`Q7`, `Q8`, `Q9` Confirmed)

| Surface | Method & Mounted Path | Auth Middleware | Status Gate (BRD §25) | Role / Scope Gate | Validation (`.strict()`) | Tenant Isolation & Cross-Tenant Behavior |
| --- | --- | --- | --- | --- | --- | --- |
| **Dashboard** | `GET /api/v1/send/webhooks` | `requireAuth` | `requireStatus("read-only")` | `requireRole("owner", "developer")` | Query `{ limit?: 1..100, cursor? }` | `WHERE tenant_id = ctx.actor.tenantId` |
| **Dashboard** | `POST /api/v1/send/webhooks` | `requireAuth` | `requireStatus("full")` | `requireRole("owner", "developer")` | Body `{ url, events[1..8], enabled? }` | Creates under `tenantId`; locks `tenants FOR UPDATE` for 10-cap; audits `send.webhook.create` |
| **Dashboard** | `GET /api/v1/send/webhooks/:id` | `requireAuth` | `requireStatus("read-only")` | `requireRole("owner", "developer")` | Params `{ id: uuid }` | `404 WEBHOOK_ENDPOINT_NOT_FOUND` across tenants |
| **Dashboard** | `PATCH /api/v1/send/webhooks/:id` | `requireAuth` | `requireStatus("full")` | `requireRole("owner", "developer")` | Params `{ id }`, Body `{ url?, events?, enabled? }` (min 1) | `404` across tenants; audits `send.webhook.update` |
| **Dashboard** | `DELETE /api/v1/send/webhooks/:id` | `requireAuth` | `requireStatus("full")` | `requireRole("owner", "developer")` | Params `{ id: uuid }` | `404` across tenants; cascades deliveries & dispatches (`Q11`); audits `send.webhook.delete` |
| **Dashboard** | `GET /api/v1/send/webhooks/:id/deliveries` | `requireAuth` | `requireStatus("read-only")` | `requireRole("owner", "developer")` | Params `{ id }`, Query `{ limit?: 1..100, cursor? }` | Verifies endpoint `tenant_id = :tenantId` first → `404`; returns attempts + derived `status` |
| **Dashboard** | `POST /api/v1/send/webhooks/:id/deliveries/:deliveryId/resend` | `requireAuth` | `requireStatus("full")` | `requireRole("owner", "developer")` | Params `{ id, deliveryId }`, Header `Idempotency-Key?` | Verifies endpoint `tenant_id = :tenantId` (`404`), `enabled = true` (`409`), delivery belongs to endpoint (`404`); audits `send.webhook.resend`; returns `202` |
| **Public API** | `GET /v1/webhooks` | `apiKeyAuth`, `apiKeyRateLimiter` | `requireStatus("read-only")` | `requireScope("full")` | Query `{ limit?: 1..100, cursor? }` | `WHERE tenant_id = ctx.actor.tenantId` |
| **Public API** | `POST /v1/webhooks` | `apiKeyAuth`, `apiKeyRateLimiter` | `requireStatus("full")` | `requireScope("full")` | Body `{ url, events[1..8], enabled? }` | Same service + 10-cap + audit (`actorApiKeyId`) |
| **Public API** | `GET /v1/webhooks/:id` | `apiKeyAuth`, `apiKeyRateLimiter` | `requireStatus("read-only")` | `requireScope("full")` | Params `{ id: uuid }` | `404 WEBHOOK_ENDPOINT_NOT_FOUND` across tenants |
| **Public API** | `PATCH /v1/webhooks/:id` | `apiKeyAuth`, `apiKeyRateLimiter` | `requireStatus("full")` | `requireScope("full")` | Params `{ id }`, Body `{ url?, events?, enabled? }` | `404` across tenants; audits `send.webhook.update` |
| **Public API** | `DELETE /v1/webhooks/:id` | `apiKeyAuth`, `apiKeyRateLimiter` | `requireStatus("full")` | `requireScope("full")` | Params `{ id: uuid }` | `404` across tenants; cascades deliveries (`Q11`); audits `send.webhook.delete` |
| **Public API** | `*/deliveries*` / `*/resend` | **NOT MOUNTED** | — | — | — | Not exposed on `/v1/webhooks` (`404`, confirmed `Q7`) |

---

## 10. Database & Prisma Schema Changes (Prepared Only in Stage 2)

- **`webhook_endpoints`** (`Q3` confirmed): `id`, `tenant_id` (FK → `tenants` `ON DELETE CASCADE`), `url`, `secret_enc`, `events` (`JSON`), `enabled` (`DEFAULT true`), `created_at`, `updated_at`.
  - MySQL `8.0.16+` `CHECK`s: `LOWER(LEFT(url, 8)) = 'https://'`, `JSON_TYPE(events) = 'ARRAY' AND JSON_LENGTH(events) > 0`.
  - Indexes: `(tenant_id, enabled)`, `(tenant_id, created_at, id)`.
- **`webhook_deliveries`** (`Q3`, `Q10`, `Q11` confirmed; `"WebhookDelivery"` added to `PLATFORM_GLOBAL_MODELS`): `id` (`BIGINT` AI), `endpoint_id` (FK → `webhook_endpoints` `ON DELETE CASCADE`), `event_id` (FK → `send_events` `ON DELETE CASCADE`), `attempt`, `status_code`, `next_retry_at`, `delivered_at`, `cancelled_at`, `created_at`.
  - Approved Unique Index: `UNIQUE (endpoint_id, event_id, attempt)`.
  - Indexes: `(endpoint_id, id)`, `(endpoint_id, delivered_at, next_retry_at)`, `(event_id)`.
  - `CHECK`s: `attempt >= 1`, `status_code IS NULL OR (status_code >= 100 AND status_code <= 599)`, `NOT (delivered_at IS NOT NULL AND cancelled_at IS NOT NULL)`.
- **`webhook_event_dispatches`** *(Proposed `R3-P1`; `"WebhookEventDispatch"` added to `PLATFORM_GLOBAL_MODELS`)*: `id` (`BIGINT` AI), `endpoint_id` (FK `ON DELETE CASCADE`), `event_id` (FK `ON DELETE CASCADE`), `dispatch_type` (`'fanout' | 'resend'`), `status` (`'pending_enqueue' | 'queued' | 'in_progress' | 'delivered' | 'failed' | 'cancelled'`), `job_id` (`UNIQUE`), `idempotency_key` (`UNIQUE (endpoint_id, idempotency_key)`), VIRTUAL `fanout_marker` (`UNIQUE (endpoint_id, event_id, fanout_marker)`), VIRTUAL `active_key` (`UNIQUE (endpoint_id, event_id, active_key)`), `enqueued_at`, `completed_at`, `created_at`, `updated_at`.
- **`prisma/schema/identity.prisma`:** Add `webhookEndpoints WebhookEndpoint[]` on `Tenant`.
- **`prisma/schema/send.prisma`:** Add `webhookDeliveries WebhookDelivery[]` and `webhookEventDispatches WebhookEventDispatch[]` on `SendEvent`.

---

## 11. Files, Logging, Error Codes & Testing Summary

- **New Bilingual Error Codes (`en`/`ar`):** `WEBHOOK_URL_NOT_ALLOWED` (`422`), `WEBHOOK_ENDPOINT_NOT_FOUND` (`404`), `WEBHOOK_DELIVERY_NOT_FOUND` (`404`), `WEBHOOK_ENDPOINT_DISABLED` (`409`), `WEBHOOK_LIMIT_REACHED` (`422`), `WEBHOOK_DELIVERY_ALREADY_IN_PROGRESS` (`409`), `WEBHOOK_DELIVERY_RETRY_PENDING` (`409`, if `R3-P3` Option A), `WEBHOOK_ALREADY_DELIVERED` (`409`, if `R3-P4` Option B).
- **Pino Log Redaction (`src/core/logger/logger.ts`):** Add `*.secret`, `secretEnc`, `*.secretEnc`, `secret_enc`, `*.secret_enc`, `signingSecret`, `*.signingSecret`, `'req.headers["x-mailreal-signature"]'` to both prod and dev redaction lists.
- **Automated Tests (Stage 2 offline + Pre-PR Gate real MySQL):**
  - `network-guard.test.ts` + existing `imap/network-guard.test.ts`.
  - `webhook.service.test.ts` (ephemeral local HTTP server inside Jest): signed POST verification, `500` retries + backoff (`30s/60s/120s/240s`), `302` no-redirect, `10s` timeout, durable outbox fan-out deduplication even when BullMQ queue is cleared/evicted, partial fan-out failure resumption, `http://` / `:8443` / `10.0.0.1` / `169.254.169.254` / delivery-time DNS rebinding refusal, event filtering, manual resend (independent `webhook-resend-<id>` Job ID, `Idempotency-Key` replay & mismatch, concurrent double-click mutual exclusion, sequential `attempt` allocation, disabled `409`, pending-retry / in-progress / delivered / cancelled / failed eligibility rules), disable/delete mid-retry & mid-POST cancellation without consuming attempts, 10-endpoint concurrent cap, secret never logged, cross-tenant `404`.
  - `webhook.routes.test.ts`: RBAC, API key scopes, `/v1/webhooks` CRUD-only (`404` on `/v1/webhooks/:id/deliveries` & `resend`), `read-only` vs `full` status, bilingual errors.
  - `tests/integration/send/webhooks.integration.test.ts` (authored in Stage 2, executed only in Pre-PR Gate): real MySQL `8.0.16+` `CHECK`s, `JSON_CONTAINS`, `UNIQUE` constraints (`attempt`, `fanout_marker`, `active_key`, `idempotency_key`), `tenants FOR UPDATE` 10-cap, `ON DELETE CASCADE` on both `send_events` and `webhook_endpoints`.
- **Documentation Deliverables (Stage 2):** `AGENT/api/testing/send-webhooks-api.md` (incl. payload privacy note, HMAC examples, resend idempotency), `AGENT/api/testing/api-inventory.md`, `AGENT/project-context/*`, `AGENT/PR/customer-webhooks.md`, `AGENT/features/customer-webhooks/IMPLEMENTATION_REPORT.md`.

---

## 12. Remaining Open Questions, Risks & Implementation Order

### 12.1 Open Items Requiring User Review Before Stage 2
1. **`Q1` — Git Base Branch (STILL PENDING — Hard Blocker):** Remains pending until Send Events (`feat/send-events`, currently uncommitted at `6f89d2b`, Pre-PR Gate **IN PROGRESS — NOT PASSED**) completes its fixes, Pre-PR Gate, and final approved commit.
2. **`R3-P1` — `webhook_event_dispatches` Table:** Confirm adding `webhook_event_dispatches` (with `fanout_marker` and `active_key` VIRTUAL unique indexes) for durable outbox fan-out idempotency and overlap-free active-dispatch fencing.
3. **`R3-P2` — `Idempotency-Key` on Manual Resend:** Confirm whether `Idempotency-Key` should be **optional** (recommended — backed by `UNIQUE (endpoint_id, idempotency_key)` when sent, plus active-dispatch mutual exclusion when omitted) or **mandatory** (`400 IDEMPOTENCY_KEY_REQUIRED`).
4. **`R3-P3` — Manual Resend While an Automatic Retry Is Pending:** Confirm **Option A (Recommended)** — reject with `409 WEBHOOK_DELIVERY_RETRY_PENDING` (`nextRetryAt` in details), OR **Option B** — cancel & replace the pending automatic retry immediately.
5. **`R3-P4` — Manual Resend on an Already-Delivered (`2xx`) Event:** Confirm **Option A (Recommended)** — allow replay (`202`, sequential `attempt = MAX + 1`), OR **Option B** — reject with `409 WEBHOOK_ALREADY_DELIVERED`.

### 12.2 Risks & Dependencies
- **Send Events Dependency (`Q1`):** Outbox hooks touch `email.repository.ts`, `event.repository.ts`, and `event.service.ts`; any late schema/refactor changes in Send Events before its Pre-PR Gate could affect line-level integration points.
- **Payload Privacy Exposure (Accepted Risk — §4.4):** Retained `to`, `subject`, `tags`, and `smtpResponse` per explicit decision; documented in API docs with receiver-side logging caution.
- **Permanent Delivery History Deletion on Endpoint Delete (Accepted Risk — `Q11`):** `ON DELETE CASCADE` removes all `webhook_deliveries` and `webhook_event_dispatches` when an endpoint is deleted; UI confirmation modal should warn developers before deleting an endpoint.
- **Local Memurai vs. Redis Standalone Compatibility:** Carried forward from Send Events report; Pre-PR Gate must run against an explicitly approved MySQL `8.0.16+` + Redis target.

### 12.3 Sequenced Stage 2 Implementation Order (ONLY After `Q1` & `R3-P1`–`R3-P4` Confirmed + Explicit Stage 1 Approval)
1. **S1:** Shared `src/core/security/network-guard.ts` + IMAP delegation + Prisma schema (`send.prisma`, `identity.prisma`, `prisma/README.md`, `tenant-scope.ts`) + prepared migration SQL + localized error codes + Pino redaction paths.
2. **S2:** `webhook.schemas.ts`, `webhook.ssrf.ts` (`node:https.request` IP pinning, port `443` only, HMAC signer), `webhook.repository.ts`.
3. **S3:** `webhook.service.ts` (10-cap `FOR UPDATE`, audit logs, durable fan-out, idempotent resend, disable/delete cancellation), `webhook.controller.ts`, `webhook.routes.ts`, router/index wiring.
4. **S4:** Transactional `send.event_created` outbox across all 3 `send_events` insertion paths + `send.events.ts` critical listener + `send.jobs.ts` `processWebhookDeliveryJob` + `queues.ts` (`30s` backoff, `5` attempts) + `worker.ts` `QUEUE_NAMES.WEBHOOKS` branch.
5. **S5:** Unit/route/local-HTTP-server tests + authored `tests/integration/send/webhooks.integration.test.ts` + offline checks (`prisma validate`, `check:circular`, `lint`, `typecheck`, `build`, Jest).
6. **S6:** API docs, `project-context`, PR doc, `IMPLEMENTATION_REPORT.md`, and hard stop before Pre-PR Gate / Stage 3.

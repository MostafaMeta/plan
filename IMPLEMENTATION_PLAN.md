# Implementation Plan — Customer Webhooks (`customer-webhooks`) — Revision 4

**Status:** **Stage 1 — Revision 4 Under Review (`Q2`–`Q11`, `R3-P2`, `R3-P3`, `R3-P4` Confirmed; Revised `R3-P1` Ready for Review; `Q1` Base Branch STILL PENDING — NO implementation, branch creation/switching, source edits, Prisma edits, migrations, Prisma generation, seeds, DB operations, commit, or push authorized yet)**

**Revision History:**
- **Rev. 1 (2026-11-30):** Initial Stage 1 discovery across BRD v1.8, Schema Lessons, Architecture, Desktop Screen `9.8 Webhooks`, and codebase; surfaced `Q1`–`Q9`.
- **Rev. 2 (2026-12-01a):** Incorporated confirmed decisions `Q2`–`Q9`; verified `feat/send-events` uncommitted state (`6f89d2b`) keeping `Q1` pending; audited all 3 `send_events` insertion paths; refined `node:https.request` SSRF/IP-pinning, 10-endpoint cap locking, sequential attempt allocation, and disabled/deleted cancellation behavior.
- **Rev. 3 (2026-12-01b):** Recorded confirmed approvals for `cancelled_at` + `UNIQUE (endpoint_id, event_id, attempt)` (`Q10`), payload retention with explicit privacy risk documentation (§4.4), and endpoint deletion `ON DELETE CASCADE` (`Q11`); proposed durable outbox fan-out (`R3-P1`) and manual resend idempotency/eligibility rules (`R3-P2`–`R3-P4`).
- **Rev. 4 (2026-12-01c):** Recorded confirmed decisions `R3-P2` (optional `Idempotency-Key`), `R3-P3` (Option A: `409 WEBHOOK_DELIVERY_RETRY_PENDING`), and `R3-P4` (Option A: allow replay of delivered `2xx` events); resolved all 4 required `R3-P1` technical corrections: (1) fenced `claim_token` + `60s` conservative lease crash recovery & maintenance sweeper preventing stuck `in_progress` dispatches without overlapping HTTP, (2) durable two-phase Pre-HTTP `in_flight` → Post-HTTP outcome lifecycle with explicit `interrupted` state and at-least-once delivery guarantee, (3) strictly unified global lock order `tenants → webhook_endpoints → webhook_event_dispatches → webhook_deliveries` across every transaction, and (4) complete `Idempotency-Key` header validation spec. Kept `Q1` explicitly **PENDING**.

**Feature Folder:** `AGENT/features/customer-webhooks/`
**Target Modules:** `src/modules/send/webhooks/`, `src/modules/send/send.jobs.ts`, `src/modules/send/send.events.ts`, `src/modules/send/emails/email.repository.ts`, `src/modules/send/events/event.repository.ts`, `src/modules/send/events/event.service.ts`, `src/core/queue/schedules.ts`, `src/apps/worker.ts`, `src/modules/send/send.router.ts`, `src/modules/send/public-api.router.ts`, `src/core/security/`, `src/core/db/tenant-scope.ts`, `src/core/logger/logger.ts`, `prisma/schema/send.prisma`, `prisma/schema/identity.prisma`

---

## 1. Scope, Requirements, and Acceptance Criteria

### 1.1 Feature Scope
Implement outbound customer webhooks for Mail Real Send so customer applications can register HTTPS (`:443`) webhook endpoints, subscribe to any non-empty subset of the 8 `email.*` lifecycle events (BRD §31), receive HMAC-SHA256 signed POST notifications with automatic exponential-backoff retries (5 total attempts), inspect every attempt in a cursor-paginated delivery log, and manually resend eligible deliveries from the dashboard (FR-API-11, UC-06 step 6, Screen `9.8 Webhooks`).

### 1.2 Confirmed Requirements
1. **Dashboard API (`/api/v1/send/webhooks`, `owner` & `developer`):** CRUD (`GET /`, `GET /:id`, `POST /`, `PATCH /:id`, `DELETE /:id`) + Delivery Log (`GET /:id/deliveries`, cursor-paginated, max `100`) + Manual Resend (`POST /:id/deliveries/:deliveryId/resend`).
2. **Public Send API (`/v1/webhooks`, `apiKeyAuth` + `requireScope("full")`):** CRUD **only** (`GET /`, `GET /:id`, `POST /`, `PATCH /:id`, `DELETE /:id`). Delivery logs and manual resend are **not** exposed on `/v1/webhooks` in this task (`Q7`).
3. **Validation & SSRF Protection (`Q4`):** `https://` on port `443` only; refuse credentials in URL; validate DNS resolution (rejecting all non-public RFC 6890 IPv4/IPv6 addresses) at create, update, and immediately before every delivery; pin the validated IP on `node:https.request` with TLS SNI + `Host` header; never follow redirects.
4. **Signing Secret (`Q9`):** Format `whsec_<64 lowercase hex chars>` (`crypto.randomBytes(32)`), encrypted at rest with AES-256-GCM (`secret_enc`), revealed once on `POST` creation, never returned later, never logged, **no secret rotation endpoint** in this task.
5. **Event Payload & HMAC Signature (`Q2`):** Structured event envelope (`id`, `type`, `createdAt`, `data` retaining `to`, `subject`, `tags`, `smtpResponse` with privacy risks documented in §4.4; zero HTML/text bodies, attachments, `bcc`, or raw click destination URLs) signed over `${timestamp}.${rawBody}` with `X-MailReal-Timestamp` and `X-MailReal-Signature: t=<unix_sec>,v1=<hex_hmac_sha256>`.
6. **Transactional Outbox Fan-Out & Durable Idempotency (`Q5`, Revised `R3-P1`):** Every `send_events` insertion writes `outbox_events` (`send.event_created`) in the **same DB transaction**; a critical worker listener performs durable DB-backed idempotent fan-out via `webhook_event_dispatches`; outbound HTTP strictly outside DB transactions; attempts are durably recorded **before** sending HTTP and finalized **afterward**.
7. **Timeout, Retries, Backoff & Endpoint Cap (`Q6`):** `10s` HTTP timeout per attempt; `5` total attempts (1 initial + 4 retries at `30s, 60s, 120s, 240s`); max `10` endpoints per tenant enforced concurrency-safely via `tenants FOR UPDATE`.
8. **Manual Resend, Eligibility, Idempotency & Disabled/Deleted Cancellation (`Q8`, `Q10`, `R3-P2`–`R3-P4`):**
   - Reject resend when disabled (`409 WEBHOOK_ENDPOINT_DISABLED`), when in progress (`409 WEBHOOK_DELIVERY_ALREADY_IN_PROGRESS`), or while an automatic retry is pending (`409 WEBHOOK_DELIVERY_RETRY_PENDING` with `nextRetryAt`, retaining the scheduled retry untouched).
   - Allow resend of failed, cancelled, or previously delivered (`2xx`) events when no active dispatch exists, returning `202` with an independent BullMQ Job ID (`webhook-resend-<dispatchId>`) and sequential `attempt = MAX(attempt) + 1`.
   - `Idempotency-Key` header is **optional** (`1..128` printable ASCII, no whitespace); when provided, enforces durable per-endpoint replay; when omitted, `UNIQUE (endpoint_id, event_id, active_key)` prevents concurrent duplicates.
   - Disabling or deleting an endpoint halts remaining pending retries cleanly without consuming an extra attempt or mislabeling as an HTTP failure.
9. **Schema, Cascade & Tenant Isolation (`Q3`, `Q10`, `Q11`):** `webhook_endpoints` (`created_at`, `updated_at`), `webhook_deliveries` (`created_at`, `cancelled_at`, `UNIQUE (endpoint_id, event_id, attempt)`), and `webhook_event_dispatches` (`R3-P1`); `ON DELETE CASCADE` from `send_events` and `webhook_endpoints` (deleting an endpoint permanently deletes its delivery history); register global child tables in `PLATFORM_GLOBAL_MODELS`; enforce `404` across tenants.

### 1.3 Acceptance Criteria
- [ ] An endpoint receives every subscribed `email.*` event with the exact structured envelope and valid `X-MailReal-Timestamp` + `X-MailReal-Signature` (`t=...,v1=...`) verifiable by the receiver.
- [ ] Outbox reprocessing or partial fan-out failures never duplicate deliveries for already-fanned-out endpoints even after BullMQ evicts completed jobs, and safely resume endpoints that were not enqueued.
- [ ] Every outbound HTTP attempt is recorded durably (`in_flight`) **before** opening the HTTP connection and finalized afterward; crashed workers recover cleanly without stuck `in_progress` dispatches or overlapping HTTP requests, marking interrupted attempts as `interrupted`.
- [ ] Failed deliveries (`5xx`, non-`2xx`, `3xx`, `10s` timeout, network error) retry automatically up to 5 total attempts (`30s, 60s, 120s, 240s`) with one `webhook_deliveries` row per attempt.
- [ ] Developers can resend failed, cancelled, or delivered events (when idle) from the dashboard log with an independent BullMQ Job ID, optional `Idempotency-Key` replay, concurrent double-click protection, and strictly sequential `attempt` numbering; pending auto-retry returns `409 WEBHOOK_DELIVERY_RETRY_PENDING` (with `nextRetryAt`) and disabled endpoint returns `409 WEBHOOK_ENDPOINT_DISABLED`.
- [ ] Disabling or deleting an endpoint with pending retries halts remaining attempts cleanly without consuming extra attempt numbers or mislabeling the delivery as a failed HTTP attempt.
- [ ] Endpoints using `http://`, non-`443` ports, credentials in URL, or hosts resolving to private/loopback/link-local IPs are refused at create, update, and delivery time.
- [ ] Signing secret (`whsec_<64 hex>`) is returned once on create, stored only as AES-256-GCM `secret_enc`, and never appears in logs or audit records.
- [ ] Tenant B receives `404` on all of Tenant A's endpoints, delivery logs, and resend attempts.

---

## 2. Verified Dependency State (`Q1` Base Branch Blocker)

Inspected read-only via Git and repository files on `2026-12-01`:
- **Current Checked-Out Branch:** `feat/send-events` (local branch only; `origin/feat/send-events` does **not** exist on `origin`).
- **`HEAD` Commit SHA:** `6f89d2baa501e2639a4af620e10accbfa014d90b` (`6f89d2b Merge pull request #64 from metasoftware-2030/feat/send-emails`), currently equal to `origin/main`.
- **Working Tree State:** Send Events changes (`src/modules/send/events/*`, `prisma/schema/send.prisma`, migration `20261201120000_send_events_recipient_dedupe_and_recipient_indexes`, `email.repository.ts`, `send.jobs.ts`) are **uncommitted locally**.
- **Send Events Gate Status:** Pre-PR Verification Gate is **IN PROGRESS — NOT PASSED**; Stage 3 commit/push has **NOT** run.
- **Hard Constraint (`Q1`):** Do **not** assume or select a base branch yet. Stage 2 implementation of Customer Webhooks must wait until Send Events completes its fixes, passes its Pre-PR Gate, and has an explicitly approved final commit.

---

## 3. Decision Register (Confirmed vs. Pending Review)

| ID | Topic | Status | Decision / Current State |
| --- | --- | --- | --- |
| **Q1** | Git Base Branch | **PENDING (Hard Blocker)** | Explicitly pending until Send Events completes its fixes, passes its Pre-PR Gate, and has an approved final commit. |
| **Q2** | Payload & Signature | **APPROVED** | Structured event envelope `{ id, type, createdAt, data }` and all 8 event mappings retained unchanged (`to`, `subject`, `tags`, `smtpResponse`; zero bodies/attachments/`bcc`/raw click URLs), with privacy risks documented (§4.4). Headers: `X-MailReal-Timestamp` + `X-MailReal-Signature: t=<sec>,v1=<hex_hmac_sha256>` over `${timestamp}.${rawBody}`. |
| **Q3** | Timestamp Columns | **APPROVED** | `created_at` & `updated_at` (`DATETIME(3)`) on `webhook_endpoints`; `created_at` (`DATETIME(3)`) on `webhook_deliveries`. |
| **Q4** | HTTPS Port & SSRF | **APPROVED** | HTTPS **port `443` only**; RFC 6890 DNS validation at create, update, and every delivery; IP-pinned `node:https.request` with TLS SNI + `Host` header; no redirects (without unsupported `redirect: "manual"`). |
| **Q5** | Fan-Out Trigger | **APPROVED** | Transactional Outbox (`send.event_created`) written in the same DB transaction as every `send_events` insert; critical worker listener fans out jobs; outbound HTTP strictly outside DB transactions. |
| **Q6** | Timeout, Retries, Backoff & Limit | **APPROVED** | `10s` HTTP timeout; **`5` total attempts** (1 initial + 4 retries); `30s` exponential backoff (`30s, 60s, 120s, 240s`); max **`10` endpoints per tenant** enforced concurrency-safely (`tenants FOR UPDATE`). |
| **Q7** | API Surface & Auth | **APPROVED** | Dashboard `/api/v1/send/webhooks`: CRUD + delivery logs + manual resend (`owner`, `developer`). Public `/v1/webhooks`: **CRUD only** (`apiKeyAuth`, `requireScope("full")`, no deliveries/resend). Reads `requireStatus("read-only")`; writes `requireStatus("full")`. |
| **Q8** | Resend, Attempts & Disabled/Deleted Stops | **APPROVED** | Reject resend on disabled endpoint (`409 WEBHOOK_ENDPOINT_DISABLED`); sequential `attempt` numbering continued safely under concurrency; stop pending retries cleanly on disable/delete without consuming an attempt or mislabeling as HTTP failure. |
| **Q9** | Secret Format, Audit & Rotation | **APPROVED** | `whsec_` + `64` lowercase hex chars (`crypto.randomBytes(32)`), AES-256-GCM `secret_enc`, shown once on create, never returned again or logged, **no secret rotation endpoint**. Audit `create`, `update`, `delete`, `resend` without secrets. |
| **Q10** | `webhook_deliveries` Schema Additions | **APPROVED** | `cancelled_at DATETIME(3) NULL` and `UNIQUE (endpoint_id, event_id, attempt)` on `webhook_deliveries`. |
| **Q11** | Endpoint Deletion & Delivery History | **APPROVED** | `ON DELETE CASCADE` from `webhook_endpoints` to `webhook_deliveries` (and `webhook_event_dispatches`) permanently deletes delivery history when an endpoint is deleted. |
| **R3-P1** | `webhook_event_dispatches` & Durable Two-Phase Delivery Architecture | **REVISED — AWAITING APPROVAL** | Updated in Rev. 4 with all 4 required technical corrections: (1) fenced `claim_token` + `60s` lease crash recovery + maintenance sweeper, (2) Pre-HTTP `in_flight` → Post-HTTP outcome durability (`outcome` enum incl. `interrupted`) + explicit at-least-once guarantee, (3) strictly unified global lock order `tenants → webhook_endpoints → webhook_event_dispatches → webhook_deliveries`, (4) full `Idempotency-Key` validation spec. |
| **R3-P2** | `Idempotency-Key` on Manual Resend | **APPROVED** | **Optional** header; when provided, validated (`^[\x21-\x7E]{1,128}$`) and persisted with durable replay (`UNIQUE (endpoint_id, idempotency_key)`); when omitted, active-dispatch DB mutual exclusion prevents duplicates. |
| **R3-P3** | Resend While Auto-Retry Pending | **APPROVED (Option A)** | Reject with `409 WEBHOOK_DELIVERY_RETRY_PENDING` including `nextRetryAt`; retain scheduled automatic retry untouched. |
| **R3-P4** | Resend on Delivered `2xx` Event | **APPROVED (Option A)** | Allow replay when no active dispatch exists (`202`, new independent dispatch/job, sequential `attempt = MAX + 1`). |

---

## 4. Event-Type-to-Payload Mapping, Delivery Guarantee & Privacy Risks (`Q2`)

### 4.1 Envelope Contract (Unchanged — Approved)
Every webhook HTTP `POST` body is UTF-8 JSON serialized once (`rawBody = JSON.stringify(payload)`) and transmitted verbatim:

```json
{
  "id": "12345",
  "type": "email.bounced",
  "createdAt": "2026-12-01T14:00:00.000Z",
  "data": { ... }
}
```

- `id`: `String(send_events.id)` (stable across retries, crash recovery, and manual resends; matches `events[].id` in `GET /v1/emails/:id` and `GET /api/v1/send/logs/:messageId`).
- `type`: `"email." + send_events.type` (exact BRD §31 event names).
- `createdAt`: `send_events.occurred_at.toISOString()` (UTC ISO-8601 timestamp).
- **Explicit Exclusions:** NEVER includes `html`, `text`, `attachments`, custom MIME `headers`, `bccAddresses`, `dedupe_key`, `urlHash`, or raw click destination URLs.

### 4.2 Exact Per-Event `data` Mapping (All 8 `SendEventType` Values)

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

### 4.3 Outbound Headers, Delivery Guarantee & Receiver Verification
- **Delivery Guarantee (At-Least-Once — NOT Exactly-Once):**
  - Over HTTP, if a network drop or worker crash occurs after the remote server accepts the `POST` bytes but before the worker persists the `2xx` outcome, Mail Real records the attempt as `interrupted` (receipt unknown) and retries. Similarly, manual resends replay events intentionally.
  - Therefore Mail Real provides **at-least-once delivery**, never claiming exactly-once HTTP delivery.
  - **Receiver-Side Idempotency Expectation (documented in `AGENT/api/testing/send-webhooks-api.md`):** Receivers **must** process events idempotently by deduplicating on `X-MailReal-Event-Id` / JSON payload `id` (`send_events.id`).
- **Headers Sent on Every Webhook `POST`:**
  - `Content-Type: application/json; charset=utf-8`
  - `Content-Length: <Buffer.byteLength(rawBody, "utf8")>`
  - `User-Agent: MailReal-Webhooks/1.0`
  - `X-MailReal-Timestamp: <unix_epoch_seconds>`
  - `X-MailReal-Signature: t=<unix_epoch_seconds>,v1=<hex_hmac_sha256>`
  - `X-MailReal-Event-Id: <String(send_events.id)>`
  - `X-MailReal-Event-Type: email.<type>`
- **Signature Computation & Verification:**
  - Compute `v1 = HMAC_SHA256(secret, Buffer.concat([Buffer.from(`${timestamp}.`, "utf8"), Buffer.from(rawBody, "utf8")])).digest("hex")`.
  - Receiver reads exact raw body bytes before JSON parsing, verifies `t === X-MailReal-Timestamp`, enforces replay tolerance (recommended `|nowSec - Number(t)| <= 300`), recomputes `expected`, verifies both hex buffers are 32 bytes, and compares with `crypto.timingSafeEqual`.

### 4.4 Privacy & Data-Exposure Risks (Reviewed & Intentionally Retained)
Explicitly reviewed and retained by user decision (`Rev. 3 §3`):
1. **Full `to` Recipient List on Recipient-Specific Events:** Recipient-specific events (`email.delivered`, `email.delivery_delayed`, `email.bounced`, `email.complained`) carry both `recipient` and the message's full `to` array (never `bcc`), exposing sibling `to` recipients on the same tenant's message to the tenant's own webhook endpoint.
2. **Email `subject` and `tags` Exposure:** Subjects and tags may contain PII or sensitive business context; API docs will advise receivers not to log raw webhook payloads unredacted.
3. **Technical / Potentially Sensitive Details in `smtpResponse`:** Raw receiving-MTA answers may expose remote server hostnames, diagnostic policy text, or mailbox state; intentionally retained to satisfy BRD FR-API-09 / UC-06 diagnostics.

---

## 5. Transactional Outbox Fan-Out & Durable DB Idempotency (`Q5`, Revised `R3-P1`)

### 5.1 Audited `send_events` Insertion Paths (100% Coverage Verified)
Static audit of all non-test `.ts` files in `src/` confirmed **exactly 3** `INSERT INTO send_events` paths:

| # | Event Types | Exact Code Location | Transaction & Callers | Outbox Integration |
| --- | --- | --- | --- | --- |
| **1** | `sent`, `suppressed` | `src/modules/send/emails/email.repository.ts:811-863` (`finalizeClaimedMessageWithEvent`) | Single `db.$transaction`: updates `send_messages`, inserts `send_events` when `affected === 1 && params.event`. Callers in `send.jobs.ts`: `finalizeSent` (`287`, `472`, `506`), pre-submit suppression (`379`), reconciler confirmed-sent (`657`). (`failed` omits `event`.) | Inside the same `tx`, read `SELECT LAST_INSERT_ID() AS id` and call `outbox.add(tx, "send.event_created", { tenantId: params.tenantId, eventId: String(eventId), messageId: params.messageId, eventType: params.event.type })`. |
| **2** | `delivered`, `delivery_delayed`, `bounced` (`hard`\|`soft`), `complained` | `src/modules/send/events/event.repository.ts:217-235` (`createResultTxOps(tx).insertEvent`) via `DeliveryResultService.applyInTransaction` (`event.service.ts:269-375`) | Single `db.$transaction` inside `withDeadlockRetry`: locks `send_messages`, inserts `send_events` (`inserted` vs `duplicate`), updates status, suppression, usage counters. | Add `recordEventCreatedOutbox(payload)` to `ResultTxOps` (`outbox.add(tx, "send.event_created", ...)`), invoked **only** when `inserted.outcome === "inserted"` (never on `duplicate` or dropped results). Deadlock/conflict rollbacks roll back both `send_events` and `outbox_events`. |
| **3** | `opened`, `clicked` | `src/modules/send/events/event.repository.ts:386-412` (`recordTrackingEvent`) via `TrackingService.recordOpen` / `recordClick` | Single `db.$transaction`: `FOR SHARE` on `send_messages (id, created_at)`, inserts `send_events` (duplicate → `"duplicate"`). | Extend `FOR SHARE` select to `SELECT id, tenant_id AS tenantId`; when insert succeeds (never on `duplicate` or `no_message`), read `LAST_INSERT_ID()` and call `outbox.add(tx, "send.event_created", { tenantId, eventId: String(eventId), messageId: input.messageId, eventType: input.type })`. |

### 5.2 Durable Outbox Fan-Out Table (`webhook_event_dispatches` — Revised `R3-P1`)
Why BullMQ `jobId` alone is insufficient: BullMQ evicts completed/failed jobs under `removeOnComplete`/`removeOnFail` retention (or on Redis restart). `webhook_event_dispatches` stores permanent MySQL state per logical dispatch (`ON DELETE CASCADE` from both `webhook_endpoints` and `send_events`, added to `PLATFORM_GLOBAL_MODELS`):

- `id BIGINT PK AUTO_INCREMENT`
- `endpoint_id CHAR(36) NOT NULL` (FK → `webhook_endpoints(id) ON DELETE CASCADE`)
- `event_id BIGINT NOT NULL` (FK → `send_events(id) ON DELETE CASCADE`)
- `dispatch_type ENUM('fanout', 'resend') NOT NULL`
- `status ENUM('pending_enqueue', 'queued', 'in_progress', 'delivered', 'failed', 'cancelled') NOT NULL DEFAULT 'pending_enqueue'`
- `job_id VARCHAR(128) NOT NULL` (`UNIQUE INDEX webhook_event_dispatches_job_id_uq (job_id)`)
- `idempotency_key VARCHAR(128) NULL` (`UNIQUE INDEX webhook_event_dispatches_endpoint_idem_uq (endpoint_id, idempotency_key)`)
- `claim_token CHAR(36) NULL` — worker fencing token minted per attempt claim (`NULL` when not `in_progress`)
- `claimed_until DATETIME(3) NULL` — conservative `60s` claim lease (`UTC_TIMESTAMP(3) + 60s`; `6×` the `10s` HTTP timeout)
- `job_attempts_used TINYINT UNSIGNED NOT NULL DEFAULT 0` — durable count of claimed attempts for this dispatch (`0..5`, `CHECK (job_attempts_used <= 5)`)
- `fanout_marker TINYINT GENERATED ALWAYS AS (IF(dispatch_type = 'fanout', 1, NULL)) VIRTUAL` + **`UNIQUE INDEX webhook_event_dispatches_fanout_once_uq (endpoint_id, event_id, fanout_marker)`** — permanently guarantees **at most ONE** outbox fan-out per `(endpoint_id, event_id)` across BullMQ evictions and outbox retries
- `active_key TINYINT GENERATED ALWAYS AS (IF(status IN ('pending_enqueue', 'queued', 'in_progress'), 1, NULL)) VIRTUAL` + **`UNIQUE INDEX webhook_event_dispatches_one_active_uq (endpoint_id, event_id, active_key)`** — guarantees **at most ONE** active/pending dispatch per `(endpoint_id, event_id)` at any instant
- `enqueued_at DATETIME(3) NULL`, `completed_at DATETIME(3) NULL`, `created_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)`, `updated_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)`
- `CHECK ((status = 'in_progress') = (claim_token IS NOT NULL AND claimed_until IS NOT NULL))`

### 5.3 Fan-Out Execution, Partial-Failure Resumption & Crash Window Closure
1. **Outbox Commit:** `send_events` + `outbox_events` (`send.event_created`) commit atomically.
2. **Step 1 — Durable Reservation Transaction (Short TX, separate connection from `outbox-relay`):**
   - Query matching enabled endpoints ordered deterministically: `SELECT id FROM webhook_endpoints WHERE tenant_id = ? AND enabled = 1 AND JSON_CONTAINS(events, JSON_QUOTE(?)) ORDER BY id ASC`.
   - For each `endpointId` in ascending order, run `INSERT IGNORE INTO webhook_event_dispatches (endpoint_id, event_id, dispatch_type, status, job_id, created_at, updated_at) VALUES (?, ?, 'fanout', 'pending_enqueue', ?, UTC_TIMESTAMP(3), UTC_TIMESTAMP(3))` with `job_id = webhook-fanout-${endpointId}-${eventId}`.
   - Commit immediately so `pending_enqueue` rows persist even if Redis fails in Step 2. Concurrent outbox relays hit `UNIQUE (endpoint_id, event_id, fanout_marker)` and insert nothing.
3. **Step 2 — Queue Enqueue Loop (Strictly Outside Any DB Transaction):**
   - Select ONLY rows with `event_id = ? AND dispatch_type = 'fanout' AND status = 'pending_enqueue'`. Endpoints already `'queued'`, `'in_progress'`, `'delivered'`, `'failed'`, or `'cancelled'` are **never re-enqueued**, even after BullMQ evicts their finished jobs.
   - For each row: `queue.add("deliver-webhook", { dispatchId: String(row.id), endpointId: row.endpointId, eventId: String(eventId), tenantId, trigger: "fanout" }, { jobId: row.jobId, attempts: 5, backoff: { type: "exponential", delay: 30_000 } })`, then run short update `UPDATE webhook_event_dispatches SET status = 'queued', enqueued_at = UTC_TIMESTAMP(3), updated_at = UTC_TIMESTAMP(3) WHERE id = ? AND status = 'pending_enqueue'`.
   - **Partial Failure:** If Redis fails on endpoint #2 after #1 succeeded, #1 is already `'queued'`, #2 remains `'pending_enqueue'`, listener throws → `outbox_events.published_at` stays `NULL` → next relay tick resumes ONLY #2.
   - **Crash Between `queue.add()` and `UPDATE status = 'queued'`:** When the worker claims `dispatchId`, it immediately transitions `status` from `('pending_enqueue', 'queued') → 'in_progress'` (and then terminal/queued); on retry, if the job is still in BullMQ, `jobId` deduplicates it, and if it already ran, MySQL no longer shows `'pending_enqueue'`.

---

## 6. Strictly Unified Lock Ordering & Concurrent Endpoint Cap (`Q6`, Correction 3)

### 6.1 Single Canonical Lock Order (Zero Contradictions Across All Transactions)
Every transaction touching webhook tables MUST acquire row locks strictly in this global order (with multi-row operations sorted by ascending primary key):

$$\text{1. } \texttt{tenants} \;\longrightarrow\; \text{2. } \texttt{webhook\_endpoints} \;\longrightarrow\; \text{3. } \texttt{webhook\_event\_dispatches} \;\longrightarrow\; \text{4. } \texttt{webhook\_deliveries}$$

| Transaction | Exact Lock Sequence | Deadlock Safety Proof |
| --- | --- | --- |
| **`createWebhook` (10-endpoint cap)** | `tenants` `FOR UPDATE` (1) → `webhook_endpoints` `COUNT(*)` + `INSERT` (2) → `audit_log` | Validates URL/DNS **before** opening TX; serializes concurrent `POST /webhooks` per tenant; 11th request always receives `422 WEBHOOK_LIMIT_REACHED`. |
| **`updateWebhook` (incl. disable)** | `webhook_endpoints` `FOR UPDATE` (2) → `webhook_event_dispatches` `UPDATE` pending→`cancelled` (3) → `webhook_deliveries` `UPDATE` pending→`cancelled` (4) → `audit_log` | Validates new URL/DNS **before** opening TX. Follows `2 → 3 → 4`. |
| **`deleteWebhook`** | `webhook_endpoints` `FOR UPDATE` (2) → read `webhook_event_dispatches.job_id` (3) → `DELETE webhook_endpoints` (cascades 3 & 4) → `audit_log` | Follows `2 → 3 → 4`. |
| **`resendDelivery`** | `webhook_endpoints` `FOR UPDATE` (2) → `webhook_event_dispatches` check idempotency/active + `INSERT` (3) → `webhook_deliveries` verify `deliveryId` & read `nextRetryAt` (4) → `audit_log` | Follows `2 → 3 → 4`. |
| **`fanOutEvent` (Reservation TX)** | Non-locking read of `webhook_endpoints` (`ORDER BY id ASC`) → `INSERT IGNORE INTO webhook_event_dispatches` (3) in ascending `endpoint_id` order | Never acquires `webhook_endpoints FOR UPDATE` after `webhook_event_dispatches`. |
| **`processWebhookDeliveryJob` Phase 1 (Pre-HTTP Claim)** | **`webhook_endpoints` `FOR UPDATE` (2)** → **`webhook_event_dispatches` `FOR UPDATE` (3)** → `webhook_deliveries` `UPDATE` orphaned `in_flight` (if crash recovery) + `MAX(attempt)` + `INSERT` `in_flight` (4) | **Fixes Rev. 3 contradiction:** locks `webhook_endpoints` FIRST, then `webhook_event_dispatches`, then `webhook_deliveries` (`2 → 3 → 4`). |
| **`processWebhookDeliveryJob` Phase 2 (Post-HTTP Finalize)** | **`webhook_endpoints` `FOR UPDATE` (2)** → **`webhook_event_dispatches` `FOR UPDATE` (3)** → `webhook_deliveries` `UPDATE` final outcome (4) | Follows `2 → 3 → 4`. |
| **`reconcileWebhookDispatches` (Sweeper)** | Non-locking candidate scan of `(dispatchId, endpointId)` → per candidate TX: **`webhook_endpoints` `FOR UPDATE` (2)** → **`webhook_event_dispatches` `FOR UPDATE` (3)** → `webhook_deliveries` `UPDATE` (4) | Follows `2 → 3 → 4`. |

- **No Lock Held During Network I/O:** DNS lookups, outbound HTTPS `POST`s, and BullMQ `queue.add()` / `job.remove()` calls ALWAYS execute **outside** all DB transactions.
- **Retention Cascade Safety:** Send log retention (`deleteExpiredBatch`) deletes `send_events`, cascading to `webhook_event_dispatches` and `webhook_deliveries` without locking `webhook_endpoints`; worker Phase 1/2 catches MySQL FK `1452` cleanly and exits without retrying purged events.

---

## 7. Durable Two-Phase Delivery Lifecycle, Crash Recovery & Manual Resend (`Q6`, `Q8`, Corrections 1, 2 & 4)

### 7.1 Two-Phase Pre-HTTP → Post-HTTP Attempt Lifecycle (Correction 2)
To eliminate the crash window where a remote endpoint receives an HTTP `POST` with no attempt record persisted, every delivery executes in 5 strictly ordered steps:

1. **Step A — Fast Non-Locking Pre-Check:** Load `webhook_endpoints` (`id, tenantId, url, secretEnc, enabled`), `webhook_event_dispatches` (`id, status, claimedUntil, jobAttemptsUsed`), and `send_events` + `send_messages`.
   - If dispatch is missing or already terminal (`delivered`, `failed`, `cancelled`), or if `send_events`/`send_messages` is missing or `send_messages.tenant_id !== endpoint.tenant_id`: return cleanly (zero HTTP, zero row).
   - If endpoint is deleted or `enabled === false`: run short locked TX (`2 → 3 → 4`) to mark dispatch `'cancelled'` and clear any pending `webhook_deliveries.next_retry_at = NULL, cancelled_at = COALESCE(cancelled_at, UTC_TIMESTAMP(3))`, then return cleanly (**zero HTTP, zero extra attempt consumed**).
2. **Step B — Lock-Free Delivery-Time DNS/SSRF Check:** Call `validateAndResolveWebhookUrl(endpoint.url, resolver)` **outside any DB transaction**.
   - If SSRF/DNS fails: open short locked TX (`2 → 3 → 4`), verify endpoint exists & URL unchanged, allocate `attempt = MAX(attempt) + 1`, insert `webhook_deliveries` (`outcome = 'failed'`, `status_code = NULL`, `next_retry_at = NULL`), mark `dispatch.status = 'failed'`, commit, and throw BullMQ `UnrecoverableError`.
3. **Step C — Phase 1: Durable Pre-HTTP Claim Transaction (`<5ms`, Lock Order `2 → 3 → 4`):**
   - Lock `webhook_endpoints` (`FOR UPDATE`) → `webhook_event_dispatches` (`FOR UPDATE`).
   - Re-verify `endpoint` exists, `endpoint.enabled === true`, and `endpoint.url === validatedUrl` (if URL changed via concurrent `PATCH`, commit no-op and re-run Step B outside TX; if disabled/deleted, cancel cleanly with zero attempt row!).
   - Evaluate `dispatch.status` using DB UTC clock (`SELECT UTC_TIMESTAMP(3) AS dbNow`):
     - **Terminal (`delivered | failed | cancelled`):** commit no-op and return cleanly.
     - **Concurrently Running (`in_progress` AND `claimed_until > dbNow`):** another live worker holds an unexpired lease; commit no-op and throw a deferred/retryable error without opening any socket or modifying state (prevents overlapping HTTP!).
     - **Interrupted After Crash (`in_progress` AND `claimed_until <= dbNow`):** see §7.2 crash recovery logic (finalizes orphaned `'in_flight'` row to `'interrupted'`; if `job_attempts_used >= 5`, marks dispatch `'failed'` and stops; otherwise proceeds to claim next attempt).
     - **Ready (`pending_enqueue | queued`):** verify `job_attempts_used < 5` (if already `>= 5`, mark `'failed'` and stop).
   - Mint `claimToken = crypto.randomUUID()`, `claimedUntil = dbNow + 60_000ms` (`60s` conservative lease), increment `dispatch.job_attempts_used += 1`, set `dispatch.status = 'in_progress', claim_token = claimToken, claimed_until = claimedUntil`.
   - Allocate `attempt = COALESCE(MAX(attempt), 0) + 1` (protected by approved `UNIQUE (endpoint_id, event_id, attempt)`).
   - **Durably insert `webhook_deliveries` BEFORE sending HTTP:** `(dispatch_id, endpoint_id, event_id, attempt, outcome = 'in_flight', status_code = NULL, next_retry_at = NULL, delivered_at = NULL, cancelled_at = NULL, created_at = dbNow)` → capture `deliveryId = LAST_INSERT_ID()`.
   - Commit Transaction 1!
4. **Step D — Lock-Free Outbound HTTPS `POST` (`<= 10s`):**
   - Guard remaining lease: if `claimedUntil - now < 15_000ms`, abort without sending (never send near lease boundary).
   - Decrypt `secret_enc` transiently in memory, build & sign `${timestamp}.${rawBody}`, and execute IP-pinned `node:https.request` (`port: 443`, `10_000ms` `AbortController` timeout, bounded `4 KiB` response drain, no redirects).
   - **If worker crashes during Step D:** `webhook_deliveries` row (`outcome = 'in_flight'`) is already durably stored in MySQL! Crash recovery (§7.2) transitions it to `'interrupted'`.
5. **Step E — Phase 2: Post-HTTP Finalization Transaction (`<5ms`, Lock Order `2 → 3 → 4`):**
   - Lock `webhook_endpoints` (`FOR UPDATE`) → `webhook_event_dispatches` (`FOR UPDATE`).
   - If endpoint deleted during Step D → commit no-op and return cleanly.
   - **Fencing check:** Verify `dispatch.claim_token === claimToken`; if mismatched, commit no-op and log `webhook_worker_ownership_lost`.
   - Compute final state from `httpResult`, locked `endpoint.enabled`, and `dispatch.job_attempts_used`:
     - **`200..299`:** `webhook_deliveries` → `outcome = 'delivered'`, `status_code`, `delivered_at = dbNow`, `next_retry_at = NULL`; `dispatch` → `status = 'delivered'`, `claim_token = NULL`, `claimed_until = NULL`, `completed_at = dbNow`. Return cleanly.
     - **Non-`2xx`/error & `!endpoint.enabled`:** `webhook_deliveries` → `outcome = 'cancelled'`, `status_code`, `next_retry_at = NULL`, `cancelled_at = dbNow`; `dispatch` → `status = 'cancelled'`, `claim_token = NULL`, `claimed_until = NULL`, `completed_at = dbNow`. Commit and **return cleanly (no retry)**.
     - **Non-`2xx`/error & `endpoint.enabled` & `job_attempts_used < 5`:** `delayMs = 30_000 * 2^(job_attempts_used - 1)` (`30s, 60s, 120s, 240s`); `webhook_deliveries` → `outcome = 'retrying'`, `status_code`, `next_retry_at = dbNow + delayMs`; `dispatch` → `status = 'queued'`, `claim_token = NULL`, `claimed_until = NULL`. Commit and **throw retryable Error** (BullMQ retries at exact exponential backoff).
     - **Non-`2xx`/error & `endpoint.enabled` & `job_attempts_used >= 5`:** `webhook_deliveries` → `outcome = 'failed'`, `status_code`, `next_retry_at = NULL`; `dispatch` → `status = 'failed'`, `claim_token = NULL`, `claimed_until = NULL`, `completed_at = dbNow`. Commit and **throw terminal Error** (5 total attempts exhausted).

### 7.2 Worker Crash Recovery & Maintenance Sweeper (Correction 1)
- **Why `60s` Lease Is Strictly Safe Against Overlapping HTTP:**
  - Every HTTP request is hard-aborted at `10s` (`AbortController` + `req.destroy()`), and the pre-send guard refuses to start if `< 15s` of lease remains. Thus a live worker's HTTP request cannot remain open past `10s` into its `60s` lease (`50s` safety margin; also exceeds BullMQ's `30s` lockDuration).
- **Two Recovery Paths (Zero Permanently Stuck Dispatches):**
  1. **BullMQ Stalled-Job Redelivery (Fast Path):** When a worker crashes, BullMQ re-queues the stalled job after lock expiry. When a worker picks it up after `claimed_until <= dbNow`, Phase 1 (§7.1 Step C) locks `2 → 3 → 4`, transitions the orphaned `'in_flight'` attempt row to `outcome = 'interrupted'` (`status_code = NULL`, `delivered_at = NULL`), and either terminates (`'cancelled'` if disabled / `'failed'` if `job_attempts_used >= 5`) or immediately claims the next attempt (`job_attempts_used + 1`).
  2. **Scheduled Maintenance Sweeper (`reconcileWebhookDispatches` — Safety Net for Lost Redis Jobs):**
     - Runs every `2 minutes` on `QUEUE_NAMES.MAINTENANCE` (`*/2 * * * *` in `src/core/queue/schedules.ts`), single-runner guarded via `withSendSystemLock("send_webhook_reconcile", ...)`.
     - Cursor-paginates candidate dispatches where `(status = 'in_progress' AND claimed_until <= UTC_TIMESTAMP(3))` OR `(status = 'pending_enqueue' AND created_at <= TIMESTAMPADD(SECOND, -60, UTC_TIMESTAMP(3)))`.
     - For each candidate, checks BullMQ job state by `dispatch.job_id`:
       - If BullMQ job is `waiting`, `delayed`, or `active`: skip (BullMQ is actively handling it).
       - Otherwise, opens short locked TX (`2 → 3 → 4`):
         - Re-verifies `status` & `claimed_until <= dbNow` under lock.
         - For expired `in_progress`: marks orphaned `'in_flight'` attempt row `outcome = 'interrupted'`; if `!endpoint.enabled` → marks dispatch `'cancelled'`; if `job_attempts_used >= 5` → marks dispatch `'failed'`; otherwise resets dispatch to `status = 'queued', claim_token = NULL, claimed_until = NULL`, updates `job_id = webhook-recover-${dispatch.id}-${dispatch.job_attempts_used}`, commits, and enqueues the recovery BullMQ job outside the TX with remaining `attempts: 5 - job_attempts_used`!
         - For stale `pending_enqueue`: if `!endpoint.enabled` → marks `'cancelled'`; otherwise enqueues `dispatch.job_id` outside TX and updates `status = 'queued', enqueued_at = UTC_TIMESTAMP(3)`.

### 7.3 Five-Total-Attempt Retry Schedule (`Q6` Confirmed)

| Attempt ($k = \text{job\_attempts\_used}$) | HTTP Result | `webhook_deliveries.outcome` | `status_code` | `delivered_at` | `next_retry_at` | `cancelled_at` |
| --- | --- | --- | --- | --- | --- | --- |
| Any ($1..5$) | In progress on wire | `in_flight` | `NULL` | `NULL` | `NULL` | `NULL` |
| Any ($1..5$) | Worker crashed mid-HTTP | `interrupted` | `NULL` | `NULL` | `NULL` | `NULL` |
| Any ($1..5$) | HTTP `200..299` | `delivered` | `200..299` | `UTC now` | `NULL` | `NULL` |
| $k = 1$ | Non-`2xx` / `3xx` / timeout / net error | `retrying` | code or `NULL` | `NULL` | `now + 30s` | `NULL` |
| $k = 2$ | Non-`2xx` / `3xx` / timeout / net error | `retrying` | code or `NULL` | `NULL` | `now + 60s` | `NULL` |
| $k = 3$ | Non-`2xx` / `3xx` / timeout / net error | `retrying` | code or `NULL` | `NULL` | `now + 120s` | `NULL` |
| $k = 4$ | Non-`2xx` / `3xx` / timeout / net error | `retrying` | code or `NULL` | `NULL` | `now + 240s` | `NULL` |
| $k = 5$ (final) | Non-`2xx` / `3xx` / timeout / net error | `failed` | code or `NULL` | `NULL` | `NULL` | `NULL` |
| Any ($1..5$) | SSRF refused pre-socket | `failed` | `NULL` | `NULL` | `NULL` | `NULL` |
| Any ($1..4$) | Endpoint disabled mid-HTTP or mid-retry | `cancelled` | code or `NULL` | `NULL` | `NULL` | `UTC now` |

### 7.4 Manual Resend — Job ID, `Idempotency-Key` Validation & Confirmed Eligibility Rules (`R3-P2`–`R3-P4`, Correction 4)

- **Independent BullMQ Job ID:** Every manual resend creates a new `webhook_event_dispatches` row (`dispatch_type = 'resend'`) and enqueues with globally unique, collision-free `jobId = webhook-resend-${dispatchId}` (zero colons, completely independent of automatic `webhook-fanout-${endpointId}-${eventId}`).
- **`Idempotency-Key` Header Validation (`R3-P2` Approved Optional — Correction 4):**
  - **Accepted format:** Printable ASCII without whitespace or control chars: `^[\x21-\x7E]{1,128}$` (max length **`128`** characters, matching `VARCHAR(128)`).
  - **Missing header (`undefined`):** Allowed (optional). Stores `idempotency_key = NULL`; active-dispatch `UNIQUE (endpoint_id, event_id, active_key)` under `webhook_endpoints FOR UPDATE` still prevents concurrent duplicate resends.
  - **Present but empty / whitespace-only (`""` or `"   "`):** Rejected with **`422 VALIDATION_FAILED`** (`details: { header: "Idempotency-Key", reason: "empty" }`).
  - **Present but malformed (`> 128` chars, contains whitespace/control/non-ASCII chars, or conflicting repeated headers):** Rejected with **`422 VALIDATION_FAILED`** (`details: { header: "Idempotency-Key", reason: "invalid_format" }`).
  - **Reused with same `(endpoint_id, event_id)`:** Idempotent replay — if `status === 'pending_enqueue'`, idempotently finishes enqueuing `job_id` and updates `status = 'queued'`; returns **`202 { queued: true, dispatchId, jobId, endpointId, eventId, idempotentReplay: true }`**.
  - **Reused with a DIFFERENT `event_id` under the same endpoint:** Rejected with **`422 IDEMPOTENCY_KEY_REUSED`** (`details: { idempotencyKey }`).
  - **Persistence scope:** Persisted in MySQL (`UNIQUE (endpoint_id, idempotency_key)` on `webhook_event_dispatches`) for the lifetime of the dispatch row (removed automatically on `send_events` retention cascade or endpoint delete cascade).
- **Confirmed Resend Eligibility Matrix (evaluated atomically under `webhook_endpoints FOR UPDATE` → `webhook_event_dispatches` → `webhook_deliveries`):**

| Current State | Decision | HTTP Status & Code | Resulting Behavior |
| --- | --- | --- | --- |
| Endpoint missing / foreign tenant | Reject | `404 WEBHOOK_ENDPOINT_NOT_FOUND` | Tenant isolation. |
| Delivery ID missing for endpoint | Reject | `404 WEBHOOK_DELIVERY_NOT_FOUND` | Verifies delivery belongs to endpoint. |
| Endpoint disabled (`enabled = false`) | Reject (`Q8`) | `409 WEBHOOK_ENDPOINT_DISABLED` | Developer must re-enable first. |
| Delivery currently processing (`active dispatch = in_progress`) | Reject | `409 WEBHOOK_DELIVERY_ALREADY_IN_PROGRESS` | Zero overlapping HTTP attempts. |
| Automatic retry pending (`active dispatch IN (pending_enqueue, queued)` with `next_retry_at` / scheduled retry) | Reject (`R3-P3` Option A) | `409 WEBHOOK_DELIVERY_RETRY_PENDING` (`details: { nextRetryAt }`) | Scheduled automatic retry is retained untouched. |
| Previously **failed** (idle) | Allow | `202 Accepted` | New `'resend'` dispatch (`webhook-resend-<id>`), sequential `attempt = MAX + 1`, up to 5 attempts. |
| Previously **cancelled** (idle, endpoint re-enabled) | Allow | `202 Accepted` | New `'resend'` dispatch, sequential `attempt = MAX + 1`. |
| Previously **delivered** (`2xx`, idle) | Allow (`R3-P4` Option A) | `202 Accepted` | New `'resend'` dispatch, sequential `attempt = MAX + 1`; historical `delivered` row preserved. |
| Simultaneous resend requests | Serialized | Same key + same event → `202` replay; no key / different key → 1st `202`, contenders `409 WEBHOOK_DELIVERY_ALREADY_IN_PROGRESS` | Enforced by `webhook_endpoints FOR UPDATE` + `UNIQUE (endpoint_id, event_id, active_key)` + `UNIQUE (endpoint_id, idempotency_key)`. |

### 7.5 Disabled/Deleted Endpoint Cancellation (`Q8` Part 3, `Q11` Confirmed)
- **On `PATCH /webhooks/:id { enabled: false }`:** Under lock order `2 → 3 → 4`, sets `enabled = 0`, marks pending dispatches (`status IN ('pending_enqueue', 'queued')`) as `'cancelled'` (`completed_at = dbNow`), updates pending `webhook_deliveries` (`SET outcome = 'cancelled', next_retry_at = NULL, cancelled_at = dbNow WHERE endpoint_id = ? AND outcome = 'retrying'`), audits `send.webhook.update`, and post-commit best-effort removes those exact BullMQ `job_id`s. Zero extra attempt rows created, zero attempts consumed.
- **On `DELETE /webhooks/:id` (`Q11`):** Under lock order `2 → 3`, reads active `job_id`s, deletes `webhook_endpoints` (`ON DELETE CASCADE` permanently removes all `webhook_deliveries` and `webhook_event_dispatches`), audits `send.webhook.delete`, and post-commit best-effort removes those BullMQ `job_id`s.
- **Delivery Log API Status (`GET /api/v1/send/webhooks/:id/deliveries`):** Exposes `status: outcome` directly (`"in_flight" | "delivered" | "retrying" | "failed" | "cancelled" | "interrupted"`) alongside `id`, `eventId`, `messageId`, `eventType`, `attempt`, `statusCode`, `deliveredAt`, `nextRetryAt`, `cancelledAt`, `createdAt` — never mislabeling a cancelled or interrupted attempt as a failed HTTP delivery.

---

## 8. SSRF, DNS Validation, IP Pinning, TLS & No-Redirect Design (`Q4` Confirmed)

1. **Shared Core Guard (`src/core/security/network-guard.ts`):** Extracted from `src/integrations/imap/network-guard.ts` (IMAP delegates with zero behavior change). Blocks all RFC 6890 non-public IPv4 CIDRs (`0.0.0.0/8`, `10.0.0.0/8`, `100.64.0.0/10`, `127.0.0.0/8`, `169.254.0.0/16`, `172.16.0.0/12`, `192.168.0.0/16`, multicast, broadcast, TEST-NETs) and restricts IPv6 strictly to Global Unicast `2000::/3` minus reserved/documentation blocks and zone IDs (`%`).
2. **URL Validation (`validateAndResolveWebhookUrl`):** Requires `https:`, rejects credentials, requires **port `443` only** (`port === "" || port === "443"`), normalizes hostname, resolves all A/AAAA records via `dns.promises.lookup(host, { all: true, verbatim: true })`, requires **every** resolved IP to pass `isPublicIp()`. Executed on `POST`, `PATCH` (when `url` changes), AND immediately before every delivery attempt.
3. **IP-Pinned Outbound Request (`node:https.request`, No Redirects):** Uses **`node:https.request`** directly (never `fetch`, never unsupported `redirect: "manual"`): custom `lookup` callback returns the validated pinned IP/family (handling both `{ all: true }` and single-address Node callback signatures), `servername` sets TLS SNI + CA verification (`rejectUnauthorized: true`), explicit `Host` header, `10s` `AbortController` timeout, `4 KiB` bounded response drain, and native raw `3xx` return treated as non-`2xx` failure. Injectable `WebhookHttpTransport` + `HostResolver` DI enables real local HTTP server Jest tests with zero production bypass.

---

## 9. Authorization & Tenant-Isolation Matrix (`Q7`, `Q8`, `Q9` Confirmed)

| Surface | Method & Path | Auth | Status Gate | Role / Scope | Validation | Tenant Isolation |
| --- | --- | --- | --- | --- | --- | --- |
| **Dashboard** | `GET /api/v1/send/webhooks` | `requireAuth` | `read-only` | `owner`, `developer` | Query `{ limit?: 1..100, cursor? }` | `WHERE tenant_id = tenantId` |
| **Dashboard** | `POST /api/v1/send/webhooks` | `requireAuth` | `full` | `owner`, `developer` | Body `{ url, events[1..8], enabled? }` | `tenants FOR UPDATE` 10-cap; audit `send.webhook.create` |
| **Dashboard** | `GET /api/v1/send/webhooks/:id` | `requireAuth` | `read-only` | `owner`, `developer` | Params `{ id: uuid }` | `404 WEBHOOK_ENDPOINT_NOT_FOUND` across tenants |
| **Dashboard** | `PATCH /api/v1/send/webhooks/:id` | `requireAuth` | `full` | `owner`, `developer` | Params `{ id }`, Body `{ url?, events?, enabled? }` | `404` across tenants; audit `send.webhook.update` |
| **Dashboard** | `DELETE /api/v1/send/webhooks/:id` | `requireAuth` | `full` | `owner`, `developer` | Params `{ id: uuid }` | `404` across tenants; cascades history (`Q11`); audit `send.webhook.delete` |
| **Dashboard** | `GET /api/v1/send/webhooks/:id/deliveries` | `requireAuth` | `read-only` | `owner`, `developer` | Params `{ id }`, Query `{ limit?: 1..100, cursor? }` | Verifies endpoint ownership → `404`; returns attempts + `status` |
| **Dashboard** | `POST /api/v1/send/webhooks/:id/deliveries/:deliveryId/resend` | `requireAuth` | `full` | `owner`, `developer` | Params `{ id, deliveryId }`, Header `Idempotency-Key?` | Verifies endpoint (`404`), enabled (`409`), delivery (`404`); audit `send.webhook.resend`; `202` |
| **Public API** | `GET /v1/webhooks` | `apiKeyAuth`, `apiKeyRateLimiter` | `read-only` | `full` | Query `{ limit?: 1..100, cursor? }` | `WHERE tenant_id = tenantId` |
| **Public API** | `POST /v1/webhooks` | `apiKeyAuth`, `apiKeyRateLimiter` | `full` | `full` | Body `{ url, events[1..8], enabled? }` | Same service + 10-cap + audit (`actorApiKeyId`) |
| **Public API** | `GET /v1/webhooks/:id` | `apiKeyAuth`, `apiKeyRateLimiter` | `read-only` | `full` | Params `{ id: uuid }` | `404` across tenants |
| **Public API** | `PATCH /v1/webhooks/:id` | `apiKeyAuth`, `apiKeyRateLimiter` | `full` | `full` | Params `{ id }`, Body `{ url?, events?, enabled? }` | `404` across tenants; audit `send.webhook.update` |
| **Public API** | `DELETE /v1/webhooks/:id` | `apiKeyAuth`, `apiKeyRateLimiter` | `full` | `full` | Params `{ id: uuid }` | `404` across tenants; audit `send.webhook.delete` |
| **Public API** | `*/deliveries*` / `*/resend` | **NOT MOUNTED** | — | — | — | Not exposed on `/v1/webhooks` (`Q7`) |

---

## 10. Database Schema, Error Codes, Logging & Testing Summary

- **Schema (`prisma/schema/send.prisma`, `identity.prisma`, `prisma/README.md`, `tenant-scope.ts`):**
  - `webhook_endpoints`: `id`, `tenant_id` (FK `CASCADE`), `url` (`CHECK https://`), `secret_enc`, `events` (`CHECK JSON ARRAY > 0`), `enabled`, `created_at`, `updated_at`.
  - `webhook_event_dispatches` (`PLATFORM_GLOBAL_MODELS`, `R3-P1`): `id`, `endpoint_id` (FK `CASCADE`), `event_id` (FK `CASCADE`), `dispatch_type`, `status`, `job_id` (`UNIQUE`), `idempotency_key` (`UNIQUE (endpoint_id, idempotency_key)`), `claim_token`, `claimed_until`, `job_attempts_used` (`CHECK <= 5`), VIRTUAL `fanout_marker` (`UNIQUE (endpoint_id, event_id, fanout_marker)`), VIRTUAL `active_key` (`UNIQUE (endpoint_id, event_id, active_key)`), `enqueued_at`, `completed_at`, `created_at`, `updated_at`, `CHECK ((status = 'in_progress') = (claim_token IS NOT NULL AND claimed_until IS NOT NULL))`.
  - `webhook_deliveries` (`PLATFORM_GLOBAL_MODELS`, `Q3` + `Q10` + `Q11`): `id`, `dispatch_id` (FK `CASCADE`), `endpoint_id` (FK `CASCADE`), `event_id` (FK `CASCADE`), `attempt` (`CHECK >= 1`), `outcome` (`ENUM('in_flight','delivered','retrying','failed','cancelled','interrupted')`), `status_code` (`CHECK 100..599`), `next_retry_at`, `delivered_at`, `cancelled_at`, `created_at`, `UNIQUE (endpoint_id, event_id, attempt)`, `CHECK (NOT (delivered_at IS NOT NULL AND cancelled_at IS NOT NULL))`.
- **Localized Error Codes (`en`/`ar`):** `WEBHOOK_URL_NOT_ALLOWED` (`422`), `WEBHOOK_ENDPOINT_NOT_FOUND` (`404`), `WEBHOOK_DELIVERY_NOT_FOUND` (`404`), `WEBHOOK_ENDPOINT_DISABLED` (`409`), `WEBHOOK_LIMIT_REACHED` (`422`), `WEBHOOK_DELIVERY_ALREADY_IN_PROGRESS` (`409`), `WEBHOOK_DELIVERY_RETRY_PENDING` (`409`).
- **Pino Log Redaction (`src/core/logger/logger.ts`):** Add `*.secret`, `secretEnc`, `*.secretEnc`, `secret_enc`, `*.secret_enc`, `signingSecret`, `*.signingSecret`, `'req.headers["x-mailreal-signature"]'`.
- **Tests (Stage 2 Offline + Pre-PR Gate Real MySQL):**
  - `network-guard.test.ts`, `webhook.service.test.ts` (real ephemeral local HTTP server: HMAC signing/verification, `500` 5-attempt backoff `30s/60s/120s/240s`, `302` no-redirect, `10s` timeout, Pre-HTTP `in_flight` durability, crashed worker `in_progress` recovery → `interrupted` + no overlapping HTTP while lease active, sweeper recovery of lost Redis jobs, durable fan-out dedupe after BullMQ eviction, partial fan-out resumption, SSRF create/update/delivery DNS-rebinding refusal, event filtering, manual resend independent `webhook-resend-<id>` Job ID + optional `Idempotency-Key` missing/empty/malformed/replay/reused-mismatch + `409 WEBHOOK_DELIVERY_RETRY_PENDING` + `409 WEBHOOK_DELIVERY_ALREADY_IN_PROGRESS` + `409 WEBHOOK_ENDPOINT_DISABLED` + delivered replay + concurrent sequential `attempt` allocation, disable/delete mid-retry & mid-POST cancellation, 10-cap concurrency, secret redaction, cross-tenant `404`), `webhook.routes.test.ts`, and prepared `tests/integration/send/webhooks.integration.test.ts`.
- **Documentation Deliverables (Stage 2):** `AGENT/api/testing/send-webhooks-api.md` (incl. at-least-once guarantee, receiver idempotency on `X-MailReal-Event-Id`, payload privacy note, HMAC examples, resend idempotency), `AGENT/api/testing/api-inventory.md`, `AGENT/project-context/*`, `AGENT/PR/customer-webhooks.md`, `AGENT/features/customer-webhooks/IMPLEMENTATION_REPORT.md`.

---

## 11. Remaining Unresolved Items & Sequenced Stage 2 Order

### 11.1 Genuinely Unresolved Items Before Stage 2
1. **`Q1` — Git Base Branch (STILL PENDING — Hard Blocker):** Blocked until Send Events (`feat/send-events`, uncommitted at `6f89d2b`, Pre-PR Gate **IN PROGRESS — NOT PASSED**) finishes its fixes, passes its Pre-PR Gate, and has an approved final commit.
2. **Approval of Revised `R3-P1` (`webhook_event_dispatches` + Two-Phase `in_flight`/`interrupted` Attempt Durability + `60s` Lease Sweeper):** Review the 4 resolved technical corrections in §§5–7 above and confirm Revision 4.

### 11.2 Sequenced Stage 2 Implementation Order (ONLY After `Q1` Resolved & Explicit Stage 1 Approval)
1. **S1:** Shared `src/core/security/network-guard.ts` + IMAP delegation + Prisma schema (`send.prisma`, `identity.prisma`, `prisma/README.md`, `tenant-scope.ts`) + prepared migration SQL + localized error codes + Pino redaction paths.
2. **S2:** `webhook.schemas.ts`, `webhook.ssrf.ts` (`node:https.request` IP pinning, port `443` only, HMAC signer), `webhook.repository.ts`.
3. **S3:** `webhook.service.ts` (10-cap `FOR UPDATE`, audit logs, durable fan-out, idempotent resend with optional `Idempotency-Key` validation, disable/delete cancellation), `webhook.controller.ts`, `webhook.routes.ts`, router/index wiring.
4. **S4:** Transactional `send.event_created` outbox across all 3 `send_events` insertion paths + `send.events.ts` critical listener + `send.jobs.ts` (`processWebhookDeliveryJob` two-phase + `reconcileWebhookDispatches` sweeper) + `queues.ts` (`30s` backoff, `5` attempts) + `schedules.ts` (`*/2 * * * *`) + `worker.ts` (`QUEUE_NAMES.WEBHOOKS` + maintenance branch).
5. **S5:** Unit/route/local-HTTP-server tests + prepared `tests/integration/send/webhooks.integration.test.ts` + offline checks (`prisma validate`, `check:circular`, `lint`, `typecheck`, `build`, Jest).
6. **S6:** API docs, `project-context`, PR doc, `IMPLEMENTATION_REPORT.md`, and hard stop before Pre-PR Gate / Stage 3.

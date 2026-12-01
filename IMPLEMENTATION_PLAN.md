# Implementation Plan — Customer Webhooks (`customer-webhooks`)

**Status:** **Stage 1 — Under Review (Pending Explicit User Approval & Decision Confirmation — NO implementation, schema edits, migrations, or branch creation authorized yet)**
**Feature Folder:** `AGENT/features/customer-webhooks/`
**Target Modules:** `src/modules/send/webhooks/`, `src/modules/send/send.jobs.ts`, `src/apps/worker.ts`, `src/modules/send/send.router.ts`, `src/modules/send/public-api.router.ts`, `src/core/security/`, `src/core/db/tenant-scope.ts`, `src/core/logger/logger.ts`, `prisma/schema/send.prisma`, `prisma/schema/identity.prisma`

---

## 1. Scope, Requirements, and Acceptance Criteria

### 1.1 Feature Scope
Implement outbound customer webhooks for Mail Real Send so customer applications can register HTTPS webhook endpoints, subscribe to any non-empty subset of the 8 `email.*` lifecycle events (BRD §31), receive HMAC-SHA256 signed POST notifications with automatic retries on failure, inspect every delivery attempt in a paginated delivery log, and trigger manual resends (FR-API-11, UC-06 step 6, Desktop Screen `9.8 Webhooks`).

### 1.2 Functional & Technical Requirements
1. **Webhook Endpoints CRUD (Dashboard & Public API):**
   - **Dashboard (`/api/v1/send/webhooks`):** `GET /`, `GET /:id`, `POST /`, `PATCH /:id` (`url`, `events`, `enabled`), `DELETE /:id` — accessible to `owner` and `developer` roles (BRD §5.1, §26; `requireAuth`, `requireRole("owner", "developer")`, `requireStatus`).
   - **Public Send API (`/v1/webhooks`):** `GET /`, `GET /:id`, `POST /`, `PATCH /:id`, `DELETE /:id` — authenticated via `apiKeyAuth`, `apiKeyRateLimiter`, `requireScope("full")`, `requireStatus` (BRD §31).
2. **Delivery Log & Resend (FR-API-11, Screen `9.8 Webhooks`):**
   - `GET /api/v1/send/webhooks/:id/deliveries` — cursor-paginated list (max `100`, architecture §15) of delivery attempts showing event type, attempt number, HTTP status code, `deliveredAt`, `nextRetryAt`, and attempt timestamp.
   - `POST /api/v1/send/webhooks/:id/deliveries/:deliveryId/resend` — queues the same `(endpoint, event)` pair again as a new job on `QUEUE_NAMES.WEBHOOKS`.
3. **Validation & SSRF Protection (`Schema_Guides/Schema_send`, BRD §31):**
   - `url` must use `https://` strictly and must NOT resolve to localhost, loopback, private, link-local (`169.254.169.254`), multicast, CGNAT, or reserved IPv4/IPv6 ranges after DNS resolution — checked **at create/update time** AND **again immediately before each delivery** (closing DNS-rebinding windows via IP pinning and disabling HTTP redirects).
   - `events` must be a non-empty JSON array containing only the 8 approved BRD §31 event names:
     - `email.sent`
     - `email.delivered`
     - `email.delivery_delayed`
     - `email.bounced`
     - `email.complained`
     - `email.opened`
     - `email.clicked`
     - `email.suppressed`
4. **Signing Secret Lifecycle (Architecture §16, `Schema_Guides/Schema_send`):**
   - Generate a cryptographically random signing secret per endpoint at creation time.
   - Store **only** AES-256-GCM encrypted `secret_enc` (`src/core/security/encryption.ts`).
   - Return plaintext `secret` **exactly once** in the `POST` create response; never return it on `GET`/`PATCH` and never log plaintext or encrypted secrets (`LOG_REDACT_PATHS` in `src/core/logger/logger.ts`).
5. **Event Fan-Out (Architecture §13):**
   - For every newly persisted `send_events` row, find all `enabled = true` `webhook_endpoints` belonging to the message's tenant whose `events` JSON array contains `'email.' + type` (`JSON_CONTAINS`), and enqueue one job per matching `(endpointId, eventId)` onto `QUEUE_NAMES.WEBHOOKS` with a deterministic BullMQ-safe `jobId` (no colons `:`) so the same event is never queued twice to the same endpoint.
   - BullMQ job payloads carry IDs only (`{ endpointId, eventId, tenantId, ... }`), never secrets or message contents.
6. **Webhook Delivery Processor (`send.jobs.ts` + `src/apps/worker.ts`):**
   - Route `QUEUE_NAMES.WEBHOOKS` jobs in `src/apps/worker.ts` (`processJob`) to the new `processWebhookDeliveryJob` processor.
   - Perform the outbound HTTPS `POST` **outside** any database transaction, signed with `X-MailReal-Signature` (HMAC-SHA256 over timestamp + raw request body) plus a timestamp header against replay.
   - Persist one `webhook_deliveries` row per attempt (`attempt`, `status_code`, `next_retry_at` when another attempt is planned, `delivered_at` on `2xx`).
   - Non-`2xx` response, timeout, or network error throws so BullMQ retries up to `5` attempts with exponential backoff (FR-API-11, architecture §13).
7. **Schema, Cascade & Tenant Isolation (`Schema_Guides/Schema_send`, Architecture §11):**
   - Prepare migration adding `webhook_endpoints` and `webhook_deliveries` (`ON DELETE CASCADE` from both `send_events` and `webhook_endpoints` so log retention deleting `send_events` cleans up `webhook_deliveries` automatically).
   - Register `"WebhookDelivery"` in `PLATFORM_GLOBAL_MODELS` (`src/core/db/tenant-scope.ts`) because `webhook_deliveries` has no `tenant_id`; every read/write must scope through the authenticated tenant's `webhook_endpoints` (`404` on cross-tenant access).

### 1.3 Acceptance Criteria
- [ ] An endpoint receives every event it chose, signed with HMAC-SHA256, and the receiver can verify the signature with its secret.
- [ ] Failed deliveries (`5xx`, non-`2xx`, timeout, network error) are retried automatically (exponential backoff, up to 5 attempts) and every attempt appears in the delivery log.
- [ ] Developers (`owner` / `developer`) can resend any delivery from the log and trigger a new delivery attempt.
- [ ] Endpoints pointing to `http://` or to localhost / private / link-local (`10.x`, `127.x`, `169.254.169.254`, etc.) addresses are refused at creation, update, and delivery time.
- [ ] Signing secret is revealed once on creation, encrypted at rest with AES-256-GCM, and never appears in logs.
- [ ] Strict tenant isolation: Tenant B receives `404` on Tenant A's webhook endpoints, delivery logs, and resend attempts.

---

## 2. Review Findings and Relevant BRD / Schema Lesson / Codebase References

### 2.1 BRD v1.8 (`AGENT/foundation/brd_extracted.txt`)
- **FR-API-11 (Mandatory):** Webhooks for every event, signed with HMAC, automatic retries, delivery log, and resend button.
- **§31 Public Send API:** `CRUD /v1/webhooks` (endpoints & subscribed events). Exact 8 webhook event names: `email.sent`, `email.delivered`, `email.delivery_delayed`, `email.bounced`, `email.complained`, `email.opened`, `email.clicked`, `email.suppressed`.
- **UC-06 Step 6:** After permanent bounce suppression, immediately dispatch webhook to customer application.
- **§5.1 & §26 Roles:** `developer` manages API keys, templates, logs, and Webhooks in the Send product only; `owner` has full access. (`admin`, `billing`, `member` do NOT have Send webhook access.)
- **§15 Send Dashboard & Screen `9.8 Webhooks` (`AGENT/foundation/MailReal-Desktop-Complete.html`):**
  - Endpoint table columns: URL (`العنوان`), Events (`الأحداث`), Status (`الحالة`: enabled/disabled), link to delivery log (`السجل`).
  - Delivery log table columns: Event (`الحدث`, e.g. `email.bounced`, `email.delivered`), Attempt (`المحاولة`, e.g. `1`, `3`), Response (`الرد`, e.g. `200`, `500`), Time (`الوقت`, e.g. `10:31:14`, `10:20:50`), Resend button (`إعادة الإرسال`).

### 2.2 Schema Lessons (`AGENT/foundation/schema_lessons.txt`) & Backend Architecture (`AGENT/foundation/architecture.txt`)
- **`webhook_endpoints`:** `id` (uuid PK), `tenant_id` (uuid FK -> `tenants`), `url` (text, `https` only), `secret_enc` (text, AES-256-GCM HMAC key), `events` (`JSON` array in MySQL matched via `JSON_CONTAINS`, non-empty), `enabled` (bool, default `true`).
- **`webhook_deliveries`:** `id` (bigint PK autoincrement), `endpoint_id` (uuid FK -> `webhook_endpoints`), `event_id` (bigint FK -> `send_events` `ON DELETE CASCADE`), `attempt` (int >= 1), `status_code` (int nullable), `next_retry_at` (timestamptz nullable), `delivered_at` (timestamptz nullable). No `tenant_id`.
- **Architecture §13:** `webhooks` queue — *"Deliver events to customer endpoints, signed, with retries; save `webhook_deliveries`; Trigger: New `send_events`; 5 attempts with exponential backoff; job data holds IDs."*
- **Architecture §16:** Secrets in DB encrypted with AES-256-GCM using `ENCRYPTION_KEY` from env (`src/core/security/encryption.ts`), never written to Pino logs.

### 2.3 Actual Codebase Audit Findings
1. **Empty Placeholder Files Confirmed:** `src/modules/send/webhooks/` currently has 5 empty `0`-byte files (`webhook.controller.ts`, `webhook.repository.ts`, `webhook.routes.ts`, `webhook.schemas.ts`, `webhook.service.ts`) and a 3-line placeholder `webhook.service.test.ts`.
2. **Queue Declared, Worker Dispatch Missing:** `QUEUE_NAMES.WEBHOOKS` (`"webhooks"`) is already declared in `src/core/queue/queues.ts:12,53` with `defaultQueueOptions` (`attempts: 5`, exponential backoff `1000ms`), and `src/apps/worker.ts:210` already spawns a `Worker` for every `QUEUE_NAMES` entry, **but `processJob()` (`src/apps/worker.ts:87-194`) has no `else if (queueName === QUEUE_NAMES.WEBHOOKS)` branch** — jobs currently complete as silent no-ops!
3. **Reusable SSRF Guard Already Exists:** `src/integrations/imap/network-guard.ts:1-152` already implements a production-hardened RFC 6890 IPv4 + IPv6 `BlockList`, `isPublicIp()`, `HostResolver`, `systemHostResolver`, and DNS pinning. Rather than duplicating IP CIDR lists inside `src/modules/send/webhooks/`, we should extract the generic IP/DNS check (`isPublicIp`, `HostResolver`, `systemHostResolver`, `normalizeHost`, `resolvePublicAddresses`) into `src/core/security/network-guard.ts` and have both `src/integrations/imap/network-guard.ts` and `src/modules/send/webhooks/` reuse it cleanly (zero behavior change for IMAP).
4. **Current `send_events` Insertion Sites & Missing Return Value:**
   - Currently on `feat/send-emails` (`HEAD c840d06`), `send_events` is written in ONE centralized place: `PrismaEmailRepository.finalizeClaimedMessageWithEvent()` (`src/modules/send/emails/email.repository.ts:799-844`), called from `src/modules/send/send.jobs.ts` on `sent` (lines `287`, `657`) and `suppressed` (line `379`).
   - **Important Gap Found:** `finalizeClaimedMessageWithEvent()` currently returns `Promise<number>` (`affected`), not the auto-generated `send_events.id` (`LAST_INSERT_ID()`). To fan out webhooks reliably for every newly inserted `send_events` row, it must capture `LAST_INSERT_ID()` inside the transaction (and either write a transactional outbox event `send.event_created` or return `{ affected, eventId }`).
   - **Important Branch Prerequisite Found:** `send_events` and `send_messages` exist on branch `feat/send-emails` (`c840d06`), whereas `origin/main` (`31782f4`) does not yet have `send_events` merged. Because `webhook_deliveries.event_id` has a SQL FK `REFERENCES send_events(id) ON DELETE CASCADE`, this feature depends directly on `feat/send-emails` (see `Q1`).
5. **Screen `9.8` Time Column vs. `webhook_deliveries` Schema Conflict Found:**
   - Desktop Screen `9.8 Webhooks` displays a **"الوقت" (Time)** column for failed attempts (`email.delivered | 3 | 500 | 10:20:50`).
   - Schema Lessons lists 7 columns for `webhook_deliveries` (`id`, `endpoint_id`, `event_id`, `attempt`, `status_code`, `next_retry_at`, `delivered_at`) with no `created_at` / `attempted_at` column. On a final failed attempt (attempt 5, `status_code = 500`), BOTH `delivered_at` and `next_retry_at` are `NULL`, leaving no timestamp for Screen `9.8` unless `created_at` is included (see `Q2`).
6. **Existing Error Codes & Redaction Gaps:**
   - `src/core/errors/error-codes.ts:305` currently only defines `WEBHOOK_SIGNATURE_INVALID` (used for inbound webhooks). New localized (`en`/`ar`) error codes are needed for outbound customer webhooks (e.g. `WEBHOOK_URL_NOT_ALLOWED`, `WEBHOOK_ENDPOINT_NOT_FOUND`, `WEBHOOK_DELIVERY_NOT_FOUND`, and optionally `WEBHOOK_LIMIT_REACHED` / `WEBHOOK_ENDPOINT_DISABLED`).
   - `src/core/logger/logger.ts:37-159` already redacts top-level `"secret"`, but does **not** yet redact `"*.secret"`, `"secretEnc"`, `"*.secretEnc"`, `"secret_enc"`, `"*.secret_enc"`, `"signingSecret"`, `"*.signingSecret"`, `'req.headers["x-mailreal-signature"]'`. Adding these to both production and non-production `LOG_REDACT_PATHS` ensures webhook secrets and signatures can never leak in nested objects or HTTP logs.
7. **Routers & Auth Conventions:**
   - `src/modules/send/send.router.ts` mounts `/account`, `/api-keys`, `/domains` under `/api/v1/send`. Mounting `/webhooks` here exposes `/api/v1/send/webhooks`.
   - `src/modules/send/public-api.router.ts` mounts `/emails`, `/domains` under `/v1`. Mounting `/webhooks` here exposes `/v1/webhooks`.
   - Note: `api-key.routes.ts` uses `requireStatus("full")` on all routes including `GET`, whereas `email.routes.ts` and `mail` routes use `requireStatus("read-only")` on `GET` and `requireStatus("full")` on writes (BRD §25). See `Q6`.
   - Note: `src/core/http/pagination.ts` uses `buildPaginatedResult<T extends { id: string }>` (note `webhook_deliveries.id` is `BIGINT`, serialized as string in DTOs so cursor pagination works seamlessly with `id < cursorBigInt ORDER BY id DESC`).

---

## 3. Confirmed Requirements, Proposed Decisions, and Unresolved Questions

### 3.1 Confirmed Requirements (Fixed by Task, BRD, Schema Lessons, Architecture)
- Exact 8 subscribed event names (`email.sent`, `email.delivered`, `email.delivery_delayed`, `email.bounced`, `email.complained`, `email.opened`, `email.clicked`, `email.suppressed`); `events` array must be non-empty.
- HTTPS-only URLs; refuse localhost, private, and link-local addresses (`10.x`, `127.x`, `169.254.169.254`, RFC 6890 IPv4/IPv6) after DNS resolution at create/update AND before every delivery.
- Per-endpoint signing secret encrypted at rest as `secret_enc` with AES-256-GCM (`src/core/security/encryption.ts`), shown once at creation, never logged.
- HMAC-SHA256 signature in `X-MailReal-Signature` over timestamp + raw body, with a replay-protection timestamp header.
- Dashboard routes `/api/v1/send/webhooks` for `owner` and `developer`; Public routes `/v1/webhooks` for `full`-scope API keys.
- `webhook_deliveries` has no `tenant_id`, is added to `PLATFORM_GLOBAL_MODELS`, cascades `ON DELETE CASCADE` from `send_events` and `webhook_endpoints`, records one row per attempt (`attempt >= 1`, `status_code`, `next_retry_at`, `delivered_at`), and is reachable only through tenant-owned `webhook_endpoints` (`404` across tenants).
- BullMQ `QUEUE_NAMES.WEBHOOKS` dispatched in `src/apps/worker.ts`; job data holds IDs only; fixed deduplicating `jobId` per `(endpoint, event)` on fan-out; outbound HTTP `POST` strictly outside any DB transaction; 5 attempts with exponential backoff.

### 3.2 Unresolved Questions & Proposed Decisions (Requires User Confirmation Before Stage 2)

#### **Q1 — Git Base Branch (`feat/send-emails` vs. `main`)**
- **What is unclear:** `send_events` (required by `webhook_deliveries.event_id` FK `ON DELETE CASCADE` and by `finalizeClaimedMessageWithEvent`) exists on branch `feat/send-emails` (`c840d06`), which is pushed to `origin/feat/send-emails` but not yet merged into `origin/main` (`31782f4`).
- **Why it matters:** A migration creating `webhook_deliveries` with `FOREIGN KEY (event_id) REFERENCES send_events(id) ON DELETE CASCADE` cannot be applied or tested cleanly without `send_events` present.
- **Options:**
  - **Option A (Recommended):** Create branch `feat/customer-webhooks` from `feat/send-emails` (so `send_events` and `finalizeClaimedMessageWithEvent` are present immediately; after `feat/send-emails` merges to `main`, PR diff stays clean).
  - **Option B:** Wait until `feat/send-emails` is merged to `main`, then branch `feat/customer-webhooks` from updated `origin/main`.

#### **Q2 — Webhook Payload JSON Shape & Signature Header Format** *(explicitly marked as decision in task)*
- **What is unclear:** Exact JSON body schema and exact `X-MailReal-Signature` + timestamp header syntax.
- **Why it matters:** Becomes a public external developer contract documented in `AGENT/api/testing/` (FR-API-15) and verified by customer HMAC receivers.
- **Options for Payload Shape:**
  - **Option A (Recommended — Resend/Postmark-style envelope with safe metadata):**
    ```json
    {
      "id": "evt_12345",
      "type": "email.bounced",
      "createdAt": "2026-11-30T14:00:00.000Z",
      "data": {
        "messageId": "<uuid>",
        "from": "sender@example.com",
        "to": ["recipient@example.com"],
        "subject": "Welcome",
        "tags": { "campaign": "onboarding" },
        "bounceType": "hard",
        "smtpResponse": "550 5.1.1 User unknown"
      }
    }
    ```
    *(Where `id` is the stringified `send_events.id` or `evt_<id>` — recommend plain string `String(event.id)` for exact correlation with `GET /v1/emails/:id` `events[].id`! Never includes HTML/text/attachments.)*
  - **Option B (Minimal IDs + event fields only):** `{ "id": "<eventId>", "type": "email.bounced", "occurredAt": "...", "messageId": "<uuid>", "bounceType": "hard", "smtpResponse": "..." }`.
- **Options for Signature & Timestamp Headers:**
  - **Option A (Recommended — Stripe/Svix-style dual clarity):**
    - `X-MailReal-Timestamp: <unix_epoch_seconds>`
    - `X-MailReal-Signature: t=<unix_epoch_seconds>,v1=<hex_hmac_sha256>`
    - Signed payload string: `${timestamp}.${rawBody}` using HMAC-SHA256 with the endpoint's plaintext secret.
    - Also include `X-MailReal-Event-Id: <eventId>` and `X-MailReal-Event-Type: email.<type>` as informational headers.
  - **Option B (Raw hex signature header):**
    - `X-MailReal-Timestamp: <unix_epoch_seconds>`
    - `X-MailReal-Signature: <hex_hmac_sha256>` (HMAC-SHA256 over `${timestamp}.${rawBody}`).

#### **Q3 — Timestamp Columns (`created_at` / `updated_at`) on `webhook_endpoints` and `webhook_deliveries`**
- **What is unclear:** Schema Lessons lists 6 columns on `webhook_endpoints` and 7 columns on `webhook_deliveries` without `created_at`/`updated_at`. However, Desktop Screen `9.8 Webhooks` displays a **Time (`الوقت`)** column for failed `500` attempts where `delivered_at` is `NULL` (and `next_retry_at` is `NULL` on attempt 5).
- **Why it matters:** Without `created_at` on `webhook_deliveries`, failed final attempts have no persisted timestamp to display in the delivery log UI; and without `created_at` on `webhook_endpoints`, endpoint listing cannot sort deterministically by creation time.
- **Options:**
  - **Option A (Recommended):** Add `created_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)` and `updated_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)` to `webhook_endpoints`, and `created_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)` to `webhook_deliveries` (matching `api_keys` and `suppressions` conventions).
  - **Option B:** Strictly keep only the exact 6 / 7 Schema Lessons columns (UI time falls back to `deliveredAt ?? nextRetryAt ?? event.occurredAt`).

#### **Q4 — SSRF Policy Details: Allowed HTTPS Ports, Redirects, & DNS-Rebinding Pinning**
- **What is unclear:** Whether `https://` endpoints are restricted strictly to port `443` or may specify any custom HTTPS port (`1..65535`, e.g. `:8443`).
- **Why it matters:** Allowing arbitrary ports increases internal port-scanning surface if an attacker bypasses DNS, while restricting to `443` only may block customers running staging webhooks on `:8443`.
- **Options:**
  - **Option A (Recommended):** Allow `https://` on port `443` (default) ONLY — OR allow `443` and `8443` — always forbid `http://`, credentials in URL (`user:pass@`), redirects (`redirect: "manual"`, treating `3xx` as delivery failure), and always pin the outbound TCP socket to the validated public IP with TLS `servername: host` + `Host` header.
  - **Option B:** Allow `https://` on any valid port `1..65535`, still enforcing DNS public-IP validation, IP pinning, and `redirect: "manual"`.
  - *(Note for Jest tests: Inject a test-only `WebhookHttpTransport` / `HostResolver` via constructor DI in `WebhookService` / `processWebhookDeliveryJob` so Jest tests can hit an ephemeral local `http://127.0.0.1:<port>` test server cleanly while keeping default production SSRF enforcement 100% locked down with zero env-var bypass.)*

#### **Q5 — Event Fan-Out Trigger Mechanism (Transactional Outbox + Critical Listener vs. Direct Post-Commit Enqueue)**
- **What is unclear:** When a `send_events` row is inserted (currently in `email.repository.ts:finalizeClaimedMessageWithEvent` for `sent`/`suppressed`, and later in the `send-events` task for `delivered`/`bounced`/`complained`/`opened`/`clicked`), should webhook fan-out be triggered via `outbox` or direct post-commit call?
- **Why it matters:** If the worker crashes or Redis blips right after `send_events` commits, a direct non-durable post-commit enqueue drops the webhook permanently; a transactional outbox event guarantees at-least-once fan-out (and BullMQ fixed `jobId` makes retries idempotent).
- **Options:**
  - **Option A (Recommended):** Write `outbox.add(tx, "send.event_created", { tenantId, eventId: String(eventId), messageId, eventType })` inside the **same transaction** as `INSERT INTO send_events`, and register a **critical** listener (`eventBus.subscribeCritical("send.event_created", ...)`) in `src/modules/send/send.events.ts` that calls `fanOutWebhookEvent(...)` (which queries matching enabled endpoints via `JSON_CONTAINS` and enqueues `webhooks` jobs with fixed `jobId = webhook-${endpointId}-${eventId}`). Also export `fanOutWebhookEvent` directly for unit tests and direct callers.
  - **Option B:** Direct post-commit call to `fanOutWebhookEvent(...)` right after `finalizeClaimedMessageWithEvent()` (lower latency by avoiding outbox relay polling interval, but not crash-durable across Redis outages).

#### **Q6 — Delivery Timeout, Exponential Backoff Base Delay, & Max Endpoints per Tenant**
- **What is unclear:** Exact numeric defaults for per-attempt HTTP timeout, BullMQ exponential backoff delay, and per-tenant endpoint cap.
- **Why it matters:** Determines `next_retry_at` calculations, worker concurrency throughput, and fan-out DoS bounds.
- **Proposed Defaults (Option A — Recommended):**
  - HTTP request timeout per attempt: **`10_000 ms` (10 seconds)** (abort via `AbortSignal.timeout` / `AbortController`).
  - Retry schedule: **`5` total attempts** (Architecture §13), exponential backoff base delay **`30_000 ms` (30s)** → retries at `+30s, +60s, +120s, +240s` (or use `CONSTANTS.QUEUE.BACKOFF_INITIAL_DELAY_MS = 1000ms` if faster default queue backoff is preferred — please confirm `30s` vs `1s`!).
  - Max endpoints per tenant: **`10`** (reject creation above cap with `422 WEBHOOK_LIMIT_REACHED`; confirm `10`, `20`, or uncapped).
  - Response body reading: drain/discard or cap read to `4 KiB` so a malicious slow/giant webhook receiver cannot OOM the worker.

#### **Q7 — Public `/v1/webhooks` Delivery Log / Resend Parity & `GET` Account Status Gate (`read-only` vs. `full`)**
- **What is unclear:**
  1. Should `GET /v1/webhooks/:id/deliveries` and `POST /v1/webhooks/:id/deliveries/:deliveryId/resend` also be exposed on `/v1/webhooks` (with `apiKeyAuth` + `requireScope("full")`), or only on `/api/v1/send/webhooks`?
  2. Should `GET` endpoints use `requireStatus("read-only")` (matching BRD §25, `GET /v1/emails/:id`, and `mail` routes) while `POST`/`PATCH`/`DELETE` use `requireStatus("full")`?
- **Recommendation:** Expose delivery log & resend on **both** `/api/v1/send/webhooks` and `/v1/webhooks` (thin shared controller/service), and use `requireStatus("read-only")` for `GET` and `requireStatus("full")` for `POST`/`PATCH`/`DELETE`.

#### **Q8 — Manual Resend on Disabled Endpoint & `attempt` Numbering**
- **What is unclear:**
  1. If an endpoint currently has `enabled = false`, should manual `POST .../deliveries/:deliveryId/resend` succeed (explicit developer action) or reject with `409 WEBHOOK_ENDPOINT_DISABLED`?
  2. When a delivery is resent (after e.g. 5 prior failed attempts), should the new delivery rows continue the `attempt` sequence (`6, 7, ...` via `MAX(attempt) + 1` per `(endpoint_id, event_id)`) or restart at `attempt = 1` for the new job?
  3. Should automatic retries on an endpoint that gets disabled (`enabled = false`) mid-retry skip delivery cleanly without throwing (`UnrecoverableError` / no-op)?
- **Recommendation:**
  1. Reject manual resend on a disabled endpoint with `409 WEBHOOK_ENDPOINT_DISABLED` (clear UX, prevents sending to paused/broken endpoints; user re-enables first).
  2. Continue `attempt` sequentially (`prevMaxAttempt + 1` in DB, or `job.attemptsMade + 1` on initial fan-out and `baseAttempt + job.attemptsMade` on resend) so the delivery log timeline never shows duplicate `attempt = 1` rows for the same event.
  3. Skip automatic retry jobs cleanly if the endpoint was deleted or disabled (`enabled = false`) between attempts.

#### **Q9 — Signing Secret Format & Audit Logging**
- **What is unclear:** Exact secret format and whether CRUD/resend actions write `audit_log` rows.
- **Recommendation:**
  - Secret format: `whsec_` + `crypto.randomBytes(32).toString("hex")` (`70` chars total, `256` bits entropy), encrypted via `encrypt()` (`src/core/security/encryption.ts`), shown once on `POST`, never returned on `GET`/`PATCH`.
  - Write `audit_log` rows inside the write transaction (matching `api-key.service.ts:103-116`, with zero secret material): `send.webhook.create`, `send.webhook.update`, `send.webhook.delete`, `send.webhook.resend`.
  - Keep `PATCH` scoped strictly to `{ url?, events?, enabled? }` (no secret rotation endpoint in this task unless requested).

---

## 4. Existing Functionality and Components to Reuse

| Component | Existing File | Reuse Plan |
| --- | --- | --- |
| **SSRF IP BlockList & DNS Guard** | `src/integrations/imap/network-guard.ts` | Extract `isPublicIp`, `HostResolver`, `systemHostResolver`, `normalizeHost` into `src/core/security/network-guard.ts`; keep `imap/network-guard.ts` re-exporting/using it with zero behavior change; build `validateWebhookUrl` / `resolveWebhookTarget` on top. |
| **AES-256-GCM Encryption** | `src/core/security/encryption.ts` | Reuse `encrypt()` / `decrypt()` directly for `webhook_endpoints.secret_enc`. |
| **Pino Log Redaction** | `src/core/logger/logger.ts` | Extend `LOG_REDACT_PATHS` (both prod & dev) with `*.secret`, `secretEnc`, `*.secretEnc`, `secret_enc`, `*.secret_enc`, `signingSecret`, `*.signingSecret`, `'req.headers["x-mailreal-signature"]'`. |
| **BullMQ Queue** | `src/core/queue/queues.ts` | Reuse existing `QUEUE_NAMES.WEBHOOKS` (`getQueue("webhooks")`); tune `webhooks` queue `defaultJobOptions` (5 attempts, confirmed backoff). |
| **Worker Process** | `src/apps/worker.ts` | Add `else if (queueName === QUEUE_NAMES.WEBHOOKS)` branch in `processJob()` calling `processWebhookDeliveryJob(job)`. |
| **Tenant Scope** | `src/core/db/tenant-scope.ts` | Add `"WebhookDelivery"` to `PLATFORM_GLOBAL_MODELS`. |
| **Auth & Validation Middleware** | `src/core/auth/*`, `src/core/http/validate.ts` | Reuse `requireAuth`, `requireRole("owner", "developer")`, `requireStatus`, `apiKeyAuth`, `apiKeyRateLimiter`, `requireScope("full")`, `validate`. |
| **Pagination** | `src/core/http/pagination.ts` | Reuse `parsePagination` / `buildPaginatedResult` (max limit `100`). |
| **Audit Logging** | `src/modules/identity/audit/audit.service.ts` | Reuse `auditService.record(tx, ctx, ...)` inside write transactions (same pattern as `api-key.service.ts`). |
| **Outbox & Event Bus** | `src/core/events/outbox.ts`, `events.ts`, `src/modules/send/send.events.ts` | If `Q5` Option A is confirmed, register `"send.event_created"` in `DomainEvents` and subscribe critically in `registerSendEventListeners()`. |
| **Send Routers** | `src/modules/send/send.router.ts`, `public-api.router.ts` | Mount dashboard `webhookRoutes` at `/webhooks` (under `/api/v1/send`) and public `publicWebhookRoutes` at `/webhooks` (under `/v1`). |

---

## 5. Files / Modules to Create or Modify

### 5.1 New / Populated Files
- `src/core/security/network-guard.ts` (+ `network-guard.test.ts`): Shared RFC 6890 IPv4/IPv6 public-IP classifier (`isPublicIp`), host normalizer, `HostResolver`, and `resolvePublicAddresses` reused by both IMAP and Webhooks.
- `src/modules/send/webhooks/webhook.schemas.ts`:
  - `WEBHOOK_EVENT_TYPES` (`as const` 8 BRD §31 event names) & Zod enum.
  - `createWebhookSchema` (`.strict()`: `{ url, events, enabled? }`), `updateWebhookSchema` (`.strict()`: `{ url?, events?, enabled? }` requiring at least 1 field), `webhookIdParamSchema`, `webhookDeliveryParamsSchema` (`id` UUID, `deliveryId` positive numeric BigInt string), `listWebhooksQuerySchema`, `listWebhookDeliveriesQuerySchema` (`limit <= 100`, `cursor?`).
- `src/modules/send/webhooks/webhook.ssrf.ts`:
  - `validateAndResolveWebhookUrl(rawUrl, resolver)` — validates `https://` scheme, rejects credentials (`username`/`password`), enforces approved port (`Q4`), normalizes host, resolves DNS via `HostResolver`, verifies **every** returned IP passes `isPublicIp()`, and returns `{ normalizedUrl, host, address, port, pathAndQuery }`.
  - `signWebhookPayload(secret, timestampSec, rawBody)` — computes HMAC-SHA256 signature + headers.
  - `sendPinnedWebhookRequest(...)` — executes outbound HTTPS `POST` pinned to the validated `address` (via `node:https` `request` with `lookup` callback returning the pinned IP + `servername: host` for TLS SNI + `Host` header + `AbortSignal` timeout + no automatic redirect following + bounded response drain).
- `src/modules/send/webhooks/webhook.repository.ts`:
  - `PrismaWebhookRepository` (with interface `WebhookRepository` for clean unit testing):
    - `createEndpoint`, `findEndpointByIdForTenant`, `listEndpointsForTenant`, `countEndpointsForTenant`, `updateEndpointForTenant`, `deleteEndpointForTenant`.
    - `findMatchingEnabledEndpoints(tenantId, fullEventName)` using parameterized `Prisma.sql` with `JSON_CONTAINS(events, JSON_QUOTE(${fullEventName}))` and `enabled = 1`.
    - `findEndpointById(endpointId)` & `findEventWithMessageForDelivery(eventId)` (joins/loads `send_events` + `send_messages` metadata scoped to `endpoint.tenantId` — cross-tenant mismatch returns `null`).
    - `recordDeliveryAttempt(input)` (`INSERT INTO webhook_deliveries ...`).
    - `getMaxAttemptForEndpointEvent(endpointId, eventId)`.
    - `listDeliveriesForEndpoint(tenantId, endpointId, { limit, cursor })` (verifies endpoint ownership first, joins `send_events` for `eventType`, ordered `id DESC`, cursor `id < cursorId`).
    - `findDeliveryForResend(tenantId, endpointId, deliveryId)` (verifies endpoint belongs to `tenantId`, returns `{ endpoint, eventId, eventType, maxAttempt }`).
- `src/modules/send/webhooks/webhook.service.ts`:
  - `WebhookService` (injectable `repo`, `resolver`, `transport`, `audit`, `now`, `queue`):
    - `createWebhook`, `listWebhooks`, `getWebhook`, `updateWebhook`, `deleteWebhook`, `listDeliveries`, `resendDelivery`, `fanOutEvent`.
- `src/modules/send/webhooks/webhook.controller.ts`: Thin Express handlers delegating to `webhookService` (`201`, `200`, `202` on resend).
- `src/modules/send/webhooks/webhook.routes.ts`: Exports both `webhookRoutes` (dashboard: `requireAuth`, `requireRole("owner", "developer")`, `requireStatus`) and `publicWebhookRoutes` (API key: `apiKeyAuth`, `apiKeyRateLimiter`, `requireScope("full")`, `requireStatus`).
- `src/modules/send/webhooks/webhook.service.test.ts`: Comprehensive unit + real local HTTP server delivery/HMAC/retry/SSRF/resend/redaction/isolation tests.
- `src/modules/send/webhooks/webhook.routes.test.ts`: Route auth, role (`owner`/`developer` vs `admin`/`member`), scope (`full` vs `send_only`), status, `.strict()` validation, and bilingual error tests.
- `prisma/migrations/<timestamp>_send_webhooks/migration.sql`: Additive SQL migration (**prepared only in Stage 2 — never applied until Pre-PR Gate**).

### 5.2 Modified Existing Files
- `prisma/schema/send.prisma`: Add `WebhookEndpoint` & `WebhookDelivery` models + inverse relation on `SendEvent`.
- `prisma/schema/identity.prisma`: Add `webhookEndpoints WebhookEndpoint[]` inverse relation on `Tenant`.
- `prisma/README.md`: Document custom `CHECK` constraints and `JSON_CONTAINS` / `ON DELETE CASCADE` rules for `webhook_endpoints` & `webhook_deliveries`.
- `src/integrations/imap/network-guard.ts`: Delegate shared `isPublicIp` / `HostResolver` / `systemHostResolver` to `src/core/security/network-guard.ts` (zero behavior change).
- `src/core/db/tenant-scope.ts`: Add `"WebhookDelivery"` to `PLATFORM_GLOBAL_MODELS`.
- `src/core/logger/logger.ts` (+ `logger.redaction.test.ts`): Add webhook secret/signature redaction paths.
- `src/core/errors/error-codes.ts`, `messages.en.ts`, `messages.ar.ts`: Add localized webhook error codes (`WEBHOOK_URL_NOT_ALLOWED`, `WEBHOOK_ENDPOINT_NOT_FOUND`, `WEBHOOK_DELIVERY_NOT_FOUND`, `WEBHOOK_ENDPOINT_DISABLED`, `WEBHOOK_LIMIT_REACHED`).
- `src/core/queue/queues.ts`: Configure `QUEUE_NAMES.WEBHOOKS` retry/backoff options (`attempts: 5`, exponential backoff per `Q6`).
- `src/core/events/events.ts` *(if `Q5` Option A confirmed)*: Add `"send.event_created"` event contract.
- `src/modules/send/emails/email.repository.ts`: Capture `LAST_INSERT_ID()` on `INSERT INTO send_events` inside `finalizeClaimedMessageWithEvent` and emit `outbox.add(tx, "send.event_created", ...)` (or return `eventId`).
- `src/modules/send/send.events.ts`: Register critical listener for `"send.event_created"` -> `webhookService.fanOutEvent(...)` (if `Q5` Option A).
- `src/modules/send/send.jobs.ts`: Add `processWebhookDeliveryJob(job, deps)` + `WEBHOOK_DELIVERY_JOB_NAME`.
- `src/modules/send/send.router.ts` & `public-api.router.ts` & `index.ts`: Mount and export webhook routes/service/jobs.
- `src/apps/worker.ts`: Add `else if (queueName === QUEUE_NAMES.WEBHOOKS) { await processWebhookDeliveryJob(job); }` in `processJob()`.
- `tests/setup/jest-env.ts`: Add mock `webhookEndpoint` / `webhookDelivery` models if needed for mocked tests.

---

## 6. Integrations and Dependencies

- **Acyclic Dependency Graph (`npm run check:circular` = `0` cycles):**
  - `src/modules/send/webhooks/*` imports ONLY from `src/core/*` (`db`, `auth`, `http`, `errors`, `logger`, `queue`, `security`, `context`) and `src/modules/identity/audit/audit.service.js` (same pattern already used by `src/modules/send/api-keys/api-key.service.ts:6-9` with 0 cycles).
  - `src/modules/send/send.jobs.ts` imports `webhookRepository` / `webhook.ssrf.ts` from `./webhooks/*`; `webhooks/*` never imports `send.jobs.ts` or `email.service.ts`.
  - `src/integrations/imap/network-guard.ts` and `src/modules/send/webhooks/webhook.ssrf.ts` both depend downward on `src/core/security/network-guard.ts`.
  - Zero new npm dependencies required (uses built-in `node:crypto`, `node:dns/promises`, `node:net`, `node:https`, `node:http`).

---

## 7. Database and Prisma Schema Changes

### 7.1 Prisma Models (`prisma/schema/send.prisma`)
```prisma
model WebhookEndpoint {
  id         String            @id @default(uuid()) @db.Char(36)
  tenantId   String            @map("tenant_id") @db.Char(36)
  url        String            @db.Text
  secretEnc  String            @map("secret_enc") @db.Text
  events     Json
  enabled    Boolean           @default(true)
  createdAt  DateTime          @default(now()) @map("created_at") @db.DateTime(3) // subject to Q3
  updatedAt  DateTime          @updatedAt @map("updated_at") @db.DateTime(3)      // subject to Q3
  tenant     Tenant            @relation(fields: [tenantId], references: [id], onDelete: Cascade)
  deliveries WebhookDelivery[]

  @@index([tenantId, enabled], map: "webhook_endpoints_tenant_id_enabled_idx")
  @@map("webhook_endpoints")
}

/// Global child delivery log (no tenant_id; always reached via tenant-scoped
/// webhook_endpoints). Cascades ON DELETE from both webhook_endpoints and send_events.
model WebhookDelivery {
  id          BigInt          @id @default(autoincrement())
  endpointId  String          @map("endpoint_id") @db.Char(36)
  eventId     BigInt          @map("event_id")
  attempt     Int
  statusCode  Int?            @map("status_code")
  nextRetryAt DateTime?       @map("next_retry_at") @db.DateTime(3)
  deliveredAt DateTime?       @map("delivered_at") @db.DateTime(3)
  createdAt   DateTime        @default(now()) @map("created_at") @db.DateTime(3) // subject to Q3
  endpoint    WebhookEndpoint @relation(fields: [endpointId], references: [id], onDelete: Cascade)
  event       SendEvent       @relation(fields: [eventId], references: [id], onDelete: Cascade)

  @@index([endpointId, id], map: "webhook_deliveries_endpoint_id_id_idx")
  @@index([endpointId, eventId, attempt], map: "webhook_deliveries_endpoint_event_attempt_idx")
  @@index([eventId], map: "webhook_deliveries_event_id_idx")
  @@map("webhook_deliveries")
}
```

### 7.2 Custom SQL Migration Rules (`MySQL 8.0.16+`, `utf8mb4_0900_ai_ci`)
- `webhook_endpoints`:
  - `CONSTRAINT webhook_endpoints_url_https_chk CHECK (LOWER(LEFT(url, 8)) = 'https://')`
  - `CONSTRAINT webhook_endpoints_events_nonempty_chk CHECK (JSON_TYPE(events) = 'ARRAY' AND JSON_LENGTH(events) > 0)`
  - `FOREIGN KEY (tenant_id) REFERENCES tenants(id) ON DELETE CASCADE`
- `webhook_deliveries`:
  - `CONSTRAINT webhook_deliveries_attempt_chk CHECK (attempt >= 1)`
  - `CONSTRAINT webhook_deliveries_status_code_chk CHECK (status_code IS NULL OR (status_code >= 100 AND status_code <= 599))`
  - `FOREIGN KEY (endpoint_id) REFERENCES webhook_endpoints(id) ON DELETE CASCADE`
  - `FOREIGN KEY (event_id) REFERENCES send_events(id) ON DELETE CASCADE`
- **No DB commands during Stage 1 or Stage 2:** Migration SQL is authored only; `prisma migrate deploy` and `prisma generate` run only in an explicitly authorized Pre-PR Verification Gate.

---

## 8. API Endpoints and Validation Changes

### 8.1 Dashboard Endpoints (`/api/v1/send/webhooks`)
Auth: `requireAuth` + `requireRole("owner", "developer")` + `requireStatus` (`read-only` on `GET`, `full` on writes per `Q7`).

| Method | Path | Request Validation (`.strict()`) | Success Response |
| --- | --- | --- | --- |
| `GET` | `/api/v1/send/webhooks` | Query: `{ limit?: 1..100, cursor?: uuid }` | `200 { items: WebhookEndpointDto[], nextCursor }` |
| `POST` | `/api/v1/send/webhooks` | Body: `{ url: string, events: WebhookEventType[1..8], enabled?: boolean }` | `201 { id, url, events, enabled, secret, createdAt, updatedAt }` *(secret returned ONCE)* |
| `GET` | `/api/v1/send/webhooks/:id` | Params: `{ id: uuid }` | `200 { id, url, events, enabled, createdAt, updatedAt }` *(no secret)* |
| `PATCH` | `/api/v1/send/webhooks/:id` | Params: `{ id: uuid }`, Body: `{ url?, events?, enabled? }` (min 1 field) | `200 { id, url, events, enabled, createdAt, updatedAt }` *(no secret)* |
| `DELETE` | `/api/v1/send/webhooks/:id` | Params: `{ id: uuid }` | `200 { id, deleted: true }` (or `204` — match Send module `200` convention like `api-key.controller.ts` / `send-domain`) |
| `GET` | `/api/v1/send/webhooks/:id/deliveries` | Params: `{ id: uuid }`, Query: `{ limit?: 1..100, cursor?: numericBigIntString }` | `200 { items: WebhookDeliveryDto[], nextCursor }` (`id`, `eventId`, `messageId`, `eventType`, `attempt`, `statusCode`, `deliveredAt`, `nextRetryAt`, `createdAt`) |
| `POST` | `/api/v1/send/webhooks/:id/deliveries/:deliveryId/resend` | Params: `{ id: uuid, deliveryId: numericBigIntString }` | `202 { queued: true, jobId, endpointId, eventId }` |

### 8.2 Public API Endpoints (`/v1/webhooks`)
Auth: `apiKeyAuth` + `apiKeyRateLimiter` + `requireScope("full")` + `requireStatus`.
- Exposes `GET /`, `POST /`, `GET /:id`, `PATCH /:id`, `DELETE /:id` (and `GET /:id/deliveries`, `POST /:id/deliveries/:deliveryId/resend` if `Q7` confirmed) via the exact same schemas, controller, and service.

### 8.3 Validation Details
- `events`: Zod array of `z.enum(WEBHOOK_EVENT_TYPES)`, `.min(1)`, deduplicated (reject duplicates or normalize uniquely — recommend deduplicating cleanly after validating every element is one of the 8 names, rejecting empty arrays with `422 VALIDATION_FAILED`).
- `url`: `z.string().trim().min(1).max(2048)` followed by `validateAndResolveWebhookUrl()` in service (returns `422 WEBHOOK_URL_NOT_ALLOWED` with safe reason code `scheme_not_https | credentials_not_allowed | port_not_allowed | invalid_host | unresolvable | private_address` — never leaking internal DNS answers).

---

## 9. Authentication, Authorization, Security, and Tenant Isolation

- **Dashboard RBAC (BRD §5.1, §26):** Strictly `owner` and `developer` only (`admin`, `billing`, `member` → `403 FORBIDDEN`).
- **Public API Scope (BRD §31):** Strictly `full` API keys (`send_only` → `403 INSUFFICIENT_SCOPE`; user JWT → `401 API_KEY_INVALID`).
- **Tenant Isolation (Architecture §11):**
  - Every endpoint query predicates `WHERE tenant_id = :tenantId AND id = :id`.
  - `webhook_deliveries` has no `tenant_id`; every delivery query first verifies `webhook_endpoints.tenant_id = :tenantId` (or inner-joins `webhook_endpoints` with `tenant_id = :tenantId`), returning `404` (`WEBHOOK_ENDPOINT_NOT_FOUND` / `WEBHOOK_DELIVERY_NOT_FOUND`) whenever another tenant's ID is requested.
  - Inside `processWebhookDeliveryJob`, verify `send_messages.tenant_id === webhook_endpoints.tenant_id` before signing or sending any payload (defense-in-depth against corrupted job data).
- **SSRF & DNS-Rebinding Mitigation:**
  - Validate `https://` + DNS resolution (`lookup(..., { all: true, verbatim: true })`) + verify **every** resolved A/AAAA IP is public via shared `isPublicIp()`.
  - Re-run DNS + `isPublicIp()` immediately before **every** delivery attempt (not just on create/update).
  - Pin the outbound TCP socket to the validated IP while preserving TLS SNI (`servername: host`) and `Host` header, and set `redirect: "manual"` (never follow `3xx` redirects).
- **Secret Protection:**
  - `secret_enc` encrypted via AES-256-GCM (`encrypt()`).
  - Decrypted only transiently in memory inside `processWebhookDeliveryJob` right before computing HMAC-SHA256.
  - Added to Pino `LOG_REDACT_PATHS` (`secret`, `*.secret`, `secretEnc`, `*.secretEnc`, `secret_enc`, `*.secret_enc`, `signingSecret`, `*.signingSecret`, `'req.headers["x-mailreal-signature"]'`). Never placed in BullMQ job data, audit logs, or error messages.

---

## 10. Concurrency Risks, Invariants, Locking, Constraints, and Retry Strategy

| Shared Resource / Invariant | Possible Race Condition | Protection & Locking | Retries / Idempotency |
| --- | --- | --- | --- |
| **Fan-Out Deduplication** (one delivery job per `(endpoint, event)`) | Outbox relay or caller retries fan-out for the same `send_events.id` | Deterministic BullMQ `jobId = webhook-${endpointId}-${eventId}` (hyphenated, zero `:`); BullMQ deduplicates existing waiting/active/delayed/completed jobs with identical `jobId`. | 100% idempotent on repeat fan-out. |
| **Outbound HTTP POST vs. DB Locks** | Holding InnoDB locks during a slow 10s customer HTTP response starves DB connection pool | Zero DB locks held during HTTP `POST`: Step 1 short read (load endpoint + event + message metadata); Step 2 DNS/SSRF check + decrypt + sign + HTTP `POST` **outside any transaction**; Step 3 short `INSERT INTO webhook_deliveries`. | Safe under concurrent workers (`concurrency: 5`). |
| **Concurrent Endpoint Deletion or Disable Mid-Delivery** | Developer deletes or disables endpoint while a retry job is waiting or in flight | Processor checks endpoint existence & `enabled` before POST; if deleted/disabled, exits cleanly without throwing (`UnrecoverableError` / return). If deleted *during* POST, `INSERT INTO webhook_deliveries` catches MySQL FK error `1452` (`ER_NO_REFERENCED_ROW_2`) and exits cleanly rather than retrying forever. | Safe under concurrent `DELETE` / `PATCH`. |
| **Concurrent Retention Cascade (`send_events` deleted)** | Log retention deletes `send_events` row while a retry job is in flight | `ON DELETE CASCADE` deletes existing `webhook_deliveries`; in-flight worker checks event existence before POST and catches FK `1452` on insert, exiting cleanly. | Safe; never retries deliveries for purged events. |
| **Endpoint Cap Enforcement (if `Q6` cap enabled)** | Two parallel `POST /webhooks` exceed per-tenant max endpoints | Lock `tenants` row (`SELECT id FROM tenants WHERE id = ? FOR UPDATE`) inside `createWebhook` transaction before `COUNT(*)` + `INSERT` (respecting existing `L1..L8` hierarchy, no nested cross-module locks). | No phantom overflow. |
| **Retry & `next_retry_at` Consistency** | Failed attempt needs accurate `next_retry_at` and automatic retry | On non-`2xx`, timeout, or network error: if `attemptIndex < maxAttempts`, compute exact BullMQ exponential delay `baseDelay * 2^(attemptIndex - 1)` and store `next_retry_at = now + delay`, then **throw** so BullMQ schedules the retry. On final attempt (`attemptIndex >= maxAttempts`), store `next_retry_at = NULL`, `delivered_at = NULL`, and throw (marks job failed in BullMQ). On SSRF refusal at delivery time, record attempt with `status_code = NULL`, `next_retry_at = NULL`, and throw `UnrecoverableError` (or retry — recommend `UnrecoverableError` to avoid hammering internal targets!). | Exact 1 `webhook_deliveries` row per attempt. |

---

## 11. Error Handling, Logging, and Background-Job Behavior

- **New Bilingual Error Codes (`src/core/errors/error-codes.ts`, `messages.en.ts`, `messages.ar.ts`):**
  - `WEBHOOK_URL_NOT_ALLOWED` (`422`) — URL is not HTTPS or resolves to a disallowed/private/unresolvable host.
  - `WEBHOOK_ENDPOINT_NOT_FOUND` (`404`) — Endpoint does not exist or belongs to another tenant.
  - `WEBHOOK_DELIVERY_NOT_FOUND` (`404`) — Delivery attempt does not exist for that endpoint/tenant.
  - `WEBHOOK_ENDPOINT_DISABLED` (`409`) — Endpoint is disabled (if `Q8` Option A confirmed).
  - `WEBHOOK_LIMIT_REACHED` (`422`) — Tenant reached maximum webhook endpoints (if `Q6` cap confirmed).
- **Structured Logging:**
  - Log `webhook_delivery_succeeded` (`endpointId`, `eventId`, `attempt`, `statusCode`, `durationMs`) and `webhook_delivery_failed` (`endpointId`, `eventId`, `attempt`, `statusCode`, `errorCode`, `willRetry`, `nextRetryAt`) — NEVER log `secret`, `secretEnc`, `X-MailReal-Signature`, or full response body.
- **Worker Dispatch (`src/apps/worker.ts`):**
  - Add `else if (queueName === QUEUE_NAMES.WEBHOOKS) { await processWebhookDeliveryJob(job); }` inside `processJob()`.
  - Job payload shape (IDs only): `{ endpointId: string; eventId: string; tenantId: string; isResend?: boolean; baseAttempt?: number }`.

---

## 12. Automated Testing Strategy

### 12.1 Unit & Component Tests (Executed Offline in Stage 2)
1. **`src/core/security/network-guard.test.ts`:** IPv4/IPv6 RFC 6890 private/loopback/link-local (`127.0.0.1`, `10.0.0.1`, `169.254.169.254`, `172.16.0.1`, `192.168.1.1`, `::1`, `fc00::1`, `fe80::1`, `::ffff:127.0.0.1`) refused; public IPv4/IPv6 accepted; mixed public+private DNS answer refused (T1).
2. **`src/modules/send/webhooks/webhook.service.test.ts` (with real ephemeral local HTTP server inside Jest + DI transport/resolver):**
   - **Delivered event → signed POST:** Receiver receives `POST`, verifies `X-MailReal-Signature` & `X-MailReal-Timestamp` with endpoint's `secret` (`crypto.timingSafeEqual`), and `webhook_deliveries` records `attempt: 1`, `status_code: 200`, `delivered_at != null`, `next_retry_at: null`.
   - **500 failure & automatic retry:** Receiver returns `500` on attempts 1–2 and `200` on attempt 3 → processor throws on 1–2 (storing `status_code: 500`, `next_retry_at != null`, `delivered_at: null`), succeeds on 3 → 3 `webhook_deliveries` rows recorded (one per attempt); final 5th failure stores `next_retry_at: null`.
   - **Deduplication:** Calling fan-out twice for the same `(endpointId, eventId)` produces one BullMQ job with fixed `jobId = webhook-${endpointId}-${eventId}` (zero colons).
   - **SSRF enforcement (create, update, AND delivery time):** `http://example.com/hook`, `https://localhost/hook`, `https://10.0.0.1/hook`, `https://169.254.169.254/latest/meta-data`, and a hostname whose DNS resolves to `10.0.0.1` are all refused (`WEBHOOK_URL_NOT_ALLOWED`); DNS rebinding to `10.0.0.1` at delivery time is refused and never opens a socket.
   - **Event filtering:** Endpoint subscribed only to `["email.bounced"]` receives zero jobs/calls for `email.delivered`.
   - **Resend:** `resendDelivery` queues a new job with unique `jobId` and produces a new delivery attempt against the local HTTP server.
   - **Secret redaction:** Capture Pino log stream during create, delivery, and failure; assert plaintext `secret` and `secretEnc` NEVER appear anywhere in logged output.
   - **Tenant isolation:** Tenant B gets `404` on Tenant A's `GET /:id`, `PATCH /:id`, `DELETE /:id`, `GET /:id/deliveries`, and `POST /:id/deliveries/:deliveryId/resend`.
3. **`src/modules/send/webhooks/webhook.routes.test.ts`:** Dashboard RBAC (`owner`/`developer` allowed, `admin`/`member` `403`), Public `/v1/webhooks` (`full` API key allowed, `send_only` `403`, JWT `401`), `.strict()` schema rejection, empty `events` / invalid event name `422`, bilingual `ar`/`en` error messages.
4. **Regression tests:** `src/core/logger/logger.redaction.test.ts`, `src/integrations/imap/network-guard.test.ts` (if present), `src/modules/send/send.jobs.test.ts`, `src/modules/send/emails/email.repository.test.ts`.

### 12.2 Real MySQL Integration Tests (Authored in Stage 2; Executed ONLY in Separate Pre-PR Verification Gate)
- `tests/integration/send/webhooks.integration.test.ts` (run under `npm run test:integration:real` during Pre-PR Gate):
  - Verifies MySQL `8.0.16+` `CHECK` constraints (`url` HTTPS-only, `events` non-empty JSON array, `attempt >= 1`).
  - Verifies `JSON_CONTAINS(events, JSON_QUOTE(...))` fan-out matching on real MySQL InnoDB.
  - Verifies `ON DELETE CASCADE`: deleting a `send_events` row automatically cascades and deletes its `webhook_deliveries` rows; deleting a `webhook_endpoints` row cascades its deliveries.

---

## 13. Documentation Deliverables (Stage 2)

1. `AGENT/api/testing/send-webhooks-api.md` — Complete Arabic/English-ready endpoint reference (dashboard `/api/v1/send/webhooks` + public `/v1/webhooks`), HMAC signature verification algorithm & code examples (`Node.js` / `PHP`), payload schema, headers, retry policy, and error envelopes (FR-API-15).
2. `AGENT/api/testing/api-inventory.md` — Register new dashboard & public webhook endpoints.
3. `AGENT/project-context/` updates: `API_ARCHITECTURE.md`, `DATABASE_ARCHITECTURE.md`, `BACKGROUND_JOBS_AND_EVENTS.md`, `AUTHENTICATION_AND_SECURITY.md`, `MODULE_CATALOG.md`, `KNOWN_LIMITATIONS_AND_RISKS.md`.
4. `AGENT/PR/customer-webhooks.md` — Full PR description following `.agents/rules/pr-and-report-templates.md`.
5. `AGENT/features/customer-webhooks/IMPLEMENTATION_REPORT.md` — Detailed implementation report + mandatory history sections.

---

## 14. Implementation Order and Dependencies (After Explicit Stage 1 Approval)

1. **S1 — Shared SSRF Guard & Schema/Migration Preparation:**
   - Extract `src/core/security/network-guard.ts` and update `src/integrations/imap/network-guard.ts`.
   - Update `prisma/schema/send.prisma`, `prisma/schema/identity.prisma`, `prisma/README.md`, `src/core/db/tenant-scope.ts`, and author `prisma/migrations/<ts>_send_webhooks/migration.sql` (prepared only).
   - Add localized error codes (`error-codes.ts`, `messages.en.ts`, `messages.ar.ts`) and Pino redaction paths (`logger.ts`).
2. **S2 — Webhook Schemas, SSRF/HMAC Utilities & Repository:**
   - Implement `webhook.schemas.ts`, `webhook.ssrf.ts`, and `webhook.repository.ts`.
3. **S3 — Webhook Service, Controller & Routers:**
   - Implement `webhook.service.ts`, `webhook.controller.ts`, `webhook.routes.ts`, and mount on `send.router.ts`, `public-api.router.ts`, and `send/index.ts`.
4. **S4 — Event Fan-Out & Worker Queue Wiring:**
   - Update `email.repository.ts:finalizeClaimedMessageWithEvent` (capture `LAST_INSERT_ID()` + outbox/fan-out per `Q5`), `send.events.ts`, `send.jobs.ts` (`processWebhookDeliveryJob`), `core/queue/queues.ts`, and `src/apps/worker.ts` (`QUEUE_NAMES.WEBHOOKS` branch).
5. **S5 — Automated Tests & Offline Verification:**
   - Implement `network-guard.test.ts`, `webhook.service.test.ts` (with local HTTP server), `webhook.routes.test.ts`, and author `tests/integration/send/webhooks.integration.test.ts`.
   - Run `npx prisma validate`, `npm run check:circular`, `npm run lint`, `npm run typecheck`, targeted Jest suites, and `npm run test:integration`.
6. **S6 — Documentation & Stage 2 Stop:**
   - Author API docs, update `AGENT/project-context/*`, create `AGENT/PR/customer-webhooks.md` and `AGENT/features/customer-webhooks/IMPLEMENTATION_REPORT.md`, and STOP before Pre-PR Verification Gate / Stage 3.
7. **Subsequent Separate Gates (Never Auto-Executed):**
   - **Pre-PR Verification Gate** (separate explicit approval): `npx prisma migrate deploy`, `npx prisma generate`, `npm run test:integration:real`.
   - **Stage 3** (separate explicit approval + exact commit message): `git commit` & `git push`.
   - **Stage 4** (optional, separate explicit approval): Live HTTP E2E testing.

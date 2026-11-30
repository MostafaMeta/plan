# Implementation Report — Send Emails (`feat/send-emails`)

**Feature:** Public Outbound Send API (`/v1/emails*`), Quota Reconciliation (`PQ-2`), Encrypted Payload Store, & Delivery Worker
**Branch:** `feat/send-emails` (branched from fetched `origin/main` at `c71ffca`)
**Plan Reference:** `AGENT/features/send-emails/IMPLEMENTATION_PLAN.md` (Rev. 7 — approved Stage 1 + Stage 2)
**Status:** **Stage 2 Implementation & Offline Final Audit Complete** — Stopped cleanly before the **Pre-PR / Stage 4 Gate** (`npx prisma migrate deploy`, `npx prisma generate`, `npm run test:integration:real`), **Stage 3** (`git commit`, `git push`), and optional **Stage 4** live HTTP E2E per Rev. 7 §J.0. Zero prohibited commands executed.

---

## 1. Feature Overview

Implemented the end-to-end transactional email sending subsystem (`POST /v1/emails`, `POST /v1/emails/batch`, `GET /v1/emails/:id`, `DELETE /v1/emails/:id`), backed by:
- Additive MySQL `8.0.16+` schema tables (`send_messages`, `send_events`, `suppressions`, `send_usage_daily`, `send_quota_refunds`) with monthly `RANGE COLUMNS` partitions on `send_messages`, enforced `CHECK` constraints, and `suppressions.active_email` `VIRTUAL` unique index.
- Hash-Tagged `PQ-2` Redis + MySQL two-phase daily quota reservation & reconciliation key layout and Lua scripts (`send:quota:{<tenantId>:<YYYY-MM-DD>}:base|inflight|wm|rel:cancel:<messageId>`), targeting **Redis Standalone** (`Q-REV7-1`).
- Bounded AES-256-GCM encrypted `ObjectStorage` payload persistence (`8 MiB` single / `16 MiB` batch caps, `60s` / `120s` upload deadlines, real `AbortSignal` propagation including `s3Storage` body-stream destruction and cleanup).
- Atomic MySQL durable idempotency (`send_idempotency` with `NOW(3)` lookup, 20s heartbeat, race-free `stopAndAwait()` handoff, `> 60s` stale `pending` & `> 24h` expired `accepted` reclaim, never reclaiming `failed`).
- Asynchronous worker delivery (`QUEUE_NAMES.SEND_DELIVERY`, atomic DB `queued -> sending` lease claim with `300s` [5m] `claimed_until`, `30s`/`30s`/`60s`/`15s`/`>= 90s` bounded deadlines, `affectedRows === 1` fenced payload cleanup, `removeOnFail: { age: 32 * 24 * 3600 }`) plus delivery, quota, and orphan-payload scheduled reconcilers and worker fallback timers protected by `system_locks` row-level `SELECT ... FOR UPDATE NOWAIT` inside `db.$transaction`.

---

## 2. Requirements Coverage

| Requirement / Design Item | Implementation Coverage |
| --- | --- |
| **Auth boundary (`/v1/emails*`)** | Removed `flexibleSendAuth` / JWT support; all 4 `/v1/emails*` routes require strictly `apiKeyAuth`, `apiKeyRateLimiter`, `requireStatus`, and `requireScope`. |
| **Single & Batch Send (`D1`, `D2-C`, `RQ-1a`, `RQ-1b`)** | `POST /v1/emails` (`202`) & `POST /v1/emails/batch` (`1..100` items, `202` all accepted / `207` partial or zero accepted + `Retry-After` on `429`), sequential quota admission without caching 0-accepted batches as `accepted`. |
| **Payload Validation (`D3`, `P2-11`)** | `sendEmailSchema` enforces `.strict()`, RFC 5322 header rules + prohibited headers, RFC 2045 `contentType` regex, O(n) char-code Base64 decoded byte sizing (`<= 7 MiB`), `<= 10` attachments, `<= 20` tags, `10mb` HTTP JSON limit (`413 PAYLOAD_TOO_LARGE`). |
| **Domain, Trial & Suppression Checks** | Hardened `domains.public.ts` `isSendable()`, removed fail-open `tier.repository.ts` `isVerifiedDomain()`, normalized (`trim().toLowerCase()`) trial recipient checks & active `suppressions` lookup (`422 RECIPIENT_SUPPRESSED`). |
| **Quota Engine (`PQ-2`, `UQ-4b`, `Q-REV7-1`..`Q-REV7-3`)** | Hash-Tagged Lua scripts co-slotted across `{<tenantId>:<YYYY-MM-DD>}` (Redis Standalone target per `Q-REV7-1`), MySQL `FOR SHARE` hydration, production fail-closed `503`. Key-layout CRC-16 slot parity and simulator flows are tested offline in unit tests; live Redis / MySQL `TG-5` tests are **authored only and NOT executed** in Stage 2; live Redis Cluster is **not tested**. |
| **Get & Cancel (`RQ-2`)** | `GET /v1/emails/:id` exposes `sending` + `send_events` and documents non-monotonic `sending -> queued` recovery; `DELETE /v1/emails/:id` cancels **any future `queued` scheduled message** (`scheduled_at > dbNow`), while `RQ-2` (same UTC day + `scheduledAt - dbNow >= 60_000ms`) gates **only** quota refund eligibility (MySQL-authoritative even during Redis outages, returning `quotaSyncStatus`). |
| **Worker & Reconcilers (`P1-01`..`P1-05`, `P2-01`..`P2-12`)** | Bounded worker deadlines (`P1-01`), `affectedRows === 1` fenced payload delete (`P1-03`), `(created_at, id)` cursor pagination (`P2-05`), `32d` failed-job retention (`Q-REV7-2` `P2-08` adjustment), `60m` orphan cleaner grace + daily `send_idempotency` telemetry (`P2-12`), `withSendSystemLock` row-level `FOR UPDATE NOWAIT`. |

---

## 3. Files Created / Modified

*(Cross-checked against `git status --short --branch`)*

### 3.1 Modified Existing Tracked Files (41 files)
- **Schema & Database Docs:**
  - `prisma/schema/send.prisma` — Added `SendMessageStatus`, `SendEventType`, `SendBounceType`, `SuppressionReason`, `SendMessage`, `SendEvent`, `Suppression`, `SendUsageDaily`, `SendQuotaRefund`.
  - `prisma/schema/identity.prisma` — Added inverse relations (`suppressions`, `sendUsageDaily`, `sendQuotaRefunds` on `Tenant`; `removedSuppressions` on `User`).
  - `prisma/README.md` — Updated MySQL minimum version to `8.0.16+`; added §19 schema/partition/constraint docs.
  - `src/core/db/tenant-scope.ts` — Registered `"SendEvent"` in `PLATFORM_GLOBAL_MODELS`.
- **Core Errors, Logger & Security:**
  - `src/core/errors/error-codes.ts`, `messages.en.ts`, `messages.ar.ts` — Added `PAYLOAD_TOO_LARGE` (`413`), `SEND_DOMAIN_NOT_VERIFIED` (`403`), `RECIPIENT_SUPPRESSED` (`422`), `EMAIL_NOT_CANCELLABLE` (`409`).
  - `src/core/http/error-handler.ts` + `error-handler.test.ts` — Mapped `413` body-parser errors (`entity.too.large`); attached `Retry-After` on `429` `AppError`.
  - `src/core/logger/logger.ts` + `logger.redaction.test.ts` — Added `html`, `text`, `attachments`, `*.content`, and `req.body.*` body paths to `LOG_REDACT_PATHS`.
  - `src/core/security/encryption.ts` + `encryption.test.ts` — Added binary AES-256-GCM `encryptBuffer` / `decryptBuffer`.
- **Integrations:**
  - `src/integrations/object-storage/object-storage.interface.ts`, `local.storage.ts`, `local.storage.test.ts`, `s3.storage.ts`, `index.ts` — Added `{ signal?: AbortSignal }`, atomic `.tmp.<uuid>` + `rename` writes, cursor-paginated `list()`, memoized `S3Client`, `{ abortSignal }` propagation across `put`/`get`/`delete`/`list`, guarded `streamToBuffer` single-destroy + EventEmitter safety + listener cleanup, and strict `404` mapping (`NoSuchKey`/`NotFound`/HTTP `404`).
  - `src/integrations/mail-server/mail-server.interface.ts`, `fake.mail-server.ts`, `fake.mail-server.test.ts`, `index.ts` — Added `MailServerSubmissionError`, `submit`, `getSubmissionStatus`, `AbortSignal`, dedupe, scripted test outcomes.
- **Domains & Send Modules:**
  - `src/modules/domains/domains/domains.public.ts` — Hardened `isSendable()`, exported `findDomainByNameForTenant` and `isDomainSendableForTenant`.
  - `src/modules/send/tiers/tier.repository.ts` — Deleted fail-open `isVerifiedDomain()`, added batched `findVerifiedRecipients()`.
  - `src/modules/send/tiers/tier.service.ts` + `tier.service.test.ts` — Integrated `PQ-2` Lua protocol, `FOR SHARE` hydration, batch admission, cancellation refund sync, production `503`.
  - `src/modules/send/emails/email.schemas.ts` — Hardened schemas, `normalizeEmailAddress`, `canonicalizeJson`, `computeIdempotencyHash`, O(n) Base64 sizing, RFC 2045/5322 validation.
  - `src/modules/send/emails/email.repository.ts` — Implemented parameterized `Prisma.sql` raw SQL transactions, idempotency, worker claim/finalize/release, cancellation + conditional `RQ-2` refund, and cursor reconciler queries.
  - `src/modules/send/emails/email.service.ts` + `email.service.test.ts` — Full `sendEmail`, `sendBatch`, `getEmail`, `cancelEmail` (+ separated cancel-vs-refund tests), heartbeat handoff, `SEND_DELIVERY_REMOVE_ON_FAIL = { age: 32 * 24 * 3600 }`.
  - `src/modules/send/emails/email.controller.ts` & `email.routes.ts` + `email.routes.test.ts` — API-key-only 4-endpoint router + `Idempotency-Key` extraction.
  - `src/modules/send/send.jobs.ts` & `src/modules/send/index.ts` — Delivery processor, `withSendSystemLock` (`FOR UPDATE NOWAIT`), delivery/quota reconcilers, orphan payload cleaner + telemetry.
- **Worker, Queues, Config & Tests:**
  - `src/core/queue/queues.ts`, `src/core/queue/schedules.ts`, `src/apps/worker.ts` — Configured `send-delivery` queue (`removeOnFail: { age: 32 * 24 * 3600 }`), 3 cron schedules, dispatch, shutdown-safe fallback intervals.
  - `tests/setup/jest-env.ts`, `jest.config.ts`, `package.json` — Added mock Queue `addBulk`, `Prisma` raw SQL helpers, Windows-safe `testPathIgnorePatterns: ["tests[/\\\\]integration[/\\\\]send[/\\\\]"]`, and `"test:integration:real"` script.

### 3.2 Newly Created Untracked Code, Test & Migration Files
- `prisma/migrations/20261130120000_send_messages_events_suppressions_usage/migration.sql` (prepared, **not applied**)
- `src/integrations/object-storage/s3.storage.test.ts`
- `src/modules/send/tiers/quota-lua.ts`
- `src/modules/send/emails/email-payload.store.ts` & `email-payload.store.test.ts`
- `src/modules/send/emails/email.repository.test.ts`
- `src/modules/send/emails/email.schemas.test.ts`
- `src/modules/send/send.jobs.test.ts`
- `jest.integration.config.ts` (`maxWorkers: 1`, `testMatch: ["**/tests/integration/send/**/*.integration.test.ts"]`)
- `tests/setup/send-integration-helpers.ts`
- `tests/integration/send/idempotency.integration.test.ts`, `quota-reconciliation.integration.test.ts`, `send-constraints.integration.test.ts` (**authored only — not executed**)

### 3.3 Documentation & Report Files Created / Updated (gitignored under `AGENT/`)
- `AGENT/api/testing/send-emails-api.md` (created + corrected `DELETE` cancel vs refund wording)
- `AGENT/api/testing/send-tiers-api.md` (updated)
- `AGENT/api/testing/api-inventory.md` (updated: `80 -> 83` endpoints, `Section M` `DELETE` description)
- `AGENT/project-context/TESTING_ARCHITECTURE.md`, `DATABASE_ARCHITECTURE.md`, `BACKGROUND_JOBS_AND_EVENTS.md`, `EXTERNAL_INTEGRATIONS.md`, `API_ARCHITECTURE.md`, `MODULE_CATALOG.md`, `KNOWN_LIMITATIONS_AND_RISKS.md`
- `AGENT/PR/send-emails.md`
- `AGENT/features/send-emails/IMPLEMENTATION_REPORT.md` (this report)

---

## 4. Architecture

1. **HTTP Surface (`src/modules/send/public-api.router.ts` -> `emails/email.routes.ts`):** Mounted at `/v1/emails` in `src/apps/api.ts`; every request passes `apiKeyAuth`, `apiKeyRateLimiter`, `requireStatus`, `requireScope`, and Zod validation (`10mb` Express JSON limit with `413 PAYLOAD_TOO_LARGE` localization).
2. **Pre-Commit Pipeline (`email.service.ts`):** Canonical JSON hash -> `send_idempotency` claim/reclaim + `20s` heartbeat -> domain sendability (`domains.public.ts`) + lock + suppression + tier/AUP/trial checks -> Redis `PQ-2` quota reserve (`quota-lua.ts` + `tier.service.ts`) -> AES-256-GCM payload upload (`email-payload.store.ts`) -> heartbeat `stopAndAwait()` -> atomic MySQL commit -> Redis follow-up commit -> best-effort BullMQ `send-delivery` enqueue.
3. **Worker & Reconcilers (`src/modules/send/send.jobs.ts` -> `src/apps/worker.ts`):**
   - `processSendDeliveryJob`: Atomic DB claim (`queued -> sending`, `300s` lease), bounded fetch/decrypt/submit/finalize deadlines, `affectedRows === 1` fenced payload deletion.
   - `reconcileSendDelivery` (`* * * * *` + 60s worker fallback), `reconcileSendQuota` (`*/5 * * * *` + 5m worker fallback), `cleanupOrphanSendPayloads` (`30 2 * * *` with `60m` grace + read-only `send_idempotency` table stats telemetry), each guarded by `withSendSystemLock` (`system_locks` `SELECT ... FOR UPDATE NOWAIT` inside `db.$transaction`).

---

## 5. Database Changes

- **Prepared only (NOT APPLIED in Stage 2):** `prisma/migrations/20261130120000_send_messages_events_suppressions_usage/migration.sql` + updated `prisma/schema/send.prisma`, `prisma/schema/identity.prisma`, `prisma/README.md`.
- **Tables & Constraints:**
  - `send_messages`: Composite PK `(id, created_at)`, monthly `RANGE COLUMNS (created_at)` partitions (`p2026_11`..`p2027_12` + `p_max`), `sending` status + `claim_token`/`claimed_until`, index `(status, created_at, id)`.
  - `send_events`: `SendEvent` in `PLATFORM_GLOBAL_MODELS`, `send_events_bounce_type_chk`.
  - `suppressions`: `VIRTUAL` generated column `active_email` (`UNIQUE (tenant_id, active_email)`), BR-18 `CHECK` constraints.
  - `send_usage_daily`: Non-negative `CHECK` constraints (`sent >= 0`, `delivered >= 0`, `bounced >= 0`, `complained >= 0`).
  - `send_quota_refunds`: `CHECK (units > 0)`, indexes `(reconciled_at, id)` and `(tenant_id, quota_day, id)`.
- **Prisma client generation:** `npx prisma generate` has **not** been run (prohibited in Stage 2).

---

## 6. Endpoints

Documented in full in [`AGENT/api/testing/send-emails-api.md`](../../api/testing/send-emails-api.md) and indexed in [`AGENT/api/testing/api-inventory.md`](../../api/testing/api-inventory.md) (plus cross-linked from [`AGENT/api/testing/send-tiers-api.md`](../../api/testing/send-tiers-api.md)):
- `POST /v1/emails` — Submit single email (`202 Accepted`)
- `POST /v1/emails/batch` — Submit batch up to 100 messages (`202` / `207` + `Retry-After`)
- `GET /v1/emails/:id` — Retrieve message state & `send_events` (`200 OK`, documents `sending` & `sending -> queued`)
- `DELETE /v1/emails/:id` — Cancel **any future `queued` scheduled email** (`scheduled_at > NOW(3)`); refunds quota only when `RQ-2` rules hold (created same UTC day AND `>= 60s` before `scheduledAt`), MySQL-authoritative even during Redis outages (`200 OK` with `quotaRefunded`, `refundedUnits`, `quotaSyncStatus`)

---

## 7. Code Reuse

Reused existing platform modules directly: `apiKeyAuth`, `apiKeyRateLimiter`, `requireStatus`, `requireScope`, `validate`, `AppError` localization pipeline, `encrypt`/`decrypt` (`encryption.ts`), `objectStorage` (`local.storage.ts`/`s3.storage.ts`), `FakeMailServer`, `tierService` + `tierRepository`, `getQueue`, `system_locks` row-level `SELECT ... FOR UPDATE NOWAIT` pattern (matching `src/modules/mail/calendar/calendar.jobs.ts:31-51`), and `domains` public interface (`domains.public.ts`).

---

## 8. Security and Concurrency

- Strict `apiKeyAuth` on `/v1/emails*`; cross-tenant lookups return `404`.
- Sensitive HTML/text/attachment payloads encrypted with AES-256-GCM before storage and redacted from Pino logs (`LOG_REDACT_PATHS`).
- `L1`–`L8` MySQL lock order respected across `send_idempotency -> send_messages -> send_usage_daily -> send_quota_refunds`; `FOR SHARE` cold hydration serializes behind uncommitted `DELETE` `X`-locks.
- Maintenance jobs (`reconcileSendDelivery`, `reconcileSendQuota`, `cleanupOrphanSendPayloads`) coordinate via `withSendSystemLock` (`system_locks` `SELECT ... FOR UPDATE NOWAIT` inside `db.$transaction(..., { timeout: 120_000, maxWait: 10_000 })`, holding the InnoDB row lock across the entire critical section and releasing on commit or rollback; never uses session-level `GET_LOCK()`).
- Worker ownership fenced by `claim_token` (`affectedRows === 1`) before final DB update or `ObjectStorage` object deletion.

---

## 8.A Stage 2 Final Audit Findings, Verification Evidence & Compliance Details

### 8.1 Findings and Exact Source Evidence

| Targeted Audit Area | Exact Source Location (Final Files) | Observed Behavior | Test Evidence | Classification | Rationale |
| --- | --- | --- | --- | --- | --- |
| **1. `DELETE` Cancellation vs. Quota Refund Eligibility (`RQ-2`)** | `src/modules/send/emails/email.repository.ts:666-775` (`cancelScheduledMessage`); `src/modules/send/emails/email.service.ts:1319-1394` (`cancelEmail`) | `email.repository.ts:690-696` and SQL `UPDATE` (`698-709`) cancel any row where `status = 'queued' AND scheduled_at IS NOT NULL AND scheduled_at > dbNow`. Lines `714-729` separately apply `RQ-2` (`quotaDay === dbNowUtcDay && scheduledAt - dbNow >= 60_000`) solely to gate `send_usage_daily` decrement & `send_quota_refunds` insert (`743-765`). `email.service.ts:1325-1385` deletes payload and attempts Redis sync (`1338-1369`) based on `cancelRes.quotaRefunded`. | **Executed:** `email.repository.test.ts:1-226` (4 tests directly inspecting SQL `WHERE` & branches); `email.service.test.ts:738-795, 797-878` (`cancelEmail` end-to-end across all 4 cases). *(Mocked/in-memory DB.)* | **Documentation-only + test expansion fix** | Code already separated cancellation from refund eligibility correctly, but `send-emails-api.md`, `AGENT/PR/send-emails.md`, `api-inventory.md`, `API_ARCHITECTURE.md`, and `MODULE_CATALOG.md` wrongly stated `< 60s` or earlier-day messages returned `409`; fixed docs and added full 4-case unit tests. |
| **2. `system_locks` Concurrency Mechanism** | `src/modules/send/send.jobs.ts:98-130` (`withSendSystemLock`), `533-745` (`reconcileSendDelivery` `542-543,744`), `758-893` (`reconcileSendQuota` `801-802,892`), `905-1018` (`cleanupOrphanSendPayloads` `912-913,1017`); precedent `src/modules/mail/calendar/calendar.jobs.ts:31-51` | `withSendSystemLock` opens `db.$transaction(..., { timeout: 120_000, maxWait: 10_000 })`, inserts the lock row idempotently (`104-109`), acquires `SELECT name FROM system_locks WHERE name = ${name} FOR UPDATE NOWAIT` (`111-113`), catches contention (`3572`/`NOWAIT`/`could not be acquired` -> `null`, `114-125`), and executes `return fn()` (`126`) **inside** the active transaction so the InnoDB row lock stays held across the entire job body. Zero `GET_LOCK` calls exist in `src/`. | **Executed:** `send.jobs.test.ts:712-874` (4 tests verifying `FOR UPDATE NOWAIT`, zero `GET_LOCK`, `txActive === true` across `await` inside `fn()`, contention `null`, error propagation & rollback, and default lock names across all 3 jobs). *(Mocked `db.$transaction`.)* | **Documentation-only + test expansion fix** | Implementation already matched `calendar.jobs.ts`, but `IMPLEMENTATION_REPORT.md` §7, `AGENT/PR/send-emails.md` §6, and `BACKGROUND_JOBS_AND_EVENTS.md` line 78 falsely stated `GET_LOCK(..., 0)` (and line 76 falsely said `60s` instead of `300s` lease); fixed all docs and added `withSendSystemLock` lifecycle tests. |
| **3. S3 `AbortSignal`, Stream Abort, `404` Mapping & Unit Tests (`P1-01`, `P1-02`, `F13`)** | `src/integrations/object-storage/s3.storage.ts:17-32` (`getClient` memoization), `34-48` (`isS3NotFoundError`), `50-128` (`toAbortError`, `streamToBuffer`), `131-142` (`put`), `144-159` (`get`), `167-173` (`delete`), `175-208` (`list`) | `S3Client` was already memoized (`17-32`) and `{ abortSignal: options.signal }` passed on `put`/`get`/`delete`/`list` (`140,149,171,189`). Audit found `s3.storage.test.ts` missing, `isS3NotFoundError` missing `Code === "NotFound"`, and `streamToBuffer` lacking `destroyStreamOnce` on pre-aborted entry + Node `EventEmitter` `'error'` safety guard (`88-90`) + Web `.cancel?.()` fallback (`92-94`). | **Executed:** `src/integrations/object-storage/s3.storage.test.ts:1-223` (7 tests with mocked `@aws-sdk/client-s3`: 1x `S3Client` instantiation, `{ abortSignal }` on all 4 ops, mid-stream & pre-aborted destroy once + listener cleanup, strict `404` mapping, untouched propagation of network/`5xx`/`AbortError`). | **Code and test fix** | Applied scoped guard/error-mapping fixes in `s3.storage.ts` and authored/executed deterministic `s3.storage.test.ts` (7/7 passed). |

### 8.2 Documentation Corrections Summary

| Area | Before (Inaccurate) | After (Corrected to Match Code & Rev. 7) | Files Updated |
| --- | --- | --- | --- |
| **Stage Naming & Workflow Boundaries** | Mixed "Stage 3 / Pre-PR validation" wording and inconsistent ordering vs. Rev. 7 §J.0 | Aligned strictly with Rev. 7 §J.0: **Stage 1** (Design Approved) -> **Stage 2** (Current Implementation + Offline Checks) -> **Pre-PR / Stage 4 Gate** (`migrate`, `generate`, `test:integration:real`) -> **Stage 3** (`commit`/`push`) & optional **Stage 4** (Live HTTP E2E) | `IMPLEMENTATION_REPORT.md`, `AGENT/PR/send-emails.md`, `AGENT/project-context/TESTING_ARCHITECTURE.md`, `KNOWN_LIMITATIONS_AND_RISKS.md` |
| **Redis Hash-Slot Verification Status** | Implied Hash-Slot / Cluster parity was broadly "verified" without separating execution from authoring | Distinguishes implemented Hash Tags (`{<tenantId>:<YYYY-MM-DD>}`), executed unit CRC-16 + `InMemoryQuotaLuaSimulator` assertions (`tier.service.test.ts:374-389,520-618`), authored-only unexecuted `TG-5` (`quota-reconciliation.integration.test.ts:62-75`), **Redis Standalone** target (`Q-REV7-1`), and that a live Redis Cluster was **not tested** | `IMPLEMENTATION_REPORT.md`, `AGENT/PR/send-emails.md`, `AGENT/project-context/TESTING_ARCHITECTURE.md`, `KNOWN_LIMITATIONS_AND_RISKS.md` |
| **Cancellation vs. Refund (`RQ-2`)** | Claimed `DELETE /v1/emails/:id` only cancels same-UTC-day messages with `>= 60s` remaining and returns `409` otherwise | States accurately that **any future `queued` scheduled message** (`scheduled_at > NOW(3)`) cancels cleanly (`200 OK`), while `RQ-2` (created same UTC day + `>= 60s`) gates **only** quota refund eligibility | `IMPLEMENTATION_REPORT.md`, `AGENT/PR/send-emails.md`, `AGENT/api/testing/send-emails-api.md`, `AGENT/api/testing/api-inventory.md`, `AGENT/project-context/API_ARCHITECTURE.md`, `MODULE_CATALOG.md` |
| **`system_locks` Mechanism & Lease** | Falsely stated `GET_LOCK(..., 0)` (and `60s` `claimed_until` lease in context doc) | Accurately documents `withSendSystemLock` using `system_locks` row-level `SELECT ... FOR UPDATE NOWAIT` inside `db.$transaction(..., { timeout: 120_000, maxWait: 10_000 })` (never `GET_LOCK`) and `300s` (`5m`) `claimed_until` lease | `IMPLEMENTATION_REPORT.md` (§1, §7, §8, §8.1), `AGENT/PR/send-emails.md` (§2, §6), `AGENT/project-context/BACKGROUND_JOBS_AND_EVENTS.md` |
| **S3 AbortSignal & Stream Abort** | Claimed S3 mapping/memoization/propagation without unit test suite or guarded pre-abort stream teardown | Accurately documents memoized `S3Client`, `{ abortSignal }` propagation on all 4 ops, single-destroy `streamToBuffer` + pre-abort safety + listener cleanup, strict `404` mapping (`NoSuchKey`/`NotFound`/404), and executed `s3.storage.test.ts` (mocked SDK) | `IMPLEMENTATION_REPORT.md` (§3, §8.1, §8.4), `AGENT/PR/send-emails.md` (§8, §9), `AGENT/project-context/EXTERNAL_INTEGRATIONS.md` |

### 8.3 Redis Verification Status (`Q-REV7-1`)

- **Redis Deployment & Test Target (`Q-REV7-1`):** **Redis Standalone** (confirmed by user; live Redis Cluster is not targeted or required in Stage 2 / Pre-PR).
- **Implemented Redis Behaviors:**
  - Hash-Tagged keys `send:quota:{<tenantId>:<YYYY-MM-DD>}:base|inflight|wm|rel:cancel:<messageId>` (`src/modules/send/tiers/quota-lua.ts:9-31`), CRC-16 slot helper (`37-55`), and all 7 Lua scripts (`LUA_HYDRATE_QUOTA`, `LUA_RESERVE_QUOTA`, `LUA_RESERVE_BATCH_QUOTA`, `LUA_RELEASE_QUOTA`, `LUA_COMMIT_QUOTA`, `LUA_APPLY_REFUND`, `LUA_RAISE_QUOTA_FLOOR`).
  - Fail-closed `503 SERVICE_UNAVAILABLE` in Redis-enforced mode (`src/modules/send/tiers/tier.service.ts`), MySQL-authoritative `DELETE` refund queueing, and worker 5m quota reconciler + 4m Redis coalescing marker (`send.jobs.ts:758-893`).
- **Authored Redis Tests:**
  - Unit tests (`executed`): `src/modules/send/tiers/tier.service.test.ts:374-389,520-639` (pure TS `computeRedisHashSlot` equality across all 4 keys, `InMemoryQuotaLuaSimulator` protocol transitions, fail-closed `503` mock) and `src/modules/send/send.jobs.test.ts:576-634` (`reconcileSendQuota` fallback coalescing with mocked Redis `get`/`set`).
  - Real Redis + MySQL integration suite (`authored, NOT executed`): `tests/integration/send/quota-reconciliation.integration.test.ts` (`TG-5` lines `1-291`, testing all 7 Lua scripts against real Redis Standalone `/15`, slot calculation, `CROSSSLOT`-free multi-key `eval`, `FOR SHARE` serialization, outage refund drain, and deadlock stress).
- **Live Redis Cluster Status:** **Not tested.** Hash Tags are a key-layout compatibility preparation per `Q-REV7-1`; neither standalone real Redis integration (`TG-5`) nor a live Redis Cluster has been executed in Stage 2.

### 8.4 Final-Code Test-Evidence Table

| Command or suite | Final-code execution confirmed? | Actual recorded result | Limitation |
| --- | --- | --- | --- |
| `npx prisma validate` | **Yes** | Passed (exit `0`: `The schemas at prisma\schema are valid`) | Schema syntax/relation validation only; does not validate runtime MySQL `8.0.16+` DDL, partitions, or `CHECK` enforcement |
| `npm run check:circular` | **Yes** | Passed (exit `0`: `0` circular dependencies across `766` files) | Static module graph analysis only |
| `npm run lint` | **Yes** | Passed (exit `0`: `0` errors; `10` warnings in untouched `tools/staff-bootstrap.ts`) | Static lint only |
| `npm run typecheck` (`tsc --noEmit`) | **Yes** | Exited `1`: **0 errors** in all `feat/send-emails` files; `6` errors solely in untouched `src/modules/billing/payments/payment.repository.ts(177,15)` and `src/modules/billing/wallet/wallet.repository.ts(25,64,87,113,138)` | Local `prisma generate` was not run (prohibited in Stage 2); no separate `origin/main` baseline `typecheck` run was executed |
| `npm run build` (`tsc && node tools/copy-assets.mjs`) | **Yes** | Exited `1`: identical `6` `tsc` errors in the same two untouched `billing` files (stopping before `copy-assets.mjs`) | Same `prisma generate` limitation; `dist/` artifact emit blocked until `prisma generate` runs at Pre-PR |
| **Targeted 14 Jest Suites** (`node --experimental-vm-modules node_modules/jest/bin/jest.js ...`) | **Yes** | **Passed: `14 / 14` suites, `151 / 151` tests** (`s3.storage.test.ts` [7], `local.storage.test.ts` [11], `email.service.test.ts` [9], `email.repository.test.ts` [4], `email.routes.test.ts` [5], `email.schemas.test.ts` [11], `email-payload.store.test.ts`, `send.jobs.test.ts` [12], `tier.service.test.ts`, `fake.mail-server.test.ts`, `error-handler.test.ts`, `logger.redaction.test.ts`, `encryption.test.ts`, `schema-localization.test.ts` [12]) | Ran with `BypassSandbox: true` (Supertest loopback socket tests fail with `EACCES 127.0.0.1` inside Windows command sandbox); mocked Prisma, Redis/Lua simulator, S3 SDK (`s3.storage.test.ts`), and `FakeMailServer` |
| `npm run test:integration` | **Yes** | **Passed: `6 / 6` suites, `43` passed, `1` todo (`44` total)**; `tests/integration/send/` excluded by `jest.config.ts` | Ran with `BypassSandbox: true` for Supertest port binding; uses `tests/setup/jest-env.ts` mocks (`@prisma/client`, `ioredis`, `bullmq`) |
| `npm run test:unit` | **Yes** | Exited `1`: **`216 / 218` suites passed** (`2696 passed, 18 todo, 3 failed, 2717 total`); all `feat/send-emails` suites passed; 2 failing suites (`src/modules/billing/invoices/invoice-pdf.service.test.ts`, `src/modules/send/api-keys/api-key.routes.test.ts`) | Ran with `BypassSandbox: true`; those 2 failing suites are untouched by `feat/send-emails` (subprocess `STAFF_JWT_SECRET` missing in `.env`; `GET /v1/api-keys` `404` while `git show 97b0255` showed `/api-keys` unmounted on `origin/main`), though no full `origin/main` baseline `test:unit` run was executed |
| `npm run test:integration:real` (`tests/integration/send/*.integration.test.ts`, `TG-4`–`TG-7`) | **No** | Authored (`idempotency.integration.test.ts`, `quota-reconciliation.integration.test.ts`, `send-constraints.integration.test.ts`) and **NOT executed** | Prohibited in Stage 2; requires Pre-PR / Stage 4 Gate prerequisites (`prisma migrate deploy` on MySQL `8.0.16+`, `prisma generate`, live Redis `7+` Standalone DB `/15`) |
| Real Redis Cluster tests / `MAIL_SERVER_PROVIDER="real"` `[REAL-MS]` / `prisma migrate deploy` / `prisma generate` / `db:seed` / Stage 3 / Stage 4 live HTTP | **No** | **Not executed** | Live Redis Cluster not required (`Q-REV7-1`); `[REAL-MS]`, DB mutations, Git publish, and live HTTP E2E are outside authorized Stage 2 scope |

### 8.5 Final Change Summary & Git State

- **Implementation source code changed during audit:** **Yes** — only `src/integrations/object-storage/s3.storage.ts` (narrowly scoped `Code === "NotFound"` + `streamToBuffer` single-destroy/EventEmitter safety fix). Complete Stage 2 source/test delta on `feat/send-emails`:
  - **Modified tracked files (`41`):** `jest.config.ts`, `package.json`, `prisma/README.md`, `prisma/schema/{identity,send}.prisma`, `src/apps/worker.ts`, `src/core/db/tenant-scope.ts`, `src/core/errors/{error-codes,messages.ar,messages.en}.ts`, `src/core/http/error-handler{.test,}.ts`, `src/core/logger/logger{.redaction.test,}.ts`, `src/core/queue/{queues,schedules}.ts`, `src/core/security/encryption{.test,}.ts`, `src/integrations/mail-server/{fake.mail-server.test,fake.mail-server,index,mail-server.interface}.ts`, `src/integrations/object-storage/{index,local.storage.test,local.storage,object-storage.interface,s3.storage}.ts`, `src/modules/domains/domains/domains.public.ts`, `src/modules/send/{index,send.jobs}.ts`, `src/modules/send/emails/{email.controller,email.repository,email.routes.test,email.routes,email.schemas,email.service.test,email.service}.ts`, `src/modules/send/tiers/{tier.repository,tier.service.test,tier.service}.ts`, `tests/setup/jest-env.ts`.
  - **New untracked code/test/migration files:** `jest.integration.config.ts`, `prisma/migrations/20261130120000_send_messages_events_suppressions_usage/migration.sql`, `src/integrations/object-storage/s3.storage.test.ts`, `src/modules/send/emails/{email-payload.store,email-payload.store.test,email.repository.test,email.schemas.test}.ts`, `src/modules/send/send.jobs.test.ts`, `src/modules/send/tiers/quota-lua.ts`, `tests/setup/send-integration-helpers.ts`, `tests/integration/send/{idempotency,quota-reconciliation,send-constraints}.integration.test.ts`.
- **Documentation changed (`AGENT/`):** `AGENT/api/testing/{send-emails-api,send-tiers-api,api-inventory}.md`, `AGENT/project-context/{TESTING_ARCHITECTURE,DATABASE_ARCHITECTURE,BACKGROUND_JOBS_AND_EVENTS,EXTERNAL_INTEGRATIONS,API_ARCHITECTURE,MODULE_CATALOG,KNOWN_LIMITATIONS_AND_RISKS}.md`, `AGENT/PR/send-emails.md`, `AGENT/features/send-emails/IMPLEMENTATION_REPORT.md`.
- **Approved Rev. 7 Plan unchanged:** Confirmed — `AGENT/features/send-emails/IMPLEMENTATION_PLAN.md` was **not** modified.
- **Branch & Local Git State:** Current branch remains **`feat/send-emails`** (created from `origin/main` commit `c71ffca`). All Stage 2 source, test, migration, and documentation files remain **uncommitted and unpushed locally** (`git commit` and `git push` prohibited).
- **Prohibited operations:** Confirmed zero executions of `npx prisma migrate deploy`, `npx prisma generate`, `npm run db:seed`, `npm run test:integration:real`, DB mutations, live MySQL/Redis/S3/MTA runs, `git commit`, `git push`, PR creation, Pre-PR validation, or Stage 3 / Stage 4 actions.

---

## 9. Testing Results

*(See Section 8.4 table for full final-code execution confirmations, observed counts, and limitations.)*

### 9.1 Summary of Executed Stage 2 Checks
- `npx prisma validate` — **PASS** (`valid`)
- `npm run check:circular` — **PASS** (`0` cycles across `766` files)
- `npm run lint` — **PASS** (`0` errors; `10` warnings in untouched `tools/staff-bootstrap.ts`)
- Targeted `feat/send-emails` Jest suites (`14` suites) — **PASS** (`14 / 14` suites, `151 / 151` tests)
- `npm run test:integration` — **PASS** (`6 / 6` suites, `43` passed, `1` todo, `44` total; `tests/integration/send/` excluded)
- `npm run typecheck` & `npm run build` — **0 errors** in all `feat/send-emails` files; `6` errors exclusively in untouched `src/modules/billing/payments/payment.repository.ts` & `src/modules/billing/wallet/wallet.repository.ts` (`WalletLedger` / `InvoiceLineKind.top_up`)
- `npm run test:unit` — **`216 / 218` suites passed** (`2696 passed, 18 todo, 3 failed, 2717 total`); 2 failing suites (`invoice-pdf.service.test.ts`, `api-key.routes.test.ts`) untouched by `feat/send-emails`

### 9.2 Not Executed / Remaining Gates (Rev. 7 §J.0 Sequence)
1. **Pre-PR / Stage 4 Gate (Pending explicit authorization / operator env):** `npx prisma migrate deploy` (MySQL `8.0.16+`), `npx prisma generate`, and `npm run test:integration:real` against live local MySQL `8.0.16+` + Redis `7+` Standalone DB `/15`, plus `[REAL-MS]` live MTA gate before production cutover.
2. **Stage 3 (Pending separate explicit approval + exact commit message):** `git commit` and `git push` for `feat/send-emails`.
3. **Stage 4 (Optional, separate explicit approval):** Full-cycle live HTTP request/response testing against running API + Worker.

---

## 10. Unresolved Issues

1. **Migration & Prisma Client Pending (`Pre-PR / Stage 4 Gate` prerequisite):** `20261130120000_send_messages_events_suppressions_usage` is prepared only; local `npm run typecheck`/`build` shows 6 errors in untouched `billing` repository files referencing ungenerated Prisma symbols until `prisma generate` runs.
2. **Real MySQL/Redis Tests Unexecuted (`Pre-PR / Stage 4 Gate` prerequisite):** `npm run test:integration:real` (`TG-4`–`TG-7`, `maxWorkers: 1`) must run against MySQL `8.0.16+` and Redis `7+` Standalone before PR merge readiness; live Redis Cluster was not tested (`Q-REV7-1`).
3. **Untouched Unit Test Failures (`invoice-pdf.service.test.ts`, `api-key.routes.test.ts`):** Left untouched to keep `feat/send-emails` strictly within approved Stage 2 scope (no full `origin/main` baseline run executed).

---

## 11. Final Status

**Stage 2 implementation, final audit fixes, focused/broad offline Stage 2 checks, API docs, project-context docs, `AGENT/PR/send-emails.md`, and `IMPLEMENTATION_REPORT.md` are complete on local branch `feat/send-emails` (`HEAD c71ffca`, uncommitted/unpushed).** Stopped cleanly before the **Pre-PR / Stage 4 Gate** and **Stage 3**.

---

## Mandatory History Sections (§11.2)

### Questions & Answers

1. **`Q-REV7-1` (Redis Topology):**
   - **Question:** Confirm current deployment & test Redis topology (Standalone vs Cluster) for `PQ-2` key layout.
   - **Confirmed Answer (User):** Current deployment and test target is **Redis Standalone**; retain `{<tenantId>:<YYYY-MM-DD>}` Hash Tags across all 4 quota keys (including `relKey`) for Cluster readiness and author key-slot parity checks in `TG-5`, without requiring a live Redis Cluster in Stage 2 / Pre-PR tests.
   - **Effect:** Implemented all 4 Hash-Tagged keys + CRC-16 `computeRedisHashSlot()` in `src/modules/send/tiers/quota-lua.ts`, unit slot assertions in `tier.service.test.ts` (executed offline), and real Redis `TG-5` assertions in `tests/integration/send/quota-reconciliation.integration.test.ts` (authored, awaiting Pre-PR execution). Live Redis Cluster was not tested.
2. **`Q-REV7-2` (Numeric Defaults & `P2-08` `removeOnFail` Adjustment):**
   - **Question:** Confirm Rev. 7 proposed numeric defaults and thresholds (`8 MiB` / `16 MiB`, `60s` / `120s`, `30s`/`30s`/`60s`/`15s`/`>=90s`, `31d` reconciler window, etc.).
   - **Confirmed Answer (User):** All Rev. 7 numeric defaults approved with **one adjustment to `P2-08`**: use `removeOnFail: { age: 32 * 24 * 3600 }` (32-day age retention `>` 31-day reconciler window, NO `count` cap) instead of unbounded `removeOnFail: false`, while still removing failed jobs explicitly (`job.remove()`) in reconciler Pass 1/Pass 2 after DB `status = 'failed'` commits.
   - **Effect:** Applied `SEND_DELIVERY_REMOVE_ON_FAIL = { age: 32 * 24 * 3600 }` in `src/modules/send/emails/email.service.ts` and `src/core/queue/queues.ts`, plus explicit `job.remove()` in `src/modules/send/send.jobs.ts`.
3. **`Q-REV7-3` (UTC Key Rollover):**
   - **Question:** Acknowledge one-time UTC key-format rollover behavior across prior un-tagged Redis keys vs Hash-Tagged keys.
   - **Confirmed Answer (User):** Acknowledged; cold hydration from `send_usage_daily.sent` handles rollover cleanly without dual-key fallback complexity.
4. **Stage 1 / Rev. 7 Design Approval & Stage 2 Final Audit Scope (Confirmed Instructions):**
   - Explicit Stage 1 approval of `PQ-2`, `D1`–`D6`, `UQ-1`–`UQ-6`, `RQ-1`–`RQ-4`, `IQ-1` (1A), `IQ-2` (2A), `Option 3-A`, `P1-01`–`P1-05`, `P2-01`–`P2-12`, and the 6-tier test plan (`TG-1`–`TG-7`), followed by Stage 2 Final Audit authorization restricted to Sections 1–6 (report/doc corrections, `RQ-2` cancel-vs-refund audit, `system_locks` audit, `s3.storage.ts` abort/404 audit + unit tests, and offline verification).

### Problems Encountered & Resolutions

1. **Typo in `email.repository.ts` Cancellation Result Property:**
   - **Problem & Discovery:** Initial `npm run typecheck` caught `refundedUnits` referencing an undeclared `refundedUnits` variable instead of local `refundUnits` in `src/modules/send/emails/email.repository.ts`.
   - **Root Cause:** Local variable naming mismatch in `cancelScheduledMessage`.
   - **Solution:** Updated property assignment to `refundedUnits: refundUnits`.
   - **Affected Files:** `src/modules/send/emails/email.repository.ts`.
   - **Verification:** `npm run typecheck` and `npm run build` show zero TS errors in `email.repository.ts`.
2. **Windows Path & Parenthesis Regex Mismatch in `jest.config.ts` (`testPathIgnorePatterns`):**
   - **Problem & Discovery:** Running `npm run test:integration` unexpectedly executed `tests/integration/send/*.integration.test.ts` under mocked Prisma (`jest-env.ts`).
   - **Root Cause:** On Windows, `<rootDir>/tests/integration/send/` failed RegExp matching due to `\` separators and unescaped `(7)` in `New folder (7)`.
   - **Solution:** Changed `jest.config.ts` `testPathIgnorePatterns` entry to `"tests[/\\\\]integration[/\\\\]send[/\\\\]"`, and `jest.integration.config.ts` `testMatch` to `"**/tests/integration/send/**/*.integration.test.ts"`.
   - **Affected Files:** `jest.config.ts`, `jest.integration.config.ts`.
   - **Verification:** `npm run test:integration` cleanly skips `tests/integration/send/` and passes `6/6` suites (`43 passed, 1 todo`).
3. **Windows Sandbox Port-Binding Restriction (`EACCES 127.0.0.1`):**
   - **Problem & Discovery:** Supertest HTTP tests and loopback-TLS tests failed with `connect EACCES 127.0.0.1:<port>` inside the sandbox.
   - **Root Cause:** Windows command sandbox blocks ephemeral loopback TCP socket binding.
   - **Solution:** Executed socket-requiring suites (`npm run test:unit`, `npm run test:integration`, targeted 14-suite run) with `BypassSandbox: true`.
   - **Affected Files:** Test execution environment only.
   - **Verification:** `14/14` targeted suites (`151/151` tests) and `6/6` integration suites passed.
4. **S3 `streamToBuffer` Pre-Aborted Entry Unhandled `EventEmitter` `'error'` & Missing `Code === "NotFound"` + Missing `s3.storage.test.ts`:**
   - **Problem & Discovery:** Stage 2 Final Audit identified missing `s3.storage.test.ts`, missing `record.Code === "NotFound"` in `isS3NotFoundError`, and `streamToBuffer` throwing before `for await` when `signal.aborted` was already true — which caused Node `PassThrough.destroy(err)` to emit an unhandled `'error'` event in the next tick during `s3.storage.test.ts` execution.
   - **Root Cause:** Calling `streamObj.destroy(reason)` when `for await` has not yet registered its error listener leaves Node's `EventEmitter` without an `'error'` handler on that stream, plus no idempotent `hasDestroyed` guard existed across pre-abort / `onAbort` / `for await`.
   - **Solution:** Added `record.Code === "NotFound"` to `isS3NotFoundError`, added `toAbortError`, added `destroyStreamOnce` with `hasDestroyed || streamObj.destroyed`, EventEmitter `on("error", () => {})` safety guard before `destroy`, `.cancel?.()` fallback, pre-aborted cleanup, and authored `src/integrations/object-storage/s3.storage.test.ts` (`7` tests).
   - **Affected Files:** `src/integrations/object-storage/s3.storage.ts`, `src/integrations/object-storage/s3.storage.test.ts`.
   - **Verification:** `s3.storage.test.ts` passed **7/7** after final edits.
5. **Misleading `DELETE` Cancellation, `GET_LOCK`, `60s` Lease, Stage Naming & Redis Verification Wording in Docs:**
   - **Problem & Discovery:** Stage 2 Final Audit found docs claiming `DELETE /v1/emails/:id` rejects `< 60s` or earlier-UTC-day messages as `409`, claiming `GET_LOCK(..., 0)` + `60s` claim lease, and conflating Stage 2 offline CRC-16 checks with live Redis validation / Stage 3-Stage 4 names.
   - **Root Cause:** Documentation summarization drift relative to actual code (`email.repository.ts`, `send.jobs.ts`, Rev. 7 §J.0).
   - **Solution:** Corrected `IMPLEMENTATION_REPORT.md`, `AGENT/PR/send-emails.md`, `AGENT/api/testing/send-emails-api.md`, `api-inventory.md`, and `AGENT/project-context/*`, and added `email.repository.test.ts`, expanded `email.service.test.ts`, and `send.jobs.test.ts` lock tests.
   - **Affected Files:** Listed in §3.3 & §8.2.
   - **Verification:** `14/14` targeted Jest suites (`151/151` tests) passed; docs cross-checked against final line numbers.
6. **Untouched Billing Typecheck Errors & Failing Unit Suites (Unresolved Out-of-Scope):**
   - **Problem & Discovery:** Final `npm run typecheck`/`build` exited `1` (`6` errors in `payment.repository.ts` & `wallet.repository.ts`); final `npm run test:unit` passed `216/218` with failures in `invoice-pdf.service.test.ts` and `api-key.routes.test.ts`.
   - **Root Cause:** Ungenerated Prisma client for billing symbols (`prisma generate` prohibited in Stage 2); local `.env` lacks `STAFF_JWT_SECRET` for `tsx` child fixture; `/v1/api-keys` is not mounted in `public-api.router.ts` (confirmed unmounted on `origin/main` commit `97b0255`, though full `origin/main` baseline runs were not executed).
   - **Status / Action:** Left untouched to respect Stage 2 scope; resolved by Pre-PR `prisma generate` and out-of-scope follow-up.

### Decisions & Changes History

1. **Approved `PQ-2` Protocol & Hash Tags (`Q-REV7-1`):** Adopted Rev. 7 two-phase Lua scripts across co-slotted `{<tenantId>:<YYYY-MM-DD>}` keys backed by MySQL `send_usage_daily` (`FOR SHARE`), targeting Redis Standalone without requiring live Redis Cluster testing.
2. **Adjusted Failed-Job Retention (`Q-REV7-2`):** Replaced unbounded `removeOnFail: false` with `removeOnFail: { age: 32 * 24 * 3600 }` (no `count` cap).
3. **API Authentication Tightening (`D1`):** Removed `flexibleSendAuth` / JWT auth from `/v1/emails*`; all 4 endpoints require API Keys.
4. **Raw `Prisma.sql` Strategy in `email.repository.ts`:** Used parameterized `Prisma.sql` queries with explicit DTOs so `feat/send-emails` compiles prior to Pre-PR `prisma generate`.
5. **Audit Scope Discipline:** Kept `email.repository.ts` `cancelScheduledMessage` and `send.jobs.ts` `withSendSystemLock` untouched (already compliant), fixed only `s3.storage.ts` defects cleanly, and expanded offline test + doc fidelity.

### All Changes & Modifications History

| Category | What Changed | Why | Affected Files / Modules | Status | Verification |
| --- | --- | --- | --- | --- | --- |
| **Database** | Added `send_messages` (partitioned, `sending`, lease cols), `send_events`, `suppressions` (`VIRTUAL` `active_email`), `send_usage_daily`, `send_quota_refunds`; added tenant/user relations & `PLATFORM_GLOBAL_MODELS` entry; authored SQL migration & `prisma/README.md` §19 | Persist message lifecycle, suppressions, authoritative daily usage & cancellation refunds without cross-partition/FK MySQL limits | `prisma/schema/send.prisma`, `identity.prisma`, `prisma/migrations/20261130120000_.../`, `prisma/README.md`, `src/core/db/tenant-scope.ts` | Schema/SQL **prepared not applied** (`tenant-scope.ts` implemented) | `npx prisma validate` PASS; migration/generate pending Pre-PR / Stage 4 Gate |
| **Code** | Added `413`/`403`/`422`/`409` error codes & AR/EN messages, `Retry-After` `429` header, Pino body redaction, binary `encryptBuffer`/`decryptBuffer`, `ObjectStorage` `signal`/`list()`, `s3Storage` memoization + `Code === "NotFound"` + `streamToBuffer` single-destroy & EventEmitter guard, `MailServer.submit`/`getSubmissionStatus` | Support encrypted payloads, abortable storage/MTA I/O without leaked streams or swallowed errors, localized policy errors, & secret redaction | `src/core/errors/*`, `core/http/error-handler.ts`, `core/logger/logger.ts`, `core/security/encryption.ts`, `integrations/object-storage/*`, `integrations/mail-server/*` | Implemented | Unit/route tests PASS (`s3.storage.test.ts` [7/7], `local.storage.test.ts` [11/11], `fake.mail-server.test.ts`, `error-handler`, `schema-localization`, `logger.redaction`, `encryption`) |
| **Code** | Hardened `domains.public.ts` `isSendable()`; replaced fail-open `isVerifiedDomain()`; implemented `PQ-2` `quota-lua.ts` + `tier.service.ts`; implemented `email-payload.store.ts`, `email.repository.ts`, `email.schemas.ts`, `email.service.ts`, `email.controller.ts`, `email.routes.ts`; implemented worker, `withSendSystemLock` (`FOR UPDATE NOWAIT`), 3 cron reconcilers & `worker.ts` fallback loops | Enforce verified sending domains, quota accounting, atomic idempotency, bounded uploads, strict API-key endpoints, crash recovery & orphan cleanup | `src/modules/domains/domains/domains.public.ts`, `src/modules/send/**`, `src/core/queue/{queues,schedules}.ts`, `src/apps/worker.ts` | Implemented | Targeted Jest suites PASS (`tier.service`, `email-payload.store`, `email.schemas`, `email.repository`, `email.service`, `email.routes`, `send.jobs`); `check:circular` 0 cycles; `lint` 0 errors |
| **Tests** | Extended mock helpers (`jest-env.ts`), created `s3.storage.test.ts`, `email.repository.test.ts`, `email-payload.store.test.ts`, `email.schemas.test.ts`, `send.jobs.test.ts` (incl. `withSendSystemLock` tests), expanded `email.service.test.ts` (incl. 4-case `RQ-2` cancel-vs-refund test), authored real MySQL+Redis integration config/harness/suites (`tests/integration/send/*`, `jest.integration.config.ts`) | Prove offline behaviors & prepare real InnoDB/Redis concurrency & constraint tests for Pre-PR gate | `tests/setup/jest-env.ts`, `jest.config.ts`, `jest.integration.config.ts`, `tests/setup/send-integration-helpers.ts`, `tests/integration/send/*.ts`, `src/**/*.test.ts` | Offline suites implemented & executed; `test:integration:real` authored (unexecuted) | `14/14` targeted suites PASS (`151/151`); `test:integration` PASS (`6/6`); `test:unit` `216/218` PASS (2 untouched billing/api-key failures); `test:integration:real` pending Pre-PR |
| **Config / Deps** | Added `npm run test:integration:real` script; updated `jest.config.ts` `testPathIgnorePatterns` regex & `jest.integration.config.ts` `testMatch` glob | Isolate live DB+Redis integration run (`maxWorkers: 1`) from default mocked Jest runs cleanly on Windows & Linux | `package.json`, `jest.config.ts`, `jest.integration.config.ts` | Implemented | `npm run test:integration` PASS (`6/6`, skips `tests/integration/send/`) |
| **Plan** | Preserved Rev. 7 plan untouched on `feat/send-emails` | Keep Stage 1 approved blueprint immutable | `AGENT/features/send-emails/IMPLEMENTATION_PLAN.md` | Unchanged | Verified unmodified in Git |
| **Docs** | Authored & corrected `send-emails-api.md`, `send-tiers-api.md`, `api-inventory.md`, all 7 `AGENT/project-context/*` files, `AGENT/PR/send-emails.md`, & `IMPLEMENTATION_REPORT.md` | Align docs accurately with code (`RQ-2`, `withSendSystemLock` `NOWAIT`, `300s` lease, `s3Storage`), Rev. 7 §J.0 stage naming, Redis Standalone verification status, and final test evidence | `AGENT/api/testing/*`, `AGENT/project-context/*`, `AGENT/features/send-emails/IMPLEMENTATION_REPORT.md`, `AGENT/PR/send-emails.md` | Implemented | Verified directly against source line numbers and command logs |
| **Reverted / Abandoned** | No code reverted; replaced `<rootDir>/tests/integration/send/` matcher with OS-agnostic `tests[/\\]integration[/\\]send[/\\]` regex; superseded `PQ-2` unbounded `removeOnFail: false` with `{ age: 32 * 24 * 3600 }` per `Q-REV7-2` | Fix Windows Jest path/parenthesis matching bug and prevent unbounded failed-job growth in Redis | `jest.config.ts`, `email.service.ts`, `queues.ts` | Implemented | Verified via `npm run test:integration`, `email.service.test.ts`, & `send.jobs.test.ts` |

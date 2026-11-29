# Implementation Plan — Send Outbound Email API & Delivery Worker (`send-emails`) — Revision 6 (IQ-1/IQ-2 & Option 3-A Approved, PQ-2 Branch B Correction & F.3 Contract Update)

**Status:** Stage 1 — Rev.6 Under Review (**`IQ-1` (Option 1A), `IQ-2` (Option 2A), and 30-Day Retention (`Option 3-A`) User-Approved; `PQ-2` Rev.6 Redis Protocol Branch B Plan Correction Completed — Pending Technical Review & Separate Explicit User Approval of `PQ-2` Protocol + Separate Explicit Stage 1 Approval; NO implementation authorized yet**)
**Revision History:**
- **Rev.1 (2026-11-27):** Initial Stage 1 discovery, defect audit on `main` (`F1`–`F12`), and initial unresolved decisions (`D1`–`D6`).
- **Rev.2 (2026-11-28):** Incorporated user decisions `D1`–`D6`, expanded codebase audit (`F13`–`F18`), added deep technical analyses for five production-reliability concerns (queue recovery, worker races, MailServer uncertain outcomes, 12-scenario quota lifecycle, batch atomicity), and surfaced `UQ-1`–`UQ-6`.
- **Rev.3 (2026-11-29a):** Replaced `D2-A` (all-or-nothing batch) everywhere with `D2-C` (Batch Partial Acceptance); incorporated all confirmed decisions for `UQ-1` through `UQ-6`; surfaced `RQ-1`–`RQ-4`.
- **Rev.3 Finalized + Hardening (2026-11-29b):** Incorporated final user decisions on `RQ-1`–`RQ-4` (`RQ-1a` Option A, `RQ-1b` Option A, `RQ-2` same-UTC-day + 60-second cutoff with daily refund cap rejected, `RQ-3` `delivery_attempts` column rejected with honest durability-limitation documentation, `RQ-4(1)` reuse `send_usage_daily.sent` without extra columns, `RQ-4(2)` 5-minute `send-quota-reconcile`) and Section 5 hardening requirements (5.1 stale-`pending` idempotency recovery `> 60s`, 5.2 Redis-outage resilience during `DELETE`); surfaced `PQ-1` & `PQ-2`.
- **Rev.4 (2026-11-29c):** Incorporated user confirmation of `PQ-1` Option A (zero schema change on `send_idempotency`) and `PQ-2` Option A (`send_quota_refunds` ledger + Redis watermark).
- **Rev.5 (2026-11-29d — Plan-Only Review Corrections):** Separated approved `PQ-1` Option A from unapproved `failed`/expired reclaim (`IQ-1` & `IQ-2`); replaced Rev.4's single-counter floor-overwrite design with the two-component Redis protocol (`baseKey` + `inflightKey` 6-minute lease + `wmKey { hwm, rwm, epoch }` + `LUA_COMMIT_QUOTA`) fixing the `95 / 100 / reserve 10 / floor raise / MySQL reject / release → 85` race; added mandatory real MySQL 8 + real Redis integration test suites (Section I.2).
- **Rev.6 (2026-11-29e — Confirmed Decisions & Final Plan Corrections):**
  1. **Confirmed `IQ-1` (Option 1A Approved):** `status = 'failed'` records in `send_idempotency` are **never** reclaimed and always return `422 IDEMPOTENCY_KEY_REUSED` (preserving `PQ-1` Option A zero-schema-change design; rationale documented for ambiguous legacy side effects).
  2. **Confirmed `IQ-2` (Option 2A Approved):** Expired `accepted` records (`status = 'accepted' AND expires_at <= NOW(3)`) are eligible for inline atomic conditional `UPDATE` reclaim after 24 hours, establishing the exact **two** approved reclaim paths (Path 1: stale `pending > 60s`; Path 2: expired `accepted > 24h`) with all 8 mandatory risk cases documented honestly (not duplicate-safe / not exactly-once).
  3. **Confirmed 30-Day Retention (`Option 3-A` Approved):** Clarified that the 30-day retention/scheduling period refers strictly to `send_messages` (BRD §28 and `D3`) — **no** 30-day retention policy or background purge job is added for `send_idempotency`.
  4. **`PQ-2` Branch B Plan Correction (Plan Correction Completed — NOT Final User Approval of `PQ-2`):** Fixed `LUA_COMMIT_QUOTA` Branch B so it does **not** run `HDEL inflightKey reservationId` before returning `{ -2, "resync_floor" }`; added optional `completedReservationId` to `LUA_RAISE_QUOTA_FLOOR` to execute `HDEL` atomically across **all** valid non-error outcomes (`hydrated`, `raised`, **and `unchanged`** when `curBase >= dbSent`) while leaving `completedReservationId` intact only on error or `{ -2, "stale_snapshot" }`.
  5. **API Contract (`Section F.3`):** Explicitly documented that public `"sending"` status on `GET /v1/emails/:id` may transition back to `"queued"` (non-monotonic transition during transient worker retries and stale-claim recovery) and that Frontend/SDK consumers must handle this safely.
  6. **Integration-Test Plan (`Section I.2`):** Expanded real MySQL 8 + real Redis integration test scenarios to cover all 10 confirmed idempotency scenarios (`IQ-1`/`IQ-2`/`PQ-1`) and all 5 Branch B quota-reconciliation scenarios alongside existing Epoch Invariant coverage.

**Feature Folder:** `AGENT/features/send-emails/`
**Authoritative References:**
- BRD v1.8 (`AGENT/foundation/brd_extracted.txt`): `FR-API-01`–`FR-API-05`, `FR-API-14`, `FR-API-17`, `FR-DOM-01`–`07`, `BR-16`, `BR-17`, `BR-18`, `BR-19`, `UC-06`, `§6.1`, `§11.1`, `§11.2`, `§12.4`, `§17`, `§18`, `§25`, `§28`, `§31`.
- Schema Lessons (`AGENT/foundation/schema_lessons.txt`): `send_messages`, `send_events`, `suppressions`, `send_accounts`, `send_usage_daily`, `domains`, `domain_dns_records`.
- Backend Architecture (`AGENT/foundation/architecture.txt`), `prisma/README.md`, `AGENT/TASK_INSTRUCTIONS.md`, `AGENT/project-context/*`.

---

## A. Executive Summary

### A.1 What This Task Implements
Completes and hardens the MailReal Send transactional email API (`/v1/emails*`) and background delivery worker (`send-delivery`) while preserving existing Send infrastructure:
- **Database & Schema (`send.prisma` + additive migration):** Adds `send_messages` (monthly `RANGE COLUMNS` partitions on `created_at`, composite PK `(id, created_at)`, no FKs, plus approved DB-authoritative worker claim fields `sending`, `claim_token`, `claimed_until` — **no** `delivery_attempts` column per `RQ-3`), `send_events` (`send_events_bounce_type_chk`, registered in `PLATFORM_GLOBAL_MODELS`), `suppressions` (`VIRTUAL` generated `active_email`, `UNIQUE (tenant_id, active_email)`, and both BR-18 CHECK constraints), `send_usage_daily` (exact Schema Lessons columns, zero extra columns per `RQ-4(1)`), and the approved non-partitioned **`send_quota_refunds`** ledger table (`PQ-2` Option A). Existing **`send_idempotency`** keeps its exact schema with zero column additions (`PQ-1` Option A), and **no** `send_idempotency` background purge job or 30-day retention policy is added (`Option 3-A`).
- **Public Send API (`/v1/emails*`):** Removes `flexibleSendAuth` (strictly API-key-only); implements `POST /v1/emails`, `POST /v1/emails/batch` (1–100 messages with **partial acceptance** and consistent `{ summary, results }` contract across all-accepted `202`, partial `207 Multi-Status`, and zero-accepted `207 Multi-Status`), `GET /v1/emails/:id` (`full` scope, `read-only` status, exposing live `sending` state — including documented non-monotonic `sending → queued` transitions on retries/stale-claim recovery — and chronological `send_events`), and `DELETE /v1/emails/:id` (`full` scope, `full` status, always succeeding in MySQL even during a Redis outage, refunding quota strictly under the two approved `RQ-2` rules — same UTC day + `>= 60s` before `scheduledAt` — with zero refund cap, returning `quotaSyncStatus`).
- **In-Request Validation, Idempotency & Quotas (zero DNS/MTA/HTTP calls):** Exact check order (`assertCanSend` → fail-closed domain lookup + hardened `isSendable()` → `ctx.actor.domainId` lock → trial/sandbox verified check across `to`/`cc`/`bcc` → active suppression check naming address → `reserveDailyQuota` last with `429` + `Retry-After`). Quota counts unique recipients (`to ∪ cc ∪ bcc`) per accepted message, fails closed (`503`) on Redis outage in production, separates committed usage (`baseKey`) from active in-flight reservations (`inflightKey`) in Redis so floor raises and Branch B resynchronizations cannot corrupt releases or create undercount gaps, stays durably consistent with `send_usage_daily.sent` + `send_quota_refunds`, and governs `send_idempotency` with zero schema changes (`PQ-1` Option A), 20s token-fenced heartbeat (`NOW(3)`), **strictly two** atomic reclaim paths (stale `pending > 60s` and expired `accepted > 24h` per `IQ-2` Option 2A), and strict non-reclaim refusal (`422 IDEMPOTENCY_KEY_REUSED`) for `status = 'failed'` (`IQ-1` Option 1A).
- **Payload Storage & Queuing:** Stores renderable payload (`html`, `text`, `replyTo`, `headers`, `attachments`) encrypted with binary AES-256-GCM (`encryptBuffer`/`decryptBuffer`) in existing `ObjectStorage` (`send-payloads/<tenantId>/<messageId>.enc`), while BullMQ jobs carry `{ messageId }` only.
- **Worker & Recovery:** Fixes the blocking bug in `src/apps/worker.ts` (adds `QUEUE_NAMES.SEND_DELIVERY` dispatch), implements DB-authoritative atomic worker claiming (`queued → sending`, distinct from `PQ-1` idempotency ownership), adds `MailServer.submit` + `getSubmissionStatus` and `FakeMailServer`, implements at-least-once retry targeting 5 attempts via BullMQ with exponential backoff (`messageId` idempotency key), adds `send-delivery-reconcile`, `send-quota-reconcile` (5-minute two-phase reconciler with `{ hwm, rwm, epoch }` watermark), and daily `send-payload-orphan-cleanup`.
- **Verification (Unit + Real Integration Tests):** Combines fast unit suites (mocked/in-memory) with **mandatory real MySQL 8 + real Redis integration suites** proving InnoDB locking (`FOR SHARE`, unique contention, deadlocks), MySQL `NOW(3)` behavior, `IQ-1`/`IQ-2` reclaim/refusal semantics, real Redis Lua script execution, Branch B floor resynchronization, and floor/reservation/release safety.

### A.2 What Changed in Rev.6 (Confirmed Decisions & Final Plan Corrections)
1. **`IQ-1` Confirmed (Option 1A Approved — Never Reclaim `status = 'failed'`):**
   - Removed all `failed` reclaim placeholders/conditions across the plan; reusing a key associated with a legacy `status = 'failed'` row strictly returns `422 IDEMPOTENCY_KEY_REUSED` while preserving `PQ-1` Option A's zero-schema-change design and documenting the ambiguous legacy side-effect rationale (Section C.6).
2. **`IQ-2` Confirmed (Option 2A Approved — Inline Atomic Reclaim of Expired `accepted` After 24h):**
   - Finalized the exact **two** approved atomic conditional `UPDATE` reclaim paths (`status = 'pending' AND updated_at <= TIMESTAMPADD(SECOND, -60, NOW(3))` OR `status = 'accepted' AND expires_at <= NOW(3)`), preserving fresh UUID token generation in `message_id`, `request_hash` updates, 20s MySQL `NOW(3)` heartbeat, token-fenced heartbeat/finalization/cleanup, and zero schema changes.
   - Explicitly documented all **8 mandatory risk cases** (including messages still `queued` or scheduled `> 24h` under `D3`, dual delivery, independent quota consumption, cached response/token replacement, and concurrent reclaimers) without describing this behavior as duplicate-safe or exactly-once and without adding safeguards that contradict Option 2A (Section C.6.2).
3. **30-Day Retention Confirmed (`Option 3-A` Approved):**
   - Recorded that the 30-day retention/scheduling window applies strictly to `send_messages` (BRD §28 and `D3`), NOT to `send_idempotency`; explicitly confirmed **no** `send_idempotency` 30-day retention policy or background purge job is added, keeping 24h idempotency expiration + Option 2A inline reclaim distinct from 30-day message retention/scheduling (Sections B, C.6.3, G, K).
4. **`PQ-2` Branch B Plan Correction (Plan Correction Completed — Pending Review & Separate User Approval):**
   - Fixed the Rev.5 `LUA_COMMIT_QUOTA` Branch B premature-`HDEL` edge case: when `postCommitMaxRefundId < curRwm`, `LUA_COMMIT_QUOTA` now leaves `inflightKey[reservationId]` **intact** and returns `{ -2, "resync_floor" }`; the caller passes `completedReservationId` to follow-up `LUA_RAISE_QUOTA_FLOOR`, which performs `HDEL inflightKey completedReservationId` atomically whenever `snapshotMaxId >= rwm` across **all** valid outcomes (`hydrated`, `raised`, **and `unchanged`** when `curBase >= dbSent`), leaving `completedReservationId` intact only on error or `{ -2, "stale_snapshot" }` (Section C.4.2).
   - Preserved the strict approval boundary: Rev.6 completes the **plan correction** only and does **NOT** mark the `PQ-2` Redis protocol or Stage 1 as finally approved by the user.
5. **API Contract Update (`Section F.3`):**
   - Documented under `GET /v1/emails/:id` that public `"sending"` status is non-monotonic and may transition back to `"queued"` during transient worker retries (attempts 1–4) and stale-claim recovery (`send-delivery-reconcile` Pass 2), and that Frontend and SDK consumers must handle this safely.
6. **Updated Real MySQL 8 & Real Redis Integration-Test Plan (`Section I.2`):**
   - Expanded `idempotency.integration.test.ts` to cover all 10 required `IQ-1`/`IQ-2`/`PQ-1` scenarios and expanded `quota-reconciliation.integration.test.ts` to cover all 5 required Branch B scenarios while retaining all existing Epoch Invariant and `95/100/reserve 10/floor raise/reject/release` scenarios.

### A.3 Remaining Approval Gates, Technical Risks & Validation Items
1. **Remaining Governance Gates (Section J.0 — Clear Distinction Preserved):**
   - *Plan correction completed:* Rev.6 incorporates all confirmed decisions (`IQ-1` 1A, `IQ-2` 2A, `Option 3-A`) and the `PQ-2` Branch B correction.
   - *Technical review & explicit user approval of `PQ-2` Redis protocol:* **Pending** separate user review and explicit approval of the Rev.6 two-component `PQ-2` Redis protocol (including the Branch B correction).
   - *Separate explicit Stage 1 approval:* **Pending** explicit user approval to enter Stage 2 (plus feature branch confirmation) — **no implementation authorized yet**.
2. **Documented Post-24h Idempotency Reclaim Behavior (`IQ-2` Option 2A, Section C.6.2):** Reusing an `Idempotency-Key` after 24 hours while an original message is still `queued` or scheduled (`> 24h` under `D3`) creates a second `send_messages` row, consumes quota independently, replaces the cached response/token, and may result in both messages being sent. This behavior is explicitly **not** duplicate-safe or exactly-once.
3. **Production MTA selection (`[REAL-MS]`):** `MAIL_SERVER_PROVIDER="real"` is not implemented yet; true exactly-once delivery cannot be claimed until the production MTA implements `messageId` deduplication and/or `getSubmissionStatus(messageId)` (production release gate).
4. **Retry-attempt durability limitation (`RQ-3` rejected `delivery_attempts`):** The 5-attempt target is enforced by BullMQ in Redis (`attempts: 5`, `job.attemptsMade`), **not** durably persisted in MySQL. Across Redis data loss or repeated worker `SIGKILL`/OOM hard-crashes with job loss, `send-delivery-reconcile` cannot observe prior attempt counts and re-enqueues with a fresh 5-attempt budget (Section J.1).
5. **60-second `tenantStatus` cache window (`UQ-6c`):** A newly `restricted`/`suspended`/`blocked` tenant's cached API key can still submit new requests for up to 60 seconds; the worker mitigates delivery risk by revalidating fresh DB status before submission.
6. **Batch memory & `10 MiB` cap (`UQ-5a`):** All messages and Base64-encoded attachments in a batch share the global `10 MiB` HTTP body cap; oversized requests receive `413 PAYLOAD_TOO_LARGE`.
7. **Residual operational assumptions & Stage 2 validation items (Section J.2):** Redis `maxmemory-policy noeviction` assumption, ~2ms fail-safe conservative over-estimate window when floor-raise overlaps commit, 6-minute `SIGKILL` / failed-resync inflight lease expiry, Redis `TIME` inside Lua validated on real Redis, raw-SQL MySQL `NOW(3)` uniformity on `send_idempotency`, and Stage 2 validation of `send-payload-orphan-cleanup` grace/cadence.

---

## B. Decisions & Approval Status (`D1`–`D6`, `UQ-1`–`UQ-6`, `RQ-1`–`RQ-4`, `PQ-1`–`PQ-2`, `IQ-1`–`IQ-2`, `Option 3-A`)

| ID | Topic | Decision / Current Specification | Approval Status |
|---|---|---|---|
| **D1-A** | Message payload waiting storage | Encrypted payload (`AES-256-GCM`) in existing `ObjectStorage` under `send-payloads/<tenantId>/<messageId>.enc`; BullMQ job carries `{ messageId }` only; no payload table or payload column on `send_messages`. | **User-Approved** (+ `UQ-5b` binary `encryptBuffer`/`decryptBuffer`). |
| **D2-C** | `POST /v1/emails/batch` contract & semantics | **Partial Acceptance** (replaces `D2-A`). Body `{ messages: [...] }` (1–100); validate each item independently; accept & process valid items; reject invalid items without blocking valid items; return unified per-item results (`summary` + `results[index]`) with `202` (all accepted) / `207 Multi-Status` (partial or 0 accepted). | **User-Approved (Replaces `D2-A`)**; finalized by `RQ-1a` & `RQ-1b`. |
| **D3** | Request naming, bounds & scheduling horizon | Strict camelCase (`scheduledAt`, `replyTo`, `attachments`, `tags`). `scheduledAt`: ISO-8601 with timezone, strictly future, **max 30 days** (`now < scheduledAt <= now + 30d`, inclusive upper bound). `attachments`: max 10, `filename` 1–255 (no `/`, `\`, CR/LF), valid non-empty Base64, max **7 MiB** decoded total/message, optional `contentType` (default `application/octet-stream`, max 128). `tags`: max 20, key 1–64 `^[a-zA-Z0-9_.-]+$`, value 0–256. | **User-Approved**. |
| **D4-A** | `GET` / `DELETE` scope & status | `GET /v1/emails/:id`: `requireScope("full")` + `requireStatus("read-only")` (allows `restricted` per BRD §25). `DELETE /v1/emails/:id`: `requireScope("full")` + `requireStatus("full")`. `POST /v1/emails*`: `requireScope("send_only", "full")` + `requireStatus("full")`. Remove `flexibleSendAuth`. | **User-Approved**. |
| **D5.2** | Dedicated error codes | `RECIPIENT_SUPPRESSED` (`422`), `SEND_DOMAIN_NOT_VERIFIED` (`403`), `EMAIL_NOT_CANCELLABLE` (`409`); keep `DOMAIN_LOCKED` (`403`) strictly for API-key `domainId` mismatch; add `PAYLOAD_TOO_LARGE` (`413`, `UQ-5a`). | **User-Approved**. |
| **D5.3-A + UQ-6(b)** | `isSendable()` hardening | Require ALL of: tenant ownership, `purpose IN ('send', 'both')`, `status IN ('verified', 'degraded')`, `verifiedAt IS NOT NULL`, `SPF = 'ok'`, `DKIM = 'ok'`. Enforced identically in API and worker. | **User-Approved**. |
| **D6-A** | `suppressions` CHECK constraints | `active_email` VIRTUAL generated column + `UNIQUE (tenant_id, active_email)` + both BR-18/Schema Lessons CHECKs (`reason <> 'complaint' OR removed_at IS NULL`; `(removed_at IS NULL) = (removed_reason IS NULL)`). | **User-Approved**. |
| **UQ-1 (A)** | Post-commit queue failure | **DB commit = acceptance point.** Pre-commit failure → release quota + error. Post-commit enqueue failure → retain `queued` message(s) & quota, return `202`/`207`, log & alert, recover via `send-delivery-reconcile`. | **User-Approved** (explicitly supersedes Req 6 / `ST-011` post-commit rollback). |
| **UQ-2 (A)** | Atomic worker claim & public `sending` status | DB-authoritative **worker message claim** on `send_messages`: add `sending` to `SendMessageStatus`, `claim_token CHAR(36)`, `claimed_until DATETIME(3)`. **Expose `sending` publicly** in `GET /v1/emails/:id` (do not map to `queued`; document non-monotonic `sending → queued` transitions in Section F.3). Distinct from `PQ-1` idempotency ownership. | **User-Approved** (Schema Lessons delta documented in Section E). |
| **UQ-3 (A)** | `MailServer` `outcome_unknown` | At-least-once retry targeting 5 attempts with same `messageId` + exponential backoff; probe `getSubmissionStatus(messageId)` before retrying; require server-side dedupe/lookup as `[REAL-MS]` production release gate. | **User-Approved**. |
| **UQ-4(a)** | Cancellation quota refund | Refund quota on successful cancellation of a future scheduled message, governed strictly by the two approved `RQ-2` conditions and single-winner idempotent execution. | **User-Approved** (finalized by `RQ-2`, §5.2 & `PQ-2`). |
| **UQ-4(b)** | Redis failure + `send_usage_daily` | Fail closed (`503 SERVICE_UNAVAILABLE`) on Redis failure during quota reservation in production (no production in-memory `Map` fallback); add `send_usage_daily` table in this task for durable DB-backed quota tracking & Redis cold-start recovery. | **User-Approved** (finalized by `RQ-4`, §5.2 & `PQ-2`). |
| **UQ-5(a)/(b)** | `10 MiB` JSON cap & binary encryption | Keep global `10 MiB` Express JSON cap (applies to full request including Base64 & all batch items); fix `error-handler.ts` to return `413 PAYLOAD_TOO_LARGE`; add AES-256-GCM `encryptBuffer()`/`decryptBuffer()` (12-byte IV, existing `ENCRYPTION_KEY`) preserving string `encrypt()`/`decrypt()`. | **User-Approved**. |
| **UQ-6(a)** | Quota calculation | **Recipients only** (supersedes `D5.1-A`): `|unique(to ∪ cc ∪ bcc)|` per accepted message; batch total = sum across accepted messages; invalid/rejected messages consume `0` quota. | **User-Approved (Supersedes `D5.1-A`)**. |
| **UQ-6(c)** | `tenantStatus` cache | Retain existing 60-second Redis cache in `api-key-auth.ts` (no fresh DB tenant-status lookup on every HTTP send); document up-to-60s status delay; worker continues fresh DB status revalidation before delivery. | **User-Approved**. |
| **RQ-1(a)** | Mid-batch quota exhaustion | **Option A:** Process valid batch items in original request order; reserve quota atomically and incrementally (`LUA_RESERVE_BATCH_QUOTA`); accept while quota remains; once exhausted, reject remaining quota-consuming items with `429 DAILY_LIMIT_EXCEEDED`; return `207 Multi-Status` + `Retry-After`. | **User-Approved (Option A)**. |
| **RQ-1(b)** | Zero-accepted batch HTTP status | **Option A:** Return `207 Multi-Status` with the identical `{ summary: { total, accepted: 0, rejected: total }, results }` contract (+ `Retry-After` if any item hit `429`); do **not** create an `accepted` `send_idempotency` record. | **User-Approved (Option A)**. |
| **RQ-2** | Cancellation refund eligibility | **Same UTC day: Approved. 60-second pre-delivery cutoff: Approved. Daily refund cap (`Math.min(dailyLimit, 100)`): REJECTED** (no refund cap or replacement threshold). Return refund outcome in `DELETE` response. | **User-Approved** (daily cap removed everywhere). |
| **RQ-3** | `delivery_attempts` column on `send_messages` | **REJECTED.** Do NOT add `delivery_attempts`, its CHECK, or any substitute persistent attempt counter. Enforce 5-attempt target via BullMQ (`attempts: 5`, `job.attemptsMade`) and document Redis-loss/crash-loop limitations honestly. | **User-Decision (Rejected)**. |
| **RQ-4(1)/(2)** | `send_usage_daily.sent` & 5-min reconciliation | **Both Approved:** Reuse existing `send_usage_daily.sent` (zero extra columns) as accepted-recipient quota counter; add 5-minute `send-quota-reconcile` job (reconciling both Redis undercounts and outage-missed refunds safely via `PQ-2`). | **User-Approved**. |
| **PQ-1 (Option A) + Hardening 5.1** | Zero-schema-change `send_idempotency` ownership & stale-`pending` (`> 60s`) recovery | **Option A Approved:** Reuse existing `send_idempotency.message_id CHAR(36) NOT NULL` (unique ownership token) and `updated_at DATETIME(3) NOT NULL` (20s heartbeat via MySQL `NOW(3)` exclusively); zero new columns. Atomic conditional `UPDATE` reclaim supports the exact **two** approved paths (stale `pending > 60s` + expired `accepted > 24h` per `IQ-2` Option 2A; `failed` never reclaimed per `IQ-1` Option 1A), heartbeat-loss abort, fenced commit & cleanup. | **User-Approved (Option A)** (+ `IQ-1` 1A, `IQ-2` 2A & `Option 3-A`). |
| **`IQ-1`** | Reclaiming `send_idempotency` rows with `status = 'failed'` | **Option 1A Approved:** **Never** reclaim `status = 'failed'` rows. Any request reusing a key associated with a legacy `failed` record strictly receives `422 IDEMPOTENCY_KEY_REUSED`. Zero `OR status = 'failed'` reclaim condition. Preserves `PQ-1` Option A zero-schema-change design. | **User-Approved (Option 1A)**. |
| **`IQ-2`** | Reclaiming expired `accepted` (`status = 'accepted' AND expires_at <= NOW(3)`) rows | **Option 2A Approved:** Allow inline atomic conditional `UPDATE` reclaim of expired `accepted` rows after 24h (Path 2 alongside Path 1 stale `pending > 60s`). Fresh UUID ownership token in `message_id`, updated `request_hash`, 20s `NOW(3)` heartbeat, token-fenced commit/cleanup, zero schema change. All 8 post-24h risk cases explicitly documented (not duplicate-safe / not exactly-once). | **User-Approved (Option 2A)**. |
| **30-Day Retention (`Option 3-A`)** | Scope of 30-day retention/scheduling window vs `send_idempotency` | **Option 3-A Approved:** The 30-day retention/scheduling period refers strictly to `send_messages` (BRD §28 and `D3`), NOT to `send_idempotency`. **No** `send_idempotency` 30-day retention policy or background purge job is added; preserves `IQ-2` Option 2A inline atomic reclaim after 24 hours. *(Option 3-B rejected / not implemented.)* | **User-Approved (Option 3-A)**. |
| **PQ-2 (Option A) + Hardening 5.2** | Redis outage resilience during `DELETE` & durable `send_quota_refunds` ledger | **Schema & API Behavior Approved (Option A):** Add dedicated non-partitioned `send_quota_refunds` ledger (`id BIGINT AUTO_INCREMENT PK`, `message_id UNIQUE`, `tenant_id FK`, `quota_day DATE`, `units INT UNSIGNED CHECK > 0`, `created_at`, `reconciled_at NULL`) + Redis watermark hash `send:quota:wm:<tenantId>:<YYYY-MM-DD>`. `DELETE` always commits in MySQL and returns `200 OK` with `quotaSyncStatus` even during Redis outage; zero extra columns on `send_usage_daily` or `send_messages`. **Rev.6 Redis Protocol (Branch B Correction Completed):** Preserves Rev.5 two-component design (`baseKey` + `inflightKey` 6m lease + `wmKey { hwm, rwm, epoch }` + `LUA_COMMIT_QUOTA`) and fixes Branch B so `LUA_COMMIT_QUOTA` keeps `inflightKey[reservationId]` intact on `{ -2, "resync_floor" }` and follow-up `LUA_RAISE_QUOTA_FLOOR(..., completedReservationId?)` deletes it atomically across `hydrated`, `raised`, and `unchanged` (keeping it intact only on error or `{ -2, "stale_snapshot" }`). | **Schema & Behavior: User-Approved (Option A); Rev.6 Redis Protocol (incl. Branch B Fix): Plan Correction Completed — Pending Technical Review & Separate Explicit User Approval (NOT Finally Approved)**. |
| **Real Integration Tests** | Real MySQL 8 + Real Redis concurrency/locking verification | Dedicated real-integration Jest harness (no Prisma/ioredis/BullMQ mocks, migrated local MySQL 8 via `prisma migrate deploy`, local Redis 7+) covering all 10 `IQ-1`/`IQ-2`/`PQ-1` idempotency scenarios, all `PQ-2` Epoch Invariant + `95/100/reserve 10/floor raise/reject/release` + 5 Branch B scenarios, and SQL constraints. | **Required by Plan Review (Rev.5 / Updated Rev.6 — Pending Stage 1 Approval)**. |

### B.1 Preserved Codebase Audit Findings (`F1`–`F18`)
All 18 verified codebase findings from Rev.1 & Rev.2 remain in scope:
- **F1:** `src/apps/worker.ts:77-175` lacks a `QUEUE_NAMES.SEND_DELIVERY` dispatch branch (all send jobs silently dropped as `completed`).
- **F2:** `src/modules/send/emails/email.repository.ts` and `src/modules/send/send.jobs.ts` are 0 bytes; `send_messages`, `send_events`, `suppressions`, and `send_usage_daily` are missing from Prisma/migrations.
- **F3:** `src/modules/send/tiers/tier.repository.ts:247-287` `isVerifiedDomain()` catches errors and returns `true` (fails open — BR-19 violation); must be removed.
- **F4:** `src/modules/send/emails/email.service.ts:150-157` checks `ctx.actor.domain` instead of `ctx.actor.domainId` (set by `api-key-auth.ts:199`) — domain lock bypassed.
- **F5:** `src/modules/send/emails/email.service.ts:137-140, 171` checks only `to[0]` for trial accounts and ignores `to[1..n]`, `cc`, `bcc`, and `sandbox` keys (`FR-API-14`, `BR-16`).
- **F6:** `src/modules/send/emails/email.service.ts:17-20, 60-135` uses in-memory `Map` fallback, never enforces 24h `expiresAt`, omits `headers`/new fields from hash, claims `pending` before pre-checks (wedging keys 24h on 403/429), and has no crash-recovery mechanism for stale `pending` rows.
- **F7:** `src/modules/send/emails/email.service.ts:188-198` puts full `...input` into BullMQ Redis job and ignores `scheduledAt` delay.
- **F8:** `tier.service.ts:436-463` & `error-handler.ts` omit `Retry-After` on `429 DAILY_LIMIT_EXCEEDED`.
- **F9:** `email.routes.ts:15-45` exposes `flexibleSendAuth` (user JWT) and lacks `/batch`, `GET /:id`, `DELETE /:id`.
- **F10:** `MailServer` has no `submit` or `getSubmissionStatus`; `MAIL_SERVER_PROVIDER="real"` throws until MTA software is selected.
- **F11:** `domains.public.ts:104-126` `isSendable()` lacks `status`/`verifiedAt` guard (vulnerable to post-takeover stale SPF/DKIM from `dns-check.service.ts:398-404`) and lacks a name-lookup helper.
- **F12:** `src/core/errors/schema-localization.test.ts:125-135` directly tests `sendEmailSchema` for localized `EMAIL_CONTENT_REQUIRED`.
- **F13:** `s3.storage.ts:48-59` & `local.storage.ts:52-59` catch all errors in `get()` and turn them into `404 NOT_FOUND`; `ObjectStorage` lacks `list()`; `s3.storage.ts:12-22` constructs a new `S3Client` per call.
- **F14:** `encryption.ts:15-25` hex-encodes ciphertext (`2x` size overhead on 7 MiB attachments → ~18.8 MiB) — solved by approved `encryptBuffer`/`decryptBuffer` (`UQ-5b`).
- **F15:** `error-handler.ts:99-106` does not catch Express `PayloadTooLargeError` (`413`, `entity.too.large`), returning `500` — solved by approved `413 PAYLOAD_TOO_LARGE` fix (`UQ-5a`).
- **F16:** `tier.service.ts:417-504` `releaseDailyQuota()` has no release idempotency token, no `>= 0` floor in Redis `DECRBY`, a UTC midnight-crossing wrong-day bug, and a production in-memory `Map` fallback on Redis failure — solved by approved `UQ-4(b)` + Lua hardening.
- **F17:** `outbox-relay.ts:52-88` head-of-line blocks all modules on a single throwing listener and cannot recover 30-day scheduled jobs lost to a later Redis flush — solved by `send-delivery-reconcile` (and explains why `outbox_events` cannot safely drive Redis-outage refund retries under §5.2).
- **F18:** `api-key-auth.ts:9,68-103` caches `tenantStatus` in Redis for 60s — accepted and documented under `UQ-6(c)`.

---

## C. Additional Technical Analysis (Five Core Concerns + Section 5 Hardening)

### C.1 Concern 1 — Queue Failure After Database Commit (`UQ-1` Confirmed, `RQ-3` Updated)

- **Failure scenario:** After MySQL commits `send_messages` (`status = 'queued'`) and `send_usage_daily`, fast-path BullMQ `queue.add()` / `queue.addBulk()` fails completely or partially (Redis outage, network blip, API crash post-commit, or Redis flush days later during a 30-day scheduled delay).
- **Current project behavior & source evidence:** No `send_messages` table, no `send-delivery` worker branch; `outbox-relay.ts:52-88` head-of-line blocks other modules; `meetings.prisma:179-184` (`system_locks`) and `calendar.jobs.ts:31-51` (`FOR UPDATE NOWAIT`) are established single-runner patterns; `KNOWN_LIMITATIONS_AND_RISKS.md:64` documents that BullMQ crons disappear on Redis flush until restart.
- **Design (aligned with confirmed `UQ-1`, `UQ-2`, and `RQ-3` rejection of `delivery_attempts`):**
  1. **Commit point = MySQL transaction commit.** Once committed, accepted messages stay `status = 'queued'`, quota is retained, `send_idempotency` is `'accepted'`, and the API returns `202` (or `207` for partial batch).
  2. **Fast-path enqueue:** Immediately post-commit, call `queue.add("deliver-email", { messageId }, { jobId: messageId, delay, attempts: 5, backoff: { type: "exponential", delay: 1000 } })` (or `queue.addBulk(...)` for accepted batch items). If fast-path fails (partially or fully), log structured alert (`send_enqueue_fastpath_failed`, `{ tenantId, total, failedCount }`) and emit monitoring alert via `src/core/monitoring/alert-sink.ts` — do **not** release quota, delete payloads, or return 5xx.
  3. **Durable recovery (`reconcileSendDelivery`):** Runs every 1 minute via `QUEUE_NAMES.MAINTENANCE` cron (`send-delivery-reconcile`) **and** via worker startup + 60s `setInterval` fallback (surviving Redis flushes), single-runner guarded by `system_locks` (`name = 'send_delivery_reconcile'`, `FOR UPDATE NOWAIT`).
  4. **Scan & partition pruning:** Pages up to 200 rows per batch using `send_messages_status_created_at_idx (status, created_at)` over `created_at >= NOW(3) - INTERVAL 31 DAY` (prunes all older monthly partitions while covering the 30-day max scheduling horizon + 1-day buffer):
     - **Pass 1 (`status = 'queued'` AND `created_at <= NOW(3) - INTERVAL 30 SECOND`):**
       - `job = await sendDeliveryQueue.getJob(row.id)`
       - `waiting` / `delayed` / `active` / `prioritized` → skip (no duplicate).
       - `failed` → BullMQ exhausted 5 attempts yet DB stayed `queued` → atomically mark `status = 'failed'` (conditional `WHERE status = 'queued'`) and delete ObjectStorage payload.
       - `null` (missing/lost) or `completed` (stale finished job) → remove if `completed`, compute `delay = row.scheduledAt ? Math.max(0, row.scheduledAt - now) : 0`, re-enqueue `{ messageId: row.id }` with `jobId = row.id`, `attempts: 5`, exponential backoff.
     - **Pass 2 (`status = 'sending'` AND `claimed_until < NOW(3)` — expired crashed claims per `UQ-2`):**
       - Probe `mailServer.getSubmissionStatus?.(row.id)`:
         - `"accepted"` → finalize `status = 'sent', claim_token = NULL, claimed_until = NULL` + insert `send_events(type='sent', smtpResponse)` in 1 tx (guarded by `status='sending' AND claim_token = row.claimToken`) and delete payload.
         - `"not_found"` or `"unknown"` → inspect `job = await sendDeliveryQueue.getJob(row.id)`:
           - If `job` exists and its state is `failed` (BullMQ exhausted 5 attempts or stalled-limit) → finalize `status = 'failed', claim_token = NULL, claimed_until = NULL` (guarded by `claim_token`) and delete payload.
           - Otherwise (job still waiting/delayed/active with remaining BullMQ attempts, OR job missing/completed after Redis loss): reset `status = 'queued', claim_token = NULL, claimed_until = NULL` (guarded by `claim_token`), log structured warning + alert (`send_stale_claim_recovered`), and if `job` is `null` or `completed` (remove if `completed`), re-enqueue `{ messageId: row.id }` with `jobId = row.id`, `attempts: 5`, exponential backoff.
- **Explicit durability limitation under `RQ-3` (no `delivery_attempts` column):** If Redis loses job metadata (flush/eviction) after some failed attempts, or if a worker repeatedly hard-crashes (`SIGKILL`/OOM) mid-claim and the BullMQ job disappears, Pass 1/Pass 2 cannot determine prior attempt counts from MySQL and re-enqueues with a fresh BullMQ `attempts: 5` budget (see Section J.1 for full risk analysis).
- **Schema/architecture impact:** Adds secondary index `send_messages_status_created_at_idx (status, created_at)` on `send_messages`; reuses existing `system_locks` and `alert-sink.ts`. Job payload stays strictly `{ messageId }`.
- **Required tests:** Post-commit `queue.add` throw → returns `202`, retains quota, logs alert, reconciler enqueues after 30s grace → `FakeMailServer` delivers once; 25-day scheduled job lost from Redis → re-enqueued with remaining delay; `failed` BullMQ job reconciled to `failed` (Pass 1 & Pass 2); active/delayed job skipped; `system_locks` `NOWAIT` prevents concurrent reconcilers.

---

### C.2 Concern 2 — Worker Race Condition and Duplicate Concurrent Processing (`UQ-2` Confirmed, `RQ-3` Updated)

- **Failure scenario:** Two workers process the same `messageId` simultaneously (e.g., BullMQ stalled-job redelivery while Worker 1 is still alive after a GC pause). Both observe `status = 'queued'` and would both submit to `MailServer`.
- **Current project behavior & source evidence:** `send.jobs.ts` is empty. Precedents: `notifications` (`notification.jobs.ts:148-154`) and `calendar_invitation_deliveries` (`calendar.delivery.ts:293-298`). User approved **`UQ-2 Option A`** (`sending`, `claim_token CHAR(36)`, `claimed_until DATETIME(3)`, exposing `sending` publicly on `GET /v1/emails/:id`) and explicitly rejected **`RQ-3`** (`delivery_attempts`).
- **Design — DB-Authoritative Atomic Claim Lease (`UQ-2`):**
  1. **Short Claim Transaction (TX-1, no network I/O):**
     - Generate `claimToken = crypto.randomUUID()`. Read DB time `NOW(3)` (avoiding worker clock skew, matching `calendar.repository.ts:134`) and set `claimedUntil = dbNow + 5 minutes` (`SEND_CLAIM_LEASE_MS = 300_000`).
     - Execute single atomic conditional update:
       ```sql
       UPDATE send_messages
       SET status = 'sending',
           claim_token = ?,
           claimed_until = ?
       WHERE id = ? AND tenant_id = ? AND created_at = ?
         AND status = 'queued'
         AND (scheduled_at IS NULL OR scheduled_at <= NOW(3))
       ```
     - If `affectedRows !== 1`: another worker already owns the row, or it was cancelled/sent/suppressed/failed, or it fired early → **return immediately** (0 `MailServer.submit` calls). Notice this also guarantees that if `DELETE /v1/emails/:id` succeeded in MySQL while BullMQ job removal failed during a Redis outage (§5.2), the worker sees `status = 'cancelled'` (`affectedRows === 0`) and NEVER delivers the cancelled message!
  2. **Re-Check & Submission (STRICTLY OUTSIDE any DB transaction):**
     - Re-check fresh DB `tierService.assertCanSend(message.tenantId)` (bypasses 60s API-key cache), fresh `isSendable(workerCtx, message.domainId)` (`UQ-6b`), and active `suppressions` across `to`/`cc`/`bcc`.
     - Fetch & decrypt `ObjectStorage` payload (`send-payloads/<tenantId>/<messageId>.enc`).
     - Enforce monotonic self-fence & hard `MailServer.submit()` timeout (`60s` << `5 min` lease) so a stalled worker aborts before its lease expires.
     - Call `mailServer.submit({ messageId, ... })`.
  3. **Token-Fenced Finalization (TX-2, short transaction):**
     - Determine finality using BullMQ attempt metadata: `const maxAttempts = job.opts.attempts ?? 5; const isFinalAttempt = (job.attemptsMade + 1) >= maxAttempts;`.
     - Every state transition gates on `WHERE id = ? AND tenant_id = ? AND created_at = ? AND status = 'sending' AND claim_token = ?`:
       - **Submitted:** `SET status = 'sent', claim_token = NULL, claimed_until = NULL`; ONLY if `affectedRows === 1`, insert `send_events(type='sent', smtpResponse)` in the same tx; post-commit delete ObjectStorage payload.
       - **Post-acceptance suppression:** `SET status = 'suppressed', claim_token = NULL, claimed_until = NULL`; ONLY if `affectedRows === 1`, insert `send_events(type='suppressed')` in the same tx; post-commit delete payload.
       - **Permanent / policy failure (`sendingPaused`, tenant blocked/suspended/restricted, `!isSendable`, `MailServerValidationError`, `permanent_rejected`, `404` missing/corrupt payload) OR `isFinalAttempt` (attempt 5 exhausted):** `SET status = 'failed', claim_token = NULL, claimed_until = NULL`; post-commit delete payload; throw `UnrecoverableError` (for permanent) or rethrow (on attempt 5).
       - **Transient retryable failure (`!isFinalAttempt`, attempts 1–4):** Release claim back to `SET status = 'queued', claim_token = NULL, claimed_until = NULL` (keeping ObjectStorage payload intact) and rethrow so BullMQ retries with exponential backoff.
       - If `affectedRows === 0` (lease expired and another worker/reconciler already took over): log warning and stop without inserting duplicate events.
  4. **Interaction with `DELETE /v1/emails/:id`:** `DELETE` requires `status = 'queued' AND scheduled_at > dbNow`. Once a worker claims `queued → sending`, `DELETE` atomically receives `affectedRows === 0` → `409 EMAIL_NOT_CANCELLABLE`.
  5. **Public API contract (`UQ-2` confirmed):** `GET /v1/emails/:id` returns `"status": "sending"` verbatim while a worker is actively submitting (never exposes `claim_token` or `claimed_until`).
  6. **Stale claim recovery:** Handled by `send-delivery-reconcile` Pass 2 (Section C.1) once `claimed_until < NOW(3)`.
- **Schema / Schema Lessons update:** Documented explicitly in Section E (`send_messages.status` gains `'sending'`, plus `claim_token CHAR(36) NULL` and `claimed_until DATETIME(3) NULL`; **no** `delivery_attempts` column).
- **Required tests:** Two concurrent workers racing on the same `messageId` (barrier inside `submit`) → only 1 claims & submits; worker crash while `sending` → `claimed_until` expires → reconciler probes `getSubmissionStatus` & recovers cleanly; `GET /v1/emails/:id` returns `"sending"` during active submit (without leaking `claim_token`/`claimed_until`); `DELETE` racing with active `sending` claim → `409 EMAIL_NOT_CANCELLABLE`; cancelled message whose BullMQ job was not removed due to Redis outage → worker skips (`affectedRows === 0`, 0 submits).

---

### C.3 Concern 3 — Exactly-Once Submission and Uncertain MailServer Outcomes (`UQ-3` Confirmed)

- **Failure scenario:** Worker calls `mailServer.submit(...)`, MTA accepts the message, and TCP drops/times out before returning `250 OK`. Worker observes an uncertain outcome (`outcome_unknown`).
- **Technical reality (no false exactly-once claims):** Caller code alone cannot guarantee exactly-once delivery over an unreliable network. Under confirmed **`UQ-3 (A)`**, the worker performs **at-least-once retry targeting 5 attempts (exponential backoff) using the identical `messageId`**, relying on the MailServer contract below to make retries duplicate-free. **Production Release Gate:** A real production MTA adapter MUST implement server-side deduplication by `messageId` and/or `getSubmissionStatus(messageId)` before production launch; otherwise mid-response network drops carry an explicit residual duplicate-delivery risk.
- **`MailServer` contract (`src/integrations/mail-server/`):**
  1. `submit(input: SubmitMessageInput): Promise<SubmitMessageResult>`:
     - Passes `input.messageId` (`send_messages.id`) as the stable submission idempotency key (normatively mapped to `Idempotency-Key` / `X-MailReal-Message-Id` / `Message-ID: <messageId@fromDomain>`).
     - Normative `[REAL-MS]` contract: re-submitting the same `messageId` within the retry window (≥ 24h) MUST deduplicate on the server and return `{ smtpResponse, deduplicated?: true }` without sending a second email.
  2. `getSubmissionStatus?(messageId: string): Promise<{ status: "accepted"; smtpResponse: string } | { status: "not_found" } | { status: "unknown" }>`:
     - Optional lookup probed by the worker (and reconciler on stale `sending` claims) whenever an attempt hits `outcome_unknown`:
       - `"accepted"` → DO NOT re-submit; finalize `sent` + `send_events(type='sent', smtpResponse)` and scrub payload.
       - `"not_found"` → release claim to `queued` (attempts 1–4) or finalize `failed` (attempt 5).
       - `"unknown"` (or method absent) → retry up to BullMQ's 5 attempts with the same `messageId` (`UQ-3`).
  3. Structured `MailServerSubmissionError(kind, message, smtpCode?)`:
     - `permanent_rejected` (and `MailServerValidationError`): definitively rejected → mark `failed`, scrub payload, `UnrecoverableError` (0 retries).
     - `transient_not_accepted` (connect refused, SMTP 4xx deferral): definitively not accepted → release claim to `queued` (attempts 1–4) or `failed` (attempt 5).
     - `outcome_unknown` (timeout/disconnect after send started, or untyped `Error`): probe `getSubmissionStatus(messageId)` before deciding `sent` vs retry (attempts 1–4) vs `failed` (attempt 5).
  4. `FakeMailServer` implementation: synchronous atomic deduplication keyed by `messageId`, `getSubmissionStatus(messageId)` backed by `submittedMessages` map, metadata-only `calls` log (no raw body/attachments), failure-injection helpers for all 3 error kinds (including "accept-then-throw `outcome_unknown`"), cleared in `reset()`.
- **Required tests:** Accept-then-timeout `outcome_unknown` → `getSubmissionStatus` returns `"accepted"` → worker marks `sent` + 1 event without calling `submit` twice; `outcome_unknown` with `"not_found"` → retries and delivers once; `outcome_unknown` with `"unknown"` → retries up to 5 attempts with identical `messageId` (`FakeMailServer` deduplicates); `permanent_rejected` → immediate `failed` (`UnrecoverableError`).

---

### C.4 Concern 4 — Quota Reservation, `send_usage_daily.sent`, Cancellation Refunds (`RQ-2`, `RQ-4`) & Redis-Outage Resilience (§5.2)

- **Confirmed quota rules:**
  - **Counting unit (`UQ-6a`):** Unique deduplicated recipients across `to ∪ cc ∪ bcc` per accepted message; batch total = sum across **accepted** messages only (`0` for invalid/rejected items).
  - **Redis outage on send (`UQ-4b`):** In `NODE_ENV !== "test"`, Redis failure during quota reservation **fails closed** with `503 SERVICE_UNAVAILABLE` (in-memory fallback restricted strictly to `NODE_ENV === "test"`).
  - **Durable DB backing (`RQ-4(1)`):** Add `send_usage_daily` with **exact Schema Lessons columns** (`tenant_id`, `day DATE`, `sent`, `delivered`, `bounced`, `complained`; PK `(tenant_id, day)`; non-negative CHECKs; FK `tenants(id) CASCADE` — **zero extra columns**). Explicitly document that `send_usage_daily.sent` represents **quota-accounted accepted unique recipients** (incremented transactionally on acceptance, decremented transactionally only on eligible `DELETE` refunds), NOT necessarily delivered recipients.
  - **Cancellation refund eligibility (`RQ-2` — Daily Refund Cap Rejected):** Governed strictly by **two approved conditions** plus atomic single-winner cancellation:
    1. **Same UTC calendar day:** `utcDay(message.createdAt) === utcDay(dbNow)`.
    2. **At least 60 seconds before scheduled delivery:** `scheduledAt.getTime() - dbNow.getTime() >= 60_000`.
    - Both conditions are evaluated against one authoritative MySQL `NOW(3)` timestamp (`dbNow`) captured inside the `DELETE` transaction (eliminates API-node clock skew).
    - **No daily refund cap** and no substitute arbitrary refund limit.
    - If a future scheduled `queued` message does not meet either condition (cancelled on a later UTC day, or `< 60s` before `scheduledAt`), cancellation still succeeds (`200 OK`, `status: "cancelled"`) with `quotaRefunded: false, refundedUnits: 0`.

#### C.4.1 Redis Outage Resilience During `DELETE /v1/emails/:id` & Approved `send_quota_refunds` Ledger (`PQ-2` Option A)
- **Requirement:** Cancellation of a scheduled message must NEVER fail or return `503` due to a Redis outage. MySQL is the authoritative source of truth for both cancellation and quota refunds; Redis synchronization failure must never reverse a committed cancellation.
- **Why existing tables alone cannot safely reconcile Redis after an outage refund (exact technical rationale for `PQ-2`):**
  1. **Blind `MAX(redisUsage, databaseSent)` fails after an outage refund:** If `DELETE` decrements `send_usage_daily.sent` (`50 → 45`) while Redis is unavailable, and Redis recovers with its pre-outage AOF counter (`50`), `MAX(50, 45) = 50` permanently preserves the stale higher Redis value.
  2. **Blind overwrite `redis = databaseSent` is unsafe under concurrency:** Overwriting Redis when `redis > databaseSent` would erase concurrent in-flight reservations (violating `RQ-4(2)`) and lose requests that start and commit between the reconciler's DB read and Redis write.
  3. **Existing tables lack durable per-refund identity:** `send_messages` has no `cancelled_at`/`quota_refunded` columns, `send_usage_daily` stores only aggregate `sent` (`RQ-4(1)` forbids extra columns on it), and `outbox_events` head-of-line blocks other platform modules on throwing handlers (`F17`).
- **Approved Schema Requirement — Non-Partitioned `send_quota_refunds` Ledger (`PQ-2` Option A):**
  - `id BIGINT AUTO_INCREMENT PRIMARY KEY`
  - `message_id CHAR(36) NOT NULL UNIQUE` (`send_quota_refunds_message_id_uq` — DB-level at-most-once guarantee per message)
  - `tenant_id CHAR(36) NOT NULL` (`FOREIGN KEY (tenant_id) REFERENCES tenants(id) ON DELETE CASCADE`)
  - `quota_day DATE NOT NULL` (UTC calendar day of the message's `created_at` / quota consumption)
  - `units INT UNSIGNED NOT NULL` with `CONSTRAINT send_quota_refunds_units_chk CHECK (units > 0)`
  - `created_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)`
  - `reconciled_at DATETIME(3) NULL`
  - Indexes: `(reconciled_at, quota_day, id)` and `(tenant_id, quota_day, id)`. **Non-partitioned.** **Zero columns added to `send_usage_daily` or `send_messages`.**
- **End-to-End Transactional `DELETE /v1/emails/:id` Flow:**
  1. **Authoritative MySQL Transaction (always succeeds even if Redis is offline):**
     - Capture authoritative MySQL clock `dbNow` (`SELECT NOW(3)`).
     - Lock & cancel: `UPDATE send_messages SET status = 'cancelled' WHERE id = ? AND tenant_id = ? AND created_at = ? AND status = 'queued' AND scheduled_at IS NOT NULL AND scheduled_at > ?`. If `affectedRows === 0` → `409 EMAIL_NOT_CANCELLABLE`.
     - Evaluate `RQ-2` eligibility strictly against `dbNow`: `eligible = (utcDay(message.createdAt) === utcDay(dbNow)) && (message.scheduledAt.getTime() - dbNow.getTime() >= 60_000)` (no daily refund cap).
     - If `eligible`:
       - Compute `refundUnits = |unique(to ∪ cc ∪ bcc)|` (`>= 1`).
       - Decrement `UPDATE send_usage_daily SET sent = GREATEST(0, sent - ?) WHERE tenant_id = ? AND day = ?` (acquires InnoDB `X` row lock on `(tenant_id, day)` until commit, strictly serializing all refund ledger inserts for that tenant+day).
       - Insert `INSERT INTO send_quota_refunds (message_id, tenant_id, quota_day, units, reconciled_at) VALUES (?, ?, ?, ?, NULL)` (`UNIQUE (message_id)` prevents duplicate refunds even under concurrent cancellation races).
     - Commit MySQL transaction.
  2. **Best-Effort Post-Commit Redis Refund (`LUA_APPLY_REFUND`) — Never Fails or Reverses `DELETE`:**
     - If `eligible`: call `LUA_APPLY_REFUND(baseKey, wmKey, relKey="send:quota:rel:cancel:<messageId>", units=refundUnits, refundId=ledger.id, ttl=172800)` (exact Lua contract in Section C.4.2).
     - If Redis succeeds: best-effort `UPDATE send_quota_refunds SET reconciled_at = NOW(3) WHERE id = ?` → `quotaSyncStatus = "applied"`.
     - If Redis is unavailable or throws: log structured warning (`send_cancel_redis_refund_pending`, `{ tenantId, messageId, refundId, refundUnits }`), leave `reconciled_at = NULL`, set `quotaSyncStatus = "pending_reconciliation"`, and **return `200 OK`**.
  3. **Best-Effort Post-Commit BullMQ Job Removal & Payload Cleanup:**
     - Try `await sendDeliveryQueue.getJob(messageId)?.remove()` and `payloadStore.delete(...)`. If Redis is unavailable and job removal fails, log structured warning and continue — the worker's atomic DB claim (`WHERE status = 'queued'`) still prevents delivery of any `cancelled` message.
  4. **Authoritative `DELETE` Response (`200 OK`):**
     ```json
     {
       "id": "<messageId>",
       "status": "cancelled",
       "quotaRefunded": true,
       "refundedUnits": 3,
       "quotaSyncStatus": "applied"
     }
     ```
     - `quotaRefunded` and `refundedUnits` ALWAYS reflect the durable MySQL transaction result; `quotaSyncStatus` is `"applied"` (Redis updated immediately), `"pending_reconciliation"` (MySQL committed refund, Redis sync pending reconciler), or `"not_applicable"` (`quotaRefunded: false`).

#### C.4.2 Corrected Concurrency-Safe Redis Reservation, Release, Watermark & Reconciliation Protocol (`RQ-4(2)` + `PQ-2` Option A — Rev.6 Branch B Correction)

> **Governance & Approval Boundary (`PQ-2`):** The `send_quota_refunds` schema and `DELETE` outage-resilience API behavior are **User-Approved (`PQ-2` Option A)**. The two-component Redis protocol below — including the **Rev.6 Branch B correction** — reflects a **plan correction completed** and is **pending separate technical review and explicit user approval** (NOT finally approved by the user and NOT Stage 1 approval).

- **Why Rev.4 Had a Concurrency Bug (Root Cause of the `95 / 100 / reserve 10 / floor raise / reject / release → 85` Race):**
  - In Rev.4, a single Redis counter (`quotaKey`) mixed **committed usage** and **temporary in-flight reservations**. If Redis started from stale/lost state `0` while MySQL had `send_usage_daily.sent = 95` (`dailyLimit = 100`):
    1. Request R1 reserved `10` → `quotaKey = 10`.
    2. `LUA_RAISE_QUOTA_FLOOR` raised `quotaKey` to `95` (overwriting R1's `10`).
    3. R1's MySQL guarded `UPDATE` failed (`95 + 10 > 100`) and rolled back.
    4. R1 ran `LUA_RELEASE_QUOTA(10)`, which blindly subtracted `10` from `95` → **`85` (false undercount of 10!)**.
  - A release-deduplication key alone cannot prevent this because R1's release only ran once — the bug is subtracting from a counter that no longer contained R1's units!

- **Why Rev.5 Had a Branch B Edge Case (Root Cause of Premature `HDEL` During Floor Resync):**
  - In Rev.5, `LUA_COMMIT_QUOTA` unconditionally ran `HDEL inflightKey reservationId` *before* checking whether Branch B required a floor resync (`postCommitMaxRefundId < curRwm`). If `LUA_COMMIT_QUOTA` returned `{ -2, "resync_floor" }` and the subsequent `readQuotaSnapshot` + `LUA_RAISE_QUOTA_FLOOR` failed (Redis blip, API crash, or `stale_snapshot`), the reservation had already been removed from `inflightKey` while `baseKey` had not yet been resynchronized — creating a temporary undercount gap until the next 5-minute `send-quota-reconcile` tick.
  - **Rev.6 Fix:** Never run `HDEL inflightKey reservationId` in Branch B before checking `postCommitMaxRefundId < curRwm`; keep `reservationId` intact when returning `{ -2, "resync_floor" }`, pass optional `completedReservationId` to the follow-up `LUA_RAISE_QUOTA_FLOOR`, and perform `HDEL inflightKey completedReservationId` atomically inside `LUA_RAISE_QUOTA_FLOOR` across **all** valid non-error outcomes (`hydrated`, `raised`, **and `unchanged`** when `curBase >= dbSent`), keeping it intact ONLY if `LUA_RAISE_QUOTA_FLOOR` errors or returns `{ -2, "stale_snapshot" }`.

- **Rev.5/Rev.6 Protocol — Separating Committed Usage (`baseKey`) from Active In-Flight Reservations (`inflightKey`) + Monotonic `epoch` (Zero Additional SQL Schema):**
  For each `(tenantId, utcDay)` (all keys carry matching 48-hour TTL `172800s`):
  1. **`baseKey` = `send:quota:<tenantId>:<YYYY-MM-DD>`** (integer `>= 0`):
     - Tracks **committed quota usage** (`send_usage_daily.sent`).
     - Mutated ONLY by hydration (`LUA_HYDRATE_QUOTA`), post-commit settlement (`LUA_COMMIT_QUOTA`), refunds (`LUA_APPLY_REFUND`), and floor raises (`LUA_RAISE_QUOTA_FLOOR`).
     - **NEVER incremented at pre-commit reservation time and NEVER decremented by `LUA_RELEASE_QUOTA`!**
  2. **`inflightKey` = `send:quota:inflight:<tenantId>:<YYYY-MM-DD>`** (Redis Hash):
     - Maps each active `<reservationId>` → `"<units>:<expiresAtMs>:<reservedEpoch>"`.
     - Lease duration = **`360_000 ms` (6 minutes)** — intentionally longer than the 5-minute `send-quota-reconcile` interval so a post-commit Redis blip or failed Branch B floor resync never creates a temporary undercount gap before reconciliation, while a `SIGKILL`ed API process auto-expires cleanly.
     - Effective usage checked on every reservation is:
       $$\text{effectiveUsage} = \text{base} + \sum_{\text{non-expired } r \in \text{inflightKey}} r.\text{units}$$
     - Expired entries (`expiresAtMs <= redisNowMs`) are pruned atomically inside Lua using Redis server `TIME` (`redis.call('TIME')`, immune to API-node clock skew; `redis.replicate_commands()` enabled for Redis 5/6 compatibility, native in Redis 7+).
  3. **`wmKey` = `send:quota:wm:<tenantId>:<YYYY-MM-DD>`** (Redis Hash with 3 monotonic integer fields):
     - **`hwm` (Hydration Watermark):** Highest `send_quota_refunds.id` baked into `baseKey` by a consistent MySQL `FOR SHARE` snapshot. **NEVER** modified by `LUA_APPLY_REFUND`.
     - **`rwm` (Seen-Refund Watermark):** Highest `send_quota_refunds.id` applied (or observed while `baseKey` was absent) directly in Redis by `LUA_APPLY_REFUND`. Rejects stale MySQL snapshots (`snapshotMaxId < rwm`).
     - **`epoch` (Floor Generation Counter):** Incremented (`HINCRBY wmKey "epoch" 1`) **every time** `baseKey` is jumped to an absolute MySQL `dbSent` snapshot (`LUA_HYDRATE_QUOTA`, an actual raise in `LUA_RAISE_QUOTA_FLOOR`, or an absolute jump in `LUA_COMMIT_QUOTA`). Lets `LUA_COMMIT_QUOTA` detect whether a floor jump occurred during a reservation's lifetime so commits neither double-count nor lose units!
  4. **`relKey` = `send:quota:rel:cancel:<messageId>`**: At-most-once refund marker (`SET ... EX 172800 NX`). Pre-commit reservation releases need no separate dedupe key because `HDEL inflightKey reservationId` is intrinsically at-most-once!

- **Database Consistent Snapshot & Acceptance Transaction Boundaries:**
  - **`readQuotaSnapshot(tenantId, utcDay)`** (1-ms MySQL transaction, InnoDB `REPEATABLE READ`):
    1. `SELECT sent FROM send_usage_daily WHERE tenant_id = ? AND day = ? FOR SHARE` (**runs first** as a locking read; serializes strictly against every concurrent `DELETE` refund transaction for `(tenantId, utcDay)` which holds an `X` lock on `send_usage_daily` until after inserting `send_quota_refunds` and committing).
    2. `SELECT COALESCE(MAX(id), 0) AS maxRefundId FROM send_quota_refunds WHERE tenant_id = ? AND quota_day = ? FOR SHARE` (if Step 1 returns 0 rows, `dbSent = 0, maxRefundId = 0`).
    - **Proven MySQL Invariant:** Every refund for `(tenantId, utcDay)` with `id <= maxRefundId` IS reflected in `dbSent`, and every refund with `id > maxRefundId` is NOT reflected in `dbSent`.
  - **Acceptance MySQL Transaction** (deterministic lock order `send_idempotency` → `send_messages` → `send_usage_daily`; `DELETE` locks `send_messages` → `send_usage_daily` → `send_quota_refunds` — strict subset, deadlock-free):
    ```sql
    INSERT IGNORE INTO send_usage_daily (tenant_id, day, sent, delivered, bounced, complained)
    VALUES (?, ?, 0, 0, 0, 0);

    UPDATE send_usage_daily
    SET sent = sent + ?
    WHERE tenant_id = ? AND day = ? AND sent + ? <= ?;
    ```
    If `affectedRows === 0`: rollback tx, delete staged ObjectStorage payloads, invoke `LUA_RELEASE_QUOTA(inflightKey, reservationId)`, return `429 DAILY_LIMIT_EXCEEDED` + `Retry-After`.
    If `affectedRows === 1`: while still holding the `X` lock on `send_usage_daily (tenant_id, day)`, read `postCommitDbSent` (`SELECT sent ...`) and `postCommitMaxRefundId` (`SELECT COALESCE(MAX(id), 0) FROM send_quota_refunds WHERE tenant_id = ? AND quota_day = ? FOR SHARE`) inside the same tx (0.1ms indexed read, zero extra locks!), commit tx, and immediately run post-commit `LUA_COMMIT_QUOTA(...)`.

- **Exact Semantics of All 7 Atomic Redis Lua Scripts (Rev.6 Branch B Correction Included):**
  *(Shared Lua helper: `pruneAndSumInflight(inflightKey, nowMs)` scans `HGETALL inflightKey`, `HDEL`s entries with `expiresAtMs <= nowMs`, and sums remaining `units`. Per-tenant active concurrency is bounded by API-key rate limits — typically 1–50 entries, `< 0.05 ms`.)*
  1. **`LUA_HYDRATE_QUOTA(baseKey, wmKey, dbSent, snapshotMaxId, ttl=172800)`:**
     - If `EXISTS baseKey == 1` → return `{ 1, "already_exists" }`.
     - If `snapshotMaxId < (tonumber(HGET wmKey "rwm") or 0)` → return `{ -2, "stale_snapshot" }` (caller re-reads `readQuotaSnapshot` up to 3 times; fails closed `503` if still stale).
     - Atomically `SET baseKey dbSent EX ttl`, `HSET wmKey "hwm" snapshotMaxId`, `HINCRBY wmKey "epoch" 1`, `EXPIRE wmKey ttl`; return `{ 1, "hydrated" }`.
  2. **`LUA_RESERVE_QUOTA(baseKey, inflightKey, wmKey, reservationId, count, limit, leaseMs=360000, ttl=172800)`:**
     - If `EXISTS baseKey == 0` → return `{ -1, 0 }` (triggers `readQuotaSnapshot` + `LUA_HYDRATE_QUOTA`, then retries).
     - `effective = (tonumber(GET baseKey) or 0) + pruneAndSumInflight(inflightKey, redisNowMs)`.
     - If `effective + count > limit` → return `{ 0, effective }` (`429 DAILY_LIMIT_EXCEEDED`).
     - `curEpoch = tonumber(HGET wmKey "epoch") or 0`.
     - `HSET inflightKey reservationId (count .. ":" .. (redisNowMs + leaseMs) .. ":" .. curEpoch)` + `EXPIRE inflightKey ttl` (`baseKey` untouched!).
     - Return `{ 1, effective + count }`.
  3. **`LUA_RESERVE_BATCH_QUOTA(baseKey, inflightKey, wmKey, reservationId, limit, leaseMs=360000, ttl=172800, cost_0..cost_{k-1})`:**
     - Same `EXISTS baseKey == 0` hydration check; computes `effective = base + pruneAndSumInflight(inflightKey, redisNowMs)`; iterates `cost_0..cost_{k-1}` strictly in request order accepting while `effective + acceptedUnits + cost_j <= limit` (`RQ-1a`); if `acceptedUnits > 0`, writes single entry to `inflightKey` with `curEpoch` (`baseKey` untouched!) and returns `{ acceptedCount, effective + acceptedUnits, acceptedUnits }`.
  4. **`LUA_RELEASE_QUOTA(inflightKey, reservationId)` (Pre-Commit Rollback / MySQL Guard Failure / Storage Error):**
     - `return redis.call('HDEL', KEYS[1], ARGV[1])`.
     - **NEVER touches `baseKey`!** Intrinsically idempotent (`1` on first release, `0` on duplicate retries). Even if `LUA_RAISE_QUOTA_FLOOR` ran between reservation and release, releasing ONLY removes the `inflightKey` entry and NEVER decrements `baseKey`!
  5. **`LUA_COMMIT_QUOTA(baseKey, inflightKey, wmKey, reservationId, postCommitDbSent, postCommitMaxRefundId, ttl=172800)` (Post-Commit After MySQL Acceptance Tx Succeeds — Rev.6 Branch B Corrected):**
     - **Unified Epoch Invariant:** Whenever ANY script jumps `baseKey` to an absolute `dbSent` snapshot instead of applying a relative delta, it MUST check `snapshotMaxId >= rwm`, update `hwm = max(hwm, snapshotMaxId)`, AND increment `epoch += 1`.
     - Read `entry = HGET inflightKey reservationId` (**do NOT execute `HDEL` yet!**). If present, parse `(units, expiresAt, reservedEpoch)`.
     - If `EXISTS baseKey == 0`: if `entry ~= nil`, `HDEL inflightKey reservationId`; return `{ 1, "base_missing_will_hydrate" }` (next send cold-hydrates from MySQL, which already includes this commit).
     - Read `curBase = tonumber(GET baseKey) or 0`, `curEpoch = tonumber(HGET wmKey "epoch") or 0`, `curRwm = tonumber(HGET wmKey "rwm") or 0`, `curHwm = tonumber(HGET wmKey "hwm") or 0`.
     - **Branch A — Entry present AND `reservedEpoch == curEpoch` (normal case: no floor jump during flight):**
       - Atomically execute `HDEL inflightKey reservationId`.
       - If `postCommitMaxRefundId >= curRwm` AND `curBase + units < postCommitDbSent` (e.g., an earlier concurrent commit hasn't updated Redis yet): jump `SET baseKey postCommitDbSent KEEPTTL`, raise `hwm = max(curHwm, postCommitMaxRefundId)`, `HINCRBY wmKey "epoch" 1`, `EXPIRE wmKey ttl`; return `{ 1, "committed_jump" }`.
       - Otherwise: pure relative delta `INCRBY baseKey units` (preserving TTL / setting `ttl` if `-1`); return `{ 1, "committed_delta" }`.
     - **Branch B — Entry present AND `reservedEpoch < curEpoch` (floor jump occurred during flight) OR entry expired (`entry == nil`):**
       - **Check resync requirement BEFORE any `HDEL`:**
         - If `postCommitMaxRefundId < curRwm`: **DO NOT execute `HDEL inflightKey reservationId`** — keep the reservation entry **intact** in `inflightKey` and return **`{ -2, "resync_floor" }`**!
         - Caller immediately executes best-effort follow-up `readQuotaSnapshot(tenantId, utcDay)` + `LUA_RAISE_QUOTA_FLOOR(baseKey, inflightKey, wmKey, dbSent, snapshotMaxId, ttl=172800, completedReservationId=reservationId)` (retrying up to 3 times on `{ -2, "stale_snapshot" }`). If follow-up fails or stays stale, log warning and continue (`202`/`207` per `UQ-1`): `reservationId` remains intact in `inflightKey` (zero temporary undercount gap; 6-minute lease + 5-minute reconciler preserve safety).
       - Otherwise (`postCommitMaxRefundId >= curRwm`):
         - Atomically execute `HDEL inflightKey reservationId` (if `entry ~= nil`).
         - If `curBase < postCommitDbSent`: `SET baseKey postCommitDbSent KEEPTTL`, raise `hwm = max(curHwm, postCommitMaxRefundId)`, `HINCRBY wmKey "epoch" 1`, `EXPIRE wmKey ttl`; return `{ 1, "committed_post_floor" }`.
         - Otherwise (`curBase >= postCommitDbSent`): no-op on `baseKey` (`baseKey` already includes this commit — zero double-count!); return `{ 1, "already_reflected" }`.
     - *(If Redis fails during post-commit `LUA_COMMIT_QUOTA`: log warning and still return `202`/`207` per `UQ-1`; the 6-minute `inflightKey` entry keeps `effective` accurate until 5-minute `send-quota-reconcile` Phase 2 raises `baseKey`!)*
  6. **`LUA_APPLY_REFUND(baseKey, wmKey, relKey, units, refundId, ttl=172800)`:**
     - Operates strictly on `baseKey` (NEVER touches `inflightKey`):
     - If `EXISTS relKey == 1` → return `{ 1, "already_applied" }`.
     - Raise `rwm = max(rwm, refundId)` on `wmKey` (`EXPIRE wmKey ttl`).
     - If `EXISTS baseKey == 0` → `SET relKey 1 EX ttl NX`; return `{ 1, "not_hydrated_guarded_by_rwm" }`.
     - If `(tonumber(HGET wmKey "hwm") or 0) >= refundId` → `SET relKey 1 EX ttl NX`; return `{ 1, "already_in_hwm" }`.
     - Otherwise → `SET relKey 1 EX ttl NX`, `SET baseKey math.max(0, (tonumber(GET baseKey) or 0) - units) KEEPTTL`; return `{ 1, "decremented" }`.
  7. **`LUA_RAISE_QUOTA_FLOOR(baseKey, inflightKey, wmKey, dbSent, snapshotMaxId, ttl=172800, completedReservationId?)` (Reconciler Phase 2 & Branch B Follow-Up — Rev.6 Corrected):**
     - **Step 1 — Validate snapshot FIRST (before any mutation or `HDEL`):**
       - If `snapshotMaxId < (tonumber(HGET wmKey "rwm") or 0)`: **keep `completedReservationId` intact (do NOT execute `HDEL`)** and return `{ -2, "stale_snapshot" }` (caller retries `readQuotaSnapshot` up to 3 times; on failure/exhaustion, `completedReservationId` stays intact in `inflightKey` with zero premature removal and zero undercount gap).
     - **Step 2 — Snapshot validation (`snapshotMaxId >= rwm`) succeeded:**
       - Prune expired entries in `inflightKey` (`pruneAndSumInflight(inflightKey, redisNowMs)` — NEVER deletes other active entries!).
       - Determine outcome and **atomically execute `HDEL inflightKey completedReservationId` (whenever `completedReservationId` is non-empty) across ALL THREE non-error outcomes below:**
         - **Outcome `hydrated` (`EXISTS baseKey == 0`):** `SET baseKey dbSent EX ttl`, `HSET wmKey "hwm" snapshotMaxId`, `HINCRBY wmKey "epoch" 1`, `EXPIRE wmKey ttl`; if `completedReservationId` non-empty → `HDEL inflightKey completedReservationId`; return `{ 1, "hydrated" }`.
         - **Outcome `raised` (`curBase < dbSent`):** `SET baseKey dbSent KEEPTTL`, raise `hwm = max(curHwm, snapshotMaxId)`, **`HINCRBY wmKey "epoch" 1`**, `EXPIRE wmKey ttl`; if `completedReservationId` non-empty → `HDEL inflightKey completedReservationId`; return `{ 1, "raised" }`.
         - **Outcome `unchanged` (`curBase >= dbSent`):** Leave `baseKey`, `hwm`, and `epoch` untouched (never lowers `baseKey`, never bumps `hwm` or `epoch`), **AND if `completedReservationId` is non-empty → atomically execute `HDEL inflightKey completedReservationId`** (strictly safe because `snapshotMaxId >= rwm` and the snapshot was taken post-commit, so `baseKey >= dbSent` guarantees `baseKey` already reflects the committed transaction!); return `{ 1, "unchanged" }`.
     - *(Reconciler Phase 2 omits `completedReservationId`, so reconciler ticks never delete any active in-flight reservation. Only a Branch B post-commit caller passes its own `completedReservationId`.)*

- **5-Minute `send-quota-reconcile` Job (`QUEUE_NAMES.MAINTENANCE`, `system_locks` `name = 'send_quota_reconcile'` `FOR UPDATE NOWAIT`):**
  1. **Phase 1 — Drain Pending Refunds (`reconciled_at IS NULL`):** Scans up to 500 rows ordered by `id ASC`. If `quota_day < currentUtcDay`, marks `reconciled_at = NOW(3)` without touching today's Redis keys. If `quota_day === currentUtcDay`, runs `LUA_APPLY_REFUND` on that row's `(tenant_id, quota_day)` keys, then sets `reconciled_at = NOW(3)`.
  2. **Phase 2 — Undercount Floor Protection (`MAX(baseKey, dbSent)`):** Pages `send_usage_daily` rows for `currentUtcDay`, calls `readQuotaSnapshot(tenantId, currentUtcDay)`, and runs `LUA_RAISE_QUOTA_FLOOR(..., completedReservationId=undefined)` (retries up to 3 times on `stale_snapshot`).
  3. **Phase 3 — Retention Hygiene:** Prunes `send_quota_refunds WHERE reconciled_at IS NOT NULL AND created_at < NOW(3) - INTERVAL 7 DAY`.

- **Formal Step-by-Step Concurrency Proof Across All 9 Required Scenarios:**
  1. **Exact Reviewer Scenario — Floor Raise Overlapping In-Flight Reservation + MySQL Rejection + Release (`95 / 100 / reserve 10 / floor raise / reject / release`):**
     - Initial: `dailyLimit = 100`, MySQL `dbSent = 95`, Redis lost data / stale RDB: `base = 0`, `inflight = {}`, `wm = { hwm: 0, rwm: 0, epoch: 0 }`.
     - Step 1 (R1 reserves `10`): `LUA_RESERVE_QUOTA` sees `effective = 0 + 0 = 0`, `0 + 10 <= 100` → writes `inflight["res-1"] = "10:exp:0"`; `base` stays `0`, `effective = 10`.
     - Step 2 (Reconciler runs): `LUA_RAISE_QUOTA_FLOOR(dbSent = 95, maxRefund = 0)` sees `curBase (0) < 95` → sets **`base = 95`**, `hwm = 0`, **`epoch: 0 → 1`**. `inflight` remains `{ "res-1": 10 }`; `effective = 95 + 10 = 105` (blocks any over-limit concurrent request immediately!).
     - Step 3 (MySQL rejects R1): `UPDATE send_usage_daily SET sent = sent + 10 WHERE ... AND sent + 10 <= 100` affects `0` rows (`95 + 10 > 100`) → MySQL rolls back (`dbSent = 95`).
     - Step 4 (R1 releases `10`): `LUA_RELEASE_QUOTA(inflightKey, "res-1")` executes `HDEL inflightKey "res-1"` → returns `1`. **`base` stays `95` (NEVER drops to `85`!)**, `inflight = {}`, `effective = 95`.
     - Step 5 (Duplicate release retry): Second `LUA_RELEASE_QUOTA(inflightKey, "res-1")` returns `0` (no-op). `base` remains `95`.
     - Step 6 (Subsequent R2 reserves `5` and commits): `effective = 95 + 5 = 100 <= 100` → `inflight["res-2"] = "5:exp:1"` → MySQL commits `dbSent = 100` → `LUA_COMMIT_QUOTA("res-2", 100, 0)` sees `reservedEpoch (1) == curEpoch (1)` → `INCRBY base 5` (`95 → 100`), deletes `"res-2"` → `base = 100 == dbSent`, `inflight = {}`. Next send `R3 (+1)` is rejected with `429`. **Q.E.D.**
  2. **Rev.6 Branch B Floor Resync — Deferred Atomic `HDEL` Prevents Temporary Undercount Gap:**
     - Setup: R1 reserved `10` at `epoch = 0` (`inflight["res-1"] = "10:exp:0"`). A floor jump raised `epoch: 0 → 1`. R1 commits MySQL with `(postCommitDbSent = 90, postCommitMaxRefundId = 5)`. Before R1 calls `LUA_COMMIT_QUOTA`, a concurrent `DELETE` refund (`id = 6, units = 4`) commits (`dbSent = 86`) and applies in Redis (`rwm = 6`).
     - Step 1: R1 calls `LUA_COMMIT_QUOTA("res-1", 90, 5)` → enters Branch B (`reservedEpoch 0 < curEpoch 1`), sees `postCommitMaxRefundId (5) < curRwm (6)` → **leaves `inflight["res-1"]` intact** and returns `{ -2, "resync_floor" }`.
     - Step 2 (Failure resilience): If R1 crashes or follow-up `readQuotaSnapshot` / Redis fails right now, `"res-1"` remains in `inflightKey` (zero premature removal, zero undercount gap; reconciled safely within 5m/6m).
     - Step 3 (Stale snapshot resilience): If R1's follow-up `LUA_RAISE_QUOTA_FLOOR(..., completedReservationId="res-1")` encounters a newer concurrent refund (`id = 7, rwm = 7 > snapshotMaxId 6`), it returns `{ -2, "stale_snapshot" }` and **still leaves `"res-1"` intact**!
     - Step 4 (Valid resync across all 3 outcomes): Once `readQuotaSnapshot` returns valid `(dbSent, snapshotMaxId >= rwm)`, `LUA_RAISE_QUOTA_FLOOR(..., completedReservationId="res-1")` atomically updates `baseKey` (if `hydrated` or `raised`) OR leaves `baseKey` alone (if `unchanged` because `curBase >= dbSent` already includes R1's commit) **AND atomically executes `HDEL inflightKey "res-1"` in the exact same Lua execution** — zero undercount gap AND zero double-counting! **Q.E.D.**
  3. **Redis Data Loss & Cold-Start Hydration:** If `baseKey` is absent (`EXISTS == 0`), `LUA_RESERVE_QUOTA` returns `{-1}`, triggering `readQuotaSnapshot` (`FOR SHARE`) + `LUA_HYDRATE_QUOTA` (`SET baseKey dbSent`, `hwm = maxRefundId`, `epoch += 1`). Concurrent hydrators see `EXISTS baseKey == 1` and become no-ops. Stale snapshots (`snapshotMaxId < rwm`) are rejected (`-2`).
  4. **Concurrent Reservations & Out-of-Order Commits (Same or Cross-Epoch):** Suppose `base = 80`, `epoch = 0`, R1 reserves `10 (e=0)`, R2 reserves `5 (e=0)`, R3 reserves `3 (e=0)` (`inflightSum = 18`, `effective = 98`). R1 commits (`dbSent = 90`), R2 commits (`dbSent = 95`), R3 is still uploading. Even if R2 runs `LUA_COMMIT_QUOTA(95, 0)` BEFORE R1: `curBase + 5 (85) < 95` → jumps `base = 95`, bumps `epoch: 0 → 1`, deletes `R2`. When R1 runs `LUA_COMMIT_QUOTA(90, 0)`: `reservedEpoch (0) < curEpoch (1)` and `curBase (95) >= 90` → deletes `R1`, leaves `base = 95` (zero double-count!). If R3 then rolls back → `LUA_RELEASE_QUOTA("res-3")` deletes `R3` → `base = 95 == dbSent`. If R3 instead commits (`dbSent = 98`) → `LUA_COMMIT_QUOTA(98, 0)` sees `0 < 1` and `curBase (95) < 98` → jumps `base = 98`, bumps `epoch: 1 → 2`, deletes `R3` → `base = 98 == dbSent`.
  5. **Floor Raise Overlapping Already-Committed Reservation (Before `LUA_COMMIT_QUOTA`):** `base = 80`, R1 reserves `10 (e=0)`, R1 commits MySQL (`dbSent = 90`). Reconciler runs `LUA_RAISE_QUOTA_FLOOR(90, 0)` → raises `base = 90`, `epoch: 0 → 1`. 2ms later R1 calls `LUA_COMMIT_QUOTA("res-1", 90, 0)` → sees `reservedEpoch (0) < curEpoch (1)` and `curBase (90) >= 90` → deletes `"res-1"` from `inflightKey`, does NOT add `+10` again → `base = 90 == dbSent`, `inflight = {}`.
  6. **Transaction Rollback Followed by Redis Release (Any Failure Reason):** Storage error, DB error, lost idempotency ownership, or MySQL quota guard failure rolls back MySQL (`dbSent` unchanged) and calls `LUA_RELEASE_QUOTA(inflightKey, reservationId)` → deletes only `reservationId` from `inflightKey`; `baseKey` is untouched regardless of intervening floor raises, commits, or refunds.
  7. **Duplicate Release Attempts:** `HDEL inflightKey reservationId` is strictly idempotent (`0` on every call after the first) and never mutates `baseKey`.
  8. **Refund Application & Reconciliation (Including Outage Overcount & Empty Restart):** Fast-path `DELETE` and Reconciler Phase 1 run `LUA_APPLY_REFUND` on `baseKey` ONLY (leaving `inflightKey` untouched, so concurrent reservations are preserved). `relKey` NX + `hwm` prevent double-refunds even after empty Redis restart + hydration; `rwm` prevents stale snapshots from overwriting newer refunds; Phase 1 drains pending refunds BEFORE Phase 2 (`MAX` floor) so Redis overcounts from outage refunds are eliminated rather than preserved. Out-of-order refunds (`id=6` pending, `id=8` fast-path) succeed because fast-path only raises `rwm`, leaving `hwm` unchanged until a `FOR SHARE` snapshot actually bakes them in.
  9. **Redis Restart / Stale RDB Recovery & Tenant/UTC-Day Isolation:** Stale RDB with `base < dbSent` is healed by `LUA_RAISE_QUOTA_FLOOR` (and `LUA_COMMIT_QUOTA` jumps) without corrupting any active `inflightKey` entry; empty restart triggers `FOR SHARE` cold hydration; all keys and DB queries are strictly scoped by `(tenantId, utcDay)`.

- **Explicit Residual Assumptions & Limitations (Verified Honestly — Section J.2):**
  1. *Redis `maxmemory-policy noeviction`:* Required (as already required by BullMQ) so `wmKey`, `inflightKey`, and `relKey` are not evicted independently of `baseKey`.
  2. *Brief fail-safe conservative over-estimation (~2 ms):* When `LUA_RAISE_QUOTA_FLOOR` runs in the tiny window *after* R1 commits in MySQL and *before* R1 calls `LUA_COMMIT_QUOTA` (or while a failed Branch B follow-up waits out its lease), `effective = base + inflightSum` briefly includes R1 in both `base` and `inflight` until `LUA_COMMIT_QUOTA` / `LUA_RAISE_QUOTA_FLOOR` removes `"res-1"`. This is strictly fail-safe (cannot cause undercount or over-sending; self-heals immediately).
  3. *Process `SIGKILL` after reserve before commit/release (or failed Branch B resync):* The orphaned `inflightKey` entry holds its units for at most the 6-minute (`360s`) lease until pruned by `pruneAndSumInflight` (fail-safe; never touches `baseKey`).
  4. *Redis server `TIME` inside Lua:* Requires `redis.replicate_commands()` on Redis 5/6 (native on Redis 7+); MUST be verified by real Redis integration tests (Section I.2).

#### C.4.3 Complete 12-Scenario Quota Lifecycle Matrix
| # | Scenario | Quota Reserved? | `send_usage_daily.sent` | Quota Released / Refunded? | Owner & Safeguards |
|---|---|---|---|---|---|
| 1 | Pre-check fails (Zod, `assertCanSend`, domain, `domainId`, trial/sandbox, suppression) | **No** | Unchanged | N/A | Runs before quota. |
| 2 | Quota check exceeds `dailyLimit` (`429` + `Retry-After`) | **No** | Unchanged | N/A | Atomic Lua rejects without increment. |
| 3 | Quota succeeds, `ObjectStorage` `put` fails | Yes (`inflightKey`) | Unchanged (tx not run) | **Yes, exact once** (`HDEL inflightKey`) | `EmailService` `catch` → `releaseOnce()` + `LUA_RELEASE_QUOTA` (`HDEL`, never touches `baseKey`, immune to floor raises & UTC rollover). |
| 4 | Quota & `ObjectStorage` succeed, MySQL tx rolls back (or guarded quota `UPDATE` rejects) | Yes (`inflightKey`) | Rolled back by InnoDB | **Yes, exact once** (`HDEL inflightKey`) | `EmailService` `catch` → `releaseOnce()` + delete uploaded objects + fenced cleanup of `pending` idempotency (`baseKey` never falsely decremented even if floor raise ran). |
| 5 | MySQL tx commits `queued`, BullMQ `queue.add`/`addBulk` fails (`UQ-1`) | Yes (moved `inflight → base` via `LUA_COMMIT_QUOTA` / Branch B `LUA_RAISE_QUOTA_FLOOR`) | **Incremented (committed)** | **No (retained)** | Durably accepted; `send-delivery-reconcile` dispatches missing job(s); returns `202`/`207`. |
| 6 | Partial batch (`D2-C`, `RQ-1a/b`): mixed valid/invalid or mid-batch quota exhaustion | **Only for accepted prefix** (`inflightKey`) | Incremented **only for accepted items** (rolled back if pre-commit fail) | Rejected items reserve `0`; pre-commit storage/DB fail releases accepted reservation **once** (`HDEL`) | `LUA_RESERVE_BATCH_QUOTA` atomic prefix; `LUA_COMMIT_QUOTA` (+ Branch B `LUA_RAISE_QUOTA_FLOOR`) post-commit; `releaseOnce()` on pre-commit abort. |
| 7 | Idempotency replay (`single` or `batch`) returns cached `202`/`207` | **No** | Unchanged | N/A | Active lookup short-circuits before quota; concurrent race serialized by atomic `send_idempotency` claim before quota. |
| 8 | Future scheduled message cancelled (`DELETE /v1/emails/:id`, `RQ-2`, §5.2) | Reserved at acceptance | **Decremented atomically in `DELETE` tx** (if same UTC day AND `>= 60s` before `scheduledAt`) | **Yes, exact once** (DB `send_usage_daily` + `send_quota_refunds` + Redis `LUA_APPLY_REFUND` on `baseKey` fast-path or 5-min reconciler if Redis was down); else `quotaRefunded: false` | Single-winner DB conditional `UPDATE` + `UNIQUE (message_id)` + Lua `cancel:<id>` & `{ hwm, rwm }` dedupe. `DELETE` always returns `200` even if Redis is offline. |
| 9 | Worker retries a message (attempts 2–5) | Already reserved | Already counted | **No** | Worker never touches quota. |
| 10 | Recipient suppressed *after* acceptance (worker → `suppressed`) | Already reserved | Already counted | **No** (attempt-based) | Worker never touches quota. |
| 11 | Message permanently fails after 5 attempts or policy block in worker | Already reserved | Already counted | **No** (attempt-based) | Worker never touches quota. |
| 12 | Message successfully submitted (`sent`) | Already reserved | Already counted | **No** | Permanent consumption. |

---

### C.5 Concern 5 — Batch Partial Acceptance, Incremental Quota & Recovery (`D2-C`, `RQ-1a`, `RQ-1b`)

- **Behavioral guarantee (`D2-C` + `RQ-1`):** A batch of 1–100 messages validates each item independently in original request order, reserves quota atomically and incrementally while quota remains, accepts valid items that fit within quota, rejects invalid or quota-exhausted items without rejecting previously accepted items, never persists rejected items and charges them `0` quota, and returns a consistent `{ summary, results }` envelope for all three outcomes (`202` all accepted, `207 Multi-Status` partially accepted, `207 Multi-Status` zero accepted).
- **Step-by-step execution for `POST /v1/emails/batch` (`N` items, `1 <= N <= 100`):**
  1. **Transport & Auth:** `express.json({ limit: "10mb" })` (`> 10 MiB` → `413 PAYLOAD_TOO_LARGE`) → `apiKeyAuth` → `apiKeyRateLimiter()` (1 request) → `requireStatus("full")` → `requireScope("send_only", "full")`.
  2. **Outer Envelope Validation (`validate({ body: sendBatchEmailSchema })`):**
     - `z.object({ messages: z.array(z.unknown()).min(1).max(100) }).strict()`.
     - Missing `messages`, non-array, `0` items, `101+` items, or extra top-level keys → entire request fails with `422 VALIDATION_FAILED`.
  3. **Idempotency Read-Only Lookup (if `Idempotency-Key` header provided):**
     - Hash `{ kind: "batch", messages: rawMessages }` (canonicalized). All timestamp comparisons use MySQL `NOW(3)`.
     - Active `accepted` (`expires_at > NOW(3)`): hash mismatch → `422 IDEMPOTENCY_KEY_REUSED`; match → replay cached `responseStatus` (`202` or `207`) and `responseBody` (`{ summary, results }`) — **0 duplicate messages, 0 quota, 0 jobs**.
     - Active fresh `pending` (`updated_at > NOW(3) - 60s`): hash mismatch → `422 IDEMPOTENCY_KEY_REUSED`; match → `409 IDEMPOTENCY_IN_PROGRESS`.
     - Legacy `status = 'failed'` (**`IQ-1` Option 1A Approved**): **NEVER reclaim** → immediately return **`422 IDEMPOTENCY_KEY_REUSED`**.
     - Stale `pending` (`status = 'pending' AND updated_at <= NOW(3) - 60s`) OR expired `accepted` (`status = 'accepted' AND expires_at <= NOW(3)`, **`IQ-2` Option 2A Approved**) → continue to Step 4 (atomic reclaim happens at Step 7 via the exact two-path conditional `UPDATE`; see Section C.6).
  4. **Account-Level Pre-Check (applies to all items):**
     - `tierService.assertCanSend(tenantId, undefined, ctx)` once (active Send product, §25 status, AUP accepted, not paused). Failure rejects whole request (`403`).
  5. **Independent Per-Item Validation (index `0..N-1`, zero DNS/MTA/HTTP calls, batched DB reads):**
     - **Pass A — Schema & `scheduledAt` window:** Run `sendEmailSchema.safeParse(messages[i])` + `now < scheduledAt <= now + 30d` independently for each `i`. Failing items record `{ index: i, status: "rejected", httpStatus: 422, error: { code: "VALIDATION_FAILED", message, details } }` (localized via `ctx.locale`).
     - **Pass B — Batched DB lookups across schema-valid items only:**
       - Distinct `fromDomain` lookup (`findDomainByNameForTenant` + hardened `isSendable`) cached per request in a `Map`.
       - If `account.tier === "trial" || ctx.actor.environment === "sandbox"`: 1 single `findVerifiedRecipients(tenantId, unionOfValidRecipients)` query.
       - 1 single `findActiveSuppressedEmails(tenantId, unionOfValidRecipients)` query.
       - Infrastructure DB errors fail closed (`500`/`503`) rather than misreporting items as invalid.
     - **Pass C — Evaluate Requirement 4 check order independently per schema-valid item `i` (preserving original order):**
       1. Domain owned & `isSendable` → else `403 SEND_DOMAIN_NOT_VERIFIED` (`details: { fromDomain }`).
       2. `ctx.actor.domainId` matches `domain.id` → else `403 DOMAIN_LOCKED` (`details: { configuredDomainId, fromDomain }`).
       3. Trial/sandbox verified check across `to ∪ cc ∪ bcc` → else `403 UNVERIFIED_RECIPIENT_TRIAL` (`details: { recipient, recipients }`).
       4. Active suppression check across `to ∪ cc ∪ bcc` → else `422 RECIPIENT_SUPPRESSED` (`details: { recipient, recipients }`).
       - Surviving items form `candidates[]` in ascending original `index` order, each with `uniqueRecipientCount_i = |unique(to_i ∪ cc_i ∪ bcc_i)|`.
  6. **Zero-Candidates Short Circuit (`RQ-1b`):**
     - If `candidates.length === 0`: do **NOT** touch quota, `ObjectStorage`, `send_messages`, `send_usage_daily`, or `send_idempotency`. Return **`207 Multi-Status`** with `{ summary: { total: N, accepted: 0, rejected: N }, results }`.
  7. **Atomic Idempotency Acquire (`pending`) + Heartbeat Start (`PQ-1` Option A, `IQ-1` 1A, `IQ-2` 2A) for `candidates.length >= 1`:**
     - Pre-generate a unique UUIDv4 `messageId` for each candidate; set `ownershipToken = candidates[0].messageId`.
     - If keyed: run `acquirePendingIdempotency(...)` (atomic `INSERT` or single atomic conditional `UPDATE` using the exact two approved reclaim paths — Path 1 stale `pending > 60s` and Path 2 expired `accepted > 24h` — with MySQL `NOW(3)`; `status = 'failed'` is never reclaimed and returns `422 IDEMPOTENCY_KEY_REUSED`; see Section C.6). Start 20-second token-fenced heartbeat timer (cleared in `finally`).
  8. **Atomic Incremental Quota Reservation (`RQ-1a` — Option A Confirmed):**
     - Execute `LUA_RESERVE_BATCH_QUOTA(baseKey, inflightKey, wmKey, reservationId, limit, 360000, 172800, cost_0..cost_{k-1})` (hydrating first via `readQuotaSnapshot` + `LUA_HYDRATE_QUOTA` if `EXISTS baseKey == 0`).
     - Inside Redis Lua (single-threaded, atomic, concurrency-safe): computes `effective = base + pruneAndSumInflight(inflightKey)`, iterates `candidates[]` strictly in original request order (`0..k-1`):
       - While `effective + acceptedUnits + cost_j <= limit`: accepts `candidates[j]`, adds `cost_j` to `acceptedUnits`.
       - Once a candidate exceeds remaining quota: stops accepting further quota-consuming items; writes single `inflightKey[reservationId]` entry (`acceptedUnits:expiresAt:curEpoch`, leaving `baseKey` untouched) and returns `{ acceptedCount, effective + acceptedUnits, acceptedUnits }`.
     - Candidates `acceptedCount .. k-1` are marked `rejected` in `results` with `{ httpStatus: 429, error: { code: "DAILY_LIMIT_EXCEEDED", message, details: { dailyLimit, currentUsage, retryAfterSeconds } } }`, and the HTTP response sets **`Retry-After: <retryAfterSeconds>`**.
     - **If `acceptedCount === 0` (`RQ-1b`):** Fenced-delete our owned `pending` `send_idempotency` row (`WHERE status='pending' AND message_id = ownershipToken` — **no `accepted` idempotency row created**), do NOT touch `ObjectStorage`/`send_messages`/`send_usage_daily`, and return **`207 Multi-Status`** + `Retry-After` header with `{ summary: { total: N, accepted: 0, rejected: N }, results }`.
     - Redis outage in production → fenced cleanup of `pending` idempotency + fail closed `503 SERVICE_UNAVAILABLE` (`UQ-4b`).
  9. **ObjectStorage Encryption & Upload (Accepted Items Only, Pre-Commit):**
     - Encrypt via binary `encryptBuffer()` and upload `send-payloads/<tenantId>/<messageId>.enc` for `accepted[]` with bounded concurrency (`10`) while the 20-second token-fenced heartbeat keeps `updated_at` fresh (`PQ-1` Option A).
     - If ANY upload fails or heartbeat reports ownership lost / sustained heartbeat failure nearing 60s: abort remaining uploads via `AbortController`, best-effort delete already-written keys, `releaseOnce()` (`LUA_RELEASE_QUOTA` `HDEL inflightKey`), run fenced cleanup (`WHERE status='pending' AND message_id = ownershipToken`), and return `503 SERVICE_UNAVAILABLE` (or `409 IDEMPOTENCY_IN_PROGRESS` / cached replay if ownership was lost).
  10. **Single Atomic MySQL Transaction (Commit Point) & Post-Commit `LUA_COMMIT_QUOTA`:**
      - Lock order: `send_idempotency` → `send_messages` → `send_usage_daily`.
      - If keyed: **fenced** `UPDATE send_idempotency SET status = 'accepted', message_id = ?, response_status = ?, response_body = ?, updated_at = NOW(3) WHERE tenant_id = ? AND idempotency_key = ? AND status = 'pending' AND message_id = ?` (`message_id = accepted[0].id`, `responseStatus = rejectedCount === 0 ? 202 : 207`). If `affectedRows === 0` → throw `IDEMPOTENCY_OWNERSHIP_LOST` to roll back tx!
      - Bulk-insert `accepted[]` rows into `send_messages` (`status = 'queued'`, `ip_id = null`, `created_at = batchNow`).
      - Guarded `INSERT IGNORE` + `UPDATE send_usage_daily SET sent = sent + ? WHERE tenant_id = ? AND day = ? AND sent + ? <= ?`. If `affectedRows === 0` → roll back tx, release Redis reservation via `LUA_RELEASE_QUOTA` (`HDEL inflightKey`, never decrements `baseKey`), delete staged objects, return `429` + `Retry-After`.
      - Inside the same tx (while holding `X` lock on `send_usage_daily`), read `(postCommitDbSent, postCommitMaxRefundId)` and commit tx.
      - Immediately post-commit: run best-effort `LUA_COMMIT_QUOTA(baseKey, inflightKey, wmKey, reservationId, postCommitDbSent, postCommitMaxRefundId)` (moves reservation from `inflightKey` to `baseKey` obeying the Epoch Invariant; if Branch B returns `{ -2, "resync_floor" }`, `reservationId` stays intact in `inflightKey` and caller executes best-effort `readQuotaSnapshot` + `LUA_RAISE_QUOTA_FLOOR(..., completedReservationId=reservationId)` which atomically removes `reservationId` across `hydrated`/`raised`/`unchanged`; if Redis is unavailable or resync fails, log warning and continue — 6-minute `inflightKey` lease + 5-minute reconciler preserve safety with zero undercount gap).
      - On any DB tx rollback: InnoDB rolls back everything, best-effort delete uploaded keys, `releaseOnce()` (`HDEL inflightKey`), run fenced cleanup (`WHERE status='pending' AND message_id = ownershipToken`), rethrow.
  11. **Post-Commit Enqueue (`queue.addBulk`) & Partial Enqueue Failure (`UQ-1`):**
      - Enqueue all `accepted[]` items via `queue.addBulk(...)` (`{ messageId }`, `jobId = messageId`, `delay`, `attempts: 5`, exponential backoff).
      - If `addBulk` partially or totally fails: retain all committed messages & quota (`UQ-1`), log warning + trigger alert (`send_batch_partial_enqueue_recovery_pending`), return **`202` (if 0 rejected) or `207 Multi-Status` (if any item rejected)** (+ `Retry-After` if any item hit `429`).
      - `send-delivery-reconcile` skips items already in BullMQ/sent and enqueues only missing `jobId`s (zero duplicates, zero lost items).
      - Retrying the identical batch with the same `Idempotency-Key` within 24h replays the exact cached `202`/`207` response without duplicating any accepted item.

---

### C.6 Hardening §5.1 — Confirmed `PQ-1` Option A, `IQ-1` Option 1A, `IQ-2` Option 2A & `Option 3-A` 30-Day Retention

#### C.6.1 Zero-Schema-Change Ownership, Exact Two Approved Reclaim Paths & Token-Fenced Lifecycle (`PQ-1` Option A + `IQ-1` 1A + `IQ-2` 2A)
- **Zero schema changes to `send_idempotency` (`PQ-1` Option A):** Reuse existing `send_idempotency.message_id CHAR(36) NOT NULL` (unique per-attempt ownership token) and `send_idempotency.updated_at DATETIME(3) NOT NULL` (20-second heartbeat timestamp). **Do NOT add `claim_token`, `lease_until`, or any equivalent ownership/lease columns.** *(Distinct from `UQ-2`'s worker message claim on `send_messages.claim_token`/`claimed_until`.)*
- **Verified Schema Compatibility (`prisma/schema/send.prisma:27-44`, migration `20261026160000_send_accounts_init`):**
  - Existing columns: `id CHAR(36) PK`, `tenant_id CHAR(36)`, `idempotency_key VARCHAR(255)`, `request_hash CHAR(64)`, `message_id CHAR(36) NOT NULL`, `status ENUM('pending','accepted','failed')`, `response_status INT NULL`, `response_body JSON NULL`, `created_at DATETIME(3)`, `updated_at DATETIME(3) NOT NULL`, `expires_at DATETIME(3)`.
  - **No FK on `message_id`:** Only SQL FK is `tenant_id -> tenants(id) ON DELETE CASCADE` (and partitioned `send_messages` cannot be referenced by a SQL FK anyway).
  - **No `UNIQUE` index on `message_id`:** Only unique key is `UNIQUE (tenant_id, idempotency_key)`.
  - **No external message-reference assumptions while `pending`:** Only `email.service.ts` and `tier.repository.ts` access `send_idempotency`, and `email.service.ts:56,109` already stores a pre-generated UUID in `message_id` while `pending`. On `accepted` commit, `message_id` is set to the committed single `send_messages.id` (or `accepted[0].id` for batches).
  - **Mandatory MySQL `NOW(3)` clock uniformity:** Because `updated_at DATETIME(3) NOT NULL` has no MySQL `ON UPDATE CURRENT_TIMESTAMP(3)` and Prisma ORM's `@updatedAt` writes Node.js clock time, **ALL** `send_idempotency` timestamp writes, heartbeats, expiration checks, and stale-threshold comparisons MUST execute via parameterized raw SQL using **MySQL `NOW(3)` exclusively**.
- **Codebase Audit of `send_idempotency` Writers:**
  - `src/modules/send/emails/email.service.ts:105-112` writes `status: "pending"`; `:206-208` was the ONLY writer of `status: "failed"` on `main` (on `queue.add` catch before `send_messages` existed); `:221-226` writes `status: "accepted"`. Under approved `UQ-1`, no new code path writes `status: "failed"` (pre-commit failures execute fenced `DELETE` on `pending`; post-commit queue failures remain `accepted`).
- **Confirmed `IQ-1` (Option 1A Approved — Never Reclaim `status = 'failed'`):**
  - **Required behavior:** Never reclaim an existing `send_idempotency` record with `status = 'failed'`. Any request attempting to reuse a key associated with a legacy `failed` record MUST immediately receive **`422 IDEMPOTENCY_KEY_REUSED`**.
  - **Rationale:** Legacy failed attempts may have ambiguous side effects — the database schema and historical code cannot guarantee that no queue or sending side effect occurred before the failure was recorded (e.g., a `queue.add()` timeout after server-side acceptance). Refusing reuse avoids silently duplicating an ambiguous legacy attempt while preserving `PQ-1` Option A's zero-schema-change design.
- **Confirmed Atomic Acquisition & Exact Two Approved Reclaim Paths (`PQ-1` Option A + `IQ-2` Option 2A; No Delete-Then-Insert):**
  - If lookup sees no existing row: execute atomic `INSERT INTO send_idempotency (id, tenant_id, idempotency_key, request_hash, message_id, status, created_at, updated_at, expires_at) VALUES (?, ?, ?, ?, ?, 'pending', NOW(3), NOW(3), TIMESTAMPADD(HOUR, 24, NOW(3)))`.
  - If lookup sees a reclaimable row OR `INSERT` hits `P2002`: execute **one single atomic InnoDB-locked conditional `UPDATE`** (NEVER delete-then-insert!) containing **strictly the TWO approved reclaim paths** (`status = 'failed'` is NEVER reclaimable):
    - **Path 1 — Stale `pending`:** `status = 'pending' AND updated_at <= TIMESTAMPADD(SECOND, -60, NOW(3))`
    - **Path 2 — Expired `accepted` (`IQ-2` Option 2A):** `status = 'accepted' AND expires_at <= NOW(3)`
    ```sql
    UPDATE send_idempotency
    SET request_hash    = ?,
        message_id      = ?,
        status          = 'pending',
        response_status = NULL,
        response_body   = NULL,
        updated_at      = NOW(3),
        expires_at      = TIMESTAMPADD(HOUR, 24, NOW(3))
    WHERE tenant_id = ?
      AND idempotency_key = ?
      AND (
        (status = 'pending' AND updated_at <= TIMESTAMPADD(SECOND, -60, NOW(3)))
        OR (status = 'accepted' AND expires_at <= NOW(3))
      )
    ```
  - **Reclaim mechanics & concurrency guarantee:** When reclaiming either a stale `pending` (> 60s) or an expired `accepted` (> 24h) record, the caller generates a **fresh UUID ownership token** in the existing `message_id` field and updates `request_hash` for the new request. InnoDB serializes concurrent writers on `UNIQUE (tenant_id, idempotency_key)`: **only one** concurrent request wins (`affectedRows === 1`), setting `status = 'pending'`, `message_id = winnerToken`, `updated_at = NOW(3)`, `expires_at = NOW(3) + 24h`; every losing concurrent request gets `affectedRows === 0`, re-reads the row using MySQL `NOW(3)`, and follows the existing idempotency conflict/replay rules:
    - `status = 'failed'` → **`422 IDEMPOTENCY_KEY_REUSED`** (`IQ-1` Option 1A).
    - Active `accepted` (`expires_at > NOW(3)`) with matching hash → replay cached `response_status`/`response_body`; differing hash → `422 IDEMPOTENCY_KEY_REUSED`.
    - Active fresh `pending` (`updated_at > NOW(3) - 60s`) with matching hash → `409 IDEMPOTENCY_IN_PROGRESS`; differing hash → `422 IDEMPOTENCY_KEY_REUSED`.
- **Approved 20-Second Token-Fenced Heartbeat & Failure-Abort Rule:**
  - Runs every **20 seconds** (`IDEMPOTENCY_HEARTBEAT_MS = 20_000`, `.unref()`ed, cleared in `finally`), using `updated_at` and MySQL `NOW(3)`:
    ```sql
    UPDATE send_idempotency
    SET updated_at = NOW(3)
    WHERE tenant_id = ? AND idempotency_key = ? AND status = 'pending' AND message_id = ?
    ```
  - Protects legitimate slow `ObjectStorage` uploads `> 60s` (`updated_at` refreshed at 20s, 40s, 60s).
  - If heartbeat returns `affectedRows === 0` (ownership lost) OR transient DB failures prevent a successful heartbeat for `>= 50s` (nearing the 60s stale threshold): abort remaining uploads via `AbortController`, skip finalization, release Redis `inflightKey` via `LUA_RELEASE_QUOTA`, delete staged ObjectStorage objects, and return `409 IDEMPOTENCY_IN_PROGRESS` / cached replay (on ownership loss) or `503 SERVICE_UNAVAILABLE` (on sustained DB outage).
- **Approved Fenced Finalization & Fenced Cleanup:**
  - **Finalization (first statement in acceptance DB tx):** `UPDATE send_idempotency SET status = 'accepted', message_id = ?, response_status = ?, response_body = ?, updated_at = NOW(3) WHERE tenant_id = ? AND idempotency_key = ? AND status = 'pending' AND message_id = ?`. If `affectedRows === 0`, tx throws and rolls back `send_messages` & `send_usage_daily` completely.
  - **Pre-commit error cleanup:** `DELETE FROM send_idempotency WHERE tenant_id = ? AND idempotency_key = ? AND status = 'pending' AND message_id = ?`. An old owner that lost ownership matches `0` rows and cannot delete the new owner's row.
- **ObjectStorage Side Effects on Lost Ownership / Failed Finalization:**
  - Per-attempt UUIDv4 `messageId`s guarantee strictly disjoint paths (`send-payloads/<tenantId>/<msgId>.enc`) so an old owner or post-24h reclaimer can never overwrite or delete an earlier attempt's or newer owner's payloads.
  - On abort/rollback/lost ownership: synchronous best-effort `Promise.allSettled` delete of staged keys + already-planned daily `send-payload-orphan-cleanup` (15-min grace, deleting blobs with no `send_messages` row) + 35-day S3 bucket lifecycle safety rule *(orphan-cleaner cadence/grace remains an implementation detail requiring Stage 2 validation)*.

#### C.6.2 Documented Behavioral Risks for Expired `accepted` Reclaim (`IQ-2` Option 2A — Explicitly NOT Duplicate-Safe / NOT Exactly-Once)
Under confirmed **`IQ-2` Option 2A**, idempotency deduplication is strictly bounded to the **24-hour window** (`expires_at > NOW(3)`). After 24 hours, reusing the same `Idempotency-Key` inline-reclaims the expired `accepted` record as a **brand-new send** — **this behavior is explicitly NOT duplicate-safe and NOT exactly-once** beyond 24 hours (and no hidden safeguard contradicting Option 2A is introduced). A retry after 24 hours may create a second `send_messages` row, consume new quota, and replace the cached idempotency response even while the original message is still queued or scheduled. Specifically, all 8 operational cases apply:
1. **Original message remains `queued` after 24 hours:** If the original message is still in `send_messages` with `status = 'queued'` (e.g., backlog or outage recovery), reclaiming the expired `accepted` key succeeds and creates a second independent `send_messages` row (with a distinct UUID and distinct `ObjectStorage` payload key; partitioned `send_messages` has a non-unique index on `(tenant_id, idempotency_key)`).
2. **Original message is scheduled to execute `> 24` hours after acceptance under `D3`:** Because `D3` allows `scheduledAt` up to 30 days in the future, a message accepted 25 hours ago with `scheduledAt = now + 10 days` is still `queued` with an active payload and delayed BullMQ job when its 24-hour `send_idempotency` record expires.
3. **Client retries after 24 hours before the original message is delivered:** A delayed client retry after `expires_at <= NOW(3)` is treated as a fresh submission rather than a replay of the original message.
4. **Both original and new messages may eventually be sent:** Because the original `send_messages` row, its encrypted payload, and its BullMQ job remain untouched while the reclaimed request commits a brand-new `send_messages` row and job, both emails may be delivered to the recipient(s).
5. **The new attempt consumes quota independently:** The reclaimed request runs the full quota check and increments `send_usage_daily.sent` + Redis quota independently of the original accepted message.
6. **The idempotency cached response and ownership token are replaced:** The atomic conditional `UPDATE` replaces `request_hash`, replaces `message_id` with a fresh UUID ownership token, clears `response_status`/`response_body` while `pending`, and on commit overwrites the cached `accepted` response and `expires_at` (`NOW(3) + 24h`) with the new send's response.
7. **Concurrent requests attempt to reclaim the same expired `accepted` record:** Multiple requests arriving simultaneously with the same `Idempotency-Key` after `expires_at <= NOW(3)` serialize on InnoDB's unique index `UNIQUE (tenant_id, idempotency_key)`.
8. **Single ownership winner + existing conflict/replay behavior for all contenders:** Only **one** concurrent request acquires ownership (`affectedRows === 1`); all losing requests receive `affectedRows === 0`, re-read the row, and follow existing idempotency conflict/replay behavior (`409 IDEMPOTENCY_IN_PROGRESS` while the winner is `pending` with matching hash, `422 IDEMPOTENCY_KEY_REUSED` if hashes differ, or cached `202`/`207` replay if the winner has already committed `accepted`).

#### C.6.3 Confirmed 30-Day Retention Scope Clarification (`Option 3-A` Approved)
- **Approved decision (`Option 3-A`):** The 30-day retention/scheduling period refers strictly to **`send_messages`** and the applicable scheduling and retention requirements already covered by **BRD §28** and **`D3`** (`now < scheduledAt <= now + 30d`).
- **No `send_idempotency` 30-day retention or background purge job:** This task does **NOT** introduce a 30-day retention policy for `send_idempotency`, does **NOT** introduce any new `send_idempotency` retention period, and does **NOT** add a `send_idempotency` background purge job (`Option 3-B` is not implemented).
- **Clear separation of lifecycles:** The 30-day `send_messages` scheduling/retention window is completely separate from the 24-hour `send_idempotency` expiration window; expired `accepted` idempotency records remain governed exclusively by **`IQ-2` Option 2A** (inline atomic reclaim after 24 hours).

---

## D. End-to-End Lifecycle

1. **Ingress (`POST /v1/emails` or `POST /v1/emails/batch`):**
   - `express.json({ limit: "10mb" })` (`> 10 MiB` → `413 PAYLOAD_TOO_LARGE`) → `apiKeyAuth` (60s Redis cache per `UQ-6c`; JWT rejected `401`) → `apiKeyRateLimiter()` (`429` + `Retry-After: 1`; fails closed `503`) → `requireStatus("full")` → `requireScope("send_only", "full")` → `validate({ body })`.
2. **Idempotency Fast-Path (`PQ-1` Option A + `IQ-1` 1A + `IQ-2` 2A):** Lookup `send_idempotency` using MySQL `NOW(3)`: active `accepted` (`expires_at > NOW(3)`) → replay cached `202`/`207` (or `422` hash mismatch); active fresh `pending` (`updated_at > NOW(3) - 60s`) → `409 IDEMPOTENCY_IN_PROGRESS` (or `422` hash mismatch); legacy `status = 'failed'` (`IQ-1` Option 1A) → immediately reject with **`422 IDEMPOTENCY_KEY_REUSED`** (never reclaimed); stale `pending` (`status = 'pending' AND updated_at <= NOW(3) - 60s`) OR expired `accepted` (`status = 'accepted' AND expires_at <= NOW(3)`, `IQ-2` Option 2A) → fall through for atomic conditional reclaim.
3. **Pre-Flight Checks (Zero DNS/MTA/HTTP Calls):**
   - Single: `scheduledAt` `(now, now+30d]` → `assertCanSend` → tenant domain + hardened `isSendable()` (`UQ-6b`, fail-closed) → `ctx.actor.domainId` lock → trial/sandbox verified check across `to ∪ cc ∪ bcc` → active suppression check naming address(es).
   - Batch (`D2-C`, `RQ-1`): `assertCanSend` once → independent per-item schema + `scheduledAt` + batched domain/verified/suppression checks → partition into ordered `candidates[]` and `rejectedByIndex[]`; if `candidates.length === 0`, return `207 Multi-Status` immediately (0 quota, 0 idempotency).
4. **Atomic Idempotency Claim + Heartbeat (`PQ-1` Option A, `IQ-1` 1A, `IQ-2` 2A) & Quota Reservation (LAST):**
   - Atomically acquire or reclaim `send_idempotency` via the exact two approved reclaim paths (`pending` with fresh UUID ownership token in `message_id`, updated `request_hash`, `updated_at = NOW(3)`, `expires_at = NOW(3) + 24h`) and start 20s token-fenced heartbeat (`updated_at = NOW(3)`).
   - Reserve unique-recipient quota (`UQ-6a`) into Redis `inflightKey` (`LUA_RESERVE_QUOTA` / `LUA_RESERVE_BATCH_QUOTA`, strict request-order incremental for batch per `RQ-1a`, leaving `baseKey` untouched) with `FOR SHARE` cold-start hydration (`readQuotaSnapshot` + `LUA_HYDRATE_QUOTA` using `send:quota:wm:<tenantId>:<YYYY-MM-DD>` `{ hwm, rwm, epoch }`; fail closed `503` on Redis outage in production, `UQ-4b`).
   - If batch `acceptedCount === 0` after quota check: fenced-delete `pending` idempotency (`WHERE status='pending' AND message_id = ownershipToken`) and return `207 Multi-Status` + `Retry-After` (`RQ-1b`).
5. **Encrypted Payload Staging (`D1-A` + `UQ-5b`):**
   - Encrypt `{ html, text, replyTo, headers, attachments }` via binary `encryptBuffer()` (`AES-256-GCM`, 12B IV, `ENCRYPTION_KEY`) → `objectStorage.put("send-payloads/<tenantId>/<messageId>.enc", ...)` while 20s heartbeat keeps `updated_at` fresh.
   - Upload failure or heartbeat ownership loss aborts pre-commit via `AbortController`, best-effort deletes written objects (disjoint UUID keys), releases Redis reservation via `LUA_RELEASE_QUOTA` (`HDEL inflightKey`, never touches `baseKey`), and runs fenced cleanup of `pending` idempotency.
6. **Atomic DB Commit (Acceptance Point, `UQ-1`) & Post-Commit `LUA_COMMIT_QUOTA` (Rev.6 Branch B Corrected):**
   - 1 transaction (lock order `send_idempotency` → `send_messages` → `send_usage_daily`): fenced `send_idempotency` (`pending → accepted` WHERE `message_id = ownershipToken`, `responseStatus`, `responseBody`) + insert `send_messages` (`status='queued'`, `ip_id=null`) + guarded `send_usage_daily.sent += units` (`<= dailyLimit`) + read `(postCommitDbSent, postCommitMaxRefundId)` while holding `X` lock.
   - Immediately post-commit: call best-effort `LUA_COMMIT_QUOTA` (atomically removes `reservationId` from `inflightKey` and advances `baseKey` obeying the Epoch Invariant; if Branch B requires resync and returns `{ -2, "resync_floor" }`, `reservationId` remains intact in `inflightKey` and caller executes best-effort `readQuotaSnapshot` + `LUA_RAISE_QUOTA_FLOOR(..., completedReservationId=reservationId)` which atomically removes `reservationId` across `hydrated`, `raised`, and `unchanged`, leaving it intact only on error or `{ -2, "stale_snapshot" }`; Redis failure logs warning without reversing acceptance).
   - Rollback deletes written objects, calls `LUA_RELEASE_QUOTA` (`HDEL inflightKey`, never touches `baseKey`), and runs fenced cleanup of `pending` idempotency.
7. **Post-Commit Dispatch & Recovery (`UQ-1`):**
   - Enqueue `{ messageId }` with `jobId = messageId`, `delay = scheduledAt ? max(0, scheduledAt - now) : 0`, `attempts = 5`, exponential backoff.
   - Post-commit enqueue failures retain DB rows & quota, log/alert, return `202`/`207`, and are recovered by `send-delivery-reconcile`.
8. **Scheduled Wait & Cancellation (`DELETE /v1/emails/:id`, `UQ-4a`, `RQ-2`, §5.2, `PQ-2` Option A):**
   - Payload stays in `ObjectStorage` up to 30 days (protected while `queued`/`sending`; 35-day S3 lifecycle safety cap).
   - `DELETE` (`full` scope, `full` status): tenant lookup (`404` cross-tenant) → authoritative MySQL tx (`dbNow = NOW(3)`): atomic `UPDATE send_messages SET status='cancelled' WHERE ... AND status='queued' AND scheduled_at IS NOT NULL AND scheduled_at > dbNow` (`0` rows → `409 EMAIL_NOT_CANCELLABLE`); if same UTC day AND `scheduledAt - dbNow >= 60_000` (no daily cap), decrement `send_usage_daily.sent` + insert into `send_quota_refunds` (`UNIQUE (message_id)`) in the same tx.
   - Post-commit best-effort Redis `LUA_APPLY_REFUND` (updating `rwm` in `send:quota:wm:<tenantId>:<YYYY-MM-DD>`) + BullMQ `getJob(id)?.remove()` + payload delete. Redis unavailability NEVER fails or reverses `DELETE` (logs warning, returns `200 OK` with `quotaRefunded: true, refundedUnits, quotaSyncStatus: "pending_reconciliation"`, reconciled by 5-min `send-quota-reconcile`; worker DB check blocks any lingering BullMQ job).
9. **Worker Claim, Re-Check, Submit & Cleanup (`send-delivery`, `UQ-2`, `UQ-3`, `RQ-3`):**
   - Atomic DB claim `queued → sending` (`send_messages.claim_token`, `claimed_until = NOW(3) + 5m`; exposes `sending` on `GET /v1/emails/:id`; skips `cancelled`/terminal/claimed rows; distinct from `PQ-1` idempotency ownership).
   - Outside DB tx: fresh DB `assertCanSend(tenantId)` + fresh `isSendable(workerCtx, domainId)` + fresh active `suppressions` check (hit → `suppressed` + `send_events(suppressed)` + scrub payload) + `ObjectStorage.get()` + `decryptBuffer()`.
   - Call `mailServer.submit({ messageId, ... })` (hard timeout `< lease`):
     - Success → token-fenced `sending → sent` + `send_events(sent, smtpResponse)` in 1 tx → delete payload.
     - `permanent_rejected` / `MailServerValidationError` / missing or corrupt payload / policy block → `sending → failed` + delete payload + `UnrecoverableError`.
     - `outcome_unknown` → probe `getSubmissionStatus(messageId)`: `"accepted"` → `sent` + event; else retry with same `messageId` via BullMQ (`job.attemptsMade + 1 < 5` releases `sending → queued` keeping payload; attempt 5 → `failed` + delete payload).
10. **Inspection & Maintenance:**
    - `GET /v1/emails/:id` (`full` scope, `read-only` status): tenant-scoped `send_messages` (`404` cross-tenant) + `send_events` ordered `occurred_at ASC, id ASC`.
    - `send-delivery-reconcile` (1-min cron + 60s worker interval, `system_locks`), `send-quota-reconcile` (5-min cron, `RQ-4(2)` + `PQ-2` Option A), `send-payload-orphan-cleanup` (daily `02:30 UTC`, 15-min grace window, `ObjectStorage.list()`). No `send_idempotency` background purge job (`Option 3-A`).

---

## E. Database and Schema Changes

> **Stage 1 / Stage 2 Compliance Notice:** No migrations, seeds, DB deployments, or `prisma generate` are executed by the agent. In Stage 2, only Prisma schemas, the migration SQL file, and `prisma/README.md` are prepared. The operator must execute `npm run db:migrate` and `npm run db:generate` before running against MySQL.

### E.1 Classification of Every Schema Element
| Model / SQL Element | Classification | Authority / Justification |
|---|---|---|
| `send_messages` 16 base columns, 9 base statuses, monthly `RANGE COLUMNS (created_at)` partitioning, `PRIMARY KEY (id, created_at)`, **zero FKs** | **Required by Schema Lessons + Task Req 2** | Schema Lessons lines 4322–4384; MySQL 8 partitioning rules. **No `delivery_attempts` column** (`RQ-3` rejected). **No refund columns** (`PQ-2`). |
| `send_messages.status` adds `'sending'` + `claim_token CHAR(36) NULL` + `claimed_until DATETIME(3) NULL` | **Confirmed by User (`UQ-2`) — Schema Lessons Update** | DB-authoritative **worker message claim**; `sending` publicly exposed on `GET /v1/emails/:id`. Requires updating Schema Lessons documentation. |
| `send_messages` secondary indexes `(id)`, `(tenant_id, id)`, `(tenant_id, created_at)`, `(tenant_id, status, created_at)`, `(tenant_id, idempotency_key)`, `(status, created_at)` | **Proposed Engineering Indexes** | Fast `GET`/`DELETE`, worker reload, and partition-pruned `send-delivery-reconcile`. |
| `send_events` 6 columns (`BIGINT AUTO_INCREMENT` PK, 8-value `type`, `hard\|soft` `bounce_type`), no SQL FK to partitioned `send_messages`, `send_events_bounce_type_chk`, index `(message_id, occurred_at, id)` | **Required by Schema Lessons + Task Req 2** | Schema Lessons lines 4406–4439; CHECK `(type = 'bounced') = (bounce_type IS NOT NULL)`. |
| `SendEvent` in `PLATFORM_GLOBAL_MODELS` (`src/core/db/tenant-scope.ts`) | **Required by Task Req 2** | No `tenant_id` column; always reached via tenant-scoped `send_messages`. |
| `suppressions` 8 columns, `active_email` `VIRTUAL` generated column (`IF(removed_at IS NULL, email, NULL)`), `UNIQUE (tenant_id, active_email)`, FKs `tenants(id) CASCADE` & `users(id) SET NULL`, plus both BR-18 CHECKs (`D6-A`) | **Required by Schema Lessons + Task Req 2 + Confirmed `D6-A`** | `activeEmail` mapped nullable read-only in Prisma; neither CHECK references `removed_by` (MySQL `SET NULL` FK rule). |
| `send_usage_daily` 6 exact Schema Lessons columns (`tenant_id`, `day DATE`, `sent`, `delivered`, `bounced`, `complained`), `PRIMARY KEY (tenant_id, day)`, `FK tenants(id) CASCADE`, non-negative CHECKs | **Required by Schema Lessons + Confirmed `UQ-4(b)` & `RQ-4(1)`** | Durable DB-backed accepted-recipient quota counter; **zero extra columns**; tenant-scoped (NOT in `PLATFORM_GLOBAL_MODELS`). |
| `send_quota_refunds` (**non-partitioned**, 7 columns: `id BIGINT AUTO_INCREMENT PK`, `message_id CHAR(36) NOT NULL UNIQUE`, `tenant_id CHAR(36) NOT NULL FK -> tenants(id) CASCADE`, `quota_day DATE NOT NULL`, `units INT UNSIGNED NOT NULL`, `CHECK (units > 0)`, `created_at DATETIME(3) NOT NULL`, `reconciled_at DATETIME(3) NULL`; indexes `(reconciled_at, quota_day, id)` and `(tenant_id, quota_day, id)`) | **Approved by User (`PQ-2` Option A)** | Durable at-most-once cancellation-refund ledger enabling concurrency-safe Redis reconciliation after outages without modifying `send_usage_daily` or `send_messages`. Tenant-scoped (NOT in `PLATFORM_GLOBAL_MODELS`). |
| `send_idempotency` (existing table — **ZERO schema changes**) | **Confirmed by User (`PQ-1` Option A)** | Reuses existing `message_id CHAR(36) NOT NULL` (ownership token) and `updated_at DATETIME(3) NOT NULL` (20s heartbeat via MySQL `NOW(3)`). No `claim_token`/`lease_until` columns added. |
| Inverse relations on `prisma/schema/identity.prisma`: `Tenant.suppressions`, `Tenant.sendUsageDaily`, `Tenant.sendQuotaRefunds`, `User.removedSuppressions` | **Required by Prisma FKs** | Mirrors real SQL FKs only (`send_messages`/`send_events` have no FKs). |
| Explicit `DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci` on all new tables | **Project Convention** | Documented in `prisma/README.md`. |

### E.2 Hand-Written SQL Parts (Documented in `prisma/README.md`)
1. `send_messages`: composite `PRIMARY KEY (id, created_at)`, zero FKs, `PARTITION BY RANGE COLUMNS (created_at)` with monthly partitions `p2026_11`..`p2027_12` + `p_max VALUES LESS THAN (MAXVALUE)` (**no** `delivery_attempts` column/CHECK and **no** refund columns).
2. `send_events`: `CONSTRAINT send_events_bounce_type_chk CHECK ((type = 'bounced') = (bounce_type IS NOT NULL))`.
3. `suppressions`: `active_email VARCHAR(320) GENERATED ALWAYS AS (IF(removed_at IS NULL, email, NULL)) VIRTUAL`, `UNIQUE INDEX suppressions_tenant_id_active_email_uq (tenant_id, active_email)`, `CONSTRAINT suppressions_no_remove_complaint_chk CHECK (reason <> 'complaint' OR removed_at IS NULL)`, `CONSTRAINT suppressions_removed_reason_chk CHECK ((removed_at IS NULL) = (removed_reason IS NULL))` + read-only Prisma field warning.
4. `send_usage_daily`: `CHECK (sent >= 0)`, `CHECK (delivered >= 0)`, `CHECK (bounced >= 0)`, `CHECK (complained >= 0)`.
5. `send_quota_refunds` (`PQ-2` Option A): non-partitioned table, `UNIQUE INDEX send_quota_refunds_message_id_uq (message_id)`, `CONSTRAINT send_quota_refunds_units_chk CHECK (units > 0)`.
6. Collation `utf8mb4_0900_ai_ci` on all new tables.

---

## F. API Contract

All routes mounted under `/v1/emails` (`publicApiRouter`). Session login (`flexibleSendAuth`) removed.

### F.1 Endpoint Matrix
| Method | Path | Auth & Rate Limit | Tenant Status (§25) | Scope | Validation | Status Codes |
|---|---|---|---|---|---|---|
| `POST` | `/v1/emails` | `apiKeyAuth` → `apiKeyRateLimiter()` | `requireStatus("full")` | `send_only`, `full` | `body: sendEmailSchema` | `202` |
| `POST` | `/v1/emails/batch` | `apiKeyAuth` → `apiKeyRateLimiter()` | `requireStatus("full")` | `send_only`, `full` | `body: sendBatchEmailSchema` (envelope 1–100) + per-item `sendEmailSchema` | `202` (all accepted) / `207` (partial or 0 accepted) |
| `GET` | `/v1/emails/:id` | `apiKeyAuth` → `apiKeyRateLimiter()` | `requireStatus("read-only")` | `full` | `params: emailIdParamSchema` | `200` |
| `DELETE` | `/v1/emails/:id` | `apiKeyAuth` → `apiKeyRateLimiter()` | `requireStatus("full")` | `full` | `params: emailIdParamSchema` | `200` |

### F.2 Validation Rules (`D3` & `UQ-5a`)
- **`sendEmailSchema` (`.strict()`, camelCase):**
  - `from`: trimmed valid email (`max 320`).
  - `to`: valid email or array (`min 1`, `max 50`).
  - `cc`, `bcc`: optional valid email or array (`max 50` each).
  - `replyTo`: optional valid email (`max 320`).
  - `subject`: `min(1).max(255)`, rejects `\r`/`\n`.
  - `html`, `text`: optional strings; `.refine(d => Boolean(d.html || d.text), { message: "EMAIL_CONTENT_REQUIRED" })` (preserves `schema-localization.test.ts`).
  - `headers`: optional `Record<string, string>` (max 50; rejects `\r`/`\n` and reserved envelope headers `from`, `to`, `cc`, `bcc`, `subject`, `dkim-signature`, `return-path`, `message-id`).
  - `attachments`: optional array (`max 10`) of `{ filename: 1–255 (no '/', '\\', CR/LF), content: valid non-empty Base64, contentType?: max 128 default "application/octet-stream" }`; total decoded attachment bytes per message `<= 7 * 1024 * 1024` (7 MiB).
  - `tags`: optional `Record<string, string>` (max 20 entries; keys 1–64 `^[a-zA-Z0-9_.-]+$`; values 0–256).
  - `scheduledAt`: optional ISO-8601 datetime with timezone/offset (`z.string().datetime({ offset: true })`). Window validated against `this.now()`: **`now < scheduledAt <= now + 30d`** (strictly future; inclusive 30-day upper bound).
- **`sendBatchEmailSchema`:** `z.object({ messages: z.array(z.unknown()).min(1).max(100) }).strict()`.
- **`emailIdParamSchema`:** `z.object({ id: z.string().uuid("INVALID_UUID") })`.
- **Global `10 MiB` JSON limit (`UQ-5a`):** Applies to the complete HTTP body (single or batch, including Base64 4/3 expansion). Exceeding `10 MiB` returns `413 PAYLOAD_TOO_LARGE`.

### F.3 Unified Batch Response Contract (`D2-C`, `RQ-1a`, `RQ-1b`) & Endpoint Shapes
- **`POST /v1/emails` (`202`):** `{ id, status: "queued", to, subject, scheduledAt, createdAt }`
- **`POST /v1/emails/batch` — Uniform Contract Across All Three Outcomes:**
  - **Outcome 1 — All accepted (`accepted === total`, `rejected === 0`):** HTTP **`202 Accepted`**, `{ summary: { total, accepted: total, rejected: 0 }, results }` (every item `status: "accepted"`, `httpStatus: 202`, `data`).
  - **Outcome 2 — Partially accepted (`0 < accepted < total`):** HTTP **`207 Multi-Status`** (plus `Retry-After` HTTP header if any item rejected with `429 DAILY_LIMIT_EXCEEDED`), `{ summary: { total, accepted, rejected }, results }`.
  - **Outcome 3 — None accepted (`accepted === 0`, `rejected === total`):** HTTP **`207 Multi-Status`** (plus `Retry-After` HTTP header if any item rejected with `429 DAILY_LIMIT_EXCEEDED`), `{ summary: { total, accepted: 0, rejected: total }, results }`. No `accepted` `send_idempotency` row created.
  ```json
  {
    "summary": { "total": 3, "accepted": 1, "rejected": 2 },
    "results": [
      {
        "index": 0,
        "status": "accepted",
        "httpStatus": 202,
        "data": { "id": "uuid-0", "status": "queued", "to": "a@example.com", "subject": "Hi", "scheduledAt": null, "createdAt": "2026-11-29T12:00:00.000Z" }
      },
      {
        "index": 1,
        "status": "rejected",
        "httpStatus": 422,
        "error": { "code": "RECIPIENT_SUPPRESSED", "message": "...", "details": { "recipient": "b@example.com", "recipients": ["b@example.com"] } }
      },
      {
        "index": 2,
        "status": "rejected",
        "httpStatus": 429,
        "error": { "code": "DAILY_LIMIT_EXCEEDED", "message": "...", "details": { "dailyLimit": 100, "currentUsage": 100, "retryAfterSeconds": 43200 } }
      }
    ]
  }
  ```
- **`GET /v1/emails/:id` (`200`):** `{ id, status, from, to, cc, bcc, subject, tags, domainId, apiKeyId, scheduledAt, createdAt, events: [{ id, type, bounceType, smtpResponse, occurredAt }] }`.
  - Public `status` values include `"sending"` (`UQ-2`): `"queued" | "sending" | "sent" | "delivered" | "delivery_delayed" | "bounced" | "complained" | "suppressed" | "failed" | "cancelled"`.
  - **Non-Monotonic Public Status Transition (`"sending"` → `"queued"`):** The public `"sending"` status is **not strictly forward-only** and may transition **back to `"queued"`** in cases such as:
    - **Transient worker retries:** When a retryable delivery error occurs on attempts 1–4 (`!isFinalAttempt`), the worker releases its DB claim (`sending → queued`) while keeping the payload intact so BullMQ can retry with exponential backoff.
    - **Stale-claim recovery:** When a worker crashes mid-claim and `claimed_until` expires, `send-delivery-reconcile` Pass 2 probes `getSubmissionStatus(messageId)` and, if `"not_found"` or `"unknown"` with remaining retry budget (or lost BullMQ job), resets `sending → queued` for re-dispatch.
    - **Consumer contract (Frontend & SDKs):** Frontend views, polling loops, state machines, and SDK clients MUST handle `"sending" → "queued"` transitions safely (e.g., render the latest authoritative status from `GET /v1/emails/:id` without rejecting regressions from `"sending"` back to `"queued"`, without treating `"sending"` as a one-way irreversible state, and without corrupting progress indicators or client caches). All other status semantics remain unchanged.
  - Events ordered `occurredAt ASC, id ASC`; `BigInt` `id` serialized as string; internal `claim_token`/`claimed_until` and body/attachments never returned.
- **`DELETE /v1/emails/:id` (`200`, `RQ-2`, §5.2 & `PQ-2` Option A):**
  `{ id, status: "cancelled", quotaRefunded: boolean, refundedUnits: number, quotaSyncStatus: "applied" | "pending_reconciliation" | "not_applicable" }`
  - `quotaRefunded` and `refundedUnits` always reflect the authoritative committed MySQL refund; `quotaSyncStatus` distinguishes immediate Redis sync (`"applied"`) from pending reconciliation after a Redis outage (`"pending_reconciliation"`), or `"not_applicable"` when no refund was eligible.
- **Error Catalog (EN & AR localized):**
  - `401`: `API_KEY_INVALID`, `API_KEY_REVOKED`
  - `403`: `FEATURE_NOT_IN_PLAN`, `ACCOUNT_*`, `FORBIDDEN`, `AUP_NOT_ACCEPTED`, `SENDING_PAUSED`, `INSUFFICIENT_SCOPE`, **`SEND_DOMAIN_NOT_VERIFIED`**, `DOMAIN_LOCKED`, `UNVERIFIED_RECIPIENT_TRIAL`
  - `404`: `NOT_FOUND` (missing or foreign-tenant `:id`)
  - `409`: **`EMAIL_NOT_CANCELLABLE`**, `IDEMPOTENCY_IN_PROGRESS`
  - `413`: **`PAYLOAD_TOO_LARGE`** (from `error-handler.ts`)
  - `422`: `VALIDATION_FAILED`, `IDEMPOTENCY_KEY_REUSED`, **`RECIPIENT_SUPPRESSED`** (`details: { recipient, recipients }`)
  - `429`: `RATE_LIMIT_EXCEEDED` (`Retry-After: 1`), `DAILY_LIMIT_EXCEEDED` (`Retry-After: <seconds until UTC midnight>`, `details: { dailyLimit, currentUsage, retryAfterSeconds }`)
  - `503`: `SERVICE_UNAVAILABLE` (production Redis quota failure on send, ObjectStorage outage, DB unreachable), `RATE_LIMITER_UNAVAILABLE`.

---

## G. Worker and Queue Design

- **Queue & Wiring:** `QUEUE_NAMES.SEND_DELIVERY` (`"send-delivery"`) dispatched in `src/apps/worker.ts` `processJob()` → `processSendDeliveryJob(job)`.
- **Job Contract:** `name: "deliver-email"`, `data: { messageId }` (IDs-only), `jobId: messageId`, `delay = scheduledAt ? max(0, scheduledAt - now) : 0`, `attempts: 5`, `backoff: { type: "exponential", delay: 1000 }`.
- **DB-Authoritative Atomic Worker Claim (`UQ-2`, `RQ-3` — distinct from `PQ-1` idempotency ownership):** Short TX-1 sets `status = 'sending'`, `claim_token = uuid`, `claimed_until = NOW(3) + 5m` guarded by `status = 'queued' AND (scheduled_at IS NULL OR scheduled_at <= NOW(3))`. No DB tx held during I/O. Skips `cancelled`/terminal/already-claimed rows immediately (also protecting against undelivered cancels when BullMQ removal failed during a Redis outage, §5.2).
- **Pre-Submission Re-Checks (fresh DB, bypassing 60s API-key cache):**
  1. `tierService.assertCanSend(message.tenantId)` (product active, §25 status, AUP, not paused).
  2. `isSendable(workerCtx, message.domainId)` (purpose `send|both`, `status IN ('verified','degraded')`, `verifiedAt != null`, `SPF='ok'`, `DKIM='ok'`).
  3. Active `suppressions` across `to ∪ cc ∪ bcc` → hit atomically marks `suppressed` + inserts `send_events(type='suppressed')` in 1 tx + deletes payload + stops (0 submits).
- **Payload Read & Decryption (`D1-A`, `UQ-5b`):** `objectStorage.get(key)` + `decryptBuffer()`. `s3Storage.get`/`localStorage.get` fixed to throw `404` ONLY on `NoSuchKey`/`ENOENT` (permanent → `failed` + `UnrecoverableError`), while network/5xx/I/O errors propagate as transient retries.
- **MailServer Submission & 5-Attempt Target (`UQ-3`, `RQ-3`):** `mailServer.submit({ messageId, ... })` with hard timeout `< lease`; attempt finality tracked via BullMQ `job.attemptsMade + 1 >= (job.opts.attempts ?? 5)` (no `delivery_attempts` DB column):
  - Success → token-fenced TX-2 (`sending → sent` + `send_events(sent, smtpResponse)` when `count === 1`) → delete payload. `ip_id` stays `null`.
  - `permanent_rejected` / `MailServerValidationError` → TX-2 `sending → failed` → delete payload → `UnrecoverableError`.
  - `outcome_unknown` → probe `mailServer.getSubmissionStatus?.(messageId)`: `"accepted"` → TX-2 `sent` + event; else at-least-once retry with same `messageId` (attempts 1–4 release `sending → queued` keeping payload; attempt 5 → `failed` + delete payload).
  - **Honest durability boundary (`RQ-3`):** Under normal Redis/BullMQ persistence (AOF), BullMQ enforces 5 attempts. Across Redis data loss or repeated worker `SIGKILL`/OOM hard-crashes with job loss, attempt history is not persisted in MySQL and `send-delivery-reconcile` will re-enqueue with a fresh `attempts: 5` budget (see Section J.1).
- **Background Maintenance Jobs (all single-runner via `system_locks` `NOWAIT`; NO `send_idempotency` purge job per `Option 3-A`):**
  1. `send-delivery-reconcile`: 1-min `maintenance` cron + 60s worker `setInterval`/startup fallback (recovers missed/partial enqueues, lost 30-day scheduled jobs after Redis flush, failed BullMQ jobs, and expired `sending` leases).
  2. `send-quota-reconcile`: 5-min `maintenance` cron (`RQ-4(2)` + `PQ-2` Option A; Phase 1 drains pending `send_quota_refunds` via `LUA_APPLY_REFUND` on `baseKey` using `{ hwm, rwm, epoch }` in `send:quota:wm:<tenantId>:<YYYY-MM-DD>` + `relKey` NX; Phase 2 enforces `MAX(baseKey, dbSent)` floor via `readQuotaSnapshot` `FOR SHARE` + `LUA_RAISE_QUOTA_FLOOR(..., completedReservationId=undefined)` incrementing `epoch` without deleting active `inflightKey` entries; Phase 3 prunes reconciled refund rows older than 7 days). *(Branch B post-commit callers also invoke `LUA_RAISE_QUOTA_FLOOR` passing `completedReservationId=reservationId` to atomically delete their completed reservation across `hydrated`/`raised`/`unchanged`.)*
  3. `send-payload-orphan-cleanup`: daily `02:30 UTC` on `maintenance` (paginates `objectStorage.list("send-payloads/")`, 15-min grace window, deletes objects whose `send_messages` row is missing or terminal; never deletes `queued`/`sending`; backed by 35-day S3 lifecycle rule; cadence/grace tuning validated in Stage 2).

---

## H. Quota and Idempotency State Machines

### H.1 Quota & Durable `send_usage_daily` + `send_quota_refunds` Lifecycle (`PQ-2` Option A — Rev.6 Branch B Corrected Protocol, Pending User Approval)
```mermaid
stateDiagram-v2
    [*] --> PreChecks: POST /v1/emails or /batch
    PreChecks --> RejectedZeroQuota: Single fail OR 0 valid items in batch (207)
    PreChecks --> IdemReplay: Active Idempotency-Key already accepted
    PreChecks --> IdemClaimed: Atomic claim/reclaim pending + start 20s heartbeat (PQ-1)
    IdemClaimed --> RedisHydrate: baseKey missing -> FOR SHARE dbSent + maxRefundId -> LUA_HYDRATE_QUOTA (hwm, epoch+=1)
    IdemClaimed --> RedisOutage503: Redis error in prod -> fail closed 503 (fenced pending cleanup)
    RedisHydrate --> QuotaReserve: LUA_RESERVE_QUOTA / LUA_RESERVE_BATCH_QUOTA (base + inflight <= limit)
    IdemClaimed --> QuotaReserve: baseKey present
    QuotaReserve --> QuotaDenied: Single 429 OR Batch 0-accepted 207 + Retry-After (fenced pending cleanup)
    QuotaReserve --> ReservedInflight: inflightKey[resId] = units:exp:epoch (baseKey untouched)
    ReservedInflight --> ReleasedOnce: Storage fail OR MySQL tx rollback/guard fail OR ownership lost
    ReleasedOnce --> [*]: LUA_RELEASE_QUOTA (HDEL inflightKey only; baseKey untouched even after floor raise)
    ReservedInflight --> CommittedDurable: MySQL tx commits fenced idem(accepted) + send_messages(queued) + send_usage_daily(sent += units)
    CommittedDurable --> QuotaCommitted: Post-commit LUA_COMMIT_QUOTA settles inflight -> baseKey (Epoch Invariant)
    CommittedDurable --> BranchBResync: Branch B postCommitMaxRefundId < rwm -> returns {-2, resync_floor} keeping inflight[resId] intact
    BranchBResync --> QuotaCommitted: Follow-up FOR SHARE + LUA_RAISE_QUOTA_FLOOR(..., completedReservationId) atomically HDELs resId across hydrated/raised/unchanged (kept intact on error or -2 stale_snapshot)
    QuotaCommitted --> Enqueued: Fast-path queue.add / addBulk succeeds (202 or 207)
    QuotaCommitted --> ReconcilePending: Fast-path enqueue partial/full fail (202/207; UQ-1)
    ReconcilePending --> Enqueued: send-delivery-reconcile enqueues missing jobId(s)
    Enqueued --> CancelledRefundedApplied: DELETE eligible (same UTC day & >= 60s) -> DB tx decrements sent + send_quota_refunds -> Redis LUA_APPLY_REFUND on baseKey -> reconciled_at=NOW(3)
    Enqueued --> CancelledRefundPendingSync: DELETE eligible while Redis offline -> DB tx commits + 200 OK (quotaSyncStatus=pending_reconciliation)
    CancelledRefundPendingSync --> CancelledRefundedApplied: 5m send-quota-reconcile Phase 1 runs LUA_APPLY_REFUND on baseKey (guards relKey & hwm, updates rwm)
    Enqueued --> CancelledNoRefund: DELETE ineligible (later UTC day OR < 60s) -> cancelled, quotaRefunded=false, quotaSyncStatus=not_applicable
    Enqueued --> TerminalNoRefund: Worker sent / suppressed / failed (quota never refunded)
```

### H.2 Idempotency State Machine (`send_idempotency`, 24h TTL + `PQ-1` Option A + `IQ-1` Option 1A + `IQ-2` Option 2A + `Option 3-A`)
```mermaid
stateDiagram-v2
    [*] --> Lookup: Request with Idempotency-Key (MySQL NOW(3))
    Lookup --> AcceptedReplay: status=accepted & expiresAt > NOW(3) & hash matches (replay 202/207)
    Lookup --> HashMismatch422: Active accepted or fresh pending & hash differs (422)
    Lookup --> InProgress409: status=pending & updatedAt > NOW(3)-60s & hash matches (409)
    Lookup --> FailedRefused422: status=failed -> NEVER reclaim (422 IDEMPOTENCY_KEY_REUSED; IQ-1 Option 1A)
    Lookup --> PreChecks: No row OR Path 1 stale pending (updatedAt <= NOW(3)-60s) OR Path 2 expired accepted (expiresAt <= NOW(3); IQ-2 Option 2A)
    PreChecks --> ZeroAcceptedNoPersist: Single fail OR Batch 0-valid (no claim touched)
    PreChecks --> AtomicAcquire: Single valid OR Batch >=1 candidates (fresh UUID token in message_id)
    AtomicAcquire --> FailedRefused422: Lost race & re-read status=failed (422 IDEMPOTENCY_KEY_REUSED)
    AtomicAcquire --> InProgress409: Lost concurrent race (affectedRows=0, re-read fresh pending)
    AtomicAcquire --> AcceptedReplay: Lost concurrent race (re-read newly active accepted)
    AtomicAcquire --> PendingOwned: Won INSERT or 2-path atomic conditional UPDATE (stale pending >60s OR expired accepted >24h; updated_at=NOW(3), start 20s heartbeat)
    PendingOwned --> PendingOwned: Heartbeat every 20s updates updated_at=NOW(3) WHERE status=pending AND message_id=token
    PendingOwned --> HeartbeatAbort: Heartbeat affectedRows=0 OR DB failures >=50s -> abort uploads, HDEL inflight, delete staged objects, skip commit
    PendingOwned --> CleanedUp: Pre-commit fail (quota/storage/DB/0-accepted batch) -> fenced DELETE WHERE status=pending AND message_id=token
    PendingOwned --> StaleReclaimable: Process crash (SIGKILL) -> heartbeat stops -> >60s -> next request atomically reclaims (Path 1)
    PendingOwned --> OwnershipLostRollback: GC pause >60s -> fenced commit UPDATE affectedRows=0 -> rollback tx, HDEL inflight, delete own objects, leave new owner intact
    PendingOwned --> AcceptedCommitted: Fenced UPDATE in acceptance tx sets status=accepted, message_id, responseStatus, responseBody, updated_at=NOW(3)
    AcceptedCommitted --> ExpiredReclaimable: After 24h (expiresAt <= NOW(3)) -> next request may atomically reclaim as new send (Path 2; IQ-2 Option 2A; not duplicate-safe)
```
- **Single message (`POST /v1/emails`):** Fingerprint = `sha256({ kind: "single", message: canonical(input) })`. Committed → `status = 'accepted'`, `message_id = msg.id`, `responseStatus = 202`, `responseBody = SentMessageResult`.
- **Partial batch (`POST /v1/emails/batch`):** Fingerprint = `sha256({ kind: "batch", messages: rawMessages })` (never collides with single-message keys).
  - **0 items accepted (`RQ-1b`):** `send_idempotency` is NEVER stored as `accepted` (not claimed if `0` pre-check candidates; fenced-deleted if `0` items fit quota).
  - **≥ 1 items accepted (`202` or `207`):** Fenced commit inside the same DB transaction stores `status = 'accepted'`, `message_id = accepted[0].id`, `responseStatus = 202 | 207`, `responseBody = { summary, results }`.
  - **Retry within 24h with identical batch:** Replays exact cached `202`/`207` response (`summary` + `results` with identical IDs/errors) — never duplicates already-accepted items.
  - **Retry within 24h with modified batch:** Hash differs → `422 IDEMPOTENCY_KEY_REUSED`.

---

## I. Testing Strategy (Unit Suites + Mandatory Real MySQL & Redis Integration Suites)

> **Critical Testing Boundary:** Unit tests using in-memory mocks and simulated stores are fast and valuable for isolated logic, Zod validation, localization, error mapping, and deterministic service branching, **but in-memory mocks DO NOT prove real InnoDB row locking, `SELECT ... FOR SHARE` serialization, MySQL `NOW(3)` behavior, transaction isolation/deadlocks, or real Redis Lua atomicity**. Those concurrency and recovery invariants MUST be established by the **real MySQL 8 + real Redis integration suites** defined in Section I.2.

### I.1 Unit Tests (Isolated Logic, Validation & Deterministic Coverage — `npm run test:unit`)

Runs offline with in-memory `EmailRepository`, real `FakeMailServer`, in-memory `ObjectStorage` (supporting `list()` & transient-vs-404 errors), `TierService` deterministic Lua-equivalent test store, and Express `app` via Supertest:

1. **`src/modules/send/send.jobs.test.ts` (Worker, Atomic Claim, Uncertain Outcomes, Reconciler & Orphan Sweeper):**
   - Full E2E path: `POST /v1/emails` (with binary attachments, tags, headers, `cc`, `bcc`) → `send_messages(queued)` + `send_usage_daily` + binary encrypted `ObjectStorage` blob → `{ messageId }` job → `processJob(QUEUE_NAMES.SEND_DELIVERY, job)` → `GET /v1/emails/:id` sees `"sending"` mid-flight → `FakeMailServer.submit` receives exact payload → `status='sent'` + 1 `sent` event + payload deleted + `ip_id=null` → `GET` returns chronological events.
   - Worker run twice → 1 `FakeMailServer.submit` call, 1 `sent` event.
   - Concurrent workers racing on same `messageId` → DB atomic claim (`queued → sending`) ensures exactly 1 submits (`UQ-2`).
   - Worker crash while `sending` → `claimed_until` expires → `send-delivery-reconcile` probes `getSubmissionStatus` (`"accepted"` → `sent` without double submit; `"not_found"`/`"unknown"` with `failed` BullMQ job → `failed`; `"not_found"`/`"unknown"` with missing job → resets `queued` & re-enqueues).
   - `MailServer` `outcome_unknown` (accept-then-timeout): `getSubmissionStatus` `"accepted"` → `sent` + 1 event without duplicate submit; `"not_found"` → retries & delivers once; `"unknown"` → retries up to 5 attempts (`job.attemptsMade`) with same `messageId` (`FakeMailServer` deduplicates); `permanent_rejected` / `MailServerValidationError` → immediate `failed` (`UnrecoverableError`).
   - Post-acceptance suppression → `suppressed` + `suppressed` event, payload deleted, 0 submits.
   - Post-acceptance account paused / tenant suspended / domain `failed` / domain `degraded` with broken SPF or DKIM → `failed` (`UnrecoverableError`), payload deleted, 0 submits.
   - Cancelled scheduled message (including when BullMQ job removal failed during a Redis outage, §5.2) → worker DB claim returns `affectedRows === 0`, skips, 0 submits.
   - Retries: transient failures on attempts 1–4 release `sending → queued` & keep payload; attempt 5 transitions to `failed` & deletes payload; fail 1–2 then succeed 3 → `sent` + 1 event.
   - `ObjectStorage.get()` transient error retries across 5 attempts; `404` missing or corrupt GCM auth tag → immediate `failed` (`UnrecoverableError`).
   - `send-delivery-reconcile`: post-commit missed enqueue (single & 40/60 partial batch) re-enqueued after 30s grace; 25-day scheduled job lost from Redis re-enqueued with remaining delay; `failed` BullMQ job reconciled to `failed`; active/delayed job skipped; `system_locks` `NOWAIT` skips overlapping runs.
   - `send-quota-reconcile` unit logic (`RQ-4(2)`, §5.2, `PQ-2`): Phase 1 pending refund drain, Phase 2 floor raise (`epoch += 1`), empty-restart hydration skip (`hwm >= refundId`), stale-snapshot rejection (`rwm`), out-of-order refunds (`id=6` pending, `id=8` fast-path), UTC midnight rollover, **Branch B `{ -2, "resync_floor" }` keeping `inflightKey` intact + `LUA_RAISE_QUOTA_FLOOR(..., completedReservationId)` atomic `HDEL` across `hydrated`/`raised`/`unchanged` (leaving intact on error/`stale_snapshot`)**, and **mandatory `95 / 100 / reserve 10 / floor raise / MySQL reject / release` unit regression** (full real-engine proof in Section I.2).
   - `send-payload-orphan-cleanup`: objects `< 15m` preserved; `> 15m` missing or terminal deleted; `> 15m` `queued`/`sending` (including 29-day scheduled) preserved.
2. **`src/modules/send/emails/email.service.test.ts` (Single, Partial Batch, Quota, Refunds & Idempotency):**
   - Exact Req 4 check order (failing pre-check uses 0 quota/storage/DB).
   - `isSendable()` (`UQ-6b`): unowned, `pending`, `verifying`, `failed` (even with stale SPF+DKIM), workspace-only, `verifiedAt=null`, or `degraded` with broken SPF/DKIM → `403 SEND_DOMAIN_NOT_VERIFIED`; `verified` or `degraded` with `verifiedAt != null` + `SPF=ok` + `DKIM=ok` → allowed; throwing domain lookup → propagates (never fails open).
   - Domain-limited key (`ctx.actor.domainId`): matching allowed; another sendable domain of same tenant → `403 DOMAIN_LOCKED`.
   - Trial account & sandbox key (`mr_test_...`): unverified `to`, `cc`, or `bcc` → `403 UNVERIFIED_RECIPIENT_TRIAL`; all verified → `202`.
   - Suppressions before acceptance (`to`/`cc`/`bcc`) → `422 RECIPIENT_SUPPRESSED` naming address(es); removed suppression allowed; cross-tenant isolated.
   - Unique recipient quota (`UQ-6a`): `to: [a], cc: [a, b], bcc: [b, c]` = `3` units; batch sums per-message unique recipients; `429` includes `retryAfterSeconds`.
   - Redis failure in production (`NODE_ENV="production"`): `reserveDailyQuota` fails closed `503 SERVICE_UNAVAILABLE` (no memory fallback); Redis cold start hydrates from `send_usage_daily.sent` + `send_quota_refunds` watermark.
   - Pre-commit ObjectStorage or DB rollback releases Redis `inflightKey` **exact once** (`HDEL`, never touches `baseKey`); post-commit `queue.add` failure retains quota (`LUA_COMMIT_QUOTA` / Branch B `LUA_RAISE_QUOTA_FLOOR`), returns `202`, logs alert, recovers via reconciler (`UQ-1`).
   - **Partial batch (`D2-C`, `RQ-1a`, `RQ-1b`):**
     - Mixed valid + invalid → `207 Multi-Status` with `{ summary, results }`; only valid items saved, counted in `send_usage_daily`, uploaded, and enqueued; rejected items consume `0` quota.
     - All valid → `202 Accepted`; all invalid (`0` accepted) → `207 Multi-Status`, `accepted: 0`, `0` quota, `0` DB rows, NO `accepted` `send_idempotency` row.
     - **Mid-batch quota exhaustion (`RQ-1a`):** 10 valid messages (1 recipient each) with 6 remaining quota → items `0..5` accepted (`202`), items `6..9` rejected with `429 DAILY_LIMIT_EXCEEDED`, HTTP `207 Multi-Status` + `Retry-After`; exact 6 quota units consumed; 0 valid items fitting quota → `207 Multi-Status` + `Retry-After`, `accepted: 0`, NO `accepted` `send_idempotency` row.
     - Partial batch + `Idempotency-Key` retry → replays exact `207` with identical IDs & errors (0 duplicates, 0 extra quota); modified payload with same key → `422 IDEMPOTENCY_KEY_REUSED`.
     - ObjectStorage failure mid-batch aborts cleanly, deletes written objects, releases `inflightKey` once, runs fenced cleanup of `pending` idempotency → `503`.
     - Partial post-commit enqueue failure (40 of 80 accepted enqueued, 41st fails) → returns `207`/`202`, retains quota, reconciler enqueues only missing 40, all 80 reach `FakeMailServer` once.
   - **Cancellation, `send_quota_refunds` Ledger & Redis Outage Resilience (`RQ-2`, §5.2 & `PQ-2` Option A — Zero Daily Refund Cap):**
     - Successful eligible cancellation (same UTC day, `scheduledAt - dbNow >= 60_000`, incl. exact `60_000ms` boundary) → `cancelled`, `send_usage_daily.sent` decremented, **exactly one** `send_quota_refunds` row created, Redis `baseKey` refunded once (`quotaRefunded: true, refundedUnits, quotaSyncStatus: "applied"`).
     - Unlimited eligible same-day cancellations (>100) all receive refunds (verifies rejected daily refund cap is NOT enforced).
     - Concurrent cancellation attempts on the same message → exactly 1 succeeds + 1 `send_quota_refunds` row, second gets `409 EMAIL_NOT_CANCELLABLE`.
     - Ineligible cancellations (cross-day `createdAt` yesterday UTC, OR `< 60s` cutoff `59_999ms`) → `cancelled`, **zero** `send_quota_refunds` rows created, `quotaRefunded: false, refundedUnits: 0, quotaSyncStatus: "not_applicable"`.
     - **Redis outage during `DELETE`:** Redis `LUA_APPLY_REFUND` & BullMQ `getJob().remove()` throw → MySQL cancellation + `send_usage_daily.sent` decrement + `send_quota_refunds(reconciled_at=NULL)` remain committed → `DELETE` returns **`200 OK`** with `quotaRefunded: true, refundedUnits, quotaSyncStatus: "pending_reconciliation"`, warning logged; lingering BullMQ job ignored by worker (`status = 'cancelled'`).
     - Cancel on `sending`, `sent`, `cancelled`, unscheduled, or past-due → `409 EMAIL_NOT_CANCELLABLE`.
   - **Hardened Durable Idempotency (`PQ-1` Option A + `IQ-1` 1A + `IQ-2` 2A — Service-Level Concurrency & Failure Cases; real DB locking proven in Section I.2):**
     - Active 24h replay, hash mismatch (`422`), DB error throws (no in-memory fallback).
     - **`IQ-1` Option 1A:** Legacy `status = 'failed'` record is NEVER reclaimed and always returns `422 IDEMPOTENCY_KEY_REUSED`.
     - **`IQ-2` Option 2A:** Expired `accepted` record (`expires_at <= NOW(3)`) is atomically reclaimed with fresh UUID token in `message_id` and updated `request_hash`, creates a new `send_messages` row, consumes quota independently, and replaces cached response/token even when the original message is still `queued` or scheduled `> 24h`.
     - **Case 1:** Two simultaneous requests with same `Idempotency-Key` → only one owner succeeds.
     - **Case 2:** Second request cannot steal a claim while first request is heartbeating every 20s (`409 IDEMPOTENCY_IN_PROGRESS`).
     - **Case 3:** Genuinely stale `pending` claim (`updated_at <= NOW(3) - 60s`) atomically reclaimed via single conditional `UPDATE` (never delete+insert).
     - **Case 4:** Old owner cannot finalize after newer owner reclaims (`affectedRows === 0` → tx rolls back `send_messages` & `send_usage_daily`, releases `inflightKey`, leaves newer owner intact).
     - **Case 5:** Old owner cannot delete/clean up newer owner's record (fenced `DELETE` affects `0` rows).
     - **Case 6:** Heartbeat failure (`affectedRows === 0` or sustained DB errors nearing 60s) stops old request before finalization.
     - **Case 7:** Slow ObjectStorage upload (`> 60s`, e.g., 75s) stays protected while 20s heartbeat runs.
     - **Case 8:** Failed finalization / ObjectStorage upload leaves no unsafe or untracked state (disjoint UUID keys deleted immediately + orphan-cleaner backstop).
   - 30-day scheduling boundary: `now` (`422`), `now + 1ms` (`202`), `now + 30d` (`202`), `now + 30d + 1ms` (`422`).
   - Tenant isolation: foreign tenant `get`/`cancel` → `404`.
3. **`src/modules/send/emails/email.routes.test.ts` (Supertest HTTP Contracts):**
   - User JWT cookie/Bearer rejected `401 API_KEY_INVALID` on all `/v1/emails*`.
   - `POST /v1/emails` (`202`), `>10 MiB` → `413 PAYLOAD_TOO_LARGE`, `429` with `Retry-After`, EN/AR localized errors.
   - `POST /v1/emails/batch`: 101 items → `422`, 0 items → `422`, all valid → `202`, mixed valid/invalid → `207`, all invalid → `207`, mid-batch quota exhaustion → `207` + `Retry-After`.
   - `GET /v1/emails/:id`: `full` + `active` → `200` (including `"sending"` status, non-monotonic `"sending" → "queued"` visibility after retry/stale-claim recovery, and ordered events); `full` + `restricted` → `200` (`read-only`); `full` + `suspended` → `403`; `send_only` → `403 INSUFFICIENT_SCOPE`; cross-tenant → `404`.
   - `DELETE /v1/emails/:id`: `full` cancels scheduled → `200` with `{ id, status: "cancelled", quotaRefunded, refundedUnits, quotaSyncStatus }`; Redis outage during `DELETE` still returns `200` with `quotaSyncStatus: "pending_reconciliation"`; `send_only` → `403`; `restricted` → `403`; non-cancellable → `409`; cross-tenant → `404`.
4. **Supporting Unit Suites:** `fake.mail-server.test.ts`, `tier.service.test.ts`, `encryption.test.ts`, `local.storage.test.ts`, `error-handler.test.ts`, `schema-localization.test.ts`.

### I.2 Mandatory Real MySQL 8 & Real Redis Integration Tests

#### Existing Repo Test-Infrastructure Audit (Evidence-Based)
- **`jest.config.ts:7` + `tests/setup/jest-env.ts:48-368`:** The default Jest config unconditionally loads `tests/setup/jest-env.ts`, which globally mocks `@prisma/client`, `ioredis`, and `bullmq` for **both** `npm run test:unit` and `npm run test:integration`. Existing `tests/integration/identity/auth-endpoints.test.ts` therefore runs against mocked Prisma, NOT real MySQL.
- **`tests/setup/global-setup.ts:16`:** Exists (with localhost safety guard `tests/setup/local-db-guard.ts` on `DATABASE_URL_TEST`) but is not wired in `jest.config.ts` AND executes `prisma db push --skip-generate --accept-data-loss`, which **cannot** materialize hand-written SQL migration constraints (`RANGE COLUMNS` monthly partitions on `send_messages`, `VIRTUAL` generated `active_email` on `suppressions`, and CHECK constraints).
- **`tests/setup/test-db.ts`:** Truncates identity/billing/mail tables only; does not yet include `send_*` / `suppressions` tables or a Redis test-DB cleanup helper.
- **Dependencies:** `@prisma/client`, `ioredis`, `bullmq`, `jest`, `ts-jest`, and `supertest` are ALREADY installed in `package.json` — **zero new npm packages required**.

#### Required Stage 2 Real-Integration Test Harness (Plan Requirement Only — No Config Edits in Stage 1)
1. **Dedicated Jest config (`jest.integration.config.ts`) + script (`npm run test:integration:real`):** Runs `tests/integration/send/**/*.integration.test.ts` **WITHOUT** `tests/setup/jest-env.ts` mocks, connecting directly to real local MySQL 8 and real local Redis (`ioredis`).
2. **Local-only safety guards:** Enforce `isLocalDatabaseHost(DATABASE_URL_TEST)` AND an equivalent localhost + non-zero DB-index guard on `REDIS_URL_TEST` (e.g., `redis://localhost:6379/15`) so integration tests can never touch shared/remote DBs or Redis DB 0.
3. **Environment prerequisites (operator-managed before running `test:integration:real`):** Local MySQL 8.0+ database migrated via **`prisma migrate deploy`** (NOT `prisma db push`) + `prisma generate`, and local Redis 7+ with `maxmemory-policy noeviction`.
4. **Isolation helpers (`tests/setup/send-integration-helpers.ts`):** Truncates `send_messages`, `send_events`, `suppressions`, `send_usage_daily`, `send_quota_refunds`, `send_idempotency`, `send_accounts`, `api_keys`, `domains`, `domain_dns_records`, `system_locks`, `tenants`, `users`, `tenant_products` and runs `FLUSHDB` on the isolated test Redis DB between tests.

#### Required Real Integration Test Suites

1. **`tests/integration/send/idempotency.integration.test.ts` (Real MySQL 8 + Real Redis — `PQ-1` Option A, `IQ-1` Option 1A, `IQ-2` Option 2A):**
   1. **Stale `pending` record reclaim after 60 seconds (Path 1):** Seed a `pending` row with `updated_at = TIMESTAMPADD(SECOND, -61, NOW(3))`; race concurrent reclaimers against real MySQL → verify exactly 1 wins `affectedRows === 1`, sets `updated_at = NOW(3)` and a fresh UUID ownership token in `message_id`, and contenders get `affectedRows === 0` (`409 IDEMPOTENCY_IN_PROGRESS` or cached replay once committed).
   2. **Expired `accepted` record reclaim after 24 hours (Path 2 — `IQ-2` Option 2A):** Seed an `accepted` row with `expires_at = TIMESTAMPADD(SECOND, -1, NOW(3))`; execute a send with the same `Idempotency-Key` → verify atomic conditional `UPDATE` reclaims ownership with a fresh UUID token in `message_id`, updates `request_hash`, resets `expires_at = NOW(3) + 24h`, commits a new `send_messages` row, and replaces the cached `send_idempotency` response and ownership token.
   3. **Concurrent reclaim attempts against the same expired `accepted` record:** Launch N parallel requests (`Promise.all`) against real MySQL `UNIQUE (tenant_id, idempotency_key)` targeting an expired `accepted` row (`expires_at <= NOW(3)`) → verify InnoDB serialization grants ownership to **exactly 1** request (`affectedRows === 1`) and all other requests follow existing idempotency conflict/replay behavior (`409 IDEMPOTENCY_IN_PROGRESS`, `422 IDEMPOTENCY_KEY_REUSED` on hash mismatch, or cached `202`/`207` replay if the winner already committed).
   4. **Retry after 24 hours while the original message remains `queued`:** Keep the original `send_messages` row in `status = 'queued'` with its `send_idempotency` row expired (`expires_at <= NOW(3)`), then retry the same `Idempotency-Key` → verify reclaim succeeds and creates a new `queued` message while leaving the original `queued` row untouched.
   5. **Retry after 24 hours while the original message remains scheduled (`D3` > 24h):** Seed an original `send_messages` row with `status = 'queued'` and `scheduled_at = NOW(3) + INTERVAL 5 DAY` whose `send_idempotency` row expired (`expires_at <= NOW(3)`), then retry the same `Idempotency-Key` → verify reclaim succeeds and leaves the original scheduled message row intact.
   6. **Verification that original and newly accepted messages may both exist:** Assert both the original `send_messages` row and the newly accepted `send_messages` row exist simultaneously in real MySQL (under the non-unique `(tenant_id, idempotency_key)` index) with distinct UUID `id`s and disjoint `ObjectStorage` keys, and that `send_idempotency` now points to the newly accepted message's cached response.
   7. **Verification of independent quota consumption for the new accepted attempt:** Verify against real MySQL `send_usage_daily.sent` and real Redis `baseKey` that the reclaimed post-24h request consumes its own recipient quota independently of the original accepted message.
   8. **Legacy `failed` record returns `422 IDEMPOTENCY_KEY_REUSED` without reclaim (`IQ-1` Option 1A):** Seed a `send_idempotency` row with `status = 'failed'` (both with `expires_at > NOW(3)` and `expires_at <= NOW(3)` and `updated_at <= NOW(3) - 60s`), submit a request with that `Idempotency-Key` → assert `422 IDEMPOTENCY_KEY_REUSED`, zero reclaim (`status`, `message_id`, `request_hash` unchanged), zero `send_messages` rows created, and zero quota consumed.
   9. **Old ownership token cannot heartbeat, finalize, or clean up after ownership has changed:** After a newer owner reclaims either a stale `pending` or expired `accepted` record with `newToken`, verify the old owner's real SQL heartbeat (`UPDATE`), finalization (`UPDATE ... status='accepted'`), and pre-commit cleanup (`DELETE`) all return `affectedRows === 0`, leaving the newer owner's row completely intact.
   10. **MySQL transaction rollback, clock uniformity & locking behavior:**
       - Force a DB error / ownership-loss throw inside the real acceptance transaction → verify InnoDB rolls back `send_messages`, `send_usage_daily`, and `send_idempotency` atomically.
       - Launch N parallel requests for a brand-new `Idempotency-Key` → verify InnoDB `UNIQUE (tenant_id, idempotency_key)` grants ownership to exactly 1 request and rejects contenders with `409 IDEMPOTENCY_IN_PROGRESS`.
       - Verify raw SQL MySQL `NOW(3)` writes/comparisons remain consistent even when an artificial Node.js `Date` offset is injected in the test process.
       - Verify tenant isolation (`UNIQUE (tenant_id, idempotency_key)` allows Tenant A and Tenant B to use identical keys concurrently without collision) and verify no FK or UNIQUE constraint exists on `send_idempotency.message_id`.

2. **`tests/integration/send/quota-reconciliation.integration.test.ts` (Real MySQL 8 + Real Redis — `PQ-2` Option A & Rev.6 Branch B Corrected Protocol):**
   - **Real `SELECT ... FOR SHARE` snapshot/hydration serialization:** Hold an open MySQL `DELETE` transaction (having updated `send_usage_daily` and inserted `send_quota_refunds` but not yet committed) while a concurrent hydration executes `readQuotaSnapshot` (`FOR SHARE`) → verify `FOR SHARE` blocks until the `DELETE` commits and observes BOTH the decremented `sent` AND the new `MAX(id)` atomically!
   - **Concurrent refund insertion & reconciliation:** Race concurrent `DELETE` requests on the same message against real MySQL (`UNIQUE (message_id)` on `send_quota_refunds` + `UPDATE send_messages WHERE status='queued'`) and race concurrent `send-quota-reconcile` runs (`system_locks` `FOR UPDATE NOWAIT` + real Redis `relKey` NX) → verify exactly 1 MySQL decrement, 1 ledger row, and 1 Redis decrement.
   - **Actual execution of all 7 Lua scripts against real Redis:** Verify `LUA_HYDRATE_QUOTA`, `LUA_RESERVE_QUOTA`, `LUA_RESERVE_BATCH_QUOTA`, `LUA_RELEASE_QUOTA`, `LUA_COMMIT_QUOTA`, `LUA_APPLY_REFUND`, and `LUA_RAISE_QUOTA_FLOOR` (with and without `completedReservationId`) execute cleanly on real Redis (including `redis.call('TIME')`, hash fields `{ hwm, rwm, epoch }`, `inflightKey` pruning, and 48h TTLs).
   - **MANDATORY REV.6 BRANCH B COVERAGE (Real MySQL 8 + Real Redis):**
     1. **`LUA_COMMIT_QUOTA` Branch B returns `{ -2, "resync_floor" }` without deleting `inflightKey`:** Create an in-flight reservation `res-b` at `epoch = 0`, raise `epoch` to `1` and advance `rwm` to `6`, then call real `LUA_COMMIT_QUOTA("res-b", postCommitDbSent, postCommitMaxRefundId=5)` → assert return value is `{ -2, "resync_floor" }` AND `HEXISTS inflightKey "res-b" === 1` (reservation intact, zero premature removal, zero temporary undercount gap).
     2. **Failed floor resynchronization leaves the reservation intact:** Simulate a failure during the follow-up `readQuotaSnapshot` or Redis `LUA_RAISE_QUOTA_FLOOR` after `{ -2, "resync_floor" }` → assert `HEXISTS inflightKey "res-b" === 1` and effective usage (`base + inflightSum`) preserves conservative quota enforcement without undercount.
     3. **Successful `LUA_RAISE_QUOTA_FLOOR(..., completedReservationId)` removes `completedReservationId` atomically across ALL valid outcomes (`hydrated`, `raised`, AND `unchanged`) while `{ -2, "stale_snapshot" }` leaves it intact:**
        - **`stale_snapshot (-2)`:** Call real `LUA_RAISE_QUOTA_FLOOR(..., dbSent, snapshotMaxId < rwm, 172800, "res-b")` → assert returns `{ -2, "stale_snapshot" }` AND `HEXISTS inflightKey "res-b" === 1` (intact).
        - **`hydrated` (`baseKey` absent, `snapshotMaxId >= rwm`):** Call real `LUA_RAISE_QUOTA_FLOOR(..., dbSent, snapshotMaxId, 172800, "res-h")` → assert returns `{ 1, "hydrated" }`, `baseKey === dbSent`, `hwm === snapshotMaxId`, `epoch` incremented, AND `HEXISTS inflightKey "res-h" === 0` (removed atomically).
        - **`raised` (`curBase < dbSent`, `snapshotMaxId >= rwm`):** Call real `LUA_RAISE_QUOTA_FLOOR(..., dbSent, snapshotMaxId, 172800, "res-r")` → assert returns `{ 1, "raised" }`, `baseKey === dbSent`, `hwm === max(hwm, snapshotMaxId)`, `epoch` incremented, AND `HEXISTS inflightKey "res-r" === 0` (removed atomically).
        - **`unchanged` (`curBase >= dbSent`, `snapshotMaxId >= rwm`):** Call real `LUA_RAISE_QUOTA_FLOOR(..., dbSent, snapshotMaxId, 172800, "res-u")` → assert returns `{ 1, "unchanged" }`, `baseKey`/`hwm`/`epoch` unchanged, AND `HEXISTS inflightKey "res-u" === 0` (removed atomically — since `baseKey` already reflects the committed transaction — while other unrelated active `inflightKey` entries remain untouched!).
     4. **Repeated and concurrent reconciliation introduces neither undercounting nor double counting:** Concurrently run multiple Branch B follow-up resyncs (with `completedReservationId`), `send-quota-reconcile` Phase 1/Phase 2 ticks (without `completedReservationId`), concurrent commits, and concurrent `DELETE` refunds against real MySQL + real Redis → assert final `baseKey === dbSent`, `inflightKey` is empty once all in-flight operations complete, and neither undercounting nor double counting occurs at any step.
     5. **All existing Epoch Invariant scenarios remain covered (below):**
   - **MANDATORY REGRESSION — Exact `95 / 100 / reserve 10 / floor raise / MySQL rejection / release` Scenario (Real MySQL + Real Redis):**
     - Seed MySQL `send_usage_daily.sent = 95` (`dailyLimit = 100`) and stale Redis `baseKey = 0` (`inflightKey = {}`, `wmKey = { hwm: 0, rwm: 0, epoch: 0 }`).
     - Request R1 runs real `LUA_RESERVE_QUOTA(10)` → `inflightKey["res-1"]` created, `baseKey = 0`.
     - Reconciler runs real `LUA_RAISE_QUOTA_FLOOR(dbSent = 95, maxRefund = 0)` → `baseKey` becomes `95`, `epoch` becomes `1`, `inflightKey` retains `"res-1"`.
     - R1 runs real MySQL guarded `UPDATE send_usage_daily SET sent = sent + 10 WHERE ... AND sent + 10 <= 100` → affects `0` rows, MySQL rolls back (`dbSent` stays `95`).
     - R1 runs real `LUA_RELEASE_QUOTA(inflightKey, "res-1")` → **assert `baseKey === 95` (NEVER `85`!), `inflightKey` empty, effective usage === `95`**.
     - Run duplicate `LUA_RELEASE_QUOTA(inflightKey, "res-1")` → assert `baseKey` stays `95`.
     - Run subsequent R2 reserving `5` (`95 + 5 = 100`) → commits MySQL (`100`) + real `LUA_COMMIT_QUOTA` → assert `baseKey === 100`, `dbSent === 100`, and R3 (`+1`) is rejected `429`!
   - **Repeated & overlapping variants of the floor/reservation/release race:**
     - Multiple concurrent overlapping reservations (`R1: +10` fails MySQL, `R2: +3` commits MySQL `95 → 98`, `R3: +2` rolls back on simulated storage error) all overlapping a real `LUA_RAISE_QUOTA_FLOOR(95)` + duplicate release retries + concurrent `DELETE` refund (`-5`) → assert final `baseKey === dbSent === 93` and `inflightKey` empty!
     - Out-of-order `LUA_COMMIT_QUOTA` across 3 concurrent requests (`R1 +10`, `R2 +5`, `R3 +3`) where `R2` commits to Redis before `R1` while `R3` is still in flight (both when `R3` commits and when `R3` rolls back) → assert exact convergence `baseKey === dbSent`.
   - **Redis data loss / stale RDB / cold-start recovery:** Flush real Redis DB after committed sends + committed outage refund → next send triggers `FOR SHARE` hydration (`hwm = refundId`) → subsequent `send-quota-reconcile` Phase 1 sees `hwm >= refundId` and skips subtraction (zero double-refund); stale hydration racing against fast-path `LUA_APPLY_REFUND` rejected by `rwm`.
   - **Committed MySQL refund with failed Redis sync (overcount recovery):** Commit `DELETE` in MySQL while pointing refund step at a failing Redis stub (`quotaSyncStatus = "pending_reconciliation"`, `baseKey` still higher than `dbSent`), then run real `send-quota-reconcile` against real Redis → verify Phase 1 lowers `baseKey` to exact `dbSent` (proving overcount is NOT preserved by `MAX`), while preserving any concurrent `inflightKey` reservation!
   - **MySQL transaction rollback + Redis compensation:** Force real MySQL tx failure after real `LUA_RESERVE_QUOTA` → verify MySQL rolls back cleanly and `LUA_RELEASE_QUOTA` clears `inflightKey` without corrupting `baseKey`.
   - **Lock-ordering & deadlock stress test:** Concurrently execute parallel sends (`send_idempotency → send_messages → send_usage_daily`), `DELETE` cancellations (`send_messages → send_usage_daily → send_quota_refunds`), and `FOR SHARE` hydrations on the same `(tenantId, utcDay)` in real InnoDB → assert zero MySQL `ER_LOCK_DEADLOCK` (`1213`) errors and exact final invariant `baseKey === dbSent`!
   - **Tenant & UTC-day isolation:** Verify Tenant A operations never affect Tenant B, and Day 1 pending refunds reconciled on Day 2 never decrement Day 2's Redis counter.

3. **`tests/integration/send/send-constraints.integration.test.ts` (Real MySQL 8 — Schema & Worker Claim):**
   - Verify monthly `RANGE COLUMNS` partitions on `send_messages`, `active_email` `VIRTUAL` generated column + `UNIQUE (tenant_id, active_email)` (active duplicate rejected; removed row re-suppressed cleanly), `suppressions` BR-18 CHECKs (`complaint` cannot be removed; `removed_at`/`removed_reason` pair), `send_events_bounce_type_chk`, `send_usage_daily` non-negative CHECKs, `send_quota_refunds_units_chk` (`units > 0`), and real concurrent InnoDB worker `queued → sending` atomic claims.

---

## J. Remaining Approval Gates, Technical Limitations & Operational Assumptions

### J.0 Remaining Review & Approval Gates (Strict Governance Distinction — Do NOT Implement Until Explicitly Approved)

All policy decisions (`D1`–`D6`, `UQ-1`–`UQ-6`, `RQ-1`–`RQ-4`, `PQ-1` Option A, `IQ-1` Option 1A, `IQ-2` Option 2A, `Option 3-A` 30-day retention, and `PQ-2` Option A schema/API behavior) are now confirmed by the user. Zero unresolved policy questions remain on `send_idempotency` or retention.

However, the following four governance milestones MUST remain strictly distinguished — **no implementation is authorized yet**:
1. **Plan correction completed (`Rev.6` — DONE):** All confirmed Rev.6 decisions and the `PQ-2` Branch B plan correction (`LUA_COMMIT_QUOTA` deferred `HDEL` + `LUA_RAISE_QUOTA_FLOOR(..., completedReservationId?)`) are reflected consistently in this document.
2. **Technical review completed (`PENDING`):** User technical review of the updated Rev.6 `PQ-2` two-component Redis protocol (including the Branch B correction) and Section I.2 real integration-test plan.
3. **Explicit user approval of `PQ-2` Redis protocol (`PENDING`):** Separate explicit user approval of the Rev.6 `PQ-2` Redis protocol. Requesting the Branch B plan correction does **NOT** constitute final user approval of `PQ-2`.
4. **Separate explicit Stage 1 approval (`PENDING`):** Explicit user approval of the complete Stage 1 Implementation Plan (and confirmation of the feature branch name) before creating a branch or entering Stage 2 implementation.

### J.1 Documented Reliability Limitation — No Durable `delivery_attempts` Counter (`RQ-3` Rejected)
Per the user's explicit rejection of `RQ-3`, `send_messages` has **no** `delivery_attempts` column or substitute DB counter. Practical impact and boundaries:
1. **Normal operations (Redis AOF active):** BullMQ tracks `job.attemptsMade` in Redis with `attempts: 5` and exponential backoff; `processSendDeliveryJob` transitions `sending → failed` on attempt 5 (`job.attemptsMade + 1 >= 5`), and `send-delivery-reconcile` reconciles BullMQ `failed` jobs to DB `failed`.
2. **Redis flush / data loss mid-retry:** If Redis loses BullMQ job metadata after e.g. 3 failed attempts, `send-delivery-reconcile` cannot determine prior attempts from MySQL and re-enqueues the message with a fresh `attempts: 5` budget (total delivery attempts can exceed 5).
3. **Repeated worker `SIGKILL`/OOM crash loop mid-claim:** If a poison-pill payload crashes the worker process every time after claiming `sending` AND BullMQ loses the job (or `maxStalledCount` does not fail it), `send-delivery-reconcile` Pass 2 resets `sending → queued` once `claimed_until` expires and re-enqueues without a DB attempt ceiling.
4. **Mitigations without DB schema changes:** Redis AOF persistence, BullMQ `maxStalledCount` (default `1` moves repeatedly stalled jobs to `failed`, which reconciler Pass 2 maps to DB `failed`), structured alerting on stale-claim recoveries (`send_stale_claim_recovered`), and the 31-day partition-pruned reconciler scan window. **We explicitly do NOT claim a durable 5-attempt guarantee across Redis data loss.**

### J.2 Operational Assumptions & Stage 2 Validation Items (Not Unverified Claims)
1. **Redis eviction policy assumption (`PQ-2`):** The two-component quota protocol (`baseKey`, `inflightKey`, `wmKey { hwm, rwm, epoch }`, `relKey`) assumes Redis runs `maxmemory-policy noeviction` (already required by BullMQ) with matching 48h TTLs so metadata keys are not independently evicted while `baseKey` survives.
2. **Brief fail-safe conservative over-estimation (~2 ms) & 6-minute `SIGKILL`/failed-resync lease (`PQ-2`):** If `LUA_RAISE_QUOTA_FLOOR` runs in the ~2 ms window between MySQL commit and `LUA_COMMIT_QUOTA`, `effective = base + inflight` briefly double-counts that request until `LUA_COMMIT_QUOTA` deletes its `inflightKey` entry (fail-safe; never causes false undercount). Similarly, if an API process is `SIGKILL`ed after reserving in Redis and before committing/releasing — OR if a Branch B follow-up `LUA_RAISE_QUOTA_FLOOR` fails / exhausts retries on `stale_snapshot` — its `inflightKey` entry stays intact and expires automatically after at most 6 minutes (`360s`, fail-safe; zero undercount gap).
3. **Redis `TIME` inside Lua (`PQ-2`):** Requires `redis.replicate_commands()` on Redis 5/6 (native on Redis 7+); validated against an actual Redis server in `quota-reconciliation.integration.test.ts` (Section I.2).
4. **Strict MySQL `NOW(3)` uniformity on `send_idempotency` (`PQ-1`):** All `send_idempotency` mutations/reads must use raw SQL `NOW(3)` (never Prisma `@updatedAt`), validated against real MySQL in `idempotency.integration.test.ts` (Section I.2).
5. **Post-24h idempotency expiration semantics (`IQ-2` Option 2A + `Option 3-A`):** Deduplication is strictly bounded to 24 hours (`expires_at > NOW(3)`); retries after 24 hours reclaim expired `accepted` rows inline as new sends with independent quota and possible duplicate delivery if the original message is still queued/scheduled (Section C.6.2). No `send_idempotency` background purge job is added in this task (`Option 3-A`).
6. **ObjectStorage orphan-cleanup operational tuning (`D1-A` + `PQ-1`):** Daily `02:30 UTC` schedule and 15-minute grace window for `send-payload-orphan-cleanup` (plus 35-day S3 lifecycle rule) are engineering defaults requiring Stage 2 validation.
7. **Production MTA release gate (`[REAL-MS]`, `UQ-3`):** True duplicate-free submission under `outcome_unknown` cannot be claimed in production until the real MTA adapter implements `messageId` deduplication and/or `getSubmissionStatus(messageId)`.

---

## K. Questions & Answers / Decision History

> **Authority Legend:** Every row clearly distinguishes **User-Approved Decisions**, **Plan Corrections Completed (Pending Review & Separate User Approval)**, and **Stage 2 Validation Details**.

| ID | Question / Problem | Outcome & Approval Status | Resulting Design & Rejected Alternatives | Impact (Schema, API, Concurrency, Recovery, Testing) & Remaining Limitations |
|---|---|---|---|---|
| **D1-A** | Where does message content wait while BullMQ job carries `{ messageId }` only? | **User-Approved:** Encrypted `ObjectStorage` (`send-payloads/<tenantId>/<messageId>.enc`). | `email-payload.store.ts` + `ObjectStorage.list()` + fixed `get()` error classification + daily orphan cleaner + 35d S3 lifecycle cap. *(Rejected: DB payload column/table, storing content in Redis.)* | No payload table; daily orphan cleanup cadence/grace validated in Stage 2. |
| **D2-A → D2-C** | Batch contract & failure semantics (`POST /v1/emails/batch`)? | **User-Approved (Changed `D2-A → D2-C`):** Partial Acceptance replacing all-or-nothing. | Envelope-only Zod middleware + independent per-item validation; valid items accepted/persisted/enqueued, invalid items rejected with 0 quota/persistence; `202`/`207 Multi-Status`. *(Rejected: D2-A all-or-nothing.)* | Finalized by `RQ-1(a)` & `RQ-1(b)`; aligned with BRD `FR-API-03` & §31. |
| **D3** | Request naming, bounds, and max scheduling horizon? | **User-Approved:** Strict camelCase; `now < scheduledAt <= now + 30d`; attachments max 10 / 7 MiB decoded / Base64 / safe filename; tags max 20. | Zod schemas + deterministic service clock checks; `10 MiB` Express cap handled via `UQ-5a`. | Verified against `schema-localization.test.ts`. |
| **D4-A** | Scope & account status on `GET` / `DELETE /v1/emails/:id`? | **User-Approved:** `GET` = `full` scope + `read-only` status; `DELETE` = `full` scope + `full` status; `POST` = `send_only\|full` + `full` status; remove `flexibleSendAuth`. | `email.routes.ts` strictly API-key-only; `restricted` allowed on `GET` per BRD §25. | User JWT rejected `401` on all `/v1/emails*`. |
| **D5.1-A → UQ-6(a)** | Quota counting unit? | **User-Approved (`UQ-6a` supersedes `D5.1-A`):** Unique recipients across `to ∪ cc ∪ bcc` per accepted message; batch sums across accepted items; rejected items = `0`. | Consistent unique-recipient accounting in single, batch, `send_usage_daily`, and cancel refunds. *(Superseded: D5.1-A per-message counting.)* | Resolves BRD §11.2 `"رسالة"` phrasing. |
| **D5.2** | Dedicated error codes? | **User-Approved:** `RECIPIENT_SUPPRESSED` (422), `SEND_DOMAIN_NOT_VERIFIED` (403), `EMAIL_NOT_CANCELLABLE` (409), plus `PAYLOAD_TOO_LARGE` (413). | Added to `error-codes.ts`, `messages.en.ts`, `messages.ar.ts`. | Verified no collisions; EN/AR localized. |
| **D5.3-A + UQ-6(b)** | `isSendable()` hardening? | **User-Approved:** Require `status IN ('verified','degraded')`, `verifiedAt IS NOT NULL`, `SPF='ok'`, `DKIM='ok'`, `purpose IN ('send','both')` in both API and worker. | Hardens `domains.public.ts:isSendable()` against post-takeover stale DNS rows; deletes fail-open `isVerifiedDomain()`. | Verified against BR-19, `dns-check.service.ts:452-471`, `mail.jobs.ts:504-508`. |
| **D6-A** | `suppressions` BR-18 CHECK constraints? | **User-Approved:** Include both CHECKs now alongside `active_email` VIRTUAL generated column & `UNIQUE (tenant_id, active_email)`. | Added to migration SQL & `prisma/README.md`. | Verified against Schema Lessons & BR-18. |
| **UQ-1 (A)** | Post-commit `queue.add` failure contract? | **User-Approved:** DB commit = acceptance point; retain message & quota, return `202`/`207`, log/alert, recover via `send-delivery-reconcile`. | Resolves Req 6 / `ST-011` conflict; single & partial-batch post-commit consistency. *(Rejected: post-commit DB rollback / quota release.)* | Reconciler runs 1-min cron + 60s worker interval (`system_locks`). |
| **UQ-2 (A)** | Worker atomic claim & public `sending` status? | **User-Approved:** DB claim (`sending`, `claim_token`, `claimed_until` on `send_messages`) + expose `sending` publicly in `GET /v1/emails/:id`. | Eliminates worker race & cancel-vs-send race; distinct from `PQ-1` idempotency ownership. Section F.3 explicitly documents non-monotonic `sending → queued` transitions for Frontend/SDK consumers. *(Rejected: Redis-only lock; mapping `sending` back to `queued`.)* | Updates Schema Lessons & public status contract. |
| **UQ-3 (A)** | Uncertain `MailServer` outcome (`outcome_unknown`)? | **User-Approved:** At-least-once retry targeting 5 attempts with same `messageId` + `getSubmissionStatus` probe; `[REAL-MS]` production release gate. | Adds `submit`, `getSubmissionStatus`, `MailServerSubmissionError` to `MailServer` & `FakeMailServer`. | Does NOT claim exactly-once without production MTA support. |
| **UQ-4(a)** | Cancellation quota refund? | **User-Approved:** Refund quota on cancelling a future scheduled message (finalized by `RQ-2`, §5.2 & `PQ-2`). | Single-winner DB cancel + same-UTC-day + 60s cutoff + durable idempotent refund (no daily cap). | Finalized under `RQ-2` & `PQ-2`. |
| **UQ-4(b)** | Redis quota failure + `send_usage_daily`? | **User-Approved:** Fail closed `503` in production (no memory `Map`); include `send_usage_daily` in this task. | Migration adds `send_usage_daily`; transactional increment/decrement + cold-start hydration + 5m drift sync. | Aligned with Schema Lessons `send_usage_daily`. |
| **UQ-5(a)/(b)** | Express `10 MiB` cap & binary encryption? | **User-Approved:** Keep `10 MiB` cap + fix `413 PAYLOAD_TOO_LARGE` in `error-handler.ts`; add binary `encryptBuffer()`/`decryptBuffer()` (AES-256-GCM, 12B IV, `ENCRYPTION_KEY`). | Eliminates 500 on oversized requests and 2x Hex storage bloat. | Additive core improvements. |
| **UQ-6(c)** | 60-second `tenantStatus` Redis cache? | **User-Approved:** Keep existing 60s cache in `api-key-auth.ts`; document delay; worker revalidates fresh DB status. | Preserves `< 300 ms` API latency; worker stays authoritative before MTA submit. | Documented operational trade-off. |
| **RQ-1(a)** | Mid-batch quota exhaustion behavior? | **User-Approved: Option A.** Atomic in-order incremental reservation (`LUA_RESERVE_BATCH_QUOTA`); accept while quota remains, reject remaining with `429 DAILY_LIMIT_EXCEEDED`, return `207 Multi-Status` + `Retry-After`. | Preserves already-accepted items when later items exhaust quota. *(Rejected: Option B whole-batch `429`.)* | Concurrency-safe prefix reservation; aligned with `D2-C` & `UQ-6a`. |
| **RQ-1(b)** | Zero-accepted batch HTTP status? | **User-Approved: Option A.** Return `207 Multi-Status` with identical `{ summary: { total, accepted: 0, rejected: total }, results }` contract (+ `Retry-After` if `429`); no `accepted` `send_idempotency` record. | Uniform contract across all-accepted (`202`), partial (`207`), and none-accepted (`207`) batches. *(Rejected: Option B `422`/`429` divergent contract.)* | Zero quota consumed and zero DB rows written on 0-accepted batches. |
| **RQ-2** | Cancellation refund policy (same UTC day, 60s cutoff, daily refund cap)? | **User-Approved:** Same UTC Day = **Approved**; 60-second cutoff = **Approved**; Daily Refund Cap (`Math.min(dailyLimit, 100)`) = **REJECTED**. | Removed daily refund cap & Redis cap key completely; refund gated solely by atomic cancel + same UTC day + `scheduledAt - dbNow >= 60_000` (MySQL `NOW(3)` clock). *(Rejected: daily refund cap or any arbitrary threshold.)* | Response exposes `{ id, status, quotaRefunded, refundedUnits, quotaSyncStatus }`. |
| **RQ-3** | Add durable `delivery_attempts` column on `send_messages`? | **User-Decision: REJECTED.** Do not add `delivery_attempts`, its CHECK, or any substitute persistent attempt counter. | 5-attempt target enforced strictly via BullMQ (`attempts: 5`, `job.attemptsMade`). *(Rejected: persisting attempt count in MySQL.)* | **Known limitation (Section J.1):** 5-attempt cap is NOT durably guaranteed across Redis data loss or repeated crash-plus-job-loss cycles. |
| **RQ-4(1)** | Reuse existing `send_usage_daily.sent` without extra columns? | **User-Approved.** | `send_usage_daily` matches Schema Lessons identically (zero extra columns); `sent` documented as accepted-recipient quota counter. *(Rejected: extra `reserved` column.)* | 100% Schema Lessons compliant. |
| **RQ-4(2)** | Add 5-minute `send-quota-reconcile` job? | **User-Approved.** | Scheduled every 5 minutes on `maintenance` (`system_locks` `NOWAIT`), reconciling both overcount (outage refunds) & undercount (`MAX`) via `PQ-2`. | Complements cold-start hydration. |
| **PQ-1 (Hardening 5.1)** | Crashed `pending` `send_idempotency` rows could wedge keys for 24h; how should zero-schema-change ownership & recovery work? | **User-Approved: Option A** (now paired with confirmed `IQ-1` 1A, `IQ-2` 2A & `Option 3-A`). | **Approved design:** Reuse existing `message_id` (unique ownership token) and `updated_at` (20s heartbeat via MySQL `NOW(3)`); atomic conditional `UPDATE` with exact two reclaim paths (stale `pending > 60s` + expired `accepted > 24h`); abort on heartbeat loss/sustained DB error; fenced finalization & cleanup; disjoint ObjectStorage keys. **Alternative not selected:** Option B (`claim_token` & `lease_until` columns). | **Schema:** 0 changes (verified no FK/UNIQUE on `message_id`). **Testing:** Unit suite + 10-scenario real MySQL integration suite (`idempotency.integration.test.ts`). |
| **`IQ-1`** | Should `send_idempotency` rows with `status = 'failed'` be reclaimable? | **User-Approved: Option 1A.** | **Never** reclaim `status = 'failed'` records; reusing a key associated with a legacy `failed` row strictly returns `422 IDEMPOTENCY_KEY_REUSED`. Zero `OR status = 'failed'` condition. Rationale: legacy failed attempts have ambiguous prior side effects. *(Rejected: Option 1B reclaiming `failed` rows.)* | Preserves `PQ-1` Option A zero-schema-change design; covered in Section I.2 test #8. |
| **`IQ-2`** | Should expired `accepted` (`status = 'accepted' AND expires_at <= NOW(3)`) rows be reclaimable after 24h? | **User-Approved: Option 2A.** | Allow inline atomic conditional `UPDATE` reclaim after 24h (Path 2 alongside Path 1 stale `pending > 60s`), generating fresh UUID token in `message_id`, updating `request_hash`, preserving 20s `NOW(3)` heartbeat, token-fenced lifecycle, and zero schema change. *(Rejected: Option 2B permanent refusal; Option 2C background purge.)* | All 8 post-24h risk cases documented explicitly in Section C.6.2 (not duplicate-safe / not exactly-once); covered in Section I.2 tests #2–#7. |
| **30-Day Retention (`Option 3-A`)** | Does the 30-day retention/scheduling window apply to `send_idempotency` or require a `send_idempotency` purge job? | **User-Approved: Option 3-A.** | The 30-day period refers strictly to `send_messages` (BRD §28 and `D3`). **No** 30-day retention policy or background purge job is added for `send_idempotency`; expired `accepted` rows remain eligible for inline atomic reclaim after 24h under `IQ-2` Option 2A. *(Rejected: Option 3-B `send_idempotency` retention/purge job.)* | Keeps 30-day message lifecycle cleanly separate from 24-hour idempotency expiration. |
| **PQ-2 (Hardening 5.2)** | `DELETE /v1/emails/:id` must succeed in MySQL during Redis outage, and Redis reconciliation must safely fix outage refunds AND undercounts without corrupting active reservations, releases, or Branch B resyncs. | **Schema & Behavior: User-Approved (Option A). Rev.6 Redis Protocol (incl. Branch B Fix): Plan Correction Completed — Pending Technical Review & Separate Explicit User Approval (NOT Finally Approved).** | **Approved schema/API:** Non-partitioned `send_quota_refunds` ledger (`id BIGINT AUTO_INCREMENT PK`, `message_id UNIQUE`, `tenant_id FK CASCADE`, `quota_day DATE`, `units INT UNSIGNED CHECK > 0`, `created_at`, `reconciled_at NULL`), 0 extra columns on `send_usage_daily`/`send_messages`, `DELETE` returns `200 OK` with `quotaSyncStatus`. **Rev.5/Rev.6 Redis protocol (Plan Correction Completed — Pending User Approval):** Separates committed `baseKey` from active `inflightKey` (6-min lease), adds `epoch` to `wmKey { hwm, rwm, epoch }`, makes `LUA_RELEASE_QUOTA` strictly `HDEL inflightKey` (fixing `95/100/reserve 10/floor raise/reject/release → 85`), and **(Rev.6 Branch B fix)** keeps `inflightKey[reservationId]` intact on `{ -2, "resync_floor" }` and passes optional `completedReservationId` to `LUA_RAISE_QUOTA_FLOOR` for atomic `HDEL` across `hydrated`/`raised`/`unchanged` (keeping it intact only on error or `{ -2, "stale_snapshot" }`). *(Rejected: Rev.4 single-counter floor overwrite, Rev.5 premature Branch B `HDEL`, extra columns on `send_usage_daily`/`send_messages`, head-of-line-blocking `outbox_events`.)* | **Proof & Testing:** 9-scenario concurrency proof in Section C.4.2; real MySQL & Redis integration suite (`quota-reconciliation.integration.test.ts`) covering all 5 Branch B scenarios + `95/100/reserve 10/floor raise/reject/release` + Epoch Invariant. **Residual assumptions (Section J.2):** `noeviction`, ~2ms fail-safe overlap, 6m lease, Redis `TIME` in Lua. |
| **Real Integration Tests** | In-memory unit mocks cannot prove real InnoDB locking, `FOR SHARE`, `NOW(3)`, or Redis Lua atomicity. | **Required by Plan Review (Rev.5 / Updated Rev.6 — Pending Stage 1 Approval).** | Dedicated `jest.integration.config.ts` (`npm run test:integration:real`, zero new npm packages, local MySQL 8 via `prisma migrate deploy`, local Redis DB `/15`) covering all 10 `IQ-1`/`IQ-2`/`PQ-1` idempotency tests, all `PQ-2` Branch B + Epoch Invariant tests, and SQL constraint tests. | Section I.2; Stage 2 implementation gated on technical review + separate explicit user approvals. |

---

## L. Implementation Sequence (Executes ONLY After Technical Review & Explicit User Approval of Rev.6 `PQ-2` Protocol, Separate Explicit Stage 1 Approval & Feature Branch Creation)

| Stage | Files | Dependencies | Expected Changes | Tests | Completion Criteria |
|---|---|---|---|---|---|
| **S1: Schema, Migration & Tenant Scope** | `prisma/schema/send.prisma`, `prisma/schema/identity.prisma`, `prisma/migrations/<ts>_send_messages_events_suppressions_usage/migration.sql`, `prisma/README.md`, `src/core/db/tenant-scope.ts` | `UQ-2`, `UQ-4(b)`, `RQ-3`, `RQ-4(1)`, `PQ-1` (A), `PQ-2` (A) | Add `SendMessage` (`sending`, `claim_token`, `claimed_until`; **no `delivery_attempts`**, **no refund columns**), `SendEvent`, `Suppression`, `SendUsageDaily` (exact Schema Lessons columns), and non-partitioned `SendQuotaRefund` (`PQ-2` A); leave `SendIdempotency` unchanged (`PQ-1` A); monthly `RANGE COLUMNS` SQL, `active_email` VIRTUAL + UNIQUE, all CHECKs (`send_quota_refunds_units_chk`), `(status, created_at)` index, `"SendEvent"` in `PLATFORM_GLOBAL_MODELS`, update `prisma/README.md`. | `npx prisma validate` (+ S8 real MySQL constraint suite) | Schema validates with 0 errors; no `prisma generate`/`migrate` executed by agent. |
| **S2: Core Errors, Logging, Encryption & ObjectStorage** | `src/core/errors/error-codes.ts`, `messages.en.ts`, `messages.ar.ts`, `src/core/http/error-handler.ts`, `src/core/logger/logger.ts`, `src/core/security/encryption.ts`, `src/integrations/object-storage/object-storage.interface.ts`, `local.storage.ts`, `s3.storage.ts` | `D5.2`, `UQ-5(a)/(b)` | Add `RECIPIENT_SUPPRESSED`, `SEND_DOMAIN_NOT_VERIFIED`, `EMAIL_NOT_CANCELLABLE`, `PAYLOAD_TOO_LARGE`; fix `errorHandler` for `413` & `429 Retry-After`; add body/attachment redaction; add `encryptBuffer`/`decryptBuffer`; fix `get()` 404 vs transient errors, memoize `S3Client`, add `list()` to `ObjectStorage`. | `error-handler.test.ts`, `encryption.test.ts`, `local.storage.test.ts`, `logger.redaction.test.ts` | All core/storage tests pass; transient storage errors never masked as 404. |
| **S3: MailServer `submit` & `getSubmissionStatus`** | `src/integrations/mail-server/mail-server.interface.ts`, `fake.mail-server.ts`, `index.ts` | `UQ-3` | Add `SubmitMessageInput`, `SubmitMessageResult`, `MailServerSubmissionError`, `submit()`, `getSubmissionStatus()` with `[REAL-MS]` normative contract; implement deduplicating `FakeMailServer` + failure injection + metadata-only call log. | `fake.mail-server.test.ts` | Deduplication, error classification, status lookup, and `reset()` verified. |
| **S4: Domains Boundary & Hardened Quota Engine** | `src/modules/domains/domains/domains.public.ts`, `src/modules/send/tiers/tier.repository.ts`, `tier.service.ts` | `UQ-4(a)/(b)`, `UQ-6(a)/(b)`, `RQ-1`, `RQ-2`, `RQ-4`, `PQ-2` (A + Rev.6 Branch B fix — once approved) | Add fail-closed `findDomainByNameForTenant`; harden `isSendable()` (`status IN ('verified','degraded')` + `verifiedAt != null`); delete `isVerifiedDomain()`; add batch `findVerifiedRecipients()`; implement two-component Redis quota (`baseKey` + `inflightKey` 6m lease + `wmKey { hwm, rwm, epoch }`) with all 7 Lua scripts (`LUA_HYDRATE_QUOTA`, `LUA_RESERVE_QUOTA`, `LUA_RESERVE_BATCH_QUOTA`, `LUA_RELEASE_QUOTA` `HDEL`-only, `LUA_COMMIT_QUOTA` with deferred Branch B `HDEL`, `LUA_APPLY_REFUND`, `LUA_RAISE_QUOTA_FLOOR` with optional `completedReservationId`), `readQuotaSnapshot` (`FOR SHARE`), production fail-closed `503`, and `retryAfterSeconds` (**no** daily refund-cap helper). | `tier.service.test.ts` (+ S8 real Redis/MySQL suite) | Unit tests pass incl. Branch B `resync_floor`/`completedReservationId`, `95/100/reserve 10/floor raise/reject/release`, `{ hwm, rwm, epoch }`, prod fail-closed `503`, incremental batch Lua, and midnight rollover. |
| **S5: Payload Store & Email Repository** | `src/modules/send/emails/email-payload.store.ts`, `src/modules/send/emails/email.repository.ts` | S1, S2, `PQ-1` (A), `IQ-1` (1A), `IQ-2` (2A), `Option 3-A`, `PQ-2` (A) | Implement binary-encrypted `EmailPayloadStore` (`send-payloads/<tenantId>/<messageId>.enc`) and `PrismaEmailRepository` (raw-SQL MySQL `NOW(3)` `send_idempotency` acquire / exact 2-path atomic reclaim [stale `pending > 60s` OR expired `accepted > 24h`; `failed` never reclaimed] / 20s heartbeat / fenced commit / fenced cleanup reusing `message_id` & `updated_at`; single/batch tx insert + guarded `send_usage_daily.sent` increment + post-commit `(sent, maxRefundId)` read; tenant-scoped get + ordered events; atomic cancel + `RQ-2` eligible `send_usage_daily.sent` decrement + `send_quota_refunds` insert; DB atomic worker claim/release/finalization; batch active suppression query; partition-pruned reconciler & `FOR SHARE` quota-snapshot queries) using explicit TS interfaces (compiles pre-`prisma generate`). | Exercised in S6, S7 & S8 real MySQL suite | `npm run typecheck` and `npm run check:circular` pass cleanly. |
| **S6: Email Schemas, Service, Controller & Routes** | `src/modules/send/emails/email.schemas.ts`, `email.service.ts`, `email.controller.ts`, `email.routes.ts` | S2, S4, S5, `D2-C`, `D3`, `D4-A`, `UQ-1`, `RQ-1`, `RQ-2`, `PQ-1` (A), `IQ-1` (1A), `IQ-2` (2A), `Option 3-A`, `PQ-2` (A) | Update `sendEmailSchema` (D3), envelope-only `sendBatchEmailSchema` (1–100), `emailIdParamSchema`; refactor `email.service.ts` (remove memory fallback, `PQ-1` Option A + `IQ-1` 1A [`failed` → `422`] + `IQ-2` 2A [2-path reclaim], 20s heartbeat + abort + fenced commit/cleanup + disjoint ObjectStorage cleanup, exact check order, `ctx.actor.domainId`, trial/sandbox `to ∪ cc ∪ bcc`, suppressions, unique-recipient quota + `LUA_COMMIT_QUOTA` + Branch B `LUA_RAISE_QUOTA_FLOOR(..., completedReservationId)` post-commit + `HDEL` release pre-commit, single + partial-acceptance `sendBatch` returning `202`/`207`, post-commit recovery alert, `getEmail` exposing `sending`, `cancelEmail` with MySQL-authoritative `RQ-2` refund + `PQ-2` ledger + Redis outage resilience returning `quotaSyncStatus`); add controllers; remove `flexibleSendAuth` and wire all 4 API-key routes. | `email.service.test.ts`, `email.routes.test.ts`, `schema-localization.test.ts` | All single, partial-batch (`202`/`207`), `PQ-1`/`IQ-1`/`IQ-2` idempotency, `PQ-2` cancel/outage, scope, status, and tenant-isolation unit tests pass. |
| **S7: Worker Jobs, Reconcilers, Orphan Cleaner & Wiring** | `src/modules/send/send.jobs.ts`, `src/modules/send/index.ts`, `src/core/queue/schedules.ts`, `src/apps/worker.ts` | S3, S5, S6, `UQ-1`, `UQ-2`, `UQ-3`, `RQ-3`, `RQ-4(2)`, `Option 3-A`, `PQ-2` (A) | Implement `processSendDeliveryJob` (DB claim, fresh DB re-checks, `FakeMailServer.submit`, `outcome_unknown` probe, BullMQ 5-attempt backoff), `reconcileSendDelivery`, two-phase `reconcileSendQuota` (Phase 1 `send_quota_refunds` via `LUA_APPLY_REFUND` + Phase 2 `FOR SHARE` `LUA_RAISE_QUOTA_FLOOR` without `completedReservationId` + Phase 3 7-day pruning), `cleanupOrphanSendPayloads` (**no `send_idempotency` purge job** per `Option 3-A`); register maintenance crons & worker startup/interval fallback; wire `QUEUE_NAMES.SEND_DELIVERY` in `worker.ts`. | `send.jobs.test.ts` | Full E2E path, worker races, stale claims, uncertain outcomes, partial batch recovery, `PQ-2` reconciliation, cancelled-job skip, and orphan cleanup unit tests pass. |
| **S8: Real MySQL/Redis Integration Harness, Verification & Documentation** | `jest.integration.config.ts`, `package.json` (`test:integration:real`), `tests/setup/send-integration-helpers.ts`, `tests/integration/send/idempotency.integration.test.ts`, `quota-reconciliation.integration.test.ts`, `send-constraints.integration.test.ts`, `AGENT/features/send-emails/IMPLEMENTATION_REPORT.md`, `AGENT/PR/send-emails.md`, `AGENT/api/testing/send-emails-api.md` (+ `send-tiers-api.md`, `api-inventory.md`), `AGENT/project-context/*` | S1–S7 | Add real-integration Jest config (no Prisma/ioredis/BullMQ mocks, localhost guards for `DATABASE_URL_TEST` & `REDIS_URL_TEST`) and author all 3 real MySQL 8 + real Redis integration suites (Section I.2: all 10 `IQ-1`/`IQ-2`/`PQ-1` idempotency scenarios, all 5 Branch B scenarios + `95/100/reserve 10/floor raise/reject/release` + Epoch Invariant & deadlock stress test, and SQL constraints). Document Section F.3 non-monotonic `sending → queued` transitions in API docs. Run `npx prisma validate`, `npm run check:circular`, `npm run typecheck`, `npm run lint`, `npm run build`, `npm run test:unit`, and document operator execution of `npm run db:migrate` + `npm run db:generate` + `npm run test:integration:real` against local MySQL 8 & Redis (running it if local migrated test DB + Redis are available without violating forbidden DB commands). Author report, 10-section PR doc, API docs, and project-context updates; stop before Stage 3. | All unit suites + real MySQL 8 & Redis integration suites | 0 circular deps, clean lint/typecheck/build/unit tests, real integration suites authored & verified against real MySQL/Redis prerequisites, complete honest reporting. |

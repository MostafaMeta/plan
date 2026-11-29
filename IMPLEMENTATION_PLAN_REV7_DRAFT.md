# Implementation Plan — Send Outbound Email API & Delivery Worker (`send-emails`) — Proposed Revision 7 (DRAFT — Technical Review Corrections & Corrected PQ-2 Approval Sequence)

> **DRAFT STATUS NOTICE:** This file (`AGENT/features/send-emails/IMPLEMENTATION_PLAN_REV7_DRAFT.md`) is a **proposed Rev.7 Draft prepared for user review only**. It has **NOT** replaced `AGENT/features/send-emails/IMPLEMENTATION_PLAN.md` (Rev.6 remains untouched), has **NOT** been approved by the user, does **NOT** mark `PQ-2` or Stage 1 as approved, and does **NOT** authorize Stage 2 implementation, migrations, Prisma generation, commits, pushes, or test execution.

**Status:** Stage 1 — **Proposed Rev.7 Draft Under Review** (**Pending User Review & Approval of Proposed Rev.7 Draft → Separate Authorization to Save Final Rev.7 → Separate Explicit Stage 1 Design Approval [including `PQ-2` Design Approval] → Separate Stage 2 Implementation Authorization; NO implementation authorized yet**)
**Revision History:**
- **Rev.1 (2026-11-27):** Initial Stage 1 discovery, defect audit on `main` (`F1`–`F12`), and initial unresolved decisions (`D1`–`D6`).
- **Rev.2 (2026-11-28):** Incorporated user decisions `D1`–`D6`, expanded codebase audit (`F13`–`F18`), added deep technical analyses for five production-reliability concerns (queue recovery, worker races, MailServer uncertain outcomes, 12-scenario quota lifecycle, batch atomicity), and surfaced `UQ-1`–`UQ-6`.
- **Rev.3 (2026-11-29a):** Replaced `D2-A` (all-or-nothing batch) everywhere with `D2-C` (Batch Partial Acceptance); incorporated all confirmed decisions for `UQ-1` through `UQ-6`; surfaced `RQ-1`–`RQ-4`.
- **Rev.3 Finalized + Hardening (2026-11-29b):** Incorporated final user decisions on `RQ-1`–`RQ-4` (`RQ-1a` Option A, `RQ-1b` Option A, `RQ-2` same-UTC-day + 60-second cutoff with daily refund cap rejected, `RQ-3` `delivery_attempts` column rejected with honest durability-limitation documentation, `RQ-4(1)` reuse `send_usage_daily.sent` without extra columns, `RQ-4(2)` 5-minute `send-quota-reconcile`) and Section 5 hardening requirements (5.1 stale-`pending` idempotency recovery `> 60s`, 5.2 Redis-outage resilience during `DELETE`); surfaced `PQ-1` & `PQ-2`.
- **Rev.4 (2026-11-29c):** Incorporated user confirmation of `PQ-1` Option A (zero schema change on `send_idempotency`) and `PQ-2` Option A (`send_quota_refunds` ledger + Redis watermark).
- **Rev.5 (2026-11-29d):** Separated approved `PQ-1` Option A from unapproved `failed`/expired reclaim (`IQ-1` & `IQ-2`); replaced Rev.4's single-counter floor-overwrite design with the two-component Redis protocol (`baseKey` + `inflightKey` 6-minute lease + `wmKey { hwm, rwm, epoch }` + `LUA_COMMIT_QUOTA`) fixing the `95 / 100 / reserve 10 / floor raise / MySQL reject / release → 85` race; added mandatory real MySQL 8 + real Redis integration test suites (Section I.2).
- **Rev.6 (2026-11-29e):** Incorporated confirmed user decisions `IQ-1` (Option 1A — never reclaim `failed`), `IQ-2` (Option 2A — inline 2-path reclaim after 24h with 8 documented risk cases), and `Option 3-A` (30-day retention applies to `send_messages` only; no `send_idempotency` purge job); fixed `PQ-2` Branch B premature-`HDEL` via deferred atomic `HDEL` inside `LUA_RAISE_QUOTA_FLOOR(..., completedReservationId?)`; documented Section F.3 non-monotonic `"sending" → "queued"` transition; expanded Section I.2 real integration tests.
- **Proposed Rev.7 Draft (2026-11-30 — Comprehensive Technical Review Corrections):** Addresses all 17 review findings (`P1-01`–`P1-05`, `P2-01`–`P2-12`) and corrects the `PQ-2` approval sequence (separating Stage 1 Design Approval from Stage 2 Implementation and Pre-PR / Stage 4 Real Integration Validation) while preserving every single confirmed user decision unchanged:
  - **P1 Corrections:** Bounded Worker execution deadlines + real `AbortSignal` + `>= 90s` pre-submit lease gate without a second Worker heartbeat (`P1-01`); bounded upload deadlines (`60s` single / `120s` batch) + explicit storage size caps + 60-minute orphan cleaner grace independent of `send_idempotency` (`P1-02`); strict ownership-fenced (`affectedRows === 1`) payload deletion across every Worker/Reconciler/Delete path (`P1-03`); Redis Cluster hash-slot compatible `{tenantId:YYYY-MM-DD}` Hash Tag across ALL quota keys including `relKey` (`P1-04`); MySQL `8.0.16+` minimum version + `INFORMATION_SCHEMA` `ENFORCED='YES'` & negative-write CHECK verification (`P1-05`).
  - **P2 Corrections:** 24h `expires_at` anchored to successful acceptance inside finalization tx (`P2-01`); race-free idempotency heartbeat stop+await handoff before authoritative fenced finalization (`P2-02`); MTA deduplication retention vs prolonged recovery horizon analysis (`P2-03`); Redis-flush fallback for 5-minute `send-quota-reconcile` coordinated by `system_locks` (`P2-04`); optimized `(reconciled_at, id)` refund ledger index + `EXPLAIN` verification (`P2-05`); FK-safe localhost-guarded test DB cleanup (`P2-06`); serial `maxWorkers: 1` Redis test isolation (`P2-07`); unified BullMQ attempts vs `maxStalledCount` semantics + `removeOnFail` retention + Pass 1 `(created_at, id)` cursor pagination (`P2-08`); single deterministic canonical JSON fingerprint algorithm preserving batch order (`P2-09`); uniform `trim().toLowerCase()` recipient normalization across quota, trial, suppression, and refunds (`P2-10`); strict RFC 2045/5322 MIME `contentType` & header-injection validation (`P2-11`); read-only `send_idempotency` growth monitoring without any purge job (`P2-12`).
  - **`PQ-2` Approval Sequence Correction:** Eliminates the circular dependency by allowing Stage 1 Design Approval of `PQ-2` based on complete technical review of the protocol & Lua logic, implementing it in Stage 2, and validating `npm run test:integration:real` against real MySQL `8.0.16+` & Redis before PR readiness / Stage 4.

**Feature Folder:** `AGENT/features/send-emails/`
**Authoritative References:**
- BRD v1.8 (`AGENT/foundation/brd_extracted.txt`): `FR-API-01`–`FR-API-05`, `FR-API-14`, `FR-API-17`, `FR-DOM-01`–`07`, `BR-16`, `BR-17`, `BR-18`, `BR-19`, `UC-06`, `§6.1`, `§11.1`, `§11.2`, `§12.4`, `§17`, `§18`, `§25`, `§28`, `§31`.
- Schema Lessons (`AGENT/foundation/schema_lessons.txt`): `send_messages`, `send_events`, `suppressions`, `send_accounts`, `send_usage_daily`, `domains`, `domain_dns_records`.
- Backend Architecture (`AGENT/foundation/architecture.txt`), `prisma/README.md`, `AGENT/TASK_INSTRUCTIONS.md`, `AGENT/project-context/*`.

---

## A. Executive Summary

### A.1 What This Task Implements
Completes and hardens the MailReal Send transactional email API (`/v1/emails*`) and background delivery worker (`send-delivery`) while preserving existing Send infrastructure:
- **Database & Schema (`send.prisma` + additive migration, MySQL `8.0.16+` required for enforced `CHECK` constraints):** Adds `send_messages` (monthly `RANGE COLUMNS` partitions on `created_at`, composite PK `(id, created_at)`, no FKs, plus approved DB-authoritative worker claim fields `sending`, `claim_token`, `claimed_until` — **no** `delivery_attempts` column per `RQ-3`), `send_events` (`send_events_bounce_type_chk`, registered in `PLATFORM_GLOBAL_MODELS`), `suppressions` (`VIRTUAL` generated `active_email`, `UNIQUE (tenant_id, active_email)`, and both BR-18 CHECK constraints), `send_usage_daily` (exact Schema Lessons columns, zero extra columns per `RQ-4(1)`), and the approved non-partitioned **`send_quota_refunds`** ledger table (`PQ-2` Option A, indexed by `(reconciled_at, id)` and `(tenant_id, quota_day, id)` per `P2-05`). Existing **`send_idempotency`** keeps its exact schema with zero column additions (`PQ-1` Option A), **no** `send_idempotency` background purge job or 30-day retention policy is added (`Option 3-A`), and read-only daily table-growth telemetry is added (`P2-12`).
- **Public Send API (`/v1/emails*`):** Removes `flexibleSendAuth` (strictly API-key-only); implements `POST /v1/emails`, `POST /v1/emails/batch` (1–100 messages with **partial acceptance** and consistent `{ summary, results }` contract across all-accepted `202`, partial `207 Multi-Status`, and zero-accepted `207 Multi-Status`), `GET /v1/emails/:id` (`full` scope, `read-only` status, exposing live `sending` state — including documented non-monotonic `sending → queued` transitions on retries/stale-claim recovery — and chronological `send_events`), and `DELETE /v1/emails/:id` (`full` scope, `full` status, always succeeding in MySQL even during a Redis outage, refunding quota strictly under the two approved `RQ-2` rules — same UTC day + `>= 60s` before `scheduledAt` — with zero refund cap, returning `quotaSyncStatus`). Enforces strict MIME/header validation (`P2-11`), uniform `trim().toLowerCase()` recipient normalization (`P2-10`), and one canonical JSON fingerprint algorithm preserving batch order (`P2-09`).
- **In-Request Validation, Idempotency & Quotas (zero DNS/MTA/HTTP calls):** Exact check order (`assertCanSend` → fail-closed domain lookup + hardened `isSendable()` → `ctx.actor.domainId` lock → trial/sandbox verified check across normalized `to`/`cc`/`bcc` → active suppression check naming address → `reserveDailyQuota` last with `429` + `Retry-After`). Quota counts unique normalized recipients (`to ∪ cc ∪ bcc`) per accepted message (`UQ-6a`), fails closed (`503`) on Redis outage in production (`UQ-4b`), uses Redis Cluster hash-slot compatible `{<tenantId>:<YYYY-MM-DD>}` keys across ALL quota keys including `relKey` (`P1-04`), separates committed usage (`baseKey`) from active in-flight reservations (`inflightKey`) with Branch B deferred atomic `HDEL`, stays durably consistent with `send_usage_daily.sent` + `send_quota_refunds`, and governs `send_idempotency` with zero schema changes (`PQ-1` Option A), race-free 20s token-fenced heartbeat (`NOW(3)`, `P2-02`), 24h `expires_at` anchored to successful acceptance (`P2-01`), **strictly two** atomic reclaim paths (stale `pending > 60s` and expired `accepted > 24h` per `IQ-2` Option 2A), and strict non-reclaim refusal (`422 IDEMPOTENCY_KEY_REUSED`) for `status = 'failed'` (`IQ-1` Option 1A).
- **Payload Storage & Queuing:** Stores renderable payload (`html`, `text`, `replyTo`, `headers`, `attachments`) encrypted with binary AES-256-GCM (`encryptBuffer`/`decryptBuffer`) in existing `ObjectStorage` (`send-payloads/<tenantId>/<messageId>.enc`) with explicit single (`8 MiB`, `60s`) and batch (`16 MiB`, `120s`) storage upload caps/deadlines and real `AbortSignal` cancellation (`P1-02`), while BullMQ jobs carry `{ messageId }` only with `removeOnFail` retention covering the reconciler window (`P2-08`).
- **Worker & Recovery:** Fixes the blocking bug in `src/apps/worker.ts` (adds `QUEUE_NAMES.SEND_DELIVERY` dispatch), implements DB-authoritative atomic worker claiming (`queued → sending`, distinct from `PQ-1` idempotency ownership) governed by bounded per-operation deadlines (`30s` preflight, `30s` storage GET, `60s` submit, `>= 90s` pre-submit remaining-lease gate, real `AbortSignal`, no second Worker heartbeat — `P1-01`), requires `affectedRows === 1` on ownership-fenced DB finalization before EVERY payload deletion (`P1-03`), adds `MailServer.submit` + `getSubmissionStatus` and `FakeMailServer`, implements At-Least-Once retry targeting 5 BullMQ attempts (documenting `maxStalledCount` and MTA retention horizons honestly — `P2-03`, `P2-08`), adds cursor-paginated `send-delivery-reconcile`, 5-minute `send-quota-reconcile` with Redis-flush worker fallback (`P2-04`), and daily `send-payload-orphan-cleanup` with a 60-minute grace period independent of `send_idempotency` (`P1-02`).
- **Verification (6-Tier Test Strategy — Executed ONLY After Stage 1 Approval & Stage 2 Implementation):** Distinguishes unit tests, mocked integration tests, real Redis tests, real MySQL `8.0.16+` tests (with `ENFORCED='YES'` & `EXPLAIN` verification), real Redis + MySQL concurrency tests (`maxWorkers: 1`, FK-safe localhost-guarded cleanup), and E2E recovery tests. Real integration execution (`npm run test:integration:real`) is an **implementation/PR-readiness verification gate**, NOT a prerequisite for Stage 1 design approval.

### A.2 Summary of Proposed Rev.7 Technical Corrections (From Rev.6 Technical Review)
1. **Worker Claim-Lease Safety (`P1-01`):** Replaced informal worker timeout wording with a bounded execution model anchored at TX-1 (`300s` lease, monotonic timer started before TX-1, `30s` max preflight, `30s` max `ObjectStorage.get`, `60s` max `MailServer.submit`, mandatory `remainingLeaseMs >= 90_000` gate before `submit()`, real `AbortSignal` wired into AWS SDK v3 / `fs/promises` / `MailServer` — NOT `Promise.race` alone — and NO new Worker heartbeat).
2. **Upload-Safe Orphan Cleaner (`P1-02`):** Decoupled orphan protection completely from `send_idempotency` (protecting requests with AND without `Idempotency-Key`), enforced `60s` single / `120s` batch upload deadlines with real `AbortSignal`, explicitly distinguished HTTP `10 MiB` cap from `8 MiB` single / `16 MiB` batch storage limits and multipart cleanup, and increased the orphan cleaner grace period from 15 minutes to **60 minutes** with honest timing/clock analysis.
3. **Strict Ownership-Fenced Payload Deletion (`P1-03`):** Made every payload deletion across Worker (sent, suppressed, permanent fail, final-attempt fail), Reconciler Pass 1/Pass 2, and `DELETE` strictly conditional on `affectedRows === 1` from the ownership/status-fenced DB transition.
4. **Redis Cluster Hash-Slot Compatibility (`P1-04`):** Unified ALL 4 quota keys — `base`, `inflight`, `wm`, **and `rel:cancel:<messageId>`** — under the single `{<tenantId>:<YYYY-MM-DD>}` Hash Tag, audited every multi-key Lua invocation and `(tenantId, quota_day)` source, and documented Standalone + Cluster compatibility.
5. **MySQL `8.0.16+` & Verified CHECK Enforcement (`P1-05`):** Raised minimum MySQL version from `8.0+` to **`8.0.16+`** and required `INFORMATION_SCHEMA` `ENFORCED='YES'` + negative-write rejection tests.
6. **Idempotency & Fingerprint Hardening (`P2-01`, `P2-02`, `P2-09`, `P2-12`):** Anchored 24h `expires_at` to successful acceptance inside finalization tx (`P2-01`); eliminated heartbeat-vs-finalization race via stop+await handoff before authoritative fenced `UPDATE` (`P2-02`); specified one deterministic canonical JSON fingerprint preserving batch order (`P2-09`); added read-only `send_idempotency` growth monitoring without any purge job (`P2-12`).
7. **Reliability, Indexing, Normalization, MIME & Testing Hardening (`P2-03`–`P2-08`, `P2-10`, `P2-11`):** Documented MTA retention vs recovery horizon (`P2-03`); added `system_locks`-coordinated worker fallback for 5-min `send-quota-reconcile` (`P2-04`); replaced `(reconciled_at, quota_day, id)` with `(reconciled_at, id)` + `EXPLAIN` verification (`P2-05`); specified FK-ordered localhost-guarded DB cleanup (`P2-06`) and serial `maxWorkers: 1` Redis isolation (`P2-07`); unified BullMQ attempts vs `maxStalledCount` + `removeOnFail` retention + Pass 1 `(created_at, id)` cursor pagination (`P2-08`); standardized `trim().toLowerCase()` normalization (`P2-10`); hardened RFC 2045/5322 MIME/header validation (`P2-11`).
8. **Corrected `PQ-2` Approval Sequence (Section 5 / J.0):** Removed the circular prerequisite requiring real Lua/MySQL test execution before Stage 1 design approval; cleanly separated **Stage 1 Design Approval**, **Stage 2 Implementation**, and **Pre-PR / Stage 4 Real Integration Validation**.

### A.3 Remaining Approval Gates, Technical Risks & Validation Items
1. **Governance & Approval Gates (Section J.0 — Strictly Separate):**
   - *Draft Review:* User reviews this proposed Rev.7 Draft (`IMPLEMENTATION_PLAN_REV7_DRAFT.md`) and confirms proposed technical details (and whether to overwrite final `IMPLEMENTATION_PLAN.md`).
   - *Stage 1 Design Approval (including `PQ-2` Design Approval):* User explicitly approves the finalized Rev.7 Stage 1 plan (based on complete technical review of the protocol & Lua logic — **not** gated on running implementation tests yet) and provides the exact feature branch name.
   - *Stage 2 Implementation:* Agent creates the branch from `origin/main` and implements the approved design, unit tests, and real integration test suites (without executing forbidden DB commands).
   - *Real Integration Validation & Stage 3/4 Gates:* `npm run test:integration:real` executes against real MySQL `8.0.16+` (migrated via `prisma migrate deploy`) + real Redis 7+ before PR readiness (aligned with `AGENT/TASK_INSTRUCTIONS.md`); Stage 3 (commit/push) and Stage 4 (optional full-cycle HTTP testing) remain separate explicit approvals.
2. **Documented Post-24h Idempotency Reclaim Behavior (`IQ-2` Option 2A, Section C.6.2):** Reusing an `Idempotency-Key` after 24 hours from acceptance while an original message is still `queued` or scheduled (`> 24h` under `D3`) creates a second `send_messages` row, consumes quota independently, replaces the cached response/token, and may result in both messages being sent. Explicitly **NOT Duplicate-Safe** and **NOT Exactly-Once**.
3. **Production MTA selection & Deduplication Horizon (`[REAL-MS]`, `UQ-3`, `P2-03`):** `MAIL_SERVER_PROVIDER="real"` is not implemented yet; 24h minimum MTA dedupe retention does NOT guarantee duplicate prevention after outages exceeding the MTA retention horizon.
4. **Retry-attempt durability & `maxStalledCount` (`RQ-3`, `P2-08`, Section J.1):** `send_messages` has no `delivery_attempts` column; BullMQ enforces normal attempts (`attempts: 5`) in Redis, while repeated worker stalls (`maxStalledCount`) may fail a job before 5 normal attempts run, and Redis data loss allows reconciler re-enqueue with a fresh 5-attempt budget.
5. **60-second `tenantStatus` cache window (`UQ-6c`):** Newly `restricted`/`suspended`/`blocked` tenants' cached API keys can submit for up to 60s; worker revalidates fresh DB status before submission.
6. **Unbounded `send_idempotency` table growth (`Option 3-A` + `P2-12`):** Without a purge job, `send_idempotency` grows monotonically over time; daily telemetry + review alerts provide visibility so operators can request a separate future retention decision if needed.

---

## B. Confirmed Decisions — Must Remain Unchanged & Proposed Rev.7 Additions

### B.1 Confirmed Decisions — Must Remain Unchanged (Immutable)

> **Immutability Rule:** Every decision in this subsection has been explicitly confirmed by the user. Proposed Rev.7 preserves every single decision verbatim without changing, weakening, reinterpreting, or reopening any of them.

| ID | Confirmed Specification (Immutable) | Primary Plan Sections |
|---|---|---|
| **PQ-1 (Option A)** | Zero schema changes to `send_idempotency`. Reuse existing `message_id` (`CHAR(36) NOT NULL`) as the UUID ownership token and `updated_at` (`DATETIME(3) NOT NULL`) as the 20-second heartbeat using MySQL `NOW(3)` exclusively. Heartbeat, finalization, and cleanup MUST be token-fenced. *(P2-02 race fix preserves this exact design.)* | C.6.1, D, E.1, H.2, I.2 |
| **IQ-1 (Option 1A)** | **Never** reclaim `send_idempotency` rows with `status = 'failed'`. Any request reusing a key tied to a legacy `failed` record strictly receives `422 IDEMPOTENCY_KEY_REUSED`. Zero `OR status = 'failed'` predicate. | C.5, C.6.1, D, H.2, I.2 |
| **IQ-2 (Option 2A)** | Allow inline atomic conditional `UPDATE` reclaim of expired `accepted` rows after 24 hours. Exact two approved reclaim predicates: **(1) Pending reclaim:** `status = 'pending' AND updated_at <= TIMESTAMPADD(SECOND, -60, NOW(3))`; **(2) Accepted reclaim:** `status = 'accepted' AND expires_at <= NOW(3)`. No `failed`-key reclaim. *(P2-01 anchors 24h `expires_at` to acceptance without altering either reclaim predicate; all 8 post-24h risk cases preserved — NOT Duplicate-Safe / NOT Exactly-Once.)* | C.5, C.6.1, C.6.2, D, H.2, I.2 |
| **Option 3-A** | No separate `send_idempotency` retention period or background purge job. The 30-day period refers strictly to `send_messages` retention/scheduling per BRD §28 and `D3`. *(P2-12 adds read-only growth monitoring only — zero deletions.)* | C.6.3, G, J.2, L |
| **UQ-1 (Option A)** | MySQL commit is the acceptance point. If queue enqueue fails post-commit: retain `queued` DB row(s), retain quota consumption, return approved `202`/`207`, log/alert, and recover via `send-delivery-reconcile`. Do NOT move acceptance to Redis or BullMQ enqueue. | C.1, C.4.3, C.5, D, H.1 |
| **UQ-2 (Option A)** | Worker DB atomic claim on `send_messages`: transition to `sending`, `claim_token CHAR(36)`, `claimed_until DATETIME(3)` (5-minute lease). Distinct from `PQ-1` idempotency ownership token. Expose `sending` publicly on `GET /v1/emails/:id` (with documented non-monotonic `sending → queued` transition in Section F.3). | C.2, D, E.1, F.3, G |
| **UQ-3 (Option A)** | At-Least-Once delivery targeting 5 BullMQ attempts with same `messageId` + exponential backoff + `getSubmissionStatus(messageId)` probe on `outcome_unknown`. No Exactly-Once claim without real MTA idempotency/status support. Document durability limitation on Redis loss. No DB attempt counter. | C.3, G, J.1, J.2 |
| **UQ-4(a)** | Only eligible cancellations of future scheduled messages receive quota refunds (governed strictly by `RQ-2` and single-winner execution). | C.4, C.4.1, D, F.3 |
| **UQ-4(b)** | Redis quota reservation failure in Production fails closed with `503 SERVICE_UNAVAILABLE` (no production in-memory fallback); add `send_usage_daily` table for durable DB-backed tracking & cold-start recovery. | C.4, C.4.2, D, E.1 |
| **UQ-5(a)** | Global Express JSON body cap = `10 MiB`; oversized body returns `413 PAYLOAD_TOO_LARGE` (`error-handler.ts`). *(P1-02 explicitly adds separate Object Storage upload size caps rather than relying on the HTTP cap alone.)* | C.5, F.2, L (S2) |
| **UQ-5(b)** | Binary AES-256-GCM payload encryption via `encryptBuffer()` / `decryptBuffer()` (12-byte IV, existing `ENCRYPTION_KEY`), preserving existing string `encrypt()`/`decrypt()`. | C.5, D, G, L (S2) |
| **UQ-6(a)** | Quota counts unique normalized recipient addresses across `to ∪ cc ∪ bcc` per accepted message; batch sums across accepted items; rejected items = `0`. *(P2-10 formalizes `trim().toLowerCase()` normalization.)* | C.4, C.5, F.2, G |
| **UQ-6(b) + D5.3-A** | `isSendable()` requires ALL of: tenant ownership, `purpose IN ('send','both')`, `status IN ('verified','degraded')`, `verifiedAt IS NOT NULL`, `SPF = 'ok'`, `DKIM = 'ok'`. Enforced identically in API and Worker (fresh DB revalidation). | C.2, C.5, D, G |
| **UQ-6(c)** | Retain 60-second Redis `tenantStatus` cache in `api-key-auth.ts`; Worker performs fresh DB revalidation before submission. | A.3, C.2, D, G |
| **RQ-1(a) (Option A)** | Preserve batch order; reserve quota atomically and incrementally (`LUA_RESERVE_BATCH_QUOTA`); accept items while quota remains; reject remaining items with `429 DAILY_LIMIT_EXCEEDED`; return `207 Multi-Status` + `Retry-After`. | C.5, F.3, H.1 |
| **RQ-1(b) (Option A)** | Valid batch envelope where 0 items pass returns `207 Multi-Status` with uniform `{ summary, results }` (+ `Retry-After` if any `429`), consumes `0` quota, and creates NO `accepted` `send_idempotency` row. | C.5, F.3, H.2 |
| **RQ-2** | Cancellation refund eligible ONLY when: **(1)** cancellation occurs on the same UTC calendar day as `created_at`, AND **(2)** cancellation is `>= 60` seconds before `scheduledAt` (both against authoritative MySQL `NOW(3)`). **No daily refund cap.** | C.4, C.4.1, D, F.3 |
| **RQ-3 (Rejected)** | **No** `delivery_attempts` column and **no** substitute DB attempt counter on `send_messages`. | C.1, C.2, E.1, G, J.1 |
| **RQ-4(1)** | Reuse existing Schema Lessons `send_usage_daily.sent` column (accepted-recipient quota counter); **zero extra columns** on `send_usage_daily`. | C.4, E.1 |
| **RQ-4(2)** | Run `send-quota-reconcile` every **5 minutes**. *(P2-04 adds a `system_locks`-coordinated worker fallback preserving this exact 5-minute cadence.)* | C.4.2, D, G |
| **PQ-2 (Option A)** | Dedicated non-partitioned `send_quota_refunds` ledger + Redis watermark; **zero extra columns** on `send_usage_daily` or `send_messages`; `DELETE` always commits in MySQL and returns `200 OK` with `quotaSyncStatus` even during Redis outage. **Design approval (Stage 1), implementation (Stage 2), and real integration validation (Pre-PR / Stage 4) are strictly separate gates.** | C.4.1, C.4.2, E.1, J.0 |
| **D1-A, D2-C, D3, D4-A, D5.2, D6-A** | Encrypted `ObjectStorage` (`send-payloads/<tenantId>/<messageId>.enc`) with `{ messageId }`-only BullMQ jobs (`D1-A`); partial-acceptance batch (`D2-C`); camelCase + `now < scheduledAt <= now+30d` + attachments max 10 / 7 MiB decoded + tags max 20 (`D3`); API-key-only routes + `GET` `full`/`read-only` + `DELETE` `full`/`full` (`D4-A`); dedicated error codes `RECIPIENT_SUPPRESSED`, `SEND_DOMAIN_NOT_VERIFIED`, `EMAIL_NOT_CANCELLABLE`, `PAYLOAD_TOO_LARGE` (`D5.2`); `suppressions` `VIRTUAL` `active_email`, `UNIQUE`, and both BR-18 CHECKs (`D6-A`). | C.1–C.6, E, F, G |

### B.2 Proposed Rev.7 Technical Corrections & Approval Status (NOT Yet Approved)

| Item | Topic | Proposed Rev.7 Specification | Status |
|---|---|---|---|
| **P1-01** | Worker bounded execution deadlines | Monotonic deadline from TX-1 (`300s` lease): `30s` preflight, `30s` `ObjectStorage.get`, `60s` `MailServer.submit`, `>= 90s` pre-submit remaining-lease gate, real `AbortSignal` everywhere, NO new Worker heartbeat. | **Proposed in Rev.7 Draft — Pending User Approval** |
| **P1-02** | Upload-safe orphan cleaner | `60s` single / `120s` batch upload deadlines with real `AbortSignal`, `8 MiB` single / `16 MiB` batch storage size caps, atomic `PutObject` / temp+rename + multipart lifecycle cleanup, **60-minute** orphan cleaner grace independent of `send_idempotency`. | **Proposed in Rev.7 Draft — Pending User Approval** |
| **P1-03** | Token-fenced payload deletion | Mandatory `affectedRows === 1` check on ownership/status-fenced DB finalization before EVERY payload deletion across Worker, Reconciler, and Delete. | **Proposed in Rev.7 Draft — Pending User Approval** |
| **P1-04** | Redis Cluster Hash-Tag keys | `send:quota:{<tenantId>:<YYYY-MM-DD>}:base\|inflight\|wm\|rel:cancel:<messageId>` across all 7 Lua scripts (Standalone + Cluster slot-compatible). | **Proposed in Rev.7 Draft — Pending User Approval** |
| **P1-05** | MySQL `8.0.16+` & CHECK proof | Minimum MySQL `8.0.16+` + `INFORMATION_SCHEMA` `ENFORCED='YES'` + negative-write rejection tests. | **Proposed in Rev.7 Draft — Pending User Approval** |
| **P2-01..P2-12** | 12 Important Technical Corrections | Acceptance-anchored 24h `expires_at` (`P2-01`), heartbeat stop+await handoff (`P2-02`), MTA retention horizon (`P2-03`), quota reconciler fallback (`P2-04`), `(reconciled_at, id)` index + `EXPLAIN` (`P2-05`), FK-safe test DB cleanup (`P2-06`), `maxWorkers: 1` Redis test isolation (`P2-07`), BullMQ `maxStalledCount` + `removeOnFail` + Pass 1 cursor pagination (`P2-08`), canonical JSON fingerprint (`P2-09`), `trim().toLowerCase()` normalization (`P2-10`), RFC 2045/5322 MIME/header validation (`P2-11`), read-only `send_idempotency` growth monitoring (`P2-12`). | **Proposed in Rev.7 Draft — Pending User Approval** (note: `P2-01`, `P2-06`, `P2-07`, `P2-10` reflect user-confirmed technical choices from the review brief) |
| **PQ-2 Protocol & Approval Gates** | Two-component Redis protocol + non-circular approval gates | Rev.6 Branch B protocol + `P1-04` Hash Tags + `P2-04` fallback + `P2-05` index; Stage 1 approves design (no real execution prerequisite) → Stage 2 implements → Pre-PR / Stage 4 runs `npm run test:integration:real`. | **Design Pending Stage 1 Approval; Implementation Pending Stage 2; Validation Pending Pre-PR / Stage 4** |

### B.3 Preserved Codebase Audit Findings (`F1`–`F18`)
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
- **F13:** `s3.storage.ts:48-59` & `local.storage.ts:52-59` catch all errors in `get()` and turn them into `404 NOT_FOUND`; `ObjectStorage` lacks `list()` and `AbortSignal` support; `s3.storage.ts:12-22` constructs a new `S3Client` per call.
- **F14:** `encryption.ts:15-25` hex-encodes ciphertext (`2x` size overhead on 7 MiB attachments → ~18.8 MiB) — solved by approved `encryptBuffer`/`decryptBuffer` (`UQ-5b`).
- **F15:** `error-handler.ts:99-106` does not catch Express `PayloadTooLargeError` (`413`, `entity.too.large`), returning `500` — solved by approved `413 PAYLOAD_TOO_LARGE` fix (`UQ-5a`).
- **F16:** `tier.service.ts:417-504` `releaseDailyQuota()` has no release idempotency token, no `>= 0` floor in Redis `DECRBY`, a UTC midnight-crossing wrong-day bug, and a production in-memory `Map` fallback on Redis failure — solved by approved `UQ-4(b)` + Lua hardening.
- **F17:** `outbox-relay.ts:52-88` head-of-line blocks all modules on a single throwing listener and cannot recover 30-day scheduled jobs lost to a later Redis flush — solved by `send-delivery-reconcile` (and explains why `outbox_events` cannot safely drive Redis-outage refund retries under §5.2).
- **F18:** `api-key-auth.ts:9,68-103` caches `tenantStatus` in Redis for 60s — accepted and documented under `UQ-6(c)`.
- **F19 (Verified in Rev.7 Review — `P2-08`):** `src/core/queue/queues.ts:32-34` defaults `removeOnFail: { count: 5000 }`, which could evict failed `send-delivery` jobs under burst failures and cause `send-delivery-reconcile` to misread `getJob(id) === null` and re-enqueue a permanently failed message — fixed by `removeOnFail: false` on `send-delivery` jobs with explicit removal only after DB `status = 'failed'` is committed.

---

## C. Additional Technical Analysis (Five Core Concerns + Section 5 Hardening + Rev.7 Corrections)

### C.1 Concern 1 — Queue Failure After Database Commit (`UQ-1` Confirmed, `RQ-3` & `P2-08` Updated)

- **Failure scenario:** After MySQL commits `send_messages` (`status = 'queued'`) and `send_usage_daily`, fast-path BullMQ `queue.add()` / `queue.addBulk()` fails completely or partially (Redis outage, network blip, API crash post-commit, or Redis flush days later during a 30-day scheduled delay).
- **Current project behavior & source evidence:** No `send_messages` table, no `send-delivery` worker branch; `outbox-relay.ts:52-88` head-of-line blocks other modules; `meetings.prisma:179-184` (`system_locks`) and `calendar.jobs.ts:31-51` (`FOR UPDATE NOWAIT`) are established single-runner patterns; `KNOWN_LIMITATIONS_AND_RISKS.md:64` documents that BullMQ crons disappear on Redis flush until restart; `src/core/queue/queues.ts:32-34` sets `removeOnFail: { count: 5000 }`.
- **Design (aligned with confirmed `UQ-1`, `UQ-2`, `RQ-3`, plus Rev.7 `P1-03` & `P2-08`):**
  1. **Commit point = MySQL transaction commit.** Once committed, accepted messages stay `status = 'queued'`, quota is retained, `send_idempotency` is `'accepted'`, and the API returns `202` (or `207` for partial batch).
  2. **Fast-path enqueue (`removeOnFail` retention per `P2-08`):** Immediately post-commit, call `queue.add("deliver-email", { messageId }, { jobId: messageId, delay, attempts: 5, backoff: { type: "exponential", delay: 1000 }, removeOnFail: false })` (or `queue.addBulk(...)` for accepted batch items). Retaining failed jobs (`removeOnFail: false` on `send-delivery`, explicitly calling `job.remove()` only *after* DB `status = 'failed'` is committed) prevents BullMQ's global `count: 5000` cap from silently evicting failed jobs and causing the reconciler to see `null` and re-enqueue a permanently failed message. If fast-path enqueue fails (partially or fully), log structured alert (`send_enqueue_fastpath_failed`, `{ tenantId, total, failedCount }`) and emit monitoring alert via `src/core/monitoring/alert-sink.ts` — do **not** release quota, delete payloads, or return 5xx.
  3. **Durable recovery (`reconcileSendDelivery`):** Runs every 1 minute via `QUEUE_NAMES.MAINTENANCE` cron (`send-delivery-reconcile`) **and** via worker startup + 60s `setInterval` fallback (surviving Redis flushes), single-runner guarded by `system_locks` (`name = 'send_delivery_reconcile'`, `FOR UPDATE NOWAIT`).
  4. **Scan, Partition Pruning & Full Cursor Pagination (`P2-08`):** Scans `created_at >= NOW(3) - INTERVAL 31 DAY` (prunes all older monthly partitions while covering the 30-day max scheduling horizon + 1-day buffer) using `send_messages_status_created_at_idx (status, created_at)` (in InnoDB, secondary indexes automatically append primary key `(id, created_at)`, giving deterministic `(status, created_at, id)` ordering; explicitly indexed as `(status, created_at, id)` for clarity):
     - **Pass 1 (`status = 'queued'` AND `created_at <= NOW(3) - INTERVAL 30 SECOND` — Full Keyset Cursor Pagination):**
       - Pages 200 rows at a time advancing cursor `(created_at > lastCreatedAt OR (created_at = lastCreatedAt AND id > lastId)) ORDER BY created_at ASC, id ASC LIMIT 200` until exhausted (bounded by a per-tick wall-clock guard, e.g., 45s, saving no state so next 1-min tick resumes cleanly; prevents `> 200` future scheduled `queued` rows from EVER starving later rows!).
       - For each row: `job = await sendDeliveryQueue.getJob(row.id)`:
         - `waiting` / `delayed` / `active` / `prioritized` → skip (no duplicate).
         - `failed` → BullMQ terminated the job (either after exhausting `attempts: 5` normal retries OR after exceeding `maxStalledCount` due to repeated worker stalls) yet DB stayed `queued` → execute conditional `UPDATE send_messages SET status = 'failed' WHERE id = ? AND tenant_id = ? AND created_at = ? AND status = 'queued'`; **ONLY if `affectedRows === 1` (`P1-03`)**, delete ObjectStorage payload and then remove the reconciled BullMQ failed job (`job.remove()`).
         - `null` (missing/lost) or `completed` (stale finished job) → remove if `completed`, compute `delay = row.scheduledAt ? Math.max(0, row.scheduledAt - now) : 0`, re-enqueue `{ messageId: row.id }` with `jobId = row.id`, `attempts: 5`, exponential backoff, `removeOnFail: false`.
     - **Pass 2 (`status = 'sending'` AND `claimed_until < NOW(3)` — expired crashed claims per `UQ-2`, cursor-paginated `(created_at, id)`):**
       - Probe `mailServer.getSubmissionStatus?.(row.id, { signal: AbortSignal.timeout(15_000) })`:
         - `"accepted"` → finalize `UPDATE send_messages SET status = 'sent', claim_token = NULL, claimed_until = NULL WHERE id = ? AND tenant_id = ? AND created_at = ? AND status = 'sending' AND claim_token = ?` + insert `send_events(type='sent', smtpResponse)` in 1 tx (**ONLY if `affectedRows === 1`**); **ONLY if `affectedRows === 1` (`P1-03`)**, delete payload post-commit.
         - `"not_found"` or `"unknown"` → inspect `job = await sendDeliveryQueue.getJob(row.id)`:
           - If `job` exists and its state is `failed` (normal retry exhaustion OR `maxStalledCount` stalled-job failure) → execute `UPDATE send_messages SET status = 'failed', claim_token = NULL, claimed_until = NULL WHERE id = ? AND tenant_id = ? AND created_at = ? AND status = 'sending' AND claim_token = ?`; **ONLY if `affectedRows === 1` (`P1-03`)**, delete payload post-commit and remove the reconciled BullMQ failed job (`job.remove()`).
           - Otherwise (job still waiting/delayed/active with remaining BullMQ budget, OR job missing/completed after Redis loss): execute `UPDATE send_messages SET status = 'queued', claim_token = NULL, claimed_until = NULL WHERE id = ? AND tenant_id = ? AND created_at = ? AND status = 'sending' AND claim_token = ?`; if `affectedRows === 1`, log structured warning + alert (`send_stale_claim_recovered`), and if `job` is `null` or `completed` (remove if `completed`), re-enqueue `{ messageId: row.id }` with `jobId = row.id`, `attempts: 5`, exponential backoff, `removeOnFail: false` (payload kept intact!).
- **Unified BullMQ Attempts vs Stalled-Job Semantics (`RQ-3` + `P2-08`):**
  - **Normal retry budget:** `attempts: 5` governs processor-thrown retryable errors (`1s, 2s, 4s, 8s` backoff).
  - **Stalled-job recovery & `maxStalledCount`:** If a worker dies or freezes without renewing BullMQ's job lock, BullMQ detects a stall and increments the job's stalled count; exceeding `maxStalledCount` (default `1`) moves the job **directly to `failed`** even if `job.attemptsMade < 5`. Therefore **5 execution attempts are NOT guaranteed in every failure scenario** — a job that stalls repeatedly may terminate as `failed` after fewer than 5 processor runs, while a job whose Redis metadata is lost to a Redis flush may be re-enqueued by the reconciler with a fresh `attempts: 5` budget (Section J.1). No DB attempt counter is added (`RQ-3`).
- **Schema/architecture impact:** Secondary index `send_messages_status_created_at_idx (status, created_at, id)` on `send_messages`; reuses existing `system_locks` and `alert-sink.ts`. Job payload stays strictly `{ messageId }`.

---

### C.2 Concern 2 — Worker Race Condition, Bounded Execution Deadlines & Token-Fenced Payload Deletion (`UQ-2`, `RQ-3`, `P1-01`, `P1-03`)

- **Failure scenario:** Two workers process the same `messageId` simultaneously (e.g., BullMQ stalled-job redelivery while Worker 1 is still alive after a GC pause or slow I/O). Without strict per-operation deadlines and ownership-fenced payload deletion, a slow Worker 1 could continue past its 5-minute `claimed_until` lease, submit a duplicate email, or delete an `ObjectStorage` payload still needed by Worker 2.
- **Design — DB-Authoritative Atomic Claim Lease (`UQ-2`) + Bounded Execution Model (`P1-01`, NO New Worker Heartbeat) + Strict Fenced Payload Deletion (`P1-03`):**
  1. **Short Claim Transaction (TX-1, no network I/O) & Monotonic Deadline Anchor (`P1-01`):**
     - Capture monotonic start **before** TX-1 begins: `const claimMonotonicStartMs = performance.now();` (conservative anchor: any TX-1 RTT subtracts from the worker's own perceived budget, guaranteeing `remainingLeaseMs <= actualMySqlLeaseRemainingMs` regardless of wall-clock NTP adjustments!).
     - Generate `claimToken = crypto.randomUUID()`. Inside TX-1, read MySQL `NOW(3)` and set `claimed_until = TIMESTAMPADD(SECOND, 300, NOW(3))` (`SEND_CLAIM_LEASE_MS = 300_000` = 5 minutes).
     - Execute single atomic conditional update:
       ```sql
       UPDATE send_messages
       SET status = 'sending',
           claim_token = ?,
           claimed_until = TIMESTAMPADD(SECOND, 300, NOW(3))
       WHERE id = ? AND tenant_id = ? AND created_at = ?
         AND status = 'queued'
         AND (scheduled_at IS NULL OR scheduled_at <= NOW(3))
       ```
     - If `affectedRows !== 1`: another worker already owns the row, or it was cancelled/sent/suppressed/failed, or it fired early → **return immediately** (0 `MailServer.submit` calls, 0 payload deletions). Guarantees cancelled messages whose BullMQ job removal failed during a Redis outage (§5.2) are NEVER delivered.
     - Define helper `remainingLeaseMs = () => Math.max(0, SEND_CLAIM_LEASE_MS - (performance.now() - claimMonotonicStartMs))` and a root `jobAbortController = new AbortController()` wired with an overall deadline timer (`SEND_CLAIM_LEASE_MS - 15_000` safety buffer, cleared in `finally`).
  2. **Bounded Re-Check, Payload Fetch & Submission (STRICTLY OUTSIDE any DB transaction — `P1-01`):**
     - **No second Worker heartbeat is introduced:** Because every blocking operation is strictly time-bounded within the 300s claim lease (worst-case preflight `30s` + storage GET `30s` + submit `60s` + probe `15s` = `135s` << `300s`), bounded execution + real `AbortSignal` cancellation + the mandatory `>= 90s` pre-submit lease gate make a second Worker heartbeat system unnecessary. *(If a future production MTA ever requires `> 60s` submit latency, any Worker lease-renewal mechanism would require explicit re-evaluation and user approval.)*
     - **Explicit Per-Operation Deadlines & Real `AbortSignal` Enforcement:**

       | Operation | Proposed Max Duration | Underlying Cancellation Mechanism |
       |---|---|---|
       | Preflight DB checks (`assertCanSend` + `isSendable` + `findActiveSuppressedEmails`) | **30 seconds total** (`SEND_WORKER_PREFLIGHT_TIMEOUT_MS = 30_000`) | Per-query MySQL `/*+ MAX_EXECUTION_TIME(<remainingMs>) */` (or session `max_execution_time`) + monotonic remaining-budget check before and after each query; aborts immediately if budget exhausted. |
       | `ObjectStorage.get(key, { signal })` | **30 seconds** (`SEND_WORKER_STORAGE_GET_TIMEOUT_MS = 30_000`) | Real `AbortSignal` (`AbortSignal.any([jobAbortController.signal, AbortSignal.timeout(Math.min(30_000, remainingLeaseMs()))])`) passed directly to AWS SDK v3 `s3Client.send(new GetObjectCommand(...), { abortSignal })` (which aborts the underlying HTTP socket and destroys the response body stream on abort) and Node 22 `fs.readFile(path, { signal })` in `localStorage`. **NOT `Promise.race` alone.** |
       | `decryptBuffer()` | CPU-bound (`< 50 ms` on `<= 8 MiB` payload) | Re-check `remainingLeaseMs()` immediately before and after decryption. |
       | **Mandatory Pre-Submit Lease-Safety Gate** | **Requires `remainingLeaseMs() >= 90_000`** (`SEND_WORKER_MIN_LEASE_BEFORE_SUBMIT_MS = 90_000`) | Evaluated **immediately** before `mailServer.submit()`. Leaves `60s` max submit + `30s` margin for `getSubmissionStatus` / TX-2 finalization. If `remainingLeaseMs() < 90_000`: **DO NOT call `mailServer.submit()`**; proceed directly to claim-token-fenced retry/recovery (TX-2 release `sending → queued` on `!isFinalAttempt` or `failed` on `isFinalAttempt`, strictly checking `affectedRows === 1`, NEVER deleting payload on release or on `affectedRows === 0`). |
       | `MailServer.submit(input, { signal })` | **60 seconds** (`SEND_WORKER_SUBMIT_TIMEOUT_MS = 60_000`) | Real `AbortSignal` (`AbortSignal.any([jobAbortController.signal, AbortSignal.timeout(60_000)])`) passed directly into `MailServer.submit()`'s underlying network transport (`fetch`/HTTP/SMTP socket). **NOT `Promise.race` alone.** |
       | `MailServer.getSubmissionStatus(messageId, { signal })` | **15 seconds** (`SEND_WORKER_STATUS_PROBE_TIMEOUT_MS = 15_000`) | Invoked on `outcome_unknown` ONLY if `remainingLeaseMs() >= 20_000`; passes real `AbortSignal` to underlying transport. |

     - **Ambiguous `MailServer.submit` Timeout / Abort (`P1-01` + `UQ-3`):** An `AbortError` or timeout during `MailServer.submit()` NEVER proves the MTA rejected the message. It is ALWAYS classified as `MailServerSubmissionError("outcome_unknown", ...)`, triggering `getSubmissionStatus(messageId)` (if `remainingLeaseMs() >= 20_000`) or safe At-Least-Once retry/reconciliation (Section C.3). Never claim Exactly-Once delivery.
  3. **Token-Fenced Finalization (TX-2) & Strict Conditional Payload Deletion (`P1-03`):**
     - **Universal Payload-Deletion Invariant (`P1-03`):** **Every payload deletion in the Worker (and Reconciler) MUST occur ONLY AFTER a claim-token-fenced (or status-fenced) DB finalization transaction commits with `affectedRows === 1`.** If `affectedRows === 0`, ownership was already lost to another Worker or Reconciler: log structured warning (`send_worker_ownership_lost`, `{ messageId, claimToken }`), **DO NOT delete the ObjectStorage payload**, **DO NOT insert `send_events`**, and return immediately!
     - Determine finality using BullMQ attempt metadata: `const maxAttempts = job.opts.attempts ?? 5; const isFinalAttempt = (job.attemptsMade + 1) >= maxAttempts;`.
     - Every Worker state transition gates on `WHERE id = ? AND tenant_id = ? AND created_at = ? AND status = 'sending' AND claim_token = ?`:
       - **Submitted:** `SET status = 'sent', claim_token = NULL, claimed_until = NULL`; ONLY if `affectedRows === 1`, insert `send_events(type='sent', smtpResponse)` in the same tx; **ONLY if TX-2 committed `affectedRows === 1`**, delete ObjectStorage payload post-commit.
       - **Post-acceptance suppression (using normalized `trim().toLowerCase()` addresses, `P2-10`):** `SET status = 'suppressed', claim_token = NULL, claimed_until = NULL`; ONLY if `affectedRows === 1`, insert `send_events(type='suppressed')` in the same tx; **ONLY if TX-2 committed `affectedRows === 1`**, delete payload post-commit.
       - **Permanent / policy failure (`sendingPaused`, tenant blocked/suspended/restricted, `!isSendable`, `MailServerValidationError`, `permanent_rejected`, `404` missing/corrupt payload) OR `isFinalAttempt` (attempt 5 exhausted):** `SET status = 'failed', claim_token = NULL, claimed_until = NULL`; **ONLY if TX-2 committed `affectedRows === 1`**, delete payload post-commit; throw `UnrecoverableError` (for permanent) or rethrow (on attempt 5).
       - **Transient retryable failure (`!isFinalAttempt`, attempts 1–4 — including `remainingLeaseMs < 90_000`, `ObjectStorage.get` 30s timeout/transient error, `transient_not_accepted`, or `outcome_unknown`):** Release claim back to `SET status = 'queued', claim_token = NULL, claimed_until = NULL` (keeping ObjectStorage payload intact regardless of `affectedRows`); if `affectedRows === 1`, rethrow so BullMQ retries with exponential backoff; if `affectedRows === 0`, stop without touching payload or rethrowing into a stale state.
  4. **Interaction with `DELETE /v1/emails/:id`:** `DELETE` requires `status = 'queued' AND scheduled_at > dbNow`. Once a worker claims `queued → sending`, `DELETE` atomically receives `affectedRows === 0` → `409 EMAIL_NOT_CANCELLABLE`.
  5. **Public API contract (`UQ-2` confirmed):** `GET /v1/emails/:id` returns `"status": "sending"` verbatim while a worker is actively submitting (never exposes `claim_token` or `claimed_until`), and consumers handle non-monotonic `"sending" → "queued"` transitions safely (Section F.3).
  6. **Stale claim recovery:** Handled by `send-delivery-reconcile` Pass 2 (Section C.1) once `claimed_until < NOW(3)`.

---

### C.3 Concern 3 — At-Least-Once Submission, Uncertain MailServer Outcomes & MTA Retention Horizon (`UQ-3` Confirmed, `P2-03` Updated)

- **Failure scenario:** Worker calls `mailServer.submit(...)`, MTA accepts the message, and TCP drops/times out (or hits the 60s `AbortSignal` deadline) before returning `250 OK`. Worker observes an uncertain outcome (`outcome_unknown`).
- **Technical reality (no false Exactly-Once claims):** Caller code alone cannot guarantee exactly-once delivery over an unreliable network. Under confirmed **`UQ-3 (A)`**, the worker performs **At-Least-Once retry targeting 5 BullMQ attempts (exponential backoff) using the identical `messageId`**, relying on the MailServer contract below to minimize duplicate sends. **Production Release Gate:** A real production MTA adapter MUST implement server-side deduplication by `messageId` and/or `getSubmissionStatus(messageId)` before production launch; otherwise mid-response network drops carry an explicit residual duplicate-delivery risk.
- **MTA Deduplication Retention vs Maximum Recovery Horizon (`P2-03`):**
  - **Normal retry horizon:** BullMQ's 5-attempt exponential backoff (`1s, 2s, 4s, 8s` + up to `60s` submit timeout per attempt) completes within **~5–10 minutes**; `send-delivery-reconcile` Pass 2 recovers crashed claims within **6 minutes** (`5 min` claim lease + `1 min` scan).
  - **Prolonged outage / recovery horizon:** `send-delivery-reconcile` scans a **31-day** partition-pruned window (`created_at >= NOW(3) - INTERVAL 31 DAY`) to cover 30-day scheduled messages plus outages. If the Worker process, Redis, or MTA suffers an outage exceeding the MTA's deduplication retention window (minimum normative `[REAL-MS]` retention: **at least 24 hours**, recommended **>= 72 hours / 7 days** where the chosen MTA supports it), a message whose prior attempt hit `outcome_unknown` before the outage may be recovered *after* the MTA has purged its `messageId` deduplication entry.
  - **Behavior when `getSubmissionStatus(messageId)` returns `"unknown"` (or expired / unimplemented):** The Worker or Reconciler **cannot** assume the MTA rejected the message, nor can it abandon delivery silently; per confirmed `UQ-3` (At-Least-Once, no DB attempt counter), it retries submission using the same `messageId` within BullMQ's attempt budget.
  - **Explicit residual risk documentation:** **24-hour MTA deduplication retention does NOT guarantee duplicate prevention after every possible outage (specifically outages > 24 hours coinciding with a prior `outcome_unknown`).** We explicitly preserve At-Least-Once semantics and make **NO Exactly-Once claim** (Section J.2).
- **`MailServer` contract (`src/integrations/mail-server/`):**
  1. `submit(input: SubmitMessageInput, options?: { signal?: AbortSignal }): Promise<SubmitMessageResult>`:
     - Passes `input.messageId` (`send_messages.id`) as the stable submission idempotency key (normatively mapped to `Idempotency-Key` / `X-MailReal-Message-Id` / `Message-ID: <messageId@fromDomain>`) AND passes `options?.signal` to the underlying network transport (`P1-01`).
     - Normative `[REAL-MS]` contract: re-submitting the same `messageId` within the MTA retention window (minimum `>= 24h`, recommended `>= 72h–7d`) MUST deduplicate on the server and return `{ smtpResponse, deduplicated?: true }` without sending a second email.
  2. `getSubmissionStatus?(messageId: string, options?: { signal?: AbortSignal }): Promise<{ status: "accepted"; smtpResponse: string } | { status: "not_found" } | { status: "unknown" }>`:
     - Optional lookup probed by the worker (if `remainingLeaseMs() >= 20_000`) and reconciler Pass 2 whenever an attempt hits `outcome_unknown` or a stale claim expires:
       - `"accepted"` → DO NOT re-submit; token-fenced TX-2 `sent` + `send_events(type='sent', smtpResponse)` → delete payload ONLY if `affectedRows === 1`.
       - `"not_found"` → release claim to `queued` (`!isFinalAttempt`) or finalize `failed` (`isFinalAttempt`, delete payload only if `affectedRows === 1`).
       - `"unknown"` (or method absent / probe timed out) → follow At-Least-Once retry with same `messageId` (`UQ-3`).
  3. Structured `MailServerSubmissionError(kind, message, smtpCode?)`:
     - `permanent_rejected` (and `MailServerValidationError`): definitively rejected → TX-2 `failed` → delete payload ONLY if `affectedRows === 1` → `UnrecoverableError` (0 retries).
     - `transient_not_accepted` (connect refused, SMTP 4xx deferral): definitively not accepted → release claim to `queued` (`!isFinalAttempt`) or `failed` (`isFinalAttempt`).
     - `outcome_unknown` (timeout, `AbortError` from 60s deadline, TCP disconnect after send started, or untyped `Error`): NEVER treated as rejected; probe `getSubmissionStatus(messageId)` before deciding `sent` vs retry vs `failed`.
  4. `FakeMailServer` implementation: synchronous atomic deduplication keyed by `messageId`, `getSubmissionStatus(messageId)` backed by `submittedMessages` map, honors `options?.signal` cancellation cleanly (including simulating "accept-then-hang until `AbortSignal` fires" to test `P1-01`!), metadata-only `calls` log (no raw body/attachments), failure-injection helpers for all 3 error kinds, cleared in `reset()`.

---

### C.4 Concern 4 — Quota Reservation, `send_usage_daily.sent`, Cancellation Refunds (`RQ-2`, `RQ-4`) & Redis-Outage Resilience (§5.2, `PQ-2`, `P1-04`, `P2-04`, `P2-05`, `P2-10`)

- **Confirmed quota rules:**
  - **Counting unit (`UQ-6a` + `P2-10`):** Unique normalized recipients across `to ∪ cc ∪ bcc` per accepted message using `normalizeEmailAddress(e) = e.trim().toLowerCase()`; batch total = sum across **accepted** messages only (`0` for invalid/rejected items). Same normalization applies identically to trial verification, suppression checks, and `DELETE` refund unit calculation.
  - **Redis outage on send (`UQ-4b`):** In `NODE_ENV !== "test"`, Redis failure during quota reservation **fails closed** with `503 SERVICE_UNAVAILABLE` (in-memory fallback restricted strictly to `NODE_ENV === "test"`).
  - **Durable DB backing (`RQ-4(1)`):** Add `send_usage_daily` with **exact Schema Lessons columns** (`tenant_id`, `day DATE`, `sent`, `delivered`, `bounced`, `complained`; PK `(tenant_id, day)`; non-negative CHECKs; FK `tenants(id) CASCADE` — **zero extra columns**). Explicitly document that `send_usage_daily.sent` represents **quota-accounted accepted unique recipients** (incremented transactionally on acceptance, decremented transactionally only on eligible `DELETE` refunds), NOT necessarily delivered recipients.
  - **Cancellation refund eligibility (`RQ-2` — Daily Refund Cap Rejected):** Governed strictly by **two approved conditions** plus atomic single-winner cancellation:
    1. **Same UTC calendar day:** `utcDay(message.createdAt) === utcDay(dbNow)`.
    2. **At least 60 seconds before scheduled delivery:** `scheduledAt.getTime() - dbNow.getTime() >= 60_000`.
    - Both conditions are evaluated against one authoritative MySQL `NOW(3)` timestamp (`dbNow`) captured inside the `DELETE` transaction (eliminates API-node clock skew).
    - **No daily refund cap** and no substitute arbitrary refund limit.
    - If a future scheduled `queued` message does not meet either condition (cancelled on a later UTC day, or `< 60s` before `scheduledAt`), cancellation still succeeds (`200 OK`, `status: "cancelled"`) with `quotaRefunded: false, refundedUnits: 0, quotaSyncStatus: "not_applicable"`.

#### C.4.1 Redis Outage Resilience During `DELETE /v1/emails/:id` & Approved `send_quota_refunds` Ledger (`PQ-2` Option A, `P1-04`, `P2-05`, `P1-03`)
- **Requirement:** Cancellation of a scheduled message must NEVER fail or return `503` due to a Redis outage. MySQL is the authoritative source of truth for both cancellation and quota refunds; Redis synchronization failure must never reverse a committed cancellation.
- **Why existing tables alone cannot safely reconcile Redis after an outage refund:**
  1. Blind `MAX(redisUsage, databaseSent)` permanently preserves stale higher Redis usage after an outage refund.
  2. Blind overwrite `redis = databaseSent` erases concurrent in-flight reservations and loses concurrent commits.
  3. Existing tables lack durable per-refund identity (`send_messages` has no refund columns, `send_usage_daily` forbids extra columns per `RQ-4(1)`, and `outbox_events` head-of-line blocks other modules per `F17`).
- **Approved Schema Requirement — Non-Partitioned `send_quota_refunds` Ledger (`PQ-2` Option A, Optimized Index `P2-05`):**
  - `id BIGINT AUTO_INCREMENT PRIMARY KEY`
  - `message_id CHAR(36) NOT NULL UNIQUE` (`send_quota_refunds_message_id_uq` — DB-level at-most-once guarantee per message)
  - `tenant_id CHAR(36) NOT NULL` (`FOREIGN KEY (tenant_id) REFERENCES tenants(id) ON DELETE CASCADE`)
  - `quota_day DATE NOT NULL` (UTC calendar day of the message's `created_at` / quota consumption)
  - `units INT UNSIGNED NOT NULL` with `CONSTRAINT send_quota_refunds_units_chk CHECK (units > 0)` (enforced on MySQL `8.0.16+`, `P1-05`)
  - `created_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)`
  - `reconciled_at DATETIME(3) NULL`
  - **Optimized Indexes (`P2-05`):**
    1. `INDEX send_quota_refunds_reconciled_at_id_idx (reconciled_at, id)` — directly satisfies Phase 1 pending drain `WHERE reconciled_at IS NULL ORDER BY id ASC LIMIT 500` with **zero `Using filesort`** AND directly satisfies Phase 3 retention pruning `WHERE reconciled_at < NOW(3) - INTERVAL 7 DAY` (replaces Rev.6's `(reconciled_at, quota_day, id)` which forced a filesort on `ORDER BY id ASC`).
    2. `INDEX send_quota_refunds_tenant_day_id_idx (tenant_id, quota_day, id)` — directly satisfies `readQuotaSnapshot`'s `SELECT COALESCE(MAX(id), 0) FROM send_quota_refunds WHERE tenant_id = ? AND quota_day = ? FOR SHARE` via instant index lookup.
    - Both queries MUST be verified with real MySQL `EXPLAIN` in Section I.2 (`P2-05`).
  - **Non-partitioned.** **Zero columns added to `send_usage_daily` or `send_messages`.**
- **Universal Refund-Writer Locking Invariant (Section 5.4 Invariant #8–#9):** Every code path that inserts into `send_quota_refunds` MUST FIRST acquire an InnoDB exclusive (`X`) row lock on the matching `send_usage_daily (tenant_id, day)` row (`UPDATE send_usage_daily SET sent = GREATEST(0, sent - ?) WHERE tenant_id = ? AND day = ?`) and hold it until transaction commit, strictly serializing all refund ledger inserts for `(tenant_id, day)` against `readQuotaSnapshot`'s `FOR SHARE` read!
- **End-to-End Transactional `DELETE /v1/emails/:id` Flow:**
  1. **Authoritative MySQL Transaction (always succeeds even if Redis is offline):**
     - Capture authoritative MySQL clock `dbNow` (`SELECT NOW(3)`).
     - Lock & cancel: `UPDATE send_messages SET status = 'cancelled' WHERE id = ? AND tenant_id = ? AND created_at = ? AND status = 'queued' AND scheduled_at IS NOT NULL AND scheduled_at > ?`. If `affectedRows === 0` → `409 EMAIL_NOT_CANCELLABLE` (**and do NOT delete payload, `P1-03`**).
     - Evaluate `RQ-2` eligibility strictly against `dbNow`: `eligible = (utcDay(message.createdAt) === utcDay(dbNow)) && (message.scheduledAt.getTime() - dbNow.getTime() >= 60_000)` (no daily refund cap).
     - If `eligible`:
       - Compute `refundUnits = countUniqueNormalizedRecipients(message.to, message.cc, message.bcc)` (`>= 1`, using `trim().toLowerCase()`, `P2-10`).
       - Decrement `UPDATE send_usage_daily SET sent = GREATEST(0, sent - ?) WHERE tenant_id = ? AND day = ?` (acquires InnoDB `X` lock on `(tenant_id, day)` until commit).
       - Insert `INSERT INTO send_quota_refunds (message_id, tenant_id, quota_day, units, reconciled_at) VALUES (?, ?, ?, ?, NULL)` (`UNIQUE (message_id)` prevents duplicate refunds even under concurrent races).
     - Commit MySQL transaction.
  2. **Best-Effort Post-Commit Redis Refund (`LUA_APPLY_REFUND` with Hash-Tag `relKey`, `P1-04`) — Never Fails or Reverses `DELETE`:**
     - Construct all 3 keys using authoritative `tenantId = message.tenantId` and `quotaDay = ledger.quotaDay` (`YYYY-MM-DD`):
       - `baseKey = send:quota:{<tenantId>:<quotaDay>}:base`
       - `wmKey = send:quota:{<tenantId>:<quotaDay>}:wm`
       - `relKey = send:quota:{<tenantId>:<quotaDay>}:rel:cancel:<messageId>`
     - Call `LUA_APPLY_REFUND(baseKey, wmKey, relKey, units=refundUnits, refundId=ledger.id, ttl=172800)`.
     - If Redis succeeds: best-effort `UPDATE send_quota_refunds SET reconciled_at = NOW(3) WHERE id = ?` → `quotaSyncStatus = "applied"`.
     - If Redis is unavailable or throws: log structured warning (`send_cancel_redis_refund_pending`, `{ tenantId, messageId, refundId, refundUnits }`), leave `reconciled_at = NULL`, set `quotaSyncStatus = "pending_reconciliation"`, and **return `200 OK`**.
  3. **Best-Effort Post-Commit BullMQ Job Removal & Fenced Payload Cleanup (`P1-03`):**
     - Only because Step 1 committed `affectedRows === 1` (`status = 'cancelled'`), try `await sendDeliveryQueue.getJob(messageId)?.remove()` and `payloadStore.delete(...)`. If Redis is unavailable and job removal fails, log structured warning and continue — the worker's atomic DB claim (`WHERE status = 'queued'`) still prevents delivery of any `cancelled` message.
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
     - `quotaRefunded` and `refundedUnits` ALWAYS reflect the durable MySQL transaction result; `quotaSyncStatus` is `"applied"`, `"pending_reconciliation"`, or `"not_applicable"`.

#### C.4.2 Concurrency-Safe Redis Reservation, Release, Watermark & Reconciliation Protocol (`RQ-4(2)` + `PQ-2` Option A — Rev.7 Hash-Tag & Fallback Hardened)

> **Corrected `PQ-2` Approval Sequence (Section 5 / J.0):**
> - **Stage 1 (`PQ-2` Design Approval):** The `send_quota_refunds` schema & `DELETE` outage behavior are already confirmed (`PQ-2` Option A). The complete two-component Redis protocol below (including Branch B deferred `HDEL`, `P1-04` Hash Tags, `P2-04` reconciler fallback, and `P2-05` index) is designed to be reviewed and **approved as a Stage 1 design** without requiring real Redis/MySQL execution beforehand.
> - **Stage 2 (Implementation):** Implements the approved Lua scripts, Redis/MySQL code, and test suites after Stage 1 approval.
> - **Pre-PR / Stage 4 (Real Integration Validation):** Executes `npm run test:integration:real` against real MySQL `8.0.16+` and real Redis 7+ before PR readiness (implementation verification gate, NOT a Stage 1 design prerequisite).

- **Root Causes Already Resolved (Rev.4 → Rev.5 → Rev.6 → Rev.7):**
  1. *Rev.4 single-counter bug (`95 / 100 / reserve 10 / floor raise / reject / release → 85`):* Solved by separating committed usage (`baseKey`) from active reservations (`inflightKey`) so `LUA_RELEASE_QUOTA` ONLY executes `HDEL inflightKey reservationId` and NEVER decrements `baseKey`.
  2. *Rev.5 Branch B premature-`HDEL` edge case:* Solved in Rev.6 by keeping `inflightKey[reservationId]` intact when `LUA_COMMIT_QUOTA` Branch B returns `{ -2, "resync_floor" }` and deleting `completedReservationId` atomically inside follow-up `LUA_RAISE_QUOTA_FLOOR` across all 3 valid outcomes (`hydrated`, `raised`, `unchanged`), leaving it intact only on error or `{ -2, "stale_snapshot" }`.
  3. *Rev.6 Redis Cluster `CROSSSLOT` incompatibility (`P1-04`):* Solved in Rev.7 by placing **all 4 quota keys** — including `relKey` — under the identical `{<tenantId>:<YYYY-MM-DD>}` Hash Tag!

- **Redis Cluster & Standalone Compatible Key Schema (`P1-04`) — All Keys Carry 48-Hour TTL (`172800s`):**
  For each `(tenantId, quotaDay)` where `quotaDay` is UTC `YYYY-MM-DD` (and Hash Tag = `{<tenantId>:<YYYY-MM-DD>}`):
  1. **`baseKey` = `send:quota:{<tenantId>:<YYYY-MM-DD>}:base`** (integer `>= 0`):
     - Tracks **committed quota usage** (`send_usage_daily.sent`).
     - Mutated ONLY by `LUA_HYDRATE_QUOTA`, `LUA_COMMIT_QUOTA`, `LUA_APPLY_REFUND`, and `LUA_RAISE_QUOTA_FLOOR`.
     - **NEVER incremented at pre-commit reservation time and NEVER decremented by `LUA_RELEASE_QUOTA`!**
  2. **`inflightKey` = `send:quota:{<tenantId>:<YYYY-MM-DD>}:inflight`** (Redis Hash):
     - Maps each active `<reservationId>` → `"<units>:<expiresAtMs>:<reservedEpoch>"`.
     - Lease duration = **`360_000 ms` (6 minutes)** — intentionally longer than the 5-minute `send-quota-reconcile` interval so a post-commit Redis blip or failed Branch B resync never creates a temporary undercount gap before reconciliation, while a `SIGKILL`ed API process auto-expires cleanly.
     - Effective usage checked on every reservation:
       $$\text{effectiveUsage} = \text{base} + \sum_{\text{non-expired } r \in \text{inflightKey}} r.\text{units}$$
     - Expired entries (`expiresAtMs <= redisNowMs`) are pruned atomically inside Lua using Redis server `TIME` (`redis.call('TIME')`, immune to API-node clock skew; `redis.replicate_commands()` enabled for Redis 5/6 compatibility, native in Redis 7+).
  3. **`wmKey` = `send:quota:{<tenantId>:<YYYY-MM-DD>}:wm`** (Redis Hash with 3 monotonic integer fields):
     - **`hwm` (Hydration Watermark):** Highest `send_quota_refunds.id` baked into `baseKey` by a consistent MySQL `FOR SHARE` snapshot. **NEVER** modified by `LUA_APPLY_REFUND`.
     - **`rwm` (Seen-Refund Watermark):** Highest `send_quota_refunds.id` applied (or observed while `baseKey` was absent) directly in Redis by `LUA_APPLY_REFUND`. Rejects stale MySQL snapshots (`snapshotMaxId < rwm`).
     - **`epoch` (Floor Generation Counter):** Incremented (`HINCRBY wmKey "epoch" 1`) **every time** `baseKey` is jumped to an absolute MySQL `dbSent` snapshot (`LUA_HYDRATE_QUOTA`, an actual raise in `LUA_RAISE_QUOTA_FLOOR`, or an absolute jump in `LUA_COMMIT_QUOTA`).
  4. **`relKey` = `send:quota:{<tenantId>:<YYYY-MM-DD>}:rel:cancel:<messageId>`** (at-most-once refund marker, `SET ... EX 172800 NX`):
     - Shares the exact `{<tenantId>:<YYYY-MM-DD>}` Hash Tag with `baseKey` and `wmKey` so `LUA_APPLY_REFUND(baseKey, wmKey, relKey, ...)` executes in a single Redis Cluster hash slot with **zero `CROSSSLOT` errors**.
     - **Authoritative `(tenantId, quotaDay)` source verification (never guessed):**
       - Fast-path `DELETE /v1/emails/:id`: `tenantId` = authenticated `message.tenantId`, `quotaDay` = `ledger.quotaDay` (`utcDay(message.createdAt)`).
       - Reconciler Phase 1 (`send-quota-reconcile`): `tenantId` = `refundRow.tenant_id`, `quotaDay` = `refundRow.quota_day`.
     - Pre-commit reservation releases need no separate dedupe key because `HDEL inflightKey reservationId` is intrinsically at-most-once.
  - **Deployment Topology Support (`P1-04`):** Current codebase (`src/core/queue/connection.ts`) connects to **Redis Standalone** (`ioredis` `Redis`). Because every multi-key Lua invocation below uses keys sharing the exact `{<tenantId>:<YYYY-MM-DD>}` Hash Tag, this design is **slot-compatible with both Redis Standalone and Redis Cluster**. *(If Redis Cluster is adopted as a production deployment target, `quota-reconciliation.integration.test.ts` MUST also be executed against a real Redis Cluster instance — see Section I.2 & J.2.)*

- **Complete Slot-Compatibility Audit Across All 7 Lua Scripts:**

  | Lua Script | `KEYS[]` Passed | Hash Tag Shared? | Multi-Key Slot Safe? |
  |---|---|---|---|
  | `LUA_HYDRATE_QUOTA` | `[baseKey, wmKey]` | `{tenantId:day}` on both | **Yes** |
  | `LUA_RESERVE_QUOTA` | `[baseKey, inflightKey, wmKey]` | `{tenantId:day}` on all 3 | **Yes** |
  | `LUA_RESERVE_BATCH_QUOTA` | `[baseKey, inflightKey, wmKey]` | `{tenantId:day}` on all 3 | **Yes** |
  | `LUA_RELEASE_QUOTA` | `[inflightKey]` | `{tenantId:day}` (1 key) | **Yes** |
  | `LUA_COMMIT_QUOTA` | `[baseKey, inflightKey, wmKey]` | `{tenantId:day}` on all 3 | **Yes** |
  | `LUA_APPLY_REFUND` | `[baseKey, wmKey, relKey]` | `{tenantId:day}` on all 3 (incl. `relKey`!) | **Yes** |
  | `LUA_RAISE_QUOTA_FLOOR` | `[baseKey, inflightKey, wmKey]` | `{tenantId:day}` on all 3 | **Yes** |

- **Database Consistent Snapshot & Acceptance Transaction Boundaries:**
  - **`readQuotaSnapshot(tenantId, utcDay)`** (1-ms MySQL transaction, InnoDB `REPEATABLE READ`):
    1. `SELECT sent FROM send_usage_daily WHERE tenant_id = ? AND day = ? FOR SHARE` (**runs first** as a locking read; serializes strictly against every concurrent `DELETE` refund transaction for `(tenantId, utcDay)` which holds an `X` lock on `send_usage_daily` until after inserting `send_quota_refunds` and committing).
    2. `SELECT COALESCE(MAX(id), 0) AS maxRefundId FROM send_quota_refunds WHERE tenant_id = ? AND quota_day = ? FOR SHARE` (uses `send_quota_refunds_tenant_day_id_idx`; if Step 1 returns 0 rows, `dbSent = 0, maxRefundId = 0`).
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

- **Exact Semantics of All 7 Atomic Redis Lua Scripts:**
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
  5. **`LUA_COMMIT_QUOTA(baseKey, inflightKey, wmKey, reservationId, postCommitDbSent, postCommitMaxRefundId, ttl=172800)` (Post-Commit After MySQL Acceptance Tx Succeeds):**
     - **Unified Epoch Invariant:** Whenever ANY script jumps `baseKey` to an absolute `dbSent` snapshot instead of applying a relative delta, it MUST check `snapshotMaxId >= rwm`, update `hwm = max(hwm, snapshotMaxId)`, AND increment `epoch += 1`.
     - Read `entry = HGET inflightKey reservationId` (**do NOT execute `HDEL` yet!**). If present, parse `(units, expiresAt, reservedEpoch)`.
     - If `EXISTS baseKey == 0`: if `entry ~= nil`, `HDEL inflightKey reservationId`; return `{ 1, "base_missing_will_hydrate" }` (next send cold-hydrates from MySQL, which already includes this commit).
     - Read `curBase = tonumber(GET baseKey) or 0`, `curEpoch = tonumber(HGET wmKey "epoch") or 0`, `curRwm = tonumber(HGET wmKey "rwm") or 0`, `curHwm = tonumber(HGET wmKey "hwm") or 0`.
     - **Branch A — Entry present AND `reservedEpoch == curEpoch` (normal case: no floor jump during flight):**
       - Atomically execute `HDEL inflightKey reservationId`.
       - If `postCommitMaxRefundId >= curRwm` AND `curBase + units < postCommitDbSent`: jump `SET baseKey postCommitDbSent KEEPTTL`, raise `hwm = max(curHwm, postCommitMaxRefundId)`, `HINCRBY wmKey "epoch" 1`, `EXPIRE wmKey ttl`; return `{ 1, "committed_jump" }`.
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
     - Operates strictly on `baseKey` (NEVER touches `inflightKey`; all 3 keys share `{<tenantId>:<YYYY-MM-DD>}`):
     - If `EXISTS relKey == 1` → return `{ 1, "already_applied" }`.
     - Raise `rwm = max(rwm, refundId)` on `wmKey` (`EXPIRE wmKey ttl`).
     - If `EXISTS baseKey == 0` → `SET relKey 1 EX ttl NX`; return `{ 1, "not_hydrated_guarded_by_rwm" }`.
     - If `(tonumber(HGET wmKey "hwm") or 0) >= refundId` → `SET relKey 1 EX ttl NX`; return `{ 1, "already_in_hwm" }`.
     - Otherwise → `SET relKey 1 EX ttl NX`, `SET baseKey math.max(0, (tonumber(GET baseKey) or 0) - units) KEEPTTL`; return `{ 1, "decremented" }`.
  7. **`LUA_RAISE_QUOTA_FLOOR(baseKey, inflightKey, wmKey, dbSent, snapshotMaxId, ttl=172800, completedReservationId?)` (Reconciler Phase 2 & Branch B Follow-Up):**
     - **Step 1 — Validate snapshot FIRST (before any mutation or `HDEL`):**
       - If `snapshotMaxId < (tonumber(HGET wmKey "rwm") or 0)`: **keep `completedReservationId` intact (do NOT execute `HDEL`)** and return `{ -2, "stale_snapshot" }`.
     - **Step 2 — Snapshot validation (`snapshotMaxId >= rwm`) succeeded:**
       - Prune expired entries in `inflightKey` (`pruneAndSumInflight(inflightKey, redisNowMs)` — NEVER deletes other active entries!).
       - Determine outcome and **atomically execute `HDEL inflightKey completedReservationId` (whenever `completedReservationId` is non-empty) across ALL THREE non-error outcomes below:**
         - **Outcome `hydrated` (`EXISTS baseKey == 0`):** `SET baseKey dbSent EX ttl`, `HSET wmKey "hwm" snapshotMaxId`, `HINCRBY wmKey "epoch" 1`, `EXPIRE wmKey ttl`; if `completedReservationId` non-empty → `HDEL inflightKey completedReservationId`; return `{ 1, "hydrated" }`.
         - **Outcome `raised` (`curBase < dbSent`):** `SET baseKey dbSent KEEPTTL`, raise `hwm = max(curHwm, snapshotMaxId)`, **`HINCRBY wmKey "epoch" 1`**, `EXPIRE wmKey ttl`; if `completedReservationId` non-empty → `HDEL inflightKey completedReservationId`; return `{ 1, "raised" }`.
         - **Outcome `unchanged` (`curBase >= dbSent`):** Leave `baseKey`, `hwm`, and `epoch` untouched (never lowers `baseKey`, never bumps `hwm` or `epoch`), **AND if `completedReservationId` is non-empty → atomically execute `HDEL inflightKey completedReservationId`** (strictly safe because `snapshotMaxId >= rwm` and the snapshot was taken post-commit, so `baseKey >= dbSent` guarantees `baseKey` already reflects the committed transaction!); return `{ 1, "unchanged" }`.
     - *(Reconciler Phase 2 omits `completedReservationId`, so reconciler ticks never delete any active in-flight reservation. Only a Branch B post-commit caller passes its own `completedReservationId`.)*

- **5-Minute `send-quota-reconcile` Job + Redis-Flush Worker Fallback (`RQ-4(2)` + `P2-04`):**
  - **Primary schedule (preserving `RQ-4(2)`):** Repeatable BullMQ cron `*/5 * * * *` on `QUEUE_NAMES.MAINTENANCE` (`send-quota-reconcile`).
  - **Redis-flush fallback (`P2-04`):** Because a Redis flush removes BullMQ repeatable schedules while the worker process stays alive (`KNOWN_LIMITATIONS_AND_RISKS.md:64`), `src/apps/worker.ts` ALSO executes `reconcileSendQuota({ trigger: "startup" })` once on worker startup AND schedules a 5-minute (`300_000 ms`) `setInterval` fallback calling `reconcileSendQuota({ trigger: "fallback_interval" })` (cleared cleanly in `shutdown()`).
  - **Coordination & zero duplicate concurrent work:** Both BullMQ and the worker fallback invoke the exact same `reconcileSendQuota()` function:
    1. Acquires MySQL `system_locks` (`name = 'send_quota_reconcile'`, `FOR UPDATE NOWAIT`). If another runner holds the lock, returns immediately with 0 work.
    2. Tracks `lastCompletedMonotonicMs` (and optional non-authoritative Redis coalescing key `send:quota:reconcile:last_run` with 240s TTL); if `trigger === "fallback_interval"` and a BullMQ-triggered run completed within the last 4 minutes (`240_000 ms`), skips cleanly to avoid redundant work when Redis is healthy.
    3. After a Redis flush: the Redis coalescing key and BullMQ repeatable job are both gone; within `<= 5 minutes` (with zero process restart required), the worker `setInterval` fallback acquires `system_locks`, drains pending refunds, raises `baseKey` floors via `FOR SHARE`, and calls best-effort `ensureSendQuotaRepeatableSchedule()` to restore the BullMQ cron!
  - **Three Phases Inside `reconcileSendQuota()`:**
    1. **Phase 1 — Drain Pending Refunds (`reconciled_at IS NULL`):** Scans up to 500 rows ordered by `id ASC` using `send_quota_refunds_reconciled_at_id_idx (reconciled_at, id)` (zero filesort, `P2-05`). If `quota_day < currentUtcDay`, marks `reconciled_at = NOW(3)` without touching today's Redis keys. If `quota_day === currentUtcDay`, runs `LUA_APPLY_REFUND` using `send:quota:{<row.tenant_id>:<row.quota_day>}:base|wm|rel:cancel:<row.message_id>`, then sets `reconciled_at = NOW(3)`.
    2. **Phase 2 — Undercount Floor Protection (`MAX(baseKey, dbSent)`):** Pages `send_usage_daily` rows for `currentUtcDay`, calls `readQuotaSnapshot(tenantId, currentUtcDay)`, and runs `LUA_RAISE_QUOTA_FLOOR(..., completedReservationId=undefined)` (retries up to 3 times on `stale_snapshot`).
    3. **Phase 3 — Retention Hygiene:** Prunes reconciled refund rows via `DELETE FROM send_quota_refunds WHERE reconciled_at < NOW(3) - INTERVAL 7 DAY LIMIT 1000` (uses `send_quota_refunds_reconciled_at_id_idx`).

- **Core `PQ-2` Invariants (All 14 Invariants Enforced & Verified in Real Integration Suite):**
  1. `baseKey` represents committed quota (`send_usage_daily.sent`).
  2. `inflightKey` represents active temporary reservations (6-minute lease).
  3. Releasing a reservation NEVER decrements committed `baseKey`.
  4. `LUA_RELEASE_QUOTA` ONLY executes `HDEL inflightKey reservationId`.
  5. `LUA_RAISE_QUOTA_FLOOR` handles `completedReservationId` atomically across all 3 valid outcomes (`hydrated`, `raised`, `unchanged`) and leaves it intact on error or `{ -2, "stale_snapshot" }`.
  6. Branch A (`reservedEpoch == curEpoch`) and Branch B (`reservedEpoch < curEpoch` or expired entry) obey the unified Epoch Invariant consistently.
  7. Branch B retains `inflightKey[reservationId]` on `{ -2, "resync_floor" }` until absolute floor resync succeeds.
  8. Refund transactions serialize via an InnoDB `X` lock on `send_usage_daily(tenant_id, day)` BEFORE inserting into `send_quota_refunds`.
  9. All refund writers obey the exact same locking order (`send_messages → send_usage_daily → send_quota_refunds`).
  10. Redis `{ hwm, rwm, epoch }` watermark and MySQL refund ledger remain monotonically consistent.
  11. Stale MySQL snapshots (`snapshotMaxId < rwm`) are rejected (`-2`) and never overwrite newer refunds or cause over-quota undercounting.
  12. Redis loss/flush recovers via `FOR SHARE` cold hydration + 5-minute `send-quota-reconcile` (with worker `setInterval` fallback).
  13. Real Redis integration tests execute the actual Lua scripts against real Redis (NOT mocks).
  14. Real MySQL `8.0.16+` integration tests verify real InnoDB `X`/`FOR SHARE` locking, `MAX(id)` serialization, and `EXPLAIN` plans (NOT mocks).

- **Formal Concurrency Walkthrough (Preserved From Rev.5/Rev.6 — 9 Proven Scenarios):**
  1. *Exact `95 / 100 / reserve 10 / floor raise / MySQL reject / release`:* R1 writes `inflight["res-1"]=10:exp:0`, reconciler raises `base=95, epoch=1`, MySQL rejects R1 (`95+10>100`), `LUA_RELEASE_QUOTA` runs `HDEL inflight "res-1"` → `base` stays `95` (NEVER drops to `85`!), duplicate release is no-op `0`, subsequent R2 (+5) commits to `100`, R3 (+1) gets `429`.
  2. *Branch B deferred atomic `HDEL`:* R1 (`epoch=0`) commits `(dbSent=90, maxRefund=5)` after floor raised `epoch=1` and refund `id=6` advanced `rwm=6`; `LUA_COMMIT_QUOTA` returns `{-2, "resync_floor"}` keeping `"res-1"` intact; failed resync or `stale_snapshot (-2)` keeps `"res-1"` intact (zero undercount gap); valid follow-up `LUA_RAISE_QUOTA_FLOOR(..., completedReservationId="res-1")` atomically `HDEL`s `"res-1"` across `hydrated`, `raised`, or `unchanged` (zero double-count).
  3. *Redis data loss & cold-start hydration:* `EXISTS baseKey == 0` → `readQuotaSnapshot` (`FOR SHARE`) + `LUA_HYDRATE_QUOTA` (`hwm = maxRefundId`, `epoch += 1`).
  4. *Concurrent out-of-order commits (R1+10, R2+5, R3+3):* R2 jumps `base=95, epoch=1`; R1 sees `epoch 0 < 1` & `curBase 95 >= 90` (`already_reflected`, zero double-count); R3 either rolls back (`HDEL` only) or commits (`base=98, epoch=2`).
  5. *Floor raise overlapping already-committed reservation before `LUA_COMMIT_QUOTA`:* `LUA_COMMIT_QUOTA` hits Branch B `curBase >= postCommitDbSent` → `already_reflected`, deletes `resId` without double-counting.
  6. *Any pre-commit rollback:* `LUA_RELEASE_QUOTA` deletes only `resId` from `inflightKey`, leaving `baseKey` intact.
  7. *Duplicate release attempts:* `HDEL` is strictly idempotent (`0` on retries).
  8. *Outage refund overcount recovery + empty restart:* Phase 1 drains pending `send_quota_refunds` BEFORE Phase 2 `MAX` floor; `relKey` + `hwm` prevent double-refunds; `rwm` blocks stale snapshots; out-of-order refunds (`id=6` pending, `id=8` fast-path) both apply accurately.
  9. *Redis restart / stale RDB / tenant & UTC-day isolation:* Stale RDB healed by `LUA_RAISE_QUOTA_FLOOR` without corrupting active `inflightKey`; all keys strictly scoped by `{<tenantId>:<YYYY-MM-DD>}`.

#### C.4.3 Complete 12-Scenario Quota Lifecycle Matrix
| # | Scenario | Quota Reserved? | `send_usage_daily.sent` | Quota Released / Refunded? | Owner & Safeguards |
|---|---|---|---|---|---|
| 1 | Pre-check fails (Zod, MIME/header, `assertCanSend`, domain, `domainId`, trial/sandbox, suppression) | **No** | Unchanged | N/A | Runs before quota. |
| 2 | Quota check exceeds `dailyLimit` (`429` + `Retry-After`) | **No** | Unchanged | N/A | Atomic Lua rejects without increment. |
| 3 | Quota succeeds, `ObjectStorage` `put` fails or hits upload deadline (`P1-02`) | Yes (`inflightKey`) | Unchanged (tx not run) | **Yes, exact once** (`HDEL inflightKey`) | `EmailService` `catch` → `releaseOnce()` + `LUA_RELEASE_QUOTA` (`HDEL`, never touches `baseKey`, immune to floor raises & UTC rollover). |
| 4 | Quota & `ObjectStorage` succeed, MySQL tx rolls back (or guarded quota `UPDATE` rejects) | Yes (`inflightKey`) | Rolled back by InnoDB | **Yes, exact once** (`HDEL inflightKey`) | `EmailService` `catch` → `releaseOnce()` + delete uploaded objects + fenced cleanup of `pending` idempotency (`baseKey` never falsely decremented). |
| 5 | MySQL tx commits `queued`, BullMQ `queue.add`/`addBulk` fails (`UQ-1`) | Yes (moved `inflight → base` via `LUA_COMMIT_QUOTA` / Branch B `LUA_RAISE_QUOTA_FLOOR`) | **Incremented (committed)** | **No (retained)** | Durably accepted; `send-delivery-reconcile` dispatches missing job(s); returns `202`/`207`. |
| 6 | Partial batch (`D2-C`, `RQ-1a/b`): mixed valid/invalid or mid-batch quota exhaustion | **Only for accepted prefix** (`inflightKey`) | Incremented **only for accepted items** (rolled back if pre-commit fail) | Rejected items reserve `0`; pre-commit storage/DB fail releases accepted reservation **once** (`HDEL`) | `LUA_RESERVE_BATCH_QUOTA` atomic prefix; `LUA_COMMIT_QUOTA` (+ Branch B `LUA_RAISE_QUOTA_FLOOR`) post-commit; `releaseOnce()` on pre-commit abort. |
| 7 | Idempotency replay (`single` or `batch`) returns cached `202`/`207` | **No** | Unchanged | N/A | Active lookup short-circuits before quota; concurrent race serialized by atomic `send_idempotency` claim before quota. |
| 8 | Future scheduled message cancelled (`DELETE /v1/emails/:id`, `RQ-2`, §5.2) | Reserved at acceptance | **Decremented atomically in `DELETE` tx** (if same UTC day AND `>= 60s` before `scheduledAt`) | **Yes, exact once** (DB `send_usage_daily` + `send_quota_refunds` + Redis `LUA_APPLY_REFUND` on Hash-Tag `baseKey`/`wmKey`/`relKey` fast-path or 5-min reconciler + fallback); else `quotaRefunded: false` | Single-winner DB conditional `UPDATE` + `UNIQUE (message_id)` + Lua `{tenantId:day}:rel:cancel:<id>` & `{ hwm, rwm }` dedupe. `DELETE` always returns `200` even if Redis is offline. |
| 9 | Worker retries a message (attempts 2–5) | Already reserved | Already counted | **No** | Worker never touches quota. |
| 10 | Recipient suppressed *after* acceptance (worker → `suppressed`) | Already reserved | Already counted | **No** (attempt-based) | Worker never touches quota. |
| 11 | Message permanently fails after 5 attempts, `maxStalledCount`, or policy block in worker | Already reserved | Already counted | **No** (attempt-based) | Worker never touches quota. |
| 12 | Message successfully submitted (`sent`) | Already reserved | Already counted | **No** | Permanent consumption. |

---

### C.5 Concern 5 — Batch Partial Acceptance, Incremental Quota, Upload Deadlines & Recovery (`D2-C`, `RQ-1a`, `RQ-1b`, `P1-02`, `P2-01`, `P2-02`, `P2-09`, `P2-10`)

- **Behavioral guarantee (`D2-C` + `RQ-1`):** A batch of 1–100 messages validates each item independently in original request order, reserves quota atomically and incrementally while quota remains, accepts valid items that fit within quota, rejects invalid or quota-exhausted items without rejecting previously accepted items, never persists rejected items and charges them `0` quota, and returns a consistent `{ summary, results }` envelope for all three outcomes (`202` all accepted, `207 Multi-Status` partially accepted, `207 Multi-Status` zero accepted).
- **Step-by-step execution for `POST /v1/emails/batch` (`N` items, `1 <= N <= 100`):**
  1. **Transport & Auth:** `express.json({ limit: "10mb" })` (`> 10 MiB` → `413 PAYLOAD_TOO_LARGE`, `UQ-5a`) → `apiKeyAuth` → `apiKeyRateLimiter()` (1 request) → `requireStatus("full")` → `requireScope("send_only", "full")`.
  2. **Outer Envelope Validation (`validate({ body: sendBatchEmailSchema })`):** `z.object({ messages: z.array(z.unknown()).min(1).max(100) }).strict()`. Envelope errors reject entire request with `422 VALIDATION_FAILED`.
  3. **Idempotency Read-Only Lookup (if `Idempotency-Key` header provided):**
     - Hash `{ kind: "batch", messages: rawMessages }` using the **single canonical JSON algorithm** (`P2-09`, preserving exact `rawMessages` array order!). All timestamp comparisons use MySQL `NOW(3)`.
     - Active `accepted` (`expires_at > NOW(3)`): hash mismatch → `422 IDEMPOTENCY_KEY_REUSED`; match → replay cached `responseStatus` (`202` or `207`) and `responseBody` (`{ summary, results }`) — **0 duplicate messages, 0 quota, 0 jobs**.
     - Active fresh `pending` (`updated_at > NOW(3) - 60s`): hash mismatch → `422 IDEMPOTENCY_KEY_REUSED`; match → `409 IDEMPOTENCY_IN_PROGRESS`.
     - Legacy `status = 'failed'` (**`IQ-1` Option 1A**): **NEVER reclaim** → immediately return **`422 IDEMPOTENCY_KEY_REUSED`**.
     - Stale `pending` (`status = 'pending' AND updated_at <= NOW(3) - 60s`) OR expired `accepted` (`status = 'accepted' AND expires_at <= NOW(3)`, **`IQ-2` Option 2A**) → continue to Step 4.
  4. **Account-Level Pre-Check:** `tierService.assertCanSend(tenantId, undefined, ctx)` once. Failure rejects whole request (`403`).
  5. **Independent Per-Item Validation (index `0..N-1`, zero DNS/MTA/HTTP calls, batched DB reads, uniform `trim().toLowerCase()` normalization per `P2-10`):**
     - **Pass A — Schema, MIME/Header Validation (`P2-11`) & `scheduledAt` window:** Run `sendEmailSchema.safeParse(messages[i])` + `now < scheduledAt <= now + 30d` independently for each `i`. Failing items record `{ index: i, status: "rejected", httpStatus: 422, error: { code: "VALIDATION_FAILED", message, details } }` (localized via `ctx.locale`).
     - **Pass B — Batched DB lookups across schema-valid items only:** Normalize all recipient emails via `normalizeEmailAddress(e) = e.trim().toLowerCase()`; batch distinct `fromDomain` lookups (`findDomainByNameForTenant` + hardened `isSendable`), 1 `findVerifiedRecipients(tenantId, unionOfNormalizedRecipients)` query if trial/sandbox, and 1 `findActiveSuppressedEmails(tenantId, unionOfNormalizedRecipients)` query. Infrastructure DB errors fail closed (`500`/`503`).
     - **Pass C — Evaluate Requirement 4 check order independently per schema-valid item `i` (preserving original order):**
       1. Domain owned & `isSendable` → else `403 SEND_DOMAIN_NOT_VERIFIED` (`details: { fromDomain }`).
       2. `ctx.actor.domainId` matches `domain.id` → else `403 DOMAIN_LOCKED` (`details: { configuredDomainId, fromDomain }`).
       3. Trial/sandbox verified check across normalized `to ∪ cc ∪ bcc` → else `403 UNVERIFIED_RECIPIENT_TRIAL` (`details: { recipient, recipients }`).
       4. Active suppression check across normalized `to ∪ cc ∪ bcc` → else `422 RECIPIENT_SUPPRESSED` (`details: { recipient, recipients }`).
       - Surviving items form `candidates[]` in ascending original `index` order, each with `uniqueRecipientCount_i = |uniqueNormalized(to_i ∪ cc_i ∪ bcc_i)|`.
  6. **Zero-Candidates Short Circuit (`RQ-1b`):** If `candidates.length === 0`, return **`207 Multi-Status`** immediately (0 quota, 0 storage, 0 DB, 0 idempotency).
  7. **Atomic Idempotency Acquire (`pending`) + Heartbeat Start (`PQ-1` Option A, `IQ-1` 1A, `IQ-2` 2A) for `candidates.length >= 1`:**
     - Pre-generate unique UUIDv4 `messageId` for each candidate; set `ownershipToken = candidates[0].messageId`.
     - If keyed: run `acquirePendingIdempotency(...)` (atomic `INSERT` or exact 2-path atomic conditional `UPDATE` using MySQL `NOW(3)`). Start 20-second token-fenced heartbeat timer (with race-free stop+await handle per `P2-02`, cleared in `finally`).
  8. **Atomic Incremental Quota Reservation (`RQ-1a` + `P1-04` Hash-Tag Keys):**
     - Execute `LUA_RESERVE_BATCH_QUOTA(baseKey, inflightKey, wmKey, reservationId, limit, 360000, 172800, cost_0..cost_{k-1})` (hydrating first via `readQuotaSnapshot` + `LUA_HYDRATE_QUOTA` if `EXISTS baseKey == 0`).
     - Accepts prefix in exact original request order; remaining candidates marked `rejected` with `429 DAILY_LIMIT_EXCEEDED` and response sets `Retry-After`.
     - **If `acceptedCount === 0` (`RQ-1b`):** Stop+await heartbeat, fenced-delete `pending` idempotency (`WHERE status='pending' AND message_id = ownershipToken`), return **`207 Multi-Status`** + `Retry-After` (NO `accepted` idempotency row).
     - Redis outage in production → stop+await heartbeat, fenced cleanup + fail closed `503 SERVICE_UNAVAILABLE` (`UQ-4b`).
  9. **Bounded ObjectStorage Encryption & Upload (Accepted Items Only, Pre-Commit — `P1-02`):**
     - **Storage size enforcement (`P1-02`):** Verify each message's serialized payload `<= 8 MiB` (`SEND_MAX_SINGLE_PAYLOAD_BYTES`) and total batch storage bytes `<= 16 MiB` (`SEND_MAX_BATCH_PAYLOAD_BYTES`) before upload (independent of Express's `10 MiB` JSON cap).
     - **Bounded upload deadline & real `AbortSignal` (`P1-02`):** Create `uploadAbortController` linked to a hard **120-second** batch deadline (`SEND_UPLOAD_BATCH_TIMEOUT_MS = 120_000`; single-message endpoint uses **60 seconds**, `SEND_UPLOAD_SINGLE_TIMEOUT_MS = 60_000`), passing `AbortSignal.any([uploadAbortController.signal, AbortSignal.timeout(Math.min(60_000, remainingBatchBudgetMs))])` directly into `ObjectStorage.put(..., { signal })` (bounded concurrency `10`). Protects requests identically **with or without `Idempotency-Key`**.
     - If ANY upload fails, hits its deadline, or heartbeat reports confirmed ownership loss / sustained DB error `>= 50s`: `uploadAbortController.abort()` immediately cancels underlying SDK/fs requests, stop+await heartbeat, best-effort delete all completed keys, `releaseOnce()` (`LUA_RELEASE_QUOTA` `HDEL inflightKey`), run fenced cleanup (`WHERE status='pending' AND message_id = ownershipToken`), and return `503 SERVICE_UNAVAILABLE` (or `409`/`202`/`207` on ownership loss).
  10. **Heartbeat Stop+Await Handoff (`P2-02`), Atomic MySQL Commit (Acceptance Point, `UQ-1`, `P2-01`) & Post-Commit `LUA_COMMIT_QUOTA`:**
      - **Before entering MySQL tx (`P2-02`):** Stop scheduling new idempotency heartbeats (`clearInterval`) and `await inFlightHeartbeatPromise` so no heartbeat query can race with finalization!
      - Lock order: `send_idempotency` → `send_messages` → `send_usage_daily`.
      - If keyed: **authoritative fenced finalization (`P2-01` + `P2-02`)**:
        ```sql
        UPDATE send_idempotency
        SET status          = 'accepted',
            message_id      = ?,
            response_status = ?,
            response_body   = ?,
            updated_at      = NOW(3),
            expires_at      = TIMESTAMPADD(HOUR, 24, NOW(3))
        WHERE tenant_id = ?
          AND idempotency_key = ?
          AND status = 'pending'
          AND message_id = ?
        ```
        *(Anchors 24-hour expiration atomically to successful acceptance per `P2-01`!)* If `affectedRows === 0` → throw `IDEMPOTENCY_OWNERSHIP_LOST` to roll back tx!
      - Bulk-insert `accepted[]` rows into `send_messages` (`status = 'queued'`, `ip_id = null`, `created_at = batchNow`).
      - Guarded `INSERT IGNORE` + `UPDATE send_usage_daily SET sent = sent + ? WHERE tenant_id = ? AND day = ? AND sent + ? <= ?`. If `affectedRows === 0` → roll back tx, release `inflightKey` via `LUA_RELEASE_QUOTA`, delete staged objects, return `429` + `Retry-After`.
      - Inside same tx (holding `X` lock on `send_usage_daily`), read `(postCommitDbSent, postCommitMaxRefundId)` and commit tx.
      - Immediately post-commit: run best-effort `LUA_COMMIT_QUOTA(baseKey, inflightKey, wmKey, reservationId, postCommitDbSent, postCommitMaxRefundId)` (if Branch B returns `{ -2, "resync_floor" }`, `reservationId` stays intact and caller executes `readQuotaSnapshot` + `LUA_RAISE_QUOTA_FLOOR(..., completedReservationId=reservationId)`).
      - On any DB tx rollback: InnoDB rolls back everything, best-effort delete uploaded keys, `releaseOnce()` (`HDEL inflightKey`), run fenced cleanup (`WHERE status='pending' AND message_id = ownershipToken`), rethrow.
  11. **Post-Commit Enqueue (`queue.addBulk` with `removeOnFail: false`, `UQ-1`, `P2-08`):** Enqueue all `accepted[]` items (`{ messageId }`, `jobId = messageId`, `delay`, `attempts: 5`, exponential backoff, `removeOnFail: false`). Partial/total enqueue failure retains committed messages & quota, logs/alerts, returns `202` or `207` (+ `Retry-After`), recovered by `send-delivery-reconcile`.

---

### C.6 Hardening §5.1 — `PQ-1` Option A, `IQ-1` Option 1A, `IQ-2` Option 2A, `Option 3-A`, Plus Rev.7 Corrections (`P1-02`, `P2-01`, `P2-02`, `P2-12`)

#### C.6.1 Zero-Schema-Change Ownership, Exact Two Approved Reclaim Paths, Acceptance-Anchored 24h Expiration (`P2-01`) & Race-Free Heartbeat Handoff (`P2-02`)
- **Zero schema changes to `send_idempotency` (`PQ-1` Option A):** Reuse existing `send_idempotency.message_id CHAR(36) NOT NULL` (unique UUID ownership token) and `send_idempotency.updated_at DATETIME(3) NOT NULL` (20-second heartbeat timestamp). **Do NOT add `claim_token`, `lease_until`, or any equivalent ownership/lease columns.** *(Distinct from `UQ-2`'s worker message claim on `send_messages.claim_token`/`claimed_until`.)*
- **Verified Schema Compatibility (`prisma/schema/send.prisma:27-44`):** No FK or `UNIQUE` index on `message_id`; only `UNIQUE (tenant_id, idempotency_key)` and `FK tenant_id -> tenants(id) ON DELETE CASCADE`. **ALL** `send_idempotency` timestamp writes, heartbeats, expiration checks, and stale-threshold comparisons MUST execute via parameterized raw SQL using **MySQL `NOW(3)` exclusively** (never Prisma `@updatedAt`).
- **Clear Distinction Between Two Timeouts (`P2-01`):**
  1. **60-second `pending` heartbeat staleness timeout:** Governed exclusively by `status = 'pending' AND updated_at <= TIMESTAMPADD(SECOND, -60, NOW(3))` (protects against crashed/wedged in-flight requests).
  2. **24-hour `accepted` expiration window (anchored to successful acceptance, `P2-01`):** Governed exclusively by `status = 'accepted' AND expires_at <= NOW(3)`, where `expires_at` is atomically set to `TIMESTAMPADD(HOUR, 24, NOW(3))` **inside the successful acceptance/finalization transaction** (initial `pending` `expires_at = TIMESTAMPADD(HOUR, 24, NOW(3))` serves only as a valid non-null column value while `pending`).
- **Confirmed `IQ-1` (Option 1A — Never Reclaim `status = 'failed'`):**
  - Never reclaim an existing `send_idempotency` record with `status = 'failed'`. Any request reusing a key tied to a legacy `failed` record strictly receives **`422 IDEMPOTENCY_KEY_REUSED`**. Rationale: legacy failed attempts may have ambiguous prior queue/sending side effects that the schema cannot rule out.
- **Confirmed Atomic Acquisition & Exact Two Approved Reclaim Paths (`PQ-1` Option A + `IQ-2` Option 2A; No Delete-Then-Insert):**
  - If lookup sees no existing row: execute atomic `INSERT INTO send_idempotency (id, tenant_id, idempotency_key, request_hash, message_id, status, created_at, updated_at, expires_at) VALUES (?, ?, ?, ?, ?, 'pending', NOW(3), NOW(3), TIMESTAMPADD(HOUR, 24, NOW(3)))`.
  - If lookup sees a reclaimable row OR `INSERT` hits `P2002`: execute **one single atomic InnoDB-locked conditional `UPDATE`** containing **strictly the TWO approved reclaim paths** (`status = 'failed'` is NEVER reclaimable):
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
  - InnoDB serializes concurrent writers on `UNIQUE (tenant_id, idempotency_key)`: **only one** concurrent request wins (`affectedRows === 1`, fresh UUID in `message_id`, updated `request_hash`); losing contenders receive `affectedRows === 0`, re-read via `NOW(3)`, and follow existing conflict/replay rules (`status = 'failed'` → `422`, active `accepted` → replay or `422` hash mismatch, active fresh `pending` → `409` or `422` hash mismatch).
- **Approved 20-Second Token-Fenced Heartbeat & Race-Free Finalization Handoff (`PQ-1` Option A + `P2-02`):**
  - Runs every **20 seconds** (`IDEMPOTENCY_HEARTBEAT_MS = 20_000`, `.unref()`ed) while uploading payloads (single max `60s`, batch max `120s`):
    ```sql
    UPDATE send_idempotency
    SET updated_at = NOW(3)
    WHERE tenant_id = ? AND idempotency_key = ? AND status = 'pending' AND message_id = ?
    ```
  - **Race-free handoff protocol (`P2-02`, strictly for idempotency — NOT a Worker heartbeat):**
    1. Maintain `heartbeatStopped = false`, `inFlightHeartbeat: Promise<void> | null = null`, `lastSuccessfulBeatMs = performance.now()`, and `confirmedOwnershipLost = false`.
    2. Distinguish transient DB errors (log warning; only abort uploads if `performance.now() - lastSuccessfulBeatMs >= 50_000`) from confirmed ownership loss (`affectedRows === 0` observed *while* `heartbeatStopped === false` → set `confirmedOwnershipLost = true`, abort uploads).
    3. **Before starting the acceptance DB transaction:** Set `heartbeatStopped = true`, `clearInterval(timer)`, and `await (inFlightHeartbeat ?? Promise.resolve())`! This guarantees NO heartbeat SQL statement can execute concurrently with or after the `pending → accepted` transition (eliminating false `affectedRows === 0` errors on heartbeats after acceptance).
    4. **Authoritative ownership decision:** Inside the acceptance DB transaction (first statement), execute the token-fenced finalization `UPDATE` setting `status = 'accepted', message_id = ?, response_status = ?, response_body = ?, updated_at = NOW(3), expires_at = TIMESTAMPADD(HOUR, 24, NOW(3)) WHERE tenant_id = ? AND idempotency_key = ? AND status = 'pending' AND message_id = ?`. `affectedRows === 1` is the sole authoritative proof of ownership; `affectedRows === 0` rolls back the entire transaction cleanly.
    5. **Pre-commit error cleanup (`!committed` only):** Runs ONLY after `stopAndAwaitHeartbeat()` completes, executing `DELETE FROM send_idempotency WHERE tenant_id = ? AND idempotency_key = ? AND status = 'pending' AND message_id = ?` (an old owner that lost ownership matches `0` rows and cannot delete the newer owner's row).
- **ObjectStorage Protection & Orphan Cleanup Independent of `send_idempotency` (`P1-02`):**
  - Per-attempt UUIDv4 `messageId`s guarantee strictly disjoint paths (`send-payloads/<tenantId>/<msgId>.enc`).
  - **Active uploads are NEVER protected by querying `send_idempotency`**, because requests sent without an `Idempotency-Key` have NO `send_idempotency` row! Instead, ALL requests (keyed and unkeyed alike) are protected identically by:
    1. Enforced hard upload deadlines with real `AbortSignal` (`60s` single / `120s` batch, aborting underlying AWS SDK v3 `PutObjectCommand` or Node `fs.writeFile` temp-file writes).
    2. Atomic object visibility (single-shot S3 `PutObject` is atomic; `localStorage` writes `.tmp.<uuid>` then atomically renames and deletes `.tmp` on abort; S3 bucket lifecycle rule `AbortIncompleteMultipartUpload: DaysAfterInitiation = 1` + `AbortMultipartUploadCommand` if multipart is ever used).
    3. Synchronous best-effort `Promise.allSettled` delete of completed keys on pre-commit abort/rollback.
    4. Daily `send-payload-orphan-cleanup` using a **60-minute grace period** (`SEND_ORPHAN_CLEANUP_GRACE_MS = 3_600_000`, upgraded from 15m) + 35-day S3 lifecycle cap.
  - **Honest timing analysis (`P1-02`):** The 60-minute grace window alone does NOT mathematically eliminate every theoretical race (e.g., severe storage-node clock skew or an SDK bug ignoring `AbortSignal`). Safety depends on the combined invariants: verified SDK `AbortSignal` cancellation + bounded `60s`/`120s` upload deadlines + bounded MySQL tx duration + NTP-synchronized clocks (`LastModified` skew << `58 min` headroom) + S3 incomplete-multipart lifecycle cleanup.

#### C.6.2 Documented Behavioral Risks for Expired `accepted` Reclaim (`IQ-2` Option 2A — Explicitly NOT Duplicate-Safe / NOT Exactly-Once)
Under confirmed **`IQ-2` Option 2A**, idempotency deduplication is strictly bounded to the **24-hour window from successful acceptance** (`expires_at > NOW(3)`). After 24 hours, reusing the same `Idempotency-Key` inline-reclaims the expired `accepted` record as a **brand-new send** — **this behavior is explicitly NOT Duplicate-Safe and NOT Exactly-Once** beyond 24 hours (and no hidden safeguard contradicting Option 2A is introduced). A retry after 24 hours may create a second `send_messages` row, consume new quota, and replace the cached idempotency response even while the original message is still queued or scheduled. All 8 operational cases apply:
1. **Original message remains `queued` after 24 hours:** Reclaiming the expired `accepted` key creates a second independent `send_messages` row (distinct UUID, disjoint `ObjectStorage` key; partitioned `send_messages` has a non-unique index on `(tenant_id, idempotency_key)`).
2. **Original message is scheduled to execute `> 24` hours after acceptance under `D3`:** A message scheduled up to 30 days ahead is still `queued` with an active payload and delayed BullMQ job when its 24h `send_idempotency` record expires.
3. **Client retries after 24 hours before the original message is delivered:** Treated as a fresh submission rather than a replay of the original message.
4. **Both original and new messages may eventually be sent:** Original `send_messages` row, payload, and BullMQ job stay untouched while the reclaimed request creates a brand-new message and job.
5. **The new attempt consumes quota independently:** Runs full quota check and increments `send_usage_daily.sent` + Redis quota independently of the original accepted message.
6. **The idempotency cached response and ownership token are replaced:** Atomic conditional `UPDATE` replaces `request_hash`, writes a fresh UUID ownership token into `message_id`, clears `response_status`/`response_body` while `pending`, and on commit overwrites the cached `accepted` response and `expires_at` (`NOW(3) + 24h`).
7. **Concurrent requests attempt to reclaim the same expired `accepted` record:** Serialize on InnoDB's `UNIQUE (tenant_id, idempotency_key)`.
8. **Single ownership winner + existing conflict/replay behavior for all contenders:** Only **one** concurrent request acquires ownership (`affectedRows === 1`); all contenders get `affectedRows === 0`, re-read via `NOW(3)`, and follow existing conflict/replay behavior (`409 IDEMPOTENCY_IN_PROGRESS`, `422 IDEMPOTENCY_KEY_REUSED` on hash mismatch, or cached `202`/`207` replay if winner already committed).

#### C.6.3 Confirmed 30-Day Retention Scope (`Option 3-A`) & Read-Only `send_idempotency` Growth Monitoring (`P2-12`)
- **Approved decision (`Option 3-A`):** The 30-day retention/scheduling period refers strictly to **`send_messages`** (BRD §28 and `D3`). **NO** 30-day retention policy and **NO** `send_idempotency` background purge job are added (`Option 3-B` is not implemented). Expired `accepted` rows remain eligible for inline atomic reclaim after 24 hours (`IQ-2` Option 2A).
- **Retention consequence & growth monitoring (`P2-12` — strictly read-only, zero deletions):** Because unique keys that are never reused remain in `send_idempotency` indefinitely under `Option 3-A`, table size grows linearly with unique `Idempotency-Key` volume. To ensure operational visibility without violating `Option 3-A`:
  - Daily maintenance telemetry (`send-payload-orphan-cleanup` daily `02:30 UTC` tick) runs a read-only `INFORMATION_SCHEMA.TABLES` query (`TABLE_ROWS`, `DATA_LENGTH`, `INDEX_LENGTH`) plus `SELECT COUNT(*) AS expiredCount FROM send_idempotency WHERE expires_at <= NOW(3)` (or sampled/bounded estimate if table exceeds threshold), logging structured metric `send_idempotency_table_stats` (`{ totalRows, expiredRows, dataBytes, indexBytes, totalBytes, dailyDeltaRows, dailyDeltaBytes }`).
  - Emits a monitoring review alert via `alert-sink.ts` (`send_idempotency_growth_review_needed`) if proposed operational review thresholds are exceeded (`totalRows > 1_000_000` OR `totalBytes > 1 GiB` OR sustained growth `> 100 MiB/day`), signaling operators to consider a future explicitly-approved retention/archival decision. **Never deletes or modifies any `send_idempotency` row.**

---

## D. End-to-End Lifecycle

1. **Ingress (`POST /v1/emails` or `POST /v1/emails/batch`):**
   - `express.json({ limit: "10mb" })` (`> 10 MiB` → `413 PAYLOAD_TOO_LARGE`) → `apiKeyAuth` (60s Redis cache per `UQ-6c`; JWT rejected `401`) → `apiKeyRateLimiter()` (`429` + `Retry-After: 1`; fails closed `503`) → `requireStatus("full")` → `requireScope("send_only", "full")` → `validate({ body })` (incl. `P2-11` MIME/header checks on single).
2. **Idempotency Fast-Path (`PQ-1` Option A + `IQ-1` 1A + `IQ-2` 2A + `P2-09`):** Compute canonical JSON SHA-256 fingerprint (`P2-09`); lookup `send_idempotency` using MySQL `NOW(3)`: active `accepted` (`expires_at > NOW(3)`) → replay cached `202`/`207` (or `422` hash mismatch); active fresh `pending` (`updated_at > NOW(3) - 60s`) → `409 IDEMPOTENCY_IN_PROGRESS` (or `422` hash mismatch); legacy `status = 'failed'` (`IQ-1` Option 1A) → immediately reject **`422 IDEMPOTENCY_KEY_REUSED`**; stale `pending` (`updated_at <= NOW(3) - 60s`) OR expired `accepted` (`expires_at <= NOW(3)`, `IQ-2` Option 2A) → fall through for atomic conditional reclaim.
3. **Pre-Flight Checks (Zero DNS/MTA/HTTP Calls, `P2-10` Normalization):**
   - Normalize all recipients via `trim().toLowerCase()`.
   - Single: `scheduledAt` `(now, now+30d]` → `assertCanSend` → tenant domain + hardened `isSendable()` (`UQ-6b`, fail-closed) → `ctx.actor.domainId` lock → trial/sandbox verified check across normalized `to ∪ cc ∪ bcc` → active suppression check naming address(es).
   - Batch (`D2-C`, `RQ-1`): `assertCanSend` once → independent per-item schema (`P2-11`) + `scheduledAt` + batched domain/verified/suppression checks → partition into ordered `candidates[]` and `rejectedByIndex[]`; if `candidates.length === 0`, return `207 Multi-Status` immediately (0 quota, 0 idempotency).
4. **Atomic Idempotency Claim + Heartbeat (`PQ-1` Option A, `IQ-1` 1A, `IQ-2` 2A) & Quota Reservation (LAST, `P1-04` Hash Tags):**
   - Atomically acquire/reclaim `send_idempotency` via exact two reclaim paths (`pending`, fresh UUID token in `message_id`, updated `request_hash`, `updated_at = NOW(3)`) and start 20s token-fenced heartbeat (`NOW(3)`).
   - Reserve unique normalized recipient quota (`UQ-6a`, `P2-10`) into Hash-Tagged Redis `inflightKey` (`send:quota:{<tenantId>:<day>}:inflight`) via `LUA_RESERVE_QUOTA` / `LUA_RESERVE_BATCH_QUOTA` with `FOR SHARE` cold-start hydration (`readQuotaSnapshot` + `LUA_HYDRATE_QUOTA`; fail closed `503` on Redis outage in production, `UQ-4b`).
   - If batch `acceptedCount === 0`: stop+await heartbeat, fenced-delete `pending` idempotency, return `207 Multi-Status` + `Retry-After` (`RQ-1b`).
5. **Bounded Encrypted Payload Staging (`D1-A`, `UQ-5b`, `P1-02`):**
   - Enforce storage size caps (`<= 8 MiB` single, `<= 16 MiB` batch) and hard upload deadlines (`60s` single, `120s` batch) passing real `AbortSignal` into `ObjectStorage.put` (atomic `PutObject` / temp+rename; protects keyed and unkeyed requests identically).
   - Upload failure, deadline timeout, or heartbeat loss aborts via `AbortController`, stops+awaits heartbeat, deletes staged keys, releases `inflightKey` via `LUA_RELEASE_QUOTA`, and runs fenced cleanup of `pending` idempotency.
6. **Heartbeat Handoff (`P2-02`), Atomic DB Commit (`UQ-1`, `P2-01`) & Post-Commit `LUA_COMMIT_QUOTA`:**
   - Stop scheduling new heartbeats and `await inFlightHeartbeatPromise` BEFORE starting MySQL tx (`P2-02`).
   - 1 transaction (lock order `send_idempotency` → `send_messages` → `send_usage_daily`): authoritative fenced `send_idempotency` (`pending → accepted`, `expires_at = TIMESTAMPADD(HOUR, 24, NOW(3))` per `P2-01`, `updated_at = NOW(3)`, `message_id`, `responseStatus`, `responseBody`) + insert `send_messages` (`status='queued'`, `ip_id=null`) + guarded `send_usage_daily.sent += units` (`<= dailyLimit`) + read `(postCommitDbSent, postCommitMaxRefundId)` while holding `X` lock.
   - Immediately post-commit: call best-effort `LUA_COMMIT_QUOTA` (if Branch B returns `{ -2, "resync_floor" }`, keeps `inflightKey[reservationId]` intact and runs follow-up `readQuotaSnapshot` + `LUA_RAISE_QUOTA_FLOOR(..., completedReservationId=reservationId)`).
   - Rollback deletes staged objects, calls `LUA_RELEASE_QUOTA`, and runs fenced cleanup of `pending` idempotency.
7. **Post-Commit Dispatch & Recovery (`UQ-1`, `P2-08`):**
   - Enqueue `{ messageId }` with `jobId = messageId`, `delay = scheduledAt ? max(0, scheduledAt - now) : 0`, `attempts = 5`, exponential backoff, **`removeOnFail: false`**.
   - Post-commit enqueue failures retain DB rows & quota, log/alert, return `202`/`207`, recovered by cursor-paginated `send-delivery-reconcile`.
8. **Scheduled Wait & Cancellation (`DELETE /v1/emails/:id`, `UQ-4a`, `RQ-2`, §5.2, `PQ-2`, `P1-03`, `P1-04`, `P2-10`):**
   - Payload stays in `ObjectStorage` up to 30 days (protected while `queued`/`sending`; 35-day S3 lifecycle safety cap).
   - `DELETE` (`full` scope, `full` status): tenant lookup (`404` cross-tenant) → authoritative MySQL tx (`dbNow = NOW(3)`): atomic `UPDATE send_messages SET status='cancelled' WHERE ... AND status='queued' AND scheduled_at IS NOT NULL AND scheduled_at > dbNow` (`0` rows → `409 EMAIL_NOT_CANCELLABLE`, 0 payload deletion); if same UTC day AND `scheduledAt - dbNow >= 60_000` (no daily cap), compute normalized `refundUnits`, decrement `send_usage_daily.sent` (`X` lock) + insert `send_quota_refunds` (`UNIQUE (message_id)`).
   - Post-commit best-effort Redis `LUA_APPLY_REFUND` using Hash-Tagged `send:quota:{<tenantId>:<quotaDay>}:base|wm|rel:cancel:<messageId>` + BullMQ `getJob(id)?.remove()` + payload delete (only because `affectedRows === 1`). Redis outage NEVER fails or reverses `DELETE` (`200 OK`, `quotaSyncStatus: "pending_reconciliation"`, reconciled by 5-min `send-quota-reconcile` + fallback).
9. **Worker Bounded Execution, Claim, Re-Check, Submit & Fenced Cleanup (`send-delivery`, `UQ-2`, `UQ-3`, `RQ-3`, `P1-01`, `P1-03`, `P2-03`):**
   - Capture `claimMonotonicStartMs = performance.now()` before TX-1; atomic DB claim `queued → sending` (`claim_token`, `claimed_until = NOW(3) + 300s`).
   - Outside DB tx (no Worker heartbeat; bounded deadlines): preflight fresh DB re-checks (`<= 30s` total, normalized suppression check) → `ObjectStorage.get(key, { signal })` (`<= 30s`) → `decryptBuffer()` → **mandatory gate `remainingLeaseMs() >= 90_000`** → `mailServer.submit({ messageId, ... }, { signal })` (`<= 60s`).
   - Token-fenced TX-2 (`WHERE ... status='sending' AND claim_token = ?`): **payload deleted ONLY if `affectedRows === 1` (`P1-03`)** on `sent`, `suppressed`, `failed`; transient retries release `sending → queued` keeping payload intact; `outcome_unknown` (including submit timeout/abort) probes `getSubmissionStatus` (`<= 15s` if `remainingLeaseMs() >= 20_000`) and preserves `UQ-3` At-Least-Once semantics.
10. **Inspection & Maintenance:**
    - `GET /v1/emails/:id` (`full` scope, `read-only` status): tenant-scoped `send_messages` (`404` cross-tenant, exposing `"sending"` and non-monotonic `"sending" → "queued"` transitions) + `send_events` ordered `occurred_at ASC, id ASC`.
    - `send-delivery-reconcile` (1-min cron + 60s worker interval, cursor-paginated, `system_locks`), `send-quota-reconcile` (5-min cron + 5-min worker startup/interval fallback, `system_locks`, `P2-04`), `send-payload-orphan-cleanup` (daily `02:30 UTC`, **60-minute** grace window independent of `send_idempotency`, `P1-02`, plus daily read-only `send_idempotency` growth telemetry `P2-12`). **No `send_idempotency` purge job (`Option 3-A`).**

---

## E. Database and Schema Changes

> **Stage 1 / Stage 2 Compliance Notice & MySQL Minimum Version (`P1-05`):**
> - **Minimum Supported Database Version:** **MySQL `8.0.16+`** (required because MySQL `< 8.0.16` parses and silently ignores `CHECK` constraints!).
> - No migrations, seeds, DB deployments, or `prisma generate` are executed by the agent. In Stage 2, only Prisma schemas, the migration SQL file, and `prisma/README.md` are prepared. The operator must execute `npm run db:migrate` and `npm run db:generate` against MySQL `8.0.16+`, and the real integration suite MUST verify `INFORMATION_SCHEMA.TABLE_CONSTRAINTS.ENFORCED = 'YES'` plus negative-write rejection (`ER_CHECK_CONSTRAINT_VIOLATED`).

### E.1 Classification of Every Schema Element
| Model / SQL Element | Classification | Authority / Justification |
|---|---|---|
| `send_messages` 16 base columns, 9 base statuses, monthly `RANGE COLUMNS (created_at)` partitioning, `PRIMARY KEY (id, created_at)`, **zero FKs** | **Required by Schema Lessons + Task Req 2** | Schema Lessons lines 4322–4384; MySQL 8 partitioning rules. **No `delivery_attempts` column** (`RQ-3` rejected). **No refund columns** (`PQ-2`). |
| `send_messages.status` adds `'sending'` + `claim_token CHAR(36) NULL` + `claimed_until DATETIME(3) NULL` | **Confirmed by User (`UQ-2`) — Schema Lessons Update** | DB-authoritative **worker message claim**; `sending` publicly exposed on `GET /v1/emails/:id`. Requires updating Schema Lessons documentation. |
| `send_messages` secondary indexes `(id)`, `(tenant_id, id)`, `(tenant_id, created_at)`, `(tenant_id, status, created_at)`, `(tenant_id, idempotency_key)`, `(status, created_at, id)` | **Proposed Engineering Indexes (`P2-08` updated)** | Fast `GET`/`DELETE`, worker reload, and deterministic `(created_at, id)` cursor-paginated `send-delivery-reconcile`. |
| `send_events` 6 columns (`BIGINT AUTO_INCREMENT` PK, 8-value `type`, `hard\|soft` `bounce_type`), no SQL FK to partitioned `send_messages`, `send_events_bounce_type_chk`, index `(message_id, occurred_at, id)` | **Required by Schema Lessons + Task Req 2** | Schema Lessons lines 4406–4439; CHECK `(type = 'bounced') = (bounce_type IS NOT NULL)` (enforced on MySQL `8.0.16+`). |
| `SendEvent` in `PLATFORM_GLOBAL_MODELS` (`src/core/db/tenant-scope.ts`) | **Required by Task Req 2** | No `tenant_id` column; always reached via tenant-scoped `send_messages`. |
| `suppressions` 8 columns, `active_email` `VIRTUAL` generated column (`IF(removed_at IS NULL, email, NULL)`), `UNIQUE (tenant_id, active_email)`, FKs `tenants(id) CASCADE` & `users(id) SET NULL`, plus both BR-18 CHECKs (`D6-A`) | **Required by Schema Lessons + Task Req 2 + Confirmed `D6-A`** | `activeEmail` mapped nullable read-only in Prisma; neither CHECK references `removed_by` (MySQL `SET NULL` FK rule); enforced on MySQL `8.0.16+`. |
| `send_usage_daily` 6 exact Schema Lessons columns (`tenant_id`, `day DATE`, `sent`, `delivered`, `bounced`, `complained`), `PRIMARY KEY (tenant_id, day)`, `FK tenants(id) CASCADE`, non-negative CHECKs | **Required by Schema Lessons + Confirmed `UQ-4(b)` & `RQ-4(1)`** | Durable DB-backed accepted-recipient quota counter; **zero extra columns**; tenant-scoped (NOT in `PLATFORM_GLOBAL_MODELS`); CHECKs enforced on MySQL `8.0.16+`. |
| `send_quota_refunds` (**non-partitioned**, 7 columns: `id BIGINT AUTO_INCREMENT PK`, `message_id CHAR(36) NOT NULL UNIQUE`, `tenant_id CHAR(36) NOT NULL FK -> tenants(id) CASCADE`, `quota_day DATE NOT NULL`, `units INT UNSIGNED NOT NULL`, `CHECK (units > 0)`, `created_at DATETIME(3) NOT NULL`, `reconciled_at DATETIME(3) NULL`; **indexes `(reconciled_at, id)` [`P2-05`] and `(tenant_id, quota_day, id)`**) | **Approved by User (`PQ-2` Option A); Index `(reconciled_at, id)` Proposed (`P2-05`)** | Durable at-most-once cancellation-refund ledger enabling concurrency-safe Redis reconciliation without modifying `send_usage_daily` or `send_messages`. `(reconciled_at, id)` eliminates filesort on Phase 1 `WHERE reconciled_at IS NULL ORDER BY id ASC LIMIT 500` and supports Phase 3 pruning (`EXPLAIN`-verified). Tenant-scoped. |
| `send_idempotency` (existing table — **ZERO schema changes**) | **Confirmed by User (`PQ-1` Option A)** | Reuses existing `message_id CHAR(36) NOT NULL` (ownership token) and `updated_at DATETIME(3) NOT NULL` (20s heartbeat via MySQL `NOW(3)`). No `claim_token`/`lease_until` columns added. |
| Inverse relations on `prisma/schema/identity.prisma`: `Tenant.suppressions`, `Tenant.sendUsageDaily`, `Tenant.sendQuotaRefunds`, `User.removedSuppressions` | **Required by Prisma FKs** | Mirrors real SQL FKs only (`send_messages`/`send_events` have no FKs). |
| Explicit `DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci` on all new tables | **Project Convention** | Documented in `prisma/README.md`. |

### E.2 Hand-Written SQL Parts (Documented in `prisma/README.md` — MySQL `8.0.16+` Required)
1. `send_messages`: composite `PRIMARY KEY (id, created_at)`, zero FKs, `PARTITION BY RANGE COLUMNS (created_at)` with monthly partitions `p2026_11`..`p2027_12` + `p_max VALUES LESS THAN (MAXVALUE)` (**no** `delivery_attempts` column/CHECK and **no** refund columns), index `(status, created_at, id)`.
2. `send_events`: `CONSTRAINT send_events_bounce_type_chk CHECK ((type = 'bounced') = (bounce_type IS NOT NULL))`.
3. `suppressions`: `active_email VARCHAR(320) GENERATED ALWAYS AS (IF(removed_at IS NULL, email, NULL)) VIRTUAL`, `UNIQUE INDEX suppressions_tenant_id_active_email_uq (tenant_id, active_email)`, `CONSTRAINT suppressions_no_remove_complaint_chk CHECK (reason <> 'complaint' OR removed_at IS NULL)`, `CONSTRAINT suppressions_removed_reason_chk CHECK ((removed_at IS NULL) = (removed_reason IS NULL))` + read-only Prisma field warning.
4. `send_usage_daily`: `CHECK (sent >= 0)`, `CHECK (delivered >= 0)`, `CHECK (bounced >= 0)`, `CHECK (complained >= 0)`.
5. `send_quota_refunds` (`PQ-2` Option A + `P2-05`): non-partitioned table, `UNIQUE INDEX send_quota_refunds_message_id_uq (message_id)`, `INDEX send_quota_refunds_reconciled_at_id_idx (reconciled_at, id)`, `INDEX send_quota_refunds_tenant_day_id_idx (tenant_id, quota_day, id)`, `CONSTRAINT send_quota_refunds_units_chk CHECK (units > 0)`.
6. Collation `utf8mb4_0900_ai_ci` on all new tables; MySQL `8.0.16+` CHECK enforcement requirement documented in `prisma/README.md`.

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

### F.2 Validation Rules, Recipient Normalization (`P2-10`) & Hardened MIME/Header Validation (`D3`, `UQ-5a`, `P1-02`, `P2-11`)
- **`sendEmailSchema` (`.strict()`, camelCase — applied identically on `POST /v1/emails` and per-item on `POST /v1/emails/batch` with zero bypass paths):**
  - **Email address validation & normalization (`P2-10`):**
    - `from`: trimmed valid email (`max 320`, rejects `\r`/`\n`/control chars).
    - `to`: valid email or array (`min 1`, `max 50`; each trimmed before email syntax validation).
    - `cc`, `bcc`: optional valid email or array (`max 50` each; each trimmed before email syntax validation).
    - `replyTo`: optional valid email (`max 320`, rejects `\r`/`\n`/control chars).
    - **Canonical normalization rule (`P2-10`):** Every valid recipient address is normalized via `normalizeEmailAddress(addr) = addr.trim().toLowerCase()` (aligned with existing `tier.repository.ts:174` & `tier.service.ts:398`) identically across unique-recipient quota counting (`UQ-6a`), trial/sandbox verification, API & Worker active suppression checks, and `DELETE` refund unit calculation. Invalid addresses fail Zod validation (`422 VALIDATION_FAILED`) before any counting/normalization occurs.
  - `subject`: `min(1).max(255)`, strictly rejects `\r`, `\n`, `\0`, and ASCII control chars (`0x00–0x1F`, `0x7F`).
  - `html`, `text`: optional strings; `.refine(d => Boolean(d.html || d.text), { message: "EMAIL_CONTENT_REQUIRED" })` (preserves `schema-localization.test.ts`).
  - **`headers` (RFC 5322 hardened — `P2-11`):**
    - Optional `Record<string, string>`, max **50** entries.
    - **Header name:** `1–78` chars matching `^[A-Za-z0-9-]+$` (strictly rejects whitespace, `:`, `\r`, `\n`, `\0`, control chars).
    - **Header value:** `0–998` chars (RFC 5322 line length ceiling), strictly rejects `\r`, `\n`, `\0`, and control chars `[\x00-\x08\x0B-\x1F\x7F]` (blocks CRLF injection and folded-header smuggling).
    - **Prohibited / reserved envelope, auth & MIME control headers (case-insensitive blocklist):** `from`, `to`, `cc`, `bcc`, `reply-to`, `sender`, `subject`, `date`, `message-id`, `return-path`, `received`, `dkim-signature`, `arc-seal`, `arc-message-signature`, `arc-authentication-results`, `mime-version`, `content-type`, `content-transfer-encoding`, `content-disposition`, `content-id`, `content-description`.
  - **`attachments` (RFC 2045 MIME hardened — `D3`, `P2-11`):**
    - Optional array (`max 10`) of:
      - `filename`: `1–255` chars, strictly rejects `/`, `\`, `"`, `\r`, `\n`, `\0`, and ASCII control chars (`[\x00-\x1F\x7F]`).
      - `content`: valid non-empty Base64; total decoded attachment bytes per message `<= 7 * 1024 * 1024` (7 MiB).
      - `contentType`: optional, default `"application/octet-stream"`, max **128** chars, strictly rejects `\r`, `\n`, `\0`, and control chars, and MUST match strict RFC 2045 MIME syntax:
        `^[a-zA-Z0-9!#$&^_.+-]{1,64}\/[a-zA-Z0-9!#$&^_.+-]{1,64}(?:;\s*[a-zA-Z0-9!#$&^_.+-]{1,32}=(?:[a-zA-Z0-9!#$&^_.+-]{1,64}|"[^"\r\n\\\x00-\x1F\x7F]{0,64}"))*$`
  - `tags`: optional `Record<string, string>` (max 20 entries; keys 1–64 `^[a-zA-Z0-9_.-]+$`; values 0–256).
  - `scheduledAt`: optional ISO-8601 datetime with timezone/offset (`z.string().datetime({ offset: true })`). Window validated against `this.now()`: **`now < scheduledAt <= now + 30d`** (strictly future; inclusive 30-day upper bound).
- **`sendBatchEmailSchema`:** `z.object({ messages: z.array(z.unknown()).min(1).max(100) }).strict()`.
- **`emailIdParamSchema`:** `z.object({ id: z.string().uuid("INVALID_UUID") })`.
- **Distinct Size Limits (`UQ-5a` + `P1-02`):**
  1. **HTTP JSON body limit (`UQ-5a`):** Global Express `10 MiB` cap (`413 PAYLOAD_TOO_LARGE`).
  2. **Single-message Object Storage upload cap (`P1-02`):** `<= 8 MiB` encrypted payload enforced in `EmailPayloadStore`.
  3. **Batch Object Storage upload cap (`P1-02`):** `<= 16 MiB` total encrypted payloads across accepted items enforced in `EmailPayloadStore` / `EmailService`.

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
    - **Transient worker retries:** Retryable errors on attempts 1–4 (`!isFinalAttempt`), including `remainingLeaseMs < 90_000` (`P1-01`), release `sending → queued` while keeping payload intact for BullMQ backoff.
    - **Stale-claim recovery:** Expired `sending` leases reset `sending → queued` by `send-delivery-reconcile` Pass 2 when `getSubmissionStatus` is `"not_found"` or `"unknown"` and the job has remaining retry budget (or was lost from Redis).
    - **Consumer contract (Frontend & SDKs):** Frontend views, polling loops, state machines, and SDK clients MUST handle `"sending" → "queued"` transitions safely without assuming monotonic forward-only progression. All other status semantics remain unchanged.
  - Events ordered `occurredAt ASC, id ASC`; `BigInt` `id` serialized as string; internal `claim_token`/`claimed_until` and body/attachments never returned.
- **`DELETE /v1/emails/:id` (`200`, `RQ-2`, §5.2 & `PQ-2` Option A):**
  `{ id, status: "cancelled", quotaRefunded: boolean, refundedUnits: number, quotaSyncStatus: "applied" | "pending_reconciliation" | "not_applicable" }`
- **Error Catalog (EN & AR localized):**
  - `401`: `API_KEY_INVALID`, `API_KEY_REVOKED`
  - `403`: `FEATURE_NOT_IN_PLAN`, `ACCOUNT_*`, `FORBIDDEN`, `AUP_NOT_ACCEPTED`, `SENDING_PAUSED`, `INSUFFICIENT_SCOPE`, **`SEND_DOMAIN_NOT_VERIFIED`**, `DOMAIN_LOCKED`, `UNVERIFIED_RECIPIENT_TRIAL`
  - `404`: `NOT_FOUND`
  - `409`: **`EMAIL_NOT_CANCELLABLE`**, `IDEMPOTENCY_IN_PROGRESS`
  - `413`: **`PAYLOAD_TOO_LARGE`**
  - `422`: `VALIDATION_FAILED`, `IDEMPOTENCY_KEY_REUSED`, **`RECIPIENT_SUPPRESSED`** (`details: { recipient, recipients }`)
  - `429`: `RATE_LIMIT_EXCEEDED` (`Retry-After: 1`), `DAILY_LIMIT_EXCEEDED` (`Retry-After: <seconds until UTC midnight>`, `details: { dailyLimit, currentUsage, retryAfterSeconds }`)
  - `503`: `SERVICE_UNAVAILABLE`, `RATE_LIMITER_UNAVAILABLE`.

---

## G. Worker and Queue Design

- **Queue & Wiring:** `QUEUE_NAMES.SEND_DELIVERY` (`"send-delivery"`) dispatched in `src/apps/worker.ts` `processJob()` → `processSendDeliveryJob(job)`.
- **Job Contract (`P2-08`):** `name: "deliver-email"`, `data: { messageId }` (IDs-only), `jobId: messageId`, `delay = scheduledAt ? max(0, scheduledAt - now) : 0`, `attempts: 5`, `backoff: { type: "exponential", delay: 1000 }`, **`removeOnFail: false`** (prevents BullMQ's default `count: 5000` cap from evicting failed jobs before reconciler inspection; failed jobs are removed explicitly ONLY after DB `status = 'failed'` is committed).
- **DB-Authoritative Atomic Worker Claim + Bounded Execution (`UQ-2`, `RQ-3`, `P1-01` — NO New Worker Heartbeat):**
  - Capture `claimMonotonicStartMs = performance.now()` before TX-1 (`300s` lease). Short TX-1 sets `status = 'sending'`, `claim_token = uuid`, `claimed_until = TIMESTAMPADD(SECOND, 300, NOW(3))` guarded by `status = 'queued' AND (scheduled_at IS NULL OR scheduled_at <= NOW(3))`. No DB tx held during I/O. Skips `cancelled`/terminal/claimed rows immediately.
  - **Bounded Operation Deadlines (`P1-01`):**
    1. Fresh DB preflight (`assertCanSend` + `isSendable` + normalized `suppressions`): **max 30s total** (`MAX_EXECUTION_TIME` + monotonic budget checks).
    2. `ObjectStorage.get(key, { signal })` (`D1-A`, `UQ-5b`): **max 30s** with real `AbortSignal` passed to AWS SDK v3 `GetObjectCommand` / Node `fs.readFile` (`404` ONLY on `NoSuchKey`/`ENOENT` → permanent `failed` + `UnrecoverableError`; network/5xx/abort → transient retry).
    3. `decryptBuffer()` + **mandatory pre-submit lease gate `remainingLeaseMs() >= 90_000`** (if `< 90s`, DO NOT call `submit()`, release `sending → queued` or finalize `failed` with claim-token fencing).
    4. `MailServer.submit({ messageId, ... }, { signal })`: **max 60s** with real `AbortSignal` passed to underlying transport; `getSubmissionStatus(messageId, { signal })`: **max 15s** (only if `remainingLeaseMs() >= 20_000`).
- **Strict Ownership-Fenced Payload Deletion (`P1-03`):** Every Worker & Reconciler path checks **`affectedRows === 1`** on its fenced DB finalization (`WHERE ... status='sending' AND claim_token = ?`, or `status='queued'` in Pass 1) BEFORE deleting the ObjectStorage payload. If `affectedRows === 0`, NEVER delete the payload or insert events.
- **BullMQ Attempt Finality, Stalled Jobs & MTA Horizon (`UQ-3`, `RQ-3`, `P2-03`, `P2-08`):**
  - Normal attempts tracked via `job.attemptsMade + 1 >= (job.opts.attempts ?? 5)` (no DB attempt counter).
  - Stalled-job termination via `maxStalledCount` (default `1`) can move a job to `failed` before 5 normal attempts run; reconciler Pass 1/Pass 2 maps BullMQ `failed` to DB `failed` (with fenced payload deletion + `job.remove()`).
  - Timeout/abort on `submit()` is ALWAYS `outcome_unknown` (never assumed rejected), probing `getSubmissionStatus` and following At-Least-Once semantics (Section J.1 & J.2).
- **Background Maintenance Jobs (all single-runner via `system_locks` `NOWAIT`; NO `send_idempotency` purge job per `Option 3-A`):**
  1. **`send-delivery-reconcile` (`P2-08`, `P1-03`):** 1-min `maintenance` cron + worker startup + 60s `setInterval` fallback; full `(created_at, id)` cursor pagination over 31-day window (`status, created_at, id` index); Pass 1 (`queued > 30s`) + Pass 2 (`sending` expired lease); every payload deletion strictly gated on `affectedRows === 1`; removes reconciled `failed` BullMQ jobs only after DB `status = 'failed'` commits.
  2. **`send-quota-reconcile` (`RQ-4(2)`, `PQ-2`, `P1-04`, `P2-04`, `P2-05`):** 5-min `maintenance` cron (`*/5 * * * *`) **AND** worker startup + 5-min `setInterval` fallback (`P2-04`, coordinated by `system_locks` `FOR UPDATE NOWAIT` + 4-min coalescing check so BullMQ and fallback never duplicate work while surviving Redis flushes). Phase 1 drains pending `send_quota_refunds` via `(reconciled_at, id)` index + Hash-Tagged `LUA_APPLY_REFUND`; Phase 2 enforces `MAX(baseKey, dbSent)` via `readQuotaSnapshot` `FOR SHARE` + `LUA_RAISE_QUOTA_FLOOR(..., completedReservationId=undefined)`; Phase 3 prunes `reconciled_at < NOW(3) - INTERVAL 7 DAY`.
  3. **`send-payload-orphan-cleanup` (`P1-02`, `P2-12`):** Daily `02:30 UTC` on `maintenance`:
     - Paginates `objectStorage.list("send-payloads/")`, applies **60-minute grace window** (`SEND_ORPHAN_CLEANUP_GRACE_MS = 3_600_000`, independent of `send_idempotency`, protecting keyed and unkeyed uploads alike), deletes objects whose `send_messages` row is missing or terminal; never deletes `queued`/`sending`; backed by 35-day S3 lifecycle rule + 1-day `AbortIncompleteMultipartUpload` lifecycle rule.
     - Executes read-only `send_idempotency` growth telemetry (`P2-12`: logs `send_idempotency_table_stats`, alerts on `> 1M` rows / `> 1 GiB` / `> 100 MiB/day` review thresholds; **zero deletions**).

---

## H. Quota and Idempotency State Machines & Request Fingerprints

### H.1 Quota & Durable `send_usage_daily` + `send_quota_refunds` Lifecycle (`PQ-2` Option A — Rev.7 Hash-Tag & Fallback Protocol, Pending Stage 1 Design Approval)
```mermaid
stateDiagram-v2
    [*] --> PreChecks: POST /v1/emails or /batch
    PreChecks --> RejectedZeroQuota: Single fail OR 0 valid items in batch (207)
    PreChecks --> IdemReplay: Active Idempotency-Key already accepted (canonical SHA-256)
    PreChecks --> IdemClaimed: Atomic claim/reclaim pending + start 20s heartbeat (PQ-1)
    IdemClaimed --> RedisHydrate: baseKey missing -> FOR SHARE dbSent + maxRefundId -> LUA_HYDRATE_QUOTA ({tenant:day}, hwm, epoch+=1)
    IdemClaimed --> RedisOutage503: Redis error in prod -> fail closed 503 (stop+await heartbeat, fenced cleanup)
    RedisHydrate --> QuotaReserve: LUA_RESERVE_QUOTA / LUA_RESERVE_BATCH_QUOTA ({tenant:day}: base + inflight <= limit)
    IdemClaimed --> QuotaReserve: baseKey present
    QuotaReserve --> QuotaDenied: Single 429 OR Batch 0-accepted 207 + Retry-After (stop+await heartbeat, fenced cleanup)
    QuotaReserve --> ReservedInflight: inflightKey[resId] = units:exp:epoch (baseKey untouched)
    ReservedInflight --> ReleasedOnce: Storage fail/timeout (60s/120s) OR MySQL tx rollback/guard fail OR ownership lost
    ReleasedOnce --> [*]: LUA_RELEASE_QUOTA (HDEL inflightKey only; baseKey untouched even after floor raise)
    ReservedInflight --> CommittedDurable: Stop+await heartbeat -> MySQL tx commits fenced idem(accepted, expires_at=+24h) + send_messages(queued) + send_usage_daily(sent += units)
    CommittedDurable --> QuotaCommitted: Post-commit LUA_COMMIT_QUOTA settles inflight -> baseKey (Epoch Invariant)
    CommittedDurable --> BranchBResync: Branch B postCommitMaxRefundId < rwm -> returns {-2, resync_floor} keeping inflight[resId] intact
    BranchBResync --> QuotaCommitted: Follow-up FOR SHARE + LUA_RAISE_QUOTA_FLOOR(..., completedReservationId) atomically HDELs resId across hydrated/raised/unchanged (kept intact on error or -2 stale_snapshot)
    QuotaCommitted --> Enqueued: Fast-path queue.add / addBulk (removeOnFail: false) succeeds (202 or 207)
    QuotaCommitted --> ReconcilePending: Fast-path enqueue partial/full fail (202/207; UQ-1)
    ReconcilePending --> Enqueued: Cursor-paginated send-delivery-reconcile enqueues missing jobId(s)
    Enqueued --> CancelledRefundedApplied: DELETE eligible (same UTC day & >= 60s) -> DB tx X-lock sent decrement + send_quota_refunds -> Redis LUA_APPLY_REFUND ({tenant:day}:base|wm|rel) -> reconciled_at=NOW(3)
    Enqueued --> CancelledRefundPendingSync: DELETE eligible while Redis offline -> DB tx commits + 200 OK (quotaSyncStatus=pending_reconciliation)
    CancelledRefundPendingSync --> CancelledRefundedApplied: 5m send-quota-reconcile (+ worker fallback) Phase 1 runs LUA_APPLY_REFUND on {tenant:day} keys
    Enqueued --> CancelledNoRefund: DELETE ineligible (later UTC day OR < 60s) -> cancelled, quotaRefunded=false, quotaSyncStatus=not_applicable
    Enqueued --> TerminalNoRefund: Worker sent / suppressed / failed (quota never refunded)
```

### H.2 Idempotency State Machine & Deterministic Canonical JSON Fingerprint (`send_idempotency`, `PQ-1` A, `IQ-1` 1A, `IQ-2` 2A, `Option 3-A`, `P2-01`, `P2-02`, `P2-09`)
```mermaid
stateDiagram-v2
    [*] --> Lookup: Request with Idempotency-Key (canonical SHA-256 + MySQL NOW(3))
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
    AtomicAcquire --> PendingOwned: Won INSERT or 2-path atomic conditional UPDATE (updated_at=NOW(3), start 20s heartbeat)
    PendingOwned --> PendingOwned: Heartbeat every 20s updates updated_at=NOW(3) WHERE status=pending AND message_id=token
    PendingOwned --> HeartbeatAbort: Confirmed affectedRows=0 (while active) OR DB errors >=50s -> abort uploads, stop+await beat, HDEL inflight, delete staged objects
    PendingOwned --> CleanedUp: Pre-commit fail -> stop+await beat -> fenced DELETE WHERE status=pending AND message_id=token
    PendingOwned --> StaleReclaimable: Process crash (SIGKILL) -> heartbeat stops -> >60s -> next request atomically reclaims (Path 1)
    PendingOwned --> FinalizeHandoff: Uploads done -> clearInterval & await in-flight heartbeat (P2-02)
    FinalizeHandoff --> OwnershipLostRollback: Authoritative fenced commit UPDATE affectedRows=0 -> rollback tx, HDEL inflight, delete own objects, leave new owner intact
    FinalizeHandoff --> AcceptedCommitted: Authoritative fenced UPDATE sets status=accepted, message_id, responseStatus, responseBody, updated_at=NOW(3), expires_at=NOW(3)+24h (P2-01)
    AcceptedCommitted --> ExpiredReclaimable: After 24h from acceptance (expiresAt <= NOW(3)) -> next request may atomically reclaim as new send (Path 2; IQ-2 Option 2A; NOT Duplicate-Safe)
```

#### Canonical JSON Fingerprint Specification (`P2-09` — Single Shared Algorithm Across All Paths)
Every fingerprint generation and verification path (`POST /v1/emails` and `POST /v1/emails/batch`) MUST call the exact same pure helper `computeIdempotencyHash(kind, payload)`:
1. **Recursive Canonical Serializer (`canonicalizeJson(value)`):**
   - **Plain objects:** Extract own enumerable keys, omit any key whose value is `undefined` (matching `JSON.stringify`), sort remaining keys lexicographically by UTF-16 code unit (`Array.prototype.sort()`), and emit `{key:canonicalizeJson(val),...}` with no extraneous whitespace.
   - **Null vs missing (`undefined`):** Explicit `null` values are preserved as JSON `null`; omitted/`undefined` properties are excluded (so `{ replyTo: null }` and `{}` intentionally hash differently, while `{ a: 1, b: undefined }` and `{ a: 1 }` hash identically).
   - **Arrays (Order Preserved):** Serialize elements in **exact submitted index order** (`[e0, e1, ...]`). **NEVER sort `messages[]`** (batch order is an approved `RQ-1a` behavior!), and never sort `to`/`cc`/`bcc`/`attachments` arrays inside the fingerprint.
   - **Strings & whitespace:** Serialized via `JSON.stringify(str)` verbatim — **no trimming, no lowercasing, no Unicode normalization** before hashing (exact submitted string changes produce a distinct hash and trigger `422 IDEMPOTENCY_KEY_REUSED`).
   - **Numbers / Booleans:** Standard JSON representation (`JSON.stringify`).
2. **Exact Envelope Included in Hash:**
   - **Single (`POST /v1/emails`):** `sha256(canonicalizeJson({ kind: "single", body: rawBody }))` — covers ALL submitted body fields (`from`, `to`, `cc`, `bcc`, `replyTo`, `subject`, `html`, `text`, `headers`, `attachments`, `tags`, `scheduledAt`).
   - **Batch (`POST /v1/emails/batch`):** `sha256(canonicalizeJson({ kind: "batch", messages: rawMessages }))` — covers the full raw `messages` array in exact request order; `kind` discriminator prevents single-vs-batch key collisions.
3. **Explicitly Excluded Fields:** HTTP headers (`Authorization`, `X-API-Key`, `Idempotency-Key`, `Accept-Language`, `X-Request-Id`), server-generated `messageId`s, and server clocks.
4. **Output:** Lowercase 64-character hex SHA-256 digest (`send_idempotency.request_hash CHAR(64)`).
5. **Batch Idempotency Commit Semantics (`RQ-1b`):** 0 accepted items NEVER creates an `accepted` `send_idempotency` row; `>= 1` accepted items commits `status = 'accepted'`, `message_id = accepted[0].id`, `responseStatus = 202 | 207`, `responseBody = { summary, results }`, `expires_at = NOW(3) + 24h` (`P2-01`).

---

## I. Comprehensive Testing Strategy (6 Explicit Test Tiers — Future Implementation Blueprint)

> **Execution Boundary Notice:** **No tests are executed during Stage 1 / Draft review.** Unit and mocked integration tests run during Stage 2 after explicit Stage 1 approval. Real MySQL `8.0.16+` and real Redis integration tests (`npm run test:integration:real`) execute as the **Pre-PR / Stage 4 implementation-verification gate** (NOT a prerequisite for Stage 1 design approval!). Never claim a test passed until actually executed in an authorized stage.

### I.1 Explicit Classification of All 6 Test Tiers

| Tier | Command / Harness | Backing Infrastructure | What It Proves (and Cannot Prove) |
|---|---|---|---|
| **1. Unit Tests** | `npm run test:unit` (`jest.config.ts`) | Pure in-memory mocks, `FakeMailServer`, deterministic clocks & stores | Zod/MIME validation (`P2-11`), canonical JSON hashing (`P2-09`), `trim().toLowerCase()` normalization (`P2-10`), Worker bounded deadlines & `AbortSignal` (`P1-01`), fenced payload deletion (`P1-03`), heartbeat stop+await (`P2-02`), batch partial acceptance (`D2-C`, `RQ-1`), error codes & EN/AR localization. *Cannot prove real InnoDB locking, `CHECK` enforcement, or Redis Lua execution.* |
| **2. Mocked Integration Tests** | `npm run test:integration` (`jest.config.ts` w/ `jest-env.ts`) | Supertest Express `app` + mocked Prisma/ioredis/BullMQ | Full Express middleware chain (`10 MiB` → `413`, `apiKeyAuth`, `apiKeyRateLimiter`, `requireStatus`, `requireScope`, controllers, headers `Retry-After`). |
| **3. Real Redis Integration Tests** | `npm run test:integration:real` (`jest.integration.config.ts`, `maxWorkers: 1`) | Real local Redis 7+ (`REDIS_URL_TEST` DB `/15`, `noeviction`, localhost-guarded) — **NO `ioredis` mocks** | Real Lua script compilation & atomicity across all 7 scripts, `redis.call('TIME')`, `{tenantId:day}` Hash-Tag slot validation (`P1-04`, zero `CROSSSLOT`, plus Redis Cluster run if Cluster is enabled), `inflightKey` lease expiry, `LUA_COMMIT_QUOTA` Branch A & B, `LUA_RAISE_QUOTA_FLOOR` `completedReservationId` across `hydrated`/`raised`/`unchanged`/`stale_snapshot`. |
| **4. Real MySQL `8.0.16+` Integration Tests** | `npm run test:integration:real` (`jest.integration.config.ts`, `maxWorkers: 1`) | Real local MySQL `8.0.16+` (`DATABASE_URL_TEST` migrated via `prisma migrate deploy`, localhost-guarded) — **NO Prisma mocks** | Monthly `RANGE COLUMNS` partitions, `VIRTUAL` `active_email` + `UNIQUE`, `INFORMATION_SCHEMA` `ENFORCED='YES'` + negative-write `CHECK` rejection (`P1-05`), `EXPLAIN` index verification (`P2-05`), InnoDB `UNIQUE (tenant_id, idempotency_key)` serialization, `NOW(3)` clock-skew immunity, `P2-01` acceptance-anchored `expires_at`, `P2-02` heartbeat/finalization serialization, atomic worker `queued → sending` claim & `P1-03` fenced deletion. |
| **5. Real Redis + MySQL Concurrency Tests** | `npm run test:integration:real` (`jest.integration.config.ts`, `maxWorkers: 1`) | Real local MySQL `8.0.16+` + Real local Redis 7+ simultaneously | `SELECT ... FOR SHARE` blocking behind uncommitted `DELETE` `X`-lock (`send_usage_daily` + `send_quota_refunds`), `95/100/reserve 10/floor raise/MySQL reject/release`, Branch B deferred `HDEL` under concurrent refunds/commits/reconcilers, Redis flush/loss + cold-start hydration, outage refund overcount recovery, lock-ordering deadlock stress test (`0` `ER_LOCK_DEADLOCK`). |
| **6. End-to-End Recovery Tests** | `npm run test:unit` (deterministic) + `npm run test:integration:real` (real MySQL/Redis/BullMQ) | Real `FakeMailServer`, real `localStorage` (`AbortSignal` + atomic temp-rename), real BullMQ/Redis/MySQL | Post-commit `queue.add` failure → reconciler recovery; `> 200` future scheduled cursor pagination (`P2-08`); repeated stalled jobs (`maxStalledCount`) & `removeOnFail: false` (`P2-08`); Redis flush → `send-quota-reconcile` worker fallback recovery (`P2-04`); active/aborted single & batch upload vs 60-min orphan cleaner (`P1-02`); Worker lease timeout/abort `outcome_unknown` recovery (`P1-01`, `P2-03`). |

### I.2 Real Integration Harness, Cleanup & Isolation (`P1-05`, `P2-06`, `P2-07`)
- **Existing Repo Audit (Verified):** Default `jest.config.ts` loads `tests/setup/jest-env.ts` (globally mocks `@prisma/client`, `ioredis`, `bullmq`); `tests/setup/global-setup.ts` uses `prisma db push` (which omits hand-written partitions, generated columns, and CHECKs). All dependencies (`@prisma/client`, `ioredis`, `bullmq`, `jest`, `ts-jest`, `supertest`) are already installed (**zero new npm packages**).
- **Dedicated Real-Integration Harness (`jest.integration.config.ts` + `npm run test:integration:real`):**
  1. **No global mocks:** Omits `tests/setup/jest-env.ts`.
  2. **Serial execution (`P2-07`):** Configures **`maxWorkers: 1`** so `FLUSHDB` on the isolated test Redis DB between tests is strictly race-free and cannot wipe another parallel worker's Redis state.
  3. **Strict localhost safety guards:** Refuses to run unless `isLocalDatabaseHost(DATABASE_URL_TEST)` passes AND `REDIS_URL_TEST` points to `localhost`/`127.0.0.1` with a non-zero DB index (e.g. `redis://localhost:6379/15`).
  4. **Operator prerequisites (before running `test:integration:real`):** MySQL **`8.0.16+`** (`SELECT VERSION()`) migrated via **`prisma migrate deploy`** (NOT `db push`) + `prisma generate`, and local Redis 7+ with `maxmemory-policy noeviction`.
  5. **FK-Safe Database Cleanup (`P2-06`):** `tests/setup/send-integration-helpers.ts` cleans tables in explicit **child → parent FK dependency order** using `DELETE` (or `SET FOREIGN_KEY_CHECKS = 0` + `TRUNCATE` inside `try/finally` restoring `SET FOREIGN_KEY_CHECKS = 1`, strictly inside the `isLocalDatabaseHost` guard):
     1. `send_events` → `send_messages` → `send_quota_refunds` → `send_usage_daily` → `send_idempotency` → `suppressions` → `send_accounts` → `api_keys` → `domain_dns_records` → `domains` → `tenant_products` → `users` → `tenants` → `system_locks`.
     - Followed by `redis.flushdb()` on DB `/15` (safe because `maxWorkers: 1`!).

### I.3 Structured Specification of Required Future Test Groups

| Group & Suite | Tier & Engine | Objective & Failure/Operation Simulated | Preconditions & Setup | Expected DB, Redis & API/Worker Behavior | Concurrency & Cleanup |
|---|---|---|---|---|---|
| **TG-1: API Validation, MIME/Headers, Normalization & Canonical Fingerprints** (`email.schemas.test.ts`, `email.service.test.ts`, `email.routes.test.ts`) | **Tier 1 (Unit)** + **Tier 2 (Mocked Integration)** | Verify `D3` bounds, `P2-11` RFC 2045 `contentType` & RFC 5322 header-injection/reserved-header rejection (single & batch), `P2-10` `trim().toLowerCase()` across quota/trial/suppression/refund, `P2-09` canonical JSON hashing (key order, `null` vs omitted, batch array order preserved, whitespace preserved), `UQ-5a` `10 MiB` → `413`, `D4-A` scopes/status, `F.3` non-monotonic `sending → queued` visibility, `D2-C`/`RQ-1a`/`RQ-1b` (`202`/`207` + `Retry-After`). | In-memory stores + Supertest Express `app`; malformed MIME (`text/plain\r\nBcc: x`), reserved headers (`Content-Type`, `MIME-Version`, `DKIM-Signature`), mixed-case/padded duplicate recipients (`" A@B.COM "` + `"a@b.com"`). | Malformed inputs rejected `422 VALIDATION_FAILED` with 0 quota/DB/storage; duplicate normalized recipients count as `1` unit across quota, suppression, trial, and refund; reordered batch array produces distinct fingerprint (`422`); reordered object keys produce identical fingerprint (replay). | Pure in-memory; reset stores in `beforeEach`. |
| **TG-2: Worker Bounded Deadlines, `AbortSignal` & Fenced Payload Deletion** (`send.jobs.test.ts` + `send-constraints.integration.test.ts`) | **Tier 1 (Unit)** + **Tier 4 (Real MySQL)** + **Tier 6 (E2E Recovery)** | Simulate: (a) `ObjectStorage.get` hitting 30s deadline; (b) `MailServer.submit` hitting 60s deadline; (c) preflight consuming >210s leaving `remainingLeaseMs < 90_000`; (d) Worker losing claim before TX-2; (e) stale Worker attempting submit/finalize/payload delete after Worker 2 takes ownership; (f) MTA accepting message while client times out (`outcome_unknown`); (g) `P1-03` across all paths (sent, suppressed, permanent fail, final-attempt fail, reconciler Pass 1/2). | Seed `queued` message + real `localStorage`/mock S3 with `AbortSignal` spy + `FakeMailServer` supporting abort/hang/accept-then-timeout. | Real `AbortSignal` fires and cancels underlying SDK/fs call; `< 90s` skips `submit()` completely; stale Worker TX-2 returns `affectedRows === 0`, performs **0 payload deletions** and **0 event inserts**, preserving payload for Worker 2; `submit()` timeout enters `outcome_unknown` (probes `getSubmissionStatus`, never claims rejected/Exactly-Once). | Concurrent Worker 1 vs Worker 2 racing on real MySQL `claim_token`; reset temp dir & FK-ordered DB cleanup. |
| **TG-3: Bounded Uploads & 60-Min Orphan Cleaner** (`email-payload.store.test.ts`, `local.storage.test.ts`, `send.jobs.test.ts`) | **Tier 1 (Unit)** + **Tier 6 (E2E Recovery)** | Simulate: (a) single upload hitting 60s deadline; (b) batch upload hitting 120s deadline; (c) single `> 8 MiB` / batch `> 16 MiB` storage cap; (d) `AbortSignal` cancelling underlying upload (`localStorage` `.tmp` cleanup & S3 `abortSignal` spy); (e) orphan cleaner running while upload is active (`< 60m`) for BOTH keyed AND unkeyed requests (`P1-02`); (f) cleaner running after aborted upload (`> 60m`); (g) partial/multipart cleanup; (h) completed upload before DB finalize not deleted. | Real `localStorage` temp dir (with artificial mtime controls) + S3 client spy; requests with and without `Idempotency-Key`. | Aborted upload cancels underlying operation and leaves 0 `.tmp` or partial blobs; active upload `< 60m` is never deleted regardless of `Idempotency-Key`; aborted/orphaned blob `> 60m` with no `send_messages` row is deleted; `queued`/`sending` blobs `> 60m` (incl. 29d scheduled) are preserved; `send_idempotency` growth telemetry logs metrics without deleting rows (`P2-12`). | Concurrent upload + cleaner tick; remove temp storage directory after each test. |
| **TG-4: Real MySQL `8.0.16+` Idempotency & Heartbeat Handoff** (`tests/integration/send/idempotency.integration.test.ts`) | **Tier 4 (Real MySQL)** + **Tier 5 (Real MySQL + Redis)** | Cover ALL 10 confirmed `IQ-1`/`IQ-2`/`PQ-1` scenarios + `P2-01` & `P2-02`: (1) stale `pending > 60s` reclaim; (2) expired `accepted > 24h` reclaim; (3) N concurrent reclaimers on same expired `accepted` row; (4) retry >24h while original stays `queued`; (5) retry >24h while original stays scheduled (`+5d`); (6) both original and new `send_messages` rows coexist with disjoint UUIDs/keys; (7) independent quota consumption in MySQL + Redis; (8) legacy `status = 'failed'` returns `422 IDEMPOTENCY_KEY_REUSED` with 0 reclaim/0 quota; (9) old ownership token rejected (`affectedRows === 0`) on heartbeat/finalize/cleanup; (10) MySQL tx rollback, concurrent new-key locking, `NOW(3)` clock-skew immunity, tenant isolation, **`P2-01` `expires_at` anchored to acceptance (`txCommitTime + 24h`, NOT acquisition time)**, and **`P2-02` heartbeat stop+await handoff** (no false ownership-loss error when finalization commits). | Real local MySQL `8.0.16+` (`prisma migrate deploy`) + Real local Redis DB `/15` (`maxWorkers: 1`). | Exact 2 reclaim paths work atomically; `failed` never reclaimed; `expires_at` updated atomically on acceptance; heartbeat awaits completion before finalization; old owner cannot mutate/delete new owner; InnoDB rolls back cleanly on forced error. | `Promise.all` N-way concurrent races on real InnoDB `UNIQUE (tenant_id, idempotency_key)`; FK-ordered DB cleanup + `FLUSHDB` after each test. |
| **TG-5: Real MySQL `8.0.16+` + Real Redis Quota Protocol (`PQ-2`, `P1-04`, `P2-04`, `P2-05`)** (`tests/integration/send/quota-reconciliation.integration.test.ts`) | **Tier 3 (Real Redis)** + **Tier 5 (Real MySQL + Redis)** | Cover ALL 17 Section 5.5 scenarios + `P1-04` + `P2-04`: (1) All 7 real Lua scripts executed against real Redis (`TIME`, TTLs, `{hwm, rwm, epoch}`); (2) `{tenantId:day}` Hash-Tag slot calculation verified identical for `baseKey`, `inflightKey`, `wmKey`, AND `relKey` (0 `CROSSSLOT`, plus Redis Cluster run if Cluster is supported); (3) **Exact `95/100/reserve 10/floor raise/MySQL reject/release` → `base=95` (NEVER `85`)** + duplicate release + overlapping variants; (4) Branch A (`committed_delta`, `committed_jump`) & Branch B (`committed_post_floor`, `already_reflected`); (5) Branch B `{-2, "resync_floor"}` keeping `inflightKey` intact; (6) failed floor resync leaving `inflightKey` intact; (7) `LUA_RAISE_QUOTA_FLOOR(..., completedReservationId)` atomic `HDEL` across `hydrated`, `raised`, AND `unchanged`, leaving intact on `stale_snapshot (-2)`; (8) concurrent quota commits & out-of-order commits; (9) concurrent refunds & multiple refunds for same tenant/day; (10) commit/refund overlap; (11) real `FOR SHARE` blocking behind uncommitted `DELETE` `X`-lock on `send_usage_daily` + `MAX(id)` consistency; (12) Redis flush/loss + cold hydration + `send-quota-reconcile` worker fallback (`P2-04`, `system_locks` single-runner); (13) outage refund overcount recovery (`quotaSyncStatus="pending_reconciliation"` → Phase 1 lowers `baseKey`); (14) repeated & concurrent reconciliation (zero undercount/double-count); (15) MySQL rollback + `HDEL` compensation; (16) lock-ordering deadlock stress test (`0` `ER_LOCK_DEADLOCK`); (17) tenant & UTC-day isolation. | Real local MySQL `8.0.16+` + Real local Redis 7+ DB `/15` (`maxWorkers: 1`, `noeviction`). | Exact convergence `baseKey === send_usage_daily.sent` and empty `inflightKey` after all operations settle; zero `CROSSSLOT`, zero deadlocks, zero double-refunds, zero false undercounts, zero over-quota acceptance. | Parallel `Promise.all` MySQL transactions + real Redis Lua calls + `system_locks` contention; FK-ordered DB cleanup + `FLUSHDB` after each test. |
| **TG-6: Real MySQL `8.0.16+` Schema Constraints, `CHECK` Enforcement & `EXPLAIN` Plans** (`tests/integration/send/send-constraints.integration.test.ts`) | **Tier 4 (Real MySQL)** | Verify: (a) `SELECT VERSION()` `>= 8.0.16`; (b) `INFORMATION_SCHEMA.TABLE_CONSTRAINTS` reports `ENFORCED = 'YES'` for EVERY CHECK on `send_events`, `suppressions`, `send_usage_daily`, `send_quota_refunds` (`P1-05`); (c) negative INSERT/UPDATE statements actively rejected with `ER_CHECK_CONSTRAINT_VIOLATED` (e.g., `send_quota_refunds.units = 0`, `send_events(type='bounced', bounce_type=NULL)`, `suppressions` removing a `complaint`, negative `send_usage_daily.sent`); (d) `RANGE COLUMNS` monthly partitions & `VIRTUAL` `active_email` uniqueness; (e) `EXPLAIN` on Phase 1 `WHERE reconciled_at IS NULL ORDER BY id ASC LIMIT 500` confirms `send_quota_refunds_reconciled_at_id_idx` with NO `Using filesort`, and `EXPLAIN` on `readQuotaSnapshot` confirms `send_quota_refunds_tenant_day_id_idx` (`P2-05`); (f) real InnoDB concurrent worker `queued → sending` claim. | Real local MySQL `8.0.16+` migrated via `prisma migrate deploy` (`maxWorkers: 1`). | Every CHECK enforced & rejects invalid writes; `EXPLAIN` uses target indexes cleanly; concurrent worker claim grants ownership to exactly 1 worker. | Concurrent worker claim race; FK-ordered DB cleanup after each test. |
| **TG-7: Queue Recovery, Cursor Pagination & BullMQ Stalled Jobs** (`send.jobs.test.ts` + real BullMQ recovery test) | **Tier 1 (Unit)** + **Tier 6 (E2E Recovery)** | Simulate: (a) post-commit `queue.add`/`addBulk` failure → reconciler enqueues; (b) `> 200` (e.g., 450) future scheduled `queued` rows ahead of 5 un-enqueued rows → Pass 1 cursor pagination `(created_at, id)` reaches and enqueues all 5 without starvation (`P2-08`); (c) repeated stalled jobs hitting `maxStalledCount` before 5 normal attempts → job enters `failed`, `removeOnFail: false` retains it, Pass 1/2 reconciles DB to `failed` with `affectedRows === 1` fenced payload deletion (`P1-03`, `P2-08`); (d) normal 5-attempt exhaustion → DB `failed`; (e) Redis flush removing BullMQ repeatables → worker `setInterval` fallback runs both `send-delivery-reconcile` and `send-quota-reconcile` (`P2-04`). | Mocked + real local BullMQ/Redis/MySQL (`maxWorkers: 1`). | Zero starvation past 200 rows; zero re-enqueue of failed jobs; stalled jobs fail cleanly & are reconciled; Redis flush self-recovers via worker fallbacks. | `system_locks` `NOWAIT` prevents concurrent reconciler overlap; FK-ordered DB cleanup + `FLUSHDB`. |

---

## J. Approval Gates, Technical Limitations & Operational Assumptions

### J.0 Corrected Approval Sequence & Governance Gates (Aligned with `AGENT/TASK_INSTRUCTIONS.md`)

> **Elimination of Circular Dependency (Section 5):** Requiring `npm run test:integration:real` to pass before approving `PQ-2` in Stage 1 created a circular dependency because Lua scripts and integration tests are implemented in Stage 2. Rev.7 enforces the clean, non-circular sequence below, strictly consistent with `AGENT/TASK_INSTRUCTIONS.md`:

| Milestone | Stage | What Is Authorized / Evaluated | Explicit Prerequisite & Status |
|---|---|---|---|
| **1. Rev.7 Draft Review** | Stage 1 (Draft) | User reviews `IMPLEMENTATION_PLAN_REV7_DRAFT.md`, Change Log, Traceability Matrix, Checklist, and proposed defaults. | **CURRENT STEP — Draft Only** (`IMPLEMENTATION_PLAN.md` untouched). |
| **2. Save Final Rev.7** | Stage 1 | User explicitly authorizes replacing `AGENT/features/send-emails/IMPLEMENTATION_PLAN.md` with finalized Rev.7. | **PENDING** user authorization. |
| **3. Stage 1 Approval (incl. `PQ-2` Design Approval)** | **Stage 1** | User reviews complete protocol design, Lua logic, key semantics (`P1-04`), Branch A/B, locking invariants, and test matrix, and grants explicit **Stage 1 Approval** + exact feature branch name. **Does NOT require real Redis/MySQL test execution beforehand!** | **PENDING** separate explicit user approval. |
| **4. Stage 2 Implementation** | **Stage 2** | Create feature branch from `origin/main`; implement approved code, Prisma schema, migration SQL, Lua scripts, unit tests, mocked integration tests, real integration test suites, and reports (`IMPLEMENTATION_REPORT.md`, `AGENT/PR/send-emails.md`, API docs). Agent runs permitted offline checks (`prisma validate`, `check:circular`, `typecheck`, `lint`, `build`, `test:unit`) and does NOT execute forbidden DB commands. Any material design change discovered during Stage 2 requires stopping and obtaining approval. | **PENDING** Stage 1 approval + branch name. |
| **5. Real Integration Validation (Pre-PR Readiness Gate)** | **Stage 2 / Stage 4 / Pre-PR Gate** | Operator/authorized Stage 4 runs `prisma migrate deploy` + `prisma generate` on local MySQL `8.0.16+` and executes `npm run test:integration:real` against real local MySQL `8.0.16+` & real local Redis 7+ (verifying `PQ-1`, `PQ-2`, `CHECK` `ENFORCED='YES'`, `EXPLAIN`, and recovery suites). **Required before the PR is considered merge-ready.** | **PENDING** Stage 2 implementation + operator DB/Redis run authorization. |
| **6. Git Publish & Optional HTTP E2E** | **Stage 3 & Stage 4** | Stage 3: explicit approval + exact commit message → commit & push feature branch only (not merge/deploy). Stage 4: optional separate approval for full-cycle live HTTP testing. | **PENDING** separate explicit approvals. |

### J.1 Documented Reliability Limitation — No Durable `delivery_attempts` Counter & BullMQ Stalled-Job Semantics (`RQ-3` Rejected, `P2-08`)
Per the user's explicit rejection of `RQ-3`, `send_messages` has **no** `delivery_attempts` column or substitute DB counter:
1. **Normal retries (`attempts: 5`, Redis AOF active):** BullMQ tracks `job.attemptsMade` in Redis with exponential backoff; Worker transitions `sending → failed` on attempt 5 (`job.attemptsMade + 1 >= 5`), and `send-delivery-reconcile` reconciles retained (`removeOnFail: false`) BullMQ `failed` jobs to DB `failed` (deleting payload only if `affectedRows === 1`, then removing the failed BullMQ job).
2. **Stalled-job early termination (`maxStalledCount`, `P2-08`):** If a worker crashes or freezes repeatedly without extending BullMQ's lock, BullMQ moves the job to `failed` once `maxStalledCount` (default `1`) is exceeded — **potentially before 5 normal processor attempts have run**. Therefore **5 delivery attempts are NOT guaranteed in every failure scenario**.
3. **Redis flush / data loss mid-retry:** If Redis loses BullMQ job metadata after failed attempts, `send-delivery-reconcile` cannot determine prior attempt counts from MySQL and re-enqueues with a fresh `attempts: 5` budget (total attempts may exceed 5).
4. **Mitigations without DB schema changes:** Redis AOF persistence, `removeOnFail: false` on `send-delivery` (eliminating `count: 5000` eviction), bounded Worker execution deadlines (`P1-01`), structured alerting on stale-claim recoveries (`send_stale_claim_recovered`), and the 31-day cursor-paginated reconciler scan window. **We explicitly do NOT claim a durable 5-attempt guarantee across Redis loss or repeated worker stalls.**

### J.2 Operational Assumptions & Stage 2 / Production Validation Items
1. **MySQL minimum version `8.0.16+` (`P1-05`):** Required for enforced `CHECK` constraints (`ENFORCED='YES'` verified in integration suite).
2. **Redis `maxmemory-policy noeviction` & Topology (`PQ-2`, `P1-04`):** Required so `wmKey`, `inflightKey`, and `relKey` are never evicted independently of `baseKey`. Current `src/core/queue/connection.ts` uses Redis Standalone; Hash-Tag keys (`{<tenantId>:<YYYY-MM-DD>}`) ensure Redis Cluster slot compatibility if Cluster is deployed later (requiring a real Cluster integration run before production Cluster launch).
3. **Brief fail-safe conservative over-estimation (~2 ms) & 6-minute `SIGKILL`/failed-resync lease (`PQ-2`):** Overlapping floor-raise + commit briefly double-counts for ~2 ms (fail-safe; zero undercount). A `SIGKILL`ed API process or exhausted Branch B resync holds its `inflightKey` entry for at most 6 minutes (`360s`, fail-safe).
4. **Redis `TIME` inside Lua (`PQ-2`):** Requires `redis.replicate_commands()` on Redis 5/6 (native on Redis 7+); verified in `quota-reconciliation.integration.test.ts`.
5. **Strict MySQL `NOW(3)` uniformity on `send_idempotency` (`PQ-1`):** All reads/writes use raw SQL `NOW(3)` (never Prisma `@updatedAt`), verified in `idempotency.integration.test.ts`.
6. **Post-24h idempotency expiration & table growth (`IQ-2` Option 2A, `Option 3-A`, `P2-12`):** Deduplication is strictly 24 hours from successful acceptance (`P2-01`). Post-24h retries may duplicate sends and consume quota independently (NOT Duplicate-Safe / NOT Exactly-Once). No purge job exists; daily read-only growth telemetry alerts at `> 1M` rows / `> 1 GiB` / `> 100 MiB/day`.
7. **ObjectStorage upload timing, SDK cancellation & 60-minute orphan grace (`P1-02`):** Protects keyed and unkeyed requests alike via `60s`/`120s` upload deadlines, real `AbortSignal`, atomic `PutObject`/temp-rename, 1-day S3 `AbortIncompleteMultipartUpload` lifecycle rule, 35-day S3 safety cap, and NTP-synced clocks.
8. **Production MTA release gate & dedupe horizon (`[REAL-MS]`, `UQ-3`, `P2-03`):** Real MTA must implement `messageId` dedupe (`>= 24h`, recommended `>= 72h–7d`) and/or `getSubmissionStatus`; outages exceeding the MTA dedupe horizon retain a documented At-Least-Once duplicate-delivery risk.
9. **Deploy-time Redis key transition (`P1-04`):** Changing `send:quota:<tenantId>:<day>` → `send:quota:{<tenantId>:<day>}:base` cold-hydrates cleanly from `send_usage_daily.sent` on first request after deploy; old keys expire naturally within 48h.

---

## K. Questions & Answers / Decision History

> **Authority Legend:** Every row strictly distinguishes **User-Approved Decisions (Immutable)**, **Proposed Rev.7 Technical Corrections (Pending User Approval)**, and **Stage 1/2/Pre-PR Gates**.

| ID | Question / Problem | Outcome & Approval Status | Resulting Design & Rejected Alternatives | Impact & Remaining Limitations |
|---|---|---|---|---|
| **D1-A – D6-A** | Payload storage (`D1-A`), Partial batch (`D2-C`), D3 camelCase/30d/7MiB bounds, `GET`/`DELETE` scopes (`D4-A`), error codes (`D5.2`), `isSendable` (`D5.3-A`), `suppressions` CHECKs (`D6-A`) | **User-Approved (Immutable).** | Preserved unchanged from Rev.1–Rev.6; strengthened with `P1-02` storage size/time bounds, `P2-10` recipient normalization, and `P2-11` MIME/header validation. | Fully aligned with BRD & Schema Lessons. |
| **UQ-1 – UQ-6** | Post-commit acceptance (`UQ-1`), DB worker claim + public `sending` (`UQ-2`), At-Least-Once `outcome_unknown` (`UQ-3`), cancel refund & fail-closed Redis (`UQ-4a/b`), 10 MiB/413 & binary GCM (`UQ-5a/b`), unique recipients & `isSendable` & 60s tenant cache (`UQ-6a/b/c`) | **User-Approved (Immutable).** | Preserved unchanged; Worker claim bounded by `P1-01` deadlines & `P1-03` fenced deletion (no Worker heartbeat); `UQ-3` paired with `P2-03` MTA retention horizon; `UQ-6a` paired with `P2-10` `trim().toLowerCase()`. | Zero Weakening of any confirmed decision. |
| **RQ-1 – RQ-4** | Mid-batch incremental quota (`RQ-1a` A), 0-accepted `207` (`RQ-1b` A), same-UTC-day + 60s cancel refund with no cap (`RQ-2`), reject `delivery_attempts` (`RQ-3`), reuse `send_usage_daily.sent` (`RQ-4(1)`), 5m `send-quota-reconcile` (`RQ-4(2)`) | **User-Approved (Immutable; `RQ-3` Rejected).** | Preserved unchanged; `RQ-3` paired with `P2-08` `maxStalledCount`/`removeOnFail`/cursor pagination; `RQ-4(2)` paired with `P2-04` Redis-flush fallback. | Honest durability limits documented in J.1. |
| **PQ-1 (Option A), IQ-1 (1A), IQ-2 (2A), Option 3-A** | Zero-schema `send_idempotency` ownership (`PQ-1` A), never reclaim `failed` (`IQ-1` 1A), 2-path inline reclaim after 24h (`IQ-2` 2A), 30d retention = `send_messages` only & no purge job (`Option 3-A`) | **User-Approved (Immutable).** | Preserved unchanged; clarified by `P2-01` (24h anchored to acceptance), `P2-02` (heartbeat stop+await handoff), `P2-09` (canonical JSON fingerprint), and `P2-12` (read-only growth telemetry). | Post-24h reclaim explicitly NOT Duplicate-Safe / NOT Exactly-Once; 10+ real MySQL tests in I.3. |
| **PQ-2 (Option A + Rev.7 Protocol)** | Outage-resilient `DELETE`, durable `send_quota_refunds` ledger, two-component Redis protocol, Branch B deferred `HDEL`, Hash-Tag `relKey` (`P1-04`), fallback (`P2-04`), `(reconciled_at, id)` index (`P2-05`) | **Schema & API Behavior: User-Approved (Option A). Rev.7 Protocol Design: Pending Stage 1 Design Approval. Implementation: Pending Stage 2. Real Integration Validation: Pre-PR / Stage 4 Gate.** | Separates `baseKey` & `inflightKey` under `{<tenantId>:<YYYY-MM-DD>}` Hash Tag (incl. `relKey`), fixes Branch B deferred `HDEL`, adds worker fallback & `(reconciled_at, id)` index. Corrects approval sequence (no circular dependency requiring Stage 2 tests before Stage 1 design approval). | Verified by 17 real MySQL `8.0.16+` + Redis concurrency tests before PR readiness. |
| **Rev.7 Review Findings (`P1-01`–`P1-05`, `P2-01`–`P2-12`)** | 5 High-priority & 12 Important technical review findings from Rev.6 review | **Proposed in Rev.7 Draft — Pending User Review & Approval** (`P2-01`, `P2-06`, `P2-07`, `P2-10` incorporate confirmed technical strategies from review brief). | Integrated directly into Sections A–L with full traceability in Appendix N. | No conflict with any confirmed decision; minor operational defaults surfaced in Section J.2 & Deliverable 6. |

---

## L. Implementation Sequence (Executes ONLY After Rev.7 Approval, Final Save, Separate Explicit Stage 1 Approval & Feature Branch Creation)

| Stage | Files | Dependencies | Expected Changes | Tests (Authoring / Execution Gate) | Completion Criteria |
|---|---|---|---|---|---|
| **S1: Schema, Migration & Tenant Scope** | `prisma/schema/send.prisma`, `prisma/schema/identity.prisma`, `prisma/migrations/<ts>_send_messages_events_suppressions_usage/migration.sql`, `prisma/README.md`, `src/core/db/tenant-scope.ts` | `UQ-2`, `UQ-4(b)`, `RQ-3`, `RQ-4(1)`, `PQ-1` (A), `PQ-2` (A), `P1-05`, `P2-05`, `P2-08` | Add `SendMessage` (`sending`, `claim_token`, `claimed_until`, index `(status, created_at, id)`; **no `delivery_attempts`**, **no refund columns**), `SendEvent`, `Suppression`, `SendUsageDaily` (exact Schema Lessons columns), non-partitioned `SendQuotaRefund` (`PQ-2` A + **`(reconciled_at, id)`** & `(tenant_id, quota_day, id)` indexes per `P2-05`); leave `SendIdempotency` unchanged (`PQ-1` A); monthly `RANGE COLUMNS` SQL, `active_email` VIRTUAL + UNIQUE, all CHECKs (documenting **MySQL `8.0.16+`** minimum in `prisma/README.md`, `P1-05`), `"SendEvent"` in `PLATFORM_GLOBAL_MODELS`. | `npx prisma validate` (Stage 2) + TG-6 real MySQL `8.0.16+` `ENFORCED='YES'` & `EXPLAIN` suite (Pre-PR gate) | Schema validates with 0 errors; no `prisma generate`/`migrate` executed by agent. |
| **S2: Core Errors, Logging, Encryption & `AbortSignal`-Enabled ObjectStorage** | `src/core/errors/error-codes.ts`, `messages.en.ts`, `messages.ar.ts`, `src/core/http/error-handler.ts`, `src/core/logger/logger.ts`, `src/core/security/encryption.ts`, `src/integrations/object-storage/object-storage.interface.ts`, `local.storage.ts`, `s3.storage.ts` | `D5.2`, `UQ-5(a)/(b)`, `P1-01`, `P1-02` | Add 4 error codes; fix `errorHandler` for `413` & `429 Retry-After`; add body/attachment redaction; add `encryptBuffer`/`decryptBuffer`; extend `ObjectStorage` (`put`/`get`/`delete`/`list`) with `{ signal?: AbortSignal }`; pass `{ abortSignal }` to AWS SDK v3 `S3Client` (memoized) & handle body-stream abort; update `localStorage.put` to atomic `.tmp.<uuid>` + rename with `{ signal }` & `localStorage.get` with `{ signal }`; fix `get()` 404 vs transient errors. | `error-handler.test.ts`, `encryption.test.ts`, `local.storage.test.ts`, `logger.redaction.test.ts` (Stage 2) | Real `AbortSignal` cancellation verified on `localStorage` and S3 SDK calls; transient errors never masked as 404. |
| **S3: MailServer `submit` & `getSubmissionStatus` With `AbortSignal`** | `src/integrations/mail-server/mail-server.interface.ts`, `fake.mail-server.ts`, `index.ts` | `UQ-3`, `P1-01`, `P2-03` | Add `SubmitMessageInput`, `SubmitMessageResult`, `MailServerSubmissionError`, `submit(input, { signal })`, `getSubmissionStatus(messageId, { signal })` with `[REAL-MS]` normative contract (incl. `>= 24h` / recommended `>= 72h–7d` retention horizon docs); implement deduplicating `FakeMailServer` honoring `AbortSignal` + accept-then-hang simulation + metadata-only call log. | `fake.mail-server.test.ts` (Stage 2) | Deduplication, `AbortSignal` cancellation, error classification, status lookup, and `reset()` verified. |
| **S4: Domains Boundary & Hardened Hash-Tagged Quota Engine** | `src/modules/domains/domains/domains.public.ts`, `src/modules/send/tiers/tier.repository.ts`, `tier.service.ts` | `UQ-4(a)/(b)`, `UQ-6(a)/(b)`, `RQ-1`, `RQ-2`, `RQ-4`, `PQ-2`, `P1-04`, `P2-10` | Add fail-closed `findDomainByNameForTenant`; harden `isSendable()`; delete `isVerifiedDomain()`; add batch `findVerifiedRecipients()` (`trim().toLowerCase()`); implement two-component Redis quota using **Hash-Tagged keys `send:quota:{<tenantId>:<YYYY-MM-DD>}:base\|inflight\|wm\|rel:cancel:<messageId>` (`P1-04`)** across all 7 Lua scripts (incl. Branch B deferred `HDEL` + `LUA_RAISE_QUOTA_FLOOR(..., completedReservationId?)`), `readQuotaSnapshot` (`FOR SHARE`), production fail-closed `503`, and `retryAfterSeconds` (no daily refund cap). | `tier.service.test.ts` (Stage 2) + TG-5 real Redis/MySQL suite (Pre-PR gate) | Unit tests pass incl. Hash-Tag slot assertions, Branch B resync, `95/100/reserve 10/floor raise/reject/release`, prod `503`, and midnight rollover. |
| **S5: Bounded Payload Store & Email Repository** | `src/modules/send/emails/email-payload.store.ts`, `src/modules/send/emails/email.repository.ts` | S1, S2, `PQ-1` (A), `IQ-1` (1A), `IQ-2` (2A), `Option 3-A`, `PQ-2` (A), `P1-02`, `P2-01`, `P2-05`, `P2-08`, `P2-10` | Implement `EmailPayloadStore` (`8 MiB` single / `16 MiB` batch storage caps + `60s`/`120s` `AbortSignal` deadlines, `P1-02`) and `PrismaEmailRepository` (raw-SQL `NOW(3)` `send_idempotency` exact 2-path atomic reclaim, 20s heartbeat, acceptance-anchored `expires_at = NOW(3)+24h` [`P2-01`], fenced cleanup; single/batch tx + guarded `send_usage_daily.sent` + `(sent, maxRefundId)`; tenant-scoped get + ordered events; atomic cancel + `RQ-2` eligible `X`-lock `sent` decrement + `send_quota_refunds` insert; DB worker claim/fenced finalization returning `affectedRows`; normalized active suppression query; cursor-paginated `(created_at, id)` reconciler [`P2-08`] & `FOR SHARE` snapshot queries; read-only `send_idempotency` stats query [`P2-12`]) with explicit TS interfaces. | Exercised in S6, S7 & TG-4/TG-5/TG-6 real MySQL suites | `npm run typecheck` and `npm run check:circular` pass cleanly. |
| **S6: Email Schemas, Service, Controller & Routes** | `src/modules/send/emails/email.schemas.ts`, `email.service.ts`, `email.controller.ts`, `email.routes.ts` | S2, S4, S5, `D2-C`, `D3`, `D4-A`, `UQ-1`, `RQ-1`, `RQ-2`, `PQ-1`, `IQ-1`, `IQ-2`, `Option 3-A`, `PQ-2`, `P1-02`, `P1-03`, `P2-01`, `P2-02`, `P2-08`, `P2-09`, `P2-10`, `P2-11` | Update `sendEmailSchema` (D3 + `P2-11` RFC 2045 MIME & RFC 5322 header-injection validation), `sendBatchEmailSchema`, `emailIdParamSchema`; implement shared `normalizeEmailAddress()` (`P2-10`) & `computeIdempotencyHash()` canonical JSON (`P2-09`); refactor `email.service.ts` (remove memory fallback, `IQ-1` 1A + `IQ-2` 2A 2-path reclaim, `P2-02` heartbeat stop+await handoff before authoritative fenced finalization + `P2-01` acceptance-anchored `expires_at`, bounded `60s`/`120s` upload deadlines [`P1-02`], `removeOnFail: false` on `send-delivery` enqueue [`P2-08`], `LUA_COMMIT_QUOTA` + Branch B resync, single + partial `sendBatch` `202`/`207`, `getEmail` exposing `sending`, `cancelEmail` with MySQL-authoritative `RQ-2` refund + `PQ-2` ledger + Hash-Tagged `relKey` + fenced payload delete); remove `flexibleSendAuth` and wire all 4 API-key routes. | `email.schemas.test.ts`, `email.service.test.ts`, `email.routes.test.ts`, `schema-localization.test.ts` (Stage 2) | All TG-1 & TG-3 unit/mocked-integration suites pass. |
| **S7: Bounded Worker Jobs, Reconcilers, Fallbacks, 60m Orphan Cleaner & Growth Telemetry** | `src/modules/send/send.jobs.ts`, `src/modules/send/index.ts`, `src/core/queue/schedules.ts`, `src/core/queue/queues.ts`, `src/apps/worker.ts` | S3, S5, S6, `UQ-1`, `UQ-2`, `UQ-3`, `RQ-3`, `RQ-4(2)`, `Option 3-A`, `PQ-2`, `P1-01`, `P1-02`, `P1-03`, `P2-04`, `P2-08`, `P2-12` | Implement `processSendDeliveryJob` (monotonic TX-1 anchor, `30s` preflight, `30s` `ObjectStorage.get`, `>= 90s` pre-submit lease gate, `60s` `MailServer.submit`, `15s` probe, real `AbortSignal`, NO Worker heartbeat [`P1-01`], strict `affectedRows === 1` before EVERY payload deletion [`P1-03`]); cursor-paginated `reconcileSendDelivery` + `removeOnFail: false` + `maxStalledCount` reconciliation (`P2-08`); `reconcileSendQuota` (Phase 1 `(reconciled_at, id)` + Hash-Tagged `relKey`, Phase 2 `FOR SHARE`, Phase 3 7d pruning) + **worker startup & 5-min `setInterval` fallback (`P2-04`)**; `cleanupOrphanSendPayloads` (**60-min grace** independent of `send_idempotency`, `P1-02` + daily read-only `send_idempotency` growth telemetry, `P2-12`, **zero purge job**); wire `QUEUE_NAMES.SEND_DELIVERY` & fallbacks in `worker.ts`. | `send.jobs.test.ts` (Stage 2) + TG-2/TG-3/TG-7 suites | All Worker deadline, `AbortSignal`, fenced deletion, cursor pagination, stalled-job, fallback, and 60m orphan-cleaner tests pass. |
| **S8: Real MySQL `8.0.16+` / Redis Integration Harness, Verification & Documentation** | `jest.integration.config.ts`, `package.json` (`test:integration:real`), `tests/setup/send-integration-helpers.ts`, `tests/integration/send/idempotency.integration.test.ts`, `quota-reconciliation.integration.test.ts`, `send-constraints.integration.test.ts`, `AGENT/features/send-emails/IMPLEMENTATION_REPORT.md`, `AGENT/PR/send-emails.md`, `AGENT/api/testing/send-emails-api.md` (+ `send-tiers-api.md`, `api-inventory.md`), `AGENT/project-context/*` | S1–S7, `P1-04`, `P1-05`, `P2-05`, `P2-06`, `P2-07` | Add `jest.integration.config.ts` (`maxWorkers: 1` [`P2-07`], no global mocks, localhost guards on `DATABASE_URL_TEST` & `REDIS_URL_TEST`), FK-ordered cleanup (`P2-06`), and author TG-4, TG-5, TG-6, TG-7 real integration suites. Run permitted Stage 2 checks (`prisma validate`, `check:circular`, `typecheck`, `lint`, `build`, `test:unit`, `test:integration`). Document operator/Pre-PR execution of `npm run db:migrate` + `npm run db:generate` + `npm run test:integration:real` against MySQL `8.0.16+` & Redis 7+. Author report, 10-section PR doc, API docs (incl. F.3 `sending → queued`), and project-context updates; stop before Stage 3. | Stage 2: offline checks & unit/mocked tests; Pre-PR / Stage 4 Gate: `npm run test:integration:real` | 0 circular deps, clean lint/typecheck/build/unit tests; Pre-PR gate passes real MySQL `8.0.16+` & real Redis suites before PR merge readiness. |

---

## Appendix M. Rev.6 → Rev.7 Change Log

| Finding / Item | Rev.6 Section | Rev.7 Section | What Changed | Why It Changed | Schema Impact | API Impact | Ops Impact | Category / New Decision? |
|---|---|---|---|---|---|---|---|---|
| **P1-01** | C.2, D (9), G, I.1, L | C.2, D (9), G, I.3 (TG-2), L (S2/S3/S7) | Defined monotonic TX-1 deadline (`300s`), `30s` preflight, `30s` `ObjectStorage.get`, `60s` `MailServer.submit`, `15s` probe, `>= 90s` pre-submit gate, real `AbortSignal` (no `Promise.race` alone), NO new Worker heartbeat, and `outcome_unknown` on timeout/abort. | Prevented slow Workers from outliving `claimed_until` and colliding with reclaiming Workers without adding unnecessary heartbeat complexity. | None | None | High (predictable bounded Worker runs) | **Technical correction + Proposed limits** (pending user approval) |
| **P1-02** | C.5 (9), C.6.1, D (5,10), F.2, G, I.1, J.2 | C.5 (9), C.6.1, D (5,10), F.2, G, I.3 (TG-3), J.2 | Decoupled orphan protection from `send_idempotency`; added `60s` single / `120s` batch upload deadlines with real `AbortSignal`, `8 MiB` single / `16 MiB` batch storage caps, atomic `PutObject`/temp-rename + multipart lifecycle rule, and **60-min** orphan grace (up from 15m). | Unkeyed requests have no `send_idempotency` rows; 10 MiB HTTP cap does not prove all upload paths are bounded; 15m grace was too tight for slow uploads/clock skew. | None | None (`503` on upload timeout; `422`/`413` on size cap) | High (safe cleanup for keyed & unkeyed uploads) | **Technical correction + Proposed limits** (pending user approval) |
| **P1-03** | C.1, C.2 (3), D (9), G, I.1 | C.1, C.2 (3), C.4.1, D (8,9), G, I.3 (TG-2/TG-7) | Required `affectedRows === 1` from ownership/status-fenced DB finalization before EVERY payload deletion across Worker, Reconciler Pass 1/2, and Delete. | Prevented a stale Worker from deleting an `ObjectStorage` payload still needed by a reclaiming Worker. | None | None | High (eliminates payload data loss under race) | **Technical correction** |
| **P1-04** | C.4.1, C.4.2, D, G, H.1, I.2, L (S4) | C.4.1, C.4.2, C.4.3, D, G, H.1, I.3 (TG-5), J.2, L (S4) | Unified ALL 4 quota keys — `base`, `inflight`, `wm`, AND `rel:cancel:<messageId>` — under `{<tenantId>:<YYYY-MM-DD>}` Hash Tag; audited all 7 Lua scripts & `(tenantId, quotaDay)` sources; documented Standalone + Cluster support. | `LUA_APPLY_REFUND` touches `baseKey`, `wmKey`, and `relKey` together; omitting Hash Tag on `relKey` causes `CROSSSLOT` errors on Redis Cluster. | None | None | Medium (Cluster-safe; 48h deploy key rollover) | **Technical correction** (Cluster CI target surfaced as Q-REV7-1) |
| **P1-05** | E, I.2, J.2 | A.1, E, E.2, I.2, I.3 (TG-6), J.2, L (S1/S8) | Raised minimum MySQL version from `8.0+` to **`8.0.16+`**; required `INFORMATION_SCHEMA` `ENFORCED='YES'` + negative-write rejection tests. | MySQL `< 8.0.16` parses and silently ignores `CHECK` constraints; migration success alone does not prove enforcement. | None (version requirement only) | None | Medium (deployment prereq) | **Technical correction** |
| **P2-01** | C.5 (10), C.6.1, D (6), H.2 | B.2, C.5 (10), C.6.1, D (6), H.2, I.3 (TG-4) | Anchored 24h `expires_at` to successful acceptance (`expires_at = TIMESTAMPADD(HOUR, 24, NOW(3))` inside acceptance tx); distinguished 60s pending timeout vs 24h accepted TTL. | Eliminated ambiguity between acquisition-time vs acceptance-time 24h anchor while preserving `IQ-2` Option 2A predicates unchanged. | None | Clarification only (consistent 24h window from acceptance) | Low | **Confirmed technical clarification** |
| **P2-02** | C.5 (9–10), C.6.1, D (6), H.2 | C.5 (9–10), C.6.1, D (6), H.2, I.3 (TG-4) | Added stop+await handoff (`clearInterval` + `await inFlightHeartbeatPromise`) before acceptance tx; distinguished transient DB errors from confirmed ownership loss; made fenced TX `UPDATE` authoritative. | Prevented an in-flight heartbeat racing with finalization (`pending → accepted`) from returning `affectedRows === 0` and falsely signalling ownership loss. | None | None | Medium (prevents false aborts) | **Technical correction** (preserves `PQ-1` A) |
| **P2-03** | C.3, G, J.2 | A.3, C.3, G, J.2 | Defined normal vs 31-day recovery horizon vs `>= 24h` (recommended `>= 72h–7d`) MTA dedupe retention; specified `"unknown"` behavior and documented residual duplicate risk after >24h outages. | Prevented false assumption that 24h MTA retention prevents duplicates across prolonged outages. | None | None | Low (documented risk) | **Clarification + New assumption** |
| **P2-04** | C.4.2, D (10), G, L (S7) | C.4.2, D (10), G, I.3 (TG-5/TG-7), L (S7) | Added worker startup + 5-min `setInterval` fallback for `send-quota-reconcile`, coordinated with BullMQ via `system_locks` `FOR UPDATE NOWAIT` + 4-min coalescing check. | Redis flush deletes BullMQ repeatable schedules while worker keeps running; fallback preserves 5-min cadence (`RQ-4(2)`) automatically. | None | None | High (resilient to Redis flush) | **Technical correction** |
| **P2-05** | C.4.1, C.4.2, E.1, E.2 | C.4.1, C.4.2, E.1, E.2, I.3 (TG-6), L (S1) | Replaced `send_quota_refunds (reconciled_at, quota_day, id)` with `(reconciled_at, id)`; adjusted Phase 3 pruning to `reconciled_at < NOW(3) - INTERVAL 7 DAY`; added real MySQL `EXPLAIN` test requirement. | Eliminates `Using filesort` on Phase 1 `WHERE reconciled_at IS NULL ORDER BY id ASC LIMIT 500` without adding extra indexes or changing ledger architecture. | **Index tuning only** (same columns/table) | None | Medium (query perf) | **Technical correction + Proposed index** (pending Stage 1 approval) |
| **P2-06** | I.2 | I.2, L (S8) | Specified explicit child→parent FK-ordered DB cleanup (or localhost-guarded `FOREIGN_KEY_CHECKS = 0` + `TRUNCATE` in `try/finally`). | Prevents FK constraint failures during integration test cleanup while protecting non-test DBs. | None | None | Test infra only | **Confirmed technical correction** |
| **P2-07** | I.2 | I.1, I.2, L (S8) | Mandated `maxWorkers: 1` serial execution in `jest.integration.config.ts`. | Prevents parallel Jest workers from wiping each other's Redis keys via `FLUSHDB`. | None | None | Test infra only | **Confirmed technical correction** |
| **P2-08** | C.1, C.2, G, J.1 | B.3 (F19), C.1, G, I.3 (TG-7), J.1, L (S1/S6/S7) | Unified BullMQ normal attempts vs `maxStalledCount` failure semantics; required `removeOnFail: false` on `send-delivery` (fixing `queues.ts` `count: 5000` eviction); required Pass 1 `(created_at, id)` cursor pagination + `(status, created_at, id)` index. | Prevents failed-job eviction causing bogus re-enqueues, prevents >200 future scheduled rows starving recovery, and states attempt ceiling honestly. | Minor index suffix (`id` explicit) | None | High (prevents starvation & re-send loops) | **Technical correction** (preserves `RQ-3`) |
| **P2-09** | C.5 (3), H.2 | C.5 (3), D (2), H.2, I.3 (TG-1), L (S6) | Specified single deterministic `canonicalizeJson` + `computeIdempotencyHash` (sorted object keys, `undefined` omitted vs `null` preserved, array order preserved — NEVER sorting `messages[]`, verbatim strings, exact included/excluded fields). | Eliminated inconsistency between C.5 and H.2 and guaranteed identical hashing across single and batch paths while preserving `RQ-1a` batch order. | None | Clarification only (deterministic conflict detection) | None | **Technical correction / Clarification** |
| **P2-10** | C.4, C.5 (5), F.2 | C.4, C.4.1, C.5 (5), D (3), F.2, I.3 (TG-1), L (S4–S6) | Standardized `normalizeEmailAddress(e) = e.trim().toLowerCase()` across quota counting, trial verification, API/Worker suppressions, and `DELETE` refund calculation (verified aligned with `tier.repository.ts:174`). | Eliminated inconsistency on whitespace/case duplicates across `to`/`cc`/`bcc` while preserving `UQ-6(a)`. | None | Clarification only (consistent dedupe/counting) | None | **Confirmed technical correction** |
| **P2-11** | F.2 | F.2, I.3 (TG-1), L (S6) | Added strict RFC 2045 `contentType` regex, RFC 5322 header name (`^[A-Za-z0-9-]+$`, 1–78) & value (max 998, no CR/LF/ctrl) validation, expanded prohibited envelope/auth/MIME header blocklist, and strict `filename`/`subject` control-char rejection. | Prevents CRLF header injection and MIME smuggling across both single and batch paths. | None | Stricter `422` rejection of malformed/malicious MIME & headers | Security hardening | **Technical correction** |
| **P2-12** | C.6.3, G, J.2 | A.1, C.6.3, D (10), G, I.3 (TG-3), J.2, L (S5/S7) | Added daily read-only `send_idempotency` size/row/growth telemetry (`INFORMATION_SCHEMA.TABLES`) + review alert thresholds (`> 1M` rows / `> 1 GiB` / `> 100 MiB/day`) with zero deletions. | Provides operational visibility into unbounded table growth while strictly honoring `Option 3-A` (no purge job). | None | None | Medium (observability) | **Proposed operational detail** (pending user approval; preserves `Option 3-A`) |
| **PQ-2 Gates** | Status, A.3, B, C.4.2, J.0, K, L | Status, A.3, B.2, C.4.2, I, J.0, K, L | Removed circular prerequisite requiring `npm run test:integration:real` before Stage 1 design approval; cleanly separated Stage 1 Design Approval → Stage 2 Implementation → Pre-PR / Stage 4 Real Integration Validation; enumerated all 14 invariants & 17 real test scenarios. | Resolved circular workflow blocker while preserving real MySQL/Redis validation as a mandatory Pre-PR gate aligned with `AGENT/TASK_INSTRUCTIONS.md`. | None | None | Governance / workflow | **Workflow & Governance correction** |

---

## Appendix N. Finding-to-Section Traceability Matrix

| Finding ID | Issue | Rev.7 Section(s) | Proposed Resolution | Required Future Tests | Status |
|---|---|---|---|---|---|
| **P1-01** | Worker 5-min claim lease lacked bounded per-op deadlines, real `AbortSignal`, and pre-submit gate | A.1, A.2, B.2, C.2, D (9), G, I.3, L (S2/S3/S7) | Monotonic TX-1 anchor (`300s`), `30s` preflight, `30s` `ObjectStorage.get`, `60s` `MailServer.submit`, `15s` probe, mandatory `remainingLeaseMs >= 90_000` gate, real `AbortSignal` (not `Promise.race` alone), NO new Worker heartbeat, timeout → `outcome_unknown` (At-Least-Once). | TG-2 (8 scenarios: 30s storage, 60s submit, `<90s` lease, slow preflight, lost ownership, stale Worker blocked, MTA accept+client timeout, `outcome_unknown`). | Addressed in Rev.7 Draft |
| **P1-02** | Orphan cleaner relied on `send_idempotency` (missing for unkeyed requests) & 15m grace / conflated 10 MiB HTTP cap | A.1, A.2, B.2, C.5 (9), C.6.1, D (5,10), F.2, G, I.3, J.2, L (S2/S5/S7) | Hard upload deadlines (`60s` single, `120s` batch) with real `AbortSignal`, distinct storage caps (`8 MiB` single / `16 MiB` batch), atomic `PutObject`/temp-rename + multipart lifecycle rule, **60-min** orphan grace protecting keyed & unkeyed uploads alike, honest timing analysis. | TG-3 (8 scenarios: 60s single, 120s batch, SDK abort, active upload vs cleaner, aborted upload vs cleaner, keyed vs unkeyed parity, partial/multipart cleanup, completed upload pre-DB finalize). | Addressed in Rev.7 Draft |
| **P1-03** | Payload deletion on failure/cleanup paths lacked universal `affectedRows === 1` ownership fencing | A.2, B.2, C.1, C.2 (3), C.4.1, D (8,9), G, I.3, L (S7) | Mandatory `affectedRows === 1` check on ownership/status-fenced DB finalization before EVERY payload deletion (Worker sent/suppressed/permanent fail/final attempt, Reconciler Pass 1/2, Delete). | TG-2 & TG-7 (5 scenarios: stale Worker post-loss delete blocked, new Worker keeps ownership, `affectedRows === 0`, payload intact for owner, all paths fenced). | Addressed in Rev.7 Draft |
| **P1-04** | Multi-key Lua scripts lacked Redis Cluster Hash Tag (especially `relKey` in `LUA_APPLY_REFUND`) | A.1, A.2, B.2, C.4.1, C.4.2, C.4.3, D, G, H.1, I.3, J.2, L (S4) | Unified `{<tenantId>:<YYYY-MM-DD>}` Hash Tag on ALL 4 keys (`base`, `inflight`, `wm`, `rel:cancel:<messageId>`); audited all 7 Lua scripts & authoritative `(tenantId, quotaDay)` sources; documented Standalone + Cluster support. | TG-5 (slot validation across all 7 scripts, real Redis execution, refund w/ `relKey`, zero `CROSSSLOT`, Cluster run if Cluster supported). | Addressed in Rev.7 Draft (Cluster CI target in Q-REV7-1) |
| **P1-05** | Plan said MySQL `8.0+`, but `< 8.0.16` ignores `CHECK` constraints | A.1, A.2, B.2, E, E.2, I.2, I.3, J.2, L (S1/S8) | Specified **MySQL `8.0.16+`** minimum; required `INFORMATION_SCHEMA` `ENFORCED='YES'` check + negative-write rejection tests. | TG-6 (`SELECT VERSION()`, `ENFORCED='YES'`, invalid inserts/updates rejected with `ER_CHECK_CONSTRAINT_VIOLATED`). | Addressed in Rev.7 Draft |
| **P2-01** | Ambiguous 24h `expires_at` anchor (acquisition vs acceptance) | B.1, B.2, C.5 (10), C.6.1, D (6), H.2, I.3, L (S5/S6) | Atomically set `expires_at = TIMESTAMPADD(HOUR, 24, NOW(3))` inside acceptance tx; distinguished 60s pending staleness vs 24h accepted TTL; preserved `IQ-2` Option 2A predicates. | TG-4 (`expires_at` verified anchored to acceptance commit timestamp + 24h). | Addressed in Rev.7 Draft |
| **P2-02** | In-flight idempotency heartbeat could race with finalization & misread `affectedRows === 0` | B.2, C.5 (9–10), C.6.1, D (6), H.2, I.3, L (S6) | Stop scheduling heartbeats + `await inFlightHeartbeatPromise` before acceptance tx; distinguish transient DB errors vs active ownership loss; fenced TX `UPDATE` is authoritative (`PQ-1` A preserved). | TG-4 (in-flight heartbeat awaited before finalization; no false ownership-loss error). | Addressed in Rev.7 Draft |
| **P2-03** | 24h MTA dedupe retention vs prolonged recovery horizon | A.3, C.3, G, J.2, K | Defined normal vs 31-day recovery horizon, `>= 24h` (recommended `>= 72h–7d`) MTA dedupe window, `"unknown"` retry behavior, and residual duplicate risk (preserves `UQ-3`, no Exactly-Once claim). | TG-2 / `fake.mail-server.test.ts` (`outcome_unknown` + `"unknown"` status probe). | Addressed in Rev.7 Draft |
| **P2-04** | `send-quota-reconcile` repeat job lost after Redis flush | B.2, C.4.2, D (10), G, I.3, L (S7) | Added worker startup + 5-min `setInterval` fallback coordinated via `system_locks` `FOR UPDATE NOWAIT` + 4-min coalescing check, preserving `RQ-4(2)` 5-min cadence. | TG-5 & TG-7 (Redis flush drops repeatables → fallback recovers quotas without duplicate runs). | Addressed in Rev.7 Draft |
| **P2-05** | `send_quota_refunds (reconciled_at, quota_day, id)` suboptimal for `WHERE reconciled_at IS NULL ORDER BY id ASC LIMIT 500` | C.4.1, C.4.2, E.1, E.2, I.3, L (S1/S8) | Replaced with `(reconciled_at, id)` (eliminates filesort on Phase 1 & serves Phase 3 pruning); kept `(tenant_id, quota_day, id)` for `readQuotaSnapshot`; added `EXPLAIN` verification. | TG-6 (real MySQL `EXPLAIN` asserting index usage & zero `Using filesort`). | Addressed in Rev.7 Draft |
| **P2-06** | Integration DB `TRUNCATE` cleanup could fail on FK constraints | I.2, L (S8) | Explicit child→parent FK-ordered `DELETE` (or localhost-guarded `SET FOREIGN_KEY_CHECKS = 0` + `TRUNCATE` in `try/finally`). | Harness verification in TG-4/TG-5/TG-6. | Addressed in Rev.7 Draft |
| **P2-07** | Parallel Jest workers running `FLUSHDB` could clobber each other | I.1, I.2, L (S8) | Configured `maxWorkers: 1` serial execution in `jest.integration.config.ts` on localhost-guarded Redis DB `/15`. | Harness configuration in TG-4/TG-5/TG-6/TG-7. | Addressed in Rev.7 Draft |
| **P2-08** | BullMQ `attempts: 5` vs `maxStalledCount`, `removeOnFail` eviction, and Pass 1 200-row starvation | B.3 (F19), C.1, G, I.3, J.1, L (S1/S6/S7) | Unified attempts vs `maxStalledCount` across C.1/G/J.1; set `removeOnFail: false` on `send-delivery`; required Pass 1 full `(created_at, id)` cursor pagination + `(status, created_at, id)` index (`RQ-3` preserved). | TG-7 (`>200` future scheduled cursor pagination, repeated stalled jobs, retry exhaustion, `removeOnFail: false`). | Addressed in Rev.7 Draft |
| **P2-09** | Batch fingerprint canonicalization underspecified between C.5 and H.2 | C.5 (3), D (2), H.2, I.3, L (S6) | Defined one deterministic `canonicalizeJson` + `computeIdempotencyHash` (sorted keys, `null` vs omitted, batch array order preserved, verbatim strings, exact included/excluded fields). | TG-1 (key order equivalence, `null` vs omitted, batch order sensitivity, single-vs-batch isolation). | Addressed in Rev.7 Draft |
| **P2-10** | Recipient normalization rules underspecified across quota/trial/suppression/refund | C.4, C.4.1, C.5 (5), D (3), F.2, I.3, L (S4–S6) | Standardized `normalizeEmailAddress(e) = e.trim().toLowerCase()` across all 4 paths (aligned with `tier.repository.ts:174`; invalid rejected by Zod first; preserves `UQ-6(a)`). | TG-1 (whitespace, mixed-case, cross-`to`/`cc`/`bcc` duplicates, invalid addresses across quota/trial/suppression/refund). | Addressed in Rev.7 Draft |
| **P2-11** | `contentType` max length alone insufficient against invalid MIME / header injection | F.2, I.3, L (S6) | Strict RFC 2045 `contentType` regex, RFC 5322 header name/value validation, expanded prohibited envelope/auth/MIME header blocklist, control-char rejection on `subject`/`filename` across single & batch. | TG-1 (malformed MIME, CRLF injection, reserved MIME headers, batch per-item enforcement). | Addressed in Rev.7 Draft |
| **P2-12** | Unbounded `send_idempotency` table growth lacked monitoring | A.1, C.6.3, D (10), G, I.3, J.2, L (S5/S7) | Added daily read-only `INFORMATION_SCHEMA.TABLES` size/row/growth telemetry + alert review thresholds (`> 1M` rows / `> 1 GiB` / `> 100 MiB/day`), preserving `Option 3-A` (zero purge job). | TG-3 (growth telemetry logs stats & alerts without deleting any `send_idempotency` rows). | Addressed in Rev.7 Draft |
| **PQ-2 Protocol & Approval Sequence** | Circular dependency requiring real integration tests before Stage 1 design approval | Status, A.3, B.2, C.4.2, I, J.0, K, L | Separated Stage 1 Design Approval (based on full protocol/Lua review — no real test prerequisite) → Stage 2 Implementation → Pre-PR / Stage 4 `npm run test:integration:real`; documented all 14 invariants & 17 real concurrency tests. | TG-5 (17 real MySQL `8.0.16+` + Redis concurrency scenarios executed as Pre-PR validation gate). | Addressed in Rev.7 Draft |

---

## Appendix O. Confirmed-Decisions Preservation Checklist

| Confirmed Decision | Where in Rev.7 Draft | Semantics Unchanged? | Contradiction Check | Confirmation (No Unapproved Change) |
|---|---|---|---|---|
| **PQ-1 (Option A)** | B.1, C.6.1, D (2,4,6), E.1, H.2, I.3 (TG-4), L (S1/S5/S6) | **Yes — 100% Unchanged** | Checked against `P2-01`, `P2-02`, `P1-01` (Worker claim remains separate) | Zero columns added to `send_idempotency`; `message_id` token + `updated_at` 20s `NOW(3)` heartbeat + fenced commit/cleanup preserved. |
| **IQ-1 (Option 1A)** | B.1, C.5 (3), C.6.1, D (2), H.2, I.3 (TG-4), K | **Yes — 100% Unchanged** | Checked all SQL/Mermaid/service paths | `status = 'failed'` is NEVER reclaimed; always returns `422 IDEMPOTENCY_KEY_REUSED`. |
| **IQ-2 (Option 2A)** | B.1, C.5 (3), C.6.1, C.6.2, D (2,4), H.2, I.3 (TG-4), K | **Yes — 100% Unchanged** | Checked against `P2-01` & `Option 3-A`; all 8 post-24h risks retained; NOT Duplicate-Safe / NOT Exactly-Once | Exact two reclaim predicates preserved verbatim; zero hidden deduplication safeguard added. |
| **Option 3-A** | A.1, B.1, C.6.3, D (10), G, J.2, K, L (S7) | **Yes — 100% Unchanged** | Checked against `P2-12` (monitoring is strictly read-only, zero deletions) | Zero `send_idempotency` purge job or 30-day idempotency retention added; 30-day window refers strictly to `send_messages`. |
| **UQ-1 (Option A)** | B.1, C.1, C.4.3, C.5 (10–11), D (6–7), H.1, K | **Yes — 100% Unchanged** | Checked against `P2-08` & `PQ-2` | MySQL commit remains acceptance point; post-commit queue failure retains row/quota & recovers via reconciler. |
| **UQ-2 (Option A)** | B.1, C.2, D (9), E.1, F.3, G, K | **Yes — 100% Unchanged** | Checked against `P1-01`, `P1-03`, `PQ-1` | DB `sending` + `claim_token` + `claimed_until` preserved; publicly exposed with non-monotonic `sending → queued` note in F.3; distinct from `PQ-1`. |
| **UQ-3 (Option A)** | B.1, C.3, G, J.1, J.2, K | **Yes — 100% Unchanged** | Checked against `P1-01` & `P2-03` | At-Least-Once targeting 5 BullMQ attempts, `getSubmissionStatus` probe, NO Exactly-Once claim, NO DB attempt counter. |
| **UQ-4(a) & UQ-4(b)** | B.1, C.4, C.4.1, C.4.2, D (4,8), E.1, K | **Yes — 100% Unchanged** | Checked against `PQ-2`, `P1-04`, `P2-04` | Eligible cancel refunds only (`RQ-2`); prod Redis failure fails closed `503`; `send_usage_daily` included. |
| **UQ-5(a) & UQ-5(b)** | B.1, C.5 (1,9), D (1,5), F.2, K, L (S2) | **Yes — 100% Unchanged** | Checked against `P1-02` | `10 MiB` Express cap → `413 PAYLOAD_TOO_LARGE` preserved (with separate storage upload caps added); binary AES-256-GCM `encryptBuffer`/`decryptBuffer` preserved. |
| **UQ-6(a), (b), (c)** | B.1, C.2, C.4, C.5 (5), D (1,3,9), F.2, G, K | **Yes — 100% Unchanged** | Checked against `P2-10` | Unique recipients `to ∪ cc ∪ bcc` (`trim().toLowerCase()`); hardened `isSendable()` in API & Worker; 60s `tenantStatus` Redis cache + fresh Worker DB check. |
| **RQ-1(a) & RQ-1(b)** | B.1, C.5, F.3, H.1, H.2, K | **Yes — 100% Unchanged** | Checked against `P2-09` (batch array order strictly preserved) | In-order incremental batch reservation; exhausted items `429` + `Retry-After`; 0-accepted returns `207` with 0 quota & no `accepted` idempotency row. |
| **RQ-2** | B.1, C.4, C.4.1, D (8), F.3, K | **Yes — 100% Unchanged** | Checked against `P2-10` & `PQ-2` | Same UTC day AND `>= 60s` before `scheduledAt` against MySQL `NOW(3)`; zero daily refund cap. |
| **RQ-3 (Rejected)** | B.1, C.1, C.2, E.1, G, J.1, K | **Yes — 100% Unchanged** | Checked against `P2-08` | Zero `delivery_attempts` or substitute DB attempt counter. |
| **RQ-4(1) & RQ-4(2)** | B.1, C.4, C.4.2, E.1, G, K | **Yes — 100% Unchanged** | Checked against `P2-04` (fallback preserves 5-min cadence) | Reuses `send_usage_daily.sent` (0 extra columns); 5-minute `send-quota-reconcile` schedule preserved. |
| **PQ-2 (Option A)** | B.1, C.4.1, C.4.2, E.1, E.2, J.0, K | **Yes — 100% Unchanged** | Checked against `P1-04`, `P2-04`, `P2-05` (only index tuned; columns/architecture identical) | Non-partitioned `send_quota_refunds` ledger + Redis watermark; 0 extra columns on `send_usage_daily`/`send_messages`; design vs impl vs real-test gates separated. |
| **D1-A, D2-C, D3, D4-A, D5.2, D6-A** | B.1, C.1–C.6, E, F, G, K | **Yes — 100% Unchanged** | Checked across all sections | All original approved decisions preserved verbatim. |

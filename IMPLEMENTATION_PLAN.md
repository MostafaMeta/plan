# Implementation Plan (Rev. 4) — Mid-Recording Storage Limit, Live Low-Space Alert & Phase 3 Exit E2E

**Feature Folder:** `AGENT/features/meetings-recording-storage-limit/`
**Approved Feature Branch Name (Not Yet Created):** `feat/meetings-recording-storage-limit` (to be created from latest `origin/main` ONLY after `feat/viewer-accounts` is committed, pushed, merged into `main`, working tree is clean, remaining open parameters are confirmed, and Stage 2 is explicitly approved)
**Stage:** Stage 1 — Plan Revision 4 (Plan-Only Update; Stage 2 NOT Started; Awaiting Explicit Approval)
**Date:** 2026-12-13
**Related Completed Features (Do Not Rebuild):**
- `AGENT/features/meetings-recordings/` (`feat/meetings-cloud-recordings` — start/stop, 30-min pre-check, 4h auto-stop, save job, Drive `Recordings` folder, `used_bytes` accounting, host `recording.ready` notice)
- Storage Pools & Usage Alerts (`src/modules/storage/pools/` — `recalculate`, `assertCanShrink`, `evaluateAlerts` at 80/95/100%, `storage-recalculate` job)
- Buy & Remove Add-ons (`src/modules/billing/payments/`, `kashier-webhooks/`, `subscriptions/addon-removal.service.ts` — prorated + 14% VAT checkout, trial refusal, idempotent webhook fulfillment, `drive_storage_50gb`, `assertCanShrink`)

---

## 1. Scope, Requirements, and Acceptance Criteria

### 1.1 In Scope
Implement live mid-recording Drive storage monitoring (`FR-REC-05`, `UC-03`, `BR-11`) with heterogeneous write-rate aggregation (`D1`), atomic episode-token Redis compare-and-delete claim/recovery (`D2`), honest room-wide low-space signaling (`D3`), 1-minute `recordings` queue schedule (`D4`), durable DB-confirmed Media Server stop execution & recovery (`D5`, `OQ-1`) with atomic per-recording DB lease ownership and one-time durable exhaustion audit/notification, conservative unsaved stopped-recording reservations with explicit staleness expiry policy (`D6`, `OQ-2`), save-job preservation of pre-set `stopped_no_space` status with post-purge idempotency, and the **Phase 3 exit condition Jest end-to-end test (§20)** under `tests/e2e/`.

### 1.2 Functional & Reliability Requirements
1. **Shared-Pool Wall-Clock Minutes-Left & Unsaved Reservation Calculation (`FR-REC-05`, `BR-11`, §7, Confirmed `D1`, `D6`, `OQ-2` Option B):**
   - Read active recordings (`status = 'recording'`), eligible unsaved stopped recordings (`status IN ('processing', 'stopped_no_space') AND file_id IS NULL AND size_bytes IS NULL` and not explicitly expired per `OQ-2`), and affected tenants' `drive` `storage_pools` inside one consistent read-only `REPEATABLE READ` snapshot transaction (zero row locks).
   - Resolve each recording's validated write rate `bytesPerMinute(r)` in exact `BigInt` (preferring optional `MediaServer` telemetry `bytesPerMinute` when valid and `> 0`, falling back to `platform_settings["recordings.bytes_per_minute"]` and `DEFAULT_RECORDING_BYTES_PER_MINUTE = 10_485_760` on missing/invalid/zero/negative values). Compute:
     - `aggregateBytesPerMinute = SUM(bytesPerMinute(r))` across `status = 'recording'` rows only (equals `activeCount × bytesPerMinute` when homogeneous, exact sum when heterogeneous).
   - Calculate written/estimated bytes (exact `BigInt`, reusing only existing telemetry or established elapsed fallback):
     - **Active recordings (`status = 'recording'`):** `MediaServer` telemetry `writtenBytes` if reported and valid (`>= 0`), else `BigInt(Math.max(0, nowMs - r.startedAtMs)) * bytesPerMinute(r) / 60_000n`.
     - **Eligible unsaved stopped recordings (`D6` Option B, `OQ-2` Option B):** `MediaServer` telemetry `writtenBytes` if reported and valid (`>= 0`), else elapsed fallback using `effectiveEndMs = u.endedAtMs ?? nowMs` clamped to `0 .. MAX_RECORDING_SECONDS * 1000`: `BigInt(clampedElapsedMs) * bytesPerMinute(u) / 60_000n`. Excluded from `aggregateBytesPerMinute` and never receive low-space alerts or stop commands.
     - **Staleness timeout (`OQ-2` Option B — exact duration `UNSAVED_RESERVATION_STALENESS_TIMEOUT` pending user confirmation):** A reservation is **never** dropped silently by an age predicate in the monitor query; it is removed from storage calculations **only after** an explicit, audited stale-classification DB transition runs after `ended_at + UNSAVED_RESERVATION_STALENESS_TIMEOUT <= now`, without setting `media_stop_confirmed_at`, without pretending the file was saved or charged, and with safe late-callback behavior (see `OQ-2a`/`OQ-2b` in §3.3).
   - Exclude `drive_user_limits` (`D2-A` of `meetings-recordings`); read `pool.freeBytes` from the tenant's `drive` pool.
   - Compute in exact `BigInt`:
     - `totalReservedBytes = activeRecordingsWrittenBytes + unsavedStoppedRecordingsEstimatedBytes`
     - `remainingBytes = pool.freeBytes > totalReservedBytes ? pool.freeBytes - totalReservedBytes : 0n`
   - **Internal Precision vs. Displayed Integer (`D1`):**
     - Internal exact comparisons: stop at `remainingBytes <= 0n`; warn at `0n < remainingBytes <= 10n * aggregateBytesPerMinute`; clear alert claim at `remainingBytes > 10n * aggregateBytesPerMinute`.
     - Displayed integer (strict floor, never rounds up): `Number(remainingBytes / aggregateBytesPerMinute)` (`10.8 → 10`, `9.9 → 9`, `0.8 → 0`).
2. **Repeating Background Monitor (`FR-REC-05`, Confirmed `D4`):**
   - Register `{ queueName: "recordings", jobName: "recording-storage-check", pattern: "* * * * *", data: { task: "check-recording-storage" } }` in `src/core/queue/schedules.ts`, dispatched via existing `processRecordingJob` (`src/modules/meetings/meetings.jobs.ts`).
3. **Atomic Redis Claim/Recovery & Room-Wide Delivery Semantics (`FR-REC-05`, `UC-03`, Confirmed `D2` & `D3`):**
   - Store a random per-episode UUID token (`randomUUID()`) in `recording:low-space-alert:<recordingId>` with `SET ... EX 18000 NX`; read the previously observed token **before** reading the DB snapshot; clear on recovery (`remainingBytes > 10n * aggregateBytesPerMinute`) or on `sendMessage` failure **only** via atomic Redis Lua Compare-and-Delete (`GET == ARGV[1]` → `DEL`), so a stale recovery tick can never delete a different/newer claim (full algorithm and documented interleaving in §10.1).
   - Never clear on checkout initiation or Kashier webhook receipt alone; clear only after recalculated storage confirms remaining time is strictly `> 10` minutes. Redis failures never block the durable 0-minute DB/outbox stop path.
   - Retain room-wide `mediaServer.sendMessage(roomId, { type, payload })` (`D3`) emitting `recording_low_space` with `targetRole: "host"` (UI hint only; `hostUserId` omitted). Document honestly as **room-wide broadcast** (guests may receive the transport packet; backend `billing.buy` RBAC is the security boundary) and **at-least-once delivery attempts with duplicate mitigation** (not guaranteed exactly-once).
4. **Durable DB-Confirmed Out-of-Space Stop, Atomic Per-Recording Ownership & One-Time Exhaustion (`UC-03`, Confirmed `D5` Option A & `OQ-1` Option A):**
   - Persist `media_stop_confirmed_at DATETIME(3) NULL` (with index `(status, media_stop_confirmed_at)`) on `recordings`. Stamp it **only** after a genuine successful SFU stop confirmation (or an explicitly documented adapter contract confirming "already stopped") — **never** on generic HTTP `404`, never merely when enqueueing stop, and never automatically from `recording_finished` / save finalization.
   - Atomic DB transition (`status = 'stopped_no_space'`, `ended_at = now` + `audit_log` + transactional outbox `meetings.recording_stop_requested`, keeping meeting `'live'`) → `eventBus.subscribeCritical` fans out into 3 independent BullMQ jobs (`recording.stop_media_server`, `recording.notify_stopped`, `recording.cancel_auto_stop`) with isolated failure domains.
   - **Confirmed `OQ-1` Option A recovery budget:** **3 automatic recovery waves × up to 5 BullMQ attempts per wave = maximum 15 automatic attempts**, with a **5-minute cooldown** after Wave 1 or Wave 2's 5th attempt fails. After Wave 3's 5th attempt fails: stop automatic recovery permanently for that lifecycle, emit **one** durable logical `audit_log` entry and **one** durable recoverable critical notification (`§10.4`), and require explicit **Manual Replay** for further attempts (creating a new auditable recovery lifecycle without ever setting or falsifying `media_stop_confirmed_at`).
   - **Atomic Per-Recording Recovery Ownership (`§4.2`):** Protect recovery coordination between `recording-storage-check` and `meetings.sweeper.ts` using a recording-specific DB atomic conditional lease (`stop_recovery_claim_token`, `stop_recovery_claimed_until`, reusing the codebase's established `claim_token`/`claimed_until` lease pattern) with unique UUID tokens, token-fenced release, automatic lease expiry on crash, and pre-mutation ownership verification before removing/re-enqueueing BullMQ jobs.
5. **Save-Job Preservation & Post-Purge Idempotency (`UC-03`, `FR-STO-02`, `FR-REC-09`):**
   - `handleRecordingFinishedJob` and `finalizeSavedInTx` save `stopped_no_space` rows where `file_id IS NULL AND size_bytes IS NULL` (even without `stoppedReason`), preserve `status = 'stopped_no_space'`, atomically increment `storage_pools.used_bytes` and populate `file_id` + `size_bytes` under `L2 storage_pools → recordings`, fire 100% `storage.usage_alert` once, send host `recording.ready` (`dedupeKey: recording-ready:<recordingId>`), never stamp `media_stop_confirmed_at`, and stay idempotent after Drive file purge (`file_id` → `NULL`, `size_bytes` non-NULL).
6. **Phase 3 Exit Condition Jest E2E Test (`§20`) in `tests/e2e/`:**
   - Proves scenarios `(a)`–`(e)`, post-alert purchase + atomic Lua recovery + re-alert, trial refusal, `assertCanShrink` (`BR-09`), `mail`/`drive` isolation (`BR-10`), and cross-tenant isolation, passing in CI (`npm run test:integration`).

### 1.3 Out of Scope (Do Not Rebuild)
- Add-on quote/checkout/removal, `PoolService.recalculate` / `evaluateAlerts`, `storage-recalculate` job, `createRecordingFileInTx`, and existing HTTP endpoints (`docs/postman/`: `N/A`).
- Real SFU adapter implementation (`Architecture §20`).
- Running `prisma migrate`, `prisma generate`, `db:seed`, or any live DB/Redis operations during Stage 1 or Stage 2.

### 1.4 Acceptance Criteria
- [ ] With `<= 10` wall-clock minutes remaining (active recordings + non-expired `D6` unsaved stopped reservations), `recording_low_space` is broadcast (at-least-once with Redis episode-token deduplication, no `hostUserId`, floored whole-minute display, `drive_storage_50gb` buy-storage action).
- [ ] After buying `drive_storage_50gb`, once recalculated effective space raises remaining time strictly `> 10` minutes, atomic Redis Lua compare-and-delete clears only the previously observed token (never deleting a different/newer claim), allowing a fresh alert on a later genuine drop to `<= 10` minutes.
- [ ] At `0` remaining bytes, DB transitions to `stopped_no_space` (`ended_at = now`), meeting stays `live`, outbox + 3 isolated BullMQ jobs run, `media_stop_confirmed_at` stamps only genuine SFU stop confirmation (never generic `404`), atomic per-recording DB leases prevent concurrent sweeper races, and after Wave 3 (15 automatic attempts max) exactly one durable exhaustion audit + recoverable critical notification is recorded with Manual Replay available.
- [ ] `recording_finished` saves the partial recording into Drive over-quota-safely while preserving `status = 'stopped_no_space'`, transitioning atomically from `D6` reservation to `used_bytes` with zero double counting, firing the 100% alert once and host `recording.ready` once, and staying idempotent after Drive file purge.
- [ ] All unit tests (§12.1) and the Phase 3 exit E2E test (§12.2) pass in CI.

---

## 2. Review Findings and Verified Existing-Code Facts

### 2.1 Verified Codebase Facts
1. **`bytesPerMinute` Resolution (`D1`):**
   - *Verified (`recording.service.ts:391-414`, `meetings.prisma:248-277`):* `resolveBytesPerMinute()` reads global `recordings.bytes_per_minute` (default `10_485_760`). Neither schema nor adapter enforces homogeneous rates across recordings; monitor therefore resolves each recording's validated rate and sums `SUM(bytesPerMinute(r))`.
2. **Host-Only Realtime Signaling & Transport Capabilities (`D3`, §4):**
   - *Verified (codebase-wide search across `src/`):* **No host-only realtime signaling mechanism exists** (no WebSocket/SSE server, no participant-targeted MediaServer method). `mediaServer.sendMessage(roomId, { type, payload })` (`media-server.interface.ts:128-131`, `fake.media-server.ts:249-255`) is strictly a **room-wide broadcast** (also used by `guest_waiting` in `public-meeting.controller.ts:196`) returning `Promise<void>` with **no transport idempotency key and no client receipt proof**.
   - *Verified (`waiting-room.service.ts`, `fake.media-server.ts:185-199`):* Join tokens carry participant `role`; guests do not receive `hostUserId`. Therefore `hostUserId` is omitted from `recording_low_space`.
   - *Verified (`payment.routes.ts:66-74`):* Backend RBAC on `POST /api/v1/billing/checkout/addons` (`requireAuth`, `requireStatus("full")`, `requirePermission("billing.buy")`) is the security boundary protecting add-on purchases.
3. **Media Server `stopRecording` / `404` Contract (`D5` §4.1):**
   - *Verified (`src/integrations/media-server/media-server.interface.ts:139`, `fake.media-server.ts:295-309`, `src/integrations/media-server/index.ts:1-17`):*
     - `MediaServerAdapter.stopRecording(roomId: string, recordingId: string): Promise<void>` defines **no** error types, **no** HTTP status code mapping, and **no** documented `404` semantics.
     - `FakeMediaServer.stopRecording` silently resolves `void` when a recording is already stopped or absent (never throws `404`).
     - No real SFU adapter is implemented (`Architecture §20`).
     - Although `meetings.sweeper.ts:366-382` treats `404`/`ROOM_NOT_FOUND` as idempotent for `closeRoom`, **no such contract exists for `stopRecording`**. Therefore, a generic HTTP `404` MUST NOT be treated as stop confirmation; it must be treated as unresolved failure leaving `media_stop_confirmed_at = NULL`.
4. **Existing DB Conditional-Claim / Lease Conventions (`D5` §4.2):**
   - *Verified (`src/modules/send/webhooks/webhook.repository.ts`, `webhook.schemas.ts:47-48`, `src/modules/send/send.jobs.ts:129`):* The codebase already uses an atomic DB conditional-lease pattern (`claim_token CHAR(36) NULL` + `claimed_until DATETIME(3) NULL`, compared against DB server time `NOW(3)` with `WEBHOOK_CLAIM_LEASE_SECONDS = 60` and `WEBHOOK_MIN_LEASE_REMAINING_MS = 15_000`, token-fenced release/finalize). `system_locks` (`FOR UPDATE NOWAIT`) is global, not per-recording, and holds DB locks across I/O. Reusing the `claim_token` + `claimed_until` DB lease pattern per recording on `recordings` directly aligns with project conventions.
5. **Existing Durable Alerting vs. Log-Only `alertSink` (`D5` §4.3):**
   - *Verified (`src/core/monitoring/alert-sink.ts:14-29`):* `alertSink.sendAlert` writes to Pino `logger.error` only — it is **not** durably persisted and **not** recoverable on external notification failure.
   - *Verified (`prisma/schema/platform.prisma:178-226`, `src/modules/platform/alerts/team-alert.service.ts`, `team-alert.repository.ts`):* `team_alerts` (`raiseTeamAlert` + `processTeamAlertJob`) ALREADY provides durable MySQL `UNIQUE(dedupe_key)` (`CHAR(64)` SHA-256), durable per-channel delivery timestamps (`email_sent_at`, `messaging_app_sent_at`), and recoverable retries via BullMQ `QUEUE_NAMES.NOTIFICATIONS` (marking `sent` only after actual delivery succeeds, never merely on enqueue). However, `TeamAlertCause` is a 6-value ENUM that does not yet include `recording_stop_exhausted` (raised as `OQ-5` in §3.3).
6. **Existing Staleness Setting / Timestamp Investigation (`OQ-2`):**
   - *Verified (`src/modules/platform/settings/setting.schemas.ts`):* **No existing platform setting** covers unsaved recording reservation staleness (only `recordings.bytes_per_minute` exists for recordings).
   - *Verified (`prisma/schema/meetings.prisma:248-277`):* `recordings` has `started_at` and `ended_at` (set atomically when entering `processing` or `stopped_no_space`). `ended_at` is the natural start timestamp for the staleness timeout (fallback to `started_at + MAX_RECORDING_SECONDS` if ever `NULL`).
   - *Verified Lifecycle Gap:* `recordings` currently has **no** field to mark an unsaved `stopped_no_space` row as explicitly stale-resolved without overwriting `status = 'stopped_no_space'` (which would violate `D7-A` status history and interfere with `D5` stop recovery). Raised explicitly as `OQ-2b` in §3.3.
7. **Verified `storage_pools.used_bytes` Accounting Lifecycle (`D6`):**
   - *Verified across all `used_bytes` writers:* `mail-sync-usage` writes only `mail`; `drive` `used_bytes` is modified ONLY by `DriveService.completeUpload` / `completeVersionUpload`, `DrivePurgeService`, `createFileInUserFolder`, and `createRecordingFileInTx` (called strictly inside `handleRecordingFinishedJob`'s atomic TX). `startRecording`, `PoolService.recalculate`, and `snapshotStorageUsageJob` never modify `drive` `used_bytes`.
   - *Verified Save-Job Gap (`recording.service.ts:215-224,871-962`, `recording.repository.ts:504-529`):* `isFinalizedSavedStatus` and `finalizeSavedInTx` must be updated to accept `status IN ('recording', 'processing', 'stopped_no_space') AND file_id IS NULL AND size_bytes IS NULL`, preserve `stopped_no_space` from `locked.status`, protect post-purge rows (`file_id IS NULL` with `size_bytes IS NOT NULL`), and never touch `media_stop_confirmed_at`.
8. **Verified Git State:**
   - Current branch `feat/viewer-accounts` (`HEAD 6aae095`) has 57 working-tree entries from the user's concurrent `feat/viewer-accounts` work + 11 pre-existing stashes. Completely untouched; user will commit, push, and merge it into `main` independently before any Stage 2 approval.

---

## 3. Confirmed Decisions, Proposed Details, and Unresolved Questions

### 3.1 Confirmed User Decisions

| ID | Status | Confirmed Decision |
|---|---|---|
| **Branch** | **Confirmed** | `feat/meetings-recording-storage-limit` created from latest `origin/main` AFTER `feat/viewer-accounts` is merged & working tree is clean and Stage 2 is explicitly approved. |
| **`D1`** | **Confirmed** | Option A + heterogeneous `aggregateBytesPerMinute = SUM(each active recording's validated bytesPerMinute)` in exact `BigInt`; exact BigInt internal threshold checks; floored whole-minute display (`10.8 → 10`). |
| **`D2`** | **Confirmed** | Option A + atomic Redis episode-token Lua Compare-and-Delete (`GET == ARGV[1]` → `DEL`), pre-reading the previously observed token before DB snapshot; clear only after recalculated remaining time is strictly `> 10` min (never on checkout/webhook alone); 5h TTL fallback; documented interleaving may intentionally delay a new low-space alert by 1 tick; Redis errors never block 0-min DB/outbox stop. |
| **`D3`** | **Confirmed** | Option A retained as **room-wide broadcast** (no host-only mechanism exists). Every room participant (including guests) may receive the packet; `targetRole: "host"` is a UI hint only (not a security boundary); `hostUserId` omitted; backend `billing.buy` RBAC protects checkout; delivery guarantee is **at-least-once delivery attempts with duplicate mitigation**. |
| **`D4`** | **Confirmed** | Option A: `queueName: "recordings"`, `jobName: "recording-storage-check"`, `pattern: "* * * * *"`, routed through existing `processRecordingJob`. |
| **`D5`** | **Confirmed** | Option A: Durable DB confirmation via `recordings.media_stop_confirmed_at DATETIME(3) NULL` + index `(status, media_stop_confirmed_at)`, stamped ONLY after genuine SFU stop confirmation (never generic `404`, never assumed from `recording_finished`); transactional outbox (`meetings.recording_stop_requested`) + 3 isolated BullMQ jobs; DB-backed recovery sweeper with atomic per-recording DB lease ownership (`§4.2`) and durable one-time exhaustion audit/notification (`§4.3`). |
| **`D6`** | **Confirmed** | Option B: Conservative reservation subtracting active `status = 'recording'` written bytes + eligible unsaved stopped (`status IN ('processing', 'stopped_no_space') AND file_id IS NULL AND size_bytes IS NULL` and not stale-resolved) estimated bytes, read in one consistent `REPEATABLE READ` snapshot and transitioning atomically to `used_bytes` inside the save TX with zero double counting. |
| **`OQ-1`** | **Confirmed** | **Option A:** **3 automatic recovery waves × up to 5 BullMQ attempts per wave = max 15 automatic attempts**; **5-minute cooldown** after Wave 1 / Wave 2 fails; after Wave 3 Attempt 5 fails, stop automatic recovery, record **one** durable logical `audit_log`, trigger **one** recoverable critical exhaustion alert, and require **Manual Replay** (which never sets or falsifies `media_stop_confirmed_at`). |
| **`OQ-2`** | **Confirmed (Duration Pending)** | **Option B (Staleness Timeout Policy):** Reservations are NOT kept indefinitely; expired reservations are released **only** via an explicit, audited stale-classification DB transition (never silent query omission, never touching `media_stop_confirmed_at`, never faking save/charge). **Exact duration `UNSAVED_RESERVATION_STALENESS_TIMEOUT` is NOT yet selected and requires user confirmation before Stage 2.** |

### 3.2 Unresolved Parameters & Design Decisions Requiring User Confirmation Before Stage 2

1. **`OQ-2a` (Required Parameter — Exact `UNSAVED_RESERVATION_STALENESS_TIMEOUT` Duration):**
   - What exact timeout duration (measured from `recordings.ended_at`, fallback `started_at + 4h`) should trigger explicit stale classification of an unsaved `processing` / `stopped_no_space` recording?
   - Also confirm storing it as configurable `platform_settings` key `recordings.unsaved_reservation_timeout_minutes` (positive integer) seeded with your confirmed value (no duration assumed here).
2. **`OQ-2b` (Required Lifecycle Choice — Safe Stale-Resolution Schema & Late-Callback Policy):**
   - Because `recordings` has no stale-resolution column and overwriting `stopped_no_space` → `failed` would lose `stopped_no_space` status history and conflict with `D5` recovery, confirm:
     - **Option 1 (Recommended):** Add `reservation_expired_at DATETIME(3) NULL` on `recordings`. When `ended_at + UNSAVED_RESERVATION_STALENESS_TIMEOUT <= now`, an atomic TX sets `reservation_expired_at = NOW()` (where `status IN ('processing', 'stopped_no_space') AND file_id IS NULL AND size_bytes IS NULL AND reservation_expired_at IS NULL`) and writes `audit_log` (`recording.unsaved_reservation_expired`) without modifying `status`, `media_stop_confirmed_at`, `file_id`, `size_bytes`, or `used_bytes`. `D6` requires `reservation_expired_at IS NULL`.
       - **Sub-policy on late `recording_finished` after `reservation_expired_at IS NOT NULL`:**
         - **1a (Recommended — Honors UC-03 "nothing recorded is lost", zero double counting):** Late `recording_finished` still saves the file once into Drive (`used_bytes += sizeBytes`, `file_id` & `size_bytes` populated, `status` preserved); no double-counting occurs because the reservation was already released.
         - **1b (Strict Reject):** `finalizeSavedInTx` also requires `reservation_expired_at IS NULL`, rejecting any late `recording_finished` after timeout (note: discards late-arriving media).
     - **Option 2:** Transition both `processing` and `stopped_no_space` unsaved rows to `status = 'failed'` on timeout (no extra column, rejects late save, but loses `stopped_no_space` status history and requires `D5` recovery to still track `media_stop_confirmed_at IS NULL` across `failed` rows).
3. **`OQ-3` (`D5` MediaServer Adapter `404` / Already-Stopped Contract Dependency):**
   - Verified that `MediaServerAdapter.stopRecording` currently defines no `404` or "already stopped" error contract (`Architecture §20` real SFU unselected). Plan treats generic `404` and all undocumented errors as **unresolved failures** (`media_stop_confirmed_at` stays `NULL`). Confirm this conservative rule (and that any future real SFU adapter must explicitly map ONLY verified "already stopped" responses to idempotent success).
4. **`OQ-4` (`D5` Per-Recording Recovery Claim Lease Duration):**
   - Confirm **`STOP_RECOVERY_CLAIM_LEASE_SECONDS = 60`** with **`STOP_RECOVERY_MIN_LEASE_REMAINING_MS = 15_000`** (directly reusing the existing `WEBHOOK_CLAIM_LEASE_SECONDS = 60` / `WEBHOOK_MIN_LEASE_REMAINING_MS = 15_000` convention from `src/modules/send/webhooks/webhook.schemas.ts:47-48`).
5. **`OQ-5` (`D5` Durable Recoverable Exhaustion Notification Pipeline):**
   - Verified that `alertSink` is log-only (not recoverable), whereas `team_alerts` (`raiseTeamAlert` + `processTeamAlertJob`) already provides MySQL `UNIQUE(dedupe_key)` deduplication + per-channel delivery timestamps + BullMQ retry recovery, but its `TeamAlertCause` ENUM lacks a recording-stop cause.
   - **Option A (Recommended):** Add `recording_stop_exhausted` to `TeamAlertCause` ENUM (`prisma/schema/platform.prisma` + prepared additive SQL migration + bilingual `team.alert.recording_stop_exhausted` template + non-PII `ALLOWED_ALERT_DETAIL_KEYS` for `recordingId`/`meetingId`/`generation`), invoked by a critical outbox listener on `meetings.recording_stop_exhausted` → `raiseTeamAlert` (durable, recoverable, at-least-once delivery with deduplication).
   - **Option B:** Use `alertSink.sendAlert` only (no `platform.prisma` ENUM change, **documented limitation:** log-only, does NOT guarantee durable recoverable external notification delivery).

---

## 4. Existing Functionality and Components to Reuse

- **`RecordingService` (`src/modules/meetings/recordings/recording.service.ts`):** `resolveBytesPerMinute()`, `handleRecordingFinishedJob()`, `handleRecordingAutoStopJob()`, `stopMediaServerRecordingsAfterCommit()` (retained for manual stop / meeting-end / 4h auto-stop).
- **`Core Outbox, Event Bus & Alerts`:** `outbox.add(tx, ...)`, `outbox-relay.ts`, `eventBus.subscribeCritical(...)`, `alertSink.sendAlert(...)`.
- **`Platform Durable Alerts` (`src/modules/platform/alerts/`):** `raiseTeamAlert`, `processTeamAlertJob`, `team_alerts` (`UNIQUE(dedupe_key)` + per-channel retry recovery, subject to `OQ-5` Option A).
- **`DB Conditional Lease Pattern` (`src/modules/send/webhooks/`):** `claim_token` + `claimed_until` against DB `NOW(3)` with `60s` lease / `15s` min margin.
- **`Redis Lua & BullMQ Patterns`:** `redisConnection.eval(...)` (`real.captcha.ts`), `queues.recordings`, `SCHEDULED_JOBS`, `getJob()`/`getState()`/`remove()` (`mail.queue.ts` `JOB-RE`).
- **`Storage`, `Billing`, `Identity`, `Integrations`:** `storage/index.ts`, `PaymentService.checkoutAddons`, `processKashierWebhookJob`, `removeSubscriptionAddon`, `recordAudit`, `FakeMediaServer`, `createLocalStorage`, `FakePaymentGateway`.

---

## 5. Files / Modules to Create or Modify (Stage 2 Only — None Modified in Stage 1)

| File | Action | Responsibility |
|---|---|---|
| `prisma/schema/meetings.prisma` | Modify *(Stage 2)* | Add `mediaStopConfirmedAt`, `stopRecoveryClaimToken`, `stopRecoveryClaimedUntil`, `stopRecoveryGeneration`, `stopExhaustedAt` (and `reservationExpiredAt` if `OQ-2b` Option 1) + `recordings_status_media_stop_idx (status, media_stop_confirmed_at)` to `Recording`. |
| `prisma/schema/platform.prisma` & `src/modules/platform/alerts/*` & `prisma/seed/platform.seed.ts` | Modify *(Stage 2, if `OQ-5` Option A confirmed)* | Add `recording_stop_exhausted` to `TeamAlertCause`, `TEAM_ALERT_CAUSE_SPECS`, non-PII `ALLOWED_ALERT_DETAIL_KEYS`, bilingual template, and `recordings.unsaved_reservation_timeout_minutes` setting (`OQ-2a`). |
| `prisma/migrations/<ts>_recordings_stop_recovery_and_staleness/migration.sql` | Create *(Stage 2, prepared — NOT applied)* | Additive MySQL 8.0.16+ migration for the new `recordings` columns/index (and `team_alerts.cause` ENUM extension if `OQ-5` Option A). |
| `prisma/README.md` | Modify *(Stage 2)* | Document new `recordings` columns/index in §33 (and `team_alerts` cause in §30 if `OQ-5-A`). |
| `src/integrations/media-server/{media-server.interface.ts,fake.media-server.ts}` | Modify *(Stage 2)* | Add optional `getRecordingTelemetry?(recordingId)` + `FakeMediaServer.setRecordingTelemetry`; keep `sendMessage(roomId, { type, payload })` unchanged (`D3`). |
| `src/core/events/events.ts` & `src/modules/meetings/meetings.events.ts` | Modify *(Stage 2)* | Add `"meetings.recording_stop_requested"` and `"meetings.recording_stop_exhausted"` domain events & outbox emit helpers. |
| `src/modules/meetings/recordings/recording.repository.ts` | Modify *(Stage 2)* | Consistent `REPEATABLE READ` monitor snapshot read (`D6`), `transitionToStoppedNoSpace`, `acquireStopRecoveryClaim` / `verifyStopRecoveryOwnership` / `releaseStopRecoveryClaim` (`D5` §4.2), `markMediaStopConfirmed` (`D5` §4.1), `markStopRecoveryExhaustedOnce` + `initiateManualStopReplay` (`D5` §4.3), `findUnconfirmedStoppedNoSpaceRecordings`, `expireStaleUnsavedReservations` (`OQ-2`), and updated `finalizeSavedInTx` (never touches `media_stop_confirmed_at`). |
| `src/modules/meetings/recordings/recording.service.ts` | Modify *(Stage 2)* | Implement `checkActiveRecordingsStorage` (`D1`, `D2` Lua CAS, `D3`, `D6`, `OQ-2`), 3 isolated stop-domain handlers (`handleRecordingStopMediaServerJob`, `handleRecordingNotifyStoppedJob`, `handleRecordingCancelAutoStopJob`), `recoverUnconfirmedMediaStops` (`OQ-1` 3 waves × 5 attempts + `D5` atomic DB lease + one-time exhaustion), `manualReplayMediaStop`, and `stopped_no_space` save-job fix. |
| `src/modules/meetings/{meetings.jobs.ts,meetings.sweeper.ts,index.ts}`, `src/apps/worker.ts`, `src/core/queue/schedules.ts` | Modify *(Stage 2)* | Register `recording-storage-check` (`* * * * *` on `recordings`), route all recording jobs, register critical outbox listeners (`meetings.recording_stop_requested`, `meetings.recording_stop_exhausted`) in `meetings.jobs.ts` (zero circular deps) wired in `worker.ts`, invoke `recoverUnconfirmedMediaStops` in `meetings.sweeper.ts`. |
| `src/modules/meetings/recordings/recording.service.test.ts`, `meetings.jobs.test.ts`, `media-server.test.ts` | Modify *(Stage 2)* | Comprehensive unit tests covering every scenario in §12.1. |
| `tests/e2e/recording-storage-limit.e2e.test.ts` | Create *(Stage 2)* | Phase 3 exit condition (§20) Jest E2E suite (§12.2). |

---

## 6. Integrations and Dependencies

- **Zero Circular Dependencies (`npm run check:circular` = `0`):**
  - `meetings/meetings.events.ts` → `core/events/outbox.ts` (leaf; never imports `meetings.jobs.ts`).
  - `meetings/meetings.jobs.ts` → `meetings.events.ts`, `core/events/event-bus.ts`, `core/queue/queues.ts`, `platform/index.ts` (`raiseTeamAlert`), `recordings/recording.service.ts`.
  - `meetings/recordings/recording.service.ts` → `storage/index.ts`, `identity/index.ts`, `platform/index.ts`, `integrations/media-server/index.ts`, `core/queue/connection.ts`, `core/monitoring/alert-sink.ts`.
  - `apps/worker.ts` → `modules/meetings/index.ts`.
  - `core/queue/schedules.ts` → `core/queue/queues.ts` only.
- **Packages / Env Vars:** None added.

---

## 7. Database and Prisma Schema Changes (Stage 2 Prepared Only — NOT Applied)

- **`recordings` (`prisma/schema/meetings.prisma` + hand-written additive SQL migration):**
  - `media_stop_confirmed_at DATETIME(3) NULL` (`D5` — durable SFU stop confirmation timestamp; `NULL` = unconfirmed).
  - `stop_recovery_claim_token CHAR(36) NULL` (`D5` §4.2 — unique UUID token of active recovery coordinator).
  - `stop_recovery_claimed_until DATETIME(3) NULL` (`D5` §4.2 — DB-clock lease expiry timestamp).
  - `stop_recovery_generation INT NOT NULL DEFAULT 1` (`D5` §4.3 — recovery lifecycle generation, incremented only by Manual Replay).
  - `stop_exhausted_at DATETIME(3) NULL` (`D5` §4.3 — durable one-time exhaustion marker for the current generation).
  - `reservation_expired_at DATETIME(3) NULL` *(subject to `OQ-2b` Option 1 — explicit audited stale-reservation classification timestamp)*.
  - `INDEX recordings_status_media_stop_idx (status, media_stop_confirmed_at)` (serves durable recovery scan).
- **`team_alerts` (`prisma/schema/platform.prisma`, subject to `OQ-5` Option A):**
  - Append `recording_stop_exhausted` to `TeamAlertCause` ENUM.
- **Offline Compatibility:** `recording.repository.ts` uses parameterized `Prisma.sql`, so Stage 2 offline `typecheck`, `build`, and Jest tests run cleanly without `prisma generate`.
- **Stage 1 / Stage 2 Restriction:** No `prisma migrate`, `prisma generate`, or `db:seed` executed until separately approved Pre-PR Verification Gate.

---

## 8. API Endpoints and Validation Changes

- **HTTP Endpoints:** None added, modified, or removed (`docs/postman/`: `N/A`).
- **Room-Wide Signaling Broadcast (`D3` — Non-HTTP):**
  ```json
  {
    "type": "recording_low_space",
    "payload": {
      "recordingId": "<uuid>",
      "meetingId": "<uuid>",
      "targetRole": "host",
      "remainingMinutes": 10,
      "freeBytes": 104857600,
      "action": {
        "type": "buy_storage",
        "addonCode": "drive_storage_50gb",
        "product": "workspace",
        "purchaseUrl": "<WEB_APP_URL>/billing/addons?addon=drive_storage_50gb",
        "checkoutEndpoint": "/api/v1/billing/checkout/addons"
      }
    }
  }
  ```
  - **Delivery Scope:** Room-wide broadcast (`mediaServer.sendMessage(roomId, ...)`). Every participant in the room (including guests) may receive the packet. `targetRole: "host"` is a UI hint only (not transport authorization); `hostUserId` is omitted; backend RBAC on `POST /api/v1/billing/checkout/addons` (`billing.buy`) is the security boundary.

---

## 9. Authentication, Authorization, Security, and Tenant Isolation

- **Background Job Tenant Isolation:** Every monitor snapshot, unsaved reservation sum, pool lookup, audit log, outbox event, recovery claim, exhaustion record, and save TX is explicitly scoped by `meetings.tenant_id`. One tenant's purchase, reservation, or out-of-space stop never touches another tenant's pool or recordings.
- **Room-Wide Broadcast Safety (`D3`):** Zero PII, zero tokens, zero payment secrets, and no `hostUserId` in `recording_low_space`. Frontend filtering is never relied upon for security; add-on checkout enforces `requireAuth` + `requireStatus("full")` + `requirePermission("billing.buy")` + trial refusal (`409 TRIAL_CANNOT_BUY_ADDONS`).
- **BR-26 Operational Alert Hygiene:** `team_alerts.details` for `recording_stop_exhausted` carries strictly non-PII internal IDs/counts (`tenantId`, `meetingId`, `recordingId`, `generation`, `count`) — never customer names, emails, or titles.
- **Pool Isolation (`BR-10`):** `mail` and `drive` pools remain completely independent.

---

## 10. Concurrency Risks, Invariants, Locking (`L1` → `L8`), Constraints, and Retry Strategy

### 10.1 `D2` Atomic Episode-Token Claim & Compare-and-Delete Recovery Algorithm

- **Key:** `recording:low-space-alert:<recordingId>`
- **TTL:** `18000` seconds (5 hours > 4-hour `FR-REC-08` max duration; ultimate fallback).
- **Episode Claim Identity:** A cryptographically random UUID (`claimToken = randomUUID()`). **Important:** UUIDs are random opaque identifiers — UUID ordering is NEVER used to infer claim age. A token read before the DB snapshot is referred to as **"the previously observed token"** (or **"the token read before the DB snapshot"**); any non-matching token encountered later is a **different token** (potentially a newer claim).
- **Atomic Compare-and-Delete Lua Script (`COMPARE_AND_DEL_LUA`):**
  ```lua
  if redis.call('GET', KEYS[1]) == ARGV[1] then
    return redis.call('DEL', KEYS[1])
  end
  return 0
  ```
- **Exact Algorithm:**
  1. **Step 0 — Pre-Read Token (BEFORE DB Snapshot):** For each active recording `r`, execute `previouslyObservedToken = GET recording:low-space-alert:<r.id>`.
  2. **Step 1 — Consistent DB Snapshot (`REPEATABLE READ`, Zero Locks):** Read active recordings, eligible non-expired `D6` unsaved stopped recordings, and tenant `drive` `storage_pools`, then compute exact BigInt `remainingBytes` and `aggregateBytesPerMinute`.
  3. **Branch A — Low Space (`0n < remainingBytes <= 10n * aggregateBytesPerMinute`):**
     - Generate `newToken = randomUUID()`.
     - Execute `SET recording:low-space-alert:<r.id> <newToken> EX 18000 NX`.
     - If `"OK"`: send `recording_low_space` via `mediaServer.sendMessage`.
     - If `sendMessage` throws: run `EVAL COMPARE_AND_DEL_LUA 1 key newToken` (releases ONLY if the stored value is still `newToken`).
     - If `null`: an existing claim token is already stored → skip sending on this tick.
  4. **Branch B — Recovery Strictly Above 10 Minutes (`remainingBytes > 10n * aggregateBytesPerMinute`, never triggered on checkout/webhook alone):**
     - If `previouslyObservedToken === null`: execute **no delete** (any claim created after Step 0 is completely untouched).
     - If `previouslyObservedToken !== null`: execute `EVAL COMPARE_AND_DEL_LUA 1 key previouslyObservedToken`.
       - Returns `1` and deletes ONLY if the stored token still equals `previouslyObservedToken`.
       - Returns `0` and preserves the key intact if the token has changed to a different/newer claim!
- **Documented Intentional Interleaving (Not Guaranteed Same-Tick Delivery):**
  1. A Low-space tick reads or encounters an existing claim token.
  2. A Recovery tick recalculates storage and determines remaining time is `> 10` minutes (having previously observed that old token in Step 0).
  3. Before the Recovery tick executes its Lua CAS delete, the Low-space tick attempts `SET ... NX` to create a new claim (e.g., after space quickly fell back `<= 10` min).
  4. Because the old key still exists, `SET ... NX` fails (`null`), so the Low-space tick does not send on this tick.
  5. The Recovery tick then executes Lua CAS and deletes the previously observed token.
  - **Intentional Consequence:** The new low-space alert is **delayed until the next scheduled 1-minute monitor tick**, when `SET ... NX` succeeds cleanly. We explicitly do **not** claim same-tick delivery under this interleaving; delaying by ≤ 1 minute inside a 10-minute window is acceptable and preserves duplicate-suppression and CAS safety.
- **Redis Unavailable & Retries:** Errors on `GET` / `SET NX` / `EVAL` are logged and skipped for that tick without weakening CAS guarantees and **never** blocking the durable DB/outbox 0-minute stop transition. Subsequent ticks retry Step 0 → Step 1 → CAS cleanly after Redis recovers.

### 10.2 Realistic Notification Delivery Guarantee (§4)
- Both `recording_low_space` and `recording_stopped` provide **at-least-once delivery attempts with duplicate mitigation** — **NOT** guaranteed exactly-once delivery.
- `MediaServerAdapter.sendMessage` has no transport idempotency key or client receipt proof.
- Residual cases: (1) `sendMessage` delivers to clients then throws/times out before returning → CAS rollback allows retry → possible duplicate broadcast; (2) `sendMessage` succeeds while a client is transiently disconnected → client misses ephemeral broadcast; (3) Redis restart/flush/TTL expiry allows one extra attempt.

### 10.3 `D5` & `OQ-1` Durable Stop Execution, Confirmation, Atomic Per-Recording Ownership & Recovery

1. **Step 1 — Atomic DB Commit (Zero External I/O):**
   - `UPDATE recordings SET status = 'stopped_no_space', ended_at = ? WHERE id = ? AND meeting_id = ? AND status = 'recording'`
   - Only when `affected === 1`: write `audit_log` (`recording.stopped_no_space`) + `outbox.add(tx, "meetings.recording_stop_requested", { tenantId, meetingId, recordingId, reason: "no_space", endedAt })`. Meeting stays `'live'`.
2. **Step 2 — Durable Outbox Fan-Out:**
   - `eventBus.subscribeCritical("meetings.recording_stop_requested", ...)` enqueues 3 independent BullMQ jobs on `QUEUE_NAMES.RECORDINGS` (`recording.stop_media_server` with `recoveryWave: 1, generation: 1`, `recording.notify_stopped`, `recording.cancel_auto_stop`). If Redis is down, `outbox_events.published_at` stays `NULL` and `outbox-relay.ts` retries every 2s automatically across restarts.
3. **Step 3 — Three Isolated Failure Domains:**

| Domain | Job & Deterministic `jobId` | Retry Policy | Confirmation / Idempotency | Failure Isolation |
|---|---|---|---|---|
| **A. MediaServer Stop** | `recording.stop_media_server`<br>`recording-stop-media-<id>` | **Wave budget (`OQ-1` Option A):** up to **3 automatic waves** × **5 BullMQ attempts/wave** (exponential `2000ms`: `2s/4s/8s/16s`) = **max 15 automatic attempts**; **5-min cooldown** between waves. | Checks `recordings`: skips if `media_stop_confirmed_at !== null` or stale `generation`. Calls `mediaServer.stopRecording`. Stamps `media_stop_confirmed_at = COALESCE(media_stop_confirmed_at, NOW())` + `audit_log` (`recording.media_server_stopped`) **ONLY** on genuine successful confirmation (or explicitly documented adapter "already stopped" contract — **NEVER** on generic HTTP `404` or `recording_finished`). | Isolated from broadcast & auto-stop cancel. On final attempt of Wave 1 or Wave 2: rethrows into BullMQ `failed` set (`media_stop_confirmed_at` remains `NULL`) for the 5-min wave cooldown. On **Wave 3 Attempt 5** failure: executes one-time atomic exhaustion (§10.4) and rethrows into BullMQ `failed` set. |
| **B. Room Broadcast** | `recording.notify_stopped`<br>`recording-notify-stopped-<id>` | `attempts: 5`, exponential `1000ms` | Claims `SET recording:stopped-notified:<id> <token> EX 18000 NX`; rolls back via Lua `COMPARE_AND_DEL_LUA` on throw (at-least-once with duplicate mitigation). | Never blocks SFU stop or auto-stop cancel. |
| **C. Cancel Auto-Stop** | `recording.cancel_auto_stop`<br>`recording-cancel-autostop-<id>` | `attempts: 5`, exponential `1000ms` | Removes `recording-auto-stop-<id>` if present. | Never blocks SFU stop or broadcast. Stale `recording.auto_stop` runs `UPDATE ... WHERE status = 'recording'` → affects `0` rows on `stopped_no_space`/`ready`/`processing`/`failed` (harmless). |

4. **Step 4 — Atomic Per-Recording DB Recovery Ownership & Sweeper (`D5` §4.2):**
   - Triggered by both `recording-storage-check` (1-min BullMQ schedule) and `meetings.sweeper.ts` (`60s` `setInterval` fallback in `worker.ts`).
   - **Qualifying DB query:** `status = 'stopped_no_space' AND media_stop_confirmed_at IS NULL AND stop_exhausted_at IS NULL AND ended_at IS NOT NULL AND ended_at <= NOW(3) - 30s` (`LIMIT 100`, using `recordings_status_media_stop_idx`).
   - **Atomic per-recording claim (DB-backed conditional lease, reusing `webhook.repository.ts` pattern):**
     1. Generate unique `claimToken = randomUUID()`.
     2. Execute atomic conditional `UPDATE`:
        ```sql
        UPDATE recordings
           SET stop_recovery_claim_token = ${claimToken},
               stop_recovery_claimed_until = DATE_ADD(NOW(3), INTERVAL ${leaseSeconds} SECOND)
         WHERE id = ${recordingId}
           AND status = 'stopped_no_space'
           AND media_stop_confirmed_at IS NULL
           AND stop_exhausted_at IS NULL
           AND (stop_recovery_claimed_until IS NULL OR stop_recovery_claimed_until <= NOW(3))
        ```
        (`leaseSeconds = 60` per `OQ-4`). If `affected === 0`, another worker owns recovery for this recording → skip immediately!
     3. Inspect BullMQ `existing = await queues.recordings.getJob("recording-stop-media-" + recordingId)` (with `getState()`).
     4. **Pre-mutation ownership fence:** Before calling `existing.remove()` or `queues.recordings.add(...)`, re-check DB ownership & remaining lease margin (`SELECT 1 FROM recordings WHERE id = ? AND stop_recovery_claim_token = ? AND stop_recovery_claimed_until > DATE_ADD(NOW(3), INTERVAL 15 SECOND)`). If ownership was lost or lease is expiring → **abort immediately without mutating BullMQ**!
     5. **State-based action (while holding verified ownership):**
        - `existing === null` (e.g., Redis data loss): enqueue Wave 1 (`recoveryWave: 1, generation: row.stopRecoveryGeneration`) with `attempts: 5`, backoff `2000ms`.
        - `waiting | delayed | prioritized | waiting-children | paused | active`: skip (already scheduled/running).
        - `completed` (with `media_stop_confirmed_at IS NULL`): remove finished job (`JOB-RE`) and re-enqueue same wave/generation.
        - `failed`:
          - Read `wave = Number(existing.data?.recoveryWave ?? 1)` and `finishedOn = existing.finishedOn`.
          - If `wave < 3`: if `now - finishedOn < 5 min`, skip (cooldown still active); if `now - finishedOn >= 5 min`, re-verify ownership fence, `await existing.remove()`, and enqueue Wave `wave + 1` (`attempts: 5`, backoff `2000ms`).
          - If `wave >= 3`: execute atomic one-time exhaustion (§10.4) — do NOT re-enqueue!
     6. **Token-fenced release (`finally`):**
        ```sql
        UPDATE recordings
           SET stop_recovery_claim_token = NULL,
               stop_recovery_claimed_until = NULL
         WHERE id = ${recordingId}
           AND stop_recovery_claim_token = ${claimToken}
        ```
        A stale worker whose lease expired can never release another worker's claim. A crashed worker's lease expires automatically after `60s` (no permanent lock).
   - **Interaction with deterministic `jobId`:** The atomic DB claim enforces exclusive coordination ownership (preventing concurrent `remove()` + `add()` races on failed jobs); the deterministic `jobId` provides secondary queue-level deduplication only and is NOT a substitute for DB ownership.
   - **Redis / DB error behavior:** If DB claim fails → skip; if Redis fails during `getJob`/`add` → log, release claim via token-fenced `UPDATE` in `finally`, retry on next tick once Redis returns.

### 10.4 `D5` One-Time Durable Exhaustion Audit, Recoverable Critical Alert & Manual Replay (§4.3)
- **Atomic One-Time Exhaustion Transition (inside ONE DB TX — runs either at Wave 3 Attempt 5 failure or in recovery sweeper if missed due to crash):**
  ```sql
  UPDATE recordings
     SET stop_exhausted_at = ${now}
   WHERE id = ${recordingId}
     AND status = 'stopped_no_space'
     AND media_stop_confirmed_at IS NULL
     AND stop_recovery_generation = ${generation}
     AND stop_exhausted_at IS NULL
  ```
  - **ONLY when `affected === 1`** (prevents concurrent workers or repeated sweeper ticks from ever creating duplicate logical exhaustion records):
    1. Write **one** durable `audit_log` row (`action: "recording.stop_media_server_exhausted"`, `targetType: "recording"`, `targetId: recordingId`, `after: { meetingId, generation, waves: 3, maxAttemptsPerWave: 5, totalAttempts: 15, lastError }`).
    2. Write **one** transactional outbox event `outbox.add(tx, "meetings.recording_stop_exhausted", { tenantId, meetingId, recordingId, generation, totalAttempts: 15 })`.
  - **Recoverable Critical Notification Delivery (`OQ-5` Option A):**
    - `eventBus.subscribeCritical("meetings.recording_stop_exhausted", ...)` calls `raiseTeamAlert({ cause: "recording_stop_exhausted", severity: "critical", dedupeKey: "recording-stop-exhausted:" + recordingId + ":gen-" + generation, details: { tenantId, meetingId, recordingId, generation, count: totalAttempts } })` (plus structured `alertSink.sendAlert`).
    - If enqueueing/creating fails, `outbox-relay.ts` keeps `published_at = NULL` and retries every 2s.
    - `team_alerts` persists `UNIQUE(dedupe_key)` and only marks `status = 'sent'` after `processTeamAlertJob` confirms actual email + messaging-app delivery (retrying only unsent channels on failure — **at-least-once delivery with durable deduplication and retry**, never marked delivered merely on enqueue!).
  - **Repeated Sweeper Runs:** Excluded automatically by `AND stop_exhausted_at IS NULL` → zero duplicate audit rows and zero repeated notifications.
  - **Manual Replay Policy (Explicit New Lifecycle):**
    - Explicit `manualReplayMediaStop(ctx, recordingId)` atomically executes:
      ```sql
      UPDATE recordings
         SET stop_recovery_generation = stop_recovery_generation + 1,
             stop_exhausted_at = NULL,
             stop_recovery_claim_token = NULL,
             stop_recovery_claimed_until = NULL
       WHERE id = ${recordingId}
         AND status = 'stopped_no_space'
         AND media_stop_confirmed_at IS NULL
         AND stop_exhausted_at IS NOT NULL
      ```
    - Records explicit `audit_log` (`recording.stop_media_server_manual_replay`, capturing `previousGeneration`, `newGeneration`, `actor`) and writes transactional outbox `meetings.recording_stop_requested` for the **new lifecycle (`generation + 1`)** (removing any retained failed job under claim before enqueueing Wave 1).
    - **Neither exhaustion nor Manual Replay ever sets or falsifies `media_stop_confirmed_at`.**

### 10.5 `D6` & `OQ-2` Double-Counting Prevention & Save-Job Matrix
- **Exact Condition Parity:**
  - `D6` unsaved reservation predicate: `status IN ('processing', 'stopped_no_space') AND file_id IS NULL AND size_bytes IS NULL` (and `AND reservation_expired_at IS NULL` under `OQ-2b` Option 1).
  - `finalizeSavedInTx` atomic update inside `L2 storage_pools FOR UPDATE → recordings FOR UPDATE`: `WHERE id = ? AND status IN ('recording', 'processing', 'stopped_no_space') AND file_id IS NULL AND size_bytes IS NULL` (plus `AND reservation_expired_at IS NULL` only if `OQ-2b` Sub-option 1b is chosen; **omitted** under recommended Sub-option 1a so late media is never lost and zero double counting still holds).
  - `createRecordingFileInTx` (`used_bytes += sizeBytes`) and `finalizeSavedInTx` (`file_id`, `size_bytes`, preserved `status`) commit or roll back **atomically in ONE TX**.
  - On failure/rollback: `used_bytes` unchanged and `file_id`/`size_bytes` remain `NULL` → reservation is never prematurely released.
  - On commit: `used_bytes` incremented once AND `size_bytes` non-NULL → excluded from `D6` reservation and from duplicate saves even after a Drive file purge (`file_id` → `NULL`).
  - `finalizeSavedInTx` NEVER writes `media_stop_confirmed_at`.

---

## 11. Error Handling, Logging, and Background-Job Behavior

- Per-tenant fault isolation in `checkActiveRecordingsStorage` and per-recording fault isolation in `recoverUnconfirmedMediaStops`.
- Telemetry errors/invalid rates safely fall back to elapsed estimation and `recordings.bytes_per_minute` (`10_485_760`).
- Redis outages never block DB-backed 0-minute stop transitions (`D5`) or atomic DB recovery claim release.
- Exhausted stop recoveries surface durably via `audit_log`, `team_alerts` (`OQ-5-A`), BullMQ failed set, and `recordings.stop_exhausted_at IS NOT NULL` + `media_stop_confirmed_at IS NULL`.

---

## 12. Automated Testing Strategy (Test Plan Only — No Test Files Modified in Stage 1)

### 12.1 Unit & Component Tests (`media-server.test.ts`, `recording.service.test.ts`, `meetings.jobs.test.ts`)
1. **`D1` Shared-Pool & Rate Calculations:**
   - 2+ active recordings with identical `bytesPerMinute` (`N × rate`) and 2+ with different `bytesPerMinute` (`SUM(rate_i)`).
   - Wall-clock `minutesLeft`, floor display (`10.8 → 10`, `9.9 → 9`), exact internal BigInt thresholds, large `BigInt` (> `2^32`), invalid/zero/negative rate fallbacks, `drive_user_limits` excluded.
2. **`D2` Atomic Redis Episode-Token Claim, Interleaving & Recovery:**
   - Previously observed token vs. different/new claim token; Recovery CAS refuses to delete a different token (`returns 0`).
   - **Documented 5-step interleaving:** Low-space tick encounters old token → Recovery tick reads `> 10` min → Low-space tick `SET ... NX` fails (`null`) → Recovery tick CAS deletes old token → Low-space tick retries and succeeds cleanly on the **next scheduled tick**.
   - Concurrent monitor ticks racing on `SET ... NX` → at most one wins.
   - `sendMessage` throws → Lua CAS releases own token only (delayed rollback cannot delete a different token).
   - Post-purchase recalculation `> 10` min clears previously observed token (checkout/webhook alone does not clear it) → later drop `<= 10` min sends fresh alert.
   - Redis errors on `GET`/`SET NX`/`EVAL` never block the 0-minute DB/outbox stop path; recovery resumes cleanly once Redis returns.
3. **`D3` & At-Least-Once Delivery Semantics:**
   - Room-wide `mediaServer.sendMessage(roomId, { type: "recording_low_space", payload })` contains `targetRole: "host"`, floored `remainingMinutes`, `freeBytes`, `drive_storage_50gb` buy-storage action, and **omits `hostUserId`**.
   - Delivered-then-error scenario verifies documented at-least-once with duplicate mitigation behavior.
4. **`D5` Recovery Ownership & Concurrency (§4.2):**
   - Two workers concurrently attempt `acquireStopRecoveryClaim` for the same recording → **exactly one** acquires ownership.
   - Worker B cannot release Worker A's claim (token-fenced release affects `0` rows).
   - Expired claim (`stop_recovery_claimed_until <= NOW(3)`) is safely acquired by another worker with a new UUID token.
   - Simulated worker crash leaves no permanent lock once lease expires.
   - Worker that loses ownership (or has `< 15s` remaining lease margin) aborts before calling BullMQ `remove()` or `add()`.
   - Concurrent `recording-storage-check` and `meetings.sweeper.ts` runs do not duplicate recovery waves or job replacements.
5. **`D5` Stop Confirmation Semantics (§4.1):**
   - Generic / unverified HTTP `404` leaves `media_stop_confirmed_at = NULL` and triggers retry/escalation.
   - Specifically documented adapter "already stopped" confirmation is accepted ONLY when explicitly defined by adapter contract.
   - Network timeout and unresolved SFU failures leave `media_stop_confirmed_at = NULL`.
   - Only genuine successful SFU confirmation stamps `media_stop_confirmed_at`.
   - `recording_finished` / save finalization alone does **NOT** stamp `media_stop_confirmed_at`.
6. **`D5` & `OQ-1` Wave Budget, One-Time Exhaustion & Manual Replay (§4.3):**
   - Wave 1 (5 attempts) → 5-min cooldown → Wave 2 (5 attempts) → 5-min cooldown → Wave 3 (5 attempts) = 15 automatic attempts max; retries stop after Wave 3.
   - Simulated worker crash after DB commit / Redis data loss (`getJob === null`) / `completed` job with `media_stop_confirmed_at IS NULL` / `waiting`/`active`/`delayed` skip all verified.
   - Exhaustion after Wave 3 creates **one** `stop_exhausted_at`, **one** logical `audit_log`, and **one** recoverable critical notification (`meetings.recording_stop_exhausted` → `raiseTeamAlert` under `OQ-5-A`).
   - Repeated sweeper runs after exhaustion create **zero** duplicate audits and **zero** duplicate notifications.
   - Concurrent workers racing on exhaustion cannot create duplicate exhaustion events.
   - Notification delivery failure remains recoverable via outbox / `team_alerts` retry (not marked delivered merely on enqueue).
   - Manual Replay after exhaustion increments `stop_recovery_generation`, clears `stop_exhausted_at`, records `recording.stop_media_server_manual_replay` audit, enqueues a new Wave 1, and does **NOT** set `media_stop_confirmed_at`.
   - Isolated failure domains: `notify_stopped` failure does not block `stop_media_server` or `cancel_auto_stop`; `cancel_auto_stop` failure does not block others; stale `recording.auto_stop` after `stopped_no_space` is harmless.
7. **`D6` & `OQ-2` Unsaved Reservation, Staleness Expiry & Zero Double-Counting:**
   - Active recording + unsaved stopped recording (`processing` / `stopped_no_space`, `file_id = null, size_bytes = null`) both deducted from `pool.freeBytes`; only active recording included in `aggregateBytesPerMinute`.
   - Reservation remains included **before** `UNSAVED_RESERVATION_STALENESS_TIMEOUT` elapses.
   - After timeout elapses, explicit audited stale classification releases reservation without setting `media_stop_confirmed_at` and without faking save/charge.
   - Failed/rolled-back save leaves reservation intact (never prematurely released).
   - Successful save atomically increments `used_bytes` and sets `file_id` + `size_bytes` → excluded from reservation with zero double counting.
   - Late `recording_finished` callback after stale resolution cannot double-count storage or violate state invariants (tested for confirmed `OQ-2b` policy).
   - Exact `UNSAVED_RESERVATION_STALENESS_TIMEOUT` value kept parameterized until user confirms `OQ-2a`.
8. **Save Idempotency & Schedule Routing:**
   - Duplicate `recording_finished` (without `stoppedReason`) on `stopped_no_space`, duplicate `recording.save` job, crash/retry after `objectStorage.put`, post-purge (`file_id = NULL`, `size_bytes != NULL`) duplicate rejection, host `recording.ready` `dedupeKey`, `SCHEDULED_JOBS` + `processRecordingJob` routing.

### 12.2 Phase 3 Exit Condition Jest E2E Test (`tests/e2e/recording-storage-limit.e2e.test.ts`)
Runs in CI (`npm run test:integration`) with `FakeMediaServer`, `createLocalStorage`, and `FakePaymentGateway`:
- **(a)** 25 free min → start refused (`409 RECORDING_INSUFFICIENT_STORAGE`).
- **(b)** 40 free min → start → advance to 10 min left → `recording_low_space` room broadcast (`drive_storage_50gb` action, floored minutes, no `hostUserId`) → advance to 0 min left → `status = 'stopped_no_space'`, meeting still `live`, durable outbox + 3 stop jobs execute and stamp `media_stop_confirmed_at` → signed `recording_finished` (no `stoppedReason`) → full-size MP4 saved in host's Drive `Recordings` folder, `status` stays `'stopped_no_space'`, `used_bytes` includes it over-quota-safely, 100% `storage.usage_alert` sent once, host `recording.ready` sent once.
- **(c)** 40-min start → buy 1 × `drive_storage_50gb` (prorated + 14% VAT) with 12 min left → fake Kashier webhook → `storage-recalculate` raises `extra_bytes` by 50 GiB within 30s → no alert, no stop, recording continues; **plus** post-alert purchase sub-scenario verifying atomic Lua CAS key clear when remaining time rises `> 10` min and fresh alert on later drop to `<= 10` min.
- **(d)** Same payment webhook delivered twice adds 50 GiB once (never twice).
- **(e)** Pool full → Drive upload (`409 DRIVE_POOL_FULL`) and new recording (`409 RECORDING_INSUFFICIENT_STORAGE`) refused while existing files still download.
- **Additional required scenarios:** Trial add-on refusal (`409 TRIAL_CANNOT_BUY_ADDONS`), `removeSubscriptionAddon` / `assertCanShrink` (`BR-09`), `mail`/`drive` pool isolation (`BR-10`), and cross-tenant isolation.

### 12.3 Offline Stage 2 Verification Commands
- `npx prisma validate`, `npm run check:circular`, `npm run typecheck`, `npm run lint`, `npm run build`, targeted Jest suites, and `npm run test:integration`.
- Live DB/Redis operations deferred to separately approved Pre-PR Verification Gate / Stage 4.

---

## 13. Documentation Deliverables (Stage 2)

1. `AGENT/features/meetings-recording-storage-limit/IMPLEMENTATION_REPORT.md` (with all 4 mandatory history sections).
2. `AGENT/PR/meetings-recording-storage-limit.md` (10-section PR draft, no links to `IMPLEMENTATION_PLAN.md`).
3. `AGENT/features/meetings-recording-storage-limit/HANDOFF.md` (updated 12-section handoff).
4. `prisma/README.md` §33 (and §30 if `OQ-5-A`).
5. `AGENT/project-context/` updates (`BACKGROUND_JOBS_AND_EVENTS.md`, `DATABASE_ARCHITECTURE.md`, `EXTERNAL_INTEGRATIONS.md`, `KNOWN_LIMITATIONS_AND_RISKS.md`, `TESTING_ARCHITECTURE.md`).
6. `docs/postman/`: `N/A` (no HTTP endpoints changed).

---

## 14. Implementation Order and Dependencies

1. **Pre-Stage 2 Prerequisites:**
   - User confirms `OQ-2a` (exact `UNSAVED_RESERVATION_STALENESS_TIMEOUT`), `OQ-2b`, `OQ-3`, `OQ-4`, and `OQ-5`, and explicitly approves Rev. 4 for Stage 2.
   - User commits, pushes, and merges `feat/viewer-accounts` into `main` so working tree is clean.
2. **Pre-Implementation Git Workflow:** Verify clean working tree, `git fetch origin main`, `git checkout -b feat/meetings-recording-storage-limit origin/main`.
3. **Step 1 — Prepared Schema, Migration & Seed Sources:** Update `prisma/schema/meetings.prisma` (and `platform.prisma` / `platform.seed.ts` / `setting.schemas.ts` per confirmed `OQ-2a`/`OQ-5`), author hand-written additive migration SQL (prepared only), update `prisma/README.md`.
4. **Step 2 — MediaServer Telemetry:** Add optional `getRecordingTelemetry` on `MediaServerAdapter` + `FakeMediaServer.setRecordingTelemetry` + tests.
5. **Step 3 — Outbox Events & Repository:** Add `meetings.recording_stop_requested` & `meetings.recording_stop_exhausted`, consistent monitor snapshot read, atomic DB recovery claim/fence/release, `markMediaStopConfirmed`, `markStopRecoveryExhaustedOnce`, `initiateManualStopReplay`, stale reservation classifier, and updated `finalizeSavedInTx`.
6. **Step 4 — Service Logic:** Implement `checkActiveRecordingsStorage` (`D1`–`D6`, `OQ-2`), 3 isolated stop handlers, `recoverUnconfirmedMediaStops` (`OQ-1` 3 waves × 5 attempts), `manualReplayMediaStop`, and `stopped_no_space` save-job fix.
7. **Step 5 — Worker Jobs, Critical Listeners, Sweeper & Schedule:** Wire `meetings.jobs.ts`, `meetings.sweeper.ts`, `meetings/index.ts`, `src/apps/worker.ts`, and `src/core/queue/schedules.ts`.
8. **Step 6 — Unit Tests & Phase 3 Exit E2E Test:** Implement all tests in §12.1 and §12.2 (`tests/e2e/recording-storage-limit.e2e.test.ts`).
9. **Step 7 — Offline Checks & Stage 2 Docs:** Run offline checks, inspect Git diff, write Stage 2 docs, and stop before any Git commit/push or DB operation.

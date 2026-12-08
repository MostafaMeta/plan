# Implementation Plan — Meetings Cloud Recordings

**Feature Folder:** `AGENT/features/meetings-recordings/`  
**Stage:** Stage 1 — Review & Planning (Awaiting Explicit User Approval)  
**Target Modules:** `src/modules/meetings/recordings/`, `src/integrations/media-server/`, `src/modules/meetings/meetings.jobs.ts`, `src/modules/meetings/media-server.webhook.ts`, `src/modules/meetings/meetings.sweeper.ts`, `src/modules/storage/`, `src/apps/worker.ts`, `prisma/schema/meetings.prisma`, `prisma/seed/catalog.seed.ts`, `prisma/seed/platform.seed.ts`

---

## 1. Scope, Requirements, and Acceptance Criteria

### 1.1 Business & Functional Scope
Implement end-to-end server-side (cloud) meeting recording across the Meetings, Media Server, Storage/Drive, Billing/Catalog, Identity, and Platform Notification modules:

1. **Inclusion & Entitlements (`FR-REC-01`, `BR-23`, `FR-PER-26`, `BRD §27`):**
   - Cloud recording is included with meetings on every plan that has meetings — no separate recording add-on.
   - Trial: `recording.enabled = false`.
   - Personal Free: `recording.enabled = false` (`FR-PER-26`).
   - Personal Plus & Personal Pro: `recording.enabled = true`, `recording.max_minutes = 240`.
   - Workspace Business & Pro: `recording.enabled = true`, `recording.max_minutes = 240`.
   - Workspace Mini, Lite, and Basic: `recording.enabled = meetings.enabled` (`BRD §27`), `recording.max_minutes = 240`. Fix `prisma/seed/catalog.seed.ts` (and entitlement resolution if approved under D3) so Mini, Lite, and Basic with the `meetings_host` add-on can record.
2. **Pre-Start Storage Estimate (`FR-REC-04`, `UC-03` Step 1 & Alt 1):**
   - Provide a room estimate endpoint returning `availableMinutes = floor(freeBytes / bytesPerMinute)` computed from the tenant's Drive pool (`storage/index.ts` `get(tenantId, "drive")`), `freeBytes`, `bytesPerMinute`, `minRequiredMinutes: 30`, `canStart`, and `maxDurationMinutes`.
   - Refuse starting a recording when fewer than 30 minutes of storage are available, returning the estimate in the error details so the room UI can disable the button and present a "buy storage" CTA.
3. **Start & Stop Recording (`FR-REC-02`, `FR-REC-03`, `FR-REC-08`, `FR-MQ-13`, `D-08`, `UC-03` Steps 1–3):**
   - Only the meeting's host or a registered co-host (`meeting_co_hosts`) may start or stop recording (a same-tenant member who is neither host nor co-host receives `403 FORBIDDEN`; cross-tenant receives `404 NOT_FOUND`).
   - Route guard order (`Architecture §10`): `requireAuth` → `requireStatus("full")` (`§25`: meetings stop in restricted/suspended) → `requireRole("meetings.record")` (`§26`) → `requireEntitlement("recording.enabled")` (`§27`) → `validate(...)`, plus `users.meetings_enabled = true` check in the service for `billing`, `developer`, and `member` (`§26 *`).
   - Meeting must be `live` and must not already have an active (`status = 'recording'`) recording.
   - Insert the `recordings` row (`status = 'recording'`, `started_by`, `started_at`) inside a transaction; post-commit call `mediaServer.startRecording(...)`. If the media server fails, mark the row `failed`.
   - Broadcast recording start/stop notifications to everyone in the room via `mediaServer.sendMessage(...)` (`FR-REC-03`).
   - Stop on explicit host/co-host request, when the meeting ends (`room_finished` webhook, `endMeeting`, `meeting.auto_end`, or sweeper termination), or automatically at `recording.max_minutes` (`240` min / `14400` s, `FR-REC-08`, `D-08`): transition `recording → processing`, set `ended_at = now`, and call `mediaServer.stopRecording(...)`.
4. **Media Server Adapter & Webhook Ingestion (`Architecture §13, §14, §20`, `Schema_Guides/Schema_meetings`):**
   - Extend `MediaServerAdapter` and stateful in-memory `FakeMediaServer` with `startRecording`, `stopRecording`, and artifact retrieval (`getRecordingArtifact` for fake/test handoff). No real SFU adapter is built yet (`Architecture §20`).
   - Extend `POST /webhooks/media-server` (already HMAC-verified via `verifyWebhook`) to accept `recording_finished` and `recording_failed`, respond fast (`204`), and enqueue onto `QUEUE_NAMES.RECORDINGS` with deterministic `jobId` derived from `recordingId` so duplicate callbacks are deduplicated.
   - Wire `QUEUE_NAMES.RECORDINGS` processing in `src/apps/worker.ts`.
5. **Save Job, Drive Integration, Storage Accounting & Retention (`FR-REC-06`, `FR-REC-09`, `FR-REC-10`, `FR-REC-12`, `BR-11`, `UC-03` Steps 4–5, `§14.3`, `§28`, Email 12.16):**
   - Idempotent save job: immediately stop if the recording is already `ready` (re-checked inside a row-locked DB transaction).
   - Store the recording in `ObjectStorage` under tenant-prefixed key `t_<tenantId>/recordings/<recordingId>.mp4` (`video/mp4`).
   - Through `storage/index.ts`, create the `drive_files` row (`kind = 'recording'`, `owner_user_id = meeting.hostUserId`, `mime_type = 'video/mp4'`, name including meeting title and date) + `drive_file_versions` v1 inside the host's `Recordings` system folder (`drive_folders.system_kind = 'recordings'`, lazily created if missing), and atomically add `size_bytes` to the `drive` pool **even if `used_bytes` exceeds `base_bytes + extra_bytes`** (UC-03: nothing recorded may be lost), strictly once (`BR-11`), followed by post-commit 80/95/100% alert evaluation (`poolService.evaluateAlerts`).
   - Update `recordings` (`file_id`, `size_bytes`, `duration_seconds`, `status = 'ready'`, `retain_until = ended_at + tenants.recording_retention_days` when set, else `NULL`).
   - After commit, notify the host via **email** and **dashboard (`in_app`)** using seeded bilingual templates (`FR-REC-09`, `§14.3`, Email 12.16) with meeting name and date, deduplicated per recording.
   - On `recording_failed`, transition `recording`/`processing` → `failed` (never overwriting `ready`).
6. **List, Search & Detail (`FR-REC-07`, `UC-03` Acceptance, `Architecture §15`):**
   - `GET /api/v1/recordings`: cursor-paginated list of the host's recordings, filterable by meeting `title`, date range (`from` / `to`), `attendee` (joined against `meeting_participants.display_name` with a `FULLTEXT` ngram index), and optional `status`.
   - `GET /api/v1/recordings/:id`: single recording detail including the meeting's attendee list (`meeting_participants`). Cross-tenant recording IDs return `404 NOT_FOUND`.

### 1.2 Out of Scope (Explicitly Excluded)
- Recording sharing, viewer access grants, view logs, and access requests (`recording_shares`, `recording_views`, `recording_access_requests`, `src/modules/meetings/recording-shares/`, `FR-REC-13..20`, `FR-VWR-*`).
- Automatic retention deletion sweeper for expired `retain_until` recordings (recording sets `retain_until` per `FR-REC-10`; purge job is a separate retention/maintenance task unless requested).
- Real SFU provider implementation (`Architecture §20`).
- Arabic transcription/summarization (`FR-REC-11`, v1.1).

### 1.3 Acceptance Criteria
1. A host starts and stops a recording and later finds it in Drive › Recordings with the meeting name and date (`video/mp4`, `kind = 'recording'`).
2. The `drive` storage pool's `used_bytes` grows by exactly the recording size, once, even if the `recording_finished` webhook callback repeats.
3. Saving succeeds even when the `drive` pool is already full (nothing recorded is lost), and runs the 80/95/100% storage alert check.
4. The host receives one "recording ready" email and one dashboard (`in_app`) notice after processing.
5. Starting with less than 30 minutes of estimated space is refused with the estimate; trial and Personal Free are refused; a member who is neither host nor co-host receives `403`; Mini, Lite, and Basic with meetings can record.
6. `retain_until` is computed from `tenants.recording_retention_days` (e.g., 90 days) when set and `NULL` when empty.
7. Recordings are searchable by meeting title, date range, and attendee name (`FULLTEXT` on `meeting_participants.display_name`), and another tenant's recording returns `404`.

---

## 2. Review Findings and Relevant BRD / Schema Lesson References

### 2.1 Repository & Git Continuity Verification
- **Active Git branch:** `feat/platform-content` at `e056b67` (clean working tree; 2 commits ahead of `origin/main` `4352424`). Pre-existing stashes `stash@{0}`..`stash@{10}` are unrelated and untouched. After Stage 1 approval, we will fetch `origin/main` and branch from `origin/main` using the user-provided branch name.
- **Empty placeholder files verified:** `src/modules/meetings/recordings/{recording.controller.ts,recording.repository.ts,recording.routes.ts,recording.schemas.ts,recording.service.ts}` are 0 bytes; `recording.service.test.ts` contains a single `test.todo`.
- **Existing queue declaration:** `QUEUE_NAMES.RECORDINGS = "recordings"` and `queues.recordings` already exist in `src/core/queue/queues.ts`, and `src/apps/worker.ts` spawns a BullMQ `Worker` for every entry in `QUEUE_NAMES`, but `processJob()` has no `QUEUE_NAMES.RECORDINGS` branch yet (jobs would silently return `{ status: "completed" }` without doing work!).
- **Existing unused domain event:** `src/core/events/events.ts` lines 320–325 already declare `"meetings.recording_ready": { tenantId: string; meetingId: string; recordingUrl: string; durationSeconds: number }`.

### 2.2 Critical Codebase Discrepancies Found During Review
1. **`storage/drive/recordings.service.ts` fails closed on full pool (`UC-03` conflict):**
   - `src/modules/storage/drive/recordings.service.ts` already implements `findOrCreateRecordingsFolder` and `createFileInUserFolder` (exported from `src/modules/storage/index.ts`), **but** `createFileInUserFolder` calls `tryConsumeDrivePool()` which throws `409 DRIVE_POOL_FULL` when `used_bytes + sizeBytes > base_bytes + extra_bytes` (tested in `recordings.service.test.ts`).
   - Additionally, `createFileInUserFolder` opens its own transaction; calling it outside the recording-finalization transaction would create a crash window where `used_bytes` is incremented before `recordings.status` becomes `'ready'`, risking double-counting on BullMQ retry.
   - `storage_pools` has `CHECK (used_bytes >= 0)` and intentionally has **no** upper-bound CHECK against `base_bytes + extra_bytes` (`prisma/migrations/20261114120000_storage_pools/migration.sql`), so unconditional over-pool accounting is already safe at the DB level.
2. **`catalog.seed.ts` & `entitlement.service.ts` block Mini/Lite/Basic from recording (`BRD §27` / `BR-23` conflict):**
   - `prisma/seed/catalog.seed.ts` seeds `"meetings.enabled": "false"` and `"recording.enabled": "false"` on `mini`, `lite`, and `basic`, while the `meetings_host` add-on only grants `{ "meetings.enabled": "true" }` (missing `"recording.enabled": "true"`).
   - `recording.max_minutes` (`240` in `BRD §27`) is currently unseeded on all Workspace and Personal plans in `catalog.seed.ts` (only `trial.entitlements` in `platform.seed.ts` seeds `"recording.max_minutes": "0"`).
   - `seedCatalog()` uses `upsert(..., update: {})`, enforced by `prisma/seed/seed.test.ts`.
3. **Missing notification template for Email 12.16:**
   - `prisma/seed/platform.seed.ts` has `meeting.invite`, `meeting.credit_80`, `meeting.credit_100`, and `storage.usage_alert`, but **no** template for recording ready (`§14.3`, Email 12.16).
4. **Drive user limits already exclude recordings:**
   - `src/modules/storage/pools/drive-user-limit.ts` explicitly documents owner decision 1B: *"Only `kind = file` uploads are checked; callers skip recordings."*
5. **Permission asterisk check (`§26 *`):**
   - `src/core/auth/permissions.ts` already defines `"meetings.record"` in `PERMISSIONS_MATRIX` (all 5 customer roles) and in `MEETINGS_ENABLED_ACTIONS`, with the comment that `billing`, `developer`, and `member` also require `users.meetings_enabled = true`.
6. **Raw SQL pattern for Stage 2 offline typecheck without `prisma generate`:**
   - Following `src/modules/platform/alerts/team-alert.repository.ts`, `src/modules/platform/content/content.repository.ts`, and `src/modules/storage/drive/drive.repository.ts` (see `prisma/README.md` §30 & §32), accessing the newly added `recordings` table via parameterized `Prisma.sql` (`$queryRaw` / `$executeRaw`) in `recording.repository.ts` allows `npm run typecheck`, `npm run lint`, `npm run build`, and Jest tests to pass cleanly in Stage 2 before `prisma generate` runs in a Pre-PR Verification Gate — and is required anyway for MySQL `FULLTEXT` `MATCH ... AGAINST` search.

### 2.3 Reference Map
- **BRD v1.8:** §10.1 (`FR-REC-01`..`FR-REC-10`), §10.2 (`FR-REC-12`), `BR-11`, `BR-23`, `FR-MQ-13`, `D-08`, `D-10`, `D-16`, `FR-PER-26`, `UC-03` (steps 1–5, alternatives, acceptance), §14.3 (recording ready → host, email + dashboard), §25 (restricted/suspended stop meetings), §26 (`meetings.record` + `*` for billing/developer/member), §27 (`recording.enabled`, `recording.max_minutes = 240`), §28 (retention default: no limit).
- **Schema Lessons:** Lesson 12 (`meetings.recordings`, `meeting_participants`, `meeting_co_hosts`) and Lesson 11 (`storage.drive_files kind = recording`, `drive_folders system_kind = recordings`, `storage_pools`).
- **Backend Architecture:** §5 (module boundaries), §10 (guard order), §11 (tenant isolation), §12 (Prisma + hand-written SQL CHECKs listed in `prisma/README.md`), §13 (`recordings` queue), §14 (`MediaServer`, `ObjectStorage`), §15 (cursor pagination, unified `{ code, message, details }` bilingual errors), §20 (SFU not chosen yet).
- **Desktop HTML (`MailReal-Desktop-Complete.html`):** Screen `4.3` (Drive › Recordings list & retention banner), Screen `5.3` (live room recording indicator & stop button), Screen `5.4` (recording detail: duration, size, attendees, delete date), Email `12.16` (recording ready email: title, duration, size, Drive link).

---

## 3. Confirmed Requirements, Proposed Decisions, and Unresolved Questions

### 3.1 Confirmed Requirements (Fixed by BRD / Schema Lessons / Task Spec)
- Table `recordings` with exact 10 Schema Lessons columns (`id`, `meeting_id`, `started_by`, `file_id`, `status`, `started_at`, `ended_at`, `duration_seconds`, `size_bytes`, `retain_until`), no `tenant_id` column, `file_id → drive_files(id) ON DELETE SET NULL`, hand-written SQL CHECKs `duration_seconds BETWEEN 0 AND 14400` and `size_bytes >= 0`, documented in `prisma/README.md`.
- `FULLTEXT` index on `meeting_participants(display_name)` (`WITH PARSER ngram`) for attendee search.
- Pre-start minimum space: 30 minutes (`< 30` refused with estimate).
- Max single recording duration: `recording.max_minutes` (`240` min / `14400` s); auto-stop if still running.
- Only host or `meeting_co_hosts` may start/stop; same-tenant non-host/non-co-host → `403`; cross-tenant → `404`.
- Guard order on start: `requireAuth` → `requireStatus("full")` → `requireRole("meetings.record")` → `requireEntitlement("recording.enabled")` → `validate` (+ `users.meetings_enabled` for `billing`/`developer`/`member`).
- Room broadcast via `MediaServer` on start and stop.
- Save always succeeds even if the Drive pool is full; `drive` pool `used_bytes` increases by the exact size **once**, even on duplicate webhooks/retries, and runs 80/95/100% alert evaluation.
- File saved in host's Drive › `Recordings` (`system_kind = 'recordings'`), `kind = 'recording'`, `mime_type = 'video/mp4'`, object key prefixed with `t_<tenantId>/`, named with meeting title and date.
- Host receives one email + one dashboard (`in_app`) notice after commit.
- `retain_until = ended_at + tenants.recording_retention_days` when set, else `NULL`.
- `GET /api/v1/recordings` (cursor-paginated, filtered by meeting title, date range, attendee name) and `GET /api/v1/recordings/:id` (includes attendee list).

### 3.2 Unresolved Decisions Needing User Confirmation

| ID | Topic | What Is Unclear / Why It Matters | Options | Recommendation |
|---|---|---|---|---|
| **D1** | **Bytes per minute for pre-start estimate (`FR-REC-04`)** | Neither BRD nor Schema Lessons defines a fixed bytes/minute rate for MP4 cloud recordings (Screen 5.4 shows `600 MB` for `50:12` ≈ 12 MB/min; Screen 5.3 shows `180–315 MB/hr` network). Determines when `< 30` min refusal triggers. | **A)** Seed configurable platform setting `recordings.bytes_per_minute` (default `10_485_760` = 10 MiB/min, so 30 min = 300 MiB, tunable without deploy once real SFU is chosen) with safe constant fallback.<br>**B)** Hardcoded constant in `src/config/constants.ts` (e.g., `10_485_760` bytes/min). | **Option A** — configurable `platform_settings` key `recordings.bytes_per_minute` (default `10_485_760`, fallback to constant if unseeded in tests). |
| **D2** | **Host personal Drive limit (`drive_user_limits`) in pre-start estimate** | Prompt explicitly asks whether the host's per-user Drive limit counts in the estimate. Existing `drive-user-limit.ts` (owner decision 1B) states *"Only `kind = file` uploads are checked; callers skip recordings."* | **A)** Exclude `drive_user_limits` — compute estimate strictly from tenant `drive` pool free space (`storage.get(tenantId, "drive").freeBytes`), matching Decision 1B.<br>**B)** Cap estimate by `min(poolFreeBytes, hostRemainingUserLimitBytes)` when a host limit row exists. | **Option A** — use Drive pool free space only, consistent with Decision 1B and the task formula. |
| **D3** | **Mini / Lite / Basic `recording.enabled = meetings.enabled` in seed & resolver (`BRD §27`)** | `catalog.seed.ts` sets `recording.enabled: "false"` on `mini`/`lite`/`basic` and `meetings_host` add-on only grants `meetings.enabled: "true"`. Also `recording.max_minutes` (`240`) is unseeded on all paid plans. | **A)** Add `"recording.enabled": "true"` to the `meetings_host` add-on AND seed `"recording.max_minutes": "240"` on all 5 paid Workspace plans (`mini`–`pro`) + `personal_plus`/`personal_pro` (`"0"` on `personal_free`), AND in `EntitlementService.resolve()` derive `recording.enabled = "true"` whenever a paid Workspace plan (`mini`/`lite`/`basic`) resolves `meetings.enabled = "true"` (covers admin overrides too) unless explicitly overridden to `"false"`.<br>**B)** Only update `catalog.seed.ts` (`meetings_host` grants `"recording.enabled": "true"` + seed `"recording.max_minutes": "240"`), without touching `EntitlementService.resolve()`. | **Option A** — guarantees `recording.enabled = meetings.enabled` on Mini/Lite/Basic via both `meetings_host` add-on and entitlement overrides, while keeping `recording.enabled = "false"` when meetings are not enabled. |
| **D4** | **Estimate & Stop endpoint paths** | Prompt specifies `POST /api/v1/meetings/:id/recordings`, `GET /api/v1/recordings`, `GET /api/v1/recordings/:id`, and `POST /webhooks/media-server`, but leaves exact paths for Estimate and Stop to confirm. | **A)** `GET /api/v1/meetings/:id/recordings/estimate` and `POST /api/v1/meetings/:id/recordings/:recordingId/stop`.<br>**B)** `GET /api/v1/meetings/:id/recordings/estimate` and `POST /api/v1/meetings/:id/recordings/stop` (stops the active recording on meeting `:id` without requiring `:recordingId`). | **Option A** (explicit `:recordingId` matches `/participants/:participantId/leave` and prevents accidentally stopping a different recording). |
| **D5** | **`meetings.recording_ready` event & notification dispatch (`core/events/events.ts`)** | `events.ts` declares `meetings.recording_ready { tenantId, meetingId, recordingUrl, durationSeconds }` (unused). Signed URLs expire and should not be persisted in outbox; save job already runs asynchronously in the worker. | **A)** Emit `meetings.recording_ready` in the save TX (with non-expiring app URL `${FRONTEND_URL}/recordings/${recordingId}` and additive optional `recordingId?`, `fileId?`, `sizeBytes?`), AND call `notify()` (`email` + `in_app`) directly post-commit in `processRecordingSaveJob`.<br>**B)** Dispatch host `email` + `in_app` notifications via a worker outbox listener on `meetings.recording_ready` instead of directly in `processRecordingSaveJob`. | **Option A** — keeps `meetings.recording_ready` active for downstream modules, avoids expiring signed URLs in outbox, and ensures single-hop notification delivery in the save job. |
| **D6** | **Access scope & account status for `GET /api/v1/recordings` & `GET /api/v1/recordings/:id`** | Prompt says "the host's recordings" and "Another account's recording → 404". Clarify same-tenant non-host visibility and `restricted` (`read-only`) access. | **A)** Strictly the host's own recordings (`meeting.tenantId = actor.tenantId AND meeting.hostUserId = actor.userId`; non-host in same tenant gets `404` until `recording-shares` adds shared viewing), guarded by `requireStatus("read-only")` (so `restricted` tenants can still view existing recordings, while `suspended`/`cancelled` remain blocked) without requiring `recording.enabled`.<br>**B)** Allow `owner`/`admin` to see all tenant recordings in addition to the host. | **Option A** — matches prompt ("the host's recordings") and BRD §10.1/§10.2 privacy (recordings live in the host's personal Drive › Recordings folder). |
| **D7** | **`FR-REC-05` (10-min low-space warning) & `stopped_no_space` handling** | Prompt mentions `stopped_no_space` from Schema Lessons and cites `FR-REC-01..09`, while Requirements focus on pre-start 30-min check, manual/meeting-end/4h stop, and `recording_finished`/`recording_failed` webhooks (no real SFU byte stream exists yet). | **A)** Include `stopped_no_space` in DB enum and support `stoppedReason: "no_space"` on `recording_finished` webhook (still saves the partial recording into Drive so nothing is lost per UC-03, setting status to `stopped_no_space` with `file_id` populated), and defer live runtime low-space monitoring (`FR-REC-05`) to the real SFU integration task.<br>**B)** Also schedule a speculative delayed BullMQ timer at `(availableMinutes - 10) * 60s` on start to broadcast a `recording_low_space` room message via `mediaServer.sendMessage`. | **Option A** — honors UC-03 ("save what was recorded") and Schema Lessons without inventing inaccurate timers disconnected from real SFU bitrate; `FR-REC-05` live tracking is explicitly noted as a real-SFU follow-up. |

---

## 4. Existing Functionality and Components to Reuse

- **Auth & Guard Middleware (`src/core/auth/`):** `requireAuth`, `requireStatus("full" | "read-only")`, `requireRole("meetings.record")`, `requireEntitlement("recording.enabled")`, `validate` (`src/core/http/validate.ts`), `buildPaginatedResult` / `parsePagination` (`src/core/http/pagination.ts`), `AppError` (`src/core/errors/app-error.ts`).
- **Storage Public API (`src/modules/storage/index.ts`):**
  - `get(tenantId, "drive")` (`poolService.get`) for Drive pool free space.
  - `findOrCreateRecordingsFolder(tenantId, hostUserId)` for lazy creation of the host's personal `Recordings` system folder (`system_kind = 'recordings'`).
  - `poolService.evaluateAlerts(tenantId, "drive")` (re-exported via `storage/index.ts`) for idempotent post-commit 80/95/100% storage alerts.
  - Extend `src/modules/storage/pools/drive-pool.ts` and `src/modules/storage/drive/recordings.service.ts` with an atomic over-quota-safe transactional helper (`createRecordingFileInTx` + `ensureDrivePool`) exported from `src/modules/storage/index.ts`, preserving existing `createFileInUserFolder` fail-closed behavior and tests.
- **Identity Public API (`src/modules/identity/index.ts`):**
  - `isMeetingsEnabled(tenantId, userId)` for §26 `*` check.
  - `recordAudit(tx, ctx, ...)` for `audit_log` entries (`recording.started`, `recording.stopped`).
  - Add one small read-only helper `getTenantRecordingRetentionDays(tenantId, client?)` in `src/modules/identity/identity.public.ts` (exported via `identity/index.ts`).
- **Billing Public API (`src/modules/billing/index.ts`):** `get(tenantId, "recording.max_minutes")` / `getResolved`.
- **Platform Public API (`src/modules/platform/index.ts`):** `notify(ctx, input)` for bilingual `email` + `in_app` host notification with `dedupeKey`, and `getSetting` for `recordings.bytes_per_minute` (under D1-A).
- **Integrations:** `mediaServer` (`src/integrations/media-server/index.ts`) and `objectStorage` (`src/integrations/object-storage/index.ts`).
- **Meetings internals:** `meetingIdParamSchema` (`meeting.schemas.ts`), `sanitizeSearchTerm` pattern (`drive.service.ts`), `mediaServerWebhook` (`media-server.webhook.ts`), `meetings.sweeper.ts`, `meetings.events.ts`, `meetings.jobs.ts`, `queues.recordings` (`src/core/queue/queues.ts`).

---

## 5. Files / Modules to Create or Modify and Their Responsibilities

### 5.1 Prisma Schema, Migration, Seeds & Database Docs
- `prisma/schema/meetings.prisma` — Add `RecordingStatus` enum, `Recording` model (including mapped `activeMeetingId` VIRTUAL generated column), and `recordings Recording[]` relation on `Meeting`.
- `prisma/schema/identity.prisma` — Add `recordingsStarted Recording[] @relation("RecordingStarter")` reverse relation on `User`.
- `prisma/schema/storage.prisma` — Add `recordings Recording[]` reverse relation on `DriveFile`.
- `prisma/migrations/<timestamp>_meetings_recordings/migration.sql` — Hand-written additive SQL migration creating `recordings` with CHECK constraints, `VIRTUAL` `active_meeting_id` unique index, `ON DELETE SET NULL` FK on `file_id`, `ON DELETE CASCADE` FK on `meeting_id`, `ON DELETE RESTRICT` FK on `started_by`, and `FULLTEXT INDEX meeting_participants_display_name_ft (display_name) WITH PARSER ngram` on `meeting_participants`. *(Prepared only in Stage 2 — NOT applied.)*
- `prisma/README.md` — Document the new `recordings` CHECK constraints, `VIRTUAL` generated column `active_meeting_id`, `file_id` `ON DELETE SET NULL`, and `meeting_participants_display_name_ft` `FULLTEXT` ngram index.
- `prisma/seed/catalog.seed.ts` — Add `"recording.enabled": "true"` to `meetings_host` add-on and `"recording.max_minutes": "240"` to Mini/Lite/Basic/Business/Pro/Personal Plus/Personal Pro (`"0"` on `personal_free`), preserving `update: {}`.
- `prisma/seed/platform.seed.ts` — Seed `recording.ready` (`email` + `in_app`, `ar` + `en`, Email 12.16 copy) in `SEED_NOTIFICATION_TEMPLATES` and (under D1-A) `recordings.bytes_per_minute` (`10485760`) in `SEED_PLATFORM_SETTINGS`.
- `src/modules/platform/settings/setting.schemas.ts` — Register `"recordings.bytes_per_minute": positiveInteger` (under D1-A).

### 5.2 Core & Integrations
- `src/core/db/tenant-scope.ts` — Add `"Recording"` to `PLATFORM_GLOBAL_MODELS` (no `tenant_id`; always reached through a tenant-scoped `meetings` row).
- `src/core/errors/error-codes.ts`, `messages.en.ts`, `messages.ar.ts` — Add bilingual recording error codes: `RECORDING_INSUFFICIENT_STORAGE` (`409`), `RECORDING_ALREADY_ACTIVE` (`409`), `RECORDING_NOT_ACTIVE` (`409`), `RECORDING_START_FAILED` (`502`).
- `src/core/events/events.ts` — Add optional `recordingId?: string; fileId?: string; sizeBytes?: number` to `meetings.recording_ready` (under D5-A).
- `src/integrations/media-server/media-server.interface.ts` — Add `StartRecordingOptions`, `StartRecordingResult`, `RecordingSessionState`, extend `MediaServerWebhookEvent` with recording fields (`recordingId`/`recording_id`, `durationSeconds`/`duration_seconds`, `sizeBytes`/`size_bytes`, `reason`, `stoppedReason`/`stopped_reason`), and add `startRecording`, `stopRecording`, and `getRecordingArtifact` to `MediaServerAdapter`.
- `src/integrations/media-server/fake.media-server.ts` — Implement in-memory recording sessions (`startRecording`, `stopRecording`, `getRecordingArtifact`, test helpers `setRecordingArtifact` / `getRecordingState` / `getMessages`), clear state in `reset()`, and parse `recording_finished` / `recording_failed` payloads in `verifyWebhook()`.

### 5.3 Storage, Identity & Billing Supporting Extensions
- `src/modules/storage/pools/drive-pool.ts` — Add `consumeDrivePoolUnconditional(tx, tenantId, deltaBytes)` (`UPDATE storage_pools SET used_bytes = used_bytes + :deltaBytes WHERE tenant_id = :tenantId AND kind = 'drive'`) and `lockDrivePoolForUpdate(tx, tenantId)`.
- `src/modules/storage/drive/recordings.service.ts` — Add `createRecordingFileInTx(tx, input)` (creates `drive_files` `kind = 'recording'` + `drive_file_versions` v1 + links `current_version_id` + calls `consumeDrivePoolUnconditional`) and re-export `ensureDrivePool`, `evaluateDriveAlerts`, and `createRecordingFileInTx` from `src/modules/storage/index.ts`.
- `src/modules/identity/identity.public.ts` — Export `getTenantRecordingRetentionDays(tenantId, client?)` (automatically re-exported via `src/modules/identity/index.ts`).
- `src/modules/billing/entitlements/entitlement.service.ts` — (Under D3-A) ensure paid Workspace plans (`mini`/`lite`/`basic`) resolve `recording.enabled = "true"` whenever `meetings.enabled = "true"` unless explicitly overridden to `"false"`.

### 5.4 Meetings Module (`src/modules/meetings/`)
- `src/modules/meetings/recordings/recording.schemas.ts` — Zod schemas (`.strict()` where applicable): `recordingStopParamSchema`, `recordingIdParamSchema`, `listRecordingsQuerySchema`, `recordingWebhookFinishedSchema`, `recordingWebhookFailedSchema`.
- `src/modules/meetings/recordings/recording.repository.ts` — Parameterized `Prisma.sql` data access for `recordings` (strictly tenant-scoped via `JOIN meetings m ON m.id = r.meeting_id WHERE m.tenant_id = :tenantId`): lock meeting `FOR UPDATE`, insert recording, conditional status transitions (`recording → processing`, `recording → failed`, `recording|processing → ready|stopped_no_space`, `recording|processing → failed`), find active recordings by meeting, find overdue active recordings for sweeper, lock recording `FOR UPDATE` with meeting context, cursor-paginated search (`title`, `from`/`to`, `status`, `MATCH(mp.display_name) AGAINST (... IN BOOLEAN MODE)`), detail + attendees lookup.
- `src/modules/meetings/recordings/recording.service.ts` — Business logic for `estimateRecording`, `startRecording`, `stopRecording`, `stopActiveRecordingsForMeetingInTx` + `notifyAndStopMediaServerRecordingsAfterCommit`, `handleRecordingFinishedJob`, `handleRecordingFailedJob`, `handleRecordingAutoStopJob`, `listRecordings`, `getRecordingDetail`.
- `src/modules/meetings/recordings/recording.controller.ts` — Express controllers (`estimateRecordingController`, `startRecordingController`, `stopRecordingController`, `listRecordingsController`, `getRecordingDetailController`).
- `src/modules/meetings/recordings/recording.routes.ts` — Exports `meetingRecordingRoutes` (mounted at `/meetings/:id/recordings`) and `recordingRoutes` (mounted at `/recordings`).
- `src/modules/meetings/meetings.router.ts` — Mount `meetingRecordingRoutes` under `/meetings/:id/recordings` and `recordingRoutes` under `/recordings` behind `requireAuth`.
- `src/modules/meetings/media-server.webhook.ts` — Handle `recording_finished` and `recording_failed` (enqueue onto `queues.recordings` with deterministic `jobId`), and stop active recordings on `room_finished`.
- `src/modules/meetings/participants/participant.service.ts` — Stop active recordings on `endMeeting`.
- `src/modules/meetings/meetings.jobs.ts` — Add `processRecordingJob` (dispatches `recording.save`, `recording.failed`, `recording.auto_stop`), plus stop active recordings in `processMeetingAutoEndJob`.
- `src/modules/meetings/meetings.sweeper.ts` — Stop active recordings when terminating expired/invalid live meetings, AND add a sweep step stopping any `status = 'recording'` row that exceeded `recording.max_minutes` (`240` min / `14400` s) as durable Redis-loss fallback.
- `src/modules/meetings/meetings.events.ts` — Add `emitRecordingReady(tx, payload)` helper.
- `src/modules/meetings/index.ts` — Export `processRecordingJob` (and `recordingService` / types).
- `src/apps/worker.ts` — Add `else if (queueName === QUEUE_NAMES.RECORDINGS) { await processRecordingJob(job); }` in `processJob()`.

---

## 6. Integrations and Dependencies

- **Dependency Graph (`Architecture §5`, `0` cycles):**
  - `meetings` → `storage/index.ts` (`get`, `ensureDrivePool`, `findOrCreateRecordingsFolder`, `createRecordingFileInTx`, `evaluateAlerts`) — verified `storage` has zero imports from `meetings`.
  - `meetings` → `identity/index.ts` (`isMeetingsEnabled`, `getTenantRecordingRetentionDays`, `recordAudit`) — existing direction.
  - `meetings` → `billing/index.ts` (`get`, `getResolved`) — existing direction.
  - `meetings` → `platform/index.ts` (`notify`, `getSetting`) — existing direction.
  - `meetings` → `integrations/media-server/index.ts`, `integrations/object-storage/index.ts`.
  - `apps/worker.ts` → `meetings/index.ts` (`processRecordingJob`).
- **Internal `meetings/` acyclicity:** `recording.repository.ts` is a leaf dependency (imports only `core/db` and Prisma types); `participant.service.ts`, `meetings.sweeper.ts`, and `media-server.webhook.ts` use `recording.repository.ts` / `recording.service.ts` cleanly with no back-imports from `recording.service.ts` to `participant.service.ts`, `media-server.webhook.ts`, or `meetings.sweeper.ts`.

---

## 7. Database and Prisma Schema Changes

### 7.1 `recordings` Table (`prisma/schema/meetings.prisma` + SQL Migration)
Exact Schema Lessons columns plus `VIRTUAL` active-uniqueness column:
- `id CHAR(36) PRIMARY KEY`
- `meeting_id CHAR(36) NOT NULL` — FK → `meetings(id) ON DELETE CASCADE ON UPDATE RESTRICT`
- `started_by CHAR(36) NOT NULL` — FK → `users(id) ON DELETE RESTRICT ON UPDATE RESTRICT`
- `file_id CHAR(36) NULL` — FK → `drive_files(id) ON DELETE SET NULL ON UPDATE RESTRICT`
- `status ENUM('recording', 'processing', 'ready', 'failed', 'stopped_no_space') NOT NULL DEFAULT 'recording'`
- `started_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)`
- `ended_at DATETIME(3) NULL`
- `duration_seconds INT NULL` — hand-written `CONSTRAINT recordings_duration_seconds_chk CHECK (duration_seconds BETWEEN 0 AND 14400)`
- `size_bytes BIGINT NULL` — hand-written `CONSTRAINT recordings_size_bytes_chk CHECK (size_bytes >= 0)`
- `retain_until DATETIME(3) NULL`
- `active_meeting_id CHAR(36) GENERATED ALWAYS AS (IF(status = 'recording', meeting_id, NULL)) VIRTUAL` — `UNIQUE INDEX recordings_one_active_per_meeting_uq (active_meeting_id)` (VIRTUAL is required because `meeting_id` uses `ON DELETE CASCADE`; MySQL forbids STORED generated columns on CASCADE FKs — error 3823).
- Additional hand-written CHECK: `CONSTRAINT recordings_ended_after_started_chk CHECK (ended_at IS NULL OR ended_at >= started_at)`.
- Indexes:
  - `INDEX recordings_meeting_id_started_at_idx (meeting_id, started_at)`
  - `INDEX recordings_status_started_at_idx (status, started_at)` (for 4h sweeper)
  - `INDEX recordings_started_by_idx (started_by)`
  - `INDEX recordings_file_id_idx (file_id)`
  - `INDEX recordings_retain_until_idx (retain_until)` (for future retention cleanup)
- Charset/Collation: `DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci` (matching `meetings`, `users`, and `drive_files`).

### 7.2 `meeting_participants` FULLTEXT Index
- In the same migration:
  ```sql
  ALTER TABLE `meeting_participants`
      ADD FULLTEXT INDEX `meeting_participants_display_name_ft`(`display_name`) WITH PARSER ngram;
  ```
- Mirrors `drive_files_name_ft` (`WITH PARSER ngram`) so Arabic and English attendee searches work accurately across substrings and short names.

### 7.3 Stage 2 Database Execution Boundary
- Schema, migration SQL, and seed source files are **prepared only** during Stage 2.
- `prisma migrate deploy`, `prisma generate`, and `npm run db:seed` are **NOT** executed in Stage 2 and will be proposed for a separately approved Pre-PR Verification Gate if needed.

---

## 8. API Endpoints and Validation Changes

| Method | Full Mounted Path | Guards (Fixed Order) | Validation | Success |
|---|---|---|---|---|
| `GET` | `/api/v1/meetings/:id/recordings/estimate` | `requireAuth`, `requireStatus("full")`, `requireRole("meetings.record")`, `requireEntitlement("recording.enabled")` | `params: meetingIdParamSchema` | `200 OK` `{ availableMinutes, freeBytes, bytesPerMinute, minRequiredMinutes: 30, canStart, maxDurationMinutes }` |
| `POST` | `/api/v1/meetings/:id/recordings` | `requireAuth`, `requireStatus("full")`, `requireRole("meetings.record")`, `requireEntitlement("recording.enabled")` | `params: meetingIdParamSchema` | `201 Created` `{ id, meetingId, startedBy, status: "recording", startedAt, maxDurationMinutes, estimate }` |
| `POST` | `/api/v1/meetings/:id/recordings/:recordingId/stop` *(D4)* | `requireAuth`, `requireStatus("full")`, `requireRole("meetings.record")` | `params: recordingStopParamSchema` | `200 OK` `{ id, meetingId, status: "processing", startedAt, endedAt }` |
| `GET` | `/api/v1/recordings` | `requireAuth`, `requireStatus("read-only")` *(D6)* | `query: listRecordingsQuerySchema` (`title?`, `from?`, `to?`, `attendee?`, `status?`, `limit?`, `cursor?`) | `200 OK` `{ items, nextCursor }` |
| `GET` | `/api/v1/recordings/:id` | `requireAuth`, `requireStatus("read-only")` *(D6)* | `params: recordingIdParamSchema` | `200 OK` recording detail + `attendees: [...]` |
| `POST` | `/webhooks/media-server` *(extended)* | HMAC `x-media-signature` via `mediaServer.verifyWebhook` | Zod validation for `recording_finished` / `recording_failed` payloads | `204 No Content` |

**Validation notes:**
- UUID validation on `:id` and `:recordingId`.
- `listRecordingsQuerySchema` uses `.strict()`, bounds `limit` to `1..100` (default `20`), validates ISO timestamps for `from`/`to` and `from <= to`, trims `title` (`1..200`) and `attendee` (`1..60`), and sanitizes MySQL boolean-mode operators (`[+\-*@<>()~"]`) before `MATCH ... AGAINST` (returning `422 VALIDATION_FAILED` if no searchable characters remain).
- `sizeBytes` converted via BigInt-safe number check in JSON responses (same `toSafeBytes` convention as `pool.service.ts`).

---

## 9. Authentication, Authorization, Security, and Tenant Isolation

- **Tenant Isolation (`Architecture §11`):**
  - `recordings` has no `tenant_id` column (`"Recording"` added to `PLATFORM_GLOBAL_MODELS`). Every single query in `recording.repository.ts` joins `meetings` and explicitly binds `m.tenant_id = :tenantId` (or, for webhook/worker jobs initiated by `recordingId`, loads `recordings JOIN meetings` first and derives the authoritative `tenantId` and `hostUserId` strictly from `meetings`, never trusting webhook-supplied tenant/user fields).
  - Cross-tenant `meetingId` or `recordingId` always returns `404 NOT_FOUND`.
- **RBAC & Host/Co-host Authorization (`BRD §26`, `FR-REC-02`):**
  - `requireRole("meetings.record")` enforces the §26 matrix.
  - For `billing`, `developer`, and `member`, `isMeetingsEnabled(tenantId, userId)` enforces the `§26 *` flag (`403 MEETINGS_NOT_ENABLED_FOR_USER`). `owner` and `admin` are exempt from `*` per §26.
  - Room operations (`estimate`, `start`, `stop`) require `actor.userId === meeting.hostUserId` OR membership in `meeting_co_hosts` for that meeting; any other user in the same tenant receives `403 FORBIDDEN`.
  - List/Detail (`GET /api/v1/recordings`, `GET /api/v1/recordings/:id`) restrict strictly to `meeting.hostUserId === actor.userId` within `actor.tenantId` (under D6-A).
- **Account Status (`BRD §25`):**
  - `estimate`, `start`, and `stop` enforce `requireStatus("full")` (blocked in `restricted`, `suspended`, `cancelled`, `deleted`, `blocked`).
  - Read endpoints (`GET /api/v1/recordings`, `GET /api/v1/recordings/:id`) enforce `requireStatus("read-only")` (accessible in `trial`/`active`/`past_due`/`restricted`; blocked in `suspended`/`cancelled`/`deleted`/`blocked`).
- **Entitlements (`BRD §27`, `FR-PER-26`):**
  - `requireEntitlement("recording.enabled")` blocks Trial (`false`), Personal Free (`false`), and Mini/Lite/Basic without meetings (`false`), while allowing Mini/Lite/Basic with meetings, Business, Pro, Personal Plus, and Personal Pro.
- **Webhook & Object Storage Security:**
  - `POST /webhooks/media-server` verifies constant-time HMAC-SHA256 (`x-media-signature`) over raw request bytes (`401 WEBHOOK_SIGNATURE_INVALID`).
  - Object keys strictly use server-generated `t_${tenantId}/recordings/${recordingId}.mp4` (never client- or webhook-supplied paths; prevents path traversal and cross-tenant overwrite).
  - Sensitive data/secrets never logged or placed in job payloads; `audit_log` records `recording.started` and `recording.stopped`.

---

## 10. Concurrency Risks, Invariants, Locking (`L1` → `L8`), Constraints, and Retry Strategy

| Shared Resource / Invariant | Race Condition | Locking & Atomic Guard | DB Constraint | Retry / Idempotency Strategy |
|---|---|---|---|---|
| **At most 1 active recording per live meeting** | Two co-hosts click Start simultaneously | `SELECT ... FOR UPDATE` on `meetings` row inside start TX; check `status = 'live'` and no active recording | `VIRTUAL` column `active_meeting_id` + `UNIQUE INDEX recordings_one_active_per_meeting_uq` (`P2002` → `409 RECORDING_ALREADY_ACTIVE`) | Non-idempotent start fails fast with `409`; post-commit SFU failure marks row `failed` so a clean retry can start a new recording. |
| **Recording finalization & Drive pool `used_bytes` incremented strictly once (`BR-11`)** | Duplicate `recording_finished` webhook or BullMQ retry after partial work | Single atomic TX: lock `storage_pools` (`L2`) via `SELECT ... FOR UPDATE`, lock `recordings` row via `SELECT ... FOR UPDATE`, re-check `status !== 'ready' AND file_id IS NULL`, create `drive_files` + `drive_file_versions` + `UPDATE storage_pools SET used_bytes = used_bytes + :sizeBytes`, update `recordings` (`status = 'ready'`, `file_id`, `size_bytes`, `duration_seconds`, `retain_until`), insert outbox row | `storage_pools_used_bytes_chk` (`used_bytes >= 0`), `recordings_duration_seconds_chk` (`0..14400`), `recordings_size_bytes_chk` (`>= 0`), `drive_files_current_version_id_uq` | 1) Webhook uses deterministic `jobId: recording-save-${recordingId}`. 2) Worker re-checks `status === 'ready'` under row lock. 3) ObjectStorage `put` to deterministic key is idempotent. 4) Host `notify()` uses `dedupeKey: recording-ready:${recordingId}`. |
| **Stop race (host stop vs. meeting end vs. 4h auto-stop)** | Co-host clicks Stop at the exact moment `room_finished` or `recording.auto_stop` fires | Conditional atomic `UPDATE recordings SET status = 'processing', ended_at = NOW(3) WHERE id = :id AND status = 'recording'` | `recordings_ended_after_started_chk` | Only the single winner (`affectedRows === 1`) stops SFU & broadcasts `recording_stopped`; losers are safe no-ops (`200` on repeat HTTP stop). |
| **Failed callback vs. already-ready recording** | Late or out-of-order `recording_failed` after `recording_finished` succeeded | Conditional `UPDATE recordings SET status = 'failed', ended_at = COALESCE(ended_at, NOW(3)) WHERE id = :id AND status IN ('recording', 'processing')` | Status enum | Never downgrades a `ready` or `stopped_no_space` recording. |
| **Lazy `Recordings` system folder creation** | Two recordings for the same host finish simultaneously before folder exists | Existing `findOrCreateRecordingsFolder` catches `P2002` on `drive_folders_parent_name_alive_uq` and re-reads | `drive_folders_parent_name_alive_uq` | Safe under concurrency; already tested in `recordings.service.test.ts`. |

**InnoDB Lock Order Verification (`L1` → `L8`):**
- Save TX locks `L2 storage_pools` before `recordings` (outside `L1`–`L8`) and inserts into `drive_files` / `drive_file_versions` (outside `L1`–`L8`); never touches `L1` or `L3`–`L8`.
- Start/Stop TX locks only `meetings` / `recordings` (outside `L1`–`L8`).
- Zero lock-order inversions possible.

---

## 11. Error Handling, Logging, and Background-Job Behavior

- **Errors (`AppError` with `ar` + `en` messages):**
  - `403 FORBIDDEN`: same-tenant member who is neither host nor co-host.
  - `403 MEETINGS_NOT_ENABLED_FOR_USER`: `billing`/`developer`/`member` with `users.meetings_enabled = false`.
  - `403 FEATURE_NOT_IN_PLAN`: trial, Personal Free, or Mini/Lite/Basic without meetings.
  - `404 NOT_FOUND`: cross-tenant meeting/recording ID or non-existent resource.
  - `409 RECORDING_INSUFFICIENT_STORAGE`: `< 30` min available (includes `{ availableMinutes, freeBytes, bytesPerMinute, minRequiredMinutes: 30 }` in `details`).
  - `409 RECORDING_ALREADY_ACTIVE`: meeting already has an active recording.
  - `409 RECORDING_NOT_ACTIVE`: attempting to stop a recording already in a terminal state (`ready`/`failed`/`stopped_no_space`).
  - `409 MEETING_ALREADY_ENDED` / `422 MEETING_NOT_STARTED`: meeting is not `live`.
  - `502 RECORDING_START_FAILED`: media server failed to start recording after DB row was created (DB row marked `failed`).
- **Queue & Worker (`QUEUE_NAMES.RECORDINGS`):**
  - Jobs:
    - `recording.save` (`jobId: recording-save-${recordingId}`)
    - `recording.failed` (`jobId: recording-failed-${recordingId}`)
    - `recording.auto_stop` (`jobId: recording-auto-stop-${recordingId}`, delayed `maxDurationMinutes * 60 * 1000` ms)
  - Note: BullMQ custom `jobId`s use hyphens (never `:`).
  - Exponential backoff (`attempts: 5`, initial delay `1000 ms`, existing `defaultQueueOptions`).
  - Post-commit notifications and storage alert evaluations are best-effort (errors logged with `recordingId`, `meetingId`, `tenantId`, never throwing to re-run already-committed storage writes).
- **Sweeper Recovery (`meetings.sweeper.ts`):**
  - Periodic 60-second sweep checks for `status = 'recording'` rows whose elapsed time `>= 14400s` (or tenant's `recording.max_minutes`), transitioning them to `processing` and calling `mediaServer.stopRecording` so 4-hour enforcement survives Redis flushes/restarts.

---

## 12. Automated Testing Strategy

All offline tests use `FakeMediaServer` and `LocalObjectStorage` (fake object storage) with zero real DB/Redis commands executed during Stage 2:

1. **`src/modules/meetings/recordings/recording.service.test.ts`** (replace `test.todo` with comprehensive suite):
   - Pre-start estimate: returns exact `availableMinutes`, `canStart: true` at `>= 30` min, `canStart: false` at `20` min.
   - Start authorization: host succeeds; co-host succeeds; same-tenant member who is neither host nor co-host → `403`; cross-tenant meeting → `404`; `member` with `meetings_enabled = false` → `403 MEETINGS_NOT_ENABLED_FOR_USER`; `owner`/`admin` without `meetings_enabled` succeeds.
   - Start preconditions: meeting not live → refused; `< 30` free minutes (e.g., 20 min) → refused with `409 RECORDING_INSUFFICIENT_STORAGE` including estimate details; concurrent second start → `409 RECORDING_ALREADY_ACTIVE`; media server `startRecording` failure → status updated to `failed` and error returned.
   - Room notifications: `mediaServer.sendMessage` emits `recording_started` on start and `recording_stopped` on stop.
   - Stop flows: host/co-host manual stop → `processing` + `ended_at` + `mediaServer.stopRecording`; `room_finished` / `endMeeting` stops active recording; `recording.auto_stop` (4h / 240 min ceiling) stops still-running recording.
   - Full lifecycle (start → stop → webhook callback → `recording.save` job): writes MP4 to fake `ObjectStorage` under `t_<tenantId>/...`, creates `drive_files` (`kind = 'recording'`, `video/mp4`, name with meeting title + date) in host's `Recordings` folder, increments `storage_pools.used_bytes` by exact size **once**, evaluates 80/95/100% alerts, sends **one** ready email + **one** dashboard notice to host.
   - Duplicate webhook / repeated job idempotency: running callback + save job twice keeps `drive_files` count at 1, `used_bytes` incremented strictly once, and sends one email/notice.
   - Full pool acceptance (`UC-03`): when `used_bytes == total_bytes`, save job still persists the Drive file, increments `used_bytes` over pool capacity, sets `status = 'ready'`, and runs alert evaluation.
   - `recording_failed` job: transitions `processing` → `failed`; does not overwrite an already-`ready` recording.
   - Retention policy (`FR-REC-10`): `retain_until = ended_at + 90 days` when tenant has `recordingRetentionDays = 90`, and `null` when tenant has `null`.
   - List & search (`FR-REC-07`): filters by meeting title, date range, and attendee name (`FULLTEXT` query parameters verified), cursor pagination `{ items, nextCursor }`.
   - Detail & tenant isolation: `GET /api/v1/recordings/:id` includes attendees; another tenant's recording → `404`.
2. **`src/modules/meetings/recordings/recording.routes.test.ts`** (Express + `supertest` route guard & HTTP contract tests):
   - Guard order verification: `401` unauthenticated, `403` restricted/suspended (`§25`), `403` trial (`recording.enabled = false`), `403` Personal Free (`FR-PER-26`), `201` Mini/Lite/Basic with `meetings_host` enabled, `422` invalid params/query (`.strict()`).
   - `POST /webhooks/media-server`: invalid HMAC → `401`; valid `recording_finished` & `recording_failed` → `204` and enqueues onto `queues.recordings` with `recording-save-<id>` / `recording-failed-<id>`.
3. **`src/integrations/media-server/media-server.test.ts`**:
   - Unit tests for `FakeMediaServer` `startRecording`, `stopRecording`, `getRecordingArtifact`, failure simulation, `reset()`, and `verifyWebhook` for `recording_finished` / `recording_failed`.
4. **`src/modules/storage/drive/recordings.service.test.ts`**:
   - Preserve existing fail-closed `createFileInUserFolder` tests and add tests for `createRecordingFileInTx` succeeding over a full pool.
5. **`prisma/seed/seed.test.ts` & `prisma/seed/platform.seed.test.ts`**:
   - Assert `meetings_host` grants `recording.enabled = "true"`, paid plans seed `recording.max_minutes = "240"`, `personal_free` seeds `recording.enabled = "false"`, `recording.ready` (`email` + `in_app`, `ar` + `en`) templates exist, and all upserts keep `update: {}`.
6. **Offline Quality Gates (Stage 2):**
   - `npx prisma validate`
   - `npm run check:circular` (must report `0` cycles)
   - `npm run typecheck`
   - `npm run lint`
   - Targeted Jest suites + `npm run build`
   - Explicitly report DB-dependent checks (`prisma migrate deploy`, `prisma generate`, `npm run db:seed`, live MySQL `FULLTEXT`/CHECK integration tests) as **not executed / blocked in Stage 2** and candidate for a separately approved Pre-PR Verification Gate.

---

## 13. Documentation Deliverables (Stage 2 Only)

- `AGENT/features/meetings-recordings/IMPLEMENTATION_REPORT.md` (with all mandatory sections + 4 history sections)
- `AGENT/features/meetings-recordings/HANDOFF.md` (12-section template, updated at every stage boundary)
- `AGENT/PR/meetings-recordings.md` (10-section standardized PR template)
- `prisma/README.md` (new `recordings` constraints/VIRTUAL column + `meeting_participants` FULLTEXT index)
- `AGENT/project-context/` updates (`API_ARCHITECTURE.md`, `DATABASE_ARCHITECTURE.md`, `BACKGROUND_JOBS_AND_EVENTS.md`, `NOTIFICATIONS.md`, `MODULE_DEPENDENCIES.md`, `EXTERNAL_INTEGRATIONS.md`, `KNOWN_LIMITATIONS_AND_RISKS.md`)
- `docs/postman/Mail-Real all team.postman.json` — add requests for Estimate, Start, Stop, List/Search, Detail, and extended Media Server webhook (`recording_finished`/`recording_failed`), and validate as clean JSON.

---

## 14. Implementation Order and Dependencies

1. **Schema, Migration, Seeds & Core Types:**
   - Update `prisma/schema/{meetings,identity,storage}.prisma`, author migration SQL, update `prisma/README.md`.
   - Update `src/core/db/tenant-scope.ts`, `src/core/errors/{error-codes,messages.en,messages.ar}.ts`, `src/core/events/events.ts`.
   - Update `prisma/seed/catalog.seed.ts`, `prisma/seed/platform.seed.ts`, `src/modules/platform/settings/setting.schemas.ts`, and `src/modules/billing/entitlements/entitlement.service.ts` (per D3).
2. **Integrations & Cross-Module Helpers:**
   - Extend `src/integrations/media-server/{media-server.interface,fake.media-server}.ts`.
   - Extend `src/modules/storage/{pools/drive-pool,drive/recordings.service,index}.ts` with over-quota-safe `createRecordingFileInTx` + `ensureDrivePool` + `evaluateAlerts`.
   - Add `getTenantRecordingRetentionDays` in `src/modules/identity/identity.public.ts`.
3. **Recordings Submodule (`src/modules/meetings/recordings/`):**
   - Implement `recording.schemas.ts` → `recording.repository.ts` → `recording.service.ts` → `recording.controller.ts` → `recording.routes.ts`.
   - Mount in `src/modules/meetings/meetings.router.ts` and export in `src/modules/meetings/index.ts`.
4. **Lifecycle Hooks, Webhook, Jobs & Worker Wiring:**
   - Update `src/modules/meetings/meetings.events.ts`, `media-server.webhook.ts`, `participants/participant.service.ts`, `meetings.jobs.ts`, `meetings.sweeper.ts`.
   - Wire `QUEUE_NAMES.RECORDINGS` in `src/apps/worker.ts`.
5. **Tests & Offline Verification:**
   - Update `tests/setup/{jest-env,test-db}.ts` and write all Jest suites.
   - Run `npx prisma validate`, `npm run check:circular`, `npm run typecheck`, `npm run lint`, Jest suites, and `npm run build`.
6. **Documentation & Postman:**
   - Update `docs/postman/Mail-Real all team.postman.json` (JSON-validated), `AGENT/project-context/*`, `AGENT/PR/meetings-recordings.md`, `AGENT/features/meetings-recordings/IMPLEMENTATION_REPORT.md`, and `HANDOFF.md`.
   - Stop before any Git commit, push, or database execution.

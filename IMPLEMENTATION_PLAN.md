# Implementation Plan — Meetings Cloud Recordings

**Feature Folder:** `AGENT/features/meetings-recordings/`  
**Stage:** Stage 1 — Plan Finalized with Confirmed Decisions D1–D7 (Awaiting Explicit Stage 1 Approval to Begin Stage 2)  
**Requested Feature Branch:** `feat/meetings-cloud-recordings` *(intended base: freshly verified `origin/main`; NOT yet created or switched)*  
**Target Modules:** `src/modules/meetings/recordings/`, `src/integrations/media-server/`, `src/modules/meetings/meetings.jobs.ts`, `src/modules/meetings/media-server.webhook.ts`, `src/modules/meetings/meetings.sweeper.ts`, `src/modules/storage/`, `src/modules/billing/entitlements/`, `src/modules/identity/`, `src/modules/platform/settings/`, `src/apps/worker.ts`, `prisma/schema/meetings.prisma`, `prisma/seed/catalog.seed.ts`, `prisma/seed/platform.seed.ts`

---

## 1. Scope, Requirements, and Acceptance Criteria

### 1.1 Business & Functional Scope
Implement end-to-end server-side (cloud) meeting recording across the Meetings, Media Server, Storage/Drive, Billing/Catalog, Identity, and Platform Notification modules:

1. **Inclusion & Entitlements (`FR-REC-01`, `BR-23`, `FR-PER-26`, `BRD §27`, Confirmed D3-A):**
   - Cloud recording is included with meetings on every plan that has meetings — no separate recording add-on.
   - Trial: `recording.enabled = false`, `recording.max_minutes = 0`.
   - Personal Free: `recording.enabled = false`, `recording.max_minutes = 0` (`FR-PER-26`).
   - Personal Plus & Personal Pro: `recording.enabled = true`, `recording.max_minutes = 240`.
   - Workspace Business & Pro: `recording.enabled = true`, `recording.max_minutes = 240`.
   - Workspace Mini, Lite, and Basic: `recording.enabled = meetings.enabled` (`BRD §27`), `recording.max_minutes = 240`.
   - Update `prisma/seed/catalog.seed.ts` (`meetings_host` add-on grants `"recording.enabled": "true"`, and paid plans seed `"recording.max_minutes": "240"`) **and** update `src/modules/billing/entitlements/entitlement.service.ts` so `mini`, `lite`, and `basic` resolve `recording.enabled = "true"` whenever effective `meetings.enabled` resolves to `"true"` (including unexpired admin overrides, unless explicitly overridden to `"false"`). Do not broaden this derivation to Trial, Personal Free, Send, or unrelated plans.
2. **Pre-Start Storage Estimate (`FR-REC-04`, `UC-03` Step 1 & Alt 1, Confirmed D1-A, D2-A, D4-A):**
   - Expose `GET /api/v1/meetings/:id/recordings/estimate` returning `availableMinutes = floor(freeBytes / bytesPerMinute)` computed strictly from `storage.get(tenantId, "drive").freeBytes` (excluding `drive_user_limits` per Decision 1B / D2-A), along with `freeBytes`, `bytesPerMinute`, `minRequiredMinutes: 30`, `canStart`, and `maxDurationMinutes`.
   - Read `bytesPerMinute` from configurable platform setting `recordings.bytes_per_minute` (default `10,485,760` bytes = 10 MiB/min), falling back safely to the `10,485,760` constant if the setting is missing, zero, negative, non-integer, or malformed (never dividing by zero or producing invalid calculations). Note that the estimate is an approximation, not a consumption guarantee.
   - Refuse starting a recording when fewer than 30 minutes of storage are available, returning the estimate in the error details so the room UI can disable the button and present a "buy storage" CTA.
3. **Start & Stop Recording (`FR-REC-02`, `FR-REC-03`, `FR-REC-08`, `FR-MQ-13`, `D-08`, `UC-03` Steps 1–3, Confirmed D4-A):**
   - Only the meeting's host or a registered co-host (`meeting_co_hosts`) may start or stop recording (a same-tenant member — including an `owner` or `admin` — who is neither host nor co-host receives `403 FORBIDDEN`; cross-tenant receives `404 NOT_FOUND`).
   - Route guard order (`Architecture §10`): `requireAuth` → `requireStatus("full")` (`§25`: meetings stop in restricted/suspended) → `requireRole("meetings.record")` (`§26`) → `requireEntitlement("recording.enabled")` (`§27`) → `validate(...)`, plus `users.meetings_enabled = true` check in the service for `billing`, `developer`, and `member` (`§26 *`).
   - Meeting must be `live` and must not already have an active (`status = 'recording'`) recording.
   - Insert the `recordings` row (`status = 'recording'`, `started_by`, `started_at`) inside a transaction; post-commit call `mediaServer.startRecording(...)`. If the media server fails, mark the row `failed`.
   - Broadcast recording start/stop notifications to everyone in the room via `mediaServer.sendMessage(...)` (`FR-REC-03`).
   - Explicit Stop endpoint: `POST /api/v1/meetings/:id/recordings/:recordingId/stop` — verifies the meeting exists in the actor's tenant, the actor is host or co-host, and `:recordingId` belongs to `:id` (`404` otherwise). Preserves safe idempotent repeated-stop behavior (`processing` → `200 OK`) and concurrency guards.
   - Also stop active recordings automatically when the meeting ends (`room_finished` webhook, `endMeeting`, `meeting.auto_end`, or sweeper termination) or at `recording.max_minutes` (`240` min / `14400` s, `FR-REC-08`, `D-08`): transition `recording → processing`, set `ended_at = now`, and call `mediaServer.stopRecording(...)`.
4. **Media Server Adapter & Webhook Ingestion (`Architecture §13, §14, §20`, `Schema_Guides/Schema_meetings`, Confirmed D7-A):**
   - Extend `MediaServerAdapter` and stateful in-memory `FakeMediaServer` with `startRecording`, `stopRecording`, and artifact retrieval (`getRecordingArtifact` for fake/test handoff). No real SFU adapter is built yet (`Architecture §20`).
   - Extend `POST /webhooks/media-server` (already HMAC-verified via `verifyWebhook`) to accept `recording_finished` (including `stoppedReason: "no_space"` / `recording_stopped_no_space` for `stopped_no_space`) and `recording_failed`, respond fast (`204`), and enqueue onto `QUEUE_NAMES.RECORDINGS` with deterministic `jobId` derived from `recordingId` so duplicate callbacks are deduplicated.
   - Wire `QUEUE_NAMES.RECORDINGS` processing in `src/apps/worker.ts`.
5. **Save Job, Drive Integration, Storage Accounting, Retention & Notifications (`FR-REC-06`, `FR-REC-09`, `FR-REC-10`, `FR-REC-12`, `BR-11`, `UC-03` Steps 4–5, `§14.3`, `§28`, Email 12.16, Confirmed D5-A, D7-A):**
   - Idempotent save job: immediately stop if the recording is already finalized (`status IN ('ready', 'stopped_no_space')` or `file_id IS NOT NULL`, re-checked inside a row-locked DB transaction).
   - Store the recording in `ObjectStorage` under tenant-prefixed key `t_<tenantId>/recordings/<recordingId>.mp4` (`video/mp4`).
   - Through `storage/index.ts`, create the `drive_files` row (`kind = 'recording'`, `owner_user_id = meeting.hostUserId`, `mime_type = 'video/mp4'`, name including meeting title and date) + `drive_file_versions` v1 inside the host's `Recordings` system folder (`drive_folders.system_kind = 'recordings'`, lazily created if missing), and atomically add `size_bytes` to the `drive` pool **even if `used_bytes` exceeds `base_bytes + extra_bytes`** (UC-03: nothing recorded may be lost), strictly once (`BR-11`), followed by post-commit 80/95/100% alert evaluation (`poolService.evaluateAlerts`).
   - Update `recordings` (`file_id`, `size_bytes`, `duration_seconds`, `status = 'ready'` or `'stopped_no_space'` when stopped for space, `retain_until = ended_at + tenants.recording_retention_days` when set, else `NULL`) and emit `meetings.recording_ready` inside the same DB transaction (`recordingUrl = ${FRONTEND_URL}/recordings/${recordingId}`, plus additive optional `recordingId`, `fileId`, `sizeBytes`).
   - After commit, dispatch host `email` and `in_app` notifications directly via `notify()` with deterministic `dedupeKey = recording-ready:${recordingId}` (`FR-REC-09`, `§14.3`, Email 12.16). Notification failures are logged and never roll back an already-committed recording, create another Drive file, or increment storage usage again.
   - On `recording_failed`, conditionally transition `recording`/`processing` → `failed` (never overwriting `ready` or `stopped_no_space`).
6. **List, Search & Detail (`FR-REC-07`, `UC-03` Acceptance, `Architecture §15`, Confirmed D6-B):**
   - `GET /api/v1/recordings`: cursor-paginated list of recordings within the authenticated actor's tenant, filterable by meeting `title`, date range (`from` / `to`), `attendee` (joined against `meeting_participants.display_name` with a `FULLTEXT` ngram index), and optional `status`.
     - **Host / standard member roles (`member`, `billing`, `developer`):** returns only recordings of meetings hosted by the actor (`m.tenant_id = :tenantId AND m.host_user_id = :actorUserId`).
     - **Tenant `owner` and `admin`:** returns recordings belonging to all hosts within their own tenant (`m.tenant_id = :tenantId`; never platform-wide).
   - `GET /api/v1/recordings/:id`: single recording detail including the meeting's attendee list (`meeting_participants`). Accessible to the meeting's host OR the tenant's `owner`/`admin` within the same tenant; ordinary members attempting to view another host's recording and any cross-tenant recording ID return `404 NOT_FOUND`.
   - Read endpoints enforce `requireAuth` → `requireStatus("read-only")` (permitting `trial`, `active`, `past_due`, and `restricted`; denying `suspended`, `cancelled`, `deleted`, and `blocked`) and do **not** require `recording.enabled`.

### 1.2 Out of Scope / Explicitly Deferred
- **Live runtime low-space monitoring & guaranteed 10-minute warning (`FR-REC-05`, Confirmed D7-A):** Deferred to the real SFU integration task (`Architecture §20`) because no real SFU bitrate/byte stream exists yet. No speculative delayed 10-minute timer job will be added.
- Recording sharing, viewer access grants, view logs, and access requests (`recording_shares`, `recording_views`, `recording_access_requests`, `src/modules/meetings/recording-shares/`, `FR-REC-13..20`, `FR-VWR-*`).
- Automatic retention deletion sweeper for expired `retain_until` recordings (recording sets `retain_until` per `FR-REC-10`; purge job is a separate retention/maintenance task).
- Real SFU provider implementation (`Architecture §20`).
- Arabic transcription/summarization (`FR-REC-11`, v1.1).

### 1.3 Acceptance Criteria
1. A host starts and stops a recording (`POST /api/v1/meetings/:id/recordings`, `POST /api/v1/meetings/:id/recordings/:recordingId/stop`) and later finds it in Drive › Recordings with the meeting name and date (`video/mp4`, `kind = 'recording'`).
2. The `drive` storage pool's `used_bytes` grows by exactly the recording size, once, even if the `recording_finished` webhook callback repeats.
3. Saving succeeds even when the `drive` pool is already full (including partial recordings arriving with `stopped_no_space`), preserves terminal status (`ready` / `stopped_no_space`) against late/duplicate callbacks, and runs the 80/95/100% storage alert check.
4. The host receives one "recording ready" email and one dashboard (`in_app`) notice after processing (deduplicated via `recording-ready:${recordingId}`; notification failure never rolls back or double-charges storage), and `meetings.recording_ready` is emitted in the save transaction.
5. Starting with less than 30 minutes of estimated space (based strictly on Drive pool free space and `recordings.bytes_per_minute`, ignoring `drive_user_limits`) is refused with the estimate; Trial and Personal Free are refused; a same-tenant member who is neither host nor co-host receives `403`; Mini, Lite, and Basic with meetings (via `meetings_host` add-on or admin override) can record.
6. `retain_until` is computed from `tenants.recording_retention_days` (e.g., 90 days) when set and `NULL` when empty.
7. Recordings are searchable by meeting title, date range, and attendee name (`FULLTEXT` on `meeting_participants.display_name`); a host sees their own recordings, tenant `owner`/`admin` can list and view all hosts' recordings within their own tenant, an ordinary member cannot view another host's recording (`404`), `restricted` accounts retain read access where role permits while `suspended`/`cancelled` are denied, existing recordings remain readable when `recording.enabled = false`, and cross-tenant recording IDs always return `404`.

---

## 2. Review Findings and Relevant BRD / Schema Lesson References

### 2.1 Repository & Git Continuity Verification
- **Active Git branch:** `feat/platform-content` at `e056b67` (clean working tree; 2 commits ahead of `origin/main` `4352424`). Pre-existing stashes `stash@{0}`..`stash@{10}` are unrelated and untouched.
- **Requested branch (not yet created):** `feat/meetings-cloud-recordings` from freshly fetched `origin/main`. No branch has been created or switched during Stage 1.
- **Empty placeholder files verified:** `src/modules/meetings/recordings/{recording.controller.ts,recording.repository.ts,recording.routes.ts,recording.schemas.ts,recording.service.ts}` are 0 bytes; `recording.service.test.ts` contains a single `test.todo`.
- **Existing queue declaration:** `QUEUE_NAMES.RECORDINGS = "recordings"` and `queues.recordings` already exist in `src/core/queue/queues.ts`, and `src/apps/worker.ts` spawns a BullMQ `Worker` for every entry in `QUEUE_NAMES`, but `processJob()` has no `QUEUE_NAMES.RECORDINGS` branch yet (jobs would silently return `{ status: "completed" }` without doing work).
- **Existing unused domain event:** `src/core/events/events.ts` lines 320–325 already declare `"meetings.recording_ready": { tenantId: string; meetingId: string; recordingUrl: string; durationSeconds: number }`.

### 2.2 Critical Codebase & Reference Findings
1. **`storage/drive/recordings.service.ts` fails closed on full pool (`UC-03` conflict):**
   - `src/modules/storage/drive/recordings.service.ts` already implements `findOrCreateRecordingsFolder` and `createFileInUserFolder` (exported from `src/modules/storage/index.ts`), **but** `createFileInUserFolder` calls `tryConsumeDrivePool()` which throws `409 DRIVE_POOL_FULL` when `used_bytes + sizeBytes > base_bytes + extra_bytes` (tested in `recordings.service.test.ts`).
   - Additionally, `createFileInUserFolder` opens its own transaction; calling it outside the recording-finalization transaction would create a crash window where `used_bytes` is incremented before `recordings.status` becomes finalized, risking double-counting on BullMQ retry.
   - `storage_pools` has `CHECK (used_bytes >= 0)` and intentionally has **no** upper-bound CHECK against `base_bytes + extra_bytes` (`prisma/migrations/20261114120000_storage_pools/migration.sql`), so unconditional over-pool accounting is safe at the DB level.
2. **`catalog.seed.ts` & `entitlement.service.ts` block Mini/Lite/Basic from recording (`BRD §27` / `BR-23` conflict):**
   - `prisma/seed/catalog.seed.ts` seeds `"meetings.enabled": "false"` and `"recording.enabled": "false"` on `mini`, `lite`, and `basic`, while the `meetings_host` add-on only grants `{ "meetings.enabled": "true" }` (missing `"recording.enabled": "true"`).
   - `recording.max_minutes` (`240` in `BRD §27`) is currently unseeded on all Workspace and Personal plans in `catalog.seed.ts` (only `trial.entitlements` in `platform.seed.ts` seeds `"recording.max_minutes": "0"`).
   - `seedCatalog()` uses `upsert(..., update: {})`, enforced by `prisma/seed/seed.test.ts`.
3. **Desktop HTML bitrate reference vs. confirmed D1 default (`10,485,760` bytes/min):**
   - In `AGENT/foundation/MailReal-Desktop-Complete.html`, Screen `5.4` (`التسجيل والمشاهدات`) and Email `12.16` (`بريد التسجيل جاهز`) display a `50:12` (`50.2`-minute) recording at `600 MB`. Screen `5.3` shows `180–315 MB/ساعة` (live participant network traffic, not composite MP4 recording size).
   - `600 MB` over `50.2` minutes equals **`~11.95 MB/min`** (`~11.40 MiB/min` if decimal MB, or `~11.95 MiB/min` if binary MiB), whereas the confirmed default `recordings.bytes_per_minute = 10,485,760` bytes (`10 MiB/min` ≈ `10.49 MB/min`) is **~12–16% less conservative** than the Desktop mock sample.
   - **Action per D1:** Keep the confirmed default `10,485,760` unchanged (do not silently alter it), explicitly document that the estimate is an approximation rather than a consumption guarantee, rely on `UC-03` over-quota-safe saving so no recording is ever lost if actual size exceeds the estimate, and note that operators should calibrate `recordings.bytes_per_minute` once the real SFU encoder profile is benchmarked.
4. **D6 Owner/Admin tenant-wide read access consistency & `BR-24` boundary check:**
   - Existing Meetings routes (`src/modules/meetings/meetings/meeting.service.ts` lines 449–450, 478–479: `const canSeeAll = role === "owner" || role === "admin"`; `src/modules/meetings/participants/participant.service.ts` lines 1517–1521: host, co-host, `owner`, or `admin`) already grant tenant `owner` and `admin` tenant-wide read visibility over meetings and attendance logs within their tenant.
   - **No conflict with BRD v1.8 on metadata listing/detail:** `GET /api/v1/recordings` and `GET /api/v1/recordings/:id` return recording metadata and attendee lists only (no public share link, no video stream/download URL, and no bypass of Drive personal-folder access controls in `src/modules/storage/drive/drive.service.ts`).
   - **Future boundary note (`BR-24`):** BRD `BR-24` states that watching a recording requires a logged-in Mail Real account authorized by the recording owner/host with no public links. This task does **not** expose playback or download endpoints; when the separate `recording-shares` task adds playback/download, `BR-24` should be reviewed specifically for whether Owner/Admin may play/download another host's recording without a share grant.
5. **Notification infrastructure delivery semantics (`src/modules/platform/notifications/notification.service.ts` & `notification.jobs.ts`):**
   - `in_app`: `notify()` inserts a `notifications` row directly with `status = 'sent'`, deduplicated on `notifications_dedupe_key_uq` (`SHA-256("in_app:" + rawKey)`).
   - `email`: `notify()` inserts a `notifications` row (`status = 'queued'`, deduplicated on `SHA-256("email:" + rawKey)`, recovering a prior `failed` row on retry) and enqueues onto `QUEUE_NAMES.NOTIFICATIONS` (`attempts: 5`, exponential backoff `1000ms`; stale `sending` rows swept by `notifications-sending-sweep`).
   - Because `notify()` runs **post-commit** inside a `try/catch` (so notification failures never roll back or re-charge a committed recording), delivery is **best-effort / at-least-once**, not guaranteed delivery (a worker crash between DB commit and `notify()`, exhausted retries, or a post-SMTP-accept crash can drop or duplicate an email). Additionally, `EMAIL_PROVIDER` defaults to the log sender until production SMTP/Send integration is enabled.
6. **Missing notification template for Email 12.16:**
   - `prisma/seed/platform.seed.ts` has `meeting.invite`, `meeting.credit_80`, `meeting.credit_100`, and `storage.usage_alert`, but **no** template for recording ready (`§14.3`, Email 12.16).
7. **Drive user limits already exclude recordings:**
   - `src/modules/storage/pools/drive-user-limit.ts` explicitly documents owner decision 1B: *"Only `kind = file` uploads are checked; callers skip recordings."*
8. **Permission asterisk check (`§26 *`):**
   - `src/core/auth/permissions.ts` already defines `"meetings.record"` in `PERMISSIONS_MATRIX` (all 5 customer roles) and in `MEETINGS_ENABLED_ACTIONS`, with `billing`, `developer`, and `member` also requiring `users.meetings_enabled = true`.
9. **Raw SQL pattern for Stage 2 offline typecheck without `prisma generate`:**
   - Following `src/modules/platform/alerts/team-alert.repository.ts`, `src/modules/platform/content/content.repository.ts`, and `src/modules/storage/drive/drive.repository.ts` (see `prisma/README.md` §30 & §32), accessing the newly added `recordings` table via parameterized `Prisma.sql` (`$queryRaw` / `$executeRaw`) in `recording.repository.ts` allows `npm run typecheck`, `npm run lint`, `npm run build`, and Jest tests to pass cleanly in Stage 2 before `prisma generate` runs in a Pre-PR Verification Gate — and is required anyway for MySQL `FULLTEXT` `MATCH ... AGAINST` search.

### 2.3 Reference Map
- **BRD v1.8:** §10.1 (`FR-REC-01`..`FR-REC-10`; `FR-REC-05` deferred per D7-A), §10.2 (`FR-REC-12`), `BR-11`, `BR-23`, `BR-24` (boundary note), `FR-MQ-13`, `D-08`, `D-10`, `D-16`, `FR-PER-26`, `UC-03` (steps 1–5, alternatives, acceptance), §14.3 (recording ready → host, email + dashboard), §25 (account status access levels), §26 (`meetings.record` + `*` for billing/developer/member), §27 (`recording.enabled`, `recording.max_minutes = 240`), §28 (retention default: no limit).
- **Schema Lessons:** Lesson 12 (`meetings.recordings`, `meeting_participants`, `meeting_co_hosts`) and Lesson 11 (`storage.drive_files kind = recording`, `drive_folders system_kind = recordings`, `storage_pools`).
- **Backend Architecture:** §5 (module boundaries), §10 (guard order), §11 (tenant isolation), §12 (Prisma + hand-written SQL CHECKs listed in `prisma/README.md`), §13 (`recordings` queue), §14 (`MediaServer`, `ObjectStorage`), §15 (cursor pagination, unified `{ code, message, details }` bilingual errors), §20 (SFU not chosen yet).
- **Desktop HTML (`MailReal-Desktop-Complete.html`):** Screen `4.3` (Drive › Recordings list & retention banner), Screen `5.3` (live room recording indicator & stop button), Screen `5.4` (recording detail: `50:12`, `600 MB`, attendees, delete date), Email `12.16` (recording ready email: title, `50:12`, `600 MB`, Drive link).

---

## 3. Confirmed Requirements, Confirmed Decisions (D1–D7), and Unresolved Questions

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

### 3.2 Confirmed Decisions (D1–D7)

| ID | Confirmed Selection | Exact Specification |
|---|---|---|
| **D1** | **Option A — Configurable `recordings.bytes_per_minute`** | Seed `platform_settings` key `recordings.bytes_per_minute` with default `10,485,760` (10 MiB/min), validated as positive integer in `setting.schemas.ts`. Fallback to constant `10_485_760` if missing, zero, negative, non-integer, or malformed so division/calculation can never fail. Estimate is explicitly an approximation; calibrate once real SFU bitrate is measured (see §2.2 item 3 for Desktop 600 MB / 50:12 conservatism note). |
| **D2** | **Option A — Exclude `drive_user_limits`** | Compute pre-start estimate strictly from `storage.get(tenantId, "drive").freeBytes`, consistent with `drive-user-limit.ts` Decision 1B. Do not enforce or intersect personal user limits in estimation or start authorization. |
| **D3** | **Option A — Full Mini/Lite/Basic entitlement seed + resolver** | 1) Add `"recording.enabled": "true"` to `meetings_host` add-on in `catalog.seed.ts`. 2) Seed `"recording.max_minutes": "240"` on paid Workspace plans (`mini`, `lite`, `basic`, `business`, `pro`) and paid Personal plans (`personal_plus`, `personal_pro`), and `"0"` on `personal_free`. 3) In `entitlement.service.ts`, for `mini`, `lite`, and `basic` only, derive `recording.enabled = "true"` whenever effective `meetings.enabled` resolves to `"true"` (including unexpired admin overrides), unless an unexpired override explicitly sets `recording.enabled = "false"`. Preserve Trial (`false`) and Personal Free (`false`); do not broaden to unrelated plans/account types. |
| **D4** | **Option A — Explicit Estimate & Stop paths** | `GET /api/v1/meetings/:id/recordings/estimate` and `POST /api/v1/meetings/:id/recordings/:recordingId/stop`. Stop validates `:recordingId` belongs to `:id` (`404` otherwise), enforces host/co-host check, preserves idempotent repeated stop (`processing` → `200 OK`), and retains concurrency guards. |
| **D5** | **Option A — `meetings.recording_ready` in TX + post-commit `notify()`** | Emit `meetings.recording_ready` inside the save TX preserving existing fields (`tenantId`, `meetingId`, `recordingUrl: ${FRONTEND_URL}/recordings/${recordingId}`, `durationSeconds`) with additive optional `recordingId?`, `fileId?`, `sizeBytes?`. Dispatch host `email` and `in_app` notifications directly post-commit via `notify()` with `dedupeKey: recording-ready:${recordingId}`. No separate outbox listener for notifications. Failures are caught/logged and never roll back the recording or double-charge storage; delivery is documented as best-effort / at-least-once. |
| **D6** | **Option B — Host own + Tenant Owner/Admin tenant-wide read access** | On `GET /api/v1/recordings` and `GET /api/v1/recordings/:id`: **Host** sees own recordings within tenant; tenant **`owner`/`admin`** sees all hosts' recordings within their own tenant (never cross-tenant); **other members** cannot view another host's recordings (`404` on detail, excluded from list). Start/Stop remain strictly **host/co-host only** (`FR-REC-02`). Read endpoints use `requireStatus("read-only")` (`trial`, `active`, `past_due`, `restricted` allowed; `suspended`, `cancelled`, `deleted`, `blocked` denied) and do **not** require `recording.enabled`. Cross-tenant IDs always return `404 NOT_FOUND`. |
| **D7** | **Option A — `stopped_no_space` supported; `FR-REC-05` deferred** | Include `stopped_no_space` in DB enum and handle media server `recording_finished` (`stoppedReason: "no_space"`) / `recording_stopped_no_space` webhook by saving the partial recording via the same over-quota-safe Drive path and finalizing status as `stopped_no_space` (`file_id` populated). Protect both `ready` and `stopped_no_space` as immutable finalized terminal states against duplicate/late callbacks. Defer live runtime low-space monitoring and guaranteed 10-minute warning (`FR-REC-05`) to the real SFU integration; do not add a speculative delayed 10-minute warning timer. |

### 3.3 Unresolved Questions
- **None.** All seven open decisions (D1–D7) are confirmed, and the requested feature branch name (`feat/meetings-cloud-recordings` from freshly verified `origin/main`) is recorded.
- **Pending user action:** Explicit Stage 1 plan approval to authorize creating `feat/meetings-cloud-recordings` from `origin/main` and starting Stage 2 implementation.

---

## 4. Existing Functionality and Components to Reuse

- **Auth & Guard Middleware (`src/core/auth/`):** `requireAuth`, `requireStatus("full" | "read-only")`, `requireRole("meetings.record")`, `requireEntitlement("recording.enabled")`, `validate` (`src/core/http/validate.ts`), `buildPaginatedResult` / `parsePagination` (`src/core/http/pagination.ts`), `AppError` (`src/core/errors/app-error.ts`).
- **Existing Meetings Owner/Admin Read Convention:** `canSeeAll = actor.role === "owner" || actor.role === "admin"` (exact pattern already used in `src/modules/meetings/meetings/meeting.service.ts` lines 450 & 479).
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
- **Platform Public API (`src/modules/platform/index.ts`):** `notify(ctx, input)` for bilingual `email` + `in_app` host notification with `dedupeKey`, and `getSetting` for `recordings.bytes_per_minute` (D1-A).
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
- `prisma/seed/catalog.seed.ts` — Add `"recording.enabled": "true"` to `meetings_host` add-on and `"recording.max_minutes": "240"` to Mini/Lite/Basic/Business/Pro/Personal Plus/Personal Pro (`"0"` on `personal_free`), preserving `update: {}` (D3-A).
- `prisma/seed/platform.seed.ts` — Seed `recording.ready` (`email` + `in_app`, `ar` + `en`, Email 12.16 copy) in `SEED_NOTIFICATION_TEMPLATES` and `recordings.bytes_per_minute` (`10485760`) in `SEED_PLATFORM_SETTINGS` (D1-A).
- `src/modules/platform/settings/setting.schemas.ts` — Register `"recordings.bytes_per_minute": positiveInteger` (D1-A).

### 5.2 Core & Integrations
- `src/core/db/tenant-scope.ts` — Add `"Recording"` to `PLATFORM_GLOBAL_MODELS` (no `tenant_id`; always reached through a tenant-scoped `meetings` row).
- `src/core/errors/error-codes.ts`, `messages.en.ts`, `messages.ar.ts` — Add bilingual recording error codes: `RECORDING_INSUFFICIENT_STORAGE` (`409`), `RECORDING_ALREADY_ACTIVE` (`409`), `RECORDING_NOT_ACTIVE` (`409`), `RECORDING_START_FAILED` (`502`).
- `src/core/events/events.ts` — Preserve existing required fields on `meetings.recording_ready` and add optional `recordingId?: string; fileId?: string; sizeBytes?: number` (D5-A).
- `src/integrations/media-server/media-server.interface.ts` — Add `StartRecordingOptions`, `StartRecordingResult`, `RecordingSessionState`, extend `MediaServerWebhookEvent` with recording fields (`recordingId`/`recording_id`, `durationSeconds`/`duration_seconds`, `sizeBytes`/`size_bytes`, `reason`, `stoppedReason`/`stopped_reason`), and add `startRecording`, `stopRecording`, and `getRecordingArtifact` to `MediaServerAdapter`.
- `src/integrations/media-server/fake.media-server.ts` — Implement in-memory recording sessions (`startRecording`, `stopRecording`, `getRecordingArtifact`, test helpers `setRecordingArtifact` / `getRecordingState` / `getMessages`), clear state in `reset()`, and parse `recording_finished`, `recording_stopped_no_space`, and `recording_failed` payloads in `verifyWebhook()`.

### 5.3 Storage, Identity & Billing Supporting Extensions
- `src/modules/storage/pools/drive-pool.ts` — Add `consumeDrivePoolUnconditional(tx, tenantId, deltaBytes)` (`UPDATE storage_pools SET used_bytes = used_bytes + :deltaBytes WHERE tenant_id = :tenantId AND kind = 'drive'`) and `lockDrivePoolForUpdate(tx, tenantId)`.
- `src/modules/storage/drive/recordings.service.ts` — Add `createRecordingFileInTx(tx, input)` (creates `drive_files` `kind = 'recording'` + `drive_file_versions` v1 + links `current_version_id` + calls `consumeDrivePoolUnconditional`) and re-export `ensureDrivePool`, `evaluateDriveAlerts`, and `createRecordingFileInTx` from `src/modules/storage/index.ts`.
- `src/modules/identity/identity.public.ts` — Export `getTenantRecordingRetentionDays(tenantId, client?)` (automatically re-exported via `src/modules/identity/index.ts`).
- `src/modules/billing/entitlements/entitlement.service.ts` — For paid Workspace plans `mini`, `lite`, and `basic` only, derive `recording.enabled = "true"` whenever effective `meetings.enabled` resolves to `"true"` (via add-on or admin override), unless an unexpired override explicitly sets `recording.enabled = "false"` (D3-A). Preserve Trial and Personal Free restrictions unchanged.

### 5.4 Meetings Module (`src/modules/meetings/`)
- `src/modules/meetings/recordings/recording.schemas.ts` — Zod schemas (`.strict()` where applicable): `recordingStopParamSchema`, `recordingIdParamSchema`, `listRecordingsQuerySchema`, `recordingWebhookFinishedSchema`, `recordingWebhookFailedSchema`.
- `src/modules/meetings/recordings/recording.repository.ts` — Parameterized `Prisma.sql` data access for `recordings` (strictly tenant-scoped via `JOIN meetings m ON m.id = r.meeting_id WHERE m.tenant_id = :tenantId`): lock meeting `FOR UPDATE`, insert recording, conditional status transitions (`recording → processing`, `recording → failed`, `recording|processing → ready|stopped_no_space`, `recording|processing → failed`), find active recordings by meeting, find overdue active recordings for sweeper, lock recording `FOR UPDATE` with meeting context, cursor-paginated search (`restrictToHostUserId` when actor is not `owner`/`admin`, plus `title`, `from`/`to`, `status`, `MATCH(mp.display_name) AGAINST (... IN BOOLEAN MODE)`), detail + attendees lookup (with optional `restrictToHostUserId` for non-owner/non-admin).
- `src/modules/meetings/recordings/recording.service.ts` — Business logic for `estimateRecording` (safe validated `recordings.bytes_per_minute` reader + fallback `10_485_760`, Drive pool only per D1-A/D2-A), `startRecording`, `stopRecording` (explicit `:recordingId` belonging to `:id`, idempotent repeat stop per D4-A), `stopActiveRecordingsForMeetingInTx` + `notifyAndStopMediaServerRecordingsAfterCommit`, `handleRecordingFinishedJob` (handles both `ready` and `stopped_no_space` per D7-A, emits `meetings.recording_ready` in TX + post-commit `notify()` with `recording-ready:${recordingId}` per D5-A), `handleRecordingFailedJob`, `handleRecordingAutoStopJob`, `listRecordings` (D6-B host vs owner/admin scope), `getRecordingDetail` (D6-B host vs owner/admin scope).
- `src/modules/meetings/recordings/recording.controller.ts` — Express controllers (`estimateRecordingController`, `startRecordingController`, `stopRecordingController`, `listRecordingsController`, `getRecordingDetailController`).
- `src/modules/meetings/recordings/recording.routes.ts` — Exports `meetingRecordingRoutes` (mounted at `/meetings/:id/recordings`) and `recordingRoutes` (mounted at `/recordings`).
- `src/modules/meetings/meetings.router.ts` — Mount `meetingRecordingRoutes` under `/meetings/:id/recordings` and `recordingRoutes` under `/recordings` behind `requireAuth`.
- `src/modules/meetings/media-server.webhook.ts` — Handle `recording_finished`, `recording_stopped_no_space`, and `recording_failed` (enqueue onto `queues.recordings` with deterministic `jobId`), and stop active recordings on `room_finished`.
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

| Method | Full Mounted Path | Guards (Fixed Order) | Resource Authorization | Validation | Success |
|---|---|---|---|---|---|
| `GET` | `/api/v1/meetings/:id/recordings/estimate` | `requireAuth`, `requireStatus("full")`, `requireRole("meetings.record")`, `requireEntitlement("recording.enabled")` | Same tenant (`404` otherwise); host or `meeting_co_hosts` only (`403` otherwise); `users.meetings_enabled` for `billing`/`developer`/`member` | `params: meetingIdParamSchema` | `200 OK` `{ availableMinutes, freeBytes, bytesPerMinute, minRequiredMinutes: 30, canStart, maxDurationMinutes }` |
| `POST` | `/api/v1/meetings/:id/recordings` | `requireAuth`, `requireStatus("full")`, `requireRole("meetings.record")`, `requireEntitlement("recording.enabled")` | Same tenant (`404` otherwise); host or `meeting_co_hosts` only (`403` otherwise); `users.meetings_enabled` for `billing`/`developer`/`member` | `params: meetingIdParamSchema` | `201 Created` `{ id, meetingId, startedBy, status: "recording", startedAt, maxDurationMinutes, estimate }` |
| `POST` | `/api/v1/meetings/:id/recordings/:recordingId/stop` | `requireAuth`, `requireStatus("full")`, `requireRole("meetings.record")` | Same tenant (`404` otherwise); host or `meeting_co_hosts` only (`403` otherwise); recording must belong to `:id` (`404` otherwise) | `params: recordingStopParamSchema` | `200 OK` `{ id, meetingId, status: "processing", startedAt, endedAt }` |
| `GET` | `/api/v1/recordings` | `requireAuth`, `requireStatus("read-only")` *(no `recording.enabled` required)* | Tenant-scoped via `meetings.tenant_id`; `owner`/`admin` see all hosts in own tenant; other roles see only recordings where `meetings.host_user_id = actor.userId` | `query: listRecordingsQuerySchema` (`title?`, `from?`, `to?`, `attendee?`, `status?`, `limit?`, `cursor?`) | `200 OK` `{ items, nextCursor }` |
| `GET` | `/api/v1/recordings/:id` | `requireAuth`, `requireStatus("read-only")` *(no `recording.enabled` required)* | Tenant-scoped via `meetings.tenant_id`; accessible to host OR tenant `owner`/`admin`; ordinary member viewing another host's recording → `404`; cross-tenant → `404` | `params: recordingIdParamSchema` | `200 OK` recording detail + `attendees: [...]` |
| `POST` | `/webhooks/media-server` *(extended)* | HMAC `x-media-signature` via `mediaServer.verifyWebhook` | Media server signature + recording lookup via `meetings` | Zod validation for `recording_finished` / `recording_stopped_no_space` / `recording_failed` payloads | `204 No Content` |

**Validation notes:**
- UUID validation on `:id` and `:recordingId`.
- `listRecordingsQuerySchema` uses `.strict()`, bounds `limit` to `1..100` (default `20`), validates ISO timestamps for `from`/`to` and `from <= to`, trims `title` (`1..200`) and `attendee` (`1..60`), and sanitizes MySQL boolean-mode operators (`[+\-*@<>()~"]`) before `MATCH ... AGAINST` (returning `422 VALIDATION_FAILED` if no searchable characters remain).
- `recordings.bytes_per_minute` setting value is validated via `positiveInteger` in `setting.schemas.ts`, and `recording.service.ts` defensively verifies `Number.isSafeInteger(val) && val > 0` before using it, falling back to `DEFAULT_RECORDING_BYTES_PER_MINUTE = 10_485_760` on any missing/zero/negative/malformed value.
- `sizeBytes` converted via BigInt-safe number check in JSON responses (same `toSafeBytes` convention as `pool.service.ts`).

---

## 9. Authentication, Authorization, Security, and Tenant Isolation

### 9.1 Authorization Matrix (Confirmed D6-B + BRD §25, §26, §27, FR-REC-02)

| Actor / Scenario | `GET .../estimate` & `POST .../recordings` | `POST .../:recordingId/stop` | `GET /api/v1/recordings` | `GET /api/v1/recordings/:id` |
|---|---|---|---|---|
| **Meeting Host (same tenant)** | Allowed (if `full`, `recording.enabled`, and `meetings_enabled` when `billing`/`developer`/`member`) | Allowed (if `full`) | Returns own hosted recordings | `200 OK` (own recording) |
| **Meeting Co-Host (same tenant)** | Allowed (same guards as Host) | Allowed (if `full`) | Own hosted recordings only (does **not** include recordings hosted by others) | `404 NOT_FOUND` for another host's recording |
| **Tenant `owner` or `admin` (NOT host/co-host)** | **`403 FORBIDDEN`** (`FR-REC-02`: host/co-host only) | **`403 FORBIDDEN`** (`FR-REC-02`: host/co-host only) | **All hosts' recordings within own tenant** (D6-B) | **`200 OK`** for any host's recording within own tenant (D6-B) |
| **Ordinary member (`member`/`billing`/`developer`, NOT host/co-host)** | **`403 FORBIDDEN`** | **`403 FORBIDDEN`** | Own hosted recordings only (empty if none) | **`404 NOT_FOUND`** for another host's recording |
| **Any user from another tenant (incl. Owner/Admin of Tenant B)** | **`404 NOT_FOUND`** | **`404 NOT_FOUND`** | Only Tenant B's recordings (never Tenant A's) | **`404 NOT_FOUND`** |
| **Account status: `restricted`** | **`403 FORBIDDEN`** (`requireStatus("full")`) | **`403 FORBIDDEN`** (`requireStatus("full")`) | Allowed per role scope (`requireStatus("read-only")`) | Allowed per role scope (`requireStatus("read-only")`) |
| **Account status: `suspended` / `cancelled` / `deleted` / `blocked`** | **`403`** (`ACCOUNT_*`) | **`403`** (`ACCOUNT_*`) | **`403`** (`ACCOUNT_SUSPENDED` / `ACCOUNT_CANCELLED` / `ACCOUNT_DELETED` / `ACCOUNT_BLOCKED`) | **`403`** (`ACCOUNT_*`) |
| **`recording.enabled = false` (Trial, Personal Free, downgraded)** | **`403 FEATURE_NOT_IN_PLAN`** | Allowed if already active | Allowed per role & account status (read does not require `recording.enabled`) | Allowed per role & account status (read does not require `recording.enabled`) |

### 9.2 Tenant Isolation & Security Controls (`Architecture §11`)
- **Explicit tenant join on every query:** `recordings` has no `tenant_id` column (`"Recording"` added to `PLATFORM_GLOBAL_MODELS`). Every query in `recording.repository.ts` joins `meetings` and explicitly binds `m.tenant_id = :tenantId` from `ctx.actor.tenantId` (never trusting any client-supplied tenant or user ID).
- **Owner/Admin scope is strictly tenant-wide, never platform-wide:** Even when `canSeeAll = actor.role === "owner" || actor.role === "admin"`, `WHERE m.tenant_id = :tenantId` is always enforced; cross-tenant recording IDs return `404 NOT_FOUND`.
- **Background jobs derive tenant from DB:** Worker jobs initiated by `recordingId` load `recordings JOIN meetings` first and derive authoritative `tenantId` and `hostUserId` strictly from `meetings`.
- **RBAC reuse:** Reuses existing `UserRole` (`owner`, `admin`, `billing`, `developer`, `member`), `requireRole("meetings.record")`, `isMeetingsEnabled`, and `canSeeAll = role === "owner" || role === "admin"` without introducing any new role or permission system.
- **Webhook & Object Storage Security:**
  - `POST /webhooks/media-server` verifies constant-time HMAC-SHA256 (`x-media-signature`) over raw request bytes (`401 WEBHOOK_SIGNATURE_INVALID`).
  - Object keys strictly use server-generated `t_${tenantId}/recordings/${recordingId}.mp4` (never client- or webhook-supplied paths).
  - Sensitive data/secrets never logged or placed in job payloads; `audit_log` records `recording.started` and `recording.stopped`.

---

## 10. Concurrency Risks, Invariants, Locking (`L1` → `L8`), Constraints, and Retry Strategy

| Shared Resource / Invariant | Race Condition | Locking & Atomic Guard | DB Constraint | Retry / Idempotency Strategy |
|---|---|---|---|---|
| **At most 1 active recording per live meeting** | Two co-hosts click Start simultaneously | `SELECT ... FOR UPDATE` on `meetings` row inside start TX; check `status = 'live'` and no active recording | `VIRTUAL` column `active_meeting_id` + `UNIQUE INDEX recordings_one_active_per_meeting_uq` (`P2002` → `409 RECORDING_ALREADY_ACTIVE`) | Non-idempotent start fails fast with `409`; post-commit SFU failure marks row `failed` so a clean retry can start a new recording. |
| **Recording finalization (`ready` / `stopped_no_space`) & Drive pool `used_bytes` incremented strictly once (`BR-11`)** | Duplicate `recording_finished` / `recording_stopped_no_space` webhook or BullMQ retry after partial work | Single atomic TX: lock `storage_pools` (`L2`) via `SELECT ... FOR UPDATE`, lock `recordings` row via `SELECT ... FOR UPDATE`, re-check `status NOT IN ('ready', 'stopped_no_space') AND file_id IS NULL`, create `drive_files` + `drive_file_versions` + `UPDATE storage_pools SET used_bytes = used_bytes + :sizeBytes`, update `recordings` (`status = 'ready' \| 'stopped_no_space'`, `file_id`, `size_bytes`, `duration_seconds`, `retain_until`), insert `meetings.recording_ready` outbox row | `storage_pools_used_bytes_chk` (`used_bytes >= 0`), `recordings_duration_seconds_chk` (`0..14400`), `recordings_size_bytes_chk` (`>= 0`), `drive_files_current_version_id_uq` | 1) Webhook uses deterministic `jobId: recording-save-${recordingId}`. 2) Worker re-checks finalized state (`ready` / `stopped_no_space` / `file_id IS NOT NULL`) under row lock. 3) ObjectStorage `put` to deterministic key is idempotent. 4) Post-commit `notify()` uses `dedupeKey: recording-ready:${recordingId}` inside `try/catch` so notification errors never re-trigger storage updates. |
| **Stop race (host stop vs. meeting end vs. 4h auto-stop)** | Co-host clicks Stop at the exact moment `room_finished` or `recording.auto_stop` fires | Conditional atomic `UPDATE recordings SET status = 'processing', ended_at = NOW(3) WHERE id = :id AND meeting_id = :meetingId AND status = 'recording'` | `recordings_ended_after_started_chk` | Only the single winner (`affectedRows === 1`) stops SFU & broadcasts `recording_stopped`; losers are safe no-ops (`200 OK` on repeated HTTP stop when already `processing`). |
| **Late `recording_failed` or duplicate finish vs. finalized recording** | Late `recording_failed` after `recording_finished` or `stopped_no_space` succeeded, or conflicting finish callback | `recording_failed`: `UPDATE recordings SET status = 'failed', ended_at = COALESCE(ended_at, NOW(3)) WHERE id = :id AND status IN ('recording', 'processing')`. `recording_finished`: skips if `status IN ('ready', 'stopped_no_space')` or `file_id IS NOT NULL` | Status enum | Neither `ready` nor `stopped_no_space` can ever be downgraded or overwritten by late/duplicate callbacks. |
| **Lazy `Recordings` system folder creation** | Two recordings for the same host finish simultaneously before folder exists | Existing `findOrCreateRecordingsFolder` catches `P2002` on `drive_folders_parent_name_alive_uq` and re-reads | `drive_folders_parent_name_alive_uq` | Safe under concurrency; already tested in `recordings.service.test.ts`. |

**InnoDB Lock Order Verification (`L1` → `L8`):**
- Save TX locks `L2 storage_pools` before `recordings` (outside `L1`–`L8`) and inserts into `drive_files` / `drive_file_versions` (outside `L1`–`L8`); never touches `L1` or `L3`–`L8`.
- Start/Stop TX locks only `meetings` / `recordings` (outside `L1`–`L8`).
- Zero lock-order inversions possible.

---

## 11. Error Handling, Logging, and Background-Job Behavior

- **Errors (`AppError` with `ar` + `en` messages):**
  - `403 FORBIDDEN`: same-tenant actor who is neither host nor co-host on room recording actions (`estimate`, `start`, `stop`).
  - `403 MEETINGS_NOT_ENABLED_FOR_USER`: `billing`/`developer`/`member` with `users.meetings_enabled = false`.
  - `403 FEATURE_NOT_IN_PLAN`: Trial, Personal Free, or Mini/Lite/Basic without meetings on `estimate`/`start`.
  - `403 ACCOUNT_SUSPENDED` / `ACCOUNT_CANCELLED` / `ACCOUNT_DELETED` / `ACCOUNT_BLOCKED` / `FORBIDDEN` (`requireStatus`).
  - `404 NOT_FOUND`: cross-tenant meeting/recording ID, ordinary member requesting another host's recording detail, `:recordingId` not belonging to `:id` on stop, or non-existent resource.
  - `409 RECORDING_INSUFFICIENT_STORAGE`: `< 30` min available (includes `{ availableMinutes, freeBytes, bytesPerMinute, minRequiredMinutes: 30 }` in `details`).
  - `409 RECORDING_ALREADY_ACTIVE`: meeting already has an active recording.
  - `409 RECORDING_NOT_ACTIVE`: attempting to stop a recording already in a terminal state (`ready`/`failed`/`stopped_no_space`).
  - `409 MEETING_ALREADY_ENDED` / `422 MEETING_NOT_STARTED`: meeting is not `live`.
  - `502 RECORDING_START_FAILED`: media server failed to start recording after DB row was created (DB row marked `failed`).
- **Queue & Worker (`QUEUE_NAMES.RECORDINGS`):**
  - Jobs (hyphenated BullMQ-safe IDs, never `:`):
    - `recording.save` (`jobId: recording-save-${recordingId}`)
    - `recording.failed` (`jobId: recording-failed-${recordingId}`)
    - `recording.auto_stop` (`jobId: recording-auto-stop-${recordingId}`, delayed `maxDurationMinutes * 60 * 1000` ms)
  - Exponential backoff (`attempts: 5`, initial delay `1000 ms`, existing `defaultQueueOptions`).
  - **Notification failure & retry semantics (D5-A):** Host `notify()` (`email` + `in_app`, `dedupeKey = recording-ready:${recordingId}`) and `poolService.evaluateAlerts()` run **post-commit** inside isolated `try/catch` blocks. A failure in either step is logged with `{ recordingId, meetingId, tenantId, err }` and **never** throws out of `processRecordingSaveJob`, ensuring an already-committed recording is never rolled back, duplicated in Drive, or double-charged to `storage_pools`. Queued `email` notifications inherit `QUEUE_NAMES.NOTIFICATIONS` retries (`attempts: 5`, exponential backoff, plus `notifications-sending-sweep` for stale claims), providing **best-effort / at-least-once** delivery (not guaranteed delivery if the worker crashes before `notify()` writes the row or if all 5 SMTP attempts fail).
- **Sweeper Recovery (`meetings.sweeper.ts`):**
  - Periodic 60-second sweep checks for `status = 'recording'` rows whose elapsed time `>= 14400s` (or tenant's `recording.max_minutes`), transitioning them to `processing` and calling `mediaServer.stopRecording` so 4-hour enforcement survives Redis flushes/restarts.
- **Deferred Live Monitoring (`FR-REC-05`, D7-A):**
  - Live runtime low-space monitoring and the guaranteed 10-minute warning are explicitly deferred to the real SFU integration task. No speculative delayed warning job is scheduled.

---

## 12. Automated Testing Strategy

All offline tests use `FakeMediaServer` and `LocalObjectStorage` (fake object storage) with zero real DB/Redis commands executed during Stage 2:

1. **`src/modules/meetings/recordings/recording.service.test.ts`** (replace `test.todo` with comprehensive suite):
   - **Pre-start estimate (D1-A, D2-A):** returns exact `availableMinutes` from `recordings.bytes_per_minute` (default `10,485,760`), `canStart: true` at `>= 30` min, `canStart: false` at `20` min; falls back safely to `10,485,760` when setting is missing, `0`, negative, or malformed; ignores host `drive_user_limits` (pool free space only).
   - **Start authorization:** host succeeds; co-host succeeds; same-tenant member (and even same-tenant `owner`/`admin`) who is neither host nor co-host → `403`; cross-tenant meeting → `404`; `member`/`billing`/`developer` with `meetings_enabled = false` → `403 MEETINGS_NOT_ENABLED_FOR_USER`; `owner`/`admin` who is host/co-host succeeds without requiring `meetings_enabled`.
   - **Start preconditions:** meeting not live → refused; `< 30` free minutes (e.g., 20 min) → refused with `409 RECORDING_INSUFFICIENT_STORAGE` including estimate details; concurrent second start → `409 RECORDING_ALREADY_ACTIVE`; media server `startRecording` failure → status updated to `failed` and error returned.
   - **Room notifications:** `mediaServer.sendMessage` emits `recording_started` on start and `recording_stopped` on stop.
   - **Stop flows (D4-A):** host/co-host manual stop with explicit `:recordingId` → `processing` + `ended_at` + `mediaServer.stopRecording`; `:recordingId` belonging to a different meeting → `404`; repeated stop when already `processing` → idempotent `200 OK`; stop on terminal (`ready`/`failed`/`stopped_no_space`) → `409 RECORDING_NOT_ACTIVE`; `room_finished` / `endMeeting` stops active recording; `recording.auto_stop` (4h / 240 min ceiling) stops still-running recording.
   - **Full lifecycle (`ready`) & `meetings.recording_ready` + `notify()` (D5-A):** start → stop → webhook callback → `recording.save` job writes MP4 to fake `ObjectStorage` under `t_<tenantId>/recordings/<recordingId>.mp4`, creates `drive_files` (`kind = 'recording'`, `video/mp4`, name with meeting title + date) in host's `Recordings` folder, increments `storage_pools.used_bytes` by exact size **once**, emits `meetings.recording_ready` in TX with `${FRONTEND_URL}/recordings/${recordingId}` + optional `recordingId`/`fileId`/`sizeBytes`, evaluates 80/95/100% alerts, and calls `notify()` for `email` and `in_app` with `dedupeKey: recording-ready:${recordingId}`.
   - **Notification failure resilience (D5-A):** `notify()` throwing after commit does not roll back the recording, duplicate Drive files, or re-increment `storage_pools.used_bytes`.
   - **Duplicate webhook / repeated job idempotency:** running callback + save job twice keeps `drive_files` count at 1, `used_bytes` incremented strictly once, and sends one ready email + one dashboard notice.
   - **Full pool & `stopped_no_space` acceptance (`UC-03`, D7-A):**
     - When `used_bytes == total_bytes`, `recording_finished` still persists the Drive file, increments `used_bytes` over pool capacity, sets `status = 'ready'`, and runs alert evaluation.
     - Webhook `recording_finished` (`stoppedReason: "no_space"`) / `recording_stopped_no_space` saves the partial recording to Drive over-quota-safely, sets `status = 'stopped_no_space'` with `file_id` populated, and late/duplicate `recording_finished` or `recording_failed` callbacks cannot overwrite or downgrade `stopped_no_space` (or `ready`).
   - **`recording_failed` job:** transitions `recording`/`processing` → `failed`; does not overwrite an already-`ready` or `stopped_no_space` recording.
   - **Retention policy (`FR-REC-10`):** `retain_until = ended_at + 90 days` when tenant has `recordingRetentionDays = 90`, and `null` when tenant has `null`.
   - **List, search & D6-B authorization matrix (`FR-REC-07`):**
     - Filters by meeting title, date range (`from`/`to`), and attendee name (`FULLTEXT` query parameters verified), cursor pagination `{ items, nextCursor }`.
     - **Host** lists and views their own recording (`200`, detail includes attendees).
     - **Tenant Owner** lists and views another host's recording in the same tenant (`200`).
     - **Tenant Admin** lists and views another host's recording in the same tenant (`200`).
     - **Ordinary member** (`member`/`billing`/`developer`, including a co-host) cannot view another host's recording (`404` on detail, excluded from list).
     - **Cross-tenant access** (including Owner/Admin of Tenant B targeting Tenant A's recording ID) → `404`.
2. **`src/modules/meetings/recordings/recording.routes.test.ts`** (Express + `supertest` route guard & HTTP contract tests):
   - **Guard order & entitlement checks:** `401` unauthenticated; `403` `restricted`/`suspended` on `estimate`/`start`/`stop`; `403 FEATURE_NOT_IN_PLAN` on Trial and Personal Free (`FR-PER-26`); `201` on Mini/Lite/Basic with `meetings_host` enabled; `422` invalid params/query (`.strict()`).
   - **D6-B account status & entitlement-independent reads on `GET /api/v1/recordings` & `GET /api/v1/recordings/:id`:**
     - `restricted` account permits reading for Host, Owner, and Admin (`200`) while denying an ordinary member viewing another host's recording (`404`).
     - `suspended` account denied (`403 ACCOUNT_SUSPENDED`).
     - `cancelled` account denied (`403 ACCOUNT_CANCELLED`).
     - Existing recordings remain readable (`200`) when `recording.enabled = false` provided account status and role permit access.
   - **`POST /webhooks/media-server`:** invalid HMAC → `401`; valid `recording_finished`, `recording_stopped_no_space`, and `recording_failed` → `204` and enqueues onto `queues.recordings` with `recording-save-<id>` / `recording-failed-<id>`.
3. **`src/modules/billing/entitlements/entitlement.service.test.ts` (D3-A):**
   - Mini/Lite/Basic without meetings → `recording.enabled = "false"`.
   - Mini/Lite/Basic with `meetings_host` add-on → `recording.enabled = "true"`.
   - Mini/Lite/Basic with admin override `meetings.enabled = "true"` → `recording.enabled = "true"` (and explicit `recording.enabled = "false"` override still respected).
   - Trial and Personal Free remain `recording.enabled = "false"` (no unintended broadening).
4. **`src/integrations/media-server/media-server.test.ts`:**
   - Unit tests for `FakeMediaServer` `startRecording`, `stopRecording`, `getRecordingArtifact`, failure simulation, `reset()`, and `verifyWebhook` for `recording_finished`, `recording_stopped_no_space`, and `recording_failed`.
5. **`src/modules/storage/drive/recordings.service.test.ts`:**
   - Preserve existing fail-closed `createFileInUserFolder` tests and add tests for `createRecordingFileInTx` succeeding over a full pool.
6. **`prisma/seed/seed.test.ts` & `prisma/seed/platform.seed.test.ts`:**
   - Assert `meetings_host` grants `recording.enabled = "true"`, paid plans seed `recording.max_minutes = "240"`, `personal_free` seeds `recording.enabled = "false"` & `recording.max_minutes = "0"`, `recordings.bytes_per_minute` (`10485760`) and `recording.ready` (`email` + `in_app`, `ar` + `en`) templates exist, and all upserts keep `update: {}`.
7. **Offline Quality Gates (Stage 2):**
   - `npx prisma validate`
   - `npm run check:circular` (must report `0` cycles)
   - `npm run typecheck`
   - `npm run lint`
   - Targeted Jest suites + `npm run build`
   - Explicitly report DB-dependent checks (`prisma migrate deploy`, `prisma generate`, `npm run db:seed`, live MySQL `FULLTEXT`/CHECK integration tests) as **not executed / blocked in Stage 2** and candidate for a separately approved Pre-PR Verification Gate.

---

## 13. Documentation Deliverables (Stage 2 Only)

- `AGENT/features/meetings-recordings/IMPLEMENTATION_REPORT.md` (with all mandatory sections + 4 history sections, including D1–D7 Q&A/decisions history and honest `FR-REC-05` deferral + notification delivery semantics)
- `AGENT/features/meetings-recordings/HANDOFF.md` (12-section template, updated at every stage boundary)
- `AGENT/PR/meetings-recordings.md` (10-section standardized PR template)
- `prisma/README.md` (new `recordings` constraints/VIRTUAL column + `meeting_participants` FULLTEXT index)
- `AGENT/project-context/` updates (`API_ARCHITECTURE.md`, `DATABASE_ARCHITECTURE.md`, `BACKGROUND_JOBS_AND_EVENTS.md`, `NOTIFICATIONS.md`, `MODULE_DEPENDENCIES.md`, `EXTERNAL_INTEGRATIONS.md`, `KNOWN_LIMITATIONS_AND_RISKS.md`)
- `docs/postman/Mail-Real all team.postman.json` — add requests for Estimate, Start, Stop, List/Search, Detail, and extended Media Server webhook (`recording_finished`/`recording_stopped_no_space`/`recording_failed`), and validate as clean JSON.

---

## 14. Implementation Order and Dependencies

*(Begins ONLY after explicit Stage 1 approval and creating `feat/meetings-cloud-recordings` from freshly fetched `origin/main`.)*

1. **Schema, Migration, Seeds & Core Types:**
   - Update `prisma/schema/{meetings,identity,storage}.prisma`, author migration SQL, update `prisma/README.md`.
   - Update `src/core/db/tenant-scope.ts`, `src/core/errors/{error-codes,messages.en,messages.ar}.ts`, `src/core/events/events.ts`.
   - Update `prisma/seed/catalog.seed.ts`, `prisma/seed/platform.seed.ts`, `src/modules/platform/settings/setting.schemas.ts`, and `src/modules/billing/entitlements/entitlement.service.ts` (D1-A, D3-A).
2. **Integrations & Cross-Module Helpers:**
   - Extend `src/integrations/media-server/{media-server.interface,fake.media-server}.ts`.
   - Extend `src/modules/storage/{pools/drive-pool,drive/recordings.service,index}.ts` with over-quota-safe `createRecordingFileInTx` + `ensureDrivePool` + `evaluateAlerts`.
   - Add `getTenantRecordingRetentionDays` in `src/modules/identity/identity.public.ts`.
3. **Recordings Submodule (`src/modules/meetings/recordings/`):**
   - Implement `recording.schemas.ts` → `recording.repository.ts` (D6-B host vs owner/admin tenant scoping + `FULLTEXT`) → `recording.service.ts` (D1-A, D2-A, D4-A, D5-A, D6-B, D7-A) → `recording.controller.ts` → `recording.routes.ts`.
   - Mount in `src/modules/meetings/meetings.router.ts` and export in `src/modules/meetings/index.ts`.
4. **Lifecycle Hooks, Webhook, Jobs & Worker Wiring:**
   - Update `src/modules/meetings/meetings.events.ts`, `media-server.webhook.ts`, `participants/participant.service.ts`, `meetings.jobs.ts`, `meetings.sweeper.ts`.
   - Wire `QUEUE_NAMES.RECORDINGS` in `src/apps/worker.ts`.
5. **Tests & Offline Verification:**
   - Update `tests/setup/{jest-env,test-db}.ts` and write all Jest suites (including full D3-A, D5-A, D6-B, and D7-A matrices).
   - Run `npx prisma validate`, `npm run check:circular`, `npm run typecheck`, `npm run lint`, Jest suites, and `npm run build`.
6. **Documentation & Postman:**
   - Update `docs/postman/Mail-Real all team.postman.json` (JSON-validated), `AGENT/project-context/*`, `AGENT/PR/meetings-recordings.md`, `AGENT/features/meetings-recordings/IMPLEMENTATION_REPORT.md`, and `HANDOFF.md`.
   - Stop before any Git commit, push, or database execution.

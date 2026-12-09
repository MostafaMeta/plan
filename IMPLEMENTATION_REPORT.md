# Implementation Report — Meetings Cloud Recordings

**Feature:** Meetings Cloud Recordings (`meetings-recordings`)
**Branch:** `feat/meetings-cloud-recordings` (based on `origin/main` `8b75f52d0f94eecacefc615ca306fe13a937ea56`)
**Stage:** Stage 2 — Implementation Complete (Offline Verification Passed; Pre-PR Verification Gate & Stage 3 Git Publish Pending)
**Date:** 2026-12-09
**PR Draft:** `AGENT/PR/meetings-recordings.md`

---

## 1. Feature Overview

Implemented the end-to-end **Meetings Cloud Recordings** backend lifecycle across `src/modules/meetings/recordings/`, `src/integrations/media-server/`, `src/modules/storage/`, `src/modules/billing/entitlements/`, `src/modules/identity/`, `src/modules/platform/`, `src/apps/worker.ts`, and Prisma schema/migration/seed sources:

- Pre-start recording space estimation using the tenant Drive storage pool (`storage.get(tenantId, "drive").freeBytes`) and configurable `recordings.bytes_per_minute` (default `10,485,760`), refusing start under 30 estimated minutes (`FR-REC-04`, `D1-A`, `D2-A`).
- Host and co-host recording start/stop APIs (`FR-REC-02`, `D4-A`) with room participant notifications (`FR-REC-03`), DB-enforced single active recording per meeting, 4-hour (`240` min / `14,400` s) duration cap (`FR-REC-08`, `D-08`) enforced via delayed BullMQ job + sweeper backstop, and automatic recording stop when a meeting ends.
- Mini / Lite / Basic recording entitlement coupling (`recording.enabled = meetings.enabled`) via catalog seed + `entitlement.service.ts` while preserving Trial and Personal Free restrictions (`FR-REC-01`, `BR-23`, §27, `FR-PER-26`, `D3-A`).
- HMAC-verified Media Server webhook handling (`recording_finished`, `recording_stopped_no_space`, `recording_failed`) enqueuing idempotent BullMQ jobs on `QUEUE_NAMES.RECORDINGS`, processed by `src/apps/worker.ts` (`Architecture §13`, `D7-A`).
- Over-quota-safe recording persistence to Object Storage (`t_<tenantId>/recordings/<recordingId>.mp4`) and host's Drive `Recordings` folder (`drive_files.kind = 'recording'`), single-increment Drive pool accounting (`BR-11`, UC-03 acceptance), 80/95/100% alert evaluation, `retain_until` calculation from `tenants.recording_retention_days`, atomic `meetings.recording_ready` outbox emission, and post-commit host `email` + `in_app` notifications (`FR-REC-06`, `FR-REC-09`, §14.3, Email 12.16, `D5-A`).
- Tenant-scoped cursor-paginated list/search (title, date range, `FULLTEXT ... WITH PARSER ngram` attendee display name, status) and detail endpoint with attendee list under the confirmed Host + Tenant Owner/Admin read model (`FR-REC-07`, `D6-B`).

---

## 2. Requirements Coverage

| Requirement / Source | Status | How Addressed |
|---|---|---|
| `FR-REC-01`, `BR-23`, §27, `FR-PER-26` | Implemented (`D3-A`) | `catalog.seed.ts` adds `"recording.enabled": "true"` to `meetings_host` and seeds `"recording.max_minutes": "240"` on paid plans (`"0"` on `personal_free`). `entitlement.service.ts` derives `recording.enabled = meetings.enabled` strictly for `mini`, `lite`, `basic` (respecting explicit overrides), while preserving `false` for Trial and Personal Free. |
| `FR-REC-02`, §26 | Implemented | `requireRole("meetings.record")` + `users.meetings_enabled` check for `billing`/`developer`/`member` + host or `meeting_co_hosts` enforcement (`403` even for non-host/co-host tenant `owner`/`admin`). |
| `FR-REC-03` | Implemented (FakeMediaServer) | `mediaServer.sendMessage(roomId, { type: "recording_started" | "recording_stopped", ... })` invoked on start, explicit stop, auto-stop, and meeting-end stop. |
| `FR-REC-04`, UC-03 Step 1 & Alt 1 | Implemented (`D1-A`, `D2-A`) | `GET /api/v1/meetings/:id/recordings/estimate` & start guard compute `floor(drivePool.freeBytes / bytesPerMinute)` excluding `drive_user_limits`; `< 30` minutes returns `canStart: false` and `409 RECORDING_INSUFFICIENT_STORAGE` with estimate details. |
| `FR-REC-05` (10-min low-space warning) | Deferred (`D7-A`) | Explicitly deferred to real SFU integration. `stopped_no_space` status, webhook handling, and over-quota-safe partial persistence are implemented. |
| `FR-REC-06`, `BR-11`, UC-03 Steps 4–5 | Implemented | Worker saves MP4 under `t_<tenantId>/recordings/<recordingId>.mp4`, creates `drive_files` (`kind = "recording"`, `video/mp4`, name `<title> - <YYYY-MM-DD>.mp4`) in host's `Recordings` folder, unconditionally increments `storage_pools.used_bytes` once (over-quota-safe), and runs `evaluateDriveAlerts`. |
| `FR-REC-07`, UC-03 Acceptance | Implemented (`D6-B`) | `GET /api/v1/recordings` filters by title, date range (`from`/`to`), attendee (`FULLTEXT ... WITH PARSER ngram` on `meeting_participants.display_name`), and status in cursor pages; `GET /api/v1/recordings/:id` returns attendee list; Host sees own, Owner/Admin see all within own tenant, others/cross-tenant receive `404`. |
| `FR-REC-08`, `D-08`, §27 | Implemented | Delayed `recording.auto_stop` job scheduled for `min(recording.max_minutes, 240)` min only after `mediaServer.startRecording` succeeds + sweeper backstop + DB `CHECK (duration_seconds BETWEEN 0 AND 14400)`. |
| `FR-REC-09`, §14.3, Email 12.16 | Implemented (`D5-A`) | Emits `meetings.recording_ready` inside save TX (preserving required fields + additive optional `recordingId`, `fileId`, `sizeBytes`) and dispatches host `recording.ready` (`email` + `in_app`, bilingual `ar`/`en`) post-commit via `notify()` with `dedupeKey: "recording-ready:" + recordingId` inside isolated `try/catch`. |
| `FR-REC-10`, §28, Schema_meetings | Implemented | `retain_until = addDaysUtc(endedAt, retentionDays)` when `tenants.recording_retention_days` is set; `null` otherwise. |
| `FR-MQ-13`, `Architecture §13, §14` | Implemented (FakeMediaServer) | `MediaServer` interface & `FakeMediaServer` extended with `startRecording`, `stopRecording`, `getRecordingArtifact`, and HMAC webhook parsing; `QUEUE_NAMES.RECORDINGS` wired in `src/apps/worker.ts`. |
| `§25` Account status | Implemented (`D6-B`) | Start/Estimate/Stop require `requireStatus("full")`; List/Detail require `requireStatus("read-only")` (allows `restricted` per role, denies `suspended`/`cancelled`, does not require `recording.enabled`). |
| Schema Lessons / `Schema_meetings` | Prepared (Migration not applied) | `recordings` table, `CHECK` constraints, `VIRTUAL` `active_meeting_id` UNIQUE index, `file_id ON DELETE SET NULL`, `meeting_participants` FULLTEXT ngram index, `prisma/README.md` §33. |

---

## 3. Files Created/Modified

### Created Files
- `prisma/migrations/20261214120000_meetings_recordings/migration.sql` — Hand-written MySQL migration (prepared only, not applied).
- `src/modules/meetings/recordings/recording.routes.test.ts` — Route middleware, guard order, D6-B matrix, status, validation, and webhook tests.
- `AGENT/PR/meetings-recordings.md` — 10-section PR description draft (gitignored).
- `AGENT/features/meetings-recordings/IMPLEMENTATION_REPORT.md` — This report (gitignored).

### Modified Files (41 Tracked + 8 Gitignored)
- **Meetings Recordings Module (previously empty placeholder files filled):**
  - `src/modules/meetings/recordings/recording.schemas.ts` — Zod schemas (`.strict()`), FULLTEXT sanitizer, cursor encode/decode.
  - `src/modules/meetings/recordings/recording.repository.ts` — Parameterized `Prisma.sql` repository for tenant-scoped CRUD, locking, atomic status transitions, overdue sweeper lookup, cursor pagination, FULLTEXT attendee search, and attendee detail fetch.
  - `src/modules/meetings/recordings/recording.service.ts` — Estimate, start, stop, stop-for-meeting, auto-stop, sweeper, save-finished job (Guardrail 1 & 2), failed job, list/search, detail, and D5-A notifications.
  - `src/modules/meetings/recordings/recording.controller.ts` — HTTP handlers for all 5 REST endpoints.
  - `src/modules/meetings/recordings/recording.routes.ts` — Express routers (`meetingRecordingRoutes` + `recordingRoutes`) with Architecture §10 guard ordering.
  - `src/modules/meetings/recordings/recording.service.test.ts` — Full unit/lifecycle suite using `FakeMediaServer` + `createLocalStorage`.
- **Meetings Integration & Worker:**
  - `src/modules/meetings/meetings.events.ts` — Added `emitRecordingReady`.
  - `src/modules/meetings/meetings.router.ts` — Mounted `/meetings/:id/recordings` and `/recordings`.
  - `src/modules/meetings/media-server.webhook.ts` — Added `room_finished` recording auto-stop and `recording_finished` / `recording_stopped_no_space` / `recording_failed` enqueue onto `queues.recordings`.
  - `src/modules/meetings/participants/participant.service.ts` — Stops active recordings when `endMeeting` transitions a meeting to `ended`.
  - `src/modules/meetings/meetings.jobs.ts` — Stops active recordings in `processMeetingAutoEndJob`; added `processRecordingJob`.
  - `src/modules/meetings/meetings.sweeper.ts` — Stops active recordings on swept meetings and invokes `recordingService.sweepOverdueRecordings()`.
  - `src/modules/meetings/index.ts` — Exported `processRecordingJob` and `recordingService`.
  - `src/apps/worker.ts` — Registered `QUEUE_NAMES.RECORDINGS` → `processRecordingJob`.
- **Media Server Integration:**
  - `src/integrations/media-server/media-server.interface.ts` — Added `startRecording`, `stopRecording`, `getRecordingArtifact`, and recording webhook event fields.
  - `src/integrations/media-server/fake.media-server.ts` — Stateful in-memory recording tracking, artifact storage, test helpers, `reset()`, and recording webhook HMAC parsing.
  - `src/integrations/media-server/media-server.test.ts` — Added tests for recording methods and recording webhooks.
- **Storage, Identity, Billing, Platform & Core:**
  - `src/modules/storage/pools/drive-pool.ts` — Added `lockDrivePoolForUpdate` (`L2`) and `consumeDrivePoolUnconditional`.
  - `src/modules/storage/drive/recordings.service.ts` — Added `createRecordingFileInTx` (keeping `createFileInUserFolder` fail-closed).
  - `src/modules/storage/drive/recordings.service.test.ts` — Added tests for `createRecordingFileInTx` (over-quota save + `used_bytes` increment).
  - `src/modules/storage/index.ts` — Exported recording storage helpers.
  - `src/modules/identity/identity.public.ts` — Exported `getTenantRecordingRetentionDays`.
  - `src/modules/billing/entitlements/entitlement.service.ts` — Implemented D3-A `mini`/`lite`/`basic` coupling and `recording.max_minutes: "0"` Personal Free fallback.
  - `src/modules/billing/entitlements/entitlement.service.test.ts` — Added 8 tests covering D3-A coupling, explicit overrides, and Personal Free preservation.
  - `src/modules/platform/settings/setting.schemas.ts` — Registered `recordings.bytes_per_minute` (`positiveInteger`).
  - `src/core/db/tenant-scope.ts` — Added `"Recording"` to `PLATFORM_GLOBAL_MODELS`.
  - `src/core/errors/{error-codes.ts,messages.en.ts,messages.ar.ts}` — Added 4 localized recording error codes.
  - `src/core/events/events.ts` — Extended `meetings.recording_ready` with optional `recordingId`, `fileId`, `sizeBytes`.
- **Prisma Schema, Seeds, Postman & Tests Setup:**
  - `prisma/schema/{meetings.prisma,identity.prisma,storage.prisma}`, `prisma/README.md`.
  - `prisma/seed/{catalog.seed.ts,platform.seed.ts,seed.test.ts,platform.seed.test.ts}`.
  - `docs/postman/Mail-Real all team.postman.json`.
  - `tests/setup/{jest-env.ts,test-db.ts}`.
- **Project Context & Handoff (gitignored):**
  - `AGENT/project-context/{API_ARCHITECTURE,DATABASE_ARCHITECTURE,BACKGROUND_JOBS_AND_EVENTS,NOTIFICATIONS,MODULE_DEPENDENCIES,EXTERNAL_INTEGRATIONS,KNOWN_LIMITATIONS_AND_RISKS}.md`.
  - `AGENT/features/meetings-recordings/HANDOFF.md`.

---

## 4. Architecture

- **Routes & Controllers:** `meetings.router.ts` mounts `meetingRecordingRoutes` at `/meetings/:id/recordings` (behind `requireAuth`) and `recordingRoutes` at `/recordings` (behind `requireAuth`). `mediaServerWebhook` remains at `POST /webhooks/media-server` (unauthenticated public route verified via raw-body HMAC-SHA256 `x-media-signature`).
- **Service & Repository:** `RecordingService` accepts dependency injection (`RecordingServiceDeps`) for deterministic offline testing with `FakeMediaServer` and `createLocalStorage`. `PrismaRecordingRepository` uses parameterized `Prisma.sql` queries so the feature compiles and passes all offline tests without running `prisma generate`.
- **Worker & Lifecycle Coupling:** `src/apps/worker.ts` attaches `processRecordingJob` to `QUEUE_NAMES.RECORDINGS`. All meeting termination paths (`endMeeting`, `processMeetingAutoEndJob`, `meetings.sweeper`, webhook `room_finished`) call `recordingService.stopActiveRecordingsForMeeting(...)` so active recordings never linger after a meeting ends.
- **Circular Dependencies:** All cross-module calls flow strictly downward through public entrypoints (`storage/index.ts`, `identity/index.ts`, `platform/index.ts`, `billing/index.ts`), yielding `0` cycles across 999 files.

---

## 5. Database Changes

**Status: PREPARED SOURCE FILES ONLY — NO DATABASE OPERATIONS OR `prisma generate` EXECUTED.**

- **Schema (`prisma/schema/meetings.prisma`, `identity.prisma`, `storage.prisma`):**
  - Added `enum RecordingStatus { recording, processing, ready, failed, stopped_no_space }` and `model Recording` mapped to `recordings` with relations to `meetings` (`ON DELETE CASCADE`), `users` (`ON DELETE RESTRICT`), and `drive_files` (`ON DELETE SET NULL`), plus `activeMeetingId` mapped to the MySQL `VIRTUAL` column.
- **Migration (`prisma/migrations/20261214120000_meetings_recordings/migration.sql`):**
  - Creates `recordings` table with hand-written SQL `CHECK` constraints (`duration_seconds BETWEEN 0 AND 14400`, `size_bytes >= 0`, `ended_at IS NULL OR ended_at >= started_at`), `active_meeting_id` `VIRTUAL` generated column + `UNIQUE INDEX recordings_one_active_per_meeting_uq`, indexes `(meeting_id, started_at)`, `(status, started_at)`, `(retain_until)`, and FKs.
  - Adds `FULLTEXT INDEX meeting_participants_display_name_ft (display_name) WITH PARSER ngram` on `meeting_participants`.
  - Documented in `prisma/README.md` §33.
- **Seeds (`prisma/seed/catalog.seed.ts`, `platform.seed.ts`):**
  - `meetings_host` add-on: added `"recording.enabled": "true"`.
  - Paid Workspace (`mini`, `lite`, `basic`, `business`, `pro`) & paid Personal (`personal_plus`, `personal_pro`): seeded `"recording.max_minutes": "240"`; `personal_free`: seeded `"0"` (all upserts preserve `update: {}`).
  - `platform.seed.ts`: seeded `recordings.bytes_per_minute = 10_485_760` and bilingual `recording.ready` templates (`email` + `in_app`, `ar` + `en`).

---

## 6. Endpoints

Detailed request/response schemas, headers, validation rules, and error codes are documented in `AGENT/PR/meetings-recordings.md` §3 and added to `docs/postman/Mail-Real all team.postman.json` (`15 - Meetings & Scheduling > 04 - Cloud Recordings` and `22. WebHooks`):

- `GET /api/v1/meetings/:id/recordings/estimate`
- `POST /api/v1/meetings/:id/recordings`
- `POST /api/v1/meetings/:id/recordings/:recordingId/stop`
- `GET /api/v1/recordings`
- `GET /api/v1/recordings/:id`
- `POST /webhooks/media-server` (extended for recording callbacks + `room_finished` auto-stop)

---

## 7. Code Reuse

- Reused `requireAuth`, `requireStatus`, `requireRole`, `requireEntitlement`, `validate`, `withTransaction`, `AppError`, `queues.recordings`, `addDaysUtc`.
- Reused `storage/index.ts` (`get`, `ensureDrivePool`, `findOrCreateRecordingsFolder`, `evaluateDriveAlerts`) and extended `drive-pool.ts` / `drive/recordings.service.ts` rather than duplicating Drive folder/version/alert logic.
- Reused `identity/index.ts` (`isMeetingsEnabled`, `recordAudit`) and added thin public helper `getTenantRecordingRetentionDays`.
- Reused `platform/index.ts` (`getSetting`, `notify`) and `setting.schemas.ts` (`positiveInteger`).
- Reused `entitlement.service.ts` resolution pipeline for D3-A rather than creating a parallel entitlement resolver.
- Reused `meetings.events.ts` outbox pattern and existing `meetings.recording_ready` event contract.

---

## 8. Security and Concurrency

- **Authorization & Tenant Isolation:**
  - Start/Estimate/Stop require host or `meeting_co_hosts` membership (`403` for all others, including non-host `owner`/`admin`).
  - List/Detail (`D6-B`) allow `owner`/`admin` across all hosts in their own tenant only, and restrict all other roles to their own hosted meetings; cross-tenant IDs and unauthorized member reads return `404 NOT_FOUND`.
  - Every `recordings` query joins/loads `meetings` scoped by `actor.tenantId`; object storage keys start with `t_<tenantId>/`.
- **Concurrency & Locking:**
  - Single active recording per meeting enforced at DB layer via `recordings_one_active_per_meeting_uq` (`ER_DUP_ENTRY` → `409 RECORDING_ALREADY_ACTIVE`).
  - **Guardrail 1 (No Lock During Storage I/O):** `ensureDrivePool`, `findOrCreateRecordingsFolder`, `getTenantRecordingRetentionDays`, `mediaServer.getRecordingArtifact`, and idempotent `objectStorage.put` all execute before opening the save transaction. Inside the TX, locks follow `L2 storage_pools` (`lockDrivePoolForUpdate`) → `recordings` (`FOR UPDATE`).
  - **Guardrail 2 (No Orphan Delayed Job):** `recording.auto_stop` is enqueued only after `mediaServer.startRecording` succeeds; failures mark `failed` and return `502 RECORDING_START_FAILED`.
  - **Idempotency & Immutability:** Conditional SQL finalization (`WHERE id = ? AND status IN ('recording','processing') AND file_id IS NULL`) guarantees `used_bytes` is incremented once even under duplicate callbacks and prevents late `recording_failed` events from downgrading `ready` or `stopped_no_space` (`D7-A`).

---

## 9. Testing Results

### Executed & Passed (Offline)
| Command | Result | Details |
|---|---|---|
| `npx prisma validate` | **PASSED** | `The schemas at prisma\schema are valid` |
| `npm run check:circular` | **PASSED** | `0` circular dependencies across `999` files |
| `npm run typecheck` | **PASSED** | `tsc --noEmit` — `0` errors |
| `npm run lint` | **PASSED** | `eslint .` — `0` errors (`10` pre-existing `no-console` warnings in untouched `tools/staff-bootstrap.ts`) |
| `npm run build` | **PASSED** | `tsc && node tools/copy-assets.mjs` — exit code `0` |
| `JSON.parse` on `docs/postman/Mail-Real all team.postman.json` | **PASSED** | `VALID JSON, folders: 47` |
| Targeted Jest (`npm test -- ...`, 11 suites) | **PASSED** | **11/11 suites passed, 151/151 tests passed, 0 failed, 0 skipped** |

**Targeted Jest Suites Executed:**
1. `src/modules/meetings/recordings/recording.service.test.ts` — PASSED
2. `src/modules/meetings/recordings/recording.routes.test.ts` — PASSED
3. `src/modules/billing/entitlements/entitlement.service.test.ts` — PASSED
4. `src/integrations/media-server/media-server.test.ts` — PASSED
5. `src/modules/storage/drive/recordings.service.test.ts` — PASSED
6. `prisma/seed/seed.test.ts` — PASSED
7. `prisma/seed/platform.seed.test.ts` — PASSED
8. `src/modules/meetings/meetings.jobs.test.ts` — PASSED
9. `src/modules/meetings/meetings.credit-quality.routes.test.ts` — PASSED
10. `src/modules/meetings/participants/participant.service.test.ts` — PASSED
11. `src/core/errors/schema-localization.test.ts` — PASSED

### Not Executed / Blocked in Stage 2 (Requires Separate Gate Approval)
- `npx prisma migrate deploy` — Not executed (forbidden in Stage 2).
- `npx prisma generate` — Not executed (forbidden in Stage 2).
- `npm run db:seed` — Not executed (forbidden in Stage 2).
- `npm run test:integration:real` (live MySQL `CHECK`s, `VIRTUAL` unique index, `FULLTEXT ... WITH PARSER ngram`, InnoDB locks, live Redis/BullMQ delayed jobs) — Not executed (forbidden in Stage 2).
- Stage 4 live HTTP E2E — Not executed.
- Real SFU integration — Unverified (`FakeMediaServer` only; `Architecture §20`).

---

## 10. Pre-PR Verification Gate

- **Status:** Not yet requested, approved, or executed.
- **Recommended Next Gate Operations (pending explicit user approval specifying non-production MySQL/Redis target & cleanup scope):**
  1. `npx prisma migrate deploy`
  2. `npx prisma generate`
  3. `npm run db:seed`
  4. Real MySQL/Redis verification of `recordings` `CHECK` constraints, `VIRTUAL` `active_meeting_id` uniqueness, `meeting_participants` `FULLTEXT ... WITH PARSER ngram` query plan/matching, `L2 storage_pools` → `recordings` lock ordering, and BullMQ `recordings` queue processing.

---

## 11. Unresolved Issues

- **Deferred by Confirmed Decision (`D7-A`):** Live mid-meeting storage monitoring and the 10-minute low-space warning (`FR-REC-05`) are deferred to the real SFU integration.
- **Unselected External Software (`Architecture §20`):** Real SFU adapter is not yet selected or built; `FakeMediaServer` is used for dev/tests.
- **Bitrate Conservatism Note (`D1-A`):** Default `recordings.bytes_per_minute = 10,485,760` (10 MiB/min) is lower than the Desktop HTML screen 5.4 illustration (`~600 MB` over `50:12` ≈ `11.95 MB/min`); configurable via `platform_settings` once real SFU encoding bitrates are measured.
- **Existing Seeded DBs:** Because `catalog.seed.ts` preserves `update: {}`, existing Mini/Lite/Basic tenants with active meetings will need `entitlementService.resolve()` re-run after deploy/seed so `entitlements_resolved` updates `recording.enabled = "true"`.
- **Database / Runtime Verification Pending:** Real MySQL/Redis behavior remains unverified until the Pre-PR Verification Gate / Stage 4.

---

## 12. Final Status

- **Stage 2 Implementation:** Complete. All approved scope (`D1-A`..`D7-A`, Guardrails 1–3), offline static checks, build, Postman update, project-context docs, PR draft, implementation report, and handoff are complete and verified.
- **Remaining:** Pre-PR Verification Gate (optional, separately approved), Stage 3 Git commit & push (requires explicit user approval + exact commit message), and optional Stage 4 HTTP E2E.

---

## 13. Questions & Answers

| ID | Question Raised | Confirmed Answer / Status | Impact on Plan & Implementation |
|---|---|---|---|
| `D1` | What bytes-per-minute value should be used for pre-start space estimation? | **Confirmed (`Option A`):** Configurable `platform_settings` key `recordings.bytes_per_minute` with default `10,485,760` (10 MiB/min), validated as positive integer, safe constant fallback on missing/invalid values. Document Desktop HTML `600 MB / 50:12` conservatism note without silently changing the default. | Seeded in `platform.seed.ts`, registered in `setting.schemas.ts`, read with safe fallback in `recording.service.ts`, conservatism note documented in plan, PR, report, and `KNOWN_LIMITATIONS_AND_RISKS.md`. |
| `D2` | Should host personal Drive limit (`drive_user_limits`) count in the pre-start estimate? | **Confirmed (`Option A`):** Exclude `drive_user_limits`; compute strictly from `storage.get(tenantId, "drive").freeBytes`. | `estimateRecording` and `startRecording` read only the tenant Drive pool (consistent with `drive-user-limit.ts` Decision 1B). |
| `D3` | How should Mini / Lite / Basic recording entitlement be fixed to match BRD §27 (`recording.enabled = meetings.enabled`)? | **Confirmed (`Option A`):** Add `"recording.enabled": "true"` to `meetings_host` add-on, seed `"recording.max_minutes": "240"` on paid plans, and update `entitlement.service.ts` strictly for `mini`, `lite`, `basic` while preserving Trial and Personal Free as `"false"`. | Implemented in `catalog.seed.ts` and `entitlement.service.ts` with 8 dedicated unit tests. |
| `D4` | What exact HTTP paths should Estimate and Stop use? | **Confirmed (`Option A`):** `GET /api/v1/meetings/:id/recordings/estimate` and `POST /api/v1/meetings/:id/recordings/:recordingId/stop` (verifying `:recordingId` belongs to `:id`, safe repeated stop). | Implemented verbatim in `recording.routes.ts`, `recording.service.ts`, and Postman collection. |
| `D5` | How should `meetings.recording_ready` and host notifications be dispatched? | **Confirmed (`Option A`):** Emit `meetings.recording_ready` inside save TX (preserve required fields + optional `recordingId`, `fileId`, `sizeBytes`, URL `${FRONTEND_URL}/recordings/${recordingId}`) and dispatch host `email` + `in_app` via `notify()` post-commit with `dedupeKey: recording-ready:${recordingId}` in isolated `try/catch`; do not add a separate outbox listener. | Implemented verbatim in `recording.service.ts`, `events.ts`, `meetings.events.ts`, and `platform.seed.ts`. |
| `D6` | Who may list and view recordings, and what account statuses apply? | **Confirmed (`Option B`):** Host views own recordings; tenant `owner`/`admin` views all hosts' recordings within own tenant (never cross-tenant); ordinary members cannot view other hosts' recordings (`404`). Read endpoints use `requireStatus("read-only")` (allows `restricted` per role; denies `suspended`/`cancelled`) and do not require `recording.enabled`. Start/Stop remain strictly host/co-host (`403`). | Implemented in `recording.routes.ts`, `recording.service.ts`, `recording.repository.ts`, and fully covered in unit + route authorization matrix tests. |
| `D7` | How should `stopped_no_space` and `FR-REC-05` low-space warning be handled? | **Confirmed (`Option A`):** Support `stopped_no_space` enum + webhook + over-quota-safe partial save + immutable terminal state protection; explicitly defer live runtime monitoring / 10-min warning (`FR-REC-05`) to real SFU integration (no speculative timer). | Implemented in migration, webhook, and `handleRecordingFinishedJob`; `FR-REC-05` documented as deferred. |
| Branch | Target feature branch name and base | **Confirmed:** `feat/meetings-cloud-recordings` from freshly fetched `origin/main` (`8b75f52d0f94eecacefc615ca306fe13a937ea56`). | Created cleanly in Stage 2 after explicit user authorization. |

---

## 14. Problems Encountered & Resolutions

1. **TypeScript `req.validated` and `exactOptionalPropertyTypes` compile errors**
   - *What:* Initial `tsc --noEmit` reported 3 errors: `req.validated` does not exist on Express `Request` (`recording.controller.ts:60`), and `fileId?: string` mismatched `exactOptionalPropertyTypes: true` (`recording.service.ts:978,1022`).
   - *How/When Discovered:* First Stage 2 `npm run typecheck` run.
   - *Root Cause:* `src/core/http/validate.ts` mutates `req.query` directly rather than attaching `req.validated`, and `tsconfig.json` enables `exactOptionalPropertyTypes: true`.
   - *Solution:* Cast `req.query as unknown as ListRecordingsQuery` in `recording.controller.ts` and widened optional return property to `fileId?: string | undefined` in `recording.service.ts`.
   - *Affected Files:* `src/modules/meetings/recordings/recording.controller.ts`, `src/modules/meetings/recordings/recording.service.ts`.
   - *Verification:* `npm run typecheck` and `npm run build` passed with `0` errors.

2. **Jest ESM invocation failure when invoked via `npx jest`**
   - *What:* Running `npx jest` directly failed with `SyntaxError: Cannot use import statement outside a module` in `tests/setup/jest-env.ts`.
   - *How/When Discovered:* Initial Jest verification run in Stage 2.
   - *Root Cause:* The repository runs Jest in ESM mode via `node --experimental-vm-modules node_modules/jest/bin/jest.js` (configured in `package.json`'s `test` script).
   - *Solution:* Executed all Jest suites via `npm test -- <paths>`.
   - *Affected Files:* None (command invocation only).
   - *Verification:* All 11 targeted suites executed cleanly (151/151 passed).

3. **`LocalObjectStorage` import mismatch in `recording.service.test.ts`**
   - *What:* `recording.service.test.ts` failed to load with `SyntaxError: The requested module '.../local.storage.js' does not provide an export named 'LocalObjectStorage'`.
   - *How/When Discovered:* First Jest run of `recording.service.test.ts`.
   - *Root Cause:* `src/integrations/object-storage/local.storage.ts` exports a factory function `createLocalStorage(baseDir)` returning `ObjectStorageWithTransfer`, not a class named `LocalObjectStorage`.
   - *Solution:* Updated `recording.service.test.ts` to import and invoke `createLocalStorage(tmpDir)`.
   - *Affected Files:* `src/modules/meetings/recordings/recording.service.test.ts`.
   - *Verification:* `recording.service.test.ts` passed completely.

4. **`PlanRepository.findById` `bigintToPiasters` throw in new `entitlement.service.test.ts` mocks**
   - *What:* 7 new D3-A tests in `entitlement.service.test.ts` failed with `AppError: An internal server error occurred` inside `bigintToPiasters`.
   - *How/When Discovered:* First Jest run of `entitlement.service.test.ts`.
   - *Root Cause:* `makeTxWithPlan(planCode)` omitted `priceMonthlyPiasters` / `priceYearlyPiasters` (`BigInt`), which `PlanRepository.findById` converts via `bigintToPiasters`.
   - *Solution:* Added full Plan fixture fields (`nameAr`, `nameEn`, `priceMonthlyPiasters: 6000n`, `priceYearlyPiasters: 60000n`, `isPublic: true`, `sortOrder: 1`) to `makeTxWithPlan`.
   - *Affected Files:* `src/modules/billing/entitlements/entitlement.service.test.ts`.
   - *Verification:* `entitlement.service.test.ts` passed 100%.

5. **`AppError` HTTP status property assertion (`status` vs `httpStatus`) in `recording.service.test.ts`**
   - *What:* 8 error assertions in `recording.service.test.ts` failed because `AppError` exposes `httpStatus`, not `status`.
   - *How/When Discovered:* Second Jest run of `recording.service.test.ts`.
   - *Root Cause:* Checked `src/core/errors/app-error.ts` and confirmed `public readonly httpStatus: number`.
   - *Solution:* Replaced `status:` with `httpStatus:` in `.rejects.toMatchObject(...)` assertions in `recording.service.test.ts`.
   - *Affected Files:* `src/modules/meetings/recordings/recording.service.test.ts`.
   - *Verification:* All 11/11 suites (151/151 tests) passed.

6. **Postman Start Recording test script response path (`json.id` vs `json.data.id`)**
   - *What:* Initial Postman test script checked `json?.data?.id`, whereas `startRecordingController` returns the DTO directly at top-level (`json.id`).
   - *How/When Discovered:* Self-review against `recording.controller.ts` during Postman verification.
   - *Root Cause:* Controller returns `res.status(201).json(result)` directly (no `.data` envelope).
   - *Solution:* Updated Postman script to read `json?.id` and re-validated JSON.
   - *Affected Files:* `docs/postman/Mail-Real all team.postman.json`.
   - *Verification:* Verified against `recording.controller.ts` and `JSON.parse`.

---

## 15. Decisions & Changes History

1. **Stage 1 Initial Plan:** Drafted `AGENT/features/meetings-recordings/IMPLEMENTATION_PLAN.md` identifying 7 open decisions (`D1`–`D7`) and required guardrails.
2. **Stage 1 Finalization (User Confirmed `D1`–`D7`):**
   - `D1`: Selected Option A (`recordings.bytes_per_minute = 10,485,760` configurable setting + safe fallback + Desktop HTML conservatism note) over hardcoded constant.
   - `D2`: Selected Option A (Drive pool only, excluding `drive_user_limits`) over imposing personal user limits.
   - `D3`: Selected Option A (catalog seed `meetings_host` + `recording.max_minutes` + `entitlement.service.ts` coupling strictly for `mini`/`lite`/`basic`) over seed-only fix (which wouldn't cover admin overrides).
   - `D4`: Selected Option A (`GET .../estimate`, `POST .../:recordingId/stop`) over implicit stop without `:recordingId`.
   - `D5`: Selected Option A (emit `meetings.recording_ready` in TX + direct post-commit `notify()` with `dedupeKey`) over introducing a separate outbox notification listener.
   - `D6`: Selected Option B (Host + Tenant Owner/Admin read scope behind `requireStatus("read-only")`, no `recording.enabled` required) over Option A (host-only read scope).
   - `D7`: Selected Option A (`stopped_no_space` support + explicit `FR-REC-05` deferral) over Option B (speculative delayed 10-minute warning timer).
3. **Stage 1 Approval & Stage 2 Authorization:** User explicitly approved Stage 1, confirmed branch `feat/meetings-cloud-recordings` from `origin/main`, and authorized Stage 2 with explicit Guardrails 1–3.

---

## 16. All Changes & Modifications History

### 1. Code Changes
- **Meetings Recordings Module:** Implemented schemas, parameterized raw-SQL repository, service, controller, and routes in `src/modules/meetings/recordings/` — *Why:* Core recording lifecycle, estimation, search, and worker handlers — *Status:* `implemented` — *Verification:* `typecheck`, `lint`, `build`, `check:circular`, `recording.service.test.ts`, `recording.routes.test.ts` all PASSED.
- **Meetings Lifecycle & Worker Integration:** Updated `meetings.events.ts`, `meetings.router.ts`, `media-server.webhook.ts`, `participants/participant.service.ts`, `meetings.jobs.ts`, `meetings.sweeper.ts`, `meetings/index.ts`, `src/apps/worker.ts` — *Why:* Mount routes, handle webhooks, register `QUEUE_NAMES.RECORDINGS`, and auto-stop recordings on meeting end/sweep — *Status:* `implemented` — *Verification:* `typecheck`, `build`, `meetings.jobs.test.ts`, `participant.service.test.ts`, `recording.routes.test.ts` PASSED.
- **Media Server Adapter:** Extended `media-server.interface.ts` and `fake.media-server.ts` — *Why:* Add recording start/stop/artifact contract and webhook normalization — *Status:* `implemented` — *Verification:* `media-server.test.ts` PASSED.
- **Storage, Identity, Billing, Platform & Core:** Updated `storage/{index.ts,pools/drive-pool.ts,drive/recordings.service.ts}`, `identity/identity.public.ts`, `billing/entitlements/entitlement.service.ts`, `platform/settings/setting.schemas.ts`, `core/db/tenant-scope.ts`, `core/errors/*`, `core/events/events.ts` — *Why:* Over-quota-safe Drive save, retention days lookup, D3-A entitlement coupling, D1-A setting validation, global model listing, localized error codes, and extended event type — *Status:* `implemented` — *Verification:* `entitlement.service.test.ts`, `recordings.service.test.ts`, `schema-localization.test.ts` PASSED.

### 2. Database-Related Changes
- **Prisma Schema & Migration SQL:** Updated `prisma/schema/{meetings,identity,storage}.prisma` and created `prisma/migrations/20261214120000_meetings_recordings/migration.sql` — *Why:* Persist `recordings` table with hand-written CHECKs, `VIRTUAL` single-active unique index, `ON DELETE SET NULL`, and `meeting_participants` FULLTEXT ngram index — *Status:* `prepared not applied` — *Verification:* `npx prisma validate` PASSED; real MySQL deployment deferred to Pre-PR Verification Gate.
- **Seed Sources:** Updated `prisma/seed/{catalog.seed.ts,platform.seed.ts}` — *Why:* Seed `meetings_host` `recording.enabled`, `recording.max_minutes`, `recordings.bytes_per_minute`, and bilingual `recording.ready` templates — *Status:* `prepared not applied` — *Verification:* `seed.test.ts` and `platform.seed.test.ts` PASSED; live DB seeding deferred to Pre-PR Verification Gate.

### 3. Implementation Plan Changes
- Finalized `AGENT/features/meetings-recordings/IMPLEMENTATION_PLAN.md` in Stage 1 to record confirmed decisions `D1-A`..`D7-A`, D6-B authorization matrix, branch name `feat/meetings-cloud-recordings`, and Guardrails 1–3 — *Status:* `implemented` — *Verification:* Approved by user before Stage 2.

### 4. Documentation Changes
- Updated `prisma/README.md` (§33), `docs/postman/Mail-Real all team.postman.json` (`04 - Cloud Recordings` + webhook examples), 7 `AGENT/project-context/*.md` files, `AGENT/PR/meetings-recordings.md`, `AGENT/features/meetings-recordings/IMPLEMENTATION_REPORT.md`, and `AGENT/features/meetings-recordings/HANDOFF.md` — *Why:* Keep schema invariants, API collection, architecture context, PR draft, and continuity docs synchronized — *Status:* `implemented` — *Verification:* `JSON.parse` validated Postman JSON; cross-checked against `git diff --stat`.

### 5. Test Changes
- Added `recording.routes.test.ts`; filled `recording.service.test.ts`; extended `entitlement.service.test.ts`, `media-server.test.ts`, `recordings.service.test.ts`, `seed.test.ts`, `platform.seed.test.ts`; updated `tests/setup/{jest-env.ts,test-db.ts}` — *Why:* Cover every BRD acceptance criterion, D1–D7 decision, Guardrails 1–2, and D6-B matrix — *Status:* `implemented` — *Verification:* 11/11 targeted Jest suites (151/151 tests) PASSED.

### 6. Configuration and Dependency Changes
- No npm packages added or removed (`package.json` and `package-lock.json` untouched). No new environment variables added. Registered platform setting `recordings.bytes_per_minute` (`positiveInteger`) in `setting.schemas.ts` — *Status:* `implemented` — *Verification:* `typecheck`, `lint`, `build`, `platform.seed.test.ts` PASSED.

### 7. Reverted or Abandoned Changes
- Reverted/replaced 3 test-code defects during Stage 2 iteration (`LocalObjectStorage` → `createLocalStorage`, incomplete `makeTxWithPlan` plan mock → full Plan fields with `BigInt` prices, `status` → `httpStatus` on `AppError` assertions) and fixed Postman script (`json.data.id` → `json.id`) — *Status:* `reverted/fixed` — *Verification:* Re-verified with green test & JSON runs.

### 8. Other Modifications
- Created Git branch `feat/meetings-cloud-recordings` from freshly fetched `origin/main` (`8b75f52d0f94eecacefc615ca306fe13a937ea56`), leaving pre-existing stashes `stash@{0}`..`stash@{10}` and unrelated `AGENT/features/meeting/IMPLEMENTATION_REPORT.md` completely untouched — *Status:* `implemented` — *Verification:* Confirmed via `git status --short --branch` and `git diff --stat`.

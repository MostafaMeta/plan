# Task Handoff — Meetings Cloud Recordings

**Last Updated:** 2026-12-09T12:25:00+02:00
**Current Status:** Awaiting Approval
**Current Workflow:** Stage 1
**Last Updated By:** Current task agent

## 1. Task Objective
- Implement server-side (cloud) meeting recordings (`FR-REC-01`..`FR-REC-04`, `FR-REC-06`..`FR-REC-10`, `FR-REC-12`, `BR-11`, `BR-23`, `FR-MQ-13`, `D-08`, `FR-PER-26`, `UC-03`, `§14.3`, `§25`–`§28`, `Schema_Lessons` meetings/storage, `Architecture §10`–`§15` & `§20`, Desktop screens `4.3`, `5.3`, `5.4`, email `12.16`; `FR-REC-05` explicitly deferred to real SFU integration per confirmed D7-A).
- Authoritative plan: `AGENT/features/meetings-recordings/IMPLEMENTATION_PLAN.md`.
- Requested feature branch (not yet created): `feat/meetings-cloud-recordings` from freshly verified `origin/main`.

## 2. Current State
- Stage 1 review & discovery complete; all seven decisions (**D1–D7**) are confirmed and reflected consistently in `IMPLEMENTATION_PLAN.md` and `HANDOFF.md`.
- No application code, Prisma schemas, migrations, seeds, tests, Postman files, or Git branches have been created or modified.
- Last completed step: Finalized `AGENT/features/meetings-recordings/IMPLEMENTATION_PLAN.md` and `AGENT/features/meetings-recordings/HANDOFF.md` with confirmed D1–D7 decisions and requested branch name `feat/meetings-cloud-recordings`, and stopped for explicit Stage 1 approval.
- Current approval boundary: Hard stop at Stage 1 (confirming D1–D7 and naming the branch does **not** authorize branch creation or Stage 2 execution).

## 3. Completed Work
- Reviewed `AGENT/TASK_INSTRUCTIONS.md`, `AGENTS.md`, `.agents/skills/start-task/SKILL.md`, `AGENT/project-context/*`, `AGENT/foundation/` (`Mail_Real_BRD_v1.8.docx`, `schema_lessons.txt`, `architecture.txt`, `MailReal-Desktop-Complete.html`), `prisma/schema/{meetings,storage,identity}.prisma`, `prisma/README.md`, `prisma/seed/{catalog,platform}.seed.ts`, and actual source code across `src/modules/meetings/`, `src/modules/storage/`, `src/modules/billing/entitlements/`, `src/modules/identity/`, `src/modules/platform/`, `src/integrations/{media-server,object-storage}/`, `src/core/`, and `src/apps/{api,worker}.ts`.
- Verified Desktop HTML reference (`50:12`, `600 MB` in Screen `5.4` / Email `12.16`) against D1 default (`10,485,760` bytes/min), verified Meetings module Owner/Admin read convention (`canSeeAll = role === "owner" || role === "admin"` in `meeting.service.ts`) and `BR-24` boundary against D6-B, and verified `notify()`/`notification.jobs.ts` best-effort/at-least-once delivery semantics against D5-A.
- Finalized `AGENT/features/meetings-recordings/IMPLEMENTATION_PLAN.md` (all 14 mandatory sections, zero unresolved decisions) and updated `AGENT/features/meetings-recordings/HANDOFF.md`.

## 4. Remaining Work
- Obtain explicit Stage 1 approval from the user authorizing branch creation and Stage 2 implementation.
- Fetch `origin/main` and create `feat/meetings-cloud-recordings` from freshly verified `origin/main`.
- Execute Stage 2 implementation, offline tests/checks, Postman update, `AGENT/PR/meetings-recordings.md`, `IMPLEMENTATION_REPORT.md`, and project-context updates.
- Separately approved Pre-PR Verification Gate (for `prisma migrate deploy`, `prisma generate`, `db:seed`, and real MySQL/Redis integration verification) and Stage 3 (commit & push).
- **Explicitly deferred (out of scope):** `FR-REC-05` live runtime low-space monitoring and guaranteed 10-minute warning (real SFU integration), `recording-shares` (`FR-REC-13..20`, `FR-VWR-*`), retention purge sweeper, real SFU adapter, and `FR-REC-11` transcription.

## 5. Decisions and Questions
- **Confirmed user decisions:**
  - **D1 (Option A):** Configurable `platform_settings` key `recordings.bytes_per_minute` (default `10,485,760` bytes = 10 MiB/min) with defensive validation and constant fallback on missing/zero/negative/malformed values. Estimate is an approximation; Desktop mock conservatism note (`600 MB / 50:12 ≈ 11.4–11.95 MiB/min` vs `10 MiB/min`) recorded without altering the confirmed default.
  - **D2 (Option A):** Exclude `drive_user_limits` from pre-start estimate and start authorization; compute strictly from `storage.get(tenantId, "drive").freeBytes` (consistent with `drive-user-limit.ts` Decision 1B).
  - **D3 (Option A):** Add `"recording.enabled": "true"` to `meetings_host` add-on, seed `"recording.max_minutes": "240"` on paid plans (`"0"` on `personal_free`), and update `entitlement.service.ts` so `mini`, `lite`, and `basic` resolve `recording.enabled = "true"` whenever effective `meetings.enabled` resolves to `"true"` (including admin overrides, unless explicitly overridden to `"false"`). Preserve Trial and Personal Free (`false`); do not broaden to unrelated plans/account types.
  - **D4 (Option A):** Exact paths `GET /api/v1/meetings/:id/recordings/estimate` and `POST /api/v1/meetings/:id/recordings/:recordingId/stop` (verifying `:recordingId` belongs to `:id`, preserving idempotent repeated stop and concurrency guards).
  - **D5 (Option A):** Emit `meetings.recording_ready` inside the save TX preserving existing required fields (`recordingUrl: ${FRONTEND_URL}/recordings/${recordingId}`) + optional `recordingId`, `fileId`, `sizeBytes`; dispatch host `email` + `in_app` notifications post-commit directly via `notify()` with `dedupeKey: recording-ready:${recordingId}`; no separate outbox listener. Failures never roll back committed recording or double-charge storage; documented honestly as best-effort / at-least-once.
  - **D6 (Option B):** On `GET /api/v1/recordings` and `GET /api/v1/recordings/:id`, Host reads own recordings, tenant `owner`/`admin` reads all hosts' recordings within their own tenant (never platform-wide; cross-tenant → `404`), and ordinary members cannot read another host's recordings (`404` on detail, excluded from list). Start/Stop remain strictly host/co-host only (`FR-REC-02`). Read routes sit behind `requireStatus("read-only")` (`restricted` permitted per role; `suspended`/`cancelled` denied) and do not require `recording.enabled`.
  - **D7 (Option A):** Support `stopped_no_space` in DB enum and media server webhook (`recording_finished` with `stoppedReason: "no_space"` / `recording_stopped_no_space`), saving partial recordings via the same over-quota-safe Drive path and protecting `ready`/`stopped_no_space` as immutable terminal states against duplicate/late callbacks. Defer `FR-REC-05` live runtime low-space monitoring and 10-minute warning to real SFU integration (no speculative delayed timer job).
- **Rejected proposals:**
  - D1 Option B (hardcoded constant only)
  - D2 Option B (capping estimate by `drive_user_limits`)
  - D3 Option B (seed-only without `entitlement.service.ts` derivation)
  - D4 Option B (`POST /api/v1/meetings/:id/recordings/stop` without `:recordingId`)
  - D5 Option B (dispatching host notifications via a separate outbox listener)
  - D6 Option A (host-only read access excluding tenant Owner/Admin)
  - D7 Option B (speculative pre-calculated delayed 10-minute warning timer)
- **Pending questions:** None.
- **Plan revisions:** Rev 2 (2026-12-09) — replaced unresolved D1–D7 table with confirmed D1–D7 decisions, updated D6 authorization matrix & test strategy to Option B, added D1 Desktop mock conservatism analysis, documented D5 best-effort/at-least-once notification delivery semantics, added `BR-24` metadata-vs-playback boundary note, tightened D3 resolver scope and D7 `stopped_no_space` terminal-status protection, and recorded requested branch `feat/meetings-cloud-recordings`.

## 6. Approvals and Restrictions
- **Explicitly approved:** Stage 1 review and plan finalization only.
- **Unauthorized (strictly prohibited until explicit user approval):** Creating or switching to `feat/meetings-cloud-recordings`, Stage 2 implementation, modifying code/tests/Prisma schemas/migrations/seeds/Postman/package files, Prisma generation/migrations/seeds/DB commands, Pre-PR Verification Gate, Stage 3 Git commit/push, Stage 4 HTTP E2E testing.

## 7. Git State
- **Current branch:** `feat/platform-content` *(unchanged; `feat/meetings-cloud-recordings` NOT created or switched)*
- **HEAD commit:** `e056b67` (`chore(platform-content): merge latest origin/main`)
- **`origin/main`:** `4352424` (`Merge pull request #81 from metasoftware-2030/feat/monitoring-alerts-infrastructure`)
- **Working-tree status:** Clean (`AGENT/` is gitignored; no tracked files modified, no stashes altered).
- **Stage 1 files updated:** `AGENT/features/meetings-recordings/IMPLEMENTATION_PLAN.md`, `AGENT/features/meetings-recordings/HANDOFF.md`.
- **Committed / pushed:** No.

## 8. Verification Results
- Verified `git status --short --branch`, `HEAD` (`e056b67`), and `origin/main` (`4352424`).
- No build, test, migration, seed, or Prisma generation commands executed during Stage 1.

## 9. Blockers and Risks
- `src/modules/storage/drive/recordings.service.ts#createFileInUserFolder` currently rejects full Drive pools (`409 DRIVE_POOL_FULL`) and runs in its own transaction; Stage 2 must add an atomic over-quota-safe transactional helper (`createRecordingFileInTx`) to satisfy `UC-03` ("nothing recorded may be lost") and `BR-11` (single-charge idempotency).
- `prisma/seed/catalog.seed.ts` currently blocks Mini/Lite/Basic recording (`meetings_host` lacks `recording.enabled: "true"`) and omits `recording.max_minutes`.
- **D1 calibration risk:** Desktop UI mock (`600 MB` / `50:12` ≈ `11.4–11.95 MiB/min`) is slightly above the confirmed `10 MiB/min` (`10,485,760` bytes/min) default; mitigated by over-quota-safe saving and configurable `recordings.bytes_per_minute` setting.
- **D5 notification delivery risk:** Post-commit `notify()` is best-effort / at-least-once (crash between commit and `notify()` or exhausted retries can miss an email); documented transparently rather than over-claimed.
- **D6 / `BR-24` future boundary:** Metadata read access for Owner/Admin does not expose playback/download; future `recording-shares` playback/download endpoints must separately verify `BR-24` for Owner/Admin access.
- Current checkout is `feat/platform-content` (2 commits ahead of `origin/main`); when Stage 2 is explicitly approved, fetch `origin/main` and branch `feat/meetings-cloud-recordings` from freshly verified `origin/main` while preserving the Stage 1 plan/handoff files safely.

## 10. Next Permitted Action
- Wait for the user's **explicit Stage 1 approval** authorizing creation of `feat/meetings-cloud-recordings` from freshly fetched `origin/main` and execution of Stage 2 implementation.
- Requires explicit user approval before any branch creation, code edit, schema/migration/seed edit, or command execution.

## 11. Evidence and References
- `AGENT/features/meetings-recordings/IMPLEMENTATION_PLAN.md`
- Verified codebase files: `src/modules/meetings/*` (including `meeting.service.ts` lines 449–450 & 478–479 `canSeeAll`), `src/modules/storage/drive/recordings.service.ts`, `src/modules/storage/pools/{drive-pool,drive-user-limit,pool.service}.ts`, `src/modules/platform/notifications/{notification.service,notification.jobs}.ts`, `src/integrations/media-server/*`, `src/core/queue/queues.ts`, `src/core/events/events.ts`, `src/apps/worker.ts`, `prisma/schema/{meetings,storage,identity}.prisma`, `prisma/seed/{catalog,platform}.seed.ts`, `AGENT/foundation/{Mail_Real_BRD_v1.8.docx,MailReal-Desktop-Complete.html,schema_lessons.txt}`.

## 12. Handoff Notes
- Do not modify `AGENT/features/meeting/IMPLEMENTATION_REPORT.md` (belongs to the earlier Attendance/Credit/Quality task).
- Remember that `seedCatalog()` uses `update: {}` (verified by `prisma/seed/seed.test.ts`); keep all upserts create-if-missing.
- Remember Stage 2 offline typecheck/tests rely on parameterized `Prisma.sql` in `recording.repository.ts` so `prisma generate` is not required before the Pre-PR Verification Gate.
- `FR-REC-05` (live runtime low-space monitoring and 10-minute warning) is intentionally deferred per D7-A; do not add a speculative delayed 10-minute warning job.

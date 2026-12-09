# Task Handoff — Meetings Cloud Recordings

**Last Updated:** 2026-12-09T13:26:00+02:00
**Current Status:** Completed (Stage 2 Complete — Awaiting Pre-PR Verification Gate or Stage 3 Approval)
**Current Workflow:** Stage 2
**Last Updated By:** Current task agent

## 1. Task Objective
- Implement the complete **Meetings Cloud Recordings** backend lifecycle across `src/modules/meetings/recordings/`, `src/integrations/media-server/`, `src/modules/storage/`, `src/modules/billing/entitlements/`, `src/modules/identity/`, `src/modules/platform/`, `src/apps/worker.ts`, and Prisma schema/migration/seed sources.
- Authoritative requirements & docs:
  - `Mail_Real_BRD_v1.8` (§10, FR-REC-01..FR-REC-09, BR-11, BR-23, FR-MQ-13, D-08, §14.3, §25, §26, §27, §28, FR-PER-26, UC-03 steps 1–5 & acceptance)
  - `Mail_Real_Schema_Lessons`, `Schema_Guides/Schema_meetings`, `Schema_Guides/Schema_storage`
  - `Mail_Real_Backend_Architecture` (§10, §11, §12, §13, §14, §15, §20)
  - `MailReal-Desktop.html` (screens 4.3, 5.3, 5.4; Email 12.16)
  - `AGENT/features/meetings-recordings/IMPLEMENTATION_PLAN.md` (explicitly approved)

## 2. Current State
- **Implementation State:** All Stage 2 source code, Prisma schema/migration/seed sources (prepared only, not applied), unit/route tests, Postman collection updates, `prisma/README.md` §33, `AGENT/project-context/*` updates, `AGENT/PR/meetings-recordings.md`, and `AGENT/features/meetings-recordings/IMPLEMENTATION_REPORT.md` are complete.
- **Verification State:** All offline checks passed (`npx prisma validate`, `npm run check:circular`, `npm run typecheck`, `npm run lint`, `npm run build`, `JSON.parse` on Postman collection, and 11/11 targeted Jest suites with 151/151 tests passing).
- **Last Completed Step:** Stage 2 final verification and documentation deliverables.
- **Current Stage & Approval Boundary:** Stopped at the end of Stage 2. No Git commit/push, no `prisma migrate*`, no `prisma generate`, no `npm run db:seed`, and no live MySQL/Redis tests were executed.

## 3. Completed Work
- **Git Branch Setup:** Created `feat/meetings-cloud-recordings` cleanly from freshly fetched `origin/main` (`8b75f52d0f94eecacefc615ca306fe13a937ea56`). All pre-existing stashes (`stash@{0}`..`stash@{10}`) and unrelated `AGENT/features/meeting/IMPLEMENTATION_REPORT.md` remain untouched.
- **Database Sources (Prepared Only — NOT Applied):**
  - `prisma/schema/{meetings,identity,storage}.prisma` (`RecordingStatus`, `Recording`, relations).
  - `prisma/migrations/20261214120000_meetings_recordings/migration.sql` (hand-written CHECKs, `VIRTUAL` `active_meeting_id` UNIQUE index, `file_id ON DELETE SET NULL`, `meeting_participants` `FULLTEXT ... WITH PARSER ngram`).
  - `prisma/README.md` §33; `prisma/seed/{catalog.seed.ts,platform.seed.ts}`.
- **Application & Integration Code:**
  - `src/modules/meetings/recordings/{recording.schemas.ts,recording.repository.ts,recording.service.ts,recording.controller.ts,recording.routes.ts}` implementing `D1-A`..`D7-A` and Guardrails 1–3.
  - `src/modules/meetings/{index.ts,meetings.events.ts,meetings.router.ts,media-server.webhook.ts,meetings.jobs.ts,meetings.sweeper.ts,participants/participant.service.ts}` and `src/apps/worker.ts` (`QUEUE_NAMES.RECORDINGS`).
  - `src/integrations/media-server/{media-server.interface.ts,fake.media-server.ts}`.
  - `src/modules/storage/{index.ts,pools/drive-pool.ts,drive/recordings.service.ts}`, `src/modules/identity/identity.public.ts`, `src/modules/billing/entitlements/entitlement.service.ts`, `src/modules/platform/settings/setting.schemas.ts`, `src/core/db/tenant-scope.ts`, `src/core/errors/*`, `src/core/events/events.ts`.
- **Tests & Docs:**
  - `recording.service.test.ts`, `recording.routes.test.ts`, `entitlement.service.test.ts`, `media-server.test.ts`, `recordings.service.test.ts`, `seed.test.ts`, `platform.seed.test.ts`, `tests/setup/{jest-env.ts,test-db.ts}`.
  - `docs/postman/Mail-Real all team.postman.json` (validated JSON), 7 `AGENT/project-context/*.md` files, `AGENT/PR/meetings-recordings.md`, `AGENT/features/meetings-recordings/IMPLEMENTATION_REPORT.md`.

## 4. Remaining Work
- **Pre-PR Verification Gate (Optional — Requires Separate Explicit Approval):** Run `npx prisma migrate deploy`, `npx prisma generate`, `npm run db:seed`, and real MySQL/Redis integration tests against a confirmed non-production target.
- **Stage 3 Git Publish (Requires Explicit Approval + Exact Commit Message):** Stage explicit paths, commit, and push `feat/meetings-cloud-recordings` to `origin`.
- **Stage 4 Optional HTTP E2E (Requires Separate Explicit Approval):** Live API + Worker E2E against a confirmed non-production target.
- **Deferred Future Work:** Real SFU adapter (`Architecture §20`), live runtime low-space monitoring & 10-minute warning (`FR-REC-05`, deferred under `D7-A`), and scheduled retention purge job for expired `retain_until`.

## 5. Decisions and Questions
- **Confirmed User Decisions (All Implemented Verbatim):**
  - `D1-A`: Configurable `recordings.bytes_per_minute` (default `10,485,760`, positive integer validation + safe fallback; Desktop HTML `600 MB / 50:12` conservatism note documented).
  - `D2-A`: Drive-pool-only estimation (`storage.get(tenantId, "drive").freeBytes`), excluding `drive_user_limits`.
  - `D3-A`: `meetings_host` grants `"recording.enabled": "true"`, paid plans seed `"recording.max_minutes": "240"` (`"0"` on `personal_free`), and `entitlement.service.ts` couples `recording.enabled = meetings.enabled` strictly for `mini`, `lite`, `basic` while preserving Trial & Personal Free as `"false"`.
  - `D4-A`: Exact routes `GET /api/v1/meetings/:id/recordings/estimate` and `POST /api/v1/meetings/:id/recordings/:recordingId/stop`.
  - `D5-A`: Emit `meetings.recording_ready` inside save TX (preserving required fields + optional `recordingId`, `fileId`, `sizeBytes`, non-expiring `${FRONTEND_URL}/recordings/${recordingId}`) and dispatch host `email` + `in_app` via `notify()` post-commit with `dedupeKey: recording-ready:${recordingId}` in isolated `try/catch`.
  - `D6-B`: Host views own recordings; tenant `owner`/`admin` views all hosts' recordings in own tenant only; ordinary members/co-hosts cannot view another host's recording (`404`); cross-tenant returns `404`; read endpoints use `requireStatus("read-only")` and do not require `recording.enabled`.
  - `D7-A`: Support `stopped_no_space` enum, webhook, over-quota-safe partial save, and immutable terminal states; defer `FR-REC-05` live warning to real SFU integration.
- **Rejected Proposals:** Hardcoded bitrate (`D1-B`), personal user limit check (`D2-B`), host-only read scope (`D6-A`), speculative 10-min delayed warning timer (`D7-B`).
- **Pending Questions:** None.

## 6. Approvals and Restrictions
- **Explicitly Approved & Completed:** Stage 1 plan (`D1`–`D7`), branch creation `feat/meetings-cloud-recordings` from `origin/main`, and Stage 2 implementation + offline verification + documentation deliverables.
- **Operations Still Requiring Explicit Separate Approval:**
  - **Pre-PR Verification Gate:** `prisma migrate deploy`, `prisma generate`, `npm run db:seed`, `npm run test:integration:real` (requires explicit target DB/Redis confirmation and cleanup scope; never production).
  - **Stage 3 Git Publish:** `git add`, `git commit` (with user-specified exact commit message), and `git push -u origin feat/meetings-cloud-recordings` (never merge to `main`, never open/merge PR, never force-push).
  - **Stage 4 Live HTTP E2E:** Requires separate approval confirming non-production DB/Redis, worker scope, and cleanup.
- **Task-Specific Restrictions Preserved:** Did not touch `AGENT/features/meeting/IMPLEMENTATION_REPORT.md`, did not touch `stash@{0}`..`stash@{10}`, did not add npm dependencies.

## 7. Git State
- **Current Branch:** `feat/meetings-cloud-recordings` (tracking `origin/main`)
- **HEAD Commit:** `8b75f52d0f94eecacefc615ca306fe13a937ea56` (`origin/main`)
- **Working-Tree Status:** Uncommitted Stage 2 changes: **41 modified tracked files**, **2 untracked tracked-scope paths** (`prisma/migrations/20261214120000_meetings_recordings/`, `src/modules/meetings/recordings/recording.routes.test.ts`), plus gitignored docs under `AGENT/`.
- **Stashes:** Pre-existing `stash@{0}`..`stash@{10}` preserved untouched.
- **Commit/Push Status:** Nothing staged, committed, or pushed.

## 8. Verification Results
- **Passed (Offline):**
  - `npx prisma validate` — PASSED (`The schemas at prisma\schema are valid`)
  - `npm run check:circular` — PASSED (`0` cycles across `999` files)
  - `npm run typecheck` — PASSED (`0` errors)
  - `npm run lint` — PASSED (`0` errors; `10` pre-existing `no-console` warnings in untouched `tools/staff-bootstrap.ts`)
  - `npm run build` — PASSED (exit code `0`)
  - `JSON.parse` on `docs/postman/Mail-Real all team.postman.json` — PASSED (`VALID JSON, folders: 47`)
  - Targeted Jest (`npm test -- ...`, 11 suites) — PASSED (**11/11 suites, 151/151 tests, 0 failed, 0 skipped**)
- **Not Executed / Blocked in Stage 2:** `prisma migrate deploy`, `prisma generate`, `npm run db:seed`, `npm run test:integration:real`, Stage 4 HTTP E2E.

## 9. Blockers and Risks
- **Unverified Live DB/Redis Behavior:** Real MySQL `CHECK`s, `VIRTUAL` unique index `recordings_one_active_per_meeting_uq`, `FULLTEXT ... WITH PARSER ngram` matching/plans, InnoDB lock order (`L2 storage_pools` → `recordings`), and BullMQ delayed jobs await Pre-PR Verification Gate.
- **Real SFU Missing (`Architecture §20`):** Only `FakeMediaServer` is implemented; real SFU capture, streaming upload, and `FR-REC-05` live low-space warnings remain future work.
- **Bitrate Conservatism (`D1-A`):** Default `10 MiB/min` is slightly below Desktop HTML screen 5.4 (`~600 MB / 50:12` ≈ `11.95 MB/min`); configurable via `recordings.bytes_per_minute`.
- **Existing Seeded Tenants:** Existing Mini/Lite/Basic tenants with active meetings require `entitlementService.resolve()` after deploy/seed to populate `recording.enabled = "true"`.

## 10. Next Permitted Action
- Wait for explicit user instruction choosing one of:
  1. **Pre-PR Verification Gate** (explicitly approving non-production DB/Redis target, exact Prisma/seed/test commands, and cleanup scope), **or**
  2. **Stage 3 Git Publish** (explicitly approving commit & push to `feat/meetings-cloud-recordings` with the exact commit message).
- Explicit user approval is **mandatory** before executing either step.

## 11. Evidence and References
- Plan: `AGENT/features/meetings-recordings/IMPLEMENTATION_PLAN.md`
- Report: `AGENT/features/meetings-recordings/IMPLEMENTATION_REPORT.md`
- PR Draft: `AGENT/PR/meetings-recordings.md`
- Postman Collection: `docs/postman/Mail-Real all team.postman.json`
- Migration SQL (prepared only): `prisma/migrations/20261214120000_meetings_recordings/migration.sql`
- Static & Build Run: `task-382` (exit code `0`)
- Jest Run: `task-339` (`11/11` suites, `151/151` tests passed)

## 12. Handoff Notes
- `recording.repository.ts` deliberately uses parameterized `Prisma.sql` so offline compilation and tests succeed prior to `prisma generate`.
- Always invoke Jest via `npm test -- <paths>` (not bare `npx jest`) because this repo uses Node `--experimental-vm-modules`.
- `AGENT/` is gitignored; when staging files in Stage 3, stage explicit tracked paths only (the 41 modified files + 2 new tracked files) and verify `git diff --cached --stat`.
- Do NOT modify `AGENT/features/meeting/IMPLEMENTATION_REPORT.md` or pop/drop any existing Git stash.

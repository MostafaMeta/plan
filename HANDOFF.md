# Task Handoff — Meetings Recording Storage Limit & Phase 3 Exit E2E

**Last Updated:** 2026-12-13 16:18 +02:00
**Current Status:** Awaiting Approval
**Current Workflow:** Stage 1 (Plan Revision 4)
**Last Updated By:** Current task agent

## 1. Task Objective
- Implement live mid-recording Drive storage monitoring (`FR-REC-05`, `UC-03`, `BR-11`) with heterogeneous write-rate aggregation (`D1`), atomic episode-token Redis compare-and-delete claim/recovery (`D2`), honest room-wide low-space signaling (`D3`), 1-minute `recordings` queue schedule (`D4`), durable DB-confirmed Media Server stop execution & recovery (`D5`, `OQ-1`) with atomic per-recording DB lease ownership and one-time durable exhaustion audit/notification, conservative unsaved stopped-recording reservations with explicit staleness expiry policy (`D6`, `OQ-2`), save-job `stopped_no_space` preservation with post-purge idempotency, and the Phase 3 exit condition Jest E2E test (`§20`) under `tests/e2e/`.
- Authoritative Plan: `AGENT/features/meetings-recording-storage-limit/IMPLEMENTATION_PLAN.md` (Rev. 4)

## 2. Current State
- **Stage 1 Plan Revision 4:** Completed (plan-only documentation update; zero source/test/schema/migration/seed/Git/DB/Redis changes).
- **Last Completed Step:** Verified `MediaServerAdapter.stopRecording` contract (no 404 semantics defined), existing DB conditional lease conventions (`webhook.repository.ts`, `webhook.schemas.ts`: `claim_token` + `claimed_until`, `60s` lease / `15s` min margin), `team_alerts` durable recoverable alerting vs. log-only `alertSink`, and `setting.schemas.ts` (no existing staleness timeout setting); updated `IMPLEMENTATION_PLAN.md` (Rev. 4) and `HANDOFF.md` (Rev. 4).
- **Approval Boundary:** Stopped at Stage 1 hard gate. **Stage 2 has NOT started.** Awaiting user confirmation of remaining open parameters (`OQ-2a`, `OQ-2b`, `OQ-3`, `OQ-4`, `OQ-5`), explicit Stage 2 approval, and confirmation that `feat/viewer-accounts` has been committed, pushed, and merged into `main` with a clean working tree.

## 3. Completed Work
- Verified codebase facts (read-only):
  - Confirmed `MediaServerAdapter.stopRecording` (`media-server.interface.ts:139`) and `FakeMediaServer.stopRecording` (`fake.media-server.ts:295-309`) define **no** generic HTTP `404` confirmation contract; updated `D5` so generic `404` is treated as unresolved failure (`media_stop_confirmed_at` remains `NULL`).
  - Verified existing DB conditional lease pattern (`claim_token` + `claimed_until` against DB `NOW(3)`, `60s` lease / `15s` min remaining margin in `webhook.repository.ts` & `webhook.schemas.ts`) and designed atomic per-recording DB recovery ownership on `recordings`.
  - Verified `alertSink` is log-only while `team_alerts` (`raiseTeamAlert` + `processTeamAlertJob`) provides durable MySQL `UNIQUE(dedupe_key)` + per-channel recoverable retries (`at-least-once`), with `TeamAlertCause` ENUM currently lacking `recording_stop_exhausted` (`OQ-5`).
  - Verified `setting.schemas.ts` has no existing unsaved-reservation staleness setting and `recordings` needs an explicit stale-resolution design (`OQ-2a`, `OQ-2b`) so reservations are never silently dropped and `stopped_no_space` / `media_stop_confirmed_at` are never corrupted.
  - Corrected `D2` terminology (removed "strictly older UUID"; uses "previously observed token" / "token read before the DB snapshot") and explicitly documented the 5-step Low-space vs. Recovery CAS interleaving (intentional ≤ 1 tick delay).
- Updated `AGENT/features/meetings-recording-storage-limit/IMPLEMENTATION_PLAN.md` (Rev. 4).
- Updated `AGENT/features/meetings-recording-storage-limit/HANDOFF.md` (Rev. 4).

## 4. Remaining Work
- Stage 2 implementation (strictly blocked until remaining parameters confirmed, explicit Stage 2 approval granted, and `feat/viewer-accounts` merged into clean `main` so `feat/meetings-recording-storage-limit` can branch from `origin/main`):
  - Prepared schema/migration/README/settings updates (`recordings` stop-confirmation, recovery lease, exhaustion, and staleness columns; optional `team_alerts` ENUM cause per `OQ-5`).
  - MediaServer optional telemetry (`media-server.interface.ts`, `fake.media-server.ts`).
  - Outbox events (`meetings.recording_stop_requested`, `meetings.recording_stop_exhausted`), repository, service, worker/sweeper/schedule wiring.
  - Unit tests (§12.1) and Phase 3 exit E2E test (`tests/e2e/recording-storage-limit.e2e.test.ts`, §12.2).
  - Offline checks (`prisma validate`, `check:circular`, `typecheck`, `lint`, `build`, targeted Jest, `npm run test:integration`).
  - Stage 2 docs (`IMPLEMENTATION_REPORT.md`, `AGENT/PR/meetings-recording-storage-limit.md`, `HANDOFF.md`, `AGENT/project-context/`).
- Pre-PR Verification Gate / Stage 3 / Stage 4: Not requested or authorized.

## 5. Decisions and Questions
- **Confirmed User Decisions:**
  - Feature branch name: `feat/meetings-recording-storage-limit` (from latest `origin/main` after `feat/viewer-accounts` merge).
  - `D1`: Option A + heterogeneous `SUM(bytesPerMinute(r))` in exact `BigInt`; exact internal comparisons; floored whole-minute display (`10.8 → 10`).
  - `D2`: Option A + atomic episode-token Redis Lua Compare-and-Delete (`GET == ARGV[1]` → `DEL`) using previously observed token read before DB snapshot; clear only after recalculated time `> 10` min; 5h TTL fallback; documented 5-step interleaving (intentional ≤ 1 tick delay); Redis failure never blocks 0-min DB/outbox stop.
  - `D3`: Option A retained as **room-wide broadcast** (no host-only mechanism exists); `targetRole: "host"` is a UI hint only; `hostUserId` omitted; backend `billing.buy` RBAC protects checkout; delivery guarantee is **at-least-once delivery attempts with duplicate mitigation**.
  - `D4`: Option A (`recordings` queue, `recording-storage-check`, `* * * * *`, `processRecordingJob`).
  - `D5`: Option A (`recordings.media_stop_confirmed_at DATETIME(3) NULL` + index; stamped only on genuine SFU stop confirmation, never generic `404`, never from `recording_finished`; outbox + 3 isolated BullMQ jobs; atomic per-recording DB recovery lease; durable one-time exhaustion + Manual Replay).
  - `D6`: Option B (consistent `REPEATABLE READ` snapshot subtracting active `recording` bytes + eligible non-expired unsaved `processing`/`stopped_no_space` rows where `file_id IS NULL AND size_bytes IS NULL`; atomic save handoff with zero double counting).
  - `OQ-1`: **CONFIRMED — Option A:** 3 automatic recovery waves × up to 5 BullMQ attempts/wave = max 15 automatic attempts; 5-minute cooldown between waves; after Wave 3 Attempt 5 fails, stop automatic recovery, record 1 durable audit + 1 recoverable critical notification, require Manual Replay (never falsifying `media_stop_confirmed_at`).
  - `OQ-2`: **CONFIRMED — Option B (Staleness Timeout Policy, exact duration pending user confirmation):** Explicit audited stale classification only; never silent query omission; never sets `media_stop_confirmed_at`; never fakes save/charge.
- **Rejected Proposals:** Unconditional Redis `DEL`; describing random UUIDs as "strictly older"; treating generic HTTP `404` as stop confirmation; assuming `recording_finished` proves SFU stop; relying solely on deterministic BullMQ `jobId` without atomic per-recording DB ownership; retaining unsaved reservations indefinitely (`OQ-2` Option A superseded by confirmed Option B).
- **Remaining Unresolved Parameters & Decisions Requiring User Confirmation (`IMPLEMENTATION_PLAN.md` §3.2):**
  - **`OQ-2a` (Required):** Exact `UNSAVED_RESERVATION_STALENESS_TIMEOUT` duration (and confirm `platform_settings` key `recordings.unsaved_reservation_timeout_minutes` with that default; 24h NOT assumed).
  - **`OQ-2b` (Required):** Stale-resolution schema & late-callback policy — Option 1 (`reservation_expired_at DATETIME(3) NULL` on `recordings` preserving `status`, with sub-option **1a** late save allowed once per UC-03 [recommended] vs **1b** reject late save) vs Option 2 (transition unsaved `processing`/`stopped_no_space` to `failed`).
  - **`OQ-3` (`D5` 404 Contract):** Confirm treating generic HTTP `404` as unresolved failure (`media_stop_confirmed_at` stays `NULL`) until a real SFU adapter explicitly documents a specific "already stopped" response contract.
  - **`OQ-4` (`D5` Lease Duration):** Confirm `STOP_RECOVERY_CLAIM_LEASE_SECONDS = 60` + `15s` min remaining margin (reusing existing `webhook.schemas.ts` convention).
  - **`OQ-5` (`D5` Exhaustion Notification Pipeline):** Confirm Option A (extend `team_alerts` `TeamAlertCause` ENUM with `recording_stop_exhausted` via outbox → `raiseTeamAlert` for genuine durable recoverable delivery [recommended]) vs Option B (log-only `alertSink`, lacking delivery recovery).

## 6. Approvals and Restrictions
- **Explicitly Approved Operations:** Stage 1 plan revision (Rev. 4) of `IMPLEMENTATION_PLAN.md` and `HANDOFF.md` only.
- **Operations Remaining Unauthorized:**
  - Starting Stage 2 or modifying application code, tests, Prisma schemas, migrations, seeds, generated files, Postman collections, or `AGENT/project-context/` docs.
  - Creating/switching Git branches, committing, pushing, merging, stashing, resetting, or modifying the `feat/viewer-accounts` working tree or stashes.
  - Running `prisma generate`, `prisma migrate`, `db:seed`, or any live DB/Redis operations.
  - Pre-PR Verification Gate, Stage 3, and Stage 4.

## 7. Git State
- **Current Branch:** `feat/viewer-accounts` (tracking `origin/main`).
- **HEAD Commit:** `6aae095` (`Merge pull request #90 from metasoftware-2030/feat/personal-upgrades-and-viewer`).
- **Working-Tree Status (Completely Untouched by This Task):** Pre-existing user working-tree changes on `feat/viewer-accounts` + 11 pre-existing stashes (`stash@{0}`..`stash@{10}`).
- **Stage 1 Files Updated (Under Gitignored `AGENT/`):**
  - `AGENT/features/meetings-recording-storage-limit/IMPLEMENTATION_PLAN.md` (Rev. 4)
  - `AGENT/features/meetings-recording-storage-limit/HANDOFF.md` (Rev. 4)
- **Commit/Push Status:** Nothing committed, stashed, switched, or pushed.

## 8. Verification Results
- **Commands Executed (Read-Only Inspection Only):**
  - Read `src/integrations/media-server/index.ts`, `src/modules/platform/alerts/{team-alert.service.ts,team-alert.repository.ts}`, `prisma/schema/platform.prisma`, `src/modules/platform/settings/setting.schemas.ts`, `src/modules/send/webhooks/{webhook.schemas.ts,webhook.repository.ts}`.
- **Not Executed:** No build, lint, typecheck, Jest, Prisma, DB, or Redis commands (prohibited in Stage 1).

## 9. Blockers and Risks
- **Pre-Stage 2 Git Prerequisite:** User's `feat/viewer-accounts` work must be committed, pushed, and merged into `main` with a clean working tree before creating `feat/meetings-recording-storage-limit` from latest `origin/main`.
- **Unresolved Timeout Value (`OQ-2a`):** Stage 2 cannot hardcode or seed `UNSAVED_RESERVATION_STALENESS_TIMEOUT` until the user confirms the exact duration.
- **Unselected Real SFU (`Architecture §20`):** Real SFU `stopRecording` error taxonomy (e.g., "already stopped" vs generic `404`) and telemetry remain adapter dependencies until a concrete SFU is selected.

## 10. Next Permitted Action
- **Next Logical Step:** Receive user confirmation of `OQ-2a`, `OQ-2b`, `OQ-3`, `OQ-4`, and `OQ-5`, user confirmation that `feat/viewer-accounts` is merged into `main` with a clean working tree, and explicit approval to begin Stage 2.
- **Approval Required:** **Yes — explicit user approval is mandatory before creating the branch or starting Stage 2.**

## 11. Evidence and References
- Plan (Rev. 4): `AGENT/features/meetings-recording-storage-limit/IMPLEMENTATION_PLAN.md`
- Verified source references: `src/integrations/media-server/{index.ts,media-server.interface.ts,fake.media-server.ts}`, `src/modules/send/webhooks/{webhook.schemas.ts,webhook.repository.ts}`, `src/modules/platform/alerts/{team-alert.service.ts,team-alert.repository.ts,team-alert.types.ts}`, `prisma/schema/{meetings.prisma,platform.prisma}`, `src/modules/platform/settings/setting.schemas.ts`, `src/core/monitoring/alert-sink.ts`, `src/core/events/{events.ts,outbox.ts,outbox-relay.ts}`, `src/modules/meetings/{meetings.jobs.ts,meetings.sweeper.ts,media-server.webhook.ts}`, `src/modules/meetings/recordings/{recording.service.ts,recording.repository.ts}`.

## 12. Handoff Notes
- Keep `AGENT/features/meetings-recordings/` untouched (prior completed PR).
- Never treat generic HTTP `404` or `recording_finished` alone as SFU stop confirmation (`D5`).
- Never use UUID ordering to reason about Redis claim age (`D2`).
- Never silently drop `D6` reservations by query timestamp; only exclude after explicit audited stale classification (`OQ-2`).

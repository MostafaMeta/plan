# Task Handoff — Personal Meeting Rules

**Last Updated:** 2026-12-15 11:15 +02:00
**Current Status:** Awaiting Final Stage 1 Approval (Plan Revision 6 Complete)
**Current Workflow:** Stage 1
**Last Updated By:** Current task agent

## 1. Task Objective
- Implement Personal host meeting rules (`Mail Real Personal`: Free, Plus, Pro) covering monthly `meeting_minutes` credit, Meeting-Row start-time credit reservation, consistent `Math.ceil` real-time end deduction, `min(planMax, available)` length capping (with `plannedMinutes` vs `maxDurationMinutes` clarity and actual-start `MEETING_TOO_LONG` rejection), relative warning schedules, `POST /api/v1/meetings/:id/continue` with a **FREE 30-second transition grace period**, expiry guard (`now < oldNaturalEndMs`), and active-concurrency `max_concurrent` invariant (`status = 'live' AND actualEndedAt IS NULL`), `MEETING_FULL` capacity contract, recording-locked metadata + server-side enforcement, and `720p`/`1080p` quality ceiling (`FR-PER-21..28`, `D-16`, `D-18`, `FR-MTG-16`, `FR-MQ-14`, `§36`, `§36.1`, Screens `6.8` & `10.3`).
- Authoritative plan: `AGENT/features/meetings-personal-rules/IMPLEMENTATION_PLAN.md` (Revision 6).
- Confirmed feature branch name (for Stage 2 after approval): `feat/personal-meeting-rules`.

## 2. Current State
- Stage 1 plan updated to **Revision 6**, preserving all previously confirmed decisions (`Q1–Q5`, `TD1–TD4`, `SR-1 = Option 1`, `Meeting-Row Reservation Model`, `Clarifications A–F`, `Rev 4 Points 1–3`, and `Rev 5 Points 1–2`) and resolving the `max_concurrent` continuation-grace counting ambiguity:
  - **Shared Active-Concurrency Invariant (`§5.2`, `§7.6`, `§8.1`, `§10.2`, `§12.7`):** One shared helper `meetingRepository.countActiveConcurrentMeetings(tx, tenantId, { excludeMeetingId? })` + `assertConcurrentCapacityInTx` used across **all 4 capacity paths** (Instant Create, Scheduled Start, Co-host Start, Continuation):
    - `status = 'live' AND actualEndedAt IS NOT NULL` (continuation termination-transition state, inside or past the 30s grace window) -> **EXCLUDED** from `max_concurrent` (frozen `B_old` reservation and frozen `T_handoff` billing remain unchanged).
    - `status = 'live' AND actualEndedAt IS NULL` (active concurrent meeting, including newly-continued `Meeting B` with `actualStartedAt > now` during its free 30s grace window) -> **INCLUDED** in `max_concurrent`.
  - **Required Scenarios A–D documented & added to Stage 2 test plan (`§7.6`, `§12.7`):**
    - **Scenario A:** Continuation of Meeting B -> C after `T_handoff_AB + 30s` while Meeting A remains `status = 'live', actualEndedAt = T_handoff_AB` (delayed transition job) succeeds without false `LIMIT_REACHED` (still enforcing ownership, credit, expiry, single-continuation).
    - **Scenario B:** Independent Instant Create / Scheduled Start / Co-host Start while Meeting A is in transition (`actualEndedAt !== null`) and Meeting B is active (`actualEndedAt === null`) fails with `403 LIMIT_REACHED`.
    - **Scenario C:** Newly continued Meeting B during its free 30s grace period (`status = 'live', actualEndedAt = null, actualStartedAt > now`) counts against `max_concurrent`, rejecting independent create/start with `403 LIMIT_REACHED`.
    - **Scenario D:** Delayed transition recovery of Meeting A past `T_handoff + 30s` (transition job & sweeper not yet run) does NOT count against `max_concurrent` and still bills strictly `B_old` frozen at `T_handoff` on cleanup.
- **Last completed step:** Inspected existing `max_concurrent` call sites (`participant.service.ts:617,773`, `meeting.service.ts`, `meeting.repository.ts`), updated `IMPLEMENTATION_PLAN.md` to **Revision 6**, and synchronized `HANDOFF.md`.
- **Current stage and approval boundary:** Strictly in **Stage 1** (plan/review only). Waiting for explicit user approval of Revision 6 to begin Stage 2.

## 3. Completed Work
- Verified all `max_concurrent` capacity paths in source (`participant.service.ts:617` `startMeetingByHost`, `participant.service.ts:773` `joinCoHost`, `meeting.service.ts` Instant Create & Continuation) and confirmed `meeting.repository.ts` imports only `@prisma/client` & `core/db/client.ts` (zero circular-dependency risk for shared `countActiveConcurrentMeetings`).
- Verified all `actualEndedAt` and `maxDurationMinutes` consumers across `src/` (`meetings.kpi.ts`, `participant.repository.ts`, `participant.service.ts`, `meetings.jobs.ts`, `meetings.sweeper.ts`, `media-server.webhook.ts`, `meeting.service.ts`).
- Verified `meetings` table migration (`20261028120000_meetings_init`) has no `CHECK (actual_ended_at >= actual_started_at)` constraint that could interfere with grace-period endings.
- Updated `AGENT/features/meetings-personal-rules/IMPLEMENTATION_PLAN.md` (Rev 6) and `AGENT/features/meetings-personal-rules/HANDOFF.md`.
- Zero application code, tests, schemas, migrations, seeds, Postman files, or Git branches were modified.

## 4. Remaining Work
- Receive explicit Stage 1 approval of `IMPLEMENTATION_PLAN.md` (Rev 6) to start Stage 2.
- Stage 2: fetch `origin/main`, create `feat/personal-meeting-rules` from `origin/main` (preserving `docs/postman/sync-plan.md`), implement approved scope, add & run Jest tests + offline checks (`prisma validate`, `check:circular`, `typecheck`, `lint`, `build`), update Postman collection (JSON-validated) & project-context docs, write `IMPLEMENTATION_REPORT.md` & `AGENT/PR/meetings-personal-rules.md`.
- Pre-PR Verification Gate (if needed later) and Stage 3 (Git publish) remain unstarted and unauthorized.

## 5. Decisions and Questions
- **Confirmed decisions (all preserved intact — do not reopen):**
  - `Q1 = Option A` (`MEETING_FULL` on all 5 capacity paths), `Q2 = Option A` (`personal_meeting_hours` seeded `isActive: false`, dynamic `getAddonEntitlementDeltaTotal`, `Q-01` commercial price tracked), `Q3 = Option A` (relative warnings via explicit tenant+plan classification), `Q4 = Option B` (`min(planMax, available)` for all Personal plans), `Q5` (`POST /api/v1/meetings/:id/continue` + 30s transition + start-time reservation + narrow single-continuation `max_concurrent` exception), `SR-1 = Option 1` (`{ oldMeetingId, newMeetingId, title, joinLink }`, log redaction, `[REAL-SFU]` gate), `Reservation Model = Option 1` (Meeting-Row Reservation Model, zero migration), `TD1–TD4`, `Clarifications A–F`.
- **Rev 4, Rev 5 & Rev 6 technical clarifications incorporated (all prior decisions unchanged):**
  - **Rev 4 Point 1 (FREE 30s grace period):** `oldMeeting.actualEndedAt = T_handoff` freezes old billable end while `status` stays `'live'` for 30s; `oldMeeting.maxDurationMinutes` shrinks to `B_old = calculateParticipantMinutes(T_old_start, T_handoff)`; `newMeeting.actualStartedAt = T_handoff + 30s`; `endLiveMeetingInTx` preserves pre-stamped `actualEndedAt = T_handoff`. Zero grace period ever charged to old or new meeting.
  - **Rev 4 Point 2 (`plannedMinutes` vs `maxDurationMinutes`):** `plannedMinutes` = scheduling/calendar/invite expectation & validation input (`<= effectiveMaxMinutes`, never silently altered). `maxDurationMinutes = effectiveMaxMinutes = min(planMaxMinutes, availableMinutes)` = single authoritative runtime ceiling & active reservation used consistently across reservation, warnings, auto-end, `oldNaturalEndMs`, and sweeper.
  - **Rev 4 Point 3 (30s transition vs 60s sweeper recovery):** Normal path = delayed BullMQ `meeting.auto_end` at `T_handoff + 30s`; recovery path = 60s `reconcileStaleLiveMeetings` reading durable `actualEndedAt + 30_000` (typical lag `0..60s` past +30s under healthy worker; no false strict wall-clock guarantee during outages); frozen `actualEndedAt = T_handoff` guarantees recovery lag never bills the customer.
  - **Rev 5 Point 1 (Old regular `meeting.auto_end` guard):** `processMeetingAutoEndJob` treats `!job.data.isTransitionEnd && meeting.actualEndedAt !== null` as a safe no-op so an already-scheduled regular auto-end cannot prematurely kill `oldMeeting` during its 30s grace window.
  - **Rev 5 Point 2 (Sweeper pre-billable `newMeeting` guard):** `reconcileStaleLiveMeetings` treats `status = "live" && actualEndedAt === null && actualStartedAt > now` as a valid newly-continued meeting in its pre-billable grace window — never classified as invalid/stale and never ended.
  - **Rev 6 (`max_concurrent` active-concurrency invariant):** Shared `meetingRepository.countActiveConcurrentMeetings(tx, tenantId, { excludeMeetingId? })` + `assertConcurrentCapacityInTx` counts strictly `status = 'live' AND actualEndedAt IS NULL` across Instant Create, Scheduled Start, Co-host Start, and Continuation; excludes transition-state rows (`actualEndedAt IS NOT NULL`) and counts pre-billable continuations (`actualStartedAt > now`), covering Scenarios A–D without schema/table changes.
- **Pending questions:** None (explicitly noted in §7.3 that if product ever wanted `plannedMinutes` to hard-kill a meeting earlier than `effectiveMaxMinutes`, that would conflict with BRD `FR-PER-22/23`/`FR-MTG-16` and existing `participant.service.test.ts:2096` and would require an explicit override).

## 6. Approvals and Restrictions
- **Explicitly approved operations:** Stage 1 plan revision (`IMPLEMENTATION_PLAN.md` Rev 6 & `HANDOFF.md`) only.
- **Confirmed branch name (not yet created):** `feat/personal-meeting-rules`.
- **Unauthorized operations:** Stage 2 implementation, editing any code/test/seed/Postman/schema file, Git branch creation/checkout/commit/push, `prisma generate`, `prisma migrate`, `db:seed`, Pre-PR Verification Gate, Stage 4 HTTP E2E.

## 7. Git State
- **Current branch:** `feat/meetings-recording-storage-limit` (tracking `origin/feat/meetings-recording-storage-limit`).
- **HEAD commit:** `e172013` (`merge(meetings): integrate origin/main (PR #93) and reorder recording-stop migration`).
- **Working-tree status:** Clean working tree (`git status -uall --short` empty; `docs/postman/sync-plan.md` is not present in the current working tree).
- **Target feature branch:** `feat/personal-meeting-rules` (verified absent locally and on `origin`).
- **Stage 1 files updated by this task (`AGENT/` is gitignored):**
  - `AGENT/features/meetings-personal-rules/IMPLEMENTATION_PLAN.md` (Rev 6)
  - `AGENT/features/meetings-personal-rules/HANDOFF.md`
- **Commit/push status:** Not committed, not pushed.

## 8. Verification Results
- **Commands executed:** Read-only inspections of `meetings.kpi.ts`, `participant.repository.ts`, `participant.service.ts`, `meetings.jobs.ts`, `meetings.sweeper.ts`, and `20261028120000_meetings_init/migration.sql`.
- **Not executed (prohibited in Stage 1):** Code edits, Jest, typecheck, lint, `prisma validate`, `prisma generate`, migrations, seeds.

## 9. Blockers and Risks
- **Unresolved external dependencies (documented, not blocking Stage 2 code):**
  - `personal_meeting_hours` commercial price (`Q-01`) — kept `isActive: false` until configured & activated.
  - Real SFU adapter (`[REAL-SFU]`, `Architecture §20`) — transport security for `meeting_continued` must be verified when the real SFU adapter is built.
- **Unrelated untracked file:** Preserve `docs/postman/sync-plan.md` untouched during Stage 2 branching.

## 10. Next Permitted Action
- Wait for explicit user approval of `IMPLEMENTATION_PLAN.md` (Rev 6) to start Stage 2 on branch `feat/personal-meeting-rules` from freshly fetched `origin/main`.
- **Requires explicit user approval:** Yes.

## 11. Evidence and References
- Plan (Rev 6): `AGENT/features/meetings-personal-rules/IMPLEMENTATION_PLAN.md`
- Verified source files: `src/modules/meetings/meetings/meeting.repository.ts`, `src/modules/meetings/meetings/meeting.service.ts`, `src/modules/meetings/participants/participant.service.ts` (L617, L773), `src/modules/meetings/participants/participant.repository.ts`, `src/modules/meetings/kpi/meetings.kpi.ts`, `src/apps/worker.ts` (L438–442), `prisma/migrations/20261028120000_meetings_init/migration.sql`.

## 12. Handoff Notes
- Stage 1 remains active; do not edit application/test/seed/Postman files or switch/create Git branches until explicit Stage 2 approval is received.
- When Stage 2 is approved, run `git fetch origin main` and `git checkout -b feat/personal-meeting-rules origin/main`, preserving any unrelated worktree files if present.

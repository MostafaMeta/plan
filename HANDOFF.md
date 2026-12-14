# Task Handoff — Personal Meeting Rules

**Last Updated:** 2026-12-14 16:48 +02:00
**Current Status:** Awaiting Final Stage 1 Approval (Plan Revision 3 Complete)
**Current Workflow:** Stage 1
**Last Updated By:** Current task agent

## 1. Task Objective
- Implement Personal host meeting rules (`Mail Real Personal`: Free, Plus, Pro) covering monthly `meeting_minutes` credit, Meeting-Row start-time credit reservation, consistent `Math.ceil` real-time end deduction, `min(planMax, available)` length capping (including actual-start `MEETING_TOO_LONG` rejection), relative warning schedules, `POST /api/v1/meetings/:id/continue` with 30-second transition and expiry guard (`now < oldNaturalEndMs`), `MEETING_FULL` capacity contract, recording-locked metadata + server-side enforcement, and `720p`/`1080p` quality ceiling (`FR-PER-21..28`, `D-16`, `D-18`, `FR-MTG-16`, `FR-MQ-14`, `§36`, `§36.1`, Screens `6.8` & `10.3`).
- Authoritative plan: `AGENT/features/meetings-personal-rules/IMPLEMENTATION_PLAN.md` (Revision 3).
- Confirmed feature branch name (for Stage 2 after approval): `feat/personal-meeting-rules`.

## 2. Current State
- Stage 1 plan revised to **Revision 3** incorporating every confirmed decision (`Q1–Q5`, `TD1–TD4`, `SR-1 = Option 1`, `Reservation Model = Option 1`) and all 6 required technical clarifications (`A–F`).
- Zero unresolved design questions remain.
- **Last completed step:** Verified current Git state, rounding source of truth (`calculateParticipantMinutes`), SFU adapter status (`FakeMediaServer` only), and updated `IMPLEMENTATION_PLAN.md` (Rev 3) and `HANDOFF.md`.
- **Current stage and approval boundary:** Strictly in **Stage 1** (plan/review only). Waiting for explicit user approval of Revision 3 to begin Stage 2.

## 3. Completed Work
- Verified updated Git state (`feat/meetings-recording-storage-limit` at `e172013`; previous 16 modified files & migration merged; only untracked `docs/postman/sync-plan.md` present; `feat/personal-meeting-rules` does not exist locally or remotely).
- Verified `calculateParticipantMinutes` (`Math.ceil`) in `participant.repository.ts:20-22` across all credit consumption and duration paths.
- Verified `src/integrations/media-server/index.ts` (only `FakeMediaServer` implemented; documented `[REAL-SFU]` transport security gate without assuming encryption).
- Updated `AGENT/features/meetings-personal-rules/IMPLEMENTATION_PLAN.md` (Rev 3) and `AGENT/features/meetings-personal-rules/HANDOFF.md`.
- Zero application code, tests, schemas, migrations, seeds, Postman files, or Git branches were modified.

## 4. Remaining Work
- Receive explicit Stage 1 approval of `IMPLEMENTATION_PLAN.md` (Rev 3) to start Stage 2.
- Stage 2: fetch `origin/main`, create `feat/personal-meeting-rules` from `origin/main` (preserving `docs/postman/sync-plan.md`), implement approved scope, add & run tests + permitted offline checks (`prisma validate`, `check:circular`, `typecheck`, `lint`, `build`), update Postman collection (JSON-validated) & project-context docs, write `IMPLEMENTATION_REPORT.md` & `AGENT/PR/meetings-personal-rules.md`.
- Pre-PR Verification Gate (if needed later) and Stage 3 (Git publish) remain unstarted and unauthorized.

## 5. Decisions and Questions
- **Confirmed decisions (all closed — do not reopen):**
  - **Q1 = Option A:** `403 MEETING_FULL { key: "meetings.max_participants", limit }` on all 5 capacity paths (`joinDirectGuest`, `admitGuest`, `startMeetingByHost`, `joinCoHost`, `joinColleague`); update Edge Case 5 test; leave unrelated `LIMIT_REACHED` untouched.
  - **Q2 = Option A (with pricing restriction):** `personal_meeting_hours` (`product: "personal"`, `unit: "per_unit"`, `meetings.monthly_credit_minutes: "300"`, eligible `["personal_plus", "personal_pro"]`) seeded with `isActive: false` (never sellable at `0` EGP); `extraMinutes` via `getAddonEntitlementDeltaTotal` (no double multiplication); `canBuyMore` requires active + positive price; commercial price `Q-01` tracked as unresolved external dependency.
  - **Q3 = Option A:** Relative warnings classified strictly via `tenant.kind` + `getLivePlanCodeForProduct(tenantId, "personal")`: Free/Plus `[10, 5]` min before end (skip `<= 0`), Pro `[10]` min before end (skip `<= 0`), Workspace unchanged.
  - **Q4 = Option B:** `effectiveMaxMinutes = min(planMaxMinutes, availableMinutes)` for all Personal plans (Free `60`, Plus `60`, Pro `240`).
  - **Q5:** `POST /api/v1/meetings/:id/continue` (Personal host of live non-expired meeting only), 30-second transition timeout for `oldMeeting`, narrow single-continuation `max_concurrent` exception, start-time credit reservation for all Personal plans.
  - **SR-1 = Option 1:** `meeting_continued` payload is `{ oldMeetingId, newMeetingId, title, joinLink }` (NO raw `joinToken`, NO passcode); `joinLink` treated as sensitive guest capability URL, masked/redacted in `logger.ts`, with `[REAL-SFU]` transport security gate documented.
  - **Reservation Persistence = Option 1:** Meeting-Row Reservation Model (live `meetings` row `status = 'live'`, `actual_started_at`, `max_duration_minutes`; zero new table/migration).
  - **TD1–TD4:** Instant duration persistence (no 40m fallback), shared deterministic BullMQ `5.41.0` `jobId`s + `removeOnComplete: { age: 24 * 3600 }` + `targetFireAt - now`, neutral EN/AR `MEETING_CREDIT_EXHAUSTED`, informational `canContinue`.
  - **Clarifications A–F:** Single authoritative reservation transition per kind; reject actual start with `422 MEETING_TOO_LONG { maxMinutes }` if `plannedMinutes > effectiveMaxMinutes`; uniform `Math.ceil` via `calculateParticipantMinutes`; reject continuation if `now >= oldNaturalEndMs` inside locked TX; unified common lock order (`tenants FOR UPDATE -> meetings FOR UPDATE -> ...`) + shared `endLiveMeetingInTx` & `assertAndReservePersonalCreditInTx` across all 8 paths; post-commit SFU message failure keeps committed meeting, returns `201` with `broadcastDelivered: false`, logs redacted warning, and documents delivery limitation & recovery.
- **Pending questions:** None.

## 6. Approvals and Restrictions
- **Explicitly approved operations:** Stage 1 plan revision (`IMPLEMENTATION_PLAN.md` Rev 3 & `HANDOFF.md`) only.
- **Confirmed branch name (not yet created):** `feat/personal-meeting-rules`.
- **Unauthorized operations:** Stage 2 implementation, editing any code/test/seed/Postman/schema file, Git branch creation/checkout/commit/push, `prisma generate`, `prisma migrate`, `db:seed`, Pre-PR Verification Gate, Stage 4 HTTP E2E.

## 7. Git State
- **Current branch:** `feat/meetings-recording-storage-limit` (tracking `origin/feat/meetings-recording-storage-limit`).
- **HEAD commit:** `e172013` (`merge(meetings): integrate origin/main (PR #93) and reorder recording-stop migration`).
- **Working-tree status:** Clean tracked files; one unrelated untracked file `docs/postman/sync-plan.md` (must be preserved untouched).
- **Target feature branch:** `feat/personal-meeting-rules` (verified absent locally and on `origin`).
- **Stage 1 files updated by this task (`AGENT/` is gitignored):**
  - `AGENT/features/meetings-personal-rules/IMPLEMENTATION_PLAN.md` (Rev 3)
  - `AGENT/features/meetings-personal-rules/HANDOFF.md`
- **Commit/push status:** Not committed, not pushed.

## 8. Verification Results
- **Commands executed:** Read-only Git status/branch/log checks and read-only source inspections (`src/integrations/media-server/index.ts`, `participant.repository.ts`, `participant.service.test.ts`).
- **Not executed (prohibited in Stage 1):** Code edits, Jest, typecheck, lint, `prisma validate`, `prisma generate`, migrations, seeds.

## 9. Blockers and Risks
- **Unresolved external dependencies (documented, not blocking Stage 2 code):**
  - `personal_meeting_hours` commercial price (`Q-01`) — kept `isActive: false` until configured & activated.
  - Real SFU adapter (`[REAL-SFU]`, `Architecture §20`) — transport security for `meeting_continued` must be verified when the real SFU adapter is built.
- **Unrelated untracked file:** Preserve `docs/postman/sync-plan.md` untouched during Stage 2 branching.

## 10. Next Permitted Action
- Wait for explicit user approval of `IMPLEMENTATION_PLAN.md` (Rev 3) to start Stage 2 on branch `feat/personal-meeting-rules` from freshly fetched `origin/main`.
- **Requires explicit user approval:** Yes.

## 11. Evidence and References
- Plan (Rev 3): `AGENT/features/meetings-personal-rules/IMPLEMENTATION_PLAN.md`
- Verified source files: `src/modules/meetings/participants/participant.repository.ts#calculateParticipantMinutes`, `src/integrations/media-server/index.ts`, `src/modules/meetings/participants/participant.service.test.ts` (L862–902), `src/core/logger/logger.ts`, `package.json` (`bullmq@^5.41.0`), `src/core/queue/queues.ts`.

## 12. Handoff Notes
- Stage 1 remains active; do not edit application/test/seed/Postman files or switch/create Git branches until explicit Stage 2 approval is received.
- When Stage 2 is approved, run `git fetch origin main` and `git checkout -b feat/personal-meeting-rules origin/main` without modifying or removing `docs/postman/sync-plan.md`.

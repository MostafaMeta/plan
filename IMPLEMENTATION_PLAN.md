# Implementation Plan — Personal Meeting Rules (Revision 6)

**Feature folder:** `AGENT/features/meetings-personal-rules/`
**Feature branch (for Stage 2 after approval):** `feat/personal-meeting-rules`
**Affected folders:** `src/modules/meetings/meetings/` + `src/modules/meetings/participants/` (plus `src/modules/meetings/meetings.jobs.ts`, `src/modules/meetings/meetings.sweeper.ts`, `src/modules/meetings/media-server.webhook.ts`, `src/modules/meetings/waiting-room/waiting-room.service.ts`, `src/core/errors/messages.{en,ar}.ts`, `src/core/logger/logger.ts`, and prepared source updates in `prisma/seed/catalog.seed.ts` & `prisma/seed/platform.seed.ts`)
**Stage:** Stage 1 — Review & Planning (Revision 6 — preserves all confirmed Q1–Q5, TD1–TD4, SR-1 Option 1, Meeting-Row Reservation Model, Clarifications A–F, Rev 4 Points 1–3, and Rev 5 Points 1–2; corrects `max_concurrent` active-meeting counting via one shared helper so continuation-transition rows with `actualEndedAt IS NOT NULL` do not falsely count against concurrency while `actualEndedAt IS NULL` rows — including pre-billable `actualStartedAt > now` continuations — always count; **Stage 2 not yet authorized**)
**Date:** 2026-12-15
**Git Baseline Verified:** Current branch `feat/meetings-recording-storage-limit` tracking `origin/feat/meetings-recording-storage-limit` at `e172013` (`merge(meetings): integrate origin/main (PR #93) and reorder recording-stop migration`). Working tree is clean (`git status -uall --short` empty; `docs/postman/sync-plan.md` is not present in the current working tree). Target branch `feat/personal-meeting-rules` does not exist locally or remotely.

---

## 1. Scope, Requirements, and Acceptance Criteria

### 1.1 Objective
Implement and complete all **Personal host meeting rules** (`Mail Real Personal`: Free, Plus, and Pro) on top of the existing Meetings, Media Server/Joining, and Monthly Credit infrastructure without adding a second webhook, second credit table, reservation table, Prisma migration, or new BullMQ job type. Workspace (`business` tenant) `participant_minutes` rules and Trial behavior remain unchanged.

### 1.2 Requirements Matrix

| # | Requirement | Source Refs |
|---|---|---|
| R1 | Reuse existing `meetings.continued_from_id` self-relation (`onDelete: SetNull`, indexed), existing `MEETING_TOO_LONG { maxMinutes }`, existing `meeting_credit_usage` table, existing `POST /webhooks/media-server`, and existing `meeting.warning` / `meeting.auto_end` job types. No second webhook, credit/reservation table, migration, or job type. | Task Req 1, Confirmed Reservation Option 1, `prisma/schema/meetings.prisma` |
| R2 | **Personal Counter & Add-on (`meeting_credit_usage`):** `tenant.kind = 'personal'` uses `counter = 'meeting_minutes'`; `tenant.kind = 'business'` keeps `participant_minutes`. Personal `allowance_minutes` comes from `meetings.monthly_credit_minutes` (Free `300`, Plus `600`, Pro `1500`; D-18). Personal `extra_minutes` comes from `personal_meeting_hours` add-ons (eligible for `personal_plus` & `personal_pro` only; `FR-PER-28`), resolved dynamically via `getAddonEntitlementDeltaTotal` (verified: already multiplies `delta * quantity`, never hardcoded, never double-multiplied, seeded `isActive: false` so never sellable at `0` EGP until priced). | Task Req 2, Confirmed Q2, BRD §36.1, D-18, FR-PER-28 |
| R3 | **Meeting-Row Reservation & Atomic Real-Time Deduction Once at End:** Each live Personal `meetings` row (`status = 'live'`, `actual_started_at IS NOT NULL`, `max_duration_minutes IS NOT NULL`) is the atomic reservation in `firstDayOfMonthUtc(actual_started_at)`. All 8 balance-affecting paths follow one common lock order (`tenants FOR UPDATE -> meetings FOR UPDATE -> ...`) and all 5 end paths use one shared `endLiveMeetingInTx` helper performing conditional `status = 'live' -> 'ended'`, atomically releasing the reservation and committing `calculateParticipantMinutes(actualStartedAt, billableEndAt)` (`Math.ceil`) once. Never-started meetings (`actual_started_at IS NULL`) neither reserve nor consume credit. | Task Req 3, Confirmed Q5.4, Reservation Option 1, Clarifications A/C/E, §11.1–11.2, FR-PER-23 |
| R4 | **Balance & Exhaustion:** `available = max(0, allowance_minutes + extra_minutes - used_minutes - reserved_live_minutes)` for the current UTC month. Creating any meeting (`instant`, `scheduled`, `recurring`) or starting/continuing a meeting for a Personal host with `available <= 0` returns `403 MEETING_CREDIT_EXHAUSTED` with neutral EN/AR copy and structured details (Screen 10.3 Plus offer, accurate `canBuyMore`, exact UTC next-month `resetsAt`). Joining another account's meeting never checks the joiner's credit. | Task Req 4, Confirmed TD3, FR-PER-25, Desktop Screen 10.3 |
| R5 | **Effective Maximum Length & `plannedMinutes` vs `maxDurationMinutes` (`Q4 = Option B`, Clarification B & Rev 4 Point 2):** For **all** Personal plans: `effectiveMaxMinutes = min(planMaxMinutes, availableMinutes)` (Free `min(60, avail)`, Plus `min(60, avail)`, Pro `min(240, avail)`). `plannedMinutes` is the user's scheduled/invite expectation (validated `<= effectiveMaxMinutes` at create, update, start, and explicit continue -> `422 MEETING_TOO_LONG { maxMinutes }` if exceeded; never silently shortened); `maxDurationMinutes = effectiveMaxMinutes` is the single authoritative runtime ceiling & reserved credit used consistently by reservation accounting, warnings, auto-end, natural-end expiry, and sweeper (§7.3). | Task Req 5 & 6, Confirmed Q4 (Option B), Clarification B, Rev 4 Point 2, FR-PER-22/23/24/28, FR-MTG-16 |
| R6 | **Explicit Single Reservation Lifecycle (`Clarification A`, `TD1`):** Instant Create and Continuation immediately transition the new meeting to `status = 'live'` and reserve once in the creation transaction; Scheduled/Recurring Create leaves `status = 'scheduled'` (`0` reserved) and reserves once when `startMeetingByHost` or `joinCoHost` transitions `scheduled -> live`. Repeated start calls on an already-`live` meeting never double-reserve. Instant meetings always persist `maxDurationMinutes` and schedule duration jobs (removing the 40-min fallback bug). | Task Req 6, Confirmed TD1, Clarification A |
| R7 | **Warnings & Auto-End (`Q3 = Option A`, `TD2`):** Classified explicitly from `tenant.kind` + `getLivePlanCodeForProduct(tenantId, "personal")` (never inferred from duration): Free & Plus -> `[10, 5]` min before effective end (`actualStartedAt + maxDurationMinutes * 60_000`, skipping offsets `<= 0`: 60m -> 50/55, 40m -> 30/35, 10m -> 5, 6m -> 1, <=5m -> none); Pro -> `[10]` min before effective end (skip `<= 0`); Workspace unchanged. Warnings broadcast `meeting_ending_soon` (`canContinue` strictly informational). Auto-end ends at `actualStartedAt + maxDurationMinutes * 60_000`. Unified deterministic `jobId`s via `meeting-duration.schedule.ts`, remaining-delay calculation (`targetFireAt - now`), and BullMQ `5.41.0` `removeOnComplete: { age: 24 * 3600 }`. | Task Req 7, Confirmed Q3 (Option A), TD2, TD4, §11.4, FR-PER-22, FR-MTG-16 |
| R8 | **Start a New Meeting & FREE 30-Second Grace Period (`POST /api/v1/meetings/:id/continue`, `Q5`, `SR-1 = Option 1`, Clarifications D & F, Rev 4 Points 1 & 3, Rev 6):** Personal host of a `live` non-expired (`now < oldNaturalEndMs`) meeting only (`404` other tenant, `409 NOT_PERSONAL_TENANT` for business, `403` non-host, `409` non-live / expired / duplicate / in-grace-period). Narrow single-continuation exception for `max_concurrent` using shared `assertConcurrentCapacityInTx(tx, tenantId, { excludeMeetingId: oldMeeting.id })` (counting `status = 'live' AND actualEndedAt IS NULL` so transition-state rows with `actualEndedAt IS NOT NULL` do not falsely block capacity, while active & pre-billable `actualEndedAt IS NULL` rows always count). **Mandatory Free Grace Rule:** freeze `oldMeeting.actualEndedAt = T_handoff` while keeping `oldMeeting.status = 'live'` for 30s (`[T_handoff, T_handoff + 30s)`), shrink `oldMeeting.maxDurationMinutes` to `B_old = calculateParticipantMinutes(T_old_start, T_handoff)` (zero grace period charged!), set `newMeeting.actualStartedAt = T_handoff + 30s` (billable clock begins strictly after the 30s grace period ends!), reserve `effectiveMaxForNew` on `newMeeting`, broadcast `{ oldMeetingId, newMeetingId, title, joinLink }` (NO raw `joinToken`, NO passcode), schedule 30s transition `meeting.auto_end` for `oldMeeting` (backed by 60s sweeper recovery that also bills strictly `B_old`), and keep committed `newMeeting` with `broadcastDelivered: false` + redacted warning if SFU broadcast fails. | Task Req 8, Confirmed Q5, SR-1 Option 1, Clarifications D & F, Rev 4 Points 1 & 3, Rev 6, FR-PER-22, Screen 6.8 |
| R9 | **Personal Free Participant Cap (`Q1 = Option A`, `FR-PER-21`):** Personal Free allows up to 5 participants (`meetings.max_participants = 5`); guests join with display name only. All 5 participant-capacity checks (`joinDirectGuest`, `admitGuest`, `startMeetingByHost`, `joinCoHost`, `joinColleague`) throw `403 MEETING_FULL` preserving `{ key: "meetings.max_participants", limit }`. | Task Req 9, Confirmed Q1 (Option A), FR-PER-21 |
| R10 | **No Recording on Personal Free (`FR-PER-26`, `§11.3`):** `recording.enabled = false` on Personal Free. Meeting details return `recordingAllowed: false, recordingLockedReason: "available_in_plus"` for UI locking (Screen 6.8), while server-side `requireEntitlement("recording.enabled")` enforcement in `recording.routes.ts` / `recording.service.ts` remains strictly enforced and tested against direct API bypass. | Task Req 10, §11.3, FR-PER-26, Screen 6.8 |
| R11 | **Video Quality Cap (`FR-PER-27`, `FR-MQ-14`, §36.1):** Personal Free & Plus rooms cap at `720p`; Personal Pro caps at `1080p`, via existing `resolveMeetingPolicy` -> `mediaServer.createRoom(..., { maxVideoQuality })`. | Task Req 11, FR-PER-27, FR-MQ-14 |
| R12 | **Automated Jest Coverage (fake clock + `FakeMediaServer`):** Full coverage of Acceptance Criteria 1–5, Q1–Q5, TD1–TD4, SR-1, Clarifications A–F, Rev 4 Points 1–3 (free 30s grace period including minute-boundary crossing, `plannedMinutes` vs `maxDurationMinutes`, transition enqueue failure / delayed execution / sweeper recovery), concurrency races, rounding boundaries, `room_finished` fix, direct recording bypass refusal, Workspace regression, log redaction, and tenant isolation (`404`). | Task Req 12, §12 |

### 1.3 Acceptance Criteria
1. A Personal Free meeting warns the host at 50 and 55 minutes and ends at 60.
2. With 40 minutes left, a Free host cannot plan more than 40 minutes (at create or start -> `MEETING_TOO_LONG { maxMinutes: 40 }`), and a valid meeting with 40 minutes left warns at 30 and 35 minutes and ends at 40.
3. With no credit left, creating or starting a meeting returns `MEETING_CREDIT_EXHAUSTED`, while joining another account's meeting still works.
4. Credit is reserved at actual start and goes down once on end by the real `Math.ceil` minutes between `actual_started_at` and the billable end timestamp; a never-started meeting neither reserves nor consumes credit.
5. "Start a new meeting" (`POST /api/v1/meetings/:id/continue`) rejects expired meetings (`now >= oldNaturalEndMs`), creates a linked live instant meeting (`continued_from_id`), broadcasts `{ oldMeetingId, newMeetingId, title, joinLink }` to the old room, keeps the old meeting live for a **completely FREE** 30-second transition grace period (never billed to old or new meeting, even across minute boundaries or delayed sweeper recovery), and ends the old meeting automatically after the transition period.

---

## 2. Review Findings and Relevant BRD / Schema Lesson References

### 2.1 Authoritative References & Verified Codebase Facts
- **BRD v1.8 (`AGENT/foundation/brd_extracted.txt`):** `§36`, `§36.1`, `FR-PER-21..28`, `D-16`, `D-17`, `D-18`, `FR-MTG-16`, `FR-MQ-14`.
  - `FR-PER-22`: *"الاجتماع الواحد ينتهي آليًا بعد 60 دقيقة؛ تنبيه للمضيف عند 50 و55 دقيقة..."*
  - `FR-PER-23`: *"رصيد 5 ساعات اجتماعات يتجدد شهريًا، يُخصم بالوقت الفعلي من بدء الاجتماع حتى انتهائه، **لا من وقت الإنشاء ولا من المدة المجدولة**."*
  - `FR-PER-24`: *"إذا كان [الرصيد المتبقي] أقل من 60 دقيقة تصبح **مدة الاجتماع القصوى = الرصيد المتبقي**، مع تنبيه قبل البدء."*
  - `FR-MTG-16`: *"أقصى مدة للاجتماع الواحد 4 ساعات؛ تنبيه للمضيف قبل الانتهاء بـ 10 دقائق، ثم ينتهي آليًا."*
- **Schema Lessons (`AGENT/foundation/schema_lessons.txt`) & Migrations:**
  - `meetings` (`20261028120000_meetings_init`): `continued_from_id CHAR(36) NULL`, FK `ON DELETE SET NULL ON UPDATE RESTRICT`, index `meetings_continued_from_id_idx`, `meetings_tenant_id_status_idx (tenant_id, status)`. Confirmed: no `CHECK (actual_ended_at >= actual_started_at)` on `meetings`.
  - `meeting_credit_usage` (`20261115140000_meetings_attendance_credit_quality`): PK `(tenant_id, host_user_id, month)`, `counter ENUM('participant_minutes', 'meeting_minutes')`, `allowance_minutes`, `extra_minutes`, `used_minutes`, `alert_80_sent_at`, `alert_100_sent_at`, non-negative CHECKs.
  - `addons` (`prisma/schema/catalog.prisma`): `priceMonthlyPiasters BigInt NOT NULL`, `isActive Boolean @default(true)`. Existing `dedicated_ip` (`prisma/seed/catalog.seed.ts:602-611`) uses `isActive: false` for unpriced placeholders (`payment.service.ts:494` rejects checkout with `422 ADDON_NOT_AVAILABLE`).
- **Desktop Screens (`AGENT/foundation/MailReal-Desktop-Complete.html`):** Screen `6.8` & Screen `10.3`.
- **Verified Rounding Source of Truth (`src/modules/meetings/participants/participant.repository.ts:20-22`):**
  `calculateParticipantMinutes(joinedAt, leftAt) = Math.max(0, Math.ceil((leftAt.getTime() - joinedAt.getTime()) / 60_000))` — used uniformly by all credit-consumption paths (`participant.service.ts:374, 430`, `participant.repository.ts:364`) and attendance duration (`participant.service.ts:1552, 1557, 1565`).
- **Verified `actualEndedAt` Consumers Across Codebase:**
  - `meetings.kpi.ts:24,40,55` computes `Math.max(0, endedAt.getTime() - startedAt.getTime())` (correctly clamps negative and accurately excludes the free 30s grace period when `actualEndedAt = T_handoff`!).
  - `participant.repository.ts:581,602` (2-year retention) filters on `status: "ended"` AND `actualEndedAt: { lt: cutoff }` (never deletes a `live` row!).
  - `participant.service.ts:1551` (attendance log) checks `meeting.actualStartedAt && meeting.actualEndedAt` -> displays the frozen billable duration cleanly.
- **Verified BullMQ Version & Sweeper Interval (`package.json:38`, `src/core/queue/queues.ts:29-35`, `src/apps/worker.ts:438-442`):**
  - Installed `bullmq@^5.41.0`; `queues.meetings` defaults to `removeOnComplete: { count: 1000 }`, `removeOnFail: { count: 5000 }`.
  - `reconcileStaleLiveMeetings` runs on worker startup and via `setInterval(..., 60_000)` (every 60 seconds).
- **Verified Billing Helper (`src/modules/billing/entitlements/entitlement.service.ts:467-502`):**
  - `getAddonEntitlementDeltaTotal` sums `Number(item.delta) * addon.quantity` across `active` and unexpired `scheduled_removal` add-ons (already multiplied by quantity).
- **Verified SFU Adapter (`src/integrations/media-server/index.ts`):** Only `FakeMediaServer` is implemented today; real SFU transport security is tracked as a `[REAL-SFU]` production gate (§9.4).
- **Verified Recording Guard (`src/modules/meetings/recordings/recording.routes.ts:27-43`):** `requireEntitlement("recording.enabled")` enforces `403 FEATURE_NOT_IN_PLAN` on Personal Free.

### 2.2 Concrete Bugs & Gaps Addressed by This Plan
1. `processMeetingWarningJob` (`meetings.jobs.ts:203-230`) only logs and never calls `mediaServer.sendMessage(...)`.
2. `scheduleDurationJobs` & `meetings.sweeper.ts` schedule only 1 warning, use mismatched `jobId` formats (hyphen vs dot), override `removeOnComplete: true`, and use raw `offsetMs` instead of `targetFireAt - now`.
3. `meeting.service.ts` skips Personal credit checks on scheduled/recurring creation, ignores available credit in `assertPlannedMinutesAllowed`, leaves `maxDurationMinutes = null` on instant meetings when `remaining >= 60` (causing `40`-min fallback), and never schedules duration jobs on instant creation.
4. `startMeetingByHost` / `joinCoHost` currently silently shrink `maxDurationMinutes` even when `meeting.plannedMinutes > effectiveMaxMinutes` instead of rejecting with `422 MEETING_TOO_LONG { maxMinutes }`.
5. `participant.service.ts:94-103` hardcodes `extraMinutes = 0` for Personal; `catalog.seed.ts` lacks `personal_meeting_hours`.
6. `participant.service.ts:158, 1417, 1471` prefers `existing.allowanceMinutes` over `limits.allowanceMinutes`, breaking mid-month Free -> Plus/Pro upgrades.
7. `participant.service.ts:1357` and `media-server.webhook.ts:161-193` substitute `meeting.actualStartedAt ?? now` and match `status: { not: "ended" }` in `room_finished`, allowing a never-started `scheduled` meeting to be ended and written to `meeting_credit_usage`.
8. `endMeeting`, `room_finished`, `processMeetingAutoEndJob`, `reconcileStaleLiveMeetings`, and `createMeetingForHost` (instant) lack the common `tenants FOR UPDATE -> meetings FOR UPDATE` lock order.
9. `POST /api/v1/meetings/:id/continue`, free 30-second transition end, and Meeting-Row Reservation accounting do not exist yet.
10. All 5 participant-capacity checks throw `LIMIT_REACHED` instead of `MEETING_FULL`.
11. `MeetingResult` and `GET /api/v1/meetings/credit` lack Personal room/Screen 6.8/10.3 fields; `MEETING_CREDIT_EXHAUSTED` message hardcodes Workspace-only wording.
12. `src/core/logger/logger.ts#maskInvitationTokenInUrl` does not redact `/meetings/join/:joinToken` in HTTP access logs.
13. `participant.service.ts:617` (`startMeetingByHost`) and `participant.service.ts:773` (`joinCoHost`) currently count `{ tenantId, status: "live" }` indiscriminately for `meetings.max_concurrent` (and `meeting.service.ts` lacks a shared active-concurrency check on instant creation), which would falsely count old meetings awaiting termination in their continuation-transition state (`status = 'live' AND actualEndedAt IS NOT NULL`).

---

## 3. Questions & Answers and Confirmed Decisions History

All confirmed decisions (Q1–Q5, TD1–TD4, SR-1 Option 1, Meeting-Row Reservation Model, Clarifications A–F, Rev 4 Points 1–3, and Rev 5 Points 1–2) are preserved intact, plus the Revision 6 `max_concurrent` continuation-grace eligibility correction:

| ID | Question / Topic | Confirmed Decision / Specification | Implementation Impact |
|---|---|---|---|
| **Q1** | Participant capacity error | **Option A — `MEETING_FULL`** | Replace `LIMIT_REACHED` with `MEETING_FULL` (`403`, preserving `{ key: "meetings.max_participants", limit }`) in all 5 capacity paths (`joinDirectGuest`, `admitGuest`, `startMeetingByHost`, `joinCoHost`, `joinColleague`); keep non-capacity `LIMIT_REACHED` intact; update Edge Case 5 test. |
| **Q2** | `personal_meeting_hours` add-on & pricing | **Option A with Pricing Restriction** | Seed `personal_meeting_hours` (`product: "personal"`, `unit: "per_unit"`, `meetings.monthly_credit_minutes: "300"`, **`isActive: false`** matching `dedicated_ip` so never sellable at `0` EGP) and `catalog.addon_plan_eligibility: ["personal_plus", "personal_pro"]`. Resolve `extraMinutes` dynamically via `getAddonEntitlementDeltaTotal` (no double multiplication); Free excluded; `canBuyMore` requires active + `priceMonthlyPiasters > 0n`. Unresolved commercial price (`Q-01`) remains explicitly tracked. |
| **Q3** | Personal warning schedule & plan classification | **Option A — Relative to effective end, explicit plan classification** | Classify strictly via `tenant.kind` + `getLivePlanCodeForProduct(tenantId, "personal")` (never duration): Free & Plus -> `[10, 5]` min before `actualStartedAt + maxDurationMinutes * 60_000` (skip `<= 0`); Pro -> `[10]` min before effective end (skip `<= 0`); Workspace unchanged. |
| **Q4** | Effective max duration cap | **Option B — `min(planMaxMinutes, availableMinutes)`** | Applies to all Personal plans (Free `60`, Plus `60`, Pro `240`) across instant/scheduled/recurring create, update, start, and continuation. Workspace untouched. |
| **Q5** | Continuation endpoint, 30s transition, credit reservation, `max_concurrent` | **Approved (`POST /api/v1/meetings/:id/continue` + 30s transition + Start-time reservation)** | Personal host of live non-expired meeting only (`409 NOT_PERSONAL_TENANT` for business, `403` non-host, `409` non-live / expired / duplicate / in-grace-period, `404` other tenant); narrow single-continuation `max_concurrent` exception. |
| **SR-1** | `meeting_continued` room message payload | **Option 1 Confirmed** | Payload `{ oldMeetingId, newMeetingId, title, joinLink }` (NO raw `joinToken`, NO passcode); `joinLink` treated as sensitive guest capability URL, redacted in `logger.ts`, with `[REAL-SFU]` transport security gate documented (§9.4). |
| **Reservation Model** | Credit reservation persistence | **Option 1 Confirmed — Meeting-Row Reservation Model** | Live Personal `meetings` row (`status = 'live'`, `actual_started_at`, `max_duration_minutes`) — zero new reservation table or migration. Enforced under unified common lock order across all 8 paths (§10). |
| **TD1–TD4** | Instant persistence, BullMQ `jobId`s, neutral message, room messages | **All Confirmed** | Persist `maxDurationMinutes` on instant create; shared `meeting-duration.schedule.ts` with `removeOnComplete: { age: 24 * 3600 }` & `targetFireAt - now`; neutral EN/AR `MEETING_CREDIT_EXHAUSTED`; `canContinue` strictly informational. |
| **Clarifications A–F** | Lifecycle, Actual-Start `MEETING_TOO_LONG`, Rounding, Expiry, Lock Order, Post-Commit SFU Failure | **All Confirmed & Preserved** | Single authoritative reservation transition per kind (§7.2); reject actual start with `422 MEETING_TOO_LONG { maxMinutes }` if `plannedMinutes > effectiveMaxMinutes` (§7.3); uniform `Math.ceil` via `calculateParticipantMinutes` (§7.4); reject continuation if `now >= oldNaturalEndMs` inside locked TX (§8.1); common lock order + shared `endLiveMeetingInTx` & `assertAndReservePersonalCreditInTx` across all 8 paths (§10); keep committed `newMeeting` on SFU failure with `broadcastDelivered: false` & redacted warning (§11.2). |
| **Rev 4 Point 1** | **FREE 30-second continuation grace period** | **Mandatory Billing Rule Incorporated (§7.5)** | Freeze `oldMeeting.actualEndedAt = T_handoff` while keeping `oldMeeting.status = 'live'` for 30s; shrink `oldMeeting.maxDurationMinutes` to `B_old = calculateParticipantMinutes(T_old_start, T_handoff)` (zero grace time billed!); set `newMeeting.actualStartedAt = T_handoff + 30s` (`T_grace_end`, zero grace time billed!). `endLiveMeetingInTx` preserves pre-stamped `actualEndedAt = T_handoff` across all end/recovery paths. Zero schema migration. |
| **Rev 4 Point 2** | **`plannedMinutes` vs `maxDurationMinutes`** | **Explicitly Defined & Reconciled (§7.3)** | `plannedMinutes` = scheduling/calendar/invite expectation & validation input (`<= effectiveMaxMinutes`, never silently altered). `maxDurationMinutes = effectiveMaxMinutes = min(planMaxMinutes, availableMinutes)` = single authoritative runtime ceiling & reserved credit used consistently by reservation, warnings, auto-end, `oldNaturalEndMs`, and sweeper. Example: 30-min planned meeting with 60 available reserves 60, can run up to 60 (warns 50/55, ends 60), and charges only actual elapsed minutes (e.g., 30 if ended at 30). Matches BRD `FR-PER-22/23/24`, `FR-MTG-16`, and existing `participant.service.test.ts:2096`. |
| **Rev 4 Point 3** | **30s Transition Job vs 60s Sweeper Recovery** | **Explicitly Distinguished & Bounded (§11.3)** | Normal path: delayed BullMQ `meeting.auto_end` job fires at `T_handoff + 30s`. Recovery path: 60s `reconcileStaleLiveMeetings` checks durable `transitionEndMs = actualEndedAt + 30_000` (re-enqueues if `< transitionEndMs`, ends immediately if `>= transitionEndMs`). Typical recovery lag under healthy worker is `0..60s` past +30s (`~30..90s` after `T_handoff`), with explicit non-guarantee during worker/DB outages. Frozen `actualEndedAt = T_handoff` guarantees recovery delay NEVER bills the customer. |
| **Rev 5 Point 1** | **Old regular `meeting.auto_end` during 30s grace period** | **Explicit Safe No-Op Guard (§5.2, §10.2, §10.3, §12.5)** | In `processMeetingAutoEndJob`: when `!job.data.isTransitionEnd && meeting.actualEndedAt !== null`, treat as a **safe no-op** so a previously scheduled regular auto-end job (e.g., firing at `11:00:00` after a `10:59:50` continuation) cannot prematurely close `oldMeeting` during its 30s grace window. Only `isTransitionEnd: true` or `reconcileStaleLiveMeetings` (at/after `actualEndedAt + 30_000`) auto-ends `oldMeeting`; manual end & `room_finished` keep preserving frozen `actualEndedAt = T_handoff`. |
| **Rev 5 Point 2** | **Sweeper handling of `newMeeting` during 30s grace window** | **Explicit Valid Pre-Billable Guard (§5.2, §10.2, §11.3, §12.6)** | In `reconcileStaleLiveMeetings`: a `live` meeting with `actualEndedAt === null && actualStartedAt > now` is a **valid** newly-continued meeting in its pre-billable 30s grace period — it must NOT be classified as invalid/stale and must NOT be ended by the sweeper (zero credit deducted, reservation intact). |
| **Rev 6** | **`max_concurrent` continuation-grace eligibility** | **Shared Active-Concurrency Invariant (§5.2, §7.6, §8.1, §10.2, §12.7)** | One shared counting helper `meetingRepository.countActiveConcurrentMeetings(tx, tenantId, { excludeMeetingId? })` + `assertConcurrentCapacityInTx` used across **all 4 capacity paths** (Instant Create, Scheduled Start, Co-host Start, Continuation): counts `status = 'live' AND actualEndedAt IS NULL` only. Excludes termination/transition rows (`status = 'live' AND actualEndedAt IS NOT NULL`, whether inside or past the 30s grace window) and counts active rows including newly-continued pre-billable meetings (`actualEndedAt IS NULL && actualStartedAt > now`). Zero schema/table changes; preserves all 30s grace billing, reservation, and lifecycle rules. |

### 3.1 Explicitly Tracked External / Commercial Dependencies
1. **`personal_meeting_hours` Commercial Price (`Q-01`):** No commercial price defined in BRD v1.8; seeded `isActive: false` (never sellable at `0` EGP) until Finance/Product confirms a positive price and staff activates it.
2. **Real SFU Adapter Transport Security (`[REAL-SFU]`, `Architecture §20`):** Only `FakeMediaServer` exists today; encrypted room-channel transport must be verified when the real SFU adapter is implemented (§9.4).

---

## 4. Existing Functionality and Components to Reuse

- `src/modules/meetings/meetings/meeting.policy.ts` (`resolveMeetingPolicy`) — extend with `recordingAllowed: boolean`.
- `src/modules/meetings/participants/participant.service.ts` & `participant.repository.ts` — shared `endLiveMeetingInTx`, `assertAndReservePersonalCreditInTx`, `calculateParticipantMinutes`, `firstDayOfMonthUtc`, `formatMonthString`.
- `src/modules/meetings/meetings/meeting.service.ts` & `meeting.repository.ts` — create/read/update/joinLink helpers.
- `src/modules/billing/index.ts` — `get`, `getResolved`, `getAddonQuantity`, `getLivePlanCodeForProduct`, `getAddonEntitlementDeltaTotal`.
- `src/modules/catalog/index.ts` — `planRepository.findActiveByCode("personal_plus")`, `addonRepository.findActiveByCode("personal_meeting_hours")`, `isAddonEligibleForPlan`.
- `src/integrations/media-server/index.ts` — `createRoom`, `sendMessage`, `closeRoom`, `issueJoinToken`.
- `src/core/queue/queues.ts` (`queues.meetings`) — `"meeting.warning"` and `"meeting.auto_end"` job names.
- `src/modules/meetings/recordings/recording.routes.ts` — existing server-side `requireEntitlement("recording.enabled")` guard (`§11.4`).

---

## 5. Files / Modules to Create or Modify and Their Responsibilities

### 5.1 New Files
| File | Responsibility |
|---|---|
| `src/modules/meetings/meetings/meeting-duration.schedule.ts` | Pure shared helper (zero circular imports): explicit plan-based warning offset resolver (`PersonalFree`/`PersonalPlus` -> `[10, 5]`, `PersonalPro` & `Workspace` -> `[10]`), deterministic BullMQ `jobId` builders (`meeting-warning-<id>-<lifecycleKey>-<remainingMinutes>m`, `meeting-auto-end-<id>-<lifecycleKey>`, `meeting-auto-end-<id>-<lifecycleKey>-transition`), remaining-delay calculation (`targetFireAt - now`, skipping past warnings), and `scheduleMeetingDurationJobs` / `scheduleContinuationTransitionEndJob` using `removeOnComplete: { age: 24 * 3600 }`. |
| `src/modules/meetings/meetings/meeting-personal-rules.test.ts` | Comprehensive Jest suite (fake clock + `FakeMediaServer` + stateful transaction harness) covering all tests in §12. |

### 5.2 Modified Files
| File | Responsibility / Planned Changes |
|---|---|
| `src/modules/meetings/meetings/meeting.policy.ts` | Add `recordingAllowed: boolean` (`recording.enabled === "true"`). |
| `src/modules/meetings/meetings/meeting.schemas.ts` | Add `continueMeetingSchema` (`z.object({ title: z.string().trim().min(1).max(200).optional(), plannedMinutes: z.number().int().positive().optional() }).strict()`). |
| `src/modules/meetings/meetings/meeting.repository.ts` | Accept optional `continuedFromId` & `maxDurationMinutes` in `CreateMeetingData`/`createWithInvites`; add shared `countActiveConcurrentMeetings(tx, tenantId, opts?: { excludeMeetingId?: string })` counting strictly `where: { tenantId, status: "live", actualEndedAt: null, ...(excludeMeetingId ? { id: { not: excludeMeetingId } } : {}) }` (`Rev 6`); add `findLiveContinuation(tx, tenantId, continuedFromId)` and `sumReservedPersonalMinutesInMonth(tx, tenantId, hostUserId, monthStart, nextMonthStart, excludeMeetingId?)`. |
| `src/modules/meetings/meetings/meeting.service.ts` | (1) Instant Create: acquire `tenants FOR UPDATE`, enforce `assertConcurrentCapacityInTx(tx, tenantId)` (`Rev 6`), run `assertAndReservePersonalCreditInTx` (`available > 0`, `plannedMinutes <= effectiveMax`), insert `status = "live"`, `actualStartedAt = now`, `maxDurationMinutes = effectiveMax`, schedule duration jobs post-commit (`Clarification A`, `TD1`). (2) Scheduled/Recurring Create & Update: validate Personal `available > 0` and `plannedMinutes <= min(planMax, available)` without creating a reservation. (3) Enrich `MeetingResult` with `continuedFromId`, `maxDurationMinutes`, `effectiveMaxMinutes`, `remainingCreditMinutes`, `reservedCreditMinutes`, `creditWarningBeforeStart`, `recordingAllowed`, `recordingLockedReason`, `maxVideoQuality`. (4) Implement `continueMeeting(ctx, meetingId, input)` enforcing the **free 30-second grace period** (§7.5) and **shared active-concurrency invariant** (§7.6): `tenants FOR UPDATE -> oldMeeting FOR UPDATE`, verify Personal (`409 NOT_PERSONAL_TENANT`), host (`403`), `status === "live"` (`409`), `oldMeeting.actualEndedAt === null` (not already in grace period -> `409`), `now >= oldMeeting.actualStartedAt` (not itself in grace period -> `409`), `now < oldNaturalEndMs` (`409` expired), no live continuation (`409`), `assertConcurrentCapacityInTx(tx, tenantId, { excludeMeetingId: oldMeeting.id })` (`403 LIMIT_REACHED` if active other count `>= maxConcurrent`, excluding `actualEndedAt IS NOT NULL` transition rows); freeze `oldMeeting.actualEndedAt = T_handoff` and shrink `oldMeeting.maxDurationMinutes = B_old = calculateParticipantMinutes(T_old_start, T_handoff)`; compute `availableForNew` in `firstDayOfMonthUtc(T_grace_end)` (`T_grace_end = T_handoff + 30_000 ms`) & validate `plannedMinutes <= effectiveMaxForNew`; insert live linked `newMeeting` with `actualStartedAt = T_grace_end`, `maxDurationMinutes = effectiveMaxForNew`, `continuedFromId = oldMeeting.id`; post-commit broadcast `meeting_continued` (`{ oldMeetingId, newMeetingId, title, joinLink }`, tracking `broadcastDelivered`, redacted warning on failure without rollback), schedule 30s transition `meeting.auto_end` for `oldMeeting`, and schedule duration jobs for `newMeeting`. |
| `src/modules/meetings/meetings/meeting.controller.ts` | Add `continueMeetingController` (`201 Created`). |
| `src/modules/meetings/meetings/meeting.routes.ts` | Mount `POST /:id/continue` behind `requireStatus()`, `requireRole("meetings.create")`, `requireEntitlement("meetings.enabled")`, `validate({ params: meetingIdParamSchema, body: continueMeetingSchema })`. |
| `src/modules/meetings/participants/participant.service.ts` | (1) Add shared `assertConcurrentCapacityInTx(tx, tenantId, opts?: { excludeMeetingId?: string })` delegating to `meetingRepository.countActiveConcurrentMeetings` (`status = 'live' AND actualEndedAt IS NULL`; zero circular imports since `meeting.repository.ts` imports only `@prisma/client` & `core/db/client.ts`) and replace raw `tx.meeting.count({ where: { tenantId, status: "live" } })` in `startMeetingByHost` (L617) and `joinCoHost` (L773) (`Rev 6`). (2) Add shared `endLiveMeetingInTx(tx, params)` (`tenants FOR UPDATE -> meetings FOR UPDATE -> conditional status='live'->'ended' -> preserve pre-stamped actualEndedAt if <= now else now -> close participants -> stop active recordings -> commit actual credit via calculateParticipantMinutes(actualStartedAt, billableEndAt) -> emit outbox`) used by all 5 end paths (`Clarification E`, `Rev 4 Point 1`). (3) Add shared `assertAndReservePersonalCreditInTx(tx, params)` used by all 4 reservation/start paths (`Clarifications A/B/E`): checks `available <= 0` -> `403 MEETING_CREDIT_EXHAUSTED`, computes `effectiveMaxMinutes = Math.min(planMax, available)` (`Q4 Option B`), rejects `plannedMinutes > effectiveMaxMinutes` -> `422 MEETING_TOO_LONG { maxMinutes: effectiveMaxMinutes }` (`Clarification B`). (4) Extend `resolveHostCreditLimits`: Personal `extraMinutes` via `getAddonEntitlementDeltaTotal` (paid Personal only, no double multiplication), `personalPlanCode` via `getLivePlanCodeForProduct`, `canBuyMore` from live catalog `isActive && priceMonthlyPiasters > 0n` + `isAddonEligibleForPlan`, and `personal_plus` catalog lookup for `upgradeOffer`. (5) Fix mid-month upgrade allowance precedence (`limits.allowanceMinutes` when `hasConfiguredEntitlement`). (6) Enrich `MEETING_CREDIT_EXHAUSTED` & `GET /api/v1/meetings/credit` with `reservedMinutes`/`reserved_minutes`, `availableMinutes`/`available_minutes`, `resetsAt`, `maxMeetingMinutes`, `canBuyMore`, `addonCode`, `canJoinOtherMeetings: true`, `upgradeOffer`. (7) Update `startMeetingByHost` & `joinCoHost`: reserve only on `scheduled -> live`, enforce `MEETING_TOO_LONG`, schedule via `meeting-duration.schedule.ts` with explicit plan tier (`Q3`, `TD2`). (8) Switch participant-capacity throws in `startMeetingByHost`, `joinCoHost`, `joinColleague` to `MEETING_FULL` (`Q1 Option A`). |
| `src/modules/meetings/waiting-room/waiting-room.service.ts` | Switch participant-capacity throws in `joinDirectGuest` & `admitGuest` from `LIMIT_REACHED` to `MEETING_FULL` (`403`, preserving `{ key: "meetings.max_participants", limit }` and `meeting_full` room message) (`Q1 Option A`). |
| `src/modules/meetings/meetings.jobs.ts` | Extend `MeetingDurationJobData` with `remainingMinutes?: number` and `isTransitionEnd?: boolean`. Update `processMeetingWarningJob` to check `status === "live"`, `actualEndedAt === null` (skip if in grace period), `lifecycleKey`, and no live continuation, then send `mediaServer.sendMessage(meetingId, { type: "meeting_ending_soon", payload: { meetingId, remainingMinutes, endsAt, maxDurationMinutes, canContinue } })`. In `processMeetingAutoEndJob`, add explicit grace-period guard (`Rev 5 Point 1`): when `!job.data.isTransitionEnd && meeting.actualEndedAt !== null`, return as a **safe no-op** so an already-scheduled regular `meeting.auto_end` job cannot prematurely kill `oldMeeting` during its 30s grace window (only `isTransitionEnd: true` or sweeper after `actualEndedAt + 30_000` auto-ends `oldMeeting`). Route eligible auto-ends (regular & 30s transition) through shared `endLiveMeetingInTx`. |
| `src/modules/meetings/meetings.sweeper.ts` | Sort live meetings by `(tenantId ASC, id ASC)`; (1) recognize meetings in continuation grace period (`status === "live" && actualEndedAt !== null`) with durable deadline `transitionEndMs = actualEndedAt.getTime() + 30_000` (end immediately via `endLiveMeetingInTx` if `now >= transitionEndMs`, or re-enqueue missing transition job if `< transitionEndMs`, never charging grace/recovery delay); (2) explicitly guard newly-continued pre-billable meetings (`status === "live" && actualEndedAt === null && actualStartedAt instanceof Date && actualStartedAt.getTime() > now.getTime()`, `Rev 5 Point 2`) as **valid** live meetings — never classify them as invalid/stale and never end them (preserve live status & reservation; still ensure their future-anchored duration jobs exist); (3) route all overdue/invalid live terminations through shared `endLiveMeetingInTx`; recover missing warning/auto-end jobs for normal live meetings using `meeting-duration.schedule.ts` with explicit Personal plan classification (`Q3`, `TD2`, `Rev 4 Point 3`). |
| `src/modules/meetings/media-server.webhook.ts` | Route `room_finished` through shared `endLiveMeetingInTx` (`tenants FOR UPDATE -> meetings FOR UPDATE -> WHERE id = ? AND status = 'live'`, NO `actualStartedAt ?? now` fallback) so never-started `scheduled`/`cancelled` meetings are never ended or credited (`§11.2`). |
| `src/core/errors/messages.en.ts` & `messages.ar.ts` | Neutralize `MEETING_CREDIT_EXHAUSTED` English & Arabic copy (`TD3`). |
| `src/core/logger/logger.ts` | Mask `/meetings/join/:joinToken` -> `/meetings/join/[REDACTED]` in `maskInvitationTokenInUrl` and add `"joinToken"`, `"*.joinToken"`, `"joinLink"`, `"*.joinLink"` to `LOG_REDACT_PATHS` (`SR-1 Option 1`). |
| `prisma/seed/catalog.seed.ts` & `prisma/seed/platform.seed.ts` | *(Prepared source only; never run `db:seed` in Stage 2)* Add `personal_meeting_hours` (`product: "personal"`, `unit: "per_unit"`, `meetings.monthly_credit_minutes: "300"`, `isActive: false`, `TODO(Q-01)`) and `personal_meeting_hours: ["personal_plus", "personal_pro"]` in `catalog.addon_plan_eligibility` (`Q2`). |
| `src/modules/meetings/meetings.service.complete.test.ts` | Update Edge Case 5 assertion from `LIMIT_REACHED` to `MEETING_FULL` (`Q1 Option A`). |

---

## 6. Integrations and Dependencies

- **Zero Circular Dependencies (`npm run check:circular`):**
  - `meeting-duration.schedule.ts` imports ONLY `core/queue/queues.ts`, `core/logger/logger.ts`, and `@prisma/client`.
  - `meeting.service.ts` -> `participant.service.ts` stays strictly one-way (`participant.service.ts` never imports `meeting.service.ts`).
  - `meetings/*` -> `billing/index.ts`, `catalog/index.ts`, `identity/index.ts`, `platform/index.ts`, `integrations/media-server/index.ts` (public exports only).
- **Worker (`src/apps/worker.ts`):** Already dispatches `QUEUE_NAMES.MEETINGS` `"meeting.warning"` and `"meeting.auto_end"` — zero new queues or job types.

---

## 7. Database, Reservation Lifecycle, Field Semantics, Rounding & Free 30-Second Transition Accounting

### 7.1 Database & Prisma Schema
- **Zero schema changes and zero new migrations required** (Confirmed Reservation Option 1 — Meeting-Row Reservation Model).
- Seed files (`catalog.seed.ts`, `platform.seed.ts`) are prepared in source only; `db:seed`, `prisma migrate`, and `prisma generate` are **not** executed in Stage 2.

### 7.2 Explicit Single-Transition Reservation Lifecycle (Clarification A)
A Personal meeting holds an active credit reservation **if and only if** its `meetings` row satisfies:
`status = 'live' AND actual_started_at IS NOT NULL AND max_duration_minutes IS NOT NULL`.

| Meeting Flow | Authoritative Reservation Transition | Reservation Behavior | Repeated Call / Never-Started Safety |
|---|---|---|---|
| **Instant Create** (`POST /api/v1/meetings`, `kind = "instant"`) | Creation transaction (`status: "live"`, `actualStartedAt: now`, `maxDurationMinutes: effectiveMax`) | Reserves `effectiveMax` immediately in `firstDayOfMonthUtc(now)` under `tenants FOR UPDATE`. | Subsequent `POST /:id/start` sees `status === "live"` -> seats host & issues token only, **never** re-reserves or changes `actualStartedAt`/`maxDurationMinutes`. |
| **Scheduled / Recurring Create** (`POST /api/v1/meetings`, `kind = "scheduled" \| "recurring"`) | None at create (`status = "scheduled"`, `actualStartedAt = null`, `maxDurationMinutes = null`) | Validates `available > 0` and `plannedMinutes <= min(planMax, available)` without reserving. | If cancelled or never started -> `0` reserved, `0` consumed. |
| **Scheduled Start / Co-host Start** (`POST /:id/start`, `POST /:id/join-cohost`) | `status: "scheduled" -> "live"` transition under `tenants FOR UPDATE -> meetings FOR UPDATE` | Recomputes `available`, rejects `<= 0` (`MEETING_CREDIT_EXHAUSTED`) or `plannedMinutes > effectiveMax` (`MEETING_TOO_LONG`), writes `status = "live"`, `actualStartedAt = now`, `maxDurationMinutes = effectiveMax`. | Second/concurrent start sees `status === "live"` -> idempotent seat/token re-issuance, **never** double-reserves. |
| **Continuation** (`POST /:id/continue`) | Creation transaction of `newMeeting` (`kind = "instant"`, `status = "live"`, `actualStartedAt = T_handoff + 30s`, `maxDurationMinutes = effectiveMaxForNew`, `continuedFromId = oldMeeting.id`) | In ONE locked transaction (`tenants FOR UPDATE -> oldMeeting FOR UPDATE`), freezes `oldMeeting.actualEndedAt = T_handoff`, shrinks `oldMeeting.maxDurationMinutes = B_old` (excluding the 30s grace period), computes `availableForNew` in `firstDayOfMonthUtc(T_handoff + 30s)`, and reserves `effectiveMaxForNew` on `newMeeting` immediately. | Subsequent `POST /:newId/start` sees `status === "live"` -> seats host & issues token only, **never** double-reserves. |

### 7.3 Exact Meaning of `plannedMinutes` vs `maxDurationMinutes` & Actual-Start Validation (Clarification B & Rev 4 Point 2)

| Field | Exact Meaning & Role | Used By |
|---|---|---|
| **`plannedMinutes`** | The host's **scheduled / expected duration** (display on calendar/meetings list, `.ics` `DURATION`, and upper-bound validation input). **Never silently modified or shortened by the backend.** | `.ics` invite generation, UI display, and validation `plannedMinutes <= effectiveMaxMinutes` at create (`instant`/`scheduled`/`recurring`), `PATCH`, actual start (`startMeetingByHost`/`joinCoHost`), and explicit `plannedMinutes` on `continue`. Exceeding rejects with `422 MEETING_TOO_LONG { maxMinutes: effectiveMaxMinutes }`. |
| **`maxDurationMinutes`** (`= effectiveMaxMinutes = Math.min(planMaxMinutes, availableMinutes)`) | The **single authoritative hard runtime ceiling and active credit reservation** for a live meeting (per BRD `FR-PER-22`, `FR-PER-23`, `FR-PER-24`, `FR-MTG-16`, and existing `participant.service.ts` / `participant.service.test.ts:2096`). | **All** runtime enforcement & accounting consistently: (1) Credit reservation while `status = 'live'`, (2) Warning scheduling (`actualStartedAt + (maxDurationMinutes - offset) * 60_000`), (3) Auto-end (`actualStartedAt + maxDurationMinutes * 60_000`), (4) Natural-end continuation eligibility (`oldNaturalEndMs = actualStartedAt + maxDurationMinutes * 60_000`), and (5) Sweeper overdue check. |

**Concrete Example (30-minute planned meeting with 60 available minutes on Personal Free):**
- Host creates a meeting with `plannedMinutes = 30` when `availableMinutes = 60` (`planMaxMinutes = 60`):
  - Validation passes (`30 <= 60`); `plannedMinutes` stays `30` (never altered).
  - At actual start, `effectiveMaxMinutes = min(60, 60) = 60` -> persists `maxDurationMinutes = 60` and reserves `60` minutes.
  - **Can the meeting run past 30 minutes?** **Yes — up to 60 minutes** (matches BRD `FR-PER-22` *"الاجتماع الواحد ينتهي آليًا بعد 60 دقيقة"*, `FR-PER-23` *"يُخصم بالوقت الفعلي ... لا من المدة المجدولة"*, `FR-MTG-16`, and existing `participant.service.test.ts:2096` where `plannedMinutes = 40` with `45` remaining persists `maxDurationMinutes = 45`). Warnings fire at T+50 and T+55; auto-end fires at T+60.
  - If the host ends on schedule at 30 minutes, only **`30` minutes** are committed to `meeting_credit_usage` and the remaining **`30` minutes** of the reservation are immediately released!
- **Insufficient balance at actual start (`Clarification B`):**
  - If a host scheduled `plannedMinutes = 60` when `available = 300`, and before actual start their balance dropped to `available = 30`:
    - `effectiveMaxMinutes = min(60, 30) = 30`.
    - Because `plannedMinutes (60) > effectiveMaxMinutes (30)`, actual start rejects with **`422 MEETING_TOO_LONG { maxMinutes: 30 }`** (never silently shortened).
- *(One-click `POST /:id/continue` with empty body `{}` has no user-supplied `plannedMinutes`, so `newMeeting.plannedMinutes` defaults to `Math.min(oldMeeting.plannedMinutes, effectiveMaxForNew)`; if the caller explicitly supplies `plannedMinutes > effectiveMaxForNew`, it rejects with `422 MEETING_TOO_LONG { maxMinutes: effectiveMaxForNew }`.)*
- *(Explicit conflict note: If product ever wants `plannedMinutes` to hard-kill a meeting at minute 30 instead of the plan/credit ceiling `effectiveMaxMinutes`, that would conflict with BRD `FR-PER-22`/`FR-PER-23`/`FR-MTG-16` and existing `participant.service.test.ts:2096`, and would require an explicit product-rule override before Stage 2.)*

### 7.4 Reservation & Actual-Usage Rounding Policy (Clarification C)
- **Authoritative Helper:** `calculateParticipantMinutes(startedAt: Date, endedAt: Date)` in `src/modules/meetings/participants/participant.repository.ts:20-22`:
  ```ts
  Math.max(0, Math.ceil((endedAt.getTime() - startedAt.getTime()) / 60_000))
  ```
- **Exact Rule:** Partial minutes are charged as full integer minutes (`Math.ceil`), clamped at `>= 0`:
  - `0 ms` -> `0` min; `1 ms .. 60,000 ms` -> `1` min; `60,001 ms .. 120,000 ms` -> `2` min; `59m 59s` -> `60` min; `60m 00s` -> `60` min.
- **Uniform Application:** Every end path (Manual End, Webhook `room_finished`, Auto-End, 30s Continuation Transition End, and Sweeper) delegates to `endLiveMeetingInTx`, committing `calculateParticipantMinutes(actualStartedAt, billableEndAt)` while simultaneously releasing the meeting's reservation (`status: 'live' -> 'ended'`).

### 7.5 FREE 30-Second Continuation Transition Grace Period — Exact Timestamps & Numerical Example (Rev 4 Point 1)

**Mandatory Billing Invariant:** The 30-second continuation grace window $[T_{\text{handoff}},\; T_{\text{grace\_end}})$ where $T_{\text{grace\_end}} = T_{\text{handoff}} + 30{,}000\text{ ms}$ is **100% FREE** — it is NEVER charged to `oldMeeting`, NEVER charged to `newMeeting`, NEVER included in `calculateParticipantMinutes` or reservation shrink calculations, and NEVER causes an extra minute charge at minute boundaries or during delayed recovery.

**Exact Zero-Migration Timestamp Boundaries:**
1. **At $T_{\text{handoff}}$ (inside `continueMeeting`'s locked transaction):**
   - **Old Meeting (`oldMeeting`):**
     - `status` stays `"live"` during the 30-second grace window so attendees receive `meeting_continued` and transition smoothly.
     - **`actualEndedAt` is stamped immediately to $T_{\text{handoff}}$** (durable non-billable transition marker: in this codebase, `status = 'live' AND actualEndedAt IS NOT NULL` uniquely identifies a meeting in its free 30-second continuation grace period).
     - Exact billable minutes of `oldMeeting` are immediately frozen at:
       $$B_{\text{old}} = \text{calculateParticipantMinutes}(T_{\text{old\_start}},\; T_{\text{handoff}})$$
     - `oldMeeting.maxDurationMinutes` (its live reservation) is shrunk strictly to **$B_{\text{old}}$** (0 ms of the 30s grace period included!).
   - **New Meeting (`newMeeting`):**
     - `kind = "instant"`, `status = "live"` (host and attendees can enter `newMeeting` immediately during the grace window), `continuedFromId = oldMeeting.id`, `startsAt = T_handoff`.
     - **`actualStartedAt = T_grace_end = new Date(T_handoff.getTime() + 30_000)`** — `newMeeting`'s billable clock begins **strictly after** the free 30-second grace period finishes!
     - `availableForNew` is computed in `firstDayOfMonthUtc(T_grace_end)` (which includes `oldMeeting`'s shrunk $B_{\text{old}}$ reservation iff `oldMeeting` and `newMeeting` share the same UTC month; cleanly isolated across a month boundary).
     - `newMeeting.maxDurationMinutes = effectiveMaxForNew = Math.min(planMaxMinutes, availableForNew)` (reserves `effectiveMaxForNew` immediately in `firstDayOfMonthUtc(T_grace_end)`).
2. **When `oldMeeting` ends** (manually at $T_{\text{handoff}} + 5\text{s}$, via 30s transition job at $T_{\text{handoff}} + 30\text{s}$, via `room_finished`, or via sweeper at $T_{\text{handoff}} + 89\text{s}$):
   - `endLiveMeetingInTx` sees `meeting.actualEndedAt !== null && meeting.actualEndedAt <= now`, preserves `actualEndedAt = T_handoff`, commits `calculateParticipantMinutes(T_old_start, T_handoff)` = **$B_{\text{old}}$** ONCE, and releases `oldMeeting`'s $B_{\text{old}}$ reservation.
3. **When `newMeeting` ends** at $T_{\text{new\_end}}$:
   - If $T_{\text{new\_end}} \le T_{\text{grace\_end}}$ (ended during the 30s grace period): `calculateParticipantMinutes(T_grace_end, T_new_end) = 0` minutes (completely FREE!).
   - If $T_{\text{new\_end}} > T_{\text{grace\_end}}$: commits `calculateParticipantMinutes(T_grace_end, T_new_end)` — strictly post-grace real time, zero grace period charged!
   - `newMeeting`'s warnings (`actualStartedAt + (maxDuration - 10)m`, `actualStartedAt + (maxDuration - 5)m`) and auto-end (`actualStartedAt + maxDuration * 60_000`) are anchored to `actualStartedAt = T_grace_end`, giving the customer the **full** `maxDurationMinutes` of billable meeting time after the free 30-second grace period!

**Concrete Numerical Example (Crossing a Minute Boundary):**
- **Initial State:** Personal Free host (`allowance = 300` min, `used = 204` min -> `96` min available).
- **`10:00:00`:** Host starts `Meeting A` (`plannedMinutes = 60`, `maxDurationMinutes = 60`, `actualStartedAt = 10:00:00`, `actualEndedAt = null`). Reserved = `60`; available = `36`.
- **`10:55:45` ($T_{\text{handoff}}$):** Host clicks `POST /api/v1/meetings/:id/continue` (15 seconds before the `10:56:00` minute boundary!):
  - **Free 30s grace window:** `10:55:45` -> `10:56:15` (crosses `10:56:00`!).
  - **`Meeting A` (old):** `status` stays `"live"`, `actualEndedAt` frozen at `10:55:45`, reservation `maxDurationMinutes` shrunk to $B_{\text{old}} = \lceil (55\text{m }45\text{s}) / 60\text{s} \rceil =$ **`56` min** (NOT `57`!).
  - **Available for `Meeting B`:** `300 - 204 - 56 =` **`40` min** (full `40` min, NOT `39`!).
  - **`Meeting B` (new):** created `status = "live"`, `continuedFromId = Meeting A.id`, `actualStartedAt = 10:56:15` ($T_{\text{grace\_end}}$), `maxDurationMinutes = 40`. Active reservations = `56 (A) + 40 (B) = 96`; available = `0`.
- **`10:56:15` (normal 30s transition job) — OR `10:57:10` (delayed sweeper recovery):**
  - `Meeting A` transitions `live -> ended`, preserves `actualEndedAt = 10:55:45`, commits **`56` min** (`used = 204 + 56 = 260`), releases `Meeting A`'s `56`-min reservation. `Meeting B` still reserves `40`; available remains `0`.
- **`11:06:15`:** Host ends `Meeting B` after 10 minutes of post-grace call time:
  - `Meeting B` transitions `live -> ended`, commits `calculateParticipantMinutes(10:56:15, 11:06:15) =` **`10` min** (`used = 260 + 10 = 270`), releases `Meeting B`'s `40`-min reservation (30 unused min returned; final available = `300 - 270 = 30` min).
- **Billing Proof:** Old billable = **`56` min** (`10:00:00 -> 10:55:45`) | 30s grace (`10:55:45 -> 10:56:15`) = **`0` min (FREE)** | New billable = **`10` min** (`10:56:15 -> 11:06:15`) | Total deducted = **`66` min** (`204 -> 270`).

### 7.6 `max_concurrent` Active-Concurrency Invariant & Continuation-Grace Semantics (Rev 6)

**Mandatory Counting Invariant (Zero New Fields or Tables):**
Because an old continued meeting intentionally remains `status = 'live'` with `actualEndedAt = T_handoff` during its 30-second grace period (and temporarily longer if its transition job or sweeper is delayed), `max_concurrent` MUST distinguish **active** live meetings from **termination-transition** live meetings using the existing `actual_ended_at` column:
- **`status = 'live' AND actual_ended_at IS NOT NULL`:** Meeting is in its continuation termination-transition state. It **MUST NOT** count as an active concurrent meeting — neither during `[T_handoff, T_handoff + 30s)` nor during delayed transition-job / sweeper recovery past `+30s`. (Its frozen `B_old` credit reservation and frozen `T_handoff` billing remain completely unchanged.)
- **`status = 'live' AND actual_ended_at IS NULL`:** Meeting is an active concurrent meeting and **MUST** count against `max_concurrent` — **including** a newly-continued meeting (`Meeting B`) whose `actualStartedAt = T_handoff + 30s > now` during its free 30-second pre-billable grace period.

**Single Shared Counting & Enforcement Helpers (Zero Circular Dependencies):**
- `meetingRepository.countActiveConcurrentMeetings(tx, tenantId, opts?: { excludeMeetingId?: string })` in `src/modules/meetings/meetings/meeting.repository.ts`:
  ```ts
  tx.meeting.count({
    where: {
      tenantId,
      status: "live",
      actualEndedAt: null,
      ...(opts?.excludeMeetingId ? { id: { not: opts.excludeMeetingId } } : {}),
    },
  });
  ```
- `assertConcurrentCapacityInTx(tx, tenantId, opts?: { excludeMeetingId?: string })` in `src/modules/meetings/participants/participant.service.ts`: resolves `meetings.max_concurrent` (fallback `1`), calls `meetingRepository.countActiveConcurrentMeetings(tx, tenantId, opts)`, and throws `new AppError("LIMIT_REACHED", 403, { key: "meetings.max_concurrent", limit: maxConcurrent })` when `activeConcurrentCount >= maxConcurrent`.

**Consistent Usage Across All 4 `max_concurrent` Capacity Paths:**
| Capacity Path | Shared Call (Inside `tenants FOR UPDATE`) | Effect |
|---|---|---|
| **1. Instant Create** (`POST /api/v1/meetings`, `kind = "instant"`) | `assertConcurrentCapacityInTx(tx, tenantId)` | Counts all `status = 'live' AND actualEndedAt IS NULL` (including pre-billable continuations); ignores transition-state rows (`actualEndedAt IS NOT NULL`). |
| **2. Scheduled Start** (`POST /api/v1/meetings/:id/start`, `scheduled -> live`) | `assertConcurrentCapacityInTx(tx, tenantId)` | Replaces raw `tx.meeting.count({ where: { tenantId, status: "live" } })` (`participant.service.ts:617`); exact same invariant. |
| **3. Co-host Start** (`POST /api/v1/meetings/:id/join-cohost`, `scheduled -> live`) | `assertConcurrentCapacityInTx(tx, tenantId)` | Replaces raw `tx.meeting.count({ where: { tenantId, status: "live" } })` (`participant.service.ts:773`); exact same invariant. |
| **4. Continuation** (`POST /api/v1/meetings/:id/continue`) | `assertConcurrentCapacityInTx(tx, tenantId, { excludeMeetingId: oldMeeting.id })` | Narrow single-continuation exception: excludes `oldMeeting.id` (which is about to be frozen) AND excludes any prior transition-state meeting (`actualEndedAt IS NOT NULL`), while still counting any other active or pre-billable live meeting. |

**Required Scenario Verification (Scenarios A–D):**
- **Scenario A (Continuation after old meeting's grace period with delayed cleanup):** `max_concurrent = 1`. Meeting A was continued into Meeting B -> Meeting A has `status = 'live', actualEndedAt = T_handoff_AB` (transition job delayed). Meeting B reaches its billable start at `T_handoff_AB + 30s` (`status = 'live', actualEndedAt = null`). Host continues Meeting B into Meeting C: `assertConcurrentCapacityInTx(tx, tenantId, { excludeMeetingId: meetingB.id })` returns `0` (Meeting A excluded because `actualEndedAt !== null`) -> succeeds without false `LIMIT_REACHED`, while still enforcing ownership, Personal tenant, non-expired `now < oldNaturalEndMs`, credit (accounting for both frozen `B_A` and `B_B` reservations), and single-continuation uniqueness on Meeting B.
- **Scenario B (Independent creation/start while Meeting B is active):** `max_concurrent = 1`. Meeting A is in transition (`actualEndedAt !== null`), Meeting B is active (`status = 'live', actualEndedAt = null`). Independent Instant Create, Scheduled Start, or Co-host Start sees `activeConcurrentCount = 1 >= 1` -> rejected with `403 LIMIT_REACHED { key: "meetings.max_concurrent", limit: 1 }`.
- **Scenario C (New meeting `Meeting B` during its free 30s grace period):** `max_concurrent = 1`. `Meeting B` has `status = 'live', actualEndedAt = null, actualStartedAt = T_handoff + 30s > now`. `countActiveConcurrentMeetings` counts `Meeting B` (`1 >= 1`) -> any separate Instant Create, Scheduled Start, or Co-host Start is rejected with `403 LIMIT_REACHED { key: "meetings.max_concurrent", limit: 1 }`.
- **Scenario D (Delayed transition recovery past `T_handoff + 30s`):** Meeting A stays `status = 'live', actualEndedAt = T_handoff` beyond `T_handoff + 30s` because transition job and sweeper have not yet completed. Meeting A contributes `0` to `countActiveConcurrentMeetings` (does NOT block `max_concurrent`), and when cleanup eventually finishes, `endLiveMeetingInTx` preserves frozen `actualEndedAt = T_handoff` and bills strictly `B_old` (zero grace or recovery delay charged).

---

## 8. API Endpoints and Validation Changes

### 8.1 New Endpoint: `POST /api/v1/meetings/:id/continue`
- **Guards:** `requireAuth` -> `requireStatus()` -> `requireRole("meetings.create")` -> `requireEntitlement("meetings.enabled")` -> `validate({ params: meetingIdParamSchema, body: continueMeetingSchema })`.
- **Body (`.strict()`):** `{}` or `{ title?: string (1..200), plannedMinutes?: number (int > 0) }`.
- **Eligibility Checks (inside `tenants FOR UPDATE -> oldMeeting FOR UPDATE`):**
  1. Tenant-scoped `oldMeeting` exists (`404 NOT_FOUND` if missing or another tenant).
  2. Tenant kind is `"personal"` (`409 NOT_PERSONAL_TENANT` if business).
  3. Caller is `oldMeeting.hostUserId` (`403 FORBIDDEN` otherwise).
  4. `oldMeeting.status === "live"`, `oldMeeting.actualStartedAt instanceof Date`, and `oldMeeting.actualEndedAt === null` (not already ended or in a continuation grace period -> `409 CONFLICT`).
  5. `now.getTime() >= oldMeeting.actualStartedAt.getTime()` (cannot chain-continue a meeting still in its own 30s grace period -> `409 CONFLICT`).
  6. **Time eligibility (`Clarification D`):** `oldNaturalEndMs = oldMeeting.actualStartedAt.getTime() + (oldMeeting.maxDurationMinutes ?? planMax) * 60_000`. If `now.getTime() >= oldNaturalEndMs` -> reject with **`409 CONFLICT`** (`reason: "Meeting duration has already expired"`), even if `oldMeeting.status` is still `"live"`.
  7. **Single-continuation & `max_concurrent` narrow exception (`Q5.6`, `Clarification D`, `Rev 6`):**
     - `findLiveContinuation(tx, tenantId, oldMeeting.id)` must be `null` (else `409 CONFLICT`).
     - Call shared `assertConcurrentCapacityInTx(tx, tenantId, { excludeMeetingId: oldMeeting.id })` (`count(meetings WHERE tenantId = :tenantId AND status = 'live' AND actual_ended_at IS NULL AND id != :oldMeetingId) < maxConcurrent`, else `403 LIMIT_REACHED { key: "meetings.max_concurrent", limit: maxConcurrent }`). Prior transition-state meetings (`actual_ended_at IS NOT NULL`) do NOT falsely block continuation, while any other active or pre-billable (`actual_ended_at IS NULL`) live meeting still counts.
  8. **Free 30s grace period accounting (`Rev 4 Point 1`):**
     - `T_handoff = now`, `T_grace_end = new Date(now.getTime() + 30_000)`.
     - `B_old = calculateParticipantMinutes(oldMeeting.actualStartedAt, T_handoff)`.
     - Update `oldMeeting`: `{ actualEndedAt: T_handoff, maxDurationMinutes: B_old }`.
     - Compute `availableForNew` in `firstDayOfMonthUtc(T_grace_end)` (includes `B_old` iff same UTC month). If `<= 0` -> rollback & `403 MEETING_CREDIT_EXHAUSTED`.
     - `effectiveMaxForNew = Math.min(planMax, availableForNew)`. If `input.plannedMinutes !== undefined && input.plannedMinutes > effectiveMaxForNew` -> rollback & `422 MEETING_TOO_LONG { maxMinutes: effectiveMaxForNew }`.
  9. Insert `newMeeting` (`kind: "instant"`, `status: "live"`, `startsAt: T_handoff`, `actualStartedAt: T_grace_end`, `maxDurationMinutes: effectiveMaxForNew`, `plannedMinutes: input.plannedMinutes ?? Math.min(oldMeeting.plannedMinutes, effectiveMaxForNew)`, `continuedFromId: oldMeeting.id`, copying `title` [or override], `description`, `waitingRoom`, `colleaguesSkipWaiting`, `inviteLanguage`, `passcodeHash`).
- **Post-Commit Actions:**
  1. Broadcast `{ type: "meeting_continued", payload: { oldMeetingId, newMeetingId, title, joinLink } }` to `oldMeeting.id` (`broadcastDelivered: true | false`; on error, log redacted warning without rollback).
  2. Schedule 30-second transition `meeting.auto_end` job for `oldMeeting` (`jobId: meeting-auto-end-<oldId>-<oldLifecycleKey>-transition`, `delay: 30_000`, `isTransitionEnd: true`).
  3. Schedule warnings + auto-end jobs for `newMeeting` anchored to `newMeeting.actualStartedAt` (`T_grace_end`).
- **Success (`201 Created`):** Enriched `MeetingResult` + `previousMeetingEndsAt: T_grace_end.toISOString()` + `broadcastDelivered: boolean`.

### 8.2 Modified Endpoints
- **`POST /api/v1/meetings`:** Personal credit & `min(planMax, available)` enforced on all kinds; instant meetings reserve & schedule jobs under `tenants FOR UPDATE`; enriched `MeetingResult`.
- **`GET /api/v1/meetings/:id` & `PATCH /api/v1/meetings/:id`:** Enriched `MeetingResult` (including `recordingAllowed`, `recordingLockedReason: "available_in_plus"`, `maxVideoQuality`, `remainingCreditMinutes`, `reservedCreditMinutes`, `effectiveMaxMinutes`, `continuedFromId`); `PATCH` enforces `min(planMax, available)` on Personal `plannedMinutes`.
- **`GET /api/v1/meetings/credit`:** Preserves all existing fields and adds `reservedMinutes`/`reserved_minutes`, `availableMinutes`/`available_minutes`, `resetsAt`, `maxMeetingMinutes`, `canBuyMore`, `addonCode`, and (Personal Free) `upgradeOffer`.
- **`POST /api/v1/meetings/:id/start`, `/join-cohost`, `/join-colleague`, `/waiting-room/admit`, `/join/:joinToken`:** Capacity throws `403 MEETING_FULL { key: "meetings.max_participants", limit }` (`Q1 Option A`); start/co-host start re-validates `available` & rejects `plannedMinutes > effectiveMax` with `422 MEETING_TOO_LONG { maxMinutes }` (`Clarification B`).

---

## 9. Authentication, Authorization, Security, and Tenant Isolation

### 9.1 Auth, RBAC & Server-Side Enforcement
- All authenticated endpoints enforce `requireAuth`, `requireStatus()`, `requireRole(...)`, and `requireEntitlement(...)`.
- Frontend hints (`canContinue`, `recordingAllowed`, `recordingLockedReason`) are strictly informational:
  - `POST /api/v1/meetings/:id/continue` independently validates Personal tenant kind, host identity, live status, non-expired time (`now < oldNaturalEndMs`), credit, and single-continuation uniqueness.
  - `POST /api/v1/meetings/:id/recordings` independently enforces `requireEntitlement("recording.enabled")` (`403 FEATURE_NOT_IN_PLAN` on Personal Free even on direct API bypass).

### 9.2 Tenant Isolation
- All meeting queries/writes filter explicitly by `tenantId = ctx.actor.tenantId` and return `404 NOT_FOUND` on cross-tenant IDs.
- `GET /api/v1/meetings/credit` scopes strictly to `(ctx.actor.tenantId, ctx.actor.userId)`.
- `POST /webhooks/media-server` enforces HMAC-SHA256 `x-media-signature` verification.

### 9.3 BullMQ Job Hygiene (Architecture §13)
- `MeetingDurationJobData` carries only `{ meetingId, tenantId, lifecycleKey, remainingMinutes?, isTransitionEnd? }` — zero PII, zero tokens, zero links, zero secrets.

### 9.4 Confirmed SR-1 Security Controls (`meeting_continued` Payload & Log Redaction)
- **Approved Payload (SR-1 Option 1):** `{ oldMeetingId, newMeetingId, title, joinLink }`.
- **Hard Security Controls:**
  1. **No raw `joinToken` field and no `passcode`** in the room message payload (`passcodeHash`, `waitingRoom`, `colleaguesSkipWaiting` copied on the DB row).
  2. **Capability-URL Classification:** `joinLink` embeds the 256-bit guest-scoped `joinToken` (`role: "guest"` only — never host/co-host/privileged; revoked on meeting end/cancel and blocked by `isLocked`). Treat `joinLink` everywhere as a sensitive guest-access credential — never write it to application logs, audit logs, error details, or BullMQ job payloads.
  3. **Backend Log Redaction (`src/core/logger/logger.ts`):** Mask `/meetings/join/:joinToken` -> `/meetings/join/[REDACTED]` in `maskInvitationTokenInUrl` and add `"joinToken"`, `"*.joinToken"`, `"joinLink"`, `"*.joinLink"` to `LOG_REDACT_PATHS` (both production and non-production arrays).
  4. **Client Telemetry Guidance (documented in PR §7):** Frontend/client logging & analytics must redact `joinLink` and `/meetings/join/*` URLs.
  5. **Mandatory `[REAL-SFU]` Production Transport Gate:** Because only `FakeMediaServer` is implemented today (`src/integrations/media-server/index.ts`), encrypted SFU transport is **NOT** yet verified in production. Any future real SFU adapter implementing `mediaServer.sendMessage` MUST deliver over authenticated, encrypted (TLS/DTLS) channels strictly to admitted participants in `roomId`, must not log `payload.joinLink`, and must never treat transport encryption alone as making the link non-sensitive.

---

## 10. Concurrency Risks, Common Lock Order, Invariants & Retry Strategy (Clarification E)

### 10.1 Unified Lock Order Across All 8 Paths
Every operation affecting a Personal tenant's meeting balance/reservations acquires locks strictly in this top-down DAG order inside `withTransaction` (mail tables `L1`–`L8` are untouched; zero cycles possible):

```
[Optional outer single-path lock: system_locks (Sweeper only) OR meeting_client_references (Calendar create only)]
  1. SELECT id FROM tenants WHERE id = :tenantId FOR UPDATE
  2. SELECT id FROM meetings WHERE id = :meetingId AND tenant_id = :tenantId FOR UPDATE   (existing-meeting paths)
  3. meetings read/write (live reservation sum, `assertConcurrentCapacityInTx` active-concurrency check [`status = 'live' AND actual_ended_at IS NULL`], conditional live -> ended, or live insert/update)
  4. meeting_participants read/write (close left_at IS NULL or create seat) + stopActiveRecordingsForMeetingInTx
  5. meeting_credit_usage atomic increment + conditional alert_80/100_sent_at claim + outbox event
```

### 10.2 Per-Path Lock Verification Table (All 8 Balance-Affecting Paths)

| # | Path | Shared Helper | Exact Lock Sequence & Atomic Transition | Race Prevented |
|---|---|---|---|---|
| 1 | **Instant Create** (`POST /meetings`, `kind = "instant"`) | `assertConcurrentCapacityInTx` + `assertAndReservePersonalCreditInTx` | `[meeting_client_references if calendar]` -> `tenants FOR UPDATE` -> `assertConcurrentCapacityInTx(tx, tenantId)` (`status = 'live' AND actual_ended_at IS NULL`) -> sum live reservations + committed usage -> check `available > 0` & `plannedMinutes <= effectiveMax` -> insert `status = 'live', actualStartedAt = now, maxDurationMinutes = effectiveMax`. | Concurrent instant creates cannot overspend credit or exceed `max_concurrent`; delayed transition rows (`actualEndedAt IS NOT NULL`) never falsely block, while pre-billable `actualEndedAt IS NULL` continuations always count. |
| 2 | **Scheduled Start** (`POST /:id/start`) | `assertConcurrentCapacityInTx` + `assertAndReservePersonalCreditInTx` | `tenants FOR UPDATE` -> `meetings FOR UPDATE` -> if `status === 'scheduled'`: `assertConcurrentCapacityInTx(tx, tenantId)` (`status = 'live' AND actual_ended_at IS NULL`), recompute `available`, reject `<= 0` (`MEETING_CREDIT_EXHAUSTED`) or `plannedMinutes > effectiveMax` (`MEETING_TOO_LONG`), update `status = 'live', actualStartedAt = now, maxDurationMinutes = effectiveMax` -> seat host. If already `'live'`: seat/token only (no re-reserve). | Duplicate/concurrent start cannot double-reserve; concurrent end commits before start reads snapshot; consistent `max_concurrent` semantics with continuation grace state. |
| 3 | **Co-host Start** (`POST /:id/join-cohost`) | `assertConcurrentCapacityInTx` + `assertAndReservePersonalCreditInTx` | Identical to Scheduled Start (`assertConcurrentCapacityInTx(tx, tenantId)` + checking `meeting.hostUserId`'s credit when `status === 'scheduled'`). | Co-host + Host simultaneous start serializes on `tenants` & `meetings`; reserves once; consistent `max_concurrent` semantics. |
| 4 | **Continuation** (`POST /:id/continue`) | `assertConcurrentCapacityInTx` + `assertAndReservePersonalCreditInTx` | `tenants FOR UPDATE` -> `oldMeeting FOR UPDATE` -> verify Personal, host, `status === 'live'`, `actualEndedAt === null`, `now >= actualStartedAt`, `now < oldNaturalEndMs`, no live continuation, `assertConcurrentCapacityInTx(tx, tenantId, { excludeMeetingId: oldMeeting.id })` (`status = 'live' AND actual_ended_at IS NULL AND id != oldMeeting.id`) -> freeze `oldMeeting.actualEndedAt = T_handoff` & shrink `oldMeeting.maxDurationMinutes = B_old` -> compute `availableForNew` in `firstDayOfMonthUtc(T_grace_end)` & validate `plannedMinutes <= effectiveMaxForNew` -> insert linked live `newMeeting` with `actualStartedAt = T_grace_end`. | Double-click `continue` fails `409`; race with `endMeeting`/`auto_end` serializes so expired/ended meeting never continues; delayed prior transition row (`actualEndedAt IS NOT NULL`) does not cause false `LIMIT_REACHED`; zero double-counting and zero billing of the 30s grace period. |
| 5 | **Manual End** (`POST /:id/end`) | `endLiveMeetingInTx` | `tenants FOR UPDATE` -> `meetings FOR UPDATE` -> verify host/co-host -> conditional `UPDATE meetings SET status = 'ended', actual_ended_at = :billableEndAt, sync_version = sync_version + 1 WHERE id = ? AND status = 'live'` (preserving pre-stamped `actualEndedAt = T_handoff` if in grace period!) -> if `count === 1`: close participants, stop recordings, commit `calculateParticipantMinutes(actualStartedAt, billableEndAt)` (only if `actualStartedAt instanceof Date`), emit outbox. | Concurrent ends / webhook / auto-end commit & release reservation strictly once; manual end during 30s grace period never charges grace time. |
| 6 | **Webhook End** (`POST /webhooks/media-server` `room_finished`) | `endLiveMeetingInTx` | Fast non-locking lookup of `meeting.tenantId` by `roomId` (return 204 if missing or not `live`) -> enter TX -> `tenants FOR UPDATE` -> `meetings FOR UPDATE` -> `endLiveMeetingInTx` (`WHERE id = ? AND status = 'live'`, NO `actualStartedAt ?? now`, preserves frozen `T_handoff`). | Duplicate `room_finished`, race with `endMeeting`, or rogue `room_finished` on `scheduled`/`cancelled` meeting never double-charges or charges never-started meetings. |
| 7 | **Auto-End & 30s Transition End** (`processMeetingAutoEndJob`) | `endLiveMeetingInTx` | Fast non-locking lookup -> enter TX -> `tenants FOR UPDATE` -> `meetings FOR UPDATE` -> verify `status === 'live'` & `actualStartedAt.getTime() === lifecycleKey` -> **grace-period guard (`Rev 5 Point 1`):** if `!job.data.isTransitionEnd && meeting.actualEndedAt !== null`, return safe no-op -> otherwise `endLiveMeetingInTx` (preserves frozen `T_handoff`). | Stale job from prior lifecycle or race with manual end/webhook/other auto-end job is a safe no-op; old regular `meeting.auto_end` firing during the 30s grace window cannot kill `oldMeeting` early; delayed transition job never charges past `T_handoff`. |
| 8 | **Sweeper** (`reconcileStaleLiveMeetings`) | `endLiveMeetingInTx` | `system_locks FOR UPDATE NOWAIT` -> query `status = 'live'` sorted by `(tenantId ASC, id ASC)` -> (a) if `actualEndedAt !== null`: grace-period row (`transitionEndMs = actualEndedAt + 30s`), end via `endLiveMeetingInTx` if `now >= transitionEndMs` else re-enqueue missing transition job; (b) if `actualEndedAt === null && actualStartedAt > now` (`Rev 5 Point 2`): **valid pre-billable `newMeeting`**, NEVER classify as invalid/stale and NEVER end (leave `"live"` with reservation intact; ensure future-anchored jobs exist); (c) otherwise handle normal overdue/invalid live rows via `endLiveMeetingInTx` (ascending `tenants FOR UPDATE -> meetings FOR UPDATE`; `actualStartedAt = null` deducts `0`). | Sweeper vs webhook/manual end cannot deadlock (ascending lock order, `system_locks` sweeper-only), commits once, never kills a pre-billable `newMeeting` during `[T_handoff, T_handoff + 30s)`, and never charges grace or recovery delay. |

### 10.3 BullMQ `5.41.0` Job Deduplication & Stale-Job Safety (`TD2`)
- **Deterministic IDs:**
  - `meeting-warning-<meetingId>-<lifecycleKey>-<remainingMinutes>m`
  - `meeting-auto-end-<meetingId>-<lifecycleKey>`
  - `meeting-auto-end-<meetingId>-<lifecycleKey>-transition`
- **Remaining Delay:** Compute `remainingDelayMs = targetFireAtMs - nowMs`. Skip warnings with `remainingDelayMs <= 0`. Clamp overdue `auto_end` delay to `0`.
- **Retention:** `removeOnComplete: { age: 24 * 3600 }` (NOT `removeOnComplete: true`) so BullMQ `5.41.0` retains completed job IDs past any meeting's `<= 4h` lifetime.
- **Handler Idempotency:**
  - `processMeetingWarningJob` verifies `status === "live"`, `actualEndedAt === null`, `actualStartedAt.getTime() === lifecycleKey`, and no live continuation.
  - `processMeetingAutoEndJob` verifies `status === "live"`, `actualStartedAt.getTime() === lifecycleKey`, and **`!(!job.data.isTransitionEnd && meeting.actualEndedAt !== null)`** (`Rev 5 Point 1`: a regular auto-end job firing while `oldMeeting` is already in its 30s grace period returns as a safe no-op so only `isTransitionEnd: true` or the sweeper after `actualEndedAt + 30_000` can auto-end `oldMeeting`).

---

## 11. Error Handling, Logging, Post-Commit SFU Failure & Sweeper Recovery

### 11.1 Transaction & Post-Commit Separation
- `mediaServer.sendMessage`, `mediaServer.createRoom`, `mediaServer.closeRoom`, `queues.meetings.add`, and `sendCreditAlertsAfterCommit` ALWAYS execute **after** transaction commit.
- If `mediaServer.sendMessage` fails in `processMeetingWarningJob`, rethrow so BullMQ retries with exponential backoff (safe due to `status === "live"` + `actualEndedAt === null` + `lifecycleKey` guard).

### 11.2 Post-Commit `meeting_continued` SFU Failure Behavior (Clarification F)
- If `mediaServer.sendMessage(oldMeeting.id, { type: "meeting_continued", payload })` throws after commit:
  1. Do **NOT** roll back or cancel `newMeeting` (remains valid and committed).
  2. Log a redacted warning (`{ err, oldMeetingId, newMeetingId, tenantId }` — strictly omitting `joinLink`/`joinToken`, backed by `LOG_REDACT_PATHS`).
  3. Return `201 Created` with `newMeeting` (`joinLink`) and `broadcastDelivered: false` (vs `true` on success).
- **Documented Consequence:** Old-room attendees will **not** receive the automatic room message when SFU delivery fails; we do not claim guaranteed delivery on SFU failure.
- **Recovery Approach:** Immediate bounded Stage 2 recovery is prompting the host UI via `broadcastDelivered: false` to copy/share `joinLink` manually during the 30-second window. A retryable outbox/BullMQ broadcast delivery job (bounded to the 30s window) is tracked as a deferred follow-up once a real SFU adapter exists.

### 11.3 Normal 30-Second Transition Path vs. Delayed Sweeper Recovery Path & Grace-Window Guards (Rev 4 Point 3 & Rev 5 Points 1–2)
1. **Normal Path (BullMQ Delayed Transition Job — ~30s) & Old Regular Auto-End Guard (`Rev 5 Point 1`):**
   - `continueMeeting` enqueues `meeting.auto_end` (`jobId = meeting-auto-end-<oldId>-<oldLifecycleKey>-transition`, `delay = 30_000 ms`, `isTransitionEnd: true`) post-commit.
   - If the old meeting's previously scheduled regular `meeting.auto_end` job (`isTransitionEnd` falsy) fires during the 30-second grace window (for example, `oldMeeting` started at `10:00:00` with `maxDurationMinutes = 60`, host continued at `10:59:50` with grace until `11:00:20`, and the old regular auto-end fires at `11:00:00`), `processMeetingAutoEndJob` sees `!job.data.isTransitionEnd && meeting.actualEndedAt !== null` and exits as a **safe no-op**, preserving the full 30-second grace window.
   - Under healthy Redis/worker operation, the dedicated transition job (`isTransitionEnd: true`) fires at `T_handoff + 30s`, transitions `oldMeeting` `live -> ended`, commits `B_old`, releases `B_old` reservation, and closes the SFU room. Manual end (`POST /:id/end`) and `room_finished` keep their existing behavior (preserving frozen `actualEndedAt = T_handoff`).
2. **Delayed / Enqueue-Failure Recovery Path (`reconcileStaleLiveMeetings` — `src/apps/worker.ts:438-442`) & Pre-Billable `newMeeting` Guard (`Rev 5 Point 2`):**
   - Runs on worker startup and via `setInterval(..., 60_000)` (every **60 seconds**).
   - Reads durable MySQL state:
     - **Old meeting in grace period (`status = 'live' && actualEndedAt !== null`):** exact grace deadline is `transitionEndMs = actualEndedAt.getTime() + 30_000`.
       - If `now.getTime() < transitionEndMs`: checks `queues.meetings.getJob(transitionJobId)` and re-enqueues the missing transition job with `delay = transitionEndMs - now.getTime()` (no warnings re-enqueued).
       - If `now.getTime() >= transitionEndMs`: immediately ends `oldMeeting` via `endLiveMeetingInTx` and closes its SFU room post-commit.
     - **New meeting in pre-billable grace window (`status = 'live' && actualEndedAt === null && actualStartedAt > now`):** explicitly treated as a **valid** newly-continued meeting (`Rev 5 Point 2`). The sweeper MUST NOT classify it as invalid/stale and MUST NOT end it (keeps `status = "live"`, `0` credit deducted, reservation intact; only verifies its future-anchored duration jobs exist).
   - **Expected Recovery Delay (Honest Non-Guarantee):** If the 30s transition job fails to enqueue or is lost in Redis, the next healthy 60-second sweeper tick at or after `T_handoff + 30s` terminates `oldMeeting` — typically **0 to ~60 seconds past the intended 30s mark** (~30s–90s after `T_handoff`) under healthy worker/DB conditions. Because `setInterval(60_000)` is in-process and depends on worker/DB health, BullMQ backoff, and `system_locks NOWAIT`, **no strict hard wall-clock maximum is claimed** during worker or DB outages.
   - **Free-Grace Preservation Guarantee Under Recovery:** Because `oldMeeting.actualEndedAt` was durably frozen to `T_handoff` inside `continueMeeting`'s DB transaction (and `newMeeting.actualStartedAt` was set to `T_handoff + 30s`), delayed job execution or sweeper recovery at any later time (`T_handoff + 45s`, `T_handoff + 90s`, or later) **ALWAYS bills strictly `B_old = calculateParticipantMinutes(T_old_start, T_handoff)` — zero grace time and zero recovery delay are ever charged!**

### 11.4 Recording Server-Side Enforcement
- Preserves existing `requireEntitlement("recording.enabled")` on `GET /api/v1/meetings/:id/recordings/estimate` and `POST /api/v1/meetings/:id/recordings` (`403 FEATURE_NOT_IN_PLAN` on Personal Free).

---

## 12. Automated Testing Strategy

Create `src/modules/meetings/meetings/meeting-personal-rules.test.ts` (fake clock + `FakeMediaServer` + stateful transaction harness tracking lock acquisitions and rollback semantics) and update `meetings.service.complete.test.ts` Edge Case 5:

1. **Reservation Lifecycle (`Clarification A`, `TD1`):**
   - Instant Personal Free meeting becomes `live` immediately, persists `maxDurationMinutes = 60` (never cut short at 40m), and reserves once; subsequent `startMeetingByHost` does NOT double-reserve or alter `actualStartedAt`/`maxDurationMinutes`.
   - Scheduled/recurring Personal meeting creation does NOT reserve credit; cancelling or never starting it consumes `0` credit.
   - Scheduled Personal meeting reserves **only** when `startMeetingByHost` or `joinCoHost` transitions `scheduled -> live`; duplicate/concurrent start calls do NOT double-reserve.
2. **`plannedMinutes` vs `maxDurationMinutes` & Actual-Start Validation (`Clarification B`, `Q4 Option B`, `Rev 4 Point 2`):**
   - Personal Free host with `60` available creates a meeting with `plannedMinutes: 30` -> `plannedMinutes` stays `30`, `maxDurationMinutes = 60` (reserved `60`), warns at T+50 & T+55, can run past 30 up to 60; ending at 30 commits `30` and releases `30`.
   - Scheduled meeting with `plannedMinutes: 60` created when balance is `300`, then balance drops to `30` before start -> `startMeetingByHost` & `joinCoHost` reject with `422 MEETING_TOO_LONG { maxMinutes: 30 }` (never silently shortened).
   - Free (`60`), Plus (`60`), and Pro (`240`) all enforce `effectiveMaxMinutes = min(planMax, available)` on create, `PATCH`, start, and explicit `continue` (e.g., Pro with `100` available rejects `plannedMinutes: 120` with `MEETING_TOO_LONG { maxMinutes: 100 }`, accepts `100`).
3. **Free 60m & Shortened Warning Schedules (`AC 1`, `AC 2`, `Q3`, `TD2`):**
   - Free 60m: warns at T+50 (`remainingMinutes: 10`) & T+55 (`remainingMinutes: 5`) via `meeting_ending_soon`; auto-ends at T+60 and deducts `60`.
   - Free 40m left: `plannedMinutes: 45` -> `MEETING_TOO_LONG { maxMinutes: 40 }`; `40` warns at T+30 & T+35 and ends at T+40.
   - Free/Plus shortened edges: `10m` -> only 5m warning (T+5); `6m` -> only 5m warning (T+1); `5m` -> no warnings.
   - Pro `240m` -> single warning at T+230 (`1080p`); Pro capped to `60m` by credit -> STILL only 10m warning (T+50, NO 5m warning), proving explicit tenant+plan classification.
   - BullMQ lifecycle: host reconnect after T+50 does NOT re-enqueue elapsed 50m warning; stale/ended warning & auto-end jobs are no-ops; sweeper recovery matches scheduler `jobId`s.
4. **Consistent Rounding (`Clarification C`):**
   - Short meetings & minute boundaries: `0ms -> 0`, `1ms -> 1`, `30s -> 1`, `59.999s -> 1`, `60.000s -> 1`, `60.001s -> 2`, `17m 00s -> 17` (not planned `60`), `59m 59s -> 60`.
   - Same rounding rule verified across Manual End, Webhook `room_finished`, Auto-End, Continuation 30s Transition End, and Sweeper.
5. **FREE 30-Second Continuation Grace Period & Complete Transition Lifecycle Matrix (`Rev 4 Point 1`, `Rev 5 Points 1 & 3`, `AC 5`):**
   - **Continuation in final seconds before `oldNaturalEndMs` + old regular `meeting.auto_end` no-op (`Rev 5 Point 1`):** Meeting A starts at `10:00:00` (`maxDurationMinutes = 60`), host continues at `10:59:50` (grace window `10:59:50 -> 11:00:20`). At `11:00:00`, Meeting A's previously scheduled regular `meeting.auto_end` (`isTransitionEnd` falsy) fires -> verified **safe no-op** (Meeting A remains `"live"`, SFU room stays open, zero premature commit). At `11:00:20`, the dedicated transition job (`isTransitionEnd: true`) fires -> transitions Meeting A `live -> ended`, closes SFU room, bills strictly `B_old` (`60` min), zero grace time charged.
   - **Minute-boundary crossing proof (`10:00:00 -> 10:55:45` handoff):** Grace window `10:55:45 -> 10:56:15` crosses `10:56:00`; `Meeting B` ends at `11:06:15`. Verified: `Meeting A` billed **`56`** (NOT `57`), `Meeting B` receives full `40` available (NOT `39`) and is billed **`10`** (NOT `11`), total deducted = **`66`**, grace period = **`0` min**.
   - **`newMeeting` ended before `T_grace_end` (`T_handoff + 10s`):** Bills **`0` min** and releases full reservation.
   - **Manual end & `room_finished` on `oldMeeting` during the 30s grace period (`T_handoff + 5s`):** Preserves frozen `actualEndedAt = T_handoff`, commits strictly `B_old` (not `T_handoff + 5s`), and subsequent 30s transition job is a no-op.
   - **UTC month-boundary transition (`2026-10-31T23:59:45Z -> 2026-11-01T00:00:15Z`):** `oldMeeting` commits strictly `B_old` to October (`2026-10-01`), `newMeeting` reserves & commits in November (`2026-11-01`), zero grace time charged to either month.
6. **Transition Job Failure, Delayed Execution & Sweeper Recovery / Pre-Billable `newMeeting` Guard (`Rev 4 Point 3`, `Rev 5 Points 2 & 3`):**
   - **Sweeper tick during `[T_handoff, T_handoff + 30s)` (`Rev 5 Point 2`):** Running `reconcileStaleLiveMeetings` at `T_handoff + 15s` leaves `newMeeting` (`status = "live"`, `actualEndedAt = null`, `actualStartedAt = T_grace_end > now`) strictly `"live"` and untouched (zero credit deducted, reservation intact), while checking `oldMeeting`'s grace-period deadline (`< transitionEndMs`) and re-enqueuing its missing transition job with `delay = 15_000`.
   - **Transition-job enqueue failure + sweeper recovery past `+30s`:** `queues.meetings.add` throws when enqueueing the 30s transition job -> `continueMeeting` still commits and returns `201`; sweeper tick at `T_handoff + 75s` terminates `oldMeeting`, closes SFU room, releases reservation, and bills **strictly `B_old`** (zero recovery delay charged), while leaving `newMeeting` unaffected.
   - **Delayed transition-job execution:** Dedicated transition `meeting.auto_end` job (`isTransitionEnd: true`) fires late at `T_handoff + 80s` -> ends `oldMeeting`, bills **strictly `B_old`**, never touches `newMeeting`.
7. **Continuation Eligibility, `max_concurrent` Grace-State Scenarios (A–D) & Post-Commit SFU Failure (`Clarifications D & F`, `SR-1`, `Rev 6`):**
   - Expired continuation rejection: at `now >= oldNaturalEndMs` (even while `oldMeeting.status === "live"`), `continue` rejects `409 CONFLICT`.
   - **Scenario A — Continuation after old meeting's grace period with delayed cleanup (`max_concurrent = 1`):** Meeting A continued into Meeting B; Meeting A stays `status = "live", actualEndedAt = T_handoff_AB` (transition job delayed); Meeting B reaches `actualStartedAt = T_handoff_AB + 30s`; host continues Meeting B into Meeting C -> succeeds (`201`, NOT false `LIMIT_REACHED`), while still enforcing ownership, Personal tenant, non-expired `now < oldNaturalEndMs`, credit (accounting for frozen `B_A` + `B_B` reservations), and single-continuation uniqueness on Meeting B.
   - **Scenario B — Independent creation/start while Meeting B is active (`max_concurrent = 1`):** Meeting A in transition (`status = "live", actualEndedAt = T_handoff`), Meeting B active (`status = "live", actualEndedAt = null`) -> independent Instant Create, Scheduled Start, and Co-host Start all fail with `403 LIMIT_REACHED { key: "meetings.max_concurrent", limit: 1 }`.
   - **Scenario C — New meeting during its free 30s grace period (`max_concurrent = 1`):** Meeting B has `status = "live", actualEndedAt = null, actualStartedAt = T_handoff + 30s > now` -> Meeting B counts against `max_concurrent`, so any separate Instant Create, Scheduled Start, or Co-host Start fails with `403 LIMIT_REACHED { key: "meetings.max_concurrent", limit: 1 }`.
   - **Scenario D — Delayed transition recovery past `T_handoff + 30s` (`max_concurrent = 1`):** Meeting A stays `status = "live", actualEndedAt = T_handoff` beyond `T_handoff + 30s` with transition job & sweeper not yet run (and Meeting B already ended) -> Meeting A does NOT block `max_concurrent` (new Instant Create / Scheduled Start succeeds), and subsequent delayed transition/sweeper end still bills strictly `B_old` frozen at `T_handoff` (zero grace or recovery delay charged).
   - Duplicate/concurrent continuation attempts on the same meeting reject `409`; ordinary instant create/start while an active meeting is live rejects `403 LIMIT_REACHED`.
   - Rejections: Workspace (`409 NOT_PERSONAL_TENANT`), non-host (`403`), non-live (`409`), exhausted credit (`403 MEETING_CREDIT_EXHAUSTED`).
   - `meeting_continued` payload contains ONLY `{ oldMeetingId, newMeetingId, title, joinLink }` (NO `joinToken`, NO passcode).
   - **Post-commit SFU failure:** `mediaServer.sendMessage` rejects -> `newMeeting` remains committed & valid, endpoint returns `201` with `joinLink` & `broadcastDelivered: false`, warning logged without exposing `joinLink`/`joinToken`.
8. **Exhausted Credit, `personal_meeting_hours` Add-on & Neutral Localization (`AC 3`, `Q2`, `TD3`):**
   - `0` available -> create (instant/scheduled/recurring), start, and continue return `403 MEETING_CREDIT_EXHAUSTED` with neutral EN & AR messages, `resetsAt`, `upgradeOffer` (Plus 10h), `canBuyMore: false` on Free; joining another account's meeting succeeds.
   - `personal_meeting_hours`: Plus/Pro eligibility vs Free exclusion, `getAddonEntitlementDeltaTotal` (`qty * 300`, no double multiplication), `0` extra without qualifying add-on, `canBuyMore` false while inactive/unpriced and true only when active + positive price.
   - Mid-month upgrade Free (`300`) -> Plus (`600`) immediately unblocks.
9. **Common Lock Order, Concurrency Races & Never-Started Webhook Fix (`Clarification E`, `§11.1–11.2`):**
   - Verify all 8 paths acquire `tenants FOR UPDATE` (and `meetings FOR UPDATE` for existing-meeting paths) in unified order.
   - Concurrent ends, `endMeeting` + `room_finished`, `auto_end` + `room_finished`, sweeper + webhook, continuation + manual end, and concurrent starts never overspend, double-commit, or release another meeting's reservation.
   - `room_finished` webhook on a never-started `scheduled` meeting leaves it `scheduled` and writes `0` credit rows.
10. **`MEETING_FULL` (All 5 Paths), Recording Direct Bypass, Log Redaction, Video Quality, Workspace Regression & Tenant Isolation:**
    - 6th participant in Personal Free (cap 5) returns `403 MEETING_FULL { key: "meetings.max_participants", limit: 5 }` across all 5 paths (+ Edge Case 5 updated).
    - `GET /api/v1/meetings/:id` on Free returns `recordingAllowed: false, recordingLockedReason: "available_in_plus"` (Plus: `true, null`); direct `POST /api/v1/meetings/:id/recordings` by Free user returns `403 FEATURE_NOT_IN_PLAN`.
    - `maskInvitationTokenInUrl("/api/v1/meetings/join/secret-token-123")` -> `"/api/v1/meetings/join/[REDACTED]"`; `LOG_REDACT_PATHS` includes `joinToken`/`joinLink`.
    - `mediaServer.createRoom` receives `720p` (Free/Plus) and `1080p` (Pro).
    - Workspace `business` tenant keeps `participant_minutes`, per-participant leave/end deduction, single 10m warning, and scheduled create while exhausted.
    - Cross-tenant `getMeeting` / `continueMeeting` / `endMeeting` -> `404`; `GET /api/v1/meetings/credit` isolated per tenant/host.
11. **Permitted Stage 2 offline checks:** `npx prisma validate`, `npm run check:circular`, `npm run typecheck`, `npm run lint`, `npm run build`, and Jest suites.

---

## 13. Documentation Deliverables (Stage 2)

1. `AGENT/features/meetings-personal-rules/IMPLEMENTATION_REPORT.md` (recording Q1–Q5, TD1–TD4, SR-1, Reservation Option 1, Clarifications A–F, Rev 4 Points 1–3, Rev 5 Points 1–2, Rev 6 `max_concurrent` invariant & Scenarios A–D, `room_finished` fix, SFU delivery limitation & `[REAL-SFU]` gate, unresolved `personal_meeting_hours` pricing dependency, actual test results, and all 4 mandatory history sections).
2. `AGENT/PR/meetings-personal-rules.md` (exact 10-section PR template, zero links to `IMPLEMENTATION_PLAN.md`, including client telemetry redaction note in §7 and `[REAL-SFU]` & `Q-01` pricing checklist in §10).
3. `AGENT/features/meetings-personal-rules/HANDOFF.md` (updated with verified Stage 2 facts).
4. `docs/postman/Mail-Real all team.postman.json` (add `POST /api/v1/meetings/:id/continue` and update modified meeting/credit response examples; JSON-validated).
5. `AGENT/project-context/` (`API_ARCHITECTURE.md`, `BACKGROUND_JOBS_AND_EVENTS.md`, `AUTHENTICATION_AND_SECURITY.md`, `KNOWN_LIMITATIONS_AND_RISKS.md`).

---

## 14. Implementation Order and Dependencies

1. **Wait for Explicit Stage 1 Approval of Revision 6.**
2. **Pre-Implementation Git Workflow:** Preserve any unrelated worktree files if present, fetch `origin/main`, verify `feat/personal-meeting-rules` does not exist, create `feat/personal-meeting-rules` from `origin/main`, verify active branch & working tree.
3. **Core Helpers, Messages & Log Redaction:** `meeting.policy.ts`, `meeting-duration.schedule.ts`, `messages.{en,ar}.ts`, `logger.ts`.
4. **Catalog & Platform Seed Sources (Prepared Only):** `prisma/seed/catalog.seed.ts` & `prisma/seed/platform.seed.ts`.
5. **Shared Reservation/End Transaction Helpers & `MEETING_FULL`:** `meeting.repository.ts`, `participant.service.ts` (`endLiveMeetingInTx` preserving frozen `actualEndedAt`, `assertAndReservePersonalCreditInTx`), `waiting-room.service.ts`.
6. **Jobs, Sweeper & Webhook Consolidation:** `meetings.jobs.ts`, `meetings.sweeper.ts` (grace-period deadline recovery), `media-server.webhook.ts`.
7. **Meeting Service, Continuation Endpoint (Free 30s Grace Period) & Routes:** `meeting.schemas.ts`, `meeting.service.ts`, `meeting.controller.ts`, `meeting.routes.ts`.
8. **Tests & Offline Verification:** Write `meeting-personal-rules.test.ts`, update `meetings.service.complete.test.ts` Edge Case 5, run `prisma validate`, `check:circular`, `typecheck`, `lint`, `build`, and Jest suites.
9. **Stage 2 Documentation & Stop:** Update Postman collection (JSON-validated), project-context docs, `IMPLEMENTATION_REPORT.md`, `AGENT/PR/meetings-personal-rules.md`, and `HANDOFF.md`; stop before any Git commit, push, migration, seed, or Prisma Client generation.

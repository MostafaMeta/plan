# Implementation Plan — Personal Meeting Rules (Revision 3)

**Feature folder:** `AGENT/features/meetings-personal-rules/`
**Feature branch (for Stage 2 after approval):** `feat/personal-meeting-rules`
**Affected folders:** `src/modules/meetings/meetings/` + `src/modules/meetings/participants/` (plus `src/modules/meetings/meetings.jobs.ts`, `src/modules/meetings/meetings.sweeper.ts`, `src/modules/meetings/media-server.webhook.ts`, `src/modules/meetings/waiting-room/waiting-room.service.ts`, `src/core/errors/messages.{en,ar}.ts`, `src/core/logger/logger.ts`, and prepared source updates in `prisma/seed/catalog.seed.ts` & `prisma/seed/platform.seed.ts`)
**Stage:** Stage 1 — Review & Planning (Revision 3 — all Q1–Q5, TD1–TD4, SR-1, Reservation Model, and Technical Clarifications A–F incorporated; **Stage 2 not yet authorized**)
**Date:** 2026-12-14
**Git Baseline Verified:** Current branch `feat/meetings-recording-storage-limit` tracking `origin/feat/meetings-recording-storage-limit` at `e172013` (`merge(meetings): integrate origin/main (PR #93) and reorder recording-stop migration`). The 16 previously modified files and untracked migration have been committed and merged. Only one unrelated untracked file (`docs/postman/sync-plan.md`) exists in the working tree and must be preserved untouched. Target branch `feat/personal-meeting-rules` does not exist locally or remotely.

---

## 1. Scope, Requirements, and Acceptance Criteria

### 1.1 Objective
Implement and complete all **Personal host meeting rules** (`Mail Real Personal`: Free, Plus, and Pro) on top of the existing Meetings, Media Server/Joining, and Monthly Credit infrastructure without adding a second webhook, second credit table, reservation table, Prisma migration, or new BullMQ job type. Workspace (`business` tenant) `participant_minutes` rules and Trial behavior remain unchanged.

### 1.2 Requirements Matrix

| # | Requirement | Source Refs |
|---|---|---|
| R1 | Reuse existing `meetings.continued_from_id` self-relation (`onDelete: SetNull`, indexed), existing `MEETING_TOO_LONG { maxMinutes }`, existing `meeting_credit_usage` table, existing `POST /webhooks/media-server`, and existing `meeting.warning` / `meeting.auto_end` job types. No second webhook, credit/reservation table, migration, or job type. | Task Req 1, Confirmed Reservation Option 1, `prisma/schema/meetings.prisma` |
| R2 | **Personal Counter & Add-on (`meeting_credit_usage`):** `tenant.kind = 'personal'` uses `counter = 'meeting_minutes'`; `tenant.kind = 'business'` keeps `participant_minutes`. Personal `allowance_minutes` comes from `meetings.monthly_credit_minutes` (Free `300`, Plus `600`, Pro `1500`; D-18). Personal `extra_minutes` comes from `personal_meeting_hours` add-ons (eligible for `personal_plus` & `personal_pro` only; `FR-PER-28`), resolved dynamically via `getAddonEntitlementDeltaTotal` (verified: already multiplies `delta * quantity`, never hardcoded, never double-multiplied, seeded `isActive: false` so never sellable at `0` EGP until priced). | Task Req 2, Confirmed Q2, BRD §36.1, D-18, FR-PER-28 |
| R3 | **Meeting-Row Reservation & Atomic Real-Time Deduction Once at End:** Each live Personal `meetings` row (`status = 'live'`, `actual_started_at IS NOT NULL`, `max_duration_minutes IS NOT NULL`) is the atomic reservation in `firstDayOfMonthUtc(actual_started_at)`. All 8 balance-affecting paths follow one common lock order (`tenants FOR UPDATE -> meetings FOR UPDATE -> ...`) and all 5 end paths use one shared `endLiveMeetingInTx` helper performing conditional `status = 'live' -> 'ended'`, atomically releasing the reservation and committing `calculateParticipantMinutes(actualStartedAt, endedAt)` (`Math.ceil`) once. Never-started meetings (`actual_started_at IS NULL`) neither reserve nor consume credit. | Task Req 3, Confirmed Q5.4, Reservation Option 1, Clarifications A/C/E, §11.1–11.2, FR-PER-23 |
| R4 | **Balance & Exhaustion:** `available = max(0, allowance_minutes + extra_minutes - used_minutes - reserved_live_minutes)` for the current UTC month. Creating any meeting (`instant`, `scheduled`, `recurring`) or starting/continuing a meeting for a Personal host with `available <= 0` returns `403 MEETING_CREDIT_EXHAUSTED` with neutral EN/AR copy and structured details (Screen 10.3 Plus offer, accurate `canBuyMore`, exact UTC next-month `resetsAt`). Joining another account's meeting never checks the joiner's credit. | Task Req 4, Confirmed TD3, FR-PER-25, Desktop Screen 10.3 |
| R5 | **Effective Maximum Length (`Q4 = Option B`, Clarification B):** For **all** Personal plans: `effectiveMaxMinutes = min(planMaxMinutes, availableMinutes)` (Free `min(60, avail)`, Plus `min(60, avail)`, Pro `min(240, avail)`). Applied consistently at create (`instant`/`scheduled`/`recurring`), update (`PATCH`), actual start (`startMeetingByHost`/`joinCoHost`), and continuation (`POST /:id/continue`). If `plannedMinutes > effectiveMaxMinutes` (including recalculated at actual start!), reject with `422 MEETING_TOO_LONG { maxMinutes: effectiveMaxMinutes }` — never silently shorten a user's requested duration. Create/read responses and `GET /api/v1/meetings/credit` expose remaining/available minutes. | Task Req 5 & 6, Confirmed Q4 (Option B), Clarification B, FR-PER-22, FR-PER-24, FR-PER-28 |
| R6 | **Explicit Single Reservation Lifecycle (`Clarification A`, `TD1`):** Instant Create and Continuation immediately transition the new meeting to `status = 'live'` and reserve once in the creation transaction; Scheduled/Recurring Create leaves `status = 'scheduled'` (`0` reserved) and reserves once when `startMeetingByHost` or `joinCoHost` transitions `scheduled -> live`. Repeated start calls on an already-`live` meeting never double-reserve. Instant meetings always persist `maxDurationMinutes` and schedule duration jobs (removing the 40-min fallback bug). | Task Req 6, Confirmed TD1, Clarification A |
| R7 | **Warnings & Auto-End (`Q3 = Option A`, `TD2`):** Classified explicitly from `tenant.kind` + `getLivePlanCodeForProduct(tenantId, "personal")` (never inferred from duration): Free & Plus -> `[10, 5]` min before effective end (skip `<= 0`: 60m -> 50/55, 40m -> 30/35, 10m -> 5, 6m -> 1, <=5m -> none); Pro -> `[10]` min before effective end (skip `<= 0`); Workspace unchanged. Warnings broadcast `meeting_ending_soon` (`canContinue` strictly informational). Auto-end ends at `maxDurationMinutes`. Unified deterministic `jobId`s via `meeting-duration.schedule.ts`, remaining-delay calculation (`targetFireAt - now`), and BullMQ `5.41.0` `removeOnComplete: { age: 24 * 3600 }`. | Task Req 7, Confirmed Q3 (Option A), TD2, TD4, §11.4, FR-PER-22, FR-MTG-16 |
| R8 | **Start a New Meeting (`POST /api/v1/meetings/:id/continue`, `Q5`, `SR-1 = Option 1`, Clarifications D & F):** Personal host of a `live` meeting only (`404` other tenant, `409 NOT_PERSONAL_TENANT` for business, `403` non-host, `409` non-live / duplicate / expired `now >= oldNaturalEndMs`). Narrow single-continuation exception for `max_concurrent` (`otherLiveCount < maxConcurrent`, rejecting if `oldMeeting` already has a live continuation or another meeting occupies a slot). Atomically shrinks `oldMeeting.maxDurationMinutes` to `calculateParticipantMinutes(oldStartedAt, transitionEndAt)` (elapsed + 30s, capped at natural end), reserves & creates linked live instant meeting (`continued_from_id = oldMeeting.id`), broadcasts `meeting_continued` (`{ oldMeetingId, newMeetingId, title, joinLink }` — NO raw `joinToken`, NO passcode), schedules 30-second transition `meeting.auto_end` for `oldMeeting`, and logs (redacted) without rollback if post-commit SFU message delivery fails (`broadcastDelivered: false`). | Task Req 8, Confirmed Q5, SR-1 Option 1, Clarifications D & F, FR-PER-22, Screen 6.8 |
| R9 | **Personal Free Participant Cap (`Q1 = Option A`, `FR-PER-21`):** Personal Free allows up to 5 participants (`meetings.max_participants = 5`); guests join with display name only. All 5 participant-capacity checks (`joinDirectGuest`, `admitGuest`, `startMeetingByHost`, `joinCoHost`, `joinColleague`) throw `403 MEETING_FULL` preserving `{ key: "meetings.max_participants", limit }`. | Task Req 9, Confirmed Q1 (Option A), FR-PER-21 |
| R10 | **No Recording on Personal Free (`FR-PER-26`, `§11.3`):** `recording.enabled = false` on Personal Free. Meeting details return `recordingAllowed: false, recordingLockedReason: "available_in_plus"` for UI locking (Screen 6.8), while server-side `requireEntitlement("recording.enabled")` enforcement in `recording.routes.ts` / `recording.service.ts` remains strictly enforced and tested against direct API bypass. | Task Req 10, §11.3, FR-PER-26, Screen 6.8 |
| R11 | **Video Quality Cap (`FR-PER-27`, `FR-MQ-14`, §36.1):** Personal Free & Plus rooms cap at `720p`; Personal Pro caps at `1080p`, via existing `resolveMeetingPolicy` -> `mediaServer.createRoom(..., { maxVideoQuality })`. | Task Req 11, FR-PER-27, FR-MQ-14 |
| R12 | **Automated Jest Coverage (fake clock + `FakeMediaServer`):** Full coverage of Acceptance Criteria 1–5, Q1–Q5, TD1–TD4, SR-1, Clarifications A–F, concurrency races, rounding boundaries, `room_finished` fix, direct recording bypass refusal, Workspace regression, log redaction, and tenant isolation (`404`). | Task Req 12, §4 Required Tests, §6.7, §11.5 |

### 1.3 Acceptance Criteria
1. A Personal Free meeting warns the host at 50 and 55 minutes and ends at 60.
2. With 40 minutes left, a Free host cannot plan more than 40 minutes (at create or start -> `MEETING_TOO_LONG { maxMinutes: 40 }`), and a valid 40-minute meeting warns at 30 and 35 minutes and ends at 40.
3. With no credit left, creating or starting a meeting returns `MEETING_CREDIT_EXHAUSTED`, while joining another account's meeting still works.
4. Credit is reserved at actual start and goes down once on end by the real `Math.ceil` minutes between `actual_started_at` and `actual_ended_at`; a never-started meeting neither reserves nor consumes credit.
5. "Start a new meeting" (`POST /api/v1/meetings/:id/continue`) rejects expired meetings (`now >= oldNaturalEndMs`), creates a linked live instant meeting (`continued_from_id`), broadcasts `{ oldMeetingId, newMeetingId, title, joinLink }` to the old room, keeps the old meeting live for a 30-second transition, and ends the old meeting automatically after 30 seconds without double-counting credit.

---

## 2. Review Findings and Relevant BRD / Schema Lesson References

### 2.1 Authoritative References & Verified Codebase Facts
- **BRD v1.8 (`AGENT/foundation/brd_extracted.txt`):** `§36`, `§36.1`, `FR-PER-21..28`, `D-16`, `D-17`, `D-18`, `FR-MTG-16`, `FR-MQ-14`.
- **Schema Lessons (`AGENT/foundation/schema_lessons.txt`) & Migrations:**
  - `meetings` (`20261028120000_meetings_init`): `continued_from_id CHAR(36) NULL`, FK `ON DELETE SET NULL ON UPDATE RESTRICT`, index `meetings_continued_from_id_idx`, `meetings_tenant_id_status_idx (tenant_id, status)`.
  - `meeting_credit_usage` (`20261115140000_meetings_attendance_credit_quality`): PK `(tenant_id, host_user_id, month)`, `counter ENUM('participant_minutes', 'meeting_minutes')`, `allowance_minutes`, `extra_minutes`, `used_minutes`, `alert_80_sent_at`, `alert_100_sent_at`, non-negative CHECKs.
  - `addons` (`prisma/schema/catalog.prisma`): `priceMonthlyPiasters BigInt NOT NULL`, `isActive Boolean @default(true)`. Existing `dedicated_ip` (`prisma/seed/catalog.seed.ts:602-611`) uses `isActive: false` for unpriced placeholders (`payment.service.ts:494` rejects checkout with `422 ADDON_NOT_AVAILABLE`).
- **Desktop Screens (`AGENT/foundation/MailReal-Desktop-Complete.html`):** Screen `6.8` & Screen `10.3`.
- **Verified Rounding Source of Truth (`src/modules/meetings/participants/participant.repository.ts:20-22`):**
  ```ts
  export function calculateParticipantMinutes(joinedAt: Date, leftAt: Date): number {
    return Math.max(0, Math.ceil((leftAt.getTime() - joinedAt.getTime()) / 60_000));
  }
  ```
  Verified used by ALL existing credit consumption paths (`participant.service.ts:374`, `participant.service.ts:430`, `participant.repository.ts:364`) and attendance duration (`participant.service.ts:1552,1557,1565`). *(Only `meetings.kpi.ts:28` uses `Math.round`, strictly for daily platform KPI reporting, never credit accounting.)*
- **Verified BullMQ Version & Retention (`package.json:38`, `src/core/queue/queues.ts:29-35`):**
  - Installed `bullmq@^5.41.0`; `queues.meetings` defaults to `removeOnComplete: { count: 1000 }`, `removeOnFail: { count: 5000 }`.
  - Existing `participant.service.ts:1752,1767` and `meetings.sweeper.ts:308` override `removeOnComplete: true`, causing BullMQ 5 to delete completed jobs immediately and allowing host reconnects to re-enqueue elapsed warnings with raw `delay: warningThresholdMs`.
- **Verified Billing Helper (`src/modules/billing/entitlements/entitlement.service.ts:467-502`):**
  - `getAddonEntitlementDeltaTotal(tenantId, key, client, now)` sums `Number(item.delta) * addon.quantity` across `active` and unexpired `scheduled_removal` add-ons. Already multiplied by quantity (must NOT multiply again).
- **Verified SFU Adapter Status (`src/integrations/media-server/index.ts`):**
  - Currently only `FakeMediaServer` exists (`createMediaServer()` throws in production when `MEDIA_SERVER_PROVIDER === "fake"`). No real SFU adapter is implemented yet (`Architecture §20`); transport encryption of a real SFU channel is therefore **not** yet verified in code and is documented as a mandatory `[REAL-SFU]` production gate in §9.4.
- **Verified Recording Guard (`src/modules/meetings/recordings/recording.routes.ts:27-43`):**
  - `GET /estimate` and `POST /` enforce `requireStatus("full") -> requireRole("meetings.record") -> requireEntitlement("recording.enabled")`, blocking Personal Free with `403 FEATURE_NOT_IN_PLAN`.
- **Verified Locking Gaps Across Existing Paths:**
  - Currently only `startMeetingByHost` and `joinCoHost` acquire `SELECT id FROM tenants WHERE id = ? FOR UPDATE`; `createMeetingForHost` (instant), `endMeeting`, `room_finished`, `processMeetingAutoEndJob`, and `reconcileStaleLiveMeetings` do **not**, risking MySQL `REPEATABLE READ` snapshot anomalies between concurrent starts and ends under the Meeting-Row Reservation Model.

### 2.2 Concrete Bugs & Gaps Addressed by This Plan
1. `processMeetingWarningJob` (`meetings.jobs.ts:203-230`) only logs and never calls `mediaServer.sendMessage(...)`.
2. `scheduleDurationJobs` & `meetings.sweeper.ts` schedule only 1 warning, use mismatched `jobId` formats (hyphen vs dot), override `removeOnComplete: true`, and use raw `offsetMs` instead of `targetFireAt - now`.
3. `meeting.service.ts` skips Personal credit checks on scheduled/recurring creation, ignores available credit in `assertPlannedMinutesAllowed`, leaves `maxDurationMinutes = null` on instant meetings when `remaining >= 60` (causing `40`-min fallback), and never schedules duration jobs on instant creation.
4. `startMeetingByHost` / `joinCoHost` currently silently shrink `maxDurationMinutes` even when `meeting.plannedMinutes > effectiveMaxMinutes` instead of throwing `422 MEETING_TOO_LONG { maxMinutes }`.
5. `participant.service.ts:94-103` hardcodes `extraMinutes = 0` for Personal; `catalog.seed.ts` lacks `personal_meeting_hours`.
6. `participant.service.ts:158, 1417, 1471` prefers `existing.allowanceMinutes` over `limits.allowanceMinutes`, breaking mid-month Free -> Plus/Pro upgrades.
7. `participant.service.ts:1357` and `media-server.webhook.ts:161-193` substitute `meeting.actualStartedAt ?? now` and match `status: { not: "ended" }` in `room_finished`, allowing a never-started `scheduled` meeting to be ended and written to `meeting_credit_usage`.
8. `endMeeting`, `room_finished`, `processMeetingAutoEndJob`, `reconcileStaleLiveMeetings`, and `createMeetingForHost` (instant) lack the common `tenants FOR UPDATE -> meetings FOR UPDATE` lock order.
9. `POST /api/v1/meetings/:id/continue`, 30-second transition end, and Meeting-Row Reservation accounting do not exist yet.
10. All 5 participant-capacity checks throw `LIMIT_REACHED` instead of `MEETING_FULL`.
11. `MeetingResult` and `GET /api/v1/meetings/credit` lack Personal room/Screen 6.8/10.3 fields; `MEETING_CREDIT_EXHAUSTED` message hardcodes Workspace-only wording.
12. `src/core/logger/logger.ts#maskInvitationTokenInUrl` does not redact `/meetings/join/:joinToken` in HTTP access logs.

---

## 3. Questions & Answers and Confirmed Decisions History

All open questions and design decisions are now **resolved and confirmed** (zero unresolved design questions remain; awaiting final Stage 1 plan approval to begin Stage 2):

| ID | Question / Topic | Confirmed Answer / Decision | Implementation Impact |
|---|---|---|---|
| **Q1** | Participant capacity error (`MEETING_FULL` vs `LIMIT_REACHED`) | **Option A — `MEETING_FULL`** | Replace `LIMIT_REACHED` with `MEETING_FULL` (`403`, preserving `{ key: "meetings.max_participants", limit }`) in all 5 capacity paths (`joinDirectGuest`, `admitGuest`, `startMeetingByHost`, `joinCoHost`, `joinColleague`); keep non-capacity `LIMIT_REACHED` intact; update `meetings.service.complete.test.ts` Edge Case 5. |
| **Q2** | `personal_meeting_hours` add-on seeding, calculation & pricing | **Option A with Pricing Restriction** | Seed `personal_meeting_hours` (`product: "personal"`, `unit: "per_unit"`, `meetings.monthly_credit_minutes: "300"` = 5h/unit) in `catalog.seed.ts` with **`isActive: false`** (matching `dedicated_ip` unpriced placeholder so it is never sellable at `0` EGP); add `personal_meeting_hours: ["personal_plus", "personal_pro"]` to `catalog.addon_plan_eligibility` in `platform.seed.ts`; resolve `extraMinutes` dynamically via `getAddonEntitlementDeltaTotal` (no double multiplication); Free excluded; `canBuyMore` is `true` only when catalog add-on is active AND `priceMonthlyPiasters > 0n`. Unresolved commercial price (`Q-01`) remains explicitly tracked. |
| **Q3** | Personal warning schedule & plan classification | **Option A — Relative to effective end, explicit plan classification** | Classify strictly via `tenant.kind` + `getLivePlanCodeForProduct(tenantId, "personal")` (never duration): Free & Plus -> `[10, 5]` min before effective end (skip `<= 0`: 60m -> 50/55, 40m -> 30/35, 10m -> 5, 6m -> 1, <=5m -> none); Pro -> `[10]` min before effective end (skip `<= 0`); Workspace unchanged. |
| **Q4** | Effective max duration cap for Personal plans | **Option B — `min(planMaxMinutes, availableMinutes)`** | Applies to **all** Personal plans (Free `60`, Plus `60`, Pro `240`) across instant/scheduled/recurring create, update, start, and continuation. Workspace untouched. |
| **Q5** | Continuation endpoint, 30s transition, credit reservation, `max_concurrent` | **Approved (`POST /api/v1/meetings/:id/continue` + 30s transition + Start-time reservation)** | Personal host of live non-expired meeting only (`409 NOT_PERSONAL_TENANT` for business, `403` non-host, `409` non-live / expired / duplicate, `404` other tenant); narrow single-continuation `max_concurrent` exception; shrink `oldMeeting.maxDurationMinutes` to elapsed + 30s cap atomically; schedule 30-second transition `meeting.auto_end` for `oldMeeting`. |
| **TD1** | Instant meeting duration persistence | **Approved** | Persist `maxDurationMinutes` & reserve duration on instant creation; schedule jobs once; remove 40-min fallback for Personal Free. |
| **TD2** | Shared deterministic BullMQ job IDs | **Approved** | Single `meeting-duration.schedule.ts` helper for scheduler & sweeper using `meeting-warning-<id>-<lifecycleKey>-<remainingMinutes>m`, `meeting-auto-end-<id>-<lifecycleKey>`, `meeting-auto-end-<id>-<lifecycleKey>-transition`; `delay = targetFireAt - now` (skip past warnings); `removeOnComplete: { age: 24 * 3600 }` (BullMQ `5.41.0`). |
| **TD3** | Neutral `MEETING_CREDIT_EXHAUSTED` message | **Approved** | Neutral EN/AR message strings for both Personal & Workspace; structured tenant/plan-specific `details` using real catalog/billing data and exact UTC next-month `resetsAt`. |
| **TD4 / SR-1** | Room messages & `meeting_continued` payload | **Option 1 Confirmed** | Warning: `meeting_ending_soon` (`canContinue` informational only). Continuation: `{ oldMeetingId, newMeetingId, title, joinLink }` — NO raw `joinToken` field, NO passcode; `joinLink` treated as sensitive guest-access capability URL, redacted in backend logs (`logger.ts`), and `[REAL-SFU]` transport security gate explicitly documented (§9.4). |
| **Reservation Model** | Credit reservation persistence | **Option 1 Confirmed — Meeting-Row Reservation Model** | Use existing live Personal `meetings` row (`status = 'live'`, `actual_started_at`, `max_duration_minutes`) — no new reservation table or migration. Enforced under unified common lock order across all 8 paths (§10). |
| **Clarifications A–F** | Lifecycle, Actual-Start Validation, Rounding, Expiry, Lock Order, Post-Commit SFU Failure | **All Incorporated in Rev 3** | (A) Single authoritative reservation transition per kind (§7.2); (B) Reject actual start with `422 MEETING_TOO_LONG { maxMinutes }` if `plannedMinutes > effectiveMaxMinutes` (§7.3); (C) Consistent `Math.ceil` rounding via `calculateParticipantMinutes` across all paths (§7.4); (D) Reject continuation if `now >= oldNaturalEndMs` inside locked TX (§8.1); (E) Common lock order + shared `endLiveMeetingInTx` & `assertAndReservePersonalCreditInTx` across all 8 paths (§10); (F) Keep committed `newMeeting` on post-commit SFU failure, return `201` with `broadcastDelivered: false`, log redacted warning, document limitation & recovery (§11.2). |

### 3.1 Explicitly Tracked Unresolved External / Commercial Dependencies
1. **`personal_meeting_hours` Commercial Price (`Q-01`):** No commercial EGP price is defined in BRD v1.8. Seeded with `isActive: false` so checkout rejects purchases (`422 ADDON_NOT_AVAILABLE`) and `canBuyMore` returns `false` until Finance/Product confirms a positive price and staff activates it via admin catalog pricing.
2. **Real SFU Adapter Transport Security (`[REAL-SFU]`, `Architecture §20`):** Only `FakeMediaServer` exists today. Before production rollout, the real SFU adapter must enforce authenticated, encrypted room channels scoped strictly to admitted participants in `roomId`, never log `joinLink`, and treat `joinLink` as a sensitive capability URL (§9.4).

---

## 4. Existing Functionality and Components to Reuse

- `src/modules/meetings/meetings/meeting.policy.ts` (`resolveMeetingPolicy`) — extend with `recordingAllowed: boolean`.
- `src/modules/meetings/participants/participant.service.ts` & `participant.repository.ts` — reuse & refactor credit/end logic into shared transaction helpers (`endLiveMeetingInTx`, `assertAndReservePersonalCreditInTx`, `calculateParticipantMinutes`, `firstDayOfMonthUtc`, `formatMonthString`).
- `src/modules/meetings/meetings/meeting.service.ts` & `meeting.repository.ts` — reuse create/read/update/joinLink helpers.
- `src/modules/billing/index.ts` — reuse `get`, `getResolved`, `getAddonQuantity`, `getLivePlanCodeForProduct`, `getAddonEntitlementDeltaTotal`.
- `src/modules/catalog/index.ts` — reuse `planRepository.findActiveByCode("personal_plus")`, `addonRepository.findActiveByCode("personal_meeting_hours")`, `isAddonEligibleForPlan`.
- `src/integrations/media-server/index.ts` — reuse `createRoom`, `sendMessage`, `closeRoom`, `issueJoinToken`.
- `src/core/queue/queues.ts` (`queues.meetings`) — reuse `"meeting.warning"` and `"meeting.auto_end"` job names.
- `src/modules/meetings/recordings/recording.routes.ts` — preserve existing server-side `requireEntitlement("recording.enabled")` guard (`§11.3`).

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
| `src/modules/meetings/meetings/meeting.repository.ts` | Accept optional `continuedFromId` & `maxDurationMinutes` in `CreateMeetingData`/`createWithInvites`; add `findLiveContinuation(tx, tenantId, continuedFromId)` and `sumReservedPersonalMinutesInMonth(tx, tenantId, hostUserId, monthStart, nextMonthStart, excludeMeetingId?)`. |
| `src/modules/meetings/meetings/meeting.service.ts` | (1) Instant Create: acquire `tenants FOR UPDATE`, check `max_concurrent`, run `assertAndReservePersonalCreditInTx` (checking `available > 0` and `plannedMinutes <= effectiveMax`), insert `status = "live"`, `actualStartedAt = now`, `maxDurationMinutes = effectiveMax`, schedule duration jobs post-commit (`Clarification A`, `TD1`). (2) Scheduled/Recurring Create & Update: check Personal `available > 0` and `plannedMinutes <= min(planMax, available)` without creating a reservation (`status = "scheduled"`, `actualStartedAt = null`, `maxDurationMinutes = null`). (3) Enrich `MeetingResult` with `continuedFromId`, `maxDurationMinutes`, `effectiveMaxMinutes`, `remainingCreditMinutes`, `reservedCreditMinutes`, `creditWarningBeforeStart`, `recordingAllowed`, `recordingLockedReason`, `maxVideoQuality`. (4) Implement `continueMeeting(ctx, meetingId, input)`: `tenants FOR UPDATE -> oldMeeting FOR UPDATE`, verify Personal tenant (`409 NOT_PERSONAL_TENANT`), host (`403`), `status === "live"` (`409`), `now < oldNaturalEndMs` (`409` expired), no live continuation (`409`), `otherLiveCount < maxConcurrent` (`403 LIMIT_REACHED`), atomically shrink `oldMeeting.maxDurationMinutes` using `calculateParticipantMinutes(oldStartedAt, transitionEndAt)`, compute `availableForNew` & validate `plannedMinutes <= effectiveMaxForNew` (`422 MEETING_TOO_LONG`), insert live linked `newMeeting` (`continuedFromId = oldMeeting.id`), post-commit broadcast `meeting_continued` (`{ oldMeetingId, newMeetingId, title, joinLink }`, tracking `broadcastDelivered`, redacted warning on failure without rollback), schedule 30s transition `meeting.auto_end` for `oldMeeting`, and schedule duration jobs for `newMeeting`. |
| `src/modules/meetings/meetings/meeting.controller.ts` | Add `continueMeetingController` (`201 Created`). |
| `src/modules/meetings/meetings/meeting.routes.ts` | Mount `POST /:id/continue` behind `requireStatus()`, `requireRole("meetings.create")`, `requireEntitlement("meetings.enabled")`, `validate({ params: meetingIdParamSchema, body: continueMeetingSchema })`. |
| `src/modules/meetings/participants/participant.service.ts` | (1) Add shared `endLiveMeetingInTx(tx, params)` (common lock order `tenants FOR UPDATE -> meetings FOR UPDATE -> conditional status='live'->'ended' -> close participants -> stop active recordings -> commit actual credit via calculateParticipantMinutes -> emit outbox`) used by all 5 end paths (`Clarification E`). (2) Add shared `assertAndReservePersonalCreditInTx(tx, params)` used by all 4 start/create/continue paths (`Clarifications A/B/E`): checks `available <= 0` -> `403 MEETING_CREDIT_EXHAUSTED`, computes `effectiveMaxMinutes = Math.min(planMax, available)` (`Q4 Option B`), rejects `plannedMinutes > effectiveMaxMinutes` -> `422 MEETING_TOO_LONG { maxMinutes: effectiveMaxMinutes }` (`Clarification B`). (3) Extend `resolveHostCreditLimits`: Personal `extraMinutes` via `getAddonEntitlementDeltaTotal` (paid Personal only, no double multiplication), `personalPlanCode` via `getLivePlanCodeForProduct`, `canBuyMore` from live catalog `isActive && priceMonthlyPiasters > 0n` + `isAddonEligibleForPlan`, and `personal_plus` catalog lookup for `upgradeOffer`. (4) Fix mid-month upgrade allowance precedence (`limits.allowanceMinutes` when `hasConfiguredEntitlement`). (5) Enrich `MEETING_CREDIT_EXHAUSTED` & `GET /api/v1/meetings/credit` with `reservedMinutes`/`reserved_minutes`, `availableMinutes`/`available_minutes`, `resetsAt`, `maxMeetingMinutes`, `canBuyMore`, `addonCode`, `canJoinOtherMeetings: true`, `upgradeOffer`. (6) Update `startMeetingByHost` & `joinCoHost`: enforce `Clarification A` (only reserve on `scheduled -> live`; repeated calls on already-`live` meeting never re-reserve), enforce `Clarification B` (`MEETING_TOO_LONG`), schedule via `meeting-duration.schedule.ts` with explicit plan tier (`Q3`, `TD2`). (7) Switch participant-capacity throws in `startMeetingByHost`, `joinCoHost`, `joinColleague` to `MEETING_FULL` (`Q1 Option A`). |
| `src/modules/meetings/waiting-room/waiting-room.service.ts` | Switch participant-capacity throws in `joinDirectGuest` & `admitGuest` from `LIMIT_REACHED` to `MEETING_FULL` (`403`, preserving `{ key: "meetings.max_participants", limit }` and `meeting_full` room message) (`Q1 Option A`). |
| `src/modules/meetings/meetings.jobs.ts` | Extend `MeetingDurationJobData` with `remainingMinutes?: number` and `isTransitionEnd?: boolean`. Update `processMeetingWarningJob` to check `status === "live"`, `lifecycleKey`, and no live continuation, then send `mediaServer.sendMessage(meetingId, { type: "meeting_ending_soon", payload: { meetingId, remainingMinutes, endsAt, maxDurationMinutes, canContinue } })`. Route `processMeetingAutoEndJob` (both regular & 30s transition) through shared `endLiveMeetingInTx` (`Clarification E`). |
| `src/modules/meetings/meetings.sweeper.ts` | Sort live meetings by `(tenantId ASC, id ASC)`, route overdue/invalid live terminations through shared `endLiveMeetingInTx` (same lock order + never deduct when `actualStartedAt IS NULL`), and recover missing warning/auto-end jobs using `meeting-duration.schedule.ts` with explicit Personal plan classification (`Q3`, `TD2`, `Clarification E`). |
| `src/modules/meetings/media-server.webhook.ts` | Route `room_finished` through shared `endLiveMeetingInTx` (`tenants FOR UPDATE -> meetings FOR UPDATE -> WHERE id = ? AND status = 'live'`, NO `actualStartedAt ?? now` fallback) so never-started `scheduled`/`cancelled` meetings are never ended or credited (`§11.2`, `Clarification E`). |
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

## 7. Database, Reservation Lifecycle, Actual-Start Validation & Rounding Policy

### 7.1 Database & Prisma Schema
- **Zero schema changes and zero new migrations required** (Confirmed Reservation Option 1 — Meeting-Row Reservation Model).
- Seed files (`catalog.seed.ts`, `platform.seed.ts`) are updated in source only; `db:seed`, `prisma migrate`, and `prisma generate` are **not** executed in Stage 2.

### 7.2 Explicit Single-Transition Reservation Lifecycle (Clarification A)
A Personal meeting holds an active credit reservation **if and only if** its `meetings` row satisfies:
`status = 'live' AND actual_started_at IS NOT NULL AND max_duration_minutes IS NOT NULL`.

| Meeting Flow | Authoritative Reservation Transition | Reservation Behavior | Repeated Call / Never-Started Safety |
|---|---|---|---|
| **Instant Create** (`POST /api/v1/meetings`, `kind = "instant"`) | Creation transaction (`status: "live"`, `actualStartedAt: now`, `maxDurationMinutes: effectiveMax`) | Reserves `effectiveMax` immediately in `firstDayOfMonthUtc(now)` under `tenants FOR UPDATE`. | Subsequent `POST /:id/start` sees `status === "live"` -> seats host & issues token only, **never** re-reserves or changes `actualStartedAt`/`maxDurationMinutes`. |
| **Scheduled / Recurring Create** (`POST /api/v1/meetings`, `kind = "scheduled" \| "recurring"`) | None at create (`status = "scheduled"`, `actualStartedAt = null`, `maxDurationMinutes = null`) | Validates `available > 0` and `plannedMinutes <= min(planMax, available)` without reserving. | If cancelled or never started -> `0` reserved, `0` consumed. |
| **Scheduled Start / Co-host Start** (`POST /:id/start`, `POST /:id/join-cohost`) | `status: "scheduled" -> "live"` transition under `tenants FOR UPDATE -> meetings FOR UPDATE` | Recomputes `available`, rejects `<= 0` (`MEETING_CREDIT_EXHAUSTED`) or `plannedMinutes > effectiveMax` (`MEETING_TOO_LONG`), writes `status = "live"`, `actualStartedAt = now`, `maxDurationMinutes = effectiveMax`. | Second/concurrent start sees `status === "live"` -> idempotent seat/token re-issuance, **never** double-reserves. |
| **Continuation** (`POST /:id/continue`) | Creation transaction of `newMeeting` (`kind = "instant"`, `status = "live"`, `actualStartedAt = now`, `maxDurationMinutes = effectiveMaxForNew`, `continuedFromId = oldMeeting.id`) | In ONE locked transaction (`tenants FOR UPDATE -> oldMeeting FOR UPDATE`), shrinks `oldMeeting.maxDurationMinutes` to elapsed + 30s cap, computes `availableForNew`, and reserves `effectiveMaxForNew` on `newMeeting` immediately. | Subsequent `POST /:newId/start` sees `status === "live"` -> seats host & issues token only, **never** double-reserves. |

### 7.3 Insufficient Minutes at Actual Start (Clarification B)
At actual start (`startMeetingByHost` / `joinCoHost` when transitioning `scheduled -> live`), as well as on create (`instant`/`scheduled`/`recurring`), `PATCH`, and `continue` (when `plannedMinutes` is supplied):
1. Recompute `availableMinutes = max(0, allowance + extra - used - reservedLiveMinutesInMonth)` inside the locked transaction.
2. If `availableMinutes <= 0` -> throw `403 MEETING_CREDIT_EXHAUSTED`.
3. Compute `effectiveMaxMinutes = Math.min(planMaxMinutes, availableMinutes)`.
4. If `plannedMinutes > effectiveMaxMinutes` -> **reject with `422 MEETING_TOO_LONG` and `{ maxMinutes: effectiveMaxMinutes }`** (e.g., `plannedMinutes: 60` with `availableMinutes: 30` -> `422 MEETING_TOO_LONG { maxMinutes: 30 }`). Never silently shorten a user's requested `plannedMinutes`.
5. If `plannedMinutes <= effectiveMaxMinutes` -> reserve `maxDurationMinutes = effectiveMaxMinutes` and schedule warnings/auto-end for `effectiveMaxMinutes`.

*(For one-click `POST /:id/continue` with an empty body `{}`, `plannedMinutes` was not explicitly requested by the user, so it defaults to `Math.min(oldMeeting.plannedMinutes, effectiveMaxForNew)`; if the caller explicitly supplies `plannedMinutes > effectiveMaxForNew`, it rejects with `422 MEETING_TOO_LONG { maxMinutes: effectiveMaxForNew }`.)*

### 7.4 Reservation & Actual-Usage Rounding Policy (Clarification C)
- **Authoritative Helper:** `calculateParticipantMinutes(startedAt: Date, endedAt: Date)` in `src/modules/meetings/participants/participant.repository.ts:20-22`:
  ```ts
  Math.max(0, Math.ceil((endedAt.getTime() - startedAt.getTime()) / 60_000))
  ```
- **Exact Rule:** Every partially used minute is charged as a full minute (`Math.ceil`), clamped at `>= 0`:
  - `0 ms` -> `0` min; `1 ms .. 60,000 ms` -> `1` min; `60,001 ms .. 120,000 ms` -> `2` min; `3,599,000 ms` (`59m 59s`) -> `60` min; `3,600,000 ms` (`60m 00s`) -> `60` min.
- **Reservation Consistency:**
  - Initial reservations (`maxDurationMinutes`) are whole integer minutes (`Math.min(planMax, available)`).
  - Continuation reservation shrinking of `oldMeeting` uses the exact same `calculateParticipantMinutes(oldMeeting.actualStartedAt, new Date(transitionEndMs))` (`Math.ceil`), capped at `oldMeeting.maxDurationMinutes`, so `oldMeeting`'s actual end usage is guaranteed `<= oldShrunkReservedMinutes`.
- **Uniform Application Across All End Paths:** Manual End, Webhook `room_finished`, `meeting.auto_end`, 30-second Continuation Transition End, and Sweeper all execute `endLiveMeetingInTx`, which performs `UPDATE meetings SET status = 'ended', actual_ended_at = :now ... WHERE id = :id AND status = 'live'` and (only when `count === 1` and `actualStartedAt instanceof Date`) commits `calculateParticipantMinutes(actualStartedAt, now)` to `meeting_credit_usage` while simultaneously dropping the row from live reservations (`status != 'live'`), releasing `reserved - actual` atomically.

---

## 8. API Endpoints and Validation Changes

### 8.1 New Endpoint: `POST /api/v1/meetings/:id/continue`
- **Guards:** `requireAuth` -> `requireStatus()` -> `requireRole("meetings.create")` -> `requireEntitlement("meetings.enabled")` -> `validate({ params: meetingIdParamSchema, body: continueMeetingSchema })`.
- **Body (`.strict()`):** `{}` or `{ title?: string (1..200), plannedMinutes?: number (int > 0) }`.
- **Eligibility Checks (inside `tenants FOR UPDATE -> oldMeeting FOR UPDATE`):**
  1. Tenant-scoped `oldMeeting` exists (`404 NOT_FOUND` if missing or another tenant).
  2. Tenant kind is `"personal"` (`409 NOT_PERSONAL_TENANT` if business).
  3. Caller is `oldMeeting.hostUserId` (`403 FORBIDDEN` otherwise).
  4. `oldMeeting.status === "live"` and `oldMeeting.actualStartedAt instanceof Date` (`409 CONFLICT` otherwise).
  5. **Time eligibility (`Clarification D`):** Compute `oldNaturalEndMs = oldMeeting.actualStartedAt.getTime() + (oldMeeting.maxDurationMinutes ?? planMax) * 60_000`. If `now.getTime() >= oldNaturalEndMs`, reject with `409 CONFLICT` (`reason: "Meeting duration has already expired"`), even if the auto-end worker has not yet run.
  6. **Single-continuation & `max_concurrent` narrow exception (`Q5.6`, `Clarification D`):**
     - If `findLiveContinuation(tx, tenantId, oldMeeting.id)` exists -> `409 CONFLICT` (no duplicate continuations).
     - Count `otherLiveCount = count(meetings WHERE tenantId = :tenantId AND status = 'live' AND id != :oldMeetingId)`. If `otherLiveCount >= maxConcurrent` -> `403 LIMIT_REACHED { key: "meetings.max_concurrent", limit: maxConcurrent }`. (For `max_concurrent = 1`, `otherLiveCount` must be `0`, allowing ONLY the single old->new handoff.)
  7. Compute `transitionEndMs = Math.min(now.getTime() + 30_000, oldNaturalEndMs)` and `oldShrunkReserved = Math.min(oldMeeting.maxDurationMinutes ?? planMax, calculateParticipantMinutes(oldMeeting.actualStartedAt, new Date(transitionEndMs)))`. Update `oldMeeting.maxDurationMinutes = oldShrunkReserved`.
  8. Recompute `availableForNew` in `firstDayOfMonthUtc(now)` (which includes `oldShrunkReserved` iff same UTC month, zero double-counting). If `<= 0` -> rollback & `403 MEETING_CREDIT_EXHAUSTED`. Compute `effectiveMaxForNew = Math.min(planMax, availableForNew)`. If `input.plannedMinutes !== undefined && input.plannedMinutes > effectiveMaxForNew` -> rollback & `422 MEETING_TOO_LONG { maxMinutes: effectiveMaxForNew }`.
  9. Insert `newMeeting` (`kind: "instant"`, `status: "live"`, `actualStartedAt: now`, `maxDurationMinutes: effectiveMaxForNew`, `plannedMinutes: input.plannedMinutes ?? Math.min(oldMeeting.plannedMinutes, effectiveMaxForNew)`, `continuedFromId: oldMeeting.id`, copying `title` [or override], `description`, `waitingRoom`, `colleaguesSkipWaiting`, `inviteLanguage`, `passcodeHash`).
- **Post-Commit Actions:**
  1. Broadcast `{ type: "meeting_continued", payload: { oldMeetingId, newMeetingId, title, joinLink } }` to `oldMeeting.id` (tracking `broadcastDelivered: boolean`; on failure, log redacted warning without rollback — see §11.2).
  2. Schedule 30-second transition `meeting.auto_end` job for `oldMeeting` (`jobId: meeting-auto-end-<oldId>-<oldLifecycleKey>-transition`, `delay: Math.max(0, transitionEndMs - now.getTime())`).
  3. Schedule warnings + auto-end jobs for `newMeeting`.
- **Success (`201 Created`):** Enriched `MeetingResult` + `previousMeetingEndsAt: string` + `broadcastDelivered: boolean`.

### 8.2 Modified Endpoints
- **`POST /api/v1/meetings`:** Personal credit & `min(planMax, available)` enforced on all kinds; instant meetings reserve & schedule jobs under `tenants FOR UPDATE`; enriched `MeetingResult`.
- **`GET /api/v1/meetings/:id` & `PATCH /api/v1/meetings/:id`:** Enriched `MeetingResult` (including `recordingAllowed`, `recordingLockedReason: "available_in_plus"`, `maxVideoQuality`, `remainingCreditMinutes`, `reservedCreditMinutes`, `effectiveMaxMinutes`, `continuedFromId`); `PATCH` enforces `min(planMax, available)` on Personal `plannedMinutes`.
- **`GET /api/v1/meetings/credit`:** Preserves all existing fields and adds `reservedMinutes`/`reserved_minutes`, `availableMinutes`/`available_minutes`, `resetsAt`, `maxMeetingMinutes`, `canBuyMore`, `addonCode`, and (Personal Free) `upgradeOffer`.
- **`POST /api/v1/meetings/:id/start`, `/join-cohost`, `/join-colleague`, `/waiting-room/admit`, `/join/:joinToken`:** Capacity throws `403 MEETING_FULL { key: "meetings.max_participants", limit }` (`Q1 Option A`); start/co-host start re-validates `available` & throws `422 MEETING_TOO_LONG` if `plannedMinutes > effectiveMax` (`Clarification B`).

---

## 9. Authentication, Authorization, Security, and Tenant Isolation

### 9.1 Auth, RBAC & Server-Side Enforcement
- All authenticated endpoints enforce `requireAuth`, `requireStatus()`, `requireRole(...)`, and `requireEntitlement(...)`.
- Frontend hints (`canContinue`, `recordingAllowed`, `recordingLockedReason`) are strictly informational:
  - `POST /api/v1/meetings/:id/continue` independently validates Personal tenant kind, host identity, live status, non-expired time (`now < oldNaturalEndMs`), credit, and single-continuation uniqueness.
  - `POST /api/v1/meetings/:id/recordings` independently enforces `requireEntitlement("recording.enabled")` (`403 FEATURE_NOT_IN_PLAN` on Personal Free even on direct API bypass; tested in §12).

### 9.2 Tenant Isolation
- All meeting queries/writes filter explicitly by `tenantId = ctx.actor.tenantId` and return `404 NOT_FOUND` on cross-tenant IDs.
- `GET /api/v1/meetings/credit` scopes strictly to `(ctx.actor.tenantId, ctx.actor.userId)`.
- `POST /webhooks/media-server` enforces HMAC-SHA256 `x-media-signature` verification.

### 9.3 BullMQ Job Hygiene (Architecture §13)
- `MeetingDurationJobData` carries only `{ meetingId, tenantId, lifecycleKey, remainingMinutes?, isTransitionEnd? }` — zero PII, zero tokens, zero links, zero secrets.

### 9.4 Confirmed SR-1 Security Controls (`meeting_continued` Payload & Log Redaction)
- **Approved Payload (SR-1 Option 1):**
  ```ts
  {
    oldMeetingId: string;
    newMeetingId: string;
    title: string;
    joinLink: string;
  }
  ```
- **Hard Security Controls:**
  1. **No raw `joinToken` field and no `passcode`** in the room message payload (`passcodeHash`, `waitingRoom`, and `colleaguesSkipWaiting` are copied on the DB row so existing room protections continue to apply).
  2. **Capability-URL Classification:** `joinLink` embeds the 256-bit guest-scoped `joinToken` (`role: "guest"` only — never host/co-host/privileged; revoked permanently on meeting end/cancel and blocked by `isLocked`). Treat `joinLink` everywhere as a sensitive guest-access credential — never write it to application logs, audit logs, error details, or BullMQ job payloads.
  3. **Backend Log Redaction (`src/core/logger/logger.ts`):**
     - Extend `maskInvitationTokenInUrl` to mask `/meetings/join/:joinToken` -> `/meetings/join/[REDACTED]`.
     - Add `"joinToken"`, `"*.joinToken"`, `"joinLink"`, `"*.joinLink"` to `LOG_REDACT_PATHS` (both production and non-production arrays).
  4. **Client Telemetry Guidance (documented in PR §7):** Frontend/client logging & analytics must redact `joinLink` and `/meetings/join/*` URLs from error trackers and telemetry.
  5. **Mandatory `[REAL-SFU]` Production Transport Gate:** Because only `FakeMediaServer` is implemented today (`src/integrations/media-server/index.ts`), encrypted SFU room-message transport is **NOT** yet verified in production. Any future real SFU adapter implementing `mediaServer.sendMessage` MUST deliver over authenticated, encrypted (TLS/DTLS) channels strictly to admitted participants in `roomId`, must not log `payload.joinLink`, and must never treat transport encryption alone as making the link non-sensitive.

---

## 10. Concurrency Risks, Common Lock Order, Invariants & Retry Strategy (Clarification E)

### 10.1 Unified Lock Order Across All 8 Paths
Every operation affecting a Personal tenant's meeting balance/reservations acquires locks strictly in this top-down DAG order inside `withTransaction` (mail tables `L1`–`L8` are untouched; zero cycles possible):

```
[Optional outer single-path lock: system_locks (Sweeper only) OR meeting_client_references (Calendar create only)]
  1. SELECT id FROM tenants WHERE id = :tenantId FOR UPDATE
  2. SELECT id FROM meetings WHERE id = :meetingId AND tenant_id = :tenantId FOR UPDATE   (existing-meeting paths)
  3. meetings read/write (live reservation sum, liveCount check, conditional live -> ended, or live insert/update)
  4. meeting_participants read/write (close left_at IS NULL or create seat) + stopActiveRecordingsForMeetingInTx
  5. meeting_credit_usage atomic increment + conditional alert_80/100_sent_at claim + outbox event
```

### 10.2 Per-Path Lock Verification Table (All 8 Balance-Affecting Paths)

| # | Path | Shared Helper | Exact Lock Sequence & Atomic Transition | Race Prevented |
|---|---|---|---|---|
| 1 | **Instant Create** (`POST /meetings`, `kind = "instant"`) | `assertAndReservePersonalCreditInTx` | `[meeting_client_references if calendar]` -> `tenants FOR UPDATE` -> check `liveCount < maxConcurrent` -> sum live reservations + committed usage -> check `available > 0` & `plannedMinutes <= effectiveMax` -> insert `status = 'live', actualStartedAt = now, maxDurationMinutes = effectiveMax`. | Concurrent instant creates cannot overspend credit or exceed `max_concurrent`. |
| 2 | **Scheduled Start** (`POST /:id/start`) | `assertAndReservePersonalCreditInTx` | `tenants FOR UPDATE` -> `meetings FOR UPDATE` -> if `status === 'scheduled'`: check `liveCount < maxConcurrent`, recompute `available`, reject `<= 0` (`MEETING_CREDIT_EXHAUSTED`) or `plannedMinutes > effectiveMax` (`MEETING_TOO_LONG`), update `status = 'live', actualStartedAt = now, maxDurationMinutes = effectiveMax` -> seat host. If already `'live'`: seat/token only (no re-reserve). | Duplicate/concurrent start cannot double-reserve; concurrent end commits before start reads snapshot. |
| 3 | **Co-host Start** (`POST /:id/join-cohost`) | `assertAndReservePersonalCreditInTx` | Identical to Scheduled Start (checking `meeting.hostUserId`'s credit when `status === 'scheduled'`). | Co-host + Host simultaneous start serializes on `tenants` & `meetings`; reserves once. |
| 4 | **Continuation** (`POST /:id/continue`) | `assertAndReservePersonalCreditInTx` | `tenants FOR UPDATE` -> `oldMeeting FOR UPDATE` -> verify Personal, host, `status === 'live'`, `now < oldNaturalEndMs`, no live continuation, `otherLiveCount < maxConcurrent` -> shrink `oldMeeting.maxDurationMinutes` -> compute `availableForNew` & check `plannedMinutes <= effectiveMaxForNew` -> insert linked live `newMeeting`. | Double-click `continue` fails `409`; race with `endMeeting`/`auto_end` serializes so expired/ended meeting never continues; no double-counting. |
| 5 | **Manual End** (`POST /:id/end`) | `endLiveMeetingInTx` | `tenants FOR UPDATE` -> `meetings FOR UPDATE` -> verify host/co-host -> conditional `UPDATE meetings SET status = 'ended', actual_ended_at = now, sync_version = sync_version + 1 WHERE id = ? AND status = 'live'` -> if `count === 1`: close participants, stop recordings, commit `calculateParticipantMinutes(actualStartedAt, now)` (only if `actualStartedAt instanceof Date`), emit outbox. | Concurrent ends / webhook / auto-end commit & release reservation strictly once; concurrent start sees consistent post-commit state. |
| 6 | **Webhook End** (`POST /webhooks/media-server` `room_finished`) | `endLiveMeetingInTx` | Fast non-locking lookup of `meeting.tenantId` by `roomId` (return 204 if missing or not `live`) -> enter TX -> `tenants FOR UPDATE` -> `meetings FOR UPDATE` -> `endLiveMeetingInTx` (`WHERE id = ? AND status = 'live'`, NO `actualStartedAt ?? now`). | Duplicate `room_finished`, race with `endMeeting`, or rogue `room_finished` on `scheduled`/`cancelled` meeting never double-charges or charges never-started meetings. |
| 7 | **Auto-End & 30s Transition End** (`processMeetingAutoEndJob`) | `endLiveMeetingInTx` | Fast non-locking lookup if needed -> enter TX -> `tenants FOR UPDATE` -> `meetings FOR UPDATE` -> verify `status === 'live'` & `actualStartedAt.getTime() === lifecycleKey` -> `endLiveMeetingInTx`. | Stale job from prior lifecycle or race with manual end/webhook/other auto-end job is a safe no-op. |
| 8 | **Sweeper** (`reconcileStaleLiveMeetings`) | `endLiveMeetingInTx` | `system_locks FOR UPDATE NOWAIT` -> query `status = 'live'` sorted by `(tenantId ASC, id ASC)` -> for each overdue/invalid live meeting call `endLiveMeetingInTx` (acquires `tenants FOR UPDATE` -> `meetings FOR UPDATE` in ascending order; invalid no-host meeting with `actualStartedAt = null` deducts `0`). | Sweeper vs webhook/manual end cannot deadlock (ascending lock order, `system_locks` sweeper-only) and commits once. |

### 10.3 BullMQ `5.41.0` Job Deduplication & Stale-Job Safety (`TD2`)
- **Deterministic IDs:**
  - `meeting-warning-<meetingId>-<lifecycleKey>-<remainingMinutes>m`
  - `meeting-auto-end-<meetingId>-<lifecycleKey>`
  - `meeting-auto-end-<meetingId>-<lifecycleKey>-transition`
- **Remaining Delay:** Compute `remainingDelayMs = targetFireAtMs - nowMs`. Skip warnings with `remainingDelayMs <= 0` (already passed). Clamp overdue `auto_end` delay to `0`.
- **Retention:** Use `removeOnComplete: { age: 24 * 3600 }` (instead of `removeOnComplete: true`) so BullMQ `5.41.0` retains completed job IDs past any meeting's <= 4h lifetime, preventing duplicate enqueue on host reconnect or sweeper recovery.
- **Handler Idempotency:** Both `processMeetingWarningJob` and `processMeetingAutoEndJob` verify `meeting.status === "live"` and `meeting.actualStartedAt.getTime() === lifecycleKey`; `processMeetingWarningJob` also skips if a live continuation already exists.

---

## 11. Error Handling, Logging, and Post-Commit SFU Failure Behavior (Clarification F)

### 11.1 Transaction & Post-Commit Separation
- `mediaServer.sendMessage`, `mediaServer.createRoom`, `mediaServer.closeRoom`, `queues.meetings.add`, and `sendCreditAlertsAfterCommit` ALWAYS run **after** transaction commit so external/Redis failures never roll back committed DB state or hold InnoDB locks.
- If `queues.meetings.add` fails on start/instant/continue, log error; the 60s `reconcileStaleLiveMeetings` sweeper recovers missing jobs with matching `jobId`s (and terminates `oldMeeting` once its shrunk `maxDurationMinutes` elapses even if the 30s transition job failed to enqueue).
- If `mediaServer.sendMessage` fails in `processMeetingWarningJob`, rethrow so BullMQ retries with exponential backoff (safe due to `status === "live"` + `lifecycleKey` guard).

### 11.2 Post-Commit `meeting_continued` SFU Failure Consequence & Recovery (Clarification F)
- **Behavior:** If `mediaServer.sendMessage(oldMeeting.id, { type: "meeting_continued", payload })` throws after the continuation transaction commits:
  1. Do **NOT** roll back or cancel `newMeeting` (the meeting row and reservation remain valid and committed).
  2. Log a warning (`{ err, oldMeetingId, newMeetingId, tenantId }`) — **strictly omitting `joinLink` and `joinToken`** (and backed by `LOG_REDACT_PATHS`).
  3. Return `201 Created` with the created `MeetingResult` plus `broadcastDelivered: false` (and `broadcastDelivered: true` when `sendMessage` succeeds) so the host UI is explicitly informed that automatic room delivery failed.
- **Documented Consequence:** When `sendMessage` fails, participants currently connected to `oldMeeting` will **not** automatically receive the new meeting link via the SFU room message. We do not claim guaranteed delivery on SFU failure.
- **Recovery Approach:**
  - **Stage 2 (immediate, bounded):** Returning `201` with `joinLink` and `broadcastDelivered: false` allows the host UI to display a copy/share fallback prompt immediately during the 30-second transition window without blocking the HTTP response on retries or risking duplicate meeting creation.
  - **Deferred Follow-Up (explicitly out of Stage 2 scope):** Adding a retryable outbox/BullMQ room-broadcast delivery job bounded to the 30-second transition window once a real SFU adapter is integrated.

---

## 12. Automated Testing Strategy

Create `src/modules/meetings/meetings/meeting-personal-rules.test.ts` (fake clock + `FakeMediaServer` + stateful transaction harness tracking lock acquisitions and rollback semantics) and update `meetings.service.complete.test.ts` Edge Case 5:

1. **Reservation Lifecycle (`Clarification A`, `TD1`):**
   - Instant Personal Free meeting becomes `live` immediately, persists `maxDurationMinutes = 60` (never cut short at 40m), and reserves once; subsequent `startMeetingByHost` does NOT double-reserve or alter `actualStartedAt`/`maxDurationMinutes`.
   - Scheduled/recurring Personal meeting creation does NOT reserve credit; cancelling or never starting it consumes `0` credit.
   - Scheduled Personal meeting reserves **only** when `startMeetingByHost` or `joinCoHost` transitions `scheduled -> live`; duplicate/concurrent start calls do NOT double-reserve.
2. **Actual-Start Insufficient Balance (`Clarification B`, `Q4 Option B`):**
   - Scheduled meeting with `plannedMinutes: 60` created when balance is `300`, then balance drops to `30` before start -> `startMeetingByHost` (and `joinCoHost`) rejects with `422 MEETING_TOO_LONG { maxMinutes: 30 }` (never silently shortened).
   - Free (`60`), Plus (`60`), and Pro (`240`) all enforce `effectiveMaxMinutes = min(planMax, available)` on instant/scheduled/recurring create, `PATCH`, start, and `continue` (e.g., Pro with `100` available rejects `plannedMinutes: 120` with `MEETING_TOO_LONG { maxMinutes: 100 }`, accepts `100`).
3. **Free 60m & Shortened Warning Schedules (`AC 1`, `AC 2`, `Q3`, `TD2`):**
   - Free 60m: warns at T+50 (`remainingMinutes: 10`) & T+55 (`remainingMinutes: 5`) via `meeting_ending_soon` room message; auto-ends at T+60 and deducts `60`.
   - Free 40m left: `plannedMinutes: 45` -> `MEETING_TOO_LONG { maxMinutes: 40 }`; `40` warns at T+30 & T+35 and ends at T+40.
   - Free/Plus shortened edges: `10m` -> only 5m warning (at T+5); `6m` -> only 5m warning (at T+1); `5m` -> no warnings.
   - Pro `240m` -> single warning at T+230 (`1080p`); Pro capped to `60m` by credit -> STILL only 10m warning (at T+50, NO 5m warning), proving explicit tenant+plan classification.
   - BullMQ lifecycle: host reconnect after T+50 does NOT re-enqueue elapsed 50m warning; stale/ended warning & auto-end jobs are no-ops; sweeper recovery uses matching `jobId`s.
4. **Consistent Rounding (`Clarification C`):**
   - Short meetings and minute boundaries: `0ms -> 0`, `1ms -> 1`, `30s -> 1`, `59.999s -> 1`, `60.000s -> 1`, `60.001s -> 2`, `17m 00s -> 17` (not planned `60`), `59m 59s -> 60`.
   - Same rounding rule verified across Manual End, Webhook `room_finished`, Auto-End, Continuation 30s Transition End, and Sweeper, plus reservation shrink on continuation.
5. **Exhausted Credit, `personal_meeting_hours` Add-on & Neutral Localization (`AC 3`, `Q2`, `TD3`):**
   - `0` available -> create (instant/scheduled/recurring), start, and continue return `403 MEETING_CREDIT_EXHAUSTED` with neutral EN & AR messages, `resetsAt`, `upgradeOffer` (Plus 10h), `canBuyMore: false` on Free; joining another account's meeting succeeds.
   - `personal_meeting_hours`: Plus/Pro eligibility vs Free exclusion, `getAddonEntitlementDeltaTotal` aggregation (`qty * 300`, no double multiplication), `0` extra without qualifying add-on, `canBuyMore` false while inactive/unpriced and true only when active + positive price.
   - Mid-month upgrade Free (`300`) -> Plus (`600`) immediately unblocks.
6. **Continuation (`POST /api/v1/meetings/:id/continue`, `AC 5`, `Q5`, `SR-1`, `Clarifications D & F`):**
   - Successful continuation by Personal host -> `continuedFromId = oldMeeting.id`, `meeting_continued` room message has ONLY `{ oldMeetingId, newMeetingId, title, joinLink }` (NO `joinToken` field, NO passcode), `broadcastDelivered: true`, `oldMeeting` stays live during 30s transition, auto-ends at +30s, manual end before 30s makes transition job a safe no-op.
   - **Expired continuation rejection (`Clarification D`):** at `now >= oldNaturalEndMs` (even while `oldMeeting.status === "live"`), `continue` rejects with `409 CONFLICT`.
   - **`max_concurrent = 1` (`Clarification D`, `Q5.6`):** single continuation succeeds while `oldMeeting` is live; duplicate/concurrent continuation rejects `409`; ordinary instant create / start while `oldMeeting` is live still rejects `403 LIMIT_REACHED` (no general bypass).
   - **Continuation accounting:** `oldMeeting` elapsed + 30s shrinks `oldMeeting`'s reservation atomically before sizing `newMeeting`; both meetings commit actual usage once with zero double-counting of the 30s overlap; cross-month continuation separates UTC month buckets cleanly.
   - **Rejections:** Workspace tenant (`409 NOT_PERSONAL_TENANT`), non-host (`403`), non-live meeting (`409`), exhausted credit (`403 MEETING_CREDIT_EXHAUSTED`).
   - **Post-commit SFU failure (`Clarification F`):** simulate `mediaServer.sendMessage` failure -> DB transaction stays committed, `newMeeting` remains valid, endpoint returns `201` with `joinLink` & `broadcastDelivered: false`, warning logged without exposing `joinLink` or `joinToken`.
7. **Common Lock Order, Concurrency Races & Never-Started Webhook Fix (`Clarification E`, `§11.1–11.2`, `§11.5`):**
   - Verify all 8 paths acquire `tenants FOR UPDATE` (and `meetings FOR UPDATE` for existing-meeting paths) in consistent order.
   - Concurrent end requests, `endMeeting` + `room_finished`, `auto_end` + `room_finished`, sweeper + webhook, continuation + manual end, and concurrent meeting starts never overspend, never double-commit, and never release another meeting's reservation.
   - `room_finished` webhook on a never-started `scheduled` meeting leaves it `scheduled` and writes `0` credit rows.
8. **`MEETING_FULL` on All 5 Capacity Paths (`Q1 Option A`, Req 9):**
   - 6th participant in Personal Free (cap 5) returns `403 MEETING_FULL { key: "meetings.max_participants", limit: 5 }` across `joinDirectGuest`, `admitGuest`, `startMeetingByHost`, `joinCoHost`, and `joinColleague` (+ Edge Case 5 updated).
9. **Recording Locked & Server-Side Bypass Refusal (`§11.3`, Req 10):**
   - `GET /api/v1/meetings/:id` on Free returns `recordingAllowed: false, recordingLockedReason: "available_in_plus"` (Plus returns `true, null`).
   - Direct `POST /api/v1/meetings/:id/recordings` by Personal Free user returns `403 FEATURE_NOT_IN_PLAN`.
10. **Log Redaction (`SR-1`), Video Quality (`720p`/`1080p`), Workspace Regression & Tenant Isolation:**
    - `maskInvitationTokenInUrl("/api/v1/meetings/join/secret-token-123")` -> `"/api/v1/meetings/join/[REDACTED]"`; `LOG_REDACT_PATHS` includes `joinToken`/`joinLink`.
    - `mediaServer.createRoom` receives `720p` for Free/Plus and `1080p` for Pro.
    - Workspace `business` tenant keeps `participant_minutes`, per-participant leave/end deduction, single 10m warning, and scheduled create while exhausted.
    - Cross-tenant `getMeeting` / `continueMeeting` / `endMeeting` -> `404`; `GET /api/v1/meetings/credit` isolated per tenant/host.
11. **Permitted Stage 2 offline checks:** `npx prisma validate`, `npm run check:circular`, `npm run typecheck`, `npm run lint`, `npm run build`, and Jest suites.

---

## 13. Documentation Deliverables (Stage 2)

1. `AGENT/features/meetings-personal-rules/IMPLEMENTATION_REPORT.md` (recording Q1–Q5, TD1–TD4, SR-1, Reservation Option 1, Clarifications A–F, `room_finished` fix, SFU delivery limitation & `[REAL-SFU]` gate, unresolved `personal_meeting_hours` pricing dependency, actual test results, and all 4 mandatory history sections).
2. `AGENT/PR/meetings-personal-rules.md` (exact 10-section PR template, zero links to `IMPLEMENTATION_PLAN.md`, including client telemetry redaction note in §7 and `[REAL-SFU]` & `Q-01` pricing checklist in §10).
3. `AGENT/features/meetings-personal-rules/HANDOFF.md` (updated with verified Stage 2 facts).
4. `docs/postman/Mail-Real all team.postman.json` (add `POST /api/v1/meetings/:id/continue` and update modified meeting/credit response examples; JSON-validated).
5. `AGENT/project-context/` (`API_ARCHITECTURE.md`, `BACKGROUND_JOBS_AND_EVENTS.md`, `AUTHENTICATION_AND_SECURITY.md`, `KNOWN_LIMITATIONS_AND_RISKS.md`).

---

## 14. Implementation Order and Dependencies

1. **Wait for Explicit Stage 1 Approval of Revision 3.**
2. **Pre-Implementation Git Workflow:** Preserve untracked `docs/postman/sync-plan.md`, fetch `origin/main`, verify `feat/personal-meeting-rules` does not exist, create `feat/personal-meeting-rules` from `origin/main`, verify active branch & working tree.
3. **Core Helpers, Messages & Log Redaction:** `meeting.policy.ts`, `meeting-duration.schedule.ts`, `messages.{en,ar}.ts`, `logger.ts`.
4. **Catalog & Platform Seed Sources (Prepared Only):** `prisma/seed/catalog.seed.ts` & `prisma/seed/platform.seed.ts`.
5. **Shared Reservation/End Transaction Helpers & `MEETING_FULL`:** `meeting.repository.ts`, `participant.service.ts` (`endLiveMeetingInTx`, `assertAndReservePersonalCreditInTx`), `waiting-room.service.ts`.
6. **Jobs, Sweeper & Webhook Consolidation:** `meetings.jobs.ts`, `meetings.sweeper.ts`, `media-server.webhook.ts`.
7. **Meeting Service, Continuation Endpoint & Routes:** `meeting.schemas.ts`, `meeting.service.ts`, `meeting.controller.ts`, `meeting.routes.ts`.
8. **Tests & Offline Verification:** Write `meeting-personal-rules.test.ts`, update `meetings.service.complete.test.ts` Edge Case 5, run `prisma validate`, `check:circular`, `typecheck`, `lint`, `build`, and Jest suites.
9. **Stage 2 Documentation & Stop:** Update Postman collection (JSON-validated), project-context docs, `IMPLEMENTATION_REPORT.md`, `AGENT/PR/meetings-personal-rules.md`, and `HANDOFF.md`; stop before any Git commit, push, migration, seed, or Prisma Client generation.

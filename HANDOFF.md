# Task Handoff — Meetings Recording Sharing, Access Requests & Views

**Last Updated:** 2026-12-10T14:09:00+02:00
**Current Status:** Awaiting Explicit Stage 1 Approval (All Decisions Confirmed Including RQ-6-A; Zero Unresolved Questions)
**Current Workflow:** Stage 1
**Last Updated By:** Current task agent

## 1. Task Objective
- Implement cloud meeting recording sharing, viewer playback/download authorization, authorized URL-issuance view/download logging, access requests (request/list/approve/deny), Email 12.3 (`recording.shared`), and owner access-request notifications (`recording.access_requested`) in `src/modules/meetings/recording-shares/`, plus exported `checkRecordingAccess` / `linkViewerSharesByEmail` in `src/modules/meetings/index.ts`.
- **Explicit Scope Exclusions:** Desktop Screen `7.3` and the **Shared With Me** list/view (`GET /api/v1/recordings/shared-with-me`), Desktop Screen `7.2` Viewer signup, `FR-VWR-08` cleanup job, separate approval-confirmation email, notification resend endpoint, new notification-tracking tables/columns/queues or recovery mechanisms (`RQ-6-A`), client watch-time telemetry, backend streaming proxy, and any upstream `feat/meetings-cloud-recordings` policy changes.
- Authoritative references:
  - `Mail_Real_BRD_v1.8` (`§10.2 FR-REC-12..20`, `§10.3 FR-VWR-01..09`, `§14.3`, `§25`, `§26`, `§28`, `BR-12`, `BR-24`, `BR-25`, `D-11`, `UC-03` steps 6–7, alternatives & acceptance)
  - `Mail_Real_Schema_Lessons` & `Schema_Guides/Schema_meetings` (`meeting_participants`, `recordings`, `recording_shares`, `recording_views`, `recording_access_requests`)
  - `Mail_Real_Backend_Architecture` (`§5`, `§10`, `§11`, `§13`, `§14`)
  - `MailReal-Desktop-Complete.html` (in-scope screens `4.7`, `5.4`, `7.1`, `7.4`, email `12.3`; out-of-scope screens `7.2`, `7.3`)
  - Plan: `AGENT/features/meetings-recording-shares/IMPLEMENTATION_PLAN.md`

## 2. Current State
- **Implementation State:** Not started (Stage 1 planning only). Zero application code, Prisma schema, migration, seed, test, or Postman files have been modified.
- **Last Completed Step:** Incorporated user-confirmed **`RQ-6-A`** (best-effort notification delivery on existing infrastructure with `attempts: 5` = **5 total processing attempts: 1 initial attempt + up to 4 retries**, no resend endpoint or new tables/columns/queues/recovery mechanisms, and non-impact on committed shares/approvals), reconciled `IMPLEMENTATION_PLAN.md` and `HANDOFF.md` consistently across all sections, and re-verified live Git state.
- **Current Stage & Approval Boundary:** Stopped at Stage 1 hard stop. **Stage 1 has NOT been approved yet** (`RQ-6-A` confirmation resolves the last open decision but does NOT approve the full Stage 1 plan or authorize Stage 2). Awaiting explicit Stage 1 approval of revised `IMPLEMENTATION_PLAN.md` and upstream merge of `feat/meetings-cloud-recordings` into `main` before creating `feat/meetings-recording-shares` or starting Stage 2.

## 3. Completed Work
- Verified actual live Git/worktree state read-only (`feat/meetings-cloud-recordings` at `a85ba6b`, `origin/main` at `8b75f52` — upstream merge prerequisite **NOT** yet satisfied; clean tracked working tree; 11 pre-existing stashes untouched).
- Investigated existing notification pipeline (`notification.service.ts`, `notification.jobs.ts`, `queues.ts`, `constants.ts`, `worker.ts`) confirming per-recipient `notifications` rows and BullMQ jobs (`attempts: 5` = **5 total processing attempts: 1 initial attempt + up to 4 retries**, `1s` exponential backoff), partial fan-out behavior, non-recovery of terminal `notifications.status = 'failed'` rows, and that BullMQ failed-job replay is not a recovery mechanism unless the notification row is also transitioned back to `queued` (`notification.jobs.ts` L149 returns no-op when `status !== 'queued'`).
- Updated `AGENT/features/meetings-recording-shares/IMPLEMENTATION_PLAN.md` and `AGENT/features/meetings-recording-shares/HANDOFF.md` consistently across all sections with `Q1-A`–`Q6-A`, `RQ-1-A`–`RQ-6-A`, `Rev-1`–`Rev-7`, and all 12 review points resolved.

## 4. Remaining Work
- **Explicit Stage 1 approval** of the revised `IMPLEMENTATION_PLAN.md` (all open questions `Q1`–`Q6` and `RQ-1`–`RQ-6` are resolved; full Stage 1 plan approval has NOT been granted yet).
- Upstream merge of `feat/meetings-cloud-recordings` into `main` (currently **NOT satisfied** based on verifiable Git state: `origin/main` is `8b75f52` without `a85ba6b`).
- Pre-implementation Git workflow (only after explicit Stage 1 approval + upstream merge): fetch updated `origin/main` and create `feat/meetings-recording-shares`.
- Stage 2 implementation, offline verification, Postman collection update, project-context updates, PR draft (`AGENT/PR/meetings-recording-shares.md`), and `IMPLEMENTATION_REPORT.md`.
- Separately approved Pre-PR Verification Gate (real MySQL 8.0.16+ InnoDB migration/constraints/locking + `prisma generate` + `db:seed` + real Redis/BullMQ verification) and separately approved Stage 3 Git commit/push.

## 5. Decisions and Questions
- **Confirmed User Decisions (Preserved Without Change):**
  - `Q1-A`: Wait for `feat/meetings-cloud-recordings` merge into `main`, then fetch updated `origin/main` and create `feat/meetings-recording-shares`. Upstream policies untouched.
  - `Q2-A`: Send Email 12.3 for `email`, approved access requests (when newly created or reactivated from revoked), and eligible non-kicked `all_attendees` (excluding owner); never mass-email `all_company` (`notified_at = NULL`).
  - `Q3-A`: Nonexistent recording → `404`; unauthorized existing recording → `403 RECORDING_ACCESS_DENIED` (`{ canRequestAccess: true, hasPendingRequest }`, zero metadata); view-only `/download` → `403 RECORDING_DOWNLOAD_NOT_ALLOWED`; allowed `/play` → `{ url, expiresIn: 300, canDownload, recording: { id, meetingTitle, startedAt, durationSeconds, ownerName } }`; `GET /recordings/:id` stays tenant-scoped (`D6-B`).
  - `Q4-A`: Post-commit best-effort `in_app` + `email` (`recording.access_requested`) to owner with `dedupeKey: "recording-access-request:${request.id}"` (only when a new pending request is committed; never on `409 RECORDING_ACCESS_ALREADY_GRANTED`).
  - `Q5-A`: Owning tenant `trial`/`active`/`past_due`/`restricted` allowed; `suspended`/`cancelled`/`deleted`/`blocked` denied; caller's own account status and active/non-deleted user checks also enforced.
  - `Q6-A`: Re-sharing or approving an existing/revoked target upserts/reactivates in place under `R1 recordings FOR UPDATE`, clearing `revoked_at`, preserving row `id` (`recording_views.share_id` intact), and preserving active `view_download` on approve.
  - `RQ-1-A`: `all_company` membership is dynamic (newly active company employees gain access; disabled/deleted lose access).
  - `RQ-2-A`: Exclude kicked attendees (`meeting_participants.kicked_at IS NOT NULL`) from both `all_attendees` access and Email 12.3.
  - `RQ-3-A`: Keep existing schema (no new table). Each recipient has an independent `notifications` record and BullMQ job; a successful `notify()` queue call does not prove delivery. `recording_shares.notified_at` is strictly an aggregate indicator that at least one notification was successfully queued (does not prove all intended recipients were queued, nor delivery or read; partial fan-out is possible). Dedupe keys: `recording-shared:${share.id}:${email}` (initial) and `recording-shared:${share.id}:re:${prevRevokedAt}:${email}` (reactivation).
  - `RQ-4-A`: `ON DELETE RESTRICT` on `shared_by`, `recording_views.user_id`, `recording_access_requests.user_id`; `ON DELETE SET NULL` on nullable `viewer_user_id`. Future `FR-VWR-08` must soft-delete/anonymize `users` or archive/delete child rows before hard delete.
  - `RQ-5-A`: Accept 300-second signed-URL residual exposure after revocation (matching Drive TTL).
  - `RQ-6-A`: Use existing notification infrastructure and accept best-effort notification delivery via BullMQ `attempts: 5` (**5 total processing attempts: 1 initial attempt + up to 4 retries**, existing exponential backoff). Do not add a resend endpoint, new tables, columns, queues, or notification-recovery mechanisms. Enqueue failures or terminal `failed` rows are not automatically retried or recovered by this feature; existing BullMQ failed-job replay is not a recovery mechanism unless the notification row is also transitioned back to `queued`. This limitation affects notification delivery only and never revokes, rolls back, or alters an already-created share or approved access request.
  - **Stage 1 Revision Confirmations (`Rev-1`..`Rev-7`):**
    - Email 12.3 sent ONLY on newly created or reactivated-from-revoked shares; never on repeated `POST`, `PATCH`, changes to an already-active share, or a separate approval-confirmation event.
    - `POST /access-requests` returns `409 RECORDING_ACCESS_ALREADY_GRANTED` when caller already has access via active share OR as recording owner, with zero side effects.
    - `PATCH /shares/:shareId` tri-state `expiresAt`: omitted = unchanged, `null` = remove expiry, non-null future datetime = set/update.
    - `POST /shares` bulk atomicity in 1 TX; deduplicate normalized emails within request; deterministic HTTP status `201 Created` (all newly created) vs `200 OK` (≥ 1 updated/reactivated).
    - Explicit 6-method cross-tenant repository allowlist (§6.2 B / §9.3); all 14 owner-management methods bind `meetings.tenant_id = ${tenantId}`.
    - Standardized owner authorization wording: *"The recording owner is always authorized without requiring a share, subject to account, tenant, and recording availability checks."*
    - BigInt IDs (`recording_views.id`) strictly strings at API params, DTOs, and cursors; native `BigInt` inside repository only.
    - Desktop Screen `7.3` and **Shared With Me** list/view explicitly out of scope.
- **Pending Questions:** None — all open questions (`Q1`–`Q6`, `RQ-1`–`RQ-6`) and all 12 review points are resolved.

## 6. Approvals and Restrictions
- **Explicitly Approved Operations:** Stage 1 planning artifact updates only (including recording confirmed `RQ-6-A`).
- **Operations Still Requiring Explicit Approval:**
  - **Explicit Stage 1 Plan Approval** of the complete revised `IMPLEMENTATION_PLAN.md` (NOT yet granted — approving `RQ-6-A` does not approve Stage 1 or authorize Stage 2).
  - Creation of `feat/meetings-recording-shares` from fetched `origin/main` (strictly after explicit Stage 1 approval AND verified upstream merge of `feat/meetings-cloud-recordings` into `main`).
  - Stage 2 implementation.
  - Separately approved Pre-PR Verification Gate (`prisma migrate deploy`, `prisma generate`, `db:seed`, live MySQL/Redis integration tests).
  - Separately approved Stage 3 Git commit/push (exact commit message).
  - Separately approved Stage 4 HTTP E2E.

## 7. Git State
- **Current Branch:** `feat/meetings-cloud-recordings` (tracking `origin/feat/meetings-cloud-recordings`)
- **HEAD Commit:** `a85ba6b` (`feat(meetings): add cloud recordings lifecycle, storage accounting, webhooks, and search`)
- **Local `origin/main`:** `8b75f52` (`Merge pull request #82 from metasoftware-2030/feat/platform-content`) — **upstream merge prerequisite NOT satisfied** (`a85ba6b` is not in `origin/main`).
- **Intended Feature Branch:** `feat/meetings-recording-shares` (NOT created yet).
- **Working-Tree Status:** Clean on all tracked files; only gitignored Stage 1 artifacts exist under `AGENT/features/meetings-recording-shares/`.
- **Stashes:** 11 pre-existing stashes (`stash@{0}`..`stash@{10}`) untouched.
- **Commit/Push Status:** Zero commits, pushes, branch creations, fetches, or merges performed.

## 8. Verification Results
- **Commands Executed:** Read-only Git inspection (`git status --short --branch`, `git log`, `git branch -vv`) and read-only source inspections (`constants.ts`, `worker.ts`, `share-link.schemas.ts`, `notification.{service,jobs}.ts`, `queues.ts`).
- **Not Executed:** No code edits, no Prisma/migration/seed commands, no Postman edits, no DB/Redis/BullMQ operations, no Jest/build runs (Stage 1 restriction).

## 9. Blockers and Risks
- **Stage 1 Approval Gate:** Complete revised `IMPLEMENTATION_PLAN.md` awaits explicit user approval (not yet granted).
- **Upstream Merge Prerequisite (`Q1-A`):** Verified NOT yet satisfied (`origin/main` at `8b75f52` does not contain `feat/meetings-cloud-recordings` `a85ba6b`).
- **Documented Infrastructure Limitations:**
  - `RQ-6-A`: Best-effort notification delivery via existing BullMQ `attempts: 5` (**5 total processing attempts: 1 initial attempt + up to 4 retries**, exponential backoff). Enqueue failures or terminal `notifications.status = 'failed'` rows are not automatically retried/recovered by this feature, and BullMQ failed-job replay is not a recovery mechanism unless the notification record is also transitioned back to `queued` (`notification.jobs.ts` L149). Affects notification delivery only — never revokes, rolls back, or alters committed shares or approved access requests.
  - `RQ-3-A`: `recording_shares.notified_at` is strictly an aggregate indicator that at least one notification was successfully queued (not proof that all intended recipients were queued, nor delivery or read; partial fan-out is possible).
  - `RQ-5-A`: 300-second stateless signed-URL residual exposure after revocation.
  - `RQ-4-A`: Future `FR-VWR-08` cleanup must soft-delete/anonymize `users` or archive/delete child rows before hard delete.
  - Point 4: `recording_views` records authorized URL issuances only, not watch duration/completion.
  - Point 12: Real InnoDB `CHECK`/`UNIQUE`/`VIRTUAL pending_key`/locking & real Redis/BullMQ verification deferred to separately approved Pre-PR Verification Gate.

## 10. Next Permitted Action
- **Stop and wait** for:
  1. Explicit Stage 1 approval of the complete revised `IMPLEMENTATION_PLAN.md`, and
  2. Confirmation that `feat/meetings-cloud-recordings` has been merged into `main` (to be verified by fetching `origin/main` before creating `feat/meetings-recording-shares`).

## 11. Evidence and References
- Revised Plan: `AGENT/features/meetings-recording-shares/IMPLEMENTATION_PLAN.md`
- Upstream Feature Handoff: `AGENT/features/meetings-recordings/HANDOFF.md`
- Notification Pipeline Sources Inspected: `src/modules/platform/notifications/{notification.service,notification.jobs}.ts`, `src/core/queue/queues.ts`, `src/config/constants.ts`, `src/apps/worker.ts`

## 12. Handoff Notes
- Keep `AGENT/features/meetings-recording-shares/` separate from `AGENT/features/meetings-recordings/`.
- Never alter upstream `feat/meetings-cloud-recordings` recording eligibility, storage-estimation, quota, or duration rules.
- Never run `prisma migrate*`, `prisma generate`, `db:seed`, or live DB/Redis tests during Stage 1 or Stage 2.
- Preserve all 11 pre-existing Git stashes untouched.

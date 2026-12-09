# Task Handoff — Meetings Recording Sharing, Access Requests & Views

**Last Updated:** 2026-12-09T14:45:00+02:00
**Current Status:** Awaiting Approval (Stage 1 Plan Saved)
**Current Workflow:** Stage 1
**Last Updated By:** Current task agent

## 1. Task Objective
- Implement cloud meeting recording sharing, viewer access checks, playback/download signed URLs, view/download logging, access requests (request/list/approve/deny), and Email 12.3 notifications in `src/modules/meetings/recording-shares/`.
- Authoritative references:
  - `Mail_Real_BRD_v1.8` (§10.2 `FR-REC-12`..`FR-REC-20`, `BR-24`, `BR-25`, `FR-VWR-02`, `D-11`, `UC-03` steps 6–7, alternatives & acceptance)
  - `Mail_Real_Schema_Lessons` & `Schema_Guides/Schema_meetings` (`recording_shares`, `recording_views`, `recording_access_requests`)
  - `Mail_Real_Backend_Architecture` (§11, §13, §14)
  - `MailReal-Desktop-Complete.html` (screens `4.7`, `5.4`, `7.4`; email `12.3`)
  - Plan: `AGENT/features/meetings-recording-shares/IMPLEMENTATION_PLAN.md`

## 2. Current State
- **Implementation State:** Not started (Stage 1 read-only discovery & planning complete). Zero application, schema, migration, test, or Postman files have been modified.
- **Last Completed Step:** Completed mandatory context recovery, BRD/Schema Lessons/Architecture/Desktop HTML/codebase inspection, and saved `AGENT/features/meetings-recording-shares/IMPLEMENTATION_PLAN.md`.
- **Current Stage & Approval Boundary:** Stopped at Stage 1 hard stop. Awaiting explicit user approval of `IMPLEMENTATION_PLAN.md`, confirmation of unresolved questions `Q1`–`Q6`, and the exact feature branch name.

## 3. Completed Work
- Reviewed `AGENT/TASK_INSTRUCTIONS.md`, `.agents/skills/start-task/SKILL.md`, `AGENT/project-context/{README,MODULE_DEPENDENCIES,AUTHENTICATION_AND_SECURITY,API_ARCHITECTURE,DATABASE_ARCHITECTURE}.md`, and `AGENT/features/meetings-recordings/HANDOFF.md`.
- Verified BRD v1.8 (`§10.2`, `§10.3`, `BR-24`, `BR-25`, `D-11`, `UC-03`), Schema Lessons (`recording_shares`, `recording_views`, `recording_access_requests`), Desktop HTML (`4.7`, `5.4`, `7.4`, `12.3`), `prisma/schema/{meetings,identity}.prisma`, `prisma/README.md`, and `prisma/migrations/20261214120000_meetings_recordings/migration.sql`.
- Inspected existing source code across `src/modules/meetings/`, `src/modules/storage/`, `src/modules/identity/`, `src/modules/platform/notifications/`, `src/core/{auth,db,errors,events,utils}/`, and `src/apps/{api,wire-identity-deps,worker}.ts`.
- Verified `src/modules/meetings/recording-shares/` currently holds 5 empty files + 1 `test.todo` placeholder.
- Saved Stage 1 plan at `AGENT/features/meetings-recording-shares/IMPLEMENTATION_PLAN.md`.

## 4. Remaining Work
- User confirmation on `Q1`–`Q6` and explicit Stage 1 approval + exact feature branch name.
- Pre-implementation Git workflow (branch creation per confirmed `Q1`).
- Stage 2 implementation, offline verification, Postman collection update, project-context updates, PR draft, and `IMPLEMENTATION_REPORT.md`.
- Optional separately approved Pre-PR Verification Gate (`prisma migrate deploy`, `prisma generate`, `npm run db:seed`, real MySQL/Redis integration tests) and Stage 3 Git commit/push.

## 5. Decisions and Questions
- **Confirmed User Decisions:** None yet beyond the task prompt requirements.
- **Rejected Proposals:** None.
- **Pending Questions (documented in `IMPLEMENTATION_PLAN.md` §3.2):**
  - `Q1`: Base branch (`origin/main` after merging `feat/meetings-cloud-recordings` vs stacking on `feat/meetings-cloud-recordings`) and exact feature branch name.
  - `Q2`: Email 12.3 recipients for `all_attendees` and `all_company` (recommended: `email` + `all_attendees`; skip mass email for `all_company`).
  - `Q3`: No-permission error contract & `/play` response metadata (recommended: `404` nonexistent, `403 RECORDING_ACCESS_DENIED` with `{ canRequestAccess, hasPendingRequest }` and zero recording metadata, `403 RECORDING_DOWNLOAD_NOT_ALLOWED` for view-only download, playback summary on allowed `/play`).
  - `Q4`: Owner notification on incoming access request (`in_app` + `email` vs owner-pull only).
  - `Q5`: Checking recording's owning tenant status during playback/download (recommended: allow `trial`/`active`/`past_due`/`restricted`, deny `suspended`/`cancelled`/`deleted`/`blocked`).
  - `Q6`: Re-sharing an existing or previously revoked `(recording_id, audience, email)` target under the `UNIQUE` constraint (recommended: upsert/reactivate in place under `recordings FOR UPDATE`).

## 6. Approvals and Restrictions
- **Explicitly Approved Operations:** None (Stage 1 planning only).
- **Operations Still Requiring Explicit Approval:**
  - Stage 1 plan approval + feature branch creation (to enter Stage 2).
  - Pre-PR Verification Gate (`prisma migrate*`, `prisma generate`, `db:seed`, live DB/Redis tests).
  - Stage 3 Git commit/push (with exact commit message).
  - Stage 4 optional HTTP E2E.

## 7. Git State
- **Current Branch:** `feat/meetings-cloud-recordings` (tracking `origin/feat/meetings-cloud-recordings`)
- **HEAD Commit:** `a85ba6b` (`feat(meetings): add cloud recordings lifecycle, storage accounting, webhooks, and search`)
- **Base `origin/main`:** `8b75f52` (does not yet contain `feat/meetings-cloud-recordings`)
- **Working-Tree Status:** Clean on tracked files; only gitignored files created under `AGENT/features/meetings-recording-shares/`.
- **Stashes:** 11 pre-existing stashes (`stash@{0}`..`stash@{10}`) untouched.
- **Commit/Push Status:** No commits or pushes made for this task.

## 8. Verification Results
- **Commands Executed:** Read-only Git status/log/stash inspection and read-only spec/source inspection only.
- **Not Executed:** No code, test, build, Prisma, or DB commands executed (Stage 1 restriction).

## 9. Blockers and Risks
- **Branch Dependency (`Q1`):** `recordings` table (`20261214120000_meetings_recordings`) exists on `feat/meetings-cloud-recordings`, not yet on `origin/main`.
- **MySQL `NULL` Uniqueness & Error 3823:** `UNIQUE (recording_id, audience, email)` does not prevent duplicate `NULL` emails for `all_attendees`/`all_company` (mitigated via `recordings FOR UPDATE` lock + upsert), and `pending_key` MUST be `VIRTUAL` (not `STORED`) so `recording_id ON DELETE CASCADE` stays valid in MySQL 8.0.16+.

## 10. Next Permitted Action
- **Stop and wait for explicit user approval** of `AGENT/features/meetings-recording-shares/IMPLEMENTATION_PLAN.md`, answers to `Q1`–`Q6`, and the exact feature branch name. Explicit user approval is required before creating a branch or editing any implementation file.

## 11. Evidence and References
- Plan: `AGENT/features/meetings-recording-shares/IMPLEMENTATION_PLAN.md`
- Prerequisite feature handoff: `AGENT/features/meetings-recordings/HANDOFF.md`
- Prerequisite migration: `prisma/migrations/20261214120000_meetings_recordings/migration.sql`

## 12. Handoff Notes
- Keep `AGENT/features/meetings-recording-shares/` strictly separate from `AGENT/features/meetings-recordings/`.
- Do not run `prisma migrate*`, `prisma generate`, or `db:seed` during Stage 1 or Stage 2.
- Preserve all 11 pre-existing Git stashes untouched.

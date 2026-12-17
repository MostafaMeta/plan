# Task Handoff — Webmail Messages API (`mail/messages` + `MailServer`)

**Last Updated:** 2026-12-16 16:25+02:00
**Current Status:** Awaiting Approval
**Current Workflow:** Stage 1
**Last Updated By:** Current task agent

## 1. Task Objective
- Add the own-mailbox webmail REST API under `src/modules/mail/messages/` (`/api/v1/mail/folders`, `/messages`, `/messages/:id`, `/messages/send`, `/drafts`, `/drafts/:id`, `/search`) on top of an extended `MailServer` interface and in-memory `FakeMailServer` (`src/integrations/mail-server/`).
- Enforce `mailboxes.daily_send_limit` (`BR-03` 50/day trial, `§36.1` Personal limits → `429`), account status sending rules (`§25`), Personal 7-day test-period content validation via DI (`Q5-A`), strict own-mailbox/tenant isolation (`404` on foreign message/draft IDs), and Jest coverage using `FakeMailServer` only.
- Authoritative plan: `AGENT/features/mail/webmail-messages/IMPLEMENTATION_PLAN.md`.

## 2. Current State
- Stage 1 review and planning completed, and all five design questions (`Q1`–`Q5`) resolved and recorded in `IMPLEMENTATION_PLAN.md`.
- Last completed step: Updated `AGENT/features/mail/webmail-messages/IMPLEMENTATION_PLAN.md` and `HANDOFF.md` with the user's confirmed decisions for `Q1`–`Q5`.
- Current approval boundary: Hard stop at Stage 1 — awaiting explicit Stage 1 approval and the exact feature branch name before any branch creation or implementation changes.

## 3. Completed Work
- Reviewed `AGENT/TASK_INSTRUCTIONS.md`, `.agents/skills/start-task/SKILL.md`, `AGENT/project-context/*`, `AGENT/foundation/brd_extracted.txt` (`FR-WEB-01..07`, `FR-PER-02`, `FR-PER-08`, `BR-03`, `BR-19`, `§25`, `§26`, `§36.1`), `AGENT/foundation/schema_lessons.txt` (Lesson 13 `mail`), `AGENT/foundation/architecture.txt` (`§14`, `§15`), `AGENT/foundation/MailReal-Desktop-Complete.html` (screens `3.1`, `3.2`, `3.3`, `10.1`), `prisma/README.md`, `prisma/schema/mail.prisma`, `prisma/schema/personal.prisma`.
- Inspected actual source code: `src/integrations/mail-server/*`, `src/modules/mail/*`, `src/modules/personal/accounts/account.service.ts`, `src/apps/api.ts`, `src/apps/wire-personal-deps.ts`, `src/core/auth/*`, `src/core/errors/*`, `src/core/http/*`, `src/core/logger/logger.ts`, `src/core/security/html-sanitizer.ts`, `src/modules/identity/auth/viewer-isolation.routes.test.ts`.
- Verified Git state (see §7).
- Saved and updated `AGENT/features/mail/webmail-messages/IMPLEMENTATION_PLAN.md` with all five confirmed user decisions (`Q1-B`, `Q2-A`, `Q3-A`, `Q4-A`, `Q5-A`).

## 4. Remaining Work
- Obtain explicit Stage 1 approval and exact feature branch name from the user.
- Stage 2: Create feature branch from `origin/main` (preserving uncommitted local changes), implement `MailServer` / `FakeMailServer` extensions and `src/modules/mail/messages/` + `wire-personal-deps.ts` DI hook, run offline Jest + static checks, update Postman collection & docs, and write `IMPLEMENTATION_REPORT.md` + `AGENT/PR/mail-webmail-messages.md`.
- Stage 3: Separate approval + exact commit message for commit and push.
- Pre-PR Verification Gate: Not Applicable (no Prisma schema/migration/seed changes; Jest uses `FakeMailServer` only).

## 5. Decisions and Questions
- **Confirmed user decisions (2026-12-16):**
  - **Q1 — Option B:** Only `POST /api/v1/mail/drafts` (create, `201`) and `PUT /api/v1/mail/drafts/:id` (update existing own draft by URL ID, `200`; `404 MESSAGE_NOT_FOUND` for unknown/foreign/non-draft ID; never creates implicitly). Do not implement `PUT /api/v1/mail/drafts` or body-based `draftId` draft updates.
  - **Q2 — Option A:** `GET /api/v1/mail/messages/:id` marks unread messages `read: true` only when `accessLevel === "full"` and `mailbox.status === "active"`; in `restricted` (`read-only`) status or `disabled` mailbox, returns `200 OK` without modifying flags.
  - **Q3 — Option A:** `DELETE /api/v1/mail/messages/:id` moves the message to `trash` and returns `200 OK` with updated message DTO; idempotent `200 OK` no-op when already in `trash`; never permanently deletes.
  - **Q4 — Option A:** `folder=starred` and `GET /api/v1/mail/search` exclude `spam` and `trash`; `PATCH /api/v1/mail/messages/:id` `folder` accepts only `inbox | spam | trash` and rejects `starred`, `sent`, `drafts` with `422`.
  - **Q5 — Option A:** Wire existing `personalAccountService.validateTestPeriodSendContent` via optional DI hook (`configureMailSendContentValidator`) in `src/apps/wire-personal-deps.ts` (0 circular deps, `422 PERSONAL_TEST_PERIOD_RESTRICTED_CONTENT` on Personal test-period violation; Workspace and post-test-period Personal unchanged).
- **Rejected proposals:**
  - Q1 Options A & C (`PUT /api/v1/mail/drafts` / body-based `draftId` updates).
  - Q2 Option B (auto-marking read during `restricted` read-only status).
  - Q3 Options B & C (`204` response / permanent delete on second `DELETE`).
  - Q4 Option B (searching `spam`/`trash` and allowing arbitrary physical folder moves).
  - Q5 Option B (leaving Personal test-period content validator unwired).
- **Pending questions:** None.

## 6. Approvals and Restrictions
- **Explicitly approved:** Stage 1 discovery, planning, and updating `IMPLEMENTATION_PLAN.md` + `HANDOFF.md` with confirmed Q1–Q5 decisions.
- **Unauthorized (must NOT execute):** Stage 2 code/test/Postman edits, Git branch creation/switching/commit/push, Prisma/DB commands, Stage 3, Stage 4.

## 7. Git State
- **Current branch:** `feat/personal-meeting-rules`
- **HEAD commit:** `15d92d7` (`feat(meetings): implement personal meeting credit, length, warning, and continuation rules`)
- **Working-tree status:**
  - Modified (pre-existing, untouched): `docs/postman/Mail-Real all team.postman.json` (`+154 / -4713`)
  - Stage 1 docs (ignored by Git under `AGENT/`): `AGENT/features/mail/webmail-messages/IMPLEMENTATION_PLAN.md`, `AGENT/features/mail/webmail-messages/HANDOFF.md`
- **Stashes:** 11 pre-existing stashes (`stash@{0}`..`stash@{10}`); none touched.
- **Commit/push status:** Not committed or pushed.

## 8. Verification Results
- Stage 1 read-only inspection and plan updates only; no build, test, DB, or Git mutation commands executed.

## 9. Blockers and Risks
- **Pre-existing uncommitted file:** `docs/postman/Mail-Real all team.postman.json` has uncommitted modifications on `feat/personal-meeting-rules`. Before creating the new feature branch from `origin/main` in Stage 2, verify whether `git checkout -b <branch> origin/main` would conflict with it and preserve user work safely.
- **`FakeMailServer.listMessages` collision:** Existing synchronous helper `FakeMailServer.listMessages(address)` is used in 2 test files (`fake.mail-server.append.test.ts`, `mail.deletion.jobs.test.ts`); plan renames it to `peekMessages`.

## 10. Next Permitted Action
- Wait for the user's explicit Stage 1 approval and the exact feature branch name before beginning the pre-implementation Git workflow and Stage 2.
- **Requires explicit user approval:** Yes.

## 11. Evidence and References
- `AGENT/features/mail/webmail-messages/IMPLEMENTATION_PLAN.md`
- `src/integrations/mail-server/mail-server.interface.ts`, `src/integrations/mail-server/fake.mail-server.ts`
- `src/modules/mail/mail.router.ts`, `src/modules/mail/mail.addresses.ts`, `src/modules/mail/mail.jobs.ts`
- `src/modules/personal/accounts/account.service.ts`, `src/apps/wire-personal-deps.ts`

## 12. Handoff Notes
- Personal mailboxes use `domains.purpose = "personal_custom"` and `isTemporarySubdomain = true`; always resolve the mail-server address through `buildMailServerAddress` (`localPart@mailreal.eg`), never `${localPart}@${domain.name}`.
- No database migrations or `prisma generate` are required for this feature.
- All five Stage 1 design decisions (`Q1-B`, `Q2-A`, `Q3-A`, `Q4-A`, `Q5-A`) are now finalized and authoritative.

# Task Handoff — Workspace API Fixes, Notifications, Recordings & Post-Quantum Crypto

**Last Updated:** 2026-12-17 13:25 +02:00  
**Current Status:** Awaiting Approval  
**Current Workflow:** Stage 1  
**Last Updated By:** Current task agent

## 1. Task Objective
- Fix API bugs and gaps found during frontend testing (Workspace test sections 11–15): cursor pagination row-drop (`nextCursor` + `skip: 1`), notifications (`title`/`body` in request locale, `link`, `POST /read-all`, `GET /unread-count`), and recordings (`/play` view-per-session dedupe, `GET /recordings/:id/summary`, `GET /meetings/:id/recordings/active`, hiding revoked shares by default, access-request link to `/meetings/:meetingId/recording?recording=:id`).
- Confirm `GET /api/v1/me` permissions (Req #4 & #12) are already done on `origin/main` (PR #107, `b99a807`).
- Complete post-quantum cryptography inventory (`docs/security/crypto-inventory.md`) and hardening: enforce `>= 32` random bytes for HMAC/AES secrets in `env.ts`, pin JWT algorithms (`HS256`), prefix encrypted values at rest with `v1:` behind one crypto module (decrypting legacy values), raise Send API key entropy to 256 bits, raise new DKIM RSA keys to 3072 bits + write & test DKIM rotation procedure on localhost with the DNS fixture, zero new npm dependencies.
- Plan path: `AGENT/features/api-fixes-and-post-quantum-crypto/IMPLEMENTATION_PLAN.md`.

## 2. Current State
- Stage 1 read-only discovery completed against `origin/main` (`874c297`), Prisma schemas, `prisma/README.md`, `AGENT/project-context/*`, `docs/reports/notifications-rendered-content.md`, and full-repo cryptographic grep.
- Last completed step: Saved `AGENT/features/api-fixes-and-post-quantum-crypto/IMPLEMENTATION_PLAN.md` and this `HANDOFF.md`.
- Current approval boundary: **Hard stop at Stage 1.** Waiting for explicit user approval of the plan, confirmation of Q1–Q6, and the exact feature branch name before entering the pre-implementation Git workflow and Stage 2.

## 3. Completed Work
- Verified `origin/main` (`874c297`) includes PR #107 (`b99a807`) with `src/modules/identity/me/me.permissions.ts` implementing Req #4 and #12.
- Audited all `skip: 1` and `buildPaginatedResult` callers across `origin/main` (found 5 `buildPaginatedResult` callers + `mailbox.repository.ts` sharing the drop-row bug).
- Audited `notification.inbox.service.ts`, `notification.repository.ts`, `notification.service.ts`, and `prisma/seed/platform.seed.ts` (including discovering missing `tenantId` in `recording-share.service.ts:2037` causing `recording.access_requested` `in_app` notifications to be silently skipped).
- Audited `recording.routes.ts`, `recording.service.ts`, `recording.repository.ts`, `recording-share.routes.ts`, `recording-share.service.ts`, `recording-share.repository.ts`, and `prisma/schema/meetings.prisma`.
- Completed full-repo cryptographic search on `origin/main` covering `createCipheriv`, `createDecipheriv`, `createHmac`, `createHash`, `randomBytes`, `jwt.sign`, `jwt.verify`, `generateKeyPair`, `argon2`, `hkdf`, `timingSafeEqual`, and TLS usages (identified 7 unpinned JWT files, `card-token.ts` legacy regex compatibility requirement, 128-bit `api-key.service.ts` entropy gap, `env.ts` 16-byte hex/short secret gaps, and 4 inline RSA-2048 DKIM sites).
- Created `AGENT/features/api-fixes-and-post-quantum-crypto/IMPLEMENTATION_PLAN.md` and `HANDOFF.md` only. Zero source/test/schema/git mutations performed.

## 4. Remaining Work
- User confirmation on Q1–Q6 and explicit Stage 1 approval + feature branch name.
- Pre-implementation Git workflow (handle uncommitted `docs/postman/Mail-Real all team.postman.json` per user direction, `git fetch origin main`, `git checkout -b <branch> origin/main`).
- Stage 2 implementation, offline tests, Postman update, `IMPLEMENTATION_REPORT.md`, `AGENT/PR/api-fixes-and-post-quantum-crypto.md`, and project-context updates.
- Pre-PR Verification Gate (only if Q1 Option B migration is chosen; Not Applicable under recommended Q1 Option A).
- Stage 3 Git commit/push (separate approval + exact commit message).

## 5. Decisions and Questions
- Confirmed user decisions: None yet beyond the task prompt.
- Rejected proposals: None yet.
- Pending questions (documented in `IMPLEMENTATION_PLAN.md` §3.3):
  - **Q1:** `/play` view-per-session dedupe via Redis `SET NX` (Option A, recommended, zero migration) vs MySQL `session_id` + `VIRTUAL` unique index (Option B, requires migration).
  - **Q2:** Notification `link` relative-path derivation & `recording.ready` target URL, response shapes (`{ updatedCount, readAt }`, `{ unreadCount }`), and `GET /unread-count` status guard (`read-only` vs `full`).
  - **Q3:** `GET /meetings/:id/recordings/active` caller scope & `{ active, recording }` response shape; `GET /recordings/:id/summary` returning `200` with `playable: false` for non-ready recordings.
  - **Q4:** Include `mailbox.repository.ts` + deterministic `id` tie-breakers in pagination fix.
  - **Q5:** `env.ts` 32-byte check (including rejecting pure-hex `< 64` chars & prod defaults) and DKIM rotation scope (documented runbook + RSA-3072 + DNS fixture test vs new DB/HTTP rotation endpoints).
  - **Q6:** Exact feature branch name and how to preserve/handle the existing uncommitted change in `docs/postman/Mail-Real all team.postman.json` before switching from `feat/personal-meeting-rules` to `origin/main`.

## 6. Approvals and Restrictions
- Explicitly approved operations: Stage 1 discovery and planning only.
- Operations still requiring approval: Stage 2 implementation, feature branch creation, any DB/Prisma operations (Pre-PR Verification Gate, if needed), Stage 3 Git commit/push, Stage 4 HTTP E2E.
- Restrictions observed: No code, tests, schemas, migrations, Postman files, or Git branches were created or modified.

## 7. Git State
- **Current branch:** `feat/personal-meeting-rules`
- **HEAD commit:** `15d92d7` (`feat(meetings): implement personal meeting credit, length, warning, and continuation rules`)
- **Target `origin/main` commit:** `874c297` (`fix(auth): no rate limit on session refresh; limits stay on OTP only`; includes PR #107 `b99a807`)
- **Working-tree status (verified via `git status --short` after Stage 1 save):**
  - Pre-existing / concurrent unrelated uncommitted changes (untouched by this task): `docs/postman/Mail-Real all team.postman.json`, `src/apps/wire-personal-deps.ts`, `src/core/errors/error-codes.ts`, `src/core/errors/messages.ar.ts`, `src/core/errors/messages.en.ts`, `src/integrations/mail-server/*`, `src/modules/identity/auth/viewer-isolation.routes.test.ts`, `src/modules/mail/index.ts`, `src/modules/mail/mail.deletion.jobs.test.ts`, `src/modules/mail/mail.router.ts`, and untracked `src/integrations/mail-server/fake.mail-server.messages.test.ts`, `src/modules/mail/messages/` (appear to belong to an unrelated `webmail-messages` task running concurrently in the same workspace).
  - Created by this task (gitignored under `AGENT/`): `AGENT/features/api-fixes-and-post-quantum-crypto/IMPLEMENTATION_PLAN.md`, `AGENT/features/api-fixes-and-post-quantum-crypto/HANDOFF.md`.
- **Stashes:** 11 pre-existing stashes (`stash@{0}`..`stash@{10}`), untouched.
- **Commit/push status:** Not committed, not pushed.

## 8. Verification Results
- Commands executed (read-only inspection only): `git status`, `git branch`, `git log`, `git stash list`, `git diff --stat`, `git grep`, `git show`.
- Passed / Failed / Skipped / Blocked / Not Executed: No build/test/lint/DB commands executed in Stage 1.

## 9. Blockers and Risks
- **Git checkout mismatch & dirty Postman file:** Workspace is on `feat/personal-meeting-rules` (behind `origin/main`) with an unstaged `-4713/+154` diff on `docs/postman/Mail-Real all team.postman.json`. Must not discard or auto-stash without explicit user guidance (Q6) before branching from `origin/main`.
- **Card-token compatibility risk:** `src/integrations/payments/card-token.ts` matches encrypted values by regex; must be updated alongside `encryption.ts` `v1:` prefixing.
- **Silent `in_app` drop risk:** `recording-share.service.ts:2037` omits `tenantId` on `recording.access_requested` `in_app` notify; planned for fix in Stage 2.

## 10. Next Permitted Action
- Wait for explicit user approval of `IMPLEMENTATION_PLAN.md`, answers to Q1–Q6, and the exact feature branch name.
- Explicit user approval is **required** before any Git branch creation or Stage 2 file edits.

## 11. Evidence and References
- Plan: `AGENT/features/api-fixes-and-post-quantum-crypto/IMPLEMENTATION_PLAN.md`
- Inspected `origin/main` commits: `874c297`, `b99a807` (PR #107 `me.permissions.ts`).
- Inspected docs: `AGENT/TASK_INSTRUCTIONS.md`, `AGENT/project-context/*`, `docs/reports/notifications-rendered-content.md`, `prisma/README.md`, `prisma/schema/meetings.prisma`, `prisma/schema/domains.prisma`, `prisma/schema/storage.prisma`.

## 12. Handoff Notes
- Because the local checkout is still on `feat/personal-meeting-rules`, all file audits in Stage 1 cross-checked `origin/main` via `git show` / `git grep`. After Stage 1 approval and branching from freshly fetched `origin/main`, re-verify any newly landed commits on `origin/main` before editing.

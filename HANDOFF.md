# Task Handoff — Review Day 2: Identity & Personal HTTP Review

**Last Updated:** 2026-12-24 13:10 +02:00
**Handoff Revision:** **Rev. 2**
**Current Status:** Awaiting Day 1 Merge & Explicit Stage 2 Approval (Stage 1 Rev. 2 Complete; Stage 2 **NOT Started**)
**Current Workflow:** Stage 1
**Last Updated By:** Current task agent

## 1. Task Objective
- Review Day 2 across `src/modules/identity` and `src/modules/personal` covering password change/reset, sessions, 2FA sign-in, app passwords, Personal sign-up & reserved names, Personal upgrades & viewer activation, and Viewer accounts in Arabic (`ar`) and English (`en`) across the original **25 Postman requests** (Folders `04`, `06`, `08`, `13`, `47`, `48`, `49`).
- Authoritative plan: `AGENT/features/review-day2-identity-personal/IMPLEMENTATION_PLAN.md` (**Rev. 2**).

## 2. Current State
- **Stage 1 discovery & planning (Rev. 2):** Completed.
- **Stage 2 implementation:** **NOT STARTED** (strictly blocked on Review Day 1 merge into `origin/main` per `Q1 = B`, post-merge reconciliation, and explicit Stage 2 approval).
- **Last completed step:** Recorded all 5 confirmed user decisions (`Q1 = B`, `Q2 = A`, `Q3 = B`, `Q4 = feat/review-day2-identity-personal`, `Q5 = strict stage separation`), verified live Git state showing Review Day 1 (`326a53b`) is pushed to `origin/feat/review-day1-auth-http` but not yet merged into `origin/main` (`ae60a28`), inspected BRD §25/§26 + `require-status.ts` + `require-role.ts` + comparable mail/credential routes to build the evidence-based `Q3 = B` App Passwords route matrix, documented Stage 1–4 + Pre-PR Gate deliverables and boundaries, and updated ONLY `IMPLEMENTATION_PLAN.md` (Rev. 2) and this `HANDOFF.md` (Rev. 2).
- **Current approval boundary:** Hard stop at end of Stage 1 Rev. 2. Zero changes to application code, tests, Postman, Prisma, packages, DB/Redis/Docker, or Git branches.

## 3. Completed Work
- Updated ONLY the two authorized Stage 1 files:
  - `AGENT/features/review-day2-identity-personal/IMPLEMENTATION_PLAN.md` (**Rev. 2**)
  - `AGENT/features/review-day2-identity-personal/HANDOFF.md` (**Rev. 2** — this file)
- Verified read-only repository facts (2026-12-24):
  - Review Day 1 (`feat/review-day1-auth-http`, `326a53b`) is committed & pushed, NOT yet merged into `origin/main` (`ae60a28`).
  - Inspected `326a53b` preview: `F-01` (`me.schemas.ts:27` → `PROFILE_UPDATE_FIELD_REQUIRED`), `F-02` (`error-handler.ts` array recursion), and centralized `clearCustomerSessionCookies(res)` in `src/core/http/cookies.ts` are already in `326a53b`; `F-03`, `F-04`, `F-05` (`session.controller.ts`), `F-06`, and `Q3 = B` (`app-passwords.routes.ts`) remain for Day 2 post-merge.
  - Inspected PR #117 (`ae60a28`, merged into `origin/main`): added `POST /api/v1/personal/activate/resend` as a 4th request in Postman Folder `48` (already verified in Day 1's Stage 4; original 25-request Day 2 scope preserved and discrepancy flagged).
  - Verified BRD §25/§26 & comparable route evidence (`setting.routes.ts`, `migration.routes.ts`, `calendar.routes.ts`, `contact.routes.ts`, `message.routes.ts`, `mailbox.routes.ts`, `api-key.routes.ts`, `audit.routes.ts`) establishing exact `Q3 = B` App Passwords guards: `GET /` → `requireAuth` → `requireStatus("read-only")` → `requireRole("mail.own")`; `POST /` & `DELETE /:id` → `requireAuth` → `requireStatus("full")` → `requireRole("mail.own")`.

## 4. Remaining Work
- Wait for Review Day 1 (`feat/review-day1-auth-http`, `326a53b`) to merge into `origin/main` (`Q1 = B`).
- Perform post-merge reconciliation against the actual merged `origin/main` and confirm minor items in Plan §3.3.
- Receive explicit **Stage 2 approval**.
- **Stage 2 (after approval):** Create `feat/review-day2-identity-personal` from latest fetched `origin/main` → implement reconciled `F-01`–`F-06` + `Q3 = B` + Jest tests → run permitted offline checks → write `IMPLEMENTATION_REPORT.md`, `AGENT/PR/review-day2-identity-personal.md`, `AGENT/project-context/` updates, `HANDOFF.md` → stop.
- **Pre-PR Verification Gate (separate approval, only if needed):** `npm run db:generate` + `npm run typecheck` if Prisma Client is stale.
- **Stage 4 (separate approval):** Local Docker live 25-request `ar`/`en` run, Postman updates & sanitized `ar` examples, Review Day 2 Markdown + PDF report for Ahmed, manifest-scoped cleanup.
- **Stage 3 (separate approval + exact commit message):** Stage reviewed paths only (excluding `AGENT/`), commit, push `feat/review-day2-identity-personal`, verify remote hash.

## 5. Decisions and Questions
- **Confirmed User Decisions (Authoritative — Do Not Re-Ask):**
  - `Q1 = Option B` (wait until Review Day 1 is merged into `origin/main`, reconcile actual merged code before Stage 2).
  - `Q2 = Option A` (implement `F-01`–`F-06` reconciled with Day 1; keep `R-03` Report-Only, no generic Zod fallback translator).
  - `Q3 = Option B` (evidence-based `requireRole("mail.own")` + `requireStatus("read-only")` on `GET` and `requireStatus("full")` on `POST`/`DELETE` in `app-passwords.routes.ts`).
  - `Q4` = exact branch name `feat/review-day2-identity-personal` (do not create before Stage 2 approval).
  - `Q5` = strict separation of Stage 1, Stage 2, Pre-PR Gate (`db:generate` not authorized), Stage 3 (Git publish), and Stage 4 (Postman + sanitized `ar` examples + live Docker run + PDF report).
- **Remaining Confirmations / Open Items (Plan §3.3):**
  1. Day 1 (`326a53b`) not yet merged into `origin/main` (`ae60a28`).
  2. PR #117 added `POST /api/v1/personal/activate/resend` to Folder `48` (26th request in target folders; plan preserves original 25-request scope and cross-references Day 1's Stage 4).
  3. Confirm `requireStatus("full")` on `DELETE /api/v1/auth/app-passwords/:id` (standard BRD §25 & codebase write/revoke rule) vs allowing emergency revocation on `restricted` accounts (`read-only`).
  4. Confirm preferred Stage 3 vs Stage 4 sequence (Stage 4 before Stage 3 in one PR vs Stage 3 after Stage 2 + second Stage 3 after Stage 4).

## 6. Approvals and Restrictions
- **Explicitly approved:** Stage 1 Rev. 2 plan & handoff update ONLY.
- **Explicitly NOT authorized (hard stop):** Starting Stage 2, editing application source code, tests, Postman collections, Prisma schemas/migrations/seeds, creating/switching Git branches, running `npm run db:generate`, migrations, seeds, DB/Redis/Docker commands, committing, pushing, or performing Stage 4 / PDF work.

## 7. Git State
- Current branch: `feat/review-day1-auth-http` (`HEAD` `326a53b`, tracking `origin/feat/review-day1-auth-http`).
- `origin/main`: `ae60a28` (`Merge pull request #117 from metasoftware-2030/update/sessions-and-personal-transitions`).
- Working-tree status: clean (`AGENT/` is gitignored; zero tracked or non-`AGENT/` untracked changes).
- Target branch `feat/review-day2-identity-personal`: does not exist locally or remotely.
- Commit/push status: Not committed, not pushed.

## 8. Verification Results
- No tests, lint, typecheck, Prisma, DB, Redis, Docker, or Postman commands were executed in Rev. 2 (strictly prohibited by Stage 1 Rev. 2 boundaries).
- Earlier Stage 1 Rev. 1 read-only baseline checks remain recorded (`check:circular` PASS `0` cycles; `npx prisma validate` PASS; 441-key error catalog `ar`/`en` parity PASS).

## 9. Blockers and Risks
- **Primary Blocker (`Q1 = B`):** Review Day 1 (`feat/review-day1-auth-http`, `326a53b`) is not yet merged into `origin/main` (`ae60a28`).
- **External Frontend Repo Not Present:** `features/auth/viewer-auth-api.ts` and `features/personal` are outside this workspace.
- **Pre-PR Gate Risk:** `npm run db:generate` is not authorized; if `origin/main` has a stale Prisma Client at Stage 2, `npm run typecheck` will require a separately approved Pre-PR Gate.

## 10. Next Permitted Action
- Wait for: (1) Review Day 1 merge into `origin/main`, (2) user confirmation of Rev. 2 plan & §3.3 items, (3) post-merge reconciliation against actual merged `origin/main`, and (4) explicit Stage 2 approval before creating `feat/review-day2-identity-personal` or editing any implementation file.

## 11. Evidence and References
- Plan (Rev. 2): `AGENT/features/review-day2-identity-personal/IMPLEMENTATION_PLAN.md`
- Day 1 Handoff: `AGENT/features/review-day1-auth-http/HANDOFF.md` (commit `326a53b`)
- Verified commits: `326a53b` (`feat/review-day1-auth-http`), `ae60a28` (`origin/main` / PR #117)
- Q3 evidence files: `src/config/constants.ts`, `src/core/auth/{require-status,require-role,permissions,require-auth}.ts`, `src/modules/mail/{settings/setting,migrations/migration,calendar/calendar,contacts/contact,messages/message,mailboxes/mailbox}.routes.ts`, `src/modules/send/api-keys/api-key.routes.ts`, `src/modules/identity/audit/audit.routes.ts`, `src/modules/identity/auth/app-passwords/*`, `src/modules/identity/auth/viewer-isolation.routes.test.ts`.

## 12. Handoff Notes
- Do NOT start Stage 2 until Review Day 1 (`326a53b`) is verified merged into `origin/main`, actual merged files are reconciled, and the user gives explicit Stage 2 approval.
- Do NOT touch `docs/postman/Mail-Real all team.postman.json` during Stage 2 — per `Q5`, Postman updates, sanitized `ar` examples, runtime Docker verification, and PDF report generation belong strictly to separately approved Stage 4.

# Task Handoff — Abuse & Fraud Reports (`abuse_reports`)

**Last Updated:** 2026-12-17 13:20 +02:00  
**Current Status:** Awaiting Approval  
**Current Workflow:** Stage 1  
**Last Updated By:** Current task agent

## 1. Task Objective
- Implement the Abuse & Fraud reports queue (`abuse_reports` in `src/modules/platform/`), all required report intakes (`fbl_complaint`, `recipient_report`, `auto_detection` for `fraud_signup` and `payment_abuse`, and `staff`), post-commit event handlers in `identity` (blocking accounts via `changeStatus` + `FR-ADM-04` team alert) and `personal` (`FR-PER-20` automatic `spam_suspended_at` and dismissal clearance), admin queue/decision endpoints, and Jest test coverage.
- Authoritative plan: `AGENT/features/abuse-reports/IMPLEMENTATION_PLAN.md`.

## 2. Current State
- **Stage:** Stage 1 (Discovery & Implementation Planning) — **Completed, awaiting explicit user approval and resolution of OQ-1..OQ-8**.
- **Last completed step:** Completed read-only review of BRD v1.8, Schema Lessons, Backend Architecture, Desktop UI HTML (`11.11`, `8.9`, `10.1`, `13.3`), `AGENT/project-context/`, Prisma schemas/migrations/seeds, and all affected modules (`platform`, `identity`, `personal`, `billing`, `send`, `mail`, `meetings`, `core`, `apps`), and saved `AGENT/features/abuse-reports/IMPLEMENTATION_PLAN.md`.
- **Approval boundary:** Hard stop before Stage 2. No source code, Prisma schemas, migrations, seeds, Postman files, or Git branches have been modified.

## 3. Completed Work
- Verified repository state and cross-checked every requirement against actual source code:
  - Confirmed `abuse_reports` does not exist in `prisma/schema/platform.prisma`, migrations, or `src/`.
  - Discovered `src/modules/send/events/event.service.ts` does NOT currently call any `platform` function on `complained` delivery results (material contradiction with Requirement 1; documented as OQ-1).
  - Discovered `payments` (`prisma/schema/billing.prisma`) has no `created_at` column (documented as OQ-4).
  - Discovered `signup_attempts` blocked rows have `user_id = NULL` while `abuse_reports.tenant_id` is `NOT NULL` in Schema Lessons (documented as OQ-3).
  - Verified `changeStatus(..., to: "blocked")` (`src/modules/identity/tenants/tenant-status.service.ts`) already emits `identity.tenant_status_changed`, which already triggers `handleTenantStatusChangedForTeamAlert` (`src/modules/platform/platform.events.ts`) for `FR-ADM-04` and `mail.apply-account-state` (`src/modules/mail/mail.events.ts`), and `requireStatus` / `auth.service.ts` already return `403 ACCOUNT_BLOCKED`.
- Created `AGENT/features/abuse-reports/IMPLEMENTATION_PLAN.md` covering all 14 mandatory sections.

## 4. Remaining Work
- Resolve Open Questions `OQ-1` through `OQ-8` with the user.
- Obtain explicit Stage 1 approval and the exact Stage 2 feature branch name.
- Execute Stage 2 implementation, tests, permitted checks, documentation, and Postman collection update.
- Separately request Pre-PR Verification Gate (for `prisma migrate deploy`, `prisma generate`, seed, and real DB tests) and Stage 3 (commit/push with exact commit message).

## 5. Decisions and Questions
- **Confirmed user decisions:** None beyond initial task requirements.
- **Rejected proposals:** None.
- **Pending questions (all detailed in `IMPLEMENTATION_PLAN.md §3.2`):**
  - `OQ-1`: Wire Send `fbl_complaint` intake in `src/modules/send/events/event.service.ts` (Option A recommended) vs `platform.events.ts` listener vs leave unwired.
  - `OQ-2`: `recipient_report` via `platform/index.ts` function only (Option A recommended) vs also adding an HTTP endpoint now.
  - `OQ-3`: `fraud_signup` with strict `abuse_reports.tenant_id NOT NULL` resolving latest created tenant from same IP (Option A recommended) vs nullable `tenant_id`; also confirm whether `failed_otp` counts as blocked.
  - `OQ-4`: `payment_abuse` rolling window via adding `payments.created_at` + index (Option A recommended) vs Redis sliding window.
  - `OQ-5`: `personal_accounts.spam_suspended_at` sets/clears column only (Option A recommended) vs also pausing outbound mail on MailServer.
  - `OQ-6`: Staff RBAC matrix for `/admin/v1/abuse-reports*` (`super_admin`, `deliverability`, `support` split).
  - `OQ-7`: Strict 7-column `abuse_reports` schema + `/dismiss` and `/act` (`action: "block"`) contract.
  - `OQ-8`: `platform_settings` keys/default threshold values + `auto_detection` open-report deduplication.

## 6. Approvals and Restrictions
- **Approved:** Stage 1 read-only review and planning (`/start-task`).
- **Unauthorized (must wait for explicit approval):**
  - Creating/switching Git branches or modifying implementation/schema/migration/seed/test/Postman files (requires Stage 1 approval + exact branch name).
  - `prisma migrate`, `prisma generate`, `db:seed`, real DB/Redis commands (requires separate Pre-PR Verification Gate approval).
  - `git commit` / `git push` (requires separate Stage 3 approval + exact commit message).
  - Stage 4 HTTP E2E testing (requires separate Stage 4 approval).

## 7. Git State
- **Current branch:** `feat/personal-meeting-rules` (`origin/feat/personal-meeting-rules`)
- **HEAD commit:** `15d92d7d50618a242f5a43833947c17749324cc1`
- **Tracked unrelated modifications (untouched):** `M docs/postman/Mail-Real all team.postman.json`
- **Untracked Stage 1 docs created:** `AGENT/features/abuse-reports/IMPLEMENTATION_PLAN.md`, `AGENT/features/abuse-reports/HANDOFF.md`
- **Stashes:** 11 pre-existing stashes (`stash@{0}`..`stash@{10}`), untouched.
- **Commit/push status:** Nothing committed or pushed.

## 8. Verification Results
- Stage 1 read-only inspection only; no build/test/DB commands executed.

## 9. Blockers and Risks
- `OQ-1` (Send `fbl_complaint` gap on `main`), `OQ-3` (`signup_attempts` null `user_id` vs `abuse_reports.tenant_id NOT NULL`), and `OQ-4` (`payments` missing `created_at`) directly affect schema and intake design and must be decided before Stage 2.
- Unrelated modified file `docs/postman/Mail-Real all team.postman.json` in current working tree must be preserved when switching to the new feature branch in Stage 2.

## 10. Next Permitted Action
- Wait for the user to review `AGENT/features/abuse-reports/IMPLEMENTATION_PLAN.md`, answer `OQ-1`..`OQ-8`, explicitly approve Stage 1, and provide the exact Stage 2 feature branch name.
- If the user answers questions or requests plan revisions without explicitly approving Stage 1, update `IMPLEMENTATION_PLAN.md` and `HANDOFF.md` and wait again.

## 11. Evidence and References
- `AGENT/features/abuse-reports/IMPLEMENTATION_PLAN.md`
- Inspected source files: `prisma/schema/{platform,personal,identity,billing}.prisma`, `src/modules/send/events/event.service.ts`, `src/modules/identity/{tenants/tenant-status.service.ts,auth/signup-guard.service.ts,identity.events.ts,identity.public.ts}`, `src/modules/personal/{accounts/account.service.ts,accounts/account.repository.ts,personal.events.ts}`, `src/modules/billing/kashier-webhooks/kashier-webhook.jobs.ts`, `src/modules/platform/{index.ts,platform.events.ts,admin/admin.service.ts,settings/setting.schemas.ts}`, `src/core/{auth/staff-auth.ts,auth/permissions.ts,auth/require-status.ts,events/events.ts,db/tenant-scope.ts}`, `src/apps/{api.ts,worker.ts,wire-personal-deps.ts}`.

## 12. Handoff Notes
- Remember `src/modules/platform/abuse/abuse.routes.ts` must NOT be re-exported from `src/modules/platform/index.ts`; mount it directly in `src/apps/api.ts` with injected `identity` helpers so `npm run check:circular` stays at `0` cycles.
- Do not run `prisma generate` or `prisma migrate` during Stage 2.

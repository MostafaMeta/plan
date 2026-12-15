# Task Handoff — Platform Abuse & Fraud Queue (`platform-abuse-reports`)

**Last Updated:** 2026-12-15 16:25 +02:00
**Current Status:** Awaiting Approval
**Current Workflow:** Stage 1 (Plan Revision v2 Complete — Plan-Only)
**Last Updated By:** Current task agent

## 1. Task Objective
- Revise and deeply audit the Stage 1 implementation plan for the Platform Abuse & Fraud Queue (`abuse_reports` in `src/modules/platform/`, plus event handlers/detectors in `identity`, `personal`, `mail`, `billing`, and `send`) after incorporating the user's confirmed decisions for `Q1`–`Q6`.
- References: `Mail_Real_BRD_v1.8` (§5.2, §16, §17, §25, `FR-PER-20`, `FR-VWR-07`, `L-14`, `BR-18`, `BR-21`, `BR-26`, `FR-DLV-02`), `Mail_Real_Schema_Lessons`, `Mail_Real_Backend_Architecture` (§§4–5, §11–13), `MailReal-Desktop-Complete.html` (screens `11.11`, `8.9`, `10.1`, `13.3`).

## 2. Current State
- **Stage 1 (Plan Revision v2):** Complete. Incorporated all six confirmed decisions (`Q1`–`Q6`) and completed a full forensic architecture/security/concurrency/migration audit against actual source files.
- **Last completed step:** Updated `AGENT/features/platform-abuse-reports/IMPLEMENTATION_PLAN.md` (v2) and this `HANDOFF.md`.
- **Approval boundary:** Strictly **Stage 1 Plan-Only**. Do **NOT** begin Stage 2 implementation, schema/migration edits, test changes, or branch/worktree creation until the user resolves `OQ-1`–`OQ-12` and gives explicit Stage 2 approval.

## 3. Completed Work
- Verified actual source code for every confirmed decision and all 14 mandatory checklist items:
  - `src/modules/send/events/event.service.ts` (Q1 complaint TX & `UNIQUE(message_id, dedupe_key)`).
  - `prisma/schema/{mail,send,billing,identity,personal,platform}.prisma` (verified **no received-messages table exists** for Personal/Workspace mail; verified `payments` lacks `created_at`; verified all 6 `SignupAttemptResult` values).
  - `src/modules/identity/auth/{signup-guard.service,auth.service,viewer-auth.service}.ts` & `personal/personal.repository.ts` (verified all 4 `signup_attempts` write sites and that `blocked_cap` is a global marketing cap).
  - `src/core/utils/company.ts` & `src/config/env.ts` (verified hashing conventions and `ENCRYPTION_KEY` availability for keyed HMAC-SHA256 IP hashing).
  - `src/modules/billing/kashier-webhooks/kashier-webhook.jobs.ts` & `dunning/dunning.service.ts` (verified `upsertPayment` replay semantics and `payments.created_at` backfill hazard).
  - `src/integrations/mail-server/mail-server.interface.ts`, `src/modules/mail/{mail.jobs,mail.events,mail.queue,mailboxes/mailbox.personal}.ts` (verified `MailServer.setAccountState` stateless desired-state model and designed safe composable pause/resume using DI + `enqueueCoalescedSyncJob`).
  - `src/core/events/outbox-relay.ts` (verified no retry cap/DLQ: permanent errors in `subscribeCritical` must not throw).
  - `src/modules/platform/alerts/team-alert.service.ts` & `platform.events.ts` (verified `account_blocked` team alert path).
- Updated `AGENT/features/platform-abuse-reports/IMPLEMENTATION_PLAN.md` to v2 with confirmed `Q1`–`Q6` and 12 newly surfaced open decisions (`OQ-1`–`OQ-12`).

## 4. Remaining Work
- Obtain user confirmation on remaining open questions `OQ-1`–`OQ-12` (most critically `OQ-5` secure message verification for `POST /api/v1/abuse-reports`, `OQ-2`/`OQ-3` IP-only schema & actions, `OQ-4` qualifying signup results, `OQ-7` `payments.created_at` backfill, `OQ-8` Personal suspension incoming/access policy, `OQ-10` anti-weaponization, and `OQ-12` async enforcement visibility).
- Receive explicit Stage 2 approval.
- After explicit Stage 2 approval: create isolated Git worktree on `feat/platform-abuse-fraud-queue` from fetched `origin/main` (`73fee03`), implement, run permitted offline checks/tests, update docs/Postman, and stop before Pre-PR Gate / Stage 3.

## 5. Decisions and Questions
- **Confirmed user decisions (locked — do not re-ask):**
  - `Q1 = Option A`: Wire `fbl_complaint` intake atomically into `DeliveryResultService.applyInTransaction` via `platform/index.ts`.
  - `Q2 = Option B`: Nullable `abuse_reports.tenant_id` + privacy-preserving IP representation (`subject_ip_hash` via keyed HMAC-SHA256); never attribute IP-level signup fraud to latest created tenant.
  - `Q3 = Option A` (with strict security rule): Include `POST /api/v1/abuse-reports` (`spam` | `phishing`) with `tenant_id = reported sender's tenant`, verified via trusted message ID or opaque report token (never unverified `senderEmail` or client `tenantId`).
  - `Q4 = Option A`: `abuse.read` (`super_admin`, `deliverability`, `support`); `abuse.manage` (`super_admin`, `deliverability`); `finance`/`sales` denied.
  - `Q5 = Confirmed thresholds + Payment Option B`: Personal spam `3` open reports; Blocked signups `5` / `60m`; Failed payments `5` / `30m` backed by `payments.created_at` (no Redis authoritative history).
  - `Q6(1) = Option A`: Reuse existing `account_blocked` team alert path; keep moderation audit distinct from status-change audit.
  - `Q6(2) = Option B`: Set `personal_accounts.spam_suspended_at` AND safely pause `MailServer` via composable `mail.apply-account-state` (never blindly resuming an independently paused/restricted account).
- **Rejected proposals:**
  - Attributing IP-only `fraud_signup` reports to the most recently created tenant on that IP (rejected by Q2=B).
  - `senderEmail`-only recipient report lookup (rejected by Q3).
  - Redis sliding-window ZSET as authoritative payment-abuse history (rejected by Q5=B).
  - Skipping MailServer pause on Personal spam suspension (rejected by Q6(2)=B).
- **Pending open questions (`IMPLEMENTATION_PLAN.md` §3.2):** `OQ-1` through `OQ-12`.

## 6. Approvals and Restrictions
- **Explicitly approved operations:** Stage 1 plan revision (`IMPLEMENTATION_PLAN.md` and `HANDOFF.md`) only; read-only source/git inspection; `git fetch origin main` was run earlier.
- **Unauthorized operations (strictly forbidden until explicit separate approval):**
  - Any Stage 2 code, Prisma schema, migration, seed, test, or Postman changes.
  - Creating/switching Git branches or worktrees (earlier worktree command was cancelled by user; zero worktrees created).
  - Any `prisma migrate`, `prisma generate`, `db:seed`, or database operations.
  - Any `git commit`, `git push`, `stash`, `reset`, or `clean`.

## 7. Git State
- **Current branch:** `feat/personal-meeting-rules`
- **HEAD commit:** `15d92d7d50618a242f5a43833947c17749324cc1`
- **Fetched `origin/main`:** `73fee0338b090b0f487354f5d94f919d38e9bdc0`
- **Target branch for Stage 2 (not yet created):** `feat/platform-abuse-fraud-queue`
- **Working-tree status:** Pre-existing unrelated change `M docs/postman/Mail-Real all team.postman.json` preserved untouched. No new tracked/untracked files outside gitignored `AGENT/features/platform-abuse-reports/`.
- **Commit/push status:** Nothing committed or pushed.

## 8. Verification Results
- **Commands executed:** Read-only `git status`, `git branch -a`, `git worktree list`, `git rev-parse`, `git fetch origin main` (earlier turn), and read-only source/schema file inspections.
- **Not executed (Stage 1 restriction):** No build, lint, typecheck, Jest, Prisma, or DB commands.

## 9. Blockers and Risks
- **Missing architectural dependency (`OQ-5`):** No received-messages table or `MailServer` message-lookup API exists for Personal/Workspace mail; `POST /api/v1/abuse-reports` cannot verify Personal/Workspace messages purely from existing DB tables without choosing signed opaque `reportToken` (`Option 5A`), Send-only scoping (`Option 5B`), or a new `MailServer` contract (`Option 5C`).
- **Outbox relay global head-of-line risk (`OQ-12`):** `src/core/events/outbox-relay.ts` has no DLQ/max-retry; critical handlers must handle permanent refusals without throwing.
- **Spam threshold weaponization (`OQ-10`):** Without `reporter_user_id` / `source_ref` tracking, 1 reporter could trigger all 3 open reports to pause a Personal user's sending.
- **`payments.created_at` backfill hazard (`OQ-7`):** A naive `NOT NULL DEFAULT CURRENT_TIMESTAMP(3)` would stamp historical failed payments with migration time and cause immediate false `payment_abuse` reports.

## 10. Next Permitted Action
- Wait for the user to review `IMPLEMENTATION_PLAN.md` v2, decide `OQ-1`–`OQ-12`, and issue explicit approval to proceed to Stage 2 (or request further plan revisions).
- Explicit user approval is **REQUIRED** before leaving Stage 1.

## 11. Evidence and References
- Plan v2: `AGENT/features/platform-abuse-reports/IMPLEMENTATION_PLAN.md`
- Verified files: `src/modules/send/events/event.service.ts`, `src/modules/identity/auth/{signup-guard.service,auth.service,viewer-auth.service}.ts`, `src/modules/identity/personal/personal.repository.ts`, `src/core/utils/company.ts`, `src/modules/billing/kashier-webhooks/kashier-webhook.jobs.ts`, `src/modules/billing/dunning/dunning.service.ts`, `src/integrations/mail-server/mail-server.interface.ts`, `src/modules/mail/{mail.jobs,mail.events,mail.queue,mailboxes/mailbox.personal}.ts`, `src/core/events/outbox-relay.ts`, `src/modules/platform/alerts/team-alert.service.ts`, `prisma/schema/{mail,send,billing,identity,personal,platform}.prisma`.

## 12. Handoff Notes
- `Q1`–`Q6` are already user-confirmed — do NOT re-ask them.
- Only `OQ-1`–`OQ-12` remain open. Do not convert recommendations into business rules without confirmation.
- Preserve `docs/postman/Mail-Real all team.postman.json` on `feat/personal-meeting-rules` untouched; when Stage 2 is eventually approved, use an isolated Git worktree on `feat/platform-abuse-fraud-queue` based on `origin/main`.

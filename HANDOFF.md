# Task Handoff — Abuse & Fraud Reports (`abuse_reports`)

**Last Updated:** 2026-12-17 14:40 +02:00  
**Current Status:** Awaiting Approval  
**Current Workflow:** Stage 1 (Rev 2 — Plan Updated with Confirmed Decisions)  
**Last Updated By:** Current task agent

## 1. Task Objective
- Implement the Abuse & Fraud reports queue (`abuse_reports` in `src/modules/platform/`), all 5 report intakes (`fbl_complaint`, `recipient_report` HTTP endpoint, `auto_detection` for `fraud_signup` with nullable `tenant_id` and `payment_abuse` with `payments.created_at`, and `staff`), post-commit event handlers in `identity` (`§25` account blocking + `FR-ADM-04` team alert), `personal` (`FR-PER-20` `spam_suspended_at`), and `mail` (composed MailServer outbound-sending suspension + webmail pre-send guard), admin queue/decision endpoints, and full Jest test coverage.
- Authoritative plan: `AGENT/features/abuse-reports/IMPLEMENTATION_PLAN.md`.

## 2. Current State
- **Stage:** Stage 1 (Discovery & Planning — Revision 2) — **Updated with user-confirmed decisions; awaiting final confirmation of remaining open items (`OQ-7b`, `OQ-8b`, `OQ-3b`, `OQ-2b`, `OQ-2c`) and explicit Stage 1 approval + Stage 2 branch name.**
- **Last completed step:** Re-inspected actual repository code (`send/events`, `mail/messages`, `mail/mail.jobs.ts`, `mail/mail.events.ts`, `integrations/mail-server/mail-server.interface.ts`, `fake.mail-server.ts`, `billing/payments`, `billing/kashier-webhooks`, `identity/auth/signup-guard`, `core/auth/permissions.ts`) and updated `IMPLEMENTATION_PLAN.md` and `HANDOFF.md` with all confirmed decisions and resolved architecture designs.
- **Approval boundary:** Hard stop in Stage 1. Zero code, Prisma schemas, migrations, seeds, Postman files, Git branches, commits, pushes, or database operations were touched.

## 3. Completed Work
- Verified repository details supporting every confirmed decision:
  - Confirmed `DeliveryResultService.applyInTransaction` transaction & `UNIQUE(message_id, dedupe_key)` rollback gate for atomic, duplicate-proof FBL complaint intake (OQ-1A).
  - Inspected `src/modules/mail/messages/` (present on local branch `feat/mail-webmail-messages`, NOT yet merged into `origin/main`) and `MailServer.getMessage` — identified exact sender-provenance security gap (`MailMessage` has only header `from: string`, no MTA-authenticated provenance) and designed anti-leakage `POST /api/v1/mail/messages/:id/report` returning `202 { accepted: true }` with DB-enforced `(mailboxId, messageId)` deduplication (OQ-2B).
  - Audited all `payments` write/read paths (`kashier-webhook.jobs.ts`, `billing.jobs.ts`, `overage.service.ts`, `final-purge.repository.ts`, `invoice.repository.ts`) for adding `payments.created_at` (OQ-4A).
  - Inspected `handleApplyAccountStateJob`, `mapTenantStatusToMailAccountState`, `FakeMailServer.setAccountState`, and `MessageService.sendMessage` — designed safe composed state resolution (`resolveEffectiveMailAccountState`), coalesced enqueueing, critical `personal.spam_suspension_changed` listener, hourly drift reconciliation, and webmail pre-send guard so Personal spam suspension never overrides independent restrictions (OQ-5B).
- Updated `AGENT/features/abuse-reports/IMPLEMENTATION_PLAN.md` (Rev 2) and `AGENT/features/abuse-reports/HANDOFF.md`.

## 4. Remaining Work
- Obtain user confirmation on remaining open items (`OQ-7b`, `OQ-8b`, `OQ-3b`, `OQ-2b`, `OQ-2c`) and `feat/mail-webmail-messages` merge prerequisite.
- Obtain explicit Stage 1 approval and the exact Stage 2 feature branch name.
- Execute Stage 2 implementation, Jest suites, permitted offline checks, documentation, and Postman collection update.
- Separately request Pre-PR Verification Gate (`prisma migrate deploy`, `prisma generate`, seed, real DB tests) and Stage 3 (`git commit`/`git push`).

## 5. Decisions and Questions

### Confirmed by the User
- **OQ-1 = Option A:** Wire `recordAbuseReportInTx(tx, { tenantId, source: "fbl_complaint", kind: "spam", ... })` inside `DeliveryResultService.applyInTransaction`.
- **OQ-2 = Option B:** Expose authenticated recipient HTTP endpoint (`POST /api/v1/mail/messages/:id/report`) backed by Platform intake API, with server-side mailbox/sender resolution, rate limiting, deduplication, and zero cross-tenant leakage.
- **OQ-3 = Option B:** Nullable `abuse_reports.tenant_id` (`CHAR(36) NULL`) for `fraud_signup` reports with no tenant; never attribute to a tenant sharing an IP; refuse `block` when `tenant_id IS NULL` (`409 ABUSE_REPORT_NO_TENANT`); document deviation from `Mail_Real_Schema_Lessons`.
- **OQ-4 = Option A:** Add `payments.created_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)` + index `(tenant_id, status, created_at)` in Stage 2 migration.
- **OQ-5 = Option B:** Enforce `personal_accounts.spam_suspended_at` outbound-sending suspension via composed MailServer sync (`resolveEffectiveMailAccountState`) + webmail `sendMessage` pre-send guard (`403 PERSONAL_SPAM_SUSPENDED`), preserving incoming mail and never changing `tenants.status` or overriding other restrictions.
- **OQ-6 = Option B:** `abuse.read` (`super_admin`, `deliverability`, `support`), `abuse.report` (`super_admin`, `deliverability`, `support`), `abuse.manage` (`super_admin`, `deliverability`); `finance` & `sales` denied (`403`).
- **OQ-7 = Schema Option B + Act Option A:** Extend `abuse_reports` beyond 7 baseline columns (deviation from `Mail_Real_Schema_Lessons`) + separate `/dismiss` and `/act` (`action: "block"`) endpoints.
- **OQ-8 (Thresholds ONLY):** Approved defaults — `abuse.personal_spam_threshold = 3`, `abuse.fraud_signup_threshold = 5`, `abuse.fraud_signup_window_minutes = 60`, `abuse.payment_decline_threshold = 5`, `abuse.payment_decline_window_minutes = 60`.

### Pending Confirmation (NOT Yet Approved)
- **OQ-7b (Extended Columns Final Sign-Off):** Confirm exact 5 added columns on `abuse_reports` (`handled_at`, `note`, `ip_hash`, `dedupe_key`, `details`) + CHECK constraints (`abuse_reports_handled_status_chk`, `abuse_reports_tenant_required_chk`) and architecture sign-off for deviating from `Mail_Real_Schema_Lessons`.
- **OQ-8b (Auto-Detection Deduplication Policy):** Explicitly unconfirmed. Proposed Option 1 (strict DB-enforced dedupe via `VIRTUAL` generated column `open_auto_key` + `UNIQUE`) vs Option 2 (best-effort pre-check, race-prone) vs Option 3 (no dedupe).
- **OQ-3b (`failed_otp` Classification):** Confirm whether `failed_otp` is excluded from `fraud_signup` counting (Recommended: exclude; count only `blocked_ip_limit`, `blocked_captcha`, `blocked_cap`, `blocked_duplicate`).
- **OQ-2b (Recipient Report Sender Provenance):** `MailMessage` currently exposes only spoofable `from: string`. Confirm Option A (Recommended: add optional MTA-stamped `senderProvenance` on `MailMessage` + `FakeMailServer`) vs Option B (header `from` lookup with `[REAL-MS]` production blocker).
- **OQ-2c (Recipient Report Defaults & Prerequisite):** Confirm proposed rate limit (`10` / `15` min per user), same-tenant self-report silent `202` ignore, and whether `feat/mail-webmail-messages` will merge into `origin/main` before Stage 2.

## 6. Approvals and Restrictions
- **Approved:** Stage 1 discovery and Stage 1 planning-document update only.
- **Unauthorized:** Any code/schema/migration/seed/Postman modification, branch creation/switching, DB commands, `prisma generate`, `git commit`, `git push`, or Stage 4 HTTP testing.

## 7. Git State
- **Current branch:** `feat/mail-webmail-messages` (`origin/feat/mail-webmail-messages`)
- **HEAD commit:** `111495a` (`Merge branch 'main' into feat/mail-webmail-messages`, including `7b6bb5b`)
- **Tracked working-tree status:** Clean (`git status --short --branch` shows `## feat/mail-webmail-messages...origin/feat/mail-webmail-messages`).
- **Stage 1 files updated (gitignored under `AGENT/`):** `AGENT/features/abuse-reports/IMPLEMENTATION_PLAN.md`, `AGENT/features/abuse-reports/HANDOFF.md`
- **Stashes:** 11 pre-existing stashes preserved untouched.
- **Commit/push status:** Nothing committed or pushed.

## 8. Verification Results
- Stage 1 read-only repository inspection and document updates only; no build, test, or DB commands executed.

## 9. Blockers and Risks
- **Prerequisite branch dependency:** `src/modules/mail/messages/` (`MailServer.getMessage` + `findOwnMailboxForWebmail`) exists on local branch `feat/mail-webmail-messages` and is NOT yet on `origin/main`.
- **Sender-spoofing risk (`OQ-2b`):** `MailMessage` has only `from: string` (no MTA DKIM/SPF/internal provenance yet).
- **Schema Lessons deviations (`OQ-3B`, `OQ-7B`):** Nullable `abuse_reports.tenant_id` and extended columns deviate from `Mail_Real_Schema_Lessons` and require `prisma/README.md` documentation + architecture sign-off.
- **Concurrent auto-detection dedupe (`OQ-8b`):** Strict dedupe requires a MySQL `VIRTUAL` generated column + `UNIQUE` index; application pre-checks alone are race-prone.
- **Historical `payments.created_at` (`OQ-4A`):** Existing failed payments receive migration-time `CURRENT_TIMESTAMP(3)` and cannot reconstruct past decline timestamps.

## 10. Next Permitted Action
- Wait for user review of the updated plan, decisions on `OQ-7b`, `OQ-8b`, `OQ-3b`, `OQ-2b`, and `OQ-2c`, explicit Stage 1 approval, and the exact Stage 2 feature branch name.

## 11. Evidence and References
- `AGENT/features/abuse-reports/IMPLEMENTATION_PLAN.md` (Rev 2)
- Verified source files: `src/modules/send/events/{event.service.ts,event.repository.ts}`, `src/modules/mail/{mail.jobs.ts,mail.events.ts,mail.addresses.ts,mail.router.ts,index.ts,messages/message.routes.ts,messages/message.service.ts,messages/message.repository.ts}`, `src/integrations/mail-server/{mail-server.interface.ts,fake.mail-server.ts}`, `src/modules/billing/{kashier-webhooks/kashier-webhook.jobs.ts,payments/payment.repository.ts,billing.jobs.ts,overage/overage.service.ts}`, `prisma/schema/{platform,personal,identity,billing,mail}.prisma`, `src/core/auth/permissions.ts`.

## 12. Handoff Notes
- Do NOT touch unrelated working-tree changes or stashes.
- In Stage 2, verify whether `feat/mail-webmail-messages` is merged into fetched `origin/main` before implementing `POST /api/v1/mail/messages/:id/report`.
- Remember `src/modules/platform/abuse/abuse.routes.ts` must be mounted directly in `src/apps/api.ts` (never exported from `src/modules/platform/index.ts`), and `mail` must receive `isPersonalSpamSuspended` via `src/apps/wire-personal-deps.ts` DI so `npm run check:circular` stays at `0` cycles.

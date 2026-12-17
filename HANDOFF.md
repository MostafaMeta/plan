# Task Handoff — Abuse & Fraud Reports (`abuse_reports`)

**Last Updated:** 2026-12-17 15:18 +02:00  
**Current Status:** Awaiting Approval (Pre-Stage-2 Gates)  
**Current Workflow:** Stage 1 (Rev 3 — Final Conflict-Audited Plan)  
**Last Updated By:** Current task agent

## 1. Task Objective
- Implement the Abuse & Fraud reports queue (`abuse_reports` in `src/modules/platform/`), all 5 report intakes (`fbl_complaint`, `recipient_report` HTTP endpoint with MTA sender provenance, `auto_detection` for `fraud_signup` with nullable `tenant_id` + `ip_hash` and `payment_abuse` with `payments.created_at`, and `staff`), post-commit event handlers in `identity` (`§25` account blocking + `FR-ADM-04` team alert), `personal` (`FR-PER-20` `spam_suspended_at`), and `mail` (composed MailServer outbound-sending suspension + webmail pre-send guard), 5-year final-purge cleanup, admin queue/decision endpoints, and full Jest test coverage.
- Authoritative plan: `AGENT/features/abuse-reports/IMPLEMENTATION_PLAN.md` (Rev 3).

## 2. Current State
- **Stage:** Stage 1 (Rev 3 — Finalized & Conflict-Audited) — **All product decisions (`OQ-1`..`OQ-8`, `OQ-2b`, `OQ-2c`, `OQ-3b`, `OQ-8b`) are locked; `OQ-7b` approved in principle pending final architectural column sign-off. Awaiting pre-Stage-2 gates (`OQ-7b` final sign-off, `feat/mail-webmail-messages` merge to `origin/main`), explicit Stage 1 approval, and exact Stage 2 branch name.**
- **Last completed step:** Completed full 7-area Section B conflict & codebase audit (`final-purge.repository.ts`, all `signup_attempts` writers, `payments.created_at` 3-step backfill, MySQL 8 `VIRTUAL` generated column/CHECK/FK compatibility, `rateLimitByUser` `RATE_LIMIT_EXCEEDED`, `MessageService.sendMessage` guard order, `FakeMailServer` provenance compatibility, `audit_log` `tenantId: null`, and Stage 2 pre-`prisma generate` `Prisma.sql` strategy) and saved Rev 3 of `IMPLEMENTATION_PLAN.md` and `HANDOFF.md`.
- **Approval boundary:** Hard stop in Stage 1. Zero application code, Prisma schemas, migrations, seeds, Postman files, Git branches, commits, pushes, or DB/Redis commands were modified or executed.

## 3. Completed Work
- Verified and resolved all 7 Section B audit areas against actual repository source files:
  1. **MySQL 8 Generated Column / CHECK / FK / 5-Year Final Purge:** Confirmed `VIRTUAL` `open_auto_key` is valid with `ON DELETE RESTRICT ON UPDATE RESTRICT`; closed NULL-bypass trap via strengthened `abuse_reports_tenant_required_chk` + `abuse_reports_source_kind_chk`; added `DELETE FROM abuse_reports WHERE tenant_id = ${tenantId}` to `src/modules/platform/final-purge.repository.ts` so 5-year tenant deletion never fails with MySQL Error `1451`.
  2. **All `signup_attempts` Writers:** Discovered 4 `blocked_duplicate` call sites in `src/modules/identity/auth/auth.service.ts` (writing via `authRepository.recordSignupAttempt`) in addition to `SignupGuardRepository.recordAttempt` (`signup-guard.service.ts` & `viewer-auth.service.ts`); unified `fraud_signup` detection across both paths strictly for `blocked_*` (excluding `failed_otp`).
  3. **`payments.created_at` Backfill:** Replaced 1-step `DEFAULT CURRENT_TIMESTAMP(3)` with a safe 3-step additive backfill (`COALESCE(p.paid_at, i.created_at)`) so pre-migration historical failed payments never falsely trigger `payment_abuse` post-deploy.
  4. **Mail/Webmail & Rate Limiting:** Aligned error code to `429 RATE_LIMIT_EXCEEDED` (`rateLimitByUser`), locked `MessageService.sendMessage` guard order (pre-quota `403 PERSONAL_SPAM_SUSPENDED`), confirmed `personal -> business` converted tenant exemption, and verified non-breaking optional `senderProvenance` on `FakeMailServer`.
  5. **`audit_log` Null Tenant:** Verified `AuditRecordInput.tenantId: null` is natively supported in `audit.repository.ts` and `identity.prisma`.
  6. **Stage 2 Pre-`prisma generate` Compilation:** Locked parameterized `Prisma.sql` + standalone union types so `typecheck` and `build` pass cleanly in Stage 2 prior to `prisma generate`.
  7. **Consistency Sweep:** Reconciled all stale Rev 1/2 references across `IMPLEMENTATION_PLAN.md` and `HANDOFF.md`.

## 4. Remaining Work
- Obtain final architectural sign-off on §7.1 exact `abuse_reports` columns/constraints (`OQ-7b`).
- Confirm `feat/mail-webmail-messages` has merged into `origin/main` (`OQ-2c`).
- Obtain explicit Stage 1 approval and the exact Stage 2 feature branch name.
- Execute Stage 2 implementation, tests, permitted offline checks, documentation, and Postman update.
- Separately request Pre-PR Verification Gate (`prisma migrate deploy`, `prisma generate`, seed, real MySQL/Redis integration tests) and Stage 3 (`git commit` / `git push`).

## 5. Decisions and Questions

### Confirmed by the User (Locked in Rev 3)
- **OQ-1 = Option A:** `recordAbuseReportInTx(tx, ...)` inside `DeliveryResultService.applyInTransaction` after `UNIQUE(message_id, dedupe_key)` gate.
- **OQ-2 = Option B:** `POST /api/v1/mail/messages/:id/report` calling `platform/index.ts#recordAbuseReport`, uniform `202 Accepted { accepted: true }`, DB-deduplicated per `(mailboxId, messageId)`.
- **OQ-2b = Option A:** Optional MTA-stamped `senderProvenance` on `MailMessage` + `FakeMailServer`; unauthenticated/external mail never attributed.
- **OQ-2c = Confirmed:** Rate limit `10` / `15` min per user (`rateLimitByUser` → `429 RATE_LIMIT_EXCEEDED`); same-tenant self-reports silently return `202 { accepted: true }`; wait for `feat/mail-webmail-messages` merge into `origin/main` before Stage 2.
- **OQ-3 = Option B:** Nullable `abuse_reports.tenant_id` (`CHAR(36) NULL`) for `fraud_signup`; never infer tenant from IP; `act(block)` refused with `409 ABUSE_REPORT_NO_TENANT`.
- **OQ-3b = Option A:** Exclude `failed_otp`; count only `blocked_ip_limit`, `blocked_captcha`, `blocked_cap`, `blocked_duplicate`.
- **OQ-4 = Option A:** Add `payments.created_at` (3-step `COALESCE(p.paid_at, i.created_at)` backfill) + index `(tenant_id, status, created_at)`.
- **OQ-5 = Option B:** Composed MailServer outbound-sending suspension (`resolveEffectiveMailAccountState`) + webmail pre-send guard (`403 PERSONAL_SPAM_SUSPENDED`) + coalesced `mail.apply-account-state` + hourly drift reconciler; clears ONLY when `0` open spam reports remain; never overrides independent `tenants.status` restrictions.
- **OQ-6 = Option B:** `abuse.read` (`super_admin`, `deliverability`, `support`), `abuse.report` (`super_admin`, `deliverability`, `support`), `abuse.manage` (`super_admin`, `deliverability`); `finance` & `sales` denied (`403`).
- **OQ-7 = Schema Option B (in principle) + Act Option A:** Extended `abuse_reports` schema (§7.1) + separate `/dismiss` and `/act` (`action: "block"`) routes.
- **OQ-8 (Thresholds) = Confirmed:** `personal_spam = 3`, `fraud_signup = 5 / 60m`, `payment_decline = 5 / 60m`.
- **OQ-8b = Option 1:** Strict DB-enforced auto-detection dedupe via `VIRTUAL` generated column `open_auto_key` + `UNIQUE INDEX abuse_reports_open_auto_uq`.

### Pre-Stage-2 Sign-Off Gates (Zero Remaining Product Conflicts)
- **OQ-7b Final Architectural Sign-Off:** Confirm exact 12 stored + 1 `VIRTUAL` generated column definitions and 3 CHECK constraints in `IMPLEMENTATION_PLAN.md §7.1` (noting `Mail_Real_Schema_Lessons` deviations for `prisma/README.md`).
- **Branch Prerequisite (`OQ-2c`):** `feat/mail-webmail-messages` merged into `origin/main` before cutting the Stage 2 branch.

## 6. Approvals and Restrictions
- **Approved:** Stage 1 discovery, Rev 3 plan finalization, and conflict audit only.
- **Unauthorized:** Any code, Prisma schema, migration, seed, Postman file, Git branch/commit/push, `prisma generate`, or database/Redis operation.

## 7. Git State
- **Current branch:** `feat/mail-webmail-messages` (`origin/feat/mail-webmail-messages`)
- **HEAD commit:** `111495a` (`Merge branch 'main' into feat/mail-webmail-messages`, including `7b6bb5b`)
- **Tracked working-tree status:** Clean (`git status --short --branch` shows `## feat/mail-webmail-messages...origin/feat/mail-webmail-messages`).
- **Stage 1 files updated (gitignored under `AGENT/`):** `AGENT/features/abuse-reports/IMPLEMENTATION_PLAN.md`, `AGENT/features/abuse-reports/HANDOFF.md`.
- **Stashes:** 11 pre-existing stashes preserved untouched.
- **Commit/push status:** Nothing committed or pushed.

## 8. Verification Results
- Stage 1 read-only codebase inspection, conflict audit, and planning-document updates only; no build, test, or DB commands executed.

## 9. Blockers and Risks
- **Pre-Stage-2 merge prerequisite (`OQ-2c`):** `feat/mail-webmail-messages` must merge into `origin/main` before Stage 2 starts.
- **Pre-Stage-2 architectural column sign-off (`OQ-7b`):** Final confirmation of the exact `abuse_reports` table specification (§7.1) and `Mail_Real_Schema_Lessons` deviations.
- **No remaining architectural, concurrency, or BRD contradictions.**

## 10. Next Permitted Action
- Wait for user confirmation of `OQ-7b` final column definitions, confirmation that `feat/mail-webmail-messages` has merged into `origin/main`, explicit Stage 1 approval, and the exact Stage 2 feature branch name.

## 11. Evidence and References
- `AGENT/features/abuse-reports/IMPLEMENTATION_PLAN.md` (Rev 3)
- Verified repository files: `src/modules/platform/final-purge.repository.ts`, `src/modules/identity/tenants/tenant-final-purge.repository.ts`, `src/modules/identity/auth/{signup-guard.service.ts,signup-guard.repository.ts,auth.service.ts,auth.repository.ts,viewer-auth.service.ts}`, `src/modules/identity/otp/otp.repository.ts`, `src/modules/identity/personal/personal.repository.ts`, `src/modules/identity/audit/{audit.service.ts,audit.repository.ts}`, `src/modules/send/events/{event.service.ts,event.repository.ts}`, `src/modules/mail/{mail.jobs.ts,mail.events.ts,mail.addresses.ts,messages/message.routes.ts,messages/message.service.ts,messages/message.repository.ts}`, `src/integrations/mail-server/{mail-server.interface.ts,fake.mail-server.ts}`, `src/modules/billing/{kashier-webhooks/kashier-webhook.jobs.ts,payments/payment.repository.ts,billing.jobs.ts,overage/overage.service.ts}`, `src/core/http/rate-limit.ts`, `src/core/auth/permissions.ts`, `prisma/schema/{platform,personal,identity,billing,mail}.prisma`, `prisma/migrations/*`.

## 12. Handoff Notes
- Remember `src/modules/platform/abuse/abuse.repository.ts` and the `payments.created_at` rolling-window query MUST use parameterized `Prisma.sql` + standalone union types so `npm run typecheck` and `npm run build` pass in Stage 2 before `prisma generate` runs.
- Remember NEVER to write `open_auto_key` from application code (MySQL `VIRTUAL` generated column).
- Remember to update `src/modules/platform/final-purge.repository.ts` (`DELETE FROM abuse_reports WHERE tenant_id = ${tenantId}`) alongside the `abuse_reports` module.

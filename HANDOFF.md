# Task Handoff — Abuse & Fraud Reports (`abuse_reports`)

**Last Updated:** 2026-12-17 15:42 +02:00  
**Current Status:** Awaiting Approval (Stage 1 Rev 4 Complete)  
**Current Workflow:** Stage 1 (Rev 4 — `OQ-7b` Finally Approved & Technical Clarification Audit Complete)  
**Last Updated By:** Current task agent

## 1. Task Objective
- Implement the Abuse & Fraud reports queue (`abuse_reports` in `src/modules/platform/`), all 5 report intakes (`fbl_complaint`, `recipient_report` HTTP endpoint with strict trusted-MTA provenance, `auto_detection` for `fraud_signup` with nullable `tenant_id` + `ip_hash` and `payment_abuse` with `payments.created_at`, and `staff`), post-commit event handlers in `identity` (`§25` account blocking + `FR-ADM-04` team alert), `personal` (`FR-PER-20` `spam_suspended_at`), and `mail` (composed MailServer outbound-sending suspension + webmail pre-send guard), 5-year final-purge cleanup, admin queue/decision endpoints, and full Jest test coverage.
- Authoritative plan: `AGENT/features/abuse-reports/IMPLEMENTATION_PLAN.md` (Rev 4).

## 2. Current State
- **Stage:** Stage 1 (Rev 4) — **`OQ-7b` has received FINAL ARCHITECTURAL APPROVAL — CONFIRMED BY USER**, and all six technical clarification audits (§2.1.1–§2.1.6) plus the full cross-plan audit (§2.2) are complete.
- **Last completed step:** Verified Git state & stashes, re-read Rev 3 documents, directly inspected `integrations/mail-server`, `core/http/{rate-limit,validate}.ts`, `identity/audit/audit.repository.ts`, `identity/identity.jobs.ts`, `identity/tenants/tenant-final-purge.repository.ts`, `platform/final-purge.repository.ts`, `config/env.ts`, and `BRD §28`, then updated `IMPLEMENTATION_PLAN.md` and `HANDOFF.md` to synchronized **Rev 4**.
- **Approval boundary:** Hard stop in Stage 1. Zero application code, Prisma schemas, migrations, seeds, Postman files, Git branches, commits, pushes, or DB/Redis commands were modified or executed.

## 3. Completed Work
- Recorded **`OQ-7b` — FINAL ARCHITECTURAL APPROVAL — CONFIRMED BY USER** across both documents (exact 12 stored columns + 1 `VIRTUAL` generated column `open_auto_key`, 3 CHECK constraints, `RESTRICT` FKs, 10 total index entries = `1` PK + `9` secondary [`2` unique, `7` non-unique], and documented `Mail_Real_Schema_Lessons` deviation).
- Completed all six focused technical clarifications against actual repository files:
  1. **Sender Provenance (§2.1.1):** Removed Rev 3's unsafe `message.from` fallback; mandated trusted MTA-supplied `senderProvenance.authenticatedMailReal === true` AND valid UUID `senderTenantId` (`dkimAligned` is supplemental only); documented `[REAL-MS]` unimplemented real MTA (`src/integrations/mail-server/index.ts`) as an explicit production release blocker.
  2. **Recipient Rate Limit (§2.1.2):** Verified `rateLimitByUser` (`src/core/http/rate-limit.ts`) counts all requests hitting it (default `skipFailedRequests: false, skipSuccessfulRequests: false`) and returns `429 RATE_LIMIT_EXCEEDED`; locked deterministic middleware order (`requireAuth` → `requireStatus("read-only")` → `requireRole("mail.own")` → `rateLimitByUser(15m, 10)` → `validate` → controller/service) and documented exact quota consumption for all 12 request outcomes.
  3. **Auto-Detection Persistent Open Semantics (§2.1.3):** Documented that an open `auto_detection` report (`open_auto_key` `UNIQUE`) represents an ongoing unresolved detection state for that `tenant_id` (`payment_abuse`) or `ip_hash` (`fraud_signup`) until dismissed/actioned; recorded non-scope UI/API visibility recommendation.
  4. **Retention & Privacy (§2.1.4):** Verified BRD §28 has no `abuse_reports` retention rule, `audit_log` is kept `24` months (`runAuditLogRetention`), and 5-year Tenant Final Purge deletes tenant-associated `abuse_reports` (`purgeTenantPlatformRowsForFinalPurgeInTx`) while leaving tenant-less `fraud_signup` rows untouched; documented `OQ-9` (6 privacy/retention policy questions) as an explicit unresolved policy decision — Stage 2 implements zero automated deletion/redaction of tenant-less reports.
  5. **Current State vs. Audit History (§2.1.5):** Verified `PrismaAuditRepository.record` (`audit.repository.ts`) supports atomic `tx` writes, explicit `tenantId: null`, and `redactSensitiveData`; documented `abuse_reports` (current state; `note` is never an audit substitute) vs `audit_log` (immutable history), enriching decision audit payloads with `handledAt` and prior `note` and avoiding `SENSITIVE_KEYS` collisions.
  6. **Index Count Reconciliation (§2.1.6):** Reconciled Rev 3 §5.1 undercount (`"8 indexes"`) to exact **`10` total index entries (`1` PK + `9` secondary indexes: `2` unique, `7` non-unique)** without changing any approved index definition.

## 4. Remaining Work
- Confirm `feat/mail-webmail-messages` has merged into `origin/main` (`OQ-2c` branch prerequisite).
- Obtain explicit Stage 1 approval and the exact Stage 2 feature branch name.
- *(Out of Stage 2 cleanup scope / follow-up policy):* Resolve `OQ-9` retention/privacy policy for tenant-less `fraud_signup` reports (`tenant_id IS NULL`) and HMAC key rotation before building any automated cleanup job.
- Execute Stage 2 implementation, Jest suites, permitted offline checks, documentation, and Postman collection update.
- Separately request Pre-PR Verification Gate (`prisma migrate deploy`, `prisma generate`, seed, real MySQL/Redis integration tests) and Stage 3 (`git commit` / `git push`).

## 5. Decisions and Questions

### Confirmed by the User (All Product & Schema Decisions Locked in Rev 4)
- **OQ-1 = Option A:** `recordAbuseReportInTx(tx, ...)` inside `DeliveryResultService.applyInTransaction` after `UNIQUE(message_id, dedupe_key)` gate.
- **OQ-2 = Option B:** `POST /api/v1/mail/messages/:id/report` calling `platform/index.ts#recordAbuseReport`, uniform `202 Accepted { accepted: true }`, DB-deduplicated per `(mailboxId, messageId)`.
- **OQ-2b = Option A (Clarified):** Optional MTA-stamped `senderProvenance` on `MailMessage` + `FakeMailServer`; **trusted `authenticatedMailReal === true` AND valid UUID `senderTenantId` mandatory; zero `message.from` fallback**.
- **OQ-2c = Confirmed:** Endpoint-attempt rate limit `10` / `15` min per user (`rateLimitByUser` → `429 RATE_LIMIT_EXCEEDED`); same-tenant self-reports silently return `202 { accepted: true }`; wait for `feat/mail-webmail-messages` merge into `origin/main` before Stage 2.
- **OQ-3 = Option B:** Nullable `abuse_reports.tenant_id` (`CHAR(36) NULL`) for `fraud_signup`; never infer tenant from IP; `act(block)` refused with `409 ABUSE_REPORT_NO_TENANT`.
- **OQ-3b = Option A:** Exclude `failed_otp`; count only `blocked_ip_limit`, `blocked_captcha`, `blocked_cap`, `blocked_duplicate` across all identity signup-attempt writers.
- **OQ-4 = Option A:** Add `payments.created_at` (safe 3-step `COALESCE(p.paid_at, i.created_at)` backfill) + index `(tenant_id, status, created_at)`.
- **OQ-5 = Option B:** Composed MailServer outbound-sending suspension (`resolveEffectiveMailAccountState`) + webmail pre-send guard (`403 PERSONAL_SPAM_SUSPENDED`) + coalesced `mail.apply-account-state` + hourly drift reconciler; clears ONLY when `0` open spam reports remain; never overrides independent `tenants.status` restrictions.
- **OQ-6 = Option B:** `abuse.read` (`super_admin`, `deliverability`, `support`), `abuse.report` (`super_admin`, `deliverability`, `support`), `abuse.manage` (`super_admin`, `deliverability`); `finance` & `sales` denied (`403`).
- **OQ-7 (Act) = Act Option A:** Separate `/dismiss` and `/act` (`action: "block"`) routes.
- **OQ-7b (Schema) = FINAL ARCHITECTURAL APPROVAL — CONFIRMED BY USER:** Exact 12 stored columns (`id`, nullable `tenant_id`, `source`, `kind`, `status`, `handled_by`, `handled_at`, `note`, `ip_hash`, `dedupe_key`, `details`, `created_at`) + 1 `VIRTUAL` generated column (`open_auto_key`), 3 CHECK constraints, `RESTRICT` FKs, 10 total index entries (`1` PK + `9` secondary: `2` unique, `7` non-unique), and documented `Mail_Real_Schema_Lessons` deviation.
- **OQ-8 (Thresholds) = Confirmed:** `personal_spam = 3`, `fraud_signup = 5 / 60m`, `payment_decline = 5 / 60m`.
- **OQ-8b = Option 1:** Strict DB-enforced persistent open-state auto-detection dedupe via `VIRTUAL` generated column `open_auto_key` + `UNIQUE INDEX abuse_reports_open_auto_uq`.

### Unresolved Policy Decisions & External Dependencies (Do Not Block Stage 1 Plan; Must Be Tracked)
- **`OQ-9` (Unresolved Privacy/Retention Policy):** No BRD §28 or platform policy covers retention/redaction of tenant-less `fraud_signup` reports (`tenant_id IS NULL`), `ip_hash` expiry/HMAC key rotation, or `details`/`note` redaction. Stage 2 implements zero automated cleanup/redaction of tenant-less rows.
- **`[REAL-MS]` Real MTA Provenance (Production Release Blocker):** `MAIL_SERVER_PROVIDER="real"` is unimplemented (`src/integrations/mail-server/index.ts`). Real production recipient attribution requires the future real MTA adapter to supply trusted `senderProvenance.senderTenantId`.
- **Branch Prerequisite (`OQ-2c`):** `feat/mail-webmail-messages` must merge into `origin/main` before Stage 2 cuts its branch.

## 6. Approvals and Restrictions
- **Approved:** Stage 1 discovery, Rev 4 plan update, technical clarification audit, and **`OQ-7b` final architectural schema approval**.
- **Unauthorized:** Any source code, Prisma schema, migration, seed, Postman file, Git branch/commit/push, `prisma generate`, or database/Redis operation.

## 7. Git State
- **Current branch:** `feat/mail-webmail-messages` (`origin/feat/mail-webmail-messages`)
- **HEAD commit:** `111495a61f43ae0a76a7f835389fbcd88d50462e`
- **Tracked working-tree status:** Clean (`git status --short --branch` shows `## feat/mail-webmail-messages...origin/feat/mail-webmail-messages`).
- **Stage 1 files updated (gitignored under `AGENT/`):** `AGENT/features/abuse-reports/IMPLEMENTATION_PLAN.md`, `AGENT/features/abuse-reports/HANDOFF.md`.
- **Stashes:** All 11 pre-existing stashes (`stash@{0}`..`stash@{10}`) preserved untouched.
- **Commit/push status:** Nothing committed or pushed.

## 8. Verification Results
- Stage 1 read-only repository inspection, technical clarification audit, and documentation updates only; no build, test, DB, or Redis commands executed.

## 9. Blockers and Risks
- **Pre-Stage-2 merge prerequisite (`OQ-2c`):** `feat/mail-webmail-messages` must merge into `origin/main` before Stage 2 starts.
- **External production release blocker (`[REAL-MS]`):** Real MTA adapter does not exist yet to stamp production `senderProvenance.senderTenantId`.
- **Unresolved policy (`OQ-9`):** Tenant-less `fraud_signup` reports (`tenant_id IS NULL`) have no approved retention/cleanup policy yet (deferred out of Stage 2 cleanup).

## 10. Next Permitted Action
- Wait for confirmation that `feat/mail-webmail-messages` has merged into `origin/main`, explicit Stage 1 approval, and the exact Stage 2 feature branch name. (Do not re-ask for `OQ-7b` approval — it is finally confirmed.)

## 11. Evidence and References
- `AGENT/features/abuse-reports/IMPLEMENTATION_PLAN.md` (Rev 4)
- Directly inspected files: `src/integrations/mail-server/{index.ts,mail-server.interface.ts,fake.mail-server.ts}`, `src/core/http/{rate-limit.ts,validate.ts}`, `src/core/auth/{permissions.ts,staff-auth.ts}`, `src/config/env.ts`, `src/modules/identity/audit/{audit.service.ts,audit.repository.ts}`, `src/modules/identity/identity.jobs.ts`, `src/modules/identity/tenants/tenant-final-purge.repository.ts`, `src/modules/identity/auth/{signup-guard.service.ts,signup-guard.repository.ts,auth.service.ts,auth.repository.ts,viewer-auth.service.ts}`, `src/modules/platform/final-purge.repository.ts`, `src/modules/mail/{mail.jobs.ts,mail.events.ts,messages/message.routes.ts,messages/message.service.ts,messages/message.repository.ts}`, `src/modules/send/events/{event.service.ts,event.repository.ts}`, `src/modules/billing/{kashier-webhooks/kashier-webhook.jobs.ts,billing.jobs.ts,overage/overage.service.ts,final-purge.repository.ts}`, `prisma/schema/{platform,personal,identity,billing,mail}.prisma`, `prisma/migrations/*`, `AGENT/foundation/brd_extracted.txt` (§28).

## 12. Handoff Notes
- `OQ-7b` is **finally approved** — do NOT reopen or alter its columns, types, constraints, FKs, or 10 total index entries (`1` PK + `9` secondary).
- Never fall back to `message.from` for recipient-report tenant attribution; require trusted `senderProvenance.authenticatedMailReal === true` + valid UUID `senderTenantId`.
- Use parameterized `Prisma.sql` + standalone union types in Stage 2 so `typecheck` and `build` pass before `prisma generate`.
- Do not implement automated deletion/redaction of tenant-less `abuse_reports` until `OQ-9` is explicitly approved.

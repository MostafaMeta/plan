# Task Handoff — Abuse & Fraud Reports (`abuse_reports`)

**Last Updated:** 2026-12-17 16:15 +02:00  
**Current Status:** Awaiting Approval (Stage 1 Rev 5 Complete — All Policy & Schema Decisions Confirmed)  
**Current Workflow:** Stage 1 (Rev 5 — `OQ-9` Final Policy Recorded & `OQ-7b` Index Reconciliation Complete)  
**Last Updated By:** Current task agent

## 1. Task Objective
- Implement the Abuse & Fraud reports queue (`abuse_reports` in `src/modules/platform/`), all 5 report intakes (`fbl_complaint`, `recipient_report` HTTP endpoint with strict trusted-MTA provenance, `auto_detection` for `fraud_signup` with nullable `tenant_id` + `ip_hash` and `payment_abuse` with `payments.created_at`, and `staff`), post-commit event handlers in `identity` (`§25` account blocking + `FR-ADM-04` team alert), `personal` (`FR-PER-20` `spam_suspended_at`), and `mail` (composed MailServer outbound-sending suspension + webmail pre-send guard), 90-day retention cleanup strictly for tenant-less `fraud_signup` reports (`OQ-9`), 5-year final-purge cleanup for tenant-associated reports, admin queue/decision endpoints, and full Jest test coverage.
- Authoritative plan: `AGENT/features/abuse-reports/IMPLEMENTATION_PLAN.md` (Rev 5).

## 2. Current State
- **Stage:** Stage 1 (Rev 5) — **ALL product, architectural schema (`OQ-7b` — FINAL ARCHITECTURAL APPROVAL — CONFIRMED BY USER), and privacy/retention policy (`OQ-9` — FINAL POLICY DECISION — CONFIRMED BY USER) decisions are confirmed.** Zero unresolved user policy or schema questions remain.
- **Last completed step:** Re-verified Git state & stashes, directly inspected `identity.jobs.ts` (`runAuditLogRetention`), `audit.repository.ts` (`deleteOlderThan`), `schedules.ts`, `worker.ts`, `platform/final-purge.repository.ts`, `identity/tenants/tenant-final-purge.repository.ts`, `prisma/schema/platform.prisma`, and `BRD §28`, recorded all 6 final `OQ-9` decisions and future Stage 2 cleanup requirements, and reconciled every `OQ-7b` index definition and 10/9/2/7 count across both `IMPLEMENTATION_PLAN.md` and `HANDOFF.md` (Rev 5).
- **Approval boundary:** Hard stop in Stage 1. Zero application code, Prisma schemas, migrations, seeds, Postman files, Git branches, commits, pushes, or DB/Redis commands were modified or executed.

## 3. Completed Work
- Recorded **`OQ-9` — FINAL POLICY DECISION — CONFIRMED BY USER** across both documents (`OQ-9.1`–`OQ-9.6`):
  - `OQ-9.1`: Tenant-less `fraud_signup` reports (`source = 'auto_detection'`, `kind = 'fraud_signup'`, `tenant_id IS NULL`) retained for **90 days** from `created_at`.
  - `OQ-9.2`: `ip_hash` retained for the same lifetime as its report and deleted with the report at 90 days (no earlier expiry/anonymization).
  - `OQ-9.3`: `details` retained for the same lifetime as its report and deleted with the report at 90 days (no earlier redaction/deletion).
  - `OQ-9.4`: Open (`open`) and handled (`actioned`/`dismissed`) tenant-less `fraud_signup` reports share the **exact same 90-day retention period** from `created_at`.
  - `OQ-9.5`: Existing independent `audit_log` **24-month** retention (`runAuditLogRetention`) is preserved untouched; deleting a tenant-less report after 90 days does not delete or shorten `audit_log`.
  - `OQ-9.6`: Current operational assumption: **no HMAC key rotation is planned** (no key-version columns, multi-key lookup, rehashing, or rotation mechanism added; any future rotation requires a separate decision & migration plan).
  - **Exclusions preserved:** Tenant-associated `abuse_reports` (`tenant_id IS NOT NULL`) remain on the 5-year Tenant Final Purge (`purgeTenantPlatformRowsForFinalPurgeInTx`) — NOT shortened to 90 days; zero schema changes needed for retention.
- Preserved **`OQ-7b` — FINAL ARCHITECTURAL APPROVAL — CONFIRMED BY USER** and reconciled every index definition & count verbatim across both documents (**10 total index entries = 1 Primary Key + 9 secondary indexes [2 unique + 7 non-unique]**):
  - **1 Primary Key:** `PRIMARY KEY (id)`
  - **2 Unique Secondary Indexes:** `abuse_reports_dedupe_key_uq (dedupe_key)`, `abuse_reports_open_auto_uq (open_auto_key)`
  - **7 Non-Unique Secondary Indexes:**
    1. `abuse_reports_tenant_kind_status_created_idx (tenant_id, kind, status, created_at)`
    2. `abuse_reports_tenant_source_kind_status_idx (tenant_id, source, kind, status)`
    3. `abuse_reports_status_created_id_idx (status, created_at, id)`
    4. `abuse_reports_source_kind_status_created_idx (source, kind, status, created_at, id)`
    5. `abuse_reports_ip_hash_kind_status_idx (ip_hash, kind, status)`
    6. `abuse_reports_created_id_idx (created_at, id)`
    7. `abuse_reports_handled_by_idx (handled_by)`
- Completed all six prior technical clarification audits (Sender Provenance §2.1.1, Recipient Rate Limit §2.1.2, Persistent Open Auto-Detection Semantics §2.1.3, Retention & Privacy §2.1.4, Current State vs. Audit History §2.1.5, Index Count Reconciliation §2.1.6).

## 4. Remaining Work
- Confirm `feat/mail-webmail-messages` has merged into `origin/main` (`OQ-2c` branch prerequisite).
- Obtain explicit Stage 1 approval of Rev 5 and the exact Stage 2 feature branch name.
- Execute Stage 2 implementation (including `runTenantlessFraudSignupAbuseRetention` wired into `daily-retention-cleanup` per `OQ-9`), Jest suites, permitted offline checks, documentation, and Postman collection update.
- Separately request Pre-PR Verification Gate (`prisma migrate deploy`, `prisma generate`, seed, real MySQL/Redis integration tests) and Stage 3 (`git commit` / `git push`).

## 5. Decisions and Questions

### Confirmed by the User (All Product, Schema & Policy Decisions Locked in Rev 5 — Zero Unresolved Policy Questions)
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
- **OQ-7b (Schema) = FINAL ARCHITECTURAL APPROVAL — CONFIRMED BY USER:** Exact 12 stored columns (`id`, nullable `tenant_id`, `source`, `kind`, `status`, `handled_by`, `handled_at`, `note`, `ip_hash`, `dedupe_key`, `details`, `created_at`) + 1 `VIRTUAL` generated column (`open_auto_key`), 3 CHECK constraints, `RESTRICT` FKs, **10 total index entries (`1` PK + `9` secondary: `2` unique + `7` exact non-unique listed in §3 above)**, and documented `Mail_Real_Schema_Lessons` deviation.
- **OQ-8 (Thresholds) = Confirmed:** `personal_spam = 3`, `fraud_signup = 5 / 60m`, `payment_decline = 5 / 60m`.
- **OQ-8b = Option 1:** Strict DB-enforced persistent open-state auto-detection dedupe via `VIRTUAL` generated column `open_auto_key` + `UNIQUE INDEX abuse_reports_open_auto_uq`.
- **OQ-9 (Retention & Privacy) = FINAL POLICY DECISION — CONFIRMED BY USER (`OQ-9.1`–`OQ-9.6`):** 90-day retention from `created_at` strictly for tenant-less `fraud_signup` reports (`tenant_id IS NULL`), identical for open and handled reports, deleting `ip_hash` and `details` together with the row at 90 days; tenant-associated reports stay on 5-year Tenant Final Purge; `audit_log` stays on 24-month retention; operational assumption that no HMAC key rotation is planned (zero rotation mechanism added).

### External Dependencies & Stage 2 Technical Verifications (No Pending User Policy Decisions)
- **Branch Prerequisite (`OQ-2c` — External/Branch Dependency):** `feat/mail-webmail-messages` must merge into `origin/main` before Stage 2 cuts its branch.
- **`[REAL-MS]` Real MTA Provenance (Production Release Blocker):** `MAIL_SERVER_PROVIDER="real"` is unimplemented (`src/integrations/mail-server/index.ts`). Real production recipient attribution requires the future real MTA adapter to supply trusted `senderProvenance.senderTenantId`. *(Does not block Stage 2 implementation against `FakeMailServer`.)*
- **Stage 2 Technical Implementation Details (Verified in Stage 2 Tests & Pre-PR Gate):** Exact batching/lock/retry execution of `runTenantlessFraudSignupAbuseRetention` inside `daily-retention-cleanup`, live MySQL 8 DDL verification of `VIRTUAL` `open_auto_key` + `RESTRICT` FKs + 3 CHECK constraints, and `payments.created_at` 3-step backfill.

## 6. Approvals and Restrictions
- **Approved:** Stage 1 discovery, Rev 5 plan update, **`OQ-7b` final architectural schema approval**, and **`OQ-9` final privacy/retention policy decision**.
- **Unauthorized:** Any source code, Prisma schema, migration, seed, Postman file, Git branch/commit/push, `prisma generate`, or database/Redis operation.

## 7. Git State
- **Current branch:** `feat/mail-webmail-messages` (`origin/feat/mail-webmail-messages`)
- **HEAD commit:** `111495a61f43ae0a76a7f835389fbcd88d50462e`
- **Tracked working-tree status:** Clean (`git status --short --branch` shows `## feat/mail-webmail-messages...origin/feat/mail-webmail-messages`).
- **Stage 1 files updated (gitignored under `AGENT/`):** `AGENT/features/abuse-reports/IMPLEMENTATION_PLAN.md`, `AGENT/features/abuse-reports/HANDOFF.md`.
- **Stashes:** All 11 pre-existing stashes (`stash@{0}`..`stash@{10}`) preserved untouched.
- **Commit/push status:** Nothing committed or pushed.

## 8. Verification Results
- Stage 1 read-only repository inspection, `OQ-9` retention-convention verification, `OQ-7b` index reconciliation, and documentation updates only; no build, test, DB, or Redis commands executed.

## 9. Blockers and Risks
- **Pre-Stage-2 merge prerequisite (`OQ-2c`):** `feat/mail-webmail-messages` must merge into `origin/main` before Stage 2 starts.
- **External production release blocker (`[REAL-MS]`):** Real MTA adapter does not exist yet to stamp production `senderProvenance.senderTenantId`.
- **Operational note (`OQ-9.6`):** No HMAC key rotation is planned; if a future security/operational event requires rotating the HMAC key, a separately reviewed decision and migration plan will be needed.

## 10. Next Permitted Action
- Wait for confirmation that `feat/mail-webmail-messages` has merged into `origin/main`, explicit Stage 1 approval of Rev 5, and the exact Stage 2 feature branch name. (Do not re-ask for `OQ-7b` or `OQ-9` — both are finally confirmed.)

## 11. Evidence and References
- `AGENT/features/abuse-reports/IMPLEMENTATION_PLAN.md` (Rev 5)
- Directly inspected files: `src/integrations/mail-server/{index.ts,mail-server.interface.ts,fake.mail-server.ts}`, `src/core/http/{rate-limit.ts,validate.ts}`, `src/core/auth/{permissions.ts,staff-auth.ts}`, `src/core/queue/schedules.ts`, `src/apps/worker.ts`, `src/config/env.ts`, `src/modules/identity/audit/{audit.service.ts,audit.repository.ts}`, `src/modules/identity/identity.jobs.ts`, `src/modules/identity/tenants/tenant-final-purge.repository.ts`, `src/modules/identity/auth/{signup-guard.service.ts,signup-guard.repository.ts,auth.service.ts,auth.repository.ts,viewer-auth.service.ts}`, `src/modules/platform/{final-purge.repository.ts,platform.jobs.ts}`, `src/modules/mail/{mail.jobs.ts,mail.events.ts,messages/message.routes.ts,messages/message.service.ts,messages/message.repository.ts}`, `src/modules/send/events/{event.service.ts,event.repository.ts}`, `src/modules/billing/{kashier-webhooks/kashier-webhook.jobs.ts,billing.jobs.ts,overage/overage.service.ts,final-purge.repository.ts}`, `prisma/schema/{platform,personal,identity,billing,mail}.prisma`, `prisma/migrations/*`, `AGENT/foundation/brd_extracted.txt` (§28).

## 12. Handoff Notes
- `OQ-7b` (schema + exact 10/9/2/7 indexes) and `OQ-9` (90-day tenant-less `fraud_signup` retention; 24-month `audit_log` preserved; no HMAC key rotation) are **finally confirmed** — do NOT reopen or alter them.
- Never fall back to `message.from` for recipient-report tenant attribution; require trusted `senderProvenance.authenticatedMailReal === true` + valid UUID `senderTenantId`.
- Use parameterized `Prisma.sql` + standalone union types in Stage 2 so `typecheck` and `build` pass before `prisma generate`.
- Keep 90-day retention cleanup strictly scoped to `source = 'auto_detection' AND kind = 'fraud_signup' AND tenant_id IS NULL` (`created_at <= cutoff`, open & handled identical); never touch tenant-associated `abuse_reports` (5-year Tenant Final Purge) or `audit_log` (24-month retention).

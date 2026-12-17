# Implementation Plan — Abuse & Fraud Reports (`abuse_reports`)

**Feature folder:** `AGENT/features/abuse-reports/`  
**Revision:** Rev 3 (Final Stage 1 Plan — Conflict-Audited)  
**Status:** Stage 1 — All Product Decisions Locked; Awaiting Pre-Stage-2 Architectural Sign-Off on `abuse_reports` Column Definitions (`OQ-7b`), `feat/mail-webmail-messages` Merge Into `origin/main` (`OQ-2c`), Explicit Stage 1 Approval, and Exact Stage 2 Branch Name  
**Target Modules:** `src/modules/platform/` (`abuse_reports` + `final-purge.repository.ts`), `src/modules/identity/` (event handler + centralized `fraud_signup` auto-detection intake + public read helper), `src/modules/personal/` (event handlers for `FR-PER-20`), `src/modules/mail/` (recipient report HTTP endpoint + composed MailServer account-state & webmail pre-send enforcement), `src/modules/billing/` (`payment_abuse` auto-detection intake + `payments.created_at`), `src/modules/send/` (`fbl_complaint` intake inside `DeliveryResultService.applyInTransaction`), and `src/integrations/mail-server/` (`senderProvenance` + optional `getAccountState` probe).

---

## 1. Scope, Requirements, and Acceptance Criteria

### 1.1 Business Goal
Centralize spam complaints, recipient abuse reports, suspicious repeated sign-ups, repeated declined payments, and staff-filed abuse reports into one staff admin queue (`BRD §16 Abuse and fraud`, Screen `11.11`). Staff members review open reports to either **dismiss** them or **act** on them (blocking the account per `BRD §25` via `identity`, raising the `FR-ADM-04` team alert). Personal accounts that reach the configured spam-report threshold (`3`) are automatically spam-suspended (`personal_accounts.spam_suspended_at`, `FR-PER-20`) with outbound sending stopped through the MailServer and webmail integrations while the report stays open for manual review; dismissing a Personal spam report clears `spam_suspended_at` and re-evaluates composed MailServer sending state **only when `0` open `spam` reports remain** for that tenant.

### 1.2 In-Scope Requirements
1. **Database schema & migration (Stage 2 prepared only — never applied in Stage 1/2):**
   - Create `abuse_reports` in `prisma/schema/platform.prisma` (**12 stored columns + 1 `VIRTUAL` generated column `open_auto_key`**): nullable `tenant_id` (`OQ-3B`), extended operational columns (`handled_at`, `note`, `ip_hash`, `dedupe_key`, `details` per `OQ-7b`), strict DB-enforced auto-detection deduplication via `VIRTUAL` generated column `open_auto_key` + `UNIQUE` (`OQ-8b Option 1`), `RESTRICT` FKs to `tenants` and `staff_users`, and 3 MySQL CHECK constraints (`abuse_reports_handled_status_chk`, `abuse_reports_tenant_required_chk`, `abuse_reports_source_kind_chk`).
   - Add `payments.created_at` to `prisma/schema/billing.prisma` (`OQ-4A`) via a safe 3-step additive migration (`ADD NULL` → backfill `COALESCE(p.paid_at, i.created_at)` → `MODIFY NOT NULL DEFAULT CURRENT_TIMESTAMP(3)`) + index `(tenant_id, status, created_at)`.
   - Update `src/modules/platform/final-purge.repository.ts#purgeTenantPlatformRowsForFinalPurgeInTx` to delete `abuse_reports` rows for a tenant undergoing 5-year final purge so `DELETE FROM tenants` never fails with MySQL Error `1451`.
2. **Single platform report-creation API (`src/modules/platform/index.ts`):**
   - Export `recordAbuseReport`, `recordAbuseReportInTx`, `countOpenAbuseReports`, and `hashAbuseIp`.
   - Every created row starts with `status = 'open'` and emits transactional outbox event `platform.abuse_report_created` inside the same MySQL transaction (`Architecture §5, §13`).
3. **All 5 report intakes (`§16`, `FR-VWR-07`, `L-14`):**
   - `fbl_complaint` (`kind: spam`) — wired inside `DeliveryResultService.applyInTransaction` (`src/modules/send/events/event.service.ts`) calling `recordAbuseReportInTx(tx, ...)` atomically with `send_events` (`OQ-1A`).
   - `recipient_report` (`kind: spam | phishing`) — authenticated recipient HTTP endpoint `POST /api/v1/mail/messages/:id/report` (`OQ-2B`) backed by `platform/index.ts#recordAbuseReport`, verifying mailbox ownership and MTA-stamped `senderProvenance` (`OQ-2b Option A`), rate-limited (`10` / `15` min per user via `rateLimitByUser`, `OQ-2c`), DB-deduplicated per `(recipientMailboxId, messageId)`, silently ignoring same-tenant/external/unauthenticated messages with uniform `202 Accepted { accepted: true }`.
   - `auto_detection` (`kind: fraud_signup`) — triggered on repeated `blocked_*` sign-ups (`blocked_ip_limit`, `blocked_captcha`, `blocked_cap`, `blocked_duplicate`; `failed_otp` excluded per `OQ-3b Option A`) across **all** identity signup-attempt writers (`SignupGuardRepository.recordAttempt` + `AuthRepository.recordSignupAttempt`), threshold `5` within `60` min, creating `abuse_reports` with `tenant_id = NULL` and non-PII `ip_hash` (HMAC-SHA256), strictly DB-deduplicated while an open report exists (`OQ-8b Option 1`).
   - `auto_detection` (`kind: payment_abuse`) — triggered on repeated `status = 'failed'` payments in `payments` (`created_at >= now - 60m`, threshold `5`, `OQ-4A`), strictly DB-deduplicated while an open report exists (`OQ-8b Option 1`).
   - `staff` (`kind: spam | phishing | fraud_signup | payment_abuse`) — staff member files a report via `POST /admin/v1/abuse-reports` (`abuse.report` permission).
4. **Personal automatic spam suspension (`FR-PER-20`, `OQ-5B`):**
   - When a Personal tenant (`tenant.kind === "personal"`) reaches `abuse.personal_spam_threshold = 3` open `kind = 'spam'` reports, `personal` reacts critically via `platform.abuse_report_created`, locks `personal_accounts` (`FOR UPDATE`), sets `spam_suspended_at = now` only if empty, and writes `personal.spam_suspension_changed(suspended: true)` in the same TX.
   - `mail` reacts critically to `personal.spam_suspension_changed` by enqueuing coalesced `mail.apply-account-state`, which evaluates `resolveEffectiveMailAccountState(tenantStatus, { isPersonalSpamSuspended })` to set `sending: "off"` while strictly preserving `incoming` and never modifying `tenants.status`. Outbound webmail `MessageService.sendMessage` rejects with `403 PERSONAL_SPAM_SUSPENDED` **before** `dailySendLimiter.reserve(...)`.
   - Dismissing a Personal spam report clears `spam_suspended_at` and emits `personal.spam_suspension_changed(suspended: false)` **only when `countOpenAbuseReports(tx, tenantId, "spam") === 0`**. Composed `mail.apply-account-state` NEVER re-enables sending if `tenants.status` independently forbids sending (`restricted`, `suspended`, `blocked`, `cancelled`, `deleted`).
   - Converted `personal -> business` tenants are never affected by `spam_suspended_at`.
5. **Admin queue (`§16`, Screen `11.11`):**
   - Mounted under `/admin/v1/abuse-reports*` behind `requireStaff` and `requireStaffCan(...)` (`abuse.read`, `abuse.report`, `abuse.manage` per `OQ-6B`).
   - Cursor-paginated list filtered by `status`, `source`, `kind`, `tenantId`, and `hasTenant`, newest first (`created_at DESC, id DESC`), clearly distinguishing `tenant_id = NULL` reports (`hasTenant: false`, `tenant: null`).
   - Detail endpoint returning one report by UUID.
   - `platform` NEVER imports `identity` or joins `tenants`/`staff_users` (`Architecture §5`); hydration and `recordAudit` are injected at `src/apps/api.ts`.
6. **Staff decisions (`§16`, `§25`, `FR-ADM-02`, `BR-21`, `OQ-7 Act Option A`):**
   - Only `open` reports can be handled (`409 ABUSE_REPORT_ALREADY_HANDLED` otherwise; `404 ABUSE_REPORT_NOT_FOUND` if missing).
   - `POST /admin/v1/abuse-reports/:id/dismiss` (`{ reason? }`): sets `status = 'dismissed'`, `handled_by = staffId`, `handled_at = now`, optional `note`, writes `audit_log` (`tenantId = report.tenantId` — `null` supported cleanly), emits `platform.abuse_report_dismissed` in ONE TX.
   - `POST /admin/v1/abuse-reports/:id/act` (`{ action: "block", reason? }`): refuses `tenant_id = NULL` with `409 ABUSE_REPORT_NO_TENANT`; sets `status = 'actioned'`, `handled_by = staffId`, `handled_at = now`, optional `note`, writes `audit_log`, emits `platform.abuse_report_actioned` in ONE TX.
   - `identity` handles `platform.abuse_report_actioned` critically via `changeStatus(tx, { tenantId, to: "blocked", ... })` (idempotent; enforces `403 ACCOUNT_BLOCKED`, stops mail/meetings, and triggers `FR-ADM-04` team alert via `identity.tenant_status_changed`).
   - On `actioned`, Personal `spam_suspended_at` remains in place (`FR-PER-20`).
7. **Preserved existing responsibilities (untouched):**
   - `BR-18`: Permanent complaint suppressions in `send.suppressions`.
   - `FR-DLV-02`: Automatic Send pause at 5% bounces / 0.3% complaints in `src/modules/send/tiers/health.service.ts`.
8. **Team alert (`FR-ADM-04`):**
   - Automatically raised by existing `handleTenantStatusChangedForTeamAlert` (`src/modules/platform/platform.events.ts`) when `changeStatus(..., to: "blocked")` commits and relays `identity.tenant_status_changed`.
9. **Automated Jest coverage:** Full unit, route, event-idempotency, concurrency, MailServer restriction-composition, recipient-report anti-leakage/provenance/dedupe, 5-year final-purge, tenant-isolation, and intake test suites.

### 1.3 Acceptance Criteria
1. A Send complaint (`fbl_complaint`/`spam`), a recipient report (`recipient_report`/`spam` or `phishing` via `POST /api/v1/mail/messages/:id/report`), repeated blocked sign-ups (`auto_detection`/`fraud_signup` with `tenant_id = NULL` + `ip_hash`), and repeated declined payments (`auto_detection`/`payment_abuse`) each appear in the admin queue with the right `source` and `kind`.
2. A Personal tenant reported as a spammer up to `abuse.personal_spam_threshold` (`3`) gets `personal_accounts.spam_suspended_at` at once and has outbound MailServer & webmail sending stopped (while incoming mail continues and `tenants.status` stays unchanged); dismissing open spam reports clears `spam_suspended_at` and restores sending ONLY when `0` open spam reports remain AND no other tenant restriction requires sending to stay off.
3. Acting on a tenant-linked report with `block` sets `tenants.status = 'blocked'`, the account's next request receives `403 ACCOUNT_BLOCKED` ("contact support"), and the `FR-ADM-04` team alert is raised; attempting `block` on a `tenant_id = NULL` report is refused with `409 ABUSE_REPORT_NO_TENANT`.
4. Every staff report creation, dismiss, and action writes an `audit_log` row with `actor_staff_id`, `before`, and `after` (including `tenant_id = NULL` for unassociated `fraud_signup` dismissals).

---

## 2. Review Findings, Conflict Audit Results & References

### 2.1 Verified Repository & Conflict Audit Findings (Rev 3)
Every item below was verified directly against the current repository code (`feat/mail-webmail-messages`, HEAD `111495a`, plus `origin/main` checks):

1. **Git & Branch Dependency (`OQ-2c`):**
   - `src/modules/mail/messages/` (`MailServer.getMessage`, `MessageRepository.findOwnMailboxForWebmail`, `messageRoutes`) exists on `feat/mail-webmail-messages` (`111495a`), NOT yet on `origin/main` (`git ls-tree origin/main src/modules/mail/` confirmed).
   - **Resolved (`OQ-2c`):** Stage 2 waits until `feat/mail-webmail-messages` merges into `origin/main`, then cuts the Stage 2 feature branch cleanly from fetched `origin/main`.
2. **MySQL 8 `VIRTUAL` Generated Column, CHECK, FK & 5-Year Final-Purge Audit (Audit B.1):**
   - **Generated column + FK compatibility:** Verified against 7 existing `VIRTUAL` generated columns in `prisma/migrations/` (`signatures.default_mailbox_id`, `mail_migrations.active_mailbox_id`, `calendars.default_mailbox_id`, `suppressions.active_email`, `recordings.active_meeting_id`, `recording_access_requests.pending_key`, `drive_folders.alive`). Because `abuse_reports.tenant_id` uses `ON DELETE RESTRICT ON UPDATE RESTRICT` (no mutating FK cascade actions), MySQL 8 allows `VIRTUAL` generated column `open_auto_key` referencing `tenant_id` without Error `3108` or Error `3823`.
   - **NULL-bypass trap caught & fixed:** If `auto_detection` + `fraud_signup` ever allowed `ip_hash IS NULL`, `CONCAT(kind, ':', COALESCE(tenant_id, ip_hash))` would evaluate to `NULL`, silently bypassing `UNIQUE(open_auto_key)`. Fixed by strengthening `abuse_reports_tenant_required_chk` to require `(source = 'auto_detection' AND kind = 'fraud_signup' AND tenant_id IS NULL AND ip_hash IS NOT NULL) OR (NOT (source = 'auto_detection' AND kind = 'fraud_signup') AND tenant_id IS NOT NULL)`.
   - **Column length verified:** `fraud_signup:` (13) + 64-char hex `ip_hash` = `77` chars; `payment_abuse:` (14) + 36-char UUID `tenant_id` = `50` chars. `VARCHAR(128)` has ample headroom.
   - **5-year final-purge FK trap caught & fixed:** Inspected `src/modules/platform/final-purge.repository.ts` and `src/modules/identity/tenants/tenant-final-purge.repository.ts` (line 214 `DELETE FROM tenants WHERE id = ${tenantId}`). Because `abuse_reports.tenant_id` is `ON DELETE RESTRICT`, final purge of a deleted tenant with historical `abuse_reports` rows would fail with MySQL Error `1451` unless cleaned up first. Fixed in Rev 3 by adding `DELETE FROM abuse_reports WHERE tenant_id = ${tenantId}` to `purgeTenantPlatformRowsForFinalPurgeInTx` (matching `support_tickets`, `onboarding_tasks`, `data_exports`, and `notifications`).
3. **Complete `signup_attempts` Writers Audit (Audit B.2 — Missed Writers Caught & Fixed):**
   - Audited every `signupAttempt.create` / `recordSignupAttempt` / `recordAttempt` call site across `src/modules/identity/`:
     - `signup-guard.service.ts` → `signupGuardRepository.recordAttempt` (`blocked_captcha`, `blocked_ip_limit`, `blocked_cap`, `created`).
     - `viewer-auth.service.ts` → `signupGuardRepository.recordAttempt` (`blocked_duplicate` line 390, `failed_otp` line 215).
     - **`auth.service.ts` (4 sites: lines 957, 971, 989, 1008)** → `authRepository.recordSignupAttempt` (`blocked_duplicate` for `ACCOUNT_RECOVERABLE`, `TENANT_NAME_TAKEN`, `TRIAL_ALREADY_USED` phone/company).
     - `otp.service.ts` (line 237) → `otpRepository.recordSignupAttempt` (`created` only).
     - `personal.repository.ts` (line 480) → `recordFailedOtpSignupAttempt` (`failed_otp` only — excluded by `OQ-3b Option A`).
   - **Resolved:** Route `authRepository.recordSignupAttempt` through `signupGuardRepository.recordAttempt` (or invoke the single shared `evaluateFraudSignupAbuseForIp` helper from both `PrismaSignupGuardRepository.recordAttempt` and `PrismaAuthRepository.recordSignupAttempt` strictly when `result ∈ {"blocked_ip_limit", "blocked_captcha", "blocked_cap", "blocked_duplicate"}`). Because `signupGuard.check` throws immediately on block before `auth.service.ts` reaches duplicate checks, a single request writes at most one `blocked_*` row and triggers evaluation at most once.
4. **Historical `payments.created_at` Backfill Audit (Audit B.3 — False-Trigger Bug Caught & Fixed):**
   - Inspected `prisma/schema/billing.prisma`: `payments.invoice_id` is `NOT NULL FK -> invoices(id)` and `invoices.created_at` is `DATETIME(3) NOT NULL`.
   - **Bug caught & fixed:** A 1-step `ADD COLUMN created_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)` would stamp all pre-existing historical `status = 'failed'` rows with the migration timestamp, risking false `payment_abuse` triggers in the first 60 minutes after deploy.
   - **Resolved:** Use a 3-step additive backfill in the migration SQL: `ADD COLUMN created_at DATETIME(3) NULL` → `UPDATE payments p INNER JOIN invoices i ON i.id = p.invoice_id SET p.created_at = COALESCE(p.paid_at, i.created_at)` → `MODIFY COLUMN created_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)` + index `(tenant_id, status, created_at)`.
   - Also verified all payment writers (`kashier-webhook.jobs.ts` lines 175–214 & 686, `billing.jobs.ts` line 802, `overage.service.ts` line 417) and readers (`final-purge.repository.ts`, `invoice.repository.ts`, `invoice.service.ts`, `invoice-pdf.service.ts`): zero breaking impact.
5. **Rate-Limiter & Error-Code Audit (Audit B.4):**
   - Verified `src/core/http/rate-limit.ts` line 193 already exports `rateLimitByUser(windowMs, max, storePrefix)` keyed by `req.ctx?.actor?.userId || req.ip || "anonymous"`, returning **`429 RATE_LIMIT_EXCEEDED`** (Rev 2's `RATE_LIMITED` typo corrected to `RATE_LIMIT_EXCEEDED`).
   - Verified `MessageService.sendMessage` exact guard order so `isPersonalSpamSuspended` (`403 PERSONAL_SPAM_SUSPENDED`) executes after `assertMailboxActive` / `BR-19` domain check and **before** content checks, draft lookup, and `dailySendLimiter.reserve(...)` (zero quota consumed).
   - Verified `FakeMailServer` (`sendMessage`, `submit`, `seedMessage`, `appendMessages`): keeping `senderProvenance` optional (omitted when undefined; stamped on locally delivered copies in `sendMessage` and optional on `seedMessage`; never stamped on `appendMessages`) preserves 100% compatibility with all existing `fake.mail-server.*.test.ts` and `message.service.test.ts` assertions.
6. **`audit_log` Null-Tenant Audit (Audit B.5):**
   - Verified in `src/modules/identity/audit/audit.repository.ts` (lines 15–22) and `prisma/schema/identity.prisma` (line 387): `audit_log.tenant_id` is nullable, and `AuditRecordInput.tenantId: null` explicitly records platform-level staff events (`actorStaffId` set, `actorType = 'staff'`, `tenantId = null`) without throwing.
7. **Stage 2 Pre-`prisma generate` Build/Typecheck Audit (Audit B.6):**
   - Verified pattern in `src/modules/platform/alerts/team-alert.repository.ts` and `src/modules/send/events/event.repository.ts`: by declaring standalone union types in `abuse.types.ts` and using parameterized `Prisma.sql` (`$queryRaw` / `$executeRaw`) for `abuse_reports` and the `payments.created_at` rolling-window count query, **`npm run typecheck`, `npm run build`, `npm run lint`, `npm run check:circular`, `npx prisma validate`, and all unit/route/service Jest suites pass cleanly in Stage 2 even before `prisma generate` runs**.

### 2.2 BRD, Schema Lessons, Architecture, and UI References
| Source | Reference | Summary |
|---|---|---|
| `Mail_Real_BRD_v1.8` | `§16 Abuse and fraud` | Unified admin queue for reports, suspicious accounts, repeated sign-ups, repeated declined payments; every admin action logged by actor. |
| `Mail_Real_BRD_v1.8` | `FR-PER-20` | Automatic suspension of a Personal account reported as a spammer, followed by manual review. |
| `Mail_Real_BRD_v1.8` | `§25 Blocked` | Admin decision for fraud/abuse; sending & meetings stop; login/requests show "contact support" (`ACCOUNT_BLOCKED`). |
| `Mail_Real_BRD_v1.8` | `§5.2 Staff roles` | `super_admin` (all), `deliverability` (monitoring, suspensions, blocklists, review queue), `support` (view accounts/status, tickets, impersonation). |
| `Mail_Real_BRD_v1.8` | `FR-ADM-02`, `BR-21` | Immutable `audit_log` with actor, before, after, timestamp for every admin/security decision. |
| `Mail_Real_BRD_v1.8` | `FR-ADM-04` | Instant team alert (email + messaging app) on account suspended/blocked (`team_alerts`). |
| `Mail_Real_BRD_v1.8` | `FR-VWR-07`, `L-14` | Sign-up abuse protection: per-IP daily limit, CAPTCHA, `signup_attempts` telemetry, fake-company trial spam risk. |
| `Mail_Real_BRD_v1.8` | `BR-18`, `FR-DLV-02` | Complaints stay on suppression list permanently; Send auto-pause at 5% bounces / 0.3% complaints stays in Send Deliverability. |
| `Mail_Real_Schema_Lessons` | `platform.abuse_reports` | Baseline 7 columns (`id`, `tenant_id`, `source`, `kind`, `status`, `handled_by`, `created_at`). **Documented deviations (`OQ-3B`, `OQ-7b`, `OQ-8b`):** nullable `tenant_id`, extended operational columns (`handled_at`, `note`, `ip_hash`, `dedupe_key`, `details`), and `VIRTUAL` generated column `open_auto_key` — recorded in `prisma/README.md`, pending final pre-Stage-2 architectural column sign-off. |
| `Mail_Real_Backend_Architecture` | `§4–5`, `§11`, `§12`, `§13` | `platform` is lowest module; zero imports of higher modules; post-commit outbox events upward; settings in `platform_settings`; idempotent handlers. |
| `MailReal-Desktop-Complete.html` | Screens `11.11`, `13.3` | Screen `11.11`: Abuse & Fraud queue (including `"قيد التسجيل"` unassociated signals). Screen `13.3`: Admin-blocked account notice ("contact support"). |

---

## 3. Decision Log — Confirmed Decisions, Pre-Stage-2 Gates & Audit Status

### 3.1 Confirmed by the User (Locked for Stage 2)
| ID | Topic | Confirmed Decision | Architectural Effect |
|---|---|---|---|
| **OQ-1** | Send FBL complaint intake | **Option A** — Call `recordAbuseReportInTx(tx, { tenantId, source: "fbl_complaint", kind: "spam", details: { messageId, sendEventId } })` inside `DeliveryResultService.applyInTransaction`. | Atomic with `send_events`, `send_messages`, `suppressions`, and `outbox_events`; protected against retries/redeliveries by Step 3 `UNIQUE(message_id, dedupe_key)` rollback gate. |
| **OQ-2** | `recipient_report` HTTP surface | **Option B** — Expose `POST /api/v1/mail/messages/:id/report` calling `platform/index.ts#recordAbuseReport`. | Authenticated recipient only; resolves own mailbox & sender tenant strictly server-side; DB-deduplicated per `(mailboxId, messageId)`; uniform `202 Accepted { accepted: true }` with zero cross-tenant leakage. |
| **OQ-2b** | Recipient sender provenance | **Option A** — Extend `MailMessage` (`[REAL-MS]` contract) and `FakeMailServer` with optional `senderProvenance?: { authenticatedMailReal: boolean; dkimAligned?: boolean; senderTenantId?: string | null }`. | Prevents header `From:` spoofing from triggering `FR-PER-20` against innocent tenants; unauthenticated/external mail silently returns `202 { accepted: true }`. |
| **OQ-2c** | Recipient defaults & branch order | **Confirmed** — Rate limit `10` / `15` min per user (`rateLimitByUser` → `429 RATE_LIMIT_EXCEEDED`); same-tenant self-reports silently return `202 { accepted: true }`; **wait for `feat/mail-webmail-messages` to merge into `origin/main` before Stage 2**. | Zero self-DoS, standard project rate-limiting, clean Stage 2 branch off updated `origin/main`. |
| **OQ-3** | `fraud_signup` & `tenant_id` | **Option B** — Nullable `abuse_reports.tenant_id` (`CHAR(36) NULL`). Never infer a tenant from a shared IP. | Schema deviation documented in `prisma/README.md`. Admin DTOs/filters distinguish `hasTenant: false` / `tenant: null`; `dismiss` works (`audit_log.tenant_id = NULL`); `act(block)` refuses with `409 ABUSE_REPORT_NO_TENANT`. |
| **OQ-3b** | `failed_otp` classification | **Option A** — Exclude `failed_otp`; count ONLY `blocked_ip_limit`, `blocked_captcha`, `blocked_cap`, and `blocked_duplicate` across all identity signup-attempt writers. | Prevents mistyped SMS OTPs from generating false fraud-signup alerts; covers `SignupGuardRepository` + all 4 `auth.service.ts` `blocked_duplicate` paths. |
| **OQ-4** | `payment_abuse` rolling window | **Option A** — Add `payments.created_at` via safe 3-step additive backfill (`COALESCE(p.paid_at, i.created_at)`) + index `(tenant_id, status, created_at)`. | Durable MySQL window over `status = 'failed'` rows; prevents historical-row false triggers after migration; deduplicated by `kashier_webhook_events.event_id` + `payments.kashier_transaction_id`. |
| **OQ-5** | Runtime effect of `personal_accounts.spam_suspended_at` | **Option B** — Enforce outbound-sending suspension through composed MailServer state (`resolveEffectiveMailAccountState`) + webmail pre-send guard (`403 PERSONAL_SPAM_SUSPENDED`), preserving incoming mail and `tenants.status`. | Never loosens or overrides independent tenant restrictions (`blocked`/`suspended`/`restricted`/`cancelled`/`deleted`); coalesced `mail.apply-account-state` + critical `personal.spam_suspension_changed` listener + hourly drift reconciler; converted `business` tenants exempt. |
| **OQ-6** | Staff permissions (`§5.2`) | **Option B** — `abuse.read` (`super_admin`, `deliverability`, `support`), `abuse.report` (`super_admin`, `deliverability`, `support`), `abuse.manage` (`super_admin`, `deliverability`); `finance` & `sales` denied (`403`). | Explicit least-privilege matrix in `src/core/auth/permissions.ts`. |
| **OQ-7 (Act)** | Decision endpoint contract | **Act Option A** — Separate `POST /admin/v1/abuse-reports/:id/dismiss` (`{ reason? }`) and `POST /admin/v1/abuse-reports/:id/act` (`{ action: "block", reason? }`). | Refuses non-open (`409 ABUSE_REPORT_ALREADY_HANDLED`) and refuses `block` when `tenant_id IS NULL` (`409 ABUSE_REPORT_NO_TENANT`). |
| **OQ-7b (Schema)** | Extended `abuse_reports` columns | **Approved in Principle** — 5 operational columns (`handled_at`, `note`, `ip_hash`, `dedupe_key`, `details`) + strengthened CHECK constraints (`§7.1`), **subject to final pre-Stage-2 architectural column sign-off**. | Schema deviation from `Mail_Real_Schema_Lessons` documented in `prisma/README.md`. |
| **OQ-8 (Thresholds)** | `platform_settings` defaults | **Approved** — `abuse.personal_spam_threshold = 3`, `abuse.fraud_signup_threshold = 5`, `abuse.fraud_signup_window_minutes = 60`, `abuse.payment_decline_threshold = 5`, `abuse.payment_decline_window_minutes = 60`. | Seeded in `prisma/seed/platform.seed.ts` and Zod-validated in `setting.schemas.ts`. |
| **OQ-8b (Dedupe)** | Auto-detection deduplication | **Option 1** — Strict DB-enforced dedupe via `VIRTUAL` generated column `open_auto_key` + `UNIQUE INDEX abuse_reports_open_auto_uq` (`CONCAT(kind, ':', COALESCE(tenant_id, ip_hash))` when `status = 'open' AND source = 'auto_detection'`). | Strictly race-free under concurrent bursts; `fbl_complaint`, distinct `recipient_report`, and `staff` rows remain `open_auto_key = NULL` so spam counts accumulate accurately. |

### 3.2 Pre-Stage-2 Prerequisites & Sign-Off Gates (Must Be Cleared Before Stage 2 Begins)
1. **Final Architectural Sign-Off on `OQ-7b` Exact Column & Constraint Table (§7.1):** Confirm exact column names, SQL types, lengths, nullability, `VIRTUAL` generated column `open_auto_key`, and 3 CHECK constraints (`abuse_reports_handled_status_chk`, `abuse_reports_tenant_required_chk`, `abuse_reports_source_kind_chk`), acknowledging deviations from `Mail_Real_Schema_Lessons`.
2. **Branch Merge Prerequisite (`OQ-2c`):** `feat/mail-webmail-messages` must be merged into `origin/main` before Stage 2 creates its feature branch from fetched `origin/main`.
3. **Explicit Stage 1 Approval + Exact Stage 2 Feature Branch Name:** Required by `AGENT/TASK_INSTRUCTIONS.md §8`.

### 3.3 Newly Discovered Conflicts / Remaining Unresolved Questions from Section B Audit
- **None.** Every hidden trap uncovered by the Section B audit (NULL-bypass in `open_auto_key`, 5-year final-purge `ON DELETE RESTRICT` Error `1451`, 4 missed `auth.service.ts` `blocked_duplicate` writers, historical `payments.created_at` false-trigger window, `RATE_LIMIT_EXCEEDED` error code alignment, `FakeMailServer` test compatibility, and Stage 2 pre-`prisma generate` `Prisma.sql` compilation) has been resolved cleanly inside Rev 3 with zero BRD or Architecture conflicts remaining.

---

## 4. Existing Functionality and Components to Reuse

| Existing Component | Path | How We Reuse It |
|---|---|---|
| Tenant status transition & blocking | `src/modules/identity/tenants/tenant-status.service.ts` (`changeStatus`) | Called by `identity`'s `platform.abuse_report_actioned` listener with `to: "blocked"` and the staff actor. Handles idempotency (`noop`), `deleted` refusal, `audit_log`, and `identity.tenant_status_changed`. |
| FR-ADM-04 team alerts | `src/modules/platform/platform.events.ts` (`handleTenantStatusChangedForTeamAlert`) & `team-alert.service.ts` (`raiseTeamAlert`) | Automatically invoked when `changeStatus(..., to: "blocked")` commits and relays `identity.tenant_status_changed`. Zero duplicate alert logic. |
| Blocked-account enforcement (§25) | `src/core/auth/require-status.ts`, `api-key-auth.ts`, `auth.service.ts`, `meeting.routes.ts` | Automatically rejects blocked tenants with `403 ACCOUNT_BLOCKED` ("contact support"). |
| Mail account-state job & coalescing | `src/modules/mail/mail.jobs.ts` (`handleApplyAccountStateJob`, `mapTenantStatusToMailAccountState`) & `mail.queue.ts` (`enqueueCoalescedSyncJob`) | Extended with composed `resolveEffectiveMailAccountState(tenantStatus, { isPersonalSpamSuspended })` via DI (`wire-personal-deps.ts`) and upgraded to coalesced enqueueing. |
| Own-mailbox webmail lookup & send guards | `src/modules/mail/messages/message.repository.ts` (`findOwnMailboxForWebmail`), `message.service.ts`, `mail.addresses.ts` (`buildMailServerAddress`, `getPersonalMailDomain`) | Reused by `POST /api/v1/mail/messages/:id/report` and by the webmail pre-send `isPersonalSpamSuspended` guard. |
| User rate limiting | `src/core/http/rate-limit.ts` (`rateLimitByUser`) | Reused directly as `rateLimitByUser(15 * 60 * 1000, 10, "recipient-report")` (`429 RATE_LIMIT_EXCEEDED`). |
| Staff auth & RBAC | `src/core/auth/staff-auth.ts` (`requireStaff`, `requireStaffCan`) & `src/core/auth/permissions.ts` (`STAFF_PERMISSIONS_MATRIX`) | Guards `/admin/v1/abuse-reports*`; rejects customer tokens (`403`) and missing/invalid tokens (`401`). |
| Audit logging (incl. `tenantId: null`) | `src/modules/identity/audit/audit.service.ts` (`recordAudit` via `identity/index.ts`) | Injected into `AbuseAdminService` at `src/apps/api.ts`; verified to accept `tenantId: null` for unassociated `fraud_signup` dismissals. |
| Tenant hydration (no cross-module joins) | `src/modules/identity/identity.public.ts` (`findTenantNamesByIds`, `findTenantBasicInfoById`, `getTenantKind`) | Injected at `src/apps/api.ts` for queue/detail hydration and tenant existence checks, and at `src/apps/wire-personal-deps.ts` to verify `tenant.kind === "personal"`. |
| Platform 5-year final purge | `src/modules/platform/final-purge.repository.ts` (`purgeTenantPlatformRowsForFinalPurgeInTx`) | Extended with `DELETE FROM abuse_reports WHERE tenant_id = ${tenantId}` so 5-year tenant deletion stays FK-safe. |
| Transactional outbox & critical bus | `src/core/events/outbox.ts` (`outbox.add`) & `src/core/events/event-bus.ts` (`eventBus.subscribeCritical`) | Publishes `platform.abuse_report_*` and `personal.spam_suspension_changed` post-commit with automatic retry on failure. |
| Send delivery result transaction | `src/modules/send/events/event.service.ts` (`DeliveryResultService.applyInTransaction`) & `event.repository.ts` (`ResultTxOps`) | Calls `recordAbuseReportInTx(tx, ...)` inside the `UNIQUE(message_id, dedupe_key)` transaction on `complained` results. |
| Sign-up guard & Kashier webhook | `src/modules/identity/auth/{signup-guard.repository,auth.repository}.ts` & `src/modules/billing/kashier-webhooks/kashier-webhook.jobs.ts` | Hook points for `fraud_signup` (`tenantId: null`) and `payment_abuse` (`payments.created_at` rolling window) auto-detection intakes. |

---

## 5. Files & Modules to Create or Modify (Stage 2 Only — Not Touched in Stage 1)

### 5.1 Database & Seed Files (Prepared Only in Stage 2 — Never Executed)
- **Modify** `prisma/schema/platform.prisma`: add enums `AbuseReportSource`, `AbuseReportKind`, `AbuseReportStatus` and model `AbuseReport` (`@@map("abuse_reports")`) with the exact 12 stored columns + 1 mapped `VIRTUAL` generated column `openAutoKey` (§7.1).
- **Modify** `prisma/schema/identity.prisma`: add back-relations `abuseReports AbuseReport[]` on `Tenant` and `handledAbuseReports AbuseReport[] @relation("AbuseReportHandler")` on `StaffUser`.
- **Modify** `prisma/schema/billing.prisma`: add `createdAt DateTime @default(now()) @map("created_at") @db.DateTime(3)` and `@@index([tenantId, status, createdAt], map: "payments_tenant_status_created_idx")` on `Payment`.
- **Create** `prisma/migrations/<YYYYMMDDHHMMSS>_abuse_reports/migration.sql`: hand-written SQL creating `abuse_reports` (12 stored + 1 `VIRTUAL` generated column `open_auto_key`, 2 `RESTRICT` FKs, 3 CHECK constraints, 8 indexes including 2 unique indexes) AND executing the 3-step additive `payments.created_at` backfill + index (§7.2).
- **Modify** `prisma/README.md`: document `abuse_reports`, `open_auto_key` (`VIRTUAL`, never written by app code), all 3 CHECK constraints, `payments.created_at` backfill, and explicit `Mail_Real_Schema_Lessons` deviations (`tenant_id` nullable + extended columns) with architectural sign-off note.
- **Modify** `prisma/seed/platform.seed.ts`: seed the 5 confirmed `abuse.*` platform settings (`create`-if-missing, idempotent).

### 5.2 Core Files
- **Modify** `src/core/events/events.ts`: add 4 flat JSON-safe typed domain events:
  - `"platform.abuse_report_created"`: `{ reportId: string; tenantId: string | null; source: AbuseReportSource; kind: AbuseReportKind; createdAt: string }`
  - `"platform.abuse_report_actioned"`: `{ reportId: string; tenantId: string; source: AbuseReportSource; kind: AbuseReportKind; action: "block"; handledBy: string; handledByRole: string; reason: string }`
  - `"platform.abuse_report_dismissed"`: `{ reportId: string; tenantId: string | null; source: AbuseReportSource; kind: AbuseReportKind; handledBy: string; reason: string | null }`
  - `"personal.spam_suspension_changed"`: `{ tenantId: string; suspended: boolean; changedAt: string }`
- **Modify** `src/core/auth/permissions.ts`: add `"abuse.read"`, `"abuse.report"`, `"abuse.manage"` to `StaffPermissionAction`, `ALL_STAFF_ACTIONS`, and `STAFF_PERMISSIONS_MATRIX` (`OQ-6B`).
- **Modify** `src/core/errors/error-codes.ts`, `messages.ar.ts`, `messages.en.ts`: add `ABUSE_REPORT_NOT_FOUND` (`404`), `ABUSE_REPORT_ALREADY_HANDLED` (`409`), `ABUSE_REPORT_NO_TENANT` (`409`), and `PERSONAL_SPAM_SUSPENDED` (`403`).

### 5.3 Platform Module (`src/modules/platform/abuse/` & `final-purge.repository.ts`)
- **Create** `src/modules/platform/abuse/abuse.types.ts`: standalone union types (`AbuseReportSource`, `AbuseReportKind`, `AbuseReportStatus` — zero dependency on ungenerated Prisma Client types in Stage 2), DTOs (`tenantId: string | null`, `hasTenant: boolean`, `tenant`, `handler`, `handledAt`, `note`, `ipHash`, `details`), intake inputs, cursor types, DI interfaces.
- **Create** `src/modules/platform/abuse/abuse.schemas.ts`: Zod `.strict()` schemas for list query (`status`, `source`, `kind`, `tenantId`, `hasTenant`, `limit`, `cursor`, rejecting `tenantId` + `hasTenant=false`), `:id` param, staff report creation, `/dismiss`, and `/act`.
- **Create** `src/modules/platform/abuse/abuse.repository.ts`: parameterized `Prisma.sql` (`$queryRaw` / `$executeRaw`) queries for `abuse_reports` (`createInTx` omitting `open_auto_key` and distinguishing `abuse_reports_open_auto_uq` vs `abuse_reports_dedupe_key_uq` on `P2002`/`1062`, `findById`, `lockByIdForUpdate`, `countOpenByTenantAndKind`, `updateStatusInTx`, `listCursorPage` ordered by `created_at DESC, id DESC`). Never queries `tenants` or `staff_users`.
- **Create** `src/modules/platform/abuse/abuse.service.ts`:
  - Pure intake primitives (`recordAbuseReport`, `recordAbuseReportInTx`, `countOpenAbuseReports`, `hashAbuseIp` using HMAC-SHA256 keyed by `env.ENCRYPTION_KEY` / dedicated secret): validates `(source, kind, tenantId, ipHash)` invariants, handles DB-enforced dedupe (`P2002`/`1062` on `abuse_reports_open_auto_uq` or `abuse_reports_dedupe_key_uq` → `{ created: false }` with zero duplicate outbox event), inserts `abuse_reports` + `platform.abuse_report_created` outbox atomically.
  - Admin service (`AbuseAdminService` with DI for `recordAudit`, `findTenantSummariesByIds`, `findTenantBasicInfoById`, `findStaffSummariesByIds`): `list`, `getById`, `createStaffReport`, `dismiss`, `act`.
- **Create** `src/modules/platform/abuse/abuse.controller.ts` & `abuse.routes.ts` (`createAdminAbuseRoutes`, mounted directly in `src/apps/api.ts`, NEVER exported from `platform/index.ts`).
- **Modify** `src/modules/platform/final-purge.repository.ts`: add `DELETE FROM abuse_reports WHERE tenant_id = ${tenantId}` inside `purgeTenantPlatformRowsForFinalPurgeInTx`.
- **Modify** `src/modules/platform/settings/setting.schemas.ts`: register Zod `positiveInteger` schemas for the 5 `abuse.*` settings.
- **Modify** `src/modules/platform/index.ts`: export ONLY pure abuse intake/count/hash primitives and types (never routes).

### 5.4 Identity Module (`src/modules/identity/`)
- **Modify** `src/modules/identity/identity.public.ts`: add read-only `findStaffSummariesByIds(staffIds)` for `handledBy` hydration.
- **Modify** `src/modules/identity/identity.events.ts`: add critical listener `handleAbuseReportActioned` subscribed to `"platform.abuse_report_actioned"` calling `changeStatus(tx, { tenantId, to: "blocked", reason, actor: { kind: "staff", staffId: payload.handledBy, staffRole: payload.handledByRole } })`.
- **Create / Modify** `src/modules/identity/auth/signup-guard.repository.ts`, `auth.repository.ts`, and `signup-guard.service.ts`:
  - Add `countBlockedByIpSince(ip, since)` filtering strictly `result IN ('blocked_ip_limit', 'blocked_captcha', 'blocked_cap', 'blocked_duplicate')` (`OQ-3b Option A`, excluding `failed_otp` and `created`).
  - Centralize `evaluateFraudSignupAbuseForIp(ip, product)`: runs best-effort (wrapped in `try/catch` + `logger.warn`) after every `blocked_*` attempt recorded via `PrismaSignupGuardRepository.recordAttempt` AND `PrismaAuthRepository.recordSignupAttempt` (covering `signup-guard.service.ts`, `viewer-auth.service.ts` line 390, and all 4 `auth.service.ts` `blocked_duplicate` sites without double-triggering). When `count >= abuse.fraud_signup_threshold` (`5`) in `abuse.fraud_signup_window_minutes` (`60`), computes `ipHash = hashAbuseIp(ip)` and calls `recordAbuseReport({ tenantId: null, source: "auto_detection", kind: "fraud_signup", ipHash, details: { blockedCount, windowMinutes, product } })`.
- **Modify** `src/modules/identity/index.ts`: export `findStaffSummariesByIds` and listener registration.

### 5.5 Personal Module (`src/modules/personal/`)
- **Modify** `src/modules/personal/accounts/account.repository.ts`:
  - `lockByTenantIdForUpdate(tx, tenantId)` (`SELECT tenant_id, spam_suspended_at FROM personal_accounts WHERE tenant_id = ? FOR UPDATE`).
  - `setSpamSuspendedAtIfEmptyInTx(tx, tenantId, now)` (`UPDATE personal_accounts SET spam_suspended_at = ? WHERE tenant_id = ? AND spam_suspended_at IS NULL`).
  - `clearSpamSuspendedAtInTx(tx, tenantId)` (`UPDATE personal_accounts SET spam_suspended_at = NULL WHERE tenant_id = ? AND spam_suspended_at IS NOT NULL`).
  - `listSpamSuspendedTenantIdsPage(afterTenantId, limit)` (for hourly MailServer drift reconciliation).
- **Modify** `src/modules/personal/accounts/account.service.ts`:
  - `handlePersonalSpamReportCreated(tenantId, deps)`: checks `tenantKind === "personal"` (skips converted `business` tenants), locks `personal_accounts` row, reads `abuse.personal_spam_threshold` (`3`), checks `countOpenAbuseReports(tx, tenantId, "spam") >= threshold`, conditionally sets `spam_suspended_at = now`, and if transitioned `NULL -> now` writes `outbox.add(tx, "personal.spam_suspension_changed", { tenantId, suspended: true, changedAt })` in the SAME TX.
  - `handlePersonalSpamReportDismissed(tenantId, deps)`: checks `tenantKind === "personal"`, locks `personal_accounts` row, if `spamSuspendedAt !== null` AND `countOpenAbuseReports(tx, tenantId, "spam") === 0`, clears `spam_suspended_at = NULL` and writes `outbox.add(tx, "personal.spam_suspension_changed", { tenantId, suspended: false, changedAt })` in the SAME TX.
  - Export `isPersonalSpamSuspended(tenantId): Promise<boolean>` (`tenantKind === "personal" && personalAccount?.spamSuspendedAt !== null`).
- **Modify** `src/modules/personal/personal.events.ts`: register critical listeners (`eventBus.subscribeCritical`) for `"platform.abuse_report_created"` (`kind === "spam"`, `tenantId !== null`) and `"platform.abuse_report_dismissed"` (`kind === "spam"`, `tenantId !== null`).

### 5.6 Mail Module & MailServer Integration (`src/modules/mail/`, `src/integrations/mail-server/`)
- **Modify** `src/integrations/mail-server/mail-server.interface.ts` & `fake.mail-server.ts`:
  - Add optional `MailMessageSenderProvenance` (`{ authenticatedMailReal: boolean; dkimAligned?: boolean; senderTenantId?: string | null }`) as optional `senderProvenance?: MailMessageSenderProvenance` on `MailMessage` (`[REAL-MS]` normative contract, `OQ-2b Option A`).
  - In `FakeMailServer`: `sendMessage` stamps `senderProvenance: { authenticatedMailReal: true, dkimAligned: true }` on locally delivered recipient copies; `seedMessage` accepts optional `senderProvenance`; `appendMessages` leaves `senderProvenance` undefined; existing tests stay 100% compatible.
  - Add optional `getAccountState?(tenantId: string): Promise<MailAccountState | null>` on `MailServer` (implemented in `FakeMailServer`) for hourly drift reconciliation.
- **Modify** `src/modules/mail/mail.jobs.ts` & `mail.events.ts`:
  - Add DI hooks `configurePersonalSpamSuspendedChecker(checker)` and `configureListSpamSuspendedPersonalTenants(lister)` (wired in `src/apps/wire-personal-deps.ts` → `0` circular deps).
  - Add pure `resolveEffectiveMailAccountState(tenantStatus, { isPersonalSpamSuspended })`: computes base `{ incoming, sending }` from `mapTenantStatusToMailAccountState(tenantStatus)`; if `isPersonalSpamSuspended === true`, clamps `sending: "off"` while strictly preserving `incoming`; if `false`, base `tenantStatus` governs (never enabling `sending` when `tenantStatus` is `restricted`/`suspended`/`blocked`/`cancelled`/`deleted`).
  - Update `handleApplyAccountStateJob` to read BOTH fresh `getTenantAccountStatus(tenantId)` AND fresh `isPersonalSpamSuspended(tenantId)` and push composed state to `mailServer.setAccountState(tenantId, state)`.
  - Upgrade `enqueueApplyAccountStateJob` to `enqueueCoalescedSyncJob` so rapid suspend/unsuspend/block transitions are never dropped.
  - Subscribe critically in `mail.events.ts` to `"personal.spam_suspension_changed"` → `enqueueApplyAccountStateJob(payload.tenantId)`.
  - Add `reconcilePersonalSpamSuspendedMailState` inside hourly `processMailReconcileDomainRoutingJob` (re-enqueues `mail.apply-account-state` on drift).
- **Modify** `src/modules/mail/messages/` (`message.routes.ts`, `message.schemas.ts`, `message.controller.ts`, `message.service.ts`, `message.repository.ts`):
  - In `MessageService.sendMessage`: check `personalSpamSuspendedChecker(mailbox.tenantId)` after `assertMailboxActive` and `BR-19` domain verification and **before** content checks, draft lookup, and `dailySendLimiter.reserve(...)` → throws `403 PERSONAL_SPAM_SUSPENDED` (zero quota consumed).
  - Add `POST /api/v1/mail/messages/:id/report`:
    - Guards: `requireAuth`, `requireStatus("read-only")`, `requireRole("mail.own")`, `rateLimitByUser(15 * 60 * 1000, 10, "recipient-report")` (`429 RATE_LIMIT_EXCEEDED`), `validate({ params: messageIdParamSchema, body: reportMessageSchema })`.
    - Resolves caller's own mailbox via `findOwnMailboxForWebmail(ctx.actor.tenantId, ctx.actor.userId)`.
    - Fetches `mailServer.getMessage(ownAddress, params.id)` (`404 MESSAGE_NOT_FOUND` if missing).
    - Rejects own outbound folders (`sent`, `drafts`) with `422 VALIDATION_FAILED`.
    - Verifies `message.senderProvenance?.authenticatedMailReal === true` (`OQ-2b Option A`). Resolves `senderTenantId` server-side from `senderProvenance.senderTenantId` or normalized `message.from` against persisted `mailboxes` / `aliases` / `domains` (handling `personal.domain` → `personal_custom` temporary subdomains).
    - If not authenticated Mail Real, unresolved, or `senderTenantId === ctx.actor.tenantId` (`OQ-2c`), returns `202 Accepted { accepted: true }` without creating a report.
    - Otherwise computes `dedupeKey = sha256("recipient_report:" + ownMailbox.id + ":" + message.id)` and calls `recordAbuseReport({ tenantId: senderTenantId, source: "recipient_report", kind: body.kind, dedupeKey, details: { reportedVia: "mail_recipient", messageIdHash: sha256(message.id) } })`, returning `202 Accepted { accepted: true }`.

### 5.7 Billing & Send Intakes
- **Modify** `src/modules/billing/kashier-webhooks/kashier-webhook.jobs.ts`:
  - In `normalized.status === "failed"` (lines 2050–2069): track whether `upsertPayment` inserted a new `failed` row or transitioned from `pending` to `failed`; append `billing.payment_failed` to `outbox_events` in the same TX; count `payments WHERE tenant_id = ? AND status = 'failed' AND created_at >= windowStart` via parameterized `Prisma.sql` (works cleanly pre-`prisma generate`!); if `count >= abuse.payment_decline_threshold` (`5`), call `recordAbuseReportInTx(tx, { tenantId, source: "auto_detection", kind: "payment_abuse", details: { declinedCount, windowMinutes, latestInvoiceId: invoice.id } })`.
- **Modify** `src/modules/send/events/event.service.ts` & `event.repository.ts`:
  - Extend `ResultTxOps` with `recordComplaintAbuseReport(tenantId, meta)` calling `recordAbuseReportInTx(tx, { tenantId, source: "fbl_complaint", kind: "spam", details: { messageId, sendEventId } })` strictly when `result.type === "complained"`, inside the same TX after Step 3 `insertEvent` succeeds.

### 5.8 Composition Roots
- **Modify** `src/apps/api.ts`: construct `AbuseAdminService` with `recordAudit`, `findTenantNamesByIds`, `findTenantBasicInfoById`, and `findStaffSummariesByIds` from `src/modules/identity/index.ts`, and mount `createAdminAbuseRoutes(...)` on `staffRouter` at `/abuse-reports`.
- **Modify** `src/apps/wire-personal-deps.ts` & `src/apps/worker.ts`:
  - Wire `configurePersonalSpamSuspendedChecker` and `configureListSpamSuspendedPersonalTenants` in `wirePersonalDeps()` (shared by both `api.ts` and `worker.ts`).
  - Wire `PersonalAbuseDeps` (`getTenantKind`, `countOpenAbuseReports`, `getSetting`) into `registerPersonalEventListeners(...)` in `worker.ts`.
  - Register `identity`'s `platform.abuse_report_actioned` critical listener in `worker.ts`.

---

## 6. Integrations and Dependencies (Module Boundary Graph — Zero Cycles)

```mermaid
flowchart TD
  API["src/apps/api.ts (Composition Root)"] --> AbuseRoutes["platform/abuse/abuse.routes.ts"]
  API --> IdentityIdx["identity/index.ts (recordAudit, findTenantNamesByIds, findStaffSummariesByIds)"]
  Worker["src/apps/worker.ts (Composition Root)"] --> IdentityEv["identity/identity.events.ts"]
  Worker --> PersonalEv["personal/personal.events.ts"]
  Worker --> MailEv["mail/mail.events.ts"]
  Worker --> PlatformEv["platform/platform.events.ts"]

  Send["send/events/event.service.ts"] -->|recordAbuseReportInTx| PlatformIdx["platform/index.ts"]
  MailMsg["mail/messages/message.service.ts"] -->|recordAbuseReport| PlatformIdx
  Billing["billing/kashier-webhooks"] -->|recordAbuseReportInTx| PlatformIdx
  IdentityGuard["identity/auth (signup-guard + auth.repo)"] -->|recordAbuseReport| PlatformIdx
  PersonalEv -->|countOpenAbuseReports, getSetting| PlatformIdx

  PlatformIdx -.->|"outbox: platform.abuse_report_created"| PersonalEv
  PlatformIdx -.->|"outbox: platform.abuse_report_dismissed"| PersonalEv
  PlatformIdx -.->|"outbox: platform.abuse_report_actioned"| IdentityEv
  PersonalEv -.->|"outbox: personal.spam_suspension_changed"| MailEv
  IdentityEv -->|changeStatus to blocked| OutboxStatus["outbox: identity.tenant_status_changed"]
  OutboxStatus -.-> PlatformEv
  PlatformEv -->|raiseTeamAlert account_blocked| TeamAlerts["platform/alerts"]
  OutboxStatus -.-> MailEv
  MailEv -->|enqueueApplyAccountStateJob| MailServer["integrations/mail-server (composed state)"]
```

- **Direction rule (`Architecture §5`):** `send`, `mail`, `billing`, `identity`, and `personal` call downward into `platform/index.ts`. `platform` imports **zero** higher modules; upward notifications travel strictly through the transactional outbox. `mail` never imports `personal` (receives checkers via `wire-personal-deps.ts` DI).
- **Zero cycles:** `platform/abuse/abuse.routes.ts` is mounted directly in `src/apps/api.ts` (never re-exported from `platform/index.ts`). `npm run check:circular` stays at **`0` cycles**.

---

## 7. Database and Prisma Schema Changes (Stage 2 Prepared Only)

### 7.1 Final `abuse_reports` Column, Generated Column, Constraint & Index Specification (Ready for `OQ-7b` Architectural Sign-Off)

> **Schema Lessons Deviations (documented in `prisma/README.md`):** Compared to `Mail_Real_Schema_Lessons` (7 columns, `tenant_id NOT NULL`), this table makes `tenant_id` nullable (`OQ-3B`), adds 5 operational columns (`handled_at`, `note`, `ip_hash`, `dedupe_key`, `details`, `OQ-7b`), and adds 1 `VIRTUAL` generated column (`open_auto_key`, `OQ-8b Option 1`).

| # | Column | SQL Type | Nullability | Default / Generated | Purpose |
|---|---|---|---|---|---|
| 1 | `id` | `CHAR(36)` | `NOT NULL` | PK (UUID) | Report primary key |
| 2 | `tenant_id` | `CHAR(36)` | `NULL` | `FK -> tenants(id) ON DELETE RESTRICT ON UPDATE RESTRICT` | Target tenant (`NULL` iff `auto_detection` + `fraud_signup`) |
| 3 | `source` | `ENUM('recipient_report','fbl_complaint','auto_detection','staff')` | `NOT NULL` | — | Report intake channel |
| 4 | `kind` | `ENUM('spam','phishing','fraud_signup','payment_abuse')` | `NOT NULL` | — | Abuse/fraud classification |
| 5 | `status` | `ENUM('open','actioned','dismissed')` | `NOT NULL` | `'open'` | Review workflow state |
| 6 | `handled_by` | `CHAR(36)` | `NULL` | `FK -> staff_users(id) ON DELETE RESTRICT ON UPDATE RESTRICT` | Staff actor who dismissed/actioned |
| 7 | `handled_at` | `DATETIME(3)` | `NULL` | — | UTC decision timestamp |
| 8 | `note` | `VARCHAR(500)` | `NULL` | — | Optional staff note/reason (also recorded in `audit_log.after`) |
| 9 | `ip_hash` | `CHAR(64)` | `NULL` | — | Keyed HMAC-SHA256 hex digest of source IP for `fraud_signup` (non-PII, `BR-26`) |
| 10 | `dedupe_key` | `CHAR(64)` | `NULL` | `UNIQUE` (`abuse_reports_dedupe_key_uq`) | SHA-256 hex key for idempotent `recipient_report` (`recipient_report:<mailboxId>:<messageId>`) |
| 11 | `details` | `JSON` | `NULL` | — | Strictly non-PII structured metadata (internal IDs, counts, window minutes, product codes, action) |
| 12 | `created_at` | `DATETIME(3)` | `NOT NULL` | `CURRENT_TIMESTAMP(3)` | Report creation timestamp |
| 13 | `open_auto_key` | `VARCHAR(128)` | `NULL` | `GENERATED ALWAYS AS (IF(status = 'open' AND source = 'auto_detection', CONCAT(kind, ':', COALESCE(tenant_id, ip_hash)), NULL)) VIRTUAL` + `UNIQUE` (`abuse_reports_open_auto_uq`) | Strict DB-enforced dedupe for open `auto_detection` reports (`fraud_signup:<64-hex>` = 77 chars; `payment_abuse:<36-uuid>` = 50 chars). **NEVER written by app code.** |

- **Hand-written MySQL CHECK Constraints:**
  1. `abuse_reports_handled_status_chk`:
     `((status = 'open' AND handled_by IS NULL AND handled_at IS NULL) OR (status IN ('actioned', 'dismissed') AND handled_by IS NOT NULL AND handled_at IS NOT NULL))`
  2. `abuse_reports_tenant_required_chk`:
     `((source = 'auto_detection' AND kind = 'fraud_signup' AND tenant_id IS NULL AND ip_hash IS NOT NULL) OR (NOT (source = 'auto_detection' AND kind = 'fraud_signup') AND tenant_id IS NOT NULL))`
  3. `abuse_reports_source_kind_chk`:
     `((source = 'fbl_complaint' AND kind = 'spam') OR (source = 'recipient_report' AND kind IN ('spam', 'phishing')) OR (source = 'auto_detection' AND kind IN ('fraud_signup', 'payment_abuse')) OR (source = 'staff'))`
- **Indexes:**
  - `PRIMARY KEY (id)`
  - `UNIQUE INDEX abuse_reports_dedupe_key_uq (dedupe_key)`
  - `UNIQUE INDEX abuse_reports_open_auto_uq (open_auto_key)`
  - `INDEX abuse_reports_tenant_kind_status_created_idx (tenant_id, kind, status, created_at)`
  - `INDEX abuse_reports_tenant_source_kind_status_idx (tenant_id, source, kind, status)`
  - `INDEX abuse_reports_status_created_id_idx (status, created_at, id)`
  - `INDEX abuse_reports_source_kind_status_created_idx (source, kind, status, created_at, id)`
  - `INDEX abuse_reports_ip_hash_kind_status_idx (ip_hash, kind, status)`
  - `INDEX abuse_reports_created_id_idx (created_at, id)`
  - `INDEX abuse_reports_handled_by_idx (handled_by)`

### 7.2 `prisma/schema/billing.prisma` — `payments.created_at` (Safe 3-Step Additive Backfill, `OQ-4A`)
```sql
ALTER TABLE `payments` ADD COLUMN `created_at` DATETIME(3) NULL;

UPDATE `payments` p
INNER JOIN `invoices` i ON i.`id` = p.`invoice_id`
SET p.`created_at` = COALESCE(p.`paid_at`, i.`created_at`);

ALTER TABLE `payments`
  MODIFY COLUMN `created_at` DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
  ADD INDEX `payments_tenant_status_created_idx` (`tenant_id`, `status`, `created_at`);
```
- Prevents pre-migration historical failed payments from all receiving the migration timestamp and falsely triggering `payment_abuse` in the first 60 minutes post-deploy.
- Stage 2 prepares ONLY schema/migration/seed source files; `prisma migrate deploy`, `prisma generate`, and `npm run db:seed` remain strictly forbidden until a separately approved Pre-PR Verification Gate.

---

## 8. API Endpoints and Validation Changes

### 8.1 Admin Abuse Queue & Decisions (`/admin/v1/abuse-reports*`)

| Method | Full Mounted Path | Guards | Allowed Staff Roles (`OQ-6B`) | Purpose |
|---|---|---|---|---|
| `GET` | `/admin/v1/abuse-reports` | `requireStaff`, `requireStaffCan("abuse.read")` | `super_admin`, `deliverability`, `support` | List reports filtered by `status`, `source`, `kind`, `tenantId`, `hasTenant`; cursor-paginated, newest first (`createdAt DESC, id DESC`). |
| `GET` | `/admin/v1/abuse-reports/:id` | `requireStaff`, `requireStaffCan("abuse.read")` | `super_admin`, `deliverability`, `support` | Retrieve one report by UUID with hydrated `tenant` (`null` if unassociated) and `handler` summaries. |
| `POST` | `/admin/v1/abuse-reports` | `requireStaff`, `requireStaffCan("abuse.report")` | `super_admin`, `deliverability`, `support` | Staff files a report (`source = "staff"`, `status = "open"`). Writes `audit_log` (`platform.abuse_report_created`). |
| `POST` | `/admin/v1/abuse-reports/:id/dismiss` | `requireStaff`, `requireStaffCan("abuse.manage")` | `super_admin`, `deliverability` | Dismisses an `open` report (`status = "dismissed"`, `handledBy`, `handledAt`, optional `note`). Works for `tenantId = null`. Writes `audit_log` + emits `platform.abuse_report_dismissed`. |
| `POST` | `/admin/v1/abuse-reports/:id/act` | `requireStaff`, `requireStaffCan("abuse.manage")` | `super_admin`, `deliverability` | Acts on an `open` report (`action: "block"`, optional `reason`). Refuses `tenantId = null` with `409 ABUSE_REPORT_NO_TENANT`. Sets `actioned`, writes `audit_log` + emits `platform.abuse_report_actioned`. |

- **Validation (`.strict()`):**
  - `GET /admin/v1/abuse-reports`: `status?`, `source?`, `kind?`, `tenantId?` (UUID), `hasTenant?` (`"true" | "false"`), `limit?` (`1..100`, default `20`), `cursor?` (base64url `{ c: ISO8601, i: uuid }`). Rejects `tenantId` + `hasTenant=false` with `422 VALIDATION_FAILED`.
  - `POST /admin/v1/abuse-reports`: `{ tenantId: uuid, kind: "spam" | "phishing" | "fraud_signup" | "payment_abuse", reason?: trimmed string 1..500 }`.
  - `POST /admin/v1/abuse-reports/:id/dismiss`: `{ reason?: trimmed string 1..500 }`.
  - `POST /admin/v1/abuse-reports/:id/act`: `{ action: "block", reason?: trimmed string 1..500 }`.

### 8.2 Recipient Abuse Report Endpoint (`POST /api/v1/mail/messages/:id/report`, `OQ-2B`)
- **Webmail UI Boundary:** Backend endpoint only; no Webmail UI is built in this task. Depends on `feat/mail-webmail-messages` merging to `origin/main` first (`OQ-2c`).
- **Guards:** `requireAuth`, `requireStatus("read-only")`, `requireRole("mail.own")`, `rateLimitByUser(15 * 60 * 1000, 10, "recipient-report")` (`429 RATE_LIMIT_EXCEEDED`), `validate({ params: messageIdParamSchema, body: reportMessageSchema })`.
- **Body (`.strict()`):** `{ kind: "spam" | "phishing" }` (any other kind or unknown field → `422 VALIDATION_FAILED`).
- **Execution:**
  1. Resolve caller's own mailbox strictly from `(ctx.actor.tenantId, ctx.actor.userId)` via `findOwnMailboxForWebmail` (`404 MAILBOX_NOT_FOUND` if missing).
  2. Fetch `message = await mailServer.getMessage(ownAddress, params.id)` (`404 MESSAGE_NOT_FOUND` if missing from caller's mailbox).
  3. Reject own outbound folders (`sent`, `drafts`) with `422 VALIDATION_FAILED`.
  4. Verify `message.senderProvenance?.authenticatedMailReal === true` (`OQ-2b Option A`). Resolve `senderTenantId` server-side from `senderProvenance.senderTenantId` or normalized `message.from` against persisted `mailboxes` / `aliases` / `domains` (handling `personal.domain` → `personal_custom` temporary subdomains).
  5. If not authenticated Mail Real, unresolved, or `senderTenantId === ctx.actor.tenantId` (`OQ-2c`), return `202 Accepted { accepted: true }` with zero report created.
  6. Compute `dedupeKey = sha256("recipient_report:" + ownMailbox.id + ":" + message.id)` and call `recordAbuseReport({ tenantId: senderTenantId, source: "recipient_report", kind: body.kind, dedupeKey, details: { reportedVia: "mail_recipient", messageIdHash: sha256(message.id) } })`. Duplicate calls hit `UNIQUE(dedupe_key)` and return `202 Accepted { accepted: true }`.
- **Success (`202 Accepted`):** `{ "accepted": true }` (zero sender tenant/report metadata leaked).
- **Errors:** `401 UNAUTHORIZED`, `403 FORBIDDEN` / `ACCOUNT_BLOCKED` / `ACCOUNT_SUSPENDED` / `ACCOUNT_CANCELLED` / `ACCOUNT_DELETED`, `404 MAILBOX_NOT_FOUND` / `MESSAGE_NOT_FOUND`, `422 VALIDATION_FAILED`, `429 RATE_LIMIT_EXCEEDED`.

---

## 9. Authentication, Authorization, Security, and Tenant Isolation

- **Admin Queue Isolation:** Customer routes never expose `abuse_reports`. `/admin/v1/abuse-reports*` enforces `requireStaff` (`401` missing/invalid token, `403` customer token / disabled staff / `STAFF_PASSWORD_CHANGE_REQUIRED`) + `requireStaffCan("abuse.read" | "abuse.report" | "abuse.manage")`. `finance` and `sales` receive `403`.
- **Recipient Endpoint Isolation:** Zero caller-supplied `tenantId`, `mailboxId`, or `senderEmail`. Message access is strictly bound to caller's own mailbox; `senderProvenance.authenticatedMailReal` blocks header-`From` spoofing; uniform `202 { accepted: true }` prevents cross-tenant existence probing.
- **Tenant Scoping:** `AbuseReport` is NOT in `PLATFORM_GLOBAL_MODELS` (`src/core/db/tenant-scope.ts`); admin/system repositories use plain `db` with explicit predicates.
- **No Actor/Source Spoofing:** `handledBy` and `actorStaffId` always derive from `ctx.actor.staffId`; `POST /admin/v1/abuse-reports` hardcodes `source = "staff"`.
- **Audit Trail (`FR-ADM-02`, `BR-21`):** Every staff create, dismiss, and act writes `audit_log` atomically with `actorStaffId`, `tenantId` (`null` for `fraud_signup`), `before`, and `after`.
- **PII Hygiene (`BR-26`):** `ip_hash` stores keyed HMAC-SHA256 hex digest (never raw IP); `details`, logs, and outbox payloads contain only IDs, enums, hashes, and counts.

---

## 10. Concurrency Risks, Invariants, Locking (`L1` → `L8`), Constraints, and Retry Strategy

| Shared Resource & Invariant | Possible Race Condition | Locking & DB Constraint Strategy | Deadlock / Retry & Idempotency |
|---|---|---|---|
| **Single decision on `abuse_reports`:** Only an `open` report may transition to `dismissed` or `actioned`, at most once. | Two staff click `dismiss` and `act` simultaneously. | Inside `db.$transaction`: `SELECT ... FROM abuse_reports WHERE id = ? FOR UPDATE`, verify `status === 'open'` (`409 ABUSE_REPORT_ALREADY_HANDLED`), verify `tenant_id IS NOT NULL` for `block` (`409 ABUSE_REPORT_NO_TENANT`), conditional `UPDATE ... WHERE id = ? AND status = 'open'` asserting `affectedRows === 1`, plus `audit_log` + `outbox_events` in the same TX. Guarded by `abuse_reports_handled_status_chk`. | Single-row PK lock (outside `L1–L8`) → deadlock-free; second caller receives deterministic `409`. |
| **Send FBL complaint atomicity & dedupe (`OQ-1A`):** Exactly one `abuse_reports` row per unique `send_events(complained)` row. | Duplicate MTA delivery result or BullMQ retry after partial failure / deadlock. | Executes inside `DeliveryResultService.applyInTransaction` AFTER Step 3 `insertEvent` (`UNIQUE(message_id, dedupe_key)`). Duplicate results hit `DuplicateResultSignal` and roll back before `recordAbuseReportInTx`; any post-Step-3 error rolls back both `send_events` and `abuse_reports`. | Strictly atomic & retry-safe via `send_events` unique gate + `withDeadlockRetry`. |
| **Strict auto-detection deduplication (`OQ-8b Option 1`):** At most one `open` `auto_detection` report per `(kind, COALESCE(tenant_id, ip_hash))`. | Two concurrent blocked signups or failed webhooks cross threshold simultaneously. | `VIRTUAL` generated column `open_auto_key` + `UNIQUE INDEX abuse_reports_open_auto_uq` + `abuse_reports_tenant_required_chk` (guaranteeing non-null key). Second concurrent `INSERT` catches `P2002`/`1062` specifically on `abuse_reports_open_auto_uq` and returns `{ created: false }` without emitting an outbox event. | 100% race-free at MySQL engine level; unrelated DB errors still propagate. |
| **Recipient report idempotency (`OQ-2B`):** Reporting the same message twice from the same mailbox creates at most one row. | Recipient double-clicks Report concurrently. | Deterministic `dedupe_key = sha256("recipient_report:" + mailboxId + ":" + messageId)` + `UNIQUE INDEX abuse_reports_dedupe_key_uq`. Second concurrent `INSERT` catches `P2002`/`1062` on `abuse_reports_dedupe_key_uq` → `{ created: false }` → `202 Accepted`. | Strictly DB-enforced; zero duplicate rows or outbox events. |
| **Personal `spam_suspended_at` & MailServer composition (`FR-PER-20`, `OQ-5B`):** Set once at `>= 3` open spam reports; cleared iff `0` open spam reports remain; never overrides independent `tenants.status` restrictions. | Concurrent `created` vs `dismissed`, or billing reactivation while spam-suspended, or dismiss after admin block, or MailServer push failure. | Both `personal` handlers run in `db.$transaction`: lock `personal_accounts` row (`FOR UPDATE`) FIRST, re-check `countOpenAbuseReports(tx, tenantId, "spam")`, apply conditional `UPDATE`, write `personal.spam_suspension_changed` in the same TX. Coalesced `mail.apply-account-state` re-reads BOTH fresh `tenants.status` AND fresh `isPersonalSpamSuspended(tenantId)` and pushes `resolveEffectiveMailAccountState(...)`. | Single-row PK lock serializes `created`/`dismissed`; critical outbox listener + BullMQ retries + hourly drift reconciler guarantee convergence without weakening independent restrictions. |
| **Tenant blocking (`§25`):** `platform.abuse_report_actioned` sets `tenants.status = 'blocked'` idempotently. | Outbox relay delivers `platform.abuse_report_actioned` twice. | `identity`'s critical listener runs `db.$transaction(tx => changeStatus(tx, { tenantId, to: "blocked", ... }))`. Already-`blocked` → `noop`; `deleted` → `refused` (logged, no retry loop). | 100% idempotent; `team_alerts.dedupe_key` adds DB-level alert dedupe. |

- **InnoDB Lock Order (`L1` → `L8`):** No transaction acquires locks across `L1 domains`–`L8 mailbox_filters_state`; every lock is a single-table PK lock (`abuse_reports`, `personal_accounts`, or `tenants`).

---

## 11. Error Handling, Logging, and Background-Job Behavior

- **Error Codes (all registered in `error-codes.ts`, `messages.ar.ts`, `messages.en.ts`):**
  - `404`: `ABUSE_REPORT_NOT_FOUND`, `NOT_FOUND`, `MAILBOX_NOT_FOUND`, `MESSAGE_NOT_FOUND`.
  - `409`: `ABUSE_REPORT_ALREADY_HANDLED`, `ABUSE_REPORT_NO_TENANT`, `MAILBOX_NOT_ACTIVE`, `DOMAIN_NOT_VERIFIED`.
  - `403`: `PERSONAL_SPAM_SUSPENDED`, `ACCOUNT_BLOCKED`, `ACCOUNT_SUSPENDED`, `ACCOUNT_CANCELLED`, `ACCOUNT_DELETED`, `FORBIDDEN`, `STAFF_PASSWORD_CHANGE_REQUIRED`.
  - `422`: `VALIDATION_FAILED`.
  - `429`: `RATE_LIMIT_EXCEEDED`.
- **MailServer Sync Failure, Retry & Reconciliation (`OQ-5B`):**
  1. Outbox event `personal.spam_suspension_changed` commits atomically with `personal_accounts.spam_suspended_at`; failed enqueue keeps row unpublished for outbox relay retry.
  2. `handleApplyAccountStateJob` throws on MailServer error → BullMQ exponential backoff retries (5 attempts on `QUEUE_NAMES.PROVISIONING`), re-reading fresh DB state every attempt.
  3. Hourly `processMailReconcileDomainRoutingJob` runs `reconcilePersonalSpamSuspendedMailState`, comparing `mailServer.getAccountState(tenantId)` against `resolveEffectiveMailAccountState(...)` and re-enqueuing `mail.apply-account-state` on drift.
- **Non-Blocking Signup Auto-Detection:** `evaluateFraudSignupAbuseForIp` wraps DB count & `recordAbuseReport` in `try/catch` + `logger.warn` so abuse telemetry failures never alter the `400`/`409`/`429`/`403` signup refusal response.

---

## 12. Automated Testing Strategy

### 12.1 Offline Jest Suites (Executed in Stage 2)
1. **`src/modules/platform/abuse/abuse.service.test.ts`:**
   - All 4 sources & allowed kinds (`fbl_complaint`/`spam`, `recipient_report`/`spam` & `phishing`, `auto_detection`/`fraud_signup` with `tenantId: null` + `ipHash`, `auto_detection`/`payment_abuse`, `staff`/all kinds) insert `abuse_reports` + `platform.abuse_report_created` atomically.
   - Rejects invalid `(source, kind)` pairings, rejects `tenantId: null` for non-`fraud_signup`, rejects `ipHash: null` for `fraud_signup`.
   - Strict DB dedupe: simulated `P2002`/`1062` on `abuse_reports_open_auto_uq` and `abuse_reports_dedupe_key_uq` return `{ created: false }` with zero outbox event; unrelated `P2002`/DB errors propagate.
   - Admin list filters (`status`, `source`, `kind`, `tenantId`, `hasTenant=true|false`), newest-first order, composite cursor pagination, malformed cursor `422`, tenant/staff hydration (`hasTenant: false`, `tenant: null`).
   - `dismiss` (tenant-linked & `tenantId = null`), `act(block)` (tenant-linked succeeds; `tenantId = null` → `409 ABUSE_REPORT_NO_TENANT`), non-open refusal (`409 ABUSE_REPORT_ALREADY_HANDLED`), atomic `audit_log` rows, and simultaneous `dismiss` vs `act` concurrency race test.
2. **`src/modules/platform/abuse/abuse.routes.test.ts`:**
   - `401` unauthenticated, `403` customer token (tenant isolation), `403` for `finance` & `sales` on all routes, `403` for `support` on `/dismiss` & `/act` vs `200`/`201` on `GET` & `POST /abuse-reports`, `200`/`201` for `super_admin` & `deliverability` on all routes (`OQ-6B`), `.strict()` `422` checks (including conflicting `tenantId` + `hasTenant=false`).
3. **`src/modules/mail/messages/message.report.test.ts` & `message.service.test.ts`:**
   - Authenticated recipient reports received Mail Real message (`senderProvenance.authenticatedMailReal = true`) as `spam` or `phishing` → `202 { accepted: true }` + `recordAbuseReport` called with server-derived `senderTenantId` and deterministic `dedupeKey`.
   - Unsupported kind (`fraud_signup`, `payment_abuse`) or unknown body fields (`tenantId`, `senderEmail`) → `422 VALIDATION_FAILED`.
   - Foreign/nonexistent message → `404 MESSAGE_NOT_FOUND`; own `sent`/`drafts` message → `422`.
   - External/unauthenticated (`authenticatedMailReal !== true`), same-tenant (`senderTenantId === actor.tenantId`), and repeated reports of the same message → all return identical `202 { accepted: true }` with zero leakage and zero duplicate reports.
   - Per-user rate limit (`10` / `15` min) → 11th request returns `429 RATE_LIMIT_EXCEEDED`.
   - Webmail `sendMessage` returns `403 PERSONAL_SPAM_SUSPENDED` **before** `dailySendLimiter.reserve` when `isPersonalSpamSuspended(tenantId) === true` (zero quota consumed), while `listMessages`, `getMessage`, and `POST /messages/:id/report` continue working.
4. **`src/modules/personal/personal.events.test.ts` & `src/modules/mail/mail.jobs.test.ts` (`FR-PER-20` & `OQ-5B`):**
   - Personal tenant reaches `3` open spam reports → sets `spam_suspended_at` once + emits `personal.spam_suspension_changed(suspended: true)` → `mail.apply-account-state` pushes `{ incoming: "accept", sending: "off" }`; `tenants.status` stays `active`.
   - Subsequent spam report preserves existing `spam_suspended_at`; converted `business` tenant ignored.
   - Dismissing 1 of 3 open spam reports (2 remain) keeps `spam_suspended_at` and `sending: "off"`.
   - Dismissing final open spam report (`0` remain) clears `spam_suspended_at` + emits `personal.spam_suspension_changed(suspended: false)` → `mail.apply-account-state` restores `{ incoming: "accept", sending: "on" }` when `tenants.status` is `active`/`trial`/`past_due`.
   - Restriction composition: (a) spam-suspended + `blocked`/`suspended`/`restricted` tenant has last spam report dismissed → `sending` STAYS `"off"` and `incoming` stays restricted; (b) `past_due` + spam-suspended tenant pays (`-> active`) → `sending` STAYS `"off"`; (c) hourly drift reconciler re-enqueues drifted accounts.
   - Running `personal` event handlers twice produces identical state; `actioned` report keeps `spam_suspended_at`.
5. **`src/modules/identity/identity.events.test.ts`:**
   - `platform.abuse_report_actioned` (`block`) → `changeStatus(..., to: "blocked")` → `identity.tenant_status_changed` → `handleTenantStatusChangedForTeamAlert` (`FR-ADM-04` `account_blocked` alert) + next customer request through `requireStatus` returns `403 ACCOUNT_BLOCKED`.
   - Duplicate event delivery is a `noop`; `deleted` tenant refused cleanly without throwing.
6. **Intake & Final-Purge Tests:**
   - `src/modules/send/events/event.service.test.ts`: `complained` creates one `fbl_complaint`/`spam` report atomically; duplicate delivery result (`UNIQUE(message_id, dedupe_key)`) creates zero second report; DB error rolls back both.
   - `src/modules/identity/auth/signup-guard.service.test.ts` & `auth.service.test.ts`: repeated `blocked_ip_limit`/`blocked_captcha`/`blocked_cap`/`blocked_duplicate` reaching `5` in `60m` create `auto_detection`/`fraud_signup` (`tenantId: null`, `ipHash`); `failed_otp` does NOT count (`OQ-3b Option A`).
   - `src/modules/billing/kashier-webhooks/kashier-webhook.jobs.test.ts`: repeated `FAILURE` webhooks reaching `5` in `60m` create `auto_detection`/`payment_abuse`; replayed `FAILURE` webhook does NOT inflate count; `succeeded`/`pending` rows do NOT count.
   - `src/apps/wire-retention-deps.final-purge.test.ts`: verifies `purgeTenantPlatformRowsForFinalPurgeInTx` deletes `abuse_reports` before `DELETE FROM tenants`.
   - `setting.schemas.test.ts`, `permissions.test.ts`, and `fake.mail-server.*.test.ts` regression run.

### 12.2 Stage 2 Permitted Checks vs. Pre-PR Verification Gate
- **Executed in Stage 2 (expected 100% green thanks to `Prisma.sql` + standalone union types):**
  - `npx prisma validate`
  - `npm run check:circular` (`0` cycles)
  - `npm run typecheck`
  - `npm run build`
  - `npm run lint`
  - All targeted Jest unit/route/service/regression suites
- **Deferred to Separately Approved Pre-PR Verification Gate:**
  - `prisma migrate deploy` (including 3-step `payments.created_at` backfill)
  - `prisma generate`
  - `npm run db:seed` (or scoped `abuse.*` setting seed)
  - Real MySQL/Redis integration tests verifying MySQL CHECK constraints, `VIRTUAL` generated column `open_auto_key` concurrent `1062` collision, `RESTRICT` FKs + 5-year final purge, and live InnoDB `FOR UPDATE` locks.

---

## 13. Documentation Deliverables (Stage 2)

1. `AGENT/features/abuse-reports/IMPLEMENTATION_REPORT.md` (all required sections + 4 mandatory history sections).
2. `AGENT/PR/abuse-reports.md` (10-section PR description, no link to `IMPLEMENTATION_PLAN.md`).
3. `AGENT/features/abuse-reports/HANDOFF.md` (12-section handoff).
4. `AGENT/api/testing/abuse-reports-api.md` (Admin + Recipient HTTP contracts).
5. `AGENT/project-context/` updates (`MODULE_DEPENDENCIES.md`, `BACKGROUND_JOBS_AND_EVENTS.md`, `API_ARCHITECTURE.md`, `DATABASE_ARCHITECTURE.md`).
6. `docs/postman/Mail-Real all team.postman.json` (minimal targeted updates for the 5 Admin routes + 1 Recipient route, preserving all existing team work, validated as valid JSON).

---

## 14. Implementation Order and Dependencies (Stage 2 — After Explicit Approval & Prerequisites)

0. **Pre-Stage-2 Gates:** (a) Receive final architectural sign-off on §7.1 `abuse_reports` columns/constraints (`OQ-7b`), (b) confirm `feat/mail-webmail-messages` is merged into `origin/main` (`OQ-2c`), (c) receive explicit Stage 1 approval and exact Stage 2 branch name.
1. **Branch creation:** `git fetch origin main` → `git checkout -b <exact-branch-name> origin/main` (preserving unrelated work/stashes).
2. **Database & Seed preparation:** Update `prisma/schema/{platform,identity,billing}.prisma`, create migration SQL (including 3-step `payments.created_at` backfill), update `prisma/README.md`, `prisma/seed/platform.seed.ts`, and `setting.schemas.ts`.
3. **Core contracts:** Update `src/core/events/events.ts`, `src/core/auth/permissions.ts`, and `src/core/errors/{error-codes,messages.ar,messages.en}.ts`.
4. **Platform abuse module & final purge:** Implement `src/modules/platform/abuse/*` (using parameterized `Prisma.sql` + standalone union types), update `src/modules/platform/final-purge.repository.ts`, and export intake/count/hash primitives from `src/modules/platform/index.ts`.
5. **Identity & Personal event handlers:** Implement `identity` `platform.abuse_report_actioned` listener + `findStaffSummariesByIds`, and `personal` `platform.abuse_report_created` / `platform.abuse_report_dismissed` listeners + `isPersonalSpamSuspended`.
6. **Mail integration & Recipient endpoint (`OQ-5B` + `OQ-2B`):** Extend `MailMessage` (`senderProvenance`) & `MailServer` (`getAccountState?`) + `FakeMailServer`; implement composed `resolveEffectiveMailAccountState`, coalesced `enqueueApplyAccountStateJob`, `personal.spam_suspension_changed` critical listener, hourly drift reconciler, webmail pre-send guard (`403 PERSONAL_SPAM_SUSPENDED`), and `POST /api/v1/mail/messages/:id/report`.
7. **Intakes (`OQ-1A`, `OQ-3B`/`3b`, `OQ-4A`):** Wire `fbl_complaint` in `send/events/event.service.ts`, centralized `fraud_signup` across `SignupGuardRepository` + `AuthRepository`, and `payment_abuse` in `billing/kashier-webhooks`.
8. **Composition roots:** Wire `src/apps/api.ts`, `src/apps/wire-personal-deps.ts`, and `src/apps/worker.ts`.
9. **Tests & Verification:** Add/run all Jest suites + permitted Stage 2 checks (`prisma validate`, `check:circular`, `typecheck`, `build`, `lint`).
10. **Documentation & Postman:** Complete all Stage 2 docs + Postman JSON validation, update `HANDOFF.md`, and stop before any DB command, `prisma generate`, commit, or push.

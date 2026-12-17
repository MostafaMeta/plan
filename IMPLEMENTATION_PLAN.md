# Implementation Plan — Abuse & Fraud Reports (`abuse_reports`)

**Feature folder:** `AGENT/features/abuse-reports/`  
**Status:** Stage 1 (Rev 2) — Updated with Confirmed Decisions; Awaiting Final Confirmation of Remaining Open Items & Explicit Stage 1 Approval  
**Target Modules:** `src/modules/platform/` (`abuse_reports`), `src/modules/identity/` (event handler + `fraud_signup` auto-detection intake + public read helper), `src/modules/personal/` (event handlers for `FR-PER-20`), `src/modules/mail/` (recipient report HTTP endpoint + composed MailServer account-state & webmail send enforcement), `src/modules/billing/` (`payment_abuse` auto-detection intake + `payments.created_at`), and `src/modules/send/` (`fbl_complaint` intake inside `DeliveryResultService.applyInTransaction`).

---

## 1. Scope, Requirements, and Acceptance Criteria

### 1.1 Business Goal
Centralize spam complaints, recipient abuse reports, suspicious repeated sign-ups, repeated declined payments, and staff-filed abuse reports into one staff admin queue (`BRD §16 Abuse and fraud`, Screen `11.11`). Staff members review open reports to either **dismiss** them or **act** on them (blocking the account per `BRD §25` via `identity`, raising the `FR-ADM-04` team alert). Personal accounts that reach the configured spam-report threshold are automatically spam-suspended (`personal_accounts.spam_suspended_at`, `FR-PER-20`) with outbound sending paused through the MailServer integration while the report stays open for manual review; dismissing a Personal spam report clears `spam_suspended_at` (and re-evaluates composed MailServer sending state) only when no other open spam report remains for that tenant.

### 1.2 In-Scope Requirements
1. **Database schema & migration (Stage 2 prepared only):**
   - Create `abuse_reports` table in `prisma/schema/platform.prisma` with nullable `tenant_id` (OQ-3B), extended operational columns (`handled_at`, `note`, `ip_hash`, `dedupe_key`, `details` per OQ-7B pending final column confirmation), foreign keys (`ON DELETE RESTRICT ON UPDATE RESTRICT`), MySQL CHECK constraints, and query indexes.
   - Add `payments.created_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)` and index `(tenant_id, status, created_at)` in `prisma/schema/billing.prisma` (OQ-4A).
2. **Single platform report-creation API (`platform/index.ts`):** Export `recordAbuseReport` and `recordAbuseReportInTx` to create an `abuse_reports` row (`status = 'open'`) and emit transactional outbox event `platform.abuse_report_created` atomically in the same DB transaction (`Architecture §5, §13`).
3. **All 5 report intakes (`§16`, `FR-VWR-07`, `L-14`):**
   - `fbl_complaint` (`kind: spam`) — wired inside `DeliveryResultService.applyInTransaction` (`src/modules/send/events/event.service.ts`) calling `recordAbuseReportInTx(tx, ...)` atomically with `send_events` (OQ-1A).
   - `recipient_report` (`kind: spam | phishing`) — authenticated recipient HTTP endpoint (`POST /api/v1/mail/messages/:id/report`, OQ-2B) backed by the same platform intake API, resolving mailbox ownership and sender tenant strictly server-side from persisted message/mailbox/domain data (no caller-supplied `tenantId` or `senderEmail`, zero cross-tenant leakage).
   - `auto_detection` (`kind: fraud_signup`) — triggered on repeated blocked sign-ups in `signup_attempts` (`abuse.fraud_signup_threshold = 5` within `abuse.fraud_signup_window_minutes = 60`) with `tenant_id = NULL` (OQ-3B; never attributed to a tenant sharing the IP).
   - `auto_detection` (`kind: payment_abuse`) — triggered on repeated `status = 'failed'` payments in `payments` (`abuse.payment_decline_threshold = 5` within `abuse.payment_decline_window_minutes = 60`, using `payments.created_at`, OQ-4A).
   - `staff` (`kind: spam | phishing | fraud_signup | payment_abuse`) — staff member files a report via `POST /admin/v1/abuse-reports`.
4. **Personal automatic spam suspension (`FR-PER-20`, OQ-5B):**
   - When a Personal tenant reaches `abuse.personal_spam_threshold = 3` open `kind = 'spam'` reports, `personal` reacts post-commit via `platform.abuse_report_created`, sets `personal_accounts.spam_suspended_at = now` only if empty, and emits `personal.spam_suspension_changed` in the same TX.
   - `mail` reacts critically to `personal.spam_suspension_changed` by enqueuing `mail.apply-account-state`, which composes `tenants.status` AND `personal_accounts.spam_suspended_at` to pause outbound MailServer sending (`sending: "off"`) while preserving `incoming` behavior and never altering `tenants.status`. Outbound webmail sends (`POST /api/v1/mail/messages/send`) also check `isPersonalSpamSuspended(tenantId)`.
   - Dismissing a Personal spam report clears `spam_suspended_at` (and triggers composed MailServer resync) **only when 0 open `spam` reports remain** (`Requirement 6`), never re-enabling sending if an independent restriction (`blocked`, `suspended`, `restricted`, `cancelled`, `deleted`) still requires `sending: "off"`.
5. **Admin queue (`§16`, Screen `11.11`):**
   - Mounted under `/admin/v1/abuse-reports*` behind `requireStaff` and granular permissions (`abuse.read`, `abuse.report`, `abuse.manage` per OQ-6B).
   - List filtered by `status`, `source`, `kind`, `tenantId`, and unassociated (`hasTenant`), cursor-paginated, newest first (`created_at DESC, id DESC`). Clearly distinguishes `tenant_id = NULL` reports.
   - Detail endpoint returning a single report by `id`.
   - `platform` MUST NOT join `identity` tables in Prisma/SQL (`Architecture §5`); tenant/staff summaries are hydrated via DI at `src/apps/api.ts`.
6. **Staff decisions (`§16`, `§25`, `FR-ADM-02`, `BR-21`, OQ-7 Act Option A):**
   - Only `open` reports can be handled (`409 ABUSE_REPORT_ALREADY_HANDLED` otherwise; `404 ABUSE_REPORT_NOT_FOUND` if missing).
   - `POST /admin/v1/abuse-reports/:id/dismiss`: sets `status = 'dismissed'`, `handled_by = staffId`, `handled_at = now`, optional `note`, writes `audit_log` (`actor_staff_id`, `before`, `after`), and emits `platform.abuse_report_dismissed` in ONE TX. Works for both tenant-linked and `tenant_id = NULL` reports.
   - `POST /admin/v1/abuse-reports/:id/act`: accepts `{ action: "block", reason?: string }`; **refuses with `409 ABUSE_REPORT_NO_TENANT` when `tenant_id IS NULL`**; sets `status = 'actioned'`, `handled_by = staffId`, `handled_at = now`, optional `note`, writes `audit_log`, and emits `platform.abuse_report_actioned` in ONE TX.
   - `identity` handles `platform.abuse_report_actioned` critically via `changeStatus(tx, { tenantId, to: "blocked", ... })` (idempotent; triggers `403 ACCOUNT_BLOCKED`, mail/meeting stoppage, and `FR-ADM-04` team alert via `identity.tenant_status_changed`).
   - On `actioned`, Personal `spam_suspended_at` remains in place (`FR-PER-20`).
7. **Preserved existing responsibilities (untouched):**
   - `BR-18`: Permanent complaint suppressions in `send.suppressions`.
   - `FR-DLV-02`: Automatic Send pause at 5% bounces / 0.3% complaints in `src/modules/send/tiers/health.service.ts`.
8. **Team alert (`FR-ADM-04`):**
   - Raised automatically through existing `handleTenantStatusChangedForTeamAlert` (`src/modules/platform/platform.events.ts`) when `changeStatus(..., to: "blocked")` commits and relays `identity.tenant_status_changed`.
9. **Automated Jest coverage:** Full unit, route, event-idempotency, concurrency, MailServer restriction-composition, recipient-report anti-leakage/dedupe, tenant-isolation, and intake test suites.

### 1.3 Acceptance Criteria
1. A Send complaint (`fbl_complaint`/`spam`), a recipient report (`recipient_report`/`spam` or `phishing` via the recipient HTTP endpoint), repeated blocked sign-ups (`auto_detection`/`fraud_signup` with `tenant_id = NULL`), and repeated declined payments (`auto_detection`/`payment_abuse`) each appear in the admin queue with the right `source` and `kind`.
2. A Personal tenant reported as a spammer up to `abuse.personal_spam_threshold` (`3`) gets `personal_accounts.spam_suspended_at` at once and has outbound MailServer/webmail sending stopped (while incoming mail continues and `tenants.status` stays unchanged); dismissing open spam reports clears `spam_suspended_at` and restores sending ONLY when 0 open spam reports remain AND no other tenant restriction requires sending to stay off.
3. Acting on a tenant-linked report with `block` sets `tenants.status = 'blocked'`, the account's next request gets `403 ACCOUNT_BLOCKED` ("contact support"), and the `FR-ADM-04` team alert is raised; attempting `block` on a `tenant_id = NULL` report is refused cleanly (`409 ABUSE_REPORT_NO_TENANT`).
4. Every staff report creation, dismiss, and action writes an `audit_log` row with `actor_staff_id`, `before`, and `after`.

---

## 2. Review Findings & Relevant BRD / Schema Lesson References

### 2.1 Verified Repository & Continuity Findings
1. **Git & Branch State (Re-verified 2026-12-17):**
   - Active local branch in the workspace is currently `feat/mail-webmail-messages` (HEAD `111495a`, containing commit `7b6bb5b feat(mail): implement own-mailbox webmail messages API and FakeMailServer support`).
   - Verified via `git ls-tree origin/main src/modules/mail/`: **`src/modules/mail/messages/` does NOT exist on `origin/main` yet** — it exists on `feat/mail-webmail-messages`.
   - Unrelated tracked modification (`M docs/postman/Mail-Real all team.postman.json`) and 11 existing stashes remain untouched.
   - **Implication for Stage 2:** Because the recipient report endpoint (`POST /api/v1/mail/messages/:id/report`, OQ-2B) builds on `MailServer.getMessage(mailbox, messageId)` and `MessageRepository.findOwnMailboxForWebmail` introduced in `feat/mail-webmail-messages`, either `feat/mail-webmail-messages` must merge into `origin/main` before Stage 2 branches from `origin/main`, OR the minimal `MailServer.getMessage` contract + own-mailbox lookup must be included/rebased (flagged explicitly in Section 9 & 14).
2. **Send FBL Complaint Path (`src/modules/send/events/event.service.ts`, `event.repository.ts`):**
   - `DeliveryResultService.apply` executes `applyInTransaction(ops, result, createdAt)` inside `withDeadlockRetry(..., 3, isRetryableResultTxError)`.
   - Exact transaction sequence: (1) `lockMessage` (`SELECT ... FROM send_messages ... FOR UPDATE`), (2) status & recipient checks, (3) `insertEvent` (`INSERT INTO send_events` guarded by `UNIQUE(message_id, dedupe_key)`; duplicate `1062`/`P2002` returns `{ outcome: "duplicate" }` → throws `DuplicateResultSignal` → rolls back immediately), (4) `updateMessageStatus`, (5) permanent `suppressions` (`BR-18`), (6–6b) `send_usage_daily` & `send_health_daily`, (7) `recordEventCreatedOutbox`.
   - No `abuse_reports` insert exists yet — confirmed OQ-1A wires `recordAbuseReportInTx(tx, ...)` inside this exact transaction after Step 3 when `result.type === "complained"`.
3. **Mail / Webmail Data Model & Sender Provenance (`prisma/schema/mail.prisma`, `src/integrations/mail-server/mail-server.interface.ts`, `src/modules/mail/messages/`):**
   - **No `messages` table exists in MySQL.** Messages are stored exclusively on `MailServer`.
   - `MessageRepository.findOwnMailboxForWebmail(tenantId, userId)` resolves ONLY the caller's own non-deleted `user` mailbox (`tenant_id = ctx.actor.tenantId AND user_id = ctx.actor.userId AND kind = 'user' AND status <> 'deleted'`). Shared-mailbox webmail access does not exist yet in `message.repository.ts` (though `mailbox_members` exists in `mail.prisma`).
   - `MailServer.getMessage(mailboxAddress, messageId)` returns `MailMessage` (`id`, `folder`, `from`, `fromName`, `to`, `cc`, `bcc`, `subject`, `snippet`, `read`, `starred`, `date`, `html`, `text`).
   - **Critical Security Finding (Sender Provenance Gap):** `MailMessage` exposes ONLY the header `from: string` and does **NOT** currently expose MTA-authenticated sender provenance (such as `authenticatedSenderTenantId`, `dkimAligned`, `spfPass`, or `internalMailReal`). Against a real MTA, an external attacker could forge `From: victim@mailreal.eg` unless provenance is stamped by the MTA adapter — documented as explicit open item **OQ-2b** rather than silently trusting unverified headers!
   - Sender address → tenant lookup in MySQL (`mail.addresses.ts`, `mail.prisma`, `domains.prisma`):
     - If normalized `fromDomain === personal.domain` (e.g. `mailreal.eg`): Personal mailboxes live on temporary subdomains (`domains.purpose = 'personal_custom' AND is_temporary_subdomain = true`) with `mailboxes.local_part = baseLocalPart` (after stripping `+tag`) — querying `mailboxes` / `aliases` on `personal_custom` temporary domains resolves the exact Personal `tenantId`.
     - Otherwise: querying verified `domains` (`name = fromDomain AND status IN ('verified', 'degraded')`) resolves `domain.tenantId` (validating that the domain belongs to a Mail Real tenant).
4. **Billing `payments` Table & All Insertion/Read Paths (`prisma/schema/billing.prisma`, `src/modules/billing/`):**
   - `payments` currently has NO `created_at` column (`paid_at` is `NULL` on failed rows).
   - Verified EVERY `payments` writer in the repository:
     1. `src/modules/billing/kashier-webhooks/kashier-webhook.jobs.ts`: `upsertPayment()` (lines 175–214; called at lines 1290, 1367, 1460 for `succeeded` and line 2053 for `failed`) and `creditLateRenewalPaymentInTx()` (line 686, `succeeded`).
     2. `src/modules/billing/billing.jobs.ts` (line 802): wallet renewal payment (`succeeded`).
     3. `src/modules/billing/overage/overage.service.ts` (line 417): wallet overage/credit payment (`succeeded`).
   - Verified EVERY `payments` raw SQL / Prisma reader: `final-purge.repository.ts` (lines 23, 29), `invoice.repository.ts` (lines 574, 623), `invoice.service.ts`, `invoice-pdf.service.ts`, `kashier-webhook.jobs.ts` (lines 730, 1354). None break when adding `created_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)`.
   - `kashier_webhook_events.event_id` (`UNIQUE`) + `processed_at` guard (line 1976) AND `payments.kashier_transaction_id` (`UNIQUE`) prevent retries/replays from creating duplicate failed payment rows.
5. **MailServer Account-State Sync & Restriction Composition Gap (`src/modules/mail/mail.jobs.ts`, `mail.events.ts`, `fake.mail-server.ts`, `messages/message.service.ts`):**
   - `handleApplyAccountStateJob` (lines 548–588) reads ONLY `getTenantAccountStatus(tenantId)` and maps it via `mapTenantStatusToMailAccountState(status)` → `mailServer.setAccountState(tenantId, state)`. It does NOT consult `personal_accounts.spam_suspended_at`.
   - `enqueueApplyAccountStateJob` uses a static `jobId = "mail-apply-account-state-" + tenantId` with `enqueueProvisioningJob` — if a state change occurs while a previous `mail.apply-account-state` job is active, a naive fixed `jobId` could drop the second push unless coalesced (using `enqueueCoalescedSyncJob`, already implemented in `mail.queue.ts`!).
   - `MailServer` currently has `setAccountState(tenantId, state)` but NO `getAccountState(tenantId)` method on the interface (only a test helper on `FakeMailServer`), and `processMailReconcileDomainRoutingJob` does not yet reconcile account states.
   - `MessageService.sendMessage` (`src/modules/mail/messages/message.service.ts`) currently checks `assertMailboxActive`, `domain.status === "verified"`, and `sendContentValidator` (7-day Personal test period), but does NOT check `personal_accounts.spam_suspended_at`.
6. **Existing Block / `ACCOUNT_BLOCKED` / `FR-ADM-04` Chain (Verified Intact):**
   - `changeStatus(tx, { tenantId, to: "blocked", ... })` (`src/modules/identity/tenants/tenant-status.service.ts`) already enforces `noop` if already `blocked`, `refused` if `deleted`, writes `audit_log`, and writes `identity.tenant_status_changed` outbox with `statusChangedAt`.
   - `handleTenantStatusChangedForTeamAlert` (`src/modules/platform/platform.events.ts`) already listens critically to `identity.tenant_status_changed` and raises `account_blocked` via `raiseTeamAlert` (`FR-ADM-04`).
   - `requireStatus`, `apiKeyAuth`, `auth.service.ts`, and `meeting.routes.ts` already enforce `403 ACCOUNT_BLOCKED` ("contact support").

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
| `Mail_Real_Schema_Lessons` | `platform.abuse_reports` | Baseline 7 columns (`id`, `tenant_id`, `source`, `kind`, `status`, `handled_by`, `created_at`). **Approved deviations (OQ-3B & OQ-7B):** nullable `tenant_id` + extended columns (`handled_at`, `note`, `ip_hash`, `dedupe_key`, `details`) — documented in `prisma/README.md` for architecture/senior sign-off. |
| `Mail_Real_Backend_Architecture` | `§4–5`, `§11`, `§12`, `§13` | `platform` is lowest module; zero imports of higher modules; post-commit outbox events upward; settings in `platform_settings`; idempotent handlers. |
| `MailReal-Desktop-Complete.html` | Screens `11.11`, `13.3` | Screen `11.11`: Abuse & Fraud queue (including `"قيد التسجيل"` unassociated signals). Screen `13.3`: Admin-blocked account notice ("contact support"). |

---

## 3. Decision Log — Confirmed, Proposed, and Still Awaiting Confirmation

### 3.1 Confirmed by the User
| ID | Topic | Confirmed Decision | Key Architectural Consequence |
|---|---|---|---|
| **OQ-1** | Send FBL complaint intake | **Option A** — Wire `recordAbuseReportInTx(tx, { tenantId, source: "fbl_complaint", kind: "spam", ... })` inside `DeliveryResultService.applyInTransaction`. | Atomic with `send_events`, `send_messages`, `suppressions`, and `outbox_events`; protected against retries/redeliveries by `UNIQUE(message_id, dedupe_key)` rollback gate before insert. |
| **OQ-2** | `recipient_report` surface | **Option B** — Expose authenticated recipient HTTP endpoint (`POST /api/v1/mail/messages/:id/report`) calling the Platform intake API. | Must resolve mailbox ownership & sender tenant strictly server-side, prevent information leakage (`202 Accepted`), rate-limit, and deduplicate per `(recipientMailboxId, messageId)`. *(See remaining sub-items `OQ-2b`, `OQ-2c` below.)* |
| **OQ-3** | `fraud_signup` & `tenant_id` | **Option B** — Make `abuse_reports.tenant_id` **nullable** (`CHAR(36) NULL`). Do NOT infer or fabricate a tenant from a shared IP. | **Schema deviation from `Mail_Real_Schema_Lessons`** (must be documented in `prisma/README.md`). Admin DTOs/filters support `tenantId = null`; `dismiss` works; `act(block)` returns `409 ABUSE_REPORT_NO_TENANT`. *(See `OQ-3b` on `failed_otp` below.)* |
| **OQ-4** | `payment_abuse` rolling window | **Option A** — Add `payments.created_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)` + index `(tenant_id, status, created_at)`. | Durable MySQL rolling window over `status = 'failed'` rows only; deduplicated by `kashier_webhook_events.event_id` + `payments.kashier_transaction_id`; existing rows receive migration-time default. |
| **OQ-5** | Runtime effect of `personal_accounts.spam_suspended_at` | **Option B** — Enforce outbound sending suspension through MailServer + webmail integration while preserving incoming mail and keeping `tenants.status` untouched. | Composed `resolveEffectiveMailAccountState(tenantStatus, isPersonalSpamSuspended)` in `mail.jobs.ts` (never blindly re-enables sending when another restriction applies); critical outbox event `personal.spam_suspension_changed`; coalesced `mail.apply-account-state` + reconciliation; webmail `sendMessage` pre-send guard (`403 PERSONAL_SPAM_SUSPENDED`). |
| **OQ-6** | Staff permissions (`§5.2`) | **Option B** — `abuse.read` (`super_admin`, `deliverability`, `support`), `abuse.report` (`super_admin`, `deliverability`, `support`), `abuse.manage` (`super_admin`, `deliverability`); `finance` & `sales` denied (`403`). | Added to `StaffPermissionAction`, `ALL_STAFF_ACTIONS`, and `STAFF_PERMISSIONS_MATRIX` in `src/core/auth/permissions.ts`. |
| **OQ-7 (Act)** | Decision endpoint contract | **Act Option A** — Separate `POST /admin/v1/abuse-reports/:id/dismiss` (`{ reason? }`) and `POST /admin/v1/abuse-reports/:id/act` (`{ action: "block", reason? }`). | Refuses non-open (`409 ABUSE_REPORT_ALREADY_HANDLED`) and refuses `block` when `tenant_id IS NULL` (`409 ABUSE_REPORT_NO_TENANT`). |
| **OQ-7 (Schema)** | Extended `abuse_reports` schema | **Schema Option B** — Extend `abuse_reports` beyond 7 baseline columns to hold operational metadata (`handled_at`, `note`, `ip_hash`, `dedupe_key`, `details`) + updated CHECK constraints. | **Schema deviation from `Mail_Real_Schema_Lessons`** (requires confirmation of exact column list in `OQ-7b` below and recording in `prisma/README.md` for architecture sign-off). |
| **OQ-8 (Thresholds)** | `platform_settings` defaults | **Approved defaults:** `abuse.personal_spam_threshold = 3`, `abuse.fraud_signup_threshold = 5`, `abuse.fraud_signup_window_minutes = 60`, `abuse.payment_decline_threshold = 5`, `abuse.payment_decline_window_minutes = 60`. | Seeded in `prisma/seed/platform.seed.ts` and Zod-validated in `setting.schemas.ts`. *(Does NOT approve auto-detection deduplication — see `OQ-8b` below.)* |

### 3.2 Still Awaiting User Confirmation (Must Be Decided Before Stage 2)

#### OQ-7b — Exact Extended Column Definitions on `abuse_reports` (Schema Option B Final Sign-Off)
- **Proposed columns (beyond the 7 baseline columns):**
  1. `handled_at DATETIME(3) NULL` — UTC timestamp when `status` moved to `actioned` or `dismissed` (CHECK requires `handled_by` and `handled_at` both `NULL` when `open`, both `NOT NULL` when decided).
  2. `note VARCHAR(500) NULL` — optional staff note/reason (also persisted in `audit_log.after`).
  3. `ip_hash CHAR(64) NULL` — keyed HMAC-SHA256 hex digest of source IP for `tenant_id = NULL` `fraud_signup` reports (non-PII, `BR-26` compliant; never stores raw IP in `abuse_reports`).
  4. `dedupe_key CHAR(64) NULL UNIQUE` — deterministic SHA-256 hex key used by `recipient_report` (`recipient_report:<recipientMailboxId>:<messageId>`) so duplicate reports of the same message are DB-enforced idempotent.
  5. `details JSON NULL` — strictly non-PII structured metadata (internal IDs, counts, window minutes, product codes, action taken — never emails, subjects, bodies, phone numbers, or raw IPs).
- **Deviation & Sign-off Notice:** Both nullable `tenant_id` (OQ-3B) and these 5 columns deviate from `Mail_Real_Schema_Lessons` (and `Schema_Guides/Schema_platform`). Per project rules, they will be documented in `prisma/README.md` as deviations pending senior/architecture (Ahmed's) sign-off. **Please confirm this exact 12-column schema.**

#### OQ-8b — Auto-Detection Deduplication Policy (**Explicitly Pending**)
- **What is unconfirmed:** Whether `auto_detection` (`fraud_signup`, `payment_abuse`) should deduplicate while an `open` report already exists, AND if so, whether deduplication must be **strictly concurrency-safe at the DB level**.
- **Proposed behavior (NOT YET APPROVED):**
  - `fbl_complaint`, `recipient_report` (distinct messages), and `staff` always create separate rows (so spam complaint counts accurately accumulate toward `abuse.personal_spam_threshold = 3`).
  - `auto_detection` deduplicates while an `open` report exists for the same `(tenantId, source='auto_detection', kind='payment_abuse')` or same `(ipHash, source='auto_detection', kind='fraud_signup')`.
- **Concurrency truth (no false guarantees):**
  - **Option 1 (Recommended if dedupe is desired — Strict DB-Enforced Dedupe):** Add a MySQL `VIRTUAL` generated column `open_auto_key VARCHAR(128) GENERATED ALWAYS AS (IF(status = 'open' AND source = 'auto_detection', CONCAT(kind, ':', COALESCE(tenant_id, ip_hash)), NULL)) VIRTUAL` with `UNIQUE INDEX abuse_reports_open_auto_uq (open_auto_key)` (exact same pattern as `suppressions.active_email`, `mail_migrations.active_mailbox_id`, and `recordings.active_meeting_id`!). Concurrent transactions hit MySQL `1062` / `P2002` cleanly and treat it as `{ created: false }` — **strictly duplicate-free even under parallel bursts**.
  - **Option 2 (Best-Effort Application Pre-Check Only):** Query `findOpenAutoDetection` before `INSERT`. Under simultaneous requests crossing the threshold at the exact same millisecond, 2 open rows could be created (must NOT be claimed as strict deduplication).
  - **Option 3 (No Auto-Detection Deduplication):** Insert a new report every time a blocked signup or declined payment occurs at/above the threshold (risk: high queue noise during a bot or card-testing burst).
- **Recommendation:** **Option 1** (strict DB-enforced dedupe via `VIRTUAL` generated column + `UNIQUE`).

#### OQ-3b — Should `failed_otp` Count Toward `fraud_signup`?
- **What is unconfirmed:** `SignupAttemptResult` contains `blocked_ip_limit`, `blocked_captcha`, `blocked_cap`, `blocked_duplicate`, and `failed_otp`. The BRD does not classify every mistyped OTP as a blocked signup attempt.
- **Options:**
  - **Option A (Recommended):** Count ONLY the 4 explicit blocked results (`blocked_ip_limit`, `blocked_captcha`, `blocked_cap`, `blocked_duplicate`) toward `abuse.fraud_signup_threshold`. Exclude `failed_otp` to avoid false positives from legitimate users mistyping SMS codes.
  - **Option B:** Include `failed_otp` alongside `blocked_*` in the count.
- **Recommendation:** **Option A**.

#### OQ-2b — Recipient Report Sender Provenance (Spoofing Protection vs. `[REAL-MS]` Contract)
- **What is unclear (Actual Repository Blocker):** `MailMessage` in `src/integrations/mail-server/mail-server.interface.ts` currently returns ONLY `from: string` (RFC 5322 `From:` header) and does **NOT** expose MTA-authenticated sender provenance (`internalOrigin` / `dkimAligned` / `authenticatedSenderTenantId`).
- **Why it matters:** Without MTA-verified provenance, an external attacker could forge `From: victim@mailreal.eg` to a colluding Mail Real mailbox and trigger `FR-PER-20` auto-suspension on an innocent Personal tenant.
- **Options:**
  - **Option A (Recommended):** Extend `MailMessage` (normative `[REAL-MS]` contract + `FakeMailServer`) with optional MTA-stamped provenance metadata: `senderProvenance?: { authenticatedMailReal: boolean; dkimAligned?: boolean; senderTenantId?: string | null }`. `FakeMailServer.sendMessage` / `submit` stamps `authenticatedMailReal: true` when delivering from a Mail Real mailbox/Send domain; external unauthenticated messages have `authenticatedMailReal: false` (or `undefined`) and are NOT attributed to a Mail Real tenant (still returning `202 Accepted` with zero leakage).
  - **Option B:** Attribute using `message.from` lookup against verified Mail Real domains/mailboxes/aliases only (without modifying `MailMessage`), and record an explicit `[REAL-MS]` production blocker requiring MTA DKIM/SPF alignment before production launch.
- **Also confirm (OQ-2c):**
  - **Proposed Recipient Report Rate Limit Default:** `10` reports per authenticated user per `15` minutes (Redis fixed/sliding window key `ratelimit:recipient-report:<userId>`), returning `429 RATE_LIMITED` when exceeded.
  - **Same-Tenant Self-Reports:** Should a user reporting a message whose resolved `senderTenantId === ctx.actor.tenantId` be ignored (returning `202 Accepted` without creating an abuse report, so a disgruntled employee cannot spam-suspend their own tenant) or allowed? (**Recommended:** Ignore silently with `202 Accepted` — prevents self-DoS while leaking nothing.)
  - **Branch Dependency (`feat/mail-webmail-messages`):** Confirm whether `feat/mail-webmail-messages` will be merged into `origin/main` before Stage 2 starts (required so `src/modules/mail/messages/` and `MailServer.getMessage` are present on `origin/main`).

---

## 4. Existing Functionality and Components to Reuse

| Existing Component | Path | How We Reuse It |
|---|---|---|
| Tenant status transition & blocking | `src/modules/identity/tenants/tenant-status.service.ts` (`changeStatus`) | Called by `identity`'s `platform.abuse_report_actioned` listener with `to: "blocked"` and the staff actor. Handles idempotency (`noop` if already `blocked`), `deleted` refusal, `audit_log`, and `identity.tenant_status_changed` outbox event. |
| FR-ADM-04 team alerts | `src/modules/platform/platform.events.ts` (`handleTenantStatusChangedForTeamAlert`) & `team-alert.service.ts` (`raiseTeamAlert`) | Automatically invoked when `changeStatus(..., to: "blocked")` commits and relays `identity.tenant_status_changed`. Zero duplicate alert logic. |
| Blocked-account enforcement (§25) | `src/core/auth/require-status.ts`, `api-key-auth.ts`, `auth.service.ts`, `meeting.routes.ts` | Automatically rejects blocked tenants with `403 ACCOUNT_BLOCKED` ("contact support"). |
| Mail account-state job & coalescing | `src/modules/mail/mail.jobs.ts` (`handleApplyAccountStateJob`, `mapTenantStatusToMailAccountState`) & `mail.queue.ts` (`enqueueCoalescedSyncJob`) | Extended with composed `resolveEffectiveMailAccountState(tenantStatus, isPersonalSpamSuspended)` via DI (`wire-personal-deps.ts`), and upgraded to coalesced enqueueing so rapid suspend/unsuspend transitions never drop. |
| Own-mailbox webmail lookup & send guards | `src/modules/mail/messages/message.repository.ts` (`findOwnMailboxForWebmail`), `message.service.ts` (`configureMailSendContentValidator`), `mail.addresses.ts` (`buildMailServerAddress`, `getPersonalMailDomain`) | Reused by the recipient report endpoint (`POST /api/v1/mail/messages/:id/report`) and by the webmail pre-send `isPersonalSpamSuspended` guard. |
| Staff auth & RBAC | `src/core/auth/staff-auth.ts` (`requireStaff`, `requireStaffCan`) & `src/core/auth/permissions.ts` (`STAFF_PERMISSIONS_MATRIX`) | Guards `/admin/v1/abuse-reports*`; rejects customer tokens (`403`) and unauthenticated requests (`401`). |
| Audit logging | `src/modules/identity/audit/audit.service.ts` (`recordAudit` via `identity/index.ts`) | Injected into `AbuseAdminService` at `src/apps/api.ts` (same pattern as `platform/content` and `platform/kpi`) to write `audit_log` atomically in the decision/create TX. |
| Tenant hydration (no cross-module joins) | `src/modules/identity/identity.public.ts` (`findTenantNamesByIds`, `findTenantBasicInfoById`, `getTenantKind`) | Injected at `src/apps/api.ts` for queue/detail hydration and tenant existence checks, and at `src/apps/wire-personal-deps.ts` to verify `tenant.kind === "personal"`. |
| Transactional outbox & critical bus | `src/core/events/outbox.ts` (`outbox.add`) & `src/core/events/event-bus.ts` (`eventBus.subscribeCritical`) | Publishes `platform.abuse_report_*` and `personal.spam_suspension_changed` post-commit with automatic retry on failure. |
| Platform settings & rate limiting | `src/modules/platform/settings/setting.service.ts` (`getSetting`), `setting.schemas.ts`, `src/core/http/rate-limit.ts` | Stores, validates, and reads all 5 `abuse.*` settings; rate-limits recipient reports. |
| Send delivery result transaction | `src/modules/send/events/event.service.ts` (`DeliveryResultService.applyInTransaction`) & `event.repository.ts` (`ResultTxOps`) | Calls `recordAbuseReportInTx(tx, ...)` inside the `UNIQUE(message_id, dedupe_key)` transaction on `complained` results. |
| Sign-up guard & Kashier webhook | `src/modules/identity/auth/signup-guard.service.ts` & `src/modules/billing/kashier-webhooks/kashier-webhook.jobs.ts` | Hook points for `fraud_signup` (`tenantId: null`) and `payment_abuse` (`payments.created_at` rolling window) auto-detection intakes. |

---

## 5. Files & Modules to Create or Modify (Stage 2 Only — Not Touched in Stage 1)

### 5.1 Database & Seed Files (Prepared Only in Stage 2 — Never Executed)
- **Modify** `prisma/schema/platform.prisma`: add enums `AbuseReportSource`, `AbuseReportKind`, `AbuseReportStatus` and model `AbuseReport` (`@@map("abuse_reports")`) with nullable `tenantId`, `handledAt`, `note`, `ipHash`, `dedupeKey`, `details`, and (if OQ-8b Option 1) mapped `VIRTUAL` generated column `openAutoKey`.
- **Modify** `prisma/schema/identity.prisma`: add back-relations `abuseReports AbuseReport[]` on `Tenant` and `handledAbuseReports AbuseReport[] @relation("AbuseReportHandler")` on `StaffUser`.
- **Modify** `prisma/schema/billing.prisma`: add `createdAt DateTime @default(now()) @map("created_at") @db.DateTime(3)` and `@@index([tenantId, status, createdAt], map: "payments_tenant_status_created_idx")` on `Payment` (OQ-4A).
- **Create** `prisma/migrations/<YYYYMMDDHHMMSS>_abuse_reports/migration.sql`: hand-written SQL creating `abuse_reports`, FKs (`ON DELETE RESTRICT ON UPDATE RESTRICT`), CHECK constraints (`abuse_reports_handled_status_chk`, `abuse_reports_tenant_required_chk`), indexes, optional `VIRTUAL` generated column + unique index (if OQ-8b Option 1), and `ALTER TABLE payments ADD COLUMN created_at ...` + index.
- **Modify** `prisma/README.md`: document `abuse_reports`, CHECK constraints, generated column (if approved), `payments.created_at`, and explicit deviations from `Mail_Real_Schema_Lessons` (nullable `tenant_id` + extended metadata columns) pending architecture sign-off.
- **Modify** `prisma/seed/platform.seed.ts`: seed the 5 confirmed `abuse.*` platform settings (`create`-if-missing, idempotent).

### 5.2 Core Files
- **Modify** `src/core/events/events.ts`: add 4 typed domain events (flat JSON-safe scalars):
  - `"platform.abuse_report_created"`: `{ reportId: string; tenantId: string | null; source: AbuseReportSource; kind: AbuseReportKind; createdAt: string }`
  - `"platform.abuse_report_actioned"`: `{ reportId: string; tenantId: string; source: AbuseReportSource; kind: AbuseReportKind; action: "block"; handledBy: string; handledByRole: string; reason: string }`
  - `"platform.abuse_report_dismissed"`: `{ reportId: string; tenantId: string | null; source: AbuseReportSource; kind: AbuseReportKind; handledBy: string; reason: string | null }`
  - `"personal.spam_suspension_changed"`: `{ tenantId: string; suspended: boolean; changedAt: string }`
- **Modify** `src/core/auth/permissions.ts`: add `"abuse.read"`, `"abuse.report"`, `"abuse.manage"` to `StaffPermissionAction`, `ALL_STAFF_ACTIONS`, and `STAFF_PERMISSIONS_MATRIX` (OQ-6B).
- **Modify** `src/core/errors/error-codes.ts`, `messages.ar.ts`, `messages.en.ts`: add `ABUSE_REPORT_NOT_FOUND` (`404`), `ABUSE_REPORT_ALREADY_HANDLED` (`409`), `ABUSE_REPORT_NO_TENANT` (`409`), and `PERSONAL_SPAM_SUSPENDED` (`403`).

### 5.3 Platform Module (`src/modules/platform/abuse/`)
- **Create** `src/modules/platform/abuse/abuse.types.ts`: DTOs (including `tenantId: string | null`, `tenant: TenantSummary | null`, `hasTenant: boolean`), intake inputs, cursor types, DI interfaces.
- **Create** `src/modules/platform/abuse/abuse.schemas.ts`: Zod `.strict()` schemas for list query (with `status`, `source`, `kind`, `tenantId`, `hasTenant`, `limit`, `cursor`), `:id` param, staff report creation, `/dismiss`, and `/act`.
- **Create** `src/modules/platform/abuse/abuse.repository.ts`: Prisma data access for `abuse_reports` (`createInTx`, `findById`, `lockByIdForUpdate`, `findOpenAutoDetection`, `countOpenByTenantAndKind`, `updateStatusInTx`, `listCursorPage` ordered by `createdAt DESC, id DESC`). Never queries `tenants` or `staff_users`.
- **Create** `src/modules/platform/abuse/abuse.service.ts`:
  - Pure intake primitives (`recordAbuseReport`, `recordAbuseReportInTx`, `countOpenAbuseReports`, `hashAbuseIp`): validates `source`/`kind` pairings and `tenantId` nullability rule (`tenantId === null` permitted ONLY for `auto_detection` + `fraud_signup`), handles `dedupeKey` uniqueness (`recipient_report` idempotent no-op on `P2002`), handles auto-detection dedupe per OQ-8b, inserts row + `platform.abuse_report_created` outbox atomically.
  - Admin service (`AbuseAdminService` with DI for `recordAudit`, `findTenantSummariesByIds`, `findTenantBasicInfoById`, `findStaffSummariesByIds`): `list`, `getById`, `createStaffReport`, `dismiss`, `act`.
- **Create** `src/modules/platform/abuse/abuse.controller.ts` & `abuse.routes.ts` (`createAdminAbuseRoutes`, mounted directly in `src/apps/api.ts`, NOT exported from `platform/index.ts`).
- **Modify** `src/modules/platform/settings/setting.schemas.ts`: register Zod `positiveInteger` schemas for the 5 `abuse.*` settings.
- **Modify** `src/modules/platform/index.ts`: export ONLY pure abuse intake/count primitives and types (never routes).

### 5.4 Identity Module (`src/modules/identity/`)
- **Modify** `src/modules/identity/identity.public.ts`: add read-only `findStaffSummariesByIds(staffIds)` for `handledBy` hydration.
- **Modify** `src/modules/identity/identity.events.ts`: add critical listener `handleAbuseReportActioned` subscribed to `"platform.abuse_report_actioned"`. Calls `changeStatus(tx, { tenantId, to: "blocked", reason, actor: { kind: "staff", staffId: payload.handledBy, staffRole: payload.handledByRole } })`.
- **Modify** `src/modules/identity/auth/signup-guard.repository.ts` & `signup-guard.service.ts`:
  - Add `countBlockedByIpSince(ip, since, results)` (results governed by OQ-3b).
  - After recording a blocked signup attempt, best-effort evaluate `count >= abuse.fraud_signup_threshold` in `abuse.fraud_signup_window_minutes`. If reached, compute `ipHash` (HMAC-SHA256 using server key) and call `recordAbuseReport({ tenantId: null, source: "auto_detection", kind: "fraud_signup", ipHash, details: { blockedCount, windowMinutes, product } })`. NEVER associates the report with any tenant sharing the IP.
- **Modify** `src/modules/identity/index.ts`: export `findStaffSummariesByIds` and updated listener registration.

### 5.5 Personal Module (`src/modules/personal/`)
- **Modify** `src/modules/personal/accounts/account.repository.ts`:
  - `lockByTenantIdForUpdate(tx, tenantId)` (`SELECT tenant_id, spam_suspended_at FROM personal_accounts WHERE tenant_id = ? FOR UPDATE`).
  - `setSpamSuspendedAtIfEmptyInTx(tx, tenantId, now)` (`UPDATE personal_accounts SET spam_suspended_at = ? WHERE tenant_id = ? AND spam_suspended_at IS NULL`).
  - `clearSpamSuspendedAtInTx(tx, tenantId)` (`UPDATE personal_accounts SET spam_suspended_at = NULL WHERE tenant_id = ? AND spam_suspended_at IS NOT NULL`).
  - `listSpamSuspendedTenantIdsPage(afterTenantId, limit)` (for drift reconciliation).
- **Modify** `src/modules/personal/accounts/account.service.ts`:
  - `handlePersonalSpamReportCreated(tenantId, deps)`: verifies `tenantKind === "personal"`, locks `personal_accounts` row, reads `abuse.personal_spam_threshold`, checks `countOpenAbuseReports(tx, tenantId, "spam") >= threshold`, sets `spam_suspended_at` if empty, and if updated (`changed === true`) writes `outbox.add(tx, "personal.spam_suspension_changed", { tenantId, suspended: true, changedAt })` in the SAME TX.
  - `handlePersonalSpamReportDismissed(tenantId, deps)`: locks `personal_accounts` row, if `spamSuspendedAt !== null` and `countOpenAbuseReports(tx, tenantId, "spam") === 0`, clears `spam_suspended_at = NULL` and writes `outbox.add(tx, "personal.spam_suspension_changed", { tenantId, suspended: false, changedAt })` in the SAME TX.
  - Export `isPersonalSpamSuspended(tenantId): Promise<boolean>` (`tenant.kind === "personal" && personalAccount.spamSuspendedAt !== null`).
- **Modify** `src/modules/personal/personal.events.ts`: register critical listeners (`eventBus.subscribeCritical`) for `"platform.abuse_report_created"` (`kind === "spam"`, `tenantId !== null`) and `"platform.abuse_report_dismissed"` (`kind === "spam"`, `tenantId !== null`).

### 5.6 Mail Module & MailServer Integration (`src/modules/mail/`, `src/integrations/mail-server/`)
- **Modify** `src/modules/mail/mail.jobs.ts` & `mail.events.ts`:
  - Add DI hook `configurePersonalSpamSuspendedChecker(checker)` (wired in `src/apps/wire-personal-deps.ts` so `mail` never imports `personal`).
  - Add pure `resolveEffectiveMailAccountState(tenantStatus, { isPersonalSpamSuspended })`: clamps `sending` to `"off"` when `isPersonalSpamSuspended === true` while keeping `incoming` strictly governed by `tenantStatus` (and never enabling `sending` when `tenantStatus` requires `"off"`).
  - Update `handleApplyAccountStateJob` to read fresh `getTenantAccountStatus(tenantId)` AND fresh `personalSpamSuspendedChecker(tenantId)` and push the composed `{ incoming, sending }` via `mailServer.setAccountState(tenantId, state)`.
  - Upgrade `enqueueApplyAccountStateJob` to use `enqueueCoalescedSyncJob` so rapid state changes (suspend → dismiss or spam-suspend → admin-block) cannot be dropped while an earlier job is active.
  - Subscribe **critically** in `mail.events.ts` to `"personal.spam_suspension_changed"` → `enqueueApplyAccountStateJob(payload.tenantId)`.
  - Add account-state reconciliation pass (re-pushing/enqueuing `mail.apply-account-state` for spam-suspended Personal tenants on drift) inside `processMailReconcileDomainRoutingJob` (requires optional `mailServer.getAccountState?(tenantId)` probe on `MailServer` interface + `FakeMailServer`).
- **Modify** `src/modules/mail/messages/` (`message.routes.ts`, `message.schemas.ts`, `message.controller.ts`, `message.service.ts`, `message.repository.ts`):
  - Add pre-send check in `MessageService.sendMessage`: invoke injected `personalSpamSuspendedChecker(mailbox.tenantId)` BEFORE daily send quota reservation; if suspended, throw `403 PERSONAL_SPAM_SUSPENDED` (no quota consumed).
  - Add recipient abuse report endpoint `POST /api/v1/mail/messages/:id/report`:
    - Guards: `requireAuth`, `requireStatus("read-only")`, `requireRole("mail.own")`, per-user rate limiter (`ratelimit:recipient-report:<userId>`, proposed default 10 / 15 min per OQ-2c), `validate({ params: messageIdParamSchema, body: reportMessageSchema })`.
    - Resolves caller's own mailbox via `findOwnMailboxForWebmail(ctx.actor.tenantId, ctx.actor.userId)` (no client-supplied `mailboxId`/`tenantId`).
    - Fetches `mailServer.getMessage(ownAddress, messageId)` (`404 MESSAGE_NOT_FOUND` if absent from caller's mailbox).
    - Rejects own outbound folders (`sent`, `drafts`) with `422` (or `409` — cannot report own sent/draft message).
    - Resolves sender tenant server-side from persisted message/mailbox/domain records (subject to OQ-2b provenance check) and calls `recordAbuseReport` through `src/modules/platform/index.ts` with deterministic `dedupeKey = sha256("recipient_report:" + ownMailbox.id + ":" + messageId)`.
    - Returns uniform `202 Accepted` `{ accepted: true }` regardless of whether sender was external, unauthenticated, same-tenant, or already reported (zero cross-tenant leakage).
- **Modify** *(if OQ-2b Option A & drift probe approved)* `src/integrations/mail-server/mail-server.interface.ts` & `fake.mail-server.ts`: add optional `getAccountState?(tenantId)` and optional `senderProvenance` metadata on `MailMessage`.

### 5.7 Billing & Send Intakes
- **Modify** `src/modules/billing/kashier-webhooks/kashier-webhook.jobs.ts`:
  - In `normalized.status === "failed"` (lines 2050–2069): inspect whether `upsertPayment` inserted/transitioned a row to `status = 'failed'`; emit `billing.payment_failed` in the outbox inside the TX; count `payments WHERE tenant_id = ? AND status = 'failed' AND created_at >= windowStart` (using `abuse.payment_decline_window_minutes = 60`); if `count >= abuse.payment_decline_threshold` (`5`), call `recordAbuseReportInTx(tx, { tenantId, source: "auto_detection", kind: "payment_abuse", details: { declinedCount, windowMinutes, latestInvoiceId: invoice.id } })` (or post-TX via `recordAbuseReport`; inside TX guarantees atomicity with `markProcessed`!).
- **Modify** `src/modules/send/events/event.service.ts` & `event.repository.ts`:
  - Extend `ResultTxOps` with `recordComplaintAbuseReport(tenantId, meta)` calling `recordAbuseReportInTx(tx, { tenantId, source: "fbl_complaint", kind: "spam", details: { messageId, sendEventId } })` from `src/modules/platform/index.ts` strictly when `result.type === "complained"` (after Step 3 `insertEvent` succeeds).

### 5.8 Composition Roots
- **Modify** `src/apps/api.ts`: construct `AbuseAdminService` with `recordAudit`, `findTenantNamesByIds`, `findTenantBasicInfoById`, and `findStaffSummariesByIds` from `src/modules/identity/index.ts`, and mount `createAdminAbuseRoutes(...)` on `staffRouter` at `/abuse-reports` (`/admin/v1/abuse-reports`).
- **Modify** `src/apps/wire-personal-deps.ts` & `src/apps/worker.ts`:
  - Wire `configurePersonalSpamSuspendedChecker((tenantId) => personalAccountService.isPersonalSpamSuspended(tenantId))` in `wirePersonalDeps()` (used by both `api.ts` webmail send guard and `worker.ts` `mail.apply-account-state`).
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
  IdentityGuard["identity/auth/signup-guard"] -->|recordAbuseReport| PlatformIdx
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

- **Direction rule (`Architecture §5`):** `send`, `mail`, `billing`, `identity`, and `personal` call downward into `platform/index.ts`. `platform` imports **zero** higher modules; upward notifications travel strictly through the transactional outbox. `mail` never imports `personal` (receives `isPersonalSpamSuspended` via `wire-personal-deps.ts` DI).
- **Zero cycles:** `platform/abuse/abuse.routes.ts` is mounted directly in `src/apps/api.ts` (never re-exported from `platform/index.ts`). `npm run check:circular` stays at **`0` cycles**.

---

## 7. Database and Prisma Schema Changes (Stage 2 Prepared Only)

### 7.1 `prisma/schema/platform.prisma` — `AbuseReport`
*(Exact extended columns subject to final confirmation in `OQ-7b` and dedupe column in `OQ-8b`.)*
```prisma
enum AbuseReportSource {
  recipient_report
  fbl_complaint
  auto_detection
  staff
}

enum AbuseReportKind {
  spam
  phishing
  fraud_signup
  payment_abuse
}

enum AbuseReportStatus {
  open
  actioned
  dismissed
}

/// Abuse & fraud reports admin queue (§16, FR-PER-20, §25).
/// Approved deviations from Mail_Real_Schema_Lessons (documented in prisma/README.md):
///   - `tenant_id` is nullable (OQ-3B: `auto_detection` + `fraud_signup` with no tenant).
///   - Extended columns `handled_at`, `note`, `ip_hash`, `dedupe_key`, `details` (OQ-7B).
/// Hand-written CHECKs (migration SQL):
///   - `abuse_reports_handled_status_chk`: open => handled_by/handled_at NULL; decided => both NOT NULL.
///   - `abuse_reports_tenant_required_chk`: tenant_id IS NOT NULL OR (source = 'auto_detection' AND kind = 'fraud_signup').
/// Optional VIRTUAL generated column `open_auto_key` (if OQ-8b Option 1 approved): NEVER write from app code.
model AbuseReport {
  id          String            @id @default(uuid()) @db.Char(36)
  tenantId    String?           @map("tenant_id") @db.Char(36)
  source      AbuseReportSource
  kind        AbuseReportKind
  status      AbuseReportStatus @default(open)
  handledBy   String?           @map("handled_by") @db.Char(36)
  handledAt   DateTime?         @map("handled_at") @db.DateTime(3)
  note        String?           @db.VarChar(500)
  ipHash      String?           @map("ip_hash") @db.Char(64)
  dedupeKey   String?           @unique(map: "abuse_reports_dedupe_key_uq") @map("dedupe_key") @db.Char(64)
  details     Json?
  openAutoKey String?           @unique(map: "abuse_reports_open_auto_uq") @map("open_auto_key") @db.VarChar(128) // only if OQ-8b Option 1
  createdAt   DateTime          @default(now()) @map("created_at") @db.DateTime(3)

  tenant  Tenant?    @relation(fields: [tenantId], references: [id], onDelete: Restrict, onUpdate: Restrict)
  handler StaffUser? @relation("AbuseReportHandler", fields: [handledBy], references: [id], onDelete: Restrict, onUpdate: Restrict)

  @@index([tenantId, kind, status, createdAt], map: "abuse_reports_tenant_kind_status_created_idx")
  @@index([tenantId, source, kind, status], map: "abuse_reports_tenant_source_kind_status_idx")
  @@index([status, createdAt, id], map: "abuse_reports_status_created_id_idx")
  @@index([source, kind, status, createdAt, id], map: "abuse_reports_source_kind_status_created_idx")
  @@index([ipHash, kind, status], map: "abuse_reports_ip_hash_kind_status_idx")
  @@index([createdAt, id], map: "abuse_reports_created_id_idx")
  @@index([handledBy], map: "abuse_reports_handled_by_idx")
  @@map("abuse_reports")
}
```

### 7.2 `prisma/schema/billing.prisma` — `Payment` (`created_at`, OQ-4A)
```prisma
model Payment {
  // ... existing columns unchanged ...
  paidAt    DateTime? @map("paid_at") @db.DateTime(3)
  createdAt DateTime  @default(now()) @map("created_at") @db.DateTime(3)

  // ... existing indexes unchanged ...
  @@index([tenantId, status, createdAt], map: "payments_tenant_status_created_idx")
  @@map("payments")
}
```
- **Historical rows note:** `ALTER TABLE payments ADD COLUMN created_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)` populates pre-existing rows with the migration execution timestamp and cannot reconstruct historical decline timestamps. All existing `tx.payment.create` paths (`kashier-webhook.jobs.ts`, `billing.jobs.ts`, `overage.service.ts`) automatically receive `DEFAULT CURRENT_TIMESTAMP(3)` with zero caller changes.

### 7.3 Migration Safety
- Stage 2 creates ONLY the SQL migration file and Prisma schema edits — `prisma migrate deploy`, `prisma generate`, and `npm run db:seed` remain strictly forbidden until a separately approved Pre-PR Verification Gate.

---

## 8. API Endpoints and Validation Changes

### 8.1 Admin Abuse Queue & Decisions (`/admin/v1/abuse-reports*`)

| Method | Full Mounted Path | Guards | Permission (OQ-6B) | Purpose |
|---|---|---|---|---|
| `GET` | `/admin/v1/abuse-reports` | `requireStaff`, `requireStaffCan("abuse.read")` | `super_admin`, `deliverability`, `support` | List abuse reports filtered by `status`, `source`, `kind`, `tenantId`, `hasTenant`; cursor-paginated, newest first (`createdAt DESC, id DESC`). |
| `GET` | `/admin/v1/abuse-reports/:id` | `requireStaff`, `requireStaffCan("abuse.read")` | `super_admin`, `deliverability`, `support` | Retrieve one report by UUID with hydrated `tenant` (`null` if unassociated) and `handler` summaries. |
| `POST` | `/admin/v1/abuse-reports` | `requireStaff`, `requireStaffCan("abuse.report")` | `super_admin`, `deliverability`, `support` | Staff files a report (`source = "staff"`, `status = "open"`). Writes `audit_log` (`platform.abuse_report_created`). |
| `POST` | `/admin/v1/abuse-reports/:id/dismiss` | `requireStaff`, `requireStaffCan("abuse.manage")` | `super_admin`, `deliverability` | Dismisses an `open` report (`status = "dismissed"`, `handledBy`, `handledAt`, optional `note`). Works for `tenantId = null`. Writes `audit_log` + emits `platform.abuse_report_dismissed`. |
| `POST` | `/admin/v1/abuse-reports/:id/act` | `requireStaff`, `requireStaffCan("abuse.manage")` | `super_admin`, `deliverability` | Acts on an `open` report (`action: "block"`, optional `reason`). Refuses `tenantId = null` with `409 ABUSE_REPORT_NO_TENANT`. Sets `actioned`, writes `audit_log` + emits `platform.abuse_report_actioned`. |

- **Admin Validation (`.strict()`):**
  - `GET /admin/v1/abuse-reports` query: `status?`, `source?`, `kind?`, `tenantId?` (UUID), `hasTenant?` (`"true" | "false"`), `limit?` (`1..100`, default `20`), `cursor?` (base64url `{ c: ISO8601, i: uuid }`). Note: providing BOTH `tenantId` and `hasTenant=false` returns `422 VALIDATION_FAILED`.
  - `POST /admin/v1/abuse-reports` body: `{ tenantId: uuid, kind: "spam" | "phishing" | "fraud_signup" | "payment_abuse", reason?: trimmed string 1..500 }`.
  - `POST /admin/v1/abuse-reports/:id/dismiss` body: `{ reason?: trimmed string 1..500 }`.
  - `POST /admin/v1/abuse-reports/:id/act` body: `{ action: "block", reason?: trimmed string 1..500 }`.
- **Admin Report DTO (`AbuseReportDto`):**
  ```json
  {
    "id": "uuid",
    "tenantId": "uuid-or-null",
    "hasTenant": true,
    "tenant": { "id": "uuid", "name": "Acme Corp", "status": "active" },
    "source": "auto_detection",
    "kind": "fraud_signup",
    "status": "open",
    "handledBy": null,
    "handledAt": null,
    "handler": null,
    "note": null,
    "ipHash": "64-hex-chars-or-null",
    "details": { "blockedCount": 5, "windowMinutes": 60 },
    "createdAt": "2026-12-17T10:00:00.000Z"
  }
  ```

### 8.2 Recipient Abuse Report Endpoint (`/api/v1/mail/messages/:id/report`, OQ-2B)
- **Method & Path:** `POST /api/v1/mail/messages/:id/report` (mounted on `messageRoutes` under `/api/v1/mail/messages`).
- **Webmail UI Note:** No Webmail UI exists or is built in this backend task; future Webmail UI will call this endpoint. Requires `MailServer.getMessage` + `MessageRepository.findOwnMailboxForWebmail` (from `feat/mail-webmail-messages`).
- **Authentication & Authorization:** `requireAuth`, `requireStatus("read-only")`, `requireRole("mail.own")`, per-user rate limiter (`ratelimit:recipient-report:<userId>`, proposed default: `10` requests / `15` min — pending OQ-2c confirmation).
  - Resolves caller's own mailbox strictly from `(ctx.actor.tenantId, ctx.actor.userId)` via `findOwnMailboxForWebmail` — never accepts `mailboxId`, `tenantId`, or `senderEmail` from the client.
- **Params & Body (`.strict()`):**
  - Params: `{ id: trimmed non-empty string (1..255) }` (matching `messageIdParamSchema`).
  - Body: `{ kind: "spam" | "phishing" }` — any other kind (e.g., `fraud_signup`, `payment_abuse`) or unknown key returns `422 VALIDATION_FAILED`.
- **Processing & Server-Side Attribution:**
  1. Fetch `message = await mailServer.getMessage(ownAddress, params.id)`. If `null` → `404 MESSAGE_NOT_FOUND` (consistent with `GET /api/v1/mail/messages/:id`; strictly scoped to caller's own mailbox).
  2. Reject reporting own outbound folders (`message.folder === "sent" || message.folder === "drafts"`) with `422 VALIDATION_FAILED` (`{ field: "id", reason: "cannot_report_outbound_message" }`).
  3. Verify Mail Real sender provenance (per OQ-2b) and resolve `senderTenantId` server-side from `message.from` against persisted `mailboxes` / `aliases` / `domains` (handling `personal.domain` → `personal_custom` temporary subdomain lookup).
  4. If the message is from an external non-Mail-Real sender, unauthenticated (under OQ-2b Option A), or same-tenant (`senderTenantId === ctx.actor.tenantId`, per OQ-2c), do **NOT** create an abuse report — return `202 Accepted` `{ accepted: true }`.
  5. Otherwise, compute `dedupeKey = sha256("recipient_report:" + ownMailbox.id + ":" + message.id)` and call `recordAbuseReport({ tenantId: senderTenantId, source: "recipient_report", kind: body.kind, dedupeKey, details: { reportedVia: "mail_recipient", messageIdHash: sha256(message.id) } })` via `src/modules/platform/index.ts`. Duplicate calls hit `UNIQUE(dedupe_key)` and return `202 Accepted` `{ accepted: true }` idempotently.
- **Success Response (`202 Accepted`):**
  ```json
  { "accepted": true }
  ```
  *(Zero sender tenant ID, sender tenant name, report ID, or existence indicator is ever returned.)*
- **Error Responses:** `401 UNAUTHORIZED`, `403 FORBIDDEN` / `ACCOUNT_BLOCKED` / `ACCOUNT_SUSPENDED`, `404 MAILBOX_NOT_FOUND` / `MESSAGE_NOT_FOUND`, `422 VALIDATION_FAILED`, `429 RATE_LIMITED`.

---

## 9. Authentication, Authorization, Security, and Tenant Isolation

- **Admin Queue Isolation:** Zero customer routes expose `abuse_reports`. Every `/admin/v1/abuse-reports*` route enforces `requireStaff` (rejects customer JWTs with `403`, missing/invalid tokens with `401`, disabled staff with `403`, `mustChangePassword = true` with `403 STAFF_PASSWORD_CHANGE_REQUIRED`) + `requireStaffCan("abuse.read" | "abuse.report" | "abuse.manage")`. `finance` and `sales` receive `403`.
- **Recipient Endpoint Isolation:** Caller cannot supply `tenantId`, `mailboxId`, or `senderEmail`. Message lookup runs exclusively against the authenticated user's own mailbox (`findOwnMailboxForWebmail(ctx.actor.tenantId, ctx.actor.userId)`). Response `{ accepted: true }` never reveals whether the sender is a Mail Real tenant or whether an abuse report was created or deduplicated.
- **Tenant Scoping:** `AbuseReport` is NOT in `PLATFORM_GLOBAL_MODELS` in `src/core/db/tenant-scope.ts`; admin/system repositories use plain `db` with explicit predicates.
- **No Actor/Source Spoofing:** `handledBy` and `actorStaffId` always come from `ctx.actor.staffId`. `POST /admin/v1/abuse-reports` hardcodes `source = "staff"`.
- **Allowed `(source, kind, tenantId)` Invariants:**
  - `fbl_complaint` → `kind = "spam"`, `tenantId` required.
  - `recipient_report` → `kind ∈ {"spam", "phishing"}`, `tenantId` required.
  - `auto_detection` + `fraud_signup` → `tenantId` MUST be `null` (OQ-3B).
  - `auto_detection` + `payment_abuse` → `tenantId` required.
  - `staff` → any of the 4 kinds, `tenantId` required (verified against `findTenantBasicInfoById` → `404` if unknown).
- **Audit Trail (`FR-ADM-02`, `BR-21`):** Every staff create, dismiss, and act writes an `audit_log` row atomically inside the same TX with `actorStaffId`, `tenantId` (`null` for unassociated reports), `before`, and `after`.
- **PII Hygiene (`BR-26`):** `ip_hash` stores an HMAC-SHA256 digest (not raw IP); `details`, logs, and outbox payloads carry IDs, enums, hashes, and counts only — never customer emails, subjects, bodies, phones, raw IPs, or card numbers.

---

## 10. Concurrency Risks, Invariants, Locking (`L1` → `L8`), Constraints, and Retry Strategy

| Shared Resource & Invariant | Possible Race Condition | Locking & DB Constraint Strategy | Deadlock / Retry & Idempotency |
|---|---|---|---|
| **Single decision on `abuse_reports`:** Only an `open` report may transition to `dismissed` or `actioned`, at most once. | Two staff click `dismiss` and `act` simultaneously on the same open report. | Inside `db.$transaction`: `SELECT ... FROM abuse_reports WHERE id = ? FOR UPDATE`, verify `status === 'open'` (else `409 ABUSE_REPORT_ALREADY_HANDLED`), verify `tenant_id IS NOT NULL` for `block` (else `409 ABUSE_REPORT_NO_TENANT`), then conditional `UPDATE abuse_reports SET status = ?, handled_by = ?, handled_at = ?, note = ? WHERE id = ? AND status = 'open'` asserting `affectedRows === 1`, plus `audit_log` + `outbox_events` in the same TX. Backed by DB CHECK `abuse_reports_handled_status_chk`. | Single-row PK lock (`abuse_reports` outside `L1–L8`) → deadlock-free. Second caller gets deterministic `409`. |
| **Send FBL complaint atomicity & dedupe (`OQ-1A`):** Exactly one `abuse_reports` row per unique `send_events(complained)` row; never partial commit. | Duplicate MTA delivery result or BullMQ retry after partial failure / deadlock. | Runs inside `DeliveryResultService.applyInTransaction` (`tx`) AFTER `insertEvent` (`UNIQUE(message_id, dedupe_key)`). Duplicate delivery results hit `1062`/`P2002` at Step 3 and throw `DuplicateResultSignal` before `recordAbuseReportInTx` runs. Any failure after Step 3 rolls back BOTH `send_events` and `abuse_reports` together. | Strictly atomic & retry-safe via `send_events` unique gate + `withDeadlockRetry`. |
| **Recipient report idempotency (`OQ-2B`):** Reporting the same message twice from the same mailbox creates at most one `abuse_reports` row. | Recipient double-clicks "Report Spam" concurrently. | Deterministic `dedupe_key = sha256("recipient_report:" + mailboxId + ":" + messageId)` with MySQL `UNIQUE INDEX abuse_reports_dedupe_key_uq`. Second concurrent `INSERT` catches `P2002`/`1062` and returns `{ created: false }` → uniform `202 Accepted`. | Strictly DB-enforced; zero duplicate reports or duplicate outbox events. |
| **Personal `spam_suspended_at` & MailServer composition (`FR-PER-20`, `OQ-5B`):** Set once when empty at `>= 3` open spam reports; cleared iff `0` open spam reports remain; never overrides independent `tenants.status` restrictions. | (a) Concurrent `created` and `dismissed` outbox deliveries; (b) `spam_suspended_at` cleared right after admin blocks tenant; (c) Billing activates `past_due` tenant while `spam_suspended_at` is set; (d) DB commits but MailServer push fails. | Both `personal` handlers run in `db.$transaction`: acquire `SELECT tenant_id, spam_suspended_at FROM personal_accounts WHERE tenant_id = ? FOR UPDATE` FIRST, re-check `countOpenAbuseReports(tx, tenantId, "spam")`, apply conditional `UPDATE`, and write `personal.spam_suspension_changed` in the SAME TX. `mail.apply-account-state` uses coalesced job enqueueing (`enqueueCoalescedSyncJob`), re-reads BOTH fresh `tenants.status` AND fresh `personal_accounts.spam_suspended_at`, and pushes `resolveEffectiveMailAccountState(...)` to `MailServer.setAccountState`. | Single-row PK lock on `personal_accounts` serializes `created` and `dismissed`. Outbox retry + BullMQ retry + hourly drift reconciliation guarantee eventual MailServer convergence without losing independent restrictions. |
| **Tenant blocking (`§25`):** `platform.abuse_report_actioned` sets `tenants.status = 'blocked'` idempotently. | Relay delivers `platform.abuse_report_actioned` twice. | `identity`'s critical listener runs `db.$transaction(tx => changeStatus(tx, { tenantId, to: "blocked", ... }))`. Already-`blocked` → `noop` (no second audit/event/alert); `deleted` → `refused` (logged, returns cleanly). | 100% idempotent; `team_alerts.dedupe_key` adds DB-level alert dedupe. |
| **Auto-detection deduplication (`OQ-8b`, pending):** Avoid duplicate open `fraud_signup` / `payment_abuse` rows under concurrent bursts. | Two blocked signups or two failed webhooks cross the threshold simultaneously. | If **OQ-8b Option 1** approved: MySQL `VIRTUAL` generated column `open_auto_key` + `UNIQUE` enforces strict DB-level dedupe (`P2002` → `{ created: false }`). If Option 2: best-effort pre-check only (explicitly NOT strictly race-free). | Documented honestly; never claim strict dedupe without Option 1 DB constraint. |

- **InnoDB Lock Order (`L1` → `L8`):** No new transaction combines locks across `L1 domains`–`L8 mailbox_filters_state`. Every new lock is a single-table PK lock (`abuse_reports`, `personal_accounts`, or `tenants`).

---

## 11. Error Handling, Logging, and Background-Job Behavior

- **Error Codes:**
  - `404 ABUSE_REPORT_NOT_FOUND`, `404 NOT_FOUND` (unknown tenant on staff report), `404 MAILBOX_NOT_FOUND` / `404 MESSAGE_NOT_FOUND` (recipient report).
  - `409 ABUSE_REPORT_ALREADY_HANDLED` (non-open report), `409 ABUSE_REPORT_NO_TENANT` (block attempted on `tenant_id = NULL` report).
  - `403 PERSONAL_SPAM_SUSPENDED` (Personal webmail send while `spam_suspended_at IS NOT NULL`), `403 ACCOUNT_BLOCKED` (§25 blocked tenant), `403 FORBIDDEN` (wrong role / customer token on admin route).
  - `422 VALIDATION_FAILED` (bad enum/UUID/cursor/unknown keys/outbound folder reported).
  - `429 RATE_LIMITED` (recipient report rate limit exceeded).
- **MailServer Sync Failure, Retry, and Reconciliation (`OQ-5B`):**
  1. **Outbox failure:** `personal.spam_suspension_changed` commits atomically with `personal_accounts.spam_suspended_at`. If Redis/BullMQ enqueue throws, the critical listener rejects → outbox relay retries automatically.
  2. **MailServer transient failure:** `handleApplyAccountStateJob` throws on MailServer errors → BullMQ retries with exponential backoff (5 attempts on `QUEUE_NAMES.PROVISIONING`), re-reading fresh DB state on each attempt.
  3. **Post-exhaustion drift recovery:** Extend the existing hourly `mail-reconcile-domain-routing` maintenance sweep with a lightweight `reconcilePersonalSpamSuspendedMailState` pass that compares `mailServer.getAccountState(tenantId)` (if supported) against `resolveEffectiveMailAccountState(...)` for spam-suspended Personal tenants and enqueues `mail.apply-account-state` on drift.
- **Auto-Detection Non-Blocking Failure Handling:**
  - In `signupGuard`, `fraud_signup` threshold evaluation/creation is wrapped in `try/catch` + `logger.warn` so an abuse-telemetry DB hiccup never masks the `400`/`429`/`403` signup refusal.
  - In `kashier-webhook.jobs.ts`, failed payment recording + `payment_abuse` check run inside the webhook processing flow with full idempotency (`processed_at` + `kashier_transaction_id`).

---

## 12. Automated Testing Strategy

### 12.1 Unit, Service, Route, Event & Concurrency Tests (Offline Jest in Stage 2)
1. **`src/modules/platform/abuse/abuse.service.test.ts`:**
   - All 4 sources (`fbl_complaint`/`spam`, `recipient_report`/`spam` & `phishing`, `auto_detection`/`fraud_signup` with `tenantId: null` + `ipHash`, `auto_detection`/`payment_abuse`, `staff`/all kinds) write `abuse_reports` + `platform.abuse_report_created` atomically.
   - Rejects invalid `source`/`kind` pairings and rejects `tenantId: null` for any source/kind other than `auto_detection` + `fraud_signup`.
   - `recipient_report` duplicate `dedupeKey` (`P2002`) is idempotent (no second row, no second outbox event).
   - Auto-detection deduplication tests matching confirmed `OQ-8b` choice.
   - Admin list filtering (`status`, `source`, `kind`, `tenantId`, `hasTenant=false`), newest-first ordering, composite cursor pagination, malformed cursor `422`, and tenant/staff hydration (`tenant: null` when `tenantId === null`).
   - `dismiss` works for both tenant-linked and `tenantId = null` reports; sets `handledBy`, `handledAt`, `note`, writes `audit_log` (`actorStaffId`, `before`, `after`) + `platform.abuse_report_dismissed`.
   - `act(block)` sets `actioned`, `handledBy`, `handledAt`, `note`, writes `audit_log` + `platform.abuse_report_actioned`; **refuses `tenantId = null` with `409 ABUSE_REPORT_NO_TENANT`** (no state change, no audit, no event).
   - Refuses handling already-`dismissed` or `actioned` reports with `409 ABUSE_REPORT_ALREADY_HANDLED`.
   - Concurrency test: simultaneous `dismiss` and `act` on the same open report — exactly one succeeds and the other gets `409`.
2. **`src/modules/platform/abuse/abuse.routes.test.ts`:**
   - `401` unauthenticated, `403` customer token (tenant isolation), `403` for `finance` & `sales` on all routes, `403` for `support` on `/dismiss` and `/act` while `200`/`201` on `GET` & `POST /abuse-reports`, `200`/`201` for `super_admin` and `deliverability` on all routes (OQ-6B).
   - `.strict()` Zod validation failures → `422`.
3. **`src/modules/mail/messages/message.report.test.ts` (and `message.service.test.ts`):**
   - Authenticated recipient reports received Mail Real message as `spam` or `phishing` → `202 { accepted: true }`, calls `recordAbuseReport` with server-derived `senderTenantId` and deterministic `dedupeKey`.
   - Unsupported kind (`fraud_signup`, `payment_abuse`) or unknown body fields (`tenantId`, `senderEmail`) → `422 VALIDATION_FAILED`.
   - Non-existent or other user's message ID → `404 MESSAGE_NOT_FOUND`.
   - Own `sent` / `drafts` message → `422`.
   - External non-Mail-Real sender, unauthenticated sender (OQ-2b Option A), same-tenant sender (OQ-2c), and repeated report of same message → all return identical `202 { accepted: true }` with zero sender leakage and zero duplicate reports.
   - Rate limit exceeded → `429 RATE_LIMITED`.
   - Webmail `sendMessage` rejected with `403 PERSONAL_SPAM_SUSPENDED` (before quota reservation!) when `isPersonalSpamSuspended(tenantId) === true`, while `listMessages` / `getMessage` continue working.
4. **`src/modules/personal/personal.events.test.ts` & `src/modules/mail/mail.jobs.test.ts` (`FR-PER-20` & OQ-5B Composition):**
   - Personal tenant reaches `abuse.personal_spam_threshold` (`3`) → sets `spam_suspended_at` once + emits `personal.spam_suspension_changed(suspended: true)` → `mail.apply-account-state` pushes `{ incoming: "accept", sending: "off" }` while `tenants.status` stays `active`.
   - Subsequent spam report when `spam_suspended_at` already set → timestamp preserved, no duplicate event.
   - Dismissing 1 of 3 open spam reports (2 remain open) → `spam_suspended_at` stays set, sending stays `off`.
   - Dismissing the final open spam report (0 remain open) → clears `spam_suspended_at = null` + emits `personal.spam_suspension_changed(suspended: false)` → `mail.apply-account-state` restores `{ incoming: "accept", sending: "on" }` when `tenants.status` is `active`/`trial`/`past_due`.
   - **Interaction with other restrictions:**
     - Personal tenant is BOTH `spam_suspended_at != null` AND `tenants.status = 'blocked'` (or `'restricted'` / `'suspended'`): dismissing the last spam report clears `spam_suspended_at`, re-runs `mail.apply-account-state`, and `sending` **STAYS `"off"`** (and `incoming` stays `"temporary_reject"` for `blocked`/`suspended`)!
     - Personal tenant is `past_due` AND `spam_suspended_at != null`, then pays invoice (`tenants.status -> 'active'`): `mail.apply-account-state` runs and `sending` **STAYS `"off"`** until spam suspension is cleared!
   - Running both `personal` handlers twice produces identical state.
   - Actioned report leaves `spam_suspended_at` in place.
5. **`src/modules/identity/identity.events.test.ts`:**
   - `platform.abuse_report_actioned` (`action: "block"`) → calls `changeStatus(..., to: "blocked")`, writes `audit_log` + `identity.tenant_status_changed` → triggers `handleTenantStatusChangedForTeamAlert` (`FR-ADM-04` `account_blocked` team alert) → tenant's next request through `requireStatus` gets `403 ACCOUNT_BLOCKED`.
   - Running handler twice → second run is a `noop` (identical state, no duplicate audit/alert).
   - `deleted` tenant → refused cleanly without throwing.
6. **Intake tests:**
   - `src/modules/send/events/event.service.test.ts`: `complained` delivery result creates one `fbl_complaint`/`spam` report inside the same TX; duplicate delivery result (`UNIQUE(message_id, dedupe_key)`) does NOT create a second report; DB error rolls back both `send_events` and `abuse_reports` atomically.
   - `src/modules/identity/auth/signup-guard.service.test.ts`: repeated blocked sign-ups reaching `5` in `60m` create `auto_detection`/`fraud_signup` with `tenantId: null` and `ipHash` (never attached to another tenant on the same IP).
   - `src/modules/billing/kashier-webhooks/kashier-webhook.jobs.test.ts`: repeated `FAILURE` webhooks reaching `5` in `60m` create `auto_detection`/`payment_abuse`; replayed/retried `FAILURE` webhook does NOT inflate count; `succeeded`/`pending` payments do NOT count.
7. **Settings & permissions tests:** `setting.schemas.test.ts`, `permissions.test.ts`.

### 12.2 Permitted Stage 2 Static Checks vs. Deferred Pre-PR Gate Checks
- **Permitted in Stage 2:** `npx prisma validate`, `npm run check:circular` (`0` cycles), `npm run lint`, targeted Jest suites, `npm run typecheck` (reporting any blocks due to ungenerated Prisma Client types for `AbuseReport` / `Payment.createdAt`).
- **Deferred to Separately Approved Pre-PR Verification Gate:** `prisma migrate deploy`, `prisma generate`, `npm run db:seed`, full `npm run typecheck`, and real MySQL/Redis integration tests verifying CHECK constraints, FKs, `payments.created_at` rolling window, `VIRTUAL` generated column uniqueness (if OQ-8b Option 1), and `FOR UPDATE` locks.

---

## 13. Documentation Deliverables (Stage 2)

1. `AGENT/features/abuse-reports/IMPLEMENTATION_REPORT.md` (with all required sections + 4 mandatory history sections).
2. `AGENT/PR/abuse-reports.md` (10-section PR description, no link to `IMPLEMENTATION_PLAN.md`).
3. `AGENT/features/abuse-reports/HANDOFF.md` (12-section handoff).
4. `AGENT/api/testing/abuse-reports-api.md` (exact Admin + Recipient HTTP contracts).
5. `AGENT/project-context/` updates (`MODULE_DEPENDENCIES.md`, `BACKGROUND_JOBS_AND_EVENTS.md`, `API_ARCHITECTURE.md`, `DATABASE_ARCHITECTURE.md`).
6. `docs/postman/Mail-Real all team.postman.json` (minimal targeted updates for the 5 Admin routes + 1 Recipient route, preserving all existing team work, validated as valid JSON).

---

## 14. Implementation Order and Dependencies (Stage 2 — After Explicit Approval)

0. **Prerequisite Check:** Confirm resolution of `OQ-7b`, `OQ-8b`, `OQ-3b`, `OQ-2b`, `OQ-2c`, and confirm whether `feat/mail-webmail-messages` has been merged into `origin/main` before branching.
1. **Branch creation:** Fetch `origin/main` and create the exact user-provided feature branch from `origin/main` (preserving all unrelated working-tree changes and stashes).
2. **Database & Seed preparation:** Update `prisma/schema/{platform,identity,billing}.prisma`, create SQL migration, update `prisma/README.md`, `prisma/seed/platform.seed.ts`, and `setting.schemas.ts`.
3. **Core contracts:** Update `src/core/events/events.ts`, `src/core/auth/permissions.ts`, and `src/core/errors/{error-codes,messages.ar,messages.en}.ts`.
4. **Platform abuse module:** Implement `src/modules/platform/abuse/*` and export intake/count primitives from `src/modules/platform/index.ts`.
5. **Identity & Personal event handlers:** Implement `identity` `platform.abuse_report_actioned` listener + `findStaffSummariesByIds`, and `personal` `platform.abuse_report_created` / `platform.abuse_report_dismissed` listeners + `isPersonalSpamSuspended`.
6. **Mail integration & Recipient endpoint (`OQ-5B` + `OQ-2B`):** Implement composed `resolveEffectiveMailAccountState`, coalesced `enqueueApplyAccountStateJob`, `personal.spam_suspension_changed` critical listener, hourly drift reconciler, webmail pre-send guard, and `POST /api/v1/mail/messages/:id/report`.
7. **Intakes (`OQ-1A`, `OQ-3B`, `OQ-4A`):** Wire `fbl_complaint` in `send/events/event.service.ts`, `fraud_signup` (`tenantId: null`) in `identity/auth/signup-guard`, and `payment_abuse` (`payments.created_at` rolling window) in `billing/kashier-webhooks`.
8. **Composition roots:** Wire `src/apps/api.ts`, `src/apps/wire-personal-deps.ts`, and `src/apps/worker.ts`.
9. **Tests & Verification:** Add/run all Jest suites and permitted offline checks (`prisma validate`, `check:circular`, `lint`).
10. **Documentation & Postman:** Complete all Stage 2 docs + Postman JSON validation, update `HANDOFF.md`, and stop before any DB command, `prisma generate`, commit, or push.

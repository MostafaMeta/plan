# Implementation Plan — Platform Abuse & Fraud Queue (`abuse_reports`)

**Feature Folder:** `AGENT/features/platform-abuse-reports/`  
**Plan Revision:** v2 (Stage 1 Plan Revision — incorporates user-confirmed Q1–Q6 and full architecture/security review)  
**Status:** Stage 1 — Plan Revision Complete; **Awaiting Explicit User Review of Remaining Open Questions (`OQ-1`–`OQ-12`) & Explicit Stage 2 Approval**  
**Approved Target Branch (for Stage 2 only — NOT yet created):** `feat/platform-abuse-fraud-queue` (from fetched `origin/main`, isolated Git worktree preferred)  
**Target Modules:** `src/modules/platform/` (`abuse/`), `src/modules/identity/` (event handler, `signup_attempts` fraud detector, public read helpers), `src/modules/personal/` (event handlers, `spam_suspended_at` ops), `src/modules/mail/` (safe composable `mail.apply-account-state` + coalesced enqueue), `src/modules/billing/` (`payments.created_at`, Kashier failed-payment detector), `src/modules/send/` (`fbl_complaint` intake in `DeliveryResultService.applyInTransaction`), `src/apps/` (composition-root DI & worker wiring)

---

## 1. Scope, Requirements, and Acceptance Criteria

### 1.1 Business Goal
Centralize abuse and fraud signals — Send FBL complaints, recipient spam/phishing reports, automated detection of repeated blocked sign-ups and repeated declined payments, and staff-filed reports — into one `/admin/v1` moderation queue (BRD §16, Desktop Screen `11.11`). Staff review open reports and either dismiss them or act on them (blocking tenant-attributed accounts per BRD §25 so sending and meetings stop and login/requests show "contact support", Screen `13.3`). Personal accounts reported for spam up to the configured threshold (3 open spam reports) are automatically marked with `personal_accounts.spam_suspended_at` and paused on `MailServer` safely without overriding independent restrictions (`FR-PER-20`), pending manual review; dismissing the last open spam report clears `spam_suspended_at` and recomputes effective `MailServer` state safely.

### 1.2 Requirements Checklist
1. **Shared `abuse_reports` table & downward platform intake (`Req 1–2`, Q1=A, Q2=B):**
   - Prepare `abuse_reports` table & Prisma model, including approved schema deviations for nullable `tenant_id` and IP-level signup fraud representation (see §3.1 & §7).
   - Export the single downward intake API through `src/modules/platform/index.ts`.
   - Wire Send FBL complaint intake (`source: "fbl_complaint"`, `kind: "spam"`) into `DeliveryResultService.applyInTransaction` atomically with `send_events` deduplication (Q1=A).
2. **All Five Intake Paths (`Req 3`, Q1–Q3, Q5):**
   - `fbl_complaint` (`kind = spam`) — atomic inside Send delivery-result complaint transaction.
   - `recipient_report` (`kind = spam | phishing`) — through the same platform intake function and `POST /api/v1/abuse-reports` using secure server-side message/sender verification (Q3=A; see critical architecture gap in §2.2 & `OQ-5`).
   - `auto_detection` (`kind = fraud_signup`) — 5 qualifying blocked attempts in 60 minutes from `signup_attempts` (§16, `FR-VWR-07`, `L-14`, Q2=B, Q5), with IP-level privacy-preserving representation and no false attribution to unrelated tenants on shared NAT/IP.
   - `auto_detection` (`kind = payment_abuse`) — 5 distinct failed payment attempts in 30 minutes persisted via `payments.created_at` (§16, Q5=B).
   - `staff` (`kind = spam | phishing | fraud_signup | payment_abuse`) — staff-filed report via admin endpoint (see `OQ-2`, `OQ-6`).
3. **Personal Account Automatic Spam Suspension & Safe MailServer Pause (`Req 4`, `FR-PER-20`, Q5, Q6(2)=B):**
   - Threshold: `3` open `spam` reports (`abuse.personal_spam_report_threshold`).
   - `platform` writes `platform.abuse_report_created` to `outbox_events` in the same DB transaction; `personal` reacts asynchronously in the worker, sets `personal_accounts.spam_suspended_at` only if `NULL`, and triggers composable `MailServer` state sync (`mail.apply-account-state`) so outbound sending pauses without altering `tenants.status` or overriding other restrictions.
   - On dismissal of a Personal `spam` report, `personal` clears `spam_suspended_at = NULL` only when 0 other open `spam` reports remain, and re-runs `mail.apply-account-state` which recomputes effective state from authoritative DB state (never blindly resuming an independently `restricted`, `suspended`, `blocked`, `cancelled`, or `deleted` account).
   - All handlers are idempotent (safe to run twice).
4. **Admin Queue (`Req 5`, §16, Screen `11.11`, Q4=A):**
   - Behind `requireStaff` + `requireStaffCan(...)`:
     - `abuse.read`: `super_admin`, `deliverability`, `support`
     - `abuse.manage`: `super_admin`, `deliverability` (`support`, `finance`, `sales` explicitly denied)
   - List filtered by `status`, `source`, `kind`, `tenantId`, and attribution type (`tenant` vs `ip`), cursor-paginated, newest first (`ORDER BY created_at DESC, id DESC`).
   - Detail endpoint for a single report by `id`.
   - `platform` NEVER imports `identity` or joins `tenants` / `staff_users`; display metadata is hydrated via composition-root DI in `src/apps/api.ts`.
5. **Staff Decisions & Post-Commit Cross-Module Actions (`Req 6`, §16, §25, `BR-21`, `FR-ADM-02`):**
   - Only `open` reports can be handled (`SELECT ... FOR UPDATE`; non-open → `409 ABUSE_REPORT_ALREADY_HANDLED`).
   - **Dismiss:** sets `status = dismissed`, `handled_by = staffId`, records `staff.abuse_report_dismissed` audit row (with `reason`), emits `platform.abuse_report_dismissed`.
   - **Act (block):** tenant-attributed reports only (`tenant_id IS NOT NULL`; IP-only reports cannot trigger a tenant block — see `OQ-3`). Sets `status = actioned`, `handled_by = staffId`, records `staff.abuse_report_actioned` audit row (with `action` and `reason`), emits `platform.abuse_report_actioned`. `identity` worker listener invokes `changeStatus(tx, { tenantId, to: "blocked", reason, actor: { kind: "staff", staffId } })`, which writes its own distinct `identity.tenant_status_changed` audit row and emits `identity.tenant_status_changed`.
   - API response clearly reflects eventual consistency (never claiming the tenant is already blocked before the worker applies it; see §5 & §11).
6. **Preserved Unchanged Behavior (`Req 7`, `BR-18`, `FR-DLV-02`):**
   - Send `suppressions` (`BR-18`) and Send health auto-pause (`FR-DLV-02`) stay untouched.
7. **Team Alert (`Req 8`, `FR-ADM-04`, Q6(1)=A):**
   - Reuse existing `identity.tenant_status_changed` (`to === "blocked"`) → `handleTenantStatusChangedForTeamAlert` → `TeamAlertCause = "account_blocked"` (no duplicate alert cause).
8. **Automated Jest Coverage (`Req 9`):**
   - Covers every intake source/kind, atomic replay/deduplication safety, concurrent auto-report race, `FR-PER-20` threshold + safe MailServer pause/resume (including coexistence with independent `restricted`/`suspended`/`blocked` statuses), non-open decision refusal, tenant-less IP report handling, RBAC allow/deny for every staff role, customer token rejection (`401`/`403`), double-execution idempotency of every event handler, and distinct audit rows.

### 1.3 Acceptance Criteria
1. A Send complaint, a secure recipient report, repeated qualifying blocked sign-ups (5 in 60m), and repeated distinct failed payments (5 in 30m) each appear in the admin queue with the right `source`, `kind`, and accurate subject attribution (`tenant_id` or IP-level representation).
2. A Personal tenant reaching 3 open `spam` reports gets `spam_suspended_at` set once and its `MailServer` sending paused; dismissing the open spam report(s) clears `spam_suspended_at` and resumes `MailServer` **only** if no independent tenant restriction remains active.
3. Acting on a tenant-attributed report with `block` transitions `tenants.status` to `blocked` via the worker `identity` listener (using `changeStatus`), causes the account's next request/login to return `403 ACCOUNT_BLOCKED` ("contact support"), and raises the existing `account_blocked` team alert.
4. Every dismiss and action writes a moderation `audit_log` row with the staff member as actor, and a tenant status change writes its distinct `identity.tenant_status_changed` audit row.

---

## 2. Review Findings & BRD / Schema Lessons References

### 2.1 Authoritative References Reviewed
- **BRD v1.8 (`AGENT/foundation/brd_extracted.txt`):** §5.2 (staff roles), §16 (`الإساءة والاحتيال`, `FR-ADM-02`, `FR-ADM-04`), §17 (Egyptian Data Protection Law 151/2020, isolation), §25 (`Blocked / مُعلّق إداريًا`), `FR-PER-20`, `FR-VWR-07`, `L-14`, `BR-18`, `BR-21`, `BR-26`, `FR-DLV-02`.
- **Schema Lessons (`AGENT/foundation/schema_lessons.txt`, lines 5332–5371, 5455–5473):** `platform.abuse_reports` (7 baseline columns), `personal.personal_accounts.spam_suspended_at`, `identity.tenants.status`, `identity.signup_attempts`, `billing.payments`.
- **Backend Architecture (`AGENT/foundation/architecture.txt` §§4–5, 11–13):** Downward-only module imports; transactional outbox (`outbox_events`) for lower-to-higher notifications; composition-root DI in `src/apps/api.ts` and `src/apps/worker.ts`.
- **Desktop Screens (`AGENT/foundation/MailReal-Desktop-Complete.html`):** Screen `11.11` (`الإساءة والاحتيال`), `8.9`, `10.1`, `13.3` (`حساب معلّق إداريًا`).

### 2.2 Verified Codebase Findings (Cross-Checked Directly Against Source Files)

1. **`send/events` complaint transaction (`src/modules/send/events/event.service.ts`, lines 286–414):**
   - `DeliveryResultService.applyInTransaction` runs inside a single DB transaction (`withDeadlockRetry`), locks `send_messages`, inserts `send_events` (`UNIQUE (message_id, dedupe_key)` — duplicates abort with `DuplicateResultSignal`), updates message status, updates `suppressions`, updates `send_usage_daily` + `send_health_daily` + `send_health_message_days`, and writes `send.event_created` to `outbox_events`.
   - Currently makes **zero** calls to `platform` for abuse reporting. Wiring `createAbuseReportInTx(tx, ...)` here on `result.type === "complained"` is atomic and naturally replay-safe.
   - *Subtle finding (`OQ-1`):* One Send message with multiple recipients can produce multiple distinct complaints (one per complaining recipient); each distinct `send_events` row creates one `fbl_complaint` report (consistent with Req 1: *"a report for every Send complaint"*).
2. **`signup_attempts` write paths & IP privacy (`src/modules/identity/`):**
   - `SignupAttemptResult` enum (`prisma/schema/identity.prisma:341–348`) has 6 values: `created`, `blocked_ip_limit`, `failed_otp`, `blocked_cap`, `blocked_captcha`, `blocked_duplicate`.
   - Blocked attempts are written from **four distinct sites** (NOT only `signupGuard.check()`!):
     - `src/modules/identity/auth/signup-guard.service.ts` (`blocked_captcha`, `blocked_ip_limit`, `blocked_cap`)
     - `src/modules/identity/auth/auth.service.ts:955,973,992` (`blocked_duplicate` via `this.repository.recordSignupAttempt`)
     - `src/modules/identity/auth/viewer-auth.service.ts:189,205,221` (`blocked_duplicate`, `failed_otp` on 5th wrong OTP)
     - `src/modules/identity/personal/personal.repository.ts:481` (`failed_otp` on 5th wrong OTP)
   - **`blocked_cap` is a global platform Personal Free cap (`FR-PER-19`), NOT user fraud** — counting it would falsely flag legitimate users whenever the platform marketing cap is full.
   - Existing hashing convention: `trial_fingerprints` uses unsalted SHA-256 (`src/core/utils/company.ts`). For IP addresses (only `2^32` IPv4 values), unsalted SHA-256 is trivially reversible via brute force; **keyed HMAC-SHA256** using a domain-separated HKDF subkey derived from `ENCRYPTION_KEY` (same HKDF pattern as `src/config/send-tracking-keys.ts`) prevents offline IP reversal while supporting deterministic lookup and DB deduplication.
3. **CRITICAL GAP FOR Q3 — No Received-Message Store Exists for Personal / Workspace Mail (`prisma/schema/mail.prisma`, `send.prisma`, `mail-server.interface.ts`):**
   - Inspected all 22 models in `prisma/schema/mail.prisma` and all 26 models in `prisma/schema/send.prisma`, plus the entire `MailServer` interface (`src/integrations/mail-server/mail-server.interface.ts`).
   - **`mail.prisma` contains ZERO message/inbox tables** (mail bodies and received messages live solely on the external MailServer/IMAP, which currently only has `FakeMailServer` and no `getMessage`/`verifyMessage` API).
   - **`send.prisma` (`send_messages`) contains ONLY outbound Send API transactional emails** — NEVER Personal or Workspace mail!
   - Therefore, while a `send_messages.id` lookup can verify a Send API message's recipient (`to/cc/bcc`) and sender tenant (`send_messages.tenant_id`), **existing DB tables CANNOT verify a Personal-sender or Workspace-sender message** without either a signed opaque `reportToken` minted by Webmail/MTA or a new `MailServer` verification contract. This missing dependency is explicitly surfaced as **`OQ-5`** rather than implementing an insecure `senderEmail` shortcut.
4. **CRITICAL GAP FOR Q5 — `payments` Table Has No `created_at` & Backfill Hazard (`prisma/schema/billing.prisma`, `kashier-webhook.jobs.ts`):**
   - `Payment` (`billing.prisma:248–267`) has `paidAt DateTime?` (`NULL` on `failed`/`pending` rows) and **no `createdAt` column**.
   - `upsertPayment` (`kashier-webhook.jobs.ts:174–213`) deduplicates by `UNIQUE(kashier_transaction_id)` and never downgrades `succeeded`, but currently does NOT distinguish a newly recorded failure from a duplicate webhook replay on an already-`failed` row — must be refactored to return `{ payment, newlyFailed }`.
   - `dunning.service.ts#attemptSavedCardCharge` (lines 760–803) records saved-card failures in `dunning_events` ONLY, not `payments` (until a Kashier webhook arrives).
   - **Backfill hazard:** Making `payments.created_at` `NOT NULL DEFAULT CURRENT_TIMESTAMP(3)` without careful backfill would stamp all historical `failed` rows with the migration timestamp, instantly triggering false `payment_abuse` reports! A nullable `created_at DATETIME(3) NULL DEFAULT CURRENT_TIMESTAMP(3)` (backfilling `succeeded` rows from `paid_at` if desired, leaving historical `failed`/`pending` rows `NULL` — never inventing timestamps!) avoids false positives and requires no blocking table rewrite (`OQ-7`).
5. **CRITICAL ARCHITECTURE FINDING FOR Q6(2) — `MailServer.setAccountState` & Safe Composable Pause/Resume (`mail.jobs.ts`, `mail.queue.ts`, `mail.events.ts`, `mailbox.personal.ts`):**
   - `personal_accounts.spam_suspended_at` is currently selected in `account.repository.ts` and **not read or enforced anywhere else in the codebase**.
   - `MailServer.setAccountState(tenantId, { incoming, sending })` is a stateless desired-state push invoked in **one single place**: `mail.jobs.ts#handleApplyAccountStateJob` (line 574), which currently derives state solely from `tenants.status` via `mapTenantStatusToMailAccountState(status)`.
   - **Conflict if done naively:** (a) Calling `setAccountState(..., { sending: "on" })` on spam-suspension clear would **blindly resume** an independently `restricted`/`suspended`/`blocked`/`cancelled`/`deleted` account; (b) Conversely, if `handleApplyAccountStateJob` ignores `spam_suspended_at`, a billing renewal (`past_due -> active`) would **blindly resume** a still-spam-suspended Personal account!
   - **Safe Composable Design:** Inject `isPersonalSpamSuspended(tenantId)` into `mail.jobs.ts` from `wire-personal-deps.ts` (zero circular deps), compute effective state as the strictest combination of `tenants.status` AND `personal_accounts.spam_suspended_at`, and upgrade `enqueueApplyAccountStateJob` to use `enqueueCoalescedSyncJob` (`src/modules/mail/mail.queue.ts:98–109`) so an in-flight job can never leave stale state behind.
6. **CRITICAL OUTBOX FINDING (`src/core/events/outbox-relay.ts`, lines 29–89):**
   - `outbox-relay.ts` has **no retry limit and no dead-letter queue**: any `subscribeCritical` handler that throws halts `processOutboxBatch()` for that tick and retries the exact same oldest row every 2s indefinitely — blocking all newer outbox events across the platform if an error is permanent!
   - Therefore, critical abuse listeners MUST catch and handle permanent/terminal conditions (`tenant_id IS NULL`, missing tenant, `deleted` tenant, non-Personal tenant) without throwing (logging + optional alert/audit), and throw ONLY on transient DB/queue/infrastructure errors (`OQ-12`).
7. **MYSQL DEDUPLICATION HAZARD WITH NULLABLE `tenant_id` (`Checklist #3`):**
   - In MySQL, `NULL != NULL` in `UNIQUE` indexes, so `UNIQUE (tenant_id, source, kind, ...)` would **fail** to deduplicate concurrent IP-only (`tenant_id IS NULL`) auto-detection reports!
   - A `VIRTUAL` generated column `open_auto_dedupe_key` combining `kind` with either `t:<tenant_id>` or `ip:<subject_ip_hash>` (non-NULL ONLY when `status = 'open' AND source = 'auto_detection'`) with a `UNIQUE` index provides atomic DB-level race protection for **both** tenant-attributed and IP-only reports, while automatically releasing on `dismissed`/`actioned`!
8. **SPAM THRESHOLD WEAPONIZATION RISK (`Checklist #5` -> `OQ-10`):**
   - Without tracking `reporter_user_id` and/or `source_ref` (message identifier), one malicious user could submit 3 reports on the same message or same Personal sender and automatically pause that Personal user's MailServer sending under `FR-PER-20`!
9. **Working-Tree State Preserved:**
   - Current workspace is on `feat/personal-meeting-rules` (`15d92d7`) with pre-existing unrelated modification `M docs/postman/Mail-Real all team.postman.json`. Preserved completely untouched in Stage 1.

---

## 3. Confirmed Decisions History & Remaining Unresolved Questions

### 3.1 User-Confirmed Decisions (Q1–Q6 — Locked, Do Not Re-Ask)

| ID | Topic | Confirmed Decision | Design Impact |
|---|---|---|---|
| **Q1** | Send FBL complaint intake | **Option A** | Call shared `platform/index.ts#createAbuseReportInTx(tx, { tenantId, source: "fbl_complaint", kind: "spam" })` inside `DeliveryResultService.applyInTransaction` on `result.type === "complained"`. Atomic with `send_events`; replay-safe via `UNIQUE(message_id, dedupe_key)`. |
| **Q2** | Signup fraud attribution | **Option B** | Do **NOT** attribute IP-based signup incidents to the most recently created tenant on that IP. Make `abuse_reports.tenant_id` **nullable**, add privacy-preserving `subject_ip_hash` (keyed HMAC-SHA256) + structured non-PII `details`, clearly distinguish tenant-attributed vs IP-level reports across schema, service, admin API, and tests. |
| **Q3** | Recipient report endpoint | **Option A (Secure Identification Required)** | Include `POST /api/v1/abuse-reports` (`spam` \| `phishing`) with strict auth, rate limits, uniform anti-enumeration response, and `abuse_reports.tenant_id = reported sender's tenant` (never reporter's tenant). Do **NOT** trust client `tenantId` or `senderEmail` alone — must use trusted `messageId` or signed opaque report token; missing Personal/Workspace message store documented as `OQ-5`. |
| **Q4** | Staff RBAC | **Option A** | `abuse.read`: `super_admin`, `deliverability`, `support`. `abuse.manage` (dismiss, block): `super_admin`, `deliverability`. Support cannot dismiss or block; `finance` and `sales` denied both. |
| **Q5** | Detector thresholds & payment storage | **Thresholds confirmed; Payment Option B** | `platform_settings`: Personal spam = **3 open spam reports**; Blocked signups = **5 qualifying blocked attempts / 60 min**; Failed payments = **5 distinct failed attempts / 30 min**. Add **`payments.created_at`** (no Redis as authoritative payment history); count only distinct newly failed payment records. |
| **Q6(1)** | Team alert (`FR-ADM-04`) | **Option A** | Reuse existing `identity.tenant_status_changed` → `TeamAlertCause = "account_blocked"` path (`super_admin` + `support`, messaging app, deduped). Keep moderation audit distinct from tenant status-change audit. |
| **Q6(2)** | Personal spam suspension | **Option B (Safe Pause/Resume Required)** | On reaching 3 open spam reports: set `personal_accounts.spam_suspended_at` AND pause `MailServer` safely via composable `mail.apply-account-state` (recomputing effective state from `tenants.status` + `spam_suspended_at`, never altering `tenants.status` to `blocked`, and never blindly resuming when another restriction is active). |

---

### 3.2 Remaining Unresolved Questions (**OPEN — Require Explicit User Decision Before Stage 2**)

Every item below was uncovered during the mandatory deep review. None of these recommendations have been silently promoted to approved business rules.

#### `OQ-1` — Multiple Complaints on One Multi-Recipient Send Message (`fbl_complaint`)
- **What is unclear:** If one Send message is sent to 10 recipients and 3 complain, each has a unique `send_events` row (`UNIQUE (message_id, dedupe_key)`). Should each distinct recipient complaint create its own `abuse_reports` row (3 rows), or should `fbl_complaint` be deduplicated to 1 report per `message_id`?
- **Options:**
  - **A (Recommended):** 1 report per distinct `send_events(type='complained')` row (matches Requirement 1: *"adds a report for every Send complaint"* and preserves complaint volume signal).
  - **B:** At most 1 `fbl_complaint` report per `message_id` (requires `source_ref` column + unique constraint).
- **Impact:** Determines complaint count visibility in Screen `11.11` and DB constraints.

#### `OQ-2` — Schema Deviations on `abuse_reports`: `details`, `note`, `handled_at`, and IP Visibility for Staff Investigation
- **What is unclear:** Under Q2=B, we are already deviating from Schema Lessons' 7 columns to add nullable `tenant_id` and `subject_ip_hash` (`CHAR(64)`). Four related persistence/privacy decisions remain:
  1. **Staff investigation of IP-only reports (`details`):** A raw 64-hex HMAC hash alone cannot tell staff whether two incidents are from the same ISP/subnet or how many attempts occurred. Storing non-PII `details JSON NULL` (e.g., `{ blockedCount, windowMinutes, resultsBreakdown, maskedIp: "197.x.x.0/24" }`) gives Screen `11.11`'s "التفاصيل" column real investigative data without storing raw IP PII. Should `details` include a masked subnet hint (`/24` IPv4, `/48` IPv6), hash-only, or raw IP?
  2. **`handled_at DATETIME(3) NULL`:** Needed both for admin UI display ("when was it handled") AND to safely reset the auto-detection window after dismissal (`OQ-9`).
  3. **Staff-filed report `note` (on `POST /admin/v1/abuse-reports`):** Should staff be able to supply an optional `note` persisted in `audit_log.after.note` (or a dedicated `abuse_reports.note` column), OR remove `note` from the request schema so nothing is silently discarded?
  4. **Moderation `reason` (on `dismiss` / `action`):** Persisted in `audit_log.after.reason` (and passed to `changeStatus` on `block`). Should `abuse_reports` itself stay without a `reason` column (keeping it in `audit_log` only), or also store `resolution_note` on `abuse_reports`?
- **Options:**
  - **A (Recommended):** Add `subject_ip_hash CHAR(64) NULL`, `handled_at DATETIME(3) NULL`, and strictly non-PII `details JSON NULL` (containing counts, window, result breakdown, and `/24` or `/48` masked subnet hint — **no raw IP**); persist staff `reason` (on dismiss/action) and optional `note` (on staff report creation) in `audit_log.after` (and expose `details`, `subjectIpHash`, `handledAt` in DTO; do NOT accept any unpersisted field).
  - **B:** Also add `note VARCHAR(500) NULL` on `abuse_reports` so staff notes show directly in the queue DTO without querying `audit_log`.
  - **C:** Minimal columns (`tenant_id NULL`, `subject_ip_hash`, `handled_at` only; remove `note` from `POST /admin/v1/abuse-reports` and omit `details`).
- **Impact:** Directly governs the hand-written migration, Prisma model, DTO shape, privacy compliance (`BR-26` / Law 151/2020), and Screen `11.11` usability.

#### `OQ-3` — Permitted Staff Moderation Actions on IP-Only (`tenant_id IS NULL`) Reports
- **What is unclear:** For an IP-only `fraud_signup` report (`tenant_id IS NULL`), `action: "block"` cannot block a tenant because no tenant exists. What moderation actions should staff be able to take on a tenant-less report?
- **Options:**
  - **A (Recommended):** Reject `action: "block"` on `tenant_id IS NULL` reports with `422` (`ABUSE_REPORT_NO_TENANT_TO_BLOCK`), allow `dismiss` (`status = dismissed`), AND allow `action: "acknowledge"` (sets `status = actioned`, `handled_by`, `handled_at`, writes `audit_log`, emits no tenant-block event — for cases where ops handled the IP at firewall/WAF/rate-limit level).
  - **B:** Allow ONLY `dismiss` on `tenant_id IS NULL` reports (`POST .../action` always returns `422` when `tenant_id IS NULL`).
  - **C:** Add a new platform IP-blocklist table / signup IP ban action (out of current BRD/Schema Lessons scope — NOT recommended without separate spec).
- **Impact:** Prevents broken `actioned` reports that silently fail to block anything, and clarifies Screen `11.11` behavior for IP-only rows.

#### `OQ-4` — Exact Qualifying `signup_attempts.result` Values for `fraud_signup`
- **What is unclear:** `SignupAttemptResult` has 5 non-`created` values in `prisma/schema/identity.prisma`: `blocked_ip_limit`, `blocked_captcha`, `blocked_duplicate`, `blocked_cap`, `failed_otp`.
  - `blocked_cap` is the platform-wide Personal Free signup budget cap (`FR-PER-19`), NOT user abuse — MUST be excluded.
  - `failed_otp` is written ONLY on the 5th wrong OTP lockout (429), not single typos — could still be user error OR OTP brute-force.
  - `blocked_duplicate` covers both trial-fingerprint reuse (`TRIAL_ALREADY_USED`, strong `L-14` abuse signal) and existing company/viewer-email collisions.
- **Options:**
  - **A (Recommended):** Count `["blocked_ip_limit", "blocked_captcha", "blocked_duplicate"]` (3 explicitly blocked abuse/evasion signals; excludes `created`, `blocked_cap`, and `failed_otp`).
  - **B:** Count `["blocked_ip_limit", "blocked_captcha", "blocked_duplicate", "failed_otp"]` (also counts 5th-attempt OTP lockouts).
  - **C:** Count `["blocked_ip_limit", "blocked_captcha"]` only (strictest anti-false-positive set; excludes `blocked_duplicate` collisions).
- **Impact:** Determines sensitivity vs. false positives on shared NATs and user mistakes.

#### `OQ-5` — **CRITICAL ARCHITECTURAL DEPENDENCY (Q3):** Secure Message Verification for `POST /api/v1/abuse-reports`
- **What is unclear / Missing dependency verified in codebase:**
  - `prisma/schema/mail.prisma` has **NO received-messages table** (Personal & Workspace mail bodies/headers live exclusively on the external MailServer, which is currently `FakeMailServer` and has no message-lookup method).
  - `prisma/schema/send.prisma` (`send_messages`) stores **ONLY outbound Send API messages** — NEVER Personal or Workspace mail!
  - Per confirmed Q3, we MUST NOT trust client-supplied `senderEmail` or `tenantId`.
- **Options:**
  - **A (Recommended — Dual Trusted Verification: Signed Opaque `reportToken` + `send_messages` `messageId`):**
    1. Define an AES-256-GCM / HMAC-SHA256 signed opaque `reportToken` (reusing the `send-tracking-keys.ts` key-ring pattern, carrying `{ messageId, senderTenantId, recipientEmail, exp }`) minted by the MailServer/Webmail layer when rendering a received message. `POST /api/v1/abuse-reports` accepts `{ reportToken, kind: "spam" | "phishing" }` (or `{ messageId, kind }`), verifies signature + expiry + `recipientEmail === callerVerifiedEmail` + `senderTenantId !== callerTenantId`, and derives `tenant_id = senderTenantId`. Covers **Personal, Workspace, AND Send** securely! *(Backend provides the verifier + token-mint helper for tests/Webmail integration; Webmail/MTA production minting is an external integration dependency.)*
    2. Also support `{ messageId, kind }` directly against `send_messages` (verifying `callerVerifiedEmail` is in `to_addresses`/`cc_addresses`/`bcc_addresses` and `send_messages.status` is post-acceptance, deriving `tenant_id = send_messages.tenant_id`).
  - **B (Send API `messageId` only for now):** `POST /api/v1/abuse-reports` accepts `{ messageId, kind }` and verifies ONLY against `send_messages`. Personal/Workspace mail recipient reporting stays programmatic-only via `platform/index.ts#createAbuseReport` until Webmail/MTA exists. *(Gap: Personal spam reports cannot arrive via `POST /api/v1/abuse-reports` yet.)*
  - **C (Extend `MailServer` interface with `verifyReceivedMessage(recipientAddress, messageId)`):** Add a new `[REAL-MS]` adapter method implemented in `FakeMailServer` that verifies the message exists in the caller's mailbox and returns its verified sender tenant.
- **Impact:** Directly determines how `POST /api/v1/abuse-reports` is validated, secured, and tested for Personal vs. Send senders without any `senderEmail` spoofing hole.

#### `OQ-6` — Staff Permission for Filing Manual Reports (`POST /admin/v1/abuse-reports`)
- **What is unclear:** Confirmed Q4 grants `abuse.read` to `super_admin`, `deliverability`, `support` and `abuse.manage` to `super_admin`, `deliverability`. Which permission guards `POST /admin/v1/abuse-reports` (`source = "staff"`)?
- **Options:**
  - **A (Recommended):** Guard with `abuse.read` (or a dedicated `abuse.create` granted to `super_admin`, `deliverability`, `support`) so Support agents handling customer tickets can escalate an account into the abuse queue while still being blocked from dismissing or blocking.
  - **B:** Guard with `abuse.manage` (`super_admin` and `deliverability` only) so `support` is strictly read-only on all `/admin/v1/abuse-reports*` routes.
- **Impact:** Controls whether Support can escalate abuse from tickets into the queue.

#### `OQ-7` — `payments.created_at` Nullability, Backfill Policy & Non-Kashier Declined Charges (`Q5=B`)
- **What is unclear:**
  1. Existing `payments` rows have `paid_at = NULL` whenever `status IN ('pending', 'failed')`, and no other exact payment-creation timestamp column exists on `payments`. Setting `NOT NULL DEFAULT CURRENT_TIMESTAMP(3)` in MySQL would stamp all historical failed payments with the migration time, causing immediate false `payment_abuse` reports!
  2. Saved-card renewal failures in `dunning.service.ts` write `dunning_events(result='failed')` without inserting a `payments` row (only Kashier webhooks insert `payments(status='failed')`).
- **Options:**
  - **A (Recommended):**
    - Add `created_at DATETIME(3) NULL DEFAULT CURRENT_TIMESTAMP(3)` on `payments` + `INDEX payments_tenant_status_created_idx (tenant_id, status, created_at)`.
    - Migration backfills `UPDATE payments SET created_at = paid_at WHERE paid_at IS NOT NULL` (authoritative timestamp for historical `succeeded` rows ONLY) and leaves historical `failed`/`pending` rows `NULL` (zero fabricated timestamps!).
    - Application sets `createdAt: now` on every new `payments` insert; detector counts `WHERE tenant_id = ? AND status = 'failed' AND created_at IS NOT NULL AND created_at >= (now - 30m)`.
    - Scope `payment_abuse` detection to Kashier `payments(status='failed')` only (excluding scheduled renewal dunning attempts, which run once per day/invoice and are not card-testing fraud).
  - **B:** Backfill historical `failed`/`pending` rows with `invoices.created_at` and make `payments.created_at NOT NULL` (caveat: `invoices.created_at` is an approximation, not the actual payment timestamp).
- **Impact:** Prevents false-positive burst reports on deploy and respects the rule against inventing historical timestamps.

#### `OQ-8` — Personal Spam Suspension (`Q6(2)=B`): Incoming Mail Policy & Non-Mail Access While `spam_suspended_at` Is Set
- **What is unclear:**
  1. **MailServer incoming state:** While `personal_accounts.spam_suspended_at IS NOT NULL` (and `tenants.status` is `active`/`trial`/`past_due`), `sending` is paused (`"off"`). Should `incoming` remain `"accept"` (or `base.incoming`) so the user still receives mail during manual review, OR switch to `"temporary_reject"` (like `suspended`/`blocked`)?
  2. **Dashboard / Meetings / Drive access:** Currently no middleware (`requireAuth`, `requireStatus`, `meetings`, `drive`) reads `personal_accounts.spam_suspended_at`. Should a spam-suspended Personal user still be allowed to sign in, read mail, and use Drive/Meetings while outbound sending is paused (until staff blocks them), OR should any additional HTTP routes return a `403` error while `spam_suspended_at IS NOT NULL`?
- **Options:**
  - **A (Recommended):** MailServer effective state clamps `sending: "off"` while preserving `incoming: base.incoming` (`accept` for active accounts, stricter if tenant status is already `suspended`/`blocked`/`cancelled`/`deleted`), and dashboard/read access stays available until staff blocks the tenant (`tenants.status = 'blocked'`, which stops meetings + login per §25).
  - **B:** Clamp both `sending: "off"` AND `incoming: "temporary_reject"` (strictest of `base.incoming` and `temporary_reject`), while keeping dashboard access until staff blocks.
  - **C:** Also block customer meeting creation / API writes via a new `requireNotSpamSuspended` check (requires new localized error code & middleware hook).
- **Impact:** Defines the exact user-visible behavior of `FR-PER-20` before manual staff review.

#### `OQ-9` — Post-Dismissal Window Reset & Auto-Detection Deduplication Semantics (`Checklist #3 & #4`)
- **What is unclear:**
  1. **Concurrent deduplication:** Confirmed we will enforce atomic DB uniqueness via `VIRTUAL` generated column `open_auto_dedupe_key` (`UNIQUE`), covering both `tenant_id` and `subject_ip_hash` (immune to MySQL's `NULL != NULL` trap).
  2. **Re-opening after dismissal within the same window:** Suppose 5 blocked signups happen at 10:00 → auto report #1 opens → staff dismisses it at 10:10 → a 6th attempt occurs at 10:15 (still within the 60m window). Should that 1 additional attempt immediately open report #2 (because total in last 60m is `6 >= 5`), OR should the count reset to only attempts occurring **after** `last_handled_at` (requiring a fresh independent incident of 5 new attempts)?
- **Options:**
  - **A (Recommended):** Reset the effective window floor to `MAX(now - window, latestHandledAt)` for that `(subject, source='auto_detection', kind)` (using `handled_at` from `OQ-2`), so dismissing a report resolves that incident and a new report is only created if a **new independent threshold breach** (5 new attempts after dismissal) occurs.
  - **B:** Always count the full rolling `[now - window, now]` without resetting on dismissal (1 new attempt after dismissal immediately re-creates a report until the old attempts age out of the 30m/60m window).
- **Impact:** Prevents staff dismissal fatigue when an old burst is still aging out of the window.

#### `OQ-10` — Anti-Weaponization of `FR-PER-20` Spam Threshold (`Checklist #5`)
- **What is unclear:** With threshold = `3` open spam reports, a single malicious user reporting the same message or same Personal account 3 times could auto-pause an innocent Personal account's sending unless prevented.
- **Options:**
  - **A (Recommended):** Add nullable `reporter_user_id CHAR(36) NULL` (FK → `users(id)` `ON DELETE RESTRICT`) and `source_ref VARCHAR(128) NULL` (message ID) to `abuse_reports` with a `VIRTUAL` unique guard preventing duplicate `recipient_report` by the same `(reporter_user_id, source_ref)`, AND count `FR-PER-20` threshold across **distinct reporters** for `recipient_report` (or max 1 open `recipient_report` per `(reporter_user_id, tenant_id)` so 1 user cannot trigger all 3 reports alone; `staff` and `fbl_complaint` reports still count normally).
  - **B:** Deduplicate only by `(reporter_user_id, source_ref)` (1 report per user per message, so 3 different messages from the same sender reported by 1 recipient still reaches 3).
  - **C:** Rely on rate limiting only (no reporter/message tracking columns on `abuse_reports` — vulnerable to slow 3-report weaponization over hours).
- **Impact:** Protects Personal users against targeted denial-of-service on outbound mail.

#### `OQ-11` — Notifications for Personal Auto-Suspension (`FR-PER-20`, `Checklist #14`)
- **What is unclear:** Existing `platform.events.ts` raises `account_blocked` team alerts ONLY on `identity.tenant_status_changed` (`to === "suspended" | "blocked"`). When `FR-PER-20` sets `personal_accounts.spam_suspended_at`, `tenants.status` does **not** change, so no notification or team alert fires unless explicitly added.
- **Options:**
  - **A (Recommended):** No new customer email template or new `TeamAlertCause` unless specified; the open report sits in the admin abuse queue for manual review (and staff blocking triggers `account_blocked` team alert). Optionally log a structured warning/metric.
  - **B:** Send an in-app / email notification to the Personal owner (`personal.spam_suspended` / `personal.spam_unsuspended` bilingual `ar`/`en` templates in `platform.seed.ts`) explaining outbound sending is paused pending review.
  - **C:** Also raise a staff `TeamAlert` (reusing `account_suspended` with `details: { tenantId, reason: "personal_spam_auto_suspend" }`) so `super_admin` + `support` are alerted immediately.
- **Impact:** Determines whether new bilingual notification templates and/or an additional team alert trigger are added.

#### `OQ-12` — Eventual Consistency & Failed/Refused Async Enforcement Visibility (`Checklist #9`)
- **What is unclear:** Because `POST /admin/v1/abuse-reports/:id/action` commits `status = 'actioned'` + outbox event in the API transaction and `identity` runs `changeStatus(to: 'blocked')` asynchronously in the worker:
  - What if the tenant became `deleted` between commit and worker execution (so `changeStatus` returns `refused`), or what if the worker is delayed?
  - Remember `outbox-relay.ts` has no DLQ: a throwing critical handler halts the outbox relay globally, so permanent refusals MUST NOT throw.
- **Options:**
  - **A (Recommended):**
    1. API response for `POST /admin/v1/abuse-reports/:id/action` returns `{ data: { report, enforcement: { action: "block", status: "queued" } } }` (honestly indicating async dispatch — never claiming the tenant is already blocked).
    2. API pre-checks `tenant.status !== 'deleted'` (returns `409 CONFLICT` immediately if already deleted).
    3. If the worker later encounters a terminal refusal (e.g., `deleted` race or missing tenant), it logs an error, emits an `alertSink` operational alert (`abuse_block_enforcement_refused`), and returns cleanly so the outbox relay never wedges.
    4. Admin `GET /admin/v1/abuse-reports` / `/:id` hydrates live `tenant.status`, so the UI immediately sees whether `tenant.status === "blocked"` yet.
  - **B:** Also add `enforcement_status ENUM('pending','applied','failed') NULL` + `enforcement_error VARCHAR(255) NULL` columns on `abuse_reports`, updated by the worker after `changeStatus` completes or refuses, so the admin UI never shows a completed action if enforcement permanently failed.
- **Impact:** Directly addresses Section 5.C (*"Ensure report status and event processing cannot leave the admin UI misleadingly showing a completed enforcement action when enforcement has permanently failed"*). Note: **Option B** directly guarantees UI accuracy for failed enforcement at the cost of 2 small schema columns — please confirm **Option A** or **Option B**!

---

## 4. Existing Functionality and Components to Reuse

- **`src/modules/identity/tenants/tenant-status.service.ts#changeStatus`:** Exact tenant-blocking function used by `AdminCustomerService.block` — handles `tenants.status = 'blocked'`, `status_changed_at`, `audit_log` (`identity.tenant_status_changed`), outbox `identity.tenant_status_changed`, idempotent already-blocked no-op, and terminal `deleted` refusal.
- **`src/modules/platform/platform.events.ts#handleTenantStatusChangedForTeamAlert`:** Already reacts critically to `identity.tenant_status_changed` (`to === "blocked"`) and calls `raiseTeamAlert({ cause: "account_blocked", ... })` (Q6(1)=A).
- **`src/modules/mail/mail.events.ts`, `mail.jobs.ts#handleApplyAccountStateJob`, `mail.queue.ts#enqueueCoalescedSyncJob`:** Existing tenant-level `MailServer.setAccountState` pipeline and coalesced provisioning enqueue helper (extended safely via DI for Q6(2)=B).
- **`src/core/auth/require-status.ts`, `api-key-auth.ts`, `identity/auth/auth.service.ts`:** Already return `403 ACCOUNT_BLOCKED` ("contact support") for blocked tenants.
- **`src/core/auth/staff-auth.ts` (`requireStaff`, `requireStaffCan`) & `src/core/auth/permissions.ts`:** Existing staff auth and RBAC middleware.
- **`src/core/events/outbox.ts` (`outbox.add`) & `src/core/events/event-bus.ts` (`subscribeCritical`):** Transactional outbox + retry-safe critical worker event dispatch.
- **`src/modules/identity/identity.public.ts#findTenantNamesByIds` & `src/modules/identity/index.ts#recordAudit`:** Existing read-only batch hydration and audit writer injected at `src/apps/api.ts`.
- **`src/modules/platform/settings/setting.service.ts#getSetting` & `setting.schemas.ts`:** Existing platform settings reader and Admin PUT Zod registry.
- **`src/core/http/validate.ts`, `rate-limit.ts`, `src/core/errors/app-error.ts`:** Existing Zod validation middleware, Redis rate limiters, and unified bilingual error envelope.
- **`src/modules/personal/accounts/account.repository.ts`, `personal.events.ts`, `src/apps/wire-personal-deps.ts`:** Existing Personal account repository, worker listener, and composition-root DI wiring.

---

## 5. Files/Modules to Create or Modify and Their Responsibilities *(Stage 2 Only — After Approval)*

### 5.1 New Files Planned
- **`prisma/migrations/<timestamp>_platform_abuse_reports_and_payments_created_at/migration.sql`**
  - Creates `abuse_reports` (with nullable `tenant_id`, `subject_ip_hash`, `handled_at`, `details`, optional `reporter_user_id`/`source_ref`/`enforcement_status` per `OQ-2`/`OQ-10`/`OQ-12`, `VIRTUAL` `open_auto_dedupe_key` + `UNIQUE`, CHECK constraints, indexes, `RESTRICT` FKs) AND adds `payments.created_at` + index `(tenant_id, status, created_at)` (per Q5=B & `OQ-7`).
- **`src/modules/platform/abuse/abuse.types.ts`** — Enum const tuples, domain record & DTO types (explicitly separating tenant-attributed vs IP-level attribution).
- **`src/modules/platform/abuse/abuse.schemas.ts`** — `.strict()` Zod schemas for admin list/get/create/dismiss/action and customer `POST /api/v1/abuse-reports` (shape finalized per `OQ-2`, `OQ-3`, `OQ-5`).
- **`src/modules/platform/abuse/abuse.ip-hash.ts`** — Privacy-preserving keyed HMAC-SHA256 IP normalizer/hasher (HKDF subkey from `ENCRYPTION_KEY`) + masked subnet formatter (`/24` IPv4, `/48` IPv6) — never logs raw IP.
- **`src/modules/platform/abuse/abuse.repository.ts`** — Parameterized `Prisma.sql` repository (runs cleanly before `prisma generate`, supports `SELECT ... FOR UPDATE`, keyset cursor `(created_at DESC, id DESC)`, `P2002` handling on `open_auto_dedupe_key`, latest `handled_at` lookup).
- **`src/modules/platform/abuse/abuse-intake.service.ts`** — Pure downward intake exported through `src/modules/platform/index.ts` (`createAbuseReportInTx`, `createAbuseReport`, `createAutoDetectedAbuseReportIfNotOpen`, `countOpenSpamReportsInTx`, `findLatestHandledAutoReportAt`).
- **`src/modules/platform/abuse/abuse.service.ts`** — DI-wired admin moderation & customer recipient-report service (zero imports of `identity`/`mail`/`send`).
- **`src/modules/platform/abuse/abuse.controller.ts` & `abuse.routes.ts`** — Express controllers & `createAdminAbuseRoutes` / `createCustomerAbuseRoutes` factories (mounted directly in `src/apps/api.ts`, NOT exported from `platform/index.ts`).
- **`src/modules/billing/payments/payment-abuse.detector.ts`** — DB-backed (`payments.created_at`) 30-minute failed-payment detector calling `platform/index.ts#createAutoDetectedAbuseReportIfNotOpen`.
- **`src/modules/identity/auth/fraud-signup.detector.ts`** — DB-backed (`signup_attempts`) 60-minute qualifying-blocked-signup detector using keyed IP hash and calling `platform/index.ts#createAutoDetectedAbuseReportIfNotOpen` with `tenantId: null` (never falsely attributing to latest created tenant!).
- **Jest Unit, Route, Concurrency & Event Handler Test Suites:**
  - `src/modules/platform/abuse/abuse-intake.service.test.ts`
  - `src/modules/platform/abuse/abuse.service.test.ts`
  - `src/modules/platform/abuse/abuse.routes.test.ts`
  - `src/modules/identity/identity.events.abuse.test.ts`
  - `src/modules/identity/auth/fraud-signup.detector.test.ts`
  - `src/modules/personal/personal.events.abuse.test.ts`
  - `src/modules/billing/payments/payment-abuse.detector.test.ts`
  - Extensions to `src/modules/send/events/event.service.test.ts`, `src/modules/mail/mail.jobs.test.ts`, `src/modules/billing/kashier-webhooks/kashier-webhook.jobs.test.ts`.

### 5.2 Existing Files Planned to Modify *(Stage 2 Only)*
- `prisma/schema/platform.prisma`, `prisma/schema/identity.prisma`, `prisma/schema/billing.prisma`, `prisma/seed/platform.seed.ts`, `prisma/README.md`
- `src/core/events/events.ts`, `src/core/auth/permissions.ts`, `src/core/db/tenant-scope.ts`, `src/core/errors/{error-codes,messages.ar,messages.en}.ts`
- `src/modules/platform/settings/setting.schemas.ts`, `src/modules/platform/index.ts`
- `src/modules/identity/identity.public.ts`, `src/modules/identity/identity.events.ts`, `src/modules/identity/auth/{signup-guard.repository,signup-guard.service,auth.service,viewer-auth.service}.ts`
- `src/modules/personal/accounts/{account.repository,account.service}.ts`, `src/modules/personal/personal.events.ts`, `src/modules/personal/index.ts`
- `src/modules/mail/mail.jobs.ts`, `src/modules/mail/index.ts` (DI hook `configurePersonalSpamSuspensionChecker` + `enqueueCoalescedSyncJob` for `mail.apply-account-state`)
- `src/modules/billing/kashier-webhooks/kashier-webhook.jobs.ts` (`upsertPayment` returning `{ payment, newlyFailed }`, `createdAt`, post-commit detector with isolated error logging/monitoring)
- `src/modules/send/events/{event.repository,event.service}.ts` (atomic `fbl_complaint` intake on `complained`, Q1=A)
- `src/apps/{api,worker,wire-personal-deps}.ts`

---

## 6. Integrations and Dependencies

```mermaid
flowchart TD
  Send["send/events (Q1=A, atomic TX)"] -->|platform/index.ts| Intake["platform/abuse intake"]
  IdentityDet["identity fraud-signup detector (Q2=B, IP hash, tenantId=null)"] -->|platform/index.ts| Intake
  BillingDet["billing payment-abuse detector (Q5=B, payments.created_at 30m)"] -->|platform/index.ts| Intake
  CustomerApi["POST /api/v1/abuse-reports (Q3=A, verified message/token -> senderTenantId)"] --> AbuseSvc["platform/abuse service (DI)"]
  AdminApi["/admin/v1/abuse-reports* (Q4=A RBAC)"] --> AbuseSvc
  AbuseSvc --> Intake
  Intake -->|outbox: platform.abuse_report_created| PersonalEv["personal.events.ts (critical, idempotent)"]
  AbuseSvc -->|outbox: platform.abuse_report_dismissed| PersonalEv
  AbuseSvc -->|outbox: platform.abuse_report_actioned| IdentityEv["identity.events.ts (critical, idempotent)"]
  PersonalEv -->|platform/index.ts countOpenSpamReportsInTx| Intake
  PersonalEv -->|DI enqueueCoalescedSyncJob| MailJob["mail.apply-account-state (effective = status + spam_suspended_at)"]
  IdentityEv -->|changeStatus to=blocked| TenantStatus["tenants.status = blocked"]
  TenantStatus -->|outbox: identity.tenant_status_changed| MailJob
  TenantStatus -->|outbox: identity.tenant_status_changed| AlertEv["platform.events.ts -> TeamAlert account_blocked (Q6.1=A)"]
```

- **Zero circular dependencies (`npm run check:circular` = `0` cycles):**
  - `platform/index.ts` exports ONLY downward intake/count primitives (zero imports of higher modules).
  - `platform/abuse/abuse.{service,controller,routes}.ts` receive cross-module callbacks via DI in `src/apps/api.ts`.
  - `mail.jobs.ts` receives `isPersonalSpamSuspended(tenantId)` via DI in `src/apps/wire-personal-deps.ts` (never imports `personal`).
  - `personal` receives `enqueueApplyAccountStateJob(tenantId)` via DI in `src/apps/wire-personal-deps.ts` (never imports `mail`).
  - `identity` and `personal` listen to `platform.abuse_report_*` solely via `src/core/events/event-bus.ts`.

---

## 7. Database and Prisma Schema Changes *(Prepared Only in Stage 2; Never Applied Without Pre-PR Gate)*

### 7.1 `abuse_reports` Schema & Documented Deviations from Schema Lessons
Baseline Schema Lessons defined 7 columns (`id`, `tenant_id NOT NULL`, `source`, `kind`, `status`, `handled_by`, `created_at`). **Deviations required by Q2=B & review findings:**
1. `tenant_id CHAR(36) NULL` — **Nullable** so IP-only `fraud_signup` incidents are never falsely attributed to an unrelated tenant sharing the IP (Q2=B).
2. `subject_ip_hash CHAR(64) NULL` — Keyed HMAC-SHA256 hex digest of normalized IP for IP-level signup fraud correlation & deduplication without raw IP PII (Q2=B).
3. `details JSON NULL` — Non-PII operational summary for admin investigation (`OQ-2`).
4. `handled_at DATETIME(3) NULL` — Decision timestamp for admin display and post-dismissal window reset (`OQ-2`, `OQ-9`).
5. *(Conditional on `OQ-10`)* `reporter_user_id CHAR(36) NULL` + `source_ref VARCHAR(128) NULL` — Anti-weaponization & per-message recipient-report deduplication.
6. *(Conditional on `OQ-12`)* `enforcement_status ENUM('pending','applied','failed') NULL` + `enforcement_error VARCHAR(255) NULL` — Async enforcement tracking.
7. `open_auto_dedupe_key VARCHAR(120) GENERATED ALWAYS AS (...) VIRTUAL` + `UNIQUE INDEX abuse_reports_open_auto_dedupe_uq` — Atomic concurrency-safe open-report deduplication for both tenant-attributed AND IP-only auto-detection reports (immune to MySQL `NULL != NULL`).

**Hand-written MySQL 8.0.16+ CHECK constraints (`ON DELETE RESTRICT ON UPDATE RESTRICT` on all referenced FKs to avoid MySQL error 3823):**
- `abuse_reports_handled_status_chk`: `((status = 'open' AND handled_by IS NULL AND handled_at IS NULL) OR (status IN ('actioned','dismissed') AND handled_by IS NOT NULL AND handled_at IS NOT NULL))`
- `abuse_reports_subject_chk`: `(tenant_id IS NOT NULL OR subject_ip_hash IS NOT NULL)`
- `abuse_reports_tenant_required_sources_chk`: `((source NOT IN ('fbl_complaint', 'recipient_report') AND kind <> 'payment_abuse') OR tenant_id IS NOT NULL)`

### 7.2 `payments.created_at` Addition (Confirmed Q5=B; Backfill per `OQ-7`)
- Add `createdAt DateTime? @default(now()) @map("created_at") @db.DateTime(3)` to `Payment` in `prisma/schema/billing.prisma` (or non-null per `OQ-7`).
- Hand-written SQL:
  - `ALTER TABLE payments ADD COLUMN created_at DATETIME(3) NULL DEFAULT CURRENT_TIMESTAMP(3);`
  - `UPDATE payments SET created_at = paid_at WHERE paid_at IS NOT NULL;` *(leaves historical `failed`/`pending` rows `NULL` — never fabricates timestamps)*
  - `CREATE INDEX payments_tenant_status_created_idx ON payments (tenant_id, status, created_at);`

### 7.3 `platform_settings` Confirmed Defaults (`prisma/seed/platform.seed.ts`, create-if-missing)
- `abuse.personal_spam_report_threshold`: `3`
- `abuse.fraud_signup_blocked_threshold`: `5`
- `abuse.fraud_signup_window_minutes`: `60`
- `abuse.payment_declined_threshold`: `5`
- `abuse.payment_declined_window_minutes`: `30`

### 7.4 Tenant-Scope Registration (`src/core/db/tenant-scope.ts`)
- Because `AbuseReport.tenantId` is nullable and `abuse_reports` is a platform moderation queue (never queried through customer `forTenant(tenantId)`), register `"AbuseReport"` in `PLATFORM_GLOBAL_MODELS` with an explicit security comment stating it is strictly staff/system-only and never exposed to customer reads.

---

## 8. API Endpoints and Validation Changes

### 8.1 Admin Queue Endpoints (mounted under `/admin/v1`)
All routes use `.strict()` Zod schemas via `validate(...)` and restate `requireStaff` + `requireStaffCan(...)`.

| Method | Full Mounted Path | Auth & Permission (Q4=A) | Params / Query / Body | Response |
|---|---|---|---|---|
| `GET` | `/admin/v1/abuse-reports` | `requireStaff`, `requireStaffCan("abuse.read")` | Query: `status?`, `source?`, `kind?`, `tenantId?`, `attribution?` (`tenant \| ip`), `subjectIpHash?`, `limit` (1–100, default 20), `cursor?`. Body: none. | `200` `{ data: { items, nextCursor } }` |
| `GET` | `/admin/v1/abuse-reports/:id` | `requireStaff`, `requireStaffCan("abuse.read")` | Params: `id` (UUID). Body: none. | `200` `{ data: AbuseReportDto }` |
| `POST` | `/admin/v1/abuse-reports` | `requireStaff`, `requireStaffCan(...)` *(per `OQ-6`)* | Body: `{ tenantId: UUID, kind, ... }` *(note field per `OQ-2`)*. `source` forced `"staff"`. | `201` `{ data: AbuseReportDto }` |
| `POST` | `/admin/v1/abuse-reports/:id/dismiss` | `requireStaff`, `requireStaffCan("abuse.manage")` | Params: `id` (UUID). Body: `{ reason?: string (trim, 1..500) }`. | `200` `{ data: AbuseReportDto }` |
| `POST` | `/admin/v1/abuse-reports/:id/action` | `requireStaff`, `requireStaffCan("abuse.manage")` | Params: `id` (UUID). Body: `{ action: "block" \| ... (per OQ-3), reason: string (trim, 3..500) }`. | `200` `{ data: { report: AbuseReportDto, enforcement: { action, status: "queued" } } }` |

### 8.2 Customer Recipient-Report Endpoint (Q3=A; Verification Input Finalized per `OQ-5`)
| Method | Full Mounted Path | Auth & Guards | Body (per `OQ-5`) | Response |
|---|---|---|---|---|
| `POST` | `/api/v1/abuse-reports` | `requireAuth`, `requireStatus("read-only")`, `rateLimitByUser(60_000, 10, "abuse-report-user")`, `rateLimitByIp(60_000, 30, "abuse-report-ip")` | `{ reportToken: string, kind: "spam" \| "phishing" }` and/or `{ messageId: UUID, kind: "spam" \| "phishing" }` — **NEVER** `tenantId` or unverified `senderEmail` | `202` `{ data: { accepted: true } }` (uniform anti-enumeration response) |

---

## 9. Authentication, Authorization, Security, and Tenant Isolation

### 9.1 Tenant Association Semantics (`abuse_reports.tenant_id`)
| Source | `kind` | `tenant_id` Meaning | Nullable? |
|---|---|---|---|
| `fbl_complaint` | `spam` | Tenant that sent the complained-about Send message (`send_messages.tenant_id`). | Never NULL |
| `recipient_report` | `spam \| phishing` | **Reported sender's tenant** (derived strictly from verified message/token — **NEVER** the reporting recipient's tenant!). | Never NULL |
| `auto_detection` | `fraud_signup` | `NULL` for IP-level incidents (with `subject_ip_hash`); tenant ID only when evidence reliably identifies a specific tenant. | **Nullable** |
| `auto_detection` | `payment_abuse` | Tenant owning the failed `payments` rows (`payments.tenant_id`). | Never NULL |
| `staff` | any | Target tenant being reported. | Tenant-specific (`NOT NULL` unless IP-level staff filing is added) |

### 9.2 RBAC Matrix (Confirmed Q4=A)
| Role | `abuse.read` (`GET` list/detail) | `POST /admin/v1/abuse-reports` | `abuse.manage` (`dismiss` / `action`) |
|---|---|---|---|
| `super_admin` | Allowed | Allowed | Allowed |
| `deliverability` | Allowed | Allowed | Allowed |
| `support` | Allowed | *Pending `OQ-6`* | **Denied (`403`)** |
| `finance` | **Denied (`403`)** | **Denied (`403`)** | **Denied (`403`)** |
| `sales` | **Denied (`403`)** | **Denied (`403`)** | **Denied (`403`)** |
| Customer JWT | **Denied (`403`)** | **Denied (`403`)** | **Denied (`403`)** |
| Unauthenticated | **Denied (`401`)** | **Denied (`401`)** | **Denied (`401`)** |

### 9.3 Audit Trail & Privacy (`FR-ADM-02`, `BR-21`, `BR-26`, Law 151/2020)
- **Distinct audit actions (never conflated):**
  1. `staff.abuse_report_created` (`targetType: "abuse_report"`, `actorStaffId`, `tenantId`, `after`)
  2. `staff.abuse_report_dismissed` (`targetType: "abuse_report"`, `actorStaffId`, `tenantId`, `before`, `after` incl. `reason`)
  3. `staff.abuse_report_actioned` (`targetType: "abuse_report"`, `actorStaffId`, `tenantId`, `before`, `after` incl. `action`, `reason`)
  4. `identity.tenant_status_changed` (`targetType: "tenant"`, `actorStaffId`, `tenantId`, `before`, `after` — written separately by `changeStatus` in worker TX when status transitions to `blocked`).
- **IP privacy:** `subject_ip_hash` uses keyed HMAC-SHA256 (`HKDF(ENCRYPTION_KEY, "mailreal/abuse-ip-hash/v1")`); raw IPs are not stored on `abuse_reports` or outbox payloads.

---

## 10. Concurrency Risks, Invariants, Locking (`L1` → `L8`), Constraints, and Retry Strategy

| Invariant | Race Condition | Lock / DB Constraint | Retry & Idempotency |
|---|---|---|---|
| **Single decision per open report** | Two staff members concurrently dismiss and block the same report. | `SELECT ... FOR UPDATE` on `abuse_reports(id)` inside `db.$transaction`; DB CHECK `abuse_reports_handled_status_chk`. | Loser sees non-open status → `409 ABUSE_REPORT_ALREADY_HANDLED`. |
| **At most 1 open auto-detection report per subject** (tenant OR IP) | Concurrent blocked signups or concurrent failed Kashier webhooks cross threshold together. | `VIRTUAL` column `open_auto_dedupe_key` + `UNIQUE INDEX abuse_reports_open_auto_dedupe_uq` (covers both `t:<tenantId>` and `ip:<subjectIpHash>`). | Loser catches `P2002` inside TX and returns `{ created: false }` cleanly (no duplicate row, no duplicate outbox event). |
| **Distinct failed payment counting** | Duplicate Kashier webhook deliveries for the same `kashier_transaction_id`. | `UNIQUE(payments.kashier_transaction_id)` + `upsertPayment` returning `newlyFailed = true` only on initial insert (or `pending -> failed`). | Replays see `newlyFailed = false` and do not re-trigger detector; DB `COUNT(*)` over `payments` is inherently distinct per transaction. |
| **Send FBL complaint atomicity** | Duplicate MTA complaint redelivery. | Inside `DeliveryResultService.applyInTransaction`: `UNIQUE(send_events.message_id, dedupe_key)` rejects duplicates before `createAbuseReportInTx` runs. | Replay aborts with `DuplicateResultSignal`; zero duplicate reports. |
| **Personal `spam_suspended_at` + MailServer state** | Concurrent report creation + dismissal, or billing renewal racing with spam suspension. | Both `personal` listeners lock `personal_accounts(tenant_id)` `FOR UPDATE` inside `db.$transaction`, check `countOpenSpamReportsInTx(tx, tenantId)`, and conditionally set/clear `spam_suspended_at`; post-commit calls `enqueueCoalescedSyncJob` for `mail.apply-account-state`, which recomputes effective `{ incoming, sending }` from live `tenants.status` + `personal_accounts.spam_suspended_at`. | 100% idempotent when run twice; coalesced `-followup` slot guarantees no stale overwrite; clearing spam suspension NEVER resumes an independently `restricted`/`suspended`/`blocked`/`cancelled`/`deleted` account. |
| **Tenant blocking via worker** | Duplicate outbox delivery or concurrent `/admin/v1/customers/:id/block`. | `changeStatus` in isolated `db.$transaction`. | Already `blocked` → no-op; `deleted` → refused cleanly without throwing (prevents outbox relay wedge). |
| **InnoDB Lock Order (`L1` → `L8`)** | Cross-table deadlock. | `abuse_reports` and `personal_accounts` are outside `L1`–`L8` and never combined with `L1`–`L8` locks in the same transaction. | Transient deadlocks retried by outbox relay / `withDeadlockRetry`. |

---

## 11. Error Handling, Logging, and Background-Job Behavior

- **New error codes (bilingual `ar`/`en`):**
  - `ABUSE_REPORT_NOT_FOUND` (`404`)
  - `ABUSE_REPORT_ALREADY_HANDLED` (`409`)
  - `ABUSE_REPORT_NO_TENANT_TO_BLOCK` (`422`) *(when attempting tenant `block` on an IP-only report)*
- **Outbox events (`src/core/events/events.ts`, flat JSON scalars per `outbox.ts`):**
  - `platform.abuse_report_created`: `{ reportId, tenantId, source, kind, createdAt }` (`tenantId: string | null`)
  - `platform.abuse_report_actioned`: `{ reportId, tenantId, source, kind, action, handledByStaffId, reason }`
  - `platform.abuse_report_dismissed`: `{ reportId, tenantId, source, kind, handledByStaffId }`
- **Outbox relay safety (verified `src/core/events/outbox-relay.ts`):**
  - Critical listeners MUST throw ONLY on transient DB/queue errors (so relay retries safely) and MUST handle permanent/terminal states (`tenantId === null`, missing tenant, `deleted` tenant, non-Personal tenant) without throwing, emitting `logger.error` + `alertSink.sendAlert` when an expected enforcement cannot apply (`OQ-12`).
- **Detector failure isolation & monitoring:**
  - `fraud_signup` and `payment_abuse` detectors catch errors so they never break signup refusal responses or Kashier webhook acknowledgements, AND emit both `logger.error` and `alertSink.sendAlert` (`abuse_detector_failed`) so failures are never silently lost.

---

## 12. Automated Testing Strategy *(Stage 2 Offline + Pre-PR Gate Real DB)*

### 12.1 Stage 2 Permitted Offline Tests & Static Checks
1. **Unit & Service Tests:**
   - All 5 intakes (`fbl_complaint/spam`, `recipient_report/spam|phishing`, `auto_detection/fraud_signup` with `tenantId: null` + `subjectIpHash`, `auto_detection/payment_abuse` via `payments.created_at`, `staff/*`).
   - Send complaint replay idempotency (`event.service.test.ts`).
   - Kashier webhook replay idempotency + 5-in-30m threshold (`payment-abuse.detector.test.ts`, `kashier-webhook.jobs.test.ts`).
   - Signup fraud qualifying results filter (`blocked_cap` excluded; 5-in-60m threshold; zero false tenant attribution; keyed IP hash; `fraud-signup.detector.test.ts`).
   - Concurrent auto-report `P2002` deduplication & post-dismissal independent re-trigger (`abuse-intake.service.test.ts`).
   - Personal `FR-PER-20` threshold (3 open spam reports), double-run idempotency, dismiss clear only when 0 open remain, and **safe MailServer pause/resume matrix** (`active` paused & resumed; `restricted`/`suspended`/`blocked`/`cancelled`/`deleted` NEVER resumed when spam suspension clears; billing renewal does NOT resume while `spam_suspended_at` stays set).
   - Identity `platform.abuse_report_actioned` → `changeStatus(to: "blocked")` (distinct `staff.abuse_report_actioned` + `identity.tenant_status_changed` audit rows, double-run idempotency, `deleted` refusal, next request returns `403 ACCOUNT_BLOCKED`, existing `account_blocked` team alert fired).
   - Admin queue filters (`status`, `source`, `kind`, `tenantId`, `attribution`), newest-first cursor pagination, missing/null tenant hydration, non-open `409`, IP-only `block` `422`.
2. **Route & RBAC Security Tests (`abuse.routes.test.ts`):**
   - Explicit allow/deny matrix for `super_admin`, `deliverability`, `support` (can read, denied dismiss/block), `finance` (denied all), `sales` (denied all), customer JWT (`403`), and unauthenticated (`401`).
   - Customer `POST /api/v1/abuse-reports`: verified token/message creates report with `tenant_id = senderTenantId`, rejects self-report / unknown sender with uniform `202`, rejects unverified/forged input, enforces rate limits.
3. **Static & Build Verification:** `npx prisma validate`, `npm run check:circular` (0 cycles), `npm run typecheck`, `npm run lint`, `npm run build`.

### 12.2 Deferred to Separately Approved Pre-PR Verification Gate
- `prisma migrate deploy`, `prisma generate`, `npm run db:seed`, and live MySQL integration tests verifying CHECK constraints, `VIRTUAL` `open_auto_dedupe_key` concurrency uniqueness (including `tenant_id IS NULL`), `payments.created_at` backfill, and `FOR UPDATE` locks.

---

## 13. Documentation Deliverables *(Stage 2 Only)*

- `AGENT/features/platform-abuse-reports/IMPLEMENTATION_REPORT.md` (core + 4 mandatory history sections)
- `AGENT/features/platform-abuse-reports/HANDOFF.md`
- `AGENT/PR/platform-abuse-reports.md` (10-section PR template)
- `AGENT/api/testing/platform-abuse-reports-api.md`
- `AGENT/project-context/` updates (`MODULE_DEPENDENCIES.md`, `BACKGROUND_JOBS_AND_EVENTS.md`, `API_ARCHITECTURE.md`, `DATABASE_ARCHITECTURE.md`)
- `prisma/README.md` (documenting `abuse_reports` CHECKs, `VIRTUAL` dedupe key, `RESTRICT` FKs, and `payments.created_at`)
- `docs/postman/Mail-Real all team.postman.json` (on the isolated feature branch only, validated as clean JSON)

---

## 14. Implementation Order and Dependencies *(Executed Only After Explicit Stage 2 Approval)*

1. Confirm remaining open questions (`OQ-1`–`OQ-12`) and receive explicit Stage 2 approval.
2. Create isolated Git worktree on `feat/platform-abuse-fraud-queue` from fetched `origin/main` (preserving current `feat/personal-meeting-rules` working tree untouched).
3. Prepare Prisma schema updates (`platform.prisma`, `identity.prisma`, `billing.prisma`), hand-written migration SQL, `prisma/README.md`, `platform.seed.ts`, `setting.schemas.ts`, `permissions.ts`, `tenant-scope.ts`, `error-codes.ts`, `messages.{ar,en}.ts`, `core/events/events.ts`.
4. Implement `src/modules/platform/abuse/` (types, schemas, IP HMAC hasher, raw-SQL repository, downward intake exported via `platform/index.ts`, DI service, controllers, routes).
5. Implement safe composable `MailServer` state sync in `src/modules/mail/mail.jobs.ts` (`configurePersonalSpamSuspensionChecker` + `enqueueCoalescedSyncJob`) + `personal` event listeners (`FR-PER-20`) + `identity` event listener (`changeStatus` block) + DI wiring in `src/apps/{api,worker,wire-personal-deps}.ts`.
6. Implement intakes: Send `fbl_complaint` (`event.service.ts`), Identity `fraud_signup` (`fraud-signup.detector.ts` across all qualifying write sites), Billing `payment_abuse` (`upsertPayment` + `payment-abuse.detector.ts`), and Customer `POST /api/v1/abuse-reports` (per confirmed `OQ-5`).
7. Write & run Jest suites + offline static/build checks, update Stage 2 docs + Postman collection, and STOP before any commit, push, or database operation.

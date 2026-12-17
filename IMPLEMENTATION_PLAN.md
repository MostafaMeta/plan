# Implementation Plan — Abuse & Fraud Reports (`abuse_reports`)

**Feature folder:** `AGENT/features/abuse-reports/`  
**Status:** Stage 1 — Awaiting Explicit User Approval  
**Target Modules:** `src/modules/platform/` (`abuse_reports`), `src/modules/identity/` (event handler + `fraud_signup` auto-detection intake + public read helper), `src/modules/personal/` (event handlers for `FR-PER-20`), `src/modules/billing/` (`payment_abuse` auto-detection intake), and (pending OQ-1 confirmation) `src/modules/send/` (`fbl_complaint` intake).

---

## 1. Scope, Requirements, and Acceptance Criteria

### 1.1 Business Goal
Centralize spam complaints, recipient abuse reports, suspicious repeated sign-ups, repeated declined payments, and staff-filed abuse reports into one staff admin queue (`BRD §16 Abuse and fraud`, Screen `11.11`). Staff members review open reports to either **dismiss** them or **act** on them (blocking the account per `BRD §25` via `identity`, raising the `FR-ADM-04` team alert). Personal accounts that reach the configured spam-report threshold are automatically spam-suspended (`personal_accounts.spam_suspended_at`, `FR-PER-20`) while the report stays open for manual review; dismissing a Personal spam report clears `spam_suspended_at` when no other open spam report remains for that tenant.

### 1.2 In-Scope Requirements
1. **Database schema & migration:** Create `abuse_reports` table in `prisma/schema/platform.prisma` and a hand-written SQL migration matching `Mail_Real_Schema_Lessons` (exact columns, enums, foreign keys, CHECK constraint, and query indexes).
2. **Single platform report-creation API (`platform/index.ts`):** Export a single platform function (`recordAbuseReport` / `recordAbuseReportInTx`) to create an `abuse_reports` row with `status = 'open'` and emit a transactional outbox event `platform.abuse_report_created` in the same DB transaction (`Architecture §5, §13`).
3. **All report intakes (`§16`, `FR-VWR-07`, `L-14`):**
   - `fbl_complaint` (`kind: spam`) — Send complaint intake *(see **Finding 2.1 / OQ-1**: currently NOT implemented in `src/modules/send/events/event.service.ts` on `main`)*.
   - `recipient_report` (`kind: spam | phishing`) — through the same platform function *(see **OQ-2** on whether an HTTP endpoint is also needed now)*.
   - `auto_detection` (`kind: fraud_signup`) — triggered on repeated blocked sign-ups recorded in `signup_attempts` against `platform_settings` thresholds *(see **OQ-3** on `tenant_id NOT NULL` vs pre-tenant blocked IPs)*.
   - `auto_detection` (`kind: payment_abuse`) — triggered on repeated declined payments against `platform_settings` thresholds *(see **OQ-4** on `payments` lacking `created_at`)*.
   - `staff` (`kind: spam | phishing | fraud_signup | payment_abuse`) — staff member files a report via the admin API.
4. **Personal automatic spam suspension (`FR-PER-20`):**
   - When a Personal tenant reaches `abuse.personal_spam_threshold` (`platform_settings`) for `kind = 'spam'`, `personal` reacts post-commit via `platform.abuse_report_created` and sets `personal_accounts.spam_suspended_at = now` **only if currently NULL**.
   - The report remains `open` for manual review.
   - Handler is strictly idempotent (safe to run twice).
5. **Admin queue (`§16`, Screen `11.11`):**
   - Behind staff authentication (`requireStaff`) and staff permission checks (`requireStaffCan(...)`, see **OQ-6**).
   - List endpoint filtered by `status`, `source`, `kind`, and `tenantId`, cursor-paginated, newest first (`created_at DESC, id DESC`).
   - Detail endpoint returning a single report by `id`.
   - `platform` MUST NOT join `identity` tables in Prisma/SQL (`Architecture §5`); tenant summary hydration (`name`, `status`, `kind`) is injected at the `src/apps/api.ts` composition root using `identity/index.ts`.
6. **Staff decisions (`§16`, `§25`, `FR-ADM-02`, `BR-21`):**
   - Only an `open` report can be handled (`409` if already `actioned` or `dismissed`; `404` if missing).
   - **Dismiss:** sets `status = 'dismissed'`, `handled_by = staffId`, writes `audit_log` (`actor_staff_id`, `before`, `after`), and emits `platform.abuse_report_dismissed` in the same transaction.
   - **Act:** sets `status = 'actioned'`, `handled_by = staffId`, writes `audit_log` (`actor_staff_id`, `before`, `after`), and emits `platform.abuse_report_actioned` in the same transaction.
   - **Post-commit `identity` handler (`platform.abuse_report_actioned`):** when action is `block`, calls the same `changeStatus(tx, { tenantId, to: "blocked", ... })` function used by `AdminCustomerService.block` (`tenants.status = 'blocked'`; sending & meetings stop; login/requests return `403 ACCOUNT_BLOCKED` "contact support"). Idempotent when run twice.
   - **Post-commit `personal` handler (`platform.abuse_report_dismissed`):** for `kind = 'spam'`, clears `personal_accounts.spam_suspended_at = NULL` when **no other `open` `kind = 'spam'` report exists** for that tenant. On `actioned`, `spam_suspended_at` stays in place. Idempotent when run twice.
7. **Preserved existing responsibilities (explicitly out of scope to modify):**
   - `BR-18`: Send complaints remain permanent on `send.suppressions` (already implemented in `src/modules/send/events/event.service.ts` & `suppression.repository.ts`).
   - `FR-DLV-02`: Automatic Send pause at 5% bounces / 0.3% complaints remains in `src/modules/send/tiers/health.service.ts`.
8. **Team alert (`FR-ADM-04`):**
   - Blocking an account via `changeStatus(..., to: "blocked")` emits `identity.tenant_status_changed`, which ALREADY triggers `handleTenantStatusChangedForTeamAlert` in `src/modules/platform/platform.events.ts` to raise the `account_blocked` team alert via `raiseTeamAlert` (`monitoring-alerts-infrastructure`).
9. **Automated Jest coverage:**
   - Every intake creates one report with the right `source` and `kind`.
   - A Personal tenant reaching the threshold gets `spam_suspended_at` once (not overwritten on subsequent reports).
   - Handling a non-`open` report is refused (`409`).
   - Acting with block sets `tenants.status = 'blocked'` and the tenant's next request gets `403 ACCOUNT_BLOCKED` ("contact support") and raises the `FR-ADM-04` team alert.
   - Dismissing clears Personal `spam_suspended_at` iff no other open `spam` report exists for that tenant.
   - Every event handler executed twice produces the exact same state.
   - Every decision writes one `audit_log` row with `actor_staff_id`, `before`, and `after`.
   - Tenant isolation: customer tokens cannot access admin abuse report endpoints (`401` / `403`).

### 1.3 Acceptance Criteria
1. A Send complaint (`fbl_complaint`/`spam`), a recipient report (`recipient_report`/`spam` or `phishing`), repeated blocked sign-ups (`auto_detection`/`fraud_signup`), and repeated declined payments (`auto_detection`/`payment_abuse`) each appear in the admin queue with the right `source` and `kind`.
2. A Personal tenant reported as a spammer up to the threshold gets `personal_accounts.spam_suspended_at` at once, and dismissing the report clears it when no other open spam report remains.
3. Acting on a report with a block sets `tenants.status` to `blocked`, and the account's next request gets the `ACCOUNT_BLOCKED` ("contact support") answer (and triggers the FR-ADM-04 team alert).
4. Every dismiss and every action writes an `audit_log` row with the staff member as actor (`actor_staff_id`), `before`, and `after`.

---

## 2. Review Findings & Relevant BRD / Schema Lesson References

### 2.1 Verified Repository & Continuity Findings
- **Git state inspected:** Branch `feat/personal-meeting-rules`, HEAD `15d92d7d50618a242f5a43833947c17749324cc1`, with one unrelated tracked modification (`docs/postman/Mail-Real all team.postman.json`) and 11 existing stashes. No prior `AGENT/features/abuse-reports/` folder exists. All existing work and stashes will remain untouched; Stage 2 will branch cleanly from fetched `origin/main` after explicit approval and branch-name confirmation.
- **Finding 1 — Contradiction with Requirement 1 (`send-events` has NO `abuse_reports` call yet):**
  - Inspected `src/modules/send/events/event.service.ts` (`DeliveryResultService.applyInTransaction`, lines 286–415) and `AGENT/features/send-emails/send-events/IMPLEMENTATION_REPORT.md`.
  - When `result.type === "complained"`, `DeliveryResultService` inserts `send_events`, updates `send_messages.status = 'complained'`, inserts permanent `suppressions(reason='complaint')` (`BR-18`), increments `send_usage_daily` & `send_health_daily`, and writes outbox event `send.event_created` (`{ tenantId, eventId, messageId, eventType: "complained" }`).
  - It does **NOT** currently call any `platform` function to create an `abuse_reports` row. Without wiring this path (see **OQ-1**), Acceptance Criterion 1 (*"A Send complaint... appear[s] in the admin queue with the right source and kind"*) would fail.
- **Finding 2 — `abuse_reports` table does not exist yet:**
  - Confirmed absent from `prisma/schema/platform.prisma`, `prisma/migrations/`, and `src/`.
- **Finding 3 — `payments` table has NO `created_at` column:**
  - Inspected `prisma/schema/billing.prisma` (`model Payment`, lines 248–267): columns are `id`, `tenant_id`, `invoice_id`, `kashier_transaction_id`, `method`, `amount_piasters`, `status`, `failure_reason`, `card_last4`, `confirmed_by`, `paid_at`.
  - Failed payments (`status = 'failed'`) are written in `src/modules/billing/kashier-webhooks/kashier-webhook.jobs.ts` (lines 2050–2069) with `paid_at = NULL`. Because `payments` has no `created_at`, rolling-window detection of repeated declined payments requires choosing between adding `payments.created_at`, using a Redis sliding window, or counting via `kashier_webhook_events` (see **OQ-4**).
  - Also note: `billing.payment_failed` is ALREADY typed in `src/core/events/events.ts` (lines 69–73) but is not currently emitted in `kashier-webhook.jobs.ts`.
- **Finding 4 — `signup_attempts` blocked rows have `user_id = NULL`, while `abuse_reports.tenant_id` is `NOT NULL`:**
  - Inspected `src/modules/identity/auth/signup-guard.service.ts` and `prisma/schema/identity.prisma` (`model SignupAttempt`, lines 350–371).
  - Blocked attempts (`blocked_captcha`, `blocked_ip_limit`, `blocked_cap`, `blocked_duplicate`, `failed_otp`) store `ip`, `email`, `phone`, `product`, `result`, `created_at`, and `user_id = NULL`.
  - Only `result = 'created'` rows have a `user_id` (which links to `users.tenant_id`, non-null for `workspace`/`send`/`personal` and `NULL` for `viewer`).
  - Therefore, when repeated blocked sign-ups happen from an IP, a `tenant_id` can only be resolved if that IP has at least one `created` non-viewer signup (e.g., after hitting `signup.ip_daily_cap`), unless `abuse_reports.tenant_id` were nullable (see **OQ-3**).
- **Finding 5 — `personal_accounts.spam_suspended_at` exists in DB/repo but is currently unused:**
  - Inspected `prisma/schema/personal.prisma` (line 28) and `src/modules/personal/accounts/account.repository.ts` (line 28).
  - The column `spam_suspended_at DATETIME(3) NULL` already exists and is selected in `PersonalAccountRow`, with zero writers and zero runtime enforcement checks yet (see **OQ-5**).
  - Converted `personal -> business` tenants retain their `personal_accounts` row (`account.repository.ts` line 74 checks `tenant: { kind: "personal" }`), so `FR-PER-20` handlers must verify the tenant is still `kind = 'personal'`.
- **Finding 6 — `changeStatus` & `FR-ADM-04` team alert already exist and integrate cleanly:**
  - `src/modules/identity/tenants/tenant-status.service.ts#changeStatus` handles `-> blocked` idempotently (`noop` if already `blocked`, `refused` if `deleted`), writes `audit_log` (`identity.tenant_status_changed`), and writes outbox `identity.tenant_status_changed` with `statusChangedAt`.
  - `src/modules/platform/platform.events.ts#handleTenantStatusChangedForTeamAlert` ALREADY subscribes critically to `identity.tenant_status_changed` and calls `raiseTeamAlert({ cause: "account_blocked", dedupeKey: "tenant-status:<tenantId>:blocked:<statusChangedAt>", ... })` (`FR-ADM-04`, routed to `super_admin` + `support`).
  - `src/modules/mail/mail.events.ts` ALREADY listens to `identity.tenant_status_changed` and enqueues `mail.apply-account-state` (`blocked` → `{ incoming: "temporary_reject", sending: "off" }`).
  - `src/core/auth/require-status.ts`, `src/core/auth/api-key-auth.ts`, `src/modules/identity/auth/auth.service.ts`, and `src/modules/meetings/meetings/meeting.routes.ts` ALREADY reject `blocked` tenants with `403 ACCOUNT_BLOCKED` (`"This tenant account has been blocked. Please contact support."` / `"تم حظر هذا الحساب، يرجى التواصل مع فريق الدعم الفني."`).
- **Finding 7 — Staff permissions (`src/core/auth/permissions.ts`) have no `abuse.*` permissions yet:**
  - Currently `customers.block` is `super_admin` only; `deliverability` has `deliverability.monitor`, `sending.pause`, `blocklists.manage`, `ip_pools.manage`, `review_queue.manage`, `infrastructure.read`; `support` has `customers.read`, `tickets.manage`, `customers.impersonate`, etc. (see **OQ-6**).
- **Finding 8 — No webmail/recipient-report HTTP endpoint exists yet:**
  - Inspected `src/modules/mail/` and `src/integrations/mail-server/`. Webmail message endpoints (`AGENT/features/mail/webmail-messages/`) are not implemented yet (see **OQ-2**).

### 2.2 BRD, Schema Lessons, Architecture, and UI References
| Source | Reference | Summary |
|---|---|---|
| `Mail_Real_BRD_v1.8` | `§16 Abuse and fraud` | Unified admin queue for reports, suspicious accounts, repeated sign-ups, repeated declined payments; every admin action recorded by actor. |
| `Mail_Real_BRD_v1.8` | `FR-PER-20` | Automatic suspension of a Personal account reported as a spammer, followed by manual review. |
| `Mail_Real_BRD_v1.8` | `§25 Blocked` | Admin decision for fraud/abuse; sending & meetings stop; login/requests show "contact support" (`ACCOUNT_BLOCKED`). |
| `Mail_Real_BRD_v1.8` | `§5.2 Staff roles` | `super_admin` (all), `deliverability` (monitoring, suspensions, blocklists, review queue), `support` (view accounts/status, tickets, impersonation). |
| `Mail_Real_BRD_v1.8` | `FR-ADM-02`, `BR-21` | Immutable `audit_log` with actor, before, after, timestamp for every admin/security decision. |
| `Mail_Real_BRD_v1.8` | `FR-ADM-04` | Instant team alert (email + messaging app) on account suspended/blocked (`team_alerts`). |
| `Mail_Real_BRD_v1.8` | `FR-VWR-07`, `L-14` | Sign-up abuse protection: per-IP daily limit, CAPTCHA, `signup_attempts` telemetry, fake-company trial spam risk. |
| `Mail_Real_BRD_v1.8` | `BR-18`, `FR-DLV-02` | Complaints stay on suppression list permanently; Send auto-pause at 5% bounces / 0.3% complaints stays in Send Deliverability. |
| `Mail_Real_Schema_Lessons` | `platform.abuse_reports` | 7 columns (`id`, `tenant_id`, `source`, `kind`, `status`, `handled_by`, `created_at`), 2 FKs (`tenants`, `staff_users`). |
| `Mail_Real_Schema_Lessons` | `personal.personal_accounts` | `spam_suspended_at` nullable `timestamptz` for `FR-PER-20`. |
| `Mail_Real_Schema_Lessons` | `identity.signup_attempts` | `ip`, `email`, `phone`, `product`, `captcha_required`, `result`, `user_id`, `created_at`. |
| `Mail_Real_Backend_Architecture` | `§4–5`, `§11`, `§12`, `§13` | `platform` is lowest module; never imports higher modules or joins `identity` tables; communicates upward via post-commit outbox events; thresholds in `platform_settings`; idempotent handlers. |
| `MailReal-Desktop-Complete.html` | Screens `11.11`, `13.3` | Screen `11.11`: Abuse & Fraud queue (Signal, Account, Details, Actions: Block / Suspend / Dismiss / Review). Screen `13.3`: Admin-blocked account notice ("contact support"). |

---

## 3. Confirmed Requirements, Proposed Decisions, and Unresolved Questions

### 3.1 Confirmed Requirements (Non-Negotiable from BRD / Task / Schema Lessons)
- `abuse_reports` enums:
  - `source`: `recipient_report`, `fbl_complaint`, `auto_detection`, `staff`
  - `kind`: `spam`, `phishing`, `fraud_signup`, `payment_abuse`
  - `status`: `open`, `actioned`, `dismissed` (default `open`)
- `platform` exports a single report-creation function (`recordAbuseReport` / `recordAbuseReportInTx`) via `src/modules/platform/index.ts`, writing the report and outbox event atomically.
- `platform` never imports `identity` or joins `tenants`/`staff_users` in SQL/Prisma; tenant names/statuses are hydrated at the `src/apps/api.ts` composition root.
- Only `open` reports can be dismissed or acted upon (`409` on already-handled reports).
- Every decision writes an `audit_log` row with `actor_staff_id`, `before`, and `after`.
- `identity` executes account blocking post-commit via event using the existing `changeStatus(..., to: "blocked")` function.
- `personal` executes `FR-PER-20` spam suspension (`spam_suspended_at` set once when empty) and dismissal clearance (cleared iff no other open `spam` report exists) post-commit via events; `actioned` leaves `spam_suspended_at` intact.
- All event handlers are safe to run twice (idempotent).
- `BR-18` (permanent complaint suppressions) and `FR-DLV-02` (Send health auto-pause) are untouched.
- Customer tokens are rejected on `/admin/v1/abuse-reports*` (`401`/`403`).

### 3.2 Unresolved Questions Requiring User Confirmation

> **Important:** Per `AGENT/TASK_INSTRUCTIONS.md §2.3`, no business rule or schema deviation will be invented silently. Please confirm your choices for **OQ-1 through OQ-8** before approving Stage 1.

#### OQ-1 — Send `fbl_complaint` Intake Gap (Contradiction with Requirement 1)
- **What is unclear:** Requirement 1 states that *"Send events and message logs already adds a report for every Send complaint (`source = fbl_complaint, kind = spam`) through `platform/index.ts`"* and *"This task does not add a second complaint intake."* However, actual inspection of `src/modules/send/events/event.service.ts` (`DeliveryResultService.applyInTransaction`) confirms that **no `abuse_reports` call exists yet** in `send/events`. Without wiring it, Acceptance Criterion 1 (*"A Send complaint... appear[s] in the admin queue with the right source and kind"*) cannot pass.
- **Why it matters:** Determines whether Send complaints actually create `abuse_reports` rows once this task merges.
- **Options:**
  - **Option A (Recommended):** Wire `fbl_complaint` intake in `src/modules/send/events/event.service.ts` inside `DeliveryResultService.applyInTransaction` (calling `recordAbuseReportInTx(tx, { tenantId: message.tenantId, source: "fbl_complaint", kind: "spam" })` from `src/modules/platform/index.ts` strictly when `result.type === "complained"`). Because it executes inside the `UNIQUE(message_id, dedupe_key)` transaction, duplicate MTA delivery results can never create duplicate abuse reports, and `send -> platform` obeys Architecture §5 (0 cycles).
  - **Option B:** Subscribe critically in `src/modules/platform/platform.events.ts` to the existing `send.event_created` outbox event when `payload.eventType === "complained"`. Keeps `send/events` untouched, but without an `event_id`/dedupe column on `abuse_reports`, a relay retry after insert could create a duplicate row.
  - **Option C:** Leave `send/events` untouched and only export `recordAbuseReport` / `recordAbuseReportInTx` from `platform/index.ts` (note: AC 1 for Send complaints would then only be testable via direct calls to `recordAbuseReport` rather than via `DeliveryResultService`).
- **Recommendation:** **Option A** — atomic, duplicate-proof, respects Architecture §5, and satisfies Acceptance Criterion 1 end-to-end.

#### OQ-2 — `recipient_report` Intake Surface (Function Only vs. Also an HTTP Endpoint)
- **What is unclear:** Requirement 3 says: *"`recipient_report` (`kind`: `spam` or `phishing`): through the same platform function, when a recipient reports a message from a Mail Real sender."* Currently, webmail message routes (`AGENT/features/mail/webmail-messages/`) do not exist in code yet.
- **Why it matters:** Clarifies whether this task should only expose the `platform/index.ts` function (for mail/webmail to call once built) or also expose an HTTP endpoint right now.
- **Options:**
  - **Option A (Recommended):** Export `recordAbuseReport` (and `recordAbuseReportInTx`) from `src/modules/platform/index.ts` accepting `source: "recipient_report"` and `kind: "spam" | "phishing"` (rejecting `fraud_signup` / `payment_abuse` for `recipient_report`), and test it directly in Jest. No unrequested customer/public HTTP endpoint is invented before webmail/mail-server intake exists.
  - **Option B:** In addition to Option A, add a rate-limited customer or public HTTP endpoint (e.g., `POST /api/v1/platform/abuse-reports` accepting `{ senderEmail, kind: "spam" | "phishing" }`, resolving `senderEmail` to `tenantId` via injected `mail`/`domains` lookup without leaking tenant existence).
- **Recommendation:** **Option A** — matches Requirement 3 literally (*"through the same platform function"*) and avoids inventing an unspecified HTTP contract ahead of webmail.

#### OQ-3 — `fraud_signup` Auto-Detection vs. `abuse_reports.tenant_id NOT NULL`
- **What is unclear:** `Mail_Real_Schema_Lessons` defines `abuse_reports.tenant_id` as **required (`NOT NULL` FK → `tenants.id`)**, and Requirement 2 requires *"abuse_reports exactly as the schema."* However, blocked rows in `signup_attempts` (`blocked_ip_limit`, `blocked_captcha`, `blocked_cap`, `blocked_duplicate`, `failed_otp`) always have `user_id = NULL`.
- **Why it matters:** When an IP accumulates repeated blocked sign-ups:
  - If that IP previously created at least one tenant (`result = 'created'` with non-null `users.tenant_id`, e.g., hit `signup.ip_daily_cap`), we can resolve that `tenant_id`.
  - If that IP has **never** created a tenant (e.g., a bot failing CAPTCHA repeatedly from a fresh IP), a `NOT NULL` `tenant_id` column physically prevents inserting a row into `abuse_reports`.
- **Options:**
  - **Option A (Recommended — Strict Schema Match):** Keep `abuse_reports.tenant_id CHAR(36) NOT NULL` exactly per Schema Lessons. On each blocked signup attempt in `SignupGuardService` (or `signupGuardRepository.recordAttempt`), when blocked attempts from that `ip` in the rolling window (`abuse.fraud_signup_window_minutes`) reach `abuse.fraud_signup_threshold`, look up the most recently created non-null `tenant_id` from `signup_attempts (result = 'created') JOIN users` for that `ip` (within the window / 24h) and create one `abuse_reports(tenantId, source='auto_detection', kind='fraud_signup')` (deduped if an `open` `auto_detection/fraud_signup` report already exists for that tenant). If no tenant exists for that IP yet, log a structured warning (`fraud_signup_threshold_no_tenant`) and skip insertion.
  - **Option B (Schema Deviation):** Make `abuse_reports.tenant_id` nullable (`CHAR(36) NULL`) so pre-tenant IP-only blocked signup bursts can still be queued (note: deviates from Schema Lessons `مطلوب`, and acting with `block` would have to be refused with `409` when `tenantId` is `null`).
- **Recommendation:** **Option A** — preserves exact Schema Lessons compliance (`Requirement 2`) and guarantees every report in the queue is actionable against a real tenant. *(Also confirm which `signup_attempts.result` values count as "blocked": recommended all blocked/failed non-created results — `blocked_ip_limit`, `blocked_captcha`, `blocked_cap`, `blocked_duplicate`, `failed_otp`, or strictly `blocked_*` excluding `failed_otp`.)*

#### OQ-4 — `payment_abuse` Rolling-Window Detection (`payments` Has No `created_at`)
- **What is unclear:** `payments` in `prisma/schema/billing.prisma` has no `created_at` column (`paid_at` is `NULL` for `status = 'failed'`). Repeated declined payments arrive in `processKashierWebhookJob` (`src/modules/billing/kashier-webhooks/kashier-webhook.jobs.ts`, lines 2050–2069).
- **Why it matters:** Counting all-time failed payments without a time window would falsely flag legitimate long-term customers; counting within a rolling window requires a timestamp source.
- **Options:**
  - **Option A (Recommended — Durable MySQL Window):** Add a non-destructive `created_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)` column and index `(tenant_id, status, created_at)` to `payments` in the migration (backfilled automatically by MySQL `DEFAULT CURRENT_TIMESTAMP(3)`). When `processKashierWebhookJob` commits `upsertPayment(..., status: "failed")`, emit `billing.payment_failed` in the outbox (if desired) and count `payments WHERE tenant_id = ? AND status = 'failed' AND created_at >= now - window`; when `count >= abuse.payment_decline_threshold`, call `recordAbuseReport({ tenantId, source: "auto_detection", kind: "payment_abuse" })` (deduped if an `open` `auto_detection/payment_abuse` report already exists for that tenant). Survives Redis flushes and is 100% testable against DB/repository mocks.
  - **Option B (Zero `payments` Schema Change — Redis Sliding Window):** Keep `payments` untouched and track declined payment timestamps per `tenantId` in a Redis sorted set (`ZADD abuse:payment-declines:<tenantId> <ts> <eventId>`, prune `< now - window`, `ZCARD >= threshold`, `EXPIRE`). Caveat: window counts reset if Redis restarts, and `payments` remains unqueryable by decline time.
- **Recommendation:** **Option A** — durable, auditable, zero Redis-loss edge cases, and tiny non-breaking additive column on `payments`.

#### OQ-5 — Runtime Effect of `personal_accounts.spam_suspended_at` (FR-PER-20)
- **What is unclear:** `personal_accounts.spam_suspended_at` is not currently checked anywhere in `mail`, `send`, or `auth`. Requirement 4 & AC 2 state: *"when a Personal tenant reaches the report threshold (`platform_settings`) with kind spam, the personal module sets `personal_accounts.spam_suspended_at`, only if it is empty. The report stays open for manual review... Dismissing a Personal spam report clears `spam_suspended_at` when no other open spam report exists for that tenant."*
- **Why it matters:** Clarifies whether setting/clearing `spam_suspended_at` should also pause/restore outbound mail sending on the MailServer right now or stay strictly on `personal_accounts.spam_suspended_at`.
- **Options:**
  - **Option A (Recommended — Matches Req 4 & AC 2 Strictly):** The `personal` event handlers set/clear `personal_accounts.spam_suspended_at` only (leaving `tenants.status` unchanged until a staff member manually reviews and acts or dismisses). Export a helper `isPersonalSpamSuspended(tenantId)` from `src/modules/personal/index.ts` for mail/send paths to consult when outbound Personal sending is enforced.
  - **Option B:** In addition to Option A, when `spam_suspended_at` transitions `NULL -> timestamp`, trigger a `mail` MailServer sync to pause outbound sending (`sending: "off", incoming: "accept"`), and when cleared (`timestamp -> NULL`) and `tenants.status` is still active/trial, re-sync sending back on.
- **Recommendation:** **Option A** unless you specifically want `mail.apply-account-state` modified to incorporate `spam_suspended_at` in this PR (Option B).

#### OQ-6 — Staff Permissions Matrix (`§5.2`) for `/admin/v1/abuse-reports`
- **What is unclear:** `src/core/auth/permissions.ts` has no `abuse.*` actions yet. `BRD §5.2` assigns suspensions/reputation to `deliverability`, account visibility/tickets to `support`, and full access to `super_admin`.
- **Why it matters:** Determines which staff roles get `200` vs `403` on read, create, dismiss, and act/block endpoints.
- **Options:**
  - **Option A (Recommended — Granular Read vs. Manage):**
    - `abuse.read` (`GET /abuse-reports`, `GET /abuse-reports/:id`): `super_admin`, `deliverability`, `support`
    - `abuse.manage` (`POST /abuse-reports`, `POST /abuse-reports/:id/dismiss`, `POST /abuse-reports/:id/act`): `super_admin`, `deliverability` (and optionally allow `support` to `POST /abuse-reports` to file a staff report, or keep all writes under `abuse.manage` for `super_admin` + `deliverability`).
    - `finance`, `sales`: denied (`403`) on all abuse endpoints.
  - **Option B (Support Can Also Dismiss & File, Only Super Admin + Deliverability Can Act/Block):**
    - `abuse.read`: `super_admin`, `deliverability`, `support`
    - `abuse.report` (`POST /abuse-reports`): `super_admin`, `deliverability`, `support`
    - `abuse.manage` (`dismiss` & `act`): `super_admin`, `deliverability`
  - **Option C (Support Also Gets Full `abuse.manage`):** `super_admin`, `deliverability`, `support` on all abuse endpoints.
- **Recommendation:** **Option B** (or **Option A** if you prefer only two permission keys: `abuse.read` and `abuse.manage`). Notice how Option B lets Support view the queue and file staff reports when a customer reports abuse in a ticket, while restricting dismiss/block decisions to `super_admin` and `deliverability` per `§5.2`.

#### OQ-7 — `abuse_reports` Exact Columns & Decision Endpoint Actions
- **What is unclear:**
  1. `Schema_Guides/Schema_platform` notes: *"open questions: no `handled_at`, IP, details or note"*, while Requirement 2 says *"abuse_reports exactly as the schema."*
  2. For the "Act" decision, Requirement 6 specifies blocking the account (`tenants.status = blocked`). Should `POST /admin/v1/abuse-reports/:id/act` accept only `{ action: "block", reason?: string }` (default `"block"`), or also allow `{ action: "none" | "block", reason?: string }` (marking `actioned` without blocking when staff took another manual action)?
- **Options:**
  - **Schema — Option A (Recommended):** Exact 7 columns from `Mail_Real_Schema_Lessons` (`id`, `tenant_id`, `source`, `kind`, `status`, `handled_by`, `created_at`). Optional decision `reason` / `note` is recorded in `audit_log.after` (and passed to `changeStatus` as `reason`), keeping `abuse_reports` 100% schema-compliant.
  - **Schema — Option B:** Add nullable `handled_at` and/or `note` / `details` columns (deviates from Schema Lessons).
  - **Act Endpoint — Option A (Recommended):** `POST /admin/v1/abuse-reports/:id/act` accepts `{ action: "block", reason?: string }` (with `"block"` required or defaulting to `"block"`), plus `POST /admin/v1/abuse-reports/:id/dismiss` accepting `{ reason?: string }`.
- **Recommendation:** **Schema Option A** + **Act Endpoint Option A** (separate `/dismiss` and `/act` routes, matching `/review-queue/:id/approve` and `/review-queue/:id/reject`).

#### OQ-8 — `platform_settings` Keys & Default Threshold Values
- **What is unclear:** Requirement 3 & 4 state that threshold values are not in the BRD and live in `platform_settings` as a business decision.
- **Proposed Settings & Defaults (for confirmation):**
  | `platform_settings.key` | Zod Type | Proposed Default | Purpose |
  |---|---|---|---|
  | `abuse.personal_spam_threshold` | `positiveInteger` (`>= 1`) | `3` | Open `kind = 'spam'` reports on a Personal tenant required to set `personal_accounts.spam_suspended_at` (`FR-PER-20`). |
  | `abuse.fraud_signup_threshold` | `positiveInteger` (`>= 1`) | `5` | Blocked sign-up attempts from the same IP within the window before creating `auto_detection` / `fraud_signup`. |
  | `abuse.fraud_signup_window_minutes` | `positiveInteger` (`>= 1`) | `60` | Rolling lookback window (minutes) for repeated blocked sign-ups per IP. |
  | `abuse.payment_decline_threshold` | `positiveInteger` (`>= 1`) | `5` | Declined payments (`status = 'failed'`) for a tenant within the window before creating `auto_detection` / `payment_abuse`. |
  | `abuse.payment_decline_window_minutes` | `positiveInteger` (`>= 1`) | `60` | Rolling lookback window (minutes) for repeated declined payments per tenant. |
- **Also confirm:** Should `auto_detection` intakes (`fraud_signup`, `payment_abuse`) deduplicate against an already-`open` report of the same `(tenantId, source = 'auto_detection', kind)` so repeated bursts do not flood the admin queue? (**Recommended: Yes** — while `fbl_complaint`, `recipient_report`, and `staff` always insert a new row so complaint counts accurately accumulate toward `abuse.personal_spam_threshold`.)

---

## 4. Existing Functionality and Components to Reuse

| Existing Component | Path | How We Reuse It |
|---|---|---|
| Tenant status transition & blocking | `src/modules/identity/tenants/tenant-status.service.ts` (`changeStatus`) | Called by `identity`'s `platform.abuse_report_actioned` listener with `to: "blocked"` and the staff actor. Handles idempotency (`noop` if already `blocked`), `deleted` refusal, `audit_log`, and `identity.tenant_status_changed` outbox event. |
| FR-ADM-04 team alerts | `src/modules/platform/platform.events.ts` (`handleTenantStatusChangedForTeamAlert`) & `src/modules/platform/alerts/team-alert.service.ts` (`raiseTeamAlert`) | Automatically invoked when `changeStatus(..., to: "blocked")` commits and relays `identity.tenant_status_changed`. Zero duplicate alert logic needed. |
| Blocked-account enforcement (§25) | `src/core/auth/require-status.ts`, `src/core/auth/api-key-auth.ts`, `src/modules/identity/auth/auth.service.ts`, `src/modules/mail/mail.events.ts` | Automatically rejects blocked tenants with `403 ACCOUNT_BLOCKED` ("contact support") and pauses mail server sending via `mail.apply-account-state`. |
| Staff auth & RBAC | `src/core/auth/staff-auth.ts` (`requireStaff`, `requireStaffCan`) & `src/core/auth/permissions.ts` (`STAFF_PERMISSIONS_MATRIX`) | Guards `/admin/v1/abuse-reports*`; rejects customer tokens with `403` and missing/invalid tokens with `401`. |
| Audit logging | `src/modules/identity/audit/audit.service.ts` (`recordAudit` via `identity/index.ts`) | Injected into `AbuseService` at `src/apps/api.ts` (same pattern as `platform/content` and `platform/kpi`) to write `audit_log` atomically inside the decision/staff-create transaction. |
| Tenant hydration (no cross-module joins) | `src/modules/identity/identity.public.ts` (`findTenantNamesByIds`, `findTenantBasicInfoById`, `getTenantKind`) | Injected at `src/apps/api.ts` for queue/detail hydration and tenant existence checks, and at `src/apps/wire-personal-deps.ts` to verify `tenant.kind === "personal"`. |
| Transactional outbox & critical bus | `src/core/events/outbox.ts` (`outbox.add`) & `src/core/events/event-bus.ts` (`eventBus.subscribeCritical`) | Publishes `platform.abuse_report_created`, `platform.abuse_report_actioned`, `platform.abuse_report_dismissed` strictly post-commit with automatic retry on handler error. |
| Platform settings | `src/modules/platform/settings/setting.service.ts` (`getSetting`) & `setting.schemas.ts` | Stores, validates, and reads all 5 `abuse.*` threshold/window settings. |
| Validation & error envelope | `src/core/http/validate.ts`, `src/core/errors/app-error.ts`, `error-codes.ts`, `messages.{ar,en}.ts` | Zod `.strict()` schemas, bilingual localized error responses. |
| Sign-up guard & Kashier webhook | `src/modules/identity/auth/signup-guard.service.ts` & `src/modules/billing/kashier-webhooks/kashier-webhook.jobs.ts` | Hook points for `fraud_signup` and `payment_abuse` auto-detection intakes. |
| Send delivery result processor | `src/modules/send/events/event.service.ts` | Hook point for `fbl_complaint` intake (pending OQ-1 confirmation). |

---

## 5. Files & Modules to Create or Modify

### 5.1 Database & Seed Files (Prepared Only in Stage 2 — Never Executed)
- **Modify** `prisma/schema/platform.prisma`: add enums `AbuseReportSource`, `AbuseReportKind`, `AbuseReportStatus` and model `AbuseReport` (`@@map("abuse_reports")`).
- **Modify** `prisma/schema/identity.prisma`: add back-relations `abuseReports AbuseReport[]` on `Tenant` and `handledAbuseReports AbuseReport[] @relation("AbuseReportHandler")` on `StaffUser`.
- **Modify** *(if OQ-4 Option A approved)* `prisma/schema/billing.prisma`: add `createdAt DateTime @default(now()) @map("created_at") @db.DateTime(3)` and `@@index([tenantId, status, createdAt], map: "payments_tenant_status_created_idx")` on `Payment`.
- **Create** `prisma/migrations/<timestamp>_abuse_reports/migration.sql`: hand-written SQL creating `abuse_reports`, FKs (`ON DELETE RESTRICT ON UPDATE RESTRICT`), CHECK constraint `abuse_reports_handled_status_chk`, indexes, and (if OQ-4 Option A) `payments.created_at` + index.
- **Modify** `prisma/README.md`: document the new `abuse_reports` table, CHECK constraint, and migration notes.
- **Modify** `prisma/seed/platform.seed.ts`: seed the 5 `abuse.*` platform settings (`create`-if-missing, idempotent).

### 5.2 Core Files
- **Modify** `src/core/events/events.ts`: add 3 typed domain events:
  - `"platform.abuse_report_created"`: `{ reportId: string; tenantId: string; source: AbuseReportSource; kind: AbuseReportKind; createdAt: string }`
  - `"platform.abuse_report_actioned"`: `{ reportId: string; tenantId: string; source: AbuseReportSource; kind: AbuseReportKind; action: "block"; handledBy: string; handledByRole: string; reason: string }`
  - `"platform.abuse_report_dismissed"`: `{ reportId: string; tenantId: string; source: AbuseReportSource; kind: AbuseReportKind; handledBy: string; reason: string | null }`
- **Modify** `src/core/auth/permissions.ts`: add `abuse.read`, `abuse.manage` (and `abuse.report` if OQ-6 Option B) to `StaffPermissionAction`, `ALL_STAFF_ACTIONS`, and `STAFF_PERMISSIONS_MATRIX`.
- **Modify** `src/core/errors/error-codes.ts`, `messages.ar.ts`, `messages.en.ts`: add `ABUSE_REPORT_NOT_FOUND` (`404`) and `ABUSE_REPORT_ALREADY_HANDLED` (`409`) with bilingual messages.

### 5.3 Platform Module (`src/modules/platform/abuse/`)
- **Create** `src/modules/platform/abuse/abuse.types.ts`: DTOs, intake inputs, cursor types, DI interfaces (`AbuseAuditWriter`, `TenantSummaryReader`, `StaffSummaryReader`, `AbuseServiceDeps`).
- **Create** `src/modules/platform/abuse/abuse.schemas.ts`: Zod `.strict()` schemas for `listAbuseReportsQuerySchema`, `abuseReportIdParamSchema`, `createStaffAbuseReportBodySchema`, `dismissAbuseReportBodySchema`, `actOnAbuseReportBodySchema`.
- **Create** `src/modules/platform/abuse/abuse.repository.ts`: Prisma data access for `abuse_reports` (`createInTx`, `findById`, `lockByIdForUpdate`, `findOpenAutoDetection`, `countOpenByTenantAndKind`, `updateStatusInTx`, `listCursorPage` ordered by `createdAt DESC, id DESC` with composite cursor `(createdAt, id)`). Never touches `tenants` or `staff_users` tables.
- **Create** `src/modules/platform/abuse/abuse.service.ts`:
  - Public intake primitives (no `identity` dependency): `recordAbuseReport(input)`, `recordAbuseReportInTx(tx, input)`, `countOpenAbuseReports(tenantId, kind)` — validates `source`/`kind` pairings, deduplicates `auto_detection` open reports (if confirmed in OQ-8), inserts `abuse_reports` + `outbox.add(tx, "platform.abuse_report_created", ...)` atomically.
  - Admin queue & decision service (`AbuseAdminService` with injected `recordAudit`, `findTenantSummariesByIds`, `findTenantBasicInfoById`, optional `findStaffSummariesByIds`): `list`, `getById`, `createStaffReport`, `dismiss`, `act`.
- **Create** `src/modules/platform/abuse/abuse.controller.ts`: thin Express controllers delegating to `AbuseAdminService`.
- **Create** `src/modules/platform/abuse/abuse.routes.ts`: `createAdminAbuseRoutes(serviceOrDeps)` factory (NOT exported from `platform/index.ts`, avoiding cycles — mounted directly in `src/apps/api.ts`).
- **Modify** `src/modules/platform/settings/setting.schemas.ts`: register Zod schemas for the 5 `abuse.*` settings.
- **Modify** `src/modules/platform/index.ts`: export ONLY the pure platform abuse primitives (`recordAbuseReport`, `recordAbuseReportInTx`, `countOpenAbuseReports`, types/constants) — never export `adminAbuseRoutes` (matching `platform/content` and `platform/kpi`).

### 5.4 Identity Module (`src/modules/identity/`)
- **Modify** `src/modules/identity/identity.public.ts`: add read-only `findStaffSummariesByIds(staffIds)` (optional hydration for `handledBy`) and/or extend tenant summary lookup if `kind` is desired alongside `{ id, name, status }`.
- **Modify** `src/modules/identity/identity.events.ts`: add critical listener `handleAbuseReportActioned` subscribed to `"platform.abuse_report_actioned"` (in `registerIdentityAbuseEventListener` or inside `registerIdentityEventListeners`). Calls `changeStatus(tx, { tenantId, to: "blocked", reason, actor: { kind: "staff", staffId: payload.handledBy, staffRole: payload.handledByRole } })`.
- **Modify** `src/modules/identity/auth/signup-guard.repository.ts` & `src/modules/identity/auth/signup-guard.service.ts`:
  - Add repository methods `countBlockedByIpSince(ip, since)` and `findLatestCreatedTenantIdByIpSince(ip, since)` (joining `signup_attempts -> users` strictly inside `identity`).
  - After recording a blocked signup attempt (`blocked_captcha`, `blocked_ip_limit`, `blocked_cap`, `blocked_duplicate`, and `failed_otp` per OQ-3), best-effort check threshold (`abuse.fraud_signup_threshold` / `abuse.fraud_signup_window_minutes`) and call `recordAbuseReport({ tenantId, source: "auto_detection", kind: "fraud_signup" })` via `src/modules/platform/index.ts`. (Never breaks the signup refusal response if telemetry/report check fails.)
- **Modify** `src/modules/identity/index.ts`: export any new public helper(s) and listener registration function.

### 5.5 Personal Module (`src/modules/personal/`)
- **Modify** `src/modules/personal/accounts/account.repository.ts`:
  - Add `lockByTenantIdForUpdate(tx, tenantId)` (`SELECT tenant_id, spam_suspended_at FROM personal_accounts WHERE tenant_id = ? FOR UPDATE`).
  - Add `setSpamSuspendedAtIfEmptyInTx(tx, tenantId, now)` (`UPDATE personal_accounts SET spam_suspended_at = ? WHERE tenant_id = ? AND spam_suspended_at IS NULL`).
  - Add `clearSpamSuspendedAtInTx(tx, tenantId)` (`UPDATE personal_accounts SET spam_suspended_at = NULL WHERE tenant_id = ? AND spam_suspended_at IS NOT NULL`).
- **Modify** `src/modules/personal/accounts/account.service.ts`:
  - Add `handlePersonalSpamReportCreated(tenantId, deps)` (checks `tenantKind === "personal"`, locks `personal_accounts` row, if `spamSuspendedAt` is `null` and `countOpenAbuseReports(tenantId, "spam") >= threshold`, sets `spamSuspendedAt = now` once).
  - Add `handlePersonalSpamReportDismissed(tenantId, deps)` (locks `personal_accounts` row, if `spamSuspendedAt !== null` and `countOpenAbuseReports(tenantId, "spam") === 0`, clears `spamSuspendedAt = null`).
  - Export `isPersonalSpamSuspended(tenantId)`.
- **Modify** `src/modules/personal/personal.events.ts`: register critical listeners (`eventBus.subscribeCritical`) for `"platform.abuse_report_created"` (when `kind === "spam"`) and `"platform.abuse_report_dismissed"` (when `kind === "spam"`).

### 5.6 Billing & Send Intakes
- **Modify** `src/modules/billing/kashier-webhooks/kashier-webhook.jobs.ts`:
  - In the `normalized.status === "failed"` branch (lines 2050–2069): emit `billing.payment_failed` outbox event inside the transaction, and check rolling declined payment count (`payments WHERE tenant_id = ? AND status = 'failed' AND created_at >= windowStart` per OQ-4 Option A); if `>= abuse.payment_decline_threshold`, call `recordAbuseReport({ tenantId, source: "auto_detection", kind: "payment_abuse" })` (best-effort after or inside TX, deduped against existing open report).
- **Modify** *(pending OQ-1 Option A)* `src/modules/send/events/event.service.ts` & `event.repository.ts`:
  - Inside `DeliveryResultService.applyInTransaction`, when `result.type === "complained"`, invoke `recordAbuseReportInTx(tx, { tenantId: message.tenantId, source: "fbl_complaint", kind: "spam" })` from `src/modules/platform/index.ts`.

### 5.7 Composition Roots
- **Modify** `src/apps/api.ts`: construct `AbuseAdminService` with `recordAudit`, `findTenantNamesByIds`, `findTenantBasicInfoById`, and `findStaffSummariesByIds` from `src/modules/identity/index.ts`, and mount `createAdminAbuseRoutes(...)` on `staffRouter` at `/abuse-reports` (full path `/admin/v1/abuse-reports`).
- **Modify** `src/apps/wire-personal-deps.ts` & `src/apps/worker.ts`: wire `PersonalAbuseDeps` (`getTenantKind`, `countOpenAbuseReports`, `getSetting`) into `registerPersonalEventListeners(...)` and ensure `identity`'s `platform.abuse_report_actioned` listener is registered in `startWorker()`.

---

## 6. Integrations and Dependencies (Module Boundary Graph — Zero Cycles)

```mermaid
flowchart TD
  API["src/apps/api.ts (Composition Root)"] --> AbuseRoutes["platform/abuse/abuse.routes.ts"]
  API --> IdentityIdx["identity/index.ts (recordAudit, findTenantNamesByIds)"]
  Worker["src/apps/worker.ts (Composition Root)"] --> IdentityEv["identity/identity.events.ts"]
  Worker --> PersonalEv["personal/personal.events.ts"]
  Worker --> PlatformEv["platform/platform.events.ts"]

  Send["send/events/event.service.ts"] -->|recordAbuseReportInTx| PlatformIdx["platform/index.ts"]
  Billing["billing/kashier-webhooks"] -->|recordAbuseReport| PlatformIdx
  IdentityGuard["identity/auth/signup-guard"] -->|recordAbuseReport| PlatformIdx
  PersonalEv -->|countOpenAbuseReports, getSetting| PlatformIdx

  PlatformIdx -.->|"outbox: platform.abuse_report_created"| PersonalEv
  PlatformIdx -.->|"outbox: platform.abuse_report_dismissed"| PersonalEv
  PlatformIdx -.->|"outbox: platform.abuse_report_actioned"| IdentityEv
  IdentityEv -->|changeStatus to blocked| OutboxStatus["outbox: identity.tenant_status_changed"]
  OutboxStatus -.-> PlatformEv
  PlatformEv -->|raiseTeamAlert account_blocked| TeamAlerts["platform/alerts"]
  OutboxStatus -.-> MailEv["mail/mail.events.ts"]
```

- **Direction rule (`Architecture §5`):** `send` → `platform`, `billing` → `platform`, `identity` → `platform`, `personal` → `platform`. `platform` imports **zero** higher modules; upward notifications travel strictly through the transactional outbox (`platform.abuse_report_*`).
- **Admin routes DI:** `platform/abuse/abuse.routes.ts` is imported directly by `src/apps/api.ts` (never re-exported from `platform/index.ts`), matching `platform/content` and `platform/kpi`. `npm run check:circular` remains at **`0` cycles**.

---

## 7. Database and Prisma Schema Changes

### 7.1 `prisma/schema/platform.prisma`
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
/// Exact 7 columns from Mail_Real_Schema_Lessons.
/// Hand-written CHECK `abuse_reports_handled_status_chk`:
///   (status = 'open' AND handled_by IS NULL) OR (status IN ('actioned', 'dismissed') AND handled_by IS NOT NULL).
model AbuseReport {
  id        String            @id @default(uuid()) @db.Char(36)
  tenantId  String            @map("tenant_id") @db.Char(36)
  source    AbuseReportSource
  kind      AbuseReportKind
  status    AbuseReportStatus @default(open)
  handledBy String?           @map("handled_by") @db.Char(36)
  createdAt DateTime          @default(now()) @map("created_at") @db.DateTime(3)

  tenant  Tenant     @relation(fields: [tenantId], references: [id], onDelete: Restrict, onUpdate: Restrict)
  handler StaffUser? @relation("AbuseReportHandler", fields: [handledBy], references: [id], onDelete: Restrict, onUpdate: Restrict)

  @@index([tenantId, kind, status, createdAt], map: "abuse_reports_tenant_kind_status_created_idx")
  @@index([tenantId, source, kind, status], map: "abuse_reports_tenant_source_kind_status_idx")
  @@index([status, createdAt, id], map: "abuse_reports_status_created_id_idx")
  @@index([source, kind, status, createdAt, id], map: "abuse_reports_source_kind_status_created_idx")
  @@index([createdAt, id], map: "abuse_reports_created_id_idx")
  @@index([handledBy], map: "abuse_reports_handled_by_idx")
  @@map("abuse_reports")
}
```

### 7.2 Migration SQL (Prepared Only in Stage 2)
- File: `prisma/migrations/<YYYYMMDDHHMMSS>_abuse_reports/migration.sql` (timestamp strictly after `20261219120000_recordings_stop_recovery_and_staleness`).
- Creates `abuse_reports` with `CHAR(36)` UUID PK/FKs, MySQL `ENUM(...)` columns, `DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)`, `CONSTRAINT abuse_reports_handled_status_chk CHECK ((status = 'open' AND handled_by IS NULL) OR (status IN ('actioned', 'dismissed') AND handled_by IS NOT NULL))`, both `ON DELETE RESTRICT ON UPDATE RESTRICT` FKs, and the 6 indexes above.
- *(If OQ-4 Option A approved)* Also executes `ALTER TABLE payments ADD COLUMN created_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3), ADD INDEX payments_tenant_status_created_idx (tenant_id, status, created_at);`.
- **Stage 2 rule:** Schema, migration SQL, and seed files will be **prepared only** — `prisma migrate deploy`, `prisma generate`, and `npm run db:seed` will **NOT** be executed in Stage 2.

---

## 8. API Endpoints and Validation Changes

All endpoints are mounted under `/admin/v1` (behind router-level `requireStaff` plus per-route `requireStaff` + `requireStaffCan(...)`) and validated via `validate(...)` with Zod `.strict()` schemas.

| Method | Full Mounted Path | Guards | Permission (pending OQ-6) | Purpose |
|---|---|---|---|---|
| `GET` | `/admin/v1/abuse-reports` | `requireStaff`, `requireStaffCan(...)` | `abuse.read` | List abuse reports filtered by `status`, `source`, `kind`, `tenantId`; cursor-paginated, newest first (`createdAt DESC, id DESC`). |
| `GET` | `/admin/v1/abuse-reports/:id` | `requireStaff`, `requireStaffCan(...)` | `abuse.read` | Retrieve one abuse report by UUID with hydrated tenant summary (`id`, `name`, `status`). |
| `POST` | `/admin/v1/abuse-reports` | `requireStaff`, `requireStaffCan(...)` | `abuse.manage` (or `abuse.report`) | Staff member files a report (`source = "staff"`, `status = "open"`). Writes `audit_log` (`platform.abuse_report_created`). |
| `POST` | `/admin/v1/abuse-reports/:id/dismiss` | `requireStaff`, `requireStaffCan(...)` | `abuse.manage` | Dismisses an `open` report (`status = "dismissed"`, `handledBy = staffId`). Writes `audit_log` + emits `platform.abuse_report_dismissed`. |
| `POST` | `/admin/v1/abuse-reports/:id/act` | `requireStaff`, `requireStaffCan(...)` | `abuse.manage` | Acts on an `open` report (`status = "actioned"`, `handledBy = staffId`, `action: "block"`). Writes `audit_log` + emits `platform.abuse_report_actioned`. |

### Validation Schemas (`.strict()`)
- **`GET /admin/v1/abuse-reports` query:**
  - `status?: "open" | "actioned" | "dismissed"`
  - `source?: "recipient_report" | "fbl_complaint" | "auto_detection" | "staff"`
  - `kind?: "spam" | "phishing" | "fraud_signup" | "payment_abuse"`
  - `tenantId?: uuid`
  - `limit?: coerced int 1..100` (default `20`)
  - `cursor?: base64url JSON { c: ISO8601, i: uuid }` (`422 VALIDATION_FAILED` if malformed)
- **`GET /admin/v1/abuse-reports/:id` params:** `{ id: uuid }`.
- **`POST /admin/v1/abuse-reports` body:** `{ tenantId: uuid, kind: "spam" | "phishing" | "fraud_signup" | "payment_abuse", reason?: trimmed string 1..500 }`.
- **`POST /admin/v1/abuse-reports/:id/dismiss` body:** `{ reason?: trimmed string 1..500 }` (empty object `{}` allowed).
- **`POST /admin/v1/abuse-reports/:id/act` body:** `{ action: "block", reason?: trimmed string 1..500 }` (subject to OQ-7).

### Response Shapes
- **Report item (`AbuseReportDto`):**
  ```json
  {
    "id": "uuid",
    "tenantId": "uuid",
    "tenant": { "id": "uuid", "name": "Acme Corp", "status": "active" },
    "source": "fbl_complaint",
    "kind": "spam",
    "status": "open",
    "handledBy": null,
    "handler": null,
    "createdAt": "2026-12-17T10:00:00.000Z"
  }
  ```
- **List response (`200`):** `{ items: AbuseReportDto[], nextCursor: string | null }`.
- **Detail (`200`), Staff Create (`201`), Dismiss (`200`), Act (`200`):** `{ report: AbuseReportDto }` (or flat `AbuseReportDto` matching existing `platform/content` / `platform/support` conventions — we will match `platform/support` & `platform/admin` JSON conventions consistently).

---

## 9. Authentication, Authorization, Security, and Tenant Isolation

- **Customer Isolation:** Zero customer routes expose `abuse_reports`. Every `/admin/v1/abuse-reports*` route runs `requireStaff` (which verifies `STAFF_JWT_SECRET`, rejects valid customer tokens with `403 FORBIDDEN`, rejects missing/invalid tokens with `401 UNAUTHORIZED`, re-reads `staff_users` status/role on every request, and blocks `mustChangePassword = true` with `403 STAFF_PASSWORD_CHANGE_REQUIRED`).
- **Staff RBAC:** Every route explicitly applies `requireStaff` + `requireStaffCan(...)` (default-deny via `STAFF_PERMISSIONS_MATRIX`).
- **Tenant Scoping:** `AbuseReport` is **NOT** added to `PLATFORM_GLOBAL_MODELS` in `src/core/db/tenant-scope.ts` (so any accidental `forTenant(tenantId)` usage stays scoped to that tenant), while staff/system repositories query via plain `db` with explicit predicates.
- **No Client-Supplied Actor/Source Spoofing:** `handledBy` and `actorStaffId` are always derived exclusively from `ctx.actor.staffId` (never from request body). Staff report creation hardcodes `source = "staff"` and `status = "open"`.
- **Source/Kind Integrity:** `recordAbuseReport` validates allowed pairs:
  - `fbl_complaint` → `spam`
  - `recipient_report` → `spam | phishing`
  - `auto_detection` → `fraud_signup | payment_abuse`
  - `staff` → `spam | phishing | fraud_signup | payment_abuse`
- **Audit Trail (`FR-ADM-02`, `BR-21`):** Every staff report creation (`platform.abuse_report_created`), dismissal (`platform.abuse_report_dismissed`), and action (`platform.abuse_report_actioned`) writes an `audit_log` row atomically inside the same transaction with `actorStaffId`, `tenantId`, `targetType: "abuse_report"`, `targetId`, `before`, and `after`.
- **PII / Log Hygiene (`BR-26`):** Structured logs and outbox payloads contain IDs, enums, and counts only — never customer emails, phone numbers, raw IPs, or card data.

---

## 10. Concurrency Risks, Invariants, Locking (`L1` → `L8`), Constraints, and Retry Strategy

| Shared Resource & Invariant | Possible Race Condition | Locking & DB Constraint Strategy | Deadlock / Retry & Idempotency |
|---|---|---|---|
| **`abuse_reports` single-decision invariant:** Only an `open` report can transition to `dismissed` or `actioned`, and it may transition at most once. | Two staff members click `dismiss` and `act` (or two `act` clicks) concurrently on the same open report. | Inside `db.$transaction`: lock the single row with `SELECT ... FROM abuse_reports WHERE id = ? FOR UPDATE`, verify `status === 'open'` (throw `409 ABUSE_REPORT_ALREADY_HANDLED` otherwise), then execute conditional `UPDATE abuse_reports SET status = ?, handled_by = ? WHERE id = ? AND status = 'open'` asserting `affectedRows === 1`, plus `audit_log` + `outbox_events` in the same TX. Guarded by DB CHECK `abuse_reports_handled_status_chk`. | Single-row PK lock (`abuse_reports` is not in `L1–L8` and no `L1–L8` rows are locked in the same TX) → deadlock-free. Second concurrent caller gets deterministic `409`. |
| **`personal_accounts.spam_suspended_at` (`FR-PER-20`):** Set once when empty upon reaching threshold; cleared on dismiss iff no other open `spam` report exists. | (a) Two spam reports commit concurrently and both trigger `platform.abuse_report_created`; (b) Report A is dismissed while Report B (`spam`) is being created/processed. | Both `personal` event handlers run in a short `db.$transaction`: acquire `SELECT tenant_id, spam_suspended_at FROM personal_accounts WHERE tenant_id = ? FOR UPDATE` FIRST, then call `countOpenAbuseReports(tenantId, "spam")` (using the TX or committed read) and execute conditional `UPDATE personal_accounts SET spam_suspended_at = ... WHERE tenant_id = ? AND spam_suspended_at IS NULL` (or `IS NOT NULL`). | Single-row PK lock on `personal_accounts` serializes `created` and `dismissed` handlers per tenant. Running either handler twice produces the exact same DB row (idempotent). Critical subscriber lets outbox relay retry transient failures safely. |
| **`tenants.status = 'blocked'` (`§25`):** Actioned report blocks tenant via `identity` without duplicate status transitions or duplicate alerts. | Outbox relay delivers `platform.abuse_report_actioned` twice, or two actioned reports for the same tenant fire concurrently. | `identity`'s critical listener runs `db.$transaction(tx => changeStatus(tx, { tenantId, to: "blocked", ... }))` (locking `tenants` row via `SELECT ... FOR UPDATE` or inside TX before checking `from`). If `from === "blocked"` → `noop` (no second update, no second `audit_log`, no second `identity.tenant_status_changed` event, no second team alert). If `from === "deleted"` → `refused` (logged, returns cleanly without retry loop). | 100% idempotent on duplicate delivery; `team_alerts.dedupe_key` (`tenant-status:<tenantId>:blocked:<statusChangedAt>`) provides secondary DB-level dedupe. |
| **`auto_detection` duplicate suppression:** Repeated blocked sign-ups or declined payments should not flood the queue with duplicate open reports. | Two concurrent failed Kashier webhooks or blocked signup requests cross the threshold simultaneously. | Check `findOpenAutoDetection(tenantId, kind)` inside the intake transaction (best-effort dedupe). Even if a tiny race creates 2 rows under extreme concurrency, both are valid open reports and dismissing/acting handles each cleanly without corrupting invariants. | Retrying a processed Kashier webhook is already a no-op (`processed_at` guard). |

- **InnoDB Lock Order (`L1` → `L8`):** None of our transactions acquire locks on `L1 domains` through `L8 mailbox_filters_state`. Every transaction locks at most one PK row (`abuse_reports`, `personal_accounts`, or `tenants`), so cross-table lock-order deadlocks cannot occur.

---

## 11. Error Handling, Logging, and Background-Job Behavior

- **Error Handling:**
  - Unknown report ID → `404 ABUSE_REPORT_NOT_FOUND`.
  - Decision on non-`open` report → `409 ABUSE_REPORT_ALREADY_HANDLED`.
  - Unknown `tenantId` on staff report creation → `404 NOT_FOUND` (`{ resource: "tenant" }`).
  - Invalid body/query/cursor/UUID or unknown keys → `422 VALIDATION_FAILED`.
  - Missing/invalid staff token → `401 UNAUTHENTICATED` / `401 UNAUTHORIZED`; customer token or insufficient staff role → `403 FORBIDDEN`.
  - Auto-detection failures in `signupGuard` (non-blocking telemetry) are caught and logged as `warn` so a blocked signup still returns its proper `400`/`429`/`403` refusal.
- **Background Event Relay & Retries:**
  - All 3 events (`platform.abuse_report_created`, `platform.abuse_report_actioned`, `platform.abuse_report_dismissed`) are persisted in `outbox_events` in the same MySQL transaction as the state write.
  - All listeners (`personal` on `created` and `dismissed`; `identity` on `actioned`; existing `platform` on `identity.tenant_status_changed`) use `eventBus.subscribeCritical(...)` registered **only in `src/apps/worker.ts`** (never in `src/apps/api.ts`).
  - On transient DB failure, the critical listener throws → outbox relay leaves `published_at = NULL` and retries automatically. Because every listener is idempotent, retries are always safe.
  - Missing/malformed `platform_settings` on `personal` spam threshold: fail safe with logged error (throws so relay retries if transient DB read error, or falls back / logs loudly if misconfigured — we will follow the repo's fail-closed/explicit error convention for missing seeded settings).

---

## 12. Automated Testing Strategy

### 12.1 Unit & Service Tests (Offline, Zero DB/Redis Required in Stage 2)
1. **`src/modules/platform/abuse/abuse.service.test.ts`:**
   - Intake creation for all 4 sources (`fbl_complaint`/`spam`, `recipient_report`/`spam` & `phishing`, `auto_detection`/`fraud_signup` & `payment_abuse`, `staff`/all kinds) — verifies created row + `platform.abuse_report_created` outbox event.
   - Invalid `source`/`kind` combinations rejected.
   - `auto_detection` deduplication when an open report already exists vs creating a new one after previous report was dismissed/actioned.
   - Admin queue listing with filters (`status`, `source`, `kind`, `tenantId`), newest-first ordering, composite cursor pagination (`nextCursor`), invalid cursor `422`, and tenant summary hydration via injected `findTenantSummariesByIds`.
   - `getById` returns report + `404` when missing.
   - Staff report creation (`source = 'staff'`), unknown tenant `404`, and atomic `audit_log` row.
   - `dismiss`: transitions `open -> dismissed`, sets `handledBy`, writes `audit_log` (`actorStaffId`, `before`, `after`), writes `platform.abuse_report_dismissed` outbox event.
   - `act`: transitions `open -> actioned`, sets `handledBy`, writes `audit_log` (`actorStaffId`, `before`, `after`), writes `platform.abuse_report_actioned` outbox event.
   - Refuses handling a `dismissed` or `actioned` report with `409 ABUSE_REPORT_ALREADY_HANDLED` (no update, no audit, no outbox event).
   - Concurrency test: simultaneous `dismiss` and `act` calls on the same open report — exactly one succeeds and the second receives `409`.
2. **`src/modules/platform/abuse/abuse.routes.test.ts`:**
   - Full Express route tests via `supertest` against `/admin/v1/abuse-reports*`:
     - Unauthenticated → `401`.
     - Customer token → `403` (tenant isolation).
     - Unauthorized staff roles (`finance`, `sales`, and non-manage roles on write routes) → `403`.
     - Authorized staff roles → `200`/`201`.
     - Zod `.strict()` validation failures (unknown fields, invalid UUID, bad enum, bad cursor) → `422`.
3. **`src/modules/personal/personal.events.test.ts` (extend):**
   - Personal tenant below threshold → `spam_suspended_at` stays `null`.
   - Personal tenant reaches threshold (`abuse.personal_spam_threshold`) → sets `spam_suspended_at` once.
   - Subsequent spam report when `spam_suspended_at` already set → timestamp preserved (not overwritten).
   - Running `platform.abuse_report_created` handler twice → identical state.
   - Non-`spam` report or `business`/converted tenant → no-op.
   - `platform.abuse_report_dismissed` clears `spam_suspended_at` when `0` open spam reports remain; keeps `spam_suspended_at` when `>= 1` open spam report remains.
   - Running `platform.abuse_report_dismissed` handler twice → identical state.
   - Actioned report does NOT clear `spam_suspended_at`.
4. **`src/modules/identity/identity.events.test.ts` (extend):**
   - `platform.abuse_report_actioned` (`action = "block"`) calls `changeStatus(..., to: "blocked")` with staff actor, sets `tenants.status = "blocked"`, writes `audit_log` + `identity.tenant_status_changed` outbox event.
   - Running handler twice → second run is a `noop` (identical state, no duplicate audit/event).
   - `deleted` tenant → refused cleanly without throwing.
   - End-to-end chain test: `platform.abuse_report_actioned` → `changeStatus` → `identity.tenant_status_changed` → `handleTenantStatusChangedForTeamAlert` raises `account_blocked` team alert (`FR-ADM-04`), AND blocked tenant's next authenticated request through `requireStatus` receives `403 ACCOUNT_BLOCKED` ("contact support").
5. **Intake tests:**
   - `src/modules/identity/auth/signup-guard.service.test.ts`: repeated blocked sign-ups reaching `abuse.fraud_signup_threshold` create one `auto_detection` / `fraud_signup` report.
   - `src/modules/billing/kashier-webhooks/kashier-webhook.jobs.test.ts`: repeated `FAILURE` webhooks reaching `abuse.payment_decline_threshold` create one `auto_detection` / `payment_abuse` report.
   - *(If OQ-1 Option A approved)* `src/modules/send/events/event.service.test.ts`: `complained` delivery result creates one `fbl_complaint` / `spam` report atomically (and duplicate delivery results do NOT create a second report).
6. **Settings & permissions tests:**
   - `src/modules/platform/settings/setting.schemas.test.ts` and `src/core/auth/permissions.test.ts`.

### 12.2 Permitted Stage 2 Static & Build Checks
- `npx prisma validate`
- `npm run check:circular` (`0` cycles required)
- `npm run typecheck` *(note: if new Prisma models/enums are not yet generated in `node_modules/@prisma/client`, document any `typecheck` checks blocked on `prisma generate` transparently per Stage 2 rules!)*
- `npm run lint`
- Targeted Jest suites (`npx jest ...`)

### 12.3 Checks Deferred to Separately Approved Pre-PR Verification Gate
- `prisma migrate deploy` against an explicitly authorized test database.
- `prisma generate` to regenerate Prisma Client types for `AbuseReport` (and `payments.createdAt` if OQ-4 Option A).
- `npm run db:seed` (or scoped setting seed) and real MySQL integration tests verifying MySQL `CHECK` constraint `abuse_reports_handled_status_chk`, FKs, `FOR UPDATE` concurrency, and real full-stack typecheck/tests.

---

## 13. Documentation Deliverables (Stage 2)

1. **`AGENT/features/abuse-reports/IMPLEMENTATION_REPORT.md`** — full report with all required sections + the 4 mandatory history sections (Questions & Answers, Problems Encountered & Resolutions, Decisions & Changes History, All Changes & Modifications History).
2. **`AGENT/PR/abuse-reports.md`** — standardized 10-section PR description (without links to `IMPLEMENTATION_PLAN.md`).
3. **`AGENT/features/abuse-reports/HANDOFF.md`** — updated 12-section continuity handoff after Stage 2 completion.
4. **`AGENT/api/testing/abuse-reports-api.md`** — endpoint contracts, headers, params, bodies, responses, and error codes.
5. **`AGENT/project-context/` updates** — `MODULE_DEPENDENCIES.md`, `BACKGROUND_JOBS_AND_EVENTS.md`, `API_ARCHITECTURE.md`, `DATABASE_ARCHITECTURE.md` (reflecting `abuse_reports`, new outbox events, and DI boundaries).
6. **`docs/postman/Mail-Real all team.postman.json`** — minimal targeted folder for the new `/admin/v1/abuse-reports*` endpoints (preserving all existing team folders/requests, using `{{baseUrl}}` / `{{staffAccessToken}}` variables, validated as valid JSON).

---

## 14. Implementation Order and Dependencies (Stage 2 — After Explicit Approval)

1. **Branch creation:** Fetch `origin/main` and create the user-provided feature branch from `origin/main` (preserving unrelated working-tree changes).
2. **Database & Seed preparation:** Update `prisma/schema/platform.prisma`, `identity.prisma`, (if OQ-4A) `billing.prisma`, create `prisma/migrations/<ts>_abuse_reports/migration.sql`, update `prisma/README.md`, `prisma/seed/platform.seed.ts`, and `src/modules/platform/settings/setting.schemas.ts`.
3. **Core contracts:** Add `DomainEvents` entries in `src/core/events/events.ts`, staff permissions in `src/core/auth/permissions.ts`, and localized error codes in `src/core/errors/`.
4. **Platform abuse module:** Implement `src/modules/platform/abuse/{abuse.types,abuse.schemas,abuse.repository,abuse.service,abuse.controller,abuse.routes}.ts` and export the intake/count primitives from `src/modules/platform/index.ts`.
5. **Identity & Personal event handlers:** Implement `identity` `platform.abuse_report_actioned` listener (reusing `changeStatus`) + `findStaffSummariesByIds`, and `personal` `platform.abuse_report_created` & `platform.abuse_report_dismissed` listeners (`FR-PER-20`).
6. **Auto-detection & complaint intakes:** Wire `fraud_signup` in `identity/auth/signup-guard`, `payment_abuse` in `billing/kashier-webhooks`, and (if OQ-1A) `fbl_complaint` in `send/events`.
7. **Composition roots:** Wire routes and DI in `src/apps/api.ts`, and worker event listeners in `src/apps/wire-personal-deps.ts` and `src/apps/worker.ts`.
8. **Tests & Verification:** Add all unit, route, event-idempotency, concurrency, tenant-isolation, and intake Jest suites; run permitted offline checks (`prisma validate`, `check:circular`, `lint`, Jest).
9. **Documentation & Postman:** Write `IMPLEMENTATION_REPORT.md`, `AGENT/PR/abuse-reports.md`, `AGENT/api/testing/abuse-reports-api.md`, update `AGENT/project-context/`, update & JSON-validate `docs/postman/Mail-Real all team.postman.json`, and update `HANDOFF.md`.
10. **Stop** before any DB command, `prisma generate`, `git commit`, or `git push`.

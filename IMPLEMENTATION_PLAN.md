# Implementation Plan — Abuse & Fraud Reports (`abuse_reports`)

**Feature folder:** `AGENT/features/abuse-reports/`  
**Revision:** Rev 5 (Final Stage 1 Plan — `OQ-7b` & `OQ-9` Finalized, Index Reconciliation Complete)  
**Status:** Stage 1 — **ALL Product, Architectural Schema (`OQ-7b`), and Retention/Privacy Policy (`OQ-9`) Decisions Confirmed by User**; Awaiting Only Pre-Stage-2 Branch Prerequisite (`feat/mail-webmail-messages` Merged Into `origin/main`), Explicit Stage 1 Approval, and Exact Stage 2 Branch Name  
**Target Modules:** `src/modules/platform/` (`abuse_reports`, `platform.jobs.ts` 90-day tenant-less `fraud_signup` retention cleanup, `final-purge.repository.ts`), `src/modules/identity/` (event handler + centralized `fraud_signup` auto-detection intake + public read helper), `src/modules/personal/` (event handlers for `FR-PER-20`), `src/modules/mail/` (recipient report HTTP endpoint + composed MailServer account-state & webmail pre-send enforcement), `src/modules/billing/` (`payment_abuse` auto-detection intake + `payments.created_at`), `src/modules/send/` (`fbl_complaint` intake inside `DeliveryResultService.applyInTransaction`), and `src/integrations/mail-server/` (trusted `senderProvenance` contract + optional `getAccountState` probe).

---

## 1. Scope, Requirements, and Acceptance Criteria

### 1.1 Business Goal
Centralize spam complaints, recipient abuse reports, suspicious repeated sign-ups, repeated declined payments, and staff-filed abuse reports into one staff admin queue (`BRD §16 Abuse and fraud`, Screen `11.11`). Staff members review open reports to either **dismiss** them or **act** on them (blocking the account per `BRD §25` via `identity`, raising the `FR-ADM-04` team alert). Personal accounts that reach the configured spam-report threshold (`3`) are automatically spam-suspended (`personal_accounts.spam_suspended_at`, `FR-PER-20`) with outbound sending stopped through the MailServer and webmail integrations while the report stays open for manual review; dismissing a Personal spam report clears `spam_suspended_at` and re-evaluates composed MailServer sending state **only when `0` open `spam` reports remain** for that tenant.

### 1.2 In-Scope Requirements
1. **Database schema & migration (Stage 2 prepared only — never applied in Stage 1/2):**
   - Create `abuse_reports` in `prisma/schema/platform.prisma` (**12 stored columns + 1 `VIRTUAL` generated column `open_auto_key`**, **10 total index entries** = `1` PK + `9` secondary indexes [`2` unique, `7` non-unique], `2` `RESTRICT` FKs, and `3` MySQL CHECK constraints — **FINAL ARCHITECTURAL APPROVAL — CONFIRMED BY USER** under `OQ-7b`).
   - Add `payments.created_at` to `prisma/schema/billing.prisma` (`OQ-4A`) via a safe 3-step additive migration (`ADD NULL` → backfill `COALESCE(p.paid_at, i.created_at)` → `MODIFY NOT NULL DEFAULT CURRENT_TIMESTAMP(3)`) + index `payments_tenant_status_created_idx (tenant_id, status, created_at)`.
   - Update `src/modules/platform/final-purge.repository.ts#purgeTenantPlatformRowsForFinalPurgeInTx` to delete tenant-associated `abuse_reports` rows during 5-year final purge so `DELETE FROM tenants` never fails with MySQL Error `1451`.
   - Implement 90-day retention cleanup strictly for **tenant-less `fraud_signup` reports** (`source = 'auto_detection'`, `kind = 'fraud_signup'`, `tenant_id IS NULL`) per **`OQ-9` — FINAL POLICY DECISION — CONFIRMED BY USER** (§2.1.4): measured from `created_at` identically for `open`, `actioned`, and `dismissed` rows; deletes the row together with `ip_hash` and `details` at 90 days; does NOT touch tenant-associated `abuse_reports` or the existing independent 24-month `audit_log` retention policy; introduces zero HMAC key-rotation mechanism.
2. **Single platform report-creation API (`src/modules/platform/index.ts`):**
   - Export `recordAbuseReport`, `recordAbuseReportInTx`, `countOpenAbuseReports`, and `hashAbuseIp`.
   - Every created row starts with `status = 'open'` and emits transactional outbox event `platform.abuse_report_created` inside the same MySQL transaction (`Architecture §5, §13`).
3. **All 5 report intakes (`§16`, `FR-VWR-07`, `L-14`):**
   - `fbl_complaint` (`kind: spam`) — wired inside `DeliveryResultService.applyInTransaction` (`src/modules/send/events/event.service.ts`) calling `recordAbuseReportInTx(tx, ...)` atomically with `send_events` (`OQ-1A`).
   - `recipient_report` (`kind: spam | phishing`) — authenticated recipient HTTP endpoint `POST /api/v1/mail/messages/:id/report` (`OQ-2B`) backed by `platform/index.ts#recordAbuseReport`, requiring **trusted MTA-supplied `senderProvenance.authenticatedMailReal === true` AND `senderProvenance.senderTenantId`** (never falling back to untrusted `message.from` header matching — see §2.1.1), endpoint-attempt rate-limited (`10` / `15` min per authenticated user via `rateLimitByUser` → `429 RATE_LIMIT_EXCEEDED`, `OQ-2c`), DB-deduplicated per `(recipientMailboxId, messageId)`, silently ignoring same-tenant/external/unauthenticated/untrusted messages with uniform `202 Accepted { accepted: true }`.
   - `auto_detection` (`kind: fraud_signup`) — triggered on repeated `blocked_*` sign-ups (`blocked_ip_limit`, `blocked_captcha`, `blocked_cap`, `blocked_duplicate`; `failed_otp` excluded per `OQ-3b Option A`) across **all** identity signup-attempt writers (`PrismaSignupGuardRepository.recordAttempt` + `PrismaAuthRepository.recordSignupAttempt`), threshold `5` within `60` min, creating `abuse_reports` with `tenant_id = NULL` and non-PII `ip_hash` (HMAC-SHA256), strictly DB-deduplicated while an open report exists (`OQ-8b Option 1`).
   - `auto_detection` (`kind: payment_abuse`) — triggered on repeated `status = 'failed'` payments in `payments` (`created_at >= now - 60m`, threshold `5`, `OQ-4A`), strictly DB-deduplicated while an open report exists (`OQ-8b Option 1`).
   - `staff` (`kind: spam | phishing | fraud_signup | payment_abuse`) — staff member files a report via `POST /admin/v1/abuse-reports` (`abuse.report` permission).
4. **Personal automatic spam suspension (`FR-PER-20`, `OQ-5B`):**
   - When a Personal tenant (`tenant.kind === "personal"`) reaches `abuse.personal_spam_threshold = 3` open `kind = 'spam'` reports, `personal` reacts critically via `platform.abuse_report_created`, locks `personal_accounts` (`FOR UPDATE`), sets `spam_suspended_at = now` only if empty, and writes `personal.spam_suspension_changed(suspended: true)` in the same TX.
   - `mail` reacts critically to `personal.spam_suspension_changed` by enqueuing coalesced `mail.apply-account-state`, which evaluates `resolveEffectiveMailAccountState(tenantStatus, { isPersonalSpamSuspended })` to set `sending: "off"` while strictly preserving `incoming` and never modifying `tenants.status`. Outbound webmail `MessageService.sendMessage` rejects with `403 PERSONAL_SPAM_SUSPENDED` **before** content validation, draft lookup, and `dailySendLimiter.reserve(...)`.
   - Dismissing a Personal spam report clears `spam_suspended_at` and emits `personal.spam_suspension_changed(suspended: false)` **only when `countOpenAbuseReports(tx, tenantId, "spam") === 0`**. Composed `mail.apply-account-state` NEVER re-enables sending if `tenants.status` independently forbids sending (`restricted`, `suspended`, `blocked`, `cancelled`, `deleted`).
   - Converted `personal -> business` tenants are never affected by `spam_suspended_at`.
5. **Admin queue (`§16`, Screen `11.11`):**
   - Mounted under `/admin/v1/abuse-reports*` behind `requireStaff` and `requireStaffCan(...)` (`abuse.read`, `abuse.report`, `abuse.manage` per `OQ-6B`).
   - Cursor-paginated list filtered by `status`, `source`, `kind`, `tenantId`, and `hasTenant`, newest first (`created_at DESC, id DESC`), clearly distinguishing `tenant_id = NULL` reports (`hasTenant: false`, `tenant: null`).
   - Detail endpoint returning one report by UUID.
   - `platform` NEVER imports `identity` or joins `tenants`/`staff_users` (`Architecture §5`); hydration and `recordAudit` are injected at `src/apps/api.ts`.
6. **Staff decisions (`§16`, `§25`, `FR-ADM-02`, `BR-21`, `OQ-7 Act Option A`):**
   - Only `open` reports can be handled (`409 ABUSE_REPORT_ALREADY_HANDLED` otherwise; `404 ABUSE_REPORT_NOT_FOUND` if missing).
   - `POST /admin/v1/abuse-reports/:id/dismiss` (`{ reason? }`): sets `status = 'dismissed'`, `handled_by = staffId`, `handled_at = now`, optional `note`, writes `audit_log` atomically (`tenantId = report.tenantId` — `null` supported cleanly), emits `platform.abuse_report_dismissed` in ONE TX.
   - `POST /admin/v1/abuse-reports/:id/act` (`{ action: "block", reason? }`): refuses `tenant_id = NULL` with `409 ABUSE_REPORT_NO_TENANT`; sets `status = 'actioned'`, `handled_by = staffId`, `handled_at = now`, optional `note`, writes `audit_log` atomically, emits `platform.abuse_report_actioned` in ONE TX.
   - `identity` handles `platform.abuse_report_actioned` critically via `changeStatus(tx, { tenantId, to: "blocked", ... })` (idempotent; enforces `403 ACCOUNT_BLOCKED`, stops mail/meetings, and triggers `FR-ADM-04` team alert via `identity.tenant_status_changed`).
   - On `actioned`, Personal `spam_suspended_at` remains in place (`FR-PER-20`).
7. **Preserved existing responsibilities (untouched):**
   - `BR-18`: Permanent complaint suppressions in `send.suppressions`.
   - `FR-DLV-02`: Automatic Send pause at 5% bounces / 0.3% complaints in `src/modules/send/tiers/health.service.ts`.
8. **Team alert (`FR-ADM-04`):**
   - Automatically raised by existing `handleTenantStatusChangedForTeamAlert` (`src/modules/platform/platform.events.ts`) when `changeStatus(..., to: "blocked")` commits and relays `identity.tenant_status_changed`.
9. **Automated Jest coverage:** Full unit, route, event-idempotency, concurrency, MailServer restriction-composition, recipient-report anti-leakage/trusted-provenance/dedupe/rate-limit, 5-year final-purge, tenant-isolation, and intake test suites.

### 1.3 Acceptance Criteria
1. A Send complaint (`fbl_complaint`/`spam`), a recipient report (`recipient_report`/`spam` or `phishing` via `POST /api/v1/mail/messages/:id/report` with trusted MTA provenance), repeated blocked sign-ups (`auto_detection`/`fraud_signup` with `tenant_id = NULL` + `ip_hash`), and repeated declined payments (`auto_detection`/`payment_abuse`) each appear in the admin queue with the right `source` and `kind`.
2. A Personal tenant reported as a spammer up to `abuse.personal_spam_threshold` (`3`) gets `personal_accounts.spam_suspended_at` at once and has outbound MailServer & webmail sending stopped (while incoming mail continues and `tenants.status` stays unchanged); dismissing open spam reports clears `spam_suspended_at` and restores sending ONLY when `0` open spam reports remain AND no other tenant restriction requires sending to stay off.
3. Acting on a tenant-linked report with `block` sets `tenants.status = 'blocked'`, the account's next request receives `403 ACCOUNT_BLOCKED` ("contact support"), and the `FR-ADM-04` team alert is raised; attempting `block` on a `tenant_id = NULL` report is refused with `409 ABUSE_REPORT_NO_TENANT`.
4. Every staff report creation, dismiss, and action writes an `audit_log` row with `actor_staff_id`, `before`, and `after` (including `tenant_id = NULL` for unassociated `fraud_signup` dismissals).

---

## 2. Technical Clarification Audit (Rev 4/Rev 5) & Cross-Plan Verification

### 2.1 Six Focused Technical Clarification Verifications

#### 2.1.1 Sender Provenance — Trusted MTA Attribution (`OQ-2b Option A`)
- **Repository Evidence Inspected:**
  - `src/integrations/mail-server/index.ts` (`createMailServer`, lines 13–21): confirms **`MAIL_SERVER_PROVIDER="real"` is NOT implemented yet** (throws `"MAIL_SERVER_PROVIDER='real' is not implemented yet because no mail server software has been selected (Architecture §14, §20)"`). Only `FakeMailServer` (`src/integrations/mail-server/fake.mail-server.ts`) is implemented.
  - `src/integrations/mail-server/mail-server.interface.ts` (`MailMessage`, lines 409–429; `SendWebmailMessageInput`, lines 441–451; `SubmitMessageInput`, lines 124–145): `MailMessage` currently exposes only RFC 5322 `from: string` with zero provenance fields; `SubmitMessageInput` carries `tenantId: string`, while `SendWebmailMessageInput` does not yet carry `senderTenantId`.
  - `src/modules/mail/messages/message.service.ts` (`MessageService.sendMessage`, lines 303–368): already resolves server-verified `mailbox.tenantId` before calling `this.server.sendMessage(address, ...)`.
- **Clarified Security Contract (Rev 3 `message.from` fallback REMOVED):**
  1. **Exact Source of `senderProvenance`:** Stamped exclusively server-side by the trusted `MailServer` adapter (never from client input, never inferred from untrusted raw RFC 5322 `From:` headers).
     - In `FakeMailServer`: `SendWebmailMessageInput` accepts an internal optional `senderTenantId?: string` passed by `MessageService.sendMessage` (`mailbox.tenantId`), and `FakeMailServer.sendMessage` stamps `senderProvenance: { authenticatedMailReal: true, senderTenantId: input.senderTenantId, dkimAligned: true }` onto locally delivered recipient copies (`fake.mail-server.ts` lines 1205–1215). `FakeMailServer.submit` already receives `input.tenantId`. `FakeMailServer.seedMessage` accepts optional `senderProvenance` for tests. `FakeMailServer.appendMessages` (IMAP migration) MUST leave `senderProvenance` undefined.
     - In the future `[REAL-MS]` adapter: MUST bind `senderTenantId` directly from the authenticated Mail Real submission principal (SMTP-AUTH mailbox / Send API tenant) via an edge-stripped internal envelope/submission attribute that external inbound SMTP can never forge.
  2. **Does a trusted real MTA supply `senderTenantId` today?** **No.** `MAIL_SERVER_PROVIDER="real"` is unimplemented (`src/integrations/mail-server/index.ts` lines 13–18). Real production recipient attribution is therefore an explicit **External Dependency / Production Release Blocker (`[REAL-MS]`)**.
  3. **Adapter Validation & Preservation:** `[REAL-MS]` MUST strip any external/inbound internal provenance headers at the MTA ingress boundary, stamp `senderProvenance` strictly on authenticated Mail Real outbound submissions, and persist it with the stored message so `getMessage(mailbox, messageId)` preserves it verbatim.
  4. **Role of `dkimAligned`:** Strictly **supplemental** (informational/defense-in-depth), NEVER sufficient to prove tenant ownership. On the shared platform domain `personal.domain` (`mailreal.eg`), all Personal tenants sign with the same domain — DKIM alignment cannot distinguish Personal Tenant A from Personal Tenant B.
  5. **Missing, Invalid, Contradictory, or Untrusted Provenance:** `MessageService.reportMessage` **REQUIRES**:
     - `message.senderProvenance?.authenticatedMailReal === true`, AND
     - `typeof message.senderProvenance.senderTenantId === "string"` matching strict UUID format, AND
     - Verified existing tenant (via injected `findTenantBasicInfoById`, preventing dangling/fabricated IDs).
     - If `senderProvenance` is missing, `authenticatedMailReal !== true`, `senderTenantId` is null/empty/malformed, or the tenant does not exist: **do NOT create an `abuse_reports` row and do NOT emit an outbox event — return generic `202 Accepted { accepted: true }`**.
  6. **Safety of `message.from` Fallback:** **NOT safe — explicitly prohibited.** Rev 3's fallback (`or normalized message.from against persisted mailboxes/aliases/domains`) is **removed** in Rev 4. `message.from` is untrusted for tenant attribution unless a future `[REAL-MS]` contract explicitly guarantees MTA-enforced binding of `From:` to an authenticated tenant principal.

#### 2.1.2 Recipient Rate Limit — Quota Consumption & Deterministic Middleware Order (`OQ-2c`)
- **Repository Evidence Inspected:**
  - `src/core/http/rate-limit.ts` (`rateLimitByUser`, lines 193–208): wraps `express-rate-limit` with `keyGenerator: (req) => req.ctx?.actor?.userId || req.ip || "anonymous"`, `standardHeaders: true`, `legacyHeaders: false`, and defaults `skipFailedRequests: false, skipSuccessfulRequests: false`. Limit breach calls `next(new AppError("RATE_LIMIT_EXCEEDED", 429))`. Uses `RedisStore` (`rl:recipient-report:`) outside `NODE_ENV === "test"` and in-memory store in tests.
  - `src/core/http/validate.ts` (`validate`, lines 15–60): parses `params`/`query`/`body` and throws `422 VALIDATION_FAILED`.
  - `src/modules/mail/messages/message.routes.ts` (`readGuards`, lines 17–21): `[requireAuth, requireStatus("read-only"), requireRole("mail.own")]`.
- **Exact Deterministic Middleware Ordering (`POST /api/v1/mail/messages/:id/report`):**
  1. `requireAuth` → rejects unauthenticated/expired sessions (`401`) **before** limiter (and guarantees `req.ctx.actor.userId` is set).
  2. `requireStatus("read-only")` → rejects `blocked`/`suspended`/`cancelled`/`deleted` tenants (`403`) **before** limiter.
  3. `requireRole("mail.own")` → rejects unauthorized roles (`403`) **before** limiter.
  4. `rateLimitByUser(15 * 60 * 1000, 10, "recipient-report")` → **endpoint-attempt limit** (`10` / `15` min per `userId`, `429 RATE_LIMIT_EXCEEDED`).
  5. `validate({ params: messageIdParamSchema, body: reportMessageSchema })` → rejects invalid body/kind/unknown fields (`422`) **after** limiter.
  6. `messageController.reportMessage` → `messageService.reportMessage` → runs **after** limiter.
- **Exact Quota-Consumption Matrix (10 requests / 15 min per authenticated user):**

| Request Case | HTTP Response | Reaches `rateLimitByUser`? | Consumes 1 of 10 Quota? |
|---|---|---|---|
| Unauthenticated / expired token (`requireAuth`) | `401 UNAUTHORIZED` / `SESSION_EXPIRED` | No (rejected before) | **No** |
| Blocked / suspended / cancelled / deleted tenant (`requireStatus`) | `403 ACCOUNT_*` | No (rejected before) | **No** |
| Role lacks `mail.own` (`requireRole`) | `403 FORBIDDEN` / `INSUFFICIENT_ROLE` | No (rejected before) | **No** |
| Rate limit already exhausted | `429 RATE_LIMIT_EXCEEDED` | Rejected by limiter | Limit already reached |
| Invalid request body / unsupported `kind` / unknown field (`validate`) | `422 VALIDATION_FAILED` | Yes (runs after limiter) | **Yes** |
| Caller has no mailbox / inaccessible or nonexistent `messageId` | `404 MAILBOX_NOT_FOUND` / `404 MESSAGE_NOT_FOUND` | Yes | **Yes** |
| Own outbound folder (`sent` / `drafts`) | `422 VALIDATION_FAILED` | Yes | **Yes** |
| Newly accepted Mail Real recipient report | `202 { accepted: true }` | Yes | **Yes** |
| Duplicate report of same message (deduped via `UNIQUE(dedupe_key)`) | `202 { accepted: true }` | Yes | **Yes** |
| Same-tenant self-report silently ignored | `202 { accepted: true }` | Yes | **Yes** |
| External / unauthenticated sender silently ignored | `202 { accepted: true }` | Yes | **Yes** |
| Missing / invalid / untrusted `senderProvenance` silently ignored | `202 { accepted: true }` | Yes | **Yes** |

- **Why this ordering is deterministic and secure:** Placing `rateLimitByUser` strictly after `[requireAuth, requireStatus("read-only"), requireRole("mail.own")]` ensures `req.ctx.actor.userId` is always authenticated (preventing anonymous IP spoofing against the user bucket) while placing it strictly before `validate` and `reportMessage` prevents an authenticated attacker from probing arbitrary `messageId`s or spamming invalid payloads without exhausting the `10` / `15` min budget.

#### 2.1.3 Auto-Detection Deduplication — Persistent Open Report Semantics (`OQ-8b Option 1`)
- **Confirmed Behavior (Unchanged):**
  - `open_auto_key = IF(status = 'open' AND source = 'auto_detection', CONCAT(kind, ':', COALESCE(tenant_id, ip_hash)), NULL)` with `UNIQUE INDEX abuse_reports_open_auto_uq (open_auto_key)`.
  - `fbl_complaint`, distinct `recipient_report` messages, and `staff` reports always yield `open_auto_key = NULL` and create separate rows (so Personal spam counts accumulate toward `abuse.personal_spam_threshold = 3`).
- **Operational Consequence:**
  - **`payment_abuse`:** While an `open` `auto_detection/payment_abuse` report exists for `tenant_id`, any subsequent declined-payment wave (hours or days later) hits `abuse_reports_open_auto_uq` and resolves to `{ created: false }` — no second open report is created until a staff member dismisses or actions the existing report (which clears `open_auto_key` to `NULL`).
  - **`fraud_signup`:** Identically, while an `open` `auto_detection/fraud_signup` report exists for the same `ip_hash`, any subsequent blocked-signup wave from that IP resolves to `{ created: false }` until the existing open report is dismissed or actioned.
  - **Semantic meaning:** An open `auto_detection` report represents an **ongoing unresolved detection state** for that tenant (or `ip_hash`), not necessarily one isolated incident.
- **Staff Queue Visibility Assessment & Non-Scope Recommendation:**
  - Current `AbuseReportDto` exposes `createdAt` (first open timestamp), `source`, `kind`, `status`, `tenantId`/`hasTenant`/`tenant`, `ipHash`, and initial `details` (`blockedCount`/`declinedCount`, `windowMinutes`, `product`/`latestInvoiceId`).
  - **Limitation:** Because deduplicated collisions return `{ created: false }` without mutating the open row, staff see the *initial* trigger timestamp and count, not how many additional waves occurred while the report stayed open.
  - **Future Visibility Recommendation (Explicitly Out of Stage 2 Scope — Requires Separate Approval):** In a follow-up ticket, consider surfacing either a live count of recent failed payments / blocked sign-ups on the Admin Detail view or an approved schema extension (`last_detected_at`, `wave_count`) updated on collision. Do NOT add time-window bucketing, auto-closure, or schema columns without separate user approval.

#### 2.1.4 Retention and Privacy — `ip_hash`, `details`, `note`, Tenant-Less Reports & `audit_log` (`OQ-9` — **FINAL POLICY DECISION — CONFIRMED BY USER**)
- **Repository & BRD §28 Evidence Inspected:**
  - `AGENT/foundation/brd_extracted.txt` (`§28 سياسة الاحتفاظ بالبيانات`): specifies Mail/Drive (subscription duration), Trash & Deleted Mailboxes (`30 days`), Meeting metadata (`2 years`), Send logs (`3–30 days` by plan; daily usage `13 months`), Suppressions (`permanent`), Audit logs (`2 years`), Invoices/Payments (`>= 5 years`), Cancelled export window (`30 days`), Backups (`30 days`). **BRD §28 defines no conflicting retention duration for `abuse_reports` or `signup_attempts`.**
  - `src/modules/identity/identity.jobs.ts` (`runAuditLogRetention`, lines 428–484) & `src/modules/identity/audit/audit.repository.ts` (`deleteOlderThan`, lines 658–670): deletes `audit_log` rows older than **`AUDIT_LOG_RETENTION_MONTHS = 24`** (2 UTC calendar years) in PK-ordered batches (`AUDIT_LOG_RETENTION_BATCH_SIZE = 1000`, `AUDIT_LOG_RETENTION_MAX_BATCHES = 200`) under `withPlatformSystemLock("audit_log_retention")` from `daily-retention-cleanup`.
  - `src/core/queue/schedules.ts` (lines 24–29) & `src/apps/worker.ts` (lines 362–382): `daily-retention-cleanup` runs daily at `02:00 UTC` on `QUEUE_NAMES.MAINTENANCE`, executing all retention handlers via `Promise.allSettled([...])` and rethrowing the first failure for BullMQ retry.
  - `src/modules/identity/tenants/tenant-final-purge.repository.ts` (`getFinalPurgeCutoff`, lines 7–14; `anonymizeTenantAuditLogsInTx`, lines 110–152) & `src/modules/platform/final-purge.repository.ts` (`purgeTenantPlatformRowsForFinalPurgeInTx`, lines 6–41): after `retention.deleted_account_years` (default **5 years**), deletes tenant-owned platform rows and anonymizes (preserving) remaining `audit_log` rows before `DELETE FROM tenants`.
  - `src/config/env.ts` (`ENCRYPTION_KEY`, lines 73–76): single 64-hex-char key.
  - **Conflict check:** Zero conflict found between the user's confirmed `OQ-9` decisions and `BRD §28` or existing retention code.
- **Confirmed Policy Decisions (`OQ-9` — FINAL POLICY DECISION — CONFIRMED BY USER):**
  - **`OQ-9.1` (Tenant-less `fraud_signup` retention):** Tenant-less `fraud_signup` reports (`source = 'auto_detection'`, `kind = 'fraud_signup'`, `tenant_id IS NULL`) have a retention period of **90 days**, measured from `created_at`.
  - **`OQ-9.2` (`ip_hash` retention):** `ip_hash` is retained for the same lifetime as its report and deleted together with the report row at the 90-day retention deadline. **No earlier independent expiry or anonymization rule.**
  - **`OQ-9.3` (`details` retention):** `details` is retained for the same lifetime as its report and deleted together with the report row at the 90-day retention deadline. **No earlier independent redaction or deletion rule.**
  - **`OQ-9.4` (Open vs. handled parity):** Open (`open`) and handled (`actioned`, `dismissed`) tenant-less `fraud_signup` reports have the **same 90-day retention period**, measured strictly from `created_at`. Retention is **never** extended based on `status`, `handled_at`, or open state.
  - **`OQ-9.5` (Relationship with `audit_log`):** The existing independent `audit_log` retention policy of **24 months** (`runAuditLogRetention`) is accepted and preserved unchanged. Deleting a tenant-less abuse report after 90 days does **not** delete its corresponding `audit_log` rows and does **not** shorten or modify `audit_log` retention.
  - **`OQ-9.6` (HMAC key rotation):** Current operational assumption: **no HMAC key rotation is planned**. Do **not** add key-version columns, multi-key lookup, hash migration, rehashing, or a key-rotation mechanism in this task. (This is an operational assumption, not a technical guarantee that the key can never change; if a future security or operational event requires key rotation, it must be handled via a separately reviewed decision and migration plan.)
- **Exact Scope & Retention Boundaries:**
  - **In scope for 90-day automated deletion:** Strictly tenant-less `fraud_signup` reports (`source = 'auto_detection' AND kind = 'fraud_signup' AND tenant_id IS NULL`) with `created_at <= cutoff` (`now - 90 days`), regardless of `status` (`open`, `actioned`, or `dismissed`).
  - **Explicitly excluded from 90-day deletion:**
    - **Tenant-associated `abuse_reports` (`tenant_id IS NOT NULL`):** NOT subject to the 90-day policy; preserved until deleted during the existing **5-year Tenant Final Purge** (`purgeTenantPlatformRowsForFinalPurgeInTx`) so `DELETE FROM tenants` remains FK-safe.
    - **`audit_log`:** Remains solely on its existing independent **24-month** retention policy (`runAuditLogRetention`) and Tenant Final Purge anonymization.
    - **No early field redaction:** `ip_hash`, `details`, and `note` are never deleted or redacted before the parent row is deleted.
    - **No schema changes for retention:** Approved `OQ-7b` schema, HMAC algorithm, `ip_hash` representation, columns, constraints, and indexes remain 100% unchanged.
- **Stage 2 Implementation Requirements (Document Only — Not Implemented in Stage 1):**
  1. **Eligibility query:** Select rows strictly matching `source = 'auto_detection' AND kind = 'fraud_signup' AND tenant_id IS NULL AND created_at <= ${cutoff}` (where `cutoff` is `now - 90 days`, independent of `status`). Supported without adding any new schema column, table, or index via approved indexes `abuse_reports_created_id_idx (created_at, id)` and `abuse_reports_source_kind_status_created_idx (source, kind, status, created_at, id)`.
  2. **Whole-row deletion:** Deleting the report row deletes its current-state columns, `ip_hash`, `details`, and `note` atomically in the same `DELETE`; no separate earlier field-cleanup job is created. Historical `audit_log` entries remain untouched under the 24-month policy.
  3. **Concurrency & isolation safety:**
     - Single-runner execution guarded by `withPlatformSystemLock("tenantless_fraud_signup_abuse_retention", ...)` (following the exact pattern of `runAuditLogRetention` in `src/modules/identity/identity.jobs.ts`).
     - Delete in bounded PK-ordered batches (`SELECT id ... ORDER BY created_at ASC, id ASC LIMIT batchSize` then `DELETE FROM abuse_reports WHERE id IN (...) AND tenant_id IS NULL AND source = 'auto_detection' AND kind = 'fraud_signup' AND created_at <= ${cutoff}`) so each batch holds brief row locks, never touches tenant-associated rows, and never deadlocks concurrent staff `dismiss` or `fraud_signup` auto-detection inserts.
     - Note on `open_auto_key`: deleting an `open` tenant-less row after 90 days removes its `open_auto_key` entry automatically, cleanly allowing a new report if that IP triggers a new blocked-signup wave later.
  4. **Scheduling, batching, observability & failure recovery (Stage 2 technical details grounded in existing `daily-retention-cleanup` conventions):**
     - **Scheduling:** Hook `runTenantlessFraudSignupAbuseRetention()` into the existing `DAILY_RETENTION_CLEANUP_JOB` (`daily-retention-cleanup`, `0 2 * * *` UTC) `Promise.allSettled([...])` list in `src/apps/worker.ts` alongside `runAuditLogRetention()`.
     - **Batching & safety cap:** Follow the existing `runAuditLogRetention` convention (`batchSize = 1000`, `maxBatches = 200`, stopping early when `deleted < batchSize`; exact constants verified in Stage 2 against `identity.jobs.ts`).
     - **Observability:** Emit structured count-only log `logger.info({ job: "tenantless-fraud-signup-abuse-retention", deleted }, "...")` with zero PII / zero `ip_hash` / zero `details` logged; return `{ ran: false, deleted: 0 }` when lock is held.
     - **Failure recovery:** Each batch commits independently; if a mid-run error occurs, `daily-retention-cleanup` rethrows the failure so BullMQ retries the idempotent job, and any remaining eligible rows are deleted on retry or the next daily run without double-deleting or corrupting state.

#### 2.1.5 Current State vs. Audit History (`handled_by`, `handled_at`, `note`, and `audit_log`)
- **Repository Evidence Inspected:**
  - `src/modules/identity/audit/audit.repository.ts` (`PrismaAuditRepository.record`, lines 329–430; `redactSensitiveData`, lines 169–220; `AuditRecordInput`, lines 7–23) and `src/modules/identity/audit/audit.service.ts` (`recordAudit`, lines 78–82).
  - Verified: `record(tx, ctx, input)` executes on the caller's `Prisma.TransactionClient` (`tx`), enforces `actorCount === 1` (`actorStaffId` set, `actorType = "staff"`), honors explicit `tenantId: null` (line 389), and applies `redactSensitiveData` recursively (redacting keys matching `SENSITIVE_KEYS` including `key`, `token`, `secret`, `code`, `password`, `apikey`).
- **Authoritative Separation of Responsibilities:**
  - **`abuse_reports`** is the authoritative **current workflow state** and latest terminal handling metadata (`status`, `handled_by`, `handled_at`, `note`). `note` (`VARCHAR(500) NULL`) is strictly a bounded current handling note — **never** a substitute for immutable audit history.
  - **`audit_log`** is the authoritative **durable append-only historical record** (`FR-ADM-02`, `BR-21`) of every staff report creation, dismiss, and act decision, plus `identity.tenant_status_changed` when `changeStatus` blocks the tenant.
- **Exact Atomic Audit Contracts (Gaps from Rev 3 Corrected — Zero Schema Changes):**
  - Every `POST /admin/v1/abuse-reports`, `/dismiss`, and `/act` writes its `audit_log` row inside the **exact same `db.$transaction`** as the `abuse_reports` write and `outbox_events` insert.
  - Payload keys intentionally avoid every `SENSITIVE_KEYS` collision (`key`, `code`, `token`, `secret`, `password`):
    - **Staff create (`platform.abuse_report_created`):** `tenantId: input.tenantId`, `targetType: "abuse_report"`, `targetId: report.id`, `before: null`, `after: { source: "staff", kind: input.kind, status: "open", note: input.reason ?? null }`.
    - **Dismiss (`platform.abuse_report_dismissed`):** `tenantId: report.tenantId` (`null` for `fraud_signup`), `targetType: "abuse_report"`, `targetId: report.id`, `before: { status: "open", handledBy: null, handledAt: null, note: report.note }`, `after: { status: "dismissed", handledBy: staffId, handledAt: nowIso, note: reason ?? null, reason: reason ?? null }`.
    - **Act (`platform.abuse_report_actioned`):** `tenantId: report.tenantId`, `targetType: "abuse_report"`, `targetId: report.id`, `before: { status: "open", handledBy: null, handledAt: null, note: report.note }`, `after: { status: "actioned", handledBy: staffId, handledAt: nowIso, action: "block", note: reason ?? null, reason: reason ?? null }`.

#### 2.1.6 Index Count — Documentation Consistency Verification (`OQ-7b` Approved Schema)
- **Exact Recount of Approved Rev 3 `abuse_reports` Indexes (Zero Index Definitions Changed):**
  - **Primary Key (`1`):** `PRIMARY KEY (id)`
  - **Unique Secondary Indexes (`2`):**
    1. `UNIQUE INDEX abuse_reports_dedupe_key_uq (dedupe_key)`
    2. `UNIQUE INDEX abuse_reports_open_auto_uq (open_auto_key)`
  - **Non-Unique Secondary Indexes (`7`):**
    1. `INDEX abuse_reports_tenant_kind_status_created_idx (tenant_id, kind, status, created_at)`
    2. `INDEX abuse_reports_tenant_source_kind_status_idx (tenant_id, source, kind, status)`
    3. `INDEX abuse_reports_status_created_id_idx (status, created_at, id)`
    4. `INDEX abuse_reports_source_kind_status_created_idx (source, kind, status, created_at, id)`
    5. `INDEX abuse_reports_ip_hash_kind_status_idx (ip_hash, kind, status)`
    6. `INDEX abuse_reports_created_id_idx (created_at, id)`
    7. `INDEX abuse_reports_handled_by_idx (handled_by)`
- **Reconciled Counts Used Everywhere in Rev 5:**
  - **Total index entries (including Primary Key):** `10`
  - **Secondary indexes (excluding Primary Key):** `9` (`2` unique secondary indexes + `7` non-unique secondary indexes)
- **Verification Against Current Prisma Schema:** Inspected `prisma/schema/platform.prisma` directly — `AbuseReport` does not exist yet on the repository, so there is zero existing-schema discrepancy; Stage 2 will create `AbuseReport` verbatim matching §7.1.
- **Inconsistency Fixed:** Rev 3 §5.1 previously stated `"8 indexes including 2 unique indexes"`, undercounting the `9` secondary indexes by 1 (and omitting the PK). Reconciled identically across `IMPLEMENTATION_PLAN.md` and `HANDOFF.md`, preserving every exact approved index column list and order.

---

### 2.2 Full Cross-Plan & Cross-Module Conflict Audit Matrix

| Area | Repository Evidence (File & Symbol) | Classification | Audit Result |
|---|---|---|---|
| **OQ-1** Send FBL TX & dedupe | `src/modules/send/events/event.service.ts` (`DeliveryResultService.applyInTransaction`), `event.repository.ts` (`createResultTxOps#insertEvent`, `DuplicateResultSignal`, `withDeadlockRetry`) | **Verified compatible** | `recordAbuseReportInTx(tx, ...)` runs after Step 3 `UNIQUE(message_id, dedupe_key)` inside the same `tx`; rollback/retry cannot double-insert or partial-commit. |
| **OQ-2 / OQ-2b** Recipient endpoint & trusted provenance | `src/integrations/mail-server/index.ts` (`createMailServer`), `mail-server.interface.ts` (`MailMessage`, `SendWebmailMessageInput`, `SubmitMessageInput`), `fake.mail-server.ts` (`sendMessage`, `seedMessage`, `appendMessages`), `src/modules/mail/messages/message.service.ts` (`sendMessage`) | **Documentation inconsistency corrected** + **External dependency/release blocker** | Removed unsafe `message.from` fallback; trusted `senderProvenance.senderTenantId` + `authenticatedMailReal === true` now mandatory. Real MTA provenance is an explicit `[REAL-MS]` release blocker (`MAIL_SERVER_PROVIDER="real"` unimplemented). |
| **OQ-2c** Rate limit, self-reports & branch dependency | `src/core/http/rate-limit.ts` (`rateLimitByUser`), `src/core/http/validate.ts` (`validate`), `src/modules/mail/messages/message.routes.ts` (`readGuards`), `git ls-tree origin/main src/modules/mail/` | **Verified compatible** + **External dependency/release blocker** | Deterministic middleware order locks endpoint-attempt quota (`10` / `15` min → `429 RATE_LIMIT_EXCEEDED`). `feat/mail-webmail-messages` merge to `origin/main` remains a pre-Stage-2 branch blocker. |
| **OQ-3** Nullable `tenant_id` | `prisma/schema/platform.prisma`, `src/modules/platform/abuse/*`, `src/modules/identity/audit/audit.repository.ts` (`AuditRecordInput.tenantId`) | **Verified compatible** | Nullable `tenant_id` FK (`RESTRICT`) + CHECK `abuse_reports_tenant_required_chk` + `409 ABUSE_REPORT_NO_TENANT` on `act(block)` + `audit_log.tenant_id = NULL` all verified compatible. |
| **OQ-3b** All `signup_attempts` writers & `failed_otp` exclusion | `src/modules/identity/auth/{signup-guard.service.ts,signup-guard.repository.ts,auth.service.ts (L957-1014),auth.repository.ts (L2251),viewer-auth.service.ts (L215,390)}`, `otp/otp.repository.ts`, `personal/personal.repository.ts (L480)` | **Verified compatible** | Centralizing `evaluateFraudSignupAbuseForIp` across `PrismaSignupGuardRepository.recordAttempt` + `PrismaAuthRepository.recordSignupAttempt` covers all 4 `blocked_*` writers, excludes `failed_otp`, and cannot double-trigger. |
| **OQ-4** `payments.created_at` backfill & writers | `prisma/schema/billing.prisma` (`Payment`, `Invoice`), `src/modules/billing/{kashier-webhooks/kashier-webhook.jobs.ts,billing.jobs.ts,overage/overage.service.ts,final-purge.repository.ts,invoices/invoice.repository.ts}` | **Verified compatible** + **Technical implementation detail requiring Stage 2 verification** | 3-step backfill (`COALESCE(p.paid_at, i.created_at)`) prevents false post-deploy triggers; `kashier_webhook_events.event_id` + `payments.kashier_transaction_id` prevent retry inflation. Live MySQL migration backfill verified at Pre-PR Gate. |
| **OQ-5** Personal spam suspension composition | `src/modules/mail/mail.jobs.ts` (`handleApplyAccountStateJob`, `mapTenantStatusToMailAccountState`), `mail.queue.ts` (`enqueueCoalescedSyncJob`), `mail.events.ts`, `src/modules/mail/messages/message.service.ts` (`sendMessage`), `src/modules/personal/accounts/{account.repository.ts,account.service.ts}`, `src/apps/wire-personal-deps.ts` | **Verified compatible** + **Technical implementation detail requiring Stage 2 verification** | Composed `resolveEffectiveMailAccountState` + coalesced enqueue + `personal.spam_suspension_changed` critical listener + hourly drift reconciler + pre-quota webmail `403 PERSONAL_SPAM_SUSPENDED` preserve incoming mail and independent tenant restrictions. |
| **OQ-6** Staff permission matrix | `src/core/auth/permissions.ts` (`StaffPermissionAction`, `ALL_STAFF_ACTIONS`, `STAFF_PERMISSIONS_MATRIX`), `src/core/auth/staff-auth.ts` (`requireStaff`, `requireStaffCan`) | **Verified compatible** | `abuse.read` (`super_admin`, `deliverability`, `support`), `abuse.report` (`super_admin`, `deliverability`, `support`), `abuse.manage` (`super_admin`, `deliverability`); `finance` & `sales` denied (`403`). |
| **OQ-7** Dismiss/Act TX & audit behavior | `src/modules/identity/audit/audit.repository.ts` (`record`, `redactSensitiveData`, `SENSITIVE_KEYS`), `src/modules/identity/tenants/tenant-status.service.ts` (`changeStatus`), `src/modules/platform/platform.events.ts` (`handleTenantStatusChangedForTeamAlert`) | **Documentation inconsistency corrected** | Atomic `audit_log` payloads enriched with `handledAt` and prior `note`, verified free of `SENSITIVE_KEYS` collisions; `changeStatus(..., to: "blocked")` triggers `403 ACCOUNT_BLOCKED` and `FR-ADM-04` team alert automatically. |
| **OQ-7b** Final approved schema, constraints & indexes | `IMPLEMENTATION_PLAN.md §7.1`, `prisma/schema/{platform,identity}.prisma`, `prisma/README.md` | **Verified compatible** + **Documentation inconsistency corrected** | Marked **FINAL ARCHITECTURAL APPROVAL — CONFIRMED BY USER**; index counts reconciled to **10 total index entries (1 PK + 9 secondary: 2 unique, 7 non-unique)**. |
| **OQ-8** Thresholds & settings | `src/modules/platform/settings/setting.schemas.ts`, `prisma/seed/platform.seed.ts` | **Verified compatible** | All 5 approved `abuse.*` keys fit existing `positiveInteger` schema & idempotent seed patterns. |
| **OQ-8b** `open_auto_key` generated column & MySQL 8 compatibility | `prisma/migrations/*` (7 existing `VIRTUAL` generated columns), `IMPLEMENTATION_PLAN.md §7.1` | **Verified compatible** + **Technical implementation detail requiring Stage 2 verification** | Non-mutating `RESTRICT` FK allows `VIRTUAL` `open_auto_key` in MySQL 8; NULL-bypass closed via CHECK; persistent open-report semantics documented. Real MySQL DDL/collision verified at Pre-PR Gate. |
| **5-Year Final Purge & FK** | `src/modules/platform/final-purge.repository.ts` (`purgeTenantPlatformRowsForFinalPurgeInTx`), `src/modules/identity/tenants/tenant-final-purge.repository.ts` (L214 `DELETE FROM tenants`), `src/apps/wire-retention-deps.final-purge.test.ts` | **Verified compatible** | Adding `DELETE FROM abuse_reports WHERE tenant_id = ${tenantId}` prevents MySQL Error `1451` during 5-year tenant final purge. |
| **Retention & Privacy (`OQ-9`)** | `AGENT/foundation/brd_extracted.txt` (§28), `src/modules/identity/identity.jobs.ts` (`runAuditLogRetention`, 24 months), `src/modules/identity/audit/audit.repository.ts` (`deleteOlderThan`), `src/core/queue/schedules.ts` (`daily-retention-cleanup`), `src/apps/worker.ts` (L362–382), `tenant-final-purge.repository.ts` (5 years), `src/config/env.ts` (`ENCRYPTION_KEY`) | **Verified compatible** + **Technical implementation detail requiring Stage 2 verification** | **`OQ-9` FINAL POLICY DECISION — CONFIRMED BY USER:** 90-day retention (from `created_at`, open & handled identical, whole-row deletion including `ip_hash` & `details`) for tenant-less `fraud_signup` reports only; tenant-associated reports stay on 5-year Tenant Final Purge; `audit_log` stays on 24-month retention; no HMAC key rotation planned. Zero conflict with BRD §28 or existing code; batching/lock/schedule execution verified in Stage 2 tests & Pre-PR Gate. |
| **Outbox ownership & module direction** | `src/core/events/{events.ts,outbox.ts,event-bus.ts}`, `src/apps/{api.ts,worker.ts,wire-personal-deps.ts}`, `src/modules/platform/index.ts` | **Verified compatible** | Strictly acyclic (`0` cycles): `send`/`mail`/`billing`/`identity`/`personal` → `platform/index.ts`; upward notifications strictly via post-commit outbox; admin routes mounted in `api.ts` only; `mail` ↔ `personal` via DI in `wire-personal-deps.ts`. |
| **Test conventions & Stage 2 pre-generate build** | `src/modules/platform/alerts/team-alert.repository.ts`, `src/modules/send/events/event.repository.ts` | **Verified compatible** | Standalone union types + parameterized `Prisma.sql` keep `typecheck`, `build`, `lint`, `check:circular`, `prisma validate`, and all offline Jest suites passing in Stage 2 prior to `prisma generate`. |

### 2.3 BRD, Schema Lessons, Architecture, and UI References
| Source | Reference | Summary |
|---|---|---|
| `Mail_Real_BRD_v1.8` | `§16 Abuse and fraud`, `FR-PER-20`, `§25 Blocked`, `§5.2 Staff roles`, `FR-ADM-02`, `FR-ADM-04`, `BR-18`, `BR-21`, `FR-DLV-02`, `FR-VWR-07`, `L-14`, `§28 Data Retention` | Abuse queue, Personal automatic spam suspension + manual review, admin block ("contact support"), staff RBAC, immutable audit, team alert, permanent complaint suppressions, Send auto-pause, signup protection, and data retention rules (no `abuse_reports` retention rule in §28). |
| `Mail_Real_Schema_Lessons` | `platform.abuse_reports` | Baseline 7 columns (`id`, `tenant_id NOT NULL`, `source`, `kind`, `status`, `handled_by`, `created_at`). **Confirmed architectural deviations (`OQ-3B`, `OQ-7b`, `OQ-8b` — FINAL ARCHITECTURAL APPROVAL — CONFIRMED BY USER):** nullable `tenant_id`, 5 additional stored columns (`handled_at`, `note`, `ip_hash`, `dedupe_key`, `details`), 1 `VIRTUAL` generated column (`open_auto_key`), 3 CHECK constraints, and 10 total index entries (`1` PK + `9` secondary) — documented in `prisma/README.md`. |
| `Mail_Real_Backend_Architecture` | `§4–5`, `§11`, `§12`, `§13`, `§14`, `§20` | `platform` is lowest module; zero imports of higher modules; post-commit outbox events upward; settings in `platform_settings`; idempotent handlers; real MTA not yet selected (`§14`, `§20`). |
| `MailReal-Desktop-Complete.html` | Screens `11.11`, `13.3` | Screen `11.11`: Abuse & Fraud queue (including unassociated signals). Screen `13.3`: Admin-blocked account notice ("contact support"). |

---

## 3. Decision Log — Confirmed Decisions, Dependencies & Unresolved Policy Items

### 3.1 Confirmed by the User (Locked for Stage 2)
| ID | Topic | Status & Confirmed Decision | Architectural Effect |
|---|---|---|---|
| **OQ-1** | Send FBL complaint intake | **CONFIRMED — Option A:** `recordAbuseReportInTx(tx, { tenantId, source: "fbl_complaint", kind: "spam", details: { messageId, sendEventId } })` inside `DeliveryResultService.applyInTransaction`. | Atomic with `send_events`, `send_messages`, `suppressions`, and `outbox_events`; protected by Step 3 `UNIQUE(message_id, dedupe_key)` rollback gate. |
| **OQ-2** | `recipient_report` HTTP surface | **CONFIRMED — Option B:** `POST /api/v1/mail/messages/:id/report` calling `platform/index.ts#recordAbuseReport`. | Authenticated recipient only; DB-deduplicated per `(mailboxId, messageId)`; uniform `202 Accepted { accepted: true }` with zero cross-tenant leakage. |
| **OQ-2b** | Recipient sender provenance | **CONFIRMED — Option A (Clarified in Rev 4):** Optional MTA-stamped `senderProvenance?: { authenticatedMailReal: boolean; dkimAligned?: boolean; senderTenantId?: string | null }` on `MailMessage` & `FakeMailServer`. | **Trusted `authenticatedMailReal === true` AND `senderTenantId` mandatory; zero fallback to `message.from` header.** Real MTA implementation is an explicit `[REAL-MS]` release blocker. |
| **OQ-2c** | Recipient defaults & branch order | **CONFIRMED:** Endpoint-attempt rate limit `10` / `15` min per user (`rateLimitByUser` → `429 RATE_LIMIT_EXCEEDED`); same-tenant self-reports silently return `202 { accepted: true }`; wait for `feat/mail-webmail-messages` merge into `origin/main` before Stage 2. | Deterministic middleware ordering (§2.1.2) and clean Stage 2 branch off updated `origin/main`. |
| **OQ-3** | `fraud_signup` & `tenant_id` | **CONFIRMED — Option B:** Nullable `abuse_reports.tenant_id` (`CHAR(36) NULL`). Never infer tenant from a shared IP. | Documented deviation in `prisma/README.md`; `hasTenant: false` / `tenant: null` in Admin DTOs; `dismiss` allowed (`audit_log.tenant_id = NULL`); `act(block)` refused (`409 ABUSE_REPORT_NO_TENANT`). |
| **OQ-3b** | `failed_otp` classification | **CONFIRMED — Option A:** Exclude `failed_otp`; count ONLY `blocked_ip_limit`, `blocked_captcha`, `blocked_cap`, `blocked_duplicate` across all identity signup-attempt writers. | Unified across `PrismaSignupGuardRepository.recordAttempt` and `PrismaAuthRepository.recordSignupAttempt` (including all 4 `auth.service.ts` sites). |
| **OQ-4** | `payment_abuse` rolling window | **CONFIRMED — Option A:** Add `payments.created_at` via safe 3-step backfill (`COALESCE(p.paid_at, i.created_at)`) + index `(tenant_id, status, created_at)`. | Durable MySQL rolling window over `status = 'failed'`; prevents pre-migration historical false triggers; retry-safe. |
| **OQ-5** | Runtime effect of `personal_accounts.spam_suspended_at` | **CONFIRMED — Option B:** Composed MailServer outbound-sending suspension (`resolveEffectiveMailAccountState`) + webmail pre-send guard (`403 PERSONAL_SPAM_SUSPENDED`), preserving incoming mail and `tenants.status`. | Never overrides independent tenant restrictions; coalesced `mail.apply-account-state` + critical `personal.spam_suspension_changed` listener + hourly drift reconciler; converted `business` tenants exempt. |
| **OQ-6** | Staff permissions (`§5.2`) | **CONFIRMED — Option B:** `abuse.read` (`super_admin`, `deliverability`, `support`), `abuse.report` (`super_admin`, `deliverability`, `support`), `abuse.manage` (`super_admin`, `deliverability`); `finance` & `sales` denied (`403`). | Explicit least-privilege matrix in `src/core/auth/permissions.ts`. |
| **OQ-7 (Act)** | Decision endpoint contract | **CONFIRMED — Act Option A:** Separate `POST /admin/v1/abuse-reports/:id/dismiss` (`{ reason? }`) and `POST /admin/v1/abuse-reports/:id/act` (`{ action: "block", reason? }`). | Refuses non-open (`409 ABUSE_REPORT_ALREADY_HANDLED`) and `tenant_id = NULL` on block (`409 ABUSE_REPORT_NO_TENANT`). |
| **OQ-7b (Schema)** | Extended `abuse_reports` schema, constraints & indexes | **FINAL ARCHITECTURAL APPROVAL — CONFIRMED BY USER:** Exact Rev 3 specification — 5 additional stored columns (`handled_at`, `note`, `ip_hash`, `dedupe_key`, `details`), `open_auto_key` `VIRTUAL` generated column, 3 CHECK constraints, `RESTRICT` FKs, and 10 total index entries (`1` PK + `9` secondary: `2` unique, `7` non-unique), plus documented deviation from `Mail_Real_Schema_Lessons`. | Locked verbatim for Stage 2 migration & `prisma/README.md` (no further schema approval needed). |
| **OQ-8 (Thresholds)** | `platform_settings` defaults | **CONFIRMED:** `abuse.personal_spam_threshold = 3`, `abuse.fraud_signup_threshold = 5`, `abuse.fraud_signup_window_minutes = 60`, `abuse.payment_decline_threshold = 5`, `abuse.payment_decline_window_minutes = 60`. | Seeded in `prisma/seed/platform.seed.ts` and Zod-validated in `setting.schemas.ts`. |
| **OQ-8b (Dedupe)** | Auto-detection deduplication | **CONFIRMED — Option 1:** Strict DB-enforced dedupe via `VIRTUAL` generated column `open_auto_key` + `UNIQUE INDEX abuse_reports_open_auto_uq`. | Strictly race-free persistent open-state semantics (§2.1.3); FBL, distinct recipient, and staff reports stay `open_auto_key = NULL`. |
| **OQ-9 (Retention & Privacy)** | Tenant-less `fraud_signup` retention, `ip_hash`/`details`, `audit_log`, HMAC rotation | **FINAL POLICY DECISION — CONFIRMED BY USER (`OQ-9.1`–`OQ-9.6`):** 90-day retention from `created_at` strictly for tenant-less `fraud_signup` reports (`tenant_id IS NULL`, open & handled identical); `ip_hash` and `details` deleted with the report at 90 days (no earlier expiry/redaction); tenant-associated reports remain on 5-year Tenant Final Purge; `audit_log` remains unchanged at 24 months; no HMAC key rotation planned (operational assumption — zero rotation mechanism added). | Zero schema changes required; bounded single-runner cleanup hooked into existing `daily-retention-cleanup` (§2.1.4); `audit_log` and tenant-associated reports untouched. |

### 3.2 Remaining Readiness Gates & External Dependencies (Zero Unresolved Policy Decisions)
1. **Pre-Stage-2 Branch Prerequisite (`OQ-2c` — External/Branch Dependency):** `feat/mail-webmail-messages` must be merged into `origin/main` before Stage 2 creates its feature branch from fetched `origin/main`.
2. **Stage 1 Approval + Exact Branch Name (Workflow Gate):** Explicit user Stage 1 approval and the exact Stage 2 branch name are required before Stage 2 begins (`AGENT/TASK_INSTRUCTIONS.md §8`).
3. **Production Release Blocker (`[REAL-MS]` — External Dependency):** `MAIL_SERVER_PROVIDER="real"` is not implemented yet (`src/integrations/mail-server/index.ts`). Real production recipient-report attribution requires the future real MTA adapter to strip untrusted inbound provenance headers and stamp authenticated `senderProvenance.senderTenantId` (`§2.1.1`). *(Does not block Stage 2 implementation against `FakeMailServer`.)*
4. **Stage 2 Technical Implementation Verifications (Non-Policy):** Live MySQL 8 DDL/migration verification of `abuse_reports` (`VIRTUAL` `open_auto_key` + `RESTRICT` FKs + 3 CHECK constraints), `payments.created_at` 3-step backfill, concurrent `P2002`/`1062` collision handling, and `runTenantlessFraudSignupAbuseRetention` batching/lock/retry behavior (verified in Stage 2 Jest suites and separately approved Pre-PR Verification Gate).

---

## 4. Existing Functionality and Components to Reuse

| Existing Component | Path | How We Reuse It |
|---|---|---|
| Tenant status transition & blocking | `src/modules/identity/tenants/tenant-status.service.ts` (`changeStatus`) | Called by `identity`'s `platform.abuse_report_actioned` listener with `to: "blocked"` and the staff actor. |
| FR-ADM-04 team alerts | `src/modules/platform/platform.events.ts` (`handleTenantStatusChangedForTeamAlert`) & `team-alert.service.ts` (`raiseTeamAlert`) | Automatically invoked when `changeStatus(..., to: "blocked")` commits and relays `identity.tenant_status_changed`. |
| Blocked-account enforcement (§25) | `src/core/auth/require-status.ts`, `api-key-auth.ts`, `auth.service.ts`, `meeting.routes.ts` | Automatically rejects blocked tenants with `403 ACCOUNT_BLOCKED` ("contact support"). |
| Mail account-state job & coalescing | `src/modules/mail/mail.jobs.ts` (`handleApplyAccountStateJob`, `mapTenantStatusToMailAccountState`) & `mail.queue.ts` (`enqueueCoalescedSyncJob`) | Extended with composed `resolveEffectiveMailAccountState` via DI (`wire-personal-deps.ts`) and upgraded to coalesced enqueueing. |
| Own-mailbox webmail lookup & send guards | `src/modules/mail/messages/message.repository.ts` (`findOwnMailboxForWebmail`), `message.service.ts`, `mail.addresses.ts` (`buildMailServerAddress`) | Reused by `POST /api/v1/mail/messages/:id/report` and by the webmail pre-send `isPersonalSpamSuspended` guard. |
| User rate limiting | `src/core/http/rate-limit.ts` (`rateLimitByUser`) | Reused directly as `rateLimitByUser(15 * 60 * 1000, 10, "recipient-report")` (`429 RATE_LIMIT_EXCEEDED`). |
| Staff auth & RBAC | `src/core/auth/staff-auth.ts` (`requireStaff`, `requireStaffCan`) & `src/core/auth/permissions.ts` (`STAFF_PERMISSIONS_MATRIX`) | Guards `/admin/v1/abuse-reports*`; rejects customer tokens (`403`) and missing/invalid tokens (`401`). |
| Audit logging (incl. `tenantId: null`) | `src/modules/identity/audit/audit.service.ts` (`recordAudit` via `identity/index.ts`) & `audit.repository.ts` (`PrismaAuditRepository.record`) | Injected into `AbuseAdminService` at `src/apps/api.ts`; verified atomic in caller `tx` and `tenantId: null`-safe. |
| Tenant hydration (no cross-module joins) | `src/modules/identity/identity.public.ts` (`findTenantNamesByIds`, `findTenantBasicInfoById`, `getTenantKind`) | Injected at `src/apps/api.ts` (Admin + Recipient tenant verification) and `src/apps/wire-personal-deps.ts`. |
| Platform 5-year final purge | `src/modules/platform/final-purge.repository.ts` (`purgeTenantPlatformRowsForFinalPurgeInTx`) | Extended with `DELETE FROM abuse_reports WHERE tenant_id = ${tenantId}` so 5-year tenant deletion stays FK-safe (tenant-associated reports only). |
| Daily retention scheduler & single-runner lock | `src/core/queue/schedules.ts` (`daily-retention-cleanup`), `src/apps/worker.ts` (L362–382), `src/modules/platform/index.ts` (`withPlatformSystemLock`) | Reused to run 90-day tenant-less `fraud_signup` cleanup (`runTenantlessFraudSignupAbuseRetention`) in bounded batches alongside `runAuditLogRetention` without touching `audit_log` or tenant-associated rows (`OQ-9`). |
| Transactional outbox & critical bus | `src/core/events/outbox.ts` (`outbox.add`) & `src/core/events/event-bus.ts` (`eventBus.subscribeCritical`) | Publishes `platform.abuse_report_*` and `personal.spam_suspension_changed` post-commit with automatic retry on failure. |
| Send delivery result transaction | `src/modules/send/events/event.service.ts` (`DeliveryResultService.applyInTransaction`) & `event.repository.ts` (`ResultTxOps`) | Calls `recordAbuseReportInTx(tx, ...)` inside the `UNIQUE(message_id, dedupe_key)` transaction on `complained` results. |
| Sign-up guard & Kashier webhook | `src/modules/identity/auth/{signup-guard.repository,auth.repository}.ts` & `src/modules/billing/kashier-webhooks/kashier-webhook.jobs.ts` | Hook points for `fraud_signup` (`tenantId: null`) and `payment_abuse` (`payments.created_at` rolling window) auto-detection intakes. |

---

## 5. Files & Modules to Create or Modify (Stage 2 Only — Not Touched in Stage 1)

### 5.1 Database & Seed Files (Prepared Only in Stage 2 — Never Executed)
- **Modify** `prisma/schema/platform.prisma`: add enums `AbuseReportSource`, `AbuseReportKind`, `AbuseReportStatus` and model `AbuseReport` (`@@map("abuse_reports")`) with the final approved 12 stored columns + 1 mapped `VIRTUAL` generated column `openAutoKey` and 10 total index entries (`1` PK + `9` secondary: `2` unique, `7` non-unique) (§7.1).
- **Modify** `prisma/schema/identity.prisma`: add back-relations `abuseReports AbuseReport[]` on `Tenant` and `handledAbuseReports AbuseReport[] @relation("AbuseReportHandler")` on `StaffUser`.
- **Modify** `prisma/schema/billing.prisma`: add `createdAt DateTime @default(now()) @map("created_at") @db.DateTime(3)` and `@@index([tenantId, status, createdAt], map: "payments_tenant_status_created_idx")` on `Payment`.
- **Create** `prisma/migrations/<YYYYMMDDHHMMSS>_abuse_reports/migration.sql`: hand-written SQL creating `abuse_reports` (12 stored columns + 1 `VIRTUAL` generated column `open_auto_key`, 2 `RESTRICT` FKs, 3 CHECK constraints, **10 total index entries: 1 PK + 9 secondary indexes [2 unique, 7 non-unique]**) AND executing the 3-step additive `payments.created_at` backfill + index (§7.2).
- **Modify** `prisma/README.md`: document `abuse_reports`, `open_auto_key` (`VIRTUAL`, never written by app code), all 3 CHECK constraints, `payments.created_at` backfill, and explicit approved `Mail_Real_Schema_Lessons` deviations (`tenant_id` nullable + 5 extended columns + `open_auto_key`).
- **Modify** `prisma/seed/platform.seed.ts`: seed the 5 confirmed `abuse.*` platform settings (`create`-if-missing, idempotent).

### 5.2 Core Files
- **Modify** `src/core/events/events.ts`: add 4 flat JSON-safe typed domain events (`platform.abuse_report_created`, `platform.abuse_report_actioned`, `platform.abuse_report_dismissed`, `personal.spam_suspension_changed`).
- **Modify** `src/core/auth/permissions.ts`: add `"abuse.read"`, `"abuse.report"`, `"abuse.manage"` to `StaffPermissionAction`, `ALL_STAFF_ACTIONS`, and `STAFF_PERMISSIONS_MATRIX` (`OQ-6B`).
- **Modify** `src/core/errors/error-codes.ts`, `messages.ar.ts`, `messages.en.ts`: add `ABUSE_REPORT_NOT_FOUND` (`404`), `ABUSE_REPORT_ALREADY_HANDLED` (`409`), `ABUSE_REPORT_NO_TENANT` (`409`), and `PERSONAL_SPAM_SUSPENDED` (`403`).

### 5.3 Platform Module (`src/modules/platform/abuse/` & `final-purge.repository.ts`)
- **Create** `src/modules/platform/abuse/abuse.types.ts`: standalone union types (`AbuseReportSource`, `AbuseReportKind`, `AbuseReportStatus`), DTOs (`tenantId: string | null`, `hasTenant: boolean`, `tenant`, `handler`, `handledAt`, `note`, `ipHash`, `details`), intake inputs, cursor types, DI interfaces.
- **Create** `src/modules/platform/abuse/abuse.schemas.ts`: Zod `.strict()` schemas for list query (`status`, `source`, `kind`, `tenantId`, `hasTenant`, `limit`, `cursor`, rejecting `tenantId` + `hasTenant=false`), `:id` param, staff report creation, `/dismiss`, and `/act`.
- **Create** `src/modules/platform/abuse/abuse.repository.ts`: parameterized `Prisma.sql` (`$queryRaw` / `$executeRaw`) queries for `abuse_reports` (never writing `open_auto_key`, distinguishing `abuse_reports_open_auto_uq` vs `abuse_reports_dedupe_key_uq` on `P2002`/`1062` while rethrowing unrelated errors). Never queries `tenants` or `staff_users`.
- **Create** `src/modules/platform/abuse/abuse.service.ts`:
  - Pure intake primitives (`recordAbuseReport`, `recordAbuseReportInTx`, `countOpenAbuseReports`, `hashAbuseIp`): validates `(source, kind, tenantId, ipHash)` invariants, handles DB-enforced dedupe (`{ created: false }` with zero duplicate outbox event), inserts `abuse_reports` + `platform.abuse_report_created` outbox atomically.
  - Admin service (`AbuseAdminService` with DI for `recordAudit`, `findTenantSummariesByIds`, `findTenantBasicInfoById`, `findStaffSummariesByIds`): `list`, `getById`, `createStaffReport`, `dismiss`, `act` (with full `audit_log` payloads verified in §2.1.5).
- **Create** `src/modules/platform/abuse/abuse.controller.ts` & `abuse.routes.ts` (`createAdminAbuseRoutes`, mounted directly in `src/apps/api.ts`, NEVER exported from `platform/index.ts`).
- **Modify** `src/modules/platform/final-purge.repository.ts`: add `DELETE FROM abuse_reports WHERE tenant_id = ${tenantId}` inside `purgeTenantPlatformRowsForFinalPurgeInTx` (tenant-associated reports only).
- **Modify** `src/modules/platform/platform.jobs.ts`: add `runTenantlessFraudSignupAbuseRetention` (`OQ-9` — 90-day retention from `created_at` strictly for `source = 'auto_detection' AND kind = 'fraud_signup' AND tenant_id IS NULL`, open & handled identical, whole-row deletion including `ip_hash` & `details`, single-runner via `withPlatformSystemLock`, PK-ordered bounded batches, count-only logging, zero impact on tenant-associated reports or `audit_log`).
- **Modify** `src/modules/platform/settings/setting.schemas.ts`: register Zod `positiveInteger` schemas for the 5 `abuse.*` settings.
- **Modify** `src/modules/platform/index.ts`: export ONLY pure abuse intake/count/hash primitives, types, and `runTenantlessFraudSignupAbuseRetention` (never routes).

### 5.4 Identity Module (`src/modules/identity/`)
- **Modify** `src/modules/identity/identity.public.ts`: add read-only `findStaffSummariesByIds(staffIds)`.
- **Modify** `src/modules/identity/identity.events.ts`: add critical listener `handleAbuseReportActioned` subscribed to `"platform.abuse_report_actioned"` calling `changeStatus(tx, { tenantId, to: "blocked", reason, actor: { kind: "staff", staffId: payload.handledBy, staffRole: payload.handledByRole } })`.
- **Modify** `src/modules/identity/auth/signup-guard.repository.ts`, `auth.repository.ts`, and `signup-guard.service.ts`:
  - Add `countBlockedByIpSince(ip, since)` filtering strictly `result IN ('blocked_ip_limit', 'blocked_captcha', 'blocked_cap', 'blocked_duplicate')` (`OQ-3b Option A`, excluding `failed_otp` and `created`).
  - Centralize `evaluateFraudSignupAbuseForIp(ip, product)` across both `PrismaSignupGuardRepository.recordAttempt` and `PrismaAuthRepository.recordSignupAttempt`, creating `abuse_reports` with `tenantId: null` and `ipHash = hashAbuseIp(ip)` when threshold (`5` / `60m`) is reached.
- **Modify** `src/modules/identity/index.ts`: export `findStaffSummariesByIds` and listener registration.

### 5.5 Personal Module (`src/modules/personal/`)
- **Modify** `src/modules/personal/accounts/account.repository.ts`: `lockByTenantIdForUpdate`, `setSpamSuspendedAtIfEmptyInTx`, `clearSpamSuspendedAtInTx`, `listSpamSuspendedTenantIdsPage`.
- **Modify** `src/modules/personal/accounts/account.service.ts`: `handlePersonalSpamReportCreated`, `handlePersonalSpamReportDismissed` (clears `spam_suspended_at` strictly when `countOpenAbuseReports(tx, tenantId, "spam") === 0`), and `isPersonalSpamSuspended(tenantId)` (exempting converted `business` tenants).
- **Modify** `src/modules/personal/personal.events.ts`: critical listeners for `"platform.abuse_report_created"` and `"platform.abuse_report_dismissed"` (`kind === "spam"`, `tenantId !== null`).

### 5.6 Mail Module & MailServer Integration (`src/modules/mail/`, `src/integrations/mail-server/`)
- **Modify** `src/integrations/mail-server/mail-server.interface.ts`, `fake.mail-server.ts`, & `index.ts`:
  - Add optional `MailMessageSenderProvenance` (`{ authenticatedMailReal: boolean; dkimAligned?: boolean; senderTenantId?: string | null }`) as optional `senderProvenance?: MailMessageSenderProvenance` on `MailMessage`, optional `senderTenantId?: string` on `SendWebmailMessageInput`, and optional `getAccountState?(tenantId: string): Promise<MailAccountState | null>` on `MailServer` (forwarded in `index.ts` and implemented in `FakeMailServer`).
  - In `FakeMailServer`: `sendMessage` stamps `senderProvenance: { authenticatedMailReal: true, senderTenantId: input.senderTenantId ?? null, dkimAligned: true }` on locally delivered recipient copies; `seedMessage` accepts optional `senderProvenance`; `appendMessages` leaves `senderProvenance` undefined.
- **Modify** `src/modules/mail/mail.jobs.ts` & `mail.events.ts`:
  - DI hooks `configurePersonalSpamSuspendedChecker` and `configureListSpamSuspendedPersonalTenants` (wired in `src/apps/wire-personal-deps.ts` → `0` cycles).
  - Pure `resolveEffectiveMailAccountState(tenantStatus, { isPersonalSpamSuspended })`; coalesced `enqueueApplyAccountStateJob`; critical listener on `"personal.spam_suspension_changed"`; hourly `reconcilePersonalSpamSuspendedMailState` in `processMailReconcileDomainRoutingJob`.
- **Modify** `src/modules/mail/messages/` (`message.routes.ts`, `message.schemas.ts`, `message.controller.ts`, `message.service.ts`):
  - `MessageService.sendMessage`: pass `senderTenantId: mailbox.tenantId` to `mailServer.sendMessage(...)`, and check `personalSpamSuspendedChecker(mailbox.tenantId)` after `assertMailboxActive` / `BR-19` domain verification and **before** content checks, draft lookup, and `dailySendLimiter.reserve(...)` (`403 PERSONAL_SPAM_SUSPENDED`).
  - Add `POST /api/v1/mail/messages/:id/report` with deterministic middleware order (§2.1.2) and strict trusted-MTA `senderProvenance.senderTenantId` verification (§2.1.1, zero `message.from` fallback).

### 5.7 Billing & Send Intakes
- **Modify** `src/modules/billing/kashier-webhooks/kashier-webhook.jobs.ts`: emit `billing.payment_failed` in TX on new/transitioned `failed` payment, count `payments WHERE tenant_id = ? AND status = 'failed' AND created_at >= windowStart` via parameterized `Prisma.sql`, and call `recordAbuseReportInTx(tx, { tenantId, source: "auto_detection", kind: "payment_abuse", details: { declinedCount, windowMinutes, latestInvoiceId: invoice.id } })` when `count >= 5`.
- **Modify** `src/modules/send/events/event.service.ts` & `event.repository.ts`: invoke `recordAbuseReportInTx(tx, { tenantId: message.tenantId, source: "fbl_complaint", kind: "spam", details: { messageId: message.id, sendEventId: inserted.id.toString() } })` inside `DeliveryResultService.applyInTransaction` strictly when `result.type === "complained"` after Step 3 `insertEvent`.

### 5.8 Composition Roots
- **Modify** `src/apps/api.ts`: inject `recordAudit`, `findTenantNamesByIds`, `findTenantBasicInfoById`, and `findStaffSummariesByIds` from `src/modules/identity/index.ts` into `AbuseAdminService` (mounted on `staffRouter` at `/abuse-reports`), and wire `findTenantBasicInfoById` for recipient-report sender-tenant existence verification if not already reachable from `mail` (note: `mail` already imports `identity/index.ts`, verified acyclic).
- **Modify** `src/apps/wire-personal-deps.ts` & `src/apps/worker.ts`: wire `configurePersonalSpamSuspendedChecker`, `configureListSpamSuspendedPersonalTenants`, `PersonalAbuseDeps`, `identity`'s `platform.abuse_report_actioned` critical listener, and `runTenantlessFraudSignupAbuseRetention()` inside `DAILY_RETENTION_CLEANUP_JOB` (`Promise.allSettled([...])`, preserving `runAuditLogRetention()` unchanged).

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

### 7.1 Final Approved `abuse_reports` Schema Specification (`OQ-7b` — **FINAL ARCHITECTURAL APPROVAL — CONFIRMED BY USER**)

> **Schema Lessons Deviations (documented in `prisma/README.md`):** Compared to the `Mail_Real_Schema_Lessons` baseline (7 columns, `tenant_id NOT NULL`), this user-approved specification makes `tenant_id` nullable (`OQ-3B`), adds 5 stored operational columns (`handled_at`, `note`, `ip_hash`, `dedupe_key`, `details`, `OQ-7b`), and adds 1 `VIRTUAL` generated column (`open_auto_key`, `OQ-8b Option 1`).

| # | Column | SQL Type | Nullability | Default / Generated / FK | Purpose |
|---|---|---|---|---|---|
| 1 | `id` | `CHAR(36)` | `NOT NULL` | `PRIMARY KEY` (UUID) | Report primary key |
| 2 | `tenant_id` | `CHAR(36)` | `NULL` | `FK -> tenants(id) ON DELETE RESTRICT ON UPDATE RESTRICT` | Target tenant (`NULL` iff `auto_detection` + `fraud_signup`) |
| 3 | `source` | `ENUM('recipient_report','fbl_complaint','auto_detection','staff')` | `NOT NULL` | — | Report intake channel |
| 4 | `kind` | `ENUM('spam','phishing','fraud_signup','payment_abuse')` | `NOT NULL` | — | Abuse/fraud classification |
| 5 | `status` | `ENUM('open','actioned','dismissed')` | `NOT NULL` | `DEFAULT 'open'` | Current workflow state |
| 6 | `handled_by` | `CHAR(36)` | `NULL` | `FK -> staff_users(id) ON DELETE RESTRICT ON UPDATE RESTRICT` | Staff actor for current terminal state |
| 7 | `handled_at` | `DATETIME(3)` | `NULL` | — | UTC timestamp of current terminal state |
| 8 | `note` | `VARCHAR(500)` | `NULL` | — | Bounded current handling note (never a substitute for `audit_log`) |
| 9 | `ip_hash` | `CHAR(64)` | `NULL` | — | Keyed HMAC-SHA256 hex digest of source IP for `fraud_signup` (non-PII, `BR-26`) |
| 10 | `dedupe_key` | `CHAR(64)` | `NULL` | `UNIQUE` (`abuse_reports_dedupe_key_uq`) | SHA-256 hex key for idempotent `recipient_report` (`recipient_report:<mailboxId>:<messageId>`) |
| 11 | `details` | `JSON` | `NULL` | — | Strictly non-PII structured metadata (internal IDs, counts, window minutes, product codes, action) |
| 12 | `created_at` | `DATETIME(3)` | `NOT NULL` | `DEFAULT CURRENT_TIMESTAMP(3)` | Report creation timestamp |
| 13 | `open_auto_key` | `VARCHAR(128)` | `NULL` | `GENERATED ALWAYS AS (IF(status = 'open' AND source = 'auto_detection', CONCAT(kind, ':', COALESCE(tenant_id, ip_hash)), NULL)) VIRTUAL` + `UNIQUE` (`abuse_reports_open_auto_uq`) | Strict DB-enforced dedupe for open `auto_detection` reports (`fraud_signup:<64-hex>` = 77 chars; `payment_abuse:<36-uuid>` = 50 chars). **NEVER written by app code.** |

- **Hand-written MySQL CHECK Constraints (`3`):**
  1. `abuse_reports_handled_status_chk`:
     `((status = 'open' AND handled_by IS NULL AND handled_at IS NULL) OR (status IN ('actioned', 'dismissed') AND handled_by IS NOT NULL AND handled_at IS NOT NULL))`
  2. `abuse_reports_tenant_required_chk`:
     `((source = 'auto_detection' AND kind = 'fraud_signup' AND tenant_id IS NULL AND ip_hash IS NOT NULL) OR (NOT (source = 'auto_detection' AND kind = 'fraud_signup') AND tenant_id IS NOT NULL))`
  3. `abuse_reports_source_kind_chk`:
     `((source = 'fbl_complaint' AND kind = 'spam') OR (source = 'recipient_report' AND kind IN ('spam', 'phishing')) OR (source = 'auto_detection' AND kind IN ('fraud_signup', 'payment_abuse')) OR (source = 'staff'))`
- **Indexes (`10` total index entries = `1` Primary Key + `9` secondary indexes [`2` unique secondary indexes + `7` non-unique secondary indexes]):**
  - **Primary Key (`1`):**
    1. `PRIMARY KEY (id)`
  - **Unique Secondary Indexes (`2`):**
    1. `UNIQUE INDEX abuse_reports_dedupe_key_uq (dedupe_key)`
    2. `UNIQUE INDEX abuse_reports_open_auto_uq (open_auto_key)`
  - **Non-Unique Secondary Indexes (`7`):**
    1. `INDEX abuse_reports_tenant_kind_status_created_idx (tenant_id, kind, status, created_at)`
    2. `INDEX abuse_reports_tenant_source_kind_status_idx (tenant_id, source, kind, status)`
    3. `INDEX abuse_reports_status_created_id_idx (status, created_at, id)`
    4. `INDEX abuse_reports_source_kind_status_created_idx (source, kind, status, created_at, id)`
    5. `INDEX abuse_reports_ip_hash_kind_status_idx (ip_hash, kind, status)`
    6. `INDEX abuse_reports_created_id_idx (created_at, id)`
    7. `INDEX abuse_reports_handled_by_idx (handled_by)`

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
- **Webmail UI Boundary:** Backend endpoint only; no Webmail UI is built in this task. Depends on `feat/mail-webmail-messages` merging into `origin/main` first (`OQ-2c`).
- **Deterministic Middleware Order (§2.1.2):**
  1. `requireAuth` (`401`)
  2. `requireStatus("read-only")` (`403`)
  3. `requireRole("mail.own")` (`403`)
  4. `rateLimitByUser(15 * 60 * 1000, 10, "recipient-report")` (`429 RATE_LIMIT_EXCEEDED` — endpoint-attempt quota)
  5. `validate({ params: messageIdParamSchema, body: reportMessageSchema })` (`422 VALIDATION_FAILED`)
  6. `messageController.reportMessage`
- **Body (`.strict()`):** `{ kind: "spam" | "phishing" }` (any other kind or unknown field → `422 VALIDATION_FAILED`).
- **Execution (Strict Trusted-MTA Provenance — Zero `message.from` Fallback):**
  1. Resolve caller's own mailbox strictly from `(ctx.actor.tenantId, ctx.actor.userId)` via `findOwnMailboxForWebmail` (`404 MAILBOX_NOT_FOUND` if missing).
  2. Fetch `message = await mailServer.getMessage(ownAddress, params.id)` (`404 MESSAGE_NOT_FOUND` if missing from caller's mailbox).
  3. Reject own outbound folders (`sent`, `drafts`) with `422 VALIDATION_FAILED`.
  4. Validate trusted MTA provenance (§2.1.1): require `message.senderProvenance?.authenticatedMailReal === true`, valid UUID `senderTenantId = message.senderProvenance.senderTenantId`, and verified existing tenant (`findTenantBasicInfoById`). **Never infer tenant from `message.from`.**
  5. If provenance is missing/untrusted/contradictory, tenant does not exist, or `senderTenantId === ctx.actor.tenantId` (`OQ-2c`), return `202 Accepted { accepted: true }` with zero report and zero outbox event.
  6. Compute `dedupeKey = sha256("recipient_report:" + ownMailbox.id + ":" + message.id)` and call `recordAbuseReport({ tenantId: senderTenantId, source: "recipient_report", kind: body.kind, dedupeKey, details: { reportedVia: "mail_recipient", messageIdHash: sha256(message.id) } })`. Duplicate calls hit `UNIQUE(dedupe_key)` and return `202 Accepted { accepted: true }`.
- **Success (`202 Accepted`):** `{ "accepted": true }` (zero sender tenant/report metadata leaked).
- **Errors:** `401 UNAUTHORIZED` / `SESSION_EXPIRED`, `403 FORBIDDEN` / `INSUFFICIENT_ROLE` / `ACCOUNT_*`, `404 MAILBOX_NOT_FOUND` / `MESSAGE_NOT_FOUND`, `422 VALIDATION_FAILED`, `429 RATE_LIMIT_EXCEEDED`.

---

## 9. Authentication, Authorization, Security, and Tenant Isolation

- **Admin Queue Isolation:** Customer routes never expose `abuse_reports`. `/admin/v1/abuse-reports*` enforces `requireStaff` + `requireStaffCan("abuse.read" | "abuse.report" | "abuse.manage")`. `finance` and `sales` receive `403`.
- **Recipient Endpoint Isolation:** Zero caller-supplied `tenantId`, `mailboxId`, or `senderEmail`. Message access is strictly bound to caller's own mailbox; strict trusted-MTA `senderProvenance.senderTenantId` eliminates header-`From` spoofing; uniform `202 { accepted: true }` prevents cross-tenant existence probing.
- **Tenant Scoping:** `AbuseReport` is NOT in `PLATFORM_GLOBAL_MODELS` (`src/core/db/tenant-scope.ts`); admin/system repositories use plain `db` with explicit predicates.
- **No Actor/Source Spoofing:** `handledBy` and `actorStaffId` always derive from `ctx.actor.staffId`; `POST /admin/v1/abuse-reports` hardcodes `source = "staff"`.
- **Audit Trail (`FR-ADM-02`, `BR-21`):** Authoritative immutable history in `audit_log` written atomically with every staff create, dismiss, and act (§2.1.5); `abuse_reports.note` is current state only, never an audit substitute.
- **PII Hygiene & Retention (`BR-26`, `OQ-9`):** `ip_hash` stores keyed HMAC-SHA256 hex digest (never raw IP); `details`, logs, and outbox payloads contain only IDs, enums, hashes, and counts. Tenant-less `fraud_signup` rows (together with `ip_hash` and `details`) are deleted at 90 days from `created_at` regardless of status; no HMAC key-rotation mechanism is introduced (operational assumption: no key rotation planned).

---

## 10. Concurrency Risks, Invariants, Locking (`L1` → `L8`), Constraints, and Retry Strategy

| Shared Resource & Invariant | Possible Race Condition | Locking & DB Constraint Strategy | Deadlock / Retry & Idempotency |
|---|---|---|---|
| **Single decision on `abuse_reports`:** Only an `open` report may transition to `dismissed` or `actioned`, at most once. | Two staff click `dismiss` and `act` simultaneously. | Inside `db.$transaction`: `SELECT ... FROM abuse_reports WHERE id = ? FOR UPDATE`, verify `status === 'open'` (`409 ABUSE_REPORT_ALREADY_HANDLED`), verify `tenant_id IS NOT NULL` for `block` (`409 ABUSE_REPORT_NO_TENANT`), conditional `UPDATE ... WHERE id = ? AND status = 'open'` asserting `affectedRows === 1`, plus `audit_log` + `outbox_events` in the same TX. Guarded by `abuse_reports_handled_status_chk`. | Single-row PK lock (outside `L1–L8`) → deadlock-free; second caller receives deterministic `409`. |
| **Send FBL complaint atomicity & dedupe (`OQ-1A`):** Exactly one `abuse_reports` row per unique `send_events(complained)` row. | Duplicate MTA delivery result or BullMQ retry after partial failure / deadlock. | Executes inside `DeliveryResultService.applyInTransaction` AFTER Step 3 `insertEvent` (`UNIQUE(message_id, dedupe_key)`). Duplicate results hit `DuplicateResultSignal` and roll back before `recordAbuseReportInTx`; any post-Step-3 error rolls back both `send_events` and `abuse_reports`. | Strictly atomic & retry-safe via `send_events` unique gate + `withDeadlockRetry`. |
| **Strict auto-detection deduplication (`OQ-8b Option 1`):** Persistent open-state dedupe — at most one `open` `auto_detection` report per `(kind, COALESCE(tenant_id, ip_hash))`. | Two concurrent blocked signups or failed webhooks cross threshold simultaneously, or later wave arrives while report stays open. | `VIRTUAL` generated column `open_auto_key` + `UNIQUE INDEX abuse_reports_open_auto_uq` + `abuse_reports_tenant_required_chk` (guaranteeing non-null key). Second concurrent `INSERT` catches `P2002`/`1062` specifically on `abuse_reports_open_auto_uq` and returns `{ created: false }` without emitting an outbox event. | 100% race-free at MySQL engine level; unrelated DB errors still propagate. |
| **Recipient report idempotency (`OQ-2B`):** Reporting the same message twice from the same mailbox creates at most one row. | Recipient double-clicks Report concurrently. | Deterministic `dedupe_key = sha256("recipient_report:" + mailboxId + ":" + messageId)` + `UNIQUE INDEX abuse_reports_dedupe_key_uq`. Second concurrent `INSERT` catches `P2002`/`1062` on `abuse_reports_dedupe_key_uq` → `{ created: false }` → `202 Accepted`. | Strictly DB-enforced; zero duplicate rows or outbox events. |
| **Personal `spam_suspended_at` & MailServer composition (`FR-PER-20`, `OQ-5B`):** Set once at `>= 3` open spam reports; cleared iff `0` open spam reports remain; never overrides independent `tenants.status` restrictions. | Concurrent `created` vs `dismissed`, billing reactivation while spam-suspended, dismiss after admin block, or MailServer push failure. | Both `personal` handlers run in `db.$transaction`: lock `personal_accounts` row (`FOR UPDATE`) FIRST, re-check `countOpenAbuseReports(tx, tenantId, "spam")`, apply conditional `UPDATE`, write `personal.spam_suspension_changed` in the same TX. Coalesced `mail.apply-account-state` re-reads BOTH fresh `tenants.status` AND fresh `isPersonalSpamSuspended(tenantId)` and pushes `resolveEffectiveMailAccountState(...)`. | Single-row PK lock serializes `created`/`dismissed`; critical outbox listener + BullMQ retries + hourly drift reconciler guarantee convergence without weakening independent restrictions. |
| **Tenant blocking (`§25`):** `platform.abuse_report_actioned` sets `tenants.status = 'blocked'` idempotently. | Outbox relay delivers `platform.abuse_report_actioned` twice. | `identity`'s critical listener runs `db.$transaction(tx => changeStatus(tx, { tenantId, to: "blocked", ... }))`. Already-`blocked` → `noop`; `deleted` → `refused` (logged, no retry loop). | 100% idempotent; `team_alerts.dedupe_key` adds DB-level alert dedupe. |

- **InnoDB Lock Order (`L1` → `L8`):** No transaction acquires locks across `L1 domains`–`L8 mailbox_filters_state`; every lock is a single-table PK lock (`abuse_reports`, `personal_accounts`, or `tenants`).

---

## 11. Error Handling, Logging, and Background-Job Behavior

- **Error Codes (all registered in `error-codes.ts`, `messages.ar.ts`, `messages.en.ts`):**
  - `404`: `ABUSE_REPORT_NOT_FOUND`, `NOT_FOUND`, `MAILBOX_NOT_FOUND`, `MESSAGE_NOT_FOUND`.
  - `409`: `ABUSE_REPORT_ALREADY_HANDLED`, `ABUSE_REPORT_NO_TENANT`, `MAILBOX_NOT_ACTIVE`, `DOMAIN_NOT_VERIFIED`.
  - `403`: `PERSONAL_SPAM_SUSPENDED`, `ACCOUNT_BLOCKED`, `ACCOUNT_SUSPENDED`, `ACCOUNT_CANCELLED`, `ACCOUNT_DELETED`, `FORBIDDEN`, `INSUFFICIENT_ROLE`, `STAFF_PASSWORD_CHANGE_REQUIRED`.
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
   - Strict DB dedupe: simulated `P2002`/`1062` on `abuse_reports_open_auto_uq` (persistent open state) and `abuse_reports_dedupe_key_uq` return `{ created: false }` with zero outbox event; unrelated `P2002`/DB errors propagate.
   - Admin list filters (`status`, `source`, `kind`, `tenantId`, `hasTenant=true|false`), newest-first order, composite cursor pagination, malformed cursor `422`, tenant/staff hydration (`hasTenant: false`, `tenant: null`).
   - `dismiss` (tenant-linked & `tenantId = null`), `act(block)` (tenant-linked succeeds; `tenantId = null` → `409 ABUSE_REPORT_NO_TENANT`), non-open refusal (`409 ABUSE_REPORT_ALREADY_HANDLED`), exact atomic `audit_log` payloads (including `handledAt`, prior `note`, `tenantId: null` for `fraud_signup`, and zero `SENSITIVE_KEYS` redaction collisions), and simultaneous `dismiss` vs `act` concurrency race test.
2. **`src/modules/platform/abuse/abuse.routes.test.ts`:**
   - `401` unauthenticated, `403` customer token (tenant isolation), `403` for `finance` & `sales` on all routes, `403` for `support` on `/dismiss` & `/act` vs `200`/`201` on `GET` & `POST /abuse-reports`, `200`/`201` for `super_admin` & `deliverability` on all routes (`OQ-6B`), `.strict()` `422` checks (including conflicting `tenantId` + `hasTenant=false`).
3. **`src/modules/mail/messages/message.report.test.ts` & `message.service.test.ts`:**
   - Authenticated recipient reports received Mail Real message with trusted `senderProvenance: { authenticatedMailReal: true, senderTenantId }` as `spam` or `phishing` → `202 { accepted: true }` + `recordAbuseReport` called with `senderTenantId` and deterministic `dedupeKey`.
   - **Strict provenance tests (§2.1.1):** missing `senderProvenance`, `authenticatedMailReal: false`, `authenticatedMailReal: true` WITH missing/null/malformed `senderTenantId` (even when `message.from` matches a Mail Real mailbox!), or non-existent `senderTenantId` → ALL return generic `202 { accepted: true }` with **zero** `recordAbuseReport` call (proving zero `message.from` fallback).
   - Unsupported kind (`fraud_signup`, `payment_abuse`) or unknown body fields (`tenantId`, `senderEmail`) → `422 VALIDATION_FAILED`.
   - Foreign/nonexistent message → `404 MESSAGE_NOT_FOUND`; own `sent`/`drafts` message → `422`.
   - Same-tenant (`senderTenantId === actor.tenantId`) and repeated reports of the same message → uniform `202 { accepted: true }` with zero leakage and zero duplicate reports.
   - **Rate-limit quota tests (§2.1.2):** unauthenticated (`401`) and `blocked` (`403`) do NOT consume quota; valid `202`, deduped `202`, ignored `202`, `422` invalid body, and `404` unknown message DO consume quota; 11th attempt within 15 min returns `429 RATE_LIMIT_EXCEEDED`.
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
   - `src/apps/wire-retention-deps.final-purge.test.ts`: verifies `purgeTenantPlatformRowsForFinalPurgeInTx` deletes tenant-associated `abuse_reports` before `DELETE FROM tenants` (leaving tenant-less rows untouched).
   - `src/modules/platform/platform.jobs.test.ts`: verifies `runTenantlessFraudSignupAbuseRetention` (`OQ-9`): deletes `open`, `actioned`, and `dismissed` tenant-less `fraud_signup` rows with `created_at <= cutoff` (90 days), preserves rows newer than 90 days, never deletes tenant-associated `abuse_reports`, never touches `audit_log` (preserving 24-month retention), honors `withPlatformSystemLock` single-runner exclusion, handles multi-batch deletion cleanly, and is idempotent on rerun.
   - `setting.schemas.test.ts`, `permissions.test.ts`, and `fake.mail-server.*.test.ts` regression run.

### 12.2 Stage 2 Permitted Checks vs. Pre-PR Verification Gate
- **Executed in Stage 2 (expected 100% green thanks to `Prisma.sql` + standalone union types):**
  - `npx prisma validate`, `npm run check:circular` (`0` cycles), `npm run typecheck`, `npm run build`, `npm run lint`, and all targeted Jest suites.
- **Deferred to Separately Approved Pre-PR Verification Gate:**
  - `prisma migrate deploy` (including 3-step `payments.created_at` backfill), `prisma generate`, `npm run db:seed`, and real MySQL/Redis integration tests verifying MySQL CHECK constraints, `VIRTUAL` generated column `open_auto_key` concurrent `1062` collision, `RESTRICT` FKs + 5-year final purge, and live InnoDB `FOR UPDATE` locks.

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

0. **Pre-Stage-2 Readiness Gates:** (a) `OQ-7b` (**FINAL ARCHITECTURAL APPROVAL**) and `OQ-9` (**FINAL POLICY DECISION**) are **CONFIRMED BY USER** — zero unresolved policy or schema decisions remain; (b) confirm `feat/mail-webmail-messages` is merged into `origin/main` (`OQ-2c`); (c) receive explicit Stage 1 approval and exact Stage 2 branch name. *(Note: `[REAL-MS]` real MTA provenance remains an external production release blocker, not a Stage 2 blocker.)*
1. **Branch creation:** `git fetch origin main` → `git checkout -b <exact-branch-name> origin/main` (preserving unrelated work/stashes).
2. **Database & Seed preparation:** Update `prisma/schema/{platform,identity,billing}.prisma`, create migration SQL (exact §7.1 `abuse_reports` + §7.2 3-step `payments.created_at` backfill), update `prisma/README.md`, `prisma/seed/platform.seed.ts`, and `setting.schemas.ts`.
3. **Core contracts:** Update `src/core/events/events.ts`, `src/core/auth/permissions.ts`, and `src/core/errors/{error-codes,messages.ar,messages.en}.ts`.
4. **Platform abuse module, 90-day retention cleanup & final purge:** Implement `src/modules/platform/abuse/*` (using parameterized `Prisma.sql` + standalone union types), add `runTenantlessFraudSignupAbuseRetention` in `src/modules/platform/platform.jobs.ts` (`OQ-9`), update `src/modules/platform/final-purge.repository.ts`, and export intake/count/hash primitives and retention runner from `src/modules/platform/index.ts`.
5. **Identity & Personal event handlers:** Implement `identity` `platform.abuse_report_actioned` listener + `findStaffSummariesByIds`, and `personal` `platform.abuse_report_created` / `platform.abuse_report_dismissed` listeners + `isPersonalSpamSuspended`.
6. **Mail integration & Recipient endpoint (`OQ-5B` + `OQ-2B`):** Extend `MailMessage` (`senderProvenance`), `SendWebmailMessageInput` (`senderTenantId`), & `MailServer` (`getAccountState?`) + `FakeMailServer`; implement composed `resolveEffectiveMailAccountState`, coalesced `enqueueApplyAccountStateJob`, `personal.spam_suspension_changed` critical listener, hourly drift reconciler, webmail pre-send guard (`403 PERSONAL_SPAM_SUSPENDED`), and `POST /api/v1/mail/messages/:id/report` (with deterministic middleware order and strict trusted-MTA provenance).
7. **Intakes (`OQ-1A`, `OQ-3B`/`3b`, `OQ-4A`):** Wire `fbl_complaint` in `send/events/event.service.ts`, centralized `fraud_signup` across `PrismaSignupGuardRepository` + `PrismaAuthRepository`, and `payment_abuse` in `billing/kashier-webhooks`.
8. **Composition roots:** Wire `src/apps/api.ts`, `src/apps/wire-personal-deps.ts`, and `src/apps/worker.ts`.
9. **Tests & Verification:** Add/run all Jest suites + permitted Stage 2 checks (`prisma validate`, `check:circular`, `typecheck`, `build`, `lint`).
10. **Documentation & Postman:** Complete all Stage 2 docs + Postman JSON validation, update `HANDOFF.md`, and stop before any DB command, `prisma generate`, commit, or push.

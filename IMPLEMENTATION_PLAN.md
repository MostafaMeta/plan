# Implementation Plan — Platform Abuse & Fraud Queue (`abuse_reports`)

**Feature Folder:** `AGENT/features/platform-abuse-reports/`  
**Plan Revision:** v3 (Stage 1 Plan-Only — incorporates user-confirmed `Q1`–`Q6` and `OQ-1`–`OQ-12`, plus full architectural & security validation)  
**Status:** Stage 1 — Plan Revision v3 Complete; **Awaiting Explicit User Review of Remaining Questions (`RQ-1`–`RQ-12`) & Explicit Stage 2 Approval**  
**Approved Target Branch (for Stage 2 only — NOT yet created):** `feat/platform-abuse-fraud-queue` (from fetched `origin/main`, isolated Git worktree preferred)  
**Target Modules:** `src/modules/platform/` (`abuse/`, `notifications/`, `settings/`), `src/modules/identity/` (event handler, `signup_attempts` fraud detector, public read helpers), `src/modules/personal/` (event handlers, `spam_suspended_at` ops), `src/modules/mail/` (safe composable `mail.apply-account-state` + coalesced enqueue), `src/integrations/mail-server/` (`verifyReceivedMessage` contract + `FakeMailServer`), `src/modules/billing/` (`payments.created_at`, Kashier failed-payment detector), `src/modules/send/` (`fbl_complaint` intake in `DeliveryResultService.applyInTransaction`), `src/apps/` (composition-root DI & worker wiring)

---

## 1. Scope, Requirements, and Acceptance Criteria

### 1.1 Business Goal
Centralize abuse and fraud signals — Send FBL complaints, MailServer-verified recipient spam/phishing reports, automated detection of repeated blocked sign-ups and repeated declined payments, and staff-filed reports — into one `/admin/v1` moderation queue (BRD §16, Desktop Screen `11.11`). Staff review open reports and dismiss, acknowledge (IP-only), or act (`block`) on them. Blocking a tenant transitions `tenants.status = 'blocked'` asynchronously via the transactional outbox and tracks explicit enforcement status (`queued` → `applied` | `failed`) so the admin UI never misrepresents failed enforcement. Personal accounts reaching `3` distinct eligible spam reporters automatically set `personal_accounts.spam_suspended_at`, safely pause outbound `MailServer` sending (preserving base incoming mail, dashboard, and meetings; never clobbering independent restrictions), and send bilingual (`ar`/`en`) owner notifications (`FR-PER-20`).

### 1.2 Confirmed Requirements Summary
1. **Shared `abuse_reports` table & downward platform intake (`Q1=A`, `Q2=B`, `OQ-2=A`, `OQ-10=A`, `OQ-12=B`):**
   - Prepare `abuse_reports` with nullable `tenant_id`, `subject_ip_hash`, `handled_at`, non-PII `details`, `reporter_user_id`, `source_ref`, `enforcement_status`, `enforcement_error`, `VIRTUAL` `open_auto_dedupe_key` (`UNIQUE`), and `UNIQUE (reporter_user_id, source_ref)` (details in §7).
   - Single downward intake API exported through `src/modules/platform/index.ts`.
   - Send FBL complaint intake wired atomically into `DeliveryResultService.applyInTransaction` (`source: "fbl_complaint"`, `kind: "spam"`), creating 1 report per distinct `send_events` complaint row (`OQ-1=A`), replay-safe via `UNIQUE(message_id, dedupe_key)`.
2. **All Five Intake Paths (`Q1`–`Q3`, `Q5`, `OQ-1`, `OQ-4`, `OQ-5`, `OQ-7`, `OQ-9`, `OQ-10`):**
   - `fbl_complaint` (`kind = spam`) — atomic inside Send complaint transaction; 1 report per distinct recipient complaint event (`OQ-1=A`).
   - `recipient_report` (`kind = spam | phishing`) — `POST /api/v1/abuse-reports` using `MailServer.verifyReceivedMessage` contract (`OQ-5=C`; never trusts client `tenantId` or `senderEmail`), setting `tenant_id = reported sender's tenant`, `reporter_user_id = caller userId`, `source_ref = trusted canonical messageId`, deduplicated per `(reporter_user_id, source_ref)`, uniform anti-enumeration `202`.
   - `auto_detection` (`kind = fraud_signup`) — `5` qualifying blocked attempts (`blocked_ip_limit`, `blocked_captcha`, `blocked_duplicate`; excluding `created`, `blocked_cap`, `failed_otp`, `OQ-4=A`) in full rolling `60` minutes (`OQ-9=B`), stored with `tenant_id = NULL`, keyed HMAC-SHA256 `subject_ip_hash`, and non-PII `details` (counts, window, breakdown, `/24` or `/48` masked subnet hint — never raw IP, `Q2=B`, `OQ-2=A`).
   - `auto_detection` (`kind = payment_abuse`) — `5` distinct newly failed Kashier payment records in full rolling `30` minutes (`OQ-9=B`) queried via non-null `payments.created_at` (`Q5=B`, `OQ-7=B`).
   - `staff` (`kind = spam | phishing | fraud_signup | payment_abuse`) — staff-filed report (`super_admin`, `deliverability`, `support`; `OQ-6=A`, permission name confirmed via `RQ-2`); any optional note stored in `audit_log.after` (`OQ-2=A`, zero silently discarded fields).
3. **Personal Account Automatic Spam Suspension & Safe MailServer Pause/Resume (`FR-PER-20`, `Q6(2)=B`, `OQ-8=A`, `OQ-10=A`, `OQ-11=B`):**
   - Threshold: `3` distinct eligible reporters (`abuse.personal_spam_report_threshold = 3`; multi-source counting rules confirmed via `RQ-1` & `RQ-10`).
   - Sets `personal_accounts.spam_suspended_at` (only if `NULL`), pauses outgoing `MailServer` sending via composable `mail.apply-account-state` (`sending: "off"`, preserving `incoming: base.incoming`, keeping dashboard & meetings accessible, `OQ-8=A`), and queues bilingual (`ar`/`en`) owner email + in-app notification (`OQ-11=B`).
   - On dismissal of a Personal `spam` report, clears `spam_suspended_at = NULL` only when 0 open spam reports remain (or below threshold? — note Requirement 6 explicitly states *"when no other open spam report exists for that tenant"*), then triggers `mail.apply-account-state` which recomputes effective state from live `tenants.status` + `spam_suspended_at` (never blindly resuming an independently `restricted`/`suspended`/`blocked`/`cancelled`/`deleted` account).
4. **Admin Queue & Moderation Decisions (`Q4=A`, `OQ-2=A`, `OQ-3=A`, `OQ-12=B+A`):**
   - RBAC: `abuse.read` (`super_admin`, `deliverability`, `support`), staff creation (`super_admin`, `deliverability`, `support` — `RQ-2`), `abuse.manage` (`super_admin`, `deliverability` — dismiss, block, acknowledge); `finance`/`sales` denied all.
   - Only `open` reports can be handled (`SELECT ... FOR UPDATE`; non-open → `409 ABUSE_REPORT_ALREADY_HANDLED`).
   - Tenant-attributed reports (`tenant_id IS NOT NULL`): `dismiss` (`enforcement_status = 'not_applicable'`) or `action: "block"` (`status = 'actioned'`, `enforcement_status = 'queued'`, API responds with `enforcement: { action: "block", status: "queued" }`, `identity` worker transitions `enforcement_status` to `'applied'` or `'failed'` with bounded `enforcement_error`).
   - IP-only reports (`tenant_id IS NULL`): `block` rejected with `422 ABUSE_REPORT_NO_TENANT_TO_BLOCK`; `dismiss` and `acknowledge` allowed (`OQ-3=A`; no tenant-block event emitted; terminality confirmed via `RQ-7`).
   - Moderation reasons/notes persisted in `audit_log.after` (`OQ-2=A`); distinct moderation audit row + separate `identity.tenant_status_changed` audit row on block (`Q6(1)=A`).
5. **Team Alert (`FR-ADM-04`, `Q6(1)=A`):**
   - Reuses existing `identity.tenant_status_changed` (`to === "blocked"`) → `TeamAlertCause = "account_blocked"` (`super_admin` + `support` + external messaging app).
6. **Preserved Unchanged Behavior (`Req 7`, `BR-18`, `FR-DLV-02`):**
   - Send `suppressions` (`BR-18`) and Send health auto-pause (`FR-DLV-02`) remain untouched.

### 1.3 Acceptance Criteria
1. Send complaint (`fbl_complaint/spam`, 1 per distinct recipient complaint event), MailServer-verified recipient report (`recipient_report/spam|phishing`), 5 qualifying blocked signups in 60m (`auto_detection/fraud_signup`, IP-level `tenant_id = NULL`), and 5 distinct failed payments in 30m (`auto_detection/payment_abuse`, via `payments.created_at`) each appear in the admin queue with exact `source`, `kind`, and subject attribution.
2. A Personal tenant reaching 3 distinct eligible spam reporters gets `spam_suspended_at` set once, outgoing `MailServer` sending paused (base incoming, dashboard, and meetings unaffected), and bilingual owner notification queued; dismissing all open spam reports clears `spam_suspended_at` and recomputes `MailServer` state safely (never resuming an independently restricted/suspended/blocked account).
3. Acting with `block` on a tenant-attributed report returns `enforcement.status = "queued"`, transitions `tenants.status` to `blocked` asynchronously in `identity` via `changeStatus`, updates `enforcement_status` to `"applied"` (or `"failed"` + bounded `enforcement_error` + operational alert on permanent refusal), causes the tenant's next request/login to return `403 ACCOUNT_BLOCKED` ("contact support"), and triggers the existing `account_blocked` team alert.
4. Every dismiss, acknowledge, and block writes a moderation `audit_log` row with `actorStaffId`, `before`, and `after` (including `reason`), and tenant blocking additionally writes its distinct `identity.tenant_status_changed` audit row.

---

## 2. Review Findings & Verification Against Actual Source Code

### 2.1 Verified Technical Foundations
1. **Multi-recipient Send complaint identity (`src/modules/send/events/dedupe-key.ts:63–78`):**
   - Confirmed `buildResultEventKey` computes `sha256(JSON.stringify(["v1", type, messageId.toLowerCase(), normalizeEmailAddress(recipient), resultId]))` (byte-exact `resultId`).
   - Two different recipients complaining on one Send message have distinct `(message_id, dedupe_key)` rows → creates 2 independent `fbl_complaint` reports (`OQ-1=A`). A webhook/MTA replay of the same recipient complaint hits `UNIQUE (message_id, dedupe_key)` → aborts with `DuplicateResultSignal` before `createAbuseReportInTx` runs → zero duplicate reports.
2. **Encryption & HMAC Key Conventions (`src/core/security/encryption.ts`, `src/config/send-tracking-keys.ts`):**
   - `encryption.ts` uses `env.ENCRYPTION_KEY` (64 hex chars / 32 bytes) directly for AES-256-GCM without a key ring.
   - `send-tracking-keys.ts` uses a dedicated key ring (`SEND_TRACKING_KEYS="<kid>:<64 hex>,..."` + `SEND_TRACKING_ACTIVE_KID`) and explicitly **forbids** reusing raw `ENCRYPTION_KEY` (`key === encryptionKeyHex`).
   - **Recommended HMAC design for `subject_ip_hash` (`OQ-2=A`):**
     - Normalize IP first (`net.isIP` canonical form; strip IPv4-mapped IPv6 prefix `::ffff:` to canonical IPv4 so `::ffff:197.1.2.3` and `197.1.2.3` hash identically).
     - Derive a domain-separated 32-byte HMAC key via `crypto.hkdfSync("sha256", masterKey, Buffer.alloc(0), Buffer.from("mailreal/abuse-ip-hash/v1"), 32)`.
     - Support an optional dedicated `ABUSE_IP_HASH_KEY` (or key ring `ABUSE_IP_HASH_KEYS` for zero-downtime rotation, falling back to HKDF from `ENCRYPTION_KEY` in dev/test only or if no separate env var is wanted — see `RQ-8`). Note that rotating an HMAC key without a ring breaks correlation against pre-rotation `subject_ip_hash` values; storing `v1:<64-hex>` or rotating with a dual-key lookup window (`current` + `previous`) keeps active 60-minute detection windows and admin searches intact across key rotation.
3. **All `signup_attempts` Write Paths & `blocked_duplicate` Audit (`OQ-4=A`):**
   - Inspected every write path in `src/modules/identity/`:
     - `signup-guard.service.ts`: `blocked_captcha` (:118), `blocked_ip_limit` (:141), `blocked_cap` (:162 — global Personal Free cap, excluded).
     - `auth.service.ts` (Workspace): `blocked_duplicate` on `TENANT_NAME_TAKEN` (:960), phone `TRIAL_ALREADY_USED` (:978), company `TRIAL_ALREADY_USED` (:997). **Note:** calls `this.repository.recordSignupAttempt(...)` directly, bypassing `signupGuard`!
     - `viewer-auth.service.ts` (Viewer): `blocked_duplicate` on `EMAIL_TAKEN` (:396), `failed_otp` on 5th wrong OTP (:221 — excluded).
     - `personal.repository.ts`: `failed_otp` on 5th wrong OTP (:481 — excluded).
     - **NEW DISCOVERY (`personal.service.ts:367–380` -> `RQ-12`):** Personal signup checks `TRIAL_ALREADY_USED` (`personal_free_phone` fingerprint) and `PHONE_TAKEN`, but currently **does NOT record a `blocked_duplicate` row** in `signup_attempts`! All qualifying detection hooks must funnel through a single shared post-insert hook in `signup-guard.repository.ts` / `auth.repository.ts` so every qualifying attempt is counted exactly once.
4. **Payment–Invoice Relationship & Backfill Verification (`OQ-7=B`):**
   - Verified in `prisma/migrations/20261021160000_billing_init/migration.sql:160–208` and `20261112130000_invoices_created_at/migration.sql:10–11`:
     1. `payments.invoice_id` is `CHAR(36) NOT NULL` with `FOREIGN KEY (invoice_id) REFERENCES invoices(id) ON DELETE RESTRICT ON UPDATE RESTRICT` (`payments_invoice_id_fkey`). **Every single payment row maps to exactly one existing invoice row** (0 orphans possible).
     2. `invoices.created_at` is `DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)` on every invoice row.
     3. Because `payments.invoice_id` is a single scalar FK column (1:N `invoices -> payments`), `INNER JOIN invoices i ON i.id = p.invoice_id` can **never** select an unrelated invoice even when a tenant has multiple invoices or multiple payment attempts on one invoice.
     4. For `succeeded` rows, `payments.paid_at` is an even closer exact payment timestamp than `invoices.created_at`, whereas for `failed`/`pending` rows `paid_at` is `NULL` so `invoices.created_at` is used (`COALESCE(p.paid_at, i.created_at)` vs pure `i.created_at` — surfaced cleanly in `RQ-9`!).
     5. **3-step migration prevents deploy-time stamping:**
        - Step 1: `ALTER TABLE payments ADD COLUMN created_at DATETIME(3) NULL;` (no `DEFAULT` yet, so MySQL does NOT fill existing rows with deploy time).
        - Step 2: `UPDATE payments p INNER JOIN invoices i ON i.id = p.invoice_id SET p.created_at = COALESCE(p.paid_at, i.created_at);` *(or `SET p.created_at = i.created_at` per `RQ-9`)*.
        - Step 3: `ALTER TABLE payments MODIFY COLUMN created_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3);`
        - Step 4: `CREATE INDEX payments_tenant_status_created_idx ON payments (tenant_id, status, created_at);`
     6. **Verification of Kashier idempotency & `dunning_events`:**
        - `payments.kashier_transaction_id` is `UNIQUE`. Refactoring `upsertPayment` (`kashier-webhook.jobs.ts:174–213`) to return `{ payment, newlyFailed }` ensures only newly inserted failed payments (or `pending -> failed`) trigger the detector; webhook retries see `newlyFailed = false`.
        - `dunning.service.ts#attemptSavedCardCharge` (lines 760–803) writes ONLY `dunning_events(step='attempt', result='failed')`, NOT `payments` rows. Surfaced in `RQ-3` to confirm intentional exclusion.
5. **MailServer Real Adapter Missing (`src/integrations/mail-server/index.ts:13–21`, `OQ-5=C`):**
   - Confirmed `MAIL_SERVER_PROVIDER='real'` throws `"MAIL_SERVER_PROVIDER='real' is not implemented yet because no mail server software has been selected (Architecture §14, §20)"`.
   - Therefore, in Stage 2 the Backend can define the normative `MailServer.verifyReceivedMessage` TypeScript interface contract, implement it in `FakeMailServer` for full Jest coverage, and wire `POST /api/v1/abuse-reports` against `mailServer.verifyReceivedMessage(...)` — **however, production support for `POST /api/v1/abuse-reports` on Personal/Workspace mail depends on the future real MailServer adapter implementing this contract** (documented explicitly in §6.2 & `RQ-4`).
6. **Platform Notification Retry & Deduplication Semantics (`notification.service.ts:66–83`, `notification.jobs.ts:40–130`, `OQ-11=B`):**
   - Confirmed `notify()` hashes `${channel}:${dedupeKey}` into `notifications.dedupe_key CHAR(64) UNIQUE` (separate per channel `email` vs `in_app`), persists a `queued` row, and enqueues onto `QUEUE_NAMES.NOTIFICATIONS` (5 BullMQ attempts with exponential backoff; `notifications-sending-sweep` cron recovers stale `sending` rows).
   - **Delivery guarantee:** At-least-once delivery with best-effort per-episode deduplication (cannot claim strict mathematical exactly-once because a crash after SMTP provider acceptance and before DB `status = 'sent'` commit could re-send on sweep/retry).
7. **Outbox Relay Platform-Level Head-of-Line Blocking (`src/core/events/outbox-relay.ts:29–89`, `OQ-12`):**
   - Confirmed `outbox_events` has only `(id, type, payload, created_at, published_at)` — zero `attempts`, `next_retry_at`, `failed_at`, or `last_error` columns.
   - `claimAndDispatchOne()` selects the single oldest `published_at IS NULL` row and on error stops `processOutboxBatch()`, retrying that exact same row every 2s forever. A single permanently throwing critical handler blocks **all** subsequent outbox events across all 10 modules!
   - Full platform-level remediation design is documented independently in §11.3 and `RQ-5`.

---

## 3. Confirmed Decisions vs. Remaining Open Questions

### 3.1 User-Confirmed Decisions (Locked — Do Not Re-Ask)

| ID | Confirmed Choice | Summary of Approved Design |
|---|---|---|
| **Q1** | Option A | Atomic `fbl_complaint/spam` intake inside `DeliveryResultService.applyInTransaction` via `platform/index.ts`. |
| **Q2** | Option B | Nullable `abuse_reports.tenant_id`; never attribute IP-only `fraud_signup` to latest created tenant; privacy-preserving IP representation. |
| **Q3** | Option A (Secure) | Customer `POST /api/v1/abuse-reports` (`spam` \| `phishing`); `tenant_id = reported sender's tenant`; no `senderEmail` shortcut; uniform anti-enumeration response. |
| **Q4** | Option A | `abuse.read`: `super_admin`, `deliverability`, `support`. `abuse.manage`: `super_admin`, `deliverability`. Support cannot dismiss/block; Finance/Sales denied all. |
| **Q5** | Thresholds + Option B | Personal spam = `3` open (distinct eligible reporters); Blocked signups = `5` / `60m`; Failed payments = `5` / `30m` via `payments.created_at` (no Redis authoritative history). |
| **Q6(1)** | Option A | Reuse existing `account_blocked` team alert via `identity.tenant_status_changed`; keep moderation audit distinct from status-change audit. |
| **Q6(2)** | Option B | Personal spam suspension sets `personal_accounts.spam_suspended_at` AND safely pauses/resumes `MailServer` via composable `mail.apply-account-state` (never blindly resuming independent restrictions). |
| **OQ-1** | Option A | 1 `fbl_complaint` report per distinct `send_events` complaint row; replays blocked by `send_events` `UNIQUE(message_id, dedupe_key)`. |
| **OQ-2** | Option A | Add `subject_ip_hash`, `handled_at`, non-PII `details` (counts, windows, masked subnet hint — no raw IP); store moderation reasons/notes in `audit_log.after` (no `abuse_reports.note` column; no silently discarded API fields). |
| **OQ-3** | Option A | On `tenant_id IS NULL`: reject `block` (`422`), allow `dismiss` and `acknowledge` (distinct action & audit record; zero tenant-block events). |
| **OQ-4** | Option A | Qualifying signup results = `blocked_ip_limit`, `blocked_captcha`, `blocked_duplicate` (exclude `created`, `blocked_cap`, `failed_otp`). |
| **OQ-5** | Option C | Use `MailServer.verifyReceivedMessage` contract (with `FakeMailServer` implementation in backend + documented `[REAL-MS]` external dependency). |
| **OQ-6** | Option A | `super_admin`, `deliverability`, and `support` may create staff reports; `support` remains denied dismiss/block. *(Granular permission name `abuse.create` vs `abuse.read` confirmed via `RQ-2`.)* |
| **OQ-7** | Option B | `payments.created_at` `NOT NULL`, safely backfilled via `payments.invoice_id -> invoices` in a 3-step migration (no deploy-time stamping), `DEFAULT CURRENT_TIMESTAMP(3)` for new rows. |
| **OQ-8** | Option A | Personal spam suspension disables outgoing sending only (`sending: "off"`), preserves base incoming mail, keeps dashboard and meetings accessible; effective MailServer state always recomputed from all active causes. |
| **OQ-9** | Option B | Keep full rolling window `[now - window, now]` after dismissal (no reset to `latestHandledAt`); preserve open-report deduplication; new post-dismissal report is a distinct record leaving old audit intact. |
| **OQ-10** | Option A | Add `reporter_user_id` and `source_ref` with race-safe uniqueness on `(reporter_user_id, source_ref)`; count distinct eligible reporters for Personal spam threshold; protect reporter identity from reported sender and staff views. |
| **OQ-11** | Option B | Bilingual (`ar`/`en`) owner email + in-app notifications when Personal automatic spam suspension is applied (no reporter identity, raw IP, or detector internals; explains review/support path without claiming permanent block). |
| **OQ-12** | Option B + A API | Persist `enforcement_status` (`queued` \| `applied` \| `failed` \| `not_applicable`) and bounded `enforcement_error` on `abuse_reports`, while API returns `enforcement: { action, status: "queued" }` honestly; `identity` updates to `applied`/`failed` + operational alerting; platform-level Outbox Relay isolation/DLQ documented separately. |

---

### 3.2 Remaining Open Questions (`RQ-1`–`RQ-12` — **OPEN, Require User Confirmation**)

#### `RQ-1` — Which Report Sources Count Toward the Personal 3-Reporter Spam Threshold? *(Blocks Stage 2: **Yes**)*
- **Exact question:** Under `OQ-10=A`, the Personal `FR-PER-20` threshold (`3`) counts distinct eligible reporters. Should that count include **only `recipient_report` rows** (which have `reporter_user_id`), OR also `fbl_complaint` and/or `staff` `kind = 'spam'` reports (where `reporter_user_id` is `NULL`)?
- **Why it matters:** Directly governs the SQL query in `countEligibleOpenSpamReportersInTx`. If `staff` reports are excluded, a staff member filing 3 spam reports won't auto-suspend; if `fbl_complaint` is excluded, external ISP FBL complaints against a Personal account won't trigger `FR-PER-20`.
- **Options:**
  - **A (Recommended):** Count `COUNT(DISTINCT reporter_user_id)` across open `recipient_report` (`kind = 'spam'`) PLUS each distinct open `fbl_complaint` (`kind = 'spam'`, distinguished by `source_ref` / `id` — see `RQ-10`) PLUS each distinct `staff` spam report (1 per unique `created_by`/report, or 1 total). *(Wait: if a Personal account gets 2 distinct Mail Real recipient reports + 1 external FBL complaint = 3 independent reporters → triggers `FR-PER-20`!)*
  - **B:** Count **only** `COUNT(DISTINCT reporter_user_id)` across open `recipient_report` (`kind = 'spam'`, `reporter_user_id IS NOT NULL`) — `fbl_complaint` and `staff` reports do not count toward the automatic Personal threshold (staff can directly block instead).
  - **C:** Count `recipient_report` (distinct `reporter_user_id`) + `fbl_complaint` (distinct external complaint), excluding `staff` reports (since staff already reviews manually).
- **Consequences:** A/C protect Personal reputation against external ISP complaints as well as internal users; B is simplest and strictly requires authenticated Mail Real reporters.

#### `RQ-2` — Granular Permission Name for Creating Staff Reports: `abuse.create` vs `abuse.read` *(Blocks Stage 2: **Yes**)*
- **Exact question:** Confirmed `OQ-6=A` allows `super_admin`, `deliverability`, and `support` to create staff reports (`POST /admin/v1/abuse-reports`). Should we add a dedicated granular permission **`abuse.create`** (`super_admin`, `deliverability`, `support`) alongside `abuse.read` and `abuse.manage`, or reuse `abuse.read` on `POST /admin/v1/abuse-reports`?
- **Why it matters:** Inspecting `src/core/auth/permissions.ts` shows Mail Real consistently separates read vs. mutating permissions (`infrastructure.read` vs `infrastructure.queues.retry`, `kpis.read` vs `kpis.recompute`, `ip_pools.manage` vs `ip_pools.transfer_dedicated`). Putting a `POST` mutation behind `*.read` violates least-privilege naming conventions.
- **Options:**
  - **A (Recommended):** Add dedicated **`abuse.create`** granted to `super_admin`, `deliverability`, `support` (so the 3 permissions are `abuse.read`, `abuse.create`, `abuse.manage`).
  - **B:** Reuse `abuse.read` on `POST /admin/v1/abuse-reports` (keeps only 2 permissions: `abuse.read` and `abuse.manage`).
- **Consequences:** Option A is cleaner, self-documenting, and allows revoking Support's report-filing right independently in the future without touching read access.

#### `RQ-3` — Exclusion of Saved-Card Renewal `dunning_events` Failures from `payment_abuse` *(Blocks Stage 2: **No** — confirm scope boundary)*
- **Exact question:** In `src/modules/billing/dunning/dunning.service.ts`, scheduled saved-card renewal failures write `dunning_events(step='attempt', result='failed')` rather than `payments` rows. Confirm that `dunning_events` failures are intentionally **excluded** from `payment_abuse` detection (which monitors Kashier `payments(status='failed')` in the 30-minute window).
- **Why it matters:** Scheduled renewal dunning runs at most once per invoice on days 0, 1, 3, and 5 (never 5 times in 30 minutes) and represents normal insufficient-funds renewals rather than card-testing fraud.
- **Options:**
  - **A (Recommended):** Exclude `dunning_events`; detect `payment_abuse` solely from `payments(status='failed')` recorded via Kashier webhooks within 30 minutes.
  - **B:** Also include `dunning_events(result='failed')` in the 30-minute count.
- **Consequences:** A avoids coupling dunning with fraud detection and avoids false alerts on multi-subscription renewal sweeps; B would require querying a second table with different semantics.

#### `RQ-4` — `MailServer.verifyReceivedMessage` Ownership, Auth, Send Routing & Unavailability Semantics (`OQ-5=C`) *(Blocks Stage 2: **Yes**)*
- **Exact question:** Confirm three contract details for `POST /api/v1/abuse-reports` using `MailServer.verifyReceivedMessage`:
  1. **Send API messages vs. unified MailServer path:** Should `POST /api/v1/abuse-reports` route **all** messages (Personal, Workspace, AND Send received by a Mail Real user) through `MailServer.verifyReceivedMessage` (unified contract), OR check `send_messages` first when `messageId` is a UUID and fall back to `MailServer.verifyReceivedMessage`?
  2. **MailServer unavailability / timeout behavior:** If `MailServer.verifyReceivedMessage` times out (proposed `3s` `AbortSignal`) or returns `5xx`/network error, should `POST /api/v1/abuse-reports` return `503 SERVICE_UNAVAILABLE` (safe retry by client — no enumeration because it reflects infrastructure outage, not sender existence) OR `202`?
  3. **Production dependency acknowledgment:** Confirm that since `MAIL_SERVER_PROVIDER='real'` is not implemented yet in this repo (`src/integrations/mail-server/index.ts:14–18`), Stage 2 will implement the normative `MailServer.verifyReceivedMessage` contract + `FakeMailServer` implementation + full tests, and document the real MailServer adapter implementation (including Backend↔MailServer mTLS / bearer service-token auth) as a `[REAL-MS]` release prerequisite.
- **Why it matters:** Prevents silent failures when MailServer is unreachable, clarifies whether Send messages need dual paths, and avoids pretending production recipient reporting works before a real MailServer is selected.
- **Options:**
  - **A (Recommended):** (1) Unified `MailServer.verifyReceivedMessage` contract for all received messages in a Mail Real user's mailbox (the MailServer sees the delivered message headers including `X-MailReal-Tenant-Id` / authenticated envelope sender for Personal, Workspace, AND Send messages alike!), with optional `send_messages` secondary lookup only if `MailServer` returns a Send `messageId` without tenant metadata; (2) Return `503 SERVICE_UNAVAILABLE` on MailServer timeout/transport error, and uniform `202 { data: { accepted: true } }` on valid-transport `not_found` / `external_sender` / `self_report` (preserving anti-enumeration); (3) Document `[REAL-MS]` prerequisite clearly.
  - **B:** Check `send_messages` in DB first (for UUID `messageId`), then call `MailServer.verifyReceivedMessage` if not found in `send_messages`.
- **Consequences:** Option A keeps one clean, uniform trust boundary; Option B lets Send-originated messages be verified in DB even if the recipient's MailServer lacks the header, at the cost of maintaining two verification paths.

#### `RQ-5` — Enforcement Failure Recovery & Platform-Level Outbox Relay Hardening (`OQ-12`) *(Blocks Stage 2: **Yes** — scope decision)*
- **Exact question:** Two related operational decisions:
  1. **Outbox Relay hardening (`src/core/events/outbox-relay.ts`):** Today's outbox relay has no `attempts`, `next_retry_at`, or `failed_at`/DLQ columns and stops all later events when a critical handler throws. Should the platform-level outbox relay hardening (`outbox_events` columns + per-row exponential backoff + DLQ after N attempts + alert) be **(A)** implemented in a **separate dedicated platform task** (while our abuse listeners prevent relay wedging by never throwing on permanent refusals and updating `enforcement_status = 'failed'`), OR **(B)** bundled directly into this task's migration & Stage 2 scope?
  2. **Stuck `enforcement_status = 'queued'` reconciliation / retry:** If the worker is offline or `changeStatus` fails transiently for a long time, should we also expose a staff retry action (`POST /admin/v1/abuse-reports/:id/retry-enforcement` for `failed`/`queued` reports) or rely on automatic outbox retry + live `tenant.status` visibility?
- **Why it matters:** Bundling platform-wide `outbox_events` schema/relay changes expands blast radius to all 10 modules; scoping it cleanly avoids unapproved scope creep while keeping the abuse feature completely safe against relay stalls.
- **Options:**
  - **A (Recommended):** Keep platform-wide `outbox_events` DLQ/backoff redesign as a documented follow-up platform task (full architecture spec included in §11.3 of this plan), AND guarantee abuse listeners never wedge the relay (permanent refusals update `enforcement_status = 'failed'` + `enforcement_error` + `alertSink` and return cleanly; transient DB errors throw for normal outbox retry). Add a lightweight periodic check or `alertSink` alert if any report stays `enforcement_status = 'queued'` > 5 minutes.
  - **B:** Bundle `outbox_events` DLQ/backoff schema + relay refactor AND/OR `POST /admin/v1/abuse-reports/:id/retry-enforcement` into this Stage 2 task.
- **Consequences:** Option A keeps Stage 2 tightly scoped and zero-risk to other modules while fully meeting `OQ-12`; Option B fixes the global outbox relay immediately at the cost of a broader cross-module change and migration.

#### `RQ-6` — Notification Deduplication Key Scope & Failure Handling (`OQ-11=B`) *(Blocks Stage 2: **No** — confirm behavior)*
- **Exact question:** Confirm the notification deduplication and failure policy for `personal.spam_suspended` (email + in-app):
  - Dedupe key per episode: `personal-spam-suspended:<tenantId>:<spamSuspendedAtIso>` (automatically channel-prefixed by `normalizeNotificationDedupeKey` so `email` and `in_app` get distinct `notifications.dedupe_key` hashes).
  - Delivery semantics: at-least-once with best-effort per-episode deduplication (BullMQ 5 attempts + `notifications-sending-sweep`; never claims strict exactly-once).
  - Failure isolation: if `notify()` fails, log `logger.error` + `alertSink.sendAlert`, but do **NOT** roll back `personal_accounts.spam_suspended_at` or `MailServer` pause (security enforcement must never fail because an email notification couldn't queue!).
- **Options:**
  - **A (Recommended):** Episode-scoped dedupe key + isolated best-effort notification dispatch after `spam_suspended_at` and `MailServer` enqueue commit.
  - **B:** Throw on `notify()` failure inside the critical outbox listener so the outbox relay retries until the notification row is queued (safe because `spam_suspended_at` and `MailServer` sync are idempotent, though an extended notification DB outage would retry the outbox row).
- **Consequences:** Option A prioritizes enforcement reliability; Option B maximizes notification queueing guarantee via outbox retry.

#### `RQ-7` — Terminality of `acknowledge` on IP-Only Reports (`OQ-3=A`) *(Blocks Stage 2: **Yes**)*
- **Exact question:** When staff executes `action: "acknowledge"` on an IP-only report (`tenant_id IS NULL`), should `acknowledge` be **terminal** (`status = 'actioned'`, `handled_by = staffId`, `handled_at = now`, `enforcement_status = 'not_applicable'`, audit `staff.abuse_report_acknowledged` — no further moderation actions allowed), OR non-terminal (keeping `status = 'open'` so another staff member can still dismiss it later)?
- **Why it matters:** Requirement 6 states *"only an open report can be handled"*, and Schema Lessons only defines `status IN ('open', 'actioned', 'dismissed')`.
- **Options:**
  - **A (Recommended):** **Terminal** (`status = 'actioned'`, `enforcement_status = 'not_applicable'`, `handled_by` + `handled_at` set, audit `staff.abuse_report_acknowledged`). Cleanly clears the report from the `status=open` queue and fits the exact 3-state enum.
  - **B:** Non-terminal (requires adding an `acknowledged_at` column or a 4th `AbuseReportStatus` enum value `acknowledged`).
- **Consequences:** Option A requires zero new enum values and removes handled IP incidents from the active queue; Option B keeps acknowledged items open until dismissed.

#### `RQ-8` — Searching & Displaying Tenant-Less IP Reports Without Leaking Network PII (`OQ-2=A`) *(Blocks Stage 2: **Yes**)*
- **Exact question:** Two related admin-API & key-rotation choices for IP-only reports:
  1. **Search/filter parameter:** Should `GET /admin/v1/abuse-reports` support filtering by exact `subjectIpHash` (64-hex, copied from an existing report to correlate all incidents from the same IP without exposing the raw IP) ONLY, OR also accept a raw `ip` query param that the backend hashes in-memory (never logged!) to search by `subjectIpHash`?
  2. **HMAC key source:** Derive via `HKDF(ENCRYPTION_KEY, "mailreal/abuse-ip-hash/v1")` (zero new env vars) OR require a dedicated `ABUSE_IP_HASH_KEY` (separate from `ENCRYPTION_KEY` per `send-tracking-keys.ts` precedent, with optional comma-separated key ring for rotation)?
- **Why it matters:** Accepting raw `ip` in query strings risks leaking raw IPs in HTTP access logs / reverse proxy logs unless stripped; reusing `ENCRYPTION_KEY` ties IP-hash correlation to encryption-key rotation.
- **Options:**
  - **A (Recommended):** (1) Filter via `attribution=ip|tenant` and `subjectIpHash=<64-hex>` ONLY (no raw IP in URL query params, zero access-log leakage; DTO displays `subjectIpHash` + `details.maskedIp` `/24` or `/48` subnet hint); (2) Use dedicated optional `ABUSE_IP_HASH_KEY` (required in `production`, distinct from `ENCRYPTION_KEY`, dev/test fallback to HKDF from `ENCRYPTION_KEY`) so key rotation is independent of `ENCRYPTION_KEY`.
  - **B:** Also allow `ip` filter via `POST` search or query param (hashed server-side) and derive strictly from `HKDF(ENCRYPTION_KEY)` with no new env var.
- **Consequences:** Option A gives maximum privacy compliance (`BR-26`/Law 151/2020) and independent key hygiene; Option B avoids a new production env var.

#### `RQ-9` — `payments.created_at` Backfill Expression: `COALESCE(paid_at, invoices.created_at)` vs. Pure `invoices.created_at` (`OQ-7=B`) *(Blocks Stage 2: **No** — minor precision check)*
- **Exact question:** Verified that 100% of `payments` rows have a `NOT NULL` `RESTRICT` FK to `invoices(id)` and `invoices.created_at` is `NOT NULL` — zero orphan rows are possible. For the historical backfill step in the migration, should we set:
  - **A (Recommended):** `SET p.created_at = COALESCE(p.paid_at, i.created_at)` — uses the exact `paid_at` timestamp for historical `succeeded` payments, and `i.created_at` for historical `failed`/`pending` payments where `paid_at IS NULL`.
  - **B:** `SET p.created_at = i.created_at` for all existing rows regardless of `paid_at`.
- **Consequences:** Both cover 100% of rows with zero deploy-time stamping and identical behavior for `failed` payments (`paid_at IS NULL`); Option A preserves exact timing for succeeded payments too.

#### `RQ-10` — External ISP FBL Complaints Against Personal Accounts & the 3-Reporter Threshold (`OQ-10=A`) *(Blocks Stage 2: **Yes** — ties to `RQ-1`)*
- **Exact question:** Today, `fbl_complaint` only originates from Send API (`DeliveryResultService`, which serves business Send accounts). If a future MTA adapter also feeds external FBL complaints (e.g., 3 distinct Gmail/Yahoo recipients complaining about a Personal account, where `reporter_user_id` is `NULL`) through `platform/index.ts#createAbuseReport({ source: "fbl_complaint", kind: "spam", sourceRef })`, should each distinct `fbl_complaint` (distinct `source_ref` / row) count as 1 distinct reporter toward the Personal 3-reporter threshold?
- **Why it matters:** Without defining this, `COUNT(DISTINCT reporter_user_id)` in SQL ignores `NULL`s and would treat 100 external FBL complaints as `0` reporters!
- **Options:**
  - **A (Recommended):** Count `effective_reporter_key`: for `recipient_report`, use `u:<reporter_user_id>`; for `fbl_complaint`, use `fbl:<COALESCE(source_ref, id)>` (each distinct external complaint event counts as 1 reporter); for `staff`, see `RQ-1` (either count each staff report as `staff:<id>` or exclude from auto-threshold).
  - **B:** Ignore `fbl_complaint` in the Personal `FR-PER-20` counter (only authenticated Mail Real `recipient_report` counts).
- **Consequences:** Option A ensures external ISP spam complaints also trigger `FR-PER-20` cleanly without SQL `COUNT(DISTINCT NULL)` bugs.

#### `RQ-11` — Personal Spam Suspension Clearance Notification (`OQ-11=B`) *(Blocks Stage 2: **Yes**)*
- **Exact question:** When a Personal account's `spam_suspended_at` is cleared after dismissal of all open spam reports, should we send a bilingual (`ar`/`en`) owner notification (`personal.spam_unsuspended` — email + in-app) confirming outgoing mail has been restored — **strictly gated** on `tenants.status` NOT being `restricted | suspended | blocked | cancelled | deleted`?
- **Why it matters:** Notifying a user whose sending was restored closes the UX loop cleanly, whereas sending "sending restored" while the tenant is actually `blocked` or `suspended` for billing would contradict reality!
- **Options:**
  - **A (Recommended):** Yes — send bilingual `personal.spam_unsuspended` (email + in-app, dedupe key `personal-spam-restored:<tenantId>:<previousSpamSuspendedAtIso>`) ONLY when `spam_suspended_at` actually transitioned `NOT NULL -> NULL` AND the tenant's live status allows outgoing sending (`trial | active | past_due`).
  - **B:** Notify ONLY on suspension (`personal.spam_suspended`); do not send a restoration notification on clearance.
- **Consequences:** Option A provides clear, accurate customer communication with zero false-restoration notices; Option B adds 2 templates instead of 4.

#### `RQ-12` — Personal Signup `TRIAL_ALREADY_USED` / `PHONE_TAKEN` Recording in `signup_attempts` *(Blocks Stage 2: **No** — consistency check)*
- **Exact question:** Source inspection of `src/modules/identity/personal/personal.service.ts:367–380` revealed that unlike Workspace signup (`auth.service.ts:955–999`), Personal signup does **NOT** write a `blocked_duplicate` row to `signup_attempts` when rejecting `TRIAL_ALREADY_USED` (`personal_free_phone` fingerprint) or `PHONE_TAKEN`. Should Stage 2 also record `blocked_duplicate` for Personal `TRIAL_ALREADY_USED` (so repeated Personal free-phone trial abuse counts toward `fraud_signup`), or leave `personal.service.ts` untouched?
- **Why it matters:** Without recording it, an attacker repeatedly probing Personal free-phone trial limits from one IP won't accumulate `blocked_duplicate` rows in `signup_attempts`.
- **Options:**
  - **A (Recommended):** Record `result: "blocked_duplicate"` in `signup_attempts` on Personal `TRIAL_ALREADY_USED` (matching Workspace `TRIAL_ALREADY_USED` in `auth.service.ts:978`, best-effort).
  - **B:** Leave `personal.service.ts` untouched (only existing `blocked_duplicate` write sites feed `fraud_signup`).
- **Consequences:** Option A closes a Personal-vs-Workspace telemetry inconsistency with minimal code; Option B keeps `personal.service.ts` completely untouched.

---

## 4. Existing Functionality and Components to Reuse

- **`src/modules/identity/tenants/tenant-status.service.ts#changeStatus`:** Reused by `identity` worker listener on `platform.abuse_report_actioned` (`action: "block"`).
- **`src/modules/platform/platform.events.ts#handleTenantStatusChangedForTeamAlert`:** Reused unchanged for `account_blocked` team alerts (`Q6(1)=A`).
- **`src/modules/mail/mail.jobs.ts#handleApplyAccountStateJob` & `mail.queue.ts#enqueueCoalescedSyncJob`:** Extended via composition-root DI (`isPersonalSpamSuspended`) for safe composable MailServer pause/resume (`Q6(2)=B`, `OQ-8=A`).
- **`src/modules/platform/notifications/notification.service.ts#notify` & `notification.jobs.ts`:** Reused for bilingual `personal.spam_suspended` (and `personal.spam_unsuspended` per `RQ-11`) email + in-app notifications (`OQ-11=B`).
- **`src/core/auth/{staff-auth,permissions,require-auth,require-status,api-key-auth}.ts`:** Reused for staff RBAC (`Q4=A`, `OQ-6=A`), customer auth, and `403 ACCOUNT_BLOCKED` enforcement.
- **`src/core/events/{outbox,event-bus}.ts`:** Reused for atomic transactional outbox + `subscribeCritical` worker listeners.
- **`src/modules/identity/identity.public.ts#findTenantNamesByIds` & `identity/index.ts#recordAudit`:** Reused via composition-root DI in `src/apps/api.ts`.
- **`src/modules/platform/settings/{setting.service,setting.schemas}.ts`:** Reused for all 5 configurable `abuse.*` thresholds (`Q5`).
- **`src/core/monitoring/alert-sink.ts`:** Reused for detector failure and permanent enforcement refusal operational alerts.

---

## 5. Files/Modules Planned to Create or Modify *(Stage 2 Only — NOT Modified in Stage 1)*

### 5.1 New Files Planned
- `prisma/migrations/<timestamp>_platform_abuse_reports_and_payments_created_at/migration.sql`
- `src/modules/platform/abuse/abuse.types.ts`
- `src/modules/platform/abuse/abuse.schemas.ts`
- `src/modules/platform/abuse/abuse.ip-hash.ts`
- `src/modules/platform/abuse/abuse.repository.ts` (parameterized `Prisma.sql`, runs before `prisma generate`, supports `SELECT ... FOR UPDATE`)
- `src/modules/platform/abuse/abuse-intake.service.ts` (pure downward intake + `markAbuseReportEnforcementResult` exported via `platform/index.ts`)
- `src/modules/platform/abuse/abuse.service.ts` (DI-wired admin moderation & `MailServer.verifyReceivedMessage`-backed customer intake)
- `src/modules/platform/abuse/abuse.controller.ts` & `abuse.routes.ts`
- `src/modules/identity/auth/fraud-signup.detector.ts`
- `src/modules/billing/payments/payment-abuse.detector.ts`
- Jest suites: `abuse-intake.service.test.ts`, `abuse.service.test.ts`, `abuse.routes.test.ts`, `abuse.ip-hash.test.ts`, `identity.events.abuse.test.ts`, `fraud-signup.detector.test.ts`, `personal.events.abuse.test.ts`, `payment-abuse.detector.test.ts`.

### 5.2 Existing Files Planned to Modify *(Stage 2 Only)*
- `prisma/schema/{platform,identity,billing}.prisma`, `prisma/seed/platform.seed.ts`, `prisma/README.md`
- `src/core/events/events.ts`, `src/core/auth/permissions.ts`, `src/core/db/tenant-scope.ts`, `src/core/errors/{error-codes,messages.ar,messages.en}.ts`, `src/config/env.ts` (if `RQ-8=A` adds optional `ABUSE_IP_HASH_KEY`)
- `src/integrations/mail-server/{mail-server.interface,fake.mail-server,index}.ts` (`verifyReceivedMessage` contract + fake implementation)
- `src/modules/platform/settings/setting.schemas.ts`, `src/modules/platform/index.ts`
- `src/modules/identity/{identity.public,identity.events,index}.ts`, `src/modules/identity/auth/{signup-guard.repository,signup-guard.service,auth.service,viewer-auth.service}.ts` (+ `personal/personal.service.ts` if `RQ-12=A`)
- `src/modules/personal/{personal.events,index,accounts/account.repository,accounts/account.service}.ts`
- `src/modules/mail/{mail.jobs,index}.ts` (composable `handleApplyAccountStateJob` + `enqueueCoalescedSyncJob`)
- `src/modules/billing/kashier-webhooks/kashier-webhook.jobs.ts` (`upsertPayment` `{ payment, newlyFailed }`, `createdAt`, post-commit detector)
- `src/modules/send/events/{event.repository,event.service}.ts` (`fbl_complaint` atomic intake on `complained`, `Q1=A`, `OQ-1=A`)
- `src/apps/{api,worker,wire-personal-deps}.ts`

---

## 6. Integrations, Dependencies & Normative `MailServer.verifyReceivedMessage` Contract (`OQ-5=C`)

### 6.1 Module Dependency Flow (0 Circular Dependencies)
```mermaid
flowchart TD
  Send["send/events (Q1=A, OQ-1=A)"] -->|platform/index.ts| Intake["platform/abuse intake"]
  IdentityDet["identity fraud-signup detector (Q2=B, OQ-4=A, OQ-9=B)"] -->|platform/index.ts| Intake
  BillingDet["billing payment-abuse detector (Q5=B, OQ-7=B, OQ-9=B)"] -->|platform/index.ts| Intake
  CustomerApi["POST /api/v1/abuse-reports (Q3=A, OQ-5=C, OQ-10=A)"] --> MailVerify["MailServer.verifyReceivedMessage"]
  MailVerify --> AbuseSvc["platform/abuse service (DI)"]
  AdminApi["/admin/v1/abuse-reports* (Q4=A, OQ-3=A, OQ-6=A, OQ-12=B)"] --> AbuseSvc
  AbuseSvc --> Intake
  Intake -->|outbox: platform.abuse_report_created| PersonalEv["personal.events.ts (FR-PER-20)"]
  AbuseSvc -->|outbox: platform.abuse_report_dismissed| PersonalEv
  AbuseSvc -->|outbox: platform.abuse_report_actioned| IdentityEv["identity.events.ts (changeStatus)"]
  PersonalEv -->|platform/index.ts| Intake
  PersonalEv -->|platform/index.ts notify| Notif["bilingual owner email+in_app (OQ-11=B)"]
  PersonalEv -->|DI enqueueCoalescedSyncJob| MailJob["mail.apply-account-state (Q6.2=B, OQ-8=A)"]
  IdentityEv -->|platform/index.ts markEnforcement| Intake
  IdentityEv -->|outbox: identity.tenant_status_changed| MailJob
  IdentityEv -->|outbox: identity.tenant_status_changed| AlertEv["platform.events.ts -> account_blocked (Q6.1=A)"]
```

### 6.2 Normative `[REAL-MS]` Contract: `MailServer.verifyReceivedMessage` (`OQ-5=C`)
> **Explicit External Dependency Notice:** Because `MAIL_SERVER_PROVIDER='real'` is not yet implemented (`src/integrations/mail-server/index.ts:14–18`), this contract is implemented in `FakeMailServer` during Stage 2 and MUST be implemented by the selected real MailServer adapter before `POST /api/v1/abuse-reports` is enabled in production.

- **Method signature on `MailServer` (`src/integrations/mail-server/mail-server.interface.ts`):**
  ```ts
  export interface VerifyReceivedMessageInput {
    /** Authenticated caller's verified Mail Real mailbox address (lowercase, resolved server-side from users/mailboxes). */
    recipientAddress: string;
    /** Opaque server-assigned message identifier from the user's mailbox (IMAP Message-ID / MailServer UID-scoped ID, validated length 1..128). */
    messageId: string;
  }

  export type VerifyReceivedMessageResult =
    | {
        status: "verified_mailreal_sender";
        /** Canonical, immutable server-side message identifier used as `abuse_reports.source_ref` (prevents client-side mutation/bypass). */
        canonicalMessageId: string;
        /** Authoritative sender tenant ID stamped by Mail Real's MTA on authenticated outbound submission (e.g. trusted internal header/envelope metadata, NOT forgeable `From:` header). */
        senderTenantId: string;
        /** Envelope sender domain/origin product for telemetry (no raw body). */
        origin: "personal" | "workspace" | "send";
      }
    | { status: "external_sender" }
    | { status: "not_found" };

  verifyReceivedMessage(
    input: VerifyReceivedMessageInput,
    options?: { signal?: AbortSignal },
  ): Promise<VerifyReceivedMessageResult>;
  ```
- **Security & Trust Guarantees:**
  1. **Authenticated recipient verification:** Backend NEVER accepts `recipientAddress` from the client — it resolves the authenticated user's verified mailbox address(es) from `users`/`mailboxes` using `req.ctx.actor.userId`, and passes only that verified address to `MailServer.verifyReceivedMessage`. A user can NEVER query or report a message sitting in another user's mailbox.
  2. **Anti-forgery (preventing forged `From:` headers):** The MailServer MUST derive `senderTenantId` solely from trusted MTA-internal authenticated submission metadata (e.g., an internal HMAC-authenticated `X-MailReal-Origin` / authenticated SASL/SMTP-MSA envelope record stripped on external ingress and stamped only on authenticated outbound mail from Personal, Workspace, and Send) — **NEVER** from the untrusted RFC 5322 `From:` header!
  3. **Canonical `source_ref`:** `abuse_reports.source_ref` is populated from `result.canonicalMessageId` returned by `MailServer` (NOT the raw user-supplied string, preventing case/whitespace/format variations from bypassing `(reporter_user_id, source_ref)` uniqueness!).
  4. **Self-report & cross-tenant safety:** If `result.senderTenantId === ctx.actor.tenantId`, Backend returns the same uniform `202 { data: { accepted: true } }` without creating a report. For `verified_mailreal_sender` with a different tenant, `abuse_reports.tenant_id` is set strictly to `result.senderTenantId` (never the reporter's tenant).
  5. **Support across Personal, Workspace, and Send:** Because all three products route outbound mail through Mail Real's MailServer/MTA, stamping authenticated origin metadata on outbound submission covers Personal, Workspace, and Send uniformly (see `RQ-4` regarding optional `send_messages` fallback).
  6. **Backend ↔ MailServer Authentication (`[REAL-MS]`):** Production adapter MUST authenticate requests via mTLS (client cert) or a dedicated internal service Bearer token (`MAIL_SERVER_API_TOKEN`) over TLS 1.2+ within Egypt (`BR-26`), never exposing this endpoint publicly.
  7. **Timeout, Unavailable, Invalid & Retry Semantics:**
     - Bounded `3000ms` `AbortSignal` timeout per verification call; no automatic retry inside the synchronous HTTP request (to keep tail latency bounded and avoid amplifying outages).
     - `status: "not_found"` or `"external_sender"` → uniform `202 { data: { accepted: true } }` (prevents enumerating whether an address or message exists).
     - Transport timeout / `5xx` / unreachable MailServer → `503 SERVICE_UNAVAILABLE` + `logger.error` + `alertSink` (client may retry safely; idempotent via `(reporter_user_id, source_ref)` UNIQUE once recovered).
     - `MailServerValidationError` → `422 VALIDATION_FAILED`.

---

## 7. Database and Prisma Schema Changes *(Prepared Only in Stage 2 — NOT Applied Without Pre-PR Gate)*

### 7.1 `abuse_reports` Model & Documented Deviations from Schema Lessons
Baseline Schema Lessons defined 7 columns (`id`, `tenant_id NOT NULL`, `source`, `kind`, `status`, `handled_by`, `created_at`). Every deviation below corresponds to a confirmed user decision (`Q2=B`, `OQ-2=A`, `OQ-10=A`, `OQ-12=B`):

| Column | SQL Type | Purpose & Authority |
|---|---|---|
| `id` | `CHAR(36) NOT NULL PK` | Baseline Schema Lessons |
| `tenant_id` | `CHAR(36) NULL FK -> tenants(id) RESTRICT` | **Deviation (`Q2=B`):** Nullable for IP-only `fraud_signup` incidents; accused/subject tenant for all tenant-attributed reports. |
| `source` | `ENUM('recipient_report','fbl_complaint','auto_detection','staff') NOT NULL` | Baseline Schema Lessons |
| `kind` | `ENUM('spam','phishing','fraud_signup','payment_abuse') NOT NULL` | Baseline Schema Lessons |
| `status` | `ENUM('open','actioned','dismissed') NOT NULL DEFAULT 'open'` | Baseline Schema Lessons |
| `handled_by` | `CHAR(36) NULL FK -> staff_users(id) RESTRICT` | Baseline Schema Lessons |
| `handled_at` | `DATETIME(3) NULL` | **Deviation (`OQ-2=A`):** Decision timestamp for admin UI and audit alignment. |
| `subject_ip_hash` | `CHAR(64) NULL` | **Deviation (`Q2=B`, `OQ-2=A`):** Keyed HMAC-SHA256 hex digest of normalized IP; never raw IP. |
| `reporter_user_id` | `CHAR(36) NULL FK -> users(id) RESTRICT` | **Deviation (`OQ-10=A`):** Authenticated reporter user ID for `recipient_report` anti-weaponization; never exposed to reported sender or public/staff detail unnecessarily (see §9.3). |
| `source_ref` | `VARCHAR(128) NULL` | **Deviation (`OQ-10=A`, `OQ-1=A`):** Trusted canonical message/event identifier (`canonicalMessageId` on `recipient_report`, `send_events.id` on `fbl_complaint`). |
| `details` | `JSON NULL` | **Deviation (`OQ-2=A`):** Strictly non-PII operational metadata (counts, windows, result breakdown, `/24` or `/48` masked subnet hint — zero raw IPs/emails). |
| `enforcement_status` | `ENUM('queued','applied','failed','not_applicable') NULL` | **Deviation (`OQ-12=B`):** Persisted async enforcement state (`NULL` while `open`). |
| `enforcement_error` | `VARCHAR(255) NULL` | **Deviation (`OQ-12=B`):** Bounded safe error code/summary when `enforcement_status = 'failed'`. |
| `created_at` | `DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)` | Baseline Schema Lessons |
| `open_auto_dedupe_key` *(VIRTUAL)* | `VARCHAR(120) GENERATED ALWAYS AS (IF(status='open' AND source='auto_detection', CONCAT(kind, ':', IF(tenant_id IS NOT NULL, CONCAT('t:', tenant_id), CONCAT('ip:', subject_ip_hash))), NULL)) VIRTUAL` | **Concurrency guard (`OQ-9`, `Q2=B`):** `UNIQUE` index immune to MySQL `NULL != NULL`. |

**Hand-written MySQL 8.0.16+ CHECK constraints (`ON DELETE RESTRICT ON UPDATE RESTRICT` on all FKs to comply with MySQL error 3823):**
1. `abuse_reports_handled_status_chk`:
   `((status = 'open' AND handled_by IS NULL AND handled_at IS NULL AND enforcement_status IS NULL AND enforcement_error IS NULL) OR (status IN ('actioned','dismissed') AND handled_by IS NOT NULL AND handled_at IS NOT NULL AND enforcement_status IS NOT NULL))`
2. `abuse_reports_enforcement_error_chk`:
   `((enforcement_status = 'failed') = (enforcement_error IS NOT NULL))`
3. `abuse_reports_subject_chk`:
   `(tenant_id IS NOT NULL OR subject_ip_hash IS NOT NULL)`
4. `abuse_reports_tenant_required_sources_chk`:
   `((source NOT IN ('fbl_complaint','recipient_report') AND kind <> 'payment_abuse') OR tenant_id IS NOT NULL)`
5. `abuse_reports_recipient_reporter_chk`:
   `((source = 'recipient_report') = (reporter_user_id IS NOT NULL))` *(and when `source = 'recipient_report'`, `source_ref IS NOT NULL`)*
6. `abuse_reports_subject_ip_hash_format_chk`:
   `(subject_ip_hash IS NULL OR subject_ip_hash REGEXP '^[0-9a-f]{64}$')`

**Indexes:**
- `UNIQUE abuse_reports_open_auto_dedupe_uq (open_auto_dedupe_key)`
- `UNIQUE abuse_reports_reporter_source_ref_uq (reporter_user_id, source_ref)` *(in MySQL, `NULL`s do not collide, while any `recipient_report` has both columns `NOT NULL`, atomically preventing duplicate reports by the same reporter on the same canonical message!)*
- `INDEX abuse_reports_created_id_idx (created_at, id)`
- `INDEX abuse_reports_status_created_id_idx (status, created_at, id)`
- `INDEX abuse_reports_tenant_kind_status_idx (tenant_id, kind, status)`
- `INDEX abuse_reports_tenant_created_id_idx (tenant_id, created_at, id)`
- `INDEX abuse_reports_ip_hash_created_id_idx (subject_ip_hash, created_at, id)`
- `INDEX abuse_reports_source_kind_status_created_idx (source, kind, status, created_at, id)`
- `INDEX abuse_reports_enforcement_status_idx (enforcement_status, handled_at)` *(supports stuck-`queued` monitoring)*
- `INDEX abuse_reports_handled_by_idx (handled_by)`

### 7.2 `payments.created_at` Migration (`Q5=B`, `OQ-7=B`, `RQ-9`)
1. `ALTER TABLE payments ADD COLUMN created_at DATETIME(3) NULL;` *(no default yet — prevents deploy-time stamping)*
2. `UPDATE payments p INNER JOIN invoices i ON i.id = p.invoice_id SET p.created_at = COALESCE(p.paid_at, i.created_at);` *(or `i.created_at` per `RQ-9`; verified 100% coverage via `NOT NULL` `RESTRICT` FK `payments_invoice_id_fkey`)*
3. `ALTER TABLE payments MODIFY COLUMN created_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3);`
4. `CREATE INDEX payments_tenant_status_created_idx ON payments (tenant_id, status, created_at);`

### 7.3 `platform_settings` & Notification Templates Seed Additions (`prisma/seed/platform.seed.ts`)
- Settings (create-if-missing, registered in `setting.schemas.ts`):
  - `abuse.personal_spam_report_threshold = 3`
  - `abuse.fraud_signup_blocked_threshold = 5`
  - `abuse.fraud_signup_window_minutes = 60`
  - `abuse.payment_declined_threshold = 5`
  - `abuse.payment_declined_window_minutes = 30`
- Notification templates (create-if-missing, `ar` + `en`, `email` + `in_app`, `OQ-11=B`):
  - `personal.spam_suspended` — explains outgoing mail is temporarily paused pending manual review and how to contact support (never reveals reporter identity, IP, or thresholds; never claims account is permanently blocked).
  - *(Conditional on `RQ-11=A`)* `personal.spam_unsuspended` — confirms review completed and outgoing mail is restored.

### 7.4 Tenant-Scope Registration (`src/core/db/tenant-scope.ts`)
- Register `"AbuseReport"` in `PLATFORM_GLOBAL_MODELS` with an explicit security comment: `abuse_reports` is a platform moderation queue with nullable `tenant_id`, strictly accessed by staff routes and downward system/worker functions, never exposed to customer `forTenant()` reads.

---

## 8. API Endpoints and Validation Changes

### 8.1 Admin Queue Endpoints (mounted under `/admin/v1`)
All schemas use `.strict()` via `validate(...)`. Every accepted input field is persisted (zero silently discarded fields, `OQ-2=A`).

| Method | Full Mounted Path | Guards (`Q4=A`, `OQ-6=A`, `RQ-2`) | Params / Query / Body | Response |
|---|---|---|---|---|
| `GET` | `/admin/v1/abuse-reports` | `requireStaff`, `requireStaffCan("abuse.read")` | Query: `status?`, `source?`, `kind?`, `tenantId?` (UUID), `attribution?` (`tenant \| ip`), `subjectIpHash?` (64-hex, `RQ-8`), `limit` (1–100, default 20), `cursor?`. Body: none. | `200` `{ data: { items: AbuseReportDto[], nextCursor: string \| null } }` |
| `GET` | `/admin/v1/abuse-reports/:id` | `requireStaff`, `requireStaffCan("abuse.read")` | Params: `id` (UUID). Body: none. | `200` `{ data: AbuseReportDto }` |
| `POST` | `/admin/v1/abuse-reports` | `requireStaff`, `requireStaffCan("abuse.create")` *(or `abuse.read` per `RQ-2`)* | Body: `{ tenantId: UUID, kind, note?: string (1..500, persisted in audit_log.after.note) }`. `source` forced `"staff"`. | `201` `{ data: AbuseReportDto }` |
| `POST` | `/admin/v1/abuse-reports/:id/dismiss` | `requireStaff`, `requireStaffCan("abuse.manage")` | Params: `id` (UUID). Body: `{ reason?: string (1..500, persisted in audit_log.after.reason) }`. | `200` `{ data: AbuseReportDto }` |
| `POST` | `/admin/v1/abuse-reports/:id/action` | `requireStaff`, `requireStaffCan("abuse.manage")` | Params: `id` (UUID). Body: `{ action: "block" \| "acknowledge", reason: string (3..500, persisted in audit_log.after.reason) }`. | `200` `{ data: { report: AbuseReportDto, enforcement: { action, status: "queued" \| "not_applicable" } } }` |

**`AbuseReportDto` shape (reporter identity NEVER exposed, `OQ-10=A`):**
```json
{
  "id": "uuid",
  "attribution": "tenant",
  "tenantId": "uuid-or-null",
  "tenant": { "id": "uuid", "name": "Acme Corp", "status": "active" },
  "subjectIpHash": null,
  "source": "fbl_complaint",
  "kind": "spam",
  "status": "actioned",
  "handledBy": "staff-uuid",
  "handledByStaff": { "id": "staff-uuid", "fullName": "Omar Khaled" },
  "handledAt": "2026-12-16T10:05:00.000Z",
  "enforcementStatus": "queued",
  "enforcementError": null,
  "details": { "blockedCount": 5, "windowMinutes": 60, "maskedIp": "197.55.12.0/24" },
  "createdAt": "2026-12-16T10:00:00.000Z"
}
```
*(Notice `reporterUserId` is deliberately omitted from `AbuseReportDto` to protect reporter privacy in staff views and completely prevent exposure to reported senders, `OQ-10=A`!)*

### 8.2 Customer Recipient-Report Endpoint (`Q3=A`, `OQ-5=C`)
| Method | Full Mounted Path | Guards | Body | Response |
|---|---|---|---|---|
| `POST` | `/api/v1/abuse-reports` | `requireAuth`, `requireStatus("read-only")`, `rateLimitByUser(60_000, 10, "abuse-report-user")`, `rateLimitByIp(60_000, 30, "abuse-report-ip")` | `{ messageId: string (1..128), kind: "spam" \| "phishing" }` — **NEVER** `tenantId` or `senderEmail` | `202` `{ data: { accepted: true } }` (or `503` if MailServer unavailable per `RQ-4`) |

---

## 9. Authentication, Authorization, Security, and Tenant Isolation

### 9.1 Tenant Association Semantics (`abuse_reports.tenant_id`)
- `fbl_complaint`: sending tenant (`send_messages.tenant_id`, NOT NULL).
- `recipient_report`: **reported sender's tenant** (from `MailServer.verifyReceivedMessage`, NOT NULL; NEVER the reporting recipient's tenant).
- `auto_detection/fraud_signup`: `NULL` for IP-only incidents (with `subject_ip_hash`); tenant ID only when evidence reliably identifies a specific tenant.
- `auto_detection/payment_abuse`: tenant owning the failed `payments` rows (`payments.tenant_id`, NOT NULL).
- `staff`: target tenant being reported (NOT NULL).

### 9.2 RBAC Matrix (`Q4=A`, `OQ-6=A`, `RQ-2`)
- `super_admin` & `deliverability`: full read, create, dismiss, block, acknowledge.
- `support`: read + create (`abuse.read` + `abuse.create` per `RQ-2`); **explicitly denied (`403`)** on dismiss, block, and acknowledge.
- `finance`, `sales`: **explicitly denied (`403`)** on all `/admin/v1/abuse-reports*` routes.
- Customer JWT: **denied (`403`)** on all `/admin/v1/abuse-reports*` routes; unauthenticated → **`401`**.

### 9.3 Privacy, Audit & Reporter Protection
- **Reporter identity (`OQ-10=A`):** `reporter_user_id` is stored only for DB uniqueness and distinct-reporter threshold counting; NEVER returned in customer responses, owner notifications, or admin DTOs.
- **IP privacy (`Q2=B`, `OQ-2=A`, `RQ-8`):** Raw IPs are NEVER stored in `abuse_reports.details`, outbox payloads, notifications, or logs; only keyed HMAC-SHA256 `subject_ip_hash` and optional `/24` (IPv4) / `/48` (IPv6) masked subnet hint.
- **Distinct audit records:**
  - `staff.abuse_report_created` (`after`: `{ reportId, tenantId, source: "staff", kind, note? }`)
  - `staff.abuse_report_dismissed` (`before`: `{ status: "open", handledBy: null }`, `after`: `{ status: "dismissed", handledBy, handledAt, reason? }`)
  - `staff.abuse_report_acknowledged` (`before`: `{ status: "open", handledBy: null }`, `after`: `{ status: "actioned", action: "acknowledge", handledBy, handledAt, reason }`)
  - `staff.abuse_report_actioned` (`before`: `{ status: "open", handledBy: null }`, `after`: `{ status: "actioned", action: "block", handledBy, handledAt, enforcementStatus: "queued", reason }`)
  - `identity.tenant_status_changed` (separate row written by `changeStatus` in worker TX with `actorStaffId`, `before: { status: from }`, `after: { status: "blocked", reason }`).

---

## 10. Concurrency Risks, Invariants, Locking (`L1` → `L8`), Constraints, and Retry Strategy

| Invariant | Race Condition | Locking / DB Constraint | Retry & Idempotency |
|---|---|---|---|
| **Single moderation decision per open report** | Concurrent dismiss + block by two staff members. | `SELECT ... FOR UPDATE` on `abuse_reports(id)` inside `db.$transaction` + CHECK `abuse_reports_handled_status_chk`. | Loser gets `409 ABUSE_REPORT_ALREADY_HANDLED`. |
| **At most 1 open auto-detection report per subject** (tenant OR IP) | Concurrent blocked signups or Kashier webhooks cross threshold simultaneously. | `VIRTUAL` `open_auto_dedupe_key` + `UNIQUE INDEX abuse_reports_open_auto_dedupe_uq` (covers both `t:<tenantId>` and `ip:<subjectIpHash>`). | Loser catches `P2002` and returns `{ created: false }` cleanly; after dismissal/action, key becomes `NULL` so a later breach inside the rolling window (`OQ-9=B`) creates a new distinct report cleanly. |
| **Anti-weaponization per reporter/message** | Same user rapidly submits 3 reports for 1 message. | `UNIQUE (reporter_user_id, source_ref)` using MailServer-returned `canonicalMessageId`. | Duplicate insert catches `P2002` → returns uniform `202` with zero duplicate report. |
| **Distinct failed payment counting** | Concurrent or replayed Kashier webhooks for one `kashier_transaction_id`. | `UNIQUE(payments.kashier_transaction_id)` + `upsertPayment` returning `newlyFailed` only on initial insert / `pending -> failed`. | Replays see `newlyFailed = false`; DB `COUNT(*)` over `payments` is distinct per transaction. |
| **Send FBL complaint atomicity** | Duplicate MTA complaint redelivery. | `UNIQUE(send_events.message_id, dedupe_key)` inside `DeliveryResultService.applyInTransaction`. | Replays abort with `DuplicateResultSignal` before report insert. |
| **Personal `spam_suspended_at` + safe MailServer state** | Concurrent report create + dismiss, or billing renewal racing with spam suspension. | Both `personal` listeners lock `personal_accounts(tenant_id)` `FOR UPDATE`, count distinct eligible open spam reporters inside TX, conditionally set/clear `spam_suspended_at`, then post-commit enqueue `mail.apply-account-state` via `enqueueCoalescedSyncJob`. `handleApplyAccountStateJob` recomputes effective `{ incoming: base.incoming, sending: spamSuspended ? "off" : base.sending }` from live `tenants.status` + `spam_suspended_at`. | Safe to run twice; `-followup` coalescing prevents stale MailServer overwrites; clearing `spam_suspended_at` NEVER resumes an independently `restricted`/`suspended`/`blocked`/`cancelled`/`deleted` account. |
| **Async block enforcement state machine** | Worker replay or tenant deleted between API commit and worker run. | `identity` runs `changeStatus(tx, to: "blocked")` then calls `markAbuseReportEnforcementResult` (`queued -> applied` or `queued -> failed` with bounded `enforcement_error`). | Already `blocked` → `changeStatus` no-op → marks `applied` idempotently; `deleted`/missing → marks `failed` + alerts + returns without throwing (never wedges outbox relay). |
| **InnoDB Lock Order (`L1` → `L8`)** | Cross-table deadlocks. | `abuse_reports` and `personal_accounts` are outside `L1`–`L8` and never combined with `L1`–`L8` locks in one TX. | Transient deadlocks retried safely. |

---

## 11. Error Handling, Logging, Background Jobs & Outbox Architecture

### 11.1 Error Codes (Bilingual `ar`/`en`)
- `ABUSE_REPORT_NOT_FOUND` (`404`)
- `ABUSE_REPORT_ALREADY_HANDLED` (`409`)
- `ABUSE_REPORT_NO_TENANT_TO_BLOCK` (`422`)

### 11.2 Enforcement State Machine (`OQ-12=B+A`)
- `open` report → `enforcement_status = NULL`, `enforcement_error = NULL`.
- `POST .../dismiss` or `POST .../action { action: "acknowledge" }` → `enforcement_status = 'not_applicable'` (owned by `platform/abuse` inside API TX).
- `POST .../action { action: "block" }` → `enforcement_status = 'queued'` (owned by `platform/abuse` inside API TX); API returns `{ report, enforcement: { action: "block", status: "queued" } }`.
- Worker `identity.events.ts#handleAbuseReportActioned`:
  - `changeStatus` returns `{ changed: true }` OR `{ changed: false, outcome: "noop" }` (already blocked) → calls downward `platform/index.ts#markAbuseReportEnforcementResult(reportId, "applied", null)`.
  - `changeStatus` returns `{ changed: false, outcome: "refused" }` (`deleted`) OR throws `404 NOT_FOUND` (tenant missing) → calls `markAbuseReportEnforcementResult(reportId, "failed", "TENANT_DELETED" | "TENANT_NOT_FOUND")`, logs `logger.error`, emits `alertSink.sendAlert("abuse_block_enforcement_failed", ...)`, and returns cleanly (no infinite outbox retry).
  - Transient DB/network error → throws so outbox relay retries (`enforcement_status` remains `'queued'`).

### 11.3 Platform-Level Outbox Relay Hardening Proposal (Independent of `abuse_reports`, `OQ-12` & `RQ-5`)
Verified in `src/core/events/outbox-relay.ts`: today's relay has no retry count, backoff, or DLQ, and halts the whole batch on a single throwing critical handler. Recommended platform-wide architecture fix (tracked separately or approved via `RQ-5`):
1. **Schema (`outbox_events`):** Add `attempts INT UNSIGNED NOT NULL DEFAULT 0`, `next_retry_at DATETIME(3) NULL`, `failed_at DATETIME(3) NULL`, `last_error VARCHAR(255) NULL`, plus `INDEX outbox_events_poll_idx (published_at, failed_at, next_retry_at, created_at)`.
2. **Isolation & Exponential Backoff:** `claimAndDispatchOne()` selects `WHERE published_at IS NULL AND failed_at IS NULL AND (next_retry_at IS NULL OR next_retry_at <= NOW(3))` (`FOR UPDATE SKIP LOCKED`). On handler failure: increment `attempts`; if `attempts < MAX_OUTBOX_ATTEMPTS` (e.g. `10`), set `next_retry_at = NOW(3) + min(2^attempts * 2s, 15m)` and `last_error` so later unrelated events continue draining immediately; if `attempts >= MAX_OUTBOX_ATTEMPTS`, set `failed_at = NOW(3)` (terminal DLQ) and emit `alertSink` + `TeamAlert`.
3. **Operational Visibility:** Surface dead-lettered `outbox_events` count on `/admin/v1/infrastructure` and allow `super_admin` replay (`failed_at = NULL, attempts = 0, next_retry_at = NULL`).

---

## 12. Automated Testing Strategy *(Stage 2 Offline + Pre-PR Gate Real DB)*

### 12.1 Stage 2 Permitted Offline Tests & Static Checks
- **Intakes:** Send `fbl_complaint` (1 per distinct recipient complaint; replay produces 0 duplicates), MailServer-verified `recipient_report` (`FakeMailServer` verified/external/not_found/timeout/self-report; canonical `source_ref`; duplicate reporter+message `P2002` returns `202`), `fraud_signup` (5 qualifying `blocked_ip_limit`/`blocked_captcha`/`blocked_duplicate` in 60m; `blocked_cap` and `failed_otp` excluded; `tenant_id = NULL` + keyed `subject_ip_hash` + masked subnet hint), `payment_abuse` (5 distinct failed Kashier payments in 30m via `payments.created_at`; webhook replay not double-counted), `staff` manual create.
- **Deduplication & Rolling Window (`OQ-9=B`):** Concurrent `P2002` on `open_auto_dedupe_key` (both tenant-attributed and IP-only); dismissal allows a subsequent breach within the rolling window to create a new distinct report while preserving prior dismissed report & audit history.
- **Personal `FR-PER-20` (`Q6(2)=B`, `OQ-8=A`, `OQ-10=A`, `OQ-11=B`):** 1 user submitting 3 reports does NOT suspend; 3 distinct reporters sets `spam_suspended_at` once, enqueues coalesced `mail.apply-account-state` (`sending: "off"`, `incoming: base.incoming`), queues bilingual `personal.spam_suspended` email + in-app notification with episode dedupe key; double-run idempotency; dismissing all open spam reports clears `spam_suspended_at` and recomputes MailServer state — explicitly verifying `restricted`, `suspended`, `blocked`, `cancelled`, and `deleted` accounts are **NEVER** resumed, and billing renewal (`restricted -> active`) does **NOT** resume sending while `spam_suspended_at IS NOT NULL`.
- **Enforcement & Blocking (`OQ-3=A`, `OQ-12=B+A`):** API returns `enforcement.status = "queued"`; `identity` listener applies `changeStatus(to: "blocked")` and sets `enforcement_status = "applied"`; `deleted`/missing tenant sets `enforcement_status = "failed"` + bounded `enforcement_error` + `alertSink` without throwing; IP-only `block` → `422`; IP-only `acknowledge` → `200` + `enforcement_status = "not_applicable"` + `staff.abuse_report_acknowledged` audit (zero tenant-block events); distinct moderation + `identity.tenant_status_changed` audit rows asserted accurately; next tenant request returns `403 ACCOUNT_BLOCKED` and triggers existing `account_blocked` team alert.
- **RBAC & Isolation (`Q4=A`, `OQ-6=A`):** Explicit allow/deny matrix across `super_admin`, `deliverability`, `support` (can read & create, denied dismiss/block/acknowledge), `finance` (denied all), `sales` (denied all), customer JWT (`403`), and unauthenticated (`401`); reporter identity never leaked in DTOs or notifications.
- **Static & Build Checks:** `npx prisma validate`, `npm run check:circular` (0 cycles), `npm run typecheck`, `npm run lint`, `npm run build`.

### 12.2 Deferred to Separately Approved Pre-PR Verification Gate
- `prisma migrate deploy`, `prisma generate`, `npm run db:seed`, and live MySQL integration tests proving CHECK constraints, `VIRTUAL` `open_auto_dedupe_key` concurrent uniqueness (including `tenant_id IS NULL`), `(reporter_user_id, source_ref)` uniqueness, 3-step `payments.created_at` backfill, and `FOR UPDATE` locking.

---

## 13. Documentation Deliverables *(Stage 2 Only)*

- `AGENT/features/platform-abuse-reports/IMPLEMENTATION_REPORT.md` (core + 4 mandatory history sections)
- `AGENT/features/platform-abuse-reports/HANDOFF.md`
- `AGENT/PR/platform-abuse-reports.md` (10-section PR template)
- `AGENT/api/testing/platform-abuse-reports-api.md`
- `AGENT/project-context/` updates (`MODULE_DEPENDENCIES.md`, `BACKGROUND_JOBS_AND_EVENTS.md`, `API_ARCHITECTURE.md`, `DATABASE_ARCHITECTURE.md`)
- `prisma/README.md` (documenting `abuse_reports` CHECKs, `VIRTUAL` dedupe key, `RESTRICT` FKs, and `payments.created_at` 3-step backfill)
- `docs/postman/Mail-Real all team.postman.json` (in isolated Stage 2 worktree only, JSON-validated)

---

## 14. Implementation Order *(Executed Only After Explicit Stage 2 Approval)*

1. Confirm remaining open questions (`RQ-1`–`RQ-12`) and obtain explicit Stage 2 approval.
2. Create isolated Git worktree on `feat/platform-abuse-fraud-queue` from fetched `origin/main` (preserving `feat/personal-meeting-rules` untouched).
3. Prepare Prisma schemas (`platform.prisma`, `identity.prisma`, `billing.prisma`), hand-written migration SQL, `prisma/README.md`, `platform.seed.ts`, `setting.schemas.ts`, `permissions.ts`, `tenant-scope.ts`, `error-codes.ts`, `messages.{ar,en}.ts`, `core/events/events.ts`.
4. Add `MailServer.verifyReceivedMessage` contract + `FakeMailServer` implementation.
5. Implement `src/modules/platform/abuse/` (types, schemas, HMAC IP hasher, raw-SQL repo, downward intake + enforcement updater in `platform/index.ts`, DI service, controllers, routes).
6. Implement composable MailServer state sync (`mail.jobs.ts` + `wire-personal-deps.ts`), `personal` FR-PER-20 listeners + bilingual notifications, and `identity` enforcement listener.
7. Wire intakes: Send `fbl_complaint`, Identity `fraud_signup`, Billing `payment_abuse`, and Customer `POST /api/v1/abuse-reports`.
8. Run Jest suites & offline static/build checks, write Stage 2 docs & Postman updates, and stop before any DB op, commit, or push.

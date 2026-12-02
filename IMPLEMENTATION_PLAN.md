# Send Deliverability: Health Monitoring, Auto-Pause, Tier Upgrades & Review Queue — Implementation Plan

**Feature folder:** `AGENT/features/send-deliverability/`  
**Target modules:** `src/modules/send/tiers/` (health, tier changes, content check, review queue, admin routes) + `src/modules/send/send.jobs.ts` + `src/modules/send/send.events.ts` + `/admin/v1/send` routes  
**Stage:** Stage 1 — Review, Plan, and Explicit Approval Gate (NO code, schema, migration, seed, or Git branch changes have been executed)

---

## 1. Scope, Requirements, and Acceptance Criteria

### 1.1 Business Goal
Protect Mail Real Send IP/domain reputation automatically through software rules rather than manual tracking (BRD §11.2):
1. **Health Monitoring & Auto-Pause (`FR-DLV-02`, `UC-06`, `§14.3`, `§24`):** A scheduled maintenance job computes each active Send account's bounce and complaint rates over a moving window from `send_events`, warns at `2%` / `0.1%`, and automatically pauses sending above `5%` / `0.3%` using thresholds stored in `platform_settings` (never hardcoded).
2. **Automatic & Manual Tier Changes (`FR-DLV-01`, `§11.2`):** Automatically upgrade accounts `trial -> starter` (sendable domain + successful payment) and `starter -> trusted` (30 clean days at `starter` with bounces `< 2%` and complaints `< 0.1%`), keep `enterprise` strictly manual, enforce trial verified email/phone preconditions in `assertCanSend`, remove the hardcoded `100000` fallback in `getTierRules()`, and expose audited staff endpoints to change tiers (with negotiated `daily_limit` for `enterprise`) and resume paused accounts (`§5.2`, `BR-21`, `FR-ADM-02`).
3. **Content Check & Review Queue (`FR-DLV-05`, `FR-DLV-06`):** Inspect outgoing Send messages before delivery for blocklisted links (`blocklisted_link`), scam words (`scam_words`), executable attachments (`executable_attachment`), and first messages of new accounts (`new_account`). Hold flagged messages in `review_queue` (`status = 'pending'`) so they are never delivered until deliverability/super-admin staff approve them; rejected messages are never sent. Keep DNS-dependent link checks off the HTTP request path (`§17`: `< 300 ms`).
4. **Customer & Staff Visibility (`§15`, `§16`, Desktop Screens `9.1`, `9.10`, `11.5`, Email `12.20`):**
   - Extend `GET /api/v1/send/account` with the tenant's latest health window rates, configured warn/pause thresholds, `pausedReason`, and `tierSince` (Screen `9.10`).
   - Add `/admin/v1/send/*` routes for `deliverability` and `super_admin` staff: list Send accounts with latest health window and pause state (Screen `11.5`), resume/pause accounts, manually change tiers, and list/approve/reject review queue items — all audited in `audit_log`.

### 1.2 Preserve Existing Behavior
Keep all already-implemented Send Tiers & Delivery capabilities intact on `main`:
- `send_accounts`, `assertCanSend` (`SENDING_PAUSED`, `AUP_NOT_ACCEPTED`, tenant/user status, `BR-16` trial verified recipients), `send.tier_daily_limits`, `PQ-2` Redis/MySQL daily quota engine.
- `GET /api/v1/send/account` (strictly additive fields) and `POST /api/v1/send/account/accept-aup`.
- Existing `/v1/emails*` API contracts, idempotency, delivery worker lease/fencing, delivery results, tracking, log retention, and customer webhooks.

### 1.3 Acceptance Criteria
1. An account exceeding `5%` bounces or `0.3%` complaints in the moving window is paused automatically in one atomic transaction (`send_accounts`, `send_health_windows`, `tier_changes(reason='pause')`, `audit_log`), and post-commit the owner receives Email `12.20` and an SMS.
2. Accounts at or above `2%` bounces or `0.1%` complaints (and within/below the pause threshold) record `action = 'warned'` without pausing and notify owner + active developers by email.
3. Paused accounts are refused on `POST /v1/emails` (`403 SENDING_PAUSED`) and blocked on the delivery worker re-check; staff resume restores sending and records an `audit_log` entry.
4. Trial accounts whose owner lacks verified phone or verified email are refused on `assertCanSend` (`403 PHONE_NOT_VERIFIED` / `403 EMAIL_NOT_VERIFIED`).
5. Tiers advance automatically `trial -> starter` (sendable domain + successful payment) and `starter -> trusted` (30 clean days), both idempotent/safe to run twice, with `tier_changes(reason='auto')` and `daily_limit` from `send.tier_daily_limits`; staff can manually set any tier (including `enterprise` with custom `daily_limit`) with `tier_changes(reason='manual_review', changed_by=staffId)` and `audit_log`.
6. Flagged messages (`blocklisted_link`, `scam_words`, `executable_attachment`, `new_account`) wait in `review_queue` (`status = 'pending'`) and are not delivered until approved by `deliverability`/`super_admin` staff; rejected messages are never delivered.
7. Changing threshold values in `platform_settings` takes effect without any code change.
8. Non-deliverability staff (`support`, `finance`, `sales`) and customer users (including `member`) receive `403` on `/admin/v1/send/*`; `GET /api/v1/send/account` maintains strict tenant isolation (Account B never sees Account A's rates).

---

## 2. Review Findings and Relevant BRD / Schema Lesson References

### 2.1 Authoritative Sources Reviewed
- **Instructions & Project Context:** `AGENT/TASK_INSTRUCTIONS.md`, `.agents/skills/start-task/SKILL.md`, `AGENT/project-context/{README,API_ARCHITECTURE,DATABASE_ARCHITECTURE,MODULE_DEPENDENCIES,BACKGROUND_JOBS_AND_EVENTS,NOTIFICATIONS,AUTHENTICATION_AND_SECURITY,KNOWN_LIMITATIONS_AND_RISKS}.md`.
- **BRD v1.8 (`AGENT/foundation/brd_extracted.txt`):**
  - `§11.2`: Send reputation protection table — `trial` (new account, verified email + phone, 100/day verified recipients only), `starter` (verified domain + successful payment, 1,000/day), `trusted` (30 days `< 2%` bounce and `< 0.1%` complaint, 50,000/day), `enterprise` (manual review + contract, custom limit).
  - `FR-DLV-01`: Automatic tier promotion on conditions + manual review override.
  - `FR-DLV-02`: Auto-pause above `5%` bounce or `0.3%` complaint in moving window; warning at `2%` and `0.1%`.
  - `FR-DLV-05`: Pre-send content check — blocklisted links, scam words, executable attachments.
  - `FR-DLV-06`: Review queue in admin panel for first messages of new accounts or suspicious messages.
  - `UC-06`: Send email via API & bounce handling (alternative: over threshold -> paused & notified).
  - `§14.3`: Bounce/complaint warning -> Developer + Owner (Email + Webhook); Sending paused -> Owner (Email + SMS).
  - `§5.2`: Deliverability staff role (`deliverability`) owns send monitoring, pausing/resuming, blocklists, IP pools, review queue; `super_admin` has all rights.
  - `§16`, `§24`, `BR-21`, `FR-ADM-02`: Reputation admin module, DB-backed thresholds/settings, immutable staff audit logging.
  - `§17`: Send API p95 latency target `< 300 ms`; no PII in logs.
- **Schema Lessons (`AGENT/foundation/schema_lessons.txt` lines 4115–4153, 4608–4720, 4928):**
  - `send_accounts`: `tenant_id` PK/FK, `tier`, `daily_limit`, `sending_paused`, `paused_reason`, `tier_since`, `aup_accepted_at`.
  - `send_health_windows`: `id`, `tenant_id`, `window_start`, `window_end` (`> window_start`), `bounce_rate numeric(6,3)` (`0..100`), `complaint_rate numeric(6,3)` (`0..100`), `action ENUM('none','warned','paused')`.
  - `tier_changes`: `id`, `tenant_id`, `from_tier`, `to_tier`, `reason ENUM('auto','manual_review','pause')`, `changed_by` (nullable FK -> `staff_users`), `created_at`.
  - `review_queue`: `id`, `tenant_id`, `message_id` (plain UUID column, UNIQUE, no SQL FK because `send_messages` is partitioned), `flags` (`JSON` array of `'blocklisted_link' | 'scam_words' | 'executable_attachment' | 'new_account'`), `status ENUM('pending','approved','rejected')`, `reviewed_by` (nullable FK -> `staff_users`), `reviewed_at` (nullable `DATETIME(3)`).
  - `platform_settings` example: `send.pause_bounce_rate = 5`.
- **UI & Email Specs (`AGENT/foundation/MailReal-Desktop-Complete.html`):**
  - **Screen `9.10` (Tier & auto-pause):** Shows `"النافذة الحالية · 24 ساعة"` (24-hour moving window), bounce rate vs `5%` pause limit, complaint rate vs `0.3%` pause limit, pause banner explaining `403` rejections until reactivation.
  - **Screen `9.1` (Send overview):** Shows tier, daily limit, sent today, bounce/complaint rates with warn (`2%`/`0.1%`) & pause (`5%`/`0.3%`) thresholds, and `trusted` eligibility progress (`days / 30`).
  - **Screen `11.5` (Admin Reputation & Sending):** Shows review queue with account, reason (explicitly showing `"أول 20 رسالة لحساب جديد"` = first 20 messages of a new account, and `"رابط مختصر في المحتوى"` = shortened link in content), status, and review actions.
  - **Email `12.20` (Send paused email):** `"أوقفنا الإرسال من حسابك"` — states rate exceeded threshold and directs owner to open a support ticket for account review.
- **Prisma & Codebase Reality Findings:**
  1. **Discrepancy vs. prompt note on `/admin/v1`:** The task prompt notes *"the `/admin/v1` router has only `/ping`"*, but on current `main` (`src/apps/api.ts:67–77`), `/admin/v1` already mounts `staffLoginRoutes`, `requireStaff`, `staffManagementRoutes`, `adminMeetingsQualityRoutes`, `adminRefundRoutes`, `adminReconciliationRoutes`, `adminCustomerRoutes`, and `overviewRoutes`. Furthermore, `src/core/auth/permissions.ts:201–207` **already defines** `deliverability` staff permissions: `"deliverability.monitor"`, `"sending.pause"`, `"blocklists.manage"`, `"ip_pools.manage"`, `"review_queue.manage"` (and `super_admin` has all of them). We will reuse `requireStaff` and `requireStaffCan(...)` directly.
  2. **Hardcoded `100000` confirmed:** `src/modules/send/tiers/tier.service.ts:230` currently has `enterprise: limits.enterprise ?? 100000`. This violates Architecture §12 and must be removed.
  3. **`send_events` cardinality vs. rate math (critical codebase finding):** In `src/modules/send/emails/email.repository.ts:843`, `type = 'sent'` is a **message-level** event (1 row per message even when To/Cc/Bcc has 10 recipients), whereas `delivered`, `bounced`, and `complained` in `src/modules/send/events/event.service.ts` are **recipient-level** events (1 row per recipient). Dividing recipient-level `bounced` by message-level `sent` can exceed `100%` (violating `CHECK (bounce_rate <= 100)`) and miscalculate rates on multi-recipient emails. Computing denominator from recipient-level outcomes (`delivered + bounced`) avoids this bug completely.
  4. **Customer webhooks table constraint (`§14.3` vs `§31`):** `webhook_event_dispatches` and `webhook_deliveries` both require `event_id BIGINT NOT NULL` referencing `send_events.id`, and `WEBHOOK_EVENT_TYPES` in `src/modules/send/webhooks/webhook.schemas.ts` only lists the 8 email event types from BRD §31 (`email.sent`..`email.suppressed`). There is no account-level health warning webhook event in §31 or the current webhook schema.
  5. **Workspace owner verification state:** `src/modules/identity/auth/auth.repository.ts:2105,2187` confirms `selectAddress` sets `emailVerifiedAt`, and `otp/verify` sets `phoneVerifiedAt`. Checking the tenant owner's `phoneVerifiedAt` (`403 PHONE_NOT_VERIFIED`) and `emailVerifiedAt` (`403 EMAIL_NOT_VERIFIED`) on `trial` tier in `assertCanSend` aligns cleanly with `POST /v1/emails` (where `ctx.actor.kind === "apiKey"` and there is no `userId`).
  6. **Partitioned `send_messages` & retention/cleanup interaction:** `reconcileSendDelivery` (`send.jobs.ts:632`), `cleanupOrphanSendPayloads` (`send.jobs.ts:1026`), and `runSendLogRetention` (`event.repository.ts:540`) currently treat `status = 'queued'` as eligible for re-enqueueing and terminal statuses as eligible for payload/log deletion. They MUST be review-queue aware so pending-review messages are neither re-enqueued prematurely nor have their payloads deleted while waiting for staff review!
  7. **Existing uncommitted user work detected in Git:** `git status` currently shows `M docs/postman/Mail-Real all team.postman.json` on branch `feat/send-templates-suppressions`. This file will NOT be touched in Stage 1 and must be preserved when creating the approved feature branch before Stage 2.
  8. **Prior prepared migrations & raw-SQL convention:** Recent Send repositories (`email.repository.ts`, `event.repository.ts`, `webhook.repository.ts`) use parameterized `Prisma.sql` raw queries (`$queryRaw` / `$executeRaw`) so TypeScript compiles and unit tests pass even before `prisma generate` is run in the separately approved Pre-PR Verification Gate. We will follow the exact same pattern for `send_health_windows`, `tier_changes`, and `review_queue`.

---

## 3. Confirmed Requirements, Proposed Decisions, and Unresolved Questions

### 3.1 Confirmed Requirements (Fixed by Task, BRD, Schema Lessons & Codebase)
- **Tables & hand-written CHECKs:** Add `send_health_windows`, `tier_changes`, and `review_queue` matching Schema Lessons with MySQL 8.0.16+ hand-written CHECK constraints (`window_end > window_start`, `bounce_rate` & `complaint_rate` in `0..100`, `changed_by` required when `reason = 'manual_review'`, `from_tier <> to_tier` unless `reason = 'pause'`, `review_queue.message_id` `UNIQUE` plain column with no FK to partitioned `send_messages`, `flags` non-empty JSON array). All `staff_users` FKs use `ON DELETE RESTRICT ON UPDATE RESTRICT` (compatible with MySQL CHECK constraints and matching `prisma/README.md`).
- **Threshold settings in `platform_settings`:** Seed `send.pause_bounce_rate = 5`, `send.pause_complaint_rate = 0.3`, `send.warn_bounce_rate = 2`, `send.warn_complaint_rate = 0.1` (fail closed with `500 CONFIGURATION_ERROR` if missing/invalid).
- **Decimal comparison:** Compare bounce/complaint rates using `Prisma.Decimal` (exact decimal arithmetic, never binary float comparison).
- **Atomic auto-pause transaction:** When `bounce_rate > pause_bounce_rate` OR `complaint_rate > pause_complaint_rate` (strictly greater per FR-DLV-02 "above 5% / 0.3%"), execute in ONE DB transaction: lock `send_accounts FOR UPDATE`, set `sending_paused = true` and `paused_reason` (rate + window), insert `tier_changes(from_tier = current, to_tier = current, reason = 'pause', changed_by = NULL)`, insert `send_health_windows(action = 'paused')`, and insert `audit_log` (system actor). Post-commit: `notify()` owner by email (Email `12.20`) AND SMS.
- **Warning (no pause):** At or above `warn_bounce_rate` (`>= 2%`) or `warn_complaint_rate` (`>= 0.1%`) and not exceeding pause thresholds -> insert `send_health_windows(action = 'warned')` without pausing; post-commit `notify()` owner and active developers by email.
- **Trial precondition in `assertCanSend`:** Verify tenant owner has `phoneVerifiedAt != null` (`403 PHONE_NOT_VERIFIED`) and `emailVerifiedAt != null` (`403 EMAIL_NOT_VERIFIED`) when `account.tier === 'trial'`.
- **Automatic upgrades (`FR-DLV-01`, `§11.2`):**
  - `trial -> starter` on `domains.domain_verified` and `billing.payment_succeeded` when tenant has a sendable domain (`isSendable` predicate) AND a succeeded payment (plus maintenance sweep safety net).
  - `starter -> trusted` after 30 days at `starter` with bounces `< 2%` and complaints `< 0.1%` over those 30 days.
  - `enterprise` is never automatic.
  - Each upgrade runs in ONE transaction locking `send_accounts FOR UPDATE`: updates `tier`, `daily_limit` (from `send.tier_daily_limits`), `tier_since = now`, inserts `tier_changes(reason = 'auto', changed_by = NULL)`, and writes `audit_log`. Safe to run twice; never upgrades a paused account.
- **Manual staff actions (`/admin/v1/send/*`, `deliverability` & `super_admin` only, all audited):**
  - Resume paused account, change tier (requiring negotiated `dailyLimit` for `enterprise`), list Send accounts with latest health window & pause state, list/approve/reject `review_queue` items.
  - Remove hardcoded `100000` fallback from `getTierRules()`.
- **Customer visibility:** Extend `GET /api/v1/send/account` with `lastHealthWindow`, `thresholds`, `pausedReason`, and `tierSince`, strictly tenant-scoped.

### 3.2 Unresolved Decisions & Proposed Recommendations (Require User Confirmation Before Stage 2)

| ID | Topic | What is Unclear & Why It Matters | Options | Recommendation |
|---|---|---|---|---|
| **Q1** | **Health Window Size, Schedule, Rate Formula & Minimum Volume** | The prompt explicitly marks window size, rate formula, and minimum message count as decisions. Incorrect denominator math can exceed `100%` on multi-recipient emails, and omitting a minimum volume causes 1 bounce out of 1 email (`100%`) to pause a brand-new account. | **Window & schedule:** (A) 24h moving window (matches Screen `9.10`: `"النافذة الحالية · 24 ساعة"`), scheduled every 15 min (`*/15 * * * *`) aligned to 15-min UTC boundaries, window hours configurable via `send.health_window_hours = 24`. (B) 24h window scheduled hourly (`0 * * * *`).<br>**Rate formula:** (A) Recipient-level denominator `total = delivered + bounced` (from `send_events` joined to `send_messages.tenant_id`): `bounce_rate = (hard_bounces / total) * 100` (or all bounces `hard + soft`), `complaint_rate = (complaints / Math.max(delivered, total)) * 100` -> `complaints / total * 100` (guaranteed `0..100`!). (B) `bounce_rate = all_bounces / (delivered + bounced) * 100`, `complaint_rate = complaints / delivered * 100` (clamped at `100` when `delivered = 0`).<br>**Bounce type scope:** (A) All bounces (`hard` + `soft`) vs (B) Hard bounces only (`bounce_type = 'hard'`).<br>**Minimum volume:** (A) `send.health_min_messages = 50` (configurable in `platform_settings`; below minimum -> record `action = 'none'`, skip warn/pause). (B) `100` messages. (C) `20` messages. | **Window:** 24h (`send.health_window_hours = 24`), hourly schedule (`0 * * * *`) aligned to top-of-hour UTC (`UNIQUE (tenant_id, window_start, window_end)` prevents duplicates on re-run).<br>**Formula:** Recipient-level `denominator = delivered + bounced`; `bounce_rate = (all_bounces * 100) / denominator` (or confirm if hard-only preferred); `complaint_rate = (complaints * 100) / denominator` (always `0..100` with `Decimal` precision `6,3`).<br>**Min volume:** `send.health_min_messages = 50` in `platform_settings` (configurable without code changes). |
| **Q2** | **§14.3 Warning Webhook Event Name** | BRD §14.3 mentions `Email + Webhook` for bounce/complaint warnings, but BRD §31 has no event name for it, `WEBHOOK_EVENT_TYPES` only has the 8 `email.*` events, and `webhook_event_dispatches.event_id` is `BIGINT NOT NULL` (tied to `send_events.id`). | **(A) Defer customer HTTP webhook, emit internal outbox event now:** Send warning email via `notify()` + emit internal outbox event `send.health_warning` (ready for future account-level webhooks) without altering the `webhook_event_dispatches` schema.<br>**(B) Add account-level customer webhook now:** Add `"account.health_warning"` to `WEBHOOK_EVENT_TYPES` and alter `webhook_event_dispatches` / `webhook_deliveries` to make `event_id` nullable and add a generic `account_event_ref` / `health_window_id`. | **Option A** — avoids modifying the just-shipped `webhook_event_dispatches` / `webhook_deliveries` schema and inventing an unapproved §31 public webhook event name, while delivering the §14.3 warning email and emitting `send.health_warning` on the outbox. |
| **Q3** | **Warning Notification Cooldown / Deduplication** | A moving 24h window evaluated hourly would fire 24 consecutive warning emails to every owner & developer while bounce rate stays at `2.3%`. | **(A) Deduplicate per UTC day (24h cooldown):** Still write the `send_health_windows(action='warned')` row each window, but pass `dedupeKey = "send-health-warn:<tenantId>:<YYYY-MM-DD>:<userId>"` to `notify()` so each recipient receives at most 1 warning email per 24h day.<br>**(B) Notify on every `warned` window** (deduped only per `(window_start, window_end)`). | **Option A** — prevents alert fatigue while keeping full window history in `send_health_windows` and preserving idempotency on job retries. |
| **Q4** | **Content Check Execution Point & Lists + New-Account Rule** | The prompt notes lists and the new-account rule are a decision and requires DNS lookups to run in the worker (`§17 < 300 ms`). | **Execution point:** **(A) Unified in delivery worker (`processSendDeliveryJob`):** Run all 4 checks (`executable_attachment`, `scam_words`, `blocklisted_link` [static + DNS URIBL], `new_account`) in the worker right after loading payload and before `MailServer.submit`. Keeps `POST /v1/emails` `< 300ms` and collects all flags (including DNS) into one `review_queue` row.<br>**(B) Hybrid:** Run fast local checks (`executable_attachment`, `scam_words`, static `blocklisted_link`, `new_account`) synchronously during `POST /v1/emails` (creating `review_queue(pending)` immediately and skipping enqueue), and run DNS URIBL checks in the worker.<br>**Lists (stored in `platform_settings`):**<br>- `send.content_executable_extensions`: `[".exe",".bat",".cmd",".com",".scr",".pif",".msi",".vbs",".vbe",".js",".jse",".ps1",".sh",".dll",".jar",".apk",".dmg",".app",".hta",".cpl"]` + dangerous MIME types + MZ/ELF magic bytes.<br>- `send.content_scam_words`: curated Arabic + English phishing/scam phrases.<br>- `send.content_blocklisted_domains`: known abusive/URL-shortener domains (matching Screen `11.5`: `"رابط مختصر في المحتوى"`, e.g. `bit.ly`, `tinyurl.com`, `t.co`, `goo.gl`, `ow.ly`, `is.gd`, `cutt.ly`) + optional `send.uribl_zones` (default `[]`, e.g. `["dbl.spamhaus.org"]`, resolved via `DnsResolver.resolveA` in worker).<br>**New-account rule:** `send.new_account_review_count = 20` (matches Screen `11.5`: `"أول 20 رسالة لحساب جديد"`). Flag any message when the tenant has `< 20` previously approved/sent messages (applies to new accounts until 20 messages are approved/sent, or only while `tier === 'trial'`?). | **Execution point: Option A (Unified in worker)** for single-source-of-truth flag collection and untouched `POST /v1/emails` latency/contracts — OR confirm **Option B (Hybrid)** if callers/tests expect `review_queue` rows to exist immediately after `POST /v1/emails` returns without invoking the worker.<br>**Lists:** Seed all 4 configurable lists in `platform_settings` (with `send.uribl_zones = []` by default, fixture-tested via `DnsResolver`).<br>**New-account rule:** First `20` messages (`send.new_account_review_count = 20`) until the tenant has `>= 20` messages sent/approved (regardless of tier, so paying 1 invoice doesn't bypass new-account review). |
| **Q5** | **`send_messages.status` When Pending Review vs. Rejected** | `SendMessageStatus` currently has `queued, sending, sent, delivered, delivery_delayed, bounced, complained, suppressed, failed, cancelled`. The prompt asks us to recommend the `send_messages` status on rejection. | **(A) Reuse existing enum (zero partitioned-table `ALTER`):** Keep `send_messages.status = 'queued'` while `review_queue.status = 'pending'` (worker & reconciler exclude unapproved review items), and set `send_messages.status = 'failed'` when staff rejects (plus delete payload so it can never be sent).<br>**(B) Append `'rejected'` (and optionally `'pending_review'`) to `SendMessageStatus` ENUM:** MySQL 8 `ALGORITHM=INSTANT` append at end of ENUM; explicitly surfaces `'rejected'` (and/or `'pending_review'`) on `send_messages` and logs. | **Option A** (`queued` while pending, `failed` on reject) — avoids altering the partitioned `send_messages` table, avoids changing existing customer-facing `GET /v1/emails/:id` status enum contracts, and keeps rejection reasons internal to staff/review queue (preventing spammers from probing exact content rules). If you want an explicit `'rejected'` status in `SendMessageStatus`, confirm **Option B**. |
| **Q6** | **`trial -> starter` Payment Qualification & `starter -> trusted` Minimum Traffic** | Two subtle business-rule edges on automatic upgrades (§11.2): (1) Does *any* succeeded tenant payment qualify for `trial -> starter`, or only a Send-product invoice payment? (2) Can a `starter` account with 0 messages sent over 30 days auto-upgrade to `trusted` (50,000/day)? | **Payment:** (A) Any `payments.status = 'succeeded'` row for the tenant (matches BRD §11.2 `"دومين موثّق + دفع ناجح"`). (B) Only a payment for a `send` subscription invoice.<br>**Trusted min traffic:** (A) Require at least `send.trusted_upgrade_min_messages` (default `100` delivered/bounced outcomes over the 30 days, configurable in `platform_settings`) AND zero `paused` windows in the 30 days AND 30-day aggregate bounce `< 2%` and complaint `< 0.1%`. (B) Allow upgrade even with 0 traffic as long as 30 days elapsed with no violations. | **Payment: Option A** (any succeeded payment on the tenant, since Workspace + Send share one tenant and `payments.status = 'succeeded'` proves a verified paying customer).<br>**Trusted min traffic: Option A** (`send.trusted_upgrade_min_messages = 100`, configurable in `platform_settings`, plus zero `paused` windows in the 30-day period) so dormant accounts cannot jump to 50,000/day without building actual reputation. |
| **Q7** | **Staff Manual Enterprise `daily_limit` Update on Already-Enterprise Account** | `tier_changes` has `CHECK (reason = 'pause' OR from_tier <> to_tier)`. If staff calls `PATCH /admin/v1/send/accounts/:tenantId/tier` for an account already on `enterprise` just to adjust its contracted `dailyLimit`, inserting `tier_changes(enterprise -> enterprise, manual_review)` would violate the CHECK constraint. | **(A)** On `PATCH /admin/v1/send/accounts/:tenantId/tier`: if `tier === current.tier` and `tier !== 'enterprise'`, return `409 TIER_UNCHANGED`; if `tier === 'enterprise' && current.tier === 'enterprise'` and `dailyLimit !== current.dailyLimit`, update `send_accounts.daily_limit` + write `audit_log` (`staff.send_daily_limit_changed`) WITHOUT inserting a violating `tier_changes` row.<br>**(B)** Always require `tier !== current.tier` (`409 TIER_UNCHANGED`) and add a separate `PATCH /admin/v1/send/accounts/:tenantId/limit` endpoint for Enterprise limit revisions. | **Option A** — cleaner UX on one staff action while strictly honoring the DB `CHECK (reason = 'pause' OR from_tier <> to_tier)` constraint and auditing every change. |

---

## 4. Existing Functionality and Components to Reuse

| Capability | Existing File / Symbol | How We Reuse It |
|---|---|---|
| Staff authentication & RBAC | `src/core/auth/staff-auth.ts` (`requireStaff`, `requireStaffCan`) & `src/core/auth/permissions.ts` (`deliverability.monitor`, `sending.pause`, `review_queue.manage`) | Guard every `/admin/v1/send/*` route without creating duplicate middleware or permissions. |
| Platform settings | `src/modules/platform/index.ts` (`getSetting`, `clearSettingsCache`) | Read `send.pause_bounce_rate`, `send.pause_complaint_rate`, `send.warn_bounce_rate`, `send.warn_complaint_rate`, `send.tier_daily_limits`, and health/content/review settings. |
| Notifications | `src/modules/platform/index.ts` (`notify`) | Post-commit email & SMS notifications with cross-channel SHA-256 `dedupeKey` idempotency. |
| Immutable audit logging | `src/modules/identity/index.ts` (`auditService.record`) | Transactional audit entries for both `kind: "system"` (auto-pause, auto-upgrade) and `kind: "staff"` (resume, manual pause, manual tier change, review approve/reject). |
| Identity user lookups | `src/modules/identity/index.ts` (`findTenantOwnerUser`, `findActiveTenantUsersByRoles`) + additive owner verification helper | Fetch owner (for Email `12.20` + SMS on pause, and email+phone verification on trial) and active developers + owner (for warning email). |
| Domain sendability | `src/modules/domains/index.ts` (`isDomainSendableForTenant`, `evaluateSendable`) | Add `hasSendableDomainForTenant(tenantId)` reusing `evaluateSendable` for `trial -> starter`. |
| Billing payment check | `src/modules/billing/index.ts` (`paymentRepository`) | Add `hasSucceededPaymentForTenant(tenantId)` on `PaymentRepository` for `trial -> starter`. |
| DNS resolver | `src/integrations/dns/index.ts` (`dnsResolver`, `PublicDnsResolver`, `FixtureDnsResolver`) | Extend `DnsResolver` with `resolveA(host)` for worker-only URIBL/DNSBL checks with fixture support in tests. |
| Maintenance schedules & single-runner locks | `src/core/queue/schedules.ts`, `src/modules/send/send.jobs.ts` (`withSendSystemLock`), `src/apps/worker.ts` | Register new `maintenance` queue schedules and run single-runner jobs with `system_locks` `FOR UPDATE NOWAIT`. |
| Event bus & outbox | `src/core/events/event-bus.ts`, `src/core/events/events.ts`, `src/core/events/outbox.ts`, `src/modules/send/send.events.ts` | Subscribe to `domains.domain_verified` & `billing.payment_succeeded`; optionally emit `send.health_warning` / `send.sending_paused`. |
| Send delivery & storage | `src/modules/send/emails/email.repository.ts`, `email-payload.store.ts`, `send.jobs.ts` | Integrate content check & review queue gate into `processSendDeliveryJob`, `reconcileSendDelivery`, `cleanupOrphanSendPayloads`, and `runSendLogRetention`. |
| Bilingual error catalog | `src/core/errors/{error-codes,messages.en,messages.ar}.ts` | Add `PHONE_NOT_VERIFIED`, `SENDING_NOT_PAUSED`, `SENDING_ALREADY_PAUSED`, `TIER_UNCHANGED`, `REVIEW_ITEM_NOT_FOUND`, `REVIEW_ITEM_ALREADY_DECIDED`. |

---

## 5. Files / Modules to Create or Modify and Their Responsibilities

### 5.1 New Files
- `prisma/migrations/<timestamp>_send_health_tier_changes_review_queue/migration.sql` — Additive MySQL 8.0.16+ migration creating `send_health_windows`, `tier_changes`, and `review_queue` with all hand-written CHECK constraints, indexes, and FKs (prepared only; NOT applied in Stage 2).
- `src/modules/send/tiers/health.repository.ts` — Parameterized raw-SQL (`Prisma.sql`) repository for `send_health_windows`, `tier_changes`, `send_events` window aggregation (joined with `send_messages.tenant_id`), and `send_accounts` locked updates (`FOR UPDATE`) + cursor-paginated admin Send account listing.
- `src/modules/send/tiers/health.service.ts` — Moving-window rate computation (`Prisma.Decimal`), threshold loading from `platform_settings`, atomic auto-pause transaction + post-commit owner email (`12.20`) & SMS, warning window + post-commit owner & developer email, automatic tier upgrades (`trial -> starter`, `starter -> trusted`), manual tier change & resume/pause staff operations.
- `src/modules/send/tiers/content-check.service.ts` — Pre-delivery content scanner (`executable_attachment`, `scam_words`, `blocklisted_link` [static domains + worker `DnsResolver.resolveA` URIBL], `new_account`), reading lists & thresholds from `platform_settings`.
- `src/modules/send/tiers/review-queue.repository.ts` — Parameterized raw-SQL (`Prisma.sql`) repository for `review_queue` (`insertPending`, `findByMessageId`, `listForAdmin` joined with `send_messages` & `tenants` for account/sender/subject/flags, `lockForDecision`, `approveInTx`, `rejectInTx`, `countApprovedOrSentForTenant`).
- `src/modules/send/tiers/review-queue.service.ts` — Orchestrates flagging messages into `review_queue`, staff list/approve/reject workflows with transactional `audit_log`, post-commit BullMQ re-enqueue on approve, and post-commit `ObjectStorage` payload deletion + job removal on reject.
- `src/modules/send/tiers/admin-send.schemas.ts` — Strict Zod schemas for all `/admin/v1/send/*` route params, queries, and bodies.
- `src/modules/send/tiers/admin-send.controller.ts` — Thin Express controllers delegating to `healthService` and `reviewQueueService`.
- `src/modules/send/tiers/admin-send.routes.ts` — Express router mounted at `/admin/v1/send` with explicit `requireStaff`, `requireStaffCan(...)`, and `validate(...)`.
- **Unit & Route Tests:**
  - `src/modules/send/tiers/health.service.test.ts`
  - `src/modules/send/tiers/content-check.service.test.ts`
  - `src/modules/send/tiers/review-queue.service.test.ts`
  - `src/modules/send/tiers/admin-send.routes.test.ts`

### 5.2 Modified Files
- `prisma/schema/send.prisma` — Add enums `SendHealthAction`, `TierChangeReason`, `ReviewQueueStatus` and models `SendHealthWindow`, `TierChange`, `ReviewQueue`.
- `prisma/schema/identity.prisma` — Add back-relations on `Tenant` (`sendHealthWindows`, `tierChanges`, `reviewQueueItems`) and `StaffUser` (`tierChanges`, `reviewedQueueItems`).
- `prisma/README.md` — Document the new migration's hand-written CHECK constraints and plain `review_queue.message_id` (partitioning compatibility).
- `prisma/seed/platform.seed.ts` — Seed the 4 threshold settings (`send.pause_bounce_rate`, `send.pause_complaint_rate`, `send.warn_bounce_rate`, `send.warn_complaint_rate`), health/upgrade/content-check settings, and bilingual notification templates (`send.health_warning` email; `send.sending_paused` email `12.20` + sms).
- `src/modules/send/tiers/tier.service.ts` — Remove hardcoded `100000` in `getTierRules()`; add trial owner verified-phone (`403 PHONE_NOT_VERIFIED`) & verified-email (`403 EMAIL_NOT_VERIFIED`) checks in `assertCanSend()`; extend `getAccount()` with `lastHealthWindow` and `thresholds`.
- `src/modules/send/tiers/tier.repository.ts` — Add `getTenantOwnerVerification(tenantId)` (or delegate via `identity/index.ts` public helper) and `tierSince` update field on `UpdateSendAccountData`.
- `src/modules/send/send.jobs.ts` — Add `runSendHealthEvaluation` (`send-health-check`) and `runSendTierUpgrades` (`send-tier-upgrades`) single-runner maintenance jobs; integrate content check + review queue gate in `processSendDeliveryJob`; make `reconcileSendDelivery` and `cleanupOrphanSendPayloads` skip `review_queue` pending messages.
- `src/modules/send/emails/email.repository.ts` — Update `findQueuedMessagesForReconcile` to exclude messages with `review_queue.status IN ('pending', 'rejected')` (and optionally helper to mark rejected message failed).
- `src/modules/send/events/event.repository.ts` — Update `deleteExpiredBatch` in retention so pending `review_queue` messages are never purged, and clean up associated `review_queue` rows before deleting expired `send_messages`.
- `src/modules/send/send.events.ts` — Subscribe to `domains.domain_verified` and `billing.payment_succeeded` to trigger idempotent `trial -> starter` check.
- `src/modules/send/index.ts` — Export new services, job processors, job name constants, and `adminSendRoutes`.
- `src/apps/api.ts` — Mount `staffRouter.use("/send", adminSendRoutes)`.
- `src/apps/worker.ts` — Dispatch `SEND_HEALTH_CHECK_JOB` and `SEND_TIER_UPGRADE_JOB` on `QUEUE_NAMES.MAINTENANCE`.
- `src/core/queue/schedules.ts` — Register `send-health-check` and `send-tier-upgrades` repeatable schedules on `maintenance`.
- `src/core/events/events.ts` — Add `"send.health_warning"` and `"send.sending_paused"` (if confirmed in Q2) domain event types.
- `src/core/errors/{error-codes,messages.en,messages.ar}.ts` — Add new bilingual error codes/messages (`PHONE_NOT_VERIFIED`, `SENDING_NOT_PAUSED`, `SENDING_ALREADY_PAUSED`, `TIER_UNCHANGED`, `REVIEW_ITEM_NOT_FOUND`, `REVIEW_ITEM_ALREADY_DECIDED`).
- `src/modules/identity/identity.public.ts` — Add `findTenantOwnerVerification(tenantId)` (returns `{ id, email, emailVerifiedAt, phone, phoneVerifiedAt, locale } | null`) and `findTenantNamesByIds(tenantIds)` (batch tenant name/status hydration for `/admin/v1/send/*` without cross-module joins).
- `src/modules/domains/domains/domains.public.ts` — Add `hasSendableDomainForTenant(tenantId)`.
- `src/modules/billing/payments/payment.repository.ts` — Add `hasSucceededPaymentForTenant(tenantId)`.
- `src/integrations/dns/{dns-resolver.interface,public.resolver,fixture.resolver}.ts` — Add `resolveA(host)` for worker-only URIBL lookups.

---

## 6. Integrations and Dependencies

### 6.1 Module Boundary & Acyclicity Verification (`npm run check:circular` = 0)
Direction of imports (all strictly downward per Architecture §5):
- `send` -> `platform` (`getSetting`, `notify`) — already exists.
- `send` -> `identity` (`auditService`, `findTenantOwnerUser`, `findActiveTenantUsersByRoles`, `findTenantOwnerVerification`, `findTenantNamesByIds`) — already exists.
- `send` -> `domains` (`hasSendableDomainForTenant`, `isDomainSendableForTenant`) — already exists.
- `send` -> `billing` (`paymentRepository.hasSucceededPaymentForTenant`) — already exists (`event.service.ts` imports `billing/index.ts`).
- `send` -> `integrations/dns` (`dnsResolver.resolveA`) — leaf integration, zero cycle.
- `apps/api.ts` -> `send/index.ts` (`adminSendRoutes`).
- `apps/worker.ts` -> `send/index.ts` (`runSendHealthEvaluation`, `runSendTierUpgrades`).
- **Zero cross-module imports from lower modules back into `send`:** `domains` and `billing` notify `send` strictly through outbox domain events (`domains.domain_verified`, `billing.payment_succeeded`).

---

## 7. Database and Prisma Schema Changes

*(Prepared in Stage 2 ONLY after explicit Stage 1 approval. Neither `prisma migrate deploy`, `prisma migrate dev`, `prisma generate`, nor `npm run db:seed` will be run during Stage 1 or Stage 2.)*

### 7.1 New Models in `prisma/schema/send.prisma`
1. **`SendHealthWindow` (`@@map("send_health_windows")`)**:
   - `id String @id @default(uuid()) @db.Char(36)`
   - `tenantId String @map("tenant_id") @db.Char(36)` -> FK `tenants(id)` `ON DELETE CASCADE`
   - `windowStart DateTime @map("window_start") @db.DateTime(3)`
   - `windowEnd DateTime @map("window_end") @db.DateTime(3)`
   - `bounceRate Decimal @map("bounce_rate") @db.Decimal(6, 3)`
   - `complaintRate Decimal @map("complaint_rate") @db.Decimal(6, 3)`
   - `action SendHealthAction` (`none | warned | paused`)
   - Indexes:
     - `@@unique([tenantId, windowStart, windowEnd], map: "send_health_windows_tenant_window_uq")`
     - `@@index([tenantId, windowEnd, id], map: "send_health_windows_tenant_window_end_idx")`
   - Hand-written CHECKs in migration SQL:
     - `CONSTRAINT send_health_windows_window_order_chk CHECK (window_end > window_start)`
     - `CONSTRAINT send_health_windows_bounce_rate_chk CHECK (bounce_rate >= 0 AND bounce_rate <= 100)`
     - `CONSTRAINT send_health_windows_complaint_rate_chk CHECK (complaint_rate >= 0 AND complaint_rate <= 100)`

2. **`TierChange` (`@@map("tier_changes")`, append-only)**:
   - `id String @id @default(uuid()) @db.Char(36)`
   - `tenantId String @map("tenant_id") @db.Char(36)` -> FK `tenants(id)` `ON DELETE CASCADE`
   - `fromTier SendTier @map("from_tier")`
   - `toTier SendTier @map("to_tier")`
   - `reason TierChangeReason` (`auto | manual_review | pause`)
   - `changedBy String? @map("changed_by") @db.Char(36)` -> FK `staff_users(id)` `ON DELETE RESTRICT ON UPDATE RESTRICT`
   - `createdAt DateTime @default(now()) @map("created_at") @db.DateTime(3)`
   - Indexes:
     - `@@index([tenantId, createdAt, id], map: "tier_changes_tenant_created_idx")`
     - `@@index([changedBy], map: "tier_changes_changed_by_idx")`
   - Hand-written CHECKs in migration SQL:
     - `CONSTRAINT tier_changes_changed_by_manual_chk CHECK (reason <> 'manual_review' OR changed_by IS NOT NULL)`
     - `CONSTRAINT tier_changes_tier_diff_chk CHECK (reason = 'pause' OR from_tier <> to_tier)`

3. **`ReviewQueue` (`@@map("review_queue")`)**:
   - `id String @id @default(uuid()) @db.Char(36)`
   - `tenantId String @map("tenant_id") @db.Char(36)` -> FK `tenants(id)` `ON DELETE CASCADE`
   - `messageId String @unique(map: "review_queue_message_id_uq") @map("message_id") @db.Char(36)` *(plain column, ZERO SQL FK because `send_messages` is partitioned)*
   - `flags Json` *(non-empty array of `'blocklisted_link' | 'scam_words' | 'executable_attachment' | 'new_account'`)*
   - `status ReviewQueueStatus @default(pending)` (`pending | approved | rejected`)
   - `reviewedBy String? @map("reviewed_by") @db.Char(36)` -> FK `staff_users(id)` `ON DELETE RESTRICT ON UPDATE RESTRICT`
   - `reviewedAt DateTime? @map("reviewed_at") @db.DateTime(3)`
   - Indexes:
     - `@@index([status, tenantId, id], map: "review_queue_status_tenant_idx")`
     - `@@index([tenantId, status, id], map: "review_queue_tenant_status_idx")`
     - `@@index([reviewedBy], map: "review_queue_reviewed_by_idx")`
   - Hand-written CHECKs in migration SQL:
     - `CONSTRAINT review_queue_flags_non_empty_chk CHECK (JSON_TYPE(flags) = 'ARRAY' AND JSON_LENGTH(flags) > 0)`
     - `CONSTRAINT review_queue_reviewed_pair_chk CHECK ((status = 'pending' AND reviewed_by IS NULL AND reviewed_at IS NULL) OR (status IN ('approved', 'rejected') AND reviewed_by IS NOT NULL AND reviewed_at IS NOT NULL))`

### 7.2 Performance Index on `send_events`
To avoid full-table scans on `send_events` when aggregating moving 24-hour and 30-day windows by `occurred_at`, add an additive index in the same migration:
- `INDEX send_events_occurred_at_type_msg_idx (occurred_at, type, message_id)` on `send_events` (covering index for time-range event aggregation).

### 7.3 Tenant Scope Registration
All 3 new tables (`send_health_windows`, `tier_changes`, `review_queue`) have `tenant_id`, so none of them are added to `PLATFORM_GLOBAL_MODELS`. Customer queries filter strictly by `tenant_id`; staff queries on `/admin/v1/send/*` intentionally use the unscoped admin repository gated by `requireStaff` + `requireStaffCan(...)`.

---

## 8. API Endpoints and Validation Changes

### 8.1 Modified Customer Endpoint
- **`GET /api/v1/send/account`** (`requireAuth`, `requireStatus("full")`, `requireRole("owner", "developer")`):
  - Preserves all existing response fields (`tenantId`, `tier`, `dailyLimit`, `sendingPaused`, `pausedReason`, `tierSince`, `aupAcceptedAt`, `currentDailyUsage`, `aupVersion`).
  - Adds:
    - `lastHealthWindow`: `{ windowStart, windowEnd, bounceRate, complaintRate, action } | null` (from tenant's latest `send_health_windows` row).
    - `thresholds`: `{ warnBounceRate, pauseBounceRate, warnComplaintRate, pauseComplaintRate }` (live from `platform_settings`).

### 8.2 New Staff Endpoints (`/admin/v1/send/*`)
All mounted on `staffRouter` under `/send` in `src/apps/api.ts`, each explicitly declaring `requireStaff` + `requireStaffCan(...)` + `validate(...)`, following the `/admin/v1` response envelope `{ success: true, data, pagination? }`:

| Method | Full Mounted Path | Staff Permission (`deliverability` + `super_admin`) | Validation (`.strict()`) | Purpose & Audit Action |
|---|---|---|---|---|
| `GET` | `/admin/v1/send/accounts` | `deliverability.monitor` | Query: `tier?`, `sendingPaused?` (`"true"\|"false"`), `q?`, `limit` (`1..100`, default `20`), `cursor?` | Screen `11.5`: list Send accounts with tenant name/status, pause state, `tierSince`, and latest `send_health_windows` rates. |
| `GET` | `/admin/v1/send/accounts/:tenantId` | `deliverability.monitor` | Params: `{ tenantId: uuid }` | Single Send account details + recent health windows (last 10) + recent tier changes (last 20). |
| `POST` | `/admin/v1/send/accounts/:tenantId/resume` | `sending.pause` | Params: `{ tenantId: uuid }`; Body: `{ reason: string (1..1000) }` | Clear `sending_paused = false`, `paused_reason = null`. Audit: `staff.send_resumed`. |
| `POST` | `/admin/v1/send/accounts/:tenantId/pause` | `sending.pause` | Params: `{ tenantId: uuid }`; Body: `{ reason: string (1..1000) }` | Manually pause sending, insert `tier_changes(reason='pause', changed_by=staffId)`. Audit: `staff.send_paused`. |
| `PATCH` | `/admin/v1/send/accounts/:tenantId/tier` | `sending.pause` | Params: `{ tenantId: uuid }`; Body: `{ tier, dailyLimit?, reason (1..1000) }` | Manual tier change (`dailyLimit` required positive int when `tier = 'enterprise'`, forbidden/omitted for non-enterprise). Inserts `tier_changes(reason='manual_review', changed_by=staffId)`. Audit: `staff.send_tier_changed`. |
| `GET` | `/admin/v1/send/review-queue` | `review_queue.manage` | Query: `status?` (`pending\|approved\|rejected`, default `pending`), `tenantId?`, `limit` (`1..100`, default `20`), `cursor?` | List review queue items with tenant name, sender (`fromAddress`), recipients, `subject`, `flags`, `status`, `reviewedBy`, `reviewedAt`, `messageCreatedAt`. |
| `POST` | `/admin/v1/send/review-queue/:id/approve` | `review_queue.manage` | Params: `{ id: uuid }`; Body (optional): `{ note?: string (1..1000) }` | Mark `approved`, set `reviewed_by` + `reviewed_at`, audit `staff.send_review_approved`, post-commit enqueue `deliver-email`. |
| `POST` | `/admin/v1/send/review-queue/:id/reject` | `review_queue.manage` | Params: `{ id: uuid }`; Body (optional): `{ reason?: string (1..1000) }` | Mark `rejected`, set `reviewed_by` + `reviewed_at`, transition `send_messages` to `failed` (or `rejected` per Q5), audit `staff.send_review_rejected`, post-commit delete encrypted payload & remove any queued job. |

---

## 9. Authentication, Authorization, Security, and Tenant Isolation

- **Customer routes:** `GET /api/v1/send/account` derives `tenantId` strictly from authenticated `req.ctx.actor.tenantId`, requires `owner` or `developer` (`member` -> `403 INSUFFICIENT_ROLE`), and scopes `send_health_windows` lookup by `WHERE tenant_id = ?`. Account B can never observe Account A's health rates or pause reason.
- **Public Send API (`POST /v1/emails`, `POST /v1/emails/batch`):** `assertCanSend` continues rejecting paused accounts with `403 SENDING_PAUSED` and additionally enforces trial verified phone (`403 PHONE_NOT_VERIFIED`) and verified email (`403 EMAIL_NOT_VERIFIED`) on the tenant owner.
- **Staff routes (`/admin/v1/send/*`):**
  - `requireStaff` rejects unauthenticated requests (`401`) and customer JWTs (`403`), checks `staff_users.status != 'disabled'`, and enforces `STAFF_PASSWORD_CHANGE_REQUIRED` (`403`).
  - `requireStaffCan(...)` restricts every route strictly to `deliverability` and `super_admin`; `support`, `finance`, and `sales` receive `403 FORBIDDEN`.
  - Every state-changing staff action records an immutable `audit_log` row (`actorStaffId`, `tenantId`, `action`, `targetType`, `targetId`, `before`, `after`) inside the same DB transaction (`BR-21`, `FR-ADM-02`).
- **PII & Content Privacy:** Review queue list returns account, sender, subject, and flag codes — never raw email body/attachments or decrypted payloads in logs or audit rows. Audit `after` records metadata/flags/reasons only.

---

## 10. Concurrency Risks, Invariants, Locking, Constraints, and Retry Strategy

| Shared Resource & Invariant | Race Condition | Row Locks & Lock Order | DB Constraints | Idempotency & Retry Safety |
|---|---|---|---|---|
| `send_accounts` pause/resume/tier state (`tier`, `daily_limit`, `sending_paused`, `tier_since`) | Simultaneous health auto-pause, staff resume, staff manual tier change, and auto-upgrade could overwrite each other or double-insert `tier_changes`. | Single row lock `SELECT ... FROM send_accounts WHERE tenant_id = ? FOR UPDATE` inside `db.$transaction` before reading/validating/mutating `send_accounts` and inserting `tier_changes` / `send_health_windows` / `audit_log`. | `send_accounts` PK `(tenant_id)`; `tier_changes` CHECKs (`changed_by` on `manual_review`, `from_tier <> to_tier` except `pause`). | Auto-pause checks `sending_paused` under lock: if already paused for the same window, no duplicate `tier_changes` or duplicate notifications. Auto-upgrades re-check `tier === 'trial'` / `'starter'` & `!sending_paused` under lock: second run is a no-op. |
| `send_health_windows` per-window uniqueness | Overlapping cron ticks or manual re-runs computing the same window could insert duplicate rows and double-notify. | Single-runner `withSendSystemLock("send_health_check", ...)` (`system_locks` `FOR UPDATE NOWAIT`) + per-tenant `send_accounts FOR UPDATE` when mutating state. | `UNIQUE (tenant_id, window_start, window_end)`, `CHECK (window_end > window_start)`, `CHECK (bounce_rate BETWEEN 0 AND 100)`, `CHECK (complaint_rate BETWEEN 0 AND 100)`. | Aligned window boundaries + `UNIQUE` key + `P2002` handling makes running the job twice completely idempotent; `notify()` `dedupeKey` prevents duplicate email/SMS on retry. |
| `review_queue` single decision per message | Two staff members clicking Approve and Reject simultaneously, or delivery worker running concurrently with staff rejection. | Lock `review_queue` row (`SELECT ... FROM review_queue WHERE id = ? FOR UPDATE`) -> then `send_messages` row (if rejecting) in consistent order (`review_queue` -> `send_messages`, never reversed). | `UNIQUE (message_id)`, `CHECK (flags non-empty)`, `CHECK (reviewed_by/reviewed_at required iff approved/rejected)`. | Conditional check `status === 'pending'` under lock: loser gets `409 REVIEW_ITEM_ALREADY_DECIDED`. On reject, `send_messages` conditional update + post-commit payload delete ensures a racing worker cannot submit a rejected message (worker also re-checks `review_queue` before `MailServer.submit`). |
| Content check insertion in worker | Worker crashes right after inserting `review_queue(pending)` and before releasing `send_messages` claim. | `review_queue` insert (`INSERT IGNORE` / catch `P2002` on `message_id`) + `send_messages` release (`status = 'queued', claim_token = NULL, claimed_until = NULL`) executed in **ONE** transaction. | `UNIQUE (message_id)` on `review_queue`. | If a retry/reconciler ever picks up the message again, `processSendDeliveryJob` checks `review_queue` FIRST: `pending` -> release claim & exit without submitting; `rejected` -> finalize failed & delete payload; `approved` -> skip content check & submit! |

*(Note: InnoDB Mail lock ordering `L1..L8` is unaffected because Send tables do not participate in Mail mailbox/domain-routing transactions.)*

---

## 11. Error Handling, Logging, and Background-Job Behavior

### 11.1 New Bilingual Error Codes (`ar` + `en`)
- `PHONE_NOT_VERIFIED` (`403`) — Trial Send account requires a verified owner phone number.
- `SENDING_NOT_PAUSED` (`409`) — Staff attempted to resume an account that is not currently paused.
- `SENDING_ALREADY_PAUSED` (`409`) — Staff attempted to manually pause an account that is already paused.
- `TIER_UNCHANGED` (`409`) — Manual tier change targeted the account's current tier (for non-enterprise).
- `REVIEW_ITEM_NOT_FOUND` (`404`) — Unknown review queue ID.
- `REVIEW_ITEM_ALREADY_DECIDED` (`409`) — Review queue item was already approved or rejected.

### 11.2 Background Jobs & Schedules
1. **`send-health-check`** (`QUEUE_NAMES.MAINTENANCE`, `0 * * * *` hourly [or `*/15 * * * *` per Q1]):
   - Guarded by `withSendSystemLock("send_health_check", ...)`.
   - Cursor-pages `send_accounts` (batch 100); skips accounts with zero traffic in `[windowStart, windowEnd]`.
   - Computes exact `Decimal` bounce & complaint rates from `send_events` joined with `send_messages`.
   - Evaluates against `platform_settings` thresholds; persists `send_health_windows` (and on pause: updates `send_accounts`, inserts `tier_changes`, writes `audit_log` atomically).
   - Post-commit dispatches `notify()` (catching/logging per-recipient failures so one notification failure never aborts remaining tenants).
2. **`send-tier-upgrades`** (`QUEUE_NAMES.MAINTENANCE`, `15 * * * *` hourly at `:15`):
   - Guarded by `withSendSystemLock("send_tier_upgrades", ...)`.
   - Evaluates eligible `starter` accounts (`tier_since <= now - 30d`, `!sending_paused`) for `starter -> trusted` AND acts as an idempotent safety-net sweep for `trial -> starter` (in case a domain/payment outbox event was missed).
3. **Domain Event Listeners (`src/modules/send/send.events.ts`):**
   - `domains.domain_verified` -> `healthService.tryAutoUpgradeTrialToStarter(payload.tenantId)`.
   - `billing.payment_succeeded` -> `healthService.tryAutoUpgradeTrialToStarter(payload.tenantId)`.
   - Non-critical subscribers with structured error logging (never stall outbox relay; hourly sweep recovers transient failures).
4. **Delivery Worker (`processSendDeliveryJob` in `src/modules/send/send.jobs.ts`):**
   - Existing `tiers.assertCanSend(message.tenantId)` re-check already blocks paused accounts (`isPermanentAccountError` -> `finalizePermanentFail` on `403 SENDING_PAUSED` — wait: **important check!** Should a queued message on a newly-paused account be permanently failed, or held? The prompt states: *"assertCanSend already refuses new sends, and the worker re-check keeps queued messages from going out."* Existing `processSendDeliveryJob` line 371 already marks it permanently failed and deletes the payload on `403 SENDING_PAUSED`, keeping queued messages from going out!).
   - Before `MailServer.submit`: check `review_queue` by `messageId`; if absent, run `contentCheckService.evaluate(...)`; if flagged, hold in `review_queue(pending)` and release claim without calling `MailServer.submit`.

---

## 12. Automated Testing Strategy

All unit & Supertest route tests run in Stage 2 without requiring live MySQL/Redis migrations or `prisma generate` (using repository mocks/in-memory stores + `FixtureDnsResolver`, matching existing `send` module test suites). Real MySQL constraint/migration integration tests are deferred to a separately approved Pre-PR Verification Gate.

### 12.1 Required Jest Test Coverage (Mapping Every Prompt Scenario)
1. **Health monitoring & auto-pause (`health.service.test.ts`):**
   - Bounce rate `> 5%` (e.g. `5.4%`) -> `send_accounts.sending_paused = true`, `paused_reason` includes rate & window, `send_health_windows(action='paused')`, `tier_changes(reason='pause', from_tier === to_tier)`, `audit_log` recorded in ONE transaction, and post-commit exactly 1 email (`send.sending_paused`, Email `12.20`) + 1 SMS sent to the owner.
   - Complaint rate `> 0.3%` (e.g. `0.34%`) -> same auto-pause + owner email & SMS.
   - Rate at `2.3%` bounces (or `0.15%` complaints) -> `action = 'warned'`, account NOT paused, no `tier_changes`, warning email sent to owner + active developers.
   - Rate below warning (`0.8%` / `0.02%`) or below `health_min_messages` -> `action = 'none'`, no notifications, no pause.
   - Changing thresholds in mocked `platform_settings` (e.g. pause bounce rate `3%`) immediately alters decision with zero code change; missing setting throws `500 CONFIGURATION_ERROR`.
   - Running health job twice for the same window -> idempotent (no duplicate `send_health_windows`, no duplicate `tier_changes`, no duplicate emails/SMS).
   - Decimal precision boundary tests (`2.000%` warns, `5.000%` warns/does not pause vs `5.001%` pauses, `0.100%` warns, `0.300%` warns vs `0.301%` pauses).
2. **Paused account & trial verification (`tier.service.test.ts`, `email.service.test.ts`, `send.jobs.test.ts`):**
   - Paused account -> `POST /v1/emails` refused with `403 SENDING_PAUSED`; delivery worker re-check prevents submission.
   - Trial account with unverified owner phone -> `403 PHONE_NOT_VERIFIED`; unverified owner email -> `403 EMAIL_NOT_VERIFIED`; verified phone + email -> passes.
   - `getTierRules("enterprise")` returns `dailyLimit: null` (no hardcoded `100000`).
3. **Automatic & manual tier upgrades (`health.service.test.ts`, `send.events.test.ts`):**
   - `trial` + sendable domain + succeeded payment (via `domains.domain_verified` / `billing.payment_succeeded`) -> upgraded to `starter` with `daily_limit` from `send.tier_daily_limits`, `tier_since` updated, `tier_changes(reason='auto', changed_by=null)`, `audit_log`; running twice is a no-op.
   - Missing either domain or payment -> stays `trial`.
   - `starter` for 30+ days with clean rates (`< 2%` bounce, `< 0.1%` complaint) -> upgraded to `trusted` (`daily_limit = 50000` from setting), `tier_changes(reason='auto')`; < 30 days or dirty rates or paused -> stays `starter`.
   - `enterprise` never auto-upgrades; staff manual change sets `enterprise` + agreed `dailyLimit`, `tier_changes(reason='manual_review', changed_by=staffId)`, `audit_log`; missing `dailyLimit` on enterprise -> `422`.
4. **Content check & review queue (`content-check.service.test.ts`, `review-queue.service.test.ts`, `send.jobs.test.ts`):**
   - Executable attachment (`.exe`, double extension `.pdf.exe`, executable MIME), scam words (EN/AR), blocklisted domain, URIBL DNS fixture hit (worker-only via `FixtureDnsResolver`), and new account (`< 20` messages) -> each produces exact expected flag(s), inserts `review_queue(status='pending')`, and `MailServer.submit` is NOT called.
   - Staff approves -> `status = 'approved'`, `reviewed_by`, `reviewed_at`, `audit_log`, delivery job enqueued -> worker skips content check and submits via `MailServer.submit`.
   - Staff rejects -> `status = 'rejected'`, `reviewed_by`, `reviewed_at`, `send_messages.status = 'failed'` (or `'rejected'` per Q5), `audit_log`, payload deleted -> message is never delivered even if worker runs.
   - Concurrent/duplicate approve/reject -> second call fails with `409 REVIEW_ITEM_ALREADY_DECIDED`.
   - Reconciler & orphan payload cleaner skip `review_queue(pending)` messages.
5. **Routes, RBAC & Tenant Isolation (`admin-send.routes.test.ts`, `tier.routes.test.ts`):**
   - Staff resume -> `sendingPaused = false`, audit row exists, subsequent sending works.
   - `deliverability` and `super_admin` staff -> `200` on `/admin/v1/send/*`.
   - Non-deliverability staff (`support`, `finance`, `sales`) -> `403 FORBIDDEN`.
   - Customer user (`owner`, `developer`, `member`) calling `/admin/v1/send/*` -> `403 FORBIDDEN`; `member` calling `GET /api/v1/send/account` -> `403 INSUFFICIENT_ROLE`.
   - Tenant isolation: Account B's `GET /api/v1/send/account` returns only Account B's `lastHealthWindow` (or `null`), never Account A's rates or `pausedReason`.
   - Bilingual `Accept-Language: ar` and `en` error responses + `.strict()` body/query validation (`422`).
6. **Permitted Stage 2 Static & Verification Commands:**
   - `npx prisma validate`
   - `npm run check:circular`
   - `npm run lint`
   - `npm run typecheck`
   - `npm test -- src/modules/send` (and relevant cross-module tests)

---

## 13. Documentation Deliverables (Stage 2, After Code & Tests)

1. `AGENT/features/send-deliverability/IMPLEMENTATION_REPORT.md` — Complete report including mandatory sections (Questions & Answers, Problems Encountered & Resolutions, Decisions & Changes History, All Changes & Modifications History, executed vs. blocked checks).
2. `AGENT/PR/send-deliverability.md` — Standardized 10-section PR description per `AGENT/TASK_INSTRUCTIONS.md` §11.1.
3. `AGENT/api/testing/send-tiers-api.md` (update) & `AGENT/api/testing/admin-send-api.md` (new) — Exact endpoint contracts, headers, Zod rules, bilingual error tables, and cURL examples.
4. `AGENT/project-context/` — Targeted updates to `API_ARCHITECTURE.md`, `DATABASE_ARCHITECTURE.md`, `BACKGROUND_JOBS_AND_EVENTS.md`, `MODULE_DEPENDENCIES.md`, `NOTIFICATIONS.md`, and `KNOWN_LIMITATIONS_AND_RISKS.md`.
5. `docs/postman/Mail-Real all team.postman.json` — Minimal additive updates for modified `GET /api/v1/send/account` and new `/admin/v1/send/*` endpoints, validated as valid JSON (preserving existing uncommitted changes safely).

---

## 14. Implementation Order and Dependencies

1. **Schema, Migration & Seeds (source files only — not executed):**
   - Update `prisma/schema/send.prisma`, `prisma/schema/identity.prisma`, `prisma/README.md`, create `prisma/migrations/<ts>_send_health_tier_changes_review_queue/migration.sql`, and update `prisma/seed/platform.seed.ts`.
2. **Core Errors & Cross-Module Public Helpers:**
   - Add bilingual error codes/messages (`src/core/errors/*`).
   - Add public helpers: `identity.public.ts` (`findTenantOwnerVerification`, `findTenantNamesByIds`), `domains.public.ts` (`hasSendableDomainForTenant`), `payment.repository.ts` (`hasSucceededPaymentForTenant`), and `DnsResolver.resolveA`.
   - Add domain event types in `src/core/events/events.ts` (if confirmed).
3. **Tier Service Hardening:**
   - Update `tier.service.ts` & `tier.repository.ts`: remove `100000`, enforce trial verified phone/email in `assertCanSend`, add `lastHealthWindow` + `thresholds` to `getAccount`.
4. **Health & Tier-Upgrade Engine:**
   - Implement `health.repository.ts` and `health.service.ts` (moving-window Decimal math, warn/pause transactions + post-commit `notify()`, `trial -> starter`, `starter -> trusted`, staff resume/pause/manual-tier).
5. **Content Check & Review Queue Engine:**
   - Implement `content-check.service.ts`, `review-queue.repository.ts`, and `review-queue.service.ts`.
   - Integrate review-queue gate & content check into `send.jobs.ts`, `email.repository.ts`, and `event.repository.ts`.
6. **Worker Schedules, Event Listeners & Admin HTTP Routes:**
   - Wire `send.events.ts`, `send.jobs.ts`, `schedules.ts`, `worker.ts`, and `admin-send.{schemas,controller,routes}.ts` + mount in `api.ts`.
7. **Tests, Static Checks & Documentation:**
   - Author/update Jest unit & route suites, run `prisma validate`, `check:circular`, `lint`, `typecheck`, and `npm test`, then write all documentation deliverables and stop for Stage 2 review / Pre-PR Gate / Stage 3 approval.

# Send Deliverability: Health Monitoring, Auto-Pause, Tier Upgrades & Review Queue — Implementation Plan

**Feature folder:** `AGENT/features/send-deliverability/`  
**Target modules:** `src/modules/send/tiers/` (health, tier changes, content check, review queue, admin routes) + `src/modules/send/webhooks/` (`account.health_warning`) + `src/modules/send/send.jobs.ts` + `src/modules/send/send.events.ts` + `/admin/v1/send` routes  
**Stage:** Stage 1 — Revised Plan (Confirmed Q1–Q8 Decisions Incorporated; NO code, schema, migration, seed, database, Redis, Postman, or Git branch changes have been executed)  
**Revision:** Rev. 2 (2026-12-02) — incorporates all user-confirmed Q1–Q8 decisions and deep source inspection of the webhook engine and delivery worker.

---

## 1. Scope, Requirements, and Acceptance Criteria

### 1.1 Business Goal
Protect Mail Real Send IP/domain reputation automatically through software rules rather than manual tracking (BRD §11.2):
1. **Health Monitoring, State-Transition Warnings & Auto-Pause (`FR-DLV-02`, `UC-06`, `§14.3`, `§24`):**
   - A daily scheduled maintenance job (`send-health-check`, once daily at `00:15 UTC`) computes each Send account's recipient-level bounce and complaint rates over a **rolling 30-day UTC window** from `send_events` once the account meets the minimum volume threshold (`send.health_min_messages = 7` in `platform_settings`).
   - **Warning (`bounce_rate >= 2%` OR `complaint_rate >= 0.1%`, not exceeding pause limits):** Persist `send_health_windows(action = 'warned')`. Notify owner + active developers by email AND deliver the **`account.health_warning`** customer HTTP webhook **only on state transition into Warning** (not daily while continuously in Warning; re-notify only after leaving Warning and entering it again).
   - **Auto-Pause (`bounce_rate > 5%` OR `complaint_rate > 0.3%`):** In one atomic transaction, set `send_accounts.sending_paused = true` + `paused_reason`, write `send_health_windows(action = 'paused')`, `tier_changes(reason = 'pause')`, and `audit_log`; **cancel all remaining unsubmitted `queued` messages** (status `cancelled`, removing pending BullMQ jobs and deleting encrypted payloads, with race-safe `claim_token` fencing for `sending` messages); post-commit notify owner by email (`12.20`) and SMS.
   - All thresholds and operational numbers live in `platform_settings` (never hardcoded).
2. **Automatic & Manual Tier Changes (`FR-DLV-01`, `§11.2`):**
   - Enforce trial owner verified phone (`403 PHONE_NOT_VERIFIED`) and verified email (`403 EMAIL_NOT_VERIFIED`) in `assertCanSend`.
   - Remove the hardcoded `100000` fallback in `getTierRules()`.
   - Automatically upgrade `trial -> starter` when the tenant has a sendable domain AND **any succeeded payment** (`payments.status = 'succeeded'`), triggered by `domains.domain_verified` and `billing.payment_succeeded` (plus daily sweep safety net), never upgrading a paused account.
   - Automatically upgrade `starter -> trusted` after 30 days at `starter` with **at least 200 delivered/bounced recipient outcomes** (`send.trusted_upgrade_min_messages = 200`), aggregate bounce rate `< 2%`, aggregate complaint rate `< 0.1%`, zero `paused` health windows during those 30 days, and not currently paused.
   - Keep `enterprise` strictly manual; expose audited `/admin/v1/send/*` staff endpoints for tier changes (including Enterprise `dailyLimit` updates on already-Enterprise accounts without violating `tier_changes` CHECKs), pause/resume, and account health visibility (`§5.2`, `BR-21`, `FR-ADM-02`).
3. **Worker-Side Content Check & Review Queue (`FR-DLV-05`, `FR-DLV-06`):**
   - Run all four checks (`blocklisted_link` [static + worker-only DNS/URIBL], `scam_words`, `executable_attachment`, `new_account` [first 20 messages regardless of tier]) inside the delivery worker (`processSendDeliveryJob`) after loading the payload and before `MailServer.submit`, preserving `< 300 ms` `POST /v1/emails` latency (`§17`).
   - Keep `SendMessageStatus` unchanged: pending messages stay `send_messages.status = 'queued'` with `review_queue.status = 'pending'` until approved by `deliverability`/`super_admin` staff; rejected messages move to `send_messages.status = 'failed'`, delete their encrypted payload, and are never delivered.
4. **Customer & Staff Visibility (`§15`, `§16`, Screens `9.1`, `9.10`, `11.5`, Email `12.20`):**
   - Extend `GET /api/v1/send/account` with tenant-scoped `lastHealthWindow`, `thresholds`, `pausedReason`, and `tierSince`.
   - Extend public/dashboard customer webhook subscriptions & delivery logs with `account.health_warning`.
   - Add audited `/admin/v1/send/*` endpoints restricted strictly to `deliverability` and `super_admin` staff.

### 1.2 Preserve Existing Behavior
Keep all already-implemented Send capabilities intact on `main`:
- `send_accounts`, `assertCanSend` (`SENDING_PAUSED`, `AUP_NOT_ACCEPTED`, tenant/user status, `BR-16` trial verified recipients), `send.tier_daily_limits`, `PQ-2` Redis/MySQL daily quota engine.
- `GET /api/v1/send/account` (strictly additive fields) and `POST /api/v1/send/account/accept-aup`.
- Existing `/v1/emails*` API contracts, idempotency, delivery worker lease/fencing, delivery results, tracking, log retention, and all 8 existing `email.*` customer webhook event types and dispatches.

### 1.3 Acceptance Criteria
1. An account exceeding `5%` bounces (all bounces: `hard + soft`) or `0.3%` complaints (`complaints / delivered`, clamped at `100%` if `delivered = 0`) over the rolling 30-day UTC window (once the minimum volume gate of `7` is met) is paused automatically in one atomic transaction (`send_accounts`, `send_health_windows`, `tier_changes(reason='pause')`, `audit_log`), remaining unsubmitted `queued` messages are cancelled (`status = 'cancelled'`, BullMQ jobs removed, encrypted payloads deleted, without touching or corrupting in-flight `sending` submissions), and post-commit the owner receives Email `12.20` and an SMS.
2. Accounts at or above `2%` bounces or `0.1%` complaints (and within pause limits) record `action = 'warned'` without pausing. On **state transition into Warning** (not on subsequent consecutive Warning days), owner + active developers receive the warning email AND subscribed customer webhook endpoints receive signed `account.health_warning` HTTP deliveries. Leaving Warning (`none` / `paused`) and later re-entering Warning triggers a fresh warning notification.
3. Paused accounts are refused on `POST /v1/emails` (`403 SENDING_PAUSED`) and prevented from submitting in the delivery worker (any raced pre-submit `sending` or remaining `queued` message is cleanly cancelled); staff resume restores sending and records an `audit_log` entry.
4. Trial accounts whose owner lacks verified phone or verified email are refused on `assertCanSend` (`403 PHONE_NOT_VERIFIED` / `403 EMAIL_NOT_VERIFIED`).
5. Tiers advance automatically `trial -> starter` (sendable domain + any succeeded payment) and `starter -> trusted` (30 days at `starter` + `>= 200` delivered/bounced recipient outcomes + `< 2%` bounce + `< 0.1%` complaint + zero `paused` windows), both idempotent/safe to run twice, with `tier_changes(reason='auto')` and `daily_limit` from `send.tier_daily_limits`; staff can manually set any tier (including `enterprise` with custom `daily_limit`, or update an already-Enterprise account's `daily_limit` with `staff.send_daily_limit_changed` audit and no `tier_changes` CHECK violation).
6. Flagged messages (`blocklisted_link`, `scam_words`, `executable_attachment`, `new_account` [first 20 messages regardless of tier]) are caught in the delivery worker before `MailServer.submit`, wait in `review_queue(status='pending')` with `send_messages.status = 'queued'`, and are not delivered until approved by `deliverability`/`super_admin` staff; rejected messages move to `send_messages.status = 'failed'`, delete their payload, and are never sent.
7. Thresholds (`send.pause_bounce_rate`, `send.pause_complaint_rate`, `send.warn_bounce_rate`, `send.warn_complaint_rate`, `send.health_window_days`, `send.health_min_messages`, `send.trusted_upgrade_min_messages`, `send.new_account_review_count`, content lists) are driven from `platform_settings` without code changes.
8. Non-deliverability staff (`support`, `finance`, `sales`) and customer users (including `member`) receive `403` on `/admin/v1/send/*`; `GET /api/v1/send/account` enforces strict tenant isolation (Account B never sees Account A's rates).

---

## 2. Review Findings and Relevant BRD / Schema Lesson References

### 2.1 Authoritative Sources Reviewed
- **Instructions & Project Context:** `AGENT/TASK_INSTRUCTIONS.md`, `.agents/skills/start-task/SKILL.md`, `AGENT/project-context/{README,API_ARCHITECTURE,DATABASE_ARCHITECTURE,MODULE_DEPENDENCIES,BACKGROUND_JOBS_AND_EVENTS,NOTIFICATIONS,AUTHENTICATION_AND_SECURITY,KNOWN_LIMITATIONS_AND_RISKS}.md`.
- **BRD v1.8 (`AGENT/foundation/brd_extracted.txt`):**
  - `§11.2`, `FR-DLV-01`, `FR-DLV-02`, `FR-DLV-05`, `FR-DLV-06`, `UC-06`, `§14.3` (Email + Webhook for bounce/complaint warning; Email + SMS for sending paused), `§5.2` (`deliverability` + `super_admin`), `§15`, `§16`, `§17` (`< 300 ms`), `§24`, `§31`, `BR-21`, `FR-ADM-02`.
- **Schema Lessons (`AGENT/foundation/schema_lessons.txt` lines 4115–4153, 4608–4720, 4928):**
  - `send_accounts`, `send_health_windows`, `tier_changes`, `review_queue`, `platform_settings` (`send.pause_bounce_rate = 5`).
- **UI & Email Specs (`AGENT/foundation/MailReal-Desktop-Complete.html`):**
  - Screens `9.1` (Send overview), `9.10` (Tier & auto-pause — note: prototype copy showed 24h, superseded for backend window math by user-confirmed Q1 30-day rolling window), `11.5` (Admin Reputation & Sending — shows `"أول 20 رسالة لحساب جديد"` and `"رابط مختصر في المحتوى"`), Email `12.20` (Send paused email).
- **Deep Codebase Inspection Findings (Including Rev. 2 Webhook & Worker Audits):**
  1. **`/admin/v1` and Staff RBAC already exist:** `src/apps/api.ts:67–77` already mounts `requireStaff` and multiple admin routers, and `src/core/auth/permissions.ts:201–207` already grants `deliverability` (`deliverability.monitor`, `sending.pause`, `blocklists.manage`, `ip_pools.manage`, `review_queue.manage`) and `super_admin` (all actions).
  2. **Hardcoded `100000` confirmed:** `src/modules/send/tiers/tier.service.ts:230` (`enterprise: limits.enterprise ?? 100000`) violates Architecture §12 and will be removed.
  3. **`send_events` cardinality & `send_usage_daily` scope:**
     - `email.repository.ts:843` writes `type = 'sent'` once **per message** (`recipient = NULL`), while `event.service.ts` writes `delivered`, `bounced`, `complained` once **per recipient** (`recipient IS NOT NULL`).
     - `event.service.ts:122–130` (`usageCounterFor`) only increments `send_usage_daily.bounced` for **`hard`** bounces (soft bounces are NOT stored in `send_usage_daily`). Therefore, Q1's Option B (`all_bounces = hard + soft`) **must** be aggregated from `send_events`.
     - **Important retention interaction (`send.log_retention_days`):** `send_free` retains `send_events` for **3 days** and `starter` retains `send_events` for **14 days** (`DATABASE_ARCHITECTURE.md:95`). Because `daily-retention-cleanup` purges `send_events` older than `retentionDays`, a 30-day rolling window read from `send_events` will only observe up to 3 days (on `send_free`) or 14 days (on `starter`) of events unless log retention is extended or soft-bounce aggregates are persisted separately (documented in Section 3.3 & Known Limitations).
  4. **Customer Webhook Engine (`webhook.repository.ts`, `webhook.service.ts`, `send.jobs.ts:1198–1524`, `20261201180000_send_customer_webhooks/migration.sql`):**
     - `webhook_endpoints` stores `events` as JSON (`CHECK JSON_TYPE(events) = 'ARRAY' AND JSON_LENGTH(events) > 0`), validated by `WEBHOOK_EVENT_TYPES`.
     - `webhook_event_dispatches` has `event_id BIGINT NOT NULL`, VIRTUAL generated `fanout_marker` and `active_key`, `UNIQUE (endpoint_id, event_id, fanout_marker)`, and `UNIQUE (endpoint_id, event_id, active_key)`.
     - `webhook_deliveries` has `event_id BIGINT NOT NULL` and `UNIQUE (endpoint_id, event_id, attempt)`.
     - **Critical MySQL 8 Findings for Q2:**
       1. In MySQL 8, `NULL != NULL` inside `UNIQUE` indexes — simply making `event_id` nullable would NOT enforce uniqueness for account-level rows (`event_id IS NULL`) on the existing indexes. Dedicated symmetric unique indexes on `(endpoint_id, health_window_id, fanout_marker)`, `(endpoint_id, health_window_id, active_key)`, and `(endpoint_id, health_window_id, attempt)` MUST be added!
       2. In MySQL 8, a `CHECK` constraint **cannot** reference a column participating in an `ON DELETE CASCADE` / `SET NULL` foreign key (Error 3823). Therefore `health_window_id` follows the exact same pattern as `event_id` (no SQL FK to `send_health_windows`, keeping `ON DELETE CASCADE` strictly along `webhook_endpoints -> webhook_event_dispatches -> webhook_deliveries`), enabling an enforced MySQL XOR `CHECK ((event_id IS NOT NULL) <> (health_window_id IS NOT NULL))` plus application-level referential integrity checks in `webhook.repository.ts`.
       3. `findOrphanedEventDispatches` (`webhook.repository.ts:1524`) currently selects `LEFT JOIN send_events e ON e.id = d.event_id WHERE e.id IS NULL` — it MUST be updated to check `(d.event_id IS NOT NULL AND e.id IS NULL) OR (d.health_window_id IS NOT NULL AND hw.id IS NULL)` so account-level dispatches are never mistakenly purged as orphans!
  5. **Delivery Worker & Reconciler Fencing (`send.jobs.ts:223–816`, `email.repository.ts:679–950`):**
     - `claimMessageForDelivery` atomically claims `status = 'queued'` -> `status = 'sending'` with `claim_token` and 300s `claimed_until`.
     - `processSendDeliveryJob` currently runs `tiers.assertCanSend(tenantId)` at line 369 and converts any 403 (`SENDING_PAUSED`) into `finalizePermanentFail` (`status = 'failed'`). Under **Q8**, `SENDING_PAUSED` during worker execution MUST instead transition the claimed message to `status = 'cancelled'` (fenced by `claim_token`), delete the payload, and exit without throwing/retrying — AND a second pre-submit `sending_paused` check must run immediately before `MailServer.submit()` to close the window during `ObjectStorage.get` and DNS/URIBL checks!
     - `commitAcceptedMessages` does not currently lock/check `send_accounts`; adding `SELECT sending_paused FROM send_accounts WHERE tenant_id = ? FOR SHARE` at the start of `commitAcceptedMessages` closes the race where an in-flight `POST /v1/emails` commits a new `queued` row milliseconds after auto-pause commits.
     - `reconcileSendDelivery` Pass 1 (`findQueuedMessagesForReconcile`) must respect both `review_queue` (`pending`/`rejected`) and `send_accounts.sending_paused` (cancelling paused `queued` rows instead of re-enqueueing them), and Pass 2 (expired `sending` leases) must probe `getSubmissionStatus()` before deciding between `sent` vs `cancelled` on a paused account.
  6. **Workspace owner verification state:** `auth.repository.ts:2105,2187` confirms `selectAddress` sets `emailVerifiedAt` and `otp/verify` sets `phoneVerifiedAt`.
  7. **Existing uncommitted user work:** `git status` shows `M docs/postman/Mail-Real all team.postman.json` on branch `feat/send-templates-suppressions`. Untouched in Stage 1 and preserved when creating the approved feature branch before Stage 2.

---

## 3. Confirmed Requirements, Q1–Q8 Decision History, and Remaining Clarifications

### 3.1 Confirmed Core Requirements (BRD, Schema Lessons & Task Prompt)
- **New tables & hand-written CHECKs:** `send_health_windows`, `tier_changes`, `review_queue` matching Schema Lessons with MySQL 8.0.16+ hand-written CHECKs (`window_end > window_start`, rates `0..100`, `changed_by` required when `reason = 'manual_review'`, `from_tier <> to_tier` unless `reason = 'pause'`, `review_queue.message_id` plain `UNIQUE` column with no SQL FK to partitioned `send_messages`, `flags` non-empty JSON array, `reviewed_by`/`reviewed_at` pair consistency). Staff FKs use `ON DELETE RESTRICT ON UPDATE RESTRICT`.
- **Platform settings (never hardcoded, §12, §24):** `send.pause_bounce_rate = 5`, `send.pause_complaint_rate = 0.3`, `send.warn_bounce_rate = 2`, `send.warn_complaint_rate = 0.1`, `send.health_window_days = 30`, `send.health_min_messages = 7`, `send.trusted_upgrade_days = 30`, `send.trusted_upgrade_min_messages = 200`, `send.new_account_review_count = 20`, plus content-check lists (`send.content_executable_extensions`, `send.content_scam_words`, `send.content_blocklisted_domains`, `send.uribl_zones`). Missing required settings fail closed with `500 CONFIGURATION_ERROR`.
- **Decimal math:** Exact `Prisma.Decimal` calculation and comparison for all rate evaluations (never binary float comparisons).
- **Trial preconditions in `assertCanSend`:** Enforce tenant owner `phoneVerifiedAt != null` (`403 PHONE_NOT_VERIFIED`) and `emailVerifiedAt != null` (`403 EMAIL_NOT_VERIFIED`) on `trial` tier.
- **Remove hardcoded enterprise fallback:** Remove `?? 100000` in `getTierRules()`.
- **Staff routes & RBAC:** `/admin/v1/send/*` gated by `requireStaff` + `requireStaffCan(...)` (`deliverability` & `super_admin` only), all state changes audited in `audit_log` inside the same DB transaction (`BR-21`, `FR-ADM-02`).
- **Customer visibility:** Extend `GET /api/v1/send/account` with tenant-scoped `lastHealthWindow`, `thresholds`, `pausedReason`, and `tierSince`.

### 3.2 Confirmed Q1–Q8 Questions & Answers and Decision History

#### **Q1 — Health Window Size, Schedule, Rate Formula, Bounce Scope & Minimum Volume**
- **Original ambiguity:** Window duration, schedule cadence, rate denominator/numerator formula, hard-only vs all bounces, and minimum traffic gate were explicitly left open as decisions.
- **Alternatives considered:**
  - Window/schedule: 24h moving window (hourly or every 15 min) vs 30-day rolling window (daily).
  - Formula: Option A (`all_bounces / (delivered + bounced)` and `complaints / (delivered + bounced)`) vs Option B (`all_bounces / (delivered + bounced) * 100`, `complaints / delivered * 100` clamped at `100%` when `delivered = 0`).
  - Bounce scope: hard bounces only vs all bounces (`hard + soft`).
  - Minimum volume: `50`, `100`, `20`, or `7`.
- **User's confirmed answer:**
  - **30-day rolling/moving window**, recalculated **once every day**.
  - **Recipient-level** rate calculations using **Formula Option B** with **all bounces (`hard + soft`)**.
  - Start evaluating health thresholds after **7 messages** (`send.health_min_messages = 7` in `platform_settings`); below minimum, do not warn or pause (persist `action = 'none'` when there is traffic).
- **Resulting implementation behavior:**
  - Schedule `send-health-check` daily at **`00:15 UTC` (`15 0 * * *`)** on `QUEUE_NAMES.MAINTENANCE`, guarded by `withSendSystemLock("send_health_check", ...)`.
  - Exact rolling UTC boundaries for UTC run date `D`:
    - `windowEnd = D 00:00:00.000Z` (start of UTC day `D`).
    - `windowStart = (D - 30 days) 00:00:00.000Z` (exact 30 full UTC calendar days: `occurred_at >= windowStart AND occurred_at < windowEnd`).
    - Running twice on the same UTC day computes the identical `(windowStart, windowEnd)` and is deduplicated by `UNIQUE (tenant_id, window_start, window_end)`.
  - Exact recipient-level formulas (`Prisma.Decimal`, `ROUND_HALF_UP` to 3 decimal places):
    - `allBounces = COUNT(send_events WHERE type = 'bounced')` (both `hard` and `soft`).
    - `delivered = COUNT(send_events WHERE type = 'delivered')`.
    - `complaints = COUNT(send_events WHERE type = 'complained')`.
    - `outcomeTotal = delivered + allBounces`.
    - `bounceRate = outcomeTotal === 0 ? Decimal("0.000") : Decimal(allBounces).mul(100).div(outcomeTotal).toDecimalPlaces(3)`.
    - `complaintRate`:
      - If `complaints === 0`: `Decimal("0.000")` (no division by zero even when `delivered === 0`).
      - If `delivered === 0 && complaints > 0`: clamped to `Decimal("100.000")` (prevents division by zero and satisfies `CHECK (complaint_rate <= 100)`).
      - If `delivered > 0 && complaints > 0`: `Decimal.min(Decimal("100.000"), Decimal(complaints).mul(100).div(delivered).toDecimalPlaces(3))` (clamped at `100.000` in case delayed complaints arrive for messages delivered prior to `windowStart`).
  - Minimum volume gate (`send.health_min_messages = 7`):
    - **Exact counting rule (does NOT silently reinterpret "7 messages" as "7 recipients"):** Count **distinct messages** with delivery outcomes in the window: `distinctMessages = COUNT(DISTINCT e.message_id)` for `e.type IN ('delivered', 'bounced')` (or messages with `sent`/`delivered`/`bounced` in the window). If `distinctMessages < 7` (and total window events > 0), persist `send_health_windows` with the computed rates and `action = 'none'` (skipping warn/pause). If the account has zero events in the 30-day window, skip inserting a row.
- **Schema/API/Worker/Test implications:** `send.health_window_days = 30`, `send.health_min_messages = 7`; daily cron `15 0 * * *`; `UNIQUE (tenant_id, window_start, window_end)` aligns to UTC midnight boundaries; unit tests cover `delivered = 0` clamping, soft+hard bounces, `< 7` vs `>= 7` distinct messages, and 30-day window boundaries.
- **Remaining clarifications (see Section 3.3):**
  - **C1:** Confirm whether the `7` gate should count **distinct messages (`COUNT(DISTINCT message_id) >= 7`)** (current plan, literal reading) vs **recipient outcomes (`delivered + bounced >= 7`)**, since a single email sent to 10 recipients counts as `1` message but `10` recipient outcomes.
  - **C2:** Note the interaction with `send.log_retention_days` (`3` days on `send_free`, `14` days on `starter`): `daily-retention-cleanup` purges `send_events` older than `retentionDays`, so a 30-day `send_events` query only sees the retained days on 3d/14d plans (confirm whether that is acceptable for this task or if retention/aggregation should be adjusted in a follow-up).

#### **Q2 — Customer HTTP Webhook for Health Warning (`§14.3` vs `§31`)**
- **Original ambiguity:** BRD §14.3 requires `Email + Webhook` for bounce/complaint warnings, while §31 defines only 8 `email.*` webhook events and `webhook_event_dispatches.event_id` is `BIGINT NOT NULL` pointing to `send_events.id`.
- **Alternatives considered:**
  - Option A: Defer customer HTTP webhook and emit only an internal outbox event.
  - Option B: Implement a real account-level customer HTTP webhook now using public event name `account.health_warning`.
- **User's confirmed answer:** **Option B** — real customer HTTP webhook **`account.health_warning`** MUST be implemented as part of this task (additive to the warning email, NOT deferred).
- **Resulting implementation behavior:**
  - Add `"account.health_warning"` to `WEBHOOK_EVENT_TYPES` (`src/modules/send/webhooks/webhook.schemas.ts`) so customers can subscribe to it on `POST/PATCH /api/v1/send/webhooks` and `POST/PATCH /v1/webhooks`.
  - Extend `webhook_event_dispatches` and `webhook_deliveries` in the new migration to make `event_id BIGINT NULL`, add `health_window_id CHAR(36) NULL`, enforce MySQL XOR `CHECK ((event_id IS NOT NULL) <> (health_window_id IS NOT NULL))`, and add symmetric unique indexes on `health_window_id` (see Section 7.2 for full SQL design).
  - On Warning state entry (per Q3), write `outbox.add(tx, "send.health_warning", { tenantId, healthWindowId })` in the **same transaction** as `send_health_windows(action = 'warned')`.
  - Register `eventBus.subscribeCritical("send.health_warning", ...)` in `src/modules/send/send.events.ts` calling `webhookService.fanOutHealthWarning(payload)`, reusing the exact existing durable `pending_enqueue` -> BullMQ `QUEUE_NAMES.WEBHOOKS` -> `queued` -> signed IP-pinned HTTPS delivery -> retry/reconciler/delivery-log/manual-resend pipeline.
  - Payload envelope uses `{ id: healthWindowId, type: "account.health_warning", createdAt: windowEnd.toISOString(), data: { healthWindowId, windowStart, windowEnd, bounceRate, complaintRate, thresholds } }`, signed with HMAC-SHA256 (`X-MailReal-Timestamp`, `X-MailReal-Signature`, `X-MailReal-Event-Id`, `X-MailReal-Event-Type: account.health_warning`).
- **Schema/API/Worker/Test implications:** Additive `ALTER TABLE` on `webhook_event_dispatches` & `webhook_deliveries`, updates to `webhook.schemas.ts`, `webhook.repository.ts`, `webhook.service.ts`, `send.events.ts`, `send.jobs.ts`, `events.ts`, API docs, Postman collection, and full webhook fan-out/delivery/resend/orphan-reconcile tests.
- **Remaining clarifications:** None (event name `account.health_warning` confirmed; schema design verified against existing MySQL 8 migration).

#### **Q3 — Warning Notification Frequency**
- **Original ambiguity:** Whether warning notifications repeat on every daily `warned` window or fire once per Warning episode.
- **Alternatives considered:**
  - Option A: Deduplicate per UTC day (would still notify every day on a daily job!).
  - Option B: Notify on every `warned` window.
  - User's state-transition rule: Notify **only once when entering Warning**; do not re-notify daily while staying continuously in Warning; re-notify only after leaving Warning and re-entering.
- **User's confirmed answer:** **State-transition notification** (once on entering Warning; re-notify only after exiting Warning and re-entering).
- **Resulting implementation behavior:**
  - Under `send_accounts FOR UPDATE` inside the daily per-tenant health transaction, query the immediately preceding health window (`SELECT id, action FROM send_health_windows WHERE tenant_id = ? AND window_end < ? ORDER BY window_end DESC, id DESC LIMIT 1`).
  - `enteredWarning = (currentAction === 'warned') && (prevWindow?.action !== 'warned')`.
  - Always persist the daily `send_health_windows` row for full audit/UI history.
  - Emit `outbox.add(tx, "send.health_warning", ...)` (driving `account.health_warning` webhooks) and post-commit email `notify()` (to owner + active developers with `dedupeKey = "send-health-warning:${healthWindowId}:${userId}"`) **only when `enteredWarning === true`**.
  - Consecutive `warned -> warned` days persist history only and emit zero emails and zero webhooks.
  - Transitioning `warned -> none` (or `warned -> paused` -> resumed) and later back to `warned` creates a new `healthWindowId`, triggers `enteredWarning === true`, and sends one fresh warning email per recipient + one fresh `account.health_warning` webhook per subscribed endpoint.
  - **Idempotency honesty:** Duplicate job runs for the same UTC day hit `UNIQUE (tenant_id, window_start, window_end)` and short-circuit without duplicating notifications; `notify()` `dedupeKey` and webhook `UNIQUE (endpoint_id, health_window_id, fanout_marker)` prevent duplicate DB rows on retry. External SMTP/HTTP delivery remains **at-least-once** (standard provider semantics if a worker crashes after socket transmission before DB commit).
- **Schema/API/Worker/Test implications:** Zero extra columns needed on `send_health_windows` (existing `(tenant_id, window_end, id)` index supports O(log n) previous-window lookup); tests must verify `none -> warned` (notifies), `warned -> warned` (silent), `warned -> none -> warned` (notifies again), `warned -> paused -> warned` (notifies again), and duplicate daily run idempotency.
- **Remaining clarifications:** None.

#### **Q4 — Content Checks Execution Point, Lists & New-Account Rule**
- **Original ambiguity:** Which content checks/lists to include, whether checks run in HTTP request or worker, and the exact new-account rule.
- **Alternatives considered:**
  - Option A: All 4 checks unified in delivery worker (`processSendDeliveryJob`).
  - Option B: Hybrid (fast local checks in `POST /v1/emails`, DNS URIBL in worker).
- **User's confirmed answer:**
  - All 4 categories confirmed: `blocklisted_link`, `scam_words`, `executable_attachment`, `new_account`.
  - **Option A** execution point: all 4 checks run in the delivery worker (`processSendDeliveryJob`) after loading payload and before `MailServer.submit` (preserving `< 300 ms` `POST /v1/emails` latency and collecting all flags into one `review_queue` row). DNS/URIBL checks run strictly in the worker via `DnsResolver.resolveA`.
  - **New-account rule confirmed:** `send.new_account_review_count = 20` in `platform_settings`, applied **regardless of tier** (payment or tier upgrade does NOT bypass it).
- **Resulting implementation behavior:**
  - `content-check.service.ts` loads `send.content_executable_extensions`, `send.content_scam_words` (Arabic + English), `send.content_blocklisted_domains` (shorteners/abusive domains), `send.uribl_zones` (default `[]`, checked via `dnsResolver.resolveA`), and `send.new_account_review_count = 20` from `platform_settings`.
  - Executable attachment check inspects filenames (incl. double extensions like `.pdf.exe`), dangerous MIME types, and decoded magic bytes (`MZ` / `7f 45 4c 46` ELF).
  - Exact new-account counting rule: a tenant has cleared new-account review once `approvedOrSubmittedCount >= send.new_account_review_count` (20), where `approvedOrSubmittedCount` counts distinct `message_id`s for that `tenant_id` across:
    1. `send_messages` with `status IN ('sent', 'delivered', 'delivery_delayed', 'bounced', 'complained')`, UNION
    2. `review_queue` with `status = 'approved'` (so already-approved messages still in transit count immediately, and rejected/cancelled/pending messages do NOT count toward clearing the 20-message gate!).
  - *(Retention note: because `send_free` purges `send_messages` after 3 days, keeping `review_queue(status='approved')` rows — or documenting the 3-day retention edge case — ensures an account that already had 20 messages approved never re-enters `new_account` review! See Section 7.4: `deleteExpiredBatch` retains `review_queue(status='approved')` counts or only deletes `review_queue` rows for non-approved/expired messages? Wait: retaining `review_queue` rows for approved messages is lightweight [20 rows per tenant max if we only create them for first 20 messages!] and completely prevents post-retention `new_account` regression!)*
- **Schema/API/Worker/Test implications:** Zero changes to `POST /v1/emails` request path; worker checks `review_queue` first (`approved` -> skip checks & submit; `pending` -> release claim & exit; `rejected` -> mark `failed`, delete payload & exit; none -> run all 4 checks -> if flagged, atomically insert `review_queue(pending)` + release claim without submitting).
- **Remaining clarifications:** None.

#### **Q5 — `send_messages.status` During Review & On Rejection**
- **Original ambiguity:** Whether to add `pending_review` / `rejected` to `SendMessageStatus` ENUM on partitioned `send_messages` or reuse existing statuses.
- **Alternatives considered:**
  - Option A: Reuse existing enum (`queued` while pending review; `failed` on reject).
  - Option B: Append `pending_review` and/or `rejected` to `SendMessageStatus` ENUM.
- **User's confirmed answer:** **Option A** — keep `SendMessageStatus` unchanged.
- **Resulting implementation behavior:**
  - While `review_queue.status = 'pending'`, `send_messages.status` stays `'queued'` (`claim_token = NULL, claimed_until = NULL`). `review_queue.status = 'pending'` is the authoritative hold state.
  - When staff rejects, `review_queue.status` becomes `'rejected'` (`reviewed_by`, `reviewed_at` set) and `send_messages.status` transitions to `'failed'`; post-commit delete encrypted payload from `ObjectStorage` and remove any BullMQ job so it can never be delivered.
  - Customer-facing API (`GET /v1/emails/:id`, `GET /v1/emails`, `GET /api/v1/send/logs`) returns `"queued"` while pending review and `"failed"` when rejected — never leaking internal `review_queue` flags or rejection notes to customers.
  - Worker, reconciler, orphan payload cleanup, and retention all explicitly respect `review_queue` state.
- **Schema/API/Worker/Test implications:** Zero `ALTER TABLE` on partitioned `send_messages`.
- **Remaining clarifications:** None.

#### **Q6 — Automatic Tier Upgrades (`trial -> starter` & `starter -> trusted`)**
- **Original ambiguity:** (1) Whether `trial -> starter` requires a Send-specific invoice payment or any succeeded tenant payment. (2) Minimum traffic volume required for `starter -> trusted`.
- **Alternatives considered:**
  - `trial -> starter`: Option A (any succeeded payment on tenant) vs Option B (Send-only invoice payment).
  - `starter -> trusted`: Option A (minimum delivered/bounced outcomes over 30 days) vs Option B (allow 0-traffic upgrade).
- **User's confirmed answer:**
  - **`trial -> starter`: Option A** — any `payments.status = 'succeeded'` row for the tenant + sendable domain (transactional, idempotent, never upgrades a paused account).
  - **`starter -> trusted`: minimum 200 delivered/bounced recipient outcomes** (`send.trusted_upgrade_min_messages = 200` in `platform_settings`) over the 30-day period + `>= 30` days at `starter` (`send.trusted_upgrade_days = 30`) + aggregate bounce rate `< 2%` + aggregate complaint rate `< 0.1%` + zero `paused` health windows in the 30-day period + not currently paused.
- **Resulting implementation behavior:**
  - `PaymentRepository.hasSucceededPaymentForTenant(tenantId)` checks `payments` where `tenantId` and `status = 'succeeded'`.
  - `starter -> trusted` computes recipient-level `delivered + bounced` over `[now - 30d, now]` (using the same Option B rate formulas as Q1) and requires `delivered + bounced >= 200` (from `send.trusted_upgrade_min_messages`), `bounceRate < warnBounceRate` (strictly `< 2%`), `complaintRate < warnComplaintRate` (strictly `< 0.1%`), and `COUNT(send_health_windows WHERE tenant_id = ? AND action = 'paused' AND window_end >= now - 30d) === 0`.
  - Both upgrades run in one transaction under `send_accounts FOR UPDATE`, updating `tier`, `daily_limit` from `send.tier_daily_limits`, `tier_since = now`, inserting `tier_changes(reason = 'auto', changed_by = NULL)`, and recording `audit_log`.
- **Schema/API/Worker/Test implications:** Seed `send.trusted_upgrade_min_messages = 200` and `send.trusted_upgrade_days = 30`. Tests verify `< 200` outcomes blocks upgrade while `>= 200` clean outcomes promotes `starter -> trusted`.
- **Remaining clarifications:** None (note C2 retention interaction on `starter` 14-day `send_events` retention also applies to the 30-day `starter -> trusted` calculation — flagged in Section 3.3 & Known Limitations).

#### **Q7 — Enterprise Daily Limit Update on Already-Enterprise Account**
- **Original ambiguity:** `tier_changes` enforces `CHECK (reason = 'pause' OR from_tier <> to_tier)`, so updating an already-`enterprise` account's `dailyLimit` via `PATCH /admin/v1/send/accounts/:tenantId/tier` cannot insert an `enterprise -> enterprise` `tier_changes` row.
- **Alternatives considered:**
  - Option A: Handle Enterprise `dailyLimit` revision inside `PATCH /admin/v1/send/accounts/:tenantId/tier` by updating `send_accounts.daily_limit` + auditing `staff.send_daily_limit_changed` without inserting a `tier_changes` row.
  - Option B: Separate `PATCH /admin/v1/send/accounts/:tenantId/limit` endpoint.
- **User's confirmed answer:** **Option A**.
- **Resulting implementation behavior:**
  - On `PATCH /admin/v1/send/accounts/:tenantId/tier` (under `send_accounts FOR UPDATE`):
    1. If `input.tier === current.tier && input.tier !== 'enterprise'` -> throw `409 TIER_UNCHANGED`.
    2. If `input.tier === 'enterprise' && current.tier === 'enterprise'`:
       - If `input.dailyLimit === current.dailyLimit` -> throw `409 TIER_UNCHANGED` (consistent with non-enterprise same-tier conflict and existing `SUBSCRIPTION_CHANGE_NO_OP` convention; never writes a spurious empty audit row).
       - If `input.dailyLimit !== current.dailyLimit` -> update `send_accounts.daily_limit = input.dailyLimit` (preserve `tier_since`), write `audit_log(action: "staff.send_daily_limit_changed", before, after, reason)`, do **NOT** insert a `tier_changes` row.
    3. If `input.tier !== current.tier` -> update `tier`, `daily_limit`, `tier_since = now`, insert `tier_changes(from_tier, to_tier, reason = 'manual_review', changed_by = staffId)`, write `audit_log(action: "staff.send_tier_changed", before, after, reason)`.
- **Schema/API/Worker/Test implications:** Zero DB CHECK violations; clean single endpoint; tests verify all 3 branches.
- **Remaining clarifications:** None.

#### **Q8 — Cancel Remaining Queued Messages on Auto-Pause**
- **Original ambiguity:** Whether queued messages on an auto-paused account should be held/failed or cancelled to stop additional complaints from polluting the rolling 30-day window.
- **Alternatives considered:** Holding queued messages for post-resume delivery vs cancelling remaining unsubmitted messages.
- **User's confirmed answer:** **Cancel remaining unsubmitted messages** when an account is automatically paused, using the existing `cancelled` status (no new enum value), removing pending BullMQ jobs, deleting encrypted payloads, and enforcing race-safe `claim_token` fencing for `sending` messages.
- **Resulting implementation behavior:**
  - See Section 10.2 for the complete race-safe lock order, claim-token fencing, `commitAcceptedMessages` `FOR SHARE` guard, worker pre-submit re-check, `getSubmissionStatus()` probe on expired leases, batched cancellation drain, and reconciler convergence.
  - Auto-pause cancellation does **NOT** refund daily quota (attempt-based quota policy per `MailReal_Send_Tiers_Updated_Implementation_Instructions.md` Decision 4).
  - Customer-facing API (`GET /v1/emails/:id`, `GET /v1/emails`, `GET /api/v1/send/logs`) reflects the existing `status: "cancelled"` contract seamlessly.
- **Schema/API/Worker/Test implications:** Extend `EmailRepository.finalizeClaimedMessageWithEvent` to accept `status: "cancelled"` (no `send_events` row); add `cancelQueuedMessagesBatchForTenant` on `EmailRepository`; add `send_accounts FOR SHARE` pause check in `commitAcceptedMessages`; update `processSendDeliveryJob`, `reconcileSendDelivery` Pass 1 & Pass 2, and `reviewQueueService.approve` (`409` if message already cancelled).
- **Remaining clarifications (see Section 3.3):**
  - **C3:** Confirm whether **manual staff pause** (`POST /admin/v1/send/accounts/:tenantId/pause`) should also execute the exact same queued-message cancellation drain as auto-pause (recommended for consistency), or leave manual pause to block only future/worker-checked sends.
  - **C4:** Confirm the **ambiguous `outcome_unknown` expired-lease fallback** when a worker crashes mid-`MailServer.submit()` on a now-paused account and `MailServer.getSubmissionStatus()` returns `"unknown"` (MTA cannot confirm whether it accepted the message): recommended fail-safe is to mark the message `'failed'` (or `'cancelled'` — documenting that MTA acceptance is unconfirmed) and NEVER re-enqueue for a second submit while paused.

### 3.3 Remaining Implementation Clarifications Requiring Quick Confirmation

Only **4 narrow clarifications** remain (none block the core Q1–Q8 architecture, but per `AGENT/TASK_INSTRUCTIONS.md` §2.3 we do not silently invent them):

| ID | Clarification | Why It Matters | Proposed Default in Plan |
|---|---|---|---|
| **C1** | **Q1 minimum `7` count unit:** Distinct messages (`COUNT(DISTINCT e.message_id) >= 7`) vs recipient outcomes (`delivered + bounced >= 7`)? | On a single email sent to 10 recipients, distinct message count is `1` (`< 7`), whereas recipient outcome count is `10` (`>= 7`). User specified "7 messages" while rates are recipient-level. | **Distinct messages (`COUNT(DISTINCT e.message_id) >= 7`)** with delivery outcomes in the window — matches "7 messages" literally without reinterpreting it as recipients. Confirm if you prefer `delivered + bounced >= 7` recipient outcomes instead. |
| **C2** | **30-day `send_events` query vs `send.log_retention_days` (3d / 14d):** `send_free` retains `send_events` for 3 days and `starter` for 14 days before `daily-retention-cleanup` deletes them (`send_usage_daily` does not track soft bounces). | For `send_free` (3d) and `starter` (14d), a 30-day `send_events` query only sees the retained 3 or 14 days (affecting both Q1 30-day health window and Q6 30-day `starter -> trusted` 200-outcome check). | **Accept retained `send_events` window for now and document as Known Limitation** (follow-up: either keep `send_events` >= 30 days or add `soft_bounced` counter to `send_usage_daily`). Confirm if you want `send.log_retention_days` floor changed in this task instead. |
| **C3** | **Manual staff pause cancellation:** Should `POST /admin/v1/send/accounts/:tenantId/pause` also cancel remaining `queued` messages identically to auto-pause? | Keeps manual pause and auto-pause behavior 100% consistent so paused accounts never leak queued mail. | **Yes** — run the exact same race-safe cancellation drain on manual staff pause too. |
| **C4** | **Q8 `sending` expired lease when `getSubmissionStatus()` returns `"unknown"` on a paused account:** | When `probe.status === "accepted"` -> `'sent'`; when `"not_found"` -> `'cancelled'`. When `"unknown"` (MTA outage/unsupported probe), the message may or may not have reached the MTA. | **Do NOT re-enqueue while paused**; transition to `'failed'` (with warning log + alert `send_pause_ambiguous_inflight`) so it is never submitted twice and never falsely claims confirmed cancellation if the MTA actually sent it. Confirm if you prefer `'cancelled'` even on `"unknown"`. |

---

## 4. Existing Functionality and Components to Reuse

| Capability | Existing File / Symbol | How We Reuse It |
|---|---|---|
| Staff authentication & RBAC | `src/core/auth/staff-auth.ts` (`requireStaff`, `requireStaffCan`) & `src/core/auth/permissions.ts` (`deliverability.monitor`, `sending.pause`, `review_queue.manage`) | Guard every `/admin/v1/send/*` route without creating duplicate middleware or permissions. |
| Platform settings | `src/modules/platform/index.ts` (`getSetting`, `clearSettingsCache`) | Read all thresholds, window days, min volumes, and content lists from `platform_settings`. |
| Notifications | `src/modules/platform/index.ts` (`notify`) | Post-commit email & SMS notifications with cross-channel SHA-256 `dedupeKey` idempotency. |
| Customer Webhooks Engine | `src/modules/send/webhooks/{webhook.schemas,webhook.repository,webhook.service,webhook.ssrf}.ts` & `send.jobs.ts` (`processWebhookDeliveryJob`, `reconcileWebhookDispatches`) | Extend the existing durable outbox -> `webhook_event_dispatches` -> BullMQ `webhooks` -> IP-pinned HMAC-SHA256 HTTPS delivery -> `webhook_deliveries` -> manual resend & reconciler pipeline to support `account.health_warning`. |
| Immutable audit logging | `src/modules/identity/index.ts` (`auditService.record`) | Transactional audit entries for both `kind: "system"` (auto-pause, auto-upgrade) and `kind: "staff"` (resume, manual pause, manual tier/limit change, review approve/reject). |
| Identity user & tenant lookups | `src/modules/identity/index.ts` (`findTenantOwnerUser`, `findActiveTenantUsersByRoles`) + additive `findTenantOwnerVerification`, `findTenantNamesByIds` | Fetch owner (for Email `12.20` + SMS on pause, and trial phone/email verification), active developers + owner (for warning email), and tenant names for admin lists. |
| Domain sendability | `src/modules/domains/index.ts` (`isDomainSendableForTenant`, `evaluateSendable`) | Add `hasSendableDomainForTenant(tenantId)` reusing `evaluateSendable` for `trial -> starter`. |
| Billing payment check | `src/modules/billing/index.ts` (`paymentRepository`) | Add `hasSucceededPaymentForTenant(tenantId)` checking any `payments.status = 'succeeded'` for `trial -> starter`. |
| DNS resolver | `src/integrations/dns/index.ts` (`dnsResolver`, `PublicDnsResolver`, `FixtureDnsResolver`) | Extend `DnsResolver` with `resolveA(host)` for worker-only URIBL/DNSBL checks with fixture support in tests. |
| Maintenance schedules & single-runner locks | `src/core/queue/schedules.ts`, `src/modules/send/send.jobs.ts` (`withSendSystemLock`), `src/apps/worker.ts` | Register daily `send-health-check` and `send-tier-upgrades` schedules on `maintenance` with `system_locks` `FOR UPDATE NOWAIT`. |
| Event bus & outbox | `src/core/events/{event-bus,events,outbox}.ts`, `src/modules/send/send.events.ts` | Subscribe to `domains.domain_verified` & `billing.payment_succeeded` (`trial -> starter`); emit & critically subscribe to `send.health_warning` (`account.health_warning` webhook fan-out). |
| Send delivery & storage | `src/modules/send/emails/{email.repository,email-payload.store}.ts`, `send.jobs.ts` | Integrate worker-side content check, review-queue gate, and auto-pause race-safe cancellation into `commitAcceptedMessages`, `processSendDeliveryJob`, `reconcileSendDelivery`, `cleanupOrphanSendPayloads`, and `runSendLogRetention`. |
| Bilingual error catalog | `src/core/errors/{error-codes,messages.en,messages.ar}.ts` | Add `PHONE_NOT_VERIFIED`, `SENDING_NOT_PAUSED`, `SENDING_ALREADY_PAUSED`, `TIER_UNCHANGED`, `REVIEW_ITEM_NOT_FOUND`, `REVIEW_ITEM_ALREADY_DECIDED`, `MESSAGE_ALREADY_CANCELLED`. |

---

## 5. Files / Modules to Create or Modify and Their Responsibilities

### 5.1 New Files (Stage 2 Only)
- `prisma/migrations/<timestamp>_send_health_tier_changes_review_queue/migration.sql` — Additive MySQL 8.0.16+ migration creating `send_health_windows`, `tier_changes`, `review_queue`, adding `send_events` time-range index, and extending `webhook_event_dispatches` & `webhook_deliveries` for `account.health_warning` (prepared only; NOT applied in Stage 2).
- `src/modules/send/tiers/health.repository.ts` — Parameterized raw-SQL (`Prisma.sql`) repository for `send_health_windows` (including previous-window lookup for Q3 state transition), `tier_changes`, 30-day recipient-level `send_events` aggregation, `send_accounts` locked updates (`FOR UPDATE`), and cursor-paginated admin Send account listing.
- `src/modules/send/tiers/health.service.ts` — Daily 30-day rolling-window `Prisma.Decimal` rate evaluation (Option B, all bounces, `send.health_min_messages = 7`), Q3 state-transition warning detection + outbox `send.health_warning` + post-commit owner/developer email, atomic auto-pause transaction + Q8 race-safe queued-message cancellation drain + post-commit owner email (`12.20`) & SMS, automatic tier upgrades (`trial -> starter`, `starter -> trusted` with 200 outcomes), and manual staff pause/resume/tier/Enterprise-limit operations.
- `src/modules/send/tiers/content-check.service.ts` — Worker-only pre-delivery content scanner (`blocklisted_link` [static + `DnsResolver.resolveA` URIBL], `scam_words` [EN+AR], `executable_attachment` [extension/double-ext/MIME/magic bytes], `new_account` [first 20 messages regardless of tier]) reading all config from `platform_settings`.
- `src/modules/send/tiers/review-queue.repository.ts` — Parameterized raw-SQL (`Prisma.sql`) repository for `review_queue` (`insertPending`, `findByMessageId`, `listForAdmin` joined with `send_messages`, `approveInTx` verifying `send_messages.status = 'queued'`, `rejectInTx` marking `send_messages.status = 'failed'`, `countSubmittedOrApprovedForTenant`).
- `src/modules/send/tiers/review-queue.service.ts` — Orchestrates flagging in worker, staff list/approve/reject with transactional `audit_log`, post-commit BullMQ enqueue on approve, and post-commit `ObjectStorage` payload deletion + BullMQ job removal on reject.
- `src/modules/send/tiers/admin-send.schemas.ts` — Strict Zod schemas for all `/admin/v1/send/*` endpoints.
- `src/modules/send/tiers/admin-send.controller.ts` — Thin Express controllers delegating to `healthService` and `reviewQueueService`.
- `src/modules/send/tiers/admin-send.routes.ts` — Express router mounted at `/admin/v1/send` with explicit `requireStaff`, `requireStaffCan(...)`, and `validate(...)`.
- **Unit, Route & Concurrency Tests:**
  - `src/modules/send/tiers/health.service.test.ts`
  - `src/modules/send/tiers/content-check.service.test.ts`
  - `src/modules/send/tiers/review-queue.service.test.ts`
  - `src/modules/send/tiers/admin-send.routes.test.ts`

### 5.2 Modified Files (Stage 2 Only)
- `prisma/schema/send.prisma` — Add `SendHealthAction`, `TierChangeReason`, `ReviewQueueStatus`, `SendHealthWindow`, `TierChange`, `ReviewQueue`; update `SendEvent` index; update `WebhookEventDispatch` & `WebhookDelivery` (`eventId BigInt?`, `healthWindowId String? @db.Char(36)`, symmetric unique indexes).
- `prisma/schema/identity.prisma` — Add back-relations on `Tenant` (`sendHealthWindows`, `tierChanges`, `reviewQueueItems`) and `StaffUser` (`tierChanges`, `reviewedQueueItems`).
- `prisma/README.md` — Document all hand-written CHECK constraints, plain `review_queue.message_id`, and `webhook_event_dispatches`/`webhook_deliveries` XOR CHECKs & symmetric unique indexes.
- `prisma/seed/platform.seed.ts` — Seed all deliverability settings (`send.pause_bounce_rate = 5`, `send.pause_complaint_rate = 0.3`, `send.warn_bounce_rate = 2`, `send.warn_complaint_rate = 0.1`, `send.health_window_days = 30`, `send.health_min_messages = 7`, `send.trusted_upgrade_days = 30`, `send.trusted_upgrade_min_messages = 200`, `send.new_account_review_count = 20`, content lists) and bilingual notification templates (`send.health_warning` email; `send.sending_paused` email `12.20` + sms).
- `src/modules/send/webhooks/webhook.schemas.ts` — Add `"account.health_warning"` to `WEBHOOK_EVENT_TYPES`.
- `src/modules/send/webhooks/webhook.repository.ts` — Support `healthWindowId` alongside `eventId` across `reserveAccountHealthWarningDispatches`, `loadDeliveryContext`, `listDeliveriesForEndpoint`, `createManualResendDispatch`, `claimDispatchForHttpAttempt`, `recordPreSocketSsrfFailure`, `findOrphanedEventDispatches`, `deleteOrphanedDispatch`, `recoverExpiredOrStaleDispatch`, and `findReconcileCandidates`.
- `src/modules/send/webhooks/webhook.service.ts` — Add `buildHealthWarningWebhookPayload(...)`, `fanOutHealthWarning(payload)`, and update `toDeliveryLogView` / `resendDelivery` for `account.health_warning`.
- `src/modules/send/tiers/tier.service.ts` — Remove hardcoded `100000` in `getTierRules()`; add trial owner verified-phone (`403 PHONE_NOT_VERIFIED`) & verified-email (`403 EMAIL_NOT_VERIFIED`) checks in `assertCanSend()`; extend `getAccount()` with tenant-scoped `lastHealthWindow` and `thresholds`.
- `src/modules/send/tiers/tier.repository.ts` — Support `tierSince` updates on `UpdateSendAccountData` and owner verification lookup delegation.
- `src/modules/send/emails/email.repository.ts` — Add `SELECT sending_paused FROM send_accounts WHERE tenant_id = ? FOR SHARE` check at start of `commitAcceptedMessages` (Q8 race closure); extend `finalizeClaimedMessageWithEvent` to accept `status: "cancelled"`; add `cancelQueuedMessagesBatchForTenant` and `cancelSingleQueuedMessage`; update `findQueuedMessagesForReconcile` to exclude `review_queue(pending|rejected)` and expose pause status.
- `src/modules/send/send.jobs.ts` — Add `runSendHealthEvaluation` (`send-health-check`) and `runSendTierUpgrades` (`send-tier-upgrades`); update `processSendDeliveryJob` (Q4 worker-only content check & review gate, Q8 `SENDING_PAUSED` -> fenced `cancelled` + pre-submit pause re-check); update `reconcileSendDelivery` (Pass 1 cancels paused `queued` messages & skips pending review; Pass 2 handles expired `sending` leases on paused accounts via `getSubmissionStatus()` probe); update `cleanupOrphanSendPayloads` (never delete payloads of pending-review messages); update `processWebhookDeliveryJob` & `reconcileWebhookDispatches` to handle `account.health_warning` dispatches cleanly.
- `src/modules/send/events/event.repository.ts` — Update `deleteExpiredBatch` so pending `review_queue` messages are never purged and `review_queue(status='approved')` rows are preserved (or handled cleanly so 20-message clearance is not lost on 3-day `send_free` retention).
- `src/modules/send/send.events.ts` — Subscribe to `domains.domain_verified` and `billing.payment_succeeded` (`trial -> starter`) and critically subscribe to `send.health_warning` (`webhookService.fanOutHealthWarning`).
- `src/modules/send/index.ts` — Export new services, job processors, constants, and `adminSendRoutes`.
- `src/apps/api.ts` — Mount `staffRouter.use("/send", adminSendRoutes)`.
- `src/apps/worker.ts` — Dispatch `SEND_HEALTH_CHECK_JOB` and `SEND_TIER_UPGRADE_JOB` on `QUEUE_NAMES.MAINTENANCE`.
- `src/core/queue/schedules.ts` — Register `send-health-check` (`15 0 * * *`, daily `00:15 UTC`) and `send-tier-upgrades` (`45 0 * * *`, daily `00:45 UTC`) on `maintenance`.
- `src/core/events/events.ts` — Add `"send.health_warning"` (`{ tenantId, healthWindowId, windowStart, windowEnd, bounceRate, complaintRate }`) to `DomainEvents`.
- `src/core/errors/{error-codes,messages.en,messages.ar}.ts` — Add new bilingual error codes/messages.
- `src/modules/identity/identity.public.ts` — Add `findTenantOwnerVerification(tenantId)` and `findTenantNamesByIds(tenantIds)`.
- `src/modules/domains/domains/domains.public.ts` — Add `hasSendableDomainForTenant(tenantId)`.
- `src/modules/billing/payments/payment.repository.ts` — Add `hasSucceededPaymentForTenant(tenantId)`.
- `src/integrations/dns/{dns-resolver.interface,public.resolver,fixture.resolver}.ts` — Add `resolveA(host)` for worker-only URIBL checks.

---

## 6. Integrations and Dependencies

### 6.1 Module Boundaries & Zero Circular Dependencies (`npm run check:circular` = 0)
All imports remain strictly downward per Architecture §5:
- `send` -> `platform` (`getSetting`, `notify`) — already exists.
- `send` -> `identity` (`auditService`, `findTenantOwnerUser`, `findActiveTenantUsersByRoles`, `findTenantOwnerVerification`, `findTenantNamesByIds`) — already exists.
- `send` -> `domains` (`hasSendableDomainForTenant`, `isDomainSendableForTenant`) — already exists.
- `send` -> `billing` (`paymentRepository.hasSucceededPaymentForTenant`) — already exists.
- `send` -> `integrations/dns` (`dnsResolver.resolveA`) — leaf integration.
- `send/tiers/health.service.ts` writes `outbox.add(tx, "send.health_warning", ...)` (core event bus); `send/send.events.ts` wires `send.health_warning` -> `webhookService.fanOutHealthWarning` — **zero direct import from `tiers/` into `webhooks/`**, keeping internal `send` sub-modules acyclic!
- `domains` and `billing` notify `send` strictly through outbox events (`domains.domain_verified`, `billing.payment_succeeded`).

---

## 7. Database and Prisma Schema Changes

*(Prepared in Stage 2 ONLY after explicit Stage 1 approval. Neither `prisma migrate deploy`, `prisma migrate dev`, `prisma generate`, nor `npm run db:seed` will be run during Stage 1 or Stage 2.)*

### 7.1 New Tables in `prisma/schema/send.prisma`
1. **`SendHealthWindow` (`@@map("send_health_windows")`)**:
   - `id CHAR(36) PK`, `tenant_id CHAR(36) FK -> tenants(id) ON DELETE CASCADE`, `window_start DATETIME(3)`, `window_end DATETIME(3)`, `bounce_rate DECIMAL(6,3)`, `complaint_rate DECIMAL(6,3)`, `action ENUM('none','warned','paused')`.
   - `UNIQUE INDEX send_health_windows_tenant_window_uq (tenant_id, window_start, window_end)` (matches daily 30-day UTC-midnight rolling boundaries).
   - `INDEX send_health_windows_tenant_window_end_idx (tenant_id, window_end, id)` (O(log n) lookup for latest window & Q3 preceding-window transition check).
   - Hand-written CHECKs:
     - `CHECK (window_end > window_start)`
     - `CHECK (bounce_rate >= 0 AND bounce_rate <= 100)`
     - `CHECK (complaint_rate >= 0 AND complaint_rate <= 100)`
2. **`TierChange` (`@@map("tier_changes")`, append-only)**:
   - `id CHAR(36) PK`, `tenant_id CHAR(36) FK -> tenants(id) ON DELETE CASCADE`, `from_tier ENUM(...)`, `to_tier ENUM(...)`, `reason ENUM('auto','manual_review','pause')`, `changed_by CHAR(36) NULL FK -> staff_users(id) ON DELETE RESTRICT ON UPDATE RESTRICT`, `created_at DATETIME(3) DEFAULT CURRENT_TIMESTAMP(3)`.
   - Indexes: `(tenant_id, created_at, id)`, `(changed_by)`.
   - Hand-written CHECKs:
     - `CHECK (reason <> 'manual_review' OR changed_by IS NOT NULL)`
     - `CHECK (reason = 'pause' OR from_tier <> to_tier)`
3. **`ReviewQueue` (`@@map("review_queue")`)**:
   - Exact 7 Schema Lessons columns: `id CHAR(36) PK`, `tenant_id CHAR(36) FK -> tenants(id) ON DELETE CASCADE`, `message_id CHAR(36) UNIQUE` *(plain column, ZERO SQL FK because `send_messages` is partitioned)*, `flags JSON`, `status ENUM('pending','approved','rejected') DEFAULT 'pending'`, `reviewed_by CHAR(36) NULL FK -> staff_users(id) ON DELETE RESTRICT ON UPDATE RESTRICT`, `reviewed_at DATETIME(3) NULL`.
   - Indexes: `UNIQUE (message_id)`, `(status, tenant_id, id)`, `(tenant_id, status, id)`, `(reviewed_by)`.
   - Hand-written CHECKs:
     - `CHECK (JSON_TYPE(flags) = 'ARRAY' AND JSON_LENGTH(flags) > 0)`
     - `CHECK ((status = 'pending' AND reviewed_by IS NULL AND reviewed_at IS NULL) OR (status IN ('approved','rejected') AND reviewed_by IS NOT NULL AND reviewed_at IS NOT NULL))`

### 7.2 Q2 Additive Changes to Customer Webhook Tables (`webhook_event_dispatches` & `webhook_deliveries`)
Designed from full inspection of `20261201180000_send_customer_webhooks/migration.sql` and `webhook.repository.ts`:
- **`webhook_event_dispatches`** (existing rows keep non-null `event_id` and `health_window_id = NULL`, 100% valid):
  - `MODIFY COLUMN event_id BIGINT NULL`
  - `ADD COLUMN health_window_id CHAR(36) NULL` (no SQL FK to `send_health_windows` so MySQL 8 allows the XOR CHECK constraint and avoids multi-path tenant `ON DELETE CASCADE` conflicts; referential integrity enforced in `webhook.repository.ts` + orphan sweeper).
  - `ADD CONSTRAINT webhook_event_dispatches_event_xor_chk CHECK ((event_id IS NOT NULL) <> (health_window_id IS NOT NULL))`
  - Preserve existing `UNIQUE (endpoint_id, event_id, fanout_marker)` and `UNIQUE (endpoint_id, event_id, active_key)` for email events.
  - Add symmetric unique indexes (closing the MySQL `NULL != NULL` uniqueness gap!):
    - `ADD UNIQUE INDEX webhook_event_dispatches_hw_fanout_once_uq (endpoint_id, health_window_id, fanout_marker)`
    - `ADD UNIQUE INDEX webhook_event_dispatches_hw_one_active_uq (endpoint_id, health_window_id, active_key)`
    - `ADD INDEX webhook_event_dispatches_health_window_id_idx (health_window_id)`
- **`webhook_deliveries`** (existing rows keep non-null `event_id` and `health_window_id = NULL`, 100% valid):
  - `MODIFY COLUMN event_id BIGINT NULL`
  - `ADD COLUMN health_window_id CHAR(36) NULL`
  - `ADD CONSTRAINT webhook_deliveries_event_xor_chk CHECK ((event_id IS NOT NULL) <> (health_window_id IS NOT NULL))`
  - Preserve existing `UNIQUE (endpoint_id, event_id, attempt)` for email deliveries.
  - Add symmetric unique index:
    - `ADD UNIQUE INDEX webhook_deliveries_endpoint_hw_attempt_uq (endpoint_id, health_window_id, attempt)`
    - `ADD INDEX webhook_deliveries_health_window_id_idx (health_window_id)`

### 7.3 Performance Index on `send_events`
- `ADD INDEX send_events_occurred_at_type_msg_idx (occurred_at, type, message_id)` on `send_events` for bounded 30-day rolling-window aggregation.

### 7.4 `send_messages` Unchanged (Q5 & Q8) & Tenant Scope
- Zero `ALTER TABLE` on partitioned `send_messages` (`SendMessageStatus` keeps existing `queued`, `failed`, `cancelled`).
- All 3 new tables have `tenant_id` (not added to `PLATFORM_GLOBAL_MODELS`). `WebhookEventDispatch` and `WebhookDelivery` remain in `PLATFORM_GLOBAL_MODELS` and are always scoped through tenant-owned `webhook_endpoints`, `send_messages`, or `send_health_windows`.

---

## 8. API Endpoints and Validation Changes

### 8.1 Modified Customer Endpoints
1. **`GET /api/v1/send/account`** (`requireAuth`, `requireStatus("full")`, `requireRole("owner", "developer")`):
   - Preserves all existing fields (`tenantId`, `tier`, `dailyLimit`, `sendingPaused`, `pausedReason`, `tierSince`, `aupAcceptedAt`, `currentDailyUsage`, `aupVersion`).
   - Adds:
     - `lastHealthWindow`: `{ windowStart, windowEnd, bounceRate, complaintRate, action } | null` (tenant's latest 30-day rolling window).
     - `thresholds`: `{ warnBounceRate, pauseBounceRate, warnComplaintRate, pauseComplaintRate }` (live from `platform_settings`).
2. **`POST/PATCH /api/v1/send/webhooks` & `POST/PATCH /v1/webhooks` (Q2):**
   - `events` array now accepts `"account.health_warning"` alongside the 8 existing `email.*` types (`WEBHOOK_EVENT_TYPES` = 9 values).
3. **`GET /api/v1/send/webhooks/:id/deliveries` & `POST /api/v1/send/webhooks/:id/deliveries/:deliveryId/resend` (Q2):**
   - Delivery log items surface `eventType: "account.health_warning"`, `eventId: "<healthWindowId>"`, `messageId: null`, and additive `healthWindowId: string | null`. Manual resend supports resending `account.health_warning` deliveries with the same `Idempotency-Key` and active-dispatch mutual exclusion rules.
4. **Customer-Visible Message Statuses (`GET /v1/emails/:id`, `GET /v1/emails`, `GET /api/v1/send/logs` — Q5 & Q8):**
   - While awaiting review (`review_queue.status = 'pending'`): returns `"queued"` (internal review flags/status are never exposed to customers).
   - After staff rejection (`review_queue.status = 'rejected'`): returns `"failed"` (never exposes internal content-filter triggers).
   - After auto-pause cancellation (Q8): returns existing `"cancelled"` status.

### 8.2 New Staff Endpoints (`/admin/v1/send/*`)
Mounted at `/admin/v1/send` in `src/apps/api.ts`; every route enforces `requireStaff` + `requireStaffCan(...)` + `.strict()` Zod validation, returning `{ success: true, data, pagination? }`:

| Method | Full Mounted Path | Staff Permission (`deliverability` + `super_admin`) | Validation (`.strict()`) | Purpose & Audit Action |
|---|---|---|---|---|
| `GET` | `/admin/v1/send/accounts` | `deliverability.monitor` | Query: `tier?`, `sendingPaused?` (`"true"\|"false"`), `q?`, `limit` (`1..100`, default `20`), `cursor?` | Screen `11.5`: list Send accounts with tenant name/status, pause state, `tierSince`, and latest 30-day `send_health_windows` rates. |
| `GET` | `/admin/v1/send/accounts/:tenantId` | `deliverability.monitor` | Params: `{ tenantId: uuid }` | Single Send account details + recent health windows (last 10) + recent tier changes (last 20). |
| `POST` | `/admin/v1/send/accounts/:tenantId/resume` | `sending.pause` | Params: `{ tenantId: uuid }`; Body: `{ reason: string (1..1000) }` | Clear `sending_paused = false`, `paused_reason = null`. Audit: `staff.send_resumed`. |
| `POST` | `/admin/v1/send/accounts/:tenantId/pause` | `sending.pause` | Params: `{ tenantId: uuid }`; Body: `{ reason: string (1..1000) }` | Manually pause sending, insert `tier_changes(reason='pause', changed_by=staffId)`, cancel remaining `queued` messages (subject to C3). Audit: `staff.send_paused`. |
| `PATCH` | `/admin/v1/send/accounts/:tenantId/tier` | `sending.pause` | Params: `{ tenantId: uuid }`; Body: `{ tier, dailyLimit?, reason (1..1000) }` | Manual tier change (`dailyLimit` required positive int for `enterprise`, omitted for non-enterprise). Same non-enterprise tier or unchanged Enterprise `dailyLimit` -> `409 TIER_UNCHANGED`. Already-Enterprise `dailyLimit` change -> update `daily_limit` + audit `staff.send_daily_limit_changed` (no `tier_changes` row, per Q7). Tier change -> `tier_changes(reason='manual_review', changed_by=staffId)` + audit `staff.send_tier_changed`. |
| `GET` | `/admin/v1/send/review-queue` | `review_queue.manage` | Query: `status?` (`pending\|approved\|rejected`, default `pending`), `tenantId?`, `limit` (`1..100`, default `20`), `cursor?` | List review queue items with tenant name, sender (`fromAddress`), recipients, `subject`, `flags`, `status`, `messageStatus`, `reviewedBy`, `reviewedAt`, `messageCreatedAt`. |
| `POST` | `/admin/v1/send/review-queue/:id/approve` | `review_queue.manage` | Params: `{ id: uuid }`; Body (optional): `{ note?: string (1..1000) }` | Lock `review_queue` -> verify `pending` & `send_messages.status === 'queued'` (else `409 MESSAGE_ALREADY_CANCELLED`) -> set `approved` + `reviewed_by` + `reviewed_at` + audit `staff.send_review_approved`; post-commit enqueue `deliver-email`. |
| `POST` | `/admin/v1/send/review-queue/:id/reject` | `review_queue.manage` | Params: `{ id: uuid }`; Body (optional): `{ reason?: string (1..1000) }` | Lock `review_queue` -> verify `pending` -> set `rejected` + `reviewed_by` + `reviewed_at` + update `send_messages.status = 'failed'` + audit `staff.send_review_rejected`; post-commit delete encrypted payload & remove any BullMQ job. |

---

## 9. Authentication, Authorization, Security, and Tenant Isolation

- **Customer routes:** `GET /api/v1/send/account` derives `tenantId` strictly from `req.ctx.actor.tenantId`, enforces `owner`/`developer` (`member` -> `403 INSUFFICIENT_ROLE`), and scopes `send_health_windows` lookup by `WHERE tenant_id = ?`. Account B never sees Account A's rates or pause reason.
- **Customer webhooks (`account.health_warning`):** Fan-out queries `webhook_endpoints WHERE tenant_id = ? AND enabled = 1 AND JSON_CONTAINS(events, JSON_QUOTE('account.health_warning'))`; delivery context verifies `healthWindow.tenantId === endpoint.tenantId`; SSRF guard (`validateAndResolveWebhookUrl`) + IP-pinned HTTPS + HMAC-SHA256 signing apply identically to email webhooks; payload contains zero PII or email bodies.
- **Public Send API (`POST /v1/emails`, `/batch`):** `assertCanSend` rejects paused accounts (`403 SENDING_PAUSED`) and trial accounts lacking verified owner phone (`403 PHONE_NOT_VERIFIED`) or verified owner email (`403 EMAIL_NOT_VERIFIED`); `commitAcceptedMessages` re-checks `send_accounts.sending_paused FOR SHARE` inside the commit TX.
- **Staff routes (`/admin/v1/send/*`):** `requireStaff` rejects unauthenticated (`401`) and customer JWTs (`403`); `requireStaffCan(...)` allows strictly `deliverability` and `super_admin` (`support`, `finance`, `sales` -> `403 FORBIDDEN`). Every state change records an immutable `audit_log` row inside the DB transaction (`BR-21`, `FR-ADM-02`).
- **PII & Redaction:** Review queue responses and audit entries never include raw email bodies, decrypted attachments, webhook secrets, or recipient PII beyond standard sender/subject metadata shown to authorized deliverability staff.

---

## 10. Concurrency Risks, Invariants, Locking, Constraints, and Retry Strategy

### 10.1 Core Concurrency Matrix

| Shared Resource & Invariant | Race Condition | Row Locks & Lock Order | DB Constraints | Idempotency & Retry Safety |
|---|---|---|---|---|
| `send_accounts` pause / resume / tier / limit | Concurrent health auto-pause, staff resume, staff manual tier change, and auto-upgrade could conflict or double-insert `tier_changes`. | `SELECT ... FROM send_accounts WHERE tenant_id = ? FOR UPDATE` FIRST in every mutating TX. | `send_accounts` PK `(tenant_id)`; `tier_changes` CHECKs (`changed_by` on `manual_review`, `from_tier <> to_tier` except `pause`). | Auto-pause checks `sending_paused` under lock; auto-upgrades re-check `tier` & `!sending_paused` under lock; Enterprise limit edit skips `tier_changes` insert. |
| `send_health_windows` daily rolling window + Q3 Warning entry | Overlapping cron ticks or manual re-runs on the same UTC day could insert duplicate windows or fire duplicate Warning emails/webhooks. | `withSendSystemLock("send_health_check")` (`system_locks` `FOR UPDATE NOWAIT`) + per-tenant `send_accounts FOR UPDATE` before reading preceding window and inserting current window. | `UNIQUE (tenant_id, window_start, window_end)`, `CHECK (window_end > window_start)`, `CHECK (bounce_rate BETWEEN 0 AND 100)`, `CHECK (complaint_rate BETWEEN 0 AND 100)`. | Aligned UTC-midnight `(windowStart, windowEnd)` + `UNIQUE` key makes same-day re-runs a no-op; `outbox.add(tx, "send.health_warning")` is atomic with the transition row; `notify()` `dedupeKey` keyed by `healthWindowId`. |
| `webhook_event_dispatches` & `webhook_deliveries` (`account.health_warning`) | Retried outbox relay, concurrent worker delivery, concurrent manual resend, or endpoint disable. | Existing canonical webhook lock order preserved: `(1) tenants` -> `(2) webhook_endpoints` -> `(3) webhook_event_dispatches` -> `(4) webhook_deliveries`. | XOR CHECKs `(event_id IS NOT NULL) <> (health_window_id IS NOT NULL)`; `UNIQUE (endpoint_id, health_window_id, fanout_marker)`; `UNIQUE (endpoint_id, health_window_id, active_key)`; `UNIQUE (endpoint_id, health_window_id, attempt)`. | `INSERT IGNORE` on `hw_fanout_once_uq` prevents duplicate automatic fan-out; `claim_token` + heartbeat lease fencing + `reconcileWebhookDispatches` prevent duplicate concurrent attempts. Delivery is at-least-once on post-socket crash. |
| `review_queue` single decision & worker flagging | Simultaneous staff Approve + Reject; worker crash between `review_queue` insert and claim release; staff Approve racing with auto-pause cancellation. | Lock `review_queue` row (`FOR UPDATE`) -> `send_messages` row (never reversed). In worker flagging: insert `review_queue(pending)` + release `send_messages` claim in ONE TX. | `UNIQUE (message_id)`, `CHECK (flags non-empty)`, `CHECK (reviewed_by/reviewed_at iff decided)`. | Approve verifies `review_queue.status === 'pending'` AND `send_messages.status === 'queued'`; Reject transitions `send_messages` to `'failed'`; loser gets `409 REVIEW_ITEM_ALREADY_DECIDED`. |

*(Note: Mail InnoDB lock ordering `L1..L8` is unaffected because Send tables do not join Mail routing/mailbox transactions.)*

### 10.2 Q8 Race-Safe Auto-Pause Cancellation Design (Lock Order & Fencing)

To cancel all remaining unsubmitted messages on auto-pause without corrupting in-flight MTA submissions or deadlocking with `POST /v1/emails`:

1. **Canonical Send Lock Order (zero deadlock cycle):**
   `send_accounts` -> `send_idempotency` -> `send_messages` -> `send_usage_daily`
   - `commitAcceptedMessages` (`email.repository.ts`): acquires `SELECT sending_paused FROM send_accounts WHERE tenant_id = ? FOR SHARE` as its **first** statement inside the commit transaction. If `sending_paused === 1`, it rolls back and throws `403 SENDING_PAUSED` (releasing pre-commit Redis reservation & payload). This closes the race where an API request passed pre-flight `assertCanSend` milliseconds before auto-pause committed!
   - Auto-pause transaction: acquires `SELECT ... FROM send_accounts WHERE tenant_id = ? FOR UPDATE` FIRST, sets `sending_paused = true`, `paused_reason`, writes `send_health_windows(paused)`, `tier_changes(pause)`, `audit_log`, and commits.
2. **Batched `queued` Message Cancellation Drain (strictly `status = 'queued'`):**
   - Immediately after the pause transaction commits (and also during `reconcileSendDelivery` Pass 1 as crash recovery!), run a cursor-paginated drain loop (`batch = 500`):
     - `SELECT id, created_at FROM send_messages WHERE tenant_id = ? AND status = 'queued' ORDER BY created_at ASC, id ASC LIMIT 500 FOR UPDATE`
     - `UPDATE send_messages SET status = 'cancelled', claim_token = NULL, claimed_until = NULL WHERE tenant_id = ? AND (id, created_at) IN (...) AND status = 'queued'`
   - Strictly targets `status = 'queued'` (NEVER blindly overwrites `status = 'sending'`).
   - After each committed batch:
     - Best-effort remove each cancelled message's BullMQ job (`queue.getJob(id)?.remove()`).
     - Delete each cancelled message's encrypted payload (`emailPayloadStore.delete(tenantId, id)`).
3. **Worker Claimed / Pre-Submit Race (`status = 'sending'` before `MailServer.submit`):**
   - In `processSendDeliveryJob`:
     - **Gate 1 (preflight):** `tiers.assertCanSend(tenantId)` throws `AppError("SENDING_PAUSED", 403)` -> instead of `finalizePermanentFail("failed")`, call `finalizeClaimedMessageWithEvent({ ..., claimToken, status: "cancelled" })` (fenced by `WHERE status = 'sending' AND claim_token = ?`), delete payload if `affected === 1`, and return cleanly without submitting or retrying.
     - **Gate 2 (mandatory pre-submit re-check):** Immediately after `ObjectStorage.get`, content check, and the `>= 90s` lease gate — right before `MailServer.submit()` — re-read `send_accounts.sending_paused`. If `true`, execute the exact same `claim_token`-fenced transition to `'cancelled'` + payload deletion and return without calling `MailServer.submit()`.
4. **Worker Mid-Submission Race (`status = 'sending'` inside `MailServer.submit`):**
   - If the worker has already entered `MailServer.submit()`:
     - **MTA accepts:** `finalizeSent` commits `status = 'sent'` (fenced by `claim_token`). Already-accepted mail cannot be recalled retroactively and is accurately recorded as `sent`.
     - **MTA transiently rejects (`transient_not_accepted`):** `handleRetryableFailure` releases claim back to `queued`. On the next worker pick-up or `reconcileSendDelivery` Pass 1, `sending_paused = true` cancels it immediately (`status = 'cancelled'`, payload deleted) without a second `MailServer.submit()`.
     - **Ambiguous crash / `outcome_unknown` (expired 5-min `sending` lease):** `reconcileSendDelivery` Pass 2 probes `MailServer.getSubmissionStatus(messageId)`:
       - `accepted` -> finalize `'sent'` (fenced by `claim_token`), delete payload.
       - `not_found` (confirmed never accepted) -> when `send_accounts.sending_paused = true`, finalize `'cancelled'` (fenced by `claim_token`), delete payload, remove BullMQ job.
       - `unknown` (MTA unreachable or probe unsupported) -> when `send_accounts.sending_paused = true`, **never re-enqueue for a duplicate submit**; finalize `'failed'` (or `'cancelled'` per C4), delete payload, and emit alert `send_pause_ambiguous_inflight` (residual ambiguity honestly documented).
5. **Reconciler & Orphan Cleaner Convergence:**
   - `reconcileSendDelivery` Pass 1 checks whether the queued message's tenant has `send_accounts.sending_paused = true`: if so, cancels the `queued` row (`status = 'cancelled'`), deletes its encrypted payload, and removes its BullMQ job instead of re-enqueueing it. Thus even if the health job crashes right after setting `sending_paused = true` and before draining all batches, every remaining `queued` message still converges to `cancelled` safely within 1 minute and ZERO queued messages can be submitted!
   - `cleanupOrphanSendPayloads` already treats `'cancelled'` as terminal (`TERMINAL_MESSAGE_STATUSES`), cleaning up any payload whose post-commit `store.delete` failed transiently after the 60-minute grace window.

---

## 11. Error Handling, Logging, and Background-Job Behavior

### 11.1 New Bilingual Error Codes (`ar` + `en`)
- `PHONE_NOT_VERIFIED` (`403`) — Trial Send account requires a verified owner phone number.
- `SENDING_NOT_PAUSED` (`409`) — Staff attempted to resume an account that is not currently paused.
- `SENDING_ALREADY_PAUSED` (`409`) — Staff attempted to manually pause an account that is already paused.
- `TIER_UNCHANGED` (`409`) — Manual tier change targeted the current tier (or identical Enterprise `dailyLimit`).
- `REVIEW_ITEM_NOT_FOUND` (`404`) — Unknown review queue ID.
- `REVIEW_ITEM_ALREADY_DECIDED` (`409`) — Review queue item was already approved or rejected.
- `MESSAGE_ALREADY_CANCELLED` (`409`) — Staff attempted to approve a review queue item whose message was already cancelled (e.g., by auto-pause or customer cancellation).

### 11.2 Scheduled & Event-Driven Background Jobs
1. **`send-health-check`** (`QUEUE_NAMES.MAINTENANCE`, **`15 0 * * *` — daily at `00:15 UTC`**):
   - Single-runner `withSendSystemLock("send_health_check", ...)`.
   - Rolling 30-day UTC window `[D-30d 00:00:00.000Z, D 00:00:00.000Z)`.
   - Cursor-pages `send_accounts` (batch 100); skips accounts with 0 events in the window.
   - Evaluates Option B recipient-level rates (`Prisma.Decimal`) with `send.health_min_messages = 7` gate.
   - Handles `'none'`, Q3 state-transition `'warned'` (atomic `outbox` `send.health_warning` + post-commit owner/developer email), and `'paused'` (atomic pause + Q8 batched `queued` cancellation drain + post-commit owner email `12.20` & SMS).
2. **`send-tier-upgrades`** (`QUEUE_NAMES.MAINTENANCE`, **`45 0 * * *` — daily at `00:45 UTC`**):
   - Single-runner `withSendSystemLock("send_tier_upgrades", ...)`.
   - Evaluates `starter -> trusted` (30 days at `starter`, `>= 200` delivered/bounced recipient outcomes, `< 2%` bounce, `< 0.1%` complaint, zero `paused` windows in 30 days, not paused) AND acts as an idempotent daily safety-net sweep for `trial -> starter`.
3. **Domain Event Listeners (`src/modules/send/send.events.ts`):**
   - `domains.domain_verified` (non-critical) -> `healthService.tryAutoUpgradeTrialToStarter(payload.tenantId)`.
   - `billing.payment_succeeded` (non-critical) -> `healthService.tryAutoUpgradeTrialToStarter(payload.tenantId)`.
   - `send.health_warning` (**critical**, `subscribeCritical`) -> `webhookService.fanOutHealthWarning(payload)` (exact same outbox durability as `send.event_created`).
4. **Delivery Worker (`processSendDeliveryJob`), Reconciler (`reconcileSendDelivery`), Webhook Worker (`processWebhookDeliveryJob`, `reconcileWebhookDispatches`), Orphan Cleanup & Retention:**
   - Updated as detailed in Sections 5.2, 7.2, and 10.2.

---

## 12. Automated Testing Strategy

All Stage 2 unit, route, and concurrency tests run with repository mocks/in-memory stores and `FixtureDnsResolver` (no live MySQL migration, `prisma generate`, or Redis mutation during Stage 2). Real MySQL CHECK constraint / generated-column / migration tests are deferred to a separately approved Pre-PR Verification Gate.

### 12.1 Required Jest Test Coverage
1. **Health Monitoring, 30-Day Rolling Window & Q3 State-Transition Warnings (`health.service.test.ts`):**
   - Exact 30-day UTC-midnight boundaries (`[D-30d 00:00:00.000Z, D 00:00:00.000Z)`), running twice on the same day is a no-op.
   - Option B formulas: all bounces (`hard + soft`) over `delivered + bounced`; `complaints / delivered` clamped to `100.000` when `delivered = 0 && complaints > 0` and `0.000` when `complaints = 0`.
   - Minimum volume gate (`send.health_min_messages = 7`): `< 7` messages with high bounce rate records `action = 'none'` (no warn, no pause); `>= 7` messages evaluates thresholds.
   - `> 5%` bounce or `> 0.3%` complaint -> atomic pause (`send_accounts`, `send_health_windows(paused)`, `tier_changes(pause)`, `audit_log`), Q8 cancellation drain triggered, post-commit 1 owner Email (`12.20`) + 1 owner SMS.
   - `>= 2%` bounce or `>= 0.1%` complaint (within pause limits) -> `action = 'warned'`, no pause; Q3 transition tests:
     - `none -> warned`: emails owner + active developers AND writes `outbox("send.health_warning")`.
     - `warned -> warned` (next day): writes `send_health_windows(warned)` history row ONLY — zero emails, zero outbox/webhooks!
     - `warned -> none -> warned`: re-entry sends fresh warning email + fresh `outbox("send.health_warning")`!
     - `warned -> paused -> (resumed) -> warned`: re-entry sends fresh warning!
   - Dynamic `platform_settings` threshold change takes effect immediately; missing setting throws `500 CONFIGURATION_ERROR`; Decimal boundary precision (`2.000%`, `5.000%` vs `5.001%`, `0.100%`, `0.300%` vs `0.301%`).
2. **Q2 Customer Webhook `account.health_warning` (`webhook.service.test.ts`, `webhook.worker.test.ts`, `webhook.routes.test.ts`):**
   - Subscribe/update endpoint with `"account.health_warning"` on both `/api/v1/send/webhooks` and `/v1/webhooks`.
   - `send.health_warning` critical listener fans out `pending_enqueue` rows (`INSERT IGNORE` idempotent) and enqueues BullMQ jobs.
   - `processWebhookDeliveryJob` builds exact sanitized `account.health_warning` JSON payload, signs with HMAC-SHA256 (`X-MailReal-Event-Type: account.health_warning`), enforces SSRF guard + IP pinning, retries up to 5 times, and records `webhook_deliveries` with `health_window_id`.
   - `GET /api/v1/send/webhooks/:id/deliveries` lists `account.health_warning` attempts cleanly; `POST .../resend` replays them with `Idempotency-Key` & active-dispatch exclusion; `reconcileWebhookDispatches` recovers expired leases and does NOT falsely delete valid `health_window_id` dispatches as orphaned `send_events`.
3. **Q8 Auto-Pause Cancellation & Concurrency Races (`health.service.test.ts`, `send.jobs.test.ts`, `email.service.test.ts`):**
   - Auto-pause cancels all `queued` messages in batches -> `status = 'cancelled'`, removes BullMQ jobs, deletes encrypted payloads, does NOT refund daily quota.
   - Claimed pre-submit worker (`status = 'sending'` before `MailServer.submit`): Gate 1 (`assertCanSend` `SENDING_PAUSED`) AND Gate 2 (pre-submit re-check after `ObjectStorage.get`/URIBL) both transition via `claim_token` fence to `'cancelled'`, delete payload, and NEVER call `MailServer.submit()`.
   - Worker already inside `MailServer.submit()` when auto-pause commits: auto-pause does NOT overwrite `sending` row; accepted submission finalizes `'sent'`; transient failure releases to `queued` and is cancelled on next tick.
   - Concurrent `POST /v1/emails` racing with auto-pause: `send_accounts FOR SHARE` in `commitAcceptedMessages` rejects with `403 SENDING_PAUSED` after pause commits.
   - `reconcileSendDelivery` Pass 1 cancels paused `queued` messages (deletes payload, removes job) instead of re-enqueueing; Pass 2 on expired `sending` lease probes `getSubmissionStatus()` (`accepted -> sent`, `not_found -> cancelled`, `unknown -> failed` + alert, never re-enqueued).
   - Customer `GET /v1/emails/:id` shows `"cancelled"` for auto-pause-cancelled messages.
4. **Tier Preconditions & Automatic/Manual Upgrades (`tier.service.test.ts`, `health.service.test.ts`, `send.events.test.ts`):**
   - Trial owner unverified phone -> `403 PHONE_NOT_VERIFIED`; unverified email -> `403 EMAIL_NOT_VERIFIED`; `getTierRules("enterprise")` returns `dailyLimit: null` (no `100000`).
   - `trial` + sendable domain + any succeeded payment -> `starter` (`daily_limit` from setting, `tier_changes(auto)`); idempotent on repeat; paused account not upgraded.
   - `starter` 30+ days + `>= 200` delivered/bounced outcomes + clean rates + zero `paused` windows -> `trusted`; `199` outcomes stays `starter`; `< 30` days or dirty rates or paused window stays `starter`.
   - Manual tier change: `enterprise` requires `dailyLimit` (`422` if missing); already-`enterprise` with new `dailyLimit` updates `daily_limit` + audits `staff.send_daily_limit_changed` with NO `tier_changes` insert; same non-enterprise tier or unchanged Enterprise `dailyLimit` -> `409 TIER_UNCHANGED`.
5. **Q4/Q5 Worker Content Checks & Review Queue (`content-check.service.test.ts`, `review-queue.service.test.ts`, `send.jobs.test.ts`):**
   - All 4 checks run in `processSendDeliveryJob` (zero checks in `POST /v1/emails`): executable attachment (`.exe`, `.pdf.exe`, MIME, MZ/ELF magic bytes), EN+AR scam words, static blocklisted domain, worker `FixtureDnsResolver.resolveA` URIBL hit, and `new_account` (`< 20` submitted/approved messages regardless of tier, including `starter`!).
   - Flagged message -> `review_queue(pending)`, `send_messages.status` stays `'queued'`, `MailServer.submit` NOT called; reconciler & orphan cleaner skip it; customer `GET /v1/emails/:id` returns `"queued"` with zero internal review leakage.
   - Staff approve -> `status = 'approved'`, `reviewed_by`, `reviewed_at`, `audit_log`, enqueues `deliver-email` -> worker sees `approved` and submits; approving an auto-pause-cancelled message -> `409 MESSAGE_ALREADY_CANCELLED`.
   - Staff reject -> `status = 'rejected'`, `send_messages.status = 'failed'`, payload deleted, never delivered; concurrent approve/reject -> `409 REVIEW_ITEM_ALREADY_DECIDED`.
6. **Routes, RBAC & Tenant Isolation (`admin-send.routes.test.ts`, `tier.routes.test.ts`):**
   - `deliverability` and `super_admin` -> `200`; `support`, `finance`, `sales`, and customer users (incl. `member`) -> `403`.
   - Staff resume restores sending + writes `audit_log`; Account B's `GET /api/v1/send/account` never leaks Account A's `lastHealthWindow` or `pausedReason`.
   - Bilingual `ar`/`en` errors & `.strict()` validation (`422`).
7. **Permitted Stage 2 Verification Commands:**
   - `npx prisma validate`, `npm run check:circular`, `npm run lint`, `npm run typecheck`, `npm test -- src/modules/send`.

---

## 13. Documentation Deliverables (Stage 2, After Code & Tests)

1. `AGENT/features/send-deliverability/IMPLEMENTATION_REPORT.md` — Full report with mandatory sections (Questions & Answers, Problems Encountered & Resolutions, Decisions & Changes History, All Changes & Modifications History, executed vs. blocked checks, Known Limitations including `send.log_retention_days` 3d/14d interaction and `outcome_unknown` residual race).
2. `AGENT/PR/send-deliverability.md` — Standardized 10-section PR description per `AGENT/TASK_INSTRUCTIONS.md` §11.1.
3. `AGENT/api/testing/send-tiers-api.md` (updated), `AGENT/api/testing/send-webhooks-api.md` (updated for `account.health_warning`), and `AGENT/api/testing/admin-send-api.md` (new).
4. `AGENT/project-context/` — Targeted updates to `API_ARCHITECTURE.md`, `DATABASE_ARCHITECTURE.md`, `BACKGROUND_JOBS_AND_EVENTS.md`, `MODULE_DEPENDENCIES.md`, `NOTIFICATIONS.md`, and `KNOWN_LIMITATIONS_AND_RISKS.md`.
5. `docs/postman/Mail-Real all team.postman.json` — Minimal additive updates for modified `GET /api/v1/send/account`, `account.health_warning` webhook examples, and new `/admin/v1/send/*` endpoints, validated as valid JSON while preserving existing team/uncommitted changes.

---

## 14. Implementation Order and Dependencies

1. **Schema, Migration & Seeds (source files only — NOT executed in Stage 2):**
   - Update `prisma/schema/send.prisma`, `prisma/schema/identity.prisma`, `prisma/README.md`; prepare `prisma/migrations/<ts>_send_health_tier_changes_review_queue/migration.sql` (new tables + `send_events` index + Q2 webhook table extensions); update `prisma/seed/platform.seed.ts`.
2. **Core Errors, Domain Events & Cross-Module Public Helpers:**
   - Add bilingual error codes/messages (`src/core/errors/*`) and `"send.health_warning"` (`src/core/events/events.ts`).
   - Add `identity.public.ts` (`findTenantOwnerVerification`, `findTenantNamesByIds`), `domains.public.ts` (`hasSendableDomainForTenant`), `payment.repository.ts` (`hasSucceededPaymentForTenant`), and `DnsResolver.resolveA`.
3. **Q2 Customer Webhook Extension (`account.health_warning`):**
   - Update `webhook.schemas.ts`, `webhook.repository.ts`, `webhook.service.ts`, and webhook worker/reconciler in `send.jobs.ts`.
4. **Tier Service Hardening:**
   - Update `tier.service.ts` & `tier.repository.ts` (remove `100000`, add trial owner phone/email verification in `assertCanSend`, add `lastHealthWindow` + `thresholds` to `getAccount`).
5. **Q8 Delivery Repository & Worker Fencing + Q4/Q5 Content Check & Review Queue:**
   - Update `email.repository.ts` (`send_accounts FOR SHARE` in `commitAcceptedMessages`, `cancelled` support in `finalizeClaimedMessageWithEvent`, `cancelQueuedMessagesBatchForTenant`, review/pause-aware `findQueuedMessagesForReconcile`) and `event.repository.ts` (retention protection for `review_queue`).
   - Implement `content-check.service.ts`, `review-queue.repository.ts`, and `review-queue.service.ts`.
   - Integrate worker content check, review gate, and Q8 pause cancellation/fencing into `processSendDeliveryJob`, `reconcileSendDelivery`, and `cleanupOrphanSendPayloads`.
6. **Q1/Q3/Q6/Q7 Health & Tier-Upgrade Engine:**
   - Implement `health.repository.ts` and `health.service.ts` (30-day rolling Option B evaluation, `send.health_min_messages = 7`, Q3 transition warning, atomic auto-pause + Q8 drain + Email `12.20`/SMS, `trial -> starter`, `starter -> trusted` with 200 outcomes, staff pause/resume/tier/Enterprise-limit).
7. **Worker Schedules, Event Listeners & Admin HTTP Routes:**
   - Wire `send.events.ts`, `schedules.ts`, `worker.ts`, and `admin-send.{schemas,controller,routes}.ts` + mount `/admin/v1/send` in `api.ts`.
8. **Tests, Static Checks & Documentation:**
   - Write/update all Jest unit, route, webhook, and concurrency suites; run `npx prisma validate`, `npm run check:circular`, `npm run lint`, `npm run typecheck`, `npm test`; author documentation deliverables; stop before Pre-PR Gate / Stage 3.

---

## 15. Known Limitations and External Dependencies

1. **Log Retention vs. 30-Day `send_events` Window (`C2`):** `send.log_retention_days` is currently seeded as `3` days (`send_free`) and `14` days (`starter`), while `send_usage_daily` does not count soft bounces (`usageCounterFor` counts hard bounces only). Until retention is extended or soft-bounce aggregates are persisted separately, 30-day `send_events` queries for `send_free` and `starter` accounts see only the retained window.
2. **Delivery Provider Semantics (At-Least-Once):** Neither SMTP/SMS (`notify()`) nor customer HTTP webhooks (`QUEUE_NAMES.WEBHOOKS`) can guarantee provider-level exactly-once delivery if a worker process crashes strictly after socket transmission and before committing the DB update; DB constraints and `dedupeKey`s guarantee at-most-once logical dispatch creation and safe retries.
3. **Ambiguous In-Flight Submission During Auto-Pause (`C4`):** If a delivery worker crashes mid-`MailServer.submit()` on an auto-paused account and `MailServer.getSubmissionStatus()` is unavailable or returns `"unknown"`, the platform cannot prove whether the downstream MTA accepted the message; the reconciler will not re-enqueue while paused and surfaces an alert rather than risking duplicate submission.
4. **External Adapters & Pre-PR Verification Gate:** Real MySQL 8.0.16+ CHECK enforcement, `webhook_event_dispatches`/`webhook_deliveries` XOR CHECKs and symmetric unique indexes, `prisma generate`, live Redis/BullMQ schedules, and live MTA/DNSBL adapters remain unverified during Stage 2 and require a separately approved Pre-PR Verification Gate.

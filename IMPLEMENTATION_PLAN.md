# Send Deliverability: Health Monitoring, Auto-Pause, Tier Upgrades & Review Queue — Implementation Plan

**Feature folder:** `AGENT/features/send-deliverability/`  
**Target modules:** `src/modules/send/tiers/` (health, tier changes, content check, review queue, admin routes) + `src/modules/send/webhooks/` (`account.health_warning`) + `src/modules/send/events/` (`send_health_daily` & `send_health_message_days` atomic aggregation) + `src/modules/send/send.jobs.ts` + `src/modules/send/send.events.ts` + `/admin/v1/send` routes  
**Stage:** Stage 1 — Finalized Plan (All Q1–Q8, C1–C4, and U1-A/U1-B Decisions Confirmed; Zero Open Questions Remaining; NO code, schema, migration, seed, database, Redis, Postman, or Git branch changes have been executed)  
**Revision:** **Rev. 4 (Finalized)** (2026-12-02) — fixes C1 exact rolling-window distinct-message counting via `send_health_message_days`, confirms **U1-A = A2** (warn immediately at `>= 7` distinct messages; defer automatic Health Window pause until 30-day observable data coverage is met) and **U1-B = B1** (defer automatic `starter -> trusted` upgrade until BOTH 30-day observable data coverage AND 30-day Health Window monitoring coverage plus Q6 criteria are met), and clarifies that no production environment exists today (current DB contains synthetic/fake test data only; zero historical production recovery required).

### Revision History

| Revision | Date | Summary of Changes |
|---|---|---|
| **Rev. 1** | 2026-12-02 | Initial Stage 1 implementation plan after BRD v1.8, Schema Lessons, Architecture, Desktop UI, and codebase review; surfaced Q1–Q8. |
| **Rev. 2** | 2026-12-02 | Incorporated confirmed user decisions Q1–Q8 (30-day rolling Option B rates, `account.health_warning` customer webhook, state-transition warnings, worker-side content checks, review statuses, auto-upgrades, Enterprise limit edits, pause cancellation); surfaced C1–C4. |
| **Rev. 3** | 2026-12-02 | Incorporated confirmed user decisions C1–C4 (`send_health_daily` durable 30-day aggregates, unified Auto-Pause and Manual Staff Pause cancellation drain, C4 `unknown` expired-lease handling). |
| **Rev. 4** | 2026-12-02 | Corrected C1 to count exact distinct messages with `>= 1` qualifying outcome inside `[D-30d, D)` via `send_health_message_days` (eliminating earliest-outcome-day exclusion bug) with focused edge-case coverage; clarified C2 backfill scope without historical recovery or retention changes; surfaced partial-window coverage decisions `U1-A` and `U1-B`. |
| **Rev. 4 (Finalized)** | 2026-12-02 | Recorded confirmed user decisions **U1-A = A2** and **U1-B = B1** (keeping 30-day observable data coverage and 30-day Health Window monitoring coverage explicitly distinct); corrected environment assumptions to reflect that no production environment exists yet and current DB data is synthetic test data only; closed all open questions. |

---

## 1. Scope, Requirements, and Acceptance Criteria

### 1.1 Business Goal
Protect Mail Real Send IP/domain reputation automatically through software rules rather than manual tracking (BRD §11.2):
1. **Health Monitoring, Durable 30-Day Aggregates, State-Transition Warnings & Auto-Pause (`FR-DLV-02`, `UC-06`, `§14.3`, `§24`):**
   - Maintain a durable, per-tenant daily deliverability aggregate table (`send_health_daily`: `delivered`, `hard_bounced`, `soft_bounced`, `complained`) alongside a compact rolling-window distinct-message index (`send_health_message_days`: `(tenant_id, day, message_id)`), both updated atomically inside `DeliveryResultService.apply()` with `send_events` and `send_usage_daily`. This preserves complete 30-day rolling counts **without breaking BRD §12.4 per-plan log retention** (`3` days on `send_free`, `14` days on `starter`) and **without altering Schema Lessons `send_usage_daily`**.
   - A daily scheduled maintenance job (`send-health-check`, once daily at `00:15 UTC`) computes each Send account's recipient-level bounce and complaint rates over the **rolling 30-day UTC window** `[D-30d 00:00:00.000Z, D 00:00:00.000Z)` from `send_health_daily`.
   - **Minimum volume eligibility gate (`C1`):** Evaluate warn/pause thresholds only when **distinct messages with at least one qualifying outcome (`delivered`, `bounced` [hard or soft], or `complained`) strictly inside the exact rolling 30-day UTC window `[D-30d, D)`** `>= send.health_min_messages` (`7` in `platform_settings`), queried exactly from `send_health_message_days` (`COUNT(DISTINCT message_id)`, never relying on earliest-outcome-day attribution). Rates themselves remain **recipient-level** (`all_bounces / (delivered + bounced) * 100`, `complaints / delivered * 100`). Below `7` distinct qualifying messages (when traffic exists), persist `send_health_windows(action = 'none')` without warning or pausing.
   - **Warning (`bounce_rate >= 2%` OR `complaint_rate >= 0.1%`, within pause limits, OR pause threshold breached while automatic pause is deferred under `U1-A = A2`):** Persist `send_health_windows(action = 'warned')`. Notify owner + active developers by email AND deliver the **`account.health_warning`** customer HTTP webhook **only on state transition into Warning** (not daily while continuously in Warning; re-notify only after leaving Warning and entering it again).
   - **Auto-Pause (`bounce_rate > 5%` OR `complaint_rate > 0.3%`, subject to `U1-A = A2` 30-day observable data coverage):** Deferred until the account has sufficient 30-day observable data coverage (`send.health_tracking_started_at` + plan coverage calculation, preserving warning evaluation during deferral). Once 30-day observable data coverage is met, execute the shared race-safe pause & cancellation flow (`pauseAccountAndCancelQueued`): atomically set `send_accounts.sending_paused = true` + `paused_reason`, write `send_health_windows(action = 'paused')`, `tier_changes(reason = 'pause')`, and `audit_log`; **cancel all remaining unsubmitted `queued` messages** (`status = 'cancelled'`, removing pending BullMQ jobs and deleting encrypted payloads, with `claim_token` fencing for `sending` messages); post-commit notify owner by email (`12.20`) and SMS.
   - All thresholds and operational numbers live in `platform_settings` (never hardcoded).
2. **Automatic & Manual Tier Changes (`FR-DLV-01`, `§11.2`):**
   - Enforce trial owner verified phone (`403 PHONE_NOT_VERIFIED`) and verified email (`403 EMAIL_NOT_VERIFIED`) in `assertCanSend`.
   - Remove the hardcoded `100000` fallback in `getTierRules()`.
   - Automatically upgrade `trial -> starter` when the tenant has a sendable domain AND **any succeeded payment** (`payments.status = 'succeeded'`), triggered by `domains.domain_verified` and `billing.payment_succeeded` (plus daily sweep safety net), never upgrading a paused account.
   - Automatically upgrade `starter -> trusted` once the account satisfies **`U1-B = B1`** (BOTH full **30-day observable data coverage** AND full **30-day Health Window monitoring coverage**) AND all Q6 criteria: 30 days at `starter`, **at least 200 delivered/bounced recipient outcomes** (`send.trusted_upgrade_min_messages = 200`, read from durable `send_health_daily`), aggregate bounce rate `< 2%`, aggregate complaint rate `< 0.1%`, zero `paused` health windows during those 30 days, and not currently paused. Manual staff promotion remains available at any time.
   - Keep `enterprise` strictly manual; expose audited `/admin/v1/send/*` staff endpoints for tier changes (including Enterprise `dailyLimit` updates on already-Enterprise accounts without violating `tier_changes` CHECKs), **manual pause (using the exact same Q8 cancellation drain as Auto-Pause)**, resume, and account health visibility (`§5.2`, `BR-21`, `FR-ADM-02`).
3. **Worker-Side Content Check & Review Queue (`FR-DLV-05`, `FR-DLV-06`):**
   - Run all four checks (`blocklisted_link` [static + worker-only DNS/URIBL], `scam_words`, `executable_attachment`, `new_account` [first 20 messages regardless of tier]) inside `processSendDeliveryJob` after loading the payload and before `MailServer.submit`, preserving `< 300 ms` `POST /v1/emails` latency (`§17`).
   - Keep `SendMessageStatus` unchanged: pending messages stay `send_messages.status = 'queued'` with `review_queue.status = 'pending'` until approved by `deliverability`/`super_admin` staff; rejected messages move to `send_messages.status = 'failed'`, delete their encrypted payload, and are never delivered.
4. **Customer & Staff Visibility (`§15`, `§16`, Screens `9.1`, `9.10`, `11.5`, Email `12.20`):**
   - Extend `GET /api/v1/send/account` with tenant-scoped `lastHealthWindow`, `thresholds`, `pausedReason`, and `tierSince`.
   - Extend public/dashboard customer webhook subscriptions, delivery logs, and manual resend with `account.health_warning`.
   - Add audited `/admin/v1/send/*` endpoints restricted strictly to `deliverability` and `super_admin` staff.

### 1.2 Preserve Existing Behavior
Keep all already-implemented Send capabilities intact on `main`:
- `send_accounts`, `assertCanSend` (`SENDING_PAUSED`, `AUP_NOT_ACCEPTED`, tenant/user status, `BR-16` trial verified recipients), `send.tier_daily_limits`, `PQ-2` Redis/MySQL daily quota engine.
- `GET /api/v1/send/account` (strictly additive fields) and `POST /api/v1/send/account/accept-aup`.
- Existing `/v1/emails*` API contracts, idempotency, delivery worker lease/fencing, delivery results, tracking, **BRD §12.4 per-plan log retention (`send.log_retention_days`: `3 / 14 / 30 / 30`)**, **Schema Lessons `send_usage_daily` (zero extra columns)**, and all 8 existing `email.*` customer webhook event types and dispatches.

### 1.3 Acceptance Criteria
1. An account with `>= 7` distinct messages having at least one qualifying outcome (`delivered`, `bounced` [hard or soft], or `complained`) inside the exact rolling 30-day UTC window `[D-30d, D)` (sourced accurately from durable `send_health_daily` + `send_health_message_days` even after raw `send_events` log retention purges 3-day/14-day logs, and never excluding a message whose earlier outcome fell before `D-30d`) whose recipient-level bounce rate (`hard + soft` over `delivered + bounced`) exceeds `5%` OR complaint rate (`complaints / delivered`, clamped at `100%` when `delivered = 0`) exceeds `0.3%`:
   - While **30-day observable data coverage** is NOT yet met (`U1-A = A2`), automatic Health Window pause is deferred and Warning evaluation applies (`send_health_windows(action = 'warned')`, Q3 state-transition warning, structured log `send_health_auto_pause_deferred`).
   - Once **30-day observable data coverage** IS met, the account is paused automatically in one atomic transaction (`send_accounts`, `send_health_windows`, `tier_changes(reason='pause')`, `audit_log`), remaining unsubmitted `queued` messages are cancelled (`status = 'cancelled'`, BullMQ jobs removed, encrypted payloads deleted, without corrupting in-flight `sending` submissions), and post-commit the owner receives Email `12.20` and an SMS.
2. Accounts with `>= 7` distinct qualifying messages inside `[D-30d, D)` and rates at or above `2%` bounces or `0.1%` complaints (within pause limits) record `action = 'warned'` without pausing. On **state transition into Warning** (not on subsequent consecutive Warning days), owner + active developers receive the warning email AND subscribed customer webhook endpoints receive signed `account.health_warning` HTTP deliveries. Leaving Warning (`none` / `paused`) and later re-entering Warning triggers a fresh warning notification.
3. Below `7` distinct qualifying messages inside `[D-30d, D)` (even if 1 message went to 10 recipients and all 10 bounced, or 1 message produced outcomes across multiple days inside the window), `send_health_windows` records `action = 'none'` and does not warn or pause.
4. Both **Auto-Pause** and **Manual Staff Pause** (`POST /admin/v1/send/accounts/:tenantId/pause`) execute the exact same shared pause & queued-message cancellation drain (`status = 'cancelled'`), while expired `sending` leases on a paused account reconcile via `getSubmissionStatus()` (`accepted -> sent`, `not_found -> cancelled`, `unknown -> failed` + alert `send_pause_ambiguous_inflight`, never re-enqueued).
5. Paused accounts are refused on `POST /v1/emails` (`403 SENDING_PAUSED`) and prevented from submitting in the delivery worker; staff resume restores sending and records an `audit_log` entry.
6. Trial accounts whose owner lacks verified phone or verified email are refused on `assertCanSend` (`403 PHONE_NOT_VERIFIED` / `403 EMAIL_NOT_VERIFIED`).
7. Tiers advance automatically `trial -> starter` (sendable domain + any succeeded payment) and `starter -> trusted` (BOTH full 30-day observable data coverage AND full 30-day Health Window monitoring coverage per `U1-B = B1`, plus 30 days at `starter` + `>= 200` delivered/bounced recipient outcomes from durable `send_health_daily` + `< 2%` bounce + `< 0.1%` complaint + zero `paused` windows), both idempotent/safe to run twice, with `tier_changes(reason='auto')` and `daily_limit` from `send.tier_daily_limits`; staff can manually set any tier at any time (including `enterprise` with custom `daily_limit`, or update an already-Enterprise account's `daily_limit` with `staff.send_daily_limit_changed` audit and no `tier_changes` CHECK violation).
8. Flagged messages (`blocklisted_link`, `scam_words`, `executable_attachment`, `new_account` [first 20 messages regardless of tier]) are caught in the delivery worker before `MailServer.submit`, wait in `review_queue(status='pending')` with `send_messages.status = 'queued'`, and are not delivered until approved by `deliverability`/`super_admin` staff; rejected messages move to `send_messages.status = 'failed'`, delete their payload, and are never sent.
9. Thresholds (`send.pause_bounce_rate`, `send.pause_complaint_rate`, `send.warn_bounce_rate`, `send.warn_complaint_rate`, `send.health_window_days`, `send.health_min_messages`, `send.trusted_upgrade_min_messages`, `send.new_account_review_count`, content lists) are driven from `platform_settings` without code changes.
10. Non-deliverability staff (`support`, `finance`, `sales`) and customer users (including `member`) receive `403` on `/admin/v1/send/*`; `GET /api/v1/send/account` enforces strict tenant isolation (Account B never sees Account A's rates).

---

## 2. Review Findings and Relevant BRD / Schema Lesson References

### 2.1 Authoritative Sources Reviewed
- **Instructions & Project Context:** `AGENT/TASK_INSTRUCTIONS.md`, `.agents/skills/start-task/SKILL.md`, `AGENT/project-context/{README,API_ARCHITECTURE,DATABASE_ARCHITECTURE,MODULE_DEPENDENCIES,BACKGROUND_JOBS_AND_EVENTS,NOTIFICATIONS,AUTHENTICATION_AND_SECURITY,KNOWN_LIMITATIONS_AND_RISKS}.md`.
- **BRD v1.8 (`AGENT/foundation/brd_extracted.txt`):**
  - `§11.2`, `FR-DLV-01`, `FR-DLV-02`, `FR-DLV-05`, `FR-DLV-06`, `UC-06`, `§12.4` (Send plan log retention: `3 / 14 / 30 / 30` days), `§14.3` (Email + Webhook for bounce/complaint warning; Email + SMS for sending paused), `§5.2` (`deliverability` + `super_admin`), `§15`, `§16`, `§17` (`< 300 ms`), `§24`, `§28`, `§31`, `BR-21`, `FR-ADM-02`.
- **Schema Lessons (`AGENT/foundation/schema_lessons.txt` lines 4115–4153, 4608–4720, 4928):**
  - `send_accounts`, `send_usage_daily`, `send_health_windows`, `tier_changes`, `review_queue`, `platform_settings` (`send.pause_bounce_rate = 5`).
- **UI & Email Specs (`AGENT/foundation/MailReal-Desktop-Complete.html`):**
  - Screens `9.1` (Send overview), `9.10` (Tier & auto-pause — prototype copy showed 24h, superseded by confirmed Q1 30-day rolling window), `11.5` (Admin Reputation & Sending — shows `"أول 20 رسالة لحساب جديد"` and `"رابط مختصر في المحتوى"`), Email `12.20` (Send paused email).
- **Deep Codebase Inspection Findings (Including Rev. 2 & Rev. 3 Audits):**
  1. **`/admin/v1` and Staff RBAC already exist:** `src/apps/api.ts:67–77` mounts `requireStaff` and admin routers, and `src/core/auth/permissions.ts:201–207` already grants `deliverability` (`deliverability.monitor`, `sending.pause`, `blocklists.manage`, `ip_pools.manage`, `review_queue.manage`) and `super_admin` (all actions).
  2. **Hardcoded `100000` confirmed:** `src/modules/send/tiers/tier.service.ts:230` (`enterprise: limits.enterprise ?? 100000`) violates Architecture §12 and will be removed.
  3. **Retention & `send_usage_daily` Architecture (`event.service.ts:122–130, 353–376, 882–944`, `event.repository.ts:285–320, 534–588`, `catalog.seed.ts:568–573`):**
     - `catalog.seed.ts` seeds `send.log_retention_days` per BRD §12.4: `send_free = 3`, `starter = 14`, `growth = 30`, `scale = 30`.
     - `SendLogRetentionService` (`daily-retention-cleanup`, `02:00 UTC`) deletes expired `send_messages` + `send_events` in one transaction, intentionally **never** deleting `suppressions` or `send_usage_daily`.
     - `send_usage_daily` is constrained to exact Schema Lessons columns (`RQ-4(1)` zero extra columns) and `usageCounterFor()` only counts `delivered`, `hard` bounces, and `complained` — it excludes `soft` bounces and does not track distinct messages with delivery outcomes (`C1`).
     - In `DeliveryResultService.applyInTransaction()` (`event.service.ts:269–380`), `send_messages` is locked by full PK (`FOR UPDATE`), `send_events` is inserted with `UNIQUE (message_id, dedupe_key)` (deduplicating all replays), and `send_usage_daily` is updated using `D6u` earliest-day attribution with ascending-day X-locks.
     - **Architectural consequence for C1 & C2 (Rev. 4 correction):**
       - Introducing a dedicated durable daily aggregate table **`send_health_daily`** (`delivered`, `hard_bounced`, `soft_bounced`, `complained`) updated atomically inside `applyInTransaction()` guarantees **100% complete 30-day recipient-level counters for both Q1 and Q6** while preserving BRD §12.4 `3/14/30/30` raw log retention AND preserving `send_usage_daily` untouched.
       - To make C1's `>= 7` distinct-message check **mathematically exact** across any rolling `[D-30d, D)` window (without Rev. 3's earliest-outcome-day exclusion bug when a message has an outcome before `D-30d` and another qualifying outcome inside `[D-30d, D)`, and without multi-day double-counting when a message has outcomes on multiple days inside `[D-30d, D)`), a companion compact table **`send_health_message_days` (`PK (tenant_id, day, message_id)`)** records `(tenant_id, utcDay(occurredAt), message_id)` via commutative `INSERT IGNORE` on every qualifying outcome (`delivered`, `bounced` [hard/soft], `complained`), pruned strictly after `MAX(send.health_window_days, 30) + 7` days (independent of `send.log_retention_days`).
       - Backfill runs strictly from currently available non-purged `send_events` rows in the target database only — **zero historical production recovery** (there is currently no production environment; the current database holds synthetic/fake test data only) and **zero changes to `send.log_retention_days`**. Forward-looking 30-day data-coverage and 30-day Health Window monitoring-coverage safeguards (`U1-A = A2`, `U1-B = B1`) are built for future production readiness and documented in Section 3.2.
  4. **Customer Webhook Engine (`webhook.repository.ts`, `webhook.service.ts`, `send.jobs.ts:1198–1524`, `20261201180000_send_customer_webhooks/migration.sql`):**
     - MySQL 8 treats `NULL != NULL` in `UNIQUE` indexes and forbids `CHECK` constraints on `ON DELETE CASCADE` FK columns (Error 3823). Therefore `webhook_event_dispatches` & `webhook_deliveries` use `event_id BIGINT NULL` + `health_window_id CHAR(36) NULL` (no SQL FK on `health_window_id`), XOR `CHECK ((event_id IS NOT NULL) <> (health_window_id IS NOT NULL))`, and symmetric unique indexes on `(endpoint_id, health_window_id, fanout_marker)`, `(endpoint_id, health_window_id, active_key)`, and `(endpoint_id, health_window_id, attempt)`. `findOrphanedEventDispatches` is updated to check both `send_events` and `send_health_windows`.
  5. **Delivery Worker & Reconciler Fencing (`send.jobs.ts:223–816`, `email.repository.ts:679–950`):**
     - `processSendDeliveryJob` must treat `SENDING_PAUSED` (at preflight AND at a mandatory pre-submit re-check right before `MailServer.submit()`) as a `claim_token`-fenced transition to `'cancelled'` (not `'failed'`), deleting payload and exiting without submitting.
     - `commitAcceptedMessages` acquires `SELECT sending_paused FROM send_accounts WHERE tenant_id = ? FOR SHARE` FIRST so racing `POST /v1/emails` calls cannot commit new `queued` rows after pause commits.
     - `reconcileSendDelivery` Pass 1 cancels paused `queued` rows; Pass 2 probes `getSubmissionStatus()` on expired `sending` leases (`accepted -> sent`, `not_found -> cancelled`, `unknown -> failed` + alert `send_pause_ambiguous_inflight`, never re-enqueued while paused).
  6. **Workspace owner verification state:** `auth.repository.ts:2105,2187` confirms `selectAddress` sets `emailVerifiedAt` and `otp/verify` sets `phoneVerifiedAt`.
  7. **Pre-existing uncommitted working-tree changes:** `git status` shows active uncommitted work on branch `feat/send-templates-suppressions` (`docs/postman/Mail-Real all team.postman.json` plus `send-templates-and-suppression-checks` files). All pre-existing files remain completely untouched in Stage 1 and must be preserved when creating the approved feature branch before Stage 2.

---

## 3. Confirmed Requirements, Q1–Q8, C1–C4 & U1-A/U1-B Decision Log, and Clarification Status

### 3.1 Confirmed Core Requirements (BRD, Schema Lessons & Task Prompt)
- **New tables & hand-written CHECKs:** `send_health_windows`, `tier_changes`, `review_queue` (exact Schema Lessons columns + MySQL 8.0.16+ hand-written CHECKs), plus **`send_health_daily`** (durable 30-day recipient-level aggregate for C2) and **`send_health_message_days`** (exact rolling-window distinct qualifying message index for C1). Staff FKs use `ON DELETE RESTRICT ON UPDATE RESTRICT`. `review_queue.message_id` and `send_health_message_days.message_id` are plain columns with zero SQL FK (partitioning compatibility).
- **Platform settings (never hardcoded, §12, §24):** `send.pause_bounce_rate = 5`, `send.pause_complaint_rate = 0.3`, `send.warn_bounce_rate = 2`, `send.warn_complaint_rate = 0.1`, `send.health_window_days = 30`, `send.health_min_messages = 7`, `send.trusted_upgrade_days = 30`, `send.trusted_upgrade_min_messages = 200`, `send.new_account_review_count = 20`, **`send.health_tracking_started_at`** (ISO-8601 UTC timestamp initialized when health tracking is enabled in an environment, governing U1-A/U1-B forward-looking coverage checks), plus content-check lists (`send.content_executable_extensions`, `send.content_scam_words`, `send.content_blocklisted_domains`, `send.uribl_zones`). Missing required settings fail closed with `500 CONFIGURATION_ERROR`.
- **Decimal math:** Exact `Prisma.Decimal` calculation and comparison for all rate evaluations (never binary float comparisons).
- **Trial preconditions in `assertCanSend`:** Enforce tenant owner `phoneVerifiedAt != null` (`403 PHONE_NOT_VERIFIED`) and `emailVerifiedAt != null` (`403 EMAIL_NOT_VERIFIED`) on `trial` tier.
- **Remove hardcoded enterprise fallback:** Remove `?? 100000` in `getTierRules()`.
- **Staff routes & RBAC:** `/admin/v1/send/*` gated by `requireStaff` + `requireStaffCan(...)` (`deliverability` & `super_admin` only), all state changes audited in `audit_log` inside the same DB transaction (`BR-21`, `FR-ADM-02`).
- **Customer visibility:** Extend `GET /api/v1/send/account` with tenant-scoped `lastHealthWindow`, `thresholds`, `pausedReason`, and `tierSince`.

### 3.2 Complete Q1–Q8, C1–C4 & U1-A/U1-B Decision Log (All Confirmed by User)

#### **Q1 & C1 — Health Window, Schedule, Rate Formula, Bounce Scope & Exact Rolling-Window Distinct-Message Minimum Volume**
- **Original ambiguity:** Window duration, schedule cadence, rate formula, hard-only vs all bounces, minimum volume threshold, and whether the minimum volume of `7` counts distinct messages or recipient outcomes.
- **Confirmed user decisions (Q1 + C1 Choice A + Rev. 4 C1 Exact Window Correction):**
  - **30-day rolling/moving UTC window** (`send.health_window_days = 30`), recalculated **once daily** at `00:15 UTC` (`15 0 * * *`) under `withSendSystemLock("send_health_check")`, with exact UTC midnight boundaries `[D-30d 00:00:00.000Z, D 00:00:00.000Z)` (30 whole UTC calendar days: `day >= D-30d AND day < D`).
  - **Minimum volume eligibility gate (`C1` Choice A, Rev. 4 exact semantics):**
    - `send.health_min_messages = 7` counts **distinct messages that have at least one qualifying delivery outcome inside the exact rolling 30-day UTC window `[D-30d, D)`**.
    - **Qualifying outcome types:** `send_events.type IN ('delivered', 'bounced', 'complained')` (both `hard` and `soft` bounces — matching the exact outcomes that feed bounce/complaint rates; `sent`, `delivery_delayed`, `opened`, and `clicked` do **NOT** qualify).
    - **Why earliest-outcome-day attribution (`outcome_messages` column from Rev. 3) is NOT used:** Attributing a message strictly to its earliest outcome day fails when Recipient 1 delivers on `D - 31d` (outside `[D-30d, D)`) and Recipient 2 bounces/delivers/complains on `D - 29d` (inside `[D-30d, D)`) — earliest-day attribution would wrongly exclude that qualifying message from `[D-30d, D)`. Conversely, summing a per-day counter without deduplicating `message_id` would wrongly double-count a single message that produces outcomes on multiple days inside `[D-30d, D)`.
    - **Exact implementation (`send_health_message_days`):** Every non-duplicate qualifying outcome (`delivered`, `bounced`, `complained`) executes `INSERT IGNORE INTO send_health_message_days (tenant_id, day, message_id) VALUES (?, utcDay(occurredAt), ?)` inside `DeliveryResultService.applyInTransaction()`. During daily evaluation, when `send_health_daily` shows non-zero traffic in `[windowStartDay, windowEndDay)`, `health.repository.ts` runs a covering-index bounded query:
      ```sql
      SELECT COUNT(*) AS distinctMessages
      FROM (
        SELECT DISTINCT message_id
        FROM send_health_message_days
        WHERE tenant_id = ?
          AND day >= ?
          AND day < ?
        LIMIT ? -- bound = send.health_min_messages (e.g. 7)
      ) AS qualifying_messages
      ```
      Because `LIMIT minMessages` short-circuits after finding `minMessages` distinct `message_id`s on the covering PK `(tenant_id, day, message_id)`, the check is both **100% mathematically exact** (zero cross-boundary exclusions, zero multi-day double-counting, zero `(first, last)` range-overlap false positives) and **O(minMessages)** even for high-volume Enterprise accounts!
    - **Focused C1 edge-case guarantees:**
      1. *Multi-recipient single message:* 1 message sent to 10 recipients (all 10 bounced) = `1` distinct message (`< 7`), while all 10 outcomes contribute to rates -> `action = 'none'`.
      2. *Cross-boundary multi-recipient message:* Message `M` with Recipient 1 delivered on `D - 31d` and Recipient 2 bounced on `D - 29d` **IS** counted as `1` distinct message in `[D-30d, D)` (and only Recipient 2's bounce contributes to `[D-30d, D)` rates).
      3. *Cross-boundary late complaint:* Message `M` delivered on `D - 35d` and receiving a `complained` event on `D - 2d` **IS** counted as `1` distinct message in `[D-30d, D)`.
      4. *Multi-day outcomes on the same message inside window:* Message `M` with outcomes on `D - 10d`, `D - 9d`, and `D - 5d` is counted as **exactly `1`** distinct message (not `3`).
      5. *Non-qualifying events:* Messages with only `sent`, `delivery_delayed`, `opened`, or `clicked` inside `[D-30d, D)` contribute `0` to the distinct-message count.
      6. *Upper/lower boundary exclusion:* Outcomes on UTC day `D` (e.g., `00:05 UTC` before the `00:15 UTC` run) are excluded from `[D-30d, D)` (`day < D`); a message with outcomes only on `D - 31d` and `D` is excluded from `[D-30d, D)`.
  - **Rate calculations (Option B, recipient-level, `Prisma.Decimal`, `ROUND_HALF_UP` to 3 decimal places, all bounces `hard + soft`):**
    - `allBounces = hardBounced + softBounced`
    - `outcomeTotal = delivered + allBounces`
    - `bounceRate = outcomeTotal === 0 ? Decimal("0.000") : Decimal(allBounces).mul(100).div(outcomeTotal).toDecimalPlaces(3)`
    - `complaintRate`:
      - If `complained === 0`: `Decimal("0.000")` (zero-safe even when `delivered === 0`).
      - If `delivered === 0 && complained > 0`: clamped to `Decimal("100.000")` (prevents division by zero and satisfies `CHECK (complaint_rate <= 100)`).
      - If `delivered > 0 && complained > 0`: `Decimal.min(Decimal("100.000"), Decimal(complained).mul(100).div(delivered).toDecimalPlaces(3))`.
  - Below `7` distinct qualifying messages: when recipient outcome traffic exists (`delivered + allBounces + complained > 0`), persist `send_health_windows` with the computed rates and `action = 'none'` (do not warn or pause). When zero traffic in the 30-day window, skip inserting a row.
- **Thresholds (`Prisma.Decimal`):** Pause when `bounceRate > pauseBounceRate (5%)` OR `complaintRate > pauseComplaintRate (0.3%)`; Warn when not paused AND (`bounceRate >= warnBounceRate (2%)` OR `complaintRate >= warnComplaintRate (0.1%)`).

#### **C2 — Durable 30-Day Daily Aggregates, Retention Preservation & Forward-Looking Coverage Readiness**
- **Original ambiguity:** `send_free` retains `send_events` for 3 days and `starter` for 14 days (BRD §12.4), while `send_usage_daily` omits soft bounces and distinct outcome message counts.
- **Environment & Historical-Data Reality (User Clarification):**
  - **There is currently NO production environment.**
  - The current development/test database contains **synthetic/fake test data only** — there is no real customer production history, and current test data is not representative of real customer history and must never be treated as such.
  - **No historical production data recovery, restoration, or reconstruction is required** (no backup/archive recovery workflows).
  - The forward-looking 30-day coverage safeguards below (`send.health_tracking_started_at`, `U1-A = A2`, `U1-B = B1`) exist for **production readiness after future production launch** (and any future environment where tracking starts on an active database), not because any live production data exists today.
- **Confirmed user decisions (C2 Choice B + Rev. 4 Finalized Coverage Constraints):**
  - Keep **`send_health_daily`** as the durable recipient-level source of truth for 30-day health calculations (Q1) and `starter -> trusted` 30-day eligibility (Q6), paired with **`send_health_message_days`** for C1's exact distinct-message gate.
  - **Backfill strictly from currently available `send_events` only:** Migration SQL backfills `send_health_daily` and `send_health_message_days` idempotently (`INSERT IGNORE`) from whatever non-purged `send_events` rows (`type IN ('delivered', 'bounced', 'complained')` within the last 37 days) happen to exist in the target database at migration time.
  - **No historical recovery mechanisms:** Do NOT build backup/archive recovery workflows or reconstruct missing history from `send_usage_daily` (which lacks soft bounces and message IDs).
  - **No changes to existing log-retention policies:** BRD §12.4 `send.log_retention_days` (`send_free = 3`, `starter = 14`, `growth = 30`, `scale = 30`) remains completely untouched.
- **Why this design is optimal:**
  1. Preserves BRD §12.4 plan entitlements (`3 / 14 / 30 / 30` days) with zero regression to customer log visibility or pricing tiers.
  2. Preserves Schema Lessons `send_usage_daily` (`RQ-4(1)` zero extra columns) untouched.
  3. Powers BOTH **Q1** (30-day rolling Option B recipient rates from `send_health_daily` + exact `>= 7` distinct qualifying messages from `send_health_message_days`) and **Q6** (`delivered + hard_bounced + soft_bounced >= 200` + 30-day bounce/complaint rates from `send_health_daily`).
  4. Replaces expensive 30-day joins over partitioned `send_messages`/`send_events` with a bounded 30-row PK range scan on `send_health_daily` plus a covering-index `LIMIT minMessages` scan on `send_health_message_days`.
- **Exact integrity & retention mechanics:**
  - **Duplicate/replayed events:** `send_events` `UNIQUE (message_id, dedupe_key)` rejects duplicates BEFORE `send_health_daily` or `send_health_message_days` is touched (`DuplicateResultSignal`). Zero double-counting on BullMQ retries or MTA redeliveries.
  - **Additive recipient counters (`send_health_daily`):** For every newly inserted non-duplicate `delivered`, `bounced` (`hard`/`soft`), or `complained` event, lock `send_health_daily(tenantId, utcDay(result.occurredAt))` X-first and increment the single matching column (`delivered`, `hard_bounced`, `soft_bounced`, or `complained`).
  - **Exact distinct-message tracking (`send_health_message_days`):** In the exact same transaction, execute `INSERT IGNORE INTO send_health_message_days (tenant_id, day, message_id) VALUES (?, utcDay(result.occurredAt), ?)`. Completely commutative and order-independent (zero cross-day reattribution locks).
  - **Late-arriving events:** Any late event arriving while `send_messages` is still retained updates both tables for `utcDay(result.occurredAt)` and is automatically reflected in the next daily 30-day rolling evaluation. *(Existing retention boundary: events arriving after `send_messages` was purged by `send.log_retention_days` are already dropped as `message_not_found` by `DeliveryResultService.apply`, documented in Section 15.)*
  - **Retention interaction:**
    - `send_messages` + `send_events`: purged per untouched `send.log_retention_days` (`3 / 14 / 30 / 30`).
    - `send_health_daily`: **never** purged by `runSendLogRetention` (same durable lifecycle as `send_usage_daily`).
    - `send_health_message_days`: pruned by `runSendLogRetention` strictly older than `MAX(send.health_window_days, 30) + 7` UTC days (default `37` days, completely independent of `send.log_retention_days`) in bounded batches via `INDEX (day)`.
  - **Lock ordering:** Appended strictly at the end of `applyInTransaction`'s existing lock order (`send_messages -> send_events -> suppressions -> send_usage_daily [asc day] -> send_health_daily [eventDay] -> send_health_message_days [INSERT IGNORE]`) — zero deadlock cycle.
- **Forward-Looking Coverage Model After Tracking Initialization (`T0 = send.health_tracking_started_at`):**
  Two distinct coverage concepts govern initial ramp-up when tracking starts on UTC timestamp `T0` in any environment (such as future production launch or a pre-populated staging/future environment) and **must never be conflated**:
  1. **30-Day Observable Data Coverage (`dataCoverageCompleteAt`):** When `send_health_daily` + `send_health_message_days` guarantee a complete 30-day window of delivery outcomes with zero pre-tracking retention gap.
     - For an account present before `T0` on plan retention `R = send.log_retention_days`: `dataCoverageCompleteAt = T0 + max(0, healthWindowDays - R)` days.
     - For a new account created at or after `T0` (`account.createdAt >= T0`): zero pre-tracking retention gap exists (`dataCoverageCompleteAt = T0`; 100% of its lifetime outcomes since creation are durably captured).
  2. **30-Day Health Window Monitoring Coverage (`monitoringCoverageCompleteAt`):** When daily `send-health-check` execution and `send_health_windows` pause-history recording have been actively running for the full `send.trusted_upgrade_days` (`30` days). Because `send_health_windows` history begins at `T0` for every plan (no historical health-window rows are synthesized), `monitoringCoverageCompleteAt = T0 + trustedUpgradeDays` (`T0 + 30d`) across **all** plans.

  | Plan Tier | `send.log_retention_days` (`R`) | Max Backfilled Data Window at `T0` | 30-Day **Observable Data Coverage** (`dataCoverageCompleteAt`, unlocks `U1-A` auto-pause) | 30-Day **Health Window Monitoring Coverage** (`monitoringCoverageCompleteAt`, required with data coverage for `U1-B`) |
  |---|---|---|---|---|
  | `send_free` | `3` days | Up to `3` days (`T0 - 3d .. T0`) | **`T0 + 27d`** | **`T0 + 30d`** |
  | `starter` | `14` days | Up to `14` days (`T0 - 14d .. T0`) | **`T0 + 16d`** | **`T0 + 30d`** *(NOT `T0 + 16d` — distinct from data coverage!)* |
  | `growth` / `scale` | `30` days | Up to `30` days (`T0 - 30d .. T0`) | **`T0` (Day 0)** | **`T0 + 30d`** |

  *(Note: On `starter`, 30-day observable data coverage completes at **`T0 + 16d`** [unlocking `U1-A` auto-pause], whereas 30-day Health Window monitoring coverage does not complete until **`T0 + 30d`** [unlocking `U1-B` `starter -> trusted` auto-upgrade].)*

#### **Q2 — Customer HTTP Webhook for Health Warning (`account.health_warning`)**
- **Confirmed user decision (Option B):** Implement real customer HTTP webhook **`account.health_warning`** in this task (additive to warning email, NOT deferred).
- **Resulting behavior:** Add `"account.health_warning"` to `WEBHOOK_EVENT_TYPES`; alter `webhook_event_dispatches` & `webhook_deliveries` (`event_id BIGINT NULL`, `health_window_id CHAR(36) NULL`, XOR CHECKs, symmetric `hw_*` unique indexes); write `outbox.add(tx, "send.health_warning", ...)` on Warning entry; register critical listener `eventBus.subscribeCritical("send.health_warning", webhookService.fanOutHealthWarning)`; deliver signed HMAC-SHA256 IP-pinned HTTPS webhooks with full retry, delivery log, manual resend, and orphan-reconciler support.

#### **Q3 — Warning Notification Frequency (State-Transition Based)**
- **Confirmed user decision:** Notify **only once when entering Warning** (not daily while continuously in Warning); re-notify only after leaving Warning (`none` or `paused`) and later re-entering Warning.
- **Resulting behavior:** Under `send_accounts FOR UPDATE`, query the immediately preceding `send_health_windows` row (`window_end < currentWindowEnd ORDER BY window_end DESC, id DESC LIMIT 1`). Always persist daily history; emit `outbox("send.health_warning")` + post-commit email `notify()` (owner + active developers, `dedupeKey = "send-health-warning:${healthWindowId}:${userId}"`) **iff `currentAction === 'warned' && prevWindow?.action !== 'warned'`**. External SMTP/HTTP delivery is honestly documented as at-least-once on post-socket crash.

#### **Q4 — Worker-Side Content Checks & New-Account Rule**
- **Confirmed user decisions (All 4 checks + Option A execution + First 20 messages regardless of tier):**
  - `blocklisted_link` (static shorteners/blocklist + worker-only `DnsResolver.resolveA` URIBL), `scam_words` (EN+AR), `executable_attachment` (extensions, double extensions, MIME, MZ/ELF magic bytes), and `new_account` (`send.new_account_review_count = 20` regardless of tier — payment/upgrade does NOT bypass it).
  - All 4 checks run strictly inside `processSendDeliveryJob` after payload load and before `MailServer.submit` (preserving `< 300 ms` `POST /v1/emails` latency).
  - New-account clearance count: distinct `message_id`s across `send_messages` (`status IN ('sent','delivered','delivery_delayed','bounced','complained')`) UNION `review_queue` (`status = 'approved'`) `< send.new_account_review_count` (retaining `review_queue(status='approved')` rows across log retention prevents 3-day `send_free` retention from resetting an already-cleared tenant back into `new_account` review!).

#### **Q5 — `send_messages.status` During Review & On Rejection**
- **Confirmed user decision (Option A):** Keep `SendMessageStatus` enum unchanged (no `ALTER` on partitioned `send_messages`). Pending review keeps `send_messages.status = 'queued'` with `review_queue.status = 'pending'`; rejection sets `send_messages.status = 'failed'` and deletes the encrypted payload. Customer APIs return `"queued"` / `"failed"` without leaking internal review details.

#### **Q6 — Automatic Tier Upgrades (`trial -> starter` & `starter -> trusted`)**
- **Confirmed user decisions (`trial -> starter` Option A + `starter -> trusted` minimum 200 outcomes):**
  - `trial -> starter`: sendable domain + **any** `payments.status = 'succeeded'` row for the tenant (transactional, idempotent, never upgrades paused account).
  - `starter -> trusted`: `>= 30` days at `starter` (`send.trusted_upgrade_days = 30`) + **`>= 200` delivered/bounced recipient outcomes** (`delivered + hard_bounced + soft_bounced >= send.trusted_upgrade_min_messages [200]`, read from durable `send_health_daily` over `[D-30d, D)`) + aggregate bounce rate `< 2%` + aggregate complaint rate `< 0.1%` + zero `paused` health windows during those 30 days + not currently paused.

#### **Q7 — Enterprise Daily Limit Update on Already-Enterprise Account**
- **Confirmed user decision (Option A):** On `PATCH /admin/v1/send/accounts/:tenantId/tier`, already-`enterprise` with a new `dailyLimit` updates `send_accounts.daily_limit` + audits `staff.send_daily_limit_changed` WITHOUT inserting a `tier_changes` row (respecting `CHECK (reason = 'pause' OR from_tier <> to_tier)`); same non-enterprise tier OR unchanged Enterprise `dailyLimit` returns `409 TIER_UNCHANGED`.

#### **Q8, C3 & C4 — Cancel Remaining Queued Messages on Auto-Pause AND Manual Staff Pause, Plus `unknown` Lease Reconciliation**
- **Confirmed user decisions (Q8 + C3 Choice A + C4 Choice A):**
  - Both **Auto-Pause** AND **Manual Staff Pause** (`POST /admin/v1/send/accounts/:tenantId/pause`) call the **exact same shared pause & cancellation flow** (`pauseAccountAndCancelQueued` + `drainAndCancelQueuedMessages`) so they can never drift.
  - Remaining unsubmitted `queued` messages transition to existing `cancelled` status (no new enum value, no daily quota refund), pending BullMQ jobs are removed, and encrypted payloads are deleted.
  - In-flight `sending` messages are NEVER blindly overwritten: worker enforces two `claim_token`-fenced pause gates before `MailServer.submit()` (preflight + mandatory pre-submit re-check -> `'cancelled'` + delete payload); messages already inside `MailServer.submit()` finish normally (`accepted -> sent`, transient failure -> released to `queued` -> cancelled).
  - Expired `sending` leases reconciled while `sending_paused = true` (`reconcileSendDelivery` Pass 2, **C4 Choice A**):
    - `probe.status === "accepted"` -> finalize `'sent'` (fenced by `claim_token`).
    - `probe.status === "not_found"` -> finalize `'cancelled'` (fenced by `claim_token`), delete payload, remove BullMQ job.
    - `probe.status === "unknown"` -> finalize `'failed'` (fenced by `claim_token`, existing enum unchanged), delete payload, remove BullMQ job, emit warning log & alert `send_pause_ambiguous_inflight`, and **NEVER re-enqueue** while paused.

#### **U1-A — Health Warning and Auto-Pause During Initial Coverage**
- **Confirmed user decision: `A2` (FINAL):**
  - **Health Warning evaluation** begins immediately once the configured minimum message threshold (`send.health_min_messages = 7` distinct qualifying messages inside `[D-30d, D)`) is met — persisting `send_health_windows(action = 'warned')` and firing Q3 state-transition warnings (owner + active developers email + `account.health_warning` customer HTTP webhook).
  - **Automatic Health Window pause** remains **deferred** until the account has sufficient **30-day observable data coverage** (`windowEnd >= dataCoverageCompleteAt`, determined from `send.health_tracking_started_at` (`T0`) and the plan's `send.log_retention_days` (`R`): `T0 + max(0, healthWindowDays - R)` for accounts present before `T0` — i.e., `T0 + 27d` for `send_free`, `T0 + 16d` for `starter`, `T0` for `growth`/`scale`; accounts created at or after `T0` have no pre-tracking retention gap).
  - **Preserving the distinction between Warning and Auto-Pause:** When a pause-threshold breach (`bounceRate > 5%` OR `complaintRate > 0.3%`) occurs while automatic pause is deferred (`windowEnd < dataCoverageCompleteAt`), do **NOT** set `sending_paused = true`, do **NOT** insert `tier_changes(reason='pause')`, do **NOT** cancel queued messages, and do **NOT** send pause Email/SMS. Because Warning evaluation still applies, persist `send_health_windows(action = 'warned')`, fire Q3 state-transition warning notifications if entering Warning, and emit structured log `send_health_auto_pause_deferred`. Manual staff pause (`POST /admin/v1/send/accounts/:tenantId/pause`) remains available at all times.
  - **Rationale:** Forward-looking production-readiness safeguard governing behavior after future production launch (or any environment where tracking initializes on an active database) without blocking immediate warning visibility.

#### **U1-B — Starter-to-Trusted Automatic Upgrade Coverage Gate**
- **Confirmed user decision: `B1` (FINAL):**
  - Defer automatic `starter -> trusted` (`1,000 -> 50,000/day`) upgrades until the account has satisfied **all three** requirements:
    1. **Full 30-day observable data coverage:** `windowEnd >= dataCoverageCompleteAt` (`T0 + 16d` for pre-tracking `starter` accounts; `T0` for accounts created at/after `T0`).
    2. **Full 30-day Health Window monitoring coverage:** `windowEnd >= monitoringCoverageCompleteAt` (`T0 + send.trusted_upgrade_days`, i.e., **`T0 + 30d`**, distinct from `starter`'s `T0 + 16d` data-coverage milestone).
    3. **All previously confirmed Q6 eligibility conditions:** `tier_since <= windowEnd - 30d`, `delivered + hard_bounced + soft_bounced >= send.trusted_upgrade_min_messages (200)` from `send_health_daily`, aggregate bounce rate `< 2%`, aggregate complaint rate `< 0.1%`, zero `paused` rows in `send_health_windows` during the 30-day window, and `sending_paused = false`.
  - **Manual staff promotion preserved:** Deliverability and `super_admin` staff can manually promote eligible accounts at any time via `PATCH /admin/v1/send/accounts/:tenantId/tier`.
  - **Rationale:** Keeps 30-day observable data coverage and 30-day Health Window monitoring coverage strictly distinct so automatic 50x daily-limit promotion after future production launch never occurs without both 30 days of durable outcome data and 30 days of active Health Window pause monitoring.

### 3.3 Unresolved Decisions Requiring User Input
**None.** All product, architectural, and rollout-readiness decisions (`Q1`–`Q8`, `C1`–`C4`, `U1-A = A2`, and `U1-B = B1`) are explicitly confirmed and final. Only standard non-material engineering defaults remain (daily UTC run times `00:15 UTC` / `00:45 UTC`, drain batch size `500`, default seeded EN/AR scam phrase list, and manual staff pause sending the same owner pause Email `12.20` + SMS per BRD §14.3).

---

## 4. Existing Functionality and Components to Reuse

| Capability | Existing File / Symbol | How We Reuse It |
|---|---|---|
| Staff authentication & RBAC | `src/core/auth/staff-auth.ts` (`requireStaff`, `requireStaffCan`) & `src/core/auth/permissions.ts` (`deliverability.monitor`, `sending.pause`, `review_queue.manage`) | Guard every `/admin/v1/send/*` route without creating duplicate middleware or permissions. |
| Platform settings | `src/modules/platform/index.ts` (`getSetting`, `clearSettingsCache`) | Read all thresholds, window days, min volumes, and content lists from `platform_settings`. |
| Notifications | `src/modules/platform/index.ts` (`notify`) | Post-commit email & SMS notifications with cross-channel SHA-256 `dedupeKey` idempotency. |
| Customer Webhooks Engine | `src/modules/send/webhooks/{webhook.schemas,webhook.repository,webhook.service,webhook.ssrf}.ts` & `send.jobs.ts` (`processWebhookDeliveryJob`, `reconcileWebhookDispatches`) | Extend the durable outbox -> `webhook_event_dispatches` -> BullMQ `webhooks` -> IP-pinned HMAC-SHA256 HTTPS delivery -> `webhook_deliveries` -> manual resend & reconciler pipeline to support `account.health_warning`. |
| Delivery Result Ingestion | `src/modules/send/events/{event.service,event.repository}.ts` (`applyInTransaction`, `ResultTxOps`) | Append atomic single-day `send_health_daily` counter increment + commutative `send_health_message_days` `INSERT IGNORE` right after `send_usage_daily` inside the existing deduplicated result TX. |
| Immutable audit logging | `src/modules/identity/index.ts` (`auditService.record`) | Transactional audit entries for both `kind: "system"` (auto-pause, auto-upgrade) and `kind: "staff"` (resume, manual pause, manual tier/limit change, review approve/reject). |
| Identity user & tenant lookups | `src/modules/identity/index.ts` (`findTenantOwnerUser`, `findActiveTenantUsersByRoles`) + additive `findTenantOwnerVerification`, `findTenantNamesByIds` | Fetch owner (for Email `12.20` + SMS on pause, and trial phone/email verification), active developers + owner (for warning email), and tenant names for admin lists. |
| Domain sendability | `src/modules/domains/index.ts` (`isDomainSendableForTenant`, `evaluateSendable`) | Add `hasSendableDomainForTenant(tenantId)` reusing `evaluateSendable` for `trial -> starter`. |
| Billing payment check | `src/modules/billing/index.ts` (`paymentRepository`) | Add `hasSucceededPaymentForTenant(tenantId)` checking any `payments.status = 'succeeded'` for `trial -> starter`. |
| DNS resolver | `src/integrations/dns/index.ts` (`dnsResolver`, `PublicDnsResolver`, `FixtureDnsResolver`) | Extend `DnsResolver` with `resolveA(host)` for worker-only URIBL/DNSBL checks with fixture support in tests. |
| Maintenance schedules & single-runner locks | `src/core/queue/schedules.ts`, `src/modules/send/send.jobs.ts` (`withSendSystemLock`), `src/apps/worker.ts` | Register daily `send-health-check` and `send-tier-upgrades` schedules on `maintenance` with `system_locks` `FOR UPDATE NOWAIT`. |
| Event bus & outbox | `src/core/events/{event-bus,events,outbox}.ts`, `src/modules/send/send.events.ts` | Subscribe to `domains.domain_verified` & `billing.payment_succeeded` (`trial -> starter`); emit & critically subscribe to `send.health_warning` (`account.health_warning` webhook fan-out). |
| Send delivery & storage | `src/modules/send/emails/{email.repository,email-payload.store}.ts`, `send.jobs.ts` | Integrate worker-side content check, review-queue gate, and shared pause race-safe cancellation into `commitAcceptedMessages`, `processSendDeliveryJob`, `reconcileSendDelivery`, `cleanupOrphanSendPayloads`, and `runSendLogRetention`. |
| Bilingual error catalog | `src/core/errors/{error-codes,messages.en,messages.ar}.ts` | Add `PHONE_NOT_VERIFIED`, `SENDING_NOT_PAUSED`, `SENDING_ALREADY_PAUSED`, `TIER_UNCHANGED`, `REVIEW_ITEM_NOT_FOUND`, `REVIEW_ITEM_ALREADY_DECIDED`, `MESSAGE_ALREADY_CANCELLED`. |

---

## 5. Files / Modules to Create or Modify and Their Responsibilities

### 5.1 New Files (Stage 2 Only)
- `prisma/migrations/<timestamp>_send_health_tier_changes_review_queue/migration.sql` — Additive MySQL 8.0.16+ migration creating `send_health_daily`, `send_health_message_days`, `send_health_windows`, `tier_changes`, `review_queue`, extending `webhook_event_dispatches` & `webhook_deliveries` for `account.health_warning`, initializing `send.health_tracking_started_at` in `platform_settings` (`INSERT IGNORE`), and performing an idempotent `INSERT IGNORE` backfill of `send_health_daily` and `send_health_message_days` strictly from currently available non-purged `send_events` in the target database (no historical recovery, no retention change; prepared only, NOT applied in Stage 2).
- `src/modules/send/tiers/health.repository.ts` — Parameterized raw-SQL (`Prisma.sql`) repository for `send_health_daily` 30-day rolling recipient-outcome aggregation, `send_health_message_days` exact bounded distinct-message counting (`SELECT COUNT(*) FROM (SELECT DISTINCT message_id ... LIMIT minMessages)`), `send_health_windows` (incl. preceding-window lookup for Q3 state transition), `tier_changes`, `send_accounts` locked updates (`FOR UPDATE`), and cursor-paginated admin Send account listing.
- `src/modules/send/tiers/health.service.ts` — Shared `computeHealthRates()` (`Prisma.Decimal`, Option B), daily 30-day rolling evaluation (`send.health_min_messages = 7` exact distinct qualifying messages inside `[D-30d, D)`), **U1-A (`A2`)** warning-vs-deferred-auto-pause evaluation using `send.health_tracking_started_at` + plan data-coverage calculation, Q3 state-transition warning detection + outbox `send.health_warning` + post-commit owner/developer email, **shared `pauseAccountAndCancelQueued` + `drainAndCancelQueuedMessages` used identically by Auto-Pause and Manual Staff Pause**, post-commit owner email (`12.20`) & SMS, automatic tier upgrades (`trial -> starter`, `starter -> trusted` enforcing **U1-B (`B1`)** distinct 30-day observable data coverage AND 30-day Health Window monitoring coverage plus Q6 criteria), and manual staff resume/tier/Enterprise-limit operations.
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
- `prisma/schema/send.prisma` — Add `SendHealthAction`, `TierChangeReason`, `ReviewQueueStatus`, `SendHealthDaily`, `SendHealthMessageDay`, `SendHealthWindow`, `TierChange`, `ReviewQueue`; update `WebhookEventDispatch` & `WebhookDelivery` (`eventId BigInt?`, `healthWindowId String? @db.Char(36)`, symmetric unique indexes).
- `prisma/schema/identity.prisma` — Add back-relations on `Tenant` (`sendHealthDaily`, `sendHealthMessageDays`, `sendHealthWindows`, `tierChanges`, `reviewQueueItems`) and `StaffUser` (`tierChanges`, `reviewedQueueItems`).
- `prisma/README.md` — Document all hand-written CHECK constraints (`send_health_daily`, `send_health_windows`, `tier_changes`, `review_queue`), plain `message_id` columns (`review_queue`, `send_health_message_days`), and `webhook_event_dispatches`/`webhook_deliveries` XOR CHECKs & symmetric unique indexes.
- `prisma/seed/platform.seed.ts` — Seed all deliverability settings (`send.pause_bounce_rate = 5`, `send.pause_complaint_rate = 0.3`, `send.warn_bounce_rate = 2`, `send.warn_complaint_rate = 0.1`, `send.health_window_days = 30`, `send.health_min_messages = 7`, `send.trusted_upgrade_days = 30`, `send.trusted_upgrade_min_messages = 200`, `send.new_account_review_count = 20`, `send.health_tracking_started_at` initialized idempotently via upsert-if-absent, content lists) and bilingual notification templates (`send.health_warning` email; `send.sending_paused` email `12.20` + sms).
- `src/modules/send/events/event.service.ts` & `src/modules/send/events/event.repository.ts` — Extend `ResultTxOps` and `applyInTransaction()` to atomically increment `send_health_daily` (`delivered`, `hard_bounced`, `soft_bounced`, `complained`) and `INSERT IGNORE` into `send_health_message_days` (`(tenant_id, utcDay(occurredAt), message_id)`) for every qualifying outcome (`delivered`, `bounced` [hard/soft], `complained`) right after `send_usage_daily`; update `SendLogRetentionService` / `deleteExpiredBatch` so pending `review_queue` messages are never purged, `review_queue(status='approved')` rows are preserved, `send_health_daily` is never purged by log retention, `send_health_message_days` is pruned strictly older than `MAX(send.health_window_days, 30) + 7` UTC days (independent of `send.log_retention_days`), and `send.log_retention_days` (`3 / 14 / 30 / 30`) remains completely unchanged.
- `src/modules/send/webhooks/webhook.schemas.ts` — Add `"account.health_warning"` to `WEBHOOK_EVENT_TYPES`.
- `src/modules/send/webhooks/webhook.repository.ts` — Support `healthWindowId` alongside `eventId` across `reserveAccountHealthWarningDispatches`, `loadDeliveryContext`, `listDeliveriesForEndpoint`, `createManualResendDispatch`, `claimDispatchForHttpAttempt`, `recordPreSocketSsrfFailure`, `findOrphanedEventDispatches`, `deleteOrphanedDispatch`, `recoverExpiredOrStaleDispatch`, and `findReconcileCandidates`.
- `src/modules/send/webhooks/webhook.service.ts` — Add `buildHealthWarningWebhookPayload(...)`, `fanOutHealthWarning(payload)`, and update `toDeliveryLogView` / `resendDelivery` for `account.health_warning`.
- `src/modules/send/tiers/tier.service.ts` — Remove hardcoded `100000` in `getTierRules()`; add trial owner verified-phone (`403 PHONE_NOT_VERIFIED`) & verified-email (`403 EMAIL_NOT_VERIFIED`) checks in `assertCanSend()`; extend `getAccount()` with tenant-scoped `lastHealthWindow` and `thresholds`.
- `src/modules/send/tiers/tier.repository.ts` — Support `tierSince` updates on `UpdateSendAccountData` and owner verification lookup delegation.
- `src/modules/send/emails/email.repository.ts` — Add `SELECT sending_paused FROM send_accounts WHERE tenant_id = ? FOR SHARE` at start of `commitAcceptedMessages`; extend `finalizeClaimedMessageWithEvent` to accept `status: "cancelled"`; add `cancelQueuedMessagesBatchForTenant` and `cancelSingleQueuedMessage`; update `findQueuedMessagesForReconcile` to exclude `review_queue(pending|rejected)` and expose pause status.
- `src/modules/send/send.jobs.ts` — Add `runSendHealthEvaluation` (`send-health-check`) and `runSendTierUpgrades` (`send-tier-upgrades`); update `processSendDeliveryJob` (Q4 worker-only content check & review gate, Q8 `SENDING_PAUSED` -> fenced `cancelled` + pre-submit pause re-check); update `reconcileSendDelivery` (Pass 1 cancels paused `queued` messages & skips pending review; Pass 2 reconciles expired `sending` leases on paused accounts per C4: `accepted -> sent`, `not_found -> cancelled`, `unknown -> failed` + alert `send_pause_ambiguous_inflight`, never re-enqueued); update `cleanupOrphanSendPayloads` (skip pending-review messages); update `processWebhookDeliveryJob` & `reconcileWebhookDispatches` for `account.health_warning`.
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
- Within `send`: `events/` writes `send_health_daily` & `send_health_message_days` via its own SQL executor (no import of `tiers/`); `tiers/health.service.ts` reads `send_health_daily` & `send_health_message_days` via `health.repository.ts` and writes `outbox.add(tx, "send.health_warning", ...)` (no import of `webhooks/`); `send.events.ts` wires `send.health_warning` -> `webhookService.fanOutHealthWarning`. Zero internal or cross-module cycles!
- `domains` and `billing` notify `send` strictly through outbox events (`domains.domain_verified`, `billing.payment_succeeded`).

---

## 7. Database and Prisma Schema Changes

*(Prepared in Stage 2 ONLY after explicit Stage 1 approval. Neither `prisma migrate deploy`, `prisma migrate dev`, `prisma generate`, nor `npm run db:seed` will be run during Stage 1 or Stage 2.)*

### 7.1 New Tables in `prisma/schema/send.prisma`
1. **`SendHealthDaily` (`@@map("send_health_daily")`) — C2 Durable 30-Day Recipient-Outcome Aggregate:**
   - `tenantId String @map("tenant_id") @db.Char(36)` -> FK `tenants(id) ON DELETE CASCADE ON UPDATE CASCADE`
   - `day DateTime @db.Date` (UTC calendar date `YYYY-MM-DD`)
   - `delivered Int @default(0) @db.UnsignedInt` *(recipient-level `delivered` outcomes on `day`)*
   - `hardBounced Int @default(0) @map("hard_bounced") @db.UnsignedInt` *(recipient-level `bounced` with `bounce_type = 'hard'` on `day`)*
   - `softBounced Int @default(0) @map("soft_bounced") @db.UnsignedInt` *(recipient-level `bounced` with `bounce_type = 'soft'` on `day`)*
   - `complained Int @default(0) @db.UnsignedInt` *(recipient-level `complained` outcomes on `day`)*
   - `@@id([tenantId, day])`
   - Hand-written non-negative CHECKs (`delivered >= 0`, `hard_bounced >= 0`, `soft_bounced >= 0`, `complained >= 0`).
   - **Never deleted by `runSendLogRetention`** (same lifecycle as `send_usage_daily`), ensuring complete 30-day recipient-level accuracy for both Q1 and Q6 across all plans (`send_free` 3d, `starter` 14d, `growth/scale` 30d).
2. **`SendHealthMessageDay` (`@@map("send_health_message_days")`) — C1 Exact Rolling-Window Distinct-Message Index:**
   - `tenantId String @map("tenant_id") @db.Char(36)` -> FK `tenants(id) ON DELETE CASCADE ON UPDATE CASCADE`
   - `day DateTime @db.Date` (UTC calendar date `YYYY-MM-DD` of the qualifying outcome `occurred_at`)
   - `messageId String @map("message_id") @db.Char(36)` *(plain column, ZERO SQL FK because `send_messages` is partitioned)*
   - `@@id([tenantId, day, messageId])` *(covering index for `SELECT DISTINCT message_id ... WHERE tenant_id = ? AND day >= ? AND day < ? LIMIT ?`)*
   - `@@index([day], map: "send_health_message_days_day_idx")` *(supports bounded retention pruning strictly older than `MAX(send.health_window_days, 30) + 7` UTC days, independent of `send.log_retention_days`)*
   - Updated via commutative `INSERT IGNORE` on every non-duplicate qualifying outcome (`delivered`, `bounced` [hard or soft], `complained`), guaranteeing exact `COUNT(DISTINCT message_id)` inside `[D-30d, D)` with zero cross-boundary exclusion and zero multi-day double-counting.
3. **`SendHealthWindow` (`@@map("send_health_windows")`)**:
   - `id CHAR(36) PK`, `tenant_id CHAR(36) FK -> tenants(id) ON DELETE CASCADE`, `window_start DATETIME(3)`, `window_end DATETIME(3)`, `bounce_rate DECIMAL(6,3)`, `complaint_rate DECIMAL(6,3)`, `action ENUM('none','warned','paused')`.
   - `UNIQUE INDEX send_health_windows_tenant_window_uq (tenant_id, window_start, window_end)` (matches daily 30-day UTC-midnight rolling boundaries).
   - `INDEX send_health_windows_tenant_window_end_idx (tenant_id, window_end, id)` (O(log n) lookup for latest window & Q3 preceding-window transition check).
   - Hand-written CHECKs:
     - `CHECK (window_end > window_start)`
     - `CHECK (bounce_rate >= 0 AND bounce_rate <= 100)`
     - `CHECK (complaint_rate >= 0 AND complaint_rate <= 100)`
4. **`TierChange` (`@@map("tier_changes")`, append-only)**:
   - `id CHAR(36) PK`, `tenant_id CHAR(36) FK -> tenants(id) ON DELETE CASCADE`, `from_tier ENUM(...)`, `to_tier ENUM(...)`, `reason ENUM('auto','manual_review','pause')`, `changed_by CHAR(36) NULL FK -> staff_users(id) ON DELETE RESTRICT ON UPDATE RESTRICT`, `created_at DATETIME(3) DEFAULT CURRENT_TIMESTAMP(3)`.
   - Indexes: `(tenant_id, created_at, id)`, `(changed_by)`.
   - Hand-written CHECKs:
     - `CHECK (reason <> 'manual_review' OR changed_by IS NOT NULL)`
     - `CHECK (reason = 'pause' OR from_tier <> to_tier)`
5. **`ReviewQueue` (`@@map("review_queue")`)**:
   - Exact 7 Schema Lessons columns: `id CHAR(36) PK`, `tenant_id CHAR(36) FK -> tenants(id) ON DELETE CASCADE`, `message_id CHAR(36) UNIQUE` *(plain column, ZERO SQL FK because `send_messages` is partitioned)*, `flags JSON`, `status ENUM('pending','approved','rejected') DEFAULT 'pending'`, `reviewed_by CHAR(36) NULL FK -> staff_users(id) ON DELETE RESTRICT ON UPDATE RESTRICT`, `reviewed_at DATETIME(3) NULL`.
   - Indexes: `UNIQUE (message_id)`, `(status, tenant_id, id)`, `(tenant_id, status, id)`, `(reviewed_by)`.
   - Hand-written CHECKs:
     - `CHECK (JSON_TYPE(flags) = 'ARRAY' AND JSON_LENGTH(flags) > 0)`
     - `CHECK ((status = 'pending' AND reviewed_by IS NULL AND reviewed_at IS NULL) OR (status IN ('approved','rejected') AND reviewed_by IS NOT NULL AND reviewed_at IS NOT NULL))`

### 7.2 Q2 Additive Changes to Customer Webhook Tables (`webhook_event_dispatches` & `webhook_deliveries`)
Verified against `20261201180000_send_customer_webhooks/migration.sql` and `webhook.repository.ts`:
- **`webhook_event_dispatches`** (existing rows keep non-null `event_id` and `health_window_id = NULL`):
  - `MODIFY COLUMN event_id BIGINT NULL`
  - `ADD COLUMN health_window_id CHAR(36) NULL` *(no SQL FK so MySQL 8 allows XOR CHECK and avoids multi-path tenant `ON DELETE CASCADE` conflicts; referential integrity enforced in `webhook.repository.ts` + orphan sweeper)*
  - `ADD CONSTRAINT webhook_event_dispatches_event_xor_chk CHECK ((event_id IS NOT NULL) <> (health_window_id IS NOT NULL))`
  - Preserve existing `UNIQUE (endpoint_id, event_id, fanout_marker)` and `UNIQUE (endpoint_id, event_id, active_key)`.
  - Add symmetric unique indexes (closing MySQL's `NULL != NULL` uniqueness gap):
    - `ADD UNIQUE INDEX webhook_event_dispatches_hw_fanout_once_uq (endpoint_id, health_window_id, fanout_marker)`
    - `ADD UNIQUE INDEX webhook_event_dispatches_hw_one_active_uq (endpoint_id, health_window_id, active_key)`
    - `ADD INDEX webhook_event_dispatches_health_window_id_idx (health_window_id)`
- **`webhook_deliveries`** (existing rows keep non-null `event_id` and `health_window_id = NULL`):
  - `MODIFY COLUMN event_id BIGINT NULL`
  - `ADD COLUMN health_window_id CHAR(36) NULL`
  - `ADD CONSTRAINT webhook_deliveries_event_xor_chk CHECK ((event_id IS NOT NULL) <> (health_window_id IS NOT NULL))`
  - Preserve existing `UNIQUE (endpoint_id, event_id, attempt)`.
  - Add symmetric unique index:
    - `ADD UNIQUE INDEX webhook_deliveries_endpoint_hw_attempt_uq (endpoint_id, health_window_id, attempt)`
    - `ADD INDEX webhook_deliveries_health_window_id_idx (health_window_id)`

### 7.3 Idempotent Backfill for `send_health_daily` & `send_health_message_days` in Migration SQL
Migration SQL initializes `send.health_tracking_started_at` (`INSERT IGNORE INTO platform_settings` with current UTC timestamp) and backfills **strictly from currently available non-purged `send_events` rows in the target database only** (within the last 37 days, matching `MAX(30, health_window_days) + 7`; zero historical production recovery, zero changes to `send.log_retention_days`; note that no production environment exists today and current database rows are synthetic test data only):
1. `send_health_daily`: `INSERT IGNORE INTO send_health_daily (tenant_id, day, delivered, hard_bounced, soft_bounced, complained)` grouped by `(sm.tenant_id, DATE(se.occurred_at))` for `se.type IN ('delivered', 'bounced', 'complained')` joined to `send_messages sm ON sm.id = se.message_id`.
2. `send_health_message_days`: `INSERT IGNORE INTO send_health_message_days (tenant_id, day, message_id)` selecting `DISTINCT sm.tenant_id, DATE(se.occurred_at), se.message_id` for the exact same qualifying `send_events` rows (`delivered`, `bounced` [hard or soft], `complained`).

### 7.4 `send_messages` & `send_usage_daily` Unchanged + Tenant Scope
- Zero `ALTER TABLE` on partitioned `send_messages` (`SendMessageStatus` unchanged: Q5, Q8, C4) and zero `ALTER TABLE` on `send_usage_daily` (`RQ-4(1)` preserved).
- All 5 new tables (`send_health_daily`, `send_health_message_days`, `send_health_windows`, `tier_changes`, `review_queue`) have `tenant_id` (NOT added to `PLATFORM_GLOBAL_MODELS`). `WebhookEventDispatch` and `WebhookDelivery` remain in `PLATFORM_GLOBAL_MODELS`, always scoped via tenant-owned `webhook_endpoints`, `send_messages`, or `send_health_windows`.

---

## 8. API Endpoints and Validation Changes

### 8.1 Modified Customer Endpoints
1. **`GET /api/v1/send/account`** (`requireAuth`, `requireStatus("full")`, `requireRole("owner", "developer")`):
   - Preserves all existing fields (`tenantId`, `tier`, `dailyLimit`, `sendingPaused`, `pausedReason`, `tierSince`, `aupAcceptedAt`, `currentDailyUsage`, `aupVersion`).
   - Adds:
     - `lastHealthWindow`: `{ windowStart, windowEnd, bounceRate, complaintRate, action } | null` (tenant's latest 30-day rolling window).
     - `thresholds`: `{ warnBounceRate, pauseBounceRate, warnComplaintRate, pauseComplaintRate }` (live from `platform_settings`).
2. **`POST/PATCH /api/v1/send/webhooks` & `POST/PATCH /v1/webhooks` (Q2):**
   - `events` array accepts `"account.health_warning"` alongside the 8 existing `email.*` types (`WEBHOOK_EVENT_TYPES` = 9 values).
3. **`GET /api/v1/send/webhooks/:id/deliveries` & `POST /api/v1/send/webhooks/:id/deliveries/:deliveryId/resend` (Q2):**
   - Delivery log items surface `eventType: "account.health_warning"`, `eventId: "<healthWindowId>"`, `messageId: null`, and additive `healthWindowId: string | null`. Manual resend supports replaying `account.health_warning` deliveries with the same `Idempotency-Key` and active-dispatch mutual exclusion rules.
4. **Customer-Visible Message Statuses (`GET /v1/emails/:id`, `GET /v1/emails`, `GET /api/v1/send/logs` — Q5, Q8 & C4):**
   - Pending review (`review_queue.status = 'pending'`): `"queued"` (never leaks internal review flags/status).
   - Staff rejected (`review_queue.status = 'rejected'`): `"failed"` (never leaks content-filter triggers).
   - Cancelled on Auto-Pause or Manual Staff Pause (Q8 & C3): `"cancelled"`.
   - Expired `sending` lease on paused account with `getSubmissionStatus() === "unknown"` (C4): `"failed"` *(note: this customer-visible `failed` status does not prove the MailServer rejected the message; the submission outcome was ambiguous and halted to avoid duplicate sending)*.

### 8.2 New Staff Endpoints (`/admin/v1/send/*`)
Mounted at `/admin/v1/send` in `src/apps/api.ts`; every route enforces `requireStaff` + `requireStaffCan(...)` + `.strict()` Zod validation, returning `{ success: true, data, pagination? }`:

| Method | Full Mounted Path | Staff Permission (`deliverability` + `super_admin`) | Validation (`.strict()`) | Purpose & Audit Action |
|---|---|---|---|---|
| `GET` | `/admin/v1/send/accounts` | `deliverability.monitor` | Query: `tier?`, `sendingPaused?` (`"true"\|"false"`), `q?`, `limit` (`1..100`, default `20`), `cursor?` | Screen `11.5`: list Send accounts with tenant name/status, pause state, `tierSince`, and latest 30-day `send_health_windows` rates. |
| `GET` | `/admin/v1/send/accounts/:tenantId` | `deliverability.monitor` | Params: `{ tenantId: uuid }` | Single Send account details + recent health windows (last 10) + recent tier changes (last 20). |
| `POST` | `/admin/v1/send/accounts/:tenantId/resume` | `sending.pause` | Params: `{ tenantId: uuid }`; Body: `{ reason: string (1..1000) }` | Clear `sending_paused = false`, `paused_reason = null`. Audit: `staff.send_resumed`. |
| `POST` | `/admin/v1/send/accounts/:tenantId/pause` | `sending.pause` | Params: `{ tenantId: uuid }`; Body: `{ reason: string (1..1000) }` | **Shared Q8/C3 pause & cancellation flow:** lock `send_accounts`, set `sending_paused = true`, insert `tier_changes(reason='pause', changed_by=staffId)`, audit `staff.send_paused`, then drain & cancel all remaining unsubmitted `queued` messages (`status = 'cancelled'`, remove BullMQ jobs, delete payloads). Returns `{ ..., cancelledQueuedCount }`. Post-commit notifies owner (Email `12.20` + SMS per §14.3). |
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
- **PII & Redaction:** Review queue responses and audit entries never include raw email bodies, decrypted attachments, webhook secrets, or sensitive credentials.

---

## 10. Concurrency Risks, Invariants, Locking, Constraints, and Retry Strategy

### 10.1 Core Concurrency Matrix

| Shared Resource & Invariant | Race Condition | Row Locks & Lock Order | DB Constraints | Idempotency & Retry Safety |
|---|---|---|---|---|
| `send_health_daily` & `send_health_message_days` (C1/C2 durable 30-day counts) | Concurrent delivery results for multiple recipients of the same message; out-of-order late arrival across UTC day boundaries; duplicate/replayed BullMQ jobs. | Appended strictly at the end of `applyInTransaction`: `send_messages (PK FOR UPDATE) -> send_events -> suppressions -> send_usage_daily (asc day) -> send_health_daily (eventDay, X-first upsert) -> send_health_message_days (INSERT IGNORE)`. | `send_health_daily`: `PK (tenant_id, day)`, non-negative CHECKs on all 4 counters; `send_health_message_days`: `PK (tenant_id, day, message_id)`, `INDEX (day)`; `send_events` `UNIQUE (message_id, dedupe_key)`. | Duplicate `send_events` throws `DuplicateResultSignal` before touching either table; `send_health_daily` increments are single-day additive; `send_health_message_days` `INSERT IGNORE` is commutative and order-independent (zero cross-day reattribution locks or double-counting). |
| `send_accounts` pause / resume / tier / limit | Concurrent health auto-pause, manual staff pause, staff resume, staff manual tier change, and auto-upgrade. | `SELECT ... FROM send_accounts WHERE tenant_id = ? FOR UPDATE` FIRST in every mutating TX. | `send_accounts` PK `(tenant_id)`; `tier_changes` CHECKs (`changed_by` on `manual_review`, `from_tier <> to_tier` except `pause`). | Auto-pause & manual pause share `pauseAccountAndCancelQueued`; auto-upgrades re-check `tier` & `!sending_paused` under lock; Enterprise limit edit skips `tier_changes` insert. |
| `send_health_windows` daily rolling window + Q3 Warning entry | Overlapping cron ticks or manual re-runs on the same UTC day. | `withSendSystemLock("send_health_check")` (`system_locks` `FOR UPDATE NOWAIT`) + per-tenant `send_accounts FOR UPDATE` before reading preceding window and inserting current window. | `UNIQUE (tenant_id, window_start, window_end)`, `CHECK (window_end > window_start)`, `CHECK (bounce_rate BETWEEN 0 AND 100)`, `CHECK (complaint_rate BETWEEN 0 AND 100)`. | Aligned UTC-midnight `(windowStart, windowEnd)` + `UNIQUE` key makes same-day re-runs a no-op; `outbox.add(tx, "send.health_warning")` is atomic with the transition row; `notify()` `dedupeKey` keyed by `healthWindowId`. |
| `webhook_event_dispatches` & `webhook_deliveries` (`account.health_warning`) | Retried outbox relay, concurrent worker delivery, concurrent manual resend, or endpoint disable. | Existing canonical webhook lock order preserved: `(1) tenants -> (2) webhook_endpoints -> (3) webhook_event_dispatches -> (4) webhook_deliveries`. | XOR CHECKs `(event_id IS NOT NULL) <> (health_window_id IS NOT NULL)`; `UNIQUE (endpoint_id, health_window_id, fanout_marker)`; `UNIQUE (endpoint_id, health_window_id, active_key)`; `UNIQUE (endpoint_id, health_window_id, attempt)`. | `INSERT IGNORE` on `hw_fanout_once_uq` prevents duplicate automatic fan-out; `claim_token` + heartbeat lease fencing + `reconcileWebhookDispatches` prevent duplicate concurrent attempts. |
| `review_queue` single decision & worker flagging | Simultaneous staff Approve + Reject; worker crash between `review_queue` insert and claim release; staff Approve racing with pause cancellation. | Lock `review_queue` row (`FOR UPDATE`) -> `send_messages` row (never reversed). In worker flagging: insert `review_queue(pending)` + release `send_messages` claim in ONE TX. | `UNIQUE (message_id)`, `CHECK (flags non-empty)`, `CHECK (reviewed_by/reviewed_at iff decided)`. | Approve verifies `review_queue.status === 'pending'` AND `send_messages.status === 'queued'`; Reject sets `send_messages.status = 'failed'`; loser gets `409 REVIEW_ITEM_ALREADY_DECIDED`. |

*(Note: Mail InnoDB lock ordering `L1..L8` is unaffected because Send tables do not join Mail routing/mailbox transactions.)*

### 10.2 Shared Pause & Race-Safe Cancellation Flow (Q8, C3 & C4)

Both **Auto-Pause** (`evaluateTenantHealth`) and **Manual Staff Pause** (`pauseAccountByStaff`) execute the **single shared service flow** `pauseAccountAndCancelQueued` -> `drainAndCancelQueuedMessages`:

1. **Canonical Send Lock Order (zero deadlock cycle):**
   `send_accounts -> send_idempotency -> send_messages -> send_usage_daily -> send_health_daily -> send_health_message_days`
   - `commitAcceptedMessages` (`email.repository.ts`): acquires `SELECT sending_paused FROM send_accounts WHERE tenant_id = ? FOR SHARE` as its **first** statement inside the commit transaction. If `sending_paused === 1`, it rolls back and throws `403 SENDING_PAUSED` (releasing pre-commit Redis reservation & payload). This closes the race where a `POST /v1/emails` request passed pre-flight `assertCanSend` milliseconds before pause committed!
   - `pauseAccountAndCancelQueued`: acquires `SELECT ... FROM send_accounts WHERE tenant_id = ? FOR UPDATE` FIRST, sets `sending_paused = true`, `paused_reason`, writes `tier_changes(reason='pause')`, optional `send_health_windows(action='paused')`, and `audit_log`, and commits.
2. **Batched `queued` Message Cancellation Drain (`drainAndCancelQueuedMessages`, strictly `status = 'queued'`):**
   - Immediately post-commit (and also in `reconcileSendDelivery` Pass 1 as crash recovery!), runs a cursor-paginated drain loop (`batch = 500`):
     - `SELECT id, created_at FROM send_messages WHERE tenant_id = ? AND status = 'queued' ORDER BY created_at ASC, id ASC LIMIT 500 FOR UPDATE`
     - `UPDATE send_messages SET status = 'cancelled', claim_token = NULL, claimed_until = NULL WHERE tenant_id = ? AND (id, created_at) IN (...) AND status = 'queued'`
   - Strictly touches `status = 'queued'` (NEVER blindly overwrites `status = 'sending'`).
   - After each committed batch: best-effort removes BullMQ jobs (`queue.getJob(id)?.remove()`) and deletes encrypted payloads (`emailPayloadStore.delete(tenantId, id)`).
   - Attempt-based quota policy preserved: pause cancellation does **NOT** refund daily quota.
3. **Worker Claimed / Pre-Submit Race (`status = 'sending'` before `MailServer.submit`):**
   - In `processSendDeliveryJob`:
     - **Gate 1 (preflight):** `tiers.assertCanSend(tenantId)` throws `AppError("SENDING_PAUSED", 403)` -> calls `finalizeClaimedMessageWithEvent({ ..., claimToken, status: "cancelled" })` (fenced by `WHERE status = 'sending' AND claim_token = ?`), deletes payload if `affected === 1`, and returns cleanly without submitting or retrying.
     - **Gate 2 (mandatory pre-submit re-check):** Immediately after `ObjectStorage.get`, content check, and the `>= 90s` lease gate — right before `MailServer.submit()` — re-reads `send_accounts.sending_paused`. If `true`, executes the exact same `claim_token`-fenced transition to `'cancelled'` + payload deletion and exits without calling `MailServer.submit()`.
4. **Worker Mid-Submission Race (`status = 'sending'` inside `MailServer.submit`) & C4 Expired-Lease Reconciliation:**
   - Already-submitted messages cannot be recalled retroactively:
     - **MTA accepts:** `finalizeSent` commits `status = 'sent'` (fenced by `claim_token`).
     - **MTA transiently rejects (`transient_not_accepted`):** `handleRetryableFailure` releases claim back to `queued` -> next tick or `reconcileSendDelivery` Pass 1 immediately cancels it (`status = 'cancelled'`, deletes payload) without re-submitting.
     - **Expired 5-min `sending` lease while `sending_paused = true` (`reconcileSendDelivery` Pass 2 — C4 Choice A):**
       - Probe `MailServer.getSubmissionStatus(message.id)`:
         1. `accepted` -> finalize `'sent'` (fenced by `claim_token`), insert `'sent'` event + outbox, delete payload.
         2. `not_found` -> finalize `'cancelled'` (fenced by `claim_token`), delete payload, remove BullMQ job.
         3. `unknown` (including probe error or unsupported adapter) -> finalize `'failed'` (fenced by `claim_token`, existing enum unchanged), delete payload, remove BullMQ job, log warning & emit alert `send_pause_ambiguous_inflight`, and **NEVER re-enqueue** while paused!
5. **Reconciler & Orphan Cleaner Convergence:**
   - `reconcileSendDelivery` Pass 1 cancels any paused `queued` message (deletes payload, removes BullMQ job) instead of re-enqueueing, guaranteeing full convergence within 1 minute even if the pause caller crashes mid-drain.
   - `cleanupOrphanSendPayloads` treats `'cancelled'` and `'failed'` as terminal (`TERMINAL_MESSAGE_STATUSES`), sweeping any residual payload whose post-commit `store.delete` failed transiently after the 60-minute grace window.

---

## 11. Error Handling, Logging, and Background-Job Behavior

### 11.1 New Bilingual Error Codes (`ar` + `en`)
- `PHONE_NOT_VERIFIED` (`403`) — Trial Send account requires a verified owner phone number.
- `SENDING_NOT_PAUSED` (`409`) — Staff attempted to resume an account that is not currently paused.
- `SENDING_ALREADY_PAUSED` (`409`) — Staff attempted to manually pause an account that is already paused.
- `TIER_UNCHANGED` (`409`) — Manual tier change targeted the current tier (or identical Enterprise `dailyLimit`).
- `REVIEW_ITEM_NOT_FOUND` (`404`) — Unknown review queue ID.
- `REVIEW_ITEM_ALREADY_DECIDED` (`409`) — Review queue item was already approved or rejected.
- `MESSAGE_ALREADY_CANCELLED` (`409`) — Staff attempted to approve a review queue item whose message was already cancelled.

### 11.2 Scheduled & Event-Driven Background Jobs
1. **`send-health-check`** (`QUEUE_NAMES.MAINTENANCE`, **`15 0 * * *` — daily at `00:15 UTC`**):
   - Single-runner `withSendSystemLock("send_health_check", ...)`.
   - Rolling 30-day UTC window `[D-30d 00:00:00.000Z, D 00:00:00.000Z)` read from durable `send_health_daily` (recipient totals) and `send_health_message_days` (exact distinct qualifying messages, bounded `LIMIT minMessages`).
   - Cursor-pages `send_accounts` (batch 100); skips accounts with zero recipient outcomes in the 30-day window.
   - Enforces `distinctQualifyingMessages >= send.health_min_messages (7)` inside `[D-30d, D)` (C1) before evaluating warn/pause thresholds; computes Option B recipient-level rates (`Prisma.Decimal`).
   - Enforces **`U1-A = A2`**: Health Warning evaluation runs immediately once `>= 7` distinct qualifying messages exist; automatic Health Window pause is deferred until 30-day observable data coverage is complete (`windowEnd >= dataCoverageCompleteAt`, derived from `send.health_tracking_started_at` + plan retention `R`: `T0 + 27d` for `send_free`, `T0 + 16d` for `starter`, `T0` for `growth`/`scale`; new accounts created `>= T0` have no pre-tracking gap). Pause-threshold breaches during deferral record `action = 'warned'`, trigger Q3 transition warnings, and log `send_health_auto_pause_deferred`.
   - Handles `'none'`, Q3 state-transition `'warned'` (atomic `outbox("send.health_warning")` + post-commit owner/developer email), and `'paused'` (shared `pauseAccountAndCancelQueued` + `drainAndCancelQueuedMessages` + post-commit owner Email `12.20` & SMS).
2. **`send-tier-upgrades`** (`QUEUE_NAMES.MAINTENANCE`, **`45 0 * * *` — daily at `00:45 UTC`**):
   - Single-runner `withSendSystemLock("send_tier_upgrades", ...)`.
   - Evaluates `starter -> trusted` enforcing **`U1-B = B1`** (BOTH full **30-day observable data coverage** [`windowEnd >= dataCoverageCompleteAt`, `T0 + 16d` for pre-tracking `starter`] AND full **30-day Health Window monitoring coverage** [`windowEnd >= monitoringCoverageCompleteAt`, `T0 + 30d`], kept strictly distinct) PLUS all Q6 conditions (`>= 30` days at `starter`, `delivered + hard_bounced + soft_bounced >= 200` from `send_health_daily`, `< 2%` bounce, `< 0.1%` complaint, zero `paused` windows in 30 days, not paused) AND acts as an idempotent daily safety-net sweep for `trial -> starter`.
3. **Domain Event Listeners (`src/modules/send/send.events.ts`):**
   - `domains.domain_verified` (non-critical) -> `healthService.tryAutoUpgradeTrialToStarter(payload.tenantId)`.
   - `billing.payment_succeeded` (non-critical) -> `healthService.tryAutoUpgradeTrialToStarter(payload.tenantId)`.
   - `send.health_warning` (**critical**, `subscribeCritical`) -> `webhookService.fanOutHealthWarning(payload)`.
4. **Delivery Result Ingestion (`DeliveryResultService.apply`), Delivery Worker (`processSendDeliveryJob`), Reconcilers (`reconcileSendDelivery`, `reconcileWebhookDispatches`), Orphan Cleanup & Log Retention (`SendLogRetentionService`):**
   - Updated as specified in Sections 5.2, 7.1–7.4, and 10.1–10.2. `daily-retention-cleanup` preserves BRD §12.4 `send.log_retention_days` (`3 / 14 / 30 / 30`) untouched, never deletes `send_health_daily`, and prunes `send_health_message_days` strictly older than `MAX(send.health_window_days, 30) + 7` UTC days in bounded batches.

---

## 12. Automated Testing Strategy

All Stage 2 unit, route, and concurrency tests run with repository mocks/in-memory stores and `FixtureDnsResolver` (no live MySQL migration, `prisma generate`, or Redis mutation during Stage 2). Real MySQL CHECK constraint / generated-column / migration tests are deferred to a separately approved Pre-PR Verification Gate.

### 12.1 Required Jest Test Coverage
1. **C1 & C2 Durable `send_health_daily` + `send_health_message_days` Aggregation & Retention (`event.service.test.ts`, `event.worker.test.ts`):**
   - `delivered`, `bounced (hard)`, `bounced (soft)`, and `complained` delivery results atomically increment the exact `send_health_daily` column for `utcDay(occurredAt)` AND `INSERT IGNORE` `(tenantId, utcDay(occurredAt), messageId)` into `send_health_message_days`.
   - Non-qualifying events (`delivery_delayed`, `sent`, `opened`, `clicked`) make **zero** writes to `send_health_daily` or `send_health_message_days`.
   - Duplicate/replayed delivery results (`UNIQUE (message_id, dedupe_key)`) make zero change to `send_health_daily` or `send_health_message_days`.
   - Multi-recipient message spanning multiple UTC days writes one `(tenantId, day, messageId)` row per active day (never double-counted by `COUNT(DISTINCT message_id)`) and increments recipient counters accurately on each event's UTC day; out-of-order late arrivals safely `INSERT IGNORE` without reattribution corruption.
   - Log retention (`deleteExpiredBatch` / `SendLogRetentionService`) preserves BRD §12.4 `send.log_retention_days` (`3 / 14 / 30 / 30`), deletes expired `send_messages` & `send_events`, leaves `send_health_daily` permanently intact, and prunes `send_health_message_days` **only** when `day < UTC_DATE() - INTERVAL (MAX(health_window_days, 30) + 7) DAY` (proving full 30-day accuracy after 3-day `send_free` and 14-day `starter` raw log purges).
2. **Q1, C1 (Focused Edge-Case Suite) & Q3 Health Monitoring & State-Transition Warnings (`health.service.test.ts`, `health.repository.test.ts`):**
   - Exact 30-day UTC-midnight boundaries (`[D-30d 00:00:00.000Z, D 00:00:00.000Z)`); running twice on the same UTC day is a no-op.
   - **Focused C1 distinct-message edge cases (exact rolling `[D-30d, D)` window):**
     - *1 message -> 10 recipients (all 10 bounced, 100% bounce rate):* `distinctMessages = 1 < 7` -> `action = 'none'`, no warn, no pause.
     - *Exact threshold boundary:* `6` distinct qualifying messages at 100% bounce -> `action = 'none'`; adding a `7`th distinct qualifying message inside `[D-30d, D)` -> threshold evaluation activates (`warned`/`paused`).
     - *Cross-boundary multi-recipient message:* Message `M` has Recipient 1 delivered on `D - 31d` (outside `[D-30d, D)`) and Recipient 2 bounced on `D - 29d` (inside `[D-30d, D)`) -> `M` **IS** counted as `1` distinct message inside `[D-30d, D)` (proving no earliest-day exclusion!) and ONLY Recipient 2's bounce enters `[D-30d, D)` rates.
     - *Cross-boundary late complaint:* Message `M` delivered on `D - 35d` and complained on `D - 2d` -> `M` **IS** counted as `1` distinct message inside `[D-30d, D)` and its complaint feeds `complaint_rate`.
     - *Multi-day outcomes on the same message inside `[D-30d, D)`:* Message `M` has outcomes on `D - 10d`, `D - 9d`, and `D - 5d` -> counted as **exactly `1`** distinct message (never `3`), while all 3 recipient outcomes feed rates.
     - *Non-qualifying events excluded:* 10 messages with only `sent`/`delivery_delayed`/`opened`/`clicked` plus `6` messages with `bounced` -> `distinctMessages = 6 < 7` -> `action = 'none'`.
     - *Upper/lower boundary exclusion:* Outcomes on UTC day `D` (e.g. `00:05 UTC` before `00:15 UTC` run) are excluded from `[D-30d, D)`; a message with outcomes ONLY on `D - 31d` and `D` is excluded from `[D-30d, D)` (no `(first, last)` false positive).
     - *Post-retention survival:* After `send_free` 3-day raw log purge, 7 distinct messages from `D - 20d .. D - 10d` remain counted accurately via `send_health_message_days` + `send_health_daily`.
   - Option B formulas: `hard + soft` bounces over `delivered + bounced`; `complaints / delivered` clamped to `100.000` when `delivered = 0 && complaints > 0` and `0.000` when `complaints = 0`.
   - `> 5%` bounce or `> 0.3%` complaint -> atomic pause + Q8 cancellation drain + post-commit 1 owner Email (`12.20`) + 1 owner SMS.
   - Q3 transitions: `none -> warned` (emails owner + active developers AND writes `outbox("send.health_warning")`), `warned -> warned` (history only; zero emails/webhooks), `warned -> none -> warned` (notifies again), `warned -> paused -> (resumed) -> warned` (notifies again).
   - **Confirmed `U1-A (A2)` & `U1-B (B1)` Coverage-Gate Tests:**
     - *`U1-A = A2` (`send_free` before `T0 + 27d` & `starter` before `T0 + 16d`):* With `>= 7` distinct messages and `> 5%` bounce rate, automatic pause is **deferred** (`sending_paused` stays `false`, zero `tier_changes(pause)`, zero queued cancellations), `send_health_windows(action = 'warned')` is recorded, Q3 state-transition warning fires (owner/developer email + `account.health_warning` webhook), and `send_health_auto_pause_deferred` is logged.
     - *`U1-A = A2` unlock boundaries:* Pre-tracking `starter` unlocks auto-pause at **`T0 + 16d`**; pre-tracking `send_free` unlocks auto-pause at **`T0 + 27d`**; `growth`/`scale` and new accounts created `>= T0` evaluate auto-pause immediately once `>= 7` distinct messages exist.
     - *`U1-B = B1` distinct data-coverage vs. monitoring-coverage boundaries (`starter -> trusted`):* Pre-tracking `starter` account at **`T0 + 16d` through `T0 + 29d`** (30-day observable data coverage met, Q6 criteria met, `>= 200` clean outcomes, `tier_since >= 30d`, **but** 30-day Health Window monitoring coverage NOT yet met) stays on `starter`; at **`T0 + 30d`** (BOTH 30-day observable data coverage AND 30-day Health Window monitoring coverage met), auto-upgrade to `trusted` succeeds; manual staff promotion via `PATCH /admin/v1/send/accounts/:tenantId/tier` still works at any time during `T0 .. T0 + 29d`.
   - Dynamic `platform_settings` threshold changes take effect without code changes; missing setting throws `500 CONFIGURATION_ERROR`; Decimal boundary precision (`2.000%`, `5.000%` vs `5.001%`, `0.100%`, `0.300%` vs `0.301%`).
3. **Q2 Customer Webhook `account.health_warning` (`webhook.service.test.ts`, `webhook.worker.test.ts`, `webhook.routes.test.ts`):**
   - Subscribe/update endpoint with `"account.health_warning"` on `/api/v1/send/webhooks` and `/v1/webhooks`.
   - Critical listener `send.health_warning` fans out `pending_enqueue` rows (`INSERT IGNORE` idempotent) and enqueues BullMQ jobs.
   - `processWebhookDeliveryJob` builds exact sanitized `account.health_warning` JSON payload, signs with HMAC-SHA256 (`X-MailReal-Event-Type: account.health_warning`), enforces SSRF + IP pinning, retries up to 5 times, and writes `webhook_deliveries(health_window_id)`.
   - Delivery logs list `account.health_warning` cleanly; manual resend replays it safely; `reconcileWebhookDispatches` recovers expired leases and never falsely deletes valid `health_window_id` dispatches as orphaned `send_events`.
4. **Q8, C3 & C4 Pause Cancellation, Fencing & Ambiguous Lease Reconciliation (`health.service.test.ts`, `send.jobs.test.ts`, `email.service.test.ts`, `admin-send.routes.test.ts`):**
   - Both **Auto-Pause** and **Manual Staff Pause** (`POST /admin/v1/send/accounts/:tenantId/pause`) invoke the shared cancellation drain: cancel all `queued` messages (`status = 'cancelled'`), remove BullMQ jobs, delete payloads, do NOT refund daily quota, write `tier_changes(reason='pause')` + `audit_log`.
   - Claimed pre-submit worker (`sending` before `MailServer.submit`): Gate 1 (`assertCanSend` `SENDING_PAUSED`) AND Gate 2 (pre-submit pause re-check after `ObjectStorage.get`/URIBL) transition via `claim_token` fence to `'cancelled'`, delete payload, and NEVER call `MailServer.submit()`.
   - Worker already inside `MailServer.submit()`: pause never overwrites `sending`; accepted submission finalizes `'sent'`; transient failure releases to `queued` and is cancelled on next tick.
   - Concurrent `POST /v1/emails` racing with pause: `send_accounts FOR SHARE` in `commitAcceptedMessages` rejects with `403 SENDING_PAUSED`.
   - `reconcileSendDelivery` Pass 1 cancels paused `queued` messages instead of re-enqueueing; **Pass 2 (C4)** tests all three `getSubmissionStatus()` outcomes while paused: `accepted -> sent`, `not_found -> cancelled`, and **`unknown -> failed` + alert `send_pause_ambiguous_inflight` + verified NEVER re-enqueued or submitted a second time**.
5. **Tier Preconditions & Automatic/Manual Upgrades (`tier.service.test.ts`, `health.service.test.ts`, `send.events.test.ts`):**
   - Trial owner unverified phone -> `403 PHONE_NOT_VERIFIED`; unverified email -> `403 EMAIL_NOT_VERIFIED`; `getTierRules("enterprise")` returns `dailyLimit: null` (no `100000`).
   - `trial` + sendable domain + any succeeded payment -> `starter` (`daily_limit` from setting, `tier_changes(auto)`); idempotent on repeat; paused account not upgraded.
   - `starter` 30+ days + `>= 200` delivered/bounced outcomes (from `send_health_daily`, including soft bounces!) + `< 2%` bounce + `< 0.1%` complaint + zero `paused` windows -> `trusted`; `199` outcomes stays `starter`; `< 30` days or dirty rates or paused window stays `starter`.
   - Manual tier change: `enterprise` requires `dailyLimit` (`422` if missing); already-`enterprise` with new `dailyLimit` updates `daily_limit` + audits `staff.send_daily_limit_changed` with NO `tier_changes` row (Q7); same non-enterprise tier or unchanged Enterprise `dailyLimit` -> `409 TIER_UNCHANGED`.
6. **Q4/Q5 Worker Content Checks & Review Queue (`content-check.service.test.ts`, `review-queue.service.test.ts`, `send.jobs.test.ts`):**
   - All 4 checks run in `processSendDeliveryJob` (zero checks in `POST /v1/emails`): executable attachment (`.exe`, `.pdf.exe`, MIME, MZ/ELF magic bytes), EN+AR scam words, static blocklisted domain, worker `FixtureDnsResolver.resolveA` URIBL hit, and `new_account` (`< 20` submitted/approved messages regardless of tier).
   - Flagged message -> `review_queue(pending)`, `send_messages.status = 'queued'`, `MailServer.submit` NOT called; reconciler & orphan cleaner skip it; customer `GET /v1/emails/:id` returns `"queued"` with zero internal review leakage.
   - Staff approve -> `approved` + `audit_log` + enqueue -> worker submits; approving a pause-cancelled message -> `409 MESSAGE_ALREADY_CANCELLED`.
   - Staff reject -> `rejected` + `send_messages.status = 'failed'` + payload deleted, never delivered; concurrent approve/reject -> `409 REVIEW_ITEM_ALREADY_DECIDED`.
7. **Routes, RBAC & Tenant Isolation (`admin-send.routes.test.ts`, `tier.routes.test.ts`):**
   - `deliverability` and `super_admin` -> `200`; `support`, `finance`, `sales`, and customer users (incl. `member`) -> `403`.
   - Staff resume restores sending + writes `audit_log`; Account B's `GET /api/v1/send/account` never leaks Account A's `lastHealthWindow` or `pausedReason`.
   - Bilingual `ar`/`en` errors & `.strict()` validation (`422`).
8. **Permitted Stage 2 Verification Commands:**
   - `npx prisma validate`, `npm run check:circular`, `npm run lint`, `npm run typecheck`, `npm test -- src/modules/send`.

---

## 13. Documentation Deliverables (Stage 2, After Code & Tests)

1. `AGENT/features/send-deliverability/IMPLEMENTATION_REPORT.md` — Full report with mandatory sections (Questions & Answers covering Q1–Q8, C1–C4, and U1-A/U1-B, Problems Encountered & Resolutions, Decisions & Changes History, All Changes & Modifications History, executed vs. blocked checks, Known Limitations).
2. `AGENT/PR/send-deliverability.md` — Standardized 10-section PR description per `AGENT/TASK_INSTRUCTIONS.md` §11.1.
3. `AGENT/api/testing/send-tiers-api.md` (updated), `AGENT/api/testing/send-webhooks-api.md` (updated for `account.health_warning`), and `AGENT/api/testing/admin-send-api.md` (new).
4. `AGENT/project-context/` — Targeted updates to `API_ARCHITECTURE.md`, `DATABASE_ARCHITECTURE.md`, `BACKGROUND_JOBS_AND_EVENTS.md`, `MODULE_DEPENDENCIES.md`, `NOTIFICATIONS.md`, and `KNOWN_LIMITATIONS_AND_RISKS.md`.
5. `docs/postman/Mail-Real all team.postman.json` — Minimal additive updates for modified `GET /api/v1/send/account`, `account.health_warning` webhook examples, and new `/admin/v1/send/*` endpoints, validated as valid JSON while preserving existing team/uncommitted changes.

---

## 14. Implementation Order and Dependencies

1. **Schema, Migration & Seeds (source files only — NOT executed in Stage 2):**
   - Update `prisma/schema/send.prisma`, `prisma/schema/identity.prisma`, `prisma/README.md`; prepare `prisma/migrations/<ts>_send_health_tier_changes_review_queue/migration.sql` (`send_health_daily` + `send_health_message_days` + `send.health_tracking_started_at` initialization + idempotent backfill strictly from currently available `send_events`, `send_health_windows`, `tier_changes`, `review_queue`, Q2 webhook table extensions); update `prisma/seed/platform.seed.ts` (including idempotent `send.health_tracking_started_at`).
2. **Core Errors, Domain Events & Cross-Module Public Helpers:**
   - Add bilingual error codes/messages (`src/core/errors/*`) and `"send.health_warning"` (`src/core/events/events.ts`).
   - Add `identity.public.ts` (`findTenantOwnerVerification`, `findTenantNamesByIds`), `domains.public.ts` (`hasSendableDomainForTenant`), `payment.repository.ts` (`hasSucceededPaymentForTenant`), and `DnsResolver.resolveA`.
3. **C1/C2 Durable Daily Aggregate & Distinct-Message Ingestion (`send_health_daily` + `send_health_message_days`):**
   - Extend `event.repository.ts` and `event.service.ts` (`ResultTxOps` + `applyInTransaction` atomic `send_health_daily` increments & `send_health_message_days` `INSERT IGNORE` + retention protection for `review_queue` and `send_health_daily` + bounded `MAX(health_window_days, 30) + 7` pruning for `send_health_message_days`, leaving `send.log_retention_days` untouched).
4. **Q2 Customer Webhook Extension (`account.health_warning`):**
   - Update `webhook.schemas.ts`, `webhook.repository.ts`, `webhook.service.ts`, and webhook worker/reconciler in `send.jobs.ts`.
5. **Tier Service Hardening:**
   - Update `tier.service.ts` & `tier.repository.ts` (remove `100000`, add trial owner phone/email verification in `assertCanSend`, add `lastHealthWindow` + `thresholds` to `getAccount`).
6. **Q8/C3/C4 Delivery Repository & Worker Fencing + Q4/Q5 Content Check & Review Queue:**
   - Update `email.repository.ts` (`send_accounts FOR SHARE` in `commitAcceptedMessages`, `cancelled` support in `finalizeClaimedMessageWithEvent`, `cancelQueuedMessagesBatchForTenant`, review/pause-aware `findQueuedMessagesForReconcile`).
   - Implement `content-check.service.ts`, `review-queue.repository.ts`, and `review-queue.service.ts`.
   - Integrate worker content check, review gate, and Q8/C4 pause cancellation/fencing/expired-lease reconciliation into `processSendDeliveryJob`, `reconcileSendDelivery`, and `cleanupOrphanSendPayloads`.
7. **Q1/C1/C2/Q3/Q6/Q7/C3 & U1-A/U1-B Health & Tier-Upgrade Engine:**
   - Implement `health.repository.ts` and `health.service.ts` (30-day rolling Option B evaluation from `send_health_daily`, exact `>= 7` distinct qualifying messages inside `[D-30d, D)` from `send_health_message_days`, **U1-A (`A2`)** warning-vs-deferred-auto-pause gating on 30-day observable data coverage, Q3 transition warning, shared `pauseAccountAndCancelQueued` + `drainAndCancelQueuedMessages` for Auto-Pause and Manual Staff Pause, `trial -> starter`, `starter -> trusted` with **U1-B (`B1`)** distinct 30-day observable data coverage AND 30-day Health Window monitoring coverage plus Q6 200 outcomes from `send_health_daily`, staff resume/tier/Enterprise-limit).
8. **Worker Schedules, Event Listeners & Admin HTTP Routes:**
   - Wire `send.events.ts`, `schedules.ts`, `worker.ts`, and `admin-send.{schemas,controller,routes}.ts` + mount `/admin/v1/send` in `api.ts`.
9. **Tests, Static Checks & Documentation:**
   - Write/update all Jest unit, route, webhook, aggregation, and concurrency suites; run `npx prisma validate`, `npm run check:circular`, `npm run lint`, `npm run typecheck`, `npm test`; author documentation deliverables; stop before Pre-PR Gate / Stage 3.

---

## 15. Known Limitations and External Dependencies

1. **Late Delivery Results Arriving *After* Per-Plan Raw Log Retention (`send_free` 3d / `starter` 14d):**
   - `send_health_daily` (C2) preserves 100% of all delivery outcomes recorded while a message is retained across the full 30-day rolling window for both Q1 and Q6.
   - Separately, by existing `send-events` design (`event.service.ts:242–243`), if an external MTA delivers a delayed complaint or bounce *after* `daily-retention-cleanup` has already purged that `send_messages` row (after day 3 on `send_free` or day 14 on `starter`), `DeliveryResultService.apply()` drops the late result as `message_not_found`. This is an existing platform retention boundary, not an aggregate truncation.
2. **Delivery Provider Semantics (At-Least-Once):** Neither SMTP/SMS (`notify()`) nor customer HTTP webhooks (`QUEUE_NAMES.WEBHOOKS`) guarantee provider-level exactly-once delivery if a worker crashes strictly after socket transmission and before committing the DB update; DB constraints and `dedupeKey`s guarantee at-most-once logical dispatch creation and safe retries.
3. **Ambiguous In-Flight Submission on Paused Account (`C4`):** If a delivery worker crashes mid-`MailServer.submit()` on a paused account and `MailServer.getSubmissionStatus()` returns `"unknown"`, the reconciler finalizes the message as `'failed'` (never re-enqueueing for a second submit) and raises alert `send_pause_ambiguous_inflight`. Customer-visible `status: "failed"` on this rare crash path does not prove the MTA rejected the message; the external outcome was unconfirmable.
4. **Non-Production Environment State & Forward-Looking Coverage Ramp-Up (`C2`, `U1-A = A2`, `U1-B = B1`):**
   - There is currently **no production environment**, and the current development/test database holds **synthetic/fake test data only** (not representative of real customer history; no historical production data recovery is required).
   - As a forward-looking production-readiness safeguard for future production launch (or any future environment where tracking initializes at `T0 = send.health_tracking_started_at` with prior non-purged `send_events`), migration backfills strictly from currently available `send_events` without altering `send.log_retention_days` (`3 / 14 / 30 / 30`). During initial coverage ramp-up, **30-day observable data coverage** (`T0 + 27d` on `send_free`, `T0 + 16d` on `starter`, `T0` on `growth`/`scale`; immediate for accounts created `>= T0`) governs **U1-A (`A2`)** automatic Health Window pause deferral (while Health Warnings evaluate immediately at `>= 7` distinct messages), and **both** 30-day observable data coverage **and** **30-day Health Window monitoring coverage** (`T0 + 30d` across all plans) govern **U1-B (`B1`)** automatic `starter -> trusted` upgrades (while manual staff promotion remains available at any time).
5. **External Adapters & Pre-PR Verification Gate:** Real MySQL 8.0.16+ CHECK enforcement, `send_health_daily` & `send_health_message_days` backfill SQL, `webhook_event_dispatches`/`webhook_deliveries` XOR CHECKs and symmetric unique indexes, `prisma generate`, live Redis/BullMQ schedules, and live MTA/DNSBL adapters remain unverified during Stage 2 and require a separately approved Pre-PR Verification Gate.

# Implementation Plan — Send Daily Usage, Stats, Monthly Quotas, Message Credits, Overage Billing & Retention

**Feature Folder:** `AGENT/features/send-usage-overage/`  
**Status:** Stage 1 Complete — All Technical & Business Decisions (`Q1–Q4`, `B1–B3`, `M1`, `Q-HIST-1`, `Q-HIST-2` Strict A2, and `C6` Send-Only Deferred Plan Changes) Confirmed; Zero Blockers Remaining; Awaiting Explicit Stage 1 Approval & Stage 2 Feature Branch Name  
**Last Updated:** 2026-12-06  
**Verified Base Context:** Workspace currently on `feat/send-ip-pools` (`HEAD` `554065ed06a3eb57d2e60b163263b6aea79a9314`, clean tracked working tree) compared against `origin/main` (`bb6197e48d2cbd6c4eafd1cccaa111948b618a8c`, PR #75). Stage 2 will branch from freshly fetched `origin/main` only after explicit Stage 1 approval.

---

## Decision Authority & Conflict-Resolution Policy

Per task instructions, precedence for all business rules and product behavior in this task is:
1. **Explicit final user decisions (Q1–Q4, B1–B3, M1)** — highest authority.
2. **BRD v1.8** for matters not explicitly decided by the user.
3. **Schema Lessons & Schema Guides** for database design conventions, where not conflicting with confirmed user decisions.
4. **Backend Architecture** for module boundaries and conventions, where not conflicting with confirmed user decisions.
5. **Existing code behavior** as implementation context and compatibility evidence, never overriding a confirmed business decision.

Every conflict between confirmed user decisions, project documents, and actual code is explicitly documented in **Section 2.3** rather than silently resolved. Global reference documents are untouched.

---

## 1. Scope, Requirements, and Acceptance Criteria

### 1.1 Business Objective
Deliver end-to-end Send monthly usage metering, dashboard usage reporting (`GET /api/v1/send/usage`), public stats API (`GET /v1/stats`), `send.monthly_messages` entitlement enforcement, **additional message credit purchases (independent FIFO credit lots with 1-calendar-month rollover across all Send plans including Free, payable via Wallet or Kashier)**, deduplicated 80% & 100% monthly usage warnings, completed-month metered overage billing (`send` → `billing/index.ts` → `send_overage_1k` + prepaid wallet / Kashier), and 13-month `send_usage_daily` retention — preserving existing PQ-2 daily quota and `send-events` counting invariants and strict Architecture §5 module boundaries (`billing` never reads `send_*` tables).

### 1.2 Confirmed Requirements Summary (Incorporating Final Q1–Q4, B1–B3, M1 Decisions)

1. **Daily Usage Counting (Confirmed Q1 — Option A):**
   - Preserve existing `send-emails` (PQ-2) and `send-events` (D6/D6u) counting semantics:
     - `sent`: counted on API acceptance (`email.repository.ts#commitAcceptedMessages`) by unique recipients, preserving PQ-2 daily quota and same-day scheduled-cancel refunds (`send_quota_refunds`).
     - `delivered`: counted from delivery events (`event.service.ts#DeliveryResultService.applyInTransaction`).
     - `bounced`: **hard bounces only** (`usageCounterFor`). Soft bounces remain strictly in `send_health_daily.soft_bounced` and MUST NOT increment `send_usage_daily.bounced`.
     - `complained`: counted from complaint events.
     - Event-based counting is idempotent (`UNIQUE (message_id, dedupe_key)` on `send_events`) and bucketed by UTC date of `send_events.occurred_at`.
   - **Monthly billable usage** is strictly derived from `sent` messages (minus messages consumed from purchased credit lots) — NEVER `sent + delivered + bounced + complained`.

2. **Monthly Entitlement & Canonical Plan Codes (Confirmed Q2 & B1):**
   - Entitlement key: **`send.monthly_messages`** (`valueType: "int"`, `unit: "messages/month"`), resolved via the Entitlements architecture (never hardcoded in Send business logic), respecting `entitlement_overrides` precedence.
   - Use existing canonical `plans.code` values without renaming or duplication:
     - `send_free`: `3,000`
     - `starter`: `50,000`
     - `growth`: `200,000`
     - `scale`: `1,000,000`

3. **Provisional Pricing (Confirmed B3):**
   - Seed `send_overage_1k` (`product: "send"`, `unit: "per_unit"`) with provisional price:
     - **`priceMonthlyPiasters = 1n`** (**1 Egyptian piaster = EGP 0.01 per 1,000 messages**, NOT 1 EGP).
   - Use this same provisional per-1,000-message catalog price for BOTH:
     - Additional message credit purchases (B2).
     - Paid-plan end-of-month Overage (Q4).
   - Final commercial pricing remains pending **BRD Q-01** approval. Because `priceMonthlyPiasters = 1n` (`> 0`), invoices follow the standard positive-amount Billing, Wallet, and Kashier lifecycle with no special zero-value invoice workflow.

4. **Additional Message Credit Purchases (Confirmed B2):**
   - Available to customers on **all Send plans, including Free (`send_free`, `starter`, `growth`, `scale`)**.
   - **Purchase units & payment methods:**
     - Each purchase unit = **1,000 messages**, priced via `catalog/quote` using `send_overage_1k` (`1` piaster/unit provisional) + `vat_rate` from `platform_settings` (BR-06).
     - Payable via **Wallet** OR **Kashier** for both Free and paid customers.
     - Credits are granted **only after successful payment confirmation** through the existing Billing payment lifecycle (Wallet debit commit or verified Kashier `SUCCESS` webhook).
     - Payment callbacks and credit granting are strictly idempotent (`UNIQUE (source_invoice_id)` on `send_credit_lots`).
   - **Validity & Rollover (Independent Credit Lots):**
     - Each purchase creates its own independent `send_credit_lots` row tracking purchased units, purchased messages, remaining messages, payment reference, purchase UTC month, and expiration.
     - Valid throughout the UTC calendar month in which it is purchased **AND** rolls over into the **immediately following UTC calendar month only**.
     - Remaining balance expires at the end of that following UTC calendar month (`expires_at = start of (purchase_month + 2 months) at 00:00:00.000Z`, exclusive).
     - Example: Jan purchase is usable in Jan and Feb and expires at `Mar 1 00:00:00Z`; a separate Feb purchase remains usable in Feb and Mar and expires at `Apr 1 00:00:00Z`.
     - Expired lots are **never** consumed.
   - **Consumption Priority (Strict Order):**
     1. **Purchased credits**, consuming the oldest eligible lot first (**FIFO**: `expires_at ASC, purchased_at ASC, id ASC`).
     2. **Current UTC calendar month's included plan allowance** (`send.monthly_messages`).
     3. **Overage** for paid plans (`starter`, `growth`, `scale`) **only**.
   - Purchased credits remain strictly separate from monthly included plan entitlements.

5. **Monthly Limits, Overage & 80%/100% Warnings (Confirmed Q3 & M1):**
   - **Free (`send_free`):**
     - Consumes eligible purchased credits first (FIFO), then up to `3,000` included messages for the current UTC calendar month.
     - Stops sending (`429 MONTHLY_LIMIT_EXCEEDED` + `Retry-After` to next UTC month start; partial admission on `/v1/emails/batch`) only when **both** eligible purchased credits AND current monthly included allowance are exhausted.
     - Never generates Overage invoices.
     - Purchasing additional credits immediately restores sending ability (subject to daily limits, pause state, and all other Send restrictions).
   - **Paid plans (`starter`, `growth`, `scale`):**
     - Consume eligible purchased credits first (FIFO), then current monthly included allowance (`50,000` / `200,000` / `1,000,000`).
     - Once both are exhausted, sending continues as billable Overage (calculated and billed at end of completed UTC calendar month).
   - **All plans:**
     - Continue enforcing `daily_limit`, account status, `sending_paused`, AUP, verified-domain, trial-recipient, and suppression checks.
     - **Monthly Usage Warnings (Confirmed M1 — Durable Outbox & Per-Channel Completion):**
       - Two bilingual (`ar` + `en`) templates seeded in `prisma/seed/platform.seed.ts`: **`send.usage_warning_80`** and **`send.usage_warning_100`**.
       - Channels: **Email** AND **In-App Notification** (both required, tracked independently per recipient and channel).
       - Recipients: **Tenant Owner** AND **all Active Developer users** belonging to that tenant.
       - Evaluated strictly against the **monthly included plan allowance** using `includedAllowanceConsumed` vs. `monthlyLimit` (`send.monthly_messages`) — never confusing purchased credits with the included plan entitlement and never labeling `planChargeableSent` as included usage.
       - **Durable source of truth:** Triggered atomically inside `commitAcceptedMessages` via `send_usage_warnings` (`UNIQUE (tenant_id, usage_month, threshold)`) + transactional `outbox.add(tx, "send.usage_warning_triggered", ...)` (inserted only when `INSERT IGNORE` affects 1 row). Dispatched by the existing outbox relay (`outbox-relay.ts`) to a **critical** listener (`eventBus.subscribeCritical`) that invokes `notify()` independently for every `(recipient, channel)` using `notifications.dedupe_key` (`notifications_dedupe_key_uq` — which hashes `${channel}:${rawKey}` so `email` and `in_app` never collide). `send_usage_warnings.completed_at` is written ONLY after all required recipients × both required channels have been durably recorded/queued. Any Redis cache key is strictly an optional read-only optimization set ONLY after `completed_at` is persisted in MySQL, and can NEVER suppress an incomplete warning or mark completion. External email delivery follows existing retryable at-least-once BullMQ `notifications` queue semantics (never claiming exactly-once external email delivery).

6. **Usage Calculation Formulas & Dashboard / Public APIs:**
   - **Canonical Monthly Usage Formulas (used identically across Dashboard, Warnings, and Overage):**
     ```ts
     planChargeableSent = Math.max(0, sentThisMonth - creditsUsedThisMonth);
     includedAllowanceConsumed = Math.min(planChargeableSent, monthlyLimit);
     remainingIncluded = Math.max(0, monthlyLimit - includedAllowanceConsumed);
     overageMessages = Math.max(0, planChargeableSent - monthlyLimit); // paid plans only; 0 for Free
     ```
     - `planChargeableSent` is NEVER labeled as included usage (it can exceed `monthlyLimit` on paid plans).
     - `includedAllowanceConsumed` and `remainingIncluded` drive dashboard plan-allowance display and 80%/100% warning threshold checks.
     - `overageMessages` drives paid-plan overage billing (`overageUnits = overageMessages > 0 ? Math.ceil(overageMessages / 1000) : 0`); Free stops when eligible purchased credits and included allowance are exhausted and never generates overage (`overageMessages = 0`).
   - `GET /api/v1/send/usage?month=YYYY-MM` (`owner`, `developer`): returns `planCode`, `monthlyLimit` (`send.monthly_messages`), `sentThisMonth`, `creditsUsedThisMonth`, `planChargeableSent`, `includedAllowanceConsumed`, `remainingIncluded`, `eligibleCreditsRemaining` & active credit lot breakdown (with expirations), `overageMessages`, `overageUnits`, estimated overage price from catalog quote (`{ amountPiasters, currency: "EGP" }` + VAT), and daily rows from `send_usage_daily` for `[periodStart, periodEnd)`.
   - `POST /api/v1/send/credits/purchase` (`owner` / billing-authorized dashboard caller): purchases `units` (× 1,000 messages) via `wallet` or `kashier` with `Idempotency-Key`.
   - `GET /api/v1/send/credits` (`owner`, `developer`): lists the tenant's independent credit lots (purchased, remaining, purchase month, expiration, active/expired status).
   - `GET /v1/stats?from&to` (public API key, `full` scope): returns daily `sent`, `delivered`, `bounced`, `complained` rows and totals from `send_usage_daily` for the requested UTC range.

7. **Completed-Month Overage Billing (Confirmed Q4.1–Q4.4 & B3):**
   - **Schedule & period (Q4.1):** Daily job at `01:30 UTC` (`send-overage-billing`) billing ONLY completed UTC calendar months (never the current incomplete month).
     - `period_start`: 1st day of completed month at `00:00:00 UTC`.
     - `period_end`: 1st day of following month at `00:00:00 UTC` (**exclusive**).
   - **Overage math (Q4.2 & B2):**
     - `planChargeableSent = Math.max(0, sentThisMonth - creditsUsedThisMonth)`
     - `includedAllowanceConsumed = Math.min(planChargeableSent, monthlyLimit)`
     - `remainingIncluded = Math.max(0, monthlyLimit - includedAllowanceConsumed)`
     - `overageMessages = Math.max(0, planChargeableSent - monthlyLimit)` *(paid plans only; Free never generates overage)*
     - `units = overageMessages > 0 ? Math.ceil(overageMessages / 1000) : 0` (`1 → 1`, `1,000 → 1`, `1,001 → 2`, `2,400 → 3`).
     - **Historical entitlement resolution (Confirmed `Q-HIST-1`, `Q-HIST-2` Strict A2 & `C6` Send-Only Deferred Plan Changes):**
       - **Completed billing period vs. subscription effective intervals:** Overage billing always evaluates a **completed UTC calendar month** `[periodStart, periodEnd)` (e.g. `2026-01-01T00:00:00.000Z` to `2026-02-01T00:00:00.000Z`), which is distinct from an individual Send subscription's effective plan intervals `[effective_from, effective_to)` stored in `subscription_plan_history`.
       - **Deferred Send plan changes (`C6` — Send only):** For `product === "send"` subscriptions ONLY, any plan upgrade OR downgrade is deferred until `current_period_end` (`pending_plan_id`, `effectiveDate = current_period_end`, zero immediate proration invoice). The active plan and its limits remain effective until `current_period_end` and never retroactively affect a completed billing period. Existing **Workspace** and **Personal** subscription behavior (including immediate upgrades with proration) remains completely unchanged.
       - **Strict Option A2 (`Q-HIST-1` & `Q-HIST-2` — `asOf = periodEnd - 1ms`, zero exceptions):** Overage billing determines the plan and its `send.monthly_messages` allowance **strictly at `asOf = periodEnd - 1ms`** (`YYYY-MM-lastDay 23:59:59.999Z`) from `subscription_plan_history` (plus any `entitlement_overrides` effective at `asOf`), NEVER from the subscription's live state at job execution time (`01:30 UTC`). No allowance proration, no period splitting, and no paid-period protection exception:
         - *End-of-period cancellation example:* Customer is on `starter` (`50,000`) with effective interval `[2026-01-01T00:00:00.000Z, 2026-02-01T00:00:00.000Z)`, schedules `cancelAtPeriodEnd = true`, and flips to `cancelled`/Free before `01:30 UTC` (closing `effective_to = 2026-02-01T00:00:00.000Z`). At `asOf = 2026-01-31T23:59:59.999Z`, `effective_from <= asOf < effective_to` matches `starter` (`50,000`), so January overage is calculated against `50,000` (not Free's `3,000`).
         - *Mid-month end example (strict A2):* Customer's paid Send subscription ends on `2026-01-15T00:00:00.000Z` (`effective_to = 2026-01-15T00:00:00.000Z`) and the customer is Free at `asOf = 2026-01-31T23:59:59.999Z`. Because `effective_to < asOf`, the plan effective at `asOf` is Free → zero overage invoice for January.
   - **Invoice creation (Q4.3):** Standalone overage invoice per `(tenantId, periodStart, periodEnd)` created through `src/modules/billing/index.ts` (Billing never reads `send_*` tables), using `generateInvoiceNumber()`, `invoice_lines(kind: "overage", period_start, period_end)`, catalog quote pricing (`send_overage_1k`, provisional `1` piaster/unit), and `vat_rate` from `platform_settings` (BR-06). Strictly idempotent — re-runs never create duplicates.
   - **Wallet & Kashier (Q4.4):** All-or-nothing wallet settlement: if wallet balance covers the full invoice total, debit full amount via `debitWallet(..., reason: "overage")` + `Payment(method: "prepaid_balance", status: "succeeded")` and mark invoice `paid`. If balance is insufficient, zero partial debit — keep invoice `open` for existing Kashier flow (`POST /api/v1/billing/invoices/:id/pay` + `kashier-webhook.jobs.ts`).

8. **13-Month Retention (BRD §28):**
   - Send handler on `daily-retention-cleanup` (`0 2 * * *` UTC) deletes `send_usage_daily` rows older than 13 UTC months in bounded batches while preserving rows within 13 months.

### 1.3 Acceptance Criteria
- `send_usage_daily` preserves existing PQ-2 `sent` acceptance + refund counting and `send-events` D6/D6u idempotent UTC `occurred_at` counting (`delivered`, hard `bounced`, `complained`; soft bounces excluded from `send_usage_daily.bounced`).
- `send.monthly_messages` is seeded on canonical codes (`send_free`: 3,000, `starter`: 50,000, `growth`: 200,000, `scale`: 1,000,000) and `send_overage_1k` is seeded at provisional `priceMonthlyPiasters = 1n` (`0.01 EGP` per 1,000 messages); allowances are resolved through Entitlements (with override precedence, zero hardcoded plan limits).
- Customers on **all plans including Free** can purchase additional message credits (1,000 messages/unit) via Wallet or Kashier; credits are granted idempotently only after confirmed payment, tracked as independent lots valid for purchase month + next UTC calendar month, expired at end of following month, and consumed FIFO before monthly included allowance.
- Free stops sending only when both eligible purchased credits and its 3,000 monthly included allowance are exhausted, never generates Overage invoices, and resumes sending after purchasing additional credits.
- Paid plans consume purchased credits (FIFO) → monthly included allowance → Overage (billed once per completed UTC calendar month `[period_start, period_end)` for `ceil(overage_messages / 1000)` units with VAT; full Wallet debit `reason: "overage"` or open Kashier invoice with zero partial debit).
- **Q-HIST-1, Q-HIST-2 (Strict A2) & C6 (Send-Only Deferred Plan Changes):** For `product === "send"` only, both upgrades and downgrades defer to `current_period_end` (`pending_plan_id`), while Workspace and Personal subscription behavior (including immediate upgrades) remains unchanged. Completed UTC calendar-month overage strictly evaluates `asOf = periodEnd - 1ms` against `subscription_plan_history` (plus `entitlement_overrides` effective at `asOf`) with zero proration, zero period splitting, and zero paid-period protection exception — billing paid plans active at `periodEnd - 1ms` even if cancelled/renewed before `01:30 UTC`, and treating subscriptions that ended mid-month before `periodEnd` as Free at `asOf`.
- `send.usage_warning_80` and `send.usage_warning_100` (`ar`/`en`, `email` + `in_app`) durably notify Tenant Owner and all Active Developers via `send_usage_warnings` (`UNIQUE (tenant_id, usage_month, threshold)`) + transactional outbox + per-`(recipient, channel)` `notifications.dedupe_key` tracking; crashes after one channel succeeds resume and complete the missing channel on retry; evaluated strictly on `includedAllowanceConsumed` vs. `monthlyLimit`.
- `GET /api/v1/send/usage?month=YYYY-MM` and `GET /v1/stats?from&to` return accurate, tenant-isolated data consistent with `send_usage_daily`, credit lots, and the explicit `planChargeableSent` / `includedAllowanceConsumed` / `remainingIncluded` / `overageMessages` formulas.
- `send_usage_daily` rows older than 13 months are deleted by the Send retention handler; rows ≤ 13 months are preserved.

---

## 2. Review Findings, Codebase Verification & Conflict Analysis

### 2.1 References Reviewed
- **BRD v1.8 (`AGENT/foundation/brd_extracted.txt`):** §12.4, FR-PRC-03, FR-BIL-06, BR-06, §15, §17, §25, §26, §27, §28, §31, §33.
- **Schema Lessons (`AGENT/foundation/schema_lessons.txt`):** `send_usage_daily`, `catalog` (`send_free`/`starter`/`growth`/`scale`, `send_overage_1k`, `plan_entitlements`), `billing` (`invoice_lines`, `wallet_ledger`).
- **Backend Architecture & Project Context (`AGENT/project-context/`):** §5 (module boundaries), §12 (piasters + `vat_rate`), §15 (`{ amountPiasters, currency }`), `MODULE_DEPENDENCIES.md`, `BACKGROUND_JOBS_AND_EVENTS.md`.
- **Desktop Mockups (`AGENT/foundation/MailReal-Desktop-Complete.html`):** Screens `9.1`, `0.4`, `8.7`.

### 2.2 Verified Codebase State & Architectural Implications
1. **`send_usage_daily` schema (unchanged):**
   - Already exists in `prisma/schema/send.prisma` (lines 211–222) and `prisma/migrations/20261130120000_send_messages_events_suppressions_usage/migration.sql` (lines 96–109) with PK `(tenant_id, day)`, `UNSIGNED` counters, `CHECK >= 0`, and FK `tenants(id) ON DELETE CASCADE`. Keeps exact 6 Schema Lessons columns.
2. **Existing PQ-2 daily quota & `send-events` counting:**
   - `email.repository.ts#commitAcceptedMessages` (lines 599–627) increments `send_usage_daily.sent` at API acceptance; `cancelScheduledMessage` (lines 820–836) decrements `sent` and records `send_quota_refunds`; `send-quota-reconcile` syncs Redis floors.
   - `event.service.ts#DeliveryResultService.applyInTransaction` (lines 370–403) increments `delivered`, hard `bounced`, `complained` idempotently (`UNIQUE (message_id, dedupe_key)`) on UTC `occurred_at`; soft bounces stay strictly in `send_health_daily.soft_bounced`.
3. **Catalog seeds & Entitlements:**
   - `prisma/seed/catalog.seed.ts` (both `HEAD` and `origin/main`) seeds `send_free`, `starter`, `growth`, `scale` with `send.log_retention_days` (and `support.level` on `origin/main`). Adding `send.monthly_messages` and `send_overage_1k` (`priceMonthlyPiasters: 1n`) fits seamlessly with create-if-missing `update: {}` upserts.
   - `entitlement.service.ts#resolve()` selects a single `subscription` across products (`findLiveSubscription`), so multi-product tenants (e.g. Workspace + Send) or Send Free tenants need a product-scoped resolver (`resolveProductEntitlement(tenantId, "send", "send.monthly_messages", "send_free")`) exported from `billing/index.ts` that checks unexpired `entitlement_overrides` first, then the live `send` subscription's `plan_entitlements`, falling back to `send_free`.
4. **Wallet top-up & Wallet debit compatibility with Free Send accounts & 1-piaster provisional pricing:**
   - **`wallet.service.ts:150` & MySQL `wallet_ledger_amount_nonzero_chk`:** With B3 `priceMonthlyPiasters = 1n`, any purchase or overage of `>= 1` unit produces `subtotalPiasters >= 1n` and `totalPiasters >= 1n`, passing `debitWallet` (`amountPiasters > 0n`) and MySQL `CHECK (amount_piasters <> 0)` cleanly through the normal Billing lifecycle.
   - **Important verified constraint in `wallet.service.ts:390–398` (`topUpWallet`):** Currently `topUpWallet` checks `db.subscription.findFirst({ where: { tenantId, status: "active" } })` and rejects tenants with no paid `active` subscription (`409 WALLET_TOP_UP_NOT_ALLOWED { reason: "no_subscription" }`). To honor **B2** (*"Both payment methods [Wallet and Kashier] are available to Free and paid customers"*), `topUpWallet` must also permit an `active` tenant that has the `send` product enabled (`tenant_products` where `product = 'send'`), so standalone Send Free tenants can fund their Wallet before buying message credits.
   - **`billing_profiles` prerequisite:** Both `topUpWallet` (`wallet.service.ts:400–403`) and `checkout` (`payment.service.ts:210–213`) require a `billing_profiles` row (`422 BILLING_PROFILE_REQUIRED`) for Egyptian tax invoices (`invoices.billing_snapshot`, FR-BIL-07). Send credit purchases (Wallet and Kashier) will enforce the same `BILLING_PROFILE_REQUIRED` guard.
   - **`InvoiceLineKind` & `WalletLedgerReason`:** In `subscription.service.ts:762`, `InvoiceLineKind.credit` is used for **negative** proration credits, whereas `InvoiceLineKind.addon` is used for positive catalog add-on purchases (and `invoice-pdf.service.ts` renders both `addon` and `overage` on standard Arabic tax invoices `"فاتورة ضريبية"`). Therefore:
     - Additional message credit purchases use `invoice_lines.kind = "addon"` (description `"send_overage_1k"`, quantity = purchased units).
     - End-of-month overage billing uses `invoice_lines.kind = "overage"` (description `"send_overage_1k"`, quantity = overage units, `period_start`, `period_end`).
     - Wallet debit for end-of-month overage uses `WalletLedgerReason = "overage"`.
     - Wallet debit for additional message credit purchases uses a new additive enum value `WalletLedgerReason = "credit_purchase"` (appended to `wallet_ledger.reason` ENUM in the B2 migration so Free/paid credit purchases are never mislabeled as `overage`).
   - **Real Kashier minimum amount note (Q-01):** `piastersToDecimalString(1)` formats cleanly as `"0.01"` and `FakePaymentGateway` accepts any positive piaster amount (`>= 1`). Note for production cutover: live Kashier may enforce a gateway minimum order amount (e.g., `1.00 EGP` = `100` piasters), which will be resolved naturally once Q-01 commercial pricing is finalized.
5. **Notifications, Outbox Relay & Durable Warning Deduplication (M1 — Verified Code Paths):**
   - `prisma/schema/platform.prisma:66` (`notifications.dedupe_key CHAR(64) UNIQUE`) and `src/modules/platform/notifications/notification.service.ts:52–63,132–166,202–310`:
     - `normalizeNotificationDedupeKey(channel, rawKey)` hashes `${channel}:${rawKey}` with SHA-256, so `email` and `in_app` NEVER collide on `notifications_dedupe_key_uq`.
     - `in_app` inserts `status = "sent"` and returns `{ notificationId, queued: true }` (catching `P2002` idempotently on retry).
     - `email` inserts `status = "queued"` and enqueues to BullMQ `queues.notifications`; if BullMQ enqueue fails (`lines 290–310`), `notify()` marks the row `status = "failed"` and returns `{ notificationId, queued: false }` without throwing — and a later retry with the same `dedupeKey` automatically reclaims `status = "failed"` → `"queued"` and re-enqueues (`lines 234–253`), while an already-`queued`/`sent` row returns `{ queued: true }` as a no-op!
   - `src/core/events/outbox-relay.ts:29–72`: `claimAndDispatchOne()` claims unpublished `outbox_events` with `FOR UPDATE SKIP LOCKED`, awaits `eventBus.publish(...)` (including `subscribeCritical` handlers), and marks `published_at = NOW()` ONLY if no critical handler throws; any throw leaves `published_at = NULL` for automatic retry.
   - `src/modules/identity/index.ts` exports `findActiveTenantUsersByRoles(tenantId, ["owner", "developer"])` (already reused by `health.service.ts:994`).
   - Combining a durable logical warning record `send_usage_warnings` (`UNIQUE (tenant_id, usage_month, threshold)` + `completed_at`) written atomically with `outbox.add(tx, "send.usage_warning_triggered", ...)` and a `subscribeCritical` handler that checks every `(recipient, channel)` and throws whenever `notify()` fails or returns `queued: false` guarantees crash-safe completion of BOTH `email` and `in_app` without relying on Redis as source of truth.
6. **Subscription & Entitlement History Gap and Minimum Reliable Solution for Confirmed `Q-HIST-1` (Option A2):**
   - **`subscriptions` (`prisma/schema/billing.prisma:105–128`):** Has NO history table. Renewals (`kashier-webhook.jobs.ts:415–425`), immediate upgrades (`kashier-webhook.jobs.ts:698–701`), and cancellations (`billing.jobs.ts:509, 623`) **mutate `plan_id` and `status` in place**. Current subscription rows therefore CANNOT reconstruct the plan active at `periodEnd - 1ms` once a renewal or cancellation sweep has run before `01:30 UTC`.
   - **Existing `subscription.service.ts#changeSubscription` (`lines 868–1110`):** Currently defers downgrades (`pending_plan_id`, `effectiveDate = currentPeriodEnd`), but applies **upgrades immediately with proration** (`effectiveDate: "immediate"`). Per confirmed **Q-HIST-1 Decision #1**, Send (`product === "send"`) upgrades AND downgrades must BOTH be deferred until the next renewal period (documented as Conflict **C6** in §2.3; Workspace/Personal behavior preserved untouched).
   - **`entitlement_overrides` (`prisma/schema/billing.prisma:159–171`, `prisma/migrations/20261021160000_billing_init/migration.sql:58–70`):** Stores `(id, tenant_id, key, value, reason, expires_at, created_by)` with NO `created_at` or `revoked_at` columns. Adding additive `created_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)` and `revoked_at DATETIME(3) NULL` allows evaluating overrides effective at `asOf = periodEnd - 1ms` without breaking existing reads.
   - **Minimum reliable historical-data solution (Billing-owned, Architecture §5 compliant):** Add append-only **`subscription_plan_history`** in `prisma/schema/billing.prisma` recording contiguous half-open `[effective_from, effective_to)` plan intervals (with `plan_id`, `plan_code`, and `monthly_messages_limit` snapshot) atomically in every Send subscription lifecycle transaction (initial activation, renewal/plan change at `subscription.currentPeriodEnd`, cancellation closing at exact `subscription.currentPeriodEnd`, and dunning `ended`), plus migration backfill for existing Send subscriptions (see §7.2). Overage billing queries `subscription_plan_history` at `asOf = periodEnd - 1ms` and NEVER relies on live `subscriptions.plan_id` or `subscriptions.status`.
7. **Installed Prisma Version & Interactive Transaction Configuration (Verified):**
   - **Installed version:** `package.json` declares `"@prisma/client": "^6.4.0"` and `"prisma": "^6.4.0"`; `node_modules/@prisma/client/package.json` and `node_modules/prisma/package.json` confirm **`6.19.3`** installed.
   - **Global client config:** `src/core/db/client.ts:8–20` constructs `new PrismaClient({ datasources, log })` with **no global `transactionOptions`**, so Prisma 6.19.3 interactive-transaction defaults (`maxWait: 2_000` ms, `timeout: 5_000` ms) apply whenever options are omitted. `src/core/db/transaction.ts:6–25` defines `TRANSACTION_MAX_WAIT_MS = 10_000` and prohibits external HTTP/SMS/email calls inside transactions.
   - **Verified module conventions:**
     - **Send locking repositories** consistently use **`{ maxWait: 15_000, timeout: 30_000 }`**: `src/modules/send/emails/email.repository.ts:656`, `src/modules/send/tiers/health.repository.ts:21` (`SEND_LOCK_TX_OPTIONS`), `suppressions/suppression.repository.ts:17–18`, `templates/template.repository.ts:15–16`, `webhooks/webhook.repository.ts:33–34`.
     - **Billing locking services/jobs** consistently use **`{ maxWait: 10_000, timeout: 30_000 }`**: `src/modules/billing/billing.jobs.ts:674, 796` (`walletRenewalDebitJob`) and `src/modules/billing/kashier-webhooks/kashier-webhook.jobs.ts:53–57, 1470` (explicitly noting sequential queries over remote DB RTT exceed Prisma's `2s / 5s` defaults).
   - **Design rule & caveat:** Match each module's verified options, keep transactions strictly SQL-only with zero external I/O or waits, and **never claim `{ maxWait, timeout }` guarantees prevention of `P2028`** (see §10).

### 2.3 Document / Code Conflicts Discovered & Resolutions

| # | Conflicting Source & Section | Existing Requirement / Code Behavior | Confirmed User Decision | Resolution & Implementation Impact |
|---|---|---|---|---|
| **C1** | Initial task prompt & `Schema_Guides/Schema_send` ("for every `send_events` row of type `sent`, `delivered`, `bounced`, `complained`, add 1") vs. `email.repository.ts` (PQ-2) & `event.service.ts` (D6/D6u) | `sent` counted at acceptance (PQ-2); `bounced` counts hard bounces only (D6); delivery events deduplicated once per `(message_id, recipient, category)` (D6u). | **Q1 Option A confirmed:** Preserve existing PQ-2 and D6/D6u behavior. | Keep existing counting intact; never double-count `sent` on `send_events(type='sent')`; exclude soft bounces from `send_usage_daily.bounced`. |
| **C2** | Earlier Q2 draft (`send_starter`/`send_growth`/`send_scale`) vs. `catalog.seed.ts` & `Schema_Lessons` (`starter`/`growth`/`scale`) | Existing seeded Send plan codes are `send_free`, `starter`, `growth`, `scale`. | **B1 confirmed:** Use existing canonical codes `send_free`, `starter`, `growth`, `scale` without renaming or duplication. | Seed `send.monthly_messages` on `send_free`, `starter`, `growth`, `scale`. |
| **C3** | `wallet.service.ts:390–398` (`topUpWallet` requires `active` paid `subscription`) vs. **B2** (Wallet payment available to Free and paid customers) | Standalone Send Free accounts have no paid `subscriptions` row, so `topUpWallet` currently rejects them with `409 WALLET_TOP_UP_NOT_ALLOWED`. | **B2 confirmed:** Both Wallet and Kashier must be available to Free and paid Send customers. | Update `topUpWallet` to allow `active` tenants that have either an `active` subscription OR an active `send` `TenantProduct`. |
| **C4** | Prior Stage 1 provisional price `0n` (which blocked Wallet & Kashier settlement) vs. **B3** | `debitWallet` rejects `<= 0n`, MySQL `wallet_ledger_amount_nonzero_chk` rejects `0`, and Kashier cannot settle `0.00` EGP. | **B3 confirmed:** Set provisional `send_overage_1k` `priceMonthlyPiasters = 1n` (`0.01 EGP` per 1,000 messages) for both credit purchases and overage; no special zero-value invoice workflow. | Use standard Billing/Wallet/Kashier positive-amount lifecycle throughout; final commercial pricing remains tracked under **BRD Q-01**. |
| **C5** | Earlier Stage 1 inclusive `period_end` vs. **Q4.1** | `invoice_lines.period_end` is `@db.Date`; `dunning.service.ts` uses exclusive next-month 1st day. | **Q4.1 confirmed:** Exclusive `[period_start, period_end)` where `period_end` = 1st day of following UTC month at `00:00:00 UTC`. | All usage/overage queries, `invoice_lines`, and `order_snapshot` use half-open `[periodStart, periodEnd)`. |
| **C6** | `subscription.service.ts#previewSubscriptionChange` & `changeSubscription` (`lines 868–1110`) + `kashier-webhook.jobs.ts:698` vs. **Q-HIST-1 & C6 (Confirmed)** | Existing code defers downgrades (`pending_plan_id`), but executes **upgrades immediately** with proration (`effectiveDate: "immediate"`), mutating `subscriptions.plan_id` mid-period. | **Q-HIST-1 & C6 confirmed (Send-only scope):** Both Send upgrades AND downgrades are deferred until `current_period_end`; active plan & limits remain effective until `current_period_end`; Workspace and Personal behavior remains unchanged. | Scope deferred upgrades strictly to `subscription.product === "send"` (`pending_plan_id`, `effectiveDate = current_period_end`, zero immediate proration invoice; `applyRenewalActivationInTx` applies `pending_plan_id` at `current_period_end`). Preserve existing Workspace and Personal immediate-upgrade behavior untouched. |

---

## 3. Confirmed Decisions, Proposed Implementation Details, and Remaining Commercial Note

### 3.1 Confirmed Decisions (Final — Locked)
- **Q1:** Preserve existing PQ-2 `sent` acceptance + refund counting and `send-events` D6/D6u (hard bounces only; soft bounces in Send Health only; UTC `occurred_at`; idempotent event counting).
- **Q2 & B1:** Entitlement key `send.monthly_messages` on canonical codes `send_free` (`3,000`), `starter` (`50,000`), `growth` (`200,000`), `scale` (`1,000,000`), resolved via Entitlements (no hardcoded limits in Send logic).
- **B2 (Additional Message Credits):**
  - Available on **all Send plans including Free**; 1 unit = 1,000 messages; payable via **Wallet** or **Kashier**; granted idempotently only after confirmed payment.
  - Independent credit lots (`send_credit_lots`), valid for purchase UTC calendar month + immediately following UTC calendar month only, expiring at `00:00:00.000Z` on the 1st of `(purchase_month + 2)`. Expired lots never consumed.
  - Consumption priority: (1) Purchased credits oldest eligible lot first (**FIFO**) → (2) Current UTC calendar month's included plan allowance → (3) Overage (paid plans only).
  - Free stops sending only when both eligible purchased credits AND current monthly included allowance are exhausted; never generates Overage invoices; resumes sending upon successful credit purchase.
  - Paid plans consume purchased credits (FIFO) → included allowance → Overage billed at completed month end.
- **B3 (Provisional Pricing):** `send_overage_1k` seeded with **`priceMonthlyPiasters = 1n`** (`1` piaster = `EGP 0.01` per 1,000 messages), used for both additional message credit purchases and paid-plan overage. Provisional only; final commercial pricing remains pending **BRD Q-01**. No zero-value invoice workflow.
- **Q4.1–Q4.4 (Overage Billing):** Completed UTC calendar months only (`01:30 UTC` daily job); `period_start` = 1st of month `00:00:00 UTC`, `period_end` = 1st of next month `00:00:00 UTC` (exclusive); `units = ceil(overage_messages / 1000)`; standalone idempotent invoice via `billing/index.ts` (Billing never reads `send_*` tables) with VAT from `platform_settings`; all-or-nothing Wallet debit (`reason: "overage"`) or open Kashier invoice with zero partial debit.
- **Q-HIST-1, Q-HIST-2 (Strict A2) & C6 (Send-Only Deferred Plan Changes):**
  - **Deferred Plan Changes — Send Only (`C6`):** For `product === "send"` subscriptions ONLY, both upgrades and downgrades are deferred until `current_period_end` (`pending_plan_id`, `effectiveDate = current_period_end`, zero immediate proration invoice). Existing **Workspace** and **Personal** subscription behavior (including immediate upgrades) is preserved completely unchanged.
  - **Strict Option A2 (`Q-HIST-1` & `Q-HIST-2`):** The historical plan and `send.monthly_messages` allowance for a completed UTC calendar month `[periodStart, periodEnd)` are determined **strictly at `asOf = periodEnd - 1ms`** (`YYYY-MM-lastDay 23:59:59.999Z`) from durable Billing-owned `subscription_plan_history` (individual subscription intervals `[effective_from, effective_to)`) plus `entitlement_overrides` effective at `asOf` — NEVER from live `subscriptions` state at job runtime.
  - **No proration, no period splitting, no paid-period protection exception:**
    - If a paid Send subscription was active at `periodEnd - 1ms` and then became `cancelled`/Free (or renewed onto a different plan) before `01:30 UTC`, the completed month is billed against the paid plan effective at `periodEnd - 1ms` (e.g., `starter` `50,000`, not Free `3,000`).
    - If a paid Send subscription ended *mid-month* (e.g., `effective_to = Jan 15 00:00:00Z`) and the customer is Free at `Jan 31 23:59:59.999Z`, strict A2 resolves Free at `asOf` → zero overage invoice for January.
- **M1 (Usage Warning Notifications):** Bilingual (`ar` + `en`) templates `send.usage_warning_80` and `send.usage_warning_100`; channels **Email** + **In-App Notification**; recipients **Tenant Owner + all Active Developer users**; at most once per `(tenant, billingMonth, threshold)` independently, evaluated strictly against monthly included plan entitlement (never confusing purchased credits with included allowance).

### 3.2 Proposed Implementation Details (Non-Business Conventions)
- **Credit Purchase & Listing Routes:**
  - `POST /api/v1/send/credits/purchase` (`requireAuth`, `requireStatus("full")`, `requireRole("owner", "developer")` — or `requirePermission("billing.buy")` for purchase if billing-scoped; let's verify role vs permission: `owner` has `billing.buy`, and `requirePermission("billing.buy")` matches `/api/v1/billing/checkout` and `/api/v1/billing/wallet/top-up`!), `idempotency("send.credits.purchase")`, body `{ units: int >= 1, paymentMethod: "wallet" | "kashier" }`.
  - `GET /api/v1/send/credits` (`requireAuth`, `requireStatus("full")`, `requireRole("owner", "developer")`): returns active balance and paginated/sorted independent lots (`purchasedAt`, `purchaseMonth`, `expiresAt`, `unitsPurchased`, `messagesPurchased`, `messagesRemaining`, `status: "active" | "exhausted" | "expired"`).
- **Dashboard Usage & Public Stats Routes:**
  - `GET /api/v1/send/usage?month=YYYY-MM` (`requireAuth`, `requireStatus("full")`, `requireRole("owner", "developer")`).
  - `GET /v1/stats?from&to` (`apiKeyAuth`, `apiKeyRateLimiter()`, `requireStatus("read-only")`, `requireScope("full")`, default last 30 UTC days, max 400-day span).
- **Outbox Events (Architecture §5 & M1 Durable Warnings):**
  - `"billing.send_credits_purchased"` in `src/core/events/events.ts`: `{ tenantId, invoiceId, paymentId, paymentMethod, units, messages, purchasedAt }` — emitted transactionally by Billing in BOTH the Kashier webhook handler (`snapshot.action === "send_credits"`) AND the Wallet credit-purchase transaction; consumed in `src/modules/send/send.events.ts` via `eventBus.subscribeCritical` → `sendCreditService.grantCreditsFromPurchase(...)` (idempotent on `UNIQUE (source_invoice_id)`). For Wallet purchases, `send` also invokes `grantCreditsFromPurchase` immediately post-commit so sending resumes immediately while the outbox event guarantees crash recovery.
  - `"send.usage_warning_triggered"` in `src/core/events/events.ts`: `{ warningId, tenantId, usageMonth, threshold, monthlyLimit, includedAllowanceConsumed, remainingIncluded }` — emitted transactionally inside `commitAcceptedMessages` ONLY when `INSERT IGNORE INTO send_usage_warnings` inserts the unique `(tenant_id, usage_month, threshold)` row (`affectedRows === 1`). Consumed via `eventBus.subscribeCritical` in `send.events.ts` → `sendUsageService.processUsageWarningEvent(...)`, which dispatches `email` + `in_app` to Owner + Active Developers (non-immediate, queued on `queues.notifications`), verifies `queued === true` per channel (throwing on any failure so `outbox-relay.ts` retries without marking `published_at`), and sets `send_usage_warnings.completed_at` ONLY when all required recipients × both required channels have succeeded. Optional Redis hint `send:usage:warned:{tenantId}:{YYYY-MM}:{threshold}` may ONLY be written after `completed_at` is durably persisted and is NEVER consulted by the warning delivery/retry processor.

### 3.3 Remaining Technical Notes & Commercial Note (Zero Open Business Blockers)

- **Technical Notes (Non-Blocking, No Invented Rules):**
  1. **`entitlement_overrides` historical baseline:** Adding additive `created_at` (default `CURRENT_TIMESTAMP(3)`) and `revoked_at` (`NULL`) on `entitlement_overrides` enables strict A2 override lookup at `asOf = periodEnd - 1ms` (`created_at <= asOf AND (expires_at IS NULL OR expires_at > asOf) AND (revoked_at IS NULL OR revoked_at > asOf)`). Pre-existing override rows (if any) have no prior creation timestamp and default to migration time, and no override write API exists yet in `src/`.
  2. **Pre-existing Send subscription backfill:** The additive migration backfills 1 `subscription_plan_history` row per existing non-trialing `send` subscription from its current `plan_id`, `current_period_start`, and `current_period_end` (`change_reason = 'backfill'`); pre-migration plan changes that already overwrote `subscriptions.plan_id` before deployment cannot be reconstructed retroactively from `subscriptions`.
- **Non-Blocking Commercial Note — `BRD Q-01` (Final Commercial Pricing):**
  - `send_overage_1k` (`priceMonthlyPiasters = 1n` = EGP 0.01 per 1,000 messages) and the four Send plan base prices remain provisional pending business confirmation under BRD Q-01. All pricing is read dynamically from `catalog.addons` / `catalog.plans` via `catalog/quote`, so updating prices in the catalog requires zero code changes.
- **No unresolved business or technical blockers remain.** All decisions (`Q1–Q4`, `B1–B3`, `M1`, `Q-HIST-1`, `Q-HIST-2`, `C6`) are confirmed and verified.

---

## 4. Existing Functionality & Components to Reuse

| Component | Location | How We Reuse It |
|---|---|---|
| `send_usage_daily` table & CHECKs | `prisma/schema/send.prisma`, `20261130120000_...` | Unchanged 6 columns; daily stats, monthly totals, 13-month retention. |
| PQ-2 acceptance & refund counting | `src/modules/send/emails/email.repository.ts`, `tiers/{quota-lua,tier.service}.ts` | Preserved intact; extended with FIFO credit consumption + Free monthly guard + Redis monthly counter. |
| Delivery result counting (D6/D6u) | `src/modules/send/events/event.{service,repository}.ts` | Preserved intact (`delivered`, hard `bounced`, `complained`, UTC `occurred_at`, `UNIQUE (message_id, dedupe_key)`). |
| Product-scoped plan lookup | `src/modules/billing/index.ts#getLivePlanCodeForProduct` | Resolve live `send` subscription plan (fallback `send_free`). |
| Catalog quote engine | `src/modules/catalog/index.ts#quote` | Price `send_overage_1k` (provisional `1n`, respecting `price_changes` + `vat_rate`) for dashboard estimate, credit purchases, and overage invoices. |
| Invoice numbering, creation & Kashier sessions | `src/modules/billing/payments/payment.{repository,service}.ts` (`generateInvoiceNumber`, `createDraftInvoice`, `openSessionForInvoice`, `payInvoice`) | Standard `INV-YYYYMMDD-XXXXXXXX` numbers, invoices + lines, Kashier sessions, and idempotency checkpoints. |
| Prepaid wallet ledger & locking | `src/modules/billing/wallet/wallet.service.ts` (`lockTenant`, `getWalletBalance`, `debitWallet`, `topUpWallet`), `billing.jobs.ts#walletRenewalDebitJob` | Tenant-locked all-or-nothing Wallet debit for both overage (`reason: "overage"`) and credit purchases (`reason: "credit_purchase"`). |
| Outbox & critical listeners | `src/core/events/{outbox,outbox-relay,event-bus,events}.ts`, `src/modules/send/send.events.ts` | Durable `billing.send_credits_purchased` and `send.usage_warning_triggered` events (`subscribeCritical` + `FOR UPDATE SKIP LOCKED` relay retry) so credit grants and multi-channel usage warnings are crash-safe. |
| Platform notifications & durable dedupe | `src/modules/platform/notifications/notification.service.ts` (`notify`, `dedupeKey`, failed-row reclaim), `identity/index.ts` (`findActiveTenantUsersByRoles`) | Independent per-`(recipient, channel)` delivery of `send.usage_warning_80` / `send.usage_warning_100` (`email` + `in_app`) to Owner + Active Developers via `notifications_dedupe_key_uq` + `send_usage_warnings`. |
| Single-runner job lock | `src/modules/send/send.jobs.ts#withSendSystemLock` | Guard `runSendUsageRetention` and `runSendOverageBilling` via `system_locks` `FOR UPDATE NOWAIT`. |
| Auth, RBAC, scope, idempotency, validation middleware | `requireAuth`, `requireStatus`, `requireRole`, `requirePermission`, `apiKeyAuth`, `apiKeyRateLimiter`, `requireScope`, `idempotency`, `validate` | Exact existing Send & Billing route guards. |
| Money & UTC date utilities | `src/core/utils/money.ts` (`toMoney`, `calcVat`, `calcVatBigInt`, `bigintToPiasters`), `src/core/utils/dates.ts` | Integer-piaster math and UTC half-open month boundaries `[periodStart, periodEnd)`. |

---

## 5. Files / Modules to Create or Modify and Their Responsibilities

### 5.1 New Files to Create (Stage 2)
1. **Prepared Migration (NOT applied in Stage 1 or Stage 2):**
   - `prisma/migrations/<timestamp>_send_credit_lots_and_wallet_credit_purchase/migration.sql` (see Section 7 for exact tables, CHECK constraints, indexes, and additive enum update).
2. **Send Credits & Usage Layer (`src/modules/send/events/`):**
   - **`credit.repository.ts`:** Tenant-scoped SQL/Prisma access for `send_credit_lots` and `send_credit_consumptions`:
     - `insertCreditLotIdempotent(input)` (`INSERT IGNORE` / `P2002` catch on `UNIQUE (source_invoice_id)`).
     - `listLotsForTenant(tenantId, now)` and `getEligibleCreditsRemaining(tenantId, now)`.
     - `sumCreditsConsumedForMonth(tenantId, usageMonthStart)` (`SUM(messages_delta)`).
     - Transaction helpers called inside `email.repository.ts#commitAcceptedMessages` & `cancelScheduledMessage`:
       - `consumeEligibleLotsFifoInTx(tx, tenantId, messageIdsWithUnits, usageMonthStart, now)` — locks eligible lots (`messages_remaining > 0 AND expires_at > now`) in strict FIFO order (`ORDER BY expires_at ASC, purchased_at ASC, id ASC FOR UPDATE`), decrements `messages_remaining`, and inserts positive `send_credit_consumptions` rows.
       - `refundMessageCreditsInTx(tx, tenantId, messageId, now)` — on eligible same-day scheduled cancel, restores non-expired lot balances (`LEAST(messages_purchased, messages_remaining + refunded)`) and inserts negative `send_credit_consumptions` rows.
   - **`credit.service.ts`:**
     - `purchaseCredits(ctx, idempotencyKey, input)`: calls `billing/index.ts#purchaseSendCreditsWithWallet` or `billing/index.ts#createSendCreditsKashierCheckout`; on synchronous Wallet success, immediately invokes `grantCreditsFromPurchase` (idempotent) and updates/invalidates cached monthly credit state.
     - `grantCreditsFromPurchase(payload)`: computes `purchaseMonth = YYYY-MM-01` (UTC) and `expiresAt = startOfUtcMonth(purchaseMonth + 2 months)` (`00:00:00.000Z`, exclusive), inserts independent lot idempotently (`UNIQUE (source_invoice_id)`).
     - `listCredits(ctx)`: returns eligible balance + independent lots with status (`active` / `exhausted` / `expired`).
   - **`usage.schemas.ts`:** Strict Zod schemas for `sendUsageQuerySchema`, `publicStatsQuerySchema`, and `purchaseCreditsSchema` (`units: z.number().int().min(1).max(10000)`, `paymentMethod: z.enum(["wallet", "kashier"])`).
   - **`usage.repository.ts`:** Tenant-scoped `send_usage_daily` queries (`[periodStart, periodEnd)` exclusive for months, inclusive `[from, to]` for `/v1/stats`, bounded per-tenant 13-month retention delete using PK `(tenant_id, day)`).
   - **`usage.service.ts`:**
     - `getUtcMonthBounds(monthStr?)` → `{ month, periodStart, periodEnd, periodStartDay, periodEndDay }` (`periodEnd` exclusive).
     - `computeMonthlyUsageBreakdown({ sentThisMonth, creditsUsedThisMonth, monthlyLimit, hardCap })`: pure canonical helper implementing the exact formulas:
       - `planChargeableSent = Math.max(0, sentThisMonth - creditsUsedThisMonth)`
       - `includedAllowanceConsumed = Math.min(planChargeableSent, monthlyLimit)`
       - `remainingIncluded = Math.max(0, monthlyLimit - includedAllowanceConsumed)`
       - `overageMessages = hardCap ? 0 : Math.max(0, planChargeableSent - monthlyLimit)`
       - `overageUnits = overageMessages > 0 ? Math.ceil(overageMessages / 1000) : 0`
     - `getDashboardUsage(ctx, query)`: aggregates `send_usage_daily` for `[periodStart, periodEnd)`, `creditsUsedThisMonth` from `send_credit_consumptions`, `eligibleCreditsRemaining` + active lots from `send_credit_lots`, resolves `send.monthly_messages` via `billing/index.ts`, computes the breakdown via `computeMonthlyUsageBreakdown(...)`, quotes estimated overage via `catalog/index.ts#quote`, returns full breakdown (`sentThisMonth`, `creditsUsedThisMonth`, `planChargeableSent`, `includedAllowanceConsumed`, `remainingIncluded`, `overageMessages`, `overageUnits`, `estimatedOverage`) + daily rows.
     - `getPublicStats(ctx, query)`: returns tenant-scoped daily rows & totals for `[from, to]`.
     - `resolveMonthlyQuotaPolicy(tenantId)`: resolves `{ planCode, monthlyLimit, hardCap }` (`hardCap = true` for `send_free` / no live paid Send subscription; `false` for `starter`/`growth`/`scale`).
     - `processUsageWarningEvent(payload)`: critical outbox handler for `"send.usage_warning_triggered"`:
       1. Loads `send_usage_warnings` row by `(warningId, tenantId)` — ignores Redis completely; if `completedAt !== null`, returns immediately.
       2. Resolves Tenant Owner + all Active Developer users via `identity/index.ts#findActiveTenantUsersByRoles(tenantId, ["owner", "developer"])`.
       3. For each recipient and EACH required channel (`"email"` and `"in_app"`), calls `notify({ requestId: "system" }, { templateKey, channel, userId, tenantId, vars, dedupeKey: "send-usage-warning:${tenantId}:${usageMonth}:${threshold}:${userId}" })` (never `immediate: true` so external SMTP runs asynchronously on the retryable BullMQ `notifications` queue).
       4. Verifies `res !== null && res.queued === true` for `in_app` and for `email` (whenever recipient has an email address). If ANY required recipient/channel throws or returns `{ queued: false }`, rethrows so `outbox-relay.ts` leaves `outbox_events.published_at = NULL` and `send_usage_warnings.completed_at = NULL` for automatic retry; on retry, already-succeeded channels hit `P2002` (idempotent no-op) while missing/failed channels complete (`notify()` reclaims `failed` email rows automatically).
       5. Only after ALL recipients × BOTH channels succeed, updates `send_usage_warnings.completed_at = UTC_TIMESTAMP(3)`. Only AFTER that DB write commits may an optional non-authoritative Redis optimization hint be set (never suppresses retries if `completed_at IS NULL`).
     - `runUsageRetention(now?)`: deletes `send_usage_daily` rows older than 13 UTC months in bounded batches.
     - `runOverageBilling(now?)`: computes completed previous UTC calendar month `[periodStart, periodEnd)` and `asOf = new Date(periodEnd.getTime() - 1)` (`periodEnd - 1ms`), calls `billing/index.ts#listPaidSendEntitlementsAt(asOf)` (which reads `subscription_plan_history` + `entitlement_overrides` effective at `asOf`, NEVER live `subscriptions` state), computes `computeMonthlyUsageBreakdown(...)` (`overageMessages = Math.max(0, planChargeableSent - monthlyLimit)`, `overageUnits = Math.ceil(overageMessages / 1000)`), and calls `billing/index.ts#billSendOverage(...)` when `overageUnits > 0`.
   - **`usage.controller.ts`** & **`usage.routes.ts`:**
     - `sendUsageRoutes` (`GET /api/v1/send/usage`).
     - `sendCreditRoutes` (`GET /api/v1/send/credits`, `POST /api/v1/send/credits/purchase`).
     - `publicStatsRoutes` (`GET /v1/stats`).
3. **Billing Overage & Credit Purchase Service (`src/modules/billing/overage/`):**
   - **`overage.service.ts`** (zero imports of `send/*`; never reads `send_*` tables):
     - `billSendOverage(input, deps?)`:
       - Quotes `overageUnits` of `send_overage_1k` (`asOfDate: periodStart` / completed period) + `vat_rate` from `platform_settings`.
       - Inside one `$transaction(..., { maxWait: 10_000, timeout: 30_000 })` (zero external I/O; does not guarantee prevention of `P2028`): `lockTenant(tx, tenantId)` → idempotency check `invoiceRepository.findExistingOverageInvoice(tx, tenantId, periodStart, periodEnd)` → load `billingProfile` → create standalone `open` invoice (`generateInvoiceNumber()`, `lines: [{ kind: "overage", description: "send_overage_1k", quantity: overageUnits, unitPricePiasters, amountPiasters, periodStart, periodEnd }]`, `orderSnapshot.action = "send_overage"`, `audit_log`) → check `getWalletBalance(tx, tenantId)`:
         - If `balance >= totalPiasters`: insert `Payment(method: "prepaid_balance", status: "succeeded", kashierTransactionId: "wallet:" + invoice.id)`, call `debitWallet(..., reason: "overage")`, mark invoice `paid`, emit `billing.payment_succeeded` outbox.
         - Else: zero partial debit; leave invoice `open`.
       - Post-commit: wallet-paid → enqueue PDF + notify; open → best-effort `paymentService.openSessionForInvoice(...)`.
     - `createSendCreditsKashierCheckout(tenantId, idempotencyKey, units)`:
       - Validates active tenant (Free or paid Send account) + `billingProfile` + `units >= 1`, quotes `units` of `send_overage_1k` + `vat_rate`, uses durable idempotency checkpoint (`send.credits.purchase`), creates draft invoice (`lines: [{ kind: "addon", description: "send_overage_1k", quantity: units }]`, `orderSnapshot: { version: 1, action: "send_credits", product: "send", addonCode: "send_overage_1k", units, messages: units * 1000 }`), opens Kashier session, returns `{ invoiceId, invoiceNumber, status: "open", payUrl, expiresAt, total }`.
     - `purchaseSendCreditsWithWallet(tenantId, idempotencyKey, units, ctx)`:
       - Validates active tenant (Free or paid Send account) + `billingProfile` + `units >= 1`, quotes `units` of `send_overage_1k` + `vat_rate`, checks idempotency checkpoint, then inside one `$transaction(..., { maxWait: 10_000, timeout: 30_000 })` (zero external I/O; does not guarantee prevention of `P2028`): `lockTenant(tx, tenantId)` → checks `getWalletBalance(tx, tenantId) >= totalPiasters` (throws `422 INSUFFICIENT_WALLET_BALANCE` if insufficient; zero partial debit, no dangling invoice) → creates `paid` invoice (`lines: [{ kind: "addon", ... }]`, `orderSnapshot.action = "send_credits"`) → inserts `Payment(method: "prepaid_balance", status: "succeeded", kashierTransactionId: "wallet:" + invoice.id)` → calls `debitWallet(..., reason: "credit_purchase")` → writes `outbox.add(tx, "billing.send_credits_purchased", ...)` + `billing.payment_succeeded` + audit log.
       - Post-commit: stores idempotency checkpoint, enqueues PDF generation, notifies owner.
     - `listPaidSendEntitlementsAt(asOf)` (replaces live-subscription lookup for overage billing — Option A2):
       - Queries `billing.subscription_plan_history` for `product = 'send'` where `effective_from <= :asOf AND (effective_to IS NULL OR effective_to > :asOf) AND plan_code <> 'send_free'`, selecting the latest matching interval per tenant (`effective_from DESC, created_at DESC`).
       - Base allowance = `historyRow.monthly_messages_limit` (snapshotted when the interval opened, immune to later plan changes, cancellations, or catalog edits).
       - Applies any `entitlement_overrides` row for `(tenant_id, key = 'send.monthly_messages')` effective at `asOf`: `created_at <= :asOf AND (expires_at IS NULL OR expires_at > :asOf) AND (revoked_at IS NULL OR revoked_at > :asOf)`.
       - Returns `Array<{ tenantId, subscriptionId, planId, planCode, monthlyLimit, source }>` — guaranteed independent of current `subscriptions.plan_id` or `subscriptions.status` at `01:30 UTC`!
   - **`subscription-plan-history.repository.ts`** (inside `src/modules/billing/subscriptions/`):
     - Atomic helpers invoked inside existing Billing transactions (always holding `subscriptions FOR UPDATE` / subscription-scoped write lock):
       - `openPlanIntervalInTx(tx, { tenantId, subscriptionId, product, planId, planCode, monthlyMessagesLimit, effectiveFrom, changeReason })`: inserts open interval (`effective_to = NULL`).
       - `transitionPlanIntervalInTx(tx, { subscriptionId, ..., transitionAt, changeReason })`: closes any open interval (`SET effective_to = transitionAt WHERE subscription_id = ? AND effective_to IS NULL`) and opens the next interval starting at `effective_from = transitionAt` (used on renewal / deferred plan change activation at exact `subscription.currentPeriodEnd`).
       - `closePlanIntervalInTx(tx, { subscriptionId, effectiveTo })`: closes open interval at exact `subscription.currentPeriodEnd` on `cancellationSweepJob` (or `now` on dunning `ended`) — NEVER closing early when `cancelAtPeriodEnd = true` is first scheduled!
4. **New Test Files (Stage 2):**
   - `src/modules/send/events/credit.service.test.ts`
   - `src/modules/send/events/usage.service.test.ts`
   - `src/modules/send/events/usage.routes.test.ts`
   - `src/modules/billing/overage/overage.service.test.ts`

### 5.2 Existing Files to Modify (Stage 2)
1. **`prisma/schema/send.prisma`** & **`prisma/schema/billing.prisma`** & **`prisma/schema/identity.prisma`** & **`prisma/README.md`**: add `SendCreditLot`, `SendCreditConsumption`, `SendUsageWarning` (`send.prisma`), and `SubscriptionPlanHistory` (`billing.prisma`) models; add `createdAt` + `revokedAt` to `EntitlementOverride`; append `credit_purchase` to `WalletLedgerReason`; add `Tenant`/`Subscription`/`Plan` relations; document all CHECK constraints in `prisma/README.md`.
2. **`prisma/seed/catalog.seed.ts`** (+ `seed.test.ts`): add `send.monthly_messages` entitlement key, seed values on canonical codes (`send_free: "3000"`, `starter: "50000"`, `growth: "200000"`, `scale: "1000000"`), seed `send_overage_1k` (`product: "send"`, `unit: "per_unit"`, provisional `priceMonthlyPiasters: 1n`, `// TODO(Q-01)`).
3. **`prisma/seed/platform.seed.ts`** (+ `platform.seed.test.ts`): seed bilingual (`ar` + `en`) `send.usage_warning_80` and `send.usage_warning_100` templates on BOTH `email` and `in_app` channels.
4. **`src/core/events/events.ts`**: add typed `billing.send_credits_purchased` and `send.usage_warning_triggered` event payloads.
5. **`src/core/errors/error-codes.ts`**, **`messages.en.ts`**, **`messages.ar.ts`**: add `MONTHLY_LIMIT_EXCEEDED` (`429`).
6. **`src/modules/billing/entitlements/entitlement.service.ts`**, **`wallet/wallet.service.ts`**, **`subscriptions/subscription.service.ts`**, **`billing.jobs.ts`**, **`dunning/dunning.service.ts`**, **`billing/index.ts`**:
   - Export `resolveProductEntitlement`, `billSendOverage`, `createSendCreditsKashierCheckout`, `purchaseSendCreditsWithWallet`, `listPaidSendEntitlementsAt` from `billing/index.ts` (cycle-free).
   - Update `WalletLedgerReason` type in `wallet.service.ts` to include `"credit_purchase"`.
   - Update `topUpWallet` (`wallet.service.ts:390–398`) to allow `active` tenants with an active `send` `TenantProduct` (so standalone Send Free tenants can fund their Wallet).
   - **Deferred Send plan changes (Q-HIST-1 Decision #1, Conflict C6):** Update `subscription.service.ts#previewSubscriptionChange` and `changeSubscription` so that when `subscription.product === "send"`, BOTH upgrades (`planDirection === 1`) AND downgrades (`planDirection === -1`) are deferred to `subscription.currentPeriodEnd` (`pending_plan_id = resolved.newPlan.id`, `effectiveDate = currentPeriodEnd`, zero immediate proration invoice, current plan and limits remain effective until `currentPeriodEnd`, no mutation of `subscription_plan_history` until renewal). Preserve existing Workspace/Personal immediate-upgrade behavior untouched.
   - **Historical interval maintenance (Q-HIST-1 Option A2):**
     - `kashier-webhook.jobs.ts`: call `openPlanIntervalInTx` on `new_subscription` and `custom_offer` activation for `send`; call `transitionPlanIntervalInTx` inside `applyRenewalActivationInTx` at `transitionAt = subscription.currentPeriodEnd` (covering BOTH Kashier renewals and `walletRenewalDebitJob` in `billing.jobs.ts`, including deferred `pending_plan_id` upgrades/downgrades!).
     - `billing.jobs.ts#cancellationSweepJob`: when flipping a `send` subscription to `status = "cancelled"`, call `closePlanIntervalInTx(tx, { subscriptionId, effectiveTo: subscription.currentPeriodEnd })` (exact period end, NOT sweep wall-clock `now`, so `periodEnd - 1ms` stays strictly inside the paid plan interval!).
     - `dunning/dunning.service.ts#dunningSweepJob`: when flipping a `send` subscription to `status = "ended"`, call `closePlanIntervalInTx(tx, { subscriptionId, effectiveTo: now })`.
7. **`src/modules/billing/payments/payment.repository.ts`**, **`order-snapshot.schema.ts`**, **`invoices/invoice.repository.ts`**, **`kashier-webhooks/kashier-webhook.jobs.ts`**:
   - Add `"overage"` to `CreateCheckoutInvoiceLine["kind"]`.
   - Add `sendOverageOrderSnapshotSchema` (`action: "send_overage"`) and `sendCreditsOrderSnapshotSchema` (`action: "send_credits"`) to `orderSnapshotSchema`.
   - Add `findExistingOverageInvoice` and exclude `send_overage` from `findExpiredOpenInvoices`.
   - Handle `snapshot.action === "send_overage"` (mark paid, emit `billing.payment_succeeded`, PDF + notify) and `snapshot.action === "send_credits"` (mark paid, emit `billing.send_credits_purchased` + `billing.payment_succeeded`, PDF + notify) in `kashier-webhook.jobs.ts`.
8. **`src/modules/send/tiers/quota-lua.ts`** & **`tier.service.ts`**:
   - Add fast Redis monthly usage cache/counter helpers (`send:quota:monthly:{tenantId:YYYY-MM}`, TTL 35 days) keeping request-path overhead minimal (`< 300ms`).
9. **`src/modules/send/emails/email.repository.ts`** & **`email.service.ts`**:
   - Integrate FIFO purchased-credit consumption → included monthly allowance → paid overage check inside `executeSingleSend`, `sendBatch`, and `commitAcceptedMessages`:
     - Lock `send_accounts FOR UPDATE` at step 0 when checking Free cap or consuming eligible credit lots (preserving existing step-0 lock order!), then lock eligible `send_credit_lots` FIFO (`FOR UPDATE`), decrement remaining balances, record `send_credit_consumptions`, check Free monthly included cap on remainder (`planQuotaUnits` against `remainingIncluded`), increment `send_usage_daily.sent`.
     - Inside the **same** `commitAcceptedMessages` transaction, compute `planChargeableSent = Math.max(0, sentThisMonth - creditsUsedThisMonth)` and `includedAllowanceConsumed = Math.min(planChargeableSent, monthlyLimit)`. For each threshold `T` in `[80, 100]` where `includedAllowanceConsumed * 100 >= monthlyLimit * T`, execute `INSERT IGNORE INTO send_usage_warnings (...)` and, iff `affectedRows === 1`, call `outbox.add(tx, "send.usage_warning_triggered", ...)` atomically — zero external I/O on the hot send path (`< 300ms` preserved) and zero lost triggers on crash!
   - Update `cancelScheduledMessage` to refund eligible non-expired `send_credit_consumptions` alongside `send_usage_daily.sent`.
10. **`src/modules/send/send.events.ts`**, **`send.router.ts`**, **`public-api.router.ts`**, **`send/index.ts`**:
    - Register `eventBus.subscribeCritical("billing.send_credits_purchased", ...)` and `eventBus.subscribeCritical("send.usage_warning_triggered", ...)` in `send.events.ts`.
    - Mount `/usage` and `/credits` on `sendRouter`, `/stats` on `publicApiRouter`.
11. **`src/modules/send/send.jobs.ts`**, **`src/core/queue/schedules.ts`**, **`src/apps/worker.ts`**:
    - Wire `runSendUsageRetention` into `daily-retention-cleanup` (`0 2 * * *` UTC) and `runSendOverageBilling` into `send-overage-billing` (`30 1 * * *` UTC).

---

## 6. Integrations and Dependencies

```mermaid
flowchart LR
  SendAPI["send/events/{usage,credit}.routes & email.service"] --> SendUsage["send/events/{usage,credit}.service"]
  SendUsage --> BillingIndex["billing/index.ts"]
  SendUsage --> CatalogIndex["catalog/index.ts"]
  SendUsage --> PlatformNotify["platform/index.ts (notify)"]
  SendUsage --> IdentityIndex["identity/index.ts (owner + developers)"]
  SendJobs["send/send.jobs.ts (overage + retention)"] --> SendUsage
  BillingIndex --> OverageSvc["billing/overage/overage.service"]
  OverageSvc --> CatalogIndex
  OverageSvc --> WalletSvc["billing/wallet/wallet.service"]
  OverageSvc --> PaymentRepo["billing/payments/payment.repository"]
  OverageSvc --> InvoiceRepo["billing/invoices/invoice.repository"]
  KashierJob["billing/kashier-webhooks"] -- "outbox: billing.send_credits_purchased" --> SendEvents["send/send.events.ts (subscribeCritical)"]
  OverageSvc -- "outbox: billing.send_credits_purchased" --> SendEvents
  SendEvents --> SendUsage
```

- **Architecture §5 Strictly Preserved:**
  - `send` calls `billing` ONLY via `src/modules/billing/index.ts`.
  - `billing` NEVER imports from `src/modules/send/` and NEVER reads/writes `send_*` tables; confirmed credit purchases flow back to `send` via transactional outbox event `billing.send_credits_purchased` (plus synchronous idempotent grant on Wallet purchase return).
- **Zero Circular Dependencies:** `overage.service.ts` imports no `kashier-webhook.jobs.ts`, `identity/index.ts`, or `storage/index.ts`. Verified via `npm run check:circular` (`0` cycles).

---

## 7. Database and Prisma Schema Changes (Prepared in Stage 2 Only — Never Applied in Stage 1/2)

### 7.1 Existing Tables Preserved Unchanged
- `send_usage_daily` (`20261130120000_...`): exact Schema Lessons 6 columns, PK `(tenant_id, day)`, `CHECK >= 0`.
- `invoice_lines`: already has `kind` (`addon`, `overage`, ...), `period_start DATE`, `period_end DATE`.
- `notifications`: already has `dedupe_key CHAR(64) UNIQUE`.

### 7.2 New Additive Migration (for B2 Independent Credit Lots, M1 Durable Warning Ledger, Q-HIST-1 Option A2 History & Wallet Reason)
1. **New table `send_credit_lots` (`prisma/schema/send.prisma`):**
   - `id CHAR(36) PRIMARY KEY`
   - `tenant_id CHAR(36) NOT NULL` (`FK → tenants(id) ON DELETE CASCADE`)
   - `source_invoice_id CHAR(36) NOT NULL` (`UNIQUE` `send_credit_lots_source_invoice_id_uq` — DB-enforced idempotent grant!)
   - `source_payment_id CHAR(36) NULL`
   - `payment_method VARCHAR(32) NOT NULL` (`wallet` | `kashier`)
   - `units_purchased INTEGER UNSIGNED NOT NULL`
   - `messages_purchased INTEGER UNSIGNED NOT NULL`
   - `messages_remaining INTEGER UNSIGNED NOT NULL`
   - `purchased_at DATETIME(3) NOT NULL`
   - `purchase_month DATE NOT NULL` (`YYYY-MM-01` UTC)
   - `expires_at DATETIME(3) NOT NULL` (start of `purchase_month + 2 months` `00:00:00.000Z`, exclusive)
   - `created_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)`
   - **Hand-written MySQL 8 CHECK constraints:**
     - `send_credit_lots_units_pos_chk`: `CHECK (units_purchased >= 1)`
     - `send_credit_lots_msg_unit_chk`: `CHECK (messages_purchased = units_purchased * 1000)`
     - `send_credit_lots_remaining_bounds_chk`: `CHECK (messages_remaining >= 0 AND messages_remaining <= messages_purchased)`
     - `send_credit_lots_expiry_after_purchase_chk`: `CHECK (expires_at > purchased_at)`
   - **Index:** `send_credit_lots_fifo_idx (tenant_id, expires_at, purchased_at, id)`.
2. **New table `send_credit_consumptions` (`prisma/schema/send.prisma`):**
   - `id BIGINT AUTO_INCREMENT PRIMARY KEY`
   - `tenant_id CHAR(36) NOT NULL` (`FK → tenants(id) ON DELETE CASCADE`)
   - `lot_id CHAR(36) NOT NULL` (`FK → send_credit_lots(id) ON DELETE RESTRICT`)
   - `message_id CHAR(36) NOT NULL` (no SQL FK: `send_messages` is partitioned)
   - `usage_month DATE NOT NULL` (`YYYY-MM-01` UTC)
   - `messages_delta INTEGER NOT NULL` (`CHECK (messages_delta <> 0)`)
   - `created_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)`
   - **Indexes:** `(tenant_id, usage_month)`, `(lot_id, id)`, `(tenant_id, message_id)`.
3. **New table `send_usage_warnings` (`prisma/schema/send.prisma` — M1 durable warning source of truth):**
   - `id CHAR(36) PRIMARY KEY`
   - `tenant_id CHAR(36) NOT NULL` (`FK → tenants(id) ON DELETE CASCADE`)
   - `usage_month DATE NOT NULL` (`YYYY-MM-01` UTC)
   - `threshold TINYINT UNSIGNED NOT NULL` (`CHECK (threshold IN (80, 100))`)
   - `monthly_limit INTEGER UNSIGNED NOT NULL`
   - `included_consumed INTEGER UNSIGNED NOT NULL`
   - `triggered_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)`
   - `completed_at DATETIME(3) NULL` *(written ONLY once all required recipients × both required channels (`email` + `in_app`) have been durably recorded/queued)*
   - **Unique Index:** `send_usage_warnings_tenant_month_threshold_uq (tenant_id, usage_month, threshold)` — enforces strictly at most one logical warning record per `(tenant, billingMonth, threshold)` under concurrency.
4. **New table `subscription_plan_history` (`prisma/schema/billing.prisma` — Q-HIST-1 Option A2 minimum reliable historical source):**
   - `id CHAR(36) PRIMARY KEY`
   - `tenant_id CHAR(36) NOT NULL` (`FK → tenants(id) ON DELETE RESTRICT ON UPDATE RESTRICT`)
   - `subscription_id CHAR(36) NOT NULL` (`FK → subscriptions(id) ON DELETE RESTRICT ON UPDATE RESTRICT`)
   - `product ENUM('workspace', 'send', 'personal') NOT NULL`
   - `plan_id CHAR(36) NOT NULL` (`FK → plans(id) ON DELETE RESTRICT ON UPDATE RESTRICT`)
   - `plan_code VARCHAR(50) NOT NULL`
   - `monthly_messages_limit INTEGER UNSIGNED NOT NULL` *(snapshot of `send.monthly_messages` at interval open)*
   - `effective_from DATETIME(3) NOT NULL` *(inclusive interval start)*
   - `effective_to DATETIME(3) NULL` *(exclusive interval end; `NULL` = currently active interval)*
   - `change_reason ENUM('initial_activation', 'renewal', 'plan_change', 'cancellation', 'dunning_ended', 'backfill') NOT NULL`
   - `created_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)`
   - **Hand-written MySQL 8 CHECK constraint:**
     - `subscription_plan_history_window_chk`: `CHECK (effective_to IS NULL OR effective_to >= effective_from)`
   - **Indexes:**
     - `subscription_plan_history_tenant_product_window_idx (tenant_id, product, effective_from, effective_to)`
     - `subscription_plan_history_sub_open_idx (subscription_id, effective_to)`
     - `subscription_plan_history_product_window_idx (product, effective_from, effective_to)`
   - **Idempotent migration backfill:** Inserts 1 initial row per pre-existing non-trialing `subscriptions` row where `product = 'send'` (joining `plans` and `plan_entitlements` for `send.monthly_messages`), setting `effective_from = current_period_start`, `effective_to = CASE WHEN status IN ('cancelled', 'ended') THEN current_period_end ELSE NULL END`, `change_reason = 'backfill'`.
5. **Additive historical timestamps on `entitlement_overrides` (`prisma/schema/billing.prisma`):**
   - `ALTER TABLE entitlement_overrides ADD COLUMN created_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3), ADD COLUMN revoked_at DATETIME(3) NULL;`
   - Enables A2 override lookup at `asOf = periodEnd - 1ms`: `created_at <= :asOf AND (expires_at IS NULL OR expires_at > :asOf) AND (revoked_at IS NULL OR revoked_at > :asOf)`.
6. **Additive ENUM extension on `wallet_ledger.reason` (`prisma/schema/billing.prisma`):**
   - `ALTER TABLE wallet_ledger MODIFY COLUMN reason ENUM('top_up', 'renewal', 'overage', 'refund', 'adjustment', 'credit_purchase') NOT NULL;`
7. **Seed Source Changes (Stage 2 source edit only — NOT executed in Stage 1 or Stage 2):**
   - `prisma/seed/catalog.seed.ts`: `send.monthly_messages` + `send_overage_1k` (`priceMonthlyPiasters: 1n`, provisional pending Q-01).
   - `prisma/seed/platform.seed.ts`: `send.usage_warning_80` + `send.usage_warning_100` (`ar`/`en`, `email` + `in_app`).

---

## 8. API Endpoints and Validation Changes

### 8.1 `GET /api/v1/send/usage` (Dashboard)
- **Guards:** `requireAuth` → `requireStatus("full")` → `requireRole("owner", "developer")` → `validate({ query: sendUsageQuerySchema })`.
- **Query (`.strict()`):** `month?: YYYY-MM` (defaults to current UTC month).
- **Response (`200 OK`):** `{ data: { month, periodStart, periodEnd, planCode, monthlyLimit, hardCap, sentThisMonth, creditsUsedThisMonth, planChargeableSent, includedAllowanceConsumed, remainingIncluded, eligibleCreditsRemaining, activeCreditLots, overageMessages, overageUnits, estimatedOverage, totals, days } }` (money in `{ amountPiasters, currency: "EGP" }`; `periodEnd` exclusive `nextMonth-01`; `planChargeableSent` is clearly separated from `includedAllowanceConsumed` and `overageMessages`).

### 8.2 `GET /api/v1/send/credits` (Dashboard)
- **Guards:** `requireAuth` → `requireStatus("full")` → `requireRole("owner", "developer")`.
- **Response (`200 OK`):** `{ data: { eligibleRemainingMessages, lots: [{ id, sourceInvoiceId, paymentMethod, unitsPurchased, messagesPurchased, messagesRemaining, purchasedAt, purchaseMonth, expiresAt, status }] } }`.

### 8.3 `POST /api/v1/send/credits/purchase` (Dashboard)
- **Guards:** `requireAuth` → `requireStatus("full")` → `requirePermission("billing.buy")` → `validate({ body: purchaseCreditsSchema })` → `idempotency("send.credits.purchase")`.
- **Body (`.strict()`):** `{ units: int >= 1, paymentMethod: "wallet" | "kashier" }`.
- **Responses:**
  - `wallet` (`201 Created`): `{ data: { invoiceId, invoiceNumber, status: "paid", total, units, messages, lot: { id, messagesPurchased, messagesRemaining, purchaseMonth, expiresAt } } }`.
  - `kashier` (`201 Created`): `{ data: { invoiceId, invoiceNumber, status: "open", payUrl, expiresAt, total, units, messages } }` (lot granted upon verified Kashier webhook confirmation).
- **Errors:** `401`, `403`, `422 BILLING_PROFILE_REQUIRED` / `INSUFFICIENT_WALLET_BALANCE` / `VALIDATION_FAILED`, `502 PAYMENT_PROVIDER_UNAVAILABLE`.

### 8.4 `GET /v1/stats` (Public Send API)
- **Guards:** `apiKeyAuth` → `apiKeyRateLimiter()` → `requireStatus("read-only")` → `requireScope("full")` → `validate({ query: publicStatsQuerySchema })`.
- **Query (`.strict()`):** `from?: YYYY-MM-DD`, `to?: YYYY-MM-DD` (default last 30 UTC days; `from <= to`; span ≤ 400 days).
- **Response (`200 OK`):** `{ from, to, totals: { sent, delivered, bounced, complained }, days: [{ day, sent, delivered, bounced, complained }] }`.

### 8.5 `POST /v1/emails` & `POST /v1/emails/batch`
- Consumes eligible purchased credit lots first (FIFO), then current UTC month included plan allowance, then Overage (paid plans only).
- Free plan receives `429 MONTHLY_LIMIT_EXCEEDED` (+ `Retry-After` to next UTC month start; partial admission on batch) only when BOTH eligible purchased credits AND current monthly included allowance (`3,000`) are exhausted.

---

## 9. Authentication, Authorization, Security, and Tenant Isolation

- `tenantId` is derived exclusively from `req.ctx.actor.tenantId` (never client-supplied).
- Dashboard `/api/v1/send/usage` & `/api/v1/send/credits`: `owner`, `developer`; `/api/v1/send/credits/purchase`: `requirePermission("billing.buy")` (owner/billing roles).
- Public `/v1/stats`: `full`-scoped API key only (`send_only` → `403`); `requireStatus("read-only")`; per-key rate limiter.
- All queries against `send_usage_daily`, `send_credit_lots`, `send_credit_consumptions`, `send_usage_warnings`, `subscriptions`, `invoices`, `invoice_lines`, `wallet_ledger`, and `notifications` explicitly filter by `tenant_id = ${tenantId}` with parameterized bindings.
- Credits are NEVER granted from client return URLs or unverified requests — strictly after Billing Wallet debit commit or cryptographically verified Kashier webhook (`kashier-webhook.jobs.ts`).
- Audit entries recorded for `billing.overage_invoice_created`, `billing.send_credits_invoice_created`, and `billing.wallet_debited` (`overage` / `credit_purchase`).

---

## 10. Concurrency Risks, Invariants, Locking, Constraints, and Retry Strategy

| Shared Resource & Invariant | Possible Race Condition | Rows Locked & Order | Constraints, Idempotency & Retry Safety |
|---|---|---|---|
| `send_usage_daily` delivery counters (Q1) | Duplicate delivery result / BullMQ retry | `send_messages (PK FOR UPDATE)` → `send_events` → `suppressions` → `send_usage_daily (ascending day X-first)` | `UNIQUE (message_id, dedupe_key)` on `send_events`; `CHECK >= 0`; `withDeadlockRetry`. |
| Purchased credit lot balances (`messages_remaining >= 0`, FIFO, no overspend) & Free monthly cap (B2, Q3) | Concurrent `POST /v1/emails` or `batch` requests racing on the same credit lot or across UTC midnight | `send_accounts (FOR UPDATE)` → `send_credit_lots (eligible FIFO ORDER BY expires_at, purchased_at, id FOR UPDATE)` → `send_idempotency` → `send_messages` → `send_usage_daily (X-first)` | Step-0 `send_accounts FOR UPDATE` strictly preserves existing lock order and serializes one tenant's credit consumption + Free cap check; DB `CHECK (messages_remaining >= 0 AND messages_remaining <= messages_purchased)`; zero overspend possible. |
| Credit lot granting — never grant twice for one purchase (B2) | Duplicate Kashier webhook, outbox relay retry, or Wallet synchronous grant + outbox relay racing | None beyond unique-key insert | `UNIQUE (source_invoice_id)` on `send_credit_lots` (`INSERT IGNORE` / `P2002` idempotent no-op). |
| 80% / 100% monthly warning logical record & dual-channel completion (M1) | Concurrent sends crossing 80%/100% simultaneously; crash after Email succeeds and before In-App (or vice versa); stale Redis key while DB work is incomplete; duplicate worker/relay retries | `send_usage_warnings` (`INSERT IGNORE` on `UNIQUE (tenant_id, usage_month, threshold)`) inside `commitAcceptedMessages` tx + `outbox_events` (`FOR UPDATE SKIP LOCKED` in `outbox-relay.ts`) | **DB/outbox is the sole source of truth:** `UNIQUE (tenant_id, usage_month, threshold)` prevents duplicate logical warnings; `outbox.add(tx, "send.usage_warning_triggered", ...)` commits atomically only when `affectedRows === 1`; critical listener tracks every `(recipient, channel)` independently via `notifications.dedupe_key` (`sha256("${channel}:${rawKey}")`); `notify()` reclaims `failed` email rows and no-ops existing `queued`/`sent` rows (`P2002`); `completed_at` written ONLY after all recipients × both channels succeed. Redis is optional cache ONLY (written post-`completed_at`, never consulted during delivery/retry, never suppresses an incomplete warning). External email delivery uses retryable at-least-once BullMQ semantics (no claim of exactly-once external email). |
| Overage billing per `(tenantId, periodStart, periodEnd)` (Q4.3) | Overlapping `send-overage-billing` runs or retries | `system_locks (FOR UPDATE NOWAIT)` + `tenants (id FOR UPDATE)` | Under `tenants FOR UPDATE`, check existing non-void `invoice_lines(kind='overage', period_start, period_end)` for `tenantId`; duplicates return `{ outcome: "already_billed" }`. |
| Prepaid wallet balance `>= 0` (Q4.4, B2) | Concurrent renewal debit + overage debit + credit purchase + top-up | `tenants (id FOR UPDATE)` (via `lockTenant`) | Reuses `debitWallet` + MySQL `CHECK (balance_after_piasters >= 0)` + `CHECK (amount_piasters <> 0)`; all-or-nothing rollback on insufficient balance. |
| 13-month usage retention (§28) | Overlapping `daily-retention-cleanup` workers | `system_locks (send_usage_retention FOR UPDATE NOWAIT)` | Batched `DELETE ... LIMIT 1000` per tenant using PK `(tenant_id, day)`; idempotent on retry. |

### Prisma Interactive Transaction Options, Hygiene & `P2028` Semantics (Verified)
- **Installed Prisma Version & Defaults:** `package.json` declares `@prisma/client` / `prisma` `^6.4.0`; `node_modules` has **`6.19.3`** installed. `src/core/db/client.ts` sets no global `transactionOptions`, so Prisma's defaults (`maxWait: 2_000` ms, `timeout: 5_000` ms) apply when omitted.
- **Prescribed Per-Module Interactive Transaction Bounds (matching verified existing conventions):**
  - **Send row-locking transactions** (`email.repository.ts#commitAcceptedMessages` with FIFO `send_credit_lots` + `send_usage_warnings` + `outbox.add`, and `cancelScheduledMessage` credit refund): **`{ maxWait: 15_000, timeout: 30_000 }`** — preserving existing `email.repository.ts:656` and `SEND_LOCK_TX_OPTIONS` (`health.repository.ts:21`, `suppression/template/webhook.repository.ts`).
  - **Billing row-locking transactions** (`overage.service.ts#billSendOverage`, `purchaseSendCreditsWithWallet`): **`{ maxWait: 10_000, timeout: 30_000 }`** — preserving existing `billing.jobs.ts:796` and `kashier-webhook.jobs.ts:53–57, 1470`.
- **Rationale & Strict Transaction Hygiene:**
  - These transactions acquire row locks (`send_accounts`, `send_credit_lots`, `tenants`) and execute several sequential SQL queries; under remote DB round-trip latency or brief lock queueing, Prisma's default `2s / 5s` bounds frequently expire prematurely.
  - **Zero external I/O or unnecessary waits inside `$transaction`:** Never invoke Kashier HTTP APIs (`openSessionForInvoice`), Redis commands, S3/PDF generation, SMTP delivery, BullMQ `queue.add(...)`, or `sleep` inside a Prisma transaction callback. Perform pure catalog pricing/quote calculations (`catalog/quote`) and `vat_rate` reads before opening the transaction wherever lock-safe, and push all side effects (PDF enqueue, Kashier session creation, notification dispatch, optional Redis cache hints) strictly **post-commit** or via transactional `outbox.add(tx, ...)`.
- **No Guarantee Against `P2028`:**
  - Raising `maxWait` and `timeout` reduces false-positive timeouts under normal remote-DB RTT and brief contention, **but does NOT guarantee prevention of Prisma `P2028`** (`Transaction already closed / expired`). `P2028` can still occur under sustained lock contention, MySQL `innodb_lock_wait_timeout`, connection-pool saturation, or network stalls.
  - Every caller and worker (`send-overage-billing`, `kashier-webhook`, outbox relay, credit purchase with `Idempotency-Key`, send acceptance) must therefore handle `P2028` as a transient rolled-back failure safe to retry idempotently.

---

## 11. Error Handling, Logging, and Background-Job Behavior

1. **`daily-retention-cleanup` (`0 2 * * *` UTC, `QUEUE_NAMES.MAINTENANCE`, existing schedule):**
   - Runs `runSendLogRetention()` (existing) + `runSendUsageRetention()` (lock `send_usage_retention`, deletes `send_usage_daily` rows where `day < UTC_DATE() - 13 months` in bounded batches of 1,000 per tenant).
2. **`send-overage-billing` (`30 1 * * *` UTC, `QUEUE_NAMES.MAINTENANCE`, new schedule):**
   - Runs `runSendOverageBilling()` (lock `send_overage_billing`).
   - Targets ONLY completed UTC calendar month `[prevMonthStart, currentMonthStart)` — never bills the current incomplete month.
   - Subtracts `send_credit_consumptions` (`usage_month = prevMonthStart`) before comparing against `send.monthly_messages` so purchased credits are NEVER double-charged as overage! Resolves each tenant's paid Send plan and `send.monthly_messages` allowance strictly at `asOf = periodEnd - 1ms` from `subscription_plan_history` + `entitlement_overrides` effective at `asOf` (Option A2 — never reading live `subscriptions.plan_id` or `subscriptions.status`).
   - Isolates per-tenant failures; skips & alerts `send_overage_entitlement_missing` if `send.monthly_messages` is missing/invalid; logs structured summary.
3. **Outbox critical listeners (`billing.send_credits_purchased` & `send.usage_warning_triggered`):**
   - Both registered in `send.events.ts` via `eventBus.subscribeCritical` (dispatched by `outbox-relay.ts` under `FOR UPDATE SKIP LOCKED`).
   - `billing.send_credits_purchased`: any transient DB error fails the publish so the outbox relay retries automatically until the lot is durably recorded (`UNIQUE (source_invoice_id)` guarantees idempotency).
   - `send.usage_warning_triggered`: triggers inside `commitAcceptedMessages` (`INSERT IGNORE INTO send_usage_warnings` + `outbox.add`) with zero external I/O on the hot send path (`< 300ms` SLA preserved). In the worker, `processUsageWarningEvent` dispatches `email` (queued via `queues.notifications`, never `immediate: true`) AND `in_app` for Tenant Owner + all Active Developers, verifies every required channel succeeded (`queued === true`), and writes `send_usage_warnings.completed_at` ONLY when every recipient × both channels complete. Any partial failure or crash leaves `outbox_events.published_at = NULL` and `send_usage_warnings.completed_at = NULL`, so the relay retries and resumes only the missing/failed channel(s) without duplicating already-recorded channel rows (`notifications_dedupe_key_uq`). Redis is NEVER authoritative for completion or suppression. External email delivery follows existing retryable at-least-once BullMQ `notifications` worker semantics.

---

## 12. Automated Testing Strategy (Stage 2)

### 12.1 Required Jest Unit & Route Suites
1. **Q1 Daily Counting & PQ-2 Preservation (`event.service.test.ts`, `email.repository.test.ts`, `email.service.test.ts`):**
   - 3 `delivered` events with 1 processed twice → `delivered = 3`.
   - UTC `occurred_at` day attribution including UTC midnight boundary (`23:59:59.999Z` vs `00:00:00.000Z`).
   - Counter separation: `sent` (acceptance), `delivered`, hard `bounced`, `complained`; soft bounce increments `send_health_daily.soft_bounced` ONLY (not `send_usage_daily.bounced`).
   - PQ-2 daily quota and scheduled-cancel refund preservation (including refunding non-expired consumed credit lots).
2. **Q2, B1 & B3 Catalog Seeds & Entitlements (`seed.test.ts`, `platform.seed.test.ts`, `entitlement.live-helpers.test.ts`):**
   - `send.monthly_messages` seeded on canonical codes `send_free` (`3000`), `starter` (`50000`), `growth` (`200000`), `scale` (`1000000`).
   - `send_overage_1k` seeded with `priceMonthlyPiasters = 1n` (`0.01 EGP` per 1,000 messages) and `unit = "per_unit"` with `update: {}`.
   - `send.usage_warning_80` and `send.usage_warning_100` seeded in `ar` and `en` on `email` and `in_app`.
   - Override precedence (`entitlement_overrides`) and multi-product tenant resolution.
3. **B2 Additional Message Credit Purchases, FIFO, Rollover & Expiration (`credit.service.test.ts`, `email.service.test.ts`, `kashier-webhook.jobs.test.ts`, `overage.service.test.ts`):**
   - **Independent lots & rollover:** Jan purchase usable in Jan and Feb, expires at `Mar 1 00:00:00Z`; separate Feb purchase usable in Feb and Mar, expires at `Apr 1 00:00:00Z`; expired Jan lot is NEVER consumed in March while Feb lot IS consumed.
   - **FIFO ordering:** Oldest eligible lot consumed first; a single send spanning two lots consumes lot 1 completely then spills into lot 2, then into monthly included allowance.
   - **Free plan:** Consumes purchased credits before 3,000 included allowance; stops with `429 MONTHLY_LIMIT_EXCEEDED` only when both eligible credits and included 3,000 are exhausted; never generates overage invoices; purchasing credits (Wallet or Kashier) immediately allows sending again.
   - **Paid plans (`starter`, `growth`, `scale`):** Consume purchased credits (FIFO) → included allowance → Overage; purchased credits consumed during the month reduce chargeable plan usage and are NOT billed as overage.
   - **Payment flows & idempotency:** Wallet purchase (Free & paid, sufficient balance → `credit_purchase` debit + instant lot grant; insufficient balance → `422 INSUFFICIENT_WALLET_BALANCE`, zero debit, zero lot); Kashier checkout → unpaid invoice grants zero credits → failed webhook grants zero credits → verified `SUCCESS` webhook emits `billing.send_credits_purchased` and grants lot → duplicate webhook / replayed outbox event grants zero duplicate lots (`UNIQUE (source_invoice_id)`).
   - **Concurrent spend protection:** Simulated concurrent sends cannot drive `messages_remaining < 0` or overspend a lot.
   - **Wallet top-up for standalone Send Free tenant:** `topUpWallet` allows an active Send Free tenant (with `send` `TenantProduct`).
4. **M1 Monthly Usage Warnings — Durable Idempotency & Crash-Recovery (`usage.service.test.ts`, `email.repository.test.ts`, `send.events.test.ts`):**
   - **Both channels delivered:** Crossing 80% (`includedAllowanceConsumed * 100 >= monthlyLimit * 80`) and 100% (`includedAllowanceConsumed >= monthlyLimit`) each create one `send_usage_warnings` row + one outbox event and deliver BOTH `email` AND `in_app` to Tenant Owner + all Active Developers (excluding inactive users and other roles).
   - **Crash after Email succeeds, before In-App succeeds:** `outbox_events.published_at` and `send_usage_warnings.completed_at` remain `NULL`; retry skips already-recorded `email` via `notifications.dedupe_key` (`P2002` no-op), completes `in_app`, and sets `completed_at`.
   - **Crash after In-App succeeds, before Email succeeds (or Email enqueue returns `queued: false`):** Retry skips already-recorded `in_app` (`P2002` no-op), creates/reclaims and queues `email`, and sets `completed_at`.
   - **Duplicate job execution & concurrent workers:** Concurrent sends crossing 80% or 100% simultaneously and duplicate outbox/worker runs create at most ONE `send_usage_warnings` row (`UNIQUE (tenant_id, usage_month, threshold)`) and zero duplicate notification rows per `(recipient, channel)`.
   - **Stale Redis cache key with incomplete durable warning:** Even if a Redis key `send:usage:warned:...` exists while `send_usage_warnings.completed_at IS NULL`, retry ignores Redis and still completes the missing channel(s).
   - **Completed threshold suppression & month reset:** Once `completed_at` is set for `(tenant, month, threshold)`, repeated sends/checks during the same month do not re-trigger; 80% and 100% remain independent; next UTC calendar month resets eligibility.
   - **Purchased credits isolation:** Sends covered entirely by purchased credits keep `includedAllowanceConsumed = 0` and do NOT trigger 80% or 100% warnings.
5. **Canonical Usage Calculation, Dashboard Usage & Public Stats (`usage.service.test.ts`, `usage.routes.test.ts`):**
   - **Sends covered entirely by purchased credits:** `sentThisMonth = 1,000`, `creditsUsedThisMonth = 1,000`, `monthlyLimit = 3,000` → `planChargeableSent = 0`, `includedAllowanceConsumed = 0`, `remainingIncluded = 3,000`, `overageMessages = 0`.
   - **Sends covered by credits plus included allowance:** `sentThisMonth = 2,500`, `creditsUsedThisMonth = 1,000`, `monthlyLimit = 3,000` → `planChargeableSent = 1,500`, `includedAllowanceConsumed = 1,500`, `remainingIncluded = 1,500`, `overageMessages = 0`.
   - **Paid-plan usage exceeding both credits and included allowance (`planChargeableSent > monthlyLimit`):** `sentThisMonth = 62,400`, `creditsUsedThisMonth = 10,000`, `monthlyLimit = 50,000` (`starter`) → `planChargeableSent = 52,400`, `includedAllowanceConsumed = 50,000` (capped at `monthlyLimit`!), `remainingIncluded = 0`, `overageMessages = 2,400`, `overageUnits = 3`.
   - **Free-plan usage exhausting both credits and included allowance without creating overage:** `sentThisMonth = 4,000`, `creditsUsedThisMonth = 1,000`, `monthlyLimit = 3,000` (`send_free`) → `planChargeableSent = 3,000`, `includedAllowanceConsumed = 3,000`, `remainingIncluded = 0`, `overageMessages = 0`, `overageUnits = 0`; next send blocked with `429 MONTHLY_LIMIT_EXCEEDED`.
   - `GET /api/v1/send/usage?month=YYYY-MM` returns all four separated fields (`planChargeableSent`, `includedAllowanceConsumed`, `remainingIncluded`, `overageMessages`), `overageUnits`, catalog quote estimate + VAT (`{ amountPiasters, currency: "EGP" }`), credit lots, and daily rows matching `send_usage_daily`; enforces `owner`/`developer` RBAC.
   - `GET /v1/stats?from&to` returns daily rows & totals for `full` API key; rejects `send_only` (`403`), unauthenticated (`401`), invalid dates / range (`422`).
   - Strict tenant isolation (tenant B never sees tenant A's usage, credits, or stats).
6. **Q4, Q-HIST-1, Q-HIST-2 (Strict A2) & C6 (Send-Only Deferred Changes) Overage Billing, Renewal & Cancellation (`overage.service.test.ts`, `usage.service.test.ts`, `subscription.service.test.ts`, `billing.jobs.test.ts`, `kashier-webhook.jobs.test.ts`):**
   - Completed UTC calendar months only (current incomplete month never billed); exclusive `[period_start, period_end)`; strict A2 lookup at `asOf = periodEnd - 1ms` (`YYYY-MM-lastDay 23:59:59.999Z`) with no proration, no period splitting, and no paid-period protection exception.
   - **Strict A2 — paid Send subscription ending mid-month before calendar month-end (`Q-HIST-2`):** Customer had `starter` (`50,000`) on `[2025-12-15T00:00:00.000Z, 2026-01-15T00:00:00.000Z)` and became Free on Jan 15 (`effective_to = 2026-01-15T00:00:00.000Z`). At `asOf = 2026-01-31T23:59:59.999Z`, `effective_to < asOf` yields Free → `listPaidSendEntitlementsAt(asOf)` excludes the tenant and **zero** overage invoice is created for January (no paid-period protection exception).
   - **Strict A2 — paid Send subscription active at calendar month-end minus 1ms, cancelled/Free before `01:30 UTC` (`Q-HIST-1`):** Customer on `starter` (`50,000`) through `[2026-01-01T00:00:00.000Z, 2026-02-01T00:00:00.000Z)` schedules `cancelAtPeriodEnd = true`; `cancellationSweepJob` flips subscription to `cancelled` (closing `subscription_plan_history.effective_to = 2026-02-01T00:00:00.000Z`) so live status is Free before `01:30 UTC`; `send-overage-billing` queries `asOf = 2026-01-31T23:59:59.999Z`, selects `starter` (`50,000` — NOT Free's `3,000`), and bills January overage accurately.
   - **Send upgrades AND downgrades both deferred (`C6`):**
     - Send upgrade (`starter` → `growth`) sets `pending_plan_id = growth`, returns `effectiveDate = currentPeriodEnd`, issues zero immediate proration invoice, keeps `starter` (`50,000`) active through `periodEnd - 1ms`; completed month overage is billed against `starter` (`50,000`) even if renewal already switched live `subscriptions.plan_id` to `growth` (`200,000`) before `01:30 UTC`.
     - Send downgrade (`growth` → `starter`) sets `pending_plan_id = starter`, returns `effectiveDate = currentPeriodEnd`, keeps `growth` (`200,000`) active through `periodEnd - 1ms`; completed month overage is billed against `growth` (`200,000`) even after renewal transitions live state to `starter` at `00:00 UTC` before `01:30 UTC`.
   - **Workspace and Personal subscription behavior unchanged (`C6`):**
     - `previewSubscriptionChange` and `changeSubscription` for `product === "workspace"` and `product === "personal"` upgrades continue to return `effectiveDate: "immediate"` and create prorated upgrade invoices (and existing downgrade behavior remains unchanged).
   - **Renewal transition continuity:** `applyRenewalActivationInTx` (both Kashier webhook and Wallet renewal debit) closes prior `subscription_plan_history` interval at exact `subscription.currentPeriodEnd` and opens the next interval starting at `subscription.currentPeriodEnd` with zero gap and zero overlap.
   - **Historical `entitlement_overrides` at `asOf`:** An override active at `periodEnd - 1ms` (`created_at <= asOf`, unexpired & unrevoked at `asOf`) overrides `monthly_messages_limit`; an override created *after* `periodEnd` (between `00:00` and `01:30 UTC`) does NOT retroactively alter the completed month's overage calculation.
   - `ceil(overage_messages / 1000)` boundary cases (`0 → 0`, `1 → 1`, `1,000 → 1`, `1,001 → 2`, `2,400 → 3`).
   - Standalone invoice + `invoice_lines(kind="overage", period_start, period_end)` + catalog price (`1` piaster provisional & positive commercial prices) + `vat_rate` from `platform_settings`.
   - Re-running job for same period adds nothing (`outcome: "already_billed"`).
   - Wallet balance ≥ total → full debit (`reason: "overage"`), `prepaid_balance` payment, invoice `paid`; balance < total → zero partial debit, invoice stays `open` (excluded from expiry auto-void), Kashier `send_overage` webhook marks `paid`.
7. **13-Month Retention (`usage.service.test.ts`, `send.jobs.test.ts`):**
   - Deletes `send_usage_daily` rows older than 13 UTC months; retains rows ≤ 13 months; respects `withSendSystemLock`.

### 12.2 Permitted Offline Checks in Stage 2 vs. Blocked Checks
- **Permitted in Stage 2:** `npx prisma validate`, `npm run check:circular` (`0` cycles), `npm run typecheck`, `npm run lint`, unit/route Jest suites.
- **Blocked until separately approved Pre-PR Verification Gate or Stage 4:** `prisma migrate deploy`, `prisma generate`, `npm run db:seed`, `npm run test:integration:real` (live MySQL + Redis), and Stage 4 live HTTP E2E.

### 12.3 Pre-PR Verification Gate & Stage 4 Cleanup — Verified FK Child-to-Parent Deletion Order
Verified against `prisma/schema/{send,billing,platform,domains,identity}.prisma`, `prisma/migrations/20261021160000_billing_init/migration.sql`, `prisma/migrations/20261126120000_wallet_ledger_and_top_up_line_kind/migration.sql`, and `tests/setup/send-integration-helpers.ts`:

- **Why explicit child-to-parent order is mandatory:**
  - `send_credit_consumptions.lot_id` references `send_credit_lots(id)` with **`ON DELETE RESTRICT`** — deleting `send_credit_lots` first fails with MySQL FK error `1451`.
  - `subscription_plan_history.subscription_id` → `subscriptions(id)` and `subscription_plan_history.tenant_id` → `tenants(id)` enforce **`ON DELETE RESTRICT`** — deleting `subscriptions` before `subscription_plan_history` fails with MySQL FK error `1451`.
  - `payments.invoice_id` → `invoices(id)`, `refunds.payment_id` → `payments(id)`, and `audit_log` / `wallet_ledger` / `invoices` / `subscriptions` / `billing_profiles` / `entitlements_resolved` / `entitlement_overrides` / `domains` / `tenant_products` / `users` → `tenants(id)` all enforce **`ON DELETE RESTRICT`**.
  - Partitioned/log/async tables (`send_messages`, `send_events`, `send_message_alerts`, `notifications`, `outbox_events`, `kashier_webhook_events`) have **no SQL FKs**, so parent deletes never cascade to them.
  - `tests/setup/send-integration-helpers.ts#cleanSendIntegrationState` runs with `SET FOREIGN_KEY_CHECKS = 0` (which suppresses `ON DELETE CASCADE` on tables not in its static list). Therefore, any Pre-PR Gate or Stage 4 test suite MUST maintain a manifest of test-created IDs (`tenantIds`, `userIds`, `invoiceIds`, `outboxIds`, `kashierWebhookEventIds`, `staffIds`) and delete **manifest-scoped rows with `FOREIGN_KEY_CHECKS = 1`** in strict child → parent order (never unscoped `DELETE FROM <table>` on a shared/staging DB):

1. **Platform / Async / Audit leaf rows (manifest/tenant-scoped):**
   - `outbox_events` *(by manifest `id` or test `tenantId` in payload — never unscoped)*
   - `notifications` *(by `tenant_id IN (testTenantIds)`)*
   - `kashier_webhook_events` *(by manifest `event_id`s)*
   - `audit_log` *(by `tenant_id IN (testTenantIds) OR actor_user_id IN (testUserIds)` — must precede `users` & `tenants` due to `ON DELETE RESTRICT`)*
2. **Send credit, warning, event, message & account tables (strict child → parent):**
   - **`send_credit_consumptions`** *(MUST precede `send_credit_lots` — `lot_id` FK is `ON DELETE RESTRICT`)*
   - **`send_credit_lots`** *(FK `tenant_id` → `tenants` `CASCADE`)*
   - **`send_usage_warnings`** *(FK `tenant_id` → `tenants` `CASCADE`)*
   - `send_message_alerts` *(join `send_messages` for `testTenantIds`; no SQL FK)*
   - `send_events` *(join `send_messages` for `testTenantIds`; no SQL FK)*
   - `send_messages` *(partitioned; no SQL FK)*
   - `send_quota_refunds`
   - `send_usage_daily`
   - `send_idempotency`
   - `webhook_deliveries` → `webhook_event_dispatches` → `webhook_endpoints` *(if created)*
   - `send_health_message_days`, `send_health_windows`, `send_health_daily`, `review_queue`, `tier_changes` *(if created)*
   - `suppressions`
   - `email_templates` (`SET current_version_id = NULL`) → `email_template_versions` → `email_templates` *(if created)*
   - `api_keys` *(FK `created_by` → `users`, `tenant_id` → `tenants`)*
   - `send_accounts`
3. **Billing tables (strict child → parent honoring `ON DELETE RESTRICT`):**
   - `refunds` *(if created; `ON DELETE RESTRICT` → `payments` & `staff_users`)*
   - `wallet_ledger` *(`ON DELETE RESTRICT` → `tenants`, `SET NULL` → `invoices`/`payments`)*
   - `dunning_events` *(`CASCADE` → `invoices`)*
   - `invoice_lines` *(`CASCADE` → `invoices`)*
   - `payments` *(MUST precede `invoices` — `invoice_id` FK is `ON DELETE RESTRICT`)*
   - `custom_offers` *(if created; `ON DELETE RESTRICT` → `invoices` & `tenants`)*
   - `invoices` *(`ON DELETE RESTRICT` → `tenants`, `SET NULL` → `subscriptions`)*
   - `subscription_addons` *(`CASCADE` → `subscriptions`)*
   - **`subscription_plan_history`** *(MUST precede `subscriptions` — `subscription_id` & `tenant_id` FKs are `ON DELETE RESTRICT`)*
   - `subscriptions` *(`ON DELETE RESTRICT` → `tenants`)*
   - `billing_profiles` *(`ON DELETE RESTRICT` → `tenants`)*
   - `entitlements_resolved` *(`ON DELETE RESTRICT` → `tenants`)*
   - `entitlement_overrides` *(`ON DELETE RESTRICT` → `tenants`)*
4. **Domain, Identity & Root parent tables:**
   - `domain_dns_records`, `domain_check_events` *(join `domains`)* → `domains` *(`ON DELETE RESTRICT` → `tenants`)*
   - `user_sessions` → `user_devices`, `user_identities`, `otp_codes`, `app_passwords`, `user_invitations`, `signup_attempts` *(if created for `testUserIds`)*
   - `tenant_products` *(`ON DELETE RESTRICT` → `tenants`)*
   - `users` *(`ON DELETE RESTRICT` → `tenants(id, kind)`)*
   - `tenants` *(only manifest `testTenantIds`)*
   - `staff_users` *(only manifest `testStaffIds`, if created)*
   - `system_locks` *(only test-acquired lock keys, if any)*
5. **Redis cleanup:**
   - Delete only test-tenant keys (`send:quota:*:{tenantId}:*`, `send:usage:*:{tenantId}:*`, idempotency keys) on shared/staging Redis; `FLUSHDB` is permitted only on isolated local Redis DB index `/1..15` (`isLocalRedisTestUrl`).

---

## 13. Documentation Deliverables (Stage 2)
1. `AGENT/PR/send-usage-overage.md` (10-section template; no links to `IMPLEMENTATION_PLAN.md`).
2. `AGENT/features/send-usage-overage/IMPLEMENTATION_REPORT.md` (with all 4 mandatory history sections).
3. `AGENT/features/send-usage-overage/HANDOFF.md` (updated with verified Stage 2 state).
4. `AGENT/api/testing/send-usage-stats-api.md` (covering `/api/v1/send/usage`, `/api/v1/send/credits`, `/api/v1/send/credits/purchase`, and `/v1/stats`).
5. `AGENT/project-context/` updates (`API_ARCHITECTURE.md`, `DATABASE_ARCHITECTURE.md`, `BACKGROUND_JOBS_AND_EVENTS.md`, `MODULE_DEPENDENCIES.md`, `MODULE_CATALOG.md`, `NOTIFICATIONS.md`).
6. `docs/postman/Mail-Real all team.postman.json` updated for all new endpoints and JSON-validated.

---

## 14. Implementation Order and Dependencies (After Explicit Stage 1 Approval)

1. **Branch Setup (Stage 2 start):** Fetch `origin/main`, preserve all pre-existing uncommitted work, create user-named feature branch from `origin/main`.
2. **Schema, Migration & Seeds (source files only — NOT executed):**
   - Update `prisma/schema/{send,billing,identity}.prisma`, prepare additive migration SQL (`send_credit_lots`, `send_credit_consumptions`, `send_usage_warnings`, `subscription_plan_history` + backfill, `entitlement_overrides.created_at`/`revoked_at`, `wallet_ledger.reason` enum extension), update `prisma/README.md`.
   - Update `prisma/seed/catalog.seed.ts` (`send.monthly_messages`, `send_overage_1k = 1n`) and `prisma/seed/platform.seed.ts` (`send.usage_warning_80`/`100`).
   - Add `MONTHLY_LIMIT_EXCEEDED` error code and `billing.send_credits_purchased` / `send.usage_warning_triggered` event types.
3. **Billing Overage, Historical Plan Ledger, Deferred Send Plan Changes, Credit Purchase & Entitlements Boundary:**
   - Implement `subscriptions/subscription-plan-history.repository.ts` and hook it atomically into `kashier-webhook.jobs.ts` (initial activation, custom offer, `applyRenewalActivationInTx`), `billing.jobs.ts` (`cancellationSweepJob` closing at `currentPeriodEnd`), and `dunning.service.ts` (`ended`).
   - Update `subscription.service.ts` so `product === "send"` upgrades and downgrades both defer to `currentPeriodEnd` via `pending_plan_id` (Conflict C6).
   - Update `order-snapshot.schema.ts`, `payment.repository.ts`, `invoice.repository.ts`, `wallet.service.ts` (`credit_purchase` + Send Free `topUpWallet`), `kashier-webhook.jobs.ts`.
   - Implement `billing/overage/overage.service.ts` (including `listPaidSendEntitlementsAt(asOf = periodEnd - 1ms)`) + `resolveProductEntitlement` in `entitlement.service.ts`; export via `billing/index.ts`; verify `npm run check:circular` = `0`.
4. **Send Credits, Usage, Durable Warnings & Stats:**
   - Implement `credit.{repository,service}.ts`, `usage.{schemas,repository,service,controller,routes}.ts`.
   - Wire `billing.send_credits_purchased` and `send.usage_warning_triggered` critical listeners in `send.events.ts`; mount routes in `send.router.ts` and `public-api.router.ts`.
5. **Send Acceptance FIFO Credit Consumption, Monthly Limit Enforcement & Atomic Warning Outbox:**
   - Update `quota-lua.ts`, `tier.service.ts`, `email.repository.ts`, `email.service.ts` (FIFO lot consumption → included allowance → paid overage, Free hard-cap, scheduled-cancel credit refund, transactional `send_usage_warnings` `INSERT IGNORE` + `outbox.add("send.usage_warning_triggered")`).
6. **Background Jobs & Worker Wiring:**
   - Wire `runSendUsageRetention` (`daily-retention-cleanup`) and `runSendOverageBilling` (`send-overage-billing` at `01:30 UTC`) in `send.jobs.ts`, `schedules.ts`, and `worker.ts`.
7. **Tests & Offline Verification:**
   - Implement all Jest suites; run `npx prisma validate`, `npm run check:circular`, `npm run typecheck`, `npm run lint`, and Jest suites.
8. **Docs & Postman:**
   - Update Postman collection (JSON-validated), project-context docs, API doc, PR doc, `IMPLEMENTATION_REPORT.md`, and `HANDOFF.md`, then stop before any Git commit/push or DB operation.

# Implementation Plan — Send Daily Usage, Stats, Monthly Quotas, Overage Billing & Retention

**Feature Folder:** `AGENT/features/send-usage-overage/`  
**Status:** Stage 1 — Plan Updated with Final Q1–Q4 Decisions; Awaiting Resolution of Discovered Code/Spec Blockers & Explicit Stage 1 Approval  
**Last Updated:** 2026-12-06  
**Verified Base Context:** Workspace on `feat/send-deliverability` (`HEAD` `95d84ee3ba8e18180b5e3542f453457a29f37dfb`, 4 pre-existing modified files preserved untouched) compared against `origin/main` (`bb6197e`, PR #75). Stage 2 will branch from freshly fetched `origin/main` only after explicit Stage 1 approval.

---

## Decision Authority & Conflict-Resolution Policy

Per task instructions, precedence for all business rules and product behavior in this task is:
1. **Explicit final user decisions (Q1–Q4)** — highest authority.
2. **BRD v1.8** for matters not explicitly decided by the user.
3. **Schema Lessons & Schema Guides** for database design conventions, where not conflicting with confirmed user decisions.
4. **Backend Architecture** for module boundaries and conventions, where not conflicting with confirmed user decisions.
5. **Existing code behavior** as implementation context and compatibility evidence, never overriding a confirmed business decision.

Every conflict between confirmed user decisions, project documents, and actual code is explicitly documented in **Section 2.4** and **Section 3.3** rather than silently resolved. Global reference documents are untouched.

---

## 1. Scope, Requirements, and Acceptance Criteria

### 1.1 Business Objective
Deliver end-to-end Send monthly usage metering, dashboard usage reporting (`GET /api/v1/send/usage`), public stats API (`GET /v1/stats`), `send.monthly_messages` entitlement enforcement with 80%/100% deduplicated monthly warnings, completed-month metered overage billing (`send` → `billing/index.ts` → `send_overage_1k` + prepaid wallet / Kashier), and 13-month `send_usage_daily` retention — preserving existing PQ-2 daily quota and `send-events` counting invariants and strict Architecture §5 module boundaries (`billing` never reads `send_*` tables).

### 1.2 Confirmed Requirements Summary (Incorporating Final Q1–Q4 Decisions)
1. **Schema & Migration (`send_usage_daily`):** Existing table in `prisma/schema/send.prisma` (`20261130120000_send_messages_events_suppressions_usage`) already matches Schema Lessons (composite PK `(tenant_id, day)`, `UNSIGNED` counters, `CHECK >= 0`, FK to `tenants`). **No new migration is needed** for usage counting, stats, 80%/100% warnings, overage idempotency, or 13-month retention (see Section 7). *(Free additional-message packages, once specified, may require a separate schema/migration.)*
2. **Daily Usage Counting (Confirmed Q1 — Option A):**
   - Preserve existing `send-emails` (PQ-2) and `send-events` (D6/D6u) counting semantics:
     - `sent`: counted on API acceptance (`email.repository.ts#commitAcceptedMessages`) by unique recipients, preserving PQ-2 daily quota and same-day scheduled-cancel refunds (`send_quota_refunds`).
     - `delivered`: counted from delivery events (`event.service.ts#DeliveryResultService.applyInTransaction`).
     - `bounced`: **hard bounces only** (`usageCounterFor`). Soft bounces remain strictly in `send_health_daily.soft_bounced` and MUST NOT increment `send_usage_daily.bounced`.
     - `complained`: counted from complaint events.
     - Event-based counting is idempotent (`UNIQUE (message_id, dedupe_key)` on `send_events`) and bucketed by UTC date of `send_events.occurred_at`.
   - **Monthly billable usage** is strictly `SUM(send_usage_daily.sent)` — NEVER `sent + delivered + bounced + complained`.
3. **Monthly Entitlement & Catalog Seeds (Confirmed Q2):**
   - Entitlement key: **`send.monthly_messages`** (`valueType: "int"`, `unit: "messages/month"`), resolved via the Entitlements architecture (never hardcoded in Send business logic).
   - Confirmed plan allowances: Free `3,000`, Starter `50,000`, Growth `200,000`, Scale `1,000,000`. *(See Blocker B1 in Section 3.3 regarding existing seeded plan codes `starter`/`growth`/`scale` vs. `send_starter`/`send_growth`/`send_scale`.)*
   - Seed `send_overage_1k` add-on (`product: "send"`, `unit: "per_unit"`, provisional `priceMonthlyPiasters: 0n`, `// TODO(Q-01)`).
4. **Monthly Limits, Overage & 80%/100% Warnings (Confirmed Q3):**
   - **Free (`send_free` / no live paid Send subscription):** Hard-stop sending at 100% of applicable monthly allowance (`429 MONTHLY_LIMIT_EXCEEDED` + `Retry-After` to next UTC month start; partial admission on `/v1/emails/batch`). Never automatically invoice Free accounts for overage. Free accounts may exceed included allowance ONLY after purchasing additional messages *(package rules unresolved — see Blocker B2 in Section 3.3)*.
   - **Paid plans (Starter, Growth, Scale):** Sending may continue past 100% of included monthly allowance; excess `sent` messages are recorded as overage and billed after the month completes.
   - **All plans:** Continue enforcing `daily_limit`, account status, `sending_paused`, AUP, domain verification, trial recipient rules, and suppressions.
   - **80% and 100% Monthly Usage Warnings (all plans):** Emit warning notifications when month-to-date `sent` reaches 80% and 100% of the applicable monthly allowance, durably deduplicated by `(tenantId, billingMonth, threshold)` so each threshold triggers at most once per tenant per billing month.
   - Cheap request-path enforcement (`< 300ms`, BRD §17) via Redis monthly counters hydrated from `send_usage_daily`, backed by an authoritative MySQL check inside `commitAcceptedMessages` for hard-capped Free accounts.
5. **Dashboard Usage & Public Stats APIs:**
   - `GET /api/v1/send/usage?month=YYYY-MM` (`owner`, `developer`): returns plan code, monthly allowance from `send.monthly_messages`, month-to-date `sent` usage, remaining included messages, overage messages & units (`ceil(overage / 1000)`), estimated overage price from catalog quote (`{ amountPiasters, currency: "EGP" }` + VAT), and daily rows from `send_usage_daily` for `[periodStart, periodEnd)`.
   - `GET /v1/stats?from&to` (public API key, `full` scope): returns daily `sent`, `delivered`, `bounced`, `complained` rows and totals from `send_usage_daily` for the requested UTC range.
6. **Completed-Month Overage Billing (Confirmed Q4.1–Q4.5):**
   - **Schedule & period (Q4.1):** Daily job at `01:30 UTC` (`send-overage-billing`) billing ONLY completed UTC calendar months (never the current incomplete month).
     - `period_start` = 1st day of completed month at `00:00:00 UTC`.
     - `period_end` = 1st day of following month at `00:00:00 UTC` (**exclusive**).
   - **Units (Q4.2):** `units = Math.ceil(overage_messages / 1000)` (`1 → 1`, `1,000 → 1`, `1,001 → 2`, `2,400 → 3`).
   - **Invoice creation (Q4.3):** Standalone overage invoice per `(tenantId, periodStart, periodEnd)` created through a new `src/modules/billing/index.ts` export (Billing never reads `send_*` tables), using `generateInvoiceNumber()`, `invoice_lines(kind: "overage", period_start, period_end)`, catalog quote pricing, and `vat_rate` from `platform_settings` (BR-06). Strictly idempotent — re-runs never create duplicates.
   - **Wallet & Kashier (Q4.4):** All-or-nothing wallet settlement: if wallet balance covers the full invoice total, debit full amount via `debitWallet(..., reason: "overage")` + `payments(method: "prepaid_balance", status: "succeeded")` and mark invoice `paid`. If balance is insufficient, zero partial debit — keep invoice `open` for existing Kashier flow (`POST /api/v1/billing/invoices/:id/pay` + `kashier-webhook.jobs.ts`).
   - **Zero-priced `send_overage_1k` (Q4.5 — BLOCKER B3 DISCOVERED):** The user requires zero-priced overage invoices to follow the existing Billing/payment lifecycle as a genuine zero-value transaction with no fabricated Kashier payment, no fake money movement, and no manual bypass. **Codebase verification proved the existing Billing architecture CANNOT settle a `0`-piaster invoice via either wallet (`debitWallet` throws `422` and MySQL enforces `CHECK (amount_piasters <> 0)`) or Kashier (`createSession` sends `0.00` EGP; checkout/proration explicitly reject `<= 0` / `< 100` piasters).** See **Section 2.3** and **Blocker B3 in Section 3.3** — clarification is required before Stage 2.
7. **13-Month Retention (BRD §28):**
   - Send handler on `daily-retention-cleanup` (`0 2 * * *` UTC) deletes `send_usage_daily` rows older than 13 UTC months in bounded batches while preserving rows within 13 months.

### 1.3 Acceptance Criteria
- `send_usage_daily` preserves existing PQ-2 `sent` acceptance + refund counting and `send-events` D6/D6u idempotent UTC `occurred_at` counting (`delivered`, hard `bounced`, `complained`; soft bounces excluded from `send_usage_daily.bounced`).
- `send.monthly_messages` is seeded in the catalog and resolved through Entitlements (with override precedence and no hardcoded limits in Send logic).
- Free accounts hard-stop at 100% of their applicable monthly allowance (`429 MONTHLY_LIMIT_EXCEEDED`), are never auto-invoiced for overage, and receive deduplicated 80% & 100% warnings.
- Paid Send accounts continue sending past 100% (subject to `daily_limit` and account/pause guards), receive deduplicated 80% & 100% warnings, and are billed once per completed UTC calendar month `[period_start, period_end)` for `ceil(overage_messages / 1000)` units of `send_overage_1k` with VAT.
- `GET /api/v1/send/usage?month=YYYY-MM` matches `send_usage_daily` (`sent`-based billable usage, UTC `[periodStart, periodEnd)`) and catalog quote estimate; `GET /v1/stats?from&to` returns tenant-isolated daily rows for `full`-scoped API keys.
- Prepaid wallet pays full overage invoice with `wallet_ledger.reason = "overage"` when balance suffices; insufficient balance performs zero partial debit and leaves invoice `open` for Kashier.
- `send_usage_daily` rows older than 13 months are deleted by the Send retention handler; rows ≤ 13 months are retained.
- Zero-value overage invoice handling follows the exact rule confirmed under Blocker B3.

---

## 2. Review Findings, Codebase Verification & Conflict Analysis

### 2.1 References Reviewed
- **BRD v1.8 (`AGENT/foundation/brd_extracted.txt`):** §12.4, FR-PRC-03, FR-BIL-06, BR-06, §15, §17, §25, §26, §27, §28, §31, §33.
- **Schema Lessons (`AGENT/foundation/schema_lessons.txt`):** `send_usage_daily`, `catalog` (`send_free`/`starter`/`growth`/`scale`, `send_overage_1k`, `plan_entitlements`), `billing` (`invoice_lines.kind = 'overage'`, `period_start`, `period_end`, `wallet_ledger.reason = 'overage'`).
- **Backend Architecture & Project Context (`AGENT/project-context/`):** §5 (module boundaries), §12 (piasters + `vat_rate`), §15 (`{ amountPiasters, currency }`), `MODULE_DEPENDENCIES.md`, `BACKGROUND_JOBS_AND_EVENTS.md`.
- **Desktop Mockups (`AGENT/foundation/MailReal-Desktop-Complete.html`):** Screens `9.1`, `0.4`, `8.7`.

### 2.2 Verified Codebase State
1. **`send_usage_daily` schema & migration (sufficient — no migration needed):**
   - Already exists in `prisma/schema/send.prisma` (lines 211–222) and `prisma/migrations/20261130120000_send_messages_events_suppressions_usage/migration.sql` (lines 96–109):
     - `PRIMARY KEY (tenant_id, day)`
     - `sent`, `delivered`, `bounced`, `complained` (`INTEGER UNSIGNED NOT NULL DEFAULT 0`)
     - `CHECK (sent >= 0)`, `CHECK (delivered >= 0)`, `CHECK (bounced >= 0)`, `CHECK (complained >= 0)`
     - `FOREIGN KEY (tenant_id) REFERENCES tenants(id) ON DELETE CASCADE`
2. **Existing PQ-2 daily quota & event counting:**
   - `src/modules/send/emails/email.repository.ts#commitAcceptedMessages` (lines 599–627): atomic X-first upsert on `send_usage_daily` incrementing `sent` by unique recipients on UTC acceptance day; `cancelScheduledMessage` (lines 820–836) decrements `sent` and inserts `send_quota_refunds`; `send-quota-reconcile` (`send.jobs.ts`) keeps Redis floors synced with `send_usage_daily.sent`.
   - `src/modules/send/events/event.service.ts#DeliveryResultService.applyInTransaction` (lines 370–393): `usageCounterFor` maps `delivered → delivered`, `complained → complained`, `bounced (hard only) → bounced`, soft bounces → `null` (handled in `send_health_daily.soft_bounced` at lines 398–403). Deduplicated by `UNIQUE (message_id, dedupe_key)` on `send_events`, locked in ascending UTC day order.
3. **Catalog seeds & Entitlements:**
   - `prisma/seed/catalog.seed.ts` (both `HEAD` and `origin/main`) seeds `SEND_PLANS` with codes **`send_free`**, **`starter`**, **`growth`**, **`scale`** (lines 289–338), all with `priceMonthlyPiasters: 0n`, `priceYearlyPiasters: 0n`, `isPublic: false` (`TODO(Q-01)`).
   - `SEND_ENTITLEMENTS` (lines 568–573; plus `support.level` on `origin/main`) already seeds `send.log_retention_days` (`3 / 14 / 30 / 30`) under those exact four codes. `send.monthly_messages` and `send_overage_1k` are missing.
   - `src/modules/billing/entitlements/entitlement.service.ts`: `resolve()` calls `findLiveSubscription(tx, tenantId)` (single subscription across all products, `entitlement.repository.ts:35–58`), so multi-product tenants (e.g. Workspace + Send) or Send Free tenants (no `send` subscription) will not get `send.*` keys from `entitlements_resolved` alone. However, `entitlement_overrides` is keyed by `(tenantId, key)` with `expiresAt` filtering, and `getLivePlanCodeForProduct(tenantId, "send")` (`entitlement.service.ts:527–544`) cleanly selects the live `send` subscription's plan code.
4. **Notifications & Deduplication (for 80%/100% warnings):**
   - `prisma/schema/platform.prisma` (line 66): `notifications.dedupe_key CHAR(64) UNIQUE` (`notifications_dedupe_key_uq`).
   - `src/modules/platform/notifications/notification.service.ts` (lines 52–63, 132–160): `notify()` automatically hashes caller-supplied `dedupeKey` with `${channel}:` prefix and handles `P2002` idempotently — durable at-most-once deduplication with **zero schema migration**.
   - `src/modules/storage/pools/pool.service.ts` (lines 28, 66–77): established integer threshold formula `used * 100 >= limit * threshold` for `80%` / `100%` alerts (`email` + `in_app`).
   - `prisma/seed/platform.seed.ts`: no Send monthly usage warning templates exist yet (existing Send templates are `send.health_warning` [`email`] and `send.sending_paused` [`email`, `sms`]).
5. **Billing Wallet, Invoices, Period Dates & Kashier:**
   - `src/modules/billing/wallet/wallet.service.ts` already implements `lockTenant`, `getWalletBalance`, `creditWallet`, `debitWallet` (supporting `WalletLedgerReason = "overage"`).
   - `src/modules/billing/billing.jobs.ts` (`walletRenewalDebitJob`, lines 628–782) implements the exact all-or-nothing tenant-locked wallet debit pattern (`tenants FOR UPDATE` → check `balance >= totalPiasters` → `Payment(method: "prepaid_balance", status: "succeeded", kashierTransactionId: "wallet:" + invoice.id)` → `debitWallet` → post-commit PDF & notification).
   - `prisma/schema/billing.prisma` (lines 224–225): `invoice_lines.period_start` and `invoice_lines.period_end` are MySQL `@db.Date` columns, aligning cleanly with UTC midnight dates `YYYY-MM-01` (`period_start`) and next-month `YYYY-MM-01` (`period_end`, exclusive) — matching `dunning.service.ts:300–315` (`addBillingPeriodUtc(periodStart, "monthly")`).
   - `src/modules/billing/invoices/invoice.repository.ts:362–378` (`findExpiredOpenInvoices`) currently excludes only `renewal` snapshots; must also exclude `send_overage` invoices so unpaid overage invoices remain payable via `POST /api/v1/billing/invoices/:id/pay`.

### 2.3 Zero-Value Invoice Lifecycle Audit (Q4.5 — Exact Code Paths & Limitation)
Inspection of every Billing, Wallet, Invoice, and Payment Gateway code path established that **the existing Billing architecture CANNOT process a `0`-piaster (`totalPiasters = 0n`) invoice through its normal payment lifecycle**:

| Code Path | Exact File & Line | Verified Behavior on `0` Piasters |
|---|---|---|
| `invoices` & `invoice_lines` schema | `prisma/migrations/20261021160000_billing_init/migration.sql:106` | Allows `0` (`CHECK (discount_piasters <= subtotal_piasters)` passes for `0 <= 0`; no `> 0` check on `total_piasters` or `invoice_lines.amount_piasters`). |
| Wallet debit (application) | `src/modules/billing/wallet/wallet.service.ts:150–155` (`debitWallet`) | **HARD REJECTS `<= 0n`:** `if (input.amountPiasters <= 0n) throw new AppError("VALIDATION_FAILED", 422, { field: "amountPiasters", reason: "amount must be positive" })`. |
| Wallet ledger (MySQL CHECK) | `prisma/migrations/20261126120000_wallet_ledger_and_top_up_line_kind/migration.sql:26` | **HARD REJECTS `0` AT DB LEVEL:** `CONSTRAINT wallet_ledger_amount_nonzero_chk CHECK (amount_piasters <> 0)`. |
| Wallet renewal job | `src/modules/billing/billing.jobs.ts:688–715` (`walletRenewalDebitJob`) | Calls `debitWallet(..., amountPiasters: invoice.totalPiasters)` without a `> 0` check; would throw `422 VALIDATION_FAILED` and roll back if `totalPiasters === 0n`. |
| Checkout (plans) | `src/modules/billing/payments/payment.service.ts:234` (`checkout`) | **HARD REJECTS `<= 0`:** `if (... Number(intervalPricePiasters) <= 0) throw new AppError("PLAN_NOT_AVAILABLE", 422)`. |
| Checkout (add-ons & plan changes) | `src/modules/billing/payments/payment.service.ts:479` (`priceAddons`), `src/modules/billing/subscriptions/subscription.service.ts:344,847` | **HARD REJECTS `< 100n` (1 EGP):** `if (totalPiasters < MIN_PRORATION_TOTAL_PIASTERS) throw new AppError("PRORATION_AMOUNT_TOO_SMALL", 422)`. |
| Wallet top-up | `src/modules/billing/wallet/wallet.service.ts:52` | **HARD REJECTS `< 100n` (1 EGP):** `WALLET_TOP_UP_MIN_PIASTERS = 100n`. |
| Hosted payment session (Kashier) | `src/modules/billing/payments/payment.service.ts:157–186` (`openSessionForInvoice`), `src/integrations/payments/kashier.gateway.ts:281–356` (`createSession`) | Sends `amount: "0.00"` to `POST /v3/payment/sessions`. Real Kashier rejects `0.00` EGP payment sessions (`502 PAYMENT_PROVIDER_UNAVAILABLE`), and fabricating a fake Kashier payment/reference is explicitly forbidden. `POST /api/v1/billing/invoices/:id/pay` (`payment.service.ts:677–732`) also delegates directly to `openSessionForInvoice`. |

**Summary of Limitation:** While `invoices` and `invoice_lines` can store `0`-piaster totals, **neither** the wallet flow (blocked by `debitWallet` + MySQL `wallet_ledger_amount_nonzero_chk`) **nor** the Kashier flow (blocked by `0.00` EGP gateway rejection + prohibition against fabricating a Kashier payment) can transition a `0`-piaster invoice from `open` to `paid`. No zero-value settlement transition currently exists anywhere in `src/modules/billing/`. Per Q4.5 instructions, we have NOT invented a financial rule and have raised **Blocker B3** in Section 3.3 for explicit user direction.

### 2.4 Document / Code Conflicts Discovered & Resolution Status

| # | Conflicting Source & Section | Existing Requirement / Code Behavior | Confirmed User Decision / Fact | Resolution & Implementation Impact |
|---|---|---|---|---|
| **C1** | Initial task prompt & `Schema_Guides/Schema_send` ("for every `send_events` row of type `sent`, `delivered`, `bounced`, `complained`, add 1") vs. `email.repository.ts` (PQ-2) & `event.service.ts` (`send-events` D6/D6u) | `sent` is counted at acceptance (unique recipients, with scheduled-cancel refunds); `bounced` counts hard bounces only (soft bounces go to `send_health_daily`); delivery events are deduplicated once per `(message_id, recipient, category)`. | **Q1 Option A confirmed:** Preserve existing PQ-2 `sent` acceptance counting and `send-events` D6/D6u hard-bounce-only & idempotent event counting. | Keep existing counting architecture intact; do not double-count `sent` on `send_events(type='sent')`; keep soft bounces out of `send_usage_daily.bounced`; add dedicated Jest verification. |
| **C2** | User Q2 list (`send_starter`, `send_growth`, `send_scale`) vs. `prisma/seed/catalog.seed.ts:289–338,568–573` & `Schema_Lessons` (`starter`, `growth`, `scale`) | `catalog.seed.ts` ALREADY seeds Send plans with codes `send_free`, `starter`, `growth`, `scale` (and `send.log_retention_days` + `support.level` on those exact codes). | Q2 confirmed `send.monthly_messages` with values `3,000 / 50,000 / 200,000 / 1,000,000` and instructed verifying actual catalog seeds first. | **Open Blocker B1 (§3.3):** Must confirm seeding `send.monthly_messages` onto existing canonical codes `send_free`, `starter`, `growth`, `scale` (recommended) vs. renaming plan codes. |
| **C3** | Initial task prompt ("wallet is still empty files", "no Send entitlement is seeded", "Migration: `send_usage_daily`") vs. actual repository (`HEAD` & `origin/main`) | `send_usage_daily` migration & schema already exist; `billing/wallet/` is already fully implemented; `send.log_retention_days` (and `support.level` on `origin/main`) are already seeded. | Cross-check actual repository before planning. | Reuse existing `send_usage_daily` table and `billing/wallet/` service; add only `send.monthly_messages` + `send_overage_1k` to `catalog.seed.ts`; no new migration required for core scope. |
| **C4** | Previous Stage 1 Plan Q4 Option A (auto-marking 0-piaster invoice `paid` directly) vs. Confirmed Q4.5 ("process zero-priced invoices through the same existing billing/payment lifecycle, do not manually mark paid outside existing supported lifecycle, do not fabricate payment") | Existing Billing has NO supported lifecycle path to settle `0`-piaster invoices (wallet enforces `> 0` + DB `CHECK <> 0`; Kashier cannot process `0.00` EGP; checkout/proration reject `<= 0` / `< 100n`). | **Q4.5 confirmed:** Stop and document exact code paths & limitation rather than inventing a financial rule. | **Open Blocker B3 (§3.3):** Removed shortcut from plan; awaiting explicit user decision on how Billing should handle `0`-piaster overage invoices. |
| **C5** | Previous Stage 1 Plan Q4 `period_end` (`YYYY-MM-lastDay` inclusive) vs. Confirmed Q4.1 (`period_end` = first day of following month `00:00:00 UTC`, exclusive) | `invoice_lines.period_end` is `@db.Date`; `dunning.service.ts` already uses `addBillingPeriodUtc(periodStart, "monthly")` = next-month 1st day. | **Q4.1 confirmed:** Half-open `[period_start, period_end)` where `period_end` is 1st of next month at `00:00:00 UTC` (exclusive). | All queries, `invoice_lines`, `order_snapshot`, and `GET /api/v1/send/usage` use `[periodStart, periodEnd)` with `day >= periodStart AND day < periodEnd`. |

---

## 3. Confirmed Decisions, Proposed Implementation Details, and Unresolved Questions / Blockers

### 3.1 Confirmed Decisions (Locked — Highest Authority)
- **Q1 (Daily Counting):** Option A confirmed — preserve existing PQ-2 `sent` acceptance + scheduled-cancel refund accounting, `send-events` D6 hard-bounce-only rule (soft bounces remain in Send Health only), `D6u` idempotent UTC `occurred_at` counting for `delivered`/`bounced`/`complained`. Monthly billable usage = `SUM(sent)` only.
- **Q2 (Monthly Entitlement Key):** `send.monthly_messages`, resolved via the Entitlements architecture (never hardcoded in Send logic), with allowances: Free `3,000`, Starter `50,000`, Growth `200,000`, Scale `1,000,000`.
- **Q3 (Monthly Limits, Overage & Warnings):**
  - Free: stop sending at 100% of applicable monthly allowance; never auto-invoice Free for overage; may exceed included allowance only after purchasing additional messages.
  - Starter, Growth, Scale: sending continues past 100%; excess `sent` billed after month end.
  - All plans: continue enforcing `daily_limit`, account status, pause state, and all existing Send checks; emit monthly usage warnings at **80%** and **100%**, deduplicated at-most-once per `(tenantId, billingMonth, threshold)`.
- **Q4.1 (Billing Period & Schedule):** Completed UTC calendar months only; daily job at `01:30 UTC`; `period_start` = 1st of month `00:00:00 UTC`, `period_end` = 1st of next month `00:00:00 UTC` (exclusive).
- **Q4.2 (Overage Units):** `units = Math.ceil(overage_messages / 1000)`.
- **Q4.3 (Standalone Idempotent Invoice):** Standalone overage invoice per `(tenantId, periodStart, periodEnd)`, idempotent on retries, created via `src/modules/billing/index.ts` (Billing never reads `send_*` tables), VAT from `platform_settings` (`vat_rate`).
- **Q4.4 (Wallet & Kashier):** All-or-nothing wallet debit (`wallet_ledger.reason = "overage"`) when balance covers full invoice; otherwise zero partial debit and leave `open` for existing Kashier flow.
- **Q4.5 (Zero-Priced Add-on):** Provisional price stays `0` pending Q-01; do NOT fabricate Kashier payments, fake money movements, or bypass Billing controls.

### 3.2 Proposed Implementation Details (Non-Business Conventions)
- **Dashboard Usage API response shape & auth:** `GET /api/v1/send/usage?month=YYYY-MM` with `requireAuth`, `requireStatus("full")`, `requireRole("owner", "developer")` (matching `tier.routes.ts` & `event.routes.ts`). Returns `{ data: { month, periodStart, periodEnd, planCode, monthlyLimit, hardCap, sentThisMonth, remainingIncluded, overageMessages, overageUnits, estimatedOverage, totals, days } }` with `periodEnd` as exclusive ISO date (`nextMonth-01`).
- **Public Stats API query & auth:** `GET /v1/stats?from&to` with `apiKeyAuth`, `apiKeyRateLimiter()`, `requireStatus("read-only")`, `requireScope("full")` (matching `GET /v1/emails`). Optional `from`/`to` (`YYYY-MM-DD`, default last 30 UTC days, `from <= to`, max 400-day span).
- **80% & 100% Warning Delivery Mechanism:** Seed bilingual (`ar`/`en`) notification templates `send.usage_warning_80` and `send.usage_warning_100` (`email` + `in_app`) in `prisma/seed/platform.seed.ts`; dispatch asynchronously post-commit (so `< 300ms` send latency is preserved) to tenant `owner` + active `developer` users using durable `notifications.dedupe_key` (`send.monthly_usage_warning:${tenantId}:${YYYY-MM}:${threshold}:${userId}`) plus a fast Redis short-circuit flag `send:usage:warned:{tenantId}:{YYYY-MM}:{80|100}` (TTL 35 days).
- **Multi-product Entitlement Resolution:** Export `resolveProductEntitlement(tenantId, product, key, fallbackPlanCode)` from `billing/index.ts` checking: (1) unexpired `entitlement_overrides` for `(tenantId, key)` → (2) live subscription for `product` → `plan_entitlements` → (3) `fallbackPlanCode` (`send_free`) `plan_entitlements`.

### 3.3 Unresolved Questions & Blockers Requiring User Decision Before Stage 2

#### Blocker B1 — Send Plan Codes in Catalog (`starter`/`growth`/`scale` vs. `send_starter`/`send_growth`/`send_scale`)
- **What is unclear:** Q2 listed `send_free`, `send_starter`, `send_growth`, `send_scale`, whereas `prisma/seed/catalog.seed.ts` (and `Schema_Lessons`) already seed the four Send plans as `send_free`, `starter`, `growth`, `scale` (with `send.log_retention_days` and `support.level` already keyed to those codes).
- **Why it matters:** Seeding `send.monthly_messages` under `send_starter`/`send_growth`/`send_scale` would not attach to the existing seeded plans (silently skipped by `if (!plan) continue` in `catalog.seed.ts:616`).
- **Options:**
  - **Option B1-A (Recommended):** Keep the existing seeded `plans.code` values (`send_free`, `starter`, `growth`, `scale`) and seed `send.monthly_messages` on them (`3000`, `50000`, `200000`, `1000000`). Zero breaking change to existing Send plans, `send-events` retention, or tests.
  - **Option B1-B:** Rename existing Send plan codes via a data migration (`starter → send_starter`, etc.) and update all existing references/tests.
- **Recommendation:** **Option B1-A**.

#### Blocker B2 — Unresolved Free Additional-Message Package Model (Q3)
- **What is unclear:** The user confirmed Free accounts may exceed 3,000/month ONLY after purchasing additional messages, but the package model is not yet specified:
  1. Package sizes (fixed packs e.g. 1k / 5k / 10k, or variable quantity?).
  2. Package pricing & catalog SKU (separate `send_free_pack_*` add-on or `send_overage_1k`?).
  3. Expiration policy (expires at end of UTC month, rolling N days from purchase, or never expires?).
  4. Whether unused purchased messages carry over across billing months.
  5. Consumption order (included monthly 3,000 first, then purchased packs FIFO by expiry?).
  6. Purchase/checkout API, persistence model (dedicated message-pack balance/ledger table vs. addon), and refund/cancellation rules.
- **Impact & Blocker Scope:**
  - **Blocks** implementing Free additional-message purchasing, persistence, and purchased-credit consumption.
  - **Does NOT block** implementing the rest of this task (Free 3,000 hard-cap, 80%/100% warnings, Paid overage billing, `GET /api/v1/send/usage`, `GET /v1/stats`, 13-month retention) if deferred to a follow-up task with a clean `effectiveMonthlyAllowance = includedMonthlyMessages + purchasedBonusMessages` seam (`purchasedBonusMessages = 0` for now).
- **Options:**
  - **Option B2-A (Recommended):** Implement core Send usage, 3,000 Free hard-cap, 80%/100% warnings, Paid overage billing, stats, and 13-month retention now (with an extensible allowance helper for future purchased packs), and defer Free additional-message pack purchasing to a separate task once business rules 1–6 are defined.
  - **Option B2-B:** Define rules 1–6 now and expand this task's scope (including new DB migration, checkout endpoint, Kashier webhook fulfillment, and balance ledger) before Stage 2.
- **Recommendation:** **Option B2-A**.

#### Blocker B3 — Zero-Value Overage Invoice Lifecycle Limitation (Q4.5)
- **What is unclear / blocked:** As verified in **Section 2.3**, when `send_overage_1k.priceMonthlyPiasters === 0n` (provisional Q-01 price), an overage invoice has `totalPiasters === 0n`. Existing Billing **cannot** settle a `0`-piaster invoice through its normal wallet or Kashier lifecycle:
  - `debitWallet` (`wallet.service.ts:150`) rejects `amountPiasters <= 0n` (`422 VALIDATION_FAILED`) AND MySQL enforces `CHECK (amount_piasters <> 0)` (`wallet_ledger_amount_nonzero_chk`).
  - Real `KashierGateway.createSession` (`kashier.gateway.ts:281`) cannot process a `0.00` EGP payment session, checkout/proration explicitly reject `<= 0` / `< 100n`, and fabricating a Kashier payment is forbidden.
- **Why it matters:** Without an explicit business rule from the user, either `billSendOverage` fails at runtime whenever `send_overage_1k` is priced at `0`, or an unpaid `0.00 EGP` invoice remains permanently stuck in `open`.
- **Options:**
  - **Option B3-A (Recommended while Q-01 price is 0):** **Fail closed / skip overage invoicing when `send_overage_1k` effective unit price is `0`** — log a warning + alert (`send_overage_price_unconfigured`) and create no invoice until Q-01 configures a positive catalog price (safe & idempotent: once staff sets a positive price, re-running bills normally; Jest tests verify full positive-price billing, VAT, wallet debit, Kashier open invoice, and idempotency using a positive catalog price fixture, plus a test verifying zero-price fail-closed behavior).
  - **Option B3-B:** **Authorize a new, explicit Billing `zero_amount_settlement` lifecycle rule** — create the `invoices` + `invoice_lines(kind='overage', unit_price_piasters=0, amount_piasters=0)` record and settle `open → paid` via a dedicated Billing-owned transition (`paidAt = now`, audit `billing.zero_value_invoice_settled`, **zero** `payments` row, **zero** `wallet_ledger` row, **zero** Kashier call, PDF generated normally). Requires explicit user authorization because it introduces a new Billing state transition not currently in the codebase.
  - **Option B3-C:** **Create the zero-value invoice in `open` status** without calling wallet or Kashier (leaves an unpayable `0.00 EGP` `open` invoice permanently on the tenant's billing screen).
- **Recommendation:** **Option B3-A** (strictly preserves zero fabricated payments/bypasses and keeps accounting clean until Q-01 price is confirmed) or **Option B3-B** if the user explicitly wants `0.00 EGP` overage invoices recorded and settled cleanly during Q-01 provisional pricing.

#### Minor Clarification M1 — Recipients & Channels for 80%/100% Monthly Usage Warnings (Q3)
- **Proposed default:** `email` + `in_app` channels using new bilingual (`ar`/`en`) templates `send.usage_warning_80` and `send.usage_warning_100`, sent to tenant `owner` + active `developer` users (matching `send-deliverability` health warnings and dashboard roles), deduplicated per `(tenantId, YYYY-MM, threshold, userId)` via `notifications.dedupe_key`. Confirm if `owner`-only or different channels are preferred.

---

## 4. Existing Functionality & Components to Reuse

| Component | Location | How We Reuse It |
|---|---|---|
| `send_usage_daily` table & CHECKs | `prisma/schema/send.prisma`, `20261130120000_...` | Read daily rows, aggregate `SUM(sent)` for monthly usage & overage, prune rows > 13 months. |
| PQ-2 acceptance & refund counting | `src/modules/send/emails/email.repository.ts`, `tiers/quota-lua.ts`, `tiers/tier.service.ts` | Preserved intact; extend with Redis monthly counter (`send:quota:monthly:{tenantId:YYYY-MM}`) + Free MySQL guard in `commitAcceptedMessages`. |
| Delivery result counting (D6/D6u) | `src/modules/send/events/event.service.ts`, `event.repository.ts` | Preserved intact (`delivered`, hard `bounced`, `complained`, `UNIQUE (message_id, dedupe_key)`, UTC `occurred_at`). |
| Product-scoped plan lookup | `src/modules/billing/index.ts#getLivePlanCodeForProduct` | Resolve live `send` subscription plan (fallback `send_free`). |
| Catalog quote engine | `src/modules/catalog/index.ts#quote` | Price `send_overage_1k` (respecting `price_changes` + `vat_rate`) for dashboard estimate and overage billing. |
| Invoice numbering & persistence | `src/modules/billing/payments/payment.repository.ts` (`generateInvoiceNumber`, `createDraftInvoice`), `payment.service.ts#openSessionForInvoice` | Standard `INV-YYYYMMDD-XXXXXXXX` numbers, `invoices` + `invoice_lines`, Kashier session creation for unpaid `open` invoices. |
| Prepaid wallet ledger & locking | `src/modules/billing/wallet/wallet.service.ts` (`lockTenant`, `getWalletBalance`, `debitWallet`), `billing.jobs.ts#walletRenewalDebitJob` | Tenant-locked all-or-nothing wallet debit with `reason: "overage"` and `Payment(method: "prepaid_balance", status: "succeeded")`. |
| Platform notifications & durable dedupe | `src/modules/platform/notifications/notification.service.ts` (`notify`, `dedupeKey`), `storage/pools/pool.service.ts` integer threshold math | At-most-once 80% / 100% monthly usage warnings via `notifications_dedupe_key_uq`. |
| Single-runner job lock | `src/modules/send/send.jobs.ts#withSendSystemLock` | Guard `runSendUsageRetention` and `runSendOverageBilling` via `system_locks` `FOR UPDATE NOWAIT`. |
| Auth, RBAC, scope, validation middleware | `requireAuth`, `requireStatus`, `requireRole`, `apiKeyAuth`, `apiKeyRateLimiter`, `requireScope`, `validate` | Exact existing Send dashboard and public `/v1` chains. |
| Money & UTC date utilities | `src/core/utils/money.ts` (`toMoney`, `calcVat`, `calcVatBigInt`, `bigintToPiasters`), `src/core/utils/dates.ts` | Integer-piaster math and UTC half-open month boundaries `[periodStart, periodEnd)`. |

---

## 5. Files / Modules to Create or Modify and Their Responsibilities

### 5.1 New Files to Create (Stage 2)
1. **`src/modules/send/events/usage.schemas.ts`**
   - Strict Zod schemas: `sendUsageQuerySchema` (`month?: YYYY-MM`), `publicStatsQuerySchema` (`from?: YYYY-MM-DD`, `to?: YYYY-MM-DD`, `from <= to`, max 400 days).
2. **`src/modules/send/events/usage.repository.ts`**
   - Tenant-scoped `send_usage_daily` queries using half-open UTC boundaries `[periodStart, periodEnd)`:
     - `findDailyRowsForRange(tenantId, fromDayInclusive, toDayExclusive)` / `findDailyRowsInclusive(tenantId, fromDay, toDay)`.
     - `sumSentForPeriod(tenantId, periodStart, periodEndExclusive)`.
     - `deleteUsageOlderThanCutoffForTenant(tenantId, cutoffDay, batchSize)` (uses PK `(tenant_id, day)`).
3. **`src/modules/send/events/usage.service.ts`**
   - `SendUsageService`:
     - `getUtcMonthBounds(monthStr?)` → `{ month: "YYYY-MM", periodStart: Date, periodEnd: Date, periodStartDay: "YYYY-MM-01", periodEndDay: "nextMonth-01" }` (`periodEnd` exclusive, `00:00:00.000Z`).
     - `getDashboardUsage(ctx, query)`: resolves plan + `send.monthly_messages` via `billing/index.ts`, sums `sent` strictly for `[periodStart, periodEnd)`, computes `overageMessages = max(0, sent - monthlyLimit)`, `overageUnits = overageMessages > 0 ? Math.ceil(overageMessages / 1000) : 0` (always `0` for `send_free`), quotes estimated overage via `catalog/index.ts#quote`, returns daily rows + totals + estimate.
     - `getPublicStats(ctx, query)`: returns tenant-scoped daily rows + totals for `[from, to]`.
     - `resolveMonthlyQuotaPolicy(tenantId)`: resolves `{ planCode, includedMonthlyMessages, purchasedBonusMessages: 0, effectiveMonthlyLimit, hardCap }` (`hardCap = true` for `send_free` / no live paid Send subscription; `false` for paid Send plans).
     - `evaluateAndDispatchMonthlyWarnings(tenantId, month, newSentTotal, monthlyLimit)`: integer threshold check (`newSentTotal * 100 >= monthlyLimit * 80` and `newSentTotal >= monthlyLimit`), fast Redis short-circuit + post-commit `notify()` with durable `dedupeKey` per `(tenantId, month, threshold, recipientUserId)`.
     - `runUsageRetention(now?)`: deletes `send_usage_daily` rows where `day < addMonthsClampedUtc(startOfDayUtc(now), -13)` in bounded batches across Send tenants.
     - `runOverageBilling(now?)`: computes completed previous UTC calendar month `[periodStart, periodEnd)` (strictly `< startOfCurrentUtcMonth`), iterates paid Send subscriptions from `billing/index.ts`, sums `send_usage_daily.sent` for `[periodStart, periodEnd)`, resolves `send.monthly_messages`, computes `overageUnits = Math.ceil((totalSent - included) / 1000)`, and invokes `billing/index.ts#billSendOverage(...)` when `overageUnits > 0`.
4. **`src/modules/send/events/usage.controller.ts`** & **`usage.routes.ts`**
   - `sendUsageRoutes` (`GET /api/v1/send/usage`) and `publicStatsRoutes` (`GET /v1/stats`).
5. **`src/modules/billing/overage/overage.service.ts`**
   - Zero imports of `send/*`; never queries `send_*` tables:
     - `billSendOverage(input, deps?)`:
       - Validates `overageUnits >= 1`, `periodStart < periodEnd` (exclusive).
       - Prices `overageUnits` of `send_overage_1k` via `catalog/index.ts#quote` (`asOfDate: periodStart` or `periodEnd - 1ms` — exact price effective for the completed month) + `vat_rate` from `platform_settings`.
       - Handles `totalPiasters === 0n` strictly according to confirmed **Blocker B3** decision.
       - For `totalPiasters > 0n`: inside one `$transaction`:
         1. `lockTenant(tx, tenantId)` (`SELECT id FROM tenants WHERE id = ? FOR UPDATE`).
         2. Idempotency check via `invoiceRepository.findExistingOverageInvoice(tx, tenantId, periodStart, periodEnd)` → if found, return `{ outcome: "already_billed", invoiceId }`.
         3. Load `billingProfile` (if missing, log error + alert and skip).
         4. Create standalone invoice (`generateInvoiceNumber()`, `status: "open"`, `issuedAt: now`, `orderSnapshot: { version: 1, action: "send_overage", ... }`, `lines: [{ kind: "overage", description: "send_overage_1k", quantity: overageUnits, unitPricePiasters, amountPiasters, periodStart, periodEnd }]`, `vatRate`, `vatPiasters`, `totalPiasters`) + `audit_log` (`billing.overage_invoice_created`).
         5. Check `getWalletBalance(tx, tenantId)`:
            - If `balance >= totalPiasters`: insert `Payment(method: "prepaid_balance", status: "succeeded", kashierTransactionId: "wallet:" + invoice.id)`, call `debitWallet(tx, { ..., reason: "overage", invoiceId, paymentId })`, mark invoice `status: "paid", paidAt: now`, emit `outbox.add(tx, "billing.payment_succeeded", ...)`.
            - Else: perform **zero** partial wallet debit; leave invoice `open`.
       - Post-commit: if wallet-paid → enqueue `invoice-pdf-generate` + owner payment-succeeded notification; if `open` → best-effort `paymentService.openSessionForInvoice(...)` for Kashier `payUrl`.
     - `listPaidSendSubscriptionsForOverage(periodStart, periodEnd)`: reads `billing.subscriptions` (`product = 'send'`, non-trialing, active/live during `[periodStart, periodEnd)` and not on `send_free`).
6. **New Test Files (Stage 2):**
   - `src/modules/send/events/usage.service.test.ts`
   - `src/modules/send/events/usage.routes.test.ts`
   - `src/modules/billing/overage/overage.service.test.ts`

### 5.2 Existing Files to Modify (Stage 2)
1. **`prisma/seed/catalog.seed.ts`** (+ `prisma/seed/seed.test.ts`): add `send.monthly_messages` entitlement key, per-plan values on the 4 Send plans (per Blocker B1 confirmation), and `send_overage_1k` (`per_unit`, provisional `0n`).
2. **`prisma/seed/platform.seed.ts`** (+ `platform.seed.test.ts`): add `send.usage_warning_80` and `send.usage_warning_100` (`email` + `in_app`, `ar` + `en`) templates.
3. **`src/modules/billing/entitlements/entitlement.service.ts`** & **`src/modules/billing/index.ts`**: export `resolveProductEntitlement`, `billSendOverage`, `listPaidSendSubscriptionsForOverage` (preserving 0 circular dependencies).
4. **`src/modules/billing/payments/payment.repository.ts`** & **`order-snapshot.schema.ts`**: add `"overage"` to `CreateCheckoutInvoiceLine["kind"]`; add `sendOverageOrderSnapshotSchema` (`action: "send_overage"`).
5. **`src/modules/billing/invoices/invoice.repository.ts`**: add `findExistingOverageInvoice(tx, tenantId, periodStart, periodEnd)` and exclude `send_overage` invoices from `findExpiredOpenInvoices`.
6. **`src/modules/billing/kashier-webhooks/kashier-webhook.jobs.ts`**: handle `snapshot.action === "send_overage"` in `handlePaySucceeded` (record payment, mark `paid`, emit `billing.payment_succeeded`, enqueue PDF, notify owner — no subscription mutation).
7. **`src/modules/send/tiers/quota-lua.ts`** & **`tier.service.ts`**: add Redis monthly counter helpers (`send:quota:monthly:{tenantId:YYYY-MM}`, TTL 35 days, lazy hydration from `SUM(sent)`, refund decrement on cancel, atomic reserve/commit/release for hard-capped Free accounts).
8. **`src/modules/send/emails/email.repository.ts`** & **`email.service.ts`**:
   - Monthly quota check in `executeSingleSend` and `sendBatch` (hard-cap Free at 100% with `429 MONTHLY_LIMIT_EXCEEDED` + `Retry-After` to next UTC month; allow paid plans into overage).
   - Authoritative MySQL monthly guard in `commitAcceptedMessages` when `monthlyLimit !== null` (Free hard-cap): lock `send_accounts FOR UPDATE` at step 0, verify `SUM(sent for [monthStart, monthEnd)) + quotaUnits <= monthlyLimit`.
   - Post-commit async trigger of `evaluateAndDispatchMonthlyWarnings` at 80% and 100% (non-blocking for `< 300ms` latency).
9. **`src/modules/send/send.router.ts`**, **`public-api.router.ts`**, **`send/index.ts`**: mount `/usage` and `/stats`, export new jobs/services.
10. **`src/modules/send/send.jobs.ts`**, **`src/core/queue/schedules.ts`**, **`src/apps/worker.ts`**: wire `runSendUsageRetention` into `daily-retention-cleanup` (`0 2 * * *` UTC) and `runSendOverageBilling` into `send-overage-billing` (`30 1 * * *` UTC).
11. **`src/core/errors/error-codes.ts`**, **`messages.en.ts`**, **`messages.ar.ts`**: add `MONTHLY_LIMIT_EXCEEDED` (`429`).

---

## 6. Integrations and Dependencies

```mermaid
flowchart LR
  SendRoutes["send/events/usage.routes & email.service"] --> SendUsage["send/events/usage.service"]
  SendUsage --> BillingIndex["billing/index.ts"]
  SendUsage --> CatalogIndex["catalog/index.ts"]
  SendUsage --> PlatformNotify["platform/index.ts (notify)"]
  SendJobs["send/send.jobs.ts (overage + retention)"] --> SendUsage
  BillingIndex --> OverageSvc["billing/overage/overage.service"]
  OverageSvc --> CatalogIndex
  OverageSvc --> WalletSvc["billing/wallet/wallet.service"]
  OverageSvc --> PaymentRepo["billing/payments/payment.repository"]
  OverageSvc --> InvoiceRepo["billing/invoices/invoice.repository"]
```

- **Architecture §5:** `send` calls `billing` ONLY via `src/modules/billing/index.ts`; `billing` never imports `send/*` and never queries `send_*` tables.
- **Cycle-Free Export Hygiene:** `overage.service.ts` must NOT import `kashier-webhook.jobs.ts`, `identity/index.ts`, or `storage/index.ts` (uses `queues.billing.add("invoice-pdf-generate", ...)` and `identity/audit/audit.service.js` directly, matching `wallet.service.ts`). Verified via `npm run check:circular` (`0` cycles).

---

## 7. Database and Prisma Schema Changes

- **Existing schema is sufficient — NO Prisma schema edits or SQL migrations are required** for confirmed core scope:
  - `send_usage_daily` (`20261130120000_send_messages_events_suppressions_usage`) already has PK `(tenant_id, day)`, `UNSIGNED` counters, `CHECK >= 0`, and FK `tenants(id) ON DELETE CASCADE`.
  - `invoice_lines` already has `kind = 'overage'` + `period_start DATE` + `period_end DATE`.
  - `wallet_ledger` already has `reason = 'overage'` + `CHECK (amount_piasters <> 0)` + `CHECK (balance_after_piasters >= 0)`.
  - `notifications` already has `dedupe_key CHAR(64) UNIQUE` (`notifications_dedupe_key_uq`) for durable 80%/100% warning deduplication.
- **Seed source edits only in Stage 2 (NOT executed in Stage 1 or Stage 2):**
  - `prisma/seed/catalog.seed.ts`: `send.monthly_messages` + `send_overage_1k` (`update: {}` create-if-missing upserts).
  - `prisma/seed/platform.seed.ts`: `send.usage_warning_80` + `send.usage_warning_100` (`ar`/`en`, `email` + `in_app`).
- **Note on Free additional-message packages (Blocker B2):** If/when Free message packs are specified, they will require a dedicated migration/schema design.

---

## 8. API Endpoints and Validation Changes

### 8.1 `GET /api/v1/send/usage` (Dashboard)
- **Middleware:** `requireAuth` → `requireStatus("full")` → `requireRole("owner", "developer")` → `validate({ query: sendUsageQuerySchema })`.
- **Query (`.strict()`):** `month?: YYYY-MM` (valid `01..12`; defaults to current UTC month).
- **Response (`200 OK`):** Plan code, `monthlyLimit` (from `send.monthly_messages`), `hardCap`, `periodStart` (`YYYY-MM-01`), `periodEnd` (`nextMonth-01`, exclusive), `sentThisMonth` (`SUM(sent)` only), `remainingIncluded`, `overageMessages`, `overageUnits` (`ceil(overageMessages / 1000)`, `0` for Free), `estimatedOverage` (from catalog quote in `{ amountPiasters, currency: "EGP" }` + `vatRate`), `totals` (`sent`, `delivered`, `bounced`, `complained`), and `days` array ordered by `day ASC`.
- **Errors:** `401`, `403`, `422`.

### 8.2 `GET /v1/stats` (Public Send API)
- **Middleware:** `apiKeyAuth` → `apiKeyRateLimiter()` → `requireStatus("read-only")` → `requireScope("full")` → `validate({ query: publicStatsQuerySchema })`.
- **Query (`.strict()`):** `from?: YYYY-MM-DD`, `to?: YYYY-MM-DD` (defaults to last 30 UTC days; `from <= to`; span ≤ 400 days).
- **Response (`200 OK`):** `{ from, to, totals: { sent, delivered, bounced, complained }, days: [{ day, sent, delivered, bounced, complained }] }` ordered by `day ASC`.
- **Errors:** `401`, `403` (`send_only` key or suspended/deleted account), `422`, `429`.

### 8.3 `POST /v1/emails` & `POST /v1/emails/batch`
- Hard-capped Free accounts exceeding `send.monthly_messages` receive `429 MONTHLY_LIMIT_EXCEEDED` with `Retry-After` (seconds until `periodEnd` UTC) and `{ monthlyLimit, currentMonthlyUsage, retryAfterSeconds }` (with partial admission in `/v1/emails/batch`).
- Paid plans continue sending past 100% subject to `daily_limit` and all existing guards.

---

## 9. Authentication, Authorization, Security, and Tenant Isolation

- `tenantId` is derived exclusively from `req.ctx.actor.tenantId` (JWT session or API key); client-supplied tenant IDs are never accepted.
- Dashboard `/api/v1/send/usage`: `owner` and `developer` only; `requireStatus("full")`.
- Public `/v1/stats`: `full`-scoped API key only (`send_only` rejected with `403`); `requireStatus("read-only")`; per-key rate limiter.
- Every query against `send_usage_daily`, `subscriptions`, `invoices`, `invoice_lines`, `wallet_ledger`, and `notifications` explicitly filters by `tenant_id = ${tenantId}` with parameterized Prisma/SQL queries.
- Audit records written for `billing.overage_invoice_created` and `billing.wallet_debited` (`reason: "overage"`).

---

## 10. Concurrency Risks, Invariants, Locking, Constraints, and Retry Strategy

| Shared Resource & Invariant | Possible Race Condition | Rows Locked & Order | Constraints, Idempotency & Retry Safety |
|---|---|---|---|
| `send_usage_daily` delivery counters (Q1) | Duplicate delivery result / BullMQ retry | `send_messages (PK FOR UPDATE)` → `send_events` → `suppressions` → `send_usage_daily (ascending day X-first)` | `UNIQUE (message_id, dedupe_key)` on `send_events`; `CHECK >= 0`; `withDeadlockRetry`. |
| Free monthly allowance (`SUM(sent) <= 3,000`, Q3) | Concurrent `POST /v1/emails` or `batch` requests (including across UTC midnight) | `send_accounts (FOR UPDATE)` → `send_idempotency` → `send_messages` → `send_usage_daily (X-first)` (preserves existing step-0 lock order) | Redis monthly pre-check + authoritative DB transaction guard; `CHECK (sent >= 0)`. Zero extra gap locks on `send_usage_daily`. |
| 80% / 100% monthly warning at-most-once (Q3) | Concurrent sends crossing 80% or 100% simultaneously | None required on hot path | Fast Redis short-circuit + durable `UNIQUE (dedupe_key)` on `platform.notifications` (`notifications_dedupe_key_uq` catches `P2002` cleanly). |
| Overage billing per `(tenantId, periodStart, periodEnd)` (Q4.3) | Overlapping `send-overage-billing` runs or retries | `system_locks (FOR UPDATE NOWAIT)` + `tenants (id FOR UPDATE)` inside `billSendOverage` | Under `tenants FOR UPDATE`, check existing non-void `invoice_lines(kind='overage', period_start, period_end)` for `tenantId`; duplicates return `{ outcome: "already_billed" }`. |
| Prepaid wallet balance `>= 0` (Q4.4) | Concurrent renewal debit + overage debit + top-up | `tenants (id FOR UPDATE)` (acquired before reading latest `wallet_ledger`) | Reuses `debitWallet` + MySQL `CHECK (balance_after_piasters >= 0)` + `CHECK (amount_piasters <> 0)`; all-or-nothing transaction rollback on insufficient balance. |
| 13-month usage retention (§28) | Overlapping `daily-retention-cleanup` workers | `system_locks (send_usage_retention FOR UPDATE NOWAIT)` | Batched `DELETE ... LIMIT 1000` per tenant using PK `(tenant_id, day)`; idempotent on retry; 13-month cutoff never touches current or recently completed billing months. |

---

## 11. Error Handling, Logging, and Background-Job Behavior

1. **`daily-retention-cleanup` (`0 2 * * *` UTC, `QUEUE_NAMES.MAINTENANCE`, existing schedule):**
   - Runs `runSendLogRetention()` (existing) + `runSendUsageRetention()` (new, lock `send_usage_retention`, deletes `send_usage_daily` rows with `day < UTC_DATE() - 13 months` in bounded batches of 1,000 per tenant within wall-clock budget).
2. **`send-overage-billing` (`30 1 * * *` UTC, `QUEUE_NAMES.MAINTENANCE`, new schedule):**
   - Runs `runSendOverageBilling()` (lock `send_overage_billing`).
   - Targets ONLY completed UTC calendar month `[prevMonthStart, currentMonthStart)` — never bills the current incomplete month.
   - Isolates per-tenant failures with structured error logs so one tenant never aborts the sweep.
   - Fails closed (skips + alerts `send_overage_entitlement_missing`) if `send.monthly_messages` is missing/invalid.
   - Post-commit Kashier session / PDF enqueue / owner notification errors are logged and never roll back committed billing state.
3. **Warning dispatch:** Runs asynchronously post-commit (`try/catch` + `logger.warn`) so notification failures never fail an accepted `POST /v1/emails` request or breach the `< 300ms` latency target.

---

## 12. Automated Testing Strategy (Stage 2)

### 12.1 Required Jest Unit & Route Suites
1. **Q1 Daily Counting & PQ-2 Preservation (`event.service.test.ts`, `email.repository.test.ts`, `email.service.test.ts`):**
   - 3 `delivered` events with 1 processed twice → `delivered = 3`.
   - UTC `occurred_at` day attribution including events spanning `23:59:59.999Z` / `00:00:00.000Z` UTC midnight.
   - Distinct counter assertions: `sent` (acceptance), `delivered`, hard `bounced`, `complained`; **soft bounce** increments `send_health_daily.soft_bounced` ONLY and does NOT increment `send_usage_daily.bounced`.
   - Existing PQ-2 daily quota and scheduled-cancel refund behavior remains intact (and syncs monthly counter).
2. **Q2 Entitlement Resolution & Catalog Seeds (`seed.test.ts`, `entitlement.live-helpers.test.ts`, `usage.service.test.ts`):**
   - `send.monthly_messages` seeded on the 4 Send plans (`3000`, `50000`, `200000`, `1000000`) and `send_overage_1k` (`per_unit`, `0n`) with `update: {}`.
   - Override precedence (`entitlement_overrides` overrides plan value) and multi-product tenant isolation (Workspace sub + Send sub resolves Send plan's `send.monthly_messages`; no Send sub falls back to `send_free`).
3. **Q3 Monthly Limits, Warnings & Free vs. Paid Behavior (`email.service.test.ts`, `tier.service.test.ts`, `usage.service.test.ts`):**
   - Free account hard-blocked at 3,000/month with `429 MONTHLY_LIMIT_EXCEEDED` + `Retry-After` (single send + batch partial admission); never auto-invoiced for overage.
   - Paid plans (`starter`, `growth`, `scale`) continue sending past 100% (still bounded by `daily_limit` and `sending_paused`).
   - 80% warning fires once per `(tenantId, month, 80)` when crossing 80% (`sent * 100 >= limit * 80`); repeated sends in the same month do not re-send.
   - 100% warning fires once per `(tenantId, month, 100)` when reaching 100%; new UTC month resets warning eligibility.
   - Monthly billable usage uses `sent` ONLY (non-zero `delivered`/`bounced`/`complained` never inflate billable usage).
4. **Dashboard Usage & Public Stats (`usage.service.test.ts`, `usage.routes.test.ts`):**
   - `GET /api/v1/send/usage?month=YYYY-MM` matches `send_usage_daily` (`[periodStart, periodEnd)` exclusive), computes `ceil(overage / 1000)`, quotes estimated overage + VAT in `{ amountPiasters, currency: "EGP" }`, enforces `owner`/`developer` RBAC (`403` for other roles).
   - `GET /v1/stats?from&to` returns daily rows + totals for `full` API key; rejects `send_only` key (`403`), missing/invalid key (`401`), invalid date / `from > to` / span > 400d (`422`).
   - Tenant isolation: tenant B gets only tenant B's usage and stats, never tenant A's.
5. **Q4 Overage Billing, Wallet & Kashier (`overage.service.test.ts`, `usage.service.test.ts`, `kashier-webhook.jobs.test.ts`):**
   - Only completed UTC calendar months are billed (current incomplete month is never billed); `period_start` = `YYYY-MM-01T00:00:00.000Z`, `period_end` = `nextMonth-01T00:00:00.000Z` (exclusive).
   - Unit rounding boundary tests: `0 → 0`, `1 → 1`, `1,000 → 1`, `1,001 → 2`, `2,400 → 3`.
   - Account above plan → standalone invoice with 1 `overage` line (`kind: "overage"`, `period_start`, `period_end`), catalog unit price, and `vat_rate` from `platform_settings`.
   - Re-running job for same period creates zero duplicate invoices (`outcome: "already_billed"`).
   - Wallet balance ≥ invoice total → full debit with `wallet_ledger.reason = "overage"`, `prepaid_balance` payment, invoice `paid`.
   - Wallet balance < invoice total (even partially funded) → **zero** wallet debit, invoice remains `open` for Kashier, excluded from `findExpiredOpenInvoices`.
   - Kashier webhook `action: "send_overage"` marks open overage invoice `paid` cleanly.
   - Zero-priced `send_overage_1k` test matching the confirmed **Blocker B3** rule.
6. **13-Month Retention (`usage.service.test.ts`, `send.jobs.test.ts`):**
   - Deletes `send_usage_daily` rows strictly older than 13 UTC months and preserves rows within 13 months; respects `withSendSystemLock`.

### 12.2 Permitted Offline Checks in Stage 2 vs. Blocked Checks
- **Permitted in Stage 2:** `npx prisma validate`, `npm run check:circular` (`0` cycles), `npm run typecheck`, `npm run lint`, unit/route Jest suites.
- **Blocked until separately approved Pre-PR Verification Gate or Stage 4:** `npm run db:seed`, `prisma generate` / `prisma migrate`, `npm run test:integration:real` (live MySQL + Redis), and Stage 4 live HTTP E2E.

---

## 13. Documentation Deliverables (Stage 2)
1. `AGENT/PR/send-usage-overage.md` (10-section template; no links to `IMPLEMENTATION_PLAN.md`).
2. `AGENT/features/send-usage-overage/IMPLEMENTATION_REPORT.md` (with all 4 mandatory history sections).
3. `AGENT/features/send-usage-overage/HANDOFF.md` (updated with verified Stage 2 state).
4. `AGENT/api/testing/send-usage-stats-api.md` (and `api-inventory.md` update if applicable).
5. `AGENT/project-context/` updates (`API_ARCHITECTURE.md`, `BACKGROUND_JOBS_AND_EVENTS.md`, `MODULE_DEPENDENCIES.md`, `MODULE_CATALOG.md`).
6. `docs/postman/Mail-Real all team.postman.json` updated for `GET /api/v1/send/usage` and `GET /v1/stats` (validated as clean JSON).

---

## 14. Implementation Order and Dependencies (After Blockers B1–B3 & Stage 1 Approval)

1. **Branch Setup (Stage 2 start):** Fetch `origin/main`, preserve pre-existing uncommitted work, create user-named feature branch from `origin/main`.
2. **Error Codes & Seeds:** Add `MONTHLY_LIMIT_EXCEEDED`; update `catalog.seed.ts` (`send.monthly_messages` + `send_overage_1k`) and `platform.seed.ts` (`send.usage_warning_80`/`100`).
3. **Billing Overage & Entitlements Boundary:** Update `order-snapshot.schema.ts`, `payment.repository.ts`, `invoice.repository.ts`, `kashier-webhook.jobs.ts`; create `billing/overage/overage.service.ts`; add `resolveProductEntitlement` in `entitlement.service.ts`; export via `billing/index.ts`; verify `npm run check:circular` = `0`.
4. **Send Usage, Stats & Warnings:** Create `usage.{schemas,repository,service,controller,routes}.ts`; mount `/usage` & `/stats`; export in `send/index.ts`.
5. **Monthly Quota Enforcement & Warning Hooks:** Add Redis monthly counter helpers in `quota-lua.ts` / `tier.service.ts`; wire monthly limit check + Free MySQL guard + post-commit 80%/100% warning trigger in `email.service.ts` / `email.repository.ts`.
6. **Background Jobs & Worker Wiring:** Wire `runSendUsageRetention` (`daily-retention-cleanup`) and `runSendOverageBilling` (`send-overage-billing` at `01:30 UTC`) in `send.jobs.ts`, `schedules.ts`, and `worker.ts`.
7. **Tests & Offline Verification:** Implement all Jest suites; run `prisma validate`, `check:circular`, `typecheck`, `lint`, and Jest.
8. **Docs & Postman:** Update Postman collection (JSON-validated), project-context docs, API doc, PR doc, `IMPLEMENTATION_REPORT.md`, and `HANDOFF.md`, then stop before any Git commit/push or DB operation.

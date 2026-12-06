# Implementation Plan — Send Daily Usage, Stats, Monthly Quotas, Overage Billing & Retention

**Feature Folder:** `AGENT/features/send-usage-overage/`  
**Status:** Stage 1 — Awaiting Explicit User Approval  
**Prepared:** 2026-12-06  
**Verified Base Context:** Checked current workspace (`feat/send-deliverability`, HEAD `95d84ee3ba8e18180b5e3542f453457a29f37dfb`, with 4 pre-existing uncommitted files preserved untouched) and compared against `origin/main` (`bb6197e`, PR #75). Stage 2 implementation will branch from freshly fetched `origin/main` once Stage 1 is explicitly approved.

---

## 1. Scope, Requirements, and Acceptance Criteria

### 1.1 Business Objective
Complete the Send usage metering, analytics, monthly plan quota enforcement, metered overage billing (`send_overage_1k` + prepaid wallet debit), and 13-month usage summary retention lifecycle across `src/modules/send/`, `src/modules/billing/`, and `prisma/seed/catalog.seed.ts`, while preserving all already-implemented Send delivery/event/quota behavior and strict modular-monolith boundaries (Architecture §5: `send` calls `billing` only via `src/modules/billing/index.ts`; `billing` never reads `send_*` tables).

### 1.2 Requirements Summary
1. **Schema & Migration (`send_usage_daily`):** Verify `send_usage_daily` matches Schema Lessons & `Schema_Guides/Schema_send` (PK `(tenant_id, day)`, UTC `day`, `UNSIGNED` counters `sent`, `delivered`, `bounced`, `complained` with `CHECK >= 0`). *(Already exists in `20261130120000_send_messages_events_suppressions_usage`; see Section 2 & Section 7.)*
2. **Daily Usage Counting:** Every `sent`, `delivered`, `bounced`, and `complained` outcome updates `send_usage_daily` for the account's UTC day atomically and idempotently (processing the same event/job twice never double-counts). *(Already implemented via `email.repository.ts#commitAcceptedMessages` + `event.service.ts#DeliveryResultService`; see Decision Q1 in Section 3 for the two discrepancies to confirm.)*
3. **Monthly Plan Quotas & Catalog Seeds:**
   - Seed entitlement key `send.monthly_messages` (`int`, unit `messages/month`) on the four Send plans (`send_free`: `3,000`, `starter`: `50,000`, `growth`: `200,000`, `scale`: `1,000,000`), read through the entitlements engine (BRD §12.4, FR-PRC-03).
   - Seed the `send_overage_1k` add-on (`product: "send"`, `unit: "per_unit"`, provisional `priceMonthlyPiasters: 0n`, `// TODO(Q-01)`).
   - Cheap request-path monthly limit check (`< 300ms`, BRD §17) using Redis monthly counters, with explicit behavior at the monthly threshold (see Decision Q2 in Section 3).
4. **Dashboard Usage API (`GET /api/v1/send/usage?month=YYYY-MM`):**
   - Authenticated dashboard endpoint for `owner` and `developer` roles (BRD §15, screen 9.1).
   - Returns plan code, monthly included messages, sent this month, overage units, estimated overage price from the catalog quote (in `{ amountPiasters, currency: "EGP" }` per Architecture §15), and daily rows from `send_usage_daily`.
5. **Public Stats API (`GET /v1/stats?from&to`):**
   - Public Send API authenticated via API key with `full` scope (BRD §31).
   - Returns daily `sent`, `delivered`, `bounced`, and `complained` rows (and period totals) from `send_usage_daily` for the requested UTC date range.
6. **Metered Overage Billing (`send` → `billing/index.ts`):**
   - Messages above the plan's included monthly quota in a completed billing period become units of 1,000 of `send_overage_1k`, priced by the catalog quote with VAT from `platform_settings` (`vat_rate`, BR-06, Architecture §12).
   - `send` passes computed period numbers into a new `src/modules/billing/index.ts` export (Architecture §5); `billing` creates an invoice with an `invoice_lines` row (`kind: "overage"`, `period_start`, `period_end`), never reads `send_*` tables, and never bills the same period twice.
   - When the account has sufficient prepaid wallet balance, billing debits the wallet atomically with `wallet_ledger.reason = "overage"` (FR-BIL-06) and marks the invoice `paid`. Otherwise, the invoice remains `open` and payable via Kashier (`POST /api/v1/billing/invoices/:id/pay`).
7. **13-Month Retention (BRD §28):**
   - Send handler on the existing `daily-retention-cleanup` schedule (`0 2 * * *` UTC) deletes `send_usage_daily` rows older than 13 months in bounded batches.
8. **Automated Jest Verification:**
   - Three delivered events with one processed twice → `delivered = 3`; UTC `occurred_at` day attribution.
   - `GET /api/v1/send/usage` matches `send_usage_daily` and catalog quote estimate.
   - `GET /v1/stats` returns daily rows for `full` API key and enforces scope/auth.
   - Account above its plan for a period → one `overage` invoice line with correct units, price, and VAT; re-running the job adds nothing; wallet payment writes `wallet_ledger(reason="overage")`.
   - Rows older than 13 months are deleted; rows ≤ 13 months are preserved.
   - Tenant isolation: tenant B only sees tenant B's usage and stats, never tenant A's.

### 1.3 Acceptance Criteria
- `send_usage_daily` holds accurate daily counts without double counting, and `GET /api/v1/send/usage` shows month-to-date usage against the plan with estimated overage pricing.
- `GET /v1/stats` returns daily `sent`, `delivered`, `bounced`, and `complained` counts for `full`-scoped API keys.
- An account exceeding its plan's monthly included messages gets exactly one `overage` line per period, priced per 1,000 messages via catalog quote with VAT, and debited from prepaid wallet (`reason: "overage"`) when funded.
- `send_usage_daily` rows older than 13 months are deleted by the Send retention handler.

---

## 2. Review Findings & Relevant BRD / Schema Lesson References

### 2.1 References Reviewed
- **BRD v1.8 (`AGENT/foundation/brd_extracted.txt`):**
  - **§12.4 Send plans:** Free `3,000/month` (`100/day`, 3d logs), Starter `50,000/month` (14d logs), Growth `200,000/month` (30d logs), Scale `1,000,000/month` (30d logs); overage per extra 1,000 messages (price TBD, `Q-01`).
  - **FR-PRC-03:** Every feature/limit tied to an entitlement key activated on payment and revoked on suspension.
  - **FR-BIL-06:** Optional prepaid wallet (`wallet_ledger`) debited for renewals and overages.
  - **BR-06:** Displayed prices exclude VAT; invoice = taxable amount + `vat_rate` (14%) from `platform_settings`.
  - **§15:** Customer dashboard (Home usage + Send dashboard statistics).
  - **§17:** Low-latency request path (`< 300ms`) and strict tenant isolation.
  - **§25 & §26:** Account status access matrix and RBAC (`owner`, `developer` for Send dashboard).
  - **§27:** Entitlements matrix (no Send keys defined yet).
  - **§28:** API message logs retained 3–30 days by plan; **statistical summaries (`send_usage_daily`) retained 13 months**.
  - **§31:** Public API `GET /v1/stats` (sending, delivery, bounce statistics).
  - **§33:** Admin KPIs & reporting.
- **Schema Lessons (`AGENT/foundation/schema_lessons.txt`):**
  - `send_usage_daily`: `(tenant_id, day)` PK, `sent`, `delivered`, `bounced`, `complained` (`>= 0`), FK to `tenants`.
  - `catalog`: plans `send_free` / `starter` / `growth` / `scale`, add-on `send_overage_1k` (`per_unit`), `plan_entitlements`.
  - `billing`: `invoice_lines` (`kind = 'overage'`, `period_start`, `period_end`), `wallet_ledger` (`reason = 'overage'`).
- **Backend Architecture (`AGENT/foundation/architecture.txt` & `AGENT/project-context/`):**
  - **§5:** `send` communicates with `billing` strictly via `src/modules/billing/index.ts`; `billing` never reads `send_*` tables.
  - **§12:** Money in integer piasters (`BigInt` in DB, safe integer in API); VAT from `platform_settings` (`vat_rate`), saved on `invoices.vat_rate`.
  - **§15:** Money formatted as `{ amountPiasters, currency: "EGP" }`.
- **Desktop Mockups (`AGENT/foundation/MailReal-Desktop-Complete.html`):** Screens `9.1` (Send overview), `0.4` (Send pricing), `8.7` (Billing).

### 2.2 Critical Codebase Reality Check (Discrepancies vs. Task Description)
Inspection of the actual repository (`HEAD` `95d84ee` and `origin/main` `bb6197e`) revealed four major differences from the assumptions in the prompt's background paragraph:

| Area | Task Prompt Assumption | Actual Verified Codebase State | Plan Impact |
|---|---|---|---|
| `send_usage_daily` table & migration | Needs new migration | **Already exists** in `prisma/schema/send.prisma` (lines 211–222) and `prisma/migrations/20261130120000_send_messages_events_suppressions_usage/migration.sql` with exact PK `(tenant_id, day)`, `INTEGER UNSIGNED DEFAULT 0`, `CHECK >= 0` on all 4 counters, and FK `tenants(id) ON DELETE CASCADE`. | **No new migration is needed** for `send_usage_daily` (and zero schema change needed for overage idempotency or 13-month retention; see Section 7). |
| `billing/wallet/` | "still empty files filled by another task" | **Already fully implemented** (`wallet.service.ts`, `wallet.repository.ts`, `wallet.routes.ts`, `wallet.schemas.ts`, `WalletLedgerReason.overage`, and `walletRenewalDebitJob` in `billing.jobs.ts`). | Reuse `debitWallet`, `getWalletBalance`, `lockTenant`, and the exact all-or-nothing wallet-debit pattern from `walletRenewalDebitJob`. |
| Send entitlements in `catalog.seed.ts` | "no Send entitlement is seeded" | `send.log_retention_days` (`3 / 14 / 30 / 30`) and (on `origin/main`) `support.level` are **already seeded** for the 4 Send plans. | Add `send.monthly_messages` + `send_overage_1k` cleanly alongside the existing `SEND_ENTITLEMENTS` and `ADDONS` without disturbing them. |
| Daily counting (`send_usage_daily`) | "for every `send_events` row of type `sent`, `delivered`, `bounced` or `complained`, add 1" | **Already implemented** with two previously-approved design rules: (1) `sent` is incremented at **API acceptance** (`email.repository.ts#commitAcceptedMessages`, by unique recipients, synced with PQ-2 Redis daily quota + `send_quota_refunds`), NOT on `send_events(type='sent')`; (2) `delivered` / `bounced` (hard only per `send-events` D6) / `complained` are incremented in `event.service.ts#DeliveryResultService.applyInTransaction` (`D6u`: once per `(message_id, recipient, category)` at earliest UTC `occurred_at`, deduplicated by `UNIQUE (message_id, dedupe_key)`). | **Must NOT double-count `sent`** or break PQ-2 / `send-events` D6u; surfaced as **Decision Q1** below for explicit confirmation. |

### 2.3 Multi-Product Entitlement Discovery
In `src/modules/billing/entitlements/entitlement.service.ts`, `EntitlementService.resolve()` calls `findLiveSubscription(tx, tenantId)` which selects only a single subscription (`findFirst`, regardless of `product`). Consequently:
- A tenant with both a `workspace` subscription and a `send` subscription, OR a Send Free tenant with no `subscriptions` row for `product: "send"`, will not have `send.monthly_messages` populated in `entitlements_resolved` by `resolve()` alone.
- `send-events` already established the product-scoped precedent (`resolveSendLogRetentionDays` in `event.service.ts`): `getLivePlanCodeForProduct(tenantId, "send") ?? "send_free"` → `plan_entitlements`.
- To honor FR-PRC-03 **and** `entitlement_overrides` (e.g., enterprise custom monthly allowances) without breaking existing single-product tests in `entitlement.service.test.ts`, we should:
  1. Export a product-aware helper from `billing/index.ts` (`resolveProductEntitlement(tenantId, product, key, fallbackPlanCode)`): checks unexpired `entitlement_overrides` first (`source: "override"`), then the tenant's live `send` subscription plan's `plan_entitlements` (`source: "plan"`), falling back to `"send_free"` when no live `send` subscription exists.
  2. Keep `EntitlementService.resolve()` compatible with existing Workspace/Personal tests while ensuring that if a tenant has a live `send` subscription in addition to another product subscription, its `send.*` plan entitlements are also resolved into `entitlements_resolved` (subject to overrides).

### 2.4 Working Tree Hygiene Note
Current workspace is checked out on `feat/send-deliverability` (`95d84ee`) with 4 pre-existing modified files (`.gitignore`, `docs/postman/Mail-Real all team.postman.json`, `src/modules/send/emails/email.repository.ts`, `tests/integration/send/deliverability.integration.test.ts`). None of these will be touched during Stage 1. Before Stage 2 begins, we will report any working-tree impact when branching from fetched `origin/main` (`bb6197e`) per `TASK_INSTRUCTIONS.md` §8.

---

## 3. Confirmed Requirements, Proposed Decisions, and Unresolved Questions

### 3.1 Confirmed Requirements (BRD / Schema Lessons / Existing Code)
- **Plan monthly allowances (§12.4):** `send_free = 3,000` (with 100/day), `starter = 50,000`, `growth = 200,000`, `scale = 1,000,000`.
- **Add-on SKU (`Schema Lessons`):** `send_overage_1k`, `product: "send"`, `unit: "per_unit"`, provisional `priceMonthlyPiasters: 0n` (`// TODO(Q-01)`).
- **Money & VAT (BR-06, Architecture §12 & §15):** Integer piasters; VAT from `platform_settings` (`vat_rate`), saved on `invoices.vat_rate`; API money objects `{ amountPiasters, currency: "EGP" }`.
- **Module boundary (Architecture §5):** `send` calls `billing` strictly through `src/modules/billing/index.ts`; `billing` never queries `send_*` tables.
- **Invoice structure:** Invoice numbers via `generateInvoiceNumber()`, `invoice_lines` with `kind: "overage"`, `period_start`, `period_end`; never bill the same period twice.
- **Wallet debit (FR-BIL-06):** `wallet_ledger` row with `reason: "overage"` when paid from prepaid wallet.
- **Endpoints:**
  - Dashboard: `GET /api/v1/send/usage?month=YYYY-MM` (`owner`, `developer`).
  - Public: `GET /v1/stats?from&to` (API key with `full` scope).
- **Retention (§28):** Delete `send_usage_daily` rows older than 13 months via Send retention handler on `daily-retention-cleanup`.
- **Zero circular dependencies:** `npm run check:circular` must report `0` cycles.

### 3.2 Unresolved Questions & Proposed Decisions (Require User Confirmation)

#### Q1 — Daily Usage Counting Semantics (`sent` & `bounced`) vs. Existing `send-emails` / `send-events` Behavior
- **What is unclear:** The prompt says *"for every `send_events` row of type `sent`, `delivered`, `bounced` or `complained`, add 1 to the account's row for the UTC day of `occurred_at`."* However, the existing codebase already implements:
  1. `send_usage_daily.sent`: incremented at **API acceptance** (`email.repository.ts#commitAcceptedMessages`, by unique recipients on UTC acceptance day, decremented on same-day scheduled cancel via `send_quota_refunds`) — NOT on `send_events(type='sent')`. Incrementing again on `send_events(type='sent')` would double-count `sent` and corrupt PQ-2 daily quota reconciliation (`send-quota-reconcile`).
  2. `send_usage_daily.bounced`: incremented on **hard bounces only** (`send-events` decision D6 in `event.service.ts#usageCounterFor`); soft bounces are excluded from `send_usage_daily.bounced` (tracked in `send_health_daily.soft_bounced`).
  3. `delivered` / `bounced` / `complained`: incremented once per `(message_id, recipient, category)` at earliest `occurred_at` UTC day (`send-events` D6u), deduplicated by `UNIQUE (message_id, dedupe_key)`.
- **Options:**
  - **Option A (Recommended):** Keep existing `send-emails` PQ-2 (`sent` at acceptance by unique recipients, with scheduled-cancel refunds) and `send-events` D6/D6u (`delivered`, hard `bounced`, `complained` once per `(message_id, recipient, category)` on UTC `occurred_at`, deduplicated by `send_events` unique key). Add targeted Jest tests proving the exact prompt assertions (3 delivered events with 1 retried → `delivered = 3`; UTC `occurred_at` day attribution).
  - **Option B:** Keep `sent` at acceptance (preserving PQ-2), but expand `usageCounterFor` so **soft bounces** also increment `send_usage_daily.bounced` (reversing `send-events` D6).
  - **Option C:** Decouple `send_usage_daily.sent` from PQ-2 acceptance counting and increment it from `send_events(type='sent')` instead (requires re-architecting PQ-2 daily quota storage — high risk and breaking for existing tests).
- **Recommendation:** **Option A** (preserves all approved invariants in `send-emails` and `send-events` with zero regressions).

#### Q2 — Entitlement Key Name (`§27` has no Send key)
- **What is unclear:** Official entitlement key name for monthly Send message allowance.
- **Options:**
  - **Option A (Recommended):** `send.monthly_messages` (`valueType: "int"`, `unit: "messages/month"`), matching `Schema_Guides/Schema_send` and existing `send.log_retention_days`.
  - **Option B:** `send.messages_per_month`.
- **Recommendation:** **Option A** (`send.monthly_messages`).

#### Q3 — Behavior When an Account Reaches Its Monthly Message Limit
- **What is unclear:** §12.4 gives `send_free` 3,000 messages/month (100/day) and charges overage per extra 1,000 messages, without explicitly stating whether `send_free` is hard-blocked or allowed to go over into paid overage.
- **Why it matters:** Controls whether Free accounts (which typically have no billing profile / payment method) can accrue unpaid overage debt, and whether Paid accounts continue sending smoothly into billable overage.
- **Options:**
  - **Option A (Recommended):**
    - **`send_free` (no live paid Send subscription):** **Hard-block** once month-to-date sent reaches `send.monthly_messages` (`3,000`), returning `429 MONTHLY_LIMIT_EXCEEDED` with `Retry-After` until next UTC month start (and partial admission in `POST /v1/emails/batch` matching daily-limit batch semantics). Enforced fast via Redis monthly counter + authoritative MySQL guard inside `commitAcceptedMessages`.
    - **Paid Send plans (`starter`, `growth`, `scale`):** **Allow overage** past the monthly included messages (still subject to deliverability tier `daily_limit` and account status/pause); excess messages are tracked and billed as `send_overage_1k`.
  - **Option B:** Hard-block **all** plans at the monthly limit unless prepaid wallet covers the overage. (Risk: breaks transactional sending mid-month for paid customers who don't use the optional wallet.)
  - **Option C:** Allow `send_free` to go over and bill Free overage. (Risk: uncollectible micro-invoices for Free tenants without billing profiles.)
- **Recommendation:** **Option A**.

#### Q4 — Overage Billing Schedule, Period Definition, Unit Rounding, and Wallet Settlement
- **What is unclear:**
  1. **When** the overage line is billed (dedicated period-end overage invoice vs. attached to next renewal invoice).
  2. **Period boundary** (completed UTC calendar month `YYYY-MM-01..YYYY-MM-lastDay` vs. subscription billing period `currentPeriodStart..currentPeriodEnd`).
  3. **Rounding** for partial 1,000-message blocks (`Math.ceil(overageMessages / 1000)` vs. `Math.floor`).
  4. **Wallet payment rule** (all-or-nothing vs. partial wallet debit + Kashier remainder).
  5. **Provisional `0`-piaster price behavior (Q-01):** Whether to still create an invoice with `amountPiasters = 0` (status `paid`) or skip invoicing when unit price is `0`.
- **Why it matters:** Note that `renewalInvoiceJob` creates renewal invoices **7 days before** period end (too early to know final overage), yearly subscriptions don't renew for 11 months, cancelled subscriptions have no next renewal invoice, and `subscriptions` overwrites `currentPeriodStart`/`currentPeriodEnd` on renewal (no historical period table exists).
- **Options:**
  - **Option A (Recommended):**
    1. **Dedicated period-end overage job** (`send-overage-billing`, daily at `01:30 UTC` on `maintenance` queue, single-runner via `withSendSystemLock`), billing **completed UTC calendar months** (`previousMonthStart..previousMonthEnd`, matching `GET /api/v1/send/usage?month=YYYY-MM` and working uniformly for monthly, yearly, and cancelling subscriptions).
    2. **Rounding:** `Math.ceil(overageMessages / 1000)` (e.g., 1–1,000 extra messages = 1 unit; 1,001 = 2 units).
    3. **Standalone overage invoice** created by `billing/index.ts#billSendOverage(...)` with `invoice_lines(kind='overage', period_start, period_end)`, `order_snapshot.action = 'send_overage'`, VAT from `platform_settings` (`vat_rate`), and tenant-locked idempotency guard (`kind = 'overage'` + `(periodStart, periodEnd)` on non-void invoice for the tenant → no-op if already billed).
    4. **Wallet debit (FR-BIL-06):** All-or-nothing (exact same rule as `walletRenewalDebitJob` R2): if `walletBalance >= totalPiasters` and `totalPiasters > 0`, debit wallet inside the same transaction (`reason: "overage"`, `Payment(method='prepaid_balance', status='succeeded')`, invoice `status: "paid"`). Otherwise leave invoice `open`, open a Kashier session (best-effort post-commit), and let the customer pay via `POST /api/v1/billing/invoices/:id/pay` (and exclude `send_overage` invoices from `findExpiredOpenInvoices` auto-voiding).
    5. **Provisional `0`-piaster price (Q-01):** Still create the `invoice` + `invoice_lines(kind='overage', quantity=overageUnits, unitPricePiasters=0, amountPiasters=0)` marked `paid` immediately (no Kashier session, no 0-amount wallet debit), so overage metering and idempotency work end-to-end even while Q-01 pricing is `0`, and automatically charge real money the moment staff sets a non-zero price in the catalog.
  - **Option B:** Bill overage only at subscription `currentPeriodEnd` (more fragile on renewal roll-over and delays overage billing by up to 12 months on yearly plans).
  - **Option C:** Skip creating an invoice when `send_overage_1k` unit price is `0` (hides overage records while Q-01 is pending).
- **Recommendation:** **Option A** (all 5 sub-points).

---

## 4. Existing Functionality & Components to Reuse

| Component | Location | How We Reuse It |
|---|---|---|
| `send_usage_daily` model & CHECKs | `prisma/schema/send.prisma`, `20261130120000_...` | Read daily rows, aggregate monthly totals, prune rows > 13 months old. |
| Delivery result atomic counter upsert | `src/modules/send/events/event.service.ts`, `event.repository.ts` | Already updates `delivered`, `bounced`, `complained` with `UNIQUE (message_id, dedupe_key)` dedupe and ascending-day locks. |
| PQ-2 daily quota & acceptance counter | `src/modules/send/tiers/tier.service.ts`, `quota-lua.ts`, `email.repository.ts` | Mirror the exact Redis Lua + simulator + DB snapshot hydration pattern for monthly usage counters (fast `< 300ms` request path). |
| Product-scoped live plan lookup | `src/modules/billing/index.ts#getLivePlanCodeForProduct` | Resolve tenant's live Send plan (`send_free` fallback). |
| Catalog quote engine | `src/modules/catalog/index.ts#quote` | Price `send_overage_1k` units (respecting `price_changes` as of date and `vat_rate` from `platform_settings`) for both `GET /api/v1/send/usage` estimates and `billSendOverage`. |
| Invoice creation & numbering | `src/modules/billing/payments/payment.repository.ts` (`generateInvoiceNumber`, `createDraftInvoice`), `payment.service.ts#openSessionForInvoice` | Allocate `INV-YYYYMMDD-XXXXXXXX` numbers, persist `invoices` + `invoice_lines`, and open Kashier payment sessions when unpaid by wallet. |
| Prepaid wallet ledger & locking | `src/modules/billing/wallet/wallet.service.ts` (`lockTenant`, `getWalletBalance`, `debitWallet`), `billing.jobs.ts#walletRenewalDebitJob` pattern | Atomic tenant-locked all-or-nothing wallet debit with `reason: "overage"`, `prepaid_balance` payment row, and audit entry. |
| Invoice PDF & payment notifications | `src/modules/billing/kashier-webhooks/kashier-webhook.jobs.ts` (`enqueueInvoicePdfGenerateJob`, `notifyPaymentOutcome`) | Generate invoice PDF and notify owner on wallet-paid or Kashier-paid overage invoices. |
| Single-runner job lock | `src/modules/send/send.jobs.ts#withSendSystemLock` | Guard `runSendUsageRetention` and `runSendOverageBilling` via `system_locks` `FOR UPDATE NOWAIT`. |
| Auth, status, role, scope, validation middleware | `requireAuth`, `requireStatus`, `requireRole`, `apiKeyAuth`, `apiKeyRateLimiter`, `requireScope`, `validate` | Reuse exact middleware chains from `event.routes.ts`, `tier.routes.ts`, and `email.routes.ts`. |
| Money & UTC date utilities | `src/core/utils/money.ts` (`toMoney`, `calcVat`, `calcVatBigInt`, `bigintToPiasters`), `src/core/utils/dates.ts` | Exact integer-piaster math and UTC date/month arithmetic. |

---

## 5. Files / Modules to Create or Modify and Their Responsibilities

### 5.1 New Files to Create
1. **`src/modules/send/events/usage.schemas.ts`**
   - Zod `.strict()` query schemas:
     - `sendUsageQuerySchema`: `{ month?: YYYY-MM }` (validates real month `01..12`; defaults to current UTC month).
     - `publicStatsQuerySchema`: `{ from?: YYYY-MM-DD, to?: YYYY-MM-DD }` (validates real calendar dates, `from <= to`, max range 400 days; defaults to last 30 UTC days).
2. **`src/modules/send/events/usage.repository.ts`**
   - Tenant-scoped `send_usage_daily` queries:
     - `findDailyRowsForRange(tenantId, fromDay, toDay)` (`ORDER BY day ASC`).
     - `sumSentForRange(tenantId, fromDay, toDay)` (for monthly hydration, usage summary, and period overage calculation).
     - `deleteUsageOlderThanMonths(tenantId, months, batchSize)` / `deleteUsageOlderThanCutoffBatch(cutoffDay, batchSize)` (bounded batch deletion of `day < cutoffDay` for 13-month retention).
3. **`src/modules/send/events/usage.service.ts`**
   - `SendUsageService`:
     - `getDashboardUsage(ctx, query)`: computes month bounds (`YYYY-MM-01` .. month end), reads `send_usage_daily` rows, resolves plan code + `send.monthly_messages` via `billing/index.ts`, computes `sentThisMonth`, `overageMessages`, `overageUnits = Math.ceil(overageMessages / 1000)`, calls `catalog/index.ts#quote` for estimated overage pricing (`unitPrice`, `subtotal`, `vatRate`, `vat`, `total` in `{ amountPiasters, currency: "EGP" }`), returns summary + daily rows.
     - `getPublicStats(ctx, query)`: resolves UTC `[from, to]` range (default last 30 UTC days), reads tenant-scoped `send_usage_daily` rows, returns `{ from, to, totals, days }`.
     - `resolveMonthlyQuotaPolicy(tenantId)`: resolves `{ planCode, monthlyLimit, enforceHardCap }` (`enforceHardCap = true` for `send_free` / no paid Send subscription; `false` for paid Send plans per Decision Q3).
     - `runUsageRetention()`: deletes `send_usage_daily` rows older than 13 UTC months in bounded batches within a time budget.
     - `runOverageBilling(now?)`: for the completed previous UTC calendar month `[periodStart, periodEnd]`, iterates paid Send subscriptions (via `billing/index.ts`), sums `send_usage_daily.sent` per tenant for `[periodStart, periodEnd]`, resolves monthly allowance, calculates `overageUnits`, and calls `billing/index.ts#billSendOverage(...)` when `overageUnits > 0`.
4. **`src/modules/send/events/usage.controller.ts`**
   - `getSendUsageController` (`GET /api/v1/send/usage`) — wraps `{ data: ... }` matching `sendLogRoutes` (`event.controller.ts`), or matches dashboard convention (verified against `event.controller.ts` & `tier.controller.ts`).
   - `getPublicStatsController` (`GET /v1/stats`) — unwrapped JSON matching `GET /v1/emails` & `GET /v1/emails/:id`.
5. **`src/modules/send/events/usage.routes.ts`**
   - `sendUsageRoutes`: `GET /` with `requireAuth`, `requireStatus("full")`, `requireRole("owner", "developer")`, `validate({ query: sendUsageQuerySchema })`.
   - `publicStatsRoutes`: `GET /` with `apiKeyAuth`, `apiKeyRateLimiter()`, `requireStatus("read-only")`, `requireScope("full")`, `validate({ query: publicStatsQuerySchema })`.
6. **`src/modules/billing/overage/overage.service.ts`**
   - Owns all billing-side overage invoicing & wallet settlement (zero imports of `send/*`; never reads `send_*` tables):
     - `billSendOverage(input, deps?)`:
       1. Validates `overageUnits >= 1`, `periodStart <= periodEnd`.
       2. Prices `overageUnits` of `send_overage_1k` via `catalog/index.ts#quote` (`asOfDate: periodEnd`, `isRenewal: true` so eligibility/price changes resolve consistently) — extracts the `send_overage_1k` addon line + `vatRate`, computes `vatPiasters = calcVatBigInt(subtotalPiasters, vatRate)`, `totalPiasters = subtotalPiasters + vatPiasters`.
       3. Runs atomic `$transaction`:
          - `lockTenant(tx, tenantId)` (`SELECT id FROM tenants WHERE id = ? FOR UPDATE`).
          - Checks `invoiceRepository.findExistingOverageInvoice(tx, tenantId, periodStart, periodEnd)` (non-void invoice having an `invoice_lines` row with `kind = 'overage'`, `period_start = periodStart`, `period_end = periodEnd`). If present → returns `{ outcome: "already_billed", invoiceId }`.
          - Loads `billingProfile` (if absent, logs warning + alert and returns `{ outcome: "skipped_no_billing_profile" }`).
          - Creates invoice via `paymentRepository.createDraftInvoice(tx, ...)` with `status: totalPiasters === 0n ? "paid" : "open"`, `issuedAt: now`, `paidAt: totalPiasters === 0n ? now : null`, `orderSnapshot: { version: 1, action: "send_overage", subscriptionId, product: "send", addonCode: "send_overage_1k", overageUnits, overageMessages, includedMessages, totalSent, periodStart, periodEnd }`, and one `invoice_lines` row (`kind: "overage"`, `description: "send_overage_1k"`, `quantity: overageUnits`, `unitPricePiasters`, `amountPiasters`, `periodStart`, `periodEnd`).
          - If `totalPiasters > 0n`, checks `getWalletBalance(tx, tenantId)`. If `balance >= totalPiasters`:
            - Inserts `payments` row (`method: "prepaid_balance"`, `status: "succeeded"`, `amountPiasters: totalPiasters`, `kashierTransactionId: "wallet:" + invoice.id`, `paidAt: now`).
            - Calls `debitWallet(tx, { tenantId, amountPiasters: totalPiasters, reason: "overage", invoiceId: invoice.id, paymentId: payment.id, ctx })`.
            - Marks invoice `status: "paid"`, `paidAt: now`.
            - Records `outbox.add(tx, "billing.payment_succeeded", ...)`.
       4. Post-commit:
          - If paid by wallet (or zero-total): enqueues `invoice-pdf-generate`; if paid by wallet, sends `notifyPaymentOutcome(..., "succeeded")`.
          - If still `open` (`totalPiasters > 0n` and insufficient wallet balance): best-effort opens Kashier payment session via `paymentService.openSessionForInvoice(...)` so `payUrl` is immediately ready (and customer can always refresh via `POST /api/v1/billing/invoices/:id/pay`).
     - `listPaidSendSubscriptionsForOverage(periodStart, periodEnd)`: returns `{ tenantId, subscriptionId, planId }[]` from `billing.subscriptions` where `product = 'send'` and subscription was live during the period (excluding `trialing`, `ended` before `periodStart`, and `send_free`).
7. **Tests (new test files):**
   - `src/modules/send/events/usage.service.test.ts`
   - `src/modules/send/events/usage.routes.test.ts`
   - `src/modules/billing/overage/overage.service.test.ts`

### 5.2 Existing Files to Modify
1. **`prisma/seed/catalog.seed.ts`** (+ `prisma/seed/seed.test.ts` assertions):
   - Add `send.monthly_messages` to `ENTITLEMENT_KEYS`.
   - Add `"send.monthly_messages"` to `SEND_ENTITLEMENTS` (`send_free: "3000"`, `starter: "50000"`, `growth: "200000"`, `scale: "1000000"`).
   - Add `send_overage_1k` (`product: "send"`, `unit: "per_unit"`, `priceMonthlyPiasters: 0n`, `// TODO(Q-01)`) to `ADDONS`.
2. **`src/modules/billing/entitlements/entitlement.service.ts`** & **`src/modules/billing/index.ts`**:
   - Export `resolveProductEntitlement(tenantId, product, key, fallbackPlanCode)` (checks unexpired `entitlement_overrides` → live product subscription's `plan_entitlements` → `fallbackPlanCode` plan entitlements).
   - Export `billSendOverage`, `listPaidSendSubscriptionsForOverage`, and their input/result types from `src/modules/billing/index.ts` (keeping `billing/index.ts` cycle-free!).
3. **`src/modules/billing/payments/payment.repository.ts`** & **`order-snapshot.schema.ts`**:
   - Add `"overage"` to `CreateCheckoutInvoiceLine["kind"]`.
   - Add `sendOverageOrderSnapshotSchema` (`action: "send_overage"`) to `orderSnapshotSchema` union.
4. **`src/modules/billing/invoices/invoice.repository.ts`**:
   - Add `findExistingOverageInvoice(tx, tenantId, periodStart, periodEnd)`.
   - Add `isSendOverageInvoiceSnapshot(orderSnapshot)` and exclude `send_overage` invoices from `findExpiredOpenInvoices` (just like `renewal` invoices, so unpaid overage invoices stay payable via `POST /api/v1/billing/invoices/:id/pay`).
5. **`src/modules/billing/kashier-webhooks/kashier-webhook.jobs.ts`**:
   - Handle `snapshot.action === "send_overage"` in `handlePaySucceeded`: records payment, marks invoice `paid`, emits `billing.payment_succeeded` outbox, enqueues PDF generation, sends payment-succeeded notification, marks webhook processed (no subscription period mutation).
6. **`src/modules/send/tiers/quota-lua.ts`** & **`src/modules/send/tiers/tier.service.ts`**:
   - Add fast Redis monthly usage counter helpers (`send:quota:monthly:{tenantId:YYYY-MM}`, TTL 35 days, lazy hydration from `SUM(sent)` in `send_usage_daily`, atomic reserve/commit/release/refund for hard-capped Free accounts, lightweight `INCRBY`/`DECRBY` for paid accounts).
7. **`src/modules/send/emails/email.repository.ts`** & **`email.service.ts`**:
   - In `email.service.ts` (`executeSingleSend` & `sendBatch`): check monthly quota policy (fast Redis check `< 300ms`; hard-block `send_free` with `429 MONTHLY_LIMIT_EXCEEDED` + `Retry-After` to next UTC month start; allow paid plans into overage and update monthly counter).
   - In `email.repository.ts#commitAcceptedMessages`: accept optional `monthlyLimit?: number | null` and `monthRange?: { start: string; end: string }`; when `monthlyLimit` is set (Free hard-cap), acquire `send_accounts FOR UPDATE` at step 0 and assert `SUM(sent for month) + quotaUnits <= monthlyLimit` before incrementing `send_usage_daily.sent`, throwing `MonthlyQuotaGuardRejectedError` on breach.
8. **`src/modules/send/send.router.ts`**, **`src/modules/send/public-api.router.ts`**, **`src/modules/send/index.ts`**:
   - Mount `sendRouter.use("/usage", sendUsageRoutes)` → `GET /api/v1/send/usage`.
   - Mount `publicApiRouter.use("/stats", publicStatsRoutes)` → `GET /v1/stats`.
   - Export new usage/overage/retention functions from `src/modules/send/index.ts`.
9. **`src/modules/send/send.jobs.ts`**, **`src/core/queue/schedules.ts`**, **`src/apps/worker.ts`**:
   - Export `runSendUsageRetention` (lock `send_usage_retention`) and invoke it in `daily-retention-cleanup` (`0 2 * * *` UTC) alongside `runSendLogRetention`.
   - Export `runSendOverageBilling` (`SEND_OVERAGE_BILLING_JOB = "send-overage-billing"`, lock `send_overage_billing`) and register daily schedule (`30 1 * * *` UTC on `maintenance` queue) + dispatch in `worker.ts`.
10. **`src/core/errors/error-codes.ts`**, **`messages.en.ts`**, **`messages.ar.ts`**:
    - Add `MONTHLY_LIMIT_EXCEEDED` (`429`) with AR/EN localized messages.
11. **`src/modules/send/events/event.service.test.ts`** (or dedicated usage/counting test):
    - Ensure explicit test coverage for 3 delivered events with 1 processed twice → `delivered = 3` and UTC `occurred_at` day attribution.

---

## 6. Integrations and Dependencies

```mermaid
flowchart LR
  SendAPI["send/events/usage.routes & email.service"] --> SendUsage["send/events/usage.service"]
  SendUsage --> BillingIndex["billing/index.ts"]
  SendUsage --> CatalogIndex["catalog/index.ts"]
  SendJobs["send/send.jobs.ts (overage & retention)"] --> SendUsage
  BillingIndex --> OverageSvc["billing/overage/overage.service"]
  OverageSvc --> CatalogIndex
  OverageSvc --> WalletSvc["billing/wallet/wallet.service"]
  OverageSvc --> PaymentRepo["billing/payments/payment.repository"]
  OverageSvc --> InvoiceRepo["billing/invoices/invoice.repository"]
```

- **Strict Architecture §5 Compliance:**
  - `send` imports ONLY from `src/modules/billing/index.ts` and `src/modules/catalog/index.ts`.
  - `billing` NEVER imports from `src/modules/send/` and NEVER queries `send_usage_daily`, `send_accounts`, `send_messages`, or `send_events`.
  - `billing/overage/overage.service.ts` does NOT import `identity/index.ts` or `storage/index.ts` (uses `identity/audit/audit.service.js` directly like `wallet.service.ts`, and `billing/invoices/invoice-pdf.jobs.ts` / `queues.billing` without importing `kashier-webhook.jobs.ts` into `billing/index.ts` — **critical!** Let's keep `enqueueInvoicePdfGenerateJob` / notification helper cycle-free by using `queues.billing.add("invoice-pdf-generate", ...)` directly or via a small cycle-free helper so `billing/index.ts` NEVER pulls in `kashier-webhook.jobs.ts`, which imports `identity/index.ts`!).
- **Cycle Verification:** `npm run check:circular` (`madge --circular --extensions ts src`) will be run in Stage 2 and must report `0` cycles.

---

## 7. Database and Prisma Schema Changes

- **No Prisma schema changes or SQL migrations are required** under the recommended plan:
  - `send_usage_daily` already exists in `prisma/schema/send.prisma` and `prisma/migrations/20261130120000_send_messages_events_suppressions_usage/migration.sql` with:
    - `PRIMARY KEY (tenant_id, day)`
    - `sent`, `delivered`, `bounced`, `complained` (`INTEGER UNSIGNED NOT NULL DEFAULT 0`)
    - `CHECK (sent >= 0)`, `CHECK (delivered >= 0)`, `CHECK (bounced >= 0)`, `CHECK (complained >= 0)`
    - `FOREIGN KEY (tenant_id) REFERENCES tenants(id) ON DELETE CASCADE`
  - `invoice_lines` already has `kind` enum containing `overage`, plus `period_start` (`DATE`) and `period_end` (`DATE`).
  - `wallet_ledger` already has `reason` enum containing `overage`, `invoice_id`, `payment_id`, and `balance_after_piasters`.
  - `addons` already has `unit` enum containing `per_unit`.
- **Seed Source Changes (Stage 2 source edit only — NOT executed in Stage 1 or Stage 2):**
  - `prisma/seed/catalog.seed.ts`: add `send.monthly_messages` entitlement key + per-plan values for `send_free`, `starter`, `growth`, `scale`, and `send_overage_1k` add-on (using create-if-missing `update: {}` upserts matching `seed.test.ts`).
- **Deferred DB Execution:** Running `npm run db:seed` (and any real MySQL/Redis integration tests) is forbidden in Stage 1 and Stage 2 and must wait for a separately approved Pre-PR Verification Gate or Stage 4.

---

## 8. API Endpoints and Validation Changes

### 8.1 Dashboard Usage — `GET /api/v1/send/usage`
- **Auth & Guards:** `requireAuth` → `requireStatus("full")` → `requireRole("owner", "developer")` → `validate({ query: sendUsageQuerySchema })`.
- **Query Params (`.strict()`):**
  - `month` *(optional)*: `YYYY-MM` regex `/^\d{4}-(0[1-9]|1[0-2])$/`; defaults to current UTC month.
- **Success Response (`200 OK`):**
  ```json
  {
    "data": {
      "month": "2026-12",
      "periodStart": "2026-12-01",
      "periodEnd": "2026-12-31",
      "planCode": "starter",
      "monthlyLimit": 50000,
      "hardCap": false,
      "sentThisMonth": 52400,
      "remainingIncluded": 0,
      "overageMessages": 2400,
      "overageUnits": 3,
      "estimatedOverage": {
        "addonCode": "send_overage_1k",
        "unitPrice": { "amountPiasters": 0, "currency": "EGP" },
        "subtotal": { "amountPiasters": 0, "currency": "EGP" },
        "vatRate": 14,
        "vat": { "amountPiasters": 0, "currency": "EGP" },
        "total": { "amountPiasters": 0, "currency": "EGP" }
      },
      "totals": {
        "sent": 52400,
        "delivered": 51900,
        "bounced": 120,
        "complained": 4
      },
      "days": [
        { "day": "2026-12-01", "sent": 1800, "delivered": 1785, "bounced": 4, "complained": 0 }
      ]
    }
  }
  ```
- **Errors:** `401 UNAUTHENTICATED`, `403 FORBIDDEN` (wrong role or restricted status), `422 VALIDATION_FAILED` (invalid `month` or unknown query params).

### 8.2 Public Stats — `GET /v1/stats`
- **Auth & Guards:** `apiKeyAuth` → `apiKeyRateLimiter()` → `requireStatus("read-only")` → `requireScope("full")` → `validate({ query: publicStatsQuerySchema })`.
- **Query Params (`.strict()`):**
  - `from` *(optional)*: `YYYY-MM-DD` (valid UTC calendar date).
  - `to` *(optional)*: `YYYY-MM-DD` (valid UTC calendar date).
  - Defaults: if both omitted → last 30 UTC days (`to = today`, `from = today - 29d`); if only `from` → `to = today`; if only `to` → `from = to - 29d`.
  - Validation: `from <= to` and span ≤ 400 days (`422 VALIDATION_FAILED` otherwise).
- **Success Response (`200 OK`):**
  ```json
  {
    "from": "2026-11-07",
    "to": "2026-12-06",
    "totals": {
      "sent": 12500,
      "delivered": 12310,
      "bounced": 45,
      "complained": 2
    },
    "days": [
      { "day": "2026-12-01", "sent": 420, "delivered": 415, "bounced": 2, "complained": 0 }
    ]
  }
  ```
- **Errors:** `401 UNAUTHENTICATED` (missing/invalid/revoked API key), `403 FORBIDDEN` (`send_only` key or suspended/deleted account), `422 VALIDATION_FAILED` (invalid dates, `from > to`, range > 400 days, unknown params), `429 RATE_LIMIT_EXCEEDED`.

### 8.3 Existing Send Endpoints Affected (Monthly Limit Enforcement)
- `POST /v1/emails` and `POST /v1/emails/batch`:
  - For hard-capped Free accounts (`send_free`), exceeding `send.monthly_messages` returns `429 MONTHLY_LIMIT_EXCEEDED` with `Retry-After` (seconds until next UTC month start) and `{ monthlyLimit, currentMonthlyUsage, retryAfterSeconds }`. For `POST /v1/emails/batch`, accepts items fitting inside both daily and monthly remaining quota and rejects excess items with `429 MONTHLY_LIMIT_EXCEEDED` (`207 Multi-Status` + `Retry-After`).

---

## 9. Authentication, Authorization, Security, and Tenant Isolation

- **Dashboard Usage (`GET /api/v1/send/usage`):** Session JWT (`requireAuth`), `requireStatus("full")`, `requireRole("owner", "developer")`. `tenantId` is taken strictly from `req.ctx.actor.tenantId` (never from query/body).
- **Public Stats (`GET /v1/stats`):** API key auth (`apiKeyAuth`), per-key rate limiter (`apiKeyRateLimiter`), `requireStatus("read-only")`, `requireScope("full")`. Rejects `send_only` keys with `403 FORBIDDEN`. `tenantId` comes strictly from the authenticated API key's tenant.
- **Database Scoping:** Every query against `send_usage_daily`, `subscriptions`, `invoices`, `invoice_lines`, and `wallet_ledger` explicitly filters by `tenant_id = ${tenantId}` (parameterized `Prisma.sql` / Prisma `where: { tenantId }`). Cross-tenant data is never returned.
- **No Raw SQL Interpolation:** All raw SQL uses `Prisma.sql` parameter bindings; zero string concatenation.
- **Sensitive Data Hygiene:** Never log API keys, Kashier secrets, or card tokens; `prepaid_balance` internal `wallet:<invoiceId>` references remain hidden by `invoice.service.ts`.
- **Audit Logging:** `debitWallet` records `billing.wallet_debited` (with `reason: "overage"`); `billSendOverage` records `billing.overage_invoice_created` in `audit_log` inside the invoice transaction.

---

## 10. Concurrency Risks, Invariants, Locking (`L1` → `L8`), Constraints, and Retry Strategy

*(Note: Mail's `L1`–`L8` mailbox/domain lock hierarchy does not intersect Send/Billing tables. Below are the Send & Billing shared resources, invariants, and lock orders.)*

| Shared Resource & Invariant | Possible Race Condition | Rows Locked & Order | DB Constraints & Retry/Idempotency Strategy |
|---|---|---|---|
| `send_usage_daily` delivery counters (`delivered`, `bounced`, `complained`) — each delivery event counted once | Duplicate webhook/adapter result or BullMQ retry running concurrently | `send_messages (PK FOR UPDATE)` → `send_events` → `suppressions` → `send_usage_daily (ascending day X-first upsert)` | `UNIQUE (message_id, dedupe_key)` on `send_events` + `CHECK >= 0` on all 4 counters; `withDeadlockRetry` (3 attempts) on InnoDB 1213/1205. |
| Free-plan monthly quota (`SUM(sent for month) <= 3,000`) | Concurrent `POST /v1/emails` or `batch` requests, including across a UTC midnight boundary within the same month | `send_accounts (FOR UPDATE)` → `send_idempotency` → `send_messages` → `send_usage_daily (X-first upsert)` (strictly preserves existing `commitAcceptedMessages` lock order where `send_accounts` is step 0) | Fast Redis atomic pre-check + authoritative DB transaction guard inside `commitAcceptedMessages`; `CHECK (sent >= 0)`. Zero extra gap locks on `send_usage_daily`. |
| Overage billing per `(tenantId, periodStart, periodEnd)` — never billed twice | Overlapping cron ticks, worker restart, or manual retry calling `billSendOverage` simultaneously | `tenants (id FOR UPDATE)` (exact same lock acquired by `debitWallet` and `walletRenewalDebitJob`) | Under `tenants FOR UPDATE`, check existing non-void `invoice_lines(kind='overage', period_start, period_end)` for `tenantId`; duplicate call returns `{ outcome: "already_billed" }` without creating a second invoice or debiting twice. |
| Prepaid wallet balance (`balance_after_piasters >= 0`) | Concurrent renewal debit + overage debit + top-up credit for the same tenant | `tenants (id FOR UPDATE)` (acquired before reading latest `wallet_ledger` row and inserting debit) | Reuses `debitWallet` which locks `tenants FOR UPDATE`, enforces `balanceAfter >= 0n`, and rolls back transaction atomically if insufficient (all-or-nothing). |
| 13-month usage retention & overage billing | Multiple workers executing `daily-retention-cleanup` or `send-overage-billing` simultaneously | `system_locks (name FOR UPDATE NOWAIT)` via `withSendSystemLock` | Single-runner lock skips overlapping runs; 13-month cutoff is far older than any active/completed billing month; batched `DELETE ... LIMIT N` is naturally idempotent on retry. |

---

## 11. Error Handling, Logging, and Background-Job Behavior

### 11.1 Background Jobs
1. **`daily-retention-cleanup` (`0 2 * * *` UTC, `QUEUE_NAMES.MAINTENANCE`, existing schedule):**
   - Calls `runSendLogRetention()` (unchanged) followed by `runSendUsageRetention()`.
   - `runSendUsageRetention()`: acquires `withSendSystemLock("send_usage_retention", ...)`, computes `cutoffDay` = `UTC_DATE() - 13 months` (via `addMonthsClampedUtc(startOfDayUtc(now), -13)` formatted `YYYY-MM-DD`), iterates Send tenants (cursor-paginated from `send_accounts`, using PK `(tenant_id, day)`), deletes `send_usage_daily` rows where `day < cutoffDay` in bounded batches of `1,000` within a wall-clock budget, logs `{ tenants, rowsDeleted, cutoffDay }` as `send_usage_retention_run`.
2. **`send-overage-billing` (`30 1 * * *` UTC, `QUEUE_NAMES.MAINTENANCE`, new schedule):**
   - Calls `runSendOverageBilling()`.
   - Acquires `withSendSystemLock("send_overage_billing", ...)`.
   - Computes completed previous UTC calendar month `[periodStart, periodEnd]`.
   - Lists paid Send subscriptions from `billing/index.ts#listPaidSendSubscriptionsForOverage(periodStart, periodEnd)`.
   - Per tenant (isolating per-tenant errors so one failure never aborts the sweep):
     - Sums `send_usage_daily.sent` for `[periodStart, periodEnd]`.
     - Resolves `send.monthly_messages` via `billing/index.ts`. If missing/invalid, logs warning + alert `send_overage_entitlement_missing` and skips (fail-closed).
     - If `totalSent > includedMessages`, computes `overageUnits = Math.ceil((totalSent - includedMessages) / 1000)` and calls `billing/index.ts#billSendOverage(...)`.
   - Logs `{ periodStart, periodEnd, checked, billed, alreadyBilled, paidByWallet, openedForPayment, skipped, failed }` as `send_overage_billing_run`.

### 11.2 Error Handling & Resilience
- **Catalog quote / setting failure:** Fails closed (`CONFIGURATION_ERROR` / `NOT_FOUND` propagated cleanly through `AppError` and global error handler).
- **Post-commit side effects in `billSendOverage`** (Kashier session open, PDF enqueue, owner notification): wrapped in `try/catch` + `logger.warn` so a transient gateway/queue error never rolls back a committed invoice or wallet debit; unpaid invoices can always open a session on demand via `POST /api/v1/billing/invoices/:id/pay`.
- **Redis outage on monthly quota check:** For hard-capped Free accounts, fail closed with `503 SERVICE_UNAVAILABLE` matching `TierService.getReadyRedisOrThrow()`; for paid overage accounts, log warning and allow send (MySQL `send_usage_daily.sent` remains the authoritative source of truth for usage and billing!).

---

## 12. Automated Testing Strategy

### 12.1 Unit & Route Tests (Permitted in Stage 2 — Jest, mocked DB/Redis/gateway)
1. **Counting & Idempotency (`src/modules/send/events/event.service.test.ts` + `usage.service.test.ts`):**
   - Three `delivered` events where one is processed twice → `send_usage_daily.delivered === 3`.
   - Event day follows `occurred_at` in UTC (e.g., `2026-12-01T23:59:59Z` vs `2026-12-02T00:00:01Z` land on separate UTC days).
2. **Usage Dashboard & Public Stats (`usage.service.test.ts`, `usage.routes.test.ts`):**
   - `GET /api/v1/send/usage?month=YYYY-MM` returns exact plan allowance (`send_free` 3k, `starter` 50k, `growth` 200k, `scale` 1M), `sentThisMonth`, `overageUnits`, estimated overage price from catalog quote (with VAT), and daily rows matching `send_usage_daily`.
   - `GET /v1/stats?from&to` returns daily rows & totals for `full`-scoped API key; rejects `send_only` key (`403`), missing/invalid key (`401`), invalid date or `from > to` or range > 400d (`422`).
   - Tenant isolation: tenant B never sees tenant A's usage or stats (`tenantId` always scoped from authenticated context).
   - RBAC: `owner` and `developer` allowed on `/api/v1/send/usage`; other roles (`member`, `billing`, `admin`) rejected with `403`.
3. **Monthly Limit Enforcement (`email.service.test.ts`, `tier.service.test.ts`):**
   - `send_free` blocked at 3,000/month with `429 MONTHLY_LIMIT_EXCEEDED` + `Retry-After` (single & batch partial admission).
   - Paid plan (`starter`) allowed past 50,000/month into overage.
4. **Overage Billing & Wallet Settlement (`overage.service.test.ts`, `usage.service.test.ts`):**
   - Account above plan (`52,400` on `starter` `50,000`) → `overageUnits = 3` → one `overage` invoice line with correct `quantity`, `unitPricePiasters`, `amountPiasters`, `periodStart`, `periodEnd`, and VAT from `platform_settings`.
   - Running the overage job a second time for the same period adds nothing (`outcome: "already_billed"`).
   - Account with sufficient wallet balance → debits wallet with `wallet_ledger.reason = "overage"`, creates `prepaid_balance` payment, marks invoice `paid`.
   - Account with insufficient wallet balance → no wallet debit, invoice remains `open`.
   - Provisional `0`-piaster `send_overage_1k` price → creates 0-total `paid` invoice line without opening Kashier session or debiting wallet.
   - Kashier webhook `action: "send_overage"` payment marks overage invoice `paid` cleanly.
5. **13-Month Retention (`usage.service.test.ts`, `send.jobs.test.ts`):**
   - Deletes `send_usage_daily` rows older than 13 months (`day < cutoffDay`) and preserves rows within 13 months (`day >= cutoffDay`).
   - Single-runner `system_locks` skips overlapping run.
6. **Catalog Seed Test (`prisma/seed/seed.test.ts`):**
   - Verifies `send.monthly_messages` entitlement key, 4 Send plan entitlement values, and `send_overage_1k` add-on are upserted with `update: {}`.

### 12.2 Permitted Offline Checks in Stage 2
- `npx prisma validate`
- `npm run check:circular` (must pass with `0` cycles)
- `npm run typecheck`
- `npm run lint`
- Targeted Jest suites (`usage`, `overage`, `event`, `email`, `tier`, `send.jobs`, `billing`, `seed`)

### 12.3 Blocked Checks (Require Separate Pre-PR Verification Gate or Stage 4)
- `npm run db:seed` against a real test database
- Live MySQL/Redis integration tests (`npm run test:integration:real`) verifying real `send_usage_daily` CHECK constraints, InnoDB locking, and real Redis Lua execution
- Stage 4 live HTTP E2E requests against a running Express API & worker

---

## 13. Documentation Deliverables (Stage 2)
1. **`AGENT/PR/send-usage-overage.md`** — Standardized 10-section PR description (without links to `IMPLEMENTATION_PLAN.md`).
2. **`AGENT/features/send-usage-overage/IMPLEMENTATION_REPORT.md`** — Full report including the 4 mandatory history sections (Q&A, Problems & Resolutions, Decisions & Changes History, All Changes & Modifications History).
3. **`AGENT/features/send-usage-overage/HANDOFF.md`** — Updated with verified post-Stage-2 state.
4. **`AGENT/api/testing/send-usage-stats-api.md`** (and `api-inventory.md` update if applicable) — Exact endpoint contracts for `GET /api/v1/send/usage` and `GET /v1/stats`.
5. **`AGENT/project-context/` updates** — Update `API_ARCHITECTURE.md`, `BACKGROUND_JOBS_AND_EVENTS.md`, `MODULE_DEPENDENCIES.md`, and `MODULE_CATALOG.md` to reflect the new routes, `billing/index.ts` overage export, and `send-overage-billing` / 13-month usage retention jobs.
6. **`docs/postman/Mail-Real all team.postman.json`** — Add `GET /api/v1/send/usage` and `GET /v1/stats` requests using existing `{{...}}` variables and validate JSON cleanly (`JSON.parse`).

---

## 14. Implementation Order and Dependencies

1. **Branch Setup (only after explicit Stage 1 approval):** Fetch `origin/main` and create user-named feature branch from `origin/main` (preserving all unrelated local work).
2. **Error Codes & Catalog Seeds:** Add `MONTHLY_LIMIT_EXCEEDED` (`error-codes.ts`, `messages.en.ts`, `messages.ar.ts`) and add `send.monthly_messages` + `send_overage_1k` to `prisma/seed/catalog.seed.ts` (+ update `seed.test.ts`).
3. **Billing Overage & Product Entitlement Boundary:**
   - Update `order-snapshot.schema.ts`, `payment.repository.ts`, `invoice.repository.ts`, `kashier-webhook.jobs.ts`.
   - Implement `src/modules/billing/overage/overage.service.ts` + product-scoped entitlement helper in `entitlement.service.ts`.
   - Export through `src/modules/billing/index.ts` and verify `npm run check:circular` stays at `0`.
4. **Send Usage Repository, Service, Schemas, Controller, Routes:**
   - Implement `usage.schemas.ts`, `usage.repository.ts`, `usage.service.ts`, `usage.controller.ts`, `usage.routes.ts`.
   - Mount `/usage` in `send.router.ts` and `/stats` in `public-api.router.ts`; export in `send/index.ts`.
5. **Fast Monthly Quota Enforcement (Free Hard-Cap / Paid Overage):**
   - Add Redis monthly counter helpers to `quota-lua.ts` / `tier.service.ts`.
   - Wire monthly quota check + Free MySQL guard into `email.service.ts` and `email.repository.ts`.
6. **Background Jobs & Worker Wiring:**
   - Wire `runSendUsageRetention` into `daily-retention-cleanup` and `runSendOverageBilling` into `send-overage-billing` (`send.jobs.ts`, `schedules.ts`, `worker.ts`).
7. **Tests & Offline Verification:**
   - Write/update all unit and route Jest suites; run `npx prisma validate`, `npm run check:circular`, `npm run typecheck`, `npm run lint`, and Jest suites.
8. **Documentation & Postman Collection:**
   - Update `docs/postman/Mail-Real all team.postman.json` (JSON-validated), project-context docs, API doc, `AGENT/PR/send-usage-overage.md`, `IMPLEMENTATION_REPORT.md`, and `HANDOFF.md`, then stop before any Git commit/push or DB operation.

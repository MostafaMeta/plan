# feat(send): monthly usage, message credits, usage warnings, stats & completed-month overage billing

**Branch:** `feat/send-usage-overage` → `main`
**Report:** `AGENT/features/send-usage-overage/IMPLEMENTATION_REPORT.md`
**References:** BRD v1.8 §12.4 (Send plans), FR-PRC-03, FR-BIL-06, BR-06 (VAT from settings), §14.3 (notifications), §25/§26/§27 (status, roles, entitlements), §28 (13-month usage retention), §31 (public API); Schema Lessons `send_usage_daily`, `catalog` (`send_free`/`starter`/`growth`/`scale`, `send_overage_1k`), `billing` (`invoice_lines`, `wallet_ledger`); confirmed decisions Q1–Q4, B1–B3, M1, Q-HIST-1, Q-HIST-2 (strict A2), C6.

> ⚠️ **Production-Readiness Notice:** migration `20261210120000_send_usage_overage` is **prepared, not applied**; `prisma generate` and the seeds have **not** been run. The `send_overage_1k` price (1 piaster = EGP 0.01 per 1,000 messages) is **provisional** pending BRD Q-01. All tests are mocked Jest tests — no real MySQL/Redis or HTTP E2E verification yet.

---

## 1. Overview & Scope
- **What & Why:**
  - Meter Send usage per UTC month and enforce the `send.monthly_messages` entitlement (Free 3,000 / Starter 50,000 / Growth 200,000 / Scale 1,000,000).
  - Let every Send customer (Free included) buy additional message credits (1 unit = 1,000 messages) by Wallet or Kashier; credits are independent lots valid for the purchase month + the next month, consumed oldest-first before the plan allowance.
  - Free stops at its limit (`429 MONTHLY_LIMIT_EXCEEDED`); paid plans continue and the completed month's overage is invoiced daily at 01:30 UTC.
  - Durable bilingual 80% / 100% warnings (email + in-app) to the Owner and active Developers.
  - Dashboard usage + public `/v1/stats`, and 13-month retention of `send_usage_daily`.
- **In Scope:** 4 new endpoints; monthly gate on `POST /v1/emails*`; credit lots & FIFO consumption; overage billing job; Billing plan history (strict A2); Send-only deferred plan changes (C6); wallet top-up for standalone Send Free tenants; seeds; Postman; docs.
- **Out of Scope / Deferred:** final commercial pricing (Q-01); a Redis monthly counter (the authoritative check is in MySQL — see §10); an override-revocation API (`revoked_at` column only); dunning for overage invoices (they stay `open` for `/invoices/:id/pay`); Stage 4 live verification.

## 2. How It Works (Backend Architecture & Flow)
- **Send acceptance (`POST /v1/emails`, `/batch`):**
  1. Pre-flight (`EmailService.preflightMonthly`): resolve the policy through `billing/index.ts#resolveProductEntitlement(tenant, "send", "send.monthly_messages", "send_free")`. For Free, compute `available = eligible credits + remaining included`; reject or partially admit (batch prefix) **before** reserving the daily quota.
  2. Acceptance transaction (`email.repository.ts#commitAcceptedMessages`), DB-authoritative: `send_accounts FOR UPDATE` → consume eligible credit lots FIFO (`FOR UPDATE`) and write `send_credit_consumptions` → insert messages → `send_usage_daily` daily guard (unchanged PQ-2) → recompute the month with the canonical formulas → Free hard-cap guard (rollback → 429) → for each newly reached 80/100 threshold, `INSERT IGNORE send_usage_warnings` + `outbox.add("send.usage_warning_triggered")` when a row was inserted.
  3. Same-day scheduled cancel (`cancelScheduledMessage`) restores consumed credits to unexpired lots (negative consumption rows) before the existing `send_usage_daily` refund.
- **Canonical formulas** (`send/events/usage.math.ts`, shared by dashboard, warnings and overage): `planChargeableSent = max(0, sent − credits)`, `includedAllowanceConsumed = min(planChargeableSent, limit)`, `remainingIncluded = max(0, limit − included)`, `overageMessages = hardCap ? 0 : max(0, planChargeableSent − limit)`, `units = ceil(overage / 1000)`.
- **Credit purchase:** `send/events/credit.service.ts` → `billing/index.ts`. Wallet: one Billing transaction (tenant lock) creates a `paid` invoice + `prepaid_balance` payment + `credit_purchase` debit + outbox `billing.send_credits_purchased`; Send then grants the lot synchronously (idempotent). Kashier: draft invoice + session; the lot is granted only by the verified SUCCESS webhook's outbox event.
- **Overage billing:** `send-overage-billing` (01:30 UTC) → `UsageService.runOverageBilling`: previous UTC month only; `billing/index.ts#listPaidSendEntitlementsAt(periodEnd − 1ms)` reads `subscription_plan_history` (+ overrides effective then); per tenant `billing/index.ts#billSendOverage` → one idempotent invoice per `(tenant, periodStart, periodEnd)`, full wallet debit (`overage`) or `open` + best-effort Kashier session.
- **Plan history (strict A2):** Billing writes `subscription_plan_history` in the same transaction as each Send subscription change: initial activation, renewal (`applyRenewalActivationInTx`, at the old period end — covers Kashier and wallet renewals and deferred plan changes), legacy paid change, cancellation sweep (closed at the exact `current_period_end`), dunning end.
- **C6:** Send upgrades are now deferred to `current_period_end` like downgrades (`pending_plan_id`, no invoice). Workspace/Personal unchanged.
- **Module Boundaries & Reuse:** Send → Billing only via `billing/index.ts`; Billing never imports `send/*` nor reads `send_*`. Reused: `quote()` (catalog pricing + VAT), `createDraftInvoice`/`generateInvoiceNumber`, `openSessionForInvoice`, `lockTenant`/`debitWallet`/`getWalletBalance`, Kashier webhook claim path, `outbox` + relay + `subscribeCritical`, `notify()` dedupe keys, `findActiveTenantUsersByRoles`, `withSendSystemLock`, `idempotency()` + checkpoints, `validate`, auth middleware.
- **Background Jobs & Events:**
  - New schedule `send-overage-billing` (`30 1 * * *`, maintenance, lock `send_overage_billing`).
  - `daily-retention-cleanup` also runs `runSendUsageRetention` (lock `send_usage_retention`, 13 months, 1,000-row per-tenant batches).
  - Critical listeners: `billing.send_credits_purchased` → grant lot; `send.usage_warning_triggered` → email + in_app per recipient, throws until every delivery is recorded/queued (relay retries), then sets `completed_at`.

## 3. API Reference & Validation Rules

### 3.1 Endpoint Summary
| Method | Full Mounted Path | Auth & Guards | Role / Scope | Purpose |
|---|---|---|---|---|
| `GET` | `/api/v1/send/usage` | `requireAuth`, `requireStatus("full")`, `validate` | `owner`, `developer` | Monthly usage breakdown |
| `GET` | `/api/v1/send/credits` | `requireAuth`, `requireStatus("full")`, `validate` | `owner`, `developer` | List credit lots |
| `POST` | `/api/v1/send/credits/purchase` | `requireAuth`, `requireStatus("full")`, `validate`, `idempotency` | `billing.buy` (`owner`, `billing`) | Buy message credits |
| `GET` | `/v1/stats` | `apiKeyAuth`, `apiKeyRateLimiter()`, `requireStatus("read-only")`, `validate` | API key scope `full` | Daily stats |
| `POST` | `/v1/emails`, `/v1/emails/batch` | unchanged | unchanged | **Modified:** monthly limit (Free) |
| `POST` | `/api/v1/billing/wallet/top-up` | unchanged | unchanged | **Modified:** standalone Send Free allowed |
| `POST` | `/api/v1/billing/subscriptions/:id/change` (+ preview) | unchanged | unchanged | **Modified:** Send upgrades deferred |
| `POST` | `/api/v1/billing/checkout/addons` (+ quote) | unchanged | unchanged | **Modified:** `send_overage_1k` rejected |

Full request/response contracts with examples: `AGENT/api/testing/send-usage-stats-api.md`.

### 3.2 Detailed Endpoint Contracts

#### `GET /api/v1/send/usage`
- **Headers / Auth:** `Cookie: access_token=Bearer <jwt>`; optional `Accept-Language: ar | en`.
- **Path / Query Params:** path none; query `month` optional `YYYY-MM` (default current UTC month). `.strict()`.
- **Request Body:** None.
- **Success Response (`200`):**
  ```json
  { "data": { "month": "2026-11", "periodStart": "2026-11-01T00:00:00.000Z", "periodEnd": "2026-12-01T00:00:00.000Z",
    "planCode": "starter", "monthlyLimit": 50000, "hardCap": false, "sentThisMonth": 62400, "creditsUsedThisMonth": 10000,
    "planChargeableSent": 52400, "includedAllowanceConsumed": 50000, "remainingIncluded": 0, "overageMessages": 2400, "overageUnits": 3,
    "eligibleCreditsRemaining": 400, "activeCreditLots": [{ "id": "…", "messagesPurchased": 1000, "messagesRemaining": 400, "purchaseMonth": "2026-11-01", "expiresAt": "2027-01-01T00:00:00.000Z" }],
    "estimatedOverage": { "units": 3, "unitPrice": { "amountPiasters": 1, "currency": "EGP" }, "subtotal": { "amountPiasters": 3, "currency": "EGP" }, "vatRate": 14, "vat": { "amountPiasters": 0, "currency": "EGP" }, "total": { "amountPiasters": 3, "currency": "EGP" } },
    "totals": { "sent": 62400, "delivered": 61300, "bounced": 15, "complained": 1 },
    "days": [{ "day": "2026-11-01", "sent": 60000, "delivered": 59000, "bounced": 10, "complained": 1 }] } }
  ```
- **Possible Errors:** `401 UNAUTHORIZED`, `403 INSUFFICIENT_ROLE`, `403` (account status), `422 VALIDATION_FAILED`.

#### `GET /api/v1/send/credits`
- **Headers / Auth:** as above. **Query:** `limit` 1..100 (default 50), `cursor` optional. **Path params:** None. **Body:** None.
- **Success (`200`):** `{ "data": { "eligibleRemainingMessages": 2000, "lots": [{ "id", "sourceInvoiceId", "paymentMethod", "unitsPurchased", "messagesPurchased", "messagesRemaining", "purchasedAt", "purchaseMonth", "expiresAt", "status": "active|exhausted|expired" }], "nextCursor": null } }`
- **Possible Errors:** `401`, `403 INSUFFICIENT_ROLE`, `422 VALIDATION_FAILED`.

#### `POST /api/v1/send/credits/purchase`
- **Headers / Auth:** `Cookie`; **`Idempotency-Key` required**; `Content-Type: application/json`; optional `Accept-Language`.
- **Path / Query Params:** None.
- **Request Body:**
  ```json
  { "units": 2, "paymentMethod": "wallet" }
  ```
- **Validation Rules:** `.strict()`; `units` integer 1..10,000; `paymentMethod` `wallet | kashier`.
- **Success Response (`201`, wallet):**
  ```json
  { "data": { "invoiceId": "…", "invoiceNumber": "INV-20261215-ABCDEFGH", "status": "paid", "total": { "amountPiasters": 2, "currency": "EGP" },
    "units": 2, "messages": 2000, "paymentId": "…", "purchasedAt": "2026-12-15T10:00:00.000Z",
    "lot": { "id": "…", "messagesPurchased": 2000, "messagesRemaining": 2000, "purchaseMonth": "2026-12-01", "expiresAt": "2027-02-01T00:00:00.000Z" } } }
  ```
  Kashier: `{ "data": { "invoiceId", "invoiceNumber", "status": "open", "total", "units", "messages", "payUrl", "expiresAt" } }` (no lot until the verified webhook).
- **Possible Errors:** `400 IDEMPOTENCY_KEY_REQUIRED`, `401`, `403`, `404 SEND_ACCOUNT_NOT_FOUND`, `409 IDEMPOTENCY_IN_PROGRESS`, `409 INVOICE_ALREADY_PAID`, `422 VALIDATION_FAILED | BILLING_PROFILE_REQUIRED | INSUFFICIENT_WALLET_BALANCE | IDEMPOTENCY_KEY_REUSED | CHECKOUT_SESSION_EXPIRED`, `502 PAYMENT_PROVIDER_UNAVAILABLE`.

#### `GET /v1/stats`
- **Headers / Auth:** `X-API-Key: {{sendApiKeyRaw}}` (scope `full`).
- **Path Params:** None. **Query:** `from`, `to` inclusive UTC `YYYY-MM-DD`; default last 30 UTC days; `from <= to`; span ≤ 400 days. **Body:** None.
- **Success (`200`, unwrapped):** `{ "from": "2026-12-01", "to": "2026-12-15", "totals": { "sent": 7, "delivered": 6, "bounced": 1, "complained": 0 }, "days": [{ "day": "2026-12-01", "sent": 7, "delivered": 6, "bounced": 1, "complained": 0 }] }`
- **Possible Errors:** `401`, `403 INSUFFICIENT_SCOPE`, `422 VALIDATION_FAILED`, `429 RATE_LIMIT_EXCEEDED`.

#### `POST /v1/emails` / `POST /v1/emails/batch` (modified)
- Free tenant with credits + included allowance exhausted: `429 MONTHLY_LIMIT_EXCEEDED` with `details { monthlyLimit, retryAfterSeconds }` and `Retry-After` (seconds to next UTC month). Batch: in-order prefix admitted, rest per-item 429, response `207`. No other contract change.

## 4. Database, Prisma Schema & Migrations
- **Prepared (NOT applied):** `prisma/migrations/20261210120000_send_usage_overage/migration.sql`.
  - New: `send_credit_lots`, `send_credit_consumptions`, `send_usage_warnings` (`send.prisma`, `Tenant` relations); `subscription_plan_history` + enum `SubscriptionPlanChangeReason` (`billing.prisma`, SQL FKs only — billing convention).
  - Altered: `entitlement_overrides` + `created_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)`, `revoked_at DATETIME(3) NULL`; `wallet_ledger.reason` + `credit_purchase` (appended).
  - Idempotent backfill of one `backfill` interval per existing non-trialing Send subscription.
  - `send_usage_daily` unchanged.
- **Constraints:** CHECKs `send_credit_lots_units_pos_chk`, `_msg_unit_chk`, `_remaining_bounds_chk`, `_expiry_after_purchase_chk`; `send_credit_consumptions_delta_nonzero_chk`; `send_usage_warnings_threshold_chk`; `subscription_plan_history_window_chk`. UNIQUE `send_credit_lots_source_invoice_id_uq`, `send_usage_warnings_tenant_month_threshold_uq`. FKs: lot → consumptions `RESTRICT`; plan history → tenants/subscriptions/plans `RESTRICT`. Documented in `prisma/README.md` §28.
- **Seed Changes (source only, not run):** `catalog.seed.ts` — entitlement key `send.monthly_messages`, values on the 4 Send plans, add-on `send_overage_1k` (`send`, `per_unit`, `1n`, active). `platform.seed.ts` — `send.usage_warning_80` / `_100` × `email` / `in_app` × `ar` / `en`. All create-if-missing (`update: {}`).

## 5. Security, Authorization & Tenant Isolation
- **Guards:** see §3.1. Purchase uses `requirePermission("billing.buy")` (same as checkout/top-up). Public stats need a `full` key.
- **Tenant Isolation:** tenant id only from `req.ctx.actor`; every new query filters `tenant_id` with parameterized raw SQL; the credit-lot grant re-reads by `(source_invoice_id, tenant_id)` and refuses a mismatch; jobs iterate tenants from DB and scope each query.
- **Money:** prices only from the catalog/settings; credits granted only after a committed wallet debit or a verified Kashier webhook (never from client return URLs); the metered add-on cannot be bought as a subscription add-on.
- **Audit:** `billing.send_credits_invoice_created`, `billing.send_credits_paid`, `billing.overage_invoice_created`, `billing.send_overage_paid`, `billing.subscription_upgrade_scheduled`, plus existing `billing.wallet_debited` (reason in `after`). No secrets in audit/job/outbox payloads (ids/scalars only).

## 6. Concurrency, Locking & Data Integrity
- **Credit lots (no overspend, FIFO, never expired):** acceptance holds `send_accounts FOR UPDATE` (exclusive only when monthly accounting applies) then locks eligible lots via `FORCE INDEX (send_credit_lots_fifo_idx) … ORDER BY expires_at, purchased_at, id FOR UPDATE`; guarded decrement + CHECK `messages_remaining >= 0`. Cancel-refund locks lots through the same index/order before `send_usage_daily` (no opposite lock order).
- **Free monthly cap:** evaluated inside the acceptance transaction after the daily increment on a per-tenant serialized month total; rollback on breach.
- **Warnings:** `UNIQUE (tenant, month, threshold)` + `INSERT IGNORE` + outbox only on insert; per-(recipient, channel) `notifications.dedupe_key`; `completed_at` only after all deliveries succeed.
- **Grant idempotency:** `UNIQUE source_invoice_id` covers webhook replays, relay retries and the synchronous wallet grant.
- **Wallet:** `lockTenant` + all-or-nothing debit for purchases and overage; wallet purchase checkpoints its invoice id before the transaction so a retry cannot double-charge.
- **Overage:** `system_locks` single runner + per-tenant `tenants FOR UPDATE` + existing-invoice check per period.
- **Plan history:** written in the same Billing transaction as the subscription mutation.
- **Transaction bounds:** Send locking txs `15s/30s`, Billing `10s/30s`; no external I/O inside transactions. These bounds do **not** guarantee the absence of `P2028`; callers treat it as a transient, rolled-back failure.
- The L1–L8 mail lock order is not touched (no mail tables locked).

## 7. Frontend & Integration Notes
- **New error code:** `MONTHLY_LIMIT_EXCEEDED` (429, `ar`/`en`), with `Retry-After`.
- **Behaviour changes:** Send plan upgrades now return `{ effectiveDate }` (period end) instead of a payment session; show "scheduled" UI. New Send change rejections: `mixed_change`, `plan_change_while_lapsed`.
- **Usage screen:** never present `planChargeableSent` as included usage; use `includedAllowanceConsumed` / `remainingIncluded` for the plan bar and `eligibleCreditsRemaining` for credits. `periodEnd` is exclusive.
- **Purchases:** always send an `Idempotency-Key`; for Kashier redirect to `payUrl`, credits appear after the webhook.
- **Config:** no new env vars. Seed data required: `send.monthly_messages`, `send_overage_1k`, two templates. Existing `vat_rate` setting is used.
- **Postman:** folder `41 - Send Service - Usage, Credits & Stats` (5 requests) + collection variable `sendCreditInvoiceId`.

## 8. Files Changed
- **Created:**
  - `prisma/migrations/20261210120000_send_usage_overage/migration.sql` — tables, columns, enum value, backfill.
  - `src/modules/send/events/usage.math.ts` — canonical formulas, UTC month/lot windows.
  - `src/modules/send/events/{usage,credit}.repository.ts` — raw-SQL data access (usage, warnings, retention; lots, FIFO, refunds).
  - `src/modules/send/events/{usage,credit}.service.ts` — policy gate, dashboard, stats, warnings, retention, overage run; purchase, grant, listing.
  - `src/modules/send/events/usage.{schemas,controller,routes}.ts` — validation, HTTP layer.
  - `src/modules/billing/overage/overage.{service,constants}.ts` — pricing, credit purchase, overage invoicing, A2 lookup.
  - `src/modules/billing/subscriptions/subscription-plan-history.repository.ts` — plan intervals.
  - Tests (12 files): `usage.math`, `usage.service`, `usage.routes`, `usage.wiring`, `credit.service`, `credit.repository`, `email.repository.monthly`, `overage.service`, `send-usage-overage.hooks`, `subscription-plan-history.repository`, `subscription.service.send-deferral`, `prisma/seed/send-usage-overage.seed`.
- **Modified:**
  - Schema/seed/docs: `prisma/schema/{send,billing,identity}.prisma`, `prisma/README.md`, `prisma/seed/{catalog,platform}.seed.ts`, `docs/postman/Mail-Real all team.postman.json`.
  - Core: `src/core/errors/{error-codes,messages.en,messages.ar}.ts`, `src/core/events/events.ts`, `src/core/queue/schedules.ts`, `src/apps/worker.ts`.
  - Send: `emails/email.{repository,service}.ts`, `send.{events,jobs,router}.ts`, `public-api.router.ts`, `index.ts`.
  - Billing: `index.ts`, `billing.jobs.ts`, `dunning/dunning.service.ts`, `entitlements/entitlement.service.ts`, `invoices/invoice.repository.ts`, `kashier-webhooks/kashier-webhook.jobs.ts`, `payments/{order-snapshot.schema,payment.repository,payment.service}.ts`, `subscriptions/subscription.service.ts`, `wallet/wallet.{repository,service}.ts`.
  - Tests updated: `email.service.test.ts` (stub monthly gate + 8 new tests), `wallet.service.test.ts`, `kashier-webhook.jobs.test.ts`, `dunning.service.test.ts`, `payment.service.addons.test.ts`.
- **Deleted:** None.

## 9. Testing & Verification Results
- **Executed (all on this branch):**
  - `npx prisma validate` → valid.
  - `npm run typecheck` (`tsc --noEmit`) → exit 0.
  - `npm run check:circular` → "No circular dependency found!" (906 files).
  - `npm run lint` → 0 errors, 10 warnings (all pre-existing `no-console` in `tools/staff-bootstrap.ts`).
  - `npm test` (full suite) → **301 suites: 296 passed, 5 failed; 4,238 tests: 4,213 passed, 14 failed, 11 todo.**
- **The 14 failures are pre-existing on `origin/main` (`87c213a`):** the same suites run on a detached `origin/main` worktree fail with identical test names (diffed): `invoice-pdf.service` (child-process env), `payment.service` (checkpoint/payUrl), `subscription.service` (fixture dates now in the past → "lapsed"), `meeting.service` (2), `api-key.routes` (`/v1/api-keys` 404). This branch introduces **no** failing test. `real.captcha` failed in one earlier full run and also on the baseline; it passed in the final run (flaky).
- **New/updated coverage:** canonical formulas & boundaries; FIFO across lots, expired lots, refunds; Free 429 pre-flight, guard rollback and batch partial admission; paid overage path; warnings (both channels, crash after one channel, `queued:false`, completed no-op, month/threshold independence, credit-only usage); routes (401/403/422/`ar`, idempotency replay, scopes); wallet/Kashier purchase (sufficient/insufficient/checkpoint replay); overage invoice (already billed, wallet paid, open + session, no profile); strict A2 interval selection & override timing; C6 Send deferral vs unchanged Workspace; Kashier `send_credits`/`send_overage`; cancellation/dunning/renewal history hooks; seeds; jobs/schedule.
- **Not Executed / Blocked (Stage 2 prohibitions):** `prisma migrate deploy`, `prisma generate`, `npm run db:seed`, `npm run test:integration:real`, Stage 4 HTTP E2E. Real MySQL lock/CHECK/`INSERT IGNORE` behaviour, the backfill SQL, and the Kashier sandbox are **unverified**.

## 10. Deployment Checklist, Known Limitations & Follow-Ups
- **Operator Pre-Release Steps:** (1) `prisma migrate deploy` (applies `20261210120000_send_usage_overage`, incl. backfill) → (2) `prisma generate` (required for the `credit_purchase` ledger reason) → (3) `npm run db:seed` (adds `send.monthly_messages`, `send_overage_1k`, warning templates; existing rows untouched) → (4) deploy API + worker together (worker registers `send-overage-billing` and the critical listeners).
- **Known Limitations / Residual Risks:**
  - Provisional pricing (Q-01); live Kashier may enforce a minimum order amount above these very small provisional totals.
  - If `send.monthly_messages` is unresolvable, monthly enforcement is skipped (logged) rather than blocking sends; overage skips + alerts.
  - Per-tenant serialization of acceptances while monthly accounting is on (`send_accounts FOR UPDATE`).
  - No Redis monthly counter: the Free pre-flight runs three indexed MySQL reads per request.
  - Backfill cannot reconstruct plan changes made before the migration; existing overrides get `created_at` = migration time.
  - Overage invoices are not dunned.
- **Follow-Up Work:** final Q-01 pricing; Pre-PR Gate with real MySQL/Redis (concurrent consumption, warnings race, backfill); optional Redis monthly cache if the pre-flight cost matters; override write/revoke API; decide dunning policy for unpaid overage.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

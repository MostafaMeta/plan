# Task Handoff — Send Daily Usage, Stats, Monthly Quotas, Message Credits, Overage Billing & Retention

**Last Updated:** 2026-12-06 21:55 +02:00  
**Current Status:** Awaiting Explicit Stage 1 Approval (all decisions Q1–Q4, B1–B3, M1 confirmed; zero technical blockers remaining)  
**Current Workflow:** Stage 1  
**Last Updated By:** Current task agent

## 1. Task Objective
- Implement Send daily usage reporting (`GET /api/v1/send/usage?month=YYYY-MM`), public stats (`GET /v1/stats?from&to`), `send.monthly_messages` monthly entitlement enforcement on canonical plan codes, **additional message credit purchases across all Send plans including Free** (independent FIFO credit lots, 1-calendar-month rollover, Wallet & Kashier payment, `send_overage_1k` provisional price `1` piaster = EGP 0.01 per 1,000 messages), deduplicated bilingual 80% & 100% monthly usage warnings (`email` + `in_app` to Owner + Active Developers), completed-month metered overage billing (`send` → `billing/index.ts`), and 13-month `send_usage_daily` retention.
- Authoritative Plan: `AGENT/features/send-usage-overage/IMPLEMENTATION_PLAN.md`

## 2. Current State
- Stage 1 documentation update is **completed** (documentation-only; zero code, schema, migration, DB, Redis, or Git changes).
- Last completed step: Applied two focused Stage 1 corrections to `IMPLEMENTATION_PLAN.md` and `HANDOFF.md`: (1) replaced Redis-coupled warning suppression with a durable DB/outbox warning ledger (`send_usage_warnings` + `send.usage_warning_triggered` critical outbox handler + independent per-`(recipient, channel)` `notifications.dedupe_key` tracking and crash-safe retry), and (2) replaced `includedUsedThisMonth` with explicit separated calculation fields (`planChargeableSent`, `includedAllowanceConsumed`, `remainingIncluded`, `overageMessages`).
- Current approval boundary: **Stage 1 hard stop**. All technical and business decisions are confirmed; awaiting explicit user approval of Stage 1 and the exact Stage 2 feature branch name.

## 3. Completed Work
- Verified Git state and confirmed all 4 pre-existing modified tracked files on `feat/send-deliverability` remain preserved untouched.
- Audited existing Billing/Wallet/Invoice/Send code paths for B1, B2, B3, and M1:
  - Verified canonical Send plan codes (`send_free`, `starter`, `growth`, `scale`) in `prisma/seed/catalog.seed.ts`.
  - Verified provisional `priceMonthlyPiasters = 1n` (`0.01 EGP` / 1,000 messages) passes `debitWallet` (`> 0n`), MySQL `wallet_ledger_amount_nonzero_chk`, and `piastersToDecimalString(1) === "0.01"` through the standard Billing lifecycle with no special zero-value invoice path.
  - Verified `wallet.service.ts:390–398` (`topUpWallet`) currently requires an `active` paid `subscriptions` row — documented updating it in Stage 2 to also allow `active` tenants with an active `send` `TenantProduct` so standalone Send Free tenants can fund and use Wallet under B2.
  - Verified `InvoiceLineKind.credit` is used for negative proration credits (`subscription.service.ts:762`), so positive credit purchases use `InvoiceLineKind.addon` and end-of-month overage uses `InvoiceLineKind.overage`; `WalletLedgerReason` adds additive `credit_purchase` alongside existing `overage`.
  - Designed Architecture §5 compliant B2 persistence (`send_credit_lots` with `UNIQUE (source_invoice_id)` + `send_credit_consumptions` in `send.prisma`, linked to Billing strictly via transactional outbox event `billing.send_credits_purchased` subscribed critically in `send.events.ts`).
  - Audited `src/core/events/outbox.ts`, `src/core/events/outbox-relay.ts`, and `src/modules/platform/notifications/notification.service.ts` (lines 52–63, 132–166, 202–310): designed durable M1 usage warnings via `send_usage_warnings` (`UNIQUE (tenant_id, usage_month, threshold)` + `completed_at`) + transactional `outbox.add("send.usage_warning_triggered")` + `subscribeCritical` handler verifying both `email` and `in_app` per recipient independently (relying on `notifications.dedupe_key` `${channel}:` hashing and `failed`-row reclaim; Redis never suppresses or marks completion; external email uses retryable at-least-once BullMQ semantics).
  - Replaced `includedUsedThisMonth` with explicit formulas (`planChargeableSent`, `includedAllowanceConsumed`, `remainingIncluded`, `overageMessages`) across usage display, warning checks, overage billing, and test scenarios.
- Updated `AGENT/features/send-usage-overage/IMPLEMENTATION_PLAN.md` and `AGENT/features/send-usage-overage/HANDOFF.md` consistently (note: no separate Arabic decision file existed on disk; Arabic senior-facing decision message delivered in chat without creating unauthorized Stage 1 files).

## 4. Remaining Work
- Obtain explicit Stage 1 approval and exact Stage 2 feature branch name (plus guidance on the 4 pre-existing uncommitted files on `feat/send-deliverability` before switching to `origin/main`).
- Stage 2: Create approved feature branch from freshly fetched `origin/main`, implement approved scope (including prepared migration SQL for `send_credit_lots`, `send_credit_consumptions`, `send_usage_warnings`, and `wallet_ledger.reason` enum extension — NOT executed in Stage 2), run permitted offline checks/tests (`prisma validate`, `check:circular`, `typecheck`, `lint`, Jest), update Postman collection & docs, write `IMPLEMENTATION_REPORT.md` and `AGENT/PR/send-usage-overage.md`.
- Pre-PR Verification Gate (optional, separate approval): `prisma migrate deploy`, `prisma generate`, `npm run db:seed`, and live MySQL/Redis integration tests.
- Stage 3 (separate approval + exact commit message): Commit and push feature branch.
- Stage 4 (optional, separate approval): Live HTTP E2E testing.

## 5. Decisions and Questions
- **Confirmed User Decisions (Final — Highest Authority):**
  - **Q1 (Daily Counting):** Preserve existing PQ-2 `sent` acceptance + scheduled-cancel refund accounting and `send-events` D6 (hard bounces only; soft bounces in Send Health only) / D6u idempotent UTC `occurred_at` counting.
  - **Q2 & B1 (Entitlement & Canonical Plan Codes):** Entitlement key `send.monthly_messages` on existing canonical plan codes without renaming or duplication: `send_free` (`3,000`), `starter` (`50,000`), `growth` (`200,000`), `scale` (`1,000,000`). Resolved via Entitlements (no hardcoded limits).
  - **B2 (Additional Message Credits):**
    - Available on **all Send plans including Free**; 1 unit = 1,000 messages; payable via **Wallet** or **Kashier**; granted idempotently only after confirmed payment.
    - Independent credit lots (`send_credit_lots`); valid during purchase UTC calendar month + immediately following UTC calendar month only; expires at `00:00:00.000Z` on 1st of `(purchase_month + 2)`; expired credits never consumed.
    - Consumption priority: (1) Purchased credits FIFO (oldest eligible lot first) → (2) Current UTC calendar month included plan allowance → (3) Overage (paid plans only).
    - Free stops sending only when both eligible purchased credits and included 3,000 allowance are exhausted; never generates Overage invoices; resumes sending upon successful credit purchase.
  - **B3 (Provisional Price):** Set `send_overage_1k` provisional catalog price to **`priceMonthlyPiasters = 1n`** (**1 Egyptian piaster = EGP 0.01 per 1,000 messages**, NOT 1 EGP), used for both additional message credit purchases and paid-plan overage. Provisional only; final commercial pricing remains pending **BRD Q-01**. No special zero-value invoice workflow.
  - **Q4.1–Q4.4 (Overage Billing):** Completed UTC calendar months only (`01:30 UTC` daily job); `period_start` = 1st of month `00:00:00 UTC`, `period_end` = 1st of next month `00:00:00 UTC` (exclusive); `units = ceil(overage_messages / 1000)`; standalone idempotent invoice via `billing/index.ts` (Billing never reads `send_*` tables) with VAT from `platform_settings`; all-or-nothing Wallet debit (`reason: "overage"`) or open Kashier invoice (zero partial debit).
  - **M1 (Usage Warnings — Durable Outbox & Per-Channel Tracking):** Bilingual (`ar`/`en`) templates `send.usage_warning_80` and `send.usage_warning_100`; channels **Email** + **In-App** (both required, tracked independently per recipient and channel); recipients **Tenant Owner + all Active Developers**; durable DB/outbox source of truth via `send_usage_warnings` (`UNIQUE (tenant_id, usage_month, threshold)` + `completed_at`) + `send.usage_warning_triggered` critical outbox listener + `notifications.dedupe_key`; Redis is never authoritative and never suppresses incomplete warnings; evaluated strictly on `includedAllowanceConsumed` vs. `monthlyLimit` (never `planChargeableSent` or purchased credits); external email uses existing retryable at-least-once BullMQ semantics.
- **Removed / Superseded Proposals:**
  - Obsolete zero-price invoice blocker (`B3-A/B/C`) and zero-value invoice workflow — removed per B3.
  - Obsolete deferral of Free additional-message purchases — removed per B2.
  - Obsolete inclusive `period_end` — replaced by Q4.1 exclusive `period_end`.
  - Obsolete Redis short-circuit on warning dispatch and ambiguous `includedUsedThisMonth` name — replaced by durable `send_usage_warnings` + outbox critical listener and explicit `planChargeableSent` / `includedAllowanceConsumed` / `remainingIncluded` / `overageMessages` formulas.
- **Remaining Commercial Decision (Non-Blocking):** Final commercial pricing for Send plans and `send_overage_1k` remains pending **BRD Q-01** (provisional `1` piaster is not final).
- **Pending Technical Questions:** None.

## 6. Approvals and Restrictions
- **Explicitly approved:** Stage 1 discovery and planning documentation updates (`IMPLEMENTATION_PLAN.md` and `HANDOFF.md`) ONLY.
- **Still requiring explicit approval:**
  - Explicit Stage 1 plan approval + exact Stage 2 feature branch name.
  - Pre-PR Verification Gate (required before `prisma migrate deploy`, `prisma generate`, `npm run db:seed`, or real DB/Redis tests).
  - Stage 3 approval + exact commit message (required before `git commit` / `git push`).
  - Stage 4 approval (required before any live HTTP E2E testing).

## 7. Git State
- **Current branch:** `feat/send-deliverability` (tracking `origin/feat/send-deliverability`)
- **HEAD commit:** `95d84ee3ba8e18180b5e3542f453457a29f37dfb`
- **Remote `origin/main`:** `bb6197e` (PR #75)
- **Working-tree status (all 4 pre-existing tracked changes preserved untouched):**
  - `M .gitignore`
  - `M docs/postman/Mail-Real all team.postman.json`
  - `M src/modules/send/emails/email.repository.ts`
  - `M tests/integration/send/deliverability.integration.test.ts`
- **Ignored task files updated in Stage 1:**
  - `AGENT/features/send-usage-overage/IMPLEMENTATION_PLAN.md`
  - `AGENT/features/send-usage-overage/HANDOFF.md`
- **Commit/push status:** Nothing committed, staged, pushed, stashed, or branched.

## 8. Verification Results
- Read-only repository, schema, migration, and source inspections executed; no application code, Prisma CLI, build, lint, test, database, or Redis operations executed during Stage 1.
- Verified zero unintended tracked modifications via `git status --short --branch`.

## 9. Blockers and Risks
- **Technical blockers:** None.
- **Operational/Commercial note:** Live Kashier production gateway may require a higher minimum transaction amount than provisional `0.01 EGP` (1 piaster), which will be superseded when BRD Q-01 finalizes commercial pricing (`FakePaymentGateway` accepts `>= 1` piaster).
- **Workspace hygiene:** Preserve the 4 pre-existing modified files on `feat/send-deliverability` before creating the Stage 2 feature branch from `origin/main`.

## 10. Next Permitted Action
- Stop and wait for the user's review of the updated Stage 1 documents, explicit Stage 1 approval, and exact Stage 2 feature branch name (plus instructions for the 4 pre-existing uncommitted files if they conflict with switching to `origin/main`).
- Explicit user approval is required before any Stage 2 work begins.

## 11. Evidence and References
- Plan: `AGENT/features/send-usage-overage/IMPLEMENTATION_PLAN.md`
- Verified source files:
  - `prisma/seed/catalog.seed.ts` (lines 289–338, 568–573)
  - `prisma/schema/{send,billing,platform}.prisma`
  - `prisma/migrations/20261130120000_send_messages_events_suppressions_usage/migration.sql`
  - `prisma/migrations/20261126120000_wallet_ledger_and_top_up_line_kind/migration.sql`
  - `src/modules/billing/wallet/wallet.service.ts` (lines 150–198, 361–480)
  - `src/modules/billing/subscriptions/subscription.service.ts` (line 762)
  - `src/modules/billing/invoices/invoice-pdf.service.ts` (lines 121–165)
  - `src/modules/send/send.events.ts` (lines 1–54)
  - `src/core/events/event-bus.ts` (lines 1–80)
  - `src/core/events/{outbox,outbox-relay,event-bus}.ts`
  - `src/modules/platform/notifications/notification.service.ts` (lines 52–63, 132–166, 202–310)
  - `src/modules/send/tiers/health.service.ts` (lines 474–484, 994–1016)

## 12. Handoff Notes
- Stage 2 requires preparing (NOT applying) an additive migration for `send_credit_lots`, `send_credit_consumptions`, `send_usage_warnings`, and `wallet_ledger.reason` (`credit_purchase`). `send_usage_daily` stays completely unchanged.
- Do NOT overwrite, reset, clean, or silently stash the 4 pre-existing modified files on `feat/send-deliverability`.
- Final commercial pricing remains pending BRD Q-01; never treat the provisional `1` piaster (`0.01 EGP`) price as final.

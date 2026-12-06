# Task Handoff — Send Daily Usage, Stats, Monthly Quotas, Overage Billing & Retention

**Last Updated:** 2026-12-06 20:55 +02:00  
**Current Status:** Awaiting Approval (Stage 1 updated with Q1–Q4; 3 blockers raised for user decision)  
**Current Workflow:** Stage 1  
**Last Updated By:** Current task agent

## 1. Task Objective
- Implement Send daily usage reporting (`GET /api/v1/send/usage?month=YYYY-MM`), public stats (`GET /v1/stats?from&to`), `send.monthly_messages` monthly entitlement enforcement with deduplicated 80% & 100% warnings, completed-month metered overage billing (`send` → `billing/index.ts` → `send_overage_1k` + prepaid wallet / Kashier), and 13-month `send_usage_daily` retention.
- Authoritative Plan: `AGENT/features/send-usage-overage/IMPLEMENTATION_PLAN.md`

## 2. Current State
- Stage 1 planning update is **completed** (documentation-only; zero code/schema/migration/DB/Git changes).
- Last completed step: Recorded all final Q1–Q4 user decisions in `IMPLEMENTATION_PLAN.md` and `HANDOFF.md`, verified every requirement against the actual codebase (including a full Billing/Wallet/Kashier audit for zero-value invoices and actual catalog plan codes), and surfaced 3 concrete blockers (`B1`–`B3`) plus 1 minor clarification (`M1`).
- Current approval boundary: **Stage 1 hard stop**. Waiting for user resolution of `B1`–`B3`, explicit Stage 1 approval, and exact Stage 2 branch name.

## 3. Completed Work
- Verified Git state and confirmed all 4 pre-existing uncommitted files on `feat/send-deliverability` remain untouched.
- Audited actual Billing, Wallet, Invoice, Payment, Kashier Gateway, Notification, Storage Alert, Catalog Seed, Entitlement, and Send codebase paths:
  - Confirmed `send_usage_daily` schema/migration (`20261130120000_...`) and `notifications.dedupe_key` (`UNIQUE`) are sufficient — **no new migration needed** for confirmed core scope.
  - Discovered **Blocker B1 (Catalog plan code mismatch):** `prisma/seed/catalog.seed.ts` (both `HEAD` and `origin/main`) and `Schema_Lessons` use `send_free`, `starter`, `growth`, `scale` — NOT `send_starter`, `send_growth`, `send_scale`.
  - Documented **Blocker B2 (Unresolved Free additional-message package model):** sizes, pricing, SKU, expiration, carryover, consumption order, and purchase flow are undefined (blocks Free pack purchasing, not core Free hard-cap / Paid overage scope).
  - Discovered **Blocker B3 (Zero-value invoice limitation in existing Billing lifecycle):** verified exact code paths proving existing Billing CANNOT settle `0`-piaster invoices via wallet (`wallet.service.ts:150` throws `422`; MySQL `20261126120000_...` enforces `CHECK (amount_piasters <> 0)`) or Kashier (`kashier.gateway.ts:281` sends `0.00` EGP; `payment.service.ts:234,479` & `subscription.service.ts:847` reject `<= 0` / `< 100n`; fabricating Kashier payments is forbidden).
- Updated `AGENT/features/send-usage-overage/IMPLEMENTATION_PLAN.md` and `AGENT/features/send-usage-overage/HANDOFF.md` consistently.

## 4. Remaining Work
- User decisions on Blockers **B1**, **B2**, **B3**, and Minor Clarification **M1**, plus explicit Stage 1 approval and exact feature branch name.
- Stage 2: Branch from freshly fetched `origin/main`, implement approved scope, run permitted offline checks/tests (`prisma validate`, `check:circular`, `typecheck`, `lint`, Jest), update Postman collection & docs, write `IMPLEMENTATION_REPORT.md` and `AGENT/PR/send-usage-overage.md`.
- Pre-PR Verification Gate (optional, separate approval): `npm run db:seed` and live MySQL/Redis integration tests.
- Stage 3 (separate approval + exact commit message): Commit and push feature branch.
- Stage 4 (optional, separate approval): Live HTTP E2E testing.

## 5. Decisions and Questions
- **Confirmed User Decisions (Final — Highest Authority):**
  - **Q1:** Option A — preserve existing PQ-2 `sent` acceptance + scheduled-cancel refund accounting and `send-events` D6 (hard bounces only; soft bounces stay in Send Health only) / D6u idempotent UTC `occurred_at` counting. Monthly billable usage = `SUM(sent)` only.
  - **Q2:** Entitlement key `send.monthly_messages` resolved via Entitlements (no hardcoded limits in Send logic); values Free `3,000`, Starter `50,000`, Growth `200,000`, Scale `1,000,000`.
  - **Q3:** Free stops sending at 100% (no automatic overage invoicing; may exceed only after purchasing additional messages); Paid plans continue past 100% with end-of-month overage billing; all plans keep `daily_limit`/status/pause checks and emit deduplicated **80%** and **100%** monthly usage warnings (at most once per tenant, month, threshold).
  - **Q4.1:** Bill ONLY completed UTC calendar months via daily `01:30 UTC` job; `period_start` = 1st of month `00:00:00 UTC`, `period_end` = 1st of next month `00:00:00 UTC` (exclusive).
  - **Q4.2:** `units = Math.ceil(overage_messages / 1000)`.
  - **Q4.3:** Standalone idempotent overage invoice per tenant & completed period via `billing/index.ts` (Billing never reads `send_*` tables; VAT from `platform_settings`).
  - **Q4.4:** All-or-nothing wallet debit (`wallet_ledger.reason = "overage"`) if full balance available; else zero partial debit and keep invoice `open` for existing Kashier flow.
  - **Q4.5:** Provisional `send_overage_1k` price remains `0` pending Q-01; no fabricated Kashier payments, no fake money movements, no manual Billing bypasses; document any existing Billing limitation and ask before inventing a financial rule.
- **Rejected Proposals:**
  - Prior Stage 1 Plan Q4 Option A sub-point 5 (auto-marking `0`-piaster invoices `paid` outside supported Billing lifecycle) — rejected by Q4.5.
  - Prior Stage 1 Plan Q4 inclusive `period_end` (`YYYY-MM-lastDay`) — superseded by Q4.1 exclusive `period_end` (`nextMonth-01 00:00:00 UTC`).
- **Pending Decisions / Blockers (in `IMPLEMENTATION_PLAN.md` §3.3):**
  - **B1 (Catalog plan codes):** Confirm attaching `send.monthly_messages` to existing seeded plan codes `send_free`, `starter`, `growth`, `scale` (recommended) vs. renaming them to `send_starter`, `send_growth`, `send_scale`.
  - **B2 (Free additional-message packages):** Package size, price/SKU, expiry, carryover, consumption order, and purchase flow are undefined. Confirm deferring Free pack purchasing to a follow-up task (recommended, shipping Free 3,000 hard-cap with extensible allowance seam now) vs. specifying rules before Stage 2.
  - **B3 (Zero-value overage invoices — Q4.5):** Existing Billing cannot settle `0`-piaster invoices through wallet or Kashier. Confirm **Option B3-A** (recommended: fail-closed / skip creating `0`-piaster overage invoices with warning/alert until Q-01 sets a positive price), **Option B3-B** (authorize a new Billing `zero_amount_settlement` lifecycle rule with no fake payment/ledger row), or **Option B3-C** (leave unpayable `0.00 EGP` invoice `open`).
  - **M1 (Warning templates/recipients):** Confirm proposed bilingual `send.usage_warning_80` / `send.usage_warning_100` (`email` + `in_app`) to tenant `owner` + active `developer` users.

## 6. Approvals and Restrictions
- **Explicitly approved:** Stage 1 discovery and planning documentation updates (`IMPLEMENTATION_PLAN.md` and `HANDOFF.md`) ONLY.
- **Still requiring explicit approval:**
  - Resolution of Blockers `B1`–`B3` + explicit Stage 1 approval + exact Stage 2 feature branch name.
  - Pre-PR Verification Gate (required before `db:seed`, `prisma migrate/generate`, or real DB/Redis tests).
  - Stage 3 approval + exact commit message (required before `git commit` / `git push`).
  - Stage 4 approval (required before any live HTTP E2E testing).

## 7. Git State
- **Current branch:** `feat/send-deliverability` (tracking `origin/feat/send-deliverability`)
- **HEAD commit:** `95d84ee3ba8e18180b5e3542f453457a29f37dfb`
- **Remote `origin/main`:** `bb6197e` (PR #75)
- **Working-tree status (all 4 pre-existing changes preserved untouched):**
  - `M .gitignore`
  - `M docs/postman/Mail-Real all team.postman.json`
  - `M src/modules/send/emails/email.repository.ts`
  - `M tests/integration/send/deliverability.integration.test.ts`
- **Ignored task files updated in Stage 1:**
  - `AGENT/features/send-usage-overage/IMPLEMENTATION_PLAN.md`
  - `AGENT/features/send-usage-overage/HANDOFF.md`
- **Commit/push status:** Nothing committed, staged, pushed, stashed, or branched.

## 8. Verification Results
- Read-only repository, schema, migration, and source inspections executed; no build, test, lint, Prisma, DB, or Redis commands executed during Stage 1.
- Verified zero unintended working-tree modifications via `git status --short --branch`.

## 9. Blockers and Risks
- **B1:** Plan code mismatch (`starter`/`growth`/`scale` in `catalog.seed.ts` vs. `send_starter`/`send_growth`/`send_scale` in Q2 text).
- **B2:** Free additional-message package business rules undefined (blocks Free pack purchase implementation).
- **B3:** Existing Billing architecture cannot process `0`-piaster invoices through wallet (`wallet.service.ts:150` + MySQL `wallet_ledger_amount_nonzero_chk`) or Kashier (`kashier.gateway.ts:281`, `payment.service.ts:234,479`).
- **Workspace hygiene:** 4 pre-existing uncommitted files on `feat/send-deliverability` must be preserved safely before creating the Stage 2 branch from `origin/main`.

## 10. Next Permitted Action
- Stop and wait for the user's decisions on `B1`, `B2`, `B3`, and `M1`, explicit Stage 1 approval, and exact feature branch name (plus instructions for the 4 pre-existing uncommitted files if they conflict with switching from `feat/send-deliverability` to `origin/main`).
- Explicit user approval is required before any Stage 2 work begins.

## 11. Evidence and References
- Plan: `AGENT/features/send-usage-overage/IMPLEMENTATION_PLAN.md`
- Key verified files for Q1–Q4 and Blockers B1–B3:
  - `prisma/seed/catalog.seed.ts` (lines 289–338, 568–573, 616)
  - `prisma/migrations/20261130120000_send_messages_events_suppressions_usage/migration.sql` (lines 96–109)
  - `prisma/migrations/20261126120000_wallet_ledger_and_top_up_line_kind/migration.sql` (line 26)
  - `prisma/schema/billing.prisma` (lines 224–225), `prisma/schema/platform.prisma` (line 66)
  - `src/modules/billing/wallet/wallet.service.ts` (lines 52, 150–155)
  - `src/modules/billing/payments/payment.service.ts` (lines 157–186, 234, 479, 677–732)
  - `src/modules/billing/subscriptions/subscription.service.ts` (lines 344, 847)
  - `src/integrations/payments/kashier.gateway.ts` (lines 278–356)
  - `src/modules/billing/billing.jobs.ts` (lines 628–782)
  - `src/modules/billing/invoices/invoice.repository.ts` (lines 362–378)
  - `src/modules/billing/entitlements/entitlement.service.ts` (lines 74–217, 527–544)
  - `src/modules/platform/notifications/notification.service.ts` (lines 52–63, 132–160)
  - `src/modules/storage/pools/pool.service.ts` (lines 28, 66–77)
  - `src/modules/send/emails/email.repository.ts` (lines 599–627, 820–836)
  - `src/modules/send/events/event.service.ts` (lines 124–147, 370–403, 933–942)

## 12. Handoff Notes
- Do NOT invent rules for Free additional-message packages (B2) or zero-value invoice settlement (B3).
- Do NOT overwrite, reset, clean, or silently stash the 4 pre-existing modified files on `feat/send-deliverability`.
- Do NOT modify global reference docs (`AGENT/foundation/*`, BRD, Schema Lessons, etc.).

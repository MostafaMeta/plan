# Task Handoff — Send Daily Usage, Stats, Monthly Quotas, Overage Billing & Retention

**Last Updated:** 2026-12-06 16:20 +02:00  
**Current Status:** Awaiting Approval  
**Current Workflow:** Stage 1  
**Last Updated By:** Current task agent

## 1. Task Objective
- Implement Send daily usage reporting (`GET /api/v1/send/usage?month=YYYY-MM`), public stats (`GET /v1/stats?from&to`), monthly plan quota entitlement (`send.monthly_messages` + `send_overage_1k` catalog seed + fast Redis monthly check), period-end metered overage billing (`send` → `billing/index.ts` with `invoice_lines.kind = 'overage'`, VAT from `platform_settings`, and prepaid wallet debit `wallet_ledger.reason = 'overage'`), and 13-month `send_usage_daily` retention.
- Plan: `AGENT/features/send-usage-overage/IMPLEMENTATION_PLAN.md`

## 2. Current State
- Stage 1 mandatory discovery, BRD/Schema Lessons/project-context/codebase review, and implementation planning are **completed**.
- Last completed step: Saved `AGENT/features/send-usage-overage/IMPLEMENTATION_PLAN.md` and stopped at the Stage 1 approval gate.
- Current approval boundary: **Stage 1 hard stop**. No application code, tests, schemas, migrations, seeds, Postman files, or Git branches have been modified or created.

## 3. Completed Work
- Verified actual repository state across `HEAD` (`feat/send-deliverability`, `95d84ee`) and `origin/main` (`bb6197e`), identifying key facts:
  - `send_usage_daily` table + CHECK constraints already exist in `prisma/schema/send.prisma` and `20261130120000_send_messages_events_suppressions_usage`.
  - `src/modules/billing/wallet/` is already fully implemented (`debitWallet`, `getWalletBalance`, `WalletLedgerReason.overage`, `walletRenewalDebitJob`).
  - `send.log_retention_days` (and `support.level` on `origin/main`) are already seeded in `prisma/seed/catalog.seed.ts`; `send.monthly_messages` and `send_overage_1k` are missing.
  - `send_usage_daily` counting is already implemented (`sent` at acceptance in `email.repository.ts#commitAcceptedMessages`; `delivered`, hard `bounced`, `complained` in `event.service.ts#DeliveryResultService.applyInTransaction` per `send-events` D6/D6u).
- Created `AGENT/features/send-usage-overage/IMPLEMENTATION_PLAN.md` covering all 14 mandatory sections and surfacing 4 unresolved decisions (`Q1`–`Q4`).

## 4. Remaining Work
- Obtain user decisions on `Q1`–`Q4` and explicit Stage 1 approval + exact feature branch name.
- Stage 2: Create approved feature branch from freshly fetched `origin/main`, implement approved scope, run permitted offline checks/tests, update Postman collection and docs, write `IMPLEMENTATION_REPORT.md` and `AGENT/PR/send-usage-overage.md`.
- Pre-PR Verification Gate (optional, separate approval): `npm run db:seed` / real MySQL+Redis integration tests.
- Stage 3 (separate approval + exact commit message): Commit and push feature branch.
- Stage 4 (optional, separate approval): Live HTTP E2E testing.

## 5. Decisions and Questions
- **Confirmed user decisions:** None yet.
- **Rejected proposals:** None yet.
- **Pending questions (in `IMPLEMENTATION_PLAN.md` §3.2):**
  - `Q1`: Confirm keeping existing `send-emails` PQ-2 (`sent` at acceptance) and `send-events` D6/D6u (hard bounces only) counting semantics vs. counting soft bounces.
  - `Q2`: Confirm entitlement key name `send.monthly_messages` (`int`, `messages/month`).
  - `Q3`: Confirm behavior at monthly limit — hard-block `send_free` (`429 MONTHLY_LIMIT_EXCEEDED`), allow paid Send plans into billable overage.
  - `Q4`: Confirm overage billing model — daily job billing completed UTC calendar months, `Math.ceil(overageMessages / 1000)`, standalone overage invoice, all-or-nothing wallet debit (`reason: "overage"`), and 0-total `paid` invoice while Q-01 provisional price is `0`.

## 6. Approvals and Restrictions
- **Explicitly approved:** Stage 1 discovery and planning only (via `/start-task`).
- **Still requiring explicit approval:**
  - Stage 1 plan approval + exact feature branch name (required before Stage 2).
  - Pre-PR Verification Gate (required before any `prisma migrate`, `prisma generate`, `db:seed`, or real DB/Redis tests).
  - Stage 3 approval + exact commit message (required before `git commit` / `git push`).
  - Stage 4 approval (required before any live HTTP E2E testing).

## 7. Git State
- **Current branch:** `feat/send-deliverability` (tracking `origin/feat/send-deliverability`)
- **HEAD commit:** `95d84ee3ba8e18180b5e3542f453457a29f37dfb`
- **Remote `origin/main`:** `bb6197e` (ahead of `feat/send-deliverability` by PRs #70–#75)
- **Working-tree status (pre-existing unrelated changes, preserved untouched):**
  - `M .gitignore`
  - `M docs/postman/Mail-Real all team.postman.json`
  - `M src/modules/send/emails/email.repository.ts`
  - `M tests/integration/send/deliverability.integration.test.ts`
- **New untracked Stage 1 files:**
  - `AGENT/features/send-usage-overage/IMPLEMENTATION_PLAN.md`
  - `AGENT/features/send-usage-overage/HANDOFF.md`
- **Commit/push status:** Nothing committed or pushed.

## 8. Verification Results
- Commands executed: Read-only Git inspection and documentation/source searches only.
- No code, build, lint, typecheck, Prisma, or test commands executed during Stage 1.

## 9. Blockers and Risks
- Pre-existing uncommitted modifications in 4 files on `feat/send-deliverability` must be preserved carefully before switching/creating the new feature branch from `origin/main` in Stage 2.
- Circular dependency risk on `src/modules/billing/index.ts` if `overage.service.ts` imports `kashier-webhook.jobs.ts` or `identity/index.ts` — mitigated in plan §6 by importing only cycle-free helpers and verifying with `npm run check:circular`.

## 10. Next Permitted Action
- Wait for the user to answer `Q1`–`Q4`, explicitly approve `AGENT/features/send-usage-overage/IMPLEMENTATION_PLAN.md`, and provide the exact Stage 2 feature branch name.
- Requires explicit user approval before any branch creation or code modification.

## 11. Evidence and References
- Plan: `AGENT/features/send-usage-overage/IMPLEMENTATION_PLAN.md`
- Verified source files: `prisma/schema/send.prisma`, `prisma/schema/billing.prisma`, `prisma/schema/catalog.prisma`, `prisma/migrations/20261130120000_send_messages_events_suppressions_usage/migration.sql`, `prisma/seed/catalog.seed.ts`, `src/modules/send/events/event.{repository,service,routes,controller,schemas}.ts`, `src/modules/send/emails/email.{repository,service,routes}.ts`, `src/modules/send/tiers/{tier.service,quota-lua}.ts`, `src/modules/send/send.jobs.ts`, `src/modules/billing/{index,billing.jobs}.ts`, `src/modules/billing/wallet/wallet.service.ts`, `src/modules/billing/invoices/{invoice.repository,invoice.service}.ts`, `src/modules/billing/payments/{payment.repository,payment.service,order-snapshot.schema}.ts`, `src/modules/billing/kashier-webhooks/kashier-webhook.jobs.ts`, `src/modules/billing/entitlements/entitlement.service.ts`, `src/modules/catalog/quote/{quote.service,quote}.ts`, `src/apps/{api,worker}.ts`, `src/core/queue/schedules.ts`.

## 12. Handoff Notes
- Do not modify or discard the 4 pre-existing modified files on `feat/send-deliverability`. When Stage 1 is approved, verify with the user how to handle those uncommitted files if they conflict with `git checkout -b <branch> origin/main`.
- On `origin/main`, `catalog.seed.ts` also includes `support.level` on Send plans and `order-snapshot.schema.ts` includes `custom_offer`; Stage 2 edits will be made cleanly on top of fetched `origin/main`.

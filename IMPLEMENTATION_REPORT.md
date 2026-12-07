# Implementation Report — Send Daily Usage, Stats, Monthly Quotas, Message Credits, Overage Billing & Retention

**Feature folder:** `AGENT/features/send-usage-overage/`
**Branch:** `feat/send-usage-overage` (created from `origin/main` `87c213af81f0c6244a05e23d7e2b6c0a47c99cd6`)
**Stage:** Stage 2 complete — stopped before any commit, push, or database operation.
**Report date:** 2026-12-07

---

## 1. Feature Overview
Implements the approved Stage 1 plan:
- **Monthly metering & enforcement** of `send.monthly_messages` on the canonical Send plans (Free 3,000 / Starter 50,000 / Growth 200,000 / Scale 1,000,000), resolved through Entitlements. Free stops with `429 MONTHLY_LIMIT_EXCEEDED`; paid plans continue into overage.
- **Additional message credits** for every Send plan (Free included): 1 unit = 1,000 messages, paid by Wallet or Kashier, independent FIFO lots valid for the purchase UTC month + the next one, consumed before the included allowance.
- **Durable 80% / 100% usage warnings** (bilingual email + in-app) to the Owner and active Developers.
- **Dashboard usage** (`GET /api/v1/send/usage`), **credits** (`GET /api/v1/send/credits`, `POST /api/v1/send/credits/purchase`) and **public stats** (`GET /v1/stats`).
- **Completed-month overage billing** (daily 01:30 UTC) with strict A2 historical plan resolution from a new Billing plan-history table, and **Send-only deferred plan changes (C6)**.
- **13-month retention** of `send_usage_daily`.

## 2. Requirements Coverage
| Requirement | Coverage |
|---|---|
| Q1 — keep PQ-2 / D6 / D6u counting | `send_usage_daily` and the delivery counters are untouched; monthly usage = Σ `sent` (acceptance). Soft bounces stay out of `bounced` (no change to `event.service.ts`). |
| Q2 / B1 — `send.monthly_messages` on canonical codes | Seeded (`catalog.seed.ts`); resolved by `resolveProductEntitlement` (override → live Send plan → `send_free`), no hardcoded limits in Send logic. |
| B2 — credits | `send_credit_lots` / `send_credit_consumptions`; wallet + Kashier purchase; grant only after committed debit / verified webhook; `UNIQUE source_invoice_id`; FIFO `expires_at, purchased_at, id`; rollover window `creditLotWindow`; expired never consumed; credits → included → overage (paid only). |
| B3 — provisional price 1 piaster / 1,000 | `send_overage_1k` seeded `priceMonthlyPiasters = 1n`, priced via `quote()` + `vat_rate`. |
| Q3 — Free hard stop | Pre-flight + authoritative in-transaction guard; `Retry-After` to next UTC month; batch partial admission. |
| Q4.1–Q4.4 — overage billing | `send-overage-billing` `30 1 * * *`; completed month `[start, end)`; `ceil(/1000)`; standalone idempotent invoice via `billing/index.ts`; all-or-nothing wallet (`overage`) else `open` + Kashier. |
| Q-HIST-1 / Q-HIST-2 strict A2 | `subscription_plan_history` + backfill; `listPaidSendEntitlementsAt(periodEnd − 1ms)` + overrides effective at `asOf`; no proration/splitting/exception. |
| C6 — Send-only deferral | Send upgrades deferred like downgrades; Workspace/Personal unchanged. |
| M1 — warnings | Templates seeded; `send_usage_warnings` + transactional outbox; critical listener with per-(recipient, channel) dedupe; `completed_at` only after all deliveries; Redis never consulted. |
| BRD §28 — 13 months | `runSendUsageRetention` on `daily-retention-cleanup`. |
| C3 — Free wallet top-up | `topUpWallet` admits an active tenant with an enabled Send product. |

## 3. Files Created/Modified

### Created
| File | Purpose |
|---|---|
| `prisma/migrations/20261210120000_send_usage_overage/migration.sql` | New tables, columns, ENUM value, CHECKs, FKs, idempotent backfill (prepared only). |
| `src/modules/send/events/usage.math.ts` | Canonical formulas, thresholds, UTC month bounds, lot window, retention cutoff. |
| `src/modules/send/events/credit.repository.ts` | Lots: idempotent insert, listing, eligible sums, FIFO consumption in-tx, refund in-tx. |
| `src/modules/send/events/credit.service.ts` | Purchase orchestration, idempotent grant, listing with status/cursor. |
| `src/modules/send/events/usage.repository.ts` | Daily rows, month sums, warning ledger, retention batches. |
| `src/modules/send/events/usage.service.ts` | Monthly policy gate, dashboard, public stats, warning listener, retention, overage run. |
| `src/modules/send/events/usage.{schemas,controller,routes}.ts` | Zod schemas, controllers, routers (`sendUsageRoutes`, `sendCreditRoutes`, `publicStatsRoutes`). |
| `src/modules/billing/overage/overage.service.ts` | `send_overage_1k` pricing, wallet/Kashier credit purchase, overage invoicing, A2 lookup. |
| `src/modules/billing/overage/overage.constants.ts` | Shared dependency-free constants (addon code, route key, metered set, tx bounds). |
| `src/modules/billing/subscriptions/subscription-plan-history.repository.ts` | Plan interval record/close, paid intervals at `asOf`, override at `asOf`. |
| `AGENT/api/testing/send-usage-stats-api.md` | API testing contract. |
| `AGENT/PR/send-usage-overage.md` | PR description. |
| Tests | `usage.math.test.ts`, `usage.service.test.ts`, `usage.routes.test.ts`, `usage.wiring.test.ts`, `credit.service.test.ts`, `credit.repository.test.ts`, `emails/email.repository.monthly.test.ts`, `billing/overage/overage.service.test.ts`, `billing/overage/send-usage-overage.hooks.test.ts`, `billing/subscriptions/subscription-plan-history.repository.test.ts`, `billing/subscriptions/subscription.service.send-deferral.test.ts`, `prisma/seed/send-usage-overage.seed.test.ts`. |

### Modified
| File | Change |
|---|---|
| `prisma/schema/send.prisma`, `identity.prisma` | 3 Send models + `Tenant` back-relations. |
| `prisma/schema/billing.prisma` | `SubscriptionPlanHistory` + enum; `EntitlementOverride.createdAt/revokedAt`; `WalletLedgerReason.credit_purchase`. |
| `prisma/README.md` | §28 constraints/raw-SQL note. |
| `prisma/seed/catalog.seed.ts` | `send.monthly_messages` key + values; `send_overage_1k` (price `1n`); `AddonSeed.priceMonthlyPiasters`. |
| `prisma/seed/platform.seed.ts` | 4 warning templates (ar/en). |
| `src/core/errors/{error-codes,messages.en,messages.ar}.ts` | `MONTHLY_LIMIT_EXCEEDED` (429). |
| `src/core/events/events.ts` | `billing.send_credits_purchased`, `send.usage_warning_triggered`. |
| `src/core/queue/schedules.ts` | `send-overage-billing` `30 1 * * *`. |
| `src/apps/worker.ts` | Dispatch overage job; retention runs log + usage handlers. |
| `src/modules/send/emails/email.repository.ts` | Monthly input to the acceptance tx (FOR UPDATE, FIFO consumption, guard, warnings + outbox); cancel credit refund; `MonthlyQuotaGuardRejectedError`. |
| `src/modules/send/emails/email.service.ts` | Injected `MonthlyQuotaGate`; single/batch pre-flight; error mapping. |
| `src/modules/send/{send.events,send.jobs,send.router,public-api.router,index}.ts` | Listeners, jobs, routes, exports. |
| `src/modules/billing/index.ts` | Public surface for Send. |
| `src/modules/billing/entitlements/entitlement.service.ts` | `resolveProductEntitlement`. |
| `src/modules/billing/kashier-webhooks/kashier-webhook.jobs.ts` | Plan-history writes (activation, renewal, legacy paid change); `send_credits` / `send_overage` actions. |
| `src/modules/billing/billing.jobs.ts`, `dunning/dunning.service.ts` | Close plan interval on cancellation (at period end) / dunning end. |
| `src/modules/billing/subscriptions/subscription.service.ts` | C6 deferral. |
| `src/modules/billing/payments/{order-snapshot.schema,payment.repository,payment.service}.ts` | New snapshots; `overage` line kind + optional invoice id; metered add-on guard. |
| `src/modules/billing/invoices/invoice.repository.ts` | `findExistingOverageInvoice`; overage excluded from expiry void. |
| `src/modules/billing/wallet/wallet.{repository,service}.ts` | `credit_purchase`; Send Free top-up. |
| `docs/postman/Mail-Real all team.postman.json` | Folder 41 (5 requests) + `sendCreditInvoiceId` variable. |
| `AGENT/project-context/{API_ARCHITECTURE,DATABASE_ARCHITECTURE,BACKGROUND_JOBS_AND_EVENTS,MODULE_DEPENDENCIES,MODULE_CATALOG,NOTIFICATIONS,KNOWN_LIMITATIONS_AND_RISKS}.md` | Additive sections. |
| Existing tests | `email.service.test.ts`, `wallet.service.test.ts`, `kashier-webhook.jobs.test.ts`, `dunning.service.test.ts`, `payment.service.addons.test.ts`. |

**Deleted:** none.

## 4. Architecture
- **HTTP:** `usage.routes.ts` (dashboard on `sendRouter` `/usage`, `/credits`; public on `publicApiRouter` `/stats`) → `usage.controller.ts` → `usageService` / `creditService` → repositories (raw SQL) and `billing/index.ts`.
- **Send acceptance:** `EmailService` → `MonthlyQuotaGate` (= `usageService`) pre-flight → `PrismaEmailRepository.commitAcceptedMessages({ monthly })` → `creditRepository` + `usageRepository` + `outbox` inside the same transaction.
- **Billing:** `overage.service.ts` (re-exported by `billing/index.ts`) uses `quote()`, `paymentRepository`, `paymentService.openSessionForInvoice`, `invoiceRepository`, wallet helpers, `subscriptionPlanHistoryRepository`; imports identity/platform files directly (cycle-safe).
- **Events:** Billing → `billing.send_credits_purchased` → Send critical listener (grant). Send acceptance → `send.usage_warning_triggered` → Send critical listener (notify). Kashier webhook handles `send_credits` / `send_overage` snapshot actions.
- **Jobs:** `send-overage-billing` and the usage part of `daily-retention-cleanup` run under `withSendSystemLock`.

## 5. Database Changes
- **Prepared, NOT executed:** migration `20261210120000_send_usage_overage` (see PR §4 / `prisma/README.md` §28) and seed source changes.
- **Executed database operations:** **none** (no migrate, generate, seed, db push, or real DB/Redis test).
- Business rules in the DB: lot CHECKs (units ≥ 1, messages = units × 1000, 0 ≤ remaining ≤ purchased, expiry > purchase), consumption delta ≠ 0, warning threshold ∈ {80,100}, history window CHECK, UNIQUEs on `source_invoice_id` and `(tenant, month, threshold)`, `RESTRICT` FKs (lot ← consumptions; history → tenant/subscription/plan).

## 6. Endpoints
New: `GET /api/v1/send/usage`, `GET /api/v1/send/credits`, `POST /api/v1/send/credits/purchase`, `GET /v1/stats`. Modified behaviour: `POST /v1/emails`, `POST /v1/emails/batch`, `POST /api/v1/billing/wallet/top-up`, `POST /api/v1/billing/subscriptions/:id/change` (+ preview), add-on quote/checkout. Contracts: `AGENT/api/testing/send-usage-stats-api.md`; Postman folder `41 - Send Service - Usage, Credits & Stats`.

## 7. Code Reuse
`quote()` (catalog pricing, price changes, `vat_rate`), `calcVatBigInt`/`toMoney`/`bigintToPiasters`, `paymentRepository.createDraftInvoice`/`findBillingProfile`, `paymentService.openSessionForInvoice`, `lockTenant`/`debitWallet`/`getWalletBalance`, Kashier invoice-claim path + `markProcessed`, `applyRenewalActivationInTx`, `outbox.add` + outbox relay + `eventBus.subscribeCritical`, `notify()` + `normalizeNotificationDedupeKey`, `findActiveTenantUsersByRoles`, `tierRepository.findByTenantId`, `withSendSystemLock`, `idempotency()` + `getCheckpoint`/`setCheckpoint`, `validate`, `requireAuth`/`requireStatus`/`requireRole`/`requirePermission`/`apiKeyAuth`/`apiKeyRateLimiter`/`requireScope`, `planService.getPlanEntitlements`, `planRepository`, `alertSink`, existing error-handler `Retry-After` support.

## 8. Security & Concurrency
- Tenant from `ctx.actor` only; every query tenant-scoped and parameterized; lot grant refuses a tenant mismatch; purchase requires `billing.buy`; credits only after committed debit / verified webhook; metered add-on blocked from subscription checkout.
- Concurrency design and invariants: PR §6. Locks: `send_accounts FOR UPDATE` (monthly path) → lots via FIFO index `FOR UPDATE` → idempotency → messages → usage_daily → warnings; refund uses the same lot order before usage_daily; Billing `tenants FOR UPDATE` for wallet/overage; `system_locks` for jobs. No mail L1–L8 tables involved.
- **Unverified on real MySQL:** actual lock acquisition order with `FORCE INDEX`, gap-lock interaction with concurrent lot inserts, CHECK enforcement, backfill.

## 9. Testing Results
**Executed and passed**
| Command | Result |
|---|---|
| `npx prisma validate` | "The schemas at prisma\schema are valid" |
| `npm run typecheck` (`tsc --noEmit`) | exit 0 |
| `npm run check:circular` | "No circular dependency found!" (906 files) |
| `npm run lint` | exit 0 — 0 errors, 10 warnings (pre-existing `no-console`, `tools/staff-bootstrap.ts`) |
| New/updated suites (targeted runs) | all passing: `usage.math`/`credit.repository`/`usage.service`/`credit.service` 59; `email.repository*` 26; `email.service` 22; `usage.routes` 33; `overage.service` 16; `subscription-plan-history.repository` 16; `subscription.service.send-deferral` 6; `kashier-webhook.jobs` 88; hooks + dunning + addons 79; wiring + seeds 42 |

**Executed — full suite `npm test`:** 301 suites (296 passed, 5 failed); **4,238 tests: 4,213 passed, 14 failed, 11 todo**; 36.9 s.

**Executed and failed (pre-existing, not caused by this branch):** the 14 failing tests were re-run on a detached `origin/main` (`87c213a`) worktree with the same `node_modules`; the failing test names are identical (diffed, zero branch-only failures):
- `invoice-pdf.service.test.ts` (1): "Invalid environment configuration" in the out-of-process PDF render.
- `payment.service.test.ts` (1): checkpoint with payUrl.
- `subscription.service.test.ts` (8): root cause verified for "downgrade: 0 due" — the fixture `currentPeriodEnd 2026-12-01` is now in the past, so the subscription is treated as lapsed (`downgrade_while_lapsed`). The other 7 are in the same date-dependent paths but were not individually diagnosed.
- `meeting.service.test.ts` (2), `api-key.routes.test.ts` (2: `/v1/api-keys` → 404).
- `real.captcha.test.ts` failed in the first full run and on the baseline, passed in the final run (flaky).

**Not executed / blocked (Stage 2 prohibitions):** `prisma migrate deploy|dev|reset`, `prisma generate`, `npm run db:seed`, `prisma db push`, `npm run test:integration:real`, Stage 4 HTTP E2E. Needed: an approved non-production MySQL 8.0.16+ + Redis target. Risk: real lock/CHECK/backfill behaviour and the `credit_purchase` Prisma enum value (needs regenerated client) are unverified.

**Mocked-test caveat:** route and service tests mock Prisma and Redis; they do not prove MySQL/Redis behaviour.

## 10. Pre-PR Verification Gate
Not requested, not approved, not executed. Recommended gate scope: `prisma migrate deploy` + `prisma generate` + scoped seed on an approved local/test DB; real-DB tests for concurrent FIFO consumption (no overspend), concurrent threshold crossings (one warning row), cancel-refund vs acceptance (no deadlock), backfill correctness, wallet CHECKs.

## 11. Unresolved Issues
- Final pricing pending BRD Q-01 (commercial, non-blocking).
- Deviations/decisions taken in Stage 2 that the user should review (see §14): no Redis monthly counter; skip-and-log when the monthly entitlement is unresolvable; C6 edge rules (`mixed_change`, `plan_change_while_lapsed`); metered add-on checkout guard; overage invoices not dunned.
- Pre-existing failing tests on `main` (14) — out of scope, not fixed.

## 12. Final Status
Stage 2 implementation complete and offline-verified (prisma validate, typecheck, circular, lint, Jest). Remaining: Pre-PR Verification Gate (optional, separate approval), Stage 3 commit/push (separate approval + exact message), Stage 4 (optional, separate approval). **No commit, push, or DB operation was performed.**

---

## 13. Questions & Answers
| # | Question | Answer / decision | Effect | Status |
|---|---|---|---|---|
| 1 | Approve Stage 1 and give the branch name? | User: "I explicitly approve Stage 1 … proceeding to Stage 2 on … `feat/send-usage-overage`". | Branch created from fetched `origin/main`. | Confirmed |
| 2 | Does `findActiveTenantUsersByRoles` / `send_health_daily` exist on `origin/main`? (user instruction §1.3) | Verified: `identity.public.ts:206` (re-exported by `identity/index.ts`, used by `health.service.ts`); `send_health_daily` in `send.prisma` + `event.service.ts`/`health.repository.ts`. | No new identity helper needed; no sibling-branch dependency. | Verified |
| 3 | Purchase guard = `requirePermission("billing.buy")`? (user instruction §2) | Verified `/billing/wallet/top-up` (`wallet.routes.ts`) and `/billing/checkout` (`payment.routes.ts`) use it; implemented identically. | Route guard. | Confirmed |
| 4 | Q1–Q4, B1–B3, M1, Q-HIST-1, Q-HIST-2 (A2), C6 | Confirmed in Stage 1 (plan §3.1). | Implemented as specified. | Confirmed (prior) |
| 5 | Behaviour when `send.monthly_messages` cannot be resolved for sending? | Not asked; agent decision: skip monthly enforcement + error log (mirrors plan §11.2 "skip & alert" for overage) so a missing seed never blocks all sending. | `resolvePolicy → null`. | Decided by agent — **for user review** |

## 14. Problems Encountered & Resolutions
| # | Problem | Discovered | Root cause | Resolution | Files | Verification |
|---|---|---|---|---|---|---|
| 1 | `origin/main` advanced since Stage 1 (`bb6197e` → `87c213a`). | `git fetch` at setup. | PR #76 (`feat/send-ip-pools`) merged — it was the Stage 1 base HEAD. | Reported; no plan impact; branched from `87c213a`. | — | `git log bb6197e..origin/main` |
| 2 | `npx jest` failed to parse ESM. | First test run. | Project runs Jest with `--experimental-vm-modules`. | Used `npm test`. | — | Suites ran. |
| 3 | 12 regressions after implementation (10 `EmailService`, 1 repo SQL-shape, 1 wallet). | Full run vs baseline diff. | New default `MonthlyQuotaGate` hits a Prisma mock without `subscription`; nested `Prisma.sql` not flattened by the mock; new `tenantProduct.findFirst` call. | Stub gate injected in tests; literal FOR SHARE/FOR UPDATE statements; wallet test mocks the lookup + new C3 test. | `email.service.test.ts`, `email.repository.ts`, `wallet.service.test.ts` | Suites pass; 0 branch-only failures. |
| 4 | 14 failing tests in the full suite. | Full run. | Pre-existing on `main` (time-bomb dates, env in child process, 404 route, meetings, flaky captcha). | Not fixed (out of scope); evidence recorded. | — | Identical names on `origin/main` worktree. |
| 5 | `GET /v1/stats?from=2026-12-01T00:00:00Z` → 500. | New route test. | Zod runs `.refine` after a failed regex; `new Date(invalid).toISOString()` throws. | Refine made total (`Date.parse` + NaN check). | `usage.schemas.ts` | Route test → 422. |
| 6 | Seed templates had raw newlines inside string literals (parse error). | ESLint. | Backslash escapes collapsed by the shell heredoc used to write the edit. | Repaired with a script using `chr(92)`. | `platform.seed.ts` | Lint + seed tests pass. |
| 7 | Possible lock-order cycle between scheduled-cancel refund and acceptance. | Design review while coding. | Acceptance locks lots in FIFO order; refund locked by id. A first fix (refund takes `send_accounts FOR UPDATE`) could deadlock with the pause drain (`send_accounts FOR SHARE` → message rows) because cancel already holds the message row. | Reverted that fix; both paths lock lots through `FORCE INDEX (send_credit_lots_fifo_idx)` in FIFO order; refund runs before `send_usage_daily`. | `credit.repository.ts`, `email.repository.ts` | SQL-shape tests; real behaviour → Gate. |
| 8 | `Promise.all` inside an interactive transaction. | Self-review. | Parallel queries on one tx connection. | Made sequential. | `email.repository.ts` | Tests pass. |
| 9 | Import cycle risk `billing/index` → overage → `kashier-webhook.jobs` → `identity/index` → `billing/index`. | Design. | Re-exported service would import the webhook file. | Overage service imports identity/platform files directly; small local post-commit helpers (PDF enqueue, owner notify) duplicate the webhook helpers. | `overage.service.ts` | `check:circular` 0 cycles. |
| 10 | New tables not in the generated Prisma client (no `prisma generate` allowed). | Typecheck planning. | Stage 2 restriction. | Raw SQL for all new tables/columns; one cast for `credit_purchase`. | repositories, `wallet.repository.ts` | Typecheck exit 0; runtime needs regenerated client (documented). |
| 11 | Scripted edits wrote LF line endings on files checked out as CRLF. | `git diff` warnings. | Python write with `newline=''`. | No content impact (git normalizes; diff = real changes only). Left as is. | modified files | `git diff --stat` 1748+/58−. |

## 15. Decisions & Changes History
| Decision | Alternatives | Approval | Reason |
|---|---|---|---|
| Implement per approved plan (Q1–Q4, B1–B3, M1, Q-HIST-1/2, C6). | — | User (Stage 1 approval). | — |
| **No Redis monthly counter** (plan §5.2 #8 listed one). | Redis counter mirroring PQ-2 daily. | **Not approved — agent deviation, for review.** | MySQL is authoritative in-tx; a second Redis source of truth needs its own reconciler. Pre-flight cost = 3 indexed reads (Free only). |
| Unresolvable entitlement → skip enforcement + log. | Fail closed (block sending). | Agent decision — for review. | Avoid a missing seed blocking all Send traffic; mirrors plan's overage skip & alert. |
| C6 edge rules: Send upgrade mixed with seat/interval → `mixed_change`; while lapsed → `plan_change_while_lapsed`; deferred upgrade skips add-on removal scheduling (renewal sweep handles eligibility). | Allow mixed / immediate on lapse. | Agent decision derived from existing downgrade rules — for review. | Keeps one consistent "deferred change" rule set. |
| `send_overage_1k` blocked in generic add-on checkout. | Seed inactive (would break `quote()`), or leave purchasable. | Agent decision — for review. | Otherwise paid Send tenants could buy it as a recurring add-on. |
| Optional `id` on `createDraftInvoice`; wallet checkpoint before tx. | Checkpoint after commit. | Agent decision. | Prevents double debit on crash-retry. |
| Overage invoice standalone (no `subscriptionId`), excluded from expiry void, not dunned. | Link to subscription. | Plan said standalone + expiry exclusion; "not dunned" is a consequence — for review. | Avoid renewal/dunning machinery side effects. |
| Pricing via `quote({ planCode: "send_free", addons: [send_overage_1k] })`, add-on line only. | Direct addon price lookup. | Agent decision within plan ("catalog/quote"). | Reuses price changes + VAT logic. |
| Backfill limit falls back to confirmed B1 values if the catalog seed has not run. | Insert 0. | Agent decision. | Avoid paid tenants being skipped for the first billed month after deploy. |
| `GET /send/credits` keyset pagination (`limit`, `cursor`). | Return all lots. | Plan "paginated/sorted" — shape chosen by agent. | Bounded responses. |
| Retention: log + usage handlers via `Promise.allSettled`, first failure rethrown. | Sequential (second skipped on first failure). | Agent decision. | Independent handlers. |
| Rejected during implementation: refund taking `send_accounts FOR UPDATE`. | — | Agent (reverted). | Deadlock risk with pause drain (Problem 7). |
| No change to live `resolve()` reading `revoked_at`. | Filter revoked overrides. | Agent decision. | Column unread by Prisma client until regeneration; nothing writes it yet. |

No implementation-plan file changes were made in Stage 2.

## 16. All Changes & Modifications History
| # | Category | What changed | Why | Files | Status | Verification |
|---|---|---|---|---|---|---|
| 1 | Git | Branch `feat/send-usage-overage` from fetched `origin/main` `87c213a`. | User approval. | — | implemented | `git status`, `git rev-parse HEAD` |
| 2 | Database | 3 Send tables, plan-history table, override columns, ledger ENUM value, backfill. | B2, M1, A2. | schema files, migration | **prepared not applied** | `prisma validate` |
| 3 | Database | Seeds: monthly entitlement, `send_overage_1k`, templates. | Q2/B1/B3/M1. | seed files | **prepared not applied** | seed tests |
| 4 | Code | Usage math, credit + usage repositories/services, schemas, controller, routes, wiring. | Endpoints, gate, jobs. | `src/modules/send/events/*` | implemented | unit/route tests |
| 5 | Code | Acceptance tx monthly accounting; cancel refund; gate in `EmailService`. | Q3/B2/M1. | `email.repository.ts`, `email.service.ts` | implemented | tests |
| 6 | Code | Billing overage/credit service, constants, plan-history repo, entitlement resolver, exports. | B2/Q4/A2. | billing files | implemented | tests |
| 7 | Code | Plan-history hooks (activation, renewal, legacy change, cancellation, dunning end). | A2. | `kashier-webhook.jobs.ts`, `billing.jobs.ts`, `dunning.service.ts` | implemented | hooks tests |
| 8 | Code | C6 deferral. | C6. | `subscription.service.ts` | implemented | deferral tests |
| 9 | Code | Kashier `send_credits`/`send_overage`; snapshots; invoice helpers; wallet reason + Send Free top-up; metered guard. | B2/Q4/C3. | billing files | implemented | tests |
| 10 | Code | Error code, events, schedule, worker dispatch. | — | core/app files | implemented | typecheck, wiring test |
| 11 | Code | Zod refine fix. | Problem 5. | `usage.schemas.ts` | implemented | route test |
| 12 | Code | Lot lock order via FIFO index; refund before usage_daily. | Problem 7. | `credit.repository.ts`, `email.repository.ts` | implemented | SQL-shape tests |
| 13 | Tests | 12 new test files; updates to 5 existing test files (stub gate, C3, Kashier, dunning, addons). | Coverage + new dependency. | listed in §3 | implemented | full suite |
| 14 | Docs | API doc, PR doc, report, handoff, 7 project-context sections, `prisma/README.md` §28. | Stage 2 deliverables. | `AGENT/**`, `prisma/README.md` | implemented | review |
| 15 | Docs | Postman folder 41 + variable. | §10.1. | `docs/postman/…json` | implemented | `JSON.parse` OK; +300/−0 |
| 16 | Config/deps | None. | — | — | — | — |
| 17 | Reverted | `send_accounts FOR UPDATE` in credit refund. | Deadlock risk. | `credit.repository.ts` | reverted | — |
| 18 | Abandoned | Nested `Prisma.sql` lock fragment; `Promise.all` in tx; unused `listTenantsWithSentInMonth`. | Mock fidelity / tx safety / unused. | `email.repository.ts`, `usage.repository.ts` | abandoned | tests |
| 19 | Other | Temporary detached `origin/main` worktree (scratchpad) with a `node_modules` junction, used only to run baseline tests; junction removed first, then `git worktree remove`. | Baseline evidence. | none in repo | removed | `git worktree list`, `node_modules` intact, 8 stashes intact |

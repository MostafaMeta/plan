# Send Deliverability — Implementation Report

**Feature folder:** `AGENT/features/send-deliverability/`
**Branch (approved):** `feat/send-deliverability`
**Stage:** Stage 2 complete (Wave 1 + Wave 2 + targeted `U1-A` correction `A2 → A1`). No Pre-PR Gate, Stage 3 or Stage 4 action was performed by the agent.
**Plan:** Rev. 4 (Finalized) + U1-A Correction (2026-12-03).

> ⚠️ **Repository-state incident (must be resolved by the user, see "Problems" P-9):** during Wave 2 an external actor (git identity `MostafaWasfyElbaz`, not the agent) committed the Wave 1 + Wave 2 code/test/prisma work as `95d84ee` on `feat/send-deliverability` (2026-12-03 17:04 +0200) and then checked out `feat/send-templates-suppressions` (19:01). The agent's later Postman update is now an **uncommitted change on `feat/send-templates-suppressions`**. The agent did not commit, switch branches, stash or move any work.

---

## 1. Feature Overview
Automatic protection of Mail Real Send IP/domain reputation (BRD §11.2, FR-DLV-01/02/05/06, UC-06, §14.3, §24):
- Durable per-tenant daily health aggregates (`send_health_daily`) and an exact distinct-message index (`send_health_message_days`), written atomically with delivery-result ingestion.
- Daily rolling 30-day health evaluation (00:15 UTC) with recipient-level Option B rates, a `>= 7` distinct-qualifying-message gate, state-transition warnings (email + `account.health_warning` customer webhook) and **automatic pause evaluated immediately for every account (U1-A = A1)**.
- One shared pause + queued-message cancellation flow for auto-pause and manual staff pause; worker/reconciler fencing for in-flight messages (Q8/C3/C4).
- Automatic tier upgrades (`trial → starter`, `starter → trusted` under U1-B = B1), manual staff tier/limit changes, trial owner phone/email verification, removal of the hardcoded enterprise limit.
- Worker-only content checks and a staff review queue.
- Staff `/admin/v1/send/*` API; additive customer visibility on `GET /api/v1/send/account`.

## 2. Requirements Coverage
| Requirement | Implementation | Verification |
|---|---|---|
| FR-DLV-02 / Q1 / C1 / C2 | `health.service.ts` (`computeHealthRates`, `decideHealthAction`, `evaluateAll`), `health.repository.ts` (bounded DISTINCT, `[start, end)`), `event.service.ts` (ingestion), retention pruning | `health.service.test.ts`, `health.repository.test.ts`, `event.service.test.ts` (mocked) |
| U1-A = A1 | Coverage deferral removed from evaluation; warn + pause evaluated immediately once eligible | dedicated A1 tests + mutation check (reintroducing a deferral turned 11 tests red) |
| U1-B = B1 | `tryAutoUpgradeStarterToTrusted` (data coverage AND monitoring coverage via `send.health_tracking_started_at`, `tenants.created_at`, plan retention) | B1 boundary tests (T0+16d..T0+29d pending, T0+30d upgrade, new accounts, manual promotion) |
| Q2 `account.health_warning` | webhook schemas/repository/service/worker/reconciler, `send.events.ts` critical listener | webhook service/worker/routes tests |
| Q3 transitions | `findPreviousHealthWindowAction` + outbox only on entry into `warned` | Q3 tests (none→warned, warned→warned, warned→none→warned, warned→paused→resume→warned) |
| Q4 / Q5 content check & review | `content-check.service.ts`, `review-queue.{repository,service}.ts`, worker gate | content-check, review-queue, send.jobs tests |
| Q6 / Q7 tiers | `health.service.ts`, `tier.service.ts` | health/tier service tests |
| Q8 / C3 / C4 pause | `pauseAccountAndCancelQueued`, `drainAndCancelQueuedMessages`, `email.repository.ts` (`FOR SHARE`, cancel batch), worker Gate 1/2, reconciler Pass 1/2 | health, email repo/service, send.jobs tests |
| FR-ADM-02 / §5.2 staff API | `admin-send.{routes,schemas,controller}.ts` | `admin-send.routes.test.ts` (RBAC, `.strict()`, bilingual) |
| §12 / §24 settings never hardcoded | `health.settings.ts` fail-closed readers; `getTierRules` enterprise `null` | settings tests |

## 3. Files Created / Modified
All `src/`, `tests/`, `prisma/` files below are contained in commit `95d84ee` (made by the user's identity; see incident note). `AGENT/` files are gitignored and exist on disk only.

**Created (Wave 1):** `prisma/migrations/20261203120000_send_health_tier_changes_review_queue/migration.sql`; `src/modules/send/tiers/{health.settings,health.repository,health.service,content-check.service,review-queue.repository,review-queue.service,admin-send.schemas,admin-send.controller,admin-send.routes}.ts`.

**Modified (Wave 1):** `prisma/README.md`, `prisma/schema/{identity,send}.prisma`, `prisma/seed/platform.seed.ts`, `src/apps/{api,worker}.ts`, `src/core/errors/{error-codes,messages.en,messages.ar}.ts`, `src/core/events/events.ts`, `src/core/queue/schedules.ts`, `src/integrations/dns/{dns-resolver.interface,fixture.resolver,public.resolver}.ts`, `src/modules/billing/payments/payment.repository.ts`, `src/modules/domains/domains/domains.public.ts`, `src/modules/identity/identity.public.ts`, `src/modules/send/emails/email.repository.ts`, `src/modules/send/events/{event.repository,event.service}.ts`, `src/modules/send/{index,send.events,send.jobs}.ts`, `src/modules/send/tiers/{tier.repository,tier.service}.ts`, `src/modules/send/webhooks/{webhook.repository,webhook.schemas,webhook.service}.ts`.

**Modified in Wave 2 (U1-A correction):** `src/modules/send/tiers/health.service.ts` (A2 gate, `pauseDeferred`, deferral log removed), `src/modules/send/tiers/health.settings.ts` (`trackingStartedAt` removed from `HealthEvaluationConfig` only), migration + seed description strings for `send.health_tracking_started_at` (text only; the setting is kept).

**Created (Wave 2 tests):** `src/modules/send/tiers/{health.service,health.repository,content-check.service,review-queue.service,admin-send.routes}.test.ts`, `tests/integration/send/deliverability.integration.test.ts` (prepared, not executed).

**Modified (Wave 2 tests/setup):** `tests/setup/jest-env.ts` (real Decimal), `src/modules/send/tiers/{tier.service,tier.routes}.test.ts`, `src/modules/send/events/event.service.test.ts`, `src/modules/send/webhooks/{webhook.service,webhook.worker,webhook.routes}.test.ts`, `src/modules/send/emails/{email.service,email.repository}.test.ts`, `src/modules/send/{send.jobs,send.events}.test.ts`, `src/integrations/dns/fixture.resolver.test.ts`.

**Wave 2 docs/Postman:** `docs/postman/Mail-Real all team.postman.json` (**uncommitted, currently on `feat/send-templates-suppressions`**), `AGENT/features/send-deliverability/IMPLEMENTATION_PLAN.md` (surgical U1-A edits), this report, `AGENT/PR/send-deliverability.md`, `AGENT/api/testing/{send-tiers-api,send-webhooks-api}.md` (updated), `AGENT/api/testing/admin-send-api.md` (new), `AGENT/project-context/{API_ARCHITECTURE,DATABASE_ARCHITECTURE,BACKGROUND_JOBS_AND_EVENTS,MODULE_DEPENDENCIES,NOTIFICATIONS,KNOWN_LIMITATIONS_AND_RISKS}.md` (appended sections).

**Not touched by the agent:** `.gitignore` (pre-existing user change `AGENT.md → AGENTs.md`), the `{ maxWait, timeout }` change to `commitAcceptedMessages` now uncommitted on `feat/send-templates-suppressions`.

## 4. Architecture
- Routes → controllers → `HealthService` / `ReviewQueueService` → `HealthRepository` / `ReviewQueueRepository` (parameterized `Prisma.sql`, no regenerated client needed). Settings via `health.settings.ts` (imports no Send services → no cycle).
- Ingestion: `event.service.ts` appends health writes inside the existing result transaction; `send/events` never imports `send/tiers`.
- Warnings: `health.service` writes outbox `send.health_warning` only; `send.events.ts` wires the critical listener to `webhookService.fanOutHealthWarning`.
- Jobs: `send-health-check` (00:15) and `send-tier-upgrades` (00:45) on `maintenance`, single-runner via `system_locks`.
- `npm run check:circular`: 0 cycles.

## 5. Database Changes (prepared vs executed)
Prepared migration `20261203120000_send_health_tier_changes_review_queue` (NOT APPLIED): five new tables with hand-written CHECKs, Q2 XOR CHECKs + symmetric `hw_*` unique indexes, `INSERT IGNORE` of `send.health_tracking_started_at`, idempotent 37-day backfill from available `send_events`. Seed additions prepared (NOT RUN). Staging hardening guardrails present in source: explicit `utf8mb4_0900_ai_ci` on new tables, `UTC_TIMESTAMP(3)` / `UTC_DATE()` in all time predicates and inserts, `{ maxWait: 15_000, timeout: 30_000 }` (`SEND_LOCK_TX_OPTIONS`) on every locking deliverability transaction. **Executed DB operations: none.**

## 6. Endpoints
New: 8 × `/admin/v1/send/*` (see `AGENT/api/testing/admin-send-api.md`). Modified: `GET /api/v1/send/account` (additive fields; fail-closed on unseeded thresholds), webhook create/update (`account.health_warning`), delivery log (`healthWindowId`), `POST /v1/emails*` (trial owner verification, pause race).

## 7. Code Reuse
`requireStaff`/`requireStaffCan` and existing staff permissions; `validate`; `getSetting`; `notify`; `auditService.record`; outbox + event bus; existing webhook pipeline (SSRF, IP pinning, HMAC, retries, reconciler); `withSendSystemLock`; `finalizeClaimedMessageWithEvent`/`releaseClaimToQueued`; `FixtureDnsResolver`.

## 8. Security & Concurrency
- Tenant id always from `ctx.actor`; every tenant-owned query scoped by `tenant_id`; review rows re-check `tenant_id` against `send_messages`; health-warning dispatches re-check window ownership.
- Staff routes: `deliverability`/`super_admin` only; all mutations audited in-transaction; no bodies/secrets in responses, logs, audit or job payloads.
- Locks: `send_accounts FOR UPDATE` first in every mutating deliverability TX; `commitAcceptedMessages` takes `send_accounts FOR SHARE` first; review decisions lock `review_queue` then `send_messages`; health writes appended after `send_usage_daily` (Send lock order `send_accounts → send_idempotency → send_messages → send_usage_daily → send_health_daily → send_health_message_days`). Mail L1–L8 order unaffected.
- Constraints backing invariants: UNIQUE window, `tier_changes` CHECKs, `review_queue` UNIQUE + CHECKs, XOR CHECKs, `hw_*` uniques, `send_events UNIQUE (message_id, dedupe_key)`.
- Simultaneous-operation tests (mocked, lock-emulating fakes): auto vs manual pause, concurrent staff tier changes, concurrent trial upgrades, concurrent approve/reject, two workers racing one message, pause racing `POST /v1/emails`.

## 9. Testing Results (exact, executed by the agent on `feat/send-deliverability` before the external commit/checkout)
| Command | Result |
|---|---|
| `npx prisma validate` | exit 0 — "The schemas at prisma\schema are valid" |
| `npm run check:circular` | exit 0 — 814 files, no circular dependency |
| `npm run typecheck` | exit 0 |
| `npm run lint` | exit 0 — 0 errors, 10 warnings (pre-existing `no-console` in untouched `tools/staff-bootstrap.ts`) |
| `npm run build` | exit 0 |
| `npm test -- src/modules/send/tiers src/modules/send/webhooks src/modules/send/events src/modules/send/emails src/modules/send/send.jobs.test.ts src/modules/send/send.events.test.ts src/integrations/dns tests/setup/send-integration-helpers.test.ts` | exit 0 — **25 suites / 533 tests passed** |
| `npm test` (full) | exit 1 — 247/251 suites passed; **13 failed, 15 todo, 3331 passed (3359)**. All 13 failures pre-existing/unrelated (see P-7, P-8). |
- Baseline before Wave 2: 5 suites / 46 tests broken by Wave 1 (fake drift + new fail-closed settings) — all fixed by fixture updates, no assertion weakened.
- Mutation check: reintroducing an A2-style downgrade in `decideHealthAction` → 11 health tests failed; reverted.
- Postman: `JSON.parse` OK; diff +2810/−5 (only intended in-place edits).
- **Not executed / blocked (require Pre-PR Gate):** `prisma migrate deploy`, `prisma generate`, `npm run db:seed`, `npm run test:integration:real` (incl. `deliverability.integration.test.ts`). Stage 4 HTTP E2E not performed. Mocked tests prove nothing about real MySQL/Redis.
- **Not re-run after the external commit/checkout:** the working tree is now on another branch; `95d84ee`'s file list matches the verified Wave 1 + Wave 2 tree, but checks have not been re-executed against that commit.

## 10. Pre-PR Verification Gate
Not requested, not approved, not executed. Proposed scope for a future gate: apply the migration to an authorized non-production MySQL, `prisma generate`, platform seed, `npm run test:integration:real -- deliverability` (plus existing send suites).

## 11. Unresolved Issues
1. **P-9 incident** — branch switched and work committed externally; Postman update stranded on `feat/send-templates-suppressions`. User decision required.
2. Theoretical review race (stale claim reads `pending`, then staff reject → message left `queued`, never delivered). Documented only.
3. `EMAIL_NOT_VERIFIED` message text ("...before signing in") reused for the trial send gate.
4. Pre-existing unrelated failing tests (P-7, P-8).

## 12. Final Status
Implementation and offline verification complete for the approved scope with U1-A = A1 and U1-B = B1 unchanged. DB/Redis verification pending a separately approved Pre-PR Gate. Branch/commit state requires the user's attention before any Stage 3.

---

## Questions & Answers
| # | Question | Answer (as confirmed) | Effect | Status |
|---|---|---|---|---|
| Q1 | Window, cadence, formula, bounce scope, minimum volume | 30-day rolling UTC window, daily 00:15 UTC, Option B recipient rates, hard + soft bounces, min 7 | `computeHealthRates`, `evaluateAll` | Confirmed |
| C1 | Does the minimum count distinct messages? | Yes — distinct messages with ≥1 qualifying outcome inside `[D-30d, D)` (Rev. 4 exact semantics) | `send_health_message_days`, bounded DISTINCT | Confirmed |
| C2 | How to survive 3/14-day log retention | Durable `send_health_daily` + backfill from available `send_events`; retention unchanged | new tables, pruning rule | Confirmed |
| Q2 | Customer webhook for warning? | Yes — `account.health_warning` in this task | webhook extension | Confirmed |
| Q3 | Warning frequency | Only on transition into Warning | preceding-window check | Confirmed |
| Q4 | Content checks | All 4, worker-side, first 20 messages regardless of tier | content-check service | Confirmed |
| Q5 | Status during review / rejection | Keep enum: `queued` while pending, `failed` on reject | review repository | Confirmed |
| Q6 | Auto upgrades | trial→starter: sendable domain + any succeeded payment; starter→trusted: ≥200 outcomes + criteria | health service | Confirmed |
| Q7 | Enterprise limit edit | Update limit without `tier_changes`; unchanged → 409 | `changeTierByStaff` | Confirmed |
| Q8 / C3 | Cancel queued on pause (auto AND manual) | Yes, shared flow, `cancelled`, no refund | drain + gates | Confirmed |
| C4 | Expired lease on paused account, `unknown` probe | finalize `failed` + alert, never re-enqueue | reconciler Pass 2 | Confirmed |
| U1-A | Auto-pause during `T0..T0+27d` | Initially **A2** (Rev. 4 Finalized); **changed by the user to A1** before Wave 2: evaluate warn and auto-pause immediately from T0 once ≥7 distinct messages | A2 gate removed in Wave 2 | Confirmed (A1); A2 superseded |
| U1-B | starter→trusted coverage gate | **B1**: data coverage AND monitoring coverage + Q6 criteria; manual promotion always allowed | unchanged | Confirmed, unchanged |
| W2-1 | May the global Decimal mock be extended? | Yes (task 0B), prefer the real implementation | `jest-env.ts` uses Prisma runtime Decimal | Decided per instructions |

## Problems Encountered & Resolutions
| # | Problem | Discovery | Root cause | Resolution | Files | Verification |
|---|---|---|---|---|---|---|
| P-1 | 46 tests / 5 suites failing after Wave 1 | first Wave 2 run | fakes lacked new repo methods (`incrementHealthDaily`, `findOwnerVerification`, cancel methods); new fail-closed settings unseeded in mocks | extended fakes; seeded settings/stubs in tests; default verified owner for existing trial fixtures | event/tier/send.jobs/tier.routes tests | suites green |
| P-2 | Jest suites "failed to run" | running `npx jest` directly | ESM needs `--experimental-vm-modules` | use `npm test` | — | — |
| P-3 | Decimal mock had no arithmetic | reading `jest-env.ts` | string-only mock | delegate to `@prisma/client/runtime/library` Decimal | `tests/setup/jest-env.ts` | billing/invoice suites still green; boundary tests exact |
| P-4 | `GET /account` returned 500 in route tests | tier.routes failures | thresholds read fail-closed; `$queryRaw` mock returns `[[1]]` | seed thresholds and stub window query in the test | `tier.routes.test.ts` | 13/13 |
| P-5 | SQL-shape helpers missed nested fragments | own tests | mocked `Prisma.join`/`raw` shapes | flattening helpers in tests | repository tests | green |
| P-6 | PowerShell alias `R` = `Invoke-History` | doc script | name clash | applied doc edits with Edit tool | `send-webhooks-api.md` | content checked |
| P-7 | `api-key.routes.test.ts` 2 failures | full run | `/v1/api-keys` never mounted; files identical to `HEAD` | none (out of scope) | — | pre-existing |
| P-8 | 11 failures in payment/subscription/meeting tests | full run | hardcoded 2026-12-01 fixtures vs current date | none (out of scope); proven by rerunning with the original `HEAD` jest-env (same 11 failures) | — | baseline rerun |
| P-9 | Branch switched + work committed externally | final `git status` | actions by the user's git identity outside the agent session (`95d84ee` 17:04, checkout 19:01 on 2026-12-03) | **unresolved — agent stopped; no git action taken** | Postman stranded on wrong branch | reflog evidence |
| P-10 | `src/` deviations from plan | test authoring | none found requiring a code fix beyond the U1-A correction | no Wave 2 bug fixes in `src/` | — | — |

## Decisions & Changes History
- Rev. 1–4 (Stage 1, user-approved): see plan revision history. U1-A = A2 and U1-B = B1 confirmed in Rev. 4 Finalized.
- **2026-12-03 (user):** U1-A changed A2 → A1; U1-B kept B1. Agent removed the A2 evaluation gate, `pauseDeferred` stat/flag and `send_health_auto_pause_deferred` log, and `trackingStartedAt` from `HealthEvaluationConfig`; kept `send.health_tracking_started_at` (migration, seed, settings key, `TrustedUpgradeConfig`), `tenants.created_at` lookup, `resolveRetentionDays`, `computeDataCoverageCompleteAt`, `computeMonitoringCoverageCompleteAt` — all used solely by U1-B. Plan edited surgically (header, revision row, §1.1, §1.3, §3.1, §3.2 coverage table/note/U1-A section, §3.3, §5.1, §11.2, §12.1, §14, §15); historical Rev. 4 row retained.
- **Agent engineering decisions (non-material):** clean the 5 new tables locally in the integration test (shared helper and its 16-table count test untouched); real Decimal delegation instead of a float approximation; Postman staff requests follow the collection's cookie-auth convention with `:tenantId` / `:id` path variables.
- Rejected: modifying `send-integration-helpers.ts` (wider blast radius); fixing the pre-existing api-key/date-rot tests (out of scope).

## All Changes & Modifications History
| Change | Why | Files | Status | Verified |
|---|---|---|---|---|
| Wave 1 schema/migration/seed/README | approved plan | `prisma/**` | prepared, not applied | `prisma validate` |
| Wave 1 production code | approved plan | `src/**` (see §3) | implemented (in `95d84ee`) | typecheck/lint/build/Jest |
| U1-A A2→A1 code correction | user decision change | `health.service.ts`, `health.settings.ts` | implemented | A1 tests + mutation check |
| T0 description text | remove stale U1-A wording | migration SQL, `platform.seed.ts` | prepared | review |
| Plan surgical update | remove A2 contradictions | `IMPLEMENTATION_PLAN.md` | done | grep audit |
| Decimal mock → real Decimal | approved 0B | `tests/setup/jest-env.ts` | implemented | full suite |
| Test fixture updates for Wave 1 contracts | broken fakes / fail-closed settings | existing send test files | implemented | green |
| New unit/route/concurrency tests | §12.1 coverage | 5 new test files + additions | implemented | 533 targeted tests pass |
| Real-DB integration suite | Gate prep | `tests/integration/send/deliverability.integration.test.ts` | prepared, NOT executed | lint only |
| Temporary probe test `zz-debug.test.ts` | diagnose api-key 404 | created then deleted | reverted | — |
| Temporary mutation in `decideHealthAction` | prove tests bite | created then reverted | reverted | — |
| Temporary restore of `HEAD` jest-env | baseline proof for P-8 | restored to agent version | reverted | diff stat |
| Postman additive update | §10.1 | `docs/postman/Mail-Real all team.postman.json` | done; **uncommitted on `feat/send-templates-suppressions`** | `JSON.parse` |
| API / project-context docs | §13 | `AGENT/api/testing/*`, `AGENT/project-context/*` | done | review |
| External commit `95d84ee` + checkout | **not an agent action** | 56 files | — | reflog |

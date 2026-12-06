# Implementation Report — Send IP Pools, Warm-up & Blocklist Monitoring

**Stage:** Stage 2 (implementation) — complete. Stopped before the Pre-PR Gate, Stage 3 and Stage 4.
**Branch:** `feat/send-ip-pools`, created from a freshly fetched `origin/main` at `bb6197e48d2cbd6c4eafd1cccaa111948b618a8c` (`Merge pull request #75 …/feat/drive-trash-and-user-limit`).
**Worktree:** `C:/Users/mosta/Desktop/New folder (7)/mailreal-backend-ip-pools`. This is a separate git worktree; why it is used is explained in Architecture.
**Plan:** `AGENT/features/send-ip-pools/IMPLEMENTATION_PLAN.md`, Rev. 5 approved, plus the Rev. 6 Stage 2 reconciliation note.
**Commit / push:** none. **Migrations applied:** none. **`prisma generate`:** not run. **DB / Redis writes:** none.

---

## 1. Feature Overview

Send sending IPs are managed by staff. Per-IP daily warm-up caps are enforced when the delivery worker picks an IP. IPs and Send domains are checked hourly against DNSBLs. A listed IP stops being used, and a listed Send domain is blocked from sending. Staff and owners are notified.

BRD: FR-DLV-03, FR-DLV-04, FR-DLV-07, FR-DLV-08, FR-PER-17, FR-ADM-02, FR-ADM-04, §30.

## 2. Requirements Coverage

| Requirement / decision | Implemented in | Status |
|---|---|---|
| FR-DLV-03 / D1: tier → shared pool (`send.tier_ip_pools`); dedicated pool used exclusively | `ip-selection.service.ts`, `ip-pool.settings.ts` | Implemented, unit-tested |
| FR-DLV-04 / D8: dedicated pools for Enterprise only, one per tenant | `ip-pool.service.ts#createPool`, `UNIQUE(tenant_id)` | Implemented, unit- and route-tested |
| FR-DLV-08 / D2 / D10: 30-step warm-up, daily idempotent step | `warmup.service.ts`, `send-ip-warmup` | Implemented. The schedule is provisional, `TODO(ops)`. |
| D3 / N2: per-unique-recipient reservation, reuse on retry, unknown outcome never refunded | `ip-capacity.lua.ts`, `send.jobs.ts` step 3c | Implemented (Lua logic tested against a mocked eval) |
| D9 / N1: wait instead of fail; warm-up-aware delays; durable scan beyond 31 days | `send.jobs.ts#delayAfterRelease`, `queued-age-scan.service.ts`, `reconcileSendDelivery({scope:"aged"})` | Implemented |
| O-1: never-fit stays queued; single-transaction ledger, outbox and release; alert at most every 24 h; ledger reset on assignment | `ip-pool.repository.ts#recordNeverFitAndRelease`, `#assignIpToClaimedMessage` | Implemented |
| N3: one durable `queued_24h` alert per message | `send_message_alerts`, `recordQueuedAlerts` (`FOR SHARE` gate) | Implemented |
| FR-DLV-07 / D4 / D5: hourly DNSBL, dedicated resolvers, provider codes, strict aggregation | `dnsbl.providers.ts`, `blocklist.service.ts` | Implemented |
| D14 / N5: Send-only domain block, 403 `SEND_DOMAIN_BLOCKLISTED`, `sendBlocklisted` field, hourly wait, cancel at 24 h (O-3/O-4), owner notification | `domains.public.ts`, `email.service.ts`, `send.jobs.ts#handleBlockedDomain`, `blocklist.service.ts#expireBlockedDomains`, `ip-pool.jobs.ts` | Implemented |
| D11 / N4 / O-2: pause/resume/retire; moves need a paused IP, no in-flight messages and a reason; dedicated moves are `super_admin` only; per-tenant audit | `ip-pool.service.ts#patchIpAddress`, `permissions.ts` | Implemented |
| D15 / N6: `configuration_version` compare-and-set; MTA readiness gate; reconcile | `send-ip-sync`, `send-ip-sync-reconcile`, `FakeMailServer` | Implemented (fake adapter only) |
| D16 / D17: staff alerts in `ar`; system audit for flips | `ip-pool.jobs.ts`, `blocklist.service.ts` | Implemented |
| D7: `dedicated_ip` add-on seeded inactive | `catalog.seed.ts` | Prepared, not executed |
| FR-PER-17: Send IPs separate | Separate pool kinds; selection only from Send pools | Implemented |

## 3. Files Created / Modified

Source: `git status` / `git diff --stat` in the worktree. It shows 41 modified tracked files (+3,662 / −25), 20 new untracked files and 2 new migration directories (22 entries, 3,985 lines). The full list is in `AGENT/PR/send-ip-pools.md` §8.

Docs (main tree, `AGENT/` is gitignored):
- This report.
- `HANDOFF.md`.
- `AGENT/PR/send-ip-pools.md`.
- `AGENT/api/testing/send-ip-pools-api.md` (new), and section P of `AGENT/api/testing/api-inventory.md`.
- Appended sections in `AGENT/project-context/`: `BACKGROUND_JOBS_AND_EVENTS`, `MODULE_DEPENDENCIES`, `DATABASE_ARCHITECTURE`, `EXTERNAL_INTEGRATIONS`, `CONFIGURATION_REFERENCE`, `KNOWN_LIMITATIONS_AND_RISKS`, `NOTIFICATIONS`.
- The plan's Rev. 6 note.

## 4. Architecture

- **Feature slice:** `src/modules/send/ip-pools/` follows the slice convention (routes → schemas → controller → service → repository). Domain services: selection, warm-up, blocklist and queued-age scan. Jobs live in `ip-pool.jobs.ts`, and listeners are registered in the worker only (via `send.events.ts`).
- **Module boundaries:** cross-module access goes only through `identity.public`, `domains.public` and `platform/index`. `check:circular` reports 0 cycles.
- **Raw SQL:** all new DB access is parameterized raw SQL (`Prisma.sql`), so the code does not depend on a regenerated Prisma client, which is gated.
- **Isolation strategy:** the main tree was on `feat/send-deliverability` with 4 uncommitted user files (`.gitignore`, the Postman collection, `email.repository.ts`, `deliverability.integration.test.ts`). To preserve them exactly, I did not switch branches in place. Instead I ran `git fetch origin main` and `git worktree add -b feat/send-ip-pools <sibling dir> origin/main`.
  - Before and after, I verified the SHA-256 checksums of the 4 files plus the plan, and the unchanged stash list. The 4 files were never staged, reset or stashed.
  - `node_modules` in the worktree is a directory junction to the main tree's `node_modules`.

## 5. Database Changes (prepared vs executed)

| Change | Prepared | Executed |
|---|---|---|
| Migration `20261209120000_send_ip_pools_blocklist`: 4 tables, CHECKs, RESTRICT FKs, seeds 4 shared pools | Yes | **No** |
| Migration `20261209120100_domains_send_blocklisted_at`: INSTANT add column | Yes | **No** |
| Prisma schema models and enums; `prisma/README.md` §27 | Yes (`prisma validate` OK) | n/a |
| `prisma generate` | n/a | **No** (not authorized) |
| Seeds: 8 settings, 3 template keys (5 channel rows), `dedicated_ip` inactive | Yes (seed unit test passes) | **No** |

## 6. Endpoints

There are 5 staff endpoints under `/admin/v1/send` (see `AGENT/api/testing/send-ip-pools-api.md`). The customer-visible changes are `403 SEND_DOMAIN_BLOCKLISTED` and the `sendBlocklisted` field on Send domain responses.

Postman: folder "40 - Admin Send IP Pools" (6 requests) and 2 variables. The JSON was validated, and the diff is +474 lines with no change to existing content. The patch script asserts that pre-existing content is identical.

## 7. Code Reuse

Reused existing code:
- `requireStaff`, `requireStaffCan`, `validate`, `AppError` and messages.
- `auditService` (including the system actor), the outbox and `eventBus.subscribeCritical`, `notify()` with `dedupeKey`.
- `system_locks`, `withTransaction`.
- `isPublicIp` (network-guard), `validateDnsName`.
- The existing DNS `resolveA`, the MailServer adapter proxy, `reconcileSendDelivery` (extended with a scope), the pagination conventions, and the BullMQ `QUEUE_NAMES` and schedules.

Nothing parallel was built.

## 8. Security & Concurrency

Security:
- Staff-only routes, with a two-level permission and a service re-check against locked rows.
- Platform-global tables; the only tenant link is verified.
- Job payloads carry IDs only.
- Audit rows are written in the same transaction, one per affected tenant.
- Inputs are canonicalized and parameterized.

Concurrency:
- Lock order `send_accounts` → `ip_pools` → `ip_addresses`. The domain block uses L1 `domains`.
- The Redis Lua scripts are atomic.
- The worker assignment and release are fenced by `claim_token`.
- Compare-and-set versioning for the MTA sync.
- The ledger uses a `FOR SHARE` parent check, and its delete is ordered inside retention.
- UNIQUE and CHECK constraints back the application checks.

Concurrency tests (mocked): parallel reservations against the cap, stale compare-and-set, duplicate warm-up runs, lease contention, and retried and stale jobs. Real-DB concurrency is **not verified**.

**Deletion-path verification (requested):**
- `grep` over `src/`, `prisma/seed/`, `tools/` and `scripts/` on `bb6197e` + this branch.
- The only `DELETE FROM send_messages` is `PrismaEventRepository.deleteExpiredBatch` (`src/modules/send/events/event.repository.ts`), called only from `event.service.ts` log retention.
- There is no Prisma `sendMessage.delete*`, no partition drop and no TRUNCATE.
- Inside that single `db.$transaction`, the order is:
  1. Select the batch `FOR UPDATE`.
  2. Delete the webhook rows.
  3. `DELETE send_events`.
  4. **`DELETE send_message_alerts`**.
  5. `DELETE send_messages`.

## 9. Testing Results

All results below come from the worktree, run on 2026-12-06. Jest suites are run with Prisma mocked globally and Redis stubbed. **No result proves real MySQL or Redis behaviour.**

| Check | Command | Result |
|---|---|---|
| Prisma schema | `npx prisma validate` (dummy localhost `DATABASE_URL`, no connection) | **PASSED**: "The schemas at prisma\schema are valid", exit 0 |
| Lint | `npm run lint` | **PASSED**: 0 errors, 10 warnings, all pre-existing; exit 0 |
| Circular deps | `npm run check:circular` | **PASSED**: "No circular dependency found!", exit 0 |
| Typecheck | `npx tsc --noEmit` | **133 errors, identical line-for-line to the clean `origin/main` baseline (133)**. They come from the stale generated Prisma client, because `prisma generate` is not authorized. **0 new errors; 0 errors in any file this branch touches.** exit 2, the same as the baseline. |
| Unit | `npm run test:unit -- --runInBand` | 278 suites: **273 passed, 5 failed**. Tests: **3,925 passed, 14 failed, 10 todo** (3,949 in total). The 14 failures are **identical** to a clean `origin/main` baseline run and are pre-existing and unrelated: `invoice-pdf.service`, `payment.service`, `subscription.service`, `meeting.service`, `api-key.routes`. |
| Feature suites (inside the unit run) | — | All **PASS**: `ip-selection`, `warmup`, `dnsbl.providers`, `blocklist`, `queued-age-scan`, `ip-pool.jobs`, `ip-pool.service`, `ip-pool.routes`, `ip-pool.repository`, `send.jobs`, `email.service`, `domains.public.send-block`, `fake.mail-server.sending-ip`, `fixture.resolver`, `permissions` |
| Seed test (outside `src/`) | `npm test -- prisma/seed/send-ip-pools.seed.test.ts` | **PASSED**: 15/15 |
| Integration (mocked) | `npm run test:integration -- --runInBand` | **PASSED**: 7/7 suites, 48 passed, 1 todo |
| Postman | `JSON.parse` + `git diff --stat` | **PASSED**: valid JSON, +474 / −0 |

**Not executed / blocked:**
- `npm run test:integration:real`. **Blocked:** it needs Pre-PR Gate approval plus applied migrations and generated client. Target: an approved local or staging MySQL and local Redis `/15`. Risk: the raw SQL and CHECKs are unverified against real MySQL 8.
- `prisma migrate deploy` and `prisma generate`. **Blocked:** not authorized.
- Seeds. **Blocked:** not authorized.
- Live HTTP E2E. **Not executed:** Stage 4 is not authorized.
- Real MTA and DNSBL. **Not executed:** there is no real adapter and no licensed resolvers.

## 10. Pre-PR Verification Gate

**Not started, not authorized.** Required later, with separate approval:
- `prisma migrate deploy` of the 2 migrations to an approved non-production target.
- `prisma generate`.
- A scoped seed.
- `npm run test:integration:real`.

Before running the real suites, `tests/setup/send-integration-helpers.ts#cleanSendIntegrationState` should also clear `send_message_alerts`, `blocklist_checks`, `ip_addresses` and dedicated `ip_pools` rows. This is not changed in Stage 2. The existing real suites do not invoke the delivery worker, so they are not affected by the IP requirement.

## 11. Unresolved Issues

1. The real MailServer adapter lacks `setSendingIp`, `getSendingIp` and `sourceIp`. These are proven against the fake adapter only (plan §15/§16).
2. DNSBL resolvers and licensing are an Ops prerequisite. With the seeded `[]`, results are inconclusive.
3. The warm-up schedule needs Operations sign-off (D2).
4. `blocklist_checks` has no retention (D12, follow-up).
5. The real-integration cleanup list needs the new tables before gate runs (see §10).
6. Pre-existing, unrelated failures on `origin/main` (see §9) are not fixed, because they are out of scope.

## 12. Final Status

Stage 2 is **complete**. All offline checks were run and their results are reported in §9. DB- and Redis-dependent checks are **blocked / not executed** pending the Pre-PR Gate. No commit, push, merge, migration, generation, seed, or DB/Redis write was performed. Waiting for the user's explicit approval for any next stage.

---

## 13. Questions & Answers

| # | Question | Answer (user) | Effect | Status |
|---|---|---|---|---|
| D1–D17 | Rev. 1 proposed decisions (tier map, schedule, counting, cadence, resolvers, add-on, pool creation, waiting, markers, transitions, retention, coordination, domain listing, versioning, alert locale, system audit) | Ruled individually: accepted, with D13 rejected and D14 changed to block sending | Rev. 2 | Confirmed |
| N1–N6 | Wait-until-capacity, cross-IP over-count, queued-age threshold, transfer permission, domain block semantics, MTA versioning | Confirmed as proposed, with O-1…O-4 left open | Rev. 3 | Confirmed |
| O-1 | Never-fit message behaviour | Stays queued; critical alert at most every 24 h | Rev. 4 / Rev. 5 sequence | Confirmed |
| O-2 | Scope of the dedicated transfer permission | Any move into or out of a dedicated pool → `super_admin` | Rev. 4 | Confirmed |
| O-3 | Meaning of "cancel" after 24 h | Soft delete: terminal `cancelled`, payload deleted, job removed, row kept | Rev. 4 | Confirmed |
| O-4 | Include future-scheduled messages? | Yes | Rev. 4 | Confirmed |
| Rev. 5 | Narrow corrections (F1 §10.4/T-Q4, O-1 sequence, reset semantics, retention guarantees) | Requested by the user | Rev. 5 | Confirmed |
| Stage 2 | Approval | Stage 1 approved. Branch `feat/send-ip-pools` from the latest `origin/main`. Preserve existing changes. Re-verify the deletion path. No migrate, generate, seed, DB/Redis writes, commit or push. Do not modify `deliverability.integration.test.ts`. | This stage | Confirmed |
| Instruction files | Newer V2 instruction files appeared on disk | Keep using the previously loaded instructions; do not re-read, modify, revert or stage the instruction/config files | Followed; files untouched | Confirmed |

## 14. Problems Encountered & Resolutions

| Problem | Found by | Root cause | Fix | Files | Verified |
|---|---|---|---|---|---|
| `npx jest` ESM syntax error | Test run | Jest needs `--experimental-vm-modules` | Use the `npm test` scripts | — | Suites run |
| `prisma validate` needs `DATABASE_URL` | Command error | Env validation | Passed a dummy localhost URL inline (no connection is made) | — | "valid" |
| 133 `tsc` errors | Typecheck | Stale generated client (generate is not authorized), which also affects the baseline | Compared against a clean `origin/main` baseline: 0 new errors | — | Baseline diff |
| `bullmq` mock lacked `DelayedError` | Unit test | Global mock incomplete | Added `MockDelayedError` | `tests/setup/jest-env.ts` | Worker tests pass |
| Existing worker tests reached real selection | Unit test | New dependency | Default `ipSelectionService` spies in `send.jobs.test.ts` | `send.jobs.test.ts` | Pass |
| Lint `prefer-const` | Lint | Code style | Fixed | ip-pools files | Lint 0 errors |
| Wrong fake helper names in tests | Test failure | API names | `queueSubmitOutcomes` / `setSubmissionStatusOverride` | tests | Pass |
| Route matrix returned 200 instead of 403 | Route test | Spy persisted across cases | `mockRestore` in `arrange` | `ip-pool.routes.test.ts` | Pass |
| 500 "Cannot read properties of null (reading '0')" | Route test | `mget` returned null under the mock | `Array.isArray` guard; `todayCount: null` | `ip-pool.service.ts` | Pass |
| DBL range too broad | Self-review | Undocumented codes | Documented codes only | `platform.seed.ts`, `dnsbl.providers.ts` | Seed test |
| Weak job-removal test | Self-review | Did not exercise failure | Real `failJobRemoval` harness option | tests | Pass |
| Junk block in `processIpSyncJob` | Self-review | Leftover code | Replaced with a static `db` import | `ip-pool.jobs.ts` | Tests, lint |
| Postman whole-file diff | `git diff --stat` | CRLF/LF mixing by the patch script | Restored the file from HEAD (my own change only); rewrote the script with explicit EOL handling | Postman JSON | +474 / −0, JSON valid |

## 15. Decisions & Changes History

- Rev. 1 → Rev. 5 plan revisions are as recorded in the plan's Revision History. Every decision was ruled by the user.
- Rev. 6 is a Stage 2 reconciliation with no decision changed. The points are listed below; none needed approval because none changes approved behaviour.
  - The existing `resolveA` was reused.
  - The block check is kept out of `evaluateSendable` to keep Q6.
  - The aged reconcile is implemented as a scope parameter.
  - The jest-env mock gained `DelayedError`.
- **Isolation via git worktree** (instead of an in-place checkout): chosen to satisfy "preserve existing changes exactly". In-place `checkout -b` was rejected because two of the 4 user-modified files are also changed on `origin/main`'s side or by this feature (`email.repository.ts`, Postman).
- **Rejected:** stashing the user changes (forbidden); modifying `deliverability.integration.test.ts` (forbidden); regenerating the Prisma client (gated).

## 16. All Changes & Modifications History

| Change | Why | Files | Status | Verification |
|---|---|---|---|---|
| Worktree and branch `feat/send-ip-pools` from `origin/main` `bb6197e` | Isolation | — | Implemented | `git branch`, `rev-parse`; main-tree checksums unchanged |
| 2 migrations | Schema | `prisma/migrations/2026120912*` | Prepared (not applied) | Review; `prisma validate` |
| Prisma models, enums and the `sendBlocklistedAt` field | Schema | `prisma/schema/*.prisma`, `prisma/README.md` | Implemented | `prisma validate` |
| Errors, events, schedules, permission, tenant-scope | Core | `src/core/**` | Implemented | Unit tests |
| DNS fixture per-resolver override | DNSBL tests | `src/integrations/dns/fixture.resolver.ts` (+ test) | Implemented | Unit test |
| MailServer versioned sending-IP contract + `sourceIp` | N6 / D15 | `src/integrations/mail-server/*` | Implemented (fake adapter only) | Unit test |
| identity/domains/platform boundary additions | Cross-module access | `*.public.ts`, `platform/index.ts`, `setting.schemas.ts` | Implemented | Unit tests |
| ip-pools module (15 source files) | Feature | `src/modules/send/ip-pools/**` | Implemented | Unit and route tests |
| Worker step 3c, blocked-domain handling, reconcile scope | Delivery | `send.jobs.ts`, `email.repository.ts`, `worker.ts` | Implemented | `send.jobs.test.ts` |
| Send API block | D14 | `email.service.ts` (+ test) | Implemented | Unit test |
| Retention ledger delete | §3.4-L | `event.repository.ts` | Implemented | Code review and grep |
| Staff routes mount | API | `api.ts` | Implemented | Route tests |
| Seeds | Settings, templates, add-on | `platform.seed.ts`, `catalog.seed.ts` | Prepared (not executed) | Seed unit test |
| Postman folder | Docs | Postman JSON | Implemented | JSON.parse; diff +474 |
| First Postman attempt (mixed EOL) | — | Postman JSON | **Reverted** (restored from HEAD in the worktree) | `git diff --stat` |
| Docs (report, PR, API, inventory, project-context, plan Rev. 6, handoff) | Deliverables | `AGENT/**` (gitignored) | Implemented | Manual cross-check against code |
| Temporary baseline worktree of `origin/main` (for baseline test and tsc comparison) | Baseline evidence | — | Removed safely (junction unlinked first; the main `node_modules` was verified intact) | `git worktree list` |

# Implementation Report — Send IP Pools, Warm-up & Blocklist Monitoring

**Stage:** Stage 2 (implementation) — complete. Stopped before the Pre-PR Gate, Stage 3 and Stage 4.
**Branch:** `feat/send-ip-pools`, created from a freshly fetched `origin/main` at `bb6197e48d2cbd6c4eafd1cccaa111948b618a8c` (`Merge pull request #75 …/feat/drive-trash-and-user-limit`).
**Worktree:** `C:/Users/mosta/Desktop/New folder (7)/mailreal-backend-ip-pools`. This is a separate git worktree; why it is used is explained in Architecture.
**Plan:** `AGENT/features/send-ip-pools/IMPLEMENTATION_PLAN.md`, Rev. 5 approved, plus the Rev. 6 Stage 2 reconciliation note.
**Commit / push:** none. **Migrations applied:** none. **`prisma generate`:** not run. **DB / Redis writes:** none.
**Follow-up (2026-12-06, user request):** D14 alignment and integration-test cleanup, offline only. See §17. The §9 figures are from that run.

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
| D14 / N5: Send-only domain block decided in the single `evaluateSendable`, 403 `SEND_DOMAIN_BLOCKLISTED`, `sendBlocklisted` field, hourly wait, cancel at 24 h (O-3/O-4), owner notification | `domains.public.ts#evaluateSendable` / `#evaluateSendDomainForTenant` / `#findDomainByNameForTenant`, `email.service.ts`, `send.jobs.ts#handleBlockedDomain`, `blocklist.service.ts#persistDomain` / `#expireBlockedDomains`, `ip-pool.jobs.ts` | Implemented and unit-tested (§17.1). The Q6 interaction is an open question. |
| D11 / N4 / O-2: pause/resume/retire; moves need a paused IP, no in-flight messages and a reason; dedicated moves are `super_admin` only; per-tenant audit | `ip-pool.service.ts#patchIpAddress`, `permissions.ts` | Implemented |
| D15 / N6: `configuration_version` compare-and-set; MTA readiness gate; reconcile | `send-ip-sync`, `send-ip-sync-reconcile`, `FakeMailServer` | Implemented (fake adapter only) |
| D16 / D17: staff alerts in `ar`; system audit for flips | `ip-pool.jobs.ts`, `blocklist.service.ts` | Implemented |
| D7: `dedicated_ip` add-on seeded inactive | `catalog.seed.ts` | Prepared, not executed |
| FR-PER-17: Send IPs separate | Separate pool kinds; selection only from Send pools | Implemented |

## 3. Files Created / Modified

Source: `git status` / `git diff --stat HEAD` in the worktree, after the §17 follow-up. It shows 43 modified tracked files (+3,950 / −60), 21 new untracked files and 2 new migration directories (23 entries, 4,292 lines). At the end of Stage 2 the figures were 41 files (+3,662 / −25) and 22 entries (3,985 lines). The full list is in `AGENT/PR/send-ip-pools.md` §8.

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

All results below come from the worktree, run on 2026-12-06. Lint, circular, typecheck, unit and mocked-integration figures were re-run after the §17 follow-up. The Prisma, seed and Postman rows are from the Stage 2 run; their files were not touched by the follow-up. Jest suites are run with Prisma mocked globally and Redis stubbed. **No result proves real MySQL or Redis behaviour.**

| Check | Command | Result |
|---|---|---|
| Prisma schema | `npx prisma validate` (dummy localhost `DATABASE_URL`, no connection) | **PASSED**: "The schemas at prisma\schema are valid", exit 0 |
| Lint | `npm run lint` | **PASSED**: 0 errors, 10 warnings, all pre-existing; exit 0 |
| Circular deps | `npm run check:circular` | **PASSED**: "No circular dependency found!", exit 0 |
| Typecheck | `npx tsc --noEmit` | **133 errors, identical line-for-line to the clean `origin/main` baseline (133)**. They come from the stale generated Prisma client, because `prisma generate` is not authorized. **0 new errors; 0 errors in any file this branch touches.** exit 2, the same as the baseline. |
| Unit | `npm run test:unit -- --runInBand` | 278 suites: **273 passed, 5 failed**. Tests: **3,937 passed, 14 failed, 10 todo** (3,961 in total; Stage 2 was 3,925 passed, and the +12 are the §17 tests). The 14 failures are **identical** to a clean `origin/main` baseline run and are pre-existing and unrelated: `invoice-pdf.service`, `payment.service`, `subscription.service`, `meeting.service`, `api-key.routes`. |
| Feature suites (inside the unit run) | — | All **PASS**: `ip-selection`, `warmup`, `dnsbl.providers`, `blocklist`, `queued-age-scan`, `ip-pool.jobs`, `ip-pool.service`, `ip-pool.routes`, `ip-pool.repository`, `send.jobs`, `email.service`, `domains.public.send-block`, `fake.mail-server.sending-ip`, `fixture.resolver`, `permissions` |
| Seed test (outside `src/`) | `npm test -- prisma/seed/send-ip-pools.seed.test.ts` | **PASSED**: 15/15 |
| Integration (mocked) | `npm run test:integration -- --runInBand` | **PASSED**: 7/7 suites, 56 passed, 1 todo (Stage 2: 48; the +8 are the cleanup-scope tests) |
| New real-DB suite, type-check only | `tsc -p <scratch tsconfig>` over `ip-pools-cleanup.integration.test.ts` + `send-integration-helpers.test.ts` (the project `tsconfig` covers only `src/`) | **PASSED**: 0 errors in these files. The suite itself was **not executed**. |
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

The cleanup of `send_message_alerts`, `blocklist_checks`, `ip_addresses` and dedicated `ip_pools` has since been added to `cleanSendIntegrationState` (§17.2). It is verified offline only. The Gate should also run `tests/integration/send/ip-pools-cleanup.integration.test.ts`, which is the real-MySQL proof of the cleanup scope. The existing real suites do not invoke the delivery worker, so they are not affected by the IP requirement.

## 11. Unresolved Issues

1. The real MailServer adapter lacks `setSendingIp`, `getSendingIp` and `sourceIp`. These are proven against the fake adapter only (plan §15/§16).
2. DNSBL resolvers and licensing are an Ops prerequisite. With the seeded `[]`, results are inconclusive.
3. The warm-up schedule needs Operations sign-off (D2).
4. `blocklist_checks` has no retention (D12, follow-up).
5. ~~The real-integration cleanup list needs the new tables.~~ Done offline (§17.2). The real-DB proof is pending the Gate.
5a. ~~Q6 × D14 open question.~~ **Resolved, Option B** (§18).
5b. ~~Legacy whole-table cleanup.~~ **Accepted by the user** (disposable test DB). It is not a blocker. Safeguards added (§18).
6. Pre-existing, unrelated failures on `origin/main` (see §9) are not fixed, because they are out of scope.

## 12. Final Status

Stage 2 is **complete**, and the §17 follow-up (D14 alignment and integration cleanup) is complete offline. All offline checks were run and their results are reported in §9. DB- and Redis-dependent checks are **blocked / not executed** pending the Pre-PR Gate. No commit, push, merge, migration, generation, seed, or DB/Redis write was performed. Waiting for the user's explicit approval for any next stage.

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
| Follow-up | Scope of the post-Stage-2 follow-up | User: (1) verify and enforce D14: the block is independent of DNS status, a single unified `evaluateSendable` path for API and worker, 403 `SEND_DOMAIN_BLOCKLISTED`, workers never submit, clearing never touches DNS state, clear only when every required provider is conclusively clean; do not silently redefine D14. (2) Safe, test-scoped cleanup of the IP Pools tables with preservation tests. No DB operations, commit, push or later stage. | §17 | Confirmed (user instruction) |
| Q6 × D14 | Should a Send-blocked domain still count as a "sendable domain" for the Q6 `trial → starter` upgrade? | **Option B (user).** It counts only when verified AND `send_blocklisted_at IS NULL`. It is eligible again once cleared. Clearing never touches verification. Kept separate from the send-permission checks. | `hasSendableDomainForTenant` enforces the block. The `enforce: false` interim was removed. | **Confirmed** |
| Cleanup scope | Is the whole-table legacy cleanup acceptable? | **Yes (user):** disposable test DB; deleting all of its data is acceptable. Verify the effective DB is `mailreal` and always restore FK checks. | Legacy cleanup kept. An effective-DB check (`SELECT DATABASE()`) was added, plus FK-restore tests. | **Confirmed** |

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
| (Follow-up) The D14 block lived outside `evaluateSendable` | Code trace against plan §3.2 D14 rule 3 | Rev. 6 point (2) moved it out to keep Q6 unchanged. That put the decision in two caller-side branches. | `evaluateSendable(domain, sendBlock)` with a required block input; Q6 passes `enforce: false` | `domains.public.ts` | Unit tests §17.1 |
| (Follow-up) Worker preflight race | Code review of `send.jobs.ts` preflight | Sendability and the block flag were two reads. A block cleared between them gave "not sendable" plus "not blocked", which meant a permanent `SEND_DOMAIN_NOT_VERIFIED` on a verified domain. | Worker uses `evaluateSendDomainForTenant`, which returns `{ sendable, sendBlocklistedAt }` from one snapshot | `send.jobs.ts`, `domains.public.ts` | `send.jobs.test.ts` "D14 single decision" test |
| (Follow-up) `LAST_INSERT_ID()` in the real cleanup suite | Self-review | Not reliable across pooled Prisma connections | Select the check id by its unique target instead | `ip-pools-cleanup.integration.test.ts` | Type-check only (suite not executed) |
| (Follow-up) The new real suite is not type-checked by `npm run typecheck` | `tsconfig` review | `include: ["src/**/*"]` | Ad hoc scratch `tsconfig` over the two test files | — | 0 errors |

## 15. Decisions & Changes History

- Rev. 1 → Rev. 5 plan revisions are as recorded in the plan's Revision History. Every decision was ruled by the user.
- Rev. 6 is a Stage 2 reconciliation with no decision changed. The points are listed below; none needed approval because none changes approved behaviour.
  - The existing `resolveA` was reused.
  - The block check is kept out of `evaluateSendable` to keep Q6.
  - The aged reconcile is implemented as a scope parameter.
  - The jest-env mock gained `DelayedError`.
- **Isolation via git worktree** (instead of an in-place checkout): chosen to satisfy "preserve existing changes exactly". In-place `checkout -b` was rejected because two of the 4 user-modified files are also changed on `origin/main`'s side or by this feature (`email.repository.ts`, Postman).
- **Rejected:** stashing the user changes (forbidden); modifying `deliverability.integration.test.ts` (forbidden); regenerating the Prisma client (gated).
- **Follow-up (plan Rev. 7):**
  - Rev. 6 point (2) is superseded. The block is enforced inside `evaluateSendable` again, as the approved D14 rule 3 says. This restores the approved decision; it does not change it.
  - Q6 is kept unchanged through an explicit `enforce: false`. Not decided by the agent; raised as a pending question (§13).
  - Rejected: applying the block to Q6 too. That would be a silent behaviour change to the send-deliverability feature.
  - Rejected: keeping the two caller-side checks. They contradict "single unified path" and carry the preflight race.
- **Follow-up cleanup design:** IP Pools deletes are scoped by joins to rows the same cleanup deletes, plus a documentation-address marker for shared-pool test IPs. They run before `FOREIGN_KEY_CHECKS = 0`.
  - Rejected: whole-table deletes of the new tables, which would hit staff-added IPs on the authorized staging DB.
  - Rejected: adding the new tables to the FK-off list, which would allow orphans.
  - Rejected (out of scope, needs a decision): rewriting the 16 legacy whole-table deletes.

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
| (Follow-up) `evaluateSendable` takes a required `SendBlockInput`; new `evaluateSendDomainForTenant` / `SendDomainDecision`; `isDomainSendableForTenant` wraps it; `findDomainByNameForTenant` uses it; Q6 uses `enforce: false` | D14 single path | `src/modules/domains/domains/domains.public.ts` | Implemented | Unit tests, typecheck (0 new) |
| (Follow-up) Worker preflight uses one decision; the dep `isDomainSendable` is replaced by `evaluateSendDomain`; the pre-submit re-check is documented as stop-only | D14 + race fix | `src/modules/send/send.jobs.ts` | Implemented | `send.jobs.test.ts` |
| (Follow-up) Worker tests moved to `evaluateSendDomain`; added a snapshot test and a DB-error-retryable test | Tests | `src/modules/send/send.jobs.test.ts` | Implemented | Pass |
| (Follow-up) Boundary tests: decision snapshot, blocked + unverified, cross-tenant, writer touches only `send_blocklisted_at` | Tests | `domains.public.send-block.test.ts` | Implemented | Pass |
| (Follow-up) Blocklist tests: two domain providers (partial clean + inconclusive keeps the block; listed + clean keeps the original time; all clean clears once and writes only the block column; listed → inconclusive → listed gives no duplicates; no providers means never cleared) | Tests | `blocklist.service.test.ts` | Implemented | Pass |
| (Follow-up) `SEND_IP_POOL_CLEANUP_STATEMENTS`, `SEND_INTEGRATION_TEST_IP_LIKE_PATTERNS`, run before FK-off in `cleanSendIntegrationState` | Cleanup | `tests/setup/send-integration-helpers.ts` | Implemented | Mocked helper tests |
| (Follow-up) Cleanup-scope unit tests; the existing 16-table test is updated for the new first statements | Tests | `tests/setup/send-integration-helpers.test.ts` | Implemented | Pass (13/13) |
| (Follow-up) Real-MySQL cleanup-scope suite | Preservation proof | `tests/integration/send/ip-pools-cleanup.integration.test.ts` | **Prepared, not executed** | Type-check only |
| (Follow-up) Docs: this report, `HANDOFF.md`, `AGENT/PR/send-ip-pools.md`, `project-context/MODULE_DEPENDENCIES.md`, plan Rev. 7 | Docs | `AGENT/**` | Implemented | Cross-checked against the diff |

## 17. Follow-up: D14 Alignment & Integration-Test Cleanup (2026-12-06)

### 17.1 D14: approved decision vs implementation

**Before this follow-up, from a trace of the worktree code:**
- API path:
  1. `email.service.ts#sendEmail`, `#sendBatch` and the dashboard send call `domainLookup` = `findDomainByNameForTenant`.
  2. That function called `evaluateSendable(domain)` (DNS only), then `readSendBlocklistedAt`, and combined them as `sendable && !blocked`.
- Worker path:
  1. `send.jobs.ts#processSendDeliveryJob` preflight → `isDomainSendableForTenant`, which called `evaluateSendable` and then `readSendBlocklistedAt`.
  2. On "not sendable" it made a **second** read through `getSendDomainBlockedAt` to choose between waiting and a permanent failure.
  3. Pre-submit re-check: `getSendDomainBlockedAt`.
- Q6: `hasSendableDomainForTenant` → `evaluateSendable` (DNS only).
- **Gap vs D14 rule 3** ("`evaluateSendable` additionally requires `send_blocklisted_at IS NULL`; that one function backs both"): the block was enforced by each caller, not by `evaluateSendable` (plan Rev. 6 point 2).
- **Race:** a block cleared between the two worker reads permanently failed a verified domain's message.
- The externally visible API and worker outcomes otherwise matched D14.

**After:**

| D14 requirement | Where it is enforced | Test |
|---|---|---|
| Block independent of DNS status | `send_blocklisted_at` is its own column. Only `setDomainSendBlocklistedInTx` writes it (`UPDATE domains SET send_blocklisted_at = ? WHERE id = ?`). `evaluateSendDomainForTenant` reports the block even for an unverified domain. | `domains.public.send-block.test.ts`: "block is reported even when the domain is ALSO unverified", "the block writer touches ONLY send_blocklisted_at" |
| Single unified `evaluateSendable` path | `evaluateSendable(domain, { enforce: true, sendBlocklistedAt })` is the only place `sendable` / `sendBlocklisted` are computed. Callers: `findDomainByNameForTenant` (API) and `evaluateSendDomainForTenant` (worker, also wrapped by `isDomainSendableForTenant`). | `isDomainSendableForTenant…`, `findDomainByNameForTenant reports sendBlocklisted…`, `evaluateSendDomainForTenant: one decision…` |
| API → 403 `SEND_DOMAIN_BLOCKLISTED` | `email.service.ts`: single and dashboard throw; batch rejects per item | `email.service.test.ts` "D14/N5-D … 403 SEND_DOMAIN_BLOCKLISTED (single and batch)" |
| Workers never submit for a blocked domain | Preflight: `decision.sendBlocklistedAt` → `handleBlockedDomain` (wait, or `cancelled` after 24 h). Pre-submit: stop-only flag re-check. `ms.submit` is the only MTA submit site (grep). | `send.jobs.test.ts` T-N5a, T-N5f, T-N5b, "D14 single decision" snapshot, DB-error retryable |
| Clearing never touches DNS state | `blocklist.service.ts#persistDomain` calls only `setBlockedInTx(…, null)`. The audit before/after contain only `sendBlocklistedAt`. | `blocklist.service.test.ts` "every provider conclusively clean → cleared exactly once; only the block column is written"; boundary writer test |
| Clear only when every required provider is conclusively clean | `allClean = zones.length > 0 && every(clean)`. Listed keeps or sets the block; inconclusive writes no row and keeps the state. | T-N5h, "inconclusive keeps the block", "one clean + one inconclusive → stays blocked", "one clean + one still listed → stays blocked", "no domain providers configured → never cleared" |
| No duplicate transitions or alerts on repeated listings | Transition only when `sendBlocklistedAt === null`. The staff alert fires only when the previous row for that zone is not listed; inconclusive writes no row. | T-B14 (5 repeated runs), "listed → inconclusive → listed: one transition, one owner event, one staff alert", T-N5j |
| Clearing cannot make an unverified domain sendable | `sendable = verificationSendable && !blocked` | "clearing the block never makes an unverified domain sendable" |

**Not changed (open):** Q6 `hasSendableDomainForTenant` uses `enforce: false`. It is an `evaluateSendable` consumer that arrived with send-deliverability after N5-C's "every consumer is Send-only" analysis. Applying the block to it would change the `trial → starter` eligibility, which is a different feature's business rule. **Pending a user decision.**

**Mocked only:** these tests prove the logic. The raw SQL, row locks and the 2-query snapshot against real MySQL are **unverified**. The Gate's real suites are needed for that.

### 17.2 Integration-test cleanup

**FK and dependency graph** (from migration `20261209120000`):
- `blocklist_checks.ip_id → ip_addresses` (RESTRICT)
- `ip_addresses.pool_id → ip_pools` (RESTRICT)
- `ip_pools.tenant_id → tenants` (RESTRICT)
- No SQL FK: `send_message_alerts.message_id` (partitioned parent), `blocklist_checks.domain_id` (D12), `send_messages.ip_id`.

**Order** (`SEND_IP_POOL_CLEANUP_STATEMENTS`, in the same transaction, **before** `FOREIGN_KEY_CHECKS = 0`, so the RESTRICT FKs are enforced):
1. `send_message_alerts` joined to `send_messages`: only alerts of messages the cleanup deletes.
2. `blocklist_checks` joined to `domains`: only domain checks of domains the cleanup deletes.
3. `blocklist_checks` joined to the test-scope IPs.
4. `ip_addresses` in the test scope: IPs in `dedicated` pools of tenants the cleanup deletes, plus documentation-range addresses (`192.0.2.%`, `198.51.100.%`, `203.0.113.%`, `2001:db8:%`) in any pool. The staff API rejects these ranges (`isPublicIp`), so a real or staff-added IP can never match.
5. `ip_pools` joined to `tenants`, `kind = 'dedicated'`: dedicated pools of tenants the cleanup deletes.

Then come the existing 16 legacy whole-table deletes under FK-off, unchanged, and `FLUSHDB` on local `/15`, which also covers the IP capacity counters.

**Preserved:**
- The 4 shared pools (`tenant_id IS NULL`).
- Non-documentation IPs in shared pools, and their checks.
- Orphan alerts and domain checks whose parent is already gone.
- All non-IP-Pools tables outside the legacy list: settings, templates, catalog seeds.

**Tables not cleaned, and why:**
- Shared `ip_pools` rows: migration seed, required.
- Non-test shared-pool IPs: they may be staff data on the authorized staging DB.
- Orphans: not provably test data.
- `platform_settings`, `notification_templates`, `catalog` seeds: the task's seeds are not used by the tests.

**Scope caveat:** "tenants the cleanup deletes" is currently **every** tenant, because the legacy list runs `DELETE FROM tenants`. The new statements are as tightly scoped as the existing cleanup allows. Tightening the legacy part is pre-existing behaviour and needs a decision (§11 item 5b).

**Tests:**
- `tests/setup/send-integration-helpers.test.ts` (mocked, run, 13/13): FK order; every statement runs before FK-off; no unscoped delete, `TRUNCATE`, `DROP` or `FLUSHALL`; shared pools excluded; IP scope; alert and domain-check scope; markers rejected by `isPublicIp`; no IP Pools table in the legacy list.
- `tests/integration/send/ip-pools-cleanup.integration.test.ts`: real MySQL, **prepared, not executed**. It seeds test-scope and unrelated rows, runs the cleanup, asserts what is deleted and what is preserved, then removes its stand-ins by exact id.

## 18. User Decisions: Q6 Option B & Disposable Test DB (2026-12-06)

**Q6 × D14 (Option B, user):**
- `domains.public.ts#hasSendableDomainForTenant` now reads the block flags (`readSendBlocklistedAtMap`, read-only, tenant-scoped).
- It calls `evaluateSendable(domain, { sendBlocklistedAt })`, so a domain is eligible only when it is verified (verified or degraded, `verified_at` set, SPF ok, DKIM ok) **and** not blocklisted.
- It is still a separate eligibility function used only by `tiers/health.service.ts`; the send-permission checks are unchanged.
- The `enforce: false` variant is removed. `SendBlockInput` is now `{ sendBlocklistedAt }`, required for every caller.
- Tests in `domains.public.send-block.test.ts`, all passing:
  - Verified + not blocklisted → eligible.
  - Verified + blocklisted → not eligible.
  - Block cleared → eligible again, with no domain writes.
  - Unverified (no rows returned) → not eligible, no flag read.
  - Verified but DKIM not ok → not eligible.
  - One blocked + one clean domain → eligible.
- Behaviour change: before this, a blocked but verified domain counted for `trial → starter`; now it does not.

**Integration cleanup (user: disposable test DB):**
- The 16 legacy whole-table deletes are kept and are no longer a blocker.
- `cleanSendIntegrationState` now runs `SELECT DATABASE()` inside the cleanup transaction and refuses unless it equals the database named in the authorized URL. The URL guard already pins the remote target to `db.metasoftware.com.eg:3306/mailreal`.
- The IP Pools statements keep their order and still run before FK-off.
- `FOREIGN_KEY_CHECKS = 1` is restored in `finally`.
- Tests in `send-integration-helpers.test.ts`, all passing:
  - Effective DB mismatch → refused before any delete and without `FLUSHDB`.
  - A legacy delete failure → FK checks restored, no `FLUSHDB`.
  - An IP Pools statement failure → aborts before FK checks are ever disabled.
  - `expectedDatabaseName` parsing.
- Not executed: real DB/Redis (Pre-PR Gate not authorized).

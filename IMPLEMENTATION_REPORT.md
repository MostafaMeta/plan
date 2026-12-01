# Send Events, Logs, Suppression, Tracking & Retention — IMPLEMENTATION REPORT

**Branch:** `feat/send-events` (created from freshly fetched `origin/main` @ `6f89d2b`; `c840d06` verified ancestor). **Plan:** Rev. 4.4 (approved) + Q-E. **Stage:** 2 complete; post-review fixes A, B, D-I3, D-I4, D-I8 applied (user-approved, 2026-12-01); Pre-PR Gate **executed on the approved remote test DB `mailreal` — NOT PASSED** (§10.4); migration `20261201120000` applied there; `prisma generate` run — **no commit, no push**.

## 1. Feature Overview
Post-acceptance delivery results (delivered / delivery_delayed / bounced hard|soft / complained) are received from the MailServer adapter, recorded as `send_events` with the receiving server's answer, drive the message status, auto-suppress hard bounces and complaints, and update recipient-level daily counters. Open/click tracking (encrypted 30-day links) records first opens/clicks. Logs are searchable (dashboard + public `GET /v1/emails`), viewable as a timeline, exportable as CSV, and deleted after the plan's retention.

## 2. Requirements Coverage
| Requirement | Status |
|---|---|
| FR-API-09 log per message with full server answer | Implemented (results + tracking events; `smtp_response` stored) |
| FR-API-10 search by recipient/id/status/date/tag + CSV | Implemented (To/Cc/Bcc recipient search, cursor pages ≤100, streamed CSV ≤10k incl. `bcc`, `domain_id`, `api_key_id`, `scheduled_at` — D-I8) |
| FR-API-12 automatic suppression | **Partial**: hard bounce + complaint; unsubscribe = future dependency |
| FR-API-13 / BR-18 complaint not removable | Data rules preserved (complaint never superseded; existing CHECK); endpoints out of scope |
| BR-17 per-account suppression | Implemented (tenant-scoped, single active row; B1 strength) |
| FR-API-16 tracking per domain | Implemented (open: flag + CNAME ok; click: flag + CNAME ok) |
| UC-06 steps 5–6, ≤1 min | Implemented: no-delay jobs, direct MySQL reads, 30s+30s lag metrics/alerts (webhook part out of scope); real latency unverified |
| §12.4 / §28 retention | Implemented (entitlement 3/14/30/30, current plan per run, suppressions/usage untouched) |
| §26 owner/developer | Implemented (existing middleware precedent) |
| §31 GET /v1/emails, /v1/emails/{id} | Implemented (+ `recipient` on events) |

## 3. Files Created/Modified
See §"All Changes & Modifications History" below and `AGENT/PR/send-events.md` §8 (verified against `git status`).

## 4. Architecture
Routes (`event.routes.ts`, `email.routes.ts` `GET /`) → thin controllers (`event.controller.ts`) → services (`event.service.ts`: `DeliveryResultService`, `TrackingService`, `LogService`, `SendLogRetentionService`) → repository (`event.repository.ts`, raw parameterized SQL; algorithms run against `ResultTxOps` for testability). `dedupe-key.ts` owns canonical keys; `tracking.ts` owns tokens/HTML rewriting. Worker (`worker.ts`) registers the MailServer result handler and dispatches `apply-delivery-result` by job name; `daily-retention-cleanup` runs `runSendLogRetention` (`send.jobs.ts`). Delivery worker applies tracking before `submit`.

## 5. Database Changes (prepared vs executed)
- **Prepared (NOT applied):** migration `20261201120000_send_events_recipient_dedupe_and_recipient_indexes` (send_events columns INSTANT, UNIQUE INPLACE, 3 CHECKs; send_messages 3 MVIs `ALGORITHM=COPY`); `send.prisma` (`recipient`, `dedupeKey`, `@@unique`); seed (`send.log_retention_days` + Send plan values); `prisma/README.md` §20.
- **Executed:** `npx prisma validate` only. **No** migrate, generate, seed, or DB operation.

## 6. Endpoints
`GET /api/v1/send/logs`, `GET /api/v1/send/logs/export`, `GET /api/v1/send/logs/:messageId`, `GET /v1/emails` (new), `GET /v1/emails/:id` (modified), `GET /t/o/:token`, `GET /t/c/:token` — documented in `AGENT/api/testing/send-events-api.md`.

## 7. Code Reuse
`EmailRepository` (`findMessageByIdForTenant`, `sendMessageSelect`/`mapMessageRow` now exported), `withSendSystemLock` (+ optional `timeoutMs`), `withDeadlockRetry` (+ optional predicate), existing auth/scope/status/role/validate/rate-limit middleware, audit-style cursor, `normalizeEmailAddress`, `getLivePlanCodeForProduct`, `planRepository`/`planService`, `getTrackingCapabilities` logic (shared private loader), `node:crypto` AES-256-GCM, CSV module.

## 8. Security and Concurrency
See PR §5–§6. Key points: tenant-bound queries; `send_events` only via tenant-scoped messages; tokens confidential + authenticated + expiring; URL never persisted; lock order message(PK) → events → suppressions → usage(ascending); UNIQUE-enforced idempotency; C1 removes the S→X upgrade; tracking/retention serialized via FOR SHARE / FOR UPDATE.

## 9. Testing Results (executed in Stage 2)
| Check | Result |
|---|---|
| `npx prisma validate` | ✅ valid |
| `npm run typecheck` | ✅ 0 errors |
| `npm run check:circular` | ✅ 0 cycles (783 files) |
| `npm run lint` | ✅ 0 errors, 10 pre-existing warnings (`tools/staff-bootstrap.ts`) |
| `npm run build` | ✅ |
| Touched suites (send, mail-server, config, csv, domains, seed) | 431 passed, 4 todo, **2 failed** (pre-existing `/v1/api-keys` route test) |
| New suites | dedupe-key + tracking 30 ✅; event.service 59 ✅; event.routes 19 ✅; event.worker 4 ✅; send-tracking-config 5 ✅; fake mail-server/csv additions ✅; email.repository 9 ✅; send.jobs 13 ✅ |
| `npm run test:unit` | 2,899 passed, 17 todo, 15 failed / 6 suites — none caused by this branch (see Problems P-6) |
| `npm run test:integration` (mocked) | 48 passed, 1 todo |
| `npm run format:check` | ❌ repo-wide pre-existing (698 files); not a CI step; not reformatted |
| **Not executed / blocked** | `prisma migrate deploy`, `prisma generate`, `db:seed`, `npm run test:integration:real` (incl. new `send-events.integration.test.ts`), MVI/perf validation, Stage 4 HTTP E2E — require separate approval |

Mocked tests prove nothing about MySQL locking, CHECK/UNIQUE enforcement, MVI behaviour or performance.

## 9a. Post-review fixes and baseline comparison (2026-12-01)
**Approved by the user (explicit):** A (retry with `resetAttemptsMade`), B (final-failure alert), D-I3 (tracking limits must never break a valid pixel/redirect), D-I4 (observable recording failures, bounded latency), D-I8 (add `bcc`; review `domainId`/API key/`scheduledAt`; correct this report). **P13c: NOT approved** (unchanged; documented as a limitation).

| Check (after the fixes) | Command | Result |
|---|---|---|
| Focused suites (events, emails, send.jobs, rate-limit) | `npm test -- src/modules/send/events src/core/http/rate-limit.test.ts src/modules/send/send.jobs.test.ts src/modules/send/emails` | ✅ 12 suites, 180 passed |
| Prisma schema validation (no DB, no generation) | `npx prisma validate` | ✅ valid |
| Typecheck | `npm run typecheck` | ✅ 0 errors |
| Lint | `npm run lint` | ✅ 0 errors; 10 warnings, all in `tools/staff-bootstrap.ts` (untouched) |
| Circular deps | `npm run check:circular` | ✅ none |
| Build | `npm run build` | ✅ (`dist/` is gitignored) |
| Unit (mocked) | `jest --testPathPattern=src/` | 2,919 passed, 17 todo, **14 failed** (5 suites) — see baseline table |
| Integration (mocked) | `npm run test:integration` | ✅ 48 passed, 1 todo |

**Baseline comparison** (base `6f89d2b` exported with `git archive` into the scratchpad — no checkout/worktree/stash; same `node_modules` and `.env`; full `jest --testPathPattern=src/`):

| Failure | Base `6f89d2b` (3 full runs) | Branch (3 full runs) | Classification |
|---|---|---|---|
| `subscription.service.test.ts` (8) | fail 3/3 | fail 3/3 | Deterministic, pre-existing (dates now in the past / "combination not allowed") |
| `payment.service.test.ts` (1) | fail 3/3 | fail 3/3 | Deterministic, pre-existing ("checkout session has expired") |
| `meeting.service.test.ts` (2) | fail 3/3 | fail 3/3 | Deterministic, pre-existing ("start time must be in the future") |
| `api-key.routes.test.ts` (2) | fail 3/3 | fail 3/3 | Deterministic, pre-existing (`/v1/api-keys` → 404) |
| `real.captcha.test.ts` (1) | fail 3/3 (full); pass 3/3 isolated | fail 1/3 (full) | Intermittent (random code contained a forbidden glyph, e.g. `"WSCLGG"`), pre-existing on base |
| `auth.service.test.ts` "rejects any of the last 3 historical hashes" | **pass 3/3** | **fail 2/3** (5 s timeout); pass 3/3 isolated | **Not proven pre-existing.** Timing/load-dependent (argon2 under parallel load); the branch adds ~150 tests to the same run. No auth code changed. Unresolved. |

## 10. Pre-PR Verification Gate
**Status: NOT PASSED** (executed 2026-12-01; see §10.4). §10.1–10.3 record the pre-approval preparation.

### 10.1 Target discovery (read-only, no connection)
| Item | Finding | Consequence |
|---|---|---|
| `.env` `DATABASE_URL` | `mysql://mailreal:***@db.metasoftware.com.eg:3306/mailreal` (**remote**) | Must NOT be used. |
| Real-test guard | `isAuthorizedSendIntegrationDatabaseUrl` (tests/setup/send-integration-helpers.ts) authorizes localhost **and** this remote host for destructive cleanup (`DELETE FROM` 14 tables incl. `users`, `tenants`, `domains`; Redis `FLUSHDB` /15) | **Blocker-level risk:** running `test:integration:real` with the default `.env` would wipe those tables on the remote DB. Every gated command below sets `DATABASE_URL`/`REDIS_URL` explicitly to local targets and re-verifies them immediately before running. Guard left unchanged (not weakened; tightening it is out of scope — follow-up). |
| `prisma.config.ts` | `import "dotenv/config"` (does not override already-set variables) | A shell-level `DATABASE_URL=` override takes precedence; verified by `prisma migrate status` printing the datasource before any write. |
| Local MySQL | Windows service `MySQL80`, `mysqld.exe Ver 8.0.46` (binary), port 3306 open | ≥ 8.0.17 — MVI-capable version. Credentials/schemas unknown (not connected). |
| Local Redis | Windows service `Memurai` 8.2.1 (Redis-compatible), port 6379 open | BullMQ/ioredis compatibility with Memurai is **unverified**. |

### 10.2 Prepared gated commands (HELD — each needs explicit approval)
Proposed target: MySQL `127.0.0.1:3306`, **new dedicated schema `mailreal_send_events_gate`** (utf8mb4 / utf8mb4_0900_ai_ci); Redis `127.0.0.1:6379` DB index **15** only. `<user>`/`<pw>` = a local account you provide (never written to files).

| # | Command (bash) | Why | Modifies |
|---|---|---|---|
| G0 | `"/c/Program Files/MySQL/MySQL Server 8.0/bin/mysql.exe" -h 127.0.0.1 -P 3306 -u <user> -p -e "SELECT VERSION(), @@hostname, @@transaction_isolation, @@innodb_lock_wait_timeout; SHOW DATABASES LIKE 'mailreal_send_events_gate';"` and `"/c/Program Files/Memurai/memurai-cli.exe" -h 127.0.0.1 -p 6379 -n 15 DBSIZE` | Verify real targets (version, empty /15) | Nothing (read-only) |
| G1 | `mysql ... -e "CREATE DATABASE mailreal_send_events_gate CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;"` | Isolated Gate schema | Creates one empty local schema |
| G2 | `DATABASE_URL="mysql://<user>:<pw>@127.0.0.1:3306/mailreal_send_events_gate" npx prisma migrate status` then `… npx prisma migrate deploy` then `… migrate status` | Apply ALL migrations (incl. partitioned `send_messages` and `20261201120000`) to the empty schema; status first proves the target | Gate schema only |
| G3 | `mysql ... mailreal_send_events_gate -e "SHOW CREATE TABLE send_events\G SHOW CREATE TABLE send_messages\G SELECT CONSTRAINT_NAME, CHECK_CLAUSE FROM information_schema.CHECK_CONSTRAINTS WHERE CONSTRAINT_SCHEMA='mailreal_send_events_gate' AND CONSTRAINT_NAME LIKE 'send_events_%'; SELECT INDEX_NAME, EXPRESSION FROM information_schema.STATISTICS WHERE TABLE_SCHEMA='mailreal_send_events_gate' AND INDEX_NAME LIKE 'send_messages_tenant_%_mvi';"` | Confirm columns, UNIQUE, 3 CHECKs, 3 MVIs on the partitioned table and their `CAST(... AS char(320) ARRAY)` expressions | Nothing |
| G4 | `npx prisma generate` | Client for `SendEvent.recipient/dedupeKey` (CI step `db:generate`) | `node_modules/.prisma/client` (shared local artifact; no DB) |
| G5 | `DATABASE_URL="mysql://<user>:<pw>@127.0.0.1:3306/mailreal_send_events_gate" REDIS_URL="redis://127.0.0.1:6379/15" npm run test:integration:real` | All real suites in `tests/integration/send` (send-emails regression incl. C1 + send-events: CHECK/UNIQUE, concurrent duplicates, concurrent complaint+hard bounce supersede, tracking/result vs retention interleavings + orphan check, C1 zero deadlocks, D6u re-attribution, retention atomicity, MVI existence + EXPLAIN) | `DELETE FROM` 14 tables **in the Gate schema** before each test; `FLUSHDB` on Redis **/15** |
| G6 | `DROP DATABASE mailreal_send_events_gate;` and `memurai-cli -n 15 FLUSHDB` | Cleanup | Destructive — Gate schema and /15 only |
| G7 | After G2–G5 pass: edit `prisma/README.md` + `CLAUDE.md` minimum to MySQL 8.0.17+ (P12) | Documentation | Files only |

### 10.3 Gate requirements not yet runnable (need approval to prepare)
- **Performance (PERF p95 < 1 s):** no seeding script exists, and the prepared opt-in PERF test sits in a `describe` whose `beforeEach` wipes all Send tables, so it can never see seeded data. A seeding script (~1M messages / 30 days, hot recipients 10k/100k across to/cc/bcc) and a separate PERF suite are required.
- **UC-06 load test (`platformLagMs` p99 ≤ 30 s under concurrent sends + results):** not prepared.
- **MVI query plans for `cc`/`bcc` and the UNION recipient query:** the prepared test runs `EXPLAIN` for `to` only; collation of the MVI expression is checked only via G3 output.
- **COPY duration / per-statement algorithm:** recorded manually from G2 timing (explicit `ALGORITHM=` clauses fail rather than silently degrade; the CHECK statement's algorithm is MySQL's choice).

### 10.4 Gate execution (2026-12-01, user-approved G0–G7 on the `.env` remote test database)
**Result: NOT PASSED.** Schema, migration, generation and the MVI checks passed. Several real-DB tests fail intermittently on Prisma's 5 s interactive-transaction timeout and on dropped connections to the remote server. PERF p95 < 1 s was not met as measured from this client.

**Target (verified in G0, read-only):** MySQL **8.4.11**, `db.metasoftware.com.eg:3306`, database `mailreal`, user `mailreal@%` (privileges on `mailreal`.* only). Redis: Memurai 8.2.1 (redis_version 8.2.11) `localhost:6379`, Gate DB index **15** (DBSIZE 0 before). The user chose: use `mailreal` directly (no CREATE DATABASE privilege), **wipe without restore**, and stop the dev servers.

| Step | Command | Outcome |
|---|---|---|
| G0 | read-only node/Prisma script (`SELECT VERSION()…`, `SHOW GRANTS`, row counts, Redis `INFO`/`DBSIZE` on /15) | ✅ target as above; `mailreal` contained 4 tenants, 4 users, 4 domains, 1 api key, 1 send account, 1 message, 1 usage row, 6 system locks |
| — | Stopped the user's `npm run dev:api` / `dev:worker` processes (PIDs 124736, 124828, 28984, 121044; children already restarted/gone) | ✅ (user-approved; they were running against `mailreal` and locking the Prisma engine DLL) |
| G1 | `CREATE DATABASE` | **N/A**: the account has no global CREATE privilege; `mailreal` used instead (user decision) |
| G4 (1st) | `npx prisma generate` | ❌ EPERM renaming the query-engine DLL (locked by the dev servers). Side effect: the client JS/TS was rewritten, which made the tsx-watch dev servers restart at 16:52 |
| G4 | `npx prisma generate` (after stopping the dev servers) + `npm run typecheck` | ✅ exit 0; typecheck ✅ |
| G2 | `npx prisma migrate status` → `npx prisma migrate deploy` → `migrate status` | ✅ datasource `mailreal` @ `db.metasoftware.com.eg:3306`; only `20261201120000_…` pending; applied in **9.4 s** (all explicit `ALGORITHM=` clauses accepted, including MVI `COPY` on the 15-partition table); "Database schema is up to date" |
| G3 | read-only `SHOW CREATE TABLE`, `information_schema.CHECK_CONSTRAINTS` / `STATISTICS`, `EXPLAIN` | ✅ `recipient` / `dedupe_key`, `UNIQUE (message_id, dedupe_key)`, 4 CHECKs (3 new + existing bounce), 3 MVIs `cast(<col> as char(320) array)` on partitioned `send_messages` (15 partitions). Bound-parameter `CAST(? AS CHAR(320))` gets connection collation `utf8mb4_general_ci`, yet the optimizer uses the MVIs (G5/PERF EXPLAIN) |
| G5 | `npm run test:integration:real` (and targeted reruns with `-t`) | See the G5 table below |
| PERF | `SEND_EVENTS_PERF=1 node --experimental-vm-modules node_modules/jest/bin/jest.js --config jest.integration.config.ts --forceExit --testTimeout=3600000 tests/integration/send/send-events.perf.integration.test.ts` | ❌ 9/11 failed the p95 < 1 s budget (client-measured; see the PERF table). 1,000,000 rows seeded in 163 s; total run 781 s; all 11 tests reported results |
| PERF diag | temporary `npx tsx` script: same 1M seed, `EXPLAIN ANALYZE` of the exact `listMessages` shapes, batch delete + guarded cleanup | ✅ server execution 3–340 ms (single runs) → client-measured latency is dominated by the client↔remote path |
| G6 | guarded `cleanSendIntegrationState` (DELETE the 14 Gate tables in `mailreal`; `FLUSHDB` on Redis **/15** only) | ✅ 0 remaining rows in send_messages/send_events/tenants; /15 DBSIZE 0. **No DROP** (`mailreal` is the test DB itself and is never dropped) |
| G7 | Raise the documented MySQL minimum to 8.0.17+ (`prisma/README.md`, `CLAUDE.md`) | **HELD**: the MVI condition (P12) is met on 8.4.11, but the Gate overall did not pass. Needs a user decision |

**G5 real-suite results**

| Test | Result | Notes |
|---|---|---|
| send-events: CHECK + UNIQUE enforcement | ✅ (3 runs) | |
| send-events: concurrent duplicate results → 1 event, 1 suppression | ✅ 2/3, ❌ 1/3 | ❌ = Prisma interactive tx expired (5,049 ms) |
| send-events: concurrent complaint + hard bounce → complaint wins, history kept | ✅ 3/6, ❌ 3/6 | ❌ = tx expired (5,017–17,050 ms) while waiting on the suppression row lock; never a wrong committed state from a completed apply |
| send-events: tracking vs retention (both orders), result vs retention, no orphans | ✅ (after the test fix) | The first rerun failed on a 200 ms sleep assumption; now synchronized on an explicit lock-acquired signal |
| send-events: C1 parallel accepts + results → zero deadlocks | ✅ (3 runs) | **0 deadlocks** |
| send-events: D6u out-of-order re-attribution | ✅ 2/3, ❌ 1/3 | ❌ = "Error in the underlying connector" (connection) |
| send-events: retention batch atomicity | ✅ | |
| send-events: MVI candidacy for to/cc/bcc (bound parameter) | ✅ (after the test fix) | The first version failed on `JSON.stringify(BigInt)`; then on Prisma returning EXPLAIN columns unnamed (`f0…`); now uses `EXPLAIN FORMAT=JSON` |
| send-events: **UC-06 load** (5 result workers + 32 accepts, 100 results) | ✅ 1/3, ❌ 2/3 | Passing run: **platform lag p50 1,600 ms, p99 5,202 ms, max 6,004 ms** (≤ 30 s ✅, 0 deadlocks). ❌ runs: "Server has closed the connection" (1 error), and pool starvation in the first version (fixed: concurrency now ≤ 9 of the 10 pooled connections) |
| send-emails (`send-constraints`) TG-2/TG-7 concurrent claim | ❌ intermittent | **Not caused by this branch:** base `6f89d2b` code against the same DB also fails (1/4 base, 2/5 branch); a 210-row accept transaction over the remote link sits right at the 5 s default (5,021–5,342 ms) |
| send-emails `idempotency`, `quota-reconciliation` | ✅ | |
| Final full run (no `--forceExit`) | **17 passed, 4 failed, 11 skipped** (PERF suite opt-in) | All 4 failures = tx expiry / closed connection. Jest then did not exit (see Open handles) and was stopped after printing its full summary |

**Measured environment:** `SELECT 1` round trip p50 50 ms, p95 309 ms, max 311 ms. Server status: `Aborted_clients=4089`, `Aborted_connects=573` (uptime ≈ 2.7 days), `max_connections=200`, `wait_timeout=600`, `innodb_lock_wait_timeout=50`.

**PERF (1,000,000 messages, 1 tenant, 30 days; hot100k / hot10k recipients across To/Cc/Bcc; 20 samples after 2 warm-ups; 101-row pages; client-measured over the remote link):**

| Scenario | rows | p50 ms | p95 ms | max ms | p95 < 1 s |
|---|---|---|---|---|---|
| recipient hot100k, first page | 101 | 1,188 | 9,476 | 13,644 | ❌ |
| recipient hot100k, deep page (15 days) | 101 | 1,127 | 6,356 | 11,457 | ❌ |
| recipient hot10k, first page | 101 | 1,031 | 3,059 | 5,302 | ❌ |
| recipient hot10k, deep page | 101 | 1,379 | 2,548 | 3,241 | ❌ |
| cold recipient (~20 rows) | 20 | 162 | 716 | 755 | ✅ |
| no filter, first page | 101 | 854 | 2,088 | 2,416 | ❌ |
| no filter, deep page | 101 | 969 | 2,478 | 7,672 | ❌ |
| status = bounced | 101 | 1,011 | 2,746 | 3,697 | ❌ |
| tag campaign:c7 | 101 | 743 | 2,660 | 12,168 | ❌ |
| hot100k + last 7 days | 101 | 1,195 | 5,575 | 10,528 | ❌ |
| EXPLAIN at volume: MVIs chosen for to/cc/bcc (hot10k, bound parameter) | — | — | — | — | ✅ (`key=send_messages_tenant_{to,cc,bcc}_mvi`, ~6.5k rows each) |

**Server-side `EXPLAIN ANALYZE` at 1M rows (single runs):** no-filter full `listMessages` ≈ 3 ms (covering reverse scan on `tenant_id_created_at_idx` + 101 PK lookups); hot100k keys ≈ 121 ms / full ≈ 73 ms (the optimizer prefers the `created_at` index and filters by MEMBER OF); hot10k keys ≈ 340 ms (3 MVI lookups of ~6.6k rows each, sorted per branch). **Conclusion:** query execution is well within budget, and the 1 s budget is missed on transfer and latency between this client and the remote server. PERF is therefore **not verified as passing**. It must be re-measured from a client co-located with the database (production topology, BR-26). The hot10k shape (sort of all MVI matches) grows with a recipient's match count and is the first to watch.

**Redis during the Gate:** the real suites use `ctx.redis` → `localhost:6379/15` only (`PING`; `FLUSHDB` on /15 in each guarded cleanup). The PERF suite's import graph (`event.repository` → `core/db/client`, `email.repository`, `dedupe-key`, test helpers) never imports `core/queue/connection.ts`, so it opens **no** DB-0 connection. The other suites import it indirectly (`event.service` → `core/queue/queues`), which opens an eager DB-0 connection (`.env` `NODE_ENV=development`). No command is sent on it by these tests, and it is never closed, hence **"Jest did not exit"** (existing harness limitation, not fixed per instruction). `--forceExit` was used only on targeted reruns and the PERF run; in every case the complete per-test result list and summary were printed first.

**Product findings for decision (not changed):**
1. **Interactive-transaction timeout:** result, tracking and accept transactions use Prisma's default `timeout: 5000` / `maxWait: 2000`, and `withDeadlockRetry` does not treat P2028 (expired transaction) as retryable. In production a failed result job is retried by BullMQ (10 attempts), so the result is eventually recorded. But with database latency spikes, or a lock wait behind another result for the same address/usage row, a transaction can exceed 5 s. Options: an explicit `timeout`/`maxWait` for `runResultTransaction`; P2028 as retryable inside the apply; or accept as-is with the database co-located.
2. **PERF:** re-measure from a co-located client before release; consider the hot-recipient (MVI + sort) shape if match counts grow.

## 10a. (superseded) Stage 2 Gate note
**Not requested / not executed.** Pending items: apply migration on an approved local DB (record per-statement algorithm), MVI acceptance on the partitioned table + EXPLAIN with bound parameters, COPY duration, seeded performance (p95 < 1 s), `prisma generate`, `test:integration:real` (CHECK/UNIQUE, concurrent duplicates, concurrent suppressions, tracking/result vs retention interleavings + orphan check, C1 zero deadlocks, D6u re-attribution, retention atomicity), then raise documented MySQL minimum to 8.0.17+.

## 11. Unresolved Issues
- **Pre-PR Gate not passed:** DB/generation steps G0–G7 held for approval; PERF seeding, UC-06 load test, cc/bcc EXPLAIN not prepared (§10.3).
- **Remote DB exposure:** `.env` targets the remote host the real-test guard authorizes for destructive cleanup (§10.1). Recommend a follow-up to restrict destructive cleanup to localhost (not done; not in scope).
- **`auth.service` timeout** observed only on this branch's full runs (§9a); not proven pre-existing; no auth code changed.
- Deterministic pre-existing failures (13) and the intermittent `real.captcha` failure, all also failing on base `6f89d2b` (§9a).
- **P13c NOT approved:** removing a superseding `hard_bounce` does not reinstate the `manual` row it superseded (kept only as history); a weaker incoming reason under a stronger active row is not recorded. Dormant today (no manual/unsubscribe writers, no removal endpoint). **FR-API-13 and the unsubscribe implementation must revisit this before release.**
- [REAL-MS] gates; unsubscribe future dependency.

## 12. Final Status
Stage 2 implementation complete for the approved scope; offline checks pass (except pre-existing failures noted). DB-dependent verification is pending the Pre-PR Gate. No commit/push performed.

---

## Questions & Answers
| # | Question | Answer / decision | Effect | Status |
|---|---|---|---|---|
| 1 | Branch base (send-emails not merged) | User merged it; main up to date | Branch from fresh `origin/main` | Confirmed |
| 2 | Retention days storage | Plan entitlement `send.log_retention_days` (3/14/30/30; no Send sub → send_free) | Seed + resolver | Confirmed |
| 3 | Event dedupe / multi-recipient | Add `recipient` + `dedupe_key`, DB uniqueness (8 sub-requirements) | Migration, dedupe-key.ts | Confirmed |
| 4 | Click tracking needs CNAME? | Yes (D4a) | `getSendTrackingConfig` | Confirmed |
| 5 | Status follow rule | Precedence, no downgrade (D5) | Status model | Confirmed |
| 6 | Usage counters | Yes, same transaction, UTC day of occurred_at (D6) | Counters | Confirmed |
| 7 | Open/click recording | First per message / per (message, URL) (D7) | Dedupe keys | Confirmed |
| 8 | CSV cap | 10,000 rows (D8) | Export | Confirmed |
| 9 | Rev.3/4 decisions | P4h removable hard bounces; D5s soft→delivered; D6u; D2t current plan; P12 8.0.17+ conditional; P5 To/Cc/Bcc; P3 30-day expiry; P6 10×2s; PERF p95<1s; API additive; UNSUB future; SUP | Plan Rev. 4 | Confirmed |
| 10 | Rev.4.1 decisions | D5s model, P3 same 404, P11, D3, P7 (cond.), P8, P10 (cond.) approved; **P4m rejected**; P9 clarified | Plan Rev. 4.1 | Confirmed / P4m rejected |
| 11 | Q-A…Q-D | UC-06 from occurred_at 30s+30s; B1 hard_bounce > manual; C1 only (C2 NOT approved); lock order message→events→suppressions→usage | Plan Rev. 4.3 | Confirmed |
| 12 | Q-E resultId Unicode | Byte-exact, no normalization | dedupe-key + schema | Confirmed |
| 13 | P1 / P2 at Stage 2 start | Both approved | MailServer contract; token format | Confirmed |
| 14 | P13c (shadow rows, reinstatement) | Not approved | Not implemented; weaker incoming reason = no-op | Pending (proposed) |
| 15 | Branch name | `feat/send-events` | Branch created | Confirmed |
| 16 | Final read-only review findings (2026-12-01): retry after exhausted job, missing final alert, P13c gap, tracking limits on shared IPs, CSV bcc, click-failure observability | **A approved:** `resetAttemptsMade: true` + regression test. **B approved:** final-failure alert only when attempts are exhausted, no duplicates. **P13c NOT approved** — document limitation; FR-API-13/unsubscribe must revisit before release. **D-I3 approved:** valid pixel/redirect must never break under rate limiting; keep abuse protection. **D-I8 approved:** add `bcc`; include `domainId`/API key/`scheduledAt` only if supported; correct report. **D-I4 approved:** keep redirect on failure; add metric/alert; bound latency; never log URL | Fixes implemented (§9a, Changes) | Confirmed |
| 17 | Pre-PR Gate authorization scope | Gate authorized, but NOT migrations, DB-writing tests, `prisma generate`, seeds, cleanup, commit/push without separate approval | Non-DB checks run; DB steps prepared and held (§10) | Confirmed |

## Problems Encountered & Resolutions
| # | Problem | Discovery | Root cause | Resolution | Files | Verification |
|---|---|---|---|---|---|---|
| P-1 | `withSendSystemLock` transaction times out at 120 s but approved retention budget is 10 min | Stage 2 design review of the lock helper | Lock is held inside an interactive transaction with fixed timeout | Added optional `{ timeoutMs }` (default unchanged); retention passes budget + 2 min | `send.jobs.ts` | `event.worker.test.ts` asserts timeout > 10 min; existing callers unchanged (jobs suite green) |
| P-2 | Raw-query deadlocks surface as P2010/1213, not P2034; concurrent suppression insert needs whole-tx retry | Design of result transaction | `withDeadlockRetry` only matched P2034 | Optional predicate param + `isRawDeadlockOrLockTimeout`; result tx retries 1213/1205/P2034/suppression conflict | `core/db/transaction-retry.ts`, `event.service.ts` | Unit test "concurrent-insert conflict is retried" ✅; real behaviour [GATE] |
| P-3 | Existing delivery-worker tests failed (`db.$extends is not a function`) | `npm test` after wiring tracking | Worker now calls `getSendTrackingConfig`; tests did not inject it | Added `getTrackingConfig: async () => null` to the 6 dep objects | `send.jobs.test.ts` | 13/13 ✅ |
| P-4 | `env.test.ts` production-success cases would fail | Adding prod guard for dev tracking key | New required non-default prod config | `BASE_ENV` supplies a non-default ring; added ring tests | `env.test.ts` | ✅ |
| P-5 | `listMessages` JOIN made `id`/`created_at` ambiguous | Code review while writing repo | Unqualified shared select | Switched to `(id, created_at) IN (derived keys)` | `event.repository.ts` | Typecheck ✅; SQL correctness [GATE] |
| P-6 | 15 failing tests in `test:unit` | Full run | **Corrected after baseline comparison (see §9a):** 13 fail deterministically on base `6f89d2b` too; `real.captcha` fails intermittently on base too; the `auth.service` history-reuse **timeout** was observed only on this branch's full runs (0/3 base full runs, 3/3 isolated passes) — NOT proven pre-existing | Not changed (out of scope) | — | Baseline runs §9a |
| P-7 | Strict token param schema would return 422 and break the "same 404" rule (P3) | Writing schemas | `validate` middleware maps Zod errors to 422 | Permissive token schema; all checks inside `openTrackingToken` | `event.schemas.ts` | Route test: malformed/expired/tampered → identical 404 ✅ |
| P-8 | Helmet's default CORP `same-origin` would block the pixel in webmail | Writing controller | Cross-origin `<img>` | Pixel response sets `Cross-Origin-Resource-Policy: cross-origin` | `event.controller.ts` | Route test ✅ |
| P-9 | Combined shell heredoc for docs failed to parse | Writing docs | Shell quoting | Used a scratch Python helper; nothing partially written | docs | Verified appended once |
| P-10 | First "concurrent insert" test injected inside the snapshot (rolled back) | Self-review | Test design | Injection moved before the transaction | `event.service.test.ts` | ✅ |
| P-11 | A redelivered result whose job had exhausted its attempts got only ONE more attempt | Final read-only review: BullMQ 5.81.5 `Job.retry()` resets `attemptsMade` only with `resetAttemptsMade` (`job.js:998`, `reprocessJob-8.lua`) | `job.retry()` called without options | `job.retry("failed", { resetAttemptsMade: true })` (decision A) | `event.service.ts` | Regression test "decision A: an EXHAUSTED failed job…" ✅ (mocked; real BullMQ unverified) |
| P-12 | Plan §10.5 "final failure raises an alert" not implemented | Final review | Only the generic worker `Job failed` log existed | `processDeliveryResultJob` alerts once on the final attempt / unrecoverable payload (decision B) | `event.service.ts` | 6 tests in "decision B" ✅ |
| P-13 | Invalid-token requests consumed the per-IP recording budget, so a flood of invalid tokens could suppress recording of valid ones | New route test "invalid tokens keep a hard per-IP limit…" failed (0 recordings instead of 2) | Recording budget counted every request | Recording budget `skip`s invalid tokens | `event.routes.ts`, `core/http/rate-limit.ts` | Route tests ✅ |
| P-14 | `.env` `DATABASE_URL` is a remote host that the real-test guard authorizes for destructive cleanup | Gate target discovery (read-only) | Pre-existing guard design (send-emails) | Gate commands pin local targets explicitly and re-verify; guard not modified | — | Not executed (held) |

## Decisions & Changes History
- Plan revisions Rev.1 → 4.4 (+ corrections) with user decisions as listed in Q&A; P4m rejected; C2 not approved; P13c proposed only.
- **Implementation-level choices made within the approved plan (please review; none changes a confirmed decision):**
  - **D-I1** `withSendSystemLock` optional timeout (P-1).
  - **D-I2** `withDeadlockRetry` optional predicate (P-2).
  - **D-I3** *(superseded by the approved D-I3 decision below)* Rate limits: export 5/min/user — **this value is in the approved plan (§8)**; tracking 600/min/IP hard 429 was an implementation choice.
  - **D-I4** *(confirmed and extended by the approved D-I4 decision below)* A click whose event recording fails still redirects.
  - **D-I5** Invalid results are logged and dropped at enqueue (not rejected), since redelivery cannot fix them; a redelivered result whose BullMQ job already failed is retried (*now with `resetAttemptsMade`, decision A*).
  - **D-I6** Tracking-config lookup DB error → retryable delivery failure (same as the domain check); null config → no tracking.
  - **D-I7** Public `GET /v1/emails` returns `{ items, nextCursor }` unwrapped (consistent with `GET /v1/emails/:id`); dashboard wraps in `{ data }`.
  - **D-I8** *(CORRECTION)* The original CSV column list (`id,created_at,status,from,to,cc,subject,tags,last_event_at`, no bcc) was **my implementation choice, NOT an approved plan requirement** — Rev. 4.4 and BRD FR-API-10 specify no columns. The earlier wording "per plan" was inaccurate. Superseded by the approved D-I8 decision below.
- **Approved review decisions (user, 2026-12-01) and how they were implemented:**
  - **A** — `enqueue` retries a `failed` job with `retry("failed", { resetAttemptsMade: true })`; non-failed states are never retried.
  - **B** — `processDeliveryResultJob` emits one `send_result_job_failed_final` alert (severity error) when the attempt that fails is the last (`attemptsMade + 1 >= opts.attempts`, default 10 — same rule as `processSendDeliveryJob`) or the payload is unrecoverable. Data: jobId, reason, attempt number, messageId, type, error class — never recipient, SMTP text or error message. A later redelivery that exhausts again alerts again (a new exhaustion).
  - **P13c** — NOT approved; nothing implemented; limitation documented (KNOWN_LIMITATIONS, PR §10).
  - **D-I3** — token validated before any limiter. Invalid tokens: hard per-IP 429 (`rateLimitByIp` + new optional `skip`), 600/min, counts only invalid tokens (protection level for invalid traffic unchanged). Valid tokens: never rejected; new `flagRateLimitByIp` recording budget (600/min, counts only valid tokens, `passOnStoreError: true`) marks the request, and the event write is skipped (throttled `send_tracking_record_rate_limited` warn log). Trade-off: a flood of one *valid* token from one IP is no longer rejected (it is served without DB writes); request-flood/DoS protection remains an infrastructure concern.
  - **D-I4** — redirect/pixel still served on failure; the response waits at most `TRACKING_RECORD_MAX_WAIT_MS` (500 ms) for the write (the write continues in the background); failures log `send_tracking_event_record_failed` (error class/code only) and raise `send_tracking_record_failed` at most once per 5 min per process with the failure count; slow writes log `send_tracking_record_slow` (throttled). No metrics backend exists in the project, so "metric" = counted, throttled alert/log.
  - **D-I8** — CSV columns now `id,created_at,status,from,to,cc,bcc,subject,tags,domain_id,api_key_id,scheduled_at,last_event_at`. All are existing `send_messages` columns already returned by the same tenant-scoped, owner/developer JSON list; API key *name* not added (would need an extra join; `apiKeyName` is only on the detail view).
- Not selected for D-I3: raising the hard limit only (still breaks pixels at scale); `skipSuccessfulRequests` on one limiter (an IP over the limit would then also lose valid redirects); per-token limits (no abuse benefit for invalid tokens).
- Rejected/not selected: P4m (multi-row suppressions), C2, C3, B2, measuring UC-06 from receipt only, NFC normalization of resultId, single tracking key, HMAC-only token.

## All Changes & Modifications History
| Category | What changed | Why | Files | Status | Verification |
|---|---|---|---|---|---|
| Code | MailServer `DeliveryResult` contract + `onDeliveryResults`; fake `emitDeliveryResult`; proxy | P1 | `integrations/mail-server/*` | implemented | fake tests ✅ |
| Code | Canonical dedupe keys (v1, byte-exact resultId) | D3, Q-E | `events/dedupe-key.ts` | implemented | golden vectors ✅ |
| Code | Tracking tokens, URL canonicalization, HTML rewriting | P2, P3, P9, D4 | `events/tracking.ts`, `config/send-tracking-keys.ts` | implemented | tracking tests ✅ |
| Code | Events repository/service/controller/routes/schemas | FR-API-09/10/12/16, retention | `events/*` | implemented | service/route/worker tests ✅ |
| Code | Worker: tracking before submit; retention runner; lock timeout option | D4, D2t | `send.jobs.ts` | implemented | jobs/worker tests ✅ |
| Code | Worker dispatch + result handler registration + retention handler | R-10, P1 | `apps/worker.ts` | implemented | worker test ✅ |
| Code | `/t` mount; `/logs` mount; `GET /v1/emails` | API | `apps/api.ts`, `send.router.ts`, `email.routes.ts` | implemented | route tests ✅ |
| Code | C1 X-first upsert; `recipient` in events; `sent`/`suppressed` dedupe key; exported select/mapper | Q-C, D3 | `email.repository.ts`, `email.service.ts` | implemented | repo tests ✅ |
| Code | `getSendTrackingConfig` (shared loader; ctx function output unchanged) | D4a/D4b | `domains.public.ts` | implemented | tracking-config tests ✅ |
| Code | `withDeadlockRetry` predicate + `isRawDeadlockOrLockTimeout`; `toCsvLine` | P-2, export | `core/db/transaction-retry.ts`, `core/utils/csv.ts` | implemented | tests ✅ |
| Database | send_events columns/UNIQUE/CHECKs; send_messages MVIs | D3, P5 | migration `20261201120000_…`, `send.prisma` | **prepared, not applied** | `prisma validate` ✅; DB [GATE] |
| Database | Seed `send.log_retention_days` + values | D2 | `catalog.seed.ts` | **prepared, not run** | seed tests ✅ (mocked) |
| Plan | Rev.1 → 4.4 + Q-E/P1/P2 resolution; saved to feature folder | Stage 1 | `IMPLEMENTATION_PLAN.md` | implemented | — |
| Docs | prisma README §20; project-context (6 files); API doc; PR; this report | §13 | `prisma/README.md`, `AGENT/**` | implemented | — |
| Tests | New suites (dedupe-key, tracking, event.service, event.routes, event.worker, send-tracking-config, Gate real-DB suite); additions to env/csv/fake/email.repository/send.jobs tests | coverage | see PR §8 | implemented (real-DB suite prepared, not run) | results above |
| Config | `SEND_TRACKING_KEYS`, `SEND_TRACKING_ACTIVE_KID` (+ prod guard); `CONSTANTS.SEND_EVENTS`; `.env.example` | P2 | `env.ts`, `constants.ts`, `.env.example` | implemented | env tests ✅ |
| Reverted/abandoned | `publicEmailListMiddleware` export (replaced by reusing `email.routes` limiter); strict token param schema (replaced, P-7) | consistency, P3 | `event.routes.ts`, `event.schemas.ts` | reverted during Stage 2 | — |
| Code (review fix A) | Failed result job retried with `resetAttemptsMade: true` | Decision A | `events/event.service.ts` | implemented | unit ✅ |
| Code (review fix B) | Final-failure alert `send_result_job_failed_final`; `DeliveryResultJob` input type | Decision B, plan §10.5 | `events/event.service.ts` | implemented | unit ✅ |
| Code (D-I3) | Token resolved before limiters; invalid-token hard limit; valid-token recording budget; `createTrackingRoutes(limits)` | Decision D-I3 | `events/event.routes.ts`, `events/event.controller.ts`, `events/event.service.ts` | implemented | route + service tests ✅ |
| Code (D-I3) | `rateLimitByIp` optional `skip`; new `flagRateLimitByIp` + `RATE_LIMITED_LOCAL` (backward compatible) | Decision D-I3 | `core/http/rate-limit.ts` | implemented | `rate-limit.test.ts` ✅ |
| Code (D-I4) | `TrackingService.resolve()` / `record()` (bounded wait, never throws), `IntervalReporter`, throttled failure alert, error-class-only logging | Decision D-I4 | `events/event.service.ts` | implemented | unit ✅ |
| Code (D-I8) | CSV adds `bcc`, `domain_id`, `api_key_id`, `scheduled_at` | Decision D-I8 | `events/event.service.ts` | implemented | unit ✅ |
| Config | `TRACKING_RATE_LIMIT_PER_MINUTE` replaced by `TRACKING_INVALID_TOKEN_LIMIT_PER_MINUTE` (600) + `TRACKING_RECORD_LIMIT_PER_MINUTE` (600); added `TRACKING_RECORD_MAX_WAIT_MS` (500), `TRACKING_RECORD_ALERT_INTERVAL_MS` (5 min) | D-I3/D-I4 | `config/constants.ts` | implemented | typecheck ✅ |
| Tests (Gate) | Real suite fixes: MVI candidacy via `EXPLAIN FORMAT=JSON` for to/cc/bcc; deterministic lock signals in tracking-vs-retention tests; new UC-06 load test; broken inline PERF test removed; new opt-in `send-events.perf.integration.test.ts` (server-side 1M seed, per-scenario p95, MVI choice at volume, batched cleanup) | Gate §10.3 | `tests/integration/send/send-events*.integration.test.ts` | implemented | §10.4 |
| Database (Gate) | Migration `20261201120000` **applied** to remote test DB `mailreal` (user-approved); tables wiped by guarded cleanup (user chose no restore) | Gate | — | **executed** | `migrate status` up to date |
| Tests | +2 (A), +6 (B), tracking block's 5 tests rewritten to `resolve`/`record` (failure test now asserts the throttled, URL-free alert) + 2 new (slow write, recording budget), +1 IntervalReporter, +1 CSV columns (header assertion updated); +5 tracking rate-limit route tests; +2 limiter tests | Decisions | `event.service.test.ts`, `event.routes.test.ts`, `core/http/rate-limit.test.ts` | implemented | ✅ |
| Docs | Report (this file: §9a, §10 Gate, D-I8 correction, Q&A 16–17, P-11…P-14), PR, API doc, 4 project-context files | Decisions | `AGENT/**` | implemented | — |
| Other | No dependency changes; no git commit/push | — | — | — | `git status` |

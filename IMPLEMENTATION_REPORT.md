# Implementation Report — Send Emails (`feat/send-emails`)

**Feature:** Public Outbound Send API (`/v1/emails*`), Quota Reconciliation (`PQ-2`), Encrypted Payload Store, & Delivery Worker
**Branch:** `feat/send-emails` (branched from fetched `origin/main` at `c71ffca`)
**Plan Reference:** `AGENT/features/send-emails/IMPLEMENTATION_PLAN.md` (Rev. 7 — approved Stage 1 + Stage 2)
**Status:** Stage 2 Offline Implementation Complete — Stopped cleanly before Stage 3 / Pre-PR validation (`prisma migrate deploy`, `prisma generate`, `npm run test:integration:real`, `git commit`, `git push` **NOT** executed)

---

## 1. Feature Overview

Implemented the end-to-end transactional email sending subsystem (`POST /v1/emails`, `POST /v1/emails/batch`, `GET /v1/emails/:id`, `DELETE /v1/emails/:id`), backed by:
- Additive MySQL `8.0.16+` schema tables (`send_messages`, `send_events`, `suppressions`, `send_usage_daily`, `send_quota_refunds`) with monthly `RANGE COLUMNS` partitions on `send_messages`, enforced `CHECK` constraints, and `suppressions.active_email` `VIRTUAL` unique index.
- Hash-Tagged `PQ-2` Redis + MySQL two-phase daily quota reservation & reconciliation protocol (`send:quota:{<tenantId>:<YYYY-MM-DD>}:base|inflight|wm|rel:cancel:<messageId>`).
- Bounded AES-256-GCM encrypted `ObjectStorage` payload persistence (`8 MiB` single / `16 MiB` batch caps, `60s` / `120s` upload deadlines, real `AbortSignal` propagation).
- Atomic MySQL durable idempotency (`send_idempotency` with `NOW(3)` lookup, 20s heartbeat, race-free `stopAndAwait()` handoff, `> 60s` stale `pending` & `> 24h` expired `accepted` reclaim, never reclaiming `failed`).
- Asynchronous worker delivery (`QUEUE_NAMES.SEND_DELIVERY`, atomic DB `queued -> sending` lease claim, `30s`/`30s`/`60s`/`15s`/`>= 90s` bounded deadlines, `affectedRows === 1` fenced payload cleanup, `removeOnFail: { age: 32 * 24 * 3600 }`) plus delivery, quota, and orphan-payload scheduled reconcilers and worker fallback timers.

---

## 2. Requirements Coverage

| Requirement / Design Item | Implementation Coverage |
| --- | --- |
| **Auth boundary (`/v1/emails*`)** | Removed `flexibleSendAuth` / JWT support; all 4 `/v1/emails*` routes require strictly `apiKeyAuth`, `apiKeyRateLimiter`, `requireStatus`, and `requireScope`. |
| **Single & Batch Send (`D1`, `D2-C`, `RQ-1a`, `RQ-1b`)** | `POST /v1/emails` (`202`) & `POST /v1/emails/batch` (`1..100` items, `202` all accepted / `207` partial or zero accepted + `Retry-After` on `429`), sequential quota admission without caching 0-accepted batches as `accepted`. |
| **Payload Validation (`D3`, `P2-11`)** | `sendEmailSchema` enforces `.strict()`, RFC 5322 header rules + prohibited headers, RFC 2045 `contentType` regex, O(n) char-code Base64 decoded byte sizing (`<= 7 MiB`), `<= 10` attachments, `<= 20` tags, `10mb` HTTP JSON limit (`413 PAYLOAD_TOO_LARGE`). |
| **Domain, Trial & Suppression Checks** | Hardened `domains.public.ts` `isSendable()`, removed fail-open `tier.repository.ts` `isVerifiedDomain()`, normalized (`trim().toLowerCase()`) trial recipient checks & active `suppressions` lookup (`422 RECIPIENT_SUPPRESSED`). |
| **Quota Engine (`PQ-2`, `UQ-4b`, `Q-REV7-1`..`Q-REV7-3`)** | Hash-Tagged Lua scripts co-slotted across `{<tenantId>:<YYYY-MM-DD>}`, MySQL `FOR SHARE` hydration, production fail-closed `503`, standalone-compatible + cluster-ready slot parity verified. |
| **Get & Cancel (`RQ-2`)** | `GET /v1/emails/:id` exposes `sending` + `send_events` and documents non-monotonic `sending -> queued` recovery; `DELETE /v1/emails/:id` commits MySQL cancellation (`same UTC day` + `>= 60s` ahead) resiliently during Redis outages with `quotaSyncStatus`. |
| **Worker & Reconcilers (`P1-01`..`P1-05`, `P2-01`..`P2-12`)** | Bounded worker deadlines (`P1-01`), `affectedRows === 1` fenced payload delete (`P1-03`), `(created_at, id)` cursor pagination (`P2-05`), `32d` failed-job retention (`Q-REV7-2` `P2-08` adjustment), `60m` orphan cleaner grace + daily `send_idempotency` telemetry (`P2-12`). |

---

## 3. Files Created / Modified

*(Cross-checked against `git status --short --branch` and `git diff --stat`)*

### 3.1 Modified Existing Files (41 tracked files)
- **Schema & Database Docs:**
  - `prisma/schema/send.prisma` — Added `SendMessageStatus`, `SendEventType`, `SendBounceType`, `SuppressionReason`, `SendMessage`, `SendEvent`, `Suppression`, `SendUsageDaily`, `SendQuotaRefund`.
  - `prisma/schema/identity.prisma` — Added inverse relations (`suppressions`, `sendUsageDaily`, `sendQuotaRefunds` on `Tenant`; `removedSuppressions` on `User`).
  - `prisma/README.md` — Updated MySQL minimum version to `8.0.16+`; added §19 schema/partition/constraint docs.
  - `src/core/db/tenant-scope.ts` — Registered `"SendEvent"` in `PLATFORM_GLOBAL_MODELS`.
- **Core Errors, Logger & Security:**
  - `src/core/errors/error-codes.ts`, `messages.en.ts`, `messages.ar.ts` — Added `PAYLOAD_TOO_LARGE` (`413`), `SEND_DOMAIN_NOT_VERIFIED` (`403`), `RECIPIENT_SUPPRESSED` (`422`), `EMAIL_NOT_CANCELLABLE` (`409`).
  - `src/core/http/error-handler.ts` + `error-handler.test.ts` — Mapped `413` body-parser errors (`entity.too.large`); attached `Retry-After` on `429` `AppError`.
  - `src/core/logger/logger.ts` + `logger.redaction.test.ts` — Added `html`, `text`, `attachments`, `*.content`, and `req.body.*` body paths to `LOG_REDACT_PATHS`.
  - `src/core/security/encryption.ts` + `encryption.test.ts` — Added binary AES-256-GCM `encryptBuffer` / `decryptBuffer`.
- **Integrations:**
  - `src/integrations/object-storage/object-storage.interface.ts`, `local.storage.ts`, `local.storage.test.ts`, `s3.storage.ts`, `index.ts` — Added `{ signal?: AbortSignal }`, atomic `.tmp.<uuid>` + `rename` writes, cursor-paginated `list()`, memoized `S3Client`, accurate `404` mapping.
  - `src/integrations/mail-server/mail-server.interface.ts`, `fake.mail-server.ts`, `fake.mail-server.test.ts`, `index.ts` — Added `MailServerSubmissionError`, `submit`, `getSubmissionStatus`, `AbortSignal`, dedupe, scripted test outcomes.
- **Domains & Send Modules:**
  - `src/modules/domains/domains/domains.public.ts` — Hardened `isSendable()`, exported `findDomainByNameForTenant` and `isDomainSendableForTenant`.
  - `src/modules/send/tiers/tier.repository.ts` — Deleted fail-open `isVerifiedDomain()`, added batched `findVerifiedRecipients()`.
  - `src/modules/send/tiers/tier.service.ts` + `tier.service.test.ts` — Integrated `PQ-2` Lua protocol, `FOR SHARE` hydration, batch admission, cancellation refund sync, production `503`.
  - `src/modules/send/emails/email.schemas.ts` — Hardened schemas, `normalizeEmailAddress`, `canonicalizeJson`, `computeIdempotencyHash`, O(n) Base64 sizing, RFC 2045/5322 validation.
  - `src/modules/send/emails/email.repository.ts` — Replaced Prisma delegate assumptions on new tables with parameterized `Prisma.sql` raw SQL transactions and cursor reconciler queries.
  - `src/modules/send/emails/email.service.ts` + `email.service.test.ts` — Full `sendEmail`, `sendBatch`, `getEmail`, `cancelEmail`, heartbeat handoff, `SEND_DELIVERY_REMOVE_ON_FAIL = { age: 32 * 24 * 3600 }`.
  - `src/modules/send/emails/email.controller.ts` & `email.routes.ts` + `email.routes.test.ts` — API-key-only 4-endpoint router + `Idempotency-Key` extraction.
  - `src/modules/send/send.jobs.ts` & `src/modules/send/index.ts` — Delivery processor, delivery/quota reconcilers, orphan payload cleaner + telemetry.
- **Worker, Queues, Config & Tests:**
  - `src/core/queue/queues.ts`, `src/core/queue/schedules.ts`, `src/apps/worker.ts` — Configured `send-delivery` queue (`removeOnFail: { age: 32 * 24 * 3600 }`), 3 cron schedules, dispatch, shutdown-safe fallback intervals.
  - `tests/setup/jest-env.ts`, `jest.config.ts`, `package.json` — Added mock Queue `addBulk`, `Prisma` raw SQL helpers, Windows-safe `testPathIgnorePatterns: ["tests[/\\\\]integration[/\\\\]send[/\\\\]"]`, and `"test:integration:real"` script.

### 3.2 Newly Created Files & Directories
- `prisma/migrations/20261130120000_send_messages_events_suppressions_usage/migration.sql` (prepared, **not applied**)
- `src/modules/send/tiers/quota-lua.ts`
- `src/modules/send/emails/email-payload.store.ts` & `email-payload.store.test.ts`
- `src/modules/send/emails/email.schemas.test.ts`
- `src/modules/send/send.jobs.test.ts`
- `jest.integration.config.ts` (`maxWorkers: 1`)
- `tests/setup/send-integration-helpers.ts`
- `tests/integration/send/idempotency.integration.test.ts`, `quota-reconciliation.integration.test.ts`, `send-constraints.integration.test.ts`
- Documentation & Reports:
  - `AGENT/api/testing/send-emails-api.md`
  - `AGENT/api/testing/send-tiers-api.md` (updated)
  - `AGENT/api/testing/api-inventory.md` (updated: 80 -> 83 endpoints)
  - `AGENT/project-context/*` (`TESTING_ARCHITECTURE.md`, `DATABASE_ARCHITECTURE.md`, `BACKGROUND_JOBS_AND_EVENTS.md`, `EXTERNAL_INTEGRATIONS.md`, `API_ARCHITECTURE.md`, `MODULE_CATALOG.md`, `KNOWN_LIMITATIONS_AND_RISKS.md`)
  - `AGENT/features/send-emails/IMPLEMENTATION_REPORT.md` & `AGENT/PR/send-emails.md`

---

## 4. Architecture

1. **HTTP Surface (`src/modules/send/public-api.router.ts` -> `emails/email.routes.ts`):** Mounted at `/v1/emails` in `src/apps/api.ts`; every request passes `apiKeyAuth`, `apiKeyRateLimiter`, `requireStatus`, `requireScope`, and Zod validation (`10mb` Express JSON limit with `413 PAYLOAD_TOO_LARGE` localization).
2. **Pre-Commit Pipeline (`email.service.ts`):** Canonical JSON hash -> `send_idempotency` claim/reclaim + `20s` heartbeat -> domain sendability (`domains.public.ts`) + lock + suppression + tier/AUP/trial checks -> Redis `PQ-2` quota reserve (`quota-lua.ts` + `tier.service.ts`) -> AES-256-GCM payload upload (`email-payload.store.ts`) -> heartbeat `stopAndAwait()` -> atomic MySQL commit -> Redis follow-up commit -> best-effort BullMQ `send-delivery` enqueue.
3. **Worker & Reconcilers (`src/modules/send/send.jobs.ts` -> `src/apps/worker.ts`):**
   - `processSendDeliveryJob`: Atomic DB claim (`queued -> sending`), bounded fetch/decrypt/submit/finalize deadlines, `affectedRows === 1` fenced payload deletion.
   - `reconcileSendDelivery` (`* * * * *` + 60s worker fallback), `reconcileSendQuota` (`*/5 * * * *` + 5m worker fallback), `cleanupOrphanSendPayloads` (`30 2 * * *` with `60m` grace + read-only `send_idempotency` table stats telemetry).

---

## 5. Database Changes

- **Prepared only (NOT APPLIED in Stage 2):** `prisma/migrations/20261130120000_send_messages_events_suppressions_usage/migration.sql` + updated `prisma/schema/send.prisma`, `prisma/schema/identity.prisma`, `prisma/README.md`.
- **Tables & Constraints:**
  - `send_messages`: Composite PK `(id, created_at)`, monthly `RANGE COLUMNS (created_at)` partitions (`p2026_11`..`p2027_12` + `p_max`), `sending` status + `claim_token`/`claimed_until`, index `(status, created_at, id)`.
  - `send_events`: `SendEvent` in `PLATFORM_GLOBAL_MODELS`, `send_events_bounce_type_chk`.
  - `suppressions`: `VIRTUAL` generated column `active_email` (`UNIQUE (tenant_id, active_email)`), BR-18 `CHECK` constraints.
  - `send_usage_daily`: Non-negative `CHECK` constraints (`sent >= 0`, `delivered >= 0`, `bounced >= 0`, `complained >= 0`).
  - `send_quota_refunds`: `CHECK (units > 0)`, indexes `(reconciled_at, id)` and `(tenant_id, quota_day, id)`.
- **Pre-existing ungenerated Prisma client note:** `prisma generate` has **not** been run locally (forbidden in Stage 2).

---

## 6. Endpoints

Documented in full in [`AGENT/api/testing/send-emails-api.md`](../../api/testing/send-emails-api.md) and indexed in [`AGENT/api/testing/api-inventory.md`](../../api/testing/api-inventory.md) (plus cross-linked from [`AGENT/api/testing/send-tiers-api.md`](../../api/testing/send-tiers-api.md)):
- `POST /v1/emails` — Submit single email (`202 Accepted`)
- `POST /v1/emails/batch` — Submit batch up to 100 messages (`202` / `207` + `Retry-After`)
- `GET /v1/emails/:id` — Retrieve message state & `send_events` (`200 OK`, documents `sending` & `sending -> queued`)
- `DELETE /v1/emails/:id` — Cancel `queued` same-UTC-day scheduled email (`200 OK`, MySQL-authoritative with `quotaSyncStatus`)

---

## 7. Code Reuse

Reused existing platform modules directly: `apiKeyAuth`, `apiKeyRateLimiter`, `requireStatus`, `requireScope`, `validate`, `AppError` localization pipeline, `encrypt`/`decrypt` (`encryption.ts`), `objectStorage` (`local.storage.ts`/`s3.storage.ts`), `FakeMailServer`, `tierService` + `tierRepository`, `getQueue` + `system_locks` (`GET_LOCK`), and `domains` public interface (`domains.public.ts`).

---

## 8. Security and Concurrency

- Strict `apiKeyAuth` on `/v1/emails*`; cross-tenant lookups return `404`.
- Sensitive HTML/text/attachment payloads encrypted with AES-256-GCM before hitting storage and redacted from Pino logs (`LOG_REDACT_PATHS`).
- `L1`–`L8` MySQL lock order respected across `send_idempotency -> send_messages -> send_usage_daily -> send_quota_refunds`; `FOR SHARE` cold hydration serializes behind uncommitted `DELETE` `X`-locks.
- Worker ownership fenced by `claim_token` (`affectedRows === 1`) before final DB update or `ObjectStorage` object deletion.

---

## 9. Testing Results

### 9.1 Executed Offline Checks (after final code/config edits)

| Check / Command | Outcome | Observed Details |
| --- | --- | --- |
| `npx prisma validate` | **PASS** | `The schemas at prisma\schema are valid` |
| `npm run check:circular` | **PASS** | `0` circular dependencies across `764` files |
| `npm run lint` | **PASS** | `0` errors; `10` pre-existing warnings in `tools/staff-bootstrap.ts` |
| `npm run test:integration` | **PASS** | **6 / 6 suites passed**, `43` passed, `1` todo (`44` total); `tests/integration/send/` cleanly excluded |
| Targeted `feat/send-emails` Jest suites (12 suites) | **PASS** | `11` suites (`error-handler`, `logger.redaction`, `encryption`, `local.storage`, `fake.mail-server`, `tier.service`, `email-payload.store`, `email.schemas`, `email.service`, `email.routes`, `send.jobs`) = **123/123 passed**; `schema-localization.test.ts` = **12/12 passed** |
| `npm run typecheck` | **FAIL (6 pre-existing)** | **0 errors** in all `feat/send-emails` files; `6` pre-existing `origin/main` errors in `payment.repository.ts(177,15)` & `wallet.repository.ts(25,64,87,113,138)` because `prisma generate` has not been run after PR #61 |
| `npm run build` | **FAIL (same 6)** | Same `6` pre-existing ungenerated-client `tsc` errors from `origin/main` billing files |
| `npm run test:unit` | **214 / 216 PASS** | `214 passed, 2 failed` (`2680 passed, 18 todo, 3 failed, 2701 total`). Both failures are pre-existing on `origin/main` and untouched by this branch: `invoice-pdf.service.test.ts` (`STAFF_JWT_SECRET: Required` in subprocess `.env`) and `api-key.routes.test.ts` (`404` on `/v1/api-keys`, unmounted since `origin/main` commit `97b0255`) |

### 9.2 Not Executed / Blocked Gates (Pre-PR, Stage 3 & Stage 4)
- `npx prisma migrate deploy` & `npx prisma generate` (forbidden in Stage 2; requires MySQL `8.0.16+`).
- `npm run db:seed` (forbidden in Stage 2).
- `npm run test:integration:real` (`tests/integration/send/*.integration.test.ts`, `maxWorkers: 1`) — authored and ready; requires live MySQL `8.0.16+` + applied migration + generated Prisma client + live Redis 7+.
- Real MTA (`MAIL_SERVER_PROVIDER="real"`, `[REAL-MS]` gate) — requires operator MTA credentials and `>= 24h` dedupe verification.
- Stage 3 (`git commit` / `git push`) and Stage 4 live HTTP E2E against staging/local running API & Worker.

---

## 10. Unresolved Issues

1. **Migration & Prisma Client Pending (`Stage 2` restriction):** `20261130120000_send_messages_events_suppressions_usage` is prepared only; local `npm run typecheck`/`build` shows 6 pre-existing `origin/main` billing client errors until `prisma generate` executes.
2. **Real MySQL/Redis Tests Unexecuted:** `npm run test:integration:real` must run in the Pre-PR environment against MySQL `8.0.16+` and Redis 7+.
3. **Pre-existing `origin/main` Unit Test Failures (out of scope):** `invoice-pdf.service.test.ts` (subprocess missing `STAFF_JWT_SECRET`) and `api-key.routes.test.ts` (`/v1/api-keys` unmounted in commit `97b0255`); left untouched to stay strictly within `feat/send-emails` scope.

---

## 11. Final Status

**Stage 2 implementation, unit/mocked-integration verification, API docs, project-context docs, and PR report are complete.** Stopped cleanly before Stage 3 / Pre-PR validation (`prisma migrate deploy`, `prisma generate`, `npm run test:integration:real`, `git commit`, `git push`).

---

## Mandatory History Sections (§11.2)

### Questions & Answers

1. **`Q-REV7-1` (Redis Topology):**
   - **Question:** Confirm current deployment & test Redis topology (Standalone vs Cluster) for `PQ-2` key layout.
   - **Confirmed Answer (User):** Current deployment and test target is **Redis Standalone**; retain `{<tenantId>:<YYYY-MM-DD>}` Hash Tags across all 4 quota keys (including `relKey`) for Cluster readiness and verify key-slot parity in `TG-5`, without requiring a live Redis Cluster in Stage 2 / Pre-PR tests.
   - **Effect:** Implemented all 4 Hash-Tagged keys + CRC-16 `computeRedisHashSlot()` in `src/modules/send/tiers/quota-lua.ts` and slot-equality assertions in `tests/integration/send/quota-reconciliation.integration.test.ts`.
2. **`Q-REV7-2` (Numeric Defaults & `P2-08` `removeOnFail` Adjustment):**
   - **Question:** Confirm Rev. 7 proposed numeric defaults and thresholds (`8 MiB` / `16 MiB`, `60s` / `120s`, `30s`/`30s`/`60s`/`15s`/`>=90s`, `31d` reconciler window, etc.).
   - **Confirmed Answer (User):** All Rev. 7 numeric defaults approved with **one adjustment to `P2-08`**: use `removeOnFail: { age: 32 * 24 * 3600 }` (32-day age retention `>` 31-day reconciler window, NO `count` cap) instead of unbounded `removeOnFail: false`, while still removing failed jobs explicitly (`job.remove()`) in reconciler Pass 1/Pass 2 after DB `status = 'failed'` commits.
   - **Effect:** Applied `SEND_DELIVERY_REMOVE_ON_FAIL = { age: 32 * 24 * 3600 }` in `src/modules/send/emails/email.service.ts` and `src/core/queue/queues.ts`, plus explicit `job.remove()` in `src/modules/send/send.jobs.ts`.
3. **`Q-REV7-3` (UTC Key Rollover):**
   - **Question:** Acknowledge one-time UTC key-format rollover behavior across prior un-tagged Redis keys vs Hash-Tagged keys.
   - **Confirmed Answer (User):** Acknowledged; cold hydration from `send_usage_daily.sent` handles rollover cleanly without dual-key fallback complexity.
4. **Stage 1 / Rev. 7 Design Approval (Prior Confirmed Instructions):** Explicit approval of `PQ-2` two-phase Lua/MySQL protocol, `D1`–`D6`, `UQ-1`–`UQ-6`, `RQ-1`–`RQ-4`, `IQ-1` (1A), `IQ-2` (2A), `Option 3-A`, `P1-01`–`P1-05`, `P2-01`–`P2-12`, and the 6-tier test plan (`TG-1`–`TG-7`).

### Problems Encountered & Resolutions

1. **Typo in `email.repository.ts` Cancellation Result Property:**
   - **Problem & Discovery:** Initial `npm run typecheck` caught `refundedUnits` referencing an undeclared `refundedUnits` variable instead of local `refundUnits` at line 768 of `src/modules/send/emails/email.repository.ts`.
   - **Root Cause:** Local variable naming mismatch in `cancelScheduledMessage`.
   - **Solution:** Updated property assignment to `refundedUnits: refundUnits`.
   - **Affected Files:** `src/modules/send/emails/email.repository.ts`.
   - **Verification:** Subsequent `npm run typecheck` and `npm run build` showed zero TS errors in `email.repository.ts` or any `feat/send-emails` file.
2. **Windows Path & Parenthesis Regex Mismatch in `jest.config.ts` (`testPathIgnorePatterns`):**
   - **Problem & Discovery:** Running `npm run test:integration` unexpectedly executed `tests/integration/send/*.integration.test.ts` using mocked Prisma (`jest-env.ts`), causing mock assertion failures on those 3 files.
   - **Root Cause:** On Windows, `<rootDir>/tests/integration/send/` in `jest.config.ts` failed RegExp matching because Windows paths use `\` separators and the workspace parent directory `New folder (7)` contains unescaped regex parentheses `(7)`.
   - **Solution:** Changed `jest.config.ts` `testPathIgnorePatterns` entry to cross-platform regex `"tests[/\\\\]integration[/\\\\]send[/\\\\]"`, and updated `jest.integration.config.ts` `testMatch` to `"**/tests/integration/send/**/*.integration.test.ts"` to avoid `<rootDir>` parentheses in globs.
   - **Affected Files:** `jest.config.ts`, `jest.integration.config.ts`.
   - **Verification:** Re-running `npm run test:integration` cleanly skipped `tests/integration/send/` and passed `6/6` suites (`43 passed, 1 todo`).
3. **Windows Sandbox Port-Binding Restriction (`EACCES 127.0.0.1`):**
   - **Problem & Discovery:** Supertest HTTP tests and loopback-TLS tests failed with `connect EACCES 127.0.0.1:<port>` when run inside the restricted command sandbox.
   - **Root Cause:** Windows command sandbox blocks ephemeral loopback TCP socket binding.
   - **Solution:** Executed sandbox-capable unit suites normally first and ran socket-requiring Supertest suites (`npm run test:unit`, `npm run test:integration`, `local.storage.test.ts`, `email.routes.test.ts`) with `BypassSandbox: true`.
   - **Affected Files:** Test execution environment only (no code hacks).
   - **Verification:** All 12 `feat/send-emails` Jest suites passed `100%`, and `npm run test:integration` passed `6/6` suites.
4. **Pre-existing `origin/main` Typecheck Errors from Ungenerated PR #61 Prisma Client (Unresolved Out-of-Scope):**
   - **Problem & Discovery:** `npm run typecheck` and `npm run build` exited `1` with `6` errors in `src/modules/billing/payments/payment.repository.ts(177,15)` (`InvoiceLineKind` `"top_up"`) and `src/modules/billing/wallet/wallet.repository.ts(25,64,87,113,138)` (`walletLedger` missing).
   - **Root Cause:** `origin/main` includes PR #61 (`feat/prepaid-wallet`) schema changes whose `prisma generate` artifact has not been regenerated in `node_modules/.prisma/client`.
   - **Status / Action:** Left untouched because `prisma generate` and editing unrelated `billing` code are forbidden in Stage 2. Resolved once operator runs `npx prisma generate` in Pre-PR.
5. **Pre-existing `origin/main` Unit Test Failures (Unresolved Out-of-Scope):**
   - **Problem & Discovery:** Full `npm run test:unit` passed `214/216` suites with 2 failing suites untouched by `feat/send-emails`: `src/modules/billing/invoices/invoice-pdf.service.test.ts` (spawned `tsx` subprocess fails `env.ts` check for `STAFF_JWT_SECRET` absent in local `.env`) and `src/modules/send/api-keys/api-key.routes.test.ts` (`404` on `/v1/api-keys`, unmounted in `origin/main` commit `97b0255`).
   - **Status / Action:** Documented explicitly; left untouched so branch scope stays strictly limited to `feat/send-emails`.

### Decisions & Changes History

1. **Approved `PQ-2` Protocol & Hash Tags (`Q-REV7-1`):** Adopted Rev. 7 two-phase Lua reservation (`LUA_RESERVE_QUOTA`, `LUA_COMMIT_RESERVATION`, etc.) across co-slotted `{<tenantId>:<YYYY-MM-DD>}` keys backed by MySQL `send_usage_daily` (`FOR SHARE`), retaining Cluster Hash Tags on Standalone deployments.
2. **Adjusted Failed-Job Retention (`Q-REV7-2`):** Replaced unbounded `removeOnFail: false` with `removeOnFail: { age: 32 * 24 * 3600 }` (with no `count` cap), preserving `> 31d` recovery visibility while bounding Redis growth.
3. **API Authentication Tightening (`D1`):** Removed `flexibleSendAuth` / JWT auth from `/v1/emails*`; all 4 endpoints require API Keys.
4. **Raw `Prisma.sql` Strategy in `email.repository.ts`:** Used parameterized `Prisma.sql` queries with explicit TypeScript DTOs so `feat/send-emails` compiles cleanly even before Pre-PR `prisma generate`.
5. **No Database Retry Counter (`RQ-3`) & 24h Idempotency Reclaim (`IQ-2` Option 2A, `IQ-1` Option 1A, `Option 3-A`):** Preserved Rev. 7 approved scope without adding `delivery_attempts` or auto-purging `send_idempotency` (adding read-only `getIdempotencyTableStats()` daily telemetry `P2-12`).

### All Changes & Modifications History

| Category | What Changed | Why | Affected Files / Modules | Status | Verification |
| --- | --- | --- | --- | --- | --- |
| **Database** | Added `send_messages` (partitioned, `sending`, lease cols), `send_events`, `suppressions` (`VIRTUAL` `active_email`), `send_usage_daily`, `send_quota_refunds`; added tenant/user relations & `PLATFORM_GLOBAL_MODELS` entry; authored SQL migration & `prisma/README.md` §19 | Persist message lifecycle, suppressions, authoritative daily usage & cancellation refunds without cross-partition/FK MySQL limits | `prisma/schema/send.prisma`, `identity.prisma`, `prisma/migrations/20261130120000_.../`, `prisma/README.md`, `src/core/db/tenant-scope.ts` | Schema/SQL **prepared not applied** (`tenant-scope.ts` implemented) | `npx prisma validate` PASS; live migration pending Pre-PR |
| **Code** | Added `413`/`403`/`422`/`409` error codes & AR/EN messages, `Retry-After` `429` header, Pino body redaction, binary `encryptBuffer`/`decryptBuffer`, `ObjectStorage` `signal`/`list()`, `MailServer.submit`/`getSubmissionStatus` | Support encrypted payloads, abortable storage/MTA I/O, localized validation/policy errors, & secret redaction | `src/core/errors/*`, `core/http/error-handler.ts`, `core/logger/logger.ts`, `core/security/encryption.ts`, `integrations/object-storage/*`, `integrations/mail-server/*` | Implemented | Unit/route tests PASS (`error-handler`, `schema-localization`, `logger.redaction`, `encryption`, `local.storage`, `fake.mail-server`) |
| **Code** | Hardened `domains.public.ts` `isSendable()`; replaced fail-open `isVerifiedDomain()`; implemented `PQ-2` `quota-lua.ts` + `tier.service.ts`; implemented `email-payload.store.ts`, `email.repository.ts`, `email.schemas.ts`, `email.service.ts`, `email.controller.ts`, `email.routes.ts`; implemented worker & 3 cron reconcilers + `worker.ts` fallback loops | Enforce verified sending domains, accurate quota accounting, atomic idempotency, bounded uploads, strict API-key endpoints, crash recovery & orphan cleanup | `src/modules/domains/domains/domains.public.ts`, `src/modules/send/**`, `src/core/queue/queues.ts`, `schedules.ts`, `src/apps/worker.ts` | Implemented | Targeted Jest suites PASS (`tier.service`, `email-payload.store`, `email.schemas`, `email.service`, `email.routes`, `send.jobs`); `check:circular` 0 cycles; `lint` 0 errors |
| **Tests** | Extended mock helpers (`tests/setup/jest-env.ts`), expanded unit/route specs, created new specs (`email-payload.store.test.ts`, `email.schemas.test.ts`, `send.jobs.test.ts`), authored real MySQL+Redis integration config/harness/suites (`tests/integration/send/*`, `jest.integration.config.ts`) | Verify unit/mocked logic offline and real InnoDB/Redis concurrency/constraints in `test:integration:real` | `tests/setup/jest-env.ts`, `jest.config.ts`, `jest.integration.config.ts`, `tests/setup/send-integration-helpers.ts`, `tests/integration/send/*.ts`, `src/**/*.test.ts` | Offline suites implemented & verified; `test:integration:real` authored (Pre-PR execution) | `test:integration` PASS (6/6); 12 targeted suites PASS; `test:integration:real` pending live MySQL `8.0.16+` & Redis |
| **Config / Deps** | Added `npm run test:integration:real` script; fixed Windows regex `testPathIgnorePatterns` in `jest.config.ts` & glob in `jest.integration.config.ts` | Separate live DB+Redis integration run (`maxWorkers: 1`) from default mocked Jest runs across Windows & Linux | `package.json`, `jest.config.ts`, `jest.integration.config.ts` | Implemented | `npm run test:integration` PASS (6/6 after fix) |
| **Plan** | Preserved Rev. 7 plan intact on new branch `feat/send-emails` and applied confirmed `Q-REV7-1`..`Q-REV7-3` Stage 2 choices (incl. `32d` `removeOnFail`) | Follow approved Stage 1 blueprint without re-opening approved design | `AGENT/features/send-emails/IMPLEMENTATION_PLAN.md` (read-only during Stage 2) | Executed S1–S8 | Offline checks verified |
| **Docs** | Authored `send-emails-api.md`, updated `send-tiers-api.md`, updated `api-inventory.md` (`80 -> 83` endpoints), updated all 7 `AGENT/project-context/*` files, authored `IMPLEMENTATION_REPORT.md` & `AGENT/PR/send-emails.md` | Keep backend/API/testing/architecture docs and Pre-PR handoff synchronized with implementation | `AGENT/api/testing/*`, `AGENT/project-context/*`, `AGENT/features/send-emails/IMPLEMENTATION_REPORT.md`, `AGENT/PR/send-emails.md` | Implemented | Cross-checked directly against source, schemas, and observed command outputs |
| **Reverted / Abandoned** | No code reverted; replaced Stage 2 local Windows `testPathIgnorePatterns` `<rootDir>/tests/integration/send/` path matcher with OS-agnostic `tests[/\\]integration[/\\]send[/\\]` regex; superseded `PQ-2` unbounded `removeOnFail: false` with `{ age: 32 * 24 * 3600 }` per `Q-REV7-2` | Fix Windows Jest path/parenthesis matching bug and prevent unbounded failed-job growth in Redis | `jest.config.ts`, `email.service.ts`, `queues.ts` | Implemented | Verified via `npm run test:integration` & `send.jobs.test.ts` / `email.service.test.ts` |

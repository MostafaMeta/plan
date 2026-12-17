# Implementation Report — Abuse & Fraud Reports (`abuse_reports`)

**Feature Folder:** `AGENT/features/abuse-reports/`  
**Branch:** `feat/abuse-fraud-reports` (branched from `origin/main` `7c86895b330986a8a83b7f5c12ed4db645ea6526`)  
**Stage:** Stage 2 Complete — Awaiting User Review / Pre-PR Verification Gate / Stage 3 Approval  
**PR Description:** `AGENT/PR/abuse-reports.md`  
**API Contract Doc:** `AGENT/api/testing/abuse-reports-api.md`

---

## 1. Feature Overview
Implemented the unified Abuse & Fraud Reports queue (`abuse_reports` in `src/modules/platform/abuse/`), all 5 report intakes (`fbl_complaint`, authenticated recipient HTTP `recipient_report`, `fraud_signup` auto-detection, `payment_abuse` auto-detection, and `staff` creation), staff Admin Queue and separate `/dismiss` and `/act` (`action: "block"`) decision endpoints, post-commit outbox event handlers across `identity` (§25 account blocking + `FR-ADM-04` team alert), `personal` (`FR-PER-20` automatic `spam_suspended_at` and dismiss-unsuspension), and `mail` (composed MailServer outbound-sending suspension, hourly drift reconciler, and webmail pre-send `403 PERSONAL_SPAM_SUSPENDED`), 90-day retention cleanup strictly for tenant-less `fraud_signup` reports, and 5-year Tenant Final Purge cleanup for tenant-associated reports.

## 2. Requirements Coverage
- **BRD §16 & Screen 11.11:** Unified cursor-paginated Admin Queue (`GET /admin/v1/abuse-reports`, `GET /admin/v1/abuse-reports/:id`, `POST /admin/v1/abuse-reports`, `/dismiss`, `/act`), clearly distinguishing tenant-less reports (`hasTenant: false`, `tenant: null`).
- **Send FBL complaint (`OQ-1A`):** Wired atomically inside `DeliveryResultService.applyInTransaction` after Step 3 `UNIQUE(message_id, dedupe_key)` (`src/modules/send/events/event.service.ts`, `event.repository.ts`).
- **Recipient report (`OQ-2B`, `OQ-2b`, `OQ-2c`):** `POST /api/v1/mail/messages/:id/report` with deterministic middleware ordering (`requireAuth` → `requireStatus("read-only")` → `requireRole("mail.own")` → `rateLimitByUser(15m, 10)` → `validate`), strict trusted-MTA `senderProvenance.authenticatedMailReal === true` + valid UUID `senderTenantId` (zero `message.from` fallback), DB-enforced dedupe per `(mailboxId, messageId)`, and uniform `202 Accepted { accepted: true }`.
- **Fraud signup auto-detection (`OQ-3B`, `OQ-3b`):** Nullable `abuse_reports.tenant_id` + keyed HMAC-SHA256 `ip_hash`, counting ONLY the 4 `blocked_*` results (`blocked_ip_limit`, `blocked_captcha`, `blocked_cap`, `blocked_duplicate`; `failed_otp` excluded) across both `PrismaSignupGuardRepository.recordAttempt` and `PrismaAuthRepository.recordSignupAttempt` (threshold `5` in `60` min).
- **Payment abuse auto-detection (`OQ-4A`):** Prepared safe 3-step additive `payments.created_at` backfill migration + index `(tenant_id, status, created_at)`, wired `evaluatePaymentAbuseInTx` in `src/modules/billing/kashier-webhooks/kashier-webhook.jobs.ts` (threshold `5` failed payments in `60` min).
- **FR-PER-20 & `OQ-5B`:** Personal tenant reaching `3` open spam reports sets `personal_accounts.spam_suspended_at` once and emits `personal.spam_suspension_changed(suspended: true)` → `mail` pushes composed `{ incoming: "accept", sending: "off" }` without changing `tenants.status`; webmail `sendMessage` returns `403 PERSONAL_SPAM_SUSPENDED` before daily quota reservation; dismissing clears `spam_suspended_at` ONLY when `0` open spam reports remain and never overrides independent tenant restrictions (`restricted`, `suspended`, `blocked`, `cancelled`, `deleted`). Converted `business` tenants are exempt.
- **§5.2 Staff RBAC (`OQ-6B`):** `abuse.read` (`super_admin`, `deliverability`, `support`), `abuse.report` (`super_admin`, `deliverability`, `support`), `abuse.manage` (`super_admin`, `deliverability`); `finance` and `sales` denied (`403`).
- **§25, `FR-ADM-02`, `BR-21`, `FR-ADM-04`:** Atomic `audit_log` writes (`tenant_id = NULL` supported for unassociated dismissals); `act(block)` triggers `identity`'s `changeStatus(..., to: "blocked")` → `403 ACCOUNT_BLOCKED` ("contact support") and existing `account_blocked` team alert.
- **`OQ-9` 90-Day Retention & 5-Year Final Purge:** `runTenantlessFraudSignupAbuseRetention` wired into `daily-retention-cleanup` strictly for `source = 'auto_detection' AND kind = 'fraud_signup' AND tenant_id IS NULL AND created_at <= now - 90d` (open & handled identical, whole-row deletion including `ip_hash` and `details`, preserving 24-month `audit_log` and 5-year Tenant Final Purge). `purgeTenantPlatformRowsForFinalPurgeInTx` deletes tenant-associated `abuse_reports` before `DELETE FROM tenants`.
- **Untouched existing invariants:** `BR-18` permanent suppressions and `FR-DLV-02` Send auto-pause health windows were left untouched.

## 3. Files Created / Modified
- **Created:**
  - `prisma/migrations/20261223120000_abuse_reports/migration.sql` — creates `abuse_reports` (approved `OQ-7b` DDL) + 3-step `payments.created_at` backfill & index.
  - `src/modules/platform/abuse/abuse.types.ts` — standalone union types, DTOs, settings constants.
  - `src/modules/platform/abuse/abuse.schemas.ts` — `.strict()` Zod schemas for Admin Queue & decisions.
  - `src/modules/platform/abuse/abuse.repository.ts` — parameterized `Prisma.sql` CRUD, `FOR UPDATE` locking, composite cursor, `P2002`/`1062` constraint discrimination, and 90-day batch deletion.
  - `src/modules/platform/abuse/abuse.service.ts` — intake primitives (`recordAbuseReport`, `recordAbuseReportInTx`, `countOpenAbuseReports`, `hashAbuseIp`) and DI-injected `AbuseAdminService`.
  - `src/modules/platform/abuse/abuse.controller.ts` & `abuse.routes.ts` — Express admin routes mounted directly in `src/apps/api.ts`.
  - `src/modules/platform/abuse/{abuse.service,abuse.routes,abuse.intakes}.test.ts` — service, RBAC/route, concurrency, and Send/Signup/Billing intake Jest tests.
  - `src/modules/mail/messages/message.report.test.ts` — recipient report provenance, anti-leakage, rate-limit quota, and pre-quota `403 PERSONAL_SPAM_SUSPENDED` Jest tests.
  - `src/modules/mail/mail.abuse-suspension.test.ts` — MailServer state composition, event listener, and drift reconciler Jest tests.
  - `AGENT/api/testing/abuse-reports-api.md`, `AGENT/PR/abuse-reports.md`, `AGENT/features/abuse-reports/IMPLEMENTATION_REPORT.md`.
- **Modified:**
  - `prisma/schema/{platform,identity,billing}.prisma`, `prisma/README.md`, `prisma/seed/platform.seed.ts`
  - `src/core/events/events.ts`, `src/core/auth/permissions.ts`, `src/core/errors/{error-codes,messages.en,messages.ar}.ts`
  - `src/modules/platform/{index,platform.jobs,platform.jobs.test,final-purge.repository}.ts`, `src/modules/platform/settings/setting.schemas.ts`
  - `src/modules/identity/{identity.public,identity.events,identity.events.test,index}.ts`, `src/modules/identity/auth/{signup-guard.repository,auth.repository}.ts`
  - `src/modules/personal/{index,personal.events,personal.events.test}.ts`, `src/modules/personal/accounts/{account.repository,account.service}.ts`
  - `src/integrations/mail-server/{mail-server.interface,fake.mail-server,index}.ts`
  - `src/modules/mail/{mail.jobs,mail.events}.ts`, `src/modules/mail/messages/{index,message.schemas,message.service,message.controller,message.routes}.ts`
  - `src/modules/send/events/{event.repository,event.service}.ts`
  - `src/modules/billing/kashier-webhooks/kashier-webhook.jobs.ts`
  - `src/apps/{api,worker,wire-personal-deps,wire-retention-deps.final-purge.test}.ts`
  - `docs/postman/Mail-Real all team.postman.json` (`470 -> 476` requests, valid JSON)
  - `AGENT/features/abuse-reports/HANDOFF.md` and `AGENT/project-context/` (`MODULE_DEPENDENCIES.md`, `BACKGROUND_JOBS_AND_EVENTS.md`, `API_ARCHITECTURE.md`, `DATABASE_ARCHITECTURE.md`).

## 4. Architecture
- Preserves modular-monolith dependency direction (`Architecture §5`): `send`, `mail`, `billing`, `identity`, and `personal` call downward into `platform/index.ts`; `platform` imports zero higher modules.
- Upward reactions use transactional outbox events (`platform.abuse_report_*`, `personal.spam_suspension_changed`) delivered post-commit in `src/apps/worker.ts` via `subscribeCritical`.
- Composition roots inject cross-module readers/writers (`src/apps/api.ts` injects `recordAudit`, `findTenantNamesByIds`, `findTenantBasicInfoById`, `findStaffSummariesByIds` into `createAdminAbuseRoutes`; `src/apps/wire-personal-deps.ts` injects `isPersonalSpamSuspended` and `listSpamSuspendedPersonalTenantIdsPage` into `mail`).
- Verified `0` circular dependencies across `1,128` files (`npm run check:circular`).

## 5. Database Changes (Prepared Source Only — NOT Applied)
- **Prepared Prisma schemas:** `platform.prisma` (`AbuseReport`, 3 enums), `identity.prisma` (back-relations), `billing.prisma` (`Payment.createdAt` + index).
- **Prepared SQL migration:** `prisma/migrations/20261223120000_abuse_reports/migration.sql` (exact approved `OQ-7b` 12 stored + 1 `VIRTUAL` `open_auto_key` column, 2 `RESTRICT` FKs, 3 CHECK constraints, 10 total index entries = `1` PK + `9` secondary [`2` unique, `7` non-unique]; plus 3-step `payments.created_at` backfill).
- **Prepared seed source:** `prisma/seed/platform.seed.ts` (5 `abuse.*` settings, create-if-missing).
- **Executed DB / Prisma Client operations:** **None** (prohibited in Stage 2).

## 6. Endpoints
- Added 5 Admin routes under `/admin/v1/abuse-reports*` and 1 Customer Recipient route at `POST /api/v1/mail/messages/:id/report`.
- Full contracts documented in `AGENT/api/testing/abuse-reports-api.md` and `AGENT/PR/abuse-reports.md`, and added to `docs/postman/Mail-Real all team.postman.json` (`470 -> 476` requests, verified via `JSON.parse`).

## 7. Code Reuse
Reused `changeStatus`, `handleTenantStatusChangedForTeamAlert`, `requireStaff`/`requireStaffCan`, `requireAuth`/`requireStatus`/`requireRole`, `rateLimitByUser`, `validate`, `recordAudit`, `findTenantNamesByIds`, `findTenantBasicInfoById`, `outbox.add`, `eventBus.subscribeCritical`, `withPlatformSystemLock`, `enqueueCoalescedSyncJob`, `findOwnMailboxForWebmail`, `buildMailServerAddress`, and `daily-retention-cleanup`.

## 8. Security and Concurrency
- Tenant isolation enforced on every route (`401`/`403` for customer tokens on admin routes; own-mailbox scoping + strict trusted-MTA provenance + uniform `202` on recipient reports).
- Concurrency protected by `SELECT ... FOR UPDATE` + conditional `UPDATE ... WHERE status = 'open'` on `abuse_reports`, `SELECT ... FOR UPDATE` on `personal_accounts`, `VIRTUAL` `open_auto_key` `UNIQUE` index (`abuse_reports_open_auto_uq`), `dedupe_key` `UNIQUE` index (`abuse_reports_dedupe_key_uq`), Send Step 3 `UNIQUE(message_id, dedupe_key)`, and `withPlatformSystemLock` single-runner retention locking. Zero `L1–L8` lock-order conflicts.

## 9. Testing Results
- **Executed & Passed:**
  - `npx prisma validate` — **PASSED**
  - `npm run check:circular` — **PASSED** (`0` cycles across `1,128` files)
  - `npm run typecheck` — **PASSED** (`0` errors)
  - `npm run lint` — **PASSED** (`0` errors, 12 pre-existing warnings in `tools/`)
  - `npm run build` — **PASSED** (`exit 0`)
  - New & updated suites (`abuse.service`, `abuse.routes`, `abuse.intakes`, `platform.jobs`, `message.report`, `mail.abuse-suspension`, `personal.events`, `identity.events`, `wire-retention-deps.final-purge`): **9 passed / 9 total (71/71 tests)**
  - Affected regression suites (`permissions`, `setting.schemas`, `signup-guard.repository`, `signup-guard.service`, `event.service`, `event.worker`, `kashier-webhook.jobs`, `message.service`, `message.routes`): **9 passed / 9 total (378/378 tests)**
  - MailServer & auth regression suites (`src/integrations/mail-server/` + `auth.service.test.ts`): **7 passed / 7 total (133/133 tests)**
  - Postman `JSON.parse` validation: **PASSED** (`470 -> 476` requests)
- **Not Executed / Blocked (Prohibited in Stage 2):**
  - `npx prisma migrate deploy`, `npx prisma generate`, `npm run db:seed`, `npm run test:integration:real`, and Stage 4 live HTTP E2E.
  - **Unverified behavior until Pre-PR Gate:** Live MySQL 8 DDL execution of `VIRTUAL` `open_auto_key` with `RESTRICT` FK, CHECK constraints, concurrent MySQL `1062` collision, `payments.created_at` 3-step backfill on real rows, and real Redis-backed rate limiting / BullMQ retries.

## 10. Pre-PR Verification Gate
- **Status:** Not yet requested or executed.
- **Recommended Pre-PR Gate checks (requiring separate user approval with exact local non-production MySQL/Redis target):** `npx prisma migrate deploy`, `npx prisma generate`, `npm run db:seed`, and targeted real MySQL/Redis integration verification of the new DDL, constraints, generated column dedupe, and backfill.

## 11. Unresolved Issues
- **External Production Release Blocker (`[REAL-MS]`):** `MAIL_SERVER_PROVIDER="real"` is not implemented yet (`src/integrations/mail-server/index.ts`); production recipient-report attribution depends on the future real MTA adapter supplying trusted `senderProvenance.senderTenantId`.
- **Operational Assumption (`OQ-9.6`):** No HMAC key rotation is planned; any future key rotation requires a separate decision and migration plan.

## 12. Final Status
Stage 2 implementation, offline checks, mocked Jest suites (`25` suites / `582` tests executed, `100%` passing), Postman update, and Stage 2 documentation are **complete**. Stopped cleanly before any DB/Prisma command, `git commit`, or `git push`.

---

## Mandatory History Sections

### Questions & Answers
| ID | Question Raised | Confirmed Answer / Status | Impact |
|---|---|---|---|
| **OQ-1** | How should Send FBL complaints be wired? | **Confirmed (Option A):** `recordAbuseReportInTx(tx, ...)` inside `DeliveryResultService.applyInTransaction`. | Atomic with `send_events` and protected by Step 3 `UNIQUE(message_id, dedupe_key)`. |
| **OQ-2** | Should `recipient_report` be platform-function-only or HTTP API? | **Confirmed (Option B):** Authenticated recipient HTTP endpoint `POST /api/v1/mail/messages/:id/report`. | Added route, validation, rate limit, anti-leakage `202`, and DB dedupe. |
| **OQ-2b** | How is sender tenant safely attributed for recipient reports? | **Confirmed (Option A, Clarified):** Optional MTA-stamped `senderProvenance` (`authenticatedMailReal: true` + valid UUID `senderTenantId`); **zero `message.from` fallback**. | Extended `MailMessage`, `SendWebmailMessageInput`, and `FakeMailServer`; documented `[REAL-MS]` release blocker. |
| **OQ-2c** | Rate limit, self-report behavior, and Webmail branch order? | **Confirmed:** `10` / `15m` per user (`rateLimitByUser`), silent `202` for same-tenant self-reports, wait for `feat/mail-webmail-messages` merge into `origin/main`. | Verified merge on `origin/main` (`7c86895`) before branching; deterministic middleware order implemented. |
| **OQ-3** | How should `fraud_signup` handle missing tenant? | **Confirmed (Option B):** Nullable `abuse_reports.tenant_id` (`CHAR(36) NULL`) + `ip_hash`; never infer tenant from IP. | Added CHECK constraint, `hasTenant` DTO flag, `409 ABUSE_REPORT_NO_TENANT` on `act(block)`, and `audit_log.tenant_id = NULL` support. |
| **OQ-3b** | Should `failed_otp` count toward `fraud_signup`? | **Confirmed (Option A):** Exclude `failed_otp`; count ONLY the 4 `blocked_*` results. | Implemented in `BLOCKED_SIGNUP_ATTEMPT_RESULTS` across both identity signup-attempt repositories. |
| **OQ-4** | How should `payment_abuse` count rolling declines? | **Confirmed (Option A):** Add `payments.created_at` (safe 3-step backfill) + `(tenant_id, status, created_at)` index. | Prepared migration and wired `evaluatePaymentAbuseInTx` in Kashier webhook failure path. |
| **OQ-5** | Should `spam_suspended_at` stop outbound sending at runtime? | **Confirmed (Option B):** Composed MailServer outbound-sending suspension + pre-quota webmail `403 PERSONAL_SPAM_SUSPENDED`. | Implemented `resolveEffectiveMailAccountState`, coalesced sync, drift reconciler, and webmail guard. |
| **OQ-6** | Staff RBAC permission matrix? | **Confirmed (Option B):** `abuse.read` & `abuse.report` (`super_admin`, `deliverability`, `support`); `abuse.manage` (`super_admin`, `deliverability`); `finance`/`sales` denied. | Added to `src/core/auth/permissions.ts` and route guards. |
| **OQ-7 (Act)** | Single decision route vs separate `/dismiss` and `/act`? | **Confirmed (Act Option A):** Separate `/dismiss` and `/act` (`action: "block"`). | Implemented as separate routes with distinct Zod schemas. |
| **OQ-7b (Schema)** | Extended `abuse_reports` schema, constraints & indexes? | **FINAL ARCHITECTURAL APPROVAL — CONFIRMED BY USER:** 12 stored + 1 `VIRTUAL` `open_auto_key`, 3 CHECKs, 2 `RESTRICT` FKs, 10 total index entries (`1` PK + `9` secondary: `2` unique, `7` non-unique). | Implemented verbatim in `platform.prisma`, migration SQL, and `prisma/README.md §44`. |
| **OQ-8 / OQ-8b** | Default thresholds & auto-detection deduplication? | **Confirmed:** Defaults `3`, `5/60m`, `5/60m`; Option 1 strict DB-enforced dedupe via `VIRTUAL` `open_auto_key` + `UNIQUE`. | Seeded 5 settings; implemented `open_auto_key` and `P2002`/`1062` discrimination. |
| **OQ-9** | Retention/privacy for tenant-less `fraud_signup` reports, `ip_hash`, `details`, `audit_log`, HMAC rotation? | **FINAL POLICY DECISION — CONFIRMED BY USER (`OQ-9.1`–`OQ-9.6`):** 90 days from `created_at` strictly for tenant-less `fraud_signup` (open & handled identical, whole-row delete with `ip_hash`/`details`), 24-month `audit_log` preserved, 5-year tenant purge preserved, no HMAC key rotation planned. | Implemented `runTenantlessFraudSignupAbuseRetention` in `platform.jobs.ts` and hooked into `daily-retention-cleanup`. |

### Problems Encountered & Resolutions
1. **Sync `FakeMailServer.getAccountState` test helper conflict**
   - *Discovered:* Stage 2 inspection of `src/integrations/mail-server/fake.mail-server.ts` (L1626).
   - *Root Cause:* Existing tests call `fakeMailServer.getAccountState(tenantId)` synchronously; converting it to `async` would break existing suites.
   - *Resolution:* Preserved synchronous `FakeMailServer.getAccountState` untouched and added optional async `readAccountState?(tenantId)` on `MailServer`, `FakeMailServer`, and `src/integrations/mail-server/index.ts`.
   - *Affected Files:* `src/integrations/mail-server/{mail-server.interface,fake.mail-server,index}.ts`, `src/modules/mail/mail.jobs.ts`.
   - *Verification:* All 6 `src/integrations/mail-server/*.test.ts` suites + `mail.abuse-suspension.test.ts` passed.
2. **Global Prisma mock returning `undefined` from `db.personalAccount.findFirst`**
   - *Discovered:* Running affected regression suites (`message.service.test.ts`, `message.routes.test.ts`).
   - *Root Cause:* `isPersonalSpamSuspended` checked `row !== null`; under Jest's global Prisma mock, unmocked `findFirst` resolves to `undefined`, causing `undefined !== null === true` and throwing `403 PERSONAL_SPAM_SUSPENDED` on unrelated webmail send tests.
   - *Resolution:* Updated `isPersonalSpamSuspended` to `Boolean(row && typeof row.tenantId === "string")`.
   - *Affected Files:* `src/modules/personal/accounts/account.repository.ts`.
   - *Verification:* Re-ran `message.service.test.ts`, `message.routes.test.ts`, and `message.report.test.ts` — 100% passed.
3. **`daily-retention-cleanup` single-runner lock timeout budget check**
   - *Discovered:* Running `src/modules/send/events/event.worker.test.ts`.
   - *Root Cause:* `RETENTION_SWEEP_LOCK_TIMEOUT_MS` was set to `10 * 60_000` (600,000 ms), whereas `event.worker.test.ts` asserts every retention lock timeout strictly exceeds the 10-minute budget (matching `identity.jobs.ts` `SWEEP_LOCK_TIMEOUT_MS = 30 * 60 * 1000`).
   - *Resolution:* Updated `RETENTION_SWEEP_LOCK_TIMEOUT_MS` to `30 * 60 * 1000`.
   - *Affected Files:* `src/modules/platform/platform.jobs.ts`.
   - *Verification:* Re-ran `event.worker.test.ts` and `platform.jobs.test.ts` — 100% passed.
4. **TypeScript `exactOptionalPropertyTypes` and `findTenantNamesByIds` return type**
   - *Discovered:* First `npm run typecheck` run.
   - *Root Cause:* `findTenantNamesByIds` returns `Map<string, { id, name, status }>` (not `Map<string, string>`), `enqueueCoalescedSyncJob` takes 3 arguments, and `exactOptionalPropertyTypes: true` requires `| undefined` on optional interface properties.
   - *Resolution:* Aligned `AbuseAdminServiceDeps`, `ListAbuseReportsOptions`, and `enqueueApplyAccountStateJob` signatures.
   - *Affected Files:* `src/modules/platform/abuse/{abuse.types,abuse.service}.ts`, `src/modules/mail/mail.jobs.ts`.
   - *Verification:* `npm run typecheck` and `npm run build` exited `0`.

### Decisions & Changes History
- **Stage 1 Rev 1 → Rev 2:** Incorporated confirmed `OQ-1`..`OQ-8` options.
- **Stage 1 Rev 2 → Rev 3:** Locked `OQ-7b` in principle, `OQ-8b` Option 1 (`VIRTUAL` `open_auto_key`), `OQ-3b` Option A (`failed_otp` excluded), `OQ-2b` Option A (`senderProvenance`), `OQ-2c` defaults & branch prerequisite, and 7-area conflict audit (including 3-step `payments.created_at` backfill and 5-year final purge).
- **Stage 1 Rev 3 → Rev 4:** Recorded `OQ-7b` final architectural approval; removed unsafe `message.from` fallback; locked deterministic recipient rate-limit middleware order; documented persistent open auto-detection semantics, atomic audit payloads (`handledAt` + prior `note`), and reconciled `10/9/2/7` index counts.
- **Stage 1 Rev 4 → Rev 5:** Recorded `OQ-9` final policy decisions (`OQ-9.1`–`OQ-9.6`) and reconciled verbatim 7 non-unique index definitions across both planning docs.
- **Stage 2:** Executed approved Rev 5 plan on new branch `feat/abuse-fraud-reports` cut from `origin/main` (`7c86895`) after verifying `feat/mail-webmail-messages` was merged.

### All Changes & Modifications History
1. **Code changes:** Added `src/modules/platform/abuse/*`, `runTenantlessFraudSignupAbuseRetention`, `findStaffSummariesByIds`, `handleAbuseReportActioned`, `handlePersonalSpamReportCreated/Dismissed`, `resolveEffectiveMailAccountState`, `reconcilePersonalSpamSuspendedMailState`, `MessageService.reportMessage`, `evaluateFraudSignupAbuseForIp`, `evaluatePaymentAbuseInTx`, Send FBL TX hook, and composition-root DI wiring. *Status:* `implemented`. *Verification:* `typecheck`, `lint`, `build`, `check:circular`, 25 Jest suites (`582/582` passed).
2. **Database-related changes:** Updated `prisma/schema/{platform,identity,billing}.prisma`, created `prisma/migrations/20261223120000_abuse_reports/migration.sql`, updated `prisma/seed/platform.seed.ts` and `prisma/README.md §44`. *Status:* `prepared not applied`. *Verification:* `npx prisma validate` passed; execution gated for Pre-PR Gate.
3. **Implementation plan changes:** `AGENT/features/abuse-reports/IMPLEMENTATION_PLAN.md` evolved Rev 1 → Rev 5 with explicit user approvals on `OQ-1`..`OQ-9`. *Status:* `implemented` (Stage 1 finalized).
4. **Documentation changes:** Created `AGENT/api/testing/abuse-reports-api.md`, `AGENT/PR/abuse-reports.md`, `AGENT/features/abuse-reports/IMPLEMENTATION_REPORT.md`; updated `AGENT/features/abuse-reports/HANDOFF.md`, `docs/postman/Mail-Real all team.postman.json` (`470 -> 476` requests), and `AGENT/project-context/` docs. *Status:* `implemented`. *Verification:* Postman `JSON.parse` passed; PR doc verified free of `IMPLEMENTATION_PLAN.md` references.
5. **Test changes:** Created 5 new test files and extended 4 existing test files covering intakes, admin queue, RBAC, concurrency, provenance, rate-limit quota, FR-PER-20 suspension/unsuspension, MailServer composition/reconciliation, 90-day retention, and 5-year final purge. *Status:* `implemented`. *Verification:* `25` Jest suites / `582` tests passed.
6. **Configuration and dependency changes:** Added 5 `abuse.*` platform settings in `setting.schemas.ts` and `platform.seed.ts`; zero new npm dependencies or env vars. *Status:* `implemented` (`seed` prepared not applied).
7. **Reverted or abandoned changes:** Removed Rev 3 `message.from` fallback during Stage 1 Rev 4 security audit (replaced with strict trusted-MTA `senderProvenance.senderTenantId`).
8. **Other modifications:** None. All 11 pre-existing stashes preserved untouched.

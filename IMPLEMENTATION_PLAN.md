# Implementation Plan — Workspace Hardening, Contract Alignment & Staging Integrations (W1–W8, W12)

**Feature Folder:** `AGENT/features/workspace-hardening-and-staging-integrations/`
**Workflow Stage:** Stage 1 — Review & Implementation Planning (Revision 2 — User Decisions Q1–Q8 Recorded & Fresh End-to-End Audit Completed; Awaiting Follow-Up Decisions `N1–N7` and Explicit Stage 1 Approval)
**Verified Repository Baseline:**
- Current local branch: `feat/review-day3-billing-catalog` (`HEAD` = `4ed5328`, clean working tree)
- Current `origin/main`: `be25471` (includes PR #123 `be/ahmed/dns-test-developer-product-gate` and PR #124 `qa/custom-domain-and-dns`, both merged after the `af3eecc` live baseline)
- Target feature branch: *To be created from fetched `origin/main` using the exact branch name provided by the user upon explicit Stage 1 approval.*

---

## 1. Scope, Requirements, and Acceptance Criteria

### 1.1 Business & Technical Scope (Aligned with Confirmed Decisions Q1–Q8)
Remediate confirmed security, authorization, seat-quota, domain-verification, API-envelope, validation, starter seed-data, and staging-config issues surfaced during Workspace live HTTP testing (`240/240` baseline on `main @ af3eecc` + account-switch and self-disable probes), aligned with `origin/main @ be25471` and bounded strictly by user decisions `Q1–Q8`:

| ID | Priority | Approved Scope | Target Routes / Modules |
|---|---|---|---|
| **W1** | P1 | Prevent admin/owner self-disable (`actor.userId === targetId` → `403 FORBIDDEN` with `details.reasonCode = "SELF_STATUS_CHANGE_FORBIDDEN"`) | `PATCH /api/v1/users/:id/status` (`src/modules/identity/users/`) |
| **W2** | P1 | Explicit account-linking table + migration (`Q1.1`), `GET /api/v1/me/accounts` and `POST /api/v1/auth/switch-account` enforcing 2FA/`!FORCED_RESET!` parity (`Q1.2`), revoking old session & rotating cookies cleanly (`Q1.4`), returning `{ role, product, companyKind, redirectTo }` (`Q1.3`) | `prisma/schema/identity.prisma`, hand-written migration, `src/modules/identity/me/`, `src/modules/identity/auth/` *(blocked on `N1` & `N2` spec confirmation)* |
| **W3** | P2 | Accurate seat counting excluding expired invitations (`expiresAt <= now`) under `mailboxes.max` (`Q2` Option 2A; no `users.max`); reject `deleted → active` and `invited → active` via `/status` with `409`; enrich `403 PLAN_USER_LIMIT_REACHED` with `details: { key: "mailboxes.max", limit, current, invited }`; close expired-invite resend bypass (`N3`) | `PATCH /api/v1/users/:id/status`, `POST /api/v1/invitations`, `POST /api/v1/invitations/:userId/resend`, `src/modules/billing/entitlements/` |
| **W4** | P2 | Keep DNS verification worker-driven (`Q3` Option 3A); distinguish queued retry (`200`) vs never-checked/pending state vs checked missing/wrong records (`409 DNS_RECORDS_MISSING` only when records were actually checked by worker); fix existing claim-redaction leak (`domain.service.ts:661`) | `POST /api/v1/domains/:id/verify` (`src/modules/domains/`) *(exact error code/record filter pending `N4`)* |
| **W5** | P3 | Non-breaking top-level `items` + `nextCursor` on `GET /api/v1/audit` (keeping `data: { items, nextCursor }`); align `POST /api/v1/support/tickets` to `201 { success: true, data: { ticket, messages: [initialMessage] } }` (`Q4` Option 4A, backed by verified code); update Postman & contract tests; **no OpenAPI file created** | `GET /api/v1/audit`, `POST /api/v1/support/tickets` *(rollout compatibility confirmed in `N5`)* |
| **W6** | P3 | Machine-readable `details.reasonCode` parity alongside localized `reason` across user status/role, ownership transfers, and billing guards (`Q5`); preserve existing authorization rules (no new restrictions); exempt `reasonCode` from `errorHandler` prose translation; prove `reasonCode` identical across `ar`/`en` while message text differs | `src/core/http/error-handler.ts`, `src/core/auth/require-role.ts`, `PATCH /users/:id/{status,role}`, `POST /tenants/ownership-transfers`, `GET /billing/*` |
| **W7** | P3 | Strict `z.number().int().positive().max(Number.MAX_SAFE_INTEGER)` + `.strict()` across **all** mailbox quota endpoints (`POST`, `PATCH`, `PUT` — `Q6.1`); consistent strict validation on `drive-limits` (and shared storage query schemas), idempotent `204` on `DELETE`, additive `hasOverride: boolean`, invalid queries → `422`, and documented **effective limit vs override** (`null` meaning unchanged — `Q6.2`) | `POST /api/v1/mail/mailboxes`, `PATCH /api/v1/mail/mailboxes/:id`, `PUT /api/v1/mail/mailboxes/quotas`, `GET/PUT/DELETE /api/v1/storage/drive-limits*`, `GET /api/v1/storage/drive/largest-files` |
| **W8** | P3 | Starter-scope published bilingual (`ar` + `en`) KB articles and active announcement(s) in **platform seed** (`prisma/seed/platform.seed.ts`, create-if-missing `update: {}`, `Q7.1` & `Q7.2`) — sufficient to test list, detail, both locales, and announcements without expanding beyond Starter scope | `prisma/seed/platform.seed.ts`, `prisma/seed/platform.seed.test.ts` |
| **W12** | P2 | **In-PR scope (`Q8` Option 8A, Stalwart deferred):** `.env.example` / `DNS_RESOLVER` hygiene, fail-closed `MEDIA_SERVER_PROVIDER=real` bug fix, staging configuration runbook for already-implemented adapters (`PublicDnsResolver`, `KashierGateway`, `s3Storage`, `whySmsSender`, `worker`), and offline Jest coverage across all 16 Audit §9 endpoints. **Explicitly Deferred (NOT in this PR):** Stalwart email/MTA adapter (NO `nodemailer`, NO SMTP adapter, NO Stalwart HTTP API), Egypt SFU/TURN `MediaServer`, `MessagingAppSender`, Kashier `chargeSavedCard`/sandbox field verification, and separately approved Stage 4 live Staging E2E | `src/config/env.ts`, `.env.example`, `src/integrations/media-server/index.ts`, Audit §9 test suites |

### 1.2 Acceptance Criteria (Reconciled with Q1–Q8 — Zero Internal Contradictions)
1. **W1 & W3:** Admin/owner self-disable probe returns `403 FORBIDDEN` with `details.reasonCode = "SELF_STATUS_CHANGE_FORBIDDEN"` (identical across `ar` and `en`); owners and admins can never lock themselves out via status change; `deleted → active` and `invited → active` on `PATCH /users/:id/status` fail with `409`; disabled members reactivate cleanly within accurate `mailboxes.max` quotas (expired invitations excluded, resend bypass closed); `403 PLAN_USER_LIMIT_REACHED` includes `{ key: "mailboxes.max", limit, current, invited }`.
2. **W2:** Explicit account-linking migration/schema is prepared (`Q1.1`), `GET /api/v1/me/accounts` and `POST /api/v1/auth/switch-account` list/switch linked accounts cleanly, enforce 2FA/`!FORCED_RESET!` parity (`Q1.2`), revoke the prior session and rotate HttpOnly cookies without stale cookies (`Q1.4`), and return `{ role, product, companyKind, redirectTo }` (`Q1.3`). *(Exact link-creation and 2FA-step contract finalized via `N1` & `N2`.)*
3. **W4, W5, W6, W7:** `POST /api/v1/domains/:id/verify` clearly distinguishes queued retry (`200`), pending/never-checked domains, and worker-verified missing/wrong records (`409 DNS_RECORDS_MISSING` with claim-redacted `details.records`); `GET /api/v1/audit` returns both `data.{items,nextCursor}` and top-level `{items,nextCursor}`; `POST /api/v1/support/tickets` returns `201 { success: true, data: { ticket, messages: [initialMessage] } }` matching `GET /:id`; `details.reasonCode` is byte-for-byte identical across `ar` and `en` while `message`/`details.reason` are localized; `POST`/`PATCH`/`PUT` mailbox quota endpoints strictly reject strings, `"0"`, floats, unsafe integers, and unknown keys with `422`; `drive-limits` preserves `204` on `DELETE` and `limitBytes: null` semantics, adds non-breaking `hasOverride`, and rejects invalid queries with `422`.
4. **W8:** Starter bilingual (`ar` + `en`) KB articles and active announcement(s) are prepared in `prisma/seed/platform.seed.ts` (create-if-missing `update: {}`, CHECK-compliant) and proven by Jest seed tests (execution of `npm run db:seed` gated to separately approved Pre-PR Verification Gate / Stage 4).
5. **W12 (Reconciled with Q8):** Env/wiring fixes (`DNS_RESOLVER`, fail-closed `MEDIA_SERVER_PROVIDER=real`) and offline regression tests covering all 16 Audit §9 endpoints pass in Stage 2 (`npx prisma validate`, `npm run check:circular`, `npm run typecheck`, `npm run lint`, `npm run build`, Jest). **No `nodemailer`, SMTP adapter, or Stalwart HTTP API is introduced in this PR.** Real mail delivery (`emailSent=true` via Stalwart), real SFU media tokens, and live Staging E2E are explicitly tracked as deferred external/Stage 4 work items — not claimed as completed by this PR.

---

## 2. Review Findings and Relevant BRD / Schema Lesson References

### 2.1 BRD, Auth Proposal & Schema Lesson References
- **BRD `BR-01` (Single Owner & Immutability):** Every tenant has exactly one `owner` (`users.owner_tenant_id` STORED generated column + `UNIQUE`); owner cannot be disabled or demoted via `/users/:id/{role,status}` — only via `ownership_transfers`.
- **BRD `BR-03` & `BR-12` (Seat Quotas & Billing):** Trial allows 2 users (`trial.entitlements["mailboxes.max"] = "2"`). Disabled/deleted users are not billed next cycle (`BR-12`); `mailboxes.max` is the canonical seat entitlement key (`users.max` does not exist anywhere in `prisma/seed/` or `src/modules/billing/entitlements/`).
- **BRD `BR-21` (Audit Logging):** All role, status, security, storage, domain, and billing mutations write `audit_log` rows with explicit `tenantId` and actor.
- **BRD `BR-26` (Egyptian Data Residency):** Stalwart mail server/MTA, SFU/TURN media server, SMS (`WhySMS`), object storage (Ceph/MinIO), and operational messaging must remain inside Egypt; foreign managed SaaS providers are prohibited.
- **BRD §6.1 (`FR-DOM-02`, `FR-DOM-03`, `FR-DOM-07`):** DNS records expose per-record status (`ok`/`missing`/`wrong`) and localized reasons; claiming an already-verified domain (`ownershipProofRequired: true`) must expose ONLY `TXT_VERIFY` until ownership is proven.
- **BRD §7 (`FR-STO-01`, `FR-STO-05`) & Schema Lessons `drive_user_limits`:** Optional per-user drive limit (`limit_bytes > 0` CHECK); absence of a row (`limitBytes: null`) means no personal override (shared tenant Drive pool applies).
- **BRD §15, §16, §34 (`L-11`) & Schema Lessons `kb_articles` / `announcements`:** Bilingual (`ar` + `en`) KB articles (`slug` globally `UNIQUE` → distinct `*-ar`/`*-en` slugs) and announcements (`id` PK only → deterministic UUIDs for create-if-missing `upsert`), both with non-empty `CHECK` constraints and `deleted_at`.
- **BRD §25, §26 & `FR-VWR-05`:** Role permission matrix (`PERMISSIONS_MATRIX`), tenant status access levels, and Viewer isolation (`users_account_tenant_role_chk`: Viewers have `tenant_id = NULL`, `role = NULL`, `phone = NULL`).

### 2.2 Concrete Codebase Evidence Verified During Fresh Stage 1 Audit
1. **W1 Root Cause (`src/modules/identity/users/user.service.ts:167, 187`):**
   - Line 187: `if (user.role === "admin" && userId !== ctx.actor.userId)` explicitly permits admin self-disable.
   - Line 167: `findRawUser` executes outside `db.$transaction` with no `L5 users FOR UPDATE` lock, and line 203 (`newStatus === "active" && user.status !== "active"`) does not reject `deleted` or `invited` users.
2. **W3 / Q2 Critical Seat-Bypass & Drift Findings:**
   - `user.repository.ts:304-315` and `invitation.repository.ts:256-267` count `status IN ("invited", "active")` without filtering `user_invitations.expires_at > now`, leaking seats from expired invitations.
   - **NEW VULNERABILITY FOUND (`src/modules/identity/invitations/invitation.service.ts:697-739`):** `resendInvitation` extends `expiresAt` on an expired invitation **without** `L0 tenants FOR UPDATE` and **without** calling `assertBelowLimit(tx, tenantId, "mailboxes.max", ...)`. Coupled with `Q2` Option 2A (excluding expired invitations from seat count), an admin could bypass `mailboxes.max` by letting an invite expire, reactivating a disabled user, resending the expired invite, and having it accepted (since `acceptInvitation` also does not check `mailboxes.max`).
   - **EXISTING DISCREPANCY FOUND (`src/modules/mail/mailboxes/mailbox.service.ts:622-631`):** `POST /api/v1/mail/mailboxes` creates an invited employee user + mailbox, yet calls `assertBelowLimit` using `countActiveUserMailboxes(tenantId)` (mailboxes only, excluding non-mailbox users and pending invitations) under `L1 → L2` (not `L0 tenants`).
   - `entitlement.service.ts:415-426`: `assertBelowLimit` currently sends only `{ key, limit }` on `PLAN_USER_LIMIT_REACHED`.
3. **W4 / Q3 Stored-State & Redaction Leak Findings:**
   - `domain.service.ts:269-286`: Newly created domains start at `status: "pending"`, `lastCheckedAt: null`, and **every `domain_dns_records` row is initialized with `status: "missing"` and `checkedAt: null`** before the worker has ever queried DNS!
   - `dns-check.service.ts:353-358, 478`: The worker populates `domain.lastCheckedAt` and each record's `checkedAt` ONLY after actual DNS resolution runs.
   - **EXISTING REDACTION LEAK FOUND (`domain.service.ts:661`):** `verifyDomain` hardcodes `this.mapToDto(updated, false, ctx.locale)` and never calls `findVerifiedByName` (unlike `getDomain` at `domain.service.ts:592-597`), leaking non-`TXT_VERIFY` records if a failed claim is retried.
   - `domain.service.ts:617-625`: Currently returns bare `409 CONFLICT` with empty `details` on `verified`, `pending`, `verifying`, and `degraded`.
   - `src/core/errors/messages.en.ts:514`: Existing `DOMAIN_ALREADY_VERIFIED` says `"This domain is already verified by another account."` — unsuitable for a tenant's own already-verified domain.
4. **W5 / Q4 Support Ticket Initial-Message Evidence (`src/modules/platform/support/`):**
   - `support.service.ts:125-140`: `SupportTicketService.create()` **ALWAYS** calls `this.repo.createMessage(tx, { ticketId: ticket.id, authorUserId: userId, body: input.body, isInternalNote: false })` inside the same transaction and discards its return value.
   - `support.repository.ts:31-35, 195-209`: `createMessage()` ALREADY selects and returns strictly `CustomerTicketMessageRow = { id, body, createdAt }` — exact structural match to `listCustomerMessages()` used by `GET /api/v1/support/tickets/:id`, with zero internal/staff field exposure.
   - `support.controller.ts:25`: Raw English `reason: "Context is required"` in `requireCtx`.
5. **W6 / Q5 Error Handler & Guard Findings:**
   - `src/core/http/error-handler.ts:21-52`: `localizeDetailValues()` recursively replaces any string value in `details` matching an `ERROR_CODES` key with localized prose. Without explicitly exempting `"reasonCode"`, `details.reasonCode` would be overwritten with translated sentences!
   - `src/core/auth/require-role.ts:28-48`: Permission-action path throws `403 FORBIDDEN { action, userRole }`; role-list path throws `403 INSUFFICIENT_ROLE { allowedRoles, userRole }`.
   - `ownership-transfer.routes.ts:25` uses `requireRole("owner")` (`INSUFFICIENT_ROLE`), shadowing `ownership-transfer.service.ts:94` (`FORBIDDEN { reason: "OWNER_REQUIRED" }`).
   - Billing controllers (`invoice`, `payment`, `subscription`, `wallet`) and `drive-limits.controller.ts:14` throw raw unlocalized English `reason` strings for missing tenant context (`profile.controller.ts` uses `"TENANT_REQUIRED"`).
6. **W7 / Q6 Cross-Endpoint Quota & Storage Validation Findings:**
   - `mailbox.schemas.ts:13-19`: `quotaBytesInputSchema` accepts `z.string().regex(/^\d+$/)` — **`"0"` bypasses `.positive()`** and converts to `0n`! Lacks `.max(Number.MAX_SAFE_INTEGER)` and `.strict()` on `createMailboxSchema`, `createSharedMailboxSchema`, `updateMailboxQuotaSchema`, and `bulkUpdateQuotasSchema`. `"INVALID_QUOTA"` is not registered in `ERROR_CODES`.
   - **NEW BUG FOUND (`mailbox.schemas.ts:125-135` & `mailbox.service.ts:1285-1322`):** `PUT /api/v1/mail/mailboxes/quotas` (`bulkUpdateQuotasSchema`) does NOT reject duplicate `mailboxId` entries in `items[]`. Duplicate IDs double-add `quotaBytes` into `targetNewQuotaSum` while `targetMap.values()` subtracts `targetOldQuotaSum` once, corrupting the pool-capacity check and issuing redundant updates!
   - `mailbox.service.ts:1232`: `updateQuota` omits explicit `tenantId` in `auditService.record` (relies on `ctx.actor.tenantId`).
   - `invitation.schemas.ts:71-77`: `mailQuotaGb` is strict `z.number().int().positive().nullable().optional().default(null)` with `.strict()`, but lacks an upper `.max(...)` bound against BigInt byte multiplication overflow.
   - `drive-limits.schemas.ts:3-11, 26-29, 56-71`: Shared `pageLimit` silently falls back to `25` on invalid `limit` values across BOTH `GET /api/v1/storage/drive-limits` AND `GET /api/v1/storage/drive/largest-files`, and neither query schema is `.strict()`.
   - `pool.schemas.ts:3-14`: `GET /api/v1/storage/pools/history` has the exact same silent fallback on invalid `days` (defaults to `30`) and lacks `.strict()`.
7. **W8 / Q7 Platform Seed Impact Findings:**
   - `prisma/seed/platform.seed.ts` runs in **all environments** (including production) with `upsert(..., update: {})`.
   - `prisma/seed/platform.seed.test.ts:15-26`: `createFakePrisma()` currently mocks only `platformSetting`, `notificationTemplate`, and `featureFlag` — must be extended with `kbArticle` and `announcement` mocks + dedicated Starter-seed assertions.
   - `prisma/seed/seed.test.ts` does not call `seedPlatform`.
8. **W12 / Q8 Integration & Boot Blocker Audit:**
   - `DNS_RESOLVER=public` (`PublicDnsResolver`), `PAYMENT_PROVIDER=kashier` (`KashierGateway`, except `chargeSavedCard` and `// UNVERIFIED` sandbox fields), `STORAGE_PROVIDER=real` (`s3Storage`), `SMS_PROVIDER=real` (`whySmsSender`), and all 11 BullMQ queues (`src/apps/worker.ts`) are already implemented in code.
   - `MEDIA_SERVER_PROVIDER=real` has a silent fallback bug at `src/integrations/media-server/index.ts:12` returning `FakeMediaServer`.
   - `EMAIL_PROVIDER` (`src/integrations/email/index.ts:5` hardcoded to `logEmailSender`), `MAIL_SERVER_PROVIDER=real` (28-method Stalwart adapter), `MEDIA_SERVER_PROVIDER=real` (real Egypt SFU/TURN), and `MESSAGING_APP_PROVIDER=real` are unimplemented and explicitly deferred per `Q8`.

---

## 3. Confirmed Decisions (Q1–Q8), Fresh Review Findings, and Open Issues (`N1–N9`)

### 3.1 Final User Decisions Recorded (Q1–Q8 — Preserved Verbatim, Never Reinterpreted)

| Question | Recorded Final Decision | Plan Impact |
|---|---|---|
| **Q1.1** | **Second choice:** Introduce a **new explicit account-linking table + migration** (NOT implicit verified-phone linking). | Adds Prisma model + hand-written MySQL migration + Pre-PR Gate requirement (`N1` defines exact schema & link lifecycle before Stage 2). |
| **Q1.2** | **Option 1A:** Enforce security parity on switch — block `!FORCED_RESET!` (`403 PASSWORD_RESET_REQUIRED`), require 2FA verification or reject with `403 TWOFA_REQUIRED` for 2FA-enabled/required targets, exclude `deleted`/`disabled`/`invited` users & `deleted`/`blocked` tenants, allow `pre_domain` owners (`scope: "pre_domain"`). | Exact 2FA step contract (single-step `totpCode` vs `twofa_challenge_token` extension) confirmed via `N2`. |
| **Q1.3** | **Agreed with proposed choice:** `companyKind`: `"personal" \| "business"`; `product`: `"personal"` / `"workspace"` / `"send"`; `redirectTo`: `"/personal"`, `"/onboarding/domain"`, `"/send"`, `"/workspace"`. | Exact response shape locked for `POST /api/v1/auth/switch-account` and `GET /api/v1/me/accounts`. |
| **Q1.4** | **Agreed with proposed choice:** Atomically revoke old `UserSession`, lock `L5 users` sorted ascending by `id`, reuse/upsert current session's `device` fingerprint on target user without new-device SMS OTP, set fresh HttpOnly `access_token` + `session_token` cookies via `setCustomerSessionCookies`, clear transient flow cookies, and write `auth.account_switched` audit entries on both source and target tenants. | Exact transaction, lock order, cookie rotation, and dual-tenant audit locked. |
| **Q2** | **Option 2A:** Exclude expired invitations (`expiresAt <= now`) from seat counting; reject `deleted → active` (`409`) and `invited → active` (`409`) on `PATCH /users/:id/status` (no bypassing dedicated restore/invite-accept flows); keep `mailboxes.max` (do NOT add `users.max`); enrich `403 PLAN_USER_LIMIT_REACHED` with `{ key: "mailboxes.max", limit, current, invited }`. | Must also close expired-invite resend seat-limit bypass surfaced in `N3`! |
| **Q3** | **Option 3A:** Keep DNS verification worker-driven; verify stored status reflects actual verification reality (do NOT imply all records are missing when merely waiting/unchecked); clearly distinguish queued retry vs completed verification result for FE; review claim redaction so authorized users get fixable DNS details without exposing claims/internal/unauthorized data. | Fixes existing claim-redaction leak (`domain.service.ts:661`) and distinguishes unchecked/pending vs worker-checked missing records (`N4`). |
| **Q4** | **Option 4A:** Align `POST /api/v1/support/tickets` with `GET /:id` (`201 { success: true, data: { ticket, messages } }`); verified from code (`support.service.ts:125-140`, `support.repository.ts:195-209`) that creation ALWAYS writes 1 initial `CustomerTicketMessageRow`; coordinate FE/callers & compatibility plan (`N5`); update Postman & contract tests; **do NOT create an OpenAPI file**. | Breaking change documented with lockstep vs compatibility rollout choice (`N5`). |
| **Q5** | **Agreed with proposed Q5:** Preserve current authorization rules (no new restrictions); exempt `reasonCode` from `errorHandler` translation; add canonical `details.reasonCode` across user status/role, ownership transfers, and billing guards; test that `reasonCode` is **identical** in `ar` and `en` while `message`/`details.reason` differ per language. | Minor middleware clarification (`OWNER_REQUIRED` vs `INSUFFICIENT_ROLE` on ownership transfer) noted in `N7`. |
| **Q6** | **Q6.1:** Strict `quotaBytes` validation on `POST`, `PATCH`, and `PUT` for ALL mailbox quota endpoints. **Q6.2:** Consistent strict validation across related endpoints, `DELETE` returns `204`, non-breaking `hasOverride: boolean`, invalid queries → `422`, document **effective limit vs override**, preserve `limitBytes: null` meaning. | Fixes `"0"` bypass, missing `.strict()`, bulk duplicate `mailboxId` bug (`N6`), and silent `pageLimit` coercion. |
| **Q7** | **Q7.1:** Platform seed (`prisma/seed/platform.seed.ts`). **Q7.2:** **Starter scope ONLY** — sufficient to test list, detail, both locales (`ar` + `en`), and active announcements without unapproved content expansion. | Production-safe create-if-missing (`update: {}`) copy confirmed in `N9`. |
| **Q8** | **Option 8A (Stalwart deferred):** Email sending will use Stalwart, **NOT in this PR** — **do NOT add `nodemailer`, do NOT implement an SMTP adapter, and do NOT use Stalwart HTTP API in this PR**. Record Stalwart as a deferred dependency; preserve Option 8A boundaries (config/env hygiene, fail-closed `MEDIA_SERVER_PROVIDER=real`, Audit §9 offline tests in-PR; Stalwart/SFU/MessagingApp/Kashier saved-card & Stage 4 live Staging E2E deferred). | Zero new npm dependencies; Acceptance Criteria reconciled (`N8`). |

### 3.2 Fresh End-to-End Plan Review Matrix (All 12 Required Dimensions)

| Dimension | Review Result | Verified Evidence / Action |
|---|---|---|
| 1. **Consistency** | **1 conflict found & reconciled (`N8`) + 1 major spec gap opened by Q1.1 (`N1`)** | Original AC #4 demanded `emailSent=true` & media tokens, conflicting with Q8 deferring Stalwart/SFU → reconciled in §1.2. Q1.1's new explicit linking table requires a schema + link lifecycle spec (`N1`) and `N2` 2FA contract before Stage 2. |
| 2. **Business Rules** | **1 critical bypass found (`N3`) + 1 cross-module discrepancy** | Excluding expired invitations (Q2) exposes a seat-limit bypass in `resendInvitation` (`invitation.service.ts:697-739`) because resend extends `expiresAt` without locking `L0 tenants` or checking `mailboxes.max`. Also `POST /mail/mailboxes` (`mailbox.service.ts:622`) counts mailboxes only, not pending invites. |
| 3. **API Contracts** | **1 state-contract gap (`N4`) + 1 verified shape (`N5`)** | `support.service.ts:125-140` proves `POST /support/tickets` always creates 1 initial `CustomerTicketMessageRow`. `domain.service.ts:273-285` proves brand-new domains start with `status: "missing"` + `checkedAt: null`, requiring a distinct unchecked/pending state vs checked `DNS_RECORDS_MISSING`. |
| 4. **Backward Compatibility** | **Explicitly mapped (`N5`)** | `GET /api/v1/audit`, `details.reasonCode`, and `hasOverride` are strictly additive/non-breaking. `POST /api/v1/support/tickets` (`data.id` → `data.ticket.id`) and strict `quotaBytes` (rejecting strings) + strict `limit` query (`422` instead of silent `25`) are intentional breaking contract fixes requiring FE coordination (`N5`). |
| 5. **AuthZ & Tenant Isolation** | **1 existing leak found (`domain.service.ts:661`) + Q1.1 boundary** | `verifyDomain` hardcoded `redactNonVerificationRecords = false`, leaking non-`TXT_VERIFY` records on failed claim retry — fixed in §5 & §9. Q5 preserves all existing `requireRole`/`requirePermission` rules with zero new restrictions. Q1.1 explicit link table isolates cross-tenant switching strictly to explicitly linked `users` rows (`404` for any unlinked ID). |
| 6. **State Semantics** | **Verified & sharpened (`N4`, Q2)** | Q2 cleanly separates `disabled → active` (allowed via `/status` within quota) from `deleted → active` (`409`, must use restore flow) and `invited → active` (`409`, must use invite acceptance). Q3 separates retry queued (`200`), never-checked/pending (`409 DOMAIN_VERIFICATION_PENDING`), worker-checked missing/wrong (`409 DNS_RECORDS_MISSING`), and already verified (`409`). |
| 7. **Validation Consistency** | **3 cross-endpoint discrepancies found (`N6`)** | Found duplicate `mailboxId` bug in `PUT /mail/mailboxes/quotas` (`mailbox.service.ts:1285-1322`), missing `.strict()` across `mailbox.schemas.ts` & `drive-limits.schemas.ts`, silent `days` coercion in `pool.schemas.ts:3-14`, missing upper bound on `invitation.schemas.ts:71` `mailQuotaGb`, and raw English `reason` in `drive-limits.controller.ts:14`. |
| 8. **Localization** | **Verified & protected** | Exempting `"reasonCode"` in `error-handler.ts:21-52` keeps `reasonCode` identical in `ar` and `en` while translating `message` and `details.reason`; raw English `reason` strings in billing/storage/support controllers normalized to `ERROR_CODES` keys; dedicated dual-locale Jest assertions mandated in §12. |
| 9. **Seed / Data Scope** | **Verified Starter-only + prod safety (`N9`)** | Strict Starter scope in `platform.seed.ts` (create-if-missing `update: {}`, never overwrites staff edits or revives soft-deleted rows); `platform.seed.test.ts` mock update identified; production-safe copy noted (`N9`). |
| 10. **External Integrations** | **Verified zero unapproved deps** | Zero new npm packages; no `nodemailer`, no SMTP adapter, no Stalwart HTTP API; `MEDIA_SERVER_PROVIDER=real` fail-closed fix only; Stalwart, SFU/TURN, MessagingApp, and Kashier `chargeSavedCard` explicitly deferred. |
| 11. **Testing** | **Expanded to cover worker failure, retry, concurrency & dual-locale** | Added explicit coverage for BullMQ enqueue failure fallback on domain retry, resend-expired-invite concurrency race, bulk quota duplicate IDs, sorted `L5` mutual-switch deadlock prevention, `ar`/`en` `reasonCode` identity, and all 16 Audit §9 endpoints. |
| 12. **Documentation** | **Zero contradictions across Plan, Handoff, AC** | Plan §1–§14 and `HANDOFF.md` fully aligned on Q1–Q8, deferred Stalwart/Stage 4 boundaries, no OpenAPI creation, and Postman updates in Stage 2. |

---

### 3.3 Newly Exposed Issues Requiring Your Review & Decision (`N1–N9`)

> None of `N1–N9` are treated as approved. Every item below was uncovered by fresh code inspection after applying `Q1–Q8`.

#### `N1` — **[Blocker / Decision Required]** Q1.1 Explicit Account-Linking Table: Schema Design, Link Creation & Unlink Flow
- **Scenario:** Q1.1 adopted a new explicit account-linking table + migration (instead of implicit verified-phone linking). Without an approved schema AND a way to create/verify links, `GET /api/v1/me/accounts` will only ever return the caller's current account and `POST /api/v1/auth/switch-account` will have no linked targets to switch to.
- **Security & Operational Impact:**
  - **Account-takeover risk** if links could be created without proving ownership of BOTH accounts (must authenticate/verify control of the target account before inserting a link).
  - **Schema/Deploy impact:** Introducing a new MySQL table adds a prepared migration in Stage 2 (accessed via parameterized `Prisma.sql` so offline `typecheck`/`build` pass before `prisma generate`) and makes a separately approved **Pre-PR Verification Gate** (`prisma migrate deploy` + `prisma generate`) mandatory before live testing or deploy.
- **Options:**
  - **Option N1-A (Recommended — Cluster/Group Table + Explicit Authenticated Link/Unlink Endpoints in this PR):**
    - Tables in `prisma/schema/identity.prisma` + hand-written migration (`utf8mb4_0900_ai_ci`):
      - `account_link_groups(id CHAR(36) PK, created_at DATETIME(3))`
      - `account_link_members(group_id CHAR(36) FK CASCADE, user_id CHAR(36) UNIQUE FK CASCADE, added_by_user_id CHAR(36) NULL FK SET NULL, created_at DATETIME(3), PK (group_id, user_id))`
      - Why group model over pairwise: a user with 1 Personal + 2 Workspaces expects all 3 to appear together in the switcher without manually creating $N(N-1)/2$ pairs.
      - Eligibility: active `account_type = 'company'` users only (Viewers excluded per `FR-VWR-05`).
    - Endpoints:
      - `POST /api/v1/me/accounts/link` (`requireAuthAllowPreDomain`, rate-limited, strict `{ email, password, totpCode? }` or `{ phone, password, totpCode? }` — verifies full target credentials + 2FA before atomically adding target to caller's group, merging/rejecting if target is already in another group, auditing `auth.account_linked` on both tenants).
      - `DELETE /api/v1/me/accounts/:userId/link` (allows unlinking self or any member in the caller's link group; audits `auth.account_unlinked`).
  - **Option N1-B (Pairwise Table `user_account_links` + Link/Unlink Endpoints):** Undirected pairs `(user_a_id, user_b_id)` with `CHECK (user_a_id < user_b_id)` — simpler if transitive linking across 3+ accounts is explicitly undesired.
  - **Option N1-C (Schema + Read/Switch Only in this PR; Defer Link-Creation Endpoints):** Ship migration + `GET /me/accounts` + `POST /auth/switch-account` now, defer `POST /me/accounts/link` to a follow-up PR *(operational drawback: no self-service way for FE/QA to link accounts without DB inserts)*.
- **Recommendation:** **Option N1-A** (confirm whether merging two existing groups should be rejected with `409 ACCOUNT_ALREADY_LINKED` or merged; recommend `409 ACCOUNT_ALREADY_LINKED` for safety so one user can't transitively pull in someone else's cluster!).

#### `N2` — **[Decision Required]** Q1.2 Exact 2FA Handshake on `POST /api/v1/auth/switch-account`
- **Scenario:** Under Q1.2 (Option 1A), switching to a target with `twofaEnabled = true` or `tenant.require2fa = true` must not bypass 2FA. In current code (`cookies.ts:36`, `auth.routes.ts`), `twofa_challenge_token` is scoped strictly to `Path=/api/v1/auth/login/2fa`, which creates a login session without revoking a prior session and without returning `{ role, product, companyKind, redirectTo }`.
- **Operational & UX Impact:** If `switch-account` revokes the caller's old session before 2FA succeeds, a mistyped TOTP code logs the user completely out! And FE needs one unambiguous contract for completing 2FA during a switch.
- **Options:**
  - **Option N2-A (Recommended — Keep Old Session Alive + Inline Optional `totpCode` on `switch-account`):**
    - `POST /api/v1/auth/switch-account` accepts `{ userId: uuid, totpCode?: string (6 digits) }` (`.strict()`).
    - If target has `!FORCED_RESET!` → `403 PASSWORD_RESET_REQUIRED` (old session untouched).
    - If target has `twofaEnabled = true` and `totpCode` is omitted → `403 TWOFA_REQUIRED` (old session untouched; FE prompts for TOTP and retries `POST /auth/switch-account` with `{ userId, totpCode }`). If `totpCode` is wrong → `401 CODE_WRONG` (rate-limited, old session untouched).
    - If target has `tenant.require2fa = true && !target.twofaEnabled` → `403 TWOFA_SETUP_REQUIRED` (or issue `setup_token` cookie; recommend `403 TWOFA_REQUIRED` with `reasonCode: "TWOFA_SETUP_REQUIRED"` so switching cannot bypass org-mandatory 2FA setup).
  - **Option N2-B (Extend `twofa_challenge_token` + `/auth/login/2fa`):** Issue `twofa_challenge_token` containing `switchFromSessionId` and teach `POST /api/v1/auth/login/2fa` to revoke the prior session and return `{ role, product, companyKind, redirectTo }`. *(More invasive to the existing login 2FA flow.)*
- **Recommendation:** **Option N2-A** (zero impact on login 2FA, zero accidental logout on failed TOTP, clean single-endpoint contract).

#### `N3` — **[Blocker / Security Vulnerability]** Q2 Option 2A Exposes a Seat-Limit Bypass in `POST /api/v1/invitations/:userId/resend` (+ `POST /mail/mailboxes` Seat-Count Mismatch)
- **Scenario:**
  1. `InvitationService.resendInvitation` (`src/modules/identity/invitations/invitation.service.ts:697-739`) loads any unaccepted invitation (including expired ones) and extends `expiresAt = now + 7d` **without locking `L0 tenants FOR UPDATE` and without checking `mailboxes.max`**. Because Q2 Option 2A excludes expired invitations from the seat count, an admin can reactivate a disabled user into the freed seat and then call `POST /invitations/:userId/resend` on the expired invite to revive it beyond `mailboxes.max` (and `acceptInvitation` has no `mailboxes.max` check either!).
  2. Separately, `POST /api/v1/mail/mailboxes` (`src/modules/mail/mailboxes/mailbox.service.ts:622-631`) creates an invited employee user + mailbox, but checks `countActiveUserMailboxes` (ignoring non-mailbox users and pending invitations) under `L1 → L2` instead of `L0 tenants`.
- **Security & Billing Impact:** Direct bypass of plan/trial `mailboxes.max` quota (`BR-03` / `BR-12`).
- **Options:**
  - **Option N3-A (Recommended):** Inside `resendInvitation`, when the invitation is expired (`pending.expiresAt <= now`), acquire `L0 tenants FOR UPDATE` and enforce `assertBelowLimit(tx, tenantId, "mailboxes.max", active + unexpiredInvited, { current: active, invited: unexpiredInvited })` before extending `expiresAt`! (Resending an already-unexpired invite stays allowed without consuming a new seat.) Document the pre-existing `POST /mail/mailboxes` seat-count discrepancy as a separate follow-up (or align it if explicitly approved).
  - **Option N3-B:** Do Option N3-A **and** also align `POST /api/v1/mail/mailboxes` to count `active + unexpiredInvited` users under `L0 → L1 → L2` in this PR.
- **Recommendation:** **Option N3-A** (closes the exact vulnerability introduced/exposed by Q2 Option 2A without expanding into unrelated `mail` module transaction refactors unless you prefer N3-B).

#### `N4` — **[Decision Required]** Q3 Exact Error Code & Payload Distinguishing Unchecked/Pending vs Worker-Checked Missing DNS Records
- **Scenario:** In `domain.service.ts:273-286`, brand-new domains are persisted with `status: "pending"`, `lastCheckedAt: null`, and every DNS record initialized to `status: "missing"`, `checkedAt: null`. Only after the `dns-verify` worker executes `DnsCheckService.checkDomain()` (`dns-check.service.ts:478`) are `lastCheckedAt` and record `checkedAt` populated. Returning `409 DNS_RECORDS_MISSING` when `lastCheckedAt === null` would falsely tell the FE that records are missing when verification simply has not run yet! Additionally, `domain.service.ts:661` currently hardcodes `redactNonVerificationRecords = false`, leaking non-`TXT_VERIFY` records on failed claim retries.
- **Operational & Security Impact:** False `DNS_RECORDS_MISSING` errors confuse users immediately after adding a domain; unredacted records leak internal DNS config during cross-tenant claims (`FR-DOM-07`).
- **Options:**
  - **Option N4-A (Recommended — Explicit 4-State Contract + Redaction Fix):**
    - Always compute `isUnverifiedClaim` (`findVerifiedByName`) in `verifyDomain` (fixes line 661 leak too); when true, redact `dnsRecords` / `details.records` strictly to `TXT_VERIFY` only (no claim metadata, no other-tenant info, no internal tokens).
    - **State 1 (`status === "failed"`):** Transitions `failed → verifying`, enqueues `dns-check-domain`, returns `200 OK` with `DomainResponseDto` + additive `{ verificationState: "retry_queued", queued: boolean }` so FE knows the retry was accepted/queued (NOT yet completed).
    - **State 2 (`status === "pending"` OR `lastCheckedAt === null`):** Returns `409 DOMAIN_VERIFICATION_PENDING` (new localized code — NOT `DNS_RECORDS_MISSING`!) with `details: { domainStatus: domain.status, verificationState: "pending", lastCheckedAt: null, reasonCode: "DOMAIN_VERIFICATION_PENDING", records: visibleRecords.map(r => ({ type, host, expected: expectedValue, status: "pending_check", checkedAt: null })) }`.
    - **State 3 (`status ∈ {"verifying", "degraded"}` AND `lastCheckedAt !== null`):** Returns `409 DNS_RECORDS_MISSING` with `details: { domainStatus: domain.status, verificationState: "checked", lastCheckedAt: domain.lastCheckedAt.toISOString(), reasonCode: "DNS_RECORDS_MISSING", records: visibleRecords.map(r => ({ type, host, expected: expectedValue, status, checkedAt })) }` (confirm: return **all visible records** with their per-record `status: "ok" | "missing" | "wrong"` so FE can render a complete checklist, OR only non-`ok` records? **Recommendation: all visible records** with `status`!).
    - **State 4 (`status === "verified"`):** Returns `409 DOMAIN_ALREADY_ACTIVE` (or `409 CONFLICT` with `reasonCode: "DOMAIN_ALREADY_VERIFIED"`) with proper same-tenant localized copy (leaving existing `DOMAIN_ALREADY_VERIFIED` untouched for cross-tenant errors).
  - **Option N4-B:** Return `409 DNS_RECORDS_MISSING` for all non-`failed`/non-`verified` domains and rely solely on `details.verificationState: "pending" | "checked"`. *(Not recommended — contradicts your Q3 instruction not to imply records are missing while waiting.)*
- **Recommendation:** **Option N4-A** with **all visible records** in `details.records`.

#### `N5` — **[Clarification / Compatibility Plan]** Q4 `POST /api/v1/support/tickets` Rollout Coordination
- **Verified Fact (`support.service.ts:125-140`, `support.repository.ts:195-209`):** Creating a ticket **always** persists 1 initial `TicketMessage` and `createMessage()` returns `CustomerTicketMessageRow = { id, body, createdAt }`. So `201 { success: true, data: { ticket, messages: [initialMessage] } }` is 100% factual and identical to `GET /api/v1/support/tickets/:id`.
- **Compatibility Impact:** Breaking for any caller still reading `res.data.id` instead of `res.data.ticket.id`.
- **Options:**
  - **Option N5-A (Recommended):** Lockstep release with the coordinated Frontend PR (`fe/ahmed/workspace-real-data-integration` or follow-up FE PR) + Postman & contract tests updated together; no legacy shim.
  - **Option N5-B:** Only if an uncoordinated client cannot deploy in lockstep, gate the new shape behind an opt-in version header (`X-API-Contract: 2`) or temporary deprecation window.
- **Recommendation:** **Option N5-A** (confirm whether any external/mobile client consumes `POST /api/v1/support/tickets` outside the coordinated FE repo).

#### `N6` — **[Decision Required]** Q6 Cross-Endpoint Bugs Exposed in `PUT /mail/mailboxes/quotas`, `GET /storage/pools/history`, and `POST /invitations`
- **Scenarios Exposed by Full Audit:**
  1. **`PUT /api/v1/mail/mailboxes/quotas` (`mailbox.schemas.ts:125-135`, `mailbox.service.ts:1285-1322`):** Duplicate `mailboxId` entries in `items[]` corrupt the pool-capacity arithmetic (`targetNewQuotaSum` double-counts while `targetOldQuotaSum` single-counts via `Map.values()`) and perform redundant DB updates! Also missing `.strict()` on `createMailboxSchema`, `createSharedMailboxSchema`, `updateMailboxQuotaSchema`, `bulkUpdateQuotasSchema`, and `listDriveLimitsQuerySchema` / `largestFilesQuerySchema`.
  2. **`GET /api/v1/storage/drive/largest-files` (`drive-limits.schemas.ts:56-71`):** Shares `pageLimit` with `GET /api/v1/storage/drive-limits`, so replacing silent `25` fallback with strict `422` affects both routes consistently.
  3. **`GET /api/v1/storage/pools/history` (`pool.schemas.ts:3-14`):** Has the exact same silent fallback bug (`days=abc` / `days=0` / `days=999` silently becomes `30` instead of `422`) and lacks `.strict()`.
  4. **`POST /api/v1/invitations` (`invitation.schemas.ts:71-77`):** `mailQuotaGb` is already strict `z.number().int().positive()` + `.strict()`, but lacks a safe upper bound (e.g., `.max(1_000_000)` GB) to prevent `BigInt` overflow/absurd allocations.
  5. **`drive-limits.controller.ts:14`:** Raw English `reason: "Tenant context is required for storage operations"` (same inconsistency fixed in billing controllers under Q5).
- **Options:**
  - **Option N6-A (Recommended):** Fix **all 5** above cleanly in Stage 2 (reject duplicate `mailboxId` in `bulkUpdateQuotasSchema` with `422`, add `.strict()` across all mailbox quota & drive-limits/largest-files schemas, tighten `pageLimit` & `pool.schemas.ts` `days` to `422`, cap `mailQuotaGb` at a safe max, and localize `drive-limits.controller.ts:14` with `TENANT_REQUIRED`).
  - **Option N6-B:** Fix mailbox quota (`POST`/`PATCH`/`PUT`, including duplicate `mailboxId`) + `drive-limits` (`GET`/`PUT`/`DELETE` + shared `pageLimit` on `largest-files`), leaving `pool.schemas.ts` and `invitation.schemas.ts` untouched.
- **Recommendation:** **Option N6-A** for true cross-endpoint validation consistency per your Q6 instruction.

#### `N7` — **[Clarification]** Q5 `reasonCode` on `POST /api/v1/tenants/ownership-transfers` Middleware
- **Scenario:** `ownership-transfer.routes.ts:25` uses generic `requireRole("owner")` (`require-role.ts:40-48`), which throws `403 INSUFFICIENT_ROLE { allowedRoles: ["owner"], userRole }` before `ownership-transfer.service.ts:94` (`OWNER_REQUIRED`) is ever reached via HTTP.
- **Options:**
  - **Option N7-A (Recommended):** In `requireRole(roles)`, set `reasonCode: roles.length === 1 && roles[0] === "owner" ? "OWNER_REQUIRED" : "INSUFFICIENT_ROLE"` (keeping top-level `code: "INSUFFICIENT_ROLE"` and `allowedRoles` unchanged, zero new restrictions, zero breaking changes to existing tests).
  - **Option N7-B:** Always set `reasonCode: "INSUFFICIENT_ROLE"` in `requireRole(roles)` and reserve `OWNER_REQUIRED` strictly for the service-layer defense-in-depth throw.
- **Recommendation:** **Option N7-A** (gives callers/FE `"OWNER_REQUIRED"` consistently on HTTP `POST /tenants/ownership-transfers` while preserving `code: "INSUFFICIENT_ROLE"`).

#### `N8` — **[Risk — Already Reconciled in Plan §1.2]** Q8 Stalwart Deferral vs Original AC #4
- **Explanation:** Original prompt AC #4 included live Staging E2E for real mail (`emailSent=true`) and media tokens. Under confirmed `Q8`, Stalwart (email/MTA) and real SFU/TURN are deferred outside this PR; Section 1.2 and `HANDOFF.md` have been reconciled so there is no contradiction. Note that `NODE_ENV=production` still cannot boot with `MAIL_SERVER_PROVIDER=fake` or `MESSAGING_APP_PROVIDER=fake` (`mail-server/index.ts:9`, `env.ts:375`) until those deferred BR-26 adapters land.

#### `N9` — **[Operational Risk / Clarification]** Q7 Starter Content in Production Platform Seed
- **Scenario:** `prisma/seed/platform.seed.ts` runs in **all environments including production** (using `upsert(..., update: {})`, which never overwrites staff edits or revives soft-deleted rows because `upsert` matches on `slug`/`id` regardless of `deletedAt`).
- **Operational Impact:** Any seeded active announcement (`endsAt: null`) will be immediately visible to production customers upon `npm run db:seed`, so Starter text MUST be clean, real, production-appropriate bilingual (`ar` + `en`) onboarding content — never QA placeholder text.
- **Proposed Starter Content (Confirm):**
  - **4 core topics × 2 locales = 8 published KB articles** (`publishedAt: new Date("2026-01-01T00:00:00.000Z")`, distinct `*-ar` / `*-en` slugs):
    1. `getting-started-{ar,en}` (`product: "all"`) — Platform quick-start overview
    2. `connect-custom-domain-{ar,en}` (`product: "workspace"`) — Adding & verifying DNS records (TXT/MX/SPF/DKIM/DMARC)
    3. `manage-mailboxes-and-quotas-{ar,en}` (`product: "workspace"`) — Inviting team members & allocating storage quotas
    4. `send-api-getting-started-{ar,en}` (`product: "send"`) — Setting up Send domains & API keys
  - **1 active bilingual announcement** (`id: "30000000-0000-4000-8000-000000000001"`, `audience: "all"`, `startsAt: 2026-01-01T00:00:00.000Z`, `endsAt: null`) — clean production-safe Mail Real welcome/help-center notice in `ar` and `en`.
- **Recommendation:** Confirm this exact 8-article + 1-announcement Starter set so no unapproved or dummy content enters `platform.seed.ts`.

---

## 4. Existing Functionality and Components to Reuse

- **Error & Localization Pipeline:** `AppError` (`src/core/errors/app-error.ts`), `ERROR_CODES` (`src/core/errors/error-codes.ts`), `MESSAGES_AR` / `MESSAGES_EN` (`src/core/errors/messages.{ar,en}.ts`), `errorHandler` (`src/core/http/error-handler.ts`).
- **Auth, Cookies, CSRF, 2FA & Permissions:** `requireAuth`, `requireAuthAllowPreDomain` (`src/core/auth/require-auth.ts`), `requireRole` / `requirePermission` (`src/core/auth/require-role.ts`), `requireStatus` (`src/core/auth/require-status.ts`), `setCustomerSessionCookies`, `clearTransientAuthFlowCookies` (`src/core/http/cookies.ts`), `cookieOriginGuard` (`src/core/http/cookie-origin-guard.ts`), `verifyTotp` (`src/core/security/totp.ts`), `decrypt` (`src/core/security/crypto.ts`), `rateLimitByUser` / `rateLimitByIp` (`src/core/http/rate-limit.ts`).
- **Session & Identity Infrastructure:** `authRepository.createLoginSession` / `revokeSession`, `signAccessToken` / `signSessionToken` (`src/core/auth/tokens.ts`), `meRepository`, `auditService.record`, `tenantRepository.findActiveProductCodes`.
- **Entitlements & Seat Counting:** `entitlementService.assertBelowLimit`, `userRepository`, `invitationRepository`.
- **Domains & DNS:** `DomainService.mapToDto`, `localizeDnsError`, `domainRepository.findVerifiedByName`, `PublicDnsResolver`.
- **Support Tickets:** `supportRepository.createTicket`, `supportRepository.createMessage` (already returns `CustomerTicketMessageRow`), `CustomerTicketView`.
- **Integrations:** Existing `PublicDnsResolver`, `KashierGateway`, `s3Storage`, `whySmsSender`, and `src/apps/worker.ts`.
- **Seeding Conventions:** Create-if-missing `upsert({ ..., update: {} })` in `prisma/seed/platform.seed.ts` with deterministic UUID constants and `platform.seed.test.ts` column-length/idempotency assertions.

---

## 5. Files / Modules to Create or Modify and Their Responsibilities

*(Exact final list adjusts cleanly based on your answers to `N1–N7` and `N9`.)*

### Core Errors, HTTP, Tenant Scope & Auth Middleware (W1, W2, W4, W6, W7)
- `src/core/errors/error-codes.ts` — Add `DNS_RECORDS_MISSING` (`409`), `DOMAIN_VERIFICATION_PENDING` (`409`, per `N4`), `DOMAIN_ALREADY_ACTIVE` (`409`, per `N4`), `INVALID_QUOTA` (`422`), `DUPLICATE_MAILBOX_ID` (`422`, per `N6`), `SELF_STATUS_CHANGE_FORBIDDEN` (`403`), `OWNER_PROTECTED` (`403`), `OWNER_ROLE_IMMUTABLE` (`403`), `INVALID_STATUS_TRANSITION` (`409`), `ACCOUNT_ALREADY_LINKED` (`409`, per `N1`).
- `src/core/errors/messages.en.ts` & `src/core/errors/messages.ar.ts` — Add matching bilingual Arabic/English messages for every new code.
- `src/core/http/error-handler.ts` — Update `localizeDetailValues()` to preserve `"reasonCode"` verbatim (identical across `ar` and `en`) while continuing to localize `"reason"` and `"fields[].message"`.
- `src/core/auth/require-role.ts` — Add additive `details.reasonCode` (`"INSUFFICIENT_PERMISSION"` for permission actions; `"OWNER_REQUIRED"` / `"INSUFFICIENT_ROLE"` per `N7` for role lists) without altering authorization logic.
- `src/core/db/tenant-scope.ts` — Register new platform-level account-linking model(s) (`AccountLinkGroup`, `AccountLinkMember` per `N1`) in `PLATFORM_GLOBAL_MODELS` (no `tenant_id`; strictly accessed by authenticated `user_id`).

### Prisma Schema & Migration (W2 — Q1.1)
- `prisma/schema/identity.prisma` — Add explicit account-linking model(s) (`AccountLinkGroup` + `AccountLinkMember`, or pairwise `UserAccountLink` per `N1`).
- `prisma/migrations/<timestamp>_explicit_user_account_links/migration.sql` — Hand-written MySQL 8.0.16+ migration (`utf8mb4_0900_ai_ci`, `FK` + `UNIQUE` + `CHECK` constraints, **prepared ONLY in Stage 2, NEVER applied without Pre-PR Gate approval**).
- `prisma/README.md` — Document the new account-linking table(s), FKs, constraints, and `PLATFORM_GLOBAL_MODELS` registration.

### Identity: Users, Invitations, Me, Auth Switcher, Ownership Transfer, Audit (W1, W2, W3, W5, W6)
- `src/modules/identity/users/user.service.ts` & `user.repository.ts`:
  - Block self-status-change (`userId === ctx.actor.userId` → `403 FORBIDDEN { reason: "SELF_STATUS_CHANGE_FORBIDDEN", reasonCode: "SELF_STATUS_CHANGE_FORBIDDEN" }`).
  - Move `findRawUser` + `L5 users FOR UPDATE` inside `$transaction` (after `L0 tenants FOR UPDATE` when reactivating); reject `deleted → active` and `invited → active` with `409 INVALID_STATUS_TRANSITION`.
  - Count `active` users and **unexpired** pending invitations (`acceptedAt IS NULL AND expiresAt > now`) separately and pass `{ current, invited }` to `assertBelowLimit` (preserving `mailboxes.max`).
  - Add canonical `details.reasonCode` alongside localized `reason` in `updateUserStatus` and `updateUserRole`.
- `src/modules/identity/invitations/invitation.repository.ts`, `invitation.service.ts`, `invitation.schemas.ts`:
  - Align `createInvitation` seat counting with expired-invite exclusion and `{ current, invited }` error details.
  - **Close `N3` bypass:** in `resendInvitation`, when `pending.expiresAt <= now`, lock `L0 tenants FOR UPDATE` and enforce `assertBelowLimit(tx, tenantId, "mailboxes.max", active + unexpiredInvited, { current: active, invited: unexpiredInvited })` before extending `expiresAt`.
  - Add safe upper bound on `mailQuotaGb` (per `N6`).
- `src/modules/identity/me/me.routes.ts`, `me.controller.ts`, `me.service.ts`, `me.repository.ts`:
  - Implement `GET /api/v1/me/accounts` querying explicit account-linking rows (via parameterized `Prisma.sql` so Stage 2 compiles before `prisma generate`), excluding `deleted`/`disabled`/`invited` users and `deleted`/`blocked` tenants, returning `{ userId, tenantId, companyName, companyKind, product, role, email, status, sessionScope, isCurrent }`.
  - Implement `POST /api/v1/me/accounts/link` and `DELETE /api/v1/me/accounts/:userId/link` *(pending `N1` confirmation)*.
- `src/modules/identity/auth/auth.routes.ts`, `auth.controller.ts`, `auth.service.ts`, `auth.schemas.ts`, `auth.repository.ts`:
  - Implement `POST /api/v1/auth/switch-account` (`requireAuthAllowPreDomain`, `rateLimitByUser`, strict `{ userId, totpCode? }` per `N2`), verifying explicit link membership, enforcing `Q1.2` (`!FORCED_RESET!`, 2FA, status, `pre_domain`), locking `L5 users` sorted ascending by `id`, revoking old `UserSession`, upserting target `UserDevice` without new-device SMS OTP, creating new `UserSession`, setting fresh HttpOnly session cookies + clearing transient cookies, writing `auth.account_switched` audits on both source and target tenants, and returning `{ role, product, companyKind, redirectTo }`.
- `src/modules/identity/tenants/ownership-transfer.service.ts` — Add `details.reasonCode` (`OWNER_REQUIRED`, `BUSINESS_ONLY`, `SELF_TRANSFER`).
- `src/modules/identity/audit/audit.controller.ts` — Return `{ success: true, items: result.items, nextCursor: result.nextCursor, data: { items: result.items, nextCursor: result.nextCursor } }`.

### Billing: Entitlements & Guard Parity (W3, W6)
- `src/modules/billing/entitlements/entitlement.service.ts` — Extend `assertBelowLimit(tx, tenantId, key, currentCount, extraDetails?)` so `PLAN_USER_LIMIT_REACHED` returns `{ key: "mailboxes.max", limit, current, invited }` (while keeping non-seat callers backward-compatible).
- `src/modules/billing/{invoices,payments,subscriptions,wallet,profiles}/*.controller.ts` — Replace raw English missing-tenant `reason` strings with `{ reason: "TENANT_REQUIRED", reasonCode: "TENANT_REQUIRED" }`.

### Domains (W4 — Q3)
- `src/modules/domains/domains/domain.service.ts` — Fix claim-redaction leak (`findVerifiedByName` check on `verifyDomain`), distinguish `failed` (`200` retry queued) vs `pending`/`lastCheckedAt === null` (`409 DOMAIN_VERIFICATION_PENDING`) vs worker-checked `verifying`/`degraded` (`409 DNS_RECORDS_MISSING` with claim-redacted `details.records`, `lastCheckedAt`, `verificationState: "checked"`) vs `verified` (`409 DOMAIN_ALREADY_ACTIVE` / `CONFLICT`), per `N4`.

### Platform: Support Tickets & Starter Platform Seed (W5, W8)
- `src/modules/platform/support/support.service.ts` & `support.controller.ts` — Capture returned `CustomerTicketMessageRow` from `createMessage()` inside `create()`, return `CustomerTicketView` (`{ ticket, messages: [initialMessage] }`) → `201 { success: true, data: { ticket, messages } }`; normalize `requireCtx` raw English error.
- `prisma/seed/platform.seed.ts` — Add Starter-scope create-if-missing (`update: {}`) bilingual (`ar` + `en`) KB articles and active announcement(s) per `Q7` & `N9` (source file only in Stage 2).

### Mail & Storage (W7 — Q6)
- `src/modules/mail/mailboxes/mailbox.schemas.ts` — Replace permissive `quotaBytesInputSchema` with strict `z.number().int().positive("INVALID_QUOTA").max(Number.MAX_SAFE_INTEGER, "INVALID_QUOTA").transform((val) => BigInt(val))` (automatically applies to `POST`, `PATCH`, and `PUT`), add `.strict()` to `createMailboxSchema`, `createSharedMailboxSchema`, `updateMailboxQuotaSchema`, and `bulkUpdateQuotasSchema`, and reject duplicate `mailboxId` in `bulkUpdateQuotasSchema` (`N6`).
- `src/modules/mail/mailboxes/mailbox.service.ts` — Pass explicit `tenantId` in `updateQuota` audit write (`line 1232`).
- `src/modules/storage/pools/drive-limits.schemas.ts`, `drive-limits.service.ts`, `drive-limits.controller.ts`, and `pool.schemas.ts` *(per `N6`)* — Replace silent `pageLimit` (and `days`) fallback with strict `422` validation + `.strict()`, add non-breaking `hasOverride: boolean` (`limitBytes !== null`) to `DriveLimitItemDto` on `GET` and `PUT`, keep `DELETE` returning `204`, preserve `limitBytes: null` semantics, and localize `drive-limits.controller.ts:14` with `TENANT_REQUIRED`.

### Integrations & Config (W12 — Q8 Option 8A, Zero Stalwart/SMTP/Nodemailer)
- `.env.example` & `src/config/env.ts` — Document `DNS_RESOLVER=fixture|public` in `.env.example` and deprecate/clean dead `DNS_PROVIDER` comment.
- `src/integrations/media-server/index.ts` — Fix silent fallback bug: when `MEDIA_SERVER_PROVIDER === "real"`, throw explicit fail-closed configuration error rather than silently instantiating `FakeMediaServer`.
- **Explicitly untouched (Deferred per Q8):** `src/integrations/email/*` (no `nodemailer`, no SMTP, no Stalwart HTTP API), `src/integrations/mail-server/*`, `src/integrations/messaging-app/*`, `package.json` (zero new dependencies).

---

## 6. Integrations and Dependencies

- **Zero Circular Dependencies (`npm run check:circular` must remain `0` cycles):**
  - All W1/W2/W3/W5/W6 changes stay strictly within existing module boundaries (`identity` already imports `assertBelowLimit` from `billing` via public boundary; `storage` already imports `auditService` cleanly).
  - W4 stays inside `src/modules/domains/`.
  - W7 stays inside `src/modules/mail/` and `src/modules/storage/`.
  - W8 touches `prisma/seed/platform.seed.ts` only.
  - W12 touches `src/integrations/media-server/index.ts`, `src/config/env.ts`, and `.env.example` only.
- **External Dependencies:** **ZERO new npm dependencies** (`package.json` unchanged per `Q8`).
- **Deferred External Integrations (Explicitly Outside This PR per Q8):**
  1. **Stalwart Mail Server & Email Sender (BR-26):** Both transactional/system email sending (`EMAIL_PROVIDER=real` → `emailSent: true`) and full 28-method `MailServer` provisioning/routing/ACL/filters/webmail/Send integration.
  2. **Egypt-hosted SFU + TURN (`MEDIA_SERVER_PROVIDER=real`, BR-26):** LiveKit / Mediasoup + Coturn adapter.
  3. **Operational Messaging App (`MESSAGING_APP_PROVIDER=real`, BR-26):** Real team-alert channel (or explicit optionality decision).
  4. **Kashier Sandbox Verification & Saved-Card Charging (`PAYMENT_PROVIDER=kashier`):** Live sandbox verification of `// UNVERIFIED` fields and `chargeSavedCard()` implementation.
  5. **Staging Worker Deployment:** Ensuring `node dist/apps/worker.js` runs alongside `dist/apps/api.js` in Staging Docker/Compose.

---

## 7. Database and Prisma Schema Changes

### 7.1 Prepared Migration (Q1.1 — Explicit Account-Linking Table)
- **Prepared in Stage 2, NEVER applied in Stage 1 or Stage 2:**
  - Add explicit account-linking model(s) to `prisma/schema/identity.prisma` (exact structure confirmed via `N1`: recommended `account_link_groups` + `account_link_members`).
  - Hand-written SQL migration `prisma/migrations/<timestamp>_explicit_user_account_links/migration.sql` with explicit `DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci`, `UNIQUE` indexes, and `FK` rules (updating `prisma/README.md` and `src/core/db/tenant-scope.ts` `PLATFORM_GLOBAL_MODELS`).
  - **Stage 2 Compile Strategy (Mandatory Project Pattern):** Repository queries targeting the new table(s) use parameterized `Prisma.sql` (`$queryRaw` / `$executeRaw`) so `npm run typecheck`, `npm run build`, and offline Jest suites pass cleanly **before** `prisma generate` executes in a separately approved **Pre-PR Verification Gate**.
  - **Mandatory Pre-PR Verification Gate Required:** Before deploying or running live HTTP E2E, the user must separately authorize `prisma migrate deploy`, `prisma generate`, and `npm run db:seed` against the approved non-production target database.

### 7.2 Seed Source Changes (W8 — Q7)
- Add Starter-scope create-if-missing (`upsert({ ..., update: {} })`) KB articles (8 rows: 4 topics × `ar`/`en`, distinct `*-ar`/`*-en` slugs) and 1 active bilingual announcement (`endsAt: null`, deterministic UUID) in `prisma/seed/platform.seed.ts` (prepared source only in Stage 2; NEVER executed in Stage 1 or Stage 2).

---

## 8. API Endpoints and Validation Changes

| Method & Path | Change Type | Guards | Validation | Response / Error Contract |
|---|---|---|---|---|
| `PATCH /api/v1/users/:id/status` | Modified (W1, W3, W6) | `requireAuth`, `requireStatus("full")`, `requireRole("users.manage")` | `{ status: "disabled" \| "active" }` (`.strict()`) | Self-change → `403 FORBIDDEN { reason, reasonCode: "SELF_STATUS_CHANGE_FORBIDDEN" }`; Owner disable → `403 { reason, reasonCode: "OWNER_PROTECTED" }`; Admin→Owner/Admin → `403 { reason, reasonCode }`; `deleted`/`invited` → `active` → `409 INVALID_STATUS_TRANSITION`; Seat limit → `403 PLAN_USER_LIMIT_REACHED { key: "mailboxes.max", limit, current, invited }` |
| `PATCH /api/v1/users/:id/role` | Modified (W6) | `requireAuth`, `requireStatus("full")`, `requireRole("users.manage")` | `{ role: "admin"\|"billing"\|"developer"\|"member" }` (`.strict()`) | Adds `details.reasonCode`: `OWNER_ROLE_IMMUTABLE`, `CANNOT_ASSIGN_OWNER`, `ADMIN_CANNOT_MODIFY_ADMIN`, `ONLY_OWNER_CAN_ASSIGN_ADMIN` |
| `POST /api/v1/invitations/:userId/resend` | Modified (W3 / `N3`) | Existing `requireAuth`, `requireStatus("full")`, `requireRole("users.manage")` | Existing `.strict()` body | When resending an **expired** invite (`expiresAt <= now`), locks `L0 tenants` and enforces `mailboxes.max` → `403 PLAN_USER_LIMIT_REACHED { key: "mailboxes.max", limit, current, invited }` |
| `GET /api/v1/me/accounts` | **New** (W2) | `requireAuthAllowPreDomain` | None | `200 { success: true, data: { items: [{ userId, tenantId, companyName, companyKind, product, role, email, status, sessionScope, isCurrent }] } }` |
| `POST /api/v1/me/accounts/link` & `DELETE /api/v1/me/accounts/:userId/link` | **New** (W2 / `N1` pending confirmation) | `requireAuthAllowPreDomain`, rate-limited + CSRF | Strict credential payload / `:userId` UUID | Explicitly creates (after verifying target credentials + 2FA) or removes an explicit account link; audits both tenants |
| `POST /api/v1/auth/switch-account` | **New** (W2) | `requireAuthAllowPreDomain`, `rateLimitByUser(15m, 30, "switch-account")` + CSRF `cookieOriginGuard` | `{ userId: uuid, totpCode?: /^\d{6}$/ }` (`.strict()`, per `N2`) | Enforces explicit link (`404` if unlinked), `!FORCED_RESET!` (`403`), 2FA (`403 TWOFA_REQUIRED` / `401 CODE_WRONG`), revokes old session, rotates `access_token` + `session_token` cookies, returns `200 { success: true, data: { role, product, companyKind, redirectTo } }` |
| `POST /api/v1/domains/:id/verify` | Modified (W4) | `requireAuthAllowPreDomain`, `requireStatus("full")`, `requireRole("owner", "admin")` | `params: { id: uuid }` | `failed` → `200` (`DomainResponseDto` + `{ verificationState: "retry_queued", queued }`, claim-redacted); `pending` / `lastCheckedAt === null` → `409 DOMAIN_VERIFICATION_PENDING` (per `N4`); worker-checked `verifying`/`degraded` → `409 DNS_RECORDS_MISSING { domainStatus, verificationState: "checked", lastCheckedAt, reasonCode, records }` (claim-redacted); `verified` → `409` |
| `GET /api/v1/audit` | Modified (W5) | `requireAuth`, `requireStatus("read-only")`, `requireRole("audit.read")` | Existing query schema | `200 { success: true, items, nextCursor, data: { items, nextCursor } }` |
| `POST /api/v1/support/tickets` | Modified (W5 / Q4) | `requireAuth`, `requireStatus("full")` | Existing strict body schema | `201 { success: true, data: { ticket, messages: [initialMessage] } }` (identical shape to `GET /api/v1/support/tickets/:id`) |
| `POST /api/v1/tenants/ownership-transfers` | Modified (W6) | `requireAuth`, `requireStatus("full")`, `requireRole("owner")` | Existing strict body schema | Preserves `403 INSUFFICIENT_ROLE`; adds `details.reasonCode` (`OWNER_REQUIRED` per `N7`; service adds `BUSINESS_ONLY`, `SELF_TRANSFER`) |
| `GET /api/v1/billing/*` | Modified (W6) | Existing `requirePermission(...)` | Unchanged | Preserves `403 FORBIDDEN { action, userRole }`; adds `details.reasonCode: "INSUFFICIENT_PERMISSION"` and normalized `TENANT_REQUIRED` |
| `POST /api/v1/mail/mailboxes`, `PATCH /api/v1/mail/mailboxes/:id`, `PUT /api/v1/mail/mailboxes/quotas` | Modified (W7 / Q6.1) | Existing `requireAuth`, `requireStatus("full")`, `requireRole("owner", "admin")` | Strict `quotaBytes: z.number().int().positive("INVALID_QUOTA").max(MAX_SAFE_INTEGER)` + `.strict()` + no duplicate `mailboxId` in `PUT` (`N6`) | Rejects strings (`"1073741824"`, `"0"`), floats, `<= 0`, unsafe ints, duplicates, and unknown keys with `422 VALIDATION_FAILED` |
| `GET/PUT/DELETE /api/v1/storage/drive-limits*` (+ `largest-files`, `pools/history` per `N6`) | Modified (W7 / Q6.2) | Existing `requirePermission("storage.allocate")` | Strict positive integer query `limit` (1..100) + `.strict()` (`422` on invalid) | `GET`/`PUT` add non-breaking `hasOverride: boolean` (`limitBytes !== null`); `DELETE` keeps idempotent `204`; `limitBytes: null` meaning unchanged (effective limit = shared tenant Drive pool vs explicit override) |

---

## 9. Authentication, Authorization, Security, and Tenant Isolation

1. **Tenant Isolation & Explicit Linking Boundary (Q1.1):**
   - W1/W3/W4/W5/W6/W7 enforce strict `ctx.actor.tenantId` scoping (`404 NOT_FOUND` on any foreign resource ID).
   - **W2 Cross-Tenant Access:** Strictly bounded to rows explicitly joined in `account_link_members` (or `user_account_links`). Any unlinked, `deleted`, `disabled`, `invited`, or `viewer` target `userId` returns `404 NOT_FOUND` (zero enumeration leak). Creating a link requires full proof of ownership (credentials + 2FA) of the target account (`N1`).
2. **Existing Authorization Rules Preserved (Q5):**
   - Zero new permission/role restrictions added; `requireRole` / `requirePermission` pass/fail behavior is unchanged, adding only `details.reasonCode`.
3. **Self-Lockout Prevention (W1):**
   - `userId === ctx.actor.userId` is rejected for ALL actors before role-hierarchy checks (`403 SELF_STATUS_CHANGE_FORBIDDEN`).
4. **2FA, Forced Reset & Session Cookie Hygiene (Q1.2 & Q1.4):**
   - `POST /api/v1/auth/switch-account` is protected by `cookieOriginGuard` (CSRF) and `rateLimitByUser`.
   - Never bypasses `!FORCED_RESET!` or `twofaEnabled`/`tenant.require2fa`; never revokes the caller's old session on failed 2FA/validation; never returns raw JWT/session tokens in JSON bodies (strict HttpOnly cookie transport).
5. **Domain Claim Privacy & Redaction (Q3 / W4):**
   - `verifyDomain` always computes `isUnverifiedClaim` via `findVerifiedByName` (closing the existing leak at `domain.service.ts:661`).
   - When `isUnverifiedClaim === true`, responses and error `details.records` expose ONLY `TXT_VERIFY` (never MX/SPF/DKIM/DMARC, never DKIM keys, never internal IDs/tokens, never existing-owner tenant data).
6. **Route-Guard Regression:** `src/apps/route-guards.test.ts` must pass verifying every new route under `/api/v1/me/accounts*` and `/api/v1/auth/switch-account` is authenticated and properly guarded.

---

## 10. Concurrency Risks, Invariants, Locking (`L1` → `L8`), Constraints, and Retry Strategy

| Operation | Shared Resource & Invariant | Race Condition | Row Locks & Ascending Order | DB Constraints & Retry Safety |
|---|---|---|---|---|
| **W1/W3 `updateUserStatus` (`disabled → active`)** | Tenant `mailboxes.max` seat cap & user lifecycle state machine | Concurrent reactivations or reactivation racing `POST /invitations` / `POST /invitations/:userId/resend` / `DELETE /users/:id` | Single TX: `L0 tenants FOR UPDATE` → `L5 users FOR UPDATE`, verify `status === 'disabled'` (`409` on `deleted`/`invited`), recount active + unexpired invited, `assertBelowLimit`, update status, audit | Strict `L0 → L5` matches `invitation.service.ts`; idempotent if already `active`. |
| **W3 / `N3` `resendInvitation` (expired invite)** | Tenant `mailboxes.max` seat cap | Admin reactivates disabled user while invite is expired, then races `resendInvitation` to revive expired invite beyond limit | Single TX: when `expiresAt <= now`, `L0 tenants FOR UPDATE` → `L5 users FOR UPDATE`, recount active + unexpired invited, `assertBelowLimit`, rotate token + extend `expiresAt`, audit | Prevents `mailboxes.max` bypass under Q2 Option 2A; unexpired resend remains lock-light & idempotent. |
| **W1 `updateUserStatus` (`active → disabled`)** | User status + active sessions | Concurrent ownership transfer promoting target to `owner` racing disable | Single TX: `L5 users FOR UPDATE` → re-verify `userId !== actor.userId` and `role !== 'owner'` → disable → revoke sessions → audit | `users_owner_tenant_id_uq` + `L5` lock protects owner immutability. |
| **W2 `switchAccount`** | Source & target `UserSession`, `UserDevice`, explicit link membership | Parallel double-click switches, concurrent unlink, target disable, or mutual A↔B switch deadlock | Single TX: lock `L5 users` for `[callerUserId, targetUserId]` **sorted ascending by `id`** (`ORDER BY id ASC FOR UPDATE`) → re-verify active explicit link & target eligibility → conditional revoke old `UserSession` (`WHERE id = ? AND revoked_at IS NULL`, `affectedRows === 1` else `401 SESSION_EXPIRED`) → upsert `UserDevice` → insert new `UserSession` → write dual-tenant audits | Sorted `L5` lock order eliminates A↔B deadlocks; conditional session revoke makes parallel switch races fail-closed with zero duplicate active sessions. |
| **W4 `verifyDomain` (retry on `failed`)** | Domain status & BullMQ `dns-verify` queue | Concurrent retry requests or BullMQ/Redis temporary failure after DB commit | Existing conditional `status = 'failed' → 'verifying'` TX + deterministic per-minute `jobId` (`dns-${domainId}-manual-${minute}`); if Redis enqueue throws, `nextCheckAt = now` ensures 1-min `dns-scan` cron recovers, and response accurately reports `queued: false` | Safe to retry; never double-transitions. |
| **W7 `bulkUpdateQuotas` (`PUT /mail/mailboxes/quotas`)** | Mail `storage_pools.total_bytes` & mailbox usage | Duplicate `mailboxId` in payload corrupting sum, or concurrent quota writes | Schema rejects duplicate `mailboxId` upfront (`422`); existing `L2 storage_pools` → `L4 mailboxes` (sorted) lock order preserved | Eliminates arithmetic double-count bug (`N6`) and `0n`/overflow inputs. |

---

## 11. Error Handling, Logging, and Background-Job Behavior

- **Unified Error Envelope:** `{ code, message, details? }` via `errorHandler`.
- **Dual-Locale `reasonCode` Stability (Q5):** `localizeDetailValues()` in `src/core/http/error-handler.ts` explicitly skips keys named `"reasonCode"` so `details.reasonCode` is **identical across `ar` and `en`**, while `message`, `details.reason`, and `details.fields[].message` localize per `Accept-Language`.
- **Audit Completeness:** Explicit `tenantId` passed on `auditService.record` in `mailbox.service.ts:1232` (`mail.quota_updated`) and dual-tenant `auth.account_switched` (and `auth.account_linked` / `auth.account_unlinked` per `N1`). Never log passwords, TOTP codes, session cookies, or DKIM/claim tokens.
- **Worker Failure & Retry Semantics:**
  - `POST /api/v1/domains/:id/verify` on `failed` domains handles BullMQ enqueue failure gracefully (logs error, returns `queued: false` with `nextCheckAt = now` for cron recovery — verified by unit test).
  - `POST /api/v1/domains/:id/verify` never blocks on synchronous DNS lookups (worker `dns-verify` remains the sole DNS resolution engine per Q3 Option 3A).
  - No new BullMQ queues or schedules added.

---

## 12. Automated Testing Strategy

### 12.1 Stage 2 Offline Automated Checks (Permitted Without DB Operations)
1. **Static & Boundary Verification:**
   - `npx prisma validate`
   - `npm run check:circular` (must pass with `0` cycles)
   - `npm run typecheck`
   - `npm run lint`
   - `npm run build`
2. **Comprehensive Jest Unit, Route, Contract, Dual-Locale, Concurrency & Worker-Failure Suites:**
   - **Core Error Handler & Auth Guards (W6 / Q5):**
     - `src/core/http/error-handler.test.ts`: prove `details.reasonCode` is **identical** in `ar` and `en` while `message` and `details.reason` differ per locale across all new and existing codes.
     - `src/core/auth/require-role.test.ts`: prove `FORBIDDEN { action, userRole, reasonCode }` and `INSUFFICIENT_ROLE { allowedRoles, userRole, reasonCode }` across `ar` & `en` with unchanged authorization outcomes.
     - `src/apps/route-guards.test.ts`: assert `/api/v1/me/accounts*` and `/api/v1/auth/switch-account` are authenticated/guarded.
   - **W1, W3, W6 (Users, Invitations, Entitlements, Ownership Transfer, Billing):**
     - `user.service.test.ts` & `user.routes.test.ts`: admin & owner self-disable → `403 SELF_STATUS_CHANGE_FORBIDDEN` (`ar` + `en` `reasonCode` identity); owner disable → `403 OWNER_PROTECTED`; admin→admin/owner → `403 ADMIN_CANNOT_MODIFY_ADMIN` / `ADMIN_CANNOT_MODIFY_OWNER`; role immutability → `OWNER_ROLE_IMMUTABLE`; `deleted → active` → `409`; `invited → active` → `409`; reactivation succeeds when expired invites are excluded; reactivation at real cap → `403 PLAN_USER_LIMIT_REACHED { key: "mailboxes.max", limit, current, invited }`; `L0 → L5` concurrency lock order verified.
     - `invitation.service.test.ts`: expired invite excluded from count; **resending an expired invite locks `L0` and rejects with `403 PLAN_USER_LIMIT_REACHED { key: "mailboxes.max", limit, current, invited }` when full (`N3`)**; resending an unexpired invite succeeds; `mailQuotaGb` upper bound enforced.
     - `entitlement.service.test.ts`: `assertBelowLimit` returns `{ key: "mailboxes.max", limit, current, invited }`.
     - `ownership-transfer.routes.test.ts` & `ownership-transfer.service.test.ts`: `reasonCode` parity in `ar` and `en`.
     - Billing controller/route tests (`profile`, `invoice`, `payment`, `subscription`, `wallet`): `FORBIDDEN` `reasonCode` parity in `ar` and `en` + localized `TENANT_REQUIRED`.
   - **W2 (Explicit Account Linking & Switcher):**
     - New `account-links.service.test.ts`, `me-accounts.routes.test.ts`, `switch-account.service.test.ts`, `switch-account.routes.test.ts`: explicit link CRUD/credential verification (`N1`); listing eligible linked accounts only (Viewers/disabled/deleted/invited/blocked excluded); `404` for unlinked/foreign `userId`; `!FORCED_RESET!` → `403 PASSWORD_RESET_REQUIRED`; 2FA-enabled target without/with valid/invalid `totpCode` (`N2`) preserving old session on failure; `pre_domain` switch issuing `scope: "pre_domain"` & `redirectTo: "/onboarding/domain"`; sorted `L5` lock order & concurrent double-switch race (`401 SESSION_EXPIRED`); old session revoked + fresh HttpOnly cookies set + zero tokens in JSON body; dual-tenant `auth.account_switched` audit; exact `{ role, product, companyKind, redirectTo }` matrix.
   - **W4 (Domain Verify — Q3):**
     - `domain.service.test.ts` & `domain.routes.test.ts`: `failed` → `200` retry queued (`verificationState: "retry_queued", queued: true`); **worker/Redis enqueue failure** on retry gracefully returns `queued: false` without throwing; `pending` / `lastCheckedAt === null` → `409 DOMAIN_VERIFICATION_PENDING` (never falsely implies missing records); worker-checked `verifying`/`degraded` → `409 DNS_RECORDS_MISSING` with `lastCheckedAt`, `verificationState: "checked"`, and `records`; **claim redaction** verified on BOTH `200` retry AND `409` error paths (`TXT_VERIFY` only when `ownershipProofRequired === true`); `verified` → `409` with accurate same-tenant message; `ar` & `en` localization verified.
   - **W5 (Audit & Support Tickets — Q4):**
     - `audit.routes.test.ts`: asserts `{ success: true, items, nextCursor, data: { items, nextCursor } }`.
     - `support.service.test.ts` & `support.routes.test.ts`: asserts `POST /api/v1/support/tickets` returns `201 { success: true, data: { ticket, messages: [initialMessage] } }` matching `GET /:id` with zero staff/internal field leakage.
   - **W7 (Mailbox Quotas & Drive Limits — Q6):**
     - `mailbox.schemas.test.ts` & `mailbox.routes.test.ts`: rejects strings (`"1073741824"`, `"0"`), `0`, `-1`, `1.5`, `1e20`, unknown keys across **`POST` (user + shared), `PATCH`, and `PUT`**, plus rejects duplicate `mailboxId` in `PUT /mail/mailboxes/quotas` (`422` + localized `INVALID_QUOTA` / `DUPLICATE_MAILBOX_ID`).
     - `drive-limits.service.test.ts`, `drive-limits.routes.test.ts`, `pool.routes.test.ts`: asserts `hasOverride: boolean`, unchanged `limitBytes: null`, idempotent `204` on `DELETE`, `422` on invalid `limit`/`days`/unknown query params, and localized `TENANT_REQUIRED`.
   - **W8 (Platform Starter Seed — Q7):**
     - `prisma/seed/platform.seed.test.ts`: asserts create-if-missing (`update: {}`) on every `kbArticle` and `announcement` upsert, valid slug regex (`^[a-z0-9]+(?:-[a-z0-9]+)*$`), distinct `ar`/`en` slugs, column-length limits, non-empty CHECK compliance, Starter-only exact count, and `endsAt: null`.
   - **W12 (Fail-Closed Media Server & Audit §9 Coverage — Q8):**
     - `src/integrations/media-server/media-server.test.ts`: proves `MEDIA_SERVER_PROVIDER=real` throws fail-closed instead of silently instantiating `FakeMediaServer`.
     - Offline route/service regression verification across all 16 Audit §9 endpoints (`DELETE /invitations/:userId`, `DELETE /mail/mailboxes/:id`, `PUT /mail/mailboxes/quotas`, `POST /mail/mailboxes/import`, `POST /domains/temporary`, `POST /billing/checkout/addons`, `POST /billing/invoices/:id/pay`, `POST /billing/addons/:subscriptionAddonId/remove`, `POST /billing/subscriptions/:id/change`, `cancel-offer/accept`, `update-card`, `cancel`, `POST /tenants/ownership-transfers/:id/confirm`, `POST /support/tickets/:id/csat`, `GET /platform/onboarding-tasks`, `POST /auth/select-address`).

### 12.2 Checks Explicitly Blocked in Stage 2 (Deferred to Separately Approved Gates)
- **Pre-PR Verification Gate (Mandatory due to Q1.1 migration + W8 seed):** `prisma migrate deploy` (apply explicit account-linking migration on authorized non-prod DB), `prisma generate`, `npm run db:seed` (Starter KB + announcement), and real MySQL/Redis integration tests (`npm run test:integration:real`).
- **Stage 4 Live HTTP E2E (Separate Approval):** Live staging execution for real DNS (`DNS_RESOLVER=public`), Kashier sandbox webhook, Ceph/S3 export download, and sandbox execution of the 16 Audit §9 write routes with manifest cleanup.
- **Deferred External Vendor Work (Outside This PR per Q8):** Real Stalwart email delivery (`emailSent=true`) & 28-method `MailServer`, Egypt SFU/TURN media tokens, `MessagingAppSender`, and Kashier `chargeSavedCard`.

---

## 13. Documentation Deliverables (Stage 2 Only — None Created in Stage 1)

1. **`docs/postman/Mail-Real all team.postman.json`:** Surgical updates for all added/modified endpoints (`GET /api/v1/me/accounts`, link/unlink if confirmed in `N1`, `POST /api/v1/auth/switch-account`, `PATCH /api/v1/users/:id/{status,role}`, `POST /api/v1/domains/:id/verify`, `GET /api/v1/audit`, `POST /api/v1/support/tickets`, `POST/PATCH/PUT /api/v1/mail/mailboxes*`, `GET/PUT/DELETE /api/v1/storage/drive-limits*`), sanitized examples, validated as valid JSON. **(No OpenAPI file created per Q4.)**
2. **`AGENT/PR/workspace-hardening-and-staging-integrations.md`:** Full 10-section PR description (no links to `IMPLEMENTATION_PLAN.md`; explicit Production-Readiness Notice covering Q1.1 prepared migration and Q8 deferred Stalwart/SFU/MessagingApp items).
3. **`AGENT/features/workspace-hardening-and-staging-integrations/IMPLEMENTATION_REPORT.md`:** Full report including the 4 mandatory history sections (`Questions & Answers`, `Problems Encountered & Resolutions`, `Decisions & Changes History`, `All Changes & Modifications History`).
4. **`AGENT/features/workspace-hardening-and-staging-integrations/HANDOFF.md`:** Updated at every stage/boundary with verified Git state, approvals, and test results.
5. **`AGENT/api/testing/workspace-hardening-api.md`:** Detailed contracts covering W1–W7, `reasonCode` catalog, `INSUFFICIENT_ROLE` vs `FORBIDDEN { action, userRole }`, and `drive-limits` **effective limit vs override** (`limitBytes: null` + `hasOverride`) documentation.
6. **`AGENT/project-context/` updates:** Update `API_ARCHITECTURE.md`, `AUTHENTICATION_AND_SECURITY.md`, `DATABASE_ARCHITECTURE.md`, `EXTERNAL_INTEGRATIONS.md`, and `KNOWN_LIMITATIONS_AND_RISKS.md`.

---

## 14. Implementation Order and Dependencies

1. **Step 1 — Core Error, Localization & Auth Guard Infrastructure (W6 / Q5 prerequisite):**
   - Update `error-codes.ts`, `messages.{en,ar}.ts`, `error-handler.ts` (`reasonCode` preservation), and `require-role.ts`.
   - Prove `ar`/`en` `reasonCode` identity with `error-handler.test.ts` and `require-role.test.ts`.
2. **Step 2 — P1 Self-Disable Fix, Accurate Seat Quotas & Guard Parity (W1, W3, W6 / Q2, Q5, `N3`):**
   - Update `entitlement.service.ts` (`assertBelowLimit` enriched details), `user.repository.ts`, `user.service.ts` (self-disable block, `L0 → L5` locking, `deleted`/`invited` → `409`), `invitation.repository.ts`, `invitation.service.ts` (expired-invite exclusion + resend seat-limit guard), `ownership-transfer.service.ts`, and billing controller `TENANT_REQUIRED` normalization.
3. **Step 3 — P1 Explicit Account-Linking Migration & Switcher (W2 / Q1, `N1`, `N2`):**
   - Author Prisma schema + hand-written MySQL migration + `prisma/README.md` + `PLATFORM_GLOBAL_MODELS` entry (parameterized `Prisma.sql` access).
   - Implement `GET /api/v1/me/accounts`, link/unlink endpoints (per `N1`), and `POST /api/v1/auth/switch-account` with `Q1.2` 2FA/`!FORCED_RESET!` parity, sorted `L5` locking, session revocation, cookie rotation, and dual-tenant audits.
4. **Step 4 — Worker-Backed Domain Verify Semantics & Claim-Redaction Fix (W4 / Q3, `N4`):**
   - Update `DomainService.verifyDomain` with claim redaction and 4-state contract (`200` retry queued, `409 DOMAIN_VERIFICATION_PENDING`, `409 DNS_RECORDS_MISSING`, `409` already verified) + worker enqueue-failure tests.
5. **Step 5 — Envelope & Cross-Endpoint Validation Hardening (W5, W7 / Q4, Q6, `N5`, `N6`):**
   - Update `GET /api/v1/audit` (additive top-level `items`/`nextCursor`) and `POST /api/v1/support/tickets` (`201 { success: true, data: { ticket, messages: [initialMessage] } }`).
   - Tighten `quotaBytesInputSchema` (`POST`/`PATCH`/`PUT`), duplicate `mailboxId` guard, `.strict()` schemas, `drive-limits` (`hasOverride`, `204`, `422` query validation), and `pool.schemas.ts`/`invitation.schemas.ts` (per `N6`).
6. **Step 6 — Starter Platform Seed Source (W8 / Q7, `N9`):**
   - Add Starter bilingual KB articles + 1 active announcement (`update: {}`) to `prisma/seed/platform.seed.ts` and update `prisma/seed/platform.seed.test.ts` (do NOT execute `db:seed`).
7. **Step 7 — Staging Config Hygiene, Fail-Closed Media Server & Audit §9 Coverage (W12 / Q8):**
   - Update `.env.example` (`DNS_RESOLVER`), fix `MEDIA_SERVER_PROVIDER=real` fail-closed bug in `src/integrations/media-server/index.ts`, and verify/add offline Jest coverage for all 16 Audit §9 endpoints (zero `nodemailer`/SMTP/Stalwart code).
8. **Step 8 — Offline Verification, Postman & Documentation Deliverables (Stage 2 Exit):**
   - Run `npx prisma validate`, `npm run check:circular`, `npm run typecheck`, `npm run lint`, `npm run build`, and all affected Jest suites.
   - Update `docs/postman/Mail-Real all team.postman.json` (validate JSON), write `IMPLEMENTATION_REPORT.md`, `AGENT/PR/workspace-hardening-and-staging-integrations.md`, `AGENT/api/testing/workspace-hardening-api.md`, `AGENT/project-context/*`, and `HANDOFF.md`.
   - **STOP** for review, separately approved **Pre-PR Verification Gate** (`migrate deploy` + `prisma generate` + `db:seed` + real DB tests), optional **Stage 4** live HTTP E2E, and separately approved **Stage 3** Git Publish.

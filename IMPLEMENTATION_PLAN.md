# Implementation Plan — Workspace Hardening, Contract Alignment & Staging Integrations (W1–W8, W12)

**Feature Folder:** `AGENT/features/workspace-hardening-and-staging-integrations/`
**Workflow Stage:** Stage 1 — Review & Implementation Planning (**Revision 3** — All `Q1–Q8` and `N1–N9` Decisions Recorded; Remaining Micro-Rules `O1–O2` & Starter Copy Surfaced for Final Confirmation; **NOT Authorized for Stage 2 Yet**)
**Verified Repository Baseline:**
- Current local branch: `feat/review-day3-billing-catalog` (`HEAD` = `4ed5328`, clean working tree)
- Current `origin/main`: `be25471` (includes PR #123 `be/ahmed/dns-test-developer-product-gate` and PR #124 `qa/custom-domain-and-dns`, both merged after the `af3eecc` live baseline)
- Target feature branch: *To be created from freshly fetched `origin/main` using the exact branch name provided by the user upon explicit Stage 1 approval.*

---

## 1. Scope, Requirements, and Acceptance Criteria

### 1.1 Business & Technical Scope (Fully Locked to Q1–Q8 & N1–N9)
Remediate confirmed security, authorization, seat-quota, domain-verification, API-envelope, validation, starter platform-seed, and staging-configuration issues surfaced during Workspace live HTTP testing (`240/240` baseline on `main @ af3eecc` + account-switch & self-disable probes), aligned with `origin/main @ be25471`:

| ID | Priority | Approved Scope (`Q1–Q8` + `N1–N9`) | Target Routes / Modules |
|---|---|---|---|
| **W1** | P1 | Prevent admin/owner self-disable (`actor.userId === targetId` → `403 FORBIDDEN` with `details.reasonCode = "SELF_STATUS_CHANGE_FORBIDDEN"`) | `PATCH /api/v1/users/:id/status` (`src/modules/identity/users/`) |
| **W2** | P1 | **Group-based explicit account-linking (`Q1.1` + `N1-A`):** `account_link_groups` + `account_link_members` (company accounts only; Viewers excluded); authenticated `POST /api/v1/me/accounts/link` (verify target credentials + 2FA; reject existing group merges with `409 ACCOUNT_ALREADY_LINKED`), `DELETE /api/v1/me/accounts/:userId/link`, `GET /api/v1/me/accounts`, and `POST /api/v1/auth/switch-account` (`{ userId, totpCode? }` per `N2-A` — verify TOTP against target secret, preserve old session on failure, never log TOTP, atomic session replacement + cookie rotation + dual-tenant audit per `Q1.4`, returning `{ role, product, companyKind, redirectTo }` per `Q1.3`) | `prisma/schema/identity.prisma`, hand-written migration, `src/core/logger/logger.ts`, `src/modules/identity/me/`, `src/modules/identity/auth/` *(remaining lifecycle details `O1` flagged below)* |
| **W3** | P2 | **Consistent seat-limit enforcement (`Q2` Option 2A + `N3-B`):** Effective seats = `active` users + unexpired pending invitations (`expiresAt > now`, excluding `expiresAt <= now`) under `mailboxes.max` (no `users.max`); reject `deleted → active` & `invited → active` on `PATCH /users/:id/status` (`409`); guard expired-invite `POST /invitations/:userId/resend` (`L0` lock + `mailboxes.max`); align `POST /api/v1/mail/mailboxes` (`L0 → L1 → L2` + unified seat count); audit & guard `POST /invitations/:token/accept` against concurrent/downgrade seat-limit bypasses under `L0`; enrich `403 PLAN_USER_LIMIT_REACHED` with `{ key: "mailboxes.max", limit, current, invited }` | `PATCH /api/v1/users/:id/status`, `POST /api/v1/invitations`, `POST /api/v1/invitations/:userId/resend`, `POST /api/v1/invitations/:token/accept`, `POST /api/v1/mail/mailboxes`, `src/modules/billing/entitlements/` |
| **W4** | P2 | **Worker-driven DNS verify contract (`Q3` Option 3A + `N4-A`):** Fix claim redaction across every `verifyDomain` path (`TXT_VERIFY` only when `isUnverifiedClaim`); `failed` → `200` with `{ verificationState: "retry_queued", queued: boolean }` reflecting actual enqueue outcome; `pending` or `lastCheckedAt === null` → `409 DOMAIN_VERIFICATION_PENDING`; worker-checked `verifying`/`degraded` (`lastCheckedAt !== null`) → `409 DNS_RECORDS_MISSING` with `verificationState: "checked"`, `lastCheckedAt`, and **all records the caller is authorized to see** (not only incorrect ones); `verified` → `409 DOMAIN_ALREADY_ACTIVE` (or `CONFLICT` with `reasonCode: "DOMAIN_ALREADY_VERIFIED"`) | `POST /api/v1/domains/:id/verify` (`src/modules/domains/`) |
| **W5** | P3 | Non-breaking top-level `items` + `nextCursor` on `GET /api/v1/audit` (keeping `data: { items, nextCursor }`); align `POST /api/v1/support/tickets` (`Q4` Option 4A + `N5-A` lockstep) to `201 { success: true, data: { ticket, messages: [initialMessage] } }` (verified from code); update Postman & contract tests; **no OpenAPI file created** | `GET /api/v1/audit`, `POST /api/v1/support/tickets` |
| **W6** | P3 | Machine-readable `details.reasonCode` parity (`Q5` + `N7-A`): exempt `"reasonCode"` from `errorHandler` prose translation; preserve all existing authorization rules (no new restrictions); `requireRole("owner")` returns `code: "INSUFFICIENT_ROLE"` + `details.reasonCode: "OWNER_REQUIRED"`; add canonical `reasonCode` across user status/role, ownership transfers, and billing guards; prove `reasonCode` is byte-for-byte identical in `ar` and `en` while `message`/`details.reason` differ per language | `src/core/http/error-handler.ts`, `src/core/auth/require-role.ts`, `PATCH /users/:id/{status,role}`, `POST /tenants/ownership-transfers`, `GET /billing/*` |
| **W7** | P3 | **Cross-endpoint validation consistency (`Q6` + `N6-A`):** Strict `z.number().int().positive().max(Number.MAX_SAFE_INTEGER)` across `POST`, `PATCH`, `PUT` mailbox quota endpoints; reject duplicate `mailboxId` in `PUT /mail/mailboxes/quotas`; `.strict()` on all 7 identified schemas (`createMailboxSchema`, `createSharedMailboxSchema`, `updateMailboxQuotaSchema`, `bulkUpdateQuotasSchema`, `listDriveLimitsQuerySchema`, `largestFilesQuerySchema`, `historyQuerySchema`); remove silent query fallbacks in `drive-limits.schemas.ts` & `pool.schemas.ts` (`422` on invalid); `DELETE /storage/drive-limits/:userId` returns `204`; additive `hasOverride: boolean`; document **effective limit vs override** (`limitBytes: null` meaning unchanged); localize raw English `reason` in `drive-limits.controller.ts` & `support.controller.ts`; `mailQuotaGb` bound verified in `O2` | `POST/PATCH/PUT /api/v1/mail/mailboxes*`, `GET/PUT/DELETE /api/v1/storage/drive-limits*`, `GET /api/v1/storage/drive/largest-files`, `GET /api/v1/storage/pools/history`, `POST /api/v1/invitations`, `src/modules/platform/support/support.controller.ts` |
| **W8** | P3 | **Starter platform seed (`Q7` + `N9`):** 4 core topics × 2 locales = 8 production-safe published KB articles (`all`, `workspace`, `send`) + 1 bilingual welcome announcement (`audience: "all"`, `endsAt: null`, `update: {}`) in `prisma/seed/platform.seed.ts` — strictly create-if-missing, no QA placeholders, no unimplemented feature promises | `prisma/seed/platform.seed.ts`, `prisma/seed/platform.seed.test.ts` |
| **W12** | P2 | **In-PR scope (`Q8` Option 8A + `N8`):** `.env.example` / `DNS_RESOLVER` hygiene, fail-closed `MEDIA_SERVER_PROVIDER=real` fix, and offline Jest coverage across all 16 Audit §9 endpoints. **Explicitly Deferred (NOT in this PR):** Stalwart email sending & 28-method `MailServer` (no `nodemailer`, no SMTP adapter, no Stalwart HTTP API), SFU/TURN `MediaServer`, `MessagingAppSender`, Kashier `chargeSavedCard`, and live Stage 4 E2E | `src/config/env.ts`, `.env.example`, `src/integrations/media-server/index.ts`, Audit §9 offline test suites |

### 1.2 Acceptance Criteria (Aligned Across Q1–Q8 & N1–N9 — Zero Contradictions)
1. **W1 & W3:** Admin/owner self-disable returns `403 FORBIDDEN` with `details.reasonCode = "SELF_STATUS_CHANGE_FORBIDDEN"` (identical across `ar`/`en`); `deleted → active` and `invited → active` return `409`; seat limits (`mailboxes.max`, no `users.max`) consistently enforce `active + unexpiredInvited < limit` across user reactivation, invitation creation, expired-invite resend, `POST /api/v1/mail/mailboxes`, and concurrent/downgrade invitation acceptance; `403 PLAN_USER_LIMIT_REACHED` includes `{ key: "mailboxes.max", limit, current, invited }`.
2. **W2:** Group-based account-linking Prisma schema + hand-written MySQL migration (`account_link_groups`, `account_link_members`) are prepared; `POST /api/v1/me/accounts/link` verifies target credentials + 2FA and rejects existing-group merges (`409 ACCOUNT_ALREADY_LINKED`); `DELETE /api/v1/me/accounts/:userId/link` unlinks cleanly; `GET /api/v1/me/accounts` lists eligible linked company accounts (Viewers/disabled/deleted/invited/blocked excluded); `POST /api/v1/auth/switch-account` validates optional `totpCode` against target's secret (never logging `totpCode`, keeping old session alive on any error), revokes old session + rotates HttpOnly cookies atomically on success, audits both tenants, and returns `{ role, product, companyKind, redirectTo }`.
3. **W4, W5, W6, W7:** `POST /api/v1/domains/:id/verify` enforces claim redaction on every response path, returns `200 { ..., verificationState: "retry_queued", queued }` on `failed` (with `queued: false` if enqueue fails), `409 DOMAIN_VERIFICATION_PENDING` when pending or `lastCheckedAt === null`, `409 DNS_RECORDS_MISSING` (with `verificationState: "checked"`, `lastCheckedAt`, and **all authorized records**) only after an actual worker check, and `409 DOMAIN_ALREADY_ACTIVE` (or `CONFLICT` + `reasonCode: "DOMAIN_ALREADY_VERIFIED"`) when verified. `GET /api/v1/audit` exposes both `data.{items,nextCursor}` and top-level `{items,nextCursor}`; `POST /api/v1/support/tickets` returns `201 { success: true, data: { ticket, messages: [initialMessage] } }` (no OpenAPI file); `details.reasonCode` is identical in `ar` and `en` while messages differ (including `OWNER_REQUIRED` on `requireRole("owner")`); all mailbox quota (`POST`/`PATCH`/`PUT`) & storage query endpoints enforce strict `422` validation (rejecting strings, `"0"`, duplicates, unknown keys, invalid `limit`/`days`), `drive-limits` keeps `204` on `DELETE` and `limitBytes: null` semantics with additive `hasOverride`.
4. **W8:** Starter production-safe bilingual KB articles (8 rows) and 1 welcome announcement (`audience: "all"`, `endsAt: null`, `update: {}`) are prepared in `prisma/seed/platform.seed.ts` and verified by `platform.seed.test.ts` (seed execution gated to Pre-PR Verification Gate / Stage 4).
5. **W12 (Reconciled per Q8 & N8):** Zero new npm packages; no Stalwart/SMTP/`nodemailer`, SFU/TURN, MessagingApp, Kashier `chargeSavedCard`, or live Stage 4 work in this PR; `.env.example` / `DNS_RESOLVER` hygiene, fail-closed `MEDIA_SERVER_PROVIDER=real`, and offline Jest coverage for all 16 Audit §9 endpoints pass alongside `npx prisma validate`, `npm run check:circular` (`0` cycles), `npm run typecheck`, `npm run lint`, and `npm run build`.

---

## 2. Review Findings and Relevant BRD / Schema Lesson References

### 2.1 BRD, Auth Proposal & Schema Lesson References
- **BRD `BR-01`:** Single `owner` per tenant (`users.owner_tenant_id` STORED generated col + `UNIQUE`); owner cannot be disabled or demoted via `/users/:id/{role,status}`.
- **BRD `BR-03` & `BR-12`:** Trial allows 2 users (`trial.entitlements["mailboxes.max"] = "2"`); disabled/deleted users are not billed next cycle; `mailboxes.max` is the sole canonical seat entitlement key.
- **BRD `BR-21`:** All role, status, security, linking/switching, storage, domain, and billing mutations write `audit_log` rows with explicit `tenantId`.
- **BRD `BR-26`:** Stalwart MTA/mailer, SFU/TURN, WhySMS, Ceph/MinIO, and team messaging must reside in Egypt.
- **BRD §6.1 (`FR-DOM-02`, `FR-DOM-03`, `FR-DOM-07`):** DNS records show per-record status (`ok`/`missing`/`wrong`) and localized reasons; unverified claims (`ownershipProofRequired: true`) expose ONLY `TXT_VERIFY`.
- **BRD §7 (`FR-STO-01`, `FR-STO-05`) & `FR-MBX-03`:** Optional per-user drive limit (`limit_bytes > 0` CHECK); absence of row (`limitBytes: null`) means no override (shared tenant Drive pool applies); mailbox quota hard ceiling is the tenant's mail storage pool `totalBytes`.
- **BRD §15, §16, §34 (`L-11`):** Bilingual (`ar` + `en`) KB articles (`slug` globally `UNIQUE`) and announcements (`id` PK only), both with non-empty `CHECK` constraints and `deleted_at`.
- **BRD §25, §26 & `FR-VWR-05`:** Role permission matrix, account-status tiers, and Viewer isolation (`users_account_tenant_role_chk`: Viewers have `tenant_id = NULL`, `role = NULL`, `phone = NULL`).

### 2.2 Verified Source-Code Evidence (Fresh Audits 1 & 2)
1. **W1 & W3 (`user.service.ts`, `invitation.service.ts`, `invitation.repository.ts`, `mailbox.service.ts`, `entitlement.service.ts`):**
   - `user.service.ts:167, 187`: `findRawUser` is outside `$transaction`; `user.role === "admin" && userId !== ctx.actor.userId` enables admin self-disable; line 203 fails to reject `deleted`/`invited` → `active`.
   - `user.repository.ts:304-315` & `invitation.repository.ts:256-267`: count `status IN ("invited", "active")` without checking `expiresAt > now`.
   - `invitation.service.ts:697-739`: `resendInvitation` extends `expiresAt` on expired invites with NO `L0 tenants` lock and NO `mailboxes.max` check.
   - `invitation.service.ts:544-582` & `invitation.repository.ts:593-617`: `acceptInvitation` already locks `L0 tenants` (`lockTenantRow`) and verifies `invitation.expiresAt > now` & `user.status === "invited"` inside `$transaction`, **but** does NOT re-check `activeUsers < mailboxes.max` before flipping `invited → active` (vulnerable if a plan downgrade / override expiry / concurrent race reduced `mailboxes.max` after invite creation).
   - `mailbox.service.ts:570-632`: `createMailbox` (`POST /api/v1/mail/mailboxes`) creates an invited employee user + mailbox, locks `L1 domains` → `L2 storage_pools` (missing `L0 tenants`), and checks `countActiveUserMailboxes` (ignoring non-mailbox active users and unexpired pending invitations).
   - `entitlement.service.ts:415-426`: `assertBelowLimit` returns only `{ key, limit }`.
2. **W2 / N2 Logger Redaction Audit (`src/core/logger/logger.ts:77, 85-106`):**
   - `totpCode` is in `COMMON_SENSITIVE_KEYS` (generates `totpCode` and `*.totpCode`), **but is NOT in `NESTED_SENSITIVE_KEYS` (`*.*.totpCode`, `*[*].totpCode`) or `req.body.totpCode`**. Must add `"totpCode"` to `NESTED_SENSITIVE_KEYS` and `"req.body.totpCode"` to `BASE_REDACT_PATHS` so submitted TOTP codes can never leak at any nesting depth!
3. **W4 (`domain.service.ts:269-286, 592-662`, `dns-check.service.ts:353-358, 478`):**
   - Newly created domains start with `status: "pending"`, `lastCheckedAt: null`, and all `domain_dns_records` rows initialized to `status: "missing"`, `checkedAt: null`. Only the `dns-verify` worker sets `lastCheckedAt` and record `checkedAt`.
   - `domain.service.ts:661` hardcodes `redactNonVerificationRecords = false` (claim redaction leak on retry).
   - `messages.en.ts:514`: `DOMAIN_ALREADY_VERIFIED` says `"This domain is already verified by another account."` — unsuitable for same-tenant already-verified domains.
4. **W5 (`support.service.ts:125-140`, `support.repository.ts:31-35, 195-209`, `support.controller.ts:25`):**
   - `SupportTicketService.create()` always creates 1 initial `TicketMessage` (`isInternalNote: false`) in the same TX, and `createMessage()` already returns strictly `CustomerTicketMessageRow = { id, body, createdAt }`.
   - Repo-wide doc search (`docs/**/*.md`, `AGENT/**/*.md`) found **zero** mobile or external third-party clients referencing `POST /api/v1/support/tickets` (only Customer Web FE + Postman). External repos outside this workspace cannot be inspected here and should be confirmed by Product/FE before lockstep rollout.
5. **W6 (`error-handler.ts:21-52`, `require-role.ts:28-48`, `ownership-transfer.service.ts:93-95`, billing/storage/support controllers):**
   - `localizeDetailValues()` overwrites any string value in `details` matching an `ERROR_CODES` key with prose — must skip `"reasonCode"`.
   - Billing controllers (`invoice`, `payment`, `subscription`, `wallet`), `drive-limits.controller.ts:14`, and `support.controller.ts:25` contain raw unlocalized English `reason` strings.
6. **W7 (`mailbox.schemas.ts`, `mailbox.service.ts:1232, 1285-1322`, `drive-limits.schemas.ts`, `pool.schemas.ts`, `invitation.schemas.ts:71-77`, `setting.schemas.ts`, `mailbox.invitation.ts:73-76`):**
   - `quotaBytesInputSchema` accepts `"0"` via regex `/^\d+$/` (bypassing `.positive()`), lacks `.max(Number.MAX_SAFE_INTEGER)`, and `"INVALID_QUOTA"` is unregistered.
   - `PUT /api/v1/mail/mailboxes/quotas` lacks duplicate `mailboxId` validation, causing `targetNewQuotaSum` double-counting vs `targetOldQuotaSum` single-counting.
   - Missing `.strict()` on all 7 identified schemas; silent fallbacks on `drive-limits.schemas.ts` (`pageLimit`) and `pool.schemas.ts` (`days`).
   - **CRITICAL N6.4 VERIFICATION (`setting.schemas.ts` lines 1–326, `platform.seed.ts`, `mailbox.invitation.ts:73-76`):** **NO existing `platform_settings` key defines a maximum `mailQuotaGb`!** `mailbox.invitation.ts:73-76` explicitly documents that `mailQuotaGb` is intentionally NOT capped by `mail.storage_gb_per_user` (which is only the default quota) — its authoritative business ceiling is `storage_pools.total_bytes`, while the MySQL column `user_invitations.mail_quota_gb` is a signed 32-bit `INT` (max `2,147,483,647`). Flagged in **`O2`** below so we do NOT hardcode or invent an unapproved limit!
7. **W8 (`platform.seed.ts`, `platform.seed.test.ts:15-26`, `seed.test.ts`):**
   - `platform.seed.ts` runs in all environments (including production); `platform.seed.test.ts:15-26` needs `kbArticle` & `announcement` mocks added to `createFakePrisma()`.

---

## 3. Confirmed Decision Log (`Q1–Q8`, `N1–N9`) & Remaining Open Rules (`O1–O2`)

### 3.1 Final Confirmed Decisions Log (`Q1–Q8` + `N1–N9`)

| ID | Status | Final Confirmed Decision |
|---|---|---|
| **Q1.1 + N1** | **Confirmed** | **N1-A:** Group tables (`account_link_groups` + `account_link_members`) for company accounts only (Viewers excluded); `POST /api/v1/me/accounts/link` (verify target credentials + 2FA; reject existing group merges with `409 ACCOUNT_ALREADY_LINKED`); `DELETE /api/v1/me/accounts/:userId/link`; `GET /api/v1/me/accounts`; `POST /api/v1/auth/switch-account`. *(4 specific group lifecycle rules documented & flagged in `O1`.)* |
| **Q1.2 + N2** | **Confirmed** | **N2-A:** `POST /api/v1/auth/switch-account` accepts `{ userId, totpCode? }`; verify TOTP against **target account's secret** (never caller's); never log `totpCode`; missing TOTP on 2FA-enabled target → `403 TWOFA_REQUIRED` (preserve old session); wrong TOTP → `401 CODE_WRONG` (rate-limited, preserve old session); mandatory unconfigured 2FA → `403 TWOFA_REQUIRED` (`reasonCode: "TWOFA_SETUP_REQUIRED"`); `!FORCED_RESET!` → `403 PASSWORD_RESET_REQUIRED`; exclude `deleted`/`disabled`/`invited` users & `deleted`/`blocked` tenants; allow `pre_domain` (`scope: "pre_domain"`); do not reuse login `twofa_challenge_token`. |
| **Q1.3** | **Confirmed** | Return `{ role, product, companyKind, redirectTo }` with `companyKind: "personal" \| "business"`, `product: "personal" \| "workspace" \| "send"`, `redirectTo: "/personal" \| "/onboarding/domain" \| "/send" \| "/workspace"`. |
| **Q1.4** | **Confirmed** | Atomically revoke old `UserSession` only when full switch succeeds, lock `L5 users` sorted ascending by `id`, reuse/upsert current session's `device` fingerprint on target without new-device SMS OTP, set fresh HttpOnly `access_token` + `session_token` cookies via `setCustomerSessionCookies`, clear transient cookies, write `auth.account_switched` audits on both source and target tenants. |
| **Q2 + N3** | **Confirmed** | **Option 2A + N3-B:** Unified seat count = `active` users + unexpired pending invitations (`expiresAt > now`, excluding `expiresAt <= now`) under `mailboxes.max` (no `users.max`); `PATCH /users/:id/status` rejects `deleted → active` (`409`) & `invited → active` (`409`); guard expired-invite `POST /invitations/:userId/resend` (`L0` lock + `mailboxes.max`); align `POST /mail/mailboxes` (`L0 → L1 → L2` + unified seat count); guard `POST /invitations/:token/accept` against concurrent/downgrade limit bypasses under `L0`; `403 PLAN_USER_LIMIT_REACHED` carries `{ key: "mailboxes.max", limit, current, invited }`. |
| **Q3 + N4** | **Confirmed** | **Option 3A + N4-A:** Worker-driven DNS only; fix claim redaction across every `verifyDomain` path (`TXT_VERIFY` only when `isUnverifiedClaim`); `failed` → `200` with `{ verificationState: "retry_queued", queued: boolean }` reflecting actual BullMQ enqueue result; `pending` or `lastCheckedAt === null` → `409 DOMAIN_VERIFICATION_PENDING`; worker-checked `verifying`/`degraded` (`lastCheckedAt !== null`) → `409 DNS_RECORDS_MISSING` with `verificationState: "checked"`, `lastCheckedAt`, and **all authorized records**; `verified` → `409 DOMAIN_ALREADY_ACTIVE` (or `CONFLICT` + `reasonCode: "DOMAIN_ALREADY_VERIFIED"`). |
| **Q4 + N5** | **Confirmed** | **Option 4A + N5-A:** Lockstep deployment; `POST /api/v1/support/tickets` returns `201 { success: true, data: { ticket, messages: [initialMessage] } }` (verified initial `CustomerTicketMessageRow` created in same TX); update Postman & contract tests; no compatibility header unless external uncoordinated client surfaces; **no OpenAPI file**. |
| **Q5 + N7** | **Confirmed** | **Proposed Q5 + N7-A:** Preserve existing authorization rules (no new restrictions); exempt `"reasonCode"` from `errorHandler` prose translation; `requireRole("owner")` returns `code: "INSUFFICIENT_ROLE"` + `reasonCode: "OWNER_REQUIRED"`; prove `reasonCode` identical in `ar`/`en` while messages localize. |
| **Q6 + N6** | **Confirmed** | **Q6.1 + Q6.2 + N6-A:** Strict `quotaBytes` validation on `POST`/`PATCH`/`PUT` mailbox endpoints; reject duplicate `mailboxId` in `PUT /mail/mailboxes/quotas`; `.strict()` on all 7 identified schemas; remove silent query fallbacks in `drive-limits.schemas.ts` & `pool.schemas.ts` (`422` on invalid); `DELETE /storage/drive-limits/:userId` returns `204`; additive `hasOverride: boolean`; document effective limit vs override (`limitBytes: null` unchanged); fix raw English reasons in `drive-limits.controller.ts` & `support.controller.ts`; `mailQuotaGb` upper bound flagged in `O2` (no platform setting exists today). |
| **Q7 + N9** | **Confirmed** | **Platform seed + Starter scope:** 4 core topics × 2 locales = 8 production-safe published KB articles (`all`, `workspace`, `send`) + 1 bilingual welcome announcement (`audience: "all"`, `endsAt: null`, `update: {}`) in `prisma/seed/platform.seed.ts`. Exact copy listed in §3.3 for verification. |
| **Q8 + N8** | **Confirmed** | **Option 8A (Stalwart deferred):** No Stalwart email/MTA, no `nodemailer`, no SMTP adapter, no Stalwart HTTP API, no SFU/TURN, no MessagingApp, no Kashier `chargeSavedCard`, no live Stage 4 E2E in this PR. In-scope: `.env.example` / `DNS_RESOLVER` hygiene, fail-closed `MEDIA_SERVER_PROVIDER=real`, and offline Audit §9 Jest coverage. |

### 3.2 Remaining Micro-Rules & Blockers Explicitly Surfaced (Not Assumed!)

Per your explicit instruction ("If any of these require a new business decision, flag it explicitly instead of assuming a rule" and "The maximum must come from the existing platform settings; do not hardcode or invent a new limit"), the following items are **explicitly surfaced** for confirmation before Stage 2:

#### `O1` — **[Decision Required]** N1 Account-Link Group Lifecycle Rules (5 Explicit Questions)
1. **Can a user belong to more than one group?**
   - **Already Resolved by `N1-A` (`UNIQUE(user_id)`):** **No.** `account_link_members.user_id` has a `UNIQUE` constraint, enforcing at most 1 group per user and backing `409 ACCOUNT_ALREADY_LINKED`.
2. **Can the currently authenticated account unlink itself (`DELETE /api/v1/me/accounts/:userId/link` where `:userId === actor.userId`)?**
   - **Options:** *(O1-2A — Recommended)* **Yes** — any member of the group can unlink themselves OR another member of the same group (self-service security hygiene so a user can always leave a cluster without logging into a second account). *(O1-2B)* Only allow unlinking *other* members (self-unlink returns `403`).
3. **When a member is unlinked, what happens to their existing active sessions?**
   - **Options:** *(O1-3A — Recommended)* **Remove only the link row (`account_link_members`) and write `auth.account_unlinked` audit; leave the unlinked account's existing sessions intact** (unlinking severs future switching between accounts, not the user's independent session in that workspace). *(O1-3B)* Revoke active sessions of the unlinked target user.
4. **When unlinking leaves a group with only 1 remaining member (singleton group), is the group dissolved or retained?**
   - **Operational Impact:** If a 2-member group `(A, B)` retains a 1-member group `(A)` after `B` unlinks, `A` still occupies `UNIQUE(user_id)` in `account_link_members` — causing any future attempt by `C` to link `A` to fail with `409 ACCOUNT_ALREADY_LINKED` even though `A` has no linked accounts!
   - **Options:** *(O1-4A — Recommended)* **Dissolve atomically when remaining members `<= 1`** (delete remaining member row + `account_link_groups` row inside the same unlink TX, and during hard-delete purge cleanup). *(O1-4B)* Retain singleton group *(requires explicitly relaxing `409 ACCOUNT_ALREADY_LINKED` when a user's existing group has size 1)*.
5. **How are disabled and soft-deleted / hard-deleted members handled?**
   - **Disabled (`status = 'disabled'` or `tenant.status = 'blocked'`):** Hidden from `GET /api/v1/me/accounts` and rejected (`404`) on `switch-account` (already locked by `Q1.2`); link row stays dormant so admin re-enable restores switcher visibility without re-linking.
   - **Hard-deleted (Tenant Final Purge):** `account_link_members.user_id` FK uses `ON DELETE CASCADE` (with singleton-group cleanup in purge), so Tenant Final Purge never fails with FK errors.
   - **Soft-deleted (`status = 'deleted'` or `tenant.status = 'deleted'`):** Hidden from `GET /api/v1/me/accounts` and rejected (`404`) on `switch-account`. **Confirm:** *(O1-5A — Recommended)* Keep link row dormant during soft-delete recovery window (restorable if account is recovered via `deleted-account-recovery`, still unlinkable explicitly, cascade-deleted on hard purge) vs *(O1-5B)* Immediately delete the link row on soft-delete.

#### `O2` — **[Blocker / Decision Required]** N6.4 `mailQuotaGb` Upper Bound — No Existing Platform Setting Exists
- **Verified Codebase Fact:** Inspection of all 326 lines of [setting.schemas.ts](file:///c:/Users/mosta/Desktop/New%20folder%20(7)/mailreal-backend/src/modules/platform/settings/setting.schemas.ts), [platform.seed.ts](file:///c:/Users/mosta/Desktop/New%20folder%20(7)/mailreal-backend/prisma/seed/platform.seed.ts), and [mailbox.invitation.ts](file:///c:/Users/mosta/Desktop/New%20folder%20(7)/mailreal-backend/src/modules/mail/mailboxes/mailbox.invitation.ts#L73-L76) confirms:
  1. **Zero** existing `platform_settings` keys specify a max `mailQuotaGb` (`mail.storage_gb_per_user` is a plan entitlement defining the *default* per-user quota, NOT a maximum — `mailbox.invitation.ts:73-76` explicitly documents that `mailQuotaGb` is NOT capped by `mail.storage_gb_per_user`, and its authoritative business limit is `storage_pools.total_bytes`).
  2. However, `user_invitations.mail_quota_gb` is a MySQL signed 32-bit `INT` (`MAX = 2,147,483,647`), so values `> 2,147,483,647` bypass Zod's `z.number().int().positive()` today and risk Prisma/MySQL overflow errors.
- **Options (we will NOT hardcode or invent a business limit without your explicit choice):**
  - **Option O2-A (Recommended — Zero Invented Business Limit):** Keep `storage_pools.total_bytes` (`validateInvitationMailQuotaInTx`) as the sole business ceiling, and cap `mailQuotaGb` in `invitation.schemas.ts` strictly at the **MySQL signed 32-bit `INT` physical column ceiling (`2_147_483_647`)** (technical DB-type guard only, not a business limit).
  - **Option O2-B (New Platform Setting):** Introduce a new `platform_settings` key (e.g., `mail.max_mailbox_quota_gb` — nullable positive integer, seeded create-if-missing in `platform.seed.ts` and validated in `setting.schemas.ts`) and enforce it inside `invitation.service.ts` when non-null (alongside `storage_pools.total_bytes`).

#### `O3` — **[Clarification / Copy Verification]** N9 Exact Production-Safe Starter Platform Seed Content
Per N9 ("Verify the exact article titles and Arabic/English content. Ensure the content is production-safe. Do not include QA placeholders or promise features that do not exist"), below is the exact proposed Starter set (8 KB articles + 1 announcement, all describing strictly implemented platform capabilities — **no** Stalwart/real-email promises, **no** QA placeholders):

- **4 Core Topics × 2 Locales = 8 Published KB Articles (`publishedAt: 2026-01-01T00:00:00.000Z`, `update: {}`):**
  1. `getting-started-ar` (`ar`, `all`): **«البدء مع Mail Real»** / `getting-started-en` (`en`, `all`): **"Getting Started with Mail Real"** — Account overview, workspace roles (`owner`, `admin`, `billing`, `developer`, `member`), and navigating Workspace & Send.
  2. `connect-custom-domain-ar` (`ar`, `workspace`): **«ربط والتحقق من النطاق المخصص (DNS)»** / `connect-custom-domain-en` (`en`, `workspace`): **"Connecting and Verifying Your Custom Domain (DNS)"** — Adding a domain, publishing TXT/MX/SPF/DKIM/DMARC records, and checking verification status.
  3. `manage-mailboxes-and-quotas-ar` (`ar`, `workspace`): **«إدارة المستخدمين وصناديق البريد وحصص التخزين»** / `manage-mailboxes-and-quotas-en` (`en`, `workspace`): **"Managing Users, Mailboxes, and Storage Quotas"** — Inviting employees, managing user roles/status, and adjusting mailbox & Drive storage limits within plan pools.
  4. `send-api-getting-started-ar` (`ar`, `send`): **«إعداد واجهة إرسال البريد للمطورين (Send API)»** / `send-api-getting-started-en` (`en`, `send`): **"Getting Started with the Mail Real Send API"** — Adding a Send domain, creating scoped API keys (`send_only` / `full`), and reviewing delivery logs & suppressions.
- **1 Active Bilingual Announcement (`id: "30000000-0000-4000-8000-000000000001"`, `audience: "all"`, `startsAt: 2026-01-01T00:00:00.000Z`, `endsAt: null`, `update: {}`):**
  - `titleAr`: **«مرحبًا بك في Mail Real»** / `bodyAr`: **«تعرّف على أدلة الإعداد السريع في مركز المساعدة لربط نطاقك وإدارة فريقك وحصص التخزين بسهولة.»**
  - `titleEn`: **"Welcome to Mail Real"** / `bodyEn`: **"Explore our Help Center guides to connect your domain, manage team members, and configure storage quotas."**

#### `O4` — **[External Verification Note]** N5 Mobile / External Callers of `POST /api/v1/support/tickets`
- Verified within this repository (`docs/`, `AGENT/`, `src/`): zero mobile or third-party external callers are documented; only the coordinated Web Frontend and Postman collection consume `POST /api/v1/support/tickets`. Please confirm whether any separate mobile/external repository outside this workspace depends on the old `data.id` shape prior to Stage 2 lockstep rollout.

---

## 4. Existing Functionality and Components to Reuse

- **Error & Localization Pipeline:** `AppError`, `ERROR_CODES`, `MESSAGES_AR`, `MESSAGES_EN`, `errorHandler` (`src/core/http/error-handler.ts`).
- **Auth, Cookies, CSRF, TOTP & Permissions:** `requireAuth`, `requireAuthAllowPreDomain`, `requireRole` / `requirePermission`, `requireStatus`, `setCustomerSessionCookies`, `clearTransientAuthFlowCookies`, `cookieOriginGuard`, `verifyTotp` (`src/core/security/totp.ts`), `decrypt` (`src/core/security/crypto.ts`), `verifyPassword` (`src/core/security/password.ts`), `rateLimitByUser` / `rateLimitByIp`.
- **Logger Redaction:** `LOG_REDACT_PATHS` (`src/core/logger/logger.ts`) — extended with nested `totpCode` / `req.body.totpCode`.
- **Session, Identity & Seat Infrastructure:** `authRepository.createLoginSession` / `revokeSession`, `signAccessToken` / `signSessionToken`, `lockTenantRow`, `meRepository`, `auditService.record`, `tenantRepository.findActiveProductCodes`, `entitlementService.assertBelowLimit`, `wire-identity-deps.ts` (DI boundary so `mail` calls identity seat-counting without circular imports).
- **Domains & Support:** `DomainService.mapToDto`, `localizeDnsError`, `domainRepository.findVerifiedByName`, `supportRepository.createTicket` + `supportRepository.createMessage` (already returns `CustomerTicketMessageRow`).
- **Integrations & Seeding:** Existing `PublicDnsResolver`, `KashierGateway`, `s3Storage`, `whySmsSender`, `src/apps/worker.ts`, and create-if-missing `upsert({ ..., update: {} })` conventions in `prisma/seed/platform.seed.ts`.

---

## 5. Files / Modules to Create or Modify and Their Responsibilities

### Core Errors, Logger, HTTP, Tenant Scope & Auth Middleware
- `src/core/errors/error-codes.ts`, `messages.en.ts`, `messages.ar.ts` — Add bilingual codes: `DNS_RECORDS_MISSING` (`409`), `DOMAIN_VERIFICATION_PENDING` (`409`), `DOMAIN_ALREADY_ACTIVE` (`409`), `INVALID_QUOTA` (`422`), `DUPLICATE_MAILBOX_ID` (`422`), `SELF_STATUS_CHANGE_FORBIDDEN` (`403`), `OWNER_PROTECTED` (`403`), `OWNER_ROLE_IMMUTABLE` (`403`), `INVALID_STATUS_TRANSITION` (`409`), `ACCOUNT_ALREADY_LINKED` (`409`), `TWOFA_SETUP_REQUIRED` (`403`).
- `src/core/http/error-handler.ts` — Exempt `"reasonCode"` from `localizeDetailValues()` so `reasonCode` is byte-for-byte identical in `ar` and `en` while `message`, `details.reason`, and `details.fields[].message` localize.
- `src/core/auth/require-role.ts` — Add additive `details.reasonCode`: `"INSUFFICIENT_PERMISSION"` for permission-action failures; `"OWNER_REQUIRED"` when required roles are strictly `["owner"]` (preserving `code: "INSUFFICIENT_ROLE"` and zero new restrictions per `N7-A`), else `"INSUFFICIENT_ROLE"`.
- `src/core/logger/logger.ts` — Add `"totpCode"` to `NESTED_SENSITIVE_KEYS` and `"req.body.totpCode"` to `BASE_REDACT_PATHS` (`N2` security requirement).
- `src/core/db/tenant-scope.ts` — Register `AccountLinkGroup` and `AccountLinkMember` in `PLATFORM_GLOBAL_MODELS` (no `tenant_id`; strictly accessed via authenticated `user_id`).

### Prisma Schema & Migration (W2 — Q1.1 + N1-A)
- `prisma/schema/identity.prisma` — Add `AccountLinkGroup` (`account_link_groups`) and `AccountLinkMember` (`account_link_members`, `userId @unique`, FK `groupId CASCADE`, FK `userId CASCADE`, `addedByUserId SET NULL`).
- `prisma/migrations/<timestamp>_explicit_user_account_links/migration.sql` — Hand-written MySQL 8.0.16+ migration (`utf8mb4_0900_ai_ci`, PK/FK/UNIQUE constraints; **prepared ONLY in Stage 2, NEVER applied without Pre-PR Gate approval**).
- `prisma/README.md` — Document new tables, FK cascade rules, `PLATFORM_GLOBAL_MODELS` registration, and singleton-group dissolution rule (`O1`).

### Identity: Users, Invitations, Account Linking/Switcher, Ownership Transfer, Audit
- `src/modules/identity/users/user.service.ts` & `user.repository.ts`:
  - Reject self-status-change (`userId === ctx.actor.userId` → `403 FORBIDDEN { reason: "SELF_STATUS_CHANGE_FORBIDDEN", reasonCode: "SELF_STATUS_CHANGE_FORBIDDEN" }`).
  - Move `findRawUser` + `L5 users FOR UPDATE` inside `$transaction` (after `L0 tenants FOR UPDATE` on reactivation); reject `deleted → active` and `invited → active` (`409 INVALID_STATUS_TRANSITION`).
  - Use shared `countTenantSeatUsageInTx(tx, tenantId, now)` returning `{ active, invited, total }` (excluding expired invites `expiresAt <= now`) and pass `{ current: active, invited }` to `assertBelowLimit(tx, tenantId, "mailboxes.max", total, ...)`.
  - Add canonical `details.reasonCode` alongside localized `reason` in `updateUserStatus` and `updateUserRole`.
- `src/modules/identity/invitations/invitation.repository.ts`, `invitation.service.ts`, `invitation.schemas.ts`:
  - Use shared `countTenantSeatUsageInTx` in `createInvitation`.
  - **N3-B Fix 1 (`resendInvitation`):** When `pending.expiresAt <= now`, lock `L0 tenants FOR UPDATE` inside `$transaction`, recount `active + unexpiredInvited`, and enforce `assertBelowLimit(tx, tenantId, "mailboxes.max", total, { current: active, invited })` before extending `expiresAt`.
  - **N3-B Fix 3 (`acceptInvitation`):** Inside existing `L0 tenants FOR UPDATE` TX (`invitation.service.ts:546`), verify `activeUsers < mailboxes.max` before transitioning `invited → active` (prevents downgrade/override-expiry/concurrent acceptance bypasses with zero deadlock inversion).
  - **N6.4 (`invitation.schemas.ts`):** Apply `mailQuotaGb` upper bound per confirmed `O2` decision.
- `src/modules/identity/me/me.{routes,controller,service,repository}.ts` & `account-links.{repository,service,schemas}.ts`:
  - `GET /api/v1/me/accounts`: Query explicit `account_link_members` via parameterized `Prisma.sql`, filter eligible company accounts (excluding Viewers, `deleted`/`disabled`/`invited` users, `deleted`/`blocked` tenants), mark `isCurrent`.
  - `POST /api/v1/me/accounts/link`: Rate-limited, CSRF-protected; authenticate target account credentials + required 2FA (target secret, never logged); reject Viewers, ineligible statuses, self-link, and any attempt to merge accounts already in existing groups (`409 ACCOUNT_ALREADY_LINKED`); atomically create/join group under sorted `L5` lock; audit `auth.account_linked` on both tenants.
  - `DELETE /api/v1/me/accounts/:userId/link`: Remove member from caller's group under sorted `L5` lock (dissolving `<= 1` singleton group per `O1`); audit `auth.account_unlinked`.
- `src/modules/identity/auth/auth.{routes,controller,service,schemas,repository}.ts`:
  - `POST /api/v1/auth/switch-account`: `requireAuthAllowPreDomain`, `rateLimitByUser(15m, 30, "switch-account")`, CSRF `cookieOriginGuard`, strict `{ userId: uuid, totpCode?: /^\d{6}$/ }` (`N2-A`); verify explicit group membership (`404` if unlinked/ineligible/Viewer); check `!FORCED_RESET!` (`403 PASSWORD_RESET_REQUIRED`); check `target.twofaEnabled` (verify `totpCode` against **target** `twofaSecretEnc` under rate limit; missing → `403 TWOFA_REQUIRED`, wrong → `401 CODE_WRONG`, never revoking caller's session on error); check `target.tenant.require2fa && !target.twofaEnabled` → `403 TWOFA_REQUIRED { reasonCode: "TWOFA_SETUP_REQUIRED" }`; lock `L5 users` sorted ascending by `id`; atomically revoke caller's `UserSession` (`revokedAt IS NULL` conditional update), upsert target `UserDevice`, create target `UserSession` (`scope: "pre_domain"` if `target.email === null`, else `"full"`), set fresh HttpOnly cookies + clear transient cookies, write dual-tenant `auth.account_switched` audits, return `200 { success: true, data: { role, product, companyKind, redirectTo } }`.
- `src/modules/identity/tenants/ownership-transfer.service.ts` — Add `details.reasonCode` (`OWNER_REQUIRED`, `BUSINESS_ONLY`, `SELF_TRANSFER`).
- `src/modules/identity/audit/audit.controller.ts` — Return `{ success: true, items: result.items, nextCursor: result.nextCursor, data: { items: result.items, nextCursor: result.nextCursor } }`.
- `src/apps/wire-identity-deps.ts` & `src/modules/identity/index.ts` — Export/inject `countTenantSeatUsageInTx` into `mail` module cleanly (maintaining `0` circular dependencies).

### Billing (W3, W6)
- `src/modules/billing/entitlements/entitlement.service.ts` — Extend `assertBelowLimit(tx, tenantId, key, currentCount, extraDetails?)` to emit `{ key: "mailboxes.max", limit, current, invited }` on `PLAN_USER_LIMIT_REACHED`.
- `src/modules/billing/{invoices,payments,subscriptions,wallet,profiles}/*.controller.ts` — Replace raw English missing-tenant reasons with `{ reason: "TENANT_REQUIRED", reasonCode: "TENANT_REQUIRED" }`.

### Domains (W4 — Q3 + N4-A)
- `src/modules/domains/domains/domain.service.ts`:
  - Compute `isUnverifiedClaim` (`findVerifiedByName`) on **every** `verifyDomain` path (fixing the existing line 661 redaction leak).
  - `status === "failed"` → atomic `failed → verifying` + `nextCheckAt = now` + BullMQ enqueue; return `200` with claim-redacted `DomainResponseDto` + `{ verificationState: "retry_queued", queued: boolean }` (`queued: false` if enqueue throws — never falsely claims queued!).
  - `status === "pending"` OR `lastCheckedAt === null` → `409 DOMAIN_VERIFICATION_PENDING` with `details: { domainStatus, verificationState: "pending", lastCheckedAt: null, reasonCode: "DOMAIN_VERIFICATION_PENDING", records }` (claim-redacted, all authorized records).
  - `status ∈ {"verifying", "degraded"}` AND `lastCheckedAt !== null` → `409 DNS_RECORDS_MISSING` with `details: { domainStatus, verificationState: "checked", lastCheckedAt: domain.lastCheckedAt.toISOString(), reasonCode: "DNS_RECORDS_MISSING", records }` containing **all authorized records** (`[{ type, host, expected, status, checkedAt }]`, strictly `TXT_VERIFY`-only when `isUnverifiedClaim`).
  - `status === "verified"` → `409 DOMAIN_ALREADY_ACTIVE` (with `details: { domainStatus: "verified", reasonCode: "DOMAIN_ALREADY_VERIFIED" }`).

### Mail & Storage (W3 / N3-B, W7 / Q6 + N6-A)
- `src/modules/mail/mailboxes/mailbox.schemas.ts`:
  - Replace `quotaBytesInputSchema` with strict `z.number().int().positive("INVALID_QUOTA").max(Number.MAX_SAFE_INTEGER, "INVALID_QUOTA").transform((val) => BigInt(val))` (covers `POST`, `PATCH`, `PUT`).
  - Add `.strict()` to `createMailboxSchema`, `createSharedMailboxSchema`, `updateMailboxQuotaSchema`, and `bulkUpdateQuotasSchema` (including `.refine(...)` rejecting duplicate `mailboxId` with `DUPLICATE_MAILBOX_ID`).
- `src/modules/mail/mailboxes/mailbox.service.ts`:
  - **N3-B Fix 2 (`createMailbox`):** Acquire `L0 tenants FOR UPDATE` first (preserving strict `L0 → L1 → L2 → L4 → L5` order) and call injected `countTenantSeatUsageInTx(tx, tenantId, now)` + `assertBelowLimit(tx, tenantId, "mailboxes.max", total, { current: active, invited })`.
  - Pass explicit `tenantId` in `updateQuota` `auditService.record` (`line 1232`).
- `src/modules/storage/pools/drive-limits.{schemas,service,controller}.ts` & `pool.schemas.ts`:
  - Replace silent `pageLimit` fallback (shared by `/drive-limits` & `/drive/largest-files`) and `pool.schemas.ts` `days` fallback with strict positive-integer `422` validation; add `.strict()` to `listDriveLimitsQuerySchema`, `largestFilesQuerySchema`, and `historyQuerySchema`.
  - Add non-breaking `hasOverride: boolean` (`limitBytes !== null`) to `DriveLimitItemDto` on `GET` and `PUT`; preserve `DELETE` `204` and `limitBytes: null` meaning.
  - Replace raw English `reason` in `drive-limits.controller.ts:14` with `{ reason: "TENANT_REQUIRED", reasonCode: "TENANT_REQUIRED" }`.

### Platform: Support Tickets & Starter Seed (W5 / Q4 + N5-A, W8 / Q7 + N9)
- `src/modules/platform/support/support.service.ts` & `support.controller.ts` — Return `CustomerTicketView` (`{ ticket, messages: [initialMessage] }`) from `create()` → `201 { success: true, data: { ticket, messages } }`; replace raw English `reason: "Context is required"` in `support.controller.ts:25` with localized code.
- `prisma/seed/platform.seed.ts` — Add Starter-scope create-if-missing (`update: {}`) 8 KB articles + 1 welcome announcement (`O3`) (source file only in Stage 2).

### Integrations & Config (W12 — Q8 Option 8A + N8)
- `.env.example` & `src/config/env.ts` — Document `DNS_RESOLVER=fixture|public` in `.env.example`; clean/deprecate dead `DNS_PROVIDER` note.
- `src/integrations/media-server/index.ts` — Fix `MEDIA_SERVER_PROVIDER=real` silent fallback bug (throw explicit fail-closed error).
- **Explicitly untouched (Deferred per Q8 & N8):** `package.json`, `src/integrations/email/*`, `src/integrations/mail-server/*`, `src/integrations/messaging-app/*`, Kashier `chargeSavedCard`.

---

## 6. Integrations and Dependencies

- **Zero Circular Dependencies (`npm run check:circular` = `0` cycles):**
  - `mail` (`mailbox.service.ts`) accesses `identity`'s `countTenantSeatUsageInTx` strictly via existing DI injection in `this.deps.identity` (wired at `src/apps/api.ts` / `wire-identity-deps.ts`), never introducing a `mail ↔ identity` import cycle.
  - All other changes remain within existing acyclic module boundaries.
- **Zero New npm Packages:** `package.json` is completely unchanged (`Q8` & `N8`).
- **Explicitly Deferred External Work (Outside This PR):**
  1. Stalwart email sending (`EMAIL_PROVIDER=real` → `emailSent: true`) and 28-method Stalwart `MailServer` adapter (BR-26).
  2. Egypt-hosted SFU/TURN `MediaServer` adapter (BR-26).
  3. Real `MessagingAppSender` adapter (BR-26).
  4. Kashier `chargeSavedCard()` & sandbox `// UNVERIFIED` field validation.
  5. Staging worker deployment (`node dist/apps/worker.js`) and separately approved Stage 4 live Staging E2E.

---

## 7. Database and Prisma Schema Changes

### 7.1 Prepared Migration (Q1.1 + N1-A — Explicit Account-Linking Group Tables)
- **Prepared in Stage 2, NEVER executed in Stage 1 or Stage 2:**
  - `account_link_groups`: `id CHAR(36) PK`, `created_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)` (`utf8mb4_0900_ai_ci`).
  - `account_link_members`: `group_id CHAR(36) NOT NULL`, `user_id CHAR(36) NOT NULL`, `added_by_user_id CHAR(36) NULL`, `created_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)`; `PRIMARY KEY (group_id, user_id)`, `UNIQUE INDEX account_link_members_user_id_uq (user_id)`, FKs `group_id -> account_link_groups(id) ON DELETE CASCADE`, `user_id -> users(id) ON DELETE CASCADE`, `added_by_user_id -> users(id) ON DELETE SET NULL`.
  - Registered in `PLATFORM_GLOBAL_MODELS` (`src/core/db/tenant-scope.ts`) and documented in `prisma/README.md`.
  - **Stage 2 Offline Compile Pattern:** `account-links.repository.ts` uses parameterized `Prisma.sql` (`$queryRaw` / `$executeRaw`) so `npm run typecheck`, `npm run build`, and offline Jest pass cleanly before `prisma generate`.
  - **Mandatory Pre-PR Verification Gate:** Applying `prisma migrate deploy`, running `prisma generate`, running `npm run db:seed`, and executing real MySQL/Redis integration tests require separate explicit Pre-PR Verification Gate approval.

### 7.2 Prepared Starter Platform Seed (W8 — Q7 + N9)
- Strictly create-if-missing (`upsert(..., update: {})`) in `prisma/seed/platform.seed.ts` for 8 published KB articles (distinct `*-ar`/`*-en` slugs) and 1 active bilingual welcome announcement (`id: "30000000-0000-4000-8000-000000000001"`, `endsAt: null`). Never executed in Stage 1 or Stage 2.

---

## 8. API Endpoints and Validation Changes

| Method & Path | Change Type | Guards | Validation | Response / Error Contract |
|---|---|---|---|---|
| `PATCH /api/v1/users/:id/status` | Modified (W1, W3, W6) | `requireAuth`, `requireStatus("full")`, `requireRole("users.manage")` | `{ status: "disabled" \| "active" }` (`.strict()`) | Self-change → `403 FORBIDDEN { reason, reasonCode: "SELF_STATUS_CHANGE_FORBIDDEN" }`; Owner disable → `403 { reason, reasonCode: "OWNER_PROTECTED" }`; Admin→Owner/Admin → `403 { reason, reasonCode }`; `deleted`/`invited` → `active` → `409 INVALID_STATUS_TRANSITION`; Seat limit → `403 PLAN_USER_LIMIT_REACHED { key: "mailboxes.max", limit, current, invited }` |
| `PATCH /api/v1/users/:id/role` | Modified (W6) | `requireAuth`, `requireStatus("full")`, `requireRole("users.manage")` | `{ role }` (`.strict()`) | Adds `details.reasonCode`: `OWNER_ROLE_IMMUTABLE`, `CANNOT_ASSIGN_OWNER`, `ADMIN_CANNOT_MODIFY_ADMIN`, `ONLY_OWNER_CAN_ASSIGN_ADMIN` |
| `POST /api/v1/invitations`, `/:userId/resend`, `/:token/accept` | Modified (W3 / N3-B, N6.4) | Existing guards | `mailQuotaGb` bound per `O2` | Unified `active + unexpiredInvited` seat counting under `L0 tenants FOR UPDATE`; expired resend & concurrent/downgrade accept cannot exceed `mailboxes.max` (`403 PLAN_USER_LIMIT_REACHED { key, limit, current, invited }`) |
| `GET /api/v1/me/accounts` | **New** (W2 / N1-A) | `requireAuthAllowPreDomain` | None | `200 { success: true, data: { items: [{ userId, tenantId, companyName, companyKind, product, role, email, status, sessionScope, isCurrent }] } }` |
| `POST /api/v1/me/accounts/link` | **New** (W2 / N1-A) | `requireAuthAllowPreDomain`, `rateLimitByUser` + CSRF | Strict `{ email \| phone, password, totpCode? }` | Verifies target credentials + target 2FA; rejects Viewers/ineligible (`403`/`404`) & existing group merges (`409 ACCOUNT_ALREADY_LINKED`); returns `201` linked account summary |
| `DELETE /api/v1/me/accounts/:userId/link` | **New** (W2 / N1-A) | `requireAuthAllowPreDomain` + CSRF | `params: { userId: uuid }` | Unlinks member from caller's group (dissolving `<= 1` group per `O1`); returns `204` (`404` if not in caller's group) |
| `POST /api/v1/auth/switch-account` | **New** (W2 / N2-A) | `requireAuthAllowPreDomain`, `rateLimitByUser(15m, 30, "switch-account")` + CSRF | `{ userId: uuid, totpCode?: /^\d{6}$/ }` (`.strict()`) | Target unlinked/Viewer/ineligible → `404`; `!FORCED_RESET!` → `403 PASSWORD_RESET_REQUIRED`; missing TOTP → `403 TWOFA_REQUIRED`; wrong TOTP → `401 CODE_WRONG`; unconfigured mandatory 2FA → `403 TWOFA_REQUIRED { reasonCode: "TWOFA_SETUP_REQUIRED" }` (old session preserved on all failures); success → revokes old session, sets fresh HttpOnly cookies, returns `200 { success: true, data: { role, product, companyKind, redirectTo } }` |
| `POST /api/v1/domains/:id/verify` | Modified (W4 / N4-A) | `requireAuthAllowPreDomain`, `requireStatus("full")`, `requireRole("owner", "admin")` | `params: { id: uuid }` | `failed` → `200` (`DomainResponseDto` + `{ verificationState: "retry_queued", queued: boolean }`, claim-redacted); `pending`/`lastCheckedAt === null` → `409 DOMAIN_VERIFICATION_PENDING` (all authorized records); checked `verifying`/`degraded` → `409 DNS_RECORDS_MISSING` (`verificationState: "checked"`, `lastCheckedAt`, **all authorized records**); `verified` → `409 DOMAIN_ALREADY_ACTIVE` (`reasonCode: "DOMAIN_ALREADY_VERIFIED"`) |
| `GET /api/v1/audit` | Modified (W5) | Existing `audit.read` | Existing | `200 { success: true, items, nextCursor, data: { items, nextCursor } }` |
| `POST /api/v1/support/tickets` | Modified (W5 / Q4 + N5-A) | Existing `requireAuth`, `requireStatus("full")` | Existing | `201 { success: true, data: { ticket, messages: [initialMessage] } }` (lockstep with FE) |
| `POST /api/v1/tenants/ownership-transfers` | Modified (W6 / N7-A) | Existing `requireRole("owner")` | Existing | `403 INSUFFICIENT_ROLE` + `details.reasonCode: "OWNER_REQUIRED"` (and service `BUSINESS_ONLY`, `SELF_TRANSFER`) |
| `GET /api/v1/billing/*` | Modified (W6) | Existing `requirePermission(...)` | Existing | `403 FORBIDDEN { action, userRole, reasonCode: "INSUFFICIENT_PERMISSION" }`; normalized `TENANT_REQUIRED` |
| `POST/PATCH/PUT /api/v1/mail/mailboxes*` | Modified (W3 / N3-B, W7 / N6-A) | Existing `owner`/`admin` | Strict `quotaBytes: z.number().int().positive("INVALID_QUOTA").max(MAX_SAFE_INTEGER)` + `.strict()` + no duplicate `mailboxId` in `PUT` | Rejects strings, `"0"`, floats, unsafe ints, duplicates, unknown keys (`422`); `POST` enforces unified seat count under `L0 → L1 → L2` |
| `GET/PUT/DELETE /api/v1/storage/drive-limits*`, `GET /storage/drive/largest-files`, `GET /storage/pools/history` | Modified (W7 / Q6.2 + N6-A) | Existing `storage.allocate` | Strict `limit` (1..100), `days` (1..365), `.strict()` (`422` on invalid) | `GET`/`PUT` add non-breaking `hasOverride: boolean`; `DELETE` keeps `204`; `limitBytes: null` preserved (effective limit = shared tenant Drive pool vs explicit override); normalized `TENANT_REQUIRED` |

---

## 9. Authentication, Authorization, Security, and Tenant Isolation

1. **Tenant Isolation & Explicit Group Boundary (Q1.1 + N1-A):**
   - W1/W3/W4/W5/W6/W7 strictly scope by `ctx.actor.tenantId` (`404` on foreign IDs).
   - W2 cross-tenant operations are bounded strictly to explicit `account_link_members` sharing the caller's `group_id`. Linking requires authenticating target credentials + target 2FA; Viewers are strictly excluded; unlinked/ineligible target IDs return `404` (zero user enumeration).
2. **2FA Target Isolation & Session Preservation (N2-A):**
   - `totpCode` is verified strictly against `target.twofaSecretEnc` (decrypted via `core/security/crypto.ts`), NEVER the caller's secret.
   - `totpCode` is redacted at all depths in `src/core/logger/logger.ts` (`totpCode`, `*.totpCode`, `*.*.totpCode`, `*[*].totpCode`, `req.body.totpCode`) and never returned or audited.
   - The caller's existing `UserSession` is NEVER revoked until every validation, link, status, `!FORCED_RESET!`, and TOTP check passes inside the final atomic transaction.
3. **Existing Authorization Preserved (Q5 + N7-A):**
   - Zero new permission or role restrictions; `requireRole`/`requirePermission` behavior is preserved identically with additive `details.reasonCode`.
4. **Domain Claim Redaction Across All Paths (Q3 + N4-A):**
   - `verifyDomain` checks `isUnverifiedClaim` on every path (`200` retry AND `409` pending/missing), strictly limiting returned records to `TXT_VERIFY` when `isUnverifiedClaim === true`.
5. **Route-Guard Regression:** `src/apps/route-guards.test.ts` must pass with all new `/me/accounts*` and `/auth/switch-account` routes authenticated and guarded.

---

## 10. Concurrency Risks, Invariants, Locking (`L1` → `L8`), Constraints, and Retry Strategy

| Operation | Shared Resource & Invariant | Race Condition | Row Locks & Ascending Order | DB Constraints & Retry Safety |
|---|---|---|---|---|
| **W1/W3 `updateUserStatus` (`disabled → active`)** | `mailboxes.max` seat cap & user status lifecycle | Concurrent reactivations racing invites, resends, accepts, or mailbox creation | Single TX: `L0 tenants FOR UPDATE` → `L5 users FOR UPDATE`, assert `status === 'disabled'` (`409` on `deleted`/`invited`), recount `active + unexpiredInvited`, `assertBelowLimit`, update, audit | Strict `L0 → L5`; matches all seat writers. |
| **W3 / N3-B `resendInvitation` (expired)** | `mailboxes.max` seat cap | Reactivation/invite filling seat while expired invite is revived concurrently | Single TX: when `expiresAt <= now`, `L0 tenants FOR UPDATE` → `L5 users FOR UPDATE`, recount `active + unexpiredInvited`, `assertBelowLimit`, rotate token + extend `expiresAt`, audit | Prevents expired-resend seat bypass. |
| **W3 / N3-B `createMailbox` (`POST /mail/mailboxes`)** | `mailboxes.max` seat cap, domain address uniqueness, mail pool bytes | Concurrent `POST /mail/mailboxes` racing `POST /invitations` or `PATCH /users/:id/status` | Single TX: **`L0 tenants FOR UPDATE` → `L1 domains FOR UPDATE` → `L2 storage_pools FOR UPDATE` → (`L4`/`L5`)**, check unified `active + unexpiredInvited < mailboxes.max` | Strict ascending `L0 → L1 → L2 → L4 → L5` — **zero deadlock inversions** with `invitation.service.ts` (`L0 → L1 → L5`) or `user.service.ts` (`L0 → L5`)! |
| **W3 / N3-B `acceptInvitation` (`POST /invitations/:token/accept`)** | `mailboxes.max` seat cap & invitation single-use consumption | Concurrent accepts or plan downgrade / override expiry shrinking `mailboxes.max` after invite was issued | Existing `L0 tenants FOR UPDATE` TX (`invitation.service.ts:546`) → verify `expiresAt > now`, `acceptedAt IS NULL`, `user.status === 'invited'`, AND `activeUsers < mailboxes.max` before flipping `invited → active` | Serialized under `L0`; atomic `updateMany` OTP/invite consumption prevents double-accept. |
| **W2 `linkAccount` / `unlinkAccount`** | `account_link_members` `UNIQUE(user_id)` & group integrity | Concurrent link/unlink of the same two users or simultaneous group creation | Single TX: lock `L5 users` for `[callerId, targetId]` sorted ascending by `id` (`ORDER BY id ASC FOR UPDATE`) → check existing group membership (`409 ACCOUNT_ALREADY_LINKED`) → insert/delete member (+ dissolve `<= 1` group per `O1`) → audit | `UNIQUE(user_id)` DB constraint maps `P2002` → `409 ACCOUNT_ALREADY_LINKED`; sorted `L5` prevents deadlocks. |
| **W2 `switchAccount`** | Source & target `UserSession`, `UserDevice`, explicit group link | Parallel double-click switch, concurrent unlink, target disable, or mutual A↔B switch deadlock | Single TX: verify TOTP **before** TX or before mutation → lock `L5 users` sorted ascending by `id` → re-verify shared `group_id` & target eligibility → conditional revoke caller `UserSession` (`WHERE id = ? AND revoked_at IS NULL`, `affectedRows === 1` else `401 SESSION_EXPIRED`) → upsert `UserDevice` → insert new `UserSession` → dual-tenant audits | Sorted `L5` eliminates A↔B deadlocks; conditional revoke prevents duplicate live sessions. |
| **W4 `verifyDomain` (retry on `failed`)** | Domain status & `dns-verify` queue | Concurrent retries or BullMQ/Redis enqueue failure post-commit | Conditional `failed → verifying` TX + deterministic per-minute `jobId`; on Redis throw, `nextCheckAt = now` lets 1-min `dns-scan` cron recover, and API returns `queued: false` honestly | Idempotent & truthful retry state. |
| **W7 `bulkUpdateQuotas`** | Mail `storage_pools.total_bytes` & mailbox usage | Duplicate `mailboxId` corrupting arithmetic; concurrent quota writes | Schema rejects duplicate `mailboxId` (`422`); existing `L2 storage_pools` → `L4 mailboxes` (sorted) preserved | Eliminates arithmetic double-count bug. |

---

## 11. Error Handling, Logging, and Background-Job Behavior

- **Unified Envelope & Dual-Locale `reasonCode` Stability (Q5):** `{ code, message, details? }` via `errorHandler`. `localizeDetailValues()` skips `"reasonCode"` so it stays identical in `ar` and `en` while `message`, `details.reason`, and `details.fields[].message` localize.
- **Logger Redaction (N2):** Add `"totpCode"` to `NESTED_SENSITIVE_KEYS` and `"req.body.totpCode"` to `BASE_REDACT_PATHS` in `src/core/logger/logger.ts`.
- **Audit Logging:** Explicit `tenantId` on `mail.quota_updated` (`mailbox.service.ts:1232`), `auth.account_switched`, `auth.account_linked`, and `auth.account_unlinked` (zero credentials/TOTP/tokens in audit payloads).
- **Worker & Retry Transparency (Q3 + N4-A):** `POST /api/v1/domains/:id/verify` never claims `queued: true` if `queues["dns-verify"].add(...)` throws; DNS verification remains exclusively worker-driven via `processDnsVerifyJob`. No new BullMQ queues or schedules added.

---

## 12. Automated Testing Strategy

### 12.1 Stage 2 Offline Checks (Permitted Without DB Operations)
1. **Static & Structural Gates:** `npx prisma validate`, `npm run check:circular` (`0` cycles), `npm run typecheck`, `npm run lint`, `npm run build`.
2. **Comprehensive Jest Suites (Normal, Edge, Permissions, Dual-Locale `ar`/`en`, Concurrency, Worker Failure & Retry):**
   - **Core Error Handler, Logger & Guards (`W6 / Q5 / N2 / N7`):**
     - `error-handler.test.ts`: prove `details.reasonCode` is **identical** in `ar` and `en` while `message` & `details.reason` differ per locale.
     - `require-role.test.ts`: prove `requireRole("owner")` returns `403 INSUFFICIENT_ROLE` + `reasonCode: "OWNER_REQUIRED"` (and other roles `"INSUFFICIENT_ROLE"`, permissions `"INSUFFICIENT_PERMISSION"`) identically in `ar` and `en` with unchanged authorization rules.
     - `logger.test.ts`: prove `totpCode` is redacted at top-level, nested (`req.body.totpCode`, `*.*.totpCode`), and array depths.
     - `route-guards.test.ts`: prove `/api/v1/me/accounts*` and `/api/v1/auth/switch-account` are authenticated/guarded.
   - **W1, W3, W6 (`Q2 + N3-B`):**
     - `user.service.test.ts` & `user.routes.test.ts`: self-disable → `403 SELF_STATUS_CHANGE_FORBIDDEN` (`ar`/`en` `reasonCode` parity); `OWNER_PROTECTED`, `OWNER_ROLE_IMMUTABLE`, `ADMIN_CANNOT_MODIFY_ADMIN`, `ADMIN_CANNOT_MODIFY_OWNER`; `deleted → active` (`409`), `invited → active` (`409`); reactivation excluding expired invites succeeds; limit exceeded → `403 PLAN_USER_LIMIT_REACHED { key: "mailboxes.max", limit, current, invited }`; `L0 → L5` lock order verified.
     - `invitation.service.test.ts`: expired invite excluded from count; **expired-invite `resendInvitation`** locks `L0` and rejects at cap with `403 PLAN_USER_LIMIT_REACHED { key, limit, current, invited }`; unexpired resend succeeds; **`acceptInvitation`** under `L0` rejects when `activeUsers >= mailboxes.max` (downgrade/concurrent race); `mailQuotaGb` bound verified.
     - `mailbox.service.test.ts`: **`POST /api/v1/mail/mailboxes`** acquires `L0 → L1 → L2` and enforces unified `active + unexpiredInvited < mailboxes.max` (`403 PLAN_USER_LIMIT_REACHED { key, limit, current, invited }`).
     - `entitlement.service.test.ts`, `ownership-transfer.{service,routes}.test.ts`, and billing controller/route tests (`ar` & `en` `reasonCode` parity + `TENANT_REQUIRED`).
   - **W2 (`Q1 + N1-A + N2-A`):**
     - `account-links.service.test.ts`, `me-accounts.routes.test.ts`, `switch-account.{service,routes}.test.ts`: link creation verifying target credentials + target 2FA; Viewer excluded; `409 ACCOUNT_ALREADY_LINKED` on existing-group merge; unlink + singleton dissolution (`O1`); `GET /me/accounts` filtering; `POST /auth/switch-account` testing missing TOTP (`403 TWOFA_REQUIRED`, old session intact), wrong TOTP (`401 CODE_WRONG`, rate-limited, old session intact), target secret verified (not caller secret!), unconfigured mandatory 2FA (`403 TWOFA_REQUIRED { reasonCode: "TWOFA_SETUP_REQUIRED" }`), `!FORCED_RESET!` (`403 PASSWORD_RESET_REQUIRED`), `pre_domain` switch (`scope: "pre_domain"`, `redirectTo: "/onboarding/domain"`), sorted `L5` lock order & concurrent double-switch race (`401 SESSION_EXPIRED`), cookie rotation (no tokens in body), dual-tenant audits, and exact `{ role, product, companyKind, redirectTo }`.
   - **W4 (`Q3 + N4-A`):**
     - `domain.service.test.ts` & `domain.routes.test.ts`: `failed` retry returns `200 { ..., verificationState: "retry_queued", queued: true }`; **BullMQ enqueue failure** returns `200 { ..., verificationState: "retry_queued", queued: false }`; `pending` or `lastCheckedAt === null` → `409 DOMAIN_VERIFICATION_PENDING`; worker-checked `verifying`/`degraded` → `409 DNS_RECORDS_MISSING` with `verificationState: "checked"`, `lastCheckedAt`, and **all authorized records** (both `ok` and `missing`/`wrong`); **claim redaction** verified on `200` retry AND `409` pending/missing (`TXT_VERIFY` only); `verified` → `409 DOMAIN_ALREADY_ACTIVE` (`reasonCode: "DOMAIN_ALREADY_VERIFIED"`); `ar`/`en` localization verified.
   - **W5 (`Q4 + N5-A`):**
     - `audit.routes.test.ts`: verifies `{ success: true, items, nextCursor, data: { items, nextCursor } }`.
     - `support.{service,routes}.test.ts`: verifies `201 { success: true, data: { ticket, messages: [initialMessage] } }` matching `GET /:id` with zero staff/internal leakage and localized `requireCtx`.
   - **W7 (`Q6 + N6-A`):**
     - `mailbox.{schemas,routes}.test.ts`: rejects strings (`"1073741824"`, `"0"`), `0`, `-1`, `1.5`, `1e20`, unknown keys across `POST` (user + shared), `PATCH`, and `PUT`; rejects duplicate `mailboxId` in `PUT /mail/mailboxes/quotas` (`ar`/`en` `422` messages).
     - `drive-limits.{schemas,service,routes}.test.ts` & `pool.routes.test.ts`: verifies `hasOverride: boolean`, unchanged `limitBytes: null`, idempotent `204` on `DELETE`, `422` on invalid `limit`/`days`/unknown query keys, and localized `TENANT_REQUIRED`.
   - **W8 (`Q7 + N9`):**
     - `prisma/seed/platform.seed.test.ts`: verifies exact Starter count (8 KB articles + 1 announcement), `update: {}`, valid distinct `*-ar`/`*-en` slugs, column-length limits, non-empty CHECK compliance, and `endsAt: null`.
   - **W12 (`Q8 + N8`):**
     - `src/integrations/media-server/media-server.test.ts`: proves `MEDIA_SERVER_PROVIDER=real` fails closed.
     - Offline route/service verification covering all 16 Audit §9 endpoints.

### 12.2 Blocked / Deferred Gates (Never Executed in Stage 1 or Stage 2)
- **Pre-PR Verification Gate (Separately Approved):** `prisma migrate deploy` (new explicit account-linking tables), `prisma generate`, `npm run db:seed` (Starter KB + announcement), and `npm run test:integration:real`.
- **Stage 4 Live HTTP E2E (Separately Approved):** Real DNS, Kashier sandbox webhook, Ceph/S3 export download, and sandbox write routes (excluding Stalwart/SFU/MessagingApp which are deferred external work per `Q8` & `N8`).

---

## 13. Documentation & Rollout Deliverables (Stage 2 Only)

1. **`docs/postman/Mail-Real all team.postman.json`:** Surgical updates for all added/modified endpoints (`GET/POST/DELETE /api/v1/me/accounts*`, `POST /api/v1/auth/switch-account`, `PATCH /api/v1/users/:id/{status,role}`, `POST /api/v1/domains/:id/verify`, `GET /api/v1/audit`, `POST /api/v1/support/tickets`, `POST/PATCH/PUT /api/v1/mail/mailboxes*`, `GET/PUT/DELETE /api/v1/storage/drive-limits*`, `GET /api/v1/storage/pools/history`), sanitized examples, validated JSON. **(No OpenAPI file created per Q4.)**
2. **Lockstep Rollout Note (`N5-A`):** Document coordinated FE update for `POST /api/v1/support/tickets` (`data.ticket.id` + `data.messages`), strict numeric `quotaBytes`, strict `limit`/`days` query validation, and 4-state `POST /api/v1/domains/:id/verify` handling in the PR description.
3. **`AGENT/PR/workspace-hardening-and-staging-integrations.md`:** Full 10-section PR template (no links to `IMPLEMENTATION_PLAN.md`; explicit Production-Readiness Notice covering prepared `Q1.1` migration, unexecuted `W8` seed, lockstep FE coordination, and deferred `Q8` Stalwart/SFU/MessagingApp/Kashier saved-card work).
4. **`AGENT/features/workspace-hardening-and-staging-integrations/IMPLEMENTATION_REPORT.md`:** Full report + all 4 mandatory history sections.
5. **`AGENT/features/workspace-hardening-and-staging-integrations/HANDOFF.md`:** Updated at every stage boundary.
6. **`AGENT/api/testing/workspace-hardening-api.md`:** Full endpoint reference including `reasonCode` catalog, `INSUFFICIENT_ROLE` vs `FORBIDDEN { action, userRole }`, and **effective limit vs override** semantics (`limitBytes: null` + `hasOverride`).
7. **`AGENT/project-context/` updates:** `API_ARCHITECTURE.md`, `AUTHENTICATION_AND_SECURITY.md`, `DATABASE_ARCHITECTURE.md`, `EXTERNAL_INTEGRATIONS.md`, and `KNOWN_LIMITATIONS_AND_RISKS.md`.

---

## 14. Implementation Order and Dependencies

1. **Step 1 — Core Error, Logger Redaction & Guard Infrastructure (`W6`, `N2`, `N7-A`):**
   - Update `error-codes.ts`, `messages.{en,ar}.ts`, `error-handler.ts`, `require-role.ts`, `logger.ts`.
   - Prove dual-locale `reasonCode` identity & nested `totpCode` redaction.
2. **Step 2 — P1 Self-Disable, Unified Seat Accounting & Guard Parity (`W1`, `W3`, `W6`, `Q2`, `N3-B`):**
   - Add shared `countTenantSeatUsageInTx` + DI wiring for `mail`; update `entitlement.service.ts`, `user.{repository,service}.ts`, `invitation.{repository,service,schemas}.ts` (create + expired resend + accept guard), `mailbox.service.ts` (`L0 → L1 → L2` + unified seat count), `ownership-transfer.service.ts`, and billing controllers.
3. **Step 3 — P1 Explicit Group Account-Linking Migration & Switcher (`W2`, `Q1`, `N1-A`, `N2-A`, `O1`):**
   - Author `identity.prisma` + hand-written SQL migration + `prisma/README.md` + `PLATFORM_GLOBAL_MODELS`.
   - Implement `account-links` repo/service (parameterized `Prisma.sql`), `GET/POST/DELETE /api/v1/me/accounts*`, and `POST /api/v1/auth/switch-account` with target-secret TOTP verification, session preservation on error, sorted `L5` locking, atomic session replacement, cookie rotation, and dual-tenant audit.
4. **Step 4 — Worker-Backed Domain Verify 4-State Contract & Claim Redaction (`W4`, `Q3`, `N4-A`):**
   - Fix claim redaction across all `verifyDomain` paths and implement the 4-state response contract (`200` retry queued/not-queued, `409 DOMAIN_VERIFICATION_PENDING`, `409 DNS_RECORDS_MISSING` with all authorized records, `409 DOMAIN_ALREADY_ACTIVE`).
5. **Step 5 — Envelope & Cross-Endpoint Validation Consistency (`W5`, `W7`, `Q4`, `Q6`, `N5-A`, `N6-A`, `O2`):**
   - Update `GET /api/v1/audit` and `POST /api/v1/support/tickets` (`201 { success: true, data: { ticket, messages } }`) + localize `support.controller.ts:25`.
   - Tighten `quotaBytesInputSchema`, `.strict()` on all 7 schemas, duplicate `mailboxId` rejection in `PUT /mail/mailboxes/quotas`, strict `limit`/`days` query validation in `drive-limits.schemas.ts` & `pool.schemas.ts`, `hasOverride` on `drive-limits`, `mailQuotaGb` bound (`O2`), explicit `tenantId` in `mailbox.service.ts:1232`, and localized `drive-limits.controller.ts:14`.
6. **Step 6 — Starter Platform Seed Source (`W8`, `Q7`, `N9`, `O3`):**
   - Add 8 verified production-safe KB articles + 1 welcome announcement (`update: {}`) to `prisma/seed/platform.seed.ts` and extend `prisma/seed/platform.seed.test.ts` (never run `db:seed`).
7. **Step 7 — Staging Config Hygiene, Fail-Closed Media Server & Audit §9 Coverage (`W12`, `Q8`, `N8`):**
   - Update `.env.example` (`DNS_RESOLVER`), fix `MEDIA_SERVER_PROVIDER=real` fail-closed bug, and verify/add offline Jest tests for all 16 Audit §9 endpoints (zero Stalwart/SMTP/`nodemailer` code).
8. **Step 8 — Offline Verification, Postman & Documentation Deliverables (Stage 2 Exit):**
   - Run `npx prisma validate`, `npm run check:circular`, `npm run typecheck`, `npm run lint`, `npm run build`, and all affected Jest suites.
   - Update `docs/postman/Mail-Real all team.postman.json` (validate JSON), write `IMPLEMENTATION_REPORT.md`, `AGENT/PR/workspace-hardening-and-staging-integrations.md`, `AGENT/api/testing/workspace-hardening-api.md`, `AGENT/project-context/*`, and `HANDOFF.md`.
   - **STOP** for review, separately approved Pre-PR Verification Gate (`migrate deploy`, `prisma generate`, `db:seed`, real DB/Redis tests), optional Stage 4 live HTTP E2E, and separately approved Stage 3 Git Publish.

---

## Free Context Notes (Additional Technical Notes & Risks Outside N1–N9)

- **Pending Invitation Quota Sum (`src/modules/mail/mailboxes/mailbox.invitation.ts:31-43`):** `sumPendingInvitationQuotaBytesInTx` currently sums `mailQuotaGb` across ALL unaccepted invitations (`acceptedAt: null, user: { status: "invited" }`) **without** filtering `expiresAt > now`. While `N3` covers **seat count** (`mailboxes.max`), expired invitations with `mailQuotaGb != null` continue reserving mail storage pool bytes until cancelled/resent. Flagged as a **Clarification / Technical Note** — untouched unless you explicitly approve excluding expired invitations from `sumPendingInvitationQuotaBytesInTx` as well (which would require re-checking mail pool capacity on expired-invite `resendInvitation`).
- **`mailbox.service.ts` Other `mailboxes.max` Callers (`enableMailbox`, `restoreMailbox`):** `enableMailbox` and `restoreMailbox` (`mailbox.service.ts:1446, 1730`) also call `assertBelowLimit(..., "mailboxes.max", ...)`. Under `N3-B` we explicitly align `POST /api/v1/mail/mailboxes` (which creates an invited employee user) to the unified `active + unexpiredInvited` seat count under `L0 → L1 → L2`; `enableMailbox`/`restoreMailbox` remain on their existing `L2 → L4` mailbox-level check unless you want them unified too (flagged, not expanded silently).
- **Pre-Existing `refreshVersion` Typecheck Note (`KNOWN_LIMITATIONS_AND_RISKS.md` line 179):** Verify at Stage 2 start whether local `node_modules/@prisma/client` already includes `refreshVersion` (note: PR #124 `postman-domains-stage2-live-and-postman.md` reported `npm run typecheck` exit 0 on `origin/main`).

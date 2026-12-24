# Implementation Plan (Rev. 2) — Review Day 2: Identity (Passwords, Sessions, 2FA, App Passwords, Viewers) & Personal (Reserved Names, Upgrades, Activation)

**Feature Folder:** `AGENT/features/review-day2-identity-personal/`
**Plan Revision:** **Rev. 2** (Stage 1 — Decisions `Q1`–`Q5` Confirmed; **Blocked on Review Day 1 Merge Prerequisite**; Stage 2 **NOT Started**)
**Status:** Stage 1 — Awaiting Review Day 1 Merge into `origin/main`, Post-Merge Reconciliation, and Explicit Stage 2 Approval
**Confirmed Feature Branch (`Q4`):** `feat/review-day2-identity-personal` *(NOT yet created — to be branched from latest fetched `origin/main` ONLY after Review Day 1 is merged and Stage 2 is explicitly authorized)*
**Verified Git Evidence (2026-12-24):**
- Active local branch: `feat/review-day1-auth-http` at `326a53b` (`fix(auth,http): migrate auth flow tokens to HttpOnly cookies, fix localization, and repair core HTTP tests`), matching `origin/feat/review-day1-auth-http`, working tree clean.
- `origin/main`: `ae60a28` (`Merge pull request #117 from metasoftware-2030/update/sessions-and-personal-transitions`).
- **Day 1 Merge Status:** Review Day 1 (`326a53b`) is committed and pushed to `origin/feat/review-day1-auth-http` but is **NOT YET MERGED into `origin/main`**.
- Target branch `feat/review-day2-identity-personal`: does **not** exist locally or remotely.

---

## 1. Confirmed User Decisions (`Q1`–`Q5`) & Day 1 Merge Prerequisite

### 1.1 Authoritative Decision Log
| Decision | Confirmed Selection | Authoritative Scope & Mandatory Constraints |
|---|---|---|
| **Q1** | **Option B (Wait for Day 1 Merge)** | Do **not** start Day 2 implementation yet. Wait until Review Day 1 (`feat/review-day1-auth-http`, `326a53b`) is merged into `origin/main`. After merge, inspect the actual merged `origin/main`, reconcile overlapping files (`error-handler.ts`, `me.schemas.ts`, `cookies.ts`, `two-factor.*`, `personal.*`, Postman), and update this plan against actual merged code without overwriting, reverting, or duplicating Day 1 work. |
| **Q2** | **Option A (`F-01`–`F-06`, `R-03` Report-Only)** | Implement localization & cookie-clearing fixes `F-01` through `F-06` (skipping any items already identically landed by merged Day 1, and reusing Day 1's `clearCustomerSessionCookies` helper for `F-05`). Keep `R-03` (Zod built-in `invalid_union`, `invalid_type`, `unrecognized_keys` defaults) strictly **Report-Only** — no generic Zod fallback translator, preserving Day 1 `Q3 = A`. |
| **Q3** | **Option B (Evidence-Based App Passwords Guards)** | Add `requireRole("mail.own")` and evidence-based per-operation `requireStatus(...)` guards to `src/modules/identity/auth/app-passwords/app-passwords.routes.ts`, explicitly distinguishing reads (`GET` → `read-only`) from writes (`POST` / `DELETE` → `full`). See §4 for the full BRD §25/§26 route-by-route matrix and supporting codebase evidence. |
| **Q4** | **`feat/review-day2-identity-personal`** | Exact approved feature branch name. Do **not** create or switch to this branch until Day 1 is merged and Stage 2 is explicitly authorized. |
| **Q5** | **Strict Stage Separation** | Keep Stage 1, Stage 2, Pre-PR Verification Gate, Stage 3, and Stage 4 strictly separate with independent explicit approvals (see §13). `npm run db:generate` is **not** authorized; Postman collection edits, sanitized `ar` examples, runtime Docker verification, and PDF report generation stay strictly in Stage 4 (separate approval). |

### 1.2 Mandatory Pre-Stage-2 Prerequisite: Review Day 1 Merge & Reconciliation Protocol (`Q1 = B`)
Before Stage 2 may begin, all steps below must be satisfied in order:
1. **Merge Confirmation:** Review Day 1 (`feat/review-day1-auth-http`, `326a53b`) is merged into `origin/main`.
2. **Post-Merge Inspection (Read-Only Reconciliation):** Fetch `origin/main` (once authorized) and inspect the actual merged state of every overlapping file — never rely on assumptions from pre-merge plans:
   - `src/modules/identity/me/me.schemas.ts` (`F-01` — observed already fixed in `326a53b` using key `PROFILE_UPDATE_FIELD_REQUIRED`; verify on merged `origin/main` and do not duplicate or rename if present).
   - `src/core/http/error-handler.ts` (`F-02` — observed already fixed in `326a53b` with array recursion in `localizeDetailValues()`; verify on merged `origin/main` and do not duplicate).
   - `src/core/http/cookies.ts` (`F-05` — observed `326a53b` added centralized `clearCustomerSessionCookies(res)` clearing both `access_token` and `session_token` with `buildCookieOptions(COOKIE_PATHS.ROOT)`; verify on merged `origin/main` and reuse directly in `session.controller.ts` rather than re-implementing cookie flags).
   - `src/core/errors/{error-codes,messages.ar,messages.en}.ts` (reconcile against keys already added by `326a53b` so zero duplicate keys or conflicting messages are introduced).
   - Overlapping routes & tests in Folders `08` & `48` (`POST /api/v1/auth/2fa/setup`, `/confirm`, `/login/2fa`, `POST /api/v1/personal/activate/start`, `/verify`, plus PR #117's `/activate/resend`) — verify strict cookie-only contract from `326a53b` is preserved intact.
   - `docs/postman/Mail-Real all team.postman.json` (verify Day 1's cookie-only & `ar` example changes before planning Stage 4 Postman updates).
3. **Plan Reconciliation Update & Explicit Stage 2 Approval:** Reconcile this plan against actual merged `origin/main` if any diff diverges from the `326a53b` preview above, then obtain explicit user approval to create `feat/review-day2-identity-personal` from `origin/main` and execute Stage 2.

---

## 2. Scope, Requirements, and Acceptance Criteria

### 2.1 Original Preserved Scope (25 Postman Requests)
- **Backend Modules:** `src/modules/identity` (`auth` password management & viewer auth, `me`, `sessions`, `two-factor`, `auth/app-passwords`, `personal`, `viewers`), `src/modules/personal` (`reserved-names`), `src/modules/meetings/recording-shares` (read-only audit of `GET /api/v1/recordings/shared-with-me`), and `src/core` (`errors`, `http/error-handler.ts`, `http/cookies.ts`, `http/locale.ts`).
- **Postman Scope (`docs/postman/Mail-Real all team.postman.json`):** Preserved at the exact **25 original requests** across 7 folders:
  - `04 - Password Management` (3 requests)
  - `06 - Session Management` (2 requests)
  - `08 - Two-Factor Authentication` (4 requests)
  - `13 - App Passwords` (3 requests)
  - `47 - Personal Accounts & Reserved Names` (4 requests)
  - `48 - Personal Upgrades & Viewer Activation` (3 original requests; *note: PR #117 `ae60a28` subsequently added a 4th request `POST /api/v1/personal/activate/resend` to Folder `48`, already verified in Day 1's Stage 4 — see §3.3*)
  - `49 - Viewer Accounts` (6 requests)
- **External Frontend Note:** `features/auth/viewer-auth-api.ts` and `features/personal` reside in a separate frontend repository outside `mailreal-backend` and could not be inspected directly; all backend contracts (including `R5`) are verified directly against backend code, tests, Postman scripts, and `AGENT/` docs.

### 2.2 Requirements & Stage Ownership Matrix (`R1`–`R13`)
| # | Requirement | Stage Ownership | Status / Planned Action |
|---|---|---|---|
| **R1** | Replace English Zod message at `src/modules/identity/me/me.schemas.ts:27` with localized `ar`/`en` key. | **Stage 2** (`F-01` — reconcile with merged Day 1) | Already fixed in `326a53b` as `PROFILE_UPDATE_FIELD_REQUIRED`; verify post-merge and keep intact (add/verify route test coverage). |
| **R2** | Password reset start gives the same answer whether email exists or not. | Verified in code; live verified in **Stage 4** | Verified passing in `auth.controller.ts` & `auth.service.ts` (`200 { success: true, message }` in `ar`/`en`). |
| **R3** | Ending a session makes its next refresh fail with `401`. | Verified in code + **Stage 2** (`F-05`) + **Stage 4** | Refresh fails with `401 SESSION_EXPIRED`. `F-05` fixes `session.controller.ts` to clear both `access_token` & `session_token` via Day 1's `clearCustomerSessionCookies(res)`. |
| **R4** | 2FA setup & app passwords return secret/raw password once on create; lists/later reads never return it. | Verified in code; live verified in **Stage 4** | Verified passing (`409 TWOFA_ALREADY_ENABLED` after confirm; `GET /auth/app-passwords` selects metadata only). |
| **R5** | Keep `POST /api/v1/auth/viewer/resend` response shape `{ success, data: { sent, codeExpiresInSeconds } }`. | **Preserve unchanged** | Verified passing in `viewer-auth.controller.ts:113` & `viewer-auth.service.ts:276-279`. |
| **R6** | Run all 25 requests against local Docker backend (local DB & seed only) in `ar` and `en`. | **Stage 4** (Separate Approval) | Deferred strictly to Stage 4 (`Q5`). |
| **R7** | Compare each response with route code (status, documented fields, zero secret/internal fields). | Audited in Stage 1; live verified in **Stage 4** | See §3.1 & §3.2 (`R-05` reconciled via Day 1 merge `Q1 = B`). |
| **R8** | Error envelope `{ code, message, details }`; translated `message` & `details.fields` in `ar`/`en`; no raw keys or English Zod text in `ar`. | **Stage 2** (`F-01`–`F-04`, `F-06`) + **Stage 4** | `F-02` observed landed in `326a53b`; `F-03`, `F-04`, `F-06` implemented in Day 2 Stage 2. `R-03` kept Report-Only (`Q2 = A`). |
| **R9** | Bilingual data (`nameAr`/`nameEn` filled; single labels follow `locale`). | **Stage 2** (`F-03`, `F-04`) + **Stage 4** | No `nameAr`/`nameEn` catalog entities in these 25 endpoints; single `message` strings localized (`F-03`, `F-04`). |
| **R10** | Money in piasters, ISO-8601 dates, shared pagination shape (`src/core/http/pagination.ts`). | Audited in Stage 1; report in **Stage 4** | Money N/A; dates ISO-8601 verified; list shape discrepancies kept **Report-Only (`R-01`)**. |
| **R11** | Protected routes: `401` signed out, `403` wrong role/permission, `404` another tenant's ID. | **Stage 2** (`Q3 = B`) + **Stage 4** | `Q3 = B` adds `requireStatus(...)` + `requireRole("mail.own")` to App Passwords routes (§4). |
| **R12** | Postman: save sanitized `ar` example for every missing request (13 of 25: Folders `47`–`49`) & fix mismatched bodies/variables/statuses. | **Stage 4** (Separate Approval per `Q5`) | Deferred strictly to Stage 4 (`Q5`); no Postman edits during Stage 1 or Stage 2. |
| **R13** | Small fixes in one PR with tests; bigger or contract-changing findings go in the report only. | Governs **Stage 2** vs Report | Strictly enforced (`R-01`, `R-03`, `R-04`, `R-05` Report-Only; `Q3 = B` explicitly user-authorized). |

### 2.3 Acceptance Criteria
1. All **25 requests** in Folders `04`, `06`, `08`, `13`, `47`, `48`, `49` executed in `ar` and `en` against local Docker backend and documented in the Review Report table (**Stage 4**, separately approved).
2. Every request in these 7 folders has a saved, sanitized `ar` example response, mismatched headers/bodies/statuses are fixed, and `docs/postman/Mail-Real all team.postman.json` imports cleanly as valid JSON (**Stage 4**, separately approved).
3. Stage 2 PR passes `npm run check:circular` (`0` cycles), `npm run lint`, touched-module Jest tests, and `npm run typecheck` (if Prisma Client is stale, stop and request separate Pre-PR Verification Gate approval for `npm run db:generate`); **zero database migrations and zero new dependencies**.
4. Review Day 2 report Markdown + PDF generated (via existing `pdfmake` + `arabic-persian-reshaper` + `bidi-js`) ready to send to Ahmed (**Stage 4**, separately approved).

---

## 3. Review Findings, `F-01`–`F-06` Scope, Report-Only Items, and Remaining Ambiguities

### 3.1 Stage 2 Implementation Scope: `F-01`–`F-06` (Confirmed `Q2 = A`, Reconciled Against Day 1 `326a53b`)

| ID | Target File(s) | Defect / Planned Change | Post-Day-1-Merge Reconciliation Status (`Q1 = B`) |
|---|---|---|---|
| **F-01** | `src/modules/identity/me/me.schemas.ts:27`, `src/core/errors/{error-codes,messages.ar,messages.en}.ts` | Replace hardcoded English `"At least one profile field is required"` with a localized key (`ar`/`en`). | **Expected already landed by Day 1 (`326a53b`)** as `PROFILE_UPDATE_FIELD_REQUIRED`. Verify on merged `origin/main`; keep Day 1's key/translations unchanged and ensure route tests cover both `ar` and `en`. |
| **F-02** | `src/core/http/error-handler.ts` (`localizeDetailValues`) | Add array recursion in `localizeDetailValues()` so `details.fields[i].message` keys translate in `ar` and `en`. | **Expected already landed by Day 1 (`326a53b`)** (lines 31–33). Verify on merged `origin/main`; do not duplicate or alter if already matching. |
| **F-03** | `src/modules/identity/two-factor/two-factor.service.ts` (lines 102, 164, 319, 373), `src/core/errors/{error-codes,messages.ar,messages.en}.ts` | Replace hardcoded English error details (`"Two-factor setup must be initiated before confirmation"` → `TWOFA_SETUP_NOT_INITIATED`; `"No two-factor secret configured"` → `TWOFA_SECRET_NOT_CONFIGURED`) and localize confirm/disable success messages (`"Two-factor authentication enabled successfully"`, `"Two-factor authentication disabled successfully"`) by `ctx?.locale` (`ar`/`en`). | **Remains for Day 2** (explicitly excluded from Day 1 as `F-11`). |
| **F-04** | `src/modules/identity/sessions/session.service.ts:63`, `src/modules/identity/auth/app-passwords/app-passwords.service.ts:78` | Localize hardcoded English success messages (`"Session signed out successfully"` and `"App password revoked successfully"`) by `ctx.locale` (`ar`/`en`, default `ar`). | **Remains for Day 2** (untouched by Day 1). |
| **F-05** | `src/modules/identity/sessions/session.controller.ts:31-33` | When revoking the current session (`result.isCurrent === true`), replace bare `res.clearCookie("session_token", { path: "/" })` with Day 1's centralized `clearCustomerSessionCookies(res)` from `src/core/http/cookies.ts` (clears BOTH `access_token` and `session_token` with matching `{ httpOnly: true, secure: env.NODE_ENV === "production", sameSite: "lax", path: "/" }`). | **Remains for Day 2** (explicitly excluded from Day 1 as `F-11`; directly reuses Day 1's `clearCustomerSessionCookies` helper). |
| **F-06** | `src/modules/identity/auth/auth.schemas.ts`, `src/modules/identity/auth/app-passwords/app-passwords.schemas.ts`, `src/modules/identity/auth/viewer-auth.schemas.ts`, `src/modules/identity/personal/personal.schemas.ts`, `src/modules/personal/reserved-names/reserved-name.schemas.ts`, `src/core/errors/{error-codes,messages.ar,messages.en}.ts` | Add missing `ERROR_CODES` message keys and `ar`/`en` translations to target Zod schemas: (1) `auth.schemas.ts`: `resetPasswordViewerTokenSchema.token` (`VERIFICATION_TOKEN_REQUIRED`), `confirmPassword` undefined-input handler (`PASSWORD_CONFIRMATION_REQUIRED`), `changePasswordSchema.currentPassword` (`CURRENT_PASSWORD_REQUIRED` / `PASSWORD_TOO_LONG`), `fullNameSchema` `.min(2)` (`FULL_NAME_REQUIRED`) & `.max(100)` (`NAME_TOO_LONG`); (2) `app-passwords.schemas.ts`: `label` undefined-input handler (`LABEL_REQUIRED`); (3) `viewer-auth.schemas.ts`: `viewerEmailSchema` `.max(255)` (`INVALID_EMAIL`); (4) `personal.schemas.ts`: `plan` (`PLAN_INVALID`), `billingInterval` (`BILLING_INTERVAL_INVALID`), `termsAccepted` undefined/type error (`TERMS_NOT_ACCEPTED`); (5) `reserved-name.schemas.ts`: `reservedNameSchema` (`RESERVED_NAME_REQUIRED`, `RESERVED_NAME_TOO_LONG`), `reason` (`RESERVED_NAME_REASON_INVALID`), `limit` (`PAGINATION_LIMIT_INVALID`). | **Remains for Day 2** (reconcile against merged Day 1 `error-codes.ts` / `auth.schemas.ts` / `personal.schemas.ts` so zero keys or Day 1 cookie-schema changes are overwritten). |

### 3.2 Report-Only Findings (Explicitly Out of Code Scope)
These items are **NOT** modified in Stage 2 code and will be documented solely in the Review Day 2 Report:
- **`R-01` (List Pagination & Envelope Discrepancies — `R10` vs `R13`):**
  - `GET /api/v1/auth/sessions` returns `{ success: true, data: { items } }` (unpaginated, no `nextCursor`).
  - `GET /api/v1/auth/app-passwords` returns `{ success: true, data: AppPasswordItem[] }` (bare array in `data`, not `{ items, nextCursor }`).
  - `GET /api/v1/recordings/shared-with-me` returns unwrapped `{ items, nextCursor }` (matches `meetings` / `recording-shares` convention and Postman #24).
- **`R-03` (Zod Built-In Validation Defaults — Confirmed Report-Only per `Q2 = A` & Day 1 `Q3 = A`):**
  - Zod built-in issue messages for `invalid_union` (`resetPasswordSchema`, `loginSchema`), `invalid_type` (non-string primitives), and `.strict()` `unrecognized_keys` still emit Zod's default English text; no generic Zod fallback translator will be added.
- **`R-04` (`?locale=` Query Parameter Rejected by `.strict()` Query Schema):**
  - `listSharedWithMeQuerySchema` (`src/modules/meetings/recording-shares/recording-share.schemas.ts:292`) uses `.strict()`, rejecting `?locale=ar|en` query parameters with `422` (works via `Accept-Language: {{locale}}`).
- **`R-05` (Cross-Task Overlap With Review Day 1 Cookie-Only Migration & Non-Strict Bodies):**
  - Token transport migration on Folders `08` & `48` is owned by Review Day 1 (`326a53b`); Day 2 verifies the post-merge cookie-only contract in Stage 4 without duplicating or reverting it.
  - Omission of `.strict()` on `changePasswordSchema` and `createAppPasswordSchema` stays Report-Only (no unapproved validation contract tightening).

### 3.3 Remaining Ambiguities / Items Flagged for User Confirmation
1. **Day 1 Merge Prerequisite (Active Blocker for Stage 2):** Review Day 1 (`feat/review-day1-auth-http`, `326a53b`) is not yet merged into `origin/main` (`ae60a28`). Stage 2 cannot begin until Day 1 merges, post-merge reconciliation is completed, and you issue explicit Stage 2 approval.
2. **PR #117 (`ae60a28`) 26th Request in Folder `48` (`POST /api/v1/personal/activate/resend`):** Folder `48` on `origin/main` now contains a 4th request added by PR #117 (`Resend Viewer Personal Activation`), bringing the total across the 7 folders to 26. Per your instruction to preserve the original 25-request scope, this plan keeps the Day 2 scope strictly at the **original 25 requests** and notes that `Resend Viewer Personal Activation` was already verified in Day 1's 38-request Stage 4 run. Please confirm if you want it kept excluded (recommended) or included in Day 2's Stage 4 table.
3. **`DELETE /api/v1/auth/app-passwords/:id` on `restricted` Tenants (`Q3` Edge-Case Confirmation):** Based on BRD §25 and 100% of comparable write/revoke routes (`DELETE /api/v1/send/api-keys/:id`, `DELETE /api/v1/recordings/:id/shares/:shareId`, and all `mail/*` `DELETE` routes), §4 assigns `requireStatus("full")` to `DELETE /api/v1/auth/app-passwords/:id`. Please confirm `requireStatus("full")` is desired (vs allowing revocation on `restricted` accounts via `requireStatus("read-only")`).
4. **Stage 3 vs Stage 4 Execution Order:** Confirm whether you prefer **Stage 2 → (Pre-PR Gate if needed) → Stage 4 → Stage 3** (single PR commit containing code + tests + Stage 4 Postman examples & PDF report, matching Review Day 1) or **Stage 2 → Stage 3 → Stage 4** (separate follow-up Stage 3 commit for Stage 4 Postman/report deliverables).

---

## 4. `Q3 = Option B` — Evidence-Based Route-by-Route Authorization & Account-Status Matrix (`app-passwords`)

### 4.1 BRD & Codebase Evidence Inspected
1. **BRD §26 Permissions Matrix (`src/core/auth/permissions.ts:19,50-112`):**
   - `mail.own` (*"البريد والملفات الشخصية"*) is granted to all 5 company/personal roles (`owner`, `admin`, `billing`, `developer`, `member`) and denied to Viewer accounts (`role: null`, `accountType: "viewer"`).
   - `requireRole("mail.own")` (`src/core/auth/require-role.ts:28-38`) rejects any actor lacking `mail.own` (including Viewers) with `403 FORBIDDEN`.
2. **BRD `FR-VWR-05` Viewer Isolation (`AGENT/project-context/AUTHENTICATION_AND_SECURITY.md:56`, `src/modules/identity/auth/viewer-isolation.routes.test.ts`):**
   - Viewer accounts have no tenant and no mailbox and must receive `403` on all mail/company surfaces. App Passwords (`src/modules/identity/auth/app-passwords/app-passwords.repository.ts:134`) are strictly IMAP/SMTP mail-client credentials for a user's mailbox.
3. **BRD §25 Account Status Access Levels (`src/config/constants.ts:29-46`, `src/core/auth/require-status.ts:10-58`):**
   - Fixed guard order documented at `require-status.ts:10-11`: `requireAuth` → `requireStatus(...)` (BRD §25) → `requireRole(...)` (BRD §26) → `validate(...)` → controller.
   - `STATUS_TO_ACCESS_LEVEL`:
     - `trial`, `active`, `past_due` → `"full"` (rank `5`)
     - `restricted` → `"read-only"` (rank `4`)
     - `suspended` → `"billing+export"` (rank `3` → `403 ACCOUNT_SUSPENDED` on both `"read-only"` and `"full"`)
     - `cancelled` → `"export-only"` (rank `2` → `403 ACCOUNT_CANCELLED` on both `"read-only"` and `"full"`)
     - `deleted` → `"none"` (rank `1` → `403 ACCOUNT_DELETED`)
     - `blocked` → `"blocked"` (rank `0` → `403 ACCOUNT_BLOCKED`)
   - For Viewers (`tenant === null`), `requireAuth` sets `tenantStatus = "active"` (`require-auth.ts:65`) and `role = undefined`, so `requireStatus(...)` passes and `requireRole("mail.own")` deterministically returns `403 FORBIDDEN` (matching `viewer-isolation.routes.test.ts`).
4. **Comparable Routes Inspected Across the Codebase (100% Consistent Read vs Write Split):**
   - `src/modules/mail/settings/setting.routes.ts:32-33`: `read = [requireAuth, requireStatus("read-only"), requireRole("mail.own")]`; `write` (`POST`/`PUT`/`PATCH`/`DELETE`) `= [requireAuth, requireStatus("full"), requireRole("mail.own")]`.
   - `src/modules/mail/migrations/migration.routes.ts:44-45`: `GET` → `requireStatus("read-only")` + `requireRole("mail.own")`; `POST` → `requireStatus("full")` + `requireRole("mail.own")`.
   - `src/modules/mail/calendar/calendar.routes.ts:28-29`: `GET` → `requireStatus("read-only")` + `requireRole("mail.own")`; `POST`/`PATCH`/`DELETE` → `requireStatus("full")` + `requireRole("mail.own")`.
   - `src/modules/mail/contacts/contact.routes.ts:22-23`: `GET` → `requireStatus("read-only")` + `requireRole("mail.own")`; `POST`/`PATCH`/`DELETE` → `requireStatus("full")` + `requireRole("mail.own")`.
   - `src/modules/mail/messages/message.routes.ts:20-30`: `GET` → `requireStatus("read-only")` + `requireRole("mail.own")`; `POST`/`PATCH`/`DELETE` → `requireStatus("full")` + `requireRole("mail.own")`.
   - `src/modules/mail/mailboxes/mailbox.routes.ts:155-160`: `GET /mail/me/mailboxes` → `requireStatus("read-only")` + `requireRole("mail.own")`.
   - `src/modules/send/api-keys/api-key.routes.ts:24-58` (credential lifecycle analog): `POST /` & `DELETE /:id` both require `requireStatus("full")`.
   - `src/modules/identity/audit/audit.routes.ts:11-18`: `GET /` → `requireStatus("read-only")` + `requireRole("audit.read")`.

### 4.2 Exact Per-Route Middleware Mapping (`src/modules/identity/auth/app-passwords/app-passwords.routes.ts`)
| Route | Operation Type | Exact Middleware Chain (Order Preserved) | Allowed Roles & Tenant Statuses | Denied Cases & Expected HTTP Status |
|---|---|---|---|---|
| `GET /api/v1/auth/app-passwords` | **Read** (list own metadata) | `requireAuth` → `requireStatus("read-only")` → `requireRole("mail.own")` → `listAppPasswordsController` | Roles: `owner`, `admin`, `billing`, `developer`, `member` (own rows only). Statuses: `trial`, `active`, `past_due`, `restricted`. | Unauthenticated → `401`; `pre_domain` session → `403 PRE_DOMAIN_SESSION_RESTRICTED`; Viewer (`role: null`) → `403 FORBIDDEN`; `suspended` → `403 ACCOUNT_SUSPENDED`; `cancelled` → `403 ACCOUNT_CANCELLED`; `deleted` → `403 ACCOUNT_DELETED`; `blocked` → `403 ACCOUNT_BLOCKED`. |
| `POST /api/v1/auth/app-passwords` | **Write** (create credential) | `requireAuth` → `requireStatus("full")` → `requireRole("mail.own")` → `validate({ body: createAppPasswordSchema })` → `createAppPasswordController` | Roles: `owner`, `admin`, `billing`, `developer`, `member`. Statuses: `trial`, `active`, `past_due`. | Unauthenticated → `401`; `pre_domain` → `403`; Viewer → `403 FORBIDDEN`; `restricted` → `403 FORBIDDEN`; `suspended`/`cancelled`/`deleted`/`blocked` → `403 ACCOUNT_*`; invalid body → `422 VALIDATION_FAILED`. |
| `DELETE /api/v1/auth/app-passwords/:id` | **Write** (revoke credential) | `requireAuth` → `requireStatus("full")` → `requireRole("mail.own")` → `validate({ params: revokeAppPasswordParamsSchema })` → `revokeAppPasswordController` | Roles: `owner`, `admin`, `billing`, `developer`, `member` (own ID only; foreign/other-tenant ID → `404 NOT_FOUND`). Statuses: `trial`, `active`, `past_due`. | Unauthenticated → `401`; `pre_domain` → `403`; Viewer → `403 FORBIDDEN`; `restricted` → `403 FORBIDDEN`; `suspended`/`cancelled`/`deleted`/`blocked` → `403 ACCOUNT_*`; invalid UUID → `422`; foreign/missing ID → `404 NOT_FOUND`. |

*(Note: `app-passwords.repository.ts:79,99` already scopes all reads and revocations strictly to `where: { userId }` from authenticated `ctx.actor.userId`, returning `404 NOT_FOUND` for another user's or another tenant's app password ID.)*

---

## 5. Existing Functionality and Components to Reuse
- `src/core/http/cookies.ts` (`clearCustomerSessionCookies`) — landed by Review Day 1 (`326a53b`); reused directly by `session.controller.ts` (`F-05`) so cookie clearing flags remain single-sourced.
- `src/core/auth/require-status.ts` & `src/core/auth/require-role.ts` — reused directly on `app-passwords.routes.ts` (`Q3 = B`) with zero custom guard logic.
- `src/core/errors/{error-codes,messages.ar,messages.en}.ts`, `AppError`, `getLocalizedErrorMessage` — extended for `F-03` & `F-06` keys only (reconciled with merged Day 1).
- `src/core/http/error-handler.ts` (`localizeDetailValues`) & `src/core/http/locale.ts` — reused as merged from Day 1 (`F-02`).
- Existing `pdfmake` + `arabic-persian-reshaper` + `bidi-js` packages — reused in Stage 4 PDF generation (zero new dependencies).

---

## 6. Files / Modules to Create or Modify in Stage 2 (Only After Day 1 Merge & Explicit Stage 2 Approval)

*(Subject to post-merge reconciliation against actual merged `origin/main` per `Q1 = B`; `F-01` & `F-02` files will NOT be touched if confirmed identically landed by Day 1.)*

### 6.1 Core & Error Catalog
- `src/core/errors/error-codes.ts`, `src/core/errors/messages.ar.ts`, `src/core/errors/messages.en.ts` — add only net-new `ar`/`en` keys required by `F-03` (`TWOFA_SETUP_NOT_INITIATED`, `TWOFA_SECRET_NOT_CONFIGURED`) and `F-06` (`RESERVED_NAME_REQUIRED`, `RESERVED_NAME_TOO_LONG`, `RESERVED_NAME_REASON_INVALID`, `PAGINATION_LIMIT_INVALID`, `PLAN_INVALID`, `BILLING_INTERVAL_INVALID`, plus any not already in merged Day 1).
- *(Conditional post-merge check only)* `src/core/http/error-handler.ts` (`F-02`) and `src/modules/identity/me/me.schemas.ts` (`F-01`) — verify landed on merged `origin/main`; modify only if absent or incomplete.

### 6.2 Identity & Personal Modules
- `src/modules/identity/sessions/session.controller.ts` — use `clearCustomerSessionCookies(res)` from `src/core/http/cookies.ts` when `result.isCurrent` is true (`F-05`).
- `src/modules/identity/sessions/session.service.ts` — localize revoke success `message` by `ctx.locale` (`F-04`).
- `src/modules/identity/two-factor/two-factor.service.ts` — replace hardcoded English error details (lines 102, 319) with `ERROR_CODES` keys and localize confirm/disable success messages (lines 164, 373) by `ctx?.locale` (`F-03`).
- `src/modules/identity/auth/app-passwords/app-passwords.routes.ts` — add `requireStatus("read-only")` + `requireRole("mail.own")` on `GET /`, and `requireStatus("full")` + `requireRole("mail.own")` on `POST /` & `DELETE /:id` (`Q3 = B`).
- `src/modules/identity/auth/app-passwords/app-passwords.service.ts` — localize revoke success `message` by `ctx.locale` (`F-04`).
- `src/modules/identity/auth/app-passwords/app-passwords.schemas.ts` — add undefined-input error key `"LABEL_REQUIRED"` (`F-06`).
- `src/modules/identity/auth/auth.schemas.ts` — add missing `ERROR_CODES` keys on `resetPasswordViewerTokenSchema`, `changePasswordSchema`, and `fullNameSchema` (`F-06`), preserving all Day 1 cookie-only schema edits.
- `src/modules/identity/auth/viewer-auth.schemas.ts` — add `"INVALID_EMAIL"` on `.max(255)` (`F-06`).
- `src/modules/identity/personal/personal.schemas.ts` — add missing `ERROR_CODES` keys on `plan`, `billingInterval`, `termsAccepted` (`F-06`), preserving all Day 1 cookie-only schema edits.
- `src/modules/personal/reserved-names/reserved-name.schemas.ts` — add `ERROR_CODES` keys on `reservedNameSchema`, `reason`, `limit` (`F-06`).

### 6.3 Automated Tests (Stage 2)
- `src/modules/identity/sessions/session.service.test.ts` + new `src/modules/identity/sessions/session.routes.test.ts` — `ar`/`en` revoke messages, `clearCustomerSessionCookies` clearing both `access_token` & `session_token` with matching attributes, cross-user `404`, and revoked-session refresh `401`.
- `src/modules/identity/two-factor/two-factor.service.test.ts` & `two-factor.routes.test.ts` — localized `ar`/`en` messages for confirm/disable & `TWOFA_SETUP_NOT_INITIATED` / `TWOFA_SECRET_NOT_CONFIGURED`, preserving Day 1 cookie-only tests.
- `src/modules/identity/auth/app-passwords/app-passwords.service.test.ts` + new `app-passwords.routes.test.ts` — full `Q3 = B` route matrix (`401` unauthenticated, `403` Viewer on `GET`/`POST`/`DELETE`, `restricted` allowed on `GET` & `403` on `POST`/`DELETE`, `suspended`/`cancelled`/`deleted`/`blocked` `403` on all 3, all 5 company roles allowed on `active`/`trial`/`past_due`, `404` on foreign ID, `ar`/`en` revoke message & `LABEL_REQUIRED`, one-time plaintext on `201`, never in `GET`).
- `src/modules/identity/auth/viewer-isolation.routes.test.ts` — add `/api/v1/auth/app-passwords` (`GET`/`POST`/`DELETE`) viewer `403` isolation assertions.
- `src/modules/identity/me/me.routes.test.ts`, `auth/auth.routes.test.ts`, `auth/viewer-auth.routes.test.ts`, `personal/personal.routes.test.ts`, `personal/personal.schemas.test.ts`, `src/modules/personal/reserved-names/reserved-name.routes.test.ts` — verify `ar`/`en` translated `details.fields` (`F-01`, `F-02`, `F-06`), `R2` anti-enumeration, and `R5` viewer resend response shape.

### 6.4 Documentation (Stage 2 vs Stage 4)
- **Stage 2:** `AGENT/features/review-day2-identity-personal/{IMPLEMENTATION_REPORT,HANDOFF}.md`, `AGENT/PR/review-day2-identity-personal.md`, and `AGENT/project-context/{AUTHENTICATION_AND_SECURITY,API_ARCHITECTURE}.md` (documenting `Q3 = B` App Passwords guards). **No Postman edits in Stage 2 (`Q5`).**
- **Stage 4 (Separate Approval):** `docs/postman/Mail-Real all team.postman.json` (fix #11 status `200` → `201`, add Folder `47` staff auth headers, save sanitized `ar` example responses for the 25 requests, validate JSON), `docs/reports/review-day2-identity-personal.md`, `docs/reports/review-day2-identity-personal.pdf`, and Stage 4 sections in `IMPLEMENTATION_REPORT.md` & `HANDOFF.md`.

---

## 7. Integrations and Dependencies
- **Module Boundaries:** Zero new cross-module imports (`session.controller.ts` imports only `src/core/http/cookies.ts`; `app-passwords.routes.ts` imports only `src/core/auth/*`). `npm run check:circular` must remain `0`.
- **Dependencies:** Zero new npm packages (`package.json` / `package-lock.json` untouched).

---

## 8. Database and Prisma Schema Changes
- **None.** Zero Prisma schema edits, zero migrations, zero seed edits, and zero DB operations in Stage 1 or Stage 2.
- `npm run db:generate` is **NOT authorized** by `Q5`; if `npm run typecheck` fails in Stage 2 due to a stale generated Prisma Client, stop and report it as blocked pending a separately approved Pre-PR Verification Gate.

---

## 9. API Endpoints and Validation Changes
- **Zero breaking payload changes** across all 25 endpoints (`R5` `{ success, data: { sent, codeExpiresInSeconds } }` preserved verbatim; all Day 1 cookie-only contracts preserved intact).
- **Authorized Authorization Tightening (`Q3 = B`):** App Passwords routes (`/api/v1/auth/app-passwords*`) enforce BRD §25 account status (`read-only` on `GET`, `full` on `POST`/`DELETE`) and BRD §26 / `FR-VWR-05` role (`mail.own`), rejecting Viewers and ineligible tenant statuses with `403`.
- **Localized Responses (`Q2 = A`):** Localized `ar`/`en` success messages on session revoke, 2FA confirm/disable, and app-password revoke; localized `details.fields` and error details across target endpoints.

---

## 10. Authentication, Authorization, Security, and Tenant Isolation
- Enforces `requireAuth` → `requireStatus(...)` → `requireRole("mail.own")` on App Passwords (§4.2).
- Preserves strict user/tenant scoping (`404 NOT_FOUND` for foreign session IDs and foreign app-password IDs).
- Preserves Day 1's strict cookie-only auth flows, CSRF Origin guard across all 12 protected cookies, and logger redaction.
- Ensures current-session revocation clears BOTH `access_token` and `session_token` cookies with identical `HttpOnly`, `SameSite=Lax`, `Secure` (prod), `Path=/` attributes (`F-05`).
- Ensures no secret/token/OTP/password hash leaks into responses, error details, audit logs, or Stage 4 Postman examples.

---

## 11. Concurrency Risks, Invariants, Locking (`L1` → `L8`), Constraints, and Retry Strategy
- No transaction, lock-order (`L1` → `L8`), or database constraint changes are introduced in Stage 2.
- Existing atomic protections remain untouched (`Serializable` password-reset rate-limit tx, atomic Redis `consumeChallenge`, `tenants FOR UPDATE` on Personal → Workspace conversion, `L5 users FOR UPDATE` + conditional claim on Viewer → Personal activation, atomic OTP consumption, transactional idempotent app-password revoke).

---

## 12. Error Handling, Logging, and Background-Job Behavior
- All errors use the unified `{ code, message, details? }` envelope via `src/core/http/error-handler.ts`.
- `F-03` and `F-06` route all custom messages through `ERROR_CODES` + `messages.ar.ts` + `messages.en.ts` (no hardcoded English strings in service error details or target Zod schemas).
- `R-03` (Zod built-in defaults) remains Report-Only per `Q2 = A`.
- No changes to logging configuration or BullMQ background jobs.

---

## 13. Strict Stage Separation, Deliverables & Separate Approval Boundaries (`Q5`)

| Stage / Workflow | Exact Purpose & Scope | Deliverables | Explicit Approval Required | Explicitly Prohibited |
|---|---|---|---|---|
| **Stage 1 (Current)** | Discovery, Day 1 reconciliation planning, evidence-based `Q3` matrix, and planning only. | `IMPLEMENTATION_PLAN.md` (Rev. 2), `HANDOFF.md` (Rev. 2). | Complete upon user review. | Any code/test/Postman/Prisma edit, branch creation/switch, DB/Redis/Docker/Prisma commands, commits, pushes, PDF generation. |
| **Pre-Stage-2 Gate (`Q1 = B`)** | Wait for Review Day 1 (`326a53b`) merge into `origin/main`; inspect merged `origin/main`; reconcile overlapping files. | Reconciled Stage 1 plan (if merged `origin/main` differs from `326a53b` preview). | Day 1 merged + explicit Stage 2 approval. | Starting Stage 2 before Day 1 is merged into `origin/main`. |
| **Stage 2 (Offline Implementation)** | Create `feat/review-day2-identity-personal` from latest fetched `origin/main`; implement reconciled `F-01`–`F-06` + `Q3 = B` guards + Jest tests; run offline checks (`check:circular`, `lint`, `prisma validate`, Jest, and `typecheck` without `db:generate`). | Source & test changes, `IMPLEMENTATION_REPORT.md`, `AGENT/PR/review-day2-identity-personal.md`, `AGENT/project-context/` updates, `HANDOFF.md`. | Separate explicit **Stage 2 approval** (after Day 1 merge). | Postman collection edits, sanitized `ar` examples, PDF report, live Docker/HTTP runs, `prisma generate`, migrations/seeds, `git commit`, `git push`. |
| **Pre-PR Verification Gate (Optional)** | Run `npm run db:generate` + `npm run typecheck` **only** if Stage 2 `typecheck` fails due to a stale Prisma Client. | Updated `Pre-PR Verification Gate` section in `IMPLEMENTATION_REPORT.md` & `HANDOFF.md`. | **Separate explicit Pre-PR Gate approval** specifying exact commands & scope (`db:generate` is NOT authorized now). | Any unapproved DB/migration/seed/Docker/Git operation. |
| **Stage 4 (Live Verification, Postman & PDF)** | Run all 25 requests in `ar` and `en` against local Docker backend (local DB & seed only); verify responses, `ar`/`en` errors, `401`/`403`/`404`; update `docs/postman/Mail-Real all team.postman.json` (#11 status `201`, Folder `47` staff auth headers, sanitized `ar` examples, JSON validation); generate Review Day 2 Markdown + PDF report for Ahmed (incl. `R-01`, `R-03`, `R-04`, `R-05`); clean up manifest-tracked test records. | Updated Postman JSON (validated), `docs/reports/review-day2-identity-personal.{md,pdf}`, Stage 4 section in `IMPLEMENTATION_REPORT.md`, updated `HANDOFF.md`. | **Separate explicit Stage 4 approval** confirming local Docker DB/Redis targets, worker scope, and cleanup scope. | Production/unapproved DBs, destructive full-table cleanup, unapproved code changes, `git commit`/`git push`. |
| **Stage 3 (Git Publish)** | Publish the approved, reviewed Day 2 deliverables on `feat/review-day2-identity-personal` to `origin` after pre-flight checks (`git status`, `git diff`, `git fetch origin` without auto-merge/rebase, remote branch check), staging only explicitly reviewed paths (`git add -- <paths>`, excluding `AGENT/` and unrelated files), committing with the user's exact commit message, pushing to `origin/feat/review-day2-identity-personal`, and verifying `HEAD == origin/feat/review-day2-identity-personal`. | Verified commit hash on `origin/feat/review-day2-identity-personal` and updated `HANDOFF.md`. | **Separate explicit Stage 3 approval + exact commit message.** | Merging to `main`, opening/merging GitHub PRs, force-pushing, rebasing, staging unrelated/sensitive files, re-running Pre-PR Gate or Stage 4 operations. |

---

## 14. Implementation Order and Dependencies

1. **Hard Stop (Now — Stage 1 Rev. 2):** Wait for Review Day 1 (`feat/review-day1-auth-http`, `326a53b`) to merge into `origin/main` (`Q1 = B`), resolve any remaining confirmations in §3.3, and wait for explicit Stage 2 authorization.
2. **Post-Merge Reconciliation (Before Coding):** Inspect actual merged `origin/main` against `F-01`, `F-02`, `cookies.ts`, `error-codes.ts`, `two-factor.*`, `personal.*`, and `docs/postman/Mail-Real all team.postman.json`.
3. **Pre-Implementation Git Workflow (After Explicit Stage 2 Approval):** Verify clean working tree → `git fetch origin main` → `git checkout -b feat/review-day2-identity-personal origin/main` → verify active branch.
4. **Stage 2 Implementation:**
   - Error catalog additions (`F-03`, `F-06`, net-new keys only).
   - `session.controller.ts` (`F-05` reusing `clearCustomerSessionCookies`) & `session.service.ts` (`F-04`).
   - `two-factor.service.ts` (`F-03`).
   - `app-passwords.routes.ts` (`Q3 = B` route-by-route guards), `app-passwords.service.ts` (`F-04`), `app-passwords.schemas.ts` (`F-06`).
   - `auth.schemas.ts`, `viewer-auth.schemas.ts`, `personal.schemas.ts`, `reserved-name.schemas.ts` (`F-06`, preserving merged Day 1 schemas).
   - Verify `F-01` (`me.schemas.ts`) & `F-02` (`error-handler.ts`) from merged Day 1.
5. **Stage 2 Tests & Offline Checks:** Add/update Jest unit & route tests (including `viewer-isolation.routes.test.ts`), run `npm run check:circular`, `npm run lint`, `npx prisma validate`, touched Jest suites, and `npm run typecheck` (flagging Pre-PR Gate if Prisma Client is stale).
6. **Stage 2 Docs & Hard Stop:** Write `IMPLEMENTATION_REPORT.md`, `AGENT/PR/review-day2-identity-personal.md`, `AGENT/project-context/` updates, and `HANDOFF.md`. Stop before any Prisma/DB/Docker/Postman/Git commit/push action.
7. **Separately Approved Workflows (Later):** Pre-PR Verification Gate (only if needed) → Stage 4 (live Docker 25-request `ar`/`en` verification, Postman updates + sanitized `ar` examples, Ahmed's PDF report, manifest cleanup) → Stage 3 (explicit path staging, exact commit message, push `feat/review-day2-identity-personal`).

# Implementation Plan (Rev. 2 — Finalized Decisions `Q1`–`Q3`) — Review Day 4: Billing Checkout, Payment Webhooks & Invoices / Subscriptions

**Feature Folder:** `AGENT/features/review-day4-billing-checkout-webhooks/`
**Plan Revision:** **Rev. 2** (All Decisions `Q1`–`Q3` Finalized & Reflected; Semantic Check for `F-03` and Authoritative Eligibility Check for `Q3` Completed Read-Only)
**Status:** Stage 1 Plan Finalized — **Awaiting Explicit Stage 2 Approval**
**Confirmed Feature Branch (`Q1`):** `feat/review-checkout-payment-webhooks-invoices` *(Verified absent locally and remotely; will NOT be created until explicit Stage 2 authorization and will be branched from freshly fetched `origin/main`.)*

### Verified Read-Only Git & Environment Baseline (2026-12-29)
- **Active Local Branch:** `feat/send-KumoMTA` (`HEAD` `fcc6f0c` — 1 commit ahead of `origin/main` `12dbba8`; diff touches only KumoMTA files + 168 unrelated lines in `docs/postman/Mail-Real all team.postman.json`; **zero diff** on `src/modules/billing/**`, `src/modules/meetings/media-server.webhook.ts`, `src/modules/catalog/**`, `src/core/http/**`, `src/core/errors/**`, or Postman folders `21`, `22`, `23`).
- **`origin/main` HEAD (local ref):** `12dbba8` (`Merge pull request #129 from metasoftware-2030/feat/post-quantum-tls-and-node-24`), which already includes PR #125 (`feat/review-day3-billing-catalog`).
- **Branch Availability Check (`Q1`):** `git show-ref` confirms `feat/review-checkout-payment-webhooks-invoices` does **not** exist locally or on `origin`.
- **Working Tree:** Clean on tracked files. All **11** pre-existing stashes (`stash@{0}`–`stash@{10}`) preserved untouched. Zero branches created or switched; zero DB/Prisma commands executed.
- **Installed Toolchain:** Node `v24.21.0`, `@prisma/client` `7.10.1` (`package.json`: `^7.10.1`), `@prisma/adapter-mariadb` installed (`true`).

---

## 1. Scope, Requirements, and Acceptance Criteria

### 1.1 Confirmed Decisions Summary (`Q1`–`Q3` — Final)

| ID | Final Decision | Authoritative Scope & Mandatory Constraints |
|---|---|---|
| **Q1** | **`feat/review-checkout-payment-webhooks-invoices`** | Exact feature branch name. Do **not** create yet; create from freshly fetched `origin/main` only after explicit Stage 2 approval. Strict stage order: **Stage 1 → Stage 2 → [Separately approved Stage 4] → [Separately approved Stage 3]**. |
| **Q2 — F-01** | **APPROVED** | Normalize `media-server.webhook.ts` (`:208, :238, :281`) Zod errors by reusing shared `formatZodIssues()` exported from `src/core/http/validate.ts`. Preserves `{ field, message, rule }` envelope & `ar`/`en` localization; eliminates raw Zod issue objects and untranslated English text in `ar`. |
| **Q2 — F-02** | **APPROVED** | Replace hardcoded English Zod messages in `subscription.schemas.ts:48-49` and `wallet.schemas.ts:8` with localized `ar`/`en` `422` error codes `SUBSCRIPTION_CHANGE_FIELD_REQUIRED` and `AMOUNT_MUST_BE_POSITIVE_INTEGER`. Preserve existing validation rules; no unrelated schema changes. |
| **Q2 — F-03** | **APPROVED (Semantic Check Verified)** | Replace hardcoded English 4xx `details.reason` prose: (a) reuse `TENANT_REQUIRED` for the 6 tenant-context guards in `subscription.service.ts`; (b) reuse `AMOUNT_MUST_BE_POSITIVE_INTEGER` for the 2 amount guards in `wallet.service.ts`; (c) add `STAFF_ACTOR_REQUIRED` (`403`) for `refund.service.ts:177` (`ctx.actor.kind === "staff"`) and `refund.controller.ts:12` / `reconciliation.controller.ts:8` (verified staff-only `/admin/v1` controllers behind `requireStaff`; tighten `requireCtx` guard to `!req.ctx \|\| req.ctx.actor.kind !== "staff"` so code and error reason are 100% semantically aligned). |
| **Q2 — F-04** | **OPTION B: REPORT-ONLY** | Do **not** implement `F-04`. Keep `listBillingAddonsQuerySchema`, `listRefundsQuerySchema`, and `paymentRefundsQuerySchema` `.strict()` unchanged (do **not** add `locale`). Document `?locale=` query-parameter rejection as Report-Only (`R-09`). |
| **Q3 — R-01** | **OPTION B: APPROVED (`A-01`)** | Align `listBillingAddons` (`src/modules/billing/subscriptions/subscription.service.ts`) with the authoritative settings-based `isAddonEligibleForPlan` / `getAddonPlanEligibility` helper (`src/modules/catalog/addons/addon-eligibility.ts`) reading `catalog.addon_plan_eligibility` in `platform_settings`. Remove hardcoded `ADDON_PLAN_AVAILABILITY` / `isAvailableForPlan` (including dead `"meetings"` key and hardcoded `meeting_capacity_150` exclusion). Do **not** invent new eligibility rules or alter seed data. |
| **R-02 – R-08** | **REPORT-ONLY** | Keep `R-02` through `R-08` (plus `R-09` from `F-04 = Option B`) strictly Report-Only. Do not expand Stage 2 scope. |

### 1.2 Backend Modules & Postman Scope
- **Backend Modules & Core Files:**
  - `src/modules/billing/payments` (`checkout`, `checkout/:invoiceId`, `quote/addons`, `checkout/addons`, `invoices/:id/pay`, admin `refunds`, admin `reconciliation-runs`)
  - `src/modules/billing/subscriptions` (`subscriptions`, `addons`, `addons/:subscriptionAddonId/remove`, `change-preview`, `change`, `cancel-offer`, `cancel`)
  - `src/modules/billing/wallet` (`wallet`, `wallet/top-up`)
  - `src/modules/billing/invoices` (`invoices`, `invoices/:id`, `invoices/:id/pdf`, `invoice-pdf.service.ts`, `arabic-shaper.ts`, `invoice-pdf.jobs.ts`)
  - `src/modules/billing/kashier-webhooks` (`POST /webhooks/kashier`, `kashier-webhook.routes.ts`, `kashier-webhook.repository.ts`, `kashier-webhook.jobs.ts`)
  - `src/modules/meetings/media-server.webhook.ts` (`POST /webhooks/media-server`)
  - Cross-checked shared references: `src/modules/catalog/{index,addons/addon-eligibility,quote/*}.ts`, `src/core/http/{locale,validate,error-handler,idempotency,pagination}.ts`, `src/core/errors/{error-codes,messages.ar,messages.en}.ts`, `src/integrations/{payments,media-server,object-storage}/*`.
- **Postman Collection:** `docs/postman/Mail-Real all team.postman.json` — **27 requests** across:
  - `21 - Billing / Checkout` (**18** requests)
  - `22 - WebHooks` (**5** requests)
  - `23 - Invoices & Subscriptions` (**4** requests)

### 1.3 Complete 27-Request Postman Inventory (Verified Against `docs/postman/Mail-Real all team.postman.json`)

| # | Folder / Subfolder | Request Name | Method & Mounted Path | Auth / Permission Guard (Verified in Code) | Saved Examples Today | Verified Postman Discrepancies (Stage 4 Sync Scope) |
|---|---|---|---|---|---|---|
| 1 | `21` / `Subscriptions` | Checkout Subscriptions | `POST /api/v1/billing/checkout` | `requireAuthAllowPreDomain` → `requireStatus("export-only")` → `billing.buy` (`owner`, `billing`) + `idempotency` | `0` | Add sanitized `ar` `201` example |
| 2 | `21` / `Subscriptions` | Change-Preview | `POST /api/v1/billing/subscriptions/{{subId}}/change-preview` | `requireAuth` → `requireStatus("billing+export")` → `billing.buy` (`owner`, `billing`) | `0` | Add sanitized `ar` `200` example |
| 3 | `21` / `Subscriptions` | Change (upgrade/downgrade/seats/interval) | `POST /api/v1/billing/subscriptions/{{subId}}/change` | `requireAuth` → `requireStatus("billing+export")` → `billing.buy` (`owner`, `billing`) + `idempotency` | `0` | Add sanitized `ar` `200` example |
| 4 | `21` / `Subscriptions` | Cancellation Offer | `GET /api/v1/billing/subscriptions/{{subId}}/cancel-offer` | `requireAuth` → `requireStatus("full")` → `account.delete` (`owner` only) | `0` | Add sanitized `ar` `200` example |
| 5 | `21` / `Subscriptions` | Cancel Subscription | `POST /api/v1/billing/subscriptions/{{subId}}/cancel` | `requireAuth` → `requireStatus("full")` → `account.delete` (`owner` only) | `0` | Add sanitized `ar` `200` example |
| 6 | `21` / `Addons` | Checkout Addons | `POST /api/v1/billing/checkout/addons` | `requireAuth` → `requireStatus("full")` → `billing.buy` (`owner`, `billing`) + `idempotency` | `0` | Add sanitized `ar` `201` example |
| 7 | `21` / `Addons` | Product Addons | `GET /api/v1/billing/addons` | `requireAuth` → `requireStatus("billing+export")` → `billing.buy` (`owner`, `billing`) | `1` (`200`, `325 B`) | Verify/refresh against live `ar` `200` response |
| 8 | `21` / `Addons` | Addons Quote | `POST /api/v1/billing/quote/addons` | `requireAuth` → `requireStatus("full")` → `billing.buy` (`owner`, `billing`) | `0` | Add sanitized `ar` `200` example |
| 9 | `21` / `Addons` | Remove Addons | `POST /api/v1/billing/addons/{{subscriptionAddonId}}/remove` | `requireAuth` → `requireStatus("full")` → `billing.buy` (`owner`, `billing`) | `0` | Add sanitized `ar` `200` example |
| 10 | `21` / `Refunds & Reconciliations` | Issue Refund | `POST /admin/v1/billing/payments/{{paymentId}}/refunds` | `requireStaff` → `refunds.issue` (`super_admin`, `finance`) | `0` | **Missing `Authorization: Bearer {{staffAccessToken}}`** + add sanitized `ar` `201` example |
| 11 | `21` / `Refunds & Reconciliations` | Reconciliation Report | `GET /admin/v1/billing/reconciliation-runs/{{reconciliationRunId}}/report` | `requireStaff` → `finance.reports` (`super_admin`, `finance`) | `0` | **Missing `Authorization: Bearer {{staffAccessToken}}`** + add sanitized `ar` `200` example |
| 12 | `21` / `Refunds & Reconciliations` | List Refunds | `GET /admin/v1/billing/refunds?limit=20` | `requireStaff` → `payments.read` (`super_admin`, `finance`) | `0` | **Missing `Authorization: Bearer {{staffAccessToken}}`** + add sanitized `ar` `200` example |
| 13 | `21` / `Refunds & Reconciliations` | List Payment Refunds | `GET /admin/v1/billing/payments/{{paymentId}}/refunds?limit=20` | `requireStaff` → `payments.read` (`super_admin`, `finance`) | `0` | **Missing `Authorization: Bearer {{staffAccessToken}}`** + add sanitized `ar` `200` example |
| 14 | `21` / `Refunds & Reconciliations` | List Reconciliations | `GET /admin/v1/billing/reconciliation-runs?limit=20` | `requireStaff` → `finance.reports` (`super_admin`, `finance`) | `0` | **Missing `Authorization: Bearer {{staffAccessToken}}`** + add sanitized `ar` `200` example |
| 15 | `21` / `Prepaid Wallet` | Wallet Top-Up | `POST /api/v1/billing/wallet/top-up` | `requireAuth` → `requireStatus("full")` → `billing.buy` (`owner`, `billing`) + `idempotency` | `0` | Add sanitized `ar` `201` example |
| 16 | `21` / `Prepaid Wallet` | List Wallet Balance | `GET /api/v1/billing/wallet?limit=20` | `requireAuth` → `requireStatus("billing+export")` → `billing.invoices.read` (`owner`, `billing`) | `0` | Add sanitized `ar` `200` example |
| 17 | `21` (root) | Get Checkout Status | `GET /api/v1/billing/checkout/{{invoiceId}}` | `requireAuthAllowPreDomain` → `requireStatus("export-only")` → `billing.invoices.read` (`owner`, `billing`) | `0` | Add sanitized `ar` `200` example |
| 18 | `21` (root) | Pay Invoice (Ex. Renewal) | `POST /api/v1/billing/invoices/{{invoiceId}}/pay` | `requireAuthAllowPreDomain` → `requireStatus("billing+export")` → `billing.buy` (`owner`, `billing`) | `0` | Add sanitized `ar` `200` example |
| 19 | `22 - WebHooks` | Kashier WebHook | `POST /webhooks/kashier` | Public webhook + HMAC-SHA256 `x-kashier-signature` (`400 INVALID_SIGNATURE`) + IP rate limit (120/min) | `3` (`200`, `200 dup`, `400`) | **Missing `Accept-Language: {{locale}}` header**; `400` example has English message & `"details": {}` → update to real `ar` `400` envelope |
| 20 | `22 - WebHooks` | Media Server Webhook - Participant Left | `POST /webhooks/media-server` | Public webhook + HMAC-SHA256 `x-media-signature` (`401 WEBHOOK_SIGNATURE_INVALID`) | `2` (`204`, `401`) | `401` example has English message & `"details": {}` → update to real `ar` `401` envelope |
| 21 | `22 - WebHooks` | Media Server Webhook - Recording Finished | `POST /webhooks/media-server` | Public webhook + HMAC-SHA256 `x-media-signature` (`401`) | `1` (`204`) | Verify live `204` |
| 22 | `22 - WebHooks` | Media Server Webhook - Recording Stopped No Space | `POST /webhooks/media-server` | Public webhook + HMAC-SHA256 `x-media-signature` (`401`) | `1` (`204`) | Verify live `204` |
| 23 | `22 - WebHooks` | Media Server Webhook - Recording Failed | `POST /webhooks/media-server` | Public webhook + HMAC-SHA256 `x-media-signature` (`401`) | `1` (`204`) | Verify live `204` |
| 24 | `23` / `Invoices` | All Invoices | `GET /api/v1/billing/invoices?limit=20` | `requireAuthAllowPreDomain` → `requireStatus("billing+export")` → `billing.invoices.read` (`owner`, `billing`) | `0` | Add sanitized `ar` `200` example |
| 25 | `23` / `Invoices` | Invoice Details | `GET /api/v1/billing/invoices/{{invoiceId}}` | `requireAuthAllowPreDomain` → `requireStatus("billing+export")` → `billing.invoices.read` (`owner`, `billing`) | `0` | Add sanitized `ar` `200` example |
| 26 | `23` / `Invoices` | Invoice - PDF | `GET /api/v1/billing/invoices/{{invoiceId}}/pdf` | `requireAuthAllowPreDomain` → `requireStatus("billing+export")` → `billing.invoices.read` (`owner`, `billing`) | `0` | Add sanitized `ar` `200` example (`{ downloadUrl, expiresAt }`) |
| 27 | `23` (root) | All Subscriptions | `GET /api/v1/billing/subscriptions` | `requireAuthAllowPreDomain` → `requireStatus("billing+export")` → `billing.invoices.read` (`owner`, `billing`) | `1` (`200`, `919 B`) | **Stale synthetic example** (`"id": "p-1"`, `"code": "ws_starter"`, English `"Workspace Starter"` mixed with Arabic addon) → replace with real sanitized `ar` `200` example |

*Example count note:* On `origin/main` (`12dbba8`), `20` of `27` currently have `0` examples (`17` in Folder 21 + `3` in Folder 23); `#7` and `#27` already carry saved examples (`#27` is synthetic/mixed-locale and will be refreshed), and `#10`–`#14`, `#19`, `#20` require header/error-example alignment in Stage 4.

### 1.4 Requirements & Stage Ownership Matrix (`Req 1`–`Req 12`)

| # | Requirement | Stage Ownership | Authoritative Action |
|---|---|---|---|
| **Req 1** | Totals, VAT, and discounts are integers in piasters and match `catalog.quote()`. | Audited Stage 1; verified **Stage 2** (Jest) & **Stage 4** (live) | Verify integer piaster math (`quote.service.ts`, `payment.service.ts`, `subscription.service.ts`, `wallet.service.ts`, `invoice.service.ts`) across checkout (with & without bundle + coupon), add-ons proration, subscription change, and wallet top-up. |
| **Req 2** | Repeating checkout with same `Idempotency-Key` returns first result and does not charge twice. | Audited Stage 1; verified **Stage 2** & **Stage 4** | Verify Redis `idempotency()` replay (`201` identical `invoiceId`/`invoiceNumber`/`payUrl`), `422 IDEMPOTENCY_KEY_REUSED` on different body, `400 IDEMPOTENCY_KEY_REQUIRED` when missing, and single invoice/payment row across `/checkout`, `/checkout/addons`, `/subscriptions/:id/change`, `/wallet/top-up`. |
| **Req 3** | Wrong webhook signature is refused; sending same event twice does not record payment twice. | Audited Stage 1; verified **Stage 2** & **Stage 4** | Verify Kashier bad signature → `400 INVALID_SIGNATURE` (`ar`/`en`) + `signature_valid=false` row; duplicate event → `200 { received: true, duplicate: true }` + single `payments` row & single activation/wallet credit. Verify media-server bad signature → `401 WEBHOOK_SIGNATURE_INVALID` (`ar`/`en`) + duplicate `participant_left` / `recording_*` idempotency. |
| **Req 4** | Invoice PDF downloads and shows Arabic text correctly. | Audited Stage 1; verified **Stage 2** & **Stage 4** | Verify `generateInvoicePdfJob` → `GET /api/v1/billing/invoices/:id/pdf` (`200 { downloadUrl, expiresAt }`) → HTTP GET `downloadUrl` returns valid `%PDF-...%%EOF`; visually render & inspect downloaded PDF in Stage 4 confirming Arabic text (`فاتورة ضريبية`, `إيصال شحن رصيد`, buyer/seller Arabic text, RTL alignment, Cairo font embedding). |
| **Req 5** | Run all 27 requests in Folders 21, 22, 23 against local Docker backend (local DB + seed data only), in `ar` and `en`. | **Stage 4** (Separate Approval) | Execute all `27 × 2 = 54` happy-path calls (via `Accept-Language: {{locale}}`) + error/RBAC/tenant-isolation/idempotency/webhook/PDF checks against local Docker backend (`local DB + seed data only`), with manifest-scoped cleanup. |
| **Req 6** | Compare every response with route code (status, documented fields, zero secret/internal fields). | Audited Stage 1; verified **Stage 4** | Assert zero password hashes, raw JWTs, API keys, `kashierCardToken`, `kashierAgreementId`, signing secrets, raw `wallet:`/`pending:`/`failed:` placeholder IDs, or OTPs in any response body. |
| **Req 7** | Unified `{ code, message, details }` error envelope; `message` and `details.fields` translated in `ar`/`en`; no raw keys or English Zod text in `ar`. | **Stage 2** (`F-01`, `F-02`, `F-03`) + **Stage 4** live | Implement `F-01` (`formatZodIssues` in `media-server.webhook.ts`), `F-02` (`SUBSCRIPTION_CHANGE_FIELD_REQUIRED`, `AMOUNT_MUST_BE_POSITIVE_INTEGER`), and `F-03` (`TENANT_REQUIRED`, `AMOUNT_MUST_BE_POSITIVE_INTEGER`, `STAFF_ACTOR_REQUIRED`). |
| **Req 8** | Bilingual data (`nameAr`/`nameEn` both filled; single labels follow locale). | Audited Stage 1; verified **Stage 2** & **Stage 4** | Verify `GET /billing/addons` (`#7`), `GET /billing/subscriptions` (`#27`), and `cancel-offer` (`#4`) in `ar` vs `en`; document raw catalog code descriptions & Arabic-only PDF as Report-Only (`R-03`). |
| **Req 9** | Money in integer piasters, ISO-8601 dates, lists use shared pagination shape (`src/core/http/pagination.ts`). | Audited Stage 1; verified **Stage 4** | Verify all money fields are integer piasters (`Number.isInteger`), all timestamps ISO-8601, and `{ items, nextCursor }` on paginated lists (`#12`, `#13`, `#14`, `#16`, `#24`); document unpaginated `#7`/`#27` and `YYYY-MM-DD` `runDate` as Report-Only (`R-02`). |
| **Req 10** | Every protected request: `401` signed out, `403` wrong role/permission, `404` cross-tenant ID (second test tenant). | **Stage 2** tests + **Stage 4** live | Verify all 17 customer routes (`401` signed out, `403` `admin`/`developer`/`member`/Viewer and `billing` on owner-only `#4`/`#5`, `404` cross-tenant ID on `:invoiceId`/`:id`/`:subId`/`:subscriptionAddonId` and actor-scoped isolation on list/checkout routes) + all 5 staff routes (`401`, `403` `support`/`deliverability`/`sales` + customer JWT, `404` unknown UUID). |
| **Req 11** | Postman: save one `ar` example for every request lacking one; fix mismatched bodies/headers/variables. | **Stage 4** (Separate Approval) | Sync all 27 requests per §1.3, validate JSON importability, zero secret leaks. |
| **Req 12** | Small fixes in one PR with tests; bigger/contract-changing items go in report only (plus explicitly approved `Q3 = Option B`). | Governs **Stage 2** vs Report | Implement `F-01`, `F-02`, `F-03`, and `A-01` (`Q3 = Option B`) only; keep `R-02`–`R-09` (incl. `F-04 = Option B`) strictly Report-Only. |

### 1.5 Acceptance Criteria
1. Every one of the **27 requests** in Folders `21`, `22`, `23` is run live in `ar` and `en` against the local Docker backend (local DB + seed data only) and listed in the report table (**Stage 4**, separately approved).
2. Every request in these 3 folders has a valid, sanitized, accurate `ar` saved example, mismatched headers/examples are fixed, and `docs/postman/Mail-Real all team.postman.json` imports cleanly as valid JSON (**Stage 4**, separately approved).
3. Stage 2 PR passes `npm run typecheck`, `npm run lint` (`0` errors), `npm run check:circular` (`0` cycles), offline `npx prisma validate`, and Jest tests for all touched modules (`billing/*`, `meetings/*webhook*`, `core/http`, `core/errors`); **no migration and no new dependency added**.
4. Report Markdown (`docs/reports/review-day4-billing-checkout-webhooks.md`) and PDF (`docs/reports/review-day4-billing-checkout-webhooks.pdf`) are generated and visually verified in separately approved Stage 4 (using existing `pdfmake` + Cairo fonts; **delivering the PDF to Ahmed is the user's manual action**).

---

## 2. Review Findings and Relevant BRD / Schema Lesson References

### 2.1 BRD & Schema Lesson References Verified
- **BRD v1.8 (`AGENT/foundation/brd_extracted.txt`):**
  - **§5.2 Staff Permissions (`src/core/auth/permissions.ts`):** `refunds.issue`, `payments.read`, `finance.reports` belong strictly to `super_admin` and `finance` (`support`, `deliverability`, `sales` → `403`).
  - **§12.1–§12.4, §24 (`FR-PRC-01/02`, `FR-BND`, `D-04`, `BR-06`):** Ex-VAT pricing in integer piasters, 14% VAT (`vat_rate`), bundles (`2/5/10/20/30`), max 30 self-serve mailboxes (`> 30` → `USE_SALES_QUOTE`).
  - **§17 Localization:** Default Arabic (`ar`); `?locale=` → `x-locale`/`locale` → `Accept-Language`.
  - **§25 Account Status Access Matrix:** Checkout (`#1`, `#17`) uses `requireStatus("export-only")` (allows through `cancelled`, denies `blocked`/`deleted`); subscriptions/invoices/wallet-read/change/pay (`#2`, `#3`, `#7`, `#16`, `#18`, `#24`–`#27`) use `billing+export`; mutating add-ons/cancel/wallet-top-up (`#4`–`#6`, `#8`, `#9`, `#15`) use `full`.
  - **§26 Customer Permissions:** `billing.buy` & `billing.invoices.read` → `owner`, `billing` only (`admin`, `developer`, `member`, Viewer → `403`); `account.delete` (`#4`, `#5`) → `owner` only (`billing` → `403`).
  - **§27 (`U-D`), BR-08, BR-09, BR-10, BR-14:** Authoritative add-on plan eligibility comes from `platform_settings["catalog.addon_plan_eligibility"]` (`src/modules/catalog/addons/addon-eligibility.ts`); add-on removal scheduled at `current_period_end` (no refund; storage shrink & shared-mailbox active-unit guards); 14-day self-serve refund window (`billing.refund_window_days`) anchored on first subscription's first succeeded payment (`financeDecision: true` overrides after window).
  - **BR-26:** Embedded static Cairo TTF fonts only (`src/assets/fonts/Cairo-{Regular,Bold}.ttf`) with `setUrlAccessPolicy(() => false)`.
- **Schema Lessons, `prisma/schema/billing.prisma`, & `prisma/README.md`:**
  - `subscriptions.live_key` (`UNIQUE` generated column: one live subscription per `(tenant_id, product)`).
  - `invoices.number` (`UNIQUE`), `invoices.kashier_session_id` (`UNIQUE`), `CHECK (discount_piasters <= subtotal_piasters)`, `BigInt` piaster columns.
  - `kashier_webhook_events.event_id` (`UNIQUE`), `payments.kashier_transaction_id` (`UNIQUE`).
  - `refunds.kashier_refund_id` (`UNIQUE NOT NULL`, internal `pending:`/`failed:`/`wallet:` placeholders stripped to `null` by `isPlaceholderRefundId()`), `CHECK (amount_piasters > 0)`.
  - `reconciliation_runs.run_date` (`UNIQUE @db.Date`), `CHECK (difference_piasters = kashier_total_piasters - platform_total_piasters)`.
  - `wallet_ledger` append-only running balance under `SELECT id FROM tenants WHERE id = ? FOR UPDATE`.

### 2.2 Approved Stage 2 Code Scope (`F-01`, `F-02`, `F-03`, `A-01`)

| ID | File(s) & Exact Lines | Verified Finding & Semantic / Technical Check | Exact Stage 2 Implementation |
|---|---|---|---|
| **F-01** *(Approved)* | `src/core/http/validate.ts:16-35,74-81`, `src/modules/meetings/media-server.webhook.ts:206-210, 236-240, 279-283` | All 3 `safeParse` paths (`recordingWebhookFinishedSchema`, `recordingWebhookFailedSchema`, `qualityReportSchema`) pass raw `parsed.error.issues` directly into `new AppError("VALIDATION_FAILED", 422, { fields: parsed.error.issues })`, leaking raw Zod objects (`path: [...]`, `code`) and untranslated English Zod messages in Arabic responses. Verified `errorHandler` (`error-handler.ts:33-60`) recursively translates every `ERROR_CODES` key inside `details.fields[i].message`. | Export `FormattedZodField` + `formatZodIssues(issues: readonly ZodIssue[])` from `src/core/http/validate.ts` (reusing existing `ERROR_CODES` lookup + `fallbackFieldMessage()`), use it inside `validate()` itself (zero duplication), and call `formatZodIssues(parsed.error.issues)` at `media-server.webhook.ts:208, 238, 281`. |
| **F-02** *(Approved)* | `src/core/errors/{error-codes,messages.ar,messages.en}.ts`, `src/modules/billing/subscriptions/subscription.schemas.ts:48-49`, `src/modules/billing/wallet/wallet.schemas.ts:8` | Hardcoded English Zod custom messages (`"At least one of planCode, billingInterval, or mailboxCount is required"` and `"Amount must be a positive integer"`) degrade to generic fallback in `validate.ts` and leak English on direct `parse()` (`wallet.service.ts:418`). | Add `SUBSCRIPTION_CHANGE_FIELD_REQUIRED` (`422`) and `AMOUNT_MUST_BE_POSITIVE_INTEGER` (`422`) to `error-codes.ts`, `messages.ar.ts`, and `messages.en.ts`; wire them in `subscription.schemas.ts:48-49` and `wallet.schemas.ts:8`. Preserve all existing rules. |
| **F-03** *(Approved — Semantic Check Verified)* | `src/core/errors/{error-codes,messages.ar,messages.en}.ts`, `src/modules/billing/subscriptions/subscription.service.ts:936,999,1360,1448,1542,1759`, `src/modules/billing/wallet/wallet.service.ts:86,160`, `src/modules/billing/payments/refund.controller.ts:10-15`, `src/modules/billing/payments/reconciliation.controller.ts:6-11`, `src/modules/billing/payments/refund.service.ts:174-179` | **Verified semantic check:** (1) `subscription.service.ts` checks `!tenantId` (`!tenantId \|\| !userId` at `:1446`) on customer billing operations → exact match for existing `TENANT_REQUIRED`. (2) `wallet.service.ts:83,157` checks `input.amountPiasters <= 0n` → exact match for `AMOUNT_MUST_BE_POSITIVE_INTEGER`. (3) `refund.service.ts:174-179` explicitly checks `ctx.actor.kind === "staff" ? ctx.actor.staffId : undefined` → exact match for `STAFF_ACTOR_REQUIRED`. (4) `refund.controller.ts:10-15` and `reconciliation.controller.ts:6-11` are mounted **exclusively** on `/admin/v1` behind `requireStaff` + `requireStaffCan(...)` (`src/apps/api.ts:196,201-202`, `refund.routes.ts:24-49`, `reconciliation.routes.ts:15-29`), where `requireStaff` (`staff-auth.ts:146-154`) is the sole writer of `req.ctx` (`actor.kind === "staff"`). Tightening `requireCtx(req)` to `if (!req.ctx \|\| req.ctx.actor.kind !== "staff")` ensures the missing/wrong context is explicitly the staff actor context, matching `STAFF_ACTOR_REQUIRED` 100% semantically without breaking any route or test. | Register `STAFF_ACTOR_REQUIRED` (`403`) in `error-codes.ts`, `messages.ar.ts`, `messages.en.ts`. Update `subscription.service.ts` (6×) to `{ reason: "TENANT_REQUIRED", reasonCode: "TENANT_REQUIRED" }`; `wallet.service.ts` (2×) to `{ field: "amountPiasters", reason: "AMOUNT_MUST_BE_POSITIVE_INTEGER" }`; `refund.service.ts:177` to `{ reason: "STAFF_ACTOR_REQUIRED", reasonCode: "STAFF_ACTOR_REQUIRED" }`; and `refund.controller.ts:10-15` + `reconciliation.controller.ts:6-11` `requireCtx` to verify `if (!req.ctx \|\| req.ctx.actor.kind !== "staff") throw new AppError("FORBIDDEN", 403, { reason: "STAFF_ACTOR_REQUIRED", reasonCode: "STAFF_ACTOR_REQUIRED" })`. |
| **A-01** *(Q3 = Option B Approved — Authoritative Settings Verified)* | `src/modules/billing/subscriptions/subscription.service.ts:19-26, 233-268, 309-361` | **Verified authoritative source (`prisma/seed/platform.seed.ts:588-596` & `src/modules/catalog/addons/addon-eligibility.ts`):** `catalog.addon_plan_eligibility` is definitively seeded as `{ shared_mailbox: ["lite", "basic"], personal_meeting_hours: ["personal_plus", "personal_pro"] }` with documented rule: *"Add-on code -> plan codes allowed to buy/use it (BRD §27, FR-PER-28). Add-ons not listed are unrestricted."* `isAddonEligibleForPlan` / `getAddonPlanEligibility` (already exported from `src/modules/catalog/index.ts:39-46` and used by `quote.service.ts:295`, `payment.service.ts:504`, `addon-removal.service.ts:266`) implements the exact semantics: missing/`null`/`{}` → eligible; unlisted add-on → eligible; listed add-on → `planCode !== null && allowed.includes(planCode)` (trial/null plan → `false`); malformed setting or entry → fail-closed `false` + error log. **Verified discrepancies resolved:** (a) Dead hardcoded `"meetings"` entry in `ADDON_PLAN_AVAILABILITY` never matched seeded `"meetings_host"` — removing the hardcoded map aligns listing with `catalog.addon_plan_eligibility` (unrestricted unless configured). (b) `meeting_capacity_150` is **absent** from seeded `catalog.addon_plan_eligibility`, so under untouched seed data listing, quote, and checkout now consistently report/enforce `availableForPlan: true` on `pro` (and if an operator adds `meeting_capacity_150` to `catalog.addon_plan_eligibility`, all three paths enforce that restriction identically). **No blocker found; zero invented fallback rules; zero seed edits.** | Delete hardcoded `ADDON_PLAN_AVAILABILITY` and `isAvailableForPlan()` from `subscription.service.ts`. Import `isAddonEligibleForPlan` and `type ReadSetting` from `../../catalog/index.js` (zero new module edges — `subscription.service.ts` already imports from `../../catalog/index.js`). Add optional 5th parameter `readSetting: ReadSetting = getSetting` to `listBillingAddons` (100% backward-compatible). Memoize `readSetting(key)` once per `listBillingAddons` invocation so all add-ons evaluate against a single consistent setting snapshot with zero N+1 queries, calling `await isAddonEligibleForPlan(addon.code, planCode, cachedReadSetting)` for each add-on. Update existing `subscription.routes.test.ts:536-580` (which relied on the deleted hardcoded map) and add focused cross-path consistency tests (listing vs quote vs checkout). |

### 2.3 Report-Only Findings (`R-02`–`R-09` — Strictly Out of Stage 2 Code Scope)
None of the items below will be modified in Stage 2:
- **`R-02` (Pagination & Date Format Consistency — Req 9):** Paginated lists (`#12`, `#13`, `#14`, `#16`, `#24`) return `{ items, nextCursor }` (with `#16` adding `balance` and `canTopUp`); bounded lists `#7` (`{ items }`) and `#27` (`{ account, items }`) omit `nextCursor`; `#14` returns `runDate` as ISO-8601 calendar date `"YYYY-MM-DD"` matching `@db.Date`.
- **`R-03` (Bilingual Line Descriptions & Arabic-Only Invoice PDF — Req 4 & Req 8):** `invoice_lines.description` stores raw catalog codes (`"business"`, `"extra_domain"`) or English literals (`"Wallet top-up"`, `"unused_remaining_cycle"`). `invoice-pdf.service.ts` always renders an Egyptian Arabic tax invoice (`فاتورة ضريبية` / `إيصال شحن رصيد`) with English currency formatting (`"100.00 EGP"`) and raw `payment.method` (`"card"`), and `billing.seller_tax_info` seed holds English placeholder strings (`"Meta Software for Information Technology"`, `"000-000-000"`).
- **`R-04` (Invoice PDF Download Contract — Req 4):** `GET /api/v1/billing/invoices/:id/pdf` returns `200 { downloadUrl, expiresAt }` (signed URL) or `409 INVOICE_PDF_NOT_READY` (never streams raw PDF bytes directly).
- **`R-05` (Status Code & Idempotency Nuances — Req 2):** `POST /subscriptions/:id/change` (`#3`) returns `200` for both upgrades (new invoice) and downgrades, vs `201` on `POST /checkout` (`#1`), `POST /checkout/addons` (`#6`), `POST /wallet/top-up` (`#15`); `idempotency()` replays the first cached response body regardless of a changed `Accept-Language` on retry; `POST /invoices/:id/pay` (`#18`) has no `Idempotency-Key` middleware (naturally idempotent session reuse).
- **`R-06` (Webhook Signature Error Codes & Enqueue Failure Shape — Req 3):** Kashier rejects invalid signature with `400 INVALID_SIGNATURE`; Media Server rejects invalid signature with `401 WEBHOOK_SIGNATURE_INVALID`; Kashier BullMQ enqueue failure returns `500 { received: false }` (not `{ code, message }`).
- **`R-07` (Untouched Seed Defaults & Dev Providers):** `billing.retention_coupon_code` is seeded `null` (`cancel-offer` returns `retentionCoupon: null` unless configured); local Docker runs `PAYMENT_PROVIDER=fake`, `MEDIA_SERVER_PROVIDER=fake`, `STORAGE_PROVIDER=fake`.
- **`R-08` (Machine-Readable `details.reason` Snake-Case Codes):** Business-rule `AppError` details (`expired`, `wrong_plan`, `shrink_seats`, `downgrade_interval`, `mixed_change`, `trial`, `not_active`, etc.) remain machine codes while top-level `message` is localized in `ar`/`en`.
- **`R-09` (`F-04 = Option B` — `?locale=` Rejected by 3 Strict GET Query Schemas):** `listBillingAddonsQuerySchema` (`GET /api/v1/billing/addons`), `listRefundsQuerySchema` (`GET /admin/v1/billing/refunds`), and `paymentRefundsQuerySchema` (`GET /admin/v1/billing/payments/:paymentId/refunds`) use `.strict()` without a `locale` field, so passing `?locale=ar|en` returns `422 FIELD_UNRECOGNIZED_KEYS` (while `Accept-Language: {{locale}}` and `x-locale` work cleanly). Preserved unchanged per confirmed decision `F-04 = Option B`.

---

## 3. Confirmed Requirements, Proposed Decisions, and Unresolved Questions

- **Confirmed Decisions:**
  - `Q1` = `feat/review-checkout-payment-webhooks-invoices` (created from freshly fetched `origin/main` only after explicit Stage 2 approval).
  - `Q2`: `F-01` APPROVED, `F-02` APPROVED, `F-03` APPROVED (semantic check verified), `F-04` OPTION B (Report-Only → `R-09`).
  - `Q3`: `R-01` OPTION B APPROVED (`A-01`: align `listBillingAddons` with `isAddonEligibleForPlan` / `catalog.addon_plan_eligibility`; authoritative settings & seed verified, zero blockers).
  - `R-02`–`R-08`: Strictly Report-Only.
- **Unresolved Questions / Blockers Remaining for Stage 2:** **None.** All decisions are confirmed and technically verified against the actual source code and seed files.
- **Note for Future Stage 2 Implementation:** Removing hardcoded `ADDON_PLAN_AVAILABILITY` requires updating one existing test (`src/modules/billing/subscriptions/subscription.routes.test.ts:536-580`) that previously asserted `meeting_capacity_150` → `availableForPlan: false` on `pro` from the deleted hardcoded table without mocking `catalog.addon_plan_eligibility`. That test will be updated to verify settings-driven eligibility (both seeded `shared_mailbox` restriction and custom `meeting_capacity_150` restriction via `platform_settings`).

---

## 4. Existing Functionality and Components to Reuse

- `src/core/http/validate.ts` (`fallbackFieldMessage`) — extract & export `formatZodIssues()` for reuse in `media-server.webhook.ts` (`F-01`).
- `src/core/errors/{error-codes,messages.ar,messages.en}.ts` & `src/core/http/error-handler.ts` (`localizeDetailValues`) — add 3 net-new keys (`F-02`, `F-03`), reuse existing `TENANT_REQUIRED`.
- `src/modules/catalog/addons/addon-eligibility.ts` (`isAddonEligibleForPlan`, `type ReadSetting`, already exported via `src/modules/catalog/index.ts`) — reuse directly in `subscription.service.ts#listBillingAddons` (`A-01`).
- `src/core/http/{idempotency,locale,pagination}.ts`, `src/core/utils/money.ts` — reuse unmodified.
- Existing `pdfmake` + static `src/assets/fonts/Cairo-{Regular,Bold}.ttf` — reuse for invoice PDF verification & Stage 4 report PDF generation (zero new dependencies).

---

## 5. Files / Modules to Create or Modify in Stage 2 (After Explicit Stage 2 Approval)

### 5.1 Source Files
- `src/core/http/validate.ts` — export `FormattedZodField` & `formatZodIssues(issues)` reusing `fallbackFieldMessage` + `ERROR_CODES` (`F-01`).
- `src/modules/meetings/media-server.webhook.ts` — call `formatZodIssues(parsed.error.issues)` at lines 208, 238, 281 (`F-01`).
- `src/core/errors/error-codes.ts`, `src/core/errors/messages.ar.ts`, `src/core/errors/messages.en.ts` — add `SUBSCRIPTION_CHANGE_FIELD_REQUIRED` (`422`), `AMOUNT_MUST_BE_POSITIVE_INTEGER` (`422`), and `STAFF_ACTOR_REQUIRED` (`403`) (`F-02`, `F-03`).
- `src/modules/billing/subscriptions/subscription.schemas.ts` — wire `SUBSCRIPTION_CHANGE_FIELD_REQUIRED` at lines 48–49 (`F-02`). *(`listBillingAddonsQuerySchema` `.strict()` kept unchanged per `F-04 = Option B`.)*
- `src/modules/billing/wallet/wallet.schemas.ts` — wire `AMOUNT_MUST_BE_POSITIVE_INTEGER` at line 8 (`F-02`).
- `src/modules/billing/subscriptions/subscription.service.ts`:
  - `F-03`: Replace 6 hardcoded English `reason` strings (`:936, :999, :1360, :1448, :1542, :1759`) with `{ reason: "TENANT_REQUIRED", reasonCode: "TENANT_REQUIRED" }`.
  - `A-01`: Remove hardcoded `ADDON_PLAN_AVAILABILITY` & `isAvailableForPlan()`; import `isAddonEligibleForPlan` & `ReadSetting` from `../../catalog/index.js`; align `listBillingAddons` with `catalog.addon_plan_eligibility` using a per-call memoized `readSetting` wrapper (defaulting to `getSetting`).
- `src/modules/billing/wallet/wallet.service.ts` — replace 2 hardcoded English `reason` strings (`:86, :160`) with `"AMOUNT_MUST_BE_POSITIVE_INTEGER"` (`F-03`).
- `src/modules/billing/payments/refund.controller.ts`, `reconciliation.controller.ts`, `refund.service.ts` — tighten `requireCtx` to check `!req.ctx || req.ctx.actor.kind !== "staff"` and use `{ reason: "STAFF_ACTOR_REQUIRED", reasonCode: "STAFF_ACTOR_REQUIRED" }` (`F-03`). *(Refund query schemas kept `.strict()` unchanged per `F-04 = Option B`.)*

### 5.2 Automated Tests (Stage 2)
- `src/core/errors/schema-localization.test.ts` — add `ar`/`en` assertions for `changeSubscriptionBodySchema` (`SUBSCRIPTION_CHANGE_FIELD_REQUIRED`) and `topUpSchema` (`AMOUNT_MUST_BE_POSITIVE_INTEGER`).
- `src/modules/meetings/recordings/recording.routes.test.ts` & `src/modules/meetings/meetings.credit-quality.routes.test.ts` — add `ar`/`en` `422` tests on `/webhooks/media-server` asserting `details.fields` uses normalized `{ field, message, rule }` with zero English Zod text in `ar`, plus `401 WEBHOOK_SIGNATURE_INVALID` in `ar`/`en` and duplicate-delivery idempotency.
- `src/modules/billing/kashier-webhooks/kashier-webhook.routes.test.ts` — verify `400 INVALID_SIGNATURE` in `ar`/`en` and duplicate event `200 { received: true, duplicate: true }` without double payment recording.
- `src/modules/billing/subscriptions/subscription.service.test.ts` & `subscription.routes.test.ts`:
  - `A-01` consistency tests: verify `listBillingAddons` matches `quote()` (`catalog/quote`) and `paymentService.quoteAddons` / `checkoutAddons` across:
    - Seeded `catalog.addon_plan_eligibility` (`{ shared_mailbox: ["lite", "basic"], personal_meeting_hours: ["personal_plus", "personal_pro"] }`): `shared_mailbox` eligible on `lite`/`basic`, ineligible on `mini`/`business`/`pro`/trial (`null`); `meetings_host` & `meeting_capacity_150` unrestricted on `pro` when absent from setting;
    - Custom setting restricting `meeting_capacity_150: ["mini", "lite", "basic", "business"]` and `meetings_host: ["mini", "lite", "basic"]`: `pro` gets `availableForPlan: false` AND quote/checkout rejects `422 ADDON_NOT_AVAILABLE` (`plan_not_eligible`), while `basic` gets `availableForPlan: true` AND quote/checkout accepts;
    - Missing/`null`/`{}` setting → unrestricted (`true`);
    - Malformed setting or malformed entry → fail closed (`availableForPlan: false` + error logged), matching quote/checkout (`eligibility_config_invalid`).
  - `F-02`/`F-03`: `SUBSCRIPTION_CHANGE_FIELD_REQUIRED` (`ar`/`en`), `TENANT_REQUIRED` (`ar`/`en`), RBAC (`401`/`403` incl. `billing` denied on cancel routes), cross-tenant `404`, and bilingual `name`/`nameAr`/`nameEn`.
- `src/modules/billing/wallet/wallet.routes.test.ts` *(new)* — `GET /wallet` and `POST /wallet/top-up`: `AMOUNT_MUST_BE_POSITIVE_INTEGER` (`ar`/`en`), `Idempotency-Key` replay (`201` identical result, no double charge), `400 IDEMPOTENCY_KEY_REQUIRED`, `422 IDEMPOTENCY_KEY_REUSED`, `401`/`403` RBAC, `WALLET_TOP_UP_AMOUNT_TOO_SMALL` (`ar`/`en`).
- `src/modules/billing/payments/payment.routes.test.ts` — `ar`/`en` error localization, `Idempotency-Key` replay on `/checkout` & `/checkout/addons`, `401`/`403`/`404` cross-tenant isolation on `/checkout/:invoiceId`, and `POST /invoices/:id/pay` `401`/`403`/`404` coverage.
- `src/modules/billing/payments/refund.routes.test.ts` & `reconciliation.routes.test.ts` — `STAFF_ACTOR_REQUIRED` (`ar`/`en`), full 5-staff-role RBAC (`super_admin` & `finance` allowed; `support`, `deliverability`, `sales` → `403`), `401` signed out, customer JWT `403`, unknown-UUID `404`.
- `src/modules/billing/invoices/invoice.routes.test.ts` & `invoice-pdf.service.test.ts` — `ar`/`en` `404`/`409 INVOICE_PDF_NOT_READY`, cross-tenant `404`, and real Arabic PDF rendering via `renderPdfBuffer`.

### 5.3 Documentation Deliverables
- **Stage 2:** `AGENT/features/review-day4-billing-checkout-webhooks/{IMPLEMENTATION_REPORT,HANDOFF}.md`, draft `AGENT/PR/review-day4-billing-checkout-webhooks.md`, and `AGENT/project-context/API_ARCHITECTURE.md` (documenting `A-01` settings-aligned `GET /api/v1/billing/addons` eligibility and `F-01` media-server webhook validation envelope). **Zero Postman edits during Stage 1 or Stage 2.**
- **Stage 4 (Separate Approval):** `docs/postman/Mail-Real all team.postman.json` (27-request sync, JSON-validated), `docs/reports/review-day4-billing-checkout-webhooks.{md,pdf}`, Stage 4 section in `IMPLEMENTATION_REPORT.md`, refreshed `AGENT/PR/review-day4-billing-checkout-webhooks.md`, and updated `HANDOFF.md`.

---

## 6. Integrations and Dependencies
- **Module Boundaries:** Zero new cross-module imports (`media-server.webhook.ts` imports shared core `src/core/http/validate.ts`; `subscription.service.ts` already imports from `../../catalog/index.js` and `../../platform/index.js`). `npm run check:circular` must stay at `0` circular dependencies.
- **Dependencies:** Zero new npm packages (`package.json` and `package-lock.json` untouched).
- **External Providers (Local Docker):** `PAYMENT_PROVIDER=fake`, `MEDIA_SERVER_PROVIDER=fake`, `STORAGE_PROVIDER=fake` — zero calls to live Kashier, WhySMS, or real S3.

---

## 7. Database and Prisma Schema Changes
- **None.** Zero Prisma schema edits, zero migrations, zero seed edits, and zero DB/Prisma generation/migration/seed commands during Stage 1 or Stage 2.
- Offline `npx prisma validate` will run in Stage 2 (strictly static schema syntax validation; no DB connection, no client generation).

---

## 8. API Endpoints and Validation Changes
- Zero new or removed endpoints.
- `F-01`: Standardizes `422 VALIDATION_FAILED` `details.fields` on `POST /webhooks/media-server` to `{ field, message, rule }` localized in `ar`/`en`.
- `F-02` & `F-03`: Localizes existing `422`/`403` messages/reasons in `ar` and `en`; tightens staff-only controller `requireCtx` check to verify `req.ctx.actor.kind === "staff"`.
- `A-01` (`Q3 = Option B`): `GET /api/v1/billing/addons` computes `availableForPlan` from `platform_settings["catalog.addon_plan_eligibility"]` via `isAddonEligibleForPlan` (matching `quote()` and `quote/addons` / `checkout/addons` 100%; response shape `{ items: BillingAddonItem[] }` unchanged).
- `F-04 = Option B`: Query schemas on `GET /api/v1/billing/addons`, `GET /admin/v1/billing/refunds`, and `GET /admin/v1/billing/payments/:paymentId/refunds` remain `.strict()` unchanged (`R-09`).

---

## 9. Authentication, Authorization, Security, and Tenant Isolation
- **Customer Routes (17):** Cookie `access_token` (`requireAuth` / `requireAuthAllowPreDomain`), `requireStatus` (`export-only` / `billing+export` / `full`), `requirePermission` (`billing.buy` / `billing.invoices.read` → `owner`, `billing`; `account.delete` → `owner` only; `admin`/`developer`/`member`/Viewer → `403`). Every resource lookup (`:invoiceId`, `:id`, `:subId`, `:subscriptionAddonId`) scopes strictly by `req.ctx.actor.tenantId` and returns `404 NOT_FOUND` on cross-tenant IDs.
- **Staff Routes (5):** `requireStaff` + `refunds.issue` (`#10`), `payments.read` (`#12`, `#13`), `finance.reports` (`#11`, `#14`) — strictly `super_admin` and `finance`; `support`/`deliverability`/`sales` and customer JWTs receive `403`.
- **Webhooks (5):** HMAC-SHA256 with `crypto.timingSafeEqual`: Kashier (`x-kashier-signature` over sorted `signatureKeys` including all 5 required fields, `400 INVALID_SIGNATURE`, payload redacted via `redactKashierWebhookPayload` dropping `cardHolderName` and reducing `maskedCard` to last 4 digits); Media Server (`x-media-signature` over raw bytes, `401 WEBHOOK_SIGNATURE_INVALID`).
- **Secret Hygiene:** Verify zero `kashierCardToken`, `kashierAgreementId`, `wallet:`/`pending:`/`failed:` placeholder IDs, password hashes, JWTs, API keys, signing secrets, or OTPs appear in any response body or saved Postman example.

---

## 10. Concurrency Risks, Invariants, Locking (`L1` → `L8`), Constraints, and Retry Strategy
- **Existing Locks & Constraints Preserved Untouched:**
  - Checkout & wallet idempotency: Redis `SET NX EX 86400` (`idem:{tenantId}:{route}:{key}`) + durable checkpoint (`idem:ckpt:...`) + `findReusableOpenInvoice` + `invoices.number` UNIQUE + `subscriptions.live_key` UNIQUE.
  - Kashier webhook: `kashier_webhook_events.event_id` UNIQUE + atomic conditional `invoices.updateMany(status in ['draft','open'])` + `payments.kashier_transaction_id` UNIQUE + `tenants FOR UPDATE` inside `creditWallet` (`(tenantId, paymentId, 'top_up')` idempotency) + `plans FOR UPDATE` / `addons FOR UPDATE`.
  - Refunds: `payments FOR UPDATE` → `tenants FOR UPDATE` (wallet reserve) → gateway call strictly outside transaction → conditional `pending -> failed` compensation (`markFailedIfPending`).
  - Add-on removal: `subscriptions FOR UPDATE` → `L2 storage_pools` (`countActiveSharedMailboxesForUpdate`).
  - Invoice PDF: conditional `invoices.updateMany(where: { id, pdfFileKey: null })` + fixed BullMQ `jobId: invoice-pdf-${invoiceId}`.
  - Media Server webhook: conditional `meeting_participants.updateMany(where: { id, leftAt: null })` + fixed BullMQ `jobId` (`recording-save-${recordingId}`, `recording-failed-${recordingId}`).
- **Stage 2 Changes (`F-01`, `F-02`, `F-03`, `A-01`)** introduce zero mutations to lock ordering or transaction boundaries (`listBillingAddons` is read-only and memoizes the single `platform_settings` read per request).

---

## 11. Error Handling, Logging, and Background-Job Behavior
- All 4xx/5xx HTTP errors flow through `src/core/http/error-handler.ts`, emitting `{ code, message, details? }` localized to `ar` (default) or `en`.
- `isAddonEligibleForPlan` logs a structured error via `logger.error` when `catalog.addon_plan_eligibility` is malformed and fails closed (`availableForPlan: false`), identical to `quote()` and `checkout/addons`.
- Background jobs verified (not modified): `kashier` queue (`processKashierWebhookJob`), `billing` queue (`invoice-pdf-generate`), `recordings` queue (`recording.save`, `recording.failed`).

---

## 12. Automated Testing Strategy
- **Stage 2 Offline Verification (Permitted Commands Only — Zero DB/Prisma Generation/Migrations):**
  1. `npx prisma validate` (offline static check)
  2. `npm run check:circular` (`0` circular dependencies)
  3. `npm run typecheck` (`0` errors)
  4. `npx eslint <all touched files>` (`0` errors, `0` warnings) & `npm run lint` (`0` errors)
  5. `npm test -- --maxWorkers=4 --no-coverage src/core/http/validate.test.ts src/core/http/error-handler.test.ts src/core/http/idempotency.test.ts src/core/errors/schema-localization.test.ts src/modules/billing src/modules/catalog/addons/addon-eligibility.test.ts src/modules/catalog/quote src/modules/meetings/recordings/recording.routes.test.ts src/modules/meetings/meetings.credit-quality.routes.test.ts`
- **Stage 4 Live Docker Verification (Separate Explicit Approval Required):**
  - Run all **27 requests** in `ar` and `en` (`54` happy-path calls) against local Docker backend (local MySQL + Redis + seed data only), plus quote vs checkout piaster math, `Idempotency-Key` replay/mismatch, Kashier & media-server signature & duplicate-event checks, invoice PDF download & Arabic visual check, `401`/`403`/`404` RBAC & cross-tenant isolation, Postman 27-request sync + JSON validation, manifest-scoped teardown, and Markdown + visually verified PDF report (`docs/reports/review-day4-billing-checkout-webhooks.{md,pdf}`).

---

## 13. Documentation Deliverables
- **Stage 1 (Now):** `AGENT/features/review-day4-billing-checkout-webhooks/IMPLEMENTATION_PLAN.md` (Rev. 2) + `HANDOFF.md`.
- **Stage 2 (After Explicit Stage 2 Approval):** `IMPLEMENTATION_REPORT.md`, updated `HANDOFF.md`, draft `AGENT/PR/review-day4-billing-checkout-webhooks.md`, and `AGENT/project-context/API_ARCHITECTURE.md`.
- **Stage 4 (Separate Approval):** `docs/postman/Mail-Real all team.postman.json`, `docs/reports/review-day4-billing-checkout-webhooks.{md,pdf}`, updated `IMPLEMENTATION_REPORT.md`, refreshed `AGENT/PR/review-day4-billing-checkout-webhooks.md`, updated `HANDOFF.md`.

---

## 14. Implementation Order and Dependencies
1. **Await explicit Stage 2 approval** on this Rev. 2 plan.
2. **Pre-Implementation Git Workflow (only after explicit Stage 2 approval):** `git fetch origin main` → `git checkout -b feat/review-checkout-payment-webhooks-invoices origin/main` (preserving all 11 stashes and `feat/send-KumoMTA` untouched).
3. **Stage 2 Code Changes:**
   - `F-01`: Export `formatZodIssues()` in `src/core/http/validate.ts`; wire into `src/modules/meetings/media-server.webhook.ts` (`:208, :238, :281`).
   - `F-02` & `F-03`: Register `SUBSCRIPTION_CHANGE_FIELD_REQUIRED` (`422`), `AMOUNT_MUST_BE_POSITIVE_INTEGER` (`422`), and `STAFF_ACTOR_REQUIRED` (`403`) in `src/core/errors/*`; wire into `subscription.schemas.ts`, `wallet.schemas.ts`, `subscription.service.ts`, `wallet.service.ts`, `refund.controller.ts`, `reconciliation.controller.ts`, `refund.service.ts`.
   - `A-01` (`Q3 = Option B`): Replace hardcoded `ADDON_PLAN_AVAILABILITY` / `isAvailableForPlan` in `src/modules/billing/subscriptions/subscription.service.ts` with per-call memoized `isAddonEligibleForPlan` (`catalog.addon_plan_eligibility`).
4. **Stage 2 Automated Tests:** Update existing suites (including `subscription.routes.test.ts:536-580`), add listing/quote/checkout eligibility consistency tests, and add new `src/modules/billing/wallet/wallet.routes.test.ts`.
5. **Stage 2 Offline Verification & Docs:** Run `prisma validate`, `check:circular`, `typecheck`, `lint`, targeted Jest suites; write `IMPLEMENTATION_REPORT.md`, draft `AGENT/PR/review-day4-billing-checkout-webhooks.md`, update `API_ARCHITECTURE.md` & `HANDOFF.md`. **Stop before Stage 4 / Stage 3.**
6. **Separately Approved Stage 4:** Live local Docker verification of all 27 requests (`ar` & `en`), invoice PDF download & Arabic visual check, Postman sync + validation, manifest-scoped cleanup, and Markdown + PDF report generation. **Stop before Stage 3.**
7. **Separately Approved Stage 3:** Commit reviewed files with exact user-provided commit message and push `feat/review-checkout-payment-webhooks-invoices`.
